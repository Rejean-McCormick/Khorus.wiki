# User guide

The interface is currently French. English names below describe the feature; French labels are given where useful.

## Library (Bibliothèque)

Search the six built-in educational melodies or import a file. The catalog includes simplified excerpts or versions of Jingle Bells (Vive le vent), Silent Night, Frère Jacques, Au clair de la lune, Twinkle, Twinkle, Little Star (Ah ! vous dirai-je, maman), and Ode to Joy. These are not guaranteed note-for-note transcriptions of particular recordings.

Choose the intended melody voice, listen to it and approve it locally. Do not approve an import merely because it opens successfully. The melody itself must be correct. Imported or edited revisions are not automatically approved.

## Practice modes

| Mode | How it works | What the result means |
|---|---|---|
| Listen and repeat | Hear a reference, then sing after the cue | Pitch within the expected time windows |
| Note by note | Hold the target within tolerance for 300 ms; up to 15 seconds per attempt | Sustained target achievement, not a full-song result |
| Automatic coach | Select 1–100 notes, retry or skip, advance after success | First-attempt accuracy and eventual mastery, separately |
| Synchronized file analysis | Select a passage, speed and file boundaries | Pitch against the specified timeline; insufficient recordings may be partial |
| Free singing / MP3 | Segment and align a selected excerpt | Experimental, review intervals before interpreting scores |
| Audio Lab | Inspect live pitch and confidence | No singing score |

The automatic coach requires an observed vocal release between repeated targets; one continuous note must not unlock an entire sequence. The fixed time window pitch score is different: it can correctly identify the pitch in each window without proving distinct articulations. Attack evidence is reported separately and is experimental.

## Free singing and manual correction

1. Select the exact portion of the melody you sang and its recording boundaries.
2. Run the experimental analysis and listen to the recording.
3. Review the assigned intervals. Enter manual rows using the displayed note number, start time and end time in seconds relative to the selected excerpt (for example `1 0.10 0.55`).
4. If necessary add phrase anchors, such as `7 4.25`, to estimate local tempo independently across phrases.
5. Confirm the intervals based on articulation and timing, not the pitch score. Do not move a boundary simply to turn a wrong note into a correct one.

Only compatible, complete manually confirmed free-singing reports should be compared. A missing or ambiguous interval is not proof of a wrong pitch or a correct pitch.

## Editing and progress

Use Modifier to edit the title, initial tempo, note pitches, times, durations or lyrics. Apply individual rows; use undo/redo before saving a new revision. The staff preview is a simplified pitch display, not full notation engraving. Reapprove a revised melody after listening. Previous reports remain tied to the previous reference.

Use Progression for local profiles, report history, backups and deletion. Coach mastery is kept separate from song scores. Export private measurements only if you want to reproduce a particular analysis; do not post them publicly.

## Learning with children

Start with comfortable pitches and short passages. Listen first, sing second, and allow octave differences without changing the scoring key. Keep sessions playful and stop if the voice feels uncomfortable. Compare a learner with their own previous attempts using the same reference, mode and settings rather than using a family leaderboard as a measure of ability.
