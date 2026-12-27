# bloodmax roadmap

Status legend: [x] done, [~] in progress, [ ] pending.

## Phase 1 — Schema and code generation
- [~] 1.1 Repo scaffold, CI and pinned MAX Bot API OpenAPI 3.0.0 schema snapshot (max-messenger/api-schema, API 0.0.34, Apache 2.0).
- [ ] 1.2 Blood OpenAPI YAML reader (info/paths/components/schemas) and IR + coverage audit.
- [ ] 1.3 Deterministic generator for typed MAX models and typed client methods (query/body/response, optionals, error schemas).
- [ ] 1.4 Golden and roundtrip tests for models and methods.

## Phase 2 — Transport and API client
- [ ] 2.1 HTTP client on pkg/http targeting https://platform-api2.max.ru with access_token query/header per spec, 30 rps rate awareness, token redaction.
- [ ] 2.2 MAX error model parsing (code/message) and typed errors, retry/backoff.
- [ ] 2.3 Uploads (POST /uploads?type=image|video|audio|file and attachment upload flows).
- [ ] 2.4 Chat/bot info methods: /me, /chats, /chats/{chatId}, /chats/{chatId}/members, /chats/{chatId}/members/admins, /chats/{chatId}/members/me, /chats/{chatId}/pin, /chats/{chatId}/actions.
- [ ] 2.5 Message methods: GET/POST/PUT /messages, /messages/{messageId}, /messages/{messageId}/... and callbacks answers.
- [ ] 2.6 Subscription/webhook management: POST/GET/DELETE /subscriptions.

## Phase 3 — Updates and bots runtime
- [ ] 3.1 Updates model: message_created, message_callback, message_edited, message_removed, bot_started, bot_added, bot_removed, chat_title_changed, user_added/removed, chat_unsubscribed, dialog_*, etc. from schema.
- [ ] 3.2 Long Poll GET /updates?timeout&types&marker with marker persistence and error backoff.
- [ ] 3.3 Webhook HTTP server on pkg/http verifying secret and returning fast responses.
- [ ] 3.4 Dispatcher/router/middleware/filters (event type, command, payload/state, attachments) + constrained context; FSM storage memory/sqlite; scenes.

## Phase 4 — Keyboard, attachments, formatting and utilities
- [ ] 4.1 Inline/reply keyboard builders and button intents/payloads (callback, link, request contact/location, chat title, etc.).
- [ ] 4.2 Attachment builders (photo, video, audio, file, sticker, contact, inline_keyboard, location, etc.) and media upload helpers.
- [ ] 4.3 Text formatting/entities and message editing helpers; markdown/HTML helpers from MAX docs.
- [ ] 4.4 Rate limiter, backoff, idempotent retries.

## Phase 5 — Test world and release
- [ ] 5.1 Offline test helpers: fake MAX API server, update fixtures, call log.
- [ ] 5.2 Examples (echo long poll, keyboard, webhook, upload), API docs, CHANGELOG, tag v0.1.0, awesome-blood entry.
