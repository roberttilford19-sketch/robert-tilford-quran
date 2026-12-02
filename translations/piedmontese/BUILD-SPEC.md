# BUILD SPEC — Piedmontese (pms) Quran Draft
Date: 2026-12-01 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-piedmontese/

Authority: Front-Door Loop (Robert's ruling, 2026-11-29) and Pipeline
Landing Authorization (2026-11-14); launched by Robert's word of
2026-12-01 adopting the desk's recommendation — the Pacotto–Viglongo /
Brero orthography norm (Turin-based unified koine) — resolving the
precondition that stopped the earlier launch. Source gate:
~/workspace/goals/endangered-language-quran-translations/hidden_files/PIEDMONTESE-SOURCE-GATE-2026-11-30.md
(PASS WITH RESERVATIONS). Pre-build verification:
PRE-BUILD-VERIFICATION-PMS-2026-12-01.md. Scope: Piedmontese proper
(pms) ONLY — no Italian form is seated as Piedmontese. Landing is
DRAFT — NOT PUBLISHED under the Pipeline Landing Authorization.

## Pipeline (reproducible: `python3 build.py && cp quran-pms.json verses-store.json && python3 gen_docs.py && python3 verify.py`)

1. **Source.** Kaikki.org Piedmontese dictionary dump (English
   Wiktionary/wiktextract), downloaded 2026-12-01 to
   sources/kaikki-piedmontese.jsonl — 1,066 entries, sha256
   dfc7f4af84f2f933e03aed05e312d109905457bbded3837e39d23368f711145c
   (receipt: sources/RECEIPT-kaikki-piedmontese.txt), CC BY-SA. Sole
   bulk source.
2. **Inversion** (build.py `build_dict`) — identical method to the
   Mirandese model lane: pos character/symbol/punct/name/suffix/
   prefix/contraction and multiword headwords skipped; pos "num" NOT
   skipped; form-of senses never yield seats; gloss cleaning as in
   the model lane; tier-0 (single-word gloss) preferred over tier-1,
   then most frequent, then first listed. Result: work/eng2pms.json,
   943 English seats.
3. **Fixed seats** from the pre-build verification override the
   inversion (see glossary.md): 18 mappings over 16 faith seats.
4. **Gate GAP blocklist** — salat, zakat, aya, kufr, kafir — removed
   from the seat dictionary; inert in this lane (master carries 0
   tokens of each on the same-master count).
5. **Rendering.** Master verses tokenised in master word order: GAP
   blocklist → GAP marker; closed-class drop list → dropped (D1);
   exact seat; English lemma fallback (D4); proper-name rule →
   master's form kept (D5); otherwise ⟦GAP: word⟧. Output = seats
   joined by single spaces + final ".".
6. **Proper-name rule.** As the model lane: capitalised mid-verse
   tokens whose lowercase form never occurs as a common word (256
   distinct forms; 1,632 tokens), with the same hand-curated epithet
   exclusion list. "Allah", "Quran", "Qur'an" always kept (master
   carries 0 "Allah" tokens). Satan is seated Sàtana by fixed seat,
   overriding the name rule.
7. **Basmalah.** 1:1 fixed form: "An nòm ëd Dé, ⟦GAP: beneficent⟧,
   ⟦GAP: merciful⟧" — epithets held open. Surah 9 has none, matching
   the master.

## Devices (all disclosed)

- D1 — Closed-class drop: a, an, the; is, are, was, were, be, been,
  being, am, do, does, did, shall, will, would, can, could, may,
  might, must, should, ought, has, have, had, having. 22,326 tokens.
- D2 — Citation forms only; no inflection generated.
- D3 — Master word order preserved; no reordering, no added words.
- D4 — English lemma fallback for seat lookup only.
- D5 — Proper names kept in master form.

## Verification (verify.py, run 2026-12-01: PASS)

Seat count 6,236 = master; seat-set equality; per-surah grid equality;
verses-store.json = quran-pms.json = quran-pms.txt content; no empty
seats; no "redacted"; GAP brackets balanced in every verse; 77,257 GAP
markers counted in the JSON (77,255 pipeline-counted plus the
Basmalah's two held-open epithets).
