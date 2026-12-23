# Getting started

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The vocal-range tab supports free measurement, a three-analysis filter for isolated detections, an unbounded scrolling curve and observed extremes/semitone span. The profile save is explicit and raw audio is not retained by the range contract. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Optional local.1 repertoire discovery

For an already authorized local collection, use the `repertoires-local/` directory or set `KHORUS_LOCAL_PACK_DIR` to its actual private location. Discovery requires the `enabled` marker and accepts only the three filenames described in [Lyrics 5 and Local Validation](Lyrics-5-and-Local-Validation). Keep the server on loopback; deleting the marker stops discovery, not existing IndexedDB installations. The private repertoire files are not required for ordinary practice. The current local.1 build and 192-test suite have been rerun successfully; do not mistake this for a browser qualification.

> **December 7, 2026 update:** Historical documented candidate: 0.6.4+lyrics.5. The 0.6.0 README and older release notes are historical where they describe lyrics or validation. See [Lyrics 5 and Local Validation](Lyrics-5-and-Local-Validation). Dated evidence below retains its original scope.

## Requirements

- Node.js 22 or later and npm for development.
- A modern browser with Web Audio, AudioWorklet and IndexedDB support. Chrome or Edge is a practical starting point; mobile compatibility is not yet certified.
- A microphone for live practice; headphones are recommended when a reference or accompaniment is audible.
- Git for repository development. Python and Playwright are optional for browser tests.

Run the following commands from the directory containing `package.json`, not the PowerShell installation directory.

```powershell
Set-Location 'C:\path\to\Khorus'
if (-not (Test-Path package.json)) { throw 'Wrong project directory' }
npm install # fresh checkout only; see upgrade note below
npm test
npm run typecheck
npm start
```

Open **http://localhost:4173**. The development server binds to `127.0.0.1`; microphone access requires localhost or a secure HTTPS origin. Do not open `index.html` directly through `file://`.

If you have a release archive that contains `dist/`, `node tools/serve.mjs` is sufficient to start the basic build. A fresh Git checkout may not contain `dist/` because it is ignored by Git. Build it first.

## Updating an existing installation

For a known v0.6.4 checkout, do not reapply the v0.6.4 overlay. Inspect `(Get-Content package.json -Raw | ConvertFrom-Json).version`, back up the source and local data, then run the [validation suite](Testing-and-Benchmarks). Avoid unnecessary `npm install` on a working installation: optional packages installed without saving may be pruned. Do not clear browser data to update the code.

## Optional SwiftF0 model runtime

The model is included, but ONNX Runtime Web is not included in the base distribution. From the project root:

```powershell
npm install --no-save --package-lock=false onnxruntime-web@1.22.0
npm run setup:swift
npm run build
npm start
```

Restart the existing development server if necessary. Select SwiftF0 for file analysis or final microphone analysis where supported by the UI. Live feedback still uses Pitchy. The ONNX integration is experimental, and installation alone does not validate inference. See [Testing and Benchmarks](Testing-and-Benchmarks).

## Optional original score viewer

OSMD 2.1.3 displays an original uncompressed MusicXML file without replacing the approved reference. For both optional runtimes on a fresh setup, install them together (npm may prune an extraneous package):

```powershell
npm install --no-save --package-lock=false onnxruntime-web@1.22.0 opensheetmusicdisplay@2.1.3
npm run setup:swift
npm run setup:osmd
npm run build
```

If only OSMD is needed, install only `opensheetmusicdisplay@2.1.3` and run `setup:osmd` and `build`. These are pinned optional packages, not yet a reproducible lockfile-based installation. Restart the server after setup.

## First practice session

Open the library, choose a built-in melody or import a file, select its voice, listen and approve it when accurate. The default range is the whole song (except individual-note mode); choose a shorter range when learning. Start with listening and repeating, or the automatic coach. Read [User Guide](User-Guide) for the distinction between the practice score and mastery.

If port 4173 is in use, see [Troubleshooting](Troubleshooting). Keep the same browser origin if you want to retain existing local profiles and reports.
