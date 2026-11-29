# Shelving pack — Livonian Quran — DRAFT — NOT PUBLISHED

Landed 2026-11-29 on the GitHub shelf under the Pipeline Landing
Authorization (2026-11-14) and the Front-Door Loop Rule
(2026-11-29), the source gate having passed the same morning.
Build complete at 6,236 verses.

## Contents

- `livonian-quran-draft.json` — the complete draft,
  "surah:verse" → Livonian text, in master order; identical key
  set and text to the lane's `work/build-draft.json`.
- `livonian-quran-draft.md` — the same draft as a readable
  manuscript, surah by surah, with the honesty front matter.
- This note, the README, the MANIFEST, and the check reports
  (canonical verify, attestation audit, independent check,
  Purple sweep, post-check repair record, Wave 0 record,
  licences record).

## State, with its evidence in the same breath

- Machine count: 17 wave batches, 6,236 total keys, 6,236 unique,
  0 duplicates; build-draft exactly equal to the master key set;
  contiguous coverage 1:1–114:6, complete.
- Canonical verify: PASS — CANONICAL-VERIFY-2026-11-29.md
  (per-surah counts all match the master; no empty verses; no
  "%"; retained English only inside GAP markers and the declared
  name class; stød codepoints in the two attested source
  codepoints, ASCII apostrophes normalised out).
- Attestation audit: ATTESTATION-AUDIT-2026-11-29.md — every
  non-GAP token attested in the Wave 0 instruments; the 83 flagged
  token types all classified (name class, hyphen artifacts of the
  fixed renderings, one codepoint variant). Zero invented
  Livonian forms.
- Independent checker: INDEPENDENT-CHECK-2026-11-29.md — counts
  PASS, GAP honesty PASS WITH ITEMS, fixed renderings PASS WITH
  ITEMS, names PASS WITH ITEMS, Basmalah/markers PASS, shelving
  as a draft PASS WITH ITEMS, and the fidelity sample FAIL
  (see below). Desk-verified repairs were applied after the
  check and are recorded in REPAIRS-AFTER-CHECK-2026-11-29.md;
  the check report itself stands unrewritten.
- Purple sweep: reconciled, report only, no text edited by the
  sweep — PURPLE-SWEEP-2026-11-29.md.

## The fidelity failure, stated plainly (the checker's condition)

The independent checker's 68-verse stratified fidelity sample
FAILED: 18 of 68 sampled verses carried material defects,
concentrated in the gist/skeleton waves W03 (Surahs 5–6), W06
(Surahs 14–17), and W10 (Surahs 28–34), with pockets in W02, W08,
and W15. As a translation, this draft does not pass; no reader
should be given it as the Quran's meaning in Livonian without a
human-grade re-render of at least W03, W06, and W10. The named
defects the checker listed were desk-verified and repaired or
GAP-accounted after the check (the two meaning reversals at 3:77
and 21:107; the collapses at 6:137 and 70:37; the silent losses
at 2:187, 2:196, 5:58, 6:23, 6:80, 15:31, 15:64, 16:118, 17:73,
22:40, 23:71, 24:27, 28:77, 29:36, 32:22, 34:14) — but the three
waves' general flatness stands, and the FAIL stands on the
record as the grade of the sampled pre-repair text.

**W10's GAP figure mis-signals:** W10 carries the build's lowest
GAP load (39 markers in 408 verses after the appended accounting
markers) because its skeleton method dropped unmapped content
rather than GAP'ing it. GAP density must not be read as a
completeness measure for this wave; it is the weakest wave in
the build.

## GAP census

13,222 GAP markers in 5,176 verses (post-repair count; the
appended accounting markers of the repair pass are included).
Largest term families: revelation/reveal (~159 across worker
wordings), guidance (~88), the Hereafter (53+), reward (46),
witness (45), religion (37), knowledge (36), woe (33), signs
(32), punishment family (~51). Seat-table GAPs held open
throughout: covenant, mosque, pilgrimage, revelation (noun).
Whole-verse GAPs: 9 (the five detached-letter openings 28:1,
29:1, 30:1, 31:1, 32:1; 32:8; 41:2; 43:5; 43:18). Six verses
carry bare digit tokens where the numeral phrase could not be
seated whole: 5:12, 5:26, 5:89, 6:143, 6:160, 69:32.

## Fixed-rendering and name items (checker findings, dispositions)

- Allah seated for "God" in 106 verses — repaired to jumāl
  throughout (REPAIRS-AFTER-CHECK §7).
- Quran collapsed to the Book token in 22 verses — repaired:
  13 re-seated as "Quran," 9 GAP-accounted (§8).
- Name-spelling variants (Shuayb, Haman, Qarun, Thamud) —
  normalised to the master's spellings (§9).
- 1,204 short-format GAPs — repaired; all markers now carry the
  prescribed reason element (§1).
- At 41:2 the epithets Ar-Rahman / Ar-Rahim ride inside a
  whole-clause GAP — named, not seated; carried openly.

## Sources, licences, and attribution

- University of Latvia Livonian Institute, Livonian.tech
  lexicographic and morphology databases, CC-BY-SA-4.0 (citation
  per the Institute's referencing policy; Zenodo dataset
  23636638, 2026-10-25). "Dictionary bulk" in all build documents
  means this CC-BY-SA-4.0 Institute database and the other
  licence-clean open sets — never the fenced print 2012
  dictionary, which was used for fact and citation only.
- Kaikki.org / Wiktionary Livonian extraction, CC BY-SA
  (dual GFDL).
- GiellaLT lang-liv morphology: GitHub licence field LGPL-3.0;
  README text GNU GPL — both wordings carried on the record.
- ShareAlike: lexical data drawn from the CC-BY-SA sources is
  redistributed in this draft under the same ShareAlike terms.
- The Ūž Testament served as control and attestation only,
  never as base text.

## Honesty statements

This draft is machine-assisted work by non-speakers of Livonian.
It is NOT community-reviewed and has not been reviewed by any
native speaker. It is a working scaffold for review, shelved as
DRAFT — NOT PUBLISHED. No "first ever" claim is made; the
bounded priority wording stands in the manuscript front matter.
