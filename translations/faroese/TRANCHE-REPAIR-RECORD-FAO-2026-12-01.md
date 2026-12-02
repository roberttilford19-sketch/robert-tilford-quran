# TRANCHE REPAIR RECORD — Faroese (fao) Quran Draft, 2026-12-01

**DRAFT — NOT PUBLISHED.** Confined reseat tranche executed under the audit-application standard (Robert's ruling, 2026-11-27: verified audit findings are applied as a matter of course).

## Basis

The desk-verified findings in `~/workspace/your_files/GEMINI-FIFTH-CARRY-GRADED-2026-12-01.md` (Faroese section): Gemini's Carry 5 sample audit flagged 19 wrong-sense seats in this draft; the desk verified all 19 in the manuscript text. This tranche covers ONLY the four coordinator-adjudicated classes named below. No other finding was applied.

## Method

The lane's established method, as in `work/repair-2026-11-30.py` and `work/repair-tranche4-2026-11-30.py`, implemented in `work/repair-2026-12-01.py`:

- Build alignment reproduced in memory (importing `GAP_BLOCK`, `DROP`, `lemma_fallback` from `build.py`; loading `work/eng2fao.json`), with ALL prior reseats applied: hearts→fuglur becomes hjørtu; six→seksmannafar becomes seks; stars→stjørnugrús becomes stjørnur; at (112,1) one→man becomes ein; two→fuglur becomes tveir; and the MA_SEATS device (verses (2,87), (12,106), (26,66), (26,84), (26,172), (37,82), (37,136), (43,56), (77,17) end in "m.a." with the trailing period stripped, copied verbatim from the tranche-4 script).
- Reproduction asserted exact equality with the current `verses-store.json` for all 6,236 verses BEFORE anything was written: **reproduction mismatches: 0**.
- Verse 1:1 (the Basmalah) was asserted against its seated form and copied through unchanged.
- Every new replacement was made only at a rendered element aligned to its master word — never by string search. Each class's alignment census was asserted in the script before applying; any off-census alignment would have aborted the run.
- Every ground below was re-verified at the desk in the lane's Kaikki dump (`sources/kaikki-faroese.jsonl`) before applying.

## Class 1 — kópur → GAP

- Seats examined: 21 tokens rendering kópur. Alignment census (asserted): master "sealed" 11, master "seal" 7, master "seals" 3.
- Ground for removal: Kaikki entry kópur, pos noun, gloss "seal (Phocidae)" — the marine animal, not a stamp or signet.
- Ground for GAP rather than a new seat: a gloss-side search of the whole dump for stamp/signet senses of "seal" returns nothing; the words innsigli and innsigla have 0 entries in the dump; and this lane's gate provides no cited-dictionary device by which a stamp-seal word could be seated. The seat is therefore held open, per master word.
- Reseated: 21 tokens GAPped — ⟦GAP: sealed⟧ ×11, ⟦GAP: seal⟧ ×7, ⟦GAP: seals⟧ ×3, in 21 verses. Example: 33:40, the Seal of the Prophets verse, now reads "⟦GAP: seal⟧ av profetur".
- Left untouched: none in this class.
- Candidate note: "innsigli" is recorded here as a candidate for a future verified seating only. It was NOT seated in this tranche.
- Residual kópur after repair: **0** (machine count).

## Class 2 — fornavn → veita

- Seats examined: 172 tokens rendering fornavn. Alignment census (asserted): ALL 172 align to master "given".
- Ground for removal: Kaikki entry fornavn, pos noun, senses "first name, given name" and "pronoun" — not the participle "given".
- Ground for the new seat: Kaikki entry veita, pos verb, glosses "to yield, render, give, allot, allocate, assign" and "to give, grant". Veita is also the book's existing seat for master "give" (in `work/eng2fao.json`, give → veita), so the word family aligns.
- Reseated: 172 tokens, in 155 verses.
- Left untouched: none in this class.
- Residual fornavn after repair: **0** (machine count).

## Class 3 — sjúklingur → tolin

- Seats examined: 30 tokens rendering sjúklingur. Alignment census (asserted): ALL 30 align to master "patient".
- Ground for removal: sjúklingur is the hospital-patient noun (the person under care), seated where the master carries the adjective "patient".
- Ground for the new seat: Kaikki entry tolin, pos adjective (recorded "adj" in the dump), gloss "patient". It is the same family as the book's existing patience seat tol (Kaikki noun, gloss "patience").
- Reseated: 30 tokens, in 28 verses.
- Left untouched: none in this class.
- Residual sjúklingur after repair: **0** (machine count).

## Class 4 — náði: charity reseated, grace left standing

- Seats examined: 84 tokens rendering náði. Alignment census (asserted): master "charity" 38, master "grace" 46. (Kaikki entry náði, pos noun, gloss "mercy, grace, charity" — one Faroese word carrying both senses, so the split runs by master alignment, not by the Faroese form.)
- Reseated: the 38 charity-aligned tokens → ølmusa, in 36 verses. Ground: ølmusa is the source gate's fixed seat for "alms" (glossary.md: "alms | ølmusa | generic alms"), and the master's "charity" is the zakat word (2:43, 2:177 etc.), so charity takes the alms seat.
- Left untouched: the 46 grace-aligned tokens, with ground: náði = grace is the correct sense at those seats, and they MUST NOT be touched. They were not.
- Residual náði after repair: **exactly 46** (machine count), and verified by alignment — a post-repair alignment replay confirms all 46 remaining náði elements align to master "grace" and none to any other master word.

## Totals

- Total token changes: **261** (21 GAPped + 172 + 30 + 38 reseated).
- Distinct verses changed: **238** (Class 1: 21 verses; Class 2: 155; Class 3: 28; Class 4: 36; classes overlap in some verses).
- Per-seat change list: `work/repair-changes-FAO-2026-12-01.json`.

## Post-repair GAP census

Recomputed from the repaired store into `work/build-stats.json`: **15,558 GAP markers** (was 15,537; +21 from Class 1), across **2,883 distinct GAP terms** (was 2,880; seal, sealed, and seals are new GAP terms), in **5,218 verses carrying at least one GAP marker** (was 5,216). The seated count in build-stats was adjusted by −21 to match the 21 seats that became GAP markers.

## Verification

- `verify.py`: **PASS** — 6,236 seats = master; seat-set equal; per-surah grid equal; store = json = txt; no empty seats; no "redacted"; GAP brackets balanced. Total GAP markers counted in json: 15,558, matching the recomputed census.
- Confinement check: seat-for-seat diff of the new `verses-store.json` against `work/verses-store-backup-pre-repair-2026-12-01.json` — 238 verses differ, and an element-by-element comparison of every differing verse found **0 element differences outside the four intended classes**. No verse outside the intended classes changed.
- The re-issued manuscript mirrors the repaired store: every one of the 6,236 verse lines in `ayah-companion-manuscript-FAO-REPAIRED-2026-12-01.md` matches `verses-store.json` (machine check, 0 mismatches).

## Files

- Repair script: `work/repair-2026-12-01.py`.
- Pre-repair backups: `work/verses-store-backup-pre-repair-2026-12-01.json`, `work/build-stats-pre-repair-2026-12-01.json`, `work/ayah-companion-manuscript-FAO-pre-repair-2026-12-01.md`, `work/FLAGS-AND-GAPS-DISCLOSURE-FAO-pre-repair-2026-12-01.md`.
- Updated in place by the script: `verses-store.json`, `quran-fao.json`, `quran-fao.txt`, `work/build-stats.json`.
- Regenerated by `gen_docs.py` (which writes `ayah-companion-manuscript-FAO.md` and `FLAGS-AND-GAPS-DISCLOSURE-FAO-2026-11-30.md`), then re-issued under new filenames per the new-filename rule: `ayah-companion-manuscript-FAO-REPAIRED-2026-12-01.md` and `FLAGS-AND-GAPS-DISCLOSURE-FAO-2026-12-01.md`.
- The git shelf clone (`~/workspace/robert-tilford-quran`) was not touched; no git commands were run.

## Out of scope — noticed, not applied

- The remaining Gemini Faroese flags from the same graded record were NOT touched in this tranche, per its confinement: the numeral collisions (tristur for "three", tíggjumannafar for "ten", áttamannafar for "eight", hoygarðsryssa for "nine"), seksæringur for "feet" and pinnur for "hands" at 5:6, starv for Job at 4:163, mikið for Lot at 6:86, and vuvusela for "shaped" at 7:11 all stand as they were, awaiting their own adjudicated tranche.
- `gen_docs.py` regenerates the manuscript front matter from its template, so the two dated repair addenda notes that the 2026-11-30 tranches inserted into the manuscript's front matter are not carried into the regenerated manuscript. The pre-repair manuscript backup above preserves them, and the repair records themselves (TRANCHE-REPAIR-RECORD-FAO-2026-11-30.md and this record) carry the history. The regenerated FLAGS file also keeps its internal "Date: 2026-11-30" line, because that date is hardcoded in `gen_docs.py`; the 2026-12-01 FLAGS file is a copy of the regenerated disclosure under the new filename.
