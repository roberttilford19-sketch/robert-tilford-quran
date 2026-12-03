# INDEPENDENT CHECKER REPORT — LADIN (lld)

Checker: `work/checker.py`, run 2026-12-03. It imports nothing from
`build.py`; it re-derives the seat dictionary from the raw Kaikki
dump by its own code path and audits the rendered text against the
master. (Independence is of implementation, in the model lanes'
sense: a second derivation and audit, not a second person.)

## Structural checks — all PASS

- Verse seats: **6,236** in `quran-lld.json`, equal to the master;
  seat-set equal; per-surah grid equal (with `verify.py`).
- GAP brackets balanced in every verse; no "redacted" anywhere; no
  empty seats.
- Fixed seats present and exact: god → Die, name → inom, of → de,
  in → te (all four `fixed_ok: true`).
- Faith GAP markers, counted in the rendered text: **satan ×63**
  (the full family — the master's 55 "satan" tokens plus its
  capitalised and possessive forms, which GAP rather than
  name-keep), **resurrection ×78**, **hajj ×7** — each exactly the
  figure the same master produces in every lane. Also: messenger
  ×235, hell ×93, mercy ×140, worship ×136, prayer ×55, prophet
  ×53, paradise ×34, judgment ×30, covenant ×24, angel ×11.

## Wrong-sense gloss-scan

Method: for every seat the build took, the checker reads the seated
headword's own dump glosses; if the English word never appears in
them, the seat is flagged as a candidate. **One candidate** in
1,720 seats:

- **god → Die** (2,568 master tokens) — "NO DUMP ENTRY/GLOSS".
  Adjudicated: this is the lane's fixed seat, taken on the source
  gate's PARTIAL attestation (Gherdëina running text) and disclosed
  as partial on the face. The dump carries no Die headword and no
  gloss mentioning "God" anywhere (probed directly at pre-build).
  The flag is the expected signature of a gate-attested seat that
  lives outside the dump, not an error. **Stands, disclosed.**

## Seat review (the checker's second pass — high-token seats read
## against their glosses by hand)

The gloss-scan cannot catch a seat whose gloss *contains* the
English word in the wrong sense. The top seats by master tokens
were therefore read against their full gloss lists. Twelve
token-verified wrong-sense seats were found and repaired by
tranche (full record: TRANCHE-REPAIR-RECORD-LLD-2026-12-03.md):

- GAPped: it → chetù ("right?; is it?; is it not?" — an
  interrogative tag, not the pronoun); our → Madona ("Madonna, Our
  Lady" — the word sat inside the gloss phrase); book → resserver
  ("to reserve, book") and books → cuntabltà ("bookkeeping");
  sign → sotscriver ("to sign" — the master's sign is the omen,
  not the signature); given → ajache ("because, given that" — the
  conjunction, not the participle); land → fundier ("land",
  attributive adjective only); up → pien ("full up"); clear →
  terjer ("to clear, wipe clean" — the master's clear is
  "evident"); share → aziuner ("stock, share", attributive,
  financial); found → istituir ("to institute, found" — the
  master's dominant sense is the past of *find*); things → lerch
  ("distance between things" — the word sat inside the gloss
  phrase; *things* now renders through the lemma path to cossa,
  "thing, object").
- Reseated on attested alternatives in the same dump: light →
  **lum** ("light", noun — lesier is "light in weight"); place →
  **luega** ("place", noun — meter is the verb "to put, place").

Candidates examined and left standing on the source's own gloss,
each named for the Audit Wave in the flags disclosure: me / us →
ca ("…to me/us" is the gloss's own tail); to → da (a narrow third
sense "to (implying necessity)" stands in the dump beside "from");
you / they / we → se (the dump's gloss lists those translations);
man → berba (a later sense reads "man (adult male)" beside "beard;
uncle"); son → muton ("son, or generically offspring" beside
"ram"); taste → savei (a third sense reads "to taste"); way →
moda (a sense reads "manner, method, way"); except → ora (a sense
reads "except"); say / day → dì (both senses stand in the dump —
a genuine polyseme, not a collision).

Inert seats that never render under the disclosed closed-class
drop, named so they are not mistaken for choices: the → l, a → n,
be → ester, have → avei, do → fé, may → mé, is → chetù.

## Fidelity sample (master → rendered, read clause by clause)

- 1:1 → "te inom de Die, ⟦GAP: beneficent⟧, ⟦GAP: merciful⟧." —
  the Basmalah as specified.
- 1:2 → "⟦GAP: praise⟧ da Die ⟦GAP: lord⟧ de tiera." — praise and
  lord GAP honestly; worlds seats tiera ("earth, soil, ground,
  world").
- 2:2 → "chest ⟦GAP: book⟧ te chel aló nia ⟦GAP: doubt⟧ ⟦GAP:
  guide⟧ per ⟦GAP: righteous⟧." — book GAPs after the tranche,
  as it must: no attested noun seat exists.
- 112:1–4 → "dì ël Die un." / "Die assolut." / "ël ⟦GAP: begets⟧
  ne ⟦GAP: nor⟧ ël ⟦GAP: begotten⟧." / "y aló nia ⟦GAP:
  comparable⟧ da ël." — the short surah reads clean under the
  device.
- 2:255 (first clauses) → "Die aló nia Die ora ël viver sustenir
  nience ⟦GAP: slumber⟧ ⟦GAP: overtakes⟧ ël ⟦GAP: nor⟧ dormir …"
  — word order and seat discipline hold across the long verse.
- 55:13 → "acioche chel de ⟦GAP: your⟧ Lord's ⟦GAP: marvels⟧ se
  ⟦GAP: deny⟧." — the possessive token "Lord's" rides in master
  form under the names rule (the plain form lord GAPs ×921);
  named here so the sample is not mistaken for an inconsistency.

## Verdict

**PASS.** Structure exact; the one gloss-scan candidate is the
disclosed fixed seat; the twelve wrong-sense seats the review
verified were GAPped or reseated on attested forms, the text
rebuilt, and the canonical verify re-run to PASS. Nothing was
repaired past a gate in silence: every change is in the tranche
record, and the candidates left standing are named, with their
grounds, in the flags disclosure.
