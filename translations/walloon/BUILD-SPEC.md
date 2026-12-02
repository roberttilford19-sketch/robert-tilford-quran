# BUILD SPEC — Walloon (wa) Quran Draft
Date: 2026-12-01 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-walloon/
Language code: the lane code **wa** as launched (ISO 639-1 wa; ISO 639-3 wln).

Authority: Front-Door Loop (Robert's ruling, 2026-11-29) and Robert's
word of 2026-12-01 launching this lane on the desk's recommendation.
Source gate: ~/workspace/goals/endangered-language-quran-translations/hidden_files/WALLOON-SOURCE-GATE-2026-11-30.md
(PASS WITH RESERVATIONS). Norm seat: **rifondou walon**, as ruled in
the gate record. Lane rulings (Robert's word, 2026-12-01): God seated
as **Bon Diu**; Arabic technical terms carried in GAP seats, never
transliterated as if Walloon; the Allah/God distinction stated in the
front matter; spelling follows the rifondou norm. Landing is DRAFT —
NOT PUBLISHED under the Pipeline Landing Authorization.

## Pipeline (reproducible: `python3 build.py && cp quran-wa.json verses-store.json && python3 gen_docs.py && python3 verify.py`)

1. **Source.** Kaikki.org Walloon dictionary dump (English
   Wiktionary/wiktextract), downloaded 2026-12-01 to
   sources/kaikki.org-dictionary-Walloon.jsonl — 2,658 entries,
   3,682,013 bytes, sha256 c6aa979993017cd90abaa130bad159132b241f8e7860816c870ef78a0bc02bd2
   (receipt: sources/RECEIPT-kaikki-walloon.txt), CC BY-SA. Sole bulk
   source. The DTW is an attestation index only (licence unverified at
   the gate); Haust, Remacle beyond the dump layer, the Esplicant motî
   and the 2022 New Testament are fact-and-citation only and no seat
   rests on their wording (see PRE-BUILD-VERIFICATION-WA-2026-12-01.md
   and LICENCES-RECORDED-2026-12-01.md).
2. **Inversion** (build.py `build_dict`), exactly on the Mirandese
   model: pos character / symbol / punct / name / suffix / prefix /
   contraction and multiword headwords skipped; **pos "num" NOT
   skipped**; form-of senses never yield seats; glosses cleaned
   (parentheticals removed, paradigm glosses discarded, case glosses
   split on ";", alternatives split on ",", leading "to"/articles
   stripped); single-word alternative = tier 0, word inside a 2–3 word
   alternative = tier 1; seat = lowest tier, most frequent, first
   listed. Result: work/eng2wa.json, 1,370 English seats pre-repair,
   1,361 post-repair.
3. **Fixed seats** from the pre-build verification override the
   inversion (see glossary.md): Bon Diu, profete, apôte, paradis,
   infier, andje, diåle, priyire, ravicaedje, djudjî, pèlèrinâdje,
   no (name), di (of), dins (in).
4. **GAP blocklist** — salat, zakat, aya, kufr, kafir, **satan, hajj**
   — renders as ⟦GAP: word⟧ by Robert's ruling (Arabic technical terms
   in GAP seats; Satan a GAP seat because the DTW grading found Satan
   as a name NOT FOUND). Master counts: satan 55 tokens (63 markers
   with lemma family), hajj 7; salat/zakat/aya/kufr/kafir 0 each.
5. **Rendering.** Master verses tokenised in master word order. Per
   token: GAP blocklist → GAP marker; closed-class drop list →
   dropped (device D1); exact seat; English lemma fallback; proper-name
   rule → master's form kept; otherwise ⟦GAP: word⟧. Output = seats
   joined by single spaces + final ".".
6. **Proper-name rule.** As the model lane: capitalised mid-verse
   tokens whose lowercase never occurs as a common word (262 distinct
   forms; 1,641 tokens), with the same hand-curated epithet exclusion
   list. "Allah", "Quran", "Qur'an" always kept in master's form (the
   master carries 0 "Allah" tokens). **Satan is removed from this
   rule by the lane ruling** — it GAPs (see 4).
7. **Basmalah.** Verse 1:1 fixed form: "dins no di Bon Diu, ⟦GAP:
   beneficent⟧, ⟦GAP: merciful⟧" — dins, no, di dump-attested; Bon Diu
   the ruled God seat; both epithets held open (mercy is a gate GAP).
   Surah 9 has none, matching the master; 27:30's quoted Basmalah
   renders through the ordinary pipeline with the same two GAPs.

## Devices (all disclosed)

- D1 — Closed-class drop: a, an, the; copula/auxiliaries is, are, was,
  were, be, been, being, am, do, does, did, shall, will, would, can,
  could, may, might, must, should, ought, has, have, had, having.
  22,326 tokens dropped.
- D2 — Citation forms only: no inflection generated.
- D3 — Master word order preserved; no reordering, no added words.
- D4 — English lemma fallback for seat lookup only.
- D5 — Proper names kept in master form (Satan excepted, by ruling).

## Verification (verify.py, post-repair run 2026-12-01: PASS)

Seat count 6,236 = master; seat-set equality; per-surah grid equality;
verses-store.json = quran-wa.json = quran-wa.txt; no empty seats; no
"redacted"; GAP brackets balanced in every verse; 61,395 GAP markers
counted in the JSON (61,393 from the pipeline plus the Basmalah's two
held-open epithets). Independent checker: CHECKER-REPORT-INDEPENDENT-WA-2026-12-01.md.
