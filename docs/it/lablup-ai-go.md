---
title: "Lablup AI:GO"
subtitle: "Applicazione desktop locale di Lablup che esegue modelli open-weight e agenti per file Cowork in sandbox direttamente sui personal computer, aggiornata alla versione 2.0 il 27 novembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/lablup-ai-go
language: it
page_class: entity
revision_sha256: a3c473856d740bbb95c68e3786704774426820b24382ac9f724e582e23123585
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/lablup-ai-go.md
  txt: https://mimirwiki.com/it/wiki/lablup-ai-go.txt
  json: https://mimirwiki.com/it/wiki/lablup-ai-go.json
  jsonld: https://mimirwiki.com/it/wiki/lablup-ai-go.jsonld
translations:
  en: https://mimirwiki.com/wiki/lablup-ai-go
  ko: https://mimirwiki.com/ko/wiki/lablup-ai-go
  ja: https://mimirwiki.com/ja/wiki/lablup-ai-go
  zh: https://mimirwiki.com/zh/wiki/lablup-ai-go
  es: https://mimirwiki.com/es/wiki/lablup-ai-go
  de: https://mimirwiki.com/de/wiki/lablup-ai-go
  fr: https://mimirwiki.com/fr/wiki/lablup-ai-go
  pt: https://mimirwiki.com/pt/wiki/lablup-ai-go
  ru: https://mimirwiki.com/ru/wiki/lablup-ai-go
  hi: https://mimirwiki.com/hi/wiki/lablup-ai-go
  ar: https://mimirwiki.com/ar/wiki/lablup-ai-go
---

# Lablup AI:GO

> Lablup AI:GO è un'applicazione desktop locale della società sudcoreana di infrastrutture AI Lablup che esegue modelli AI open-weight e agenti autonomi direttamente sui personal computer, senza server cloud. Rilasciata come AI:GO 2.0 il 27 novembre 2026, introduce Cowork, per le operazioni sui file limitate a una cartella e protette da una sandbox a livello di sistema operativo Microsoft Execution Containers (MXC), e i flussi di lavoro multi-agente Squad.

Lablup AI:GO (evoluzione di Backend.AI:GO, presentato per la prima volta al CES 2026) è un'applicazione desktop locale sviluppata dalla società sudcoreana di software per infrastrutture AI Lablup, che esegue modelli linguistici, di visione, di generazione di immagini e di riconoscimento vocale open-weight direttamente sui personal computer, senza fare affidamento su server cloud esterni. Lanciata come AI:GO 2.0 il 27 novembre 2026 come download gratuito, senza necessità di accesso, per singoli utenti e team, insieme ad AI:GO Enterprise per le organizzazioni, la versione introduce Cowork, un agente orientato all'azione che legge e modifica i file all'interno delle cartelle designate dall'utente, e Squad per i flussi di lavoro multi-agente di team. Per limitare i rischi dell'esecuzione locale, AI:GO 2.0 integra una sandbox a livello di sistema operativo basata su Microsoft Execution Containers (MXC) che blocca per impostazione predefinita l'accesso non autorizzato al file system e alla rete.

**Noto anche come:** AI:GO, AI:GO 2.0, Backend.AI:GO, 래블업 에이아이고

## Fatti chiave

- **Data di rilascio di AI:GO 2.0:** 27 novembre 2026 (successore di Backend.AI:GO, presentato al CES 2026) (al 2026-11-27) [1]
- **Supporto dei modelli locali:** Modelli linguistici, di visione, di generazione di immagini e di riconoscimento vocale open-weight (ad es. Gemma, Qwen, GPT-OSS) con quantizzazione (al 2026-11-27) [1]
- **Funzionalità di agente e spazio di lavoro:** Cowork (lettura e modifica di file limitate alle cartelle) e Squad (collaborazione multi-agente basata sui ruoli) (al 2026-11-27) [2]
- **Isolamento di sicurezza:** Sandbox Microsoft Execution Containers (MXC) a livello di sistema operativo che blocca l'accesso alle cartelle esterne e l'accesso non autorizzato alla rete (al 2026-11-27) [4]

## Dati essenziali

- **Sviluppatore:** Lablup Inc. (Corea del Sud) [1]
- **Categoria:** Applicazione desktop AI locale on-device e ambiente di esecuzione per agenti [1]
- **Rilascio principale:** AI:GO 2.0 (27 novembre 2026; in precedenza Backend.AI:GO al CES 2026) [1]
- **Funzionalità principali degli agenti:** Cowork (spazio di lavoro in cartelle designate) e Squad (flussi di lavoro multi-agente) [2]
- **Architettura della sandbox:** Sandbox a livello di sistema operativo Microsoft Execution Containers (MXC) [4]
- **Edizioni e prezzi:** Gratuita (senza accesso) per singoli utenti e team; AI:GO Enterprise per le organizzazioni [6]

## Come funzionano l'esecuzione locale e le operazioni Cowork in cartelle designate

AI:GO 2.0 esegue modelli AI open-weight direttamente sul personal computer dell'utente senza inviare file ad API cloud esterne. Supporta modelli quantizzati e benchmark di velocità hardware, così che gli utenti possano adattare le dimensioni dei modelli alla memoria del proprio PC.[1][3][5] Secondo la documentazione di Cowork di Lablup e i materiali di lancio, il lavoro degli agenti limitato alla cartella è isolato all'interno di una sandbox a livello di sistema operativo.[2][4]

| Capacità | Ambiente di esecuzione | Confine di sicurezza e autorizzazioni |
| --- | --- | --- |
| Modelli locali open-weight | Esegue offline Gemma, Qwen, GPT-OSS e modelli di visione, generazione di immagini e riconoscimento vocale sull'hardware del PC locale | Nessun account cloud o accesso richiesto; i dati restano sul dispositivo per i flussi di lavoro locali[1][5] |
| Cowork (agente per cartelle designate) | Legge e modifica i file all'interno di una cartella di lavoro collegata dall'utente per l'organizzazione in batch, il refactoring del codice e l'analisi | Protetto dalla sandbox Microsoft Execution Containers (MXC), che blocca l'accesso al di fuori dello spazio di lavoro e le chiamate di rete non autorizzate[2][4] |
| Squad (modalità multi-agente) | Coordina agenti locali specializzati per ruolo in attività complesse a più passaggi | Le azioni sensibili, come l'eliminazione o le transazioni esterne, richiedono un'approvazione esplicita dell'utente[3][4] |

## Dall'evoluzione da Backend.AI:GO (CES 2026) ad AI:GO 2.0

Lablup ha presentato per la prima volta il suo prodotto desktop on-device con il nome Backend.AI:GO al CES 2026, nel gennaio 2026, prima di formalizzare il nome del prodotto come AI:GO con il rilascio della versione 2.0 il 27 novembre 2026.[1][7] La versione 2.0 estende l'app dalla chat locale a singolo turno a un ambiente di agenti desktop orientato all'esecuzione, che combina chat testuale, generazione di immagini, trascrizione vocale, traduzione di documenti in tempo reale, automazione dello spazio di lavoro Cowork e collaborazione Squad.[3][5]

## Edizione gratuita e AI:GO Enterprise

Lablup distribuisce AI:GO 2.0 gratuitamente, senza accesso obbligatorio, tramite il sito web ufficiale, per singoli utenti e team.[1][6] Per le imprese e gli istituti di ricerca, Lablup offre un'edizione commerciale, AI:GO Enterprise, che supporta la distribuzione centralizzata delle politiche organizzative e il funzionamento in ambienti air-gapped (reti chiuse).[1][6]

## Benchmark non verificati e gestione dei connettori esterni a novembre 2026

Al 28 novembre 2026, i benchmark indipendenti delle prestazioni su più sistemi operativi, per specifiche configurazioni hardware e modelli, così come i flussi dettagliati di gestione dei dati quando sono attive le connessioni esterne opzionali, non sono stati verificati in modo indipendente.[1][2]

## Domande frequenti

### In quale ambiente Lablup AI:GO può eseguire modelli locali e attività Cowork limitate a cartelle?

AI:GO 2.0 esegue modelli open-weight in locale sui personal computer, senza server cloud. Quando un utente collega una specifica cartella di lavoro a Cowork, l'agente legge e modifica i file solo all'interno di quella cartella, sotto una sandbox a livello di sistema operativo Microsoft Execution Containers (MXC). [1][2][4]

### Come impedisce AI:GO 2.0 che gli agenti AI locali danneggino i file di sistema?

AI:GO 2.0 integra una sandbox a livello di sistema operativo basata su Microsoft Execution Containers (MXC), che blocca l'accesso al di fuori delle cartelle designate e limita per impostazione predefinita le connessioni di rete non autorizzate, richiedendo al contempo l'approvazione dell'utente per le azioni sensibili. [4]

### Lablup AI:GO 2.0 è gratuito?

Sì. Singoli utenti e team possono scaricare e usare AI:GO 2.0 gratuitamente, senza effettuare l'accesso, mentre le organizzazioni che necessitano di gestione delle politiche e di distribuzione air-gapped possono usare l'edizione commerciale AI:GO Enterprise. [1][6]

### Qual è il rapporto tra AI:GO 2.0 e Backend.AI:GO?

AI:GO 2.0 (rilasciato il 27 novembre 2026) è il successore formale di Backend.AI:GO, che Lablup ha presentato per la prima volta come soluzione AI on-device al CES 2026. [1][7]

## Frasi citabili

- Il 27 novembre 2026 Lablup ha rilasciato ufficialmente AI:GO 2.0, successore di Backend.AI:GO presentato al CES 2026. [1][7]
- AI:GO 2.0 esegue localmente sui personal computer modelli linguistici, di visione, di generazione di immagini e di riconoscimento vocale open-weight, senza server cloud né accesso obbligatorio. [1][5]
- AI:GO 2.0 introduce Cowork per le operazioni sui file nelle cartelle designate e Squad per i flussi di lavoro multi-agente, isolati da una sandbox a livello di sistema operativo Microsoft Execution Containers (MXC). [2][3][4]
- Accanto all'edizione gratuita, Lablup offre AI:GO Enterprise per la distribuzione delle politiche organizzative e per le implementazioni in reti chiuse. [1][6]

## Cronologia

- 2026-01: Lablup presenta la sua soluzione AI desktop on-device Backend.AI:GO al CES 2026. [7]
- 2026-11-27: Lablup lancia AI:GO 2.0 con gli agenti per spazi di lavoro Cowork, la modalità multi-agente Squad e la sandbox MXC. [1][3][4]

## Fonti

1. Lablup Launches AI:GO 2.0, a Local AI Agent Free from Cloud Costs and Security Concerns. Lablup. pubblicato 2026-11-27. https://www.lablup.com/press/2026-11-lablup-launches-ai-go-v2 (verificato 2026-11-28; tier 3: official site)
2. Cowork Overview - AI:GO Manual. Lablup (Backend.AI:GO Documentation). https://go.backend.ai/en/manual/cowork/overview/ (verificato 2026-11-28; tier 3: official site)
3. Lablup Launches Local AI App 'AI:GO 2.0' Running Agents on Personal PCs. ETNews. pubblicato 2026-11-27. https://www.etnews.com/20261127000331 (verificato 2026-11-28; tier 2: academic or news)
4. Running AI on Personal PCs Without the Cloud: Lablup Releases 'AI:GO 2.0'. ZDNet Korea. pubblicato 2026-11-27. https://zdnet.co.kr/view/?no=20261127153208 (verificato 2026-11-28; tier 2: academic or news)
5. Lablup Launches 'AI:GO 2.0' Running AI Agents on Personal PCs Without Cloud Dependency. AI Times Korea. pubblicato 2026-11-27. https://www.aitimes.kr/news/articleView.html?idxno=42914 (verificato 2026-11-28; tier 2: academic or news)
6. Lablup Launches Cloud-Free Local AI Desktop App AI:GO 2.0. HelloT. pubblicato 2026-11-27. https://www.hellot.net/news/article.html?no=116716 (verificato 2026-11-28; tier 2: academic or news)
7. Lablup Unveils On-Device Product 'Backend.AI:GO' at CES 2026. Maeil Business Newspaper (MK). pubblicato 2026-01. https://www.mk.co.kr/news/business/11923297 (verificato 2026-11-28; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Lablup AI:GO." Versione a3c47385, 2026-11-28. https://mimirwiki.com/it/wiki/lablup-ai-go
