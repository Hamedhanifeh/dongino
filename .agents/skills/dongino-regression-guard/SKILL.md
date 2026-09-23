---
name: dongino-regression-guard
description: Verify that a Dongino implementation change satisfies its requested behavior without silently breaking existing behavior. Use after any behavior-changing code, configuration, schema, API, auth, finance, UI, or migration change.
---

# Dongino Regression Guard

Apply this skill after the scoped change boundary is established and before a task is declared complete.

## 1. Define the regression surface

Identify the smallest set of behavior that could reasonably be affected:

- Direct behavior changed by the task.
- Adjacent contracts used by the changed code.
- Persisted data or migration behavior.
- Authorization and tenant boundaries touched by the change.
- Financial invariants touched by the change.
- User-visible states and flows touched by the change.

Do not expand into unrelated system-wide testing unless the task or risk level requires it.

## 2. Preserve existing contracts

Unless the task explicitly changes them, preserve:

- Existing API and data contracts.
- Existing validation behavior.
- Existing permissions and privacy boundaries.
- Existing financial semantics.
- Existing supported UI flows and states.
- Existing error-handling behavior.

If an existing contract must change, stop unless the task explicitly authorizes that change.

## 3. Select regression checks by risk

Use the narrowest sufficient checks, then broaden for high-risk domains.

### Standard-risk changes
Run:
- Tests directly covering the changed behavior.
- Tests for adjacent shared helpers/components touched by the change.
- Relevant type/lint/build checks when available.

### High-risk changes
Auth, tenant isolation, database migrations, finance, settlement, verification, privacy, and release tasks require:
- Direct positive-path tests.
- Negative/denial-path tests where applicable.
- Relevant integration tests.
- Existing domain regression suite.
- Explicit verification that no control was weakened to make tests pass.

## 4. Bug fixes require a regression test

For a bug fix:
1. Add or identify a test that would fail before the fix.
2. Implement the smallest fix.
3. Confirm the regression test now passes.
4. Confirm adjacent existing tests still pass.

Do not accept a bug fix that has no reproducible verification when a test can reasonably be written.

## 5. Never make the suite lie

Do not:
- Delete or skip failing tests merely to get green.
- Loosen assertions without task authorization.
- Disable validation, authorization, tenant checks, privacy checks, or financial verification.
- Convert a deterministic failure into an ignored warning to pass the task.

If an unrelated existing failure blocks verification, report it separately.

## 6. Final regression report

Completion output must state:
- What changed.
- What existing behavior was considered at risk.
- Which checks/tests were run.
- Pass/fail results.
- Any unverified risk that remains.
- Confirmation that no unrelated behavior was intentionally changed.

A task is not complete if a material regression risk remains unverified without being explicitly reported.
