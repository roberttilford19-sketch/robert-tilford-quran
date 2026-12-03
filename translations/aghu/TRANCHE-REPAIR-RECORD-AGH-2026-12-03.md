# TRANCHE REPAIR RECORD — AGHU (ahh)

**One repair tranche was required and was run.** It arose from
the desk's own tier analysis of the seat dictionary, run after
the first build: the inversion takes single-word glosses at
tier 0 and the component words of two-to-three-word glosses at
tier 1, and a tier-1 component is not a sense of the headword.
Fifty-eight English words whose only support was a tier-1
phrase component — or, in one case, a tier-0 gloss in the wrong
sense family — were GAPped:

- **Function words seated from verb phrases** (the gravest
  class): to → kiomu ("about to die", ×3,254 master tokens),
  in → xaime ("be in pain", ×1,930), for → o ("ask for",
  ×1,744), it → ükü (from the gloss artefact "bark.it", ×1,707),
  from → mada ("come from close", ×1,125), on → xabumu ("hair
  on head", ×686), as → mùmu ("as the first", ×542), by → doxo
  ("pass by", ×414), at → wüaxafukũ ("hit at", ×148). No
  preposition or pronoun in this family has an attested Aghu
  seat on this record; each GAPs in full.
- **Verb-phrase components**: down → osü ("go down"), up/get →
  doto ("get up"), away → xo ("go away" — the verb *xo* still
  seats its own word *go*, glossed "go, go away"), into → fũ
  ("put into"), over/something/move → xotaxi ("move over
  something"), about → kiomu, out → õ ("cut out" — the leaf
  homonym, a plain wrong seat), through/cooked → pani ("be
  cooked through"), home → geni ("go back home"), off → afufafi
  ("pull off"), across → onu ("go across"), upside → abumukũ.
- **Noun-phrase components and classifiers**: way → fikitimu
  ("on the way"), kind → ake ("kind of snake"), person →
  xosübã ("young person"), exchange → kutaxamu ("in
  exchange"), bear → fi ("bear fruit" — the name-word seated
  for an unrelated verb), law → imo ("male in law"), pieces →
  sükü ("big shell pieces"), top → musuto ("on top"), sweet →
  kinabe ("sweet yam"), existence → xoni ("come into
  existence"), birth → xaifi ("give birth"), upper →
  bodo-bigi ("upper arm"), lower → kito-baxamgò ("lower leg"),
  pain → xaime ("be in pain"), line → kudepi ("fish line"),
  inner → xato ("inner mouth"), field → kuso-maxiko ("field
  mouse"), cross → babo ("cross beam"), pointed → kiã
  ("pointed bamboo"), palm → sedi ("nippa palm"), gourd →
  ketefio ("penis gourd"), bread → xã ("breadfruit"), plant →
  sibi ("kind of plant"), substance → jaxabogo ("magic
  substance"), adam's → müsobo ("Adam's apple"), brother's →
  oxofe ("mother's brother's child"), sister's → agĩ
  ("sister's son"), around → tü̃ ("belt around waist").
- **A negated gloss seated as its opposite**: want → mũ and
  unwilling → mũ — *mũ* is glossed "not want, stop"; seating it
  for *want* would have reversed the sense. Both GAPped.
- **A wrong sense family at tier 0**: even → tā — *tā* is
  glossed "flat, even; light; wide" (the adjective "level");
  the master's *even* (×103) is the adverb. GAPped.
- **Grammatical abbreviations**: pl → gügu ("2pl") and sg → fe
  ("3sg") — seats built from abbreviation glosses, 0 master
  tokens each. GAPped for cleanliness.

The overrides stand in `work/repair-overrides.json` (`gap`: the
58 words above; `reseat`: none). The build was re-run with the
overrides, the seat dictionary fell from 663 to 604 seats, the
GAP census rose to 81,683 markers, and the canonical verify was
run again on the rebuilt text — PASS — and again on the final
landed text — PASS.

**Near-miss seats left seated, with their grounds, disclosed:**
seats whose headword's own gloss is headed by the English word,
with a narrowing modifier the record itself carries — when/how
→ makumã (the dictionary's own interrogative gloss
"how/where/when"), bring → a-mta ("bring uphill"), turn →
abumukũ ("turn upside down"), put → adofi ("put down"), look →
kidi-mi-iti ("look down"), throw → kusumu ("throw away"), open
→ agifi ("pull open"), draw → saŋge ("raise, draw up"), add →
kukuaxafũ ("add up"), lift → penoto ("lift the head"), twist →
ĩ ("twist a rope"), kill → xomü ("fight/kill" — *kill* is the
dictionary's own alternative gloss), ask → o ("ask for"),
first → mùmu ("in the front; as the first"), end → fume
("outer end"), always → fasikèmu ("whole; for always; truly"),
instead → àbimu ("instead of"), sufficient/similar → xaini,
silent → siŋgi ("be silent"), bent → bubuni ("be bent"),
intercourse → jõ ("have intercourse"), magic → jaxabogo
("magic substance"); and the age-graded kin seats the record's
own system forces — brother → ēxo ("elder brother"), sister →
eni ("elder sister"), orphan → a-giedi ("orphan girl") —
together with animal → oxodü ("edible animal") and ant →
doxosi ("white ant"). Each narrowing is disclosed here and in
the flags disclosure; the Audit Wave may revisit any of them.
