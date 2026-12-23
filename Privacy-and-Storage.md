# Privacy and storage

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The local education reflection CLI writes a separate JSON candidate from observation and adjustment; it does not access recordings, pitch tracks, profiles, scores or lyrics. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Local repertoire endpoint (local.1)

The server reads explicitly enabled, allowlisted local files and returns them only through its loopback endpoint. Responses use `Cache-Control: no-store` and same-origin resource policy; method, Host, Origin and fetch-site guards reject unauthorized request shapes. This is not user authentication or a production access-control boundary. The browser merges missing packs without replacing installed versions. Turning off discovery leaves already installed copies and backups intact. Keep the private pack directory outside shared/public assets; verify rights before exporting any personal content.

## Lyrics migration and personal text

The lyrics.5 release repairs exact matches to older bundled replacement texts at read time. Divergent personal text is retained; this is not a database reset. User-entered lyrics are stored locally and included in user JSON export, so an exported backup may contain text the user is not entitled to redistribute. No automatic lyric download is required.

**Snapshot references:** `docs/32-RELEASE-v0.6.4-lyrics.5.md`, `src/catalog-lyrics.ts`.


Khorus is designed to work locally, without a cloud account or mandatory remote processing. The v0.6.4 application stores library data, installed repertoires, profiles, reports and coach summaries in browser IndexedDB. The base build does not require an external npm runtime dependency after it is compiled.

## Storage and migration

The native IndexedDB repository validates and migrates the legacy localStorage data, with revision checks intended to prevent silent stale writes between tabs. Node tests and the Windows library smoke test cover migration and stale-write conflicts; broader quota, recovery and device testing remain necessary. Export a backup before upgrading. Do not assume every browser, storage quota or recovery scenario is handled.

Browser storage is scoped to origin: `http://localhost:4173` is different from `http://127.0.0.1:4173` or `http://localhost:4176`. Changing origin, clearing site data, using private browsing, or uninstalling a browser may make data unavailable. Keep regular backups.

## Voice data

Microphone PCM for optional final neural analysis is temporary and held in memory. Raw microphone audio is not persistently stored in v0.6.4. Opt-in replay is a temporary real PCM excerpt, may contain backing music, and reports partial/unavailable data when capture is discontinuous. The user may import audio files and export private replay measurements explicitly. Pitch contours, note boundaries and timing data can themselves contain sensitive personal information. Do not put them in public repositories or issue attachments.

Use profile/report deletion and JSON export/restore. Restoring a backup can replace data after explicit confirmation. Review backup content before sharing.

## Saved backing tracks and preferences

Explicitly remembered original/instrumental files are stored as local blobs in the auxiliary `khorus-practice-memory` IndexedDB database, with a 60 MB per-track limit, song revision, role, first selected note and offset. Singer preferences are separately keyed by profile and whitelisted. Microphone, headphone and replay consent are not saved as preferences. Switching roles may retain temporary files in the current session; these are not a cloud cache.

JSON backup/restore includes the main data and installed repertoire/approval metadata, but **does not include remembered backing audio or practice preferences**. Retain original audio separately and record important settings. A confirmed restore or global clear also clears the auxiliary store. Deleting a song/profile removes its relevant tracks/settings; repertoire removal is targeted. Cross-database operations are not atomic: an error can leave auxiliary data cleared before main-data commit. Do not assume a JSON export is a complete audio backup. Use the same browser profile and origin; a code ZIP does not contain IndexedDB data.

## Children and public distribution

Use parental supervision for child profiles and microphone access. No medical or developmental inference should be made from pitch scores. A full privacy, child-safety, dependency and application security review is required before public distribution. Local-first design is not a substitute for that review.
