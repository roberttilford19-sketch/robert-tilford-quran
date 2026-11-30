# BUILD REPORT — Faroese (fao) Quran Draft
Date: 2026-11-30 · DRAFT — NOT PUBLISHED · Build crew, Front-Door Loop lane
Lane: ~/workspace/ayah-faroese/ · Shelf and git untouched (coordinator lands).

## Result in one breath

All 6,236 master verses rendered into Faroese and verified (verify.py:
PASS — seat count 6,236 = master, seat-set equality, per-surah grid,
store = json = txt, no empty seats, no "redacted", GAP brackets balanced),
from a seat dictionary of 6,163 English→Faroese seats inverted from the
10,447-entry Kaikki/Wiktionary Faroese dump (CC BY-SA), with the gate's
fixed seats taking precedence and every unseated content word held open
as a ⟦GAP: …⟧ marker — 15,537 markers in 5,216 verses, counted, with the
full census disclosed in FLAGS-AND-GAPS-DISCLOSURE-FAO-2026-11-30.md.

## Dictionary and method

- Source downloaded: sources/kaikki-faroese.jsonl (24 MB, 10,447 entries).
- Inversion (build.py): gloss cleaning as specified in BUILD-SPEC.md;
  tier-0 (single-word gloss) candidates preferred over tier-1 (word inside
  a 2–3-word gloss), then most frequent, then first listed. Result:
  work/eng2fao.json with 6,163 seats (inversion output after the gate
  blocklist removal, with the gate's fixed seats overriding/added).
- Spot attestation confirmed in Kaikki during the build: Guð "God",
  Harrin "the Lord", eingil "angel", dómur "judgment", helviti "hell",
  sáttmáli "agreement, treaty", tempul "temple", navn "name", í "in",
  náði "mercy, grace" (not seated for mercy — the gate's fixed seat
  miskunn governs), trúgv "faith", himmal "sky, heaven", jørð "earth".

## Coverage (counted by build.py; work/build-stats.json)

- Master tokens: 139,631.
- Seated with an attested Faroese form: 100,345 (71.9%).
- Dropped closed-class function words (device D1): 22,326 (16.0%).
- Proper names kept in master form: 1,409 (1.0%); 229 distinct name forms.
- GAP markers: 15,537 (11.1% of tokens), in 5,216 of 6,236 verses (83.6%);
  1,020 verses carry no GAP marker.
- Distinct GAP terms: 2,880.
- Top 30 GAP terms (term × markers): those 1189, nor 270, whoever 232,
  made 218, sent 172, believers 159, everything 150, merciful 146,
  righteous 141, disbelieve 133, came 133, reward 120, children 113,
  hereafter 101, whomever 98, women 95, therein 92, disbelievers 91,
  guidance 87, gave 85, whatever 82, forgiving 76, surely 73, anything 73,
  torment 70, disbelieved 69, wrongdoers 67, forever 66, cannot 65,
  though 57. Full census: FLAGS disclosure file.

## Devices used (all disclosed in BUILD-SPEC.md and glossary.md)

D1 closed-class drop incl. zero copula; D2 citation forms only;
D3 master word order, no added words; D4 English lemma fallback for
lookup only; D5 proper names in master form, with a hand-curated epithet
exclusion list (29 words) so divine epithets seat or GAP instead of
passing silently as "names".

## Seats that could not be grounded

- **Beneficent / Merciful (Basmalah and throughout):** no attested Faroese
  adjective in Kaikki (full gloss search: zero hits for merciful,
  beneficent, compassionate, gracious); the gate gives only the noun
  miskunn. GAP'd everywhere (merciful ×146, beneficent ×20; both counts
  include the 1:1 Basmalah markers).
  Basmalah seated as "Í navni Guð, ⟦GAP: beneficent⟧, ⟦GAP: merciful⟧" —
  í and navni Kaikki-attested (navni from the forms table of navn), Guð
  the fixed gate seat. The unapproved form named in the tasking was not used.
- **mosque / mosques (×20):** held GAP per the gate/tasking although
  Kaikki attests the loan moska, gloss "mosque". Recorded as a candidate
  for the coordinator's ruling; not seated.
- **Gate fixed seats not present in Kaikki** (seated on the gate's own
  attestation, which drew on the wider named stack): miskunn, paradís,
  fyrigeving, fasta, ølmusa, profetur, boðberi, umvending, uppreisn,
  skriftin; bøn is in Kaikki only in its homonym sense "bean" and is
  seated for prayer on the gate's attestation. opinbering is in Kaikki
  only as the book name "Apocalypse". These seats rest on the gate
  report, not on Kaikki, and are flagged here in the same breath.
- **āya double sense, kufr/kāfir pair, ṣalāt/zakāt distinctions:** held
  open per the gate; see glossary.md.
- **High-frequency honest GAPs:** past-tense and derived forms the small
  Kaikki Faroese dump does not gloss (made, sent, came, gave), abstract
  nouns (reward, guidance, torment), and the believer/disbeliever family
  (believers ×159, disbelievers ×91, disbelieve ×133, disbelieved ×69)
  for which no attested seat exists in the source. No form was invented
  to fill any of them (Chukchi precedent: a disclosed skeleton is a
  lawful lane outcome).

## Deliverables in the lane

quran-fao.json, quran-fao.txt, verses-store.json (all 6,236 verses);
ayah-companion-manuscript-FAO.md (front matter carries DRAFT — NOT
PUBLISHED, the GAP census, the Christian-register disclosure, and the
method in the same passage as the title matter); BUILD-SPEC.md;
LICENCES-RECORDED-2026-11-30.md; glossary.md;
FLAGS-AND-GAPS-DISCLOSURE-FAO-2026-11-30.md (full census by term);
build.py, gen_docs.py, verify.py (verify run: PASS, output in this
report); work/eng2fao.json and work/build-stats.json.

## Open items for the coordinator

1. Independent Faroese checker not yet secured (gate reservation 4) — the
   checker gate cannot be claimed at landing without one.
2. Ruling candidate: mosque → moska (Kaikki-attested) would clear 20
   markers; held GAP here per the gate.
3. Repair waves will be needed for the top GAP families (believer/
   disbeliever, past-tense verb seats) if a fuller licensed dictionary
   (e.g. FLAN ravnlex/islex components, CC BY / CC BY-SA at the gate) is
   admitted as a second source.
