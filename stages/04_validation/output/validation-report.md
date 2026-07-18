# Validation Report

Status: pass for the canonical Onion Context skill and installed Codex skill.
Framework convention changes are committed locally; this checkout has no
framework remote configured, so framework publishing could not be performed.

## Release References

- Onion canonical skill commit:
  `0aac9faf3e985843c73f71a6a70e4d9437f47158`
- Framework convention commit:
  `7cedf213d470624a2dd231144262fdbb6e0cf553`
- Installed source URL:
  `https://github.com/zenzenzen/onion-context/tree/0aac9faf3e985843c73f71a6a70e4d9437f47158/skill/icm`
- Installed skill snapshot:
  `/Users/dev/.codex/skill-backups/icm-20260718T230540+0800-pre-onion-reinstall`

## Checks

- Canonical `skill/icm/SKILL.md` and installed `~/.codex/skills/icm/SKILL.md`
  match byte-for-byte.
- Canonical `skill/icm/REFERENCE.md` and installed
  `~/.codex/skills/icm/REFERENCE.md` match byte-for-byte.
- Installed directory contains exactly two files: `SKILL.md` and `REFERENCE.md`.
- `SKILL.md` is 70 lines, below the 100-line ceiling.
- `REFERENCE.md` is 217 lines and contains the Onion Context quality frame,
  canonical directory template, stage contract template, paper-native migration
  rules, tool compatibility notes, and failure modes.
- Skill description includes ICM, Onion Context, staged workflows, refactoring,
  organization, and low-token routing triggers.
- Active Onion Context stages: 4 `STAGE.md` files, 0 stage `CONTEXT.md` files.
- Every active `STAGE.md` contains `Purpose`, `Inputs`, `Do Not Load`,
  `Process`, `Outputs`, `Verify`, `Review Gate`, `Transitions`, and `Sources`.
- Promoted Onion documents checked in root docs, `docs/`, `sources/`, and active
  stages contain a `## Sources` section.
- Framework workspace guidance routes new work through `CONTEXT.md` ->
  `ROUTER.md` -> stage `STAGE.md`.
- Paper-native stage `CONTEXT.md` mentions are labeled as compatibility,
  migration, or historical material.
- No check found Layer 4 working directories described as stable Layer 3
  references.
- Reinstallation is idempotent: a second reinstall from the same GitHub commit
  produced identical installed file hashes.

## Hashes

```text
ecb5943db2bed184ab1bcd0fa77688124fd95b83cdfb1e88ace59d291ff86b5c  SKILL.md
9bb16cc33816c00f4aeaf08f390890a2ebd101d83845be1273e79642a5d74b46  REFERENCE.md
```

## Residual Risk

- Framework publication is pending a configured remote for
  `/Users/dev/ai-gen-tooling/framework`.
- The report commit updates validation evidence only; the installed skill source
  remains the Onion canonical skill commit listed above.

## Sources

- `../../../skill/icm/SKILL.md` - canonical skill entrypoint.
- `../../../skill/icm/REFERENCE.md` - canonical expanded ICM reference.
- `../../../docs/options.md` - Onion naming and migration decision.
- `../../../docs/quality-frame.md` - quality checks and stage template.
- `../../../docs/applying-onion-context.md` - low-token routing and migration
  guidance.
- `../../../../framework/stage/workspace/icm-workspace.md` - framework Onion
  convention.
