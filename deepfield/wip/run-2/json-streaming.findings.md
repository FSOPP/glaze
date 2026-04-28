# JSON Streaming & Related Features — Findings
**Domain:** json-streaming  
**Files studied:**
- `include/glaze/json/json_stream.hpp`
- `include/glaze/json/ndjson.hpp`
- `include/glaze/json/lazy.hpp`
- `include/glaze/json/prettify.hpp`
- `include/glaze/json/minify.hpp`

---

## 1. JSON Streaming (`json_stream.hpp`)

### Summary

`json_stream_reader<T, Stream, BufferCapacity>` is a pull-style incremental reader that reads one complete, strongly-typed JSON value at a time from an `std::istream`-compatible source. It is transparent to format: it handles both bare JSON arrays (each object as an element) and NDJSON (one JSON value per line) in the same unified loop because whitespace/newlines are simply skipped before each call to `read_streaming`.

### Key types

| Symbol | Role |
|---|---|
| `json_stream_reader<T, Stream, BufferCapacity>` | Main reader class |
| `ndjson_stream<T, Stream>` | Alias for the same class (emphasis on NDJSON use) |
| `read_json_stream(values, stream)` | Free function: collect all values into a `std::vector<T>` |

### Mechanics

1. **Buffered I/O** — wraps `basic_istream_buffer<Stream, BufferCapacity>` (default 64 KiB). The buffer is lazily refilled from the underlying stream as data is consumed.
2. **Per-call flow** — each call to `read_next(value)`:
   - Calls `skip_whitespace_and_newlines()`, which advances through `' '`, `'\t'`, `'\n'`, `'\r'` and triggers a buffer refill when the current window is exhausted.
   - Delegates to `read_streaming<opts{}>()` for the actual parse.
   - Resets `streaming_context ctx_` for the next value.
3. **Error model** — returns `error_ctx`. `error_code::end_reached` is the expected terminal condition and is treated as success by `read_json_stream`. Any other error code is a real parse error. Once an error is set, `eof_` is latched and further reads are no-ops.
4. **Range-for support** — a nested `iterator` class satisfies `std::input_iterator`. It eagerly fetches the first value on construction and each `operator++` call fetches the next.

### Template parameters

```cpp
template <class T,
          byte_input_stream Stream = std::istream,
          size_t BufferCapacity = 65536>
class json_stream_reader;
```

- `T` — any type supported by `glz::read<JSON>`.
- `Stream` — must satisfy `byte_input_stream`; the default is `std::istream` (covers `ifstream`, `istringstream`, etc.).
- `BufferCapacity` — internal read-ahead size (64 KiB). Tunable for latency vs. syscall frequency trade-off.

### Usage examples

```cpp
// Manual loop
std::ifstream file("events.ndjson");
glz::json_stream_reader<Event> reader(file);
Event ev;
while (!reader.read_next(ev)) {
    process(ev);
}
if (reader.last_error().ec != glz::error_code::end_reached) {
    // real parse error
}

// Range-based for
for (auto&& ev : glz::json_stream_reader<Event>(file)) {
    process(ev);
}

// Collect all into vector
std::vector<Event> all;
auto ec = glz::read_json_stream(all, file);
```

### Performance characteristics

- **Memory-efficient**: Only one value's worth of data needs to be fully parsed at a time; the rest stays in the 64 KiB buffer window.
- **Zero-copy within buffer**: The buffer exposes raw `const char*` data/size directly into the parser; no intermediate `std::string` copies until the buffer is exhausted.
- **Streaming context reset overhead**: A trivial `streaming_context{}` assignment after each value.
- **No format detection**: The caller decides the format (JSON array vs. NDJSON) implicitly — whitespace/newline skipping is transparent.

---

## 2. NDJSON (`ndjson.hpp`)

### Summary

NDJSON (Newline-Delimited JSON, a.k.a. JSON Lines) stores one self-contained JSON value per line, separated by `\n` or `\r\n`. Glaze represents it as a distinct **format tag** (`NDJSON`) and provides specialised `from<NDJSON, T>` / `to<NDJSON, T>` implementations alongside high-level free functions.

### Supported container types

| Container kind | Read (`from`) | Write (`to`) |
|---|---|---|
| `readable_array_t<T>` (e.g. `std::vector`) | ✓ | ✓ via `writable_array_t` |
| `glaze_array_t<T>` or `tuple_t<T>` | ✓ | ✓ |
| `is_std_tuple<T>` | ✓ | ✓ (separate specialisation) |

Each line is parsed as ordinary JSON (`parse<JSON>::op`) — NDJSON only changes the separator logic.

### Read logic (`from<NDJSON, T>`)

For `readable_array_t<T>`:
1. If the iterator is already at end, the container is cleared.
2. For pre-sized containers: reads up to `n` elements, then erases the tail.
3. For `emplace_backable` containers: grows until `it >= end`.
4. Between elements: `read_new_lines()` skips zero or more `\r\n` or bare `\n` newlines.
5. A lone `\r` without a following `\n` is a **syntax error** (`error_code::syntax_error`).

For `glaze_array_t / tuple_t<T>`:
- Uses compile-time `for_each<N>` — each element at a fixed tuple index maps to one NDJSON line.
- Newlines consumed between elements (not before element 0).

### Write logic (`to<NDJSON, T>`)

```
element[0]\nelement[1]\nelement[2]...
```

- Iterates the range, serialising each element with `to<JSON, Value>::op`.
- Inserts a single `'\n'` **between** elements (no trailing newline).
- Tuple/glaze_array variants use `constexpr bool needs_new_line = I < N - 1` to gate the newline dump.

### Free functions

```cpp
// Read
glz::read_ndjson(value, buffer);           // in-place, returns error_ctx
glz::read_ndjson<T>(buffer);               // returns expected<T, error_ctx>
glz::read_file_ndjson(value, "path.ndjson");

// Write
glz::write_ndjson(value, buffer);          // in-place, returns error_ctx
glz::write_ndjson(value);                  // returns expected<std::string, error_ctx>
glz::write_file_ndjson(value, "path.ndjson", buffer);
```

All are thin wrappers over `read<opts{.format = NDJSON}>` / `write<opts{.format = NDJSON}>`.

### Use cases

- Log files, event streams, ML dataset files.
- Streaming from files when combined with `json_stream_reader` (the alias `ndjson_stream<T>` makes this intent explicit).
- Heterogeneous tuple-as-record format when tuple fields map to one line each.

---

## 3. Lazy JSON Parsing (`lazy.hpp`)

### Summary

The lazy parser stores a raw pointer into the original JSON buffer and performs **no upfront structural analysis**. Work is deferred entirely to the point of field access. This contrasts with "semi-lazy" designs that pre-scan the entire document to build an index on load.

### Core types

| Type | Role |
|---|---|
| `lazy_document<Opts>` | Owns the buffer reference, cached root view |
| `lazy_json_view<Opts>` | A pointer into the buffer + progressive scan position |
| `lazy_iterator<Opts>` | Forward iterator over arrays/objects (lazy skip) |
| `indexed_lazy_view<Opts>` | Pre-built index for O(1) random access after one-time scan |
| `indexed_lazy_iterator<Opts>` | Random-access iterator over an indexed view |

### Memory layout of `lazy_json_view` (per docs comment)

```
48 bytes on 64-bit / 24 bytes on 32-bit:
- doc_:       const lazy_document* (8 bytes)
- data_:      const char*          (8 bytes)  ← start of this value
- parse_pos_: const char* mutable  (8 bytes)  ← progressive scan cursor
- key_:       std::string_view     (16 bytes) ← key for iteration context
- error_:     error_code           (4 bytes)
- padding:    4 bytes
```

### Document creation — O(1)

```cpp
auto result = glz::lazy_json(buffer);  // expected<lazy_document<>, error_ctx>
```

- Skips leading whitespace.
- Validates that the first non-whitespace character is a legal JSON start byte.
- **Does not scan further.** The entire document body is untouched until first access.

### Key access — progressive scanning with wrap-around

`lazy_json_view::operator[](std::string_view key)` implements a **two-pass wrap-around** search:

1. **Forward pass**: starts from `parse_pos_` (the position after the last found value) rather than the object start. This enables amortised O(n) total cost when keys are accessed in forward order.
2. **Wrap-around pass**: if the key wasn't found in the forward pass and the search didn't start at the object's beginning, it wraps around and scans from `{` up to where the forward pass started.
3. `parse_pos_` is updated lazily — it records the position of the *value* start, but the skip over that value is deferred until the *next* key lookup.

### Array index access — always O(index)

`lazy_json_view::operator[](size_t index)` always scans from the array start, skipping `index` elements using `detail::skip_value_lazy`.

### Value skipping — `skip_value_lazy`

A lightweight state-machine using `lazy_char_class` lookup tables:

- `"` → delegates to `skip_string_fast` (uses `memchr` for the closing quote, handles escape counting).
- `t`, `f`, `n` → compile-time constant advances (+4, +5, +4).
- `[`, `{` → depth-tracking loop using `lazy_char_class` (quote/open/close/number/default).
- Numbers → advances while `numeric_table[byte]` is true.

### `indexed_lazy_view` — pay once, access many

```cpp
auto idx = doc["items"].index();  // one full scan to record all value_starts_[i]
idx[5];                            // O(1) — just pointer + key_[5]
for (auto& v : idx) { ... }       // O(1) per step
```

- Stores `std::vector<const char*> value_starts_` and for objects `std::vector<std::string_view> keys_`.
- Memory: 8 bytes/element for arrays, 24 bytes/element for objects (pointer + string_view).
- `iterator_category = std::random_access_iterator_tag` — supports arithmetic operators.

### Type-safe extraction

```cpp
// Single-pass deserialization into a struct (more efficient than raw_json + read_json)
MyStruct s;
auto ec = view["payload"].read_into(s);

// Typed scalar extraction (type-checked)
auto name = view["name"].get<std::string>();   // expected<std::string, error_ctx>
auto age  = view["age"].get<int64_t>();

// Raw bytes (for re-parsing elsewhere)
std::string_view raw = view["data"].raw_json();
```

Supported `get<T>` types: `bool`, `std::nullptr_t`, `std::string`, `std::string_view`, `double`, `float`, `int64_t`, `uint64_t`, `int32_t`, `uint32_t`. Any other type triggers a `static_assert`.

### `lazy_json_view` as JSON writer

A `to<JSON, lazy_json_view<Opts>>` specialisation allows a lazy view to be serialised directly back to JSON — it copies the raw bytes from `data_` to the end of the value (computed via `skip_value`) directly with `memcpy`.

### When to use lazy parsing

| Scenario | Recommendation |
|---|---|
| Need only 1–3 fields from a large document | Lazy — avoid deserialising unused fields |
| Accessing fields in document order | Lazy iterator (amortised O(n)) |
| Random key access, many lookups | `indexed_lazy_view` (pay O(n) once) |
| Need all fields | Prefer direct `glz::read_json<MyStruct>` — full parse is faster overall |
| Unknown schema at compile time | Lazy is natural; `raw_json()` for further dispatch |

---

## 4. Prettify (`prettify.hpp`)

### Summary

`prettify_json` transforms compact or ugly JSON into indented, human-readable form. It is a **token-stream reformatter**: it re-emits each token with appropriate surrounding whitespace without reparsing values semantically.

### Core function

```cpp
// In-place (resizable output buffer)
glz::prettify_json(in, out);

// Allocating (returns std::string)
std::string pretty = glz::prettify_json(in);

// With options
glz::prettify_json<glz::opts{.indentation_char = '\t'}>(in, out);
```

JSONC variants (preserves `/* */` comments):
```cpp
glz::prettify_jsonc(in, out);
std::string pretty = glz::prettify_jsonc(in);
```

### Algorithm

The inner `detail::prettify_json` uses a token-dispatch loop driven by a `json_types[uint8_t(*it)]` lookup table. State is tracked with a `std::vector<json_type> state` (depth-indexed, initially size 64, doubles on overflow) and an `int64_t indent` counter.

| Token | Action |
|---|---|
| **String** | `read_json_string` → `dump_maybe_empty` (raw copy) |
| **Number** | `read_json_number` → `dump_not_empty` |
| **Null / Bool** | hardcoded `"null"` / `"true"` / `"false"` |
| **Colon** | emits `": "` or `":\t"` (tab mode) |
| **Comma** | emits `,` then newline+indent (object) or space/tab (array, unless `new_lines_in_arrays`) |
| **`[`** | emits `[`, bumps indent, records `Array_Start`, optional newline |
| **`]`** | decrements indent, optional newline before `]` if non-empty array |
| **`{`** | emits `{`, bumps indent, records `Object_Start`, newline if non-empty |
| **`}`** | decrements indent, newline before `}` if non-empty object |
| **Comment** | preserved if `Opts.comments`, otherwise falls through to whitespace skip |
| **Whitespace** | skipped |

### Indentation options (compile-time `Opts`)

| Option | Effect |
|---|---|
| `opts::indentation_char` | `' '` (default) or `'\t'` |
| `opts::indentation_width` | Number of spaces per level (default typically 3) |
| `opts::new_lines_in_arrays` | If true, array elements also get newline+indent |
| `opts::comments` | If true, `/* */` JSONC comments are preserved in output |

Indentation is generated at compile time via `append_new_line<use_tabs, indent_width>` — the indentation character and width are template parameters, so the loop body is specialised at compile time.

### Output sizing

The public wrapper pre-allocates `in.size() * 2` bytes in the output buffer and then `resize(ix)` trims the result. Worst-case expansion depends on nesting depth and indentation width.

### Error handling

Prettify errors (unmatched brackets, negative indent) are handled internally via `ctx.error`, but the public API does **not return** an error — "errors should not happen on auto-generated JSON". Use `detail::prettify_json` if you need the `error_ctx`.

---

## 5. Minify (`minify.hpp`)

### Summary

`minify_json` strips all insignificant whitespace from JSON, producing the most compact valid representation. The output is **never larger than the input**, which allows the implementation to use unchecked (no-resize-check) `dump<false>` calls.

### Core function

```cpp
// In-place (input is resizable — padded in-place)
glz::minify_json(in, out);

// Allocating
std::string mini = glz::minify_json(in);

// JSONC variant (preserves /* */ comments)
glz::minify_jsonc(in, out);
```

### Algorithm

Same token-dispatch loop structure as prettify. Key differences:

1. **No indent counter or state stack.**
2. **Whitespace skipping** uses two helpers:
   - `skip_whitespace()` — simple loop over `whitespace_table`.
   - `skip_expected_whitespace()` — pattern-learning optimisation: records `ws_start` and `ws_size` from the previous whitespace run and uses `skip_matching_ws()` to fast-skip the same pattern if it recurs (predictable indentation in pretty-printed input).
3. **Unchecked dumps** (`dump<false>`) — safe because minification cannot increase byte count.
4. **Padding trick**: the input buffer is temporarily extended by `padding_bytes`, a padded-read iterator is used (avoids per-character bounds checks), then the buffer is shrunk back.

| Token | Output |
|---|---|
| String | raw string (no change) |
| Number | raw number |
| Null/Bool | `"null"` / `"true"` / `"false"` |
| Colon | `':'` (no surrounding space) |
| Comma | `','` (no following space) |
| `[` / `]` / `{` / `}` | single character, no newlines |
| Comment | kept if `Opts.comments`, else syntax error |
| Whitespace | silently dropped |

### Performance characteristics

- **In-place safe**: output is always ≤ input size; the implementation exploits this to skip bounds checking on output writes.
- **Pattern-learning whitespace skip**: `skip_expected_whitespace` can skip entire indentation blocks in O(1) when the whitespace pattern repeats (typical for prettified JSON with uniform indentation).
- **No allocation for output**: caller provides the buffer; the resizable variant resizes only once to `in.size()`, then trims.
- **Padding bytes**: avoids branch-heavy per-byte bounds checks in the hot loop.

---

## Cross-cutting observations

### Shared infrastructure

Both prettify and minify depend on `glaze/json/json_format.hpp` which defines:
- `json_type` enum and `json_types[256]` dispatch table.
- `read_json_string`, `read_json_number`, `read_jsonc_comment` — raw token extractors.
- `append_new_line`, `dump_maybe_empty`, `dump_not_empty`.

The lazy parser's skip routines (`skip_string_fast`, `skip_value_lazy`) are independent of the `json_types` table, instead using a separate `lazy_char_class[256]` and `numeric_table[256]`.

### Compile-time option propagation

All five facilities use `auto Opts = opts{}` as an NTTP (non-type template parameter). Options like `null_terminated`, `comments`, `indentation_char`, `indentation_width`, `new_lines_in_arrays` are baked in at compile time, eliminating runtime branches in hot loops.

### Error handling philosophy

| Facility | Error returned? | Rationale |
|---|---|---|
| `json_stream_reader` | Yes (`error_ctx`) | Live stream; errors are expected |
| `read_ndjson` / `write_ndjson` | Yes (`error_ctx`) | User input |
| `lazy_json` / `lazy_json_view` | Yes (`error_ctx` / `error_code`) | User input |
| `prettify_json` (public) | **No** | "Should not happen on auto-generated JSON" |
| `minify_json` (public) | **No** | Same rationale |

---

## Open Questions

1. **`streaming_context` reset on each value** — `ctx_ = streaming_context{}` is done after every successful `read_next`. What state does `streaming_context` carry and is there any cost to resetting it (e.g. for long-lived contexts that cache something)?

2. **Wrap-around key search and duplicate keys** — if an object has duplicate keys, the progressive scan may return the *second* occurrence if it has already advanced past the first. Is this intentional or undefined behaviour?

3. **`skip_value_lazy` for `'t'`, `'f'`, `'n'`** — advances by fixed constants (+4, +5, +4) without validating the remaining bytes. Malformed literals like `"tru"` or `"nul"` would silently advance past the end. Is this acceptable under the "valid input" contract?

4. **NDJSON trailing newline** — write does not emit a trailing `\n` after the last element. Some tools require it. Is there an option or should callers append manually?

5. **`prettify_json` output sizing** — the pre-allocation of `in.size() * 2` may be insufficient for deeply-nested JSON with wide indentation. Is there an overflow check, or can `dump` silently truncate?

6. **`indexed_lazy_view` key lookup** — `operator[](std::string_view key)` is O(n) linear search over `keys_`. For large objects (hundreds of keys) a sorted index or hash map might be worth it. Is there a planned upgrade?

7. **`lazy_json_view` copy semantics and `parse_pos_`** — copies of a view share the same `data_` pointer but `parse_pos_` is not shared (no mutex). Concurrent access from multiple threads would cause a data race on `parse_pos_`. Is `lazy_json_view` documented as non-thread-safe?

8. **`minify_json` JSONC comment handling** — if `Opts.comments` is false and a comment is encountered, the code falls through to `default:` which sets `error_code::syntax_error`, but the public API suppresses the error. Is silent truncation or a silent error the intended behaviour for non-JSONC input with comments?
