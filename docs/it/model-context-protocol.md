---
title: "Model Context Protocol"
subtitle: "Protocollo aperto che collega le applicazioni di intelligenza artificiale a strumenti e dati esterni"
canonical_url: https://mimirwiki.com/it/wiki/model-context-protocol
language: it
page_class: anchor
revision_sha256: 80c817598542befc56bff079397de6d48a4d5fb639a02ea02ec8c7216ffd1dbc
date_modified: 2026-11-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/it/wiki/model-context-protocol.md
  txt: https://mimirwiki.com/it/wiki/model-context-protocol.txt
  json: https://mimirwiki.com/it/wiki/model-context-protocol.json
  jsonld: https://mimirwiki.com/it/wiki/model-context-protocol.jsonld
translations:
  en: https://mimirwiki.com/wiki/model-context-protocol
  ko: https://mimirwiki.com/ko/wiki/model-context-protocol
  ja: https://mimirwiki.com/ja/wiki/model-context-protocol
  zh: https://mimirwiki.com/zh/wiki/model-context-protocol
  es: https://mimirwiki.com/es/wiki/model-context-protocol
  de: https://mimirwiki.com/de/wiki/model-context-protocol
  fr: https://mimirwiki.com/fr/wiki/model-context-protocol
  pt: https://mimirwiki.com/pt/wiki/model-context-protocol
  ru: https://mimirwiki.com/ru/wiki/model-context-protocol
  hi: https://mimirwiki.com/hi/wiki/model-context-protocol
  ar: https://mimirwiki.com/ar/wiki/model-context-protocol
---

# Model Context Protocol

> Il Model Context Protocol (MCP) è un protocollo aperto che consente alle applicazioni di IA di accedere a strumenti e fonti di dati esterni tramite un'interfaccia comune. Usa messaggi JSON-RPC 2.0 su stdio o Streamable HTTP. Anthropic lo ha pubblicato il 25 novembre 2024 e da dicembre 2025 il progetto è ospitato dalla Agentic AI Foundation della Linux Foundation. La versione corrente è la 2026-07-28.

Il Model Context Protocol (MCP) è un protocollo aperto che standardizza il modo in cui le applicazioni basate su modelli linguistici di grandi dimensioni si collegano a fonti di dati e strumenti esterni. I messaggi MCP seguono il formato JSON-RPC 2.0 e vengono scambiati tra host, client e server tramite due meccanismi di trasporto standard, stdio e Streamable HTTP. Anthropic ha pubblicato il protocollo come progetto open source il 25 novembre 2024 e lo ha conferito alla Agentic AI Foundation, costituita nell'ambito della Linux Foundation, come annunciato il 9 dicembre 2025. Al 21 novembre 2026, la versione corrente del protocollo è la 2026-07-28, la revisione che lo ha reso privo di stato.

**Noto anche come:** MCP

## Fatti chiave

- **Prima pubblicazione:** 25 novembre 2024, a opera di Anthropic [8]
- **Versione corrente del protocollo:** 2026-07-28 (al 2026-11-21) [2]
- **Formato dei messaggi:** JSON-RPC 2.0 [1]
- **Trasporti standard:** stdio e Streamable HTTP [4]
- **Fondazione ospitante:** Agentic AI Foundation (Linux Foundation), annunciata il 9 dicembre 2025 [9]

## Dati essenziali

- **Tipo:** Protocollo aperto per collegare applicazioni basate su LLM a fonti di dati e strumenti esterni [1]
- **Sviluppatore originario:** Anthropic [8]
- **Prima pubblicazione:** 2024-11-25 [8]
- **Versione corrente:** 2026-07-28 (al 2026-11-21) [2]
- **Formato delle versioni:** Stringa di data nel formato YYYY-MM-DD [2]
- **Formato dei messaggi:** JSON-RPC 2.0 con codifica UTF-8 [4]
- **Trasporti standard:** stdio, Streamable HTTP [4]
- **Funzionalità del server:** Risorse, prompt e strumenti [1]
- **Autorizzazione:** Facoltativa, basata su OAuth 2.1 per i trasporti su HTTP [5]
- **Entità giuridica:** Model Context Protocol a Series of LF Projects, LLC [6]
- **Licenza:** Apache License 2.0 per il codice e la specifica, CC BY 4.0 per il resto della documentazione [6]
- **SDK ufficiali:** TypeScript, Python, C#, Go, Rust, Ruby, Java, Swift, PHP, Kotlin (al 2026-11-21) [7]

## Che cos'è il Model Context Protocol

Il Model Context Protocol (MCP) è un protocollo aperto che collega le applicazioni basate su modelli linguistici di grandi dimensioni (LLM) a fonti di dati e strumenti esterni.[1] La specifica indica tre obiettivi: condividere informazioni di contesto con i modelli linguistici, mettere strumenti e funzionalità a disposizione dei sistemi di IA e sviluppare integrazioni e flussi di lavoro componibili.[1] La specifica cita come fonte di ispirazione il [Language Server Protocol](https://mimirwiki.com/it/wiki/language-server-protocol). Quel protocollo ha standardizzato il supporto ai linguaggi di programmazione negli strumenti di sviluppo. MCP applica lo stesso principio per integrare contesto e strumenti nelle applicazioni di IA.[1]

MCP distingue tre ruoli. L'host è l'applicazione basata su LLM che avvia le connessioni, il client è un connettore interno all'host e il server è un servizio che fornisce contesto e funzionalità.[1] I server possono offrire risorse (contesto e dati), prompt (messaggi e flussi di lavoro basati su modelli predefiniti) e strumenti (funzioni che un modello può eseguire). I client possono supportare la richiesta di informazioni all'utente (elicitation), che consente al server di chiedere ulteriori informazioni.[1]

[Anthropic](https://mimirwiki.com/it/wiki/anthropic) ha annunciato MCP come standard open source il 25 novembre 2024. Il rilascio includeva la specifica e i kit di sviluppo software (SDK), il supporto per i server MCP locali nelle applicazioni Claude Desktop e un repository open source di server MCP.[8] L'annuncio attribuiva la creazione del protocollo in Anthropic a David Soria Parra e Justin Spahr-Summers.[8]

## Formato dei messaggi e architettura del Model Context Protocol

Il Model Context Protocol usa [JSON-RPC](https://mimirwiki.com/it/wiki/json-rpc) 2.0 per tutti i messaggi, che devono avere codifica UTF-8.[1][4] I client inviano richieste e notifiche, mentre i server inviano risposte e notifiche. Nella revisione corrente, solo i client possono avviare richieste JSON-RPC e solo i server possono inviare risposte JSON-RPC.[4]

Dalla revisione 2026-07-28, MCP è privo di stato (stateless) a livello di protocollo. Lo scambio iniziale `initialize` delle revisioni precedenti è stato rimosso. Ogni richiesta contiene ora la versione del protocollo e le funzionalità del client in un campo `_meta`.[3] I server devono implementare il metodo `server/discover`, che restituisce le versioni del protocollo supportate, le funzionalità e l'identità del server. I client possono chiamarlo per primo, ma la chiamata è facoltativa.[2][3]

Quando al server servono informazioni dal client nel corso di una chiamata, restituisce un risultato contrassegnato da `input_required` che elenca le informazioni necessarie. Il client ripete quindi la richiesta originale allegando le risposte. La specifica chiama questo schema Multi Round-Trip Requests (MRTR), ossia richieste con più cicli di scambio. Lo schema sostituisce le richieste avviate dal server nelle revisioni precedenti.[3] Le notifiche di modifica che devono poter essere ricevute nel tempo, per esempio quando cambia l'elenco degli strumenti, vengono trasmesse su un flusso che il client apre con una richiesta `subscriptions/listen`.[3]

## Trasporti e autorizzazione nel Model Context Protocol

Il Model Context Protocol definisce due meccanismi di trasporto standard, stdio e Streamable HTTP. Con stdio, il client avvia il server come sottoprocesso e le due parti si scambiano sui flussi standard messaggi separati da caratteri di fine riga. Con Streamable HTTP, ogni messaggio viene inviato tramite una richiesta HTTP POST a un unico endpoint MCP. La risposta può consistere in un unico oggetto JSON o in un flusso Server-Sent Events (SSE) associato a quella richiesta.[4] La semantica del protocollo è identica per entrambi i trasporti. Sono ammessi trasporti personalizzati, purché preservino il formato dei messaggi JSON-RPC, gli schemi di scambio dei messaggi e il modello dei metadati per singola richiesta.[4]

Con Streamable HTTP, alcuni metadati vengono riportati anche nelle intestazioni HTTP, così che gli intermediari possano instradare le richieste senza analizzarne il corpo.[4] La versione del protocollo è indicata nell'intestazione `MCP-Protocol-Version`. La revisione 2026-07-28 richiede inoltre le intestazioni `Mcp-Method` e `Mcp-Name` nelle richieste POST.[2][3]

L'autorizzazione è facoltativa in MCP. Per i trasporti basati su HTTP, la specifica si basa su [OAuth](https://mimirwiki.com/it/wiki/oauth) 2.1. Un server MCP protetto agisce come server di risorse OAuth 2.1, mentre il client MCP agisce come client OAuth 2.1. I server devono pubblicare i metadati delle risorse protette OAuth 2.0 (OAuth 2.0 Protected Resource Metadata, RFC 9728) affinché i client possano individuare il server di autorizzazione.[5] Per le implementazioni che usano stdio, la specifica indica di leggere le credenziali dall'ambiente di esecuzione e di evitare questo flusso di autorizzazione.[5]

## Versioni del Model Context Protocol e revisione 2026-07-28

Le versioni del Model Context Protocol sono identificate da date nel formato `YYYY-MM-DD`. Ogni identificatore indica la data più recente in cui sono state introdotte modifiche incompatibili con le versioni precedenti. Gli aggiornamenti retrocompatibili lasciano invariato l'identificatore.[2] Al 21 novembre 2026, la versione corrente è la 2026-07-28.[2] La pagina dei rilasci del repository della specifica su GitHub elenca le revisioni 2024-11-05, 2025-03-26, 2025-06-18, 2025-11-25 e 2026-07-28.[10] Client e server possono supportare più versioni contemporaneamente. Un server che non supporta la versione richiesta restituisce un errore `UnsupportedProtocolVersionError` con l'elenco delle versioni che supporta.[2]

Nell'annuncio di rilascio, i manutentori descrivono la revisione 2026-07-28 come il passaggio da un protocollo bidirezionale con stato a un protocollo senza stato basato su richieste e risposte. In questo modo, qualsiasi istanza del server dietro un bilanciatore di carico può gestire qualsiasi richiesta.[11] Il registro delle modifiche elenca i seguenti cambiamenti principali.[3]

| Ambito | Modifica nella revisione 2026-07-28 |
| --- | --- |
| Sessioni | Rimozione delle sessioni a livello di protocollo e dell'intestazione `Mcp-Session-Id` |
| Negoziazione iniziale | Rimozione dello scambio iniziale `initialize`. La versione e le funzionalità vengono inviate con ogni richiesta |
| Individuazione delle funzionalità | Introduzione di `server/discover`, obbligatorio per i server |
| Dati richiesti dal server al client | Le Multi Round-Trip Requests sostituiscono le richieste avviate dal server |
| Notifiche | `subscriptions/listen` sostituisce l'endpoint HTTP GET e i metodi di sottoscrizione alle risorse |
| Attività | Trasferimento dal nucleo sperimentale all'estensione `io.modelcontextprotocol/tasks` |
| Funzionalità deprecate | Roots, Sampling, Logging, trasporto HTTP+SSE e registrazione dinamica dei client OAuth (OAuth Dynamic Client Registration) |

Le funzionalità deprecate restano nella specifica per almeno dodici mesi prima che possano essere rimosse. Una procedura eccezionale di rimozione accelerata prevede un termine minimo di novanta giorni.[2] L'11 novembre 2026 i manutentori principali hanno annunciato un ciclo di rilascio semestrale, con le nuove versioni della specifica generalmente previste per l'ultimo martedì di marzo e di settembre. Il prossimo rilascio è previsto per il 30 marzo 2027 e dovrebbe avere come identificatore di versione 2027-03-30.[12]

## Governance e licenze del Model Context Protocol

Il Model Context Protocol è ospitato dalla [Linux Foundation](https://mimirwiki.com/it/wiki/linux-foundation). Il 9 dicembre 2025 la Linux Foundation ha annunciato la costituzione della [Agentic AI Foundation](https://mimirwiki.com/it/wiki/agentic-ai-foundation) (AAIF), con tre progetti conferiti dai fondatori: MCP da Anthropic, goose da Block e AGENTS.md da OpenAI.[9] Al momento della costituzione, i membri di livello Platinum erano Amazon Web Services, Anthropic, Block, Bloomberg, [Cloudflare](https://mimirwiki.com/it/wiki/cloudflare), Google, Microsoft e OpenAI.[9] Il documento di governance del progetto indica come forma giuridica Model Context Protocol a Series of LF Projects, LLC.[6]

Le decisioni tecniche su MCP seguono una gerarchia di ruoli. I Contributor aprono segnalazioni (issue) e presentano richieste di integrazione delle modifiche (pull request). I Maintainer si occupano di componenti come gli SDK e dei gruppi di lavoro, i Core Maintainer guidano lo sviluppo della specifica e i Lead Maintainer hanno l'autorità decisionale finale.[6] L'appartenenza al progetto è a titolo individuale e non sono previsti posti riservati alle aziende. Al 21 novembre 2026, la pagina di governance indica David Soria Parra e Den Delimarsky come Lead Maintainer.[6] Le modifiche alla specifica sono presentate come proposte di miglioramento (Specification Enhancement Proposals, SEP).[6]

I contributi al codice e alla specifica sono distribuiti con licenza Apache License 2.0. Il resto della documentazione è pubblicato con licenza Creative Commons Attribuzione 4.0 Internazionale.[6]

## SDK, adozione e limiti del Model Context Protocol

Il progetto Model Context Protocol mantiene SDK ufficiali per dieci linguaggi di programmazione. Al 21 novembre 2026, la pagina degli SDK classifica TypeScript, Python, C#, Go, Rust e Ruby nel livello 1 (Tier 1), Java nel livello 2 e Swift, PHP e Kotlin nel livello 3. I livelli rispecchiano la completezza delle funzionalità, il supporto al protocollo e l'impegno nella manutenzione.[7] Ogni SDK adotta le nuove revisioni del protocollo secondo un proprio calendario. Il giorno in cui è stata pubblicata la revisione 2026-07-28, gli SDK per TypeScript, Python, Go e C# la supportavano.[7][11]

I dati pubblicati sull'adozione di MCP provengono dal progetto e dalla fondazione che lo ospita. Il 9 dicembre 2025 la Linux Foundation ha dichiarato che erano stati pubblicati più di 10.000 server MCP e che Claude, Cursor, Microsoft Copilot, Gemini, VS Code e ChatGPT avevano adottato il protocollo.[9] Il 28 luglio 2026 i manutentori hanno riferito che gli SDK di livello 1 registravano quasi mezzo miliardo di download al mese e che gli SDK per TypeScript e Python avevano superato ciascuno il miliardo di download complessivi.[11]

MCP è la specifica di un protocollo con garanzie limitate. La specifica afferma che il protocollo non può imporre il rispetto dei propri principi in materia di consenso e sicurezza. Chiede quindi agli host di ottenere il consenso esplicito dell'utente prima di invocare qualsiasi strumento e di considerare non attendibili le descrizioni degli strumenti, a meno che non provengano da un server fidato.[1] L'autorizzazione è facoltativa. Estensioni come Tasks e MCP Apps sono aggiunte da attivare esplicitamente e sono esterne al nucleo del protocollo.[1][5] L'assenza di stato riguarda il protocollo. Un server che deve conservare lo stato tra una chiamata e l'altra può fornire un riferimento esplicito (handle), che gli viene poi restituito come un normale argomento dello strumento.[3]

## Domande frequenti

### Qual è la versione corrente del Model Context Protocol?

Al 21 novembre 2026, la versione corrente del protocollo è la 2026-07-28. Le versioni sono identificate da date nel formato YYYY-MM-DD. L'identificatore cambia solo quando vengono introdotte modifiche incompatibili con le versioni precedenti. [2]

### Chi governa il Model Context Protocol?

Il progetto è ospitato dalla Linux Foundation con la denominazione Model Context Protocol a Series of LF Projects, LLC. Anthropic lo ha conferito alla Agentic AI Foundation, annunciata il 9 dicembre 2025. Le decisioni tecniche spettano ai singoli manutentori e i Lead Maintainer hanno l'autorità decisionale finale. [6][9]

### Quali formati di messaggio e meccanismi di trasporto usa il Model Context Protocol?

I messaggi MCP usano JSON-RPC 2.0 con codifica UTF-8. I due trasporti standard sono stdio, per un server avviato come sottoprocesso locale, e Streamable HTTP, in cui ogni messaggio viene inviato tramite una richiesta HTTP POST a un unico endpoint. [1][4]

### Il Model Context Protocol richiede OAuth?

No. In MCP l'autorizzazione è facoltativa. Se viene usata con i trasporti basati su HTTP, la specifica la basa su OAuth 2.1. Le implementazioni che usano stdio leggono le credenziali dall'ambiente di esecuzione. [5]

### Che cosa è cambiato nella revisione 2026-07-28 del Model Context Protocol?

La revisione ha rimosso lo scambio iniziale initialize e le sessioni a livello di protocollo, rendendo ogni richiesta autosufficiente. Ha introdotto il metodo server/discover e le Multi Round-Trip Requests e ha deprecato Roots, Sampling e Logging. [3]

### Per quali linguaggi sono disponibili SDK ufficiali del Model Context Protocol?

Al 21 novembre 2026, il progetto elenca SDK ufficiali per TypeScript, Python, C#, Go, Rust, Ruby, Java, Swift, PHP e Kotlin. I primi sei rientrano nel livello 1 (Tier 1). [7]

## Frasi citabili

- Il Model Context Protocol usa messaggi JSON-RPC 2.0. [1]
- Al 21 novembre 2026, la versione corrente del Model Context Protocol è la 2026-07-28. [2]
- Anthropic ha pubblicato il Model Context Protocol come progetto open source il 25 novembre 2024. [8]
- Il 9 dicembre 2025 la Linux Foundation ha annunciato che Anthropic aveva conferito il Model Context Protocol alla neocostituita Agentic AI Foundation. [9]
- Il Model Context Protocol definisce due meccanismi di trasporto standard, stdio e Streamable HTTP. [4]
- La revisione 2026-07-28 del Model Context Protocol ha rimosso lo scambio iniziale initialize e le sessioni a livello di protocollo, rendendo il protocollo privo di stato. [3]
- Nel Model Context Protocol l'autorizzazione è facoltativa e si basa su OAuth 2.1 per i trasporti su HTTP. [5]
- Secondo l'annuncio dei manutentori dell'11 novembre 2026, il prossimo rilascio della specifica del Model Context Protocol è previsto per il 30 marzo 2027. [12]

## Cronologia

- 2024-11-25: Anthropic pubblica il Model Context Protocol come progetto open source. [8]
- 2025-03-26: Viene pubblicata la revisione 2025-03-26, a partire dalla quale il trasporto HTTP+SSE è deprecato. [10][3]
- 2025-06-18: Viene pubblicata la revisione 2025-06-18. [10]
- 2025-11-25: Viene pubblicata la revisione 2025-11-25, con il supporto sperimentale per le attività (Tasks). [10][12]
- 2025-12-09: La Linux Foundation annuncia la Agentic AI Foundation, alla quale Anthropic conferisce il Model Context Protocol. [9]
- 2026-07-28: Viene pubblicata la revisione 2026-07-28, che rende il protocollo privo di stato. [11][3]
- 2026-11-11: I manutentori principali annunciano un ciclo di rilascio semestrale e indicano il 30 marzo 2027 come data prevista per il prossimo rilascio. [12]

## Fonti

1. Specification - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/2026-07-28 (verificato 2026-11-21; tier 3: official site)
2. Versioning - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/versioning (verificato 2026-11-21; tier 3: official site)
3. Key Changes - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/2026-07-28/changelog (verificato 2026-11-21; tier 3: official site)
4. Overview - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/2026-07-28/basic/transports (verificato 2026-11-21; tier 3: official site)
5. Authorization - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization (verificato 2026-11-21; tier 3: official site)
6. Governance and Stewardship - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/community/governance (verificato 2026-11-21; tier 3: official site)
7. SDKs - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/docs/sdk (verificato 2026-11-21; tier 3: official site)
8. Introducing the Model Context Protocol. Anthropic. pubblicato 2024-11-25. https://www.anthropic.com/news/model-context-protocol (verificato 2026-11-21; tier 3: official site)
9. Linux Foundation Announces the Formation of the Agentic AI Foundation (AAIF), Anchored by New Project Contributions Including Model Context Protocol (MCP), goose and AGENTS.md. The Linux Foundation. pubblicato 2025-12-09. https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation (verificato 2026-11-21; tier 3: official site)
10. Releases · modelcontextprotocol/modelcontextprotocol · GitHub. Model Context Protocol project (GitHub). https://github.com/modelcontextprotocol/modelcontextprotocol/releases (verificato 2026-11-21; tier 3: official site)
11. The 2026-07-28 Specification. Model Context Protocol Blog. pubblicato 2026-07-28. https://blog.modelcontextprotocol.io/posts/2026-07-28/ (verificato 2026-11-21; tier 3: official site)
12. A More Predictable Release Cycle for MCP. Model Context Protocol Blog. pubblicato 2026-11-11. https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/ (verificato 2026-11-21; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Model Context Protocol." Versione 80c81759, 2026-11-21. https://mimirwiki.com/it/wiki/model-context-protocol
