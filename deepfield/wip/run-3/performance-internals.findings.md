# Performance Internals — Deep Findings
**Domain:** performance-internals  
**Run:** 3  
**Date:** 2026-04-28  
**Files studied:**
- `include/glaze/simd/simd.hpp` (21 lines)
- `include/glaze/simd/sse.hpp` (48 lines)
- `include/glaze/simd/avx.hpp` (49 lines)
- `include/glaze/simd/neon.hpp` (90 lines)
- `include/glaze/hardware/volatile_array.hpp` (170 lines)
- `include/glaze/hash/sweethash.hpp` (274 lines)
- Supporting context from `include/glaze/core/reflect.hpp` and `include/glaze/json/write.hpp`

---

## 1. SIMD Acceleration

### 1.1 What is SIMD-Accelerated

The only operation accelerated by SIMD in these files is **JSON string serialization with escape detection** — the "write string with escape" path. The goal is to bulk-copy bytes from the input string to the output buffer while scanning for characters that must be escaped:
- `"` (0x22), `\` (0x5C), any control character 0x00–0x1F (detected as `(byte & 0xE0) == 0`)

### 1.2 Instruction Sets and Implementations

#### `simd.hpp` — compile-time ISA detection

```cpp
#if !defined(GLZ_DISABLE_SIMD)
#if defined(__x86_64__) || defined(_M_X64)
  #define GLZ_USE_SSE2
  #if defined(__AVX2__)
    #define GLZ_USE_AVX2
  #endif
#elif defined(__aarch64__) || defined(_M_ARM64) || defined(__ARM_NEON)
  #include <arm_neon.h>
  #define GLZ_USE_NEON
#endif
#endif
```

Detection is **purely compile-time**. Three tiers:

| Macro | ISA | Vector Width | Trigger |
|-------|-----|-------------|---------|
| `GLZ_USE_SSE2` | SSE2 | 128-bit | Always on x86-64 |
| `GLZ_USE_AVX2` | AVX2 | 256-bit | `__AVX2__` defined |
| `GLZ_USE_NEON` | NEON | 128-bit | AArch64/ARM NEON |

`GLZ_DISABLE_SIMD` disables everything.

#### `sse.hpp` — SSE2: 16 bytes/iteration

```cpp
if (n > 15) {
    const __m128i quote_vec = _mm_set1_epi8('"');
    const __m128i bs_vec    = _mm_set1_epi8('\\');
    const __m128i ctrl_mask = _mm_set1_epi8(0xE0);
    const __m128i zero      = _mm_setzero_si128();

    for (const char* end_m15 = e - 15; c < end_m15;) {
        __m128i v = _mm_loadu_si128(reinterpret_cast<const __m128i*>(c));
        _mm_storeu_si128(reinterpret_cast<__m128i*>(data), v);  // speculative store

        const uint32_t mask = _mm_movemask_epi8(
            _mm_or_si128(_mm_or_si128(_mm_cmpeq_epi8(v, quote_vec), _mm_cmpeq_epi8(v, bs_vec)),
                         _mm_cmpeq_epi8(_mm_and_si128(v, ctrl_mask), zero)));

        if (mask == 0) { data += 16; c += 16; continue; }
        const uint32_t length = countr_zero(mask);
        c += length; data += length;
        write_escape();
    }
}
```

Pattern: load + speculative-store → bitmask → if clean advance 16, else `countr_zero` to find first escape position.

#### `avx.hpp` — AVX2: 32 bytes/iteration

Identical algorithm with `__m256i` / `_mm256_*`. `_mm256_movemask_epi8` produces a 32-bit mask.

#### `neon.hpp` — ARM NEON: 16–64 bytes/iteration, two-level loop

NEON lacks `pmovmskb`. Uses horizontal max instead:

```cpp
uint8_t neon_hmax_u8(uint8x16_t v) {
    return vmaxvq_u8(v);  // AArch64 single instruction; cascades vpmax on ARMv7
}
```

Two-level design:
- **Wide (64 bytes / 4×16):** OR all four check vectors → `neon_hmax_u8`. If 0: advance 64. Else: fall to narrow.
- **Narrow (16 bytes):** Check one vector. If clean: advance 16. Else: scalar scan within 16 bytes.

Code comment: *"Wide path: 64 bytes (4×16) per iteration to reduce loop overhead."*

### 1.3 Fallback: SWAR (8 bytes/iteration)

Always present in `json/write.hpp` after SIMD loops, processing 8 bytes via 64-bit integer arithmetic:

```cpp
constexpr uint64_t lo7_mask = repeat_byte8(0b01111111);
const uint64_t lo7       = swar & lo7_mask;
const uint64_t quote     = (lo7 ^ repeat_byte8('"'))  + lo7_mask;
const uint64_t backslash = (lo7 ^ repeat_byte8('\\')) + lo7_mask;
const uint64_t less_32   = (swar & repeat_byte8(0b01100000)) + lo7_mask;
uint64_t next = ~((quote & backslash & less_32) | swar) & repeat_byte8(0b10000000);
```

### 1.4 Dispatch Cascade in `json/write.hpp`

```
AVX2 (32 bytes) → SSE2 (16 bytes) / NEON (16–64 bytes) → SWAR (8 bytes) → scalar (1 byte)
```

On AVX2: AVX2 runs first, then SSE2 handles the ≤31-byte remainder.

---

## 2. Hardware Detection

**Compile-time only.** No runtime CPUID, no `__builtin_cpu_supports`, no function multi-versioning. Getting AVX2 requires compiling the entire binary with `-mavx2`.

`volatile_array.hpp` is **not** hardware detection — it is a `std::array`-equivalent for `volatile`-qualified members (memory-mapped I/O registers), a correctness/API component identified by the `glaze_volatile_array` concept tag.

---

## 3. Compile-Time Hash Maps

### 3.1 Architecture

`constexpr auto hash_info<T>` in `reflect.hpp` builds a `hash_info_t<T, Slots>` at compile time — a `std::array<uint8_t, Slots>` table mapping field name hashes to field indices. The solver tries algorithms from cheapest to most expensive, stopping at the first collision-free mapping.

### 3.2 Algorithm Types (priority order)

| Type | Decode op | ~Instructions |
|------|-----------|--------------|
| `single_element` | return 0 | 0 |
| `mod4` | `key[0] % 4` | 1 |
| `xor_mod4` | `(key[0] ^ c0) % 4` | 2 |
| `minus_mod4` | `(key[0] - c0) % 4` | 2 |
| `unique_index` (N=2) | `bool(key[u] ^ c0)` | 2 |
| `unique_index` | `table[key[u]]` | 2 |
| `unique_index` (sized) | `table[bitmix(char\|len, seed) % bsize]` | ~5 |
| `three_element_unique_index` | `(key[u] ^ c0) * seed % 4` | 3 |
| `front_hash` | `table[bitmix(memcpy16/32/64, seed) % bsize]` | ~5 |
| `unique_per_length` | `table[bitmix(key[per_len_index]\|len, seed) % bsize]` | ~6 |
| `full_flat` | full key hash | O(key_len) |

### 3.3 Why Faster than `std::unordered_map`

1. No heap — `uint8_t[Slots]` in binary rodata
2. No collision chains — compile-time solver guarantees zero collisions
3. No string comparison for common cases — just 1 char read + arithmetic
4. Cache-friendly — fits in ≤1 cache line for typical structs
5. Force-inlined — no call overhead
6. Fixed seed — no hash randomization overhead

### 3.4 `sweethash` — Runtime Hash for Dynamic Maps

Used only in `ordered_small_map::hash_key()`. SWAR-style hash (8-byte chunks via `memcpy`), 4-lane parallel for ≥32 bytes, overlapping tail read for 1–7 bytes. Separate from the compile-time `bitmix` functions. Primes: golden ratio (0x9E3779B9...), MurmurHash64 (0xC6A4A793...), etc.

---

## 4. String Scanning

### 4.1 Whitespace Skip

Template-parameterized by `ws_opts{minified, null_terminated, comments}`:
- Minified: no-op (zero instructions)
- Otherwise: `while (whitespace_table[uint8_t(*it)]) ++it;` — 256-byte table lookup loop

### 4.2 String Copy + Escape Detection

Write path: SIMD/SWAR speculative store, then `countr_zero` to trim to first escape. (See §1.)

### 4.3 String End Detection

`quote_memchr<min_length>(it, end)` uses `memchr` starting at `it + min_length` to find the closing `"`. Used in `unique_per_length` and `full_flat` decode paths to compute key length before hashing.

---

## 5. Performance Impact Notes

- NEON 64-byte wide path: explicit comment about amortizing loop overhead 4×
- SWAR: portable near-SIMD (8× scalar) with no ISA requirements
- Compile-time hash: runtime cost for typical structs is 1–5 ALU ops; no hash function call, no string comparison
- `ordered_small_map` ≤8 entries: pure linear scan, no heap
- Bloom filter in `ordered_small_map`: 1024-bit (128 bytes), 2 hash functions; disabled above 128 entries to avoid high false positive rate

---

## 6. Integration with Read/Write Paths

**Write:** `json/write.hpp` includes all SIMD headers and dispatches the cascade (§1.4) in the string serialization inner loop.

**Read (field dispatch):** After identifying a JSON key's extent, the read code calls:

```cpp
constexpr auto& HashInfo = hash_info<keys_t>;
const auto index = decode_hash<JSON, keys_t, HashInfo, HashInfo.type>::op(it, end);
```

`HashInfo.type` is a compile-time constant → compiler selects + inlines the correct specialization. Returned `index` is used directly to dispatch to the field's read handler.

**Dynamic maps:** `ordered_small_map` uses `sweet32` at runtime for key hashing when the type schema is unknown at compile time.

---

## 7. Open Questions and Uncertainties

1. **No AVX-512**: Only SSE2 and AVX2 supported. Likely intentional (throttling concerns), not stated in code.
2. **No runtime dispatch**: Generic x86-64 binaries get SSE2 only. No IFUNC or multi-version dispatch.
3. **NEON `movemask` gap**: Uses `vmaxvq_u8` + secondary scalar scan rather than a lane bitmask — simpler but slightly slower when escapes are frequent.
4. **`volatile_array` usage scope**: No usage found inside `include/glaze/` (only self-includes). May be purely for user-facing API with volatile members.
5. **`sweethash` vs `bitmix` split**: Two separate hash function families. Unclear if `sweethash` was evaluated for the compile-time solver or only for runtime use.
6. **`decode_hash` vs `decode_hash_with_size` duality**: Two parallel template hierarchies; the distinction (with vs without pre-computed length) is not documented in comments.
7. **`ordered_small_map` thread safety**: Lazy `mutable index_header*` construction is not synchronized — concurrent reads triggering index build are a data race.
