# TRANCHE REPAIR RECORD — Walloon (wa) Quran Draft
Date: 2026-12-01 · DRAFT — NOT PUBLISHED · Applied under the
audit-application standard (Robert, 2026-11-27): desk-verified checker
findings applied as a matter of course, most serious first.

## Basis

CHECKER-REPORT-INDEPENDENT-WA-2026-12-01.md §6: 11 token-verified
wrong-sense seats (attested Kaikki headwords seated by tier-1 gloss
inversion for English senses their own dump glosses do not carry).
Full per-item evidence is in the checker report; this record is the
application log.

## What was applied

Mechanism: work/repair-overrides.json, applied by build.py after the
fixed seats and the GAP blocklist (hook disclosed in BUILD-SPEC.md's
pipeline), then a full rebuild, `cp quran-wa.json verses-store.json`,
gen_docs.py, verify.py.

- **To GAP (9 English seats, no attested alternative in the base):**
  to (amon, 3,254 rendered tokens), for (gade, 1,744), take (råyî,
  479), us (hay, 450), spill (schiter, 201 family), over (pattavå,
  182), old (live), village (dicåce), morning (bondjoû).
- **Reseated to attested alternatives (2):** go→aler (dump verb,
  gloss "to go"); man→ome (dump noun, gloss "man"; the gate's Swadesh
  form). Seats the wrong-sense headwords keep for their verified
  senses: råyî for uproot, live for book, crolé for boy, diski was
  considered for "to" and rejected (directional limit sense only).

## Diff, counted

- Verses changed: exactly **3,359** of 6,236 (pre-repair store backed
  up at work/verses-store-backup-pre-repair-2026-12-01.json; machine
  diff in work/repair-changes-WA-2026-12-01.json).
- GAP markers: 55,569 → **61,395** (+5,826 net; the two reseats add
  none). Verses carrying a GAP: 6,186 → 6,194. Distinct GAP terms:
  4,934 → 4,945.
- Post-repair verify.py: **PASS** (6,236 seats = master; seat-set and
  per-surah grid equal; store = json = txt; no empty seats; no
  "redacted"; brackets balanced). Independent checker structural
  recomputation re-run: identical figures.
