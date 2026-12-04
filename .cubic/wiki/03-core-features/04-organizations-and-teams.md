---
title: "Organizations & Teams"
wiki_page_id: "organizations-and-teams"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [packages/lib/server-only/team/create-team.ts](packages/lib/server-only/team/create-team.ts)
- [packages/prisma/seed/analytics-seed.ts](packages/prisma/seed/analytics-seed.ts)
- [packages/app-tests/e2e/organisations/manage-organisation.spec.ts](packages/app-tests/e2e/organisations/manage-organisation.spec.ts)
- [packages/app-tests/e2e/organisations/organisation-analytics.spec.ts](packages/app-tests/e2e/organisations/organisation-analytics.spec.ts)
- [apps/remix/app/routes/_authenticated+/o.$orgUrl._index.tsx](apps/remix/app/routes/_authenticated+/o.%24orgUrl._index.tsx)
- [packages/app-tests/e2e/templates/organisation-templates.spec.ts](packages/app-tests/e2e/templates/organisation-templates.spec.ts)
- [ARCHITECTURE.md](ARCHITECTURE.md)
</details>

# Organizations & Teams

Organizations and Teams represent the primary hierarchical structures for collaboration and resource management within Documenso. An Organization acts as a top-level container that owns resources and defines high-level access controls, while Teams provide granular grouping for documents, templates, and specific member sets.

This system enables multi-tenant collaboration where a single user can belong to multiple organizations and teams, each with distinct roles. Key functionalities include member inheritance from organizations to teams, aggregated analytics, and shared organizational templates.

Sources: [ARCHITECTURE.md](ARCHITECTURE.md), [apps/remix/app/routes/_authenticated+/o.$orgUrl._index.tsx](apps/remix/app/routes/_authenticated+/o.$orgUrl._index.tsx)

## Structural Hierarchy

The relationship between Organizations and Teams is strictly hierarchical. An Organization contains multiple Teams, and resources like templates can be shared downward from the organization level or kept private to a specific team.

```mermaid
erDiagram
    ORGANIZATION ||--o{ TEAM : contains
    ORGANIZATION ||--o{ ORGANIZATION_MEMBER : has
    TEAM ||--o{ TEAM_GROUP : has
    ORGANIZATION_MEMBER ||--o{ ORGANIZATION_GROUP_MEMBER : belongs_to
    TEAM_GROUP ||--|| ORGANIZATION_GROUP : links_to
    TEAM ||--o{ ENVELOPE : owns
```

The diagram shows the entity relationships where Organizations act as the parent for Teams and Members. Teams own Envelopes (documents and templates).

Sources: [packages/prisma/seed/analytics-seed.ts:503-512](packages/prisma/seed/analytics-seed.ts#L503-L512), [packages/app-tests/e2e/organisations/manage-organisation.spec.ts:167-175](packages/app-tests/e2e/organisations/manage-organisation.spec.ts#L167-L175)

## Membership and Roles

Membership is defined at both the Organization and Team levels. Organization roles dictate administrative capabilities over the entire entity, while Team roles control document-level actions.

### Organization Roles
Organization members are assigned roles that define their scope of influence over the organization's settings and all contained teams.

| Role | Description |
| :--- | :--- |
| **OWNER** | Full control over the organization, including deletion and billing. |
| **ADMIN** | Can manage members, create teams, and view organization-wide analytics. |
| **MANAGER** | Can manage templates and documents but has limited administrative rights. |
| **MEMBER** | Standard access to assigned teams and shared resources. |

Sources: [packages/app-tests/e2e/organisations/organisation-analytics.spec.ts:85-115](packages/app-tests/e2e/organisations/organisation-analytics.spec.ts#L85-L115), [packages/prisma/seed/analytics-seed.ts:15-25](packages/prisma/seed/analytics-seed.ts#L15-L25)

### Member Inheritance
When creating a team, the `inheritMembers` flag determines if organization-level groups automatically gain access to the new team. If enabled, organization admins and managers typically receive equivalent administrative roles within the team.

```mermaid
flowchart TD
    Start[Create Team] --> CheckInherit{Inherit Members?}
    CheckInherit -- Yes --> LinkGroups[Link Org Groups to Team Groups]
    CheckInherit -- No --> ManualAdd[Admin Only Access]
    LinkGroups --> Finalize[Team Created with Org Admins]
    ManualAdd --> Finalize
```

The flow shows how organization-level access propagates to teams based on the inheritance configuration.

Sources: [packages/lib/server-only/team/create-team.ts:35-50](packages/lib/server-only/team/create-team.ts#L35-L50), [packages/app-tests/e2e/organisations/manage-organisation.spec.ts:60-80](packages/app-tests/e2e/organisations/manage-organisation.spec.ts#L60-L80)

## Shared Resources

Organizations provide mechanisms to share resources across all child teams, primarily through **Organization Templates**.

### Organization Templates
A template can be set to `TemplateType.ORGANISATION`. This makes it visible to all teams within the organization, allowing members of sibling teams to create documents from a single master template.
*  **Visibility:** Can be restricted to `ADMIN` or `EVERYONE` within the organization.
*  **Access Control:** Sibling team members can "Use" the template but cannot "Edit" or "Delete" it unless they belong to the owning team.

Sources: [packages/app-tests/e2e/templates/organisation-templates.spec.ts:25-50](packages/app-tests/e2e/templates/organisation-templates.spec.ts#L25-L50), [apps/remix/app/components/tables/templates-table.tsx:145-155](apps/remix/app/components/tables/templates-table.tsx#L145-L155)

## Analytics and Reporting

Organizations provide aggregated data views that summarize activity across all constituent teams. This allows administrators to monitor completion rates and document volumes at scale.

### Analytics Definitions
| Metric | Basis for Calculation |
| :--- | :--- |
| **Sent Documents** | Calculated via `DOCUMENT_SENT` audit logs. |
| **Completion Rate** | Percentage of sent documents that reached `COMPLETED` status. |
| **Team Activity** | Tracks active teams (those with recent document creation). |

Sources: [packages/prisma/seed/analytics-seed.ts:38-45](packages/prisma/seed/analytics-seed.ts#L38-L45), [packages/app-tests/e2e/organisations/organisation-analytics.spec.ts:35-55](packages/app-tests/e2e/organisations/organisation-analytics.spec.ts#L35-L55)

```mermaid
sequenceDiagram
    participant Admin as Org Admin
    participant Dashboard as Analytics Dashboard
    participant API as tRPC Router
    participant DB as Database
    Admin->>Dashboard: View Org Analytics
    Dashboard->>API: getOverview(orgId)
    API->>DB: Aggregated Query (Sum Sent/Completed)
    DB-->>API: Results per Team
    API-->>Dashboard: Aggregated JSON
    Dashboard-->>Admin: Render Charts & Tables
```

This sequence illustrates how organization-wide analytics are fetched and aggregated across multiple teams for administrative review.

Sources: [packages/app-tests/e2e/organisations/organisation-analytics.spec.ts:160-175](packages/app-tests/e2e/organisations/organisation-analytics.spec.ts#L160-L175)

## Security and Constraints

*  **Isolation:** Users outside an organization are strictly blocked from accessing organizational templates or analytics.
*  **Team Context:** API requests often require an `x-team-id` header to ensure actions are performed within the correct team scope.
*  **Deletion:** Deleting an organization performs a cascading cleanup, purging team groups and audit logs associated with contained envelopes.

Sources: [packages/app-tests/e2e/templates/organisation-templates.spec.ts:260-280](packages/app-tests/e2e/templates/organisation-templates.spec.ts#L260-L280), [packages/prisma/seed/analytics-seed.ts:468-485](packages/prisma/seed/analytics-seed.ts#L468-L485)

Organizations and Teams provide the backbone for enterprise-grade document workflows, balancing centralized control at the organization level with decentralized execution at the team level.
