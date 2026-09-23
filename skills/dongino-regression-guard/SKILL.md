---
name: dongino-regression-guard
description: Prevent regressions when Dongino tasks change existing behavior or put it at risk. Use alongside the Scoped Change Guard to identify affected and adjacent behavior and run the smallest sufficient baseline and targeted checks without weakening tests.
---

# Dongino Regression Guard

Use this workflow for tasks that change existing behavior or have a credible risk of breaking it.

This skill complements `dongino-scoped-change-guard`: the Scoped Change Guard controls the change boundary and final diff, while this guard defines the behavioral evidence required inside that boundary. Apply both when both conditions are present.

## Required inputs

Before implementation, identify:

- Task ID, objective, and the intended behavior change.
- Existing behavior, contracts, invariants, and user-visible outcomes that must remain intact.
- Affected entry points, callers, consumers, data flows, and error paths.
- Available test suites, check commands, and any relevant pre-change results.
- Required domain guards, Definition of Done, and explicitly accepted behavior changes.

If the intended behavior or preserved contract is unclear, stop rather than treating the current implementation as the specification.

## Workflow

### 1. Identify behaviors at risk

Create a short risk map before editing:

- **Changed behavior:** the outcome the task intentionally changes.
- **Preserved behavior:** existing outcomes and invariants that must not change.
- **Adjacent behavior:** nearby callers, consumers, branches, failure modes, boundaries, and integrations that share the touched path.

Include relevant Dongino invariants such as tenant isolation, authorization, deterministic integer-toman finance, cache non-authority, privacy, and confirmation before authoritative AI-assisted financial writes.

Rank the risks by impact and likelihood so the highest-risk behavior receives the strongest verification.

### 2. Establish the available baseline

Before changing behavior, run the smallest existing checks that cover the risk map when those checks and their required environment are available. Record the command and result.

If a useful baseline cannot run because tests, dependencies, fixtures, services, or environment access are unavailable, record the exact limitation and use the strongest available non-destructive evidence. Do not report an unrun baseline as passing.

Pre-existing failures are evidence to preserve and report; they do not authorize unrelated fixes or weaker expectations.

### 3. Select the minimum sufficient tests

Map each material risk to the narrowest check that can detect it. Depending on the touched behavior, this may include unit, integration, authorization/security, contract, migration, UI, end-to-end, or smoke coverage.

Prefer:

- Existing focused tests closest to the changed behavior.
- A regression test that fails before a bug fix and passes after it, when practical.
- Boundary, invalid-input, failure-path, and permission cases relevant to the change.
- At least one targeted check for a directly adjacent behavior when credible regression risk exists.

Do not run broad suites merely for ceremony when narrower evidence is sufficient. Do not omit a broader required suite when shared or high-risk behavior makes it necessary.

### 4. Implement and run targeted checks

After the change, run the selected targeted checks and repeat relevant baseline checks so before/after results are comparable.

Never make a check pass by:

- Deleting, skipping, disabling, or weakening a test.
- Loosening assertions, validation, authorization, tenant isolation, financial verification, privacy controls, or failure handling.
- Accepting snapshots or generated expectations without reviewing the behavioral change.
- Hiding failures through configuration, retries, mocks, fixtures, or error suppression.

A test may change only when the task explicitly changes its documented contract. Report the old expectation, the authorized new expectation, and why the update is correct.

### 5. Verify adjacent behavior

Check the nearest behavior that could break even if the target case passes:

- Unchanged inputs and common paths through the touched component.
- Boundary values, empty states, invalid inputs, and failure/rollback paths.
- Direct callers and consumers of a changed interface or data shape.
- Authorization, cross-tenant denial, privacy, and security boundaries when relevant.
- Financial invariants, deterministic reconstruction, and atomicity when relevant.
- Cache invalidation/rebuild behavior when authoritative data changes.

Use stricter domain-specific skills when they exist. This guard does not replace their specialized checks.

### 6. Evaluate results

Classify every selected check as passed, failed, or not run with a reason.

Do not claim regression safety when a required check is failing or unavailable. Distinguish failures caused by the task from confirmed pre-existing failures, and state any remaining uncertainty.

## Stop conditions

Stop and report instead of forcing completion when:

- The intended behavior or preserved contract conflicts with repository source-of-truth documents.
- Material regression risk cannot be evaluated because required behavior, fixtures, environment, or test infrastructure is missing.
- A required check fails and fixing it would exceed the authorized task scope.
- Passing requires weakening, removing, skipping, or bypassing a test or project invariant.
- The change exposes an adjacent regression that requires a separate architectural, schema, security, financial, or shared-API decision.
- Baseline and post-change results cannot be compared well enough to support the requested claim.

## Completion report

Report:

- Task ID and intended behavior change.
- Preserved and adjacent behaviors evaluated.
- Baseline checks and their results, including exact reasons for anything not run.
- Targeted and repeated checks and their results.
- Tests added or updated, with the regression each one detects.
- Failures, pre-existing issues, remaining uncertainty, or out-of-scope follow-up.
- Whether the available evidence supports that no relevant regression was introduced.

Combine this behavioral report with the Scoped Change Guard completion report; do not duplicate its file-boundary and diff audit.
