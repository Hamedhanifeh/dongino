# Dongino Master Roadmap v1.1

> Living roadmap for Git/Codex repository context.
> Version 1.1 adds the public marketing/SEO surface and technical discoverability baseline.

## Master Roadmap

| Phase | Name | Goal | Key Work | Primary AI | Required Skills / Guards | Depends On | Exit / Definition of Done | Target Release | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P0 | Project Governance & Blueprint | Create the rules and source-of-truth documents before production coding. | Create Master Spec; classify legacy requirements Keep/Modify/Replace/Postpone/Remove; define product scope; create AGENTS.md; define task/commit/review workflow; create initial Skills. | ChatGPT → Codex | Scoped Change Guard; Regression Guard | — | Master Spec v1 approved; AGENTS.md exists; Development/Review Protocol ready; initial Skills ready; roadmap and decision log established. | Foundation | Complete |
| P1 | Repository & Development Foundation | Create a safe, reproducible development environment. | Stack Decision Gate approved and documented in `docs/architecture/STACK.md`; D013 portability evidence retained; stack-dependent foundation work is unlocked. Next establish the GitHub repo, branch/PR conventions, project skeleton, env strategy, lint/format/typecheck, test harness, CI baseline, and dev/staging/prod separation on the approved stack. | ChatGPT → Codex | Scoped Change Guard; Regression Guard; Testing Standard | P0 | Approved stack decision documented with deployment-portability evidence; clean project foundation boots locally on the approved stack; CI/check baseline passes; portable environment strategy documented; first protected baseline commit exists. | Foundation | In Progress |
| P2 | Architecture & Data Model | Finalize application architecture and the domain/data model on the approved P1 stack without building future features prematurely. | Consume—not re-select—the approved P1 stack; select the exact standard-PostgreSQL query and migration abstraction; finalize application architecture; define User/Profile/Workspace/Membership/Friend/Group/Gathering domains; tenant boundaries; schema/data model; IDs; timestamps; archive/delete rules; migration strategy; storage abstraction. | ChatGPT → Codex | DB Migration Safety; Multi-Tenant Security; Scoped Change Guard | P0-P1 | Architecture doc + ER model approved; exact PostgreSQL query/migration abstraction approved; first schema migrations pass on clean DB; no legacy single-owner assumption remains. | Foundation | Planned |
| P3 | Identity, Auth & Tenant Isolation | Build secure multi-user foundations. | Registration/login/logout/session; Profile; Workspace creation; Membership; authorization helpers; RLS/tenant policies; cross-tenant attack tests; account lifecycle baseline. | Codex | Multi-Tenant Security; Regression Guard; Testing Standard | P2 | User A cannot read/write User B workspace data; auth flows pass; security tests cover tenant isolation. | MVP | Planned |
| P4 | Design System & App Shell | Establish consistent Persian RTL UX before feature pages multiply. | RTL/mobile-first shell; typography/theme; navigation; reusable forms/modals/toasts; loading/skeleton/empty/error/retry/success states; accessibility baseline. | Sites → Codex | UI Preservation; Scoped Change Guard; Regression Guard | P1-P3 | Reusable app shell implemented and responsive; design tokens/components documented; core states verified. | MVP | Planned |
| P5 | Friends, Linking & Groups | Create the social graph needed by gatherings. | Friend CRUD/archive/search; distinguish Friend vs User; future claim/link fields; recurring Groups; group membership; invitation model baseline; privacy-aware profile fields/payment methods. | Codex | Multi-Tenant Security; Privacy Guard; Scoped Change Guard | P3-P4 | Friends and Groups are tenant-safe; Friend can exist without account; model supports later Friend↔User linking. | MVP | Planned |
| P6 | Gatherings & Invitations | Build the container for every financial/social event. | Gathering CRUD/draft/status; participants; details/date/location; invite links; guest/member access model; secure shared link foundation; permissions. | Codex | Multi-Tenant Security; Privacy Guard; Scoped Change Guard | P5 | Users can create/manage gatherings and invite participants without exposing other tenant data. | MVP | Planned |
| P7 | Expense & Split Engine | Implement the core financial source of truth. | Expense; ExpensePayment; ExpenseShare; independent payers/consumers; equal/selected/custom/quantity splits; exact integer remainder; validations; transactional writes. | Codex | Financial Integrity; Testing Standard; Regression Guard; Scoped Change Guard | P6 | All split methods pass deterministic tests; payment/share totals equal expense total; no floating-point money. | MVP | Planned |
| P8 | Settlement, Verification & Financial Safety | Make financial results trustworthy. | NetBalance; settlement minimization; finalize flow; Triple Verification A/B/C; invariants; atomicity; failure rollback; human-readable CalculationError; health states. | Codex | Financial Integrity; Regression Guard; Testing Standard; DB Migration Safety | P7 | Even 1-toman mismatch blocks finalize; settlement tests pass; failure is atomic and diagnosable. | MVP | Planned |
| P9 | Cache, Performance & Audit | Add performance without corrupting truth. | Rebuildable tenant-aware caches; dirty/rebuild/valid states; scoped recalculation; calculation/cache versioning; indexes; audit log; cache repair; performance baseline. | Codex | Financial Integrity; Regression Guard; DB Migration Safety | P8 | Cache is never source of truth; scoped rebuild verified; authoritative reports/finalize require valid current cache + verification. | MVP | Planned |
| P10 | Core Analytics, Sharing & Data Ownership | Complete the first useful product experience. | Personal monthly/category analytics; gathering analytics; private friend financial view; public/private gathering sharing; CSV/Excel/JSON export; deletion/privacy controls baseline. | Sites → Codex | Privacy Guard; Multi-Tenant Security; UI Preservation | P8-P9 | Core reports reconcile to source-of-truth data; sharing respects permissions; export works; privacy defaults are safe. | MVP / V1 | Planned |
| P10A | Public Marketing, SEO & Discoverability | Create a crawlable public acquisition surface without exposing private app data. | Public marketing/SEO landing page separate from the authenticated app experience; clear value proposition and CTA; indexability rules; title/meta description; canonical; Open Graph/social metadata; sitemap.xml; robots.txt; appropriate structured data; favicon/brand assets; semantic HTML/accessibility; mobile/performance baseline; Search Console readiness; ensure private/authenticated routes are not accidentally indexable. | ChatGPT → Sites → Codex | SEO & Public Web; UI Preservation; Scoped Change Guard; Regression Guard | P4 + P10 | Public landing is crawlable/indexable; private app surfaces are protected from unintended indexing; metadata/canonical/robots/sitemap/social previews are verified; performance/accessibility baseline passes; domain is ready for Search Console verification. | MVP Launch | Planned |
| P11 | Production Readiness & MVP Launch | Prove the system can safely leave the development cave. | Staging; production DB/storage; secrets; backups/restore rehearsal; logging/error tracking; rate limits; security review; migration rehearsal; smoke/E2E tests; domain/deployment; release gate. | ChatGPT → Codex | Release Gate; DB Migration Safety; Multi-Tenant Security; Regression Guard | P3-P10A | Release Gate passes; backup/restore tested; production deploy repeatable; monitoring active; MVP beta deployable. | MVP Launch | Planned |
| P12 | Receipts, Media & Smart Receipt Splitting | Add receipt images and AI-assisted expense entry. | Generic attachments/media; object storage; signed access; receipt upload; OCR provider abstraction; draft extraction; line-item assignment; user confirmation before financial save. | Sites → Codex | Media & Storage; Privacy Guard; Financial Integrity | P11 | Private receipt upload works; OCR never directly commits financial truth; smart split requires confirmation and passes finance validation. | V1/V2 | Planned |
| P13 | Notifications, Reminders & PWA | Make Dongino useful between sessions. | Generic notification model; payment reminders; birthday notifications; push channels; scheduling; read state; PWA/installability; weak-network/offline strategy. | Codex | Privacy Guard; Regression Guard; Scoped Change Guard | P11 | Notification infrastructure is generic; reminder/birthday permissions work; PWA baseline passes install/offline checks. | V1/V2 | Planned |
| P14 | Gallery, Gathering Chat & Activity | Add private social layers around a gathering. | Private gathering Gallery; media ACL; gathering chat; unread state; private activity feed; member permissions; moderation hooks for private spaces. | Sites → Codex | Media & Storage; Privacy Guard; Multi-Tenant Security; UI Preservation | P11-P13 | Only authorized gathering members can access media/chat; privacy and deletion behavior tested. | V2 | Planned |
| P15 | Voice, Assistant & Smart Suggestions | Add AI interaction after internal APIs are stable. | Voice-to-draft entry; Dongino Assistant over internal APIs; natural-language queries; confirmation for mutations; smart recurring member/split suggestions; AI auditability. | ChatGPT → Codex | Financial Integrity; Privacy Guard; Scoped Change Guard | P11-P14 | AI reads only authorized data; mutations require confirmation; deterministic finance engine remains authoritative. | V2/V3 | Planned |
| P16 | Community & Discovery | Build public/social discovery only after safety infrastructure exists. | Opt-in discoverability; public activities/rooms; join requests; block/report; moderation; spam/rate limits; location privacy; abuse controls; community policies. | Sites → Codex | Community Safety (create before phase); Privacy Guard; Multi-Tenant Security | P11-P15 | Safety controls ship before public discovery; discoverability defaults OFF; moderation/report/block flows tested. | V3+ | Planned |
| P17 | Advanced Analytics & Gamification | Add comparative/social insights without turning privacy into confetti. | Group stats; opt-in global leaderboard; achievements; annual Year in Review; share cards; advanced trends and comparisons. | Sites → Codex | Privacy Guard; UI Preservation; Regression Guard | P10-P16 | Comparisons are opt-in; no private data leaks; analytics reconcile to authoritative financial data. | V3+ | Planned |
| P18 | Monetization & Scale | Introduce revenue only after product value and usage are proven. | Ads architecture; ad-free/premium options; subscription/feature limits if chosen; usage analytics; storage/cost controls; scale/performance review. | ChatGPT → Codex | Release Gate; Privacy Guard; Regression Guard | P11+ | Monetization does not weaken privacy/core finance; billing/ads paths isolated; scale bottlenecks measured before optimization. | Future | Planned |

## Feature Register

| ID | Feature / Capability | Source | Decision | Planned Phase | Architecture Now? | Notes / Constraints |
| --- | --- | --- | --- | --- | --- | --- |
| F001 | Multi-user / multi-tenant accounts | User | Build | P2-P3 | Yes | Foundation; never retrofit later. |
| F002 | User profile (name, birthday, etc.) | User | Build | P3 | Yes | Keep payment methods separate from profile. |
| F003 | Payment methods / card details | Joint | Build | P3/P5 | Yes | Sensitive visibility; multiple methods possible. |
| F004 | Restaurant receipt image upload | User | Build later | P12 | Yes | Use generic Attachment/Media, not a receipt_image column. |
| F005 | Community / find people to go out with | User | Postpone | P16 | Yes, lightly | Requires moderation, report/block, privacy and abuse controls. |
| F006 | OCR / computer vision form filling | User | Build later | P12 | Yes | AI creates draft; user confirms; finance validation remains authoritative. |
| F007 | Voice form filling | User | Build later | P15 | Yes | Use same draft/confirmation pipeline as OCR. |
| F008 | Private gathering gallery | User | Build later | P14 | Yes | Object storage + ACL; no base64 images in DB. |
| F009 | Private/public chat rooms | User | Modify | P14/P16 | Yes | Private gathering chat first; public chat only with Community Safety. |
| F010 | In-app ads | User | Postpone | P18 | Lightly | Do not distort MVP UX around ad slots. |
| F011 | Loading / skeleton / empty / error states | User | Build | P4 | Yes | Part of design system from day one. |
| F012 | Strong optimized caching | User + Legacy | Build | P9 | Yes | Rebuildable, scoped, tenant-aware; never source of truth. |
| F013 | Birthday push notifications | User | Build later | P13 | Yes | Use generic Notification infrastructure. |
| F014 | Personal & gathering analytics/charts | User | Build | P10 | Yes | Must reconcile to source-of-truth finance. |
| F015 | Comparative/group/global reports | User | Modify | P17 | Yes, lightly | Group stats earlier; global leaderboard opt-in OFF by default. |
| F016 | Friend ↔ registered User linking | Assistant | Build | P5 | Yes | Friend remains valid without account; later claim/link. |
| F017 | Gathering invite links | Assistant | Build | P6 | Yes | Growth loop; secure token/permissions. |
| F018 | Payment reminders | Assistant | Build | P13 | Yes | Generic notifications; no banking dependency required. |
| F019 | Recurring Groups | Assistant | Build | P5 | Yes | Foundation for repeated gatherings/chat/gallery. |
| F020 | Private activity feed | Assistant | Build later | P14 | Yes, lightly | Event-based private feed. |
| F021 | Smart receipt line-item splitting | Assistant | Build later | P12 | Yes | Standout feature; assignment then deterministic split. |
| F022 | Dongino Assistant | Assistant | Build later | P15 | Yes | Internal APIs + confirmation for mutations. |
| F023 | Smart suggestions | Assistant | Build later | P15 | Yes, lightly | Avoid creepy inference; transparent suggestions. |
| F024 | PWA / weak-network support | Assistant | Build later | P13 | Yes | Native app remains possible later. |
| F025 | Export / data ownership / deletion | Assistant | Build | P10 | Yes | CSV/Excel/JSON + deletion lifecycle. |
| F026 | Privacy Center | Assistant | Build progressively | P3/P10/P16 | Yes | Safe defaults; granular visibility. |
| F027 | Community Safety | Assistant | Mandatory before community | P16 | Yes | Block/report/moderation/rate limits/location privacy. |
| F028 | Achievements / Year in Review | Assistant | Postpone | P17 | No heavy build | Shareable/gamified, after analytics mature. |
| F029 | Expense split engine | Legacy | Keep + adapt | P7 | Yes | Integer money; exact remainder; payer/consumer independent. |
| F030 | Settlement engine | Legacy | Keep + adapt | P8 | Yes | Gathering-level netting and transfer minimization. |
| F031 | Triple Verification A/B/C | Legacy | Keep + adapt | P8 | Yes | Independent verification; 1 toman mismatch fails. |
| F032 | Human-readable CalculationError | Legacy | Keep + adapt | P8 | Yes | Actionable diagnosis, not opaque failure. |
| F033 | Audit Log | Legacy | Keep + adapt | P9 | Yes | Tenant-aware; platform audit separate where needed. |
| F034 | Legacy admin roles | Legacy | Replace | P3/P11 | Yes | Split platform admin from workspace membership roles. |
| F035 | Private friend financial link | Legacy | Modify | P10 | Yes | Secure read-only sharing under new identity/permission model. |
| F036 | Public gathering link | Legacy | Modify | P10 | Yes | Configurable privacy and identity focus. |
| F037 | Public marketing / SEO landing page | User + Joint | Build | P10A | Yes, lightly | Dongino remains a functional app; add a separate public indexable acquisition surface. Sites may prototype it, but production lives in Git/GitHub. |
| F038 | Technical SEO / discoverability baseline | Joint | Build | P10A | Yes, lightly | Metadata, canonical, sitemap, robots, social previews, appropriate structured data, favicon/brand assets, performance/indexability and Search Console readiness. Private app routes must not leak into search. |

## AI & Skills Matrix

| Work Type | Primary AI | Secondary / Review | Required Context | Skills / Guards | Rule |
| --- | --- | --- | --- | --- | --- |
| Product decisions / architecture | ChatGPT | Codex for feasibility checks | Master Spec, Architecture, Decision Log | — | Decide before implementation. |
| Backend / database / API implementation | Codex | ChatGPT review | Relevant spec + current task + AGENTS.md | Scoped Change Guard; Regression Guard; relevant domain skill | Codex receives only current task context. |
| UI exploration / prototype | Sites | ChatGPT review → Codex production integration | SITES_BRIEF + screen requirements | UI Preservation; Scoped Change Guard | Sites must not redefine backend/business rules. |
| Production UI integration | Codex | ChatGPT review | Approved UI + design system + task | UI Preservation; Regression Guard | Reuse components; no unrelated redesign. |
| Database migration | Codex | ChatGPT review | Schema + migration rules + task | DB Migration Safety; Multi-Tenant Security | Never edit production manually; rehearse migrations. |
| Financial logic | Codex | ChatGPT review | FINANCIAL_RULES + tests | Financial Integrity; Testing Standard; Regression Guard | Deterministic engine is authoritative. |
| Security / tenant isolation | Codex | ChatGPT review | SECURITY + architecture | Multi-Tenant Security; Testing Standard | Cross-tenant negative tests mandatory. |
| Release / deployment | Codex | ChatGPT decision gate | Release checklist + env docs | Release Gate; Regression Guard; DB Migration Safety | No deploy before gate passes. |
| AI/OCR/voice features | Codex | ChatGPT architecture/review | AI pipeline spec + privacy + finance rules | Privacy Guard; Financial Integrity | AI outputs drafts; financial mutations require confirmation. |
| Public marketing / SEO surface | ChatGPT → Sites → Codex | ChatGPT review | Master Spec + SEO/public-web brief + approved design system | SEO & Public Web; UI Preservation; Scoped Change Guard | Public landing is indexable; authenticated/private app surfaces are not accidentally exposed to crawlers. |

## Skill Backlog

| Priority | Skill | Needed By | Purpose | Status | Where It Applies |
| --- | --- | --- | --- | --- | --- |
| Critical | Dongino Scoped Change Guard | P0 | Limit edits to task scope; inspect diff; revert unrelated changes. | Ready in repo | Codex; mirrored as rules for Sites |
| Critical | Dongino Regression Guard | P0/P1 | Require relevant tests and prevent silent breakage. | Ready in repo | Codex |
| Critical | Dongino Testing Standard | P1 | Map change types to unit/integration/security/E2E/regression tests. | Ready in repo | Codex |
| Critical | Dongino DB Migration Safety | P2 | Safe additive/versioned migrations, rehearsal and data-loss checks. | Create before P2 | Codex |
| Critical | Dongino Multi-Tenant Security | P2/P3 | Enforce tenant boundaries and negative authorization tests. | Create before P2 | Codex |
| Critical | Dongino Financial Integrity | P7 | Preserve source-of-truth, integer money, transactions and verification. | Create before P7 | Codex |
| High | Dongino UI Preservation | P4 | Preserve RTL/design system/components and prevent unrelated redesign. | Create before P4 | Codex + Sites guidance |
| High | Dongino Privacy Guard | P3/P5 | Safe handling/visibility of sensitive profile, payment, media and sharing data. | Create before P3 | Codex |
| High | Dongino Release Gate | P11 | Standardize staging, migration, smoke, backup and production checks. | Create before P11 | Codex |
| High | Dongino Media & Storage | P12 | Object storage, signed access, validation, compression and ACL. | Create before P12 | Codex |
| Later | Dongino Community Safety | P16 | Moderation, block/report, rate limits, discoverability and location privacy. | Create before P16 | Codex |
| High | Dongino SEO & Public Web | P10A | Protect indexability boundaries and standardize public landing metadata, sitemap/robots, canonical, social previews, structured data and pre-launch SEO checks. | Create before P10A | ChatGPT guidance; Codex; mirrored as Sites constraints |

## Execution Protocol

| Step | Owner / Tool | Required Output | Hard Rule |
| --- | --- | --- | --- |
| 1 | ChatGPT | Define Task ID, objective, scope, dependencies, tool, skills, files, forbidden changes, tests, DoD. | No coding task starts without a bounded scope. |
| 2 | User | Send exactly the provided task package to the named AI. | Do not combine unrelated tasks to save prompts. |
| 3 | Codex or Sites | Implement only requested scope and report changed files/results. | No opportunistic refactor or unrelated cleanup. |
| 4 | Codex | Run required tests/typecheck/lint/security checks as applicable. | A task is not done because code was generated. |
| 5 | Codex | Inspect git diff and remove unrelated modifications. | Unexpected diff = task failure until explained/fixed. |
| 6 | User → ChatGPT | Provide diff/test result/summary for review when task is material or risky. | Financial, auth, migration and release tasks always require review. |
| 7 | ChatGPT | Accept, request targeted fix, or reject; update decision/roadmap status. | No vague 'looks good' for critical gates. |
| 8 | Codex / Git | Commit accepted task as an independent logical change. | One task should be rollbackable without undoing unrelated work. |
| 9 | Roadmap | Advance status and unlock dependent task. | Roadmap is a living control document, not decoration. |

## Decision Log

| ID | Decision | Rationale | Status | Revisit At |
| --- | --- | --- | --- | --- |
| D001 | Build Dongino as multi-user / multi-tenant from day one. | Retrofitting tenant isolation later is risky and expensive. | Locked | Only if product direction fundamentally changes. |
| D002 | Use Workspace-based ownership/authorization model. | Supports future shared groups/managers/collaboration better than owner_user_id everywhere. | Locked | P2 architecture review. |
| D003 | User and Friend are distinct entities. | A financial friend may not be registered; later linking must be possible. | Locked | P5 implementation. |
| D004 | Codex is primary coding agent; Sites is primarily UI/prototyping. | Keeps production code/version control independent of Sites runtime. | Locked | If tool capabilities materially change. |
| D005 | Git/GitHub is source of truth for code. | Enables diff, rollback, review and atomic task workflow. | Locked | — |
| D006 | Future-ready, not future-built. | Architect for later features without building community/ads/AI prematurely. | Locked | Each phase gate. |
| D007 | Financial amounts are integer toman and finance engine is deterministic. | Avoid floating-point ambiguity and preserve legacy financial invariants. | Locked | P7-P8. |
| D008 | Cache is rebuildable and never source of truth. | Prevents cache drift from corrupting financial truth. | Locked | P9. |
| D009 | AI/OCR/voice cannot directly commit authoritative financial records. | AI creates drafts; user confirmation + deterministic validation precede save. | Locked | P12/P15. |
| D010 | Development is atomic and scope-preserving. | Fits Codex limits and reduces regression risk. | Locked | Every task. |
| D011 | Dongino has two distinct web surfaces: the functional app and a public marketing/SEO surface. | The app must remain the product itself, while a crawlable public landing surface explains the product and supports organic acquisition without exposing private/authenticated content. | Locked | P10A implementation or if deployment topology materially changes. |
| D012 | Select and record the baseline implementation stack through an explicit Stack Decision Gate at the start of P1 before stack-dependent foundation work; P2 consumes that approved stack rather than selecting it. | Removes the P1/P2 circular dependency and prevents agents from silently inventing technology choices. | Locked | Only if phase sequencing materially changes. |
| D013 | Vercel may be used as an initial deployment platform, but Dongino must remain independently deployable to a standard Linux VPS without application rewrite or reliance on Vercel-specific runtime services. Shataban Host is the current preferred VPS destination, not an architectural dependency. | Preserves early deployment convenience and the intended Vercel-to-VPS migration path while preventing vendor lock-in or provider-specific redesign. | Locked | Only through a later explicit deployment-architecture decision. |
| D014 | Approve the Dongino baseline stack: Next.js App Router, TypeScript strict mode, Node.js 24 LTS, pnpm, standard PostgreSQL, Better Auth, Tailwind CSS, Vitest, Playwright, and GitHub Actions. Vercel remains optional initially and standard Linux VPS portability is required. | Gives P1 a bounded, portable implementation baseline while preserving D013 and leaving provider-specific and P2 data-access choices explicit. | Locked | Only through a new explicit stack decision with migration and phase impact. |
| D015 | Supabase is excluded from the Dongino application stack. Its potential responsibilities are assigned to standard PostgreSQL, Better Auth, Dongino authorization/business logic, provider-independent S3-compatible storage, repository-controlled PostgreSQL migrations, and future provider-independent realtime/jobs infrastructure. | Prevents an implicit backend-as-a-service dependency and preserves ownership, tenant boundaries, provider portability, and explicit later-phase choices. | Locked | Only through a new explicit architecture decision with security, portability, and migration impact. |

## Legacy Mapping

| Legacy Area | Decision | New Home | Migration Note |
| --- | --- | --- | --- |
| Stage 1 Core finance | Keep + adapt | P6-P8 | Preserve finance concepts; add tenant/workspace ownership and production architecture. |
| Stage 2 financial profile | Keep + adapt | P10 | Actual Spend remains based on ExpenseShare; make user/workspace aware. |
| Stage 2 secure friend/public links | Modify | P6/P10 | Integrate with new identity, guest and privacy model. |
| Stage 3 admin roles | Replace | P3/P11 | Separate platform admin from workspace roles/permissions. |
| Stage 3 audit log | Keep + adapt | P9 | Tenant-aware audit; platform-level audit where required. |
| Stage 4 Triple Verification | Keep + adapt | P8 | Preserve independent A/B/C verification and atomic failure. |
| Error Diagnosis | Keep + adapt | P8/P11 | Actionable user/admin errors plus monitoring integration. |
| Cache V2 | Keep + adapt | P9 | Tenant-aware scoped invalidation/rebuild/versioning; never source of truth. |
