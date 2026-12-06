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

## Unexpected scores

Check the reference voice, notes, tempo, passage boundaries, alignment mode, octave setting and tolerance. Listen to the reference and inspect coverage and uncertainty. In synchronized mode, repeated pitch windows do not prove articulation; free singing can misalign notes. Do not transpose the measured voice to increase the score.

## Missing local history or old UI

Check hostname and port, use the same browser profile, and check whether site data was cleared. Export backups before migrations or clearing the service worker cache. If an old app is still served, stop the old server, rebuild and reload. Offline/update behavior is not fully validated yet.
