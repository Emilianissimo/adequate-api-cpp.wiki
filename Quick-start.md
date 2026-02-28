# Quickstart

This guide will get AdequateAPI running locally using Docker.

---

## 1. Requirements

- Docker
- Docker Compose
- GCC 14+ (if building locally)
- CMake 3.25+

---

## 2. Clone the Repository

```bash
git clone <your-repo-url>
cd AdequateAPI
```

---

## 3. Environment Configuration

Create a `.env` file (or use the provided template):

```
POSTGRES_HOST=db
POSTGRES_PORT=5432
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres
POSTGRES_DB=adequate_api
APP_PORT=8080
```

Adjust values as needed.

---

## 4. Start the Stack

```bash
docker compose up --build
```

This will start:

- Application container
- PostgreSQL
- Nginx (if configured)

Redis is not included yet (planned feature).

---

## 5. Verify Server Is Running

Health endpoint example:

```bash
curl http://localhost:8080/health
```

Expected response:

```
{"status":"ok"}
```

---

## 6. Minimal Controller Example

Example HealthController:

```cpp
net::awaitable<Response> HealthController::get()
{
    co_return Response::json({
        {"status", "ok"}
    });
}
```

Register route:

```cpp
router.get("/health", &HealthController::get);
```

---

## 7. Execution Model Reminder

- All IO runs on Boost.Asio event loop.
- CPU-bound tasks must be offloaded explicitly.
- No blocking in coroutine handlers.

Example CPU offload:

```cpp
auto result = co_await async_offload(
    blockingPool_.get_executor(),
    []() {
        return heavy_computation();
    }
);
```

---

## 8. Stop the Stack

```bash
docker compose down
```

---

Next: Project Layout →
