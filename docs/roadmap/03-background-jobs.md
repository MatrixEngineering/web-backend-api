# Phase 3 — Async & background work

**Goal:** replace the example `schedule_job` in `main.rs` with reliable background processing.

**You will learn:** job queues, retries with backoff, consistency between the database and
side effects, idempotency.

---

## 3.1 Postgres job queue

**Why it matters:** sending email or calling webhooks inside a request makes the request slow and
fragile. A queue moves that work out of the request — and must never lose or double-run it.

**Read first:**
- *Zero to Production in Rust* — Chapter 11, "Fault-tolerant Workflows" (background workers, `SKIP LOCKED`)
- PostgreSQL docs — `SELECT` reference, "The Locking Clause" (`FOR UPDATE SKIP LOCKED`)
- Tokio docs — "Graceful Shutdown"; `tokio_util::sync::CancellationToken`

**Tasks:**
- [ ] Migration: `jobs` (`id`, `kind`, `payload JSONB`, `status`, `attempts`, `max_attempts`,
      `run_at`, `locked_at`, `last_error`, `created_at`)
- [ ] Port in `domain`: `JobQueue` (enqueue). It must be able to join the **same transaction** as a domain
      change via the transaction port from [1.1](01-domain-depth.md#11-organizations--unit-of-work)
- [ ] Worker logic lives in `infra` / a worker module; claims jobs with `SELECT ... FOR UPDATE SKIP LOCKED LIMIT n`
- [ ] Run N workers concurrently; stop cleanly using the existing `CancellationToken`
- [ ] **Write an ADR:** queue choice (Postgres table vs. Redis vs. a broker) for this project's scale

**Hints:**
- Decide whether a claimed job's row lock is held while the job runs, or whether you mark it `running` and commit. Each has a failure mode.
- Give each job run its own span (`job_id`, `kind`, `attempt`) like the request span from
  [0.5](00-foundations.md#05-basic-observability), so worker logs are as searchable as request logs.
  Queue-depth and failed-job metrics come later, in [5.1](05-operations.md#51-observability).

**Done when:**
- A test with two workers and many jobs shows no job processed twice and none skipped.
- Enqueue inside a transaction that rolls back → no job row.
- On shutdown, in-flight jobs finish (or are safely released) before the process exits.

**Self-check:**
- Why `SKIP LOCKED` instead of plain `FOR UPDATE`?
- What happens to a job if the worker process is killed mid-run?

**Stretch (optional):** use `LISTEN/NOTIFY` to wake workers instead of polling.

## 3.2 Retries & failures

**Why it matters:** external services fail. Retrying immediately and forever turns a short outage into
a self-inflicted one.

**Read first:**
- AWS Architecture Blog — "Exponential Backoff And Jitter"
- Google SRE book — "Addressing Cascading Failures"

**Tasks:**
- [ ] On failure: increment `attempts`, set `run_at = now() + backoff` (exponential + jitter)
- [ ] After `max_attempts`: mark as `dead` and keep `last_error`
- [ ] Recover jobs stuck in `running` (e.g. worker crashed) after a timeout
- [ ] Separate retryable from non-retryable errors (a 400 from a webhook receiver shouldn't be retried 10 times)

**Hints:** make the clock injectable so tests don't sleep.

**Done when:**
- A job that fails twice then succeeds ends in `done` with `attempts = 3`.
- A job that always fails ends in `dead` after `max_attempts`, with `last_error` set.
- A job left `running` past the timeout is picked up again.

**Self-check:**
- Why add jitter to backoff?
- Your system is "at-least-once". What does every job handler need to be, and why?
  (The same problem exists at the HTTP edge: a client that times out will retry a `POST`. See
  [3.2a Idempotency keys](#32a-idempotency-keys-on-task-creation).)

**Stretch (optional):** an admin endpoint to list and replay dead jobs.

### 3.2a Idempotency keys on task creation

Part of 3.2: a client that gets a timeout on `POST` can't know if the task was created. Retrying blindly
creates a duplicate; not retrying may lose the request. An `Idempotency-Key` header makes the retry safe.

**Why it matters:** retries are only safe for operations that are idempotent. `PUT` and `DELETE` are by
definition; `POST` is not, unless you make it so. Payment and ordering APIs all do this.

**Read first:**
- IETF draft — "The Idempotency-Key HTTP Header Field"
- Stripe engineering blog — "Designing robust and predictable APIs with idempotency"

**Tasks:**
- [ ] Migration: `idempotency_keys` (`user_id`, `key`, `request_hash`, `response_status`, `response_body`, `created_at`),
      unique on (`user_id`, `key`)
- [ ] Accept an `Idempotency-Key` header on `POST /api/v1/.../tasks` (the task-creation endpoint from
      [1.3](01-domain-depth.md#13-projects--tasks)). Store the key, a hash of the request (method + path + body) and the response
- [ ] Same key + same body → return the **saved response** (same status and body), create nothing new
- [ ] Same key + different body → **422**
- [ ] Two identical requests at the same moment must not both run: decide what the second one gets (wait, or 409) and test it
- [ ] Save the key and create the task in the **same transaction** (the unit of work from [1.1](01-domain-depth.md#11-organizations--unit-of-work))
- [ ] Expire old keys (e.g. after 24 h) with a cleanup job on the queue from 3.1

**Hints:**
- Insert the key row first (`INSERT ... ON CONFLICT DO NOTHING`) and look at how many rows you got: the database does the race-proofing for you.
- Don't save 5xx responses as the answer — the client should be able to retry those for real. Decide what you do with 4xx and write it down.
- Scope the key by user (or org); two users sending the same key string must not collide or see each other's responses.

**Done when:**
- Posting the same body twice with one key creates one task and returns an identical response both times.
- The same key with a different body returns 422 and creates nothing.
- Firing 10 concurrent requests with one key creates exactly one task.
- A key used by user A has no effect on user B.

**Self-check:**
- Why must the key and the task be written in the same transaction? What breaks if they aren't?
- Which part of an idempotency system has to be "exactly once", and how does the unique constraint give you that?
- How long should keys live, and what does a client see after they expire?

**Stretch (optional):** support the header on `POST` for projects and organizations through a reusable extractor or layer.

## 3.3 Outbox pattern

Problem: "save task, then send notification" — if the app crashes between the two, the
notification is lost (or sent for data that was rolled back).

**Why it matters:** this "dual write" problem shows up everywhere a database change must trigger
something outside the database.

**Read first:**
- Chris Richardson, microservices.io — "Pattern: Transactional outbox"
- *Designing Data-Intensive Applications* (1st ed.) — Chapter 11, "Stream Processing" (change data capture, event logs)

**Tasks:**
- [ ] Migration: `outbox_events` (`id`, `aggregate_type`, `aggregate_id`, `event_type`, `payload`, `created_at`, `published_at`)
- [ ] An outbox port that takes part in the **same transaction** as the domain change, using the transaction port
      from [1.1](01-domain-depth.md#11-organizations--unit-of-work) unchanged (if you have to change it, update its ADR)
- [ ] A relay reads unpublished events and turns them into jobs (3.1)
- [ ] Emit events: `TaskCreated`, `TaskStatusChanged`, `MemberInvited`

**Hints:** where are events created — in the domain service, or does the aggregate record them and the service saves them?

**Done when:**
- Rollback of the domain change → no outbox event.
- Every committed change has exactly one outbox event; the relay publishes each one at least once.

**Self-check:**
- Why not just publish to the queue after committing?
- How does the outbox relate to change data capture?

**Stretch (optional):** add ordering guarantees per aggregate and test them.

## 3.4 Notifications

**Why it matters:** this is where the outbox, the queue, and the `EmailSender` port finally connect end to end.

**Read first:** *Zero to Production in Rust* — Chapter 9, "Naive Newsletter Delivery" (and why it's naive)

**Tasks:**
- [ ] Job handler: send email (via the `EmailSender` port from [2.3](02-auth.md#23-email-verification)) when a task is assigned
- [ ] Use the job queue for the 2.3 verification and 2.4 reset emails instead of sending inline

**Hints:** what's in the payload — the email content, or just the ids needed to build it at send time?

**Done when:** assigning a task results in exactly one email in the fake `EmailSender`, even if the job is retried after a crash between "sent" and "marked done" (decide how — this is the idempotency question).

**Self-check:** how do you make "send an email" idempotent when the email provider isn't?

**Stretch (optional):** batch notifications (one digest email per user per N minutes).

## 3.5 Outgoing webhooks

**Why it matters:** webhooks are how other systems integrate with yours; receivers need to trust and de-duplicate them.

**Read first:**
- RFC 2104 — HMAC
- The "Standard Webhooks" specification (signature and header conventions)

**Tasks:**
- [ ] Orgs can register a webhook URL + secret for selected event types
- [ ] Sign each delivery with HMAC-SHA256 in a header; include a timestamp
- [ ] Include an idempotency key (event id) so receivers can de-duplicate
- [ ] Retry failed deliveries via the job queue; log each attempt in `webhook_deliveries`
- [ ] Block requests to private/internal addresses (SSRF)

**Hints:** test against a local fake HTTP server (e.g. `wiremock`).

**Done when:** a receiver can verify the signature with the secret; a failing receiver gets retried with backoff; every attempt is recorded; a webhook URL pointing at `localhost` is rejected.

**Self-check:**
- Why include a timestamp in the signed content?
- What is SSRF and why are webhooks a classic way in?

**Stretch (optional):** secret rotation with two valid secrets during the overlap.

---

### Break it on purpose

- **`kill -9` a worker in the middle of a job.** What state is the job row left in, how long until it runs again ([3.2](#32-retries--failures)), and did the side effect (email, webhook) happen once, twice or never?
- **A webhook receiver that hangs for 60 s** (a local server that accepts the connection and never answers). Does the delivery have a timeout, do other jobs keep flowing, and what does the delivery log record?

For each one, write down what the logs, the HTTP responses and the health checks actually showed — and whether that matched what you expected.

### Questions to answer for yourself

- Why `SKIP LOCKED` instead of plain `FOR UPDATE`?
- Your system is "at-least-once". What does every job handler need to be, and why?
- When would you switch from a Postgres queue to Redis / RabbitMQ / Kafka?
