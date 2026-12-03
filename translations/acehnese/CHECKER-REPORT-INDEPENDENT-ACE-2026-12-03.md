# CHECKER REPORT (INDEPENDENT) — ACEHNESE (ace)

Run 2026-12-03 (`work/checker.py`). The checker imports nothing
from the build; it re-reads the master, the landed JSON/TXT store
and the raw Kaikki dump by its own code path, recomputes the
structure and GAP census, and gloss-scans every seated pair: a
seat is a wrong-sense CANDIDATE when the English word never
appears as a whole word in any gloss of the seated headword
(form-of senses skipped).

## Structure — PASS

- Master seats 6,236 = JSON seats 6,236 = store seats 6,236;
  seat-set equal; per-surah grid equal; store = json.
- First verse: "ngön nan Allah, ⟦GAP: beneficent⟧, ⟦GAP: merciful⟧."
- Empty seats 0; "redacted" 0; GAP bracket imbalance 0.

## GAP census (checker count, the count of record)

- **70,058 markers in 6,217 of 6,236 verses; 5,571 distinct terms.**
- Faith markers, exact: satan ×63 · mercy ×140 · judgment ×30 ·
  paradise ×34 · angel ×11 · resurrection ×78 · worship ×136 ·
  covenant ×24 · hell ×93 · hajj ×7 · prophet ×0 · messenger ×0 ·
  prayer ×0 (the last three seated on the gate's full attestation).

## Fixed seats — all verified present

god → Allah · name → nan · earth → bumoe · sun → mata uroe ·
who → soe · we → geutanyoe · you → gata · all → banmandum ·
water → ië · man → ureueng · prophet → nabi · messenger → rasui ·
prayer → seumayang: `fixed_ok` true for every seat.

## Gloss-scan candidates — 12, all adjudicated

Every candidate is a fixed gate seat flagged only as "NO DUMP
ENTRY/GLOSS" — the dump carries no headword for it, exactly as
the gate record establishes; each seat rests on the gate's own
attestation (Daud & Durie thesaurus portions; the 1997 Bible's
contents and text; running religious text for the partial God
seat), cited seat by seat in PRE-BUILD-VERIFICATION and the
glossary:

you → gata (4,450 tokens) · god → Allah (2,568) · we → geutanyoe
(1,814) · who → soe (1,724) · earth → bumoe (374) ·
all → banmandum (247) · messenger → rasui (232) ·
messengers → rasui (126) · prayer → seumayang (55) ·
prophet → nabi (53) · prayers → seumayang (32) ·
prophets → nabi (21).

**No dump-derived seat was flagged.** No wrong-sense seat was
found, so no repair tranche was required (see the tranche
record). Adjudication: PASS, with the 12 fixed seats disclosed
exactly as above — the same posture as the model lanes' fixed
seats, at larger count because the Acehnese dump (661 entries)
is far smaller than the gate's named sources.
