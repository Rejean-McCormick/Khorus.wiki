# Roadmap

This is an implementation and validation roadmap, not a commitment to dates. v0.5.0 includes the initial library, editor, coach and IndexedDB repository; no complete P0 acceptance gate has been certified on real devices.

## P0 — Reliability and validation

- [ ] Run browser, microphone, permission, stop/cancel and storage smoke tests on supported devices.
- [ ] Validate SwiftF0 actual ONNX inference, Python/WASM parity, model/runtime identity and detector agreement.
- [ ] Benchmark multiple detectors with annotated adult and child voice data, including octave errors and silence.
- [ ] Calibrate capture/playback latency and reference bleed; handle interruption and device changes.
- [ ] Improve independent spectral/phonetic attack detection and constrained automatic intra-phrase alignment.
- [ ] Validate reporting and comparison against annotated reference intervals; complete metadata and migrations.
- [ ] Validate IndexedDB migration, quota, conflict handling and recovery; consider opt-in audio storage.
- [ ] Add a lockfile, CI and reproducible cross-platform builds.

## P1 — Musical workflows

- [ ] Validate advanced MusicXML/MXL semantics and integrate complete OSMD rendering.
- [ ] Import ABC and expand the verified, rights-reviewed melody catalog.
- [ ] Extend the portable `.khorus` format with audio assets and documented migration.
- [ ] Add graphical piano-roll editing, insertion and richer tempo-map editing.
- [ ] Implement synchronized accompaniment, pause/seek/loop, and separate rhythmic assessment.
- [ ] Add microphone playback and waveform/pitch overlay with consent and deletion.
- [ ] Improve rendering performance, keyboard accessibility and mobile usability.
- [ ] Decide whether React/Vite/pnpm migration is worth its cost, with a documented ADR.

## P2 — Song creation and distribution

- [ ] PDF-to-MusicXML conversion through an Audiveris-based external workflow.
- [ ] Audio melody proposals via Basic Pitch/SwiftF0; optional Demucs source separation and lyric alignment.
- [ ] Human review and approval for every automatically extracted reference.
- [ ] Personalized adaptive coaching and robust progress tracking.
- [ ] Complete offline/PWA upgrade and mobile installation testing.
- [ ] Complete licensing, security, privacy and release acceptance review.

The detailed backlog with task identifiers R01–R23 and acceptance criteria lives in `docs/20-REMAINING.md`. Keep it authoritative for engineering work.
