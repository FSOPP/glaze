# Core Concepts & Traits — Findings

**Domain:** core-concepts-traits  
**Files studied:**
- `include/glaze/core/traits.hpp`
- `include/glaze/core/constraint.hpp`
- `include/glaze/core/cast.hpp`
- `include/glaze/core/wrappers.hpp`
- `include/glaze/core/wrapper_traits.hpp`

---

## Summary of the Type System Architecture

Glaze's type system is built on three interlocking pillars:

1. **Trait markers** — lightweight `struct`/`concept` pairs that tag types with semantic meaning (e.g. `specified`, `is_cast`, `is_read_constraint`). These are resolved entirely at compile time.

2. **Wrapper types** — thin structs that hold a reference (`T& val`) to the real data and carry extra compile-time metadata (e.g. how to serialize, what constraint to enforce, what cast to apply). The library dispatches to the appropriate `from<Format, T>` / `to<Format, T>` specialisation based on the wrapper type.

3. **`from` / `to` partial specialisations** — the actual serialization/deserialization entry-points. Every wrapper or constraint type provides a matching `from<Format, T>` and/or `to<Format, T>` specialisation, which is the mechanism by which type dispatch occurs.

The architecture is almost entirely policy-based/compile-time: there are no virtual functions, no RTTI, and no runtime type maps. Dispatch is resolved through template specialisation matching.

---

## Categorized Breakdown of All Traits and Concepts

### 1. `traits.hpp` — Opt-out from Reflection

| Symbol | Kind | Description |
|--------|------|-------------|
| `glz::specified<T>` | `struct` (default `false_type`) | Marks a type as having *explicit* `glz::meta` / `to`/`from` implementations. When P2996-style static reflection is active, specialise this to `true_type` to prevent ambiguous auto-generated specialisations. |
| `glz::is_specified<T>` | `concept` | Satisfied when `specified<remove_cvref_t<T>>::value` is `true`. |

**Key insight:** `specified` is a pure opt-out guard. It is `false` by default; users only specialise it to prevent the reflection machinery from generating conflicting overloads.

---

### 2. `constraint.hpp` — Validation Wrappers

Two separate constraint families are defined.

#### 2a. `read_constraint_t<T, Target, Constraint, Message>`

| Member | Type/Value | Role |
|--------|-----------|------|
| `glaze_wrapper` | `true` | Identifies this as a glaze wrapper |
| `glaze_reflect` | `false` | Prevents reflection from inspecting internals |
| `message` | `string_view` | Error message emitted on violation |
| `target_t` | `decltype(Target)` | The member pointer or getter lambda for the field being validated |
| `constraint_t` | `decltype(Constraint)` | The callable that validates the parsed value |
| `value_type` | `remove_cvref_t<member_t<T, target_t>>` | Resolved type of the target field |
| `val` | `T&` | Reference to the parent object |
| `target` | `constexpr` | The field accessor |
| `constraint` | `constexpr` | The constraint callable |

**Concept `is_read_constraint<T>`:** requires `!T::glaze_reflect`, `T::target_t`, and `T::constraint_t` to exist.

**Supported constraint shapes (all resolved at compile time):**

| Constraint form | Condition checked |
|-----------------|-------------------|
| Member function pointer `bool (T::*)(InputType)` | Single-argument method returning `bool` |
| Member `std::function<bool(InputType)>` | Via `function_traits` |
| Free/lambda `bool(T&, InputType)` — two concrete args | Via `invocable_args_t` |

The `from<Format, is_read_constraint T>::op` method:
1. Parses the raw input into a temporary.
2. If `check_skip_read_constraint(Opts)` is false, invokes the constraint.
3. On failure: sets `ctx.error = error_code::constraint_violated` and attaches the error message.
4. On success: assigns the temporary to the target field.

The `to<Format, is_read_constraint T>::op` method simply serializes the current value of the target field — no constraint is checked on write.

**Factory:**
```cpp
// Creates a callable that, given a T&, returns a read_constraint_t wrapping it
template <auto Target, auto Constraint, string_literal Message>
constexpr auto read_constraint = read_constraint_impl<Target, Constraint, Message>();
```

#### 2b. `self_constraint_t<T, Constraint, Message>`

| Member | Type/Value | Role |
|--------|-----------|------|
| `glaze_reflect` | `false` | Prevents reflection |
| `message` | `string_view` | Error message |
| `constraint_t` | `decltype(Constraint)` | Callable accepting `T&` or `const T&` and returning `bool` |
| `value_type` | `T` | The type being validated |
| `val` | `T&` | Reference to the value |

**Concept `is_self_constraint<T>`:** requires `!T::glaze_reflect`, `!is_read_constraint<T>`, `T::constraint_t`, `T::value_type`, and accessible `t.val`.

**Behaviour:** `from<Format, is_self_constraint T>::op` runs the constraint on the *already-held* `val` (it does NOT parse anything — the parsing is assumed to have already happened elsewhere). Sets the same `error_code::constraint_violated` on failure.

**Factory:**
```cpp
template <auto Constraint, string_literal Message>
constexpr auto self_constraint = self_constraint_impl<Constraint, Message>();
```

---

### 3. `cast.hpp` — Type-Cast Wrappers

#### `cast_t<T, Target, CastType>`

| Member | Type/Value | Role |
|--------|-----------|------|
| `glaze_reflect` | `false` | Prevents reflection |
| `target_t` | `decltype(Target)` | Member pointer or invocable getter |
| `cast_type` | `CastType` | The intermediate type used for I/O |
| `val` | `T*` | Pointer to the parent object (note: pointer, not reference) |
| `target` | `constexpr` | The field accessor |

**Concept `is_cast<T>`:** requires `!T::glaze_reflect`, `T::target_t`, and `T::cast_type`.

**`from<Format, is_cast T>::op`:**
1. Default-constructs a `CastType` temporary.
2. Parses the input into that temporary.
3. Assigns via `static_cast<Field>(temp)` into the real field.

**`to<Format, is_cast T>::op`:**
- Reads the real field value, `static_cast`s it to `CastType`, then serializes.

Both support member object pointers *and* invocable getters (lambdas returning a reference).

A `no_header` overload exists on the writer for binary format optimisation.

**Factory:**
```cpp
// glz::cast<&T::integer, double>  → read/write integer field as a double
template <auto Target, class CastType>
constexpr auto cast = cast_impl<Target, CastType>();
```

---

## Wrapper Types Catalog

All wrapper types live in `wrappers.hpp`. Every wrapper struct follows the same conventions:
- `static constexpr bool glaze_wrapper = true;`
- `using value_type = T;`
- `T& val;`  (except `cast_t` which uses `T*`)
- Optional `static constexpr auto glaze_reflect = false;` to suppress reflection

### Full Catalog

| Wrapper | Template params | Purpose |
|---------|----------------|---------|
| `quoted_t<T>` | `T` | Treats a value as a pre-serialized JSON string; avoids double-parsing. Deserialize as string, then parse inner value. |
| `escape_bytes_t<T>` | `T` | Treats char arrays / byte sequences as raw bytes to be fully hex/escape-encoded. |
| `opts_wrapper_t<T, OptsMemPtr>` | `T`, `auto OptsMemPtr` | Temporarily overrides a single `opts` field (identified by `OptsMemPtr`) while processing this member. |
| `custom_t<T, From, To>` | `T`, `From`, `To` | Registers completely custom read (`From`) and write (`To`) callables for a field. |
| `max_length_t<T, MaxLen>` | `T`, `size_t MaxLen` | Caps the maximum parsed length of strings or array/vector elements. |
| `read_constraint_t<T, Target, Constraint, Message>` | (see §2a) | Validates a field value on read with a user-supplied predicate. |
| `self_constraint_t<T, Constraint, Message>` | (see §2b) | Validates the entire object after reading. |
| `cast_t<T, Target, CastType>` | (see §3) | Reads/writes a field via an intermediate cast type. |

### `opts_wrapper_t` convenience aliases

These are the public API wrappers created via `opts_wrapper<MemPtr, tag>()`:

| Public name | Tag | Behaviour |
|-------------|-----|-----------|
| `glz::append_arrays<MemPtr>` | `append_arrays_opt_tag` | New data is appended rather than overwriting existing container elements |
| `glz::bools_as_numbers<MemPtr>` | `bools_as_numbers_opt_tag` | Serialize/deserialize `bool` as `0`/`1` instead of `true`/`false` |
| `glz::quoted_num<MemPtr>` | `quoted_num_opt_tag` | Read/write numbers as JSON strings |
| `glz::string_as_number<MemPtr>` | `string_as_number_opt_tag` | Treat string-like types as numeric (no quotes) |
| `glz::unquoted<MemPtr>` | `unquoted_opt_tag` | Write string-like types without enclosing quotes |
| `glz::partial_read<MemPtr>` | `&opts::partial_read` | Stop parsing after this field is filled |
| `glz::escape_bytes<MemPtr>` | *(uses `escape_bytes_t` directly)* | Fully escape char-array bytes |
| `glz::max_length<MemPtr, N>` | *(uses `max_length_t` directly)* | Limit max parsed length |

**Deprecated aliases:** `glz::raw` (→ use `glz::unquoted`), `glz::number` (→ use `glz::string_as_number`).

---

## Type Dispatch Mechanism

Glaze's dispatch is a pure compile-time template specialisation mechanism. There is no runtime switch or virtual dispatch. The chain works as follows:

### 1. Concept-gated `from`/`to` specialisations

Each wrapper/constraint/cast type has a matching partial specialisation:

```cpp
template <uint32_t Format, is_read_constraint T>
struct from<Format, T> { ... };

template <uint32_t Format, is_cast T>
struct to<Format, T> { ... };
```

C++ picks the most specific matching specialisation. The concept (`is_read_constraint`, `is_cast`, `is_self_constraint`, `is_opts_wrapper`) acts as the selector.

### 2. `glaze_reflect = false` as a circuit-breaker

All wrappers set `glaze_reflect = false`. This prevents the generic reflection-based dispatcher from also matching them, ensuring exactly one `from`/`to` specialisation fires.

### 3. `glaze_wrapper = true` sentinel

`glaze_wrapper` is a common tag used by higher-level dispatch code (`wrapper_traits.hpp` aggregates all wrapper headers) to identify "this is a glaze-managed wrapper, not a raw user type".

### 4. `wrapper_traits.hpp` aggregation

`wrapper_traits.hpp` simply includes both `constraint.hpp` and `wrappers.hpp`. This single include gives consuming code access to every wrapper concept/trait in one shot, which is the expected include for code that needs to test `is_opts_wrapper`, `is_read_constraint`, `is_self_constraint`, or `is_cast`.

### 5. Format-parameterized dispatch

Every `from`/`to` specialisation is templated on `uint32_t Format`. This means the *same* wrapper type can serialize differently for JSON vs. BEVE (binary) vs. CSV without any runtime branching — the format is baked into the template instantiation.

### 6. Flow summary

```
User field registered with a wrapper (e.g. glz::cast<&T::x, double>)
  └─► At parse/serialize time, field value is wrapped: cast_t{&obj}
        └─► Compiler instantiates from<Format, cast_t<...>>
              └─► Checks concept is_cast<cast_t<...>> → true
                    └─► op() runs: parse into CastType temp, static_cast, assign
```

---

## Open Questions

1. **Where is the core type category taxonomy?** The five studied files do not define the primary type-category traits (`is_glaze_object`, `array_t`, `map_t`, `string_t`, `num_t`, etc.). These likely live in `include/glaze/core/common.hpp` (imported by `constraint.hpp` and `cast.hpp` but not studied). The dispatch for fundamental categories is absent from these files.

2. **`is_opts_wrapper` concept** — defined in `wrappers.hpp` but no `from`/`to` specialisation for `opts_wrapper_t` appears in these files. Where is the actual read/write logic for `bools_as_numbers`, `quoted_num`, etc.?

3. **`quoted_t` has no `from`/`to` here** — `quoted_t` is declared but its serializer specialisation is absent from these files. It likely lives in a format-specific file (e.g. `json/read.hpp`).

4. **`custom_t` serializer** — similarly declared but no `from`/`to` found here.

5. **`check_skip_read_constraint(Opts)`** — a compile-time opts check referenced in `constraint.hpp`. The exact opts flag name is not visible without reading `opts.hpp`.

6. **`member_t<T, target_t>`** — a utility alias used in `constraint.hpp` to resolve a member pointer to its value type. Defined in `common.hpp` (not studied).

7. **`invocable_args_t`, `invocable_result_t`, `is_invocable_concrete`** — type-function utilities used in `constraint.hpp`. Source not visible from the studied files.

8. **Interaction with P2996 reflection** — `traits.hpp` mentions P2996 static reflection as an optional feature. How `specified<T>` is queried by the reflection machinery, and what "auto-generates" specialisations when reflection is on, is not visible from these files alone.
