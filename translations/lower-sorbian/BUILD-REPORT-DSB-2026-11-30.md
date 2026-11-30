# BUILD REPORT — Lower Sorbian (dsb) Quran Draft
Date: 2026-11-30 · DRAFT — NOT PUBLISHED · Build crew, Front-Door Loop lane
Lane: ~/workspace/ayah-lower-sorbian/ · Shelf and git untouched (coordinator lands).

## Result in one breath

All 6,236 master verses rendered into Lower Sorbian and verified
(verify.py: PASS — seat count 6,236 = master, seat-set equality,
per-surah grid, store = json = txt, no empty seats, no "redacted",
GAP brackets balanced), from a seat dictionary of 1,773
English→Lower Sorbian seats inverted from the 3,697-entry
Kaikki/Wiktionary Lower Sorbian dump (CC BY-SA), with the pre-build
verification's fixed seats taking precedence and every unseated
content word held open as a ⟦GAP: …⟧ marker — 36,779 markers in
6,076 verses, counted, with the full census disclosed in
FLAGS-AND-GAPS-DISCLOSURE-DSB-2026-11-30.md. This is a deep skeleton:
the licensed bulk base for Lower Sorbian is a 3,697-entry extract
(the Galician lane's held 212,988 entries), and the census says so
rather than hiding it.

## Pre-build verification (the gate's §3 caveat and §7 reservations 2–3, executed before building)

The gate required each of the 17 faith headwords verified directly
in the DNW / NDW, with re-grading of any that failed. Full record:
PRE-BUILD-VERIFICATION-DSB-2026-11-30.md. Outcome: 16 of 17 seated
on verified forms — God and pósoł (messenger/apostle, one form for
both) dump-verified; 14 rows seated on DNW citation (profet,
wuzjawjenje, zmilnosć, wusud, paradiz, hela, janźel, satan,
módlitwa, spót, wołomužna, putnikowanje, górjejstawanje,
pśemódlenje); pilgrimage upgraded from the gate's scout-level GAP
on direct DNW verification (putnikowanje), its ḥajj distinction held
open; **covenant dropped to GAP** — the one failure — because the
DNW's Bund entries carry only union/bundle senses and no licensed
source glosses a Lower Sorbian word "covenant". The four
distinction-GAPs (Allāh, ṣalāt, zakāt, ḥajj) stand as the gate held
them. The Basmalah is seated whole from DNW-attested forms — "W
mjenju Boga, dobrotny, zmilny" — the phrase, the genitive and both
epithet adjectives each verified in the dictionary of record.

## Dictionary and method

- Source downloaded: sources/kaikki-lower-sorbian.jsonl (8.05 MB,
  3,697 entries — 1,922 nouns, 740 verbs, 535 adjectives, and 1,879
  entries carrying form-of senses the method does not seat).
- Inversion (build.py): gloss cleaning as specified in
  BUILD-SPEC.md; form-of senses never yield seats; pos "num"
  included (the Faroese "six" lesson); tier-0 (single-word gloss)
  candidates preferred over tier-1 (word inside a 2–3-word gloss),
  then most frequent, then first listed. Result: work/eng2dsb.json
  with 1,773 seats (inversion output with the blocklist removed and
  the fixed seats overriding/added).
- Spot attestation confirmed in the dump during verification: Bog
  "God", bog "god", kněz "lord", pósoł "messenger; Apostle;
  apostle", njebjo "heaven", mošeja "mosque", swěty "holy", knigły
  "book", słowo "word".

## Coverage (counted by build.py; work/build-stats.json)

- Master tokens: 139,631 (pipeline count, excluding the fixed 1:1).
- Seated with an attested Lower Sorbian form: 78,959 (56.5%).
- Dropped closed-class function words (device D1): 22,326 (16.0%).
- Proper names kept in master form: 1,551 (1.1%); 256 distinct name
  forms (the surplus over the Galician lane's 211 is a function of
  the smaller seat dictionary and is named for the checker).
- GAP markers: 36,779 (26.3% of tokens), in 6,076 of 6,236 verses
  (97.4%); 160 verses carry no GAP marker.
- Distinct GAP terms: 4,745.
- Top 30 GAP terms (term × markers): them 2,218, not 1,671, those
  1,189, him 1,049, said 774, us 451, believe 414, upon 279, among
  278, nor 270, except 269, whoever 232, these 223, away 218, made
  218, punishment 207, most 188, truth 181, given 172, sent 172,
  against 164, than 158, created 157, whom 155, used 149, wills 145,
  revealed 141, nothing 136, disbelieve 133, came 133. Full census:
  FLAGS disclosure file.

## Devices used (all disclosed in BUILD-SPEC.md and glossary.md)

D1 closed-class drop incl. zero article and zero copula; D2 citation
forms only (the fixed Basmalah the one named exception, composed of
DNW-attested forms); D3 master word order, no added words; D4
English lemma fallback for lookup only; D5 proper names in master
form, with a hand-curated epithet exclusion list (33 words, carried
from the Faroese/Galician builds — same master; the list's count is
corrected here from the 32 first written, on the independent
checker's recount) so divine epithets
seat or GAP instead of passing silently as "names".

## Seats that could not be grounded

- **Covenant:** no Lower Sorbian headword glossed "covenant" in the
  dump; DNW Bund gives union/bundle/waistband only. Held GAP (21
  tokens) under gate reservation 3; zwězk (union) named and NOT
  seated.
- **The pronoun and negation GAP families:** them ×2,218, not
  ×1,671, those ×1,189, him ×1,049, us ×451 — the dump's pronoun and
  negation forms live in form-of senses and determiner entries the
  citation-form method does not seat for these English words; no
  form was invented to fill them. (The seated text does carry
  attested pronouns where the inversion found them — wón, wóni,
  jogo, naš and kin ride ordinary seats.)
- **The believe family:** believe ×414, disbelieve ×133 GAP — no
  citation-gloss seat for the verb family was verified in the
  licensed base (the believer adjective wěrjecy is DNW-verified and
  seated as a fixed seat; the verb was not stretched from it).
- **High-frequency honest GAPs:** past-tense and derived forms the
  citation-form device cannot reach (said ×774, made ×218, sent
  ×172, came ×133, given ×172 — their citation verbs seat where the
  base holds them), abstract nouns (punishment ×207, truth ×181),
  and the whoever/whom pair (×387 combined).

## Deliverables in the lane

quran-dsb.json, quran-dsb.txt, verses-store.json (all 6,236 verses);
ayah-companion-manuscript-DSB.md (front matter carries DRAFT — NOT
PUBLISHED, the base-size statement, the GAP census, the
Christian-register disclosure, and the method in the same passage as
the title matter); BUILD-SPEC.md;
PRE-BUILD-VERIFICATION-DSB-2026-11-30.md;
LICENCES-RECORDED-2026-11-30.md; glossary.md;
FLAGS-AND-GAPS-DISCLOSURE-DSB-2026-11-30.md (full census by term);
build.py, gen_docs.py, verify.py (verify run: PASS, output in this
report); work/eng2dsb.json and work/build-stats.json; work/
dnw-verify.json and work/dnw-verify2.json (the DNW citation record).

## Open items for the coordinator

1. Independent Lower Sorbian checker not yet secured (gate §5: the
   checker pool is institutionally strong on paper, thin in
   practising speakers) — the checker crew for this lane was tasked
   separately by the coordinator; its check is a text-as-built audit,
   not a native pass, and the pack note must say so.
2. The checker's wrong-sense hunt is expected to name repair-wave
   items: a gloss-inversion skeleton seats some attested headwords
   for the wrong English sense, and the build sample already shows
   candidates at 1:2 and 1:4 ("of" rendering as inženjerski), 1:6,
   and 2:255 ("great" as chrust) for the checker to adjudicate
   token-by-token — the build crew names them as candidates, not
   findings.
3. Repair waves will be needed for the top GAP families (pronouns,
   negation, the believe family, past-tense seats) if the lane later
   admits a forms-table device amendment or a second licensed
   source, as in the Faroese and Galician lanes' open items.
