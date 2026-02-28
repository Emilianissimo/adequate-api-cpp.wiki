# Project Layout

This page describes the structural organization of AdequateAPI.

The framework follows a layered architecture with explicit separation of concerns.
There are no implicit framework-owned business layers.

---

## High-Level Structure

Typical repository layout:

```
AdequateAPI/
├── src/
│   ├── core/
│   ├── controllers/
│   ├── services/
│   ├── repositories/
│   ├── routes/
│   ├── di/
│   ├── filters/
│   ├── entities/
│   ├── serializers/
│   ├── helpers/
│   ├── middlewares/
│   └── main.cpp
│
├── test_media/ # duplicates into nginx to store static data
│
├── media/ # duplicates into nginx to store static data
│
├── public/ # duplicates into nginx to store static data
│
├── tests/
│
├── docker/
│
├── CMakeLists.txt
└── docker-compose.yaml
└── docker-compose.e2e.yaml
```

---

## src/core

Contains foundational framework components.

Examples:

- HTTP server bootstrap
- Application container
- Dependency Injection container
- Async offload utilities
- Configuration loader
- Logging system
- Database connection pool

This layer must not depend on business logic.

---

## src/controllers

Controllers are entry points for HTTP requests.

Responsibilities:

- Parse request
- Validate input
- Call service layer
- Return response

Controllers must not:

- Contain database logic
- Perform heavy CPU work directly
- Contain business rules

Controllers orchestrate — they do not decide.

---

## src/services

Services contain business logic.

Responsibilities:

- Domain rules
- Transaction orchestration
- Coordination between repositories
- CPU-heavy operations (with explicit offload)

Services must remain framework-agnostic as much as possible.

---

## src/repositories

Repositories are responsible for data access.

Responsibilities:

- SQL queries
- Mapping rows to entities
- Transaction boundaries (if required)

Repositories must not:

- Contain business rules
- Perform validation logic

They are data access abstractions only.

---

## Routing Layer

The router maps:

HTTP Method + Path → Controller method

Example:

```
GET /users/:id → UsersController::getById
```

Routing is explicit.
No reflection-based magic.

---

## Dependency Injection

AdequateAPI uses structured dependency injection.

- Services are registered explicitly.
- Lifetimes are controlled manually.
- No global singletons unless explicitly declared.

This prevents hidden ownership issues and makes testability predictable.

---

## Threading Model Across Layers

- Controllers execute on IO executor.
- Services execute on IO executor unless explicitly offloaded.
- Repositories execute asynchronously via PostgreSQL integration.
- CPU-bound operations must use blockingPool_.

No implicit thread migration occurs.

---

## Tests Directory

Contains:

- E2E tests (Docker stack)

Testing environment mirrors production layout.

---

## Docker Directory

Contains:

- Application Dockerfile
- Nginx configuration
- Test environment configuration

Docker is considered first-class infrastructure, not an afterthought.