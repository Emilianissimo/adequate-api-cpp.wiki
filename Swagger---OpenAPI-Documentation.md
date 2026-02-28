# Swagger / OpenAPI (Generated)

AdequateAPI does **not** maintain OpenAPI manually.
The OpenAPI document is **generated from route definitions and schema registrations**.

This page explains where the generation happens, what you need to provide per endpoint, and how Swagger UI is served.

---

## What You Get

- **Generated spec:** `public/openapi/swagger.json` (OpenAPI 3.0.3)
- **Swagger UI page:** `public/openapi/index.html`
- **Convenience endpoint:** `GET /swagger` (redirects to UI or JSON)

In Docker setup, Nginx serves `/openapi/` as a static directory.

---

## How It Is Served (Docker)

Nginx config (see `docker/nginx/default.conf`) exposes:

- `GET /openapi/` → static UI (`/work/public/openapi/index.html`)
- `GET /openapi/swagger.json` → generated spec (`/work/public/openapi/swagger.json`)

The app exposes:

- `GET /swagger` → redirect:
  - if `?json=1` → `/openapi/swagger.json`
  - otherwise → `/openapi/`

This design keeps UI and spec static, and keeps the app logic minimal.

---

## Where Generation Happens

Generation is executed inside route registration:

- `src/routes/Routes.cpp`
  - endpoints are registered with OpenAPI metadata (`OpenApiMeta`)
  - controllers register schemas
  - then generation runs:
    - `SwaggerService::generate(router, ctx->rootPath)`

`SwaggerService` writes the file:

- `src/core/openapi/services/SwaggerService.h`

Output path:

- `<root>/public/openapi/swagger.json`

Important note:
- generation is **synchronous**
- it must not depend on database
- it should be deterministic

---

## What Drives the Spec

OpenAPI is built from three inputs:

1) **Route table** (method + path + consumes)
2) **Per-route metadata** (`OpenApiMeta`)
3) **Schema registry** (`OpenApiSchemaRegistry` / `OpenApiRegistrar`)

---

## 1) Route Registration with OpenAPI Metadata

Routes can be registered with an `OpenApiMeta` block.
Typical fields used in the project:

- `summary`
- `responses`
- `requestBody`
- `parameters`
- `authRequired`
- (optionally) accepted content types

### Placeholder: Route + Meta Example

```cpp
        router.get(
            "/users",
            bind_handler(ctx->usersController.get(), &UsersController::index),
            OpenApiMeta{
                .summary = "List users",
                .responses = OpenApiResponses{}
                    .okArray("UserResponse")
                    .withAuth()
                    .withAlways()
                    .build(),
                .parameters = OpenApiFilterSpec<UserListFilter>::parameters(),
                .authRequired = true
            }
        );
```

---

## 2) Responses Builder

Responses are usually described via `OpenApiResponses` builder.

Typical patterns:

- `.ok("SchemaName")`
- `.okArray("SchemaName")`
- `.created("SchemaName")`
- `.noContent()`
- `.notFound()`
- `.withBody()`
- `.withAlways()`
- `.withAuth()`

### Placeholder: Responses Example

```cpp
        router.post(
            "/users",
            bind_handler(ctx->usersController.get(), &UsersController::store), {},
            OpenApiMeta{
                .summary = "Create user",
                .responses = OpenApiResponses{}
                    .created("UserCreateResponse")
                    .withAuth()
                    .withBody()
                    .withAlways()
                    .build(),
                .requestBody = OpenApiRequestBody{
                    .contentType="application/json",
                    .schemaRef="UserCreateRequest",
                    .required=true
                },
                .authRequired = true
            }
        );
```

---

## 3) Request Body Specification

Request body is described via `OpenApiRequestBody`:

- `contentType` (e.g. `application/json`, `multipart/form-data`)
- `schemaRef` (registry name)
- `required`

## 4) Parameters (Path / Query)

Path params can be built with helpers (example in the project uses `OpenApiParamBuilder::path`).

### Placeholder: Params Example

```cpp
        auto params = nlohmann::json::array();
        params.push_back(OpenApiParamBuilder::path("id", {{"type","integer"},{"format","int64"}}, "User id"));
        router.patch(
            "/users/{id}",
            bind_handler(ctx->usersController.get(), &UsersController::update),
            {"multipart/form-data"},
            OpenApiMeta{
                .summary="Update user",
                .responses=OpenApiResponses{}
                    .noContent()
                    .withAuth()
                    .withAlways()
                    .notFound()
                    .withBody()
                    .build(),
                .parameters=params,
                .requestBody=OpenApiRequestBody{
                    .contentType="multipart/form-data",
                    .schemaRef="UserUpdateMultipartRequest",
                    .required=true
                },
                .authRequired=true
            }
        );
```

---

## Schema Registration

Schemas are registered explicitly, usually in controller static methods like:

- `HealthController::registerOpenApi()`
- `UsersController::registerOpenApi()`
- `AuthenticationController::registerOpenApi()`

The registry is global and centralized:

- `OpenApiSchemaRegistry::instance().registerSchema(name, schemaJson)`

Serializers can also be registered via:

- `OpenApiRegistrar::registerSchema<YourSerializer>();`

### Placeholder: Schema Registration Example

```cpp
class UsersController {
public:
    static void registerOpenApi()
    {
        OpenApiRegistrar::registerSchema<UserCreateSerializer>();
        OpenApiRegistrar::registerSchema<UserCreateResponseSerializer>();
        OpenApiRegistrar::registerSchema<UserSerializer>();

        // Array registry
        OpenApiSchemaRegistry::instance().registerSchema(
            "UserResponseArray",
            Json{
                {"type","array"},
                {"items", Json{{"$ref", "#/components/schemas/UserResponse"}}}
            }
        );

        // multipart update - manually:
        OpenApiSchemaRegistry::instance().registerSchema("UserUpdateMultipartRequest", {
            {"type","object"},
            {"properties",{
                {"username", {{"type","string"},{"minLength",1}}},
                {"email", {{"type","string"},{"format","email"}}},
                {"password", {{"type","string"},{"minLength",6}}},
                {"picture", {{"type","string"},{"format","binary"}}}
            }},
            {"additionalProperties", false}
        });
    }
}
```

---

## Adding a New Endpoint (Checklist)

When you add a new endpoint, do **all** of these:

1. Register the route in `Routes.cpp`
2. Attach `OpenApiMeta` (summary, responses, auth, etc.)
3. Register request/response schemas (registry or registrar)
4. Ensure generation still runs and updates `public/openapi/swagger.json`
5. Verify UI at `/openapi/` and redirects via `/swagger`

---

## Common Failure Modes

- Endpoint exists, but missing OpenApiMeta → it appears undocumented or incomplete
- Schema referenced by name, but never registered → broken `$ref` in spec
- Generation runs before schema registration → spec misses components
- UI loads, but points to wrong spec URL → check `public/openapi/index.html` (`url: "./swagger.json"`)
- Writing spec to a non-writable filesystem in prod → ensure `public/openapi/` is writable at generation time (or generate at build time)
