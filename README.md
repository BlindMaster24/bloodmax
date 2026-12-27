# bloodmax

MAX Messenger Bot API framework for the Blood programming language, generated from the pinned MAX Bot API OpenAPI 3.0.0 schema (version 0.0.34, base URL https://platform-api2.max.ru).

`v0.1.0` (pre-alpha). See [CHANGELOG.md](CHANGELOG.md). See [docs/PLAN.md](docs/PLAN.md) and [docs/DESIGN.md](docs/DESIGN.md).

## Features implemented

- Schema pipeline: pinned `schema/max-api-schema/schema.yaml` (+ derived `schema.json`), Blood-native `tools/openapi_gen.blood`.
- Generated models: 120 structs (allOf inheritance merged, Option/nullable fields, arrays, maps, refs) and 7 enums with `std.Json` derivation; 33 typed request structs and the full operation catalog in `bloodmax.methods`.
- HTTP client on `pkg/http`: Authorization header token, timeouts, percent-encoded query, JSON bodies, typed error enum (`MaxError`), typed helpers (`get_me`, `get_chat`, `get_updates`, `send_message`).
- Long Poll / webhook helpers: raw `/updates` page retrieval with marker persistence and `parse_webhook_updates`.
- aiogram-like runtime: `Dispatcher` with middleware chain, typed handlers for `message_created`/`message_callback`/`bot_started` and generic updates, filters (`Command`, `TextContains`, `Payload`, `PayloadPrefix`, `State`, `Custom`), `EventContext`, `Action.SendMessage` execution, FSM service with in-memory storage and `FsmChange`.

- Discriminated unions + typed generated client methods, webhook dispatch, stateful polling, markdown/HTML bodies, photo/file attachments, filter set (user/chat/attachment/callback id), 37+ tests.

## Layout

- `src/` library sources; `src/generated/` generated models/enums/requests/catalog (do not edit by hand).
- `schema/` pinned upstream snapshot and PROVENANCE.md.
- `tools/` Blood-native OpenAPI generator.
- `tests/`, `examples/`, `docs/`.

## Quick start

```sh
blood check
blood test
blood lint
blood build bloodmax.examples.hello.main -o hello
./hello
blood build bloodmax.examples.echo_bot.main -o echo_bot
MAX_BOT_TOKEN=... ./echo_bot
```

## Minimal bot

```blood
let client = bloodmax.Client.new(token)
let d = bloodmax.dispatcher.Dispatcher.new()
d.on_message(bloodmax.filters.MessageFilter.Command { name: "start" }, on_start)
let page = bloodmax.get_updates_raw(client, Option.Some(100i64), Option.Some(30i64), marker, types)?
for i in 0..page.updates.len() {
    let _ = d.dispatch(client, page.updates[i].clone())?
}
```

## References

- MAX Bot API schema: https://github.com/max-messenger/api-schema (OpenAPI 3.0.0, API 0.0.34, Apache 2.0)
- MAX Bot API docs: https://dev.max.ru/docs-api
- Official Go client: https://github.com/max-messenger/max-bot-api-client-go
- Official TS client: https://github.com/max-messenger/max-bot-api-client-ts
- Bot API reference: https://dev.max.ru/docs/chatbots/bots-coding/prepare

## License

MIT (project code); upstream schema snapshot keeps its own license (see `schema/PROVENANCE.md`).
