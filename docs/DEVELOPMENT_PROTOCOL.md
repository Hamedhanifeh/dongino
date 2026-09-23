# Dongino Development & Review Protocol

> Task: DNG-P0-006
> Status: Canonical governance protocol

This document defines the lifecycle for future Dongino tasks. It complements `AGENTS.md`, the repository skills, and the source-of-truth documents; it does not override them. If instructions conflict, stop and resolve the conflict before implementation.

This protocol does not select an application architecture, technology stack, framework, database, delivery system, hosting provider, or detailed branch/pull-request strategy. Those decisions require separately authorized tasks in their roadmap phase.

## Lifecycle overview

Every task follows this sequence:

1. Define the task package.
2. Pass the pre-implementation gate.
3. Make the minimum sufficient change.
4. Run required verification.
5. Assign the review class and perform the required review.
6. Record an acceptance outcome.
7. Commit an accepted task as one logical, rollbackable change.
8. Complete and archive its execution plan when one is required.

## A. Task definition

Before work begins, the task package must state:

- **Task ID:** stable identifier used in plans, reports, and commits.
- **Objective:** the outcome to achieve, not merely an activity.
- **Scope:** bounded behavior, files, modules, or documentation covered by the task.
- **Dependencies:** prerequisite tasks, decisions, artifacts, environments, or approvals.
- **Primary tool:** ChatGPT, Work, Codex, or Sites.
- **Recommended intelligence level:** include when complexity, risk, or review depth makes a recommendation useful.
- **Required skills/guards:** repository and domain workflows that must be applied.
- **Required context/files:** the smallest source-of-truth and implementation set needed for the task.
- **Allowed changes:** explicit files, modules, behaviors, or supporting artifacts that may change.
- **Forbidden changes:** boundaries that must not be crossed.
- **Required tests/checks:** verification derived from the Testing Standard, Regression Guard, domain rules, and task risk.
- **Definition of Done:** observable conditions required for completion.
- **Review requirement:** risk class, required reviewer, and evidence needed for acceptance.

A task without a bounded scope or meaningful Definition of Done is not ready for implementation.

## B. Pre-implementation gate

Before editing:

1. Read only the source-of-truth documents and implementation files relevant to the task.
2. Compare the task with `AGENTS.md`, `docs/MASTER_SPEC.md`, `docs/ROADMAP.md`, `docs/DECISIONS.md`, and any applicable domain documents or active execution plan.
3. Resolve conflicting instructions before proceeding; do not guess precedence beyond documented source-of-truth rules.
4. Confirm that scope, allowed changes, forbidden changes, tests/checks, and Definition of Done are bounded.
5. Confirm and apply all required repository and domain skills.
6. Identify any dependency on an undecided architecture, technology, shared contract, security boundary, financial rule, or product decision.
7. Stop and report the missing decision or dependency instead of inventing it or silently expanding scope.

Passing this gate means the task is ready to start; it does not pre-approve the implementation.

## C. Implementation rules

- Make the minimum sufficient change that satisfies the objective and Definition of Done.
- Do not perform unrelated refactoring, cleanup, renaming, formatting, dependency changes, or redesign.
- Do not hide scope expansion inside a supporting change. Report any newly required boundary change before making it.
- Preserve approved behavior, contracts, and Dongino invariants unless the task explicitly authorizes a change.
- Never weaken tests, validation, security, authorization, tenant isolation, privacy controls, deterministic financial rules, or source-of-truth protections to make a task pass.
- Use only existing approved infrastructure. A task cannot silently introduce or choose new technical infrastructure.
- Keep the change independently understandable, reviewable, and reversible.

## D. Verification

Before requesting review or claiming completion:

1. Apply `skills/dongino-testing-standard/SKILL.md` and run every test layer mapped to the change types.
2. Apply `skills/dongino-regression-guard/SKILL.md` when existing behavior changes or credible regression risk exists.
3. Run any stricter checks required by domain-specific skills or the task package.
4. Inspect the complete final diff and repository status.
5. Confirm that every changed file is necessary and that no generated, incidental, or unrelated change remains.
6. Classify failures as scope-related, confirmed pre-existing, or unrelated.
7. Report pre-existing and unrelated failures separately; do not expand scope to fix them without authorization.

A task is not Done while any required scope-related verification fails. A required check that could not run must be reported as a gap and evaluated during review; it must never be described as passing.

## E. Review classes

The task definition assigns a minimum review class. A reviewer or domain-specific skill may raise the class when evidence reveals greater risk.

### Low risk

Typical examples:

- Documentation-only changes.
- Small visual copy changes.
- Isolated, non-sensitive UI changes.

Low-risk tasks still require the scoped diff audit and a concrete completion report. The task package may allow acceptance from focused review evidence without a separate high-risk gate.

### Medium risk

Typical examples:

- Normal feature implementation.
- Shared UI or component behavior.
- Repository or business-logic changes that do not cross sensitive financial, security, privacy, or tenant boundaries.

Medium-risk tasks require an explicit review against the task package, verification results, and final diff before acceptance. The task definition names the appropriate reviewer.

### High risk

High-risk work always requires ChatGPT review before acceptance. Typical examples:

- Database migrations.
- Authentication or authorization.
- Tenant isolation.
- Financial calculations or settlements.
- Cache or source-of-truth logic.
- Security or privacy boundaries.
- Destructive data operations.
- Production or release changes.

This list is intentionally not exhaustive. Domain-specific skills, roadmap gates, or task-specific evidence may add stricter review requirements or elevate a task to high risk.

## F. Completion report

Every implementation task reports:

- Task ID.
- Exact files changed.
- Purpose of each changed file.
- Tests and checks run.
- Result of each test or check.
- Known gaps and checks not run, with reasons.
- Out-of-scope or pre-existing issues discovered.
- Confirmation that the final diff contains no unrelated changes.

The report must distinguish completed evidence from assumptions and must not hide uncertainty.

## G. Acceptance outcomes

Every review ends with one of these explicit outcomes:

### ACCEPT

The objective, scope, Definition of Done, required verification, and review gate are satisfied. Any disclosed limitation is compatible with the task's acceptance criteria and does not conceal a required failure.

### TARGETED FIX REQUIRED

The task remains valid, but specific bounded corrections or missing evidence are required before acceptance. The reviewer identifies the exact issue, expected result, and allowed correction scope.

### REJECT / REPLAN

The task package, approach, assumptions, or dependencies are materially invalid, unsafe, conflicting, or too broad for a targeted correction. Work stops until the task is redefined or the missing decision is made.

High-risk tasks, roadmap-critical gates, and tasks marked critical by a domain skill must never be accepted with vague reasoning such as “looks good.” Acceptance must cite the relevant scope, verification evidence, invariants, and remaining gaps.

## H. Commit rule

Only accepted work should become the completed logical task commit. Accepted tasks must be independently reviewable and rollbackable, and one task should normally correspond to one logical commit.

The commit message should identify the task and outcome clearly. Do not combine unrelated tasks merely to reduce the number of commits.

Detailed branch and pull-request strategy is deferred to P1 and is not defined by this protocol.

## I. Execution-plan lifecycle

Use `docs/exec-plans/TEMPLATE.md` for material implementation tasks that benefit from a durable multi-step plan, coordination record, risk treatment, or verification history.

1. Create the task plan under `docs/exec-plans/active/` before material implementation begins.
2. Keep implementation notes and verification results current without broadening the authorized task.
3. Record the explicit review outcome and final commit after review.
4. After `ACCEPT`, move the completed plan to `docs/exec-plans/completed/` for traceability.
5. Preserve completed plans as history; later changes belong in a new task or decision record.

Only material implementation tasks require an execution plan. Trivial documentation-only changes do not require one unless the task, reviewer, or applicable skill explicitly requests it.
