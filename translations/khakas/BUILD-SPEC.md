# Khakas lane — build spec, 2026-11-28

- Lane: Khakas (kjh), literary Sagay–Kacha standard, Cyrillic
  39-letter alphabet (ATTESTATION-AUDIT-2026-11-28.md).
- Master: master-verses.json (114 surahs / 6,236 verses; MD5 of
  the corrected manuscript ecc5b8e2848e5044186b7ad82bed9f4e).
- Gate law: attested forms only (Subrakova 2006; Baskakov 1953 via
  its English derivative; parallel corpus for syntax/forms);
  GAP markers held open; no invented words; no Shor/Tuvan/Chulym/
  Northern Altai forms; fact-and-citation use only of all sources.
- FIDELITY LAW (the Yupik lesson, 2026-11-28): every verse is a
  full clause-by-clause translation of the English master verse —
  no clause may be dropped, no verse may collapse to concept
  tokens. Long verses get an explicit clause mapping in the crew
  notes. Desk screen before merge: per-verse token ratio against
  the master (healthy band learned from Friulian ~1.16 median;
  Khakas is agglutinative, so a lower band is expected and will be
  set from the pilot — any verse under 0.35 of its master token
  count is desk-flagged), GAP census, retained-English screen
  (zero tolerance outside GAP markers and proper names),
  codepoint screen (only the 39 build letters; ҷ U+04B7 and
  Ӓ U+04C0-family seats excluded — note Ӌ U+04CB/CC is required,
  Latin letters excluded).
- Grain: pilot first at small grain (two pilots, ~22–25 verses
  each). Full waves only after a pilot passes the desk fidelity
  screen. Wave batches follow the Friulian 12-batch grid only at
  a grain the pilot proves buildable.
- Output per crew: work/batch-<id>.json {"surah:verse": "text"}
  plus work/notes-<id>.md (clause mappings for long verses, GAP
  list, flagged seats). Draft-first, incremental writes.
- After 6,236: canonical verify, independent checker, Purple
  sweep reconciled, formatting, shelving pack; land ONLY if every
  gate passes, explicit-path staging, push, origin-verify,
  DRAFT — NOT PUBLISHED, commit hash reported.
