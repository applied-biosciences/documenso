---
title: "Signing Experience"
wiki_page_id: "signing-experience"
---

<details>
<summary>Relevant source files</summary>
The following files were used as context for generating this wiki page:

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [packages/app-tests/e2e/document-auth/action-auth.spec.ts](packages/app-tests/e2e/document-auth/action-auth.spec.ts)
- [packages/app-tests/e2e/document-flow/stepper-component.spec.ts](packages/app-tests/e2e/document-flow/stepper-component.spec.ts)
- [packages/app-tests/e2e/envelopes/envelope-v2-field-insertion.spec.ts](packages/app-tests/e2e/envelopes/envelope-v2-field-insertion.spec.ts)
- [packages/app-tests/e2e/pdf-viewer/pdf-viewer.spec.ts](packages/app-tests/e2e/pdf-viewer/pdf-viewer.spec.ts)
- [apps/remix/app/routes/_unauthenticated+/articles.signature-disclosure.tsx](apps/remix/app/routes/_unauthenticated+/articles.signature-disclosure.tsx)
</details>

# Signing Experience

The Signing Experience represents the recipient-facing interface and workflow for interacting with, authenticated, and legally executing documents. It encompasses the PDF viewing environment, field interaction logic, authentication enforcement, and final document sealing. This experience is delivered primarily through unauthenticated routes that use unique recipient tokens to grant access to specific document envelopes.

Sources: [ARCHITECTURE.md:214-232](ARCHITECTURE.md#L214-L232), [packages/app-tests/e2e/pdf-viewer/pdf-viewer.spec.ts:77-101](packages/app-tests/e2e/pdf-viewer/pdf-viewer.spec.ts#L77-L101)

## Recipient Workflow

The signing workflow follows a structured sequence from document access to completion. Recipients access documents via a unique URL containing a secure token. Before signing, the system may require acceptance of the Electronic Signature Disclosure.

### Sequence of Signing Operations

The following diagram illustrates the standard flow for a recipient signing a document.

```mermaid
flowchart TD
    Start[Access /sign/token] --> Auth{Auth Required?}
    Auth -- Yes --> Login[Authenticate Account]
    Auth -- No --> View[View PDF & Fields]
    Login --> View
    View --> Fill[Fill/Interact with Fields]
    Fill --> Validate{All Fields Inserted?}
    Validate -- No --> Fill
    Validate -- Yes --> Complete[Click Complete]
    Complete --> Confirm[Confirm Signature]
    Confirm --> Final[Redirect to /complete]
```

Sources: [packages/app-tests/e2e/document-auth/action-auth.spec.ts:16-43](packages/app-tests/e2e/document-auth/action-auth.spec.ts#L16-L43), [packages/app-tests/e2e/document-flow/stepper-component.spec.ts:246-271](packages/app-tests/e2e/document-flow/stepper-component.spec.ts#L246-L271)

### Signature Modes
Signers can execute signature fields using multiple input methods, which can be restricted by team-level or document-level settings.

| Mode | Description |
| :--- | :--- |
| **Type** | Generates a signature based on the user's typed name. |
| **Draw** | Allows the user to draw a signature using a mouse or touch interface. |
| **Upload** | Enables the user to upload an image of their physical signature. |

Sources: [packages/app-tests/e2e/teams/team-signature-settings.spec.ts:18-40](packages/app-tests/e2e/teams/team-signature-settings.spec.ts#L18-L40)

## Authentication and Authorization

Documenso enforces multiple layers of security to verify the signer's identity and authority to modify fields.

### Authentication Levels
Authentication requirements are derived from both global document settings and specific recipient configurations.

*  **No Auth:** Signer accesses the document directly via token without additional hurdles.
*  **Account Required:** Signer must be logged into a Documenso account matching the recipient's email address.
*  **Action Auth:** Specific fields (like signature fields) may require re-authentication even if the document is accessible.

Sources: [packages/app-tests/e2e/document-auth/action-auth.spec.ts:46-64](packages/app-tests/e2e/document-auth/action-auth.spec.ts#L46-L64), [packages/app-tests/e2e/document-auth/action-auth.spec.ts:127-183](packages/app-tests/e2e/document-auth/action-auth.spec.ts#L127-L183)

### Sequential Signing Order
If sequential signing is enabled, the system prevents out-of-order signing. Signers attempting to access a document before their turn are redirected to a `/waiting` state.

```mermaid
sequenceDiagram
    participant S1 as Signer 1 (Order 1)
    participant S2 as Signer 2 (Order 2)
    participant Sys as System
    
    S2->>Sys: Access /sign/token2
    Sys-->>S2: Redirect to /waiting
    S1->>Sys: Access /sign/token1
    Sys-->>S1: Render Signing UI
    S1->>Sys: Complete Signing
    Sys->>Sys: Update Status to SIGNED
    S2->>Sys: Access /sign/token2
    Sys-->>S2: Render Signing UI
```

Sources: [packages/app-tests/e2e/document-flow/stepper-component.spec.ts:409-436](packages/app-tests/e2e/document-flow/stepper-component.spec.ts#L409-L436)

## Field Interaction and Insertion

Fields are the primary interaction points within the PDF viewer. The system distinguishes between manual fields and auto-filled fields.

### Auto-Inserted Fields
Certain field types are automatically populated by the system upon completion, reducing manual effort for the signer.
*  **Date Fields:** Automatically inserted with the current date/time in the document's configured format and timezone.
*  **Email Fields:** Automatically populated with the recipient's email address.

Sources: [packages/app-tests/e2e/envelopes/envelope-v2-field-insertion.spec.ts:10-40](packages/app-tests/e2e/envelopes/envelope-v2-field-insertion.spec.ts#L10-L40), [packages/app-tests/e2e/envelopes/envelope-v2-field-insertion.spec.ts:187-203](packages/app-tests/e2e/envelopes/envelope-v2-field-insertion.spec.ts#L187-L203)

### Manual Fields
Recipients must manually interact with these fields to progress:
*  **Signature:** Requires selecting a signature mode (Type, Draw, or Upload).
*  **Text:** Requires manual text entry.
*  **Name:** Requires entering the signer's name (often defaults to the recipient name).
*  **Radio/Checkbox/Dropdown:** Used for selecting pre-defined options.

Sources: [packages/app-tests/e2e/document-flow/stepper-component.spec.ts:31-40](packages/app-tests/e2e/document-flow/stepper-component.spec.ts#L31-L40), [packages/app-tests/e2e/api/v1/template-field-prefill.spec.ts:45-120](packages/app-tests/e2e/api/v1/template-field-prefill.spec.ts#L45-L120)

## PDF Rendering Architecture

The signing experience uses `pdf.js` for rendering documents. Documents are displayed as images or canvas elements within the PDF viewer.

### Multi-Item Envelopes
Envelopes in V2 support multiple documents (envelope items). Signers can navigate between different files within the same signing session using a page/document selector.

| Component | Responsibility |
| :--- | :--- |
| **PDF Viewer** | Renders PDF pages using `pdfjs-dist`. |
| **Konva Canvas** | Overlays interactive field boundaries on top of the rendered PDF. |
| **Signature Pad** | Captures the user's signature input (Type, Draw, Upload). |

Sources: [ARCHITECTURE.md:46](ARCHITECTURE.md#L46), [packages/app-tests/e2e/pdf-viewer/pdf-viewer.spec.ts:77-101](packages/app-tests/e2e/pdf-viewer/pdf-viewer.spec.ts#L77-L101), [packages/app-tests/e2e/envelopes/envelope-v2-field-insertion.spec.ts:98-120](packages/app-tests/e2e/envelopes/envelope-v2-field-insertion.spec.ts#L98-L120)

## Legal and Compliance

The signing experience incorporates legal safeguards to ensure the enforceability of electronic signatures.

*  **Electronic Signature Disclosure:** An article providing notice under the E-Sign Act and other applicable laws. It covers system requirements, legality, and the right to withdraw consent.
*  **Audit Logging:** Every significant action, such as viewing or signing a field, generates a `documentAuditLog` entry.
*  **Sealing:** Once all recipients have signed, a background job (`internal.seal-document`) finalizes the document using a PDF signing provider (Local P12 or Google Cloud KMS).

Sources: [apps/remix/app/routes/_unauthenticated+/articles.signature-disclosure.tsx:1-120](apps/remix/app/routes/_unauthenticated+/articles.signature-disclosure.tsx#L1-L120), [ARCHITECTURE.md:144-156](ARCHITECTURE.md#L144-L156), [packages/app-tests/e2e/envelope-editor-v2/envelope-actions.spec.ts:200-210](packages/app-tests/e2e/envelope-editor-v2/envelope-actions.spec.ts#L200-L210)
