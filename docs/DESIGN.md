# bloodmax design

- Shared principles: explicit typed models, zero `std.Unsafe`, pure transforms/parsers and IO at edges, deterministic code generation with pinned schema provenance.
- Generated code lives in `src/generated/` and is reproducible from the snapshot in `schema/`.
- Test strategy: meaningful behavior tests, reference vectors for crypto/codecs, malformed-input tests, local HTTP server or stub tests, golden/fixture tests for generated codecs.

## References
- MAX Bot API schema: https://github.com/max-messenger/api-schema (OpenAPI 3.0.0, API 0.0.34)
- MAX Bot API docs: https://dev.max.ru/docs-api
- Official Go client: https://github.com/max-messenger/max-bot-api-client-go
- Official TS client: https://github.com/max-messenger/max-bot-api-client-ts
- Bot API reference: https://dev.max.ru/docs/chatbots/bots-coding/prepare
