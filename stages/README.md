# Onion Context Stages

Onion Context is a self-hosting ICM workspace. The project uses the same staged
context structure that the `icm` skill recommends.

## Stage Map

| Stage | Job | Main Output |
| --- | --- | --- |
| `01_findings` | Extract the paper-backed ICM frame. | `docs/findings/icm-paper-findings.md` |
| `02_conventions` | Resolve local naming and workspace conventions. | `docs/options.md`, `docs/adr/` |
| `03_skill` | Maintain the installed `icm` Codex skill and repo mirror. | `~/.codex/skills/icm/`, `skill/icm/` |
| `04_validation` | Check that docs, skill, and workspace structure still agree. | `stages/04_validation/output/validation-report.md` |

## Operating Rule

Drafts and run-specific notes go in a stage `output/` folder. Once reviewed,
durable artifacts are promoted into `docs/`, `CONTEXT.md`, `ROUTER.md`, or the
installed skill directory.

## Sources

- `../docs/applying-onion-context.md` - staged setup, refactoring, and
  organization workflow.
- `../docs/quality-frame.md` - stage quality requirements.
