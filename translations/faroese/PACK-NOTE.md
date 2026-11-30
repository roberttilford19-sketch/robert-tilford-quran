# Shelving pack — Faroese Quran — DRAFT — NOT PUBLISHED

Landed 2026-11-30 on the GitHub shelf under the Pipeline Landing
Authorization (2026-11-14) and the Front-Door Loop Rule
(2026-11-29). Robert ruled the launch at 04:08 CST on 2026-11-30,
adopting the desk recommendation on the source gate's PASS WITH
RESERVATIONS (gate report 2026-11-29). Build complete at 6,236
verses.

## Contents

- `quran-fao.json` / `quran-fao.txt` — the complete draft,
  6,236 verses in master order, identical to the lane's
  verses-store.json at every seat.
- `ayah-companion-manuscript-FAO.md` — the readable manuscript,
  whose front matter carries this draft's status, GAP census,
  Christian-register disclosure, and build method.
- This note, the README, the MANIFEST, the build spec and
  report, the licences record, the flags-and-gaps disclosure,
  the independent checker's report, the Purple sweep, and the
  post-check repair record.

## State, with its evidence in the same breath

- Machine count: 6,236 seats, seat-set exactly equal to the
  Locked English Master, per-surah grid exact at all 114
  surahs, store = JSON = text at every seat, no empty seats,
  no "redacted" (lane verify.py PASS; independently recomputed
  by the checker with identical figures).
- Independent checker: CHECKER-REPORT-INDEPENDENT-2026-11-30.md
  — PASS WITH ITEMS. GAP census recomputed term-by-term with
  zero differences; attestation spot-check of the top 20 GAP
  terms found every one genuinely absent from the attested
  base; 24-verse clause-by-clause fidelity sample found no
  dropped clause, no added clause, no meaning reversal. The
  checker is not a native Faroese reviewer; native review
  remains unsecured on the record.
- Purple sweep: PURPLE-SWEEP-2026-11-30.md — 1,790 distinct
  built tokens, 1 untraced candidate (a quotation artifact at
  5:112), 0 possible inventions. Reconciled, report only.
- Post-check repairs: TRANCHE-REPAIR-RECORD-FAO-2026-11-30.md —
  the checker's token-verified wrong-sense seats were reseated
  on Kaikki-grounded forms under the audit-application
  standard, diff-confined to exactly 162 verses (171 tokens):
  hearts fuglur→hjørtu (135 verses), six seksmannafar→seks
  (7), stars stjørnugrús→stjørnur (11), the One at 112:1
  man→ein, and a punctuation artifact at 9 seats.

## GAP census — in the same breath as any completeness claim

**15,537 GAP markers in 5,216 of 6,236 verses (83.6%); 1,020
verses carry no marker; 2,880 distinct GAP terms.** This is a
skeleton-tier draft over a genuinely thin attested base
(Kaikki/Wiktionary Faroese, 10,447 entries, inverted to 6,163
English→Faroese seats, plus the source gate's fixed seats).
The Basmalah itself carries the tier honestly: "Í navni Guð,
⟦GAP: beneficent⟧, ⟦GAP: merciful⟧" — no attested Faroese
adjective for the two epithets was found in the base, and none
was coined. Top GAP families: those ×1,189, whoever ×232,
made ×218, sent ×172, believers ×159, merciful ×146,
righteous ×141, disbelieve ×133. Full census:
FLAGS-AND-GAPS-DISCLOSURE-FAO-2026-11-30.md.

## Open items, carried openly

1. **fuglur seats master "two" at 111 tokens** — found during
   the repair alignment, left untouched by that confined
   tranche and named here as the first item for the Audit
   Wave queue this volume now enters. (fuglur's "birds/bird"
   seats are correct sense and stand.)
2. The checker's device note D2: Kaikki forms tables attest
   past-tense forms (gjørdi, sendi, kom, gav) for the GAP
   families made/sent/came/gave — 588 markers addressable if
   a future repair wave amends the citation-form device.
3. The disclosed D1 function-word drop swallows the
   imperative "Be" at 19:35; two name-rule seats keep English
   epithets ("Unquestionably", "Well-Experienced").
4. Mosque is held GAP (×20) per the source gate, although
   Kaikki attests the loan moska — a candidate for a future
   ruling, not seated.
5. Christian-register seats (profetur, umvending, uppreisn,
   opinbering, skriftin and kin) are attested Faroese in
   Bible/church register; their Quranic use is disclosed in
   the manuscript front matter, not presented as neutral.
6. Ten gate fixed seats rest on the gate's own attestation
   and are absent from Kaikki (listed in the build report).

Nothing in this pack claims publication, a "first," or a
finished literary translation. Status: DRAFT — NOT PUBLISHED,
queued into the Audit Wave on landing.
