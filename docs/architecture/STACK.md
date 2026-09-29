# Dongino Baseline Stack

> Task: DNG-P1-001  
> Status: Approved baseline  
> Phase: P1 — Repository & Development Foundation  
> Approved: 2026-09-29

This document is the canonical baseline implementation-stack decision for Dongino. It approves architecture choices only; it does not authorize application scaffolding, dependencies, schema, migrations, CI workflows, or deployment configuration.

## Approved stack

| Area | Approved baseline | Rationale and boundary |
| --- | --- | --- |
| Application | Next.js with App Router | Provides the application framework while keeping product behavior in the Dongino codebase. No application implementation is part of this decision. |
| Language | TypeScript with strict mode | Makes contracts and domain boundaries explicit and checkable. |
| Runtime | Node.js 24 LTS | Uses a supported long-term runtime suitable for both managed deployment and a standard Linux VPS. |
| Package manager | pnpm | Establishes one reproducible package-management convention for later foundation work. |
| Database | Standard PostgreSQL, accessed directly through approved application infrastructure | PostgreSQL is the authoritative database engine and remains portable across compliant providers. The remote provider and hosting topology are deferred. |
| Authentication | Better Auth | Supplies standard authentication primitives so Dongino does not build password hashing, session cryptography, token primitives, or similar security-sensitive mechanisms from scratch. |
| Authorization | Dongino application and domain logic, bounded by Workspace | Authentication does not own domain access rules. Multi-tenant isolation and Workspace authorization remain Dongino responsibilities. |
| Styling | Tailwind CSS, with CSS variables/design tokens permitted | Supports the later RTL, theme, and design-system work without defining that implementation now. |
| Unit and deterministic testing | Vitest | Provides the baseline for pure and deterministic logic tests. |
| End-to-end testing | Playwright | Provides browser-level verification for user flows. |
| Database integration testing | Real PostgreSQL behavior | Database and repository correctness must not rely on mock-only verification. Exact test topology is deferred to foundation and architecture tasks. |
| Continuous integration | GitHub Actions | Establishes the baseline CI platform; no workflow is created by this decision. |
| Initial deployment option | Vercel, optional | May provide early convenience, but cannot become an application-runtime or service dependency. |
| Portable deployment target | Standard Linux VPS | Dongino must move from Vercel to a standard Linux VPS without an application rewrite. Shataban Host is preferred currently, not required. |
| Persistent media | Provider-independent S3-compatible object-storage abstraction | Persistent files must not depend on the application-server filesystem. The provider is deferred. |

Business APIs and backend logic live inside the Dongino codebase. PostgreSQL access must use approved, provider-independent application infrastructure. The exact ORM, query builder, SQL tooling, and migration tool are not selected here.

## No Supabase

Supabase is not part of Dongino's baseline application stack. It must not appear as a dependency, implementation requirement, or future default assumption. In particular, Dongino does not use Supabase as a database, authentication, storage, realtime, or backend-as-a-service platform, and does not depend on a Supabase client or Supabase SQL/RPC behavior.

| Responsibility | Dongino baseline replacement |
| --- | --- |
| Database | Standard PostgreSQL |
| Authentication | Better Auth |
| Authorization | Dongino application/domain logic with Workspace boundaries |
| Storage | Provider-independent S3-compatible abstraction |
| Realtime | Future provider-independent Dongino implementation |
| Business APIs | Dongino codebase |
| Migrations | Repository-controlled, versioned standard PostgreSQL migrations |
| Background jobs | Future provider-independent infrastructure |

## Database and migration constraints

- PostgreSQL is authoritative; a future provider must expose standard, portable PostgreSQL behavior.
- Local development may use standard PostgreSQL through Docker/Compose in a later authorized task.
- Migrations must be version-controlled in the repository, target standard PostgreSQL, and remain provider-independent.
- P2 selects the exact PostgreSQL query and migration abstraction. This document does not approve Prisma, Drizzle, Kysely, raw-SQL tooling, or any other option.
- The remote PostgreSQL provider, hosting topology, and self-hosted topology remain deferred.

## Authentication, authorization, and tenant constraints

- Better Auth handles authentication primitives through standard secure library mechanisms, including sessions and credential-related flows such as email verification and password reset when implemented.
- Dongino must not implement password hashing, session cryptography, token primitives, or other security-sensitive cryptography from scratch.
- Dongino owns authorization and all domain access rules; Better Auth must not become the source of Workspace permissions.
- Workspace remains the main ownership and authorization boundary.
- Multi-user and multi-tenant isolation is mandatory from the first implementation phase.
- User and Friend remain separate entities.
- Exact database authorization architecture is finalized in P2/P3. No Supabase RLS assumption is permitted.

## Deployment portability

D013 remains fully in force:

- Vercel may be used for development, preview, staging, or early production convenience, but it remains optional.
- Application runtime and core behavior must not require Vercel-only KV, Blob, Cron, Edge-only behavior, or similar proprietary runtime services unless a later explicit decision authorizes them.
- Dongino must remain deployable to a standard Linux VPS without application rewrite.
- The intended migration path is `Vercel initially → standard Linux VPS later`.
- Shataban Host is the currently preferred future VPS provider, but it is not an architectural dependency.
- Environment configuration must remain portable, and persistent files must not rely on the application-server filesystem.
- Future Linux deployment should remain compatible with Docker-based deployment, but Docker topology and files are not selected or created by this decision.

## Deferred decisions

The following remain intentionally unlocked until their authorized roadmap task:

- Remote PostgreSQL provider and PostgreSQL hosting topology.
- ORM/query builder and migration tool.
- Object-storage provider.
- Nginx versus Caddy.
- Monitoring and error-tracking providers.
- Redis/cache provider.
- Queue/background-job and cron providers.
- SMTP/transactional-email provider; email architecture must remain SMTP/provider-independent.
- Push-notification provider.
- OCR, AI, and voice providers.
- Search provider.
- CDN topology.
- Self-hosted database topology.
- Final realtime implementation; standard WebSocket, SSE, or another provider-independent design may be evaluated in its roadmap phase.

Deferral is not permission to choose a default silently. Each material choice requires its authorized decision task before implementation.

## P2 handoff

- P2 consumes this approved P1 stack and must not silently re-select or replace it.
- P2 finalizes application architecture, domain/data model, tenant boundaries, storage abstraction, and the exact standard-PostgreSQL query and migration abstraction.
- P2/P3 finalize the database authorization design without assuming Supabase RLS.
- Any material change to this baseline stack requires an explicit new entry in `docs/DECISIONS.md`, including rationale and downstream impact, before implementation.

