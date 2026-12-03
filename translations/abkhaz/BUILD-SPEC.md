# BUILD SPEC — Abkhaz (abk) Quran Draft

**Status: DRAFT — NOT PUBLISHED.** Lane run under the Front-Door
Loop on the source gate's PASS WITH RESERVATIONS
(ABKHAZ-SOURCE-GATE-2026-12-03.md) and the Pipeline Landing
Authorization. Built 2026-12-03.

## Inputs

- **Locked English Master** — `master-verses.json`, 6,236 verses,
  copied unchanged from the model lanes (md5
  5924f3665f432749cd9f4eda7caf83e7; manuscript SHA-256
  54c2ae29f690d0750875b3fa2481c0d7350d065638fd51d462750f7f39d171aa).
- **Kaikki/Wiktionary Abkhaz dump** — `sources/kaikki.org-dictionary-Abkhaz.jsonl`,
  1,681 entries, 2,419,789 bytes, sha256
  2a70333c7fb6a1ec5bf7ebccf6c34f0789b7b120a921bd875703ea508f5c8fb3
  (receipt: `sources/RECEIPT-kaikki-abkhaz.txt`). The lane's sole
  bulk lexical source and only licence-clean base (CC BY-SA). The
  dictionaries of record (Chirikba 1996, Hewitt 1979/2010, the
  Abkhaz–Russian tradition), Learn-Abkhazian.com, the UCLA wordlist,
  the Baltoslav corpus, the Lasuria New Testament and the existing
  Abkhaz Koran translation are fact-and-citation only; no seat rests
  on their wording.

## The norm seat

**Literary standard Abkhaz (Abzhywan-based), Cyrillic script** — as
settled in the gate record (§5). Bzyb forms are dialect data, never
seated as standard; Abaza, Adyghe, Kabardian and Ubykh forms never
seat as Abkhaz.

## Method (the lane pattern, unchanged)

The dump is inverted into an English→Abkhaz seat dictionary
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

## Fixed seats (verified in PRE-BUILD-VERIFICATION-ABK-2026-12-03.md)

- **god → анцәа** — the gate's PARTIAL attestation (running text,
  Baltoslav corpus). Disclosed as partial on the face, in the
  glossary and in the flags disclosure. The dump carries no анцәа
  headword; no form was improvised.
- **name → ахьӡ, in → аҿы** — dump headwords, locked in as fixed
  seats (in's gloss carries the sense "in, on, at" beside "face";
  disclosed).
- **of — GAP.** The genitive has no attested seat; the inversion's
  candidate аԥхьа means "in front of, before". Blocked in the build.
- **Basmalah (1:1)**: "аҿы ахьӡ ⟦GAP: of⟧ анцәа, ⟦GAP: beneficent⟧,
  ⟦GAP: merciful⟧."

## GAP policy (never invented)

- The gate's faith GAPs and partials are blocked in the build
  (GAP_BLOCK): prophet(s), messenger(s), apostle(s), revelation(s),
  mercy, merciful, beneficent, judgment, judge, paradise, hell,
  angel(s), alms, pilgrimage, resurrection, covenant, worship(s),
  satan, fasting, fast, prayer, prayers — plus the distinction seats
  allah, salat, zakat, aya, kufr, kafir (zero master tokens each;
  blocked so no future master change can seat them by accident).
- Dump-attested candidates џьанаҭ (paradise), џьаҳаным (hell),
  амаалықь (angel), асадаҟа (alms) are NOT seated: the gate's
  standing conditions require seat-by-seat attestation from the
  named dictionaries before a faith seat is taken. Named for the
  Audit Wave in the build report, glossary and flags disclosure.
- Any English word with no attested seat renders as ⟦GAP: word⟧.
  Nothing is borrowed from Abaza, Russian, Arabic, Turkish or any
  sister language to fill a GAP.

## Gate sequence (all must pass before landing)

1. Build (`build.py`) → `quran-abk.json`, `quran-abk.txt`,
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
5. Landing under the PLA: shelf folder `translations/abkhaz/`,
   MANIFEST with per-file bytes and sha256, commit and push.

## Outputs

`quran-abk.json` · `quran-abk.txt` · `verses-store.json` ·
`ayah-companion-manuscript-ABK.md` · the lane doc set (README,
glossary, licences, pre-build verification, build report, checker
report, purple sweep, tranche record, flags disclosure, pack note).
