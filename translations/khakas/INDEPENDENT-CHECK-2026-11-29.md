# Khakas (kjh) Quran — INDEPENDENT CHECKER REPORT, 2026-11-29

Checker: independent completion run (did not build any batch of this lane).
Object checked: `work/build-draft.json` (MD5 re-computed by this checker:
ff5019c5625cd4410c88a6d2065762e2 — matches the desk figure exactly),
against `master-verses.json` (Locked English Master) and
`sources/lexicon-subrakova2006.json` (22,324 entries).
Status of the lane: DRAFT — NOT PUBLISHED. Nothing in this report lands,
publishes, or edits any build text. No build file was modified by this checker.

## VERDICT: PASS WITH ITEMS

Grounds in one breath: the headline census re-verifies exactly by this
checker's own machine count (6,236 entries, 6,236 unique keys, zero
duplicates, contiguous 1:1–114:6 in exact master order, 938 GAP markers
across 805 verses in 31 terms, zero forbidden codepoints); the 44-verse
fidelity sample found no dropped clause, no added material, and no ratio
anomaly outside the disclosed seats; and the 15-form attestation spot-check
found no invented lexeme. The items carried below are disclosed divergences
that need a ruling (Robert's, or a native reviewer's) before any landing —
they are not build failures, and this checker has not harmonised any of them.

## 1. Headline census — re-verified by this checker's own machine count

- Batch files on disk: 202. Merged draft entries: 6,236. Unique keys: 6,236.
  Duplicates: 0. Key order equals master order exactly; contiguity
  1:1–114:6 holds; per-surah counts match the master (114 surahs).
- GAP census: 938 markers across 805 verses, 31 distinct terms, identical
  term-by-term to FLAGS-AND-GAPS.md and the Purple report (forgiveness 253;
  revelation 156; hell 98; Hereafter 96; resurrection 78; prophet 73;
  paradise 43; alms 37; Last Day 27; jinn 27; pilgrimage 9; chapter 8;
  Hajj 7; Umrah 3; intercession 3; prophethood 3; Christians 2;
  menstruation 2; and one each of prophets, Final Home, Ark, throne,
  martyrs, superstition, evil powers, leprous, yoke, mules, Holy Spirit,
  roof, ruby). Zero novel marker terms.
- Forbidden codepoints in the full draft text, counted by this checker:
  қ (U+049B) 0; Қ (U+049A) 0; ҷ (U+04B7) 0; Ҷ (U+04B6) 0; Ӓ (U+04D2) 0;
  ӓ (U+04D3) 0. The three Wave 1 қ repairs (2:60, 2:149, 2:150) hold.
- Token ratios vs master: minimum 86:9 at 0.375, maximum 112:2 at 2.333,
  zero verses under the 0.35 floor, 26 verses under the 0.50 candidate
  line (the Purple list; all are short master verses — see §2 note).

## 2. Fidelity sample — 44 verses read against the master

Sample: the required seats (2:282; Surah 55 refrains 55:13, 55:16, 55:34,
55:77; 94:5–6; the full Surah 109 cycle 109:1–6) plus a stratified spread
(1:1, 1:5, 2:5, 2:255, 3:51, 5:3, 6:84, 10:64, 11:2, 12:96, 17:42, 20:9,
26:108, 37:43, 56:12, 56:74, 56:96, 69:17, 73:1, 74:1, 77:15, 77:47,
79:15, 79:42, 83:7, 86:9, 97:1, 104:4, 104:5, 112:2, 114:6).
Findings count: 0 dropped clauses, 0 added-material findings,
0 ratio anomalies requiring repair. Per-verse notes on the required seats:

- 2:282 (ratio 0.80; 182 draft tokens / 227 master): clause-complete
  against the batch's 18-clause mapping; debt, scribe, dictation, fear-of-God
  and witness clauses all present in order; no truncation at the tail.
- Surah 55 refrain: see the full census in §3 — the two forms are each
  internally verbatim; the split is a ruling item, not a fidelity failure.
- 94:5 and 94:6: master identical, draft identical
  ("Сидікнең хада ниик полар.", ratio 1.00 each) — correct.
- Surah 109 cycle (109:1–6): all four refrain beats stand uncompressed,
  clause by clause; both English verbs ("worship" 109:2–3, "serve" 109:4–5)
  ride the one пазыр- road, as FLAGS seat 20 discloses; 109:6 ratio 1.00.
  No beat dropped or merged.
- Master-defect seats 11:2 and 12:96: rendered by surrounding sense; no
  "redacted" string in the draft — confirmed.
- Short-verse ratio candidates (86:9 at 0.375, 83:7 at 0.455, 56:12 at
  0.40): read in full; each is a complete rendering of a short master
  verse in an agglutinative language. Not defects.
- 112:2 (ratio 2.333, corpus maximum): the descriptive expansion for
  "the Absolute" is present as flagged; ruling owed (seat 21), not a
  fidelity failure.

## 3. Hour census and name-form censuses (FLAGS seats 14, 15, 1)

The Hour (36 master occurrences) stands in three roads, counted by this
checker on the merged draft:
- Тузы road (descriptive): 6:31, 6:40, 7:187 (and the Кӱн "Day" descriptive
  road at 16:77, 18:21, 18:36, 20:15, where the Hour is carried as Кӱн).
- Час road: 12:107, 15:85, 19:75, 30:12, 30:14, 33:63 (6 seats; lower-case
  час elsewhere in the draft is the ordinary "hour/time" word, not the Hour).
- Сағат road: 21:49 onward — 22 Hour seats (22:1, 22:7, 22:55, 25:11,
  30:55, 31:34, 34:3, 40:46, 40:59, 41:47, 41:50, 42:17, 42:18, 43:61,
  43:66, 43:85, 45:27, 45:32, 47:18, 54:1, 54:46, 79:42).
No road is wrong on attestation (сағат and час are both ordinary time
words); the divergence is real and lane-wide. Ruling owed — carried open.

Name forms, counted by this checker (verse occurrences):
- Jacob: Якуб 12 verses (the majority road: 2:132–29:27, incl. 19:6);
  Яков 2 (11:71, 38:45); Иаков 2 (12:38, 12:68). Three forms stand.
- Abraham: Абрахам 52 verses (majority); Авраам 11 (11:69–38:45 family,
  incl. 33:7). Two forms stand.
- Moses: Моисей 129 verses (dominant); Муса 2 (2:136, 79:15 — the latter
  is the Purple-flagged 20:9/79:15 repeat divergence). Two forms stand.
- Joseph Иосиф (26 verses) and Isaac Исхак/Исаак seats are consistent
  enough to carry; no third form found by this checker.

Surah 55 refrain — full census by this checker: 31 occurrences of the
master refrain. Form A (plural address, "сірер … Хайраханыңарның …
хайхалларын … поларзыңар") at 9 seats: 55:13, 16, 18, 21, 23, 25, 28, 30,
32 — with 55:13 = 55:16 verbatim, as FLAGS states. Form B (singular
address, "син … Хайраханыңның … хайхалын … поларзың") at 22 seats:
55:34–77 (every refrain from 55:34 to 55:77). The break falls between
55:32 and 55:34 (the W50B/W50C–W51A batch seam). Each form is internally
verbatim across all its seats; neither form drops or adds a clause.

## 4. Attestation spot-check — 15 forms against the lexicon RAW headwords

Checked against `sources/lexicon-subrakova2006.json` headword (hw) fields.
Note on method: the held digitisation's hw fields write the affricate as
Ҷ (U+04B6, 1,163 headwords); the build prints its documented normalised
equivalent ӌ (U+04CC). Forms marked † are attested under that stated
normalisation and no other change.

1. худай (God) — ATTESTED (ХУДАЙ, "бог").
2. киртіс (faith) — ATTESTED (КИРТІС, "вера").
3. пазырарға (worship stem) — ATTESTED as a headword (ПАЗЫРАРҒА); its
   dictionary gloss is the physical "press down" sense, so the worship
   use is a semantic extension carried on an attested stem — disclosed,
   not an invention.
4. ӧлӌей (mercy) † — ATTESTED (ӦЛҶЕЙ, "милость").
5. чазых (sin) — ATTESTED (ЧАЗЫХ, "грех").
6. тигір (heaven/sky) — ATTESTED (ТИГІР, "небо").
7. сад (garden) — ATTESTED (САД, "сад"); correctly never used for paradise.
8. сых- family (сыххан/сыхзың, the repaired 2:60/2:149/2:150 seats) —
   stem road ATTESTED in the сых- verb family; the қ→х repairs match the
   seated forms elsewhere. Repairs stand.
9. тірілдірерге (resurrect, verb) — ATTESTED (ТІРІЛДІРЕРГЕ, "воскресить");
   the verb/noun split against [GAP: resurrection] is therefore correct.
10. сағбаӌы (messenger) † — ATTESTED (САҒБАҶЫ, "вестник").
11. чарғы (judgement) — ATTESTED (ЧАРҒЫ, "суд").
12. ангел (angel) — ATTESTED (АНГЕЛ, "ангел").
13. ызых (sacred) — ATTESTED (ЫЗЫХ, second entry "священный").
14. хамӌы (whip, 89:13) — ATTESTED BUT UNPRINTABLE (ХАМҶЫ, "плеть",
    carries the excluded affricate in its only spelling); the draft's
    descriptive treatment is GAP-CORRECT under gate law. No Ҷ-free whip
    road was found by this checker either.
15. пророк (prophet) — NOT FOUND in the RAW headwords; the draft's
    [GAP: prophet] (73 uses) is GAP-CORRECT. (Paradise рай and hell ад
    likewise NOT FOUND — their GAP markers are likewise correct.)

Result: 12 attested outright, 2 attested under the stated ӌ normalisation
(items 4, 10), 1 attested-but-unprintable correctly carried descriptively
(item 14), 1 not found correctly GAPped (item 15). Zero invented forms.

## 5. Rulings this checker can give, and seats carried open

Ruled by this checker on the evidence above:
- The қ repairs, the GAP discipline (gardens ≠ paradise; Fire predicated
  alone takes no hell marker; resurrection verb seated, noun GAPped),
  the 109 пазыр- seating, the 94:5–6 identity, and the master-defect
  renderings (11:2, 12:96 family) all STAND.
- The Purple candidates are measurements, not defects: the 26 sub-0.50
  verses and the short-verse outliers sampled are complete renderings.

Carried open explicitly (no harmonisation by this checker; each needs
Robert's ruling or a native reviewer's word before landing):
the Hour three roads (§3); Jacob (3 forms), Abraham (2 forms) and Moses
(2 forms) name unification (§3); the Surah 55 refrain two forms (§3);
Saqar Сакар/Сахар; the Crusher Оодачатхан/Сындырчатхан seam at 104:4–5;
Throne Трон vs Орын (17:42); Hereafter marker vs соондағы чуртас roads;
73:1/74:1 identical rendering of differing master words; 56:74 vs 56:96
glorify frames; 112:2 "the Absolute" descriptive vs GAP; 3:49 leprous
descriptive vs 5:110 GAP; 59:22–24 divine-names seats (Designer weakest);
Ахмад at 61:6; the Day-names family held distinct; [GAP: ruby] at 55:58.

## Gate statement

With this report the independent-checker gate is COMPLETE. The lane is
certified as a faithful, honestly GAP-marked DRAFT — NOT PUBLISHED, with
the open seats above disclosed on the record. Landing remains a separate
desk act under the Pipeline Landing Authorization and is not performed
or authorised by this report. No git command was run; nothing was copied
to ~/workspace/robert-tilford-quran; no build text was edited.
