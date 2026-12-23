# Release notes

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The 192 Node tests and fixture smoke reported on 8 December apply to 0.6.4+lyrics.5.local.1, not to the range.1 snapshot. The 179/179 and 189/189 results are likewise historical. Range.1 needs its own evidence; human-voice accuracy, browser acceptance and real private packs remain unqualified unless separately demonstrated. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


> **December 7, 2026 update:** Historical documented release: 0.6.4+lyrics.5; that package manifest declared the local revision `0.6.4+lyrics.5.local.1`. The local.1 snapshot passed 192 Node tests, typecheck and the fixture-based local-pack server smoke in the V10 offline rerun (2026-12-08); real private packs and browser/human use remain unqualified. The 0.6.0 README and older release notes are historical where they describe lyrics or validation. See [Lyrics 5 and Local Validation](Lyrics-5-and-Local-Validation). Dated evidence below retains its original scope.

| Version | Main changes | Node tests reported |
|---|---|---:|
| 0.1.0 | Initial static prototype, audio capture, pitch scoring and import | 60 |
| 0.2.0 | Rebuild-before-test, regression fixes, MXL/UltraStar, wait mode, experimental free alignment | 89 |
| 0.3.0 | Independent attack evidence, manual intervals, replay and compatible comparisons, Praat benchmark | 108 |
| 0.4.0 | Automatic coach, phrase anchors, final microphone SwiftF0 adapter | 123 |
| 0.5.0 | Melody library, editor revisions, IndexedDB, portable melody packages and coach history | 138 |
| 0.6.0 | Experimental instrumental diagnostic, independent rhythm, temporary replay, optional OSMD | 149 |
| 0.6.1 | 25–150% speed, preview/countdown choices, original/synthesized accompaniment without score | 156 |
| 0.6.2 | Independent replay panel, incomplete PCM diagnostics and test-server cleanup | 161 |
| 0.6.3 | Remembered backing tracks and profile preferences, Windows readiness/cleanup | 165 |
| 0.6.3+repertoire.2 | Repertoire extensions, individual approval and targeted removal | 171 |
| 0.6.3+repertoire.2.listen.2 | Whole-song default, label cleanup, audio-clock highlighting and pagination | 175 |
| **0.6.4** | **Practice Transport: finite listening loops, pause, fixed speed progression, metronome, note selection and role-specific session tracks** | **179** |

## v0.5.0 validation update

A subsequent Windows run reproduced 138/138 passing tests, successful TypeScript type checking and synthetic benchmark completion. Optional ONNX Runtime Web installation and rebuilding succeeded. Starting the server on 4173 failed with `EADDRINUSE`; browser and actual SwiftF0 inference remain unverified by that run.

## v0.6.4 — December 7, 2026: development-cycle closure

The Windows run passed 179/179 Node tests (zero failed/skipped), strict TypeScript checking and eight integration scripts. Server startup succeeded. Listening controls are now validated by the supplied Chromium smoke tests, including pause/resume/stop, note highlighting past 24 notes, finite repeats and speed isolation. Existing backing, memory, karaoke, repertoire and library scenarios also passed. The old pending Windows note in `docs/27-RELEASE-v0.6.4.md` is superseded for these executed scenarios.

No new singing scoring, physical voice certification, OSMD cursor, or automatic PDF/MP3 extraction is included. The v0.6.4 source remains the baseline for the next proposed Practice Coach cycle. See [Testing and Benchmarks](Testing-and-Benchmarks), [Practice Transport](Practice-Transport), [Roadmap](Roadmap) and main-repo `TODO-UPGRADE.md`. Older notes remain historical, not descriptions of current implementation.
