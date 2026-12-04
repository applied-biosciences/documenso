---
title: "Rate Limiting"
wiki_page_id: "rate-limiting"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/lib/server-only/rate-limit/rate-limits.ts](packages/lib/server-only/rate-limit/rate-limits.ts)
- [packages/lib/server-only/rate-limit/rate-limit.ts](packages/lib/server-only/rate-limit/rate-limit.ts)
- [packages/lib/server-only/rate-limit/check-organisation-rate-limits.ts](packages/lib/server-only/rate-limit/check-organisation-rate-limits.ts)
- [packages/app-tests/e2e/api/v1/organisation-rate-limits.spec.ts](packages/app-tests/e2e/api/v1/organisation-rate-limits.spec.ts)
- [packages/app-tests/e2e/api/v2/organisation-rate-limits.spec.ts](packages/app-tests/e2e/api/v2/organisation-rate-limits.spec.ts)
- [packages/lib/universal/quota-usage.test.ts](packages/lib/universal/quota-usage.test.ts)
- [apps/remix/app/components/general/rate-limit-array-input.tsx](apps/remix/app/components/general/rate-limit-array-input.tsx)
</details>

# Rate Limiting

The Rate Limiting system protects Documenso infrastructure by enforcing request boundaries at both global and organizational levels. It prevents resource exhaustion and mitigates potential abuse by restricting the frequency of specific actions such as authentication attempts, API calls, and document operations.

The system employs a multi-tiered approach using windowed rate limits and monthly quotas. Windowed limits track short-term bursts (e.g., requests per minute), while monthly quotas manage long-term resource consumption (e.g., total documents created per month). Enforcement occurs via bucketed counters persisted in the database, allowing for distributed limiting across multiple application instances.

Sources: [packages/lib/server-only/rate-limit/rate-limit.ts](packages/lib/server-only/rate-limit/rate-limit.ts), [packages/app-tests/e2e/api/v1/organisation-rate-limits.spec.ts:13-33](packages/app-tests/e2e/api/v1/organisation-rate-limits.spec.ts#L13-L33)

## Core Architecture

The rate limiting logic resides in `packages/lib/server-only/rate-limit/`. It uses a "fail-open" strategy where requests proceed if the database check fails, ensuring that infrastructure issues do not block user access.

### Global vs. Organisation Limiting

The system distinguishes between two primary enforcement layers:
1.  **Global Limits:** Applied per IP address to protect public endpoints (e.g., login, signup).
2.  **Organisation Limits:** Applied per Organisation ID to enforce subscription-based boundaries on API usage, document creation, and email distribution.

Sources: [packages/lib/server-only/rate-limit/rate-limit.ts:167-175](packages/lib/server-only/rate-limit/rate-limit.ts#L167-L175), [packages/app-tests/e2e/api/v1/organisation-rate-limits.spec.ts:49-55](packages/app-tests/e2e/api/v1/organisation-rate-limits.spec.ts#L49-L55)

### Rate Limit Components

| Component | Description |
| :--- | :--- |
| `createRateLimit` | Factory function that initializes a rate limiter with specific actions, maximum counts, and time windows. |
| `Windowed Limits` | Short-term restrictions using bucketed time intervals (seconds, minutes, hours, days). |
| `Monthly Quotas` | Long-term usage caps enforced via the `OrganisationMonthlyStat` model. |
| `RateLimit Check` | Atomic database operation that increments counters and determines if the limit is exceeded. |

Sources: [packages/lib/server-only/rate-limit/rate-limit.ts:65-70](packages/lib/server-only/rate-limit/rate-limit.ts#L65-L70), [packages/app-tests/e2e/api/v1/organisation-rate-limits.spec.ts:17-25](packages/app-tests/e2e/api/v1/organisation-rate-limits.spec.ts#L17-L25)

## Implementation Logic

The system buckets time intervals based on the configured window. A request is allowed if the current bucket's count is less than or equal to the maximum allowed.

```mermaid
flowchart TD
    Start[Request Received] --> Bypass{Bypass Enabled?}
    Bypass -- Yes --> Allow[Allow Request]
    Bypass -- No --> GetBucket[Calculate Time Bucket]
    GetBucket --> Increment[Increment DB Counter]
    Increment --> CheckLimit{Count > Max?}
    CheckLimit -- Yes --> Reject[Return 429 Error]
    CheckLimit -- No --> Allowed[Allow Request]
    Reject --> Headers[Add X-RateLimit Headers]
```

The flowchart describes the request evaluation process, from checking bypass configurations to atomic counter increments and final decision logic.

Sources: [packages/lib/server-only/rate-limit/rate-limit.ts:74-130](packages/lib/server-only/rate-limit/rate-limit.ts#L74-L130)

### Time Bucketing
The `getBucket` function aligns the current timestamp to the epoch-aligned start of the window. For a 1-minute window, a request at `12:00:45` falls into the `12:00:00` bucket.
Sources: [packages/lib/server-only/rate-limit/rate-limit.ts:58-63](packages/lib/server-only/rate-limit/rate-limit.ts#L58-L63)

### Quota Enforcement
Monthly quotas use `isQuotaExceeded` logic to compare current usage against a fixed limit.
- **Null Quota:** Unlimited usage.
- **Zero Quota:** Hard block (always exceeded).
- **Usage >= Boundary:** Access denied.

Sources: [packages/lib/universal/quota-usage.test.ts:13-26](packages/lib/universal/quota-usage.test.ts#L13-L26)

## Configuration and Tiers

Rate limits are defined in `rate-limits.ts` and categorized into tiers based on the criticality of the action.

### Authentication Limits (Tier 1 - Critical)
These endpoints trigger emails and have strict limits to prevent spam and cost escalation.
- `auth.signup`: 3 requests per 3 hours.
- `auth.forgot-password`: 3 requests per 1 hour (Global max 20).
- `auth.resend-verify-email`: 3 requests per 1 hour (Global max 20).

### API and Operations (Tier 4 - Standard)
- `api.v1` / `api.v2`: 1000 requests per 1 minute.
- `api.trpc`: 100 requests per 1 minute.
- `api.file-upload`: 20 requests per 1 minute.

Sources: [packages/lib/server-only/rate-limit/rate-limits.ts:3-120](packages/lib/server-only/rate-limit/rate-limits.ts#L3-L120)

## Organisation Rate Limit Headers

When an organization-level limit is tripped, the system throws an `AppError` with the code `TOO_MANY_REQUESTS`. This error includes specific headers to inform the client of the restriction.

| Header | Description |
| :--- | :--- |
| `X-RateLimit-Limit` | The maximum number of requests allowed in the window. |
| `X-RateLimit-Remaining` | Remaining requests (set to 0 when limited). |
| `X-RateLimit-Reset` | UTC timestamp (seconds) when the current window resets. |
| `Retry-After` | Seconds to wait before retrying. |

Sources: [packages/lib/server-only/rate-limit/check-organisation-rate-limits.ts:31-41](packages/lib/server-only/rate-limit/check-organisation-rate-limits.ts#L31-L41)

## User Interface for Rate Limits

Administrators manage rate limit windows through the `RateLimitArrayInput` component. This component enforces validation rules for defining custom limits:
- **Window Format:** Must match the regex `^\d+[smhd]$` (e.g., 5m, 1h).
- **Uniqueness:** Each window within a set must be unique.
- **Minimum Value:** The maximum request count must be greater than 0.

Sources: [apps/remix/app/components/general/rate-limit-array-input.tsx:13-50](apps/remix/app/components/general/rate-limit-array-input.tsx#L13-L50)

## Testing and Verification

The system is verified using E2E tests that simulate burst traffic to trigger 429 responses.

```mermaid
sequenceDiagram
    participant Test as "E2E Test Runner"
    participant API as "API Server"
    participant DB as "Database"
    
    Test->>API: GET /api/v2/envelope (Request 1-4)
    API->>DB: Upsert counter
    DB-->>API: Count OK
    API-->>Test: 200 OK
    
    Test->>API: GET /api/v2/envelope (Request 5)
    API->>DB: Upsert counter
    DB-->>API: Count > Max
    API-->>Test: 429 Too Many Requests
```

This diagram illustrates the sequence of requests during a windowed limit test, showing the transition from successful requests to a rate-limited response once the threshold is crossed.

Sources: [packages/app-tests/e2e/api/v2/organisation-rate-limits.spec.ts:383-410](packages/app-tests/e2e/api/v2/organisation-rate-limits.spec.ts#L383-L410)

The rate limiting system ensures service stability by combining IP-based protection for public routes with granular, subscription-aware limits for organizational data and API usage. By persisting state in the database, it maintains consistent enforcement across horizontally scaled environments.
