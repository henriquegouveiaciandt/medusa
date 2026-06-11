# API Standards

**Last updated:** 2026-06-11

## Framework

Express `^4.21.0` — no framework-level controllers or decorators. Routes are defined as plain named function exports (`GET`, `POST`, `PUT`, `DELETE`, `PATCH`) in filesystem-based route files. The framework's router (`packages/core/framework/src/http/router.ts`) scans the `src/api/` directory and registers each `route.ts` file automatically.

---

## Controller Inventory

There are no controller classes. Routes are defined as exported functions in `route.ts` files organized by resource path under `packages/medusa/src/api/`. The table below lists the top-level resource areas discovered via codegraph:

| Area | Base path | Location |
|------|-----------|----------|
| Admin routes | `/admin/*` | `packages/medusa/src/api/admin/` |
| Store routes | `/store/*` | `packages/medusa/src/api/store/` |
| Auth routes | `/auth/*` | `packages/medusa/src/api/auth/` |
| Hooks / webhooks | `/hooks/*` | `packages/medusa/src/api/` |

All route files follow the same structural convention regardless of area.

---

## HTTP Method Usage

Named exports from `route.ts` files map directly to HTTP verbs. All supported methods observed:

| Export name | HTTP method | Example file |
|-------------|-------------|-------------|
| `GET` | GET | `packages/medusa/src/api/admin/orders/route.ts` |
| `POST` | POST | `packages/medusa/src/api/admin/orders/route.ts` |
| `PUT` | PUT | `packages/core/framework/src/http/__fixtures__/routers/admin/products/route.ts:11` |
| `DELETE` | DELETE | `packages/medusa/src/api/admin/orders/route.ts` |
| `PATCH` | PATCH | `packages/medusa/src/api/admin/payment-collections/[id]/route.ts` |

**Example handler signature (DELETE):**
```typescript
// packages/medusa/src/api/admin/orders/route.ts
export const DELETE = async (
  req: AuthenticatedMedusaRequest,
  res: MedusaResponse<HttpTypes.AdminOrderDeleteResponse>
) => {
  const { id } = req.params
  await deleteOrderWorkflow(req.scope).run({ input: { id } })
  res.status(200).json({ id, object: "order", deleted: true })
}
```

---

## URL Pattern Conventions

All observed patterns from the route directory structure:

- **No version prefix in URL** — routes use `/admin/` and `/store/` prefixes, not `/v1/` or `/v2/`.
- **Resource naming:** plural, kebab-case nouns — `/admin/orders`, `/admin/payment-collections`, `/admin/product-variants`.
- **ID segments:** `[id]` directory convention maps to `:id` Express param — e.g., `packages/medusa/src/api/admin/orders/[id]/route.ts` → `/admin/orders/:id`.
- **Nested resources:** sub-directories represent nesting — `packages/medusa/src/api/admin/payment-collections/[id]/route.ts` → `/admin/payment-collections/:id`.
- **Admin vs Store split:** same resource exposed differently under `/admin/` and `/store/` with different auth requirements and field allowlists.

---

## Request Handling

### Request types

| Type | Used for | Source |
|------|----------|--------|
| `MedusaRequest<Body>` | Unauthenticated or partially authenticated routes | `packages/core/framework/src/http/types.ts:130` |
| `AuthenticatedMedusaRequest` | Routes requiring a logged-in actor | `packages/core/framework/src/http/types.ts` (extends `MedusaRequest`) |

`MedusaRequest` extends Express `Request` with:

| Property | Type | Purpose |
|----------|------|---------|
| `validatedBody` | `Body` | Zod-validated request body |
| `validatedQuery` | `RequestQueryFields & QueryFields` | Validated query params |
| `filterableFields` | `QueryFields` | Fields used as DB filters (set by middleware) |
| `queryConfig.fields` | `string[]` | Fields to select (remote query) |
| `queryConfig.pagination` | `{ order?, skip, take? }` | Pagination params |
| `scope` | `MedusaContainer` | Awilix IoC container for the request |
| `auth_context` | `AuthContext` | Actor identity (set by `authenticate` middleware) |
| `locale` | `string \| undefined` | Resolved locale (query param, header, or store default) |
| `pricingContext` | `MedusaPricingContext \| undefined` | Price calculation context |

### Validation

- **Body validation:** Zod schemas defined in `validators.ts` alongside the route file. The `http-types-generator` CLI (`packages/cli/http-types-generator/`) generates TypeScript types from these validators.
- **Zod shape for additional data:** Custom `additionalDataValidator` (a `ZodOptional<ZodNullable<ZodObject>>`) can be mounted per route via `MiddlewareRoute.additionalDataValidator`.
- **Query validation:** `req.validatedQuery` is populated by global query validation middleware.

### Accessing services

Services are resolved from the request-scoped IoC container:

```typescript
// Pattern observed in route handlers
const query = req.scope.resolve(ContainerRegistrationKeys.QUERY)
const apiKeyModule = req.scope.resolve(Modules.API_KEY) as IApiKeyModuleService
```

---

## Response Shape

### Success responses

There is no global response wrapper class. Each handler writes a JSON body directly via `res.status(N).json(data)`. Observed shapes:

| Pattern | Example |
|---------|---------|
| Single resource | `{ order: OrderDTO }` |
| List with pagination | `{ orders: OrderDTO[], count: number, limit: number, offset: number }` |
| Deletion confirmation | `{ id: string, object: "order", deleted: true }` |

Response body types are declared via the `MedusaResponse<T>` type parameter, using DTOs from `@medusajs/framework/types` (e.g., `HttpTypes.AdminOrderDeleteResponse`).

### Error response shape

Error responses are produced by `coreErrorHandler` in `packages/core/framework/src/http/middlewares/error-handler.ts:16`. Shape:

```json
{
  "code": "invalid_request_error",
  "type": "not_found",
  "message": "Order with id: ord_123 was not found"
}
```

For Zod validation errors (when `err.issues` is present), a newline-joined message string is returned:

```json
{
  "type": "invalid_data",
  "message": "Required at 'email'\nExpected string at 'name'"
}
```

---

## Error Handling

### Global error handler

`packages/core/framework/src/http/middlewares/error-handler.ts` — `errorHandler()` returns the Express 4-argument error handler `coreErrorHandler`. It is mounted last on the Express app.

### HTTP status code mapping

| `MedusaError.Types` value | HTTP status | `code` in response |
|--------------------------|-------------|-------------------|
| `CONFLICT` | 409 | `invalid_state_error` |
| `UNAUTHORIZED` | 401 | (type passthrough) |
| `FORBIDDEN` | 403 | (type passthrough) |
| `PAYMENT_AUTHORIZATION_ERROR` | 422 | (type passthrough) |
| `DUPLICATE_ERROR` | 422 | `invalid_request_error` |
| `NOT_ALLOWED` | 400 | (type passthrough) |
| `INVALID_DATA` | 400 | (type passthrough) |
| `NOT_FOUND` | 404 | (type passthrough) |
| `DB_ERROR` | 500 | `api_error` |
| `UNEXPECTED_STATE` | 500 | (type passthrough) |
| `INVALID_ARGUMENT` | 500 | (type passthrough) |
| PostgreSQL duplicate key (code `23505`) | 422 | `duplicate_error` (via `formatException`) |
| PostgreSQL foreign key (code `23503`) | 404 | `not_found` (via `formatException`) |
| PostgreSQL serialization failure (code `40001`) | 409 | `conflict` (via `formatException`) |
| Unknown | 500 | `unknown_error` |

### Custom error handler override

A custom handler can be exported from a project-level `middlewares.ts` file (`MiddlewaresConfig.errorHandler`), setting it to `false` disables the global handler for that route set. Source: `packages/core/framework/src/http/types.ts:77`.

---

## Authentication

Authentication is applied as Express middleware via the `authenticate` function in `packages/core/framework/src/http/middlewares/authenticate-middleware.ts:35`.

### Signature

```typescript
authenticate(
  actorType: string | string[],
  authType: AuthType | AuthType[],
  options?: { allowUnauthenticated?: boolean; allowUnregistered?: boolean }
): RequestHandler
```

### Auth types supported

| `AuthType` value | Mechanism | Source |
|-----------------|-----------|--------|
| `session` | Express session (`req.session.auth_context`) | `getAuthContextFromSession` at line 163 |
| `bearer` | JWT token in `Authorization: Bearer` header | `getAuthContextFromJwtToken` at line 182 |
| `api-key` | Secret API key in `Authorization: Basic sk_...` header | `getApiKeyInfo` at line 120 |

### Auth context shape

After successful authentication, `req.auth_context` is populated with:

```typescript
{
  actor_id: string       // e.g., user ID or api-key ID
  actor_type: string     // e.g., "user", "customer", "api-key"
  auth_identity_id: string
  app_metadata: Record<string, unknown>
  user_metadata: Record<string, unknown>
}
```

Source: `packages/core/framework/src/http/types.ts:209`.

### Actor types in practice

- Admin routes use `actorType: "user"` with `authType: ["session", "bearer", "api-key"]`.
- Store routes use `actorType: "customer"` with `authType: ["session", "bearer"]`.

---

## Middleware & Interceptors

### Global middleware (framework level)

Defined in `packages/core/framework/src/http/middleware-file-loader.ts` and `packages/core/framework/src/http/router.ts`.

| Middleware | Purpose | Source |
|-----------|---------|--------|
| `cors` | Cross-origin headers | `packages/core/framework/package.json` |
| `morgan` | HTTP access logging | `packages/core/framework/package.json` |
| `cookie-parser` | Cookie parsing | `packages/core/framework/package.json` |
| `express-session` | Session management | `packages/core/framework/package.json` |
| `compression` | gzip/deflate response compression | `packages/medusa/package.json` |
| `authenticate` | Auth context extraction/validation | `packages/core/framework/src/http/middlewares/authenticate-middleware.ts` |
| `errorHandler()` | 4-argument error handler (last middleware) | `packages/core/framework/src/http/middlewares/error-handler.ts` |

### Per-route middleware configuration

Route sets define middleware via `defineMiddlewares` exported from `middlewares.ts` files. The `MiddlewareRoute` type (source: `packages/core/framework/src/http/types.ts:61`) supports:

| Property | Type | Purpose |
|----------|------|---------|
| `matcher` | `string \| RegExp` | Route pattern this middleware applies to |
| `methods` | `MiddlewareVerb[]` | HTTP methods (optional filter) |
| `middlewares` | `MiddlewareFunction[]` | Express middleware functions |
| `bodyParser` | `ParserConfig` | Override body parser settings |
| `additionalDataValidator` | `ZodRawShape` | Extra fields allowed in body |
| `policies` | `{ resource, operation }[]` | RBAC policy gates |

### `MiddlewareFileLoader`

The `MiddlewareFileLoader` class (`packages/core/framework/src/http/middleware-file-loader.ts:25`) scans the project for `middlewares.ts` files and processes:
- `#middleware` — per-route middleware descriptors
- `#bodyParserConfigRoutes` — custom body parser configurations
- `#additionalDataValidatorRoutes` — extended body validator routes
- `#errorHandler` — optional global error handler override
