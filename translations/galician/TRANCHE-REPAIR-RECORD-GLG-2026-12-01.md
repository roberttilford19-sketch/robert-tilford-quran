# TRANCHE REPAIR RECORD — Galician (glg) Quran Draft
Date: 2026-12-01 · DRAFT — NOT PUBLISHED · Repair crew, confined reseat tranche

Basis: GEMINI-FIFTH-CARRY-GRADED-2026-12-01.md (Galician section) —
the desk-verified findings from the fifth Gemini carry — applied under
the audit-application standard (Robert's ruling, 2026-11-27). ONLY the
three classes named in the coordinator's instruction are in scope:
the *foder* seats (Class 1, blocking), *entender* in the believe seat
(Class 2), and *cocer* in the fire seat (Class 3). Nothing else was
touched, however obvious (see "Out of scope" at the foot).

Method: before any edit, verses-store.json was copied to
work/verses-store-backup-pre-repair-2026-12-01.json, and the pre-repair
build-stats, manuscript and FLAGS disclosure beside it in work/. The
repair script (work/repair-2026-12-01.py, modelled on
work/repair-2026-11-30.py) reproduced build.py's token alignment in
memory, applied ALL prior reseats — the twelve tranche 2026-11-30
rules plus the two later hand reseats the coordinator verified by diff
((mastered, patrón→dominar) at 10:24; (pattern, patrón→costume) at
33:38 and 48:23 ×2) — and asserted exact equality with the current
verses-store.json for all 6,236 verses BEFORE writing anything:
reproduction mismatches 0. Every replacement was then made only at
rendered elements aligned to their master word — never by string
search. The script asserts every *foder*-aligned element is covered by
exactly one Class-1 rule, and asserts the per-rule counts, the
residuals, and a whole-text *foder* count of 0 before writing. Verse
1:1 (the Basmalah) was asserted and copied through unchanged. The same
verse texts were written to verses-store.json, quran-glg.json and
quran-glg.txt; the manuscript and FLAGS disclosure were regenerated
from the repaired census by gen_docs.py and re-issued under new
filenames (ayah-companion-manuscript-GLG-REPAIRED-2026-12-01.md;
FLAGS-AND-GAPS-DISCLOSURE-GLG-2026-12-01.md). Full per-seat change
list: work/repair-changes-GLG-2026-12-01.json. Every replacement form
was verified in the lane's Kaikki dump (sources/kaikki-galician.jsonl)
at repair time, gloss grounds quoted at each item below; the script
itself re-checks each ground and aborts if one does not check out.

## Class 1 — BLOCKING: foder (44 tokens examined, 44 reseated, 0 left)

Alignment census before repair (machine count, verified): waste 18,
fail 10, failed 8, fails 3, failing 1, steals 2, steal 1, damage 1 —
44 in total. The dump's own entry for *foder* is glossed "to fuck (to
have sexual intercourse)", tagged "vulgar", with a figurative vulgar
sense "to waste, break, damage; fail" — the seat arose from that
figurative sense. Reseats, per coordinator adjudication:

- **waste → perder — 14 tokens.** Dump: perder, pos verb, figurative
  gloss "to waste or spoil"; also "to lose". All waste-aligned *foder*
  except the four noun occurrences below.
- **(16,66) waste → refugallo — 1 token.** Dump: refugallo, pos noun,
  gloss "residue".
- **(18,8), (18,40), (20,106) waste → ermo — 3 tokens.** Dump: ermo,
  pos noun, gloss "waste, wasteland, wilderness, desert".
- **forsake-class → abandonar — 5 tokens:** (10,30, fail), (6,94,
  failed), (7,53, failed), (3,160, fails), (14,22, failed). Dump:
  abandonar, pos verb, glosses "to abandon, leave"; "to forsake".
- **shortfall/omission-class → faltar — 7 tokens:** (6,61, fail),
  (11,14, fail), (24,13, fail), (28,50, fail), (62,5, failed),
  (12,80, failed), (12,90, fails). Dump: faltar, pos verb, glosses
  "to be missing; to be lacking"; "to skip, to miss".
- **(2,282, fails) → esquecer — 1 token** (master: "fails to
  remember"). Dump: esquecer, pos verb, gloss "to forget".
- **come-to-nothing / incapacity / nominal → GAP — 9 markers:**
  (9,69, fail), (20,61, fail), (35,10, fail), (35,29, fail), (5,53,
  failed), (10,81, fail), (11,20, failed) ×2, (91,10, failing).
  Ground: no attested seat in the dump — fracasar, malograr and fallar
  each have 0 entries in the Kaikki dump (verified at repair time), so
  the seats are held open as ⟦GAP: fail⟧ / ⟦GAP: failed⟧ /
  ⟦GAP: failing⟧ rather than filled by invention.
- **steal/steals → roubar — 3 tokens:** (15,18), (22,73), (60,12).
  Dump: roubar, pos verb, gloss "to steal".
- **(18,79) damage → estragar — 1 token.** Dump: estragar, pos verb,
  gloss "to spoil, damage, corrupt, waste".

Residual *foder* in the repaired text: **0** (machine word-boundary
count on quran-glg.txt).

## Class 2 — entender (626 tokens examined, 569 reseated, 57 left untouched)

- **Aligned to master {believe, believes, believed, believing} →
  crer — 569 tokens** (believe 414, believed 100, believing 38,
  believes 17). Dump: crer, pos verb, glosses "to believe"; "to
  trust". *entender*'s leading dump sense is "to understand" — the
  wrong sense in the believe seat.
- **Left untouched — 57 tokens aligned to master "understand."**
  Ground: that is *entender*'s own attested leading sense ("to
  understand"), the correct seat. Residual *entender* after repair is
  exactly 57, all aligned to "understand" — verified by alignment in
  the repair script and by machine word-boundary count on
  quran-glg.txt (57).

## Class 3 — cocer (151 tokens examined, 150 reseated, 1 left untouched)

- **Aligned to master "fire" → lume — 150 tokens.** Dump: lume, pos
  noun, gloss "flame, fire". *cocer*'s senses are "to boil, stew",
  "to cook", "to bake" — the wrong sense in the fire seat (its "to
  fire" gloss is the kiln sense, reached through the same inversion).
- **Left untouched — 1 token: the element aligned to master "boils"
  at 23:27** (the boil seat, eng2glg boil→cocer). Ground: *cocer*,
  "to boil, stew", is the correct sense there. Residual *cocer* after
  repair is exactly 1 (machine word-boundary count on quran-glg.txt;
  the two other substring hits in a raw grep are *entrecocer*, a
  different token, at 27:44 and 38:33).

## Totals and confinement

- Token-level changes: **763** (Class 1: 44; Class 2: 569; Class 3:
  150).
- Distinct verses changed: **671**.
- Seat-for-seat diff of the new verses-store.json against
  work/verses-store-backup-pre-repair-2026-12-01.json: exactly the 671
  intended verses differ; **0 verses outside the intended classes
  changed**, 0 intended verses missed. Confinement verified by machine
  comparison, not by eye.
- Residual machine counts in the repaired text: foder **0**; entender
  **57** (all aligned to "understand"); cocer **1** (aligned to
  "boils" at 23:27).

## Post-repair verification and census

- Lane verify.py re-run: **PASS** — 6,236 seats = master; seat-set
  equal; per-surah grid equal; store = json = txt; no empty seats; no
  "redacted"; GAP brackets balanced.
- GAP census recomputed from the repaired quran-glg.json: **11,171
  markers in 4,566 verses, 1,577 distinct GAP terms** (pre-repair:
  11,162 in 4,565 verses, 1,574 distinct — the +9 markers are exactly
  the Class-1 GAP reseats: fail ×5, failed ×3, failing ×1; the +3
  distinct terms are fail, failed, failing; the +1 verse is 91:10,
  which carried no marker before and gained one from this tranche).
- Top post-repair GAP families: them ×2,218, him ×1,049, whoever
  ×232, sent ×172, like ×148, at ×148, righteous ×141, came ×133,
  every ×133, hereafter ×101.
- The manuscript front matter and the FLAGS disclosure were
  regenerated from the repaired census by gen_docs.py, so the book's
  face carries the true figures; the pre-repair census is preserved
  in work/build-stats-pre-repair-2026-12-01.json and
  work/FLAGS-DISCLOSURE-PRE-REPAIR-2026-12-01.md.

## Out of scope — noticed, NOT touched

Candidates observed during this tranche but left exactly as they
stand, because they are outside the three named classes; each needs
its own verified finding and adjudication before any later tranche:

- The other wrong-sense classes named in the same graded record but
  not in this tranche's scope: "revealed" seated as *reflectir*,
  "made" as *ferro*, "water" (noun) as *regar*, and the 5:6
  collisions ("hands" as *apertar*, "arms" as *escudo*, "head" as
  *presidente*), plus the proper-name seats (Job as *mester* at
  4:163, Lot as *ben* at 6:86).
- *chufa* still rendering "mockery" (7), "joke" (5), "jokes" (1) and
  "joking" (1), and *patrón* still rendering "household" (5) and
  "patrons" (1) — carried over from the 2026-11-30 record's
  left-untouched list; the *chufa* seats are its own attested senses,
  and no finding in this tranche's basis names any of these seats.
- The seat dictionary work/eng2glg.json stands as built; every reseat
  above is recorded here and in the per-seat change list, and the
  repaired forms (perder, refugallo, ermo, abandonar, faltar,
  esquecer, roubar, estragar, crer, lume) are all dump-attested as
  quoted, so no repaired token is an invention.

No shelf was touched and no git command was run by the repair crew.
