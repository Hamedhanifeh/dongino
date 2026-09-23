# Dongino

Dongino is a Persian, RTL, mobile-first, multi-user web application for managing shared expenses and the financial and social context around gatherings with friends.

The product is being rebuilt as a production-ready multi-tenant system. The deterministic finance engine remains authoritative while media, analytics, notifications, AI-assisted entry, and social/community features are introduced in later phases.

## Current status

**Phase P0 — Project Governance & Blueprint**

Production implementation has not started yet. The repository currently contains the product specification, roadmap, governance rules, and execution scaffolding needed before application code is introduced.

## Repository map

- `AGENTS.md` — permanent instructions for Codex/AI agents.
- `.agents/skills/` — repo-local Codex skills for repeatable development workflows.
- `docs/MASTER_SPEC.md` — canonical product and architecture specification.
- `docs/ROADMAP.md` — canonical roadmap, feature register, skills backlog, and execution protocol.
- `docs/DECISIONS.md` — locked product/architecture decisions.
- `docs/architecture/` — architecture documents created in the relevant phases.
- `docs/product/` — product-specific supporting documents.
- `docs/exec-plans/active/` — plans for active bounded implementation tasks.
- `docs/exec-plans/completed/` — completed execution plans retained for traceability.

Versioned source snapshots currently remain at the repository root:
- `MASTER_SPEC_v1.1.md`
- `ROADMAP_v1.1.md`

## Development principle

Dongino is developed through small, bounded, reviewable tasks. No agent should expand scope, invent architecture, or modify unrelated parts of the project to "help."

See `AGENTS.md` before making changes.
