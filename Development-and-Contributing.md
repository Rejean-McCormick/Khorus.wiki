# Development and contributing

## Workflow

Read `AGENTS.md`, `TODO-UPGRADE.md`, `docs/README.md`, `docs/18-IMPLEMENTATION-STATUS.md`, `docs/27-RELEASE-v0.6.4.md` and the latest section of `docs/20-REMAINING.md` before coding. `TODO-UPGRADE.md` is the December 7 handoff; keep it with the main source repository. The latest Windows validation supersedes older pending-browser statements for the eight executed scripts. These define the invariants and the current backlog. Keep large reference repositories outside the active source context.

```powershell
npm install # fresh checkout only; preserve optional runtimes on existing installations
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

## Upgrade delivery

Start from the actual current source version, not a reconstructed earlier snapshot. Commit/back up local changes, validate the baseline and choose a focused task from the handoff. Deliver only changed/new source, tests and documentation with a base-version check, SHA-256 manifest, explicit PowerShell 7 validation and a rollback plan. Do not bundle `node_modules`, generated `dist/`, optional installed bundles or private audio. Update the version, service-worker cache where applicable, release notes and backlog. Preserve song revision IDs, score history, repertoire and auxiliary practice memory. For capture changes, test cancellation in every state and never concatenate across an unobserved gap.

## Pull request guidance

Describe the problem, design decision, files changed, tests and limitations. Include synthetic fixtures rather than personal recordings. For changes to scoring, include adversarial cases (semitone and octave offsets, held/repeated notes, silence, insufficient coverage, and transposition). For imports, test malformed and unsupported data. For storage, test corruption, stale revisions and migration.

The eventual move to React/Vite/pnpm is optional pending an architecture decision. Preserve tested core functions rather than rewriting them for stylistic reasons. The final project license must be selected before making broad reuse or contribution promises.
