# BUILD REPORT — Occitan (oci) Quran Draft
Date: 2026-12-03 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-occitan/
Launch: 2026-12-03, under the Front-Door Loop / Pipeline Landing
Authorization, on Robert's word of 2026-12-03 (~07:35 CST — "I give
you my word on those. Let's get these things moving.") opening the
bench lanes on the desk recommendations of record. Source gate: PASS
WITH RESERVATIONS (2026-11-30). Norm: classical orthography (grafia
classica) on a Lengadocian reference base, as ruled. Lane law: the
five distinction seats (Allah, ṣalāt, zakāt, ḥajj-as-rite, rasūl)
held open as GAP and disclosed; no form silently borrowed from
French or Catalan; Dicodòc and the Larzac Bible fact-and-citation
only, never copied.

## Pipeline as run

1. Harvest: Kaikki/Wiktionary Occitan dump, 7,521 entries,
   receipted (sources/RECEIPT-kaikki-occitan.txt, sha256
   e4db41bd4336ef50817c9d427c5826734e8feb1d65666480ecb15347f0742ea5);
   Apertium oci–cat bidix downloaded as the verification tier (GPL;
   same receipt).
2. Pre-build verification of the gate's faith set and everyday core
   (PRE-BUILD-VERIFICATION-OCI-2026-12-03.md): 13 faith seats fixed
   on attested forms across the dump, the bidix, the gate record and
   Brun; resurrection and fasting held GAP (the *dejun* candidate
   refused as a wrong-sense seat on the dump's modern gloss);
   Dicodòc recorded as not open-checked mechanically, no seat
   resting on it.
3. Build (build.py): inversion to 3,960 English seats; rendering of
   all 6,236 master verses in master word order.
4. Canonical verify (verify.py): PASS.
5. Independent checker (work/checker.py, imports nothing from
   build.py): PASS WITH ITEMS — structure exact; 18 gloss-scan
   candidates, all adjudicated, no wrong-sense seat requiring repair.
6. Repair tranche: none required (TRANCHE-REPAIR-RECORD-OCI-
   2026-12-03.md); landed text = built text.
7. Purple sweep: 1,567 distinct built tokens, 1,552 traced, 15
   candidates adjudicated (master fragments / seat-value words),
   0 inventions.
8. Docs generated (gen_docs.py): manuscript + flags disclosure with
   the census recomputed from the landed text.

## Final figures (machine-counted)

- Verses: **6,236 of 6,236** = master; seat-set and per-surah grid exact.
- Master tokens 139,631: seated 86,476; dropped closed-class 22,326;
  proper names kept 1,031 (233 distinct forms).
- GAP census: **29,782 markers in 5,885 of 6,236 verses (94.4%);
  3,583 distinct GAP terms; 351 verses carry no marker.**
- Seat dictionary: 3,960 English seats from 7,521 Kaikki entries,
  plus the 24 fixed verified mappings.
- Held-open seats in the text: satan ×63, hajj ×7, resurrection ×78,
  fasting family ×21; the five distinction seats open on the face.
- The Basmalah (1:1) is fully seated — no GAP marker — every word
  attested in a named tier.

## Files

quran-oci.json / quran-oci.txt / verses-store.json (identical
content), ayah-companion-manuscript-OCI.md, BUILD-SPEC.md,
glossary.md, PRE-BUILD-VERIFICATION-OCI-2026-12-03.md,
LICENCES-RECORDED-2026-12-03.md,
FLAGS-AND-GAPS-DISCLOSURE-OCI-2026-12-03.md,
CHECKER-REPORT-INDEPENDENT-OCI-2026-12-03.md,
TRANCHE-REPAIR-RECORD-OCI-2026-12-03.md, PURPLE-SWEEP-2026-12-03.md,
PACK-NOTE.md, README.md, MANIFEST.txt (on the shelf).
