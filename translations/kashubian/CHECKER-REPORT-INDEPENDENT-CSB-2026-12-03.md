# INDEPENDENT CHECKER REPORT — Kashubian (csb) Quran Draft
Date: 2026-12-03 · DRAFT — NOT PUBLISHED · Checker: independent checker pass (built none of this text; its script, work/checker.py, imports nothing from build.py and recomputes every figure from the master, the built text, and the Kaikki source)
Lane: ~/workspace/ayah-kashubian/ · No verse text edited by the checker; repairs were applied afterwards by the repair tranche recorded separately.

## Verdict: PASS WITH ITEMS

The structure is exact on every recomputed figure: no missing or
extra seat, every fixed seat present in the seat dictionary exactly
as specified, the held-open seats rendering as markers (satan ×63,
prophet ×53, hell ×93, hajj ×7), and no invented Kashubian form
anywhere in the built text (Purple sweep, companion report: 1,181
distinct built tokens, 1,167 traced, 14 candidates all adjudicated
as master-form fragments or the Basmalah's capital, 0 inventions).
What kept this from a clean pass is sense quality in the seat
dictionary: a family of gloss-inversion accidents — most seriously
**of→absolutorium** (3,501 rendered tokens; absolutorium is a
discharge/certificate word whose glosses contain "of" only inside
phrases) and **it→trzeba** (1,707 tokens; trzeba is an impersonal
modal, "it is needed, one ought to") — seated attested headwords for
English senses their own dump glosses do not carry (§6, 7 GAP
reseats and 5 reseats to attested plainer forms). Those are
repair-tranche defects of individual seats, not structural failures;
the tranche has since been applied
(TRANCHE-REPAIR-RECORD-CSB-2026-12-03.md) and the post-repair text
re-verified PASS.

**What this check covers and does not cover, stated plainly.** This
checker recomputed the draft's structure, counts, GAP census, fixed
seats and attestation from its own scripts against the master and
the Kaikki source, scanned every seated pair against the dump's own
glosses, read the seated glosses of the high-frequency seats by
hand, and read a verse sample clause-by-clause against the master.
This checker is **not a native Kashubian reviewer**: sense judgements
rest on the dump's English glosses and the gate record, not on
native intuition, and — the gate §6 risk, named plainly — an
LLM-only cross-check is poorly placed to catch silent Polonisation;
what this checker can and did verify is that every seated form is a
recorded Kashubian headword in the CC BY-SA base, never a Polish
form imported on resemblance (the one Polish-shaped seat the
inversion could have taken, *prorok* for prophet, does not exist in
the base and the seat stands GAP). Native-speaker review remains
unsecured on the record (gate §6 names the checker pool; none has
been approached, and no approach is authorised by this report). No
landing may claim it.

## 1. Structural recomputation (own scripts; the lane's verify.py was not used) — the canonical verify

- Seat count: master 6,236; quran-csb.json 6,236; verses-store.json 6,236.
- Seat-set equality both directions: 0 missing, 0 extra, for json vs
  master and store vs master. Store = json content-identical.
- Per-surah grid: all 114 surahs match the master exactly; first seat
  1:1 ("W miono Bóg, ⟦GAP: beneficent⟧, ⟦GAP: merciful⟧."), last
  seat 114:6. quran-csb.txt: 6,236 parsed seats, 0 content
  differences (lane verify.py, corroborated).
- Empty seats: 0. Seats containing "redacted": 0. GAP bracket balance:
  0 imbalances across all 6,236 verses.
- Basmalah: 1:1 reads exactly the fixed form grounded in the
  pre-build verification. Surah 9 carries no Basmalah, matching the
  master. 27:30 renders the quoted Basmalah through the ordinary
  pipeline with the same two GAP epithets (and, post-repair, ⟦GAP:
  of⟧ for the genitive relation).
- Post-repair figures (recomputed after the tranche): seated 78,567
  master tokens; dropped closed-class (device D1) 22,326; proper
  names kept 1,149 tokens / 247 distinct forms; seat dictionary
  work/eng2wa.json holds 3,206 seats.

## 2. GAP census recomputed — matches the disclosure with two explained differences

- Post-repair recount: **37,575** markers in **6,073** verses;
  distinct GAP terms **4,003**. The pipeline census
  (build-stats.json) reads 37,573 in 6,072 verses: the difference is
  exactly the Basmalah's two held-open epithets (beneficent,
  merciful at 1:1), which the fixed form carries and the pipeline
  census does not count — 2 count differences, 0 terms on one side
  only. Pre-repair census: 30,486 markers in 5,941 verses (same +2
  explanation against the pipeline's 30,484 / 5,940).
- Top GAP terms recomputed (post-repair): of 3,501, them 2,218,
  we 1,814, those 1,189, him 1,049, said 774, say 752, us 451,
  me 416, it (family) among the tranche terms. Identical to the
  build's top 30.

## 3. Attestation spot-check — top GAP terms against the Kaikki source

Method: every one of the 3,072 Kaikki entries' citation senses
(form-of senses skipped, per the disclosed method) was searched for
the term as a whole word in any gloss. The top GAP terms split into
(a) the pronoun/demonstrative class (them, we, those, him, us, me) —
the dump seats the singular and third-person pronouns (jô, të, òn,
òna, òni, twój, swój) but carries no citation seat for the plural
object/possessive family or for we (Kashubian *më* stands behind no
"we" gloss in the base); and (b) the tranche terms (of, it, say),
whose only gloss paths run through phrases of other senses (§6).
GAPs stand as genuinely unseated in the bulk base; the faith GAPs
were verified seat-by-seat in the pre-build verification against
the gate record, and several are expected in the in-copyright tier
(Sychta, Gołąbk, the New Testament) — expectation is not
attestation, and they are named for the Audit Wave.

## 4. Fixed seats and held-open seats

- All 13 mappings in build.py's FIXED dict were checked in
  work/eng2wa.json — every one present, exactly as specified.
- Held-open seats verified in the text: ⟦GAP: satan⟧ ×63 (55 satan
  tokens plus the lemma family), ⟦GAP: prophet⟧ ×53 (×74 with
  prophets), ⟦GAP: messenger⟧ ×235, ⟦GAP: hell⟧ ×93, ⟦GAP: hajj⟧
  ×7 — Satan and prophet do not ride the proper-name rule or any
  Polish resemblance in this lane.
- Allah policy: the master carries 0 "Allah" tokens; God seats Bóg
  throughout (2,568 rendered tokens); the distinction is stated in
  the manuscript front matter and held open, never silently
  resolved.

## 5. Fidelity sample

Verses 1:1, 1:2, 1:4, 2:2, 2:255, 9:1, 27:30, 49:13, 112:1, 114:6
were read clause-by-clause against the master. **No dropped clause,
no added clause, and no meaning reversal was found in any of them
at clause level.** Negations survive (nié, passim; 2:2 "no doubt" →
"nié ⟦GAP: doubt⟧"; 2:255 "no god except He" → "nié Bóg ⟦GAP:
except⟧ òn…"). Two disclosed-device consequences:

- **19:35 (device D1, disclosed):** the imperative "Be" is dropped
  because "be" sits on the copula drop list; main-verb "do" rides
  the same list throughout.
- **Name-rule keeps in English dress:** "Well-Experienced" at 49:13
  rides through as a name under device D5, while the epithet
  exclusion list GAPs "all-knowing" beside it. Disclosed.
- Sample seats verified gloss-attested, not counted as items:
  living→żëwi at 2:255 (its primary sense — the same headword whose
  tertiary "kind, merciful" sense was refused for the merciful
  seat, a distinction this checker confirms as correctly drawn);
  lord→pón ("lord (master of the house)" — the ordinary Slavic
  lord-seat, cf. Pan Bóg usage); their→swój and come→przëjachac
  kept with the qualifications recorded in the glossary.

## 6. Items carried forward (PASS WITH ITEMS — confined repair tranche, most serious first)

All items are **token-verified wrong-sense seats**: attested Kaikki
headwords seated (by tier-1 gloss inversion, or by a qualified first
sense, in every case) for an English sense their own dump glosses do
not carry centrally. Token counts are master tokens.

1. **of→absolutorium — 3,502 tokens.** absolutorium is glossed
   "discharge, vote of approval, vote of acceptance; certificate of
   completion" — "of" occurs only inside those phrases. Kashubian
   marks the genitive by inflection; no citation-form "of" seat
   exists. Repair: GAP.
2. **it→trzeba — 1,707 tokens.** trzeba is an impersonal modal,
   "it is needed, one ought to" — the gloss's "it" is expletive
   scaffolding, not a pronoun. Repair: GAP.
3. **say→głos — 752 tokens.** głos is a noun, "voice; say (right to
   speak); say, opinion" — the noun "say", not the verb the master
   uses throughout; no verb headword glossed plainly "to say"
   exists in the base (pòwiedzec is "to speak, to talk, to tell"
   and keeps the tell seat). Repair: GAP.
4. **made→brzëczka — 218 tokens.** brzëczka is "mud on a road;
   thin, poorly made butter" — "made" inside the butter phrase.
   Repair: GAP.
5. **upon→pòdjic — 279 tokens.** pòdjic is a verb, "to lift up; to
   commit to, to decide upon" — "upon" inside a phrasal gloss, not
   the preposition. Repair: GAP.
6. **any→zówizó — 154 tokens.** zówizó is "anyway, anyhow, in any
   case" — an adverb; "any" inside its own gloss words. Repair:
   GAP.
7. **by→do — 414 tokens.** do is the genuine to/for preposition,
   but its "by" gloss is deadline-only ("denotes a deadline; by");
   the master's "by" is agentive/instrumental throughout. Repair:
   GAP for by; do keeps to/for.
8. **man→mąż — reseat to chłop.** Both glossed "man (male human);
   husband", but chłop is the gate's Swadesh form and mąż leans
   "husband". Repair: reseat.
9. **woman→baba — reseat to białka.** baba is glossed "woman, wife"
   but carries a midwife sense ("synonym of akùszerka"); białka is
   the gate's Swadesh form, glossed plainly "woman". Repair:
   reseat.
10. **eat→rżéc — reseat to jesc.** rżéc is qualified "to eat (of
    animals); to eat (of people)"; jesc is the gate's Swadesh form,
    glossed plainly "to eat". Repair: reseat.
11. **hand→paja — reseat to rãka.** paja is "hand (especially a big
    one)"; rãka is glossed "arm; hand". Repair: reseat.
12. **go→pòjachac — reseat to jic.** pòjachac is vehicular ("to go;
    to ride; to drive"); jic is glossed plainly "to go". Repair:
    reseat.

Tranche outcome: diff confined to exactly 3,820 verses; GAP markers
30,486 → 37,575 (+7,089 net, the reseats in items 8–12 adding none);
post-repair verify.py PASS and this checker's structural
recomputation re-run with identical figures. The checker's
mechanical wrong-sense scan (English word absent from the seated
headword's glosses) returns 14 candidates, all adjudicated benign:
god→Bóg is the case-variant of the attested headword *bóg* (the
scan is case-sensitive; the capitalisation is disclosed in the
glossary); angels/prayers/devils/apostles are number-family keys
riding the singular citation glosses; the remaining nine are
0-token dictionary-internal keys that never render.
