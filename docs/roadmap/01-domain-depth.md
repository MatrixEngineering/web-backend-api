# Phase 1 — Domain depth

**Goal:** move from a single `users` CRUD to several aggregates with real business rules.

**You will learn:** modelling aggregates, per-resource authorization, transactions across
repositories, tenant isolation, concurrency control.

---

## 1.1 Organizations + unit of work

"Create organization" must also create the owner membership — **atomically, from day one**.
So the transaction design comes first, not as a later fix.

**Why it matters:** as soon as one use case writes two tables, a crash or error between the writes
leaves the database in a state your domain rules say is impossible (an org with no owner).

**Read first:**
- Martin Fowler, *Patterns of Enterprise Application Architecture* — "Unit of Work"
- sqlx docs — `Transaction`, `Acquire`, and how `&mut *tx` is used as an executor
- *Designing Data-Intensive Applications* (1st ed.) — Chapter 7, "Transactions" (the atomicity part)
- Tokio docs — `tokio::select!`, the "Cancellation safety" section (a dropped future simply stops at its last `.await`)
- PostgreSQL docs — `statement_timeout` and `idle_in_transaction_session_timeout`

**Tasks:**
- [ ] Migrations: `organizations` (`id`, `name`, `slug` unique, `created_at`, `updated_at`) and
      `memberships` (`user_id`, `organization_id`, `role` = owner/admin/member, PK on both ids)
- [ ] `domain/organizations/` — `model.rs`, `errors.rs`, `port.rs` (`OrganizationRepository`), `service.rs`
- [ ] Introduce an **`Actor`** (the authenticated caller: user id + global role) in `domain`, and pass it
      explicitly into service methods — `create_organization(actor, ...)` makes the caller the owner
- [ ] Design a **transaction port** in `domain`. Requirement: *any* port must be able to take part in the
      same transaction — not only repositories. Phase 3 reuses this exact port to write **outbox events**
      ([3.3](03-background-jobs.md#33-outbox-pattern)) and **enqueue jobs** ([3.1](03-background-jobs.md#31-postgres-job-queue))
      in the same transaction as the domain change, so design for that now
- [ ] Implement the adapter in `infra` with `sqlx::Transaction`
- [ ] Use it for "create org + owner membership"
- [ ] `infra/repositories/organization_repository.rs` — `PgOrganizationRepository`
- [ ] Endpoints: `POST /api/v1/organizations`, `GET /api/v1/organizations/{id}`, `GET /api/v1/organizations` (cursor paginated)
- [ ] Set a Postgres `statement_timeout` (per connection via the pool's `after_connect`, or per transaction with `SET LOCAL`),
      and review the pool's `acquire_timeout` (today `Duration::from_secs(3)` in `infra/database/postgres.rs`): what status
      does a caller see when the pool is exhausted, and is that the right one? (Revisited in [4.7](04-performance.md#47-connection-pools--backpressure))
- [ ] Answer by experiment: **what happens to an open transaction when the request future is dropped by
      `TimeoutLayer`?** Write a test that starts "create org + owner", stalls inside the transaction (e.g. `pg_sleep`),
      lets the timeout fire, and then asserts: no organization row, the connection went back to the pool, and
      `pg_stat_activity` shows no session stuck `idle in transaction`
- [ ] **Write an ADR:** unit of work design (which shape you chose and why)

**Hints:**
- Two common shapes — prototype both on paper before writing code:
  - a unit of work you `begin()`, that hands out transaction-scoped ports and is then committed:
    ```rust
    #[async_trait]
    trait UnitOfWork: Send {
        fn organizations(&mut self) -> &mut dyn OrganizationRepository; /* ... */
        async fn commit(self: Box<Self>) -> Result<..>;
    }
    ```
    `commit` takes `self: Box<Self>` because a method that takes `self` **by value** can't be called through
    `dyn UnitOfWork` (the compiler doesn't know the size of the type behind the trait object). Boxing the receiver
    makes it callable on a `Box<dyn UnitOfWork>`. (`#[async_trait]` is needed as well: native `async fn` in traits isn't usable as `dyn` yet — the repo already uses it.)
  - a closure-based `transaction(|tx| async { ... })` where the closure receives the transaction-scoped ports.
- Ask: what happens if the caller forgets to commit? If they return early with `?`?
- **Expect compiler fights.** Object safety (what a trait needs to be usable as `dyn Trait`) and lifetimes around
  `&mut Transaction` are part of the exercise: handing out `&mut dyn OrganizationRepository` that borrows from the unit of work,
  holding a `Transaction<'static, Postgres>` vs. a borrowed one, and `Send` bounds across `.await` will each produce errors you
  have to understand rather than silence. Budget time for it and write down what each error taught you in the ADR.
- Keep `sqlx::Transaction` out of `domain` — the domain should only see your own trait.
- `TimeoutLayer` is currently a hard-coded 30 s. To test the drop, make the timeout configurable, or wrap the service call in
  `tokio::time::timeout` inside the test. Either way the effect on the future is the same: it is dropped at its current `.await`.

**Done when:**
- Integration tests cover create / get / list, and a duplicate slug returns 409.
- A test forces the membership insert to fail → **no** organization row exists afterwards.
- `domain` still has no `sqlx` dependency (`cargo tree -p domain`).
- The cancellation test passes and its result (what sqlx does with the dropped transaction) is written in the ADR.
- A statement that runs longer than `statement_timeout` fails with a clear error instead of holding a connection.

**Self-check:**
- What does "atomic" mean in ACID, and what does it *not* guarantee?
- Why can't each repository just open its own transaction?
- How would your design let a future `OutboxPort` join the same transaction without changing the domain service's signature much?
- Is your unit of work cancellation-safe? What state can the database and the pool be left in if the future is dropped at each `.await`?
- Why does `statement_timeout` not replace the HTTP timeout, and the other way round?

**Stretch (optional):** make the transaction port usable from tests with an in-memory fake that also supports rollback.

## 1.2 Memberships & RBAC

**Why it matters:** "is logged in" is not authorization. Real products need "can *this* user do
*this* action on *this* resource" — and getting it wrong is the #1 API security risk.

**Read first:**
- OWASP — Authorization Cheat Sheet
- OWASP API Security Top 10 (2023) — API1 "Broken Object Level Authorization" and API5 "Broken Function Level Authorization"

**Tasks:**
- [ ] Domain rule: only `owner`/`admin` can invite or remove members; an org must always keep ≥ 1 owner
- [ ] Permission checks live in the **domain service**, using the `Actor` from 1.1 — not in handlers.
      (Today the global admin check is the `RequireAdmin` extractor in `api`; per-org roles can't work that way.)
- [ ] The handler builds the `Actor` from `AuthUser` and passes it down; the service loads the membership and decides
- [ ] Endpoints: invite member, change role, remove member, list members
- [ ] `GET /api/v1/organizations` returns only orgs the caller belongs to

**Hints:**
- A small `Permission`/`Action` enum plus one function "can role X do action Y" keeps rules in one place and easy to unit test.
- Decide what a non-member sees for an org: 403 or 404? (1.3 forces the answer.)

**Done when:**
- Member tries an admin action → 403.
- Removing or demoting the last owner → 409.
- Unit tests for the permission function run without a database.

**Self-check:**
- Why put authorization in the domain instead of middleware?
- What's the difference between RBAC and ABAC? Which one is "owner can do X but only on their own tasks"?
- How does passing `Actor` explicitly make services easier to test?

**Stretch (optional):** add an audit log entry (who did what to whom) for every membership change.

## 1.3 Projects & tasks

**Why it matters:** this is where business rules get interesting — state machines, cross-aggregate
rules, and tenant isolation. Multi-tenant data leaks are among the most damaging real-world bugs.

**Read first:**
- Vaughn Vernon — "Effective Aggregate Design" (essay series)
- OWASP — Insecure Direct Object Reference Prevention Cheat Sheet

**Tasks:**
- [ ] Migrations: `projects` (belongs to org), `tasks` (belongs to project; `title`, `description`,
      `status`, `assignee_id` nullable, `due_date` nullable)
- [ ] Task status as a domain enum: `Todo → InProgress → Done`, plus `Cancelled`
- [ ] Domain rule: invalid transitions return an error (e.g. `Cancelled → Done`)
- [ ] Domain rule: assignee must be a member of the task's organization
- [ ] Endpoints: CRUD for projects and tasks, `PATCH /api/v1/tasks/{id}/status`
- [ ] List tasks with filters (status, assignee) + cursor pagination (reuse `infra/pagination.rs`)
- [ ] **Tenant isolation tests:** user in org A requests org B's project or task **by its ID** → **404**
      (not 403, not 200). Cover get, update, delete, status change, and list filters
- [ ] **Domain rule: removing a member who has assigned tasks.** You decide (block, unassign, reassign to
      someone…) and implement it in the membership service from 1.2
- [ ] **Write an ADR:** the member-removal rule
- [ ] **Write an ADR:** aggregate boundaries (is `Task` its own aggregate or part of `Project`?)

**Hints:**
- Scope every query by organization (`WHERE ... AND organization_id = $n`), so "not yours" and "doesn't exist" are the same result.
- A test helper like "create two orgs with one user each" makes the isolation tests short — you'll reuse it all year.

**Done when:**
- Unit tests for the state machine in `domain` (no database).
- All tenant isolation tests pass and return 404.
- The member-removal rule has a test for each case your ADR describes.

**Self-check:**
- Why 404 and not 403 for another tenant's resource?
- What is an IDOR? How would random UUIDs alone *not* protect you?
- What makes something an aggregate root?

**Stretch (optional):** try Postgres Row Level Security as a second line of defence and note in an ADR whether you'd keep it.

## 1.4 Optimistic locking

**Why it matters:** two people edit the same task; without concurrency control, the last write
silently wins and the first person's change is lost.

**Read first:**
- PostgreSQL docs — "Explicit Locking" and "Transaction Isolation"
- Martin Fowler, *PoEAA* — "Optimistic Offline Lock" vs. "Pessimistic Offline Lock"
- RFC 9110 (HTTP Semantics) — `ETag`, `If-Match`, and status 412

**Tasks:**
- [ ] Add `version INT NOT NULL DEFAULT 0` to `tasks`
- [ ] Update query: `... WHERE id = $1 AND version = $2`, increment version
- [ ] Return a conflict when no row was updated
- [ ] Expose version via `ETag` header; require `If-Match` on `PATCH`
- [ ] **Write an ADR:** optimistic vs. pessimistic locking (and 409 vs. 412 for a version mismatch)

**Hints:** a missing row and a stale version both update zero rows — your code must tell them apart.

**Done when:**
- Two updates with the same version → the second one is rejected with the status your ADR chose.
- `PATCH` without `If-Match` is rejected (decide the status, test it).
- A stale update leaves the row unchanged.

**Self-check:**
- When would you choose `SELECT ... FOR UPDATE` instead?
- What's a "lost update" and which isolation levels prevent it in Postgres?
- Why is the ETag a good fit for the version number?

**Stretch (optional):** reproduce a lost update under `READ COMMITTED` with two `psql` sessions, then show `REPEATABLE READ` catching it.

---

### Break it on purpose

- **Use up the connection pool:** set `max_connections` very low, hold connections open in a few slow requests (or `pg_sleep` inside a transaction) and send more requests. What status and latency does the next caller get, and does `/health/ready` still pass?
- **Kill the process in the middle of creating an org** (`kill -9` while the transaction is open, e.g. after the org insert and before the membership insert). After restart, is there an org without an owner? Check with SQL, not with the API.

For each one, write down what the logs, the HTTP responses and the health checks actually showed — and whether that matched what you expected.

### Questions to answer for yourself

- Where does an authorization rule belong: handler, middleware, or domain service? Why?
- What is the boundary of an aggregate? Is `Task` its own aggregate or part of `Project`?
- Why not just `SELECT ... FOR UPDATE` instead of optimistic locking?
