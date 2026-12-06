# Song formats

Khorus converts musical inputs into a single selected melody and a playback/scoring timeline. Support is deliberately limited to the tested subset of each format in v0.5.0.

| Format | Current support | Important limitations |
|---|---|---|
| MusicXML | Supported subset | Advanced repeats, volta, rational timing and other notation semantics need broader validation |
| MXL | Compressed MusicXML import | Browser integration still requires acceptance testing |
| MIDI | Selected monophonic track, PPQ timing and tempo events | Do not treat polyphonic accompaniment as the melody |
| UltraStar TXT | Supported subset, explicit legacy pitch convention | Relative timing is rejected; never select a convention based on which scores better |
| `.khorus` | Prototype melody-only import/export | No audio, artwork or compressed entries in this version |
| MP3/WAV | Recording analysis where browser decoding is supported | Not automatic audio-to-score transcription |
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

## Reference quality and revisions

Listen to the reference and select the correct voice before approving. Editing creates a new identity/hash and requires local approval again. Never silently replace the reference used by old reports. Keep song provenance and redistribution rights separate from technical validity.
