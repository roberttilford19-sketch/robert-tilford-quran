# CHECKER REPORT (INDEPENDENT) — ACHOLI (ach)

Run 2026-12-03 (`work/checker.py`), on the final text after the
repair tranche. The checker imports nothing from the build; it
re-reads the master, the landed JSON/TXT store and the raw lexicon
by its own code path, recomputes the structure and GAP census, and
gloss-scans every seated pair: a seat is a wrong-sense CANDIDATE
when the English word never appears as a whole word in any gloss
of the seated headword (form-of senses skipped). Candidates are
adjudicated by hand in this report.

## Structure — PASS

- Master seats 6,236 = JSON seats 6,236 = store seats 6,236;
  seat-set equal; per-surah grid equal; store = json.
- First verse: "i nying Lubanga, ⟦GAP: beneficent⟧, ⟦GAP: merciful⟧."
- Empty seats 0; "redacted" 0; GAP bracket imbalance 0.

## GAP census (checker count, the count of record)

- **56,370 markers in 6,187 of 6,236 verses; 4,918 distinct terms.**
- Faith markers, exact: prophet ×53 · mercy ×140 · judgment ×30 ·
  paradise ×34 · angel ×11 · resurrection ×78 · worship ×136 ·
  covenant ×24 · hell ×93 · hajj ×7 · prayer ×55 · satan ×0 ·
  messenger ×0 (the last two seated on the gate's full
  attestation).

## Fixed seats — all verified present

god → Lubanga · name → nying · earth → lobo · man → lacoo ·
woman → dako · child → latin · water → pii · dog → gwok ·
tree → yat · all → ducu · many → mapol · one → acel · two → aryo ·
not → pe · i → an · you → in · heaven → polo · lord → rwot ·
messenger → lakwena · satan → Catan: `fixed_ok` true for every
seat.

## Gloss-scan candidates — 19, all adjudicated

Every candidate is a fixed gate seat, flagged either because the
cross-check lexicon carries no entry for it or because the
lexicon's gloss conflicts with the gate's attestation — exactly
the record the gate itself establishes; each seat rests on the
gate's own attestation (Crazzolara/Okidi-line sources sighted at
the gate: the Bible text and contents opened, the Kyoto field
wordlist, the *Derolok Acoli* front matter, the proverb pages, the
gate word list, the sentence-pair text), cited seat by seat in
PRE-BUILD-VERIFICATION and the glossary:

you → in (4,450 tokens) · god → Lubanga (2,568) · not → pe
(1,671; lexicon gloss "never", the same negation seat) ·
lord → rwot (921) · i → an (661) · earth → lobo (374; lexicon
gloss "country", the same land seat) · all → ducu (247; lexicon
gloss "entire") · messenger → lakwena (232) · heavens → polo
(192; lexicon gloss "heaven") · messengers → lukwena (126) ·
children → litino (113) · women → dako (95; lexicon glosses
"female | woman") · man → lacoo (75) · many → mapol (68) ·
men → coo (62) · satan → Catan (55) · tree → yat (22) ·
child → latin (11) · dog → gwok (5; lexicon gloss "keep", the
verb homonym).

**No lexicon-derived seat was flagged by the gloss-scan.** Four
further lexicon seats were nevertheless GAPped by hand in the
repair tranche, on gate-conflict grounds the gloss-scan cannot
see (the lexicon's own gloss was the conflict): wicked → jok,
ghost → catan, slide → cer, compliance → woro (see the tranche
record). Adjudication: PASS, with the 19 fixed seats disclosed
exactly as above — the same posture as the model lanes' fixed
seats, at larger count because the Acholi cross-check lexicon is
a carrier-assembled stock whose Acholi coverage is thinner and
noisier than the gate's named sources.
