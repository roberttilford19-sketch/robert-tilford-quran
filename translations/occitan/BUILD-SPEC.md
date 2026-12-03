# BUILD SPEC — Occitan (oci) Quran Draft
Date: 2026-12-03 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-occitan/
Language code: the lane code **oci** (ISO 639-3 oci).

Authority: Front-Door Loop (Robert's ruling, 2026-11-29) and Robert's
word of 2026-12-03 (~07:35 CST — "I give you my word on those. Let's
get these things moving.") opening the bench lanes on the desk
recommendations of record.
Source gate: ~/workspace/goals/endangered-language-quran-translations/hidden_files/OCCITAN-SOURCE-GATE-2026-11-30.md
(PASS WITH RESERVATIONS; its reservations are standing conditions).
Norm seat: **classical orthography (grafia classica) on a Lengadocian
reference base**, as ruled (Robert's word, 2026-12-03, adopting the
gate §5 desk recommendation) — labelled on the book's face as exactly
that, not as a pan-Occitan standard. Landing is DRAFT — NOT
PUBLISHED under the Pipeline Landing Authorization.

## Pipeline (reproducible: `python3 build.py && cp quran-oci.json verses-store.json && python3 gen_docs.py && python3 verify.py`)

1. **Sources.** Kaikki.org Occitan dictionary dump (English
   Wiktionary/wiktextract), downloaded 2026-12-03 to
   sources/kaikki.org-dictionary-Occitan.jsonl — 7,521 entries,
   32,023,246 bytes, sha256 e4db41bd4336ef50817c9d427c5826734e8feb1d65666480ecb15347f0742ea5
   (receipt: sources/RECEIPT-kaikki-occitan.txt), CC BY-SA. Sole bulk
   source. The Apertium oci–cat bidix (GPL; same receipt) is a
   seat-by-seat verification tier for the faith set, not a bulk
   source. Dicodòc and the Rouquette-Larzac Bible are fact-and-
   citation only and no seat rests on their wording (see
   PRE-BUILD-VERIFICATION-OCI-2026-12-03.md and
   LICENCES-RECORDED-2026-12-03.md).
2. **Inversion** (build.py `build_dict`), exactly on the model-lane
   method: pos character / symbol / punct / name / suffix / prefix /
   contraction and multiword headwords skipped; **pos "num" NOT
   skipped**; form-of senses never yield seats; glosses cleaned
   (parentheticals removed, paradigm glosses discarded, case glosses
   split on ";", alternatives split on ",", leading "to"/articles
   stripped); single-word alternative = tier 0, word inside a 2–3 word
   alternative = tier 1; seat = lowest tier, most frequent, first
   listed. Result: work/eng2wa.json, 3,960 English seats.
3. **Fixed seats** from the pre-build verification override the
   inversion (see glossary.md): Dieu, profèta, messatgièr,
   revelacion, misericòrdia, pietadós, benefic, jutjament, jutjar,
   paradís, infèrn, àngel, diable, pregària, almòina, pelegrinatge,
   aliança, adorar, senhor, nom (name), de (of), dins (in).
4. **GAP blocklist** — salat, zakat, aya, kufr, kafir, **satan, hajj,
   resurrection, fasting, fast, allah** — renders as ⟦GAP: word⟧.
   Master counts: satan 55 tokens (63 markers with lemma family),
   hajj 7, resurrection 78, fasting 7, fast 14; salat/zakat/aya/
   kufr/kafir/allah 0 each.
5. **Rendering.** Master verses tokenised in master word order. Per
   token: GAP blocklist → GAP marker; closed-class drop list →
   dropped (device D1); exact seat; English lemma fallback; proper-name
   rule → master's form kept; otherwise ⟦GAP: word⟧. Output = seats
   joined by single spaces + final ".".
6. **Proper-name rule.** As the model lane: capitalised mid-verse
   tokens whose lowercase never occurs as a common word (233 distinct
   forms; 1,031 tokens), with the same hand-curated epithet exclusion
   list. "Allah", "Quran", "Qur'an" always kept in master's form (the
   master carries 0 "Allah" tokens). **Satan is removed from this
   rule** — it GAPs (see 4).
7. **Basmalah.** Verse 1:1 fixed form: "dins nom de Dieu, benefic,
   pietadós" — every word attested in the named tiers (see the
   pre-build verification); no GAP marker. Surah 9 has none, matching
   the master; 27:30's quoted Basmalah renders through the ordinary
   pipeline fully seated ("dins nom de Dieu benefic pietadós").

## Devices (all disclosed)

- D1 — Closed-class drop: a, an, the; copula/auxiliaries is, are, was,
  were, be, been, being, am, do, does, did, shall, will, would, can,
  could, may, might, must, should, ought, has, have, had, having.
  22,326 tokens dropped.
- D2 — Citation forms only: no inflection generated.
- D3 — Master word order preserved; no reordering, no added words.
- D4 — English lemma fallback for seat lookup only.
- D5 — Proper names kept in master form (Satan excepted, GAP seat).

## Verification (verify.py, run 2026-12-03: PASS)

Seat count 6,236 = master; seat-set equality; per-surah grid equality;
verses-store.json = quran-oci.json = quran-oci.txt; no empty seats; no
"redacted"; GAP brackets balanced in every verse; 29,782 GAP markers
counted in the JSON (all from the pipeline; the Basmalah carries
none). Independent checker: CHECKER-REPORT-INDEPENDENT-OCI-2026-12-03.md.
