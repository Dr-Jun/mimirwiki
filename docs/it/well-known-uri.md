---
title: "URI noti (Well-Known URIs)"
subtitle: "Standard IETF che riserva il prefisso di percorso /.well-known/ ai metadati dell'intera origine e all'individuazione dei servizi"
canonical_url: https://mimirwiki.com/it/wiki/well-known-uri
language: it
page_class: anchor
revision_sha256: 274172f3c957b2578004117953de2c7bfc8c3af2928ca254c7b662b658ba2763
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/it/wiki/well-known-uri.md
  txt: https://mimirwiki.com/it/wiki/well-known-uri.txt
  json: https://mimirwiki.com/it/wiki/well-known-uri.json
  jsonld: https://mimirwiki.com/it/wiki/well-known-uri.jsonld
translations:
  en: https://mimirwiki.com/wiki/well-known-uri
  ko: https://mimirwiki.com/ko/wiki/well-known-uri
  ja: https://mimirwiki.com/ja/wiki/well-known-uri
  zh: https://mimirwiki.com/zh/wiki/well-known-uri
  es: https://mimirwiki.com/es/wiki/well-known-uri
  de: https://mimirwiki.com/de/wiki/well-known-uri
  fr: https://mimirwiki.com/fr/wiki/well-known-uri
  pt: https://mimirwiki.com/pt/wiki/well-known-uri
  ru: https://mimirwiki.com/ru/wiki/well-known-uri
  hi: https://mimirwiki.com/hi/wiki/well-known-uri
  ar: https://mimirwiki.com/ar/wiki/well-known-uri
---

# URI noti (Well-Known URIs)

> Gli URI noti iniziano con /.well-known/ e servono a individuare servizi e metadati validi per l'intera origine. L'RFC 8615 dell'IETF (maggio 2019) sostituisce l'RFC 5785 e si applica a HTTP, HTTPS, WS e WSS. La IANA gestisce il registro secondo la politica Specification Required. Tra i suffissi registrati figurano security.txt, acme-challenge e openid-configuration.

Gli URI noti (Well-Known URIs) sono identificatori uniformi di risorsa il cui percorso inizia con il prefisso riservato /.well-known/, negli schemi URI che ne prevedono esplicitamente il supporto, tra cui HTTP, HTTPS, WS e WSS. Pubblicata dall'Internet Engineering Task Force (IETF) nel maggio 2019 come RFC 8615, la specifica sostituisce l'RFC 5785 dell'aprile 2010 e definisce una posizione prevedibile per i metadati dell'intera origine e l'individuazione dei protocolli, evitando conflitti tra percorsi. L'Internet Assigned Numbers Authority (IANA) gestisce il registro Well-Known URIs secondo la politica Specification Required, con valutazione da parte di un esperto designato. Il registro elenca suffissi permanenti e provvisori, tra cui security.txt, acme-challenge, oauth-authorization-server, oauth-protected-resource e openid-configuration. Gli URI noti si collocano esclusivamente alla radice della gerarchia dei percorsi di un'origine. Ogni applicazione ne definisce il formato, i tipi di media e l'ambito dei metadati.

**Noto anche come:** /.well-known/, Identificatori uniformi di risorsa noti (Well-Known Uniform Resource Identifiers), RFC 8615, RFC 5785, .well-known

## Fatti chiave

- **Specifica attuale:** RFC 8615 (maggio 2019, Standards Track) (al 2026-11-23) [1]
- **Prefisso di percorso riservato:** /.well-known/ alla radice dell'origine [1]
- **Specifica precedente:** RFC 5785 (aprile 2010, sostituita dall'RFC 8615) [2]
- **Registro:** Registro Well-Known URIs della IANA (creato il 2010-01-20, aggiornato il 2026-10-26) (al 2026-11-23) [3]
- **Politica di registrazione:** Specification Required (specifica obbligatoria), con valutazione da parte di un esperto designato (RFC 8126) [1]

## Dati essenziali

- **Tipo:** Standard Internet per un prefisso riservato nei percorsi degli URI [1]
- **Prefisso di percorso:** /.well-known/ [1]
- **Specifica attuale:** RFC 8615 (maggio 2019, Standards Track) (al 2026-11-23) [1]
- **Autore (RFC 8615):** Mark Nottingham [1]
- **Sostituisce:** RFC 5785 (aprile 2010, Mark Nottingham ed E. Hammer-Lahav) [2]
- **Aggiorna:** RFC 7230 e RFC 7595 [1]
- **Schemi URI supportati:** http, https, ws, wss e altri schemi che prevedono esplicitamente il supporto degli URI noti [1]
- **Registro:** Registro Well-Known URIs della IANA (iana.org/assignments/well-known-uris) [3]
- **Stato del registro:** Creato il 2010-01-20, aggiornato l'ultima volta il 2026-10-26 (al 2026-11-23) [3]
- **Politica di registrazione:** Specification Required (specifica obbligatoria) [3]
- **Esperto designato:** Mark Nottingham (al 2026-11-23) [3]
- **Sintassi del suffisso:** Regola segment-nz dell'RFC 3986 (senza carattere /) [1]

## Definizione di URI noti

Gli URI noti (Well-Known URIs) sono identificatori uniformi di risorsa il cui percorso inizia con `/.well-known/`, negli schemi URI che prevedono esplicitamente il supporto di queste posizioni riservate.[1] L'Internet Engineering Task Force (IETF) ha pubblicato nel maggio 2019 la specifica vigente della categoria Standards Track, l'RFC 8615, redatta da Mark Nottingham.[1] L'RFC 8615 sostituisce l'RFC 5785, pubblicata nell'aprile 2010 da Mark Nottingham ed E. Hammer-Lahav per istituire il prefisso di percorso `/.well-known/` e il relativo registro dell'Internet Assigned Numbers Authority (IANA).[1][2] L'RFC 8615 aggiorna inoltre l'RFC 7230 per riservare il prefisso negli URI `http` e `https` e l'RFC 7595 affinché il registro degli schemi URI della IANA indichi quali schemi supportano gli URI noti.[1]

Le applicazioni web devono spesso individuare, prima di inviare una richiesta, i metadati validi per l'intero sito di una determinata origine, come nel caso del [Robots Exclusion Protocol](https://mimirwiki.com/it/wiki/robots-txt) e della Platform for Privacy Preferences (P3P).[1][2] In questi casi, i meccanismi che forniscono metadati per singola risorsa, come i campi delle intestazioni HTTP o il metodo PROPFIND di WebDAV, possono aumentare la latenza percepita dal client o complicare la messa in opera.[1][2] HTTP funge anche da base per protocolli estranei al Web che devono individuare risorse su un host.[1] La scelta arbitraria di percorsi fissi alla radice del sito rischia di creare conflitti con i percorsi usati da altri protocolli e con le risorse create dall'origine, limitando il controllo dell'origine sul proprio spazio di URI.[1]

Riservare un unico prefisso, `/.well-known/`, isola i percorsi di individuazione definiti dai protocolli e impone alle specifiche di registrare i suffissi presso la IANA per evitare conflitti tra nomi.[1][2] Oltre che per `http` e `https`, l'RFC 8615 riserva `/.well-known/` per gli URI WebSocket (`ws`) e Secure WebSocket (`wss`), i cui schemi sono stati aggiornati dall'RFC 8307. Consente inoltre ad altri schemi di adottare gli URI noti se le rispettive definizioni lo prevedono esplicitamente.[1] L'RFC 5785 osservava che gli URI noti erano stati introdotti per rendere disponibili le politiche e i metadati dell'intero sito, direttamente o tramite collegamenti ad altri URI, quando più scambi di richieste e risposte o verifiche per singola risorsa risultano impraticabili. Il reperimento di informazioni a carattere generale e la gestione di ampi spazi di nomi URI esulano da questo scopo.[2]

## Sintassi e ambito di applicazione degli URI noti

Gli URI noti rispettano vincoli sintattici e strutturali precisi, definiti dall'RFC 8615.[1] Per un'applicazione che registra il suffisso `example` su `http://www.example.com/`, il corrispondente URI noto è `http://www.example.com/.well-known/example`.[1] Ogni suffisso registrato deve rispettare la regola sintattica `segment-nz` dell'RFC 3986, che vieta il carattere `/` all'interno del nome registrato.[1] L'RFC 8615 raccomanda di scegliere nomi specifici e scoraggia la registrazione di termini generici. Per esempio, indica `example-metadata` o `example.com-metadata` come preferibili a `metadata`.[1]

La registrazione deve rimandare a una specifica che definisca il formato, i tipi di media associati e gli schemi URI applicabili alla risorsa ottenuta accedendo all'URI.[1] Se la registrazione omette gli schemi URI, si intendono `http` e `https`.[1] Le applicazioni usano la porta predefinita dello schema, salvo che la specifica indichi espressamente una porta alternativa.[1] Le registrazioni possono inoltre definire la sintassi di ulteriori componenti del percorso, delle stringhe di query e degli identificatori di frammento, oppure il comportamento specifico del protocollo, come la gestione dei metodi HTTP.[1]

L'RFC 8615 lascia indefiniti il formato e il tipo di media del percorso base `/.well-known/`. I client non devono presumere che a quel percorso corrisponda una risorsa.[1] Gli URI noti sono ammessi esclusivamente alla radice della gerarchia dei percorsi di un URI. Per esempio, `/.well-known/example` soddisfa il requisito perché parte dalla radice, che esclude i percorsi annidati come `/foo/.well-known/example`.[1] L'RFC 8615 demanda alla specifica di ciascuna applicazione sia la determinazione del nome host sia l'ambito di validità dei metadati ottenuti dall'URI noto.[1]

## Registro Well-Known URIs della IANA e politica di registrazione

Prima di introdurre nuovi suffissi sotto `/.well-known/`, le applicazioni devono registrarli nel registro Well-Known URIs della IANA.[1] Istituito dall'RFC 5785 e creato il 2010-01-20, il registro è gestito dalla IANA, che coordina gli spazi di nomi dei parametri dei protocolli IETF in base a un contratto con l'ICANN, per evitare assegnazioni in conflitto e favorire l'interoperabilità.[2][3][8] Al 2026-11-23, la pagina del registro riporta il 2026-10-26 come data dell'ultimo aggiornamento, indica Mark Nottingham come esperto designato e rende disponibili i dati nei formati XML, HTML, TXT e CSV.[3]

Ai sensi dell'RFC 8615, le registrazioni seguono la politica Specification Required, definita dall'RFC 8126 (BCP 26, giugno 2017, che ha sostituito l'RFC 5226), e richiedono l'approvazione sulla base del parere di uno o più esperti designati.[1][3][8] Le richieste si presentano tramite l'interfaccia del registro IANA o scrivendo alla mailing list `wellknown-uri-review@ietf.org`.[1][3] Quando l'RFC 5785 ha istituito la procedura di valutazione, fissava un termine indicativo di 14 giorni per la valutazione da parte degli esperti designati e consentiva di sottoporre le richieste irrisolte all'Internet Engineering Steering Group (IESG), all'indirizzo `iesg@iesg.org`, dopo 21 giorni.[2]

L'RFC 8615 richiede che ogni domanda di registrazione includa quattro campi obbligatori e consente di aggiungere informazioni correlate.[1]

- **Suffisso URI**: il nome relativo a `/.well-known/`
- **Responsabile delle modifiche**: `IETF` per gli RFC della categoria Standards Track, oppure il soggetto responsabile per le altre specifiche
- **Documenti della specifica**: un riferimento alla specifica che definisce il suffisso, preferibilmente con un URI che consenta di consultarla
- **Stato**: `permanent` o `provisional`
- **Informazioni correlate** (facoltative): riferimenti a documenti aggiuntivi

L'RFC 8615 ha aggiunto la distinzione tra stati al modello a quattro campi originariamente definito nell'RFC 5785.[1][2] I valori definiti dagli RFC della categoria Standards Track e da altri standard aperti, ai sensi della sezione 7.1.1 dell'RFC 2026, ricevono lo stato `permanent`. Gli esperti possono assegnare lo stesso stato ad altri valori di cui sia stato accertato l'uso dopo aver consultato la comunità responsabile dello schema URI, di norma tramite la mailing list del gruppo di lavoro competente o `art@ietf.org`.[1] Le altre voci ricevono lo stato `provisional`. Gli esperti possono in seguito promuoverle a `permanent` in base alla loro adozione o, se risultano inutilizzate, rimuoverle dopo aver consultato la comunità.[1] Gli esperti o altri soggetti terzi possono inoltre registrare suffissi non ancora registrati ma ampiamente utilizzati, purché esista una specifica di riferimento.[1] Al 2026-10-26, la tabella del registro IANA contrassegna anche le voci dismesse come `deprecated` (tra cui `privacy-sandbox-attestations.json`, `related-website-set.json` e `tpcd`) o `obsoleted` (come `http-opportunistic` e `mud`).[3]

## Principali suffissi registrati per gli URI noti

Gli URI noti supportano la divulgazione delle vulnerabilità, l'emissione automatizzata di certificati, la pubblicazione di metadati su identità e autorizzazione e l'individuazione dei protocolli nell'ambito di standard di organismi come IETF, W3C, OpenID Foundation, OASIS ed ETSI.[3] Cinque suffissi permanenti del registro IANA riguardano la divulgazione delle vulnerabilità, l'automazione dei certificati e l'individuazione dei servizi di identità o autorizzazione.[3]

| Suffisso URI | Specifica di riferimento | Stato | Responsabile delle modifiche | Data di registrazione |
| --- | --- | --- | --- | --- |
| `openid-configuration` | OpenID Connect Discovery 1.0 | permanente | OpenID Foundation Artifact Binding Working Group | 2013-08-27 |
| `acme-challenge` | RFC 8555, sezione 8.3 | permanente | IETF | 2016-08-18 |
| `oauth-authorization-server` | RFC 8414, sezione 3 | permanente | IESG | 2018-03-27 |
| `security.txt` | RFC 9116 | permanente | IETF | 2021-07-13 |
| `oauth-protected-resource` | RFC 9728, sezione 3 | permanente | IETF | 2024-10-22 |

`security.txt`, specificato nell'RFC 9116 (categoria Informational, aprile 2022) da E. Foudil e Y. Shafranovich, definisce un file di testo semplice elaborabile automaticamente, in cui le organizzazioni pubblicano le proprie procedure di divulgazione delle vulnerabilità e i canali di segnalazione destinati ai ricercatori di sicurezza.[4] Il formato usa campi con coppie chiave-valore su singole righe (tra cui `Contact`, `Expires`, `Encryption`, `Canonical`, `Policy`, `Acknowledgments`, `Preferred-Languages` e `Hiring`), ammette commenti introdotti da `#` e raccomanda di abbinare al campo `Canonical` una firma OpenPGP su testo in chiaro (RFC 4880) per autenticare la posizione del file.[4]

`acme-challenge`, registrato in base all'RFC 8555 (Standards Track, marzo 2019), supporta la procedura di verifica tramite HTTP definita dal protocollo Automatic Certificate Management Environment (ACME).[3][5] ACME automatizza la verifica del controllo del dominio per i certificati X.509 con convalida del dominio (Domain Validation, DV), oltre all'emissione e alla revoca dei certificati tra autorità di certificazione e richiedenti, sostituendo le verifiche manuali ad hoc.[5]

Tre suffissi correlati servono a individuare le configurazioni di [OAuth](https://mimirwiki.com/it/wiki/oauth) 2.0 e OpenID Connect. `openid-configuration`, definito da OpenID Connect Discovery 1.0 (finalizzato nel febbraio 2014, con la seconda serie di correzioni pubblicata il 2023-12-15), rende disponibile un documento JSON con la configurazione di un provider OpenID e gli indirizzi degli endpoint OAuth 2.0, eventualmente dopo aver individuato l'emittente tramite WebFinger (RFC 7033).[3][9] `oauth-authorization-server`, specificato nell'RFC 8414 (Standards Track, giugno 2018), generalizza quel formato di metadati JSON per i server di autorizzazione OAuth 2.0 e pubblica campi come `issuer`, `authorization_endpoint`, `token_endpoint`, `jwks_uri`, `scopes_supported` e `response_types_supported` tramite HTTPS o all'interno di un JSON Web Token (JWT) firmato.[3][6] `oauth-protected-resource`, specificato nell'RFC 9728 (Standards Track, aprile 2025), fornisce un documento analogo di metadati JSON per le risorse protette OAuth 2.0 (con campi quali `resource`, `authorization_servers`, `jwks_uri`, `scopes_supported` e `bearer_methods_supported). L'indirizzo del documento si ricava in modo deterministico dall'identificatore di ciascuna risorsa. I server delle risorse possono inoltre comunicare gli URL dei metadati tramite l'intestazione `WWW-Authenticate`.[3][7]

Al 2026-10-26, il registro IANA comprende anche voci permanenti quali `webfinger` (RFC 7033), `caldav` e `carddav` (RFC 6764), `host-meta` e `host-meta.json` (RFC 6415), `assetlinks.json` (Google Inc.), `pki-validation` (CA/Browser Forum), `mta-sts.txt` (RFC 8461), `jmap` (RFC 8620), `sbom` (RFC 9472), `api-catalog` (RFC 9727), `agent-card.json` (Linux Foundation) e `webauthn` (W3C), oltre a voci provvisorie come `gpc.json`, `change-password`, `did.json` e `tdmrep.json`.[3]

## Considerazioni di sicurezza per gli URI noti

Gli URI noti comportano implicazioni di sicurezza sia per chi progetta i protocolli sia per chi gestisce i server, perché le risorse sotto `/.well-known/` rappresentano di fatto un'intera origine.[1] L'RFC 8615 segnala rischi generali tra cui l'esposizione di dati sensibili, gli attacchi di negazione del servizio, gli errori di autenticazione del server e del client, gli attacchi di DNS rebinding e i casi in cui un accesso limitato al server consente a un aggressore di modificare il modo in cui vengono serviti gli URI noti.[1] I gestori dei server devono limitare l'accesso in scrittura alle posizioni riservate sia tramite la configurazione del server sia tramite i permessi del file system locale, in particolare sulle origini condivise da più soggetti.[1] L'RFC 8615 osserva anche che i sistemi operativi che nascondono le directory il cui nome inizia con un punto possono rendere meno visibili agli amministratori le modifiche non autorizzate all'interno di una directory `.well-known`.[1]

Per gli URI `http` e `https`, le risorse note sono accessibili ai browser web e condividono il perimetro di sicurezza dell'origine con i cookie (RFC 6265), Web Storage e gli script caricati da altri percorsi della stessa origine.[1] Un aggressore che sfrutta una vulnerabilità di cross-site scripting (XSS) in un'altra parte dell'origine può inviare richieste arbitrarie alle risorse note.[1] L'RFC 8615 elenca misure di mitigazione e buone pratiche per gli endpoint noti accessibili dai browser.[1]

- Cifrare le informazioni sensibili ed evitare di comprimere valori come token di autenticazione o password, per impedire che vengano dedotti analizzando la compressione tramite il browser
- Usare identificatori flessibili, come i nomi dei cookie, per evitare conflitti con altre applicazioni della stessa origine e impostare gli attributi `HttpOnly` e `Path` dei cookie
- Inviare `X-Content-Type-Options: nosniff`, imporre un tipo di media `Content-Type` specifico dell'applicazione e applicare le intestazioni `Content-Security-Policy` e `Referrer-Policy`

Le specifiche delle applicazioni devono definire esplicitamente sia le regole di individuazione sia l'ambito di validità dei metadati, per evitare ambiguità sui confini tra origini.[1] L'RFC 8615 avverte che applicare i metadati di `https://example.com/.well-known/example` a un altro host o a un'altra porta, per esempio `https://department.example.com`, `https://www.example.com` o `https://www.example.com:8000`, presuppone un legame amministrativo che potrebbe non esistere e può cedere il controllo a un aggressore.[1] Analogamente, usare un URI noto HTTPS su un host per inizializzare un servizio separato, come la posta elettronica, può generare un volume elevato di richieste HTTP indesiderate verso server web che non implementano l'URI, con un effetto simile a quello di un attacco di negazione del servizio.[1]

## Vincolo alla radice dell'origine e relazione con llms.txt

L'RFC 8615 vincola gli URI noti alla radice della gerarchia dei percorsi di un'origine, escludendo percorsi annidati come `/foo/.well-known/example`.[1] Questo vincolo a livello di origine è coerente con l'uso di file di individuazione validi per l'intero sito, come `/robots.txt` e `/sitemap.xml` (si veda [Sitemap](https://mimirwiki.com/it/wiki/sitemaps)), ma pone limiti pratici alle convenzioni che richiedono metadati per singola directory o la pubblicazione su host condivisi.[1][10]

La proposta [llms.txt](https://mimirwiki.com/it/wiki/llms-txt), pubblicata da Jeremy Howard il 2024-09-03 e aggiornata alla versione 2 il 2026-08-10, illustra questo compromesso architetturale.[10] La specifica prevede di collocare un file introduttivo in Markdown, denominato `llms.txt`, alla radice del sito (`/llms.txt`) o in qualunque sottopercorso, come `/docs/llms.txt`. Ogni file riguarda gli URL della propria directory e, quando sono presenti più file, gli agenti applicano quello più specifico.[10] Per l'individuazione automatica, llms.txt v2 raccomanda relazioni di collegamento standard (`rel="alternate"` con `type="text/markdown"` per le versioni Markdown delle pagine e `rel="describedby"` per il file `llms.txt` di riferimento), tramite elementi HTML `link` o intestazioni HTTP `Link`.[10]

Nel discutere gli standard esistenti, la specifica llms.txt mette esplicitamente a confronto il proprio modello basato sui sottopercorsi con gli URI noti dell'RFC 8615.[10] Poiché gli URI noti esistono solo alla radice dell'origine, chi controlla soltanto una sottodirectory su un host condiviso, come il sito di un progetto su GitHub Pages, può pubblicare file nella propria directory senza poter aggiungere voci nello spazio `/.well-known/` dell'host.[10] Funzionando come `index.html` a qualunque percorso, `llms.txt` permette a chiunque disponga dell'accesso in scrittura a un percorso di descrivere quella sezione specifica del sito. Una singola posizione alla radice dell'origine non permette di esprimere lo stesso ambito per singolo percorso.[10]

## Domande frequenti

### Che cosa sono gli URI noti?

Gli URI noti sono identificatori uniformi di risorsa con un percorso che inizia con /.well-known/, negli schemi URI che ne prevedono esplicitamente il supporto, come HTTP, HTTPS, WS e WSS. Definiti dall'RFC 8615 dell'IETF, offrono una posizione standard per i metadati dell'intera origine e l'individuazione dei servizi, evitando conflitti con lo spazio di URI dell'origine. [1]

### In che cosa differisce l'RFC 8615 dall'RFC 5785?

L'RFC 8615 (maggio 2019) sostituisce l'RFC 5785 (aprile 2010), aggiorna l'RFC 7230 per gli schemi http e https e aggiorna l'RFC 7595 affinché il registro degli schemi URI della IANA indichi quali schemi supportano gli URI noti. Introduce inoltre gli stati di registrazione permanente e provvisorio, esplicita il vincolo alla radice dell'origine e amplia le indicazioni di sicurezza sull'interazione con i browser, sull'ambito dei metadati e sulle directory nascoste. [1][2]

### Come si registrano nuovi suffissi per gli URI noti?

Le applicazioni devono registrare i nuovi suffissi nel registro Well-Known URIs della IANA secondo la politica Specification Required dell'RFC 8126, che prevede la valutazione da parte di un esperto designato. Le richieste si presentano tramite l'interfaccia del registro IANA o la mailing list wellknown-uri-review@ietf.org e devono includere il suffisso URI, il responsabile delle modifiche, il documento che definisce la specifica e lo stato permanente o provvisorio. [1][3][8]

### Quali sono alcuni dei principali suffissi registrati per gli URI noti?

Tra i suffissi permanenti del registro IANA figurano security.txt (RFC 9116) per la divulgazione delle vulnerabilità, acme-challenge (RFC 8555) per la convalida automatizzata del dominio durante l'emissione dei certificati, oauth-authorization-server (RFC 8414) e oauth-protected-resource (RFC 9728) per i metadati OAuth 2.0 e openid-configuration per OpenID Connect Discovery 1.0. [3][4][5][6][7][9]

### Si può collocare un URI noto in una sottodirectory come /app/.well-known/?

L'RFC 8615 ammette gli URI noti esclusivamente alla radice della gerarchia dei percorsi. /.well-known/example soddisfa il requisito, che esclude i percorsi annidati come /foo/.well-known/example. [1]

### Perché la proposta llms.txt colloca i file al di fuori di /.well-known/?

La specifica llms.txt osserva che l'RFC 8615 riserva gli URI noti alla radice dell'origine, impedendo a chi controlla soltanto una sottodirectory su un host condiviso come GitHub Pages di pubblicare sotto /.well-known/. Collocare llms.txt alla radice o in un sottopercorso consente a ogni file di descrivere la propria directory, come avviene con index.html. [1][10]

## Frasi citabili

- L'RFC 8615 dell'IETF, redatta da Mark Nottingham e pubblicata nel maggio 2019, definisce il prefisso di percorso /.well-known/ e sostituisce l'RFC 5785. [1][2]
- L'RFC 8615 riserva /.well-known/ negli URI HTTP, HTTPS, WS e WSS e aggiorna gli RFC 7230 e 7595. [1]
- Gli URI noti sono ammessi esclusivamente alla radice della gerarchia dei percorsi di un'origine. I suffissi registrati devono rispettare la sintassi segment-nz dell'RFC 3986, che esclude il carattere barra obliqua. [1]
- Il registro Well-Known URIs della IANA è stato creato il 2010-01-20 e segue la politica Specification Required dell'RFC 8126, con valutazione da parte di un esperto designato. [1][3][8]
- Al 2026-11-23, il registro Well-Known URIs della IANA riporta il 2026-10-26 come data dell'ultimo aggiornamento e indica Mark Nottingham come esperto designato. [3]
- Il suffisso security.txt (RFC 9116) è stato registrato come permanente il 2021-07-13 e il suffisso acme-challenge (RFC 8555, sezione 8.3) il 2016-08-18. [3][4][5]
- Il registro IANA riporta come permanenti i suffissi openid-configuration (2013-08-27), oauth-authorization-server (2018-03-27, RFC 8414) e oauth-protected-resource (2024-10-22, RFC 9728). [3][6][7][9]
- La proposta llms.txt omette il prefisso /.well-known/ perché gli URI noti esistono solo alla radice dell'origine e chi controlla soltanto un sottopercorso su un host condiviso non può pubblicarli. [1][10]

## Cronologia

- 2010-01-20: La IANA crea il registro Well-Known URIs. [3]
- 2010-04: L'IETF pubblica l'RFC 5785, redatta da Mark Nottingham ed E. Hammer-Lahav, che definisce il prefisso di percorso /.well-known/ e la procedura di registrazione. [2]
- 2013-08-27: Il suffisso openid-configuration viene registrato come permanente nel registro Well-Known URIs della IANA. [3][9]
- 2016-08-18: Il suffisso acme-challenge, usato da ACME per la convalida del dominio tramite HTTP, viene registrato come permanente nel registro IANA. [3][5]
- 2017-06: L'IETF pubblica l'RFC 8126 (BCP 26), che aggiorna il quadro delle politiche di registrazione della IANA, compresa Specification Required. [8]
- 2018-06: L'IETF pubblica l'RFC 8414 sui metadati dei server di autorizzazione OAuth 2.0, dopo la registrazione di oauth-authorization-server il 2018-03-27. [3][6]
- 2019-03: L'IETF pubblica l'RFC 8555, che specifica il protocollo Automatic Certificate Management Environment (ACME). [5]
- 2019-05: L'IETF pubblica l'RFC 8615, redatta da Mark Nottingham, che sostituisce l'RFC 5785 e aggiorna gli RFC 7230 e 7595. [1]
- 2022-04: L'IETF pubblica l'RFC 9116, che definisce il formato security.txt per la divulgazione delle vulnerabilità, dopo la registrazione di security.txt il 2021-07-13. [3][4]
- 2025-04: L'IETF pubblica l'RFC 9728 sui metadati delle risorse protette OAuth 2.0, dopo la registrazione di oauth-protected-resource il 2024-10-22. [3][7]
- 2026-10-26: La IANA registra quello che, al 2026-11-23, risulta essere l'ultimo aggiornamento del registro Well-Known URIs. [3]

## Fonti

1. RFC 8615: Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). pubblicato 2019-05. https://www.rfc-editor.org/rfc/rfc8615.txt (verificato 2026-11-23; tier 1: government or public registry)
2. RFC 5785: Defining Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). pubblicato 2010-04. https://www.rfc-editor.org/rfc/rfc5785.txt (verificato 2026-11-23; tier 1: government or public registry)
3. Well-Known URIs. Internet Assigned Numbers Authority (IANA). pubblicato 2026-10-26. https://www.iana.org/assignments/well-known-uris (verificato 2026-11-23; tier 1: government or public registry)
4. RFC 9116: A File Format to Aid in Security Vulnerability Disclosure. Internet Engineering Task Force (IETF). pubblicato 2022-04. https://www.rfc-editor.org/rfc/rfc9116.txt (verificato 2026-11-23; tier 1: government or public registry)
5. RFC 8555: Automatic Certificate Management Environment (ACME). Internet Engineering Task Force (IETF). pubblicato 2019-03. https://www.rfc-editor.org/rfc/rfc8555.txt (verificato 2026-11-23; tier 1: government or public registry)
6. RFC 8414: OAuth 2.0 Authorization Server Metadata. Internet Engineering Task Force (IETF). pubblicato 2018-06. https://www.rfc-editor.org/rfc/rfc8414.txt (verificato 2026-11-23; tier 1: government or public registry)
7. RFC 9728: OAuth 2.0 Protected Resource Metadata. Internet Engineering Task Force (IETF). pubblicato 2025-04. https://www.rfc-editor.org/rfc/rfc9728.txt (verificato 2026-11-23; tier 1: government or public registry)
8. RFC 8126: Guidelines for Writing an IANA Considerations Section in RFCs. Internet Engineering Task Force (IETF). pubblicato 2017-06. https://www.rfc-editor.org/rfc/rfc8126.txt (verificato 2026-11-23; tier 1: government or public registry)
9. Final: OpenID Connect Discovery 1.0 incorporating errata set 2. OpenID Foundation. pubblicato 2023-12-15. https://openid.net/specs/openid-connect-discovery-1_0.html (verificato 2026-11-23; tier 3: official site)
10. The /llms.txt file, v2 – llms-txt. llmstxt.org. pubblicato 2024-09-03. https://llmstxt.org/ (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "URI noti (Well-Known URIs)." Versione 274172f3, 2026-11-23. https://mimirwiki.com/it/wiki/well-known-uri
