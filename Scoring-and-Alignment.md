# Scoring and alignment

## Pitch error

For positive frequencies, the signed pitch difference in cents is:

```text
raw = 1200 * log2(sungHz / targetHz)
error = raw - 1200 * floor((raw + 600) / 1200)  // octave-free mode
```

An octave is 1,200 cents and a semitone is 100 cents. With octave-free scoring, 220 Hz and 880 Hz both match 440 Hz. A different pitch class does not match merely because the singer transposed the entire melody. Strict octave mode uses the raw error.

No hidden key fitting, automatic transposition or detector selection based on the resulting score is permitted. A reference explicitly modified by the user is a different exercise, not a correction to the measured voice.

## Default note acceptance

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

A single held note may match four expected pitch windows in synchronized scoring, but it is not evidence of four articulations. v0.6 introduced a separate experimental rhythmic diagnostic (default ±80 ms) based on independent onset evidence and a declared temporal offset. That offset affects rhythm only, not pitch. It is not a full phonetic/articulation assessment. More reliable attacks and physical timing calibration remain future work.

## Accompanied practice and listening

The original song, simultaneous synthesized guide and variable-rate instrumental playback are not eligible for a singing score. The synchronized 100% instrumental mode can display an experimental diagnostic but is not saved to normal score history. Playback bleed and latency have not been validated. Listening loops, speed increments and metronome in v0.6.4 do not open capture or change scoring parameters. No new scoring rules or thresholds were introduced in v0.6.4.

## Reproducibility

Use the same reference hash, detector version, scoring parameters and alignment conditions when comparing reports. Private replay exports contain frames, assignments, reference and configuration; `node tools/replay.mjs <file>` recalculates the score. A matching replay demonstrates computational reproducibility, not the correctness of the input frequencies or intervals.

## Référence propriétaire — snapshot du 7 décembre 2026

Normative scoring convention, distinct from user interface.

### Erreur d'intonation

Pour une fréquence positive finie f et une cible t positive finie : `raw = 1200 * log2(f/t)`. Octaves libres : `e = raw - 1200 * floor((raw+600)/1200)` (intervalle [-600,600), convention +600 ramené à -600). Octaves strictes : `e=raw`. Une fréquence nulle/invalide donne null, jamais zéro. Ne jamais arrondir f à un MIDI avant cette opération. L'octave neutralisée est une équivalence de pitch class, pas une transposition estimée de toute la mélodie. À proximité de ±600, ne pas interpréter le signe comme une direction de correction fiable.

```ts
export function pitchErrorCents(f: number, t: number, octaveFree = true): number | null {
  if (![f, t].every(x => Number.isFinite(x) && x > 0)) return null;
  const raw = 1200 * (Math.log2(f) - Math.log2(t));
  if (!octaveFree) return raw;
  const wrapped = raw - 1200 * Math.floor((raw + 600) / 1200);
  return Math.abs(Math.abs(wrapped) - 600) <= 1e-6 ? -600 : wrapped;
}
```

Utiliser le résultat non arrondi pour la décision ; tolérance numérique 1e-6 cent pour les frontières. Référence A4 440 par défaut. Aucune estimation de tonalité utilisée pour améliorer le score. Une transposition explicite crée une référence différente avant la séance.

Source du dépôt : `docs/07-SCORING-SPEC.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
