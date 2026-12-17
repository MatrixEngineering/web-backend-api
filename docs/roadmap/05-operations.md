# Phase 5 — Operations

**Goal:** run the service like a production system: traceable end to end, well-checked, documented,
and deployed safely.

**You will learn:** distributed tracing and SLOs, coverage and supply-chain hygiene, API contracts,
lean images and safe migrations during deploys.

(Earlier phases already did the groundwork: the core CI pipeline, `cargo audit`/`cargo deny` and the OpenAPI
drift check are in [0.1](00-foundations.md#01-ci-pipeline), the first deploy is in
[0.4](00-foundations.md#04-deploy-a-walking-skeleton), basic metrics and span fields are in
[0.5](00-foundations.md#05-basic-observability), and the error format was decided in
[0.6](00-foundations.md#06-error-format-decision). This phase finishes and hardens them.)

---

## 5.1 Observability

**Already exists:** everything from [0.5](00-foundations.md#05-basic-observability) — span fields
(`request_id`, `user_id`, `org_id`), Prometheus metrics per route template, DB pool usage — plus `/health`
(liveness) and `/health/ready` (readiness, pings the DB through the `HealthIndicator` port).

**Remaining work:** distributed tracing, metrics for the background system, readiness that covers every
dependency, and (optionally) an SLO.

**Why it matters:** when something is slow in production, one request crosses the handler, the service,
SQL, Redis and a job queue. Logs and counters tell you *that* it is slow; a trace tells you *where*.

**Read first:**
- OpenTelemetry docs — "Traces" concepts; `tracing-opentelemetry` crate docs
- Google SRE book — "Service Level Objectives" (for the stretch goal)

**Tasks:**
- [ ] OpenTelemetry tracing: one trace across handler → service → repository → SQL
- [ ] Run Jaeger (or Grafana Tempo) in `docker-compose.yml` and look at a real trace
- [ ] Metrics for the background system from Phase 3: job queue depth, jobs by status, failed/dead jobs, outbox lag
- [ ] `/health/ready` also checks Redis (Phase 4) through the same port

**Hints:** a request that enqueues a job and the worker that runs it should be linkable — think about
what you'd put in the job payload to continue the trace.

**Done when:** you can open one slow request's trace and point at the slow span; a Prometheus scrape shows
queue depth and failed-job counts; stopping Redis makes `/health/ready` return 503.

**Self-check:**
- From a single trace, can you tell why one request was slow?
- Should a failing Redis make the whole service "not ready"? What does your answer depend on?

**Stretch (optional):** define one SLO (e.g. p99 latency of task list) and an alert on its burn rate.

## 5.2 Supply chain & coverage

**Already exists:** `cargo audit`, `cargo deny` and the OpenAPI drift check run in CI since
[0.1](00-foundations.md#01-ci-pipeline).

**Why it matters:** most of your binary is other people's code, and a green test suite says little about
which of your code the tests actually run.

**Read first:** the `cargo-llvm-cov` README; RustSec advisory database

**Tasks:**
- [ ] Code coverage report (`cargo llvm-cov`), published per PR
- [ ] Scheduled weekly `cargo audit` run, so new advisories are found even when nobody opens a PR
- [ ] Review the `cargo deny` config you wrote in 0.1: is it still strict enough with Phase 1–4 dependencies?

**Hints:** decide whether coverage is a number that must not drop, or just a report you read. Both are defensible; a hard gate on a number tends to produce bad tests.

**Done when:** a coverage report is published per PR; the weekly audit has run at least once by itself.

**Self-check:** what does coverage *not* tell you about test quality?

**Stretch (optional):** mutation testing (`cargo-mutants`) on the permission function from [1.2](01-domain-depth.md#12-memberships--rbac).

## 5.3 API contract

**Already exists:** OpenAPI via `utoipa` with Swagger UI at `/swagger-ui` (non-production only),
the `/api/v1` prefix, the error format chosen in [0.6](00-foundations.md#06-error-format-decision), and the CI check from
[0.1](00-foundations.md#01-ci-pipeline) that fails when the generated spec differs from the committed copy.

**Remaining work:** make sure every endpoint from Phases 1–4 is described correctly, and write down the versioning rules.

**Why it matters:** clients build against your contract, not your code. A silent change breaks them.

**Read first:**
- utoipa docs
- a short article or guide on API versioning and what counts as a breaking change (e.g. Stripe's or Google's API upgrade guides)

**Tasks:**
- [ ] Every Phase 1–4 endpoint is in the spec with request, response and error schemas (including `ETag`/`If-Match`, `Retry-After`, `Idempotency-Key`)
- [ ] Document the versioning rules: what counts as a breaking change, when `/api/v2` would appear
- [ ] Check that the error shape from 0.6 still matches what every endpoint actually returns

**Hints:** the drift check only proves the spec didn't change unexpectedly; it can't prove the spec is *true*.
Think about how you'd test that a response matches its documented schema.

**Done when:** the 0.1 check fails on an undocumented response change; the versioning rules are written down and linked from the README.

**Self-check:** which changes are breaking for a client — adding a field, adding an enum variant, making a field required?

**Stretch (optional):** generate a client from the spec and use it in one integration test.

## 5.4 Image & deploy hardening

**Already exists:** a multi-stage image, config from the environment and a separate migration step, all from
[0.4](00-foundations.md#04-deploy-a-walking-skeleton), and a deployed app you have redeployed at the end of every phase.

**Remaining work:** make the image lean and the deploy safe when more than one instance is involved.

**Why it matters:** migrating at startup is fine for one instance. With several instances starting at
once, or a migration that takes minutes, a naive deploy runs it twice or serves traffic against a half-migrated schema.

**Read first:**
- PostgreSQL docs — "Advisory Locks" (how `sqlx migrate` avoids two migrators at once)
- your host's docs on release commands / rolling deploys

**Tasks:**
- [ ] Shrink the image and record the size before and after (static linking, a smaller base, no build tools)
- [ ] Measure cold-start time (container start → first successful `/health/ready`) and reduce it
- [ ] Make the deploy run migrations **exactly once**, before the new version receives traffic (a release command, a k8s Job, or an init step)
- [ ] Try starting two migrators at the same time and observe what happens

**Hints:** the release profile in the root `Cargo.toml` optimises for size (`opt-level = "z"`). That is a
trade-off you decide with data in [4.6](04-performance.md#46-cpu-profiling) (there is an ADR for it) — apply the result to the image here.

**Done when:** a deploy runs migrations exactly once before the new version gets traffic, and image size and
cold-start numbers are recorded next to the 0.4 baseline.

**Self-check:** what happens if two instances run the same migration at the same time?

**Stretch (optional):** a deploy that rolls back automatically when the new version fails its readiness check.

## 5.5 Zero-downtime changes

**Why it matters:** during a deploy, the old and new versions run at the same time against the same database.

**Read first:**
- Martin Fowler bliki — "ParallelChange" (expand / contract)
- the `strong_migrations` README (a list of unsafe migration operations — the ideas apply to any stack)

**Tasks:**
- [ ] Practice an expand → migrate → contract migration (e.g. rename a column without downtime)
- [ ] Verify graceful shutdown drains in-flight requests and workers during a deploy
- [ ] Write a short runbook: how to roll back, how to replay dead jobs

**Hints:** run a load test during a deploy and count errors.

**Done when:** a column rename ships across three deploys with zero failed requests under load; the runbook exists in `docs/`.

**Self-check:**
- Which migrations are unsafe to run while the old version of the app is still serving traffic?
- Why can't you roll back a migration that dropped a column?

**Stretch (optional):** add a lock timeout to migrations so one can't block production writes.

---

### Break it on purpose

- **Deploy a migration that locks a table under load:** run a load test against the deployed app and ship a migration that takes an `ACCESS EXCLUSIVE` lock (e.g. `ALTER TABLE ... ADD COLUMN` with a volatile default, which rewrites the table, or `CREATE INDEX` without `CONCURRENTLY`). How many requests failed or stalled, what did readiness show, and which `lock_timeout` would have limited the damage?

For each one, write down what the logs, the HTTP responses and the health checks actually showed — and whether that matched what you expected.

### Questions to answer for yourself

- From a single trace, can you tell why one request was slow?
- What alert would wake you up at night, and which ones are just noise?
- Which migrations are unsafe to run while the old version of the app is still serving traffic?
