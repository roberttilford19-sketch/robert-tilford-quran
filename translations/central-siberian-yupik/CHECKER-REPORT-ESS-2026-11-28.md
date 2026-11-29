# Independent Checker Report — Central Siberian Yupik (ess) Quran
Date: 2026-11-28 — Checker: independent agent; built none of this text.
Lane: ~/workspace/ayah-central-siberian-yupik/ — DRAFT — NOT PUBLISHED
Master: master-verses.json (Locked English Master extraction)
Method: all figures below are from the checker's own scripts run against
verses-store.json, master-verses.json, quran-ess.json, quran-ess.txt and
the sources in sources/ on 2026-11-28. The desk's verify.py output was
used only as a candidate generator and was re-derived independently.

## Verdict summary
- Gate 1 CANONICAL: **PASS**
- Gate 2 FIDELITY: **PASS** (compressions noted; no dropped clause found)
- Gate 3 TOKEN ADJUDICATION: **FAIL** (12 named seats, surgical remediation)
- Gate 4 GAP CENSUS & CONSISTENCY: **PASS** for a DRAFT — NOT PUBLISHED landing
- Gate 5 FENCES: **PASS** (no esu/ynk/ale borrowing detected; one attestation
  failure carried under Gate 3)
- **OVERALL: DO NOT LAND** — until the Gate 3 remediation seats listed at
  the end are fixed and re-checked. Every other gate passes; the fix is
  12 seats out of 6,236.

---

## Gate 1 — CANONICAL: PASS

Checker's own seat-set comparison (store flattened vs Master flattened):

- Store seats: 6,236. Master seats: 6,236. Missing: 0. Extra: 0.
- Per-surah grid: no mismatches in any of the 114 surahs.
- Empty verses: none.
- The word "redacted" (any case): nowhere in the store.
- Built outputs agree with the store: quran-ess.json flattened differs
  from verses-store.json at 0 of 6,236 seats; quran-ess.txt carries the
  same texts.
- Seat 1:1 exact as seated by the pilot and specified in BUILD-SPEC §7:
  "Ataneghpagem atgha: Ataneghpak aqniimatuq, nangllegtuq."

The seven placeholder seats — Master text and store rendering read side
by side by the checker; in every case the surrounding sense is rendered
and "redacted" is never printed:

- 11:2 — warner + bearer of good news both carried ("aaptaqistaqunga,
  quyastaq tagiteqallu"). PASS.
- 12:96 — bearer of good news, laid over face, sight regained, closing
  question all carried. PASS.
- 17:105 — truth sent down / descended, bearer of good news and warner
  carried (this is the seventh placeholder seat beyond the Friulian
  census of six; correctly flagged in the build log). PASS.
- 33:45 — witness, bearer of good news, warner all carried. PASS.
- 35:24 — same triad carried, plus the no-community-without-a-warner
  clause. PASS.
- 39:7 — the placeholder sits inside "No bearer of burden…"; the verse
  is rendered whole around two honest GAPs (⟦GAP: independent⟧,
  ⟦GAP: burden⟧ ×2). Surrounding sense carried. PASS.
- 48:8 — witness / bearer / warner triad carried. PASS.

The three truncated-end seats:

- 28:30 — call from the right side of the valley at the Blessed Spot
  from the bush rendered with ⟦GAP: valley⟧ and ⟦GAP: bush⟧ held open;
  the Master's own sentence is unclosed and the rendering matches its
  extent. PASS.
- 28:31 — staff cast down, wiggling/possessed, flight, recall and
  safety all carried; ⟦GAP: staff⟧, ⟦GAP: possessed⟧ held open. PASS.
- 39:67 — esteem clause, earth in His grip, heavens folded, closing
  transcendence clause all carried around ⟦GAP: grip⟧,
  ⟦GAP: Day of Resurrection⟧, ⟦GAP: folded⟧. The Master's truncated
  "in His righ" is rendered as evident sense (talighaanun, His hand).
  PASS.

## Gate 2 — FIDELITY: PASS

Fresh sample drawn by the checker (not the desk's spot-check seats):
the longest Master verses (2:282 [230 words], 2:102, 4:12, 73:20,
5:110 and 6:59 [the two Repair-P5 seats]), a seeded random spread
(seed 42, Master ≥30 words: 40:43, 3:195, 2:125, 66:6, 7:176, 7:44,
6:124, 4:100, 65:1, 3:161, 46:15, 66:3), and the lowest length-ratio
verses in the book (36:43, 47:37, 16:56, 69:25, 2:6, and the ratio
floor list down to 0.14). 27 verses read clause by clause against the
Master.

Findings:

- No dropped clause was found in any of the 27 sampled verses.
  2:282 (the 230-word debt verse) is clause-complete in the Master's
  order, including the scribe-refusal, guardian-dictation,
  one-man-two-women witness, reminder, spot-transaction exception and
  closing fear-God sequence. 5:110 as repaired carries all 11 Master
  clauses in order, "by My leave" four times, the clay-bird sequence
  uncompressed, the crib seat seated on attested aghsugutaq. 6:59 as
  repaired carries all 6 clauses with the clear-record tail distinct.
- The lowest-ratio verses are legitimate polysynthetic compression,
  not omission: e.g. 36:43 (20 Master words → 4 Yupik words) carries
  will / drown / no screaming heard / not saved, all four elements;
  15:93 and 69:39 are single inflected words carrying their whole
  short verses. The checker's own median Yupik/English token ratio
  is 0.50, above the NT-control calibration median of 0.273 recorded
  in the build log.
- Compressions recorded (form compressed, content present — checker
  notes, not findings): 47:37 "tightfisted" rendered as not-giving;
  46:15 the thirty-months / forty-years numeral material is present
  in compressed numeral form and is the sample's least transparent
  seat; 3:195 the emigrated/expelled order is slightly rearranged;
  73:20 "fighting" is held as ⟦GAP: fighting⟧ inside an otherwise
  complete verse (see Gate 4 note on verb-shaped GAPs).
- Surah 55 refrain, checked by the checker at the 31 true refrain
  seats (Master text identical): one identical Yupik form at 31/31
  seats. The crew's uniformity claim is verified; the desk's own
  earlier check of this claim was mis-run (it counted non-refrain
  odd seats) and the build log already corrects that in the same
  breath — the checker's count settles it: uniform.

## Gate 3 — TOKEN ADJUDICATION: FAIL

Checker's own screen: store tokenised with GAP markers removed —
17,932 distinct tokens, 59,627 tokens total. Traced against
form-inventory.json (44,393 forms) + corpus-freq.json (31,884 types) +
the Yupik values of index-en-ess.json (8,197 entries): 17,121 distinct
tokens untraced by exact match. That headline number is expected in a
polysynthetic language (inflected surface forms are not dictionary
forms) and is not itself a finding. The adjudication band:

(a) All 201 distinct untraced tokens occurring ≥20 times. Every one
decomposes transparently into an attested base + attested postbases /
case / inflection: the Ataneghpak paradigm (ataneghpagem ×1,064,
ataneghpak ×854, ataneghpagmun, ataneghpagmeng, ataneghpet …),
elngaat pronoun paradigm, itkaq (be), ugpeq- paradigm
(ugpeqalghiit ×242, ugpeghmangilnguut ×170 …), seghlegh-, piniq,
yuk, akuziq, liisimaq-, alquu-, ipapigh- (index: ipapik "truth",
ipapestaaq "truthfully" — attested), tuunaq-, yughagh-, tughneghaq
paradigm, piitesighaghviit (index: "garden: piitesighaghvik" —
attested base, disclosed descriptive use for Paradise). Spot-verified
against the dictionary OCR text: stem prefixes present throughout.
No invented stem and no foreign stem occurs in the ≥20 band. The one
proper name there, quran ×25, is a Master proper name and permitted.
BAND VERDICT: PASS.

(b) Seeded random sample (seed 20261128) of 30 untraced tokens
occurring 2–19 times and 20 singleton untraced tokens: all 50
decompose the same way (e.g. seghleghmangilngughmunllu,
mayughsaghqaaqput, naaghsanghitellghaqllu — negative / future /
participial stacks on attested bases seghlegh-, mayugh-, naagh-).
No invented or foreign stem found. BAND VERDICT: PASS.

(c) Retained-English adjudication — FAIL. BUILD-SPEC gate 5 is
binding: no English word may stand in a verse except Master proper
names and GAP markers. The checker's hyphen-stem and bare-token
screens (English-master vocabulary cross-match) confirm the desk's
four candidates and rule on each:

- **mustard — FAIL.** 21:47: "Mustard-meng uquneghaqaqanllu" — the
  English noun seated as a Yupik stem. No mustard form exists in the
  index. Must be ⟦GAP: mustard-seed⟧ or an attested form.
- **ants — FAIL.** 27:18: "Ants-em ⟦GAP: valley⟧-nun" — English
  plural seated as a stem (the individual ant in the same verse is
  rendered yuk, which only sharpens the inconsistency). No ant form
  in the index. Must be GAP or attested.
- **hoopoe — FAIL.** 27:20: bare English "hoopoe" standing in the
  sentence. Must be GAP or attested.
- **taste — FAIL.** The English verb "taste" is seated as a Yupik
  verb stem at five seats: 6:141 (taste-nguluteng), 38:8
  (taste-llu), 38:57 (taste-qsi), 39:24 (taste-qsi), 39:26
  (taste-esqelluki). This is an undisclosed English borrowing used
  as attestation — the exact failure gate 5 exists to catch. Other
  chunks render the same notion honestly (⟦GAP: taste⟧ at 78:24;
  periphrasis in P11/P12 notes). Must be GAP or a verified attested
  form (the index offers naasiigh- in a taste context — verification
  is the remediation crew's work, not assumed here).
- **pen — PASS with inconsistency note.** 68:1 holds ⟦GAP: pen⟧ and
  31:27 renders pens descriptively, yet "pen" IS attested
  (index: "pen: igaasiq") and 96:4 seats it correctly
  (igaasiqmeng). Over-GAPping an attested word is honest, not a
  breach; the remaining "pen" hits in the store (11:91, 28:31,
  41:34) are the Yupik possessive suffix -pen, not English. Ruled:
  not a retained-English finding; a consistency note for remediation.
- Other hyphen-stem hits are Master proper names with Yupik case
  suffixes (Moses-, Pharaoh-, Abraham-, Torah-, Gospel-, Quran-,
  Sheba-, at-Tariq …), which gate 5 permits. "Arabic" at 41:3 and
  "Arab" at 41:44 ride as language/ethnic names attached to the
  proper name Quran; ruled proper-name class, disclosed here.

(d) anerner- — FAIL (attestation). The stem anerner- (spirit/breath)
is seated at 4 seats: 32:9, 38:72, 42:52, 70:4. The checker searched
every lane source: dictionary OCR texts (all four parts), the
English–Yupik index, corpus-freq.json, form-inventory.json and the
digital corpus files — "anerne" occurs in none of them. The batch
notes (P23, P28) flag it as a "descriptive" rendering, but BUILD-SPEC
gate 3 permits descriptive renderings only when built from attested
bases; no attested base is cited and none was found. As seated it is
an unattested lexeme presented inside translation text. Remediation:
either cite a verifiable ess attestation for the base, or replace
with ⟦GAP: Spirit⟧ as P27 already does at 58:22 / 66:12.

Gate 3 therefore FAILS on 12 seats: 21:47, 27:18, 27:20 (English
nouns), 6:141, 38:8, 38:57, 39:24, 39:26 (English verb stem),
32:9, 38:72, 42:52, 70:4 (unattested anerner-).

## Gate 4 — GAP CENSUS & CONSISTENCY: PASS (for DRAFT — NOT PUBLISHED)

Checker's own census (regex over the store): **1,991 of 6,236 seats
carry GAP markers; 2,903 markers total; 1,075 distinct GAP terms.**
This matches the desk's disclosed count exactly (1,991 / 2,903).
Top terms: soul 125, Hell 95, Hereafter 90, resurrection 75, Day 66,
religion 55, Paradise 52, Day of Judgment 39, Hour 33, jinn 31,
Quran 30.

- GAPs are confined to concept terms. The checker's function-word
  screen over all 1,075 GAP terms found zero English function words
  (no whoever / except / thus / unless / pronouns / auxiliaries —
  the Batch B failure mode is absent). A small tail of verb- and
  participle-shaped concept GAPs exists (fighting ×3, healing ×3,
  possessed ×3, detailed, independent, covers, folded, grip — single
  digits each, all content notions inside otherwise inflected
  sentences); recorded as a note, not a breach of the concept-only
  rule in substance. Grammar is never GAPped: case, person, mood and
  subordination are carried by Yupik inflection throughout the
  Gate 2 sample.
- The disclosed inconsistencies, ruled one by one:
  - **Paradise**: ⟦GAP: Paradise⟧ at 52 seats vs piitesighaghvi-
    descriptive at 85 seats (88 markers). glossary.md itself seats
    the term as "descriptive (FLAGGED) or GAP per seat", and the
    base is attested (index: garden). Per-seat variation is within
    the lane law as written and is disclosed in the build log
    (P24 all-GAP vs P29/P30 descriptive). Ruled: inconsistency
    disclosed and lawful; a consistency pass is desirable but is
    not a landing blocker for a draft.
  - **Spirit**: ⟦GAP: Spirit⟧ ×14 markers (P27: 58:22, 66:12) vs
    anerner- descriptive (P23 42:52; P28 70:4; also 32:9, 38:72).
    The inconsistency itself is disclosed in notes P23/P27/P28 and
    was carried to the checker. The GAP side is lawful; the
    anerner- side fails on attestation — that failure is ruled
    under Gate 3, not here.
  - **Soul**: ⟦GAP: soul⟧ at 118 seats / 125 markers vs yuk
    descriptive in soul contexts. The audit holds soul open as "no
    single lexeme; descriptive renderings permitted where built
    transparently and flagged". yuk is the attested generic "person"
    base; its descriptive use is disclosed. Ruled: lawful per-seat
    variation, disclosed.
  - **72:18**: "places of worship" rendered yughaghviit vs the
    standing mosque GAP (19 markers incl. ⟦GAP: mosque⟧ ×7). Ruled
    ACCEPTABLE and arguably the more faithful choice: the Master
    text at 72:18 says "places of worship", not "mosques";
    yughagh- is attested (pray/worship) and -vik is the attested
    place postbase, and the rendering is disclosed in the P28
    notes. The same descriptive form appears at 9:17–9:18 in mosque
    contexts — noted as the same disclosed pattern.
- Is the load a blocker? No — for this label. 31.9% of seats carry
  at least one GAP and the load is printed in the build log in the
  same breath as the completeness claim. A GAP is an honest held
  opening, not an error: nothing is invented to fill these seats
  (Gate 3 band adjudication confirms the surrounding text is real
  inflected Yupik). A draft that disclosed a smaller load than it
  carried would be a blocker; this one discloses exactly what the
  checker's independent count finds. Ruled: consistent with a
  DRAFT — NOT PUBLISHED landing. It would not be consistent with
  any stronger label.

## Gate 5 — FENCES: PASS

- Identity/labelling: the text is ess throughout — ANLC Latin
  orthography, no Cyrillic anywhere in the store (checker regex:
  0 seats), no Central Alaskan Yup'ik glottal-apostrophe orthography
  (the 29 apostrophe seats are dialogue quotation marks). Title and
  status carried as Central Siberian Yupik, DRAFT — NOT PUBLISHED.
- Borrowing screen: no esu / ynk / ale form was detected. The ≥20
  band and the seeded rarer bands (Gate 3) contain no stem traceable
  to those languages; core religious vocabulary is the dictionary's
  own ess stock (Ataneghpak, yaqulek, uuknaliqista, uygu, igaq,
  qilak, ugpegh-, yughagh-, nanqigte-, seghleghqe-, seghevute-,
  akequsaq — all seated in the attestation audit from the Badten
  index). The anerner- seats are an attestation failure ruled under
  Gate 3; the checker found no evidence in the lane sources to
  prove the stem was borrowed from esu rather than simply
  unattested, and does not upgrade it to a proven fence breach —
  but remediation must treat it as unseated either way.
- No invented lexeme seated as attestation was found outside the
  Gate 3 findings: the descriptive builds that carry weight in the
  text (piitesighaghvik Paradise, agleq-family Fast seats,
  yughaghvi- place-of-worship, aqniima-/nanglleg- Mercy seat at
  1:1) are each flagged in the audit, glossary or batch notes, and
  their bases verify in the index. The tughneghaq Satan seat is
  attested with its dictionary gloss disclosed and is never
  stretched to jinn (jinn is GAPped at all 31 seats — verified in
  the census).
- The retained-English failures are ruled under Gate 3 (they are
  English, not esu/ynk/ale, and the fence they break is BUILD-SPEC
  gate 5, which Gate 3 adjudicates).

## OVERALL VERDICT: DO NOT LAND

Gates 1, 2, 4 and 5 pass on firsthand evidence. Gate 3 fails on 12
named seats where English words or an unattested stem stand inside
translation text, contrary to the lane's own binding gate law
(BUILD-SPEC gates 1, 3 and 5). The Pipeline Landing Authorization
requires every gate to pass; a checker who passed a text with
"Mustard", "Ants", "hoopoe" and a "taste-" verb stem seated as Yupik
would be certifying the retained-English screen the desk itself
flagged as failed at those seats.

### Exact remediation required (all of it, then a checker re-run
### on the affected seats only)

1. 21:47 — remove English "Mustard"; seat ⟦GAP: mustard-seed⟧ or a
   verified attested form.
2. 27:18 — remove English "Ants"; seat GAP or a verified attested
   form, consistently with the verse's own second mention.
3. 27:20 — remove English "hoopoe"; seat GAP or a verified attested
   form.
4. 6:141, 38:8, 38:57, 39:24, 39:26 — remove the English "taste-"
   stem; seat ⟦GAP: taste⟧ (the 78:24 precedent) or a form verified
   against the dictionary/index (naasiigh- is a candidate to verify,
   not a ruling).
5. 32:9, 38:72, 42:52, 70:4 — anerner-: either produce a verifiable
   ess attestation for the base from the lane sources, or replace
   with ⟦GAP: Spirit⟧ (the P27 precedent at 58:22, 66:12).
6. Consistency note (not a landing condition, record it in the
   build log when done): 68:1 ⟦GAP: pen⟧ vs attested igaasiq seated
   at 96:4 — seat igaasiq or record why the GAP stands.

After remediation, the store must still satisfy Gate 1 (6,236 seats,
no "redacted") and the GAP census must be re-run and the new figures
recorded in the build log in the same breath as any completeness
claim. On a clean re-check of these seats, this checker would rule
LAND as DRAFT — NOT PUBLISHED.
