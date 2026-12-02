# INDEPENDENT CHECKER REPORT — Cherokee (chr) Quran REBUILD 2026-12-01

**VERDICT: PASS WITH ITEMS**

DRAFT — NOT PUBLISHED · Independent check; the checker did not build this draft and repaired nothing. Every figure below was recomputed by the checker's own scripts from the files as delivered, not copied from the builder's census or report.

The built text itself passes every mechanical and attestation check: counts exact, traceability complete with zero unaccounted tokens, blocklist clean, all fixed seats matching the desk audit, dictionary seats attested, manuscript identical to the store at every seat, and the superseded artefact untouched. The items named are all at the report and seat-base documentation level — the build report's seat arithmetic is wrong, and glossary.json standing alone carries variant transliterations and one gloss extension that the printed text does not follow. No item touches a single printed Cherokee token.

## Check 1 — Counts: PASS

Recomputed from `quran-CHR-REBUILD-2026-12-01.json` against `verses-store.json`:

- Verse total: **6,236** built, **6,236** master. Builder claims 6,236 — matches.
- Per-surah grid: all 114 surahs match the master's header counts exactly; zero mismatches.
- Seat-set equality: the built store's (surah, verse) sequence equals the master store's sequence exactly, in order, with no duplicates — every master verse present exactly once.
- First seat **1:1**, last seat **114:6**. No empty cherokee fields (zero found).
- The built store's `english` and `arabic` fields also match the master store at all 6,236 seats (zero mismatches) — an extra check beyond the brief.

## Check 2 — Census: PASS (every builder figure reproduced)

| Figure | Builder (census.json / build report) | Checker recomputed |
|---|---|---|
| GAP markers total | 103,388 | **103,388** |
| Distinct GAP terms | 6,607 | **6,607** (term set and every per-term count identical to census.json, zero differences) |
| Verses carrying a GAP | 6,229 | **6,229** |
| Seated tokens | 12,330 | **12,330** (count of printed syllabary–transliteration pairs) |
| Cherokee syllabary characters (U+13A0–U+13FF) | 39,447 | **39,447** |
| Dropped device tokens | 22,222 | **22,222** (independent recount from the master English) |
| Fully seated verses | 7 | **7** — namely 40:1, 41:1, 42:1, 43:1, 44:1, 45:1, 46:1, the muqatta'at openings seated by the proper-name letter device |

Whole-book token accounting, classified independently by the checker from the master English: 138,954 master tokens = 12,330 seated + 103,388 GAP + 1,014 proper-name + 22,222 dropped. Per-verse seated and GAP counts diverge from this independent classification in **zero** of 6,236 verses.

## Check 3 — Traceability (full mechanical pass): PASS

Every token in every built verse was classified. All **12,330** printed seated pairs match a seat in the frozen base (glossary.json with fixed_seats.json overriding) in both syllabary and recorded transliteration — zero printed pairs outside the base. After removing GAP markers, seated pairs, allowlisted proper names (1,014 occurrences, all from proper_names.json; the apparent extra forms are allowlisted names carrying the master's own quotation marks and punctuation), and punctuation/whitespace, the leftover is **zero tokens in 6,236 verses**. No article or copula/auxiliary device word (a/an/the; am/is/are/was/were/be/been/being/has/have/had/do/does/did/will/would/shall/should/can/could/may/might/must) appears anywhere in the output, neither as bare text nor as a GAP term — the disclosed drops are exactly as disclosed.

## Check 4 — Blocklist: PASS

- `a-tsi-no-he-lv-s-gv`: absent raw, absent case-insensitively, and absent after stripping all non-letters (`atsinohelvsgv` not present).
- Syllabary sequence ᎠᏥᏃᎮᎸ: absent; even its root ᎠᏥᏃᎮ appears nowhere in the built text.
- Standalone `ale`: zero occurrences in the cherokee fields. `bismi`: zero occurrences. The artefact's splice tokens do not appear as seated text.

## Check 5 — Attestation spot-checks: PASS, with items 2–4 below

**(a) Fixed seats against the audit's Part Two — all match.** fixed_seats.json holds 21 entries covering the audit's 18 verified seats (angel split into singular/plural; apostle and messenger sharing the send-root seat). Every entry's syllabary and transliteration matches the audit exactly, including: God ᎤᏁᎳᏅᎯ (unelanvhi); prophet ᎠᏙᎴᎰᏍᎩ (adolehosgi); who ᎦᎪ (gago); not Ꮭ (tla); all ᏂᎦᏛ (nigadv); one ᏌᏊ (sagwu); two ᏔᎵ (tali); woman ᎠᎨᏯ (agehya); man ᎠᏍᎦᏯ (asgaya); dog ᎩᏟ (gihli); water ᎠᎹ (ama); earth ᎡᎶᎯ (elohi); angel singular ᎦᏃᏩᏗᏙᎯ (ganowadidohi) with plural ᏗᎦᏃᏩᏗᏙᎯ (dikanowadidohi) — the audit's number correction is carried correctly; fish ᎠᏣᏗ (atsadi); tree ᏡᎬᎢ (tlugvi); sun ᏅᏙ (nvdo); child ᎠᏲᎵ (ayoli); name ᏚᏙᎥ (dudo'v); apostle/messenger ᎠᎩᏅᏏᏛ (aginvsidv), the New Testament's send-root word, not the flagged form.

**(b) Dictionary seats — 15 drawn at random (seed 20261201), all match.** city ᎦᏚᎲᎢ, famous ᏗᎦᏃᏣᎵ, clothing ᏗᏄᏬ, eight ᏣᏁᎳ (first variant of the CSV cell "ᏣᏁᎳ, ᏧᏁᎳ"), dead ᎤᏲᎱᏒ, color ᏗᎧᏃᏗ, black ᎬᎿᎨᎢ, body ᎠᏰᎸ, earth ᎡᎶᎯ, church ᏗᎦᎳᏫᏍᏗᎢ (first variant of its CSV cell), gun ᎦᎶᏇ, yes ᎥᎥ, bad ᎤᏲᎢ, two ᏔᎵ, man ᎠᏍᎦᏯ — in each case the syllabary matches the dictionary-feeling-derived.csv row exactly and the gloss matches. The checker additionally ran the full 227-entry glossary against the CSV: every entry's syllabary is attested in a CSV row whose gloss covers the seat, with the single gloss-extension exception named as Item 3.

**(c) God seat in running text — confirmed.** ᎤᏁᎳᏅᎯ appears 8 times in `sources/nt/jude.md`, including Jude 1:1 ("…ᎢᏨᏁᎸᎯ ᎤᏁᎳᏅᎯ ᎠᎦᏴᏎᎨᎢ…").

## Check 6 — Artefact integrity: PASS

SHA-256 of `~/workspace/robert-tilford-quran/translations/cherokee/ayah-companion-manuscript-CHR.md` recomputed as **bd90a08ff4ac8234389829eb5da080aebc56898e7aef070ad2a93a5fa359a740** — exactly the required value; the artefact is untouched. (Also verified: the rebuild manuscript's own SHA-256 is c608d86829c22c1aed606edb9b8df7fa9a5f60920f839298fa92f6ad4f52551b, matching the build report's claim.)

## Check 7 — Fidelity sample: PASS

Ten verses spread across the book — 1:1, 1:7, 2:255, 2:286, 9:51, 36:58, 55:13, 67:1, 93:1, 114:6 (including the three required seats) — compared clause by clause with the master English. In every verse, each master clause is present in master word order; no clause is dropped, none added, and no meaning is reversed. The only transformations are the disclosed devices: device drops (e.g. "is" in 2:255 "There is no god…", "will/has/is" in 9:51, "are" in 1:7), citation-form seating (2:255 seats "god" in "no god" as ᎤᏁᎳᏅᎯ, and "no" via the dictionary seat Ꮭ tla, attested in the CSV under the gloss "no" — the same form as the fixed "not" seat), and GAP substitution. Two sample observations, neither a defect: at 36:58 the em-dash-joined master token "Peace—a" GAPs as a single token `⟦GAP: peace—a⟧`, so no clause is lost but the token is coarser than word-by-word; at 93:1 "morning light" is fully seated (ᏑᎾᎴᎢ sunalei, ᎢᎦᎢ igai), correctly.

## Check 8 — Manuscript/store identity: PASS

The manuscript carries exactly **6,236** verse lines (`**S:V**` form), in store order, covering every store seat with none missing, and the cherokee text matches the JSON store at **every seat — zero mismatches**. The 112 surah-opening Basmalah Cherokee lines claimed by the builder are also present (112 counted).

## Items named (none touches the printed build text)

**Item 1 — Build report seat arithmetic does not match the frozen files.** The build report states "247 English seats in total: 20 fixed-seat entries … + 227 dictionary seats." The files hold **21** fixed-seat entries (fixed_seats.json) and 227 glossary entries, and 12 English keys occur in both files (child, dog, earth, fish, god, man, one, sun, tree, two, water, woman), giving **236 distinct English seat keys** and 224 distinct printed syllabary–transliteration pairs. The report's 20 and 247 are wrong on the record's own files. The build text is unaffected — every printed pair traces to the base (Check 3) — but the report's seat paragraph should be corrected by addendum before the pack travels.

**Item 2 — glossary.json carries variant transliterations for four seats that the fixed seats override.** For the same syllabary, glossary.json records: one ᏌᏊ as "saquu" (fixed/audit: "sagwu"); woman ᎠᎨᏯ as "ageya" (fixed/audit: "agehya"); dog ᎩᏟ as "gitli" (fixed/audit: "gihli"); and sun as the full phrase ᏅᏙ ᎢᎦ ᎡᎯ "nvdo iga ehi" (fixed/audit seat: ᏅᏙ "nvdo"). The printed text follows the audit forms in every case, verified by the full pair pass in Check 3. The inconsistency lives only in glossary.json read standing alone; a reader of that file alone would take away three transliterations and one seat form the audit does not carry.

**Item 3 — The "land" seat's gloss rests on the audit, not on a CSV row.** glossary.json seats ᎡᎶᎯ (elohi) for "land". The CSV attests that syllabary only under the glosses "world" and "Earth". The extension to "land" is the desk audit's own statement that elohi spans earth, world, and land (Acts 1:8; Colossians 1:6), so the seat is grounded — but its ground is the audit, and glossary.json's per-entry ground line cites only the dictionary list. Named so the record shows which leg the seat stands on.

**Item 4 — Two dictionary-source observations from the full glossary pass.** (i) "lamp": the seated form ᎠᏨᏍᏗ matches the CSV row glossed "light, lamp" exactly; a second CSV row glossed solely "lamp" carries the different form ᎠᏨᏍᏙᏗ. The seated form is attested for the gloss, so this is not a failure, but the CSV holds two competing forms and the glossary does not say why this one was seated. (ii) "gate": the seat ᏍᏚᏗ rests on the CSV row glossed "door, gate" whose source is a steemit.com validation-report mirror of cherokeedictionary.net, not the first500 list itself (a first500 row attests the same form under "door" only). Attested as filed; the sourcing is one step weaker than the other seats.

## Summary

Counts, census, traceability, blocklist, attestation, artefact integrity, fidelity, and manuscript identity all pass on the checker's own recomputation. The verdict is PASS WITH ITEMS because of Item 1 (the build report's seat figures are wrong against its own frozen files) and Items 2–4 (seat-base documentation inconsistencies and source notes). No repair to the built Cherokee text is indicated by anything this check found.
