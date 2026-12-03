# BUILD REPORT — Elfdalian (ovd) Quran Draft
Date: 2026-12-03 · DRAFT — NOT PUBLISHED · Lane: ~/workspace/ayah-elfdalian/
Launch: 2026-12-03, on Robert Tilford's word of that morning (~07:35
CST, "I give you my word on those. Let's get these things moving.")
opening the bench lanes on the desk recommendations of record, under
the Front-Door Loop / Pipeline Landing Authorization. Source gate:
PASS WITH RESERVATIONS (2026-11-29). Norm: Revitalised Late Classical
Elfdalian, Råðdjärum orthography (2005) — ruled, not reopened.

## Pipeline as run

1. Harvest: Kaikki/Wiktionary Elfdalian dump, 464 entries, receipted
   (sources/RECEIPT-kaikki-elfdalian.txt, sha256
   c16c5f46bf46c76a5f5cc676bb44939dcc854177d67a2881f404c31aca1f9007).
2. Pre-build verification (PRE-BUILD-VERIFICATION-OVD-2026-12-03.md):
   the gate's §5 reservations executed — Steensland online reuse
   terms read and recorded (finding: no licence or terms stated;
   in-copyright, consultation/fact/citation only; not used as a
   source); LIBRIS/WorldCat pass on the reported Four Gospels
   (verified in part: the 1989 Gospel of John alone, LIBRIS
   bib/903902; the four-Gospels claim retired as stated; no Bible
   control exists); seat-by-seat attestation pass over the 17-term
   faith set and the 21-item everyday core against the dump, the
   grammar's full text and Wiktionary: God, heaven and gospel seated
   on named attestations; the everyday core 19 of 21; the remaining
   faith seats held GAP. The printed-Steensland pass could not be
   executed from the desk and is carried as an open item.
3. Build (build.py): inversion to 532 English seats; rendering of all
   6,236 master verses in master word order.
4. Canonical verify (verify.py): PASS pre- and post-repair.
5. Independent checker (work/checker.py, imports nothing from
   build.py): PASS WITH ITEMS — structure exact; 12 wrong-sense seat
   items (§6 of its report).
6. Repair tranche under the audit-application standard: 17 seats to
   GAP, 1 reseat (this→isn, grammar table 5.12); diff confined to
   3,823 verses; GAP 52,186 → 59,113.
7. Purple sweep: 505 distinct built tokens, 505 traced, 0 candidates,
   0 inventions — and no Swedish form among them.
8. Docs generated (gen_docs.py): manuscript + flags disclosure with
   the post-repair census recomputed from the landed text.

## Final figures (post-repair, machine-counted)

- Verses: **6,236 of 6,236** = master; seat-set and per-surah grid exact.
- Master tokens 139,631: seated 56,441; dropped closed-class 22,326;
  proper names kept 1,739 (267 distinct forms).
- GAP census: **59,113 markers in 6,208 of 6,236 verses (99.6%);
  5,627 distinct GAP terms; 28 verses carry no marker.**
- Seat dictionary: 515 English seats (post-repair) from 464 Kaikki
  entries, plus the 23 fixed verified mappings (one reseated in repair).
- Blocklist GAP seat in the text: hajj ×7; Satan rides the name rule
  (64 tokens, disclosed); the faith GAP class stands open, first
  messenger ×232 and lord ×921 among the content terms.

## Files

quran-ovd.json / quran-ovd.txt / verses-store.json (identical content),
ayah-companion-manuscript-OVD.md, BUILD-SPEC.md, glossary.md,
PRE-BUILD-VERIFICATION-OVD-2026-12-03.md,
LICENCES-RECORDED-OVD-2026-12-03.md,
FLAGS-AND-GAPS-DISCLOSURE-OVD-2026-12-03.md,
CHECKER-REPORT-INDEPENDENT-OVD-2026-12-03.md,
TRANCHE-REPAIR-RECORD-OVD-2026-12-03.md, PURPLE-SWEEP-2026-12-03.md,
PACK-NOTE.md, README.md, MANIFEST.txt (on the shelf).
