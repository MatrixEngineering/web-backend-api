# Learning Roadmap — 2027

Goal: grow this API into a small **multi-tenant task tracker** (organizations → projects → tasks),
using each feature to practice a real backend skill.

> **Assumption:** about **8–10 hours a week**, starting the first week of January 2027.
> With more or less time, stretch or squeeze the phase estimates below — the order stays the same.

## Ground rules

- Read [Phase 0 — How I work](00-foundations.md#03-how-i-work) and follow it for every task.
- One task (or a small group of tasks) per branch + PR. Write what you learned in the PR description.
- Write the integration test that describes the behaviour **before** the implementation.
- Keep the hexagonal rule: `domain` never depends on `sqlx`, `axum`, or any infra crate.
  Every new external thing (cache, email, queue) gets a **port** in `domain` and an **adapter** in `infra`.
- Design decisions get an ADR in [`docs/adr/`](../adr/README.md).
- `cargo fmt`, `cargo clippy --all-targets -- -D warnings`, and `cargo test --workspace` pass before merging (CI enforces it from Phase 0).
- **Write your self-check answers down.** When a section is done, answer its **Self-check** questions (and the
  phase's closing questions) in writing in `docs/journal/answers/phase-N.md` (`phase-0.md` … `phase-5.md`). An answer you
  only said out loud, or only thought, hasn't been tested — writing shows you where you're vague.
- **Get outside review at least once per phase:** a friend, the Rust community (forum, Discord, a Reddit code-review thread), or an
  AI review of the diff. Link it from the PR. Reviewing your own PRs is a good habit but isn't enough on its own — you share your own blind spots.
- **Redeploy at the end of every phase.** The walking skeleton from [0.4](00-foundations.md#04-deploy-a-walking-skeleton)
  stays alive all year; a phase isn't done until the new version is running there and `/health/ready` is green.

## Phases

| # | Phase | Main skills | Estimate | File |
|---|-------|-------------|----------|------|
| 0 | Foundations | CI and supply-chain checks, architecture rules, first deploy, basic observability, error format | 4 weeks | [00-foundations.md](00-foundations.md) |
| 1 | Domain depth | Aggregates, RBAC, unit of work (with timeouts and cancellation), tenant isolation, optimistic locking | 9 weeks | [01-domain-depth.md](01-domain-depth.md) |
| 2 | Real-world auth | Refresh tokens, sessions, one-time tokens, rate limiting (a hand-written tower middleware) | 6 weeks | [02-auth.md](02-auth.md) |
| 3 | Async & background work | Job queue, retries, idempotency keys, outbox pattern, webhooks | 9 weeks | [03-background-jobs.md](03-background-jobs.md) |
| 4 | Performance & scale | Query plans, CPU profiling, caching, search, load testing, pools and backpressure, real-time | 9 weeks | [04-performance.md](04-performance.md) |
| 5 | Operations | Tracing and SLOs, coverage, API contract, safe deploys and migrations | 6 weeks | [05-operations.md](05-operations.md) |

Plus 2 buffer weeks after Phase 1, 2 after Phase 3, a review week at the end of each quarter,
and 1 week of slack in December. Total: 52 weeks (4 + 9 + 6 + 9 + 9 + 6 = 43 phase weeks, 4 buffer, 4 review, 1 slack).

If you only do three things: **1.1 Organizations + unit of work**, **1.2 Memberships & RBAC**,
**3.1–3.3 Job queue + outbox**.

## 2027 schedule

| Month | Weeks | Plan |
|-------|-------|------|
| January | 1–4 | Phase 0: 0.1 CI, 0.2 Hexagonal clean-up, 0.3 How I work (weeks 1–2), 0.4 Walking-skeleton deploy, 0.5 Basic observability, 0.6 Error format (weeks 3–4) |
| February | 5–8 | Phase 1 starts: 1.1 Organizations + unit of work (with timeouts and cancellation), 1.2 Memberships & RBAC, 1.3 Projects & tasks begins |
| March | 9–13 | 1.3 finished, 1.4 Optimistic locking begins. **Q1 review** week 13 (pause Phase 1 for it) |
| April | 14–17 | 1.4 finished (Phase 1 done by week 14). **Buffer** weeks 15–16. Phase 2 starts week 17: 2.1 Refresh tokens |
| May | 18–22 | 2.2 Sessions, 2.3 Email verification, 2.4 Password reset, 2.5 Rate limiting with a hand-written tower layer (Phase 2 done by week 22) |
| June | 23–26 | Phase 3 starts: 3.1 Job queue, 3.2 Retries begins. **Q2 review** week 26 (pause Phase 3 for it) |
| July | 27–31 | 3.2 finished with 3.2a Idempotency keys, 3.3 Outbox, 3.4 Notifications, 3.5 Webhooks begins |
| August | 32–35 | 3.5 finished (Phase 3 done by week 32). **Buffer** weeks 33–34. Phase 4 starts week 35: 4.1 Baseline |
| September | 36–39 | 4.6 CPU profiling, 4.2 Query tuning. **Q3 review** week 39 (pause Phase 4 for it) |
| October | 40–43 | 4.3 Caching, 4.4 Search, 4.5 Real-time |
| November | 44–47 | 4.7 Connection pools & backpressure (Phase 4 done by week 44). Phase 5 starts week 45: 5.1 Observability, 5.2 Supply chain, 5.3 API contract, 5.4 Image & deploy hardening begins |
| December | 48–52 | 5.4 finished, 5.5 Zero-downtime (Phase 5 done by week 50). **Slack** week 51: polish the project README and architecture overview, final redeploy. **Q4 + year review** week 52 |

**Review weeks:** re-read your ADRs and PR "what I learned" notes, then re-read your written answers in
`docs/journal/answers/phase-N.md` for the phases you worked on this quarter. Pick a handful and **re-answer them from memory**,
in writing, before looking; compare, and correct the answers file where you were wrong. Then write a short retrospective in
`docs/journal/` (e.g. `docs/journal/2027-q1.md`): what went well, what was harder than expected, what to change next quarter.

## Cut list

Estimates will be wrong. **If a phase runs more than 50% over its estimate, drop its stretch goals first, then cut whole sections
in this order: 4.5, 4.4, 3.5, 5.5.** Cutting is fine; silently dragging a phase into the next one isn't. Write a line in the
retrospective saying what you cut and why. (The "three things" above are never on the list.)

## Monthly system design question

Once a month, take one design question, **on paper, before you build the related feature**, and write the answer
in `docs/journal/` (e.g. `docs/journal/design/2027-03.md`): requirements and numbers first, then components, data model, failure modes
and trade-offs. Time-box it to about 90 minutes. At the end of the month (or after the related section), compare your design with what
you actually built and note the differences.

| Month | Question | Closest sections |
|-------|----------|------------------|
| January | Design a CI pipeline for a monorepo | [0.1](00-foundations.md#01-ci-pipeline) |
| February | Design multi-tenant authorization | [1.2](01-domain-depth.md#12-memberships--rbac), [1.3](01-domain-depth.md#13-projects--tasks) |
| March | Design optimistic concurrency for a collaborative editor | [1.4](01-domain-depth.md#14-optimistic-locking) |
| April | Design a session / token system | [2.1](02-auth.md#21-refresh-tokens-with-rotation), [2.2](02-auth.md#22-logout--session-management) |
| May | Design a distributed rate limiter | [2.5](02-auth.md#25-rate-limiting), [4.3](04-performance.md#43-caching-with-redis) |
| June | Design a job queue | [3.1](03-background-jobs.md#31-postgres-job-queue), [3.2](03-background-jobs.md#32-retries--failures) |
| July | Design a webhook delivery system | [3.3](03-background-jobs.md#33-outbox-pattern), [3.5](03-background-jobs.md#35-outgoing-webhooks) |
| August | Design a cache for a read-heavy API | [4.3](04-performance.md#43-caching-with-redis) |
| September | Design live updates for 100k clients | [4.5](04-performance.md#45-real-time-updates) |
| October | Design an observability stack | [0.5](00-foundations.md#05-basic-observability), [5.1](05-operations.md#51-observability) |
| November | Design zero-downtime database migrations | [5.5](05-operations.md#55-zero-downtime-changes) |
| December | Design this whole app on a whiteboard, in 45 minutes | everything |

Because the schedule above slips as phases take longer, from about August on the question runs ahead of the work
by up to a month or two. That's intended: you design first, build later, and the comparison afterwards is where you learn most.

## Progress

| Phase | Target month | Status | Retrospective |
|-------|--------------|--------|---------------|
| 0 — Foundations | January | Not started | — |
| 1 — Domain depth | April | Not started | `docs/journal/2027-q1.md` |
| 2 — Real-world auth | May | Not started | `docs/journal/2027-q2.md` |
| 3 — Async & background work | August | Not started | `docs/journal/2027-q3.md` |
| 4 — Performance & scale | November | Not started | `docs/journal/2027-q4.md` |
| 5 — Operations | December | Not started | `docs/journal/2027-q4.md` |

(Turn each retrospective name into a link once the file exists.)

## Skills checklist

Tick a skill when you can explain it out loud *and* point to code in this repo that uses it.

- [ ] **SQL and query plans** — [1.3](01-domain-depth.md#13-projects--tasks), [4.1](04-performance.md#41-seed-data--baseline), [4.2](04-performance.md#42-query-tuning), [4.4](04-performance.md#44-full-text-search)
- [ ] **Transactions and isolation** — [1.1](01-domain-depth.md#11-organizations--unit-of-work), [1.4](01-domain-depth.md#14-optimistic-locking), [3.1](03-background-jobs.md#31-postgres-job-queue), [3.3](03-background-jobs.md#33-outbox-pattern)
- [ ] **Auth security** — [1.2](01-domain-depth.md#12-memberships--rbac), [1.3](01-domain-depth.md#13-projects--tasks) (tenant isolation), [2.1](02-auth.md#21-refresh-tokens-with-rotation)–[2.5](02-auth.md#25-rate-limiting), [3.5](03-background-jobs.md#35-outgoing-webhooks)
- [ ] **Async Rust and cancellation** — [1.1](01-domain-depth.md#11-organizations--unit-of-work) (dropped futures), [2.5](02-auth.md#25-rate-limiting) (`tower` `poll_ready`), [3.1](03-background-jobs.md#31-postgres-job-queue), [3.2](03-background-jobs.md#32-retries--failures), [4.5](04-performance.md#45-real-time-updates), [5.5](05-operations.md#55-zero-downtime-changes)
- [ ] **Testing strategy** — [0.3](00-foundations.md#03-how-i-work), [1.1](01-domain-depth.md#11-organizations--unit-of-work), [1.3](01-domain-depth.md#13-projects--tasks), [2.3](02-auth.md#23-email-verification), [3.5](03-background-jobs.md#35-outgoing-webhooks)
- [ ] **Resilience (timeouts, idempotency, backpressure)** — [1.1](01-domain-depth.md#11-organizations--unit-of-work), [3.2](03-background-jobs.md#32-retries--failures), [3.2a](03-background-jobs.md#32a-idempotency-keys-on-task-creation), [4.7](04-performance.md#47-connection-pools--backpressure)
- [ ] **CPU profiling** — [4.1](04-performance.md#41-seed-data--baseline), [4.6](04-performance.md#46-cpu-profiling)
- [ ] **Observability** — [0.5](00-foundations.md#05-basic-observability), [4.1](04-performance.md#41-seed-data--baseline), [5.1](05-operations.md#51-observability)
- [ ] **API design** — [0.6](00-foundations.md#06-error-format-decision) (error format), [1.4](01-domain-depth.md#14-optimistic-locking) (ETag / If-Match), [2.5](02-auth.md#25-rate-limiting) (429), [3.2a](03-background-jobs.md#32a-idempotency-keys-on-task-creation) (`Idempotency-Key`), [3.5](03-background-jobs.md#35-outgoing-webhooks), [5.3](05-operations.md#53-api-contract)
- [ ] **Deployment and CI** — [0.1](00-foundations.md#01-ci-pipeline), [0.4](00-foundations.md#04-deploy-a-walking-skeleton), [5.2](05-operations.md#52-supply-chain--coverage), [5.4](05-operations.md#54-image--deploy-hardening), [5.5](05-operations.md#55-zero-downtime-changes)
