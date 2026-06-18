# Origin and Attribution

Onion Context started from a discovery path:

1. The idea was first encountered through Jake Van Clief's YouTube work,
   especially the folder-structure argument in "Stop Building AI Agents. Use
   This Folder System Instead."
2. That led to the white paper *Interpretable Context Methodology: Folder
   Structure as Agent Architecture* by Jake Van Clief and David McDermott.
3. Onion Context applies that frame to Codex projects, with a focus on project
   setup, refactoring, organization, and low-token agent navigation.

## What Carries Over

Onion Context is inspired by these ICM ideas:

- Folder structure can act as an orchestration surface.
- Stages should have one job and explicit handoff artifacts.
- Reference context should stay separate from working artifacts.
- Human review gates should happen between stages.
- Stage outputs should be readable intermediate representations.
- Provenance and source-level fixes are the path toward better debugging.

## What Onion Context Changes

Onion Context is an applied adaptation, not an official ICM implementation.

- It uses Codex-local naming: `CONTEXT.md` is glossary-only, `ROUTER.md` routes
  work, and `STAGE.md` defines stage contracts.
- It treats low-token routing as a first-class goal.
- It targets repo setup, refactoring, and organization as much as repeatable
  content workflows.
- It packages the pattern as a Codex skill and a self-hosting example project.

## Attribution Links

- Jake Van Clief on YouTube: <https://www.youtube.com/@JEVanClief>
- "Stop Building AI Agents. Use This Folder System Instead.": <https://www.youtube.com/watch?v=MkN-ss2Nl10>
- arXiv paper: <https://arxiv.org/abs/2603.16021>

## Suggested Attribution

Onion Context is inspired by Jake Van Clief's public explanation of
Interpretable Context Methodology and by the paper *Interpretable Context
Methodology: Folder Structure as Agent Architecture* by Jake Van Clief and David
McDermott. This repository applies those ideas to low-token Codex project setup,
refactoring, and organization.

## Sources

- User direction for this repository - idea path from Jake Van Clief on YouTube
  to the ICM paper to this applied version.
- `sources/SOURCES.md` - source posture and non-authoritative reference policy.
- Public links listed above - attribution targets.
