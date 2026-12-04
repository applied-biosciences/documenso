---
title: "Document Editor"
wiki_page_id: "document-editor"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [ARCHITECTURE.md](ARCHITECTURE.md)
- [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts)
- [packages/app-tests/e2e/envelope-editor-v2/envelope-save-as-template.spec.ts](packages/app-tests/e2e/envelope-editor-v2/envelope-save-as-template.spec.ts)
- [packages/app-tests/e2e/envelope-editor-v2/envelope-settings.spec.ts](packages/app-tests/e2e/envelope-editor-v2/envelope-settings.spec.ts)
- [packages/app-tests/e2e/envelope-editor-v2/envelope-replace-pdf.spec.ts](packages/app-tests/e2e/envelope-editor-v2/envelope-replace-pdf.spec.ts)
- [packages/app-tests/e2e/envelope-editor-v2/envelope-item-edit-dialog.spec.ts](packages/app-tests/e2e/envelope-editor-v2/envelope-item-edit-dialog.spec.ts)
- [packages/app-tests/e2e/templates/create-document-from-template.spec.ts](packages/app-tests/e2e/templates/create-document-from-template.spec.ts)
</details>

# Document Editor

The Document Editor is the primary interface for preparing documents, templates, and envelopes for electronic signature. It provides a multi-step workflow where you upload files, configure recipients, place signing fields, and manage static content.

The editor supports multiple surfaces, including the native web application for documents and templates, as well as an embedded version for integration into third-party platforms. It utilizes a canvas-based approach powered by Konva for interactive element placement and manipulation.
Sources: [ARCHITECTURE.md:200-230](ARCHITECTURE.md#L200-L230), [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts:38-50](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts#L38-L50)

## Editor Architecture and Workflow

The editor follows a sequential step-based flow to guide you through the document preparation process.

### Operational Steps

| Step | Action | Description |
| :--- | :--- | :--- |
| **Upload** | `upload` | Upload PDF files, rename document items, or replace existing PDFs. |
| **Recipients** | `addRecipients` | Define signers and viewers, set roles, and configure authentication. |
| **Fields** | `addFields` | Place interactive fields (Signature, Text, Number, etc.) on the document canvas. |
| **Contents** | `Contents` (Tab) | Add static elements like images, shapes, lines, and text annotations. |
| **Preview** | `preview` | View the final document layout before sending. |

Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts:55-65](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts#L55-L65), [packages/app-tests/e2e/envelope-editor-v2/envelope-replace-pdf.spec.ts:180-200](packages/app-tests/e2e/envelope-editor-v2/envelope-replace-pdf.spec.ts#L180-L200)

### Multi-Surface Support

The editor operates across three distinct modes, sharing core logic while specializing for specific use cases:

1.  **Document Editor**: Used for creating one-off signing requests.
2.  **Template Editor**: Used for creating reusable document structures with placeholders.
3.  **Embedded Editor**: Provides a specialized environment for creating or editing envelopes within an iframe, often using tokens for authentication.

Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts:400-410](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts#L400-L410), [packages/app-tests/e2e/envelope-editor-v2/envelope-item-edit-dialog.spec.ts:240-260](packages/app-tests/e2e/envelope-editor-v2/envelope-item-edit-dialog.spec.ts#L240-L260)

## Canvas Interaction and Contents

The editor uses a Konva-based canvas to render PDF pages and interactive elements. It distinguishes between **Fields** (recipient-actionable items) and **Contents** (static document annotations).

### Content Types and Metadata

Static contents are managed via a dedicated tab and include the following types:

- **Text**: Adjustable font size, color, and alignment.
- **Image**: Support for PNG, JPEG, and WebP uploads. Images are ratio-locked during resizing.
- **Shapes**: Rectangles and Highlights with configurable fill and border colors.
- **Lines**: Support for solid or dashed stroke styles.

Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts:90-110](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts#L90-L110), [packages/app-tests/e2e/envelope-editor-v2/envelope-content-images.spec.ts:1-20](packages/app-tests/e2e/envelope-editor-v2/envelope-content-images.spec.ts#L1-L20)

### Interaction Logic

The following diagram illustrates the interaction flow when a user manipulates an element on the canvas.

```mermaid
flowchart TD
    User[User Action] --> Select[Select Element]
    Select --> ZIndex[Bring to Front/Update zIndex]
    Select --> Toolbar[Display Floating Action Bar]
    Toolbar --> Action{Choose Action}
    Action --> Duplicate[Offset Duplicate Created]
    Action --> Style[Update Color/Stroke/Align]
    Action --> Resize[Drag Anchors]
    Resize --> Bounds[Pin to Page Boundaries]
    Action --> Remove[Delete from Canvas]
    Action --> Persist[Trigger Autosave]
```

The editor updates the `zIndex` of an element when it is selected to bring it to the front of the rendering stack. Resizing actions are constrained to ensure elements do not exceed the physical boundaries of the PDF page.
Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts:300-350](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts#L300-L350), [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts:470-490](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts#L470-L490)

## Document and Envelope Settings

The editor provides a comprehensive settings dialog to manage document behavior, security, and notifications.

### Security and Access Controls

You can configure global authentication options for the entire document or template:
- **Access Auth**: Options like "Require account" enforce that recipients must be logged in to sign.
- **Action Auth**: Options like "Require password" enforce a secondary secret check before signing.
- **Visibility**: Controls who within a team can view or manage the document (e.g., "Managers and above").

Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-settings.spec.ts:180-210](packages/app-tests/e2e/envelope-editor-v2/envelope-settings.spec.ts#L180-L210), [packages/app-tests/e2e/templates/create-document-from-template.spec.ts:40-55](packages/app-tests/e2e/templates/create-document-from-template.spec.ts#L40-L55)

### Reminders and Expiration

The system automates follow-ups based on these configurations:
- **Expiration**: Sets a custom duration (days, weeks, months, years) after which the document becomes void.
- **Reminders**: Configures when the first reminder is sent after the initial request and the repeat interval for subsequent reminders.

Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-settings.spec.ts:90-120](packages/app-tests/e2e/envelope-editor-v2/envelope-settings.spec.ts#L90-L120)

## Template Management

Templates allow you to save a document configuration for reuse.

### Save as Template Flow

You can convert any document into a template. This process generates a new `TEMPLATE` type envelope and increments a template-specific counter for the `secondaryId` (e.g., `template_123`).

```mermaid
sequenceDiagram
    participant Editor as Document Editor
    participant Dialog as Save as Template Dialog
    participant DB as Database
    Editor->>Dialog: Trigger "Save as Template"
    Dialog->>Dialog: Toggle "Include Recipients/Fields"
    Dialog->>DB: POST /api/v2/envelope/create (type: TEMPLATE)
    DB-->>Editor: Redirect to /templates/[id]/edit
```

When saving as a template, you can choose to include or exclude existing recipients and fields. If recipients are excluded, fields are automatically excluded as they lack an associated signer.
Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-save-as-template.spec.ts:80-120](packages/app-tests/e2e/envelope-editor-v2/envelope-save-as-template.spec.ts#L80-L120), [packages/app-tests/e2e/envelope-editor-v2/envelope-save-as-template.spec.ts:310-330](packages/app-tests/e2e/envelope-editor-v2/envelope-save-as-template.spec.ts#L310-L330)

### Creating Documents from Templates

When a template is used, the system creates a new `DOCUMENT` draft. You can optionally override the template's default PDF by checking "Upload custom document" during the creation step.
Sources: [packages/app-tests/e2e/templates/create-document-from-template.spec.ts:200-230](packages/app-tests/e2e/templates/create-document-from-template.spec.ts#L200-L230)

## Data Persistence and Autosave

The editor implements different persistence strategies based on the surface type:

- **Native Editor**: Performs background autosaves as you edit contents, fields, or settings.
- **Embedded Editor**: Holds changes in local state and only persists when the envelope is explicitly created or updated via the `persist` action.
- **Image Handling**: Images are uploaded to the storage provider (S3 or Database) during the editing session. Replaced or removed images that were never saved are not permanently stored to optimize resources.

Sources: [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts:30-45](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts#L30-L45), [packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts:600-630](packages/app-tests/e2e/envelope-editor-v2/envelope-contents.spec.ts#L600-L630), [ARCHITECTURE.md:140-160](ARCHITECTURE.md#L140-L160)

## Summary

The Document Editor provides a highly interactive environment for document preparation. By utilizing a multi-step workflow, Konva-based canvas manipulation, and flexible settings management, it serves as the core tool for both individual signing requests and scalable template management. Its persistence model ensures that progress is saved automatically while providing developers with the tools to embed this functionality into external applications.
