# Roadmap

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The 192 Node tests and fixture smoke reported on 8 December apply to 0.6.4+lyrics.5.local.1, not to the range.1 snapshot. The 179/179 and 189/189 results are likewise historical. Range.1 needs its own evidence; human-voice accuracy, browser acceptance and real private packs remain unqualified unless separately demonstrated. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


**Historical test snapshot: `0.6.4+lyrics.5.local.1`.** The V10 rerun (2026-12-08) passed 192 Node tests, typecheck and the fixture-based local-pack server smoke. Local discovery preserves installed packs; browser and actual private collection qualification remain open. The documented release of that checkpoint was lyrics.5. The earlier v0.6.4 cycle recorded 179/179 Node tests and eight Windows integration scripts passed. The lyrics.5 owner report records 189/189 tests, typecheck and Python smoke-script compilation passed; the actual lyrics browser smoke was blocked by `ERR_BLOCKED_BY_ADMINISTRATOR` and still requires a Windows run. This does not certify human-voice accuracy or public-release readiness. The next versions below are proposed, not scheduled or shipped.

## Delivered and to preserve

- [x] Native TypeScript/DOM application, local profiles, IndexedDB migration and tested conflict handling, melody revisions and `.khorus` packages.
- [x] Monophonic import and approval, note coach, synchronized scoring, experimental free alignment, independent rhythmic diagnostics.
- [x] Pitchy live analysis and optional final SwiftF0; earlier synthetic Python/WASM parity (not human validation).
- [x] Experimental accompaniment, temporary voice replay, remembered backing tracks and singer preferences; no accompanied score in normal history.
- [x] Data-only repertoire extensions, whole-song default and native note highlighting.
- [x] Finite A–B listening loops, pause/resume, fixed speed progression, metronome, note-click navigation and session track retention.
- [x] Eight baseline Windows integration scripts (see [Testing and Benchmarks](Testing-and-Benchmarks)).

- [x] Lyrics-only catalog repair, exact legacy-text matching on read and preservation of divergent personal texts; local syllable entry with count validation and transactional persistence. The simplified Vive le vent refrain accepts 25 entries, with `↳` for melisma and `·` for no syllable. No supplied copyrighted lyrics, no changed musical reference or approval. Personal text is included in the user JSON export. Browser and singing validation remain open.

## Proposed v0.6.5 — Practice Coach (P0)

- [ ] **U01 — Singing A–B repetitions:** independent takes with bounded repetitions and explicit initial consent; cancel safely in every state. Do not concatenate captures or inflate mastery.
- [ ] **U02 — Singing pause/resume:** explicit state machine, sample-clock/epoch semantics, safe resource release and no scoring across a gap. If continuity cannot be established, restart from A and mark the previous take interrupted.
- [ ] **U03 — Adaptive speed:** increase only after a compatible final score with adequate evidence. Never use an accompanied diagnostic to advance; never transpose. Distinct from fixed listening increments.
- [ ] **U04 — Targeted exercises:** propose notes/passages with explicit reasons, distinguish uncertain from incorrect, retain first-attempt history and independent mastery.

## P0 — Cross-cutting accuracy and safety gates

- [ ] **U05 — Physical voice validation:** consented, independently annotated adult/child recordings; evaluate fundamental error, coverage, octave mistakes, false positives, latency and detector agreement. No private voice corpus in Git.
- [ ] **U06 — Calibration and bleed:** input/output latency, drift, music-only/silence cases, headphones/speakers, real variable-rate pitch preservation.
- [ ] **U07 — Accompanied scoring:** blocked until U05/U06 pass; keep unverified music overlap out of score history.
- [ ] **U08 — Reproducibility and alignment:** runtime/model identities, reference and parameter provenance, stronger independent attack evidence and constrained local tempo alignment; compare only compatible reports.

## Proposed v0.6.6 and consolidation (P1)

- [ ] **U09 — OSMD cursor:** map exact approved voice/revision and occurrences, rests, repeats and tempo; refuse ambiguous mappings and keep native staff fallback.
- [ ] **U10 — Saved passages:** named A–B favorites by song revision and singer; explicit remapping after edits; full-song default otherwise.
- [ ] **U11 — Attempt comparisons:** aligned pitch/note views, separate metrics and coverage; optional temporary synchronized replay.
- [ ] **U12 — Library and data:** explicit opt-in audio backups with manifests/quotas, recovery, graphical editing, ABC import, broader MusicXML/UltraStar coverage and reviewed repertoire rights.
- [ ] **U13 — Reproducible toolchain:** lockfile, pinned optional runtimes, CI and cross-platform builds, dependency/license/security review.
- [ ] **U14 — PWA/UX/devices:** keyboard accessibility, physical mobile tests, offline/upgrade/rollback, performance, permission and device interruption handling. Framework migration only with a justified ADR.

## P2 — Song Creator and release

- [ ] **U15 — PDF to MusicXML:** prefer original MusicXML, otherwise optional local external Audiveris after license review; compare with PDF, edit and approve manually.
- [ ] **U16 — MP3 to melody:** local optional extraction proposals (e.g. SwiftF0, Basic Pitch, optional Demucs separation), editable timing/pitches/lyrics, source provenance and independent evaluation. No automatic transposition or approval.
- [ ] **U17 — Long-term coaching:** spaced practice and individualized, comfortable exercises without health claims or score pressure.
- [ ] **U18 — Release gates:** project license, notices, security/privacy review, malicious ZIP/XML tests, pilot users, support and recovery. Version 1.0 only after documented acceptance.

## Engineering handoff

The main source repository's `TODO-UPGRADE.md` is the December 7 closure handoff, with detailed U01–U18 acceptance criteria and PowerShell 7 validation. It complements `AGENTS.md` and `docs/20-REMAINING.md` (R01–R23); those specifications remain important. Read the current source before implementing, and do not treat future architecture or priorities as shipped functionality. See [Development and Contributing](Development-and-Contributing).
