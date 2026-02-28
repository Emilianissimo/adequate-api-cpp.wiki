# Async & Offloading Model

This page describes the execution semantics of AdequateAPI.

Understanding this model is critical.  
Performance characteristics are a direct consequence of these rules.

---

## Core Principle

Async does NOT make a single request faster.

Async makes waiting cheaper and increases throughput under load.

If a request is CPU-bound, async alone will not help.  
CPU-bound work must be explicitly offloaded.

---

## Execution Domains

AdequateAPI separates execution into two domains:

1. IO-bound domain (Asio event loop)
2. CPU-bound domain (dedicated thread_pool)

These domains are intentionally explicit.

---

## IO Domain

Runs on Boost.Asio executor.

Responsible for:

- HTTP read/write
- Routing
- Controller execution
- Service orchestration
- Async database calls

Rules:

- Never block
- Never perform heavy computation
- Never call synchronous DB drivers
- Never sleep

Violation of these rules degrades the entire server.

---

## CPU Domain

Runs on a dedicated blocking thread_pool.

Used for:

- Password hashing (Argon2 / BCrypt)
- Cryptographic operations
- Heavy parsing
- Compression
- Any deterministic CPU-heavy task

CPU tasks must be explicitly offloaded.

---

## Offload Utility

Offloading is done through a structured helper:

async_offload(executor, lambda)

Characteristics:

- Captures are explicit
- Lifetime is controlled
- Result is awaited via coroutine
- No implicit thread hopping
- No hidden global pool

---

## Typical Flow

Controller  
↓  
Service  
↓  
[Optional async_offload]  
↓  
Repository  
↓  
Database  

IO work stays in IO domain.  
CPU work moves to CPU domain temporarily.

---

## Cancellation Semantics

Offloading follows best-effort cancellation before execution.

Once CPU task starts running:

- It cannot be forcefully interrupted.
- It will complete normally.
- Result will be returned unless request context is destroyed.

Design tradeoff: predictability over unsafe interruption.

---

## Memory & Lifetime Rules

- Never capture raw pointers in offload lambdas.
- Prefer value or shared_ptr captures.
- Coroutine frame owns state.
- Offloaded lambda must not reference destroyed stack variables.

Violating these rules results in undefined behavior.

---

## Anti-Patterns

- Blocking inside coroutine without offload
- Using std::async instead of framework utility
- Creating ad-hoc thread pools inside services
- Performing CPU-heavy work inside Repository

Thread model must remain centralized.

---

## Performance Implications

Under load:

- IO tasks remain responsive
- CPU tasks scale based on thread_pool size
- Throughput increases with concurrency
- Latency remains stable for IO-bound endpoints

Improper blocking collapses the model.

---

## Design Philosophy

The framework does not try to hide concurrency.

You are expected to understand:

- Where your code runs
- Why it runs there
- What it costs

This is intentional.

---

Next: Database Layer →
