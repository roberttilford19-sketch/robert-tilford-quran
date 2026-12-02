# BUILD REPORT — Walloon (wa) Quran Draft
Date: 2026-12-01 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-walloon/
Launch: 2026-12-01 23:11 CST (America/Chicago), under the Front-Door
Loop / Pipeline Landing Authorization, on Robert's word adopting the
desk's recommendation. Source gate: PASS WITH RESERVATIONS
(2026-11-30). Norm: rifondou walon. Lane rulings: Bon Diu for God;
Arabic technical terms in GAP seats; Allah/God distinction in the
front matter; Satan a GAP seat.

## Pipeline as run

1. Harvest: Kaikki/Wiktionary Walloon dump, 2,658 entries, receipted
   (sources/RECEIPT-kaikki-walloon.txt, sha256
   c6aa979993017cd90abaa130bad159132b241f8e7860816c870ef78a0bc02bd2).
2. Pre-build verification of the gate's faith set and everyday core
   (PRE-BUILD-VERIFICATION-WA-2026-12-01.md): 8 faith seats fixed, 3
   seated in attested part, the gate's 5 GAPs and the ruled GAP seats
   held open.
3. Build (build.py): inversion to 1,370 English seats; rendering of
   all 6,236 master verses in master word order.
4. Canonical verify (verify.py): PASS pre- and post-repair.
5. Independent checker (work/checker.py, imports nothing from
   build.py): PASS WITH ITEMS — structure exact; 11 wrong-sense seat
   items (§6 of its report).
6. Repair tranche under the audit-application standard: 9 seats to
   GAP, 2 reseats (go→aler, man→ome); diff confined to 3,359 verses;
   GAP 55,569 → 61,395.
7. Purple sweep: 832 distinct built tokens, 831 traced, 1 candidate
   adjudicated (master fragment 'O), 0 inventions.
8. Docs generated (gen_docs.py): manuscript + flags disclosure with
   the post-repair census recomputed from the landed text.

## Final figures (post-repair, machine-counted)

- Verses: **6,236 of 6,236** = master; seat-set and per-surah grid exact.
- Master tokens 139,631: seated 54,255; dropped closed-class 22,326;
  proper names kept 1,641 (262 distinct forms).
- GAP census: **61,395 markers in 6,194 of 6,236 verses (99.3%);
  4,945 distinct GAP terms; 42 verses carry no marker.**
- Seat dictionary: 1,361 English seats (post-repair) from 2,658
  Kaikki entries, plus the 19 fixed gate-verified mappings.
- Ruled GAP seats in the text: satan ×63, hajj ×7; messenger ×232
  (distinction GAP); the gate's five faith GAPs open.

## Files

quran-wa.json / quran-wa.txt / verses-store.json (identical content),
ayah-companion-manuscript-WA.md, BUILD-SPEC.md, glossary.md,
PRE-BUILD-VERIFICATION-WA-2026-12-01.md,
LICENCES-RECORDED-2026-12-01.md,
FLAGS-AND-GAPS-DISCLOSURE-WA-2026-12-01.md,
CHECKER-REPORT-INDEPENDENT-WA-2026-12-01.md,
TRANCHE-REPAIR-RECORD-WA-2026-12-01.md, PURPLE-SWEEP-2026-12-01.md,
PACK-NOTE.md, README.md, MANIFEST.txt (on the shelf).
