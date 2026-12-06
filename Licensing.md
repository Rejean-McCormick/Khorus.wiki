# Licensing and third-party software

**Khorus's own final license has not yet been selected.** Public source availability does not by itself grant permission to copy, modify or redistribute a project. Do not label Khorus as MIT, GPL or another license until the repository owner has made that decision and supplied an appropriate license file.

Current shipped or optional components:

| Component | Use | License / notice |
|---|---|---|
| [Pitchy](https://github.com/ianprime0509/pitchy) | Vendored live pitch detector | 0BSD; preserve the included notice |
| [SwiftF0](https://github.com/lars76/swift-f0) | Included ONNX model | MIT; preserve model license and provenance |
| TypeScript 5.8.3 | Build-time development tool | Apache-2.0; not redistributed in base release |
| ONNX Runtime Web | Optional runtime installed separately | Review installed distribution notices |
| Praat / praat-parselmouth | Optional independent benchmark | Review the installed versions and licenses before redistribution |

The local FFT adapter is a Khorus implementation, not the upstream FFT.js package. Other repositories studied during architecture research are not necessarily dependencies of the shipped application. In particular, OpenVox, UltraStar and Audiveris have copyleft implications that require component-specific review before integration. See `THIRD-PARTY-NOTICES.md` and `docs/15-THIRD-PARTY.md`.

The catalog uses educational melody transcriptions. A public-domain tune does not imply that a modern arrangement, recording or lyrics are free to redistribute. Track rights and provenance for each asset. Imported `.khorus` packages mark rights as unknown; a hash is not proof of permission.
