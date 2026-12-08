# Architecture

## Current implementation

Khorus v0.6.4 uses strict TypeScript and native DOM UI, a static build and a small Node development server. It has no mandatory backend, account service, cloud database or GPU. This differs from the proposed future React/Vite monorepo; do not mistake the design documents for shipped dependencies.

```mermaid
flowchart TD
    Files[MusicXML / MIDI / MXL / UltraStar / Khorus / Repertoire] --> Music[Importers and melody validation]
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
    Ref --> Listen[Reference transport and native staff]
    Backing[Local backing file] --> Audio
    Memory[Auxiliary IndexedDB: tracks and preferences] --> Backing
    Memory --> Listen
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
| Reference playback | `src/listen-transport.ts`, `src/listen-display.ts`, `src/staff.ts` |
| Accompaniment and rhythm | `src/transport.ts`, `src/media-guide.ts`, `src/rhythm.ts` |
| Local practice memory | `src/practice-options.ts`, `src/practice-memory.ts`, `src/practice-memory-ui.ts` |
| Repertoires and original score | `src/repertoire.ts`, `src/osmd-viewer.ts` |
| Reports | `src/replay.ts`, `src/compare.ts`, `src/detector-agreement.ts` |

`src/contracts.ts` contains design contracts; the canonical target model in the specifications is not fully implemented in all adapters. `dist/` is generated, `tests/` holds Node tests, and `tools/` contains build, validation and optional setup scripts.

## Separation of transports

The listening transport uses the Web Audio scheduling origin for note highlights, finite repeats, pause/resume and beat-grid clicks. It never opens the microphone or changes the singing speed preference. Singing capture has a separate lifecycle; pausing a listening context is not an implementation of pausing scored capture. Native media playback at variable speed preserves pitch through the browser but is not calibrated against the microphone. Accompanied runs do not enter normal score history. Auxiliary IndexedDB stores explicit backing files and profile preferences separately from JSON exports.

## Design principles

Keep pure musical/scoring logic independent of UI. Use one approved reference and an explicit timebase, never a UI animation clock for evaluation. Preserve source revisions and user choices. Distinguish observation quality from correctness, and rhythm from pitch. Perform analysis locally by default. Reuse permissively licensed components where practical; assess copyleft integrations before combining code.

The `docs/` tree and `AGENTS.md` provide the more detailed design, release notes and acceptance criteria. When those documents describe a future architecture, use the latest implementation-status and backlog sections for the actual current state.

## Référence propriétaire — snapshot du 7 décembre 2026

Architecture specification; implementation status is separately tracked.

### Architecture cible

```mermaid
flowchart TD
  I[MusicXML / MIDI / UltraStar / ABC] --> M[Music adapter + canonical timeline]
  C[Song Creator externe] --> M
  M --> P[Playback scheduler]
  M --> E[Evaluation pure]
  A[Microphone ou fichier] --> W[AudioWorklet / PCM decoder]
  W --> L[Pitchy worker]
  W --> B[PCM local]
  B --> N[SwiftF0 ONNX worker]
  L --> V[Courbe live provisoire]
  N --> E
  E --> R[Rapport versionné]
  R --> K[Coaching]
  P --> V
  M --> V
  R --> S[(IndexedDB / OPFS)]
  K --> S
```

### Stack décidé / proposé

| Couche | Technologie | Politique |
|---|---|---|
| Web | React, TypeScript strict, Vite | SPA/PWA statique, routes et chargement différé |
| UI | Tailwind, shadcn/ui | Composants accessibles, tokens ; pas de dépendance graphique multiple |
| État | Zustand | Orchestration UI ; frames en buffers hors store |
| Audio | Web Audio API, AudioWorklet, Worker | Horloge audio native, synthèse minimale |
| Live | Pitchy | Dépendance 0BSD ; mesurer les latences |
| Final | SwiftF0 ONNX, onnxruntime-web | WASM en premier, worker, validation par rapport au wrapper Python |
| Partition | OSMD | Rendu et candidat pour chronologie déroulée ; gate de conformité |
| MIDI | @tonejs/midi | Adaptateur unique |
| Compression | fflate | MXL et .khorus, extraction bornée |
| Validation | Zod ou JSON Schema via adaptateur unique | Ne pas maintenir deux vérités divergentes |
| Stockage | Dexie/IndexedDB, OPFS | OPFS facultatif, repli IndexedDB |
| Graphique | Canvas 2D, SVG pour partition | Aucun moteur 3D |
| Tests | Vitest, Playwright, Python pytest | Tests synthétiques, browser et parity |
| Outils avancés | Python + uv, CLI Audiveris | Hors runtime MVP ; FastAPI seulement si besoin d'un service local |

Pin versions et lockfile au bootstrap ; aucune version non vérifiée imposée ici. Node LTS supporté par Vite choisi et épinglé (fichier `.node-version`). Démarrer avec une seule app et cinq packages. Ne pas intégrer simultanément Tone.js, alphaTab et VexFlow indépendamment d'OSMD. Tone.js facultatif si accompagnement complexe ; ABCJS chargé à la demande.

Source du dépôt : `docs/02-ARCHITECTURE.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
