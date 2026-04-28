# Technical Specification: Reflection System

**Project:** glaze  
**Domain:** reflection-system  
**Source runs:** Run 1 (core-reflection-meta), Run 3 (reflection-system)  
**Status:** Draft

---

## 1. Overview

Glaze's reflection system is a **purely compile-time** mechanism for mapping C++ struct fields to serialization keys and back. It has two independent backends (traditional structured-bindings and C++26 P2996) that both feed a single unified interface (`reflect<T>`) consumed by all serializers. No runtime type information (RTTI), no virtual dispatch, no heap allocation.

The system handles three distinct registration paths:

| Path | Concept | Annotation required | When to use |
|------|---------|--------------------|-|
| Auto-aggregate | `reflectable<T>` | None | Plain public aggregates |
| Inline meta | `glaze_t<T>` (local) | `T::glaze::value` | Inline annotation inside the type |
| Global meta | `glaze_t<T>` (global) | `glz::meta<T>::value` | External annotation (third-party types) |

---

## 2. Member Count Detection

### 2.1 Traditional: `any_t` Brace-Init Probe

For aggregates, glaze counts fields using a compile-time recursive template:

```cpp
struct any_t final {
    template <class T>
      requires(!std::same_as<T, const char*> && !std::same_as<T, std::nullptr_t>)
    [[maybe_unused]] constexpr operator T() const;
    [[maybe_unused]] constexpr operator std::string_view() const { return {}; }
};

template <class T, class... Args>
  requires(std::is_aggregate_v<std::remove_cvref_t<T>>)
inline constexpr auto count_members = [] {
    using V = std::remove_cvref_t<T>;
    if constexpr (requires { V{Args{}..., any_t{}}; })
        return count_members<V, Args..., any_t>;  // recurse: one more field fits
    else
        return sizeof...(Args);                   // stop: field count = args used
}();
```

`any_t` is a universal converter — it can convert to any type (except `const char*` and `nullptr_t` to avoid ambiguous overloads), so `V{any_t{}, any_t{}, ...}` succeeds as long as the aggregate has at least that many fields.

**Hard limit:** `max_pure_reflection_count = 128` fields.

### 2.2 P2996: `nonstatic_data_members_of`

Under `GLZ_REFLECTION26` (C++26 with P2996):

```cpp
constexpr auto count = std::meta::nonstatic_data_members_of(^T).size();
```

No limit, works on non-aggregates (classes with constructors, private members via `unchecked` context), handles inheritance.

---

## 3. `to_tie()` — Struct to Reference Tuple

### 3.1 Traditional: Exhaustive Structured Binding Dispatch

```cpp
template <class T, size_t N = detail::count_members<T>>
GLZ_ALWAYS_INLINE constexpr decltype(auto) to_tie(T&& t)
{
    if constexpr (N == 0)      return tuple{};
    else if constexpr (N == 1) { auto& [p] = t; return glz::tie(p); }
    else if constexpr (N == 2) { auto& [p0, p1] = t; return glz::tie(p0, p1); }
    // ... one branch per N up to N == 128
}
```

Result: `glz::tuple<T0&, T1&, ...>` — a reference tuple. The `glz::tie` wrapper creates it without copying.

### 3.2 P2996: Meta-Splice

```cpp
template <size_t I, class T>
GLZ_ALWAYS_INLINE constexpr auto& get_member_ref(T& obj) {
    constexpr auto member = member_info_at<std::remove_cvref_t<T>, I>::info();
    return obj.[:member:];   // P2996 splice — direct member access by reflection info
}

template <class T, size_t... Is>
GLZ_ALWAYS_INLINE constexpr auto to_tie_p2996_impl(T& t, std::index_sequence<Is...>) {
    return glz::tie(get_member_ref<Is>(t)...);
}
```

No dispatch table, no 128-limit, no structured binding braces. The splice `obj.[:member:]` accesses a member directly from its reflection info.

### 3.3 `get_ptr()` Bridge

```cpp
template <size_t N, class T>
constexpr auto get_ptr(T&& t) noexcept {
    auto& p = get<N>(to_tie(t));
    return ptr_t<std::remove_cvref_t<decltype(p)>>{&p};
}
```

Converts a by-index reference from `to_tie` into a typed pointer, which is then used as an NTTP for name extraction (§4).

---

## 4. Member Name Extraction — The `__PRETTY_FUNCTION__` NTTP Trick

The core insight: when a pointer-to-member is passed as a **Non-Type Template Parameter** (NTTP), the compiler embeds the member name in `__PRETTY_FUNCTION__` (GCC/Clang) or `__FUNCSIG__` (MSVC).

### 4.1 Calibration

A sentinel struct is used to find how the compiler formats the name in `__PRETTY_FUNCTION__`:

```cpp
struct GLAZE_REFLECTOR { int GLAZE_FIELD; };

struct reflect_field {
    static constexpr auto name  = get_name_impl<0, GLAZE_REFLECTOR>;
    // Find where "GLAZE_FIELD" appears, extract the delimiter characters before/after it
    static constexpr auto end   = name.substr(name.find("GLAZE_FIELD") + sizeof("GLAZE_FIELD") - 1);
    static constexpr auto begin = name[name.find("GLAZE_FIELD") - 1];
};
```

This learns the exact compiler-specific wrapping format at compile time.

### 4.2 Name Extraction

```cpp
// Force the pointer into a template parameter — compiler embeds the field name
template <class T>
extern const T external;  // never defined; used only as NTTP source

template <auto Ptr>
[[nodiscard]] consteval auto mangled_name() { return GLZ_PRETTY_FUNCTION; }

template <auto N, class T>
constexpr std::string_view get_name_impl =
    mangled_name<get_ptr<N>(external<std::remove_volatile_t<T>>)>();
```

Then strip the delimiters learned from calibration:

```cpp
template <auto N, class T>
struct member_nameof_impl {
    static constexpr auto name     = detail::get_name_impl<N, T>;
    static constexpr auto tmp      = name.substr(0, name.find(detail::reflect_field::end));
    static constexpr auto stripped = tmp.substr(tmp.find_last_of(detail::reflect_field::begin) + 1);
    static constexpr std::string_view stripped_literal = join_v<stripped>;
};

template <auto N, class T>
inline constexpr auto member_nameof = member_nameof_impl<N, T>::stripped_literal;
```

Result: `member_nameof<0, MyStruct>` returns a `constexpr std::string_view` with the name of field 0.

### 4.3 P2996 Alternative

Under P2996, names come from the standard:

```cpp
constexpr auto name = std::meta::identifier_of(member_info_at<T, I>::info());
```

No compiler-specific parsing required.

---

## 5. `reflect<T>` — The Unified Interface

### 5.1 Specialization Selection

Nine specializations exist, selected by `requires` clauses in priority order:
1. `glaze_t<T>` (explicit annotation — highest priority)
2. `reflectable<T>` (aggregate auto-reflect)
3. Various special types (enums, variants, arrays, maps, etc.)

### 5.2 Auto-Reflect Specialization

```cpp
template <class T>
  requires reflectable<T>
struct reflect<T> {
    using V        = std::remove_cvref_t<T>;
    using tie_type = decltype(to_tie(std::declval<T&>()));

    static constexpr auto keys = member_names<V>;     // array<string_view, N>
    static constexpr auto size = keys.size();

    template <size_t I>
    using elem = decltype(get<I>(std::declval<tie_type>()));   // reference type of field I

    template <size_t I>
    using type = member_t<V, decltype(get<I>(std::declval<tie_type>()))>;
    // Note: NO `values` member — serializers call to_tie(obj) directly
};
```

### 5.3 Annotated Type Specialization

```cpp
template <class T>
  requires glaze_t<T>
struct reflect<T> {
    static constexpr auto& values = meta_v<T>;        // tuple of (key, member_ptr) pairs
    static constexpr auto  keys   = /* extracted from values */;
    static constexpr auto  size   = std::tuple_size_v<std::remove_cvref_t<decltype(values)>> / 2;
    // Has `values` — serializers use reflect<T>::values member pointers directly
};
```

### 5.4 Helper Aliases Used Universally

```cpp
template <class T, size_t I> using elem_t  = reflect<T>::template elem<I>;
template <class T, size_t I> using refl_t  = reflect<T>::template type<I>;
template <class T, size_t I> using field_t = std::remove_cvref_t<refl_t<T, I>>;
```

---

## 6. How Serializers Consume `reflect<T>`

### 6.1 Uniform Iteration Pattern

```cpp
for_each<reflect<T>::size>([&]<auto I>() {
    constexpr auto key   = reflect<T>::keys[I];
    using FieldType      = field_t<T, I>;

    // For reflectable<T>:
    auto& field_ref = get<I>(to_tie(value));

    // For annotated types:
    auto& field_ref = value.*get<I*2+1>(reflect<T>::values);
});
```

The `for_each<N>` is a fold expression that unrolls at compile time.

### 6.2 Public API

```cpp
// User-facing iteration helper
glz::for_each_field(my_struct, [](auto& field, std::string_view key) {
    // called once per field
});
```

### 6.3 Field Lookup in Read Path

`reflect<T>::keys` is passed to the compile-time perfect hash solver (§7 in performance-architecture.md) to build a `hash_info<T>` table. During parsing:

```cpp
constexpr auto& HashInfo = hash_info<keys_t>;
const auto index = decode_hash<JSON, keys_t, HashInfo, HashInfo.type>::op(it, end);
// index → dispatch to field read handler
```

---

## 7. P2996 Compiler Compatibility

| Feature | Bloomberg Clang | GCC P2996 |
|---------|----------------|-----------|
| `enumerators_of` array | `reflect_constant_array()` + splice | `std::define_static_array()` + span |
| Runtime enum → string | `template for` | Pre-built lookup table |
| Type name | Unqualified | Qualified |
| `qualified_name_of` | Not available | Available |

The `reflect<T>` interface is unchanged between implementations — P2996 is an internal detail.

---

## 8. Edge Cases and Limitations

| Case | Status | Notes |
|------|--------|-------|
| **Unions** | ❌ Not supported | `is_class_v` is false for unions |
| **Inheritance** | ✅ Traditional (counted) / ✅ P2996 (explicit) | Traditional counts inherited fields in aggregate total |
| **Bit fields** | ❌ Not supported | Cannot take address of bit field; no concept guard — error manifests deep in `get_ptr` |
| **Template instantiations** | ✅ | `MyStruct<int>` and `MyStruct<double>` each get their own `reflect<T>` |
| **Custom constructors** | ❌ Traditional / ✅ P2996 | Traditional requires `std::is_aggregate_v`; P2996 removes this restriction |
| **Empty structs** | ✅ | `N==0` → `reflect<T>::size == 0` → serializers produce `{}` |
| **>128 fields** | ❌ Traditional / ✅ P2996 | Traditional hard limit at `max_pure_reflection_count = 128` |
| **`volatile` members** | ⚠️ | `remove_volatile_t` applied to avoid issues with NTTP trick |

---

## 9. Extended Reflection Components

### 9.1 `requires_key`

Per-field required/optional override:

```cpp
template <>
struct glz::meta<Config> {
    static constexpr bool requires_key(std::string_view key, bool is_nullable) {
        return key == "version";  // only "version" is required
    }
};
```

### 9.2 `rename_key`

Three overload options (mutually exclusive):

```cpp
// 1. Allocating
static std::string rename_key(std::string_view key);

// 2. Non-allocating
static std::string_view rename_key(std::string_view key);

// 3. Indexed (has access to member type)
template <size_t I>
static std::string_view rename_key();
```

### 9.3 `glz::merge`

Flattens multiple sub-structs into a single JSON object:

```cpp
struct Combined {
    A a;
    B b;
    struct glaze {
        static constexpr auto value = glz::merge<&Combined::a, &Combined::b>;
    };
};
// Serialized as: {"a_field1":..., "a_field2":..., "b_field1":...}
```

Implementation uses a pre-computed `flat_layout` array of `merge_accessor<V, OuterIdx, InnerIdx>` functors. Duplicate keys across merged types are caught by `static_assert` at compile time.

---

## 10. Architecture Diagram

```
User struct T
    │
    ├─ glaze_t<T>? ──────────────────────────────────► glz::meta<T>::value
    │                                                    or T::glaze::value
    │                                                    (tuple of key/ptr pairs)
    │
    └─ reflectable<T>? ──► count_members<T>
                               │ (any_t probe / P2996 nonstatic_data_members_of)
                               │
                           to_tie(obj)
                               │ (structured binding dispatch / P2996 splice)
                               │
                           glz::tuple<T0&, T1&, ...>
                               │
                           member_names<T>
                               │ (__PRETTY_FUNCTION__ NTTP per index / P2996 identifier_of)
                               │
                           array<string_view, N>
                               │
                               └───────────────────────────────────────────────┐
                                                                               ▼
                                                                         reflect<T>
                                                                    { .size, .keys, .elem<I>, .type<I> }
                                                                               │
                                                                     Serializers (JSON, BEVE, CBOR, ...)
                                                                     for_each<N>, perfect hash, get_member
```
