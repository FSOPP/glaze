# Domain Links

<!-- Maps behavior domains (product features) to tech domains (implementation) -->
<!-- To lock an entry, append a user-confirmed comment on the same line -->

*Last updated: 2026-04-28 (Run 0 Bootstrap)*

## Behavior → Tech Domain Links

| Behavior Domain | Tech Domain | Notes |
|----------------|-------------|-------|
| json-read-write | json-serialization, core-infrastructure, reflection-system | Primary path |
| json-schema-generation | json-serialization (`schema.hpp`) | Via reflection |
| json-patch-merge | json-serialization (`patch.hpp`) | RFC implementations |
| binary-serialization | binary-formats, core-infrastructure, reflection-system | Shared serializer core |
| compile-time-reflection | reflection-system, core-infrastructure | `glz::meta` + aggregate reflection |
| performance-guarantees | performance-optimization, core-infrastructure | SIMD + hash maps |
| networking-rpc-api | networking-rpc, json-serialization | HTTP + JSON-RPC |
| template-rendering | format-converters (`stencil/`) | Standalone |
| csv-toml-yaml-support | format-converters, core-infrastructure, reflection-system | Shared reflection |
| error-handling-model | core-infrastructure | `error_category.hpp`, `context.hpp` |

## Unmapped Tech Domains

<!-- Tech domains with no identified behavior mapping (infrastructure, utilities) -->

| Tech Domain | Notes |
|-------------|-------|
| utilities | Internal helpers — no direct user-facing behavior |
