# Song formats

## Local pack transport is not a new format

The local.1 server endpoint returns an array of up to three JSON repertoire strings for the explicit Catholic allowlist. It uses the existing `.khoruspack` parser; it does not introduce a different song schema, merge existing edits or authorize redistribution. See [Lyrics 5 and Local Validation](Lyrics-5-and-Local-Validation).

## Snapshot contract reference

[Contract shapes in the snapshot](Snapshot-Contract-Reference). Portable song manifest, not copyright clearance or musical approval.

**Snapshot references:** `docs/contracts/song-manifest.schema.json`.


Khorus converts musical inputs into a single selected melody and a playback/scoring timeline. Support is deliberately limited to the tested subset of each format in v0.6.4.

| Format | Current support | Important limitations |
|---|---|---|
| MusicXML | Supported subset | Advanced repeats, volta, rational timing and other notation semantics need broader validation |
| MXL | Compressed MusicXML import | Limited semantics; broader real-score/browser testing remains necessary |
| MIDI | Selected monophonic track, PPQ timing and tempo events | Do not treat polyphonic accompaniment as the melody |
| UltraStar TXT | Supported subset, explicit legacy pitch convention | Relative timing is rejected; never select a convention based on which scores better |
| `.khorus` | Prototype melody-only import/export | No audio, artwork or compressed entries in this version |
| `.khoruspack` | Data-only JSON repertoire extension, separately installed | Imported songs require approval; no embedded audio or executable code |
| MP3/WAV | Recording analysis and local accompaniment | Not automatic audio-to-score transcription; accompanied scoring is restricted |
| Original MusicXML (OSMD) | Optional viewer for uncompressed original file | Display only; no synchronized cursor or change to the approved melody |
| ABC, PDF | Planned | Not implemented |

## Portable package

The current `.khorus` prototype is a ZIP with exactly two stored entries:

```text
song.khorus
├── manifest.json
└── melody.json
```

The schema version is 1 and the melody format identifier is `khorus-song-prototype-1`. `melody.json` contains notes, timing, tempo events, lyrics and source metadata. The manifest contains the asset size, MIME type, SHA-256 digest and rights marked unknown. The reader validates size (maximum 10,000,000 bytes), expected filenames, CRC32 and SHA-256, and rejects unsupported archives. Import resets approval to draft. Integrity checks do not establish authorship, copyright permission or musical accuracy.

The full future package with audio assets is a design goal, not a promise of backward compatibility. See `src/song-package.ts` and `docs/04-MUSIC-MODEL.md` for implementation and design context.

## Repertoire extensions

A `.khoruspack` is JSON, not the melody ZIP above. The parser expects `format: "khorus-repertoire"`, `schemaVersion: 1`, a pack `id`, `title`, `version` and `songs`. Each song declares its own ID, title, source, rights, description, notes and tempo events. The parser checks size (5,000,000 text characters), identifiers, duplicate IDs, note/tempo validation and pack limits (200 songs per pack). Imported song identities incorporate a content hash; approval is always reset on import. URLs in attribution are text, not fetched assets. To replace an installed pack, remove it before reimporting; do not silently merge conflicting identities.

The separately distributed Catholic v0.1.0 pack has four melodies (106 notes total): Adeste fideles — Peuple fidèle, O sanctissima, Tantum ergo — ST. THOMAS and Stabat Mater — Mainz. The last three are short incipits. Package integrity is not musical or rights approval; verify before use or redistribution. Backing audio is saved separately on the device, not in either package format.

## Reference quality and revisions

Listen to the reference and select the correct voice before approving. Editing creates a new identity/hash and requires local approval again. Never silently replace the reference used by old reports. Keep song provenance and redistribution rights separate from technical validity.
