# Canonical verify — Livonian Quran draft — 2026-11-29

Draft: `work/build-draft.json` (6,236 verses), assembled from the
seventeen wave batches W01–W17 after the desk repair pass.

- **Machine count: PASS.** 17 batch files, 6,236 total keys, 6,236
  unique, 0 duplicates; build-draft key set exactly equal to the
  master key set; contiguous coverage 1:1–114:6; per-surah verse
  counts match the master (meta.json) for all 114 surahs, no
  mismatches.
- **No empty verses.** 0 of 6,236.
- **No placeholders.** No "%" anywhere (zakat carries no percentage);
  no TODO/XXX markers; retained English occurs only inside GAP
  markers and in the declared name class (proper names in the
  master's spelling, uninflected, per the build brief).
- **Basmalah handling:** 1:1 is the Basmalah as a numbered verse, as
  in the master; Surah 9 carries no Basmalah (9:1 opens with its own
  GAP'd declaration clause); no surah carries a separate unnumbered
  Basmalah line.
- **Prostration seats:** the fifteen master seats (7:206, 13:15,
  16:50, 17:109, 19:58, 22:18, 22:77, 25:60, 27:26, 32:15, 38:24,
  41:38, 53:62, 84:21, 96:19) carry the ۩ marker in the manuscript
  (manuscript.md only; the JSON text is unmarked, mirroring the
  Tuvan landing format).
- **Codepoints:** the stød apostrophe stands in the two attested
  source codepoints — U+02BC (dictionary-canonical; 9,985
  occurrences) and U+2019 (Kaikki extraction; 3,030 occurrences).
  ASCII apostrophes outside GAP markers were normalised to U+02BC
  in a desk repair pass (W07, W09 batches); the count after repair
  is 0.
- **Attestation:** see ATTESTATION-AUDIT-2026-11-29.md — every
  non-GAP token in the draft checks against paradigms ∪ Kaikki
  forms ∪ citation forms ∪ fixed renderings, with 83 flagged token
  types all classified (name class, fixed-rendering hyphen
  artifacts, one Kaikki imperative in the Wave 0 codepoint-variant
  class). Zero invented Livonian forms found.

Verdict: **PASS**, with the GAP load and digit-token items disclosed
in PACK-NOTE.md (13,195 GAP markers; six verses carrying bare digit
tokens: 5:12, 5:26, 5:89, 6:143, 6:160, 69:32).

## Addendum (2026-11-29, after the independent check)

The independent check and the desk repair pass that followed it
(REPAIRS-AFTER-CHECK-2026-11-29.md) postdate this verify. Post-
repair figures: 13,222 GAP markers in 5,176 verses; 0
short-format GAPs; 0 "Allah" outside GAP markers. The PACK-NOTE
this verify pointed to now exists in the lane and on the shelf.
All other claims above were independently confirmed by the
checker and stand.
