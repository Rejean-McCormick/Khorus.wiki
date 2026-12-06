# Architecture

## Current implementation

Khorus v0.5.0 uses strict TypeScript and native DOM UI, a static build and a small Node development server. It has no mandatory backend, account service, cloud database or GPU. This differs from the proposed future React/Vite monorepo; do not mistake the design documents for shipped dependencies.

```mermaid
flowchart TD
    Files[MusicXML / MIDI / MXL / UltraStar / Khorus] --> Music[Importers and melody validation]
    Music --> Ref[Approved reference and timeline]
    Mic[Microphone or recording] --> Audio[Capture and pitch detection]
    Audio --> Align[Timed or experimental free alignment]
    Ref --> Align
    Align --> Score[Deterministic scoring]
    Audio --> Coach[Automatic coach]
    Ref --> Coach
    Score --> History[Local reports]
    Coach --> History
    Music --> IDB[IndexedDB repository]
    History --> IDB
```

| Area | Current files |
|---|---|
| UI | `src/app.ts`, `public/index.html`, `public/style.css` |
| Audio | `src/audio.ts`, `public/*worklet*`, `public/pitch-worker.js`, `public/swift-f0.js` |
| Music | `src/music.ts`, `src/midi.ts`, `src/mxl.ts`, `src/ultrastar.ts` |
| Scoring | `src/scoring.ts`, `src/attacks.ts` |
| Alignment | `src/alignment.ts`, `src/manual-alignment.ts`, `src/phrase-alignment.ts` |
| Coaching | `src/wait.ts`, `src/coach.ts` |
| Library | `src/library.ts`, `src/staff.ts`, `src/song-package.ts` |
| Data | `src/storage.ts`, `src/idb.ts` |
| Reports | `src/replay.ts`, `src/compare.ts`, `src/detector-agreement.ts` |

`src/contracts.ts` contains design contracts; the canonical target model in the specifications is not fully implemented in all adapters. `dist/` is generated, `tests/` holds Node tests, and `tools/` contains build, validation and optional setup scripts.

## Design principles

Keep pure musical/scoring logic independent of UI. Use one approved reference and an explicit timebase, never a UI animation clock for evaluation. Preserve source revisions and user choices. Distinguish observation quality from correctness, and rhythm from pitch. Perform analysis locally by default. Reuse permissively licensed components where practical; assess copyleft integrations before combining code.

The `docs/` tree and `AGENTS.md` provide the more detailed design, release notes and acceptance criteria. When those documents describe a future architecture, use the latest implementation-status and backlog sections for the actual current state.
