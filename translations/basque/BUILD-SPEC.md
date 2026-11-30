# Basque lane — build spec, 2026-11-29

- Lane: Basque (eu / eus, Glottolog basq1248), Euskara Batua
  (Standard Basque, Euskaltzaindia codification from 1968) only.
  No dialect edition in this lane. Latin alphabet. DRAFT — NOT
  PUBLISHED throughout.
- Gate: PASSED 2026-11-29 (BASQUE-SOURCE-GATE-2026-11-29.md,
  Front-Door Loop Rule 2026-11-29). Relied-upon open set:
  public-domain dictionaries by age (Azkue 1905; Van Eys 1873;
  Fabre 1870; Salaberry 1856; Aizkíbel 1883) and the public-domain
  Bible control (Leizarraga 1571; Duvoisin 1859–1865; Uriarte,
  manuscript) for attestation only; Wiktionary CC BY-SA
  (supplementary only); Elhuyar Hiztegi Automatikoak CC BY-SA
  (cross-check only). Fact and citation only, never wording:
  Elhuyar main dictionaries, Orotariko modern edition, Morris,
  Euskalterm. NO reliance: Hiztegi Batua source files and EusWN
  (exact CC variant unverified — Wave 0, see LICENCES.md);
  Navarro-Labourdin repository text not relied upon.
- Master: master-verses.json — Robert's Locked English Master,
  copied from the Evenki lane (sha256
  c9c0228808f847f38c4a91d964ac1cf720c331da5758f98399931c0411b426ab;
  114 surahs / 6,236 verses, order 1:1–114:6).

## Codepoint / orthography seats — FIXED before building (gate §5)

- Batua alphabet: a b d e f g h i j k l m n ñ o p r s t u x z,
  with digraphs dd ll rr ts tx tz treated as single letters in
  Basque ordering. Foreign letters c q v w y occur only in loans
  and proper names.
- ñ written as ñ (U+00F1). Accented vowels only as they occur in
  loans and names. No other diacritics in Batua text.
- Historical/dialectal source forms (Azkue, Van Eys, Leizarraga,
  Duvoisin, Uriarte) are normalised into Batua orthography at
  seating; the original form is preserved in the citation record
  (glossary.md / batch notes) so no normalisation silently
  manufactures a form.
- Arabic proper names: Basque Bible-tradition form where one is
  attested (Adan, Eba, Noe, Abraham, Isaak, Jakob, Jose, Moises,
  Aaron, David, Salomon, Jonas, Jesus, Maria, Gabriel); otherwise
  Arabic-form transliteration into Batua orthography, disclosed
  name by name in batch notes.

## Gate law and fidelity law

- Attested forms only, per gate §5 sources at build time. A form
  no citation supports falls to GAP — never invented.
- GAP policy: the 5 gate GAP seats (alms as zakat; pilgrimage as
  hajj; messenger as rasul distinct from prophet; the Last Day
  as fixed formula; Qur'anic revelation formulae), every seat
  added by the Wave 0 sweep, and any seat failing build-time
  citation are held open as [GAP: <english>] markers, counted
  and disclosed. Explication from attested parts is permitted
  only where disclosed as explication in batch notes.
- FIDELITY LAW: every verse is a full clause-by-clause rendering
  of the English master verse — no clause dropped, no verse
  collapsed to concept tokens. Desk screen before counting a
  batch: exact keys, master order, count 25, no duplicates,
  token-ratio floor 0.35 against the master, GAP census,
  retained-Latin screen (zero Latin outside GAP markers and
  disclosed transliterations/proper names — note Basque is
  Latin-script, so this screen is applied as: no untranslated
  English words outside GAP markers).
- Grain: waves of 75 verses = 3 batches of 25 (W<n>A/B/C), in
  master order, continuing 1:1 → 114:6.
- Output per batch: build-W<n><X>.py producing
  work/batch-W<n><X>.json {"surah:verse": "text"} plus
  work/notes-W<n><X>.md (GAP list, flagged seats, explications).
- After 6,236: merge, canonical verify, shelving pack in pack/
  only. NO landing, NO independent checker run by this lane.
- REPOSITORY SECURITY: no git commands anywhere; nothing copied
  out of ~/workspace/ayah-basque/.

## Six open seats (gate §5) — NOT ruled by this lane

Working choices below are the gate brief's disclosed working
choices where it gives one; every seat is disclosed in batch
notes and the build log, and left unharmonised for Robert's or
a native reviewer's ruling before any landing.

1. God-word (Robert's ruling): WORKING CHOICE — native Jainkoa
   (also Jaungoikoa "the Lord on high"), the attested Bible-
   tradition word, per candidate brief §5 / gate §3. Allah is
   not retained in the working text. Seat OPEN.
2. Prophet/messenger (Robert's ruling): WORKING CHOICE —
   profeta for prophet (nabī); mezulari (ordinary attested
   messenger word) for messenger in ordinary sense; the rasūl
   office distinction is NOT silently manufactured — seats
   where the master stresses the Qur'anic office carry
   [GAP: rasul]. Seat OPEN.
3. Proper-name policy: WORKING CHOICE — Bible-tradition forms
   where attested, Arabic-form transliteration otherwise,
   disclosed name by name. Seat OPEN.
4. "First" wording: no first-ever claim anywhere in the lane;
   ceiling is the bounded dated form "no Basque Qur'an found
   in the catalogues searched" (catalogue sweep still owed).
   Seat OPEN.
5. Checker seat: independent Basque checker who did not build
   the lane — NOT run by this lane; owed before landing.
6. Licence seat: Wave 0 verification outcome recorded in
   LICENCES.md — Hiztegi Batua / EusWN reliance stays barred
   until an exact non-NC/ND variant is verified; lane proceeds
   on the public-domain base alone. Reported, not worked around.
