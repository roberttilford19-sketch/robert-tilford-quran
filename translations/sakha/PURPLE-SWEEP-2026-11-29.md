# Sakha lane — PURPLE SWEEP REPORT, 2026-11-29

Purple's role is REPORT ONLY: this sweep measures and reports; it has not
edited, rewritten, or applied anything to any build text. Every item below
is a measurement labelled as a CANDIDATE for the checker — not a verdict.
Sweep run over work/build-draft.json against master-verses.json and the
250 batch notes files (script and measurements preserved at
work/purple-sweep-script-2026-11-29.py and
work/purple-sweep-measurements-2026-11-29.json). Status: DRAFT — NOT
PUBLISHED.

## 1. Coverage
- Total verses: 6,236; unique keys: 6,236; duplicates: 0.
- Exact master order match: True; missing: 0; extra: 0.
- Contiguity 1:1–114:6 holds; per-surah counts match the master (114 surahs).

## 2. GAP census
- Total markers: 4,797 across 2,698 verses; 158 distinct terms; malformed markers: 0.
- Marker terms appearing in the draft but not literally in any batch-notes
  file (extraction candidates, 6): [GAP: Azar], [GAP: Baal], [GAP: Elias],
  [GAP: Muhammad], [GAP: Sinai], [GAP: church]. All six are covered by the
  glossary's standing GAP law (proper names GAP as a class; "church" is a
  named glossary GAP term) — candidate note only, no novel-term finding
  is asserted.
- Largest terms: believe 1,082; messenger 361; revelation 229;
  forgiveness 224; worship 175; mercy 156; scripture 140; Moses 136;
  sin 130; merciful 126; soul 126; resurrection 106; Hereafter 103;
  hell 97; repentance 81; Pharaoh 74; paradise 72; faith 70.

## 3. Codepoint and retained-Latin census
- Dolgan Ӈ/ӈ (U+04C7/U+04C8): 0 in the full text.
- Every retained-Latin word in the draft, counted exhaustively, is one of:
  the standing transliterations Allah (1), Ar-Rahman (20), Ar-Rahim (6),
  Quran (68); the muqatta'at letter names Alif (13), Lam (13), Meem (17),
  Ha (9), Ra (6), Seen (5), Ta (4), Saad (3), Ya (2), Ayn (2), Qaf (2),
  Kaf (1); and Islam / Islam- (5 seats: 3:19, 3:85, 5:3, 6:125, 61:7).
  No other Latin word occurs. CANDIDATE for the checker: verify.py's
  transliteration set names only Allah / Ar-Rahman / Ar-Rahim / Quran, so
  the canonical verify's Latin screen FAILS on the letter names and the
  Islam seats although deskcheck.py's wider set passes Alif/Lam/Meem —
  a tool-set mismatch across the lane's own screens, carried as an open
  item, not silently resolved by this sweep.

## 4. Token ratios vs master
- Minimum 0.375; median 0.826; maximum 2.00; zero verses under the 0.35 floor.
- 34 verses under the 0.50 candidate line (full list in the measurements
  file); all are short master verses — candidate list only.

## 5. Repeated texts
- Texts repeated more than three times are all refrains or formulaic
  seats: the Surah 55 refrain (31 occurrences, one fixed string, as the
  fidelity law requires), the Surah 77 refrain (10), letter-name openings
  ("Alif, Lam, Meem." ×6; "Ha, Meem." ×7), and repeated prophetic
  formulae. No accidental duplication candidate was found.

## 6. Placeholder and empty screens
- "redacted" printed anywhere: False. Empty verses: none.
