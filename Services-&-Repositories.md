# Services & Repositories

This page describes the interaction model between Services and Repositories.

The goal is strict separation between:

- Business logic
- Data access logic
- Infrastructure concerns

No layer should leak responsibility into another.

---

## Layer Responsibilities

### Controller

- Accepts HTTP request
- Validates input
- Calls Service
- Returns Response

Controllers do not:
- Execute SQL
- Contain domain rules
- Perform CPU-heavy work directly

---

### Service

Services implement domain logic.

Responsibilities:

- Business rules
- Validation beyond simple input checks
- Orchestrating multiple repositories
- Managing transactions (if required)
- Explicit offloading of CPU-bound operations

Services must not:
- Construct raw SQL
- Depend on HTTP primitives
- Perform low-level DB mapping

Services operate on domain models.

---

### Repository

Repositories encapsulate database access.

Responsibilities:

- SQL execution
- Mapping rows to entities
- Handling query parameters
- Returning domain entities or optional results

Repositories must not:
- Contain business rules
- Perform cross-entity orchestration
- Contain HTTP logic

Repositories are data gateways only.

---

## Interaction Flow

Typical execution flow:

Controller  
↓  
Service  
↓  
Repository  
↓  
Database  

The Service owns orchestration logic.
The Repository owns persistence logic.

---

## Example: Read Operation Flow

1. Controller receives request.
2. Controller extracts identifier.
3. Controller calls Service method.
4. Service applies domain rules.
5. Service calls Repository.
6. Repository executes query.
7. Repository returns entity (or empty result).
8. Service transforms entity if needed.
9. Controller formats response.

---

## Example: Write Operation Flow

1. Controller validates input.
2. Controller calls Service.
3. Service applies domain validation.
4. Service may call multiple repositories.
5. Service manages transaction scope if needed.
6. Repository performs insert/update.
7. Service returns result model.
8. Controller serializes response.

---

## Transaction Strategy

Transaction boundaries should be defined at the Service level.

Service decides:

- When transaction starts
- When transaction commits
- When rollback is required

Repositories should receive a transaction context if needed,
but should not decide transaction lifecycle themselves.

---

## Async Considerations

All Service and Repository methods are coroutine-based:

- Return awaitable results
- Never block
- Use explicit async database integration

CPU-bound operations inside Service must use offload utility.

---

## Example Code Sections

Insert your real code examples below each section as needed.

### Controller Example
```cpp

/// H
class UsersController {
public:
    /// Service passed by DI (Check src/di/AppContext.cpp::wire)
    explicit UsersController(UsersService& service) : service_(service) {}
};

/// CPP
net::awaitable<Outcome> UsersController::index(const Request& request) const {
    LoggerSingleton::get().debug("UsersController::index: called", {
        {"method", std::string(http::to_string(request.method()))},
        {"target", std::string(request.target())}
    });

    UserListFilter filters;
    filters.parseRequestQuery(request.query());
    filters.limit = std::clamp<std::size_t>(filters.limit.value_or(50), 1, 1000);

    const std::vector<UserSerializer> users = co_await service_.list(
        filters,
        request.absoluteHost
    );

    LoggerSingleton::get().debug("Converting serializer to JSON");
    nlohmann::json body = nlohmann::json::array();
    for (auto& user : users) {
        body.push_back(user.to_json());
    }

    JsonResult result{
        body,
        http::status::ok,
        request.keep_alive()
    };
    co_return result;
}
```
---

### Service Example

Note: remember, that each instance of controller/service/repository should get its dependency by AppContext::wire method. This prevents us from lifecycle breaks.

```cpp
net::awaitable<std::vector<UserSerializer>> UsersService::list(UserListFilter& filters, std::string host) const {
    LoggerSingleton::get().info(
        "UsersService::list: started", {
            {"id", filters.id.has_value() ? std::to_string(filters.id.value()) : "null"},
            {"id__in", filters.id__in.value_or(std::vector<int64_t>{})},
            {"username", filters.username.value_or("null")},
            {"username__in", filters.username__in.value_or(std::vector<std::string>{})},
            {"email", filters.email.value_or("null")},
            {"limit", filters.limit.has_value() ? std::to_string(filters.limit.value()) : "null"},
            {"offset", filters.offset.has_value() ? std::to_string(filters.offset.value()) : "null"}
        }
    );
    filters.limit = std::clamp<std::size_t>(filters.limit.value_or(50), 1, 1000);

    // place for transactions if you need them
    std::vector<UserEntity> users = co_await repo_.getList(filters);
    std::vector<UserSerializer> serializedUsers;
    serializedUsers.reserve(users.size());

    LoggerSingleton::get().debug("Filling response serializer with data");
    // We can retrieve various variants of data, modified too

    for (UserEntity& user : users) {
        if (user.picture.has_value())
        {
            user.picture = fs_.buildAbsolutePath(
                host,
                "users",
                std::to_string(user.id),
                user.picture.value()
            );
        }
        UserSerializer serializedUser = UserSerializer::fromEntity(user);
        serializedUsers.emplace_back(std::move(serializedUser));
    }
    co_return serializedUsers;
}
```
---

### Repository Example

```cpp
net::awaitable<std::vector<UserEntity>> UsersRepository::getList(UserListFilter& filters) const {
    const std::vector<std::string> fields{ "id", "username", "picture", "email", "created_at", "updated_at" };
    SQLBuilder qb("users");
    qb.select(fields);
    if (filters.id.has_value()) {
        qb.where("id", filters.id.value_or(0));
    }
    if (filters.id__in.has_value()) {
        qb.whereAny("id", "bigint", filters.id__in.value());
    }
    if (filters.username__in.has_value()) {
        qb.whereAny("username", "text", filters.username__in.value());
    }
    if (filters.username.has_value()) {
        qb.where("username", filters.username.value());
    }
    if (filters.email.has_value()) {
        qb.where("email", filters.email.value());
    }

    qb.orderBy("id");

    if (filters.limit.has_value()) {
        qb.limit(filters.limit.value());
    }
    if (filters.offset.has_value()) {
        qb.offset(filters.offset.value());
    }

    PgResult result = co_await pool_->query(
        qb.str(),
        qb.params(),
        std::chrono::seconds(5)
    );

    std::vector<UserEntity> users;
    users.reserve(result.rows.size());

    for (auto&[columns] : result.rows) {
        UserEntity user;
        user.id = std::stoll(columns[0].data);
        user.username = columns[1].data;
        user.picture = columns[2].is_null
            ? std::nullopt
            : std::make_optional(columns[2].data);
        user.email = columns[3].data;
        user.created_at = parse_pg_timestamp(columns[4].data);
        user.updated_at = parse_pg_timestamp(columns[5].data);
        users.push_back(std::move(user));
    }

    co_return users;
}
```

## Anti-Patterns to Avoid

- Controller directly calling Repository
- Service constructing SQL manually
- Repository invoking other Repositories
- Business rules inside SQL layer
- Blocking calls inside coroutine context

Layer violations create debugging complexity and performance instability.

---

Next: Async & Offloading Model →
