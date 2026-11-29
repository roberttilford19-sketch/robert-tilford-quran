# Tuvan lane — build spec

- Target: literary Tuvan, Central-dialect base, 36-letter Cyrillic
  orthography (1943–present). DRAFT — NOT PUBLISHED.
- Master: `master-verses.json` in this folder (114 surahs / 6,236
  verses), extracted from the Locked English Master
  `~/workspace/ayah-audit/corrected/ayah-companion-manuscript.md`,
  MD5 ecc5b8e2848e5044186b7ad82bed9f4e (verified 2026-11-28).
- Sources: held corpus + Apertium lexc only (see LICENCES-RECORDED).
  Glossary seats in `glossary.md`; GAP markers for unseated terms.
- Grain: SMALL. Pilot first (A: Surahs 1, 112, 113, 114; B: Surah
  2:1–25), desk fidelity screen before any wave: key completeness,
  token ratio vs master (healthy agglutinative band ~0.4–1.1, no
  collapsed concept-token verses), GAP census, retained-English zero
  outside GAP markers, codepoint screen (Ӧ/ӧ/ѳ zero).
- Long verses: clause mapping in the batch notes; no dropped clauses.
- Output per batch: `work/batch-<id>.json` mapping "surah:verse" →
  Tuvan text, plus `work/notes-<id>.md` (clause maps, GAP list,
  flagged seats).
- Waves after pilots pass: desk-check before every merge; merged
  build only in this lane folder. On 6,236: canonical verify,
  independent checker, Purple sweep, shelving pack IN THIS FOLDER.
- NO git commands in ~/workspace/robert-tilford-quran; NO copying
  into it. Landing awaits Robert's plain go-ahead.
