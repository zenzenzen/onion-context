# ICM Convention Options

This file captures the naming decision behind Onion Context and the reusable
`icm` skill.

Accepted decision: **Option B for new Onion Context workspaces**. The installed
`icm` skill keeps explicit paper-native compatibility so existing projects
remain readable, but migration to Onion naming is a requested change, not a
second first-class operating mode. See
`docs/adr/0001-codex-local-icm-naming.md`.

## Option A: Paper-Native ICM

Use the paper's convention directly:

```text
CLAUDE.md
CONTEXT.md
stages/
  01_name/
    CONTEXT.md
    references/
    output/
```

Pros:

- Closest to the paper and author examples.
- Easiest for someone reading ICM material elsewhere.
- Stage contracts have one canonical name.

Cons:

- Conflicts with `grill-with-docs`, where `CONTEXT.md` is glossary only.
- Makes `CONTEXT.md` mean different things in different folders.
- Harder to combine domain-language docs with executable stage contracts.

## Option B: Codex-Local ICM

Reserve `CONTEXT.md` for glossary language and use explicit ICM file names:

```text
CLAUDE.md
CONTEXT.md
ROUTER.md
stages/
  01_name/
    STAGE.md
    references/
    output/
```

Pros:

- Preserves the `grill-with-docs` glossary discipline.
- Makes routing and stage contracts visually explicit.
- Avoids overloading a filename that already has local meaning.

Cons:

- Diverges from paper-native ICM examples.
- Requires the skill to translate between ICM literature and local convention.

## Option C: Compatibility/Migration Skill

Make the skill detect the repository's convention only for compatibility:

- If a repo already uses `CONTEXT.md` as stage contracts, read it without
  rewriting.
- If a repo uses `CONTEXT.md` as a glossary, create `ROUTER.md` and `STAGE.md`.
- If no convention exists, default to Onion naming.
- If the user asks to migrate, convert stage `CONTEXT.md` files to `STAGE.md`
  while preserving behavior, gates, provenance, and sources.

Pros:

- Existing paper-native projects remain usable.
- New workspaces stay aligned with Onion naming.
- Migration is explicit and reviewable.

Cons:

- Requires old examples to be labeled as compatibility or historical material.
- Requires migration checks so `CONTEXT.md` does not remain a default stage name.

## Decision

Use **Option B for `onion-context` and all new Onion Context workspaces**. The
installed `icm` skill reads paper-native workspaces as compatibility material and
documents an explicit migration path to Onion naming.

This keeps domain language clean while allowing older paper-native workspaces to
remain readable until a user requests migration.

## Sources

- `docs/findings/icm-paper-findings.md` - paper-native naming and local conflict.
- `docs/adr/0001-codex-local-icm-naming.md` - accepted naming decision.
- User confirmation - Onion naming is canonical and paper-native ICM remains a
  compatibility/migration path.
