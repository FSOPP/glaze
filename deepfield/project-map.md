# Project Map

*Generated: 2026-04-28 (Run 0 Bootstrap)*

## Repository Structure

### High-Level Layout

```
glaze/
├── include/glaze/          # All library code (header-only C++)
│   ├── core/               # Foundation: meta, opts, errors, concepts, buffers
│   ├── json/               # JSON read/write/schema/patch/stream/pointer
│   ├── reflection/         # Compile-time struct reflection
│   ├── beve/               # BEVE binary format
│   ├── bson/               # BSON (MongoDB binary JSON)
│   ├── cbor/               # CBOR (Concise Binary Object Representation)
│   ├── msgpack/            # MessagePack
│   ├── jsonb/              # JSONB (SQLite binary JSON)
│   ├── eetf/               # Erlang External Term Format
│   ├── csv/                # CSV format
│   ├── toml/               # TOML 1.1
│   ├── yaml/               # YAML
│   ├── stencil/            # Mustache/Stencil template rendering
│   ├── simd/               # SIMD-accelerated string ops
│   ├── hardware/           # CPU feature detection
│   ├── hash/               # Compile-time hash maps for field dispatch
│   ├── net/                # HTTP client/server
│   ├── rpc/                # JSON-RPC and REPE protocol
│   ├── thread/             # Thread pool
│   ├── api/                # External C API boundary
│   ├── util/               # String and general utilities
│   ├── containers/         # Ordered map, custom containers
│   ├── compare/            # Deep comparison utilities
│   ├── file/               # File I/O helpers
│   ├── trace/              # Time-trace / profiling
│   └── ext/                # Third-party integrations (Eigen, etc.)
├── src/
│   └── main.cpp            # Test runner entry point only
├── tests/                  # Per-feature test suites (~102 cpp files)
├── benchmarks/             # Performance benchmarks (11 cpp files)
├── docs/                   # mkdocs documentation (~60 md files)
├── cmake/                  # CMake helpers and install config
├── CMakeLists.txt          # Root build config
└── CMakePresets.json       # Build presets
```

### Key Directories

#### `include/glaze/core/` — Foundation
Primary metadata, options, error handling. Everything depends on this.

#### `include/glaze/json/` — Primary Feature
The main consumer-facing serialization path. `read.hpp` (4894 lines) and `write.hpp` (2690 lines) are the largest and most complex files.

#### `include/glaze/reflection/` + `core/meta.hpp` — Reflection System
Compile-time struct introspection. All serializers share this layer.

#### `tests/` — Test Coverage
102 test files covering every format and feature. Organized as `<feature>_test/` directories.

## Entry Points

### API Entry Points (User-facing)
- `include/glaze/glaze.hpp` — Convenience umbrella header
- `include/glaze/json.hpp` — JSON only
- `include/glaze/beve.hpp` — BEVE binary
- `include/glaze/csv.hpp`, `toml.hpp`, `yaml.hpp` — Text formats
- `include/glaze/bson.hpp`, `cbor.hpp`, `msgpack.hpp` — Binary formats

### Primary API Functions
```cpp
glz::read<glz::opts{}>(value, input_string)
glz::write<glz::opts{}>(value, output_buffer)
glz::read_json(value, input)
glz::write_json(value)
```

## Data Flow

### Serialization Pipeline (Write)
1. User calls `glz::write<opts>(struct_value, buffer)`
2. `opts` template param selects format and options at compile time
3. Reflection system (`glz::meta` or aggregate reflection) introspects struct fields
4. Compile-time hash map maps field names to indices
5. Format-specific writer iterates fields, encodes to buffer
6. SIMD acceleration used for string copying and escaping

### Deserialization Pipeline (Read)
1. User calls `glz::read<opts>(struct_value, input_string)`
2. Parser tokenizes input (JSON/binary/etc.)
3. Field names hashed and matched against compile-time map
4. Values assigned to struct fields via reflection
5. Error returns `expected<T, error_ctx>` — no exceptions thrown

## External Integrations

### Build System
- **CMake**: Primary build system with install config
- **CPM.cmake**: Package manager for test dependencies
- **vcpkg/conan**: Optional package manager support

### Optional Dependencies
- **Eigen**: Matrix serialization (optional, `ext/`)
- **Asio**: Networking (optional, for `net/`)

## Build & Deploy

### Build Process
```bash
cmake -S . -B build
cmake --build build
```
Or with presets:
```bash
cmake --preset default
cmake --build --preset default
```

### Distribution
Header-only library — users copy `include/glaze/` or use CMake FetchContent/vcpkg/conan.

---

*This map provides a spatial understanding of the codebase.*
