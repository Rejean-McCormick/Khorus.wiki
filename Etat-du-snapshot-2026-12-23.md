# Source review — 23 December 2026

**Khorus — 0.6.4+range.1 (declared local package; earlier test baselines historical)**

The current package adds free vocal-range measurement and a separate local educational reflection export; lyrics.5 and local.1 remain historical evidence.

## Scope

Documentary reconciliation of the 23 December 2026 SmartDump. Historical results retain their dates; source presence does not imply a test run, admission or activation.

## Source observations

- The vocal-range tab supports free measurement, a three-analysis filter for isolated detections, an unbounded scrolling curve and observed extremes/semitone span. The profile save is explicit and raw audio is not retained by the range contract.
- Voice-type labels are indicative only. Observed extrema are not comfortable tessitura or a voice-type determination. Practice without forcing the voice.
- The local education reflection CLI writes a separate JSON candidate from observation and adjustment; it does not access recordings, pitch tracks, profiles, scores or lyrics.
- The 192 Node tests and fixture smoke reported on 8 December apply to 0.6.4+lyrics.5.local.1, not to the range.1 snapshot. The 179/179 and 189/189 results are likewise historical. Range.1 needs its own evidence; human-voice accuracy, browser acceptance and real private packs remain unqualified unless separately demonstrated.

## Owner repository sources

| Repository-relative file | SHA-256 of captured source |
|---|---|
| `package.json` | `9adda6b28ebb0439a3782ed512d0298a9299b31e6e5a3c2e107166a994ac3ea5` |
| `README.md` | `53af94b3f85110f77b9326595d81cd23bf481d5702f58a488bb1d85f0bd7b0dd` |
| `docs/36-RELEASE-v0.6.4-range.1.md` | `ac8569b79bf1bf8f77d6afbe7c1a185a80082d7233f8fb303caf79109fcd88c0` |
| `tools/education-reflection.mjs` | `6cef74d751d16c3a211b18ef132d171ff346bcedcc64f854fce598edb7239013` |
| `public/education-reflection-core.mjs` | `b369ca60b7054f145dae0fa29dae71fb041d2f363841907b89e655e5a7895e41` |

## Wiki navigation

- [Home](Home)
- [Release Notes](Release-Notes)
- [Roadmap](Roadmap)
- [User Guide](User-Guide)
- [Testing and Benchmarks](Testing-and-Benchmarks)
- [Getting Started](Getting-Started)
- [Privacy and Storage](Privacy-and-Storage)

## Limits of this update

This page reflects supplied snapshots, not live GitHub. The 32 wiki pages excluded from the SmartDump by its security policy are not reconstructed. No product test, build, database access, publication, contract change or index mutation was performed for this page.
