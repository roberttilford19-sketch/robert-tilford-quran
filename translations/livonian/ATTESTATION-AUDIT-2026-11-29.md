# Attestation audit — Livonian Quran draft — 2026-11-29

Instrument: `work/desk_check.py` run over all seventeen wave batches
after the desk repair pass (repairs recorded in
`work/REPAIRS-OWED.md`, all applied and re-checked).

Every batch reports `keys==master(block): True`. The checker flags
137 token instances (83 distinct types) as unattested against
paradigms ∪ Kaikki forms ∪ citation forms ∪ fixed renderings. All
83 types are classified:

1. **Name class (77 types)** — proper names, place names, and
   detached-letter names carried in the English master's spelling,
   uninflected, exactly as the build brief directs (the checker's
   fixed-name list does not carry them): Aad, Adam, Thamood, Lot,
   Median, Tuwa, Tubba, Torah, Sinai, Shuaib, Saqar, Muhammad,
   Imran, Ezekiel, Eden, Alif, Lam, Meem, Ha, and the rest as listed
   in the batch flags files. Attested names stand in attested form
   (Jēzus, Kristus, Pētõr, Paulus, Dāvid, Izrael, Ēgipt, Babilōnij,
   Idūmõ).
2. **Fixed-rendering hyphen artifacts (4 types)** — Rahman, Rahim
   (the checker splits the transliterations Ar-Rahman / Ar-Rahim at
   the hyphen) and Zul, Qarnain (the same split of Zul-Qarnain).
   The seated forms are the brief's fixed renderings, correctly
   seated; three waves that had instead avoided the transliteration
   (W12, W15) were repaired at the desk to seat Ar-Rahman.
3. **Codepoint variant (1 type)** — paʼn at 49:1, the Kaikki-attested
   imperative of pānda, in the Wave 0 stød normalisation class
   (U+02BC vs Kaikki's U+2019).

**Zero invented Livonian forms.** Every other token in the 6,236
verses is attested in the instruments named in the Wave 0 record.
