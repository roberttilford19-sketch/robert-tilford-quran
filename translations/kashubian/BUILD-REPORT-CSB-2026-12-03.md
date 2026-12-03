# BUILD REPORT — Kashubian (csb) Quran Draft
Date: 2026-12-03 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-kashubian/
Launch: 2026-12-03, under the Front-Door Loop / Pipeline Landing
Authorization, on Robert's word of 2026-12-03 (~07:35 CST — "I give
you my word on those. Let's get these things moving.") adopting the
desk's recommendation. Source gate: PASS WITH RESERVATIONS
(2026-11-30). Norm: the 1996 compromise / Kashubian Language Council
norm, as ruled. Lane law: the God/Allah distinction UNATTESTED and
held open; distinction seats (Allah, ṣalāt, zakāt, ḥajj-as-rite) GAP
and disclosed; no Polish form seated unless a named Kashubian source
records it as Kashubian.

## Pipeline as run

1. Harvest: Kaikki/Wiktionary Kashubian dump, 3,072 entries,
   receipted (sources/RECEIPT-kaikki-kashubian.txt, sha256
   f60a1f42f5d2b0f7b94d601594fb1a74715f168e88995640f303c9f6207af0f2).
2. Pre-build verification of the gate's faith set and everyday core
   (PRE-BUILD-VERIFICATION-CSB-2026-12-03.md): 6 faith seats fixed on
   attested forms, 1 dump-verified upgrade (worship), pilgrimage
   seated in no part (running-text attestation does not close a
   seat), 9 seats/distinctions held GAP, the 2022 Internet
   Dictionary's terms read-attempted and recorded NOT SETTLED
   (consultation/citation only; not a source for this build).
3. Build (build.py): inversion to 3,213 English seats; rendering of
   all 6,236 master verses in master word order.
4. Canonical verify (verify.py): PASS pre- and post-repair.
5. Independent checker (work/checker.py, imports nothing from
   build.py): PASS WITH ITEMS — structure exact; 12 wrong-sense /
   qualified-seat items (§6 of its report).
6. Repair tranche under the audit-application standard: 7 seats to
   GAP (of, it, say, upon, made, by, any), 5 reseats (man→chłop,
   woman→białka, eat→jesc, hand→rãka, go→jic); diff confined to
   3,820 verses; GAP 30,486 → 37,575.
7. Purple sweep: 1,181 distinct built tokens, 1,167 traced, 14
   candidates adjudicated (master fragments / Basmalah capital),
   0 inventions.
8. Docs generated (gen_docs.py): manuscript + flags disclosure with
   the post-repair census recomputed from the landed text.

## Final figures (post-repair, machine-counted)

- Verses: **6,236 of 6,236** = master; seat-set and per-surah grid exact.
- Master tokens 139,631: seated 78,567; dropped closed-class 22,326;
  proper names kept 1,149 (247 distinct forms).
- GAP census: **37,575 markers in 6,073 of 6,236 verses (97.4%);
  4,003 distinct GAP terms; 163 verses carry no marker.**
- Seat dictionary: 3,206 English seats (post-repair) from 3,072
  Kaikki entries, plus the 13 fixed gate-verified mappings.
- Held-open seats in the text: prophet ×74 (family), messenger ×361
  (family), satan ×63, hell ×93, hajj ×7, of ×3,501; the gate's
  faith GAPs and the four distinction seats open.

## Files

quran-csb.json / quran-csb.txt / verses-store.json (identical
content), ayah-companion-manuscript-CSB.md, BUILD-SPEC.md,
glossary.md, PRE-BUILD-VERIFICATION-CSB-2026-12-03.md,
LICENCES-RECORDED-2026-12-03.md,
FLAGS-AND-GAPS-DISCLOSURE-CSB-2026-12-03.md,
CHECKER-REPORT-INDEPENDENT-CSB-2026-12-03.md,
TRANCHE-REPAIR-RECORD-CSB-2026-12-03.md, PURPLE-SWEEP-2026-12-03.md,
PACK-NOTE.md, README.md, MANIFEST.txt (on the shelf).
