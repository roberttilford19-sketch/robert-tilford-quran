# Dobu Rebuild Lexicon — Report

Lexicon worker output for the Dobu Quran lane rebuild (approved by Robert Tilford, 2026-12-01). The lexicon is attested-only: every value was taken from one of the mandated sources below, and a form found in no source does not appear. The manuscript was not built by this worker.

## Deliverable

- Lexicon: `lexicon-dob-rebuild.json` — **2944 entries** (machine count). Each entry maps a lowercase English key to an object with a `dobu` form and a `src` provenance tag.
- Builder of record: `~/workspace/.tools/dobu/build_lexicon_rebuild.py` (rerunnable; counts in this report are its machine counts).

## Sources

1. **DICT** — Lithgow & Lithgow, *Dobu–English Dictionary* (SIL, rev. June 1998), English–Dobu finder list as parsed in `finder_entries.json` (2,860 raw entries). First listed form seated; alternates logged, not seated.
2. **DICT-MAIN** — the same dictionary's Dobu–English main section (`dobu_entries.json`, 2,349 raw entries), inverted conservatively: first gloss segment (split on `;` then `,`), leading part-of-speech marks and a leading "to " stripped, head word lowercased as the English key, seated only where the finder list had not already seated that key.
3. **NT-NAME** — proper names only, from the verse-aligned Dobu NT / WEB NT pair (`dob_nt_verses.json` / `web_nt_verses.json`, 7,897 Dobu verses). The Dobu NT is © Wycliffe Bible Translators, CC BY-NC-ND 4.0; only individual word forms are cited as attested. No NT sentence or phrase is an entry, apart from the hunt-verified seat phrases carried in the override table.
4. **NT-ATTESTED** — the mandatory seat overrides from the graded hunt record (`DOBU-SOURCE-HUNT-GRADED-2026-12-01.md`), applied last so they override any dictionary seat.

## Entry counts by source (machine counts)

| Source | Entries |
|---|---|
| DICT | 2491 |
| DICT-MAIN | 348 |
| NT-NAME | 41 |
| NT-ATTESTED | 64 |
| **Total** | **2944** |

## Normalization findings

- The letter `q`: **0 occurrences in any Dobu value** in either parsed JSON — the parser had already normalized the dictionary's `q` (glottal stop) to ꞌ (U+A78C), and the finished lexicon was re-verified mechanically: no value contains `q`, and every glottal is written ꞌ. `q` does occur in **84 raw finder headwords**, always in Dobu spillover inside an English head (e.g. `qewa`, `loqaetoo`, `good) boboqana`); those heads were dropped as bad keys or truncated at the spillover token, each logged below.
- Possessive citation suffixes and stem hyphens stripped to the stem: **237 strips**, each logged by name below (e.g. `mewaine-na → mewaine`, `esa-na → esa`, `oo-na → oo`, `tebweu- → tebweu`).
- Trailing punctuation stripped from every value; verified mechanically on the finished file (no value ends in `.,;:`).

## Mandatory overrides as applied (NT-ATTESTED, 64 seats)

Each override replaced the seat shown, or seated a key the dictionary channels had not seated. The full table:

| Key | Seated form | Previous seat (source) |
|---|---|---|
| god | Yaubada | Yaubada (DICT) |
| allah | Yaubada | — (not seated) |
| lord | ꞌInapwana | ꞌinapwana (DICT) |
| spirit | yaluyaluwa | yaluyaluwa (DICT) |
| heaven | galewa | galewa (DICT) |
| earth | baleꞌu | baleꞌu (DICT) |
| man | tai | ꞌinapwana (DICT) |
| men | tomota | ꞌoloto (DICT) |
| people | tomota | tomota (DICT) |
| woman | mewaine | waine (DICT) |
| child | gwama | gwama (DICT) |
| water | bwasi | bwasi (DICT) |
| sun | sinala | sinala (DICT) |
| name | esa | esana (DICT) |
| prophet | palopita | — (not seated) |
| angel | anilose | — (not seated) |
| angels | aniloseyao | — (not seated) |
| satan | Seitani | — (not seated) |
| devil | toona | — (not seated) |
| tempter | toona | — (not seated) |
| mercy | nuwaꞌoleꞌole | ꞌatenuwaꞌoleꞌole (DICT) |
| merciful | nuwaꞌoleꞌole | nuwaꞌoleꞌole (DICT) |
| beneficent | Oboboma Sinabwana | — (not seated) |
| judgment | bwaꞌomatana | — (not seated) |
| judge | loine | — (not seated) |
| law | loina | loina (DICT) |
| kingdom | loina | ꞌebeloina (DICT) |
| worship | bwagobwago | — (not seated) |
| prayer | sidasida | sida (DICT) |
| pray | sidasida | sida (DICT) |
| fasting | edidigula | — (not seated) |
| fast | edidigula | manini (DICT) |
| resurrection | toololimana | — (not seated) |
| forgiveness | nuwatau | — (not seated) |
| forgive | nuwatau | nuwatau (DICT) |
| sin | bubuna toꞌumalina | — (not seated) |
| sins | bubuna toꞌumalidi | — (not seated) |
| sacrifice | taliya | taliya (DICT) |
| priest | totaliya | totaliya (DICT) |
| faith | emisa | yaleyale (DICT) |
| believe | emisa | yala (DICT) |
| believers | toemisao | — (not seated) |
| repent | nuwaꞌebuni | nuwaꞌebuni (DICT) |
| eternal | miyamiya ataya | — (not seated) |
| everlasting | miyamiya ataya | — (not seated) |
| paradise | sena boboꞌana | — (not seated) |
| hell | yaiyai sinabwana | — (not seated) |
| covenant | loina auwauna | — (not seated) |
| alms | ꞌebwayadaita | — (not seated) |
| charity | ꞌebwayadaita | — (not seated) |
| revelation | eꞌitaꞌita | — (not seated) |
| reveal | eꞌita | eꞌitaꞌita (DICT) |
| temple | Anuwa Tabu | — (not seated) |
| sanctuary | Anuwa Tabu | — (not seated) |
| ark | loina ꞌana dedewaga | — (not seated) |
| demons | yaluyaluwa biꞌi | — (not seated) |
| gospel | tetela boboꞌana | — (not seated) |
| be | miya | loe (DICT) |
| is | miya | — (not seated) |
| are | miya | miyami (DICT) |
| was | miya | — (not seated) |
| were | miya | — (not seated) |
| been | miya | — (not seated) |
| being | miya | — (not seated) |

Notes carried with the overrides, as instructed:
- **Basmalah pairing:** beneficent → *Oboboma Sinabwana* and merciful → *nuwaꞌoleꞌole* stand as the master's own attribute pair from the old lane's front matter (*Oboboma Sinabwana / Nuwaꞌoleꞌole*); the pairing is preserved here, with *mercy* also seated *nuwaꞌoleꞌole*.
- **fast collision (flagged as required):** the finder list seats *fast* twice — *manini* (quick) and *edidigula* (religious fasting). The override seats the religious sense, *edidigula*; the adjective sense 'quick' is **not** seated under this key.
- **worship:** one spelling held, *bwagobwago*; the *bwabwago* variant is refused and does not appear.
- **covenant:** seated *loina auwauna*, disclosed as attested only in the qualified compounds *loina auwauna* / *loina kadekadelina*; the rebuild seats the *auwauna* compound.
- **be-family:** *be, is, are, was, were, been, being* all seat the attested staying-word *miya* uniformly; the zero-copula fact belongs to the pack note, not the lexicon, per instructions.

## Refused seats — confirmed absent

- refused seat 'apostle' confirmed absent (never seated)
- refused seat 'hajj' confirmed absent (never seated)
- refused seat 'messenger' removed (had been {'dobu': 'topiliyaleyale', 'src': 'DICT'})
- refused seat 'messengers' confirmed absent (never seated)
- refused seat 'pilgrimage' confirmed absent (never seated)
- The finder's *messenger* form *topiliyaleyale* (graded CANDIDATE, one layer thin) was seated by the dictionary pass and then removed under this rule, so *messenger* GAPs at build.
- Respelled-English pseudo-forms (*spelling, unnoticed, yudgment, paladis, lesullektion, kobenant, wolsip, lebelations, pilglimag, hayy, skliptul, klitelion, sanktualy*): final mechanical sweep of the finished lexicon found **none** present as any value or value token. Two of them had been seated by the old lane (*be → unnoticed*, *is → spelling*); both are replaced by the *miya* override.

## Documented false friends dropped by name

- 'test' -> 'too' dropped: BASE-NOTES records the old lane's English-artefact screen refusing the finder's 'test -> too' seat. 'test' left as a GAP (the old lane's tootoo was a hand seat outside this worker's mandated channels).
- 'king' -> 'gegela' dropped: the dictionary gloss is the compound 'king parrot' (a bird); BASE-NOTES records the old lane's hand-correction of this exact false friend. 'king' left as a GAP; the NT's king-word kini (68 tokens per BASE-NOTES) is outside this worker's mandated channels and is flagged for the coordinator.

## NT proper names (NT-NAME)

Method: for each English name, the aligned verses containing it in the WEB text were collected; a Dobu form was seated only if it co-occurs in at least 3 of those verses, is capitalised in the Dobu text, is not a common Dobu word (its lowercase token count is small against its capitalised count), and reaches presence ≥ 0.6, or presence ≥ 0.4 with precision ≥ 0.5 (precision = share of the form's verses that are name verses), with a precision floor of 0.1. Evidence count = aligned verses where the WEB name and the Dobu form co-occur.

| English name | Dobu form | Evidence (verses) | Aligned verses for the name |
|---|---|---|---|
| Abraham | Ebelaamo | 68 | 71 |
| Isaac | Aisake | 17 | 17 |
| Jacob | Yekobe | 25 | 25 |
| Moses | Mosese | 77 | 79 |
| Aaron | Eloni | 3 | 4 |
| David | Debida | 53 | 53 |
| Solomon | Solomoni | 10 | 10 |
| Saul | Saulo | 23 | 23 |
| Samuel | Samuwela | 3 | 3 |
| Noah | Noa | 8 | 8 |
| Adam | Adama | 7 | 7 |
| Abel | Ebeli | 4 | 4 |
| Cain | Keni | 3 | 3 |
| Judah | Yuda | 7 | 15 |
| Joseph | Yosepa | 31 | 34 |
| Jonah | Yona | 8 | 12 |
| Isaiah | Aisea | 21 | 21 |
| Jeremiah | Yelemaiya | 3 | 3 |
| Elijah | Ilaitiya | 28 | 29 |
| Jesus | Yesu | 891 | 936 |
| John | Yoni | 128 | 133 |
| Peter | Pita | 151 | 157 |
| Paul | Paulo | 135 | 156 |
| Mary | Meli | 45 | 46 |
| Matthew | Madiu | 5 | 5 |
| James | Yemesa | 37 | 38 |
| Andrew | Anidulu | 12 | 12 |
| Philip | Pilipi | 33 | 35 |
| Thomas | Tomasi | 12 | 12 |
| Simon | Saimoni | 68 | 71 |
| Judas | Yudasa | 30 | 30 |
| Herod | Elodi | 41 | 41 |
| Pilate | Pailato | 54 | 54 |
| Israel | Isileli | 70 | 73 |
| Jerusalem | Yelusalema | 125 | 140 |
| Bethlehem | Bedileema | 7 | 7 |
| Nazareth | Nasaleta | 22 | 23 |
| Galilee | Galili | 57 | 64 |
| Egypt | Itipita | 20 | 22 |
| Babylon | Babiloni | 10 | 10 |
| Jordan | Yolidani | 14 | 15 |

Name notes:
- **Isaac → Aisake** (17 of 17 aligned verses; 28 NT tokens). The form *Isaka* occurs exactly once in the NT text; the running form is *Aisake*, so *Aisake* is seated and *Isaka* is disclosed here as a one-token variant.
- **Moses → Mosese** (77 of 79) and **Jesus → Yesu** (891 of 936) confirm the desk's stated examples.
- **Matthew → Madiu** was hand-verified at Matthew 10:3 ("Madiu, tauna takisi ꞌana toꞌewa" — Matthew the tax collector) after the scorer tied with *Alipio*, which the same verses show is Alphaeus. **Jonah → Yona** was hand-verified at Matthew 12:40 ("tauna Yona nina"); the scorer's raw pick was polluted by the "son of Jonah" verses in John 21, where the Dobu text reads *Yoni*. **Aaron → Eloni** was verified at Acts 7:40 and Hebrews 5:4. **Mark → Maki** was verified at Acts 12:12 ("ꞌana esana ꞌeluwena Maki" — whose other name was Mark). **Luke → Luke**: the Dobu NT retains the form *Luke* unchanged (Colossians 4:14; Philemon 24; 157 tokens), so it is seated as attested.
- Names not seated (below the attestation threshold in the aligned text; left out, not invented):
  - Joshua: only 2 aligned verses, not seated
  - Eve: only 2 aligned verses, not seated
  - Ruth: only 1 aligned verses, not seated
  - Job: only 1 aligned verses, not seated
  - Daniel: only 2 aligned verses, not seated
  - Elisha: only 1 aligned verses, not seated
  - Mark: no Dobu form passed attestation thresholds in 10 aligned verses
  - Luke: no Dobu form passed attestation thresholds in 3 aligned verses
  - Gabriel: only 2 aligned verses, not seated
  - Michael: only 2 aligned verses, not seated

## The old lane's lexicon (`dict_dob.py`, 800 keys) — survival

Of the old lane's 800 keys: **701 survive unchanged (87.6%)**, **40 are changed (5.0%)**, and **59 are absent from the rebuild (7.4%)**, so the build will GAP them. Most absent keys were seated in the old lane by channels this rebuild was not mandated to use — its co-occurrence "control-aligned" channel and its hand seats (the NT loanword numbers *sebeni, tuwelo, teti…*, *book → buki*, *what → toꞌase*, the pronouns *we / them / ye / thou*) — plus the refused seat *messenger* and the two documented false friends *king* and *test*. Their absence is a disclosed GAP list, not a silent loss.

### Changed keys (old form → rebuild form)

| Key | Old lane | Rebuild | Source |
|---|---|---|---|
| a | (empty) | ꞌebweuna | DICT |
| alone | tebweu- | tebweu | DICT |
| an | (empty) | ꞌepata | DICT-MAIN |
| anger | siyau | bulolowa | DICT-MAIN |
| another | saꞌunaoꞌe | wate | DICT |
| are | miyami | miya | NT-ATTESTED |
| ask | loꞌaetoo | enaida | DICT-MAIN |
| be | unnoticed | miya | NT-ATTESTED |
| can | sawesawenaya | kapekapeyana | DICT |
| church | tuidada | tapwalolo | DICT |
| confirm | statement | teleseyana | DICT-MAIN |
| crooked | bokoboko- | bokoboko | DICT |
| dumb | meyalidolido | lidolido | DICT |
| dust | kau | nedila | DICT-MAIN |
| every | yauyau- | yauyau | DICT |
| feed | eꞌeni- | eꞌeni | DICT |
| her | tauna | ꞌina | DICT |
| him | tauna | taima | DICT |
| is | spelling | miya | NT-ATTESTED |
| kingdom | ꞌebeloina | loina | NT-ATTESTED |
| leaves | keyeso | mwagayau | DICT-MAIN |
| man | alai | tai | NT-ATTESTED |
| men | ꞌoloto | tomota | NT-ATTESTED |
| mercy | ꞌatenuwaꞌoleꞌole | nuwaꞌoleꞌole | NT-ATTESTED |
| moon | nawalae | kweyeudobwa | DICT |
| name | esana | esa | NT-ATTESTED |
| owner | tom- | tom | DICT |
| permanent | object | ataya | DICT |
| pray | sida | sidasida | NT-ATTESTED |
| prayer | sida | sidasida | NT-ATTESTED |
| resist | tooloboda | boda | DICT |
| reveal | eꞌitaꞌita | eꞌita | NT-ATTESTED |
| sin | toꞌumalina | bubuna toꞌumalina | NT-ATTESTED |
| son | natuna | meꞌolotona | DICT |
| story | mwasala | emwasala | DICT-MAIN |
| that | nina | gote | DICT |
| the | (empty) | ꞌebweuna | DICT |
| us | ꞌaboꞌada | ꞌaboꞌama | DICT |
| woman | waine | mewaine | NT-ATTESTED |
| wash | ꞌatumaninisa | esiwe | DICT |

Reading the changed table: override changes (*be, is, are, man, men, name, woman, mercy, pray, prayer, reveal, sin, kingdom*) are the graded hunt record replacing old seats, including the two pseudo-forms. Dictionary changes are first-form or inversion seats that differ from the old lane's channel picks (e.g. *can*: the finder seats *kapekapeyana*; the old lane's *sawesawenaya* was a hand/control seat). The articles *a / an / the* were empty in the old lane (Dobu has no article); the finder list's `a, an → ꞌebweuna` line seats them here, and the build should treat them as it treats any seated form, with this disclosure on the record.

### Absent keys (old form shown; all GAP in the rebuild)

as (was nadigega), band (was weita), beginning (was ꞌalena), book (was buki), camel (was kameli), complete (was loegumwala), copper (was ꞌuyotula), deaf (was totenatui), denied (was ꞌieyaseyase), denies (was yaeyaseyaseyedi), donkey (was ase), eleven (was ilebeni), fifth (was enimana), fifty (was pipiti), fig (was damaya), filled (was completely), forty (was poti), goats (was goti), hands (was nima), heal (was Sila), hundred (was analedi), king (was kini), kings (was kiniyao), lies (was sitala), lot (was loti), messenger (was topiliyaleyale), might (was da), nine (was nainiti), ninety (was nainiti), pigs (was bawe), poured (was ꞌisiwena), prophets (was palopitao), queen (was kuwini), ran (was ꞌipili), remains (was galagala), righteous (was palupalu), righteousness (was palupalu), sabbath (was sabate), sandals (was ꞌaelawa), seven (was sebeni), seventh (was esebenina), seventy (was sebeniti), shape (was Siba), sixty (was sikisiti), spend (was loegumwala), stars (was yaboaine), test (was tootoo), them (was taudi), thirty (was teti), thou (was ꞌoyo), thousand (was tausani), throne (was ꞌebemi), touched (was ꞌigitoona), twelve (was tuwelo), twenty (was tuweniti), we (was ꞌaboꞌada), what (was toꞌase), withdraw (was iwa), ye (was ꞌomi)

## Logs — every collision, strip, drop, and contamination case by name

### Suffix / stem strips (237)
- finder 'abdomen': 'gamwa-na' -> 'gamwa' (possessive citation suffix stripped)
- finder 'after': 'muli-gu-ya' -> 'muli-gu' (possessive citation suffix stripped)
- finder 'alone': 'tebweu-' -> 'tebweu' (trailing stem hyphen stripped)
- finder 'among': 'gamwagamwa-na-ya' -> 'gamwagamwa-na' (possessive citation suffix stripped)
- finder 'ancestor': 'tubu-na' -> 'tubu' (possessive citation suffix stripped)
- finder 'ankle': 'ꞌaekuku-na' -> 'ꞌaekuku' (possessive citation suffix stripped)
- finder 'arm': 'nima-na' -> 'nima' (possessive citation suffix stripped)
- finder 'artery': 'walo-na' -> 'walo' (possessive citation suffix stripped)
- finder 'baby': 'meyameya-na' -> 'meyameya' (possessive citation suffix stripped)
- finder 'back': 'gwau-na' -> 'gwau' (possessive citation suffix stripped)
- finder 'aunt': 'yaya-' -> 'yaya' (trailing stem hyphen stripped)
- finder 'away from': 'sine-' -> 'sine' (trailing stem hyphen stripped)
- finder 'base': 'ꞌale-' -> 'ꞌale' (trailing stem hyphen stripped)
- finder 'be': 'loe-' -> 'loe' (trailing stem hyphen stripped)
- finder 'be fruitful': 'lobwai-' -> 'lobwai' (trailing stem hyphen stripped)
- finder 'behind': 'muli-na-ya' -> 'muli-na' (possessive citation suffix stripped)
- finder 'behoves': 'ꞌilobwene-gu' -> 'ꞌilobwene' (possessive citation suffix stripped)
- finder 'belly': 'diya-na' -> 'diya' (possessive citation suffix stripped)
- finder 'beside': 'dei-na-ya' -> 'dei-na' (possessive citation suffix stripped)
- finder 'bill': 'ꞌubusu-na' -> 'ꞌubusu' (possessive citation suffix stripped)
- finder 'black': 'gaigai-na' -> 'gaigai' (possessive citation suffix stripped)
- finder 'blood': 'lala-na' -> 'lala' (possessive citation suffix stripped)
- finder 'body': 'oo-na' -> 'oo' (possessive citation suffix stripped)
- finder 'body hair': 'unuunu-na' -> 'unuunu' (possessive citation suffix stripped)
- finder 'bone': 'lulu-na' -> 'lulu' (possessive citation suffix stripped)
- finder 'bowels': 'diya-na' -> 'diya' (possessive citation suffix stripped)
- finder 'branch': 'nali-na' -> 'nali' (possessive citation suffix stripped)
- finder 'breast': 'susu-na' -> 'susu' (possessive citation suffix stripped)
- finder 'breath': 'yawasi-na' -> 'yawasi' (possessive citation suffix stripped)
- finder 'buttock': 'siyasiya-na' -> 'siyasiya' (possessive citation suffix stripped)
- finder 'by word of mouth': 'tele-' -> 'tele' (trailing stem hyphen stripped)
- finder 'cape': 'ꞌubusu-na' -> 'ꞌubusu' (possessive citation suffix stripped)
- finder 'cause to be': 'loe-' -> 'loe' (trailing stem hyphen stripped)
- finder 'cautiously': 'maꞌanuwe-na' -> 'maꞌanuwe' (possessive citation suffix stripped)
- finder 'character': 'adeli-na' -> 'adeli' (possessive citation suffix stripped)
- finder 'cheek': 'ꞌaseꞌase-na' -> 'ꞌaseꞌase' (possessive citation suffix stripped)
- finder 'chest': 'lumaluma-na' -> 'lumaluma' (possessive citation suffix stripped)
- finder 'conscience': 'ꞌale-na' -> 'ꞌale' (possessive citation suffix stripped)
- finder 'cousin': 'niba-na' -> 'niba' (possessive citation suffix stripped)
- finder 'crooked': 'bokoboko-' -> 'bokoboko' (trailing stem hyphen stripped)
- finder 'daughter': 'natu-mewaine-na' -> 'natu-mewaine' (possessive citation suffix stripped)
- finder 'do not want': 'geyanuwa-' -> 'geyanuwa' (trailing stem hyphen stripped)
- finder 'ear': 'tena-na' -> 'tena' (possessive citation suffix stripped)
- finder 'ear lobe': 'tenakwawakwawa-na' -> 'tenakwawakwawa' (possessive citation suffix stripped)
- finder 'earwax': 'tenagalugalu-na' -> 'tenagalugalu' (possessive citation suffix stripped)
- finder 'eave of house': 'pape-na' -> 'pape' (possessive citation suffix stripped)
- finder 'edge': 'sopa-na' -> 'sopa' (possessive citation suffix stripped)
- finder 'elbow': 'kuna-na' -> 'kuna' (possessive citation suffix stripped)
- finder 'enough': 'sawesawe-na-ya' -> 'sawesawe-na' (possessive citation suffix stripped)
- finder 'every': 'yauyau-' -> 'yauyau' (trailing stem hyphen stripped)
- finder 'face': 'manini-na' -> 'manini' (possessive citation suffix stripped)
- finder 'facemark': 'saba-na' -> 'saba' (possessive citation suffix stripped)
- finder 'eye': 'mata-na' -> 'mata' (possessive citation suffix stripped)
- finder 'eyebrows': 'ꞌwalaꞌwala-na' -> 'ꞌwalaꞌwala' (possessive citation suffix stripped)
- finder 'eyelashes': 'matausiusi-na' -> 'matausiusi' (possessive citation suffix stripped)
- finder 'eyelids': 'mataꞌapwaꞌapwala-' -> 'mataꞌapwaꞌapwala' (trailing stem hyphen stripped)
- finder 'false': 'kabokabo-' -> 'kabokabo' (trailing stem hyphen stripped)
- finder 'family': 'susu-na' -> 'susu' (possessive citation suffix stripped)
- finder 'father': 'tama-na' -> 'tama' (possessive citation suffix stripped)
- finder 'father in law': 'bwasiya-na' -> 'bwasiya' (possessive citation suffix stripped)
- finder 'feed': 'eꞌeni-' -> 'eꞌeni' (trailing stem hyphen stripped)
- finder 'feet': 'ꞌae-na' -> 'ꞌae' (possessive citation suffix stripped)
- finder 'finger': 'nimamatagigi-na' -> 'nimamatagigi' (possessive citation suffix stripped)
- finder 'fit': 'ꞌilobwene-' -> 'ꞌilobwene' (trailing stem hyphen stripped)
- finder 'flat': 'palupalu-na' -> 'palupalu' (possessive citation suffix stripped)
- finder 'flesh': 'esiyo-na' -> 'esiyo' (possessive citation suffix stripped)
- finder 'foot': 'ꞌae-na' -> 'ꞌae' (possessive citation suffix stripped)
- finder 'footprint': 'iyaela-na' -> 'iyaela' (possessive citation suffix stripped)
- finder 'fork': 'sagasaga-na' -> 'sagasaga' (possessive citation suffix stripped)
- finder 'foster': 'eyaeyabala-' -> 'eyaeyabala' (trailing stem hyphen stripped)
- finder 'fragments': 'senasenami-' -> 'senasenami' (trailing stem hyphen stripped)
- finder 'friend': 'gosiya-na' -> 'gosiya' (possessive citation suffix stripped)
- finder 'fur': 'unuunu-na' -> 'unuunu' (possessive citation suffix stripped)
- finder 'grandparent': 'tubu-na' -> 'tubu' (possessive citation suffix stripped)
- finder 'hair on head': 'ꞌuyaꞌuya-na' -> 'ꞌuyaꞌuya' (possessive citation suffix stripped)
- finder 'gullet': 'tonaꞌa-na' -> 'tonaꞌa' (possessive citation suffix stripped)
- finder 'gums': 'lumwa-na' -> 'lumwa' (possessive citation suffix stripped)
- finder 'hand': 'nima-na' -> 'nima' (possessive citation suffix stripped)
- finder 'nimagwau-na': 'nimaꞌeduꞌedu-na' -> 'nimaꞌeduꞌedu' (possessive citation suffix stripped)
- finder 'head': 'deba-na' -> 'deba' (possessive citation suffix stripped)
- finder 'heel': 'ꞌaeꞌeduꞌedu-na' -> 'ꞌaeꞌeduꞌedu' (possessive citation suffix stripped)
- finder 'horn': 'kuna-na' -> 'kuna' (possessive citation suffix stripped)
- finder 'husband': 'mwane-na' -> 'mwane' (possessive citation suffix stripped)
- finder 'inside': 'sola-na-ya' -> 'sola-na' (possessive citation suffix stripped)
- finder 'interior': 'sola-na' -> 'sola' (possessive citation suffix stripped)
- finder 'into': 'sola-na-ya' -> 'sola-na' (possessive citation suffix stripped)
- finder 'jaw': 'ꞌaseꞌase-na' -> 'ꞌaseꞌase' (possessive citation suffix stripped)
- finder 'kidneys': 'gikwaiya-na' -> 'gikwaiya' (possessive citation suffix stripped)
- finder 'knee': 'ꞌaetutu-na' -> 'ꞌaetutu' (possessive citation suffix stripped)
- finder 'leg': 'ꞌae-na' -> 'ꞌae' (possessive citation suffix stripped)
- finder 'lie on object': 'ꞌenoyai-' -> 'ꞌenoyai' (trailing stem hyphen stripped)
- finder 'life': 'yawasi-na' -> 'yawasi' (possessive citation suffix stripped)
- finder 'like': 'nuwanuwa-na' -> 'nuwanuwa' (possessive citation suffix stripped)
- finder 'lips': 'sopa-na' -> 'sopa' (possessive citation suffix stripped)
- finder 'little finger': 'kekeu-na' -> 'kekeu' (possessive citation suffix stripped)
- finder 'liver': 'ꞌate-na' -> 'ꞌate' (possessive citation suffix stripped)
- finder 'lungs': 'nuwabusabusa-na' -> 'nuwabusabusa' (possessive citation suffix stripped)
- finder 'middle': 'gamwagamwa-na-ya' -> 'gamwagamwa-na' (possessive citation suffix stripped)
- finder 'mind': 'nuwa-na' -> 'nuwa' (possessive citation suffix stripped)
- finder 'mother': 'sina-na' -> 'sina' (possessive citation suffix stripped)
- finder 'mouth': 'ꞌawa-na' -> 'ꞌawa' (possessive citation suffix stripped)
- finder 'nail': 'nimamatawaga-na' -> 'nimamatawaga' (possessive citation suffix stripped)
- finder 'nasal secretion': 'nelu-na' -> 'nelu' (possessive citation suffix stripped)
- finder 'navel': 'madi-na' -> 'madi' (possessive citation suffix stripped)
- finder 'near': 'selabe-na-ya' -> 'selabe-na' (possessive citation suffix stripped)
- finder 'necessary': 'soo-na' -> 'soo' (possessive citation suffix stripped)
- finder 'muscle': 'esiyo-na' -> 'esiyo' (possessive citation suffix stripped)
- finder 'must': 'sawesawe-na-ya' -> 'sawesawe-na' (possessive citation suffix stripped)
- finder 'neck': 'ꞌoto-na' -> 'ꞌoto' (possessive citation suffix stripped)
- finder 'need': 'nuwanuwa-na' -> 'nuwanuwa' (possessive citation suffix stripped)
- finder 'neighbour': 'gosiya-na' -> 'gosiya' (possessive citation suffix stripped)
- finder 'nephew': 'natu-na' -> 'natu' (possessive citation suffix stripped)
- finder 'niece': 'natu-na' -> 'natu' (possessive citation suffix stripped)
- finder 'nose': 'ꞌubusu-na' -> 'ꞌubusu' (possessive citation suffix stripped)
- finder 'nosebone': 'mwauu-na' -> 'mwauu' (possessive citation suffix stripped)
- finder 'on the': 'selaselabe-na-ya' -> 'selaselabe-na' (possessive citation suffix stripped)
- finder 'opposite sibling': 'nuu-na' -> 'nuu' (possessive citation suffix stripped)
- finder 'palm of hand': 'nimayapayapa-' -> 'nimayapayapa' (trailing stem hyphen stripped)
- finder 'owner': 'tom-' -> 'tom' (trailing stem hyphen stripped)
- finder 'parent': 'tama-na' -> 'tama' (possessive citation suffix stripped)
- finder 'piece': 'senasenami-' -> 'senasenami' (trailing stem hyphen stripped)
- finder 'pith': 'pou-na' -> 'pou' (possessive citation suffix stripped)
- finder 'point': 'mata-na' -> 'mata' (possessive citation suffix stripped)
- finder 'right hand': 'ꞌatai-na' -> 'ꞌatai' (possessive citation suffix stripped)
- finder 'shoulder': 'ꞌala-na' -> 'ꞌala' (possessive citation suffix stripped)
- finder 'shoulder blade': 'lolawa-na' -> 'lolawa' (possessive citation suffix stripped)
- finder 'sister': 'tasi-na' -> 'tasi' (possessive citation suffix stripped)
- finder 'skin': 'bwala-na' -> 'bwala' (possessive citation suffix stripped)
- finder 'mamaiyadila': 'newanewa-na' -> 'newanewa' (possessive citation suffix stripped)
- finder 'softly': 'maꞌanuwae-na' -> 'maꞌanuwae' (possessive citation suffix stripped)
- finder 'spirit': 'yaluyaluwa-na' -> 'yaluyaluwa' (possessive citation suffix stripped)
- finder 'spouse': 'mwane-na' -> 'mwane' (possessive citation suffix stripped)
- finder 'step relative': 'madiya-na' -> 'madiya' (possessive citation suffix stripped)
- finder 'stiff neck': 'lomagawau-na' -> 'lomagawau' (possessive citation suffix stripped)
- finder 'stomach': 'gamwanaꞌi-na' -> 'gamwanaꞌi' (possessive citation suffix stripped)
- finder 'sufficient': 'sawesawe-na-ya' -> 'sawesawe-na' (possessive citation suffix stripped)
- finder 'suitable': 'lobwene-' -> 'lobwene' (trailing stem hyphen stripped)
- finder 'tail': 'yuyu-na' -> 'yuyu' (possessive citation suffix stripped)
- finder 'tear': 'mataselu-na' -> 'mataselu' (possessive citation suffix stripped)
- finder 'tendon': 'walo-na' -> 'walo' (possessive citation suffix stripped)
- finder 'thigh': 'ꞌae-na' -> 'ꞌae' (possessive citation suffix stripped)
- finder 'things necessary': 'soo-na' -> 'soo' (possessive citation suffix stripped)
- finder 'throat': 'maga-na' -> 'maga' (possessive citation suffix stripped)
- finder 'thumb': 'nimatapoi-na' -> 'nimatapoi' (possessive citation suffix stripped)
- finder 'toe': 'ꞌaematagigi-na' -> 'ꞌaematagigi' (possessive citation suffix stripped)
- finder 'toenail': 'ꞌaematawaga-na' -> 'ꞌaematawaga' (possessive citation suffix stripped)
- finder 'tongue': 'meya-na' -> 'meya' (possessive citation suffix stripped)
- finder 'tooth': 'sala-na' -> 'sala' (possessive citation suffix stripped)
- finder 'ugly': 'gomagomageyo-' -> 'gomagomageyo' (trailing stem hyphen stripped)
- finder 'umbilical cord': 'madi-na' -> 'madi' (possessive citation suffix stripped)
- finder 'uncle': 'tama-na' -> 'tama' (possessive citation suffix stripped)
- finder 'well': 'boboꞌa-na' -> 'boboꞌa' (possessive citation suffix stripped)
- finder 'will': 'nuwa-na' -> 'nuwa' (possessive citation suffix stripped)
- finder 'wing': 'pape-na' -> 'pape' (possessive citation suffix stripped)
- finder 'within': 'sola-na-ya' -> 'sola-na' (possessive citation suffix stripped)
- finder 'wrist': 'kuna-na' -> 'kuna' (possessive citation suffix stripped)
- finder 'generation': 'tasi-na' -> 'tasi' (possessive citation suffix stripped)
- finder 'same generation': 'nuu-na' -> 'nuu' (possessive citation suffix stripped)
- main 'ꞌaeꞌeduꞌedu-na' -> 'ꞌaeꞌeduꞌedu' (possessive citation suffix stripped)
- main 'ꞌaekuku-na' -> 'ꞌaekuku' (possessive citation suffix stripped)
- main 'ꞌaematagigi-na' -> 'ꞌaematagigi' (possessive citation suffix stripped)
- main 'ꞌaematawaga-na' -> 'ꞌaematawaga' (possessive citation suffix stripped)
- main 'ꞌae-na' -> 'ꞌae' (possessive citation suffix stripped)
- main 'ꞌaetubwe-na' -> 'ꞌaetubwe' (possessive citation suffix stripped)
- main 'ꞌala-na' -> 'ꞌala' (possessive citation suffix stripped)
- main 'ꞌatai-na' -> 'ꞌatai' (possessive citation suffix stripped)
- main 'ꞌawa-na' -> 'ꞌawa' (possessive citation suffix stripped)
- main 'adeli-na' -> 'adeli' (possessive citation suffix stripped)
- main 'asu-na' -> 'asu' (possessive citation suffix stripped)
- main 'atu-na' -> 'atu' (possessive citation suffix stripped)
- main 'bulubulu-na' -> 'bulubulu' (possessive citation suffix stripped)
- main 'bwadaga-na' -> 'bwadaga' (possessive citation suffix stripped)
- main 'bwala-na' -> 'bwala' (possessive citation suffix stripped)
- main 'deba-na' -> 'deba' (possessive citation suffix stripped)
- main 'diya-na' -> 'diya' (possessive citation suffix stripped)
- main 'ꞌena-na' -> 'ꞌena' (possessive citation suffix stripped)
- main 'esa-na' -> 'esa' (possessive citation suffix stripped)
- main 'esiyo-na' -> 'esiyo' (possessive citation suffix stripped)
- main 'gamwa-na' -> 'gamwa' (possessive citation suffix stripped)
- main 'gegeumi-na' -> 'gegeumi' (possessive citation suffix stripped)
- main 'geyanuwa-na' -> 'geyanuwa' (possessive citation suffix stripped)
- main 'guibwatebwatete-na' -> 'guibwatebwatete' (possessive citation suffix stripped)
- main 'gui-na' -> 'gui' (possessive citation suffix stripped)
- main 'gwau-na' -> 'gwau' (possessive citation suffix stripped)
- main 'iyae-na' -> 'iyae' (possessive citation suffix stripped)
- main 'lala-na' -> 'lala' (possessive citation suffix stripped)
- main 'esulesu-na' -> 'esulesu' (possessive citation suffix stripped)
- main 'lobwene-na' -> 'lobwene' (possessive citation suffix stripped)
- main 'lolawa-na' -> 'lolawa' (possessive citation suffix stripped)
- main 'lulu-na' -> 'lulu' (possessive citation suffix stripped)
- main 'lulutou-na' -> 'lulutou' (possessive citation suffix stripped)
- main 'lumaluma-na' -> 'lumaluma' (possessive citation suffix stripped)
- main 'lumwa-na' -> 'lumwa' (possessive citation suffix stripped)
- main 'madi-na' -> 'madi' (possessive citation suffix stripped)
- main 'maga-na' -> 'maga' (possessive citation suffix stripped)
- main 'manini-na' -> 'manini' (possessive citation suffix stripped)
- main 'manu-na' -> 'manu' (possessive citation suffix stripped)
- main 'mapulu-na' -> 'mapulu' (possessive citation suffix stripped)
- main 'mataꞌapwaꞌapwala-na' -> 'mataꞌapwaꞌapwala' (possessive citation suffix stripped)
- main 'mata-na' -> 'mata' (possessive citation suffix stripped)
- main 'matausisui-na' -> 'matausisui' (possessive citation suffix stripped)
- main 'matawaga-na' -> 'matawaga' (possessive citation suffix stripped)
- main 'meya-na' -> 'meya' (possessive citation suffix stripped)
- main 'mwane-na' -> 'mwane' (possessive citation suffix stripped)
- main 'natu-na' -> 'natu' (possessive citation suffix stripped)
- main 'niba-na' -> 'niba' (possessive citation suffix stripped)
- main 'nimaꞌeduꞌedu-na' -> 'nimaꞌeduꞌedu' (possessive citation suffix stripped)
- main 'nimagui-na' -> 'nimagui' (possessive citation suffix stripped)
- main 'nimakuku-na' -> 'nimakuku' (possessive citation suffix stripped)
- main 'nimatapoi-na' -> 'nimatapoi' (possessive citation suffix stripped)
- main 'nimamatawaga-na' -> 'nimamatawaga' (possessive citation suffix stripped)
- main 'nima-na' -> 'nima' (possessive citation suffix stripped)
- main 'nimataꞌataꞌala-na' -> 'nimataꞌataꞌala' (possessive citation suffix stripped)
- main 'nimatutu-na' -> 'nimatutu' (possessive citation suffix stripped)
- main 'nimayapayapa-na' -> 'nimayapayapa' (possessive citation suffix stripped)
- main 'nuu-na' -> 'nuu' (possessive citation suffix stripped)
- main 'nuwabusobuso-na' -> 'nuwabusobuso' (possessive citation suffix stripped)
- main 'nuwamagi-na' -> 'nuwamagi' (possessive citation suffix stripped)
- main 'ꞌoto-na' -> 'ꞌoto' (possessive citation suffix stripped)
- main 'opa-na' -> 'opa' (possessive citation suffix stripped)
- main 'sawesawe-na-ya' -> 'sawesawe-na' (possessive citation suffix stripped)
- main 'sina-na' -> 'sina' (possessive citation suffix stripped)
- main 'tama-na' -> 'tama' (possessive citation suffix stripped)
- main 'tasi-na' -> 'tasi' (possessive citation suffix stripped)
- main 'tau-na' -> 'tau' (possessive citation suffix stripped)
- main 'tebweu-na' -> 'tebweu' (possessive citation suffix stripped)
- main 'tena-na' -> 'tena' (possessive citation suffix stripped)
- main 'tonaꞌa-na' -> 'tonaꞌa' (possessive citation suffix stripped)
- main 'tubu-na' -> 'tubu' (possessive citation suffix stripped)
- main 'ꞌubusu-na' -> 'ꞌubusu' (possessive citation suffix stripped)
- main 'ꞌunu-na' -> 'ꞌunu' (possessive citation suffix stripped)
- main 'unuunu-na' -> 'unuunu' (possessive citation suffix stripped)
- main 'waa-na' -> 'waa' (possessive citation suffix stripped)
- main 'walo-na' -> 'walo' (possessive citation suffix stripped)
- main 'yau-na' -> 'yau' (possessive citation suffix stripped)
- main 'yawasi-na' -> 'yawasi' (possessive citation suffix stripped)
- main 'yuyu-na' -> 'yuyu' (possessive citation suffix stripped)

### Contamination drops (192)
Rule as applied: a value (or value token) that is an English word of 4+ letters — or any single-token English word, or a single letter — attested nowhere as a Dobu form (not a Dobu NT token and not a trusted main-section headword) is parser spillover from the dictionary's two-column layout, and the entry is dropped. The word *the* can never be a Dobu value (English article; Dobu has none). A token attested as a Dobu stem (an NT token begins with it, e.g. *tebweu-* in *tebweuna*) is not treated as English.
- finder 'adopted': value 'child' contains English word 'child' not attested as Dobu form, dropped
- finder 'aeroplane': value 'taetaeya' contains English word 'taetaeya' not attested as Dobu form, dropped
- finder 'alligator': value 'waligowa' contains English word 'waligowa' not attested as Dobu form, dropped
- finder 'allow canoe to': value 'overturn' contains English word 'overturn' not attested as Dobu form, dropped
- finder 'annoint body': value 'excessively' contains English word 'excessively' not attested as Dobu form, dropped
- finder 'armlet': value 'nipuna' contains English word 'nipuna' not attested as Dobu form, dropped
- finder 'astonish': value 'losuya' contains English word 'losuya' not attested as Dobu form, dropped
- finder 'awesome': value 'didiga' contains English word 'didiga' not attested as Dobu form, dropped
- finder 'be at': value 'night' contains English word 'night' not attested as Dobu form, dropped
- finder 'be evil': value 'minded' contains English word 'minded' not attested as Dobu form, dropped
- finder 'be in': value 'centre' contains English word 'centre' not attested as Dobu form, dropped
- finder 'be of uneven': value 'sizes' contains English word 'sizes' not attested as Dobu form, dropped
- finder 'be rough to': value 'touch' contains English word 'touch' not attested as Dobu form, dropped
- finder 'become clear after': value 'rain' contains English word 'rain' not attested as Dobu form, dropped
- finder 'mage sal': single-letter value 'a' refused (phonetics-page artefact)
- finder 'bed for fire in': value 'house' contains English word 'house' not attested as Dobu form, dropped
- finder 'bend': value 'you' is an English word not attested as a Dobu form, dropped
- finder 'bind someone to': value 'post' contains English word 'post' not attested as Dobu form, dropped
- finder 'blister': value 'pwaila' contains English word 'pwaila' not attested as Dobu form, dropped
- finder 'bracelet': value 'nipuna' contains English word 'nipuna' not attested as Dobu form, dropped
- finder 'breakthrough': value 'by' is an English word not attested as a Dobu form, dropped
- finder 'bushland now': value 'new' is an English word not attested as a Dobu form, dropped
- finder 'carry on': value 'hip' is an English word not attested as a Dobu form, dropped
- finder 'citrus tree': value 'kamwakuku' contains English word 'kamwakuku' not attested as Dobu form, dropped
- finder 'clay bwaqa': value 'degudeguna' contains English word 'degudeguna' not attested as Dobu form, dropped
- finder 'clean a': value 'crack' contains English word 'crack' not attested as Dobu form, dropped
- finder 'coconut remnant in': value 'shell' contains English word 'shell' not attested as Dobu form, dropped
- finder 'confirm': value 'statement' contains English word 'statement' not attested as Dobu form, dropped
- finder 'cook fish and': value 'vegetables' contains English word 'vegetables' not attested as Dobu form, dropped
- finder 'covered in': value 'mud' is an English word not attested as a Dobu form, dropped
- finder 'covered with': value 'sores' contains English word 'sores' not attested as Dobu form, dropped
- finder 'creepers': value 'mwanamwana' contains English word 'mwanamwana' not attested as Dobu form, dropped
- finder 'crocodile': value 'golagola' contains English word 'golagola' not attested as Dobu form, dropped
- finder 'cruel': value 'didiga' contains English word 'didiga' not attested as Dobu form, dropped
- finder 'cure from': value 'sickness' contains English word 'sickness' not attested as Dobu form, dropped
- finder 'cut down all': value 'trees' contains English word 'trees' not attested as Dobu form, dropped
- finder 'cut into small': value 'pieces' contains English word 'pieces' not attested as Dobu form, dropped
- finder 'cut living person or': value 'thing' contains English word 'thing' not attested as Dobu form, dropped
- finder 'kwalawa': value 'kwalawa' contains English word 'kwalawa' not attested as Dobu form, dropped
- finder 'cut through with one': value 'cut' is an English word not attested as a Dobu form, dropped
- finder 'death wail by': value 'women' contains English word 'women' not attested as Dobu form, dropped
- finder 'disappear from': value 'sight' contains English word 'sight' not attested as Dobu form, dropped
- finder 'do something': value 'difficult' contains English word 'difficult' not attested as Dobu form, dropped
- finder 'drive off by rude': value 'speech' contains English word 'speech' not attested as Dobu form, dropped
- finder 'dust': value 'kau' is an English word not attested as a Dobu form, dropped
- finder 'early': value 'adolescence' contains English word 'adolescence' not attested as Dobu form, dropped
- finder 'elephantiasis of': value 'leg' is an English word not attested as a Dobu form, dropped
- finder 'embark cargo': value 'or' is an English word not attested as a Dobu form, dropped
- finder 'exhaust': value 'loegumwala' contains English word 'loegumwala' not attested as Dobu form, dropped
- finder 'facing': value 'downwards' contains English word 'downwards' not attested as Dobu form, dropped
- finder 'extract': value 'iwa' is an English word not attested as a Dobu form, dropped
- finder 'fearlessly': value 'proceed' contains English word 'proceed' not attested as Dobu form, dropped
- finder 'fill to': value 'overflowing' contains English word 'overflowing' not attested as Dobu form, dropped
- finder 'filled': value 'completely' contains English word 'completely' not attested as Dobu form, dropped
- finder 'flying': value 'taetaeya' contains English word 'taetaeya' not attested as Dobu form, dropped
- finder 'frightening': value 'didiga' contains English word 'didiga' not attested as Dobu form, dropped
- finder 'from place to': value 'place' contains English word 'place' not attested as Dobu form, dropped
- finder 'full to': value 'overflowing' contains English word 'overflowing' not attested as Dobu form, dropped
- finder 'go astray': value 'path' contains English word 'path' not attested as Dobu form, dropped
- finder 'go through the': value 'middle' contains English word 'middle' not attested as Dobu form, dropped
- finder 'good gardening': value 'land' contains English word 'land' not attested as Dobu form, dropped
- finder 'grinding of': value 'teeth' contains English word 'teeth' not attested as Dobu form, dropped
- finder 'grow long and': value 'curl' contains English word 'curl' not attested as Dobu form, dropped
- finder 'heap stones or': value 'dirt' contains English word 'dirt' not attested as Dobu form, dropped
- finder 'heavy with': value 'sleep' contains English word 'sleep' not attested as Dobu form, dropped
- finder 'hit person sitting': value 'down' contains English word 'down' not attested as Dobu form, dropped
- finder 'hunt fish': value 'early' contains English word 'early' not attested as Dobu form, dropped
- finder 'hunt pigs with': value 'dogs' contains English word 'dogs' not attested as Dobu form, dropped
- finder 'inhabitants': value 'original' contains English word 'original' not attested as Dobu form, dropped
- finder 'join together with a': value 'nail' contains English word 'nail' not attested as Dobu form, dropped
- finder 'jump': value 'losuya' contains English word 'losuya' not attested as Dobu form, dropped
- finder 'jump from place to': value 'place' contains English word 'place' not attested as Dobu form, dropped
- finder 'leaf used as': value 'counter' contains English word 'counter' not attested as Dobu form, dropped
- finder 'leaves for covering': value 'pot' is an English word not attested as a Dobu form, dropped
- finder 'leaves used as': value 'sandpaper' contains English word 'sandpaper' not attested as Dobu form, dropped
- finder 'lever and roll': value 'object' contains English word 'object' not attested as Dobu form, dropped
- finder 'lie face': value 'down' contains English word 'down' not attested as Dobu form, dropped
- finder 'lie in water': value 'before' contains English word 'before' not attested as Dobu form, dropped
- finder 'lie on after': value 'being' contains English word 'being' not attested as Dobu form, dropped
- finder 'lie with eyes': value 'shut' contains English word 'shut' not attested as Dobu form, dropped
- finder 'pretending': value 'sleep' contains English word 'sleep' not attested as Dobu form, dropped
- finder 'lime spatula': value 'yamota' contains English word 'yamota' not attested as Dobu form, dropped
- finder 'look past object': value 'without' contains English word 'without' not attested as Dobu form, dropped
- finder 'make hole in': value 'ground' contains English word 'ground' not attested as Dobu form, dropped
- finder 'make one regret his': value 'action' contains English word 'action' not attested as Dobu form, dropped
- finder 'make person see': value 'sense' contains English word 'sense' not attested as Dobu form, dropped
- finder 'make': value 'understand' contains English word 'understand' not attested as Dobu form, dropped
- finder 'man mean with': value 'food' contains English word 'food' not attested as Dobu form, dropped
- finder 'master of feast': value 'tonibutu' contains English word 'tonibutu' not attested as Dobu form, dropped
- finder 'might': value 'da' is an English word not attested as a Dobu form, dropped
- finder 'move away from': value 'speaker' contains English word 'speaker' not attested as Dobu form, dropped
- finder 'move to another': value 'place' contains English word 'place' not attested as Dobu form, dropped
- finder 'name given at': value 'birth' contains English word 'birth' not attested as Dobu form, dropped
- finder 'one who does not': value 'travel' contains English word 'travel' not attested as Dobu form, dropped
- finder 'original': value 'inhabitants' contains English word 'inhabitants' not attested as Dobu form, dropped
- finder 'original home of': value 'clan' contains English word 'clan' not attested as Dobu form, dropped
- finder 'part of coconut': value 'shell' contains English word 'shell' not attested as Dobu form, dropped
- finder 'passage between': value 'reefs' contains English word 'reefs' not attested as Dobu form, dropped
- finder 'payment for': value 'building' contains English word 'building' not attested as Dobu form, dropped
- finder 'people with no': value 'coconuts' contains English word 'coconuts' not attested as Dobu form, dropped
- finder 'person of': value 'totem' contains English word 'totem' not attested as Dobu form, dropped
- finder 'place on top of each': value 'other' contains English word 'other' not attested as Dobu form, dropped
- finder 'pleasant': value 'words' contains English word 'words' not attested as Dobu form, dropped
- finder 'pluck leaves from': value 'palm' contains English word 'palm' not attested as Dobu form, dropped
- finder 'poke out': value 'tongue' contains English word 'tongue' not attested as Dobu form, dropped
- finder 'poke stick in to': value 'see' is an English word not attested as a Dobu form, dropped
- finder 'pour and cover': value 'over' contains English word 'over' not attested as Dobu form, dropped
- finder 'pretend to be': value 'asleep' contains English word 'asleep' not attested as Dobu form, dropped
- finder 'prevent from': value 'going' contains English word 'going' not attested as Dobu form, dropped
- finder 'prevent from': value 'sitting' contains English word 'sitting' not attested as Dobu form, dropped
- finder 'price paid to': value 'sorcerer' contains English word 'sorcerer' not attested as Dobu form, dropped
- finder 'pull in opposite': value 'ways' contains English word 'ways' not attested as Dobu form, dropped
- finder 'push away with': value 'stick' contains English word 'stick' not attested as Dobu form, dropped
- finder 'put aside till': value 'later' contains English word 'later' not attested as Dobu form, dropped
- finder 'remove dirt from': value 'crack' contains English word 'crack' not attested as Dobu form, dropped
- finder 'report and': value 'enlarge' contains English word 'enlarge' not attested as Dobu form, dropped
- finder 'reserved food at': value 'feast' contains English word 'feast' not attested as Dobu form, dropped
- finder 'rest while another': value 'works' contains English word 'works' not attested as Dobu form, dropped
- finder 'roll about in': value 'sleep' contains English word 'sleep' not attested as Dobu form, dropped
- finder 'roll up in small': value 'ball' contains English word 'ball' not attested as Dobu form, dropped
- finder 'root out grass by': value 'hand' contains English word 'hand' not attested as Dobu form, dropped
- finder 'save from': value 'drowning' contains English word 'drowning' not attested as Dobu form, dropped
- finder 'send off by a': value 'look' contains English word 'look' not attested as Dobu form, dropped
- finder 'shade eyes with': value 'hands' contains English word 'hands' not attested as Dobu form, dropped
- finder 'shake free': value 'from' contains English word 'from' not attested as Dobu form, dropped
- finder 'shake water from': value 'hair' contains English word 'hair' not attested as Dobu form, dropped
- finder 'shelter from storm at': value 'sea' is an English word not attested as a Dobu form, dropped
- finder 'show affection': value 'playfully' contains English word 'playfully' not attested as Dobu form, dropped
- finder 'show first': value 'shoots' contains English word 'shoots' not attested as Dobu form, dropped
- finder 'sit on': value 'haunches' contains English word 'haunches' not attested as Dobu form, dropped
- finder 'sit with back': value 'turned' contains English word 'turned' not attested as Dobu form, dropped
- finder 'sleep broken by': value 'dreams' contains English word 'dreams' not attested as Dobu form, dropped
- finder 'sleep huddled': value 'up' is an English word not attested as a Dobu form, dropped
- finder 'sleep through': value 'night' contains English word 'night' not attested as Dobu form, dropped
- finder 'small passage': value 'between' contains English word 'between' not attested as Dobu form, dropped
- finder 'snap by': value 'instrument' contains English word 'instrument' not attested as Dobu form, dropped
- finder 'speak and make': value 'peace' contains English word 'peace' not attested as Dobu form, dropped
- finder 'speak gently to gain': value 'favour' contains English word 'favour' not attested as Dobu form, dropped
- finder 'speak in': value 'parable' contains English word 'parable' not attested as Dobu form, dropped
- finder 'speak like': value 'child' contains English word 'child' not attested as Dobu form, dropped
- finder 'speak with foreign': value 'words' contains English word 'words' not attested as Dobu form, dropped
- finder 'spend': value 'loegumwala' contains English word 'loegumwala' not attested as Dobu form, dropped
- finder 'stand around': value 'worker' contains English word 'worker' not attested as Dobu form, dropped
- finder 'stare out of corner of': value 'eye' is an English word not attested as a Dobu form, dropped
- finder 'stretch while lying': value 'down' contains English word 'down' not attested as Dobu form, dropped
- finder 'sucking': value 'meyameyana' contains English word 'meyameyana' not attested as Dobu form, dropped
- finder 'supernatural': value 'being' contains English word 'being' not attested as Dobu form, dropped
- finder 'take care of own': value 'goods' contains English word 'goods' not attested as Dobu form, dropped
- finder 'take cooked food from': value 'pot' is an English word not attested as a Dobu form, dropped
- finder 'take cooked food off': value 'fire' contains English word 'fire' not attested as Dobu form, dropped
- finder 'throw up and': value 'catch' contains English word 'catch' not attested as Dobu form, dropped
- finder 'tide': value 'washing' contains English word 'washing' not attested as Dobu form, dropped
- finder 'tie hand behind': value 'back' contains English word 'back' not attested as Dobu form, dropped
- finder 'tie living thing to': value 'post' contains English word 'post' not attested as Dobu form, dropped
- finder 'toddle and': value 'fall' contains English word 'fall' not attested as Dobu form, dropped
- finder 'travel with following': value 'sea' is an English word not attested as a Dobu form, dropped
- finder 'turn over in': value 'sleep' contains English word 'sleep' not attested as Dobu form, dropped
- finder 'two coconuts from': value 'one' is an English word not attested as a Dobu form, dropped
- finder 'use magic on': value 'garden' contains English word 'garden' not attested as Dobu form, dropped
- finder 'wait in a': value 'place' contains English word 'place' not attested as Dobu form, dropped
- finder 'waken at': value 'midnight' contains English word 'midnight' not attested as Dobu form, dropped
- finder 'want do not': value 'geyanuwana' contains English word 'geyanuwana' not attested as Dobu form, dropped
- finder 'wash hands and': value 'face' contains English word 'face' not attested as Dobu form, dropped
- finder 'watch someone': value 'going' contains English word 'going' not attested as Dobu form, dropped
- finder 'watch for someone': value 'coming' contains English word 'coming' not attested as Dobu form, dropped
- finder 'whirlwind': value 'wasiwasi' contains English word 'wasiwasi' not attested as Dobu form, dropped
- finder 'with bent': value 'head' contains English word 'head' not attested as Dobu form, dropped
- finder 'withdraw': value 'iwa' is an English word not attested as a Dobu form, dropped
- finder 'woman mean with': value 'food' contains English word 'food' not attested as Dobu form, dropped
- finder 'yes': single-letter value 'o' refused (phonetics-page artefact)
- finder 'circle': value 'when' contains English word 'when' not attested as Dobu form, dropped
- finder 'cold food': value 'previous' contains English word 'previous' not attested as Dobu form, dropped
- finder 'fail to grasp': value 'or' is an English word not attested as a Dobu form, dropped
- finder 'kill': value 'on' is an English word not attested as a Dobu form, dropped
- finder 'relative': value 'sex' is an English word not attested as a Dobu form, dropped
- finder 'shake bottle': value 'if' is an English word not attested as a Dobu form, dropped
- main inversion 'glottal': single-letter value 'ꞌ' refused (phonetics-page artefact)
- main inversion 'beginning': value 'the' contains English word 'the', dropped
- main inversion 'sticky': value 'degudeguna' contains English word 'degudeguna', dropped
- main inversion 'crocodile': value 'golagola' contains English word 'golagola', dropped
- main inversion 'itaq': single-letter value 'ꞌ' refused (phonetics-page artefact)
- main inversion 'domestic': value 'kamukamu' contains English word 'kamukamu', dropped
- main inversion 'citrus': value 'kamwakuku' contains English word 'kamwakuku', dropped
- main inversion 'dust': value 'kau' is an English word not attested as a Dobu form, dropped
- main inversion 'kau': value 'kau' is an English word not attested as a Dobu form, dropped
- main inversion 'complete': value 'loegumwala' contains English word 'loegumwala', dropped
- main inversion 'sucking': value 'meyameyana' contains English word 'meyameyana', dropped
- main inversion 'creepers': value 'mwanamwana' contains English word 'mwanamwana', dropped
- main inversion 'armband': value 'nipuna' contains English word 'nipuna', dropped
- main inversion 'arms': value 'or' is an English word not attested as a Dobu form, dropped
- main inversion 'hull': value 'over' contains English word 'over', dropped
- main inversion 'whirlwind': value 'wasiwasi' contains English word 'wasiwasi', dropped

### Bad finder keys dropped (0)


### Finder key truncations at Dobu spillover (67)
- finder key 'absent nigeya qi' truncated at Dobu spillover token 'nigeya' -> 'absent'
- finder key 'accomplish guinuwa' truncated at Dobu spillover token 'guinuwa' -> 'accomplish'
- finder key 'aeroplane waga' truncated at Dobu spillover token 'waga' -> 'aeroplane'
- finder key 'always ataya, tuta' truncated at Dobu spillover token 'ataya' -> 'always'
- finder key 'another mali, qebweuna' truncated at Dobu spillover token 'mali' -> 'another'
- finder key 'baby gwama' truncated at Dobu spillover token 'gwama' -> 'baby'
- finder key 'assure simana' truncated at Dobu spillover token 'simana' -> 'assure'
- finder key 'be at same place all' truncated at Dobu spillover token 'same' -> 'be at'
- finder key 'boar bawe' truncated at Dobu spillover token 'bawe' -> 'boar'
- finder key 'boy gwama' truncated at Dobu spillover token 'gwama' -> 'boy'
- finder key 'capital qasa sinabwana' truncated at Dobu spillover token 'sinabwana' -> 'capital qasa'
- finder key 'church anuwa' truncated at Dobu spillover token 'anuwa' -> 'church'
- finder key 'conscience nuwa-na' truncated at Dobu spillover token 'nuwa-na' -> 'conscience'
- finder key 'convert gienuwa' truncated at Dobu spillover token 'gienuwa' -> 'convert'
- finder key 'dawn tomwa' truncated at Dobu spillover token 'tomwa' -> 'dawn'
- finder key 'date qana tuta, qana' truncated at Dobu spillover token 'tuta' -> 'date qana'
- finder key 'dear qana maisa' truncated at Dobu spillover token 'maisa' -> 'dear qana'
- finder key 'dumb meya' truncated at Dobu spillover token 'meya' -> 'dumb'
- finder key 'everything yage' truncated at Dobu spillover token 'yage' -> 'everything'
- finder key 'factory anuwa' truncated at Dobu spillover token 'anuwa' -> 'factory'
- finder key 'firestick kaiwe' truncated at Dobu spillover token 'kaiwe' -> 'firestick'
- finder key 'frequent tuta' truncated at Dobu spillover token 'tuta' -> 'frequent'
- finder key 'furniture anuwa' truncated at Dobu spillover token 'anuwa' -> 'furniture'
- finder key 'future tuta' truncated at Dobu spillover token 'tuta' -> 'future'
- finder key 'gift oboboma' truncated at Dobu spillover token 'oboboma' -> 'gift'
- finder key 'gold gulewa' truncated at Dobu spillover token 'gulewa' -> 'gold'
- finder key 'governor toloina' truncated at Dobu spillover token 'toloina' -> 'governor'
- finder key 'gradual tupwana be' truncated at Dobu spillover token 'tupwana' -> 'gradual'
- finder key 'grain witi qatuna, laisi' truncated at Dobu spillover token 'witi' -> 'grain'
- finder key 'honest bubuna' truncated at Dobu spillover token 'bubuna' -> 'honest'
- finder key 'honey eater galewa' truncated at Dobu spillover token 'galewa' -> 'honey eater'
- finder key 'household anuwa' truncated at Dobu spillover token 'anuwa' -> 'household'
- finder key 'ice bwasi' truncated at Dobu spillover token 'bwasi' -> 'ice'
- finder key 'jewel gulewa' truncated at Dobu spillover token 'gulewa' -> 'jewel'
- finder key 'kind oboboma' truncated at Dobu spillover token 'oboboma' -> 'kind'
- finder key 'justice loina' truncated at Dobu spillover token 'loina' -> 'justice'
- finder key 'lie on side' truncated at Dobu spillover token 'side' -> 'lie on'
- finder key 'lust oona qana' truncated at Dobu spillover token 'oona' -> 'lust'
- finder key 'medicine bwasi' truncated at Dobu spillover token 'bwasi' -> 'medicine'
- finder key 'never nigeya qebweu' truncated at Dobu spillover token 'nigeya' -> 'never'
- finder key 'nipple susu' truncated at Dobu spillover token 'susu' -> 'nipple'
- finder key 'none nigeya' truncated at Dobu spillover token 'nigeya' -> 'none'
- finder key 'often tuta' truncated at Dobu spillover token 'tuta' -> 'often'
- finder key 'nothing nigeya qebweu' truncated at Dobu spillover token 'nigeya' -> 'nothing'
- finder key 'now tuta' truncated at Dobu spillover token 'tuta' -> 'now'
- finder key 'on the side' truncated at Dobu spillover token 'side' -> 'on the'
- finder key 'permanent miya' truncated at Dobu spillover token 'miya' -> 'permanent'
- finder key 'person of same' truncated at Dobu spillover token 'same' -> 'person of'
- finder key 'personal name esana' truncated at Dobu spillover token 'esana' -> 'personal name'
- finder key 'prison anuwa' truncated at Dobu spillover token 'anuwa' -> 'prison'
- finder key 'remain always miya' truncated at Dobu spillover token 'miya' -> 'remain always'
- finder key 'resist toolo' truncated at Dobu spillover token 'toolo' -> 'resist'
- finder key 'roar bwau didiga, bwau' truncated at Dobu spillover token 'bwau' -> 'roar'
- finder key 'saplings kaiwe' truncated at Dobu spillover token 'kaiwe' -> 'saplings'
- finder key 'shell igoda' truncated at Dobu spillover token 'igoda' -> 'shell'
- finder key 'shop anuwa qebe' truncated at Dobu spillover token 'anuwa' -> 'shop'
- finder key 'slave toguinuwa' truncated at Dobu spillover token 'toguinuwa' -> 'slave'
- finder key 'son natu-na' truncated at Dobu spillover token 'natu-na' -> 'son'
- finder key 'store anuwa' truncated at Dobu spillover token 'anuwa' -> 'store'
- finder key 'sunset sinala' truncated at Dobu spillover token 'sinala' -> 'sunset'
- finder key 'there gote' truncated at Dobu spillover token 'gote' -> 'there'
- finder key 'tiny gidala' truncated at Dobu spillover token 'gidala' -> 'tiny'
- finder key 'various dumadumana' truncated at Dobu spillover token 'dumadumana' -> 'various'
- finder key 'wife mwane-na' truncated at Dobu spillover token 'mwane-na' -> 'wife'
- finder key 'fresh(water) bwasi' truncated at Dobu spillover token 'bwasi' -> 'fresh'
- finder key 'snail(land) nawalae' truncated at Dobu spillover token 'nawalae' -> 'snail'
- finder key 'well(water) bwasi' truncated at Dobu spillover token 'bwasi' -> 'well'

### Fragment values dropped (1)
- finder 'away from speaker': value '-wa' is a suffix fragment, dropped

### Duplicate finder keys (1)
- 161 duplicate finder keys skipped (first wins): another, ant, arrive, at, axe, back, bark, basket, be, bear, beat, begin, bend towards, betel nut, bind, black, blow, bow, break, bunch, burn, canoe, carry, catch, cause, cease, centre, change, chant, child, clean, clear, club, coconut, cold, coral, crab, crack, cry, dance, destroy, dirty, drill, drop, drum, eye, fall, fast, fire, firestick, firm, fish spear, flap, float, food, forbid, forest, fresh, garden, gecko, give, grass, green, grow, hand, home, house, knot, land, laugh, like, lizard, lobster, long, look carefully, marriage, meal, mind, morning, mud, muddy, net, permanent, pig, place, plant, pole, present, pulse, quick, rattle, repair, ridge, rise, rot, savage, seed, shake, snap, speak, speech, stick, straight, suggest, swell, talasiwa, tap, taste, that, thick, tide, today, tomorrow, tree, ugly, uninhabited, very, vomit, wall, water, well, witch, woman

### Multi-form finder entries — first form seated (438)
- finder 'about to': 3 forms ['abe', 'batu', 'selabe-']; first seated, rest not seated
- finder 'above': 2 forms ['loetana', 'etanaya']; first seated, rest not seated
- finder 'adopt': 2 forms ['ꞌamwamwa', 'kamwamwa']; first seated, rest not seated
- finder 'adorn': 2 forms ['somwala', 'iyala']; first seated, rest not seated
- finder 'adornment': 2 forms ['iyala', 'somwala']; first seated, rest not seated
- finder 'adultery': 2 forms ['elata', 'loelata']; first seated, rest not seated
- finder 'adze': 2 forms ['ligogo', 'sinawali']; first seated, rest not seated
- finder 'agree ona': 2 forms ['leleleya', 'loina']; first seated, rest not seated
- finder 'alike': 2 forms ['eleleleya', 'elowaꞌelu']; first seated, rest not seated
- finder 'alone': 2 forms ['tebweu-', 'daisinamo']; first seated, rest not seated
- finder 'almost': 2 forms ['mase', 'abe']; first seated, rest not seated
- finder 'anchor': 2 forms ['lomu', 'ꞌaupa']; first seated, rest not seated
- finder 'and': 3 forms ['be', 'ga', 'ta']; first seated, rest not seated
- finder 'announce': 2 forms ['simana', 'eona']; first seated, rest not seated
- finder 'ant': 2 forms ['didiyauya', 'kwaime']; first seated, rest not seated
- finder 'anxious': 2 forms ['atesaꞌala', 'nuwamwau']; first seated, rest not seated
- finder 'appeal': 2 forms ['sida', 'ꞌawanoi']; first seated, rest not seated
- finder 'arrange': 2 forms ['saꞌububu', 'gibubu']; first seated, rest not seated
- finder 'arrive by canoe': 2 forms ['talaelata', 'ulita']; first seated, rest not seated
- finder 'ascend': 2 forms ['tuꞌe', 'mwela']; first seated, rest not seated
- finder 'loqaetoo': 2 forms ['sida', 'tunatoo']; first seated, rest not seated
- finder 'back': 2 forms ['gwau-na', 'gui-na']; first seated, rest not seated
- finder 'associate': 2 forms ['tolema', 'gosiya-na']; first seated, rest not seated
- finder 'at': 2 forms ['ꞌena', 'ꞌenaya']; first seated, rest not seated
- finder 'away': 2 forms ['sepala', 'yaula']; first seated, rest not seated
- finder 'axe': 2 forms ['kunuwai', 'ila']; first seated, rest not seated
- finder 'bad': 2 forms ['geyogeyoi', 'toꞌumalina']; first seated, rest not seated
- finder 'bake': 2 forms ['gabu', 'ꞌumuli']; first seated, rest not seated
- finder 'bamboo': 2 forms ['baubau', 'dumo']; first seated, rest not seated
- finder 'bank': 2 forms ['sopa', 'tupitupina']; first seated, rest not seated
- finder 'bark': 2 forms ['bwau', 'gasu']; first seated, rest not seated
- finder 'barter': 2 forms ['ꞌeusana', 'gimwane']; first seated, rest not seated
- finder 'basket': 2 forms ['kodo', 'kasuwa']; first seated, rest not seated
- finder 'bat': 2 forms ['diya', 'didibeyabeya']; first seated, rest not seated
- finder 'bathe': 2 forms ['ꞌesiwe', 'sepu']; first seated, rest not seated
- finder 'beach': 2 forms ['leꞌawa', 'dabala']; first seated, rest not seated
- finder 'beat': 2 forms ['ꞌetutu', 'sapi']; first seated, rest not seated
- finder 'beautiful': 2 forms ['ꞌalasuyasuya', 'ꞌana']; first seated, rest not seated
- finder 'qita': 2 forms ['boboꞌana', 'sinesinebwainina']; first seated, rest not seated
- finder 'before': 2 forms ['gimi', 'nugana']; first seated, rest not seated
- finder 'beg': 2 forms ['sida', 'ꞌabisida']; first seated, rest not seated
- finder 'begin': 2 forms ['eꞌale', 'lolagata']; first seated, rest not seated
- finder 'behind': 2 forms ['muli-na-ya', 'dei-na-ya']; first seated, rest not seated
- finder 'bend knee': 2 forms ['tulasa', 'ꞌaetulasa']; first seated, rest not seated
- finder 'beside': 2 forms ['dei-na-ya', 'tupitupi-na-']; first seated, rest not seated
- finder 'betray': 2 forms ['sipupu', 'telesipupu']; first seated, rest not seated
- finder 'bird': 2 forms ['manuwa', 'mekela']; first seated, rest not seated
- finder 'black': 2 forms ['gaigai-na', 'gaigaitutu-na']; first seated, rest not seated
- finder 'blow': 2 forms ['unu', 'sapi']; first seated, rest not seated
- finder 'body': 2 forms ['oo-na', 'tolobwa-na']; first seated, rest not seated
- finder 'bottom': 2 forms ['ꞌubuna', 'ꞌubuna']; first seated, rest not seated
- finder 'bow': 3 forms ['bwago', 'kopu', 'tuluwa']; first seated, rest not seated
- finder 'bowels': 2 forms ['diya-na', 'sileu-na']; first seated, rest not seated
- finder 'breadfruit': 2 forms ['daewa', 'ꞌunu']; first seated, rest not seated
- finder 'bridge': 2 forms ['ꞌebetetebala', 'tetebala']; first seated, rest not seated
- finder 'call': 3 forms ['bwaꞌo', 'bwau', 'gaba']; first seated, rest not seated
- finder 'cane': 3 forms ['ꞌuwe', 'wetui', 'yona']; first seated, rest not seated
- finder 'burn': 2 forms ['ꞌalata', 'gabu']; first seated, rest not seated
- finder 'bury': 3 forms ['siu', 'gisiusiu', 'saꞌu']; first seated, rest not seated
- finder 'business': 2 forms ['guinuwa', 'paisewa']; first seated, rest not seated
- finder 'buy': 2 forms ['gimwane', 'lagwa']; first seated, rest not seated
- finder 'by': 2 forms ['deinaya', 'deideinaya']; first seated, rest not seated
- finder 'by hand': 2 forms ['gi-', 'gie-']; first seated, rest not seated
- finder 'canoe': 3 forms ['waga', 'ꞌepoi', 'madawa']; first seated, rest not seated
- finder 'canoe pole': 2 forms ['ꞌewala', 'guna']; first seated, rest not seated
- finder 'carry': 2 forms ['etuwe', 'ꞌipo']; first seated, rest not seated
- finder 'change': 2 forms ['gibui', 'saꞌugelasa']; first seated, rest not seated
- finder 'character': 2 forms ['adeli-na', 'bubu-na']; first seated, rest not seated
- finder 'check': 2 forms ['ꞌetoboda', 'giyai']; first seated, rest not seated
- finder 'chest': 2 forms ['lumaluma-na', 'opa-na']; first seated, rest not seated
- finder 'chew': 3 forms ['guda', 'meme', 'uta']; first seated, rest not seated
- finder 'cliff': 3 forms ['babaga', 'gagaba', 'lebwaga']; first seated, rest not seated
- finder 'cloud': 2 forms ['pwana', 'yalowa']; first seated, rest not seated
- finder 'club': 2 forms ['kelepa', 'wepasi']; first seated, rest not seated
- finder 'cockatoo': 2 forms ['keyoi', 'kanagala']; first seated, rest not seated
- finder 'coconut oil': 2 forms ['bunama', 'egaga']; first seated, rest not seated
- finder 'anuwa': 2 forms ['ꞌusana', 'tabwa']; first seated, rest not seated
- finder 'collide': 2 forms ['esetupe', 'setupe']; first seated, rest not seated
- finder 'come': 3 forms ['mai', 'latu', 'latuma']; first seated, rest not seated
- finder 'come up': 2 forms ['tuꞌema', 'mwelama']; first seated, rest not seated
- finder 'coral': 3 forms ['gili', 'gilibou', 'giliegomana']; first seated, rest not seated
- finder 'coral reef': 2 forms ['ganala', 'nuwa']; first seated, rest not seated
- finder 'cost': 2 forms ['maisa', 'lagwa']; first seated, rest not seated
- finder 'counsel': 2 forms ['eona', 'emataluwa']; first seated, rest not seated
- finder 'country': 2 forms ['ꞌebeloina', 'sena']; first seated, rest not seated
- finder 'kabobo': 2 forms ['bwasa', 'talaekabobo']; first seated, rest not seated
- finder 'crack': 2 forms ['lomasamasasala', 'pwaila']; first seated, rest not seated
- finder 'crayfish': 3 forms ['ulaboꞌa', 'sisisi', 'agauu']; first seated, rest not seated
- finder 'crime': 2 forms ['loegesi', 'leꞌwa-loina']; first seated, rest not seated
- finder 'cross over': 2 forms ['abala', 'taona']; first seated, rest not seated
- finder 'crowd': 2 forms ['pwalu', 'boda']; first seated, rest not seated
- finder 'crumple': 2 forms ['nupila', 'ginupinupila']; first seated, rest not seated
- finder 'cry': 2 forms ['dedoi', 'doyauyaula']; first seated, rest not seated
- finder 'seupa': 3 forms ['tala', 'talayauyaula', 'ꞌupwa']; first seated, rest not seated
- finder 'cut out qupwa': 2 forms ['yaula', 'daba']; first seated, rest not seated
- finder 'darkness': 2 forms ['guguyoi', 'waꞌibila']; first seated, rest not seated
- finder 'dead': 2 forms ['mwawasa', 'kwaiya']; first seated, rest not seated
- finder 'decay': 2 forms ['daula', 'bila']; first seated, rest not seated
- finder 'deceive': 2 forms ['kabo', 'yubu']; first seated, rest not seated
- finder 'decide': 2 forms ['loina', 'ꞌitaesiesinuwa']; first seated, rest not seated
- finder 'cyclone': 2 forms ['lasalobu', 'wediliya']; first seated, rest not seated
- finder 'declare': 2 forms ['eona', 'simana']; first seated, rest not seated
- finder 'demolish': 2 forms ['ligeya', 'soꞌo']; first seated, rest not seated
- finder 'depart': 2 forms ['apwesa', 'tauya']; first seated, rest not seated
- finder 'descend': 2 forms ['ebusi', 'mwaꞌuta']; first seated, rest not seated
- finder 'desire': 2 forms ['nuwanuwa', 'yala']; first seated, rest not seated
- finder 'despise': 2 forms ['loꞌaegila', 'sinala']; first seated, rest not seated
- finder 'd ie': 2 forms ['mwawasa', 'kwaiya']; first seated, rest not seated
- finder 'different': 2 forms ['dumadumana', 'mali']; first seated, rest not seated
- finder 'difficult': 2 forms ['mwau', 'paisewa']; first seated, rest not seated
- finder 'dig': 4 forms ['gesowa', 'gisalasala', 'sala', 'tai']; first seated, rest not seated
- finder 'disgust': 2 forms ['nuamwau', 'nuwa-']; first seated, rest not seated
- finder 'dish': 2 forms ['gaeba', 'kaboma']; first seated, rest not seated
- finder 'district': 2 forms ['sena', 'esena']; first seated, rest not seated
- finder 'divide': 2 forms ['eguyai', 'etoweyala']; first seated, rest not seated
- finder 'divide garden': 2 forms ['laba', 'lolaba']; first seated, rest not seated
- finder 'dominion': 2 forms ['ꞌebeloina', 'loina']; first seated, rest not seated
- finder 'door': 2 forms ['ꞌawa', 'gadoi']; first seated, rest not seated
- finder 'drag': 2 forms ['lisi', 'pililisi']; first seated, rest not seated
- finder 'dream': 2 forms ['boyowa', 'madawala']; first seated, rest not seated
- finder 'drive away': 2 forms ['paꞌi', 'lolasa']; first seated, rest not seated
- finder 'drought': 2 forms ['siye', 'losiye']; first seated, rest not seated
- finder 'drum': 2 forms ['sinaa', 'pate']; first seated, rest not seated
- finder 'dry weather': 2 forms ['losiye', 'siye']; first seated, rest not seated
- finder 'dumb': 2 forms ['lidolido', 'meya-na']; first seated, rest not seated
- finder 'dwell': 2 forms ['miyami', 'loꞌasa']; first seated, rest not seated
- finder 'earlier today': 2 forms ['ꞌetamona', 'niꞌa']; first seated, rest not seated
- finder 'earth': 2 forms ['baleꞌu', 'bwaꞌa']; first seated, rest not seated
- finder 'edge': 2 forms ['sopa-na', 'tupitupi-na']; first seated, rest not seated
- finder 'educate': 2 forms ['eꞌita', 'giepanaisi']; first seated, rest not seated
- finder 'elbow': 2 forms ['kuna-na', 'nimatutu-na']; first seated, rest not seated
- finder 'talausa': 2 forms ['ꞌeusa', 'usa']; first seated, rest not seated
- finder 'end': 2 forms ['ꞌebelosalowa', 'ꞌebelosaꞌu']; first seated, rest not seated
- finder 'enemy': 2 forms ['ꞌitu', 'talauwala']; first seated, rest not seated
- finder 'epidemic': 2 forms ['muya', 'uyala']; first seated, rest not seated
- finder 'erect': 2 forms ['gietoolo', 'etoolo']; first seated, rest not seated
- finder 'evil': 2 forms ['toꞌumalina', 'geyogeyoi']; first seated, rest not seated
- finder 'exchange': 2 forms ['saꞌugelasa', 'gelasa']; first seated, rest not seated
- finder 'excrement': 2 forms ['busa', 'tae']; first seated, rest not seated
- finder 'exhort': 2 forms ['guguya', 'loguguya']; first seated, rest not seated
- finder 'expect': 2 forms ['nuwena', 'nuwayai']; first seated, rest not seated
- finder 'faeces': 2 forms ['busa', 'tae']; first seated, rest not seated
- finder 'extend': 2 forms ['giedudula', 'yasitoto']; first seated, rest not seated
- finder 'extinguish': 2 forms ['kweu', 'giekweu']; first seated, rest not seated
- finder 'fall': 2 forms ['beꞌu', 'sagu']; first seated, rest not seated
- finder 'fan': 2 forms ['loweniwenini', 'weniwenini']; first seated, rest not seated
- finder 'fat': 2 forms ['yapana', 'momonana']; first seated, rest not seated
- finder 'fearsome': 2 forms ['gadilulu', 'matausina']; first seated, rest not seated
- finder 'fell tree': 2 forms ['seꞌalo', 'tala']; first seated, rest not seated
- finder 'fellow': 2 forms ['tomota', 'tai']; first seated, rest not seated
- finder 'fertile': 2 forms ['uwaloebwaina', 'dubu']; first seated, rest not seated
- finder 'finish': 2 forms ['gumwala', 'losalowa']; first seated, rest not seated
- finder 'fire': 3 forms ['kaiwe', 'ꞌawe', 'kaiwe']; first seated, rest not seated
- finder 'firm': 3 forms ['paꞌala', 'toyasa', 'wawala']; first seated, rest not seated
- finder 'fishnet': 2 forms ['gomana', 'kopi']; first seated, rest not seated
- finder 'fix': 2 forms ['gieboboꞌana', 'gibubu']; first seated, rest not seated
- finder 'flame': 2 forms ['ꞌawesabelulu', 'sabelulu']; first seated, rest not seated
- finder 'flirt': 2 forms ['matayauyau', 'mwasosowai']; first seated, rest not seated
- finder 'float': 2 forms ['doe', 'pweula']; first seated, rest not seated
- finder 'flutter': 3 forms ['papa', 'take', 'tatagiligili']; first seated, rest not seated
- finder 'follow': 2 forms ['muli', 'muliya']; first seated, rest not seated
- finder 'fool': 2 forms ['kabaleya', 'uwauwa']; first seated, rest not seated
- finder 'forehead': 2 forms ['ꞌisawa', 'asu-na']; first seated, rest not seated
- finder 'fowl': 2 forms ['kakaleko', 'kamukamu']; first seated, rest not seated
- finder 'gable': 2 forms ['tupa', 'kwanou']; first seated, rest not seated
- finder 'full': 3 forms ['maamaana', 'maa', 'sowa']; first seated, rest not seated
- finder 'gentle': 2 forms ['menuna', 'maꞌanuaena']; first seated, rest not seated
- finder 'girl': 2 forms ['gomagweine', 'gwama']; first seated, rest not seated
- finder 'give': 2 forms ['ꞌebwaea', 'ꞌebwaya']; first seated, rest not seated
- finder 'glean': 2 forms ['ꞌelaga', 'loꞌelaꞌelagena']; first seated, rest not seated
- finder 'go down': 2 forms ['ebusi', 'mwaꞌuta']; first seated, rest not seated
- finder 'go up': 2 forms ['mwela', 'tuꞌe']; first seated, rest not seated
- finder 'god': 2 forms ['Yaubada', 'yabowaine']; first seated, rest not seated
- finder 'good': 2 forms ['boboꞌana', 'kausala']; first seated, rest not seated
- finder 'green foods': 2 forms ['pai', 'wegada']; first seated, rest not seated
- finder 'ground': 2 forms ['baleꞌu', 'bwaꞌa']; first seated, rest not seated
- finder 'grow': 2 forms ['tabwa', 'soꞌaꞌa']; first seated, rest not seated
- finder 'grumble': 2 forms ['esipolo', 'lomugi']; first seated, rest not seated
- finder 'guest': 2 forms ['owaga', 'toꞌuꞌumala']; first seated, rest not seated
- finder 'hang': 2 forms ['lelesa', 'loesana']; first seated, rest not seated
- finder 'happy': 2 forms ['gwausowala', 'uyawana']; first seated, rest not seated
- finder 'hard': 2 forms ['paꞌala', 'wawala']; first seated, rest not seated
- finder 'harm': 2 forms ['gietoꞌumali', 'unuwa']; first seated, rest not seated
- finder 'harvest': 2 forms ['ꞌetai', 'sesoi']; first seated, rest not seated
- finder 'haze': 2 forms ['muya', 'umauma']; first seated, rest not seated
- finder 'head': 2 forms ['deba-na', 'bulubulu-na']; first seated, rest not seated
- finder 'her': 2 forms ['ꞌina', 'ꞌana']; first seated, rest not seated
- finder 'hide': 2 forms ['kwaiya', 'miyakwaiya']; first seated, rest not seated
- finder 'his': 2 forms ['ꞌina', 'ꞌana']; first seated, rest not seated
- finder 'hit': 3 forms ['unuwa', 'sapi', 'tutu']; first seated, rest not seated
- finder 'hold': 2 forms ['giyai', 'alagamosi']; first seated, rest not seated
- finder 'hole': 2 forms ['gaula', 'bwale']; first seated, rest not seated
- finder 'home': 2 forms ['anuwa', 'ꞌasa']; first seated, rest not seated
- finder 'hope': 2 forms ['nuwayai', 'emisa']; first seated, rest not seated
- finder 'i': 2 forms ['ꞌaboꞌagu', 'ya']; first seated, rest not seated
- finder 'idiocy': 2 forms ['kabaleya', 'uwauwa']; first seated, rest not seated
- finder 'if': 2 forms ['ꞌabo', 'ꞌeguma']; first seated, rest not seated
- finder 'in': 2 forms ['ꞌena', 'ꞌenaya']; first seated, rest not seated
- finder 'hurt': 2 forms ['unuwa', 'ꞌabiyama']; first seated, rest not seated
- finder 'husky': 3 forms ['pagu', 'pota', 'sela']; first seated, rest not seated
- finder 'incise': 2 forms ['ladi', 'ꞌeladi']; first seated, rest not seated
- finder 'indicate': 2 forms ['eꞌita', 'simana']; first seated, rest not seated
- finder 'insect': 2 forms ['duwe', 'manumanuwa']; first seated, rest not seated
- finder 'its': 2 forms ['ꞌina', 'ꞌana']; first seated, rest not seated
- finder 'job': 2 forms ['paisewa', 'guinuwa']; first seated, rest not seated
- finder 'join': 2 forms ['gitubwe', 'tubwe']; first seated, rest not seated
- finder 'joke': 2 forms ['etete', 'tuyeya']; first seated, rest not seated
- finder 'joy': 2 forms ['gwausowala', 'uyawana']; first seated, rest not seated
- finder 'knee': 2 forms ['ꞌaetutu-na', 'ꞌaetubwe-na']; first seated, rest not seated
- finder 'knife': 2 forms ['ꞌila', 'kaila']; first seated, rest not seated
- finder 'knot': 2 forms ['sipwa', 'losipwa']; first seated, rest not seated
- finder 'know': 2 forms ['mwalatoni', 'sinapu']; first seated, rest not seated
- finder 'land': 2 forms ['bwaleꞌu', 'bwaꞌa']; first seated, rest not seated
- finder 'landslide': 2 forms ['ꞌepo', 'usu']; first seated, rest not seated
- finder 'last night': 2 forms ['guluwana', 'boga']; first seated, rest not seated
- finder 'leader': 2 forms ['tonugana', 'toanugana']; first seated, rest not seated
- finder 'least': 2 forms ['gidala', 'sedaina']; first seated, rest not seated
- finder 'keyeso': 2 forms ['kwagayau', 'mwegalu']; first seated, rest not seated
- finder 'leg let': 2 forms ['ꞌaepasapasa', 'ꞌaekwasi']; first seated, rest not seated
- finder 'length': 2 forms ['dudula', 'ꞌetopwapwa']; first seated, rest not seated
- finder 'lick': 3 forms ['loyamota', 'yamota', 'yaꞌila']; first seated, rest not seated
- finder 'lock': 3 forms ['saili', 'giboda', 'ꞌali']; first seated, rest not seated
- finder 'log': 2 forms ['kaiwe', 'kegabugabu']; first seated, rest not seated
- finder 'loin leaf': 2 forms ['waꞌila', 'alai']; first seated, rest not seated
- finder 'long ago': 2 forms ['laitunei', 'lowaenei']; first seated, rest not seated
- finder 'lost': 2 forms ['kwaiya', 'kwani']; first seated, rest not seated
- finder 'male': 2 forms ['ꞌoloto', 'meꞌolotona']; first seated, rest not seated
- finder 'mash food': 2 forms ['dai', 'gibilabila']; first seated, rest not seated
- finder 'master': 2 forms ['ꞌinapwana', 'toloina']; first seated, rest not seated
- finder 'messenger': 2 forms ['topiliyaleyale', 'ale']; first seated, rest not seated
- finder 'mimic': 2 forms ['ꞌetete', 'etotowana']; first seated, rest not seated
- finder 'mine': 2 forms ['ꞌigu', 'ꞌagu']; first seated, rest not seated
- finder 'mix': 2 forms ['einisa', 'ili']; first seated, rest not seated
- finder 'moist': 2 forms ['pwasa', 'nuta']; first seated, rest not seated
- finder 'most yau': 2 forms ['wawasae', 'yau']; first seated, rest not seated
- finder 'mouse': 2 forms ['kokolaka', 'kikiyalu']; first seated, rest not seated
- finder 'move': 3 forms ['etapewa', 'loniu', 'logala']; first seated, rest not seated
- finder 'my': 2 forms ['ꞌigu', 'ꞌagu']; first seated, rest not seated
- finder 'needle': 2 forms ['siyona', 'siyaluma']; first seated, rest not seated
- finder 'nephew': 2 forms ['natu-na', 'waa-na']; first seated, rest not seated
- finder 'net': 2 forms ['gomana', 'kopi']; first seated, rest not seated
- finder 'niece': 2 forms ['natu-na', 'waa-na']; first seated, rest not seated
- finder 'obtain': 2 forms ['ꞌewa', 'loba']; first seated, rest not seated
- finder 'ocean': 2 forms ['ola', 'bwagabwaga']; first seated, rest not seated
- finder 'octopus': 2 forms ['buyuwa', 'koita']; first seated, rest not seated
- finder 'odour': 2 forms ['kaiba', 'maina']; first seated, rest not seated
- finder 'not': 2 forms ['nigeya', 'geyaꞌabo']; first seated, rest not seated
- finder 'old woman': 2 forms ['ilemwaya', 'kaiyale']; first seated, rest not seated
- finder 'on': 3 forms ['ena', 'ꞌenaya', 'ꞌetanaya']; first seated, rest not seated
- finder 'only': 3 forms ['daita', 'namo', '-mo']; first seated, rest not seated
- finder 'open': 2 forms ['ꞌegeꞌegegena', 'gigegena']; first seated, rest not seated
- finder 'oppose': 2 forms ['elisilisi', 'ꞌetoboda']; first seated, rest not seated
- finder 'pain': 2 forms ['uya', 'lomagisubu']; first seated, rest not seated
- finder 'pandanus': 2 forms ['sebulu', 'sagusagu']; first seated, rest not seated
- finder 'outside': 2 forms ['atamana', 'ꞌetaulu']; first seated, rest not seated
- finder 'our': 4 forms ['ꞌima', 'ꞌama', 'ꞌida', 'ꞌada']; first seated, rest not seated
- finder 'over': 2 forms ['ataona', 'bala']; first seated, rest not seated
- finder 'overcast': 2 forms ['gugula', 'ubi']; first seated, rest not seated
- finder 'parcel': 2 forms ['nugwa', 'wadu']; first seated, rest not seated
- finder 'parent': 2 forms ['tama-na', 'sina-na']; first seated, rest not seated
- finder 'peace': 2 forms ['guguya', 'nuwasiwalowa']; first seated, rest not seated
- finder 'pearl shell': 2 forms ['giniube', 'kaila']; first seated, rest not seated
- finder 'qetagowa': 3 forms ['giyaꞌila', 'nau', 'yaꞌila']; first seated, rest not seated
- finder 'picnic': 2 forms ['loisu', 'miyasalusalu']; first seated, rest not seated
- finder 'piece': 2 forms ['senasenami-', 'tupwa-']; first seated, rest not seated
- finder 'pigtrap': 3 forms ['saꞌe', 'saꞌewata', 'siusiu']; first seated, rest not seated
- finder 'pinch': 2 forms ['gibaula', 'gidobwa']; first seated, rest not seated
- finder 'place': 2 forms ['sena', 'esena']; first seated, rest not seated
- finder 'plait': 2 forms ['meta', 'yona']; first seated, rest not seated
- finder 'point': 2 forms ['mata-na', 'ꞌubusu-na']; first seated, rest not seated
- finder 'poison': 3 forms ['bolausa', 'lausa', 'tuwa']; first seated, rest not seated
- finder 'pole': 2 forms ['guna', 'ꞌewala']; first seated, rest not seated
- finder 'polygamy': 2 forms ['ꞌaseluwa', 'ꞌasetoi']; first seated, rest not seated
- finder 'postpone': 2 forms ['saꞌuila', 'upaila']; first seated, rest not seated
- finder 'prayer': 2 forms ['sida', 'ꞌawanoi']; first seated, rest not seated
- finder 'pregnant': 2 forms ['ꞌeuwana', 'suma']; first seated, rest not seated
- finder 'press coconut': 2 forms ['bibi', 'wawa']; first seated, rest not seated
- finder 'price': 2 forms ['maisa', 'lagwa']; first seated, rest not seated
- finder 'pride': 2 forms ['nuwatuꞌe', 'gagasa']; first seated, rest not seated
- finder 'prohibition': 2 forms ['geya', 'geyaꞌabo']; first seated, rest not seated
- finder 'protect': 2 forms ['abodaboda', 'ꞌitaꞌiꞌita']; first seated, rest not seated
- finder 'proud': 2 forms ['gagasa', 'nuwatuꞌe']; first seated, rest not seated
- finder 'pulpy': 2 forms ['sabilabila', 'bilabila']; first seated, rest not seated
- finder 'question': 2 forms ['enaida', 'eona']; first seated, rest not seated
- finder 'punish': 3 forms ['loina', 'sapi', 'eꞌisa']; first seated, rest not seated
- finder 'purse': 2 forms ['pilimuliya', 'paꞌi']; first seated, rest not seated
- finder 'quite so': 3 forms ['tuga', 'tugama', 'ona']; first seated, rest not seated
- finder 'rain': 2 forms ['ꞌusana', 'sugusugu']; first seated, rest not seated
- finder 'rain storm': 2 forms ['gabaita', 'kwau']; first seated, rest not seated
- finder 'raise': 2 forms ['gilagasi', 'etoolo']; first seated, rest not seated
- finder 'rash': 2 forms ['sipoma', 'gwaya']; first seated, rest not seated
- finder 'rat': 2 forms ['kikiyalu', 'kokolaka']; first seated, rest not seated
- finder 'rattle': 3 forms ['kepula', 'ketala', 'kwesala']; first seated, rest not seated
- finder 'raw': 2 forms ['koda', 'mamaꞌina']; first seated, rest not seated
- finder 'recently': 2 forms ['bogamo', 'Iowa']; first seated, rest not seated
- finder 'regret': 2 forms ['nuwamwau', 'matasubu']; first seated, rest not seated
- finder 'rejoice': 2 forms ['gwausowala', 'uyawana']; first seated, rest not seated
- finder 'relate': 2 forms ['emwasala', 'etetela']; first seated, rest not seated
- finder 'release': 2 forms ['gisine', 'liꞌama']; first seated, rest not seated
- finder 'rely on': 2 forms ['emise', 'tugadala']; first seated, rest not seated
- finder 'remain': 2 forms ['miya', 'miyami']; first seated, rest not seated
- finder 'remove': 2 forms ['ꞌewa', 'tauye-']; first seated, rest not seated
- finder 'repair': 2 forms ['gieboboꞌana', 'gibubu']; first seated, rest not seated
- finder 'reply': 2 forms ['eꞌisa', 'onalimana']; first seated, rest not seated
- finder 'report': 2 forms ['simana', 'ale']; first seated, rest not seated
- finder 'revenge': 2 forms ['eꞌisa', 'eꞌowa']; first seated, rest not seated
- finder 'rigid': 2 forms ['toyasa', 'toyasina']; first seated, rest not seated
- finder 'rip': 2 forms ['sasa', 'talasabusabu']; first seated, rest not seated
- finder 'rise': 2 forms ['toolo', 'tuꞌe']; first seated, rest not seated
- finder 'river': 2 forms ['ꞌawabwasi', 'bwasi']; first seated, rest not seated
- finder 'rock': 2 forms ['gulewa', 'nadinadi']; first seated, rest not seated
- finder 'roll': 2 forms ['ebunibuni', 'lobunibuni']; first seated, rest not seated
- finder 'roll stone': 2 forms ['puli', 'epuli']; first seated, rest not seated
- finder 'rotten': 2 forms ['bilabilana', 'mwaulu']; first seated, rest not seated
- finder 'rough': 2 forms ['daka', 'lodakdaka']; first seated, rest not seated
- finder 'roughly': 2 forms ['toila', 'wapusowala']; first seated, rest not seated
- finder 'rubbish': 2 forms ['libi', 'sumwana']; first seated, rest not seated
- finder 'rumble': 3 forms ['dudu', 'gololo', 'tekoteko']; first seated, rest not seated
- finder 'run away': 2 forms ['pilisine', 'dena']; first seated, rest not seated
- finder 'salt': 2 forms ['kalita', 'ola']; first seated, rest not seated
- finder 'say': 3 forms ['gwae', 'ona', 'ꞌmana']; first seated, rest not seated
- finder 'scatter': 2 forms ['lelewana', 'loesawala']; first seated, rest not seated
- finder 'scoop net': 2 forms ['kona', 'ꞌona']; first seated, rest not seated
- finder 'scorch': 2 forms ['tudimwa', 'taowa']; first seated, rest not seated
- finder 'seafood': 2 forms ['mwalatai', 'olaola']; first seated, rest not seated
- finder 'secretly': 2 forms ['gau', 'maꞌula']; first seated, rest not seated
- finder 'section': 2 forms ['sena', 'tupwa']; first seated, rest not seated
- finder 'secure': 2 forms ['gilosipwa', 'yona']; first seated, rest not seated
- finder 'sell': 2 forms ['gimwane', 'lagwa']; first seated, rest not seated
- finder 'servant': 2 forms ['ꞌaliꞌei', 'toguinuwa']; first seated, rest not seated
- finder 'serves you right': 2 forms ['eꞌina', 'ta']; first seated, rest not seated
- finder 'sew': 2 forms ['giluma', 'saila']; first seated, rest not seated
- finder 'shake': 3 forms ['dedela', 'neko', 'tatataa']; first seated, rest not seated
- finder 'sharpen': 2 forms ['yaꞌila', 'ꞌisi']; first seated, rest not seated
- finder 'silly': 3 forms ['kabaleya', 'uwauwa', 'kaituli']; first seated, rest not seated
- finder 'sink': 2 forms ['dalala', 'damana']; first seated, rest not seated
- finder 'sister': 2 forms ['tasi-na', 'nuu-na']; first seated, rest not seated
- finder 'size': 2 forms ['sinabwa', 'etopwapwa']; first seated, rest not seated
- finder 'skirt': 2 forms ['dobe', 'oluolu']; first seated, rest not seated
- finder 'slant': 2 forms ['lokwalawa', 'pagege']; first seated, rest not seated
- finder 'sleep': 2 forms ['ꞌeno', 'ꞌenomwataya']; first seated, rest not seated
- finder 'slide': 2 forms ['usu', 'ꞌepo']; first seated, rest not seated
- finder 'snake': 3 forms ['kaiwala', 'koikoi', 'mwata']; first seated, rest not seated
- finder 'sob': 2 forms ['domusimusi', 'puꞌu']; first seated, rest not seated
- finder 'soft': 2 forms ['menuna', 'nuwa']; first seated, rest not seated
- finder 'soil': 2 forms ['baleꞌu', 'bwaꞌa']; first seated, rest not seated
- finder 'soiled': 2 forms ['biꞌi', 'baila']; first seated, rest not seated
- finder 'some': 2 forms ['ꞌaina', 'ꞌaidi']; first seated, rest not seated
- finder 'sorcerer': 2 forms ['tobalau', 'toꞌoba']; first seated, rest not seated
- finder 'sound': 2 forms ['nono', 'ꞌenana']; first seated, rest not seated
- finder 'sour': 2 forms ['maiyuyu', 'malimali']; first seated, rest not seated
- finder 'source': 2 forms ['ꞌalena', 'ꞌununa']; first seated, rest not seated
- finder 'speak': 3 forms ['ona', 'gwae', 'loꞌae']; first seated, rest not seated
- finder 'sprinkle': 2 forms ['seula', 'siwalolo']; first seated, rest not seated
- finder 'equpwa': 2 forms ['losaiya', 'saiya']; first seated, rest not seated
- finder 'squeeze': 2 forms ['bibi', 'gibibi']; first seated, rest not seated
- finder 'standard': 2 forms ['etopwapwa', 'laba']; first seated, rest not seated
- finder 'steer': 3 forms ['masi', 'pwalowa', 'kuliga']; first seated, rest not seated
- finder 'stone': 2 forms ['gulewa', 'nadinadi']; first seated, rest not seated
- finder 'stoop': 2 forms ['kopu', 'tuluwa']; first seated, rest not seated
- finder 'stop': 3 forms ['ꞌetoboda', 'kweu', 'losaꞌu']; first seated, rest not seated
- finder 'giewaiwai': 2 forms ['gimatuwa', 'loepalu']; first seated, rest not seated
- finder 'stretch': 2 forms ['lisi', 'yasitoto']; first seated, rest not seated
- finder 'sapi': 2 forms ['sisiꞌowa', 'unuwa']; first seated, rest not seated
- finder 'student': 2 forms ['toꞌetoladi', 'tonono']; first seated, rest not seated
- finder 'stumble': 2 forms ['esetupe', 'setupe']; first seated, rest not seated
- finder 'sulky': 2 forms ['boluma', 'kadili']; first seated, rest not seated
- finder 'supply': 2 forms ['ꞌebwaya', 'ꞌebwaea']; first seated, rest not seated
- finder 'suspend': 2 forms ['tabe', 'loesana']; first seated, rest not seated
- finder 'sweep': 2 forms ['siyayowa', 'talauta']; first seated, rest not seated
- finder 'swell': 2 forms ['pulu', 'seseya']; first seated, rest not seated
- finder 'tale': 3 forms ['tetela', 'emwasala', 'simana']; first seated, rest not seated
- finder 'tall': 2 forms ['dudulana', 'kesolana']; first seated, rest not seated
- finder 'tap': 3 forms ['ꞌaukeke', 'keke', 'pate']; first seated, rest not seated
- finder 'task': 2 forms ['guinuwa', 'paisewa']; first seated, rest not seated
- finder 'tell': 2 forms ['eona', 'simana']; first seated, rest not seated
- finder 'thankyou': 2 forms ['kagutoki', 'kamatoki']; first seated, rest not seated
- finder 'that': 3 forms ['gote', 'nate', 'nina']; first seated, rest not seated
- finder 'the': 2 forms ['ꞌebweuna', 'nina']; first seated, rest not seated
- finder 'their': 2 forms ['ꞌidi', 'ꞌadi']; first seated, rest not seated
- finder 'thief': 2 forms ['toꞌipwala', 'toanawala']; first seated, rest not seated
- finder 'thigh': 2 forms ['ꞌae-na', 'bwadaga-na']; first seated, rest not seated
- finder 'think': 2 forms ['nuwa', 'nuwanuwa']; first seated, rest not seated
- finder 'those': 2 forms ['nidi', 'gotedi']; first seated, rest not seated
- finder 'throat': 2 forms ['maga-na', 'tonaꞌa-na']; first seated, rest not seated
- finder 'throb of heart': 2 forms ['gamala', 'taꞌala']; first seated, rest not seated
- finder 'thrust': 2 forms ['ꞌausepala', 'tusepala']; first seated, rest not seated
- finder 'tidy': 2 forms ['saꞌububu', 'ꞌatububu']; first seated, rest not seated
- finder 'tie knot': 3 forms ['losipwa', 'paima', 'so']; first seated, rest not seated
- finder 'tiny': 2 forms ['wawasae', 'gidala']; first seated, rest not seated
- finder 'lomatemate': 2 forms ['neneta', 'tabubu']; first seated, rest not seated
- finder 'to': 2 forms ['ꞌena', 'ꞌenaya']; first seated, rest not seated
- finder 'touch': 2 forms ['gitoo', 'gigaila']; first seated, rest not seated
- finder 'towards': 2 forms ['ꞌena', 'ꞌenaya']; first seated, rest not seated
- finder 'train': 2 forms ['eꞌita', 'giepanaisi']; first seated, rest not seated
- finder 'travel': 2 forms ['tauya', 'ꞌadau']; first seated, rest not seated
- finder 'turn': 4 forms ['bui', 'gibui', 'sakowasi', 'sana']; first seated, rest not seated
- finder 'twist': 2 forms ['giwasi', 'wasi']; first seated, rest not seated
- finder 'uncle': 2 forms ['tama-na', 'waa-na']; first seated, rest not seated
- finder 'uncooked': 2 forms ['kodo', 'mamaꞌina']; first seated, rest not seated
- finder 'agalauna': 2 forms ['ubunana', 'siyasiyana']; first seated, rest not seated
- finder 'undo': 2 forms ['liꞌama', 'ligeya']; first seated, rest not seated
- finder 'unhappy': 2 forms ['nuwamwau', 'nuwana']; first seated, rest not seated
- finder 'vain': 2 forms ['gagasa', 'nuwatuꞌe']; first seated, rest not seated
- finder 'unite': 2 forms ['gitubwe', 'tuepai']; first seated, rest not seated
- finder 'unloose': 2 forms ['liꞌama', 'ligeya']; first seated, rest not seated
- finder 'upper part': 2 forms ['etanana', 'tabwana']; first seated, rest not seated
- finder 'upwards': 2 forms ['lagata', 'ꞌoyaꞌa']; first seated, rest not seated
- finder 'us': 2 forms ['ꞌaboꞌama', 'ꞌaboꞌada']; first seated, rest not seated
- finder 'vein': 2 forms ['walowalona', 'walona']; first seated, rest not seated
- finder 'walk': 2 forms ['adadana', 'lopilidadana']; first seated, rest not seated
- finder 'walk slowly': 2 forms ['kadede', 'silele']; first seated, rest not seated
- finder 'visitor': 2 forms ['ꞌowaga', 'wagawaga']; first seated, rest not seated
- finder 'war': 2 forms ['saiya', 'kaleya']; first seated, rest not seated
- finder 'wash': 2 forms ['esiwe', 'ꞌutui']; first seated, rest not seated
- finder 'wasp': 2 forms ['gumo', 'uweuwe']; first seated, rest not seated
- finder 'water brackish': 2 forms ['doelu', 'solupa']; first seated, rest not seated
- finder 'waver': 2 forms ['loniu', 'enuwanaluwa']; first seated, rest not seated
- finder 'weak': 2 forms ['taba', 'neneta']; first seated, rest not seated
- finder 'who': 3 forms ['yaita', 'yaisigei', 'yaisigedi']; first seated, rest not seated
- finder 'widow': 2 forms ['kwabula', 'ꞌwabula']; first seated, rest not seated
- finder 'widower': 2 forms ['kumata', 'ꞌumata']; first seated, rest not seated
- finder 'wind': 2 forms ['mana', 'yagila']; first seated, rest not seated
- finder 'north-east': 2 forms ['bomatu', 'yaibudi']; first seated, rest not seated
- finder 'west': 2 forms ['ebwaga', 'kwaibwaga']; first seated, rest not seated
- finder 'witch': 2 forms ['kalawe', 'welabana']; first seated, rest not seated
- finder 'with': 2 forms ['ma-', 'maꞌiya-na']; first seated, rest not seated
- finder 'woman of': 2 forms ['sine', 'waine']; first seated, rest not seated
- finder 'wonder': 2 forms ['nuwaowana', 'nuwa-na']; first seated, rest not seated
- finder 'wooden dish': 2 forms ['gaeba', 'kaboma']; first seated, rest not seated
- finder 'work': 2 forms ['paisewa', 'guinuwa']; first seated, rest not seated
- finder 'wrap': 2 forms ['nunuma', 'nugwa']; first seated, rest not seated
- finder 'wrist': 2 forms ['kuna-na', 'nimakuku-na']; first seated, rest not seated
- finder 'yam': 3 forms ['bebai', 'kwateya', 'siyakutu']; first seated, rest not seated
- finder 'yellow': 2 forms ['laulauna', 'lau']; first seated, rest not seated
- finder 'yodel': 2 forms ['weku', 'lowe']; first seated, rest not seated
- finder 'you': 4 forms ['ꞌoyo', 'ꞌu', 'ꞌomi', 'wa']; first seated, rest not seated
- finder 'your': 4 forms ['ꞌimu', 'ꞌamu', 'ꞌimi', 'ꞌami']; first seated, rest not seated

### Main-section entries skipped as front matter / preface (148)
- main entry skipped (capitalised headword, front matter/proper): 'David' / 'and Daphne Lithgow'
- main entry skipped (headword is an English preface word, not attested Dobu): 'based' / 'on the work of Rev. J. Dixon'
- main entry skipped (capitalised headword, front matter/proper): 'This' / 'book has been produced as part of the project:'
- main entry skipped (capitalised headword, front matter/proper): 'Indigenous' / 'language Groups in Papua New Guinea.”'
- main entry skipped (capitalised headword, front matter/proper): 'Printed' / 'by the S.I.L. Press'
- main entry skipped (headword is an English preface word, not attested Dobu): 'various' / 'changes in spelling since then. This present dictionary in'
- main entry skipped (capitalised headword, front matter/proper): 'Letters' / 'used in writing Dobu are:'
- main entry skipped (capitalised headword, front matter/proper): 'We' / 'no longer use r, as I and r are variations of the same'
- main entry skipped (headword is an English preface word, not attested Dobu): 'sound' / 'in Dobu.'
- main entry skipped (capitalised headword, front matter/proper): 'The' / 'glottal, written q, is not a letter in English, but it is in'
- main entry skipped (headword is an English preface word, not attested Dobu): 'spelling' / 'is the glottal.'
- main entry skipped (headword is an English preface word, not attested Dobu): 'source' / 'of happening'
- main entry skipped (capitalised headword, front matter/proper): 'So' / 'it is important to know where the glottal is in words and to'
- main entry skipped (headword is an English preface word, not attested Dobu): 'always' / 'write it. In spelling aloud, it is good to say saqe as s-a-'
- main entry skipped (headword is an English preface word, not attested Dobu): 'where' / 'it is in a word.'
- main entry skipped (capitalised headword, front matter/proper): 'Because' / 'people are often unsure whether there is a glottal at'
- main entry skipped (headword is an English preface word, not attested Dobu): 'beginning' / 'with a glottal before those without, e.g. qa, then a, b,'
- main entry skipped (capitalised headword, front matter/proper): 'In' / 'this dictionary they are spelt as qw to follow the pattern'
- main entry skipped (headword is an English preface word, not attested Dobu): 'where' / 'glottal replaces the k.'
- main entry skipped (capitalised headword, front matter/proper): 'For' / 'qoa and qoe words see qwa and qwe in the dictionary.'
- main entry skipped (capitalised headword, front matter/proper): 'Consonants' / 'are pronouced approximately as in'
- main entry skipped (capitalised headword, front matter/proper): 'Vowels' / 'are as follows:'
- main entry skipped (preface/meta, gloss discusses English): 'a' / 'as in English part'
- main entry skipped (preface/meta, gloss discusses English): 'e' / 'as in English egg'
- main entry skipped (preface/meta, gloss discusses English): 'i' / 'as in English been'
- main entry skipped (preface/meta, gloss discusses English): 'o' / 'as in English port'
- main entry skipped (preface/meta, gloss discusses English): 'u' / 'as in English boot'
- main entry skipped (headword is an English preface word, not attested Dobu): 'bubula' / 'plaited coconut leaf mat'
- main entry skipped (headword is an English preface word, not attested Dobu): 'duwatete' / 'ridges on mountain side'
- main entry skipped (digit): 'edididi' / 'to wrestle, struggle (2 people)'
- main entry skipped (headword is an English preface word, not attested Dobu): 'epopo' / 'all together'
- main entry skipped (headword is an English preface word, not attested Dobu): 'small' / 'heaps of stone, food'
- main entry skipped (headword is an English preface word, not attested Dobu): 'galiyasekukuyana' / 'unripe'
- main entry skipped (headword is an English preface word, not attested Dobu): 'geyageyada' / 'pumice'
- main entry skipped (headword is an English preface word, not attested Dobu): 'thought' / 'to be difficult'
- main entry skipped (headword is an English preface word, not attested Dobu): 'with' / 'earth'
- main entry skipped (digit): 'gonagona' / 'early morning, 6-8 a.m.'
- main entry skipped (headword is an English preface word, not attested Dobu): 'keyeso' / 'leaves for covering food in cooking pot'
- main entry skipped (headword is an English preface word, not attested Dobu): 'kwalama' / 'to husk coconut'
- main entry skipped (headword is an English preface word, not attested Dobu): 'poor' / 'garden, lack of food'
- main entry skipped (headword is an English preface word, not attested Dobu): 'something' / 'at them'
- main entry skipped (capitalised headword, front matter/proper): 'Iowa' / 'day before yesterday, recently'
- main entry skipped (headword is an English preface word, not attested Dobu): 'lulutou-na' / 'spine'
- main entry skipped (headword is an English preface word, not attested Dobu): 'madidaba' / 'birthname'
- main entry skipped (headword is an English preface word, not attested Dobu): 'magomwagomwana' / 'hollow'
- main entry skipped (digit): 'megwama-na' / 'younger of 2 brothers, sisters'
- main entry skipped (digit): 'momoluwa' / 'to bind 2 things together'
- main entry skipped (digit): 'momotoi' / 'to bind 3 things together'
- main entry skipped (digit): 'momowata' / 'to bind 4 things together'
- main entry skipped (headword is an English preface word, not attested Dobu): 'mui' / '& v.t.i. odour, smell; to smell'
- main entry skipped (headword is an English preface word, not attested Dobu): 'sucking' / 'stage'
- main entry skipped (headword is an English preface word, not attested Dobu): 'name' / 'only'
- main entry skipped (digit): 'natala' / 'large uninhabited space between 2 villages'
- main entry skipped (headword is an English preface word, not attested Dobu): 'may' / 'be I, you, he, we, you or they. So nuagu qi boboqana is my'
- main entry skipped (headword is an English preface word, not attested Dobu): 'mind' / 'is contented, or I have no hard feelings'
- main entry skipped (capitalised headword, front matter/proper): 'Many' / 'people now spell qoa and qoe words as qwa and qwe.'
- main entry skipped (capitalised headword, front matter/proper): 'Both' / 'spellings are included in this book.'
- main entry skipped (headword is an English preface word, not attested Dobu): 'hills' / 'or mountains'
- main entry skipped (capitalised headword, front matter/proper): 'Ola' / 'sea, seawater'
- main entry skipped (capitalised headword, front matter/proper): 'Olaola' / 'seafoods'
- main entry skipped (capitalised headword, front matter/proper): 'Ole' / 'prepare fire, add wood to fire'
- main entry skipped (capitalised headword, front matter/proper): 'OO-na' / 'body'
- main entry skipped (headword is an English preface word, not attested Dobu): 'popola' / 'to cut branches in small pieces, clear new garden'
- main entry skipped (capitalised headword, front matter/proper): 'Saba' / '& v.t. facemark; to mark facemark'
- main entry skipped (capitalised headword, front matter/proper): 'Saba' / 'completely'
- main entry skipped (capitalised headword, front matter/proper): 'Sabi' / 'in order to'
- main entry skipped (headword is an English preface word, not attested Dobu): 'samana' / 'to be sexually stirred (male)'
- main entry skipped (capitalised headword, front matter/proper): 'Sana' / 'meaning “exceedingly”'
- main entry skipped (capitalised headword, front matter/proper): 'Sena' / 'place, district'
- main entry skipped (headword is an English preface word, not attested Dobu): 'seupa' / 'to cut through something with one cut'
- main entry skipped (capitalised headword, front matter/proper): 'Siba' / 'to shape wood to match another piece'
- main entry skipped (capitalised headword, front matter/proper): 'Sida' / '& v.t.i pray, request; to be beseech'
- main entry skipped (capitalised headword, front matter/proper): 'Sigana' / 'to creep up (war, stealing, sorcery)'
- main entry skipped (capitalised headword, front matter/proper): 'Sikale' / '& v.t. cork, stopper; to cork'
- main entry skipped (capitalised headword, front matter/proper): 'Sikwa' / '& v.t. noose, snare; to snare'
- main entry skipped (capitalised headword, front matter/proper): 'Sila' / 'tree leaves which are used as sand paper'
- main entry skipped (capitalised headword, front matter/proper): 'Sila' / 'to heal (wound)'
- main entry skipped (capitalised headword, front matter/proper): 'Silawa' / 'to have grey skin because of lack of bathing, or skin diseas'
- main entry skipped (capitalised headword, front matter/proper): 'Silele' / 'to walk, move slowly (as canoe)'
- main entry skipped (capitalised headword, front matter/proper): 'Sileu-na' / 'bowels'
- main entry skipped (capitalised headword, front matter/proper): 'Silili' / 'to groan faintly with pain or sickness'
- main entry skipped (capitalised headword, front matter/proper): 'Silolo' / 'to exude'
- main entry skipped (capitalised headword, front matter/proper): 'Simana' / 'to give report, tell'
- main entry skipped (capitalised headword, front matter/proper): 'Simana' / 'report, evidence'
- main entry skipped (capitalised headword, front matter/proper): 'Sinaa' / 'large drum'
- main entry skipped (capitalised headword, front matter/proper): 'Sinaaepatuna' / 'resisting temptation, resisting vomiting at revolting'
- main entry skipped (capitalised headword, front matter/proper): 'Sinaia' / '& v.t. scorn; to despise'
- main entry skipped (capitalised headword, front matter/proper): 'Sinauli' / 'mat of plaited coconut leaf'
- main entry skipped (capitalised headword, front matter/proper): 'Sine' / 'away from eg . pilisine - run away from'
- main entry skipped (capitalised headword, front matter/proper): 'Sine' / 'a woman, in the sense of a female inhabitant of e.g. Sine Do'
- main entry skipped (headword is an English preface word, not attested Dobu): 'is' / 'a woman of Dobu'
- main entry skipped (capitalised headword, front matter/proper): 'Sinetai' / 'woman unacquainted with witchcraft'
- main entry skipped (capitalised headword, front matter/proper): 'Sipa' / 'pandanus palm leaves'
- main entry skipped (capitalised headword, front matter/proper): 'Sipoma' / '& v.i. skin disease, ringworm, tinea'
- main entry skipped (capitalised headword, front matter/proper): 'Sipu' / 'cat'
- main entry skipped (capitalised headword, front matter/proper): 'Sipupu' / 'to betray by word of mouth'
- main entry skipped (capitalised headword, front matter/proper): 'Sipwa' / '& n. to tie string; string knotted to tell days'
- main entry skipped (capitalised headword, front matter/proper): 'Sita' / 'sleeping mat'
- main entry skipped (capitalised headword, front matter/proper): 'Sill' / 'to bury'
- main entry skipped (capitalised headword, front matter/proper): 'Siwa' / 'to pour (water, food, articles out of basket)'
- main entry skipped (capitalised headword, front matter/proper): 'Siwa' / 'heap, pile'
- main entry skipped (capitalised headword, front matter/proper): 'Siyaiyowa' / '& v.t. broom; to sweep'
- main entry skipped (capitalised headword, front matter/proper): 'Siye' / 'dry weather, drought'
- main entry skipped (capitalised headword, front matter/proper): 'SO' / 'vbl. part, meaning “to tie”'
- main entry skipped (capitalised headword, front matter/proper): 'SObu' / 'to jump from height, jump from canoe into sea'
- main entry skipped (capitalised headword, front matter/proper): 'SOepaꞌi' / 'to bind person or animal to post or piece of timber'
- main entry skipped (capitalised headword, front matter/proper): 'SOꞌi' / 'to be late, slow'
- main entry skipped (capitalised headword, front matter/proper): 'SOita' / 'to refuse'
- main entry skipped (capitalised headword, front matter/proper): 'SOkuku' / 'suck fruit audibly'
- main entry skipped (capitalised headword, front matter/proper): 'SOlu' / 'to bear (bananas)'
- main entry skipped (capitalised headword, front matter/proper): 'SOlu' / 'to stir pudding (mono)'
- main entry skipped (capitalised headword, front matter/proper): 'SO' / 'lu pa n. brackish water'
- main entry skipped (capitalised headword, front matter/proper): 'SOninisa' / 'to suck fruit audibly'
- main entry skipped (capitalised headword, front matter/proper): 'SOO-na' / 'something indespensible to one’s work, welfare'
- main entry skipped (capitalised headword, front matter/proper): 'SOpa-na' / 'lips, bank of river, edge of cup, dish, canoe'
- main entry skipped (capitalised headword, front matter/proper): 'SOpila' / 'to jump from place to place (some fish, maggots, lice)'
- main entry skipped (capitalised headword, front matter/proper): 'SOpu' / 'to set (sun)'
- main entry skipped (capitalised headword, front matter/proper): 'SOSO' / '& v.i. urine, bladder; to urinate'
- main entry skipped (capitalised headword, front matter/proper): 'SOwa' / 'to be full (house of people, box of goods)'
- main entry skipped (capitalised headword, front matter/proper): 'SOwala' / 'to stand on end (hair): gamwasowala, gwausowala'
- main entry skipped (capitalised headword, front matter/proper): 'SUbodaboda' / 'to prevent someone from departing'
- main entry skipped (capitalised headword, front matter/proper): 'Slii' / 'to shave'
- main entry skipped (capitalised headword, front matter/proper): 'SUla' / 'to sew sago leaves into lengths for thatching (also badi ato'
- main entry skipped (capitalised headword, front matter/proper): 'SUla' / 'string of fish, bunch of bananas'
- main entry skipped (capitalised headword, front matter/proper): 'SUli' / 'taro sucker'
- main entry skipped (capitalised headword, front matter/proper): 'SUlutOO' / 'to touch with stick to see what it is, test hole to see how'
- main entry skipped (headword is an English preface word, not attested Dobu): 'deep' / 'or if empty'
- main entry skipped (headword is an English preface word, not attested Dobu): 'sumwagidi' / 'to carry on hip or under arm'
- main entry skipped (capitalised headword, front matter/proper): 'SUSaila' / 'to increase in population'
- main entry skipped (capitalised headword, front matter/proper): 'SUSU-na' / '(her)breast'
- main entry skipped (capitalised headword, front matter/proper): 'SUSUkwa' / 'banana sucker'
- main entry skipped (capitalised headword, front matter/proper): 'SUSUmata-na' / 'nipple of breast'
- main entry skipped (capitalised headword, front matter/proper): 'SUwanewane' / 'to live together (different people, tribes)'
- main entry skipped (capitalised headword, front matter/proper): 'SUya' / 'to disembark (people), to land (cargo), to dance (women)'
- main entry skipped (digit): 'tabwaꞌulaboꞌa' / '2 coconuts growing from one seed'
- main entry skipped (digit): 'taladaka' / '2 edged club with serrated edges'
- main entry skipped (headword is an English preface word, not attested Dobu): 'talausa' / 'to load cargo on canoe'
- main entry skipped (headword is an English preface word, not attested Dobu): 'talaweyala' / 'to split something'
- main entry skipped (headword is an English preface word, not attested Dobu): 'remove' / 'dirt'
- main entry skipped (capitalised headword, front matter/proper): 'Ubala' / 'war at sea'
- main entry skipped (capitalised headword, front matter/proper): 'USa' / 'to load cargo on canoe, embark people'
- main entry skipped (capitalised headword, front matter/proper): 'USU' / '& v.i. landslide; to slide (land)'
- main entry skipped (capitalised headword, front matter/proper): 'These' / 'words are traditionally spelt qoa and qoe'
- main entry skipped (headword is an English preface word, not attested Dobu): 'permission' / 'to do so'
- main entry skipped (digit): 'weyala' / 'to divide into 2 parts'
- main entry skipped (capitalised headword, front matter/proper): 'WOWOli' / 'strong wind'
- main entry skipped (digit): 'yaboaine' / '2 stars supposed to be supernatural beings'
- main entry skipped (capitalised headword, front matter/proper): 'Yaubada' / 'God'

### Main-section entries skipped — gloss yields no clean key (117)
- main 'before': first gloss segment too long (sentence fragment): 'this one—an extensive and comprehensive one done by', skipped
- main 'leꞌoasa-slck': gloss 'qoelaa- weather' yields no clean English key, skipped
- main 'ꞌaboꞌagu': gloss 'I' yields no clean English key, skipped
- main 'ꞌalagamosi': gloss 't catch' yields no clean English key, skipped
- main 'ailaa': gloss 'a raid in war' yields no clean English key, skipped
- main 'alai': gloss 'man’s perineal band' yields no clean English key, skipped
- main 'badi': gloss 'a spear wound, an injection' yields no clean English key, skipped
- main 'baga(i': gloss '“as you say”' yields no clean English key, skipped
- main 'bagi': first gloss segment too long (sentence fragment): 'necklace of spondylus shell used in kula trading', skipped
- main 'bolimana': gloss 'S.E. wind' yields no clean English key, skipped
- main 'bomatu': gloss 'N.E. wind' yields no clean English key, skipped
- main 'busabusana': gloss '' yields no clean English key, skipped
- main 'bwada': gloss '&. v.t.i. caulking; to caulk' yields no clean English key, skipped
- main 'bwasa': gloss 'a cover' yields no clean English key, skipped
- main 'bwasepala': first gloss segment too long (sentence fragment): 'make someone go by shouting at him', skipped
- main 'bwasiya': gloss 'father-in-law of man, sister’s daughter’s husband' yields no clean English key, skipped
- main 'daita': first gloss segment too long (sentence fragment): 'do a thing without help or instructions', skipped
- main 'dibi': first gloss segment too long (sentence fragment): 'leaf of tree used as counter irritant', skipped
- main 'didig': gloss 'a adj. awesome in appearance or sound' yields no clean English key, skipped
- main 'didiga': gloss 't to overcome opposition by fear' yields no clean English key, skipped
- main 'dobe': gloss 'woman’s skirt made from coconut leaves' yields no clean English key, skipped
- main 'dona': first gloss segment too long (sentence fragment): 'necklace with one row of red shell discs', skipped
- main 'doonaona': first gloss segment too long (sentence fragment): 'cry and tell deeds of dead person', skipped
- main 'ꞌebetetebala': gloss 'a bridge' yields no clean English key, skipped
- main 'ꞌebwayadaita': first gloss segment too long (sentence fragment): 'give freely with no thought of return', skipped
- main 'ꞌekake': first gloss segment too long (sentence fragment): 'be stripped off of its own accord', skipped
- main 'ꞌeosi': gloss 'women’s dance' yields no clean English key, skipped
- main 'ꞌetomeꞌe': first gloss segment too long (sentence fragment): 'draw object to one’s self by means of instrument', skipped
- main 'ꞌetoweyala': first gloss segment too long (sentence fragment): 'break object by hitting with point of stick', skipped
- main 'eꞌa': gloss '& v.t.i food; to eat' yields no clean English key, skipped
- main 'eꞌisa': gloss '& v.t.i answer, payment, revenge' yields no clean English key, skipped
- main 'galagala': first gloss segment too long (sentence fragment): 'remains of coconut left in shell after scraping', skipped
- main 'gamwasowala': gloss '& v.t.t. anger; to be angry (also siau,' yields no clean English key, skipped
- main 'geyanuwa-na': gloss 'don’t want, don’t like' yields no clean English key, skipped
- main 'giesaꞌi': first gloss segment too long (sentence fragment): 'grip wrongly so person or thing escapes', skipped
- main 'giesiesinuwa': first gloss segment too long (sentence fragment): 'turn things over to make a choice', skipped
- main 'gipalama': first gloss segment too long (sentence fragment): 'remove midrib of sago to prepare for roofing', skipped
- main 'gonituna': gloss 'cold(things)' yields no clean English key, skipped
- main 'goyuyuwana': gloss 'cold(water)' yields no clean English key, skipped
- main 'ꞌitaesae': first gloss segment too long (sentence fragment): 'watch person to report on his character', skipped
- main 'ꞌitamatatau': first gloss segment too long (sentence fragment): 'look over and past object while searching for it', skipped
- main 'ꞌitasepala': first gloss segment too long (sentence fragment): 'signal person to go by motion of the eyes', skipped
- main 'ꞌitayauyauia': first gloss segment too long (sentence fragment): 'see all there is to be seen', skipped
- main 'imo': first gloss segment too long (sentence fragment): 'centre of aerial root of pandanus used for string', skipped
- main 'kaluwabu': gloss 'S.E. wind' yields no clean English key, skipped
- main 'kapwautete': first gloss segment too long (sentence fragment): 'throw something in the air and catch', skipped
- main 'kau': first gloss segment too long (sentence fragment): 'la v.t.i. to go out and challenge enemies to fight', skipped
- main 'kii': first gloss segment too long (sentence fragment): 'aerial root of pandanus used in sago roofing', skipped
- main 'kopi': first gloss segment too long (sentence fragment): 'fishnet hung from large float and weighted', skipped
- main 'kulakoko': first gloss segment too long (sentence fragment): 'tap a nut to see if it is good', skipped
- main 'lalawaa': gloss 'a boil' yields no clean English key, skipped
- main 'lausa': first gloss segment too long (sentence fragment): 'apwesa n. big mortuary feast for whole community', skipped
- main 'lelesa': first gloss segment too long (sentence fragment): 'hang something up to mend or dry', skipped
- main 'oꞌaematabubuna': first gloss segment too long (sentence fragment): 'scold a person by speaking of his village', skipped
- main 'loꞌaesamasama': first gloss segment too long (sentence fragment): 'bring a person to his senses by speaking to', skipped
- main 'loꞌaesepala': first gloss segment too long (sentence fragment): 'make person go away by speaking rudely', skipped
- main 'loetai': first gloss segment too long (sentence fragment): 'make person have shock by shouting or throwing', skipped
- main 'loeyalala': first gloss segment too long (sentence fragment): 'fail to complete because of something unexpected', skipped
- main 'logedo': first gloss segment too long (sentence fragment): 'arrive in village (used by people of the village about', skipped
- main 'logwagwada': first gloss segment too long (sentence fragment): 'be restrained and not hit or growl at offender', skipped
- main 'iomataꞌiꞌita': first gloss segment too long (sentence fragment): 'watch someone going till out of sight', skipped
- main 'lopopola': first gloss segment too long (sentence fragment): 'cut branches of dead trees into pieces', skipped
- main 'losipwa': gloss '& v.t. A knot; to tie a knot' yields no clean English key, skipped
- main 'lotaꞌi': first gloss segment too long (sentence fragment): 'take something down from where it is hanging', skipped
- main 'lotanowa': first gloss segment too long (sentence fragment): 'make final clearing in garden before marking out', skipped
- main 'lulu': gloss 'daisi-namo n. skeleton' yields no clean English key, skipped
- main 'magimagi': first gloss segment too long (sentence fragment): 'worthless palm that looks like betel nut', skipped
- main 'maisa': gloss 'when?' yields no clean English key, skipped
- main 'matabodaboda': first gloss segment too long (sentence fragment): 'keep an eye on wife or children through', skipped
- main 'miyaliya': first gloss segment too long (sentence fragment): 'linger in different places on the way', skipped
- main 'miyamasali': first gloss segment too long (sentence fragment): 'be at same task or place all night', skipped
- main 'miyayamwana': first gloss segment too long (sentence fragment): 'be in place to wait for someone', skipped
- main 'muꞌeꞌaeꞌabi': first gloss segment too long (sentence fragment): 'blow fire from one stick to another', skipped
- main 'mwaꞌadega': gloss 'what! how' yields no clean English key, skipped
- main 'mwanamwanaikwa': gloss 'spider’s web' yields no clean English key, skipped
- main 'mwaꞌo': gloss 'where?' yields no clean English key, skipped
- main 'mwaꞌonai': gloss 'where?' yields no clean English key, skipped
- main 'niba-na': gloss 'father’s sister’s children, mother’s brother’s children' yields no clean English key, skipped
- main 'nonosepala': first gloss segment too long (sentence fragment): 'hear and nod to person to go', skipped
- main 'nuu-na': gloss 'man’s sister, mother’s sister’s daughter etc.' yields no clean English key, skipped
- main 'nuwa': first gloss segment too long (sentence fragment): 'qipota I (etc. etc.) am dull and don’t understand', skipped
- main 'nuwa': first gloss segment too long (sentence fragment): 'qitoqumali I (etc etc.) am cross or angry', skipped
- main 'ꞌobwaiyai': first gloss segment too long (sentence fragment): 'take piece of cooked food from pot', skipped
- main 'ꞌobwala': first gloss segment too long (sentence fragment): 'use magic on garden to get good crops', skipped
- main 'oluolu': gloss 'woman’s skirt, dark brown in colour' yields no clean English key, skipped
- main 'onaꞌabiyaula': first gloss segment too long (sentence fragment): 'offer to work but not do so', skipped
- main 'onasaꞌuilaila': first gloss segment too long (sentence fragment): 'report a conversation and to enlarge upon it', skipped
- main 'onasepala': first gloss segment too long (sentence fragment): 'cause one to go away because of insults', skipped
- main 'onatauyada': first gloss segment too long (sentence fragment): 'speak without having seen or known the incident', skipped
- main 'pa': first gloss segment too long (sentence fragment): 'very quick - nimana pa - his hand is very quick', skipped
- main 'pate': gloss 'a hollowed log used for a drum' yields no clean English key, skipped
- main 'salele': first gloss segment too long (sentence fragment): 'be loose because too big or small', skipped
- main 'saꞌunaoꞌe': first gloss segment too long (sentence fragment): 'shift thing from one place to another', skipped
- main 'sawamutll': first gloss segment too long (sentence fragment): 'demand something from friend and take it', skipped
- main 'seli': first gloss segment too long (sentence fragment): 'lose grasp of (qaeseli - lose hold of by foot)', skipped
- main 'seula': first gloss segment too long (sentence fragment): 'the spouting of water geysers and hot springs', skipped
- main 'suluꞌai': first gloss segment too long (sentence fragment): 'take something away on end of stick', skipped
- main 'suluꞌewa': first gloss segment too long (sentence fragment): 'take something away on end of stick', skipped
- main 'sulunao': first gloss segment too long (sentence fragment): 'push something away on end of stick', skipped
- main 'suluyai': first gloss segment too long (sentence fragment): 'hold something down firmly with stick or instrument', skipped
- main 'tabaꞌubaꞌu': first gloss segment too long (sentence fragment): 'be unable to stand (because too weak)', skipped
- main 'talaꞌalaꞌa': first gloss segment too long (sentence fragment): 'stand on end (hair because of fear', skipped
- main 'talaseyaseyana': first gloss segment too long (sentence fragment): 'beat water outside net to keep fish in', skipped
- main 'talautu': first gloss segment too long (sentence fragment): 'knock down fruit from trees with stick', skipped
- main 'to': gloss 'what?; to prefix added to a verb to show the one who does so' yields no clean English key, skipped
- main 'toꞌase': gloss 'what?' yields no clean English key, skipped
- main 'tonisagali': gloss '“owner of feast” as above for tonibutu' yields no clean English key, skipped
- main 'tubuwa': gloss 'n & v.i. physical condition of person, animal; to be born' yields no clean English key, skipped
- main 'tuepaꞌi': first gloss segment too long (sentence fragment): 'join one thing to another with nail', skipped
- main 'tunabwale': first gloss segment too long (sentence fragment): 'break through something by hammering with stone', skipped
- main 'tUOSOOSO': first gloss segment too long (sentence fragment): 'mb something in hands and crush it', skipped
- main 'ꞌupwa': first gloss segment too long (sentence fragment): 'kwalawa v.t.i. to cut on a slant', skipped
- main 'unuwa': gloss 'a blow, a hit' yields no clean English key, skipped
- main 'uwasoꞌasoꞌa': first gloss segment too long (sentence fragment): 'bear few fruit but of good quality', skipped
- main 'weita': first gloss segment too long (sentence fragment): 'band used for feet in climbing coconuts', skipped
- main 'yau': first gloss segment too long (sentence fragment): 'la n. & adv. cool evening breeze', skipped
- main 'yayaꞌawana': gloss '& v.t.i. a lie; to lie ( kabo)' yields no clean English key, skipped

### DICT-MAIN collisions with finder seats (1)
- DICT-MAIN keys already seated by finder (skipped): 1719 occurrences over 926 keys: be×122, become×24, make×23, lie×14, large×12, cut×11, speak×11, place×11, go×10, pull×10, small×9, take×8, break×8, in×7, roll×7, coconut×7, shake×7, come×7, close×7, bend×7, crack×6, run×6, dry×6, turn×6, excl×6, with×6, carry×5, water×5, green×5, open×5, sleep×5, work×5, old×5, back×5, his×5, light×5, very×5, split×5, sit×5, and×4, that×4, shoulder×4, begin×4, about×4, root×4, house×4, cold×4, arrive×4, earth×4, fall×4, good×4, cover×4, uninhabited×4, man×4, stone×4, give×4, spear×4, canoe×4, coral×4, blow×4, crush×4, long×4, pluck×4, put×4, stand×4, hit×4, tear×4, payment×4, pour×4, travel×3, some×3, bite×3, magic×3, day×3, fear×3, throw×3, new×3, push×3, plant×3, cross×3, for×3, any×3, squeeze×3, rot×3, call×3, part×3, cry×3, food×3, fat×3, snap×3, prep×3, cook×3, cause×3, vbl×3, move×3, wooden×3, black×3, throb×3, bad×3, by×3, hold×3, lose×3, raise×3, lick×3, chew×3, refuse×3, finish×3, look×3, return×3, walk×3, rattle×3, say×3, do×3, bring×3, wind×3, bind×3, splash×3, strike×3, sign×3, step×3, clear×3, moon×3, talk×3, grow×3, scrape×3, verb×3, leader×3, owner×3, cane×3, bear×3, husk×2, widow×2, woman×2, if×2, leg×2, dusk×2, pain×2, burn×2, fence×2, village×2, roof×2, fold×2, wash×2, seed×2, like×2, tap×2, anchor×2, deep×2, abuse×2, fire×2, flame×2, defend×2, fish×2, lead×2, heat×2, forehead×2, cliff×2, from×2, bamboo×2, pig×2, sago×2, night×2, wild×2, dream×2, person×2, naked×2, head×2, faeces×2, octopus×2, ocean×2, roar×2, rough×2, sink×2, at×2, escape×2, sweet×2, strangle×2, white×2, sob×2, rumble×2, length×2, stare×2, rub×2, visit×2, seek×2, one×2, another×2, laugh×2, miss×2, glean×2, two×2, cease×2, thick×2, scold×2, hand×2, harvest×2, three×2, death×2, annoint×2, dress×2, name×2, divide×2, mix×2, adultery×2, stretch×2, show×2, paddle×2, point×2, wait×2, listen×2, suggest×2, wealth×2, stumble×2, on×2, clean×2, barter×2, heavy×2, under×2, handle×2, fearsome×2, allow×2, bark×2, secretly×2, dig×2, pinch×2, remove×2, climb×2, touch×2, hide×2, broken×2, sew×2, prepare×2, crumple×2, join×2, repair×2, twist×2, draw×2, ugliness×2, those×2, peace×2, darkness×2, joy×2, things×2, steal×2, enemy×2, mother×2, fail×2, unripe×2, flying×2, swamp×2, little×2, fishing×2, sharks×2, morning×2, short×2, crayfish×2, widower×2, top×2, scratch×2, gable×2, yams×2, full×2, line×2, upwards×2, cost×2, float×2, sail×2, rubbish×2, demolish×2, wave×2, reply×2, ask×2, have×2, eye×2, fill×2, wipe×2, ugly×2, cast×2, picnic×2, general×2, watch×2, fight×2, yodel×2, fan×2, chest×2, together×2, quietly×2, throat×2, string×2, sour×2, greedy×2, flirt×2, people×2, soft×2, male×2, forest×2, remain×2, follow×2, odour×2, peel×2, earlier×2, no×2, parcel×2, mind×2, think×2, toddle×2, visitor×2, refer×2, cloud×2, shine×2, hang×2, completely×2, spring×2, mud×2, motherless×2, needle×2, coconuts×2, permit×2, time×2, flutter×2, hunt×2, quite×2, church×2, set×2, bow×2, rain×2, lime×2, burden×1, plain×1, build×1, heel×1, ankle×1, toe×1, toenail×1, knee×1, kneel×1, true×1, sting×1, catching×1, base×1, grave×1, servant×1, room×1, respect×1, even×1, copulate×1, cheek×1, smoke×1, right×1, centre×1, liver×1, grace×1, dive×1, lid×1, bruise×1, foundation×1, approve×1, kiss×1, mouth×1, beseech×1, marry×1, report×1, mast×1, undress×1, four×1, feel×1, here×1, garden×1, across×1, sorcery×1, sponge×1, today×1, carelessly×1, rotten×1, hornbill×1, group×1, hot×1, yesterday×1, recently×1, evening×1, crooked×1, poison×1, taro×1, ulcer×1, fierce×1, hunger×1, character×1, ridgecapping×1, cattle×1, pigeon×1, froth×1, plank×1, thigh×1, bandicoot×1, bundle×1, verandah×1, skin×1, salt×1, red×1, breadfruit×1, feather×1, sandfly×1, alone×1, drown×1, carve×1, raft×1, twins×1, early×1, bubbles×1, breakfast×1, bowels×1, flag×1, cave×1, different×1, seat×1, yam×1, track×1, hiding×1, weep×1, language×1, voice×1, landslide×1, exactly×1, disembark×1, before×1, outside×1, mimic×1, forbid×1, pierce×1, write×1, third×1, stump×1, whisper×1, blame×1, guess×1, jealousy×1, teach×1, until×1, miracle×1, observe×1, argue×1, despisingly×1, friendship×1, portion×1, childhood×1, decorate×1, outrun×1, obey×1, trust×1, doubt×1, inform×1, crumble×1, splinters×1, meet×1, converse×1, choose×1, grumble×1, bathe×1, flesh×1, tell×1, copy×1, send×1, embark×1, foster×1, deny×1, increase×1, rest×1, pant×1, roast×1, belt×1, door×1, spider×1, wean×1, dew×1, sky×1, colic×1, middle×1, abdomen×1, stomach×1, charcoal×1, hole×1, wade×1, pillow×1, pumice×1, this×1, these×1, persist×1, not×1, future×1, tangle×1, translation×1, tomorrow×1, overcome×1, sweeten×1, enlighten×1, frighten×1, moisten×1, interfere×1, spill×1, soothe×1, gracefully×1, bleach×1, kidneys×1, cure×1, narrow×1, coil×1, secure×1, tickle×1, bury×1, uncover×1, bore×1, spit×1, children×1, owl×1, poverty×1, poor×1, girl×1, fishnet×1, bay×1, friend×1, hermit×1, speech×1, child×1, ripe×1, rash×1, coax×1, my×1, pronounce×1, see×1, discover×1, shellfish×1, bunch×1, maggot×1, reef×1, adornment×1, tree×1, fowl×1, carefully×1, wail×1, witch×1, war×1, ashes×1, pawpaw×1, adopted×1, suck×1, crow×1, can×1, mango×1, mangrove×1, basket×1, sand×1, bed×1, crawl×1, dog×1, log×1, wallaby×1, club×1, hibiscus×1, beche×1, mouse×1, mange×1, wound×1, eat×1, rat×1, corpse×1, hairy×1, earrings×1, loose×1, swing×1, stern×1, scabies×1, dolphin×1, groan×1, horn×1, riddle×1, axe×1, spark×1, star×1, west×1, mildew×1, squeal×1, pets×1, buy×1, blackhead×1, blood×1, hurricane×1, yellow×1, dance×1, shield×1, equal×1, scatter×1, help×1, side×1, accent×1, simile×1, unloose×1, adze×1, again×1, over×1, breathe×1, snatch×1, criticise×1, despise×1, dwell×1, find×1, disease×1, leprosy×1, prefix×1, delay×1, kill×1, heap×1, add×1, suspend×1, exhort×1, toothache×1, law×1, partly×1, repeat×1, sieve×1, hurry×1, shade×1, wink×1, complain×1, rheumatism×1, substitute×1, weed×1, stop×1, hiss×1, jump×1, taste×1, debt×1, awaken×1, discard×1, cohabit×1, peep×1, bone×1, enter×1, watchhouse×1, gums×1, gun×1, reflection×1, first×1, shout×1, the×1, vomit×1, twice×1, uncooked×1, sharp×1, where×1, face×1, pus×1, brain×1, all×1, almost×1, aim×1, hollow×1, vegetable×1, eyelids×1, blink×1, eyelashes×1, marital×1, living×1, bird×1, soften×1, tradition×1, plait×1, dumb×1, tongue×1, occupy×1, circular×1, pudding×1, bee×1, waste×1, crumbs×1, afterwards×1, flood×1, hiccough×1, hum×1, steam×1, bait×1, high×1, sea×1, know×1, itch×1, wag×1, spouse×1, earthquake×1, yawn×1, story×1, snake×1, intestinal×1, space×1, descend×1, weight×1, nosebone×1, praiseworthy×1, create×1, rock×1, growl×1, perhaps×1, branch×1, lightning×1, direction×1, scream×1, stroke×1, sneeze×1, stir×1, mosquito×1, nest×1, slippery×1, wrist×1, thumb×1, fingernail×1, bangle×1, pulse×1, elbow×1, glow×1, asthma×1, sound×1, smooth×1, echo×1, moss×1, drink×1, gargle×1, lungs×1, repent×1, ponder×1, dissatisfaction×1, remember×1, hope×1, heart×1, amazement×1, forget×1, forgive×1, virgin×1, qwelaa×1, flap×1, shelter×1, scoop×1, neck×1, hill×1, gift×1, shame×1, word×1, promise×1, careless×1, firm×1, chase×1, afterbirth×1, croton×1, bandage×1, prop×1, tremble×1, declaim×1, fleet×1, rap×1, harden×1, stem×1, drill×1, haul×1, maize×1, drop×1, destroy×1, sling×1, hat×1, tow×1, wall×1, paint×1, egg×1, few×1, round×1, swell×1, millipede×1, crowd×1, caterpillars×1, grass×1, last×1, rise×1, valley×1, spread×1, pigtrap×1, reappear×1, fork×1, divorce×1, tooth×1, abate×1, slip×1, island×1, droop×1, ten×1, thrash×1, assault×1, rape×1, price×1, exchange×1, count×1, betroth×1, disperse×1, enough×1, pandanus×1, exceedingly×1, near×1, flower×1, use×1, floor×1, backwards×1, qaiqaila×1, size×1, sun×1, knowledge×1, comb×1, of×1, depart×1, sword×1, calm×1, warm×1, anger×1, inside×1, adorn×1, pumpkin×1, poke×1, die×1, original×1, beat×1, recompense×1, prohibition×1, because×1, upper×1, fly×1, violent×1, shrink×1, faint×1, fell×1, disguise×1, unload×1, garland×1, ridgepole×1, father×1, shipworm×1, turtle×1, same×1, lessen×1, him×1, ignorant×1, he×1, ripple×1, betray×1, earwax×1, ear×1, deafness×1, ridge×1, bridge×1, legend×1, sandbank×1, creeper×1, tide×1, midwife×1, cough×1, roughly×1, helper×1, trunk×1, villager×1, human×1, swallow×1, master×1, try×1, resist×1, shelf×1, perch×1, anything×1, scorch×1, appear×1, flush×1, abortion×1, edge×1, praise×1, hillock×1, miscarriage×1, slacken×1, accuse×1, joke×1, nose×1, beard×1, mat×1, arise×1, source×1, lice×1, banana×1, rainbow×1, mist×1, hair×1, sickness×1, coast×1, steps×1, strength×1, palm×1, song×1, crocodile×1, namesake×1, artery×1, vein×1, scaffolding×1, tempt×1, also×1, you×1, hard×1, cyclone×1, chant×1, female×1, public×1, thunder×1, thing×1, sharpen×1, waterfall×1, inter×1, desire×1, secret×1, spirit×1, mend×1, number×1, many×1, leaf×1, variegated×1, pay×1, save×1, tail×1

## Flags for the coordinator

- **king** is a GAP with a known attested candidate outside this worker's channels: *kini* (68 NT tokens per BASE-NOTES; plural *kiniyao*). Seating it needs a coordinator ruling, since the mandated NT channels here were proper names and the override list only.
- **test** is likewise a GAP; the old lane's *tootoo* was a hand seat. The main-section entry *too* — "to try, attempt" — is attested for *try*.
- Keys seated from mangled multi-line finder heads (phrase keys such as *be at same place all*) remain in the lexicon under their cleaned heads; they are attested finder lines, harmless to a word-keyed build, and every cleaning applied to them is in the logs above.
