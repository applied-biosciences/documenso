---
title: "Document & Envelope Management"
wiki_page_id: "document-management"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [packages/trpc/server/envelope-router/use-envelope.ts](packages/trpc/server/envelope-router/use-envelope.ts)
- [packages/app-tests/e2e/envelope-editor-v2/envelope-save-as-template.spec.ts](packages/app-tests/e2e/envelope-editor-v2/envelope-save-as-template.spec.ts)
- [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts)
- [packages/app-tests/e2e/envelopes/envelope-contents-inserted-on-send.spec.ts](packages/app-tests/e2e/envelopes/envelope-contents-inserted-on-send.spec.ts)
- [packages/app-tests/e2e/envelope-editor-v2/envelope-actions.spec.ts](packages/app-tests/e2e/envelope-editor-v2/envelope-actions.spec.ts)
- [packages/app-tests/e2e/templates/create-document-from-template.spec.ts](packages/app-tests/e2e/templates/create-document-from-template.spec.ts)
</details>

# Document & Envelope Management

Document & Envelope Management provides the core infrastructure for creating, organizing, and distributing electronic documents for signature. It utilizes an "Envelope" abstraction, which acts as a container for one or more PDF items, recipients, and cryptographic fields. Sources: [ARCHITECTURE.md:10-15](ARCHITECTURE.md#L10-L15), [packages/trpc/server/envelope-router/use-envelope.ts:32-45](packages/trpc/server/envelope-router/use-envelope.ts#L32-L45)

This system supports both one-off document workflows and reusable templates. Users manage these entities through a tRPC-based API (V2) that handles document normalization, storage provider abstraction, and asynchronous job triggers for signing and distribution. Sources: [ARCHITECTURE.md:120-135](ARCHITECTURE.md#L120-L135), [packages/trpc/server/envelope-router/use-envelope.ts:145-160](packages/trpc/server/envelope-router/use-envelope.ts#L145-L160)

## Core Architecture and Data Flow

The management logic follows a tiered architecture where a Hono server mounts tRPC routers. These routers interact with server-only library functions to perform database operations via Prisma and file operations through swappable storage providers. Sources: [ARCHITECTURE.md:15-30](ARCHITECTURE.md#L15-L30), [ARCHITECTURE.md:215-225](ARCHITECTURE.md#L215-L225)

### Document Signing Lifecycle

The signing flow moves from initial upload to a finalized, sealed PDF. The following diagram illustrates the transition from a draft state to a distributed and eventually sealed document.

```mermaid
flowchart TD
    A[Upload PDF] --> B[Create Envelope/Draft]
    B --> C[Add Recipients & Fields]
    C --> D[Add Contents: Shapes/Text]
    D --> E{Distribute?}
    E -- Yes --> F[Insert Contents into PDF]
    F --> G[Update Status: PENDING]
    G --> H[Email Job: Notify Signers]
    H --> I[Recipient Signs]
    I --> J[Seal Document Job]
    J --> K[Final Signed PDF]
    K --> L[Update Status: COMPLETED]
```

Sources: [ARCHITECTURE.md:235-255](ARCHITECTURE.md#L235-L255), [packages/app-tests/e2e/envelopes/envelope-contents-inserted-on-send.spec.ts:135-155](packages/app-tests/e2e/envelopes/envelope-contents-inserted-on-send.spec.ts#L135-L155)

## Envelope and Template Operations

The system distinguishes between `DOCUMENT` and `TEMPLATE` types within the `Envelope` model. Templates serve as blueprints, allowing users to pre-define recipients and fields for repeated use. Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-save-as-template.spec.ts:125-140](packages/app-tests/e2e/envelope-editor-v2/envelope-save-as-template.spec.ts#L125-L140), [packages/trpc/server/envelope-router/use-envelope.ts:47-60](packages/trpc/server/envelope-router/use-envelope.ts#L47-L60)

### Creating Documents from Templates
The `useEnvelope` procedure facilitates generating a new document draft from an existing template. It allows overriding template defaults with custom document data and specific recipient information. Sources: [packages/trpc/server/envelope-router/use-envelope.ts:110-140](packages/trpc/server/envelope-router/use-envelope.ts#L110-L140)

| Feature | Description |
| :--- | :--- |
| **Custom Document Data** | Allows replacing template files with new PDFs during document creation. |
| **Recipient Prefill** | Maps template placeholders to actual user emails and names. |
| **Distribution Toggle** | Optional immediate distribution (`distributeDocument: true`) upon creation. |
| **Content Inclusion** | Control over whether template shapes and text are carried over. |
Sources: [packages/trpc/server/envelope-router/use-envelope.ts:18-35](packages/trpc/server/envelope-router/use-envelope.ts#L18-L35), [packages/app-tests/e2e/templates/create-document-from-template.spec.ts:250-270](packages/app-tests/e2e/templates/create-document-from-template.spec.ts#L250-L270)

### Save as Template
Existing documents can be converted into templates. This process clones the envelope, recipients, and fields, while prefixing the new `secondaryId` with `template_` to ensure correct categorization in the database. Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-save-as-template.spec.ts:130-150](packages/app-tests/e2e/envelope-editor-v2/envelope-save-as-template.spec.ts#L130-L150)

## Content and PDF Manipulation

"Contents" refer to non-signature elements added to a document, such as text, lines, rectangles, highlights, and images. Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts:85-100](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts#L85-L100)

### Content Insertion Logic
Unlike fields, which are interactive, contents are "baked" into the PDF bytes during the distribution phase. 
1. **Draft Phase:** Contents exist only as metadata in the `EnvelopeContent` table. Sources: [packages/app-tests/e2e/envelopes/envelope-contents-inserted-on-send.spec.ts:18-25](packages/app-tests/e2e/envelopes/envelope-contents-inserted-on-send.spec.ts#L18-L25)
2. **Send Phase:** The system renders these elements into the PDF, creates a new `DocumentData` record, and updates the `EnvelopeItem`. Sources: [packages/app-tests/e2e/envelopes/envelope-contents-inserted-on-send.spec.ts:145-160](packages/app-tests/e2e/envelopes/envelope-contents-inserted-on-send.spec.ts#L145-L160)
3. **Original Preservation:** The `initialData` field in `DocumentData` preserves the original upload, while the `data` field holds the version with inserted contents. Sources: [packages/app-tests/e2e/envelopes/envelope-contents-inserted-on-send.spec.ts:157-162](packages/app-tests/e2e/envelopes/envelope-contents-inserted-on-send.spec.ts#L157-L162)

### Content Types and Metadata
Contents utilize a specific schema (`ZEnvelopeContentMetaSchema`) to define positioning, rotation, and styling. Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts:110-125](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts#L110-L125)

```mermaid
classDiagram
    class EnvelopeContent {
        +String id
        +String envelopeId
        +String dataContentId
        +Json contentMeta
    }
    class ContentMeta {
        +String type
        +Number page
        +Number positionX
        +Number positionY
        +Number width
        +Number height
        +Number rotation
    }
    EnvelopeContent -- ContentMeta : defines
```

Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts:120-135](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts#L120-L135), [packages/app-tests/e2e/envelopes/envelope-contents-inserted-on-send.spec.ts:35-45](packages/app-tests/e2e/envelopes/envelope-contents-inserted-on-send.spec.ts#L35-L45)

## Distribution and Actions

Distribution triggers the transition from a private draft to a shared document.

### Actions Sequence
When a user distributes an envelope, the system performs a validation check to ensure all `SIGNER` recipients have at least one signature field assigned. Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-actions.spec.ts:185-195](packages/app-tests/e2e/envelope-editor-v2/envelope-actions.spec.ts#L185-L195)

```mermaid
sequenceDiagram
    participant U as User
    participant API as tRPC API
    participant Job as Job Provider
    participant Email as Email Provider
    U->>API: distribute(envelopeId)
    API->>API: Validate Signer Fields
    API->>API: Render Contents into PDF
    API->>Job: trigger(send.signing.requested)
    Job->>Email: Send Invitation
    API-->>U: Envelope distributed
```

Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-actions.spec.ts:140-160](packages/app-tests/e2e/envelope-editor-v2/envelope-actions.spec.ts#L140-L160), [ARCHITECTURE.md:145-155](ARCHITECTURE.md#L145-L155)

### Resending and Duplication
- **Resending:** Creates an `EMAIL_SENT` audit log entry and notifies unsigned recipients. Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-actions.spec.ts:225-240](packages/app-tests/e2e/envelope-editor-v2/envelope-actions.spec.ts#L225-L240)
- **Duplication:** Creates a new envelope instance. Users can optionally exclude recipients or fields during this process. Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-actions.spec.ts:255-270](packages/app-tests/e2e/envelope-editor-v2/envelope-actions.spec.ts#L255-L270)

## Document Settings and Security

Envelopes include comprehensive configuration options managed through the `documentMeta` relation and `authOptions` JSON. Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-settings.spec.ts:250-265](packages/app-tests/e2e/envelope-editor-v2/envelope-settings.spec.ts#L250-L265)

| Category | Settings | Description |
| :--- | :--- | :--- |
| **Security** | `accessAuth`, `actionAuth` | Defines requirements like "Require account" or "Require password". |
| **Reminders** | `sendAfter`, `repeatEvery` | Configures automated email follow-ups for signers. |
| **Expiration** | `amount`, `unit` | Sets the timeframe after which the envelope becomes invalid. |
| **Visibility** | `EVERYONE`, `MANAGER_AND_ABOVE` | Controls which team members can view the document. |
Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-settings.spec.ts:35-65](packages/app-tests/e2e/envelope-editor-v2/envelope-settings.spec.ts#L35-L65), [packages/app-tests/e2e/templates/create-document-from-template.spec.ts:430-445](packages/app-tests/e2e/templates/create-document-from-template.spec.ts#L430-L445)

Document & Envelope Management ensures document integrity by isolating original uploads from rendered versions and enforcing strict validation rules before distribution. The system's reliance on asynchronous jobs and swappable providers allows it to scale across different infrastructure environments while maintaining a consistent API for document signing workflows.
