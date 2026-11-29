# Khakas (kjh) Quran — canonical verify, 2026-11-29

Desk canonical verify (verify.py, run in the lane folder at landing,
2026-11-29, against work/build-draft.json — byte-identical to the
shelved khakas-quran-draft.json, MD5 ff5019c5625cd4410c88a6d2065762e2).
Verdict: ALL PASS. Full instrument output:

```
PASS seat-set equality with master grid — 6236 keys
PASS exact master order
PASS per-surah counts match master (114 surahs)
PASS total 6,236
GAP census: 938 markers across 805 verses; 31 distinct terms
    [GAP: forgiveness] 253
    [GAP: revelation] 156
    [GAP: hell] 98
    [GAP: Hereafter] 96
    [GAP: resurrection] 78
    [GAP: prophet] 73
    [GAP: paradise] 43
    [GAP: alms] 37
    [GAP: Last Day] 27
    [GAP: jinn] 27
    [GAP: pilgrimage] 9
    [GAP: chapter] 8
    [GAP: Hajj] 7
    [GAP: Umrah] 3
    [GAP: intercession] 3
    [GAP: prophethood] 3
    [GAP: Christians] 2
    [GAP: menstruation] 2
    [GAP: prophets] 1
    [GAP: Final Home] 1
    [GAP: Ark] 1
    [GAP: throne] 1
    [GAP: martyrs] 1
    [GAP: superstition] 1
    [GAP: evil powers] 1
    [GAP: leprous] 1
    [GAP: yoke] 1
    [GAP: mules] 1
    [GAP: Holy Spirit] 1
    [GAP: roof] 1
    [GAP: ruby] 1
PASS forbidden codepoint q U+049B zero — count=0
PASS forbidden codepoint Q U+049A zero — count=0
PASS forbidden codepoint che U+04B7 zero — count=0
PASS forbidden codepoint CHE U+04B6 zero — count=0
PASS forbidden codepoint a-diaeresis U+04D3/04D2 zero — count=0
PASS codepoint screen: only 39 build letters outside GAP markers — bad={}
PASS retained-Latin zero outside GAP markers — []
PASS no 'redacted' printed
PASS no empty verses
PASS token-ratio floor 0.35: no verse under — []
VERDICT: ALL PASS
```
