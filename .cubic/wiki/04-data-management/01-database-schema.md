---
title: "Database Schema"
wiki_page_id: "database-schema"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [packages/prisma/seed/analytics-seed.ts](packages/prisma/seed/analytics-seed.ts)
- [packages/lib/types/document-meta.ts](packages/lib/types/document-meta.ts)
- [packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts](packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts)
- [packages/app-tests/e2e/templates/create-document-from-template.spec.ts](packages/app-tests/e2e/templates/create-document-from-template.spec.ts)
- [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts)
</details>

# Database Schema

The database schema defines the data structures and relationships for the Documenso platform. It utilizes PostgreSQL as the primary storage engine, managed through the Prisma ORM and Kysely. The schema supports core business entities including users, organisations, teams, and the complex lifecycle of document signing through envelopes, recipients, and audit logs. Sources: [ARCHITECTURE.md:44](ARCHITECTURE.md#L44), [ARCHITECTURE.md:105](ARCHITECTURE.md#L105)

## Core Identity and Access Management

The system manages identity through a hierarchy of users, organisations, and teams. Users belong to organisations and can be members of multiple teams within those organisations. Roles control access levels at both the organisation and team layers. Sources: [packages/prisma/seed/analytics-seed.ts:510-530](packages/prisma/seed/analytics-seed.ts#L510-L530), [packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts:1330-1350](packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts#L1330-L1350)

### Entity Relationships

```mermaid
erDiagram
    USER ||--o{ ORGANISATION : "owns"
    USER ||--o{ ORGANISATION_MEMBER : "belongs to"
    ORGANISATION ||--o{ ORGANISATION_MEMBER : "has"
    ORGANISATION ||--o{ TEAM : "contains"
    TEAM ||--o{ TEAM_MEMBER : "has"
    USER ||--o{ TEAM_MEMBER : "acts as"
    ORGANISATION ||--o{ ORGANISATION_GROUP : "defines"
```

The diagram shows the hierarchical relationship between users and the organizational structures they inhabit.

### Roles and Permissions
| Role Level | Types | Description |
| :--- | :--- | :--- |
| **Organisation** | OWNER, ADMIN, MANAGER, MEMBER | Global access within the organisation scope. |
| **Team** | ADMIN, MANAGER, MEMBER | Access restricted to specific team resources. |

Sources: [packages/prisma/seed/analytics-seed.ts:18-20](packages/prisma/seed/analytics-seed.ts#L18-L20), [packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts:880-900](packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts#L880-L900)

## Document and Envelope Lifecycle

Documenso uses an "Envelope" model to manage the signing process. An envelope serves as a container for one or more documents (Envelope Items). This allows for multi-document signing workflows within a single transaction. Sources: [ARCHITECTURE.md:120](ARCHITECTURE.md#L120), [packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts:1400-1410](packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts#L1400-L1410)

### Envelope Statuses
Envelopes transition through several states during their lifecycle:
*  **DRAFT**: Initial creation state where files, recipients, and fields are added.
*  **PENDING**: The envelope has been sent to recipients but is not yet fully signed.
*  **COMPLETED**: All required recipients have successfully signed the documents.
*  **CANCELLED/REJECTED**: The signing process was halted by the sender or a recipient.

Sources: [packages/prisma/seed/analytics-seed.ts:16-18](packages/prisma/seed/analytics-seed.ts#L16-L18), [packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts:985-1000](packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts#L985-L1000)

### Document Data and Storage
Document content is stored as `DocumentData`. The system supports multiple transport methods for the underlying binary data. Sources: [ARCHITECTURE.md:144](ARCHITECTURE.md#L144), [packages/app-tests/e2e/templates/create-document-from-template.spec.ts:240-250](packages/app-tests/e2e/templates/create-document-from-template.spec.ts#L240-L250)

| Storage Type | Value | Description |
| :--- | :--- | :--- |
| **Database** | `BYTES_64` | Stores files as Base64 strings directly in the database. |
| **S3** | `S3_PATH` | Stores a reference to a file path in S3-compatible storage. |

Sources: [ARCHITECTURE.md:144-150](ARCHITECTURE.md#L144-L150), [packages/app-tests/e2e/templates/create-document-from-template.spec.ts:246](packages/app-tests/e2e/templates/create-document-from-template.spec.ts#L246)

## Recipients and Fields

Recipients are individuals assigned to an envelope. Fields are specific interactive elements placed on a document that a recipient must interact with. Sources: [packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts:192-210](packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts#L192-L210), [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts:460-475](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts#L460-L475)

### Field Types
Fields are defined by a `FieldType` and associated metadata:
*  **SIGNATURE**: Cryptographic or visual signature.
*  **TEXT**: Free-text input.
*  **NUMBER**: Numeric-only input.
*  **NAME**: Auto-filled recipient name.
*  **DATE**: Date selection or timestamp.

Sources: [packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts:240-250](packages/app-tests/e2e/api/v2/test-unauthorized-api-access.spec.ts#L240-L250), [packages/app-tests/e2e/envelope-editor-v2/envelope-save-as-template.spec.ts:95-100](packages/app-tests/e2e/envelope-editor-v2/envelope-save-as-template.spec.ts#L95-L100)

### Content and Annotations
In addition to fields, envelopes can contain `EnvelopeContent` (annotations) such as:
*  **Shapes**: Rectangles or lines for document markup.
*  **Images**: Static images or logos embedded into the PDF.
*  **Highlights**: Transparent overlays for emphasizing text.

Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts:70-80](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts#L70-L80), [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts:490-500](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts#L490-L500)

## Metadata and Configuration

The `DocumentMeta` structure stores settings that govern the behavior of the signing workflow. This includes email settings, expiration periods, and signature type restrictions. Sources: [packages/lib/types/document-meta.ts:16-30](packages/lib/types/document-meta.ts#L16-L30)

```typescript
export const ZDocumentMetaSchema = DocumentMetaSchema.pick({
  signingOrder: true,
  distributionMethod: true,
  subject: true,
  message: true,
  timezone: true,
  dateFormat: true,
  redirectUrl: true,
  typedSignatureEnabled: true,
  uploadSignatureEnabled: true,
  drawSignatureEnabled: true,
});
```

*Snippet illustrating key metadata fields for document configuration.* Sources: [packages/lib/types/document-meta.ts:16-31](packages/lib/types/document-meta.ts#L16-L31)

## Audit and Analytics

The schema includes structures for tracking all significant actions taken on an envelope for legal and analytical purposes.

*  **DocumentAuditLog**: Records events like `DOCUMENT_SENT`, `RECIPIENT_SIGNED`, and `DOCUMENT_COMPLETED`. It stores the actor (user), timestamp, and event-specific data. Sources: [packages/prisma/seed/analytics-seed.ts:560-575](packages/prisma/seed/analytics-seed.ts#L560-L575)
*  **Analytics Aggregation**: The system queries `Envelope` and `DocumentAuditLog` to calculate completion rates, team activity, and volume over time (e.g., 7d, 30d, 90d, 12m). Sources: [packages/app-tests/e2e/organisations/organisation-analytics.spec.ts:28-35](packages/app-tests/e2e/organisations/organisation-analytics.spec.ts#L28-L35)

## Templates

Templates provide a blueprint for creating envelopes. They store pre-configured recipients (placeholders), fields, and metadata. Sources: [packages/app-tests/e2e/templates/create-document-from-template.spec.ts:25-45](packages/app-tests/e2e/templates/create-document-from-template.spec.ts#L25-L45)

| Feature | Description |
| :--- | :--- |
| **TemplateType** | Can be `PRIVATE` (individual), `TEAM` (specific group), or `ORGANISATION` (shared across all teams). |
| **Placeholder Recipient** | A template-level recipient definition that is mapped to a real user during envelope creation. |
| **Visibility** | Controls which roles (e.g., MANAGER_AND_ABOVE) can use or view the template. |

Sources: [packages/app-tests/e2e/templates/organisation-templates.spec.ts:50-65](packages/app-tests/e2e/templates/organisation-templates.spec.ts#L50-L65), [packages/app-tests/e2e/templates/create-document-from-template.spec.ts:415-425](packages/app-tests/e2e/templates/create-document-from-template.spec.ts#L415-L425)

The database schema ensures data integrity and supports the complex multi-tenant and multi-role requirements of a document signing platform. By separating the envelope container from the document data and audit logs, it provides a robust foundation for legal trust and operational analytics.
