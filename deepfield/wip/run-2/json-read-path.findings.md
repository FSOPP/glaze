# JSON Read Path — Deep Field Findings
**File:** `include/glaze/json/read.hpp` (~4894 lines)  
**Support files:** `include/glaze/json/json_concepts.hpp`, `include/glaze/json/skip.hpp`  
**Date:** 2026-04-28

---

## 1. Architecture Summary

Glaze's JSON read path is a **fully compile-time–dispatched, zero-overhead parser** built on C++20 concepts and `constexpr`-parameterized options. There is no virtual dispatch and no runtime type-erasure in the hot path. The architecture layers are:

```
read_json<T>(value, buffer)
  └─ read<Opts>(value, buffer, ctx)           [core/read.hpp]
       └─ parse<JSON>::op<Opts>(value, ctx, it, end)   [json/read.hpp]
            └─ from<JSON, T>::op<Opts>(...)
                 ├─ Scalars: bool, num, string, null ...
                 ├─ Containers: array, map, set, tuple ...
                 ├─ Structs (glaze_object_t / reflectable):
                 │    └─ parse_and_invoke<Opts,T>(...)
                 │         ├─ hash-based dispatch (default)
                 │         └─ linear search (opt-in / N==1)
                 └─ Variants, nullables, expected, chrono ...
```

All branching inside a `from<JSON, T>` specialization uses `if constexpr`, so only the code relevant to type `T` and options `Opts` is emitted. The iterator type (`it`/`end`) is a raw `const char*` in the common case.

---

## 2. Tokenization — How JSON Tokens Are Identified

There is **no separate lexer/tokenizer pass**. Token identification is done in-situ by inspecting `*it` in each `from<>` specialization or `skip_value`:

### 2.1 `skip_value<JSON>::op` — the universal value dispatcher (skip.hpp)

```cpp
switch (*it) {
case '{':  skip_until_closed<Opts, '{', '}'>(ctx, it, end); break;
case '[':  skip_until_closed<Opts, '[', ']'>(ctx, it, end); break;
case '"':  skip_string<Opts>(ctx, it, end); break;
case 'n':  ++it; match<"ull", Opts>(ctx, it, end); break;
case 'f':  ++it; match<"alse", Opts>(ctx, it, end); break;
case 't':  ++it; match<"rue", Opts>(ctx, it, end); break;
case '\0': ctx.error = error_code::unexpected_end; break;
default:   skip_number<Opts>(ctx, it, end);          // digit or '-'
}
```

When `validate_skipped` is false (fast path), `skip_until_closed` scans without validating inner structure. The **fast skip** path runs a tight `switch` loop that only stops at `{`, `[`, `"`, `}`, `]`, `,`, or `\0` — everything else is consumed in bulk.

### 2.2 Variant auto-deduction (read.hpp line ~3689)

When parsing `std::variant`, the first character is used to route to the correct category:
- `'{'` → object types
- `'['` → array types
- `'"'` → string/enum types
- `'t'` / `'f'` → boolean types
- `'n'` → null type
- default (digit/`-`) → number types

---

## 3. Type Dispatch — Selecting the Reader for a C++ Type

Dispatch is via **partial template specialization** of `from<JSON, T>`. The main entry point is:

```cpp
template <> struct parse<JSON> {
  template <auto Opts, class T, ...>
  static void op(T&& value, Ctx ctx, It it, It end) {
    using V = std::remove_cvref_t<T>;
    from<JSON, V>::template op<Opts>(value, ctx, it, end);
  }
};
```

Key specializations (in order of specificity):

| C++ category | Concept / constraint | Specialization |
|---|---|---|
| const value | `const_value_v<T>` | skip or error |
| glaze_value wrapper | `glaze_value_t<T>` | unwrap, recurse |
| `null_t` | `always_null_t<T>` | literal `"null"` match |
| `bool` | `bool_t<T>` | SWAR 4-byte "true"/"fals"+"e" trick |
| numbers | `num_t<T>`, `int_t<T>` | `glz::atoi` / `glz::from_chars` |
| strings | `string_t<T>`, `string_view_t<T>`, etc. | SWAR 8-byte scanning |
| char | `char_t<T>` | single char within `"…"` |
| enums (named) | `is_named_enum<T>` | hash or linear into `reflect<T>::keys` |
| enums (bare) | `std::is_enum_v<T>` | underlying int or P2996 string_to_enum |
| glaze objects / reflectable | `glaze_object_t<T>` / `reflectable<T>` | `parse_and_invoke` |
| readable maps | `readable_map_t<T>` | iterate key-value pairs |
| arrays/vectors | `readable_array_t<T>` | element-wise |
| sets | emplaceable but not emplace_backable | emplace loop |
| tuples/glaze arrays | `tuple_t<T>` / `glaze_array_t<T>` | positional |
| variants | `is_variant<T>` | type-deduction or try-each |
| nullables | `nullable_like<T>` | null-check then recurse |
| `std::expected` | `is_expected<T>` | `"unexpected"` key sentinel |
| bitset | `is_bitset<T>` | `"0"`/`"1"` string |
| `skip` | sentinel type | call `skip_value` |
| chrono | `is_duration`, `is_system_time_point`, etc. | numeric count or ISO-8601 string |

The compiler instantiates exactly one branch per `(T, Opts)` pair at compile time.

---

## 4. Object Key Matching — Struct Field Resolution

Struct parsing is handled in `parse_and_invoke<Opts, T>` (line ~356). Two strategies are available:

### 4.1 Hash-Based Dispatch (default)

```cpp
constexpr auto& HashInfo = hash_info<T>;
const auto index = decode_hash<JSON, T, HashInfo, HashInfo.type>::op(it, end);
// index is [0, N) if found, >= N if not
```

- A **compile-time computed perfect (or near-perfect) hash** is generated for the set of field names of `T`.
- `decode_hash` peeks at the input without consuming it, returns the field index.
- For `N == 2`, a manual `if/else` is used instead of `visit<N>`.
- For `N > 2`, `visit<N>` dispatches with a lambda `[&]<size_t I>() { decode_index<Opts,T,I>(...); }`.

### 4.2 `decode_index<Opts, T, I>` — Per-Field Dispatch (hash path)

Each field is handled by a distinct `decode_index` instantiation:

```cpp
static constexpr auto Key = get<I>(reflect<T>::keys);
static constexpr auto KeyWithEndQuote = join_v<Key, chars<"\"">>;
// Compile-time: compare iterator to expected key+closing-quote
if (((it + Length) < end) && comparitor<KeyWithEndQuote>(it)) [[likely]] {
    it += Length;
    // parse value into get_member(value, get<I>(reflect<T>::values))
}
else [[unlikely]] {
    decode_index_unknown_key<Opts, T>(value, ctx, it, end);
}
```

The full key (including closing `"`) is compared with a **compile-time known length memcmp-style `comparitor`**, so key comparison is a branchless multi-byte compare, not a `strcmp`. The closing `"` is checked in the same comparison to avoid a separate step.

### 4.3 Linear Search (opt-in via `check_linear_search(Opts)` or `N == 1`)

```cpp
// decode_linear: linear scan over reflect<T>::keys
for (size_t i = 0; i < N; ++i) {
    if (keys[i] == key) return i;
}
return N; // not found
```

Used when:
- `N == 1` (single-field struct — always linear)
- The `linear_search` option is set (trades CPU for smaller binary by eliminating hash table instantiations)

After finding the index, a **fold-expression dispatch** `(index == Is ? parse_field<Is>() : false) || ...` is used to call the correct `parse_field` lambda, avoiding a jump table.

---

## 5. Error Propagation

Errors are propagated via a **`context` struct** (`ctx`) that carries an `error_code` enum field. The pattern throughout the code is:

```cpp
some_parse_call(ctx, it, end);
if (bool(ctx.error)) [[unlikely]]
    return;
```

- `[[unlikely]]` hints guide branch prediction toward the happy path.
- Errors are **not exceptions** — the code uses return-early style everywhere.
- Error codes are defined in `error_code` enum (e.g., `syntax_error`, `unexpected_end`, `unknown_key`, `parse_number_failure`, `missing_key`, `invalid_escape`, `unicode_escape_conversion_failure`, `no_matching_variant_type`, etc.).
- For richer diagnostics, `ctx.custom_error_message` (a `std::string_view` or similar) can be set alongside the error code, e.g.:
  ```cpp
  ctx.custom_error_message = reflect<T>::keys[i]; // name of missing field
  ```
- The `error_ctx` return from `read<Opts>()` packages `{location, error_code}` and can be formatted with `glz::format_error(ec, buffer)`.

### Special End-of-Buffer Handling

Two modes exist:
- **null-terminated** (`Opts.null_terminated == true`): the parser reads until `'\0'`; no bounds checking via `it == end`.
- **non-null-terminated** (`Opts.null_terminated == false`): every advance checks `it == end`, and `ctx.depth` is incremented/decremented at `{`/`[` to detect premature truncation. Hitting `end` mid-value sets `error_code::unexpected_end`; hitting it cleanly at a value boundary sets `error_code::end_reached` (treated as success at the top level).

---

## 6. Unknown Key Handling

When a key is not found (hash or linear returns `index >= N`):

```cpp
// In parse_and_invoke or decode_index
if constexpr (Opts.error_on_unknown_keys) {
    ctx.error = error_code::unknown_key;
    return;
}
else {
    // Capture the key string view, skip ws + colon + value
    parse<JSON>::handle_unknown<Opts>(key, value, ctx, it, end);
}
```

`parse<JSON>::handle_unknown` checks whether the value type has a `meta_unknown_read_v` annotation:

```cpp
if constexpr (has_unknown_reader<ValueType>) {
    // Route unknown key into a map member or member function
    // member object: (value.*reader)[Key{key}] parsed in-place
    // member function: (value.*reader)(key, parsed_value)
}
else {
    skip_value<JSON>::op<Opts>(ctx, it, end); // silently discard
}
```

Unknown keys thus either:
1. Cause a hard error (`error_on_unknown_keys` mode)
2. Get silently skipped (fast `skip_value`)
3. Get routed into a user-defined catch-all container/callback

---

## 7. Numeric Parsing

### 7.1 Integers (`int_t<T>`)

```cpp
if constexpr (Opts.null_terminated) {
    if (not glz::atoi(value, it)) ctx.error = error_code::parse_number_failure;
}
else {
    if (not glz::atoi(value, it, end)) ctx.error = error_code::parse_number_failure;
}
```

`glz::atoi` is a custom fast integer parser. It is likely a branchless or SWAR-accelerated hand-rolled routine (defined in `util/` headers) designed to be faster than `std::from_chars` for the common cases.

### 7.2 Floats (`num_t<T>` that are not `int_t`)

```cpp
// Normal path (not size-optimized):
auto [ptr, ec] = glz::from_chars<Opts.null_terminated>(it, end, value);

// Size-optimized path:
auto [ptr, ec] = simple_float::from_chars<Opts.null_terminated>(it, end, value);
```

- `glz::from_chars` is backed by `glaze_fast_float` (likely a fork/integration of the `fast_float` library, the fastest known float parser using Eisel-Lemire + Bellerophon algorithms).
- `simple_float::from_chars` is a smaller/slower implementation used when binary size matters.
- For `float128_t`, the system `std::from_chars` is used as a fallback.
- Volatile float values are parsed into a temporary to avoid multiple writes to memory-mapped registers.

### 7.3 Quoted Numbers

When `check_quoted_num(Opts)` is true, a `"` is consumed before and after the number, letting numeric fields arrive as JSON strings (e.g., `"42"`).

---

## 8. String Parsing and Unescaping

String parsing in `from<JSON, T>` (for `string_t<T>`) is a multi-tier, performance-tuned implementation.

### 8.1 Phase 1 — Fast Quote Scan (SWAR, 8 bytes at a time)

```cpp
uint64_t chunk;
std::memcpy(&chunk, it, 8);
// Normalize endianness
const uint64_t test_chars = has_quote(chunk);
if (test_chars) {
    it += (countr_zero(test_chars) >> 3); // byte offset of first '"'
    // Check if preceding backslashes make it escaped
    auto* prev = it - 1;
    while (*prev == '\\') --prev;
    if (size_t(it - prev) % 2) break; // unescaped quote → end of string
    ++it; // skip escaped quote, continue
} else {
    it += 8; // no quote in this 8-byte chunk
}
```

`has_quote` is a SWAR (SIMD Within A Register) technique that detects the byte `'"'` across all 8 bytes simultaneously using bitwise arithmetic.

**Padded mode** (`check_is_padded(Opts)`): assumes 8 bytes past `end` are safe to read, enabling the loop to run without per-byte bounds checks.

**Non-padded mode**: uses a `end - 8` fence and falls back to a byte-by-byte loop near the buffer end.

### 8.2 Phase 2 — Unescape Pass (SWAR, 8 bytes at a time)

The unescape pass also works 8 bytes at a time:

```cpp
constexpr uint64_t lo7_mask = repeat_byte8(0b01111111);
const uint64_t lo7 = swar & lo7_mask;
const uint64_t backslash = (lo7 ^ repeat_byte8('\\')) + lo7_mask;
const uint64_t less_32 = (swar & repeat_byte8(0b01100000)) + lo7_mask;
uint64_t next = ~((backslash & less_32) | swar);
next &= repeat_byte8(0b10000000);
if (next == 0) { start += 8; p += 8; continue; } // no escapes or control chars
```

This formula identifies the position of the first byte in the 8-byte chunk that is either a backslash or a control character (ASCII < 32), using bitwise carry-propagation tricks. Chunks with no escapes are `memcpy`'d in bulk at 8-byte stride.

When an escape is found:
- `\uXXXX` is handled by `handle_unicode_code_point(start, p, end)` which converts to UTF-8.
- All other escapes use `char_unescape_table[uint8_t(*start)]` — a 256-byte lookup table mapping `n→\n`, `t→\t`, `r→\r`, `b→\b`, `f→\f`, `\→\`, `/→/`, `"→"`. A zero result indicates an invalid escape.
- Control characters in strings (bytes with bits `0b11100000 == 0`) are rejected as `error_code::syntax_error`.

### 8.3 Short String Fast Path

For very short strings (fewer than 8 bytes remaining), the code uses a small `std::array<char, 8>` stack buffer and processes byte-by-byte, avoiding resize overhead.

### 8.4 Raw String Mode

When `check_raw_string(Opts)` is true, no unescaping is performed — `skip_string_view` advances past the closing `"` and the raw bytes are assigned:
```cpp
value.assign(start, size_t(it - start));
++it;
```
This is useful when the caller will handle escapes themselves.

### 8.5 `string_view_t` types

For `std::string_view` (and `char_array_t`, `static_string_t`), the parser does **not** unescape — it yields a view into the raw input buffer. This zero-copy path is only correct when the input has no escape sequences, which callers are expected to ensure.

---

## 9. Key Design Patterns and Performance Optimizations

| Pattern | Description |
|---|---|
| **Compile-time dispatch** | All type selection via template specialization + `if constexpr`; zero runtime overhead |
| **Compile-time hash tables** | `hash_info<T>` is computed at compile time for each reflected struct; key lookup is O(1) with no runtime construction |
| **Compile-time key length** | `decode_index` knows key length at compile time, uses fixed-length compare instead of `strcmp` |
| **SWAR string scanning** | 8-byte-at-a-time quote detection and escape scanning using 64-bit register arithmetic |
| **`[[likely]]` / `[[unlikely]]`** | Pervasive branch hint annotations guide CPU branch prediction |
| **`GLZ_ALWAYS_INLINE`** | Hot path functions are force-inlined |
| **Null-terminated fast mode** | When buffer is NUL-terminated, all `it == end` guards are elided via `if constexpr` |
| **Padded input mode** | When 8 extra bytes past buffer end are guaranteed, inner-loop bounds checks are removed |
| **ws skip optimization** | `ws_handled` options flag eliminates redundant whitespace-skip calls between stages |
| **Streaming support** | `has_streaming_state<ctx>` triggers buffer refill inside array/object loops |
| **Partial read** | `Opts.partial_read` allows stopping after all desired fields are found (early exit via `bit_array`) |
| **Linear search option** | `linear_search` mode avoids hash table instantiation to reduce binary size at cost of CPU |
| **Bool SWAR** | Boolean `true`/`false` parsed by loading 4 bytes into `uint32_t` and comparing to magic constants |
| **`glz::atoi`** | Custom fast integer parser (faster than `std::from_chars` for the common cases) |
| **`glz::from_chars`** | Wraps `fast_float` for floating-point, the state-of-the-art Eisel-Lemire algorithm |

---

## 10. Open Questions

1. **`hash_info<T>` algorithm details**: What exact hashing algorithm is used (FNV, CRC, compile-time minimal perfect hash)? The type field `HashInfo.type` suggests multiple strategies; a deep read of `core/reflect.hpp` or the hash computation would clarify.

2. **`decode_hash` vs `decode_hash_with_size`**: The latter (used for flags and variant deduction) takes an explicit key size; it's unclear if there is a performance or correctness difference beyond what `decode_hash` provides.

3. **`comparitor<Key>(it)` implementation**: The compile-time compare function is not defined in these files; it likely resolves to a `__builtin_memcmp` or equivalent. Verifying the exact instruction sequence would confirm whether it vectorizes.

4. **`has_quote` SWAR implementation**: The bitwise formula for detecting `'"'` across 8 bytes is in a utility header (likely `util/parse.hpp`); confirming the exact technique (XOR + carry) would round out the string-scanning analysis.

5. **`variant_deduction_bits`**: The deduction bitset for multi-object variants is pre-computed at compile time. It would be useful to understand how collisions (two variants sharing a key) are resolved.

6. **`skip_until_closed` fast path**: When `validate_skipped` is false, this scan ignores nested strings (does not track string boundaries inside `{}`). This is a known correctness trade-off for non-validating skip; the exact boundary conditions warrant review.

7. **Thread safety**: Context (`ctx`) is stack-allocated per call; hash tables and reflection metadata are `constexpr`/`static constexpr`. There appear to be no shared mutable globals in the hot path, but `error_buffer()` used in `includer_error` paths may be a concern.

8. **`self_constraint_v<T>` mechanism**: Called after `}` is matched for objects; appears to be a post-parse validation/constraint hook. Its interaction with `partial_read` and `error_on_missing_keys` is not fully traced here.
