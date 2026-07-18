# ICM Quality Frame

Use this frame to design or review an ICM-style workspace.

Onion Context focuses on low-token project setup, refactoring, and organization.
The frame should help an agent find the right context quickly, change the right
source files, and avoid whole-repository context loading.

## Pass/Watch/Fail Scale

- **Pass**: explicit, scoped, inspectable, and easy for a human to correct.
- **Watch**: workable, but likely to drift, overload context, or confuse a later
  agent.
- **Fail**: hides state, loads unrelated context, has unclear handoffs, or uses
  ICM where a framework or service architecture is a better fit.

## Dimensions

| Dimension | Pass Bar | Common Failure |
| --- | --- | --- |
| Fit | Workflow is sequential, reviewable, and repeatable. | Real-time, concurrent, or deeply branching workflow. |
| Layering | Identity, routing, stage contracts, references, and artifacts are distinct. | One giant prompt or one catch-all docs folder. |
| Context Separation | Stable reference context and run-specific artifacts have separate paths. | Guides, inputs, outputs, and notes are mixed together. |
| Stage Atomicity | Each stage has one job and one clear handoff. | A stage fetches, reasons, writes, validates, and publishes at once. |
| Inputs | Stage lists exact files, layers, required status, and use. | Agent chooses context ad hoc or loads the whole repo. |
| Exclusions | Stage says what not to load or do. | Irrelevant docs leak into the prompt. |
| Outputs | Every stage writes an inspectable artifact for the human and next stage. | Output exists only in chat, memory, or hidden service state. |
| Review Gate | Human can inspect, edit, rerun, skip, or abort between stages. | Pipeline runs straight through despite uncertain artifacts. |
| Verification | Stage defines checks against prior artifacts and references. | Final-stage cleanup is manual alignment work every time. |
| Provenance | Outputs name source files and prior artifacts used. | Bad output cannot be traced to the instruction or source that caused it. |
| Script Boundary | Deterministic work is handled by local scripts. | Agent performs mechanical file movement, formatting, or data fetching. |
| Portability | Folder can be copied, versioned, and diffed. | Required state lives in an undeclared server, database, or tool UI. |
| Source Integrity | Repeated output edits become source-level fixes. | Humans patch the same output defect on every run. |
| Token Discipline | Routing files lead to exact context, references, and artifacts. | Agents read broad folders because the project lacks a path map. |
| Attribution | Origin and adaptation posture are documented. | Inspired work appears unattributed or official when it is not. |

## Stage Contract Template

Use this shape for Onion stage contracts. New workspaces call the file
`STAGE.md`; paper-native stage `CONTEXT.md` files are compatibility material and
should be converted only through an explicit migration.

```md
# Stage: {Name}

## Purpose
{One job this stage performs.}

## Inputs
| Layer | Path | Required? | Use |
| --- | --- | --- | --- |
| 3 | path/to/reference.md | required | Constraint or pattern to follow |
| 4 | ../previous/output/artifact.md | required | Working artifact to transform |

## Do Not Load
- {Files, folders, or context classes that are out of scope.}

## Process
1. {Small number of stage actions.}

## Outputs
| Path | Description |
| --- | --- |
| output/{artifact}.md | Handoff artifact for review and next stage |

## Verify
- {Checks against prior artifacts, reference context, or expected format.}

## Review Gate
- Human reviews `output/{artifact}.md` before the next stage starts.
- If the artifact is wrong in a recurring way, update the source file that caused
  the error instead of only patching the output.

## Transitions
- forward: `{next_stage}`
- revisit: `{prior_stage_if_inputs_need_revision}`
- abort: preserve current output and write a resume note.

## Sources
- {Source documents, prior artifacts, or commands this contract depends on.}
```

## Minimum Viable Workspace

A minimal ICM workspace needs:

- Layer 0 identity file.
- Layer 1 routing surface.
- At least two stage folders with stage contracts.
- Separate `references/` and `output/` areas.
- A provenance convention in outputs.
- A review gate between stages.
- `## Sources` sections in promoted artifacts and stage contracts.

Anything less is probably just a prompt folder, not an ICM workspace.

## Sources

- `docs/origin.md` - attribution and adaptation posture.
- `docs/provenance.md` - source-tracking convention.
- `docs/findings/icm-paper-findings.md` - paper-backed quality implications.
