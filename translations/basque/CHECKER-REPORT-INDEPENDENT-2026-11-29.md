# Basque (eu) Quran — INDEPENDENT CHECKER REPORT, 2026-11-29

Checker: independent checker (relaunch), did not build this lane.
Scope: work inside ~/workspace/ayah-basque/ only. No git commands
run, nothing landed, published, sent, filed, or copied out.
Status of the lane: DRAFT — NOT PUBLISHED.

## VERDICT: PASS WITH ITEMS

The build, the counts, the GAP census, the canonical verify and
the pack all check out exactly on independent machine recount.
The items below are minor fidelity/grammar seats for repair or
for Robert's / a native reviewer's ruling before any landing;
none is a meaning reversal, none drops a clause, and none
blocks the PASS on structure and census. The six open seats
remain open and are not ruled by this checker.

## 1. Build completeness — CONFIRMED exactly

Independent recount (this checker, from the files, not the log):

- Batch files in work/: **250** (249 batches of 25 entries plus
  the final short batch W84A of 11 entries, 113:1–114:6).
- Total entries: **6,236**. Unique keys: **6,236**. Duplicates: **0**.
- Merged keys in wave order (W1A…W84A) match the Locked English
  Master key set and order **exactly**, 1:1–114:6, no missing,
  no extra, no out-of-order key.
- Master reference used by the lane: `master-verses.json` in the
  lane folder, per BUILD-SPEC.md copied from the Evenki lane.
  This checker's sha256 of that file:
  c9c0228808f847f38c4a91d964ac1cf720c331da5758f98399931c0411b426ab
  — exact match with the hash BUILD-SPEC.md records.
- Per-surah counts: exact for all **114 of 114** surahs against
  the master (independently recomputed; the table in
  CANONICAL-VERIFY-2026-11-29.md is correct line by line).
- No empty verse texts. Token-ratio screen (Basque words vs
  master words, GAP markers counted as one token): **0 verses**
  below the lane's 0.35 floor.

## 2. GAP census — CONFIRMED exactly at 242

Recounted from the merged batches and, separately, from the
pack manuscript; both counts agree with each other and with
the claimed final census:

| Category | Claimed | Recounted |
|---|---|---|
| rasul | 151 | 151 |
| the Last Day | 26 | 26 |
| pilgrimage as hajj | 16 | 16 |
| alms as zakat | 23 | 23 |
| revelation formula | 24 | 24 |
| ritual ablution | 2 | 2 (4:43, 5:6) |
| **Total** | **242** | **242** |

Note on counting: the census counts GAP *markers*, not verses —
e.g. rasul occurs twice at 2:143 and three times at 59:7, and
the marker total of 242 is correct on that basis.

## 3. Pack verification — CONFIRMED

- pack/basque-quran-manuscript.json: 6,236 keys, in master
  order exactly; verse-for-verse identical to the merged
  batches (**0 mismatches** across all 6,236 verses).
- pack/basque-quran-manuscript.md: every one of the 6,236
  verse texts from the JSON is present verbatim in the .md.
- CANONICAL-VERIFY-2026-11-29.md's PASS claim is **sustained**:
  key set and order exact, per-surah counts exact, GAP census
  as above.
- PACK-MANIFEST.json hashes verified by recomputation:
  manuscript.json 3fb14c02549632b3a24d302eba85d0be832d5ae949e3289a1758ca2c0046e8fd,
  manuscript.md 3fad38fb63e5f92916a145d80f1e38c72e354ba2a9aee127258f0ef3424286e2,
  CANONICAL-VERIFY 4634c96c6cd05c64d6f484aa7fc75b9f9e58c4a6a46e0ccf5eae250fa27604c3
  — all three match the manifest exactly.

## 4. Disclosed seat patterns — checked against the manuscript

- **W38C rasul pattern, 24:47–24:56 — CONFIRMED as disclosed.**
  The batch notes claim [GAP: rasul] ×8 at 24:47, 24:48, 24:50,
  24:51, 24:52, 24:54 (×2) and 24:56. The manuscript carries
  exactly those 8 markers at exactly those verses, each beside
  the ordinary word (Mezulariari / Mezulariarengan etc.) with
  the GAP marker appended. This is a wider application of the
  office seat than the mezulari-only pattern used for narrative
  seats elsewhere; it is disclosed in the notes and in the
  build log and left unharmonised, as the lane states. The
  companion claim in the same batch also checks: [GAP: alms as
  zakat] ×2 at 24:37 and 24:56 — both present.
- **98:5 alms-as-zakat GAP — CONFIRMED.** The manuscript at
  98:5 reads "…otoitz erregularra egitea eta [GAP: alms as
  zakat] ematea. Hori da erlijio zuzena." — a full rendering of
  the master verse with the single GAP at the alms seat, on
  the disclosed prayer-pairing pattern. The neighbouring
  disclosed choices also check: 98:2 renders the messenger as
  mezulari with no rasul GAP, and 97:1 renders the
  sending-down descriptively with no revelation-formula GAP.
- **91:13 — CONFIRMED** as disclosed in PACK-NOTE.md: mezulari,
  no rasul GAP.
- The six open seats in PACK-NOTE.md (God-word Jainkoa;
  profeta/mezulari with rasul GAP; proper-name policy;
  "first" wording; checker seat; licence seat) are all carried
  open and unharmonised, and the note correctly states that
  the lane's canonical verify is a lane-internal machine
  check, not an independent checker verdict. This report now
  discharges the *structural* part of seat 5; native-speaker
  review remains owed and is not replaced by this check.

## 5. Sample fidelity — 36 verses, early / middle / late

Sample checked clause-by-clause against the Locked English
Master: 1:1, 1:4, 2:2, 2:62, 2:255, 2:286, 3:1, 3:19, 4:43,
5:6, 6:1, 7:157, 9:5, 10:1, 12:1, 18:1, 19:1, 20:1, 24:35,
24:47–24:56 (see §4), 26:192, 33:40, 36:1, 40:1, 48:29, 55:1,
56:1, 59:7, 63:1, 72:1, 81:1, 93:1, 98:5, 99:1, 112:1, 114:6.

General finding: the long verses (2:255, 2:286, 4:43, 7:157,
24:35, 48:29) are full clause-by-clause renderings with no
clause dropped and no collapse to concept tokens; GAP seats
sit exactly where the master carries the technical term;
attested-form discipline holds in the sample (Jainkoa,
profeta, mezulari, otoitz, errebelazio and the glossary
word-field used consistently).

### Items (minor; named by verse)

1. **Emphatic/oath filler added in short late verses, not in
   the master** — a small recurring expansion pattern:
   - 81:1 adds "gertatuko da" ("will happen") to "When the sun
     is rolled up."
   - 93:1 expands the oath "By the morning light" with an
     added oath formula ("zin egiten dut egiazki benetan").
   - 99:1 adds "egiazki benetan" ("truly indeed").
   - 112:1 adds emphatic material ("Esan zuk … egiaz").
   - 114:6 paraphrases the fragment "From among jinn and
     among people" into a fuller clause ("…dauden haiengatik
     ere").
   - 55:1 adds "da Hura" to the one-word master verse "The
     Compassionate."
   None reverses meaning, but each adds words the master does
   not carry; under the lane's own fidelity law (full rendering,
   no additions) these six seats should be trimmed to the
   master or disclosed as explications in the batch notes —
   they are not currently disclosed as explications.
2. **33:40 — case/agreement oddity:** "Jainkoaren Mezulariak
   [GAP: rasul] da" seats the ergative/plural-looking form
   Mezulariak with the singular copula da. Meaning is clear,
   but the form wants a native reviewer's eye before landing.
3. **59:7 — GAP marker used as a case-bearing stem:** the
   three rasul GAPs appear as "[GAP: rasul] horri / horrena /
   horrek", i.e. Basque case suffixes hung on the demonstrative
   following the bracketed marker. The device is intelligible
   and the count is right, but it is a different GAP typography
   from the standalone/appositive pattern used at e.g. 24:54
   and 63:1; it should be harmonised or explicitly disclosed
   as a pattern before landing. (The same verse is otherwise
   a complete, faithful rendering.)
4. **1:4 — case form:** "Epaiketaren Egunaren Jabeari" uses a
   dative-looking form where the master is a nominative title
   ("Master of the Day of Judgment"). Minor; flagged for the
   native review pass alongside item 2.

No other defect was found in the sample: no meaning reversal,
no dropped clause, no invented technical term, and no GAP
taken or withheld contrary to the disclosed patterns at any
sampled seat (including 2:62, 9:5, 19:1, 20:1, 26:192, 36:1,
40:1, 63:1, all exact).

## Summary figures (all independently recounted)

- Batch files 250; entries 6,236; unique keys 6,236;
  duplicates 0; order exact 1:1–114:6; per-surah exact 114/114.
- GAP census 242 — rasul ×151, the Last Day ×26, pilgrimage
  as hajj ×16, alms as zakat ×23, revelation formula ×24,
  ritual ablution ×2. Claimed figure **correct**.
- Pack manuscript identical to merged batches (0 mismatches);
  canonical verify PASS **sustained**; manifest hashes exact.
- W38C 24:47–24:56 rasul ×8 pattern and 98:5 zakat GAP both
  **confirmed in the manuscript as disclosed**.
- Sample: 36 verses checked; 4 items named above, all minor.

**Verdict: PASS WITH ITEMS** (items 1–4 in §5). The lane
stands BUILD COMPLETE, DRAFT — NOT PUBLISHED, with the six
open seats and native-speaker review still owed before any
landing — which remains Robert's hand, not this checker's.
