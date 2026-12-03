# TRANCHE REPAIR RECORD — Kashubian (csb) Quran Draft
Date: 2026-12-03 · DRAFT — NOT PUBLISHED · Repairs applied under the
audit-application standard (Robert, 2026-11-27) to the independent
checker's token-verified items (CHECKER-REPORT-INDEPENDENT-CSB-2026-12-03.md §6).

## What was applied

- **To GAP (7 seats, no attested citation-form alternative in the
  base for any of them):** of (→absolutorium, 3,502 master tokens),
  it (→trzeba, 1,707), say (→głos, 752), upon (→pòdjic, 279),
  made (→brzëczka, 218), by (→do for the by key only, 414),
  any (→zówizó, 154). Grounds per seat in the checker report §6.
- **Reseated to dump-attested plainer forms (5):** man → chłop,
  woman → białka, eat → jesc, hand → rãka, go → jic. Each reseat
  target is a Kaikki headword whose own gloss carries the plain
  sense (chłop, białka and jesc are also the gate's Swadesh forms).
- Mechanism: work/repair-overrides.json, read by build.py after the
  fixed seats; the pre-repair build is preserved at
  work/quran-csb-pre-repair.json and work/build-stats-pre-repair-2026-12-03.json.

## Confinement and outcome (machine-counted)

- Diff vs the first build: exactly **3,820 verses** changed; no
  verse outside the twelve seats' token families changed.
- GAP census: 30,486 markers in 5,941 verses → **37,575 markers in
  6,073 verses** (+7,089 net; the five reseats added none); distinct
  GAP terms 3,994 → 4,003; seat dictionary 3,213 → 3,206 seats.
- Post-repair: lane verify.py PASS; the independent checker's
  structural recomputation re-run with identical figures; Purple
  sweep re-run (1,181 distinct tokens, 1,167 traced, the same 14
  adjudicated candidates, 0 inventions).
