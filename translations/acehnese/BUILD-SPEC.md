# BUILD SPEC — Acehnese (ace) Quran Draft

**Status: DRAFT — NOT PUBLISHED.** Lane run under the Front-Door
Loop on the source gate's PASS WITH RESERVATIONS
(ACEHNESE-SOURCE-GATE-2026-12-03.md) and the Pipeline Landing
Authorization. Built 2026-12-03.

## Inputs

- **Locked English Master** — `master-verses.json`, 6,236 verses,
  copied unchanged from the model lanes (md5
  5924f3665f432749cd9f4eda7caf83e7; manuscript SHA-256
  54c2ae29f690d0750875b3fa2481c0d7350d065638fd51d462750f7f39d171aa).
- **Kaikki/Wiktionary Acehnese dump** — `sources/kaikki.org-dictionary-Acehnese.jsonl`,
  661 entries, 708,763 bytes, sha256
  c6749d2eb2c6893e622557844b4fc46b149bda30393bd7ec7211294a019f8fce.
  The lane's bulk lexical stock (CC BY-SA) — a cross-check lexicon
  per the gate, never sole authority for a contested seat. The
  dictionary of record (Daud & Durie 1999, online edition
  CC BY-SA 4.0), van Langen (1889), the grammars, the 1997 Acehnese
  Bible and the Mahjiddin Jusuf Qur'an translation are fact-and-
  citation only; no seat rests on the wording of any existing
  translation.

## The norm seat

**Mainstream North Aceh-based standard Acehnese, modern Latin
orthography** — as settled in the gate record (§5). Jawoe is a
heritage script seat, not the build seat; van Langen's Dutch-era
spellings are never copied as modern forms; Malay/Indonesian and
sister-Chamic forms never seat as Acehnese.

## Method (the lane pattern, unchanged)

The dump is inverted into an English→Acehnese seat dictionary
(single-word glosses preferred; citation/headword forms only;
`form-of` senses never yield seats; paradigm glosses never yield
seats; pos "num" entries are NOT skipped). The master is rendered
word by word in master word order. Devices, all disclosed on the
face of the manuscript: **D1** closed-class drop (articles and
copula/auxiliaries); **D2** citation forms only; **D3** master word
order; **D4** lemma fallback for lookup only; **D5** proper names
kept in master form (hand-curated epithet exclusion list carried
from the model lanes, disclosed in `glossary.md`); Satan excepted
from D5 — it GAPs.

## Fixed seats (verified in PRE-BUILD-VERIFICATION-ACE-2026-12-03.md)

- **god → Allah** — the gate's PARTIAL attestation (running
  religious text; *Po teu Allah* in the 1997 Bible). Disclosed as
  partial on the face, in the glossary and in the flags disclosure.
  The dump carries no Allah headword; no form was improvised, and
  the Allah/God distinction is never coined.
- **prophet(s) → nabi, messenger(s) → rasui** — the gate's FULLY
  attested faith seats (1997 Bible contents and text).
- **prayer(s) → seumayang** — the gate's FULLY attested faith seat
  (Daud & Durie thesaurus §10c, *ie seumayang*); its exact ṣalāt
  scope is disclosed as a build-time attestation question.
- **name → nan, earth → bumoe, sun → mata uroe, who → soe,
  we → geutanyoe, you → gata, i → ulôn, all → banmandum,
  water → ië, man → ureueng** — gate-attested everyday seats.
- **of — GAP.** No attested genitive seat was taken on this record.
  Blocked in the build.
- **Basmalah (1:1)**: "ngön nan Allah, ⟦GAP: beneficent⟧,
  ⟦GAP: merciful⟧" (*ngön*, "with/and", is a dump headword).

## GAP policy (never invented)

- The gate's faith GAPs and unseated partials are blocked in the
  build (GAP_BLOCK): revelation(s), mercy, merciful, beneficent,
  judgment, judge, paradise, hell, heaven(s), angel(s), alms,
  pilgrimage, resurrection, covenant, worship(s), satan, fasting,
  fast, apostle(s) — plus the distinction seats salat, zakat, aya,
  kufr, kafir (blocked so no future master change can seat them by
  accident) and the genitive of.
- The gate's five everyday GAPs are likewise blocked (Reservation
  3): many, fish, leaf, dog, tree.
- Dump-attested candidates ceuruga (paradise/heaven), puasa
  (fasting), haji (hajj), eungkôt (fish), ôn (leaf), asèe (dog),
  bak/kayèë (tree) are NOT seated: the gate's standing conditions
  require seat-by-seat attestation from Daud & Durie before those
  seats are taken. Named for the Audit Wave in the build report,
  glossary and flags disclosure.
- Any English word with no attested seat renders as ⟦GAP: word⟧.
  Nothing is borrowed from Malay, Indonesian, Arabic or any sister
  Chamic language to fill a GAP.

## Gate sequence (all must pass before landing)

1. Build (`build.py`) → `quran-ace.json`, `quran-ace.txt`,
   `work/eng2wa.json`, `work/build-stats.json`.
2. Canonical verify (`verify.py`): 6,236 seats = master; seat-set
   equal; per-surah grid equal; store = json = txt; no empty seats;
   no "redacted"; GAP brackets balanced.
3. Independent checker (`work/checker.py`) — imports nothing from
   the build; re-derives structure and GAP census; gloss-scan for
   wrong-sense candidates; adjudication.
4. Purple sweep (`work/purple.py`) — report-only; every rendered
   token must trace to the master, the seat dictionary, or the
   GAP/name rules; candidates adjudicated to zero inventions.
5. Landing under the PLA: shelf folder `translations/acehnese/`,
   MANIFEST with per-file bytes and sha256, commit and push.

## Outputs

`quran-ace.json` · `quran-ace.txt` · `verses-store.json` ·
`ayah-companion-manuscript-ACE.md` · the lane doc set (README,
glossary, licences, pre-build verification, build report, checker
report, purple sweep, tranche record, flags disclosure, pack note).
