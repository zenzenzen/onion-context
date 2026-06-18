# ICM Reference

## Quality Questions

Ask these before scaffolding or approving an ICM workspace:

- Is the workflow sequential, reviewable, and repeatable?
- Does each stage have one job?
- Are reference context and working artifacts in separate paths?
- Does each stage say exactly what to load and what not to load?
- Is every output an inspectable file, not only chat state?
- Can a human edit or stop at every stage boundary?
- Does each output record provenance?
- Are verification checks explicit enough to catch cross-stage drift?
- Are deterministic tasks handled by scripts instead of the agent?
- Will repeated output edits lead to source-level fixes?
- Can an agent find exact context through routing files instead of broad scans?
- Does the structure support setup, refactoring, and organization without
  becoming a full orchestration framework?

## Stage Contract Template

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
1. {Stage action.}

## Outputs
| Path | Description |
| --- | --- |
| output/{artifact}.md | Handoff artifact for review and next stage |

## Verify
- {Checks against sources, prior artifacts, or required format.}

## Review Gate
- Human reviews the output before the next stage starts.

## Transitions
- forward: `{next_stage}`
- revisit: `{prior_stage_if_inputs_need_revision}`
- abort: preserve current output and write a resume note.
```

## Naming Modes

Paper-native ICM uses `CONTEXT.md` for workspace routing and stage contracts.
Codex-local ICM reserves `CONTEXT.md` for glossary language and uses `ROUTER.md`
and `STAGE.md` for executable workflow instructions.

When both conventions appear, prefer the repo's existing rule and call out the
conflict before writing new files.
