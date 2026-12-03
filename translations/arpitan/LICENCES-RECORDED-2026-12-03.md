# LICENCES RECORDED — Arpitan (frp) Quran Draft
Date: 2026-12-03 · Recorded from the source-gate report of 2026-11-30
(ARPITAN-SOURCE-GATE-2026-11-30.md, §§1–2).

## Sources actually used by this build

| Source | Licence | Use in this build |
|---|---|---|
| Apertium `apertium-fra-frp` bilingual dictionary (`apertium-fra-frp.fra-frp.dix`; built from Stich 2003) | GNU GPL-3.0 — **copyleft, disclosed here and in the pack note** | Build base: French→Arpitan pairs (work/fra2frp.json) for the fixed seats and the composed seat layer |
| English Wiktionary via Kaikki.org (wiktextract), kaikki-french.jsonl (404,127 entries; receipt in sources/RECEIPT-sources-frp.txt) | CC BY-SA | Bridge only: inverted to English→French seats (work/eng2fra.json) over the master vocabulary |
| English Wiktionary via Kaikki.org (wiktextract), kaikki-frp.jsonl (2,762 entries; receipt in sources/RECEIPT-sources-frp.txt) | CC BY-SA | Attestation corroboration in the pre-build pass; inverted for the direct seat layer |
| Arpitan Wikipedia | CC BY-SA | Corpus/attestation support at the gate (ORB large usage); not a bulk source in this build |
| Constantin & Désormaux, *Dictionnaire savoyard* (1902) and other pre-1920s local dictionaries | Public domain by age | Attestation support at the gate; no seat rests on their wording in this build |

## Fact-and-citation only / licence-unverified (attested form and source as facts — never the maker's wording, never bulk-extracted)

- Stich (2003), *Dictionnaire des mots de base du francoprovençal*,
  in book form — in copyright (Éditions Le Carré). Used only through
  the GPL-published Apertium data above; the underlying permission
  from Stich and his publisher for that publication is reported in
  the Apertium GSoC 2020 proposal and was not sighted at the gate —
  the limit is carried from gate §2 without change.
- DicoFranPro (Université de Montréal) — no open licence statement
  found; look-up and citation only (headword presence corroboration).
- Glossaire des patois de la Suisse romande — licence NOT FOUND;
  citation only. No seat rests on it in this build.
- Chenal & Vautherin (Valdôtain); FREELANG Savoyard and Valdôtain
  lists; Glosbe — no open licence found. Not used as seats.
- FrancophonIA Hugging Face datasets; Savoyard FLORES+ version —
  licences not verified at the gate. Not used.

**GPL copyleft disclosure:** the Arpitan lexical data derived from
the Apertium fra–frp dictionary is used under the GNU General Public
License v3.0; this draft's seat dictionary (work/eng2frp.json, with
per-seat provenance) is preserved in the lane so the derivation can
be inspected, and any redistribution of the derived lexical data
carries the GPL's terms. Attribution: Arpitan lexical data from the
Apertium project (GPL-3.0) and from Wiktionary contributors via
Kaikki.org (CC BY-SA). The English master is Robert's master of
record. This draft is DRAFT — NOT PUBLISHED.
