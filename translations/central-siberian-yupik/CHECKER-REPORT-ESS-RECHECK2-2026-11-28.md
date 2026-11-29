# Final Re-Check Report (Recheck 2) — Central Siberian Yupik (ess) Quran
Date: 2026-11-28 — Checker: fresh final re-checker; did none of the build, remediation, or prior checking.
Lane: ~/workspace/ayah-central-siberian-yupik/ — DRAFT — NOT PUBLISHED
Method: this checker's own scripts run against verses-store.json, master-verses.json,
sources/dict-v2p2.txt and sources/form-inventory.json on 2026-11-28. No prior figure
was trusted; every figure below was re-derived. Scope: the four checks named in the
commission — the R-1 seats 32:9 and 38:72, the whole-store condemned sweep,
Gate 1 spot re-verification, and the GAP census.

## Verdict summary
- Check 1, seats 32:9 and 38:72 (finding R-1): **PASS** — no anerne- form remains;
  the attested aneghte- verb stands; both verses clause-complete against the Master.
- Check 2, whole-store sweep: **PASS** — zero anerner / anernigh / anernegh,
  zero taste- stems and zero bare Mustard / Ants / hoopoe outside GAP markers.
- Check 3, Gate 1 spot re-verification: **PASS** — 6,236 seats, seat-set equal
  to the Master grid, "redacted" nowhere, 1:1 exact.
- Check 4, GAP census: **CONFIRMED exactly** — 1,997 seats / 2,915 markers.
- **OVERALL: LAND as DRAFT — NOT PUBLISHED.** No remaining finding stands.

---

## Check 1 — Seats 32:9 and 38:72 against the Master

Store texts as read by this checker:

- **32:9** — "Tawani ellnga nalighqaa, ⟦GAP: Spirit⟧-nengllu ellmineng
  aneghteqaa ellminun. Ellngaanun siutet tuunaqut, iitllu, qaqsaatllu —
  taagken quyanaqanghitusi amlleret."
  Master: "Then He proportioned him, and breathed into him of His Spirit.
  Then He gave you the hearing, and the eyesight, and the brains—but rarely
  do you give thanks."
  Clause check: proportioned (nalighqaa) carried; breathed-into-him-of-His-Spirit
  carried by ⟦GAP: Spirit⟧-nengllu + ellmineng aneghteqaa ellminun; hearing
  (siutet tuunaqut), eyesight (iitllu) and brains (qaqsaatllu) carried;
  rare-thanks close (quyanaqanghitusi amlleret) carried. **Clause-complete.**
- **38:72** — "Ellnga pinighqaqama, ellmi ⟦GAP: Spirit⟧-neng aneghteqama
  ellminun, ellmi sivuneggneng quyllughsi."
  Master: "When I have formed him, and breathed into him of My spirit, fall
  prostrate before him."
  Clause check: formed-him (pinighqaqama) carried; breathed-into-him-of-My-spirit
  carried by ⟦GAP: Spirit⟧-neng + aneghteqama ellminun; fall-prostrate
  (sivuneggneng quyllughsi) carried. **Clause-complete.**

Both store texts match, word for word, the re-seated texts the desk recorded
after the R-1 remediation. String tests on both seats (case-insensitive):
"anerne" absent, "anernigh" absent, "anernegh" absent; "aneghte" present at
both seats — aneghteqaa at 32:9, aneghteqama at 38:72. The unattested
breath-noun phrase condemned in finding R-1 (anernighqaa at 32:9;
anerneghmeng and anernighqama at 38:72) is gone from both verses.

Attestation of aneghte-, verified by this checker in the lane sources:

- Dictionary vol-2 index text, sources/dict-v2p2.txt line 1596:
  "breathe: aneghte-1" (the line stands in the printed two-column index as
  "brassiere: mamaghiitaq / breathe: aneghte-1"). The same text carries
  further aneghte- entries (aneghte-2 at lines 2229 and 7049). The string
  "anerne" occurs 0 times in this file.
- sources/form-inventory.json (44,393 forms): the aneghte- family stands as
  aneghtekaaguq, aneghtelleq, aneghtellgha and aneghtellghita — 10 raw
  "aneghte" hits in the file, including the three forms named in the
  commission. The string "anerne" occurs 0 times in this file, and 0 times
  in every other lane source text this checker grepped (both dictionary OCR
  part texts, dict-v1p2.txt, corpus-freq.json, index-en-ess.json).

The verb now seated at 32:9 and 38:72 therefore rests on a verifiable ess
attestation, where the removed anerne- base rested on none. Finding R-1 is
closed.

## Check 2 — Whole-store condemned sweep (this checker's own regexes)

Raw-store counts, case-insensitive, over all 6,236 verses:

- "anerner": **0 occurrences.** "anernigh": **0.** "anernegh": **0.**
  The broader string "anerne": **0** anywhere in the store — no inflection
  of the condemned base survives at any seat.
- "taste-" as a stem outside a GAP marker: **0 seats.** The notion stands
  only as ⟦GAP: taste⟧ (6:141, 38:8, 38:57, 39:24, 39:26, 78:24).
- Bare "Mustard" outside GAP markers: **0 seats.** ⟦GAP: mustard-seed⟧
  stands at 21:47 and 31:16.
- Bare "Ants" outside GAP markers: **0 seats.** ⟦GAP: Ants⟧ stands at 27:18.
- Bare "hoopoe" outside GAP markers: **0 seats.** ⟦GAP: hoopoe⟧ stands
  at 27:20.

The full condemned sweep of the first checker and the targeted re-check is
confirmed at zero by independent count.

## Check 3 — Gate 1 spot re-verification (this checker's own seat-set comparison)

- Store seats: **6,236.** Master seats: **6,236** (master-verses.json
  flattened from its surah/verse nesting). Missing: 0. Extra: 0.
- Per-surah grid across all 114 surahs: **no mismatches.**
- Empty verses: **none.**
- "redacted" (any case): **nowhere** in the store (0 seats).
- Seat 1:1 exact: "Ataneghpagem atgha: Ataneghpak aqniimatuq,
  nangllegtuq." — unchanged, as specified.

Gate 1 stands exactly as both prior checkers found it; the R-1 remediation
did not disturb the seat set.

## Check 4 — GAP census (this checker's own count)

Regex ⟦GAP: …⟧ over the whole store:

- Seats carrying at least one GAP marker: **1,997** of 6,236.
- GAP markers total: **2,915.**
- Distinct marker strings: 1,077.
- Top markers: ⟦GAP: soul⟧ 125, ⟦GAP: Hell⟧ 95, ⟦GAP: Hereafter⟧ 90,
  ⟦GAP: resurrection⟧ 75, ⟦GAP: Day⟧ 66, ⟦GAP: religion⟧ 55,
  ⟦GAP: Paradise⟧ 52, ⟦GAP: Day of Judgment⟧ 39.

The figures carried forward from the targeted re-check (1,997 seats /
2,915 markers) are confirmed exactly by independent count. The census is
unchanged by the R-1 fix, as expected: the fix replaced a verb form with an
attested verb form at two seats and added or removed no GAP marker.

## OVERALL VERDICT: LAND as DRAFT — NOT PUBLISHED

The one finding left open by the targeted re-check — R-1, the unattested
anerne- verb at 32:9 and 38:72 — is closed on firsthand evidence: both
seats now carry the dictionary-attested stem aneghte- (dict-v2p2.txt line
1596, "breathe: aneghte-1", with the inflected family in
form-inventory.json), no anerne- string of any inflection survives anywhere
in the 6,236-seat store, both verses remain clause-complete against the
Master, Gate 1 re-verifies seat for seat, and the GAP census confirms at
1,997 seats / 2,915 markers. No remaining finding stands against the lane
at this label. This verdict certifies the DRAFT — NOT PUBLISHED landing
only; it certifies nothing stronger, and the GAP load above rides with the
completeness claim in the same breath, as the lane's own law requires.
