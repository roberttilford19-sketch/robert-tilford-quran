# INDEPENDENT CHECKER REPORT — Piedmontese (pms) Quran Draft
Date: 2026-12-01 · DRAFT — NOT PUBLISHED · Checker: independent checker pass (built none of this text; its script, work/checker.py, imports nothing from build.py and recomputes every figure from the master, the built text, and the Kaikki source)
Lane: ~/workspace/ayah-piedmontese/ · No verse text edited by the checker.

## Verdict: PASS

In the Shelf Agreement's terms: the draft **passes** the independent
checker gate for what this check covers (below). The structure is
exact on every recomputed figure: no missing or extra seat, the GAP
census difference is exactly the two explained Basmalah markers,
every fixed seat is present in the seat dictionary exactly as
specified, the wrong-sense hunt found **0 candidates** (every
inversion seat's English word appears in its own headword's citation
glosses — the Piedmontese dump's glosses are predominantly
single-word, so the tier-1 accident class that bit the Mirandese
lane does not arise here), and no invented Piedmontese form appears
in the built text (Purple sweep, companion report: 656 of 657
distinct tokens traced, the one untraced token adjudicated as the
Basmalah's attested ëd). No repair tranche was required.

**What this check covers and does not cover, stated plainly.** This
checker recomputed structure, counts, GAP census, fixed seats and
attestation from its own script against the master and the Kaikki
source, and hunted wrong-sense seats token-by-token against the
dump's English glosses. It is **not a native Piedmontese reviewer**:
it does not certify that seated forms are the senses a Piedmontese
reader would choose, or that the citation-form skeleton reads as
natural Piedmontese. Native-speaker review remains unsecured on the
record (gate §6) and no landing may claim it. The fixed seats resting
on Wikisource/Panero citation (not the dump) are outside the dump
attestation hunt by design; their grounds are recorded form-by-form
in the pre-build verification.

## 1. Structural recomputation (own script; the lane's verify.py was not used) — the canonical verify

- Seat count: master 6,236; quran-pms.json 6,236; verses-store.json 6,236.
- Seat-set equality both directions: 0 missing, 0 extra, json vs
  master and store vs master. Store = json content-identical.
- Per-surah grid: all 114 surahs match the master exactly; first seat
  1:1 ("An nòm ëd Dé, ⟦GAP: beneficent⟧, ⟦GAP: merciful⟧."), last
  seat 114:6. quran-pms.txt: 6,236 parsed seats, 0 content differences.
- Empty seats: 0. Seats containing "redacted": 0. GAP bracket
  balance: 0 imbalances across all 6,236 verses.
- Basmalah: 1:1 reads exactly the fixed form grounded in the
  pre-build verification. Surah 9 carries no Basmalah, matching the
  master.

## 2. GAP census recomputed — matches the disclosure with two explained differences

- Recount: **77,257** markers in **6,211** verses; distinct GAP
  terms **5,417**. The build census sums to 77,255 in 6,210 verses:
  the difference is exactly the Basmalah's two held-open epithets
  (beneficent, merciful at 1:1), which the fixed form carries and
  the pipeline census does not count.
- Top GAP terms recomputed (term × markers): to 3,254, they 2,833,
  them 2,218, for 1,744, who 1,724, it 1,707, not 1,671, their
  1,241, that 1,190, those 1,189. Identical to the build's top 30.
  The pronoun/negation class (they, them, who, it, not, their) is
  the lane's largest GAP family: the dump carries no clean headwords
  for them — GAP honestly, never filled from Italian.

## 3. Attestation spot-check — top 20 GAP terms against the Kaikki source

Method: every citation sense (form-of skipped) of all 1,066 entries
searched for the term as a whole gloss word. **Result: no top-20 GAP
term carries a citation-gloss seat.** The only gloss hits are
incidental words inside other glosses (e.g. "to" inside esse's and
fé's glosses, "for" inside monsù's title gloss) — none yields a
seat. All 20 GAPs stand.

## 4. Fixed seats

All 18 mappings in build.py's FIXED dict were checked in
work/eng2pms.json — every one present, exactly as specified
(god→Dé, prophet(s)→profeta, messenger→mëssagé, apostle→apòstoj,
revelation→Arvelassion, mercy→pietà, judgment/judgement→giudissi,
paradise→paradis, hell→Infern, angel→àngel, angels→àngej,
satan→Sàtana, prayer(s)→orassion, pilgrim→pelegrin,
resurrection→arsurression, covenant→aleansa, worship→adoré).

## 5. Wrong-sense hunt and norm scan

- Wrong-sense candidates: **0** of 943 seats (fixed seats excluded
  from the hunt; their grounds are §4's record). Every inversion
  seat's English word appears among its headword's citation glosses.
- Norm scan: built-text tokens carrying ñ: 0; ão: 0; tokens
  carrying ë (the norm's murmured-vowel mark): 588. No
  Portuguese/Spanish intrusion marker stands in any seat.
- Distinct built tokens: 657 (Purple sweep: 656 traced to a seat
  value or a master-form name keep; 1 untraced — ëd, the Basmalah's
  "of", attested passim in the Wikisource Bible text, adjudicated
  traced; 0 possible inventions).

## 6. Items carried forward

1. The pronoun/negation GAP class (they ×2,833, them ×2,218, who
   ×1,724, it ×1,707, not ×1,671 and kin) — first item for the Audit
   Wave queue; admitting a second CC BY-SA bulk source (Piedmontese
   Wikipedia, 71,409 articles at the gate) is the named road.
2. Fasting and alms stand GAP — no attested form in any gate source.
3. The God seat (Dé / Nosgnor) is a genuine two-reading seat, named
   singly to Robert; Dé is seated.
4. The four distinction-GAPs stand open (Allāh, ṣalāt, zakāt, ḥajj).
