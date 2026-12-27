# Development log

## 2026-12-27
- Created repository, pinned upstream schema snapshot with PROVENANCE.md, added workspace manifests, CI (Blood 0.0.23, package fetch, store cache, daily cache prune keeping newest three), hello example, AGENTS/README/DESIGN/PLAN docs.
- Converted pinned OpenAPI YAML to schema.json (derived data) and built tools/openapi_gen.blood: schemas 133 -> 120 structs + 7 enums + 33 Request structs + operations catalog; all compile; 4 generated-model/catalog tests pass; gates green.
- Added http package dependency; built Client on pkg/http (Authorization header, base https://platform-api2.max.ru, percent-encoded query, JSON body, MAX error parsing) and typed get_me/get_chat/get_updates/send_message; 4 client tests with http.Client.Stub. Suite 9 tests.
- Added aiogram-style runtime core: fsm.blood (FsmStorage service default MemoryStorage, FsmStrategy UserInChat/Chat/User, FsmChange), events.blood (UpdateEnvelope parse/decode_as for message_created/message_callback/bot_started, context_ids), core.blood (EventContext, HandlerOutput, Action.SendMessage, MiddlewareOutcome), filters.blood (BasicFilter, MessageFilter Command/TextContains/State/Custom, CallbackFilter Payload/Prefix, BotStartedFilter, state), dispatcher.blood (middleware chain, typed handlers, generic update handler, FSM persistence, SendMessage action execution); 4 dispatcher/FSM tests.
- Added polling.blood: raw /updates page retrieval with marker/types/limit/timeout, parse_webhook_updates; 2 tests.
- Added examples/echo_bot.blood (Long Poll echo loop with env token), README feature/usage docs, CI build step for echo_bot.
