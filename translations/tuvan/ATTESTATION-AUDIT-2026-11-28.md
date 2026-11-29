# Tuvan lane — Qur'anic-term attestation audit, 2026-11-28

Sources searched seat by seat: held corpus `sources/tyv-rus-300k.tsv`
(295,805 tyv–ru pairs, CC BY 4.0) — short-entry subset (104,852 pairs)
for lexeme seats, full text for phrase/running-text seats — and the
Apertium lexc (~12,318 stems). Method mirrors the Khakas audit: a seat
stands only where a held source attests the Tuvan form against the
Russian gloss; descriptive phrases attested in Bible-derived running
text are flagged DESCRIPTIVE, never silently treated as lexemes.

## Codepoint seat — FIXED (brief §8 condition 5)
Corpus census: ө U+04E9 ×110,590; ү U+04AF ×238,724; ң U+04A3 ×174,075;
Ө U+04E8 ×3,835; Ү U+04AE ×2,119; Ң U+04A2 ×577; **Ӧ/ӧ U+04E6/U+04E7
×0 — excluded on sight, as the brief orders** (it is Shor's letter).
Apertium lexc agrees (U+04E8 present, U+04E6 zero). Build alphabet:
the brief's 36-letter Cyrillic list. Recorded variant: some corpus
sources write мѳргүл with ѳ (old orthography layer) — build norm is
мөргүл with ө U+04E9; ѳ is never seated. The ъ pharyngealisation
convention and doubled vowels for length are spelling, per the brief.

## Core seats — SEATED
- God — **бурган / Бурган** (lexicon seat: бог → бурган; 189 corpus hits)
- Lord — **Дээрги-Чаяакчы** (Bible running text, e.g. "Бистиң Бурганывыс
  Дээрги-Чаяакчы – дың чаңгыс Дээрги-Чаяакчы-дыр")
- Creator — **Чаяакчы** (in Дээрги-Чаяакчы; Чаяакчы хам attested)
- prayer — **мөргүл** (молитва → мөргүл; also тейлээшкин)
- faith — **бүзүрел / сүзүк / чүдүлге** (вера seats)
- mercy — **ачы-буян / буян** (милосердие seats); also энерел, кээргээчел
- judgement — **шүүгү** (суд → шүүгү; Дээди шүүгү "Supreme Court/judgement")
- paradise — **дываажаң** (рай → дываажаң)
- hell — **тамы**; also эрлик ораны (ад seats)
- sin — **бачыт / нүгүл** (грех seats)
- holy / sacred — **ыдык**, adj. ыдыктыг (святой seats)
- book — **ном** (книга → ном)
- heaven / sky — **дээр** (небо seats)
- soul — **сеткил / сагыш-сеткил** (душа seats); spirit in compounds below
- Holy Spirit — **Ыдыктыг Сүлде** (Bible running text: "Ыдыктыг Сүлде
  сенче бадып кээр" — Annunciation)
- forgiveness — **өршээл** (прощение → өршээл; also 1:1's өршээ root in
  "Бурганым, өршээ")
- messenger — **төлээлекчи / элчин** (посланник seats)
- offering / sacrifice (alms-adjacent) — **өргүл** (attested throughout
  the alms-search hits in the sense of an offering given to/for another)
- mosque — **мечеть**, Tuvan-possessed form мечеди attested in running
  text (Russian loan, attested as used in Tuvan text; flagged LOAN)
- Qur'an — **Коран** attested as a Tuvan book-name in running text
- revelation — **илерээшкин** attested ("Бурганның сөөлгү илерээшкини"
  — "God's last revelation", of the Qur'an itself, in running text);
  also **Ажыдыышкын**, the Bible's Revelation book-name in running text

## Core seats — DESCRIPTIVE (attested phrase, no single lexeme)
- prophet — **Бурганның медээчизи** ("God's announcer"), attested in
  Bible running text ("Бурганның кандыг-даа медээчизин ооң төрээн
  черинге хүлээп көрбес болур"); also өттүр көөр кижи. DESCRIPTIVE seat.
- angel — **Дээрниң төлээзи** ("Heaven's messenger"), the Bible running
  text's consistent rendering in Annunciation/Resurrection sentences.
  No single lexeme attested (ангел → only "Сагыызын" noise). DESCRIPTIVE.
- pilgrimage — **чер кезип мөргүл кылыры / чүдүлге аян-чоруу**
  (паломничество seats). DESCRIPTIVE.
- scripture — **Бижилге** attested once in running text (Luke 4:21:
  "Бөгүн Бижилгениң ол сөстери…"). Single attestation — CANDIDATE seat,
  checker must rule; fallback is ном with ыдыктыг.

## Standing GAPs (NOT FOUND in held sources, held open)
- **fasting** as a religious-practice lexeme — NOT FOUND. Russian пост
  hits (44) are the "post/duty/watch-post" homonym; no поститься /
  religious-fast seat attested. GAP.
- **alms** as a single lexeme (милостыня/закят/садака) — NOT FOUND
  (0 hits for милостын*). The concept rides өргүл (offering) where the
  verse's sense allows, otherwise GAP. GAP for the lexeme.
- **resurrection** as a noun lexeme — NOT FOUND as a short-entry seat;
  дирлиишкин appears in running text against воскресение (2 hits) —
  CANDIDATE, not seated until the checker rules.
- **sibling-age seats** (brief §4, Voinov witness): Tuvan forces an
  older/younger sibling choice. No seat is taken in this audit; crews
  must follow attested usage verse by verse and flag every such seat.

## Gate verdict
**SOURCE / ATTESTATION GATE: PASS** — ground in one breath: a held,
CC BY 4.0-licensed 295,805-pair Tyvan–Russian corpus (with Bible-derived
religious running text inside it) plus the GPL-3.0 Apertium lexicon
(~12,318 stems) attest the core religious seats seat by seat above,
the codepoint seat is fixed and mechanically clean (Ӧ zero in both
held sources), and the unfilled seats are held as GAPs — the opposite
configuration from Aleut, where the attesting dictionary was
access-restricted and not held. Fences standing: no Khakas, Shor,
Tofa, Altai or other Turkic form seats any Tuvan verse; Talking
Dictionary is consultation only; Tenishev / Anderson & Harrison /
IBT editions are not held and seat nothing directly.
