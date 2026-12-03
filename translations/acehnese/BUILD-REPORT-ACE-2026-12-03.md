# BUILD REPORT — ACEHNESE (ace)

Built 2026-12-03 under the Front-Door Loop, on the source gate's
PASS WITH RESERVATIONS (ACEHNESE-SOURCE-GATE-2026-12-03.md) and the
Pipeline Landing Authorization. Landed on the GitHub shelf as
**DRAFT — NOT PUBLISHED**.

## Inputs

- Locked English Master: 6,236 verses (md5
  5924f3665f432749cd9f4eda7caf83e7; manuscript SHA-256
  54c2ae29f690d0750875b3fa2481c0d7350d065638fd51d462750f7f39d171aa).
- Kaikki/Wiktionary Acehnese dump: 661 entries (sha256
  c6749d2eb2c6893e622557844b4fc46b149bda30393bd7ec7211294a019f8fce),
  CC BY-SA. Bulk lexical stock; the dictionary of record is Daud &
  Durie (1999), fact and citation at the gate and for fixed seats.

## Coverage (the gate's figures, in the same breath as the build)

Of the gate's test sets: the everyday set **15 of 20 fully
attested, 0 partial, 5 GAP**; the 17-term faith set **3 fully
attested, 4 partial, 10 GAP** in the open sources opened at the
gate — the faith GAPs are gaps of the opened record, not of the
language, a full religious register existing in print in copyright
(the complete Acehnese Bible, 1997; the Mahjiddin Jusuf Qur'an
translation, completed 1988, published 1995). This draft's GAP
census is therefore heavy, and it is reported in full below rather
than smoothed over.

## Build figures (final)

- Seat dictionary: **570 seats** (Kaikki inversion plus 17 fixed
  gate seats, minus the GAP block).
- Tokens: 139,631 master tokens; 45,602 seated; 22,326 dropped
  under the disclosed closed-class device; 1,631 proper-name
  tokens kept in master form (263 distinct names).
- **GAP census: 70,058 GAP markers in 6,217 of 6,236 verses;
  5,571 distinct GAP terms** (independent checker count; the build
  counter reads 70,056 — the 2-marker difference is the
  Basmalah's two GAPs, beneficent and merciful, which the
  fixed-string rendering does not pass through the counter).
- Largest GAPs: of ×3,502 (no attested genitive seat taken) ·
  they ×2,833 · them ×2,218 · he ×2,204 · it ×1,707 ·
  their ×1,241 · those ×1,189 · your ×1,133 · **lord ×921**
  (the largest faith-adjacent GAP) · mercy ×140 · hell ×93 ·
  resurrection ×78 · worship ×136 · satan ×63 (63 markers with
  the lemma family) · judgment ×30 · paradise ×34.

## The attested faith seats, as built

- **God → Allah** (2,568 master tokens): seated on the gate's
  PARTIAL attestation — running Acehnese religious text (the 1997
  Bible's *Po teu Allah*). The dump carries no Allah headword
  (probed). The Allah/God distinction as a distinction GAPs and
  is never coined.
- **Prophet → nabi** (53 + 21 plural tokens), **messenger →
  rasui** (232 + 126): the gate's FULLY attested seats, from the
  1997 Bible's contents and text as sighted at the gate.
- **Prayer → seumayang** (55 + 32): the gate's FULLY attested
  seat, from the dictionary of record's own thesaurus (*ie
  seumayang*, §10c). Its exact ṣalāt scope is disclosed as an open
  build-time attestation question, per the gate.
- **Revelation, mercy, judgment** (the gate's remaining partials):
  no dictionary citation form attested in the lane's licence-clean
  stock, so each GAPs in full and the partial is disclosed exactly
  so in the flags disclosure.

## Candidates held for the Audit Wave (a finding, on the record)

The build's own probe of the dump found faith and everyday forms
the gate had recorded as GAPs: ceuruga "heaven, paradise", puasa
"fast, fasting", haji "hajj", eungkôt "fish", ôn "leaf", asèe
"dog", bak/kayèë "tree". They were **not seated**: the gate's
Reservations 1 and 3 require seat-by-seat attestation from Daud &
Durie before those seats are taken, and the lane holds GAPs open
and never invents — the same posture as the Abkhaz lane's
un-seated џьанаҭ and the Ladin lane's giudizie.

## Gate sequence outcomes

- Canonical verify: **PASS** — 6,236 seats = master; seat-set
  equal; per-surah grid equal; store = json = txt; no empty seats;
  no "redacted"; GAP brackets balanced. (Run twice: after the
  build and on the final landed text; PASS both times.)
- Independent checker: **PASS** — the gloss-scan's only candidates
  are the 12 fixed gate seats (no dump entry, by design and on the
  gate's attestation; see the checker report). Faith-marker counts
  exact: satan ×63, resurrection ×78, hajj ×7, mercy ×140,
  hell ×93, worship ×136, judgment ×30, covenant ×24, angel ×11,
  paradise ×34; prophet, messenger and prayer ×0 (seated). No
  repair tranche was required.
- Purple sweep: **reconciled — zero inventions.** 495 distinct
  rendered non-GAP tokens; 468 traced to the master or the seat
  dictionary; 27 candidates, all adjudicated as master-form
  artefacts or fragments of hyphenated/apostrophised dump
  headwords (see the purple sweep note).

## What this draft is not

It is not reviewed Acehnese, not a liturgical text, and not
published. It is not the first Acehnese Qur'an translation:
Mahjiddin Jusuf's complete translation (completed 1988, published
1995) already exists, and no novelty claim attaches to this lane.
Speaker figures for Acehnese differ by scope and are carried
unblended in the gate record (2.8 million native speakers, 2010
census; ethnic population 3.37 million, 2010 census; "some two and
a half million people" in the grammar record) — no single figure
is adopted here. The Bible control ran at whole-Bible level
(1997, in copyright, fact and citation only).
