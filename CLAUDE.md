# onion-context

Purpose: turn Interpretable Context Methodology into a durable Codex skill and a
small set of workspace conventions for low-token, context-driven agent
workflows.

Onion Context is aimed at project setup, refactoring, and organization. It gives
agents a middle layer between "read everything" and "build a full orchestrator":
explicit routing, staged contracts, small reference packs, and inspectable
working artifacts.

## Status

- Source posture: `sources/SOURCES.md`
- Installed skill: `~/.codex/skills/icm/SKILL.md`
- Repo skill mirror: `skill/icm/`

Do not treat opinionated GitHub implementations as authoritative. Use them only
after the paper-backed frame and local project docs fail to answer a practical
question.

## Loading Order

1. Read this file.
2. Read `CONTEXT.md` for project language.
3. Read `ROUTER.md` to choose the right project docs.
4. Read `docs/origin.md` when explaining attribution or the idea path.
5. Read `docs/applying-onion-context.md` when applying the pattern to setup,
   refactoring, or organization.
6. Read `docs/findings/icm-paper-findings.md` when reasoning from the paper.
7. Read `docs/quality-frame.md` when designing or reviewing an ICM workspace.
8. Read `stages/README.md` when changing the project or installed skill.

## Naming Convention

The ICM paper uses `CONTEXT.md` for routing and stage contracts. The
`grill-with-docs` convention reserves `CONTEXT.md` for glossary language only.

Onion Context resolves that conflict with Codex-local ICM naming:

- `CONTEXT.md` means glossary.
- `ROUTER.md` means task routing.
- `STAGE.md` means stage contract.

The accepted decision is recorded in
`docs/adr/0001-codex-local-icm-naming.md`.

## Working Rules

- Use `stages/*/STAGE.md` for self-hosted workflow passes.
- Keep `skill/icm/` in sync with `~/.codex/skills/icm/` when changing
  the installed skill.
- Keep source findings separate from recommendations.
- Separate reference context from working artifacts in every design.
- Prefer small stage contracts with explicit inputs, outputs, exclusions, and
  verification checks.
- Add `Sources` sections to promoted artifacts.
- Preserve human review gates between stages.
- Do not claim ICM replaces frameworks for real-time, concurrent, high-scale, or
  deeply automated branching systems.

## Sources

- `docs/origin.md` - attribution and adaptation posture.
- `docs/applying-onion-context.md` - target uses for setup, refactoring, and
  organization.
