# BUILD SPEC — Lower Sorbian (dsb) Quran Draft
Date: 2026-11-30 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-lower-sorbian/

Authority: Front-Door Loop (Robert's ruling, 2026-11-29) plus Robert's
word of 2026-11-30 (04:08 CST) that the desk's recommendation rides on
the next decision points; the 06:00 hourly check's recommendation
launched this lane on its PASS WITH RESERVATIONS gate. Source gate:
~/workspace/goals/endangered-language-quran-translations/hidden_files/LOWER-SORBIAN-SOURCE-GATE-2026-11-30.md.
Pre-build verification (the gate's §3 caveat and §7 reservations 2–3,
executed): PRE-BUILD-VERIFICATION-DSB-2026-11-30.md. Landing, when the
coordinator performs it, is DRAFT — NOT PUBLISHED under the Pipeline
Landing Authorization. The gate's licence fence is a build rule here:
the DNW (88,000 lemmas) is fact-and-citation only — seats rest on the
CC BY-SA Kaikki/Wiktionary layer, the CC BY-4.0 Leipzig lists named
at the gate, and public-domain historic sources; the DNW confirms
attestation for individual headwords, exactly as DRAG did for the
Galician lane.

## Pipeline (reproducible: `python3 build.py && cp quran-dsb.json verses-store.json && python3 gen_docs.py && python3 verify.py`)

1. **Source.** Kaikki.org Lower Sorbian dictionary dump (English
   Wiktionary/wiktextract), downloaded 2026-11-30 to
   sources/kaikki-lower-sorbian.jsonl — 3,697 entries, CC BY-SA. Sole
   bulk source. No DNW bulk use (fact-and-citation only), no Bible
   text copied (the 1868 Bible is a public-domain attestation control,
   not a text base; its digitised copies are OCR tracts, per the
   gate), and no Upper Sorbian, German or Polish borrowing: a form
   identical in shape to an hsb/German/Polish cognate seats only where
   a Lower Sorbian source itself attests it.
2. **Inversion** (build.py `build_dict`). Entries with pos character /
   symbol / punct / name / suffix / prefix / contraction, and
   multiword headwords, are skipped. **pos "num" is NOT skipped** —
   the Faroese build skipped it and produced its "six" defect (the
   lesson is applied here at build time, as in Galician). **Form-of
   senses never yield seats** (1,879 of this dump's 3,697 entries
   carry form-of senses; their glosses are paradigmatic, not
   lexical). Per citation sense, each gloss is cleaned:
   parentheticals removed; paradigm glosses discarded whole; case
   glosses split on ";" with inflection segments discarded and plain
   segments kept; alternatives split on ","; a leading "to" (verb
   glosses) and leading articles stripped. A single-word alternative
   is a tier-0 candidate for that English word; a word inside a 2–3
   word alternative is a tier-1 candidate. Per English word the seat
   chosen is: lowest tier, then most frequent candidate, then first
   listed. Result: work/eng2dsb.json, 1,773 English seats.
3. **Fixed seats** from the pre-build verification override the
   inversion (see glossary.md): 2 faith rows dump-verified (God;
   messenger/apostle pósoł), 14 faith rows on DNW citation, plus
   further DNW-cited seats (forgiveness wódaśe, forgive wódaś, grace
   gnada, spirit duch, soul duša, temple tempel, scripture pismo,
   repentance lutosć, sign znamje, believer wěrjecy, devil cart) and
   dump-verified seats (lord kněz, heaven njebjo, mosque mošeja,
   holy swěty). Covenant is NOT seated: it failed direct verification
   and drops to GAP under gate reservation 3.
4. **Gate GAP blocklist** — salat, zakat, aya, kufr, kafir — is
   removed from the seat dictionary; those master words would render
   as ⟦GAP: word⟧. Inert in this lane: the master carries 0 tokens
   of each (counted). Mosque is NOT blocked: mošeja is attested in
   the dump, and the Lower Sorbian gate made no mosque ruling.
5. **Rendering.** Master verses tokenised in master word order. Per
   token, in order: GAP blocklist → GAP marker; closed-class drop
   list → dropped (device D1); exact seat; English lemma fallback
   (strip possessive 's, plural -s/-es, -ed/-d, -ing with
   e-restoration and consonant undoubling, -er/-est — English-side
   only; the Lower Sorbian seat is always the attested citation
   form); proper-name rule → master's form kept; otherwise
   ⟦GAP: word⟧. Output verse = seats joined by single spaces +
   final ".".
6. **Proper-name rule.** A token capitalised mid-verse whose
   lowercase form never occurs as a common word anywhere in the
   master is treated as a proper name and kept in the master's form
   (256 distinct forms; 1,551 tokens — more than the Galician lane's
   211/1,349, because the smaller seat dictionary leaves more
   capitalised tokens to the rule; the checker is tasked to
   scrutinise the surplus). A hand-curated exclusion list (divine
   epithets and common nouns this master always capitalises —
   beneficent, almighty, hereafter, knower, hearer, forgiver,
   all-knowing, all-hearing, all-seeing, praiseworthy, omniscient,
   omnipotent, observant, maker, originator, pardoning, majestic,
   glorious, forbearing, bounteous, relenting, accepter, acceptor,
   embracing, inferno, woods, easts, sustainer, eternal, wise,
   watchful, responsive, clement) is removed from the name set so
   epithets seat or GAP like common words. "Allah", "Quran", "Qur'an"
   are always kept in the master's form (the master carries 0
   "Allah" tokens; Satan does NOT ride this rule in this lane — the
   DNW verifies the headword satan, which is seated as a fixed form).
7. **Basmalah.** Verse 1:1 is seated as a fixed form (see
   glossary.md); the master carries no surah-opening Basmalah except
   1:1 and the quoted Basmalah inside 27:30, which the ordinary
   pipeline renders. Surah 9 has none, matching the master.

## Devices (all disclosed)

- D1 — Closed-class drop: a, an, the; copula/auxiliaries is, are,
  was, were, be, been, being, am, do, does, did, shall, will, would,
  can, could, may, might, must, should, ought, has, have, had,
  having. This includes the zero-article and zero-copula devices.
  22,326 tokens dropped.
- D2 — Citation forms only: no inflection is generated; number,
  tense and case of the master are not reproduced in Lower Sorbian
  (e.g. the fixed seat for "believers" is the citation adjective
  wěrjecy). The one named exception is the fixed Basmalah string,
  composed of forms attested in the DNW (see glossary.md).
- D3 — Master word order preserved; no reordering, no added words.
- D4 — English lemma fallback (step 5) for seat lookup only.
- D5 — Proper names kept in master form (step 6).

## Verification (verify.py, run 2026-11-30: PASS)

Seat count 6,236 = master; seat-set equality; per-surah grid
equality; verses-store.json = quran-dsb.json = quran-dsb.txt content;
no empty seats; no "redacted"; GAP brackets balanced in every verse;
36,779 GAP markers counted in the JSON (pre-repair census).
