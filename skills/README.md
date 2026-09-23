# Dongino Repository Skills

Repository skills encode repeatable development workflows.

Each skill lives in its own directory and includes a `SKILL.md` file with front matter and workflow instructions.

Current skills:

- `dongino-scoped-change-guard` — mandatory scope-preservation workflow for repository-modifying tasks.
- `dongino-regression-guard` — behavior-preservation workflow for tasks that change existing behavior or carry regression risk.
- `dongino-testing-standard` — change-type-to-test-layer mapping and test-result acceptance standard.

Skills complement, but do not override, `AGENTS.md`, `docs/MASTER_SPEC.md`, `docs/ROADMAP.md`, or `docs/DECISIONS.md`. If instructions conflict, stop and report the conflict.
