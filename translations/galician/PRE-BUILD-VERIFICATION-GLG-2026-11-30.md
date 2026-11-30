# PRE-BUILD VERIFICATION — Galician (glg) Quran Draft
Date: 2026-11-30 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-galician/

Required by the source gate (GALICIAN-SOURCE-GATE-2026-11-30.md §3 caveat
and §8 reservation 5): each of the 17 faith-set headwords verified directly
in DRAG and in Wiktionary/Kaikki before building, and any term failing
re-graded. Method: (1) the Kaikki.org Galician dump (English Wiktionary /
wiktextract, CC BY-SA; 212,988 entries, downloaded 2026-11-30 to
sources/kaikki-galician.jsonl) was probed by headword and by gloss search,
citation senses only — form-of senses are inflected forms, not seats
(work/probe_faith.py, work/probe2.py); (2) DRAG (academia.gal, the RAG
dictionary of record) was queried headword-by-headword for the terms the
dump did not verify (work/drag-verify.json). DRAG was used as the house
uses every in-copyright dictionary: an individual attested form and its
gloss as facts, cited — never its wording copied, never systematic
extraction. Norm seat per the launch instruction: RAG/ILG official norm.

## The 17 faith terms, re-graded on verification

| # | Term | Gate grade | Verified ground | Build grade |
|---|------|-----------|-----------------|-------------|
| 1 | God / Allah | Partial | Dump: **Deus**, pos name, gloss "God (in a Christian context)"; also deus "god, deity". No distinct Allah form exists; the master carries 0 "Allah" tokens (counted), so the distinction GAP has no seat to bite on | God seated Deus; Allah distinction GAP (no tokens) |
| 2 | Prophet | Fully attested | Dump: **profeta** "prophet" (also profetisa "prophetess") | Fully attested — profeta |
| 3 | Messenger / apostle | Partial | Dump: **mensaxeiro** "messenger; courier"; **apóstolo** "apostle" — both verified, upgrading the gate's partial. The rasūl/apostle distinction is not in the base | Fully attested as forms — mensaxeiro, apóstolo; distinction disclosed |
| 4 | Revelation | Partial | Dump: only apocalipse "Revelation" (the book). DRAG: **revelación**, "Acción e efecto de revelar" — headword verified. Waḥy sense is a use extension | Seated revelación on DRAG citation (form-by-form fair use, gate §4 method); distinction disclosed |
| 5 | Mercy | Fully attested (tradition) | DRAG: **misericordia**, headword verified (cross-references compaixón, piedade). Dump gloss "mercy" lands on mercé, not confirmed as a DRAG headword by the extraction | Fully attested — misericordia (DRAG citation) |
| 6 | Judgment | Fully attested (tradition) | Dump: **xuízo** "judgement, opinion"; DRAG headword verified | Fully attested — xuízo |
| 7 | Paradise | Fully attested (tradition) | Dump: **paraíso** "paradise, heaven"; DRAG verified | Fully attested — paraíso |
| 8 | Hell | Fully attested (tradition) | Dump: **inferno** "hell"; DRAG verified | Fully attested — inferno |
| 9 | Angel | Fully attested | Dump: **anxo** "angel"; DRAG: "Ser espiritual que, segundo a Biblia e o Corán, é mensaxeiro entre Deus e os homes" | Fully attested — anxo |
| 10 | Satan | Fully attested (name) | Dump: no Satanás (devil → demo, diaño). DRAG extraction: Satanás NOT confirmed as a headword. The master carries "Satan" 55 times, always capitalised | Name rides in master form under device D5; tradition-level grade stands, no Galician form seated |
| 11 | Ritual prayer | Fully attested (general); ṣalāt sense partial | Dump: **oración** "prayer, the act of praying"; DRAG verified | Fully attested — oración; ṣalāt distinction held open, disclosed |
| 12 | Fasting | Fully attested (tradition) | Dump: **xaxún** "fast, fasting (abstention from food)"; DRAG verified | Fully attested — xaxún |
| 13 | Alms / zakat | Partial | Dump: **esmola** "alms, almsgiving"; DRAG verified ("SINÓNIMO caridade"). No zakāt term exists | Fully attested as form — esmola; zakāt distinction GAP, disclosed |
| 14 | Pilgrimage / hajj | Partial | Dump: **romaxe** "pilgrimage"; DRAG: **peregrinación** verified, its own example being the Muslims' pilgrimage to Mecca. No ḥajj term exists | Fully attested as form — romaxe seated (dump-attested); ḥajj distinction GAP, disclosed |
| 15 | Resurrection | Fully attested (tradition) | Dump: absent. DRAG: **resurrección**, "Dogma segundo o cal... o corpo humano resucitará para unha nova e definitiva vida" — the exact religious sense | Fully attested — resurrección (DRAG citation) |
| 16 | Covenant | Fully attested (tradition) | Dump: **avinza** "settlement, deal; agreement, covenant"; **convenio** "agreement, covenant" — dump-verified, upgrading the tradition-level grade. DRAG avinza verified | Fully attested — avinza |
| 17 | Worship | Fully attested | Dump: **adoración** "adoration, worship" | Fully attested — adoración |

**Re-graded faith set: 16 of 17 seated on verified forms (13 dump-verified,
3 on DRAG citation: revelación, misericordia, resurrección); Satan rides
the proper-name rule. The four distinction-GAPs stand exactly as the gate
held them — Allah, ṣalāt, zakāt, ḥajj as distinctions — disclosed on the
book's face, never coined.**

## Basmalah seats (1:1), each attested

Master 1:1: "In the name of God, the Beneficent, the Merciful."
- en — dump, pos prep., gloss "in".
- nome — dump, gloss "name".
- de — dump, pos prep., gloss "of; from".
- Deus — fixed seat above.
- bondadoso (Beneficent) — dump gloss search for beneficent/compassionate/
  gracious adjectives: none. DRAG: **bondadoso**, adjective, verified
  ("sempre fai todo o que pode polos demais" — beneficence in use).
- clemente (Merciful) — dump: no merciful adjective (misericordioso absent
  from the dump and NOT confirmed as a DRAG headword). DRAG: **clemente**,
  adjective, verified ("Un tribunal clemente" — a merciful court).
Seated form: "En nome de Deus, bondadoso, clemente." Both epithet seats
rest on DRAG citation under the gate's form-by-form fair-use method and
are flagged for the checker and the Audit Wave.

## Further fixed seats grounded in this pass

perdón (forgiveness) — DRAG verified, "Acto e efecto de perdoar";
perdoar (forgive family) — DRAG verified, "Perdoar os pecados";
señor (lord) — dump gloss "lord, master, liege", DRAG headword verified;
templo (temple) — dump "temple", DRAG verified; mesquita (mosque) — dump
"mosque (a place of worship for Muslims)", DRAG "Templo musulmán" (the
gate held no mosque block for Galician, unlike Faroese; the form is
attested, so it seats); escritura (scripture) — dump glossed "writing;
document, deed", the sacred-text sense a disclosed extension, seated as
the Faroese gate seated skriftin; arrepentimento (repentance) — dump
"regret", DRAG religious use verified; sinal (sign) — dump "sign,
portent, omen" (the āya double sense disclosed, not marked); crente
(believer) — dump gloss "believer" (also fiel).

## Norm-mixing caution (carried to the checker)

The bulk base is Wiktionary, which carries reintegrationist spellings
alongside the official norm (the dump itself flags entries "reintegrationist
spelling of..."). All fixed seats above are RAG/ILG official-norm forms.
The independent checker is tasked to scan the built text for
reintegrationist markers (ç, the lh/nh digraphs in place of ll/ñ,
-çom/-çón endings) and report counts; the scan result rides in the pack
note, and any reseat is audit work, not a silent fix.
