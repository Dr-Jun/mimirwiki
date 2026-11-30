---
title: "Amazon Neptune Graph Sessions"
subtitle: "Modalità di calcolo gestita per grafi in Amazon Neptune Analytics, con scalabilità fino a zero, progettata per agenti di IA e carichi di lavoro intermittenti"
canonical_url: https://mimirwiki.com/it/wiki/amazon-neptune-graph-sessions
language: it
page_class: entity
revision_sha256: a4df54c43206c7b313afc2acc5bc397ddc3fdfcd8df21e6b364283d0f5e29206
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/amazon-neptune-graph-sessions.md
  txt: https://mimirwiki.com/it/wiki/amazon-neptune-graph-sessions.txt
  json: https://mimirwiki.com/it/wiki/amazon-neptune-graph-sessions.json
  jsonld: https://mimirwiki.com/it/wiki/amazon-neptune-graph-sessions.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-neptune-graph-sessions
  ko: https://mimirwiki.com/ko/wiki/amazon-neptune-graph-sessions
  ja: https://mimirwiki.com/ja/wiki/amazon-neptune-graph-sessions
  zh: https://mimirwiki.com/zh/wiki/amazon-neptune-graph-sessions
  es: https://mimirwiki.com/es/wiki/amazon-neptune-graph-sessions
  de: https://mimirwiki.com/de/wiki/amazon-neptune-graph-sessions
  fr: https://mimirwiki.com/fr/wiki/amazon-neptune-graph-sessions
  pt: https://mimirwiki.com/pt/wiki/amazon-neptune-graph-sessions
  ru: https://mimirwiki.com/ru/wiki/amazon-neptune-graph-sessions
  hi: https://mimirwiki.com/hi/wiki/amazon-neptune-graph-sessions
  ar: https://mimirwiki.com/ar/wiki/amazon-neptune-graph-sessions
---

# Amazon Neptune Graph Sessions

> Amazon Neptune Graph Sessions è una modalità di calcolo per grafi di Amazon Neptune Analytics con scalabilità fino a zero, rilasciata il 27 novembre 2026. Le sessioni partono da 4 o 8 s-NCU, possono raddoppiare la memoria iniziale, arrestano il calcolo dopo 15 minuti di inattività e si riattivano in meno di 20 secondi, conservando i dati del grafo e gli indici vettoriali.

Amazon Neptune Graph Sessions è una modalità di calcolo gestita di Amazon Neptune Analytics, resa generalmente disponibile da Amazon Web Services (AWS) il 27 novembre 2026. Esegue grafi di dimensioni contenute, ridimensiona automaticamente la memoria, azzera le risorse di calcolo dopo 15 minuti di inattività e le riattiva all'arrivo della query successiva. I grafi con capacità preallocata di Neptune Analytics richiedono almeno 16 m-NCU e risorse di calcolo dedicate sempre attive. Le sessioni partono da 4 o 8 s-NCU e conservano i dati del grafo, gli indici vettoriali e la configurazione durante l'arresto. AWS ha progettato questa modalità per agenti di IA, assistenti GraphRAG e carichi di lavoro di analisi intermittenti o dedicati a singoli tenant.

**Noto anche come:** Neptune Graph Sessions, Amazon Neptune Analytics Graph Sessions

## Fatti chiave

- **Disponibilità generale:** 27 novembre 2026 (AWS) [1]
- **Capacità iniziale e massima:** 4 s-NCU (fino a 8 s-NCU) oppure 8 s-NCU (fino a 16 s-NCU) (al 2026-11-30) [1]
- **Arresto e riattivazione automatici:** Arresto dopo 15 minuti di inattività, creazione in circa 30 secondi e riattivazione in meno di 20 secondi (al 2026-11-30) [2]
- **Regioni AWS disponibili:** 10 regioni (Stati Uniti orientali e occidentali, Asia-Pacifico, Europa) (al 2026-11-30) [4]
- **Quote predefinite per regione:** Fino a 25 sessioni complessive e 10 attive (quote modificabili) (al 2026-11-30) [4]

## Dati essenziali

- **Fornitore:** Amazon Web Services (AWS) [1]
- **Servizio di riferimento:** Amazon Neptune Analytics [2]
- **Data di rilascio:** 27 novembre 2026 [6]
- **Unità di capacità:** s-NCU (unità di capacità Neptune per le sessioni) [1]
- **Tempo di inattività prima dell'arresto automatico:** 15 minuti senza traffico [3]
- **Snapshot dei grafi:** Non supportati da Graph Sessions [4]
- **Parametro di configurazione:** computeConfiguration (sostituisce il parametro deprecato provisionedMemory) [6]

## Architettura e scalabilità di Amazon Neptune Graph Sessions

Amazon Neptune Graph Sessions usa lo stesso motore, le stesse API, la stessa console e le stesse autorizzazioni di AWS Identity and Access Management (IAM) dei grafi con capacità preallocata di Neptune Analytics. Cambia il modo in cui le risorse di calcolo vengono assegnate e fatturate.[2][5] Gli sviluppatori scelgono tra un grafo con capacità preallocata e una sessione tramite il parametro obbligatorio `computeConfiguration`, introdotto il 27 novembre 2026, quando `provisionedMemory` è stato deprecato.[5][6]

Ogni sessione parte da una memoria di lavoro di 4 o 8 s-NCU (unità di capacità Neptune per le sessioni), che può raggiungere il doppio della capacità iniziale: fino a 8 s-NCU per una sessione da 4 s-NCU e fino a 16 s-NCU per una da 8 s-NCU.[1] Secondo AWS, le sessioni si creano in circa 30 secondi e sono pensate per carichi di lavoro basati su agenti, assistenti GraphRAG e grafi isolati per singolo tenant con traffico intermittente o imprevedibile.[1][2]

## Arresto automatico, riattivazione e fatturazione di Amazon Neptune Graph Sessions

Amazon Neptune Graph Sessions gestisce automaticamente il ciclo di vita delle risorse di calcolo, senza richiedere chiamate manuali di avvio o arresto.[3] Una sessione attiva elabora le query sfruttando appieno le prestazioni del motore e pubblica metriche su Amazon CloudWatch. Il calcolo viene fatturato al secondo in base alla memoria utilizzata, con la capacità iniziale scelta come soglia minima, a cui si aggiunge il costo dell'archiviazione.[3]

Dopo 15 minuti senza traffico, la sessione si arresta automaticamente e le risorse di calcolo scendono a zero.[1][3] Durante l'arresto AWS conserva i dati del grafo, gli indici vettoriali e la configurazione della sessione, evitando di dover ricaricare i dati. L'account paga soltanto per l'archiviazione dei dati conservati, senza costi di calcolo.[3][5] All'arrivo di una nuova query, la sessione si riattiva automaticamente in meno di 20 secondi.[2][5]

## Confronto tra Amazon Neptune Graph Sessions e i grafi con capacità preallocata

La documentazione AWS distingue Amazon Neptune Graph Sessions dai grafi con capacità preallocata di Neptune Analytics per continuità del carico di lavoro, capacità minima e funzionalità supportate.[1][4][5]

| Caratteristica | Neptune Graph Sessions | Grafi con capacità preallocata |
| --- | --- | --- |
| Capacità minima | 4 o 8 s-NCU | Almeno 16 m-NCU |
| Risorse di calcolo | Si azzerano dopo 15 minuti di inattività e si riattivano in meno di 20 secondi | Le risorse dedicate restano attive fino all'arresto o all'eliminazione del grafo |
| Carichi di lavoro più adatti | Agenti di IA, GraphRAG, carichi dedicati a singoli tenant, query intermittenti | Pipeline attive 24 ore su 24, 7 giorni su 7, carichi con requisiti di memoria elevati o vincoli stringenti sulla latenza della prima query |
| Snapshot dei grafi | Non supportati | Supportati (quota predefinita di 50 per regione) |
| Quota predefinita per regione | 25 sessioni complessive, di cui fino a 10 attive (quote modificabili) | 10 grafi con capacità preallocata (quota modificabile) |

Al 30 novembre 2026, Amazon Neptune Graph Sessions è disponibile in 10 regioni AWS: `us-east-1`, `us-east-2`, `us-west-2`, `ap-south-1`, `ap-southeast-1`, `ap-southeast-2`, `ap-northeast-1`, `eu-central-1`, `eu-west-1` e `eu-north-1`.[4] Il numero di richieste gestite al secondo aumenta con il numero di vCPU e raggiunge circa 40 richieste al secondo con 4 vCPU. Se un account raggiunge la quota massima di sessioni attive (10 per impostazione predefinita), una sessione arrestata non può riattivarsi automaticamente all'arrivo di una query.[4]

## Fonti e aspetti non confermati di Amazon Neptune Graph Sessions

Le specifiche di Amazon Neptune Graph Sessions riportate in questa voce provengono dall'annuncio di AWS del 27 novembre 2026 e dalla guida per l'utente di Neptune Analytics, consultati e verificati il 30 novembre 2026.[1][2][3][4][5][6] Al di fuori della documentazione AWS, restano da confermare i costi complessivi per carichi di lavoro reali, i risultati di benchmark indipendenti sulla latenza delle query e i tempi esatti di riattivazione per grafi di dimensioni diverse.[1][2]

## Domande frequenti

### In che modo Amazon Neptune Graph Sessions differisce dai grafi con capacità preallocata di Neptune Analytics?

Le sessioni partono da 4 o 8 s-NCU, arrestano automaticamente il calcolo dopo 15 minuti di inattività e si riattivano in meno di 20 secondi. I grafi con capacità preallocata richiedono almeno 16 m-NCU, mantengono attive le risorse di calcolo dedicate e supportano gli snapshot dei grafi. [1][4][5]

### I dati del grafo vanno persi quando le risorse di una Neptune Graph Session scendono a zero?

No. Quando una sessione si arresta automaticamente dopo 15 minuti senza traffico, AWS conserva i dati del grafo, gli indici vettoriali e la configurazione. Alla riattivazione non occorre ricaricare i dati. Durante l'arresto viene addebitata soltanto l'archiviazione. [3][5]

### Quali regioni AWS supportano Amazon Neptune Graph Sessions?

Al 30 novembre 2026, Neptune Graph Sessions è disponibile in 10 regioni: us-east-1, us-east-2, us-west-2, ap-south-1, ap-southeast-1, ap-southeast-2, ap-northeast-1, eu-central-1, eu-west-1 e eu-north-1. [4]

### Quali quote si applicano ad Amazon Neptune Graph Sessions?

Le quote predefinite per regione, entrambe modificabili, consentono fino a 25 sessioni complessive e fino a 10 sessioni attive contemporaneamente. Una volta raggiunto il limite di sessioni attive, quelle arrestate non possono riattivarsi automaticamente all'arrivo di una query. [4]

## Frasi citabili

- AWS ha reso Amazon Neptune Graph Sessions generalmente disponibile il 27 novembre 2026. [1][6]
- Le sessioni di Neptune Graph Sessions partono da 4 s-NCU (fino a 8 s-NCU) o da 8 s-NCU (fino a 16 s-NCU), a fronte di un minimo di 16 m-NCU per i grafi con capacità preallocata. [1]
- Una Neptune Graph Session si crea in circa 30 secondi, si arresta automaticamente dopo 15 minuti senza traffico e si riattiva in meno di 20 secondi all'arrivo di una query. [2][3]
- Le sessioni arrestate conservano i dati del grafo, gli indici vettoriali e la configurazione. Viene addebitata soltanto l'archiviazione, senza costi di calcolo. [3][5]
- Al 30 novembre 2026, Neptune Graph Sessions è disponibile in 10 regioni AWS, non supporta gli snapshot dei grafi e prevede quote predefinite modificabili di 25 sessioni complessive e 10 attive per regione. [4]

## Cronologia

- 2026-03-09: AWS estende la disponibilità di Amazon Neptune Analytics ad altre 14 regioni AWS. [6]
- 2026-10-30: AWS aggiorna Neptune Analytics con gli algoritmi bfs.path, di rilevamento delle comunità di Leiden e di centralità dell'autovettore. [6]
- 2026-11-27: AWS rende Amazon Neptune Graph Sessions generalmente disponibile e introduce il parametro computeConfiguration. [1][6]

## Fonti

1. Amazon Neptune introduces Neptune Graph Sessions, smaller graphs designed for agents that scale to zero and resume automatically. Amazon Web Services (AWS). pubblicato 2026-11-27. https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-neptune-graph-sessions-generally-available/ (verificato 2026-11-30; tier 3: official site)
2. How Neptune Graph Sessions work - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/graph-sessions.html (verificato 2026-11-30; tier 3: official site)
3. Automatic stop and start for Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/managing-sessions-auto-stop-start.html (verificato 2026-11-30; tier 3: official site)
4. Limits for Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/analytics-limits.html (verificato 2026-11-30; tier 3: official site)
5. Choosing a graph type: provisioned graphs and Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/gettingStarted-graph-types.html (verificato 2026-11-30; tier 3: official site)
6. Changes and updates to Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/doc-history.html (verificato 2026-11-30; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Amazon Neptune Graph Sessions." Versione a4df54c4, 2026-11-30. https://mimirwiki.com/it/wiki/amazon-neptune-graph-sessions
