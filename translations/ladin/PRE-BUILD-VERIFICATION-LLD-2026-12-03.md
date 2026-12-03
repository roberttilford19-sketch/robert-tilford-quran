# PRE-BUILD VERIFICATION — LADIN (lld)

Run 2026-12-03, before the build, against the lane's own sources.
Method: the model lanes' pre-build verification, re-run for Ladin —
every fixed seat and every GAP decision below was checked against
the Kaikki dump itself (`work/probe.py`), not carried on trust from
the gate paper.

## The source

- Kaikki/Wiktionary Ladin dump: 6,155 entries, 7,384,848 bytes,
  sha256 205fc89ba4729846b44a49d1209b4aad1f1722a8813405d5de7e5851d29ebc2c.
  Sole bulk lexical source (the only open glossed stock).
- Master: `master-verses.json`, md5 5924f3665f432749cd9f4eda7caf83e7,
  identical to the model lanes' copy; 6,236 verses.

## Fixed seats — verified

| Seat | Form | Evidence |
|---|---|---|
| god | **Die** | Gate PARTIAL attestation: Gherdëina running text ("Die salve l rë", Ladin Wikipedia). The dump itself carries **no** Die headword and **no gloss in the entire dump mentions "God"** — probed directly. The seat rests on the gate's attestation, is disclosed as partial everywhere it matters, and no form was improvised. |
| name | **inom** | Dump headword, gloss "name"; the inversion's own first choice. |
| of | **de** | Dump headword, gloss "of; from"; the inversion's own first choice. |
| in | **te** | Dump headword, gloss "in, inside, into" (7 senses); the inversion's own first choice and the dump's strongest "in" seat. |

## The gate GAPs — verified against the dump

Probe of the dump (headwords and gloss text) for every faith term
of the gate's 37-seat test:

- **Zero dump attestation** (no headword, no gloss hit): prophet,
  messenger, apostle, revelation, mercy, merciful, paradise, hell,
  angel, satan, devil, prayer, alms, pilgrimage, resurrection,
  covenant, god, worship, lord, beneficent. The GAP_BLOCK therefore
  holds against the lane's own source, not only on the gate paper.
- **Dump-attested candidates found, held for the Audit Wave**:
  *giudizie* [noun] "judgment (all senses)"; *giudesc* [noun]
  "judge"; *giudicher* [verb] "to judge"; *giajuné* [verb] "to fast
  (to abstain from eating food)". The gate's verdict on judgment
  and fasting was GAP, on the ground that no seat-by-seat
  attestation pass across the named dictionaries (Mischì 2021 /
  DLS 2002 / VLL) had been run; the lane's prepared state holds
  GAPs open and never seats them early. The build does not seat
  these four; they are named in the build report, the glossary and
  the flags disclosure so the Audit Wave can take them up with the
  attestation pass the gate requires.
- **Ritual prayer (partial)**: the dump carries no prayer lexeme
  (probe: 0). Only the existence of a Ladin Lord's Prayer text is
  attested, which yields no citation form. Prayer/prayers GAP;
  disclosed as the partial it is.

## Everyday seats — spot-verified in the dump

pere (father), cesa/cèsa/cësa (house), man (hand), volp/bolp (fox),
usc (voice), plu (more), popul (people), liede (free), denità
(dignity), rejon (reason), crep/crëp (rock, mountain), bon (good),
dì (day; also "to say, tell" — a genuine polyseme in the source),
tera (earth), aga (water), vita (life), mort (death), parola
(word), pesc (peace), surëdl (sun), eila (woman; wife).

## Inversion dry run

The build's inversion, run ahead of the build: 1,734 English seats
from 6,155 entries (1,732 after the fixed seats and GAP blocks are
applied — the build's own figure; 1,720 after the post-check repair
tranche). Visible wrong-sense candidates noted at this stage for
the checker phase — book → resserver ("to reserve, book"), sign →
sotscriver ("to sign"), light → lesier ("light in weight"), man →
berba (first glosses "beard; uncle"; a later sense reads "man
(adult male)") — were left to the independent checker's
adjudication, which is recorded in the checker report and the
tranche record.

## Verdict

**PROCEED.** All four fixed seats verified (one — Die — on the
gate's partial attestation, disclosed as such); the 15 gate GAPs
verified against the lane's own source; the two partials handled
under the house convention and disclosed; the four dump-attested
faith candidates held open for the Audit Wave on the record.
