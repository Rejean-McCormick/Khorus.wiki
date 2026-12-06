# Development and contributing

## Workflow

Read `AGENTS.md`, `docs/README.md`, `docs/18-IMPLEMENTATION-STATUS.md` and the latest section of `docs/20-REMAINING.md` before coding. These define the invariants and the current backlog. Keep large reference repositories outside the active source context.

```powershell
npm install
npm test
npm run typecheck
npm run bench
```

Use focused branches and commits, add regression tests for discovered defects, and distinguish measured results from design targets. For browser-dependent changes, run the appropriate smoke test and record browser/OS versions and any failures. A failed acceptance test must not be reclassified as passed simply to ship a release.

## Non-negotiable rules

- Never change the key or select an alignment/detector to maximize a singer's score.
- Treat missing and ambiguous evidence explicitly. Do not drop it from the expected-note denominator.
- Preserve references and their hashes across revisions.
- Separate score, articulation, rhythm and mastery.
- Keep microphone and recording data local unless the user explicitly chooses to export it.
- Do not introduce dependencies or copyleft code without reviewing licenses.
- Never fabricate test, benchmark or validation results.

## Pull request guidance

Describe the problem, design decision, files changed, tests and limitations. Include synthetic fixtures rather than personal recordings. For changes to scoring, include adversarial cases (semitone and octave offsets, held/repeated notes, silence, insufficient coverage, and transposition). For imports, test malformed and unsupported data. For storage, test corruption, stale revisions and migration.

The eventual move to React/Vite/pnpm is optional pending an architecture decision. Preserve tested core functions rather than rewriting them for stylistic reasons. The final project license must be selected before making broad reuse or contribution promises.
