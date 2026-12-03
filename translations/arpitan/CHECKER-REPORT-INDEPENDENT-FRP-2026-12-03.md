# INDEPENDENT CHECKER REPORT — Arpitan (frp) Quran Draft
Date: 2026-12-03 · DRAFT — NOT PUBLISHED · Checker: independent checker pass (built none of this text; its script, work/checker.py, imports nothing from build.py and recomputes every figure from the master, the built text, and the sources, re-parsing the Apertium .dix with its own code)
Lane: ~/workspace/ayah-arpitan/ · No verse text edited by the checker; repairs were applied afterwards by the repair tranche recorded separately.

## Verdict: PASS WITH ITEMS

The structure is exact on every recomputed figure: no missing or
extra seat, the seat dictionary's fixed seats traced to Apertium .dix
pairs (89 of 90 traced by the checker's own parse, the 90th — god→Diô
— traced on adjudication below), the ruled GAP seat (hajj ×7)
rendering as a marker, and no invented Arpitan form anywhere in the
built text (Purple sweep, companion report: 2,847 distinct built
tokens, every one traced to a seat value or adjudicated as a master
name-form or an apostrophe fragment of an attested seat form, 0
inventions). What kept this from a clean pass is sense quality in the
composed seat layer: a family of French-bridge accidents — most
seriously **they→y** (2,833 rendered tokens; y is the adverb "there")
and **that→ceti** (1,190; a demonstrative seated for the
complementiser) — together with homonym and tier accidents in the
verb seats (saw→rèssiér via scier "to saw wood", spoke→rè via rai
"wheel spoke", made→fotu via foutu, a vulgar seat removed whole,
women→bâsco via a "Basque women" gloss accident, children→engence
via engeance, a pejorative). Those are repair-tranche defects of
individual seats, not structural failures; the tranche has since been
applied (TRANCHE-REPAIR-RECORD-FRP-2026-12-03.md: 5 seats GAPped, 56
reseated, every reseat machine-traced to a both-direction .dix pair,
0 trace failures) and the post-repair text re-verified PASS.

**What this check covers and does not cover, stated plainly.** This
checker recomputed the draft's structure, counts, GAP census, fixed
seats and attestation from its own scripts against the master and the
sources, traced every seated pair through its attestation path
(fixed → .dix pair; composed → English gloss in the Kaikki-French
headword's own glosses AND the Arpitan form in the checker's own
.dix parse; direct → English gloss in the Kaikki frp headword's own
glosses), and read a verse sample clause-by-clause against the
master. This checker is **not a native Arpitan reviewer**: sense
judgements rest on the sources' own glosses and the gate record, not
on native intuition. Native-speaker review remains unsecured on the
record (gate §6 names the checker pool, split by the orthography
dispute; none has been approached, and no approach is authorised by
this report). No landing may claim it. There is **no Bible control**
for this lane (gate §4), so no control-text comparison was possible;
religious vocabulary was checked against dictionary attestation only.

## 1. Structural recomputation (own scripts; the lane's verify.py was not used)

- Seat count: master 6,236; quran-frp.json 6,236; verses-store.json 6,236.
- Seat-set equality both directions: 0 missing, 0 extra, for json vs
  master and store vs master. Store = json content-identical.
- Per-surah grid: all 114 surahs match the master exactly; first seat
  1:1 ("dens lo nom de Diô, benfesant, misèricordiox."), last seat
  114:6. quran-frp.txt: 6,236 parsed seats, 0 content differences
  (lane verify.py, corroborated). Manuscript = JSON at every one of
  the 6,236 seats (checker extraction of the manuscript's verse
  lines, 0 differences).
- Empty seats: 0. Seats containing "redacted": 0. GAP bracket balance:
  0 imbalances across all 6,236 verses.
- Basmalah: 1:1 reads exactly the fixed form grounded in the
  pre-build verification. Surah 9 carries no Basmalah, matching the
  master. 27:30 renders the quoted Basmalah through the ordinary
  pipeline to the same forms ("dens nom de Diô benfesant
  misèricordiox").
- Post-repair figures (recomputed after the tranche): seated 104,429
  master tokens; dropped closed-class (device D1) 22,326; proper
  names kept 1,140 tokens / 194 distinct forms; seat dictionary
  work/eng2frp.json holds 4,040 seats (100 fixed, 3,482 composed,
  402 direct Kaikki, 56 repair reseats).
- Arabic check: not applicable to this lane's master pattern and not
  claimed — the lane's master-verses.json carries the Locked English
  Master only (the Walloon pattern); there is no Arabic seat in it to
  compare.

## 2. GAP census recomputed — matches the disclosure

- Post-repair recount: **11,720** markers in **4,588** verses;
  distinct GAP terms **1,318**. The pipeline census (build-stats.json)
  agrees exactly (the Basmalah in this lane carries no GAP epithets —
  both adjectives passed the pre-build pass — so no +2 explanation is
  needed, unlike the model lane). Pre-repair census: 8,723 markers
  in 4,137 verses.
- Top GAP terms recomputed (post-repair): they 2,833, that 1,190,
  those 1,189, among 278, these 223, any 154, disbelieve 133,
  hereafter 101, whomever 98, therein 92. Identical to the build's
  top 30.

## 3. Attestation tracing

- Fixed seats: 89 of 90 traced by the checker's own .dix parse to a
  pair for the seat's French equivalent. The 90th, **god→Diô**, is
  traced on adjudication: the checker's lookup used lowercase dieu
  (→diô); the seated form Diô is the pair for capitalised Dieu
  (Dieu→Diô, both-direction, sighted in the .dix parse), i.e. the
  divine-name form of the same attested word. Not a defect.
- Composed and direct seats: pre-repair, 4,026 of 4,027 seats traced
  through their attestation paths; the single untraced seat was
  god→Diô (above). Post-repair, the checker's narrow trace flags the
  56 repair reseats (its repair-reseat route checks Kaikki frp
  glosses only); each reseat was separately machine-traced to a
  both-direction .dix pair for its named French bridge — 56 of 56,
  0 failures — and the five GAPped seats render as markers.
- The judgment noun: the composed layer seated **arrét** via French
  arrêt (a court's ruling; arrêt→arrét, both-direction). Adjudicated
  KEEP with disclosure (glossary.md): the pre-build pass GAPped only
  the jugement route, and arrêt carries the judicial sense the
  master uses.

## 4. Ruled GAP seats and distinction seats

- ⟦GAP: hajj⟧ ×7 verified in the text — the ḥajj distinction carried
  in a GAP seat by the gate's ruling. The remaining blocklist
  (salat, zakat, aya, kufr, kafir) is inert: 0 master tokens each.
- The five distinction seats (Allah, ṣalāt, zakāt, ḥajj, rasūl) stand
  open as distinctions, disclosed in the manuscript front matter and
  the glossary; the generic senses seat the attested forms verified
  in the pre-build pass.
- Satan rides the proper-name rule on the .dix attestation
  (Satan→Satan), disclosed in the glossary with the Walloon
  difference stated.

## 5. Fidelity sample

Verses 1:1, 1:2, 1:4, 2:2, 2:255, 9:1, 19:35, 27:30, 49:13, 112:1,
114:6 were read clause-by-clause against the master. **No dropped
clause, no added clause, and no meaning reversal was found in any of
them at clause level.** Negations survive (pas, passim; 2:2 "no
doubt" → "nan dôbte"; 2:255 "no god except He" → "nan Diô fôr il…").
Two disclosed-device consequences:

- **19:35 (device D1, disclosed):** the imperative "Be" is dropped
  because "be" sits on the copula drop list.
- **Name-rule keeps in English dress:** "Well-Experienced" at 49:13
  rides through as a name under device D5, while the epithet
  exclusion list GAPs "all-knowing" beside it. Disclosed.
- Sample seats verified attested, not counted as items: 1:2
  louange a Diô sègnor de mondo; 2:255 somelyér (somnoler), trôno
  (trône), prèsèrvacion (préservation), fôr (hors, "except");
  49:13 mâcllo/femèla pair for male/female.

## 6. Items carried forward (PASS WITH ITEMS — confined repair tranche, most serious first)

All items are **token-verified wrong-sense seats** in the composed
layer (French-bridge gloss accidents), disposed in
TRANCHE-REPAIR-RECORD-FRP-2026-12-03.md (5 GAPs, 56 reseats; diff
confined to exactly 5,021 verses; GAP markers 8,723 → 11,720):

1. **they→y — 2,833 tokens.** y is the adverb "there"; French ils
   has no .dix entry as parsed. Repair: GAP.
2. **that→ceti — 1,190 tokens.** A demonstrative seated for the
   complementiser. Repair: GAP.
3. **said→lo-dit — 774 tokens.** ledit is "the aforesaid" (adjective).
   Repair: reseat to dére (lemma family of say).
4. **among→chiéz — 278 tokens.** chez is "at the place of". GAP.
5. **made→fotu — 218 rendered tokens (lemma family).** Via foutu —
   vulgar; removed whole. Repair: reseat to fâre (faire).
6. **saw→rèssiér, spoke→rè, become→fâre, women→bâsco,
   children→engence, it/them/their/he pronoun family, but→que,
   indeed→ben** and the verb-seat family listed in the repair
   record — each reseated to the plain attested pair named there,
   or GAPped where no attested alternative exists (she, indeed).

Carried open, not repaired (no attested alternative in the base):
the demonstrative class (those ×1,189, these ×223), any ×154, the
disbelieve family (×293 across its forms; croire→crêre seats
believe, and no attested negative compound exists), hereafter ×101,
and the fear two-sense seat (pouer, the noun, kept for the dominant
fixed phrase "no fear"; the verb craindre→crendre is attested and
the seat is named for the Audit Wave).
