# bloodmax versioning roadmap (target 1.0)

Policy: Semantic Versioning; pre-1.0 breaking changes require CHANGELOG migration notes; 1.0.0 freezes public API.

Current surface: v0.1.0 released (33 API methods, 115 structs, 5 discriminated unions, 7 enums, 50+ meaningful tests; ~108 public fn declarations).

| Version | Theme | Scope | Exit criteria |
| --- | --- | --- | --- |
| 0.1.0 (released) | Foundation | Schema snapshot, generator, client, polling/webhook, dispatcher/filters/FSM, builders | Green CI, release |
| 0.2.0 | All updates & media | Typed handlers for all update types, multipart media upload flow, complete builders, +20 tests | >=72 tests; docs |
| 0.3.0 | Production bot | SQLite FSM/scenes, rate limiting/retry/backoff, webhook verification where supported, full schema operation coverage, +20 tests | >=92 tests |
| 0.4.0 | Polish | Docs/examples/bench, fuzz/property tests, persistence, +15 tests | >=107 tests |
| 1.0.0 | API freeze | Public API audit, migration guide, security review, CI matrix | No roadmap blocker; >=120 tests; release approved |

Release gate for every tag: blood check/test/lint clean, examples build, CI green, CHANGELOG + DEVLOG updated, tag/release published.
