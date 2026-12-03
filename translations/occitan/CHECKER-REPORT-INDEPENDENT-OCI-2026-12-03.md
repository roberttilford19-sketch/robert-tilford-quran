# INDEPENDENT CHECKER REPORT — Occitan (oci) Quran Draft
Date: 2026-12-03 · DRAFT — NOT PUBLISHED · Checker: independent checker pass (built none of this text; its script, work/checker.py, imports nothing from build.py and recomputes every figure from the master, the built text, and the Kaikki source)
Lane: ~/workspace/ayah-occitan/ · No verse text edited by the checker.

## Verdict: PASS WITH ITEMS

The structure is exact on every recomputed figure: no missing or
extra seat, every fixed seat present in the seat dictionary exactly
as specified, the ruled GAP seats (satan ×63, hajj ×7, resurrection
×78) rendering as markers, and no invented Occitan form anywhere in
the built text (Purple sweep, companion report: 1,567 distinct built
tokens, 1,552 traced, 15 candidates adjudicated as master fragments,
0 inventions). The gloss-scan found **no token-verified wrong-sense
seat requiring repair**: of 3,960 seats, only 18 candidates arose,
and every one is adjudicated in §6 — 15 are the fixed seats attested
in the gate / Apertium / Brun tiers rather than the dump, 2 are
plural-form artefacts of singular glosses, and 1 carries 0 master
tokens. No repair tranche was required (TRANCHE-REPAIR-RECORD-OCI-
2026-12-03.md). The items below are record-class: the tiers the
fixed seats rest on, and the GAP classes named for the Audit Wave.

**What this check covers and does not cover, stated plainly.** This
checker recomputed the draft's structure, counts, GAP census, fixed
seats and attestation from its own scripts against the master and the
Kaikki source, scanned every seated pair against the dump's own
glosses, and read a verse sample clause-by-clause against the master.
This checker is **not a native Occitan reviewer**: sense judgements
rest on the dump's English glosses, the Apertium Catalan equivalents
and the gate record, not on native intuition. Native-speaker review
remains unsecured on the record (gate §6 names the checker pool —
Lo Congrès, IEO, OPLO, the universities; none has been approached,
and no approach is authorised by this report). No landing may claim it.

## 1. Structural recomputation (own scripts; the lane's verify.py was not used) — the canonical verify

- Seat count: master 6,236; quran-oci.json 6,236; verses-store.json 6,236.
- Seat-set equality both directions: 0 missing, 0 extra, for json vs
  master and store vs master. Store = json content-identical.
- Per-surah grid: all 114 surahs match the master exactly; first seat
  1:1 ("dins nom de Dieu, benefic, pietadós."), last seat 114:6.
  quran-oci.txt: 6,236 parsed seats, 0 content differences
  (lane verify.py, corroborated).
- Empty seats: 0. Seats containing "redacted": 0. GAP bracket balance:
  0 imbalances across all 6,236 verses.
- Basmalah: 1:1 reads exactly the fixed form grounded in the
  pre-build verification — fully seated, no GAP marker. Surah 9
  carries no Basmalah, matching the master. 27:30 renders the quoted
  Basmalah through the ordinary pipeline fully seated ("dins nom de
  Dieu benefic pietadós").
- Figures: seated 86,476 master tokens; dropped closed-class
  (device D1) 22,326; proper names kept 1,031 tokens / 233 distinct
  forms; seat dictionary work/eng2wa.json holds 3,960 seats.

## 2. GAP census recomputed — matches the disclosure exactly

- Recount: **29,782** markers in **5,885** verses; distinct GAP terms
  **3,583**. Identical to the pipeline census (build-stats.json) —
  in this lane there is no Basmalah difference to explain, the fixed
  form carrying no held-open epithet.
- Top GAP terms recomputed: them 2,218, who 1,724, those 1,189,
  him 1,049, said 774, if 686, me 416, upon 279, nor 270, except 269.
  Identical to the build's top 30.

## 3. Attestation spot-check — top GAP terms against the Kaikki source

Method: every one of the 7,521 Kaikki entries' citation senses
(form-of senses skipped, per the disclosed method) was searched for
the term as a whole word in any gloss. The top GAP terms are the
pronoun/relative class (them, who, those, him, whom, whoever): the
dump carries the first/second-person pronouns (jo, ieu, tu seated)
and no citation seat for the third-person object/relative family.
One near-miss is recorded honestly: *ieu* carries a gloss "me,
first-person singular personal pronoun", yet *me* (×416) stands GAP —
the inversion did not seat it from that gloss line, and the seat is
named for the Audit Wave rather than repaired on a gloss fragment.
GAPs stand as genuinely unseated in the bulk base.

## 4. Fixed seats and ruled GAP seats

- All 24 mappings in build.py's FIXED dict were checked in
  work/eng2wa.json — every one present, exactly as specified.
- Ruled GAP seats verified in the text: ⟦GAP: satan⟧ ×63 (55 satan
  tokens plus the lemma family), ⟦GAP: hajj⟧ ×7, ⟦GAP:
  resurrection⟧ ×78, fasting family ×21 — Satan does not ride the
  proper-name rule in this lane.
- Allah policy: the master carries 0 "Allah" tokens; God seats Dieu
  throughout; the distinction is stated in the manuscript front
  matter, held open, never improvised.

## 5. Fidelity sample

Verses 1:1, 1:2, 1:4, 2:2, 2:255, 9:1, 19:35, 27:30, 49:13, 112:1,
114:6 were read clause-by-clause against the master. **No dropped
clause, no added clause, and no meaning reversal was found in any of
them at clause level.** Negations survive (the dump's negation
*noun* renders "no/not", passim; 2:2 "no doubt" → "noun dobtar";
2:255 "no god except He" → "noun Dieu ⟦GAP: except⟧…"). Two
disclosed-device consequences:

- **19:35 (device D1, disclosed):** the imperative "Be" is dropped
  because "be" sits on the copula drop list.
- **Name-rule keeps in English dress:** "Well-Experienced" at 49:13
  rides through as a name under device D5, while the epithet
  exclusion list GAPs "all-knowing" beside it. Disclosed.

## 6. Wrong-sense candidates — all adjudicated, none requiring repair

The gloss-scan (a seat is a candidate when the English word never
appears as a whole word in any gloss of the seated headword in the
dump) returned 18 candidates of 3,960 seats:

1. **The 15 fixed seats attested outside the dump** — god→Dieu,
   lord→senhor, prophet(s)→profèta, messenger(s)→messatgièr,
   revelation(s)→revelacion, mercy→misericòrdia, hell→infèrn,
   devil(s)→diable, covenant→aliança, worship(s)→adorar: each is
   grounded seat-by-seat in PRE-BUILD-VERIFICATION-OCI-2026-12-03.md
   on the gate record, an Apertium lemma with its Catalan
   equivalent, or Brun's headword. The dump's silence is expected —
   the dump is the bulk base, not the only attestation, exactly as
   the gate framed it. No repair.
2. **angels→àngel (77 tokens) and prayers→pregària (32 tokens):**
   plural English seats on singular-gloss headwords — the disclosed
   citation-form device (D2); the singular seats are dump-verified.
   No repair.
3. **st→1r (0 master tokens):** an abbreviation artefact in the seat
   dictionary that never renders. No repair.

## 7. Items carried forward

1. The fixed seats resting on non-dump tiers (item 6.1) stand on the
   citations in the pre-build verification; a Dicodòc / Larzac-Bible
   fact-and-citation pass is the Audit Wave's first item for this
   volume and could confirm or unsettle them.
2. The pronoun/relative GAP class (them ×2,218, who ×1,724, him
   ×1,049, me ×416 and kin) and the resurrection / fasting seats —
   named for the Audit Wave.
3. Worship's attestation is medieval-tier only (Brun); a modern-tier
   confirmation is an Audit Wave item.
