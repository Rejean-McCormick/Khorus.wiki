# Testing and benchmarks

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The 192 Node tests and fixture smoke reported on 8 December apply to 0.6.4+lyrics.5.local.1, not to the range.1 snapshot. The 179/179 and 189/189 results are likewise historical. Range.1 needs its own evidence; human-voice accuracy, browser acceptance and real private packs remain unqualified unless separately demonstrated. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## 2026-12-08 — local.1 snapshot rerun

`npm test` rebuilt the project and passed **192/192** Node tests, `npm run typecheck` passed, and `python tools/local-packs-server-smoke.py` passed the allowlist, no-store, cross-origin and marker checks using fixtures. These commands ran in an isolated Linux copy; no real private repertoire, human singing or browser smoke was exercised. The Windows results below refer to their original revisions.

## Verified v0.6.4 baseline — December 7, 2026

The supplied Windows validation log confirms the following results for `0.6.4`:

| Verification | Result |
|---|---|
| Node suite (clean build first) | 179/179 passed; zero failed, skipped or cancelled |
| TypeScript `tsc --noEmit` | PASS |
| `test-server-smoke.py` | Isolated ports, bounded/idempotent shutdown |
| `listen-browser-smoke.py` | Entire song, highlight past 24 notes, stop clears highlight |
| `listen-transport-browser-smoke.py` | Click, pause/resume/stop, repeat speed progression, independent singing speed, track role/offset protection |
| `practice-memory-browser-smoke.py` | Backing and preference persistence, consent reset, deletion |
| `practice-browser-smoke.py` | Direct and accompanied singing at 75%, replay, countdown cancellation, no inflated history |
| `karaoke-browser-smoke.py` | Headphone check, rhythm diagnostic, temporary replay, no persisted karaoke score |
| `repertoire-browser-smoke.py` | Independent install, local approval, targeted removal preserving unrelated data |
| `library-browser-smoke.py` | Migration, revisions, reload persistence and concurrent connection conflict |
| Server startup | PASS, localhost:4173 |

All eight integration scripts completed successfully. This supersedes the pending Windows smoke-test status in the original v0.6.4 release note, for these scripts only. The earlier delivery environment had blocked local Chromium navigation; the actual Windows log supplies the missing evidence. These are automated scenarios, not a physical adult/child voice evaluation, security certification or blanket browser/device compatibility guarantee.

## Historical v0.5.0 results

A Windows developer run on December 6, 2026, using Node.js 22.11.0, successfully installed the base dependency, rebuilt the app, passed **138/138 Node tests**, and completed `npm run typecheck` and `npm run bench`. No tests were skipped or failed in that run. The npm audit reported zero known vulnerabilities for the dependency sets at the time; this is not a security certification.

The synthetic Pitchy benchmark used 2-second clean sine waves at 44.1 and 48 kHz, six frequencies per sample rate (82.4069–880 Hz), 120 frames per condition. All 1,440 frames were voiced. The maximum absolute error across conditions was approximately **0.00556 cents**, and the real-time computation factor ranged from about **0.0416 to 0.0571** on the test machine. That corresponds to processing the clean signals in roughly 4.2–5.7% of their duration, excluding browser, hardware and I/O latency. It does not establish performance on human voices.

The same Windows log confirms ONNX Runtime Web 1.22.0 was installed, copied and the application rebuilt. Subsequent startup failed because port 4173 was occupied. There is no evidence of a successful real ONNX inference or browser session in that historical log. A later Windows validation established synthetic SwiftF0 Python/WASM parity for 9/9 conditions, including a shared 220 Hz sine low-coverage case (48/95). Four harmonic conditions agreed on 95/95 outputs each. These results do not establish ground-truth vocal accuracy; repeat the model-specific checks when the runtime/model changes.

## Commands

```powershell
npm install # fresh checkout only
npm test
npm run typecheck
npm run bench
```

`npm test` rebuilds before running the Node suite, avoiding stale-build test passes. `npm run bench` uses the existing build.

## Browser acceptance

Install Playwright if needed, then run the complete Windows baseline below. The current server helper uses isolated/dynamic test ports and bounded cleanup. Stop the development server first when validating an upgrade. Do not reinstall optional npm packages unnecessarily.

```powershell
python -m pip install playwright
python -m playwright install chromium
```

```powershell
& {
    $ErrorActionPreference = 'Stop'
    # Run from the source repository root.
    npm test
    if ($LASTEXITCODE -ne 0) { throw 'Unit tests failed' }
    npm run typecheck
    if ($LASTEXITCODE -ne 0) { throw 'Typecheck failed' }
    $tests = @(
        'test-server-smoke.py'
        'listen-browser-smoke.py'
        'listen-transport-browser-smoke.py'
        'practice-memory-browser-smoke.py'
        'practice-browser-smoke.py'
        'karaoke-browser-smoke.py'
        'repertoire-browser-smoke.py'
        'library-browser-smoke.py'
    )
    foreach ($test in $tests) {
        python -u "tools/$test"
        if ($LASTEXITCODE -ne 0) { throw "Failed: $test" }
    }
}
```

Additional focused checks (as applicable; install optional runtime before OSMD):

```powershell
python tools/browser-smoke.py
python tools/osmd-browser-smoke.py
```

For the optional real SwiftF0 smoke and Python parity test, install the JavaScript runtime using [Getting Started](Getting-Started), then:

```powershell
python -m pip install numpy onnxruntime
python tools/swift-browser-smoke.py
```

The basic browser smoke test uses a generated simulated microphone signal. The library smoke tests migration and persistence, editing, package transfer and stale revision rejection. The Swift smoke invokes the actual model and compares with Python when optional packages are installed. `tools/swift-browser-diagnostic.py` provides further synthetic diagnostics. The general browser, OSMD and Swift scripts were not part of the final eight-script v0.6.4 Windows run. None replaces physical microphone testing.

## Remaining validation gates

Test actual adult and child singing on an annotated, consented corpus; measure fundamental errors, voiced/unvoiced precision and recall, octave errors, latency and alignment accuracy. Cover vibrato, noise, dominant harmonics, repeated syllables, variable tempo, missing notes, playback bleed and permission cancellation. Compare Pitchy, SwiftF0, CREPE and pYIN; Praat can provide a useful independent comparison but is not ground truth by itself.

The optional `tools/voice-benchmark.py` uses Python with NumPy and praat-parselmouth; FFmpeg is needed for local MP3 inputs. Keep private recordings and results outside Git. See `docs/validation/` for repository evidence and `docs/13-TESTING-BENCHMARKS.md` for design targets.

## Référence propriétaire — snapshot du 7 décembre 2026

Release-reported validation only.

### Validation

- `npm test` : 189/189.
- `npm run typecheck` : PASS.
- `python -m py_compile tools/lyrics-browser-smoke.py` : PASS.
- `python -u tools/lyrics-browser-smoke.py` : tentative bloquée par `ERR_BLOCKED_BY_ADMINISTRATOR` sur localhost ; à exécuter sur Windows. Ce test vérifie notamment la migration exacte, le refus d'un mauvais nombre de syllabes, la persistance de la saisie et la synchronisation déjà existante.
- La prosodie et les transcriptions simplifiées doivent encore être vérifiées en chantant. La version Bouchor est une version historique identifiée, pas une promesse de correspondre à la traduction familière de chaque utilisateur. Le répertoire catholique et les imports sans paroles restent à compléter séparément. Aucune validation acoustique nouvelle.

Source du dépôt : `docs/32-RELEASE-v0.6.4-lyrics.5.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, issus du rapport historique et distincts des vérifications V10).
