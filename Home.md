# AdequateAPI

AdequateAPI is a coroutine-first C++20 web backend framework built on Boost.Asio and Boost.Beast.

It is designed for engineers who want full control over:

- execution model  
- memory behavior  
- thread usage  
- performance characteristics  
- system cost under load  

This framework favors determinism over magic.

---

## Philosophy

Modern backend systems fail not because they lack features, but because they lack clarity in execution.

AdequateAPI follows several strict principles:

- Explicit async model (no hidden thread pools)
- Clear separation of IO-bound and CPU-bound work
- Deterministic request lifecycle
- Minimal abstraction over Boost primitives
- Docker-first deployment model

If something blocks, it must be explicitly offloaded.  
If something allocates, you should understand why.

---

## Core Stack

- C++20 (coroutines)
- Boost.Asio (event loop, executors)
- Boost.Beast (HTTP)
- PostgreSQL (async integration via libpq)
- Structured Dependency Injection
- Docker / docker-compose environment

Redis support is planned but not currently implemented.

---

## Architecture Overview

Client  
↓  
HTTP (Beast)  
↓  
Router  
↓  
Controller  
↓  
Service  
↓  
Repository  
↓  
Database  

---

## Execution Model

- IO tasks run on the Asio event loop.
- CPU-heavy tasks (e.g., password hashing) must be explicitly offloaded to a dedicated thread_pool.
- No implicit concurrency layers.
- No hidden executors.

Async improves scalability, not single-request latency.

---

## Who Is This For?

This framework is suited for:

- Engineers building high-load backend systems
- Teams that care about cost efficiency
- Projects requiring strict control over performance behavior
- Systems where predictable execution matters

This is not designed for:

- Rapid MVP prototyping with minimal C++ knowledge
- Reflection-driven dynamic frameworks
- Runtime-heavy meta-programming environments

---

## Current Status

- HTTP layer: implemented
- Routing: implemented
- Controllers & Services: implemented
- PostgreSQL integration: implemented
- Structured async offloading: implemented
- E2E Docker testing: implemented
- Redis cache layer: planned
