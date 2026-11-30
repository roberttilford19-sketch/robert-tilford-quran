# TRANCHE REPAIR RECORD — Lower Sorbian (dsb) Quran Draft
Date: 2026-11-30 · DRAFT — NOT PUBLISHED · Coordinator (landing desk)
Basis: CHECKER-REPORT-INDEPENDENT-2026-11-30.md (PASS WITH ITEMS),
items 1–7 applied under the audit-application standard (Robert's
ruling, 2026-11-27): desk-verified findings applied most serious
first, candidates untouched until desk-verified. Companion:
PURPLE-SWEEP-2026-11-30.md (924 distinct built tokens, 924 traced,
0 untraced candidates, 0 inventions).

## Method

work/repair-2026-11-30.py reproduces build.py's token alignment in
memory and asserts exact equality with the pre-repair text at all
6,236 verses before replacing anything, so every change is made at
the rendered element aligned to its master word — never by string
search. Changes are confined to the (master-word family, rendered
form) pairs below. Diff: **5,214 token changes in 3,161 distinct
verses** (work/repair-changes-DSB-2026-11-30.json). Post-repair
verify.py: PASS. Pre-repair state preserved at
work/verses-store-backup-pre-repair-2026-11-30.json,
work/build-stats-pre-repair-2026-11-30.json and
work/FLAGS-DISCLOSURE-PRE-REPAIR-2026-11-30.md.

## Adjudications and repairs (checker item → ruling → change)

1. **of → inženjerski** (checker item 1; 3,503 built tokens, the
   book's third most frequent token; the form's dump gloss is "of,
   relating to, or pertaining to engineers or engineering"). No
   attested citation-form alternative exists in the licensed base —
   Lower Sorbian carries the genitive relation in case, not in a
   seatable preposition this base attests. **Held open as GAP**:
   of → ⟦GAP: of⟧ ×3,501. (The remaining 2 inženjerski tokens render
   the master word "relating" — the form's own gloss territory —
   and stand; see leftovers.)
2. **what → ha** (item 2; ×1,105; ha is the interjection "huh?,
   what?"). The checker named an attested alternative in the dump:
   **co**, pronoun, glossed "what (interrogative)", seating nothing
   else. **Reseated**: what → co ×1,105.
3. **me → wódaj** (item 3; ×416; wódaj is the "excuse me!" /
   "pardon me!" interjection serving the object pronoun, e.g. 12:4,
   40:60). No attested citation-form alternative exists in the base
   (the accusative pronoun lives in form-of senses the method does
   not seat). **Held open as GAP**: me → ⟦GAP: me⟧ ×416.
4. **great → chrust** (item 4; ×62 direct; chrust is the great
   diving beetle). No attested alternative in the dump for the
   "great" sense. **Held open as GAP** across the family: great
   ×62, greater ×27, greatest ×7 → ⟦GAP: …⟧ ×96.
5. **present → bog** (item 5; ×26; bog here is the "Christmas
   present" gift noun serving the temporal adjective, e.g. "the
   present life", 2:86). Desk verification before ruling: the
   family's master senses are the temporal adjective and the verb
   "to present" (2:31, 3:30, 7:106) — the gift sense serves none of
   them, and no attested alternative was verified for any. **Held
   open as GAP** across the family: present ×26, presents ×4,
   presented ×8 → ⟦GAP: …⟧ ×38.
6. **saw → piła** (item 6; ×25; piła is the tool noun serving the
   past tense of "see", found by the checker at 12:4 in the
   fidelity sample). The irregular past cannot reach the seated
   citation verb (see → wiźeś) through the suffix-only lemma
   fallback — the same honest GAP class as Galician's sent/came/
   gave. **Held open as GAP**: saw → ⟦GAP: saw⟧ ×25.
7. **female → Serbowka** (item 7; ×21 direct; Serbowka is "female
   Sorb; Serbian woman or girl" serving generic "female", e.g.
   49:13). Desk verification before ruling: every "female" gloss in
   the dump is a specific female-X noun (female student, female
   teacher, mare, doe…); no generic attested alternative exists.
   **Held open as GAP**: female ×21 and — the same seat through the
   lemma fallback, folded into this item on the repair's own
   leftover diagnostic — females ×12 → ⟦GAP: …⟧ ×33.

## Item 8 — NOT repaired (a method question, carried open)

The name-rule surplus: of the 256 distinct master forms kept under
device D5, the checker flags 103 as common words or epithets rather
than names (319 tokens; the largest is the vocative "o" ×162). The
checker adjudicates this as the disclosed rule operating as
specified — a coordinator exclusion-list decision, not a build
error. Amending the exclusion list is a method amendment, not a
confined reseat; by the Galician precedent (whose two English
epithet keeps, "Unquestionably" and "Well-Experienced", landed as
disclosed open items) the class stands as built, is disclosed in
the pack note with the checker's counts, and is named first among
this volume's Audit Wave items.

## Standing leftovers named by the repair's diagnostic (candidates, not findings — carried to the Audit Wave)

- wódaj still seats the pardon/excuse family (pardon ×16, excuses
  ×10, pardoned ×8, excuse ×6, pardoning ×5, pardons ×4, excused
  ×2, excusing ×1 — 52 tokens): the interjection's own gloss
  territory ("pardon me!"), but as a seat for the forgiveness noun
  and verb it is a candidate of the same shape as item 3. The
  verified forgiveness seats (wódaśe, wódaś) are untouched.
- compared → bog ×3 (the lemma fallback reaching the "compare"
  seat, whose own gloss path the checker did not itemise).
- relating → inženjerski ×2 (item 1's form at its own gloss word).

## Record correction

The epithet exclusion list in build.py carries **33** forms; the
build report first wrote 32. The checker's recount is adopted and
the build report corrected in place with this note as its dated
record. The recomputation with 33 forms yields exactly the 256 kept
name forms the build reported — wording only, no text consequence.

## Census movement

Pre-repair: 36,779 GAP markers in 6,076 verses, 4,745 distinct
terms. Post-repair: **40,888 GAP markers in 6,124 of 6,236 verses,
4,756 distinct terms** (112 verses carry no marker). The +4,109
markers are exactly the six GAP reseats above (3,501 + 416 + 96 +
38 + 25 + 33), counted in work/repair-changes-DSB-2026-11-30.json;
the one reseat to an attested form (what → co ×1,105) moves no
census figure. Top post-repair GAP terms: of 3,501, them 2,218,
not 1,671, those 1,189, him 1,049, said 774, us 451, me 416,
believe 414, upon 279.
