# TRANCHE REPAIR RECORD — LADIN (lld)

Date: 2026-12-03, after the first build and the independent
checker's seat review, before landing. Mechanism:
`work/repair-overrides.json`, consumed by `build.py` after the
fixed seats and GAP blocks are applied; the text was then rebuilt
in full and the canonical verify re-run (PASS). Every seat below
was verified token by token against the seated headword's own dump
glosses before it was touched — candidates alone were never
repaired.

## GAPped (12 seats removed)

| Seat removed | Was seated as | Ground (the headword's own glosses) |
|---|---|---|
| it | chetù | "right?; is it?; is it not?" — an interrogative tag particle; cannot carry the pronoun. (is → chetù is inert under the closed-class drop and needed no repair.) |
| our | Madona | "Madonna, Our Lady" — the English word sat inside the gloss phrase "Our Lady"; the headword is a title of Mary, not a possessive. No attested alternative in the dump. |
| book | resserver | verb, "To reserve, book" — the act of reserving; the master's Book is the scripture noun. No attested noun alternative. |
| books | cuntabltà | "bookkeeping/accounting" — the word sat inside a compound gloss. (Removed with *book* so the plural cannot route around the repair.) |
| sign | sotscriver | verb, "To sign" — to sign one's name; the master's sign is the omen/portent noun. No attested noun alternative. |
| given | ajache | "because, given that, as, since (causality)" — the conjunction phrase "given that", not the participle of *give* (give itself seats dé). |
| land | fundier | adjective, "land (attributive)" — an attributive form only; the master's land is a noun. No attested noun alternative in the dump (fundier is the dump's only "land" gloss hit). |
| up | pien | "full; full up" — the word sat inside the gloss phrase; pien means *full*. No attested adverb alternative. |
| clear | terjer | verb, "To clear (wipe clean)"; the master's clear is the adjective "evident, plain". No attested adjective alternative. |
| share | aziuner | "stock, share (attributive)" — a financial attributive; the master's share is partaking. |
| found | istituir | "To institute, found" — attested for *establish*, but the master's dominant sense is the past tense of *find*, which this headword cannot carry. |
| things | lerch | "Distance between things; physical extent" — the word sat inside the gloss phrase; lerch is extent/space. With the seat removed, *things* renders through the build's ordinary lemma path to **cossa** ("thing, object") — the attested singular seat. |

## Reseated (2 seats, on attested alternatives in the same dump)

| Seat | Was | Now | Ground |
|---|---|---|---|
| light | lesier | **lum** | lesier is "light (in weight); light (of diet)"; lum is the dump's noun glossed exactly "light". |
| place | meter | **luega** | meter is the verb "to put, place"; luega is the dump's noun glossed "place". |

## Effect of the tranche

Seat dictionary 1,732 → 1,720. GAP markers 38,811 → 41,863;
verses carrying a GAP 6,131 → 6,159; distinct GAP terms 4,727 →
4,746. Canonical verify re-run after the rebuild: **PASS** (6,236
seats = master; seat-set and per-surah grid equal; store = json =
txt; brackets balanced). The checker's gloss-scan after the
tranche flags only the adjudicated fixed seat (god → Die).
