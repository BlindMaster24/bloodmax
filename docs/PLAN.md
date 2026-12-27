# bloodmax roadmap

Status: v0.1.0 released; active development on Blood 0.0.25. [x] done, [~] partial, [ ] pending.

## Done
- Pinned MAX Bot API 0.0.34 OpenAPI snapshot + generator: 115 structs, 5 discriminated unions with std.Json codecs, 7 enums, 33 request structs, 33 typed api funcs + catalog.
- Client on pkg/http with typed MaxError, query/body handling, typed helpers and generated API methods.
- Polling PollState/poll_once with marker persistence and poll_and_dispatch_once; webhook handle_webhook.
- Runtime: Dispatcher middleware, typed/generic handlers, FSM MemoryStorage, Action.SendMessage/Call + helpers, rich filters.
- Builders/helpers: inline keyboards, markdown/html bodies, photo/file attachments, send_text/send_photo/send_document/send_formatted helpers.
- 40+ tests; CI pinned to Blood v0.0.25.

## Next
- [ ] Typed dispatcher handlers for remaining update types.
- [ ] Media upload multipart flow.
- [ ] SQLite FSM storage, scenes, rate limiting/backoff.
- [ ] More attachment builders and broader webhook verification.
