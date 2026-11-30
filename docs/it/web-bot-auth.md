---
title: "Web Bot Auth"
subtitle: "Protocollo di autenticazione crittografica per client HTTP automatizzati e agenti di IA basato sulle firme dei messaggi HTTP della RFC 9421"
canonical_url: https://mimirwiki.com/it/wiki/web-bot-auth
language: it
page_class: anchor
revision_sha256: 79cf6d8ea1b806e75469edc9cf93f8d9d23578aacc6bc836b8b0c8f5a3027439
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/it/wiki/web-bot-auth.md
  txt: https://mimirwiki.com/it/wiki/web-bot-auth.txt
  json: https://mimirwiki.com/it/wiki/web-bot-auth.json
  jsonld: https://mimirwiki.com/it/wiki/web-bot-auth.jsonld
translations:
  en: https://mimirwiki.com/wiki/web-bot-auth
  ko: https://mimirwiki.com/ko/wiki/web-bot-auth
  ja: https://mimirwiki.com/ja/wiki/web-bot-auth
  zh: https://mimirwiki.com/zh/wiki/web-bot-auth
  es: https://mimirwiki.com/es/wiki/web-bot-auth
  de: https://mimirwiki.com/de/wiki/web-bot-auth
  fr: https://mimirwiki.com/fr/wiki/web-bot-auth
  pt: https://mimirwiki.com/pt/wiki/web-bot-auth
  ru: https://mimirwiki.com/ru/wiki/web-bot-auth
  hi: https://mimirwiki.com/hi/wiki/web-bot-auth
  ar: https://mimirwiki.com/ar/wiki/web-bot-auth
---

# Web Bot Auth

> Web Bot Auth autentica i client HTTP automatizzati, tra cui crawler e agenti di IA, mediante le firme dei messaggi HTTP della RFC 9421. I client firmano le richieste con una chiave privata e pubblicano le chiavi pubbliche in un repertorio JWKS, di norma presso /.well-known/http-message-signatures-directory, per consentire ai server di verificarne l'identità. Il gruppo di lavoro webbotauth dell'IETF elabora la specifica.

Web Bot Auth è un protocollo di autenticazione crittografica che consente ai client HTTP automatizzati, come i crawler web e gli agenti di IA, di firmare le richieste in uscita secondo la RFC 9421 (HTTP Message Signatures), affinché i server web possano verificarne l'identità. I client automatizzati aggiungono alle richieste le intestazioni Signature, Signature-Input e Signature-Agent e pubblicano le proprie chiavi pubbliche di firma in un repertorio in formato JSON Web Key Set (JWKS), accessibile tramite HTTPS e generalmente disponibile all'URI noto /.well-known/http-message-signatures-directory. Il gruppo di lavoro Web Bot Auth (webbotauth) dell'Internet Engineering Task Force (IETF) sta elaborando la specifica destinata al percorso di standardizzazione (Standards Track) nella bozza draft-ietf-webbotauth-httpsig-protocol, redatta da Thibault Meunier di Cloudflare e Sandor Major di Google. Nel luglio 2025 Cloudflare ha aggiunto Web Bot Auth con chiavi di firma Ed25519 al proprio programma Verified Bots.

**Noto anche come:** webbotauth, Firme dei messaggi HTTP per il traffico automatizzato, Web Bot Auth basato sulla RFC 9421

## Fatti chiave

- **Standard di base:** RFC 9421 (HTTP Message Signatures, febbraio 2024) [1]
- **Organismo di standardizzazione:** Gruppo di lavoro Web Bot Auth (webbotauth) dell'IETF [2]
- **Specifica in corso di elaborazione:** draft-ietf-webbotauth-httpsig-protocol-01 (2026-10-29) (al 2026-11-23) [4]
- **URI noto del repertorio delle chiavi:** /.well-known/http-message-signatures-directory [9]
- **Intestazioni HTTP principali:** Signature, Signature-Input, Signature-Agent [9]

## Dati essenziali

- **Tipo:** Protocollo di autenticazione crittografica a livello HTTP per client automatizzati [5]
- **Standard di base:** RFC 9421: HTTP Message Signatures (febbraio 2024) [1]
- **Gruppo di lavoro:** Web Bot Auth (webbotauth) dell'IETF, area Web and Internet Transport (al 2026-11-23) [2]
- **Presidenti del gruppo di lavoro:** David Schinazi, Rifaat Shekh-Yusef (al 2026-11-23) [2]
- **Autori della specifica:** Thibault Meunier (Cloudflare), Sandor Major (Google) (al 2026-11-23) [4]
- **Bozza attuale:** draft-ietf-webbotauth-httpsig-protocol-01 (pubblicata il 29 ottobre 2026) (al 2026-11-23) [4]
- **Percorso del repertorio delle chiavi:** /.well-known/http-message-signatures-directory [9]
- **Tipo di media del repertorio:** application/http-message-signatures-directory+json [4]
- **Algoritmo supportato da Cloudflare:** Ed25519 (JSON Web Key di tipo OKP) (al 2026-10-08) [9]
- **Stato della bozza:** Internet-Draft attivo dell'IETF, destinato allo Standards Track (al 2026-11-23) [4]
- **Repository di riferimento:** github.com/cloudflare/web-bot-auth (licenza Apache-2.0) [12]

## Che cos'è Web Bot Auth

Web Bot Auth è un protocollo per l'autenticazione crittografica dei client HTTP automatizzati, tra cui i crawler per l'indicizzazione nei motori di ricerca, i sistemi di archiviazione del web, i verificatori di collegamenti, i crawler per l'addestramento dell'IA e gli agenti di IA che operano per conto degli utenti finali.[2][5] Il protocollo si basa sulla RFC 9421, la specifica IETF dello Standards Track per le firme dei messaggi HTTP, pubblicata nel febbraio 2024, che consente di apporre firme digitali separate su componenti selezionati di un messaggio HTTP.[1][4] Web Bot Auth opera esclusivamente a livello HTTP. Il livello di trasporto e lo stack TLS restano invariati, così le firme rimangono verificabili anche quando le richieste attraversano proxy inversi, gateway e altri intermediari HTTP.[1][5]

I metodi convenzionali di identificazione dei bot presentano svantaggi operativi e di sicurezza.[2][5] Qualunque client può falsificare la stringa `User-Agent`. Inoltre, questa stringa assolve più funzioni quando un browser automatizzato come Chromium invia quella di un browser standard per garantire la corretta visualizzazione delle pagine.[5] Le liste di indirizzi IP autorizzati devono essere mantenute su più piattaforme cloud, dove la titolarità degli indirizzi si articola su più livelli. I blocchi IP dedicati comportano costi di acquisizione, richiedono una configurazione specialistica e portano con sé lo storico della propria reputazione.[5] I segreti condivisi, come i token OAuth Bearer, richiedono una procedura di attivazione per ciascun sito e complicano la rotazione delle chiavi su scala web.[5]

La bozza `draft-ietf-webbotauth-httpsig-protocol` stabilisce due obiettivi e due vincoli per rispondere a queste esigenze.[5] Gli obiettivi sono mantenere la continuità della fiducia nel bot tra una richiesta e l'altra e consentire, facoltativamente, di associare le chiavi di firma a un riferimento esterno, come un nome di dominio.[5] I vincoli sono preservare la semplicità operativa sia per i client automatizzati sia per i siti web e consentire l'uso del protocollo senza una relazione prestabilita tra il client e il server di origine.[5] Cloudflare ha presentato pubblicamente questo approccio il 15 maggio 2025 e ha aggiunto le firme dei messaggi HTTP al programma Verified Bots il 1º luglio 2025.[10][11]

## Come Web Bot Auth firma e verifica le richieste HTTP

Web Bot Auth usa le firme separate definite dalla RFC 9421 per autenticare le richieste HTTP in uscita senza duplicare le intestazioni del messaggio nel payload di un token separato.[1][5] Un client automatizzato seleziona i campi delle intestazioni HTTP e i componenti derivati, li serializza in una base di firma canonica secondo le regole della RFC 9421 e calcola una firma digitale con una chiave privata detenuta dal fornitore del bot.[1][5] Tra gli algoritmi definiti dalla RFC 9421 figurano RSASSA-PSS con SHA-512, RSASSA-PKCS1-v1_5 con SHA-256, HMAC con SHA-256, ECDSA con le curve P-256 e P-384 ed EdDSA con la curva edwards25519 (Ed25519).[1] I vettori di test di `draft-ietf-webbotauth-httpsig-protocol-01` coprono RSASSA-PSS con SHA-512 ed Ed25519. L'implementazione di Cloudflare in produzione supporta Ed25519.[4][9]

Le richieste firmate includono tre intestazioni HTTP principali.[1][9] `Signature-Input` elenca i componenti del messaggio coperti dalla firma e i parametri dei relativi metadati, `Signature` contiene i byte della firma codificati in base64 e `Signature-Agent` indica l'URL HTTPS da cui recuperare il repertorio delle chiavi pubbliche del client.[1][4][5][9] Poiché le firme della RFC 9421 non coprono direttamente il corpo dei messaggi HTTP, le applicazioni che devono verificarne l'integrità usano un'intestazione `Content-Digest` contenente un hash crittografico del contenuto.[1][9] La RFC 9421 definisce anche l'intestazione facoltativa `Accept-Signature`, con cui un destinatario può chiedere che i successivi messaggi HTTP siano firmati.[1]

I parametri standard dei metadati di `Signature-Input` delimitano l'ambito e la durata della firma.[1][5][9]

| Parametro o intestazione | Ruolo in Web Bot Auth |
| --- | --- |
| `Signature-Agent` | Contiene l'URL HTTPS del repertorio delle chiavi pubbliche del client, consentendo di individuarlo tramite la richiesta stessa.[4][5] |
| `Signature-Input` | Elenca i componenti HTTP coperti dalla firma, come `@authority` e `signature-agent`, e i metadati della firma.[1][9] |
| `Signature` | Contiene la firma crittografica separata calcolata sulla base di firma in forma canonica.[1][9] |
| `tag` | Identifica il contesto applicativo. Nell'implementazione di Cloudflare il valore è `web-bot-auth` per le richieste dei bot e `http-message-signatures-directory` per le risposte firmate del repertorio.[9] |
| `keyid` | Contiene l'impronta della chiave in formato JSON Web Key (JWK), codificata in base64url, che identifica la chiave pubblica con cui verificare la firma.[5][9] |
| `created` ed `expires` | Indicano due istanti in formato Unix che delimitano il periodo di validità della firma e riducono l'esposizione agli attacchi di ripetizione.[5][9] |
| `nonce` | Fornisce un valore facoltativo per ogni richiesta, destinato a mitigare gli attacchi di ripetizione.[9] |

## Repertori delle chiavi e modello di fiducia di Web Bot Auth

Web Bot Auth pubblica le chiavi pubbliche di firma in un repertorio in formato JSON Web Key Set (JWKS) accessibile tramite HTTPS. Chi verifica la firma può così individuare le chiavi a partire dall'intestazione `Signature-Agent` della richiesta stessa.[4][5][6] Le precedenti bozze individuali della serie `draft-meunier-http-message-signatures-directory`, aggiornata fino alla revisione 05 del 2 marzo 2026, specificavano separatamente il formato del repertorio. Il gruppo di lavoro ha poi integrato il meccanismo di individuazione delle chiavi in `draft-ietf-webbotauth-httpsig-protocol`.[3][4][6] La bozza registra il tipo di media `application/http-message-signatures-directory+json` e l'URI noto `/.well-known/http-message-signatures-directory`.[4] La RFC 8615 riserva il prefisso di percorso `/.well-known/` alla radice di un'origine HTTP o HTTPS. Pubblicare il repertorio in quel percorso associa quindi l'insieme di chiavi al gestore del dominio.[5][7]

Nel modello di fiducia definito da `draft-ietf-webbotauth-httpsig-protocol-01`, l'URL HTTPS verificato di `Signature-Agent` funge da identificatore persistente dell'agente.[5] Finché l'URL indicato in `Signature-Agent` non viene risolto, l'intestazione costituisce una dichiarazione non verificata. Prima di applicare le regole di accesso, il verificatore deve raggiungere l'URL tramite TLS e verificare la firma della richiesta con una chiave restituita dal repertorio.[5] Poiché l'identità è associata all'URL e `keyid` seleziona la singola chiave, il gestore può ruotare le chiavi senza perdere la continuità dell'identità: pubblica la nuova chiave accanto a quella esistente e rimuove in seguito la vecchia chiave.[5] Se il verificatore dispone direttamente di una chiave senza aver risolto un URL, l'attribuzione si basa sull'impronta `keyid`, che cambia quando la chiave viene sostituita.[5]

Accedere a un repertorio di chiavi tramite TLS permette di stabilire che l'host indicato nell'URL ha fornito quell'insieme di chiavi al momento del recupero. Una firma valida dimostra che il titolare di una delle relative chiavi private ha firmato i componenti coperti.[5] Per impedire a terzi di replicare il repertorio di un altro gestore e rivendicarne le chiavi, le risposte del repertorio possono includere firme dei messaggi HTTP che dimostrano il possesso di ciascuna chiave privata corrispondente.[4][9] Quando il verificatore ottiene record del repertorio da più fonti, prevale quello più recente, determinato in base al valore temporale `created` della firma del repertorio o all'ora in cui il verificatore lo ha recuperato.[5] La verifica dimostra la continuità crittografica e il possesso della chiave. Spetta al server di origine, secondo le proprie regole, stabilire se il gestore sia affidabile o autorizzato ad accedere al sito.[5]

## Standardizzazione di Web Bot Auth nell'IETF

La standardizzazione di Web Bot Auth è affidata al gruppo di lavoro omonimo (`webbotauth`) dell'Internet Engineering Task Force (IETF), nell'area Web and Internet Transport (`wit`).[2] Al 23 novembre 2026 il gruppo è attivo con il mandato approvato `charter-ietf-webbotauth-01`. È presieduto da David Schinazi e Rifaat Shekh-Yusef, con Mike Bishop come direttore d'area.[2] Il mandato prevede tre categorie di documenti: specifiche Standards Track per autenticare i client automatizzati presso siti web rivolti a utenti umani, specifiche Standards Track per comunicare metadati aggiuntivi sui bot che inviano richieste tramite identificatori di uso comune come nomi di dominio o URL, e documenti Best Current Practice o Informational sul ciclo di vita operativo, sulla gestione delle chiavi, sugli aspetti da considerare nella messa in opera e sugli effetti sull'apertura del web.[2] Il gruppo si coordina con i gruppi di lavoro AIPREF, HTTPBIS, OAUTH, TLS e WIMSE.[2]

Al 23 novembre 2026 il gruppo di lavoro ha adottato un solo Internet-Draft: `draft-ietf-webbotauth-httpsig-protocol-01` ("HTTP Message Signatures for automated traffic"), redatto da Thibault Meunier di [Cloudflare](https://mimirwiki.com/it/wiki/cloudflare) e Sandor Major di Google.[3][4][5] La revisione `-01`, un documento di 44 pagine pubblicato il 29 ottobre 2026 e con scadenza prevista per il 2 maggio 2027, sostituisce la precedente serie di bozze individuali `draft-meunier-webbotauth-httpsig-protocol`, che a sua volta aveva sostituito `draft-meunier-web-bot-auth-architecture-05` dopo il 2 marzo 2026.[3][4][5] Il mandato indicava aprile 2026 come termine previsto per presentare all'IESG le specifiche Standards Track sull'autenticazione e sulle informazioni relative ai bot, e agosto 2026 per presentare il documento operativo Best Current Practice.[2]

Oltre alla bozza di protocollo adottata, al 23 novembre 2026 la pagina dei documenti di `webbotauth` elencava 14 Internet-Draft individuali correlati.[3] Le proposte esaminano meccanismi complementari, tra cui i registri dei bot e le Signature Agent Cards (`draft-meunier-webbotauth-registry-04`), le intestazioni firmate per i metadati degli agenti (`draft-vilgalys-webbotauth-signed-agent-metadata-00`), i repertori di chiavi ospitati (`draft-singh-webbotauth-hosted-directories-00`), l'autenticazione anonima dei bot (`draft-rescorla-anonymous-webbotauth-01`), la comunicazione degli esiti della verifica (`draft-suresh-webbotauth-verification-outcome-00`), le buone pratiche per i crawler (`draft-illyes-webbotauth-cbcp-01`) e la pubblicazione in JSON di intervalli di indirizzi IP (`draft-illyes-webbotauth-jafar-01`).[3] In quanto Internet-Draft, questi documenti sono ancora in elaborazione e non hanno lo status formale di RFC dell'IETF.[5][6]

## Implementazione e strumenti di Web Bot Auth in Cloudflare

Web Bot Auth è in uso in produzione nel programma Verified Bots di Cloudflare, che ha introdotto le firme dei messaggi HTTP il 1º luglio 2025.[9][10] Secondo la documentazione per sviluppatori di Cloudflare, aggiornata l'8 ottobre 2026, l'attivazione prevede quattro passaggi: generare una coppia di chiavi Ed25519 e convertire la chiave pubblica in una JWK (`kty: "OKP"`, `crv: "Ed25519"`, `x` in base64url senza padding), pubblicare un repertorio JWKS firmato su HTTPS all'indirizzo `/.well-known/http-message-signatures-directory`, registrare il bot e l'URL del repertorio nella dashboard di Cloudflare con il metodo di verifica `Request Signature` e firmare le richieste in uscita.[9] Le risposte del repertorio devono impostare `Content-Type: application/http-message-signatures-directory+json` e includere, per ogni chiave Ed25519, una firma del messaggio HTTP che copra `@authority;req`, con i parametri `tag="http-message-signatures-directory"`, `keyid`, `created` ed `expires`.[9]

All'8 ottobre 2026 la verifica delle richieste di Cloudflare seguiva versioni precedenti delle bozze (`draft-meunier-web-bot-auth-architecture-02` e `draft-meunier-http-message-signatures-directory-03`) e applicava vincoli specifici.[9] Le richieste in uscita devono includere `Signature-Agent` come stringa strutturata racchiusa tra virgolette doppie e contenente un URI `https://`, includere `signature-agent` e almeno `@authority` in `Signature-Input`, usare valori dei componenti composti solo da caratteri ASCII e impostare `tag="web-bot-auth"`.[9] Cloudflare rifiuta la sintassi a dizionario di `Signature-Agent` introdotta nelle bozze successive, non supporta `@query-params` o `@status` e respinge la richiesta se `Signature-Input` usa i parametri di componente `sf`, `bs`, `key`, `req` o `name` della RFC 9421.[9] Cloudflare raccomanda di inviare un `nonce`. All'8 ottobre 2026, tuttavia, il suo verificatore non convalidava i nonce né registrava in una base di dati quelli già ricevuti. Cloudflare raccomanda di impostare `expires` in modo da ottenere intervalli di validità brevi, per esempio di un minuto, e ridurre così il tempo utile per ripetere una richiesta.[9] I gestori possono controllare il formato e la verifica delle richieste all'indirizzo `https://crawltest.com/cdn-cgi/web-bot-auth`, che restituisce HTTP 200 quando la verifica riesce con una chiave nota, HTTP 401 se la chiave è sconosciuta o la verifica fallisce e HTTP 400 se il messaggio è malformato.[9]

Cloudflare documenta anche un meccanismo sperimentale di fiducia transitiva che usa l'intestazione `Forwarded` della RFC 7239 per trasmettere, attraverso gli intermediari, l'identità del gestore del bot e gli impegni sull'uso dei contenuti. La documentazione riporta `Forwarded: for="openai";use="reference"` come esempio di sintassi e indica che la funzionalità può cambiare.[9] I proprietari di siti che desiderano verificare le firme sul server di origine possono chiedere al supporto di Cloudflare di disattivare la verifica di Cloudflare per la propria zona. In tal caso, la verifica non valorizza `cf.bot_management.verified_bot` e per i bot verificati si ricorre a metodi alternativi, come la verifica tramite DNS inverso.[9]

Cloudflare mantiene un repository open source con licenza Apache-2.0 all'indirizzo `github.com/cloudflare/web-bot-auth`. Il repository contiene pacchetti TypeScript (`http-message-sig`, `jsonwebkey-thumbprint`, `web-bot-auth`) e crate Rust (`web-bot-auth`, `http-signature-directory`) e al 23 novembre 2026 contava 188 stelle e 52 fork.[12] Il repository include esempi di firma e verifica per estensioni del browser, Rust, un plugin per Caddy e Cloudflare Workers, oltre a un endpoint di test di Cloudflare Research all'indirizzo `http-message-signatures-example.research.cloudflare.com`.[12] La documentazione del repository precisa che il software non è stato sottoposto ad audit.[12]

## Ambito, sicurezza e limiti di Web Bot Auth

Web Bot Auth riguarda l'autenticazione crittografica dei client HTTP automatizzati che accedono a contenuti web destinati principalmente a utenti umani. Il mandato del gruppo IETF `webbotauth` esclude esplicitamente diverse questioni correlate.[2] Tra queste rientrano l'autenticazione dell'accesso ad API HTTP destinate alle macchine o a interfacce tra agenti, l'autenticazione dell'utente finale per conto del quale opera un agente, i protocolli diversi da HTTP, l'identificazione non crittografica, la definizione di un vocabolario per le intenzioni dei bot, il monitoraggio o l'assegnazione della reputazione dei bot e il rilevamento dei bot che scelgono di operare senza autenticarsi.[2] Web Bot Auth è distinto dal Robots Exclusion Protocol ([robots.txt](https://mimirwiki.com/it/wiki/robots-txt)), standardizzato nella RFC 9309 nel settembre 2022. Quel protocollo esprime regole di scansione a osservanza volontaria per ogni token `user-agent` e precisa esplicitamente che tali regole non costituiscono un'autorizzazione all'accesso.[8]

La verifica crittografica di Web Bot Auth ha limiti di sicurezza definiti.[5] Una firma valida conferma soltanto che la richiesta è stata firmata con la chiave privata corrispondente a una chiave pubblicata all'URL risolto di `Signature-Agent`. La firma non certifica che il gestore sia benigno né che la richiesta sia autorizzata.[5] Il protocollo consente a un client di abbandonare un URL e attivarne un altro, poiché il meccanismo è concepito per i gestori che desiderano essere riconosciuti in modo continuativo tra una richiesta e l'altra.[5] Le richieste firmate restano esposte agli attacchi di ripetizione durante il loro periodo di validità. I gestori limitano questa esposizione mediante la scelta dei componenti coperti dalla firma e intervalli brevi tra `created` ed `expires`.[5][9]

Il recupero delle chiavi a partire dalla richiesta introduce rischi operativi trattati nelle considerazioni su sicurezza e riservatezza di `draft-ietf-webbotauth-httpsig-protocol-01`.[4] Poiché i verificatori accedono agli URL HTTPS arbitrari forniti in `Signature-Agent` dalle richieste in ingresso, i server devono proteggersi dalla falsificazione delle richieste lato server (Server-Side Request Forgery, SSRF) e stabilire limiti per le risorse impiegate nel recupero dei repertori e per la gestione della cache.[4] La specifica richiama inoltre i requisiti TLS, la risposta alla compromissione delle chiavi, la necessità di evitare i segreti condivisi e il riutilizzo delle chiavi, la gestione delle firme di prova o statiche, le interazioni con i proxy inversi e le implicazioni per la riservatezza dell'identificazione e della correlazione dei client e dei modelli di accesso ai repertori.[4] Il mandato di `webbotauth` chiede inoltre al gruppo di lavoro di tenere conto del carico operativo per i client dei bot e per i siti web e di evitare l'introduzione di colli di bottiglia nell'architettura.[2]

## Domande frequenti

### Che cos'è Web Bot Auth?

Web Bot Auth è un protocollo di autenticazione a livello HTTP che consente ai client automatizzati, come i crawler web e gli agenti di IA, di firmare crittograficamente le richieste in uscita secondo la RFC 9421 (HTTP Message Signatures). I server verificano le firme usando le chiavi pubbliche pubblicate in un repertorio in formato JSON Web Key Set. [1][4][5]

### Come trova un server le chiavi pubbliche di un bot con Web Bot Auth?

Una richiesta firmata contiene un'intestazione Signature-Agent con l'URL HTTPS del repertorio delle chiavi del bot. Il server recupera da quell'URL il JSON Web Key Set, di norma pubblicato in /.well-known/http-message-signatures-directory, e seleziona la chiave corrispondente tramite l'impronta indicata nel parametro keyid. [4][5][9]

### Web Bot Auth è uno standard ufficiale pubblicato come RFC dall'IETF?

Al 23 novembre 2026 Web Bot Auth è in corso di elaborazione presso il gruppo di lavoro Web Bot Auth (webbotauth) dell'IETF. La specifica principale, draft-ietf-webbotauth-httpsig-protocol-01, è un Internet-Draft destinato allo Standards Track, pubblicato il 29 ottobre 2026. La pubblicazione come RFC non è ancora avvenuta. [2][4][5]

### Quali chiavi crittografiche supporta Cloudflare per Web Bot Auth?

All'8 ottobre 2026 l'integrazione Web Bot Auth di Cloudflare supporta le chiavi di firma Ed25519 pubblicate come JSON Web Key di tipo OKP in /.well-known/http-message-signatures-directory. Le risposte del repertorio devono includere una firma del messaggio HTTP per ciascuna chiave Ed25519, a prova del possesso della corrispondente chiave privata. [9]

### Come gestisce Web Bot Auth la rotazione delle chiavi mantenendo l'identità del bot?

In draft-ietf-webbotauth-httpsig-protocol-01, l'URL HTTPS verificato di Signature-Agent funge da identificatore dell'agente, mentre keyid seleziona la singola chiave. Il gestore effettua la rotazione pubblicando nel repertorio la nuova chiave pubblica accanto a quella esistente e rimuovendo in seguito la vecchia chiave. L'identità resta così associata allo stesso URL. [5]

### Web Bot Auth sostituisce robots.txt o autentica gli utenti finali?

No. Il Robots Exclusion Protocol (RFC 9309) definisce regole di accesso per i crawler a osservanza volontaria. Web Bot Auth verifica crittograficamente l'identità dei client automatizzati. Il mandato del gruppo di lavoro webbotauth dell'IETF esclude esplicitamente l'autenticazione degli utenti finali. [2][8]

## Frasi citabili

- Web Bot Auth usa le firme digitali separate definite dalla RFC 9421 (HTTP Message Signatures, pubblicata nel febbraio 2024) per autenticare le richieste HTTP automatizzate. [1][4]
- Al 23 novembre 2026 il gruppo di lavoro Web Bot Auth (webbotauth) dell'IETF opera nell'area Web and Internet Transport secondo il mandato approvato charter-ietf-webbotauth-01. [2]
- La bozza draft-ietf-webbotauth-httpsig-protocol-01, adottata dal gruppo di lavoro, è stata pubblicata il 29 ottobre 2026 da Thibault Meunier di Cloudflare e Sandor Major di Google. [4][5]
- In draft-ietf-webbotauth-httpsig-protocol-01, l'URL HTTPS verificato di Signature-Agent funge da identificatore dell'agente e consente di ruotare le chiavi mantenendo la continuità dell'identità. [5]
- draft-ietf-webbotauth-httpsig-protocol-01 definisce l'URI noto /.well-known/http-message-signatures-directory e il tipo di media application/http-message-signatures-directory+json per la pubblicazione dei repertori di chiavi JWKS. [4][7]
- Cloudflare ha aggiunto le firme dei messaggi HTTP (Web Bot Auth) al proprio programma Verified Bots il 1º luglio 2025. [10]
- All'8 ottobre 2026 l'implementazione di Web Bot Auth di Cloudflare supporta le chiavi Ed25519 e richiede risposte firmate dal repertorio accessibile tramite HTTPS in /.well-known/http-message-signatures-directory. [9]
- Cloudflare mantiene librerie open source ed esempi di Web Bot Auth in TypeScript e Rust nel repository github.com/cloudflare/web-bot-auth, con licenza Apache-2.0. [12]

## Cronologia

- 2024-02: L'IETF pubblica la RFC 9421 (HTTP Message Signatures) come specifica Standards Track. [1]
- 2025-05-15: Cloudflare pubblica una prima proposta di Thibault Meunier e Mari Galicer per verificare il traffico dei bot e degli agenti di IA mediante firme crittografiche dei messaggi HTTP. [11]
- 2025-07-01: Cloudflare aggiunge le firme dei messaggi HTTP al programma Verified Bots. [10]
- 2026-03-02: Thibault Meunier e Sandor Major pubblicano la revisione 05 di draft-meunier-web-bot-auth-architecture e di draft-meunier-http-message-signatures-directory, successivamente sostituite dalle bozze webbotauth sul protocollo e sul repertorio delle chiavi. [3][6]
- 2026-10-08: Cloudflare aggiorna la documentazione di Web Bot Auth per sviluppatori, che tratta i repertori di chiavi Ed25519, la firma delle richieste e il supporto sperimentale per l'intestazione Forwarded della RFC 7239. [9]
- 2026-10-29: Il gruppo di lavoro webbotauth dell'IETF pubblica draft-ietf-webbotauth-httpsig-protocol-01 (HTTP Message Signatures for automated traffic). [3][4][5]

## Fonti

1. RFC 9421: HTTP Message Signatures. Internet Engineering Task Force (IETF). pubblicato 2024-02. https://www.rfc-editor.org/rfc/rfc9421.txt (verificato 2026-11-23; tier 1: government or public registry)
2. Web Bot Auth (webbotauth). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/about/ (verificato 2026-11-23; tier 1: government or public registry)
3. Web Bot Auth (webbotauth). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/documents/ (verificato 2026-11-23; tier 1: government or public registry)
4. draft-ietf-webbotauth-httpsig-protocol-01 - HTTP Message Signatures for automated traffic. Internet Engineering Task Force (IETF). pubblicato 2026-10-29. https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/ (verificato 2026-11-23; tier 1: government or public registry)
5. draft-ietf-webbotauth-httpsig-protocol-01. Internet Engineering Task Force (IETF). pubblicato 2026-10-29. https://datatracker.ietf.org/doc/html/draft-ietf-webbotauth-httpsig-protocol (verificato 2026-11-23; tier 1: government or public registry)
6. draft-meunier-http-message-signatures-directory-05 - HTTP Message Signatures Directory. Internet Engineering Task Force (IETF). pubblicato 2026-03-02. https://datatracker.ietf.org/doc/draft-meunier-http-message-signatures-directory/ (verificato 2026-11-23; tier 1: government or public registry)
7. RFC 8615: Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). pubblicato 2019-05. https://www.rfc-editor.org/rfc/rfc8615.txt (verificato 2026-11-23; tier 1: government or public registry)
8. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). pubblicato 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (verificato 2026-11-23; tier 1: government or public registry)
9. Web Bot Auth · Cloudflare bot solutions docs. Cloudflare. pubblicato 2026-10-08. https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/ (verificato 2026-11-23; tier 3: official site)
10. Message Signatures are now part of our Verified Bots Program, simplifying bot authentication | Cloudflare Blog. The Cloudflare Blog. pubblicato 2025-07-01. https://blog.cloudflare.com/verified-bots-with-cryptography/ (verificato 2026-11-23; tier 3: official site)
11. Forget IPs: using cryptography to verify bot and agent traffic | Cloudflare Blog. The Cloudflare Blog. pubblicato 2025-05-15. https://blog.cloudflare.com/web-bot-auth/ (verificato 2026-11-23; tier 3: official site)
12. GitHub - cloudflare/web-bot-auth: Sign and verify orchestrated HTTP requests · GitHub. Cloudflare (GitHub). https://github.com/cloudflare/web-bot-auth (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Web Bot Auth." Versione 79cf6d8e, 2026-11-23. https://mimirwiki.com/it/wiki/web-bot-auth
