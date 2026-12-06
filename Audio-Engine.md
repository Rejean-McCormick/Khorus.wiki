# Audio engine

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

The included model is from SwiftF0, with its MIT license. The model uses a 16 ms output interval; contextual inference has additional delay, which is why the live feedback uses Pitchy. The true model adapter is still experimental until browser inference and parity tests pass.

## Known limitations

- Harmonic dominance can induce octave errors even when confidence is high.
- Microphone and speaker latency, room noise and reference bleed require physical calibration.
- A detected signal can be wrong; a missing signal can be ambiguous.
- Pitch and RMS are not sufficient to identify all distinct syllables or attacks.

The safest learning mode is listen-then-repeat with the reference silent during capture. Use headphones for overlapping audio. Do not describe the system as latency-calibrated or human-voice validated until acceptance tests support those claims.

See `src/audio.ts`, `public/capture-worklet.js`, `public/pitch-worker.js`, `public/detector.js`, `public/swift-f0.js`, `src/attacks.ts`, and `src/detector-agreement.ts`.
