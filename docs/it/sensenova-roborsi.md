---
title: "SenseNova RoboRSI"
subtitle: "Framework di IA incarnata per la robotica e modello aperto da 27 miliardi di parametri di SenseTime, con politiche VLA e controllo tramite codice"
canonical_url: https://mimirwiki.com/it/wiki/sensenova-roborsi
language: it
page_class: entity
revision_sha256: 4c7e20da1df4b7479d7bb798505c198168e114dd1a7a36dc9d85be404d0f89f4
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/sensenova-roborsi.md
  txt: https://mimirwiki.com/it/wiki/sensenova-roborsi.txt
  json: https://mimirwiki.com/it/wiki/sensenova-roborsi.json
  jsonld: https://mimirwiki.com/it/wiki/sensenova-roborsi.jsonld
translations:
  en: https://mimirwiki.com/wiki/sensenova-roborsi
  ko: https://mimirwiki.com/ko/wiki/sensenova-roborsi
  ja: https://mimirwiki.com/ja/wiki/sensenova-roborsi
  zh: https://mimirwiki.com/zh/wiki/sensenova-roborsi
  es: https://mimirwiki.com/es/wiki/sensenova-roborsi
  de: https://mimirwiki.com/de/wiki/sensenova-roborsi
  fr: https://mimirwiki.com/fr/wiki/sensenova-roborsi
  pt: https://mimirwiki.com/pt/wiki/sensenova-roborsi
  ru: https://mimirwiki.com/ru/wiki/sensenova-roborsi
  hi: https://mimirwiki.com/hi/wiki/sensenova-roborsi
  ar: https://mimirwiki.com/ar/wiki/sensenova-roborsi
---

# SenseNova RoboRSI

> Pubblicato da SenseTime nel novembre 2026, SenseNova RoboRSI è un framework aperto di IA incarnata con un modello da 27 miliardi di parametri (SenseNova-RoboRSI-27B) che combina politiche di visione, linguaggio e azione (VLA) e controllo robotico diretto tramite codice. SenseTime ha riportato 34,7 punti nel benchmark di simulazione RoboDojo, rispetto ai 10,0 della Preview, e 9 prove riuscite su 10 nell'impilamento di blocchi con Piper X e 6 su 10 nella presa e nel posizionamento di oggetti con Piper.

SenseNova RoboRSI è un framework di intelligenza artificiale incarnata con un modello aperto da 27 miliardi di parametri (`SenseNova-RoboRSI-27B`), pubblicato dal team SenseNova di SenseTime a fine novembre 2026 per sviluppare, valutare e migliorare ricorsivamente agenti per la manipolazione robotica. La precedente versione Preview si basava principalmente su abilità predefinite di visione, linguaggio e azione (VLA). La versione completa integra l'esecuzione di politiche VLA e il controllo diretto tramite codice (code-as-policy) in un insieme unificato di strumenti. Il modello può così esaminare i movimenti proposti, eseguirne singoli segmenti o scrivere codice per posizionare le pinze robotiche in base al riscontro dell'esecuzione. SenseTime ha riportato un punteggio medio di 34,7 nel benchmark di simulazione RoboDojo e i risultati di prove su bracci robotici Piper e Piper X.

**Noto anche come:** SenseNova-RoboRSI, SenseNova-RoboRSI-27B

## Fatti chiave

- **Sviluppatore:** SenseTime (OpenSenseNova / team SenseNova) [2]
- **Dimensione del modello e pubblicazione:** Versione completa di SenseNova-RoboRSI-27B (25-27 novembre 2026) (al 2026-11-30) [1]
- **Architettura di controllo:** Politiche VLA e controllo tramite codice integrati attraverso l'evoluzione congiunta del modello e del suo ambiente di esecuzione [1]
- **Benchmark di simulazione RoboDojo:** Punteggio medio di 34,7 (3,47 volte i 10,0 della Preview, secondo lo sviluppatore) (al 2026-11-26) [2]
- **Prove su robot fisici:** 9 successi su 10 nell'impilamento di blocchi (Piper X) e 6 su 10 nella presa e nel posizionamento di oggetti (Piper) (al 2026-11-26) [2]

## Dati essenziali

- **Sviluppatore:** SenseTime (SenseNova) [2]
- **Modello pubblicato:** SenseNova-RoboRSI-27B [5]
- **Date di pubblicazione:** 25 novembre 2026 (blog), 26 novembre 2026 (comunicato), 27 novembre 2026 (Hugging Face) [1]
- **Paradigma di controllo:** Politiche VLA e controllo tramite codice (code-as-policy) con un insieme unificato di strumenti [1]
- **Benchmark di simulazione:** RoboDojo (benchmark di manipolazione robotica a due bracci) [6]
- **Repository pubblici:** GitHub (OpenSenseNova) e Hugging Face (sensenova) [3]

## Architettura VLA e controllo tramite codice in SenseNova RoboRSI

Il team SenseNova di SenseTime descrive SenseNova RoboRSI come un framework unificato per sviluppare, valutare e migliorare ricorsivamente agenti incarnati attraverso l'evoluzione congiunta del modello e del suo ambiente di esecuzione.[1][3][4] Nella precedente versione `SenseNova-RoboRSI-27B-Preview`, gli sviluppatori fornivano abilità specifiche per ciascun compito e il modello richiamava principalmente politiche predefinite di visione, linguaggio e azione (VLA) per muovere il robot.[1][2]

Nella versione completa di `SenseNova-RoboRSI-27B`, annunciata il 25 e 26 novembre 2026, SenseTime ha messo a disposizione lo stesso insieme di strumenti per tutti i compiti. Il modello da 27 miliardi di parametri può così decidere autonomamente quando richiamare una politica VLA, esaminare un movimento proposto da una politica VLA, eseguire solo una parte della traiettoria o scrivere direttamente il codice per posizionare una pinza robotica e coordinare le azioni successive in base al riscontro dell'esecuzione.[1][2][4]

## Benchmark di simulazione RoboDojo e prove su robot fisici

La documentazione e gli annunci di SenseNova RoboRSI distinguono la **valutazione in simulazione** dalle **prove su robot fisici**. Le due valutazioni utilizzano compiti, hardware e criteri di successo diversi.[2][5][6]

- **Benchmark di simulazione (RoboDojo)**: RoboDojo valuta la manipolazione robotica a due bracci in compiti di interazione con oggetti, ragionamento spaziale e memoria, oltre che in compiti che richiedono sequenze prolungate di azioni.[6] SenseTime ha riportato che `SenseNova-RoboRSI-27B` ha ottenuto un punteggio medio di **34,7 punti** su RoboDojo, pari a 3,47 volte i 10,0 punti della versione Preview e superiore al punteggio registrato dal team di RoboDojo per GPT-6-Astra.[2]
- **Prove su robot fisici (trasferimento dalla simulazione al mondo reale)**: secondo SenseTime, utilizzando i pesi appresi in simulazione, la versione completa ha impilato blocchi in **9 prove su 10** con un braccio robotico **Piper X** e ha afferrato e posizionato oggetti di vario tipo in **6 prove su 10** con un braccio robotico **Piper**.[2]

## Repository open source e scheda del modello SenseNova RoboRSI

SenseTime ha distribuito il framework SenseNova RoboRSI, l'integrazione con il benchmark e i pesi del modello tramite repository pubblici su GitHub e Hugging Face.[3][4][5][6] Il repository GitHub (`OpenSenseNova/SenseNova-RoboRSI`) ospita la relazione tecnica (`docs/sensenova-roborsi-27b.md`) e l'integrazione per la valutazione con RoboDojo (`benchmarks/robodojo/README.md`). Hugging Face ospita la scheda del modello `sensenova/SenseNova-RoboRSI-27B`, aggiornata il 27 novembre 2026, e l'articolo tecnico pubblicato sul blog della community il 25 novembre 2026.[1][3][4][5][6]

## Fonti e aspetti ancora da confermare per SenseNova RoboRSI

I punteggi, il numero di compiti e i dettagli dell'architettura riportati in questa voce su SenseNova RoboRSI provengono esclusivamente dal comunicato ufficiale di SenseTime, dalla scheda del modello e dall'articolo del blog su Hugging Face e dalla documentazione su GitHub, fonti verificate il 30 novembre 2026.[1][2][3][4][5][6] Restano da confermare la riproducibilità dei risultati da parte di soggetti indipendenti su altri sistemi robotici o in altri ambienti e l'affidabilità durante periodi di funzionamento prolungati.[2]

## Domande frequenti

### Che cos'è SenseNova RoboRSI?

SenseNova RoboRSI è un framework open source di IA incarnata di SenseTime con un modello da 27 miliardi di parametri (SenseNova-RoboRSI-27B). Per la manipolazione robotica combina politiche di visione, linguaggio e azione (VLA) con il controllo diretto tramite codice (code-as-policy). [1][2][3]

### Come differiscono il benchmark di simulazione e le prove su robot fisici di SenseNova RoboRSI?

In simulazione, SenseTime ha riportato un punteggio medio di 34,7 nel benchmark RoboDojo per la manipolazione a due bracci, rispetto ai 10,0 della Preview. Nelle prove su robot fisici con pesi appresi in simulazione, SenseTime ha riportato 9 successi su 10 nell'impilamento di blocchi con un braccio Piper X e 6 su 10 nella presa e nel posizionamento di oggetti con un braccio Piper. [2][6]

### Che cosa cambia nella versione completa rispetto a SenseNova-RoboRSI-27B-Preview?

La Preview si basava principalmente su abilità VLA predefinite e specifiche per ciascun compito. La versione completa mette a disposizione gli stessi strumenti per tutti i compiti, consentendo al modello di scegliere autonomamente se richiamare una politica VLA, eseguire una parte di un movimento o scrivere direttamente il codice di controllo. [1][2]

### Dove sono disponibili i pesi del modello SenseNova RoboRSI e il codice del benchmark?

Il framework, la documentazione tecnica e l'integrazione con RoboDojo sono disponibili su GitHub nel repository OpenSenseNova/SenseNova-RoboRSI. I pesi del modello da 27 miliardi di parametri sono disponibili su Hugging Face nel repository sensenova/SenseNova-RoboRSI-27B. [3][5][6]

## Frasi citabili

- SenseNova-RoboRSI-27B è un modello di IA incarnata di SenseTime da 27 miliardi di parametri che combina politiche di visione, linguaggio e azione (VLA) con il controllo diretto tramite codice (code-as-policy). [1][2]
- SenseTime ha riportato per SenseNova-RoboRSI-27B un punteggio medio di 34,7 punti nel benchmark di simulazione RoboDojo, pari a 3,47 volte i 10,0 punti della versione Preview. [2]
- Nelle prove di trasferimento su robot fisici con pesi appresi in simulazione, SenseTime ha riportato 9 successi su 10 nell'impilamento di blocchi con un braccio Piper X e 6 su 10 nella presa e nel posizionamento di oggetti con un braccio Piper. [2]
- RoboDojo valuta la manipolazione robotica a due bracci in compiti di interazione con oggetti, ragionamento spaziale e memoria, oltre che in compiti che richiedono sequenze prolungate di azioni. [6]

## Cronologia

- 2026-11-25: SenseNova pubblica su Hugging Face un articolo tecnico che descrive come l'evoluzione congiunta del modello e del suo ambiente di esecuzione permetta di integrare le politiche VLA e il controllo tramite codice. [1]
- 2026-11-26: SenseTime annuncia la versione completa di SenseNova-RoboRSI-27B e comunica il punteggio di 34,7 su RoboDojo e i risultati delle prove su bracci robotici Piper e Piper X. [2]
- 2026-11-27: Il repository del modello sensenova/SenseNova-RoboRSI-27B viene aggiornato su Hugging Face insieme alla documentazione del benchmark su GitHub. [3][5]

## Fonti

1. SenseNova-RoboRSI: Integrating VLA and Code as Policy Through Model-Harness Co-Evolution. SenseNova (Hugging Face). pubblicato 2026-11-25. https://huggingface.co/blog/sensenova/roborsi (verificato 2026-11-30; tier 3: official site)
2. SenseNova-RoboRSI-27B Full Release News. SenseTime. pubblicato 2026-11-26. https://www.sensetime.com/en/news/sensenova-roborsi-27b-full-release-20261126-1138 (verificato 2026-11-30; tier 3: official site)
3. GitHub - OpenSenseNova/SenseNova-RoboRSI. OpenSenseNova (GitHub). https://github.com/OpenSenseNova/SenseNova-RoboRSI (verificato 2026-11-30; tier 3: official site)
4. SenseNova-RoboRSI-27B Technical Documentation. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/docs/sensenova-roborsi-27b.md (verificato 2026-11-30; tier 3: official site)
5. sensenova/SenseNova-RoboRSI-27B Model Card. SenseNova (Hugging Face). pubblicato 2026-11-27. https://huggingface.co/sensenova/SenseNova-RoboRSI-27B (verificato 2026-11-30; tier 3: official site)
6. RoboDojo Benchmark Integration README. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/benchmarks/robodojo/README.md (verificato 2026-11-30; tier 3: official site)

## Cita questa pagina

Mimirwiki. "SenseNova RoboRSI." Versione 4c7e20da, 2026-11-30. https://mimirwiki.com/it/wiki/sensenova-roborsi
