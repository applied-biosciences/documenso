---
title: "Audit Logs & Certificates"
wiki_page_id: "audit-and-certificates"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/lib/server-only/pdf/render-audit-logs.ts](packages/lib/server-only/pdf/render-audit-logs.ts)
- [packages/prisma/seed/analytics-seed.ts](packages/prisma/seed/analytics-seed.ts)
- [packages/app-tests/e2e/api/v2/unauthorized-api-access/api-access-envelope-cert-audit-log.spec.ts](packages/app-tests/e2e/api/v2/unauthorized-api-access/api-access-envelope-cert-audit-log.spec.ts)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [packages/app-tests/e2e/document-flow/stepper-component.spec.ts](packages/app-tests/e2e/document-flow/stepper-component.spec.ts)
</details>

# Audit Logs & Certificates

Audit Logs and Certificates provide a cryptographically verifiable trail of actions performed on a document. The system captures every interaction—from document creation and recipient viewing to final signing—storing these events as `documentAuditLog` entries in the database. When an envelope reaches a terminal state, such as `COMPLETED`, the system generates PDF representations of these logs and signing certificates to ensure legal compliance and non-repudiation.

The generation process utilizes server-side PDF rendering via Konva and Skia to produce visual documents containing the envelope ID, participant details, IP addresses, and timestamps. Sources: [packages/lib/server-only/pdf/render-audit-logs.ts](packages/lib/server-only/pdf/render-audit-logs.ts), [ARCHITECTURE.md:162-185](ARCHITECTURE.md#L162-L185)

## System Architecture and Data Flow

The audit log system operates as part of the [Background Jobs](#background-jobs) architecture. When a recipient performs an action, the application creates a log entry. Upon document completion, an internal job triggers the sealing process, which includes the generation of the final audit log and certificate PDFs.

```mermaid
flowchart TD
    A[Recipient Action] --> B[Create Audit Log Entry]
    B --> C{Document Status}
    C -- COMPLETED --> D[Trigger seal-document Job]
    D --> E[Render Audit Log PDF]
    D --> F[Generate Certificate PDF]
    E --> G[Storage Provider: S3/DB]
    F --> G
```

The diagram shows the transition from a live action to the permanent storage of rendered PDF artifacts. Sources: [ARCHITECTURE.md:162-185](ARCHITECTURE.md#L162-L185), [packages/prisma/seed/analytics-seed.ts:544-556](packages/prisma/seed/analytics-seed.ts#L544-L556)

## Audit Log Rendering Logic

The audit log PDF is rendered page-by-page using `Konva` layers. Each page includes a header, a footer with the Envelope ID, and a branding section (if not hidden by configuration). Sources: [packages/lib/server-only/pdf/render-audit-logs.ts:474-566](packages/lib/server-only/pdf/render-audit-logs.ts#L474-L566)

### Data Components
The renderer consumes a `GenerateAuditLogsOptions` object containing:
*  **Envelope Metadata**: ID, status, timestamps, and owner information.
*  **Recipients**: Names, emails, and roles (e.g., SIGNER, APPROVER, CC).
*  **Audit Logs**: A collection of `TDocumentAuditLog` entries.
*  **Audit Log Indicator Colors**: Visual cues based on the log type.

Sources: [packages/lib/server-only/pdf/render-audit-logs.ts:31-48](packages/lib/server-only/pdf/render-audit-logs.ts#L31-L48), [packages/lib/server-only/pdf/render-audit-logs.ts:575-585](packages/lib/server-only/pdf/render-audit-logs.ts#L575-L585)

| Audit Log Type | Indicator Color | Context |
| :--- | :--- | :--- |
| `DOCUMENT_RECIPIENT_COMPLETED` | Green (#22c55e) | Successfully signed/approved |
| `DOCUMENT_RECIPIENT_REJECTED` | Red (#ef4444) | Recipient declined to sign |
| `DOCUMENT_SENT` | Orange (#f97316) | Document distributed to recipients |
| `DOCUMENT_FIELD_INSERTED` | Blue (#3b82f6) | Content added to the document |

Sources: [packages/lib/server-only/pdf/render-audit-logs.ts:575-585](packages/lib/server-only/pdf/render-audit-logs.ts#L575-L585)

### Rendering Sequence
1.  **Overview Card**: Renders the first page containing high-level metadata (Time Zone, Created At, Enclosed Documents).
2.  **Row Grouping**: Groups audit log entries into pages based on the available vertical height (`pageHeight - pageBottomMargin`).
3.  **Canvas Export**: Converts each Konva layer to a PDF buffer using `@documenso/skia-canvas`.

Sources: [packages/lib/server-only/pdf/render-audit-logs.ts:404-436](packages/lib/server-only/pdf/render-audit-logs.ts#L404-L436), [packages/lib/server-only/pdf/render-audit-logs.ts:526-530](packages/lib/server-only/pdf/render-audit-logs.ts#L526-L530)

## API Access and Security

Access to Audit Logs and Certificates is restricted via API V2 endpoints. The system validates the requester's `Authorization` header and verifies document visibility permissions before allowing a download. Sources: [packages/app-tests/e2e/api/v2/unauthorized-api-access/api-access-envelope-cert-audit-log.spec.ts:53-73](packages/app-tests/e2e/api/v2/unauthorized-api-access/api-access-envelope-cert-audit-log.spec.ts#L53-L73)

### Authorization Workflow

```mermaid
sequenceDiagram
    participant Client
    participant API as "API V2 Beta"
    participant DB as "Database"
    Client->>API: GET /envelope/{id}/audit-log/download
    API->>DB: Validate API Token
    alt Token Invalid
        API-->>Client: 401 Unauthorized
    else Token Valid
        API->>DB: Check Visibility (ADMIN/MANAGER/EVERYONE)
        alt Insufficient Permission
            API-->>Client: 404 Not Found
        else Permitted
            API-->>Client: 200 OK (application/pdf)
        end
    end
```

Citations: [packages/app-tests/e2e/api/v2/unauthorized-api-access/api-access-envelope-cert-audit-log.spec.ts:133-210](packages/app-tests/e2e/api/v2/unauthorized-api-access/api-access-envelope-cert-audit-log.spec.ts#L133-L210)

### Visibility Controls
Documents marked with restricted visibility (e.g., `DocumentVisibility.ADMIN`) are hidden from users with lower team roles, even if they possess a valid API token. The API returns a `404 Not Found` in these cases to prevent data leakage through discovery. Sources: [packages/app-tests/e2e/api/v2/unauthorized-api-access/api-access-envelope-cert-audit-log.spec.ts:153-155](packages/app-tests/e2e/api/v2/unauthorized-api-access/api-access-envelope-cert-audit-log.spec.ts#L153-L155)

## Document Verification

Audit logs track specific technical details for each event to ensure the integrity of the signing process:
*  **IP Address**: The network source of the action.
*  **User Agent**: The browser and OS used (parsed via `ua-parser-js`).
*  **User Identifier**: The email or system user associated with the event.
*  **Timestamp**: Precise date and time formatted according to the envelope's timezone.

Sources: [packages/lib/server-only/pdf/render-audit-logs.ts:281-331](packages/lib/server-only/pdf/render-audit-logs.ts#L281-L331), [packages/lib/server-only/pdf/render-audit-logs.ts:587-606](packages/lib/server-only/pdf/render-audit-logs.ts#L587-L606)

### Implementation Example: User Agent Formatting

```typescript
const formatUserAgent = (userAgent: string | null | undefined, userAgentInfo: UAParser.IResult) => {
  if (!userAgent) return msg`N/A`;
  const browser = userAgentInfo.browser.name;
  const version = userAgentInfo.browser.version;
  const os = userAgentInfo.os.name;

  if (browser && os) {
    const browserInfo = version ? `${browser} ${version}` : browser;
    return msg`${browserInfo} on ${os}`;
  }
  return msg`${userAgent}`;
};
```

Sources: [packages/lib/server-only/pdf/render-audit-logs.ts:587-606](packages/lib/server-only/pdf/render-audit-logs.ts#L587-L606)

## Summary

Audit Logs & Certificates represent the final stage of the Documenso signing workflow. By combining high-fidelity PDF rendering with strict API-level access controls and detailed event tracking, the system provides a robust legal record of document execution. These components are essential for maintaining the "Open Trust" infrastructure that allows users to verify every step of a document's lifecycle. Sources: [README.md:21-25](README.md#L21-L25), [ARCHITECTURE.md:144-155](ARCHITECTURE.md#L144-L155)
