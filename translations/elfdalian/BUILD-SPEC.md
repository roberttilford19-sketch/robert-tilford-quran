# BUILD SPEC — Elfdalian (ovd) Quran Draft
Date: 2026-12-03 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-elfdalian/
Language code: the lane code **ovd** (ISO 639-3 ovd).

Authority: Front-Door Loop (Robert's ruling, 2026-11-29) and Robert's
word of 2026-12-03 (~07:35 CST) opening the bench lanes on the desk
recommendations of record.
Source gate: ~/workspace/goals/endangered-language-quran-translations/hidden_files/ELFDALIAN-SOURCE-GATE-2026-11-29.md
(PASS WITH RESERVATIONS). Norm seat: **Råðdjärum 2005 orthography,
Revitalised Late Classical Elfdalian**, ruled as above. Standing
guard: **silent Swedification** — no Swedish form is seated anywhere;
an unattested seat is GAP. Landing is DRAFT — NOT PUBLISHED under the
Pipeline Landing Authorization.

## Pipeline (reproducible: `python3 build.py && cp quran-ovd.json verses-store.json && python3 gen_docs.py && python3 verify.py`)

1. **Source.** Kaikki.org Elfdalian dictionary dump (English
   Wiktionary/wiktextract), downloaded 2026-12-03 to
   sources/kaikki.org-dictionary-Elfdalian.jsonl — 464 entries,
   782,579 bytes, sha256 c16c5f46bf46c76a5f5cc676bb44939dcc854177d67a2881f404c31aca1f9007
   (receipt: sources/RECEIPT-kaikki-elfdalian.txt), CC BY-SA. Sole
   bulk source. Sapir & Lundgren (2024, CC BY-NC 4.0) is
   fact/paradigm/citation only; Steensland's dictionaries are in
   copyright with online terms unstated and are **not used** (see
   PRE-BUILD-VERIFICATION-OVD-2026-12-03.md and
   LICENCES-RECORDED-OVD-2026-12-03.md).
2. **Inversion** (build.py `build_dict`), exactly on the model-lane
   method: pos character / symbol / punct / name / suffix / prefix /
   contraction and multiword headwords skipped; **pos "num" NOT
   skipped**; form-of senses never yield seats; glosses cleaned
   (parentheticals removed, paradigm glosses discarded, case glosses
   split on ";", alternatives split on ",", leading "to"/articles
   stripped); single-word alternative = tier 0, word inside a 2–3 word
   alternative = tier 1; seat = lowest tier, most frequent, first
   listed. Result: work/eng2ovd.json, 532 English seats pre-repair,
   515 post-repair.
3. **Fixed seats** from the pre-build verification override the
   inversion (see glossary.md): guð, imil, waundjila, duomer, weg,
   truo, dag, fugel, morgun, stienna, syster, i, menn, ųor, iðär,
   diem — 23 mappings.
4. **GAP blocklist** — salat, zakat, aya, kufr, kafir, **hajj** —
   renders as ⟦GAP: word⟧. Master counts: hajj 7; salat/zakat/aya/
   kufr/kafir 0 each. Satan is **not** blocklisted in this lane: it
   rides the proper-name device (see 6), disclosed in the glossary.
5. **Rendering.** Master verses tokenised in master word order. Per
   token: GAP blocklist → GAP marker; closed-class drop list →
   dropped (device D1); exact seat; English lemma fallback; proper-name
   rule → master's form kept; otherwise ⟦GAP: word⟧. Output = seats
   joined by single spaces + final ".".
6. **Proper-name rule.** As the model lane: capitalised mid-verse
   tokens whose lowercase never occurs as a common word (267 distinct
   forms; 1,739 tokens), with the same hand-curated epithet exclusion
   list. "Allah", "Quran", "Qur'an" always kept in master's form (the
   master carries 0 "Allah" tokens).
7. **Basmalah.** Verse 1:1 fixed form: "i ⟦GAP: name⟧ ⟦GAP: of⟧ guð,
   ⟦GAP: beneficent⟧, ⟦GAP: merciful⟧" — i and guð attested per the
   pre-build verification; name, of, beneficent and merciful held
   open. Surah 9 has none, matching the master; 27:30's quoted
   Basmalah renders through the ordinary pipeline with the same
   held-open seats.

## Devices (all disclosed)

- D1 — Closed-class drop: a, an, the; copula/auxiliaries is, are, was,
  were, be, been, being, am, do, does, did, shall, will, would, can,
  could, may, might, must, should, ought, has, have, had, having.
  22,326 tokens dropped.
- D2 — Citation forms only: no inflection generated.
- D3 — Master word order preserved; no reordering, no added words.
- D4 — English lemma fallback for seat lookup only.
- D5 — Proper names kept in master form (Satan included, disclosed).

## Verification (verify.py, post-repair run 2026-12-03: PASS)

Seat count 6,236 = master; seat-set equality; per-surah grid equality;
verses-store.json = quran-ovd.json = quran-ovd.txt; no empty seats; no
"redacted"; GAP brackets balanced in every verse; 59,113 GAP markers
counted in the JSON (59,109 from the pipeline plus the Basmalah's four
held-open seats). Independent checker: CHECKER-REPORT-INDEPENDENT-OVD-2026-12-03.md.
