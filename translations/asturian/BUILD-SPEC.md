# BUILD SPEC — Asturian (ast) Quran Draft
Date: 2026-12-01 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-asturian/

Authority: Front-Door Loop (Robert's ruling, 2026-11-29) plus Robert's
word of 2026-12-01 adopting the desk's recommendation for this lane.
Source gate:
~/workspace/goals/endangered-language-quran-translations/hidden_files/ASTURIAN-SOURCE-GATE-2026-11-30.md
(PASS WITH RESERVATIONS). Pre-build verification (the gate's
reservations 5–6, executed): PRE-BUILD-VERIFICATION-AST-2026-12-01.md.
Norm seat (ruled by Robert, 2026-12-01): the ALLA standard norm
(Academia de la Llingua Asturiana), Central-based. Scope: Asturian
proper (ast) ONLY — no Spanish, Leonese or Mirandese form is seated as
Asturian. Landing is DRAFT — NOT PUBLISHED under the Pipeline Landing
Authorization.

## Pipeline (reproducible: `python3 build.py && cp quran-ast.json verses-store.json && python3 gen_docs.py && python3 verify.py`)

1. **Source.** Kaikki.org Asturian dictionary dump (English
   Wiktionary/wiktextract), downloaded 2026-12-01 to
   sources/kaikki-asturian.jsonl — 35,223 entries, 49,032,453 bytes,
   sha256 3a09e9959bc3da5f5af1d8b8c7072e2d7473a40a9dda608a0f930aeeb041bc4a
   (receipt: sources/RECEIPT-kaikki-asturian.txt), CC BY-SA. Sole bulk
   source. DALLA and DGLA are fact-and-citation only and no seat rests
   on them; Apertium (GPL) is named at the gate but was not used as a
   bulk source in this build.
2. **Inversion** (build.py `build_dict`). Entries with pos character /
   symbol / punct / name / suffix / prefix / contraction, and multiword
   headwords, are skipped. **pos "num" is NOT skipped** — the Faroese
   build skipped it and produced its "six" defect; the lesson is
   applied here at build time. **Form-of senses never yield seats.**
   Per citation sense, each gloss is cleaned: parentheticals removed;
   paradigm glosses discarded whole; case glosses split on ";" with
   inflection segments discarded and plain segments kept; alternatives
   split on ","; a leading "to" (verb glosses) and leading articles
   stripped. A single-word alternative is a tier-0 candidate for that
   English word; a word inside a 2–3 word alternative is a tier-1
   candidate. Per English word the seat chosen is: lowest tier, then
   most frequent candidate, then first listed. Result:
   work/eng2ast.json, 6,737 English seats pre-repair (6,734 after the
   repair tranche removed 3 wrong-sense seats).
3. **Fixed seats** from the pre-build verification override the
   inversion (see glossary.md): the fourteen dump-verified faith forms
   — god→Dios, angel(s)→ánxel, prophet(s)→profeta,
   messenger(s)→mensaxeru, apostle(s)→apóstol, mercy→gracia,
   judgment→xuiciu, paradise→paraísu, hell→infiernu,
   prayer(s)→oración, fast/fasting→ayunar, alms→llimnosa,
   covenant→conveniu, pilgrimage→pelegrinaxe. Revelation,
   resurrection and worship re-graded GAP in the verification render
   through the ordinary GAP path.
4. **Gate GAP blocklist** — salat, zakat, aya, kufr, kafir — is removed
   from the seat dictionary; those master words would render as
   ⟦GAP: word⟧. Inert in this lane: the master carries 0 tokens of
   each (counted 2026-12-01).
5. **Rendering.** Master verses tokenised in master word order. Per
   token, in order: GAP blocklist → GAP marker; closed-class drop list
   → dropped (device D1); exact seat; English lemma fallback (strip
   possessive 's, plural -s/-es, -ed/-d, -ing with e-restoration and
   consonant undoubling, -er/-est — English-side only; the Asturian
   seat is always the attested citation form); proper-name rule →
   master's form kept; otherwise ⟦GAP: word⟧. Output verse = seats
   joined by single spaces + final ".".
6. **Proper-name rule.** A token capitalised mid-verse whose lowercase
   form never occurs as a common word anywhere in the master is treated
   as a proper name and kept in the master's form (223 distinct forms;
   1,436 tokens). A hand-curated exclusion list (divine epithets and
   common nouns this master always capitalises — beneficent, almighty,
   hereafter, knower, hearer, forgiver, all-knowing, all-hearing,
   all-seeing, praiseworthy, omniscient, omnipotent, observant, maker,
   originator, pardoning, majestic, glorious, forbearing, bounteous,
   relenting, accepter, acceptor, embracing, inferno, woods, easts,
   sustainer, eternal, wise, watchful, responsive, clement) is removed
   from the name set so epithets seat or GAP like common words.
   "Allah", "Quran", "Qur'an" are always kept in the master's form
   (the master carries 0 "Allah" tokens; Satan, 55 tokens always
   capitalised, rides this rule — no Asturian form was verified and
   none was coined).
7. **Basmalah.** Verse 1:1 is seated as a fixed form (see
   glossary.md): "En nome de Dios, ⟦GAP: beneficent⟧, ⟦GAP: merciful⟧"
   — the two epithets held open as GAP markers, no attested seat
   existing in the base. The master carries no surah-opening Basmalah
   except 1:1 and the quoted Basmalah inside 27:30, which the ordinary
   pipeline renders. Surah 9 has none, matching the master.

## Devices (all disclosed)

- D1 — Closed-class drop: a, an, the; copula/auxiliaries is, are, was,
  were, be, been, being, am, do, does, did, shall, will, would, can,
  could, may, might, must, should, ought, has, have, had, having.
  This includes the zero-article and zero-copula devices. 22,326
  tokens dropped.
- D2 — Citation forms only: no inflection is generated; number, tense
  and case of the master are not reproduced in Asturian (e.g. the
  fixed seat for "angels" is the singular citation form ánxel).
- D3 — Master word order preserved; no reordering, no added words.
- D4 — English lemma fallback (step 5) for seat lookup only.
- D5 — Proper names kept in master form (step 6).

## Verification (verify.py, run 2026-12-01: PASS)

Seat count 6,236 = master; seat-set equality; per-surah grid equality;
verses-store.json = quran-ast.json = quran-ast.txt content; no empty
seats; no "redacted"; GAP brackets balanced in every verse; 20,484 GAP
markers counted in the JSON post-repair (20,482 from the pipeline plus
the Basmalah's two held-open epithets).
