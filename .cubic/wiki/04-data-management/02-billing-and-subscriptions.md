---
title: "Billing & Subscriptions"
wiki_page_id: "billing-and-subscriptions"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.billing.tsx](apps/remix/app/routes/_authenticated+/o.%24orgUrl.settings.billing.tsx)
- [packages/trpc/server/enterprise-router/sync-subscription.ts](packages/trpc/server/enterprise-router/sync-subscription.ts)
- [packages/trpc/server/enterprise-router/manage-subscription.ts](packages/trpc/server/enterprise-router/manage-subscription.ts)
- [packages/trpc/server/enterprise-router/create-subscription.ts](packages/trpc/server/enterprise-router/create-subscription.ts)
- [apps/remix/app/components/general/billing-plans.tsx](apps/remix/app/components/general/billing-plans.tsx)
- [apps/remix/app/components/tables/user-billing-organisations-table.tsx](apps/remix/app/components/tables/user-billing-organisations-table.tsx)
- [packages/app-tests/e2e/api/v1/organisation-rate-limits.spec.ts](packages/app-tests/e2e/api/v1/organisation-rate-limits.spec.ts)
</details>

# Billing & Subscriptions

The Billing & Subscriptions module manages the lifecycle of organizational plans, payments, and usage quotas within Documenso. It integrates with Stripe to provide subscription management, invoice tracking, and automated synchronization of billing states. This system ensures that organizations operate within their defined limits and provides a user interface for upgrading or managing current commitments.

This module is restricted to users with the `MANAGE_BILLING` permission within an organization. It supports multiple plan tiers, including Free, Individual, Team, and Platform plans, which can be billed on a monthly or yearly basis.

Sources: [apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.billing.tsx:57](apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.billing.tsx#L57), [apps/remix/app/components/dialogs/organisation-create-dialog.tsx:288-305](apps/remix/app/components/dialogs/organisation-create-dialog.tsx#L288-L305), [packages/trpc/server/enterprise-router/sync-subscription.ts:40-44](packages/trpc/server/enterprise-router/sync-subscription.ts#L40-L44)

## Subscription Lifecycle and State

Subscriptions exist in several states determined by Stripe and synchronized to the internal database. The system handles active, past due, and inactive states, providing feedback to users when payment information requires updates.

### Subscription Statuses

| Status | Description | UI Representation |
| :--- | :--- | :--- |
| `ACTIVE` | The subscription is current and paid. | Default Badge / Active Plan Message |
| `PAST_DUE` | A payment attempt failed; requires user action. | Warning Badge / Past Due Message |
| `INACTIVE` | The subscription has lapsed or been cancelled. | Neutral Badge / Inactive Plan Message |
| `FREE` | The organization is not on a paid tier. | Neutral Badge |

Sources: [apps/remix/app/components/tables/user-billing-organisations-table.tsx:25-45](apps/remix/app/components/tables/user-billing-organisations-table.tsx#L25-L45), [apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.billing.tsx:142-160](apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.billing.tsx#L142-L160)

### Synchronization Logic

The application performs eager synchronization when a user returns from a successful Stripe checkout session. This mitigates delays in webhook delivery by manually triggering a sync operation via the `syncSubscription` mutation.

```mermaid
sequenceDiagram
    participant User as User Browser
    participant App as Remix App
    participant TRPC as tRPC Router
    participant Stripe as Stripe API
    participant DB as Database

    User->>App: Return from Checkout (?success=true)
    App->>TRPC: syncSubscription({ organisationId })
    TRPC->>Stripe: Fetch Customer Subscription
    Stripe-->>TRPC: Subscription Data
    TRPC->>DB: Update Subscription Status
    DB-->>TRPC: Confirmation
    TRPC-->>App: Sync Complete
    App->>App: Clear success param & Invalidate cache
```

The diagram shows the eager sync flow triggered by a successful checkout redirect to ensure the UI reflects the new subscription state immediately.
Sources: [apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.billing.tsx:43-64](apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.billing.tsx#L43-L64), [packages/trpc/server/enterprise-router/sync-subscription.ts:54-65](packages/trpc/server/enterprise-router/sync-subscription.ts#L54-L65)

## Usage Quotas and Rate Limiting

The billing system enforces organizational limits across three primary counters: API requests, documents created, and emails sent. These are implemented as two distinct enforcement stages: windowed rate limits and monthly quotas.

### Enforcement Stages

1.  **Windowed Rate Limits**: Restricts the number of actions within a short time frame (e.g., 5 requests per minute). This prevents bursts from overloading the system.
2.  **Monthly Quotas**: Restricts the total volume of actions within a billing period (e.g., 5 documents per month for Free plans). A quota of `0` acts as a hard block, while `null` represents unlimited usage.

Sources: [packages/app-tests/e2e/api/v1/organisation-rate-limits.spec.ts:13-33](packages/app-tests/e2e/api/v1/organisation-rate-limits.spec.ts#L13-L33), [packages/app-tests/e2e/api/v1/organisation-rate-limits.spec.ts:168-180](packages/app-tests/e2e/api/v1/organisation-rate-limits.spec.ts#L168-L180)

### Quota Behavior Logic

- **Unlimited (null)**: Actions are never blocked but are still recorded in usage statistics.
- **Hard Block (0)**: Actions are blocked immediately before the counter increments.
- **Limited (>0)**: The counter increments *before* the check. If the new value exceeds the quota, the request is rejected with a `429 Too Many Requests` status.

Sources: [packages/app-tests/e2e/api/v1/organisation-rate-limits.spec.ts:123-145](packages/app-tests/e2e/api/v1/organisation-rate-limits.spec.ts#L123-L145)

## Subscription Management Workflows

Users manage their billing through dedicated tRPC routes that interface with Stripe's Checkout and Customer Portal systems.

### Creating a Subscription
When a user selects a plan, the system verifies the organization's billing permissions and ensures a Stripe `customerId` exists. If the ID is missing, the system creates a new Stripe customer using the organization owner's details. It then generates a redirect URL to the Stripe Checkout session.

Sources: [packages/trpc/server/enterprise-router/create-subscription.ts:36-74](packages/trpc/server/enterprise-router/create-subscription.ts#L36-L74)

### Managing Existing Subscriptions
For existing subscribers, the `manageSubscription` route generates a link to the Stripe Customer Portal. This allows users to update payment methods, view invoices, or change plan tiers.

```mermaid
flowchart TD
    A[User clicks 'Manage Billing'] --> B{Has Manage Permission?}
    B -- No --> C[Hide Action]
    B -- Yes --> D{Billing Enabled?}
    D -- No --> E[Throw Error]
    D -- Yes --> F{Stripe Customer Exists?}
    F -- No --> G[Create Stripe Customer]
    G --> H[Update DB with customerId]
    F -- Yes --> I[Request Portal Session]
    H --> I
    I --> J[Return Redirect URL]
    J --> K[User Redirected to Stripe Portal]
```

The flow ensures that any organizational action regarding billing is authorized and that the external Stripe customer mapping is valid before redirection.
Sources: [packages/trpc/server/enterprise-router/manage-subscription.ts:25-83](packages/trpc/server/enterprise-router/manage-subscription.ts#L25-L83), [apps/remix/app/components/tables/user-billing-organisations-table.tsx:81-89](apps/remix/app/components/tables/user-billing-organisations-table.tsx#L81-L89)

## Billing Component Architecture

The UI utilizes several specialized components to handle billing data:

- **BillingPlans**: Displays available products, prices (monthly/yearly), and features. It allows users to upgrade their current organization or create a new one with the selected plan.
- **OrganisationBillingPortalButton**: Triggers the redirect to Stripe for self-service management.
- **OrganisationBillingInvoicesTable**: Lists historical invoices for the organization.
- **UserBillingOrganisationsTable**: Provides a summary of all organizations where the current user has billing management rights, displaying their subscription status (Active, Past Due, Free, etc.).

Sources: [apps/remix/app/components/general/billing-plans.tsx:37-90](apps/remix/app/components/general/billing-plans.tsx#L37-L90), [apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.billing.tsx:173-178](apps/remix/app/routes/_authenticated+/o.$orgUrl.settings.billing.tsx#L173-L178), [apps/remix/app/components/tables/user-billing-organisations-table.tsx:21-65](apps/remix/app/components/tables/user-billing-organisations-table.tsx#L21-L65)

## Conclusion

Billing & Subscriptions provides the infrastructure for monetizing Documenso through Stripe integration and strict usage enforcement. By combining real-time synchronization with persistent usage quotas, the system ensures organizational compliance with plan limits while offering a streamlined experience for payment management and scaling.
