# Technical Specification: Performance Architecture

**Project:** glaze  
**Domain:** performance-optimization  
**Source runs:** Run 3 (performance-internals), Run 2 (json-read-path, json-write-path)  
**Status:** Draft

---

## 1. Overview

Glaze's performance architecture rests on four pillars, all operating at compile time or with minimal runtime overhead:

| Pillar | Scope | Technique | Benefit |
|--------|-------|-----------|---------|
| **SIMD string escaping** | Write path | SSE2/AVX2/NEON speculative-store | 16–64 bytes/cycle in escape-free strings |
| **SWAR string scanning** | Read + write | 8-byte bitwise tricks | 8× scalar; portable, no ISA requirement |
| **Compile-time perfect hash** | Read path field dispatch | `hash_info<T>` solver | O(1) field lookup, 1–5 ALU ops, no heap |
| **NTTP option instantiation** | All paths | C++20 non-type template parameters | Zero runtime dispatch per option |

---

## 2. SIMD String Escaping (Write Path)

### 2.1 What Is SIMD-Accelerated

**Only one operation** in glaze uses SIMD: the string serialization escape scan in `json/write.hpp`. The inner loop bulk-copies bytes from the input string to the output buffer while scanning for characters requiring escaping:
- `"` (0x22)
- `\` (0x5C)
- Control characters 0x00–0x1F (detected as `(byte & 0xE0) == 0`)

### 2.2 Dispatch Cascade

```
AVX2 (32 bytes/iter)
  └─ SSE2 (16 bytes/iter)   ← handles ≤31-byte remainder on AVX2 machines
       └─ NEON (16–64 bytes/iter)   ← ARM AArch64 (replaces SSE2)
            └─ SWAR (8 bytes/iter)   ← portable fallback
                 └─ scalar (1 byte/iter)   ← tail / escape handling
```

ISA selection is **purely compile-time** (no CPUID, no `__builtin_cpu_supports`):

```cpp
// simd/simd.hpp
#if !defined(GLZ_DISABLE_SIMD)
#if defined(__x86_64__) || defined(_M_X64)
  #define GLZ_USE_SSE2
  #if defined(__AVX2__)
    #define GLZ_USE_AVX2
  #endif
#elif defined(__aarch64__) || defined(_M_ARM64) || defined(__ARM_NEON)
  #define GLZ_USE_NEON
#endif
#endif
```

Generic x86-64 builds get SSE2. AVX2 requires `-mavx2` at compile time.

### 2.3 SSE2 Implementation (16 bytes/iter)

```cpp
for (const char* end_m15 = e - 15; c < end_m15;) {
    __m128i v = _mm_loadu_si128(reinterpret_cast<const __m128i*>(c));

    // Speculative write — copy bytes unconditionally first
    _mm_storeu_si128(reinterpret_cast<__m128i*>(data), v);

    // Build escape mask: any byte that is '"', '\\', or < 0x20
    const uint32_t mask = _mm_movemask_epi8(
        _mm_or_si128(_mm_or_si128(
            _mm_cmpeq_epi8(v, quote_vec),
            _mm_cmpeq_epi8(v, bs_vec)),
            _mm_cmpeq_epi8(_mm_and_si128(v, ctrl_mask), zero)));

    if (mask == 0) { data += 16; c += 16; continue; }  // clean — accept all 16
    const uint32_t length = countr_zero(mask);           // first bad byte position
    c += length; data += length;
    write_escape();  // handle the one escape, then re-enter loop
}
```

Key insight: **speculative store first, then check mask**. On clean 16-byte runs (the common case), the speculative store is correct and the branch is not taken. Only on escape-containing runs does it back up with `countr_zero`.

### 2.4 AVX2 (32 bytes/iter)

Same algorithm with `__m256i` / `_mm256_*` intrinsics. `_mm256_movemask_epi8` produces a 32-bit mask.

### 2.5 NEON (16–64 bytes/iter)

NEON lacks `pmovmskb`. Uses a two-level structure:

```cpp
// Wide pass: 64 bytes / 4×16 = one neon_hmax_u8 call per 64 bytes
uint8x16_t check0 = /* escape mask for bytes 0–15 */;
uint8x16_t check1 = /* escape mask for bytes 16–31 */;
uint8x16_t check2 = /* escape mask for bytes 32–47 */;
uint8x16_t check3 = /* escape mask for bytes 48–63 */;
if (neon_hmax_u8(vorrq_u8(vorrq_u8(check0, check1), vorrq_u8(check2, check3))) == 0) {
    data += 64; c += 64; continue;  // all 64 bytes clean
}
// Fall to narrow: 16 bytes at a time, then scalar within the failing 16
```

`neon_hmax_u8` = `vmaxvq_u8` on AArch64 (single instruction); cascades `vpmax` on ARMv7.

The wide path amortizes loop overhead 4× vs. the narrow path.

### 2.6 `GLZ_DISABLE_SIMD`

Define `GLZ_DISABLE_SIMD` to disable all SIMD and fall through to SWAR only. Useful for debugging or platforms where SIMD is undesirable.

---

## 3. SWAR String Scanning (Portable 8-byte)

Used for both read and write paths as the pre-scalar layer. Reads 8 bytes as a `uint64_t` and tests all simultaneously:

```cpp
constexpr uint64_t lo7_mask = repeat_byte8(0b01111111);

const uint64_t lo7       = swar & lo7_mask;
const uint64_t quote     = (lo7 ^ repeat_byte8('"'))  + lo7_mask;
const uint64_t backslash = (lo7 ^ repeat_byte8('\\')) + lo7_mask;
const uint64_t less_32   = (swar & repeat_byte8(0b01100000)) + lo7_mask;

// Any byte with its MSB set after these ops needs escaping
uint64_t next = ~((quote & backslash & less_32) | swar) & repeat_byte8(0b10000000);
```

If `next == 0`, all 8 bytes are safe. Otherwise, `countr_zero(next) / 8` gives the index of the first byte needing attention.

**Properties:**
- No intrinsics, no ISA requirements
- Compiles to ~7 integer ALU instructions
- 8× throughput vs. byte-by-byte loop

---

## 4. Compile-Time Perfect Hash (Read Path Field Dispatch)

### 4.1 Problem Statement

When deserializing a JSON object, the parser reads each key string and must dispatch to the correct struct field handler. For a struct with N fields, this lookup must be:
- O(1) — not O(N) linear scan
- No heap — no `std::unordered_map` at runtime
- No string comparison for the common case

### 4.2 Solution: `hash_info<T>` Compile-Time Solver

At compile time, glaze builds a `hash_info_t<T, Slots>` — a flat `std::array<uint8_t, Slots>` that maps a field name hash to a field index. The solver iterates through algorithm candidates from cheapest to most expensive, stopping at the first zero-collision mapping.

### 4.3 Algorithm Candidates (Priority Order)

| Algorithm | Decode operation | ~Instructions | Use when |
|-----------|-----------------|--------------|---------|
| `single_element` | `return 0` | 0 | Only 1 field |
| `mod4` | `key[0] % 4` | 1 | First bytes differ mod 4 |
| `xor_mod4` | `(key[0] ^ c0) % 4` | 2 | With XOR constant |
| `minus_mod4` | `(key[0] - c0) % 4` | 2 | With subtract constant |
| `unique_index` (2 fields) | `bool(key[u] ^ c0)` | 2 | 2 fields, 1 char differs |
| `unique_index` | `table[key[u]]` | 2 | One unique byte position |
| `unique_index` (sized) | `table[bitmix(char\|len, seed) % N]` | ~5 | Unique byte + length combo |
| `three_element_unique_index` | `(key[u] ^ c0) * seed % 4` | 3 | 3 fields |
| `front_hash` | `table[bitmix(first8/16/32, seed) % N]` | ~5 | Key prefix is unique |
| `unique_per_length` | `table[bitmix(key[i]\|len, seed) % N]` | ~6 | Length-indexed unique byte |
| `full_flat` | Full key hash | O(key_len) | Fallback for any struct |

For typical structs (up to ~10 fields with sensible names), `unique_index` or `front_hash` is selected — 2–5 ALU instructions, no string comparison.

### 4.4 Properties vs. `std::unordered_map`

| Property | `hash_info<T>` | `std::unordered_map<string, handler>` |
|----------|---------------|--------------------------------------|
| Allocation | None — `uint8_t[]` in rodata | Heap (buckets + nodes) |
| Collision | Zero — solver guarantees it | Runtime chaining/probing |
| String compare | None (common case) | Always (for equality check) |
| Cache behavior | ≤1 cache line for typical structs | Multiple pointer chases |
| Inline | Yes (force-inlined) | Virtual/indirect dispatch |
| Hash randomization | No (fixed seed) | Yes (security cost) |

### 4.5 Runtime Usage

```cpp
// Generated once per type (constexpr):
constexpr auto& HashInfo = hash_info<MyStruct>;

// Per JSON key during parsing:
const auto index = decode_hash<JSON, MyStruct, HashInfo, HashInfo.type>::op(it, end);
// index → field index (0-based) → dispatch to field handler
// HashInfo.type is compile-time constant → correct specialization inlined
```

---

## 5. `sweethash` — Runtime Hash for Dynamic Maps

For `ordered_small_map` (used when the type schema is unknown at compile time), a runtime hash function is needed. `sweethash` in `hash/sweethash.hpp`:

- SWAR-style: processes 8 bytes at a time via `memcpy` into `uint64_t`
- 4-lane parallel accumulation for ≥32-byte keys
- Overlapping 8-byte tail read for 1–7 remaining bytes
- Primes used: golden ratio (`0x9E3779B9...`), MurmurHash64 (`0xC6A4A793...`)

Separate from the compile-time `bitmix` functions — different algorithm family, not cross-used.

---

## 6. Buffer Write Optimization (Write Path)

### 6.1 `write_padding_bytes = 256`

Each parent type (struct, array) pre-allocates 256 bytes of headroom for its children. This means nested scalar writes don't each call `ensure_space` — the parent's single check covers its children.

### 6.2 `fixed_padding<T>` for Structs

When all fields of a struct are scalars with known maximum size, glaze computes `fixed_padding<T>` — the worst-case output size — at compile time. The struct serializer does a **single** `ensure_space` call upfront, then writes all fields with `write_unchecked` (no per-byte capacity checks).

### 6.3 `write_unchecked` Flag

Internal NTTP flag that suppresses all capacity checks. Applied automatically to array element writes after a bulk `ensure_space(n * element_padding)` call:

```
ensure_space(count * value_padding)  ← one check
for each element:
    write_unchecked<Opts>(element)   ← no per-element check
```

### 6.4 `quoted_key_v<key>` Compile-Time Key Strings

For struct field names, the JSON key string (`"fieldname":`) is a compile-time constant:

```cpp
// Generated at compile time for each key:
constexpr auto key_str = quoted_key_v<"my_field">;  // = R"("my_field":)"
```

Written with a single `memcpy` of a known length — no runtime string formatting.

---

## 7. Number Serialization

| Type | Method | Library |
|------|--------|---------|
| Integers (speed mode) | 40 KB lookup table (`to_chars_40kb`) | Internal |
| Integers (size mode) | 400-byte lookup table | Internal |
| Floats | Eisel-Lemire / `zmij` algorithm | `fast_float` (bundled) |

The float algorithm guarantees round-trip accuracy: `parse(format(x)) == x` for all finite IEEE 754 doubles. Typically 2–4× faster than `strtod`/`std::to_chars`.

---

## 8. Whitespace Skip Optimization (Read Path)

Template-parameterized by `ws_opts{minified, null_terminated, comments}`:

| Input mode | Whitespace skip |
|-----------|----------------|
| Minified (`opts.minified = true`) | **No-op** — zero instructions, unconditional |
| Standard | `while (whitespace_table[uint8_t(*it)]) ++it;` — 256-byte table lookup |
| With comments | Additional `//` and `/* */` handling |

The minified fast path is gated by NTTP — when `opts.minified = true`, the compiler emits no whitespace-skip code at all.

---

## 9. Null-Terminated Parse Optimization

When `opts.null_terminated = true` (default), every iterator advance in the parser omits a bounds check. The `\0` terminator acts as a sentinel that stops all loops naturally.

For non-null-terminated input (e.g., a `std::string_view` into the middle of a buffer), set `opts.null_terminated = false` to re-enable bounds checks at a small cost.

---

## 10. `ordered_small_map` — Small Dynamic Maps

For runtime key-value maps with unknown schema, glaze uses `ordered_small_map`:

| Size | Strategy |
|------|---------|
| ≤8 entries | Pure linear scan — no hash, no heap |
| 9–128 entries | `sweethash` + probe table |
| >128 entries | `sweethash` + probe table (Bloom filter disabled at this size) |

**Bloom filter:** 1024-bit (128 bytes), 2 hash functions. Pre-filters keys before probe table lookup when the map has 9–128 entries. Disabled above 128 because the false positive rate becomes too high to be useful.

**Thread safety note:** The lazy `mutable index_header*` construction in `ordered_small_map` is not synchronized — concurrent reads that trigger index build are a data race. Callers must ensure the index is built before sharing across threads.

---

## 11. Compile-Time Option Specialization

All performance-critical paths are gated by NTTP `auto Opts`:

```cpp
template <auto Opts>
void write_string(const std::string& s, auto& buf, size_t& ix) {
    if constexpr (Opts.minified) { /* skip whitespace ops */ }
    if constexpr (Opts.prettify) { /* insert indentation */ }
    if constexpr (Opts.null_terminated) { /* omit end-of-buffer checks */ }
    // SIMD/SWAR paths below — also gated by compile-time Opts
}
```

Each `opts` value that appears in user code becomes a distinct template instantiation. The compiler generates and optimizes each path independently — no runtime dispatch.

---

## 12. Performance Characteristics Summary

| Operation | Technique | Throughput / Latency |
|-----------|-----------|---------------------|
| String write, escape-free | AVX2 | 32 bytes/cycle |
| String write, escape-free | SSE2 | 16 bytes/cycle |
| String write, escape-free | NEON wide | 64 bytes/iteration |
| String write, escape-free | SWAR | 8 bytes/iteration |
| Struct field lookup | Compile-time perfect hash | 1–5 ALU ops, O(1) |
| Float parse | Eisel-Lemire | ~2–4× `strtod` |
| Integer write (speed) | 40 KB table | ~2–3 table lookups |
| Whitespace skip (minified) | No-op | 0 instructions |
| Null-terminated parse | No bounds check | Eliminates 1 compare/byte |
| Small map lookup (≤8) | Linear scan | Cache-resident, no heap |
