# Shelving pack — Khakas Quran — DRAFT — NOT PUBLISHED

Landed 2026-11-29 on the GitHub shelf under the Pipeline Landing
Authorization (2026-11-14), on Robert Tilford's ruling of
2026-11-29 (12:07 CST): land as DRAFT — NOT PUBLISHED with the
independent checker's 22 open seats disclosed on this note — the
desk recommendation, accepted in his own words. Build complete
at 6,236 verses.

## Contents

- `khakas-quran-draft.json` — the complete draft,
  "surah:verse" → Khakas text, in master order; byte-identical
  to the lane's `work/build-draft.json` (MD5
  ff5019c5625cd4410c88a6d2065762e2).
- `khakas-quran-draft.md` — the same draft as a readable
  manuscript, surah-headed (MD5 d40efeda513781807aa3d8b90998566c).
- This note, the README, the MANIFEST, FLAGS-AND-GAPS.md, and
  the check reports (canonical verify, attestation audit,
  independent check, Purple sweep, licences record).

## State, with its evidence in the same breath

- Machine count: 202 batch files, 6,236 total keys, 6,236
  unique, 0 duplicates; key order exactly equal to the master
  order; per-surah counts match the master (114 surahs);
  contiguous coverage 1:1–114:6, complete. Re-verified by the
  desk's own machine count at landing.
- Canonical verify: ALL PASS — CANONICAL-VERIFY-2026-11-29.md
  (verify.py at landing: seat-set equality with the master
  grid, exact master order, GAP census as below, forbidden
  codepoints қ/Қ/ҷ/Ҷ/Ӓ/ӓ all zero, retained Latin zero outside
  GAP markers, no "redacted" printed, no empty verses, token-
  ratio floor 0.35 clear).
- Attestation audit: ATTESTATION-AUDIT-2026-11-28.md —
  lexical attestation from the Subrakova (2006) RAW headwords
  and the parallel corpus; fact-and-citation use only.
- Independent checker: PASS WITH ITEMS —
  INDEPENDENT-CHECK-2026-11-29.md. The checker's own machine
  census re-verifies every headline figure exactly (6,236
  entries, 938 GAP markers across 805 verses in 31 terms, zero
  forbidden codepoints); its 44-verse fidelity sample found no
  dropped clause, no added material, and no ratio anomaly
  outside the disclosed seats; its 15-form attestation
  spot-check found no invented lexeme (12 attested outright, 2
  attested under the stated ӌ normalisation, 1 attested but
  unprintable and correctly carried descriptively, 1 not found
  and correctly GAPped). The 22 open seats below are carried
  disclosed, per Robert's ruling; none has been harmonised.
- Purple sweep: reconciled, report only, no text edited by
  the sweep — PURPLE-SWEEP-2026-11-29.md.

## GAP census

938 markers in 805 verses, 31 distinct terms, held open:
forgiveness 253; revelation 156; hell 98; Hereafter 96;
resurrection 78; prophet 73; paradise 43; alms 37; Last Day
27; jinn 27; pilgrimage 9; chapter 8; Hajj 7; Umrah 3;
intercession 3; prophethood 3; Christians 2; menstruation 2;
and one each of prophets, Final Home, Ark, throne, martyrs,
superstition, evil powers, leprous, yoke, mules, Holy Spirit,
roof, ruby. Standing discipline, recorded batch by batch:
gardens (сад) are not paradise; the Fire/Blaze predicated
alone rides the seated от roads with no hell marker, while
Hell predicated itself takes the marker; the resurrection
NOUN is a GAP (67:15) while the resurrect VERB rides attested
тірілдір-, the split flagged and never harmonised.

## The 22 open seats, disclosed (checker seats carried open; none harmonised)

1. Surah 55 refrain two-form seat: the refrain stands in two forms
   across its 31 occurrences (plural vs singular address; Purple
   candidate group, 2 draft variants). 55:13 = 55:16 verbatim.
2. [GAP: ruby] at 55:58 — a new marker term when seated, held open.
3. Glorify-frame split: 56:74 (синің … Адын махта) vs 56:96
   (Улуғ … адын махта); 87:1 rides the 56:74-type road as a third
   witness. Not settled.
4. 59:22–24 divine-names seats, seated item by item; the Designer
   seat (Сомнап Итчеткен) recorded as the weakest.
5. Ахмад at 61:6 — transliterated proper name, flagged.
6. [GAP: resurrection] at 67:15 (noun) vs the тірілдір- verb road —
   see the GAP discipline above.
7. Saqar split: Сакар 74:26 vs Сахар 74:42, with 54:48 Сахарның —
   confirmed in the merged text, carried as printed.
8. Surah 77 refrain denier-words divergence: 77:15 чойчыларға vs
   77:47 чойларға, and the refrain-group variants Purple lists.
9. Day-names family, every member held distinct: 77:13 Чарғы Кӱні;
   77:38 descriptive ӱсчеткен Кӱн; 78:17 Айырығ Кӱні; 78:39 Сынның
   Кӱні; 83:11 Санағ Кӱні. No identity forced between any two.
10. Hereafter two-road seat: [GAP: Hereafter] marker road (96 uses)
    vs descriptive соондағы чуртас road (e.g. 10:64, 87:17, 93:4).
11. Promised-Day and tombs splits at 70:42–43: Молӌалған Кӱн at
    70:42 and identically at 85:2; tombs on the сӧӧктер road at
    70:43 / 82:4, tombs-contents scattered at 100:9 — each on its
    own master.
12. Throne divergence at 69:17: Трон road (69:17, 81:20, 85:15)
    vs descriptive Орын at 17:42. Unreconciled.
13. 73:1 / 74:1 paired seat: the draft prints both verbatim
    identical (Ай оранған кізі!) though the master differs
    (Enwrapped / Enrobed).
14. The Hour divergence: three roads — Час (12:107 family),
    Сағат (21:49 onward; printed at 79:42), descriptive Кӱн.
    A lane-wide ruling is owed.
15. Name-form divergences: Jacob Яков / Иаков / Якуб; Abraham
    Абрахам (majority) / Авраам (33:7 family); Moses Моисей
    (dominant) / Муса (79:15). Each stands in its own batch.
16. The Crusher two-form seam (NEW at merge): Оодачатхан at 104:4
    (W67A, on ООДАРҒА) vs Сындырчатхан at 104:5 (W67B, on
    СЫНДЫРАРҒА) — one named Fire, two name-forms across the seam.
    The 104:5 seat is its own, not harmonised with the Saqar split.
17. Name seats of the last surahs: Сиӌин 83:7; Эллийин 83:18/19
    (master spells Elliyyeen/Elliyyoon, one Khakas form printed);
    Тасним 83:27; Ирам 89:7; Ат-Тарык pair 86:1–3; Курайш 106:1;
    Аби Лахаб 111:1.
18. Чағыи Тӱні, the Night of Decree (97:1–3, identical in all
    three): attested чағыи + тӱн only; no судьба headword stands
    in the RAW fields and no borrowing was admitted. 97:4 Spirit
    = хут alone, not the Holy Spirit phrase — a flagged call.
19. 89:13 scourge: the only whip lexeme ХАМҶЫ carries Ҷ in its RAW
    spelling and is unprintable; carried descriptively. The checker
    is asked whether any Ҷ-free attested whip road exists. Same
    rule applied at 81:8 (girl), 86:14 (joke), 93:10 (seeker —
    diverging there from the кіленӌік seatings at 89:18/90:16),
    111:5 (thorns rope).
20. 109 cycle seating fact: the lane seats both "worship" and
    "serve" on the one пазыр- road; the four refrain beats stand
    uncompressed, clause by clause.
21. 112:2 "the Absolute" descriptive expansion (Pilot A seat,
    ratio 2.33, the corpus maximum) — descriptive vs GAP ruling owed.
22. Assorted batch-level descriptive seats, each flagged in its own
    notes file (work/notes-*.md): the Merciful/Beneficent
    descriptive seat (ӧлҷей/айағ) passim; 2:222 menstruation;
    2:248 Ark; 3:49 leprous descriptive vs 5:110 GAP divergence;
    Surah 65 procedural descriptives; 78:17 appointed
    (тус турғызылған); 84:12 Blaze call; 88:6 thorns (іскіт, the
    direct headword being unprintable); 96:2 clot two-form
    (ниспек taken, МИСПЕК untaken); 98:4 Clear Evidence provisional
    against 98:1–3 as built; 100:9 vs 82:4 tombs (see seat 11).

Master defects inherited (master-side, not lane defects):
`<redacted>` placeholders at 11:2, 12:96, 33:45, 35:24, 39:7,
48:8 — rendered by surrounding sense, never printed (verified:
no "redact" string in the draft). Truncated verse-ends at
28:30, 28:31, 39:67 — rendered to the evident sense and
flagged in their batch notes.

## Sources, licences, and attribution

- Locked English Master (Robert Tilford), MD5
  ecc5b8e2848e5044186b7ad82bed9f4e.
- Lexical attestation: Subrakova (2006) Khakas–Russian
  dictionary in its CC BY 4.0 digitisation (22,324 entries;
  RAW fields only) and the CC BY 4.0 Khakas–Russian parallel
  corpus (215,454 pairs); Baskakov 1953 reached only through
  its English derivative as a pointer. Fact-and-citation use
  only. Full record: LICENCES-RECORDED-2026-11-28.md and
  ATTESTATION-AUDIT-2026-11-28.md.

## Honesty statements

This draft is machine-assisted work by non-speakers of
Khakas. It is NOT community-reviewed and has not been
reviewed by any native speaker. It is a working scaffold for
review, shelved as DRAFT — NOT PUBLISHED. No "first ever"
claim is made.

Status: DRAFT — NOT PUBLISHED.
