# INDEPENDENT CHECKER REPORT — Faroese (fao) Quran Draft
Date: 2026-11-30 · DRAFT — NOT PUBLISHED · Checker: independent checker crew (built none of this text, none of the build pipeline)
Lane: ~/workspace/ayah-faroese/ · No verse text edited, no shelf touched, no git run.

## Verdict: PASS WITH ITEMS

In the Shelf Agreement's terms: the draft **passes** the independent checker gate for what this check covers (below), with the named items in §6 carried to the repair wave. No failing finding was found: no missing or extra seat, no census error, no unseated fixed seat, no seated mosque, and no invented Faroese form anywhere in the built text (Purple sweep, companion report: 1 untraced candidate out of 1,790 distinct tokens, and that candidate is a punctuation artifact, not a form).

**What this check covers and does not cover, stated plainly.** This checker recomputed the draft's structure, counts, seat alignment, GAP census, fixed seats, and attestation from its own scripts against the master and the lane's Kaikki source, and read a 24-verse sample clause-by-clause against the master. This checker is **not a native Faroese reviewer**: it does not certify that seated forms are the senses a Faroese reader would choose, that the citation-form skeleton reads as natural Faroese, or that Christian-register seats land neutrally. Gate reservation 4 is satisfied by this report for the *text-as-built* checks named here; native-speaker review remains unsecured on the record and no landing may claim it.

Source-file note: the tasking named the Kaikki source as `sources/kaikki.org-dictionary-Faroese.jsonl`; the lane's actual file is `sources/kaikki-faroese.jsonl` (10,447 entries, independently recounted). That file was used throughout.

## 1. Structural recomputation (own scripts; lane verify.py run afterwards as cross-check only — it also prints PASS, agreeing on every figure)

- Seat count: master 6,236; quran-fao.json 6,236; verses-store.json 6,236.
- Seat-set equality both directions: 0 missing, 0 extra, for json vs master and store vs master.
- Per-surah grid: all 114 surahs match the master exactly; no surah mismatch.
- verses-store.json = quran-fao.json: content-identical (deep equality). quran-fao.txt: 6,236 parsed seats, seat-set equal, 0 content differences against the json.
- Empty seats: 0. Seats containing "redacted": 0.
- GAP bracket balance: ⟦ vs ⟧ counts equal in every one of the 6,236 verses; 0 imbalances.
- Basmalah: 1:1 reads exactly "Í navni Guð, ⟦GAP: beneficent⟧, ⟦GAP: merciful⟧." — the fixed form as the build grounded it (í, navni from the navn forms table, Guð the fixed seat; the unapproved form named in the gate papers was not used). Surah 9 carries no Basmalah (9:1 opens with the declaration text, matching the master). The fixed 1:1 form occurs exactly **1** time in quran-fao.txt. 27:30 renders the quoted Basmalah through the ordinary pipeline ("…á navn av Guð ⟦GAP: beneficent⟧ ⟦GAP: merciful⟧."), as disclosed.
- Token accounting (independently re-derived): seated 100,345; dropped closed-class (device D1) 22,326; proper names kept 1,409 tokens / 229 distinct forms recomputed; GAP 15,537 (= 15,515 in the ordinary pipeline + 20 gate-blocklist mosque/mosques + 2 in 1:1). Every figure matches work/build-stats.json exactly. Master token total 139,640 by the build's tokeniser including 1:1; the build report's 139,631 is that total minus 1:1's 9 tokens, which the pipeline handles by the fixed form — consistent, not a discrepancy.
- Full-book alignment audit (own implementation of the disclosed rendering rules, all 6,236 verses): every built token, in order, is the seat, lemma-fallback seat, kept name, or GAP marker its master token requires — 0 mismatches except 9 seats where the seat "m.a." meets the verse-final period (see item 6.2; a punctuation artifact, verified by reading 77:17 and 2:87 raw).

## 2. GAP census recomputed — matches the disclosure exactly

- Total GAP markers: **15,537**. Verses carrying ≥1 marker: **5,216** (1,020 verses carry none). Distinct GAP terms: **2,880**.
- The disclosure's full census table was parsed and compared term-by-term against this checker's recount: 2,880 terms on both sides, **0 terms on one side only, 0 count differences**. The sum of the disclosure table is itself 15,537.
- Top 30 recomputed (term × markers): those 1189, nor 270, whoever 232, made 218, sent 172, believers 159, everything 150, merciful 146, righteous 141, disbelieve 133, came 133, reward 120, children 113, hereafter 101, whomever 98, women 95, therein 92, disbelievers 91, guidance 87, gave 85, whatever 82, forgiving 76, anything 73, surely 73, torment 70, disbelieved 69, wrongdoers 67, forever 66, cannot 65, though 57. Identical to the build report's top 30 in terms and counts (the two 73-count terms, anything/surely, swap order between the two listings — a tie-order artefact only).

## 3. Attestation spot-check — top 20 GAP terms against the Kaikki source

Method: every one of the 10,447 Kaikki entries' glosses was searched for the term as a whole word; related base forms and synonym glosses were also checked, and the seat dictionary (work/eng2fao.json) was inspected for each term and its relatives.

**Result: all 20 terms are genuinely absent as gloss-attested seats for their sense. No missed seat was found.** Per term:

| Term | Finding |
|---|---|
| those (1189) | Genuinely absent. No gloss contains "those". Related pronouns are seated (they→man, them→teimum, these→hesar) but no attested seat for "those" exists in the source. |
| whoever (232) | Genuinely absent. No gloss hit. who→sum is seated; no whoever form is glossed. |
| made (218) | Genuinely absent for the verb sense. 12 gloss hits are incidental mentions inside other words' glosses ("a cover made of cloth", "rope made of bast", "the sound made by a duck", the Britain entries) — none glosses a Faroese form as "made". make→gera is seated. See the forms-table note below. |
| sent (172) | Genuinely absent. The single gloss hit is incidental ("document sent electronically", under faks "fax"). send→senda is seated. See forms-table note. |
| believers (159) | Genuinely absent. No gloss contains believer/believers. believe→trúgva is seated; no agent-noun headword exists in the source. |
| everything (150) | Genuinely absent. No gloss hit. all→alt and thing→ting are seated separately; no single attested seat for "everything". |
| righteous (141) | Genuinely absent. No gloss contains "righteous" or "righteousness" anywhere in the 10,447 entries. |
| disbelieve (133) | Genuinely absent. No gloss contains disbelieve/unbelieve in any form. |
| came (133) | Genuinely absent as a gloss. come→koma is seated. See forms-table note. |
| reward (120) | Genuinely absent. No gloss contains "reward" or "recompense". The nearest noun, løn, is glossed "wage, salary" — a different sense, correctly not seated. |
| children (113) | Genuinely absent. 3 gloss hits are incidental ("weep over nothing (especially children)", "daycare, nursery (for young children)", "crib, cot (…small children)"). child→barn is seated; the irregular plural "children" cannot reach it through the disclosed English-side lemma fallback, which strips suffixes only. |
| hereafter (101) | Genuinely absent. No gloss contains hereafter/afterlife/"life after". (The term also sits on the build's hand-curated epithet exclusion list, so it GAPs rather than passing as a "name" — correct handling.) |
| whomever (98) | Genuinely absent. No gloss hit. whom→hvørjum is seated. |
| women (95) | Genuinely absent. 4 gloss hits are incidental (rowing-boat classes "for both women and men", "women's rights movement", "women's suit"). woman→kvinna is seated; the irregular plural cannot reach it through the suffix-only fallback, as with children. |
| therein (92) | Genuinely absent. No gloss hit. there→har is seated. |
| disbelievers (91) | Genuinely absent. No gloss hit in the disbelieve/unbelieve family at all. |
| guidance (87) | Genuinely absent as a noun. The verb gloss "to guide" exists twice (føra, seated for guide; vegleiða), but no entry glosses a noun "guidance", and no vegleiðing-type noun headword exists in the dump. |
| gave (85) | Genuinely absent as a gloss. give→veita is seated. See forms-table note. |
| whatever (82) | Genuinely absent. No gloss hit. what→hvat is seated. |
| forgiving (76) | Genuinely absent. No gloss contains forgiving/merciful/compassionate (confirming the build report's claim for the Basmalah adjectives as well). forgiveness→fyrigeving is a fixed gate seat. |

**Forms-table note (repair-wave candidate, not a missed seat).** Kaikki's inflection tables — which the disclosed method does not draw on, device D2 being citation forms only, the Basmalah's navni the single grounded exception — do attest past-tense forms for the four big verb GAPs: gera → *gjørdi* (made), senda → *sendi* (sent), koma → *kom* (came), geva → *gav* (gave; give itself is seated veita). These are attested Faroese forms sitting unused in the source. Seating them would amend device D2, which is a coordinator decision, not a checker finding against the build as specified.

## 4. Fixed seats, mosque, transliteration, fidelity sample

- **Fixed seats in the dictionary:** all 26 gate seat mappings (20 gate terms incl. plural/case variants) were checked in work/eng2fao.json — every one seated exactly as the gate specifies: Guð, Harrin, eingil, bøn, miskunn, dómur, paradís, helviti, fyrigeving, Satan, sáttmáli, tempul, fasta, ølmusa, profetur, boðberi, umvending, uppreisn, opinbering, skriftin.
- **Fixed seats in the text:** for each of the 20 gate terms, the first three master verses containing the English word were sampled (60 verse-checks; temple has only one master hit) — the specified Faroese seat is present at **every** sampled seat, e.g. God→Guð at 1:1, Lord→Harrin at 1:2, judgment→dómur at 1:4, messenger→boðberi at 2:87, covenant→sáttmáli at 2:27, resurrection→uppreisn and revelation→opinbering and scripture→skriftin throughout.
- **Mosque:** "moska" occurs **0** times in the built text; mosque/mosques stand as 20 GAP markers (18 + 2), exactly as gated. The Kaikki-attested loan moska remains a coordinator ruling candidate, as the build report records — this checker confirms it was not seated.
- **Allah / Quran policy:** the master contains 0 "Allah" tokens and the built text contains 0 — the master's own word is kept where the master uses it, and this master uses "God" throughout (seated Guð, 2,845 tokens). "Quran" occurs 68 times in the master and 68 times in the built text, in the master's form. Policy followed exactly.
- **Fidelity sample:** 24 verses spread across the book (1:2, 1:4, 2:2, 2:62, 2:255, 3:7, 4:36, 5:90, 6:162, 7:54, 10:62, 12:4, 18:46, 19:35, 24:35, 33:40, 36:58, 40:60, 49:13, 55:13, 67:1, 93:1, 99:1, 112:1) were read clause-by-clause against the master. **No dropped clause, no added clause, and no meaning reversal was found in any of the 24.** Every master clause maps to built tokens in master order; negations survive (not→ei, no→nei, never→ongantíð; 19:35 "It is not for God…" → "tí ei fyri Guð…", 33:40 "Muhammad is not the father…" → "Muhammad ei faðir…"); exceptions survive (except→uttan, 2:255); the gaps fall where the census says they fall. The sample did surface the wrong-sense seats and device consequences named as items in §6 — those are sense-quality defects of individual seats, not clause losses or reversals, and none of them is an Icelandic/Danish-looking invention: every wrong-sense seat named below is an attested Kaikki Faroese headword seated for the wrong English sense.

## 5. Purple sweep

Reported in full in the companion file PURPLE-SWEEP-2026-11-30.md. Headline: 1,790 distinct tokens in the built text (GAP contents excluded); 1,789 traced to the seat dictionary, the fixed seats, or the proper-name allowlist; **1 untraced candidate** — "'O" at 5:112, the master's quoted vocative carrying its opening quote mark — a punctuation artifact, not a form. No possible invention was found.

## 6. Items carried forward (PASS WITH ITEMS — none blocks the checker gate; all are repair-wave material)

1. **Wrong-sense seats from tier-1 gloss inversion** (attested headwords, wrong sense — the largest sense defect found): **hearts→fuglur** ("bird"; the master has 143 "hearts" tokens and fuglur stands at 135 verses containing them, against heart→hjarta correctly seated for the singular); **six→seksmannafar** ("six-oared rowing boat", 7 verses: 7:54, 10:3, 11:7, 25:59, 32:4, 50:38, 57:4 — root cause: numeral entries carry pos "num", which the inversion skips, so no tier-0 numeral seat exists; compare seven, which GAPs honestly at 24 markers); **stars→stjørnugrús** ("stardust", 15 tokens, against star→stjørna correctly seated); **one→man** at 112:1 ("Say, He is God, the One" → "halda hann Guð man"). A wider class of loose seats rides the same mechanism (e.g. say→halda, pray→lesa) and is inherent to a gloss-inversion skeleton; the four named here are the ones this checker verified token-by-token as wrong for their sense.
2. **"m.a.." double period** at 9 verse-final seats (2:87, 12:106, 26:66, 26:84, 26:172, 37:82, 37:136, 43:56, 77:17): the seat "m.a." for "others" plus the verse-final full stop. Cosmetic only.
3. **Device D1 consequence at 19:35:** the imperative "Be" in "He says to it, 'Be,' and it becomes" is dropped because "be" sits on the disclosed copula drop list; the clause renders "hann halda á tí og tí verða" ("He says to it, and it becomes"). This is the disclosed device operating as specified, named here because the dropped word carries the verse's point.
4. **Name-rule keeps in English dress:** sentence-medial capitalised epithets the master never lowercases ride through as "names" under disclosed device D5 — e.g. "Unquestionably" (10:62), "Well-Experienced" (49:13) — while the 29-word hand-curated epithet exclusion list GAPs the commonest ones honestly. Disclosed, but a reader meets unexplained English at these seats.
5. **Forms-table past tenses** (gjørdi, sendi, kom, gav) available in the source for a future repair wave if the coordinator amends device D2 — see §3 note. Together they address 588 markers (made 218, sent 172, came 133, gave 85 — gave via geva, whose citation form is not the seated verb for "give").

## 7. Cross-checks and method note

All figures in §§1–2 were produced by this checker's own scripts from master-verses.json, quran-fao.json, verses-store.json, quran-fao.txt, work/eng2fao.json, and sources/kaikki-faroese.jsonl. The lane's verify.py was run once, after the independent recomputation, as a cross-check only; its PASS agrees with every recomputed figure. No verse text was edited; nothing was landed, shelved, or committed.
