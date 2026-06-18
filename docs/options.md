# ICM Convention Options

This file captures the naming decision behind Onion Context and the reusable
`icm` skill.

Accepted decision: **Option B for `onion-context`** and **Option C for the
installed `icm` skill**. See `docs/adr/0001-codex-local-icm-naming.md`.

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

## Option C: Dual-Mode Skill

Make the skill detect the repository's convention:

- If the repo already uses `CONTEXT.md` as stage contracts, follow it.
- If the repo uses `CONTEXT.md` as a glossary, create `ROUTER.md` and `STAGE.md`.
- If no convention exists, ask once or default to Codex-local naming.

Pros:

- Portable across paper-native examples and local Codex projects.
- Lets existing repos keep their conventions.
- Best fit for a reusable `icm` skill.

Cons:

- Adds one decision branch to the skill.
- Slightly less pure than a single canonical convention.

## Decision

Use **Option B for `onion-context`** and **Option C for the installed `icm`
skill**, with Codex-local naming as the default when a repo already treats
`CONTEXT.md` as glossary language.

This recommendation keeps domain language clean while still allowing the skill
to operate in paper-native workspaces.

## Sources

- `docs/findings/icm-paper-findings.md` - paper-native naming and local conflict.
- `docs/adr/0001-codex-local-icm-naming.md` - accepted naming decision.
- User confirmation - `onion-context` uses Codex-local naming while the skill
  remains dual-mode.
