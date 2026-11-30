# Independent Checker Report — Sakha / Yakut (sah) Quran lane

**Date:** 2026-11-29 · **Checker:** independent checker (built no batch of this lane) · **Object:** `work/build-draft.json` against `master-verses.json` (Locked English Master), `BUILD-SPEC.md`, `glossary.md`, and the batch notes under `work/notes-*.md` · **Status of the lane:** DRAFT — NOT PUBLISHED

**VERDICT: PASS WITH ITEMS** — the merged draft is structurally exact (6,236 of 6,236 verses, exact master order, no duplicates, no gaps in sequence, zero Dolgan codepoints, zero verses under the token-ratio floor, and no dropped clause, added material, or meaning reversal found in the 32-verse fidelity sample), and it carries items needing a ruling, stated in §5: one inconsistent Islam seat (39:22), one repeated candidate rendering distortion ("Not at all" at four seats), the disclosed Russian naturalised-loan class, the openly unharmonised Spirit seat at 97:4, mixed quote-mark typography, and one spec note that the master file on disk does not bear out.

All counts below are the checker's own machine counts (scripts run from /tmp; nothing in the lane was edited except this report).

---

## 1. Headline census

- **Entries:** build-draft.json holds **6,236** entries; the master holds **6,236**. Raw key occurrences in the file: 6,236; **unique keys 6,236; duplicates 0**.
- **Order:** the draft's key sequence is **exactly the master order** (first key 1:1, last key 114:6). Missing keys: none. Extra keys: none.
- **Contiguity:** every surah runs 1…N with no break, in both master and draft; **per-surah counts match the master for all 114 surahs** (no mismatches).
- **Empty verses:** none. **Placeholder text in the draft:** none (see §5, item 6).
- **Files on disk:** **250 batch files** (`work/batch-*.json`) and **250 notes files** (`work/notes-*.md`) — waves W1–W83 in three sub-batches each (249) plus the final partial wave W84A (1). The 250 batches total exactly 6,236 entries with **zero key overlap**, their union equals the draft's key set, and **every batch value is identical to the merged draft value** (0 differing values) — the merge is faithful to the batches.
- **GAP census:** **4,797 GAP markers** in **2,698 verses**, **158 distinct GAP terms**. Top terms: believe 1,082; messenger 361; revelation 229; forgiveness 224; worship 175; mercy 156; scripture 140; Moses 136; sin 130; merciful 126; soul 126; resurrection 106; Hereafter 103; hell 97; repentance 81; Pharaoh 74; paradise 72; faith 70; Abraham 69; blessing 64; Satan 64; grace 52; charity 47; Israel 43; Noah 43; judgment 40; holy 40; Mary 34; creation 33; Last Day 27. The remaining terms are standing faith vocabulary (covenant, temple, mosque, pilgrimage, fasting, usury, alms, spirit, throne, and the like) and proper names under the name-GAP law (Jesus, Muhammad, Gabriel, Kaabah, Mecca, Medina, Torah, Gospel, Psalms, Sijjeen, Tasneem, Quraish, Abee Lahab, and similar). Malformed GAP markers: **0**. Bracket characters outside GAP markers: **0**.

## 2. Codepoint screen

- **Dolgan Ӈ (U+04C7) / ӈ (U+04C8): zero and zero** across the whole draft.
- **Letters outside the Sakha Cyrillic set** (the ALLOWED set in deskcheck.py), counted outside GAP markers: the only alphabetic characters outside that set are Latin letters, and they occur only inside the retained-Latin words inventoried below. No other stray codepoints were found; the remaining non-letter characters are ordinary punctuation and quotation marks (on their mixture, see §5, item 5). No U+FFFD replacement characters anywhere.
- **Retained-Latin inventory (exhaustive, outside GAP markers):**
  - Standing transliterated names under the spec/glossary policy: **Quran** ×68, **Ar-Rahman** ×20, **Ar-Rahim** ×6, **Allah** ×1 (1:1 only; elsewhere "God" rides the seated Таҥара form, per the glossary).
  - Muqatta'at letter-names: **Alif** ×13, **Lam** ×13, **Meem** ×17, **Ha** ×9, **Ra** ×6, **Seen** ×5, **Ta** ×4, **Saad** ×3, **Ya** ×2, **Ayn** ×2, **Qaf** ×2, **Kaf** ×1. The checker verified every one of these occurrences against its master verse: **each letter-name found in the draft also stands in the corresponding master verse** (zero exceptions) — they occur only at the muqatta'at seats (2:1, 3:1, 7:1, 10:1, 11:1, 12:1, 13:1, 14:1, 15:1, 19:1, 20:1, 26:1, 27:1, 28:1, 29:1, 30:1, 31:1, 32:1, 36:1, 38:1, 40:1–46:1, 42:2, 50:1).
  - **Islam:** the desk's classification is **verified in part and refuted in part**. Retained Latin "Islam" does stand at the five named seats — 3:19, 3:85, 5:3, 6:125, 61:7 — with the word carrying a hyphenated Sakha suffix at two of them (Islam-тан at 3:85, Islam-ы at 5:3). But the master has a **sixth** Islam seat, **39:22**, and there the draft does **not** retain the Latin word: it prints **[GAP: Islam]** (сүрэҕин [GAP: Islam]ҥа аспыт). So the classification "muqatta'at names plus Islam at five seats" is not exhaustive: Islam is rendered two different ways in the same build. See §5, item 1.
  - One further retained-name form sits outside the Latin inventory because it is Cyrillic: **ат-Тарыык** (at-Tariq) at 86:1, a Cyrillic transliteration, flagged in the W80A notes (§4/§5).

## 3. Token-ratio census (draft tokens ÷ master tokens, per verse)

- **Minimum 0.375** (56:4 — a four-word master verse, "When the earth is shaken with a shock," rendered in three Sakha words; the shortfall is the agglutinative grain, not a dropped clause).
- **Median 0.826.**
- **Maximum 2.00** (74:10).
- **Verses under the 0.35 floor: 0.**

## 4. Fidelity sample — 32 required seats read against the master

No dropped clause, no added material, and no meaning reversal was found in any seat below, except the one repeated rendering question at 83:7 (and its sister seats), which is carried to §5 as an item. GAP markers stand where the glossary holds a term open; they are counted as held seats, not as dropped clauses.

- **80:18** — "From what did He create him?" rendered in full (Кини кинини туохтан айбытай?). Clean.
- **81:14** — "Each soul will know what it has readied" — full, with [GAP: soul] held. Clean.
- **82:19** — both clauses present: no soul availing another ([GAP: soul] ×2) and the decision on that Day being God's. Clean.
- **83:7** — "The record of the wicked is in Sijjeen" is present in full ([GAP: Sijjeen] held as a proper name), **but** the opening "Not at all" is rendered **Оҥорума**, which reads as a negative imperative ("do not do it") rather than a negation. See §5, item 2.
- **83:27** — "Its mixture is of Tasneem" — full, [GAP: Tasneem] held. Clean.
- **85:10** — all four elements present: tempting the believing men and women, then not repenting ([GAP: repentance]), the punishment of Hell ([GAP: hell]), and the punishment of Burning. "Tempt" rides боруобалаабыт ("tested/tried") — a defensible seat, noted, not a defect. Clean.
- **86:1** — "By the sky and at-Tariq" — both oath objects present; the oath verb ("I swear") is made explicit, which is the ordinary Sakha oath frame, not added material. at-Tariq rides the Cyrillic transliteration ат-Тарыык, flagged in the W80A notes. Clean with that flag.
- **89:23** — both clauses present: Hell brought forward that Day ([GAP: hell]), and man remembering with remembrance not availing him. Clean.
- **94:5 and 94:6** — the master repeats the verse verbatim; the draft repeats its rendering verbatim (Ыараханныын тэҥҥэ чэпчэки баар). Clean.
- **96:1** — "Read: In the Name of your Lord who created" — full. Clean.
- **97:4** — angels and the Spirit descending by their Lord's leave with every command ([GAP: commandment]) — full. The Spirit rides Иччи here; the notes themselves carry this seat open against [GAP: spirit] elsewhere (§5, item 4). No clause dropped.
- **98:5** — all five elements present: worship God ([GAP: worship]), devotion of faith to Him alone ([GAP: faith]), regular prayer (ааттаһыы, the flagged ааттас- seat), alms ([GAP: alms]), and "that is the upright religion." Clean.
- **100:9** — both clauses present (not knowing; the graves' contents scattered). Clean.
- **109:1–6 (all six)** — the full disavowal series is present verse by verse, with the worship alternation carried by [GAP: worship] at 109:2–3 and the serve alternation by тутар/туппаппын at 109:4–5, closing "You have your way, and I have my way" in full at 109:6. No collapse of the repeated verses into one another. Clean.
- **112:1–4 (all four)** — "He is God, the One"; "God, the Absolute" (Бүтүн); "He begets not, nor was He begotten"; "nothing comparable to Him" — all four present, no clause dropped, no addition. Clean.
- **114:6** — "From among jinn and among people" — full, [GAP: jinn] held. Clean.
- **2:282** — the long debt verse: the checker mapped it clause by clause (incurring debt for a term; writing it down; the scribe writing fairly and not refusing; the debtor dictating and fearing God; the deficient/weak/unable debtor's guardian dictating honestly; two men as witnesses, else one man and two women; the reminder clause; witnesses not refusing; writing small and large with the repayment time; equity/evidence/doubt; the spot-transaction exception; witnesses at contracts; no harm to scribe or witness; corruption warning; fear God; God teaches; God aware of everything). **Every clause of the master is present, in order.** Clean.
- **55:13** — "So which of your Lord's marvels will you deny?" — full (дьиктилэр, "marvels/wonders"). Clean.
- **73:20** — the long night-vigil verse mapped clause by clause (two-thirds/half/one-third of the night; God designing night and day; pardon, riding [GAP: forgiveness]; reading of the Quran what is possible — Quran retained in Latin here; the ill, the travellers seeking God's bounty, and those fighting in God's cause; prayer, regular charity [GAP: charity], the generous loan to God; good advanced found with God better and rewarded; seeking forgiveness, God Forgiving and Merciful, both held as GAP seats). **Every clause present.** Clean.
- **74:31** — the wardens-of-the-Fire verse mapped clause by clause (angels only as wardens; their number a stumbling block for disbelievers; certainty for those given the Scripture [GAP: scripture]; increase of faith [GAP: faith]; no doubt; the sick-hearted and unbelievers asking what God intended by the parable; God leading astray and guiding whom He wills; none knowing the soldiers of your Lord but He; a reminder for mortals). **Every clause present.** Clean.

## 5. Items needing a ruling

1. **Islam seated two ways.** Retained Latin at 3:19, 3:85, 5:3, 6:125, 61:7, but [GAP: Islam] at 39:22 — the sixth master seat, which the desk's five-seat classification missed. One treatment should be ruled for all six seats.
2. **"Not at all" rendered Оҥорума at four seats** — 83:7, 83:14, 83:15, 89:17. The form reads as a negative imperative ("do not do it"), where the master asserts a negation; by contrast "Nay!" at 74:32 is rendered Суох ("No!"). The rendering is consistent across the four seats, so it is a seat decision, not a slip — but it changes the mood of the sentence and wants a ruling or a native-speaker check before the lane is treated as settled.
3. **The Russian naturalised-loan class in waves 78–84** (inventoried in §6) sits against the spec's line "no Russian forms dressed as Sakha." Every instance is disclosed in its batch notes with the crews' stated ground (naturalised loans, with earlier-build precedents). The class stands or falls by a ruling; the checker records that it is disclosed, not hidden.
4. **The Spirit seat at 97:4** rides Иччи, while other seats print [GAP: spirit] (the W82C notes name 58:22 and 66:12). The notes carry this "open, not harmonised" — it remains open and wants a ruling.
5. **Quote-mark typography is mixed** across roughly thirty verses: the house « » frame alongside ‘ ’, “ ”, „ “, ASCII apostrophes (5:110, 5:111, 5:112, 5:116, 6:71), and one backtick at 3:193. Cosmetic only; a normalisation pass would settle it.
6. **The spec's master-defect note does not match the file on disk.** BUILD-SPEC.md states the Locked Master carries inherited "<redacted>" placeholders (naming 11:2, 12:96, 33:45, 35:24, 39:7, 48:8). Byte-level check: master-verses.json contains **zero** "<" characters and **zero** occurrences of "redacted"; all six named seats read cleanly (e.g. 11:2 "a bearer of good news"), and the draft renders all six by sense with no placeholder printed. There is no build defect here; the spec note itself wants correcting so a later reader does not hunt for placeholders that are not in the file.

## 6. Flagged-seat audit — waves 78–84 (notes-W78A.md … notes-W84A.md)

Every flagged seat found in these notes **is disclosed in its own batch notes** — the flags below are taken from the notes themselves, and the checker spot-verified fifteen of them against the draft text (all present as described; финик stands at 80:29 within the flagged 80:28–31 range, and the pen at 96:4 prints in its Sakha form харандааһынан). No flagged seat in waves 78–84 was found in the draft text without a corresponding note disclosure among the seats the checker sampled.

- **W78A (80:18–42):** sperm drop at 80:19 rides утах уутун таммаҕа (75:37 precedent); Russian-loan food seats винограды, олива, финик, фрукталары at 80:28–31; the Deafening Noise at 80:33 rendered descriptively (Иитиир Саҥа). Disclosed.
- **W78B (81:1–25):** the "when" series 81:1–13 in one repeated frame; galaxies at 81:15 as галактикаларынан (loan); the Unseen at 81:24 descriptive (Көрүллүбэт); devil at 81:25 rides абаасы per glossary. Disclosed.
- **W78C (81:26–83:2):** "religion" seated to [GAP: faith] at 82:9; "Day of Justice" seated to [GAP: judgment] at 82:15, 82:17, 82:18. Disclosed.
- **W79A (83:3–27):** four NEW GAP terms — [GAP: Sijjeen] (83:7–8), [GAP: Elliyyeen] (83:18), [GAP: Elliyyoon] (83:19), [GAP: Tasneem] (83:27) — with the note that the master itself spells the place two ways and both spellings are carried as printed; вино and мускус loans at 83:25–26; "numerical book" at 83:9/83:20 as нүөмэрдээх кинигэ (loan stem). Disclosed.
- **W79B (83:28–84:16):** grain incident disclosed — the first W79B/W79C draft overran the 25-verse grain (34/17) and was machine re-sliced to the exact grain before counting. The checker's own census confirms the outcome: 250 batches, 6,236 entries, zero overlap, zero loss. Disclosed, and independently confirmed.
- **W79C (84:17–85:16):** "Gardens" at 85:11 rides Саадтар; the Fire at 84:12 rides Умайар Уот. Disclosed.
- **W80A (85:17–87:2):** 85:17 carried in by the machine re-slice; легионнар loan; at-Tariq at 86:1–2 as Cyrillic ат-Тарыык (transliteration class); "Preserved Tablet" at 85:22 descriptive (Харыстаныллыбыт Таас). Disclosed.
- **W80B (87:3–88:8):** prayer at 87:15 rides the ааттас- seat (glossary flag: the same form is also glossed "forgiveness," and forgiveness never rides it — the checker's sample confirms forgiveness stands as [GAP: forgiveness] wherever it occurs). Disclosed.
- **W80C (88:9–89:7):** ковёрдар loan at 88:16; camels at 88:17 ride тэмээктэр. Disclosed.
- **W81A (89:8–90:2):** "Erum of the pillars" (89:7) and "Pharaoh of the Stakes" (89:10) both render баҕана descriptively. Disclosed.
- **W81B (90:3–91:7):** at 90:17 the mercy-family concept ("advise one another to kindness") is rendered descriptively (аһынарга сүбэлиир) rather than by a GAP marker inside the verb phrase; mercy as a noun remains GAP. Disclosed — and related to §5, item 4's family of open mercy/spirit seats.
- **W81C (91:8–92:17):** the she-camel at 91:13 rendered дьахтар тэмээк descriptively. Disclosed.
- **W82A (92:18–95:2):** фига and олива loans at 95:1; 94:5 = 94:6 refrain repeated verbatim (confirmed in §4). Disclosed.
- **W82B (95:3–96:19):** the pen at 96:4 rides харандаас (loan, 68:1 precedent); prayer at 96:10 and 96:19 rides ааттас- seats; kneeling at 96:19 as сүгүрүй. Disclosed.
- **W82C (97:1–100:4):** the Spirit at 97:4 rides Иччи, carried open against [GAP: spirit] at 58:22/66:12 (§5, item 4); "Polytheists" at 98:1/98:6 descriptive (Элбэх Таҥаралаахтар); "the Clear Evidence" descriptive (Арыллыбыт Билиэ); атом loan at 99:7–8; the Night of Decree descriptive (Быһаарыы Түүн). Disclosed.
- **W83A (100:5–102:7):** the Shocker (101:1–3) and the Crusher (104:4–5, in W83B) descriptive (Улахан Саҥа / Самнааччы); the Abyss at 101:9 as Хаар descriptively; the batch's genuine low GAP census (1) disclosed as not padded. Disclosed.
- **W83B (102:8–107:3):** NEW GAP term [GAP: Quraish] (106:1); Слон loan at 105:1; prayer at 107:4–5 rides ааттас- seats. Disclosed.
- **W83C (107:4–112:4):** NEW GAP term [GAP: Abee Lahab] (111:1), spelled as the master prints it; sacrifice at 108:2 as сиэртибэ (loan). Disclosed.
- **W84A (113:1–114:6):** sorcery at 113:4 descriptive (албын оҥорооччулар); the whisperer at 114:4–5 descriptive (кистэнэн саҥарааччы); Хаан loan seat for "King" at 114:2. Disclosed.

---

*Checker method note: all counts, screens, and ratios in §§1–3 are the checker's own machine counts over the files on disk. The fidelity judgments in §4 are the checker's readings of the named seats against the master. Nothing in the lane was edited, copied, landed, or published by the checker; the only file written is this report. DRAFT — NOT PUBLISHED.*
