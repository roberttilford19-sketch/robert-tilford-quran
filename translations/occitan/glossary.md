# GLOSSARY — Occitan (oci) Quran Draft
DRAFT — NOT PUBLISHED · 2026-12-03 · Norm: classical orthography (grafia classica) on a Lengadocian reference base, as ruled · Distinction seats (Allah, ṣalāt, zakāt, ḥajj, rasūl) held open as GAP on the face of the manuscript

## Fixed seats (verified in PRE-BUILD-VERIFICATION-OCI-2026-12-03.md; used exactly, overriding the Kaikki inversion)

Ground: **D** = Kaikki/Wiktionary dump headword and gloss; **A** =
Apertium oci–cat bidix lemma with its Catalan equivalent (GPL);
**G** = source gate record (2026-11-30, source named at the point of
the claim); **B** = Brun, *Lexic occitan medieval*.

| English | Occitan | Ground |
|---|---|---|
| God | Dieu | G — Wiktionary *Deus* descendants, "Occitan: Dieu". Dump variant *Diu* (name-pos, gloss "God") held here, not seated |
| prophet(s) | profèta | A — lemma ↔ Catalan *profeta* |
| messenger(s) | messatgièr | A — lemma ↔ Catalan *missatger*. Generic messenger only; the rasūl distinction GAPs |
| revelation(s) | revelacion | A — lemma ↔ Catalan *revelació* |
| mercy | misericòrdia | G — Wiktionary *mercy* translations; A — lemma ↔ Catalan *misericòrdia* |
| merciful | pietadós | D — headword, sole gloss "merciful" |
| beneficent | benefic | D — headword, sole gloss "beneficent" |
| judgment | jutjament | D — headword, gloss "judgment (justice)" |
| judge (verb) | jutjar | D — headword, gloss "to judge" |
| paradise | paradís | D — headword, gloss "paradise"; A — lemma |
| hell | infèrn | A — lemma ↔ Catalan *infern* |
| angel(s) | àngel | D — headword, gloss "angel". Variant *angèl* (gate's second listing) held here, never mixed into the text |
| devil(s) | diable | A — lemma ↔ Catalan *diable*. Satan is a separate GAP seat (below) |
| prayer(s) | pregària | D — headword, gloss "prayer"; A — lemma. Gate-attested alternative *prèga* held here. The ṣalāt distinction GAPs |
| alms | almòina | D — headword, gloss "alms"; A — lemma. Generic alms only; zakāt GAPs |
| pilgrimage | pelegrinatge | D — headword, gloss "pilgrimage"; A — lemma. Generic only; ḥajj GAPs |
| covenant | aliança | A — lemma ↔ Catalan *aliança* |
| worship(s) | adorar | B — Brun headword (medieval-tier attestation, disclosed) |
| lord | senhor | A — lemma ↔ Catalan *senyor*. The dump's *signour* ("lord; master") is the older dress of the same lexeme, held here |
| name | nom | D — headword, gloss "name" |
| of | de | D — preposition, gloss "of" |
| in | dins | D — headword, glosses "in; inside of" |

## Basmalah (1:1) — seated form and its ground

**dins nom de Dieu, benefic, pietadós** — every word attested in the
tiers above; no GAP marker. Surah 9 has none, matching the master;
27:30's quoted Basmalah renders through the ordinary pipeline.

## GAP seats held open (never coined, never borrowed from French or Catalan)

- **The five distinction seats:** Allah distinct from Dieu (0 master
  tokens), ṣalāt distinct from pregària, zakāt distinct from almòina,
  ḥajj (×7), rasūl distinct from messatgièr.
- **Satan — GAP:** ⟦GAP: satan⟧ ×63. No Satan form attested in the
  dump, the bidix, or the gate's open tier. Satan does not ride the
  proper-name rule in this lane.
- **Resurrection — GAP:** ×78. No attested form in any tier checked.
- **Fasting — GAP:** fasting ×7, fast ×14. The Apertium lemma *dejun*
  was refused: the dump's modern gloss for *dejunar* is "to eat
  breakfast" — a wrong-sense seat for the rite.
- **Arabic technical terms — GAP by ruling:** salat, zakat, aya,
  kufr, kafir blocklisted and inert (0 master tokens each).

## Devices

- D1 closed-class drop (articles; copula/auxiliaries) incl. zero
  article and zero copula — full list in BUILD-SPEC.md. Consequence
  named in the model lanes' checks: the imperative "Be" at 19:35
  sits on the drop list.
- D2 citation forms only; no generated inflection.
- D3 master word order; no added words.
- D4 English lemma fallback for lookup only.
- D5 proper names in the master's forms (233 distinct forms in the
  seat computation; 1,031 tokens kept) — Satan excepted, GAP above.
