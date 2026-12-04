---
title: "Frontend Routing"
wiki_page_id: "frontend-routing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [apps/remix/app/root.tsx](apps/remix/app/root.tsx)
- [ARCHITECTURE.md](ARCHITECTURE.md)
- [AGENTS.md](AGENTS.md)
- [apps/remix/app/routes/_authenticated+/t.$teamUrl+/templates.$id._layout.tsx](apps/remix/app/routes/_authenticated+/t.%24teamUrl+/templates.%24id._layout.tsx)
- [apps/remix/app/routes/_authenticated+/t.$teamUrl+/documents.$id._layout.tsx](apps/remix/app/routes/_authenticated+/t.%24teamUrl+/documents.%24id._layout.tsx)
- [apps/remix/app/routes/_authenticated+/t.$teamUrl+/analytics._index.tsx](apps/remix/app/routes/_authenticated+/t.%24teamUrl+/analytics._index.tsx)
</details>

# Frontend Routing

Frontend routing in Documenso manages the navigation and view state of the web application. The project uses React Router v7 (formerly Remix) to handle client-side and server-side routing logic within the `apps/remix` package.

The routing system organizes pages into functional groups, such as authenticated user dashboards, team settings, and recipient signing flows. It utilizes a file-based routing structure where directory nesting and file naming conventions define URL patterns and route hierarchies.

Sources: [ARCHITECTURE.md:143-152](ARCHITECTURE.md#L143-L152), [README.md:100](README.md#L100)

## Routing Architecture

Documenso implements a hybrid routing model where a Hono server handles initial requests and mounts the React Router application. Routes are primarily defined in `apps/remix/app/routes/` and follow specific naming patterns to implement layout nesting and protection levels.

### Route Categories

The application categorizes routes based on authentication requirements and user roles:

| Route Prefix | Purpose | Authentication |
| :--- | :--- | :--- |
| `_authenticated+/` | Dashboard, documents, and settings for logged-in users. | Required |
| `_unauthenticated+/` | Login, signup, and public landing pages. | None |
| `_recipient+/` | Signing pages for document recipients. | Token-based |
| `t.$teamUrl+/` | Team-specific contexts for documents and analytics. | Team Membership |

Sources: [ARCHITECTURE.md:209-215](ARCHITECTURE.md#L209-L215), [apps/remix/app/routes/_authenticated+/t.$teamUrl+/analytics._index.tsx:43-52](apps/remix/app/routes/_authenticated+/t.$teamUrl+/analytics._index.tsx#L43-L52)

### Navigation Flow

The following diagram illustrates how the Hono server delegates requests to specific frontend route handlers.

```mermaid
flowchart TD
    User([User Request]) --> Hono[Hono Server]
    Hono --> API{is /api/*?}
    API -- Yes --> Backend[TRPC / REST Handlers]
    API -- No --> RR[React Router]
    RR --> Root[root.tsx]
    Root --> Layouts{Route Match}
    Layouts --> Auth[_authenticated+]
    Layouts --> Public[_unauthenticated+]
    Layouts --> Sign[_recipient+]
```

Sources: [ARCHITECTURE.md:188-199](ARCHITECTURE.md#L188-L199)

## Core Routing Components

### Root Layout (`root.tsx`)

The `root.tsx` file serves as the entry point for the frontend application. It initializes global providers and determines the high-level layout. It performs the following actions:
- Extracts the user session and organization data during the server load phase.
- Injects a Content Security Policy (CSP) nonce into the document head.
- Resolves the user's preferred theme (dark/light) to prevent flickering.
- Detects if the current route is a recipient route to apply specific branding classes to the `<body>` element.

Sources: [apps/remix/app/root.tsx:55-87](apps/remix/app/root.tsx#L55-L87), [apps/remix/app/root.tsx:112-120](apps/remix/app/root.tsx#L112-L120)

### Team Contextual Routing

Routes prefixed with `t.$teamUrl` implement team-scoped navigation. The `loader` functions in these routes verify team membership and permissions before rendering. For example, the analytics route checks for the `MANAGE_TEAM` permission; if missing, it redirects the user back to the team's document list.

Sources: [apps/remix/app/routes/_authenticated+/t.$teamUrl+/analytics._index.tsx:43-52](apps/remix/app/routes/_authenticated+/t.$teamUrl+/analytics._index.tsx#L43-L52)

## Route Logic and Data Handling

### Loaders and Client Loaders

Documenso uses `loader` functions for server-side data fetching and `clientLoader` functions for browser-specific logic. 

- **Server Loaders**: Handle authentication checks and database queries (e.g., fetching a team by URL).
- **Client Loaders**: Used for operations that require browser APIs, such as resolving the user's timezone for analytics.
- **Hydration**: Routes can set `.hydrate = true` on client loaders to ensure client-specific data is available immediately after the server-rendered HTML is loaded.

Sources: [apps/remix/app/routes/_authenticated+/t.$teamUrl+/analytics._index.tsx:55-63](apps/remix/app/routes/_authenticated+/t.$teamUrl+/analytics._index.tsx#L55-L63)

### Dynamic Redirects and ID Mapping

The routing system handles legacy numeric IDs by redirecting them to modern UUID-based "envelope" identifiers. This logic is implemented in layout loaders for documents and templates.

```mermaid
sequenceDiagram
    participant Browser
    participant Loader as Route Loader
    participant DB as Database
    Browser->>Loader: GET /templates/123
    Loader->>DB: Fetch Envelope by templateId: 123
    DB-->>Loader: Envelope UUID: abc-789
    Loader-->>Browser: 302 Redirect to /templates/abc-789
```

Sources: [apps/remix/app/routes/_authenticated+/t.$teamUrl+/templates.$id._layout.tsx:34-70](apps/remix/app/routes/_authenticated+/t.$teamUrl+/templates.$id._layout.tsx#L34-L70), [apps/remix/app/routes/_authenticated+/t.$teamUrl+/documents.$id._layout.tsx:31-62](apps/remix/app/routes/_authenticated+/t.$teamUrl+/documents.$id._layout.tsx#L31-L62)

### Revalidation Control

To optimize performance, routes use the `shouldRevalidate` function. This prevents the application from re-running server loaders when navigation occurs within the same layout context unless specific parameters (like an ID) change.

Sources: [apps/remix/app/root.tsx:49](apps/remix/app/root.tsx#L49), [apps/remix/app/routes/_authenticated+/t.$teamUrl+/documents.$id._layout.tsx:21-23](apps/remix/app/routes/_authenticated+/t.$teamUrl+/documents.$id._layout.tsx#L21-L23)

## Summary

Frontend routing in Documenso leverages React Router v7 to build a structured, team-aware application. It uses a combination of file-based layout nesting, server-side loaders for protection, and client-side loaders for browser-aware features. Internal redirect logic ensures compatibility between different identifier types while maintaining a clean URL structure for users.
