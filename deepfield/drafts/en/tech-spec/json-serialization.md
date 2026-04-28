# Technical Specification: JSON Serialization

**Project:** glaze  
**Domain:** json-serialization  
**Source runs:** Run 2 (json-read-path, json-advanced-features, json-streaming)  
**Status:** Draft

---

## 1. Overview

Glaze's JSON layer is built for maximum throughput. It uses **no separate lexer** — the parser dispatches directly on the first byte of each token. All structural operations (struct field lookup, number parsing, string scanning) are implemented with hand-tuned techniques: compile-time perfect hash maps, SWAR (SIMD Within A Register) 8-byte scan, and Eisel-Lemire float parsing.

The JSON subsystem lives in `include/glaze/json/` and covers:

| Area | Files | Description |
|------|-------|-------------|
| **Read path** | `read.hpp`, `json_concepts.hpp` | Parsing from string/stream into C++ objects |
| **Write path** | `write.hpp` | Serializing C++ objects to JSON string/stream |
| **Advanced** | `schema.hpp`, `json_ptr.hpp`, `json_patch.hpp`, `generic.hpp` | Schema gen, JSON Pointer, JSON Patch, dynamic JSON |
| **Streaming** | `json_stream.hpp`, `ndjson.hpp`, `lazy.hpp` | NDJSON, streaming reads, lazy views |
| **Utility** | `prettify.hpp`, `minify.hpp` | Format transformation |

---

## 2. Read Path Architecture

### 2.1 Scanner — No Separate Lexer

The parser does not tokenize upfront. It switches directly on `*it` (the current character) at every decision point:

```cpp
switch (*it) {
    case '"':  // string
    case '{':  // object
    case '[':  // array
    case 't':  // true
    case 'f':  // false
    case 'n':  // null
    default:   // number
}
```

This eliminates one pass over the input and keeps the hot path inside a single function's instruction cache footprint.

### 2.2 Struct Field Dispatch — Compile-Time Perfect Hash

For struct deserialization, glaze generates a **compile-time perfect hash** for each struct type via `hash_info<T>`:

```cpp
// Compile time:
constexpr auto info = hash_info<MyStruct>{};
// info.table: flat array of (hash → field index) entries

// Runtime:
const auto key_hash = glz::hash(key_sv);
const auto field_idx = info.table[key_hash % info.N];
```

Properties:
- Hash table is a `constexpr` array embedded in read-only data — zero heap allocation
- Collision resolution is baked in at compile time (perfect hash, no runtime probing)
- Field not found → controlled by `opts.error_on_unknown_keys`

### 2.3 String Scanning — SWAR 8-Byte Technique

Quote and escape scanning uses SWAR (SIMD Within A Register): reads 8 bytes at once via `uint64_t` load and tests all bytes simultaneously using bitwise tricks:

```cpp
// Detect any '"' or '\\' in 8 bytes at once:
uint64_t chunk;
memcpy(&chunk, ptr, 8);
uint64_t has_quote  = has_value(chunk, '"');
uint64_t has_escape = has_value(chunk, '\\');
if (!(has_quote | has_escape)) { ptr += 8; continue; }
```

This is a portable fallback (no SSE/NEON intrinsics required); actual SIMD (`simd/`) provides a further uplift on supported hardware.

### 2.4 Number Parsing

- **Integers**: Custom `glz::atoi` — branchless, no locale, no sign of `strtol`
- **Floats**: `fast_float` library using the Eisel-Lemire algorithm — round-trip accurate, typically 2–4× faster than `strtod`

### 2.5 Null-Terminated Fast Mode

When `opts.null_terminated = true` (the default), the parser omits bounds checks on every iterator advance — the null terminator `\0` acts as a sentinel. This is the main source of glaze's headline parse speed numbers.

For non-null-terminated input (e.g., `std::string_view` over a substring), bounds checks are re-enabled at a small cost.

### 2.6 Unknown Key Handling

Three behaviors controlled by `opts`:

| Option | Behavior |
|--------|---------|
| `error_on_unknown_keys = true` (default) | Parse error returned |
| `error_on_unknown_keys = false` | Unknown key and its value skipped |
| `glz::meta<T>::unknown_read` set | Value routed to that handler (e.g., store in `std::map`) |

### 2.7 Partial Read

`opts.partial_read = true` stops deserialization when all registered fields have been filled. The parser returns `error_code::partial_read_complete` (a non-error sentinel) without consuming the remainder of the JSON. Useful for headers or preamble extraction.

---

## 3. Write Path Architecture

The write path mirrors the read path's dispatch-on-type structure. Key behaviors:

- **`skip_null_members = true`** (default): null optional/pointer fields are omitted from output
- **`prettify = true`**: emits indented output; indent width controllable via opts
- **`minified = true`**: asserts input will be minified (enables faster read on pre-minified data; doesn't affect write)
- NTTP propagation means `write<{.prettify=true}>` and `write<{.prettify=false}>` are entirely separate compiled functions — no runtime branching

---

## 4. JSON Schema Generation

**File:** `schema.hpp`  
**Spec:** JSON Schema Draft 2020-12

### 4.1 Features

- Full `$defs` / `$ref` support for recursive or reused types
- Single-use `$ref` inlining: if a `$ref` target appears only once, glaze inlines it instead of emitting `$defs`
- Derives titles, descriptions, and constraints from `glz::meta<T>` annotations
- `required` array populated from non-optional fields
- `additionalProperties: false` when `error_on_unknown_keys` is set

### 4.2 Usage

```cpp
auto schema = glz::json_schema<MyType>();
// Returns std::string containing the JSON Schema document
```

---

## 5. JSON Pointer (RFC 6901)

**File:** `json_ptr.hpp`

### 5.1 Compile-Time Navigation

```cpp
// Access via compile-time pointer:
constexpr auto ptr = glz::json_ptr<"/name">{};
auto& name = glz::get<ptr>(obj);  // reference to obj.name
```

### 5.2 Runtime Navigation

```cpp
std::string_view pointer = "/users/0/name";
glz::set(obj, pointer, "Alice");  // runtime set
auto val = glz::get<std::string>(obj, pointer);  // runtime get
```

### 5.3 Pointer Arithmetic

- `/` is the separator (RFC 6901 compliant)
- `~0` escapes `~`, `~1` escapes `/`
- Array indices are numeric strings: `/items/3`

---

## 6. JSON Patch (RFC 6902)

**File:** `json_patch.hpp`

### 6.1 Supported Operations

All 6 RFC 6902 operations:

| Op | Behavior |
|----|---------|
| `add` | Insert at pointer; append to array if index is `-` |
| `remove` | Remove value at pointer |
| `replace` | Remove + add (atomic) |
| `move` | Copy from `from`, remove `from` |
| `copy` | Copy from `from` |
| `test` | Compare value at pointer; patch fails if mismatch |

### 6.2 Atomic Mode

By default, patches are applied one operation at a time. With atomic mode enabled, the entire patch either succeeds or the original document is restored.

### 6.3 Array Remove Order

Multiple removes in a single patch are applied back-to-front (highest index first) to avoid index shifting bugs.

---

## 7. Dynamic / Generic JSON

**File:** `generic.hpp`

### 7.1 `glz::generic` Type

```cpp
using glz::generic = std::variant<
    std::nullptr_t,
    bool,
    /* number mode */ double | int64_t | uint64_t | std::monostate,
    std::string,
    std::vector<glz::generic>,
    std::map<std::string, glz::generic>
>;
```

Three number representation modes (selected at construction):
- `double` — all numbers as IEEE 754 double
- `int64_t` / `uint64_t` — lossless integer representation when possible
- `std::monostate` — raw number stored as string (preserves exact text)

### 7.2 Deprecation Note

The older `glz::json_t` type is deprecated in favor of `glz::generic`.

---

## 8. Streaming and Lazy Views

### 8.1 `json_stream_reader<T>`

Pull-style streaming deserialization:

```cpp
glz::json_stream_reader<MyObj> reader{input_stream};
for (auto& obj : reader) {
    // process each object as it's deserialized
}
```

- 64 KB internal buffer; refills from stream automatically
- Supports range-for iteration
- Stops on EOF or parse error (error accessible after loop)

### 8.2 NDJSON

Newline-delimited JSON (`\n` as record separator):

```cpp
// Write NDJSON
glz::write_ndjson(objects, output);

// Read NDJSON
auto ec = glz::read_ndjson(objects, input);
```

Rules:
- `\n` separates records; no trailing newline on write
- `\r` alone is a syntax error (must be `\r\n` or just `\n`)
- Empty lines are skipped on read

### 8.3 `lazy_json`

Zero-copy lazy wrapper over a JSON object string:

```cpp
glz::lazy_json lazy{json_string_view};
auto name = lazy["name"];  // O(1) construction, scans on access
```

- O(1) construction
- Key lookup: linear scan through the JSON text (wrap-around, starts at last accessed position)
- Does not parse or copy the JSON until a key is accessed

### 8.4 `indexed_lazy_view`

Pre-indexed lazy view for repeated random access:

```cpp
glz::indexed_lazy_view view{json_string_view};
// O(n) upfront: scans all keys and records their positions
auto name = view["name"];  // O(1) thereafter
```

---

## 9. Format Utilities

### 9.1 `prettify_json`

Reformats JSON text with indentation:

```cpp
std::string pretty = glz::prettify_json(minified_json);
```

- Token-stream reformatter (not a full parse)
- Indent character and width configurable as compile-time parameters
- Output is always valid JSON if input is valid JSON

### 9.2 `minify_json`

Strips all whitespace from JSON text:

```cpp
std::string compact = glz::minify_json(pretty_json);
```

- Output size ≤ input size (always)
- Uses pattern-learning whitespace skip: after seeing a run of whitespace-free tokens, switches to an optimistic fast path

---

## 10. Performance Characteristics

| Operation | Technique | Effect |
|-----------|-----------|--------|
| Struct field lookup | Compile-time perfect hash | O(1), no std::map overhead |
| String scanning | SWAR 8-byte | 8× throughput vs. byte-by-byte |
| Float parsing | Eisel-Lemire | ~2–4× vs. `strtod` |
| Integer parsing | Custom `glz::atoi` | Branchless, locale-free |
| Null-terminated input | No bounds checks | Eliminates iterator check overhead |
| Options | NTTP instantiation | Zero runtime dispatch per option |
| Buffer growth | 2× amortized | O(n) total allocation cost |

---

## 11. Key Invariants

1. **No heap allocation during parsing** for fixed-size structs: all struct deserialization goes through the compile-time perfect hash table in read-only data.

2. **Round-trip fidelity for floats**: `fast_float` (Eisel-Lemire) guarantees `parse(format(x)) == x` for all finite IEEE 754 doubles.

3. **Format operations do not throw**: all errors propagate via `error_ctx` return value.

4. **Null-terminated mode is opt-out, not opt-in**: the default enables the fast path; opt out with `opts.null_terminated = false` when working with unterminated string views.

5. **`lazy_json` and `indexed_lazy_view` do not copy input**: they hold a `std::string_view` — the caller must ensure the input outlives the view.
