# Core Reflection & Meta System — Deep Findings
**Domain:** core-reflection-meta  
**Files studied:**
- `include/glaze/core/meta.hpp`
- `include/glaze/core/reflect.hpp` (partial — first ~900 lines; file exceeds token limit)
- `include/glaze/core/custom_meta.hpp`
- `include/glaze/core/custom.hpp`

---

## 1. Summary of the Reflection Architecture

Glaze's reflection system is a **layered, compile-time-only** design with two orthogonal approaches that both feed the same downstream machinery (`reflect<T>`):

```
         ┌─────────────────────────────────────────────────────────────┐
         │               User-visible entry points                     │
         │  glz::meta<T>::value  /  T::glaze::value  /  aggregate      │
         └──────────────┬──────────────────────┬────────────────────────┘
                        │                      │
                ┌───────▼──────┐       ┌───────▼──────────┐
                │  meta_v<T>   │       │  member_names<T>  │
                │  (tuple of   │       │  + to_tie()       │
                │  key/value   │       │  (aggregate path) │
                │  pairs)      │       └───────┬──────────┘
                └───────┬──────┘               │
                        └──────────┬───────────┘
                                   │
                           ┌───────▼────────┐
                           │  reflect<T>    │  ← unified interface
                           │  .keys[]       │    used by all
                           │  .values       │    serializers
                           │  .size         │
                           └───────┬────────┘
                                   │
                    ┌──────────────▼─────────────────┐
                    │  JSON / BEVE / CBOR serializers │
                    └────────────────────────────────┘
```

There are **three** ways a type gets reflection data:

| Path | Mechanism | Concept | Who uses it |
|------|-----------|---------|-------------|
| **Explicit meta** | `glz::meta<T>::value` or `T::glaze::value` | `glaze_t<T>` | Hand-annotated structs |
| **Aggregate** | `to_tie()` + `member_names<T>` (structured bindings trick) | `reflectable<T>` | Plain C++ aggregates, zero annotation |
| **Modify** | `glz::meta<T>::modify` or `T::glaze::modify` | `modify_t<T>` | Aggregates with selective overrides |

---

## 2. The `glz::meta` System

### 2.1 The Primary Template

```cpp
// meta.hpp, line 34–36
template <class T>
struct meta;
```

This is an **empty primary template** — it does nothing by itself. Its power comes entirely from user-provided specializations.

### 2.2 What Can Live in `glz::meta<T>`

The following static members are recognized by Glaze (checked via concepts):

| Member | Concept | Purpose |
|--------|---------|---------|
| `value` | `global_meta_t<T>` | Field registration tuple (key/value pairs) |
| `keys` | `meta_keys<T>` | Separate key array (used with value-only registrations) |
| `construct` | `global_construct_t<T>` | Custom constructor function |
| `modify` | `global_modify_t<T>` | Override specific fields of an aggregate |
| `unknown_write` | `has_unknown_writer<T>` | Handler for extra keys during write |
| `unknown_read` | `has_unknown_reader<T>` | Handler for unknown keys during parse |
| `self_constraint` | (checked with `requires`) | Self-validation constraint |
| `name` | `named<T>` | Override the type's string name |
| `tag` | `tagged<T>` | Variant discriminator tag name |
| `ids` | `ided<T>` | Variant type ID array |
| `version` | `versioned<T>` | Semver for the type |
| `skip(sv, meta_context)` | `meta_has_skip<T>` | Compile-time field skip predicate |
| `skip_if(int, sv, meta_context)` | `meta_has_skip_if<T>` | Runtime field skip predicate |
| `requires_key(sv, bool)` | `meta_has_requires_key<T>` | Required-field policy per key |
| `custom_read` | `custom_read<T>` | Flag: prevents ambiguous partial specialization |
| `custom_write` | `custom_write<T>` | Flag: prevents ambiguous partial specialization |
| `mimic` (type alias) | `has_mimic<T>` | Declare this type mimics another's serialization |

### 2.3 Typical Global Meta Registration

```cpp
struct MyStruct {
    int x;
    std::string name;
};

template <>
struct glz::meta<MyStruct> {
    using T = MyStruct;
    static constexpr auto value = glz::object("x", &T::x, "name", &T::name);
};
```

The `object(...)` wrapper produces a `glz::tuple` of alternating `string_view` / member-pointer elements. This is what `meta_v<T>` resolves to.

### 2.4 Local (In-Struct) Registration via `T::glaze`

```cpp
struct MyStruct {
    int x;
    std::string name;

    struct glaze {
        using T = MyStruct;
        static constexpr auto value = glz::object("x", &T::x, "name", &T::name);
    };
};
```

The concept check `local_meta_t<T>` is: `requires { T::glaze::value; }`.  
The priority rule in `meta_wrapper_v<T>`:
1. `T::glaze::value` (local) checked first
2. `meta<T>::value` (global) second
3. `modify_t<T>` (aggregate+override) third
4. Fallback: `empty{}` (empty tuple)

---

## 3. The `glz_meta` Macro and Alternative Registration

No macro named `glz_meta` was found in the studied files. However, the library supports two registration styles that replace what such a macro might do:

### 3.1 External specialization (the standard approach)
```cpp
template <>
struct glz::meta<T> { static constexpr auto value = ...; };
```

### 3.2 Internal `struct glaze` (local meta)
```cpp
struct T {
    struct glaze { static constexpr auto value = ...; };
};
```

### 3.3 `modify` — Minimal-annotation approach for aggregates
For aggregates that are auto-reflected, `modify` lets you **rename or replace specific fields** without listing all fields:

```cpp
template <>
struct glz::meta<MyAggregate> {
    static constexpr auto modify = glz::object(
        "renamed_x", &MyAggregate::x   // renames field x to "renamed_x"
    );
};
```

Internally, `modify_data_impl<T, true>` intersects the aggregate's field list with the modify tuple to produce a combined object at compile time.

---

## 4. Aggregate / Compiler-Intrinsic Reflection (C++20)

### 4.1 The `reflectable<T>` Concept

From `reflect.hpp`, the aggregate path is triggered when the concept `reflectable<T>` is satisfied (defined in `common.hpp`, not studied directly, but used here). The specialization:

```cpp
// reflect.hpp, lines 469–484
template <class T>
   requires reflectable<T>
struct reflect<T>
{
   using V = std::remove_cvref_t<T>;
   using tie_type = decltype(to_tie(std::declval<T&>()));

   static constexpr auto keys = member_names<V>;    // compile-time name array
   static constexpr auto size = keys.size();

   template <size_t I>
   using elem = decltype(get<I>(std::declval<tie_type>()));

   template <size_t I>
   using type = member_t<V, decltype(get<I>(std::declval<tie_type>()))>;
};
```

### 4.2 `to_tie()` — The Structured Bindings Trick

`to_tie()` (from `glaze/reflection/to_tuple.hpp`, included in `meta.hpp`) leverages C++20's structured binding decomposition. The canonical trick:

```cpp
// Conceptually:
auto& [a, b, c] = value;           // structured binding
auto tie = std::tie(a, b, c);      // reference tuple
```

The actual implementation enumerates the member count at compile time (using `count_members<T>`) and then constructs a `std::tuple` of lvalue references to each member. This works for any **aggregate type** (no user-defined constructors, no private members) without any annotation.

### 4.3 `member_names<T>` — Compile-Time Field Name Extraction

```cpp
// meta.hpp uses member_names<T> internally (defined in get_name.hpp)
static constexpr auto names = member_names<T>;
```

`member_names<T>` is an `std::array<std::string_view, N>` computed at compile time. Internally it uses the `get_name<Ptr>()` mechanism (from `glaze/reflection/get_name.hpp`) which extracts the member pointer name from the compiler's `__PRETTY_FUNCTION__` / `__FUNCSIG__` macros by:

1. Taking a member pointer `&T::field`
2. Instantiating a function template with that pointer as a non-type template argument
3. Parsing the mangled name string at compile time to extract just the field identifier

This is the **"non-type template parameter name trick"** that avoids needing any user annotation.

### 4.4 `aggregate_accessor<T, I>`

For the `modify_t` path, field access on aggregates is done through:

```cpp
// meta.hpp, lines 167–175
template <class T, size_t I>
struct aggregate_accessor
{
   template <class V>
   constexpr decltype(auto) operator()(V&& value) const
   {
      return glz::get<I>(to_tie(std::forward<V>(value)));
   }
};
```

This is used when the `modify` table doesn't override a given base field — the base aggregate accessor is used instead, unifying both paths.

---

## 5. How Field Names Are Extracted at Compile Time

Two distinct mechanisms exist depending on the registration path:

### 5.1 Explicit meta path: `get_key_element<T, I>()`

```cpp
// reflect.hpp, lines 173–193
template <class T, size_t I>
consteval sv get_key_element()
{
   using V = std::decay_t<T>;
   if constexpr (I == 0) {
      if constexpr (is_object_key_type<decltype(get<0>(meta_v<V>))>) {
         return get<0>(meta_v<V>);   // user provided a string literal
      }
      else {
         return detail::get_name_alloc<0, V>::value;  // extract from member ptr
      }
   }
   else if constexpr (is_object_key_type<decltype(get<I - 1>(meta_v<V>))>) {
      return get<I - 1>(meta_v<V>);  // the element before was a key string
   }
   else {
      return detail::get_name_alloc<I, V>::value;  // extract from member ptr
   }
}
```

The tuple alternates between optional key strings and values (member pointers or lambdas). If a key string precedes a value, that string is used as the JSON key. Otherwise, `get_name<Ptr>()` is called to extract the member field name from the pointer.

### 5.2 `detail::get_name_alloc<I, V>` — Deduplicated Name Storage

```cpp
// reflect.hpp, lines 162–170
template <size_t I, class V>
struct get_name_alloc
{
   static constexpr auto alias = get_name<get<I>(meta_v<V>)>();
   static constexpr auto value = join_v<alias>;
};
```

The `join_v` step allocates a new compile-time `string_literal` containing only the relevant name characters. This reduces binary size by ensuring each unique name is only stored once (the comment notes: "lets the compiler reduce the binary on reflected names").

### 5.3 Aggregate path: `member_names<T>` (array)

For `reflectable<T>` types, all names are already in `member_names<T>` which is a pre-built `std::array<std::string_view, N>` using the non-type template parameter trick described in §4.3. `reflect<T>::keys` is simply assigned this array directly.

### 5.4 `pointer_name_storage<Ptr>` for modify path

```cpp
// meta.hpp, lines 177–183
template <auto Ptr>
struct pointer_name_storage
{
   static constexpr auto alias = get_name<Ptr>();
   static constexpr auto value = join_v<alias>;
};
```

Used by `modify_data_impl` to extract field names from member pointers listed in the `modify` table, enabling it to match `modify` entries against the aggregate's `member_names` array.

---

## 6. Custom Meta Specialization — What Can Be Overridden and How

### 6.1 `custom_meta.hpp` — Detecting Custom Read/Write Functions

This file is a thin inference layer on top of `meta.hpp`. Its purpose: given that a type has `glz::meta<T>::value` returning a `custom_t` wrapper, determine what JSON type the custom handler expects.

```cpp
// custom_meta.hpp, lines 21–33
template <class T>
struct has_custom_meta_impl<T, std::void_t<decltype(glz::meta<T>::value(std::declval<T&>()))>>
{
   using result_type = decltype(glz::meta<T>::value(std::declval<T&>()));
   static constexpr bool value = is_specialization_v<result_type, custom_t>;
};
```

If `meta<T>::value` is a callable (a function/lambda taking `T&`) that returns a `custom_t<From, To>`, then `has_custom_meta_v<T>` is `true`.

From this, three derived concepts are built by inspecting the **second argument type** of the `from` lambda:

```cpp
template <class T>
concept custom_num_t  = has_custom_meta_v<T> && num_t<custom_read_input_t<T>>;

template <class T>
concept custom_str_t  = has_custom_meta_v<T> && str_t<custom_read_input_t<T>>;

template <class T>
concept custom_bool_t = has_custom_meta_v<T> && bool_t<custom_read_input_t<T>>;
```

These enable the serializer to select the correct JSON value type at compile time (number, string, or bool branch).

### 6.2 `custom.hpp` — The `custom_t` Serializer Dispatch

`custom.hpp` defines `from<Format, custom_t<...>>` and `to<Format, custom_t<...>>` specializations that dispatch custom read/write logic. The `custom_t` wrapper type holds:
- `val` — reference to the parent object
- `from` — the read accessor (member pointer, lambda, or `skip`)
- `to` — the write accessor (member pointer or lambda)

**Read dispatch (`from<Format, custom_t>`):**

The dispatcher handles these cases in order:
1. `From == skip` → skip the JSON value entirely
2. `From` is a member function pointer → call it with parsed input
3. `From` is a member object pointer pointing to `std::function` → call the function
4. `From` is a member object pointer → write directly to the member
5. `From` is a concrete invocable lambda:
   - 0 args → skip value, invoke with no args
   - 1 arg (just `T&`) → skip value, invoke
   - 2 args (`T&`, `Input`) → parse `Input`, invoke
   - 3 args (`T&`, `Input`, `ctx`) → parse `Input`, invoke with error context
6. `From` is invocable returning a reference → delegate to that reference's normal deserializer
7. `From` is invocable with `ctx` → same but context-aware

**Write dispatch (`to<Format, custom_t>`):**

1. `To` is a member function pointer → call it (must take 0 args, returns serializable value)
2. `To` is a member object pointer pointing to `std::function` → call function
3. `To` is a member object pointer → serialize the field
4. `To` is invocable (`T&` or `const T&`) → invoke and serialize result
5. `To` is invocable with context → same but with `ctx`

### 6.3 Overridable Behaviors

The full table of what can be customized per type via `glz::meta<T>`:

| Customization | Mechanism | Effect |
|---------------|-----------|--------|
| Field list | `value = glz::object(...)` | Replaces all fields |
| Single field override | `modify = glz::object(...)` | Renames/replaces specific fields on aggregates |
| Custom read/write | `value = [](T& self){ return glz::custom(...); }` | Full control per-field |
| Type name | `name = "MyType"` | Overrides type name in schema/errors |
| Variant tag | `tag = "type"` | Discriminator key for variants |
| Variant IDs | `ids = std::array{...}` | Maps variant alternatives to JSON type strings |
| Version | `version = {1,2,3}` | Semver embedding |
| Unknown keys | `unknown_read` / `unknown_write` | Handle extra/unknown JSON keys |
| Mimic type | `using mimic = std::string` | Pretend serialization shape matches another type |
| Skip fields | `skip(sv, meta_context) -> bool` | Compile-time field exclusion |
| Skip fields (runtime) | `skip_if(int, sv, meta_context) -> bool` | Value-based field exclusion |
| Required fields | `requires_key(sv, bool) -> bool` | Per-key required policy |

---

## 7. The `reflect<T>` Unifying Interface

### 7.1 Structure

```cpp
template <class T>
struct reflect;
// specializations for:
// - glaze_object_t / glaze_flags_t / glaze_enum_t (explicit meta, size==0 edge case)
// - glaze_object_t / glaze_flags_t / glaze_enum_t (explicit meta, size>0)
// - glaze_merge_t<T>  (flattened merge of sub-objects)
// - meta_keys<T>       (key/value-separate registration)
// - glaze_array_t<T>   (array-like meta)
// - reflectable<T>     (aggregate, zero annotation)
// - readable_map_t<T>  (maps, size = 0)
// - is_memory_object<T> (pointer/smart-pointer wrappers)
```

### 7.2 Universal Interface

All specializations expose the same surface:
```cpp
reflect<T>::size           // constexpr size_t: number of fields
reflect<T>::keys           // std::array<sv, size>: field names
reflect<T>::values         // tuple: field accessors (member ptrs / lambdas / accessors)
reflect<T>::template elem<I>  // type alias: the raw accessor type at index I
reflect<T>::template type<I>  // type alias: the dereferenced field type (member_t applied)
```

### 7.3 How Serializers Use `reflect<T>`

Serializers iterate fields via:

```cpp
// Pattern used throughout glaze serializers:
constexpr auto N = reflect<T>::size;
for_each<N>([&]<auto I>() {
   constexpr auto key   = reflect<T>::keys[I];
   constexpr auto& val  = get<I>(reflect<T>::values);
   auto& field = get_member(obj, val);   // dereference member ptr or invoke accessor
   // serialize key, then field...
});
```

The `get_member(obj, accessor)` function handles whether the accessor is:
- A member pointer (`obj.*ptr`)
- A callable/functor → invokes it with `obj`

### 7.4 The `glaze_merge_t` Specialization

For types with multiple sub-objects merged into one JSON object (`glz::merge`), `reflect<T>` **flattens** all sub-type fields at compile time:

```cpp
// reflect.hpp, lines 331–409 (summary)
template <class T> requires(glaze_merge_t<T>)
struct reflect<T> {
   // Concatenates keys and values from all sub-types
   // Uses merge_accessor<ParentType, OuterIdx, InnerIdx> functors
   // that chain: parent.member_ptr → sub_field
   static constexpr auto keys;    // merged & deduplicated
   static constexpr auto values;  // merge_accessor tuple
   static constexpr bool unique_keys;  // asserted at compile time
};
```

### 7.5 `keys_wrapper` — Hash Lookup for Non-struct Key Sets

```cpp
// reflect.hpp, lines 203–243
template <const auto& Keys>
struct keys_wrapper { /* sentinel type */ };

template <const auto& Keys>
struct reflect<keys_wrapper<Keys>> {
   static constexpr auto size  = Keys.size();
   static constexpr auto keys  = /* convert to sv array */;
   static constexpr auto values = /* index array 0..N-1 */;
};
```

Used for variant ID dispatch and other "hash over a key set without a struct" scenarios.

---

## 8. Key Design Patterns

### 8.1 Compile-time Priority Chain

Every meta accessor (`meta_wrapper_v`, `meta_v`, `meta_construct_v`, etc.) follows the same priority pattern:
```
local (T::glaze) > global (glz::meta<T>) > automatic/default
```

### 8.2 Concept-Driven Dispatch (Zero Runtime Cost)

Every branch is selected at compile time via concepts/`if constexpr`. There are no virtual dispatch, no runtime type erasure, and no heap allocation. The entire reflection system is `consteval` / `constexpr`.

### 8.3 IIFE for Inline `constexpr` Initialization

```cpp
template <class T>
inline constexpr decltype(auto) meta_wrapper_v = [] {
   if constexpr (local_meta_t<T>) { return T::glaze::value; }
   else if constexpr (global_meta_t<T>) { return meta<T>::value; }
   ...
}();
```

Lambda-immediately-invoked expressions (`[]{ ... }()`) are used throughout to compute `inline constexpr` variables with complex conditional logic, avoiding the need for helper function templates.

### 8.4 Separate `keys` and `values` for `meta_keys<T>`

Some types register keys and values **separately** (two distinct arrays rather than an alternating tuple). The concept `meta_keys<T>` covers this case, and `reflect<T>` for such types uses:
```cpp
static constexpr auto values = meta_wrapper_v<T>;   // value-only array
static constexpr auto keys   = c_style_to_sv(meta_keys_v<T>);  // key array
```

### 8.5 `modify` — Non-intrusive Aggregate Extension

The `modify` mechanism is a compile-time "patch" system. `modify_data_impl<T>` computes:
- Which base aggregate fields are replaced (have an entry in `modify`) → uses `modify_data::element<I>` as the new accessor
- Which base aggregate fields are untouched → uses `aggregate_accessor<T, I>` (direct `to_tie` access)
- Which `modify` entries are **new** (have no corresponding base field by name) → added as extra fields

This is done entirely with `consteval` index arithmetic, producing a final `glz::tuple` identical in structure to an explicit `meta::value` tuple.

### 8.6 Binary Size Reduction via `get_name_alloc`

The `detail::get_name_alloc<I, V>` struct allocates a fresh `string_literal` for each unique name. The `join_v<alias>` step ensures that the compiler can fold identical names into a single string constant rather than duplicating the compiler-mangled function name string that `get_name` originally extracts from.

---

## 9. Open Questions

1. **`to_tie()` implementation details**: The file `glaze/reflection/to_tuple.hpp` is not studied here. How exactly does it count members (`count_members<T>`) and build the structured-binding tie? Does it use `pfr`-style tricks or custom counting?

2. **`get_name<Ptr>()` implementation**: The file `glaze/reflection/get_name.hpp` is not studied. What exactly does it do with `__PRETTY_FUNCTION__`/`__FUNCSIG__`? How does it handle MSVC vs Clang vs GCC differences?

3. **`GLZ_REFLECTION26` path**: `reflect.hpp` has a conditional `#include <meta>` for the P2996 reflection proposal (`GLZ_REFLECTION26`). The findings note that `is_reflect_enum<T>` types do NOT get a `reflect<T>` specialization and are handled inline in serializers. How complete is this P2996 path? What replaces `get_name`?

4. **`glaze_merge_t` trigger**: What does `glz::merge` look like as a user-facing API? The `reflect<T>` merge specialization references `meta_v<T>` as a tuple of member pointers to sub-objects — what does `glz::meta<T>::value` look like for a merge type?

5. **`member_t<V, Accessor>` utility**: Used extensively in `reflect<T>::type<I>` to compute the final field type after applying `get_member`. Not studied in detail — does it handle lambdas, member pointers, and `aggregate_accessor` uniformly?

6. **`meta_has_requires_key<T>` concept**: Mentioned in `reflect.hpp`'s `required_fields()` but the concept definition is not in the studied files. Where is it defined?

7. **Thread safety of `inline constexpr` variables**: All the `meta_wrapper_v<T>`, `reflect<T>::keys`, etc. are `inline constexpr` static storage. Is there any concern about initialization order between TUs?

8. **`skip` vs `always_skipped`**: The `maybe_skipped<Opts, T>` computation references `always_skipped<field_t<T,I>>`. What types are `always_skipped`? Function pointers? Void types?

9. **Performance of the `modify` path**: The `modify_data_impl` does `consteval` linear scans (`find_replacement_impl`) which are O(N×M) in field count × modify entries. At what scale does this become a compile-time concern?

10. **`json_schema_t` and `glaze_json_schema`**: There are local (`T::glaze_json_schema`) and global (`json_schema<T>`) schema extension points. How do they interact with the reflection system for schema generation?

---

## 10. Code Examples Extracted from Source

### Example A: How `meta_v<T>` is Resolved
```cpp
// meta.hpp, lines 472–479
template <class T>
inline constexpr auto meta_v = []() -> decltype(auto) {
   if constexpr (meta_keys<T>) {
      return meta_wrapper_v<decay_keep_volatile_t<T>>;  // return the wrapper (keys separate)
   }
   else {
      return meta_wrapper_v<decay_keep_volatile_t<T>>.value;  // unwrap to inner tuple
   }
}();
```

### Example B: The Object Wrapper Types
```cpp
// meta.hpp, lines 53–90
namespace detail {
   template <class T> struct Array  { T value; };
   template <class T> struct Object { T value; };
   template <class T> struct Enum   { T value; };
   template <class T> struct Flags  { T value; };
}
```
These tag types distinguish the serialization mode: JSON object, array, enum string/int, or bit-flags object.

### Example C: Full `reflect<T>` for Explicit Meta
```cpp
// reflect.hpp, lines 264–300
template <class T>
   requires(!meta_keys<T> && !glaze_merge_t<T> &&
            (glaze_object_t<T> || glaze_flags_t<T> || glaze_enum_t<T>) &&
            (tuple_size_v<meta_t<T>> != 0))
struct reflect<T>
{
   using V = std::remove_cvref_t<T>;
   static constexpr auto value_indices = filter_indices<meta_t<V>, not_object_key_type>();

   static constexpr auto values = []<size_t... I>(std::index_sequence<I...>) {
      return tuple{get<value_indices[I]>(meta_v<T>)...};
   }(std::make_index_sequence<value_indices.size()>{});

   static constexpr auto size = tuple_size_v<decltype(values)>;

   static constexpr auto keys = []<size_t... I>(std::index_sequence<I...>) {
      std::array<sv, size> res{};
      ((res[I] = get_key_element<T, value_indices[I]>()), ...);
      return res;
   }(std::make_index_sequence<value_indices.size()>{});
};
```

`filter_indices<Tuple, not_object_key_type>()` picks out the non-string elements (i.e., the value/pointer positions) from the alternating key/value tuple. The keys array is filled by calling `get_key_element` for each value index, which looks backward one position in the tuple for an optional string key.

### Example D: `modify_data_impl` — The Aggregate Patch Engine
```cpp
// meta.hpp, lines 218–337 (abbreviated)
template <class T>
struct modify_data_impl<T, true>
{
   static constexpr auto object = get_modify_object<T>();   // T::glaze::modify or meta<T>::modify
   static constexpr auto tuple  = object.value;
   static constexpr auto indices = compute_value_indices<tuple_t>();

   // For each position in modify's value tuple, find the base field index by name:
   template <size_t EntryPos>
   static consteval size_t base_index() {
      // If it's a member pointer: match by pointer_name (extracted via get_name<Ptr>())
      // If it has an explicit key: match by that key string
      // Otherwise: modify_npos (new field)
   }

   // For each base field, find the replacement in modify (if any):
   template <size_t BaseIndex>
   static consteval size_t find_replacement() { ... }
};
```

### Example E: `meta_context` — Serialize vs. Parse Awareness
```cpp
// meta.hpp, lines 29–32
struct meta_context {
   operation op = operation::serialize;
};
```
Passed to `skip(sv, meta_context)` so field skip predicates can behave differently during serialization vs. parsing — e.g., skip a field when writing but require it when reading.
