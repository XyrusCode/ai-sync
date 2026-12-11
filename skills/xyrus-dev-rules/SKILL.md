---
name: xyrus-dev-rules
description: Cross-language engineering rulebook for all coding work (PHP, TypeScript, Rust, Go, Kotlin, Python). Invoke as `xyrus-dev-rules [-php] [-ts] [-rust] [-go] [-kotlin] [-python]` for a scoped review, fix, test or build pass. Covers module structure, naming, type contracts, database access and tenancy, validation, error handling, auth and audit, async work, duplication, frontend data fetching, testing, CI enforcement, git/PR hygiene, secrets, performance, compatibility and comments. Load before writing, reviewing, refactoring or testing code in any repository.
---

# Engineering Rulebook

Rules for agents doing coding work. Stack-specific product choices are deliberately excluded; these rules outlive any framework.

## Invocation

Use it as `xyrus-dev-rules [-php] [-ts] [-rust] [-go] [-kotlin] [-python] [review|fix|test|build]`.

- **Language flags** select the language section(s) to apply on top of the cross-cutting rules: `-php`, `-ts`, `-rust`, `-go`, `-kotlin`, `-python`. Combine them (`-ts -php`). With no flag, apply the cross-cutting rules and consult a language section only when the code is in that language.
- **Mode** is the verb in the request. `review` is a read-only audit that reports findings by rule ID. `fix` applies corrections for the findings and re-runs the checks. `test` writes or repairs tests. `build` implements the change. Default when unspecified: review, then ask before editing.
- **Report findings with their rule IDs** (e.g. `GO1`, `D3`, `Q4`) so the user can point at one.

Examples:

```
use xyrus-dev-rules -go to review and make fixes
use xyrus-dev-rules -ts -php to review this PR
use xyrus-dev-rules -rust -kotlin to check my changes
use xyrus-dev-rules -python to review this script
```


**How to apply:** read the sections relevant to the task, and follow the language section for the language you are writing. Language sections add to the cross-cutting sections, never replace them. When two rules conflict, the more specific one wins. Ledgers and allowlists may only shrink.

---

## 1. Foundation

**F1. Docs are the source of truth.** Read the repo's docs and indexes before coding. When code and docs disagree, the docs win unless a deviation is recorded in the same change.

**F2. Record every deliberate deviation.** Date, reason, mitigation, and what is now stale. An undocumented deviation is a bug.

**F3. Verify before you rely.** Check installed versions, existing structure, sibling files and the known-gaps register before writing code or "discovering" a problem. Confirm package APIs against the installed version, not memory.

**F4. Generated artifacts are regenerated, never hand-edited.** Catalogs, API specs, typed clients and snapshots are rebuilt by their generator and committed in the same change that made them change.

**F5. Use stable IDs everywhere.** Requirement, threat, control and test-case IDs are stable; cite them in commits, PRs and tests.

**F6. One canonical instruction file per workspace.** Copies for other tools are generated from it, never edited independently.

## 2. Structure

**S1. One feature, one module.** Routes, controller, service, DTOs, models, enums, policies and tests live together under the feature, unless another module consumes it; then it moves to the shared layer and keeps exactly one home. No layer-first dumping grounds.

**S2. Respect the layer contract.** Route declares path, auth, middleware and contract. Controller validates, calls the service and shapes the response. Service owns domain logic and data access. Serializer owns the wire shape. No layer reaches around another.

**S3. One entity, one serializer.** Every read path (list, detail, action, realtime frame, export) goes through the same mapper so shapes cannot drift. Same for the response and error writers: one each.

**S4. A module owns its pages and settings.** Route, code directory and navigation entry must agree. Config for a module lives with that module, not in a shared control panel. Grouping in a menu is not the same as ownership.

**S5. Modules never import each other's internals.** They talk through a contract bound by the provider. Every allowed edge is ledgered and reviewed.

**S6. Narrow imports, aliases, no barrels.** Import the specific module. Use the path alias; relative imports only within the same folder. Small files with one reason to change. Every source file gets a test companion in the place the repo already puts tests (Q9).

**S7. Colocation ladder.** Code starts beside its feature. Promote it to a shared layer on the second consumer, not in anticipation. Generated contracts, cross-cutting infrastructure and the single database schema are the only things centralized up front. A promoted item keeps exactly one home; never leave a copy behind.

**S8. One data-access home.** Runtime data access lives in one place per layer: services on the backend, one query module per domain on the frontend. Transport never talks to the database or the HTTP client directly, and every cache key comes from its factory. A deviation is recorded in a ledger, not inherited silently.

## 3. Naming

**N1. Names say what they answer.** `isRegisteredForDiscounts`, not `discount()`. Suffixes are contracts: `Query`, `Mutation`, `Dto`, `Request`, `Resource`, `Guard`, `Filter`, `Service`.

**N2. Follow the language's file convention exactly.** PSR-4 namespaces, kebab-case TS modules, dot-separated module files (`users.routes.ts`), PascalCase components; Rust `snake_case` modules and `UpperCamelCase` types; short lowercase Go packages; Kotlin `PascalCase` files and `lowerCamelCase` functions; Python `snake_case` modules and `CapWords` classes. Tests follow the local `*.spec` / `__tests__` convention.

**N3. URIs are kebab-case plural nouns.** The HTTP verb is the verb. Filters go in the query string or a sub-resource, never an invented path segment. Singletons stay singular.

**N4. Typed enums for persisted domains.** PascalCase cases, no new `Enum` suffix, `label()` and `values()` helpers, named composite indexes in migrations, query-key factories including every scope input.

## 4. Types & Contracts

**T1. Strict types, no escape hatches.** No implicit any and no untyped inputs. The escape hatch is language-specific and equally banned: `any` in TypeScript, `Any` and unjustified `# type: ignore` in Python, ignored errors in Go, `unwrap`/panic on fallible Rust paths, `!!` and platform types in Kotlin. Every lint disable names the specific constraint it works around.

**T2. Canonical unions beat `string`.** Import the generated enum or union so a typo fails at compile time instead of as a 422 in production.

**T3. One schema is the source of truth per request.** Zod DTO or FormRequest defines it; types are inferred from it, never re-declared by hand.

**T4. The API contract is generated from code and committed.** Clients regenerate from it in the same change set. Both sides of a contract land together.

**T5. Contracts are snapshot-tested.** A shape change must fail a test, not slip through review.

**T6. Change contracts additively.** New optional/nullable/defaulted fields, new namespaces. Never rename, remove, retype or re-enum in place.

**T7. One wire shape across transports.** HTTP and realtime use the same serializer. Envelopes are stable and machine-readable (`success`, `code`, `data`, `pagination`; errors add `error`, `code`, `details`).

## 5. Data & Database

**D1. Default-deny tenancy at the data layer.** Every tenant-owned model is scoped; every write is stamped; the tenant id is server-derived, never accepted from the client. Cross-tenant access answers 404, not 403.

**D2. Use the tenant-scoped client for domain data.** The unscoped client is only for auth and tenant resolution. Validate foreign ids through the scoped model rule, never a raw `exists` (the query builder skips global scopes).

**D3. Never bare-strip a scope.** Re-pin atomically to an already-authorized model. Every opt-out is enumerated in a reviewed ledger that fails the build when it changes.

**D4. Store each fact once.** Derived values (lateness, hours worked, totals, flags) are computed in the read layer. If a surface needs caching, cache at the service layer, never denormalize back onto the row.

**D5. Enums end to end.** Enum columns, enum casts, and persistence through `Enum::Case->value`, never a literal string.

**D6. Timestamps belong to the database.** Explicit `created_at`/`updated_at` columns with DB defaults; never `timestamps()`; never set both by hand in bulk inserts. A deliberate exception is documented and minimal.

**D7. One migration = one coherent change.** What applies and rolls back together. One table per file except tightly coupled parent/children. Explicit index names. A real `down()`. Never edit a shipped migration; consolidate only unshipped ones against a verified baseline with a reset plan for every environment that ran them.

**D8. Pagination is centralized.** Guaranteed total order with an id tie-breaker, clamped page size, query string preserved. Cursor pagination only for realtime feeds, ledgered with a reason.

**D9. Query discipline.** No lazy loading: eager-load every relation a resource reads at the query boundary. No ORM writes inside loops; batch them. Transactions for multi-step domain writes. Read replicas for reads, primary for writes and transactions. Cap connection pools in serverless runtimes.

**D10. Unsafe writes are idempotent by design.** Reserve, run, record, keyed by tenant + actor + key, payload-hashed, with abandoned-reservation takeover and only successes recorded.

**D11. Exact money, explicit deletes, stable keys.** Decimal columns cast to a money value object, never float. Soft deletes scoped by default; `withTrashed` is explicit and justified. UUIDs plus a morph map for polymorphic keys. Bulk writes that bypass model events set stamps and audit fields explicitly.

## 6. Validation

**V1. Validate at the boundary.** The request schema owns per-field validation; controllers and services don't re-check what it already rejects. Stateful cross-row checks (conflicts, overlaps, races) are domain rules in the service or a custom rule.

**V2. Presence vocabulary is deliberate.** `required` / `sometimes` / `nullable`, presence tokens first, never `required` + `nullable`. Store and Update share a presence-parameterized trait; store-only fields stay on Store.

**V3. Compose canonical rule factories.** No copy-pasted rule strings. One shared validator per concept (email, phone, address, amount); no feature-local regexes. Exercise the same realistic inputs across create, edit and submit.

**V4. Validate what is persisted, not just what is accepted.** Normalization, bounds, enum values and stored representations are all part of the contract.

## 7. Errors

**E1. One error writer.** Every error path returns the same envelope with a stable machine-readable code. Errors are typed and operational: 4xx user-actionable, 5xx reported to monitoring.

**E2. Never leak internals, never swallow failures.** Raw exception text and ORM dumps never reach clients; originals always reach monitoring. A downed side channel must not block the core write, but its failure must be reported, not just logged.

**E3. Never degrade to the insecure version of a failed step.** If the security step failed, stop. There is no fallback.

**E4. Fail closed on missing flags, config or tenant context.** Map framework errors (malformed JSON, too large, validation) to explicit codes. Keep the happy path at one level of nesting with guard clauses.

## 8. Security, Auth & Audit

**A1. Server-side authorization on every endpoint, deny by default.** Client checks are UX only. Role semantics (e.g. owner implies admin) are documented and tested. No new endpoint without a guard.

**A2. Admin is never self-assignable.** Admin auth requires MFA. Privilege changes are provisioned out of band.

**A3. Token discipline.** Short-lived access, hashed/rotated/revocable refresh. Never log tokens, passwords or secrets.

**A4. Audit everything security-relevant.** Append-only rows with actor, action, target and timestamp, never sensitive values. Entity tables carry blameable stamps; bulk writes set them; queued jobs propagate the initiating causer; the audit tenant derives from the subject, not the causer. Causer resolution is one function.

**A5. Media is private by default.** Short-lived presigned URLs, authenticated preview paths, and signed URLs treated as opaque (never append extensions or params). Verify expiry and refresh behavior.

**A6. CORS is an explicit allowlist.** An empty env value must not silently deny or allow everything. Feature flags gate rollout, never authority; dangerous flags are locked and need a named deploy or console action.

**A7. Test the security matrix.** Cross-tenant read and write, each role, blocked/deleted account, invalid/expired token, replayed idempotency key.

## 9. External Services & Async

**X1. Bound every outbound call.** Connect and response timeouts, always. Wrap providers in a circuit breaker with a defined fallback.

**X2. Optional integrations degrade to a documented no-op.** Required ones fail loudly. Each integration's env is validated at boot; blank is not the same as missing and is decided deliberately.

**X3. Delivery is best-effort.** Broadcast, mail and SMS failures are caught, reported and never block the write.

**X4. Queue config uses only fields the worker reads.** Declare retries/backoff/timeout explicitly for external-call jobs. Pass models as constructor parameters instead of lazy-loading relations on the worker. Drain queues deliberately.

**X5. Long work runs in the background.** Return a handle and keep working; never sleep-poll.

## 10. Reuse & Duplication

**R1. Extract knowledge early, similarity late.** When the duplication is the same knowledge (a fact, rule or format that must not drift), extract it immediately. When it is mere similarity, wait for the third occurrence for the same reason: duplication is cheaper than the wrong abstraction.

**R2. Search before you write.** Existing helper, component, config package or pattern first; extend it if it is close rather than starting a parallel one.

**R3. One source of truth per fact.** Constants, validators, serializers, permissions, seed/reference data, error writers, pagination. If you need a variant, parameterize the existing one or wrap once at the boundary.

**R4. Exceptions live in ledgers, never in new code.** A ledger entry needs a reason and a named owner, and the list may only shrink.

**R5. Prefer deletion.** The smallest diff that solves the problem. Don't fork a file to change one line. Don't delete staged scaffolding that a test references unless the owner confirms it is dead.

**R6. Extend the primitive, don't fork it.** Parameterize (presence/options), compose (schema algebra, field-group builders), or bind a contract with a default implementation. Inheritance only when the base owns the invariant. A fork is a last resort that needs a ledger entry.

## 11. Frontend

**U1. Query hooks are uniform.** Per-domain key factory including scope inputs, `enabled` guards, explicit return types, deliberate stale time.

**U2. Paginated endpoints use infinite queries.** Keep the whole page envelope so the cursor survives; never fetch only page one.

**U3. Every query surface renders loading, empty, error + retry distinctly.** An error is never disguised as empty, and retry is wired.

**U4. Realtime merges into the cache.** `setQueryData` with dedupe by id; reserve invalidation for changes that cannot be reconstructed client-side.

**U5. Mutations always handle errors.** Silence reads as success. Merge props explicitly (spread then override drops caller props). Per-record state is keyed by record id and reset on id change without effects or render-time ref writes.

**U6. Interaction details are part of correctness.** Decision screens refetch (stale time 0, on mount/focus); derived lists are memoized; loading guards clear when the promise settles; every icon-only control has an accessible name and tests query by role + name.

## 12. Testing

**Q1. Red first.** Write the failing test, then the fix. After the fix, revert it, confirm the test fails, restore. That is the only proof the test covers the bug.

**Q2. Never assert the bug.** If a test encodes wrong behavior, flip it in the same commit as the fix.

**Q3. Assertions are exact and anchored.** Exact strings for contracts, every preset for factory-style validators, structural shape for configs. Every negative-only test gets at least one positive assertion, or it passes on a blank screen.

**Q4. Database tests declare isolation.** Never the shared base database, never two isolation mechanisms in one chain. The mechanism is per stack: isolation traits in PHP, `#[sqlx::test]` or testcontainers in Rust, per-test transactions and `t.Cleanup` in Go, Testcontainers with a rolled-back transaction in Kotlin, pytest with a rolled-back transaction in Python. Seed once per class or module, factories otherwise.

**Q5. Run what you changed, background what you didn't.** Changed-file tests locally, the impacted selector when it exists, the full suite in the background only when the change is broad. Pass the no-coverage flag locally when the config demands a driver.

**Q6. Contract, architecture, tenancy and authorization tests are part of "done"** even when your diff didn't touch them.

**Q7. Every architecture rule is executable.** A guard test derives its set from the schema or code, asserts it actually checked something (> 0), and fails on unledgered exceptions. Ledgers only shrink.

**Q8. Tests are deterministic and honest.** Fixed clock, explicit fixture status, no network, external services mocked at the boundary, real contracts instead of `stdClass` dodges. Don't write a verification script for what a test already proves.

**Q9. Test placement follows the repo.** Tests are either colocated with their source or mirrored centrally, never both in one repo. A new file gets its companion in the place the repo already uses, enforced by a rule.

## 13. Enforcement & CI

**C1. Every convention that matters is enforced mechanically.** Lint rule, static-analysis sniff, guard test or CI gate: PHPCS/PHPStan, ESLint/tsc, `clippy`/`rustfmt`, `go vet`/`staticcheck`/`golangci-lint`, `detekt`/`ktlint`, Ruff and a Python type checker with pytest. A rule nobody checks erodes.

**C2. Hooks run.** Never `--no-verify`; fix the lint, not the gate. Never read a piped lint as passing (the pipe returns the last command's status): redirect and check the exit code.

**C3. CI shape.** Full lint over the codebase, changed-scope tests on PRs, the full suite on the default branch. Keep the changed-only selector honest and narrow.

**C4. Deploy through the sanctioned path only.** Banned commands are banned for a recorded reason. Pin the toolchain, commit lockfiles, and verify artifacts/success markers when a platform lies about exit codes.

## 14. Git, PR & Evidence

**G1. Branch from the latest origin default unless told otherwise.** Never commit to the default branch; always a PR/MR.

**G2. Conventional commits**, enforced by commitlint.

**G3. No assistant attribution anywhere.** No co-author trailers, no "generated with", no session links in commits, PR titles or descriptions.

**G4. One coherent change per PR.** Don't bundle unrelated edits.

**G5. Evidence matches the change.** API/contract PRs: before/after request-response diff against the base plus spec diff, and a re-runnable test. UI PRs: screenshots of the new flow. Evidence uses synthetic fixtures, redacted details and never credentials or real personal data.

**G6. Commit every derived artifact your PR touched** (catalogs, specs, typed clients, snapshots) and state deviations, contract pairing, deploy sequencing and what you did not run in the description.

## 15. Secrets & Environments

**P1. Env is schema-validated at boot.** Missing required fails fast; optional integrations are documented no-ops.

**P2. Secrets live in exactly one place outside the repos.** Only templates and scripts are committed. Filled env files, and secret values in logs, docs or chat, are banned.

**P3. Blank is a decision.** Decide and document whether blank means disabled or missing.

**P4. Machine-specific config is gitignored.** Docs describe the shape, not the machine.

## 16. Performance

**N1. Index the paths you query.** Every filter, order and join path; trigram indexes for `ILIKE` search.

**N2. Clamp and narrow.** Bounded page sizes, only the columns you read, no N+1 (eager load, batch or preload what a transform reads).

**N3. Caching is explicit and degradable.** A passthrough must be documented, and you cannot benchmark cache hits when it is disabled.

**N4. Keep runtimes healthy.** Cap serverless connections, queue long work, and verify bundling/minification against real runtime behavior (route registration, dynamic imports) before shipping it.

## 17. Compatibility & Change

**K1. Deployed clients are a hard boundary.** Additive changes only; existing routes, shapes, enum values, error envelopes and documented workflows keep working.

**K2. Pair API and client changes.** Deploy the API first and stay compatible with the old client during rollout. Database changes are forward-only: expand, migrate, contract.

**K3. Deprecate explicitly.** Docblock, changelog and a removal date. Never silently.

## 18. Comments & Documentation

**M1. Comments explain why, not what.** Record the constraint, the workaround and the surprising behavior; never narrate the obvious line.

**M2. Every lint disable names the constraint.** Bare disables are banned. No new entries in debt lists; they exist to record history and may only shrink.

**M3. Update docs with behavior.** Keep durable "why" records (ADRs, deviation registers) instead of burying decisions in comments.

**M4. Don't create unrequested documentation.** When a doc exists, keep it current.

---

## 19. Rust

**RS1. Make illegal states unrepresentable.** Model states as enums carrying their data, never boolean flags or stringly-typed fields. Newtype identifiers, money and units so an ID of one domain cannot be passed where another belongs.

**RS2. No panics on fallible paths.** `unwrap`/`expect` are banned in libraries, services and request handlers; propagate with `?`. A panic is reserved for a programmer invariant, and `expect` must name that invariant. Startup config may `expect` after a checked parse.

**RS3. Errors are typed at the boundary, contextual at the edge.** A library error is an enum with one variant per real failure (`thiserror`); the application edge may add context (`anyhow`). Never stringly errors internally; preserve the source chain.

**RS4. Borrow, don't clone.** Parameters take `&str`, slices or `&T`; return owned only when ownership is the point. A `.clone()` that exists to appease the borrow checker is a design smell: restructure, or document why the copy is required.

**RS5. `unsafe` is a proof, not a shortcut.** Minimal blocks, each with a `// SAFETY:` comment naming the invariant, wrapped behind a safe API with tests. No `unsafe` without that comment.

**RS6. Derive deliberately.** `Debug` everywhere; `Clone`, `PartialEq`, `Default` only when the semantics are valid. No wildcard `_ =>` arm over an enum you own: a new variant must fail compilation.

**RS7. Async has an owner.** No detached `tokio::spawn` without a reason and a cancellation story. Never hold a lock or a blocking resource across `.await`; blocking work goes to the blocking pool; channels are bounded.

**RS8. Visibility is minimal.** `pub(crate)` by default, `pub` only for the intended surface. Public items carry doc comments with `# Errors` / `# Panics` where they apply.

**RS9. Boundaries are DTO'd.** Wire and database types (`serde`, `sqlx`) are separate from domain types with explicit conversions. `rename_all` is explicit; `deny_unknown_fields` is a decision, not a default.

**RS10. Clippy and rustfmt are gates.** `cargo fmt --check`, `cargo clippy -- -D warnings`, `cargo test` in CI. No blanket `#[allow]`; a targeted allow carries a reason.

**RS11. Tests live where they belong.** Unit tests in the same file under `#[cfg(test)]`; integration tests in `tests/`. Property tests for invariants, a real database harness for queries, no network in unit tests.

**RS12. Workspaces split by domain, not layer.** One crate per bounded responsibility; `main.rs` is wiring only. Shared code moves to a workspace crate on the second real consumer (rule of two).

**RS13. The workspace is the architecture.** Dependencies point inward: domain, application, adapters, composition root. `main` only wires. Split crates only when the boundary earns compiler enforcement; features compile adapters in or out, never remove core code.

**RS14. Production readiness is part of done.** Structured `tracing` spans, golden-signal metrics, health/readiness probes that check dependencies, and graceful shutdown that drains requests and tasks and flushes telemetry.

**RS15. Build and API economics are gates.** Measure with `cargo build --timings` before tuning; use sccache/rust-cache (save only on main), mold/lld, nextest, and `CARGO_INCREMENTAL=0` in CI. Public API is semver-checked with `#[non_exhaustive]`, private fields, `cargo-semver-checks`, `cargo-deny` and `cargo-audit`.

## 20. Go

**GO1. Errors are values, never ignored.** Handle, return, or explicitly document why not; a discarded error needs a comment. Wrap with context and `%w`; unwrap with `errors.Is`/`errors.As`, never string matching. `panic` is not an error path.

**GO2. Return early, keep the happy path left.** No `else` after `return`. Guard clauses over nesting.

**GO3. Accept interfaces, return structs.** Interfaces are small (1-3 methods) and defined by the consumer. No interface until a second implementation or a test fake exists. Assert at compile time: `var _ Iface = (*T)(nil)`.

**GO4. Context is the first parameter, never stored.** Request and IO paths take `context.Context` and honor cancellation and deadlines. Every outbound call gets a timeout on top.

**GO5. Zero values are useful.** A type is usable without a constructor where it can be; constructors exist only to enforce invariants.

**GO6. Every goroutine has an owner and an exit.** No fire-and-forget. Use `errgroup` or a done channel, bound concurrency, and run the race detector (`-race`) in CI. Only the sender closes a channel.

**GO7. Locks guard state, not functions.** Document lock ordering; never copy a type containing a mutex (pointer receivers); never hold a lock across channel operations or IO.

**GO8. Packages are small, lowercase and domain-named.** No `util`, `common` or `helpers`; no stutter (`user.User` -> `user.Account`). `internal/` for anything not public. `cmd/<binary>` holds thin mains.

**GO9. Slices, maps and resources.** Check `ok` when the zero value is ambiguous. Copy a subslice before retaining it. Preallocate when the size is known. Close what you open with `defer` in the right scope, and don't leak goroutines or file handles.

**GO10. JSON and DB boundaries are explicit.** Separate transport and domain structs, explicit tags; `omitempty` and pointer fields for tri-state are decisions. `sql.Rows` is always closed; scan errors are always checked.

**GO11. Table-driven tests with `t.Run`.** `t.Parallel` where safe, `httptest` for handlers, fakes over generated mocks. `gofmt`, `go vet`, `staticcheck` and `golangci-lint` are gates.

**GO12. Generics only remove real duplication.** No type parameter over a single implementation. Code generation is welcome for repetitive boilerplate when generated files are marked and reproducible.

**GO13. Shutdown is ordered.** Stop accepting, cancel the root context, drain workers with a bounded timeout, flush telemetry, and close resources in reverse creation order.

**GO14. Pool capacity is planned, not defaulted.** One `*sql.DB` per process; always set `MaxOpenConns`, `MaxIdleConns`, `ConnMaxLifetime` below the proxy idle timeout, and `ConnMaxIdleTime`; size against `max_connections / replicas`; every query carries a context deadline.

**GO15. Optimize from profiles only.** CPU/heap/goroutine/mutex/block pprof first, benchmarks with `-benchmem` compared via benchstat, escape analysis to explain allocations. Target bounded, understood allocations, not zero-allocation dogma.

## 21. Kotlin

**KT1. Nullability is the type system, not an obstacle.** No `!!` in production; `requireNotNull`/`checkNotNull` with a message at boundaries. No platform types: declare explicit nullability when crossing Java.

**KT2. Immutability by default.** `val` over `var`; `List`/`Set`/`Map` at boundaries rather than mutable variants; `data class` for values; change by `copy`.

**KT3. Sealed hierarchies with exhaustive `when`.** No `else` branch over a sealed type: a new case must fail compilation.

**KT4. Structured concurrency.** No `GlobalScope`, no `runBlocking` in production. Every coroutine has a parent scope; dispatchers are injected, not hardcoded; cancellation propagates; `supervisorScope` only when partial failure is intentional.

**KT5. One error strategy per layer.** Sealed result types or exceptions, not both. No empty `catch`; no catching `Throwable` except at the edge for logging; no exceptions for control flow.

**KT6. Scope functions don't hide state changes.** No nested `let`/`apply`/`run` chains mutating state; don't return `apply`'s receiver when the intent was mutation. Prefer a named function once the block stops being trivial.

**KT7. `lateinit` is for framework-injected state only.** Prefer constructor injection, `by lazy`, or nullable-with-explicit-init. It never represents "not initialized yet" in domain code.

**KT8. Visibility and packages.** `internal` for non-public API; package by feature, not by layer; no wildcard imports; libraries use explicit API mode.

**KT9. Boundaries are DTO'd.** `@Serializable` transport types stay separate from domain types with explicit defaults; serialization annotations never leak into domain models.

**KT10. Gradle is reproducible.** Version catalogs, pinned versions, no dynamic versions, committed wrapper and lockfiles where supported.

**KT11. Tests are deterministic.** `kotlin.test`/JUnit 5, `runTest` with an injected test dispatcher, no `Thread.sleep`, Testcontainers for real databases. Test names state the behavior.

**KT12. Detekt and ktlint are gates.** No blanket suppression; a suppression names the rule and the reason.

**KT13. Compose state is hoisted.** Composables are stateless and take state down / send events up; lazy lists use stable keys; side effects live in `LaunchedEffect` / `rememberUpdatedState`; no business logic in a composable; every composable is previewable.

## 22. Python

**PY1. Annotate the surface, check it in CI.** Public functions and classes fully typed; mypy or pyright strict on new code; `# type: ignore[code]` only with a reason, never bare.

**PY2. Parse at the edge, trust inside.** Pydantic/TypedDict at ingress (API, config, files); plain frozen dataclasses for trusted domain objects. The transport model never becomes the domain model.

**PY3. Exceptions are a taxonomy, not control flow.** Catch specific exceptions, `raise ... from`, no bare `except`, no silent swallow; a domain hierarchy translated at the edge; resources in `with`.

**PY4. No mutable defaults, frozen values.** `None` sentinel then build inside; `@dataclass(frozen=True, slots=True)` for value objects.

**PY5. One config file.** `pyproject.toml` holds metadata, Ruff (lint + format), the type checker and pytest; a lockfile is committed; no dynamic versions.

**PY6. Package by feature, thin `__init__`.** `src/` layout, absolute imports, no wildcard imports, `if __name__ == "__main__"` guard, scripts separated from importable library code.

**PY7. Async doesn't block.** No blocking IO inside `async`; every external await has a timeout; `gather(return_exceptions=...)` only when intended; every task has an owner.

**PY8. Ruff and pytest are gates.** `ruff check`, `ruff format --check`, the type checker and `pytest --strict-markers` run in CI.

**PY9. Stdlib first, context managers always.** `pathlib` over `os.path`, `contextlib` for resources, generators for streaming, no `eval`/`exec`, `subprocess` with a list and `check=True`.

**PY10. Tests are fixtures plus parametrization.** pytest, `tmp_path`, monkeypatch at the boundary, no network, one behavior per test, the repo's placement convention.

**PY11. Imports are explicit and side-effect free.** No import-time IO or network; configuration loads in `main()` or a factory.

**PY12. A script is still code.** Tooling scripts get a usage docstring, type hints and a real exit code; on the second consumer they move into the package with a test.
