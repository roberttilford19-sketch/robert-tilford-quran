# BUILD SPEC — Galician (glg) Quran Draft
Date: 2026-11-30 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-galician/

Authority: Front-Door Loop (Robert's ruling, 2026-11-29) plus Robert's
word of 2026-11-30 (04:08 CST) that the desk's recommendation rides on
the next decision points; the 05:00 hourly check's recommendation
launched this lane on its PASS WITH RESERVATIONS gate with the RAG/ILG
official norm as the norm seat. Source gate:
~/workspace/goals/endangered-language-quran-translations/hidden_files/GALICIAN-SOURCE-GATE-2026-11-30.md.
Pre-build verification (the gate's reservation 5, executed):
PRE-BUILD-VERIFICATION-GLG-2026-11-30.md. Landing, when the coordinator
performs it, is DRAFT — NOT PUBLISHED under the Pipeline Landing
Authorization.

## Pipeline (reproducible: `python3 build.py && cp quran-glg.json verses-store.json && python3 gen_docs.py && python3 verify.py`)

1. **Source.** Kaikki.org Galician dictionary dump (English
   Wiktionary/wiktextract), downloaded 2026-11-30 to
   sources/kaikki-galician.jsonl — 212,988 entries, CC BY-SA. Sole bulk
   source. No DRAG bulk use (fact-and-citation only), no Bible text, no
   Portuguese or Spanish borrowing: a form identical in shape to a
   Portuguese/Spanish cognate seats only where the Galician dump itself
   attests it.
2. **Inversion** (build.py `build_dict`). Entries with pos character /
   symbol / punct / name / suffix / prefix / contraction, and multiword
   headwords, are skipped. **pos "num" is NOT skipped** — the Faroese
   build skipped it and produced its "six" defect (repaired there from
   the numeral headword); the lesson is applied here at build time.
   **Form-of senses never yield seats** (the dump is mostly verb
   paradigms: 188,902 of 212,988 entries are verb forms; their glosses
   are paradigmatic, not lexical). Per citation sense, each gloss is
   cleaned: parentheticals removed; paradigm glosses ("inflection of…",
   person/tense descriptions) discarded whole; case glosses split on ";"
   with inflection segments discarded and plain segments kept;
   alternatives split on ","; a leading "to" (verb glosses) and leading
   articles stripped. A single-word alternative is a tier-0 candidate
   for that English word; a word inside a 2–3 word alternative is a
   tier-1 candidate. Per English word the seat chosen is: lowest tier,
   then most frequent candidate, then first listed. Result:
   work/eng2glg.json, 14,032 English seats.
3. **Fixed seats** from the pre-build verification override the
   inversion (see glossary.md): 13 faith seats dump-verified, 3 on DRAG
   citation (revelación, misericordia, resurrección), the Basmalah
   epithet adjectives on DRAG citation (bondadoso, clemente), plus
   perdón/perdoar, señor, templo, mesquita, escritura, arrepentimento,
   sinal, crente on the grounds quoted in the verification record.
4. **Gate GAP blocklist** — salat, zakat, aya, kufr, kafir — is removed
   from the seat dictionary; those master words would render as
   ⟦GAP: word⟧. Inert in this lane: the master carries 0 tokens of each
   (counted). Mosque is NOT blocked: mesquita is attested in the dump
   and in DRAG, and the Galician gate made no mosque ruling.
5. **Rendering.** Master verses tokenised in master word order. Per
   token, in order: GAP blocklist → GAP marker; closed-class drop list →
   dropped (device D1); exact seat; English lemma fallback (strip
   possessive 's, plural -s/-es, -ed/-d, -ing with e-restoration and
   consonant undoubling, -er/-est — English-side only; the Galician seat
   is always the attested citation form); proper-name rule → master's
   form kept; otherwise ⟦GAP: word⟧. Output verse = seats joined by
   single spaces + final ".".
6. **Proper-name rule.** A token capitalised mid-verse whose lowercase
   form never occurs as a common word anywhere in the master is treated
   as a proper name and kept in the master's form (211 distinct forms;
   1,349 tokens). A hand-curated exclusion list (divine epithets and
   common nouns this master always capitalises — beneficent, almighty,
   hereafter, knower, hearer, forgiver, all-knowing, all-hearing,
   all-seeing, praiseworthy, omniscient, omnipotent, observant, maker,
   originator, pardoning, majestic, glorious, forbearing, bounteous,
   relenting, accepter, acceptor, embracing, inferno, woods, easts,
   sustainer, eternal, wise, watchful, responsive, clement) is removed
   from the name set so epithets seat or GAP like common words. "Allah",
   "Quran", "Qur'an" are always kept in the master's form (the master
   carries 0 "Allah" tokens; Satan, 55 tokens always capitalised, rides
   this rule — no Galician Satanás was verified and none was coined).
7. **Basmalah.** Verse 1:1 is seated as a fixed form (see glossary.md);
   the master carries no surah-opening Basmalah except 1:1 and the
   quoted Basmalah inside 27:30, which the ordinary pipeline renders.
   Surah 9 has none, matching the master.

## Devices (all disclosed)

- D1 — Closed-class drop: a, an, the; copula/auxiliaries is, are, was,
  were, be, been, being, am, do, does, did, shall, will, would, can,
  could, may, might, must, should, ought, has, have, had, having. This
  includes the zero-article and zero-copula devices. 22,326 tokens
  dropped.
- D2 — Citation forms only: no inflection is generated; number, tense
  and case of the master are not reproduced in Galician (e.g. the fixed
  seat for "believers" is the singular citation form crente).
- D3 — Master word order preserved; no reordering, no added words.
- D4 — English lemma fallback (step 5) for seat lookup only.
- D5 — Proper names kept in master form (step 6).

## Verification (verify.py, run 2026-11-30: PASS)

Seat count 6,236 = master; seat-set equality; per-surah grid equality;
verses-store.json = quran-glg.json = quran-glg.txt content; no empty
seats; no "redacted"; GAP brackets balanced in every verse; 7,593 GAP
markers counted in the JSON.
