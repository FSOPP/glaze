# Core Error System — Deep Field Findings

**Domain:** `core-error-system`
**Files studied:**
- `include/glaze/core/context.hpp`
- `include/glaze/core/error_category.hpp`
- `include/glaze/core/std_error_code.hpp`

---

## 1. Error Handling Philosophy

Glaze uses a **value-based, zero-overhead error propagation** model rather than exceptions. The core design principles are:

- **No exceptions thrown** in the core parsing/serialisation path. Errors are communicated through return values.
- **`error_ctx`** is the primary error carrier returned from read/write operations — a small struct holding a byte count and an error code.
- **`context`** is an internal runtime state object threaded through parsing — it records the same error plus additional bookkeeping (depth, file path, scratch buffer).
- **`std::error_code` integration is opt-in**: the `std_error_code.hpp` header is deliberately kept separate due to its ~34 KB binary size cost, making it unsuitable for embedded targets by default.
- **`expected<T, E>` is not defined in these files** (see open questions below), but `error_ctx` is clearly designed to be the `E` side of such a pattern.
- The enum is `uint32_t`-backed and registered with `glz::meta` for **reflective serialisation** — error codes can be serialised to/from their string names.

---

## 2. Complete Error Code List

Defined in `glz::error_code` (`enum struct error_code : uint32_t`).

### 2a. REPE-Compliant Codes (Protocol / RPC layer)

| Code | Meaning |
|------|---------|
| `none` | No error — success. Value `0`. |
| `version_mismatch` | Protocol/format version does not match expected. |
| `invalid_header` | Malformed or unexpected header data. |
| `invalid_query` | A query (e.g., RPC method query) is malformed. |
| `invalid_body` | The body of a request/message is malformed. |
| `parse_error` | Generic parse failure (catch-all within REPE group). |
| `method_not_found` | RPC method name not registered or found. |
| `timeout` | Operation exceeded allowed time. |
| `send_error` | Failed to send data (network/IO). |
| `connection_failure` | Could not establish or maintain a connection. |

### 2b. Non-Error Sentinel Codes

| Code | Meaning |
|------|---------|
| `end_reached` | **Not an error.** Signals the end of a non-null-terminated input buffer. Used to short-circuit reading gracefully. |
| `partial_read_complete` | **Not an error.** Signals a partial read has finished successfully; used for short-circuiting partial reads. |

### 2c. Input / Data Format Errors

| Code | Meaning |
|------|---------|
| `no_read_input` | No data was provided to read. |
| `data_must_be_null_terminated` | The parser requires a null-terminated buffer but none was given. |
| `parse_number_failure` | Could not parse a numeric value from input. |
| `expected_brace` | Parser expected `{` or `}` but found something else. |
| `expected_bracket` | Parser expected `[` or `]` but found something else. |
| `expected_quote` | Parser expected a `"` delimiter. |
| `expected_comma` | Parser expected a `,` separator. |
| `expected_colon` | Parser expected `:` in a key-value pair. |
| `exceeded_static_array_size` | Input data exceeds the compile-time fixed array size. |
| `exceeded_max_recursive_depth` | Nesting depth exceeded `max_recursive_depth_limit` (256). |
| `unexpected_end` | Input ended prematurely (truncated data). |
| `expected_end_comment` | A comment was opened but never closed. |
| `syntax_error` | Generic/catch-all syntax violation. |
| `unexpected_enum` | An enum value not matching any known enumerator was encountered. |

### 2d. Type / Schema Mismatch Errors

| Code | Meaning |
|------|---------|
| `attempt_const_read` | Attempted to write into a `const`-qualified field. |
| `attempt_member_func_read` | Attempted to deserialise into a member function (not a data field). |
| `attempt_read_hidden` | Tried to read a field marked as hidden/internal. |
| `invalid_nullable_read` | Invalid data provided for a nullable (`std::optional`-like) field. |
| `invalid_variant_object` | Object data cannot be interpreted as any variant alternative. |
| `invalid_variant_array` | Array data cannot be interpreted as any variant alternative. |
| `invalid_variant_string` | String data cannot be interpreted as any variant alternative. |
| `no_matching_variant_type` | No variant alternative matches the incoming data type. |
| `expected_true_or_false` | A boolean field received something other than `true`/`false`. |
| `constraint_violated` | A user-defined or structural constraint was not satisfied. |

### 2e. Key / Field Name Errors

| Code | Meaning |
|------|---------|
| `key_not_found` | A required key was not present in the input. |
| `unknown_key` | An input key has no matching field in the target type (strict mode). |
| `missing_key` | A mandatory key was absent from the object. |

### 2f. String / Escape Errors

| Code | Meaning |
|------|---------|
| `invalid_flag_input` | A bitflag or flag-type field received an unrecognised token. |
| `invalid_escape` | An invalid escape sequence was encountered in a string. |
| `u_requires_hex_digits` | A `\u` escape did not follow with 4 hex digits. |
| `unicode_escape_conversion_failure` | The `\uXXXX` sequence could not be converted to UTF-8/UTF-32. |

### 2g. Serialisation Output Errors

| Code | Meaning |
|------|---------|
| `dump_int_error` | Failed to serialise an integer value. |

### 2h. File I/O Errors

| Code | Meaning |
|------|---------|
| `file_open_failure` | Could not open the specified file. |
| `file_close_failure` | Could not close a file handle. |
| `file_include_error` | Error while processing a file-include directive. |
| `file_extension_not_supported` | The file extension is not a recognised format. |
| `could_not_determine_extension` | The file extension could not be inferred from the path. |

### 2i. JSON Pointer / Path Access Errors

| Code | Meaning |
|------|---------|
| `nonexistent_json_ptr` | A JSON pointer path does not exist in the document. |
| `get_wrong_type` | A JSON pointer resolved to a node of unexpected type. |
| `seek_failure` | Failed to navigate/seek to the target location. |

### 2j. API / Runtime Errors

| Code | Meaning |
|------|---------|
| `cannot_be_referenced` | An element cannot be used by reference (e.g., non-addressable temporaries). |
| `invalid_get` | An invalid `glz::get` access was attempted. |
| `invalid_get_fn` | An invalid function-style get accessor was invoked. |
| `invalid_call` | An RPC/method call was invalid. |
| `invalid_partial_key` | A partial key path was malformed. |
| `name_mismatch` | A name comparison during lookup failed. |
| `array_element_not_found` | A specified array index/element was not found. |

### 2k. Distribution / Statistical Errors

| Code | Meaning |
|------|---------|
| `elements_not_convertible_to_design` | Data elements cannot be converted to the design schema. |
| `unknown_distribution` | A distribution type name was not recognised. |
| `invalid_distribution_elements` | The distribution's element data is invalid. |

### 2l. Network / Host Errors

| Code | Meaning |
|------|---------|
| `hostname_failure` | DNS/hostname resolution failed. |

### 2m. Includer / Plugin Errors

| Code | Meaning |
|------|---------|
| `includer_error` | A custom includer callback returned an error. |

### 2n. Feature Support

| Code | Meaning |
|------|---------|
| `feature_not_supported` | A requested operation or feature is not available. |

### 2o. JSON Pointer Errors (RFC 6901)

| Code | Meaning |
|------|---------|
| `invalid_json_pointer` | Malformed JSON pointer syntax (e.g., `~` at end, `~2` not followed by valid token). |

### 2p. JSON Patch Errors (RFC 6902)

| Code | Meaning |
|------|---------|
| `patch_test_failed` | A JSON Patch `test` operation found the value did not match. |

### 2q. Buffer / Length Errors

| Code | Meaning |
|------|---------|
| `buffer_overflow` | A write operation would exceed the fixed buffer's capacity. |
| `invalid_length` | A length value exceeds an allowed limit (buffer size or user-configured max). |

**Total codes: 68** (including `none`, `end_reached`, and `partial_read_complete`).

---

## 3. The `error_ctx` Type — Structure and Semantics

```cpp
struct error_ctx final {
    size_t count{};                         // Bytes processed (read or written)
    error_code ec{};                        // Error code (none on success)
    std::string_view custom_error_message{}; // Optional human-readable message

    operator bool() const noexcept { return ec != error_code::none; }
    bool operator==(const error_code e) const noexcept { return ec == e; }
};
```

### Fields

| Field | Type | Purpose |
|-------|------|---------|
| `count` | `size_t` | Number of bytes successfully read or written before the error (or total on success). Useful for pinpointing the error location in the input stream. |
| `ec` | `error_code` | The primary error discriminant. `none` (value `0`) means success. |
| `custom_error_message` | `std::string_view` | A non-owning view of a human-readable message. May be empty. **Non-owning** — the underlying string must outlive the `error_ctx`. |

### Semantics

- **Boolean conversion** (`operator bool`) returns `true` when there **is** an error — consistent with `std::error_code` conventions.
- **Equality** with `error_code` allows pattern matching: `if (result == glz::error_code::key_not_found)`.
- `error_ctx` is `final` — not meant to be subclassed.
- It is a **value type** (trivially constructible from `{}`).

---

## 4. The `context` Type — Internal Runtime State

```cpp
struct context {
    error_code error{};
    std::string_view custom_error_message;
    uint32_t depth{};         // Nesting depth; also used for stack overflow protection
    std::string current_file; // Top-level file path being processed
    std::string scratch{};    // Reusable scratch buffer for key lookup etc.
};
```

### Purpose and Design

`context` is the **internal runtime state** threaded through the recursive parser. It is **not** the user-facing return value — that role belongs to `error_ctx`.

| Field | Purpose |
|-------|---------|
| `error` | Accumulated error code during parsing; set on first error. |
| `custom_error_message` | Non-owning view for detailed diagnostics. |
| `depth` | Tracks current recursion depth; checked against `max_recursive_depth_limit = 256` to prevent stack overflows. Also drives indentation in pretty-printing. |
| `current_file` | Owns the file path string; used when processing file-include directives. |
| `scratch` | Owning `std::string` reused across parsing steps to avoid repeated allocations (e.g., for key normalisation). |

### `is_context` Concept

```cpp
template <class T>
concept is_context = requires(T& ctx) {
    { ctx.error } -> std::same_as<error_code&>;
    { ctx.depth } -> std::same_as<uint32_t&>;
};
```

Parser templates accept any type satisfying `is_context`, allowing users to **extend the context** by inheriting from `glz::context`.

### Not `final`

`context` is explicitly **not** marked `final`. `streaming_context` (mentioned in a comment) inherits from it to add streaming-specific state.

---

## 5. Runtime Constraint Extension via Concepts

Users can inherit from `glz::context` and add optional constraint fields. The library uses `if constexpr` on these concepts to conditionally enforce limits — **zero binary overhead** when unused.

| Concept | Field Required | Purpose |
|---------|----------------|---------|
| `has_runtime_max_string_length` | `ctx.max_string_length` (→ `size_t`) | Limits string length during parsing |
| `has_runtime_max_array_size` | `ctx.max_array_size` (→ `size_t`) | Limits array element count |
| `has_runtime_max_map_size` | `ctx.max_map_size` (→ `size_t`) | Limits map/object key count |
| `has_runtime_allocate_raw_pointers` | `ctx.allocate_raw_pointers` (→ `bool`) | Controls allocation of raw pointer members |

Example pattern from the docs:
```cpp
struct my_context : glz::context {
    size_t max_string_length = 1024;
    size_t max_array_size = 100;
    size_t max_map_size = 50;
    bool allocate_raw_pointers = false;
};
```
Violations of these constraints produce `error_code::constraint_violated` or `error_code::invalid_length`.

---

## 6. `std::error_code` Integration — `std_error_code.hpp`

### The `glaze_error_category`

```cpp
struct glaze_error_category : public std::error_category {
    const char* name() const noexcept override { return "glaze"; }
    std::string message(int ev) const override {
        return {meta<error_code>::keys[uint32_t(ev)]};
    }
};

inline glaze_error_category error_category{};
inline std::error_code make_error_code(error_code e) {
    return {static_cast<int>(e), error_category};
}
```

### ADL Integration

```cpp
namespace std {
    template <>
    struct is_error_code_enum<glz::error_code> : true_type {};
}
```

This enables **implicit conversion** from `glz::error_code` to `std::error_code` via ADL — the standard `make_error_code` overload is found automatically.

### Binary Size Note

The header explicitly documents a **~34 KB binary overhead** caused by:
- The inline global `error_category` variable with a `std::error_category` vtable.
- The DATA segment page-alignment overhead this forces.

This is why it is a **separate, opt-in header** rather than included by default. Users on embedded or size-constrained targets should omit it.

### Message Encoding

`message()` delegates to `glz::meta<error_code>::keys` — the reflective string array defined in `error_category.hpp`. This means **all error code names are self-describing** when the std integration is active (e.g., `"unknown_key"`, `"buffer_overflow"`).

---

## 7. Error Code Reflection via `glz::meta`

`error_category.hpp` defines:
```cpp
template <>
struct glz::meta<glz::error_code> {
    static constexpr sv name = "glz::error_code";
    static constexpr std::array keys{...};   // string names, parallel to:
    static constexpr std::array value{...};  // enum values
};
```

This registration allows:
- **Serialisation of error codes** to/from JSON as their string names.
- **`std::error_code::message()`** to return meaningful names (via `std_error_code.hpp`).
- Potential future tooling: exhaustive listing, documentation generation, protocol specs.

The `keys` and `value` arrays are declared parallel and must remain in sync manually — a potential source of bugs if new codes are added without updating both.

---

## 8. How Errors Surface to Users

### Primary Path: Return Value (`error_ctx`)

Read/write functions return `error_ctx` (or a type containing it). The user checks:

```cpp
auto result = glz::read_json(obj, input);
if (result) {
    // result.ec != none → error
    // result.count → bytes processed
    // result.custom_error_message → optional detail
}
// Or:
if (result == glz::error_code::unknown_key) { ... }
```

### Secondary Path: `expected<T, E>`

While `expected<T, E>` is not defined in these three files, `error_ctx` is clearly shaped to be the `E` type in an `expected`-like return. The `count` field provides byte-offset diagnostics. These files do not define `glz::expected` — it likely lives elsewhere in the library.

### Internal Path: `context::error`

During recursive parsing, the parser sets `ctx.error` inline. The recursive calls typically bail early when `ctx.error != none`. At the top level, the final `ctx.error` is packaged into the returned `error_ctx`.

### No Exception Path

There is no `try`/`catch` or exception-throwing in these files. The design explicitly avoids exceptions for the hot path.

---

## 9. Error Recovery Mechanisms

From these files alone:

1. **`end_reached` and `partial_read_complete`** — two sentinel codes that are explicitly "non-error" (documented inline). They allow callers to distinguish "there is genuinely nothing more to read" from a true error.
2. **`count` field in `error_ctx`** — the number of bytes processed before failure allows a caller to resume from a known-good point in streaming scenarios.
3. **`depth` field in `context`** — allows the parser to detect stack overflow risk before it occurs, returning `exceeded_max_recursive_depth` gracefully instead of crashing.
4. **`scratch` buffer in `context`** — reused across calls, reducing allocations; not recovery per se, but defensive resource management.
5. **No rollback mechanism** is visible in these files. The library appears to be fail-fast (set error, stop processing) rather than error-recovering.

---

## 10. Design Patterns Observed

| Pattern | Implementation |
|---------|---------------|
| **Value-based error propagation** | `error_ctx` returned by value; no exceptions. |
| **Sentinel codes disguised as errors** | `end_reached`, `partial_read_complete` — valid terminal states named in the error enum. |
| **Opt-in std interop** | `std_error_code.hpp` header; incurs binary overhead only when explicitly included. |
| **Reflective enum** | `glz::meta<error_code>` maps codes ↔ strings for serialisation and diagnostics. |
| **Extensible context via concepts** | `is_context` + `has_runtime_*` concepts; zero-overhead when extensions absent. |
| **Non-owning diagnostic strings** | `std::string_view custom_error_message` — cheap to pass, requires caller to manage lifetime. |
| **`depth` dual purpose** | Same field drives both pretty-print indentation and recursion overflow detection. |

---

## 11. Open Questions

1. **Where is `glz::expected<T, E>` defined?** These files imply an `expected`-style API but do not define it. Is it `tl::expected`, `std::expected` (C++23), or a custom wrapper?
2. **How is `error_ctx` populated from `context`?** The conversion from the internal `context::error` to the returned `error_ctx` is not in these files — likely in a common read/write dispatcher.
3. **Thread safety of `glaze_error_category`?** The inline global `error_category` is written to once at program startup; `std::error_category` is thread-safe by the standard — but worth confirming with the vtable under heavy concurrent use.
4. **`keys`/`value` sync risk:** The `meta` specialisation uses two parallel `constexpr std::array`s. A `static_assert(keys.size() == value.size())` would guard against out-of-sync additions.
5. **`custom_error_message` lifetime:** The `std::string_view` in both `error_ctx` and `context` has no lifetime guarantee beyond the buffer it points into. Any async use of an `error_ctx` after the source string is destroyed would be a dangling reference.
6. **`partial_read_complete` semantics:** Documented as "short-circuiting partial reads" but no further detail is available in these files. The exact trigger condition is an open question.
7. **REPE protocol:** The first group of error codes is explicitly "REPE compliant" — this is an RPC protocol used by Glaze. The exact REPE spec is external to these files.
