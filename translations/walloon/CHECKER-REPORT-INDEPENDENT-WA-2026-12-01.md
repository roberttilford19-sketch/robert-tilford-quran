# INDEPENDENT CHECKER REPORT — Walloon (wa) Quran Draft
Date: 2026-12-01 · DRAFT — NOT PUBLISHED · Checker: independent checker pass (built none of this text; its script, work/checker.py, imports nothing from build.py and recomputes every figure from the master, the built text, and the Kaikki source)
Lane: ~/workspace/ayah-walloon/ · No verse text edited by the checker; repairs were applied afterwards by the repair tranche recorded separately.

## Verdict: PASS WITH ITEMS

The structure is exact on every recomputed figure: no missing or
extra seat, every fixed seat present in the seat dictionary exactly
as specified, the ruled GAP seats (satan ×63, hajj ×7) rendering as
markers, and no invented Walloon form anywhere in the built text
(Purple sweep, companion report: 832 distinct built tokens, 831
traced, 1 candidate adjudicated as a master fragment, 0 inventions).
What kept this from a clean pass is sense quality in the seat
dictionary: a family of gloss-inversion accidents — most seriously
**to→amon** (3,254 rendered tokens; amon is a locative pronoun, "to
(any specified location)") and **for→gade** (1,744; gade is "goat",
the seat arising from the phrase "rest for carpenters") — seated
attested headwords for English senses their own dump glosses do not
carry (§6, 9 GAP reseats and 2 reseats to attested alternatives,
5,826 net new GAP markers). Those are repair-tranche defects of
individual seats, not structural failures; the tranche has since been
applied (TRANCHE-REPAIR-RECORD-WA-2026-12-01.md) and the post-repair
text re-verified PASS.

**What this check covers and does not cover, stated plainly.** This
checker recomputed the draft's structure, counts, GAP census, fixed
seats and attestation from its own scripts against the master and the
Kaikki source, scanned every seated pair against the dump's own
glosses, and read a verse sample clause-by-clause against the master.
This checker is **not a native Walloon reviewer**: sense judgements
rest on the dump's English glosses and the gate record, not on native
intuition. Native-speaker review remains unsecured on the record
(gate §5 names the checker pool; none has been approached, and no
approach is authorised by this report). No landing may claim it.

## 1. Structural recomputation (own scripts; the lane's verify.py was not used) — the canonical verify

- Seat count: master 6,236; quran-wa.json 6,236; verses-store.json 6,236.
- Seat-set equality both directions: 0 missing, 0 extra, for json vs
  master and store vs master. Store = json content-identical.
- Per-surah grid: all 114 surahs match the master exactly; first seat
  1:1 ("dins no di Bon Diu, ⟦GAP: beneficent⟧, ⟦GAP: merciful⟧."), last
  seat 114:6. quran-wa.txt: 6,236 parsed seats, 0 content differences
  (lane verify.py, corroborated).
- Empty seats: 0. Seats containing "redacted": 0. GAP bracket balance:
  0 imbalances across all 6,236 verses.
- Basmalah: 1:1 reads exactly the fixed form grounded in the pre-build
  verification. Surah 9 carries no Basmalah, matching the master.
  27:30 renders the quoted Basmalah through the ordinary pipeline
  ("dins no di Bon Diu ⟦GAP: beneficent⟧ ⟦GAP: merciful⟧") with the
  same two GAP epithets.
- Post-repair figures (recomputed after the tranche): seated 54,255
  master tokens; dropped closed-class (device D1) 22,326; proper
  names kept 1,641 tokens / 262 distinct forms; seat dictionary
  work/eng2wa.json holds 1,361 seats.

## 2. GAP census recomputed — matches the disclosure with two explained differences

- Post-repair recount: **61,395** markers in **6,194** verses; distinct
  GAP terms **4,945**. The pipeline census (build-stats.json) reads
  61,393 in 6,193 verses: the difference is exactly the Basmalah's two
  held-open epithets (beneficent, merciful at 1:1), which the fixed
  form carries and the pipeline census does not count — 2 count
  differences, 0 terms on one side only. Pre-repair census: 55,569
  markers in 6,186 verses (same +2 explanation against the pipeline's
  55,567 / 6,185).
- Top GAP terms recomputed (post-repair): to 3,254, they 2,833, them
  2,218, he 2,204, for 1,744, not 1,671, their 1,241, those 1,189,
  your 1,133, from 1,125. Identical to the build's top 30.

## 3. Attestation spot-check — top 20 GAP terms against the Kaikki source

Method: every one of the 2,658 Kaikki entries' citation senses
(form-of senses skipped, per the disclosed method) was searched for
the term as a whole word in any gloss. The top GAP terms are the
pronoun/preposition class (they, them, he, their, those, your, from,
but, lord, his…): the dump carries pronouns only in part (nos, vos,
dji, mi, li, kî, cwè, çoula are seated) and no citation seat exists
for the third-person plural / possessive family or for lord in the
divine sense (the only lord gloss is "lord of the manor"). GAPs stand
as genuinely unseated in the bulk base; several (they/he) are attested
in the wider gate sources but under the sole-bulk-source rule they
GAP here, as in the model lane, and are named for the Audit Wave.

## 4. Fixed seats and ruled GAP seats

- All 19 mappings in build.py's FIXED dict were checked in
  work/eng2wa.json — every one present, exactly as specified.
- Ruled GAP seats verified in the text: ⟦GAP: satan⟧ ×63 (55 satan
  tokens plus the lemma family), ⟦GAP: hajj⟧ ×7 — Satan does not ride
  the proper-name rule in this lane, by Robert's ruling.
- Allah policy: the master carries 0 "Allah" tokens; God seats Bon
  Diu throughout (2,845 rendered tokens of the phrase); the
  distinction is stated in the manuscript front matter.

## 5. Fidelity sample

Verses 1:1, 1:2, 1:4, 2:2, 2:255, 9:1, 19:35, 27:30, 49:13, 112:1,
114:6 were read clause-by-clause against the master. **No dropped
clause, no added clause, and no meaning reversal was found in any of
them at clause level.** Negations survive (nèni, passim; 2:2 "no
doubt" → "nèni ⟦GAP: doubt⟧"; 2:255 "no god except He" → "nèni Bon
Diu ⟦GAP: except⟧…"). Two disclosed-device consequences:

- **19:35 (device D1, disclosed):** the imperative "Be" is dropped
  because "be" sits on the copula drop list.
- **Name-rule keeps in English dress:** "Well-Experienced" at 49:13
  rides through as a name under device D5, while the epithet exclusion
  list GAPs "all-knowing" beside it. Disclosed.
- Sample seats verified gloss-attested, not counted as items:
  plant→ahiver ("to create, to plant", 49:13 family), city/life→veye
  (dump homonyms, both glossed), down→dischinde ("to descend, to go
  down"), husband→ome ("man, husband"), wife→feme, lie→minte
  ("lie, joke, mint").

## 6. Items carried forward (PASS WITH ITEMS — confined repair tranche, most serious first)

All items are **token-verified wrong-sense seats**: attested Kaikki
headwords seated (by tier-1 gloss inversion in every case) for an
English sense their own dump glosses do not carry. Token counts are
rendered tokens, recomputed by the tranche's alignment.

1. **to→amon — 3,254 tokens.** amon is a pronoun glossed "to (any
   specified location); at, in (any specified location)" — a locative,
   not the infinitive/purpose "to". The directional prep diski ("to,
   up to") was considered and rejected: its sense is limit/direction
   only. Repair: GAP.
2. **for→gade — 1,744 tokens.** gade is "goat (species); goat (female
   animal); female of roebuck; rest for carpenters" — the seat arose
   from the word "for" inside that last phrase. No attested
   benefactive preposition exists in the base. Repair: GAP.
3. **take→råyî — 479 tokens.** råyî is glossed only "to take out, off,
   up; to uproot" — the phrasal senses, not plain "take". råyî keeps
   its verified seat for "uproot". Repair: GAP for take.
4. **us→hay — 450 tokens.** hay is an interjection, "go, let us go" —
   the word "us" inside the hortative phrase is not a pronoun seat.
   Repair: GAP.
5. **over→pattavå — 182 tokens.** pattavå is glossed "all-over,
   everywhere" — an adverb of place, not the preposition "over".
   Repair: GAP.
6. **spill→schiter — 201 tokens (lemma family).** schiter's glosses
   are "to have diarrhea; to defecate; to collapse into pieces, to
   spill out" — the dominant senses are scatological; the spill seat
   distorts. Repair: GAP.
7. **old→live — lemma-family tokens.** live is "hare; old, worn-out
   book" — a noun (book), not the adjective "old". live keeps its
   seat for "book". Repair: GAP for old.
8. **village→dicåce.** dicåce is "a village fair" — the festival, not
   the village. Repair: GAP.
9. **morning→bondjoû.** bondjoû is an interjection, "hello; good
   morning" — a greeting, not the time of day. Repair: GAP.
10. **go→hay — reseat to aler.** hay (item 4) is a hortative
    interjection; the dump carries the verb aler, glossed "to go",
    which the inversion passed over. Repair: reseat go→aler.
11. **man→crolé — reseat to ome.** crolé is "curly-haired boy, man" —
    a qualified form; ome is glossed plainly "man" and is the gate's
    Swadesh form. crolé keeps its seat for "boy" (glossed "man, boy").
    Repair: reseat man→ome.

Tranche outcome: diff confined to exactly 3,359 verses; GAP markers
55,569 → 61,395 (+5,826 net, the reseats in items 10–11 adding none);
post-repair verify.py PASS and this checker's structural recomputation
re-run with identical figures.
