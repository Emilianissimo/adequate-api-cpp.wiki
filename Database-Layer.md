# Database Layer

This page describes how AdequateAPI interacts with PostgreSQL.

The database layer is designed to be:

- asynchronous (coroutine-driven)
- explicit in ownership and lifetimes
- predictable under load

Redis is not part of the stack yet (planned feature).

---

## Goals

- Avoid blocking IO threads
- Provide stable pooling behavior
- Make transaction scopes explicit
- Keep SQL close to repository code (no hidden ORM magic)

---

## Components

Typical database module includes:

- Connection configuration
- Connection pool
- Connection wrapper
- Transaction wrapper (optional, but recommended)
- Query execution utilities
- Row-to-entity mapping helpers

(Names may vary based on your implementation.)

---

## Connection Pool

The pool is responsible for:

- maintaining a bounded set of PostgreSQL connections
- lending a connection to a coroutine
- returning it back to the pool
- enforcing maximum concurrency at DB level

Key expectations:

- pool size is configured explicitly
- borrowing a connection is awaitable
- pool must not leak connections on exceptions

---

## Async Behavior

Database operations must be coroutine-based.

Rules:

- acquiring a connection is awaitable
- executing a query is awaitable
- waiting for server responses must not block IO executor

If any DB operation blocks the event loop, the framework loses its scaling properties.

---

## Repository Contract

Repositories should expose coroutine-based methods such as:

- find by id
- find by filters
- insert
- update
- delete

Repositories:

- receive a pool reference (or DB service wrapper)
- do SQL execution
- map results to domain entities
- return typed results

Repositories do not decide business rules.

---

## Transaction Strategy

Transactions should be owned by the Service layer.

Recommended contract:

- Service starts transaction
- Service passes transaction context to repositories
- Service commits or rolls back

Repositories should support both modes:

- direct execution (no explicit transaction)
- execution inside provided transaction context

This prevents hidden transaction nesting and makes error behavior predictable.

---

## Error Handling

Database errors should be handled consistently:

- Connection errors
- Query execution errors
- Constraint violations
- Not-found results (should not be treated as exceptions by default)

Recommended approach:

- return optional/expected-style results where appropriate
- use exceptions only for exceptional conditions (connectivity, invariants)

---

## Performance Notes

- Pool size controls DB-side concurrency.
- Bigger pool is not always faster.
- Keep queries simple and indexed.
- Avoid N+1 query patterns in services.

AdequateAPI gives you control — it does not save you from bad SQL.

---

## Anti-Patterns

- Creating a new DB connection per request
- Running synchronous libpq calls on IO executor
- Hiding transactions inside repositories
- Catching and swallowing DB exceptions silently

---

Next: Request & Response Lifecycle →
