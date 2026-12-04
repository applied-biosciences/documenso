---
title: "Contributing Guidelines"
wiki_page_id: "contributing"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [CONTRIBUTING.md](CONTRIBUTING.md)
- [AGENTS.md](AGENTS.md)
- [CODE_STYLE.md](CODE_STYLE.md)
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md)
- [WRITING_STYLE.md](WRITING_STYLE.md)
- [README.md](README.md)
- [SECURITY.md](SECURITY.md)
- [CLA.md](CLA.md)
</details>

# Contributing Guidelines

Documenso provides guidelines to ensure code quality, security, and consistency across its open-source document signing platform. These guidelines define how developers interact with the repository, manage issues, and follow established technical patterns.

The project currently restricts external pull requests for security reasons. Contributors contribute primarily by opening detailed issues. Trusted contributors who work directly with the maintainers must follow specific development, testing, and documentation standards.

Sources: [CONTRIBUTING.md:1-12](CONTRIBUTING.md#L1-L12), [README.md:65-71](README.md#L65-L71)

## Contribution Process and Participation

Documenso enforces a "security-first" contribution model. Aside from a small group of trusted contributors, the project does not merge external pull requests.

### Issue Reporting
Detailed issues are the primary method for external contribution. A high-quality issue includes the problem description, expected behavior, edge cases, and mockups. Contributors must search existing issues and discussions before opening a new one.
Sources: [CONTRIBUTING.md:14-22](CONTRIBUTING.md#L14-L22)

### Security Vulnerabilities
Do not report security vulnerabilities via public issues. Use the GitHub Security Advisories private reporting form or email `security@documenso.com`. The policy covers application code but excludes infrastructure concerns like SSRF, DNS issues, or rate limiting.
Sources: [SECURITY.md:7-14](SECURITY.md#L7-L14), [SECURITY.md:23-31](SECURITY.md#L23-L31)

### Trusted Contributor Workflow
Trusted contributors following the direct development path use the `main` branch for development. The workflow involves:
1. Forking and cloning the repository.
2. Creating a branch with the format `feat/doc-999-description`.
3. Verifying the production build using `npm run build` before pushing.
Sources: [CONTRIBUTING.md:38-55](CONTRIBUTING.md#L38-L55)

### Contributor Covenant
All participants must adhere to the Code of Conduct, which pledges a harassment-free experience. Unacceptable behaviors include sexualized language, trolling, personal attacks, or publishing private information. Enforcement actions range from private warnings to permanent bans.
Sources: [CODE_OF_CONDUCT.md:3-30](CODE_OF_CONDUCT.md#L3-L30)

## AI-Assisted Development

Documenso utilizes [OpenCode](https://opencode.ai) for AI-assisted workflows. This system leverages AI models to implement specs, generate documentation, and automate commits.

### OpenCode Commands
| Command | Description |
| :--- | :--- |
| `/implement <spec-path>` | Autonomously implements a spec from `.agents/plans/` |
| `/interview <file-path>` | Performs a deep-dive to flesh out a design or spec |
| `/document <module-path>` | Generates MDX documentation for a feature |
| `/commit` | Creates a conventional commit for staged changes |
| `/create-plan <slug>` | Creates a new plan file in `.agents/plans/` |

Sources: [CONTRIBUTING.md:60-84](CONTRIBUTING.md#L60-L84)

### Agent Artifacts
AI-generated files are stored in the `.agents/` directory:
- **Plans**: Feature specs and implementation steps.
- **Scratches**: Temporary notes.
- **Justifications**: Technical rationale for decisions.

Contributors are responsible for validating every line of AI-generated code.
Sources: [CONTRIBUTING.md:86-96](CONTRIBUTING.md#L86-L96)

## Code Style and Technical Patterns

The project prioritizes functional programming patterns over object-oriented structures and emphasizes explicit type definitions.

### TypeScript Conventions
- Use `type` instead of `interface`.
- Use arrow functions for all function definitions.
- Implement early returns and guard clauses to reduce nesting.
- Prefix Zod schemas with `Z` and their inferred types with `T`.

Sources: [CODE_STYLE.md:18-35](CODE_STYLE.md#L18-L35), [CODE_STYLE.md:71-77](CODE_STYLE.md#L71-L77), [AGENTS.md:19-30](AGENTS.md#L19-L30)

### Component Structure
React components must be functional. Files should be structured in the following order:
1. Exported component.
2. Subcomponents.
3. Helpers.
4. Static content.
5. Types.

Sources: [AGENTS.md:20-25](AGENTS.md#L20-L25)

### Import Organization
Imports follow a specific hierarchy separated by blank lines:
1. React imports.
2. Third-party libraries (alphabetical).
3. Internal `@documenso/*` packages.
4. Relative imports.

Sources: [CODE_STYLE.md:50-68](CODE_STYLE.md#L50-L68)

## Testing and Quality Assurance

Documenso follows a high-value testing philosophy, prioritizing behavior coverage over line coverage.

### Testing Principles
- **No Mocking**: If a test requires mocks, it should be a Playwright E2E test against a real database and server.
- **High Value**: Write few tests that cover happy paths and adversarial paths (e.g., wrong user, expired token).
- **Failure Assertions**: Every assertion must be capable of failing; do not use `expect(true).toBe(true)`.
- **Vitest**: Reserved only for pure functions in `packages/lib` and `packages/signing`.

Sources: [AGENTS.md:59-70](AGENTS.md#L59-L70)

### Command Reference
| Task | Command |
| :--- | :--- |
| Build all packages | `npm run build` |
| Run E2E tests | `npm run test:e2e` |
| Single E2E test | `CI=true npm run test:dev -w @documenso/app-tests -- <path>` |
| Typecheck App | `npm run typecheck -w @documenso/remix` |
| Lint & Fix | `npm run lint:fix` |

Sources: [AGENTS.md:3-13](AGENTS.md#L3-L13)

## Documentation Standards

Documentation is written in MDX and resides in `apps/docs/`. It serves three audiences: Users, Developers, and Self-hosters.

```mermaid
flowchart TD
    subgraph Documenso_Docs
        A[index.mdx] --> B[Getting Started]
        A --> C[Users]
        A --> D[Developers]
        A --> E[Self-hosting]
    end
    C --> C1[Documents]
    C --> C2[Templates]
    D --> D1[API/SDK]
    D --> D2[Webhooks]
    E --> E1[Deployment]
    E --> E2[Configuration]
```

The diagram shows the hierarchical structure of the documentation directory and its audience-based navigation.
Sources: [WRITING_STYLE.md:27-56](WRITING_STYLE.md#L27-L56)

### Writing Principles
- **Direct Tone**: Use second person ("you") and imperative voice.
- **Task-based**: Organize by what users want to do, not feature hierarchy.
- **No Jargon**: Avoid assuming document signing domain knowledge.
- **Code Examples**: Must be valid TypeScript and show progressive complexity.

Sources: [WRITING_STYLE.md:8-25](WRITING_STYLE.md#L8-L25), [WRITING_STYLE.md:120-131](WRITING_STYLE.md#L120-L131)

## Conclusion

Contributing to Documenso requires strict adherence to security protocols and technical standards. By focusing on detailed issue reporting for the general community and rigorous functional programming and testing patterns for trusted contributors, the project maintains a high level of trust and code integrity as an open-source DocuSign alternative.
