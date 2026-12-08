# Licensing and third-party software

**Khorus's own final license has not yet been selected.** Public source availability does not by itself grant permission to copy, modify or redistribute a project. Do not label Khorus as MIT, GPL or another license until the repository owner has made that decision and supplied an appropriate license file.

Current shipped or optional components:

| Component | Use | License / notice |
|---|---|---|
| [Pitchy](https://github.com/ianprime0509/pitchy) | Vendored live pitch detector | 0BSD; preserve the included notice |
| [SwiftF0](https://github.com/lars76/swift-f0) | Included ONNX model | MIT; preserve model license and provenance |
| TypeScript 5.8.3 | Build-time development tool | Apache-2.0; not redistributed in base release |
| ONNX Runtime Web 1.22.0 | Optional runtime installed separately | Review installed distribution notices |
| OpenSheetMusicDisplay 2.1.3 | Optional original MusicXML viewer | BSD-3-Clause; preserve bundle/dependency notices; not included in the base ZIP |
| Praat / praat-parselmouth | Optional independent benchmark | Review the installed versions and licenses before redistribution |

The local FFT adapter is a Khorus implementation, not the upstream FFT.js package. Other repositories studied during architecture research are not necessarily dependencies of the shipped application. In particular, OpenVox, UltraStar and Audiveris have copyleft implications that require component-specific review before integration. See `THIRD-PARTY-NOTICES.md` and `docs/15-THIRD-PARTY.md`.

The catalog uses educational melody transcriptions. A public-domain tune does not imply that a modern arrangement, recording or lyrics are free to redistribute. Track rights and provenance for each asset. Imported `.khorus` packages mark rights as unknown. Repertoire extensions carry declared rights and attribution; these declarations are not independently verified. Saved original/instrumental files remain local and must not be bundled for redistribution without permission. A hash is not proof of permission.

## Référence propriétaire — snapshot du 7 décembre 2026

Release-specific correction; not blanket rights clearance.

### Correction

- Les six titres, identifiants, hashes musicaux, hauteurs, durées, tempos et approbations restent inchangés. Les textes traditionnels déjà intégrés restent inchangés.
- Les trois textes inventés livrés en R3/R4 ne sont plus affichés. Les anciennes copies IndexedDB correspondant exactement à un texte R2 ou R3/R4 sont corrigées en lecture ; aucun effacement de base, aucune migration destructrice. Les textes personnels divergents sont conservés.
- **Douce nuit — début** : les deux premières lignes de la version française F13, identifiée comme domaine public par son éditeur. Les 14 occurrences sont associées manuellement à ces syllabes, avec deux mélismes. Source : https://www.chantonseneglise.fr/voir-texte/12267 (Joseph Mohr / Franz Xaver Gruber ; version française F13).
- **Ode à la joie — Beethoven** : début de l'Hymne à l’universelle humanité de Maurice Bouchor (1855–1929), publié dans *L’Œuvre*, 30 janvier 1927, p. 5. Texte historique sur la musique de Beethoven, distinct des autres versions françaises. Les 30 occurrences de la mélodie simplifiée correspondent aux quatre premières lignes. Source : https://fr.wikisource.org/wiki/Hymne_%C3%A0_l%27universelle_humanit%C3%A9 ; notice BnF https://catalogue.bnf.fr/ark:/12148/cb455422822 .
- **Vive le vent — refrain simplifié** : la mélodie est conservée mais les paroles françaises connues de Francis Blanche (mort en 1974) ne sont pas redistribuées. Attribution : https://www2.banq.qc.ca/ressources_en_ligne/bibliographie_quebec/refonte_2020/atvs-1107506399652704640.html ; durée et transition au Canada : https://www.cb-cda.gc.ca/en/unlocatable-owners/general-information-0 . Le panneau indique explicitement l'absence de ce texte, sans substitution inventée ni retour à l'anglais.

Source du dépôt : `docs/32-RELEASE-v0.6.4-lyrics.5.md` (extrait documentaire ; les résultats de test mentionnés sont ceux de la source, non réexécutés pour cette mise à jour).
