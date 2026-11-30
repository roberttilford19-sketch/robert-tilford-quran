# Sakha (sah) Quran — FLAGS AND GAPS, 2026-11-29

Status: DRAFT — NOT PUBLISHED. This file discloses, openly and in one
place, every open seat in the merged draft (work/build-draft.json,
6,236 verses). Nothing here has been harmonised away.

## GAP census (machine-counted at completion)

4,797 GAP markers across 2,698 verses, in 158 distinct terms. The GAP
law held throughout: attested forms only, gaps held open, no invented
words, no Dolgan or other-language forms dressed as Sakha. Largest
terms: believe 1,082; messenger 361; revelation 229; forgiveness 224;
worship 175; mercy 156; scripture 140; Moses 136; sin 130; merciful
126; soul 126; resurrection 106; Hereafter 103; hell 97; repentance
81; Pharaoh 74; paradise 72; faith 70; Abraham 69; blessing 64; Satan
64. Full term-by-term census: verify.py output and
PURPLE-SWEEP-REPORT-2026-11-29.md §2.

## Open item 1 — canonical verify Latin screen (tool-set mismatch)

verify.py FAILS its codepoint / retained-Latin screens. The exhaustive
classification (Purple sweep §3, re-checked by the independent checker)
shows every retained-Latin word is a standing transliteration: Allah,
Ar-Rahman, Ar-Rahim, Quran; the muqatta'at letter names (Alif, Lam,
Meem, Ha, Ra, Seen, Ta, Saad, Ya, Ayn, Qaf, Kaf); and Islam at 3:19,
3:85, 5:3, 6:125, 61:7. The independent checker adds a correction the
desk's own classification missed: the master has a SIXTH Islam seat,
39:22, and there the draft prints [GAP: Islam] instead of the retained
word — so Islam is seated two ways in the draft (checker report §5,
item 1: harmonise 39:22 with the five, or GAP all six — a ruling
seat). verify.py's transliteration set names only the
first four, while deskcheck.py's set also passes Alif/Lam/Meem. All
other verify.py checks PASS (seat-set, order, per-surah counts, total
6,236, Dolgan zero, no "redacted", no empties, ratio floor clean).
Whether the letter names and the Islam seats stand as transliterations
or are re-seated is a ruling seat — it is NOT resolved in this pack,
and verify.py has not been edited to make the screen pass.

## Open item 1b — further checker items (report §5, all ruling seats)

- "Not at all" renders Оҥорума (a negative-imperative shape) at 83:7,
  83:14, 83:15, 89:17 — a consistent seat decision, but it changes the
  sentence's mood; 74:32 "Nay!" by contrast is Суох.
- The naturalised Russian-loan class (flagged batch by batch) against
  the spec's "no Russian forms dressed as Sakha" line.
- Mixed quote-mark typography across ~30 verses, including ASCII
  apostrophes and one backtick at 3:193 (cosmetic).
- BUILD-SPEC's "<redacted>" placeholder note: the checker's byte-level
  check finds zero "<" and zero "redacted" in the master file; the six
  named seats read cleanly and are rendered by sense. No build defect;
  the spec note itself wants correcting at the desk.

## Open item 2 — flagged seats carried open, not harmonised

Every flagged seat is disclosed in its batch notes (work/notes-*.md).
Standing examples the checker is asked to rule on, not the desk:
- The spirit seat splits: [GAP: spirit] at 32:9, 40:15, 58:22, 66:12
  against Иччи at 15:29, 38:72, 70:4, 78:38, 97:4.
- Prayer rides the ааттас- form at many seats (flagged in the
  glossary itself); forgiveness never rides it and prints
  [GAP: forgiveness] throughout.
- The Fire rides ordinary Уот at many seats (W1B decision) against
  [GAP: hell] where the master's word is Hell.
- Naturalised Russian-loan seats (кумир, осёл, лаампа, вино, мускус,
  слон, ковёр, атом, харандаас, and food loans) are flagged batch by
  batch.
- Descriptive renderings flagged batch by batch include: the Hour
  (Чаас), the trumpet (Труба), menstruation seats (2:222 GAP against
  65:4 descriptive), the Deafening Noise (80:33), the Shocker and the
  Crusher (Surahs 101/104), sorcery (113:4), the whisperer (114:4–5),
  "Polytheists" (98:1, 98:6), "the Clear Evidence" (Surah 98), the
  Night of Decree (Surah 97).

## Gate state

Merge: DONE (work/build-draft.json, 6,236 verses). Canonical verify:
run — see Open item 1. Independent checker: DONE — PASS WITH ITEMS
(CHECKER-REPORT-INDEPENDENT-2026-11-29.md; census re-verified exactly
by the checker's own machine count, 32-seat fidelity sample clean).
Purple sweep (REPORT only):
PURPLE-SWEEP-REPORT-2026-11-29.md. Landing: NOT DONE — a separate desk
step after all gates pass, by Robert's hand. Nothing has been copied
into ~/workspace/robert-tilford-quran; no git command has been run.

---

## Addendum, 2026-11-29 (landing) — the Islam seat ruled and applied

Open item 1 above stands as written for the pre-landing state. Its
Islam portion is now resolved: on Robert Tilford's ruling of
2026-11-29 (~17:22 CST), adopting the desk recommendation after
the Gemini cross-check, 39:22 was unified with the five standing
seats — "[GAP: Islam]ҥа" → "Islamҥа" — in both
work/build-draft.json and work/batch-W55B.json (batch↔draft
identity re-verified: 0 differing values). "Islam" now stands at
exactly six seats (3:19, 3:85, 5:3, 6:125, 39:22, 61:7) and
[GAP: Islam] at zero. The GAP census accordingly reads 4,796
markers across 2,697 verses in 157 distinct terms. The
possessive seats 9:74 and 49:17 were checked: neither carries
the retained name (9:74 renders the act of submission
descriptively with [GAP: faith]; 49:17 rides бэриммиигитин).
The muqatta'at letter-names and the remaining retained-Latin
class stand as classified in the Purple sweep §3; verify.py's
two Latin screens still fail on that disclosed class, and
verify.py has not been edited. Open items 1b and 2 stand open
exactly as written above; checker §5 items 2–4 are carried on
the pack note as disclosed open seats, and items 5–6 as desk
work owed in the audit queue. The lane landed on the shelf as
translations/sakha/, DRAFT — NOT PUBLISHED.
