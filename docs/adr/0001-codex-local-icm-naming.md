# Use Codex-local ICM naming

Onion Context reserves `CONTEXT.md` for glossary language and uses `ROUTER.md`
for task routing plus `STAGE.md` for stage contracts. This deliberately diverges
from paper-native ICM, where `CONTEXT.md` carries routing and stage instructions,
because local `grill-with-docs` practice already gives `CONTEXT.md` a narrower
meaning. The reusable `icm` skill keeps paper-native workspaces readable as
compatibility input, but new workspaces default to Onion naming and migrations
from stage `CONTEXT.md` to `STAGE.md` require an explicit request.

## Considered Options

- Paper-native ICM: closest to the white paper, but overloads `CONTEXT.md`.
- Codex-local ICM: preserves glossary discipline, but requires translation from
  paper-native examples.
- Compatibility skill: portable across existing paper-native workspaces, but
  requires clear migration labels so old examples do not become new defaults.

## Sources

- `../options.md` - naming options and recommendation.
- User confirmation - accepted Onion naming as canonical and paper-native ICM
  as an explicit compatibility/migration path.
