# ICM Paper Findings

Sources:

- User-supplied summary of the ICM paper.
- White paper: *Interpretable Context Methodology: Folder Structure as Agent
  Architecture* by Jake Van Clief and David McDermott.
- Source posture: `../../sources/SOURCES.md`.

Third-party GitHub implementations were not used for this pass.

## Core Thesis

ICM argues that many sequential, human-reviewed AI workflows do not need a
CrewAI/LangGraph/AutoGen-style orchestration layer. They need a filesystem that
acts as routing, memory, state, documentation, handoff surface, and debug
surface.

Onion Context adapts that thesis for project setup, refactoring, and
organization: use enough context architecture to keep agents low-token and
well-routed, without forcing every project into a heavyweight framework.

The strongest practical pattern is:

```text
repository
  -> context hierarchy
  -> workflow stages
  -> inspectable artifacts
```

instead of:

```text
repository
  -> agent framework
  -> state machine
  -> artifacts
```

## Findings

1. **ICM has a narrow best-fit zone.** It is strongest when the workflow is
   sequential, reviewable, and repeatable. It is weak for real-time agent
   collaboration, high-concurrency services, and complex automated branching.

2. **The filesystem is the control surface.** Folder order encodes stage order.
   Folder boundaries encode separation of concerns. Plain files encode prompts,
   references, state, and handoffs.

3. **The five-layer model is the key extraction.** Layer 0 is identity, Layer 1
   is routing, Layer 2 is the stage contract, Layer 3 is reference context, and
   Layer 4 is working artifacts.

4. **Reference and working context must stay separate.** Reference context acts
   as constraints; working artifacts are inputs to transform. Mixing them forces
   the model to infer the difference and wastes attention.

5. **The stage contract is the main quality lever.** A stage should say what it
   reads, what it ignores, what it does, what it writes, and how its output is
   verified.

6. **Outputs are intermediate representations.** Each stage output should be
   useful to both a human reviewer and the next stage. This is the compiler-pass
   analogy made concrete.

7. **Human review gates are structural, not decorative.** The human can edit the
   artifact before the next stage reads it. This is where steering and correction
   happen.

8. **Observability is solved earlier than traceability.** ICM makes every
   intermediate artifact visible, but the paper admits that tracing an output
   phrase back to a specific source file or instruction is still future work.

9. **Provenance is the next practical upgrade.** Each artifact should name the
   source files and prior-stage outputs that shaped it, and later stages should
   verify alignment against those sources.

10. **Mechanical work should not be agent work.** Scripts should fetch, move,
    format, and validate deterministic data. Agents should handle semantic
    transformation, judgment, synthesis, and tradeoff reasoning.

11. **The evidence is promising but early.** The paper reports practitioner
    experience and self-reported intervention patterns, but no controlled
    comparison against monolithic prompting or framework orchestration.

12. **The paper-native naming conflicts with local doc discipline.** ICM uses
    `CONTEXT.md` for routing and stage contracts. `grill-with-docs` reserves
    `CONTEXT.md` for glossary language. This must be resolved before the local
    convention is locked.

## Immediate Skill Implications

The `icm` skill should:

- Start with a fit check: sequential, reviewable, repeatable.
- Refuse to load the whole repository as context.
- Separate reference context from working artifacts.
- Create stage contracts with explicit inputs, exclusions, outputs, review
  gates, and verification checks.
- Prefer source-level fixes when the same output correction recurs.
- Treat external ICM repositories as implementation examples, not canon.
- Detect existing repository naming conventions before choosing `CONTEXT.md`,
  `ROUTER.md`, or `STAGE.md`.

## Sources

- `../origin.md` - attribution path and applied adaptation posture.
- `../../sources/SOURCES.md` - source posture and public references.
