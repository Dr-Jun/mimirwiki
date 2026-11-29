---
title: "Rete di distribuzione dei contenuti (CDN)"
subtitle: "Rete geograficamente distribuita di server di cache che eroga contenuti web da posizioni vicine agli utenti finali"
canonical_url: https://mimirwiki.com/it/wiki/content-delivery-network
language: it
page_class: concept
revision_sha256: 275268c21813249f9549e16a8c43724e23fffe1754cb719c5904eb66ebacfd7f
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/content-delivery-network.md
  txt: https://mimirwiki.com/it/wiki/content-delivery-network.txt
  json: https://mimirwiki.com/it/wiki/content-delivery-network.json
  jsonld: https://mimirwiki.com/it/wiki/content-delivery-network.jsonld
translations:
  en: https://mimirwiki.com/wiki/content-delivery-network
  ko: https://mimirwiki.com/ko/wiki/content-delivery-network
  ja: https://mimirwiki.com/ja/wiki/content-delivery-network
  zh: https://mimirwiki.com/zh/wiki/content-delivery-network
  es: https://mimirwiki.com/es/wiki/content-delivery-network
  de: https://mimirwiki.com/de/wiki/content-delivery-network
  fr: https://mimirwiki.com/fr/wiki/content-delivery-network
  pt: https://mimirwiki.com/pt/wiki/content-delivery-network
  ru: https://mimirwiki.com/ru/wiki/content-delivery-network
  hi: https://mimirwiki.com/hi/wiki/content-delivery-network
  ar: https://mimirwiki.com/ar/wiki/content-delivery-network
---

# Rete di distribuzione dei contenuti (CDN)

> Una content delivery network (CDN) è un gruppo distribuito di server che memorizza copie di contenuti web in posizioni vicine agli utenti finali. Operando come cache HTTP condivisa e gestita tra client e server di origine, una CDN riduce la latenza, diminuisce il carico sui server di origine e migliora la disponibilità. I documenti IETF correlati riguardano la cache HTTP, le intestazioni di cache mirate, la distribuzione di servizi tramite anycast e l'interconnessione tra CDN.

Una content delivery network (CDN), in italiano rete di distribuzione dei contenuti, è un sistema geograficamente distribuito di server che memorizza copie di oggetti web e soddisfa le richieste dei client da posizioni vicine agli utenti finali. Operando come cache HTTP condivisa e gestita tra i client e i server di origine, una CDN riduce la latenza delle risposte, diminuisce il carico sui server di origine e migliora l'affidabilità della distribuzione in presenza di traffico elevato. I documenti correlati dell'Internet Engineering Task Force (IETF) riguardano la cache HTTP (RFC 9111), il controllo mirato della cache per le CDN (RFC 9213), la distribuzione di servizi tramite anycast (RFC 4786) e l'interconnessione tra CDN (RFC 6707 e RFC 7336). Le implementazioni commerciali distribuiscono sia risorse statiche sia contenuti web dinamici attraverso punti di presenza (PoP) in tutto il mondo, introducendo però compromessi operativi in termini di freschezza della cache, esposizione alla sicurezza e dipendenza da disponibilità di terze parti.

**Noto anche come:** CDN, Content Distribution Network, Rete di distribuzione dei contenuti (CDN)

## Fatti chiave

- **Classificazione della cache:** Cache HTTP condivisa e gestita [7]
- **Standard per la cache HTTP:** RFC 9111 (STD 98, giugno 2022) [1]
- **Intestazione di cache mirata:** CDN-Cache-Control (RFC 9213, giugno 2022) [2]
- **Pratica di routing anycast:** RFC 4786 (BCP 126, dicembre 2006), IPv4 e IPv6 tramite IGP o BGP [5]
- **Quadro di interconnessione:** CDNI Problem Statement (RFC 6707) e Framework (RFC 7336) [4]

## Dati essenziali

- **Categoria:** Infrastruttura di rete distribuita e cache HTTP condivisa gestita [7]
- **Nodi periferici:** Data center geograficamente dispersi, detti edge location o punti di presenza (PoP) [8]
- **Fonti di origine:** Server HTTP autorevoli, web server o bucket di object storage [8]
- **Specifica della cache HTTP:** IETF RFC 9111 (STD 98, giugno 2022), che sostituisce la RFC 7234 [1]
- **Controllo mirato della cache:** Intestazione di risposta CDN-Cache-Control (IETF RFC 9213, giugno 2022) [2]
- **Direttive mirate obbligatorie:** max-age, must-revalidate, no-store, no-cache, private [2]
- **Documento sulla pratica anycast:** IETF RFC 4786 (BCP 126, dicembre 2006) su IPv4 e IPv6 [5]
- **Problem statement CDNI:** IETF RFC 6707 (Informational, settembre 2012) [3]
- **Framework CDNI:** IETF RFC 7336 (Informational, agosto 2014), che sostituisce la RFC 3466 [4]
- **Risorse principali erogate:** Risorse statiche (HTML, CSS, JavaScript, immagini, media) e contenuti web dinamici [8]
- **Scadenza predefinita della cache in CloudFront:** 24 ore (minimo 0 secondi, nessun massimo fisso) (al 2026-11-23) [8]
- **Salvaguardia lato client:** Subresource Integrity (SRI) per le CDN di risorse statiche di terze parti [6]

## Architettura delle content delivery network e punti di presenza

Una content delivery network (CDN) opera come gruppo geograficamente disperso di server di cache che memorizza copie duplicate di dati web e soddisfa le richieste dei client da posizioni vicine agli utenti finali.[6][8] I server di origine conservano la versione definitiva degli oggetti web, come pagine HTML, fogli di stile (CSS), file JavaScript, immagini e file multimediali, e possono essere web server, server HTTP personalizzati o servizi di object storage come i bucket Amazon S3.[6][8] Le edge location, dette anche punti di presenza (PoP), sono insiemi di server situati in data center dispersi, dove una CDN memorizza copie di tali oggetti vicino agli utenti.[8]

Quando un client richiede un oggetto erogato tramite una CDN, la rete instrada la richiesta verso una edge location che garantisce bassa latenza.[8] Se nella edge location è già presente una copia utilizzabile, il server la restituisce direttamente senza inoltrare la richiesta al server di origine.[7][8] Se l'oggetto non è presente, il server periferico recupera la versione definitiva dal server di origine e ne memorizza una copia per le richieste successive.[8] Poiché la distanza geografica influisce in modo proporzionale sulla latenza, avvicinare i server agli utenti finali riduce il tempo di andata e ritorno della distribuzione.[6] Fornitori commerciali come Amazon CloudFront instradano inoltre le richieste su una rete backbone privata (la rete backbone di AWS) per ridurre il numero di reti intermedie attraversate, abbassando il time to first byte e aumentando le velocità di trasferimento dei dati, e memorizzano le copie in più edge location per garantire la disponibilità.[8]

Nell'architettura HTTP, una CDN agisce come cache condivisa gestita, implementata esplicitamente dai gestori dei servizi per alleggerire i server di origine dall'elaborazione delle richieste, dal ripristino delle sessioni basate sui cookie, dalle query ai database e dal rendering dei template.[7] La RFC 6707 individua tre vantaggi principali dell'impiego di una CDN per i contenuti memorizzabili in cache: riduzione dei costi di distribuzione, migliore qualità dell'esperienza per gli utenti finali e maggiore robustezza della distribuzione.[3] Le CDN sono ampiamente utilizzate per servire librerie statiche (come Bootstrap e jQuery), interi siti web statici e contenuti web dinamici.[6][8] Alla data del 2026-11-23, Amazon CloudFront propaga le configurazioni delle distribuzioni (server di origine, logging, nomi di dominio assegnati o personalizzati e controlli di accesso, come gli URL firmati e i cookie firmati per i contenuti privati) a tutte le edge location, recuperando gli oggetti su richiesta, e offre sia distribuzioni standard autonome sia distribuzioni multi-tenant tramite CloudFront SaaS Manager.[8] Alla data del 2026-11-23, CloudFront mantiene per impostazione predefinita gli oggetti nelle edge location per 24 ore (con un minimo di 0 secondi e nessun massimo fisso), addebita il trasferimento dei dati in uscita dalle edge location e le richieste HTTP o HTTPS, e non applica alcuna tariffa di trasferimento dalle origini AWS (Amazon S3, Elastic Load Balancing e Amazon API Gateway) verso CloudFront.[8]

## Meccanismi di cache HTTP nelle content delivery network (RFC 9111)

La cache nelle content delivery network si basa sulla specifica HTTP Caching, pubblicata dall'Internet Engineering Task Force (IETF) nel giugno 2022 come RFC 9111 (STD 98), curata da R. Fielding (Adobe), M. Nottingham (Fastly) e J. Reschke (greenbytes), che sostituisce la RFC 7234.[1] La RFC 9111 definisce una cache HTTP come un archivio locale di messaggi di risposta, unito al sottosistema che controlla la memorizzazione, il recupero e la cancellazione, con l'effetto di ridurre il tempo di risposta e il consumo di banda nelle richieste successive equivalenti.[1]

La cache HTTP distingue tra cache private, che servono un singolo utente (tipicamente all'interno di un browser web), e cache condivise, collocate su nodi intermedi tra client e server per servire più utenti.[1][7] MDN Web Docs suddivide ulteriormente le cache condivise in proxy cache, generalmente gestite al di fuori del controllo dello sviluppatore del servizio, e cache gestite, implementate esplicitamente dai gestori dei servizi, tra cui reverse proxy, CDN e service worker che utilizzano la Cache API.[7] Con la diffusione della crittografia HTTPS, le proxy cache di rete lungo il percorso generalmente instradano il traffico cifrato senza ispezionarlo né memorizzare le risposte, salvo negli ambienti aziendali controllati in cui un proxy con terminazione TLS decifra il traffico tramite un'autorità di certificazione gestita dall'organizzazione.[7]

Una cache identifica le risposte memorizzate tramite una chiave di cache composta almeno dal metodo della richiesta e dall'URI di destinazione, sebbene molte cache distribuite memorizzino solo le risposte `GET` indicizzate per URI.[1] Per le risorse soggette a negoziazione del contenuto, le cache includono nella chiave di cache gli header di richiesta indicati nell'header di risposta `Vary`.[1] La maggior parte degli elementi memorizzati sono risposte `200 (OK)` a richieste `GET`, sebbene anche i reindirizzamenti, le risposte `404 (Not Found)` e le risposte `206 (Partial Content)` possano essere memorizzati quando le regole lo consentono.[1] Secondo la Sezione 3 della RFC 9111, una cache condivisa non deve memorizzare una risposta quando è presente `no-store`, quando è presente `private` senza che sia consentita una memorizzazione condivisa modificata, o quando la richiesta contiene un header `Authorization` senza una direttiva di risposta che consenta esplicitamente la cache condivisa; la memorizzazione richiede inoltre un metodo riconosciuto, un codice di stato finale e un indicatore di cacheabilità, come `public`, `Expires`, `max-age`, `s-maxage`, un'estensione della cache o un codice di stato euristicamente memorizzabile.[1]

Le risposte memorizzate si trovano in uno dei due stati: fresca (riutilizzabile senza contattare il server di origine) oppure obsoleta (che richiede la convalida presso l'origine per essere rinfrescata, a meno che una cache disconnessa non sia autorizzata a servire contenuti obsoleti).[1][7] La freschezza utilizza valori `delta-seconds` non negativi, limitati a `2147483648` (2^31, oltre 68 anni), per prevenire overflow di interi.[1] Le cache condivise riportano il tempo trascorso dalla memorizzazione tramite l'header `Age`; ad esempio, una risposta con `Cache-Control: max-age=604800` (una settimana), memorizzata da una cache condivisa per un giorno, viene servita con `Age: 86400`, lasciando 518.400 secondi di freschezza residua per i client a valle.[7] In assenza di `Cache-Control`, la cache euristica può riutilizzare le risposte con un header `Last-Modified` per circa il 10% del tempo trascorso dall'ultima modifica.[7] Poiché la specifica HTTP di base non definisce alcun meccanismo per la cancellazione esplicita, le cache gestite come le CDN offrono lo spurgo fuori banda tramite dashboard, chiamate API o riavvii, e possono eseguire logiche di cache personalizzate, come le regole del Varnish Configuration Language (VCL).[7]

| Intestazione o direttiva | Ambito | Funzione nella cache HTTP e CDN |
| --- | --- | --- |
| `Cache-Control: max-age` | Cache private e condivise | Imposta la durata di freschezza in secondi a partire dalla generazione della risposta.[1][7] |
| `Cache-Control: s-maxage` | Cache condivise | Imposta la durata di freschezza specificamente per le cache condivise.[1][2] |
| `Cache-Control: private` | Cache private | Limita la memorizzazione di risposte personalizzate alle cache monoutente.[1][7] |
| `Cache-Control: no-store` | Tutte le cache standard | Impedisce alle cache di memorizzare la risposta.[1] |
| `Cache-Control: no-cache` | Tutte le cache standard | Richiede la convalida presso l'origine prima di riutilizzare una risposta memorizzata.[1][2] |
| `Age` | Cache condivise | Riporta i secondi trascorsi dalla generazione della risposta.[1][7] |
| `Expires` | HTTP/1.0 e HTTP/1.1 (legacy) | Specifica la scadenza della cache come timestamp esplicito.[1][7] |
| `Vary` | Costruzione della chiave di cache | Elenca gli header di richiesta inclusi nella chiave di cache per la negoziazione del contenuto.[1] |

## Controllo mirato della cache HTTP e CDN-Cache-Control (RFC 9213)

Le deployment delle content delivery network si collocano spesso all'interno di topologie di cache a più livelli, insieme alle cache dei server di origine, alle cache di rete dell'origine e alle cache dei browser, creando la necessità di indirizzare politiche di cache diverse a ciascuna classe di cache.[2] Sebbene `Cache-Control` includa `s-maxage` per le cache condivise, non offre un targeting coerente per le altre direttive, come `stale-while-revalidate`.[2] Le prime implementazioni CDN si basavano su header specifici dei fornitori, come `Surrogate-Control`, con scarsa interoperabilità tra i provider.[2][7]

Nel giugno 2022, l'IETF ha pubblicato la RFC 9213 (Standards Track), Targeted HTTP Cache Control, redatta da S. Ludin (Akamai), M. Nottingham (Fastly) e Y. Wu ([Cloudflare](https://mimirwiki.com/it/wiki/cloudflare)).[2] La RFC 9213 stabilisce una convenzione generale per gli header di risposta Targeted Cache-Control e definisce specificamente `CDN-Cache-Control` per le cache delle CDN.[2] Gli editori che hanno un rapporto di invalidazione con la propria CDN possono assegnare durate più lunghe in `CDN-Cache-Control`, mantenendo durate più brevi in `Cache-Control` per i browser e gli altri intermediari.[2]

Gli header di controllo mirato della cache sono definiti come HTTP Dictionary Structured Fields, in cui ogni membro del dizionario è una direttiva di risposta della cache HTTP (incluse le direttive di estensione), con valori mappati ai tipi Structured Fields Boolean, String, Token, Integer o Decimal.[2] Poiché la gestione degli errori differisce da quella di `Cache-Control`, le implementazioni usano un parser Structured Fields per i campi mirati e ignorano qualsiasi campo vuoto o che produca un errore di parsing, ricorrendo agli altri meccanismi di controllo della cache.[2]

Ogni cache che implementa la RFC 9213 mantiene una lista ordinata di destinazioni, con i nomi degli header dalla priorità più alta a quella più bassa, ad esempio `[ExampleCDN-Cache-Control, CDN-Cache-Control]`.[2] Per ogni risposta ricevuta, la cache seleziona il primo campo valido e non vuoto della propria lista di destinazioni per governare il comportamento di caching, e ignora `Cache-Control` ed `Expires` su quella risposta.[2] I campi mirati che non compaiono nella lista di destinazioni della cache devono essere inoltrati senza alterarne il comportamento.[2] Le cache che supportano il meccanismo devono implementare cinque direttive all'interno dei campi mirati: `max-age`, `must-revalidate`, `no-store`, `no-cache` e `private`.[2] La precedenza è la stessa di `Cache-Control`, quindi `no-store` e `no-cache` rendono inoperante `max-age`, e le direttive di estensione non riconosciute vengono ignorate.[2]

## Distribuzione di servizi anycast (RFC 4786)

Il routing anycast, documentato nella Best Current Practice RFC 4786 dell'IETF (BCP 126, dicembre 2006) da J. Abley (Afilias Canada) e K. Lindqvist (Netnod Internet Exchange), rende raggiungibile un unico Service Address in due o più nodi distinti, e il sistema di routing consegna ciascuna richiesta del client a uno di essi.[5] La RFC 4786 descrive la pratica per i servizi Internet in generale e utilizza i server DNS come esempio principale.[5] Per implementare l'anycast, un operatore associa un Service Address stabile (IPv4 o IPv6) a due o più Anycast Node distinti e annuncia la raggiungibilità di tale indirizzo all'interno di un sistema di routing.[5]

Quando un client invia pacchetti a un Service Address anycast, il sistema di routing indirizza i datagrammi verso uno dei nodi disponibili in base alla topologia di rete e al punto di origine della richiesta.[5] La regione topologica di una rete i cui pacchetti raggiungono un particolare nodo è detta catchment.[5] La RFC 4786 distingue due ambiti di distribuzione: l'anycast a scope locale, che propaga le route tramite un Interior Gateway Protocol (IGP) in modo che un nodo sia visibile solo all'interno di un sottoinsieme del sistema di routing, e l'anycast a scope globale, che annuncia la raggiungibilità su Internet globale tramite il Border Gateway Protocol (BGP, RFC 4271).[5] L'anycast funziona senza richiedere referral dei server o DNS round-robin, sebbene le applicazioni possano combinare l'anycast con la distribuzione basata sui nomi quando necessario.[5]

La RFC 4786 documenta diversi vincoli operativi intrinseci alla distribuzione di servizi anycast.[5]

- Stato delle transazioni e durata: l'anycast impone vincoli alle transazioni di lunga durata, allo stato delle transazioni lato server e alla sincronizzazione dei dati tra nodi.[5]
- Distribuzione non uniforme del carico: un bilanciamento del carico a grana fine tra i nodi anycast è difficile da ottenere, perché la topologia del routing determina la dimensione dei catchment, lasciando generalmente sbilanciati il carico di richieste e di traffico tra i nodi, anche se l'anycast supporta affidabilità e scalabilità a grana grossa.[5]
- Monitoraggio della disponibilità: misurare la disponibilità è più complesso con l'anycast, perché la raggiungibilità osservata varia in base alla posizione della rete del client e la popolazione di client servita da ciascun nodo non è né statica né deterministica in modo affidabile.[5]

## Standard di interconnessione tra content delivery network (RFC 6707 e RFC 7336)

La Content Delivery Network Interconnection (CDNI) consente a CDN autonome di operare in modo interoperabile, in modo che una CDN possa erogare contenuti agli utenti finali per conto di un'altra CDN.[3] La crescita del traffico video e multimediale ha spinto gli operatori commerciali di CDN ad ampliare la capacità, e ha portato molti Network Service Provider (NSP) a implementare CDN proprie.[3] Poiché una singola CDN può non avere presenza geografica o risorse sufficienti vicino a ogni rete di accesso degli utenti finali, l'interconnessione di CDN separate permette di unire le infrastrutture e la capacità per una distribuzione end-to-end dai Content Service Provider (CSP) agli utenti finali.[3]

L'IETF ha definito questo ambito nella RFC 6707 (Informational, settembre 2012, di B. Niven-Jenkins, F. Le Faucheur e N. Bitar) e ha stabilito l'architettura complessiva nella RFC 7336 (Informational, agosto 2014, di L. Peterson, B. Davie e R. van Brandenburg); la RFC 7336 sostituisce la RFC 3466.[3][4] Nel modello CDNI, un CSP stipula un contratto con una CDN autoritativa o upstream (`uCDN`), che può erogare direttamente le richieste oppure delegare la distribuzione a una o più CDN downstream (`dCDN`), come una CDN gestita da un NSP; la CDN downstream finale che serve l'utente è la Delivering CDN.[3][4]

Durante un flusso di distribuzione interconnesso, lo user agent contatta per primo la CDN upstream, che può reindirizzare la richiesta, tramite redirezione DNS o HTTP, verso una CDN downstream più vicina all'utente.[3][4] La RFC 7336 distingue tra redirezione iterativa delle richieste CDNI, in cui la CDN upstream reindirizza il client al sistema di request routing della CDN downstream in base a una logica locale, e redirezione ricorsiva delle richieste CDNI, in cui la CDN upstream interroga per prima l'interfaccia di redirezione della CDN downstream e incorpora la risposta, potenzialmente reindirizzando il client direttamente a un surrogate downstream.[4] Se la CDN downstream non dispone dell'elemento richiesto, lo acquisisce dalla CDN upstream, la quale a sua volta lo acquisisce dal CSP quando necessario.[3] Le regole e i metadati CDNI si applicano a un `CDN-Domain` (un FQDN che rappresenta un insieme di contenuti), mentre un `Distinguished CDN-Domain` è allocato esclusivamente per l'acquisizione o la redirezione tra CDN e non compare mai nelle richieste dei client.[4]

| Interfaccia CDNI | Tempistica delle operazioni | Ruolo definito nelle RFC 6707 e RFC 7336 |
| --- | --- | --- |
| CDNI Control Interface | Operazioni di bootstrap e trigger | Coordina le azioni amministrative e include la Trigger Interface per pre-posizionare, riconvalidare e spurgare metadati e contenuti in seguito alle azioni del CSP.[3][4] |
| CDNI Request Routing Interface | Sincrona e asincrona | Gestisce la redirezione DNS o HTTP delle richieste tra CDN upstream e downstream e scambia annunci dinamici di footprint.[3][4] |
| CDNI Metadata Interface | Sincrona o asincrona | Scambia metadati di distribuzione e politiche di erogazione riferiti ai CDN-Domain tra le CDN interconnesse.[3][4] |
| CDNI Logging Interface | In tempo reale e offline | Scambia record di log della distribuzione tra CDN peer, a fini contabili e di visibilità operativa.[3][4] |

## Limiti, obsolescenza e rischi di sicurezza delle content delivery network

Le implementazioni di content delivery network comportano compromessi operativi e di sicurezza che riguardano l'obsolescenza della cache, la riservatezza delle cache condivise, le interruzioni dei servizi di terze parti e l'integrità delle risorse.[1][2][6][7]

Poiché HTTP utilizza un unico modello di freschezza end-to-end, configurare durate di freschezza più lunghe su una CDN rispetto alle cache a valle può ridurne l'efficienza.[2] La RFC 9213 illustra questa interazione con una risposta servita con `Age: 1800`, `Cache-Control: max-age=600` e `CDN-Cache-Control: max-age=3600`: dopo 30 minuti, l'oggetto rimane fresco per la cache della CDN, mentre appare già obsoleto per le cache a valle governate dal limite di 600 secondi.[2] Inoltre, una cache disconnessa che non può raggiungere un server di origine può servire risposte obsolete alle condizioni consentite.[1]

Affidarsi a una CDN esterna introduce una dipendenza dalla disponibilità di una terza parte.[6] MDN Web Docs osserva che, se una CDN di terze parti subisce un'interruzione, viene bloccata in una regione o chiude definitivamente, i siti web che ne dipendono non funzionano correttamente.[6] Caricare librerie di terze parti come Bootstrap o jQuery da un dominio CDN esterno può inoltre degradare le prestazioni in alcuni scenari: i browser devono eseguire ulteriori lookup DNS e configurare ulteriori connessioni verso l'host di terze parti, e i browser moderni partizionano le cache HTTP per origine (usando la doppia chiave con l'identità del sito di riferimento per mitigare i rischi di privacy e di attacchi basati sui tempi), quindi la stessa libreria di terze parti deve essere scaricata separatamente per ciascun sito.[1][6]

Le cache condivise delle CDN presentano anche rischi di sicurezza e di isolamento dei dati.[1][6][7] Compromettere una CDN di terze parti consente agli aggressori di servire contenuti malevoli ai visitatori dei siti che ne dipendono, rendendo necessarie salvaguardie lato client, come la Subresource Integrity (SRI), per le risorse statiche di terze parti.[6] Memorizzare risposte personalizzate in una cache condivisa senza marcarle con `Cache-Control: private` può esporre i dati di un utente ad altri utenti, e la sola presenza di un cookie non contrassegna una risposta HTTP come privata.[7] La RFC 9111 identifica inoltre il cache poisoning, gli attacchi basati sui tempi e la memorizzazione di informazioni sensibili come questioni centrali di sicurezza per i sistemi di cache HTTP.[1]

## Domande frequenti

### Che cos'è una content delivery network (CDN)?

Una content delivery network (CDN) è un gruppo geograficamente distribuito di server che memorizza copie di contenuti web e soddisfa le richieste da edge location vicine agli utenti finali. Operando come cache HTTP condivisa gestita tra client e server di origine, una CDN riduce la latenza, diminuisce il carico sui server di origine e migliora la disponibilità. [6][7][8]

### In cosa differisce CDN-Cache-Control dal Cache-Control standard?

Le direttive Cache-Control standard definite nella RFC 9111 si applicano in modo ampio a browser e cache condivise, con un targeting limitato per livello. CDN-Cache-Control, standardizzato nella RFC 9213 nel giugno 2022, è un Dictionary Structured Field destinato specificamente alle cache delle CDN, così gli editori possono impostare politiche di cache distinte per la CDN, mentre la CDN ignora Cache-Control ed Expires per quella risposta. [2][7]

### Che cos'è l'anycast BGP secondo la RFC 4786?

L'anycast BGP a scope globale, documentato nella RFC 4786 (BCP 126), annuncia lo stesso indirizzo IP di servizio da più posizioni distinte, così il sistema di routing sceglie il nodo per ciascuna richiesta in base alla propria topologia e al punto da cui la richiesta origina. Supporta affidabilità del servizio e scalabilità a grana grossa senza richiedere referral DNS round-robin, sebbene il carico di traffico tra i nodi tenda a rimanere non uniforme. [5]

### Che cos'è l'interconnessione tra CDN (CDNI)?

La CDN Interconnection (CDNI), delineata nella RFC 6707 e inquadrata nella RFC 7336, è una relazione tra CDN separate che consente a una CDN upstream autoritativa di delegare la distribuzione dei contenuti a una CDN downstream più vicina agli utenti finali. Coordina la distribuzione su quattro aree di interfaccia: Control (inclusa una Trigger Interface), Request Routing, Metadata e Logging. [3][4]

### Una CDN può esporre dati personali degli utenti o servire contenuti obsoleti?

Sì. Poiché una CDN opera come cache condivisa, memorizzare risposte personalizzate senza la direttiva Cache-Control: private può esporre i contenuti di un utente ad altri utenti, e i soli cookie non contrassegnano una risposta come privata. Inoltre, assegnare a una CDN una durata di freschezza più lunga di quella delle cache a valle può far sì che le risposte arrivino già obsolete alle cache a valle. [2][7]

### Quali rischi comporta caricare librerie statiche da una CDN di terze parti?

MDN Web Docs elenca tre svantaggi rispetto all'hosting autonomo delle risorse statiche: un'interruzione di una terza parte, un blocco regionale o una chiusura possono compromettere i siti che ne dipendono; una CDN compromessa può servire file malevoli, a meno che non si applichino controlli di mitigazione come la Subresource Integrity (SRI); e le origini separate aggiungono l'overhead di lookup DNS e di connessione, mentre la partizionamento della cache del browser impedisce il riutilizzo delle risorse tra siti diversi. [6]

## Frasi citabili

- L'IETF ha pubblicato la RFC 9111 (STD 98) nel giugno 2022 come specifica HTTP Caching su Standards Track, che sostituisce la RFC 7234. [1]
- La RFC 9213, pubblicata nel giugno 2022 da autori di Akamai, Fastly e Cloudflare, definisce l'header di risposta HTTP CDN-Cache-Control per le cache delle CDN. [2]
- Secondo la RFC 9213, le cache che implementano un campo di controllo mirato della cache devono supportare le direttive max-age, must-revalidate, no-store, no-cache e private. [2]
- La RFC 4786 (BCP 126), pubblicata nel dicembre 2006, documenta le pratiche operative per distribuire servizi su più sedi tramite anycast IPv4 e IPv6 su IGP o BGP. [5]
- Le RFC 6707 (settembre 2012) e RFC 7336 (agosto 2014) definiscono il problem statement e il framework per la Content Distribution Network Interconnection (CDNI); la RFC 7336 sostituisce la RFC 3466. [3][4]
- I browser moderni partizionano le cache HTTP per origine per motivi di privacy, richiedendo il download separato delle librerie CDN di terze parti per ciascun sito web. [6]
- Le cache gestite come le CDN consentono la cancellazione esplicita delle risposte memorizzate tramite dashboard, chiamate API o riavvii, una funzionalità che esula dalla specifica base della cache HTTP. [7]
- Alla data del 2026-11-23, Amazon CloudFront memorizza gli oggetti nelle edge location per 24 ore per impostazione predefinita, con un tempo minimo di scadenza di 0 secondi e nessun massimo fisso. [8]

## Cronologia

- 2006-12: L'IETF pubblica la RFC 4786 (BCP 126), Operation of Anycast Services, che documenta le pratiche di anycast a scope locale tramite IGP e a scope globale tramite BGP. [5]
- 2012-09: L'IETF pubblica la RFC 6707, Content Distribution Network Interconnection (CDNI) Problem Statement, che delimita quattro interfacce CDNI. [3]
- 2014-08: L'IETF pubblica la RFC 7336, Framework for Content Distribution Network Interconnection (CDNI), che sostituisce la RFC 3466. [4]
- 2022-06: L'IETF pubblica la RFC 9111 (STD 98), HTTP Caching, che sostituisce la RFC 7234, insieme alla RFC 9213, Targeted HTTP Cache Control, che standardizza l'header di risposta CDN-Cache-Control. [1][2]

## Fonti

1. RFC 9111: HTTP Caching. Internet Engineering Task Force (IETF). pubblicato 2022-06. https://www.rfc-editor.org/rfc/rfc9111.txt (verificato 2026-11-23; tier 1: government or public registry)
2. RFC 9213: Targeted HTTP Cache Control. Internet Engineering Task Force (IETF). pubblicato 2022-06. https://www.rfc-editor.org/rfc/rfc9213.txt (verificato 2026-11-23; tier 1: government or public registry)
3. RFC 6707: Content Distribution Network Interconnection (CDNI) Problem Statement. Internet Engineering Task Force (IETF). pubblicato 2012-09. https://www.rfc-editor.org/rfc/rfc6707.txt (verificato 2026-11-23; tier 1: government or public registry)
4. RFC 7336: Framework for Content Distribution Network Interconnection (CDNI). Internet Engineering Task Force (IETF). pubblicato 2014-08. https://www.rfc-editor.org/rfc/rfc7336.txt (verificato 2026-11-23; tier 1: government or public registry)
5. RFC 4786: Operation of Anycast Services. Internet Engineering Task Force (IETF). pubblicato 2006-12. https://www.rfc-editor.org/rfc/rfc4786.txt (verificato 2026-11-23; tier 1: government or public registry)
6. CDN - Glossary | MDN. MDN Web Docs. pubblicato 2025-07-11. https://developer.mozilla.org/en-US/docs/Glossary/CDN (verificato 2026-11-23; tier 3: official site)
7. HTTP caching - HTTP | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching (verificato 2026-11-23; tier 3: official site)
8. What is Amazon CloudFront? - Amazon CloudFront. Amazon Web Services. https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Rete di distribuzione dei contenuti (CDN)." Versione 275268c2, 2026-11-25. https://mimirwiki.com/it/wiki/content-delivery-network
