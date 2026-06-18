# Provenance Convention

Every promoted Onion Context artifact should include a lightweight source trail.
The point is traceability, not ceremony.

## Required Section

Use a `## Sources` section near the top or bottom of promoted artifacts.

```md
## Sources

- `path/to/source.md` - what this source contributed.
- `stages/01_name/output/artifact.md` - prior-stage artifact used.
- User decision on YYYY-MM-DD - decision or constraint confirmed in conversation.
```

For external inspiration, include the public source URL when available.

## What To Track

Track:

- White papers, articles, videos, and upstream docs that shaped the artifact.
- Prior stage outputs used as inputs.
- ADRs or glossary terms that constrained the decision.
- User-confirmed decisions that explain why one path was chosen.

Do not track:

- Every file casually skimmed.
- Generic background knowledge.
- Tool output that did not affect the artifact.

## Refactoring Use

For refactoring, provenance should answer:

- Which module map or inventory led to this change?
- Which boundary decision authorized it?
- Which tests or validation checks proved it safe?
- Which source-level rule should be updated if the same correction repeats?

## Output Patching vs Source Fixing

If a reviewer edits the same kind of output three times, treat that as a source
signal. Update the relevant stage contract, reference file, glossary term, or ADR
instead of patching the final artifact forever.

## Minimal Footer

For small docs, this is enough:

```md
## Sources

- `docs/origin.md` - Onion Context attribution and adaptation posture.
- `docs/quality-frame.md` - quality criteria used for this artifact.
```

## Sources

- `docs/findings/icm-paper-findings.md` - provenance and traceability findings
  from the ICM paper.
- `docs/quality-frame.md` - provenance as a quality dimension.
- User direction for this repository - document the idea path and applied use.
