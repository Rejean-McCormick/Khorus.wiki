# Privacy and storage

Khorus is designed to work locally, without a cloud account or mandatory remote processing. The v0.5 application stores library data, profiles, reports and coach summaries in browser IndexedDB. The base build does not require an external npm runtime dependency after it is compiled.

## Storage and migration

The native IndexedDB repository validates and migrates the legacy localStorage data, with revision checks intended to prevent silent stale writes between tabs. Node tests cover migration logic and conflicts; browser acceptance tests remain necessary. Export a backup before upgrading. Do not assume every browser, storage quota or recovery scenario is handled.

Browser storage is scoped to origin: `http://localhost:4173` is different from `http://127.0.0.1:4173` or `http://localhost:4176`. Changing origin, clearing site data, using private browsing, or uninstalling a browser may make data unavailable. Keep regular backups.

## Voice data

Microphone PCM for optional final neural analysis is temporary and held in memory. Raw microphone audio is not persistently stored by default in v0.5. The user may import audio files and export private replay measurements explicitly. Pitch contours, note boundaries and timing data can themselves contain sensitive personal information. Do not put them in public repositories or issue attachments.

Use profile/report deletion and JSON export/restore. Restoring a backup can replace data after explicit confirmation. Review backup content before sharing.

## Children and public distribution

Use parental supervision for child profiles and microphone access. No medical or developmental inference should be made from pitch scores. A full privacy, child-safety, dependency and application security review is required before public distribution. Local-first design is not a substitute for that review.
