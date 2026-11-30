# Sakha lane — build spec, 2026-11-29

- Lane: Sakha / Yakut (sah), literary standard, Cyrillic
  alphabet of 1939 (WAVE0-ATTESTATION-2026-11-29.md).
- Master: master-verses.json (114 surahs / 6,236 verses; Locked
  English Master manuscript MD5 ecc5b8e2848e5044186b7ad82bed9f4e).
- Gate: PASS 2026-11-29 under the Front-Door Loop Rule; build
  brief in SAKHA-SOURCE-GATE-2026-11-29.md §5 (second half).
- Gate law: attested forms only (Pekarsky; Big Explanatory
  Dictionary; Bible control — all fact and citation only;
  Apertium `apertium-sah` GPL v3 as form check; UD YKTDT
  CC BY-SA 4.0 as running-text attestation); GAP markers held
  open; no invented words; NO Dolgan forms; no Tatar, Turkish,
  Kazakh, Evenki, Even, Mongolic or Russian forms dressed as
  Sakha. Zakat carries no percentage (the Quran gives none).
- FIDELITY LAW (the Yupik lesson): every verse is a full
  clause-by-clause translation of the English master verse —
  no clause dropped, no verse collapsed to concept tokens.
  Long verses get an explicit clause mapping in the crew notes.
  Desk screen before counting any batch: exact keys, master
  order, count, no duplicates, GAP census, retained-English
  screen (zero tolerance outside GAP markers and the
  transliterated names Allah / Ar-Rahman / Ar-Rahim / Quran),
  codepoint screen (Sakha Cyrillic letters only outside GAP
  markers), token-ratio floor 0.35 against the master (any
  verse under is desk-flagged; Sakha is agglutinative, so the
  healthy band is set from the first waves, Khakas median ~0.77).
- Grain: waves of 75 verses in master order, 3 sub-crews of 25
  per wave (W<n>A/B/C), desk-checked batch by batch.
- Master defects: the Locked Master carries inherited
  "<redacted>" placeholders (known seats include 11:2, 12:96,
  33:45, 35:24, 39:7, 48:8) — render by surrounding sense,
  never print the placeholder, flag in notes.
- Output per crew: work/batch-<id>.json {"surah:verse": "text"}
  plus work/notes-<id>.md (clause mappings for long verses,
  GAP list, flagged seats, attestation sources for non-obvious
  seats). Draft-first, incremental writes.
- After 6,236: merge to work/build-draft.json, canonical
  verify, independent checker, Purple sweep (REPORT only),
  shelving pack in pack/ only. NO git commands in
  ~/workspace/robert-tilford-quran; copy NOTHING into it.
  Landing is a separate desk step after all gates pass.
  DRAFT — NOT PUBLISHED throughout. No first-translation claim
  beyond the bounded, dated form if the gate record supports
  one (gate: no complete Sakha Quran found after research,
  2026-11-28/29 searches — not found, not proven non-existent).
