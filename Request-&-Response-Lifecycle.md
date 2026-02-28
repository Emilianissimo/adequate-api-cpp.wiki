# Request & Response Lifecycle

This page describes the full lifecycle of an HTTP request inside AdequateAPI.

The purpose is to make runtime behavior explicit:
- where work happens
- what is awaited
- what must not block
- how errors propagate

---

## Overview

A typical request passes through the following stages:

1. Accept connection
2. Read HTTP request
3. Route resolution
4. Controller execution
5. Service orchestration
6. Repository / DB calls
7. Build HTTP response
8. Write HTTP response
9. Cleanup

---

## 1) Accept Connection

- TCP connection is accepted by the server listener.
- A session object is created to handle this connection.

Key rule:
- Connection acceptance must remain non-blocking.

---

## 2) Read HTTP Request

- Boost.Beast reads request bytes into a request object.
- Parsing happens in the IO domain.

Rules:
- No heavy parsing in this stage beyond HTTP parsing.
- Payload limits should be enforced early (e.g., by Nginx or server config).

---

## 3) Route Resolution

- Router matches (method + path) to a handler.
- Path parameters are extracted (if supported).

Rules:
- Routing must be deterministic and fast.
- Avoid dynamic reflection-based handler lookup.

---

## 4) Controller Execution

Controllers run in the IO domain.

Responsibilities:
- parse and validate input
- call service methods
- map service results to HTTP responses

Controllers must not:
- access DB directly
- perform CPU-heavy work without offload

---

## 5) Service Orchestration

Services run in the IO domain unless offloaded explicitly.

Responsibilities:
- business rules
- transactions (ownership)
- coordination across repositories
- optional CPU offload

If a service needs CPU-heavy work, it must explicitly offload to the CPU domain.

---

## 6) Repository and Database Calls

Repositories execute asynchronous DB operations.

Expected behavior:
- acquire connection from pool (awaitable)
- execute query (awaitable)
- map rows to entities
- return typed results

Rules:
- No synchronous DB calls on IO executor
- No connection-per-request creation

---

## 7) Build HTTP Response

The controller builds a response object.

Typical outputs:
- JSON responses
- error responses
- file responses (if supported)

Rules:
- serialization should be reasonably efficient
- extremely heavy serialization should be treated as CPU-bound and offloaded if necessary

---

## 8) Write HTTP Response

- Boost.Beast writes the response to the socket.
- Keep-alive behavior depends on request and server config.

Rules:
- writing must remain async
- no blocking flush logic

---

## 9) Cleanup

On completion:

- coroutine frame is destroyed
- temporary objects are released
- DB connections returned to pool
- request-scoped state destroyed

Rules:
- no background work should outlive request scope unless explicitly designed

---

## Error Propagation

Recommended principles:

- predictable mapping of errors to HTTP codes
- keep internal errors internal
- avoid leaking exception details to clients

Typical categories:

- validation errors (400)
- authentication/authorization errors (401/403)
- not found (404)
- conflict / constraint errors (409)
- unexpected internal errors (500)

(Exact mappings depend on your implementation.)

---

## Execution Model Reminder

- All stages above run on IO executor by default.
- Only explicitly offloaded work runs on CPU pool.
- Blocking anywhere in stages 1–8 affects server-wide responsiveness.

---
Next: Swagger documentaation →
