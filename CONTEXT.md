# Onion Context

Onion Context defines language for translating Interpretable Context Methodology
from a white-paper pattern into Codex skills and workflow folders.

## Language

**Interpretable Context Methodology (ICM)**:
A method for orchestrating sequential, human-reviewed AI workflows by using
folder structure and plain-text artifacts as the control surface.
_Avoid_: Agent framework, multi-agent framework

**Context Architecture**:
The deliberate arrangement of instructions, references, and working artifacts so
an agent loads only what the current stage needs.
_Avoid_: Prompt bundle, big prompt

**Reference Context**:
Stable knowledge or constraints that persist across runs and should shape how
the agent works.
_Avoid_: Background dump, permanent memory

**Working Artifact**:
A run-specific input or output that a stage reads, transforms, or hands to a
later stage.
_Avoid_: Context, reference doc

**Stage**:
One workflow pass with a single job and an inspectable handoff artifact.
_Avoid_: Agent, department

**Stage Contract**:
The human-readable agreement that defines what a stage reads, does, writes, and
checks.
_Avoid_: Prompt, task note

**Review Gate**:
A human checkpoint between stages where the latest working artifact can be
accepted, edited, rerun, skipped, or abandoned.
_Avoid_: Approval ceremony

**Routing Surface**:
The files and folders that tell an agent where to go next and which material is
in scope.
_Avoid_: Orchestrator, controller

**Provenance**:
The record of which source files, reference context, and prior artifacts informed
an output.
_Avoid_: Citation, footnote

**Source-Level Fix**:
A change to a stage contract or reference context that prevents a recurring
output correction in future runs.
_Avoid_: Output patch

**Quality Frame**:
The evaluation lens used to decide whether an ICM workspace is scoped, traceable,
reviewable, and worth using instead of a framework.
_Avoid_: Rubric

**Self-Hosting Workspace**:
An ICM workspace that uses its own stage contracts and review gates to maintain
its docs, conventions, and skill behavior.
_Avoid_: Meta project, example folder

**Low-Token Routing**:
A context architecture practice where agents read routing files and exact stage
inputs instead of loading broad repository context.
_Avoid_: Context dump, full-repo scan

**Middle Layer**:
A lightweight project structure between raw documentation and a full
orchestration framework, used to make setup, refactoring, and organization more
navigable for agents.
_Avoid_: Framework, prompt folder

## Sources

- `docs/findings/icm-paper-findings.md` - paper-backed project terms.
- `docs/options.md` - Onion naming decision that reserves `CONTEXT.md` for
  glossary language.
- `docs/applying-onion-context.md` - applied setup, refactoring, and
  organization vocabulary.
