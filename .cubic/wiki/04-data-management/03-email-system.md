---
title: "Email System & Transports"
wiki_page_id: "email-system"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [packages/email/mailer.ts](packages/email/mailer.ts)
- [packages/email/preview/app/lib/templates.tsx](packages/email/preview/app/lib/templates.tsx)
- [packages/ui/primitives/template-flow/add-template-settings.tsx](packages/ui/primitives/template-flow/add-template-settings.tsx)
- [packages/prisma/seed/analytics-seed.ts](packages/prisma/seed/analytics-seed.ts)
- [README.md](README.md)
</details>

# Email System & Transports

The Email System handles the generation and delivery of transactional messages to users and recipients. It utilizes [React Email](https://react.email/) for template design and a swappable transport layer to support various delivery providers such as SMTP, Resend, and MailChannels.

Sources: [ARCHITECTURE.md:65](ARCHITECTURE.md#L65), [README.md:126](README.md#L126)

## Architecture and Transports

The system employs a strategy pattern to select a delivery transport based on environment variables. This allows the application to adapt to different hosting environments and service providers without changing the core business logic.

```mermaid
flowchart TD
    Core[Email Core] --> Strategy{Transport Strategy}
    Strategy --> SMTP[SMTP Auth / API]
    Strategy --> Resend[Resend API]
    Strategy --> MC[MailChannels]
    SMTP --> Provider[External Provider]
    Resend --> Provider
    MC --> Provider
```

The diagram shows the email delivery flow from the core logic through the transport strategy to external providers.
Sources: [ARCHITECTURE.md:195-207](ARCHITECTURE.md#L195-L207)

### Supported Transports

The primary transport is configured via the `NEXT_PRIVATE_SMTP_TRANSPORT` environment variable.

| Transport | Description | Env Value |
| :--- | :--- | :--- |
| **SMTP Auth** | Standard SMTP using credentials | `smtp-auth` |
| **SMTP API** | SMTP delivery via API key | `smtp-api` |
| **Resend** | Delivery through the Resend API | `resend` |
| **MailChannels** | Specialized delivery for serverless environments | `mailchannels` |

Sources: [ARCHITECTURE.md:200-207](ARCHITECTURE.md#L200-L207), [ARCHITECTURE.md:297](ARCHITECTURE.md#L297)

## Background Job Integration

Emails are typically dispatched asynchronously through background jobs to prevent blocking the main request thread. The system identifies specific triggers, such as document creation or signing requests, and queues the corresponding email job.

```mermaid
sequenceDiagram
    participant App as Application Logic
    participant Jobs as Job Provider
    participant Mailer as Email Mailer
    App->>Jobs: triggerJob(email_name, payload)
    Jobs->>Mailer: Process Job
    Mailer->>Mailer: Render React Email Template
    Mailer->>Mailer: Deliver via Selected Transport
```

This sequence illustrates how application triggers lead to asynchronous email delivery.
Sources: [ARCHITECTURE.md:154-180](ARCHITECTURE.md#L154-L180)

### Key Email Jobs
*  `send.signing.requested.email`: Sends an invitation to sign a document.
*  `send-confirmation-email`: Handles user email verification.
*  `send-recipient-signed-email`: Notifies the owner when a recipient signs.
*  `send-document-cancelled-emails`: Informs recipients of document cancellation.
*  `send-rejection-emails`: Notifies parties when a document is rejected.

Sources: [ARCHITECTURE.md:172-180](ARCHITECTURE.md#L172-L180)

## Email Templates

Templates are defined using React components located in `packages/email/templates/`. A centralized registry maps these components to human-readable names and editable preview fields.

### Template Categorization

Templates are organized into logical groups based on their purpose in the signing workflow:

| Group | Templates Included |
| :--- | :--- |
| **Documents** | `document-invite`, `document-completed`, `document-reminder`, `document-cancel` |
| **Recipients** | `recipient-signed`, `recipient-expired`, `recipient-removed` |
| **Account** | `confirm-email`, `forgot-password`, `reset-password`, `access-auth-2fa` |
| **Organisations** | `organisation-invite`, `organisation-join`, `organisation-limit-alert` |

Sources: [packages/email/preview/app/lib/templates.tsx:64-307](packages/email/preview/app/lib/templates.tsx#L64-L307)

### Template Parameters
Common fields used across templates include:
*  `inviterName`: The name of the user sending the document.
*  `documentName`: The title of the PDF document.
*  `role`: The recipient's role (e.g., SIGNER, VIEWER, APPROVER).
*  `customBody`: Optional custom message provided by the sender.

Sources: [packages/email/preview/app/lib/templates.tsx:42-60](packages/email/preview/app/lib/templates.tsx#L42-L60), [packages/email/preview/app/lib/templates.tsx:96-103](packages/email/preview/app/lib/templates.tsx#L96-L103)

## User and Template Configuration

Senders can configure specific email behavior at the template or document level. These settings determine which events trigger automated notifications.

### Email Settings Schema
The `ZDocumentEmailSettingsSchema` governs the following configuration options:
*  `recipientSigningRequest`: Toggles initial signing request emails.
*  `recipientRemoved`: Toggles notifications for recipient removal.
*  `recipientSigned`: Notifies the owner upon recipient signature.
*  `documentCompleted`: Notifies all parties when the workflow finishes.
*  `documentDeleted`: Notifies recipients if a pending document is deleted.

Sources: [packages/ui/primitives/template-flow/add-template-settings.tsx:109-110](packages/ui/primitives/template-flow/add-template-settings.tsx#L109-L110), [packages/ui/primitives/template-flow/add-template-settings.tsx:432-466](packages/ui/primitives/template-flow/add-template-settings.tsx#L432-L466)

### Enterprise Sender Branding
In enterprise configurations, organizations can verify custom domains and select specific email senders from the `meta.emailId` field to maintain consistent branding.

Sources: [packages/ui/primitives/template-flow/add-template-settings.tsx:378-408](packages/ui/primitives/template-flow/add-template-settings.tsx#L378-L408)

## Analytics and Auditing

The email system integrates with the document audit trail. A `DOCUMENT_SENT` audit log is created when a document is successfully dispatched to recipients.

Sources: [packages/prisma/seed/analytics-seed.ts:515-528](packages/prisma/seed/analytics-seed.ts#L515-L528)

### Verification Logic
Seeding and analytics scripts verify email delivery by checking for:
1.  `DOCUMENT_SENT` logs in the `DocumentAuditLog` table.
2.  `SendStatus.SENT` flags on individual recipient records.

Sources: [packages/prisma/seed/analytics-seed.ts:36](packages/prisma/seed/analytics-seed.ts#L36), [packages/prisma/seed/analytics-seed.ts:510-528](packages/prisma/seed/analytics-seed.ts#L510-L528)

## Conclusion

The Email System & Transports module provides a flexible and scalable infrastructure for communication within the document signing workflow. By separating template rendering from the delivery transport and utilizing a background job architecture, the system ensures high reliability and a consistent user experience across different deployment environments.
