# User guide

<!-- koa-wiki-source-review-20261223:topic -->
> **23 December 2026 source update.** The vocal-range tab supports free measurement, a three-analysis filter for isolated detections, an unbounded scrolling curve and observed extremes/semitone span. The profile save is explicit and raw audio is not retained by the range contract. [Source review — 23 December 2026](Etat-du-snapshot-2026-12-23).


## Local Catholic collection (local.1)

An explicitly enabled local server collection can populate missing Catholic repertoires on startup. It does not replace a previously installed or edited pack. The last selected Catholic song is remembered when still available; otherwise startup prefers a song with lyrics, then the first available Catholic song, then the ordinary fallback. Manual installation and removal remain separate. See [Lyrics 5 and Local Validation](Lyrics-5-and-Local-Validation) for the exact discovery contract.

## Lyrics workflow — 0.6.4+lyrics.5

In the built-in catalog, the **Paroles** panel now supports local entry where a text is not distributed. Choose **Saisir les paroles**, enter one space-separated element per note occurrence (`↳` for a melisma; `·` for an untexted note), then save and confirm. Vive le vent requires 25 elements. A failed IndexedDB transaction must not apply the change. This operation edits only the lyrics; the reference melody, its approval, accompaniment and practice history are unchanged. The three former invented replacements are no longer displayed. See [Lyrics 5 and Local Validation](Lyrics-5-and-Local-Validation).

**Snapshot references:** `docs/32-RELEASE-v0.6.4-lyrics.5.md`, `src/catalog-lyrics.ts`, `src/lyrics-view.ts`.


The interface is currently French. English names below describe the feature; French labels are given where useful.

## Library (Bibliothèque)

Search the six built-in educational melodies or import a file. The catalog includes simplified excerpts or versions of Jingle Bells (Vive le vent), Silent Night, Frère Jacques, Au clair de la lune, Twinkle, Twinkle, Little Star (Ah ! vous dirai-je, maman), and Ode to Joy. These are not guaranteed note-for-note transcriptions of particular recordings.

Choose the intended melody voice, listen to it and approve it locally. Do not approve an import merely because it opens successfully. The melody itself must be correct. Imported or edited revisions are not automatically approved.

In **Extensions de répertoire**, select a `.khoruspack` with **Installer une extension**. The imported repertoire stays separate from the built-in catalog. Approve individual melodies after listening; remove the extension when no longer needed. Removing an extension is not a global reset. The optional Catholic pack v0.1.0 contains four chants, three of which are short incipits rather than full songs.

## Practice modes

| Mode | How it works | What the result means |
|---|---|---|
| Listen and repeat | Hear a reference, then sing after the cue | Pitch within the expected time windows |
| Note by note | Hold the target within tolerance for 300 ms; up to 15 seconds per attempt | Sustained target achievement, not a full-song result |
| Automatic coach | Select 1–100 notes, retry or skip, advance after success | First-attempt accuracy and eventual mastery, separately |
| Synchronized file analysis | Select a passage, speed and file boundaries | Pitch against the specified timeline; insufficient recordings may be partial |
| Free singing / MP3 | Segment and align a selected excerpt | Experimental, review intervals before interpreting scores |
| Accompanied practice | Instrumental, original recording or synthesized melody during singing | Original/synthesized and variable-rate backing: no score; 100% instrumental: experimental diagnostic, excluded from normal history |
| Audio Lab | Inspect live pitch and confidence | No singing score |

The automatic coach requires an observed vocal release between repeated targets; one continuous note must not unlock an entire sequence. The fixed time window pitch score is different: it can correctly identify the pitch in each window without proving distinct articulations. Attack evidence is reported separately and is experimental.

## Listen and practice setup

The default range is note 1 through the last note (except individual-note mode). Adjust A and B as needed. The speed slider covers 25–150%; pitch is unchanged. Choose reference preview before every attempt, first attempt only, first note only or no preview, plus a 0/1/3/5-second countdown. Use the **Écouter** button for highlighted notes, pause/resume, finite loops and metronome; see [Practice Transport](Practice-Transport) for exact controls and limits. The optional OSMD original score view is display-only.

Use **Mémoriser mes réglages** to explicitly save the supported singer preferences and **Restaurer mes réglages** to restore them. Saved settings do not grant microphone, replay or headphone consent. Choose **Réécouter ma voix après la séance** for temporary microphone playback; the recorded excerpt can contain audible backing and may be incomplete.

## Free singing and manual correction

1. Select the exact portion of the melody you sang and its recording boundaries.
2. Run the experimental analysis and listen to the recording.
3. Review the assigned intervals. Enter manual rows using the displayed note number, start time and end time in seconds relative to the selected excerpt (for example `1 0.10 0.55`).
4. If necessary add phrase anchors, such as `7 4.25`, to estimate local tempo independently across phrases.
5. Confirm the intervals based on articulation and timing, not the pitch score. Do not move a boundary simply to turn a wrong note into a correct one.

Only compatible, complete manually confirmed free-singing reports should be compared. A missing or ambiguous interval is not proof of a wrong pitch or a correct pitch.

## Editing and progress

Use Modifier to edit the title, initial tempo, note pitches, times, durations or lyrics. Apply individual rows; use undo/redo before saving a new revision. The native staff preview is a simplified pitch display, not full notation engraving. Its practice view highlights the playing note and follows 24-note pages; the optional OSMD viewer does not yet synchronize with it. Reapprove a revised melody after listening. Previous reports remain tied to the previous reference.

Use Progression for local profiles, report history, backups and deletion. Coach mastery is kept separate from song scores. Export private measurements only if you want to reproduce a particular analysis; do not post them publicly.

## Learning with children

Start with comfortable pitches and short passages. Listen first, sing second, and allow octave differences without changing the scoring key. Keep sessions playful and stop if the voice feels uncomfortable. Compare a learner with their own previous attempts using the same reference, mode and settings rather than using a family leaderboard as a measure of ability.
