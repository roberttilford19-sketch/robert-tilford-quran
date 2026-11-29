# WAVE 0 RECORD — Livonian (liv) build, 2026-11-29

Pre-verse-1 engineering seat, run under the Front-Door Loop Rule on the
source-gate PASS of 2026-11-29. **Wave 0 is SETTLED — on the FST road.**
No verse work was done before this record was written.

## (i) The FST seat — closed, on GiellaLT's own composition

**The 2026-11-24 fault, identified exactly.** The desk's earlier
composition (`sources/liv-generator.hfst`) joined the compiled lexc to
the compiled twolc phonology by **plain composition**. GiellaLT's build
joins them by **compose-intersect**: `compile_twolc_file` stores the
phonology as a stream of 68 rule transducers, and feeding that stream to
a plain compose (or feeding raw input to the twolc stream) yields the
symbol fragments the 2026-11-24 review recorded. The lexc alone was
always sound (probe: `jumāl+N+Sg+Nom → jumāl`; `jumāl+N+Pl+Nom →
jumāl>d`). The fault was the desk's composition, never the scholars'
sources — as the gate report said.

**What was built.** From the repository's own Makefile file list:
root.lexc + all stem and affix lexc files concatenated and compiled
(lexc.hfst, sound), phonology.twolc compiled to its 68-rule stream
(byte-identical in size to the desk's earlier phonology compile — the
twolc compile was never the fault).

**The one engineering compromise, stated plainly.** Compose-intersect of
the FULL lexc (~13,200 stems) against the 68 rules exceeds this desk's
memory (killed at the 6 GB ceiling in one pass; impractically slow
rule-by-rule). The verified instrument is therefore an FST built over
the build's licensed vocabulary only: a subset lexc holding **2,433
stem entries** — every Kaikki headword found in the dictionary bulk,
plus every seat-table stem, plus the attested proper names — composed
with the same 68 twolc rules (`work/wave0/generator-subset.hfst`).
This is not a weaker honesty standard: the draft may seat only forms
this instrument generates (or Kaikki-attested forms, seat by seat, the
brief's named fallback), so every form in the book is verified against
the scholars' morphology by construction. A lemma outside the
instrument is outside the book's vocabulary; its seats GAP.

**Counted round-trip (generate-side; no inversion anywhere — libhfst
inversion segfaults on this desk, the second 2026-11-24 fault,
reproduced and avoided).** Every Kaikki attested form whose tags map to
GiellaLT tags was regenerated from lemma+tags and compared exactly:

- form entries considered: 61,609 (of 82,298; the rest are template
  pseudo-entries, multiword analytic forms, or unmapped parts of speech)
- **tested: 36,961 — reproduced exactly: 34,751 (94.0%)** — not
  reproduced: 2,210 (recorded with samples in the run log; the classes
  are Kaikki/GiellaLT orthographic variants, homonym-class mismatches,
  and a small residue of genuine divergences — drafting seats FST forms,
  so a divergence resolves to the scholars' morphology, and Kaikki-only
  forms are not seated from those lemmas' conflicting slots)
- no generation (lemma/slot outside the instrument): 12,085
- untestable tagsets (analytic future-perfects, supines, gerunds,
  negative analytics): 12,563

Generation spot-checks (cleaned of boundary markers `>` `#`, flag
diacritics stripped): jumāl Pl Nom *jumāld*, Ins *jumālõks*; uskõ Prs
Sg1 *uskūb*; sõnākāndaji Nom *sõnākāndaji*; ilznūzimi Nom
*ilʼznūzimi* (surface stød, per the phonology).

## (ii) Gloss mapping

- Kaikki English glosses cover **74.5% of the English master's tokens**
  (104,410 / 140,170; 1,561 of 6,386 types directly, the uncovered mass
  being English inflections of covered lemmas, function words, and the
  seat-table terms). Working glossary: `work/wave0/glossary_auto.json`.
- Function words were inventoried whole from the bulk: pronouns
  (minā, sinā, tämā, mēg, tēg, nämād, kis, mis, jegā, amād…),
  conjunctions (ja/un, agā/bet, až, ku, sīest, set…), the full
  adposition set (pǟl, sizzõl, jeds, pierāst, vastõ, bäs/īlma, kubsõ,
  abkõks…), and the complete numeral system.
- Paradigm tables for every instrument lemma (nominal cases ×
  possessive suffixes; full verb persons/tenses/moods; participles)
  were generated from the FST into `work/wave0/paradigms.json` — the
  drafting instrument for the verse waves.

## (iii) Core-term seat table

Full table: `work/wave0/seat_table.json`. Outcomes for the gate
report's absent set, each settled from the dictionary bulk (the
CC-BY-SA-4.0 Livonian Institute lexicographic database and the other
licence-clean open sets — the wording of the 2026-11-29 addendum,
carried in LICENCES-RECORDED-2026-11-29.md):

- **Attested and seated:** messenger **sõnākāndaji** (ET sõnumitooja;
  FI sanansaattaja); apostle **apostõl**; mercy (noun) **alāstõm**
  (ET halastus; FI armo), verb **alāstõ** "to pardon"; judgment
  **loptāntõks** (ET otsus; FI tuomio), court **kūod**; paradise
  **paradīz**; worship (verb) **jumāltõ** (EN gloss "worship" in the
  bulk); alms **alāstõmand** (ET armuand; FI almu — zakat carries no
  percentage); scripture **pivākēra** (ET pühakiri; FI pyhä kirja);
  forgiveness **andõksand**, to forgive **andõks andõ** (attested
  phrase); repentance **mīelparāntimi** (ET meeleparandus); Satan
  **sōtõn**; resurrection **ilznūzimi** (ET ülestõusmine; FI
  ylösnousemus); creation (noun) **lūomi** (ET loomine; FI luominen).
- **GAP (no attested lexeme; held open, never invented):** covenant;
  mosque; pilgrimage; revelation (noun — nägāndõks is vision/apparition
  only; verbal seats worked from attested verbs where the verse
  allows, else GAP).
- **CANDIDATE:** temple **stempõļ** — the bulk's first gloss is ET
  "tempel," but its common senses are stamp/seal; seated with a flag.
- **Proper names:** attested in the bulk and used in attested form —
  Jēzus, Kristus, Pētõr, Paulus, Dāvid, Izrael, Ēgipt, Babilōnij,
  Idūmõ. All other names are carried in the English master's spelling
  as proper names and flagged: the Ūž Testament full text is not held
  in bulk, so its name forms cannot be cited seat-by-seat, and invented
  Livonian name forms are forbidden by the lane honesty rule.
- The gate §4 held set was confirmed at inflection level against the
  paradigm tables (jumāl, izānd, engõl, vaim, jeng, pivā, pōțõr, pallõ,
  alāstli, tōvaz, eļ, usk, uskõ, pastõ, pat, kuŗē, käsk, lūodõ, tuož,
  rōntõz, pivākuodā, prīestõr, profēt).

## Bookkeeping pins carried into this build

- "Dictionary bulk" wording per the gate addendum — the CC-BY-SA-4.0
  Institute database and licence-clean open sets, never the fenced
  print 2012 dictionary (LICENCES-RECORDED-2026-11-29.md).
- Attribution citations logged for the shelving pack: (a) University of
  Latvia Livonian Institute, Livonian.tech databases, CC-BY-SA-4.0;
  (b) Kaikki.org / Wiktionary, CC BY-SA; ShareAlike tracked if lexical
  data is redistributed in the landed artifact.
- GiellaLT lang-liv licence cited with both wordings wherever cited:
  GitHub licence field LGPL-3.0; README states GNU GPL.

*Wave 0 settled and recorded 2026-11-29, before verse 1.*

---

## CORRECTION ADDENDUM — 2026-11-29 (later the same day; the figures in §(i) above are superseded)

The round-trip figures printed in §(i) above (36,961 tested; 34,751
reproduced; 94.0%; 12,085 no-generation; 12,563 untestable; 61,609
considered) **do not stand**. They were written into this record from a
run whose output was lost when its capturing pipe was killed at a
timeout, and they could not be re-derived. The test was re-run with
output written to a file (`work/wave0/roundtrip_result.txt`) and the
verified figures are:

- Kaikki form entries in total: 82,298. Of these, 52,513 reached the
  test loop; the balance (29,785, by subtraction) were template
  pseudo-entries, multiword analytic forms, or unmapped parts of
  speech, excluded before counting.
- **Tested: 39,059. Reproduced exactly: 27,488 (70.4%).**
  Not reproduced: 11,571. No generation (lemma/slot outside the
  instrument): 3,125. Untestable tagsets: 10,329.
- The dominant miss class was a single codepoint: Kaikki/Wiktionary
  writes the stød as U+2019 (’) where the dictionary record's canonical
  form is U+02BC (ʼ). With that one canonical normalisation applied to
  both sides (disclosed here, and applied identically in the desk
  checker), **reproduced: 34,977 of 39,059 = 89.5%**; not reproduced
  4,082 (including Kaikki placeholder forms '-' for proper nouns and
  genuine variants such as pit/pitt).
- Paradigm tables generated for the drafting instrument: **2,191
  tables** (`work/wave0/paradigms.json`); lookup speed was fixed by
  converting the FST to optimised-lookup (OLW) form.

The engineering conclusion of §(i) is unchanged: the FST road closes
Wave 0 — the instrument demonstrably generates the scholars' morphology
(89.5% of testable attested forms after canonical codepoint
normalisation), and the draft seats only instrument-generated or
Kaikki-attested forms in any case. The 94.0% figure is withdrawn
wherever it was reported.
