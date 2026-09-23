---
name: dongino-testing-standard
description: Map each Dongino change type to the minimum required test layers and evaluate their results. Use for implementation, bug-fix, migration, database/repository, auth or tenant-isolation, UI-flow, pure-logic, and financial-logic tasks.
---

# Dongino Testing Standard

Use this skill to determine which test layers a task requires and whether their results are sufficient for completion.

This skill complements the other repository guards:

- `dongino-scoped-change-guard` controls which files and behaviors may change.
- `dongino-regression-guard` identifies changed, preserved, and adjacent behavior that needs evidence.
- This Testing Standard maps the classified change to required test layers and defines how their results affect task completion.

Do not use this skill to select or introduce a test framework, technology stack, CI system, or database. Use only testing infrastructure already approved and available for the task unless a separate task explicitly authorizes those decisions.

## Required inputs

Before implementation, identify:

- Task ID, objective, and bounded scope.
- Every applicable change type from the required mapping below.
- The behavior and risks identified by the Regression Guard when it applies.
- Existing test commands, suites, fixtures, environments, and repository conventions.
- Required domain-specific guards and the task Definition of Done.

If the change spans multiple types, apply every matching row. One test layer does not replace another required layer unless the repository explicitly documents equivalent coverage.

## Required test mapping

| Change type | Required verification |
| --- | --- |
| Pure logic | Unit tests |
| Database/repository | Integration tests |
| Auth / tenant isolation | Security tests plus negative-access tests |
| UI/user flow | End-to-end tests |
| Bug fix | A regression test that reproduces the bug and protects the corrected behavior |
| Migration | Migration rehearsal plus data-integrity verification |
| Financial logic | Deterministic tests, invariant checks, and relevant regression tests |

These requirements are additive. For example, a financial bug fix in repository code requires the applicable integration, regression, deterministic, and invariant coverage.

## Workflow

### 1. Classify the change

List every applicable mapping row before editing. Base the classification on behavior and data boundaries, not filenames alone.

For each row, name the specific risk the required verification must detect. Keep this list inside the task scope established by the Scoped Change Guard.

### 2. Inspect existing test coverage

Locate the closest existing tests, commands, fixtures, and conventions for each required layer.

Determine whether the required test already exists, needs a focused scope-related addition or update, or is missing entirely. Do not treat a differently scoped test as coverage merely because it uses the same component.

If a required test or its infrastructure does not exist, report it as a testing gap. Add a test only when it is directly related to the task scope and the repository already has the approved infrastructure needed to run it.

### 3. Select the minimum sufficient set

Choose the smallest set of tests that covers every applicable mapping row and the relevant risks identified by the Regression Guard.

New or updated tests must be directly tied to the task's changed behavior, preserved contract, boundary, or failure mode. Do not add speculative coverage for unrelated modules or future features.

### 4. Run the required verification

Run the selected checks using existing repository commands and environments. Record each command and result.

For migrations, rehearse the supported migration path and verify affected data remains valid. For auth or tenant isolation, include attempts that must be denied. For financial logic, use deterministic inputs and assert the relevant invariants exactly.

If a required check cannot run, record the concrete reason and the resulting coverage gap. Do not mark an unavailable check as passed.

### 5. Evaluate failures

Classify each failure as scope-related, confirmed pre-existing, or unrelated to the task.

- A scope-related required failure means the task is not done.
- A confirmed pre-existing or unrelated failure must be reported with evidence.
- Do not expand task scope to fix an unrelated failure.
- Do not hide any failure by changing configuration, fixtures, expectations, or reporting.

### 6. Re-run after changes

After implementation, re-run all scope-related required checks affected by the change. When the Regression Guard requires before/after comparison or adjacent checks, include those results in the same verification record.

## Mandatory test-preservation rules

Never make a task pass by:

- Deleting a test.
- Skipping, disabling, quarantining, or filtering out a failing test.
- Weakening assertions, expected values, invariants, negative-access cases, fixtures, or failure conditions.
- Replacing meaningful verification with a snapshot or mock that no longer proves the required behavior.

A test expectation may change only when the task explicitly authorizes a contract change and the new expectation is directly supported by repository source-of-truth documents. Report that change explicitly.

## Stop conditions

Stop and report instead of claiming completion when:

- A required scope-related test fails.
- The only path to a passing result is to delete, skip, disable, bypass, or weaken a test.
- Required coverage is missing and adding it would require an unauthorized framework, technology stack, CI, database, environment, or broader change.
- A required migration rehearsal, data-integrity check, security denial case, deterministic financial check, or invariant check cannot be performed.
- An unrelated failure would require expanding the authorized scope to resolve.
- The required test type or intended behavior conflicts with repository source-of-truth documents.

## Completion report

Report:

- Task ID and every applicable change type.
- Required test layers derived from the mapping.
- Tests added or updated and why each is in scope.
- Commands/checks run and their pass, fail, or not-run result.
- Scope-related, pre-existing, and unrelated failures, clearly separated.
- Missing required tests or infrastructure as explicit testing gaps.
- Whether all required scope-related verification passed and the task meets the testing Definition of Done.

Combine this report with the Scoped Change Guard diff audit and the Regression Guard behavior report when they apply; do not repeat their responsibilities.
