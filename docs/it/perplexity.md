---
title: "Perplexity"
subtitle: "Motore di risposta basato sull'intelligenza artificiale e piattaforma API multi-provider per sviluppatori, con le API Agent, Orchestrator, Search, Context, Monitor, Embeddings e Decisions"
canonical_url: https://mimirwiki.com/it/wiki/perplexity
language: it
page_class: entity
revision_sha256: 5edcaad105b601a546f8002d32384074120359aaf8cc67a779d1f892785c45e5
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/perplexity.md
  txt: https://mimirwiki.com/it/wiki/perplexity.txt
  json: https://mimirwiki.com/it/wiki/perplexity.json
  jsonld: https://mimirwiki.com/it/wiki/perplexity.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity
  ko: https://mimirwiki.com/ko/wiki/perplexity
  ja: https://mimirwiki.com/ja/wiki/perplexity
  zh: https://mimirwiki.com/zh/wiki/perplexity
  es: https://mimirwiki.com/es/wiki/perplexity
  de: https://mimirwiki.com/de/wiki/perplexity
  fr: https://mimirwiki.com/fr/wiki/perplexity
  pt: https://mimirwiki.com/pt/wiki/perplexity
  ru: https://mimirwiki.com/ru/wiki/perplexity
  hi: https://mimirwiki.com/hi/wiki/perplexity
  ar: https://mimirwiki.com/ar/wiki/perplexity
---

# Perplexity

> Perplexity gestisce un motore di risposte basato sull'IA con ricerca web e una piattaforma API per sviluppatori composta da sette servizi: l'API Agent (`POST https://api.perplexity.ai/v1/agent`), l'API Orchestrator, l'API Search ($5.00 ogni 1.000 richieste standard o $1.00 ogni 1.000 richieste Fast Search, con fino a 5 query per richiesta), l'API Context, l'API Monitor ($1.00 ogni 1.000 esecuzioni o URL recuperati), l'API Embeddings e l'API Decisions. Dopo la cessazione del supporto legacy per Sonar Chat Completions il 27 settembre 2026, Perplexity ha trasferito gli sviluppatori all'API Agent, compatibile con Open Responses, che offre accesso unificato ai modelli di OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI, NVIDIA e Sonar, con ricerca web, finanziaria e di persone integrata, sandbox per il codice e strumenti MCP.

Perplexity è una piattaforma di ricerca nel campo dell'intelligenza artificiale e motore di risposta che combina l'indicizzazione web in tempo reale con modelli linguistici di grandi dimensioni per fornire risposte basate su citazioni, ricerca agentica autonoma e API per sviluppatori. Dopo la cessazione del supporto legacy per Sonar Chat Completions, avvenuta il 27 settembre 2026, la piattaforma per sviluppatori di Perplexity (`docs.perplexity.ai`) è organizzata in sette servizi modulari: l'API Agent multi-provider, l'API Orchestrator, l'API Search, l'API Context, l'API Monitor, l'API Embeddings e l'API Decisions, insieme all'interfaccia a riga di comando `pplx` e ai server ufficiali del Model Context Protocol (MCP).

**Noto anche come:** Perplexity, Agent API, Orchestrator API, Search API, PerplexityBot, Motore di risposta

## Fatti chiave

- **Core API Platform Suite:** Agent API, Orchestrator API, Search API, Context API, Monitor API, Embeddings API, Decisions API [7]
- **Sonar Deprecation Milestone:** September 27, 2026 (Sonar Chat Completions support ended; synchronous calls reformulated to Agent API) [5]
- **Agent API Capabilities:** Open Responses standard, 5 effort tiers (fast to xhigh), multi-provider routing, sandboxes, Finance & People search [5]
- **Search & Monitor API Pricing:** Search API: $5.00/1K requests ($1.00/1K Fast Search, up to 5 queries/req); Monitor API: $1.00/1K runs or URLs [4]
- **Web Crawlers & IP Feeds:** PerplexityBot/1.0 (21 IPv4 prefixes) and Perplexity-User/1.0 (10 IPv4 prefixes); neither trains foundation models [1]

## Dati essenziali

- **Nome della piattaforma:** Perplexity (piattaforma API Perplexity e motore di risposta) [7]
- **Endpoint principale dell'Agent:** POST https://api.perplexity.ai/v1/agent [6]
- **Compatibilità dello standard API:** Standard Open Responses (API Agent); formati di richiesta OpenAI e Anthropic (API Orchestrator) [5]
- **Famiglie di modelli supportate:** Perplexity Sonar, OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI, NVIDIA [5]
- **Preset di impegno dell'Agent:** fast (predefinito), low, medium, high, xhigh [5]
- **Prezzi dell'API Search:** $5.00 / 1.000 richieste (ricerca web standard); $1.00 / 1.000 richieste (`search_type: "fast"`) [4]
- **Prezzi dell'API Monitor:** $0.001 per esecuzione di ricerca riuscita ($1/1K); $0.001 per URL di pagina conteggiato ($1/1K) [4]
- **Data di cessazione di Sonar legacy:** 27 settembre 2026 (supporto a Sonar Chat Completions terminato) [5]
- **Integrazioni CLI e MCP:** Perplexity CLI (pplx), server MCP dell'API Perplexity, server MCP di Perplexity Computer, Decider per Mac [7]
- **Crawler web ufficiali:** PerplexityBot/1.0 (perplexitybot.json) e Perplexity-User/1.0 (perplexity-user.json) [1]

## Architettura della piattaforma API Perplexity a sette pilastri

Entro la fine del 2026, Perplexity è passata da un singolo endpoint di chat potenziato dalla ricerca a una piattaforma per sviluppatori modulare con sette API (`docs.perplexity.ai`), affiancata dagli SDK ufficiali per Python e TypeScript (`perplexity` e `@perplexity-ai/perplexity_ai`), dall'interfaccia a riga di comando `pplx` (Perplexity CLI), dal server MCP dell'API Perplexity e dal server MCP di Perplexity Computer:[5][6][7]

1. **API Agent (`POST https://api.perplexity.ai/v1/agent`)**: Un'interfaccia agentica unificata, compatibile con Open Responses e multi-provider, che esegue un ciclo interno di ragionamento e uso di strumenti, restituendo un array tipizzato `output` che contiene elementi `search_results` strutturati ed elementi `message` con citazioni.[5][6] 2. **API Orchestrator**: Un gateway di instradamento multi-provider che consente agli sviluppatori di richiamare modelli di Anthropic, OpenAI, Google, xAI e modelli a pesi aperti con un'unica chiave API di Perplexity, nel formato di richiesta OpenAI o Anthropic. Supporta l'instradamento automatico dei modelli (`perplexity/auto`), il failover delle distribuzioni, la conservazione del ragionamento tra i turni e la cache dei prompt.[7] 3. **API Search (`POST /search`)**: Un'API di pura ricerca che restituisce risultati web classificati in formato JSON, con il testo estratto dalle pagine nello `snippet` di ciascun risultato, senza invocare un modello linguistico generativo e senza addebitare costi per token.[4][7] 4. **API Context**: Estrae da URL noti Markdown e HTML puliti, link in uscita, evidenziazioni pertinenti alla query e punteggi di freschezza e di criteri.[7] 5. **API Monitor**: Esegue monitor di ricerca pianificati o basati su eventi e monitor di URL di pagina per tracciare nel tempo le modifiche al web.[4][7] 6. **API Embeddings**: Genera rappresentazioni vettoriali, tra cui Standard Embeddings, Contextualized Embeddings e Contextualized Embeddings v2.[4][7] 7. **API Decisions**: Produce stime di probabilità calibrate per carichi di lavoro di previsione e di decisione (in abbinamento al client Decider per Mac).[4][7]

## Transizione da Sonar Chat Completions all'API Agent

Perplexity ha ufficialmente cessato il supporto al proprio endpoint legacy Sonar Chat Completions (`POST https://api.perplexity.ai/v1/sonar`) il 27 settembre 2026.[5] Per preservare la compatibilità con le implementazioni di produzione esistenti, le richieste Sonar sincrone e in streaming continuano a funzionare perché vengono riformulate automaticamente sul backend come richieste all'API Agent, modello per modello. Le richieste Sonar asincrone legacy, invece, non vengono più riformulate né supportate e devono migrare alla modalità background dell'API Agent.[5]

A differenza di Sonar Chat Completions, che accettava un array `messages` limitato ai modelli Sonar di Perplexity e restituiva un array `choices` non tipizzato, l'API Agent accetta un payload `input` ed è conforme alla specifica portabile Open Responses.[5] Con un'unica chiave API di Perplexity, gli sviluppatori possono scegliere modelli di otto famiglie: i modelli Sonar di Perplexity, OpenAI (ad esempio `openai/gpt-5.6-luna`), Anthropic, Google, xAI, Z.AI, Moonshot AI e NVIDIA, con catene di fallback dei modelli configurabili.[4][5]

L'API Agent include preset di `effort` ottimizzati per la ricerca (`fast`, `low`, `medium`, `high` e `xhigh`) e Profili versionati riutilizzabili che preconfigurano i limiti dei cicli, i budget di token e gli strumenti integrati:[5][7]

- **Ricerca come codice e fondazione su più fonti**: Ricerca web integrata, recupero di URL, ricerca finanziaria e ricerca di persone.[5]
- **Sandbox di esecuzione del codice**: Un sandbox containerizzato isolato che esegue il codice generato per calcolare risultati matematici esatti, analizzare dati e restituire file generati all'interno di un'unica richiesta API.[5][7]
- **MCP e funzioni personalizzate**: Supporto nativo per server esterni del Model Context Protocol (MCP), insieme alle funzioni personalizzate definite dal chiamante.[5]

## Meccanismi di prezzo e fatturazione per le API Search, Monitor e Agent

Perplexity applica un modello di fatturazione a consumo per tutte le API, senza abbonamento mensile obbligatorio.[6] Per le API Agent e Orchestrator, i costi dei token sono fatturati in modo trasparente alle tariffe pubblicate per ciascun modello, insieme a costi separati per invocazione o per tempo di container per gli strumenti (ad esempio, i sandbox di codice sono fatturati per ogni blocco iniziato di 20 minuti di esecuzione del container, più eventuali ricerche web dell'SDK eseguite all'interno del sandbox, mentre alcune invocazioni di strumenti integrati sono fatturate $1.00 ogni 1.000 invocazioni).[4][6]

Per i carichi di lavoro di recupero e monitoraggio, Perplexity fattura rigorosamente per unità di richiesta o di esecuzione, senza alcun addebito sui token:[4]

| Servizio API | Modalità / Unità | Prezzo per 1.000 unità | Costo per unità e regole di fatturazione |
| --- | --- | --- | --- |
| API Search | Ricerca web standard (`POST /search`) | $5.00 / 1K richieste | $0.005 per richiesta riuscita; una singola richiesta può raggruppare un array di fino a 5 query (fino a 20 risultati) come 1 unità di fatturazione |
| API Search | Fast Search (`search_type: "fast"`) | $1.00 / 1K richieste | $0.001 per richiesta riuscita (recupero a bassa latenza; fino a 5 query per richiesta, conteggiate come 1 unità di fatturazione) |
| API Monitor | Esecuzione di monitor di ricerca | $1.00 / 1K esecuzioni | $0.001 per esecuzione di ricerca riuscita, indipendentemente dal numero di ricerche o risultati all'interno dell'esecuzione |
| API Monitor | Recupero di monitor di pagina | $1.00 / 1K URL | $0.001 per URL recuperato conteggiato in un'esecuzione di pagina riuscita |

Sull'API Search, le richieste non valide, quelle limitate per frequenza (`429`) e gli errori upstream non vengono mai addebitati, mentre una risposta HTTP 200 valida viene fatturata come una unità anche se una query non produce alcun risultato.[4] Sull'API Monitor, le esecuzioni fallite o saltate non comportano alcun addebito.[4]

## Crawler di Perplexity (PerplexityBot e Perplexity-User) e regole WAF

Perplexity raccoglie e verifica le informazioni web attraverso due distinti user agent HTTP, nessuno dei quali viene utilizzato per raccogliere contenuti per l'addestramento di modelli di base di IA:[1]

1. **`PerplexityBot`**: Il crawler di indicizzazione automatica usato per far emergere e collegare i siti nei risultati di ricerca di Perplexity.[1] Rispetta le direttive di `robots.txt` (con modifiche recepite in circa 24 ore), invia la stringa user agent `Mozilla/5.0 (compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot)` e pubblica la propria allowlist ufficiale di IPv4 all'indirizzo `https://www.perplexity.ai/perplexitybot.json`.[1] Con l'aggiornamento del feed del `2026-11-18T16:30:18`, `perplexitybot.json` elenca 21 prefissi IPv4 `/32`, tra cui `107.20.236.150/32`, `18.210.92.235/32`, `18.97.1.228/32`, da `18.97.9.96/32` a `18.97.9.103/32`, `3.222.232.239/32`, `3.224.62.45/32` e da `3.41.218.160/32` a `3.41.218.167/32`.[2] 2. **`Perplexity-User`**: Il fetcher di azioni utente in tempo reale, attivato quando un utente pone a Perplexity una domanda che richiede di visitare una specifica pagina web per rispondere e citarla.[1] Poiché i recuperi sono avviati direttamente da richieste dell'utente, `Perplexity-User` generalmente ignora le regole di `robots.txt`, si identifica come `Mozilla/5.0 (compatible; Perplexity-User/1.0; +https://perplexity.ai/perplexity-user)` e pubblica la propria allowlist IPv4 all'indirizzo `https://www.perplexity.ai/perplexity-user.json` (che, con l'aggiornamento del `2026-10-28T16:48:51`, elenca 10 prefissi IPv4 `/32`: da `18.97.43.80/32` a `18.97.43.87/32`, `34.193.163.52/32` e `44.208.221.197/32`).[1][3]

Per i gestori di siti che utilizzano Web Application Firewall (WAF), come Cloudflare WAF o AWS WAF, Perplexity raccomanda di combinare la corrispondenza per sottostringa di `http.user_agent` con la verifica dell'IP di origine rispetto agli endpoint JSON in tempo reale (`perplexitybot.json` e `perplexity-user.json`) in una regola `Skip` o `Allow` ad alta priorità. Perplexity segnala inoltre che la Bot Fight Mode gratuita di Cloudflare non può essere aggirata tramite regole WAF personalizzate e potrebbe comunque sottoporre i bot di Perplexity a una verifica se lasciata attiva.[1]

## Domande frequenti

### Che fine ha fatto l'API Sonar Chat Completions di Perplexity?

Il supporto a Sonar Chat Completions è terminato il 27 settembre 2026 ed è stato sostituito dall'API Agent di Perplexity (POST https://api.perplexity.ai/v1/agent). Le richieste Sonar sincrone e in streaming esistenti continuano a funzionare perché Perplexity le riformula automaticamente sul backend come chiamate all'API Agent. Le richieste Sonar asincrone, invece, non sono più supportate e devono migrare alla modalità background dell'API Agent. [5]

### Come vengono prezzate e fatturate le API Search di Perplexity?

L'API Search restituisce in formato JSON risultati web classificati con estratti di testo, senza invocare un LLM e senza addebitare costi per token. La ricerca standard costa $5.00 ogni 1.000 richieste POST /search riuscite ($0.005 per richiesta), mentre Fast Search (`search_type: "fast"`) costa $1.00 ogni 1.000 richieste riuscite ($0.001 per richiesta). Una singola chiamata POST /search può includere un array di fino a cinque query ed essere comunque fatturata come una sola unità. Le richieste non valide, limitate per frequenza o fallite non vengono fatturate. [4]

### Qual è la differenza tra l'API Agent e l'API Orchestrator di Perplexity?

L'API Agent segue la specifica Open Responses ed esegue un ciclo agentico completo in più passaggi, con strumenti integrati (ricerca web, Finance Search, People Search, recupero di URL, sandbox per l'esecuzione del codice di 20 minuti e server MCP) e livelli di impegno preregolati (fast, low, medium, high, xhigh), restituendo una risposta con citazioni e risultati di ricerca tipizzati. L'API Orchestrator è un gateway di modelli multi-provider che consente agli sviluppatori di richiamare modelli di Anthropic, OpenAI, Google, xAI e modelli a pesi aperti nei formati di richiesta standard OpenAI o Anthropic, con instradamento perplexity/auto, failover delle distribuzioni e cache dei prompt. [7]

### Qual è la differenza tra PerplexityBot e Perplexity-User nel robots.txt?

PerplexityBot/1.0 è il crawler di ricerca automatico di Perplexity che indicizza i siti affinché compaiano nei risultati di ricerca; rispetta le regole di robots.txt (con aggiornamento entro 24 ore) e utilizza gli IP pubblicati su perplexity.ai/perplexitybot.json. Perplexity-User/1.0 recupera pagine specifiche su richiesta, quando un utente in tempo reale pone una domanda a Perplexity; poiché agisce su richiesta diretta dell'utente, generalmente ignora robots.txt e utilizza gli IP pubblicati su perplexity.ai/perplexity-user.json. Nessuno dei due crawler raccoglie dati per addestrare modelli di base di IA. [1]

## Frasi citabili

- Perplexity ha terminato il supporto a Sonar Chat Completions, versione legacy, il 27 settembre 2026, riformulando automaticamente le chiamate Sonar sincrone e in streaming in richieste all'API Agent e interrompendo le richieste Sonar asincrone a favore della modalità background. [5]
- La piattaforma API Perplexity comprende sette API principali: API Agent, API Orchestrator, API Search, API Context, API Monitor, API Embeddings e API Decisions, insieme alla CLI pplx e ai server MCP. [4][7]
- L'API Agent (POST https://api.perplexity.ai/v1/agent) segue lo standard Open Responses, offre cinque livelli di impegno (fast, low, medium, high, xhigh) e instrada verso modelli di Sonar, OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI e NVIDIA, con ricerca web, finanziaria e di persone integrata, sandbox di codice e integrazione MCP. [5][6]
- L'API Search di Perplexity addebita $5.00 ogni 1.000 richieste standard riuscite oppure $1.00 ogni 1.000 richieste Fast Search, senza commissioni sui token, e conta una richiesta contenente un array di fino a cinque query come una singola unità di fatturazione. [4]
- Perplexity gestisce due agenti web, PerplexityBot/1.0 (21 prefissi IPv4 /32 pubblicati al 18 novembre 2026) per l'indicizzazione della ricerca e Perplexity-User/1.0 (10 prefissi IPv4 /32 pubblicati al 28 ottobre 2026) per i recuperi avviati dagli utenti, e dichiara che nessuno dei due raccoglie contenuti per l'addestramento di modelli di base di IA. [1][2][3]

## Cronologia

- 2026-09-27: Perplexity termina il supporto ufficiale per la versione legacy di Sonar Chat Completions, passando gli sviluppatori all'API Agent basata su Open Responses. [5]
- 2026-10-28: Perplexity aggiorna il feed di allowlist IPv4 pubblicato per Perplexity-User (perplexity-user.json) con 10 prefissi /32. [3]
- 2026-11-18: Perplexity aggiorna il feed di allowlist IPv4 pubblicato per PerplexityBot (perplexitybot.json) con 21 prefissi /32. [2]

## Fonti

1. Perplexity Crawlers - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/resources/perplexity-crawlers (verificato 2026-11-23; tier 3: official site)
2. PerplexityBot Published IPv4 Prefixes (perplexitybot.json). Perplexity. pubblicato 2026-11-18. https://www.perplexity.ai/perplexitybot.json (verificato 2026-11-23; tier 3: official site)
3. Perplexity-User Published IPv4 Prefixes (perplexity-user.json). Perplexity. pubblicato 2026-10-28. https://www.perplexity.ai/perplexity-user.json (verificato 2026-11-23; tier 3: official site)
4. Pricing - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/getting-started/pricing (verificato 2026-11-23; tier 3: official site)
5. Migrate from Sonar to the Agent API - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/agent-api/migrate-from-sonar/overview (verificato 2026-11-23; tier 3: official site)
6. Agent API Quickstart - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/agent-api/quickstart (verificato 2026-11-23; tier 3: official site)
7. Perplexity API Documentation Index (llms.txt). Perplexity. https://docs.perplexity.ai/llms.txt (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Perplexity." Versione 5edcaad1, 2026-11-23. https://mimirwiki.com/it/wiki/perplexity
