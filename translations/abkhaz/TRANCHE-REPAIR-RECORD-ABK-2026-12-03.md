# TRANCHE REPAIR RECORD — ABKHAZ (abk)

Date: 2026-12-03, after the first build and the independent
checker's seat review, before landing. Mechanism:
`work/repair-overrides.json`, consumed by `build.py` after the
fixed seats and GAP blocks are applied; the text was then rebuilt
in full and the canonical verify re-run (PASS). Every seat below
was verified token by token against the seated headword's own dump
glosses before it was touched — candidates alone were never
repaired.

## GAPped (3 seats removed)

| Seat removed | Was seated as | Ground (the headword's own glosses) |
|---|---|---|
| woman | аҷыфына | "a flirtatious woman (in a negative way)" — a pejorative characterisation, not the noun *woman*. The gate's attested аҧҳәыс / аҳәса are not in the dump; no attested alternative. |
| word | амаӡажәа | "secret word" — the English word sat inside the gloss phrase; the headword is a compound meaning *secret word*, not *word*. No attested alternative in the dump. |
| up | аҩеидасра | "to grow up" — the English word sat inside the gloss phrase; the headword is the verb *grow up*, not the adverb. No attested alternative. |

## Reseated (1 seat, on an attested alternative in the same dump)

| Seat | Was | Now | Ground |
|---|---|---|---|
| light | алас | **алаша** | алас is "light (of weight)"; алаша is the dump's headword glossed exactly "light". |

## Effect of the tranche

Seat dictionary 1,321 → 1,318. GAP markers 64,119 → 64,320;
verses carrying a GAP 6,213 (unchanged in count, widened in
content); distinct GAP terms 5,278 → 5,283. Canonical verify
re-run after the rebuild: **PASS** (6,236 seats = master; seat-set
and per-surah grid equal; store = json = txt; brackets balanced).
The checker's gloss-scan after the tranche flags only the
adjudicated fixed seat (god → анцәа).
