# api-standards.md — API Standards

All statements below are derived from direct repository evidence unless explicitly marked otherwise.

---

## HTTP Framework

The repository uses **Express** as the HTTP framework. The application is initialized in `packages/core/framework/src/http/express-loader.ts` and routes are wired in `packages/core/framework/src/http/router.ts` (`ApiLoader` class).

---

## Route Organization

Routes are organized by filesystem location. `RoutesLoader` (`packages/core/framework/src/http/routes-loader.ts`) scans source directories and discovers route files. Each route file exports named functions corresponding to HTTP methods.

### API Namespaces

The router registers three top-level namespaces, observed in `router.ts`:
- `/admin` — admin-facing routes
- `/store` — storefront-facing routes
- `/auth` — authentication routes

Additional namespaces observed in the route directory layout:
- `/hooks` — webhook routes
- `/cloud` — cloud-specific routes

### Route File Convention

Each resource has a `route.ts` file that exports named async functions for the HTTP methods it handles. Observed exports in production route files:

```typescript
// packages/medusa/src/api/admin/products/route.ts
export const GET = async (req, res) => { … }
```

Observed HTTP methods exported from production route files: `GET`, `POST`, `DELETE`.

`PATCH` is defined in the `RouteVerb` type (`packages/core/framework/src/http/types.ts`) and appears in framework fixture files (`packages/core/framework/src/http/__fixtures__/routers/admin/products/route.ts`). Its usage in production routes was not exhaustively verified.

The `RouteVerb` type includes: `GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `OPTIONS`, `HEAD`.

### Route File Structure

Each resource directory under `api/admin/` and `api/store/` typically contains:

| File | Role |
|---|---|
| `route.ts` | HTTP handler functions |
| `middlewares.ts` | `MiddlewareRoute[]` for validation and auth |
| `validators.ts` | Zod schemas for body and query params |
| `query-config.ts` | Field/relation selection config |

Sub-resources use nested directories, e.g. `products/[id]/variants/route.ts`.

---

## Request Lifecycle

1. **CORS middleware** — applied per namespace by `#applyCorsMiddleware` in `ApiLoader`.
2. **Authentication middleware** — applied per namespace by `#applyAuthMiddleware` in `ApiLoader`. Routes that opt out set `optedOutOfAuth: true` on their `RouteDescriptor`.
3. **Body parser middleware** — applied via `#applyBodyParserMiddleware`. Per-route overrides are configured in `MiddlewareRoute.bodyParser`.
4. **Additional data validator assignment** — `#assignAdditionalDataValidator` attaches a Zod validator to `req.additionalDataValidator` for routes that declare one.
5. **Route-specific middleware** — middleware arrays defined in each resource's `middlewares.ts` are applied before the handler. These commonly include `validateAndTransformBody` and `validateAndTransformQuery`.
6. **Route handler** — the exported function from `route.ts` executes.
7. **Error handler** — `coreErrorHandler` (`packages/core/framework/src/http/middlewares/error-handler.ts`) catches errors and returns a JSON error response.

---

## Request Types

Two main request interfaces are defined in `packages/core/framework/src/http/types.ts`:

**`MedusaRequest<Body, QueryFields>`** extends Express `Request` and adds:
- `validatedBody` — parsed and validated request body
- `validatedQuery` — parsed and validated query parameters
- `queryConfig.fields` — fields to include in the response
- `queryConfig.pagination` — `{ order, skip, take }`
- `filterableFields` — filterable query fields
- `scope` — the Awilix `MedusaContainer`
- `session` — session object
- `additionalDataValidator` — optional Zod schema for `additional_data`
- `requestId` — correlation ID
- `locale` — resolved from query param `?locale=`, `x-medusa-locale` header, or store default

**`AuthenticatedMedusaRequest<Body, QueryFields>`** extends `MedusaRequest` and adds:
- `auth_context` — `AuthContext` with `actor_id`, `actor_type`, `auth_identity_id`, `auth_provider`, `app_metadata`, `user_metadata`
- `publishable_key_context` — present when a publishable key is used
- `secret_key_context` — present when a secret API key is used
- `policies` — RBAC policy actions

---

## Validation

Validation is performed by two middleware helpers defined in `packages/core/framework/src/http/utils/`:

**`validateAndTransformBody(zodSchema)`** (`validate-body.ts`):
- Accepts a Zod schema or a factory function receiving `req.additionalDataValidator`
- Validates `req.body` against the schema using `zodValidator`
- Stores the result in `req.validatedBody`
- Passes validation errors to `next(e)`

**`validateAndTransformQuery(zodSchema, queryConfig)`** (`validate-query.ts`):
- Normalizes query string arrays (e.g. `fields[]=id,status` → `["id", "status"]`)
- Validates normalized query against the Zod schema
- Raises `MedusaError.Types.INVALID_ARGUMENT` for key accessors deeper than 2 levels
- Populates `req.filterableFields`, `req.queryConfig`, `req.listConfig`, `req.retrieveConfig`

Both helpers are applied in per-resource `middlewares.ts` files. Example from `packages/medusa/src/api/admin/products/middlewares.ts`:

```typescript
{
  method: ["GET"],
  matcher: "/admin/products",
  middlewares: [
    validateAndTransformQuery(AdminGetProductsParams, QueryConfig.listProductQueryConfig),
  ],
}
```

Zod schemas are defined in per-resource `validators.ts` files.

---

## Authentication

Authentication is implemented in `packages/core/framework/src/http/middlewares/authenticate-middleware.ts` via the `authenticate(actorType, authType, options)` factory.

### Supported Auth Types

The `AuthType` union includes three values:
- `SESSION_AUTH` — session-based (cookie)
- `BEARER_AUTH` — JWT bearer token in `Authorization` header
- `API_KEY_AUTH` — secret API key via HTTP Basic auth header

### Resolution Order (observed in `authenticate` function)

1. If `API_KEY_AUTH` is requested and the actor type is exclusively `"user"`, the `Authorization: Basic` header is read. The token is decoded from base64 if it does not start with `sk_`. Tokens starting with `sk_` are validated against the API Key module.
2. Session-based auth context is extracted from `req.session.auth_context` when `SESSION_AUTH` is in `authTypes`.
3. JWT bearer auth context is extracted by verifying the `Authorization: Bearer` header token against the configured `jwtSecret` (or `jwtPublicKey`). JWT options are read from `projectConfig.http.jwtVerifyOptions ?? projectConfig.http.jwtOptions`.

### Outcomes

- If a registered actor is found: `req.auth_context` is populated and `next()` is called.
- If `allowUnregistered` is true and an `auth_identity_id` exists with a permitted actor type: `req.auth_context` is populated.
- If `allowUnauthenticated` is true: `next()` is called without populating `req.auth_context`.
- Otherwise: `res.status(401).json({ message: "Unauthorized" })` is returned.

### Auth Context Shape

```typescript
interface AuthContext {
  actor_id: string
  actor_type: string
  auth_identity_id: string
  auth_provider?: string
  app_metadata: Record<string, unknown>
  user_metadata: Record<string, unknown>
  entity_id?: string
  purpose?: string
  jti?: string
}
```

---

## Authorization (RBAC)

`MiddlewareRoute.policies` accepts an array of `{ resource, operation }` objects. Policy checking is handled by `wrapWithPoliciesCheck` in `packages/core/framework/src/http/middlewares/check-permissions.ts`.

Observed policy operations in product middleware (`packages/medusa/src/api/admin/products/middlewares.ts`): `PolicyOperation.read`, `PolicyOperation.create`, `PolicyOperation.update`, `PolicyOperation.delete`.

---

## Response Patterns

### List Response

Handlers return paginated list responses with this shape (observed in `packages/medusa/src/api/admin/products/route.ts`):

```json
{
  "products": [...],
  "count": 100,
  "offset": 0,
  "limit": 20
}
```

Field names vary by resource (e.g. `products`, `orders`, `customers`).

### Data Fetching

Route handlers use `refetchEntity` / `refetchEntities` from `packages/core/framework/src/http/utils/refetch-entities.ts` to resolve the IoC container query service and fetch data. The `req.scope` Awilix container is the access point for all services.

---

## Error Handling

Error handling is centralized in `packages/core/framework/src/http/middlewares/error-handler.ts` (`coreErrorHandler` / `errorHandler()`).

### Exception Formatting

Before the status code is determined, `formatException` (`packages/core/framework/src/http/middlewares/exception-formatter.ts`) maps PostgreSQL error codes to `MedusaError` types:

| Postgres code | MedusaError type |
|---|---|
| `23505` | `DUPLICATE_ERROR` |
| `23503` | `NOT_FOUND` |
| `40001` | `CONFLICT` |
| `23502` | `INVALID_DATA` |

### HTTP Status Mapping

| `MedusaError.type` / error name | HTTP status |
|---|---|
| `CONFLICT`, `QueryRunnerAlreadyReleasedError`, `TransactionAlreadyStartedError`, `TransactionNotStartedError` | 409 |
| `UNAUTHORIZED` | 401 |
| `FORBIDDEN` | 403 |
| `PAYMENT_AUTHORIZATION_ERROR` | 422 |
| `DUPLICATE_ERROR` | 422 |
| `NOT_ALLOWED`, `INVALID_DATA` | 400 |
| `NOT_FOUND` | 404 |
| `DB_ERROR` | 500 |
| `UNEXPECTED_STATE`, `INVALID_ARGUMENT` | 500 |
| Unknown | 500 |

### Error Response Shape

```json
{
  "code": "invalid_request_error",
  "type": "not_found",
  "message": "Order with id: xyz was not found"
}
```

`code` values observed: `invalid_state_error`, `invalid_request_error`, `api_error`, `unknown_error`.

For Zod validation errors, a flat string of joined issue messages is returned:

```json
{
  "type": "invalid_data",
  "message": "Expected string, received number\nRequired"
}
```

Errors with HTTP status >= 500 are logged at `error` level; others at `info` level.

---

## Middleware Registration

All resource middleware arrays are aggregated in `packages/medusa/src/api/middlewares.ts` and passed to `defineMiddlewares()`. This produces a `MiddlewaresConfig` consumed by `MiddlewareFileLoader`.

`defineMiddlewares()` is defined in `packages/core/framework/src/http/utils/define-middlewares.ts`. It accepts either a flat array of `MiddlewareRoute` objects or an object with `{ routes, errorHandler }`. Applications can supply a custom `errorHandler` to override `coreErrorHandler`.

**`MiddlewareRoute` fields** (from `types.ts`):
- `matcher` — string or RegExp path pattern
- `methods` — array of HTTP verbs (also accepts deprecated `method`)
- `middlewares` — array of middleware functions
- `bodyParser` — `false` to disable, or `{ sizeLimit, preserveRawBody }` to configure
- `additionalDataValidator` — Zod raw shape for `additional_data` validation
- `policies` — RBAC policy descriptors

---

## Session and Cookie Setup

Configured in `packages/core/framework/src/http/express-loader.ts`:
- Session name defaults to `connect.sid`.
- In production or staging: `secure: true`, `sameSite: "lax"`.
- In development: `secure: false`, `sameSite: false`.
- Default TTL: 10 hours.
- Session store: in-memory by default; Redis when `projectConfig.redisUrl` is set; DynamoDB when `sessionOptions.dynamodbOptions` is set.
