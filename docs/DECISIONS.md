# Dongino Decision Log

This document records product and architecture decisions that are currently locked. It is derived from the approved roadmap/specification and should be updated when a decision is intentionally changed.

| ID | Decision | Rationale | Status | Revisit At |
| --- | --- | --- | --- | --- |
| D001 | Build Dongino as multi-user / multi-tenant from day one. | Retrofitting tenant isolation later is risky and expensive. | Locked | Only if product direction fundamentally changes. |
| D002 | Use Workspace-based ownership/authorization model. | Supports future shared groups, managers, and collaboration better than `owner_user_id` everywhere. | Locked | P2 architecture review. |
| D003 | User and Friend are distinct entities. | A financial friend may not be registered; later linking must remain possible. | Locked | P5 implementation. |
| D004 | Codex is the primary coding agent; Sites is primarily for UI/prototyping. | Keeps production code and version control independent of Sites runtime. | Locked | If tool capabilities materially change. |
| D005 | Git/GitHub is the source of truth for code. | Enables diff, rollback, review, and atomic task workflow. | Locked | — |
| D006 | Future-ready, not future-built. | Architect for later features without building community, ads, or AI prematurely. | Locked | Each phase gate. |
| D007 | Financial amounts are integer toman and the finance engine is deterministic. | Avoids floating-point ambiguity and preserves financial invariants. | Locked | P7-P8. |
| D008 | Cache is rebuildable and never source of truth. | Prevents cache drift from corrupting financial truth. | Locked | P9. |
| D009 | AI/OCR/voice cannot directly commit authoritative financial records. | AI creates drafts; confirmation and deterministic validation precede save. | Locked | P12/P15. |
| D010 | Development is atomic and scope-preserving. | Fits Codex limits and reduces regression risk. | Locked | Every task. |
| D011 | Dongino has two distinct web surfaces: the functional app and a public marketing/SEO surface. | The app remains the product while the public landing surface supports discovery without exposing private content. | Locked | P10A implementation or if deployment topology materially changes. |
| D012 | Select and record the baseline implementation stack through an explicit Stack Decision Gate at the start of P1 before stack-dependent foundation work; P2 consumes that approved stack rather than selecting it. | Removes the P1/P2 circular dependency and prevents agents from silently inventing technology choices. | Locked | Only if phase sequencing materially changes. |
| D013 | Vercel may be used as an initial deployment platform, but Dongino must remain independently deployable to a standard Linux VPS without application rewrite or reliance on Vercel-specific runtime services. Shataban Host is the current preferred VPS destination, not an architectural dependency. | Preserves early deployment convenience and the intended Vercel-to-VPS migration path while preventing vendor lock-in or provider-specific redesign. | Locked | Only through a later explicit deployment-architecture decision. |
| D014 | Approve the Dongino baseline stack: Next.js App Router, TypeScript strict mode, Node.js 24 LTS, pnpm, standard PostgreSQL, Better Auth, Tailwind CSS, Vitest, Playwright, and GitHub Actions. Vercel remains optional initially and standard Linux VPS portability is required. | Gives P1 a bounded, portable implementation baseline while preserving D013 and leaving provider-specific and P2 data-access choices explicit. | Locked | Only through a new explicit stack decision with migration and phase impact. |
| D015 | Supabase is excluded from the Dongino application stack. Its potential responsibilities are assigned to standard PostgreSQL, Better Auth, Dongino authorization/business logic, provider-independent S3-compatible storage, repository-controlled PostgreSQL migrations, and future provider-independent realtime/jobs infrastructure. | Prevents an implicit backend-as-a-service dependency and preserves ownership, tenant boundaries, provider portability, and explicit later-phase choices. | Locked | Only through a new explicit architecture decision with security, portability, and migration impact. |

## Change rule

Do not silently rewrite a locked decision. If a task requires changing one, document the proposed change, rationale, affected phases, and migration impact before implementation.
