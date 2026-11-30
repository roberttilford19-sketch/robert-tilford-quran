# PURPLE SWEEP — Galician (glg) Quran Draft (REPORT ONLY)
Date: 2026-11-30 · DRAFT — NOT PUBLISHED · Independent checker crew
Lane: ~/workspace/ayah-galician/ · Candidates below are candidates, not findings. Nothing was applied, edited, landed, or committed.

## Method

Every distinct token in the built text (quran-glg.json, all 6,236 verses; GAP markers removed whole, so GAP contents are never counted as text) was screened against the traced-form allowlist:

- every value of the seat dictionary (work/eng2glg.json, 14,032 seats — which already includes build.py's 45 FIXED seats, verified separately in the checker report §4);
- build.py's FIXED seats as specified (Deus, señor, anxo, profeta, mensaxeiro, apóstolo, oración, misericordia, xuízo, paraíso, inferno, perdón, perdoar, avinza, templo, xaxún, esmola, romaxe, resurrección, revelación, adoración, escritura, arrepentimento, mesquita, bondadoso, clemente, crente, sinal) — a subset of the dictionary values, checked separately in the checker report;
- the proper-name allowlist, recomputed independently from the master by the disclosed rule (capitalised mid-verse, lowercase form never a common word, minus seated words, minus the 32-word epithet exclusion list, plus allah/quran/qur'an): 211 distinct name forms recomputed, matching the build's count; 209 distinct surface forms actually occur as tokens in the built text and all trace through it;
- the Basmalah tokens: En, nome, de — all three in fact also occur among the dictionary's values (en seats in/while, nome seats name, de seats of/from), so no Basmalah token needed an out-of-dictionary allowance at all. The fixed 1:1 form "En nome de Deus, bondadoso, clemente." traces token-by-token: En/nome/de to the dictionary, Deus/bondadoso/clemente to the FIXED seats.

Tokens were tokenised on the same letter pattern as the build, so no punctuation fragments arise as pseudo-tokens.

## Result

- Distinct tokens in the built text: **2,684**.
- Traced to the dictionary, fixed seats, or name allowlist: **2,684**.
- **Untraced candidates: 0.**

## Adjudication

There is no candidate to adjudicate. In particular, the largest built tokens all trace: the high-frequency Galician seats (e 6,881, de 4,627, ti 4,450, el 3,911, a 3,403, Deus 2,845, eles 2,833, que 2,728) trace to the dictionary, and the high-frequency capitalised tokens (the name family kept in master form under disclosed device D5 — Moses, Abraham, Pharaoh, Noah, Israel, Mary, and the rest, plus the sentence-medial epithet keeps such as Unquestionably and Well-Experienced, which ride the same disclosed name rule) trace to the proper-name allowlist as the master's own forms. The possessive name form at 5:90 ("Satan's") is the master's own token kept under the name rule, not a coined Galician form.

## What Purple does not say

Tracing is not sense-checking. A token can trace perfectly and still be the wrong sense for its seat — and in this draft the largest such case is also the largest pronoun in the book: carroucha traces to the seat dictionary (them→carroucha) while its dump glosses are heather, seaweeds, and cockroach. The checker report names every token-verified case (items 1–11: them→carroucha, him→consigo, upon→achar, at→non, like→saber, praise→chufa, straight→hetero, trouble→foda, master→patrón, morning→boas / light→leve, woman→tía), all attested Kaikki headwords seated by tier-1 gloss inversion for the wrong English word. Those are repair-tranche items in the checker report, not Purple candidates: Purple's question is only whether a form in the text comes from nowhere, and on that question the answer for this draft is that **no form comes from nowhere** — every one of the 2,684 distinct tokens traces to the seat dictionary, the fixed seats, or the master's own name forms.

## Bottom line

Untraced candidate count: **0**. Possible inventions found: **0**.
