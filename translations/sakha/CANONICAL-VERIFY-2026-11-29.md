# Sakha (sah) Quran — canonical verify, 2026-11-29

Desk canonical verify (verify.py, run in the lane folder at landing,
2026-11-29, against work/build-draft.json — byte-identical to the
shelved sakha-quran-draft.json, MD5 7159343ab4b8ea6dfac36a62235cee1a).
Verdict: every structural check PASS. The two retained-Latin screens
FAIL, as they did before landing, for the disclosed tool-set reason
stated under the output. Full instrument output:

```
PASS seat-set equality with master grid — 6236 keys
PASS exact master order
PASS per-surah counts match master (114 surahs)
PASS total 6,236
GAP census: 4796 markers across 2697 verses; 157 distinct terms
    [GAP: believe] 1082
    [GAP: messenger] 361
    [GAP: revelation] 229
    [GAP: forgiveness] 224
    [GAP: worship] 175
    [GAP: mercy] 156
    [GAP: scripture] 140
    [GAP: Moses] 136
    [GAP: sin] 130
    [GAP: merciful] 126
    [GAP: soul] 126
    [GAP: resurrection] 106
    [GAP: Hereafter] 103
    [GAP: hell] 97
    [GAP: repentance] 81
    [GAP: Pharaoh] 74
    [GAP: paradise] 72
    [GAP: faith] 70
    [GAP: Abraham] 69
    [GAP: blessing] 64
    [GAP: Satan] 64
    [GAP: grace] 52
    [GAP: charity] 47
    [GAP: Israel] 43
    [GAP: Noah] 43
    [GAP: judgment] 40
    [GAP: holy] 40
    [GAP: Mary] 34
    [GAP: creation] 33
    [GAP: Last Day] 27
    [GAP: Joseph] 27
    [GAP: Lot] 27
    [GAP: jinn] 27
    [GAP: covenant] 26
    [GAP: Thamood] 26
    [GAP: Adam] 25
    [GAP: intercession] 25
    [GAP: Jesus] 25
    [GAP: Aad] 24
    [GAP: throne] 22
    [GAP: mosque] 20
    [GAP: Aaron] 20
    [GAP: Torah] 18
    [GAP: Solomon] 17
    [GAP: Jews] 17
    [GAP: Isaac] 17
    [GAP: Jacob] 16
    [GAP: David] 16
    [GAP: fasting] 15
    [GAP: Christians] 13
    [GAP: Ishmael] 12
    [GAP: Gospel] 12
    [GAP: Messiah] 11
    [GAP: Shuaib] 11
    [GAP: chapter] 10
    [GAP: Median] 10
    [GAP: Saleh] 9
    [GAP: alms] 8
    [GAP: pilgrimage] 8
    [GAP: Hajj] 8
    [GAP: usury] 8
    [GAP: spirit] 8
    [GAP: Muslims] 8
    [GAP: Sabbath] 7
    [GAP: Zechariah] 7
    [GAP: Hud] 7
    [GAP: Eden] 6
    [GAP: Desert-Arabs] 6
    [GAP: Hamaan] 6
    [GAP: Egypt] 5
    [GAP: John] 5
    [GAP: Psalms] 5
    [GAP: Jonah] 5
    [GAP: Holy Spirit] 4
    [GAP: Patriarchs] 4
    [GAP: prophethood] 4
    [GAP: Muhammad] 4
    [GAP: commandment] 4
    [GAP: Job] 4
    [GAP: priest] 4
    [GAP: Quaroon] 4
    [GAP: Saqar] 4
    [GAP: Sabeans] 3
    [GAP: Gabriel] 3
    [GAP: Umrah] 3
    [GAP: Goliath] 3
    [GAP: Imran] 3
    [GAP: martyrs] 3
    [GAP: Zul-Qarnain] 3
    [GAP: Samarian] 3
    [GAP: Jewish] 2
    [GAP: Jew] 2
    [GAP: Christian] 2
    [GAP: menstruation] 2
    [GAP: Saul] 2
    [GAP: leprous] 2
    [GAP: Kaabah] 2
    [GAP: Elisha] 2
    [GAP: Medina] 2
    [GAP: temple] 2
    [GAP: Gog] 2
    [GAP: Magog] 2
    [GAP: Enoch] 2
    [GAP: Ezekiel] 2
    [GAP: Sinai] 2
    [GAP: Sheba] 2
    [GAP: Luqman] 2
    [GAP: Elijah] 2
    [GAP: Tubba] 2
    [GAP: Sijjeen] 2
    [GAP: Michael] 1
    [GAP: Babylon] 1
    [GAP: Harut] 1
    [GAP: Marut] 1
    [GAP: Safa] 1
    [GAP: Marwa] 1
    [GAP: Ramadan] 1
    [GAP: Arafat] 1
    [GAP: Bekka] 1
    [GAP: Badr] 1
    [GAP: superstition] 1
    [GAP: evil powers] 1
    [GAP: Bahirah] 1
    [GAP: Saibah] 1
    [GAP: Wasilah] 1
    [GAP: Hami] 1
    [GAP: Azar] 1
    [GAP: Elias] 1
    [GAP: Hunayn] 1
    [GAP: Ezra] 1
    [GAP: Judi] 1
    [GAP: Zoroastrians] 1
    [GAP: church] 1
    [GAP: Romans] 1
    [GAP: Yathrib] 1
    [GAP: Zaid] 1
    [GAP: history] 1
    [GAP: Baal] 1
    [GAP: Malek] 1
    [GAP: Mecca] 1
    [GAP: al-Lat] 1
    [GAP: al-Uzza] 1
    [GAP: Manat] 1
    [GAP: Sirius] 1
    [GAP: Ahmad] 1
    [GAP: Judaism] 1
    [GAP: Wadd] 1
    [GAP: Souwa] 1
    [GAP: Yaghoos] 1
    [GAP: Yaooq] 1
    [GAP: Nassr] 1
    [GAP: Salsabeel] 1
    [GAP: Elliyyeen] 1
    [GAP: Elliyyoon] 1
    [GAP: Tasneem] 1
    [GAP: Quraish] 1
    [GAP: Abee Lahab] 1
PASS forbidden codepoint Dolgan eng U+04C7 zero — count=0
PASS forbidden codepoint Dolgan eng U+04C8 zero — count=0
FAIL codepoint screen: only Sakha Cyrillic letters outside GAP markers/transliterations — bad={'A': 15, 'l': 19, 'i': 13, 'f': 16, 'L': 13, 'a': 49, 'm': 36, 'M': 17, 'e': 44, 'I': 6, 's': 6, 'S': 8, 'd': 3, 'R': 6, 'K': 1, 'H': 9, 'Y': 2, 'y': 2, 'n': 7, 'T': 4, 'Q': 2}
FAIL retained-Latin zero outside GAP markers/transliterations — ['2:1', '3:1', '3:19', '3:85', '5:3']
PASS no 'redacted' printed
PASS no empty verses
PASS token-ratio floor 0.35: no verse under — []
VERDICT: FAILURES: ['codepoint screen: only Sakha Cyrillic letters outside GAP markers/transliterations', 'retained-Latin zero outside GAP markers/transliterations']
```

The two screen failures are a tool-set mismatch, disclosed in
FLAGS-AND-GAPS.md (Open item 1) and in the independent checker
report §2: verify.py's transliteration allow-set names only Allah /
Ar-Rahman / Ar-Rahim / Quran, while the text lawfully carries the
muqatta'at letter-names and, by Robert's ruling of 2026-11-29, the
six retained-Latin Islam seats (3:19, 3:85, 5:3, 6:125, 39:22,
61:7). The exhaustive classification of every retained-Latin word
stands in PURPLE-SWEEP-2026-11-29.md §3. verify.py was not edited
to make the screen pass. Measured against the pre-fix draft, the
failing-verse list grows by exactly one verse — 39:22, the ruled
seat itself — and the bad-letter delta is exactly the five letters
of one "Islam".

Landing re-checks run by the desk after the 39:22 fix, same day:

- Batch↔draft identity: all 250 batch files merged in memory and
  compared value-by-value against work/build-draft.json — 6,236
  keys, 0 differing values (the identity the independent checker
  verified is preserved).
- Islam census: "Islam" stands at exactly six seats — 3:19, 3:85,
  5:3, 6:125, 39:22, 61:7 — and [GAP: Islam] at zero seats. The
  possessive seats 9:74 and 49:17 contain no "Islam" (rendered as
  the act of submission; see PACK-NOTE.md).
- deskcheck.py on the fixed batch W55B (39:18–39:42): keys ok,
  count 25, GAP total 9 with no Islam marker, Dolgan 0, no
  "redacted", no empties, ratios 0.58–1.0, none under the 0.35
  floor; the only Latin leftover reported is 39:22's ruled
  "Islamҥа".
- GAP census after the fix: 4,796 markers across 2,697 verses,
  157 distinct terms (one marker, one verse, and one term fewer
  than the pre-fix census — the removed [GAP: Islam]).
