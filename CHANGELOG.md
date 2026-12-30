# Changelog

## [Unreleased]

- Upgraded pinned Blood toolchain to 0.0.28: workspace.blood, package.lock at commit c3b7430d145ebedb7248e0b92a86780d14c8c211, CI setup-blood pin; no OpenSSL backend usage (tls.Unaudited remains), docs and resource metadata synced; check/test/lint/build green.

- Upgraded to Blood 0.0.27: package.lock at commit 635fdfc3b31d, CI setup-blood pin, `source: .Blood` root Grants, direct `tls` dependency with `tls.Unaudited` in examples/echo_bot.blood, examples direct `http` dependency; 54 tests pass with check/lint/build green.

- send_image_token helper and roadmap/changelog refresh.

## [0.1.0] - 2026-12-27

First public pre-alpha release, on Blood 0.0.23.

### Added
- Pinned MAX Bot API OpenAPI 3.0.0 schema snapshot (max-messenger/api-schema commit 0016ff3b, API 0.0.34, base https://platform-api2.max.ru) plus derived schema.json and PROVENANCE.
- Blood-native OpenAPI generator (tools/openapi_gen.blood): 115 structs, 5 discriminated union enums (Attachment, AttachmentRequest, Button, MarkupElement, Update) with std.Json codecs, 7 string enums, 33 Request structs, 33 typed bloodmax.api client functions and operation catalog.
- HTTP client on pkg/http: Authorization header, timeouts, percent-encoded query, JSON bodies, MaxError enum (Api/Transport/BadResponse/Decode), typed helpers (Client.send/get_me/get_chat/get_updates/send_message).
- Long Poll / webhook helpers: raw /updates page with limit/timeout/marker/types, parse_webhook_updates.
- aiogram-like runtime: Dispatcher with middleware chain, typed handlers for message_created/message_callback/bot_started and generic update handler, filters (Command, TextContains, Payload, PayloadPrefix, State, Custom, BasicFilter), EventContext, Action.SendMessage execution, FSM FsmStorage/MemoryStorage/FsmStrategy/FsmChange.
- Keyboard/message builders: callback_button, link_button, inline_keyboard, message_body.
- Examples: hello and echo_bot (Long Poll); CI builds both.
- 21 meaningful tests (generator/models/unions/client/API methods/dispatcher/FSM/polling/builders).

### Known limitations (post-0.1.0)
Dispatcher typed handlers cover message_created, message_callback, bot_started (all 19 update types available through generic UpdateHandler with raw JSON and generated models); webhook HTTP server/secret verification, rate limiter/retry backoff, media upload flows, SQLite FSM, scenes and markup builders remain on docs/PLAN.md.
