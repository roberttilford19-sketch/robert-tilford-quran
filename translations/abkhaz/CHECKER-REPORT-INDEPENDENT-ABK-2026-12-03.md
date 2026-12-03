# INDEPENDENT CHECKER REPORT — ABKHAZ (abk)

Checker: `work/checker.py`, run 2026-12-03. It imports nothing from
`build.py`; it re-derives the seat dictionary from the raw Kaikki
dump by its own code path and audits the rendered text against the
master. (Independence is of implementation, in the model lanes'
sense: a second derivation and audit, not a second person.)

## Structural checks — all PASS

- Verse seats: **6,236** in `quran-abk.json`, equal to the master;
  seat-set equal; per-surah grid equal (with `verify.py`).
- GAP brackets balanced in every verse; no "redacted" anywhere; no
  empty seats.
- Fixed seats present and exact: god → анцәа, name → ахьӡ,
  in → аҿы (all three `fixed_ok: true`).
- Faith GAP markers, counted in the rendered text: **satan ×63**
  (the full family — the master's 55 "satan" tokens plus its
  capitalised and possessive forms, which GAP rather than
  name-keep), **resurrection ×78**, **hajj ×7** — each exactly the
  figure the same master produces in every lane. Also: messenger
  ×235, hell ×93, mercy ×140, worship ×136, prayer ×55, prophet
  ×53, paradise ×34, judgment ×30, covenant ×24, angel ×11.

## Wrong-sense gloss-scan

Method: for every seat the build took, the checker reads the seated
headword's own dump glosses; if the English word never appears in
them, the seat is flagged as a candidate. **One candidate** in
1,318 seats:

- **god → анцәа** (2,568 master tokens) — "NO DUMP ENTRY/GLOSS".
  Adjudicated: this is the lane's fixed seat, taken on the source
  gate's PARTIAL attestation (running text, Baltoslav corpus) and
  disclosed as partial on the face. The dump carries no анцәа
  headword (probed directly at pre-build). The flag is the expected
  signature of a gate-attested seat that lives outside the dump,
  not an error. **Stands, disclosed.**

## Seat review (the checker's second pass — high-token seats read
## against their glosses by hand)

The gloss-scan cannot catch a seat whose gloss *contains* the
English word in the wrong sense. The top seats by master tokens
were therefore read against their full gloss lists. Three
token-verified wrong-sense seats were found and one reseat made,
by tranche (full record: TRANCHE-REPAIR-RECORD-ABK-2026-12-03.md):

- GAPped: woman → аҷыфына ("a flirtatious woman (in a negative
  way)"); word → амаӡажәа ("secret word"); up → аҩеидасра ("to grow
  up" — the word sat inside the gloss phrase).
- Reseated on an attested alternative in the same dump: light →
  **алаша** ("light"; алас is "light in weight").

Candidates examined and left standing on the source's own gloss,
each named for the Audit Wave in the flags disclosure: you → бара
(the feminine singular pronoun seats the generic seat; уара stands
in the same dump); it / he → иара (the dump's gloss lists both
senses); in → аҿы ("face; in, on, at" — the seat rests on the later
sense); clear → аҵәца (an adjective sense "clear, sunny" stands in
the gloss); eye / dog → ала (both senses in the one headword).

## Fidelity sample (master → rendered, read clause by clause)

- 1:1 → "аҿы ахьӡ ⟦GAP: of⟧ анцәа, ⟦GAP: beneficent⟧, ⟦GAP:
  merciful⟧." — the Basmalah as specified.
- 1:2 → "⟦GAP: praise⟧ азы анцәа ⟦GAP: lord⟧ ⟦GAP: of⟧ адунеи."
  — praise, lord and of GAP honestly; worlds seats адунеи ("world").
- 2:2 → "ари ашәҟәы аҿы ⟦GAP: which⟧ ⟦GAP: there⟧ аи ⟦GAP: doubt⟧
  анаскьагара азы ⟦GAP: righteous⟧." — book seats ашәҟәы ("book"),
  attested in the dump.
- 112:1–4 → "⟦GAP: say⟧ иара анцәа акы." / "анцәа ⟦GAP:
  absolute⟧." / "иара ⟦GAP: begets⟧ ⟦GAP: not⟧ ⟦GAP: nor⟧ иара
  ⟦GAP: begotten⟧." / "аԥштәыда ⟦GAP: there⟧ агьаурым ⟦GAP:
  comparable⟧ азы ⟦GAP: him⟧." — one seats акы, attested at the gate
  and in the dump.
- 2:255 (first clauses) → "анцәа ⟦GAP: there⟧ аи анцәа ⟦GAP:
  except⟧ иара ⟦GAP: living⟧ ⟦GAP: sustainer⟧ ⟦GAP: neither⟧
  ⟦GAP: slumber⟧ ⟦GAP: overtakes⟧ ⟦GAP: him⟧ ⟦GAP: nor⟧ ацәа азы
  ⟦GAP: him⟧ …" — word order and seat discipline hold across the
  long verse.
- 55:13 → "асҟаҟ ⟦GAP: which⟧ ⟦GAP: of⟧ ⟦GAP: your⟧ Lord's ⟦GAP:
  marvels⟧ бара ⟦GAP: deny⟧." — the possessive token "Lord's"
  rides in the master's own form under the names rule (the plain
  form lord GAPs ×921); named here so the sample is not mistaken
  for an inconsistency.

## Verdict

**PASS.** Structure exact; the one gloss-scan candidate is the
disclosed fixed seat; the three wrong-sense seats the review
verified were GAPped and one reseated on an attested form, the
text rebuilt, and the canonical verify re-run to PASS. Nothing was
repaired past a gate in silence: every change is in the tranche
record, and the candidates left standing are named, with their
grounds, in the flags disclosure.
