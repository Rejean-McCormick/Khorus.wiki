# Audio engine

## Timing, analysis and lyric identity

The audio design uses the sample clock, not Worker arrival time, to map pitch frames to song position. Pause/seek opens a new transport segment; discontinuities must not be silently stitched. Live Pitchy confidence and final SwiftF0 voicing confidence are distinct measurements. Preserve raw frequency and quality flags before scoring; detector confidence is not pitch accuracy. Hardware calibration and speaker leakage remain qualification concerns.

The `0.6.4+lyrics.5` release changes catalogue text and local lyric handling, not the six musical identities, durations, pitches, tempos or approvals. Exact legacy lyric copies can be corrected on read; divergent user text is retained. For manual lyrics each occurrence has a syllable or explicit melisma/no-syllable marker; the expected count must match before a confirmed IndexedDB save. No new acoustic validation was reported. The release reports 189 unit tests and typecheck passing; the browser lyric smoke was blocked on localhost and prosody still requires singing review. See [Lyrics 5 and Local Validation](Lyrics-5-and-Local-Validation).

### Snapshot code landmarks (static review)

- `src/audio.ts`
- `src/transport.ts` — `backingPlan`
- `src/scoring.ts` — `pitchErrorCents`, `weightedMedian`, `validateConfig`, `validateTimeline`
- `src/catalog-lyrics.ts` — `addBuiltinLyrics`, `mergeBuiltinLyrics`, `builtinLyricsNotice`, `withLocalLyrics`
- `src/lyrics-view.ts` — `lyricPosition`, `lyricWindow`
- `src/idb.ts` — `readSnapshot`, `nextSnapshot`, `openDB`, `transaction`
- `tests/catalog-lyrics.test.mjs`
- `tools/lyrics-browser-smoke.py`

Owner documentation: `docs/06-AUDIO-PIPELINE.md`, `docs/32-RELEASE-v0.6.4-lyrics.5.md`. Test files are present in the snapshot; their execution was not repeated for this wiki review.

## Live path

```mermaid
flowchart LR
    Mic[Microphone] --> Worklet[AudioWorklet PCM]
    Worklet --> Worker[Pitch worker]
    Worker --> Pitchy[Pitchy MPM]
    Pitchy --> Frames[Timestamped pitch frames]
    Frames --> UI[Live feedback]
    Frames --> Score[Scoring engine]
```

Audio capture uses Web Audio and AudioWorklet. PCM sample indices and epochs represent timing and discontinuities. Pitchy implements McLeod pitch detection; the vendored version uses a Khorus radix-2 FFT adapter. Short-interval RMS is measured independently for experimental attack evidence. Confidence and signal quality are not pitch accuracy.

## Optional final analysis

When SwiftF0 is selected for microphone final analysis, PCM is retained temporarily in memory. Capture ends and microphone tracks are released before inference. The adapter resamples to 16 kHz and runs the ONNX model in contextual blocks. The final score uses the requested detector; an unavailable model is not silently substituted with another engine. A diagnostic compares detector agreement without optimizing the score.

The included model is from SwiftF0, with its MIT license. The model uses a 16 ms output interval; contextual inference has additional delay, which is why the live feedback uses Pitchy. Real browser/WASM and Python parity was tested in an earlier Windows run: 9/9 synthetic conditions agreed, including a shared low-coverage 220 Hz sine case (48/95 outputs). This is parity, not proof of correct human-voice inference. The adapter remains experimental; see [Testing and Benchmarks](Testing-and-Benchmarks).

## Reference and accompanied practice

Reference listening uses a shared Web Audio scheduling origin for notes and optional metronome clicks. The native staff follows this audio clock; rests have no active note. Pause suspends the audio context and stop cancels playback. Reference speed may vary from 25–150% without changing the target pitch. The explicit octave playback option is separate from octave-free scoring.

The synchronized instrumental diagnostic at 100% uses the capture origin. Variable-rate local media uses native playback with pitch preservation; synchronization and physical pitch preservation are not certified. Original songs and simultaneous synthesized melody are practice-only, not scored. Headphone confirmation is required, but cannot establish absence of bleed. The optional voice replay retains a bounded real PCM excerpt in memory; gaps are reported as partial rather than filled or concatenated.

## Known limitations

- Harmonic dominance can induce octave errors even when confidence is high.
- Microphone and speaker latency, room noise and reference bleed require physical calibration.
- A detected signal can be wrong; a missing signal can be ambiguous.
- Pitch and RMS are not sufficient to identify all distinct syllables or attacks.

The safest learning mode is listen-then-repeat with the reference silent during capture. Use headphones for overlapping audio. Do not describe the system as latency-calibrated or human-voice validated until acceptance tests support those claims.

See `src/audio.ts`, `public/capture-worklet.js`, `public/pitch-worker.js`, `public/detector.js`, `public/swift-f0.js`, `src/attacks.ts`, and `src/detector-agreement.ts`.
