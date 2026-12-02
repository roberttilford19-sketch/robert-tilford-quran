# Dobu Rebuild — Independent Checker Report (2026-12-01)

Checker: independent checker worker, Awen by Muse by Meta. **The checker is not a native Dobu reviewer.** This report verifies machine-checkable claims — counts, seat-sets, token accounting, traceability to the attested lexicon, contamination scans, and attestation spot-checks against the named sources. It does not judge Dobu grammar, idiom, or translation quality, which no machine check at this desk can settle.

**Nothing was modified.** The manuscript, the aligned JSON, the lexicon, and every build file were read only. The v1 comparison build was regenerated in `/tmp` from the preserved v1 builder with its output directory redirected; no rebuild-folder file was written by the checker.

## Headline verdict: PASS WITH ITEMS

The manuscript is complete, internally exact, and clean on every zero-standard: 6,236 of 6,236 verses, seat-set identical to the master, word-by-word accounting exact at every one of the 6,236 verses, zero untraced Dobu tokens, zero refused pseudo-forms, zero refused epithet-class English standing outside GAP markers. The four ITEMS below are disclosure and attestation-precision items; none is a manuscript defect, and none blocks the coordinator's landing decision on the evidence.

| Figure | Records claim | Checker recomputed |
|---|---|---|
| Verses (manuscript / JSON / master) | 6,236 | 6,236 / 6,236 / 6,236 |
| GAP markers (numbered verses) | 23,871 | 23,871 |
| Verses carrying a GAP | 5,755 | 5,755 |
| Distinct GAP terms | 4,001 | 4,001 |
| Article tokens suppressed | 9,687 | 9,687 build-wide (9,351 numbered verses + 336 basmalahs) |
| Name-rule tokens / distinct | 548 / 112 | 548 / 112 |
| Verses touched by the repair | 1,399 | 1,399 (direct diff, v1 regenerated) |
| Refused pseudo-forms in output | 0 | 0 (all 12 forms) |
| Untraced Dobu tokens | — (zero standard) | 0 |

## Check 1 — Completeness: PASS

- Manuscript verse lines: **6,236**. Aligned JSON entries: **6,236**. Master extraction: **6,236**.
- Per-surah grid: contents count = chapter-heading count = built count at **all 114 surahs, zero mismatches**; verse numbering is an unbroken 1..N sequence in every surah in both the JSON and the manuscript.
- Seat-set equality: the JSON seat sequence and the manuscript seat sequence each equal the master's seat sequence exactly, in order, with **zero duplicates**.
- JSON target text vs manuscript verse text: **0 mismatches** at 6,236 seats.
- JSON English vs master English: **0 mismatches**. JSON Arabic vs master Arabic: **0 mismatches**. Manuscript Arabic line vs master Arabic at every seat: **0 mismatches**.
- The manuscript's printed Surah List sums to **6,236** ayat.

## Check 2 — Word-by-word fidelity: PASS (all verses, not a sample)

Exact per-verse accounting proved mechanically attainable, so it was run on **all 6,236 verses** (the brief's fallback sample — 200 stratified verses, seed 42, plus surahs 1, 36, 112 entire — is contained in the full run and is also clean).

- English-side accounting: for every verse, English pieces (whitespace tokens split on dashes and punctuation) = articles suppressed + GAP markers + name-rule tokens + numeric tokens + seated tokens, with **0 verses in disagreement**.
- Output-side accounting: expected output units (each GAP = 1, each seated piece = its lexicon value's word count, hyphen-joined compounds counted by their parts) = actual output units at **6,236 of 6,236 verses**, after allowing one punctuation artefact at 38:23 (a lone opening-quote character left as its own whitespace token where a GAP marker follows it; no word is dropped or added).
- Determinism: a fresh run of the builder's resolution logic over the master reproduces the stored JSON target **byte-identically at all 6,236 seats (0 mismatches)**.
- No verse drops or adds a token beyond the stated rules (articles-zero, GAP, name rule, phrase values).

## Check 3 — Traceability sweep: PASS

Distinct tokens in the Dobu verse text (GAP contents, punctuation, Arabic excluded): **1,124 distinct / 107,422 total**.

- Every distinct token traces to a merged-lexicon value (or a word of a phrase value) or to the KEEP-name list, with these traced-with-note classes: **65 distinct** hyphenated compounds whose parts each trace (e.g. `maiboꞌana-mwalatoni` ×20, `⟦GAP: idol⟧-bwagobwago` at 16:123), possessive/suffixed forms, and the lowercase KEEP surfaces `polytheists` (21), `emigrants` (2), `lot` (1), which trace through the builder's case-normalised KEEP set.
- The token `-sawesawe-na` (×2) is a hyphen artefact of an English compound whose first part suppressed; its parts trace (`sawesawe` is a lexicon value, `-na` the possessive suffix).
- The em-dash `—` (657 occurrences) is punctuation, not a word token.
- **Untraced candidates remaining: zero.** The zero-inventions standard is met.
- No front-matter furniture was found inside verse text.

## Check 4 — Contamination: PASS

Whole-word counts in the built Dobu output with GAP markers excluded (numbered verses; the chapter basmalahs were scanned the same way in the builder's own scan and add nothing):

- Refused pseudo-forms — spelling 0, unnoticed 0, yudgment 0, paladis 0, lesullektion 0, kobenant 0, wolsip 0, lebelations 0, pilglimag 0, skliptul 0, klitelion 0, sanktualy 0. **Total 0.**
- Refused/epithet class standing outside GAP markers — Messenger 0, Messengers 0, Pilgrimage 0, Hajj 0, Umrah 0, Whoever 0, Scripture 0, Hereafter 0, Almighty 0 (case-sensitive and case-insensitive counts both 0).
- English "hell" as a Dobu token: 0. The old manuscript's signature faults (is→spelling, be→unnoticed classes) are absent by the counts above.

## Check 5 — Attestation spot-checks: PASS WITH ITEMS (Item 2)

**(a) The 33-seat table.** Each seated form was searched in the Lithgow dictionary text (both `ꞌ` and `q` spellings) and in the Dobu NT text, whole-word, case-insensitive. 32 of 33 seats are attested in at least one source; the full counts:

| Seat | Form | Dict | NT | | Seat | Form | Dict | NT |
|---|---|---|---|---|---|---|---|---|
| god | Yaubada | 4 | 2,469 | | covenant | loina auwauna | 0 | 26 |
| spirit | yaluyaluwa | 8 | 367 | | alms | ꞌebwayadaita | 3 | 80 |
| heaven | galewa | 8 | 69 | | revelation | eꞌitaꞌita | 1 | 58 |
| earth | baleꞌu | 4 | 327 | | worship | bwagobwago | 2 | 31 |
| man | tai | 12 | 736 | | prayer | sidasida | 0 | 90 |
| woman | mewaine | 2 | 0 | | fasting | edidigula | 4 | 6 |
| child | gwama | 12 | 102 | | resurrection | toololimana | 0 | 55 |
| water | bwasi | 26 | 123 | | forgiveness | nuwatau | 4 | 22 |
| sun | sinala | 12 | 38 | | sin | bubuna toꞌumalina | 0 | 81 |
| name | esa | 4 | 2 | | sacrifice | taliya | 2 | 62 |
| prophet | palopita | 0 | 76 | | priest | totaliya | 2 | 83 |
| angel | anilose | 0 | 146 | | faith | emisa | 6 | 306 |
| satan | Seitani | 0 | 117 | | repentance | nuwaꞌebuni | 3 | 32* |
| mercy | nuwaꞌoleꞌole | 3 | 5 | | eternal | miyamiya ataya | 0 | 0† |
| judgment | bwaꞌomatana | 3 | 54 | | be | miya | 16 | 103 |
| paradise | sena boboꞌana | 0 | 2 | | hell | yaiyai sinabwana | 0 | 4 |
| messenger | GAP (232 markers, case-insensitive: 73 lowercase + 159 Messenger) | — | — | | | | | |

\* The repair record's whole-word count for `nuwaꞌebuni` in the NT is 31; the checker's regex count is 32 — a one-token boundary difference in tokenisation (a punctuation-adjacent occurrence), not a substance difference. The Ruling-1 verification otherwise reproduces exactly: `Keliso` 706 whole-word tokens in the NT, "Yesu Keliso" 224 hits, `qawanoi` 0 in the NT (the front matter's prayer-ruling ground).
† See Item 2.

**(b) Lexicon sample.** Random sample of 40 merged-lexicon entries, seed **20261201** (keys: crumble, garden, cuttings to plant, flying, engaged, different, bill, broad, fleet, cross, iwa, back to back, pillow, draw, swimming, treaty, carry on back, husband, didiluwaluwa, say, still, she, thy, just, squeeze coconut, several, yams, general, mortuary, pour, stripped off, sodden, sour, cheek, reply rudely, looking carefully, sense, partly, armshells, grasshoppers). **All 40 verified** against their tagged source channel: DICT entries match the finder list exactly, except bill/husband/cheek, where the finder carries the possessive citation form (`ꞌubusu-na`, `mwane-na`, `ꞌaseꞌase-na`) and the lexicon seated the stripped stem — the strip the LEXICON-REPORT discloses (237 strips). DICT-MAIN entries match the main text (form as headword, key in the first gloss segment). `thy → ꞌimu` is a coordinator-supplement entry; its claimed NT count (296) reproduces exactly. The first 10 sample values were also checked against the raw dictionary text file: all 10 present (in `ꞌ` or `q` spelling). See Item 4 for three loose sample entries.

**(c) Top 30 GAP terms.** Each of the top 30 (has 581 … whoever 106, as recomputed in Check 1's census, identical to the records' top-30 in order and count) was run through the builder's full lookup (exact, possessive, morphology): **none seats** — all 30 are genuinely unseated in the merged lexicon. The top 10 are also absent as headwords in the finder list, under their plain spelling and the obvious variants the lookup itself tries.

## Check 6 — Front matter: PASS WITH ITEMS (Item 1)

Every figure printed in the manuscript's front matter was recomputed:

- GAP census (23,871 markers / 5,755 verses / 4,001 distinct terms; the printed top-30 list): **exact**, in order and count.
- Name rule (548 tokens / 112 distinct names): **exact**.
- Articles (9,687 suppressed): **exact on the build-wide basis** — 9,351 in the numbered verses plus 336 in the 112 chapter-opening basmalahs (3 per basmalah). See Item 1.
- Prayer ruling: the front matter states *sidasida* governs over *qawanoi*; the checker confirms `qawanoi` occurs **0 times** in the NT text and `sidasida` carries the prayer seat (87 prayer-seat tokens; 148 `sidasida` output tokens including the pray seat).
- Worship spelling: `bwagobwago` only — **0 occurrences of `bwabwago` in verse text** (139 `bwagobwago` tokens, one hyphen-joined at 16:123). The single `bwabwago` string in the whole manuscript file is in the front-matter sentence that names it as refused.
- Licences: the front matter names the Lithgow dictionary (SIL, 1998) as attestation base and the Dobu NT (© 1985 Wycliffe, CC BY-NC-ND 4.0) as attestation evidence only, and states ABVD was not used — present and consistent with the lexicon's provenance tags.
- Status: **DRAFT — NOT PUBLISHED** appears in the YAML header, the title block, and the status paragraph (3 occurrences). Present and accurate; nothing in the folder has been landed on any shelf.

## Check 7 — Repair confinement: PASS

Method: the direct diff. No v1 output file survives, but the v1 builder survives (`build_dob_rebuild_v1.py`); the checker regenerated the v1 build in `/tmp` with only its output directory redirected, and the regeneration reproduces the repair record's v1 figures exactly (22,158 GAP markers, 5,625 GAP verses, 3,763 distinct GAP terms, 2,293 name tokens / 354 distinct), which validates the regeneration as the true v1.

- Verses whose target differs between v1 and the current build: **1,399 — exactly the repair record's claim.**
- Confinement: every one of the 1,399 changed verses contains a token in the repair's change classes — the 242 classified GAP surfaces, the Ruling-1 seats (repentance / messiah / christ), or the lowercase KEEP-name class (Item 3). **Violations: 0.**
- GAP arithmetic now reconciles exactly (see Item 3): 22,158 + 1,752 (classified surfaces GAP'd) − 24 (lowercase KEEP names GAP→verbatim) − 15 (lowercase repentance GAP→seat) = **23,871**, the counted figure.
- Repair seat claims verified in output: `Keliso` 11 tokens (Messiah 9 + Christ 2); repentance seat 21 tokens, 0 GAP.

## ITEMS

**Item 1 — Mixed counting bases in the build report's tables (disclosure precision, no figure wrong).** The seat census counts tokens over the numbered verses **plus** the 112 chapter-opening basmalahs, while the GAP census beside it counts numbered verses only. The difference is material at two seats: god is printed as 2,957 tokens, of which 2,845 are in numbered verses and 112 are the basmalahs' "God"; name is printed as 161, of which 49 are in numbered verses and 112 are the basmalahs' "name". The article figure (9,687) is likewise build-wide (9,351 + 336). Every printed figure is arithmetically correct on its basis; the basis is not stated in the seat table. Recommended: a one-line basis note in BUILD-REPORT-REBUILD.md, by dated addendum.

**Item 2 — The `eternal` seat's bare phrase is attested only in suffixed form.** `miyamiya ataya` occurs 0 times as a whole-word phrase in either the dictionary text or the NT text. The NT attests the phrase stem 37 times, in suffixed form — `miyamiya atayana` (36) and `ꞌimiyamiya ataya` (1) — and both components separately (`miyamiya` NT 44, `ataya` dict 7 / NT 125). The seated form is the unsuffixed stem of an NT-attested phrase, not an invention; but the seat table's "SEATED" label rests on stem attestation, and the record does not say so. Recommended: note the suffixed attestation in the lexicon report's override table, by dated addendum.

**Item 3 — A third repair change class is real but unnamed in the repair record.** Under Ruling 3, lowercase occurrences of KEEP names changed from GAP (v1) to verbatim (current): `polytheists` 21, `emigrants` 2, `lot` 1 — 24 tokens in 24 verses (e.g. 9:6, 9:17, 15:94, 6:106). These verses are inside the 1,399 and inside the KEEP rule as the builder implements it (the KEEP set is case-normalised), so the change is rule-conformant; the repair record's classification, however, counts KEEP by capitalised surface (109 distinct / 524 tokens) and does not name the lowercase class. The same gap in the record's arithmetic is what produced its "22-marker residual, stated, not explained away": with this class and the lowercase repentance seats counted, the GAP delta reconciles exactly (Check 7). Recommended: a dated addendum to REPAIR-RECORD-2026-12-01.md naming the class and closing the residual.

**Item 4 — Lexicon-sample looseness (no manuscript impact).** Three of the 40 sampled entries are loose under the lexicon's own stated rules, each inherited from its source channel rather than invented: `flying → gelaboi` (DICT-MAIN inversion; main-text gloss "flying witch", first segment "flying"); `general → duwe` (DICT-MAIN; gloss "general name for insect"); `squeeze coconut → juice` (DICT; the parsed finder itself carries the English word "juice" as the form). None reaches the manuscript: `juice` occurs 0 times in the verse text, and 652 of the base lexicon's keys are multiword phrases that the single-token builder lookup can never fire — a dead-key stratum in the lexicon worth a note in the lexicon report, not a manuscript fault.

## Records audited — figure-by-figure outcome

- **BUILD-REPORT-REBUILD.md:** verse grid, GAP census, top-50 GAP list, name census, article count, contamination scan, and all 33 seat rows reproduce exactly (seat rows on the build-wide basis of Item 1; messenger GAP 232 = 73 + 159 as stated).
- **REPAIR-RECORD-2026-12-01.md:** Ruling-1 NT counts reproduce (nuwaꞌebuni 31 claimed / 32 by the checker's regex — a tokenisation boundary difference; Keliso 706 and "Yesu Keliso" 224 exact); the 354-token classification totals reconcile (109 + 3 + 242 = 354 distinct; 524 + 17 + 1,752 = 2,293 tokens); verses touched 1,399 exact; new censuses exact. Its stated 22-marker residual is closed by Item 3.
- **LEXICON-REPORT.md:** 2,944 entries exact; by-source counts exact (DICT 2,491, DICT-MAIN 348, NT-NAME 41, NT-ATTESTED 64); the letter-`q` claim (0 values contain `q`) and the no-trailing-punctuation claim both reproduce exactly; raw source sizes reproduce (finder 2,860, main 2,349).

**Verdict restated: PASS WITH ITEMS** — Items 1–4 above, all disclosure/record items; the manuscript itself passes every check put to it.
