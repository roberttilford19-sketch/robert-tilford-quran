# Evenki lane — PURPLE SWEEP REPORT, 2026-11-29

Purple's role is REPORT ONLY: this sweep measures and reports; it
has not edited, rewritten, or applied anything to any build text.
Every divergence, ratio, and near-duplicate item below is a
measurement labelled as a CANDIDATE for the checker — not a
verdict. Sweep run by the continuation coordinator (run 17) over
work/build-draft.json against master-verses.json and the 250
batch notes files; script preserved at work/purple_sweep.py.
Status: DRAFT — NOT PUBLISHED.

## 1. Coverage

- Total verses: 6,236; unique keys: 6,236; duplicates: 0.
- Exact master order match: True; missing: 0; extra: 0.
- Contiguity 1:1–114:6 holds (canonical verify.py, run the same
  sitting: ALL PASS, per-surah counts matching the master across
  all 114 surahs).

## 2. GAP census

- Total markers: 4,661 across 2,672 verses; 47 distinct terms;
  malformed markers: 0.
- Standing GAP vocabulary extracted from the batch notes: every
  printed term also stands in the notes vocabulary.
- NOVEL marker terms (in the draft, absent from the notes
  vocabulary): NONE.
- Per-term counts (top of the census): faith 1,371; messenger
  381; revelation 339; mercy 315; forgiveness 286; worship 202;
  sin 191; soul 139; scripture 137; hell 137; prayer 132;
  resurrection 121; paradise 106; hereafter 102; angel 91;
  Satan 84; repentance 79; prophet 78; truth 61; judgment 53;
  covenant 49; alms 46; the Last Day 24; mosque 20; pilgrimage
  19; adultery 19; devils 17; fasting 15; temple 9; Sabbath 7;
  Holy Spirit 6; sacrifice 3; pearl 3; camel 3; ape 2;
  witchcraft 2; coral 2; and one each of last day, Spirit,
  Last Judgment, brocade, ruby, pomegranate, monasticism, fig,
  olive, elephant. (Full census: verify.py output, same sitting;
  the three latest terms — fig and olive at 95:1, elephant at
  105:1 — were seated as markers under the disclosed
  concrete-noun practice and are flagged in their batch notes.)

## 3. Codepoint census

- Forbidden codepoints in the full draft text: ң U+04A3: 0;
  Ң U+04A2: 0; precomposed ӣ U+04E3: 0; ү U+04AF: 0.
- ӈ U+04C8 occurrences: 18,141. Combining macron U+0304
  occurrences: 21,246.
- Retained Latin outside GAP markers: 0 verses (verify.py).
- Canonical verify.py verdict on the merged draft: ALL PASS
  (seat-set equality, exact order, per-surah counts, codepoint
  screen, no 'redacted', no empty verses, token floor).

## 4. Token-ratio candidates

- Verses under the 0.35 floor: NONE.
- Verses under the 0.50 candidate line: 12 — 10:6 (0.48),
  22:43 (0.40), 22:61 (0.44), 26:39 (0.45), 37:172 (0.43),
  53:20 (0.43), 54:41 (0.44), 55:10 (0.44), 75:39 (0.42),
  81:3 (0.43), 81:8 (0.43), 81:18 (0.43). All are CANDIDATES
  for the checker; all are short master verses, and the batch
  notes disclose their seats.

## 5. Repetition candidates

- Master-identical verse groups: 40; of these, 24 are rendered
  in the draft with more than one variant (CANDIDATES — the
  surah 26 and surah 55/77 refrain families are the bulk; the
  Wave 76 desk repair already unified the surah 77 refrain
  inside W76B, and any remaining cross-batch refrain variance
  stands for the checker, unharmonised).
- Draft-identical text groups whose master texts differ: 12
  groups (CANDIDATES), concentrated in the surah 26 refrain
  cycle (26:66–26:191), 37:110/121/131, 54:17/22/32/40 and
  57:1/59:1/61:1 — refrain verses whose master wordings are
  near-identical; listed for the checker's fidelity sample,
  not asserted as copy errors.

## 6. What this sweep did not do

No text was edited, no seat harmonised, no finding applied.
All items above ride to the independent checker and, where a
seat genuinely splits, to Robert as decision points.
