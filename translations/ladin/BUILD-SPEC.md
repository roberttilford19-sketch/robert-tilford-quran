# BUILD SPEC — Ladin (lld) Quran Draft

**Status: DRAFT — NOT PUBLISHED.** Lane run under the Front-Door
Loop on the source gate's PASS WITH RESERVATIONS
(LADIN-SOURCE-GATE-2026-11-30.md) and Robert's ruling of 2026-12-03
(07:52 CST) seating the norm. Built 2026-12-03.

## Inputs

- **Locked English Master** — `master-verses.json`, 6,236 verses,
  copied unchanged from the model lanes (md5
  5924f3665f432749cd9f4eda7caf83e7; manuscript SHA-256
  54c2ae29f690d0750875b3fa2481c0d7350d065638fd51d462750f7f39d171aa).
- **Kaikki/Wiktionary Ladin dump** — `sources/kaikki.org-dictionary-Ladin.jsonl`,
  6,155 entries, 7,384,848 bytes, sha256
  205fc89ba4729846b44a49d1209b4aad1f1722a8813405d5de7e5851d29ebc2c
  (receipt: `sources/RECEIPT-kaikki-ladin.txt`). The lane's sole bulk
  lexical source: it is the only open Ladin stock that carries
  glosses. The CC-BY Micurà de Rü spellchecker wordlists carry forms
  without glosses and cannot seat a word to a meaning; the
  in-copyright dictionaries (SPELL DLS 2002, Mischì 2021, VLL 2020)
  are fact-and-citation only, and no seat rests on their wording.
- **Scouting and gate records** —
  `~/workspace/goals/endangered-language-quran-translations/hidden_files/CANDIDATE-BRIEF-LADIN.md`
  (2026-11-27), `LADIN-SOURCE-GATE-2026-11-30.md`,
  `LADIN-PREP-2026-12-03.md`.

## The norm seat (the ruling is the ground)

**Ladin Dolomitan (SPELL)** — Robert's ruling of 2026-12-03
(07:52 CST), Option A of the prepared seat paper. Carried honestly
on the face: Dolomitan is a constructed standard, little used in
daily life; the valley varieties are what speakers write; the bulk
seat stock is variety-mixed in the source itself (see the manuscript
front matter and the flags disclosure).

## Method (the lane pattern, unchanged)

The dump is inverted into an English→Ladin seat dictionary
(single-word glosses preferred over multiword-gloss fragments;
citation/headword forms only; `form-of` senses never yield seats;
paradigm glosses — "inflection of …", tense and person forms —
never yield seats; pos "num" entries are NOT skipped). The master
is then rendered word by word in master word order.

Devices, all disclosed on the face of the manuscript:

- **D1 — closed-class drop.** Articles and copula/auxiliary verbs
  are dropped (zero-article / zero-copula device).
- **D2 — citation forms only.** Seats are dictionary headwords; the
  text is not inflected Ladin.
- **D3 — master word order.** No reordering toward Ladin syntax.
- **D4 — lemma fallback for lookup only.** An inflected English
  token may look up its lemma's seat; the seat rendered is still the
  citation form.
- **D5 — proper names** are kept in the master's own form (a word
  that also occurs lowercase in the master is never treated as a
  name; the hand-curated epithet exclusion list is carried from the
  model lanes and disclosed in `glossary.md`). Satan is excepted
  from D5: it GAPs.

## Fixed seats (verified in PRE-BUILD-VERIFICATION-LLD-2026-12-03.md)

- **god → Die** — the gate's PARTIAL attestation (Gherdëina running
  text). The attested part seats under the house convention for
  partials; the seat is disclosed as partial on the face, in the
  glossary and in the flags disclosure. The Dolomitan dictionary
  form was not open-verified; no form was improvised.
- **name → inom, of → de, in → te** — dump headwords, each the
  inversion's own first choice, locked in as fixed seats.
- **Basmalah (1:1)** rendered from the fixed seats with its two
  unattested epithets as GAP markers:
  "te inom de Die, ⟦GAP: beneficent⟧, ⟦GAP: merciful⟧."

## GAP policy (never invented)

- The gate's 15 faith GAPs are blocked in the build (GAP_BLOCK):
  prophet(s), messenger(s), apostle(s), revelation(s), mercy,
  merciful, beneficent, judgment, judge, paradise, hell, angel(s),
  alms, pilgrimage, resurrection, covenant, worship(s), satan,
  fasting, fast — plus the distinction seats allah, salat, zakat,
  aya, kufr, kafir (zero master tokens each; blocked so no future
  master change can seat them by accident).
- **Ritual prayer** (the second partial): no citation form is
  attested in any checked open source, so prayer/prayers GAP; the
  partial is disclosed exactly so.
- Dump-attested candidates *giudizie* (judgment), *giudicher* (to
  judge), *giudesc* (judge) and *giajuné* (to fast) are NOT seated:
  the gate's standing conditions require a seat-by-seat attestation
  pass before any build seats a faith term, and the lane's prepared
  state holds GAPs open. They are named for the Audit Wave in the
  build report, the glossary and the flags disclosure.
- Any English word with no attested seat renders as
  ⟦GAP: word⟧. GAPs stay open; nothing is borrowed from Italian,
  German, Friulian, Romansh or Ladino to fill them.

## Gate sequence (all must pass before landing)

1. Build (`build.py`) → `quran-lld.json`, `quran-lld.txt`,
   `work/eng2wa.json`, `work/build-stats.json`.
2. Canonical verify (`verify.py`): 6,236 seats = master; seat-set
   equal; per-surah grid equal; store = json = txt; no empty seats;
   no "redacted"; GAP brackets balanced.
3. Independent checker (`work/checker.py`) — imports nothing from
   the build; re-derives the seat dictionary from the raw dump by
   its own code path; gloss-scan for wrong-sense candidates;
   adjudication and, where token-verified, a repair tranche with
   rebuild and re-verify.
4. Purple sweep (`work/purple.py`) — report-only; every rendered
   token must trace to the master, the seat dictionary, or the
   GAP/name rules; candidates adjudicated to zero inventions.
5. Landing under the PLA: shelf folder `translations/ladin/` in
   `~/workspace/robert-tilford-quran`, MANIFEST with per-file bytes
   and sha256, commit and push; launch and landing logged in the
   line supervision log with the coverage figures in the same entry.

## Outputs

`quran-lld.json` · `quran-lld.txt` · `verses-store.json` ·
`ayah-companion-manuscript-LLD.md` · the lane doc set (README,
glossary, licences, pre-build verification, build report, checker
report, purple sweep, tranche record, flags disclosure, pack note).
