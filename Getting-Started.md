# Getting started

## Requirements

- Node.js 22 or later and npm for development.
- A modern browser with Web Audio, AudioWorklet and IndexedDB support. Chrome or Edge is a practical starting point; mobile compatibility is not yet certified.
- A microphone for live practice; headphones are recommended when a reference or accompaniment is audible.
- Git for repository development. Python and Playwright are optional for browser tests.

Run the following commands from the directory containing `package.json`, not the PowerShell installation directory.

```powershell
Set-Location 'C:\path\to\Khorus'
if (-not (Test-Path package.json)) { throw 'Wrong project directory' }
npm install
npm test
npm run typecheck
npm start
```

Open **http://localhost:4173**. The development server binds to `127.0.0.1`; microphone access requires localhost or a secure HTTPS origin. Do not open `index.html` directly through `file://`.

If you have a release archive that contains `dist/`, `node tools/serve.mjs` is sufficient to start the basic build. A fresh Git checkout may not contain `dist/` because it is ignored by Git. Build it first.

## Optional SwiftF0 model runtime

The model is included, but ONNX Runtime Web is not included in the base distribution. From the project root:

```powershell
npm install --no-save --package-lock=false onnxruntime-web@1.22.0
npm run setup:swift
npm run build
npm start
```

Restart the existing development server if necessary. Select SwiftF0 for file analysis or final microphone analysis where supported by the UI. Live feedback still uses Pitchy. The ONNX integration is experimental, and installation alone does not validate inference. See [Testing and Benchmarks](Testing-and-Benchmarks).

## First practice session

Open the library, choose a built-in melody or import a file, select its voice, listen and approve it when accurate. Choose a short note range. Start with listening and repeating, or the automatic coach. Read [User Guide](User-Guide) for the distinction between the practice score and mastery.

If port 4173 is in use, see [Troubleshooting](Troubleshooting). Keep the same browser origin if you want to retain existing local profiles and reports.
