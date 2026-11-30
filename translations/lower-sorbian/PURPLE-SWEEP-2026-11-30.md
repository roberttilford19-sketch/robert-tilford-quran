# PURPLE SWEEP — Lower Sorbian (dsb) Quran Draft
Date: 2026-11-30 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-lower-sorbian/
**REPORT ONLY. Purple APPLY was not run, and no text was changed by this sweep.** Checker: independent audit crew (not a native Lower Sorbian reviewer; native-speaker review for this lane remains unsecured). All figures recomputed by the checker's own scripts; no lane script was run and no lane code imported.

## Method

Every distinct token of the built text (quran-dsb.json, all 6,236 verses, GAP markers removed whole before tokenising) was screened against the allowlist:

- (a) every value of work/eng2dsb.json (1,773 seats);
- (b) build.py's FIXED seats (56 mappings, parsed from the file's text; their values are already inside (a), verified unaltered by the checker report);
- (c) the proper-name allowlist recomputed independently by the disclosed rule (tokens capitalised mid-verse whose lowercase form never occurs as a common word in the master, minus seated words, minus the epithet exclusion list, plus allah/quran/qur'an): 256 distinct forms, matching the build record's count;
- (d) the Basmalah tokens of the fixed 1:1 string: W, mjenju, Boga.

Tokenisation for the sweep is Unicode-aware and compound-aware (letter sequences joined by internal hyphens or apostrophes count as one token, matching how the build's own tokeniser treats "Desert-Arabs", "Zul-Qarnain", "All-Encompassing", "Qur'an" and kin). This matters: a letter-only tokenisation splits those kept compounds at their hyphens and manufactures fragment candidates ("Desert", "Arabs", "Qarnain", "Ever", "Forgiving", "s", and similar, 25 fragment types in the checker's first pass). Those fragments were adjudicated as tokenisation artefacts of the sweep itself — each is a piece of a whole compound that traces under (c) — and the compound-aware recount below is the sweep's result of record.

## Result

- Distinct tokens in the built text (GAP markers removed whole): **924**.
- Traced to the allowlist: **924**.
- Untraced candidates: **0**.

Every token in the built text traces to a seat value, a fixed seat, a recomputed name-rule keep, or the fixed Basmalah string. There are no stray tokens, no tokens from outside the pipeline, and no unexplained residue.

Basmalah tracing, as tasked: of the three Basmalah tokens, **none traces to (a), (b) or (c)**. W, mjenju and Boga stand only as DNW-attested Basmalah forms — the composed fixed string of 1:1, whose forms the checker verified against the DNW citation record (work/dnw-verify.json / work/dnw-verify2.json: the phrase "W mjenju", the genitive Boga, and the epithet forms all appear there). They are accounted for, and their sole ground is the disclosed Basmalah exception (device D2's one named exception), stated here so the trace is not mistaken for an ordinary seat trace.

## What Purple does not say

Tracing is not sense-checking. This sweep establishes only that every token in the built text has a documented provenance in the pipeline's own materials; it says nothing about whether a traced seat carries the right meaning at the seat where it stands. A token can trace perfectly and still be the wrong word. The checker report (CHECKER-REPORT-INDEPENDENT-2026-11-30.md) names eight such cases, all of them fully traced here: Item 1 "of" → inženjerski (traces to (a); its only dump gloss is "of, relating to, or pertaining to engineers or engineering"), Item 2 "what" → ha, Item 3 "me" → wódaj, Item 4 "great" → chrust, Item 5 "present" → bog, Item 6 "saw" → piła, Item 7 "female" → Serbowka, and Item 8, the name-rule keeps that trace to (c) while being common English words or epithets rather than names. The clean sweep and the item list are both true at once, and neither dilutes the other: the book contains no token the pipeline cannot account for, and eight accounted-for seatings are wrong-sense or surplus findings for the repair wave.

*Purple sweep, report only, 2026-11-30. No APPLY run; no text changed.*
