# Independent Re-Check Report — Central Siberian Yupik (ess) Quran
Date: 2026-11-28 — Re-checker: fresh targeted agent; did none of the build or remediation work.
Lane: ~/workspace/ayah-central-siberian-yupik/ — DRAFT — NOT PUBLISHED
Method: re-checker's own scripts run against verses-store.json, master-verses.json,
sources/index-en-ess.json, sources/form-inventory.json, sources/corpus-freq.json and the
dictionary OCR texts. No desk figure was trusted; every figure below was re-derived.

## Verdict summary
- Check 1, the 12 remediated seats: **PASS at 10 seats; PARTIAL at 32:9 and 38:72** (see Finding R-1).
- Check 2, condemned-form sweep: **PASS as specified** — zero `anerner-`, zero `taste-` stem,
  zero bare Mustard/Ants/hoopoe outside GAP markers — **with Finding R-1 attached**.
- Check 3, Gate 1 re-verification: **PASS** in full.
- Check 4, GAP census: **desk claim CONFIRMED exactly** — 1,997 seats / 2,915 markers.
- Check 5, fresh spot-band (15 tokens): **PASS** — all 15 attested-decomposable.
- **OVERALL: DO NOT LAND** — on one narrow remaining finding (R-1): the unattested
  `anerne-` base condemned under Gate 3 still stands in verb form at two of its own
  remediation seats. Everything else passes; the fix is two seats.

---

## Check 1 — The 12 remediated seats (store read against Master, seat by seat)

- **21:47 — PASS.** "Mustard" gone. Seat reads "⟦GAP: mustard-seed⟧-meng
  uquneghaqaqanllu" (suffix -meng preserved). Scales of justice, Day of Resurrection,
  soul, reckoners clauses all carried; clause-complete against the Master.
- **27:18 — PASS.** "Ants" gone as a stem. Seat reads "⟦GAP: Ants⟧-em ⟦GAP: valley⟧-nun"
  (suffix -em preserved); the speaking ant, the warning, Solomon and his troops all
  carried; clause-complete.
- **27:20 — PASS.** Bare "hoopoe" gone. Seat reads "Sangaavek ⟦GAP: hoopoe⟧
  esghaqangitunga?" — inspection, question and absentees clauses carried.
- **6:141 — PASS.** Seat reads "neqetllu allat ⟦GAP: taste⟧-nguluteng" (suffix
  -nguluteng preserved). Gardens, date-palms, olives, pomegranates, eat-of-fruit,
  give-its-due, do-not-waste clauses all carried; clause-complete.
- **38:8 — PASS.** "⟦GAP: taste⟧-llu nagaqanghitut" (suffix -llu preserved);
  message-sent-down, doubt, not-yet-tasted clauses carried.
- **38:57 — PASS.** "Elngaat ⟦GAP: taste⟧-qsi" (suffix -qsi preserved);
  boiling / bitter-cold pair carried.
- **39:24 — PASS.** "Pisqaqellghen ⟦GAP: taste⟧-qsi" (suffix -qsi preserved);
  face-covering, Day of Resurrection, evildoers clauses carried.
- **39:26 — PASS.** "seghlegh ⟦GAP: taste⟧-esqelluki pinighqaqaa" (suffix -esqelluki
  preserved); disgrace in this life, Hereafter worse, if-they-only-knew carried.
- **32:9 — PARTIAL.** The noun seat is correctly re-seated: "⟦GAP: Spirit⟧-nengllu
  ellmineng". Proportioning, hearing, eyesight, brains and rare-thanks clauses all
  carried. BUT the same verse still carries **anernighqaa** ("breathed into him") —
  see Finding R-1.
- **38:72 — PARTIAL.** The noun seat is correctly re-seated: "⟦GAP: Spirit⟧-neng".
  Formed-him and fall-prostrate clauses carried. BUT the verse still carries
  **anerneghmeng** and **anernighqama** — see Finding R-1.
- **42:52 — PASS.** "⟦GAP: Spirit⟧-neng akuziq tuunaqutkut" — no anerne- form
  anywhere in the verse. Inspiration, Scripture, faith, light, guidance and
  straight-path clauses all carried; clause-complete.
- **70:4 — PASS.** "Yaquleghet ⟦GAP: Spirit⟧-llu Ataneghmun mayughut" — no anerne-
  form anywhere in the verse. Angels, ascent, Day, fifty-thousand-years carried.

In every seat the rest of the verse is intact: no seat was truncated, emptied or
rebuilt around the marker; Yupik suffixes ride on the GAP markers exactly as the
remediation prescribed.

## Check 2 — Condemned-form sweep over the whole store (re-checker's own regexes)

GAP markers were stripped before the bare-form screens, so only forms standing
outside a marker could hit.

- `anerner-` (case-insensitive, whole raw store): **0 occurrences.**
- `taste-` as a stem outside a GAP marker: **0.** The stem now stands only as
  ⟦GAP: taste⟧ at 6:141, 38:8, 38:57, 39:24, 39:26 and the pre-existing 78:24.
- Bare "Mustard" outside GAP markers: **0.** ⟦GAP: mustard-seed⟧ stands at 21:47
  and at 31:16, where the Master itself speaks of a mustard seed — correct.
- Bare "Ants" outside GAP markers: **0.** (Substring hits inside other GAP terms —
  intoxicants, attendants, plants — were inspected and are not the word "Ants".)
- Bare "hoopoe" outside GAP markers: **0.** ⟦GAP: hoopoe⟧ stands at 27:20 only.
- ⟦GAP: Spirit⟧ now stands at 20 seats, including all four remediated seats
  (32:9, 38:72, 42:52, 70:4) alongside the P27 precedent seats 58:22 and 66:12.

### Finding R-1 — the condemned stem survives in verb form at 32:9 and 38:72

The original checker condemned the stem on the search string "anerne": it searched
every lane source for "anerne" and found it in none of them. The remediation removed
the noun form `anerner-` at all four seats, and the literal string `anerner-` is
indeed gone (Check 2 above). But the same unattested base still stands, inflected
as the verb "breathe", at two of the four seats:

- 32:9 — "⟦GAP: Spirit⟧-nengllu ellmineng **anernighqaa** ellminun" (he breathed it into him)
- 38:72 — "**anerneghmeng**llu ellmi ⟦GAP: Spirit⟧-neng **anernighqama** ellminun"

The re-checker re-ran the attestation search independently: `anerne` / `anern`
occurs in **none** of sources/index-en-ess.json, sources/form-inventory.json
(44,393 forms; the only `aner*` entries are "boanerges-meng" and "cleaner"),
sources/corpus-freq.json, or any of the dictionary OCR texts. The index's attested
breath stems are other stems entirely (breathe: kagagniigh-; breathing heavily:
tuufqagh-). These three verb forms are therefore the Gate 3 failure in a second
inflection: an unattested lexeme presented inside translation text, at the very
seats the remediation was meant to clear. Required fix, two seats only: re-seat
the "breathed into him" verb at 32:9 and 38:72 on a verified attested form or hold
the notion open, then a checker re-run on those two seats.

## Check 3 — Gate 1 re-verification (re-checker's own seat-set comparison)

- Store seats: **6,236**. Master seats: **6,236**. Missing: 0. Extra: 0.
- Per-surah grid across all 114 surahs: **no mismatches**.
- Empty verses: **none**.
- "redacted" (any case): **nowhere** in the store.
- Seat 1:1 exact: "Ataneghpagem atgha: Ataneghpak aqniimatuq, nangllegtuq." — **unchanged**.

Gate 1 stands exactly as the first checker found it, and the remediation did not
disturb it: the seat set is identical before and after, seat for seat.

## Check 4 — GAP census re-run (re-checker's own count)

- Seats carrying at least one GAP marker: **1,997** of 6,236.
- GAP markers total: **2,915**.
- Distinct GAP marker strings: 1,077.
- Top markers: ⟦GAP: soul⟧ 125, ⟦GAP: Hell⟧ 95, ⟦GAP: Hereafter⟧ 90,
  ⟦GAP: resurrection⟧ 75, ⟦GAP: Day⟧ 66, ⟦GAP: religion⟧ 55, ⟦GAP: Paradise⟧ 52,
  ⟦GAP: Day of Judgment⟧ 39.

The desk's claimed figures (1,997 seats / 2,915 markers) are **confirmed exactly**
by independent count. The delta against the first checker's census (1,991 / 2,903)
is +6 seats / +12 markers, which reconciles seat by seat with the remediation:
the 12 condemned seats each gained exactly one marker (+12), and exactly six of
those seats — 27:20, 38:8, 38:57, 32:9, 38:72, 42:52 — carry that new marker as
their only GAP marker, i.e. they are the six net-new GAP-bearing seats (+6); the
other six already carried GAP markers for other terms. The arithmetic reconciles
by count, and the seat-level reads in Check 1 confirm the markers stand where
the remediation said they would.

## Check 5 — Fresh adjudication spot-band (re-checker's own picks)

Method: store tokenised with GAP markers removed; 17,859 distinct tokens untraced
by exact match against the three source files (expected in a polysynthetic
language; not itself a finding). Fifteen distinct tokens not adjudicated in the
first checker's bands were drawn by the re-checker's own seeded sample
(seed 777, frequency ≤19) and each ruled against sources/index-en-ess.json,
sources/form-inventory.json, sources/corpus-freq.json and the dictionary OCR:

1. **lliqaat** (12:20, ×1) — lliq- "place/put" family, 183 stem hits in the
   dictionary OCR; + -qaat plural inflection. **Attested-decomposable.**
2. **timinanginaq** (20:88, ×1) — index: timid "tie to secure / hold in place";
   timi- body/form base + -nanginaq "mere/only" shape; renders the Master's
   "a mere body". **Attested-decomposable.**
3. **tikitkaqan** (16:61, ×1) — tikit- "arrive" (stem fragment tiki throughout
   the dictionary OCR) + causative/conditional inflection. **Attested-decomposable.**
4. **qiquqelghiineng** (22:30, ×2) — qiqu- stem, 16 hits in the dictionary OCR;
   + -qelghii- participial stack + ablative -neng. **Attested-decomposable.**
5. **neghellghemeggneng** (5:93, ×2) — prefix neghellghem traced exactly in the
   source files; negh- food/eat family + dual ablative. **Attested-decomposable.**
6. **qaneghaasi** (61:2, ×2) — prefix qanegh traced exactly; index qanegh- mouth/
   speech family (qaneghmik, qaneghlliqe-) + 2pl inflection. **Attested-decomposable.**
7. **akuqellghaakunllu** (9:109, ×1) — prefix akuq traced exactly; index akuqagh-
   "grab" + participial/dual stack. **Attested-decomposable.**
8. **tikitnaqlusi** (15:99, ×1) — tikit- "arrive" + -naq- + 2pl -lusi.
   **Attested-decomposable.**
9. **quyayugput** (11:62, ×1) — index quya- "be joyous", quyanaq, quyake-;
   + -yug- "want" postbase + -put "our". **Attested-decomposable.**
10. **pinighlliq** (2:197, ×1) — prefix pinigh traced exactly; piniq family
    (index piniqe- "approve") + superlative -lliq. **Attested-decomposable.**
11. **atisaghaatllu** (22:23, ×1) — the clothing family is attested in the index
    (aatkaq "article of clothing", aate- "get dressed", atkuyaaq "dress");
    ati- + -sagh- + -aat "their" + -llu renders "their garments … of silk".
    **Attested-decomposable** (stem family attested; the exact surface form is,
    as throughout this band, an inflected form not a dictionary form).
12. **ataneghpaqa** (5:25, ×12) — the Ataneghpak paradigm the first checker
    verified in its ≥20 band, here in its 1sg-possessed vocative form.
    **Attested-decomposable.**
13. **angllagtuq** (6:19, ×1) — prefix angl traced exactly; ang- "big" family
    + -llag- augmentative + 3sg. **Attested-decomposable.**
14. **qaatkekuvet** (3:159, ×1) — index: qaatke- "obey" attested as a headword;
    + conditional 2sg inflection. **Attested-decomposable.**
15. **aqniimalleghaa** (43:32, ×2) — prefix aqniima traced exactly; index
    aqniima- "be compassionate" (the 1:1 Mercy stem) + nominalised stack.
    **Attested-decomposable.**

Band verdict: **15 of 15 attested-decomposable.** No invented stem, no foreign
stem and no retained English found in the fresh band. This independently
corroborates the first checker's Gate 3 bands (a) and (b): outside the named
Gate 3 seats, the text's untraced surface forms decompose onto attested bases.

## OVERALL VERDICT: DO NOT LAND

Ten of the twelve remediated seats are fully clean, Gate 1 re-verifies seat for
seat (6,236, no "redacted", 1:1 unchanged), the condemned-form sweep as specified
returns zero on every string, the GAP census confirms the desk's figures exactly
(1,997 seats / 2,915 markers), and a fresh 15-token adjudication band passes
15 of 15. One finding remains, and it is the Gate 3 failure itself in a second
inflection:

**R-1 — 32:9 `anernighqaa`; 38:72 `anerneghmeng`, `anernighqama`.** The unattested
`anerne-` base the first checker condemned (searched as "anerne", found in no lane
source — independently re-confirmed here against the index, the form inventory,
the corpus frequencies and all dictionary OCR texts) still stands at two of its
own four remediation seats, inflected as the verb "breathe", while the noun seat
beside it was correctly GAPped. A landing that certified these seats clean would
repeat, in miniature, the error the first check refused to certify.

Remediation required (two seats, then a re-check of those two seats only):
re-seat the "breathed into him" verb at 32:9 and 38:72 on a verified attested
form or hold the notion open, keeping each verse clause-complete and the seat
set at 6,236. On a clean re-check of those two seats, this re-checker would rule
LAND as DRAFT — NOT PUBLISHED. No other finding stands against the lane.
