# PURPLE SWEEP — Faroese (fao) Quran Draft (REPORT ONLY)
Date: 2026-11-30 · DRAFT — NOT PUBLISHED · Independent checker crew
Lane: ~/workspace/ayah-faroese/ · Candidates below are candidates, not findings. Nothing was applied, edited, landed, or committed.

## Method

Every distinct token in the built text (quran-fao.json, all 6,236 verses; GAP markers removed whole, so GAP contents are never counted as text) was screened against the traced-form allowlist:

- every value of the seat dictionary (work/eng2fao.json, 6,163 seats — which already includes the gate's fixed seats);
- the gate's fixed seats as specified (Guð, Harrin, eingil, bøn, miskunn, dómur, paradís, helviti, fyrigeving, Satan, sáttmáli, tempul, fasta, ølmusa, profetur, boðberi, umvending, uppreisn, opinbering, skriftin) — a subset of the dictionary values, checked separately in the checker report;
- the proper-name allowlist, recomputed independently from the master by the disclosed rule (capitalised mid-verse, lowercase form never a common word, minus seated words, minus the 29-word epithet exclusion list): 229 distinct forms recomputed, matching the build's count;
- the two Basmalah tokens outside the dictionary: Í (verse-initial form of the seated preposition) and navni (dative form listed in the Kaikki forms table of navn — the one forms-table form the gate grounded, at 1:1 only).

Tokens were normalised only for surrounding punctuation (verse-final full stop, commas), so a seat like "m.a." traces through its own final period.

## Result

- Distinct tokens in the built text: **1,790**.
- Traced to the dictionary, fixed seats, or name allowlist: **1,789**.
- **Untraced candidates: 1.**

## The candidate, adjudicated

| Token | Count | Seat | Adjudication |
|---|---|---|---|
| 'O | 1 | 5:112 | **Paradigm/punctuation artifact, not an invention.** The token is the master's quoted vocative "'O Jesus…" carrying its opening quotation mark into the tokeniser. The vocative O itself is a name-rule keep (335 plain "O" tokens trace through the allowlist the same way). No Faroese form is involved; nothing was coined. |

No other candidate exists. In particular, the largest built tokens all trace: the high-frequency Faroese seats trace to the dictionary, and the high-frequency capitalised tokens (Moses 135, Abraham 67, Pharaoh 64, Noah 43, Israel 43, Mary 33, and the rest of the name family) trace to the proper-name allowlist as the master's own forms kept under disclosed device D5. Six untraced-looking names from an early buggy pass of this sweep (Elias, Gabriel, Jesus, John, Sirius, f) were re-adjudicated under the corrected allowlist: the first five are master-form names on the allowlist (several are also Kaikki headwords), and "f" is a punctuation-split fragment of a name token — none is a built-text invention.

## What Purple does not say

Tracing is not sense-checking. A token can trace perfectly and still be the wrong sense for its seat — the checker report names the verified cases (hearts→fuglur, six→seksmannafar, stars→stjørnugrús, one→man at 112:1), which are attested Kaikki headwords seated by tier-1 gloss inversion for the wrong English word. Those are repair-wave items in the checker report, not Purple candidates: Purple's question is only whether a form in the text comes from nowhere, and on that question the answer for this draft is that **no form comes from nowhere** — every one of the 1,790 distinct tokens traces to the seat dictionary, the fixed seats, the master's own name forms, or the one grounded Basmalah form, with the single punctuation artifact above.

## Bottom line

Untraced candidate count: **1**, adjudicated as a punctuation artifact. Possible inventions found: **0**.
