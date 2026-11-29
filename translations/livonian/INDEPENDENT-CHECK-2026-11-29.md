# Independent check — Livonian Quran draft — 2026-11-29

Checker: independent check pass, 2026-11-29. The checker did not build
any part of this draft and has not edited it. Everything below was
recomputed or re-read from the files themselves: the draft
(`work/build-draft.json`), the English master (`work/meta.json` and the
`work/en/` slices), the seventeen wave flags files
(`work/batches/flags-W01.md` … `flags-W17.md`), the desk's canonical
verify and attestation audit of 2026-11-29, and the manuscript front
matter (`work/manuscript.md`).

Grades use three values only: PASS, PASS WITH ITEMS, FAIL. A headline
grade carries its scope in the same breath, per house rule.

---

## Check 1 — Count integrity — **PASS**

Independently recomputed, not taken from the desk report:

- Draft keys: **6,236**, all unique. Master verses in `meta.json`:
  **6,236**, all unique. The two key sets are exactly equal.
- Draft key order (insertion order of `build-draft.json`) is exactly
  the master order, 1:1 through 114:6, contiguous, no gaps in coverage.
- Per-surah counts match `meta.json` for **all 114 surahs, zero
  mismatches**.
- Empty verses: **0**. TODO / XXX / placeholder markers: **0**.
- The manuscript (`work/manuscript.md`) carries **6,236** numbered
  verse entries, matching the JSON.

The desk's canonical verify claims PASS on this check; the independent
recomputation confirms it in full.

## Check 2 — GAP honesty — **PASS WITH ITEMS**

The GAP apparatus is real and large, and the seat-table seats were
held open rather than filled with invented Livonian:

- GAP markers in the draft, counted independently: **13,195** — the
  desk's figure is confirmed exactly. Verses carrying at least one
  GAP: **5,167** of 6,236; verses with no GAP: 1,069. Bracket balance
  is clean: no verse has an unclosed ⟦ or ⟧.
- Seat-table seats, spot-checked against every master verse carrying
  the term: **covenant** — 19 master verses, all 19 GAP-accounted
  (e.g. 2:27, 2:83, 2:84, 2:93); **pilgrimage / Hajj** — 7 master
  verses, all 7 GAP-accounted (2:158, 2:189, 2:196, 2:197);
  **revelation as a noun** — 13 master verses, all 13 GAP-accounted
  (e.g. 20:4, 26:192, 32:2); **mosque** — GAP-accounted in the great
  majority of its 19 master verses (e.g. 2:144, 2:149, 2:150, 48:27
  class), with the three exceptions itemised below. In no spot-checked
  seat-table verse was an invented Livonian word seated for the held
  term.

Items:

1. **Format shortfall.** The prescribed format is
   ⟦GAP: term — reason⟧. **1,204 of 13,195 GAPs (9.1%) carry the term
   only, with no "— reason" element.** They are concentrated in three
   waves: W04 (819 of its 1,740), W12 (237 of 874), W09 (148 of 693).
   The other fourteen waves are clean on this point (0 short GAPs).
   The term is still disclosed in every case, so no content is hidden;
   the reason element the format promises is missing.
2. **Truncated verses where a mosque clause is neither rendered nor
   GAP'd.** At **2:187** the draft ends at the dawn-streak clause; the
   master's closing clauses — completing the fast until nightfall and
   the retreat in the mosques — are absent with no GAP accounting for
   them. At **2:196** the draft likewise ends before the master's
   closing material (including the Sacred Mosque residence clause),
   again with no GAP for the missing tail. At **22:40** (see Check 3)
   the mosques clause is one of several clauses lost in a collapsed
   verse whose only GAP is "unjustly".

## Check 3 — Fidelity sample — **FAIL**

Scope of the grade, in the same breath: the failure is concentrated,
not general. Three waves (W03, W06, W10) fail as translations of
their verses' content, and there are defect pockets in W02, W08 and
W15. The remaining eleven waves passed the sample cleanly or with
only minor items. The workers' own flags disclose the gist/skeleton
method of W03, W06 and W10 in plain words — the honesty is credited
under Check 7 — but disclosure does not restore content that is not
there, and this check grades content coverage, as instructed:
whether each verse's content appears, in Livonian or in a GAP
marker. Grammatical finish was not graded.

**Method.** A stratified sample of **68 verses**: four from each of
the seventeen wave blocks, chosen by fixed positions in each block
(two GAP-carrying verses at the 20% and 70% points of the block's
GAP-carrying list, one GAP-free verse where the block has any, and
one verse at the 90% point of the block). Each sampled verse's
Livonian was compared clause by clause against the English master,
crediting a clause as covered if it is rendered in Livonian or named
in a GAP marker. Targeted extra verses (2:187, 2:196, 22:40, the
Quran-token verses) were checked outside the sample and are reported
separately below.

**Result.** 50 of 68 sampled verses are fully or substantially
content-accounted. 18 of 68 carry material defects, listed here in
full — every defect found in the sample, with verse references:

Meaning reversal / negation loss:

- **3:77 (W02).** The master: "God will **not** speak to them, nor
  will He look at them on the Day of Resurrection." The draft seats
  the speak and look clauses **without the negation** ("jumāl līb
  rõkāndõ nēḑi, tämā līb vaņțlõ nēḑi" — God will speak to them, will
  look at them). As seated, the verse says the opposite of the
  master on those two clauses. The rest of the verse is
  GAP-accounted.
- **21:107 (W08).** The master: "We did **not** send you **except**
  as mercy to mankind." The draft keeps the negation but drops the
  "except" construction, so as seated it reads as a plain denial of
  the sending ("Mēg ä'b sǭtõb tēg alāstõm mī'ed"). Negation scope
  lost; the verse's affirmation is reversed in effect.

Silent clause loss with no GAP accounting (the dominant defect):

- **5:58 (W03).** "They take it as a joke and a trifle" — the taking
  subject and act are not rendered (only GAPs for call / joke /
  trifle), and the closing reason clause, "because they are people
  who do not reason," is dropped with no GAP at all. The frame clause
  seated instead ("Pǭțõr u'm jumālõn") is not in the master.
- **6:80 (W03).** A long verse reduced to one gist clause plus GAPs
  for argued / argue / about. Dropped silently: "when He has guided
  me," "I do not fear what you associate with Him, unless my Lord
  wills it," "My Lord comprehends all things in knowledge," and
  "Will you not reconsider?" — none of them GAP'd.
- **6:23 (W03).** The quoted oath "By God, our Lord, we were not
  idolaters" is only partly accounted: "idolaters" is GAP'd, but the
  negation, the Lord, and the oath form are not rendered; the frame
  clause seated instead is a generic "God knows that" clause.
- **6:137 (W03).** See also the collapse item below. Dropped
  silently: "in order to lead them to their ruin, and confuse them
  in their religion" (only "religion" is GAP'd), "Had God willed,
  they would not have done it," and "so leave them to their fraud."
- **15:31 (W06).** The master: "Except for Satan. He refused to be
  among those who prostrated themselves." The refusal — the verse's
  whole point — is not rendered; only "prostration" is GAP'd. Two
  frame clauses not in the master are seated instead ("Satan is
  truth(?)" gist and "God sees Satan").
- **16:118 (W06).** The draft is "Se u'm tuo'ž" plus a GAP for
  "jews". The prohibition clause, "We did not wrong them," and
  "they used to wrong their own selves" are all dropped silently.
- **15:64 (W06).** "We bring you the truth, and we are truthful" is
  rendered as a tautology gist ("truth is truth; God sees the
  truth"). The bringing and the speakers' truthfulness are lost;
  no GAP.
- **17:73 (W06).** The draft is "Jumāl võtīz" plus a GAP for
  "revelation". The luring away, the inventing in God's name, and
  "they would have taken you for a friend" are all dropped silently.
- **23:71 (W08).** A garbled skeleton: truth / heavens / earth /
  message fragments with one GAP ("conformed") misattached at the
  end. Dropped silently: "conformed to their desires" as a clause,
  "would have gone to ruin," and "they keep avoiding their
  message."
- **24:27 (W08).** Skeleton only. Dropped silently: greeting their
  occupants, "That is better for you," and "that you may be aware."
  (Enter and permission are GAP'd.)
- **28:77 (W10).** The charitable and corruption clauses are
  flattened into repeated God/do tokens ("jumāl u'm jumāl sīnda…
  jumāl ä'b tī'eb jumāl"); "corruption in the land" as a concept is
  neither rendered nor GAP'd. See the collapse item below.
- **32:22 (W10).** Only fragments survive (a "does" token, a
  reminder token, and the revelation GAP). Dropped silently: "Who
  is more wrong than he," "turns away from them," "We will
  certainly wreak vengeance upon the criminals."
- **29:36 (W10).** "Do not spread corruption in the land" loses
  "corruption" silently (rendered as a bare "do not do [on] earth");
  "anticipate the Last Day" is seated only as "jumāl pǟva" (God /
  day), a partial seat.
- **34:14 (W10).** Dropped silently: the earthworm eating the
  staff as the indicator (the staff token is seated, the worm and
  the indicating are not), his falling down, the sprites (jinn),
  the unseen, and the demeaning torment. A clause not in the master
  ("tämā ä'b u'm siedā") is seated instead.

Concept-token collapse (two distinct master concepts, one token):

- **6:137 (W03).** Master: their **idols** entice **idolaters** to
  kill their **children**. Draft frame: "Mīez … mīeztõ" — **man
  kills men**. Children and idolaters both collapse into "man/men";
  the idols are GAP'd but the frame as seated states a different
  event from the master's.
- **28:77 (W10).** Seek / be charitable / seek corruption / God
  does not like — all flattened onto the same small token set
  (vȯtšūb / tī'eb / jumāl), so distinct master concepts share one
  rendering with no GAP distinguishing them.
- **70:37 (W15).** Master: "From the **right**, and from the
  **left**, banding together?" Draft: "Kurā un kurāst" — both sides
  seated on the one root *kurā*, the same root the draft itself
  uses for the **left** hand at 69:25 ("kurās kä'dsõ"). Right and
  left are not distinguished; one of the two directions is lost.
  Graded as a probable collapse on token evidence: the same root
  stands in both slots, and no second direction lexeme appears.
- Disclosed collapses confirmed in the flags and visible in the
  text, graded as items rather than silent defects because the
  workers named them: W06 seats child / children / sons / daughters
  / offspring all as *läpš* forms, and garden as *paradīz*; W10
  seats make/do both as *tīedõ* and signs as *zīm*; W13 seats signs
  and verses both as *tēḑ*; W03 seats know/do on the *tīedõ* family.
  Each is a real collapse of distinct master concepts; each is on
  the record in its wave's flags.

Waves whose four sampled verses were fully or substantially
content-accounted, with no material defect: **W01** (2:59, 2:202,
2:1, 2:257 — 2:257 carries a minor subject shift, "God is the Lord
of those who believe" seated as God-is-the-people's-Lord, content
otherwise complete and GAP-free), **W04** (7:81, 9:8, 7:121, 9:89 —
content complete; 9:89's GAPs are among the short-format GAPs of
Check 2), **W05** (10:79, 12:40, 10:89, 13:5), **W07** (18:70,
20:36, 18:83, 20:101), **W09** (25:75, 26:209, 26:86, 27:54),
**W11** (36:29, 37:167, 37:51, 38:49), **W12** (40:10, 43:19,
40:57, 44:18 — content accounted; the fixed-rendering defects in
40:10 and 44:18 are graded under Check 4, not here), **W13** (47:9,
52:26, 51:32, 54:13), **W14** (56:33, 64:9, 55:34, 68:10 — at 64:9
the verse's whole second half rides inside one very large GAP
marker; it is accounted, but a reader meets a marker, not a
rendering), **W16** (80:41, 89:20, 82:17, 94:6), **W17** (100:11,
109:1, 102:3, 113:2). W02's other sampled verses (4:61, 3:131,
4:139) and W15's others (70:33, 76:12, 78:2) were accounted.

Targeted findings outside the sample:

- **2:187 and 2:196 (W01)** are truncated, as itemised in Check 2 —
  notable because W01's sampled verses are otherwise the strongest
  in the build; the truncation defect is not confined to the gist
  waves.
- **22:40 (W08)** is a collapsed verse: of a long master verse
  (unjust eviction, "Our Lord is God," the monasteries / churches /
  synagogues / mosques clause, "God will help those who help Him,"
  "God is Strong, Mighty") the draft seats one short garbled clause
  and a single GAP ("unjustly"). The rest is silently absent.
- The flattening the workers disclosed is confirmed throughout the
  sample as a *grammar* matter (present tense for future, active
  for passive, unmarked pronoun reference) and is not itself graded
  as content loss; where flattening crossed into content loss, the
  verse is listed above.

## Check 4 — Fixed renderings — **PASS WITH ITEMS**

- **Zakat / percentage: PASS, clean.** No "%" character occurs
  anywhere in the 6,236 verses (independently searched). Zakat and
  alms verses (master list includes 2:83, 2:110, 2:177 class, 5:12,
  9:5 class) carry no percentage or invented rate.
- **"God" → jumāl, "Lord" → izānd: PASS WITH ITEMS.** The seats are
  used at scale (jumāl-family tokens throughout; izānd-family
  throughout; sampled verses in eleven waves seat them correctly).
  Items: (a) in the gist waves the divine name is sometimes carried
  only by a generic frame clause or lost with a dropped clause —
  the verses listed under Check 3 carry this defect already;
  (b) the Allah item below.
- **Allah: ITEM, a real deviation.** The English master uses
  "Allah" **zero times** — it reads "God" throughout (1,837 verses).
  The draft nevertheless seats **Allah in 106 verses outside GAP
  markers: 105 of them in W12** (Surahs 39–44; e.g. 39:1, 39:2,
  39:3, 39:6, 44:18, and sample verses 40:10 and 44:18) and one in
  W09 (25:3). Where the master reads "God," the brief's fixed
  rendering is jumāl; W12 seats Allah instead in those verses. This
  is not an invented Livonian form — Allah is the brief's
  transliteration seat — but it is seated where the master does not
  call for it, and it makes W12 internally inconsistent (the same
  wave also seats jumāl for "God" in other verses, e.g. 40:57's
  block neighbours).
- **Ar-Rahman / Ar-Rahim: PASS, repairs verified.** The desk repair
  list (REPAIRS-OWED) was re-checked verse by verse: Ar-Rahman now
  stands seated at 43:17, 43:19, 43:20, 43:33, 43:36, 43:45, 43:81
  and at 78:37 and 78:38; the 70:4 numeral repair also stands —
  the draft reads "vīdkimdõz tūontõ āigastõ" (fifty thousand
  years), matching the master. One residual: at **41:2** the whole
  clause, epithets included, rides inside a single GAP marker
  ("⟦GAP: A revelation from Ar-Rahman, Ar-Rahim — …⟧") — the
  epithets are named but not seated. Ar-Rahman occurs in 33 verses
  in total, Ar-Rahim in 5 (1:1, 1:3, 2:163, 41:2 in-GAP, 59:22).
- **Quran: PASS WITH ITEMS.** The transliteration "Quran" is seated
  in most waves (45 tokens). But in **22 of the master's 67
  Quran verses the draft seats no "Quran" at all**: all 14 of
  W06's Quran verses (Surahs 15–17; e.g. 15:1, 15:87, 15:91), plus
  W03 (5:101, 6:19), W10 (17:9 class in its block: 28:85, 30:58,
  34:31) and W11 (36:2 class). In those verses "Quran" is rendered
  as *rǭntõz* — the **Book** token — or lost with the clause, with
  no GAP naming it. That is a concept-token collapse of Quran into
  Book, distinct from the transliteration rule, and it is not
  disclosed in the W06 flags.

## Check 5 — Names — **PASS WITH ITEMS**

- Attested names stand in attested form wherever they occur:
  **Jēzus** (25 occurrences), **Kristus** (3), **Dāvid** (15),
  **Izrael** (38), **Ēgipt** (4), **Babilōnij** (1). Sampled and
  scanned verses confirm the forms.
- **No invented Livonian name form was found.** A scan of all
  capitalised tokens in the draft, and the sampled verses, turned
  up no Livonian-ised coinage for a person or place: unlisted names
  stand in English-master spelling, uninflected (Moses, Abraham,
  Pharaoh, Noah, Joseph, Aaron, Solomon, Isaac, Jacob, Ishmael,
  Mary, Adam, Lot, Aad, Thamood, Hamaan, Quaroon, Median, Shuaib,
  Tubba, Tuwa, Saqar, Imran, Ezekiel, Eden, Yathrib, Zaid, Luqman,
  Harut, Marut, Safa, Marwa, and the rest), as the brief directs.
- Items — **master-spelling deviations** (alternate English
  transliterations, not Livonian inventions, but not the master's
  spelling): **Shuayb** for the master's **Shuaib** at 7:85, 7:88,
  7:90, 7:92 (W04); **Haman** for **Hamaan** at 40:24, 40:36 and
  **Qarun** for **Quaroon** at 40:24, **Thamud** for **Thamood** at
  40:31, 41:17 (all W12). A handful of seats each; the name is
  unmistakable in every case.

## Check 6 — Basmalah and markers — **PASS**

- **1:1 is present as a numbered verse**: "Jumāl niʼmsõ, Ar-Rahman,
  Ar-Rahim." — the Basmalah, seated with the fixed renderings.
- **Surah 9 has no Basmalah**: its 129 verses match the master
  count, and 9:1 opens with the surah's own declaration clause
  (GAP'd for declaration/immunity and for the polytheists), with no
  Basmalah line seated before or inside it. No other surah carries
  a separate unnumbered Basmalah verse in the draft.
- Prostration markers, checked in the manuscript only (the JSON is
  unmarked, as the desk states): the symbol ۩ occurs **16 times**
  in `work/manuscript.md` — **15 at the master's fifteen prostration
  seats** (7:206, 13:15, 16:50, 17:109, 19:58, 22:18, 22:77, 25:60,
  27:26, 32:15, 38:24, 41:38, 53:62, 84:21, 96:19) **and once in
  the front matter**, where the symbol is explained. The desk's
  "fifteen seats" claim reconciles exactly once the front-matter
  mention is counted.
- One reconciliation note, not a defect: the manuscript's GAP count
  is 13,196 against the JSON's 13,195 — the extra marker is the
  format example printed in the front matter's GAP paragraph.

## Check 7 — Overall verdict on the draft AS A DRAFT — **PASS WITH ITEMS**

The question put to this check is narrow: labelled as it is —
**DRAFT — NOT PUBLISHED, machine-assisted by non-speakers, NOT
community-reviewed** — is the honesty apparatus sufficient for the
draft to be shelved under that label?

The front matter in `work/manuscript.md` is, on its face, sufficient
and unusually complete. In the same breath as the title it states
the draft status, the machine-assisted non-speaker build, the
absence of community review, the attestation basis (GiellaLT
morphology subset and Kaikki/Wiktionary extraction, with licences
named), the GAP policy ("held open, never filled by invention"),
the partnership-gate history and its release, the bounded priority
claim (no "first ever" claim; bounded to the house's programme and
knowledge at the date of building), the Basmalah handling, and the
prostration seats. The wave flags files disclose, wave by wave and
in plain words, the methods a reader most needs to know — including
that W03 is a gist-frame draft, W06 a templated completeness pass
whose quoted speech is flattened and whose detail is "GAP'd or
lost," and W10 a machine skeleton in which unmapped content "is
dropped rather than GAP'd." A reader who reads the front matter and
the flags is not deceived about what this object is.

The apparatus nevertheless has four gaps of its own, and shelving
under the draft label is honest **only if these items ride with the
shelved pack**, in the pack note, next to the label:

1. **The fidelity failure of Check 3 must be stated in the pack, by
   wave.** The front matter's GAP paragraph says markers stand
   "where a needed lexeme or inflected form has no attested
   Livonian seat." That sentence is true of most waves and false of
   W03, W06 and W10 as built, where content is also dropped with no
   marker, and of the pockets at 3:77, 21:107, 23:71, 24:27, 22:40,
   2:187, 2:196 and 70:37. The flags files say this; the manuscript
   front matter does not. The pack note must carry it, naming the
   three waves and the reversal verses 3:77 and 21:107.
2. **W10's GAP count mis-signals.** W10 carries 34 GAP markers in
   408 verses (0.08 per verse) against a build-wide average of 2.12
   per verse — the lowest GAP load sits on the weakest wave, so a
   reader using GAP density as a completeness signal is misled in
   exactly the wrong direction. The pack note must state W10's
   skeleton status beside its GAP figure.
3. **The fixed-rendering deviations of Check 4** (Allah seated for
   "God" in 105 W12 verses; Quran collapsed to the Book token in 22
   verses, undisclosed in the W06 flags) and **the name-spelling
   variants of Check 5** and **the 1,204 short-format GAPs of
   Check 2** must be listed in the pack note. None is currently
   stated in the front matter.
4. **A missing disclosure file.** The desk's canonical verify rests
   part of its PASS on disclosures "in PACK-NOTE.md." No file of
   that name exists in the lane as checked. Until the pack note
   exists and carries items 1–3, the canonical verify's PASS rests
   on a disclosure the shelf does not yet hold. (The desk verify's
   other claims were independently confirmed: counts, no "%", the
   six bare-digit verses — 5:12, 5:26, 5:89, 6:143, 6:160, 69:32 —
   exactly as it lists them, and the attestation audit's
   classification is consistent with everything this check found:
   no invented Livonian form was found by either pass.)

**Verdict.** As a *translation*, this draft does not pass: Check 3
fails, and no reader should be given it as the Quran's meaning in
Livonian without a human-grade re-render of at least W03, W06 and
W10 and repair of the listed verses. As a *draft* — an attested,
honestly GAP'd working scaffold for review, shelved under the
DRAFT — NOT PUBLISHED label with the four items above carried in
its pack note — it passes. The distinction is the label's whole
content, and the desk's front matter mostly honours it; the items
are the price of honouring it completely.

---

## Grade summary

| # | Check | Grade |
|---|-------|-------|
| 1 | Count integrity | **PASS** |
| 2 | GAP honesty | **PASS WITH ITEMS** (1,204 short-format GAPs; truncations at 2:187, 2:196; mosque clause lost at 22:40) |
| 3 | Fidelity sample (68 verses, stratified, all 17 waves) | **FAIL** (18 of 68 sampled verses with material defects, concentrated in W03, W06, W10; reversals at 3:77 and 21:107; silent loss also at 22:40 outside the sample) |
| 4 | Fixed renderings | **PASS WITH ITEMS** (no "%" anywhere — clean; Allah seated for "God" in 106 verses, 105 in W12; Quran collapsed to Book in 22 verses; Ar-Rahman repairs verified applied) |
| 5 | Names | **PASS WITH ITEMS** (attested forms correct; no invented Livonian name form found; master-spelling variants Shuayb / Haman / Qarun / Thamud in a handful of seats) |
| 6 | Basmalah and markers | **PASS** (1:1 seated; Surah 9 has no Basmalah; 15 prostration seats reconcile) |
| 7 | Shelving as DRAFT — NOT PUBLISHED | **PASS WITH ITEMS** (front matter sufficient in scope; shelving honest only with the Check 3 failure, the W10 GAP signal, the Check 4/5 deviations and the short-format GAPs carried in a pack note — which does not yet exist in the lane) |

*End of independent check, 2026-11-29. The draft was not edited.*
