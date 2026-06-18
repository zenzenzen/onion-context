# Use Codex-local ICM naming

Onion Context reserves `CONTEXT.md` for glossary language and uses `ROUTER.md`
for task routing plus `STAGE.md` for stage contracts. This deliberately diverges
from paper-native ICM, where `CONTEXT.md` carries routing and stage instructions,
because local `grill-with-docs` practice already gives `CONTEXT.md` a narrower
meaning. The reusable `icm` skill remains dual-mode: it follows paper-native
naming in existing paper-native workspaces, but defaults to Codex-local naming
when a repository treats `CONTEXT.md` as a glossary.

## Considered Options

- Paper-native ICM: closest to the white paper, but overloads `CONTEXT.md`.
- Codex-local ICM: preserves glossary discipline, but requires translation from
  paper-native examples.
- Dual-mode skill: portable across both conventions, but adds a detection branch.

## Sources

- `../options.md` - naming options and recommendation.
- User confirmation - accepted Codex-local naming for Onion Context and
  dual-mode behavior for the reusable skill.
