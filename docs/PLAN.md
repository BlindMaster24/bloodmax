# bloodmax roadmap

Status: v0.1.0 released; active development on Blood 0.0.28. [x] done, [~] partial, [ ] pending.

## Done
- [x] Upgraded pinned toolchain to Blood 0.0.28: workspace/package manifests, package.lock at commit c3b7430d145e, CI setup-blood pin (0.0.27 migration added source: .Blood root Grants, direct tls dependency and tls.Unaudited in echo_bot, direct http dependency in examples); 54 tests green.
- Pinned MAX Bot API 0.0.34 OpenAPI snapshot + generator: 115 structs, 5 discriminated unions with std.Json codecs, 7 enums, 33 request structs, 33 typed api funcs + catalog.
- Client on pkg/http with typed MaxError, query/body handling, typed helpers and generated API methods.
- Polling PollState/poll_once with marker persistence and poll_and_dispatch_once; webhook handle_webhook.
- Runtime: Dispatcher middleware, typed/generic handlers, FSM MemoryStorage, Action.SendMessage/Call + helpers, rich filters.
- Builders/helpers: inline keyboards, markdown/html bodies, photo/file attachments, send_text/send_photo/send_document/send_formatted helpers.
- 54 tests; CI pinned to Blood v0.0.28.

## Next
- [ ] Typed dispatcher handlers for remaining update types.
- [ ] Media upload multipart flow.
- [ ] SQLite FSM storage, scenes, rate limiting/backoff.
- [ ] More attachment builders and broader webhook verification.
