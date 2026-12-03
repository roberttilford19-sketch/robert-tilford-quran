# BUILD SPEC — Arpitan / Franco-Provençal (frp) Quran Draft
Date: 2026-12-03 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-arpitan/
Language code: **frp** (ISO 639-3).

Authority: Front-Door Loop (Robert's ruling, 2026-11-29) and Robert's
word of 2026-12-03 ("I give you my word on those. Let's get these
things moving."), adopting the desk recommendation of record.
Source gate: ~/workspace/goals/endangered-language-quran-translations/hidden_files/ARPITAN-SOURCE-GATE-2026-11-30.md
(PASS WITH RESERVATIONS). Norm seat: **ORB large**, ruled by Robert
2026-12-03 on the gate's recommendation — labelled on the book's face
as a chosen system, not "the" Arpitan standard. The five distinction
seats (Allah, ṣalāt, zakāt, ḥajj, rasūl) are GAP as distinctions,
held open and disclosed. Landing is DRAFT — NOT PUBLISHED under the
Pipeline Landing Authorization.

## Pipeline (reproducible: `python3 work/parse_dix2.py && python3 work/stream_french.py < sources/kaikki-french.jsonl && python3 build.py && cp quran-frp.json verses-store.json && python3 gen_docs.py && python3 verify.py`)

1. **Sources** (receipts: sources/RECEIPT-sources-frp.txt):
   - Apertium `apertium-fra-frp.fra-frp.dix` (GPL-3.0; built from
     Stich 2003), 7,425,998 bytes, sha256
     6c5b62672c6055574daf9605fd71cdf690beae69383d9ee34eead8674aee9ea2 —
     parsed to work/fra2frp.json: 60,505 pairs, 50,935 French lemmas.
   - Kaikki French dump (CC BY-SA), 404,127 entries, 592,920,809
     bytes, sha256
     9053b1845fb3e045fa1fbe3f749122fa43e21b49bfa741cadd50255ae6ca0126 —
     inverted to work/eng2fra.json (4,914 English→French seats over
     the master vocabulary), the English bridge the gate's
     French-mediated base requires (gate reservation 7).
   - Kaikki Franco-Provençal dump (CC BY-SA), 2,762 entries,
     4,074,852 bytes, sha256
     5f894d25b47e5059156307f99e2f38b25abade1605d7194caf141a571a0310ec.
   DicoFranPro and the Glossaire des patois de la Suisse romande are
   attestation checks only (fact-and-citation); Stich (2003) in book
   form is never copied; the Gouvert coinages are fenced out.
2. **Seat layers**, precedence fixed > composed > direct:
   (a) 100 FIXED seats from PRE-BUILD-VERIFICATION-FRP-2026-12-03.md;
   (b) COMPOSED seats: eng2fra ∘ fra2frp, the .dix form chosen as the
   first both-direction pair in file order, else first LR, else first
   RL; multiword forms never seat;
   (c) DIRECT seats: inversion of the Kaikki frp dump (Walloon method:
   pos character/symbol/punct/name/suffix/prefix/contraction skipped,
   pos "num" NOT skipped, form-of senses never yield seats, gloss
   cleaning as in the model lane).
   Post-repair seat dictionary: 4,040 seats (100 fixed, 3,482
   composed, 402 direct, 56 repair reseats).
3. **GAP blocklist** — salat, zakat, aya, kufr, kafir, **hajj** —
   renders as ⟦GAP: word⟧. Master counts: hajj 7 tokens; salat /
   zakat / aya / kufr / kafir 0 each (inert).
4. **Rendering.** Master verses tokenised in master word order. Per
   token: GAP blocklist → GAP marker; closed-class drop list →
   dropped (device D1); exact seat; English lemma fallback (D4,
   including the disclosed hand lemma-family map applied in the
   repair tranche for irregular forms: said→say's seat, men→man's,
   women→woman's, children→child's, and the irregular verb pasts);
   proper-name rule → master's form kept; otherwise ⟦GAP: word⟧.
   Output = seats joined by single spaces + final ".".
5. **Proper-name rule.** As the model lane: capitalised mid-verse
   tokens whose lowercase never occurs as a common word (194 distinct
   forms; 1,140 tokens), with the same hand-curated epithet exclusion
   list. "Allah", "Quran", "Qur'an" always kept in master's form (the
   master carries 0 "Allah" tokens). **Satan rides this rule in this
   lane** — the .dix attests Satan as a name (see glossary.md for the
   disclosed difference from the Walloon lane).
6. **Basmalah.** Verse 1:1 fixed form: "dens lo nom de Diô,
   benfesant, misèricordiox" — every word attested in the pre-build
   pass (dens, lo, nom, Diô, benfesant, misèricordiox). Surah 9 has
   none, matching the master; 27:30's quoted Basmalah renders through
   the ordinary pipeline to the same forms.

## Devices (all disclosed)

- D1 — Closed-class drop: a, an, the; copula/auxiliaries is, are, was,
  were, be, been, being, am, do, does, did, shall, will, would, can,
  could, may, might, must, should, ought, has, have, had, having.
  22,326 tokens dropped.
- D2 — Citation forms only: no inflection generated.
- D3 — Master word order preserved; no reordering, no added words.
- D4 — English lemma fallback for seat lookup only, plus the
  disclosed hand lemma-family map for irregular forms (repair record).
- D5 — Proper names kept in master form (Satan included, on the
  .dix attestation recorded in the glossary).

## Verification (verify.py, post-repair run 2026-12-03: PASS)

Seat count 6,236 = master; seat-set equality; per-surah grid
equality; verses-store.json = quran-frp.json = quran-frp.txt;
manuscript = JSON at every seat (checker-recomputed); no empty
seats; no "redacted"; GAP brackets balanced in every verse; 11,720
GAP markers counted in the JSON. Independent checker:
CHECKER-REPORT-INDEPENDENT-FRP-2026-12-03.md. The master pattern in
this lane is the Walloon pattern — the Locked English Master only;
no Arabic seat exists in the lane's master-verses.json, so no
Arabic-equality check applies, and none is claimed.
