---
title: "Testing Strategy"
wiki_page_id: "testing-strategy"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/app-tests/playwright.config.ts](packages/app-tests/playwright.config.ts)
- [AGENTS.md](AGENTS.md)
- [packages/app-tests/package.json](packages/app-tests/package.json)
- [packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts](packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts)
- [packages/app-tests/e2e/templates/create-document-from-template.spec.ts](packages/app-tests/e2e/templates/create-document-from-template.spec.ts)
- [packages/app-tests/e2e/organisations/organisation-analytics.spec.ts](packages/app-tests/e2e/organisations/organisation-analytics.spec.ts)
</details>

# Testing Strategy

The Documenso testing strategy prioritizes high-value End-to-End (E2E) tests over granular unit testing for I/O-bound logic. The project uses Playwright as the primary driver for E2E and API testing, ensuring that critical user workflows and security boundaries are validated against a real database and server environment.

The strategy emphasizes testing behaviors rather than individual lines of code. It covers both "happy paths" (standard successful workflows) and "adversarial paths" (unauthorized access, malformed input, and expired tokens) to ensure system robustness.

Sources: [AGENTS.md:43-46](AGENTS.md#L43-L46), [packages/app-tests/playwright.config.ts:60-90](packages/app-tests/playwright.config.ts#L60-L90)

## Core Testing Principles

The project follows a set of strict mandates to maintain test quality and relevance:

*  **Avoid Mocks:** Tests must not use mocks for I/O operations. If a test requires a mock, it is converted into a Playwright E2E test against the real database.
*  **High Value Only:** Developers write few tests, but each must cover a significant behavior. Trivial code like getters or type-only changes do not receive tests.
*  **Falsifiability:** Every assertion must be capable of failing. Hard-coded assertions like `expect(true).toBe(true)` are prohibited.
*  **Tooling Splits:** Vitest is reserved exclusively for pure functions in `packages/lib` and `packages/signing`. All other logic is tested via Playwright.

Sources: [AGENTS.md:45-53](AGENTS.md#L45-L53)

## E2E Testing Architecture

E2E tests reside in `packages/app-tests` and target the `apps/remix` development server. The architecture relies on seeding the database before execution to create predictable test environments.

### Execution Flow

The following diagram illustrates the lifecycle of an E2E test execution:

```mermaid
flowchart TD
    Start[Start Test Command] --> Seed[Seed Database via Prisma]
    Seed --> Auth[API Sign-in Fixture]
    Auth --> Navigate[Navigate to UI Route]
    Navigate --> Interact[Interact with UI Elements]
    Interact --> DBCheck[Verify Database State via Prisma]
    DBCheck --> Assert[Final Assertion]
```

The flow ensures that tests start with a known state, perform actions, and verify both the UI and the underlying data persistence.
Sources: [packages/app-tests/e2e/templates/create-document-from-template.spec.ts:18-80](packages/app-tests/e2e/templates/create-document-from-template.spec.ts#L18-L80), [packages/app-tests/e2e/organisations/organisation-analytics.spec.ts:35-60](packages/app-tests/e2e/organisations/organisation-analytics.spec.ts#L35-L60)

### Key E2E Commands

| Command | Description |
| :--- | :--- |
| `npm run test:e2e` | Runs all E2E tests using `start-server-and-test`. |
| `npm run test:dev` | Runs a single E2E test against a running dev server (requires `CI=true`). |
| `npm run test-ui:dev` | Opens the Playwright UI for interactive test debugging. |

Sources: [AGENTS.md:5-9](AGENTS.md#L5-L9), [packages/app-tests/package.json:7-11](packages/app-tests/package.json#L7-L11)

## API Testing Strategy

API tests validate REST endpoints and tRPC procedures. These tests focus heavily on security, ensuring that tokens correctly authorize or block access to resources like documents and templates.

### Security and Authorization Mapping

API tests verify that users cannot access resources belonging to other teams or users. This is implemented by seeding two distinct users/teams and attempting cross-access.

```mermaid
sequenceDiagram
    participant UserA as "User A (Owner)"
    participant UserB as "User B (Attacker)"
    participant API as "API v1 Endpoint"
    participant DB as "Database"

    UserA->>DB: Create Document A
    UserB->>API: GET /api/v1/documents/{DocA_ID}
    API->>DB: Query Document A
    DB-->>API: Return Document A
    API->>API: Validate Ownership (UserB != Owner)
    API--xUserB: 404 Not Found / 401 Unauthorized
```

API tests utilize mapping functions such as `mapSecondaryIdToDocumentId` to interact with endpoints using the external ID format.
Sources: [packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts:20-50](packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts#L20-L50), [packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts:500-550](packages/app-tests/e2e/api/v1/test-unauthorized-api-access.spec.ts#L500-L550)

## Playwright Configuration

The Playwright configuration is optimized for both speed and stability, utilizing parallel execution for API tests and core-based worker calculation for UI tests.

### Configuration Parameters

| Option | Value / Logic | Description |
| :--- | :--- | :--- |
| `fullyParallel` | `true` | Runs all tests in a file in parallel. |
| `workers` | `calculateWorkers()` | Dynamically assigns workers based on CPU (max 6 for UI). |
| `retries` | `CI ? 4 : 1` | Increases retries in CI environments to handle flakiness. |
| `actionTimeout` | `15_000` | Max time for UI actions like clicks. |
| `storageState` | `__disable_animations` | Injects a cookie to disable CSS animations for stable snapshots. |

Sources: [packages/app-tests/playwright.config.ts:7-58](packages/app-tests/playwright.config.ts#L7-L58)

### Test Projects

Tests are categorized into projects to manage execution requirements:
*  **api:** Matches `e2e/api/**/*.spec.ts`. Runs with up to 10 workers.
*  **license:** Matches `e2e/license/**/*.spec.ts`. Runs with 1 worker due to shared license file dependencies.
*  **ui:** Matches all other UI tests. Uses calculated workers based on system resources.

Sources: [packages/app-tests/playwright.config.ts:63-90](packages/app-tests/playwright.config.ts#L63-L90)

## Data Seeding for Tests

Tests use specialized seeding scripts to generate complex data structures without manual UI interaction. This ensures consistency across test runs.

*  **seedUser:** Creates a base user and organisation.
*  **seedBlankTemplate:** Generates a template with configurable visibility and types.
*  **seedTeam:** Creates a team with a specific number of members and roles.
*  **seedAnalyticsDocument:** Creates documents with specific `sentAt` and `completedAt` timestamps for analytics testing.

Sources: [packages/app-tests/e2e/templates/create-document-from-template.spec.ts:25-30](packages/app-tests/e2e/templates/create-document-from-template.spec.ts#L25-L30), [packages/app-tests/e2e/organisations/organisation-analytics.spec.ts:160-185](packages/app-tests/e2e/organisations/organisation-analytics.spec.ts#L160-L185)

The Documenso testing strategy ensures that every release maintains high security standards and functional integrity by treating the entire stack as a single testable unit, minimizing reliance on unstable mocks and maximizing coverage of real-world user behaviors.
