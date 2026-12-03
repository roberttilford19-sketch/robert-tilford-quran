# PRE-BUILD VERIFICATION — AGHU (ahh)

Run 2026-12-03, before the build, against the gate record
(AGHU-SOURCE-GATE-2026-12-03.md, PASS WITH RESERVATIONS) and the
lane's lexicon as assembled this run (990 entries; sha256
6dcd39521847a2429220a644212e2ba8f427fdf00f94b197fedbe3f28add0225).

## Master

- `master-verses.json` copied unchanged from the model lanes:
  md5 5924f3665f432749cd9f4eda7caf83e7 — matches the Acehnese/
  Acholi/Abkhaz packs. 6,236 verses.

## Lexicon stock assembled

- **Source of record**: van den Heuvel (2016), *Aghu: Annotated
  Texts With Grammatical Introduction and Vocabulary Lists*,
  A-PL 33, ANU — **CC BY 4.0** verified at the gate (front
  matter). The ANU repository's file server refused direct
  download from this machine (connection closed on every
  attempt); the book was read through the repository crawl copy
  instead, and the two Part II wordlists were extracted from
  that reading in four parallel passes, then merged and
  deduplicated. Extraction losses are disclosed in the build
  report (entries whose part of speech or headword could not be
  recovered from the interleaved two-column extraction were
  skipped rather than guessed; every gate seat was nevertheless
  recovered — see below).
- **Components**: Drabbe's thematic English–Aghu wordlist, 420
  extracted entries over 399 of its 408 items (the 9 items
  Drabbe prints with no Aghu form — 118 twin, 122 kill, 136
  medicine, 187 cutting knife, 221 axe, 230 crossbeams, 282
  forest, 400 yesterday, 401 tomorrow — yield no entry, exactly
  as printed); the Aghu–English wordlist, 562 extracted entries
  after deduplication; the gate record's own verified seats, 26
  entries (`sources/gate-seats.jsonl`), of which 8 survived
  deduplication as additions and the rest duplicated the
  extracted stock. **Merged total: 990 entries, 820 distinct
  headwords; 69 headwords carry the wordlist's harmonising-vowel
  placeholder V and are held unseated.**
- **Gate-seat recovery check (run on the merged lexicon)**: all
  24 gate-verified forms are present with their gate glosses —
  nu, gu, nügu, meoxo, isiòmu, dükümã, weaxa, fasike, okuomu,
  amoko, axe, õ, oxo, soxo, sowo, jaŋgi, xobasĩ, axu, kesaxe, fi,
  ã, xoxi, bono, fede. NONE missing.

## Fixed seats and blocks locked

- **Fixed** (the gate's 19 fully attested everyday items, plus
  *much* and *human* on their own thematic attestations):
  i → nu · you → gu · we → nügu · who → meoxo · all → isiòmu ·
  many → dükümã · much → weaxa · one → fasike · two → okuomu ·
  child → amoko · fish → axe · leaf → õ · water → oxo ·
  earth → soxo · sun → sowo · dog → jaŋgi · man/men → xobasĩ ·
  human → axu · tree → kesaxe · name → fi · woman/women → ã.
- **name → fi** carries the gate's homonymy caution (§8.4):
  item 138 and the Trans-New Guinea lexicon attest "name";
  item 212 attests "taro". The seat stands on item 138.
- **GAP-blocked**: all 17 faith seats and their families
  (god, prophet(s), messenger(s), apostle(s), revelation(s),
  mercy, merciful, beneficent, judgment, judge, paradise, hell,
  angel(s), satan, prayer(s), fasting, fast, alms, pilgrimage,
  resurrection, covenant, worship(s)), the distinction seats
  (salat, zakat, aya, kufr, kafir, allah, hajj), the titles lord
  and heaven/heavens (no attested seat on this record), the
  genitive **of**, and the gate's partial **not**.
- **of**: no seat taken; GAP-blocked, as in the model lanes.

## Gate reservations carried as standing lane conditions

1. Faith seats: none attested; all held as disclosed GAPs. No
   Awyu-group neighbour's form (Nohon or any other) and no
   Indonesian or Arabic form may fill a faith GAP; the
   Allah/ṣalāt/zakāt/ḥajj distinctions are never coined.
2. Variety seat settled by Robert Tilford's launch ruling of
   2026-12-03: **Aghu** (Drabbe's upper-Digul record). Nohon
   material is never seated as Aghu.
3. The gate's one partial (*not*) held open exactly as the gate
   left it.
4. Numeral ceiling (gate §8.3): the system tops out at 30,
   numeral verbs exemplified for 1–5; only one and two are
   seated; larger counts GAP, never coined or borrowed.
5. Transcription fluctuations in the edition (e.g. *xabü ~
   gabü*) are disclosed, not silently normalised.
6. No Aghu Qur'an and no Aghu Bible portion was found at the
   gate (NOT FOUND tier): no wording from any existing
   translation exists to take, and no "first", "first ever" or
   novelty claim in any form.
7. Checker not secured (gate §6): outlook moderate, nobody
   contacted; the independent check remains a build-stage
   obligation under the Shelf Agreement and the DRAFT label
   stays. The editor-of-record's circle carries the gate's
   independence rider.
8. Speaker figures are dated (gate §7): <14,000, cited
   1987–2002; no current speaker count may be stated from this
   record.
