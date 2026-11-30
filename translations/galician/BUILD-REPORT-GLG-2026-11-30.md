# BUILD REPORT — Galician (glg) Quran Draft
Date: 2026-11-30 · DRAFT — NOT PUBLISHED · Build crew, Front-Door Loop lane
Lane: ~/workspace/ayah-galician/ · Shelf and git untouched (coordinator lands).

## Result in one breath

All 6,236 master verses rendered into Galician (RAG/ILG official norm)
and verified (verify.py: PASS — seat count 6,236 = master, seat-set
equality, per-surah grid, store = json = txt, no empty seats, no
"redacted", GAP brackets balanced), from a seat dictionary of 14,032
English→Galician seats inverted from the 212,988-entry Kaikki/Wiktionary
Galician dump (CC BY-SA), with the pre-build verification's fixed seats
taking precedence and every unseated content word held open as a
⟦GAP: …⟧ marker — 7,593 markers in 3,919 verses, counted, with the full
census disclosed in FLAGS-AND-GAPS-DISCLOSURE-GLG-2026-11-30.md.

## Pre-build verification (the gate's reservation 5, executed before building)

The gate required each of the 17 faith headwords verified directly in
DRAG and Wiktionary/Kaikki, with re-grading of any that failed. Full
record: PRE-BUILD-VERIFICATION-GLG-2026-11-30.md. Outcome: 13 faith
seats dump-verified (the gate's partials for messenger/apostle and its
tradition-level grades for covenant, judgment, paradise, hell and
fasting all upgraded to direct attestation — mensaxeiro, apóstolo,
avinza, xuízo, paraíso, inferno, xaxún); 3 seated on DRAG citation
(revelación, misericordia, resurrección — DRAG headwords verified at
academia.gal, resurrección in the exact religious sense); Satan rides
the proper-name rule (no Satanás verified in either source). The four
distinction-GAPs (Allāh, ṣalāt, zakāt, ḥajj) stand as the gate held
them. The Basmalah's two epithet adjectives, absent from the dump
entirely, were seated on DRAG citation (bondadoso, clemente) under the
gate's form-by-form fair-use method for religious vocabulary — so 1:1
reads "En nome de Deus, bondadoso, clemente" with no GAP marker, a
contrast with the Faroese Basmalah that is grounded, not glossed over:
the Galician dictionary of record attests the adjectives; the Faroese
base did not.

## Dictionary and method

- Source downloaded: sources/kaikki-galician.jsonl (265 MB, 212,988
  entries — of which 188,902 are verb entries, mostly paradigms).
- Inversion (build.py): gloss cleaning as specified in BUILD-SPEC.md;
  form-of senses never yield seats; pos "num" included (the Faroese
  "six" lesson); tier-0 (single-word gloss) candidates preferred over
  tier-1 (word inside a 2–3-word gloss), then most frequent, then first
  listed. Result: work/eng2glg.json with 14,032 seats (inversion output
  with the blocklist removed and the fixed seats overriding/added).
- Spot attestation confirmed in the dump during verification: Deus
  "God (in a Christian context)", profeta "prophet", mensaxeiro
  "messenger; courier", anxo "angel", xuízo "judgement", paraíso
  "paradise, heaven", inferno "hell", oración "prayer", xaxún "fast,
  fasting", esmola "alms, almsgiving", avinza "agreement, covenant",
  romaxe "pilgrimage", mesquita "mosque", sinal "sign, portent, omen",
  crer "to believe", ceo "sky, heaven", terra "soil, earth".

## Coverage (counted by build.py; work/build-stats.json)

- Master tokens: 139,631.
- Seated with an attested Galician form: 108,347 (77.6%).
- Dropped closed-class function words (device D1): 22,326 (16.0%).
- Proper names kept in master form: 1,349 (1.0%); 211 distinct name forms.
- GAP markers: 7,593 (5.4% of tokens), in 3,919 of 6,236 verses (62.9%);
  2,317 verses carry no GAP marker.
- Distinct GAP terms: 1,569.
- Top 30 GAP terms (term × markers): whoever 232, sent 172, righteous
  141, came 133, every 133, hereafter 101, whomever 98, women 95,
  therein 92, disbelievers 91, guidance 87, gave 85, none 75, surely 73,
  indeed 73, anything 73, forever 66, cannot 65, men 62, though 57,
  astray 55, yourselves 52, anyone 49, brought 47, grace 46, woe 44,
  righteousness 41, found 41, inform 40, seen 40. Full census: FLAGS
  disclosure file.

## Devices used (all disclosed in BUILD-SPEC.md and glossary.md)

D1 closed-class drop incl. zero article and zero copula; D2 citation
forms only; D3 master word order, no added words; D4 English lemma
fallback for lookup only; D5 proper names in master form, with a
hand-curated epithet exclusion list (29 words, carried from the Faroese
build — same master) so divine epithets seat or GAP instead of passing
silently as "names".

## Seats that could not be grounded

- **Satan:** no Galician headword verified in the dump (devil → demo,
  diaño only) and Satanás not confirmed as a DRAG headword by the
  verification extraction. The master's form rides under D5 (55 tokens).
  Recorded as a candidate for a future ruling or a fuller DRAG pass,
  not seated.
- **The disbeliever family:** disbelievers ×91, disbelieve and kin
  GAP — the dump attests infiel (unfaithful/infidel) but no verified
  verb-family seat; nothing was coined (compare the Faroese lane's
  identical honest GAP family).
- **High-frequency honest GAPs:** past-tense and derived forms the
  citation-form device cannot reach (sent ×172, came ×133, gave ×85 —
  their citation verbs seat: send, come, give ride the inversion),
  irregular plurals (women ×95, men ×62), abstract nouns (guidance
  ×87, righteousness ×41, grace ×46), and the whoever/whomever pair
  (×330 combined). No form was invented to fill any of them.
- **Norm-mixing caution:** the Wiktionary base carries isolated
  reintegrationist spellings (the dump itself flags entries
  "reintegrationist spelling of…"). All fixed seats are RAG/ILG
  official-norm forms; the independent checker is tasked with a norm
  scan of the built text, whose result rides in the pack note.

## Deliverables in the lane

quran-glg.json, quran-glg.txt, verses-store.json (all 6,236 verses);
ayah-companion-manuscript-GLG.md (front matter carries DRAFT — NOT
PUBLISHED, the norm statement, the GAP census, the Christian-register
disclosure, and the method in the same passage as the title matter);
BUILD-SPEC.md; PRE-BUILD-VERIFICATION-GLG-2026-11-30.md;
LICENCES-RECORDED-2026-11-30.md; glossary.md;
FLAGS-AND-GAPS-DISCLOSURE-GLG-2026-11-30.md (full census by term);
build.py, gen_docs.py, verify.py (verify run: PASS, output in this
report); work/eng2glg.json and work/build-stats.json.

## Open items for the coordinator

1. Independent Galician checker not yet secured (gate reservation 6) —
   the checker gate cannot be claimed at landing without one; the
   checker crew for this lane was tasked separately by the coordinator.
2. The checker's wrong-sense hunt and norm scan are expected to name
   repair-wave items (a gloss-inversion skeleton seats some attested
   headwords for the wrong English sense; the build sample already
   shows candidates at 1:2, 1:6 and 2:11 for the checker to adjudicate
   token-by-token — the build crew names them as candidates, not
   findings).
3. Repair waves will be needed for the top GAP families (past-tense
   verb seats, whoever/whomever, the disbeliever family) if the lane
   later admits a forms-table device amendment or a second licensed
   source, as in the Faroese lane's open items.
