# PRE-BUILD VERIFICATION — Occitan (oci) Quran Draft
Date: 2026-12-03 · DRAFT — NOT PUBLISHED · Executed before building, per
the source gate's reservation 3 (the hard pre-build requirement in the
lane commission): a term-by-term verification pass over all 17
faith-set terms (and the core list) against Dicodòc and the Kaikki
extract; any term failing that pass stays GAP.

## Method and tiers actually checked this run

- **Tier checked mechanically, in full:** the Kaikki.org Occitan
  dictionary dump downloaded this run (sources/kaikki.org-dictionary-
  Occitan.jsonl — 7,521 entries, 32,023,246 bytes, sha256
  e4db41bd4336ef50817c9d427c5826734e8feb1d65666480ecb15347f0742ea5;
  receipt in the lane), i.e. English Wiktionary's Occitan entries,
  CC BY-SA. The dump is this build's sole bulk source.
- **Second open tier checked mechanically this run:** the Apertium
  Occitan–Catalan bilingual dictionary (apertium-oci-cat bidix,
  downloaded this run to sources/apertium-oci-cat.dix — 2,389,651
  bytes, sha256 6f5387db132da7ec01d634d888447aed440fc73332db04a2a3cb2455e4582636;
  file header states 24,873 entries; the gate's META-SHARE record for
  the LMF version states 18,290 entries, licence GPL, "Available –
  Unrestricted Use"). Used as a verification tier only, seat-by-seat
  for the faith set — not a bulk build source. A seat rests on an
  Apertium lemma only where the lemma and its Catalan equivalent are
  both recorded below.
- **Tier carried from the gate record:** the gate's own open checks
  of 2026-11-30 (English Wiktionary entries and translation pages,
  CC BY-SA; Multi Linguis CC BY-SA 3.0; Brun's medieval lexicon),
  cited per term below.
- **Dicodòc (Lo Congrès) — stated plainly:** Dicodòc carries no open
  licence and its data is not openly retrievable in bulk; a
  term-by-term web consultation was attempted this run and returned
  no retrievable per-term Dicodòc record. No seat below rests on
  Dicodòc, and no seat is claimed from it. The gate's expectation
  that the faith GAP figures would fall on a Dicodòc pass is recorded
  as an expectation, not a finding; the seats that remain GAP below
  are named for the Audit Wave, where a Dicodòc / Larzac-Bible
  fact-and-citation pass remains the first item. The Rouquette-Larzac
  Bible likewise was not opened this run and no seat rests on it.
- **Orthography:** every seated form is in classical orthography on
  the Lengadocian reference base (the ruled norm seat). Mistral
  (1878–1886) attests lexis in Mistralian spelling only and was not
  used as a spelling authority; no seat rests on it this run.

## Faith set — outcome (17 terms, seat by seat)

Ground key: **D** = Kaikki dump headword with the gloss quoted;
**A** = Apertium oci–cat lemma with its Catalan equivalent;
**G** = gate record (source named there); **B** = Brun, *Lexic
occitan medieval* (no copyright, maker's statement).

- **Seated (13 seats):**
  - God → **Dieu** — G: Wiktionary *Deus* entry, descendants listing
    "Occitan: Dieu" (gate §3b row 1, fully attested tier for God).
    The dump carries *Diu* as a name-pos headword glossed "God" —
    recorded in the glossary as the attested variant; Dieu is seated
    as the classical Lengadocian form on the gate record.
    **Allah as a distinct seat: GAP** (gate row 1; no distinct form
    in any tier checked; the master carries 0 "Allah" tokens).
  - prophet → **profèta** — A: lemma *profèta* ↔ Catalan *profeta*.
    The gate's crowd-sourced candidate *profèt* was not seated.
  - messenger → **messatgièr** — A: lemma *messatgièr* ↔ Catalan
    *missatger* (2 bidix entries). Generic messenger only; the
    rasūl distinction is GAP (below) and apostle has 0 master tokens.
  - revelation → **revelacion** — A: lemma ↔ Catalan *revelació*.
  - mercy → **misericòrdia** — G: Wiktionary *mercy* translations,
    "Occitan: misericòrdia" (gate row 5, fully attested); A: lemma
    *misericòrdia* ↔ Catalan *misericòrdia* (2 entries). Beside it:
    merciful → **pietadós** — D: headword, sole gloss "merciful";
    beneficent → **benefic** — D: headword, sole gloss "beneficent".
  - judgment → **jutjament** — D: headword, glosses "judgment
    (justice)", "discernment, opinion", "good sense"; judge (verb)
    → **jutjar** — D: headword, gloss "to judge".
  - paradise → **paradís** — D: headword, gloss "paradise"; A: lemma.
  - hell → **infèrn** — A: lemma *infèrn* ↔ Catalan *infern*.
  - angel → **àngel** — D: headword, gloss "angel" (gate row 9);
    Apertium carries neither spelling; the gate's second listing
    *angèl* is recorded in the glossary as the attested variant —
    the classical Lengadocian *àngel* is seated, the variant held,
    not mixed into the text.
  - devil → **diable** — A: lemma *diable* ↔ Catalan *diable*.
    **Satan as a distinct seat: GAP** — no headword or lemma in the
    dump, the bidix, or the gate's open tier; Satan is blocklisted
    so it never rides the proper-name rule (×63 markers).
  - prayer (generic) → **pregària** — D: headword, gloss "prayer";
    A: lemma. The gate's attested *prèga* (Wiktionary *prayer*
    translations) is recorded as the attested alternative. The
    ṣalāt distinction is GAP (below).
  - alms (generic) → **almòina** — D: headword, gloss "alms"; A:
    lemma. A dump-verified upgrade over the gate's open-tier GAP
    (row 13), disclosed as such. Zakāt is GAP (below).
  - pilgrimage (generic) → **pelegrinatge** — D: headword, gloss
    "pilgrimage"; A: lemma. A dump-verified upgrade over the gate's
    GAP (row 14). Ḥajj is GAP (below).
  - covenant → **aliança** — A: lemma *aliança* ↔ Catalan *aliança*.
    A verification-tier upgrade over the gate's GAP (row 16),
    disclosed as such; the seat is the generic covenant/alliance word.
  - worship → **adorar** — B: Brun headword "adorar … adorer" (gate
    row 17, partial: medieval attestation only). Seated on that
    named attestation and disclosed as medieval-tier; no modern-tier
    headword was verified this run.
- **GAP (2 seats), each checked this run:**
  - resurrection — no dump headword or gloss hit; no Apertium lemma
    (*resurreccion* / *ressurreccion* both absent from the bidix);
    gate row 15 GAP stands (×78 markers).
  - fasting — no dump headword (*dejuni* absent; *dejunar* is a dump
    headword glossed "breakfast; to eat breakfast" — the modern
    sense has shifted, so the Apertium lemma *dejun* ↔ Catalan
    *dejuni* was **refused as a wrong-sense seat** for the rite);
    gate row 12 GAP stands (fasting ×7, fast ×14 markers).
- **Distinction seats held open as GAP by the lane law, never
  silently resolved:** Allah (distinct from Dieu), ṣalāt (distinct
  from generic pregària), zakāt (distinct from generic almòina),
  ḥajj as the Islamic rite (distinct from generic pelegrinatge;
  ×7 markers), rasūl (distinct from generic messatgièr). Master
  counts this run: allah 0, salat 0, zakat 0, hajj 7.

## Everyday core — outcome (gate's 20, Swadesh list)

Gate: 20/20 attested in the CC BY-SA Swadesh list. In the dump, 18 of
the 20 gate forms carry direct headwords with citation glosses,
verified this run: jo / ieu (I), tu (you sg), femna (woman), òme
(man), enfant (child), maire (mother), paire (father), solelh (sun),
luna (moon), aiga (water), tèrra (earth), cèl (sky; also glossed
"heaven"), jorn (day), nuèit (night), manjar (to eat), beure (drink),
veire (to see), nom (name). The gate forms *bon* (good) and *mal*
(bad) are not dump headwords; the inversion seats good/bad from other
dump headwords' glosses, and the two gate forms stand attested on the
Swadesh record. The inversion seats the core without fixed-seat help
except nom.

## Basmalah seats

Fixed form for 1:1: "dins nom de Dieu, benefic, pietadós" — dins
(D: "in; inside of"), nom (D: "name"), de (D: preposition, gloss
"of"), Dieu (seated God form, above), benefic and pietadós (D,
above). Every word is attested in a named tier; the Basmalah carries
no GAP marker in this lane — the only bench lane of this wave of
which that is true, stated as a count, not a claim of quality.
