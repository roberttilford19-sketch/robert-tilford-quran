# BUILD SPEC — Aghu (ahh) Quran Draft

**Status: DRAFT — NOT PUBLISHED.** Lane run under the Front-Door
Loop on the source gate's PASS WITH RESERVATIONS
(AGHU-SOURCE-GATE-2026-12-03.md) and the Pipeline Landing
Authorization, launched on Robert Tilford's ruling of 2026-12-03.
Built 2026-12-03.

## Inputs

- **Locked English Master** — `master-verses.json`, 6,236 verses,
  copied unchanged from the model lanes (md5
  5924f3665f432749cd9f4eda7caf83e7; manuscript SHA-256
  54c2ae29f690d0750875b3fa2481c0d7350d065638fd51d462750f7f39d171aa).
- **Aghu lexicon** — `sources/aghu-lexicon.jsonl`, extracted this
  run from the lane's dictionary of record: van den Heuvel, Wilco
  (2016), *Aghu: Annotated Texts With Grammatical Introduction
  and Vocabulary Lists*, A-PL 33 (Canberra: ANU), **CC BY 4.0**
  (front matter, verified at the gate). Two components: Drabbe's
  408-item thematic English–Aghu wordlist (Part II) and the
  Aghu–English wordlist (Part II, integrating the grammar and the
  annotated text corpus), plus the gate record's own verified
  seats (`sources/gate-seats.jsonl`). Extraction was from the
  ANU repository's extracted text of the book (the repository's
  file server refused direct download from this machine; the
  crawl copy was read instead — disclosed in the licences
  record). The lexicon is the build stock; no seat rests on any
  wording beyond the dictionary's own headwords and glosses,
  taken under the CC BY 4.0 licence with attribution.
  Drabbe (1957), the underlying description, is used only as
  carried by the 2016 edition. The Trans-New Guinea database
  (431-entry Aghu lexicon) is fact and citation only — it carries
  three of the fixed seats (the pronouns), as recorded at the
  gate; no bulk licence was verified for it and no bulk stock was
  taken from it.

## The norm seat

**Aghu proper — the Drabbe-documented variety of the upper Digul
River (Mappi River Awyu) — in the orthography of van den Heuvel
(2016)**, as settled by Robert Tilford's launch ruling of
2026-12-03 (the gate record §5 left the variety seat open; the
ruling seats Aghu, and every source seat in this lane is
Drabbe's Aghu). Nohon (Pasue River Awyu) forms and every other
Awyu-group or Dumut sister-language form are never seated as
Aghu. The edition's small set of unresolved consonant
fluctuations (e.g. *xabü ~ gabü*) is disclosed, not silently
normalised: the seat dictionary takes the form as extracted, and
the fluctuations are named in the flags disclosure. Headwords
carrying the Aghu–English wordlist's harmonising-vowel
placeholder **V** (e.g. *kusumV* "burp") are held in the lexicon
but **never seated** — the placeholder is not a citation form,
and realising the vowel would be invention.

## Method (the lane pattern, unchanged)

The lexicon is inverted into an English→Aghu seat dictionary
(single-word glosses preferred; citation/headword forms only;
`form-of` senses never yield seats; paradigm glosses never yield
seats; pos "num" entries are NOT skipped). The master is rendered
word by word in master word order. Devices, all disclosed on the
face of the manuscript: **D1** closed-class drop (articles and
copula/auxiliaries); **D2** citation forms only; **D3** master word
order; **D4** lemma fallback for lookup only; **D5** proper names
kept in master form (hand-curated epithet exclusion list carried
from the model lanes, disclosed in `glossary.md`). Verse 1:1 is
rendered by the same mechanical rule as every other verse (no
fixed-string Basmalah): no Aghu locative is attested on this
record, so the verse reads with its GAPs standing.

## Fixed seats (verified in PRE-BUILD-VERIFICATION-AGH-2026-12-03.md)

The gate's 19 fully attested everyday items, seated on the
gate's own record: **i → nu · you → gu · we → nügu · who → meoxo ·
all → isiòmu · many → dükümã** (with **much → weaxa**, thematic
item 390) **· one → fasike · two → okuomu · child → amoko ·
fish → axe · leaf → õ · water → oxo · earth → soxo · sun → sowo ·
dog → jaŋgi · man/men → xobasĩ · human → axu · tree → kesaxe ·
name → fi · woman/women → ã**.

- **name → fi** carries the gate's homonymy caution (§8.4):
  *fi* is attested for "name" at thematic item 138 and in the
  Trans-New Guinea lexicon, and for "taro" at item 212. The seat
  stands on the item-138 attestation; the caution travels with
  it, disclosed in the glossary and the flags disclosure.
- **man → xobasĩ** is Drabbe's own rendering of English "man" at
  thematic item 139; *xu* "male" (item 141) and *axu* "human"
  (item 137) stand in the lexicon on their own glosses.

## GAP policy (never invented)

- **All 17 faith seats GAP in full** — the gate found 0 of 17
  attested in any degree, and no Bible control exists for Aghu
  (gate §4, NOT FOUND): god, prophet(s), messenger(s),
  apostle(s), revelation(s), mercy, merciful, beneficent,
  judgment, judge, paradise, hell, angel(s), satan, prayer(s),
  fasting, fast, alms, pilgrimage, resurrection, covenant,
  worship(s) — plus the distinction seats salat, zakat, aya,
  kufr, kafir, allah, hajj (blocked so no future master change
  can seat them by accident). The neighbouring traditional-
  religion words on the record — *xoxi* "ghost, shade" (item
  165) and *bono* "soul" (item 166) — seat only their own
  English words; neither closes a faith seat, and **god, lord
  and heaven/heavens are additionally GAP-blocked** so no
  lexicon gloss can seat them by accident.
- **not GAPs** — the gate's one partial: the negation particle
  *de* is entered in the wordlist as "de ? NEG", homophonous
  with the copula and locative *de*; the gate graded it partial
  and did not promote it, and this build holds it open on the
  same discipline the model lanes applied to partials.
- **of — GAP.** No attested genitive seat was taken on this
  record. Blocked in the build.
- **Numerals beyond the attested seats GAP.** On the Drabbe
  record the Aghu numeral system is a body-part tally whose
  highest number is 30, with numeral verbs exemplified only for
  1–5 (gate §8.3). One and two seat on Table 52; no numeral is
  coined, extended or borrowed for the master's larger counts.
- Any English word with no attested seat renders as ⟦GAP: word⟧.
  Nothing is borrowed from Nohon, any Awyu sister variety,
  Indonesian, Arabic or any other language to fill a GAP.

## Gate sequence (all must pass before landing)

1. Build (`build.py`) → `quran-ahh.json`, `quran-ahh.txt`,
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
5. Landing under the PLA: shelf folder `translations/aghu/`,
   MANIFEST with per-file bytes and sha256, commit and push.

## Outputs

`quran-ahh.json` · `quran-ahh.txt` · `verses-store.json` ·
`ayah-companion-manuscript-AGH.md` · the lane doc set (README,
glossary, licences, pre-build verification, build report, checker
report, purple sweep, tranche record, flags disclosure, pack note).
