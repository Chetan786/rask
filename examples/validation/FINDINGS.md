# Validation findings — HTTP JSON API server

Program: `examples/validation/` — an in-memory work-item tracker (16 files,
~1600 lines), written to the **spec**. Re-verified against `main` after the
compiler absorbed this program and fixed most of the gaps the earlier passes
found.

**Status on current `main`:**

| Stage | Result |
|-------|--------|
| `rask parse` (every file) | **clean — 0 errors** |
| `rask build` (type-check) | **clean — 0 type errors** |
| `rask build` (native codegen) | **succeeds — produces a binary** |
| Run + serve | **works** — `GET /health`, `/tasks`, `/tasks/{id}`, `/metrics` return correct JSON |

The program now **compiles to native and runs**. `curl`:

```
GET /health   → {"status":"ok","uptime_ms":2007,"tasks":3}
GET /tasks    → {"items":[{"id":3,"title":"ship it","priority":"urgent",...},
                          {"id":1,...,"priority":"high"},{"id":2,...}],"total":3}
GET /metrics  → {"total_requests":2,"error_rate":0,"p50_ms":0,"slow_over_250ms":0}
```

The seed data arrives through a `spawn`/channel pipeline, tasks come back sorted
by the auto-derived `Priority` ordering, ids round-trip through the nominal
newtypes, and the store lives in a `Pool<Task>` reached through `using` context
clauses. All of it type-checks and lowers.

## Progress since the last pass

Nearly everything the earlier passes filed got fixed, and this program was the
driver for the codegen work (#463). Restored to their **spec-idiomatic** forms
here, verified compiling **and** running:

- **Nominal newtype ids** — `type TaskId = u64 with (Equal, Hashable, Comparable)`
  + `extend`/`next()`, `TaskId(n)` / `.value` (was structs; #445).
- **Field defaults** — `port: u16 = 8080`, `Config {}` / `TaskPatch {}` /
  `Metrics {}` as the default value (was `.new()` constructors; the "No Default
  trait" design, now real). 23 declared field defaults across the program.
- **Sequence adapter with capture** — `slow_count` is
  `.iter().filter(|ms| ms >= budget).count()` again (was a loop; #450).
- **Union error try** — `prepare_create` returns
  `CreateTaskRequest or (json.JsonError | ValidationError)` and `try` widens into
  it (was inline decode+validate; #447).

Parser is fully up to spec — even field defaults and field annotations parse now.

## Still not landing (kept as workarounds, with the layer that breaks)

The pattern is "fixed at parse/check, not yet at codegen." Each type-checks; the
noted form is what the program actually uses.

**Type-checker (partial):**
- **Bare-enum `ErrorMessage` auto-derive (ER6, #378)** — a plain error enum still
  errors `does not implement ErrorMessage`. AuthError keeps `@message`.
- **`@message` auto-delegate (ER37, #446)** — compiles, but `o.message()` on a
  wrapper variant returns an empty string at runtime. ApiError hand-writes
  `message()` delegating per arm.
- **OC1 `Equal`-override + `Comparable`-redeclare (#340)** — declaring a custom
  `Equal` then re-declaring `Comparable` errors `does not implement Comparable`.
  EmailAddress keeps `Equal` + `Hashable` only.
- **Field annotations** parse and check, but `json.decode` ignores `@rename` /
  `@default` (decode of `{"task_title":...}` into a `@rename` field fails). DTOs
  use plain field names.

**Codegen (type-checks, mis-lowers or won't lower):**
- **`json.decode<Struct>` returns an error at runtime** — both interpreter and
  native. This is the big one: every `POST` handler falls to
  `"invalid JSON"`, so writes don't work. Reads are fine. **Filed #506.**
- **`with <module-const mutex> as v { … }` returning an aggregate** miscompiles
  to garbage (a scalar return like `task_count()` is fine; a `ListResponse` /
  `MetricsSummary` is not). Handlers use inline `.lock()` (#448 fixed the
  type-check, not the aggregate lowering).
- **Generic fn with a trait bound, instantiated at N types** →
  `DuplicateDefinition("json_response$_")` — every instantiation mangles to the
  same symbol. `json_response` takes a pre-encoded `string` (#449 fixed the
  bound check, not monomorphization naming).
- **`StringBuilder.push(interpolated)`** drops leading characters at runtime
  (#453 made it resolve). `inspect` uses `Vec` + `join`.
- **`as any <DuckTrait>` + method dispatch** — `/debug/inspect` returns garbled
  bytes; the duck-trait vtable path mis-lowers.
- **`SystemTime.now()`** → codegen `Function not found: SystemTime_now` (#451
  added the type, not the lowering). Timestamps use `Instant.elapsed()`.
- **`http.listen` accept loop + linear `Responder`** → Cranelift verifier
  `terminator before end of block` (#452 added the free functions, not a
  lowerable accept loop). `main` uses `listen_and_serve`, so the flagship
  linear-Responder demo is still a note.
- **enum-variant-literal `.compare()`** (`Priority.Low.compare(...)`) → codegen
  `Function not found: Low_compare` (receiver mangled to the variant). Tests
  compare with `<`/`>`.

**`rask test` regression:** `rask test examples/validation` errors
`E0208: 'spawn' shadows an imported name` pointing at a **comment line** in
config.rk — a misattributed span (the program imports no `spawn`; `rask build`
is fine). **Filed #507.**

## Spec-doc findings that persist

- **#336** `json.encode` return type — json.md (infallible) is correct; encoding.md
  still says `-> string or JsonError`.
- **#337** `using` clause vs return-type ordering — pools.md and canonical-patterns
  still disagree.
- **#341** typed domain error → boundary enum has no `try` sugar — 25 `else |e|
  e.to_api()` maps, still the largest single ceremony.
- **#342** `if x == Enum.Unit { }` block/struct-literal ambiguity.
- **#359 / #339** channel doc + multi-producer story.

## Metrics

Ergonomic Delta (Rask vs Go handler bodies): get_task ≈ 2 lines vs ~8, create_task
≈ 14 vs ~27 — ED ≈ 0.25–0.55, well under 1.2.

Ceremony: **25** `else |e|` error maps (the #341 gap), 11 conformance
declarations, 6 `as any` casts, 1 `ensure`, 23 field defaults.

## Bottom line

The language as parser + type checker sees it is in good shape — the program is
spec-idiomatic and type-checks with zero errors. Native codegen now builds and
runs the read path correctly; the remaining work is a cluster of codegen
lowerings (decode, aggregate returns out of `with`, generic monomorph naming,
duck-trait dispatch, StringBuilder, SystemTime, the accept loop) that each
type-check but don't yet emit correct code.
