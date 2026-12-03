# CHECKER REPORT (INDEPENDENT) — AGHU (ahh)

Run 2026-12-03 (`work/checker.py`), on the final text after the
repair tranche. The checker imports nothing from the build; it
re-reads the master, the landed JSON/TXT store and the raw
lexicon by its own code path, recomputes the structure and GAP
census, and gloss-scans every seated pair: a seat is a
wrong-sense CANDIDATE when the English word never appears as a
whole word in any gloss of the seated headword. Candidates are
adjudicated by hand in this report.

## Structure — PASS

- Master seats 6,236 = JSON seats 6,236 = store seats 6,236;
  seat-set equal; per-surah grid equal; store = json.
- First verse: "⟦GAP: in⟧ fi ⟦GAP: of⟧ ⟦GAP: god⟧ ⟦GAP:
  beneficent⟧ ⟦GAP: merciful⟧."
- Empty seats 0; "redacted" 0; GAP bracket imbalance 0.

## GAP census (checker count, the count of record)

- **81,683 markers in 6,218 of 6,236 verses; 5,496 distinct
  terms.**
- Faith markers, exact: god ×2,845 · satan ×63 · messenger
  ×235 · prophet ×53 · mercy ×140 · judgment ×30 · paradise
  ×34 · angel ×11 · resurrection ×78 · worship ×136 · covenant
  ×24 · hell ×93 · hajj ×7 · prayer ×55 · not ×1,672 (the
  gate's partial, held open). Every faith seat GAPs; none is
  seated, on any attestation, in this draft.

## Fixed seats — all verified present

i → nu · you → gu · we → nügu · who → meoxo · all → isiòmu ·
many → dükümã · much → weaxa · one → fasike · two → okuomu ·
child → amoko · fish → axe · leaf → õ · water → oxo · earth →
soxo · sun → sowo · dog → jaŋgi · man → xobasĩ · human → axu ·
tree → kesaxe · name → fi · woman → ã: `fixed_ok` true for
every seat.

## Gloss-scan candidates — 2, both adjudicated

- women → ã (95 tokens): the fixed gate seat; the lexicon
  glosses *ã* "woman | female" — the citation form seats both
  numbers, as in the model lanes.
- men → xobasĩ (62 tokens): the fixed gate seat; *xobasĩ* is
  glossed "man | male" — the same citation-form discipline.

**No lexicon-derived seat was flagged by the gloss-scan.** The
gloss-scan cannot see phrase-component seats (the English word
does appear inside the gloss phrase), so the desk ran a tier
analysis of its own: fifty-eight seats whose only support was
a component word of a multi-word gloss — or a negated or
wrong-family gloss — were GAPped in the repair tranche (see
the tranche record), the text rebuilt and re-verified.
Adjudication: PASS, with the two fixed seats disclosed exactly
as above.
