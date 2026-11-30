# Shelving pack — Sakha (sah) Quran — DRAFT — NOT PUBLISHED

Landed 2026-11-29 on the GitHub shelf under the Pipeline Landing
Authorization (2026-11-14) and the Front-Door Loop Rule
(2026-11-29), on Robert Tilford's ruling of 2026-11-29 (~17:22
CST): GO on the desk recommendation to unify the Islam seat at
39:22 and land, given after his own cross-check of the decision
point in the Gemini room (audit returned the same day; the desk
verified its three pins against the lane files before landing —
see "The Islam ruling" below). Build complete at 6,236 verses.

## Contents

- `sakha-quran-draft.json` — the complete draft,
  "surah:verse" → Sakha text, in master order; byte-identical
  to the lane's `work/build-draft.json` (MD5
  7159343ab4b8ea6dfac36a62235cee1a; SHA-256
  da885fe7f19b134dd874d3a13186f33f2bb276f68f6852556ef2e222e54ea1db).
- `sakha-quran-draft.md` — the same draft as a readable
  manuscript, surah-headed (MD5 b24ff4b7d824088fccc998655c47f870;
  SHA-256 55bf96b172c22128329a70e798c120fd01bfb774c015d3f51365b2658e223c95).
- This note, the README, the MANIFEST, FLAGS-AND-GAPS.md, and
  the check reports (canonical verify, wave-0 attestation,
  independent check, Purple sweep, licences record, build spec).

## State, with its evidence in the same breath

- Machine count: 250 batch files, 6,236 total keys, 6,236
  unique, 0 duplicates; key order exactly equal to the master
  order; per-surah counts match the master (114 surahs);
  contiguous coverage 1:1–114:6, complete. Re-verified by the
  desk's own machine count at landing, including a full
  batch↔draft value comparison after the 39:22 fix: 0 differing
  values across all 6,236 verses.
- Canonical verify: verify.py at landing — seat-set equality,
  exact master order, per-surah counts, total 6,236, Dolgan
  codepoints zero, no "redacted", no empty verses, token-ratio
  floor 0.35 clear: ALL PASS. Its two retained-Latin screens
  FAIL, as they did before landing, for the disclosed reason
  recorded in FLAGS-AND-GAPS.md (Open item 1): the tool's
  transliteration allow-set names only Allah / Ar-Rahman /
  Ar-Rahim / Quran, while the text lawfully carries the
  muqatta'at letter-names and the six ruled Islam seats as
  retained transliterations (exhaustively classified in the
  Purple sweep §3 and the independent checker report §2).
  verify.py was not edited to make the screen pass. See
  CANONICAL-VERIFY-2026-11-29.md.
- Independent checker: PASS WITH ITEMS —
  INDEPENDENT-CHECK-2026-11-29.md. The checker's own machine
  census re-verified every headline figure exactly (6,236
  entries, exact master order, zero Dolgan codepoints, zero
  verses under the token-ratio floor); its 32-verse fidelity
  sample found no dropped clause, no added material, and no
  meaning reversal. Its §5 items are carried as disclosed
  below; none has been harmonised away.
- Purple sweep: reconciled, report only, no text edited by
  the sweep — PURPLE-SWEEP-2026-11-29.md.

## GAP census

4,796 markers in 2,697 verses, 157 distinct terms, held open
(machine-counted at landing, after the 39:22 fix removed the
single [GAP: Islam] marker). Largest terms: believe 1,082;
messenger 361; revelation 229; forgiveness 224; worship 175;
mercy 156; scripture 140; Moses 136; sin 130; merciful 126;
soul 126; resurrection 106; Hereafter 103; hell 97; repentance
81; Pharaoh 74; paradise 72; faith 70; Abraham 69; blessing
64; Satan 64. The GAP law held throughout: attested forms
only, gaps held open, no invented words, no Dolgan or
other-language forms dressed as Sakha. Full term-by-term
census: CANONICAL-VERIFY-2026-11-29.md and
PURPLE-SWEEP-2026-11-29.md §2.

## The Islam ruling (checker §5, item 1 — ruled and applied)

The independent checker found Islam seated two ways: retained
Latin "Islam" at five seats, but [GAP: Islam] at the sixth,
39:22. On Robert's ruling of 2026-11-29 (~17:22 CST), adopting
the desk recommendation after the Gemini cross-check, 39:22
was unified with the five: "[GAP: Islam]ҥа" → "Islamҥа",
matching 6:125 exactly. The fix was applied identically in
work/build-draft.json and work/batch-W55B.json, and a full
batch↔draft comparison confirms 0 differing values, so the
identity the checker verified is preserved.

The six definite al-islām seats now all carry retained Latin
"Islam" with Sakha suffixes, in one treatment: 3:19 (Islam.),
3:85 (Islam-тан), 5:3 (Islam-ы), 6:125 (Islamҥа), 39:22
(Islamҥа), 61:7 (Islamҕа). A machine census at landing shows
"Islam" at exactly these six seats and [GAP: Islam] at zero
seats.

The two possessive seats were checked and were never
name-seats: at 9:74 the word is rendered as the act of
submission, descriptively, with [GAP: faith] carrying the
seat's faith term; at 49:17 it rides бэриммиигитин ("your
submission"). Neither contains the retained name, and neither
was touched by the fix.

The Gemini audit's three pins, desk-verified against the lane
files before landing: (1) script/spelling — the six seats
carry retained Latin "Islam" (the lane's standing
transliteration class, with Quran, Ar-Rahman, Ar-Rahim, Allah
and the muqatta'at letter-names), not Cyrillic Ислам/Ислаам,
identically formed across all six seats; (2) the possessive
pair 9:74 / 49:17 — as stated above; (3) the checker's
"items" — named in full in the next section. The audit's
dissent is preserved: 39:22 and 6:125 also carry the
verbal-noun sense "submission"; transliteration was preferred
because the five standing seats and the lane's name-class
already carry the word as a name, and no attested Sakha gloss
was seated for it anywhere in the build.

## Open seats carried disclosed (checker §5, items 2–4)

These stand open on the record, per the ruling to land as a
draft with the seats disclosed; none has been harmonised:

2. "Not at all" renders Оҥорума — a negative-imperative shape
   ("do not do it") where the master asserts a negation — at
   four seats: 83:7, 83:14, 83:15, 89:17. The rendering is
   consistent across the four seats (a seat decision, not a
   slip), but it changes the mood of the sentence; by
   contrast "Nay!" at 74:32 is Суох. A ruling or a
   native-speaker check is owed before the lane is treated
   as settled.
3. The Russian naturalised-loan class in waves 78–84
   (inventoried in the checker report §6 — винограды, олива,
   финик, вино, мускус, слон, ковёр, атом, харандаас, and
   their fellows) sits against the spec's line "no Russian
   forms dressed as Sakha." Every instance is disclosed in
   its batch notes with the crews' stated ground
   (naturalised loans, with earlier-build precedents). The
   class stands or falls by a ruling; it is disclosed, not
   hidden.
4. The Spirit seat at 97:4 rides Иччи, while other seats
   print [GAP: spirit] (58:22 and 66:12 named in the W82C
   notes; FLAGS-AND-GAPS.md lists the wider split). The
   notes carry this seat open, not harmonised; it remains
   open and wants a ruling.

Further flagged seats carried open, batch by batch, stand in
FLAGS-AND-GAPS.md (Open item 2).

## Desk work owed in the audit queue (checker §5, items 5–6)

5. Quote-mark typography is mixed across roughly thirty
   verses: the house « » frame alongside ‘ ’, “ ”, „ “,
   ASCII apostrophes (5:110, 5:111, 5:112, 5:116, 6:71),
   and one backtick at 3:193. Cosmetic only; a normalisation
   pass is owed in the audit queue.
6. BUILD-SPEC.md states the Locked Master carries inherited
   "<redacted>" placeholders (naming 11:2, 12:96, 33:45,
   35:24, 39:7, 48:8). The checker's byte-level check finds
   zero "<" characters and zero "redacted" in the master
   file on disk; all six named seats read cleanly and the
   draft renders all six by sense. There is no build defect;
   the spec note itself wants correcting at the desk so a
   later reader does not hunt for placeholders that are not
   in the file. Owed in the audit queue.

## Sources, licences, and attribution

- Locked English Master (Robert Tilford).
- Lexical attestation per the gate record: Pekarsky and the
  Big Explanatory Dictionary of Sakha as fact and citation
  only; the Sakha Bible as control (fact/citation only);
  Apertium `apertium-sah` (GPL v3) as form check; UD YKTDT
  (CC BY-SA 4.0) as running-text attestation. Full record:
  LICENCES-RECORDED-2026-11-29.md, BUILD-SPEC.md, and
  WAVE0-ATTESTATION-2026-11-29.md.

## Honesty statements

This draft is machine-assisted work by non-speakers of
Sakha. It is NOT community-reviewed and has not been
reviewed by any native speaker. It is a working scaffold for
review, shelved as DRAFT — NOT PUBLISHED. No "first ever"
claim is made.

Status: DRAFT — NOT PUBLISHED.
