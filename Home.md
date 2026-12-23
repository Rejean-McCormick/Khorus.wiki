# Khorus

<!-- koa-wiki-source-review-20261223:begin -->
> **Source review — 23 December 2026.** The current package adds free vocal-range measurement and a separate local educational reflection export; lyrics.5 and local.1 remain historical evidence.
>
> **Version/scope: ** 0.6.4+range.1 (declared local package; earlier test baselines historical). See [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23) for sources, limitations and dated evidence.
<!-- koa-wiki-source-review-20261223:end -->

> **December 7, 2026 snapshot update.** Historical documented release: 0.6.4+lyrics.5; that earlier package manifest declared the local revision `0.6.4+lyrics.5.local.1`. The local.1 snapshot passed 192 Node tests, typecheck and the fixture-based local-pack server smoke in the V10 offline rerun (2026-12-08); real private packs and browser/human use remain unqualified. The 0.6.0 README and older release notes are historical where they describe lyrics or validation.

- [Lyrics 5 and Local Validation](Lyrics-5-and-Local-Validation)

**Sing in tune, one note at a time.**

Khorus is a local-first singing coach and vocal pitch analysis application for learners, families and music educators. It combines imported melodies, reference playback, real-time microphone feedback and deterministic note-level assessment. The aim is to measure pitch honestly, rather than reward a singer for a hidden transposition.

## What you can do today

- Import a monophonic melody from MusicXML, MXL, MIDI, UltraStar TXT or a melody-only `.khorus` package.
- Listen to and approve the reference, then practice a selected passage or individual notes.
- Use the automatic coach to repeat notes until a sustained pitch is within tolerance.
- Analyze a synchronized recording, or experiment with free singing and manually confirmed note intervals.
- Edit melodies, create immutable revisions, and track practice in local profiles.
- Listen to the whole song or an A–B passage, follow highlighted notes, pause, repeat at progressively higher speeds and use a synchronized metronome.
- Practice with local instrumental/original recordings or a synthesized melody; optionally retain backing tracks and singer preferences on the device.
- Install independent `.khoruspack` repertoires, including the optional Catholic repertoire; approve each melody locally.

**Historical baseline: v0.6.4 — Practice Transport (December 7, 2026).** The Windows validation run passed 179/179 Node tests, strict TypeScript checking and all eight integration scripts. This closes the current development cycle, not the full product acceptance process. The UI is French; this wiki is English. Accompanied singing is experimental; the optional OSMD viewer displays the original MusicXML but does not yet highlight its notes. Automatic PDF/MP3 song extraction, scored singing loops and physical vocal accuracy validation remain future work.

## Start here

| Page | Purpose |
|---|---|
| [Getting Started](Getting-Started) | Install, build and run locally |
| [User Guide](User-Guide) | Library, singing exercises and reports |
| [Practice Transport](Practice-Transport) | A–B, pause, metronome, backing tracks |
| [Song Formats](Song-Formats) | Import and transfer melodies |
| [Scoring and Alignment](Scoring-and-Alignment) | Understand what scores mean |
| [Audio Engine](Audio-Engine) | Pitchy, SwiftF0 and capture |
| [Architecture](Architecture) | Current code and future design |
| [Testing and Benchmarks](Testing-and-Benchmarks) | Verified results and acceptance tests |
| [Privacy and Storage](Privacy-and-Storage) | Data ownership and backups |
| [Troubleshooting](Troubleshooting) | Common startup and audio problems |
| [Development and Contributing](Development-and-Contributing) | Developer workflow and invariants |
| [Roadmap](Roadmap) | Remaining work and release gates |
| [Licensing](Licensing) | Third-party components and project licensing |
| [Release Notes](Release-Notes) | History through v0.6.4 |

Khorus is an educational tool, not a medical diagnostic system. A singing score is a measurement under a particular reference and configuration, not a judgment of a person's musical potential.
