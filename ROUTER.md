# Onion Context Router

Use this project when the task is about Interpretable Context Methodology,
folder-based orchestration, context architecture, or the `icm` Codex skill.

## Routes

| Task | Read |
| --- | --- |
| Understand where the idea came from | `docs/origin.md`, then `sources/SOURCES.md` |
| Apply the pattern to setup, refactoring, or organization | `docs/applying-onion-context.md`, then `docs/quality-frame.md` |
| Add provenance to a promoted artifact | `docs/provenance.md` |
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

The reusable `icm` skill keeps paper-native ICM repositories readable without
rewriting their conventions. New workspaces use Onion naming by default.
Paper-native stage `CONTEXT.md` files are compatibility input and should move to
`STAGE.md` only through an explicit migration request.

## Sources

- `docs/origin.md` - source path and attribution.
- `docs/options.md` - naming decision that drives the routes above.
