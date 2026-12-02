# TRANCHE REPAIR RECORD — Asturian (ast) Quran Draft
Date: 2026-12-01 · DRAFT — NOT PUBLISHED

Repairs applied under the audit-application standard (Robert,
2026-11-27): the independent checker's verified findings (§6 of
CHECKER-REPORT-INDEPENDENT-AST-2026-12-01.md) applied as a matter of
course, most serious first. Implementation: build.py amended (FIXED
reseat say→dicir; REPAIR_GAP = {it, said, read} removed from the seat
dictionary) and the full pipeline re-run
(build → gen_docs → verify PASS). Diff against the pre-repair store
(work/verses-store-backup-pre-repair-2026-12-01.json) is confined to
exactly **2,231 verses**:

- **it → ⟦GAP: it⟧** — 1,707 rendered tokens (pesca keeps its verified
  seats for fishing and for the game "tag").
- **said → ⟦GAP: said⟧** — 774 rendered tokens (truébanu removed as a
  seat whole; it has no other English family in the dictionary).
- **read → ⟦GAP: read⟧** — 18 rendered tokens.
- **say family → dicir** — 790 rendered tokens reseated to the
  dump-attested plain headword dicir, "to say".

GAP reseats total 2,499, exactly the checker's census delta
(17,983 → 20,482 pipeline markers; 17,985 → 20,484 in the JSON with
the Basmalah's two). Post-repair verify: PASS — 6,236 seats =
master, seat-set and per-surah grid equal, store = json = txt, no
empty seats, GAP brackets balanced. Post-repair checker recomputation
agrees on every figure (its report §2).
