# PRE-BUILD VERIFICATION — Lower Sorbian (dsb) Quran Draft
Date: 2026-11-30 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-lower-sorbian/

Required by the source gate (LOWER-SORBIAN-SOURCE-GATE-2026-11-30.md §3
caveat and §7 reservations 2–3): each of the 17 faith-set headwords
verified directly before building, and any term failing re-graded —
GAPs stay open and are never filled by invention or by borrowing from
Upper Sorbian, German or Polish. Method: (1) the Kaikki.org Lower
Sorbian dump (English Wiktionary / wiktextract, CC BY-SA; 3,697
entries, downloaded 2026-11-30 to sources/kaikki-lower-sorbian.jsonl)
was probed by gloss search, citation senses only — form-of senses are
inflected forms, not seats (work/probe_faith.py); (2) the
Deutsch-Niedersorbisches Wörterbuch (DNW, Starosta / Hannusch /
Bartels, Sorbian Institute, dolnoserbski.de) was queried
headword-by-headword in German for every term the dump did not verify
(work/dnw_probe.py, work/dnw_one.py; results in work/dnw-verify.json
and work/dnw-verify2.json). The DNW was used as the house uses every
in-copyright dictionary of record: an individual attested form and its
gloss recorded as facts and cited — never its definitions, examples or
wording copied, never systematic extraction. The DNW's own register
marks (e.g. "lit" = literary) are carried with the forms they mark.

## The 17 faith terms, re-graded on verification

| # | Term | Gate grade | Verified ground | Build grade |
|---|------|-----------|-----------------|-------------|
| 1 | God / Allah distinction | Partial | Dump: **Bog**, pos name, gloss "God"; bog, noun, "god". DNW (Gott): bog "allg", **Bog** "im Monotheismus" — the dictionary of record itself capitalises the monotheistic form. No distinct Allah form exists; the master carries 0 "Allah" tokens (counted), so the distinction GAP has no seat to bite on | God seated Bog; Allah distinction GAP (no tokens) |
| 2 | Prophet | Partial | DNW (Prophet): **profet** m (also profeta; zwěšćelowaŕ) — headword verified, upgrading the gate's partial | Fully attested — profet |
| 3 | Messenger / apostle | Partial | Dump: **pósoł**, glossed "messenger (one who brings messages)", "Apostle (one of the group of twelve…)", "apostle (missionary or leader of a mission)"; DNW (Bote, Apostel) confirms pósoł for both. One form serves both English words; the rasūl/apostle distinction is not in the base | Fully attested as a form — pósoł for both; distinction disclosed |
| 4 | Revelation | Partial | DNW (Offenbarung): **wuzjawjenje** n — headword verified. The waḥy sense is a use extension | Seated wuzjawjenje on DNW citation; distinction disclosed |
| 5 | Mercy | Fully attested | DNW (Barmherzigkeit): **zmilnosć** f (also miłosćiwosć f) | Fully attested — zmilnosć |
| 6 | Judgment | Fully attested (tradition) | DNW (Urteil, legal sense): **wusud** m (also wusuźenje n) — verified directly, upgrading the tradition-level grade | Fully attested — wusud |
| 7 | Paradise | Fully attested (tradition) | DNW (Paradies): **paradiz** m unmarked; **raj** m marked "lit" — raj is the tradition form the gate counted; the unmarked modern form is seated | Fully attested — paradiz (raj recorded) |
| 8 | Hell | Fully attested (tradition) | DNW (Hölle): **hela** f unmarked; pjakło n marked "lit" | Fully attested — hela |
| 9 | Angel | Fully attested (tradition) | DNW (Engel): **janźel** m | Fully attested — janźel |
| 10 | Satan | Fully attested (name) | DNW (Satan): **satan** m — a verified Lower Sorbian headword, not merely a travelling name; seated as a common form on DNW citation (a deliberate difference from the Galician lane, where no form was verified and the name rule carried it) | Fully attested — satan |
| 11 | Ritual prayer | Fully attested (general); ṣalāh sense partial | DNW (Gebet): **módlitwa** f, marked "lit" (the literary-register form; bjatowanje n is the unmarked alternative, recorded). The gate's own attestation was Bible-tradition running text | Fully attested — módlitwa; ṣalāt distinction held open, disclosed |
| 12 | Fasting | Fully attested (tradition) | DNW (Fasten): **spót** m (also spóśenje n) | Fully attested — spót |
| 13 | Alms / zakat | Partial | DNW (Almosen): **wołomužna** f — verified, upgrading the gate's partial. No zakāt term exists | Fully attested as form — wołomužna; zakāt distinction GAP, disclosed |
| 14 | Pilgrimage / hajj | GAP | DNW (Wallfahrt; Pilgerfahrt): **putnikowanje** n — a Lower Sorbian-specific attested form for pilgrimage exists in the dictionary of record, which the scout-level check had not found. Re-graded under the gate's own caveat: the generic form seats; the ḥajj (Islamic-rite) sense remains a distinction GAP, disclosed | Fully attested as form — putnikowanje; ḥajj distinction GAP, disclosed |
| 15 | Resurrection | Fully attested (tradition) | DNW (Auferstehung): **górjejstawanje** n (also zrowastawanje n) | Fully attested — górjejstawanje |
| 16 | Covenant | Fully attested (tradition) | **Fails direct verification.** DNW (Bund, both entries): zwězk (union, federation), walik (bundle), wobšywk (waistband) — no covenant sense. No dump headword is glossed "covenant". Per gate reservation 3, a tradition-level grade that fails direct verification drops | **GAP** — held open; zwězk named as the nearest attested neighbour (union) and NOT seated |
| 17 | Worship | Fully attested | DNW (Anbetung): sense 1 (adoration in prayer) **pśemódlenje** n; sense 2 is idolatry (za-boga-měśe) and is not seated | Fully attested — pśemódlenje |

**Re-graded faith set: 16 of 17 seated on verified forms (2 rows
dump-verified — God, messenger/apostle — and 14 rows on DNW citation);
covenant drops to GAP under the gate's own reservation 3. The four
distinction-GAPs stand as the gate held them — Allah, ṣalāt, zakāt,
ḥajj as distinctions — disclosed on the book's face, never coined.**

## Basmalah seats (1:1), each attested

Master 1:1: "In the name of God, the Beneficent, the Merciful."
Seated form: **"W mjenju Boga, dobrotny, zmilny"** — composed, as the
Galician lane composed its Basmalah, from attested forms in a
grammatical phrase, not generated by rule:
- W mjenju — the DNW Name entry's own attested phrase ("W mjenju
  luda", in the name of the people); mě "name" (DNW: mě, genitive
  mjenja).
- Boga — the attested genitive of Bog, standing in the DNW Gott and
  Gnade entries' text ("Wěrim w … Boga"; "Wóni su Boga wó gnadu
  pšosyli") — cited as a form-fact, as the method allows.
- dobrotny (Beneficent) — DNW (wohltätig): **dobrotny**, adjective,
  headword verified.
- zmilny (Merciful) — DNW (barmherzig): **zmilny** (also miłosćiwy).
Both epithet seats rest on DNW citation and are flagged for the
checker and the Audit Wave.

## Further fixed seats grounded in this pass

lord — kněz (dump gloss "lord"; DNW Herr → kněz, "Bog ten Kněz");
heaven — njebjo (dump gloss "heaven"; DNW Himmel → njebjo);
mosque — mošeja (dump gloss "mosque"; the Lower Sorbian gate made no
mosque ruling, so the attested form seats, as in Galician);
holy — swěty (dump gloss "holy");
forgiveness — wódaśe (DNW Vergebung, sense 1 → wódaśe n);
forgive family — wódaś (DNW vergeben, sense 1 → wódaś, perfective
citation form; the imperfective wódawaś recorded);
grace — gnada (DNW Gnade, religion sense → gnada f; the gate's
Bible-tradition attestation "gnada/gnadu" agrees);
spirit — duch (DNW Geist, sense 1 → duch m);
soul — duša (DNW Seele → duša f);
temple — tempel (DNW Tempel → tempel m; swětnica f recorded);
scripture — pismo (DNW Schrift → pismo n; the entry itself records
that the Bible is called "Bóže pismo" — the sacred sense attested in
the dictionary of record, not stretched from "writing");
repentance — lutosć (DNW Reue → lutosć f; pokuta f, marked "lit",
the church-penance word, recorded);
sign — znamje (DNW Zeichen, sense 1 → znamje n; the āya double sense
disclosed, not marked);
believer(s) — wěrjecy (DNW gläubig → wěrjecy, the unmarked adjective;
the DNW's own example substantivises it — "Som wěrjecy kśesćijan";
wěriwy is marked "lit");
devil — cart (DNW Teufel, sense 1, Religion → cart m).

## Base-size caution (carried to the checker and the pack note)

The licensed bulk base is small: the Kaikki Lower Sorbian extract
holds 3,697 entries (against the Galician lane's 212,988), of which
1,879 carry form-of senses the method does not seat. The gate's
207/207 everyday-core result was evidence from the published Swadesh
list itself, not from this extract; the inversion of this extract
will seat materially fewer English words, and the GAP census will be
correspondingly heavy. That is the honest arithmetic of the licensed
base — the DNW (88,000 lemmas, Institute figure) stands behind the
language, but it is fact-and-citation only and may not be inverted.
The fixed seats above are the gate-sanctioned exception: individual
religious headwords verified one by one in the dictionary of record.
