# Stage: Conventions

## Purpose

Resolve local ICM file naming, project language, and workspace structure.

## Inputs

| Layer | Path | Required? | Use |
| --- | --- | --- | --- |
| 4 | `../01_findings/output/` | optional | Latest findings draft when running a fresh pass |
| 3 | `../../docs/findings/icm-paper-findings.md` | required | Accepted paper-backed findings |
| 1 | `../../CONTEXT.md` | required | Existing glossary language |
| 3 | `~/.codex/skills/grill-with-docs/CONTEXT-FORMAT.md` | required | Local glossary convention |
| 3 | `~/.codex/skills/grill-with-docs/ADR-FORMAT.md` | required | ADR threshold and format |

## Do Not Load

- Stage implementation examples from unofficial ICM repos unless naming cannot
  be resolved from local sources.
- Working artifacts from `03_skill` or `04_validation`.

## Process

1. Compare paper-native ICM naming with local glossary discipline.
2. Record options and tradeoffs.
3. Update `CONTEXT.md` immediately when a project term is resolved.
4. Create an ADR only when the decision is durable, surprising, and tradeoff
   driven.

## Outputs

| Path | Description |
| --- | --- |
| `output/convention-notes.md` | Draft convention notes for review |
| `../../docs/options.md` | Promoted convention options and decision |
| `../../docs/adr/` | Durable decisions when ADR-worthy |
| `../../ROUTER.md` | Active project routing surface |

## Verify

- `CONTEXT.md` remains glossary-only.
- `ROUTER.md` handles routing.
- Stage contracts use `STAGE.md`.
- ADRs are short and record real tradeoffs.

## Review Gate

Human confirms naming and convention changes before skill updates.

## Transitions

- forward: `03_skill`
- revisit: `01_findings` if a convention lacks source support
- abort: preserve current output and write a resume note

## Sources

- `../../docs/findings/icm-paper-findings.md` - paper-backed naming conflict.
- `~/.codex/skills/grill-with-docs/CONTEXT-FORMAT.md` - local glossary rule.
- `~/.codex/skills/grill-with-docs/ADR-FORMAT.md` - ADR convention.
