# Onion Context

![Onion Context: Organize project context so coding agents can find it.](.github/branding/banner.jpg)

Onion Context is the working project for turning Interpretable Context Methodology
into a practical Codex skill, quality frame, and workspace convention.

The goal is a low-token middle layer for project setup, refactoring, and
organization: enough structure for agents to route themselves through the right
context, without pulling whole repositories or adopting a heavyweight
orchestration framework.

## Origin

The idea path was: Jake Van Clief on YouTube, then the ICM paper, then this
applied Codex version. See `docs/origin.md` for attribution and links.

## Use Cases

- Set up a new project with agent-readable structure from the start.
- Refactor an existing repo through reviewed inventory, boundary, plan,
  implementation, and validation passes.
- Organize project context so agents can stay low-token and avoid broad scans.
- Add stage contracts and provenance to make agent work inspectable.

Start here:

- `CLAUDE.md` - project instructions and loading order
- `CONTEXT.md` - glossary only
- `ROUTER.md` - task routing
- `docs/origin.md` - idea path, attribution, and adaptation posture
- `docs/applying-onion-context.md` - how to use the pattern for setup,
  refactoring, and organization
- `docs/provenance.md` - lightweight source-tracking convention
- `docs/findings/icm-paper-findings.md` - synthesis of the summary and white paper
- `docs/quality-frame.md` - quality bar for ICM-style workspaces
- `docs/options.md` - naming and convention options
- `docs/adr/0001-codex-local-icm-naming.md` - accepted naming decision
- `stages/README.md` - self-hosting ICM stage map
- `skill/icm/` - repo-local mirror of the installed Codex skill
- `sources/SOURCES.md` - source posture and non-authoritative references

Primary sources were the summarized context and the ICM white paper. Third party
GitHub implementations are non-authoritative and should be used only if the
paper-backed frame leaves a practical gap.

## Sources

- `docs/origin.md` - origin story and public attribution.
- `sources/SOURCES.md` - source posture and non-authoritative reference policy.
