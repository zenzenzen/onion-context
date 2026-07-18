# Stage: Findings

## Purpose

Extract the source-backed ICM frame from the local summary and white paper.

## Inputs

| Layer | Path | Required? | Use |
| --- | --- | --- | --- |
| 3 | `../../sources/SOURCES.md` | required | Source posture and source availability |
| 4 | local user-supplied ICM summary | optional | Immediate summarized context from the user |
| 4 | local ICM white paper PDF or extracted text | optional | Primary white-paper source |
| 1 | `../../CONTEXT.md` | required | Onion Context project language |

## Do Not Load

- Unofficial ICM GitHub repositories unless the local sources leave a concrete
  implementation gap.
- Unrelated agent-framework repositories in the parent workspace.

## Process

1. Read the summary first.
2. Read the paper or extracted paper text.
3. Separate source findings from recommendations.
4. Identify claims, limits, fit conditions, and naming conflicts.

## Outputs

| Path | Description |
| --- | --- |
| `output/icm-paper-findings.md` | Draft findings for review |
| `../../docs/findings/icm-paper-findings.md` | Promoted accepted findings |

## Verify

- Findings distinguish paper claims from local recommendations.
- Claims about fit include both where ICM works and where it does not.
- Findings mention the local `CONTEXT.md` naming conflict.

## Review Gate

Human reviews the findings before conventions are updated.

## Transitions

- forward: `02_conventions`
- revisit: source extraction if a claim seems unsupported
- abort: preserve current output and write a resume note

## Sources

- `../../sources/SOURCES.md` - source availability and attribution posture.
- Local user-supplied ICM summary and paper text when present.
