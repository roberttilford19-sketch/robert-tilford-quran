# Independent check — Tuvan lane — 2026-11-29 — DRAFT — NOT PUBLISHED

Checker: independent checker (did not build any part of this draft).
Scope: `work/build-draft.json` (6,236 verses claimed) against
`master-verses.json` (Locked English Master extract), `BUILD-SPEC.md`,
`glossary.md`, `ATTESTATION-AUDIT-2026-11-28.md`, and the tail of
`TUVAN-BUILD-LOG-2026-11-28.md`. REPORT ONLY — nothing in the draft,
any batch file, or the glossary was edited by this check.

One record note before the checks: the build log's last entry (Waves
67–77) records the draft at 5,744 verses, contiguous through 79:17,
with 492 verses remaining. The draft file itself now verifies complete
at 6,236 keys by the machine count in Check 1 below, so the completion
waves (78–84 in the log's own plan) stand in the file but are not
recorded in the log tail. That is a gap in the log, not in the draft.

## Check 1 — Key completeness — PASS

Machine count, this check: master flattened key set = 6,236 keys;
build-draft key set = 6,236 keys; keys missing from the draft = 0;
keys extra in the draft = 0; per-surah verse counts match the master
for all 114 surahs with zero mismatches; empty or whitespace-only
verses = 0. The draft is key-complete against the master.

## Check 2 — Codepoint screen — PASS

Whole-draft character census, this check: Ӧ (U+04E6) = 0, ӧ (U+04E7)
= 0, ѳ (U+0473, the old-orthography letter in the corpus's мѳргүл
layer) = 0. The forbidden codepoints stand at zero across all 6,236
verses, as the glossary and the attestation audit require.

## Check 3 — Retained-English screen — PASS

Every `[GAP: ...]` marker was stripped mechanically and the remainder
searched for Latin letters: verses containing any Latin word outside a
GAP marker = 0. Retained English outside GAP markers stands at zero.
(The only Latin characters anywhere in the file are inside the 467 GAP
markers themselves — bracket and letter counts reconcile exactly.)

## Check 4 — GAP census — PASS

Counted by this check, whole draft: **467 GAP markers in 416 verses,
45 distinct GAP terms.** The desk's last recorded census (after Wave
77) was 457 markers in 406 verses, 44 terms; the completion waves
added 10 markers, 10 verses and 1 term, which is a consistent
progression, not a discrepancy.

Largest seats: servant ×146, resurrection ×79, idol worshipers ×39,
jinn ×32, unseen ×20, Torah ×18, alms ×17, fasting ×15, pilgrimage
×14, chapter ×10, dowry ×8, the Criterion ×7, plague ×7, usury ×5,
Psalms ×5, the Patriarchs ×4, manna ×3, Sabeans ×3, Umrah ×3, martyrs
×3, superstition ×2, evil powers ×2, pen ×2, tufted ×2, and 21 terms
at ×1 (engagement, dew, gentiles, Zoroastrians, the Trust, blades,
prophethood, monasticism, menopause, Refined, organs, Noon, afflicted,
scum, Ways of Ascent, scalps, sparks, the Absolute, Zanjabeel,
Salsabeel, Tasneem).

The three named proper-name GAPs stand held open, exactly as required,
quoted from the draft itself:

- 76:17 — «Аңаа оларга, амданы [GAP: Zanjabeel] болган, аякты
  ижиртир.» (master: "They will be served therein with a cup whose
  flavor is Zanjabeel.")
- 76:18 — «Аңаа [GAP: Salsabeel] деп адаан булак бар.» (master: "A
  spring therein named Salsabeel.")
- 83:27 — «Ооң холуксаазы — [GAP: Tasneem].» (master: "Its mixture is
  of Tasneem.")

None of the three is transliterated anywhere in the draft.

## Check 5 — Fidelity sample — PASS WITH ITEMS

Sample: 86 verses read-compared clause by clause against the master —
all of Surahs 108 (3), 109 (6), 110 (3) and 111 (5); Surah 1 complete
(7); 2:2, 2:255, 2:282 (the longest verse in the book), 2:286; 3:26;
4:16; 5:3; 7:54; 12:4; 18:29; 24:35; 36:58; 49:13; 57:3; 67:1–2;
78:1–5; 93:1–11 complete; 99:1–8 complete; 103:1–3 complete;
105:1–5 complete; 106:1–4 complete; 107:1–7 complete; 77:2; 100:2;
and Surah 55 refrain verses under Check 6.

Headline finding, with its evidence in the same breath: **no dropped
clause, no concept-token collapse, and no meaning reversal was found
in any of the 86 sampled verses.** The longest and most clause-dense
verses (2:282, 2:255, 2:286, 5:3, 7:54, 24:35) carry every clause of
the master, in order. The worship/serve distinction in Surah 109 is
preserved by two different Tuvan verbs (мөргү- / бараан бол-). Minor
items only:

1. **Systematic oath-frame expansion (minor, uniform).** Where the
   master is a bare oath fragment, the draft supplies a full oath
   clause with a first-person swearer not present in the master text.
   77:2 — master: "Storming turbulently." Draft: «Шуурганныг болуп
   турарлар-биле даңгыраглаар мен.» ("I swear by those storming
   turbulently."). The same frame stands at 93:1, 100:2, 103:1 and
   throughout the oath openings. It does not change what the fragment
   denotes, but it adds a speaker the master does not name; the lane
   should note it as a settled convention or revisit it — checker's
   flag, not a defect verdict.
2. **108:3 — softening of "hates" (minor).** Master: "He who hates
   you is the loser." Draft: «Сеңээ көөр хөңнү чок кижи —
   аштырыкчы-дыр.» — "the person whose heart does not look [toward]
   you is the loser." The hatred is rendered as an averted heart
   rather than by a direct hostility lexeme; the loser clause is
   carried exactly.
3. **2:255 — slumber/sleep pair approximated (minor).** Master:
   "Neither slumber overtakes Him, nor sleep." Draft: «Ону бичии
   уйгу-даа, уйгу-даа тутпас.» — "neither a little sleep nor sleep
   seizes Him." The two-term distinction survives as small-sleep /
   sleep rather than as two distinct lexemes. Every other clause of
   2:255 is carried in full.
4. **49:13 — closing epithet pair flattened (minor).** Master: "God
   is All-Knowing, Well-Experienced." Draft: «Бурган — бүгүнү
   Биликчи, бүгү чүүлдү билир-дир.» — both epithets are rendered as
   knowing-phrases, so the "Well-Experienced" nuance is absorbed into
   the knowing seat. The rest of the verse is exact.

## Check 6 — Consistency items on the record — PASS WITH ITEMS

The state of each recorded item was verified in the current draft;
the items stand exactly as the build log left them, which means the
unifications the log assigned are still outstanding — they are build
work owed, and this check edits nothing.

**Surah 55 refrain — 3 distinct forms stand across the 31 refrain
verses** (master, identical at every occurrence: "So which of your
Lord's marvels will you deny?"):

- **Form A** (W67A seat; ачы-буяннар "mercies/favours" + ойталаар
  "deny/reject") — 7 verses: 55:13, 16, 18, 21, 23, 25, 28.
  «Ынчангаш силер Дээрги-Чаяакчыңарның ачы-буяннарының кайызын
  ойталаар силер?»
- **Form B** (W67B seat; кайгамчык чүүлдер "marvellous things" +
  хүлээп албас "will not accept") — 12 verses: 55:30, 32, 34, 36, 38,
  40, 42, 45, 47, 49, 51, 53.
  «Силер Дээрги-Чаяакчыңарның кайы кайгамчык чүүлдерин хүлээп албас
  силер?»
- **Form C** (W67C seat; кайызын … бе? question form) — 12 verses:
  55:55, 57, 59, 61, 63, 65, 67, 69, 71, 73, 75, 77.
  «Ынчангаш Дээрги-Чаяакчыңарның кайгамчык чүүлдериниң кайызын силер
  хүлээп албас силер бе?»

All three forms are faithful renderings of the same master line; the
defect is inconsistency, not mistranslation — one refrain carried
three ways in one surah. Unification to a single form across all 31
verses is still owed before this draft can be called finished.

**Бижилге (CANDIDATE scripture seat):** used in **116 verses** across
the book (from 2:44 through 98:6, including the plural instances the
log flagged at 53:36 and 54:43). The glossary seats Бижилге as
CANDIDATE — single attestation (Luke 4:21 running text), "flag every
use," fallback ном. The draft has in practice run the whole book on
the CANDIDATE seat; the seat has not been ruled. State reported, not
changed.

**Сириус (CANDIDATE, 53:49):** stands transliterated, one use only —
53:49: «Болгаш Ол — Сириустуң Дээрги-Чаяакчызы-дыр.» (master: "And
that it is He who is the Lord of Sirius."). No other verse uses it.

**Сакар (CANDIDATE, 54:48):** stands transliterated in 4 verses —
54:48 («…Отче сөөртүп барар: "Сакарның дээрииин амзаңар!"», master:
"Taste the touch of Saqar"), and also 74:26, 74:27, 74:42. The log
recorded only the 54:48 instance; the three Surah 74 uses ride the
same CANDIDATE and are reported here so the record is complete.

## Check 7 — Token-ratio screen — PASS WITH ITEMS

Token ratio (draft tokens ÷ master tokens, whitespace count) computed
for all 6,236 verses: median 0.871, mean 0.887 — centred inside the
spec's healthy agglutinative band of 0.4–1.1.

- **Below 0.4 (compression / collapse risk): 0 verses.** The dangerous
  direction is empty — no verse is collapsed against its master.
- **Above 1.1: 533 verses (8.5%).** Characterisation, counted: 355 of
  the 533 sit on masters of 10 tokens or fewer, 136 on masters of
  11–20 tokens, and only 42 on masters over 20 tokens, where the
  excess is mild (the highest in that group is 4:16 at 1.32, read in
  the Check 5 sample and clause-complete). Every extreme ratio sits
  on a very short master: the maximum in the book is 100:2 at 3.00
  (master 2 tokens, draft 6), then 77:2 and 77:4 at 2.50 (2-token
  masters), 100:3 at 2.33, 70:18 at 2.25; only 9 verses in the whole
  book reach 2.00 or above, all on masters of 5 tokens or fewer.
  These are the oath openings and short verses of the late surahs,
  where the supplied oath frame (Check 5, item 1) and ordinary
  agglutinative unpacking expand a 2–5-word fragment into a full
  clause. Expansion on short verses is the expected pattern the spec
  anticipates; no long verse is bloated and no verse anywhere is
  compressed.

## Summary of verdicts

1. Key completeness — **PASS** (6,236 = 6,236; per-surah exact; no
   empty verses).
2. Codepoint screen — **PASS** (Ӧ/ӧ/ѳ zero).
3. Retained English — **PASS** (zero outside GAP markers).
4. GAP census — **PASS** (467 markers, 416 verses, 45 terms;
   Zanjabeel, Salsabeel, Tasneem held open).
5. Fidelity sample (86 verses) — **PASS WITH ITEMS** (no dropped
   clause or collapse; four minor items, oath-frame expansion chief
   among them).
6. Consistency items — **PASS WITH ITEMS** (state verified as
   recorded; Surah 55 refrain stands in 3 forms across 31 verses and
   unification is still owed; Бижилге CANDIDATE runs in 116 verses
   unruled; Сириус 1 use; Сакар 4 uses).
7. Token-ratio screen — **PASS WITH ITEMS** (0 verses below 0.4; 533
   above 1.1, characterised as short-verse and oath-formula expansion;
   median 0.871).

Overall: the draft is mechanically complete and clean, and the
sampled translation is faithful. The one load-bearing open item is
the Surah 55 refrain unification; the CANDIDATE seats (Бижилге,
Сириус, Сакар) and the oath-frame convention await the desk's ruling.
DRAFT — NOT PUBLISHED.
