# Evenki (evn) Quran — INDEPENDENT CHECKER REPORT, 2026-11-29

Checker: independent checker (did not build any batch of this lane).
Object checked: `work/build-draft.json` (MD5 re-computed by this checker:
51eea6471e55dfd3d2c9a69a5cf0f30f), against `master-verses.json`
(Locked English Master; sha256 re-computed by this checker:
c9c0228808f847f38c4a91d964ac1cf720c331da5758f98399931c0411b426ab —
matches the BUILD-SPEC figure exactly) and the held lexicon witnesses
(`glossary.md`; `sources/lexicon-kaikki-evenki.json`, 592 headwords;
`sources/lexicon-inel-stems.json`, 995 stems).
Status of the lane: DRAFT — NOT PUBLISHED. Nothing in this report lands,
publishes, or edits any build text. No build file was modified by this
checker; this report is the checker's only write in the lane.

## VERDICT: PASS WITH ITEMS

Grounds in one breath: the headline census re-verifies exactly by this
checker's own machine count (6,236 entries, 6,236 unique keys, zero
duplicates, contiguous 1:1–114:6 in exact master order, per-surah counts
matching the master at all 114 surahs, 4,661 GAP markers across 2,672
verses in 47 distinct terms, zero forbidden codepoints, zero retained
Latin outside GAP markers, zero verses under the 0.35 token floor);
the 50-verse fidelity sample found no dropped clause and no added
material outside the seats the batch notes themselves disclose; and
the 15-form attestation spot-check found 13 forms supported by the held
witnesses and 2 forms carried below as CANDIDATES, with no form shown
to be invented. The items carried in §5 are disclosed divergences that
need a ruling (Robert's, or a native reviewer's) before any landing —
they are not build failures, and this checker has not harmonised any
of them. The lane stands DRAFT — NOT PUBLISHED.

## 1. Headline census — re-verified by this checker's own machine count

- Batch files on disk: 250. Merged draft entries: 6,236. Unique keys:
  6,236. Duplicates: 0. Key order equals master order exactly;
  contiguity 1:1–114:6 holds; per-surah counts match the master at
  all 114 surahs (no mismatches).
- GAP census: 4,661 markers across 2,672 verses, 47 distinct terms,
  identical in total and term count to the build log's final cumulative
  line (Wave 84). Term counts as counted by this checker: faith 1,371;
  messenger 381; revelation 339; mercy 315; forgiveness 286; worship
  202; sin 191; soul 139; scripture 137; hell 137; prayer 132;
  resurrection 121; paradise 106; hereafter 102; angel 91; Satan 84;
  repentance 79; prophet 78; truth 61; judgment 53; covenant 49;
  alms 46; the Last Day 24; mosque 20; pilgrimage
  19; adultery 19; devils 17; fasting 15; temple 9; Sabbath 7;
  Holy Spirit 6; sacrifice 3; pearl 3; camel 3; ape 2; witchcraft 2;
  coral 2; and one each of last day (the lower-case form, at 2:8 —
  see §5), Spirit (4:171), Last Judgment (6:62),
  brocade, ruby, pomegranate, monasticism, fig (95:1), olive (95:1),
  elephant (105:1). No novel marker terms beyond the lane's own
  disclosed census.
- Forbidden codepoints in the full draft text, counted by this
  checker: ң (U+04A3) 0; Ң (U+04A2) 0; ӣ (U+04E3) 0; Ӣ (U+04E2) 0;
  ү (U+04AF) 0; Ү (U+04AE) 0. The BUILD-SPEC seats hold throughout:
  Ӈ (U+04C7) 303 and ӈ (U+04C8) 18,141 occurrences; combining macron
  U+0304 21,246 occurrences. The desk repairs recorded in the build
  log (the Wave 12 precomposed ӣ conversions, the W13A ү conversion,
  the W9C моӈон conversion) all hold in the merged draft.
- Retained Latin outside GAP markers: 0 verses, 0 characters, counted
  by this checker after stripping every [GAP: …] marker. The build
  alphabet rule (Cyrillic + Ӈӈ + U+0304 outside markers) holds.
- Token ratios vs master (whitespace tokens, this checker's count):
  minimum 22:43 at 0.400, maximum 69:1 at 3.500, zero verses under
  the 0.35 floor, 12 verses under the 0.50 candidate line: 22:43
  (0.400), 75:39 (0.417), 37:172 (0.429), 53:20 (0.429), 81:3
  (0.429), 81:8 (0.429), 81:18 (0.429), 22:61 (0.440), 54:41 (0.444),
  55:10 (0.444), 26:39 (0.455), 10:6 (0.480). Every one of these
  that falls in the fidelity sample (§2) reads as a complete
  rendering of a short or list-form master verse; the ratios are
  measurements, not defects.

## 2. Fidelity sample — 50 verses read against the master

Sample: the required seats (2:282; the ten surah 77 refrain
occurrences 77:15, 19, 24, 28, 34, 37, 40, 45, 47, 49; 94:5–6; the
full surah 109 cycle 109:1–6; 80:42; 83:1–3; 95:1; 105:1; 113:4;
114:4–6) plus a stratified spread of this checker's choice across
early, middle and late surahs, including every sub-0.50 candidate
that could be read in context (1:1, 1:5, 2:5, 2:255, 3:45, 3:51,
5:3, 5:119, 6:62, 10:6, 12:101, 22:43, 22:61, 26:39, 37:172, 56:74,
69:1, 75:39, 81:8, 92:13, 96:18).
Findings count: 0 dropped clauses, 0 added-material findings
requiring repair. Two observations are carried to §5 as ruling
items, not failures (the surah 77 refrain synonym collapse, and
the 69:1 marker-pair expansion). Per-verse notes on the required
seats:

- 2:282 (ratio 0.85; 194 draft tokens / 227 master): clause-complete
  against the master — debt, scribe, dictation, fear of God,
  guardian, two witnesses / one man and two women, the reminder
  clause, small-or-large writing, the spot-transaction exception,
  witnesses at contract, no harm to scribe or witness, and the
  closing God-teaches / God-is-aware clauses all present in order;
  no truncation at the tail.
- Surah 77 refrain (10 occurrences): the draft prints one form
  verbatim at all ten seats («Тар инэӈиду тэде ачин гунде бэелду
  хэгды энумук бидяӈан»), exactly as the Wave 76 desk repair
  recorded — W76B's six occurrences were unified to the W76A
  rendering and the merged draft confirms the unification holds.
  The master, however, varies the addressee (liars / rejecters /
  falsifiers / deniers across the ten seats) and the draft form
  does not distinguish those four words. No clause is dropped;
  the synonym variation is collapsed. Carried to §5.
- 94:5 and 94:6: master identical, draft identical
  («Ургэнун энимкун эмэде биси», ratio 1.00 each) — correct, on
  the heaviness/lightness frame disclosed in notes-W82A.
- Surah 109 cycle (109:1–6): all four refusal beats stand
  uncompressed, clause by clause. The master's verb distinction
  is preserved structurally: "worship" (109:2–3) rides the
  [GAP: worship] marker twice in each verse, while "serve"
  (109:4–5) rides долдыми descriptively, exactly as notes-W83C
  discloses (долдыми is the attested "hear/listen" stem — the
  serve reading is the crew's disclosed descriptive choice, not
  a dropped beat). 109:6 closes on the хокто way frame, ratio 0.89.
- 80:42: both master predicates present (the faithless on the
  [GAP: faith] ачин frame, the vicious descriptively).
- 83:1–3: the defrauder cycle is complete — woe (83:1, on the
  таӈми counting frame), taking in full (83:2, ratio 0.54, both
  clauses present), and cheating when measuring or weighing to
  others (83:3, таӈми + локоми, with улэк- "lie" carrying the
  cheat). No clause dropped.
- 95:1: the oath is carried whole on the two new GAP terms,
  [GAP: fig] and [GAP: olive], with the oath verb seated
  (манни гунми) — no form invented for either fruit, as
  notes-W82A discloses.
- 105:1: the Elephant people are carried on the single new
  [GAP: elephant] marker inside a complete rendering of the
  master's question (notes-W83B disclosure confirmed in the text).
- 113:4: the sorcery clause stands on the [GAP: witchcraft]
  marker alone — the W2B marker precedent (the marker also
  stands at 2:102) rather than the later descriptive саман
  magic frames (the W9C/W20A/W33A practice, surah 20 among
  them). Both roads
  exist in the lane; the choice at this seat is carried to §5.
- 114:4–6: the whisperer is NOT seated on [GAP: Satan] (the
  master does not name Satan in 113–114), riding the
  ичэми ачин гунде descriptive frame; 114:5 whispers into
  hearts (ме̄вар, the attested heart word in possessive form);
  114:6 jinn on the unseen-beings frame (ичэми ачин биси бэел).
  All three verses clause-complete, exactly as notes-W84A
  discloses.
- Long-verse seats 2:255 (ratio 0.90) and 5:3 (ratio 1.01): read
  in full; both clause-complete, including the Throne at 2:255
  on the хэгды билэ descriptive frame and the named Ислам at
  5:3 inside the [GAP: faith] frame.
- Sub-0.50 candidates read in full (10:6, 22:43, 22:61, 26:39,
  37:172, 75:39, 81:8): each is a complete rendering — 22:43 is
  a two-name list item in the master and is complete as a list
  item; 22:61 carries both mergings and the Hearing/Seeing
  close; 10:6 carries alternation, creation, and signs for the
  aware. Not defects.
- 69:1 (ratio 3.50, lane maximum): "The Reality" is rendered
  [GAP: resurrection], [GAP: judgment] — тэде бими, the
  marker-pair expansion disclosed at 69:1–2 in the build log
  (the 56:1 practice). It adds markers the master's two words
  do not name; it is disclosed, and it is carried to §5 as an
  expansion seat, not counted as added material requiring
  repair.

## 3. Attestation spot-check — 15 forms against the held witnesses

Checked against `glossary.md` and `sources/lexicon-kaikki-evenki.json`
headwords, with `sources/lexicon-inel-stems.json` as the second held
witness. Forms are cited in the form the draft prints them.

1. буга (God) — ATTESTED (Kaikki: "sky, heaven; world"). The God
   use is the BUILD-SPEC's disclosed seat (sky/world word seated
   for God with the ethnographic disclosure); the form itself is
   fully supported.
2. хокто (path/guidance) — ATTESTED ("way, path, trail").
3. дукувун (Book/writing) — ATTESTED ("letter (written message)").
   The revealed-Book use is the lane's disclosed extension of an
   attested writing word; see also the §5 marker item.
4. того (fire; the hell-fire descriptive road) — ATTESTED
   ("fire; warmth, heat; lightning").
5. эден (Lord) — ATTESTED ("host; master, lord").
6. ме̄ван (heart; 114:5 possessive ме̄вар) — ATTESTED ("heart").
7. дуннэ (earth/world; the ге дуннэ frame) — ATTESTED
   ("earth, world").
8. алагуми (teach) — ATTESTED ("to teach").
9. таӈми (count/read; the measure and reckoning frame at 83:1–3
   and elsewhere) — ATTESTED ("to read; to count").
10. локоми (weigh; 83:3) — ATTESTED ("to hang; to weigh").
11. саман (the descriptive magic frame) — ATTESTED ("shaman");
    the frame's use for sorcery/magic is the crews' disclosed
    descriptive choice, on an attested stem.
12. тэде (true/truthful; 5:119, 77 refrain, and plain uses) —
    ATTESTED as a form, but the held Kaikki gloss is the noun
    "faith, belief" — the very technical sense the gate holds
    under [GAP: faith] and Wave 1 declined to seat тэде for.
    The draft's truth/truthful use therefore rests on a form
    whose held gloss points the other way. Carried in §5 with
    the 5:119 seat; not ruled on here.
13. энумук (the woe/suffering seat, хэгды энумук) — ATTESTED
    ("sickness"); the woe use is a disclosed semantic extension
    of an attested stem (great sickness/suffering), consistent
    across the lane (2:79 precedent onward).
14. мусун (the Spirit seat, descriptive at 15:29, 16:2, 17:85,
    19:17 and elsewhere) — CANDIDATE: not found in `glossary.md`
    or in the Kaikki headwords. WAVE0-ATTESTATION-2026-11-29.md
    cites мусун (spirit / vital force) from the ethnographic
    record, but that support is not in the held lexicon files
    this checker was given. Reported as a candidate, not a
    verdict.
15. екэ (the Jews seat at 6:146, 9:30, 16:118) — CANDIDATE for
    the use made of it: the form is attested in the held
    witnesses, but its held gloss is "Yakut, Sakha (person)" —
    no held gloss supports the Jews reading. The crews flagged
    this as a soft seat at every occurrence (W13B precedent);
    the checker's finding agrees with their disclosure and adds
    nothing beyond it. Reported as a candidate, not a verdict.

Result: 13 forms attested in the held witnesses (several carrying
disclosed semantic extensions, each disclosed in the batch notes),
2 candidates (items 14, 15), zero forms shown to be invented.

## 4. Rulings this checker can give

Ruled by this checker on the evidence above:

- The headline census, the codepoint seats (ӈ U+04C8 throughout,
  no ң, no precomposed ӣ, no ү), the zero retained Latin outside
  GAP markers, and the GAP discipline (47 terms, no novel terms
  beyond the lane's disclosed census; new terms fig, olive and
  elephant GAPped rather than invented) all STAND.
- The Purple-style candidates are measurements, not defects: the
  12 sub-0.50 verses and the ratio extremes sampled (22:43 at
  0.400; 69:1 at 3.500, a disclosed expansion seat) are complete
  or disclosed renderings.
- The surah 77 refrain unification recorded as a Wave 76 desk
  repair HOLDS in the merged draft: one form, verbatim, at all
  ten occurrences. Whether that one form should stand against
  the master's four addressee words is a ruling item (§5), not
  a repair failure.

## 5. Items standing for ruling — collected, not harmonised

Each item below stands exactly as the build log and batch notes
disclosed it. This checker has unified none of them.

1. **The Last Judgment family.** [GAP: Last Judgment] stands once,
   at 6:62 (W12B), a long-form marker occurring nowhere else in
   the lane, beside [GAP: judgment] ×53 and [GAP: the Last Day]
   ×24 — plus the lower-case [GAP: last day] ×1 at 2:8. One
   family, three marker shapes — and a capitalisation split
   inside the Last Day shape itself.
2. **The Spirit family.** [GAP: Spirit] stands once, at 4:171
   (W9C), beside [GAP: Holy Spirit] ×6 (2:87, 2:253, 5:110,
   16:102, 26:193, 40:15) — and beside the descriptive мусун
   road, which carries "spirit/Spirit" with no marker at all at
   15:29, 16:2, 17:85, 19:17 and elsewhere (see §3 item 14).
   Three roads for one concept family.
3. **The ге дуннэ hereafter seat.** At 3:45 and 3:56 "the next
   (world)" is carried descriptively as ге дуннэ with no
   [GAP: hereafter] marker, where the lane elsewhere prints the
   marker (102 uses). Logged at Wave 5 (W5B) for checker
   unification; still standing.
4. **дукувун without a scripture marker.** The Book rides the
   дукувун carrier with no [GAP: scripture] marker at, among
   others, 6:20, 6:51, 6:59, 10:37, 17:13–17:14, 20:52 (each
   disclosed in its batch notes, W11C precedent onward). This
   checker's count: дукувун appears in 278 verses, 184 of them
   without a [GAP: scripture] marker in the same verse — the
   practice is lane-wide, not a handful of seats, and whether
   the carrier alone suffices is the ruling owed.
5. **тэде at 5:119.** Truthfulness at 5:119 rides тэде
   descriptively («тэде бэел … тэде о̄мидуктын») with no
   [GAP: truth] marker, disclosed at Wave 11 (W11B); the same
   stem carries plain true/truthful uses at 6:62, 6:63, 6:66,
   6:67, 6:73, 6:75 (W12B disclosure), the surah 77 refrain,
   and "Honest" beside [GAP: Holy Spirit] in a later wave —
   while its held Kaikki gloss is "faith, belief" (§3 item 12).
   Whether тэде may carry truth at all, and whether 5:119
   needs the marker, stand together as one ruling.
6. **The 113:4 witchcraft choice.** 113:4 (and 2:102) print the
   [GAP: witchcraft] marker, on the W2B precedent, while the
   lane's later practice carries magic/sorcery descriptively
   on the саман frame (W9C, W20A, W33A). Marker road or
   descriptive road — disclosed at Wave 84 as a checker item;
   standing.
7. **The 92:13 Last/First pairing.** «Митду [GAP: hereafter]-да
   биси, нёгу-да биси» — the Last rides the hereafter marker,
   the First rides нёгу descriptively; the pairing is
   asymmetric and was flagged for confirmation at Wave 81
   (W81C). Standing.
8. **The 96:18 Guards seat.** The Guards are carried on the
   [GAP: angel] frame with ичэде бэел («Бу [GAP: angel] ичэде
   бэелва гундяӈап»), and notes-W82B asks the checker to confirm
   the seat against 74:31 (the soldiers of the Lord, carried
   descriptively as кусин бэел with the angel marker nearby).
   This checker confirms the two seats are not the same frame;
   which frame the Guards take stands for ruling.
9. **The surah 77 refrain synonym collapse** (§2): one draft
   form at all ten occurrences against the master's four
   addressee words (liars / rejecters / falsifiers / deniers).
10. **The hell roads.** [GAP: hell] ×137 stands beside the
    descriptive того road (того appears in 201 verses), with
    marker and descriptive treatments sometimes in the same
    passage (7:36/7:38/7:44 descriptive, marker once at 7:41;
    13:5 descriptive, 13:18 marker; 111:3 deliberately того
    alone because the master names a Flaming Fire, not Hell).
    The governing principle (marker when the master names Hell,
    descriptive for Fire) is practised but nowhere ruled as
    one seat.
11. **The Moses name forms.** Моисей in 88 verses against Муса
    in 43 verses (Муса from 17:2 onward, including 20:9), with
    79:15 holding Моисей where the 20:9 precedent itself
    carries Муса (disclosed at Wave 77, W77B). Two forms stand.
12. **The Hour descriptive road.** The Hour is carried
    descriptively as тэру / Тэру at 6:40 and 7:187 (W12A and
    W16A disclosures) with no marker, beside the lane's marked
    Day seats. Standing with items 1–2 as a Day/Hour family
    question.
13. **The 69:1 marker-pair expansion** (§2): [GAP: resurrection]
    + [GAP: judgment] seated for the master's two-word "The
    Reality," on the 56:1 practice, also at 69:2–4 and 69:15.
    Whether the pair may expand a master verse that names
    neither concept stands for ruling.

## Gate statement

With this report the independent-checker gate is COMPLETE. The lane
is certified as a faithful, honestly GAP-marked DRAFT — NOT
PUBLISHED, with the open seats in §5 disclosed on the record.
Landing remains a separate desk act under the Pipeline Landing
Authorization and is not performed or authorised by this report.
No git command was run; nothing was copied out of the lane; no
build file was edited — this report is the checker's only write.
