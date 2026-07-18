# Stage: Validation

## Purpose

Check that Onion Context's docs, stage structure, and installed `icm` skill still
agree.

## Inputs

| Layer | Path | Required? | Use |
| --- | --- | --- | --- |
| 4 | `../03_skill/output/` | optional | Latest skill change notes when running a fresh pass |
| 3 | `~/.codex/skills/icm/SKILL.md` | required | Installed skill behavior |
| 3 | `~/.codex/skills/icm/REFERENCE.md` | required | Installed reference checks |
| 3 | `../../skill/icm/SKILL.md` | required | Repo-local skill mirror |
| 3 | `../../skill/icm/REFERENCE.md` | required | Repo-local reference mirror |
| 3 | `../../docs/quality-frame.md` | required | Quality bar |
| 1 | `../../ROUTER.md` | required | Routing surface |
| 1 | `../../CONTEXT.md` | required | Glossary terms |

## Do Not Load

- External ICM repositories.
- Unrelated project folders in the parent workspace.

## Process

1. Check that `CONTEXT.md`, `ROUTER.md`, stage contracts, and the installed skill
   use the same naming convention.
2. Check line counts and trigger language for the skill.
3. Check that installed and repo-local skill files match.
4. Check for accidental non-ASCII in the Onion Context project and installed
   skill files.
5. Check promoted docs for `## Sources` sections.
6. Write a short validation report.

## Outputs

| Path | Description |
| --- | --- |
| `output/validation-report.md` | Validation result and residual risks |

## Verify

- `find stages -name STAGE.md` shows each active stage has a contract.
- `SKILL.md` stays under 100 lines.
- Repo-local and installed skill files match.
- No stale "undecided" naming language remains.
- Promoted docs include lightweight source trails.
- Validation report names any residual risk.

## Review Gate

Human reviews the validation report before treating the pass as complete.

## Transitions

- forward: pass complete
- revisit: relevant earlier stage if a check fails
- abort: preserve current output and write a resume note

## Sources

- `../../skill/icm/` - canonical skill package.
- `~/.codex/skills/icm/` - installed skill package.
- `../../docs/quality-frame.md` - validation criteria.
