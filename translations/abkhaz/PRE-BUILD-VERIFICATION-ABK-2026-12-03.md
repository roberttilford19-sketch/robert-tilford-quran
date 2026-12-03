# PRE-BUILD VERIFICATION — ABKHAZ (abk)

Run 2026-12-03, before the build, against the lane's own sources.
Method: the model lanes' pre-build verification, re-run for Abkhaz —
every fixed seat and every GAP decision below was checked against
the Kaikki dump itself (`work/probe.py`), not carried on trust from
the gate paper.

## The source

- Kaikki/Wiktionary Abkhaz dump: 1,681 entries, 2,419,789 bytes,
  sha256 2a70333c7fb6a1ec5bf7ebccf6c34f0789b7b120a921bd875703ea508f5c8fb3.
  Sole bulk lexical source (the only licence-clean glossed stock).
- Master: `master-verses.json`, md5 5924f3665f432749cd9f4eda7caf83e7,
  identical to the model lanes' copy; 6,236 verses.

## Fixed seats — verified

| Seat | Form | Evidence |
|---|---|---|
| god | **анцәа** | Gate PARTIAL attestation: running Abkhaz text (Baltoslav corpus анцәа / аллаҳ lexeme page). The dump itself carries **no** анцәа headword — probed directly. The seat rests on the gate's attestation, is disclosed as partial everywhere it matters, and no form was improvised. The dump's only "God" gloss, абааԥс "God, Oh God", is a vocative exclamation form and was not seated. |
| name | **ахьӡ** | Dump headword, gloss "name"; the inversion's own first choice. |
| in | **аҿы** | Dump headword; glosses "face; in, on, at" — the prepositional sense stands in the source and is the seat's ground; disclosed as a near-miss for the Audit Wave. |
| of | **GAP** | No attested genitive seat. The inversion's candidate аԥхьа is glossed "in front of, before, ahead of" — the English word sat inside its gloss phrases. Blocked in the build and disclosed as the book's largest GAP. |

## The gate faith terms — verified against the dump

Probe of the dump (headwords and gloss text) for the gate's
17-term faith set:

- **Zero dump attestation** (no headword, no gloss hit): prophet,
  messenger, apostle, revelation, mercy, merciful, judgment, judge,
  satan, pilgrimage, resurrection, covenant, worship, allah,
  fasting. The GAP_BLOCK therefore holds against the lane's own
  source, not only on the gate paper.
- **Dump-attested candidates found, held for the Audit Wave**:
  џьанаҭ "heaven, paradise"; џьаҳаным "hell"; амаалықь "angel";
  асадаҟа "alms". The gate recorded paradise, hell, angel and alms
  as GAPs on the open record it opened, and its standing conditions
  require a seat-by-seat attestation pass from the named
  dictionaries before any faith seat is taken; the lane holds GAPs
  open and never seats them early. They are named in the build
  report, the glossary and the flags disclosure.
- **Prayer (partial)**: the dump's only hit is аҭесԥыҳә "rosary,
  prayer beads" — a compound artefact, not a citation form for
  prayer. Prayer/prayers GAP; disclosed as the partial it is.
- **Devil**: the dump carries аџьныш "devil, demon" — the master
  seats no "devil" faith seat from it; Satan itself has zero dump
  attestation and GAPs (×63 by the checker).

## Everyday seats — spot-verified in the dump

сара (I) · уара / бара (you masc./fem.) · ҳара (we) · дара (they) ·
аӡы (water) · адгьыл (earth, land) · ахаҵа (man) · аҵла (tree) ·
ахәыҷы (child) · аҧсыӡ (fish) · абӷьы (leaf) · ала (dog; eye — one
headword, both senses) · аб (father) · ан (mother) · аҩны (house) ·
анапы (hand) · амш (day) · ашәҟәы (book) · адунеи (world) ·
аԥсауаҭла (life). Not in the dump though attested at the gate in
other sources: амра (sun), аҧҳәыс (woman) — both stand open (sun as
a GAP; woman's inversion seat was removed by the repair tranche).

## Inversion dry run

The build's inversion, run ahead of the build: 1,325 English seats
from 1,681 entries (1,321 after the fixed seats and GAP blocks are
applied — the build's own figure; 1,318 after the post-check repair
tranche). Wrong-sense candidates noted at this stage for the
checker phase — woman → аҷыфына ("a flirtatious woman"), word →
амаӡажәа ("secret word"), up → аҩеидасра ("to grow up"), light →
алас ("light in weight") — were left to the independent checker's
adjudication, recorded in the checker report and the tranche record.

## Verdict

**PROCEED.** The fixed seats verified (one — анцәа — on the gate's
partial attestation, disclosed as such; of held open as a GAP on
token-verified grounds); the gate's faith GAPs verified against the
lane's own source; the partials handled under the house convention
and disclosed; the four dump-attested faith candidates held open
for the Audit Wave on the record.
