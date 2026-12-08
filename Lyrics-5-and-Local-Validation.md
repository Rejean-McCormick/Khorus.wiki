# Lyrics 5 and local repertoire validation

## Version and scope

The documented lyrics correction is `0.6.4+lyrics.5`; the supplied package declares `0.6.4+lyrics.5.local.1`. The latter adds local repertoire discovery and startup selection. It is not a new publicly qualified release. Earlier version notes remain historical evidence.

## Lyrics correction and personal text

The six built-in melodies keep their musical identity, timing, pitch, approval and hashes. The lyrics.5 correction removes the three invented replacement texts from R3/R4. Exact legacy bundled text matches are corrected at read time; divergent personal text is retained. The French F13 Silent Night excerpt and Maurice Bouchor's historical Ode to Joy text are identified in the owner release note. The known Francis Blanche French Jingle Bells lyrics are not distributed; no invented substitute is introduced. The owner release note records source and rights references, not a general license determination for new text.

In **Paroles → Saisir les paroles**, supply one space-separated syllable/marker per note occurrence (`↳` for melisma, `·` for no syllable). The simplified Vive le vent refrain requires 25 elements. Confirm the save. Failure of the IndexedDB transaction must leave the previous text unchanged. This changes neither the approved melody nor accompaniment or practice history. Personal lyrics remain in local user backups; review them before sharing.

## Local repertoire discovery (local.1)

The loopback development server reads only three exact filenames from `repertoires-local/` or the explicitly selected `KHORUS_LOCAL_PACK_DIR`. An ordinary file named `enabled` in that directory is required:

- `Khorus-Catholic-v0.1.0.khoruspack`
- `Khorus-Catholic-collecte01-prive.khoruspack`
- `Khorus-Catholic-collecte02-prive.khoruspack`

No recursive scan or arbitrary filename API exists. `GET /__local-catholic-packs` accepts the local Host and same-origin request; disallowed method/origin/site receives 403. The response is no-store and same-origin. Nonregular files, oversized files (5,000,000 bytes per file) or read errors are refused; a missing marker yields an empty list. These checks do not make the development server an authenticated production service.

The client validates the response (at most three strings), parses each repertoire, rejects duplicate or unexpected IDs, and installs only packs not already present. Existing approval and edited lyrics are preserved. The preference `khorus-last-catholic-song-v1` remembers the last Catholic song ID; startup selects a still-present remembered song, otherwise a song with lyrics, otherwise the first Catholic song, otherwise the supplied fallback. The allowed pack IDs are `catholic-collecte01-prive`, `catholic-collecte02-prive` and `catholic`. Removing the marker stops new server discovery, but does not delete installed browser copies. Do not distribute private packs merely because they load locally.

## Evidence and remaining gates

| Revision / scope | Result |
|---|---|
| lyrics.5 owner record | 189 Node tests passed; typecheck and Python smoke compilation passed; actual lyrics browser smoke blocked |
| local.1 snapshot rerun for V10 (2026-12-08, Linux) | 192/192 Node tests, TypeScript check and local-pack server smoke passed |
| Human singing, browser storage and real private collections | Not qualified by the rerun |

The three new local-pack unit scenarios cover preservation of installed edits, rejection without mutation, and startup selection. The server smoke uses fixtures and checks allowlist, no-store, cross-origin refusal and marker disablement. The browser smoke and rights review remain separate.

**Source:** `package.json`, `docs/32-RELEASE-v0.6.4-lyrics.5.md`, `src/local-repertoires.ts`, `tools/serve.mjs`, `tests/local-repertoires.test.mjs`, `tools/local-packs-server-smoke.py`. See [Song Formats](Song-Formats), [Privacy and Storage](Privacy-and-Storage) and [Testing and Benchmarks](Testing-and-Benchmarks).
