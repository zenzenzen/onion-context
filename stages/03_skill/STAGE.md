# Stage: Skill

## Purpose

Maintain the installed `icm` Codex skill from the accepted findings and
conventions.

## Inputs

| Layer | Path | Required? | Use |
| --- | --- | --- | --- |
| 4 | `../02_conventions/output/` | optional | Latest convention draft when running a fresh pass |
| 3 | `../../docs/options.md` | required | Accepted naming and convention decision |
| 3 | `../../docs/findings/icm-paper-findings.md` | required | Paper-backed skill implications |
| 3 | `~/.codex/skills/write-a-skill/SKILL.md` | required | Skill structure requirements |
| 3 | `../../docs/quality-frame.md` | required | Quality checks and stage template |

## Do Not Load

- Entire `~/.codex/skills` directory.
- Unofficial ICM GitHub repositories unless the accepted docs identify a
  concrete missing implementation detail.

## Process

1. Keep `SKILL.md` concise enough to load quickly.
2. Put expanded checks and templates in `REFERENCE.md`.
3. Preserve paper-native readability as an explicit compatibility path.
4. Keep third-party repos non-authoritative.

## Outputs

| Path | Description |
| --- | --- |
| `output/skill-change-notes.md` | Draft notes for review |
| `../../skill/icm/SKILL.md` | Repo-local skill mirror |
| `../../skill/icm/REFERENCE.md` | Repo-local reference mirror |
| `~/.codex/skills/icm/SKILL.md` | Installed skill entrypoint |
| `~/.codex/skills/icm/REFERENCE.md` | Expanded quality checks and templates |

## Verify

- Skill description includes clear trigger language.
- `SKILL.md` remains under 100 lines.
- Skill points to `REFERENCE.md` for the fuller frame.
- Skill does not depend on time-sensitive or unofficial sources.
- Repo-local mirror and installed skill stay in sync.

## Review Gate

Human reviews the skill behavior before the validation stage closes the pass.

## Transitions

- forward: `04_validation`
- revisit: `02_conventions` if naming or skill scope is unclear
- abort: preserve current output and write a resume note

## Sources

- `../../docs/options.md` - accepted naming decision and compatibility posture.
- `../../docs/quality-frame.md` - quality checks and stage template.
- `~/.codex/skills/write-a-skill/SKILL.md` - skill structure requirements.
