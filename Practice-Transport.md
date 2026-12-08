# Practice Transport (v0.6.4)

## Listening controls

In the studio, choose **Note de départ** (A) and **Note de fin** (B). A new song defaults to the entire range, except individual-note mode. **Écouter** plays the selected reference; the native pitch staff and graph highlight the current note using the Web Audio clock. Rests and stop clear the active highlight. The staff has 24 notes per page and follows playback automatically; navigation buttons also allow manual paging.

| Control | Behavior |
|---|---|
| Écouter / Pause / Reprendre | Start, suspend or resume reference listening without advancing the audio clock during pause |
| Arrêter | Cancel the current playback and any remaining repeats |
| Click a native staff note / keyboard activation | Listen from that note through B; later repeats start at A; the selected A–B range stays unchanged |
| Passage précédent / suivant | Navigate the practice passage |
| Space (outside inputs and controls) | Listen or pause/resume |
| Escape | Stop listening |

Under **Options d’écoute de la mélodie**, enable **Répéter le passage** and choose 2, 3, 5, 10 or 20 repetitions. Optionally increase speed by 0, 5, 10 or 15 percentage points each repeat, capped at 150%. For example, 60% with +5 points and three repeats plays at 60%, 65%, 70%. The 300 ms gap between repeats is not scored. This fixed progression is not adaptive coaching. The base singing speed slider remains unchanged. The listening passage is limited to 2,000 notes and 10 minutes at original timing.

Enable **Métronome** for quarter-note pulses following the original tempo map and listening speed. It has no measure accent and shares the reference scheduling origin.

**Scope:** loops, pause, note navigation and metronome apply to explicit reference listening, not automatic preview, karaoke or scored singing capture. No microphone opens from these controls. Loop options are temporary, not saved passage favorites.

## Accompanied singing

Choose **Karaoké avec accompagnement (expérimental)**, then select **Piste instrumentale**, **Chanson originale (avec voix)** or **Mélodie synthétisée**. For a file-based guide, choose a local MP3/WAV and enter the original-file time corresponding to the first selected note. The time stays in original-file seconds even when changing speed. Set backing volume separately and confirm headphones before singing. For a 100% instrumental diagnostic, use a genuinely voice-free, tempo-matched track.

Use **Mémoriser la piste** to save a track explicitly in local storage (60 MB maximum per track). **Retrouver la piste** reloads it; **Supprimer la piste locale** deletes it. Tracks are associated with song revision and role. Switching backing roles retains distinct session files when the first selected note still matches; otherwise reload and confirm a new offset. Saved tracks remain available after reload, but they are not included in JSON backups or portable song packages.

Original songs, synthesized simultaneous guides and variable-rate instrumental accompaniment do not produce a singing score. The 100% instrumental mode may display an experimental pitch/rhythm diagnostic, never normal progression history. The application cannot yet distinguish the singer reliably from playback bleed. Use unaccompanied listen-then-repeat for score comparisons.

## Remaining work

Pause/restart and independent repetitions during singing, performance-driven speed changes, named passage favorites and original-score OSMD highlighting remain proposed upgrades. See [Roadmap](Roadmap).

## Référence propriétaire — snapshot du 7 décembre 2026

Alignment specification; not benchmark results.

### Modes

**Synchronisé** : mapping audio→temps chanson via transport et latence calibrée. Fenêtres de référence bornées par les occurrences ; attaques identifiées séparément pour rythme. Ne pas appliquer un décalage différent pour chaque note afin de la faire correspondre. Pause/seek : nouvelle tentative ou segments explicitement distincts ; une même occurrence rejouée ne compte pas deux fois dans le même rapport.

**Attente** : machine à états `LISTEN → GUARD → WAIT_VOICE → HOLD → FEEDBACK → NEXT/RETRY`. Chaque tentative possède une fenêtre explicite. Déclencher note réussie seulement après tenue (initial 300 ms cumulés dans tolérance, continuité ≥ 150 ms, confiance/couverture suffisantes). Note répétée : attendre relâchement/attaque reconnue, ou signal visuel explicite de nouvelle tentative ; pas d'avancement sur une seule note tenue. Arrêt utilisateur : distinguer non tentées et ratées. Le score du premier essai et la maîtrise après répétition sont distincts.

**Chant libre / MP3** : référence plage choisie avant analyse ; pas de recherche automatique d'une sous-section favorable. Segmentation du signal sur voisement, attaques d'énergie, nouveauté spectrale, silences, changement de pitch (indice secondaire). Deux attaques de même pitch doivent rester possibles ; si indiscernables, incertain. Alignement monotone au niveau des événements par programmation dynamique, bande temporelle autour d'un tempo estimé sur attaques/silences, pas de normalisation globale du pitch. Permettre insertion (note extra), suppression (note manquée), match un-à-un ; une note cible peut couvrir plusieurs segments contigus seulement si fusion justifiée par fragmentation technique, sans chevauchement et avec flag. Un segment long ne devient pas plusieurs notes correctes sauf attaques ou ancrages distincts.

Source du dépôt : `docs/08-ALIGNMENT.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
