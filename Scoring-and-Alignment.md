# Scoring and alignment

## Pitch error

For positive frequencies, the signed pitch difference in cents is:

```text
raw = 1200 * log2(sungHz / targetHz)
error = raw - 1200 * round(raw / 1200)  // octave-free mode
```

An octave is 1,200 cents and a semitone is 100 cents. With octave-free scoring, 220 Hz and 880 Hz both match 440 Hz. A different pitch class does not match merely because the singer transposed the entire melody. Strict octave mode uses the raw error.

No hidden key fitting, automatic transposition or detector selection based on the resulting score is permitted. A reference explicitly modified by the user is a different exercise, not a correction to the measured voice.

## Default note acceptance (v0.5.0)

The following are defaults in `src/scoring.ts`, not universal singing standards:

| Parameter | Default |
|---|---:|
| Pitch tolerance | ±50 cents |
| Minimum observed coverage | 80% |
| Minimum voiced coverage | 60% |
| Minimum in-tolerance proportion of voiced time | 70% |
| Minimum valid voiced frames | 3 |
| Minimum valid voiced time | 40 ms |
| Edge guard | Smaller of 40 ms and 15% of note interval per edge |

The engine weights frames by their actual non-overlapping temporal support inside the note window. Invalid frames do not contribute observed coverage. A note must satisfy coverage, frame-count and duration requirements, and its weighted median absolute pitch error and in-tolerance ratio must pass the configured threshold. A brief crossing of the target is insufficient. Median absolute error prevents positive and negative errors from canceling each other out.

Status labels are derived from fixed 25/50/100-cent boundaries: very correct, close, imprecise, or wrong, plus missed, uncertain and unattempted. The configured acceptance flag can differ from the status label; the API currently allows tolerances up to 100 cents, which can accept a full semitone at the boundary. Use 50 cents or stricter for comparable accuracy measurements.

The percentage is accepted note occurrences divided by all expected occurrences in the selected passage, including missed, uncertain and unattempted occurrences. It is not a duration-weighted karaoke score. Stability is derived from the dispersion of raw log-frequency values, so octave jumps are not hidden by wrapping.

## Alignment modes

- **Synchronized:** direct timing windows. Pitch accuracy does not establish distinct note attacks or rhythm.
- **Coach:** a state machine requires a continuous accepted hold and an observed release before the next repeated attempt.
- **Free singing:** experimental segmentation and constrained monotone assignment, using temporal costs rather than target pitch to choose matches. Phrase anchors permit local tempo estimates. Ambiguous matches stay uncertain. Manual intervals can be reviewed and corrected after listening.

A single held note may match four expected pitch windows in synchronized scoring, but it is not evidence of four articulations. Full rhythmic scoring and phonetic attack detection remain future work.

## Reproducibility

Use the same reference hash, detector version, scoring parameters and alignment conditions when comparing reports. Private replay exports contain frames, assignments, reference and configuration; `node tools/replay.mjs <file>` recalculates the score. A matching replay demonstrates computational reproducibility, not the correctness of the input frequencies or intervals.
