# Technical Specification: Core Infrastructure

**Project:** glaze  
**Domain:** core-infrastructure  
**Source runs:** Run 1 (core-opts-system, core-reflection-meta, core-error-system, core-buffer-io, core-concepts-traits)  
**Status:** Draft

---

## 1. Overview

Glaze's core infrastructure is a set of **compile-time-only** subsystems that underpin every serialization format the library supports. Nothing in `include/glaze/core/` has runtime state except the error/context objects that pass through individual read/write calls. All policy decisions — buffer type, format, null-termination, pretty-printing — are encoded in C++ types and resolved entirely at compile time through Non-Type Template Parameters (NTTPs).

The core is organized into five orthogonal layers:

| Layer | Files | Responsibility |
|-------|-------|----------------|
| **Options** | `opts.hpp`, `optimization_level.hpp` | Format + behavior compile-time flags |
| **Reflection** | `meta.hpp`, `reflect.hpp`, `custom_meta.hpp` | Struct field registration and discovery |
| **Error** | `context.hpp`, `error_category.hpp` | Value-based error propagation |
| **I/O** | `buffer_traits.hpp`, `istream_buffer.hpp`, `ostream_buffer.hpp`, `write_chars.hpp` | Buffer abstraction and numeric serialization |
| **Concepts & Traits** | `common.hpp`, `concepts.hpp` | Type classification vocabulary |

---

## 2. Options System

### 2.1 Format Constants

Every glaze format is identified by a `uint32_t` constant in `opts.hpp`:

```cpp
inline constexpr uint32_t JSON     = 10;
inline constexpr uint32_t BEVE     = 1;    // Glaze binary (default binary)
inline constexpr uint32_t CBOR     = 2;    // RFC 8949
inline constexpr uint32_t JSONB    = 3;    // SQLite JSONB
inline constexpr uint32_t BSON     = 4;    // MongoDB BSON 1.1
inline constexpr uint32_t MSGPACK  = 30;
inline constexpr uint32_t NDJSON   = 100;  // Newline-delimited JSON
inline constexpr uint32_t TOML     = 400;
inline constexpr uint32_t YAML     = 450;
inline constexpr uint32_t CSV      = 10000;
```

Values `< 65536` are reserved for the library; `65536–4294967296` is user-definable.

### 2.2 `glz::opts` Struct

The primary user-facing configuration type:

```cpp
struct opts {
    uint32_t format          = JSON;
    bool null_terminated     = true;    // enables fast-path null-term optimizations
    bool comments            = false;   // JSONC comment support
    bool error_on_unknown_keys = true;
    bool skip_null_members   = true;    // omit null fields in output
    bool prettify            = false;
    bool minified            = false;   // faster reads on pre-minified input
    bool error_on_missing_keys = false;
    bool partial_read        = false;
    // ... additional bools discovered via structural detection
};
```

Users extend `opts` via **inheritance** and the library detects extended options via C++20 `requires`-expressions:

```cpp
if constexpr (requires { Opts.bools_as_numbers; }) { /* use it */ }
```

This means zero binary cost for unused options.

### 2.3 NTTP Propagation

Options travel through the call graph as **Non-Type Template Parameters**. Each distinct `opts` value creates a distinct template instantiation:

```cpp
template <auto Opts>  // Opts is the full opts struct value
auto write(auto& value, auto& buffer);
```

This is what makes glaze's compile-time option specialization work — there is no runtime dispatch. A `write<{.prettify=true}>` and `write<{.prettify=false}>` are completely separate functions.

### 2.4 Optimization Presets

`optimization_level.hpp` provides presets:

| Preset | Binary savings | Use case |
|--------|---------------|----------|
| `optimization_level::size` | ~54 KB | Embedded targets, WASM |
| `opts_size` | (alias) | Same |
| `optimization_level::speed` | baseline | Desktop/server default |

---

## 3. Reflection System

### 3.1 Architecture

Glaze's reflection is purely compile-time. All reflection data resolves to the `reflect<T>` unified interface:

```
glz::meta<T>::value  /  T::glaze::value  /  aggregate
        ↓                      ↓                ↓
    meta_v<T>           (same pipeline)    member_names<T>
        ↓                                  + to_tie()
        └──────────────────────────────────────┘
                               ↓
                          reflect<T>
                    .keys[], .values, .size
                    .elem<I>(), .type<I>()
                               ↓
                  JSON / BEVE / CBOR serializers
```

### 3.2 Three Registration Paths

| Path | Mechanism | When to use |
|------|-----------|-------------|
| **Global meta** | `template<> struct glz::meta<MyType> { static constexpr auto value = ...; };` | Non-modifiable types; external annotation |
| **Local meta** | `struct MyType { struct glaze { static constexpr auto value = ...; }; };` | Inline annotation; higher priority than global |
| **Aggregate** | No annotation needed — uses structured bindings trick + `__PRETTY_FUNCTION__` | Plain C++ aggregates; zero boilerplate |

Local meta takes priority over global meta when both exist.

### 3.3 `reflect<T>` Interface

The unified surface all serializers use:

```cpp
reflect<T>::size              // constexpr: number of fields
reflect<T>::keys              // std::array<std::string_view, N>
reflect<T>::values            // tuple of member pointers
reflect<T>::elem<I>(obj)      // get field I from object
reflect<T>::type<I>()         // type of field I
```

### 3.4 Aggregate Auto-Detection

For unannotated aggregates, glaze uses:

1. `to_tie(obj)` — structured bindings into a `std::tuple` of references (requires exact field count)
2. `member_names<T>` — extracts field names from `__PRETTY_FUNCTION__` output of a helper template at compile time (the "NTTP name trick")

### 3.5 Extended Meta Members

Beyond `value`, `glz::meta<T>` can carry:

| Member | Purpose |
|--------|---------|
| `construct` | Custom factory function |
| `modify` | Override only specific fields of an aggregate |
| `unknown_read` / `unknown_write` | Handlers for unregistered keys |
| `name` | Override the type's string name |
| `tag` / `ids` | Variant discriminator tag and type IDs |
| `version` | Semantic version for the type |
| `skip` | Compile-time field-skip predicate |

---

## 4. Error System

### 4.1 Design Principles

- **No exceptions** in the serialization path
- `error_ctx` is the primary error carrier (returned from `read`/`write`)
- `context` is the internal threading state (error + depth + scratch buffer)
- `std::error_code` integration is **opt-in** (separate header, ~34 KB binary cost)

### 4.2 `error_ctx` Type

```cpp
struct error_ctx {
    size_t count = 0;               // bytes consumed when error occurred
    error_code ec = error_code::none;
    std::string_view custom_error_message;

    explicit operator bool() const { return ec != error_code::none; }
    bool operator!() const         { return ec == error_code::none; }
};
```

Usage pattern:
```cpp
auto ec = glz::read_json(obj, input);
if (ec) {
    std::cerr << glz::format_error(ec, input);
}
```

### 4.3 Error Code Categories

68 error codes in `glz::error_code` (uint32_t-backed enum):

| Category | Count | Examples |
|----------|-------|---------|
| REPE/Protocol | 10 | `version_mismatch`, `method_not_found`, `timeout` |
| Non-error sentinels | 2 | `end_reached`, `partial_read_complete` |
| Input/format errors | ~25 | `expected_brace`, `expected_quote`, `parse_number_failure` |
| Schema/type errors | ~15 | `invalid_schema`, `unexpected_null`, `type_mismatch` |
| I/O errors | ~8 | `file_open_failure`, `seek_failure` |
| Other | ~8 | `custom_error`, `unknown_key`, `missing_key` |

The enum itself is registered with `glz::meta` — error codes can be serialized to/from their string names.

### 4.4 `context` Internal State

```cpp
struct context {
    error_code ec = error_code::none;
    uint32_t depth = 0;          // recursion depth (also controls indent level)
    std::string_view current_file;
    std::string scratch;         // reusable temp buffer for key lookups
};
```

---

## 5. I/O Buffer System

### 5.1 `buffer_traits<B>` — Static Classification

All generic serialization code dispatches through:

```cpp
template <class Buffer>
struct buffer_traits {
    static constexpr bool is_resizable        = ...;
    static constexpr bool has_bounded_capacity = ...;
    static constexpr bool is_output_streaming = false;
    static constexpr bool is_input_streaming  = false;

    static size_t capacity(const Buffer&);
    static bool   ensure_capacity(Buffer&, size_t needed);
    static void   finalize(Buffer&, size_t written);
    static void   flush(Buffer&, size_t written);
};
```

| Type | Resizable | Bounded | Notes |
|------|:---------:|:-------:|-------|
| `std::string`, `std::vector<char>` | ✓ | ✗ | 2× growth amortization |
| `char*` | ✗ | ✗ | Caller-managed bounds |
| Fixed-size array | ✗ | ✓ | Hard limit, no realloc |
| `basic_istream_buffer` | ✗ | ✗ | Streaming input |
| `basic_ostream_buffer` | ✗ | ✗ | Streaming output |

### 5.2 Streaming Adapters

**`basic_istream_buffer<Stream>`**:
- 64 KB sliding window over any `std::istream`
- Refills on buffer exhaustion; EOF detected by `gcount() == 0`
- Logical index tracks absolute position across refills

**`basic_ostream_buffer<Stream>`**:
- Buffers writes; flushes to underlying stream when buffer is 50% full
- Logical index tracks absolute bytes written
- `finalize()` flushes remaining bytes

### 5.3 `write_chars` Numeric Serialization

```cpp
struct write_chars {
    template <auto Opts, class B>
    static void op(auto value, B& b, size_t& ix);
};
```

Back-end selection at compile time:
- **Integers**: Lookup table strategy — 40 KB table for maximum speed, or 400-byte table when `optimization_level::size` is set
- **Floats**: `fast_float` (Eisel-Lemire algorithm) for round-trip-accurate float-to-string

---

## 6. Concepts and Traits Vocabulary

`common.hpp` defines the type-classification concepts used throughout glaze:

| Category | Key concepts |
|----------|-------------|
| String types | `string_t`, `string_view_t`, `char_t` |
| Container types | `array_t`, `map_t`, `set_t`, `sequence_t` |
| Numeric | `num_t`, `int_t`, `float_t` |
| Nullable | `nullable_t`, `optional_t` |
| Reflection | `glaze_t<T>`, `reflectable<T>`, `modify_t<T>` |
| Wrapper markers | `raw_t`, `raw_json`, `hide`, `skip` |

Special wrapper types that modify serialization behavior:
- `glz::raw<T>` — bypass formatting, write T verbatim
- `glz::hide<T>` — exclude field from all format output
- `glz::skip<T>` — accept field in input but ignore it
- `glz::opts_wrapper_t<T>` — per-field option overrides

Validation wrappers:
- `read_constraint_t<T, Fn>` — runs `Fn` after deserializing T; errors if constraint fails
- `self_constraint_t<T>` — calls `T::validate()` post-deserialize
- `cast_t<T, Target, CastType>` — parse via intermediate `CastType`, then cast

---

## 7. Key Design Invariants

1. **Zero runtime overhead for compile-time decisions**: all format, option, and buffer-type dispatch uses `if constexpr` or template specialization — no `virtual`, no `std::function`, no runtime branches on static data.

2. **Options are immutable during a call**: `opts` is passed as an NTTP; a read/write operation cannot change its own options mid-call.

3. **`reflect<T>` is the only downstream interface**: JSON, BEVE, CBOR, and all other serializers never access `meta_v<T>` or `to_tie()` directly — they always go through `reflect<T>`.

4. **Error propagation never throws**: `error_ctx` bool-converts on error, enabling `if (auto ec = glz::read_json(...); ec)` patterns throughout.

5. **Streaming and in-memory buffers are interchangeable**: `buffer_traits<B>` makes `basic_istream_buffer` and `std::string` usable with the same generic code.
