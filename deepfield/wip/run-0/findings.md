# Run 0 Findings — glaze Bootstrap

**Date:** 2026-04-28
**Run:** 0 (Bootstrap)
**Status:** Completed

---

## Source Classification

| Category | Count | Location |
|----------|-------|----------|
| C++ Header files | 245 | `include/glaze/` |
| Test suites | 102 | `tests/` |
| Benchmarks | 11 | `benchmarks/` |
| Documentation | ~60 | `docs/` |
| CMake build files | ~10 | `cmake/`, root |

**Project type confirmed:** Header-only C++ library (no compiled `.cpp` in `src/` except test runner entry point `src/main.cpp`)

---

## Domains Detected

### 1. json-serialization ⭐ PRIMARY
- **Files:** `include/glaze/json/` (24 headers)
- **Key files:** `read.hpp` (4894 lines), `write.hpp` (2690 lines), `generic.hpp`, `schema.hpp`
- **Subdomains:** reading, writing, streaming, JSON pointer, JSON patch, JSON schema, JMESPath, lazy parsing, minify/prettify, NDJSON

### 2. reflection-system ⭐ PRIMARY
- **Files:** `include/glaze/core/meta.hpp`, `include/glaze/reflection/`
- **Description:** Zero-overhead compile-time reflection for struct field introspection. Drives all format serializers. Supports C++20 aggregate reflection and P2996.
- **Key concepts:** `glz::meta`, `glz::detail::to_tuple`, field name extraction, concept constraints

### 3. binary-formats
- **Files:** `include/glaze/beve/`, `include/glaze/bson/`, `include/glaze/cbor/`, `include/glaze/msgpack/`, `include/glaze/jsonb/`, `include/glaze/eetf/`
- **Description:** Multiple binary encoding formats all sharing the core reflection/serialization infrastructure

### 4. core-infrastructure ⭐ PRIMARY
- **Files:** `include/glaze/core/` (~25 headers)
- **Key files:** `meta.hpp`, `common.hpp`, `opts.hpp` (1533 lines), `context.hpp`, `error_category.hpp`
- **Description:** Options system, error handling, buffer traits, type concepts, meta-programming primitives

### 5. performance-optimization
- **Files:** `include/glaze/simd/`, `include/glaze/hardware/`, `include/glaze/hash/`
- **Description:** SIMD-accelerated string scanning, hardware detection, compile-time hash maps for field lookup
- **Benchmarks:** `benchmarks/generic_benchmark.cpp`, `benchmarks/string_write_benchmark.cpp`

### 6. networking-rpc
- **Files:** `include/glaze/net/`, `include/glaze/rpc/`, `include/glaze/rpc/repe/`
- **Description:** HTTP client/server, JSON-RPC, REPE (Remote Procedure Execution) protocol

### 7. format-converters
- **Files:** `include/glaze/csv/`, `include/glaze/toml/`, `include/glaze/yaml/`, `include/glaze/stencil/`
- **Description:** Non-JSON text formats that share the reflection system

### 8. utilities
- **Files:** `include/glaze/util/`, `include/glaze/containers/`, `include/glaze/thread/`, `include/glaze/api/`
- **Description:** String utilities, custom containers (ordered map), thread pool, external API interface

---

## Project Map (High Level)

```
glaze/
├── include/glaze/          # All library code (header-only)
│   ├── core/               # Foundation: meta, opts, errors, concepts
│   ├── json/               # Primary format: read/write/schema/patch
│   ├── reflection/         # Compile-time struct reflection
│   ├── beve/               # Binary Efficient Versatile Encoding
│   ├── bson/cbor/msgpack/  # Standard binary formats
│   ├── jsonb/eetf/         # Niche binary formats
│   ├── csv/toml/yaml/      # Text formats
│   ├── stencil/            # Mustache-compatible templates
│   ├── simd/hardware/      # Performance: SIMD, hardware detection
│   ├── hash/               # Compile-time hash maps
│   ├── net/rpc/            # Networking and RPC
│   ├── thread/             # Thread pool
│   ├── api/                # External API boundary
│   └── util/               # Utilities
├── tests/                  # Comprehensive test suites per format
├── benchmarks/             # Performance benchmarks
├── docs/                   # mkdocs documentation site
└── cmake/                  # CMake build configuration
```

---

## Key Observations

1. **Header-only design**: Everything is in `include/`. No separate compilation needed.
2. **Reflection drives everything**: The `glz::meta` system + aggregate reflection is the foundation all serializers build on.
3. **Performance-first**: SIMD acceleration, compile-time hash maps, zero-copy reads directly from object memory.
4. **Format breadth**: 11+ formats all sharing a common serialization core — changes to `core/` ripple everywhere.
5. **Options system**: `opts.hpp` is central — nearly every read/write operation is parameterized by an `Opts` template parameter.
6. **Error handling**: Uses `expected<T, error_ctx>` pattern throughout (not exceptions by default).
