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
git clone https://github.com/Emilianissimo/adequate-api-cpp.git
cd AdequateAPI
```

---

## 3. Environment Configuration

Create a `.env` file (or use the provided template):

```
make set-env
```

Adjust values as needed.

---

## 4. Start the Stack

```bash
make build
make start
```

This will start:

- Application container
- PostgreSQL
- Nginx (if configured)
- Redis (there is no connectors yet)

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
net::awaitable<Outcome> HealthController::index(const Request& request) {
    JsonResult result{
        json{{"status","alive"}},
        http::status::ok,
        request.keep_alive()
    };
    co_return result;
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
make down
```

---

Next: Services/Repositories →
