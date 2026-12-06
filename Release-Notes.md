# Release notes

| Version | Main changes | Node tests reported |
|---|---|---:|
| 0.1.0 | Initial static prototype, audio capture, pitch scoring and import | 60 |
| 0.2.0 | Rebuild-before-test, regression fixes, MXL/UltraStar, wait mode, experimental free alignment | 89 |
| 0.3.0 | Independent attack evidence, manual intervals, replay and compatible comparisons, Praat benchmark | 108 |
| 0.4.0 | Automatic coach, phrase anchors, final microphone SwiftF0 adapter | 123 |
| 0.5.0 | Melody library, editor revisions, IndexedDB, portable melody packages and coach history | 138 |

## v0.5.0 validation update

A subsequent Windows run reproduced 138/138 passing tests, successful TypeScript type checking and synthetic benchmark completion. Optional ONNX Runtime Web installation and rebuilding succeeded. Starting the server on 4173 failed with `EADDRINUSE`; browser and actual SwiftF0 inference remain unverified by that run.

The current product is still a prototype. Older version notes reflect their respective release snapshots, not the complete current state. Refer to the latest `docs/23-RELEASE-v0.5.md`, `docs/18-IMPLEMENTATION-STATUS.md` and `docs/20-REMAINING.md` for engineering details.
