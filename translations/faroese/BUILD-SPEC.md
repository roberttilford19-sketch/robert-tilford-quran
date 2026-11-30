# BUILD SPEC — Faroese (fao) Quran Draft
Date: 2026-11-30 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-faroese/

Authority: Front-Door Loop (Robert's ruling, 2026-11-29). Source gate:
PASS WITH RESERVATIONS, 2026-11-29
(~/workspace/goals/endangered-language-quran-translations/hidden_files/FAROESE-SOURCE-GATE-2026-11-29.md).
Landing, when the coordinator performs it, is DRAFT — NOT PUBLISHED under
the Pipeline Landing Authorization. This crew did not touch the shelf or git.

## Pipeline (reproducible: `python3 build.py && cp quran-fao.json verses-store.json && python3 gen_docs.py && python3 verify.py`)

1. **Source.** Kaikki.org Faroese dictionary dump (Wiktionary/wiktextract),
   downloaded 2026-11-30 to sources/kaikki-faroese.jsonl — 10,447 entries,
   CC BY-SA. No other bulk source was used. No Sprotin scraping, no Bible
   text, no Icelandic/Danish borrowing.
2. **Inversion** (build.py `build_dict`). For each Kaikki entry (headword =
   citation form; entries with pos character/symbol/punct/name/num and
   multiword headwords skipped), each sense gloss is cleaned: parentheticals
   removed; inflection glosses ("past tense form of X") discarded whole;
   case glosses split on ";" with inflection segments discarded and plain
   segments kept; alternatives split on ","; a leading "to" (verb glosses)
   and leading articles stripped. A single-word alternative is a tier-0
   candidate for that English word; a word inside a 2–3 word alternative is
   a tier-1 candidate. Per English word the seat chosen is: lowest tier,
   then most frequent candidate, then first listed. Result:
   work/eng2fao.json, 6,163 English seats.
3. **Fixed seats** from the gate override the inversion (see glossary.md),
   including the six Christian-register seats, disclosed.
4. **Gate GAP blocklist** — mosque, mosques, salat, zakat, aya, kufr, kafir —
   is removed from the seat dictionary; those master words always render as
   ⟦GAP: word⟧.
5. **Rendering.** Master verses tokenised in master word order. Per token,
   in order: GAP blocklist → GAP marker; closed-class drop list → dropped
   (device D1); exact seat; English lemma fallback (strip possessive 's,
   plural -s/-es, -ed/-d, -ing with e-restoration and consonant undoubling,
   -er/-est — English-side only; the Faroese seat is always the attested
   citation form); proper-name rule → master's form kept; otherwise
   ⟦GAP: word⟧. Output verse = seats joined by single spaces + final ".".
6. **Proper-name rule.** A token capitalised mid-verse whose lowercase form
   never occurs as a common word anywhere in the master is treated as a
   proper name and kept in the master's form (229 distinct forms; 1,409
   tokens). A hand-curated exclusion list (divine epithets and common nouns
   this master always capitalises — beneficent, almighty, hereafter,
   knower, hearer, forgiver, all-knowing, all-hearing, all-seeing,
   praiseworthy, omniscient, omnipotent, observant, maker, originator,
   pardoning, majestic, glorious, forbearing, bounteous, relenting,
   accepter, acceptor, embracing, inferno, woods, easts, sustainer,
   eternal, wise, watchful, responsive, clement) is removed from the name
   set so epithets seat or GAP like common words. "Allah", "Quran",
   "Qur'an" are always kept in the master's form.
7. **Basmalah.** Verse 1:1 is seated as a fixed form (see glossary.md);
   the master carries no surah-opening Basmalah except 1:1 and the quoted
   Basmalah inside 27:30, which the ordinary pipeline renders (27:30 reads
   "…á navn av Guð ⟦GAP: beneficent⟧ ⟦GAP: merciful⟧."). Surah 9 has none,
   matching the master.

## Devices (all disclosed)

- D1 — Closed-class drop: a, an, the; copula/auxiliaries is, are, was,
  were, be, been, being, am, do, does, did, shall, will, would, can, could,
  may, might, must, should, ought, has, have, had, having. This includes
  the zero-copula device. 22,326 tokens dropped.
- D2 — Citation forms only: no inflection is generated; number, tense and
  case of the master are not reproduced in Faroese.
- D3 — Master word order preserved; no reordering, no added words.
- D4 — English lemma fallback (step 5) for seat lookup only.
- D5 — Proper names kept in master form (step 6).

## Verification (verify.py, run 2026-11-30: PASS)

Seat count 6,236 = master; seat-set equality; per-surah grid equality;
verses-store.json = quran-fao.json = quran-fao.txt content; no empty
seats; no "redacted"; GAP brackets balanced in every verse; 15,537 GAP
markers counted in the JSON.
