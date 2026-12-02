# REPAIR RECORD — Cherokee (chr) REBUILD — post-checker, 2026-12-01

The independent checker returned PASS WITH ITEMS (CHECKER-REPORT-INDEPENDENT-CHR-REBUILD-2026-12-01.md). Under the audit-application standard, the verified items were applied before landing. Dispositions:

**Item 1 — seat arithmetic (APPLIED).** The build report's "247 seats / 20 fixed entries" was wrong. The files hold 21 fixed-seat entries + 227 dictionary entries with 12 overlapping keys = 236 distinct English seat keys, 224 distinct printed (syllabary, transliteration) pairs. The build report and pack-note now carry the corrected figures.

**Item 2 — overridden dictionary variants (DOCUMENTED).** glossary.json's dictionary-side transliterations for one (saquu), woman (ageya), dog (gitli), and sun (the list's phrase form) are overridden by the fixed seats; the printed text follows the audit forms throughout (the checker verified all 12,330 printed pairs against the frozen base with the fixed seats applied). The glossary now names the four overridden keys on its face.

**Item 3 — the 'land' ground (ANSWERED ON THE FILE; documentation clarified).** The seat stands: glossary.json already cites the audit's span statement as the ground ("elohi verified at Acts 1:8 and Col 1:6 spanning earth/world/land"); the dictionary rows attest the form under 'Earth'/'world'. What misled was the human glossary's compressed source key, which has been corrected to cite the audit span for 'land' and 'world'. No printed token was ever in question.

**Item 4 — 'lamp' and 'gate' sources (APPLIED in part).** 'lamp' is reseated from ᎠᏨᏍᏗ (the 'light, lamp' row's form, seated by an adjudication-block error in the first glossary pass) to ᎠᏨᏍᏙᏗ, the form of the row glossed solely 'lamp' (first500). The reseat changed exactly 5 verses — 24:35, 25:61, 41:12, 71:16, 78:13 — and raised the syllabary count from 39,447 to 39,453; all other census figures are identical to the checked build (verified by a verse-by-verse diff of the pre- and post-repair stores). 'gate' (ᏍᏚᏗ sdudi) stands on the validation-report row — the dictionary site's own published validation report as mirrored — and the glossary now says so on its face; no first500 row exists for it.

No other change was made after the checker's pass. The checker's verdict stands over the landed text with this record riding beside it.
