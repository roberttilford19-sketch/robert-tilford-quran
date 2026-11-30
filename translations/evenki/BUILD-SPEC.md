# Evenki lane — build spec, 2026-11-29

- Lane: Evenki (evn), Russian literary standard only — the Vasilevich
  codification line (Podkamennaya Tunguska / Poligus-based form, per
  Bulatova & Grenoble 1999 and Nedjalkov 1997). Cyrillic. Northern,
  Eastern and all other dialect forms admitted only as cited variants.
  No Even (eve), Negidal, Solon, Russian, Sakha or Buryat forms as
  attestation. DRAFT — NOT PUBLISHED throughout.
- Gate: PASSED 2026-11-29 (EVENKI-SOURCE-GATE-2026-11-29.md). Bases:
  Myreeva 2004, Vasilevich 1958, Boldyrev 2000 (fact and citation
  only); INEL Evenki Corpus v2.0, CC BY-NC-SA 4.0 (relied upon, with
  attribution); UD_Evenki-GDUD CC BY-SA 4.0 (negligible weight).
- Master: master-verses.json — Robert's Locked English Master, the
  same file as the Khakas lane (sha256
  c9c0228808f847f38c4a91d964ac1cf720c331da5758f98399931c0411b426ab;
  114 surahs / 6,236 verses, order 1:1–114:6).

## Codepoint seats — FIXED before building (gate build brief)

- /ŋ/: **Ӈ U+04C7 / ӈ U+04C8** (the standard letter) throughout.
  Boldyrev's ң (U+04A3/U+04A2) is NOT used; any source form in ң is
  converted to ӈ at seating.
- Long vowels: **written, with combining macron U+0304** after the
  vowel (e.g. ме̄ван), matching dictionary/scholarly practice as
  carried in the held Kaikki forms. No precomposed long-vowel
  letters. Vowel length is phonemic; do not drop macrons.
- Transcription-to-Cyrillic conversion (forms attested only in
  Latin scholarly transcription, e.g. INEL): ā ē ī ō ū → а̄ э̄ ӣ о̄ ӯ
  (vowel + U+0304); ə → э; ŋ → ӈ; š → ш; č → ч; ž → ж; x → х;
  palatalised consonants → consonant + ь. A converted form is
  flagged in crew notes; if conversion is uncertain, the seat
  falls to GAP.

## Build alphabet (outside GAP markers)

Russian Cyrillic base (А–Я, а–я, incl. Ёё) + Ӈӈ + combining macron
U+0304. No Latin letters outside GAP markers and the fixed proper-
name seats. No ң.

## Gate law and fidelity law

- Attested forms only: seat every form by citation to Myreeva 2004,
  Vasilevich 1958, Boldyrev 2000, a named grammar, the INEL v2.0
  corpus, or the IBT Bible control (fact and citation only). Held
  desk witnesses: glossary.md (Kaikki/Wiktionary extraction, CC
  BY-SA, candidate-grade) and sources/lexicon-inel-stems.json
  (INEL transcription stems, candidate-grade). A form no citation
  supports falls to GAP — never invented.
- The 18 gate GAP concepts (messenger/prophet office, angel,
  revelation, resurrection, Last Judgment, paradise, hell, Satan,
  fasting, alms/zakat, pilgrimage, covenant, forgiveness/repentance,
  mercy as divine attribute, worship as monotheistic rite,
  temple/mosque, faith/sin as technical terms, revealed-book
  category) are held as [GAP: <english>] markers, or rendered only
  by explication from attested Evenki parts and disclosed as
  explication in crew notes.
- God seat: буга is attested (sky, heaven, world; ethnographic
  record: highest being) — seated for God with the disclosure in
  the pack note that it also means sky/world. Soul: оми in the
  ethnographic record is the soul word, but the held Kaikki entry
  оми is a verb "to do/make" — soul seats are flagged descriptive
  or GAP until a dictionary citation supports them.
- FIDELITY LAW: every verse is a full clause-by-clause translation
  of the English master verse — no clause dropped, no verse
  collapsed to concept tokens. Long verses get clause mappings in
  crew notes. Desk screen before counting a batch: exact keys,
  master order, count, no duplicates, token-ratio floor 0.35
  against the master, GAP census, retained-Latin screen (zero
  outside GAP markers/proper names), codepoint screen.
- Grain: waves of 75 verses = 3 batches of 25 (W<n>A/B/C), in
  master order, continuing 1:1 → 114:6.
- Output per crew: work/batch-<id>.json {"surah:verse": "text"}
  plus work/notes-<id>.md (clause mappings for long verses, GAP
  list, flagged seats). Draft-first, incremental writes.
- After 6,236: merge to work/build-draft.json, canonical verify,
  Purple sweep (REPORT only), shelving pack in pack/ only.
- REPOSITORY SECURITY: no git commands in
  ~/workspace/robert-tilford-quran; nothing copied into it.
  Landing is a separate desk step after all gates pass.
