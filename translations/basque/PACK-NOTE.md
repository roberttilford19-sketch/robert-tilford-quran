# Shelving pack — Basque (eu) Quran — DRAFT — NOT PUBLISHED

Landed 2026-11-29 on the GitHub shelf under the Pipeline Landing
Authorization (2026-11-14), on Robert Tilford's ruling of
2026-11-29 (~22:05 CST) adopting the desk recommendation served
at the 10:00 p.m. line check the same day: land as DRAFT — NOT
PUBLISHED with the checker's four items and the six open seats
disclosed on this note. Build complete at 6,236 verses. Basque
entered as a Front-Door Loop lane (source gate passed
2026-11-29; gate report in the goal record).

## Contents

- `basque-quran-manuscript.json` — the complete manuscript,
  6,236 verses in master order, 1:1–114:6 (SHA-256
  3fb14c02549632b3a24d302eba85d0be832d5ae949e3289a1758ca2c0046e8fd).
- `basque-quran-manuscript.md` — the same manuscript as a
  readable text, by surah (SHA-256
  3fad38fb63e5f92916a145d80f1e38c72e354ba2a9aee127258f0ef3424286e2).
- This note, the README, MANIFEST.txt, CANONICAL-VERIFY-
  2026-11-29.md, PACK-MANIFEST.json, and the lane record
  (build spec, wave-0 attestation, licences, build log,
  independent checker report).

A note on PACK-MANIFEST.json: it is the pack copy as prepared
before the independent checker ran, and its closing note
("Independent checker not run by this lane; owed before
landing") is stale as of this landing. The checker has since
run and its verdict stands below and in
CHECKER-REPORT-INDEPENDENT-2026-11-29.md; this PACK-NOTE.md
supersedes that line. The pack original in the lane folder is
untouched.

## State, with its evidence in the same breath

- Build: COMPLETE, 6,236 of 6,236 verses, 0 duplicates,
  contiguity exact 1:1–114:6, per-surah counts exact for all
  114 surahs, every batch desk-screened PASS
  (BASQUE-BUILD-LOG-2026-11-29.md, 250 batch files).
- Canonical verify: PASS — merged manuscript keys match the
  Locked English Master key set and order exactly
  (CANONICAL-VERIFY-2026-11-29.md); the independent checker
  sustained the PASS claim line by line.
- Independent checker: PASS WITH ITEMS —
  CHECKER-REPORT-INDEPENDENT-2026-11-29.md. The checker did
  not build this lane; it recounted everything from the files
  (entries, keys, GAP census, pack identity — 0 mismatches
  between the pack manuscript and the merged batches) and
  checked a 36-verse clause-by-clause fidelity sample. The
  four items below stand open; none has been harmonised at
  the desk. None is a meaning reversal and none drops a
  clause.

## GAP census

242 markers in total, held open (machine-counted on the
merged manuscript; the lane count, the pack count and the
independent checker's recount all agree exactly): rasul ×151,
the Last Day ×26, pilgrimage as hajj ×16, alms as zakat ×23,
revelation formula ×24, ritual ablution ×2 (4:43, 5:6). The
census counts markers, not verses — rasul occurs twice at
2:143 and three times at 59:7. One new GAP was taken in the
final run: [GAP: alms as zakat] at 98:5, on the prayer-pairing
pattern (2:43 / 2:110 / 73:20 precedent), disclosed
unharmonised in the batch notes. The GAP law held throughout:
attested forms only, gaps held open, no invented words.

Disclosed seat patterns confirmed in the manuscript by the
checker: the W38C rasul pattern at 24:47–24:56 ([GAP: rasul]
×8 beside the ordinary word, a wider application of the office
seat than the mezulari-only narrative pattern, left
unharmonised as disclosed); 98:5's single zakat GAP; 91:13 and
98:2 rendered mezulari with no rasul GAP on the
narrative/descriptive precedent. Day seats in the final run
were rendered descriptively (Egun hartan and named-day forms),
not as [GAP: the Last Day], and the gradual revelation /
sending-down seats (76:23 precedent; 97:1) likewise
descriptively with no revelation-formula GAP — both disclosed
in the batch notes.

## Checker items carried disclosed (items 1–4, none harmonised)

1. Emphatic/oath filler added in short late verses, not in
   the master — a small recurring expansion pattern: 81:1 adds
   "gertatuko da" ("will happen"); 93:1 expands the oath with
   an added formula ("zin egiten dut egiazki benetan"); 99:1
   adds "egiazki benetan" ("truly indeed"); 112:1 adds
   emphatic material ("Esan zuk … egiaz"); 114:6 paraphrases
   the fragment "From among jinn and among people" into a
   fuller clause; 55:1 adds "da Hura" to the one-word master
   verse "The Compassionate." None reverses meaning, but each
   adds words the master does not carry; under the lane's own
   fidelity law these six seats should be trimmed to the
   master or disclosed as explications in the batch notes —
   they are not currently disclosed as explications.
2. 33:40 — case/agreement oddity: "Jainkoaren Mezulariak
   [GAP: rasul] da" seats the ergative/plural-looking form
   Mezulariak with the singular copula da. Meaning is clear,
   but the form wants a native reviewer's eye.
3. 59:7 — GAP marker used as a case-bearing stem: the three
   rasul GAPs appear as "[GAP: rasul] horri / horrena /
   horrek", Basque case suffixes hung on the demonstrative
   following the bracketed marker. The device is intelligible
   and the count is right, but it is a different GAP typography
   from the standalone/appositive pattern used at e.g. 24:54
   and 63:1; it should be harmonised or explicitly disclosed
   as a pattern.
4. 1:4 — case form: "Epaiketaren Egunaren Jabeari" uses a
   dative-looking form where the master is a nominative title
   ("Master of the Day of Judgment"). Minor; flagged for the
   native review pass alongside item 2.

## Six open seats — all carried open, unharmonised

1. God-word: working choice Jainkoa (also Jaungoikoa);
   Allah not retained. OPEN.
2. Prophet/messenger: profeta for prophet; mezulari for
   messenger in the ordinary and narrative senses; the rasūl
   office distinction held as [GAP: rasul] where the master
   stresses the office. OPEN.
3. Proper-name policy: Bible-tradition forms where attested
   (Faraoi, Moises, Abraham and the glossary set),
   Arabic-form transliteration otherwise, disclosed name by
   name — in the final run: Tamud, Sinai, Kuraix (Quraish),
   Abi Lahab, Jinn. OPEN.
4. "First" wording: no first-ever claim anywhere in the
   lane; catalogue sweep still owed. OPEN.
5. Checker seat: the independent checker's structural part
   is now discharged by CHECKER-REPORT-INDEPENDENT-
   2026-11-29.md (PASS WITH ITEMS, above); native-speaker
   review remains owed and is not replaced by that check.
   OPEN as to native review.
6. Licence seat: Hiztegi Batua / EusWN reliance stays barred
   until an exact non-NC/ND variant is verified; the lane
   was built on the public-domain base alone (see
   LICENCES.md). OPEN.

## Sources, licences, and attribution

- Locked English Master (Robert Tilford), sha256
  c9c0228808f847f38c4a91d964ac1cf720c331da5758f98399931c0411b426ab
  (114 surahs / 6,236 verses) — the checker's hash of the
  lane's master copy matches the hash BUILD-SPEC.md records.
- Attestation base: the public-domain base alone, licences
  verified clean for the relied-upon set at the source gate;
  two licence variants left open and not relied on (see
  LICENCES.md and seat 6 above).

## Honesty statements

This draft is machine-assisted work by non-speakers of
Basque. It is NOT community-reviewed and has not been
reviewed by any native speaker. It is a working scaffold for
review, shelved as DRAFT — NOT PUBLISHED. No "first ever"
claim is made.

Status: DRAFT — NOT PUBLISHED.
