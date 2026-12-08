# Contract shapes in the snapshot

**Snapshot / référence : 2026-12-07.** Portable song manifest, not copyright clearance or musical approval.

Static extract of checked-in descriptors, not a validator. Nested constraints, references, composed schemas and native behavior must be checked in the original files.

[Related reference](Song-Formats) · [Home](Home)

## `docs/contracts/song-manifest.schema.json`

SHA-256: `b16ae20feec043eea2d2b5cfc4812341882b1c0abdaad98777618cebcbf8853d`

- `title`: `"Khorus song manifest v1"`
- `$schema`: `"https://json-schema.org/draft/2020-12/schema"`
- `type`: `"object"`
- `additionalProperties`: `false`

| Field | Required at top level | Declared shape / constraints |
|---|---|---|
| `schemaVersion` | yes | const=1 |
| `songId` | yes | type="string"; minLength=1; maxLength=128 |
| `title` | yes | type="string"; minLength=1; maxLength=512 |
| `validation` | yes | enum=["draft","approved"] |
| `artist` | no | type="string"; maxLength=512 |
| `source` | no | type="string"; maxLength=2048 |
| `assets` | yes | type="object"; additionalProperties=false |

Named definitions: `asset`.
