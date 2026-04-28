# Glaze Reflection System — Deep Findings
**Domain:** reflection-system  
**Run:** 3  
**Date:** 2026-04-28  
**Files studied:**
- `include/glaze/reflection/` (all headers)
- `include/glaze/core/to_tuple.hpp`
- `include/glaze/core/reflect.hpp`
- `include/glaze/core/meta.hpp`

---

## 1. Aggregate Reflection Mechanism — C++20 Structured Bindings

Two backends exist, gated on `GLZ_REFLECTION26`:

| Guard | Mechanism |
|-------|-----------|
| `GLZ_REFLECTION26` | C++26 P2996 `std::meta` |
| Otherwise | Structured-binding dispatch + `__PRETTY_FUNCTION__` NTTP trick |

### `reflectable` concept (`include/glaze/core/common.hpp`)

```cpp
// P2996 path
concept reflectable = std::is_class_v<std::remove_cvref_t<T>> &&
   !(is_no_reflect<T> || glaze_t<T> || meta_keys<T> || range<T> || ...);

// Traditional path — requires aggregate
concept reflectable = std::is_aggregate_v<std::remove_cvref_t<T>> && std::is_class_v<...> && ...;
```

### Member counting (`to_tuple.hpp`) — recursive `any_t` probe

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
        return count_members<V, Args..., any_t>;  // recurse
    else
        return sizeof...(Args);                   // stop: field count found
}();
```

**Hard limit:** `max_pure_reflection_count = 128`.

---

## 2. `to_tie()` / `to_tuple()` Function Design

### Traditional — exhaustive `constexpr if` dispatch (N=0 to N=128)

```cpp
template <class T, size_t N = detail::count_members<T>>
GLZ_ALWAYS_INLINE constexpr decltype(auto) to_tie(T&& t)
{
    if constexpr (N == 0)      return tuple{};
    else if constexpr (N == 1) { auto& [p] = t; return glz::tie(p); }
    else if constexpr (N == 2) { auto& [p0, p1] = t; return glz::tie(p0, p1); }
    // ... up to N == 128
}
```

Each branch uses a C++17 structured binding then wraps in `glz::tie(...)` — a **reference tuple** (`tuple<T0&, T1&, ...>`).

### P2996 — meta-splice, no dispatch table

```cpp
template <size_t I, class T>
GLZ_ALWAYS_INLINE constexpr auto& get_member_ref(T& obj) {
    constexpr auto member = member_info_at<std::remove_cvref_t<T>, I>::info();
    return obj.[:member:];   // P2996 splice
}

template <class T, size_t... Is>
GLZ_ALWAYS_INLINE constexpr auto to_tie_p2996_impl(T& t, std::index_sequence<Is...>) {
    return glz::tie(get_member_ref<Is>(t)...);
}
```

### `get_ptr()` — bridge from `to_tie` to the NTTP trick

```cpp
template <size_t N, class T>
constexpr auto get_ptr(T&& t) noexcept {
    auto& p = get<N>(to_tie(t));
    return ptr_t<std::remove_cvref_t<decltype(p)>>{&p};
}
```

---

## 3. Member Name Extraction — `__PRETTY_FUNCTION__` / NTTP Trick

The core insight: when a **pointer to a field** is passed as an NTTP, compilers embed the field name in `__PRETTY_FUNCTION__`.

### Calibration via sentinel

```cpp
struct GLAZE_REFLECTOR { int GLAZE_FIELD; };

struct reflect_field {
    static constexpr auto name  = get_name_impl<0, GLAZE_REFLECTOR>;
    static constexpr auto end   = name.substr(name.find("GLAZE_FIELD") + sizeof("GLAZE_FIELD") - 1);
    static constexpr auto begin = name[name.find("GLAZE_FIELD") - 1];
};
```

### Name extraction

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

Where `get_name_impl` forces the compiler to embed the field name:

```cpp
template <class T>
extern const T external;  // never defined, used only as NTTP

template <auto Ptr>
[[nodiscard]] consteval auto mangled_name() { return GLZ_PRETTY_FUNCTION; }

template <auto N, class T>
constexpr std::string_view get_name_impl =
    mangled_name<get_ptr<N>(external<std::remove_volatile_t<T>>)>();
```

---

## 4. P2996 Reflection Support

**Enables vs. traditional approach:**
- Non-aggregates (custom constructors, private members via `unchecked()` context) become reflectable
- Inheritance handled automatically via `nonstatic_data_members_of`
- No 128-member limit
- No dispatch table boilerplate in `to_tie`
- First-class enum reflection via `std::meta::enumerators_of` + `identifier_of`

**Compiler divergences handled:**

| Feature | Bloomberg Clang | GCC |
|---------|----------------|-----|
| `enumerators_of` array | `reflect_constant_array()` + splice | `std::define_static_array()` + span |
| Runtime enum lookup | `template for` | Pre-built lookup table |
| Type name | Unqualified | Qualified |

The `reflect<T>` consumer interface is **unchanged** — P2996 is an implementation detail.

---

## 5. The `reflect<T>` Unified Interface

Nine specializations, selected by `requires` clauses. The auto-reflection path:

```cpp
template <class T>
  requires reflectable<T>
struct reflect<T> {
    using V        = std::remove_cvref_t<T>;
    using tie_type = decltype(to_tie(std::declval<T&>()));

    static constexpr auto keys = member_names<V>;     // array<string_view, N>
    static constexpr auto size = keys.size();

    template <size_t I>
    using elem = decltype(get<I>(std::declval<tie_type>()));   // reference type

    template <size_t I>
    using type = member_t<V, decltype(get<I>(std::declval<tie_type>()))>;
};
```

Note: `reflectable<T>` specialization has **no `values` member** — serializers call `to_tie(obj)` directly. Annotated types have `reflect<T>::values` as a tuple of member pointers.

Key helper aliases used throughout serializers:

```cpp
template <class T, size_t I> using elem_t  = reflect<T>::template elem<I>;
template <class T, size_t I> using refl_t  = reflect<T>::template type<I>;
template <class T, size_t I> using field_t = std::remove_cvref_t<refl_t<T, I>>;
```

---

## 6. How Serializers Consume the Reflection Interface

Uniform loop pattern:

```cpp
for_each<reflect<T>::size>([&]<auto I>() {
    constexpr auto key   = reflect<T>::keys[I];
    using FieldType      = field_t<T, I>;
    // reflectable:  get_member(value, get<I>(to_tie(value)))
    // annotated:    get_member(value, get<I>(reflect<T>::values))
});
```

Public API: `for_each_field(T& value, Callable&&)` — fold expression over `to_tie`.

`reflect<T>::keys` feeds compile-time perfect hash maps for O(1) key lookup during deserialization. Integer keys (enums, variant discriminants) use `int_keys_info_t` with 8 fallback strategies.

---

## 7. Edge Cases

| Case | Status | Notes |
|------|--------|-------|
| **Unions** | ❌ Not supported | `is_class_v` is false for unions; structured bindings undefined for unions |
| **Inheritance** | ✅ Traditional (simple) / ✅ P2996 | Traditional counts all fields up to 128; P2996 uses `nonstatic_data_members_of` |
| **Bit fields** | ❌ Not supported | Cannot take address of bit field; no concept guard — compile error deep in `get_ptr` |
| **Templates** | ✅ Concrete instantiations | Each `MyStruct<int>`, `MyStruct<double>` gets its own `reflect<T>` |
| **Custom constructors** | ❌ Traditional / ✅ P2996 | Traditional requires aggregate; P2996 removes restriction |
| **Empty structs** | ✅ | `N==0` returns `tuple{}`, `size==0`, serializers produce `{}` |
| **`const`/`volatile` members** | ⚠️ | `remove_volatile_t` applied; historical const issue #1568 partially fixed |

---

## 8. Other Components

**`requires_key.hpp`** — single concept:

```cpp
concept meta_has_requires_key = requires(T t, const std::string_view s, const bool is_nullable) {
    { glz::meta<std::remove_cvref_t<T>>::requires_key(s, is_nullable) } -> std::same_as<bool>;
};
```

Allows per-field required/optional override, consumed by `required_fields<T, Opts>()`.

**`rename_key` customization** — three mutually-exclusive overloads: allocating `std::string`, non-allocating `std::string_view`, and indexed `rename_key<I>()` with access to `member_type_t<T, I>`.

**`glz::merge`** — flattens multiple sub-structs into one JSON object; uses `merge_accessor<V, OuterIdx, InnerIdx>` functors built from a pre-computed `flat_layout` array; enforces unique keys via `static_assert` at compile time.

---

## 9. Open Questions

1. Is `make_reflectable` (`T(glz::make_reflectable) {}`) actually functional in non-P2996 mode? A struct with that constructor is non-aggregate and fails `is_aggregate_v`.
2. No concept guard rejects bit-field structs from `reflectable<T>` — the error manifests deep in template instantiation.
3. Behavior of `volatile` member names under the NTTP trick — any remaining issues after #1568 fix?
4. Multiple inheritance with the traditional path — may miscount via the `any_t` probe if base class constructors interfere with brace-initialization.
5. `std::meta::qualified_name_of` not yet in Bloomberg Clang — `qualified_type_names` option ineffective under P2996 on that compiler.

---

## Architecture Summary

```
User struct T (no annotations)
    │
    ▼ reflectable<T> concept
count_members<T>  ← any_t brace-init probe (traditional) | nonstatic_data_members_of (P2996)
    │
    ▼
to_tie(T& t)  ← structured binding dispatch 0–128 (traditional) | splice (P2996)
              → glz::tuple<T0&, T1&, ...>
    │
    ▼
member_names<T>  ← __PRETTY_FUNCTION__ NTTP per index (traditional) | identifier_of (P2996)
                 → array<string_view, N>
    │
    ▼
reflect<T> { .size, .keys, .elem<I>, .type<I> }
    │
    ▼
Serializers — for_each<N>, compile-time perfect hash, get_member
```
