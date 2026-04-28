# Product Specification: JSON Features

**Project:** glaze  
**Domain:** json-serialization (product perspective)  
**Source runs:** Run 2  
**Status:** Draft

---

## 1. Purpose

This document describes the **user-visible JSON features** of the glaze library: what they do, how to use them, and when to choose each. For implementation internals, see the companion technical specification.

---

## 2. Core JSON Read/Write

### 2.1 Basic Usage

```cpp
#include <glaze/glaze.hpp>

struct Person {
    std::string name;
    int age;
};

// Write
Person p{"Alice", 30};
std::string json;
auto ec = glz::write_json(p, json);
// json = {"name":"Alice","age":30}

// Read
Person result;
auto ec2 = glz::read_json(result, json);
```

### 2.2 Convenience Wrappers

```cpp
// Write to new string directly (no ec needed for simple cases)
auto json = glz::write_json(p).value_or("{}");

// Read with expected<T, error_ctx> return
auto result = glz::read_json<Person>(json_string);
if (result) {
    use(*result);
}
```

### 2.3 Pretty Printing

```cpp
auto pretty = glz::write_json<glz::opts{.prettify=true}>(obj).value();
```

Or use the standalone reformatter (does not re-parse):

```cpp
std::string pretty = glz::prettify_json(compact_json);
```

### 2.4 Minification

```cpp
std::string compact = glz::minify_json(pretty_json);
// Output is always ≤ input length
```

---

## 3. JSON Schema Generation

Generate a JSON Schema (Draft 2020-12) for any registered type:

```cpp
auto schema = glz::json_schema<MyType>();
// Returns std::string with the full JSON Schema document
```

### 3.1 What Gets Included

| C++ construct | JSON Schema output |
|---------------|-------------------|
| `std::string` | `"type": "string"` |
| `int`, `double` | `"type": "number"` / `"integer"` |
| `bool` | `"type": "boolean"` |
| `std::optional<T>` | Field not in `required`, T's schema with `"nullable": true` |
| `std::vector<T>` | `"type": "array", "items": {...}` |
| `std::map<std::string, V>` | `"type": "object", "additionalProperties": {...}` |
| Nested struct | `"$ref": "#/$defs/TypeName"` or inlined |

### 3.2 `$ref` Inlining

When a nested type is used exactly once, glaze inlines its schema instead of emitting a `$defs` entry. When used multiple times, it generates `$defs` with `$ref` pointers to avoid duplication.

### 3.3 Annotations

Add descriptions and constraints via meta:

```cpp
template <>
struct glz::meta<User> {
    static constexpr auto value = glz::object(
        "name", &User::name,
        "age",  &User::age
    );
    static constexpr std::string_view description = "A registered user";
};
```

---

## 4. JSON Pointer (RFC 6901)

Navigate into nested JSON structures using path strings.

### 4.1 Compile-Time Access (Fastest)

```cpp
struct Config {
    struct Database {
        std::string host;
        int port;
    } db;
};

Config cfg;
auto& port = glz::get<glz::json_ptr<"/db/port">>(cfg);
port = 5432;
```

### 4.2 Runtime Access

```cpp
std::string_view path = "/db/host";
glz::set(cfg, path, std::string{"localhost"});

auto host = glz::get<std::string>(cfg, "/db/host");
```

### 4.3 JSON Pointer Syntax

- `/` separates path segments
- `~1` encodes a literal `/` in a key name
- `~0` encodes a literal `~`
- Array indices use numeric strings: `/items/0`
- `-` at end of array path appends (in patch operations)

---

## 5. JSON Patch (RFC 6902)

Apply a sequence of operations to mutate a JSON document.

### 5.1 Basic Usage

```cpp
std::string patch_json = R"([
    {"op": "replace", "path": "/name", "value": "Bob"},
    {"op": "add",     "path": "/score", "value": 100}
])";

auto ec = glz::apply_json_patch(obj, patch_json);
```

### 5.2 Operations Reference

| Operation | Required fields | Description |
|-----------|----------------|-------------|
| `add` | `path`, `value` | Insert value; use `-` to append to array |
| `remove` | `path` | Delete value at path |
| `replace` | `path`, `value` | Remove then add (equivalent) |
| `move` | `from`, `path` | Copy `from` to `path`, delete `from` |
| `copy` | `from`, `path` | Copy `from` to `path` |
| `test` | `path`, `value` | Assert value equals; patch fails if not |

### 5.3 Atomic Application

By default, operations apply one at a time. For all-or-nothing semantics:

```cpp
auto ec = glz::apply_json_patch<glz::opts{.atomic = true}>(obj, patch_json);
// On any failure, obj is restored to its original state
```

---

## 6. Dynamic / Generic JSON

For working with JSON of unknown structure at runtime:

```cpp
#include <glaze/json/generic.hpp>

glz::generic doc;
auto ec = glz::read_json(doc, json_string);

// Inspect
if (auto* obj = std::get_if<glz::generic::object_t>(&doc)) {
    for (auto& [key, val] : *obj) {
        // iterate key-value pairs
    }
}
```

### 6.1 Number Representation Modes

Control how JSON numbers are stored in `glz::generic`:

| Mode | Storage | Best for |
|------|---------|---------|
| `double` (default) | IEEE 754 double | General use |
| Integer mode | `int64_t` / `uint64_t` | Lossless large integers |
| String mode | `std::string` | Preserving exact number text |

### 6.2 Note on `glz::json_t`

The older `glz::json_t` type is deprecated. Use `glz::generic` for new code.

---

## 7. Streaming

### 7.1 NDJSON (Newline-Delimited JSON)

For log-style data or large collections where you don't want to build the full array in memory:

```cpp
// Write NDJSON
std::vector<LogEntry> entries = ...;
std::string ndjson;
auto ec = glz::write_ndjson(entries, ndjson);
// Outputs: {"ts":1234,"msg":"..."}\n{"ts":1235,...}\n...

// Read NDJSON
std::vector<LogEntry> result;
auto ec2 = glz::read_ndjson(result, ndjson);
```

**Format rules:**
- Records separated by `\n`
- `\r\n` line endings are accepted on read
- `\r` alone is a syntax error
- No trailing newline on write
- Empty lines on read are silently skipped

### 7.2 Stream Reader

For very large documents without loading them fully into memory:

```cpp
std::ifstream stream("large.json");
glz::json_stream_reader<MyObject> reader{stream};

for (auto& obj : reader) {
    process(obj);
}

if (reader.error()) {
    std::cerr << "Parse error: " << reader.error_message() << '\n';
}
```

Uses a 64 KB internal buffer — memory usage is fixed regardless of file size.

### 7.3 Lazy JSON

Zero-copy key access without full parsing:

```cpp
std::string_view json = R"({"name":"Alice","age":30,"role":"admin"})";
glz::lazy_json view{json};

// Only parses "name" key — other keys never touched
auto name = view["name"];  // std::string_view into original json
```

**When to use:** When you need to extract 1–2 keys from a large object and don't want the overhead of parsing the whole thing.

**Caveat:** Key lookup is O(n) per access (linear scan). For repeated access to many keys, use `indexed_lazy_view` instead.

### 7.4 Indexed Lazy View

Pre-indexes all keys for O(1) repeated access:

```cpp
glz::indexed_lazy_view view{json};
// One-time O(n) scan of all keys

auto name = view["name"];   // O(1)
auto age  = view["age"];    // O(1)
auto role = view["role"];   // O(1)
```

**When to use:** When you need to access multiple keys from the same JSON object, especially in a loop or multiple times.

---

## 8. JSONC (JSON with Comments)

Accept JavaScript-style comments in input:

```cpp
constexpr auto commented = glz::opts{.comments = true};
std::string jsonc = R"({
    // This is a comment
    "name": "Alice",  /* inline comment */
    "age": 30
})";
auto ec = glz::read<commented>(obj, jsonc);
```

Comments are stripped during parsing; they are never preserved in output.

---

## 9. Partial Read

Stop parsing once all fields of interest have been filled:

```cpp
struct Header {
    int version;
    std::string type;
    // ... only these two matter; rest of JSON can be anything
};

constexpr auto partial = glz::opts{.partial_read = true};
Header header;
auto ec = glz::read<partial>(header, large_json);
// Returns successfully after version and type are found
// Does NOT require the remaining JSON to be valid
```

**Use case:** Extracting a header or discriminator from a large message before deciding how to fully parse it.

---

## 10. Error Reporting

### 10.1 Human-Readable Errors

```cpp
auto ec = glz::read_json(obj, input);
if (ec) {
    std::cerr << glz::format_error(ec, input) << '\n';
}
// Output: "Parse error at byte 47: expected ':' after key"
```

### 10.2 Position Information

`ec.count` contains the byte offset where the error occurred, allowing you to pinpoint the location in the input.

---

## 11. Choosing the Right Feature

| Need | Feature |
|------|---------|
| Basic struct serialization | `glz::read_json` / `glz::write_json` |
| Pretty-print output | `opts{.prettify=true}` or `glz::prettify_json` |
| API schema documentation | `glz::json_schema<T>()` |
| Navigate nested structures | JSON Pointer |
| Transform JSON documents | JSON Patch |
| Unknown structure at runtime | `glz::generic` |
| Large files without full load | Stream reader or NDJSON |
| Quick key extraction | `lazy_json` or `indexed_lazy_view` |
| Logs / streaming records | NDJSON |
| Config files with comments | `opts{.comments=true}` |
| Partial protocol parsing | `opts{.partial_read=true}` |
