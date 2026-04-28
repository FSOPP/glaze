# Findings: Core Options System (`opts.hpp`, `feature_test.hpp`, `optimization_level.hpp`)

## Summary

Glaze's options system is a **compile-time, type-erased, open-extension** mechanism for controlling
serialization/deserialization behavior. The core insight is that `glz::opts` is a minimal, concrete
struct whose users are expected to **extend via inheritance**, and most advanced options are
**opt-in via extra fields** that the library discovers using C++20 `requires`-expression (structural
detection). This gives a clean default surface while keeping the door open for arbitrarily rich
configurations without paying any cost for unused features.

---

## 1. Format Constants

**File:** `opts.hpp` lines 19–39

```cpp
inline constexpr uint32_t BEVE    = 1;   // Glaze binary
inline constexpr uint32_t CBOR    = 2;   // RFC 8949
inline constexpr uint32_t JSONB   = 3;   // SQLite JSONB
inline constexpr uint32_t BSON    = 4;   // MongoDB BSON 1.1
inline constexpr uint32_t JSON    = 10;
inline constexpr uint32_t JSON_PTR= 20;
inline constexpr uint32_t MSGPACK = 30;
inline constexpr uint32_t NDJSON  = 100; // newline-delimited JSON
inline constexpr uint32_t TOML    = 400;
inline constexpr uint32_t YAML    = 450;
inline constexpr uint32_t STENCIL = 500;
inline constexpr uint32_t MUSTACHE= 501;
inline constexpr uint32_t CSV     = 10000;
inline constexpr uint32_t EETF    = 20000;
// Protocol formats
inline constexpr uint32_t REPE    = 30000;
inline constexpr uint32_t REST    = 30100;
inline constexpr uint32_t JSONRPC = 30200;
```

- All built-in formats are `< 65536`. The range `65536–4294967296` is reserved for user-defined
  formats. This is documented in a comment but not enforced at compile time — a potential pitfall
  for library integrators.
- The `INVALID = 0` sentinel is used as the default template argument for `to<>` and `from<>`
  specialization templates, flagging "no format selected."

---

## 2. The `glz::opts` Struct — Core User-Facing Options

**File:** `opts.hpp` lines 88–108

```cpp
struct opts {
    uint32_t format          = JSON;
    bool null_terminated     = GLZ_NULL_TERMINATED; // default: true (overridable by macro)
    bool comments            = false;  // JSONC-style comment support
    bool error_on_unknown_keys = true;
    bool skip_null_members   = true;   // omit null fields when writing
    bool prettify            = false;
    bool minified            = false;  // faster reads; requires minified input
    bool error_on_missing_keys = false;
    bool partial_read        = false;  // stop at deepest structural object
    uint32_t internal        = 0;      // bitmask, see opts_internal
};
```

### Key design points

| Option | Default | Purpose |
|--------|---------|---------|
| `format` | `JSON` | Selects read/write codec at compile time via `to<Format,T>` / `from<Format,T>` dispatch |
| `null_terminated` | `true` (macro) | Controls padding/SIMD assumptions on input buffer |
| `comments` | `false` | Enables JSONC; off by default for standard compliance and perf |
| `error_on_unknown_keys` | `true` | Safe default; can be relaxed for forward-compatible APIs |
| `skip_null_members` | `true` | Produces smaller output; set `false` to require all fields present on round-trip |
| `prettify` | `false` | Human-readable output |
| `minified` | `false` | When `true`, disables whitespace-skip optimisations (ws_handled flag becomes a no-op) |
| `error_on_missing_keys` | `false` | Enables strict schema enforcement; interacts with `skip_null_members` |
| `partial_read` | `false` | For streaming/extracting a nested object without consuming the whole input |
| `internal` | `0` | Bitmask for library-internal state propagation — **not user configurable** |

The `GLZ_NULL_TERMINATED` macro lets test suites globally override the null-termination assumption
without touching user code.

---

## 3. Internal Options Bitmask (`opts_internal`)

**File:** `opts.hpp` lines 65–76

```cpp
enum struct opts_internal : uint32_t {
    none                  = 0,
    opening_handled       = 1 << 0,  // '{' or '[' already consumed
    closing_handled       = 1 << 1,  // '}' or ']' already consumed
    ws_handled            = 1 << 2,  // leading whitespace already skipped
    no_header             = 1 << 3,  // binary: skip header emission/expectation
    disable_write_unknown = 1 << 4,  // suppress unknown-field writing for glz::meta
    is_padded             = 1 << 5,  // buffer has padding bytes at end
    disable_padding       = 1 << 6,  // explicit no-padding (e.g. includer contexts)
    write_unchecked       = 1 << 7,  // write buffer guaranteed large enough
};
```

These bits are set/cleared by library-internal helper templates (`opening_handled()`,
`ws_handled()`, `write_unchecked_on()`, etc.) that return a **modified copy** of `Opts` — they
never mutate in place. Because `Opts` is passed as a `constexpr auto` non-type template parameter,
each distinct combination of bits produces a **distinct instantiation**. This is the primary
mechanism by which glaze avoids runtime branches inside hot serialization loops.

Notable interaction: `ws_handled()` is a no-op when `Opts.minified == true` (whitespace skipping
is irrelevant for already-minified input), preventing a spurious bit from being set.

---

## 4. Extended / Optional Options (Not in `glz::opts` by Default)

These options are **not members of `glz::opts`**. They are discovered via `requires { Opts.X; }`
at every call site. Users who want them must add them to a custom struct inheriting from `glz::opts`.

### Pattern for discovery
Every such option has a corresponding `consteval bool check_X(auto&& Opts)` function:
- If `Opts` has the field → return its value.
- Otherwise → return a compile-time default (usually `false`, but sometimes `true` — see below).

### Options with **default = false** (opt-in)

| Option | Purpose |
|--------|---------|
| `bools_as_numbers` | Serialize `bool` as `1`/`0` instead of `true`/`false` |
| `validate_skipped` | Full validation of skipped JSON values |
| `write_function_pointers` | Serialize function pointers in `glz::meta` |
| `validate_trailing_whitespace` | Error on trailing non-whitespace after parsed value |
| `append_arrays` | Append to containers instead of overwrite on read |
| `shrink_to_fit` | Call `shrink_to_fit()` on dynamic containers after read |
| `error_on_missing_array_elements` | Require full array population (tuples etc.) |
| `error_on_const_read` | Error when reading into a `const` field (default: silently skip) |
| `escape_control_characters` | Escape `0x01`–`0x1F` in JSON output |
| `skip_null_members_on_read` | Skip null-valued members on read (separate from write) |
| `raw_string` | Skip escape processing for strings (perf) |
| `quoted_num` | Numbers treated as quoted strings (`"123"`) |
| `string_as_number` | `std::string` fields serialized/read as bare numbers |
| `unquoted` | String values written without surrounding quotes |
| `structs_as_arrays` | Struct serialized as positional array, no field keys |
| `skip_read_constraint` | Skip `read_constraint` validation on read |
| `skip_self_constraint` | Skip `self_constraint` validation on read |
| `assume_sufficient_buffer` | Skip buffer-space checks on write |
| `linear_search` | O(N) key matching instead of hash tables (binary-size friendly) |
| `allocate_raw_pointers` | Allow `new` when deserializing into null raw pointers |
| `aligned_arrays` | BEVE: alignment-pad typed numeric arrays for zero-copy `std::span` access |
| `reflect_enums` | Use C++26 P2996 reflection for automatic enum → string |
| `qualified_type_names` | P2996: use fully-qualified names (`ns::Foo` not `Foo`) |

### Options with **default = true** (opt-out)

| Option | Purpose |
|--------|---------|
| `concatenate` | Merge `std::pair` ranges into single objects when writing |
| `allow_conversions` | Allow cross-type conversions in BEVE (e.g., `double→float`) |
| `write_type_info` | Write type-discriminator for `std::variant` members |
| `hide_non_invocable` | Hide non-callable entries from CLI menus |
| `use_headers` | Write CSV column headers |
| `new_lines_in_arrays` | Prettified arrays: one element per line |

### Scalar / typed options

| Option | Type | Default | Purpose |
|--------|------|---------|---------|
| `float_max_write_precision` | `float_precision` | `full` | Cap float precision on write |
| `float_format` | `static constexpr std::string_view` | — | `std::format` pattern for floats (C++23) |
| `max_string_length` | `size_t` | `0` (unlimited) | Guard against malicious input (BEVE) |
| `max_array_size` | `size_t` | `0` (unlimited) | Same for arrays (BEVE) |
| `max_map_size` | `size_t` | `0` (unlimited) | Same for maps (BEVE) |
| `indentation_char` | `char` | `' '` | Character used for prettify indents |
| `indentation_width` | `uint8_t` | `3` | Spaces/tabs per indent level |
| `optimization_level` | `optimization_level` | `normal` | Speed vs. binary-size trade-off |

---

## 5. `opts_csv` — CSV-Specific Options

**File:** `opts.hpp` lines 113–130

A **separate struct** (not inheriting `glz::opts`) for CSV format, containing its own `format = CSV`
and `internal` fields. Keeps JSON-specific knobs out of the CSV path.

| Option | Default | Purpose |
|--------|---------|---------|
| `layout` | `rowwise` | Row-wise (default) or column-wise data layout |
| `use_headers` | `true` | Emit/expect header row |
| `raw_string` | `false` | Skip escape processing |
| `delimiter` | `','` | Field separator (validated at compile time to `,`, `\t`, `|`, `;`) |
| `skip_header_row` | `false` | Skip first row when reading into 2D arrays |
| `validate_rectangular` | `false` | Enforce uniform row length |

The delimiter is validated by `csv_delimiter<Opts>()` with `static_assert`, giving a clear
compile-time error for invalid choices.

---

## 6. `opts_size` — Preset for Embedded

**File:** `opts.hpp` lines 1529–1532

```cpp
struct opts_size : opts {
    glz::optimization_level optimization_level = glz::optimization_level::size;
};
```

A convenience typedef: a clean `opts` with `optimization_level::size` set. Users targeting
embedded/flash-constrained platforms use this instead of `glz::opts`.

---

## 7. Optimization Levels

**File:** `optimization_level.hpp`

```cpp
enum struct optimization_level : uint8_t {
    size   = 0,  // minimize binary footprint
    normal = 1   // maximum throughput (default)
};
```

### `normal` (default)
- Integers: `glz::to_chars_40kb` — 40 KB digit-quads lookup table; fastest integer serialization.
- Floats: `zmij` algorithm with full ~17 KB `pow10` tables.
- Key matching: hash-based (256-byte hash tables per struct type).

### `size`
- Integers: `glz::to_chars` — 400-byte lookup tables. Saves ~39 KB vs. `normal`.
- Floats: `zmij` with `OptSize=true` (recomputed pow10, no tables). Saves ~15.8 KB.
- Float parsing: `glz::simple_float::from_chars` — no `fast_float` tables.
- Key matching: `linear_search = true` by default (no per-struct hash tables).

**Total savings in `size` mode:** ~54+ KB of binary, at the cost of slower int/float I/O and
O(N) key lookup instead of O(1). For small structs (<~8 fields), linear search can be competitive
due to cache effects.

### Interaction between `optimization_level` and `linear_search`

`check_linear_search()` has a special case:
```cpp
if constexpr (requires { Opts.optimization_level; }) {
    return Opts.optimization_level == optimization_level::size;
}
```
If `linear_search` is not explicitly set but `optimization_level::size` is active, linear search
is automatically enabled. If the user explicitly sets `linear_search = false` in their opts, that
takes priority even in size mode.

---

## 8. Feature Test Macros

**File:** `feature_test.hpp`

### Platform / ABI detection

| Macro | Condition | Meaning |
|-------|-----------|---------|
| `GLZ_HAS_CONSTEXPR_STRING` | `0` when old GCC ABI (`_GLIBCXX_USE_CXX11_ABI=0`) | `constexpr std::string::size()` unavailable |
| `GLZ_REFLECTION26` | Auto-detected from `__cpp_lib_reflection` / `__cpp_impl_reflection`; overridable | C++26 P2996 reflection support |

Both are also exposed as `inline constexpr bool` for use in `if constexpr` contexts.

### Breaking-change changelog macros

Every significant API break is documented by a `#define` macro of the form
`glaze_vMAJOR_MINOR_PATCH_description`. These exist **solely as documentation**; they have no
`#ifdef` consumers in this header. Their purpose is to give grep-friendly anchors for changelog
entries and migration scripts.

**Documented breaking changes (newest → oldest):**

| Macro | Version | Change |
|-------|---------|--------|
| `glaze_v7_0_1_std_error_code_header` | 7.0.1 | `std::error_code` integration moved to optional `<glaze/core/std_error_code.hpp>`. Saves ~34 KB. |
| `glaze_v7_0_0_write_function_pointers` | 7.0.0 | `write_member_functions` → `write_function_pointers`; applies to both member and non-member fn ptrs |
| `glaze_v7_0_0_depth` | 7.0.0 | `context::indentation_level` → `context::depth` |
| `glaze_v7_0_0_opts_*` | 7.0.0 | `quoted_num`, `raw_string`, `structs_as_arrays` moved out of `glz::opts`; `raw`→`unquoted`, `number`→`string_as_number` |
| `glaze_v6_5_0_error_ctx` | 6.5.0 | `error_ctx` field order change; `location`→`count`; `includer_error` removed; raw buffer writes return `error_ctx` |
| `glaze_v6_2_0_opts_*` | 6.2.0 | `append_arrays`, `error_on_const_read` moved out of `glz::opts` |
| `glaze_v6_2_0_array_char_bounds` | 6.2.0 | `std::array<char,N>` serialization: respects array bounds, not null terminator |
| `glaze_v6_1_0_bools_as_numbers_opt` | 6.1.0 | `bools_as_numbers` moved out of default `glz::opts` |
| `glaze_v6_0_0_generic_header` | 6.0.0 | `json/json_t.hpp` → `json/generic.hpp`; `glz::json_t` alias deprecated |
| `glaze_v5_2_0_opts_csv` | 5.2.0 | `layout` CSV option moved to `glz::opts_csv` |
| `glaze_v5_1_0_supported_swap` | 5.1.0 | `read_supported`/`write_supported` template parameter order swapped |
| `glaze_v5_0_0*` | 5.0.0 | `detail` namespace cleanup; generic concepts; `glz::opts` becomes default |
| `glaze_v4_3_0_trace` | 4.3.0 | Global `glz::trace` removed |
| `glaze_v4_2_3_tuple` | 4.2.3 | `glz::tuplet::tuple` → `glz::tuple` |
| `glaze_v3_6_0_reflect` | 3.6.0 | `glz::refl` → `glz::reflect`; no longer `inline constexpr` variable |
| `glaze_v3_5_0_to_from` | 3.5.0 | `detail::to_json`/`from_json` → `glz::to<JSON>`/`glz::from<JSON>` with `uint32_t Format` param |

---

## 9. Opts Propagation Patterns

### Immutable copy propagation via `constexpr auto` NTTP

All mutation helpers follow the same pattern:
```cpp
template <auto Opts>
constexpr auto opening_handled() {
    auto ret = Opts;
    ret.internal |= uint32_t(opts_internal::opening_handled);
    return ret;
}
```
- `Opts` is a compile-time non-type template parameter (NTTP).
- The function returns a new `constexpr` value with one bit changed.
- This propagates down the call stack as a new template instantiation, enabling zero-cost branches:
  `if constexpr (check_opening_handled(Opts)) { ... }`.

### Tag-type dispatch for opt_on/opt_off/set_opt

Six options (`append_arrays`, `bools_as_numbers`, `escape_control_characters`, `quoted_num`,
`string_as_number`, `unquoted`, `raw_string`, `structs_as_arrays`) use a **tag-type mechanism**:

1. A dedicated empty tag struct is declared (e.g., `append_arrays_opt_tag{}`).
2. A concept checks `std::same_as<std::decay_t<decltype(member_ptr)>, append_arrays_opt_tag>`.
3. `opt_on<Opts, &glz::append_arrays_opt_tag{}>()` either:
   - Sets the field if `Opts` already has it, or
   - Derives a new anonymous struct adding the field with `= true`.

This allows `glz::meta` entries to annotate per-field options without those options being required
in the global `Opts` struct — very composable.

### Deprecated option compatibility

`check_string_as_number` and `check_unquoted` both check for the **old** field names (`number`,
`raw`) using the same `requires` pattern. If found, a `static_assert` with a **dependent false**
trick triggers a clear, user-visible error message:
```cpp
template <class>
inline constexpr bool deprecated_opts_raw = false;
// ...
static_assert(deprecated_opts_raw<std::decay_t<decltype(Opts)>>, "... rename 'raw' to 'unquoted' ...");
```
This triggers only when the deprecated field is *actually present*, not unconditionally.

### Format-switching helpers

Simple helpers like `set_json<Opts>()`, `set_beve<Opts>()`, etc. return a copy with `format` changed.
Useful for internal recursive calls that need to temporarily parse a sub-field in a different format.

### Raw pointer allocation (hybrid compile/runtime)

The `try_allocate_raw_pointer` helper demonstrates a hybrid compile-time + runtime dispatch:
- If `check_allocate_raw_pointers(Opts)` is `true` at compile time → always allocate.
- Else if the `Ctx` type has `allocate_raw_pointers` (runtime context field) → check at runtime.
- The `can_allocate_raw_pointer<Opts, Ctx>` concept gates the call site.

---

## 10. Key Design Patterns Observed

1. **Open struct extension over closed inheritance hierarchy**: `glz::opts` is final in spirit
   (only two mandatory fields: `internal` and `format`), but users extend it freely. The library
   tolerates any struct satisfying the structural minimum.

2. **`consteval` + `requires` for opt discovery**: Every optional field is accessed through a
   `consteval` function that returns a default if the field is absent. This is equivalent to
   "optional protocol conformance" in compile-time duck typing.

3. **NTTP immutable-copy propagation**: Instead of threading a mutable `opts&` down recursive
   parsers, glaze threads a `constexpr auto Opts` NTTP. Modifications produce new instantiations —
   each code path through the parser with a different combination of flags is a distinct
   specialization, allowing the compiler to dead-strip unreachable branches.

4. **Changelog-as-code**: Breaking changes are documented by value-less `#define` macros. This is
   an unusual but pragmatic pattern — it makes the changelog machine-searchable (grep for
   `glaze_v7`) without requiring any external tooling.

5. **Opt-in security limits**: `max_string_length`, `max_array_size`, `max_map_size` default to `0`
   (unlimited) but are explicitly documented as protection against memory exhaustion from malicious
   input. This is an intentional trade-off: safe defaults would break existing code that relies on
   no-limit behavior.

6. **Binary-size as a first-class concern**: `optimization_level::size` is a supported preset,
   with precise quantified savings (~39 KB integers, ~15.8 KB floats, plus variable from hash table
   elimination). The `opts_size` preset struct makes this trivially accessible.

---

## 11. Open Questions / Uncertainties

1. **`max_map_size` is defined in `check_max_map_size` but not documented in the "OTHER AVAILABLE
   OPTIONS" comment block** in `opts.hpp`. It may have been added later without updating the
   user-facing comment section.

2. **`skip_default_members`** has a `check_skip_default_members` accessor but is never mentioned in
   the optional options documentation block. Its behavior and interaction with `skip_null_members`
   is unclear from these files alone.

3. **`assume_sufficient_buffer`** has a checker but no documentation comment. It likely bypasses
   write-buffer resize checks, similar to `write_unchecked` in `opts_internal`, but the precise
   difference between the two is not clear from these files.

4. **User-defined formats (65536–4294967295)** — there is no enforcement that user formats stay
   above 65535. A collision between a user format and a future built-in would be silent.

5. **`float_format` (C++23 `std::format` pattern)** is described as requiring `static constexpr
   std::string_view` but the `check_*` accessor pattern is not present in this file — it may be
   handled differently (possibly directly as a template parameter elsewhere).

6. **`GLZ_REFLECTION26` opt-in vs. auto-detection**: The macro is auto-detected from standard
   feature-test macros, but can also be set by CMake or `-D`. If a compiler partially supports
   reflection but doesn't define the standard macros, users must set it manually. The interaction
   between `reflect_enums`/`qualified_type_names` opts and `has_reflection26 == false` is not
   guarded here — presumably asserted elsewhere.
