# BUILD SPEC — Kashubian (csb) Quran Draft
Date: 2026-12-03 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-kashubian/
Language code: the lane code **csb** (ISO 639-3 csb).

Authority: Front-Door Loop (Robert's ruling, 2026-11-29) and Robert's
word of 2026-12-03 (~07:35 CST — "I give you my word on those. Let's
get these things moving.") launching the bench lanes on the desk
recommendations of record.
Source gate: ~/workspace/goals/endangered-language-quran-translations/hidden_files/KASHUBIAN-SOURCE-GATE-2026-11-30.md
(PASS WITH RESERVATIONS; its §7 reservations are standing conditions).
Norm seat: **the 1996 compromise / Kashubian Language Council norm**,
as ruled by Robert on 2026-12-03 adopting the gate §5 desk
expectation. The God/Allah distinction is UNATTESTED (gate §3b row
1): no distinct Allah seat is improvised; the distinction seats
(Allah, ṣalāt, zakāt, ḥajj-as-rite) are held open as GAP and
disclosed. Landing is DRAFT — NOT PUBLISHED under the Pipeline
Landing Authorization.

## Pipeline (reproducible: `python3 build.py && cp quran-csb.json verses-store.json && python3 gen_docs.py && python3 verify.py`)

1. **Source.** Kaikki.org Kashubian dictionary dump (English
   Wiktionary/wiktextract), downloaded 2026-12-03 to
   sources/kaikki.org-dictionary-Kashubian.jsonl — 3,072 entries,
   11,870,286 bytes, sha256 f60a1f42f5d2b0f7b94d601594fb1a74715f168e88995640f303c9f6207af0f2
   (receipt: sources/RECEIPT-kaikki-kashubian.txt), CC BY-SA. Sole
   bulk source. Sychta, Gołąbk, Trepczyk, Labuda, Jeliński & Shulist,
   the Treder Ramułt re-edition (2003), the 2022 Internet Dictionary
   (terms not settled — see the pre-build verification) and every
   modern Bible text are fact-and-citation only; no seat rests on
   their wording (see PRE-BUILD-VERIFICATION-CSB-2026-12-03.md and
   LICENCES-RECORDED-2026-12-03.md).
2. **Inversion** (build.py `build_dict`), exactly on the Walloon
   model: pos character / symbol / punct / name / suffix / prefix /
   contraction and multiword headwords skipped; **pos "num" NOT
   skipped**; form-of senses never yield seats; glosses cleaned
   (parentheticals removed, paradigm glosses discarded, case glosses
   split on ";", alternatives split on ",", leading "to"/articles
   stripped); single-word alternative = tier 0, word inside a 2–3
   word alternative = tier 1; seat = lowest tier, most frequent,
   first listed. Result: work/eng2wa.json, 3,213 English seats
   pre-repair, 3,206 post-repair.
3. **Fixed seats** from the pre-build verification override the
   inversion (see glossary.md): Bóg, apòstół, paradiz, aniół,
   diôbéł, mòdlëtwa, adorowac, miono (name), w (in).
4. **GAP blocklist** — salat, zakat, aya, kufr, kafir, **satan, hajj**
   (ruled/distinction seats) plus the pre-build-verified unattested
   faith seats **prophet, prophets, messenger, messengers,
   revelation, revelations, mercy, merciful, judgment, hell,
   resurrection, covenant, fasting, fast, alms, pilgrimage** —
   renders as ⟦GAP: word⟧. Master counts: satan 55 tokens (63
   markers with lemma family), hajj 7, prophet 53, messenger 232;
   salat/zakat/aya/kufr/kafir/allah 0 each.
5. **Rendering.** Master verses tokenised in master word order. Per
   token: GAP blocklist → GAP marker; closed-class drop list →
   dropped (device D1); exact seat; English lemma fallback; proper-
   name rule → master's form kept; otherwise ⟦GAP: word⟧. Output =
   seats joined by single spaces + final ".".
6. **Proper-name rule.** As the model lane: capitalised mid-verse
   tokens whose lowercase never occurs as a common word (247
   distinct forms; 1,149 tokens), with the same hand-curated epithet
   exclusion list. "Allah", "Quran", "Qur'an" always kept in master's
   form (the master carries 0 "Allah" tokens). **Satan is removed
   from this rule** — it GAPs (see 4), per the gate record (Satan as
   a distinct seat unattested).
7. **Basmalah.** Verse 1:1 fixed form: "W miono Bóg, ⟦GAP:
   beneficent⟧, ⟦GAP: merciful⟧" — w, miono dump-attested; Bóg the
   seated God form; Kashubian marks "of" by genitive inflection,
   which device D2 does not generate, so no "of" seat is improvised;
   both epithets held open (beneficent unattested; mercy a gate GAP,
   merciful's żëwi a tertiary-sense CANDIDATE only). Surah 9 has
   none, matching the master; 27:30's quoted Basmalah renders
   through the ordinary pipeline with the same two GAP epithets.

## Devices (all disclosed)

- D1 — Closed-class drop: a, an, the; copula/auxiliaries is, are, was,
  were, be, been, being, am, do, does, did, shall, will, would, can,
  could, may, might, must, should, ought, has, have, had, having.
  22,326 tokens dropped.
- D2 — Citation forms only: no inflection generated (consequence
  named on the face: the genitive relation English marks with "of"
  has no citation-form seat in Kashubian and GAPs).
- D3 — Master word order preserved; no reordering, no added words.
- D4 — English lemma fallback for seat lookup only.
- D5 — Proper names kept in master form (Satan excepted, per the
  gate record).

## Verification (verify.py, post-repair run 2026-12-03: PASS)

Seat count 6,236 = master (the Locked English Master, SHA-256
54c2ae29f690d0750875b3fa2481c0d7350d065638fd51d462750f7f39d171aa;
master-verses.json carries its verse set, copied from the model
lane); seat-set equality; per-surah grid equality; verses-store.json
= quran-csb.json = quran-csb.txt; no empty seats; no "redacted"; GAP
brackets balanced in every verse; 37,575 GAP markers counted in the
JSON (37,573 from the pipeline plus the Basmalah's two held-open
epithets). Independent checker: CHECKER-REPORT-INDEPENDENT-CSB-2026-12-03.md.
