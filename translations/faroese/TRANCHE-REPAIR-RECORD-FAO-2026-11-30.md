# TRANCHE REPAIR RECORD — Faroese (fao) Quran Draft
Date: 2026-11-30 · DRAFT — NOT PUBLISHED · Repair crew, confined reseat tranche

Basis: CHECKER-REPORT-INDEPENDENT-2026-11-30.md §6 items 1–2 (wrong-sense
seats verified token-by-token by the independent checker; the "m.a.."
punctuation artifact), applied under the audit-application standard
(Robert's ruling, 2026-11-27): desk-verified findings applied most serious
first, only the seats named, nothing else.

Method: before any edit, verses-store.json was copied to
work/verses-store-backup-pre-repair-2026-11-30.json. The repair script
(work/repair-2026-11-30.py) first reproduced build.py's token alignment in
memory and asserted exact equality with the pre-repair text for all 6,236
verses (0 mismatches), so every replacement was made at the rendered element
aligned to its master word — not by string search. This matters: *fuglur*
also seats other master words (see "Left untouched" below), and a blanket
replace would have broken confinement. The same verse texts were written to
verses-store.json, quran-fao.json and quran-fao.txt, and mirrored into the
verse body of ayah-companion-manuscript-FAO.md. Full per-seat change list:
work/repair-changes-FAO-2026-11-30.json.

## 1. "hearts" seated as fuglur ("birds") → hjørtu — 143 tokens in 135 verses

Kaikki ground (sources/kaikki-faroese.jsonl), quoted: headword **hjarta**,
pos "noun", senses glosses ["heart (muscle)"], ["heart (seat of emotion)"].
Its forms table carries {"form": "hjørtu", "tags": ["plural"]} and, in the
declension table, {"form": "hjørtu", "tags": ["indefinite", "nominative",
"plural"]} — the attested indefinite nominative plural seated here. The
same table also lists a second variant, {"form": "hjørtur", "tags":
["indefinite", "nominative", "plural"]}; the first-listed form, hjørtu, was
seated. No form was coined and no seat was GAP'd in this family.

Seats (135): 2:7, 2:10, 2:74, 2:88, 2:93, 2:118, 3:7, 3:8, 3:29, 3:103,
3:118, 3:119, 3:126, 3:151, 3:154, 3:156, 3:167, 4:63, 5:7, 5:13, 5:41,
5:52, 5:113, 6:25, 6:43, 6:46, 6:110, 6:113, 7:43, 7:100, 7:101, 7:179,
8:2, 8:10, 8:11, 8:12, 8:43, 8:49, 8:63, 8:70, 9:8, 9:14, 9:15, 9:45, 9:60,
9:64, 9:77, 9:87, 9:93, 9:110, 9:117, 9:125, 9:127, 10:57, 10:74, 10:88,
11:5, 13:28, 14:37, 14:43, 15:12, 15:47, 16:22, 16:108, 17:46, 18:14,
18:57, 21:3, 21:102, 22:32, 22:35, 22:46, 22:53, 22:54, 23:60, 23:63,
24:37, 24:50, 26:200, 27:74, 28:69, 29:10, 29:49, 30:59, 31:23, 33:4,
33:5, 33:10, 33:12, 33:26, 33:51, 33:53, 33:60, 34:23, 35:38, 39:7, 39:22,
39:23, 39:45, 40:18, 40:19, 40:56, 41:5, 42:24, 47:16, 47:20, 47:24,
47:29, 48:4, 48:11, 48:12, 48:18, 48:26, 49:3, 49:7, 49:14, 57:6, 57:16,
57:27, 58:22, 59:2, 59:9, 59:10, 59:13, 59:14, 61:5, 63:3, 64:4, 66:4,
74:31, 79:8, 83:14, 100:10, 104:7, 114:5.

## 2. "six" seated as seksmannafar ("six-oared rowing boat") → seks — 7 tokens in 7 verses

Kaikki ground, quoted: headword **seks**, pos "num", senses glosses ["six
(cardinal numeral after fimm ("five") and before sjey ("seven"))"]. The
headword entry itself is the ground; the build's inversion had skipped pos
"num" entries, which is why no numeral seat existed.

Seats (7): 7:54, 10:3, 11:7, 25:59, 32:4, 50:38, 57:4.

## 3. "stars" seated as stjørnugrús ("stardust / cluster of stars") → stjørnur — 11 tokens in 11 verses

Kaikki ground, quoted: headword **stjørna**, pos "noun", senses glosses
["star"]. Its forms table carries {"form": "stjørnur", "tags": ["plural"]}
and, in the declension table, {"form": "stjørnur", "tags": ["indefinite",
"nominative", "plural"]} — the attested indefinite nominative plural
seated here.

Seats (11): 6:97, 7:54, 16:12, 16:16, 22:18, 37:88, 52:49, 55:6, 56:75,
77:8, 81:2. (The checker counted 15 stjørnugrús tokens in the book; the
other 4 align to the master words "clusters" (3) and "clustered" (1),
which are not the "stars" seat and were not touched — see below.)

## 4. "one" seated as "man" at 112:1 → ein — 1 token in 1 verse

Kaikki ground, quoted: headword **ein**, pos "num", senses glosses ["one
(1)"]; the same headword also stands as pos "pron" with glosses ["one"].
The citation form ein was seated. 112:1 now reads: "halda hann Guð ein."
(the checker's other findings at this verse — say→halda — are part of the
wider loose-seat class the checker named as inherent to the skeleton and
were not in this tranche's targets).

Seat (1): 112:1.

## 5. Cosmetic: "m.a.." double period → "m.a." — 9 verse-final seats

The seat "m.a." for "others" plus the verse-final full stop produced
"m.a.." at exactly the 9 seats the checker named. The fix removed only the
duplicated final period; no word changed.

Seats (9): 2:87, 12:106, 26:66, 26:84, 26:172, 37:82, 37:136, 43:56, 77:17.

## Totals and confinement

- Token-level changes: 171 (143 hearts + 7 six + 11 stars + 1 one + 9
  punctuation).
- Distinct verses changed: 162 (7:54 carries both a six and a stars seat).
- Seat-for-seat diff against work/verses-store-backup-pre-repair-2026-11-30.json:
  exactly the 162 intended verses differ; 0 extra verses, 0 intended verses
  missed. Confinement verified by machine comparison, not by eye.
- No GAP marker was added or removed in this tranche: every reseat is a
  seat-for-seat replacement grounded above, so no family fell back to GAP.

## Left untouched, on the record (outside this tranche's named seats)

The alignment diagnostic showed *fuglur* also rendering the master words
"two" (111 tokens), "birds" (15) and "bird" (5), and *stjørnugrús* also
rendering "clusters" (3) and "clustered" (1). "bird"→fuglur is the correct
sense; the others were not among the checker's token-verified targets for
this tranche and were left exactly as built, per confinement. They are
named here so a later tranche can take them up on a verified finding.

## Post-repair verification

- Lane verify.py re-run: **PASS** — 6,236 seats = master; seat-set equal;
  per-surah grid equal; store = json = txt; no empty seats; no "redacted";
  GAP brackets balanced.
- GAP census recomputed from the repaired quran-fao.json: **15,537
  markers, 5,216 verses carrying ≥1 marker, 2,880 distinct GAP terms** —
  identical to the pre-repair census, as expected for seat-for-seat
  replacements. The manuscript's front-matter census therefore carries no
  stale figure; a dated repair note has been added to the front matter
  instead of altering its census, and a dated addendum carrying these
  updated figures has been appended to
  FLAGS-AND-GAPS-DISCLOSURE-FAO-2026-11-30.md (its history not rewritten).
- Residual counts: seksmannafar 0; "m.a.." 0; stjørnugrús 4 (the
  clusters/clustered seats above); fuglur 131 (the two/birds/bird seats
  above).

No shelf was touched and no git command was run.
