---
title: "JSON-RPC"
subtitle: "Protocollo senza stato e indipendente dal trasporto per chiamate di procedura remota codificate in JSON"
canonical_url: https://mimirwiki.com/it/wiki/json-rpc
language: it
page_class: anchor
revision_sha256: 599e88eba85c7b9c96a826c5396a5f869873edec3d53f35c0b2e15d0251924b9
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/it/wiki/json-rpc.md
  txt: https://mimirwiki.com/it/wiki/json-rpc.txt
  json: https://mimirwiki.com/it/wiki/json-rpc.json
  jsonld: https://mimirwiki.com/it/wiki/json-rpc.jsonld
translations:
  en: https://mimirwiki.com/wiki/json-rpc
  ko: https://mimirwiki.com/ko/wiki/json-rpc
  ja: https://mimirwiki.com/ja/wiki/json-rpc
  zh: https://mimirwiki.com/zh/wiki/json-rpc
  es: https://mimirwiki.com/es/wiki/json-rpc
  de: https://mimirwiki.com/de/wiki/json-rpc
  fr: https://mimirwiki.com/fr/wiki/json-rpc
  pt: https://mimirwiki.com/pt/wiki/json-rpc
  ru: https://mimirwiki.com/ru/wiki/json-rpc
  hi: https://mimirwiki.com/hi/wiki/json-rpc
  ar: https://mimirwiki.com/ar/wiki/json-rpc
---

# JSON-RPC

> JSON-RPC è un protocollo leggero e senza stato per le chiamate di procedura remota (RPC) che codifica in JSON richieste, risposte, notifiche, errori e gruppi di chiamate. La versione 2.0, pubblicata dal JSON-RPC Working Group nel 2010 e aggiornata nel 2013, è indipendente dal trasporto e funziona su HTTP, tramite socket o all'interno di un singolo processo. MCP, LSP e i client Ethereum la usano per scambiare messaggi.

JSON-RPC è un protocollo leggero e senza stato per le chiamate di procedura remota (RPC), che codifica i messaggi in JavaScript Object Notation (JSON). Il JSON-RPC Working Group ha pubblicato la versione 2.0 il 26 marzo 2010, sulla base di una bozza del 24 maggio 2009, e ha aggiornato per l'ultima volta il testo della specifica il 4 gennaio 2013. Al 23 novembre 2026, JSON-RPC 2.0 è ancora la versione corrente. La specifica JSON-RPC definisce le strutture dati per richieste, risposte, notifiche, errori e gruppi di chiamate, insieme alle relative regole di elaborazione, lasciando alle implementazioni la scelta del livello di trasporto. JSON-RPC è il formato di base dei messaggi del Model Context Protocol (MCP), del Language Server Protocol (LSP), delle API dei client di esecuzione di Ethereum e dell'Open vSwitch Database Management Protocol (OVSDB).

**Noto anche come:** JSON-RPC 2.0, JSON-RPC 1.0, Chiamata di procedura remota in JSON

## Fatti chiave

- **Versione corrente:** 2.0 (pubblicata il 26 marzo 2010, aggiornata il 4 gennaio 2013) (al 2026-11-23) [1]
- **Prima versione:** 1.0 (2005) [2]
- **Autore:** JSON-RPC Working Group [1]
- **Formato dei dati:** JSON (RFC 4627) [1]
- **Trasporto:** Indipendente dal trasporto (all'interno di un processo, tramite socket, HTTP o altri canali di messaggistica) [1]

## Dati essenziali

- **Tipo:** Protocollo leggero e senza stato per le chiamate di procedura remota (RPC) [1]
- **Autore:** JSON-RPC Working Group [1]
- **Prima versione:** JSON-RPC 1.0 (2005) [2]
- **Versione corrente:** JSON-RPC 2.0 (pubblicata il 26 marzo 2010, aggiornata il 4 gennaio 2013) (al 2026-11-23) [1]
- **Formato dei dati:** JSON (quattro tipi primitivi e due tipi strutturati) [1]
- **Standard JSON:** RFC 8259 (dicembre 2017, sostituisce RFC 7159 e RFC 4627) (al 2026-11-23) [4]
- **Trasporto:** Indipendente dal trasporto (all'interno di un processo, tramite socket, HTTP o altri meccanismi di scambio di messaggi) [1]
- **Tipi di messaggio:** Richiesta, risposta, notifica, errore e gruppo di richieste (batch) [1]
- **Codici di errore riservati:** Da -32768 a -32000 (-32700 e da -32600 a -32603 predefiniti, da -32000 a -32099 per gli errori del server) [1]
- **Prefisso per le estensioni:** rpc. (riservato alle estensioni di sistema facoltative) [1]
- **Descrizione dell'interfaccia:** Specifica OpenRPC (versione 1.4.x, metodo di individuazione rpc.discover) (al 2026-11-23) [10]

## Che cos'è JSON-RPC

JSON-RPC è un protocollo leggero e senza stato per le chiamate di procedura remota (RPC) che codifica le chiamate ai metodi e le relative risposte come dati in formato JavaScript Object Notation (JSON).[1] La specifica JSON-RPC 2.0 definisce un insieme ristretto di strutture dati e di regole per elaborarle, mantenendo il protocollo indipendente da qualsiasi trasporto di rete specifico.[1] Al 23 novembre 2026, JSON-RPC 2.0 è ancora la specifica corrente mantenuta dal JSON-RPC Working Group. Risale al 26 marzo 2010, si basa su una bozza del 24 maggio 2009 e il testo è stato aggiornato per l'ultima volta il 4 gennaio 2013.[1]

JSON-RPC usa il sistema di tipi di JSON, che comprende quattro tipi primitivi (stringa, numero, booleano e null) e due tipi strutturati (oggetto e array).[1][4] Il testo di JSON-RPC 2.0 cita RFC 4627 come riferimento per JSON.[1] Nel dicembre 2017 l'Internet Engineering Task Force (IETF) ha pubblicato RFC 8259 in sostituzione di RFC 7159, che aveva già reso obsoleta RFC 4627, compresa la registrazione originaria del tipo di media `application/json`.[4] RFC 8259 allinea la grammatica di JSON a ECMA-404 e osserva che le implementazioni che producono esclusivamente oggetti o array JSON al livello più esterno sono interoperabili con tutti i parser conformi. È il caso di JSON-RPC, che usa singoli oggetti e array di richieste raggruppate.[1][4]

In JSON-RPC 2.0 il client è la parte che genera gli oggetti richiesta ed elabora gli oggetti risposta, mentre il server elabora gli oggetti richiesta e genera gli oggetti risposta.[1] Una stessa implementazione può svolgere entrambi i ruoli contemporaneamente con interlocutori diversi o con lo stesso interlocutore. La specifica demanda ai livelli superiori il coordinamento delle sessioni bidirezionali.[1] Nel confronto tra client e server, tutti i nomi dei membri distinguono tra maiuscole e minuscole. La specifica considera equivalenti i termini funzione, metodo e procedura.[1]

## Struttura dei messaggi JSON-RPC 2.0

JSON-RPC 2.0 definisce tre forme di messaggio fondamentali: l'oggetto richiesta, la notifica e l'oggetto risposta.[1] Ogni oggetto richiesta o risposta conforme include un membro `jsonrpc` il cui valore deve essere esattamente la stringa `"2.0"`.[1]

Un oggetto richiesta JSON-RPC 2.0 invoca un metodo remoto e contiene fino a quattro membri.[1]

- `jsonrpc`: stringa obbligatoria che specifica la versione del protocollo, sempre `"2.0"`.
- `method`: stringa obbligatoria che indica il nome della procedura da invocare. I nomi dei metodi che iniziano con `rpc.` (le lettere `rpc` seguite da un punto, U+002E) sono riservati ai metodi interni di RPC e alle estensioni di sistema facoltative.
- `params`: valore strutturato facoltativo che contiene gli argomenti della chiamata. Se presenti, i parametri sono passati per posizione, come array JSON nell'ordine atteso dal server, oppure per nome, come oggetto JSON i cui membri devono avere esattamente i nomi dei parametri attesi dal server, rispettando maiuscole e minuscole.
- `id`: identificatore facoltativo stabilito dal client. Se presente, deve essere una stringa, un numero o il valore `null`. L'uso di `null` come `id` di una richiesta è sconsigliato perché le risposte per cui l'`id` è sconosciuto usano `null` e JSON-RPC 1.0 usava un `id` pari a `null` per le notifiche. Anche i valori numerici di `id` dovrebbero essere privi di parte frazionaria, poiché i formati binari in virgola mobile non possono rappresentare esattamente molte frazioni decimali.

Una notifica JSON-RPC 2.0 è un oggetto richiesta privo del membro `id`.[1] L'omissione di `id` indica che il client non attende una risposta. Il server non deve restituire alcun oggetto risposta a una notifica, anche se questa fa parte di un gruppo di richieste.[1] In assenza di una risposta, le notifiche non possono essere confermate e il client non riceve segnalazioni per errori come parametri non validi o errori interni.[1]

Per ogni oggetto richiesta diverso da una notifica, un server JSON-RPC 2.0 deve rispondere con un singolo oggetto risposta JSON.[1] Un oggetto risposta include sempre `"jsonrpc": "2.0"` e un membro `id` il cui valore coincide con l'`id` dell'oggetto richiesta. Il valore è `null` se il server non ha potuto determinare l'`id` a causa di un errore di analisi sintattica o di una richiesta non valida.[1] Ogni oggetto risposta deve includere un membro `result` in caso di successo oppure un membro `error` in caso di errore. I due membri sono mutuamente esclusivi.[1]

## Oggetto errore e codici riservati in JSON-RPC 2.0

JSON-RPC 2.0 segnala gli errori nell'esecuzione dei metodi mediante un oggetto errore strutturato, inserito nel membro `error` dell'oggetto risposta.[1] L'oggetto errore contiene due membri obbligatori e uno facoltativo: `code` (un intero che identifica il tipo di errore), `message` (una breve descrizione sotto forma di stringa, preferibilmente limitata a una sola frase concisa) e `data` (un membro facoltativo che contiene un valore primitivo o strutturato definito dal server, con informazioni aggiuntive sull'errore).[1]

JSON-RPC 2.0 riserva l'intervallo di interi da -32768 a -32000, estremi inclusi, agli errori di protocollo predefiniti, con codici molto simili a quelli di errore di XML-RPC.[1] I codici non assegnati all'interno dell'intervallo restano riservati per usi futuri. Gli interi al di fuori di tale intervallo sono disponibili per gli errori definiti dalle applicazioni.[1]

| Codice | Messaggio | Significato |
| --- | --- | --- |
| -32700 | Errore di analisi sintattica | Il server ha ricevuto JSON non valido oppure si è verificato un errore durante l'analisi sintattica del testo JSON. |
| -32600 | Richiesta non valida | Il JSON inviato non è un oggetto richiesta valido. |
| -32601 | Metodo non trovato | Il metodo richiesto non esiste o non è disponibile. |
| -32602 | Parametri non validi | I parametri del metodo non sono validi. |
| -32603 | Errore interno | Si è verificato un errore interno di JSON-RPC. |
| Da -32000 a -32099 | Errore del server | Riservato agli errori del server definiti dall'implementazione. |

I protocolli che si basano su JSON-RPC adottano questo schema di gestione degli errori e mantengono intatto l'intervallo riservato.[7] La specifica 3.17 del Language Server Protocol (LSP) mantiene i cinque codici di errore fondamentali di JSON-RPC (-32700 e da -32600 a -32603), indica l'intervallo da -32099 a -32000 come riservato a JSON-RPC (conservando solo i codici preesistenti -32002 `ServerNotInitialized` e -32001 `UnknownErrorCode` per la retrocompatibilità) e definisce gli errori specifici del protocollo, come -32803 (`RequestFailed`) e -32802 (`ServerCancelled`), in un intervallo separato che inizia a -32899.[7]

## Elaborazione in batch e indipendenza dal trasporto in JSON-RPC

JSON-RPC 2.0 consente a un client di trasmettere più oggetti richiesta in un solo messaggio, inserendoli in un array JSON chiamato batch.[1] Dopo aver elaborato tutte le richieste del batch, il server restituisce un array JSON contenente un oggetto risposta per ogni oggetto richiesta che non sia una notifica.[1] Il server può eseguire le richieste del batch in parallelo, in qualsiasi ordine, e restituire gli oggetti risposta in qualsiasi ordine. Il client associa quindi le risposte alle richieste usando il membro `id` di ciascun oggetto.[1]

JSON-RPC 2.0 definisce regole specifiche per i casi particolari di errori e notifiche nei batch.[1] Se il contenuto del batch non è JSON valido o consiste in un array vuoto (`[]`), il server restituisce un singolo oggetto risposta con codice di errore -32700 (errore di analisi sintattica) o -32600 (richiesta non valida) e `"id": null`.[1] Se un array non vuoto contiene elementi non validi, il server restituisce un array di risposte contenente un oggetto errore di tipo richiesta non valida (-32600) per ciascun elemento non valido, insieme alle risposte per gli elementi validi.[1] Se tutti gli elementi di un batch sono notifiche, il server non deve restituire un array vuoto e dovrebbe astenersi del tutto dal rispondere.[1]

La specifica di base di JSON-RPC 2.0 lascia aperte le modalità di delimitazione dei messaggi e di integrazione con i singoli trasporti. Le stesse strutture JSON possono quindi essere usate all'interno di un processo, tramite socket, su HTTP o in altri ambienti di scambio di messaggi.[1] In una fase precedente dello sviluppo del protocollo, il 15 gennaio 2008, Jeffrey Damick e il JSON-RPC Working Group hanno pubblicato una bozza storica dell'estensione «JSON-RPC over HTTP» destinata a JSON-RPC 1.2.[3] La bozza indicava HTTP POST come metodo preferito e descriveva anche HTTP GET con parametri codificati in Base64 e poi per l'uso negli URL, osservando che client e proxy più datati potevano avere problemi con URI di oltre 255 byte. La bozza specificava `application/json-rpc` per le intestazioni `Content-Type` e `Accept`, ammettendo anche `application/json` o `application/jsonrequest`, e richiedeva `Content-Length`. Associava inoltre i codici di stato HTTP agli esiti: 200 per le richieste elaborate con successo, 204 per le notifiche, 400 per -32600, 404 per -32601 e 500 per -32700, -32602, -32603 e per gli errori del server (da -32099 a -32000).[3] I protocolli che adottano JSON-RPC definiscono le proprie convenzioni di trasporto. LSP delimita i messaggi JSON-RPC 2.0 in UTF-8 con intestazioni ASCII in stile HTTP, `Content-Length` e, facoltativamente, `Content-Type` (con valore predefinito `application/vscode-jsonrpc; charset=utf-8`), separate dal contenuto tramite `\r\n\r\n`. I nodi di esecuzione di Ethereum accettano comunemente richieste HTTP POST con `Content-Type: application/json`.[7][8]

## Storia delle versioni di JSON-RPC, dalla 1.0 alla 2.0

JSON-RPC 1.0 è stato pubblicato nel 2005 come protocollo peer-to-peer per le chiamate di procedura remota. Due interlocutori connessi potevano invocare reciprocamente i propri metodi tramite un flusso di byte, per il quale erano consigliati i socket TCP/IP, oppure tramite più richieste HTTP POST.[2] Un oggetto richiesta JSON-RPC 1.0 conteneva tre proprietà: `method`, `params` (esclusivamente un array posizionale) e `id` (di qualsiasi tipo JSON).[2] Le notifiche usavano un valore `id` pari a `null` e gli oggetti risposta contenevano sempre sia `result` sia `error`, impostando a `null` la proprietà inutilizzata.[2] La versione 1.0 includeva anche la proprietà `__jsonclass__`, che indicava la classe da usare per consentire agli interlocutori di istanziare oggetti di tipi diversi da quelli standard di JSON.[2]

JSON-RPC 2.0, pubblicato il 26 marzo 2010 sulla base di una bozza del 24 maggio 2009 e aggiornato il 4 gennaio 2013, ha semplificato il protocollo definendo un formato per lo scambio di messaggi senza stato tra client e server. Ha introdotto modifiche che rendono il formato dei messaggi incompatibile con la versione 1.0.[1] Le implementazioni possono distinguere le due versioni perché ogni oggetto richiesta o risposta JSON-RPC 2.0 contiene `"jsonrpc": "2.0"`, mentre gli oggetti della versione 1.0 omettono quel membro.[1]

| Caratteristica | JSON-RPC 1.0 (2005) | JSON-RPC 2.0 (2010, aggiornato nel 2013) |
| --- | --- | --- |
| Identificatore di versione | Omesso | Membro obbligatorio `"jsonrpc": "2.0"` |
| Parametri (`params`) | Solo array (parametri posizionali) | Array (parametri posizionali) o oggetto (parametri per nome), facoltativi |
| Formato delle notifiche | `"id": null` | Membro `id` omesso |
| Membri `result` ed `error` della risposta | Entrambi presenti, con il campo inutilizzato impostato a `null` | Mutuamente esclusivi, può esserne presente solo uno |
| Richieste in batch | Non definite | Array JSON di oggetti richiesta |
| Indicazione della classe (`__jsonclass__`) | Definita nella specifica | Omessa dalla specifica |
| Modello di comunicazione | Peer-to-peer tramite flusso di byte o HTTP | Ruoli client e server senza stato, indipendenti dal trasporto |

JSON-RPC 2.0 raccomanda di valutare il supporto per gli oggetti della versione 1.0 ove praticabile, anche senza le funzionalità peer-to-peer e di indicazione della classe della versione 1.0.[1] JSON-RPC 1.0 ha continuato a comparire nelle specifiche di rete dopo la pubblicazione della versione 2.0. Nel dicembre 2013 l'IETF ha pubblicato la RFC informativa 7047, che definisce l'Open vSwitch Database Management Protocol (OVSDB). Questo usa JSON-RPC 1.0 con codifica JSON come protocollo di comunicazione per configurare bridge di switch virtuali, porte, interfacce di tunnel, code e criteri di qualità del servizio.[5]

## Adozione di JSON-RPC e strumenti OpenRPC

JSON-RPC 2.0 funge da livello di messaggistica per diversi protocolli di rilievo nei settori dello sviluppo software, dell'intelligenza artificiale e delle blockchain.[6][7][8] Il [Model Context Protocol](https://mimirwiki.com/it/wiki/model-context-protocol) (MCP), la cui specifica più recente al 23 novembre 2026 è la versione 2026-07-28, usa messaggi JSON-RPC 2.0 per collegare applicazioni host per modelli linguistici di grandi dimensioni (LLM), client interni e server che rendono disponibili risorse, prompt, strumenti e flussi per richiedere informazioni tramite il client.[6] MCP si ispira al Language Server Protocol (LSP), mantenuto da Microsoft. Al 23 novembre 2026, la versione 3.17 della specifica risulta archiviata, la 3.18 è indicata come corrente e la 3.19 come futura. LSP trasporta messaggi JSON-RPC 2.0 tra editor di codice e server del linguaggio per operazioni come il completamento del codice, la diagnostica, la formattazione e la navigazione tra simboli.[6][7]

JSON-RPC 2.0 è anche l'interfaccia standard tramite cui le applicazioni accedono ai nodi di esecuzione di Ethereum.[8][9] Ogni client di esecuzione di Ethereum espone una API JSON-RPC uniforme, grazie alla quale le applicazioni possono interrogare lo stato della blockchain, recuperare blocchi storici e ricevute delle transazioni e inviare transazioni usando implementazioni di nodo intercambiabili.[8][9] La documentazione di Ethereum suddivide i metodi principali in tre categorie: propagazione (gossip, `eth_blockNumber`, `eth_sendRawTransaction`), stato (`eth_getBalance`, `eth_getStorageAt`, `eth_getTransactionCount`, `eth_getCode`, `eth_call`, `eth_estimateGas`) e storico (`eth_getBlockByNumber`, `eth_getTransactionReceipt`). Le quantità intere sono codificate come stringhe esadecimali compatte con prefisso `"0x"` (`"0x0"` per lo zero) e gli array di byte non formattati come stringhe esadecimali di lunghezza pari con prefisso `"0x"`.[8] La specifica di riferimento dell'API di esecuzione di Ethereum è mantenuta con licenza CC0-1.0 nel repository GitHub `ethereum/execution-apis`. La conformità dei client viene verificata con `speccheck` e con la suite di test `rpc-compat` del simulatore `hive`.[9] I client di consenso di Ethereum espongono una Beacon API separata. I client di consenso e di esecuzione si scambiano i messaggi interni al nodo tramite la Engine API.[8]

Per descrivere e convalidare le interfacce JSON-RPC 2.0 in una forma leggibile dalle macchine, la specifica OpenRPC (versione 1.4.x al 23 novembre 2026, licenza Apache-2.0) definisce un formato JSON di descrizione delle interfacce indipendente dal linguaggio di programmazione, destinato esclusivamente alle API JSON-RPC 2.0.[10] Un documento OpenRPC, denominato per convenzione `openrpc.json`, richiede i campi `openrpc`, `info` e `methods`, usa JSON Schema Draft 07 per definire parametri e risultati e supporta GitHub Flavored [Markdown](https://mimirwiki.com/it/wiki/markdown) nei campi descrittivi.[10] OpenRPC definisce anche un metodo di individuazione dei servizi denominato `rpc.discover`, che usa il prefisso di estensione `rpc.` riservato in JSON-RPC 2.0 per restituire lo schema OpenRPC di un'API in fase di esecuzione.[1][10] Progetti come `ethereum/execution-apis` definiscono i propri metodi JSON-RPC in file OpenRPC in formato YAML e li compilano in un documento `openrpc.json` convalidato.[9]

## Domande frequenti

### Che cos'è JSON-RPC?

JSON-RPC è un protocollo leggero e senza stato per le chiamate di procedura remota (RPC) che codifica in JSON richieste, risposte, notifiche e oggetti errore. Il JSON-RPC Working Group ha pubblicato la versione 2.0 il 26 marzo 2010 e l'ha aggiornata per l'ultima volta il 4 gennaio 2013. [1]

### In cosa differisce una notifica JSON-RPC 2.0 da una normale richiesta?

Una richiesta JSON-RPC 2.0 include un membro id che consente al server di associare l'oggetto risposta alla chiamata. Una notifica omette il membro id e il server non deve restituire alcuna risposta, anche se la notifica fa parte di un batch. [1]

### Quali sono i codici di errore riservati in JSON-RPC 2.0?

JSON-RPC 2.0 riserva i codici di errore interi da -32768 a -32000 agli errori di protocollo predefiniti. In particolare, -32700 indica un errore di analisi sintattica, -32600 una richiesta non valida, -32601 un metodo non trovato, -32602 parametri non validi e -32603 un errore interno. I codici da -32000 a -32099 sono riservati agli errori del server definiti dall'implementazione. [1]

### JSON-RPC 2.0 richiede HTTP come protocollo di trasporto?

No. JSON-RPC 2.0 è indipendente dal trasporto e definisce soltanto le strutture dati JSON e le relative regole di elaborazione. Le implementazioni possono usare HTTP, socket o altri canali di scambio di messaggi, oppure operare all'interno di un singolo processo. [1]

### Che cosa è cambiato tra JSON-RPC 1.0 e JSON-RPC 2.0?

JSON-RPC 2.0 ha introdotto il campo di versione obbligatorio "jsonrpc": "2.0", i parametri per nome tramite oggetti JSON, gli array per le richieste in batch e l'esclusione reciproca dei campi di risposta result ed error. Nelle notifiche, l'omissione di id ha sostituito "id": null. È stata inoltre rimossa la proprietà __jsonclass__ con cui la versione 1.0 indicava la classe. [1][2]

### Quali sono i principali protocolli e specifiche che usano JSON-RPC?

Il Model Context Protocol (MCP), il Language Server Protocol (LSP) e le API dei client di esecuzione di Ethereum usano JSON-RPC 2.0, mentre l'Open vSwitch Database Management Protocol (RFC 7047) usa JSON-RPC 1.0. OpenRPC definisce un formato standard leggibile dalle macchine per descrivere le interfacce delle API JSON-RPC 2.0. [5][6][7][8][10]

## Frasi citabili

- JSON-RPC 2.0 risale al 26 marzo 2010 e deriva da una bozza del 24 maggio 2009. L'ultimo aggiornamento documentato è del 4 gennaio 2013. [1]
- Ogni oggetto richiesta o risposta JSON-RPC 2.0 deve includere un membro "jsonrpc" contenente esattamente la stringa "2.0". [1]
- Un oggetto risposta JSON-RPC 2.0 deve includere uno solo dei due membri "result" ed "error". [1]
- JSON-RPC 2.0 riserva i codici di errore interi da -32768 a -32000 agli errori di protocollo predefiniti e destina quelli da -32000 a -32099 agli errori del server definiti dall'implementazione. [1]
- In JSON-RPC 2.0, i nomi dei metodi che iniziano con "rpc." sono riservati alle estensioni di sistema facoltative, come il metodo di individuazione dei servizi "rpc.discover" di OpenRPC. [1][10]
- Nel dicembre 2017 l'IETF ha pubblicato RFC 8259 per standardizzare il formato di interscambio dati JSON, sostituendo RFC 7159 e RFC 4627. [4]
- Il Model Context Protocol (versione 2026-07-28) e il Language Server Protocol (versione 3.17) usano entrambi JSON-RPC 2.0 come formato di base dei messaggi. [6][7]
- I client di esecuzione di Ethereum implementano un'API standard JSON-RPC 2.0, specificata in formato OpenRPC nel repository ethereum/execution-apis, distribuito con licenza CC0-1.0. [8][9]

## Cronologia

- 2005: JSON-RPC.ORG pubblica la specifica JSON-RPC 1.0 per le chiamate di procedura remota peer-to-peer su connessioni a flusso di byte e tramite HTTP. [2]
- 2008-01-15: Jeffrey Damick e il JSON-RPC Working Group redigono la bozza storica dell'estensione JSON-RPC over HTTP per la versione 1.2. [3]
- 2009-05-24: Il JSON-RPC Working Group elabora la bozza che servirà da base per JSON-RPC 2.0. [1]
- 2010-03-26: Il JSON-RPC Working Group pubblica la specifica JSON-RPC 2.0. [1]
- 2013-01-04: Il JSON-RPC Working Group pubblica l'ultimo aggiornamento documentato del testo della specifica JSON-RPC 2.0. [1]
- 2013-12: L'IETF pubblica la RFC informativa 7047, che definisce l'Open vSwitch Database Management Protocol (OVSDB) sulla base di JSON-RPC 1.0. [5]
- 2017-12: L'IETF pubblica RFC 8259, che sostituisce RFC 7159 e RFC 4627 come specifica JSON del percorso di standardizzazione (Standards Track). [4]
- 2026-07-28: Il progetto Model Context Protocol pubblica la versione 2026-07-28 della specifica, che usa messaggi JSON-RPC 2.0. [6]

## Fonti

1. JSON-RPC 2.0 Specification. JSON-RPC Working Group. pubblicato 2010-03-26. https://www.jsonrpc.org/specification (verificato 2026-11-23; tier 3: official site)
2. JSON-RPC 1.0 Specification (2005). JSON-RPC Working Group. pubblicato 2005. https://www.jsonrpc.org/specification_v1 (verificato 2026-11-23; tier 3: official site)
3. JSON-RPC over HTTP. JSON-RPC Working Group. pubblicato 2008-01-15. https://www.jsonrpc.org/historical/json-rpc-over-http.html (verificato 2026-11-23; tier 3: official site)
4. RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format. Internet Engineering Task Force (IETF). pubblicato 2017-12. https://www.rfc-editor.org/rfc/rfc8259.txt (verificato 2026-11-23; tier 1: government or public registry)
5. RFC 7047: The Open vSwitch Database Management Protocol. Internet Engineering Task Force (IETF). pubblicato 2013-12. https://www.rfc-editor.org/rfc/rfc7047.txt (verificato 2026-11-23; tier 1: government or public registry)
6. Specification - Model Context Protocol. Model Context Protocol project. pubblicato 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28 (verificato 2026-11-23; tier 3: official site)
7. Language Server Protocol Specification - 3.17. Microsoft (LSP). https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/ (verificato 2026-11-23; tier 3: official site)
8. JSON-RPC API | ethereum.org. ethereum.org. https://ethereum.org/developers/docs/apis/json-rpc/ (verificato 2026-11-23; tier 3: official site)
9. GitHub - ethereum/execution-apis: Collection of APIs provided by Ethereum execution layer clients · GitHub. Ethereum (GitHub). https://github.com/ethereum/execution-apis (verificato 2026-11-23; tier 3: official site)
10. OpenRPC Specification | spec. OpenRPC. https://spec.open-rpc.org/ (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "JSON-RPC." Versione 599e88eb, 2026-11-23. https://mimirwiki.com/it/wiki/json-rpc
