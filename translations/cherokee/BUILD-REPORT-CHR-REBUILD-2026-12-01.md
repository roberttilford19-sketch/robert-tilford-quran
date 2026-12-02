# BUILD REPORT — Cherokee (chr) Quran Draft — REBUILD 2026-12-01

DRAFT — NOT PUBLISHED · Built under the Front-Door Loop (2026-11-29) and the Pipeline Landing Authorization (2026-11-14), launched on Robert's ruling of 2026-12-01: "I want that Quran translation done. Let's go."

## Method
Deterministic word-by-word build from the Locked English Master, mirroring the house's skeleton-lane method (Mirandese model): every master verse rendered in master word order; each English token replaced by its attested Cherokee citation form, printed as syllabary with transliteration in parentheses; unseated tokens as ⟦GAP: …⟧ markers. Disclosed devices: zero-article (a, an, the dropped); zero-copula/auxiliary (closed class dropped); inflection stripping (plural -s/-es/-ies, possessive 's) to a seated citation form; proper-name device restricted to an adjudicated allowlist of 119 names (persons, peoples, places, books, named things, muqatta'at letter names) — divine epithets, titles, and pronouns GAP. Surah introductions carried in English as the master carries them; each verse's Arabic printed beneath it exactly as the master carries it; the 15 prostration notes carried verbatim; the surah-opening Basmalah (112 surahs) printed in Arabic exactly as the master, followed by the seated Cherokee rendering of 1:1.

## Seats
236 distinct English seat keys in total: 21 fixed-seat entries (covering the audit's 18 verified seats — the angel singular and plural forms and the send-root apostle/messenger keys counted as separate entries) + 227 dictionary entries from the Feeling-derived lists, with 12 keys held in both bases, the fixed seats governing where they overlap; 224 distinct printed (syllabary, transliteration) pairs. (Arithmetic corrected on the independent checker's Item 1; see the repair record.) The flagged form a-tsi-no-he-lv-s-gv is on a build blocklist and is mechanically absent from the output (verified by scan, and independently by the checker). Two dictionary rows were excluded on the record: the corrupted 'heaven' row and the speed-sense 'fast' row. One post-check repair: 'lamp' reseated to ᎠᏨᏍᏙᏗ from the row glossed solely 'lamp' (checker Item 4), changing exactly 5 verses (24:35, 25:61, 41:12, 71:16, 78:13) and the syllabary count by +6; every other census figure is unchanged from the checked build.

## Counts (machine, from the built text)
- Verses: 6,236 of 6,236; per-surah grid exact against the master; first seat 1:1, last seat 114:6; no empty seats.
- Seated Cherokee tokens: 12,330. Cherokee syllabary characters: 39,453 (the superseded artefact: 0 in 1,437,945 characters).
- GAP markers: 103,388 in 6,229 verses; 6,607 distinct unseated terms. Fully seated verses: 7.
- Dropped under the disclosed devices: 22,222 tokens.
- Bare-English audit: every alphabetic token in the output is either a seated transliteration, a GAP term, or an allowlisted proper name — zero exceptions (recomputed at build time).

## Files
- `ayah-companion-manuscript-CHR-REBUILD-2026-12-01.md` — the readable manuscript (SHA-256 61107fbe183e34a4735111c07e64420362603675fcef3fdc904486dbb3087597).
- `quran-CHR-REBUILD-2026-12-01.json` / `.txt` — the verse store, identical to the manuscript at every seat.
- `glossary-CHR-REBUILD-2026-12-01.md`, `FLAGS-AND-GAPS-DISCLOSURE-CHR-REBUILD-2026-12-01.md`, `SOURCES-AND-LICENCES-CHR-REBUILD-2026-12-01.md`, this report, the independent checker's report, and the PACK-NOTE.

## Supersession
The earlier shelf manuscript `ayah-companion-manuscript-CHR.md` (SHA-256 bd90a08ff4ac8234389829eb5da080aebc56898e7aef070ad2a93a5fa359a740, unchanged by this build) is preserved untouched as an artefact of record and is superseded as a build by this rebuild. Its MANIFEST.txt and PDF are likewise untouched.
