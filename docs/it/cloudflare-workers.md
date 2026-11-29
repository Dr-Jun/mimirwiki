---
title: "Cloudflare Workers"
subtitle: "Piattaforma di esecuzione serverless di Cloudflare che esegue JavaScript, TypeScript, Python, Rust e WebAssembly tramite isolate V8 e il runtime workerd"
canonical_url: https://mimirwiki.com/it/wiki/cloudflare-workers
language: it
page_class: entity
revision_sha256: 637c2994027e76da8281a0e00bfe3f728a5acebc19492f2dbe93a0a0b20072db
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/it/wiki/cloudflare-workers.md
  txt: https://mimirwiki.com/it/wiki/cloudflare-workers.txt
  json: https://mimirwiki.com/it/wiki/cloudflare-workers.json
  jsonld: https://mimirwiki.com/it/wiki/cloudflare-workers.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-workers
  ko: https://mimirwiki.com/ko/wiki/cloudflare-workers
  ja: https://mimirwiki.com/ja/wiki/cloudflare-workers
  zh: https://mimirwiki.com/zh/wiki/cloudflare-workers
  es: https://mimirwiki.com/es/wiki/cloudflare-workers
  de: https://mimirwiki.com/de/wiki/cloudflare-workers
  fr: https://mimirwiki.com/fr/wiki/cloudflare-workers
  pt: https://mimirwiki.com/pt/wiki/cloudflare-workers
  ru: https://mimirwiki.com/ru/wiki/cloudflare-workers
  hi: https://mimirwiki.com/hi/wiki/cloudflare-workers
  ar: https://mimirwiki.com/ar/wiki/cloudflare-workers
---

# Cloudflare Workers

> Cloudflare Workers è una piattaforma di calcolo serverless di Cloudflare che esegue JavaScript, TypeScript, Python, Rust e WebAssembly sulla rete globale, tramite isolate V8 e il runtime workerd. Annunciata nel 2017, offre API conformi agli standard web, compatibilità con Node.js e binding verso i servizi di storage. Al 2026-11-23, Cloudflare offre i piani Workers Free e Workers Paid, a partire da 5 dollari al mese.

Cloudflare Workers è una piattaforma di calcolo serverless gestita da Cloudflare, Inc. che esegue le applicazioni degli sviluppatori sulla rete globale di Cloudflare, utilizzando isolate V8 e il runtime open source workerd. Annunciata il 29 settembre 2017, la piattaforma esegue carichi di lavoro in JavaScript, TypeScript, Python, Rust e WebAssembly (Wasm), con API della piattaforma web e un sottoinsieme di API Node.js implementato nativamente. Cloudflare ha rilasciato workerd, il runtime server per JavaScript e WebAssembly alla base di Cloudflare Workers, con licenza Apache-2.0 il 27 settembre 2022. Al 2026-11-23, Cloudflare offre il piano Workers Free, limitato a 100.000 richieste al giorno, e il piano Workers Paid, a partire da 5 dollari USA al mese con modello d'uso Standard e senza costi di egress o di banda.

**Noto anche come:** Workers, CF Workers, workerd

## Fatti chiave

- **Sviluppatore:** Cloudflare, Inc. [2]
- **Modello di esecuzione:** Isolate V8 sulla rete globale di Cloudflare [6]
- **Runtime open source:** workerd (licenza Apache-2.0) [10]
- **Limite di Workers Free:** 100.000 richieste al giorno, 10 ms di tempo CPU per invocazione (al 2026-11-23) [4]
- **Prezzo di Workers Paid:** Minimo di 5 dollari USA al mese (10 milioni di richieste e 30 milioni di ms CPU inclusi) (al 2026-11-23) [4]

## Dati essenziali

- **Sviluppatore:** Cloudflare, Inc. (SEC CIK 0001477333) [2]
- **Annuncio iniziale:** 29 settembre 2017 [12]
- **Motore di esecuzione:** Motore JavaScript V8 (isolate) [6]
- **Runtime open source:** workerd (licenza Apache-2.0, beta annunciata il 27 settembre 2022) [11]
- **Linguaggi di prima classe:** JavaScript, TypeScript, Python, Rust (al 2026-11-23) [7]
- **Linguaggi WebAssembly:** Target WebAssembly (Wasm), inclusi C, C++, Kotlin e Go (al 2026-11-23) [7]
- **Compatibilità con Node.js:** Abilitata per impostazione predefinita per le date di compatibilità uguali o successive al 2026-08-04 (al 2026-11-23) [9]
- **Piano Workers Free:** 100.000 richieste al giorno; 10 ms di tempo CPU per invocazione (al 2026-11-23) [4]
- **Piano Workers Paid:** Minimo di 5 dollari USA al mese; 10 milioni di richieste e 30 milioni di ms CPU inclusi; nessun costo di egress (al 2026-11-23) [4]
- **Memoria per isolate:** 128 MB (heap JavaScript e allocazioni WebAssembly) (al 2026-11-23) [5]
- **Dimensione del Worker e avvio:** Bundle non compresso da 64 MiB; limite di tempo di avvio di 1 secondo (al 2026-11-23) [5]
- **Tempo CPU massimo (Paid):** 5 minuti per richiesta HTTP (30 secondi di default); 15 minuti per i Cron Trigger orari o con intervallo superiore (al 2026-11-23) [5]

## Architettura a isolate V8 e runtime workerd di Cloudflare Workers

Cloudflare Workers esegue le applicazioni utente sul motore JavaScript V8, distribuito sulla rete globale di server di [Cloudflare](https://mimirwiki.com/it/wiki/cloudflare).[6] Ogni server esegue istanze del runtime di Workers, e ogni istanza ospita centinaia o migliaia di isolate V8, ovvero contesti di esecuzione leggeri con sandbox di memoria separate.[6] Il runtime inizializza un unico processo host V8 per container ed esegue gli script utente all'interno di isolate contenuti in quel processo, mentre le architetture serverless basate su container avviano un processo runtime del linguaggio o una macchina virtuale separata per ogni funzione.[6] La documentazione di Cloudflare afferma che un isolate V8 si avvia circa cento volte più rapidamente e consuma all'avvio un ordine di grandezza di memoria in meno rispetto a un processo Node.js in un container o in una macchina virtuale.[6]

Le richieste instradate verso un sottodominio `*.workers.dev` o verso un dominio gestito da Cloudflare invocano il gestore `fetch(request, env, ctx)` esportato da un Worker, scritto con la sintassi ES modules, e restituiscono un oggetto `Response`.[6] Ogni istanza di Worker elabora le richieste, incluse quelle concorrenti in attesa di I/O asincrono, su un event loop a thread singolo.[6] Gli isolate possono essere terminati quando le risorse dell'host diventano insufficienti, quando un Worker raggiunge i limiti di risorse o quando il codice mostra comportamenti sospetti di evasione dalla sandbox.[6] Poiché non è garantito che due richieste raggiungano la stessa istanza di un Worker, Cloudflare sconsiglia di memorizzare stato mutabile nello scope globale.[6]

Il runtime server open source che alimenta Cloudflare Workers è `workerd` (pronunciato «worker-dee»), pubblicato su GitHub con licenza Apache-2.0.[10][11] Gli sviluppatori usano `workerd` per l'self-hosting di applicazioni compatibili con Workers, per ambienti locali di sviluppo e test, oppure per gestire un proxy HTTP programmabile di tipo forward o reverse.[10] Cloudflare documenta sei principi di progettazione di `workerd`:[10]

- Progettazione server-first, pensata specificamente per carichi di lavoro server, con esclusione degli ambienti CLI e GUI.[10]
- API integrate conformi agli standard e allineate alle specifiche della piattaforma web, come `fetch()`.[10]
- Nanoservizi che consentono a componenti distribuibili in modo indipendente di invocarsi a vicenda all'interno dello stesso thread e processo.[10]
- Deployment omogeneo su tutte le macchine del cluster, per semplificare il bilanciamento del carico.[10]
- Capability binding che collegano servizi e risorse esterne tramite riferimenti espliciti, per ridurre l'esposizione a server-side request forgery (SSRF).[10]
- Compatibilità retroattiva basata su date, in cui ogni identificatore di versione di `workerd` corrisponde alla massima data di compatibilità supportata, preservando il comportamento storico delle API per le date di compatibilità precedenti.[10]

`workerd` si compila con Bazel ed è testato su Linux e macOS (`x86-64` e `arm64`) e su Windows (`x86-64`).[10] La sua configurazione nativa usa il formato di testo Cap'n Proto, e `workerd serve wrangler.jsonc` carica anche le configurazioni di Wrangler raggruppate tramite `esbuild`.[10] Al 2026-11-25, il repository GitHub `cloudflare/workerd` contava 9,3 mila stelle, 846 fork e 14.147 commit.[10] Cloudflare avverte che `workerd` standalone non è adatto come unica sandbox indurita contro i bug di implementazione e richiede una macchina virtuale o una sandbox esterna per il codice non attendibile, mentre il servizio Cloudflare Workers ospitato applica ulteriori livelli di difesa in profondità.[10]

## API runtime di Cloudflare Workers, standard web e compatibilità con Node.js

Cloudflare Workers implementa le API della piattaforma web, così il codice applicativo può seguire gli standard JavaScript per il web su browser e runtime server.[8] Le API runtime integrate comprendono Fetch, Request, Response, Headers, Cache, Streams (`ReadableStream`, `WritableStream` e `TransformStream`), Web Crypto, WebSocket, socket TCP, Encoding, EventSource, MessageChannel, Performance e timer, Scheduler, HTMLRewriter, Remote procedure call (RPC), Context (`ctx`), Bindings (`env`) e gli event handler per gli eventi Fetch, Scheduled, Queue, Email, Alarm, Tail e Connect.[8]

La documentazione delle API runtime di Cloudflare afferma che Workers riutilizza le API della piattaforma web per garantire l'interoperabilità tra i runtime JavaScript di WinterCG.[8] Nel più ampio ecosistema degli standard, Ecma International Technical Committee 55, noto come WinterTC (Technical Committee on Web-interoperable Server Runtimes), standardizza un insieme minimo comune di API condiviso con il web per i runtime JavaScript lato server, collabora con WHATWG e W3C sulle specifiche delle API web e pubblica standard per API server interoperabili.[1]

Per eseguire pacchetti npm che dipendono da librerie Node.js, Cloudflare Workers fornisce un sottoinsieme delle API Node.js attraverso due meccanismi: implementazioni native integrate, destinate alla release Current di Node.js, e shim polyfill iniettati da Wrangler tramite `unenv`, i cui metodi non implementati non fanno nulla oppure generano errori.[9] Il comportamento del runtime è controllato dalla data di compatibilità e dai flag di compatibilità del Worker.[8][9] Per le date di compatibilità uguali o successive al 2026-08-04, Cloudflare Workers abilita per impostazione predefinita sia `nodejs_compat` sia `nodejs_compat_v2`; i progetti che vogliono disattivarle aggiungono `no_nodejs_compat` e `no_nodejs_compat_v2`.[9] Le date di compatibilità dal 2024-09-23 al 2026-08-03 attivano la compatibilità tramite il flag `nodejs_compat`, che abilita anche l'iniezione automatica dei polyfill `unenv`; un flag separato, `nodejs_als`, abilita solo `AsyncLocalStorage`.[9]

Al 2026-11-23, Cloudflare documenta la seguente copertura di compatibilità con il runtime Node.js:[9]

- Moduli supportati nativamente: `assert`, `AsyncLocalStorage`, `Buffer`, `crypto`, Debugger (tramite l'integrazione con Chrome DevTools), Diagnostics Channel, Errors, `EventEmitter`, `fs`, Globals, `http`, `https`, `net`, `path`, `process`, Punycode (deprecato), Query strings, `stream`, `StringDecoder`, `timers`, `url`, `util`, Web Crypto API, Web Streams API e `zlib`.[9]
- Moduli supportati parzialmente: Console, `dns`, Module, OS, Performance hooks, Test runner e `tls` (TLS/SSL).[9]
- Stub di sola importazione non funzionanti, abilitati con `nodejs_compat` in base alla data di compatibilità: `node:http2` (2025-09-01), `node:vm` (2025-10-01), `node:cluster`, `node:domain`, `node:trace_events` e `node:wasi` (2025-12-04), `node:_stream_wrap`, `node:dgram`, `node:inspector` e `node:sqlite` (2026-01-29), e `node:child_process`, `node:readline`, `node:repl`, `node:tty`, `node:v8` e `node:worker_threads` (2026-03-17).[9]

## Linguaggi, strumenti per sviluppatori e binding della piattaforma di Cloudflare Workers

Cloudflare Workers supporta più linguaggi di programmazione, strumenti di sviluppo locali, framework web e binding diretti verso i servizi della piattaforma Cloudflare.[3][7] Al 2026-11-23, la piattaforma elenca il supporto di prima classe per quattro linguaggi: JavaScript, TypeScript, Python (tramite Python Workers) e Rust (indicato come Beta nella navigazione della documentazione).[3][7] Grazie al supporto dei binari WebAssembly (Wasm), gli sviluppatori possono distribuire anche Worker scritti in linguaggi compilati in Wasm, tra cui C, C++, Kotlin e Go.[7]

Gli sviluppatori creano, testano e distribuiscono Worker con la CLI Wrangler, il plugin Cloudflare Vite, Miniflare, l'integrazione con Vitest e la CI/CD integrata tramite Workers Builds (con integrazioni GitHub e GitLab), oppure tramite pipeline esterne come GitHub Actions e GitLab CI/CD.[3] Cloudflare pubblica guide per framework web e API, tra cui React, Vue, SvelteKit, Next.js (con l'adattatore OpenNext), Astro, React Router, Remix 3, Nuxt, Angular, Hono, TanStack Start, Qwik, Solid, FastAPI e Flask.[3] Le risorse statiche del front-end possono essere servite direttamente tramite la [content delivery network](https://mimirwiki.com/it/wiki/content-delivery-network) di Cloudflare e memorizzate nella cache insieme alla logica del Worker, mentre Smart Placement ottimizza l'instradamento delle richieste di back-end verso archivi dati esterni.[3] Al 2026-11-23, la documentazione di Cloudflare Workers pubblica anche un indice [llms.txt](https://mimirwiki.com/it/wiki/llms-txt), `llms-full.txt`, viste [Markdown](https://mimirwiki.com/it/wiki/markdown) per ogni pagina e link ai server [Model Context Protocol](https://mimirwiki.com/it/wiki/model-context-protocol) di Cloudflare.[3]

Nel bilancio dell'esercizio fiscale 2025 depositato presso [SEC EDGAR](https://mimirwiki.com/it/wiki/sec-edgar), Cloudflare classifica Cloudflare Workers, Cloudflare Workers for Platforms (un ambiente di esecuzione gestito multi-tenant in cui i clienti di piattaforma eseguono codice degli utenti finali) e Cloudflare Pages tra le soluzioni per sviluppatori di Compute.[2] I Worker si collegano a servizi di storage, calcolo, AI e media tramite binding `env` espliciti:[2][3]

- Storage e database: Durable Objects (coordinamento stateful in tempo reale), D1 (database SQL serverless), Workers KV (archiviazione chiave-valore distribuita globalmente con letture in cache sull'edge), Queues (code di messaggi asincrone senza costi di egress), Hyperdrive (pooling delle connessioni, ottimizzazione dell'instradamento e cache delle query per database esterni) e R2 (object storage senza costi di egress).[2][3]
- Calcolo e AI: Workers AI (inferenza di machine learning su GPU serverless), Workflows (esecuzione durevole multi-step con ritentativi automatici), Vectorize (database vettoriale per embedding e ricerca semantica), Browser Run (istanze di browser serverless programmabili), Service binding (chiamate HTTP e RPC `WorkerEntrypoint` tra Worker), Dynamic Worker Loaders e il Dispatcher di Workers for Platforms.[2][3]
- Binding di media e operatività: Cache, Images, Stream, Media Transformations, Assets, Analytics Engine, Rate Limiting, Secrets, Secrets Store (Beta), certificati mTLS e variabili d'ambiente.[3]

## Piani e prezzi di Cloudflare Workers

Cloudflare Workers è offerto con il piano Workers Free, con il piano Workers Paid con un minimo mensile di account di 5 dollari USA e con account Workers Enterprise basati su contratto.[4] Gli account usano per impostazione predefinita Workers Free, che prevede quote giornaliere di utilizzo per Workers, Pages Functions, Workers KV e Hyperdrive.[4] Workers Paid usa il modello d'uso Standard, concede allocazioni mensili che coprono Workers, Pages Functions, Workers KV, Hyperdrive e Durable Objects, e non applica costi aggiuntivi per il trasferimento dati (egress) o per la banda.[4] Tutte le Pages Functions seguono le stesse regole di fatturazione dei Worker.[4] I modelli d'uso legacy (Workers Unbound e Workers Bundled) restano presenti in alcune configurazioni meno recenti, mentre Cloudflare ha migrato i Bundled Worker al prezzo Standard il 1° marzo 2024, con un limite automatico di CPU di 50 millisecondi.[4]

Al 2026-11-23, Cloudflare pubblica la seguente tariffazione del calcolo per Workers nei piani Free e Paid (Standard):[4]

| Metrica | Workers Free | Workers Paid (Standard) |
| --- | --- | --- |
| Abbonamento di base | 0 USD | 5 USD al mese come minimo |
| Richieste in ingresso | 100.000 al giorno | 10 milioni al mese incluse, poi 0,30 USD per ogni milione aggiuntivo |
| Durata (tempo reale) | Nessun addebito | Nessun addebito e nessun limite |
| Tempo CPU | 10 ms per invocazione | 30 milioni di ms CPU al mese inclusi, poi 0,02 USD per ogni milione aggiuntivo di ms CPU |
| Tempo CPU massimo per invocazione | 10 ms | 5 minuti HTTP (30 secondi di default); 15 minuti per i Cron Trigger orari o con intervallo superiore |
| Richieste di asset statici | Gratuite e illimitate | Gratuite e illimitate |

Cloudflare non addebita le subrequest in uscita avviate da un Worker.[4] Le connessioni WebSocket contano come una sola richiesta al momento dell'handshake iniziale di Upgrade, mentre i messaggi instradati non generano costi per messaggio.[4] Quando Workers Caching è attivo, i cache hit sono fatturati alla tariffa per richiesta (inclusi gli asset statici e le chiamate da Worker a Worker), e il tempo CPU viene fatturato solo quando il Worker viene eseguito su un cache miss o bypass.[4] I titolari dell'account possono configurare un limite di spesa per Workers che blocca le nuove invocazioni quando i costi di richieste e CPU oltre la quota superano una soglia scelta (esclusa la quota di abbonamento da 5 dollari), oppure configurare avvisi email non bloccanti.[4]

La pagina dei prezzi di Workers di Cloudflare elenca anche le quote e le tariffe di eccedenza per servizi per sviluppatori correlati al 2026-11-23:[4]

| Servizio e metrica | Workers Free | Workers Paid |
| --- | --- | --- |
| Eventi scritti in Workers Logs | 200.000 al giorno (conservazione di 3 giorni) | 20 milioni al mese inclusi, poi 0,60 USD per milione (conservazione di 7 giorni) |
| Eventi Workers Trace Events Logpush | Non disponibile | 10 milioni di richieste al mese incluse, poi 0,05 USD per milione |
| Chiavi KV di Workers lette | 100.000 al giorno | 10 milioni al mese incluse, poi 0,50 USD per milione |
| Chiavi KV di Workers scritte, eliminate o elencate | 1.000 al giorno ciascuna | 1 milione al mese incluso, poi 5,00 USD per milione ciascuna |
| Storage e namespace KV di Workers | 1 GB; 1.000 namespace | 1 GB (+0,50 USD/GB al mese); primi 1.000 namespace (+0,10 USD per namespace aggiuntivo al mese) |
| Query database di Hyperdrive | 100.000 al giorno | Illimitate |
| Operazioni standard di Queues (per blocco di messaggio da 64 KB) | 10.000 al giorno (conservazione di 24 ore; 10.000 code) | 1 milione al mese (+0,40 USD per milione; conservazione predefinita di 4 giorni, fino a 14 giorni; prime 10.000 code incluse, +0,10 USD per coda aggiuntiva al mese) |
| Step e storage di Workflows | 3.000 step al giorno; 1 GB-mese (richieste condivise con Workers) | 500.000 step al mese (+0,80 USD ogni 100.000); 1 GB-mese (+0,20 USD/GB-mese) |
| Righe lette in D1 | 5 milioni al giorno | 25 miliardi al mese incluse, poi 0,001 USD per milione |
| Righe scritte in D1 | 100.000 al giorno | 50 milioni al mese incluse, poi 1,00 USD per milione |
| Storage e database D1 | 5 GB totali; 10 database | 5 GB (+0,75 USD/GB al mese); 100.000 database (+0,10 USD per database aggiuntivo al mese) |

Cloudflare segnala che Workers Logs passerà alla tariffazione di Cloudflare Observability a partire dal 1° dicembre 2026, e che la fatturazione di step e storage di Workflows inizierà alla data annunciata nel changelog di fatturazione di Workflows.[4] Queues misura le operazioni su ogni singolo messaggio per blocco da 64 KB (1 KB definito come 1.000 byte, con circa 100 byte di metadati interni), quindi una consegna tipica consuma tre operazioni (scrittura, lettura ed eliminazione) senza costi di egress.[4]

## Limiti operativi e di risorse di Cloudflare Workers

Cloudflare Workers applica limiti di account, esecuzione, rete e deployment sia nel piano Workers Free sia in quello Workers Paid.[5] Al 2026-11-23, Cloudflare elenca i seguenti limiti principali di account e piattaforma:[5]

| Limite | Workers Free | Workers Paid |
| --- | --- | --- |
| Richieste giornaliere | 100.000 al giorno (si azzera alle 00:00 UTC) | Nessun limite |
| Tempo CPU per richiesta HTTP | 10 ms | 5 minuti (30 secondi di default) |
| Tempo CPU per Cron Trigger | 10 ms | 5 minuti (con intervallo inferiore a 1 ora); 15 minuti (con intervallo di 1 ora o superiore) |
| Memoria per isolate | 128 MB | 128 MB |
| Subrequest per invocazione | 50 (1.000 verso servizi interni) | 10.000 (configurabile fino a 10 milioni) |
| Connessioni in uscita simultanee in attesa di header | 6 | 6 |
| Variabili d'ambiente per Worker (secret e testo) | 64 (5 KB ciascuna) | 128 (5 KB ciascuna) |
| Dimensione del bundle del Worker (non compresso) | 64 MiB | 64 MiB |
| Tempo di avvio del Worker (scope globale) | 1 secondo | 1 secondo |
| Worker per account | 100 | 500 |
| Conservazione delle versioni | 30 giorni (vengono conservate le 100 più recenti) | 30 giorni (vengono conservate le 100 più recenti) |
| Cron Trigger per account | 5 | 1.000 |
| File di asset statici per versione del Worker | 20.000 (25 MiB per file) | 100.000 (25 MiB per file) |

Il tempo CPU conteggia solo l'esecuzione attiva dello script ed esclude il tempo di attesa dell'I/O di rete, come `fetch()`, le letture KV o le query di database.[5] Cloudflare riferisce che un Worker medio consuma circa 2,2 ms di tempo CPU per richiesta, mentre i carichi di lavoro più pesanti, che gestiscono autenticazione, server-side rendering o parsing di payload di grandi dimensioni, usano in genere 10-20 ms.[5] Superare il limite giornaliero di richieste del piano Workers Free genera l'Errore 1027 (con route configurabili come fail open, per aggirare il Worker, o fail closed, per restituire la pagina di errore).[5] Superare i limiti di CPU o memoria restituisce l'Errore 1102 (`exceededCpu` o `exceededMemory` nelle analytics e in Logpush), mentre superare il limite di 1 secondo per l'avvio nello scope globale rifiuta il deployment con il codice di errore 10021.[5]

Il limite di memoria di 128 MB copre sia l'heap JavaScript sia le allocazioni WebAssembly all'interno di un intero isolate, che può gestire più richieste concorrenti.[5] Quando un isolate supera i 128 MB, il runtime consente il completamento delle richieste in corso e instrada le nuove richieste verso un isolate nuovo, annullando le richieste in arrivo solo in condizioni di carico estremo.[5] I Worker attivati via HTTP non hanno un limite rigido di durata in tempo reale finché il client resta connesso, e `ctx.waitUntil()` può estendere l'esecuzione fino a 30 secondi dopo la fine della risposta o la disconnessione del client; Cron Trigger, Alarm di Durable Objects e consumer di Queues sono limitati a 15 minuti di durata in tempo reale.[5] Durante gli aggiornamenti ordinari del runtime, i processi sulla versione precedente hanno fino a 20 minuti per completare le risposte HTTP in streaming e le connessioni WebSocket esistenti.[5]

Ogni richiesta di primo livello (inclusi i Worker invocati tramite Service binding) consente fino a sei connessioni in uscita simultanee in attesa degli header della risposta tra `fetch()`, KV, Cache, R2, Queues, `connect()` TCP e WebSocket in uscita; le connessioni in eccesso vengono messe in coda finché non arrivano gli header.[5] I limiti di richiesta e risposta fissano gli URL a 16 KB e gli header totali di richiesta o risposta a 128 KB ciascuno, senza un limite imposto alla dimensione del body della risposta (soggetto ai limiti di cache CDN di 512 MB sui piani Free, Pro e Business e di 5 GB su Enterprise).[5] I limiti del body delle richieste in ingresso dipendono dal piano Cloudflare del dominio: 100 MB su Free e Pro, 200 MB su Business e fino a 5 GB in self-service su Enterprise (con risposta HTTP 413 se superati), mentre i body HTTP in uscita inviati da Durable Objects o Container hanno come default 100 MiB.[5] I limiti di routing consentono 1.000 route per zona (50 durante `wrangler dev --remote` o sessioni Quick Editor), 100 domini personalizzati per zona e 1.000 zone instradate per Worker.[5] Le piattaforme multi-tenant che necessitano di più di 500 Worker possono usare Workers for Platforms, che supporta un numero illimitato di Worker utente.[5]

## Storia e comunicazioni operative di Cloudflare Workers

Cloudflare Workers è stato introdotto il 29 settembre 2017 sul Cloudflare Blog durante la Birthday Week, come modo per eseguire i Service Worker JavaScript all'edge della rete di Cloudflare.[12] Un aggiornamento datato 13 marzo 2018 è stato successivamente aggiunto all'annuncio di lancio, registrando la disponibilità della piattaforma.[12] Cinque anni dopo il lancio iniziale, il 27 settembre 2022, Cloudflare ha annunciato la prima release beta di `workerd`, rilasciando come software open source il codice del runtime JavaScript e WebAssembly alla base di Cloudflare Workers, con licenza Apache-2.0.[11]

Il 1° marzo 2024, Cloudflare ha migrato gli account dalla tariffazione Bundled legacy al modello d'uso Standard.[4] A partire dalla data di compatibilità 2024-09-23, abilitare `nodejs_compat` ha fatto sì che Wrangler iniettasse automaticamente i polyfill `unenv`.[9] Gli stub di sola importazione per moduli Node.js come `node:http2`, `node:vm`, `node:sqlite`, `node:child_process` e `node:worker_threads` sono abilitati con `nodejs_compat` per date di compatibilità dal 2025-09-01 al 2026-03-17, mentre per date di compatibilità dal 2026-08-04 in poi Workers abilita per impostazione predefinita `nodejs_compat` e `nodejs_compat_v2`.[9] Cloudflare ha inoltre programmato l'adozione della tariffazione di Cloudflare Observability da parte di Workers Logs a partire dal 1° dicembre 2026.[4]

Nel bilancio dell'esercizio fiscale 2025 di [Cloudflare](https://mimirwiki.com/it/wiki/cloudflare) depositato presso [SEC EDGAR](https://mimirwiki.com/it/wiki/sec-edgar), la società afferma che l'uso delle sue soluzioni per sviluppatori da parte dei clienti, inclusi Cloudflare Workers, ha aperto per essa un nuovo mercato nello storage e nel calcolo, e ritiene di competere sempre più con i fornitori di cloud pubblico per i carichi di lavoro di storage e calcolo.[2] Nei fattori di rischio dello stesso documento, Cloudflare ha segnalato un incidente operativo nel giugno 2025, in cui l'infrastruttura di storage di terze parti utilizzata dal servizio Workers KV è andata in errore, causando un'interruzione del servizio durata diverse ore che ha colpito una parte dei servizi e dei clienti di Cloudflare.[2] Cloudflare ha dichiarato che l'interruzione di giugno 2025 non ha avuto un impatto materiale sulla propria attività, sui risultati operativi o sulla situazione finanziaria.[2]

## Domande frequenti

### Come esegue Cloudflare Workers il codice tramite isolate V8?

Cloudflare Workers esegue il motore JavaScript V8 all'interno di processi condivisi del sistema operativo e alloca per ogni applicazione utente un isolate V8 leggero con memoria isolata. Una singola istanza del runtime esegue centinaia o migliaia di isolate e passa dall'uno all'altro, pagando il costo di avvio del processo runtime una sola volta per container. La documentazione di Cloudflare riporta che gli isolate si avviano circa cento volte più rapidamente e consumano all'avvio un ordine di grandezza di memoria in meno rispetto a un processo Node.js in un container o in una macchina virtuale. [6]

### Che cos'è workerd e con quale licenza è distribuito?

workerd (pronunciato «worker-dee») è il runtime server open source per JavaScript e WebAssembly, basato sullo stesso codice che alimenta Cloudflare Workers, distribuito con licenza Apache-2.0. Cloudflare ha annunciato la sua prima release beta il 27 settembre 2022, per lo sviluppo locale, l'self-hosting di applicazioni Workers e il proxy HTTP programmabile. Cloudflare segnala che workerd standalone richiede una sandbox esterna, come una macchina virtuale, quando esegue codice non attendibile. [10][11]

### Quanto costa Cloudflare Workers?

Al 2026-11-23, Cloudflare offre il piano Workers Free senza costi, con 100.000 richieste al giorno e 10 millisecondi di tempo CPU per invocazione, oltre al piano Workers Paid con un minimo mensile di account di 5 dollari USA. Con il modello d'uso Standard, Workers Paid include 10 milioni di richieste e 30 milioni di millisecondi CPU al mese, addebita 0,30 USD per ogni milione di richieste aggiuntive e 0,02 USD per ogni milione di millisecondi CPU aggiuntivi, e non applica addebiti per durata o per banda in egress. Le richieste di asset statici e le subrequest avviate dal Worker sono gratuite. [4]

### Quali sono i principali limiti di risorse nei piani Free e Paid di Cloudflare Workers?

Al 2026-11-23, sia Workers Free sia Workers Paid applicano 128 MB di memoria per isolate, un bundle del Worker non compresso di 64 MiB, un limite di tempo di avvio di 1 secondo e 6 connessioni in uscita simultanee in attesa degli header della risposta. Workers Free limita il traffico giornaliero a 100.000 richieste, il tempo CPU HTTP a 10 ms, le subrequest a 50 per richiesta e il numero di account a 100 Worker e 5 Cron Trigger. Workers Paid rimuove il limite giornaliero di richieste e porta i limiti a 5 minuti di tempo CPU HTTP (30 secondi di default), 10.000 subrequest per richiesta (configurabili fino a 10 milioni), 500 Worker e 1.000 Cron Trigger. [5]

### Quali linguaggi di programmazione supporta Cloudflare Workers?

Al 2026-11-23, Cloudflare Workers offre supporto di prima classe per JavaScript, TypeScript, Python (tramite Python Workers) e Rust. Poiché il runtime esegue anche WebAssembly (Wasm), gli sviluppatori possono compilare altri linguaggi, tra cui C, C++, Kotlin e Go, per eseguirli su Workers. [7]

### Cloudflare Workers supporta le API di Node.js?

Sì. Al 2026-11-23, Cloudflare Workers implementa nativamente nel runtime un sottoinsieme delle API di Node.js, tra cui Buffer, crypto, fs, http, https, net, path, process, stream, timers, url, util, zlib e AsyncLocalStorage, integrato da polyfill `unenv` di Wrangler e da moduli stub di sola importazione. Per le date di compatibilità uguali o successive al 2026-08-04, sia `nodejs_compat` sia `nodejs_compat_v2` sono abilitati per impostazione predefinita senza flag aggiuntivi. [9]

## Frasi citabili

- Cloudflare ha annunciato Cloudflare Workers il 29 settembre 2017 sul Cloudflare Blog. [12]
- Cloudflare Workers esegue il codice utente all'interno di isolate V8 ospitati in processi runtime condivisi sulla rete globale di Cloudflare. [6]
- Cloudflare ha introdotto la prima release beta di workerd, il runtime JavaScript e WebAssembly alla base di Cloudflare Workers, con licenza Apache-2.0, il 27 settembre 2022. [10][11]
- Al 2026-11-23, Cloudflare Workers offre supporto di prima classe per JavaScript, TypeScript, Python e Rust, insieme ai target di compilazione WebAssembly (Wasm), inclusi C, C++, Kotlin e Go. [7]
- Per le date di compatibilità uguali o successive al 2026-08-04, Cloudflare Workers abilita per impostazione predefinita sia nodejs_compat sia nodejs_compat_v2. [9]
- Al 2026-11-23, il piano Workers Free consente 100.000 richieste al giorno e 10 millisecondi di tempo CPU per invocazione, mentre il piano Workers Paid ha un minimo mensile di 5 dollari USA e include 10 milioni di richieste e 30 milioni di millisecondi CPU al mese, senza addebiti per l'egress. [4]
- Al 2026-11-23, Cloudflare Workers applica un limite di memoria di 128 MB per isolate, un limite di dimensione del Worker non compresso di 64 MiB e un limite di tempo di avvio di 1 secondo, sia nei piani Free sia in quelli Paid. [5]
- Il bilancio SEC dell'esercizio fiscale 2025 di Cloudflare rivela che un guasto, nel giugno 2025, dell'infrastruttura di storage di terze parti utilizzata da Workers KV ha causato un'interruzione del servizio di diverse ore, senza un impatto finanziario rilevante. [2]

## Cronologia

- 2017-09-29: Cloudflare annuncia Cloudflare Workers sul Cloudflare Blog, introducendo i Service Worker JavaScript eseguiti all'edge della rete di Cloudflare. [12]
- 2018-03-13: Cloudflare aggiunge un aggiornamento all'articolo di lancio di Cloudflare Workers di settembre 2017, che registra la disponibilità del servizio. [12]
- 2022-09-27: Cloudflare annuncia la prima release beta di workerd, rendendo open source il runtime JavaScript e WebAssembly di Cloudflare Workers con licenza Apache-2.0. [11]
- 2024-03-01: Cloudflare migra gli account Workers Bundled legacy al modello d'uso Standard e applica un limite automatico di CPU di 50 millisecondi ai Bundled Worker migrati. [4]
- 2024-09-23: Cloudflare Workers inizia a iniettare automaticamente i polyfill unenv di Wrangler quando nodejs_compat è abilitato a partire da questa data di compatibilità. [9]
- 2025-06: Un guasto dell'infrastruttura di storage di terze parti utilizzata da Workers KV causa un'interruzione del servizio durata diverse ore, comunicata nel bilancio SEC dell'esercizio fiscale 2025 di Cloudflare. [2]
- 2026-08-04: Cloudflare Workers abilita per impostazione predefinita sia nodejs_compat sia nodejs_compat_v2 per i Worker configurati con questa data di compatibilità o successiva. [9]

## Fonti

1. WinterTC. Ecma International (WinterTC). https://wintertc.org/ (verificato 2026-11-23; tier 1: government or public registry)
2. cloud-20251231. U.S. Securities and Exchange Commission (EDGAR). https://www.sec.gov/Archives/edgar/data/1477333/000147733326000016/cloud-20251231.htm (verificato 2026-11-23; tier 1: government or public registry)
3. Overview · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/ (verificato 2026-11-23; tier 3: official site)
4. Pricing · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/platform/pricing/ (verificato 2026-11-23; tier 3: official site)
5. Limits · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/platform/limits/ (verificato 2026-11-23; tier 3: official site)
6. How Workers works · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/reference/how-workers-works/ (verificato 2026-11-23; tier 3: official site)
7. Languages · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/languages/ (verificato 2026-11-23; tier 3: official site)
8. Runtime APIs · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/runtime-apis/ (verificato 2026-11-23; tier 3: official site)
9. Node.js compatibility · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/runtime-apis/nodejs/ (verificato 2026-11-23; tier 3: official site)
10. GitHub - cloudflare/workerd: The JavaScript / Wasm runtime that powers Cloudflare Workers · GitHub. Cloudflare (GitHub). https://github.com/cloudflare/workerd (verificato 2026-11-23; tier 3: official site)
11. Introducing workerd: the Open Source Workers runtime | Cloudflare Blog. The Cloudflare Blog. pubblicato 2022-09-27. https://blog.cloudflare.com/workerd-open-source-workers-runtime/ (verificato 2026-11-23; tier 3: official site)
12. Introducing Cloudflare Workers: Run JavaScript Service Workers at the Edge | Cloudflare Blog. The Cloudflare Blog. pubblicato 2017-09-29. https://blog.cloudflare.com/introducing-cloudflare-workers/ (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Cloudflare Workers." Versione 637c2994, 2026-11-25. https://mimirwiki.com/it/wiki/cloudflare-workers
