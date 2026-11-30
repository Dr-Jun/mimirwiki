---
title: "OAuth"
subtitle: "Framework aperto di autorizzazione standardizzato dall’IETF per l’accesso delegato via HTTP mediante token di accesso"
canonical_url: https://mimirwiki.com/it/wiki/oauth
language: it
page_class: anchor
revision_sha256: 3c8a023d3f57fa7b2c2e1cf4e9493effacd1f9e1a5f2ce0f9befd5d5e7da8299
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/it/wiki/oauth.md
  txt: https://mimirwiki.com/it/wiki/oauth.txt
  json: https://mimirwiki.com/it/wiki/oauth.json
  jsonld: https://mimirwiki.com/it/wiki/oauth.jsonld
translations:
  en: https://mimirwiki.com/wiki/oauth
  ko: https://mimirwiki.com/ko/wiki/oauth
  ja: https://mimirwiki.com/ja/wiki/oauth
  zh: https://mimirwiki.com/zh/wiki/oauth
  es: https://mimirwiki.com/es/wiki/oauth
  de: https://mimirwiki.com/de/wiki/oauth
  fr: https://mimirwiki.com/fr/wiki/oauth
  pt: https://mimirwiki.com/pt/wiki/oauth
  ru: https://mimirwiki.com/ru/wiki/oauth
  hi: https://mimirwiki.com/hi/wiki/oauth
  ar: https://mimirwiki.com/ar/wiki/oauth
---

# OAuth

> OAuth è un framework di autorizzazione dell’IETF che consente a un’applicazione di accedere a risorse HTTP mediante un token di accesso emesso da un server di autorizzazione, senza ricevere le credenziali del titolare della risorsa. Pubblicato come OAuth 2.0 nella RFC 6749 nell’ottobre 2012 e aggiornato dalla RFC 9700 nel gennaio 2025, è utilizzato da OpenID Connect e per l’autorizzazione nel Model Context Protocol.

OAuth è un framework aperto di autorizzazione per i servizi HTTP che consente a un’applicazione di terze parti di ottenere un accesso limitato a risorse protette, per conto del titolare della risorsa o per proprio conto, mediante un token di accesso. Stabilizzato inizialmente come specifica della comunità nell’ottobre 2007 e documentato come OAuth 1.0 nella RFC 5849 (aprile 2010), il protocollo è stato sostituito nel percorso di standardizzazione dell’IETF da OAuth 2.0, pubblicato nelle RFC 6749 e 6750 nell’ottobre 2012. Specifiche successive dell’IETF hanno esteso OAuth 2.0 con Proof Key for Code Exchange (RFC 7636), i metadati del server di autorizzazione (RFC 8414), le migliori pratiche di sicurezza per OAuth 2.0 (RFC 9700, BCP 240) e i metadati delle risorse protette (RFC 9728). Al 23 novembre 2026, il gruppo di lavoro OAuth dell’IETF sta sviluppando OAuth 2.1 (draft-ietf-oauth-v2-1-17) per riunire OAuth 2.0 e i requisiti di sicurezza introdotti successivamente in un’unica specifica.

**Noto anche come:** OAuth 2.0, OAuth 2.1, OAuth 1.0, The OAuth 2.0 Authorization Framework, RFC 6749

## Fatti chiave

- **Organismo di standardizzazione:** Gruppo di lavoro OAuth dell’Internet Engineering Task Force (IETF) [8]
- **Specifica di base:** RFC 6749 (OAuth 2.0, ottobre 2012) [1]
- **Migliori pratiche di sicurezza (BCP):** RFC 9700 / BCP 240 (gennaio 2025) [6]
- **Ruoli:** Titolare della risorsa, server delle risorse, client, server di autorizzazione [1]
- **Stato della bozza di OAuth 2.1:** draft-ietf-oauth-v2-1-17 (Internet-Draft attivo, aggiornato il 30 ottobre 2026) (al 2026-11-23) [8]

## Dati essenziali

- **Tipo:** Framework di autorizzazione per HTTP [1]
- **Organismo di standardizzazione:** Gruppo di lavoro OAuth dell’Internet Engineering Task Force (IETF) [8]
- **OAuth 1.0:** Stabilizzato nell’ottobre 2007, revisione A nel giugno 2009, RFC 5849 (informativa, aprile 2010) [4]
- **Framework OAuth 2.0:** RFC 6749 (Standards Track, ottobre 2012, a cura di D. Hardt) [1]
- **Uso dei token bearer:** RFC 6750 (Standards Track, ottobre 2012, TLS obbligatorio) [2]
- **PKCE:** RFC 7636 (Standards Track, settembre 2015) [3]
- **Metadati del server:** RFC 8414 (Standards Track, giugno 2018) [5]
- **Migliori pratiche di sicurezza (BCP):** RFC 9700 / BCP 240 (gennaio 2025, aggiorna le RFC 6749, 6750 e 6819) [6]
- **Metadati delle risorse protette:** RFC 9728 (Standards Track, aprile 2025) [7]
- **Stato di OAuth 2.1:** Internet-Draft attivo draft-ietf-oauth-v2-1-17 (aggiornato il 30 ottobre 2026, scadenza il 4 maggio 2027) (al 2026-11-23) [8]
- **Ruoli in OAuth 2.0:** Titolare della risorsa, server delle risorse, client, server di autorizzazione [1]
- **Protocolli basati su OAuth 2.0:** OpenID Connect, UMA 2.0, IndieAuth [9]

## Origini di OAuth e passaggio da OAuth 1.0 a OAuth 2.0

OAuth separa il ruolo del client di terze parti da quello del titolare della risorsa, così che un’applicazione possa accedere a risorse HTTP mediante un token di accesso emesso da un server di autorizzazione, senza detenere le credenziali del titolare.[1] Con il tradizionale modello client-server basato sulla condivisione delle password, le applicazioni di terze parti dovevano conservare le password degli utenti in chiaro, ottenevano un accesso ampio senza limiti di ambito o durata e non potevano perdere l’accesso singolarmente senza un cambio di password. In caso di compromissione, esponevano la password dell’utente e tutti i dati protetti.[1]

OAuth 1.0 è stato creato da una piccola comunità di sviluppatori web per consentire l’accesso delegato alle risorse protette.[4] La specifica è stata stabilizzata nella versione 1.0 nell’ottobre 2007 e aggiornata nel giugno 2009 con il nome OAuth Core 1.0 Revision A (`oauth.net/core/1.0a`).[4] Gli autori originali hanno trasferito all’IETF il controllo delle modifiche. Nell’aprile 2010 l’IETF ha pubblicato la RFC 5849, a cura di E. Hammer-Lahav, come documento informativo che recepisce la revisione A e le errata corrige segnalate.[4] OAuth 1.0 definiva tre ruoli: client (in origine Consumer), server (in origine Service Provider) e titolare della risorsa (in origine User).[4] Utilizzava tre categorie di credenziali composte da un identificativo e un segreto condiviso (credenziali del client, temporanee e del token) e autenticava le richieste HTTP con nonce, marcature temporali e firme crittografiche (`HMAC-SHA1`, `RSA-SHA1` o `PLAINTEXT`).[4]

Nell’ottobre 2012 l’IETF ha pubblicato nell’ambito dello Standards Track OAuth 2.0 nella RFC 6749 (a cura di D. Hardt) e la specifica sull’uso dei token bearer nella RFC 6750 (di M. Jones e D. Hardt).[1][2] La RFC 6749 sostituisce e rende obsoleta la RFC 5849.[1] OAuth 2.0 è progettato per HTTP e non è retrocompatibile con OAuth 1.0, anche se le due versioni possono coesistere sulla stessa rete e un’implementazione può supportarle entrambe.[1] L’uso di OAuth 2.0 su protocolli diversi da HTTP esula dall’ambito della RFC 6749.[1]

## Ruoli, endpoint, token e tipi di concessione in OAuth 2.0

Nella RFC 6749, OAuth 2.0 definisce quattro ruoli per l’accesso delegato a risorse HTTP.[1]

| Ruolo | Definizione nella RFC 6749 |
| --- | --- |
| Titolare della risorsa | Entità in grado di concedere l’accesso a una risorsa protetta. Se è una persona, è detta utente finale |
| Server delle risorse | Server che ospita le risorse protette e che accetta le richieste effettuate con token di accesso e vi risponde |
| Client | Applicazione che invia richieste di accesso a risorse protette per conto del titolare della risorsa e con la sua autorizzazione |
| Server di autorizzazione | Server che emette token di accesso per il client dopo aver autenticato il titolare della risorsa e ottenuto l’autorizzazione |

Il server di autorizzazione e il server delle risorse possono operare sullo stesso server o come entità separate. Un singolo server di autorizzazione può emettere token di accesso accettati da più server delle risorse.[1] La RFC 6749 definisce due endpoint del server di autorizzazione, l’endpoint di autorizzazione e l’endpoint dei token, oltre all’endpoint di reindirizzamento del client.[1] Nel flusso astratto, il client ottiene dal titolare della risorsa una concessione di autorizzazione, la scambia presso il server di autorizzazione con un token che rappresenta uno specifico ambito, una durata di validità e determinati attributi di accesso, quindi presenta il token al server delle risorse.[1][2] In alcuni flussi, il client presenta le proprie credenziali direttamente al server di autorizzazione per ottenere un token di accesso senza una concessione del titolare della risorsa.[1][2]

La RFC 6750 specifica come i client presentano i token di accesso bearer su HTTP/1.1 con Transport Layer Security (TLS), che deve essere implementato e utilizzato.[2] Chiunque sia in possesso di un token bearer può utilizzarlo per accedere alle risorse associate senza dimostrare di possedere materiale crittografico. I token bearer devono quindi essere protetti dalla divulgazione durante la conservazione e il trasporto.[2] La RFC 6750 definisce tre modalità di trasmissione: il campo di intestazione della richiesta `Authorization` con lo schema `Bearer` (`Authorization: Bearer <token>`), un parametro nel corpo con codifica da modulo e un parametro nella stringa di query dell’URI. Il client non può usare più di una modalità nella stessa richiesta.[2] La RFC registra inoltre presso la IANA il tipo di token di accesso `Bearer` e i valori di errore `invalid_request`, `invalid_token` e `insufficient_scope` per `WWW-Authenticate`.[2]

La RFC 6749 definisce quattro tipi di concessione di autorizzazione: codice di autorizzazione (Authorization Code), concessione implicita (Implicit), credenziali con password del titolare della risorsa (Resource Owner Password Credentials) e credenziali del client (Client Credentials). Definisce inoltre l’emissione di token di aggiornamento (Refresh Token) e un meccanismo per le concessioni di estensione (Extension Grants).[1] Specifiche successive dell’IETF hanno aggiunto flussi come il Device Authorization Grant (RFC 8628) per dispositivi privi di browser o tastiera.[9] Le successive raccomandazioni di sicurezza della RFC 9700 deprecano le modalità operative meno sicure. Il sito della comunità OAuth classifica come legacy le concessioni implicita e basata su password, entrambe omesse in OAuth 2.1.[6][9][10]

## PKCE e migliori pratiche di sicurezza per OAuth 2.0 (RFC 9700)

I client pubblici OAuth 2.0 che usano la concessione con codice di autorizzazione sono esposti ad attacchi di intercettazione del codice. Nel settembre 2015 l’IETF ha affrontato il problema con Proof Key for Code Exchange (PKCE, pronunciato «pixy»), definito nella RFC 7636 (di N. Sakimura, J. Bradley e N. Agarwal).[3] In questo attacco, che interessa un dispositivo dell’utente finale come uno smartphone, un’applicazione malevola registra lo stesso schema URI personalizzato di un’applicazione nativa OAuth 2.0 legittima, intercetta il codice di autorizzazione restituito dal sistema operativo tramite un reindirizzamento tra applicazioni e lo scambia con un token di accesso.[3]

PKCE attenua il rischio di intercettazione richiedendo al client di generare un `code_verifier` univoco e crittograficamente casuale per ogni richiesta di autorizzazione e di inviare all’endpoint di autorizzazione un valore derivato, detto `code_challenge`.[3] Quando invia il codice di autorizzazione all’endpoint dei token, il client include il `code_verifier` originale, così che il server di autorizzazione possa verificare il legame tra le richieste prima di emettere i token.[3] La RFC 7636 definisce due valori iniziali per `code_challenge_method`: `plain`, che protegge solo quando l’attaccante può osservare le risposte di autorizzazione, e `S256`, che offre protezione anche quando l’attaccante può leggere le richieste di autorizzazione, ad esempio tramite log HTTP del sistema operativo divulgati indebitamente.[3]

Nel gennaio 2025 l’IETF ha pubblicato le migliori pratiche di sicurezza per OAuth 2.0 nella RFC 9700 (BCP 240, di T. Lodderstedt, J. Bradley, A. Labunets e D. Fett), aggiornando le RFC 6749, 6750 e 6819.[6] La RFC 9700 affronta le debolezze riscontrate nelle implementazioni reali, gli impieghi ad alta sicurezza (tra cui open banking, sanità digitale, amministrazione digitale e firme elettroniche), i rapporti dinamici tra client e server e le modifiche nei browser che incidono sulla gestione dei frammenti degli URL durante i reindirizzamenti.[6] Tra le misure principali figurano le seguenti.[6]

- Corrispondenza esatta delle stringhe nel confronto tra gli URI di reindirizzamento del client e quelli registrati in precedenza, salvo i numeri di porta negli URI di reindirizzamento verso localhost delle applicazioni native
- Divieto di esporre meccanismi di reindirizzamento aperto (open redirector) sui client e sui server di autorizzazione
- Protezione obbligatoria contro la falsificazione di richieste tra siti (Cross-Site Request Forgery, CSRF) mediante PKCE (quando è verificato il supporto del server di autorizzazione), il parametro `nonce` di OpenID Connect oppure token CSRF monouso in `state` vincolati all’agente utente
- Difese obbligatorie contro gli attacchi di tipo mix-up quando il client interagisce con più server di autorizzazione, mediante il parametro `iss` (RFC 9207), un claim `iss` in un ID Token o in una risposta JARM, oppure URI di reindirizzamento distinti
- PKCE obbligatorio per i client pubblici che usano la concessione con codice di autorizzazione e raccomandato per i client riservati, con uso di `nonce` a determinate condizioni per i client riservati OpenID Connect
- Deprecazione delle modalità operative meno sicure o non sicure e indicazioni sui token di accesso vincolati al mittente, sui token di accesso con destinatari limitati e sulla protezione dei token di aggiornamento

Altre specifiche del gruppo di lavoro OAuth dell’IETF rispondono a requisiti di sicurezza più rigorosi e di gestione del ciclo di vita dei token. Comprendono Pushed Authorization Requests (PAR, RFC 9126), Demonstration of Proof of Possession (DPoP, RFC 9449), TLS con autenticazione reciproca (RFC 8705), il profilo JWT per i token di accesso (RFC 9068), l’introspezione dei token (RFC 7662), la revoca dei token (RFC 7009), lo scambio di token (RFC 8693), Rich Authorization Requests (RAR, RFC 9396), Step-up Authentication Challenge (RFC 9470) e la sicurezza dei flussi tra dispositivi (RFC 10027).[9]

## Specifiche OAuth 2.0 per i metadati e il rilevamento

In origine OAuth 2.0 presupponeva relazioni statiche, in cui i client conoscevano gli URL dei server al momento della messa in esercizio. Specifiche successive dell’IETF hanno aggiunto il rilevamento di metadati JSON tramite [URI well-known](https://mimirwiki.com/it/wiki/well-known-uri) per gli ambienti dinamici.[5][6][7]

La specifica OAuth 2.0 Authorization Server Metadata, pubblicata nello Standards Track come RFC 8414 nel giugno 2018 (di M. Jones, N. Sakimura e J. Bradley), generalizza OpenID Connect Discovery 1.0 in un formato compatibile, adatto a una gamma più ampia di implementazioni OAuth 2.0.[5] I client recuperano un documento JSON da una posizione `.well-known` (secondo la RFC 5785) derivata dall’URL `issuer` del server di autorizzazione. L’URL usa lo schema `https`, è privo di componenti di query e di frammento e contribuisce a prevenire gli attacchi di tipo mix-up.[5] I metadati possono essere trasmessi come dichiarazioni del server in formato JSON via HTTPS o come claim firmati in un JSON Web Token (JWT).[5] I parametri registrati comprendono `issuer`, `authorization_endpoint`, `token_endpoint`, `jwks_uri`, `registration_endpoint` (RFC 7591), `scopes_supported`, `response_types_supported`, `response_modes_supported` (con `query` e `fragment` come valori predefiniti e `form_post` come ulteriore valore definito) e `grant_types_supported`.[5]

La specifica OAuth 2.0 Protected Resource Metadata, pubblicata nello Standards Track come RFC 9728 nell’aprile 2025 (di M.B. Jones, P. Hunt e A. Parecki), definisce un formato analogo di metadati JSON che permette ai client e ai server di autorizzazione di scoprire come interagire con una risorsa protetta da OAuth 2.0.[7] Ogni risorsa protetta pubblica i propri metadati in una posizione `.well-known` (secondo la RFC 8615) derivata in modo deterministico dal suo identificativo `https`. I metadati possono essere dichiarati dalla risorsa stessa o firmati come claim di un JWT.[7] I parametri registrati comprendono `resource` (obbligatorio), `authorization_servers` (elenco di identificativi degli emittenti conformi alla RFC 8414), `jwks_uri`, `scopes_supported` e `bearer_methods_supported` (`header`, `body` e `query`).[7] La RFC 9728 definisce inoltre come le risorse protette usano l’intestazione HTTP `WWW-Authenticate` per comunicare dinamicamente ai client l’URL dei propri metadati.[7]

Per la registrazione dei client via software, la RFC 7591 specifica il protocollo di registrazione dinamica dei client OAuth 2.0 e la RFC 7592 definisce un meccanismo sperimentale di gestione della registrazione.[5][9] Al 23 novembre 2026, il gruppo di lavoro OAuth sta sviluppando anche la specifica Client ID Metadata Documents (`draft-ietf-oauth-client-id-metadata-document-00`), insieme ad altre bozze del gruppo, tra cui Cross-App Access (XAA).[9][12]

## Consolidamento delle specifiche in OAuth 2.1 e stato della bozza IETF

OAuth 2.1 è una specifica in sviluppo presso il gruppo di lavoro OAuth dell’IETF per riunire in un unico documento OAuth 2.0 (RFC 6749), la specifica sull’uso dei token bearer (RFC 6750) e le specifiche successive.[8][10] Integra modifiche provenienti dalla RFC 7636 (PKCE), dalla RFC 8252 (OAuth 2.0 per le applicazioni native), dalla RFC 10017 (OAuth per le applicazioni eseguite nel browser) e dalla RFC 9700 (migliori pratiche di sicurezza per OAuth 2.0).[6][10]

Al 23 novembre 2026, `draft-ietf-oauth-v2-1-17` (di Dick Hardt, Aaron Parecki, che ne è anche il curatore, e Torsten Lodderstedt, in sostituzione di `draft-parecki-oauth-v2-1`) è un Internet-Draft attivo destinato allo Standards Track. Se approvato, renderebbe obsolete le RFC 6749 e 6750.[8] IETF Datatracker indica per la revisione 17 un ultimo aggiornamento al 30 ottobre 2026 (con data della bozza del 31 ottobre 2026) e la scadenza al 4 maggio 2027. Il gruppo di lavoro OAuth ha fissato a dicembre 2026 il traguardo per sottoporre la bozza all’IESG.[8] L’IETF classifica gli Internet-Draft come lavori in corso e il documento non è stato pubblicato come RFC definitiva.[8] I sorgenti della bozza e il registro delle segnalazioni sono mantenuti in `github.com/oauth-wg/oauth-v2-1`.[8]

La documentazione della comunità OAuth elenca sette differenze principali tra OAuth 2.1 e OAuth 2.0, rispecchiate nella struttura di `draft-ietf-oauth-v2-1-17` al 23 novembre 2026.[8][10]

| Aspetto | Regola di OAuth 2.1 (draft-ietf-oauth-v2-1-17) |
| --- | --- |
| PKCE | Obbligatorio per tutti i client OAuth che usano il flusso con codice di autorizzazione |
| URI di reindirizzamento | Devono essere confrontati verificando la corrispondenza esatta delle stringhe |
| Concessione implicita | Omessa, con rimozione di `response_type=token` |
| Concessione basata sulle credenziali con password del titolare della risorsa | Omessa |
| Token bearer nelle stringhe di query degli URI | Omessi. Le richieste alle risorse usano il campo di intestazione Authorization o un parametro nel corpo con codifica da modulo |
| Token di aggiornamento dei client pubblici | Devono essere vincolati al mittente o ruotati |
| Definizioni dei tipi di client | La distinzione tra client pubblici e riservati è semplificata e si basa sulla disponibilità di credenziali del client |

Oltre a trattare i token bearer, `draft-ietf-oauth-v2-1-17` dedica una sezione ai token di accesso vincolati al mittente e limita i tipi di concessione di base al codice di autorizzazione, alle credenziali del client, al token di aggiornamento e alle concessioni di estensione.[8]

## OAuth in OpenID Connect e nell’autorizzazione del Model Context Protocol

OAuth 2.0 costituisce il livello di autorizzazione di base per protocolli tra cui OpenID Connect (OpenID Foundation), UMA 2.0 (Kantara) e IndieAuth (W3C), nonché per l’autorizzazione a livello di trasporto nel [Model Context Protocol](https://mimirwiki.com/it/wiki/model-context-protocol) (MCP).[9][11][12]

OpenID Connect è un protocollo di autenticazione interoperabile basato sulle RFC 6749 e 6750. Consente alle applicazioni di verificare l’identità dell’utente finale sulla base dell’autenticazione effettuata da un server di autorizzazione, detto OpenID Provider (OP) o Identity Provider (IDP), e di ottenere informazioni sul profilo dell’utente sotto forma di claim da un endpoint UserInfo di tipo REST.[11] Le applicazioni che delegano l’autenticazione degli utenti a un OP sono dette Relying Party (RP).[11] In un flusso OpenID Connect, la RP invia una richiesta di autenticazione all’OP, che autentica l’utente finale, ottiene l’autorizzazione e risponde con un token di identità (Identity Token). Quest’ultimo contiene almeno il claim `sub` (soggetto) e i metadati di autenticazione e di solito è accompagnato da un token di accesso.[11] OpenID Connect usa HTTPS/TLS per cifrare il trasporto e strutture JSON Web Token (JWT) quando occorrono firme per client web, mobili e JavaScript. Supporta funzionalità facoltative come la cifratura dei dati di identità, il rilevamento dei provider e la chiusura della sessione.[11] La OpenID Foundation mette a confronto questa architettura basata su JSON e REST con protocolli di identità basati su XML, quali OpenID 2.0 e SAML.[11]

La specifica del Model Context Protocol (versione 2026-07-28) definisce un’autorizzazione facoltativa a livello di trasporto per i trasporti basati su HTTP. Le implementazioni che usano il trasporto STDIO recuperano le credenziali dall’ambiente.[12] Nell’autorizzazione MCP, un server MCP protetto svolge il ruolo di server delle risorse OAuth 2.1, un client MCP opera come client OAuth 2.1 e invia richieste per conto del titolare della risorsa, mentre un server di autorizzazione interagisce con l’utente ed emette i token di accesso.[12] La versione 2026-07-28 specifica un sottoinsieme degli standard OAuth e OpenID Connect al 23 novembre 2026.[12]

- Flusso di base e token: bozza IETF di OAuth 2.1 (`draft-ietf-oauth-v2-1-13`) e specifica sull’uso dei token bearer (RFC 6750)
- Rilevamento delle risorse protette: i metadati delle risorse protette OAuth 2.0 (RFC 9728) sono obbligatori per server e client MCP. Nelle risposte HTTP 401, i server MCP restituiscono intestazioni `WWW-Authenticate: Bearer` con `resource_metadata` (ad esempio `/.well-known/oauth-protected-resource`) e indicazioni facoltative in `scope` per applicare il principio del privilegio minimo e richiedere un livello di autorizzazione superiore (step-up)
- Rilevamento del server di autorizzazione: i server di autorizzazione devono fornire i metadati del server di autorizzazione OAuth 2.0 (RFC 8414) oppure OpenID Connect Discovery 1.0. I client MCP devono supportare entrambi
- Vincolo alla risorsa e all’emittente: sono obbligatori i Resource Indicators per OAuth 2.0 (RFC 8707), che richiedono un parametro `resource` con l’URI canonico del server MCP sia nelle richieste di autorizzazione sia nelle richieste di token. Prima di inviare un codice di autorizzazione all’endpoint dei token, si deve inoltre verificare la corrispondenza del parametro `iss` (RFC 9207) con l’emittente registrato
- Registrazione dei client: OAuth Client ID Metadata Documents (`draft-ietf-oauth-client-id-metadata-document-00`), registrazione preliminare o registrazione dinamica dei client (RFC 7591 e OpenID Connect Dynamic Client Registration 1.0). In MCP la RFC 7591 è deprecata e mantenuta per retrocompatibilità

## Domande frequenti

### Che cos’è OAuth?

OAuth è un framework di autorizzazione dell’IETF per i servizi HTTP. Consente a un’applicazione di terze parti di ottenere un accesso limitato a risorse protette mediante un token di accesso emesso da un server di autorizzazione, senza ricevere le credenziali del titolare della risorsa. OAuth 2.0 è stato pubblicato nell’ottobre 2012 nello Standards Track dell’IETF con le RFC 6749 e 6750. [1][2]

### Quali sono i quattro ruoli in OAuth 2.0?

La RFC 6749 definisce quattro ruoli: il titolare della risorsa (entità che può concedere l’accesso a una risorsa protetta, detta utente finale se è una persona), il server delle risorse (che ospita le risorse protette), il client (l’applicazione autorizzata a inviare richieste di accesso alle risorse protette) e il server di autorizzazione (che autentica il titolare della risorsa ed emette token di accesso). [1]

### Che cos’è PKCE e perché si usa in OAuth 2.0?

Proof Key for Code Exchange (PKCE), specificato nella RFC 7636 nel settembre 2015, contrasta gli attacchi di intercettazione e iniezione del codice di autorizzazione nel flusso con codice di autorizzazione. Collega la richiesta di autorizzazione alla richiesta del token mediante un valore casuale generato al momento (code verifier) e un valore da esso derivato (code challenge). La RFC 9700 rende PKCE obbligatorio per i client pubblici e lo raccomanda per quelli riservati. [3][6]

### Che cosa ha cambiato la RFC 9700 sulle migliori pratiche di sicurezza per OAuth 2.0?

Pubblicata nel gennaio 2025 come BCP 240, la RFC 9700 aggiorna le RFC 6749, 6750 e 6819. Richiede la corrispondenza esatta delle stringhe per gli URI di reindirizzamento, eccetto i numeri di porta negli URI verso localhost delle applicazioni native, e vieta i meccanismi di reindirizzamento aperto. Impone la protezione contro il CSRF e difese contro gli attacchi di tipo mix-up, come il parametro iss della RFC 9207, rende PKCE obbligatorio per i client pubblici e depreca le modalità operative meno sicure. [6]

### OAuth 2.1 è uno standard definitivo?

Al 23 novembre 2026, OAuth 2.1 è un Internet-Draft attivo del gruppo di lavoro OAuth dell’IETF (draft-ietf-oauth-v2-1-17, aggiornato il 30 ottobre 2026 e in scadenza il 4 maggio 2027). Il gruppo di lavoro ha fissato a dicembre 2026 il traguardo per sottoporlo all’IESG. La bozza riunisce OAuth 2.0 e le RFC successive, omette la concessione implicita, quella basata sulle credenziali con password del titolare della risorsa e l’uso di token bearer nelle stringhe di query degli URI. Richiede inoltre PKCE per tutti i client che usano il flusso con codice di autorizzazione. [8][10]

### Come usano OAuth OpenID Connect e il Model Context Protocol?

OpenID Connect è un protocollo di autenticazione basato su OAuth 2.0 (RFC 6749 e RFC 6750), in cui un OpenID Provider restituisce un token di identità e un endpoint UserInfo fornisce informazioni sul profilo dell’utente sotto forma di claim. La versione 2026-07-28 della specifica del Model Context Protocol usa OAuth 2.1 e le RFC 6750, 8414, 9728, 8707 e 9207 per l’autorizzazione facoltativa del trasporto HTTP. Un server MCP protetto svolge il ruolo di server delle risorse OAuth 2.1. [11][12]

## Frasi citabili

- OAuth 1.0 è stato stabilizzato nell’ottobre 2007, aggiornato con la revisione A nel giugno 2009 e pubblicato come RFC informativa 5849 nell’aprile 2010. [4]
- La RFC 6749, pubblicata nello Standards Track dell’IETF nell’ottobre 2012, definisce il framework di autorizzazione OAuth 2.0 e rende obsoleta la RFC 5849. [1]
- La RFC 6750 definisce l’uso via HTTP dei token bearer per le risorse protette da OAuth 2.0 e impone l’uso di Transport Layer Security (TLS). [2]
- La RFC 7636, pubblicata nel settembre 2015, specifica Proof Key for Code Exchange (PKCE) per contrastare gli attacchi di intercettazione del codice di autorizzazione contro i client pubblici OAuth 2.0. [3]
- La RFC 8414 (giugno 2018) e la RFC 9728 (aprile 2025) definiscono documenti di metadati JSON disponibili a URI .well-known per i server di autorizzazione e le risorse protette OAuth 2.0. [5][7]
- La RFC 9700 (BCP 240), pubblicata nel gennaio 2025, aggiorna le RFC 6749, 6750 e 6819 con le migliori pratiche di sicurezza per OAuth 2.0. [6]
- Al 23 novembre 2026, OAuth 2.1 è un Internet-Draft attivo dell’IETF (draft-ietf-oauth-v2-1-17, aggiornato il 30 ottobre 2026) destinato, se approvato, a rendere obsolete le RFC 6749 e 6750. [8]
- La versione 2026-07-28 della specifica del Model Context Protocol impone ai server MCP protetti che usano l’autorizzazione HTTP di implementare la RFC 9728 e ai client MCP di inviare il parametro resource definito nella RFC 8707. [12]

## Cronologia

- 2007-10: Gli sviluppatori web stabilizzano il protocollo OAuth 1.0. [4]
- 2009-06: OAuth Core 1.0 Revision A viene pubblicato all’indirizzo oauth.net/core/1.0a. [4]
- 2010-04: L’IETF pubblica la RFC 5849 (The OAuth 1.0 Protocol) come RFC informativa. [4]
- 2012-10: L’IETF pubblica nello Standards Track la RFC 6749 (The OAuth 2.0 Authorization Framework) e la RFC 6750 (Bearer Token Usage), rendendo obsoleta la RFC 5849. [1][2]
- 2015-09: L’IETF pubblica la RFC 7636, che specifica Proof Key for Code Exchange (PKCE) per i client pubblici OAuth. [3]
- 2018-06: L’IETF pubblica la RFC 8414, che definisce i metadati dei server di autorizzazione OAuth 2.0. [5]
- 2025-01: L’IETF pubblica la RFC 9700 (BCP 240), che stabilisce le migliori pratiche di sicurezza per OAuth 2.0 e aggiorna le RFC 6749, 6750 e 6819. [6]
- 2025-04: L’IETF pubblica la RFC 9728, che definisce i metadati delle risorse protette OAuth 2.0. [7]
- 2026-07-28: La versione 2026-07-28 della specifica del Model Context Protocol indica OAuth 2.1 e le RFC 9728, 8414, 8707 e 9207 per l’autorizzazione del trasporto basato su HTTP. [12]
- 2026-10-30: IETF Datatracker registra la revisione 17 dell’Internet-Draft di OAuth 2.1 (draft-ietf-oauth-v2-1-17), con scadenza il 4 maggio 2027 e dicembre 2026 come traguardo fissato dal gruppo di lavoro per sottoporla all’IESG. [8]

## Fonti

1. RFC 6749: The OAuth 2.0 Authorization Framework. Internet Engineering Task Force (IETF). pubblicato 2012-10. https://www.rfc-editor.org/rfc/rfc6749.txt (verificato 2026-11-23; tier 1: government or public registry)
2. RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage. Internet Engineering Task Force (IETF). pubblicato 2012-10. https://www.rfc-editor.org/rfc/rfc6750.txt (verificato 2026-11-23; tier 1: government or public registry)
3. RFC 7636: Proof Key for Code Exchange by OAuth Public Clients. Internet Engineering Task Force (IETF). pubblicato 2015-09. https://www.rfc-editor.org/rfc/rfc7636.txt (verificato 2026-11-23; tier 1: government or public registry)
4. RFC 5849: The OAuth 1.0 Protocol. Internet Engineering Task Force (IETF). pubblicato 2010-04. https://www.rfc-editor.org/rfc/rfc5849.txt (verificato 2026-11-23; tier 1: government or public registry)
5. RFC 8414: OAuth 2.0 Authorization Server Metadata. Internet Engineering Task Force (IETF). pubblicato 2018-06. https://www.rfc-editor.org/rfc/rfc8414.txt (verificato 2026-11-23; tier 1: government or public registry)
6. RFC 9700: Best Current Practice for OAuth 2.0 Security. Internet Engineering Task Force (IETF). pubblicato 2025-01. https://www.rfc-editor.org/rfc/rfc9700.txt (verificato 2026-11-23; tier 1: government or public registry)
7. RFC 9728: OAuth 2.0 Protected Resource Metadata. Internet Engineering Task Force (IETF). pubblicato 2025-04. https://www.rfc-editor.org/rfc/rfc9728.txt (verificato 2026-11-23; tier 1: government or public registry)
8. draft-ietf-oauth-v2-1-17 - The OAuth 2.1 Authorization Framework. Internet Engineering Task Force (IETF). pubblicato 2026-10-30. https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/ (verificato 2026-11-23; tier 1: government or public registry)
9. OAuth 2.0 - OAuth. OAuth Community Site. https://oauth.net/2/ (verificato 2026-11-23; tier 3: official site)
10. OAuth 2.1. OAuth Community Site. https://oauth.net/2.1/ (verificato 2026-11-23; tier 3: official site)
11. How OpenID Connect Works - OpenID Foundation. OpenID Foundation. pubblicato 2023-02-14. https://openid.net/developers/how-connect-works/ (verificato 2026-11-23; tier 3: official site)
12. Authorization - Model Context Protocol. Model Context Protocol project. pubblicato 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "OAuth." Versione 3c8a023d, 2026-11-23. https://mimirwiki.com/it/wiki/oauth
