# Development log

## 2026-12-27
- Created repository, pinned upstream schema snapshot with PROVENANCE.md, added workspace manifests, CI (Blood 0.0.23, package fetch, store cache, daily cache prune keeping newest three), hello example, AGENTS/README/DESIGN/PLAN docs.
- Converted pinned OpenAPI YAML to schema.json (derived data) and built tools/openapi_gen.blood: schemas 133 -> 120 structs + 7 enums + 33 Request structs + operations catalog; all compile; 4 generated-model/catalog tests pass; gates green.
