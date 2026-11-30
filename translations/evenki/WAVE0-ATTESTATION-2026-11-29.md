# Evenki lane — Wave 0 attestation pass, 2026-11-29

DRAFT — NOT PUBLISHED. Wave 0 ran before any rendering, per the
gate brief in EVENKI-SOURCE-GATE-2026-11-29.md.

## Held attested bases on the desk after Wave 0

1. **Kaikki / Wiktionary Evenki extraction (CC BY-SA)** — downloaded
   2026-11-29 from kaikki.org: 643 entries, 624 Cyrillic headwords,
   592 held after deduplication, 557 non-character entries.
   File: sources/kaikki-evenki.jsonl; parsed lexicon:
   sources/lexicon-kaikki-evenki.json; grounded key list printed as
   glossary.md (566 lines). Status per the gate: candidate-grade
   evidence only, never sole authority for a seat — each seat must
   be consistent with Myreeva 2004 / Vasilevich 1958 / Boldyrev
   2000 citation or INEL corpus attestation; unsupported seats
   fall to GAP.
2. **INEL Evenki Corpus v2.0 (Däbritz, Gusev & Stoynova, 2024;
   Universität Hamburg; CC BY-NC-SA 4.0)** — the gate's relied-upon
   open source. Lite package downloaded 2026-11-29
   (sources/evenki-2.0-lite.zip, 61,537,332 bytes); 612 TEI texts
   extracted (sources/inel-tei/). Morpheme-break/gloss harvest:
   995 transcription stems attested ≥2 times
   (sources/lexicon-inel-stems.json) — candidate-grade witness;
   span alignment is imperfect, so no seat rests on this file
   alone. Corpus scope per the gate: Northern and Southern
   dialects; no Eastern coverage stated.
3. **Gate-held forms** (from the gate report §3, ethnographic and
   dictionary-checked Glasgow witness): буга (sky, heaven, world;
   highest being), оми (soul, ethnographic record — flagged: the
   held Kaikki оми is a verb "to do/make"; soul seats flagged),
   мусун (spirit / vital force), буни (death; land of the dead
   Buni — NOT hell), Buninka (traditional devil figure — NOT the
   Qur'anic Satan).

## Attested everyday core (from the held lexicon, glosses as held)

му water; того fire; дылача / сигун sun; бега moon; дуннэ earth,
world; буга sky, heaven, world; бэе man; аси woman; куңакан child;
амин father; энин mother; ме̄ван heart; бурдук bread; тыргани /
инэӈи day; долбони night; буни death; ӈэри light; дему hunger;
уркэ door; хокто path; мо tree; ламу sea; бира / бираг river;
урэ mountain; хэгды big; умун one; дюр two; илан three.
(Full list: glossary.md.)

## GAP census carried into the build

The gate's 18 concepts stand as GAP seats (list in BUILD-SPEC.md).
Expected character, per the gate: a heavy faith-term GAP mass on a
strong everyday base. No GAP is filled by invention, and none by
import from Even, Negidal, Solon, Russian, Sakha or Buryat.

## Codepoint / macron seats

Fixed in BUILD-SPEC.md before building: Ӈ U+04C7 / ӈ U+04C8 for
/ŋ/ (Boldyrev's ң excluded); long vowels written with combining
macron U+0304; transcription-to-Cyrillic conversion rule stated.

## Disclosure that must ride in the finished book

The Russian literary standard's base dialect is moribund and the
written language is described by Grenoble as an artificial
construct that never functioned as an everyday cross-dialect norm;
it is nevertheless the schooled norm and the norm of the IBT Bible
control. Country scope: Russian Federation Cyrillic book only;
China-side Solon out of scope. INEL attribution and CC BY-NC-SA
4.0 share-alike note in the shelving record.
