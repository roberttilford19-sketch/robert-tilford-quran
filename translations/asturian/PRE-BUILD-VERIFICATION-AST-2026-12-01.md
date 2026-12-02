# PRE-BUILD VERIFICATION — Asturian (ast) Quran Draft
Date: 2026-12-01 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-asturian/

Required by the source gate (ASTURIAN-SOURCE-GATE-2026-11-30.md §3 caveat
and §8 reservations 5–6): each of the 17 faith-set headwords verified
directly in DALLA and Wiktionary/Kaikki before building, and any term
failing re-graded. Method: the Kaikki.org Asturian dump (English
Wiktionary / wiktextract, CC BY-SA; 35,223 entries, downloaded 2026-12-01
to sources/kaikki-asturian.jsonl; receipt with sha256 in
sources/RECEIPT-kaikki-asturian.txt) was probed by headword and by gloss
search, citation senses only — form-of senses are inflected forms, not
seats. DALLA and DGLA are fact-and-citation only at the gate; no seat in
this build rests on them alone — every fixed seat below is verified in
the lawful bulk base (the dump). Norm seat: the ALLA standard norm,
Central-based, for Asturian proper (ast) only, per Robert's word of
2026-12-01 adopting the gate's recommendation.

## The 17 faith terms, re-graded on verification

| # | Term | Gate grade | Verified ground in the Kaikki dump | Build grade |
|---|------|-----------|-----------------|-------------|
| 1 | God / Allah | Partial | Dump: **Dios**, pos name, gloss "God"; **dios**, pos noun, gloss "god" — citation senses. No distinct Allah form exists; the master carries 0 "Allah" tokens (counted) | God seated Dios; Allah distinction GAP (no tokens) |
| 2 | Prophet | Partial | Dump: **profeta**, pos noun, gloss "prophet (one who speaks by divine inspiration)" | Fully attested — profeta (upgraded from partial) |
| 3 | Messenger / apostle | Partial | Dump: **mensaxeru**, pos noun, gloss "messenger (one who brings messages)"; **apóstol**, pos noun, gloss "apostle (missionary or leader of a mission)". No rasūl distinction shown | Fully attested as forms — mensaxeru, apóstol; rasūl distinction GAP, disclosed |
| 4 | Revelation | Partial | No headword or citation gloss for "revelation" anywhere in the 35,223 entries | **GAP** (re-graded from partial); waḥy distinction GAP with it |
| 5 | Mercy | Fully attested (tradition) | Dump: **gracia**, pos noun, glosses "grace", "mercy", "joke" — "mercy" is a citation gloss | Fully attested — gracia |
| 6 | Judgment | Fully attested (tradition) | Dump: **xuiciu**, pos noun, glosses "judgement", "opinion", "trial; court case" — the seat rests on the dump's British-spelled gloss "judgement" for the master's American-spelled "judgment", one lexeme, disclosed here | Fully attested — xuiciu |
| 7 | Paradise | Fully attested (tradition) | Dump: **paraísu**, pos noun, gloss "paradise" | Fully attested — paraísu |
| 8 | Hell | Fully attested | Dump: **infiernu**, pos noun, gloss "hell" | Fully attested — infiernu |
| 9 | Angel | Fully attested (tradition) | Dump: **ánxel**, pos noun, glosses "angel (messenger from a deity)", "angelfish" | Fully attested — ánxel |
| 10 | Satan | Fully attested (name) | No Asturian form in the dump (no Satanás headword). The master carries "Satan" 55 times, always capitalised | Name rides in master form under device D5; no Asturian form seated |
| 11 | Ritual prayer | Fully attested (general); ṣalāt sense partial | Dump: **oración**, pos noun, gloss "prayer" | Fully attested for prayer — oración; ṣalāt distinction GAP, disclosed |
| 12 | Fasting | Fully attested | Dump: **ayunar**, pos verb, gloss "to fast (to abstain from or eat very little food)"; **ayunu**, pos noun, "fast (period not eating)" | Fully attested — ayunar (verb citation form seats the fasting family under device D2) |
| 13 | Alms / zakat | Partial | Dump: **llimnosa**, pos noun, gloss "alms"; **llimosna**, pos noun, glosses "charity; charitable donation". No zakāt term exists | Fully attested as form — llimnosa; zakāt distinction GAP, disclosed |
| 14 | Pilgrimage / hajj | GAP | Dump: **pelegrinaxe**, pos noun, gloss "pilgrimage"; **pelegrinación**, pos noun, gloss "pilgrimage (religious journey, or one to a sacred place)" — generic pilgrimage IS attested at term level (the gate's scout-level GAP does not stand); ḥajj as the Islamic rite has no attested term | Generic pilgrimage seated — pelegrinaxe (pelegrinación held as the attested alternative, named in the build report); ḥajj distinction GAP (stands) |
| 15 | Resurrection | Fully attested (tradition) | No headword or citation gloss for "resurrection" | **GAP** (re-graded from tradition-level) |
| 16 | Covenant | Fully attested (tradition) | Dump: **conveniu**, pos noun, glosses include "covenant" | Fully attested — conveniu |
| 17 | Worship | Fully attested (tradition) | No citation gloss seating "worship": the only hits are mezquita "mosque (a place of worship for Muslims)" and templu "temple (worship place)" — descriptions, not seats. The gate's DALLA phrase (cultu relixosu) is fact-and-citation only, and the dump's cultu is the adjective "learned" | **GAP** (re-graded from tradition-level) |

**Re-graded faith set: 13 of 17 seated on dump-verified forms (Dios,
profeta, mensaxeru, apóstol, gracia, xuiciu, paraísu, infiernu, ánxel,
oración, ayunar, llimnosa, conveniu, pelegrinaxe — fourteen forms across
thirteen rows, row 3 carrying two); Satan rides the proper-name rule;
3 re-graded to GAP (revelation, resurrection, worship). The
distinction-GAPs stand exactly as the gate held them — Allah, waḥy-sense
revelation, ḥajj, ṣalāt, zakāt — disclosed on the book's face, never
coined.** Also recorded: "faith" itself has no citation gloss anywhere
in the dump (no fe headword), so faith GAPs honestly (66 master tokens);
and "lord" has no gloss hit, so lord GAPs (921 tokens) — the draft's
largest single faith-adjacent GAP.

## Basmalah seats (1:1), each attested or held open

Master 1:1: "In the name of God, the Beneficent, the Merciful."
- en — dump, pos prep., glosses "in", "after".
- nome — dump, pos noun, glosses "name", "noun".
- de — dump, pos prep., gloss "of; from".
- Dios — fixed seat above.
- beneficent — no seat verified: the only gloss hit is altruísta,
  "altruistic (regardful of others; beneficent; unselfish)", whose
  "beneficent" sits inside a parenthetical the build's disclosed gloss
  cleaning removes. Held open: ⟦GAP: beneficent⟧.
- merciful — no headword or citation gloss. Held open: ⟦GAP: merciful⟧.
Seated form: "En nome de Dios, ⟦GAP: beneficent⟧, ⟦GAP: merciful⟧."
No Spanish form (benéfico, misericordioso) was borrowed.

## Everyday core spot confirmation (gate §3 set, against the dump)

Dump-verified: yo "I", tu "you (singular)", nosotros "we (masculine
plural)", quién "who", non "no" (with nun "not, no" seating "not"),
tou "all", munchu "much", dos "two", muyer "woman", home "man, person",
neñu "child, boy", pexe "fish", perru "dog", árbol "tree", fueya "leaf",
agua "water", tierra "earth", nome "name". Two honest exceptions under
the sole-bulk-source rule: unu is an alternative-form entry (of un), so
"one" seats only through the inversion's attested paths; and sol in the
dump is a contraction ("under the, on the") with no noun sense "sun",
so "sun" GAPs (33 tokens) even though the gate's Swadesh list attests
sol — attestation support is not the bulk base, exactly as in the
Mirandese lane (tierra, mar there). Recorded here, not repaired by
borrowing.

## Norm note (carried to the checker)

The dump is Wiktionary data; Asturian ñ and ll are native orthography
(ñ passim; ll alongside the ALLA ḷḷ digraph), not intrusion markers.
The independent checker is tasked to scan the built text for Spanish /
Portuguese intrusion markers (ão, õ) and to report counts, and to hunt
wrong-sense seats token-by-token against the dump's English glosses.
