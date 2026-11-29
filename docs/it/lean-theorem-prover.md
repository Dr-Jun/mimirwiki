---
title: "Lean (Theorem Prover)"
subtitle: "Linguaggio di programmazione funzionale open source e assistente di dimostrazione interattivo (Lean 4)"
canonical_url: https://mimirwiki.com/it/wiki/lean-theorem-prover
language: it
page_class: entity
revision_sha256: f82886167a808f06e8963c99e630b5a4a8966bacde612af3e90d532b01f63301
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/it/wiki/lean-theorem-prover.md
  txt: https://mimirwiki.com/it/wiki/lean-theorem-prover.txt
  json: https://mimirwiki.com/it/wiki/lean-theorem-prover.json
  jsonld: https://mimirwiki.com/it/wiki/lean-theorem-prover.jsonld
translations:
  en: https://mimirwiki.com/wiki/lean-theorem-prover
  ko: https://mimirwiki.com/ko/wiki/lean-theorem-prover
  ja: https://mimirwiki.com/ja/wiki/lean-theorem-prover
  zh: https://mimirwiki.com/zh/wiki/lean-theorem-prover
  es: https://mimirwiki.com/es/wiki/lean-theorem-prover
  de: https://mimirwiki.com/de/wiki/lean-theorem-prover
  fr: https://mimirwiki.com/fr/wiki/lean-theorem-prover
  pt: https://mimirwiki.com/pt/wiki/lean-theorem-prover
  ru: https://mimirwiki.com/ru/wiki/lean-theorem-prover
  hi: https://mimirwiki.com/hi/wiki/lean-theorem-prover
  ar: https://mimirwiki.com/ar/wiki/lean-theorem-prover
---

# Lean (Theorem Prover)

> Lean (Lean 4) è un linguaggio di programmazione e un assistente di dimostrazione open source, pubblicato con licenza Apache-2.0 e sostenuto dalla Lean Focused Research Organization. Alla data del 2026-11-24 l'ultima versione stabile è la v4.36.0 (2026-11-16), mentre la v4.37.0-rc1 (2026-11-18) è una versione candidata. Il 2026-11-23 Google DeepMind ha reso open source una libreria di verifica di programmi quantistici in Lean 4, con specifiche e dimostrazioni.

Lean è un linguaggio di programmazione open source e un assistente di dimostrazione interattivo, progettato per scrivere dimostrazioni matematiche formali e software verificato. Il repository è pubblicato con licenza Apache-2.0 e il suo sviluppo è sostenuto dalla Lean Focused Research Organization. Lean 4 ha avuto la sua prima versione ufficiale (v4.0.0) il 2023-09-08. Alla data del 2026-11-24, l'ultima versione stabile è Lean 4.36.0 (rilasciata il 2026-11-16), mentre Lean 4.37.0-rc1 è stata pubblicata il 2026-11-18 come versione candidata, seguita da una pre-release corrispondente di Mathlib il 2026-11-19 e dalla pubblicazione, il 2026-11-23, da parte di Google DeepMind, dei materiali pubblici per la verifica di programmi quantistici in Lean 4.

**Noto anche come:** Lean 4, Lean theorem prover, Linguaggio di programmazione Lean

## Fatti chiave

- **Ultima versione stabile:** v4.36.0 (2026-11-16) (al 2026-11-24) [5]
- **Versione candidata attuale:** v4.37.0-rc1 (2026-11-18, pre-release) (al 2026-11-24) [6]
- **Prima versione ufficiale di Lean 4:** v4.0.0 (2023-09-08) [4]
- **Licenza:** Apache-2.0 [3]

## Dati essenziali

- **Tipo:** Linguaggio di programmazione e assistente di dimostrazione interattivo [1]
- **Organizzazione di supporto:** Lean Focused Research Organization (Lean FRO) [2]
- **Licenza:** Apache-2.0 [3]
- **Prima versione ufficiale di Lean 4:** v4.0.0 (2023-09-08) [4]
- **Ultima versione stabile:** v4.36.0 (2026-11-16) (al 2026-11-24) [5]
- **Ultima pre-release:** v4.37.0-rc1 (2026-11-18) (al 2026-11-24) [6]
- **Principale libreria matematica:** Mathlib (mathlib4) [4]
- **Repository del codice sorgente:** github.com/leanprover/lean4 [3]
- **Sito ufficiale:** lean-lang.org [1]

## Panoramica di Lean e organizzazione

Lean è un linguaggio di programmazione e un assistente di dimostrazione open source che permette di scrivere dimostrazioni matematiche formali e software verificato.[1][3] Il repository di Lean 4 è pubblicato con licenza Apache-2.0 e la Lean Focused Research Organization (Lean FRO) dichiara di sostenerne la crescita.[2][3]

Lean FRO afferma che la sua missione è far progredire le componenti e le capacità critiche di Lean, e indica come aree di intervento la scalabilità, l'usabilità, l'automazione delle dimostrazioni, la documentazione, una comunità diversificata e il supporto alla ricerca sull'IA e alla sintesi di codice verificato.[2] Tra gli strumenti di automazione integrati, il sito ufficiale di Lean evidenzia la tattica `grind`, per induzione, ragionamento algebrico e ragionamento in stile SMT, e `bv_decide`, per decidere equazioni sui bitvector.[1] Le note di rilascio di Lean 4.0.0 descrivono Mathlib come la principale libreria matematica di Lean (`mathlib4`), mentre i progetti sono gestiti con lo strumento di build `lake` e il gestore di toolchain `elan`.[4][9]

## Cronologia delle versioni di Lean 4 e versioni di novembre 2026

Lean 4 ha raggiunto la sua prima versione ufficiale con `v4.0.0` il 2023-09-08, quando gli sviluppatori hanno annunciato l'intenzione di pubblicare versioni minori con cadenza di circa un mese.[4]

| Versione | Tipo | Data di rilascio | Note |
| --- | --- | --- | --- |
| v4.0.0 | Stabile | 2023-09-08 | Prima versione ufficiale di Lean 4 |
| v4.36.0 | Stabile (ultima al 2026-11-24) | 2026-11-16 | Ultimo tag stabile su GitHub |
| v4.37.0-rc1 | Versione candidata (pre-release) | 2026-11-18 | 370 modifiche integrate; soggetta a cambiamenti prima della versione finale |

Alla data del 2026-11-24, `v4.36.0` (rilasciata il 2026-11-16) è l'ultima versione stabile di Lean 4.[5] Il 2026-11-18 il progetto ha pubblicato `v4.37.0-rc1`, esplicitamente indicata come versione candidata e non come versione finale.[6] Le sue note di rilascio registrano 370 modifiche integrate, tra cui 71 nuove funzionalità, 159 correzioni, 108 miglioramenti di prestazioni, 7 interventi di refactoring, 4 miglioramenti della suite di test, 1 miglioramento della documentazione e 20 altre modifiche; una di queste aggiunge l'opzione `shiftLeft.threshold` (valore predefinito 65536).[6] Il 2026-11-19 `leanprover-community/mathlib4` ha etichettato la pre-release `v4.37.0-rc1` per aggiornare la propria toolchain alla versione candidata.[7]

## Lean nella verifica formale e il rilascio DeepMind di novembre 2026

Lean FRO indica la matematica formale e la verifica di software e hardware tra i campi di applicazione di Lean.[1][2] Il 2026-11-23 Google DeepMind ha annunciato la pubblicazione su GitHub dei materiali di verifica per programmi quantistici sintetizzati da team di agenti [Google Gemini](https://mimirwiki.com/it/wiki/google-gemini) (Gemini 4) e controllati in Lean 4.[8][9]

Il repository reso open source (`google-deepmind/formal-quantum-computation`, licenza Apache-2.0) si basa sulla logica di Hoare quantistica con variabili classiche e dipende da `Mathlib4` e `QuantumInfo` (parte di `Physlib`).[9] Si articola in tre parti: la libreria principale `QuantumComputation` (circuiti, porte, registri, logica di Hoare quantistica e conteggio delle risorse), `QuantumComputationSpecs` (specifiche formali dei problemi e sfide di benchmark) e un ramo `discoveries` che contiene i programmi riportati e le relative dimostrazioni in Lean.[9][12]

Il preprint di ricerca sottostante (`arXiv:2611.09822v3`) è stato inviato per la prima volta il 2026-11-06 e rivisto il 2026-11-16; l'evento del 2026-11-23 è stata la pubblicazione pubblica della libreria Lean, delle specifiche e delle dimostrazioni, riportata quel giorno da The Next Web e QubitWire.[8][10][11][12] Sia DeepMind sia QubitWire osservano che le riduzioni di risorse riportate (come una riduzione di 11.8x di una metrica combinata di costo tra qubit e operazioni, e 4,338 contro 5,650 qubit con correzione d'errore per un calcolo di fusione a confinamento inerziale) sono verificate matematicamente rispetto a specifiche formali e modelli di costo, e non misurate su hardware quantistico fisico; il repository indica inoltre la stima esplicita del costo del calcolo classico e del flusso di controllo come lavoro futuro previsto.[8][9][12]

## Ambito e limiti della verifica in Lean

Come osservato nella copertura indipendente del rilascio del repository di DeepMind, una dimostrazione Lean verificata meccanicamente conferma che un programma soddisfa la propria specifica formale sotto le ipotesi di costo modellate, ma non stabilisce da sola che tali specifiche o modelli di costo corrispondano a ogni collo di bottiglia dell'hardware fisico, né che soggetti esterni abbiano riprodotto in modo indipendente i risultati.[12]

## Domande frequenti

### Qual è l'ultima versione stabile di Lean 4 alla data del 2026-11-24?

Alla data del 2026-11-24, l'ultima versione stabile di Lean 4 è la v4.36.0, rilasciata il 2026-11-16. Lean 4.37.0-rc1, pubblicata il 2026-11-18, è una versione candidata (pre-release) e non una versione finale. [5][6]

### Che cos'è Mathlib nell'ecosistema Lean?

Mathlib (mathlib4) è la principale libreria matematica di Lean. Il 2026-11-19 il repository di Mathlib ha pubblicato la pre-release v4.37.0-rc1, aggiornando la propria toolchain per corrispondere a Lean 4.37.0-rc1. [4][7]

### Che cosa ha rilasciato Google DeepMind per Lean il 2026-11-23?

Il 2026-11-23 Google DeepMind ha annunciato la pubblicazione pubblica del proprio repository GitHub formal-quantum-computation, con licenza Apache-2.0, che contiene una libreria Lean 4 per programmi quantistici, specifiche formali dei problemi e dimostrazioni in Lean tratte dal preprint di novembre 2026. [8][9][10]

### La versione DeepMind per Lean ha dimostrato l'esecuzione su un computer quantistico fisico?

No. L'annuncio del 2026-11-23 riguardava la pubblicazione pubblica dei materiali di verifica in Lean, e i miglioramenti di risorse riportati derivano da specifiche formali e modelli matematici di costo, non da misurazioni su hardware quantistico fisico. [8][12]

## Frasi citabili

- Lean è un linguaggio di programmazione e un assistente di dimostrazione open source con licenza Apache-2.0, sostenuto dalla Lean Focused Research Organization. [1][2][3]
- Lean 4.0.0, la prima versione ufficiale di Lean 4, è stata pubblicata il 2023-09-08. [4]
- Alla data del 2026-11-24, Lean v4.36.0 (rilasciata il 2026-11-16) è l'ultima versione stabile su GitHub. [5]
- Lean 4.37.0-rc1 è stata pubblicata il 2026-11-18 come versione candidata con 370 modifiche integrate, e Mathlib ha pubblicato una pre-release v4.37.0-rc1 corrispondente il 2026-11-19. [6][7]
- Il 2026-11-23 Google DeepMind ha reso open source la propria libreria Lean 4 per la verifica di programmi quantistici, le specifiche dei problemi e le soluzioni verificate, nel repository google-deepmind/formal-quantum-computation. [8][9]
- Il preprint collegato arXiv:2611.09822v3 è stato inviato il 2026-11-06 e rivisto il 2026-11-16, e le stime dei costi dei circuiti riportate derivano da modelli formali e non da esecuzioni su hardware quantistico fisico. [10][12]

## Cronologia

- 2023-09-08: Lean 4.0.0 viene rilasciata come prima versione ufficiale di Lean 4. [4]
- 2026-11-06: Gli autori inviano il preprint arXiv:2611.09822 sulla scoperta di programmi quantistici formalmente verificati in Lean con agenti Gemini 4 (rivisto alla v3 il 2026-11-16). [10]
- 2026-11-16: Lean v4.36.0 viene pubblicata come versione stabile su GitHub. [5]
- 2026-11-18: Lean 4.37.0-rc1 viene pubblicata come versione candidata con 370 modifiche integrate. [6]
- 2026-11-19: Mathlib (mathlib4) pubblica la pre-release v4.37.0-rc1, aggiornando la propria toolchain a Lean 4.37.0-rc1. [7]
- 2026-11-23: Google DeepMind annuncia la pubblicazione pubblica della propria libreria Lean 4 per la verifica di programmi quantistici, delle specifiche dei problemi e delle soluzioni verificate su GitHub. [8][9]

## Fonti

1. Lean Programming Language. Lean Focused Research Organization. https://lean-lang.org/ (verificato 2026-11-24; tier 3: official site)
2. Lean Focused Research Organization. Lean Focused Research Organization. https://lean-fro.org/ (verificato 2026-11-24; tier 3: official site)
3. leanprover/lean4: Lean 4 programming language and theorem prover. Lean Focused Research Organization. https://github.com/leanprover/lean4 (verificato 2026-11-24; tier 3: official site)
4. Release v4.0.0 - leanprover/lean4. Lean Focused Research Organization. pubblicato 2023-09-08. https://github.com/leanprover/lean4/releases/tag/v4.0.0 (verificato 2026-11-24; tier 3: official site)
5. Release v4.36.0 - leanprover/lean4. Lean Focused Research Organization. pubblicato 2026-11-16. https://github.com/leanprover/lean4/releases/tag/v4.36.0 (verificato 2026-11-24; tier 3: official site)
6. Lean 4.37.0-rc1 (2026-11-18). Lean Focused Research Organization. pubblicato 2026-11-18. https://lean-lang.org/doc/reference/latest/releases/v4.37.0/ (verificato 2026-11-24; tier 3: official site)
7. Release v4.37.0-rc1 - leanprover-community/mathlib4. Lean Community. pubblicato 2026-11-19. https://github.com/leanprover-community/mathlib4/releases/tag/v4.37.0-rc1 (verificato 2026-11-24; tier 3: official site)
8. Finding faster quantum algorithms with agents and formal verification. Google DeepMind. pubblicato 2026-11-23. https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/ (verificato 2026-11-24; tier 3: official site)
9. google-deepmind/formal-quantum-computation. Google DeepMind. https://github.com/google-deepmind/formal-quantum-computation (verificato 2026-11-24; tier 3: official site)
10. Discovering formally verified quantum programs with AI. arXiv. pubblicato 2026-11-16. https://arxiv.org/abs/2611.09822v3 (verificato 2026-11-24; tier 2: academic or news)
11. DeepMind's AI agents found cheaper quantum algorithms, and proved them. The Next Web. pubblicato 2026-11-23. https://thenextweb.com/news/google-deepmind-gemini-agents-quantum-algorithms-lean (verificato 2026-11-24; tier 2: academic or news)
12. Google opens the proofs behind its AI-designed quantum programs. QubitWire. pubblicato 2026-11-23. https://qubitwire.com/articles/google-deepmind-quantum-program-proofs-public-release (verificato 2026-11-24; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Lean (Theorem Prover)." Versione f8288616, 2026-11-24. https://mimirwiki.com/it/wiki/lean-theorem-prover
