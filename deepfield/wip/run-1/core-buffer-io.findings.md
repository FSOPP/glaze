# Findings: core-buffer-io Domain
**Run:** 1  
**Files studied:**
- `include/glaze/core/buffer_traits.hpp`
- `include/glaze/core/istream_buffer.hpp`
- `include/glaze/core/ostream_buffer.hpp`
- `include/glaze/core/common.hpp`
- `include/glaze/core/write_chars.hpp`

---

## 1. Summary: I/O Abstraction Architecture

Glaze uses a **policy-based, zero-overhead I/O abstraction** built on three layers:

1. **`buffer_traits<B>`** — A traits template that statically classifies any buffer type by its capabilities: resizable, bounded, output-streaming, input-streaming. All generic read/write code dispatches through this traits class via `if constexpr`, meaning zero runtime cost for each path.

2. **Streaming adapters** — `basic_istream_buffer<Stream>` and `basic_ostream_buffer<Stream>` wrap standard C++ streams into objects that satisfy the same interface as plain `std::string` / `std::vector<char>` buffers, enabling the same generic serialization logic to operate on file streams with bounded memory.

3. **`write_chars`** — A character-level write primitive (`struct write_chars { static op(...) }`) that converts numeric values (integers and floats of all sizes) directly into a caller-supplied buffer at index `ix`, with multiple back-end strategies selected by compile-time options (`Opts`).

`common.hpp` provides the shared semantic vocabulary: string concepts, map/array/tuple concepts, nullable concepts, reflection predicates, and the wrapper types (`raw_t`, `raw_json`, `obj`, `arr`, `merge`, `hide`, `skip`) that the rest of Glaze uses to annotate serialization behavior.

---

## 2. `buffer_traits.hpp` — Buffer Classification Traits

### Primary Template

```cpp
template <class Buffer>
struct buffer_traits {
    static constexpr bool is_resizable        = resizable<...>;
    static constexpr bool has_bounded_capacity = !is_resizable && has_size<...>;
    static constexpr bool is_output_streaming = false;
    static constexpr bool is_input_streaming  = false;

    static size_t capacity(const Buffer&);
    static bool   ensure_capacity(Buffer&, size_t needed);
    static void   finalize(Buffer&, size_t written);
    static void   flush(Buffer&, size_t written);  // no-op by default
};
```

The four Boolean flags fully characterize every buffer type used in Glaze. The four operations (`capacity`, `ensure_capacity`, `finalize`, `flush`) are the only operations Glaze's generic code ever calls on a buffer — every special case is handled by specializing this struct.

### Capacity Growth Strategy

For resizable buffers, `ensure_capacity` and `ensure_space` both use **2× growth**:
```cpp
b.resize(2 * needed);
```
This is a deliberate amortization strategy — the comment in code says "2× growth amortizes repeated reallocations to O(n) total cost."

### Specializations in `buffer_traits.hpp`

| Type | `is_resizable` | `has_bounded_capacity` | Notes |
|------|:-:|:-:|-------|
| Generic (std::string, vector) | true | false | 2× resize on overflow |
| `char*` | false | false | "trust the caller" — no bounds |
| `std::span<T, Extent>` | false | true | capacity = `.size()` |
| `std::array<T, N>` | false | true | compile-time `static_capacity = N` |

### Key Free Functions

- **`ensure_space(ctx, b, required)`** — the primary write-path helper. Resizes resizable buffers, returns an error (`error_code::buffer_overflow`) for bounded buffers that are too small, and trusts raw pointers.
- **`flush_buffer(b, written)`** — delegates to `buffer_traits::flush`. No-op for non-streaming buffers.
- **`refill_buffer(b)`** — delegates to `buffer_traits::refill` only when `is_input_streaming<B>` is true; returns false otherwise.
- **`consume_buffer(b, bytes)`** — marks bytes as consumed for input streaming buffers only.

### Concepts Exposed

```cpp
concept is_output_streaming<B>   // buffer_traits<B>::is_output_streaming
concept is_input_streaming<B>    // buffer_traits<B>::is_input_streaming
concept has_bounded_capacity<B>  // buffer_traits<B>::has_bounded_capacity
```

These are used throughout Glaze's generic read/write paths to conditionally enable streaming-specific behavior.

---

## 3. `istream_buffer.hpp` — Input Streaming Adapter

### Purpose

`basic_istream_buffer<Stream, DefaultCapacity>` wraps any `byte_input_stream` (something with `.read(char*, streamsize)`, `.gcount()`, `.eof()`) into an object that presents a sliding window of data as a contiguous `const char*` buffer. This lets Glaze's parser operate with zero-copy semantics on the in-buffer portion, while transparently fetching more data from the stream on demand.

### Key Design Decisions

#### 1. `byte_input_stream` concept
```cpp
concept byte_input_stream = requires(S& s, char* data, std::streamsize n) {
    { s.read(data, n) } -> std::convertible_to<std::istream&>;
    { s.gcount() } -> std::convertible_to<std::streamsize>;
    { s.eof() } -> std::convertible_to<bool>;
};
```
Excludes `wistream` (wide char). The `convertible_to<std::istream&>` requirement accommodates derived types like `std::ifstream` which return their own reference type from `read()`.

#### 2. Internal State
```
buffer_:        std::vector<char>  // physical storage, size = DefaultCapacity (64KB default)
read_pos_:      size_t             // logical read cursor within buffer_
data_end_:      size_t             // end of valid data
total_consumed_: size_t            // cumulative consumed bytes (for error position reporting)
eof_reached_:   bool
```

#### 3. `refill()` Logic
On `refill()`:
1. Remaining unread bytes (`data_end_ - read_pos_`) are `memmove`d to `buffer_[0]`.
2. `read_pos_` resets to 0; `data_end_` = remaining count.
3. A `while` loop fills the rest of the buffer: `stream_->read(buffer_.data() + data_end_, space)`.
4. EOF is detected when `gcount() == 0`, *not* when `eofbit` is set. If `eofbit` is set but data was returned, it is cleared with `stream_->clear()` to permit retrying. This is a robustness measure against stream implementations that set `eofbit` prematurely.

**Important:** calling `refill()` **invalidates all previously obtained `data()` pointers** because `memmove` may shift data.

#### 4. `consume(bytes)` — Tracking Position
```cpp
void consume(size_t bytes) noexcept { read_pos_ += bytes; total_consumed_ += bytes; }
```
The parser calls this after processing a chunk. `total_consumed_` accumulates across all refills for error reporting (line/position tracking in errors).

#### 5. Minimum Buffer Size
```cpp
inline constexpr size_t min_streaming_buffer_size = 512;
```
The template `requires(DefaultCapacity >= min_streaming_buffer_size)` enforces this at compile time. The rationale: a float can be up to ~24 bytes; 512 is chosen as 2× `write_padding_bytes` to match output buffer conventions.

#### 6. `buffer_traits` Specialization
```
is_resizable = false
has_bounded_capacity = false
is_output_streaming = false
is_input_streaming = true
```
`capacity()` returns `b.size()` (current unread bytes). `refill()` and `consume()` are wired through the traits, allowing generic code to call `refill_buffer(b)` / `consume_buffer(b, n)` without knowing the concrete type.

#### 7. Convenience Alias
```cpp
template <size_t DefaultCapacity = 65536>
using istream_buffer = basic_istream_buffer<std::istream, DefaultCapacity>;
```
Polymorphic (virtual dispatch) version using `std::istream` base. For maximum performance, users should use `basic_istream_buffer<std::ifstream>` (concrete type → devirtualized `read()` calls).

---

## 4. `ostream_buffer.hpp` — Output Streaming Adapter

### Purpose

`basic_ostream_buffer<Stream, DefaultCapacity>` wraps a `byte_output_stream` into an object that **looks like a resizable vector** (has `.resize()`, `.data()`, `operator[]`, `.size()`) to Glaze's generic write path. The serializer writes into the internal `std::vector<char>` buffer as if it were a plain string; `flush()` periodically ships complete chunks downstream, and `finalize()` flushes the remainder at the end.

### Key Design Decisions

#### 1. `byte_output_stream` concept
```cpp
concept byte_output_stream = requires(S& s, const char* data, std::streamsize n) { s.write(data, n); };
```
Minimal requirement — just `write()`. Wide streams excluded.

#### 2. Logical vs. Physical Size (Flush Offset)
```
buffer_:       std::vector<char>  // physical storage
flush_offset_: size_t             // logical base: buffer_[0] corresponds to position flush_offset_
logical_size_: size_t             // the "size" reported to the serializer
```

`operator[](ix)` maps to `buffer_[ix - flush_offset_]`. This allows the serializer to use monotonically increasing indices (`ix`) across flushes — it never needs to know about flushing at all.

After each `flush()`, `flush_offset_` advances. The old data is gone from the buffer (not physically moved, just conceptually freed — however, the buffer is not physically shrunk or compacted; only new writes land in it starting from the new base offset).

#### 3. Incremental `flush()` Strategy
```cpp
void flush(size_t written_so_far) {
    const size_t unflushed = written_so_far - flush_offset_;
    if (unflushed >= DefaultCapacity / 2) {  // 50% threshold
        stream_->write(buffer_.data(), unflushed);
        flush_offset_ = written_so_far;
    }
}
```
Flushes when the unflushed portion reaches **50% of `DefaultCapacity`**. This is a trade-off: too frequent = excessive syscalls; too infrequent = large memory usage. The comment explicitly notes this: "To control flush frequency, adjust DefaultCapacity."

#### 4. `finalize()` — Terminal Flush
Called by `buffer_traits::finalize(b, written)` at the end of serialization:
```cpp
void finalize(size_t total_written) {
    if (total_written > flush_offset_)
        stream_->write(buffer_.data(), total_written - flush_offset_);
}
```
Flushes whatever remains in the buffer that hasn't been flushed yet.

#### 5. `buffer_traits` Specialization
```
is_resizable = true            // Tells generic code it can call resize()
has_bounded_capacity = false
is_output_streaming = true
```
Despite `is_resizable = true`, `ensure_capacity` calls `b.resize(needed)` (not the 2× formula). The actual 2× growth of the internal `buffer_` vector is handled within `basic_ostream_buffer::resize()` when needed.

#### 6. Move-Only Semantics
Both `basic_istream_buffer` and `basic_ostream_buffer` delete copy constructor/assignment and default the move versions. This prevents accidental buffer duplication that could corrupt stream state.

---

## 5. `common.hpp` — Shared Types, Utilities, and Concepts

`common.hpp` is the semantic core of Glaze. It defines the vocabulary used throughout the library.

### String Concepts (byte-only)

| Concept | Definition |
|---------|-----------|
| `string_view_t<T>` | `basic_string_view` specialization, `sizeof(value_type)==1` (excludes wide) |
| `basic_string_t<T>` | `basic_string` specialization, `sizeof(value_type)==1` |
| `u8str_t<T>` | string with `char8_t` value type |
| `str_t<T>` | Constructible from `string_view`, or `array_char_t`, or `u8str_t` |
| `string_t<T>` | `str_t` + writable (assignable/resizable) + not static |
| `static_string_t<T>` | `str_t` + writable + `glaze_static_string == true` (fixed capacity) |
| `char_array_t<T>` | `str_t` + is array type |

All string concepts intentionally **exclude wide strings** to keep serialization byte-oriented.

### Nullable / Optional Concepts

| Concept | Key requirement |
|---------|----------------|
| `nullable_t<T>` | `bool(t)` and `*t` valid, not meta_value, not str, not function ptr |
| `nullable_value_t<T>` | Has `.value()` and `.has_value()` (for optionals that can't overload `operator bool`) |
| `nullable_wrapper<T>` | `glaze_wrapper` wrapping a `nullable_t` |
| `null_t<T>` | Union of all nullable concepts + `always_null_t` |
| `always_null_t<T>` | `nullptr_t`, `monostate`, or `nullopt_t` |
| `nullable_like<T>` | `nullable_t` but not `expected` or array |

The `has_value_method` helper concept is specifically added to **exclude C++26 optional from range detection** — optional is a range in C++26, which would cause it to match `array_t` incorrectly.

### Collection / Range Concepts

| Concept | Notes |
|---------|-------|
| `readable_map_t<T>` | Range of pairs, map-subscriptable, not custom_read/meta_value/str |
| `writable_map_t<T>` | Same but for writing |
| `heterogeneous_map<T>` | Has transparent comparator (`std::less<>` or `is_transparent`) |
| `array_t<T>` | Range that is not map, string, optional, or meta_value |
| `readable_array_t<T>` | `array_t` + not custom_read + not filesystem_path |
| `writable_array_t<T>` | Same but for writing |
| `fixed_array_value_t<T>` | Array whose elements are non-resizable fixed arrays |
| `has_static_size<T>` | Fixed-extent span or compile-time-sized trivially-copyable aggregate |

### Reflection Concepts

```cpp
concept reflectable<T>
    = std::is_aggregate_v<T> && std::is_class_v<T>  // (without P2996)
    && !(is_no_reflect || glaze_t || meta_keys || range || pair_t
         || null_t || str_t || bool_t || tuple_t || func_t || is_specified)
```

With `GLZ_REFLECTION26` (P2996), the `is_aggregate_v` requirement is removed, enabling reflection of types with custom constructors.

`is_no_reflect<T>` lets users opt out by setting `glaze_reflect = false` either on the type itself or in `glz::meta<T>`.

### Wrapper Types

| Type | Purpose |
|------|---------|
| `raw_t<T>` | Write string-like T without quotes |
| `raw_json` / `raw_json_view` | Pre-formed JSON passed through verbatim |
| `basic_text<T>` | Pass-through: reads/writes raw content, skipping JSON parsing |
| `obj<T...>` / `obj_copy<T...>` | Inline anonymous JSON object from variadic key-value pairs |
| `arr<T...>` / `arr_copy<T...>` | Inline anonymous JSON array |
| `merge<T...>` | Merge multiple JSON objects into one |
| `hide<T>` | Exclude field from serialization output |
| `skip` | Skip keyed value during input |
| `file_include` | Allow file inclusion directly into meta objects |
| `array_variant_wrapper<T>` | Serialize variants as `["type", data]` arrays |
| `unexpected_wrapper<T>` | Wraps `glz::expected` errors as `{"unexpected": ...}` |

### Key Utility Functions

- **`get_member(value, element)`** — the universal member accessor: handles member object pointers, member function pointers, invocables, pointer-to-invocable, and pass-through values. This is the single dispatch point for all member access in the library.
- **`member_t<Value, Element>`** — alias for the return type of `get_member`.
- **`skip_member<Opts>(value)`** — returns true if a null optional member should be skipped (when `Opts.skip_null_members` is set).
- **`requires_key<T, Val_T, Opts>(key)`** — determines if a missing key should be an error, with a per-type customization point via `meta<T>::requires_key`.
- **`error_buffer()`** — thread-local `std::string` (256 bytes pre-allocated) for error message formatting; avoids repeated allocations on error paths.
- **`core_t<T>`** — alias for `std::remove_cvref_t<T>`, used pervasively.
- **`conv_sv(value)`** — converts to `sv` (string_view) if possible, used in `array()`/`object()` helpers.
- **`sized_integer_conversion<T>()`** — maps any integral type to its canonical `int32_t`/`uint32_t`/`int64_t`/`uint64_t` counterpart (in `write_chars.hpp` but part of the same semantic layer).

---

## 6. `write_chars.hpp` — Character-Level Output Primitives

### Architecture

`write_chars` is a **tag struct with a single static template method `op`**:

```cpp
struct write_chars {
    template <auto Opts, class B>
    static void op(num_t auto&& value, is_context auto&& ctx, B&& b, auto& ix) noexcept;
};
```

This is Glaze's universal numeric-to-text converter. It:
- Takes a numeric `value`, a context `ctx` (for error reporting), a buffer `b`, and a write index `ix` (passed by reference — advanced in-place).
- Writes the text representation directly into `b` at `b[ix]`, advancing `ix` by the number of characters written.
- Never returns the number of characters written separately — `ix` is updated in-place.

### Buffer Pre-Allocation

For resizable buffers (when not in `write_unchecked` mode):
```cpp
if (const auto k = ix + 64; k > b.size()) b.resize(2 * k);
```
Always reserves 64 bytes for the upcoming number, then 2× growth on top of that.

### Float Writing — Dispatch Tree

```
float/double
├── user float_format (e.g. "{:.2f}")
│   ├── GLZ_USE_STD_FORMAT_FLOAT=1  → std::format_to / std::format_to_n
│   └── GLZ_USE_STD_FORMAT_FLOAT=0  → snprintf (iOS < 16.3 fallback)
├── float_max_write_precision option
│   ├── precision == 8 → cast to double then glz::to_chars
│   └── precision == 4 → cast to float then glz::to_chars
├── is_size_optimized(Opts)         → glz::to_chars<V, OptSize=true> (no 17KB tables)
└── default                         → glz::to_chars(start, value)

float128_t
└── std::to_chars with chars_format::general (gated on LIBCPP availability)
```

**`GLZ_USE_STD_FORMAT_FLOAT`** is a compile-time macro that detects platform float support:
- On libc++ (Apple platforms): checks `_LIBCPP_AVAILABILITY_HAS_TO_CHARS_FLOATING_POINT`.
- On libstdc++ / MSVC: always 1.

### Integer Writing — Dispatch Tree

```
int8_t / uint8_t / int16_t / uint16_t
└── glz::to_chars (small 400B lookup tables)

int32_t / uint32_t / int64_t / uint64_t
├── is_size_optimized → glz::to_chars (400B tables)
└── default           → glz::to_chars_40kb (40KB digit_quads table, faster)

Other integrals (char, wchar_t, bool, etc.)
└── Cast via sized_integer_conversion<V>() then above path
```

The choice between `to_chars` and `to_chars_40kb` is a **speed vs. binary size trade-off**:
- `to_chars_40kb` uses a 40KB precomputed `digit_quads` table for faster int conversion.
- `to_chars` uses ~400B lookup tables — preferred when `is_size_optimized` is set to reduce binary footprint.

### `sized_integer_conversion<T>()`

Normalizes any integral type to one of `int32_t`, `uint32_t`, `int64_t`, `uint64_t`:
```cpp
// Verified with static_assert:
static_assert(std::is_same_v<decltype(sized_integer_conversion<long long>()), int64_t>);
static_assert(std::is_same_v<decltype(sized_integer_conversion<unsigned long long>()), uint64_t>);
```
This avoids combinatorial explosion in the converter dispatch — all integral types collapse to 4 canonical forms.

---

## 7. How the Buffer Abstraction Enables Generic Read/Write Code

The design achieves **zero-overhead polymorphism** through this pattern:

```
Generic write function(auto Opts, auto& ctx, auto& b, auto& ix):
    ensure_space(ctx, b, ix + N)    // calls buffer_traits::ensure_capacity
    b[ix++] = '{';
    ... write fields ...
    flush_buffer(b, ix)             // no-op for plain buffers, flushes for ostream_buffer
    finalize(b, ix)                 // resize std::string; flush remainder for ostream_buffer
```

Every call site is the same. The `if constexpr` branches in `buffer_traits` and in the free functions (`ensure_space`, `flush_buffer`, `refill_buffer`) are resolved **at compile time** — the optimizer sees only the path relevant to the concrete buffer type. No virtual dispatch, no branch misprediction for non-streaming paths.

For **input streaming** (`basic_istream_buffer`):
- The parser reads from `b.data()` up to `b.size()` bytes.
- When it needs more, it calls `refill_buffer(b)`, which shifts remaining data and fetches more from the stream.
- After parsing a value, it calls `consume_buffer(b, bytes)`.

For **output streaming** (`basic_ostream_buffer`):
- The serializer uses `operator[]` with a monotonically increasing `ix`.
- The logical index arithmetic (`ix - flush_offset_`) inside `operator[]` makes streaming transparent to the serializer.
- At safe serialization checkpoints (between array elements or object fields), the serializer calls `flush_buffer(b, ix)` which conditionally ships data if the 50% threshold is hit.

For **plain buffers** (`std::string`, `std::vector<char>`, `std::array`):
- `flush_buffer` and `consume_buffer` are no-ops (compile-time dead code).
- `ensure_space` resizes or checks bounds inline.

---

## 8. Key Implementation Patterns

1. **Traits + `if constexpr` = zero-overhead static polymorphism.** The traits template is specialized per buffer type; all dispatch is at compile time.

2. **2× amortized growth.** Both `buffer_traits::ensure_capacity` and `ensure_space` use `resize(2 * needed)` for `vector_like` types.

3. **Move-only adapters.** Both streaming adapters delete copy ops to prevent stream corruption from accidental duplication.

4. **Monotonic write index (`ix`).** The output path never "rewinds" `ix`. `flush_offset_` in `basic_ostream_buffer` makes this transparent to streaming.

5. **EOF-by-gcount.** `basic_istream_buffer` detects EOF by `gcount() == 0`, not `eofbit`, and aggressively clears `eofbit` when data was returned — a defensive measure for non-standard stream implementations.

6. **Compile-time float format conversion.** `write_chars` converts `std::format` float specs to `printf` format strings at **`consteval` time** (`to_printf_fmt`) for the snprintf fallback path on older Apple platforms.

7. **Normalized integer types.** `sized_integer_conversion<T>()` collapses all integral types to 4 canonical sizes before dispatch, avoiding a combinatorial explosion in the integer writer.

8. **`min_streaming_buffer_size = 512`.** Both streaming adapters enforce this as a compile-time `requires` clause — ensures the buffer is large enough to always hold at least one complete JSON value.

---

## 9. Open Questions

1. **`flush()` granularity.** The 50% threshold in `basic_ostream_buffer::flush()` is hardcoded relative to `DefaultCapacity`. Is there any mechanism for users to call flush explicitly (e.g., after each top-level object)? There is no `force_flush()` method exposed.

2. **`basic_ostream_buffer` physical buffer after flush.** After `flush_offset_` advances, the physical `buffer_` is not compacted — new writes start at `ix - flush_offset_` from the beginning. If `resize(new_size)` is called and `new_size > buffer_.size() + flush_offset_`, the buffer grows. Is there a scenario where this causes the physical buffer to grow unboundedly (e.g., no flush is triggered for a very long time)?

3. **`refill()` invalidates pointers.** The `memmove` in `refill()` shifts data in place and resets `read_pos_` to 0. The documentation warns about pointer invalidation. Is the parser guaranteed to not hold raw pointers across a `refill()` call? This requires careful analysis in the actual parse loop code (not in scope of these files).

4. **`istream_buffer::iterator` and `end()`.** `end()` returns `buffer_.data() + data_end_`, but after a `refill()` call, `data_end_` changes. This means that a range-for loop over an `istream_buffer` is only valid for a single buffer's worth of data before `refill()` is needed. Is this used safely in the parser?

5. **`basic_ostream_buffer::reset()`.** `reset()` sets `flush_offset_ = 0` and `logical_size_ = buffer_.size()` but does **not** flush any unflushed data to the stream. Callers must ensure any needed final flush via `finalize()` before calling `reset()`. Is this clearly documented at call sites?

6. **`write_chars` and `is_size_optimized`** for `float128_t`.** The `float128_t` branch unconditionally uses `std::to_chars` with `chars_format::general`. There is no `is_size_optimized` path for `float128_t`. Is this intentional (only `float` and `double` get the optimized path)?

7. **`common.hpp` does not include buffer-related headers.** There is no cross-dependency between `common.hpp` and `buffer_traits.hpp`. The two layers are intentionally decoupled — `common.hpp` focuses on type semantics, buffer management is separate. This is a clean architectural boundary.
