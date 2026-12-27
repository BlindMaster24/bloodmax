# bloodmax

MAX Messenger Bot API framework for Blood with generated OpenAPI models/methods, Long Poll and webhook bots.

Work in progress toward `v0.1.0`. See [docs/PLAN.md](docs/PLAN.md) and [docs/DESIGN.md](docs/DESIGN.md).

## Layout
- `src/` library sources, `src/generated/` generated code, `schema/` pinned schema snapshot, `tools/` generator, `tests/`, `docs/`, `examples/`.

## Quick start
```sh
blood check
blood test
blood lint
blood build bloodmax.examples.hello.main -o hello
./hello
```

## References
- MAX Bot API schema: https://github.com/max-messenger/api-schema (OpenAPI 3.0.0, API 0.0.34)
- MAX Bot API docs: https://dev.max.ru/docs-api
- Official Go client: https://github.com/max-messenger/max-bot-api-client-go
- Official TS client: https://github.com/max-messenger/max-bot-api-client-ts
- Bot API reference: https://dev.max.ru/docs/chatbots/bots-coding/prepare

## License
MIT (project code); upstream schema snapshots keep their own licenses (see `schema/PROVENANCE.md`).
