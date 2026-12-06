# Testing and benchmarks

## Verified v0.5.0 results

A Windows developer run on December 6, 2026, using Node.js 22.11.0, successfully installed the base dependency, rebuilt the app, passed **138/138 Node tests**, and completed `npm run typecheck` and `npm run bench`. No tests were skipped or failed in that run. The npm audit reported zero known vulnerabilities for the dependency sets at the time; this is not a security certification.

The synthetic Pitchy benchmark used 2-second clean sine waves at 44.1 and 48 kHz, six frequencies per sample rate (82.4069–880 Hz), 120 frames per condition. All 1,440 frames were voiced. The maximum absolute error across conditions was approximately **0.00556 cents**, and the real-time computation factor ranged from about **0.0416 to 0.0571** on the test machine. That corresponds to processing the clean signals in roughly 4.2–5.7% of their duration, excluding browser, hardware and I/O latency. It does not establish performance on human voices.

The same Windows log confirms ONNX Runtime Web 1.22.0 was installed, copied and the application rebuilt. Subsequent startup failed because port 4173 was occupied. There is no evidence of a successful real ONNX inference or browser session in that log.

## Commands

```powershell
npm install
npm test
npm run typecheck
npm run bench
```

`npm test` rebuilds before running the Node suite, avoiding stale-build test passes. `npm run bench` uses the existing build.

## Browser acceptance

Run these sequentially after building (ports 4174/4175 must be free):

```powershell
python -m pip install playwright
python -m playwright install chromium
python tools/browser-smoke.py
python tools/library-browser-smoke.py
```

For the optional real SwiftF0 smoke and Python parity test, install the JavaScript runtime using [Getting Started](Getting-Started), then:

```powershell
python -m pip install numpy onnxruntime
python tools/swift-browser-smoke.py
```

The first smoke test uses a generated simulated microphone signal. The library smoke tests migration and persistence, editing, package transfer and stale revision rejection. The Swift smoke invokes the actual model and compares with Python when optional packages are installed. None replaces physical microphone testing.

## Remaining validation gates

Test actual adult and child singing on an annotated, consented corpus; measure fundamental errors, voiced/unvoiced precision and recall, octave errors, latency and alignment accuracy. Cover vibrato, noise, dominant harmonics, repeated syllables, variable tempo, missing notes, playback bleed and permission cancellation. Compare Pitchy, SwiftF0, CREPE and pYIN; Praat can provide a useful independent comparison but is not ground truth by itself.

The optional `tools/voice-benchmark.py` uses Python with NumPy and praat-parselmouth; FFmpeg is needed for local MP3 inputs. Keep private recordings and results outside Git. See `docs/validation/` for repository evidence and `docs/13-TESTING-BENCHMARKS.md` for design targets.
