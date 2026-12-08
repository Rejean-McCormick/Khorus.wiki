# Troubleshooting

## npm EPERM or missing package.json

The terminal is probably in the wrong directory. Run `Get-Location` and `Test-Path package.json`. Change to the actual Khorus project directory and retry. Do not use Administrator privileges merely to write a lockfile into Program Files.

## EADDRINUSE on port 4173

Another process is already listening on that port. First inspect it:

```powershell
Get-NetTCPConnection -LocalPort 4173 -State Listen |
    ForEach-Object { Get-Process -Id $_.OwningProcess }
```

If it is an earlier Khorus server, stop that server with Ctrl+C in its terminal and restart from the current repository. Do not terminate unfamiliar processes. Alternatively:

```powershell
$env:PORT = '4176'
npm start
```

Open http://localhost:4176. Remember that different ports have separate browser storage. In a new PowerShell session the default port is 4173 unless overridden.

## Microphone unavailable

Use localhost or HTTPS, grant the browser microphone permission, check the OS input settings and select a working microphone. Avoid Bluetooth latency for precision testing. Try Audio Lab before attempting a scored exercise. Mobile access over plain HTTP on a LAN is not supported by the development server and may not permit microphone access.

## SwiftF0 unavailable

Run the optional runtime setup and rebuild. Confirm `dist/vendor/ort/ort.wasm.min.mjs` and `dist/models/swift-f0.onnx` exist. Restart the correct server. Run the actual Swift browser smoke test before assuming inference works. The basic build can still use Pitchy explicitly.

## Overlay says the base version is incompatible

Check the current version in the project directory:

```powershell
(Get-Content package.json -Raw | ConvertFrom-Json).version
```

The inspected checkout declares `0.6.4+lyrics.5.local.1`, not the historical `0.6.4` overlay target. Do not reapply an old overlay merely because the numeric prefix matches. Compare the complete version and base hashes; run `npm test` and `npm run typecheck` before accepting a different overlay. A genuinely different base or a failed test requires investigation, not bypassing the version check. Back up source before applying future overlays; the plain 0.6.4 overlay does not automatically roll back.

## Backing track missing or offset rejected

Check the song revision and backing role, then use **Retrouver la piste**. A change to the first selected note invalidates the old offset; confirm the new original-file time before reusing it. Backing files and preferences are not restored by a JSON backup. Use the original audio file when necessary.

## No highlight or unexpected speed

Open the native pitch staff (not the optional OSMD score) and click **Écouter**. During rests or after stop no note is highlighted. OSMD cursor synchronization is not implemented. Loop increments affect reference listening only; singing speed is unchanged. Stop a paused reference before restarting if needed.

## Unexpected scores

Check the reference voice, notes, tempo, passage boundaries, alignment mode, octave setting and tolerance. Listen to the reference and inspect coverage and uncertainty. In synchronized mode, repeated pitch windows do not prove articulation; free singing can misalign notes. Do not transpose the measured voice to increase the score.

## Missing local history or old UI

Check hostname and port, use the same browser profile, and check whether site data was cleared. Export backups before migrations or clearing the service worker cache. If an old app is still served, stop the old server, rebuild and reload. Offline/update behavior is not fully validated yet. A JSON export does not contain the auxiliary audio/preferences database; do not clear site storage as a routine cache fix. See [Privacy and Storage](Privacy-and-Storage).

## Private local repertoire discovery and stable origin

The root launcher fixes `PORT=4173` and refuses an occupied port instead of opening an unrelated server. It builds only when `dist/index.html` is absent; after a source update, explicitly rebuild with `npm run build` before reopening the app. Node.js 22 or later is required by `package.json`.

The server binds `127.0.0.1`, and its local-pack endpoint requires a local host and same-origin request. The optional `KHORUS_LOCAL_PACK_DIR` selects a local directory; the default is `repertoires-local`. Discovery requires an `enabled` marker and accepts only explicitly named pack files under the 5,000,000-byte limit. If discovery returns nothing, inspect these conditions without copying private repertoire contents into `public/` or publishing them. Test readiness mode disables default local-pack discovery. Use a stable browser origin to preserve access to existing IndexedDB data.

Source: `Launch-Khorus.cmd`, `tools/serve.mjs`, `tools/build.mjs`, `package.json`. No local personal repertoire was opened or copied.
