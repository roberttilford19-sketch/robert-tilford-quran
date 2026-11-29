# Central Siberian Yupik lane — build specification (fixed 2026-11-28)
Master of record: Locked English Master (MD5
ecc5b8e2848e5044186b7ad82bed9f4e); verse texts in master-verses.json
(114 surahs, 6,236 verses, verified against the Master).
Language: Central Siberian Yupik, ISO 639-3 ess. NOT esu, NOT ynk,
NOT ale — any form traced to those languages is a fence breach.
Norm: ANLC Latin orthography (Badten et al. 2008; Jacobson 2001),
St. Lawrence Island centre. Cyrillic edition: not in this build.
## Gate law (binding on every batch)
1. Attested forms only, from: sources/index-en-ess.json (Badten et
   al. 2008 index, fact/citation), sources/form-inventory.json,
   sources/corpus-freq.json (CC BY-NC corpus), the dictionary text
   files in sources/. Every Yupik word must decompose into an
   attested base + attested postbases + attested inflection.
2. No attested form -> GAP marker ⟦GAP: term⟧. Never invent a word,
   never borrow from esu/ynk/ale, never seat machine translation.
3. Descriptive renderings built transparently from attested bases
   are permitted and must be flagged in the batch notes.
4. Fidelity: every clause of the Master verse carried; long verses
   checked clause by clause; nothing dropped (the Veps lesson).
5. Retained-English screen before return: no English word may stand
   in a verse except Master proper names and GAP markers.
6. Never print "redacted"; render surrounding sense at the six
   Master placeholder seats and flag them.
7. 1:1 seat: build from Ataneghpak (God) + ateq (name) + the
   flagged Mercy seat (aqniima-/nanglleg- family); flag the exact
   construction in notes for desk verification.
Output per batch: work/batch-X.json {"S:V": "text"} covering exactly
the batch range, plus work/notes-X.md (GAP log, flagged seats,
fidelity self-check over long verses, retained-English self-screen
result, unsure seats).
