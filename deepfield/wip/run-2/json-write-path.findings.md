# Glaze JSON Write Path — Deep-Field Findings
**Date:** 2026-04-28  
**Analyst:** deep-learning specialist run-2  
**Primary source:** `include/glaze/json/write.hpp` (2690 lines) and supporting files

---

## 1. Executive Summary

The glaze JSON write path is a fully compile-time-dispatched, zero-overhead serialization engine. Every type decision, option branch, key string, and buffer sizing constant is resolved at compile time via C++20 template specialisations and NTTP `opts` structs. At runtime the path boils down to a sequence of `std::memcpy` calls into a single output buffer, with no virtual dispatch, no `std::ostream` format overhead, and (where the type allows it) zero intermediate allocations.

The central idiom is:

```
glz::write_json(value, buffer)
  └─ glz::write<opts{}>()                              core/write.hpp:77
       └─ to<JSON, T>::op<Opts>(value, ctx, buffer, ix) json/write.hpp
            └─ dump(...) / ensure_space() / to<JSON,V> recursion
```

The write path is a **push model**: each `to<JSON,T>::op` appends characters directly to `buffer[ix]` and advances the index `ix`. It never seeks backwards except for one trailing-comma fixup in `glz::merge`.

---

## 2. Architecture Diagram (ASCII)

```
User call
─────────
write_json(T value, Buffer buf)        json/write.hpp:2525
    │
    ▼
write<opts{}>(value, buf)              core/write.hpp:77
    │  ┌─ pre-size resizable buf to 2*write_padding_bytes (512 B)
    │  └─ size_t ix = 0  (overwrite index into raw buffer)
    ▼
to<JSON, remove_cvref_t<T>>::op<Opts>(value, ctx, buf, ix)
    │
    ├─[glaze_object_t / reflectable] ──────────────────────────────┐
    │    open '{'                                                   │
    │    for_each<N>(fields) ─────────────────────────────────────┐│
    │      memcpy quoted_key_v<key> (compile-time string)         ││
    │      to<JSON, field_t<T,I>>::op<check_opts>(field, ...)     ││
    │      separator: memcpy(",") or (",\n" + indent)             ││
    │    close '}'                                                 ││
    │                                                              ◄┘
    ├─[writable_array_t] ─────────────────────────────────────────┐
    │    empty? → dump("[]")                                       │
    │    else: ensure_space bulk (n * value_padding)               │
    │      open '[', iterate, separator, to<JSON,val_t>, close ']' │
    │                                                              ◄┘
    ├─[writable_map_t] ───────────────────────────────────────────┐
    │    open '{'                                                  │
    │    write_pair_content<Opts>(key, val, ...)                   │
    │      ↳ serialize key (str/num/quoted) + ':' + to<JSON,val>   │
    │    close '}'                                                 ◄┘
    │
    ├─[str_t / char_t] ─────────────────────────────────────────┐
    │    ensure_space(10 + 2*n or 6*n)                           │
    │    '"' + SIMD/SWAR escape loop + '"'                        ◄┘
    │
    ├─[num_t] ──────────────────────────────────────────────────┐
    │    ensure_space(required_padding<T>)                       │
    │    write_chars::op<Opts>(value, ctx, buf, ix)              │
    │      ↳ zmij (floats) / glz::to_chars / to_chars_40kb (int) ◄┘
    │
    ├─[boolean_like] ───────────────────────────────────────────┐
    │    memcpy "true"/"false" or '1'/'0'                         ◄┘
    │
    ├─[nullable_like / nullable_value_t] ───────────────────────┐
    │    value? → to<JSON,*value>  :  dump("null")               ◄┘
    │
    ├─[is_variant] ─────────────────────────────────────────────┐
    │    std::visit → emit tag field + delegated struct write     ◄┘
    │
    └─[always_null_t] ─ write uint32 "null" constant literal

Buffer layer (core/buffer_traits.hpp)
───────────────────────────────────────
  std::string / vector<char>  → is_resizable=true,  2× growth on demand
  std::array<char,N>          → has_bounded_capacity=true,  error on overflow
  std::span<char>             → has_bounded_capacity=true,  error on overflow
  char*                       → trusts caller (no check)
  streaming buffer            → flush_buffer() called after each element
```

---

## 3. Entry Points

### 3.1 Public API  (`json/write.hpp:2524–2690`)

| Signature | Notes |
|-----------|-------|
| `write_json(T, Buffer&) → error_ctx` | Main path, output_buffer or raw_buffer |
| `write_json(T) → expected<string, error_ctx>` | Allocates a std::string |
| `write_json<Partial>(T, Buffer)` | Compile-time partial key set |
| `write_json_partial<Opts>(T, keys, Buffer)` | Runtime key list |
| `write_json_exclude<Opts>(T, keys, Buffer)` | Runtime exclude list |
| `write_jsonc(T, Buffer)` | JSON with comments (`opts{.comments=true}`) |
| `write_file_json<Opts>(T, filename, buffer)` | Writes to file after serialise |

All thin wrappers over `glz::write<opts>()` in `core/write.hpp`.

### 3.2 `glz::write<Opts>()` — `core/write.hpp:15-114`

```cpp
// output_buffer overload (core/write.hpp:75)
template <auto Opts, class T, output_buffer Buffer>
error_ctx write(T&& value, Buffer& buffer) {
    context ctx{};
    // Pre-allocate to 2 * write_padding_bytes (512 B) if resizable
    size_t ix = 0;
    to<Opts.format, remove_cvref_t<T>>::template op<Opts>(value, ctx, buffer, ix);
    if (ctx.error) return {ix, ctx.error, ...};
    traits::finalize(buffer, ix);   // resize std::string to ix
    return {ix, error_code::none};
}
```

`ix` is passed **by reference** throughout the entire call tree — it is the single monotonically-increasing write cursor.

---

## 4. Buffer Management (`core/buffer_traits.hpp`)

### 4.1 Concepts

```cpp
// core/buffer_traits.hpp:72,88
concept is_output_streaming = buffer_traits<B>::is_output_streaming;
concept has_bounded_capacity = buffer_traits<B>::has_bounded_capacity;
```

### 4.2 `buffer_traits<B>` dispatch table

| Buffer type | `is_resizable` | `has_bounded_capacity` | `ensure_capacity` |
|-------------|:-:|:-:|-------|
| `std::string` / `vector<char>` | ✓ | ✗ | 2× resize if `needed > b.size()` |
| `std::array<char,N>` | ✗ | ✓ | returns false → `ctx.error = buffer_overflow` |
| `std::span<char>` | ✗ | ✓ | returns false → `ctx.error = buffer_overflow` |
| `char*` | ✗ | ✗ | always true (trust caller) |

### 4.3 `ensure_space` — `core/buffer_traits.hpp:176`

```cpp
GLZ_ALWAYS_INLINE bool ensure_space(is_context auto& ctx, B& b, size_t required) {
    if constexpr (vector_like<Buffer>) {
        if (required > b.size()) b.resize(2 * required);  // 2× amortisation
        return true;
    } else if constexpr (has_bounded_capacity<Buffer>) {
        if (required > capacity(b)) { ctx.error = buffer_overflow; return false; }
        return true;
    } else { return true; }  // raw pointer: trust caller
}
```

### 4.4 `write_padding_bytes = 256` (`core/opts.hpp:57`)

Every `ensure_space(ctx, b, ix + N + write_padding_bytes)` call over-allocates by 256 bytes. This means that subsequent small `dump()` calls within the same compound type don't need their own capacity checks — they are "pre-paid" by the parent. When `write_unchecked` mode is active (see §8.1), even the parent-level check is suppressed.

### 4.5 Streaming buffers

Any type that sets `buffer_traits<B>::is_output_streaming = true` will have `flush_buffer(b, ix)` called after every array element separator and object entry separator. This allows writing JSON to e.g. a socket without accumulating the whole document.

### 4.6 `finalize`

After `to<>` returns, `traits::finalize(buffer, ix)` resizes a `std::string` to exactly `ix` bytes (trims the over-allocation). For fixed buffers it is a no-op.

---

## 5. Low-Level Write Primitives (`util/dump.hpp`)

```cpp
// dump a single char (util/dump.hpp:81)
template <bool Checked = true, class B>
void dump(byte_sized auto c, B& b, size_t& ix);

// dump a compile-time string literal (util/dump.hpp:104)
template <string_literal str, bool Checked = true, class B>
void dump(B& b, size_t& ix);

// dump a std::string_view (util/dump.hpp:123)
void dump(sv str, B& b, size_t& ix);

// dump N copies of a char (util/dump.hpp:153)
void dumpn(byte_sized auto c, size_t n, B& b, size_t& ix);

// dump a string_view only if non-empty (util/dump.hpp:250)
void dump_maybe_empty(sv str, B& b, size_t& ix);
```

All use `std::memcpy` for strings; single chars use direct index assignment. For `vector_like` buffers they auto-resize; for bounded buffers the caller is responsible (ensured by prior `ensure_space`).

---

## 6. Type-Specific Serialisers

### 6.1 Booleans (`json/write.hpp:693-728`)

```cpp
template <boolean_like T>
struct to<JSON, T> {
    static constexpr bool can_error = false;  // never sets ctx.error
    template <auto Opts, class B>
    static void op(const bool value, ...) {
        if constexpr (check_bools_as_numbers(Opts))   // opt: bools_as_numbers
            memcpy(&b[ix], value ? "1" : "0", 1), ++ix;
        else
            memcpy(&b[ix], value ? "true" : "false", value ? 4 : 5), ix += 4 or 5;
    }
};
```

### 6.2 Numbers (`json/write.hpp:730-758`)

```cpp
template <num_t T>
struct to<JSON, T> {
    static constexpr bool can_error = false;
    template <auto Opts>
    static void op(auto&& value, ...) {
        // required_padding<T>() computed at compile time; checked unless write_unchecked
        if constexpr (check_quoted_num(Opts)) dump('"', ...);
        write_chars::op<Opts>(value, ctx, b, ix);
        if constexpr (check_quoted_num(Opts)) dump('"', ...);
    }
};
```

`required_padding<T>()` (`json/write.hpp:460-514`) returns the worst-case byte count:
- `float` → `zmij::float_buffer_size + 4`
- `double` → `zmij::double_buffer_size + 4`
- `uint64_t` → 24
- `bool` → 8

`write_chars::op` (`core/write_chars.hpp:201`) dispatches to:
- **floats/doubles**: `zmij` (Dragonfly/Ryu variant) via `glz::to_chars<V, OptSize=true>`
- **integers ≤ 32-bit**: `glz::to_chars` (400 B lookup tables)
- **integers > 32-bit, normal mode**: `glz::to_chars_40kb` (40 KB digit-quads table for speed)
- **integers > 32-bit, size mode**: `glz::to_chars` (smaller binary)

### 6.3 Strings (`json/write.hpp:760-1019`)

The string serialiser is the most complex single serialiser in the write path.

**Fast-path layout:**
```
ensure_space(10 + 2*n)   ← worst-case: every char escaped to 2 bytes
'"'
[SIMD dispatch]
    AVX2: 32 bytes/iter, _mm256_movemask_epi8 for escape detection
    SSE2: 16 bytes/iter, _mm_movemask_epi8
    NEON: ARM equivalent
[SWAR: 8 bytes/iter via uint64_t word operations]
[scalar tail: 1 byte/iter]
'"'
```

**SWAR escape detection** (`json/write.hpp:954-983`):

```cpp
// Load 8 bytes
uint64_t swar; memcpy(&swar, c, 8);
constexpr uint64_t lo7_mask = repeat_byte8(0b01111111);
const uint64_t lo7 = swar & lo7_mask;
// Detect '"'   (0x22), '\\'  (0x5C), and control chars (< 0x20)
const uint64_t quote     = (lo7 ^ repeat_byte8('"'))  + lo7_mask;
const uint64_t backslash = (lo7 ^ repeat_byte8('\\')) + lo7_mask;
const uint64_t less_32   = (swar & repeat_byte8(0b01100000)) + lo7_mask;
uint64_t next = ~((quote & backslash & less_32) | swar);
next &= repeat_byte8(0b10000000);  // isolate high bits
if (next == 0) { data += 8; c += 8; continue; }  // all safe: bulk copy
const auto length = countr_zero(next) >> 3;  // first escaped byte position
```

The output `data` pointer advances independently of `c`; at end `ix += (data - start)`.

**Escape handling:**
- `char_escape_table[uint8_t(c)]` — pre-built lookup; returns 2-char escape pair (`\n`, `\\`, `\"`, etc.) or zero for safe chars.
- With `escape_control_characters` opt: control chars 0x00–0x1F get `\uXXXX` encoding (6 bytes).
- Without: invalid chars pass through (producing technically invalid JSON, detected on read).

**Special string modes** (controlled by NTTP opts):
| Opt | Effect |
|-----|--------|
| `raw_string` | `memcpy` verbatim, no escape processing |
| `string_as_number` | emit without quotes |
| `unquoted` | strip outer `"` |
| `escape_control_characters` | 6-byte `\uXXXX` for 0x00–0x1F |

### 6.4 Null / `std::nullopt` (`json/write.hpp:1650-1670`)

```cpp
template <always_null_t T>
struct to<JSON, T> {
    // Little-endian: uint32 literal = 'n','u','l','l'
    static constexpr uint32_t null_v = 1819047278;
    memcpy(&b[ix], &null_v, 4); ix += 4;
};
```

For `nullable_like` (e.g., `std::optional<T>`, raw pointer, `unique_ptr`):

```cpp
template <nullable_like T>
struct to<JSON, T> {
    static void op(auto&& value, ...) {
        if (value)  serialize<JSON>::op<Opts>(*value, ...);
        else        dump<not check_write_unchecked(Opts)>("null", b, ix);
    }
};
```

### 6.5 Enums (`json/write.hpp:1021-1086`)

- **`glaze_enum_t` / `meta_keys<T>`**: `get_enum_name(value)` returns `sv` from metadata map; dump quoted. Falls back to underlying integer if name not found.
- **Plain enum without meta**: dump `static_cast<underlying_type>(value)` as integer, or use P2996 reflection string with `reflect_enums` opt.

### 6.6 Arrays / Sequences (`json/write.hpp:1231-1423`)

Two branches based on whether total allocation size is knowable at compile time:

**Fast path** (`has_size<T> && array_padding_known<T> && !has_bounded_capacity<B>`):
```
n = value.size()
value_padding = required_padding<value_type> or fixed_padding<value_type>
ensure_space(n * (value_padding + 1) + write_padding_bytes)  // one shot
write '['; iterate with write_unchecked_on; write ']'
```
This avoids per-element capacity checks.

**Slow path** (forward_list, unknown element padding):
- `ensure_space` before each element (with padding), or per `required_padding` element.
- `write_array_entry_separator` helper: writes `","` (minify) or `",\n" + indent` (pretty).

For **static arrays** (`std::array`), `glaze_array_t`, `tuple_t`: handled by the `arr` and tuple `to<JSON>` specialisers with `for_each<N>` (compile-time unrolled loop, `json/write.hpp:1817-1905`).

### 6.7 Maps (`json/write.hpp:1425-1527`)

```cpp
template <writable_map_t T>
struct to<JSON, T> {
    static void op(auto&& value, ...) {
        dump('{', ...);
        for (auto& [key, val] : value)
            write_pair_content<Opts>(key, val, ctx, b, ix);
        dump('}', ...);
    }
};
```

`write_pair_content` (`json/write.hpp:1197-1223`) handles key type dispatch:
- `str_t` key → `to<JSON, str>` (quoted, escaped)
- `num_t` key → `serialize<JSON>` with `quoted_num` opt forced on
- other → `quoted_t<Key>` wrapper → serialised then quoted

`skip_null_members` opt: null values are detected per-entry; first/not-first tracking avoids trailing commas (no backtracking needed).

### 6.8 Structs — Glaze Objects and Reflectable (`json/write.hpp:2050-2365`)

This is the most optimised path and has two inner branches:

**`maybe_skipped` branch** (`json/write.hpp:2141-2263`): used when any field could be skipped (e.g., `skip_null_members`, `meta_has_skip`, `skip_default_members`).

- Tracks `bool first = true` to handle conditional commas.
- Per-field: null check → skip-if check → default-value check → `ensure_space` → write `quoted_key_v<key>` → `to<JSON, field_t>`.

**Non-skipped fast path** (`json/write.hpp:2265-2340`): all fields are written.

- If `fixed_padding<T> > 0` (all field paddings known at compile time), a **single `ensure_space`** covers the entire struct; no per-field checks needed.
- Key strings pre-built at compile time as `quoted_key_v<key>` (e.g., `"\"name\":"`) or fused with comma as `join_v<chars<",">, quoted_key_v<key>>` for fields 1..N-1.
- For `always_null_t` fields: key+`null` fused into one compile-time string, `memcpy` in one shot.

`quoted_key_v<key, prettify>` (`util/string_literal.hpp:95`) generates `"\"key\":"` or `"\"key\": "` as a compile-time `std::string_view`.

#### Struct field iteration model

```cpp
for_each<N>([&]<size_t I>() {
    using val_t = field_t<T, I>;
    static constexpr auto key = glz::get<I>(reflect<T>::keys);
    static constexpr auto quoted_key = quoted_key_v<key>;
    memcpy(&b[ix], quoted_key.data(), quoted_key.size()); ix += quoted_key.size();
    to<JSON, val_t>::op<check_opts>(get_member(value, get<I>(reflect<T>::values)), ctx, b, ix);
});
```

`for_each<N>` is a compile-time unrolled lambda loop; the `if constexpr` branches inside are eliminated by the compiler per type.

### 6.9 Variants (`json/write.hpp:1673-1815`)

```cpp
template <is_variant T>
struct to<JSON, T> {
    static void op(auto&& value, ...) {
        std::visit([&](auto&& val) {
            using V = decay_t<decltype(val)>;
            if constexpr (check_write_type_info(Opts) && not tag_v<T>.empty() && glaze_object_t<V>) {
                // Emit {"<tag>":"<id>", ...rest of object fields...}
                dump("{\"", ...); dump_maybe_empty(tag_v<T>, ...);
                dump("\":\"", ...); dump_maybe_empty(ids_v<T>[value.index()], ...);
                dump("\",", ...);
                to<JSON, V>::op<opening_and_closing_handled<Opts>()>(val, ...);
                dump('}', ...);
            } else {
                to<JSON, V>::op<Opts>(val, ...);  // plain dispatch to active type
            }
        }, value);
    }
};
```

- Tag field injected as first key when `glz::meta<Variant>::tag` is set.
- `ids_v<T>[index]` provides the discriminator string (or integer).
- `array_variant_wrapper<T>`: `["type_id", value]` two-element array encoding.

### 6.10 `std::expected` (`json/write.hpp:1570-1588`)

```cpp
if (value) serialize<JSON>::op<Opts>(*value, ...);
else       serialize<JSON>::op<Opts>(unexpected_wrapper{&value.error()}, ...);
```

### 6.11 `std::chrono` (`json/write.hpp:2367-2522`)

| Type | JSON representation |
|------|---------------------|
| `duration` | `.count()` as integer |
| `system_clock::time_point` | ISO 8601 string `"YYYY-MM-DDTHH:MM:SS[.fff]Z"`, zero-allocation |
| `steady_clock::time_point` | `time_since_epoch().count()` as integer |
| `epoch_time<Duration>` | Unix timestamp integer |

The `system_clock` serialiser writes digits directly with a `write_digits<N>` lambda; no sprintf, no temporary strings.

### 6.12 Compile-time fused key+null

For non-skipped structs with `always_null_t` fields (e.g. `glz::hide`):

```cpp
// json/write.hpp:2303-2315
static constexpr auto quoted_key = join_v<quoted_key_v<key>, chars<"null">>;
memcpy(&b[ix], quoted_key.data(), n); ix += n;
```

One `memcpy` emits both key and value simultaneously.

---

## 7. Pretty-print vs Minify

The `prettify` NTTP flag gates every formatting branch at **zero runtime cost** — the compiler emits only one branch per instantiation.

| Feature | Minify (`Opts.prettify=false`) | Pretty (`Opts.prettify=true`) |
|---------|------|------|
| Object open | `{` | `{\n` + indent |
| Object separator | `,` | `,\n` + indent |
| Object close | `}` | `\n` + (depth-1 indent) + `}` |
| Array separator | `,` | `", "` (inline) or `",\n"+indent` (with `new_lines_in_arrays`) |
| Key colon | `:` | `": "` |
| Depth tracking | `ctx.depth` unused | incremented/decremented |
| Indentation | N/A | `std::memset(&b[ix], indentation_char, ctx.depth)` |

`ctx.depth` is a `uint32_t` in `context`; `check_indentation_width(Opts)` (default 3) and `check_indentation_char(Opts)` (default `' '`) are consteval accessors.

`write_object_entry_separator` (`json/write.hpp:78-103`) and `write_array_entry_separator` (`json/write.hpp:1165-1195`) are the two separator helpers; both call `flush_buffer` for streaming buffers.

Separate `glz::prettify` and `glz::minify` free functions in `json/prettify.hpp` and `json/minify.hpp` operate on already-serialised JSON strings as a post-processing pass (different code path from the integrated prettify above).

---

## 8. NTTP `opts` Flags Relevant to Write Path

All option checking is done via `consteval` functions in `core/opts.hpp`, so branch elimination is guaranteed.

### 8.1 Internal flags (`opts_internal` enum, `core/opts.hpp:67-79`)

| Flag | Meaning |
|------|---------|
| `opening_handled` | Parent already emitted `{` or `[` |
| `closing_handled` | Caller will emit `}` or `]` |
| `write_unchecked` | Skip `ensure_space` calls (caller pre-allocated) |
| `disable_write_unknown` | Don't emit `meta_unknown_write` fields |

`write_unchecked_on<Opts>()` and `write_unchecked_off<Opts>()` produce new opts values with this bit toggled. Used to propagate the "already checked capacity" guarantee through nested calls (e.g., after a bulk `ensure_space` for an array).

### 8.2 User-facing `opts` fields relevant to write

| Field | Type | Default | Effect on write |
|-------|------|---------|-----------------|
| `prettify` | bool | false | newlines + indentation |
| `skip_null_members` | bool | true | omit null optional fields |
| `indentation_char` | char | `' '` | space or tab |
| `indentation_width` | uint8 | 3 | spaces per depth level |
| `new_lines_in_arrays` | bool | true | newlines inside arrays when prettifying |
| `bools_as_numbers` | bool | false | `true`→`1`, `false`→`0` |
| `quoted_num` | bool | false | numbers wrapped in `"` |
| `raw_string` | bool | false | skip escape processing for strings |
| `unquoted` | bool | false | emit strings without outer `"` |
| `escape_control_characters` | bool | false | `\uXXXX` for 0x00-0x1F |
| `write_function_pointers` | bool | false | emit function pointers as type name string |
| `skip_default_members` | bool | false | skip fields equal to their default-constructed value |
| `reflect_enums` (P2996) | bool | false | use C++26 reflection to name enum values |

---

## 9. SIMD/SWAR String Escaping

### Priority cascade (`json/write.hpp:945-1011`)

```
1. AVX2 (GLZ_USE_AVX2):   32-byte chunks   glaze/simd/avx.hpp
2. SSE2 (GLZ_USE_SSE2):   16-byte chunks   glaze/simd/sse.hpp
3. NEON (GLZ_USE_NEON):   16-byte chunks   glaze/simd/neon.hpp
4. SWAR:                   8-byte chunks   (inline in write.hpp:954-983)
5. Scalar tail:            1-byte/char
```

Only one path is compiled into a given binary (macro guards). SWAR is always included as the fallback below SIMD, but above scalar.

### SIMD algorithm (AVX2 as example, `simd/avx.hpp:15-46`)

```cpp
__m256i v = _mm256_loadu_si256(c);        // load 32 bytes unaligned
_mm256_storeu_si256(data, v);             // store speculatively
uint32_t mask = _mm256_movemask_epi8(
    v == '"' | v == '\\' | (v & 0xE0) == 0  // control chars
);
if (mask == 0) { data += 32; c += 32; continue; }   // all safe
length = countr_zero(mask);               // first escape position
c += length; data += length; write_escape();
```

The speculative store + mask approach avoids branch misprediction: bytes are always written optimistically; only on escape do we back-track `data` to the escape position and replace.

### `char_escape_table`

A 256-entry lookup table (declared elsewhere, used in `write.hpp`) maps each byte value to a 2-char escape sequence packed in a `uint16_t`, or zero if the char is safe. This allows `memcpy(&data, &table[uint8_t(c)], 2)` for escaping.

---

## 10. Key Differences from Read Path

| Dimension | Write (push) | Read (pull) |
|-----------|-------------|------------|
| Cursor model | `size_t& ix` advances forward; never seeks back except trailing-comma fixup | `const char*` iterator pulled from input |
| Type dispatch | `to<JSON,T>::op<Opts>` per serialiser | `from<JSON,T>::op<Opts>` per deserialiser |
| Error model | `ctx.error` set; `[[unlikely]]` early return | Same pattern |
| Key lookup | Keys emitted verbatim from `reflect<T>::keys` compile-time array | Keys parsed, hashed (`decode_hash_with_size`), dispatched via hash map |
| String handling | SIMD/SWAR *escape* scanning (emit + fix escapes) | SIMD/SWAR *unescape* scanning (parse + expand escapes) |
| Allocation | Pre-sizes buffer once; no intermediate allocs for structs/arrays with known padding | No output allocation; reads into user-provided value in place |
| Partial output | `to_partial<JSON,T>` compile-time key set, `to_runtime_partial` runtime key set | N/A (always reads full value) |
| Unknown fields | `meta_unknown_write` merges extra map into struct output | `meta_unknown_read` captures unknown keys |
| Null skip | `skip_null_members` skips writing optional/pointer nulls | `skip_null_members_on_read` tolerates missing JSON keys |

---

## 11. Optimisation Tricks Inventory

| Trick | Location | Benefit |
|-------|----------|---------|
| Compile-time `quoted_key_v<key>` | `util/string_literal.hpp:95` | `"\"key\":"` fused string; single memcpy per field |
| `join_v<chars<",">, quoted_key_v<key>>` | `json/write.hpp:2325` | Comma + key as one memcpy for fields 1..N |
| Key+null fusion for `always_null_t` | `json/write.hpp:2305,2311` | `"\"key\":null"` as single memcpy |
| `fixed_padding<T>` — whole-struct single `ensure_space` | `json/write.hpp:2266-2270` | One capacity check per struct instead of N |
| `required_padding<T>()` — scalar type padding | `json/write.hpp:460-514` | Per-element checks collapsed when type is scalar |
| `write_unchecked_on/off` propagation | `json/write.hpp:1291,1315,1362,1405` | Array elements skip bounds checks after bulk allocation |
| `can_error` static constexpr | `json/write.hpp:541-559` | Struct's error-check loop skipped entirely if no field can error |
| `for_each<N>` compile-time unrolling | `util/for_each.hpp` | Eliminates loop overhead; enables per-field `if constexpr` |
| Speculative SIMD write + movemask | `simd/avx.hpp`, `simd/sse.hpp` | Writes bytes first, only backs up on escape → avoids branch |
| SWAR 8-byte word escape scan | `json/write.hpp:955-983` | ~4× speedup over scalar for clean ASCII input |
| `uint32_t null_v = 1819047278` | `json/write.hpp:1666` | Writes `"null"` as a single 4-byte integer store |
| `2× resize` amortisation | `core/buffer_traits.hpp:183` | O(n) total allocations for growing output |
| `write_padding_bytes = 256` headroom | `core/opts.hpp:57` | Nested dump calls skip individual checks |
| `glz::to_chars_40kb` for large integers | `core/write_chars.hpp:354` | 40 KB digit-quad table beats std::to_chars for speed |
| Zero-allocation ISO 8601 time_point | `json/write.hpp:2388-2476` | Writes datetime directly without sprintf/snprintf |

---

## 12. Partial Write Variants

### 12.1 Compile-time partial (`to_partial<JSON,T>`, `json/write.hpp:106-204`)

```cpp
// User provides a static constexpr array of JSON paths
template <auto& Partial, auto Opts, ...>
static void op(auto&& value, ...) {
    static constexpr auto sorted = sort_json_ptrs(Partial);
    static constexpr auto groups = group_json_ptrs<sorted>();
    for_each<N>([&]<size_t I>() {
        static constexpr auto key = get<0>(group);
        static constexpr auto index = key_index<T>(key);
        serialize_partial<JSON>::op<sub_partial, Opts>(get_member(value, ...), ...);
    });
}
```

`group_json_ptrs` groups nested paths by their first component so deeply nested partial writes recurse correctly.

### 12.2 Runtime partial (`to_runtime_partial`, `json/write.hpp:208-318`)

- User passes a `range<string_like>` at runtime.
- Uses `decode_hash_with_size<JSON, V, HashInfo>` to look up field index from key string.
- Validates with `reflect<V>::keys[index] == key` (hash collision guard).
- `visit<N>` dispatches to correct field type.

### 12.3 Runtime exclude (`to_runtime_exclude`, `json/write.hpp:320-440`)

- Builds a `std::array<bool, N> excluded{}` from the exclude list.
- Iterates all fields in struct order, skipping excluded indices.

---

## 13. `glz::merge` and Unknown Field Round-tripping (`json/write.hpp:2001-2048`)

```cpp
template <is_specialization_v<glz::merge> T>
struct to<JSON, T> {
    static void op(auto&& value, ...) {
        for_each<N>([&]<size_t I>() {
            const auto ix_start = ix;
            to<JSON, core_t<get<I>(value.value)>>::op<Opts>(get<I>(value.value), ...);
            if (ix > ix_start) dump(',', b, ix);  // add comma only if something was written
        });
        if (b[ix-1] == ',') --ix;  // remove trailing comma
        dump('}', ...);
    }
};
```

`meta_unknown_write_v` integrates unknown fields stored in a map-like member back into the output, using `glz::merge{struct, unknown_map}`. This enables round-trip fidelity for types that don't know all their fields at compile time.

---

## 14. `glz::obj` / `glz::obj_copy` Dynamic Object (`json/write.hpp:1926-1999`)

Allows runtime-constructed key-value pairs:

```cpp
auto obj = glz::obj("key1", 42, "key2", "hello");
auto json = glz::write_json(obj);
// → {"key1":42,"key2":"hello"}
```

`to<JSON, glz::obj<...>>` iterates the tuple as pairs `(key, value)` with `for_each<N/2>`.

---

## 15. Open Questions

1. **`write_padding_bytes = 256`**: This headroom is generous. Is there a worst-case proof that 256 bytes suffice for any single `dump` call after a parent `ensure_space`? Specifically, an escaped UTF-8 string of unknown length inside a nested struct could theoretically exceed 256 bytes between capacity checks if the `ensure_space` at the struct level only accounts for key length.

2. **SWAR endian handling**: The SWAR code byte-swaps `swar` on big-endian (`json/write.hpp:960-962`), but the `countr_zero(next) >> 3` bit-position-to-byte logic is only correct if `next` is in little-endian order. Is the big-endian path fully tested?

3. **Speculative SIMD store safety**: The AVX2/SSE2 paths store 32/16 bytes speculatively before checking the mask. If the source string ends within the last 31/15 bytes, this is safe only because the preceding `ensure_space(10 + 2*n)` guarantees enough buffer space. But the SIMD loop condition is `c < e - 31`, so the loop exits before the final partial chunk — scalar tail handles the remainder. No overwrite risk.

4. **`glz::merge` trailing-comma revert** (`json/write.hpp:2037`): `if (b[ix - 1] == ',') --ix;` is a post-hoc fixup that relies on the buffer being contiguous writable memory. This is incompatible with streaming buffers where previously flushed bytes are gone. Is `glz::merge` documented as incompatible with streaming output?

5. **`skip_null_members` + separator tracking**: The `bool first = true` pattern (both in object and map serialisers) correctly handles leading null skips. However, it means every non-null entry must branch on `first`. For structs with many mandatory fields, the non-skipped path (§6.8 fast path) avoids this entirely; the skipped path doesn't. Could the separator be emitted *before* each entry ≥1 using a simpler `I != 0` check when `maybe_skipped` is false?

6. **`fixed_padding<T>` limitation**: `fixed_padding` is only non-zero when **all** fields have a known `required_padding` (i.e., all scalar/nullable-scalar). Any struct containing a string, array, or nested struct gets `fixed_padding == 0`, falling back to per-field `ensure_space`. A two-level approach (fixed padding for known fields, per-element check only for variable fields) might further reduce check overhead.

7. **No key caching**: `quoted_key_v<key>` is a compile-time constant, not cached in memory per se — it is a `string_view` into a static storage. Multiple instantiations for the same key with different `prettify` values produce different constant strings. This is correct but means the static storage size scales with number of unique (key, prettify) combinations.

8. **`has_bounded_capacity<B>` + `array_padding_known<T>` exclusion** (`json/write.hpp:1246`): The bulk pre-allocation fast path for arrays is explicitly disabled for bounded-capacity buffers (`!has_bounded_capacity<B>`). This avoids falsely reporting a buffer overflow for SIMD-padding reasons. However, it means `std::array` output buffers always take the slow per-element path. Is this intentional?

---

## 16. File Reference Index

| File | Role |
|------|------|
| `include/glaze/json/write.hpp` | All `to<JSON,T>` specialisations, `write_json` API |
| `include/glaze/core/write.hpp` | `glz::write<Opts>()` entry points |
| `include/glaze/core/write_chars.hpp` | Number → string (`write_chars::op`) |
| `include/glaze/core/buffer_traits.hpp` | Buffer abstractions, `ensure_space` |
| `include/glaze/core/opts.hpp` | `opts` struct, option flags, `write_padding_bytes=256` |
| `include/glaze/core/reflect.hpp` | `reflect<T>::keys`, `reflect<T>::values`, `maybe_skipped` |
| `include/glaze/util/dump.hpp` | `dump()`, `dumpn()`, `dump_maybe_empty()` primitives |
| `include/glaze/util/string_literal.hpp` | `quoted_key_v`, `join_v`, `chars<>` |
| `include/glaze/simd/avx.hpp` | AVX2 string escape (32-byte) |
| `include/glaze/simd/sse.hpp` | SSE2 string escape (16-byte) |
| `include/glaze/simd/neon.hpp` | NEON string escape (ARM) |
| `include/glaze/util/itoa.hpp` | `glz::to_chars` for integers (400 B tables) |
| `include/glaze/util/itoa_40kb.hpp` | `glz::to_chars_40kb` (40 KB digit-quads) |
| `include/glaze/util/zmij.hpp` | Float/double → string (Ryu/Dragonfly variant) |
| `include/glaze/json/prettify.hpp` | Post-process prettify on existing JSON string |
| `include/glaze/json/minify.hpp` | Post-process minify on existing JSON string |
