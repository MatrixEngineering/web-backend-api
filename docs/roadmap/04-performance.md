# Phase 4 — Performance & scale

**Goal:** measure first, then make it fast — and support real-time clients.

**You will learn:** profiling queries and CPU, indexing, caching and invalidation, load testing,
connection pools and backpressure, long-lived connections.

---

## 4.1 Seed data & baseline

**Why it matters:** without numbers you're guessing. Most "optimizations" made without a baseline
make the code worse and the system no faster.

**Read first:**
- *Designing Data-Intensive Applications* (1st ed.) — Chapter 1, the "Describing Performance" section (percentiles)
- k6 docs — getting started and thresholds (or `oha`'s README)

**Tasks:**
- [ ] Script in `scripts/` to seed realistic volume (e.g. 100 orgs, 10k users, 1M tasks)
- [ ] Load test the main endpoints with `k6` or `oha`; record p50 / p95 / p99 and RPS
- [ ] While the test runs, watch the `/metrics` endpoint from [0.5](00-foundations.md#05-basic-observability)
      (latency histograms, DB pool usage) and note what it shows next to the load generator's numbers
- [ ] Save the baseline numbers in this file (table below)

| Endpoint | p50 | p95 | p99 | RPS | Notes |
|----------|-----|-----|-----|-----|-------|
| `GET /api/v1/tasks` (list) | | | | | |
| `GET /api/v1/tasks/{id}` | | | | | |
| `POST /api/v1/auth/login` | | | | | |

**Hints:**
- The existing `tower_governor` limits (or your own layer from [2.5](02-auth.md#25-rate-limiting)) will cap your load test — use a config/env switch for load tests, don't delete the limiter.
- Note **which build profile** the server ran with. The root `Cargo.toml` release profile uses `opt-level = "z"` (optimise for size), which
  is usually slower than `opt-level = 3`; see [4.6](#46-cpu-profiling). Re-measure once you've decided what production should use.
- Do [4.6 CPU profiling](#46-cpu-profiling) right after this baseline, while the numbers are fresh.

**Done when:** the table is filled in, with the machine and settings noted, and you can rerun the same test with one command.

**Self-check:**
- Why are p99 numbers more important than averages?
- Is your load generator or your server the bottleneck? How do you know?

**Stretch (optional):** run the load test in CI on a schedule and keep the history.

## 4.2 Query tuning

**Why it matters:** most backend performance problems are database problems.

**Read first:**
- PostgreSQL docs — "Using EXPLAIN" and the "Indexes" chapter ("Multicolumn Indexes")
- *Use The Index, Luke!* (Markus Winand) — the pagination / "seek method" sections

**Tasks:**
- [ ] Run `EXPLAIN (ANALYZE, BUFFERS)` on every list query
- [ ] Add composite indexes that match your filter + sort + cursor (e.g. `(project_id, status, created_at, id)`)
- [ ] Find and fix any N+1 queries (e.g. loading assignees per task)
- [ ] Re-run the load test and compare with the baseline

**Hints:** an index that matches the `WHERE` but not the `ORDER BY` still sorts. Look for `Sort` nodes in the plan.

**Done when:** no list query in the hot path does a sequential scan on `tasks` at seeded volume, and the re-run numbers are recorded next to the baseline.

**Self-check:**
- Why does cursor pagination stay fast where `OFFSET` gets slower?
- What does `BUFFERS` tell you that timing alone doesn't?

**Stretch (optional):** find one query where adding an index made writes measurably slower.

## 4.3 Caching with Redis

**Why it matters:** the membership/role lookup runs on every org request. Caching it is easy;
keeping it correct when roles change is the real skill.

**Read first:**
- Redis docs — the `INCR` command page ("Pattern: Rate limiter") and key expiration
- *Designing Data-Intensive Applications* (1st ed.) — Chapter 5, "Replication" (read-your-writes; the same staleness problems apply to caches)

**Tasks:**
- [ ] Add Redis to `docker-compose.yml`
- [ ] Cache "get membership/role for user in org"
- [ ] Invalidate on role change / member removal
- [ ] Move the [2.5](02-auth.md#25-rate-limiting) rate limiter port to a Redis adapter so it works with multiple instances
- [ ] **Write an ADR:** cache placement (see the last question below) — prototype both before deciding

**Hints:** invalidation should happen in the same place the change happens — and what if the invalidation fails after the DB commit?

**Done when:** a role change takes effect on the very next request (test it); the rate limit holds across two app instances; turning Redis off degrades gracefully instead of failing every request (decide and test what "gracefully" means).

**Self-check:**
- What is the cost of a stale cache entry for each thing you cache?
- Cache-aside vs. write-through — which did you build?

**Stretch (optional):** add cache hit/miss metrics (extends the metrics from [0.5](00-foundations.md#05-basic-observability)).

## 4.4 Full-text search

**Why it matters:** `ILIKE '%term%'` can't use a normal index and has no ranking.

**Read first:** PostgreSQL docs — "Full Text Search" chapter, and "Generated Columns"

**Tasks:**
- [ ] Add a `tsvector` generated column on tasks (title + description) with a GIN index
- [ ] `GET /api/v1/tasks?q=...` with ranking
- [ ] Compare speed with the current `ILIKE` filter (`infra/pagination.rs`)

**Hints:** ranking and keyset pagination don't combine trivially — decide what the cursor is for search results.

**Done when:** search results are ranked, still tenant-scoped (reuse the 1.3 isolation tests), and the timing comparison with `ILIKE` is written down.

**Self-check:** how does a GIN index differ from a B-tree, and when would you use a trigram index instead?

**Stretch (optional):** typo tolerance with `pg_trgm`.

## 4.5 Real-time updates

**Why it matters:** users expect boards to update live; long-lived connections change how you think about state, auth, and shutdown.

**Read first:**
- axum docs — `axum::response::sse` and `axum::extract::ws`
- PostgreSQL docs — `LISTEN` / `NOTIFY`

**Tasks:**
- [ ] SSE or WebSocket endpoint: subscribe to a project's task changes
- [ ] Feed it from the outbox events ([3.3](03-background-jobs.md#33-outbox-pattern))
- [ ] Use Postgres `LISTEN/NOTIFY` or Redis pub/sub so it works with multiple app instances
- [ ] Authorize the subscription (must be a member) and handle disconnects / shutdown

**Hints:** what happens to an open stream when the user is removed from the org?

**Done when:** a change made through instance A reaches a client connected to instance B; a non-member can't subscribe (404); graceful shutdown closes streams cleanly.

**Self-check:**
- SSE vs. WebSocket — which did you pick and why?
- Why does real-time need pub/sub once you run more than one instance?

**Stretch (optional):** let a reconnecting client resume from the last event it saw.

## 4.6 CPU profiling

(Numbered 4.6 so existing links stay stable; do it right after [4.1](#41-seed-data--baseline).)

**Why it matters:** the baseline says *that* `POST /auth/login` is slow; only a profile says *where* the CPU went.
"Is it argon2?" is a question you answer with a flamegraph, not with a guess.

**Read first:**
- the `cargo-flamegraph` README (and `perf`'s basics: what a sample is)
- Brendan Gregg — "Flame Graphs" (how to read one)
- the `tokio-console` README, and the Tokio topic guide on `tokio_unstable`

**Tasks:**
- [ ] Look at the root `Cargo.toml` `[profile.release]`: `opt-level = "z"` and `strip = true`. Explain in two sentences why
      that hurts both throughput (size-optimised code, less inlining) and profiling (stripped symbols mean frames show as addresses)
- [ ] Add a `[profile.profiling]` that `inherits = "release"` with `opt-level = 3`, `debug = true`, `strip = false`
      (or `[profile.bench]`); keep `lto` / `codegen-units` the same as release so the profile resembles production
- [ ] Run the load test from 4.1 against a `--profile profiling` build and record a `cargo flamegraph --profile profiling` capture of the login endpoint
- [ ] **Answer with data: was it argon2?** Report what share of samples sit in the hashing function vs. everything else, and show how much it changes with the build profile
- [ ] Run `tokio-console` (add `console-subscriber`, build with `RUSTFLAGS="--cfg tokio_unstable"`) and look at the `spawn_blocking` tasks the
      hasher creates and at any task that is polled for a long time
- [ ] Find one more hot spot in a non-auth endpoint (serialization? the logging layer?) and say whether it is worth fixing
- [ ] **Write an ADR:** which release profile production uses (`opt-level` 3 vs. "z" vs. "s", `lto`, `strip`), with the image size
      from [5.4](05-operations.md#54-image--deploy-hardening), the p99 numbers, and the argon2 cost as evidence

**Hints:**
- Symbols matter more than speed here: `debug = true` (or `debug = "line-tables-only"`) and `strip = false` are what make the graph readable.
- On macOS `cargo flamegraph` uses `dtrace`, which needs elevated permissions; on Linux it uses `perf`. A Linux container or VM is fine.
- Argon2's cost is *deliberate* (memory and time parameters). Don't "fix" it by weakening the parameters — see what OWASP's Password Storage Cheat Sheet recommends, and
  check whether your hashing already runs off the async worker threads (it should be in `spawn_blocking`).

**Done when:** you have a flamegraph committed or linked in the PR, a one-paragraph answer to "was it argon2?" with numbers, and an accepted
ADR for the production profile; the 4.1 table notes which profile each number came from.

**Self-check:**
- What does a flamegraph's width mean, and what does its height mean?
- Why can `opt-level = "z"` make a CPU-bound endpoint slower, and when is that a good trade anyway?
- What would you see in `tokio-console` if you ran argon2 directly on an async worker thread instead of `spawn_blocking`?

**Stretch (optional):** a differential flamegraph (before/after a change), or try PGO / a different allocator and record the effect.

## 4.7 Connection pools & backpressure

**Already exists:** `PgPool` with `max_connections` from config and an `acquire_timeout` of 3 s in
`infra/database/postgres.rs`; a 30 s `TimeoutLayer`; per-IP rate limits.

**Why it matters:** a service with no limit on concurrent work doesn't slow down gracefully under overload — it queues until
everything times out. A small database pool is the first place that limit shows up, so make that behaviour deliberate instead of discovering it in an incident.

**Read first:**
- sqlx docs — `PoolOptions` (`max_connections`, `acquire_timeout`, `idle_timeout`, `max_lifetime`)
- PostgreSQL wiki — "Number Of Database Connections" (why a smaller pool can be faster)
- Google SRE book — "Handling Overload" and "Addressing Cascading Failures"
- tower docs — `ConcurrencyLimitLayer`, `LoadShedLayer` (and `tower::load_shed::error::Overloaded`)

**Tasks:**
- [ ] **Pool sizing:** work out a starting value for `max_connections` from the Postgres server's limit, the number of app instances and the cores
      on the database; write the reasoning down, then test two other values against the 4.1 load test
- [ ] **Run out of pool on purpose:** set `max_connections = 2`, hit an endpoint that holds a connection for ~200 ms with ~50 concurrent clients, and record latency, status codes and what the `/metrics` pool gauge from
      [0.5](00-foundations.md#05-basic-observability) shows
- [ ] Make `acquire_timeout` expiry return **503** with `Retry-After` (not a generic 500), and log it at a level that doesn't flood
- [ ] Add load shedding in front of the handlers: `ConcurrencyLimitLayer` (or a semaphore) plus `load_shed`, so excess requests get
      an immediate **503** instead of queueing; choose the limit from your pool size and test it
- [ ] Re-run the pool-of-2 test with shedding on and compare: tail latency, error rate, and whether the service recovers when the load stops
- [ ] Check that health endpoints and `/metrics` are **not** shed or starved when the app is overloaded

**Hints:**
- `ConcurrencyLimit` makes callers wait in `poll_ready` (backpressure); `LoadShed` turns "not ready" into an immediate error. You need both ideas — be sure you know which one a request hits.
- `load_shed` returns an error, not a response: it needs a `HandleErrorLayer` (or equivalent) to become a 503.
- A request that waits 3 s for a connection has already used 3 s of its 30 s budget. Think about total timeouts: client, `TimeoutLayer`, `acquire_timeout`, `statement_timeout` ([1.1](01-domain-depth.md#11-organizations--unit-of-work)).

**Done when:**
- With a pool of 2 and 50 clients, you can show what happens without shedding (latency climbs, then timeouts) and with it (fast 503s, steady latency for the rest).
- A pool-exhaustion error is a 503 with `Retry-After`, covered by a test.
- `/health` still answers quickly during the overload test.

**Self-check:**
- Why can a bigger pool make the whole system slower?
- What is backpressure, and why is "just queue it" a bad answer under sustained overload?
- Who should retry a 503, and what stops all clients from retrying at once (see jitter in [3.2](03-background-jobs.md#32-retries--failures))?

**Stretch (optional):** adaptive concurrency limits (e.g. a gradient/AIMD limiter) instead of a fixed number.

---

### Break it on purpose

Do each experiment on a copy of the stack, not production. For each one, write down what the logs, the HTTP responses
and `/health/ready` actually showed — and whether that matched what you expected.

- **Stop Redis** while the app is under load: which requests fail, which degrade, and does `/health/ready` say so?
- **Make a query suddenly do a sequential scan:** drop the index you added in 4.2 (or the GIN index from 4.4) at seeded volume. How does p99 change, what does `EXPLAIN` show, and would your metrics have told you before a user did?

### Questions to answer for yourself

- What was the actual bottleneck — database, CPU (argon2?), or network? (Show the flamegraph or the metric that proves it.)
- What happens to a request when the pool is empty — and what *should* happen?
- What is the cost of a stale cache entry for each thing you cache?
- Why does real-time need pub/sub once you run more than one instance?
- **Cache placement:** a `Cache` port called directly by services, or a decorator adapter such as
  `CachedMembershipRepository<R>` that wraps the real repository and implements the same port?
  Which keeps the domain cleaner, which makes invalidation easier, which is easier to test?
  Prototype both, then pick one in an ADR.
