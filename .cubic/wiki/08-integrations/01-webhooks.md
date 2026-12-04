---
title: "Webhooks & Event Streaming"
wiki_page_id: "webhooks"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/trpc/server/webhook-router/router.ts](packages/trpc/server/webhook-router/router.ts)
- [packages/app-tests/e2e/webhooks/webhooks-crud.spec.ts](packages/app-tests/e2e/webhooks/webhooks-crud.spec.ts)
- [apps/remix/app/routes/_authenticated+/t.$teamUrl+/settings.webhooks.$id._index.tsx](apps/remix/app/routes/_authenticated+/t.%24teamUrl+/settings.webhooks.%24id._index.tsx)
- [apps/remix/app/routes/_authenticated+/t.$teamUrl+/settings.webhooks._index.tsx](apps/remix/app/routes/_authenticated+/t.%24teamUrl+/settings.webhooks._index.tsx)
- [packages/lib/server-only/webhooks/zapier/subscribe.ts](packages/lib/server-only/webhooks/zapier/subscribe.ts)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [apps/remix/app/components/general/webhook-logs-sheet.tsx](apps/remix/app/components/general/webhook-logs-sheet.tsx)
</details>

# Webhooks & Event Streaming

Webhooks allow Documenso to send real-time HTTP POST notifications to external URLs when specific events occur within the system. This system enables third-party integrations, such as Zapier or custom internal services, to react to document lifecycle changes automatically.

The event streaming architecture relies on background jobs to process and execute these calls asynchronously. Users manage webhooks through team settings, where they can define target URLs, specific event triggers, and security secrets for payload verification.

Sources: [ARCHITECTURE.md](ARCHITECTURE.md), [packages/trpc/server/webhook-router/router.ts](packages/trpc/server/webhook-router/router.ts)

## Core Architecture

The webhook system consists of a management API (via tRPC), a storage layer (Prisma/PostgreSQL), and an execution engine handled by background jobs. When a tracked event occurs, an internal job named `internal.execute-webhook` is triggered to perform the external HTTP call.

```mermaid
flowchart TD
    subgraph Documenso_App
        Trigger[System Event] --> Job[internal.execute-webhook]
        Router[tRPC Webhook Router] --> DB[(PostgreSQL)]
        Job --> DB
    end
    
    subgraph External_Services
        Job --> Endpoint[User Webhook URL]
        Job --> Zapier[Zapier Subscription]
    end
    
    DB -.-> Job
```

The diagram shows the flow from a system event to the background job that executes the webhook call to external endpoints.
Sources: [ARCHITECTURE.md:145-155](ARCHITECTURE.md#L145-L155), [packages/trpc/server/webhook-router/router.ts:51-60](packages/trpc/server/webhook-router/router.ts#L51-L60)

### Webhook Definition
A webhook entity in Documenso contains the following key configuration elements:
*  **Webhook URL**: The destination endpoint for HTTP POST requests.
*  **Event Triggers**: An array of `WebhookTriggerEvents` that activate the call.
*  **Secret**: An optional signing key used to secure the payload.
*  **Enabled Status**: A toggle to activate or deactivate the webhook without deleting it.

Sources: [packages/app-tests/e2e/webhooks/webhooks-crud.spec.ts:24-34](packages/app-tests/e2e/webhooks/webhooks-crud.spec.ts#L24-L34), [packages/trpc/server/webhook-router/router.ts:54-60](packages/trpc/server/webhook-router/router.ts#L54-L60)

## Event Triggers

Documenso supports several event types that can trigger a webhook call. These are defined by the `WebhookTriggerEvents` enum.

| Event Name | Description |
| :--- | :--- |
| `document.created` | Triggered when a new document is initially created. |
| `document.sent` | Triggered when a document is distributed to recipients. |
| `document.completed` | Triggered when all required recipients have signed the document. |

Sources: [packages/app-tests/e2e/webhooks/webhooks-crud.spec.ts:56, 178, 206](packages/app-tests/e2e/webhooks/webhooks-crud.spec.ts#L56)

## API Management

The `webhookRouter` handles all administrative tasks related to webhooks. It is located in `packages/trpc/server/webhook-router/router.ts`.

### tRPC Procedures
*  **getTeamWebhooks**: Retrieves all webhooks associated with the current team context.
*  **createWebhook**: Validates input and persists a new webhook to the database. It also captures a server event for analytics.
*  **editWebhook**: Updates existing webhook configurations.
*  **deleteWebhook**: Removes a webhook by ID.
*  **testWebhook**: Triggers a manual test event to verify the endpoint is reachable.

Sources: [packages/trpc/server/webhook-router/router.ts:25-115](packages/trpc/server/webhook-router/router.ts#L25-L115)

### Security and Permissions
Webhook operations are protected by the `authenticatedProcedure`. For team-based webhooks, the system verifies that the user has the `MANAGE_TEAM` permission before allowing creation or modification. This prevents unauthorized users or stale API tokens from managing sensitive integrations.

Sources: [packages/lib/server-only/webhooks/zapier/subscribe.ts:28-40](packages/lib/server-only/webhooks/zapier/subscribe.ts#L28-L40), [packages/trpc/server/webhook-router/router.ts:25](packages/trpc/server/webhook-router/router.ts#L25)

## Webhook Execution and Logs

Every time a webhook is triggered, the system records the attempt as a `WebhookCall`. This record includes the request body, response headers, status code, and execution status (`SUCCESS` or `FAILED`).

```mermaid
sequenceDiagram
    participant App as Documenso
    participant Job as Background Job
    participant Ext as External URL
    participant DB as Database

    App->>DB: Event Occurs
    App->>Job: Dispatch internal.execute-webhook
    Job->>DB: Fetch Webhook Config
    DB-->>Job: Config & Secret
    Job->>Ext: POST JSON Payload
    Ext-->>Job: HTTP Response (e.g., 200 OK)
    Job->>DB: Create WebhookCall Log
```

The sequence diagram illustrates the asynchronous nature of webhook execution and logging.
Sources: [ARCHITECTURE.md:145-155](ARCHITECTURE.md#L145-L155), [apps/remix/app/components/general/webhook-logs-sheet.tsx:40-60](apps/remix/app/components/general/webhook-logs-sheet.tsx#L40-L60)

### Monitoring Logs
Users can view logs in the web interface to troubleshoot failed deliveries. The `WebhookLogsSheet` component displays detailed information for each call, including:
1.  **Request Tab**: Shows the exact JSON payload sent by Documenso.
2.  **Response Tab**: Shows the raw response body and headers returned by the external server.
3.  **Resend Functionality**: Allows users to manually queue a specific past call for re-execution.

Sources: [apps/remix/app/components/general/webhook-logs-sheet.tsx:100-150](apps/remix/app/components/general/webhook-logs-sheet.tsx#L100-L150), [apps/remix/app/routes/_authenticated+/t.$teamUrl+/settings.webhooks.$id._index.tsx:85-115](apps/remix/app/routes/_authenticated+/t.$teamUrl+/settings.webhooks.$id._index.tsx#L85-L115)

## Third-Party Integrations (Zapier)

Documenso provides a specific `subscribeHandler` for Zapier integrations. This handler validates API tokens and verifies team management permissions before creating a webhook link for the external service.

*  **URL Validation**: The system uses `assertNotPrivateUrl` to ensure webhooks are not directed at internal or restricted network addresses.
*  **Token Verification**: API tokens used for Zapier are verified to ensure the holder still possesses `MANAGE_TEAM` rights at the time of subscription.

Sources: [packages/lib/server-only/webhooks/zapier/subscribe.ts:10-45](packages/lib/server-only/webhooks/zapier/subscribe.ts#L10-L45)

## Summary

Webhooks in Documenso provide a robust event streaming mechanism for automating document workflows. By combining tRPC-managed configurations with background job execution, the system ensures that external notifications are delivered reliably without impacting the performance of the main application. The detailed logging and resend capabilities provide developers with the necessary tools to maintain and debug complex integrations.

Sources: [ARCHITECTURE.md](ARCHITECTURE.md), [packages/trpc/server/webhook-router/router.ts](packages/trpc/server/webhook-router/router.ts)
