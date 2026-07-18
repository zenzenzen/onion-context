---
name: icm
description: Build and operate low-token Interpretable Context Methodology (ICM) and Onion Context workspaces for staged workflows, project setup, refactoring, organization, and selective context routing. Use when the user mentions ICM, Onion Context, context architecture, folder-based orchestration, staged agent workflows, stage contracts, project refactoring or organization, or saving tokens with low-token routing.
---

# ICM

Use this skill to design, scaffold, migrate, or review folder-orchestrated AI
workflows. ICM is a middle layer for project setup, refactoring, and
organization when agents need exact context without loading the whole repo.

## Source Posture

- Prefer local `onion-context` docs and the ICM white paper when available.
- Treat third-party ICM GitHub repos as non-authoritative examples.
- Do not claim ICM replaces frameworks, services, queues, or real-time agent
  systems.

## Fit Boundary

Use ICM only when the workflow is:

1. Sequential: stages naturally happen in order.
2. Reviewable: a human should inspect or edit intermediate output.
3. Repeatable: the same pipeline will run again with new inputs.

Avoid ICM for real-time agent collaboration, high-concurrency services, complex
automated branching, or deployed systems whose value is mostly an API or queue.

## Canonical Onion Naming

- Layer 0 identity: prefer `AGENTS.md` or `CLAUDE.md`.
- Layer 1 language and routing: keep `CONTEXT.md` glossary-only, use
  `ROUTER.md` for task routing, and use optional `README.md` only as a short map.
- Layer 2 stages: use `stages/<nn_name>/STAGE.md`.
- Layer 3 references: stable references, schemas, policies, and shared context.
- Layer 4 artifacts: inputs, drafts, outputs, logs, snapshots, and run-specific
  working directories.

New workspaces use Onion naming. Existing paper-native workspaces that already
use stage `CONTEXT.md` remain readable, but treat them as compatibility inputs:
do not rewrite user projects without an explicit migration request.

## Workflow

1. Inspect local conventions: `AGENTS.md`, `CLAUDE.md`, `CONTEXT.md`,
   `ROUTER.md`, `README.md`, `docs/adr/`, and existing stage folders.
2. Route through the shortest map: identity file -> `CONTEXT.md` -> `ROUTER.md`
   -> the active `STAGE.md`.
3. Map the workflow into stages with one job per stage.
4. Write every `STAGE.md` with `Purpose`, `Inputs`, `Do Not Load`, `Process`,
   `Outputs`, `Verify`, `Review Gate`, `Transitions`, and `Sources`.
5. Separate Layer 3 reference context from Layer 4 working artifacts; never
   describe run output as stable reference material.
6. Require provenance in promoted outputs and handoffs.
7. Prefer short maps, selective loading, and explicit `Do Not Load` boundaries
   over large always-on instruction files.
8. Use scripts for deterministic mechanical work; use agents for semantic
   transformation and judgment.
9. Add optional native nested instruction files, generated hierarchical maps, or
   symbol-level repository maps only when they are short and route to smaller
   context.

No stage should load the whole repository by default.

## Reference

Use `REFERENCE.md` for the full Onion Context quality frame, canonical
directory template, paper-native migration rules, tool compatibility notes, and
failure-mode checklist.
