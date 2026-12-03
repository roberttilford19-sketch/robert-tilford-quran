# INDEPENDENT CHECKER REPORT — Elfdalian (ovd) Quran Draft
Date: 2026-12-03 · DRAFT — NOT PUBLISHED · Checker: independent checker pass (built none of this text; its script, work/checker.py, imports nothing from build.py and recomputes every figure from the master, the built text, and the Kaikki source)
Lane: ~/workspace/ayah-elfdalian/ · No verse text edited by the checker; repairs were applied afterwards by the repair tranche recorded separately.

## Verdict: PASS WITH ITEMS

The structure is exact on every recomputed figure: no missing or
extra seat, every fixed seat present in the seat dictionary exactly
as specified, the blocklist GAP seat (hajj ×7) rendering as markers,
and no invented Elfdalian form anywhere in the built text (Purple
sweep, companion report: 505 distinct built tokens, 505 traced, 0
candidates, 0 inventions — and no Swedish form among the untraced,
because there are none). What kept this from a clean pass is sense
quality in the seat dictionary: a family of tier-1 gloss-inversion
accidents — most seriously **of→diem** (3,501 rendered markers after
repair; diem is the pronoun object form of dier "they", and "of" came
from its paradigm gloss "object of dier") and **that/like/such→so**
(so is the manner adverb "so, like that") — seated attested headwords
for English senses their own dump glosses do not carry (§6, 17 seats
to GAP and 1 reseat to a grammar-attested alternative, 6,927 net new
GAP markers). Those are repair-tranche defects of individual seats,
not structural failures; the tranche has since been applied
(TRANCHE-REPAIR-RECORD-OVD-2026-12-03.md) and the post-repair text
re-verified PASS.

**What this check covers and does not cover, stated plainly.** This
checker recomputed the draft's structure, counts, GAP census, fixed
seats and attestation from its own scripts against the master and the
Kaikki source, scanned every seated pair against the dump's own
glosses, hand-adjudicated every seat rendering 12 or more master
tokens against its glosses, and read a verse sample clause-by-clause
against the master. This checker is **not a native Elfdalian
reviewer**: sense judgements rest on the dump's English glosses, the
grammar's glossed material and the gate record, not on native
intuition. Native-speaker review remains unsecured on the record (the
gate names the plausible academic homes; none has been approached,
and no approach is authorised by this report). No landing may claim
it. Two further limits are carried openly: the seat-by-seat pass
against the printed Steensland dictionary could not be executed from
the desk (pre-build verification §A), so seats the print dictionary
might attest stand GAP here; and the God seat rests on the grammar's
glossed material, not on a dictionary headword (pre-build
verification §C).

## 1. Structural recomputation (own scripts; the lane's verify.py was not used) — the canonical verify

- Seat count: master 6,236; quran-ovd.json 6,236; verses-store.json 6,236.
- Seat-set equality both directions: 0 missing, 0 extra, for json vs
  master and store vs master. Store = json content-identical.
- Per-surah grid: all 114 surahs match the master exactly; first seat
  1:1 ("i ⟦GAP: name⟧ ⟦GAP: of⟧ guð, ⟦GAP: beneficent⟧, ⟦GAP:
  merciful⟧."), last seat 114:6. quran-ovd.txt: 6,236 parsed seats,
  0 content differences (lane verify.py, corroborated).
- Empty seats: 0. Seats containing "redacted": 0. GAP bracket balance:
  0 imbalances across all 6,236 verses.
- Basmalah: 1:1 reads exactly the fixed form grounded in the pre-build
  verification. Surah 9 carries no Basmalah, matching the master.
  27:30 renders the quoted Basmalah through the ordinary pipeline
  ("eð ⟦GAP: from⟧ Solomon og eð i ⟦GAP: name⟧ ⟦GAP: of⟧ guð ⟦GAP:
  beneficent⟧ ⟦GAP: merciful⟧") with the same held-open seats.
- Post-repair figures (recomputed after the tranche): seated 56,441
  master tokens; dropped closed-class (device D1) 22,326; proper
  names kept 1,739 tokens / 267 distinct forms; seat dictionary
  work/eng2ovd.json holds 515 seats.

## 2. GAP census recomputed — matches the disclosure with one explained difference

- Post-repair recount: **59,113** markers in **6,208** verses; distinct
  GAP terms **5,627**. The pipeline census (build-stats.json) reads
  59,109 in 6,207 verses: the difference is exactly the Basmalah's
  four held-open seats (name, of, beneficent, merciful at 1:1), which
  the fixed form carries and the pipeline census does not count —
  4 count differences, 0 terms on one side only. Pre-repair census:
  52,186 markers in 6,203 verses (same +4 explanation against the
  pipeline's 52,182 / 6,202).
- Top GAP terms recomputed (post-repair): of 3,501, not 1,671, their
  1,241, those 1,189, but 1,085, him 1,049, lord 921, his 886, said
  774, people 673. Identical to the build's top 30.

## 3. Attestation spot-check — top GAP terms against the open sources

Method: every one of the 464 Kaikki entries' citation senses (form-of
senses skipped, per the disclosed method) was searched for the term
as a whole word in any gloss, and the grammar's full text was searched
for the faith terms by gloss. The top GAP terms are the
pronoun/preposition residue the dump does not carry in citation form
(their, those, him, his, us, upon, among) and the faith class (lord,
people in its collective sense, messenger, truth). The dump seats the
first/second/third-person subject pronouns and the object form diem,
but no possessive seat exists for their/his beyond the fixed grammar
seats (my, our, your); lord is unattested in every source consulted.
GAPs stand as genuinely unseated in the open base; the Steensland
print pass that might close some of them is named for the Audit Wave
in the pack note.

## 4. Fixed seats and ruled GAP seats

- All 23 mappings in build.py's FIXED dict were checked in
  work/eng2ovd.json — every one present, exactly as specified
  (post-repair the dictionary also carries the isn reseat for "this").
- Blocklist GAP seat verified in the text: ⟦GAP: hajj⟧ ×7. The rest
  of the blocklist (salat, zakat, aya, kufr, kafir) is inert: 0 master
  tokens of each, counted 2026-12-03.
- Satan policy: no Elfdalian attestation exists in the sources
  consulted; Satan rides the proper-name device D5 (64 tokens kept in
  master form, counted by the checker) and is disclosed as such in
  the glossary and the manuscript front matter. Devil GAPs.
- Allah policy: the master carries 0 "Allah" tokens; God seats guð
  throughout (2,568 master tokens); the distinction is stated in the
  manuscript front matter.

## 5. Fidelity sample

Verses 1:1, 1:2, 1:4, 2:2, 2:255, 9:1, 19:35, 27:30, 49:13, 112:1,
114:6 were read clause-by-clause against the master. **No dropped
clause, no added clause, and no meaning reversal was found in any of
them at clause level.** Negations survive (näj, passim; 2:2 "no
doubt" → "näj ⟦GAP: doubt⟧"; 2:255 "no god except He" → "näj guð
⟦GAP: except⟧ an…"). Two disclosed-device consequences:

- **19:35 (device D1, disclosed):** the imperative "Be" is dropped
  because "be" sits on the copula drop list.
- **Name-rule keeps in English dress:** "Well-Experienced" at 49:13
  rides through as a name under device D5, while the epithet exclusion
  list GAPs "all-knowing" beside it. Disclosed.
- Sample seats verified gloss-attested, not counted as items:
  husband→kall (dump: "man (male human); husband"), earth→muld
  (dump: "earth", the soil sense; juord is the dump's second "earth"
  headword and the inversion's first-listed seat stands), back→rygg
  (dump: "back (of body)"), knowledge→witå (dump: "to know, to have
  knowledge about" — the noun rides the verb's lexeme, disclosed),
  because→dar (dump conjunction entry glossed "since, because"),
  when→dar (same entry, "when (relative)").

## 6. Items carried forward (PASS WITH ITEMS — confined repair tranche, most serious first)

All items are **token-verified wrong-sense seats**: attested Kaikki
headwords seated (by tier-1 gloss inversion in every case) for an
English sense their own dump glosses do not carry. Full item list,
grounds and outcome: TRANCHE-REPAIR-RECORD-OVD-2026-12-03.md.

1. **of→diem** — paradigm-gloss artefact; GAP.
2. **that/like/such→so** — manner adverb seated for demonstrative,
   conjunction and preposition senses; GAP.
3. **me→felåt** — interjection "sorry, excuse me"; GAP.
4. **from→autǫ** — "without; from the outside"; GAP (autǫ keeps its
   verified seat for "without").
5. **this→nu** — nu is "now"; reseated to **isn** (grammar table 5.12).
6. **out/throw/little→tinå** — a verb of burning/sparkling; GAP.
7. **yet/very→oðersemmer** — adjective "lousy, very bad"; GAP.
8. **place→war** — interrogative adverb "where"; GAP.
9. **female→slungga / male→slungge** — kinship nouns; GAP.
10. **case→dą̊** — dą̊ is "then"; GAP.
11. **meeting→aðelsmy̨öt** — a noble assembly; GAP.
12. **the→autǫ** — dictionary hygiene only; "the" is on the D1 drop
    list and never rendered.

Tranche outcome: diff confined to exactly 3,823 verses; GAP markers
52,186 → 59,113 (+6,927 net, the isn reseat adding none); post-repair
verify.py PASS and this checker's structural recomputation re-run
with identical figures.
