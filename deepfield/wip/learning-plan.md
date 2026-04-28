# Learning Plan — glaze

**Generated:** 2026-04-28 (Run 0 Bootstrap)
**Project:** glaze — High-performance C++ serialization library
**Goal:** Generate comprehensive documentation for the entire project

---

## Priority Matrix

| Domain | Priority | Confidence | Target Confidence | Files |
|--------|----------|------------|-------------------|-------|
| core-infrastructure | HIGH | 0.85 | 0.8 | `core/` |
| json-serialization | HIGH | 0.80 | 0.8 | `json/` |
| reflection-system | HIGH | 0.85 | 0.8 | `core/meta.hpp`, `reflection/` |
| performance-optimization | HIGH | 0.80 | 0.7 | `simd/`, `hardware/`, `hash/` |
| binary-formats | MEDIUM | 0.1 | 0.7 | `beve/`, `bson/`, `cbor/`, etc. |
| networking-rpc | MEDIUM | 0.1 | 0.6 | `net/`, `rpc/` |
| format-converters | MEDIUM | 0.1 | 0.6 | `csv/`, `toml/`, `yaml/` |
| utilities | LOW | 0.2 | 0.5 | `util/`, `containers/`, `thread/` |

---

## Run Plan

### Run 1 — Core Infrastructure Deep Dive
**Focus:** `include/glaze/core/`
**Topics:**
- [ ] Options system (`opts.hpp`) — all compile-time options, their defaults, interactions
- [ ] Meta/reflection registration (`meta.hpp`) — `glz::meta`, `glz_meta`, field name extraction
- [ ] Error system (`error_category.hpp`, `context.hpp`) — error codes, parse_error, expected<T,E>
- [ ] Buffer traits and I/O abstractions (`buffer_traits.hpp`, `istream_buffer.hpp`)
- [ ] Core type concepts (`concepts/`)

### Run 2 — JSON Serialization Architecture
**Focus:** `include/glaze/json/`
**Topics:**
- [ ] Read path architecture (`read.hpp`) — parser design, tokenization, dispatch
- [ ] Write path architecture (`write.hpp`) — serializer design, buffer management
- [ ] JSON pointer syntax (`json_ptr.hpp`, `ptr.hpp`)
- [ ] JSON schema generation (`schema.hpp`)
- [ ] JSON patch/merge-patch (`patch.hpp`)
- [ ] Streaming and NDJSON (`json_stream.hpp`, `ndjson.hpp`)
- [ ] Generic JSON (`generic.hpp`) — dynamic/untyped access

### Run 3 — Reflection System
**Focus:** `include/glaze/reflection/`, `include/glaze/core/meta.hpp`
**Topics:**
- [ ] Aggregate reflection mechanism (C++20 structured bindings trick)
- [ ] P2996 reflection support (`p2996_test`)
- [ ] Custom `glz::meta` specialization API
- [ ] Field name extraction at compile time
- [ ] Tuple conversion for structs

### Run 4 — Performance Architecture
**Focus:** `include/glaze/simd/`, `include/glaze/hardware/`, `include/glaze/hash/`
**Topics:**
- [ ] SIMD string scanning (whitespace skip, string copy, escape handling)
- [ ] Hardware detection and dispatch
- [ ] Compile-time hash map for field lookup
- [ ] Benchmark analysis and performance characteristics

### Run 5 — Binary Formats
**Focus:** `include/glaze/beve/`, `include/glaze/bson/`, `include/glaze/cbor/`, `include/glaze/msgpack/`
**Topics:**
- [ ] BEVE format design and wire format
- [ ] CBOR/BSON/MessagePack conformance
- [ ] Shared serialization patterns across binary formats

### Run 6 — Networking & RPC
**Focus:** `include/glaze/net/`, `include/glaze/rpc/`
**Topics:**
- [ ] HTTP client/server design
- [ ] JSON-RPC protocol implementation
- [ ] REPE protocol

### Run 7 — Format Converters (CSV, TOML, YAML)
**Focus:** `include/glaze/csv/`, `include/glaze/toml/`, `include/glaze/yaml/`, `include/glaze/stencil/`
**Topics:**
- [ ] CSV reading/writing
- [ ] TOML 1.1 compliance
- [ ] YAML support scope
- [ ] Stencil/Mustache template engine

---

## Stop Conditions

- All HIGH priority topics reach confidence ≥ 0.8
- All MEDIUM priority topics reach confidence ≥ 0.6
- Or: 7 iterations completed (one per run plan above)

---

## Notes

- Focus on architecture and business-logic per project config
- The reflection system (`core/meta.hpp`) is the most cross-cutting concern — document it thoroughly first
- Performance documentation should include concrete numbers from benchmarks
