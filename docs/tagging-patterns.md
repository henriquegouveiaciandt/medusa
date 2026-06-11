# Tagging / Analytics Patterns

This codebase has analytics/tracking infrastructure at two distinct layers:
1. **Backend analytics module** — server-side event tracking via pluggable providers
2. **Documentation site analytics** — frontend tracking in `www/packages/docs-ui/` (not the admin dashboard)

The **admin dashboard** (`packages/admin/dashboard/`) has no direct analytics/tracking calls — it does not integrate Segment, PostHog, or any other tracking library directly.

---

## 1. Backend Analytics Module

**Location**: `packages/modules/analytics/`

### Architecture

- `AnalyticsService` (`packages/modules/analytics/src/services/analytics-service.ts`) — top-level service exposed to the rest of the application
- `AnalyticsProviderService` (`packages/modules/analytics/src/services/provider-service.ts`) — resolves the registered provider from the DI container
- Exactly one provider must be configured per Analytics Module instance

### Methods

```typescript
// Track an event
await analyticsService.track(data: TrackAnalyticsEventDTO): Promise<void>

// Identify an actor or group
await analyticsService.identify(data: IdentifyAnalyticsEventDTO): Promise<void>
```

### Event Shapes

**Track event** (`packages/core/types/src/analytics/mutations.ts`):

```typescript
interface TrackAnalyticsEventDTO {
  event: string                         // event name (required)
  actor_id?: string                     // actor performing the event
  group?: {
    type?: string                       // e.g. "organization"
    id?: string
  }
  properties?: Record<string, any>      // provider-specific properties
}
```

**Identify actor**:

```typescript
interface IdentifyActorDTO {
  actor_id: string
  properties?: Record<string, any>
}
```

**Identify group**:

```typescript
interface IdentifyGroupDTO {
  group: {
    type: string
    id: string
  }
  actor_id?: string
  properties?: Record<string, any>
}
```

`IdentifyAnalyticsEventDTO = IdentifyActorDTO | IdentifyGroupDTO` — either `actor_id` or `group` must be present.

### Error Handling

Both `track()` and `identify()` on `AnalyticsService` wrap provider errors in `MedusaError.Types.UNEXPECTED_STATE`:

```typescript
throw new MedusaError(
  MedusaError.Types.UNEXPECTED_STATE,
  `Error tracking event for ${data.event}: ${error.message}`
)
```

### Shutdown

`AnalyticsService.__hooks.onApplicationShutdown` calls `analyticsProviderService_.shutdown()` to flush data before process exit.

---

## 2. Provider Implementations

### Local Analytics Provider (`analytics-local`)

- **Package**: `packages/modules/providers/analytics-local/src/services/local-analytics.ts`
- **Identifier**: `"analytics-local"`
- **Behavior**: Logs via `logger.debug()` — no external calls
- **Used in**: development / testing

### PostHog Analytics Provider (`analytics-posthog`)

- **Package**: `packages/modules/providers/analytics-posthog/src/services/posthog-analytics.ts`
- **Identifier**: `"analytics-posthog"`
- **Library**: `posthog-node`
- **Default host**: `https://eu.i.posthog.com`
- **Config keys**: `posthogEventsKey` (required), `posthogHost` (optional)

**PostHog track mapping**:
```typescript
this.client_.capture({
  event: data.event,
  distinctId: data.actor_id,         // required
  properties: data.properties,
  groups: data.group?.id
    ? { [data.group.type!]: data.group.id }
    : undefined,
})
```

**PostHog identify mapping**:
```typescript
// Group identify
this.client_.groupIdentify({ groupKey, groupType, properties, distinctId })
// Actor identify
this.client_.identify({ distinctId: data.actor_id, properties })
```

---

## 3. Documentation Site Analytics (www/)

**Not part of the admin dashboard or backend.** Lives only in `www/packages/docs-ui/`.

**File**: `www/packages/docs-ui/src/providers/Analytics/index.tsx`

**Libraries used:**
- **PostHog** (`posthog-js`) — default tracker
- **Segment** (via `useSegmentAnalytics` hook in `./providers/segment`)
- **Reo.dev** (via `useReoDevAnalytics` hook)

**TrackedEvent shape:**

```typescript
type TrackedEvent = {
  event: string
  options?: Record<string, unknown>
  callback?: () => void
  tracker?: "segment" | "posthog" | Array<"segment" | "posthog">
}
```

**Tracking call pattern:**

```typescript
const { track } = useAnalytics()
track({
  event: {
    event: "event_name",
    options: { url: pathname, label: document.title, os: window.navigator.userAgent },
    tracker: "posthog",             // or "segment" or array; defaults to "posthog"
  }
})
```

**PostHog identity** (docs site only): resolves `mc_cloud_user_id` and `mc_cloud_org_id` from cookies, then calls `posthog.identify(userId)` and `posthog.group("organization", orgId)`.

**Queue behavior**: `track()` queues events and processes them asynchronously in batches of 5 with 10ms delay between batches. Callbacks fire immediately before queuing.

---

## 4. Admin Dashboard — No Tracking

The admin dashboard (`packages/admin/dashboard/`) does **not** contain any analytics tracking calls. There is no Segment, PostHog, Mixpanel, or similar library imported in dashboard source files. The `AnalyticsProvider` and `useAnalytics` hook from `www/packages/docs-ui/` are not used in the dashboard.

If tracking is to be added to the admin dashboard, the team should establish patterns before implementing — no existing infrastructure to model from within the dashboard itself.
