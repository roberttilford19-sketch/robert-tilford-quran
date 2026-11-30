# TRANCHE REPAIR RECORD — Galician (glg) Quran Draft
Date: 2026-11-30 · DRAFT — NOT PUBLISHED · Repair crew, confined reseat tranche

Basis: CHECKER-REPORT-INDEPENDENT-2026-11-30.md items 1–11 (wrong-sense
seats verified token-by-token by the independent checker), applied under
the audit-application standard (Robert's ruling, 2026-11-27):
desk-verified findings applied most serious first, only the seats named,
nothing else. Where the checker left the repair open (items 1, 2, 4, 5,
10), the coordinator's adjudication is stated at the item.

Method: before any edit, verses-store.json was copied to
work/verses-store-backup-pre-repair-2026-11-30.json (and the pre-repair
build-stats and FLAGS disclosure beside it). The repair script
(work/repair-2026-11-30.py) reproduced build.py's token alignment in
memory and asserted exact equality with the pre-repair text for all
6,236 verses (0 mismatches), so every replacement was made at the
rendered element aligned to its master word — not by string search.
This matters: *non* also legitimately seats the master's "not", *chufa*
correctly seats "mockery/joke", and *patrón* correctly seats "pattern";
a blanket replace would have broken all three. The same verse texts
were written to verses-store.json, quran-glg.json and quran-glg.txt, and
the manuscript and FLAGS disclosure were regenerated from the repaired
census by gen_docs.py. Full per-seat change list:
work/repair-changes-GLG-2026-11-30.json. All replacement forms are
attested in the lane's Kaikki dump; the gloss ground is quoted at each
item from the dump entries the coordinator re-read at repair time.

## Reseats to attested forms (ground quoted from the dump)

1. **upon → sobre** (checker item 3) — 279 tokens. Dump: sobre, pos
   prep, glosses ["on, atop"], ["about, concerning"]. achar ("to find,
   come upon") was the wrong sense.
2. **praise family → eloxio** (item 6) — 65 tokens (praise 46, praises
   11, praised 7, praising 1; the family forms reach the seat through
   the disclosed English lemma fallback and carry the same defect).
   Dump: eloxio, pos noun, glosses ["praise, compliment"]. chufa's
   leading senses are "mockery; joke" and "boast, brag"; 1:2 now opens
   "eloxio a Deus".
3. **straight → dereito** (item 7) — 41 tokens. Dump: dereito, pos adj,
   glosses include ["straight (not crooked or bent)"]. hetero carried
   the sexual-orientation sense at 1:6; now "dereito vía".
4. **trouble family → traballo** (item 8) — 12 tokens (trouble 8,
   troubled 2, troubles 1, setback 1), every *foda* token in the book.
   The checker confirmed the suspicion the build sample raised: foda's
   sole citation sense is glossed "trouble; setback" and is tagged
   "vulgar" in the dump itself. Dump ground for the reseat: traballo,
   pos noun, glosses ["travail, trouble, hardship, hard times,
   difficulty"]. Residual foda in the repaired text: 0.
5. **master family → amo** (item 9) — 22 tokens (master 19, masters 3).
   Dump: amo, pos noun, glosses ["master"], ["tutor"], ["steward"],
   ["landlord"]. patrón is gloss-attested for "master, boss" but
   carries "pattern/boss" as its centre of gravity — a register hazard
   at 1:4, now "amo de día de xuízo".
6. **morning → mañá** (item 10a) — 31 tokens. The checker verified no
   alternative; the coordinator's repair-time probe of the dump found
   one and verified it: mañá, pos noun, glosses ["morning"] (also adv
   "tomorrow"). boas was a greeting interjection standing for the noun
   at 93:1; now "por mañá luz".
7. **light → luz** (item 10b) — 52 tokens. Likewise verified at repair
   time: luz, pos noun, glosses ["light"], ["daylight"]. leve is the
   weight sense. The master's "light" is overwhelmingly the
   illumination noun (24:35 now opens "Deus luz de ceo e terra"); any
   adjective residue rides as a disclosed skeleton defect of the same
   class.
8. **woman → muller** (item 11) — 13 tokens. Dump: muller, pos noun,
   glosses ["woman"], ["wife"]. tía's leading sense is "aunt".

## Reseats to GAP (coordinator adjudications on the checker's open items)

9. **them → ⟦GAP: them⟧** (item 1) — 2,218 tokens. carroucha's senses
   are heather, seaweeds and cockroach; the seat arose from a tier-1
   gloss accident ("among them:" inside another entry's gloss). No
   attested citation-form alternative exists in the base (os/as are
   form-of only). The checker offered GAP or a method amendment
   (admitting form-of pronouns, amending device D2 book-wide); the
   coordinator rules GAP: the confined, law-consistent repair, exactly
   as the Faroese lane GAP'd "those" (×1,189) rather than amending its
   device. A D2 amendment remains an Audit Wave question.
10. **him → ⟦GAP: him⟧** (item 2) — 1,049 tokens. consigo means "with
    him/her/it, with them" — it adds a preposition the master does not
    carry at every bare "him". Same adjudication as item 9 (o is
    form-of only).
11. **at → ⟦GAP: at⟧** (item 4) — 148 tokens. The preposition was
    seated as *non*, the negation (gloss path "not at all") — the
    sample's only meaning-reversal hazard, inserting a "not" the master
    lacks. The checker verified no clean attested seat; GAP is its own
    named honest repair. Elements aligned to the master's "not" that
    render non were not touched.
12. **like family → GAP** (item 5) — 154 tokens (like 148, likes 6).
    saber ("know; taste; enjoy") was the wrong sense for the
    preposition. The checker's nearest attested form, como, is glossed
    "as" — a near-synonym, not the verified sense, and the family
    includes verb uses como cannot serve. GAP, on the same ground as
    items 9–10: a repair seats only a verified sense or holds the seat
    open.

## Totals and confinement

- Token-level changes: 4,084 (the checker's items counted 4,056 tokens
  for the exact headwords; the tranche's family forms — praises/praised/
  praising, masters, troubled/troubles, likes — are the same seats
  reached through the disclosed lemma fallback and carry the same
  verified defect, +28).
- Distinct verses changed: 2,553.
- Seat-for-seat diff against work/verses-store-backup-pre-repair-2026-11-30.json:
  exactly the 2,553 intended verses differ; 0 extra verses, 0 intended
  verses missed. Confinement verified by machine comparison, not by eye.
- Residual counts in the repaired text: carroucha 0, consigo 0, foda 0,
  hetero 0.

## Left untouched, on the record (outside this tranche's named seats)

The alignment diagnostic showed *chufa* also rendering the master words
"mockery" (7), "joke" (5), "jokes" (1) and "joking" (1) — chufa's own
attested senses, correct seats, untouched; and *patrón* also rendering
"pattern" (3 — its literal sense), "household" (5), "patrons" (1) and
"mastered" (1 — a family form outside the checker's verified item).
They are named here so a later tranche can take up any of them on a
verified finding. The seat dictionary work/eng2glg.json stands as built;
every reseat above is recorded here and in the per-seat change list, and
the repaired forms (sobre, eloxio, dereito, traballo, amo, mañá, luz,
muller) are all dump-attested as quoted, so no repaired token is an
invention.

## Post-repair verification and census

- Lane verify.py re-run: **PASS** — 6,236 seats = master; seat-set
  equal; per-surah grid equal; store = json = txt; no empty seats; no
  "redacted"; GAP brackets balanced.
- GAP census recomputed from the repaired quran-glg.json: **11,162
  markers in 4,565 verses, 1,574 distinct GAP terms** (pre-repair:
  7,593 in 3,919 verses, 1,569 distinct — the +3,569 markers are exactly
  the GAP reseats: them 2,218 + him 1,049 + at 148 + like 148 + likes
  6). The manuscript front matter and the FLAGS disclosure were
  regenerated from the repaired census, so the book's face carries the
  true figures; the pre-repair census is preserved in this record and
  in work/FLAGS-DISCLOSURE-PRE-REPAIR-2026-11-30.md.
- Top post-repair GAP families: them ×2,218, him ×1,049, whoever ×232,
  sent ×172, like ×148, at ×148, righteous ×141, came ×133, every ×133,
  hereafter ×101.

No shelf was touched and no git command was run by the repair crew.
