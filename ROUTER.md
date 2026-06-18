# Onion Context Router

Use this project when the task is about Interpretable Context Methodology,
folder-based orchestration, context architecture, or the `icm` Codex skill.

## Routes

| Task | Read |
| --- | --- |
| Understand the paper-backed frame | `docs/findings/icm-paper-findings.md` |
| Design or review an ICM workspace | `docs/quality-frame.md` |
| Choose file naming conventions | `docs/options.md`, then `docs/adr/0001-codex-local-icm-naming.md` |
| Update the installed skill | `~/.codex/skills/icm/SKILL.md`, `~/.codex/skills/icm/REFERENCE.md`, and `skill/icm/` |
| Discuss project language | `CONTEXT.md` |
| Run or edit the self-hosting workflow | `stages/README.md`, then the relevant `stages/*/STAGE.md` |

## Naming Convention

Onion Context uses Codex-local ICM naming:

- `CONTEXT.md` is glossary only.
- `ROUTER.md` is the routing surface.
- `STAGE.md` is the stage contract inside a stage folder.

The reusable `icm` skill remains dual-mode so it can operate in paper-native
ICM repositories without rewriting their conventions.
