---
title: "PDF Processing Engine"
wiki_page_id: "pdf-processing-engine"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/remix/app/components/general/pdf-viewer/pdf-viewer.tsx](apps/remix/app/components/general/pdf-viewer/pdf-viewer.tsx)
- [packages/lib/server-only/pdf/insert-page-overlay.test.ts](packages/lib/server-only/pdf/insert-page-overlay.test.ts)
- [packages/app-tests/e2e/pdf-viewer/pdf-viewer.spec.ts](packages/app-tests/e2e/pdf-viewer/pdf-viewer.spec.ts)
- [packages/app-tests/e2e/envelopes/envelope-content-alignment.spec.ts](packages/app-tests/e2e/envelopes/envelope-content-alignment.spec.ts)
- [packages/app-tests/constants/content-alignment-pdf.ts](packages/app-tests/constants/content-alignment-pdf.ts)
- [ARCHITECTURE.md](ARCHITECTURE.md)
</details>

# PDF Processing Engine

The PDF Processing Engine manages the lifecycle of PDF documents within the Documenso platform. It handles document rendering for the user interface, precise positioning of fields and content overlays, and the final cryptographic signing process. The engine ensures visual consistency between the web-based editor and the finalized, sealed PDF files.

## Architecture Overview

The PDF Processing Engine operates across the client and server layers. The client handles interactive viewing and placement, while the server executes permanent modifications like imprinting content and applying signatures.

```mermaid
flowchart TD
    subgraph Client_Side["Client Side (Browser)"]
        PV[PDF Viewer] --> VL[Virtualized List]
        VL --> PR[Page Renderer]
        PR --> KC[Konva Canvas]
    end

    subgraph Server_Side["Server Side (Node.js)"]
        JOBS[Internal Jobs] --> SEAL[Seal Document]
        SEAL --> OVER[Insert Page Overlay]
        OVER --> SIGN[Signing Provider]
    end

    PV -- Fetches PDF --> S3[(Storage S3/DB)]
    SIGN -- Saves Signed PDF --> S3
```

The diagram shows the relationship between client-side rendering components and server-side processing jobs.
Sources: [ARCHITECTURE.md:12-45](ARCHITECTURE.md#L12-L45), [apps/remix/app/components/general/pdf-viewer/pdf-viewer.tsx:210-250](apps/remix/app/components/general/pdf-viewer/pdf-viewer.tsx#L210-L250)

## Document Rendering

The platform uses `pdfjs-dist` to render PDF documents in the browser. A virtualized list manages memory by only rendering pages within or near the user's viewport.

### Virtualized List Management
To handle large documents efficiently, the engine employs a virtualized list that calculates page offsets and sizes dynamically. It uses a `zoom` factor to adjust the display width while maintaining the original aspect ratio of each page.

| Parameter | Type | Description |
| :--- | :--- | :--- |
| `zoom` | `number` | Multiplier for the base page width. |
| `itemSize` | `function` | Calculates height including margins and page number text. |
| `overscan` | `number` | Number of pages to render outside the visible area (default: 5). |

Sources: [apps/remix/app/components/general/pdf-viewer/pdf-viewer.tsx:49-75](apps/remix/app/components/general/pdf-viewer/pdf-viewer.tsx#L49-L75), [apps/remix/app/components/general/pdf-viewer/pdf-viewer.tsx:217-225](apps/remix/app/components/general/pdf-viewer/pdf-viewer.tsx#L217-L225)

### High-Resolution Rendering Logic
The engine renders pages at two distinct resolutions to balance performance and visual quality.
1. **Low Resolution**: Renders immediately at a scale of 1x for quick previews.
2. **High Resolution**: Triggered after a 200ms idle delay at a scale of 2x for sharper text and images.

Sources: [apps/remix/app/components/general/pdf-viewer/pdf-viewer.tsx:34-36](apps/remix/app/components/general/pdf-viewer/pdf-viewer.tsx#L34-L36), [apps/remix/app/components/general/pdf-viewer/pdf-viewer.tsx:455-470](apps/remix/app/components/general/pdf-viewer/pdf-viewer.tsx#L455-L470)

## Content and Field Overlays

The engine supports various content types that can be overlaid on the PDF. These are initially placed using a Konva canvas in the UI and later "burned" into the PDF on the server.

### Supported Content Types
The system supports geometric shapes, text, and images as content overlays.

| Content Type | Attributes | Data Basis |
| :--- | :--- | :--- |
| **Text** | `textAlign`, `verticalAlign`, `fontSize`, `lineHeight` | Percentage-based positioning. |
| **Line** | `strokeWidth`, `strokeStyle`, `strokeColor` | `x1`, `y1`, `x2`, `y2` coordinates. |
| **Shape** | `rectangle`, `fillColor`, `fillOpacity`, `rotation` | Percentage-based with degree rotation. |
| **Image** | `width`, `height`, `mimeType`, `fileName` | Fitted within a box, maintaining ratio. |

Sources: [packages/app-tests/constants/content-alignment-pdf.ts:75-135](packages/app-tests/constants/content-alignment-pdf.ts#L75-L135), [packages/lib/server-only/pdf/insert-page-overlay.test.ts:40-70](packages/lib/server-only/pdf/insert-page-overlay.test.ts#L40-L70)

### Geometric Alignment and Scaling
Coordinates are handled as percentages of the page's width and height. This allows the system to remain independent of the specific DPI or point-size of the underlying PDF page. The server-side process converts these percentages back into points (1/72 inch) during the imprinting phase.

```mermaid
sequenceDiagram
    participant UI as Editor UI
    participant SCH as Content Schema
    participant SRV as Server Overlay Engine
    
    UI->>UI: Calculate % position (x, y)
    UI->>SCH: Validate with Zod (ZEnvelopeContentMeta)
    SCH->>SRV: Send % coordinates
    SRV->>SRV: Convert % to PDF Points
    SRV->>SRV: Apply Skia-Canvas Overlay
```

This sequence illustrates the transformation of coordinates from UI percentages to final PDF points.
Sources: [packages/app-tests/constants/content-alignment-pdf.ts:44-55](packages/app-tests/constants/content-alignment-pdf.ts#L44-L55), [packages/lib/server-only/pdf/insert-page-overlay.test.ts:246-260](packages/lib/server-only/pdf/insert-page-overlay.test.ts#L246-L260)

## Document Sealing and Signing

When a document is completed, the `internal.seal-document` job finalizes the file. This involves two critical sub-processes: imprinting content and applying cryptographic signatures.

### The Seal Job Process
1. **Fetch Data**: Retrieves the original PDF and all associated content/fields.
2. **Overlay Insertion**: Uses Skia-Canvas to draw text, images, and shapes onto the PDF pages.
3. **Cryptographic Signing**: Sends the modified PDF to the Signing Provider (Local P12 or Google Cloud HSM).
4. **Storage**: Saves the finalized "signed" version of the PDF to the configured storage transport (S3 or Database).

Sources: [ARCHITECTURE.md:85-115](ARCHITECTURE.md#L85-L115), [packages/app-tests/e2e/envelopes/envelope-content-alignment.spec.ts:32-60](packages/app-tests/e2e/envelopes/envelope-content-alignment.spec.ts#L32-L60)

### Visual Regression Testing
The engine maintains accuracy through visual regression tests. These tests compare a sealed PDF against reference images to ensure that elements like signatures and text are aligned within a tolerance of roughly 1.5 pixels.

```typescript
// Comparison logic for visual regression
const comparison = pixelMatch(
  oldImage,
  newImage,
  diff.data,
  width,
  height,
  { threshold: 0.25 }
);
expect(comparison).toBe(0);
```

Sources: [packages/app-tests/e2e/envelopes/envelope-content-alignment.spec.ts:180-205](packages/app-tests/e2e/envelopes/envelope-content-alignment.spec.ts#L180-L205), [packages/lib/server-only/pdf/insert-page-overlay.test.ts:275-285](packages/lib/server-only/pdf/insert-page-overlay.test.ts#L275-L285)

## Summary

The PDF Processing Engine provides a unified framework for viewing and modifying documents. By using a virtualized list and multi-resolution rendering on the client, it ensures a responsive user experience. On the server, it maintains strict geometric accuracy when imprinting contents, ensuring the final signed document matches the user's intent exactly as designed in the editor.
