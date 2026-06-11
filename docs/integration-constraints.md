# Integration Constraints

## Redis

### Event Bus (Redis)
- **Package**: `packages/modules/event-bus-redis/`
- **Purpose**: Async event emission and subscription across modules
- **Client**: `ioredis ^5.4.1` — connection via `eventBusRedisConnection` DI injection
- **Queue engine**: BullMQ `5.13.0` — `Queue` and `Worker` from `bullmq`
- **Queue name**: default `"events-queue"`, configurable via `eventBusRedisQueueName`
- **Job options**: `removeOnComplete: true`, `attempts: 1` by default; configurable via `eventBusRedisJobOptions`
- **Priority**: `EventPriority.DEFAULT` for regular events, `EventPriority.LOWEST` for internal events
- **Config keys**: `eventBusRedisConnection`, `eventBusRedisQueueName`, `eventBusRedisQueueOptions`, `eventBusRedisWorkerOptions`, `eventBusRedisJobOptions`
- **Implementation**: `packages/modules/event-bus-redis/src/services/event-bus-redis.ts`

### Cache (Redis)
- **Package**: `packages/modules/cache-redis/`
- **Purpose**: Application-level caching
- **Client**: `ioredis ^5.4.1`
- **Implementation**: `packages/modules/cache-redis/`

### Workflow Engine (Redis)
- **Package**: `packages/modules/workflow-engine-redis/`
- **Purpose**: Persistent distributed workflow execution state
- **Client**: `ioredis ^5.4.1` + BullMQ `5.13.0`
- **Implementation**: `packages/modules/workflow-engine-redis/`

### Session (Redis)
- **Package**: `connect-redis 5.2.0` in `packages/core/framework/`
- **Purpose**: Express session persistence via Redis
- **Config**: Session configured in framework HTTP layer

---

## Session (DynamoDB)
- **Package**: `connect-dynamodb ^3.0.5`, `@aws-sdk/client-dynamodb ^3.218.0` in `packages/core/framework/`
- **Purpose**: Alternative Express session persistence via AWS DynamoDB
- **Config**: Alternative to Redis session store

---

## PostgreSQL

- **Client**: `pg ^8.16.3`
- **ORM**: MikroORM `6.6.14` (`@mikro-orm/core`, `@mikro-orm/postgresql`, `@mikro-orm/knex`, `@mikro-orm/migrations`)
- **Connection loader**: `packages/core/framework/src/database/pg-connection-loader.ts`
- **OpenTelemetry instrumentation**: `@opentelemetry/instrumentation-pg ^0.52.0`

---

## Analytics Providers

### Analytics Module
- **Package**: `packages/modules/analytics/`
- **Purpose**: Pluggable analytics event tracking and actor identification
- **Pattern**: One provider registered per Analytics Module instance; resolved by `aly_` prefix in DI container
- **Interface**: `IAnalyticsProvider` — `track(data)`, `identify(data)`, `shutdown()`
- **Base class**: `AbstractAnalyticsProviderService` in `packages/core/utils/src/analytics/abstract-analytics-provider.ts`
- **Service**: `packages/modules/analytics/src/services/analytics-service.ts`

**Event shapes:**
- Track: `{ event: string, actor_id?: string, group?: { type?, id? }, properties?: Record<string, any> }`
- Identify actor: `{ actor_id: string, properties?: Record<string, any> }`
- Identify group: `{ group: { type: string, id: string }, actor_id?: string, properties?: Record<string, any> }`

### Local Analytics Provider
- **Package**: `packages/modules/providers/analytics-local/`
- **Purpose**: Development/logging-only analytics — logs events via `logger.debug()`
- **Identifier**: `"analytics-local"`
- **Auth**: None
- **Implementation**: `packages/modules/providers/analytics-local/src/services/local-analytics.ts`

### PostHog Analytics Provider
- **Package**: `packages/modules/providers/analytics-posthog/`
- **Purpose**: PostHog event tracking and identity
- **Client**: `posthog-node` — `new PostHog(options.posthogEventsKey, { host })`
- **Default host**: `https://eu.i.posthog.com`
- **Identifier**: `"analytics-posthog"`
- **Config keys**: `posthogEventsKey` (required), `posthogHost` (optional)
- **Auth**: API key in constructor options
- **Constraints**:
  - `event` is required for `track()`
  - `actor_id` is required for `track()`
  - If `group.id` is passed, `group.type` is also required
- **Shutdown**: calls `await this.client_.shutdown()`
- **Implementation**: `packages/modules/providers/analytics-posthog/src/services/posthog-analytics.ts`

---

## Event Bus (Local)
- **Package**: `packages/modules/event-bus-local/`
- **Purpose**: In-process event bus for single-server / development use
- **No external connection required**

---

## Cache (In-Memory)
- **Package**: `packages/modules/cache-inmemory/`
- **Purpose**: In-process cache for development use
- **No external connection required**

---

## Workflow Engine (In-Memory)
- **Package**: `packages/modules/workflow-engine-inmemory/`
- **Purpose**: In-process workflow engine for development use
- **No external connection required**

---

## Authentication

### JWT
- **Library**: `jsonwebtoken ^9.0.2`
- **Config keys**: `http.jwtSecret`, `http.jwtPublicKey` (optional), `http.jwtVerifyOptions` / `http.jwtOptions`
- **Token claims**: `actor_id`, `actor_type`, `auth_identity_id`, `auth_provider`, `app_metadata`, `user_metadata`, `jti`
- **Implementation**: `packages/core/framework/src/http/middlewares/authenticate-middleware.ts`

### Session
- **Library**: `express-session ^1.17.3`
- **Session key**: `auth_context` stored in session object
- **Implementation**: `packages/core/framework/src/http/middlewares/authenticate-middleware.ts`

### API Key (Secret Key)
- **Format**: `sk_...` prefix; sent as `Authorization: Basic <base64(sk_...)>` (may or may not be base64-encoded)
- **Validation**: resolved via `IApiKeyModuleService.authenticate(normalizedToken)`
- **Actor type**: `"api-key"` (not the same as `"user"`)

---

## OpenTelemetry

- **Packages**: `@opentelemetry/api ^1.9.0`, `@opentelemetry/sdk-node ^0.218.0`, `@opentelemetry/sdk-trace-node ^2.0.0`, `@opentelemetry/resources ^2.0.0`, `@opentelemetry/instrumentation-pg ^0.52.0`
- **Integration point**: `TransactionOrchestrator.traceTransaction` — wraps distributed workflow execution
- **Implementation**: `packages/core/orchestration/src/transaction/transaction-orchestrator.ts`
- **Source**: `packages/deps/package.json`

---

## Config Module

All integration configuration is loaded via the `ConfigModule` resolved from the DI container:

```typescript
const { projectConfig: { http } } = req.scope.resolve<ConfigModule>(ContainerRegistrationKeys.CONFIG_MODULE)
```

Config keys used across integrations:
- `http.jwtSecret` — JWT signing secret
- `http.jwtPublicKey` — JWT public key (optional)
- `http.jwtVerifyOptions` / `http.jwtOptions` — JWT verify options

---

## Fulfillment / Payment / File / Notification / Tax

These modules (`packages/modules/fulfillment/`, `packages/modules/payment/`, `packages/modules/file/`, `packages/modules/notification/`, `packages/modules/tax/`) follow the same provider pattern as analytics:
- Abstract base class in `packages/core/utils/src/`
- Provider implementations in `packages/modules/providers/`
- Each provider registered by identifier in DI container

Provider implementations found under `packages/modules/providers/`.
