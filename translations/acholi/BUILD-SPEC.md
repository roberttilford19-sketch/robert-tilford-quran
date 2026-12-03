# BUILD SPEC — Acholi (ach) Quran Draft

**Status: DRAFT — NOT PUBLISHED.** Lane run under the Front-Door
Loop on the source gate's PASS WITH RESERVATIONS
(ACHOLI-SOURCE-GATE-2026-12-03.md) and the Pipeline Landing
Authorization. Built 2026-12-03.

## Inputs

- **Locked English Master** — `master-verses.json`, 6,236 verses,
  copied unchanged from the model lanes (md5
  5924f3665f432749cd9f4eda7caf83e7; manuscript SHA-256
  54c2ae29f690d0750875b3fa2481c0d7350d065638fd51d462750f7f39d171aa).
- **Acholi cross-check lexicon** — `sources/acholi-lexicon.jsonl`,
  2,422 entries, 217,606 bytes, sha256
  4f30164b4a10b84a5861aa8aaa2435b0803d1749aeaf3919e3cac3d45ec43433:
  the GATITOS multilingual lexicon (Google SMOL) entries for Acholi
  as carried by LanguageKnow (2,396 entries), plus the 26 Acholi
  lemmas of English Wiktionary (CC BY-SA) harvested this run.
  Kaikki.org carries no Acholi extract (probed this run: the
  English-Wiktionary Acholi lemma stock is 28 pages), so the
  lexicon was assembled from the two licence-clean carriers named.
  The lexicon is a cross-check stock, never sole authority for a
  contested seat. The dictionaries of record (Crazzolara
  1938/1955; Kitching 1907/1932; Malandra 1955; Okidi 2000; Aciro,
  *Derolok Acoli*, CASAS 2013) and the 1985 Acholi Bible are
  fact-and-citation only; no seat rests on the wording of any
  existing translation.

## The norm seat

**Acholi proper, central-group record, in the standard
orthography** (Malandra 1955 alphabet) — as settled in the gate
record (§5). Tone is phonemic but unmarked in ordinary spelling;
Lakareber's accented orthography is a named alternative, not the
seat. Thur, Chope and Nyakwai dialect forms and every Luo
sister-language form (Lango, Alur, Adhola, Dholuo) are never
seated as standard Acholi.

## Method (the lane pattern, unchanged)

The lexicon is inverted into an English→Acholi seat dictionary
(single-word glosses preferred; citation/headword forms only;
`form-of` senses never yield seats; paradigm glosses never yield
seats; pos "num" entries are NOT skipped). The master is rendered
word by word in master word order. Devices, all disclosed on the
face of the manuscript: **D1** closed-class drop (articles and
copula/auxiliaries); **D2** citation forms only; **D3** master word
order; **D4** lemma fallback for lookup only; **D5** proper names
kept in master form (hand-curated epithet exclusion list carried
from the model lanes, disclosed in `glossary.md`); Satan excepted
from D5 — it seats Catan on the gate's full attestation.

## Fixed seats (verified in PRE-BUILD-VERIFICATION-ACH-2026-12-03.md)

- **god → Lubanga** — the gate's PARTIAL attestation (the God-form
  throughout the Bible text opened at the gate; the gate word
  list's gloss "God"). Disclosed as partial on the face, in the
  glossary and in the flags disclosure. The lexicon's candidate
  *obanga* is unattested at the gate and was not seated; the
  Allah/God distinction is never coined.
- **messenger(s) → lakwena / lukwena, satan → Catan** — the gate's
  FULLY attested faith seats (Kyoto field wordlist; Bible text;
  sentence-pair text).
- **heaven(s) → polo, lord → rwot** — gate-attested (*polo*
  "heaven/sky" passim; *Rwot* the Lord-title in the Bible text
  opened). *polo* is never seated as paradise.
- **i → an, you → in, not → pe, all → ducu, many → mapol,
  one → acel, two → aryo, child → latin, children → litino,
  water → pii, earth → lobo, dog → gwok, man → lacoo,
  men → coo, tree → yat, name → nying, woman/women → dako** —
  gate-attested everyday seats (the gate's 15 fully attested
  everyday items, with the attested plurals).
- **of — GAP.** No attested genitive seat was taken on this record.
  Blocked in the build.
- **Basmalah (1:1)**: "i nying Lubanga, ⟦GAP: beneficent⟧,
  ⟦GAP: merciful⟧" (*i*, the locative, is attested passim in the
  texts opened at the gate, e.g. *cer ki i lyel*).

## GAP policy (never invented)

- The gate's faith GAPs and unseated partials are blocked in the
  build (GAP_BLOCK): prophet(s), revelation(s), mercy, merciful,
  beneficent, judgment, judge, paradise, hell, angel(s), alms,
  pilgrimage, resurrection, covenant, worship(s), prayer(s),
  fasting, fast, apostle(s) — plus the distinction seats salat,
  zakat, aya, kufr, kafir, allah (blocked so no future master
  change can seat them by accident) and the genitive of.
- The gate's everyday partials and GAP are likewise blocked:
  we, who, sun, leaf, fish. The lexicon candidates *rec* (fish)
  and *malaika* (angel) are NOT seated: *rec* is the Luo
  sister-language form and *malaika* a Swahili/Arabic-form
  candidate; gate Reservation 1 and the identification fence
  forbid both fillings.
- Any English word with no attested seat renders as ⟦GAP: word⟧.
  Nothing is borrowed from Lango, Alur, Adhola, Dholuo, Swahili or
  Arabic to fill a GAP.

## Gate sequence (all must pass before landing)

1. Build (`build.py`) → `quran-ach.json`, `quran-ach.txt`,
   `work/eng2wa.json`, `work/build-stats.json`.
2. Canonical verify (`verify.py`): 6,236 seats = master; seat-set
   equal; per-surah grid equal; store = json = txt; no empty seats;
   no "redacted"; GAP brackets balanced.
3. Independent checker (`work/checker.py`) — imports nothing from
   the build; re-derives structure and GAP census; gloss-scan for
   wrong-sense candidates; adjudication; repair tranche on
   token-verified wrong-sense seats, then re-verify.
4. Purple sweep (`work/purple.py`) — report-only; every rendered
   token must trace to the master, the seat dictionary, or the
   GAP/name rules; candidates adjudicated to zero inventions.
5. Landing under the PLA: shelf folder `translations/acholi/`,
   MANIFEST with per-file bytes and sha256, commit and push.

## Outputs

`quran-ach.json` · `quran-ach.txt` · `verses-store.json` ·
`ayah-companion-manuscript-ACH.md` · the lane doc set (README,
glossary, licences, pre-build verification, build report, checker
report, purple sweep, tranche record, flags disclosure, pack note).
