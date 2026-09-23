# Dongino Agent Instructions

This file is the permanent repository-level instruction map for AI coding agents.

## Read before changing anything

For every task, read only the documentation relevant to the requested scope:

- Product and architecture source of truth: `docs/MASTER_SPEC.md`
- Delivery plan, phases, feature register, skills, and execution protocol: `docs/ROADMAP.md`
- Locked decisions: `docs/DECISIONS.md`
- Architecture notes: `docs/architecture/`
- Product notes: `docs/product/`
- Active execution plans: `docs/exec-plans/active/`

If documents conflict, stop and report the conflict. Do not guess which rule wins.

## Permanent execution rules

1. Modify only files and modules required by the explicitly requested task.
2. No opportunistic refactoring, cleanup, renaming, formatting, dependency upgrades, or architectural changes outside task scope.
3. Do not change shared APIs, database schema, authentication behavior, financial rules, security boundaries, or approved architecture unless the task explicitly requires it.
4. If a task requires an out-of-scope dependency or change, stop and report it before expanding scope.
5. Preserve existing behavior unless the task explicitly requests a behavior change.
6. Never weaken tests, validation, authorization, tenant isolation, financial verification, privacy controls, or security controls merely to make a task pass.
7. After every implementation, inspect the final diff/status and remove or explain unrelated changes.
8. Run checks appropriate to the touched scope when they exist.
9. Keep every implementation task small enough to review, test, commit, and roll back independently.
10. Repository documentation is the source of truth for approved product and architecture decisions.
11. Do not invent undecided technology choices. Record material decisions before implementing them.
12. Future-ready does not mean future-built: do not implement later-phase features early unless the task explicitly changes the roadmap.

## Dongino invariants that always matter

- Multi-user / multi-tenant from day one.
- Workspace is the ownership/authorization boundary.
- User and Friend are distinct entities.
- Financial amounts use integer toman values.
- Deterministic financial source of truth must never be replaced by cache or AI output.
- Cache is rebuildable and never authoritative.
- AI/OCR/voice may create drafts, but authoritative financial mutations require deterministic validation and user confirmation where specified.
- The public marketing/SEO surface is separate from the authenticated/private app surface.

## Repository skills

For any task that modifies repository files, apply the workflow in `skills/dongino-scoped-change-guard/SKILL.md` before editing and again before completion. Domain-specific skills may add stricter rules later.

For tasks that change existing behavior or carry regression risk, also apply `skills/dongino-regression-guard/SKILL.md`. Use it alongside the Scoped Change Guard: the Scoped Change Guard limits what may change, while the Regression Guard verifies that affected and adjacent behavior remains correct.

For implementation, bug-fix, migration, database/repository, authentication/tenant-isolation, UI-flow, pure-logic, or financial-logic tasks, apply `skills/dongino-testing-standard/SKILL.md` to map the change to its required test layers. A task is not complete while a required scope-related check fails; missing required coverage must be reported as a gap.

## Task completion

Follow `docs/DEVELOPMENT_PROTOCOL.md` for task lifecycle, risk classification, review, acceptance, commit, and execution-plan requirements.

A task is not complete merely because code was generated. A completed task must satisfy its explicit Definition of Done and include the relevant verification results.

Do not proceed into later roadmap phases unless the current task authorizes it.
