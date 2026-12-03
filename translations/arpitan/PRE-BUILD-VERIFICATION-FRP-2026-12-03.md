# PRE-BUILD VERIFICATION — Arpitan / Franco-Provençal (frp) Quran Draft
Date: 2026-12-03 · DRAFT — NOT PUBLISHED · Executed before building, per
the source gate's hard pre-build requirement (ARPITAN-SOURCE-GATE-2026-11-30.md,
reservations 3–4): a term-by-term pass over the 17-term faith set and the
core everyday list against DicoFranPro's full headword list and the
Apertium bilingual dictionary, with any failing term staying GAP.

## Method and instruments

- **Apertium `apertium-fra-frp.fra-frp.dix`** (downloaded 2026-12-03;
  7,425,998 bytes, sha256 6c5b62672c6055574daf9605fd71cdf690beae69383d9ee34eead8674aee9ea2;
  GPL-3.0; built from Stich 2003) — parsed mechanically at the desk:
  60,505 French→Arpitan pairs over 50,935 French lemmas
  (work/fra2frp.json). A form is recorded with its direction mark in the
  .dix: **both** (unrestricted), LR (French→Arpitan generation enabled),
  RL (Arpitan→French direction only). Fixed seats below rest on
  **both**-direction pairs unless the row says otherwise.
- **Kaikki / English Wiktionary frp dump** (downloaded 2026-12-03;
  2,762 entries, 4,074,852 bytes, sha256
  5f894d25b47e5059156307f99e2f38b25abade1605d7194caf141a571a0310ec;
  CC BY-SA) — searched by English gloss for corroboration.
- **DicoFranPro (Université de Montréal)** — the gate sighted its French
  headword pages for the letters D and J this gate run, with the
  headwords *Dieu*, *jour* and *jugement* each shown with an ORB variant
  present (gate §1, §3); the variant spellings render as graphics and
  were not read, so DicoFranPro is corroboration of headword presence
  only, never the source of a seated spelling. The Glossaire des patois
  de la Suisse romande is fact-and-citation only (gate §2) and no seat
  rests on it.
- **Neologism fence applied:** the faith and everyday terms below are
  traditional vocabulary; no seat was taken from any modern coinage, and
  no form was seated on the ground that Stich (2003) lists it — every
  fixed seat rests on the Apertium .dix pair (the GPL-published form of
  the dictionary data) and, where shown, on Kaikki corroboration. The
  Gouvert coinages named in the gate record are fenced out: none is
  seated anywhere in this build.

## Faith set — outcome (the gate's 17 terms, verb/noun splits shown)

Scout level stood at 1 fully attested / 2 partial / 14 GAP of 17. The
pre-build pass upgrades most rows on direct .dix verification — the
gate's own caveat, that the scout GAPs were *unverified, not absent*,
is borne out. What failed the pass stays GAP.

- **Seated as fixed seats (general senses):** God → **Diô** (dieu→diô,
  Dieu→Diô, both; the phrase *bon Diô* is also sighted inside the .dix
  itself, s.v. cenelle "perét a bon Diô"); prophet → **profèto**
  (prophète→profèto, both); messenger → **mèssagiér** (messager, both);
  apostle → **apôtro** (apôtre, both); revelation → **rèvèlacion**
  (révélation, both); mercy → **misèricôrde** (miséricorde, both);
  merciful → **misèricordiox** (miséricordieux, both); beneficent →
  **benfesant** (bienfaisant, both); paradise → **paradis** (both);
  hell → **enfèrn** (enfer, both); angel → **ange** (both; anjo RL
  variant noted, not seated); devil → **diâblo** (diable, both; Kaikki
  corroborates diâblo, gloss "devil"); prayer → **preyére** (prière,
  both; Kaikki corroborates preyére, gloss "prayer"); fasting →
  **jono** (jeûne, both) and fast (verb) → **jonar** (jeûner, both);
  alms → **armôna** (aumône, both); pilgrimage → **pèlerinâjo**
  (pèlerinage, both); resurrection → **rèsurrèccion** (résurrection,
  both); covenant → **aliance** (alliance, both); worship →
  **adorar** (adorer, both), adoration → **adoracion** (both);
  judge (verb) → **jugiér** (juger, both).
- **GAP on failed verification:** judgment (noun) — the .dix carries
  jugement only RL and French-identical, plus one LR pair (èmo) whose
  sense does not carry the noun; DicoFranPro sighted the headword with
  an ORB variant at the gate but the variant was not read. Under the
  pass rule the noun stays GAP; the verb jugiér is seated (the Walloon
  lane's pattern for the same split).
- **Satan:** attested in the .dix as a name (Satan→Satan, both). It
  therefore rides the proper-name rule (device D5) and keeps the
  master's form — a different outcome from Walloon, where the graded
  evidence found Satan as a name NOT FOUND and Robert ruled it GAP;
  here the attestation exists, and the difference is disclosed in the
  glossary.
- **The five distinction seats are GAP as distinctions, held open and
  disclosed, exactly as the gate requires:** a distinct form for Allah
  against generic God (the master carries 0 "Allah" tokens; God seats
  Diô); ṣalāt against generic prayer (preyére seats the generic sense
  only); zakāt against generic alms (armôna seats the generic sense
  only); ḥajj against generic pilgrimage (pèlerinâjo seats the generic
  sense only; the master's hajj tokens render ⟦GAP: hajj⟧); rasūl
  against generic messenger (mèssagiér seats the generic sense only).
  No distinction was coined, transliterated into the text as if
  Arpitan, or borrowed from French or Occitan.

## Everyday core — outcome (the gate's 20 items)

19 of 20 seated from both-direction .dix pairs, most corroborated in
Kaikki's own glosses (shown in brackets): I → je [Kaikki: je]; you →
tu (tu→te/tu, both); we → nos [Kaikki: nos]; who → qui; not → pas;
all → tot [Kaikki: tot]; one → un; two → doux [Kaikki: doux];
woman → fèna [Kaikki: fèna]; man → homo [Kaikki: homo]; child →
enfant; dog → chin [Kaikki: chin]; fish → pêsson [Kaikki: pêsson];
tree → âbro (arbre→âbro, both; the RL variant ârbro and Kaikki's local
forms are noted, not seated); leaf → fôlye [Kaikki: fôlye]; sun →
solely [Kaikki: solely]; water → égoua [Kaikki: égoua]; earth →
tèrra [Kaikki: tèrra]; name → nom.
- **GAP on failed verification:** many — beaucoup yields only adverb
  forms (brâvament "a lot", both) and RL/LR phrases; no determiner
  citation seat exists in the .dix for the master's determiner sense.
  Held open, never filled from French.

## Core function seats fixed from the same pass

of → de (de, both); in → dens (dans→dens, both); and → et (both);
lord → sègnor (seigneur, both); day → jorn (jour, both; DicoFranPro
headword sighted at the gate); night → nuet; world → mondo; heaven →
cièl; life → via; death → môrt; book → livra; sign → segno; truth →
veretât; path → chemin; light (noun) → lumiére; fire → fuè; house →
mêson; land → tèrra (terre; the country sense pays→payis noted);
sea → mar (mer→mar, first both-direction pair; gôlye, also listed, is
the gorge sense and is not seated for sea); give → balyér (donner,
both); say → dére (dire); come → venir; know → cognetre (connaître);
see → vêre (voir); hear → entendre; speak → parlar (parler); eat →
megiér (manger); drink (verb) → bêre (boire); sleep → dormir; send →
envoyér (envoyer); forgive → pardonar (pardonner); guide → guidar;
create → crèar (créer); punish → punir; reward → rècompensa
(récompense); help → édiér (aider, both); heart → côr (cœur, both;
Kaikki sighted côr at the gate); hand → man (main); eye → uely (œil,
both; eyes seated to the same citation form under device D2);
head → téta (tête; Kaikki sighted téta at the gate); mother → mâre
(mère); father → pâre (père); son → fily (fils); daughter → felye
(fille); wife → fèna (femme — the same attested form as woman, the
French source word covering both, disclosed); king → rê (roi);
servant → sèrvitor (serviteur); people → poplo (peuple); word →
parola (parole).

## Basmalah (1:1) — seated form and its ground

**dens lo nom de Diô, benfesant, misèricordiox** — dens (dans, both),
lo (le, both), nom (both), Diô, benfesant and misèricordiox all
.dix-attested above. No epithet is held open in this lane, because —
unlike Walloon, where mercy was a gate GAP — both adjectives passed
the verification pass. The Raḥmān/Raḥīm distinction as such is
disclosed in the manuscript front matter: benfesant and misèricordiox
are the attested general adjectives, not coined equivalents of the two
Arabic names.
