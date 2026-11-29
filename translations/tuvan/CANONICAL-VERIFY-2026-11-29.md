# Canonical verify — Tuvan lane — 2026-11-29 — DRAFT — NOT PUBLISHED

Run by the desk (continuation coordinator) on completion of the
build, 2026-11-29, against `work/build-draft.json` and
`master-verses.json` in this folder.

- Master: `master-verses.json`, 114 surahs / 6,236 verses,
  extracted from the Locked English Master (BUILD-SPEC.md;
  source manuscript MD5 ecc5b8e2848e5044186b7ad82bed9f4e as
  recorded in the spec). The extract file itself hashes
  MD5 5924f3665f432749cd9f4eda7caf83e7.
- Build-draft key set vs master key set: EQUAL (6,236 = 6,236).
- Per-surah verse counts: all 114 surahs match the master
  exactly; no mismatches.
- Empty verses: none.
- Contiguous coverage: 1:1 through 114:6, complete — no first
  missing verse.
- Batch integrity behind the draft: 253 batch files, 6,236
  total keys, 6,236 unique, 0 duplicates; build-draft key set
  exactly equal to the batch-key set.
- Codepoint screen over the whole draft: Ӧ/ӧ (U+04E6/U+04E7)
  zero, ѳ zero.
- Retained-English screen over the whole draft: Latin words
  outside [GAP: ...] markers zero in every verse.

VERDICT: CANONICAL VERIFY — PASS.
