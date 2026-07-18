# Applying Onion Context

Onion Context is a middle layer for making projects easier for agents to work
inside without loading everything. It is useful when a repo needs enough
structure to guide setup, refactoring, or organization, but not enough machinery
to justify a framework.

## When To Use It

Use Onion Context when the work is:

- Context-heavy: the agent needs project language, conventions, or prior
  decisions.
- Easy to derail: loading the whole repo would waste tokens or mix unrelated
  concerns.
- Stageable: the work has natural passes such as inventory, design,
  implementation, and validation.
- Human-reviewed: you want inspectable artifacts before the next pass proceeds.

Avoid it when the task is tiny, real-time, high-concurrency, or driven by complex
automated branching.

## New Project Setup

For a fresh project, add:

1. `AGENTS.md` or `CLAUDE.md` for identity and repo-wide working rules.
2. `CONTEXT.md` for glossary language only.
3. `ROUTER.md` for task-to-document routing.
4. `docs/adr/` for durable, tradeoff-driven decisions.
5. `stages/` with one `STAGE.md` per workflow pass.
6. `references/` folders for stable constraints.
7. `output/` folders or other Layer 4 paths for run-specific handoff artifacts.

The goal is not more documentation for its own sake. The goal is a path map that
lets an agent load exact files instead of broad folders.

## Refactoring

A refactoring workspace often wants stages like:

```text
stages/
  01_inventory/
  02_boundaries/
  03_plan/
  04_implementation/
  05_validation/
```

Use `01_inventory` to identify current modules, ownership, coupling, and risks.
Use `02_boundaries` to decide what should move and what should stay. Use
`03_plan` to produce a reviewed implementation plan. Only then let
`04_implementation` touch code. Keep `05_validation` focused on tests, docs,
and regression checks.

This keeps the agent from jumping straight from "this feels messy" to code
changes without a reviewed boundary model.

## Organization

For organizing a repo, use Onion Context to separate:

- Project identity and rules.
- Domain language.
- Routing maps.
- Stable references.
- Working artifacts.
- Durable decisions.

The first pass should usually be a map, not a move. Make the agent describe what
exists and propose the new structure before changing files.

## Keeping Agents Low-Token

Low-token routing means:

- Start with `AGENTS.md` or `CLAUDE.md`.
- Read `CONTEXT.md` only for language.
- Read `ROUTER.md` to choose the smallest relevant path.
- Read the stage `STAGE.md`.
- Load only the exact Layer 3 references and Layer 4 artifacts listed there.
- Respect `Do Not Load` sections.
- Write a small output artifact before moving to the next stage.

If an agent has to scan the whole repo to know what to read, the project is not
yet organized for low-token work.

## First 30 Minutes

For an existing repo, start with this small pass:

1. Create `CONTEXT.md` with 5 to 12 project-specific terms.
2. Create `ROUTER.md` with the top 5 task routes.
3. Create one stage folder for the immediate work.
4. Add a `STAGE.md` with inputs, exclusions, outputs, and checks.
5. Run the stage once and write the artifact to `output/`.
6. Promote only the parts that should become durable docs.

That is enough to reduce token waste without turning documentation into a second
product.

## Paper-Native Migration

Older ICM examples may use root or stage `CONTEXT.md` files for routing and
stage contracts. Treat those as compatibility material. For Onion Context,
migrate only when asked: keep glossary terms in `CONTEXT.md`, move routes to
`ROUTER.md`, rename each stage contract to `STAGE.md`, preserve behavior and
review gates, and keep Layer 3 references separate from Layer 4 run artifacts.

## Sources

- `docs/origin.md` - adaptation posture and target use cases.
- `docs/quality-frame.md` - quality criteria for scoped, reviewable workflows.
- `docs/provenance.md` - source-tracking convention for promoted artifacts.
