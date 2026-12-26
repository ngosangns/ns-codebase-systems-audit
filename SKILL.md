---
name: ns-codebase-systems-audit
description: Review or audit a codebase for defects in concurrency, async programming, resilience, state modeling, and domain boundaries. Use for codebase reviews, quality audits, bug hunts, or PR/module reviews that ask about data races, race conditions, lost updates, write skew, dual writes, duplicate processing or side effects, partial updates, unbounded async tasks, cancellation or swallowed errors, retry/backoff/jitter, timeouts, idempotency, fallback, graceful degradation, rate limiting, circuit breakers, backpressure, boolean-flag state machines, invalid states, scattered business logic, domain invariants, or transaction boundaries.
---

# Codebase Systems Audit

Find correctness and reliability defects in five areas: concurrency, async programming, resilience, explicit state, and domain boundaries. Ground every finding in source code. A candidate without a concrete failure scenario and a file location is not a finding.

## Workflow

1. Confirm scope: repository, module, or diff. Read entry points, data model, background jobs, and config.
2. Map shared state and writes: what is shared between threads, workers, replicas, or requests; which store is the source of truth; which operations touch more than one store or emit side effects.
3. Walk the five checklists below. For each candidate, trace the actual code path and record:
   - Group and location (`file:line`)
   - Failure scenario (concrete interleaving, input, or crash point)
   - Impact (data corruption, duplicate charge, outage, stale state)
   - Smallest fix
4. Rank by user-visible impact. Report only candidates with evidence. Do not report generic best-practice advice without a reachable path.

## 1. Concurrency

### Signals

- Shared mutable state across requests, threads, tasks, workers, or replicas (maps, counters, caches, singletons).
- Read-modify-write in code or SQL: load, compute, save.
- Check-then-act: `if not exists` then insert; check balance then debit.
- Writes to more than one store or external service without a transaction, outbox, or dedupe.
- Queue consumers or jobs without dedupe keys or unique constraints.
- Multi-row or multi-step updates with no transaction or atomicity boundary.

### Check questions

- Who can run this concurrently? Threads, workers, replicas, retries, duplicate delivery.
- Is each invariant enforced by a database constraint, atomic operation, or lock, or only by application checks?
- What can change between the read and the write?
- Can two operations interleave and violate a domain invariant?
- Can retries duplicate the write or the side effect? Is each side effect at-most-once?

### Anti-patterns

- **Lost update**: read `balance`, subtract in memory, write it back; concurrent writes overwrite each other.
- **Write skew**: two transactions read overlapping data, each checks an invariant, both commit and break it (for example, two on-call admins both mark themselves off-duty).
- **Dual write**: update the database, then publish an event or update a cache; a crash between the two leaves them divergent.
- **Duplicate processing / side effects**: at-least-once consumer re-sends email or re-charges on redelivery.
- **Partial update**: write two tables or two records without a transaction; a failure leaves half the state.
- **Invariant by comment**: consistency relies on code comments, tests, or developer discipline instead of constraints.

### Fixes and recommendations

- Use atomic conditional writes or compare-and-swap:
  `UPDATE accounts SET balance = balance - :amt WHERE id = :id AND balance >= :amt` and check affected rows.
- Add unique constraints or an idempotency-keys table for dedupe. Make handlers idempotent or upserts.
- Use the transactional outbox pattern for database plus event/cache writes. Relay the outbox to the broker.
- Use a transaction, row lock, or serializable isolation for check-then-act invariants. Prefer a single-writer actor or per-aggregate queue when contention is high.
- Use a saga with compensation for cross-service writes. Never assume rollback across services.
- Enforce invariants at the lowest level: database unique, check, and foreign-key constraints in addition to domain validation.

### Example

```sql
-- Lost update
row = SELECT balance FROM accounts WHERE id = 1;
UPDATE accounts SET balance = 80 WHERE id = 1;  -- overwrites concurrent debit

-- Fix: atomic conditional update
UPDATE accounts SET balance = balance - 20
WHERE id = 1 AND balance >= 20;  -- affected_rows == 0 -> InsufficientFunds
```

## 2. Async programming

### Signals

- `create_task`, `spawn`, `go func`, `setTimeout`, or detached promises created in loops or handlers.
- Background tasks stored in local variables, lists without ownership, or not awaited.
- Shutdown paths that do not cancel or drain work.
- Blanket `catch (Exception)` / `except Exception` / `catch (e) {}` with missing or debug-level logging.
- Duplicate or ad-hoc logging at every layer.

### Check questions

- Is concurrency bounded by a semaphore, worker pool, or queue? What happens at 10x load?
- Who owns each task's lifetime and error? Does shutdown cancel and await it?
- On cancellation or timeout, are locks, files, connections, and partial writes released or rolled back?
- Do errors reach the caller, task retry, or dead-letter queue, or get logged and dropped?
- Is logging centralized at one boundary with context (operation, ids, attempt)?

### Anti-patterns

- **Unbounded concurrency**: one detached task per request or item with no cap; memory and downstream connections grow without limit.
- **Fire-and-forget**: `asyncio.create_task(work())` or `go work()` with no reference, no error handler, and no wait on shutdown.
- **Swallowed error**: catch everything, log at debug, return success. The caller and retry system never learn about the failure.
- **Cancellation ignored**: catch and ignore cancellation or timeout; continue work after the caller gave up; blocking calls inside async tasks block the event loop.
- **Awaited too late**: resource cleanup and error propagation happen outside the scope that created the work.

### Fixes and recommendations

- Use structured concurrency (`TaskGroup`, `errgroup`, `structuredClone`-style scopes, `Promise.all` with owned promises) and await all children before returning.
- Bound concurrency with a semaphore, bounded channel, or fixed worker pool. Put limits next to the dependency, not at call sites.
- Propagate cancellation (`AbortSignal`, `CancelledError`, context cancellation). Re-raise it. Use `finally` or `defer` for cleanup. Shield only deliberate commit steps.
- Catch at the boundary where recovery is possible; otherwise propagate. Log once, at the top boundary, with operation and identifiers.
- Put a timeout or deadline on every await of external work.

## 3. Resilience

### Signals

- HTTP, RPC, database, cache, and queue calls; retry loops; SDK defaults.
- Retries inside multiple layers (client, gateway, consumer, cron).
- External read-modify-write or event publishing inside retry scope.
- No timeout, no backoff, or retry of every error type.

### Check questions

- Does each call have a timeout or deadline?
- Does retry cover only transient errors (timeout, 429, 5xx, connection reset)? Does it respect `Retry-After`? Does it fail fast on 4xx validation or business errors?
- Is backoff exponential with jitter and a cap? Is max attempts set?
- Is the operation idempotent before retrying? Would a retried `POST` create duplicates?
- Are there fallbacks or degraded responses for non-critical dependencies?
- Is there ingress rate limiting, a circuit breaker, and bounded queues with backpressure?
- Can retries multiply across layers into a retry storm?

### Anti-patterns

- **No timeout**: a hung dependency blocks the caller, exhausts the pool, or leaks sockets.
- **Tight retry loop**: immediate or fixed-interval retries with no jitter, causing thundering herds.
- **Retry all errors**: retry on 400 or not-found, or retry non-idempotent create/payment calls.
- **Nested retries**: client retries times gateway retries times queue retries explode traffic.
- **No fallback or shedding**: optional dependency outage takes down the main path; unbounded queue grows until OOM instead of rejecting load.

### Fixes and recommendations

- Set per-attempt timeout and overall deadline. Use exponential backoff with full jitter:
  `sleep = random(0, min(cap, base * 2^attempt))`. Respect `Retry-After`. Cap attempts and total budget.
- Classify errors as transient or permanent; retry transient only. Fail fast on permanent errors.
- Require idempotency keys on mutating endpoints; use dedupe on consumers; make retries safe with upserts.
- Add fallback and graceful degradation for optional dependencies: cached or stale data, default response, reduced feature.
- Add a circuit breaker (failure threshold, open with timer, half-open probe) around flaky dependencies.
- Add ingress rate limiting (per key and per user), bounded queues, and explicit backpressure: reject with 429 or 503, shed load, cap consumer concurrency.

## 4. Explicit state machines

### Signals

- Multiple booleans, integers, or loose enums representing one lifecycle (`isPaid`, `isCancelled`, `status`, `retryCount`).
- State mutated in handlers, jobs, cron scripts, and repositories.
- Validation of legal transitions scattered across files or missing.
- Side effects triggered from many callers whenever a flag flips.

### Check questions

- What are the actual states and which combinations are invalid?
- Can an invalid state be constructed in the type or schema?
- Where is state mutated? Are transitions central, named, and guarded?
- Are side effects attached to transitions, or scattered and duplicated?
- Can you trace which transition moved an entity to its current state?

### Anti-patterns

- Five booleans create 32 combinations, of which only a few are valid.
- Guard checks scattered as `if (!cancelled && paid && !refunded)`.
- Any layer can set fields directly, including background jobs.
- Side effects run in multiple callers, so retries send duplicate emails or events.
- No observable history to explain how state changed.

### Fixes and recommendations

- Replace flags with one explicit state type (enum or sealed union). Move transition rules into one function or transition table that rejects invalid transitions.
- Mutate state only through transition methods. Persist with compare-and-swap: `UPDATE orders SET status = 'paid' WHERE id = ? AND status = 'pending'` and fail if no row updates.
- Emit side effects from the transition handler after commit, exactly once via outbox or dedupe.
- Keep a transition log when traceability is required.

### Example

States: `PENDING -> PAID -> SHIPPED -> DELIVERED`; `PENDING -> CANCELLED`; `PAID -> REFUNDED`. Any other transition returns a domain error. `DELIVERED` is terminal.

## 5. Business logic and domain boundaries

### Signals

- Calculations, validation, and invariants duplicated in UI, ViewModel, controller, application service, repository, and SQL.
- Rules in database triggers or stored procedures with hidden logic.
- Comments like "do not change this", or invariants stated only in comments.
- Transactions opened and committed in controllers, repositories, or background jobs; multiple repository calls per command with no shared transaction.
- Consistency depends on a user clicking two buttons in order.

### Check questions

- Where does each rule live, and is the same rule duplicated in another layer?
- Can another caller (API, job, script, admin tool) bypass the rule?
- Is each invariant enforced by code plus a database constraint, or only by a comment or an application check?
- What is the transaction boundary? Does one command map to one transaction?
- Can the final state become inconsistent when a step is skipped, retried, or not triggered by a UI action?

### Anti-patterns

- **Leaky logic**: pricing, permissions, and limits calculated in UI, repeated in endpoints, and again in SQL.
- **Invariant by hope**: `// total must not exceed limit` with no constraint or atomic check.
- **Fuzzy transaction boundary**: transaction per repository call, or side effect committed outside the transaction.
- **UI-driven consistency**: domain state only becomes consistent if the user clicks Save then Confirm.
- **Anemic domain**: entities are bags of fields; services mutate them from everywhere.

### Fixes and recommendations

- Move business rules into the domain model or application service. Keep controllers, UI, and repositories thin adapters.
- Enforce invariants in code as pure domain checks and in storage with constraints (check, unique, foreign key). Constraints are the last line of defense against bypass.
- Define one command = one transaction (unit of work). Commit the aggregate write and outbox row together, then publish outside the transaction.
- Model workflows as server-enforced state transitions. Clients send commands or intents, not intermediate flags.
- Deduplicate rules by keeping one implementation and calling it from all entry points.

## Review pass tips

- Search for shared caches, in-memory maps, and static state. Check every read-modify-write and check-then-act.
- Trace every multi-store write and every external side effect. Ask what happens on crash between steps and on retry.
- Search for task and goroutine creation, `setTimeout`, `Promise`, and detached callbacks. Check ownership and bounds.
- Search for retry loops, `catch` blocks, and HTTP client settings. Check timeout, backoff, error classification, and idempotency.
- Search for clusters of booleans and status enums. Check whether transitions are centralized and guarded.
- Search for business rules repeated across layers. Check transaction boundaries and database constraints.
- Verify each finding by tracing the concrete path. Mark assumptions explicitly when runtime behavior or configuration is not in source.
