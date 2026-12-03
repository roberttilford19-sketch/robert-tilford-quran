# TRANCHE REPAIR RECORD — Arpitan (frp) Quran Draft
Date: 2026-12-03 · DRAFT — NOT PUBLISHED · Applied under the
audit-application standard (Robert, 2026-11-27): the independent
checker's token-verified wrong-sense seats were GAPped or reseated to
attested alternatives; no attested alternative was invented. Overrides
live in work/repair-overrides.json and are applied by build.py.
Diff confined to exactly 5,021 verses (machine-counted against the
pre-repair build, preserved at work/quran-frp-pre-repair.json);
GAP markers 8,723 → 11,720 (+2,997 net; the pronoun/demonstrative
GAPs below account for the rise, offset by the GAP-to-seat reseats).

## GAP reseats (5 seats — wrong sense, no attested alternative for the master's sense)

1. **they→y** — y is the adverb "there" (French y); French ils
   carries no entry in the .dix as parsed. GAP (2,833 markers).
2. **that→ceti** — ceti is a demonstrative pronoun, not the
   complementiser/relative that dominates the master's use. GAP
   (1,190 markers).
3. **among→chiéz** — chiéz (chez) is "at the place of", not "among".
   GAP (278 markers).
4. **she→ceti** — the same demonstrative accident; French elle is
   absent from the .dix as parsed, so no attested feminine subject
   pronoun seat exists in the base. GAP (80 markers).
5. **indeed→ben** — ben is "well/good"; the discourse marker has no
   attested seat (certes yields only an LR phrase in the .dix). GAP
   (73 markers).

## Reseats to attested alternatives (56 seats)

Every reseat form was machine-traced by the checker to a
both-direction pair in the Apertium .dix for the French bridge named
(0 trace failures):

- **Pronouns/possessives:** them→**lor** (eux→lor), their→**lor**
  (leur→lor), he→**il** (il→il), it→**il** (il→il).
- **Function words:** but→**mas** (mais→mas), on→**sur** (sur→sur;
  the bridge had chosen allumé, "lit"), through→**per** (par→per),
  last→**dèrriér** (dernier→dèrriér).
- **Wrong-sense verb/noun seats reseated to the plain pair:**
  become/became→**devenir**, made/did→**fâre** (faire), saw→**vêre**
  (voir; the seat was rèssiér via scier, "to saw wood"), spoke→
  **parlar** (the seat was rè, via rai, "wheel spoke"), close→
  **cllôre** (fermer; the seat was prôcho, "near"), put→**metre**
  (mettre; the seat was passar), answer→**rèpondre** (répondre; the
  seat was the noun rèponsa), touch→**tochiér** (toucher), carry→
  **portar** (porter; the seat was charreyér via véhiculer), fall→
  **chêre** (tomber), fly→**volar** (voler; the seat was mouche, the
  insect), run→**corir** (courir; the seat was veriolar via tourner),
  die→**morir** (mourir), buy→**achetar** (acheter; the seat was
  payér, "to pay"), receive→**recevêr** (recevoir; the seat was
  tochiér via toucher), keep→**gouardar** (garder), leave→**lèssiér**
  (laisser), turn→**veriolar** (tourner), stop→**arrètar** (arrêter),
  begin→**comenciér** (commencer; the seat was uvrir, "to open"),
  descend→**dèscendre** (descendre), exit→**sortir** (sortir),
  win→**gâgnér** (gagner), look→**agouétar** (regarder), ask→
  **demandar** (demander), listen→**acutar** (écouter), hate→
  **hayir** (haïr), end→**fenir** (finir), understand→**comprendre**
  (the bridge had chosen bitter), praise→**louange** (louange; the
  noun seat, on the strength of the dominant collocation "Praise be
  to God"), great→**grant** (grand; the seat was dèxtra via super),
  master→**mêtre** (maître; the seat was mastère via the degree
  sense of "master").
- **Hand lemma-family map (device D4 completed for irregular
  forms):** said→**dére**, sent→**envoyér**, came→**venir**,
  brought→**aportar**, took→**prendre**, heard→**entendre**,
  knew→**cognetre**, went→**alar**, ate→**megiér**, drank→**bêre**,
  slept→**dormir**, men→**homo**, women→**fèna** (the seat was
  bâsco, via a tier-1 gloss accident on "Basque women"),
  children→**enfant** (the seat was engence, via engeance, a
  pejorative "brood").

Post-repair verify.py PASS; the checker's structural recomputation
re-run with identical figures (see its report).
