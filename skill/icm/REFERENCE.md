# ICM Reference

This is the expanded reference for the `icm` skill. `SKILL.md` stays short so it
can be loaded cheaply; this file holds the full Onion Context operating frame.

## Onion Context Quality Frame

Use this frame before scaffolding, approving, or migrating an ICM workspace.

| Dimension | Pass Bar | Common Failure |
| --- | --- | --- |
| Fit | Workflow is sequential, repeatable, and reviewable. | ICM is used for real-time, concurrent, or deeply branching systems. |
| Layering | Identity, glossary, routing, stage contracts, references, and artifacts are distinct. | One large instruction file or catch-all docs folder carries everything. |
| Context Separation | Stable Layer 3 references and run-specific Layer 4 artifacts have separate paths. | Inputs, generated output, screenshots, and policies mix together. |
| Stage Atomicity | Each stage owns one job and one clear handoff. | A stage fetches, reasons, writes, validates, and publishes at once. |
| Inputs | Stage lists exact files, layers, required status, and use. | Agent chooses context ad hoc or loads a broad folder. |
| Do Not Load | Forbidden files, folders, and context classes are explicit. | Sensitive or irrelevant material leaks into the prompt. |
| Outputs | Every stage writes an inspectable artifact. | Output exists only in chat, memory, or hidden service state. |
| Verification | Stage-local checks catch drift before the next stage. | Final cleanup has to rediscover earlier mistakes. |
| Review Gate | A human can inspect, edit, rerun, skip, or abort between stages. | The workflow runs through uncertain intermediate output. |
| Transitions | Forward, revisit, and abort paths are named. | Numbered folders imply a line when the workflow is a graph. |
| Provenance | Promoted outputs list source files and prior artifacts. | Bad output cannot be traced back to the cause. |
| Script Boundary | Deterministic mechanics run in scripts or tools. | Agents perform repetitive file movement, formatting, or scraping by hand. |
| Token Discipline | Short maps route to exact context. | Agents scan the whole repo because maps are absent or stale. |
| Source Integrity | Repeated output edits become source-level fixes. | Humans patch the same run artifact every time. |
| Portability | The workspace is plain files that can be copied, diffed, and reviewed. | Required state lives only in an undeclared service, database, or UI. |
| Attribution | Origin, adaptation, and authority are documented. | Inspired or migrated work appears official without provenance. |

Minimum viable Onion Context:

- Layer 0 identity file.
- Layer 1 glossary and routing files.
- At least two stage folders with `STAGE.md` contracts.
- Separate Layer 3 reference paths and Layer 4 artifact paths.
- Explicit review gates and provenance for promoted outputs.
- A fit statement that says when ICM should not be used.

## Canonical Directory Template

```text
<project>/
|-- AGENTS.md or CLAUDE.md
|-- CONTEXT.md
|-- ROUTER.md
|-- docs/
|   `-- adr/
|-- references/
|-- shared/
|-- _config/
|-- stages/
|   |-- README.md
|   `-- 01_<stage-name>/
|       |-- STAGE.md
|       |-- references/
|       `-- output/
`-- <run-specific working directories>
```

Layer mapping:

- Layer 0: `AGENTS.md` or `CLAUDE.md` identity and always-on rules.
- Layer 1: `CONTEXT.md` glossary, `ROUTER.md` task routing, optional short
  `README.md` map.
- Layer 2: `stages/<nn_name>/STAGE.md` stage contract.
- Layer 3: references, schemas, policies, shared stable context.
- Layer 4: inputs, drafts, outputs, logs, snapshots, and run-specific artifacts.

Layer 3 is read-mostly and reusable. Layer 4 is mutable, run-specific, and often
gitignored except for README/template files. Never promote Layer 4 bulk output by
renaming its folder to `references/`.

## Stage Contract Template

Every `STAGE.md` must define these sections:

```md
# Stage: {Name}

## Purpose
{One job this stage performs.}

## Inputs
| Layer | Path | Required? | Use |
| --- | --- | --- | --- |
| 1 | ../../ROUTER.md | required | Route into this stage |
| 3 | path/to/reference.md | required | Stable constraint or pattern |
| 4 | ../previous/output/artifact.md | optional | Working artifact to transform |

## Do Not Load
- {Files, folders, globs, or context classes that are out of scope.}

## Process
1. {Stage action.}

## Outputs
| Path | Description |
| --- | --- |
| output/{artifact}.md | Handoff artifact for review and next stage |

## Verify
- {Checks against sources, prior artifacts, commands, or expected format.}

## Review Gate
- Human reviews the output before the next stage starts.
- Recurring output fixes are promoted back into the stage contract or references.

## Transitions
- forward: `{next_stage}`
- revisit: `{prior_stage_if_inputs_need_revision}`
- abort: preserve current output and write a resume note.

## Sources
- {Source documents, prior artifacts, decisions, or commands used by this contract.}
```

Add optional sections such as `Forbidden Actions`, `Gates`, `Policies`, or
`Commands` when the source workflow has safety rules, approvals, retry caps,
tool constraints, or deterministic checks that would otherwise be lost.

## Paper-Native To Onion Migration

Paper-native ICM uses `CONTEXT.md` for workspace routing and stage contracts.
Onion Context keeps `CONTEXT.md` glossary-only and uses `ROUTER.md` plus
`STAGE.md`. Existing paper-native workspaces remain readable; migration is an
explicit user-requested change, never an automatic rewrite.

Migration rules:

1. Inventory the current workspace and record which files are authoritative.
2. Preserve behavior first. Do not combine a naming migration with workflow
   behavior changes.
3. Split root `CONTEXT.md`:
   - glossary terms stay in `CONTEXT.md`;
   - route tables, read order, and task dispatch move to `ROUTER.md`;
   - durable decisions move to `docs/adr/` when they are tradeoff-driven.
4. Convert each stage `CONTEXT.md` to `STAGE.md`.
5. Preserve stage purpose, inputs, `Do Not Load`, process, outputs, verify
   checks, review gates, transitions, provenance, and any safety policies.
6. Update Layer 0 reads to: identity file -> `CONTEXT.md` -> `ROUTER.md` ->
   active `stages/<nn_name>/STAGE.md`.
7. Reclassify paths: stable references become Layer 3; inputs, drafts, outputs,
   logs, snapshots, and generated artifacts become Layer 4.
8. Label old paper-native examples as compatibility or historical material.
9. Verify no new operational guidance treats stage `CONTEXT.md` as the default.

For a live user project, ask before migration and keep the old files until the
new `STAGE.md` contracts are reviewed. If both names exist during migration,
state which file is authoritative at the top of the stage folder README.

## Tool Compatibility

- Codex: use `AGENTS.md` for Layer 0 when present. The skill should route through
  `CONTEXT.md`, `ROUTER.md`, and the active `STAGE.md`.
- Claude Code: use `CLAUDE.md` for Layer 0 when present. Nested `CLAUDE.md`
  files may act as native local instruction files, but keep them short and route
  to Onion files instead of duplicating them.
- Cursor, GitHub Copilot, and similar tools: keep tool-specific rule files as
  Layer 0 adapters. They may point to `CONTEXT.md`, `ROUTER.md`, and `STAGE.md`,
  but should not fork the workflow contract.
- Mixed-tool repos: declare precedence in Layer 0. If two tool-native files
  disagree, stop and resolve the rule before editing workflow files.

Optional routing aids:

- Native nested instruction files for subtrees with distinct safety rules.
- Generated hierarchical maps for large repositories.
- Symbol-level repository maps for codebases where path names are not enough.

Use these only when they are short, generated or easily refreshed, and route to
smaller context. They should reduce prompt load, not become another always-on
manual.

## Failure Modes

- Stale maps: `ROUTER.md` or generated maps point to moved files. Fix by
  refreshing the map and adding a verification check.
- Redundant instructions: Layer 0, Layer 1, and `STAGE.md` repeat the same rule
  with slight differences. Fix by keeping authority in the narrowest durable
  layer and pointing other files to it.
- Ambiguous precedence: `AGENTS.md`, `CLAUDE.md`, and tool rule files disagree.
  Fix by writing the precedence rule in Layer 0 before continuing.
- Layer 3/4 contamination: run logs, drafts, screenshots, or generated data are
  described as references. Fix by moving them to Layer 4 and gitignoring bulk
  run output.
- Unverified handoffs: outputs do not cite sources, commands, or prior artifacts.
  Fix by adding `## Sources` and a stage-level `Verify` check.
- Stage `CONTEXT.md` drift: a paper-native example is copied into new Onion work.
  Fix by converting the stage contract to `STAGE.md` and labeling the old source
  as compatibility material.
- Oversized always-on files: identity or router files become long manuals. Fix
  by keeping short maps at Layer 0/1 and moving detail into selective references.
- Unsafe automation: a workflow migrates or rewrites a live project without
  explicit request. Fix by treating migration as its own reviewed stage.
- Fit creep: ICM is used for a high-scale service, real-time collaboration, or
  deep automated branching. Fix by using an orchestrator or service architecture.

## Review Checklist

- The workflow is sequential, repeatable, and reviewable.
- `CONTEXT.md` is glossary-only in new Onion workspaces.
- `ROUTER.md` selects exact docs and stages.
- Every active stage has `STAGE.md`.
- Every `STAGE.md` includes `Purpose`, `Inputs`, `Do Not Load`, `Process`,
  `Outputs`, `Verify`, `Review Gate`, `Transitions`, and `Sources`.
- Layer 3 references and Layer 4 artifacts are separated by path and wording.
- Promoted artifacts include `## Sources`.
- Paper-native examples are labeled as compatibility or historical material.
- Large instruction files are maps to selective context, not required reading.
- Deterministic work has scripts or commands, with agent judgment reserved for
  semantic tasks.

## Sources

- `docs/quality-frame.md` - Onion Context quality dimensions.
- `docs/options.md` - naming decision and paper-native compatibility posture.
- `docs/adr/0001-codex-local-icm-naming.md` - original naming decision.
- `docs/provenance.md` - source tracking expectations.
