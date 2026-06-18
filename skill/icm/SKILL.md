---
name: icm
description: Build and operate low-token Interpretable Context Methodology workspaces that use folder structure, routing files, layered context loading, stage contracts, review gates, and provenance instead of code-level orchestration. Use when the user mentions ICM, onion-context, context architecture, folder-based orchestration, staged agent workflows, project setup, refactoring, organization, or saving tokens by adding navigable context.
---

# ICM

Use this skill to design, scaffold, or review folder-orchestrated AI workflows.
It is especially useful as a middle layer for project setup, refactoring, and
organization when agents need the right context without loading the whole repo.

## Source Posture

- Prefer local `onion-context` docs and the ICM white paper when available.
- Treat third-party ICM GitHub repos as non-authoritative examples.
- Do not claim ICM replaces frameworks for every workflow.

## Quick Fit Check

Use ICM only when the workflow is:

1. Sequential: stages naturally happen in order.
2. Reviewable: a human should inspect or edit intermediate output.
3. Repeatable: the same pipeline will run again with new inputs.

Avoid ICM for real-time agent collaboration, high-concurrency services, or
complex automated branching.

## Workflow

1. Inspect local conventions: `CLAUDE.md`, `AGENTS.md`, `CONTEXT.md`,
   `CONTEXT-MAP.md`, `docs/adr/`, and existing stage folders.
2. Choose naming mode:
   - Paper-native: use `CONTEXT.md` for routing and stage contracts when the
     repo already follows that convention.
   - Codex-local: keep `CONTEXT.md` as glossary; use `ROUTER.md` for routing
     and `STAGE.md` for stage contracts.
3. Map the workflow into stages with one job per stage.
4. Separate Layer 3 reference context from Layer 4 working artifacts.
5. Write stage contracts with inputs, exclusions, process, outputs,
   verification, review gate, and transitions.
6. Add provenance expectations to stage outputs.
7. Add low-token routing surfaces so agents can find exact files instead of
   scanning broad folders.
8. Use scripts for deterministic mechanical work; use agents for semantic
   transformation and judgment.
9. Review with the user before locking durable conventions or ADRs.

## Layer Model

- Layer 0: identity file (`CLAUDE.md`, `AGENTS.md`, or equivalent).
- Layer 1: routing surface.
- Layer 2: stage contract.
- Layer 3: reference context, stable across runs.
- Layer 4: working artifacts, unique to a run.

No stage should load the whole repository by default.

## Quality Frame

Use `REFERENCE.md` for the full quality frame and stage contract template. The
minimum bar is scoped context, explicit handoffs, human review gates, and
traceable outputs.
