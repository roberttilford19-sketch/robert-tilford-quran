# INDEPENDENT CHECKER REPORT — Asturian (ast) Quran Draft
Date: 2026-12-01 · DRAFT — NOT PUBLISHED · Checker: independent checker pass (built none of this text; its scripts, work/checker.py, import nothing from build.py and recompute every figure from the master, the built text, and the Kaikki source)
Lane: ~/workspace/ayah-asturian/ · No verse text edited by the checker; repairs were applied afterwards by the repair tranche recorded separately.

## Verdict: PASS WITH ITEMS

In the Shelf Agreement's terms: the draft **passes** the independent
checker gate for what this check covers (below), with the named items
in §6 carried to a confined repair tranche, which has since been
applied (TRANCHE-REPAIR-RECORD-AST-2026-12-01.md). The structure is
exact on every recomputed figure: no missing or extra seat, no census
error beyond the two explained Basmalah markers, every fixed seat
verified in the dictionary and in the seat dictionary, and no invented
Asturian form anywhere in the built text (Purple sweep, companion
report: 0 possible inventions out of 1,970 distinct tokens). What
keeps this from a clean pass is sense quality in three seats: the
pronoun **it→pesca** (1,707 tokens; pesca's "it" is the chasing game
"tag, it"), **said→truébanu** (774 tokens; truébanu is a beehive,
"said log"), **say→marcar** (790 tokens; marcar's "say" is restricted
to readings/measurements, while the dump carries the plain headword
dicir, "to say") and **read→marcar** (18 tokens, same restriction) —
§6. Those are repair-tranche defects of individual seats, not
structural failures.

**What this check covers and does not cover, stated plainly.** This
checker recomputed the draft's structure, counts, GAP census, fixed
seats, and attestation from its own scripts against the master and the
lane's Kaikki source, hunted wrong-sense seats token-by-token against
the dump's English glosses, and read a verse sample clause-by-clause
against the master. This checker is **not a native Asturian
reviewer**: sense judgements rest on the dump's English glosses, not
on native intuition. It does not certify that seated forms are the
senses an Asturian reader would choose, or that the citation-form
skeleton reads as natural Asturian. Native-speaker review remains
unsecured on the record (gate §6: strong in principle, unsecured in
fact) and no landing may claim it.

## 1. Structural recomputation (own scripts; the lane's verify.py was not used) — the canonical verify

- Seat count: master 6,236; quran-ast.json 6,236; verses-store.json 6,236.
- Seat-set equality both directions: 0 missing, 0 extra, for json vs
  master and store vs master. Store = json content-identical.
- Per-surah grid: all 114 surahs match the master exactly; first seat
  1:1 ("En nome de Dios, ⟦GAP: beneficent⟧, ⟦GAP: merciful⟧."), last
  seat 114:6 ("de ente ⟦GAP: jinn⟧ y ente xente."). quran-ast.txt:
  6,236 parsed seats, 0 content differences.
- Empty seats: 0. Seats containing "redacted": 0. GAP bracket balance:
  0 imbalances across all 6,236 verses.
- Basmalah: 1:1 reads exactly the fixed form grounded in the pre-build
  verification (en, nome, de, Dios dump-attested; both epithets held
  open as GAP markers). Surah 9 carries no Basmalah (9:1 opens with
  the declaration text, matching the master). 27:30 renders the quoted
  Basmalah through the ordinary pipeline with the same two GAP
  epithets.
- Token accounting (build figures, spot-recomputed): master tokens
  139,631 (pipeline count, excluding the fixed 1:1); seated 97,870
  pre-repair (95,371 post-repair); dropped closed-class (device D1)
  22,326; proper names kept 1,436 tokens / 223 distinct name forms
  recomputed, matching build-stats; seat dictionary work/eng2ast.json
  holds 6,737 seats pre-repair (6,734 post-repair), matching
  build-stats.

## 2. GAP census recomputed — matches the disclosure with two explained differences

- Post-repair recount: **20,484** markers in **5,619** verses; distinct
  GAP terms **2,772**. The disclosure table (generated from the
  pipeline census) sums to 20,482 in 5,618 verses: the difference is
  exactly the Basmalah's two held-open epithets (beneficent, merciful
  at 1:1), which the fixed form carries and the pipeline census does
  not count — 2 count differences, 0 terms on one side only. The same
  comparison against build-stats.json's gap_all: identical position.
  (Pre-repair census: 17,985 markers in 5,403 verses, 2,769 distinct;
  the +2,499 are exactly the GAP reseats named in §6.)
- Top GAP terms recomputed (term × markers, post-repair): those
  1,189, him 1,049, lord 921, it 1,707 in the repair count (see §6 —
  ranked first by count), upon 279, whoever 232, these 223, most 188,
  sent 172, whom 155. Identical to the build's top 30 apart from the
  repair families.

## 3. Attestation spot-check — top 20 GAP terms against the Kaikki source

Method: every one of the 35,223 Kaikki entries' citation senses
(form-of senses skipped, per the disclosed method) was searched for
the term as a whole word in any gloss.

**Result: the top GAP terms are genuinely absent as gloss-attested
seats, with the hits adjudicated:**

| Term | Finding |
|---|---|
| him, lord, whoever, sent, merciful, righteous, revelations, came, disbelieve, scripture, hereafter, whomever (12 terms) | No citation-gloss hit anywhere in the dump. Genuinely absent. (lord is the largest faith-adjacent GAP, ×921; no Asturian form was coined for it.) |
| those (1,189) / these (223) | Hits are the contractions nesos / nestos / nestes ("contraction of en + esos / estos…") — contraction entries, skipped by the disclosed method, and preposition-fused forms, not demonstrative seats. GAP stands. |
| upon (279) | Hits are incidental words inside unrelated glosses. No citation seat for the preposition. GAP stands. |
| most (188) | Hits are incidental (place names and unrelated glosses). GAP stands. |
| whom (155) | One hit on duelgu (a first-person verb form entry). No seat. GAP stands. |
| everything (150) | One hit on gavia (a ditch/hole word whose gloss mentions everything in a paraphrase). No seat. GAP stands. |
| reward (120) | One hit on ayalga (treasure; "a place where such treasure is said to be hidden" family). No seat for reward. GAP stands. |
| worship (115) | Hits are mezquita and templu descriptions (see the pre-build verification). No seat. GAP stands, as re-graded. |

## 4. Fixed seats

- All 21 mappings in build.py's FIXED dict (the fourteen faith forms
  across their English families, plus the repair reseat say→dicir)
  were checked in work/eng2ast.json — every one present, exactly as
  specified.
- In the text: God→Dios at 1:1, 1:2, 2:255 passim; the angel family
  seats ánxel; prophet/messengers seat profeta/mensaxeru; the fasting
  family seats ayunar; alms seats llimnosa.
- Satan: rides the proper-name rule as the pre-build verification
  grounded it (no Asturian form seated, none coined); Allah policy:
  the master carries 0 "Allah" tokens, so the distinction-GAP has no
  seat to bite on; "Quran" rides the name rule in the master's form.

## 5. Fidelity sample

Verses 1:1, 1:2, 1:4, 2:2, 2:255, 5:112, 9:1, 19:35, 24:35, 27:30,
49:13, 93:1, 112:1, 114:6 were read clause-by-clause against the
master. **No dropped clause, no added clause, and no meaning reversal
was found in any of them at clause level, apart from the §6 seats
(now repaired).** Negations survive (nun / non, passim; 2:2 "no
doubt" → "non duldar"; 19:35 "It is not for God…" → post-repair
"⟦GAP: it⟧ nun pa Dios…"). Two disclosed-device consequences:

- **19:35 (device D1, disclosed):** the imperative "Be" is dropped
  because "be" sits on the copula drop list; the same consequence the
  template lanes recorded.
- **Name-rule keeps in English dress:** sentence-medial capitalised
  epithets ride through as "names" under device D5, while the epithet
  exclusion list GAPs or seats the commonest ones. Disclosed.
- Sample seats verified loose but gloss-attested, not counted as
  items: believe→contar (dump gloss "to think, believe" is a citation
  sense of contar), guide→llevar ("to accompany (someone to a certain
  location)"), them→-yos (the attested enclitic pronoun, glossed
  "them"), his/their/its→so (the Asturian possessive, gloss-attested),
  worlds→mundu (citation singular under D2).

## 6. Items carried forward (PASS WITH ITEMS — confined repair tranche, most serious first)

All items are **token-verified wrong-sense seats**: attested Kaikki
headwords seated (by gloss inversion) for an English sense their own
dump glosses do not carry in that sense. Token counts are rendered
tokens, recomputed by the repair tranche's alignment.

1. **it→pesca — 1,707 tokens.** pesca's glosses: "fishing (act)",
   "fishing work", "amount of fishes caught", "tag, it (children's
   chasing game)". The pronoun "it" renders as the chasing game
   throughout. No attested pronoun alternative exists in the seat
   dictionary for the neuter pronoun (elli/elles cover he/they).
   Repair: GAP.
2. **said→truébanu — 774 tokens.** truébanu is glossed "beehive
   (especially one traditionally made inside a log)", "said log" —
   a noun seating the past tense of "say". Repair: GAP (the say
   family itself is reseated, item 3).
3. **say→marcar — 790 tokens: RESEAT, not GAP.** marcar's "say" sense
   is explicitly restricted: "to show, say, read (a measurement)".
   An attested plain headword exists: **dicir**, pos verb, gloss
   "to say". Reseat say family→dicir.
4. **read→marcar — 18 tokens.** Same restriction ("read (a
   measurement)"); the master's "read" is scripture reading. No
   attested alternative in the base. Repair: GAP.
5. **Norm scan — clean for this language.** Built-text tokens
   carrying ão: 0; õ: 0 (the Portuguese/Spanish-intrusion markers
   relevant here). Tokens with ñ: 473 and with ll: 7,595 — both are
   native ALLA orthography (ñ; ll beside ḷḷ), attested headword
   spellings in the dump, not intrusions. No Leonese or Mirandese
   form was found seated as Asturian in the fixed seats or the
   sample.

Items 1, 2 and 4 total 2,499 GAP reseats; item 3 reseats 790 tokens
to an attested form. Every other seat among the 40 most frequent
built tokens was checked against its dump glosses and stands
gloss-attested for the sense it carries (y, de, te, a, so, Dios,
elles, -yos, elli, en, nós, pa, quien, nun, que, pos, qué, to, pero,
con, cuando, per, como, si, xente, yo, ente, non, mio, o, saber,
día, nos, nuestru, esti, and the rest). The checker's automated
wrong-sense candidate list contained exactly 7 entries, all of them
the disclosed fixed seats (plural families seating singular citation
forms under D2, and judgment seating xuiciu on the dump's
"judgement" gloss) — each adjudicated as verified, none a defect.

## 7. Cross-checks and method note

All figures in §§1–6 were produced by this checker's own scripts
(work/checker.py and its gloss probes) from master-verses.json,
quran-ast.json, verses-store.json, quran-ast.txt, work/eng2ast.json,
work/build-stats.json, the disclosure file, and
sources/kaikki-asturian.jsonl (35,223 entries, independently
recounted). The lane's verify.py was not run by the checker. No verse
text was edited by the checker; nothing was landed, shelved, or
committed.
