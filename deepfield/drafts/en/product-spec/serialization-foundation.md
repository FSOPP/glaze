# Product Specification: Serialization Foundation

**Project:** glaze  
**Domain:** core-infrastructure (product perspective)  
**Source runs:** Run 1  
**Status:** Draft

---

## 1. Purpose

This document describes the **user-visible behaviors and integration contracts** of glaze's core infrastructure from a product perspective. For the internal implementation details, see the companion technical specification.

The core infrastructure is what makes all serialization formats in glaze work. Users interact with it through:
1. The `glz::opts` configuration struct
2. Type registration (reflection system)
3. Error handling patterns
4. Buffer and I/O choices

---

## 2. Configuration with `glz::opts`

### 2.1 Default Behavior

Out of the box, calling `glz::write_json(value, buffer)` uses these defaults:

| Setting | Default | Meaning |
|---------|---------|---------|
| `null_terminated` | `true` | Fastest parse mode (null-terminated input assumed) |
| `skip_null_members` | `true` | Null optional/pointer fields are omitted from JSON output |
| `error_on_unknown_keys` | `true` | Unknown JSON keys produce a parse error |
| `error_on_missing_keys` | `false` | Missing struct fields are silently left at default values |
| `prettify` | `false` | Compact output |
| `comments` | `false` | JSONC comments not accepted |

### 2.2 Changing Defaults

Pass a customized `opts` value as a template argument:

```cpp
// Pretty-print with comments allowed
constexpr auto my_opts = glz::opts{.prettify = true, .comments = true};
auto ec = glz::write<my_opts>(value, buffer);
```

Because options are compile-time, there is **no runtime overhead** for switching between configurations — the compiler generates separate optimized code for each option combination.

### 2.3 Common Recipes

**Accept unknown keys silently (forward-compatible reads):**
```cpp
constexpr auto compat_opts = glz::opts{.error_on_unknown_keys = false};
```

**Strict mode (no unknown keys, no missing keys):**
```cpp
constexpr auto strict = glz::opts{
    .error_on_unknown_keys = true,
    .error_on_missing_keys = true
};
```

**Embedded / binary-size constrained:**
```cpp
#include <glaze/core/optimization_level.hpp>
constexpr auto small = glz::opts_size;  // ~54 KB smaller binary
```

**Parse a substring (non-null-terminated):**
```cpp
constexpr auto substr_opts = glz::opts{.null_terminated = false};
```

---

## 3. Type Registration

### 3.1 Zero-Annotation for Plain Structs

For simple C++ aggregate structs (no private members, no base classes, all fields public), glaze requires **no annotation at all**:

```cpp
struct Point { float x; float y; };
// That's it — Point is immediately JSON-serializable.
```

Glaze infers field names from debug info at compile time.

### 3.2 Annotating Non-Aggregate Types

For types with private members, constructors, or when you want custom JSON key names:

**Inline annotation (preferred):**
```cpp
struct User {
    std::string first_name;
    int age;

    struct glaze {
        static constexpr auto value = glz::object(
            "name", &User::first_name,   // JSON key "name" → field first_name
            "age",  &User::age
        );
    };
};
```

**External annotation (for third-party types):**
```cpp
template <>
struct glz::meta<ThirdPartyType> {
    static constexpr auto value = glz::object(
        "x", &ThirdPartyType::x,
        "y", &ThirdPartyType::y
    );
};
```

### 3.3 Selective Field Overrides

For aggregates that are mostly auto-reflected but need one or two customizations:

```cpp
template <>
struct glz::meta<Config> {
    static constexpr auto modify = glz::object(
        "timeout_ms", &Config::timeout  // rename just this one field
    );
    // all other fields use their C++ names
};
```

### 3.4 Advanced Registration Options

| Feature | Syntax | Purpose |
|---------|--------|---------|
| Unknown key handler | `unknown_read = &MyType::extras` | Capture unknown keys into a map |
| Custom constructor | `construct = &MyType::from_json` | Control how the object is created |
| Type name override | `name = "MyDisplayName"` | Control the type's name in schemas |
| Variant discriminator | `tag = "type"`, `ids = {...}` | Polymorphic deserialization |
| Type versioning | `version = "1.2.0"` | Semantic version metadata |

---

## 4. Error Handling

### 4.1 Basic Pattern

All glaze operations return `glz::error_ctx`. It converts to `bool` on error:

```cpp
auto ec = glz::read_json(my_object, json_string);
if (ec) {
    std::cerr << glz::format_error(ec, json_string) << '\n';
    return;
}
```

### 4.2 Error Code Inspection

```cpp
if (ec.ec == glz::error_code::unknown_key) {
    // handle specifically
}
```

### 4.3 Common Error Codes

| Code | When it occurs |
|------|---------------|
| `unknown_key` | JSON has a key not in the struct (with `error_on_unknown_keys`) |
| `missing_key` | Struct field missing from JSON (with `error_on_missing_keys`) |
| `parse_number_failure` | Malformed number in JSON |
| `unexpected_null` | Non-optional field received `null` |
| `type_mismatch` | JSON type doesn't match C++ type |
| `expected_brace` | Malformed JSON object structure |
| `expected_bracket` | Malformed JSON array structure |

### 4.4 `std::error_code` Integration

```cpp
#include <glaze/core/std_error_code.hpp>  // adds ~34 KB to binary
std::error_code code = make_error_code(ec.ec);
```

**Note:** This header is separate by design — embedded and WASM targets should omit it.

### 4.5 Non-Error Sentinels

Two `error_code` values are intentionally not errors:
- `end_reached` — parser reached end of non-null-terminated input (normal termination)
- `partial_read_complete` — partial read mode filled all requested fields (normal termination)

Always check `ec.ec == glz::error_code::none` rather than `!ec` if you need to distinguish these.

---

## 5. Buffer and I/O Options

### 5.1 String Output (Most Common)

```cpp
std::string result;
auto ec = glz::write_json(obj, result);
```

### 5.2 Pre-Allocated Fixed Buffer

```cpp
std::array<char, 4096> buf;
size_t written = 0;
auto ec = glz::write_json(obj, buf, written);
```

### 5.3 File Streaming

```cpp
#include <fstream>
std::ofstream file("output.json");
glz::ostream_buffer obuf{file};
auto ec = glz::write_json(obj, obuf);
```

```cpp
std::ifstream file("input.json");
glz::istream_buffer ibuf{file};
auto ec = glz::read_json(obj, ibuf);
```

Streaming uses a 64 KB internal window — memory usage is bounded regardless of file size.

### 5.4 Buffer Growth

For `std::string` and `std::vector<char>` outputs, glaze uses 2× growth on overflow — O(n) total allocation cost for writing a document of size n.

---

## 6. Per-Field Option Overrides

Individual struct fields can override global options using `glz::opts_wrapper`:

```cpp
struct Config {
    glz::opts_wrapper<int, glz::opts{.bools_as_numbers = true}> flag;
    std::string name;
};
```

This allows, for example, one field to be serialized as a number while the rest use normal bool-as-string behavior.

---

## 7. Validation During Deserialization

### 7.1 Post-Parse Constraint

```cpp
struct Temperature {
    double celsius;

    struct glaze {
        static constexpr auto value = glz::object("celsius", &Temperature::celsius);
        static constexpr auto self_constraint = [](const Temperature& t) {
            return t.celsius >= -273.15;  // return false to fail parse
        };
    };
};
```

### 7.2 Field-Level Constraint

```cpp
glz::read_constraint<double, [](double v) { return v >= 0.0; }> positive_field;
```

---

## 8. Compatibility Notes

- **C++ standard**: C++20 required (uses concepts, `if constexpr`, structured bindings, NTTP)
- **Aggregate auto-reflect**: requires all fields to be public and no base classes
- **`__PRETTY_FUNCTION__`**: used internally for aggregate field name extraction — works on GCC, Clang, MSVC (with `/Zc:__cplusplus`)
- **Header-only**: no separate compilation step; include and use
- **No external dependencies** for core functionality (fast_float is bundled)

---

## 9. Upgrade and Versioning

### 9.1 Type Versioning

```cpp
template <>
struct glz::meta<Config> {
    static constexpr std::string_view version = "2.1.0";
};
```

### 9.2 Handling Schema Evolution

For forward-compatible reading:
- Set `error_on_unknown_keys = false` to accept newer documents with added fields
- Set `error_on_missing_keys = false` to accept older documents with removed fields
- Use optional fields (`std::optional<T>`) for fields that may or may not be present

For strict validation:
- Set both `error_on_unknown_keys = true` and `error_on_missing_keys = true`
