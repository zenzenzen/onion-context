# Validation Report

Status: initial pass complete.

Checked:

- Onion Context uses `CONTEXT.md` for glossary, `ROUTER.md` for routing, and
  `STAGE.md` for stage contracts.
- The installed `icm` skill remains dual-mode and defaults to Codex-local naming
  when a repository uses `CONTEXT.md` as a glossary.
- A repo-local mirror exists at `skill/icm/` for online publishing.
- `SKILL.md` is under 100 lines.
- The project has four active stage contracts.
- ASCII scan is clean for Onion Context and the installed `icm` skill.
- Installed skill files and repo-local skill mirror match.
- Public-safety scan found no obvious secrets or local absolute paths in the
  project.
- Promoted markdown docs include `## Sources` source trails.
- Origin, application, and provenance docs were added for the first PR.
- Remaining `CONTEXT.md` plus stage-contract mentions are explanatory references
  to paper-native or dual-mode behavior, not stale local instructions.

Evidence:

- Stage contracts found: 4.
- `SKILL.md` line count: 63.
- `REFERENCE.md` line count: 65.
- Markdown files found: 23.

Residual risk:

- Stage outputs mostly point to already-promoted docs. Future fresh runs should
  draft in `output/` first, then promote after review.

## Sources

- `../../../docs/origin.md` - attribution and origin story.
- `../../../docs/applying-onion-context.md` - applied use for setup,
  refactoring, and organization.
- `../../../docs/provenance.md` - promoted artifact source-trail convention.
