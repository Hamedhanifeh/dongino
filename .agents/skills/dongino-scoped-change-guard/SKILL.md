---
name: dongino-scoped-change-guard
description: Keep Dongino coding and documentation changes strictly inside the explicitly requested task scope. Use for any repository-modifying task, especially when editing shared code, configuration, schemas, APIs, UI, tests, or documentation.
---

# Dongino Scoped Change Guard

Use this workflow for every task that modifies the Dongino repository.

## Required inputs

Before editing, identify:

- Task ID and objective.
- Explicit in-scope behavior or files/modules.
- Explicit forbidden changes, if provided.
- Relevant source-of-truth documents from `AGENTS.md`.
- Required tests/checks and Definition of Done.

If the task has no bounded scope, do not invent one. Ask for clarification or report the missing boundary.

## Workflow

### 1. Establish the change boundary

Write a short internal change boundary containing:

- **Must change:** only what is necessary to satisfy the task.
- **May change:** supporting files that are directly required.
- **Must not change:** unrelated behavior, APIs, schemas, dependencies, architecture, formatting, naming, or cleanup.

Do not broaden scope because an adjacent improvement looks useful.

### 2. Inspect before editing

Read the smallest relevant set of files needed to understand the requested change.

Do not mass-read or mass-rewrite unrelated areas of the repository.

If the requested change depends on an unapproved architectural, schema, authentication, security, financial, or shared-API change, stop and report the dependency before editing.

### 3. Make the minimum sufficient change

Prefer the smallest coherent implementation that satisfies the task.

Do not perform:

- Opportunistic refactors.
- Unrelated cleanup.
- Renaming outside the task.
- Broad formatting passes.
- Dependency upgrades not explicitly required.
- API/schema/auth/security changes not explicitly required.
- Deletion or redesign of existing features outside the requested behavior.

Preserve existing behavior unless the task explicitly changes it.

### 4. Verify the touched scope

Run checks appropriate to the files and behavior changed.

At minimum:

- Confirm the requested behavior or document change is present.
- Confirm directly related behavior remains intact.
- Run available tests/checks required by the task or repository instructions.

Never weaken or remove tests, validation, authorization, tenant isolation, privacy controls, or financial verification to get a passing result.

### 5. Inspect the final diff

Before declaring completion, inspect the complete diff/status.

For every changed file, answer:

- Why was this file necessary?
- Which requested requirement does this change satisfy?
- Did any unrelated formatting, generated output, lockfile churn, or incidental edit occur?

Remove unrelated changes.

If an unexpected change cannot be safely removed, report it and do not claim the task is complete.

### 6. Report completion precisely

The completion report must include:

- Task ID.
- Files changed.
- What changed in each file.
- Tests/checks run and their result.
- Any blocked or out-of-scope dependency discovered.
- Confirmation that the final diff contains no unrelated changes.

Do not claim success if the Definition of Done is not met.

## Stop conditions

Stop and report instead of expanding scope when:

- A required change conflicts with `docs/MASTER_SPEC.md`, `docs/ROADMAP.md`, `docs/DECISIONS.md`, or `AGENTS.md`.
- The task requires a technology or architecture decision that is still intentionally undecided.
- A shared API, database schema, authentication rule, tenant boundary, financial invariant, or security control must change but the task did not authorize it.
- Tests reveal an unrelated regression that cannot be resolved without leaving scope.
- The requested change is ambiguous enough that multiple materially different implementations are possible.

## Dongino-specific non-negotiables

This skill never authorizes weakening these project invariants:

- Multi-user / multi-tenant isolation.
- Workspace ownership/authorization boundaries.
- Separation of User and Friend.
- Integer-toman deterministic financial logic.
- Cache is never source of truth.
- AI output is never authoritative financial truth.
- Public SEO surfaces must not expose private/authenticated app data.

When a domain-specific skill is stricter than this skill, follow the stricter rule.
