# Glaze JSON Advanced Features — Deep Field Findings

**Domain:** `json-advanced-features`  
**Files studied:**
- `include/glaze/json/schema.hpp`
- `include/glaze/json/json_ptr.hpp`
- `include/glaze/json/ptr.hpp`
- `include/glaze/json/patch.hpp`
- `include/glaze/json/generic.hpp`

---

## 1. JSON Schema Generation (`schema.hpp`)

### Overview

Glaze generates JSON Schema (Draft 2020-12) from C++ types at compile time via a `to_json_schema<T>` template specialization system. The entry point is `glz::write_json_schema<T>()`, which produces a `std::string` or writes into a buffer.

### The `glz::schema` Struct

The `glz::schema` struct is the in-memory representation of a JSON Schema node. It is itself reflectable (has a `glz::meta<glz::schema>` specialization mapping JSON Schema keyword names to C++ fields):

```cpp
struct schema final {
    // Meta-data keywords
    sv_opt title{};
    sv_opt description{};
    boxed<schema_any> defaultValue{};
    std::optional<bool> deprecated{};
    boxed<std::vector<std::string_view>> examples{};
    std::optional<bool> readOnly{};
    std::optional<bool> writeOnly{};

    // Validation keywords
    boxed<schema_any> constant{};        // "const"
    boxed<uint64_t> minLength{};
    boxed<uint64_t> maxLength{};
    sv_opt pattern{};
    std::optional<detail::defined_formats> format{};
    schema_number minimum{};
    schema_number maximum{};
    schema_number exclusiveMinimum{};
    schema_number exclusiveMaximum{};
    schema_number multipleOf{};
    boxed<uint64_t> minProperties{};
    boxed<uint64_t> maxProperties{};
    boxed<uint64_t> minItems{};
    boxed<uint64_t> maxItems{};
    boxed<uint64_t> minContains{};
    boxed<uint64_t> maxContains{};
    std::optional<bool> uniqueItems{};
    boxed<std::vector<std::string_view>> enumeration{};  // "enum"

    // Structural keywords (set by schema generation, not users)
    boxed<std::variant<std::string_view, std::vector<std::string_view>>> type{};
    sv_opt ref{};                         // "$ref"
    boxed<std::map<std::string_view, schema, std::less<>>> properties{};
    boxed<std::vector<schema>> prefixItems{};
    boxed<std::variant<bool, std::shared_ptr<schema>>> items{};
    boxed<std::variant<bool, std::shared_ptr<schema>>> additionalProperties{};
    boxed<std::map<std::string_view, schema, std::less<>>> defs{};  // "$defs"
    boxed<std::vector<schema>> oneOf{};
    boxed<std::vector<schema>> anyOf{};
    boxed<std::vector<std::string_view>> required{};

    // Non-standard extensions
    boxed<detail::ExtUnits> ExtUnits{};    // ASCII + Unicode unit annotations
    std::optional<bool> ExtAdvanced{};    // Hide-in-default-views flag
};
```

**Memory optimization:** Sparse fields use `boxed<T>` (heap-allocated via `unique_ptr`, 8 bytes inline vs. full inline size) and `sv_opt` (16-byte nullable `string_view`, vs. 24-byte `optional<string_view>`).

### Type Mapping Rules (`to_json_schema<T>`)

| C++ Type | JSON Schema `type` | Notes |
|---|---|---|
| `void` | `"null"` | — |
| `bool` | `"boolean"` | — |
| `std::integral<T>` | `"integer"` | Adds `minimum`/`maximum` from `numeric_limits` |
| `std::floating_point<T>` | `"number"` | Adds `minimum`/`maximum` from `numeric_limits` |
| `str_t<T>` / `char_t<T>` | `"string"` | — |
| `always_null_t<T>` | `"null"` | Also sets `const: null` |
| `glaze_enum_t<T>` | `"string"` + `oneOf[{const:key, title:key}, ...]` | One entry per enumerator |
| `nullable_t<T>` (e.g. `std::optional<T>`) | inner type + `["...", "null"]` | Unwraps nullable wrapper; appends `"null"` to type array |
| `array_t<T>` | `"array"` with `items` | Fixed-size arrays add `maxItems` |
| `writable_map_t<T>` | `"object"` with `additionalProperties` | Value type controls `additionalProperties` |
| `glaze_object_t<T>` / `reflectable<T>` | `"object"` with `properties` | Reflects all members; sets `additionalProperties: false` |
| `is_variant<T>` | type union + `oneOf` | Each variant alternative gets its own `oneOf` entry |
| `tuple_t<T>` / `glaze_array_t<T>` | `"array"` with `prefixItems` | Uses `items: false`, `maxItems: N` |
| `basic_raw_json<T>` | all types | `["number","string","boolean","object","array","null"]` |
| unknown/custom | all types | Falls through to "any" union |

**Array-of-pairs special case:** When `concatenate` option is true (default), `array_t<pair_t<K,V>>` is treated as an `"object"` with `additionalProperties` typed to `V`'s schema.

### `$defs` and `$ref` Strategy

Complex (non-primitive) types are placed in `$defs` using the Glaze type name (`name_v<T>`) as the key. References to them use `"#/$defs/<name>"`. The strategy:

1. **Primitive types** (`bool`, `str_t`, `char_t`) are always **inlined** directly (no `$defs` entry).
2. **Numeric types** always go to `$defs` even if used only once — keeps `min`/`max` ranges non-duplicated.
3. **Nullable types** (`std::optional<T>`) are never placed in `$defs` themselves; the inner `T` is referenced via `anyOf: [{$ref: "..."}, {type: "null"}]`.
4. **Single-use `$ref`s** (except numeric) are **inlined** at their use site after generation via `inline_single_use_refs()` + `prune_inlined_defs()`.
5. **Variants with tagged objects** stay inline in `oneOf` rather than using `$ref` because the discriminator tag must be included with `additionalProperties: false`.

**Compile-time safety:** Slashes in type names are rejected at compile time via `validate_ref<name_v<T>>()`.

### `format` Keyword

The `detail::defined_formats` enum provides 19 standard JSON Schema format values:
`datetime`, `date`, `time`, `duration`, `email`, `idn-email`, `hostname`, `idn-hostname`, `ipv4`, `ipv6`, `uri`, `uri-reference`, `iri`, `iri-reference`, `uuid`, `uri-template`, `json-pointer`, `relative-json-pointer`, `regex`.

### User-Supplied Metadata (`json_schema_type<T>`)

Users can annotate individual fields by providing a `json_schema` type alongside their struct's `glz::meta`. The framework calls `merge_schema_attrs()` to overlay user metadata (title, description, format, min/max, etc.) on top of auto-generated structural information. The lookup matches field names at compile time; for `modify_t<T>` types it also checks original C++ member names.

Enum values can carry per-value descriptions using the same mechanism.

```cpp
// Example annotation pattern (from source commentary)
struct MyStruct { int x; std::string name; };
// User provides json_schema_type<MyStruct> with x.description = "The x value"
// merge_schema_attrs applies it to x's schema property entry
```

### `write_json_schema<T>()` Pipeline

1. Call `to_json_schema<T>::op(s, defs)` to populate root schema `s` and `defs` map.
2. Set `s.title = name_v<T>`.
3. Count all `$ref` occurrences across the schema tree (`count_schema_refs`).
4. Inline single-use refs within `$defs` first (handles chained single-use types).
5. Inline single-use refs in the main schema tree.
6. Prune now-empty `$defs` entries.
7. Serialize the `schema` struct to JSON using the normal write path (with `write_type_info = false`).

### Limitations & Gaps

- **`dependentRequired`** is commented out (stub exists in struct and meta).
- **`detect_moves`/`detect_copies`/`array_lcs`** in `diff_opts` are reserved for future use only.
- No `$schema` URI is emitted in the output (not RFC 2020-12 compliant header).
- No `$id` or `$anchor` support.
- No `if`/`then`/`else` support.
- `ExtUnits` and `ExtAdvanced` are non-standard extensions with no JSON Schema spec backing.
- Circular/recursive type references would cause infinite template recursion (no cycle guard).
- Schema for types with custom `read`/`write` specializations is inferred from `custom_read_input_type`, which may not always match the actual wire format.

---

## 2. JSON Pointer — RFC 6901 (`json_ptr.hpp` + `ptr.hpp`)

### Overview

Glaze provides two levels of JSON Pointer access:

- **Compile-time** (`json_ptr.hpp`): pointer is a `string_literal` template parameter, parsed at compile time into tokens.
- **Runtime** (`json_ptr.hpp` + `generic.hpp`): pointer is a `std::string_view` navigated dynamically.
- **Struct-level** (`ptr.hpp`): thin wrappers around `glz::read_as` / `glz::write_as` from `core/ptr.hpp`.

### Compile-Time JSON Pointer Navigation

```cpp
// Get a span over the raw JSON bytes at the pointer location
template <string_literal JsonPointer, auto Opts = opts{}>
auto get_view_json(contiguous auto&& buffer) -> expected<span_t, error_ctx>;

// Read and deserialize to type T
template <class T, string_literal Str, auto Opts = opts{}>
auto get_as_json(contiguous auto&& buffer) -> expected<T, error_ctx>;

// Get as string_view (zero-copy)
template <string_literal Str, auto Opts = opts{}>
auto get_sv_json(contiguous auto&& buffer) -> expected<sv, error_ctx>;

// Overwrite raw JSON bytes at the pointer location
template <string_literal Path, auto Opts = opts{}>
auto write_at(string_view value, contiguous auto&& buffer) -> error_ctx;
```

Tokens are split from the pointer at compile time via `split_json_ptr<S>()` and iterated with `for_each<N>`. For each token:
- **Numeric tokens** (`maybe_numeric_key`): handle both `{}` (object key lookup) and `[]` (array index via `stoui` compile-time integer parsing).
- **Non-numeric tokens**: require `{`, then scan for the matching key string.

The returned span is mutable when the buffer is non-const, enabling in-place `write_at` semantics (erase + insert at offset).

### Runtime JSON Pointer Navigation

```cpp
template <auto Opts = opts{}>
auto get_view_json(sv json_ptr, contiguous auto&& buffer) -> expected<span_t, error_ctx>;

template <auto Opts = opts{}>
auto write_at(sv json_ptr, sv value, contiguous auto&& buffer) -> error_ctx;
```

The runtime version parses the pointer token-by-token via `parse_json_ptr_token()`. For each token it walks either an object (string key match) or an array (integer index via `std::from_chars`). RFC 6901 escaping (`~0` → `~`, `~1` → `/`) is handled during navigation.

**Empty pointer** (`""`) returns the whole document.

### Struct-Level Pointer Access (`ptr.hpp`)

```cpp
// Read from JSON buffer into target at json_ptr path within root_value
bool read_as_json(T&& root_value, sv json_ptr, B&& buffer);

// Write C++ value at json_ptr path within root_value to buffer
bool write_as_json(T&& root_value, sv json_ptr, B&& buffer);
```

These delegate to `glz::read_as<opts{}>` / `glz::write_as<opts{}>` from `core/ptr.hpp`, which traverse the C++ object graph using the reflected metadata rather than the JSON text.

### Error Codes Used

- `error_code::no_read_input` — empty buffer
- `error_code::key_not_found` — object key missing
- `error_code::array_element_not_found` — index out of range or non-numeric token for array
- `error_code::unexpected_end` — premature end of input
- `error_code::expected_quote` / `expected_colon` — malformed JSON

---

## 3. JSON Patch — RFC 6902 (`patch.hpp`)

### Overview

`patch.hpp` implements full RFC 6902 JSON Patch and RFC 7386 JSON Merge Patch. It operates on `glz::generic_json` (or any `is_generic_json` specialization) as the document representation.

### Data Structures

```cpp
enum struct patch_op_type : uint8_t { add, remove, replace, move, copy, test };

template <class GenericType = generic>
struct patch_op_t {
    patch_op_type op{};
    std::string path{};
    std::optional<GenericType> value{};  // required for: add, replace, test
    std::optional<std::string> from{};   // required for: move, copy
};

using patch_document = std::vector<patch_op_t<>>;
```

The enum is registered with `glz::meta` using `enumerate(add, remove, replace, move, copy, test)` so it serializes/deserializes as strings `"add"`, `"remove"`, etc.

### Supported RFC 6902 Operations

| Op | Description | Required Fields |
|---|---|---|
| `add` | Insert/replace at `path`. Supports `"-"` token for array append. | `path`, `value` |
| `remove` | Remove value at `path`. Returns removed value internally. | `path` |
| `replace` | Replace existing value (must exist). | `path`, `value` |
| `move` | Remove from `from`, insert at `path`. Detects self-move. | `path`, `from` |
| `copy` | Copy from `from` to `path`. | `path`, `from` |
| `test` | Assert value at `path` equals `value` (deep equality). Returns `patch_test_failed` error on mismatch. | `path`, `value` |

### Navigation Primitives

```cpp
// Navigate to the parent of `path`, return {parent*, final_token}
navigate_to_parent(root, path) -> expected<pair<GenericType*, string>, error_ctx>;

// Insert GenericType value at `path` (with optional intermediate creation)
insert_at(root, path, value, create_intermediate) -> error_ctx;

// Remove and return value at `path`
remove_at(root, path) -> expected<GenericType, error_ctx>;
```

`navigate_to(root*, json_ptr)` (from `generic.hpp`) walks the generic tree following RFC 6901 escaping.

### RFC 6901 Escape Helpers

```cpp
std::string escape_json_ptr(string_view token);               // ~ → ~0, / → ~1
expected<string, error_ctx> unescape_json_ptr(string_view);   // ~0 → ~, ~1 → /
```

Invalid escape sequences (e.g., `~2`, trailing `~`) return `invalid_json_pointer` error.

### Patch Application API

```cpp
// Apply in-place (atomic by default: rollback on any failure)
error_ctx patch(GenericType& document, const patch_document_t<GenericType>& ops, patch_opts opts = {});

// Apply to a copy, return new value
expected<GenericType, error_ctx> patched(const GenericType& document, ...);

// Convenience: JSON string → JSON string
expected<string, error_ctx> patch_json(string_view document_json, string_view patch_json_str, ...);
```

**Atomic mode** (default `patch_opts::atomic = true`): deep-copies the document before applying; restores on first error. Non-atomic mode applies operations directly.

### Diff Generation

```cpp
// Generate RFC 6902 patch document transforming source → target
expected<patch_document_t<GenericType>, error_ctx> diff(const GenericType& source, const GenericType& target, diff_opts opts = {});
```

The `diff_impl` function:
- Different variant type index → `replace` operation.
- Objects: emits `remove` for missing keys, `add`/recurse for new/modified keys.
- Arrays: compares element-by-element up to `min(src.size, tgt.size)`, then adds or removes. **Removes are emitted back-to-front** (highest index first) to avoid index shifting during application.
- Scalars: emits `replace` when values differ.

`diff_opts` fields (`detect_moves`, `detect_copies`, `array_lcs`) are present but **not yet implemented** (comment: "reserved for future implementation").

### RFC 7386 Merge Patch

Additional merge-patch support:

```cpp
// Apply merge patch to GenericType or C++ struct
error_ctx merge_patch(GenericType& target, const GenericType& patch);
error_ctx merge_patch(T& target, string_view patch_json);  // struct overload

// Non-mutating versions
expected<GenericType, error_ctx> merge_patched(...);

// Generate merge patch from two values
expected<GenericType, error_ctx> merge_diff(const GenericType& source, const GenericType& target);
expected<GenericType, error_ctx> merge_diff(const T& source, const T& target); // struct overload
```

Merge patch algorithm (RFC 7386):
- Patch is an object → merge recursively; `null` value = remove key.
- Patch is non-object → replace target entirely.

For struct targets, `merge_patch(T&, string_view)` simply delegates to `read_json`, which in Glaze already has "partial update" semantics — it only updates fields present in the JSON.

### Limitations

- `diff_opts` advanced features (`detect_moves`, `detect_copies`, `array_lcs`) are not yet implemented.
- No `dependentRequired` in JSON Schema (commented out).
- Array diff uses simple index-based comparison, not LCS; produces suboptimal patches for reordered arrays.
- Cannot remove the root value via `remove_at` (returns `nonexistent_json_ptr`).
- `merge_diff` for structs round-trips through `write_json` → `generic`, not a direct field comparison.

---

## 4. Generic JSON (`generic.hpp`)

### Overview

`glz::generic_json<Mode, MapType>` is a dynamically-typed JSON value type. The default `glz::generic` alias is `generic_json<num_mode::f64, ordered_small_map>`.

### Variant Design

```cpp
template <num_mode Mode = num_mode::f64, template<class> class MapType = ordered_small_map>
struct generic_json {
    using array_t  = std::vector<generic_json<Mode, MapType>>;
    using object_t = MapType<generic_json<Mode, MapType>>;
    using null_t   = std::nullptr_t;

    // val_t depends on Mode:
    // f64: variant<nullptr_t, double, string, bool, array_t, object_t>
    // i64: variant<nullptr_t, int64_t, double, string, bool, array_t, object_t>
    // u64: variant<nullptr_t, uint64_t, int64_t, double, string, bool, array_t, object_t>
    val_t data;
};
```

### Number Modes

| Mode | `val_t` extra types | Use case |
|---|---|---|
| `num_mode::f64` (default) | none (double only) | Fast, JavaScript-compatible |
| `num_mode::i64` | adds `int64_t` | Signed integer precision |
| `num_mode::u64` | adds `uint64_t`, `int64_t` | Full 64-bit integer range |

In `f64` mode, all JSON numbers are stored as `double`. In `i64`/`u64` modes, integers are stored with full precision in dedicated `int64_t`/`uint64_t` slots.

### Type Aliases

```cpp
using generic       = generic_json<num_mode::f64>;           // default
using generic_i64   = generic_json<num_mode::i64>;
using generic_u64   = generic_json<num_mode::u64>;

// Lexicographic sorted-key variants (legacy compatibility)
using generic_sorted      = generic_json<num_mode::f64, generic_sorted_map>;
using generic_sorted_i64  = generic_json<num_mode::i64, generic_sorted_map>;
using generic_sorted_u64  = generic_json<num_mode::u64, generic_sorted_map>;

// Deprecated alias
using json_t = generic;  // [[deprecated]]
```

The default map backend is `ordered_small_map` (insertion-order preserving). Sorted alternatives use `std::map<std::string, T, std::less<>>`.

### API Surface

**Type checking:**
```cpp
bool is_null() / is_boolean() / is_string() / is_number() / is_array() / is_object()
bool is_int64()   // i64/u64 modes only
bool is_uint64()  // u64 mode only
bool is_double()  // i64/u64 modes only
```

**Access:**
```cpp
template <class T> T& get();           // std::get by type
template <class T> T* get_if();        // std::get_if (non-throwing)
template <class T> T as() const;       // converting access (int-like, string-like)
double as_number() const;              // convert any numeric type to double (i64/u64 only)

array_t&  get_array();
object_t& get_object();
double&   get_number();    // throws/aborts if not double in i64/u64 modes
string&   get_string();
bool&     get_boolean();
```

**Subscript operators:**
```cpp
generic_json& operator[](integral auto index);      // array access
generic_json& operator[](string_view-like key);     // object access; creates null-init entry if not found
const generic_json& operator[](key) const;          // throws/aborts if key missing
generic_json& at(key);                              // alias for operator[]
bool contains(key) const;
```

**Assignment:**
```cpp
obj = nullptr;
obj = 3.14;
obj = 42;             // stored as int64_t or double depending on Mode
obj = "hello";
obj = true;
obj = array_t{...};
obj = object_t{...};
obj = SomeStruct{};   // round-trips through write_json + read_json<generic>
```

**Initializer lists:**
```cpp
generic obj = {{"key", "value"}, {"n", 42}};   // object
generic arr = {1, 2, 3};                        // array
```

**Utility:**
```cpp
bool empty() const;    // true for null, empty object/array/string
size_t size() const;   // count for object/array/string; 0 otherwise
void reset();          // set to null
expected<string, error_ctx> dump() const;   // serialize to JSON
explicit operator bool() const;             // false iff null
```

### Integration with Glaze Read/Write

`glz::meta<glz::generic_json<...>>` exposes `&T::data` (the variant) as the single field. This means the standard Glaze reader/writer handles `generic_json` by reading/writing the underlying variant directly.

**`directly_convertible_from_generic` concept:** `bool`, `double`, `string`, `string_view`, integral types, array-like containers, and map-like containers can be converted without a JSON round-trip. All others (structs) go through `dump()` + `read_json`.

### JSON Pointer Navigation on `generic_json`

`navigate_to(root*, json_ptr)` walks the generic tree following RFC 6901 escaping. Lazy unescape: only allocates a string when `~` is present in a key segment. Array indices are parsed via `std::from_chars`.

`seek_op<generic_json>` specialization integrates with `glz::seek()`, visiting the variant's actual value at the pointer location.

### `convert_from_generic`

Direct conversion chain without JSON serialization for supported types:
- `bool` → checks `is_boolean()`
- `double` → checks `is_number()`, handles all mode variants
- `uint64_t` / `int64_t` → mode-specific
- `string` → checks `is_string()`
- integral types → cast chain based on mode
- array containers → element-wise recursive convert
- map containers → key-wise recursive convert

---

## 5. Integration with Core Reflection System

### Schema Generation Uses Reflection

`to_json_schema<T>` for objects uses `reflect<T>::size`, `reflect<T>::keys`, and `refl_t<T, I>` (the I-th member type) — the same reflection primitives used by the read/write paths. Field ordering, custom key names (from `glz::meta`), `modify_t` renames, and `requires_key` are all honoured.

The `json_schema_t<T>` concept detects whether the user has provided a companion schema annotation type (`json_schema_type<T>`). Key lookup between the annotation type and the reflected struct keys is done via compile-time linear scan since the annotation may have fewer entries than the full struct.

### `glz::schema` is Self-Reflectable

`glz::schema` has its own `glz::meta<glz::schema>` specialization mapping C++ field names to JSON Schema keyword strings (e.g., `T::enumeration` → `"enum"`, `T::ref` → `"$ref"`, `T::defs` → `"$defs"`). This lets the output schema be written by the standard Glaze write path.

### Patch Operates on `generic_json`, Which is Reflectable

`glz::meta<generic_json<...>>` points to `&T::data` (the variant). The standard Glaze reader/writer handles the variant through the variant reflection path, and `seek_op` provides pointer-based navigation. This means `generic_json` participates fully in the core serialization system.

### `patch_op_t` Uses `enumerate()`

```cpp
template <>
struct glz::meta<glz::patch_op_type> {
    static constexpr auto value = enumerate(add, remove, replace, move, copy, test);
};
```

This reuses the standard Glaze enum serialization mechanism, so patch documents serialize/deserialize as standard JSON strings (`"add"`, `"remove"`, etc.) without any special-casing.

### `merge_patch` for Structs Leverages `read_json` Partial-Update Semantics

For C++ struct targets, `merge_patch(T&, string_view)` calls `read_json(target, patch_json)`. Glaze's default read behavior is partial update — fields not present in the JSON are left unchanged. This gives merge-patch semantics for free.

---

## 6. Open Questions & Gaps

| Area | Gap |
|---|---|
| JSON Schema | No `$schema` URI emitted; not self-identifying as 2020-12 |
| JSON Schema | `dependentRequired` is stubbed but not implemented |
| JSON Schema | No support for `if`/`then`/`else`, `not`, `$anchor`, `$id` |
| JSON Schema | Cyclic/recursive types would cause infinite template recursion |
| JSON Schema | `custom_read_input_type`-derived schemas may not match actual wire format |
| JSON Patch diff | `detect_moves`, `detect_copies`, `array_lcs` are defined but not implemented |
| JSON Patch diff | Array diff is index-based, not LCS-based; poor output for shuffled arrays |
| JSON Patch | Cannot remove root node |
| JSON Pointer | No support for the `"-"` append token in read paths (only in `insert_at`) |
| Generic JSON | `json_t` deprecation: `glz::json_t` → `glz::generic` migration needed by users |
| Generic JSON | `get_number()` throws/aborts in i64/u64 modes if storing integer; `as_number()` is the safe alternative but only conditionally available |
| Merge diff for structs | Round-trips through `write_json` → generic; diffing large structs is O(2×serialization) |
| Schema `ExtUnits` / `ExtAdvanced` | Non-standard extensions with no validation or formal spec |
