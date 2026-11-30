---
title: "IndexNow"
subtitle: "Protocollo HTTP aperto con cui i siti web segnalano ai motori di ricerca l'aggiunta, l'aggiornamento e l'eliminazione di URL"
canonical_url: https://mimirwiki.com/it/wiki/indexnow
language: it
page_class: anchor
revision_sha256: 0689ffb6991683a58fa6ffa5b93b41953982c358ec6553d27418168d382a70c9
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/it/wiki/indexnow.md
  txt: https://mimirwiki.com/it/wiki/indexnow.txt
  json: https://mimirwiki.com/it/wiki/indexnow.json
  jsonld: https://mimirwiki.com/it/wiki/indexnow.jsonld
translations:
  en: https://mimirwiki.com/wiki/indexnow
  ko: https://mimirwiki.com/ko/wiki/indexnow
  ja: https://mimirwiki.com/ja/wiki/indexnow
  zh: https://mimirwiki.com/zh/wiki/indexnow
  es: https://mimirwiki.com/es/wiki/indexnow
  de: https://mimirwiki.com/de/wiki/indexnow
  fr: https://mimirwiki.com/fr/wiki/indexnow
  pt: https://mimirwiki.com/pt/wiki/indexnow
  ru: https://mimirwiki.com/ru/wiki/indexnow
  hi: https://mimirwiki.com/hi/wiki/indexnow
  ar: https://mimirwiki.com/ar/wiki/indexnow
---

# IndexNow

> IndexNow è un protocollo HTTP aperto lanciato da Microsoft Bing e Yandex nell'ottobre 2021 per segnalare ai motori di ricerca URL aggiunti, aggiornati o eliminati. I siti verificano la titolarità del dominio ospitando un file di testo con una chiave. Al 23 novembre 2026 possono inviare un URL tramite GET o fino a 10.000 tramite POST. Ogni endpoint aderente condivide gli URL ricevuti con tutti gli altri.

IndexNow è un protocollo di notifica HTTP aperto che consente ai proprietari di siti web di informare i motori di ricerca aderenti quando vengono aggiunti, aggiornati o eliminati URL su un host. Microsoft Bing e Yandex hanno annunciato il protocollo il 18 ottobre 2021. La specifica pubblicata su IndexNow.org è distribuita con licenza Creative Commons Attribuzione-Condividi allo stesso modo 4.0 dagli sponsor Microsoft Corporation, Yandex N.V. e Seznam.cz, a.s. Per verificare la titolarità del dominio, il sito ospita un file di testo UTF-8 contenente una chiave. Può quindi inviare a qualsiasi endpoint aderente una richiesta HTTP GET per un singolo URL o una richiesta POST con un massimo di 10.000 URL in formato JSON. L'endpoint condivide gli URL ricevuti con tutti gli altri motori di ricerca aderenti. Al 23 novembre 2026, il registro ufficiale indexnow.org/searchengines.json elenca sette endpoint aderenti: Bing, Yandex, Seznam, Naver, Yep, Internet Archive e Amazonbot.

**Noto anche come:** Protocollo IndexNow, API IndexNow, IndexNow.org

## Fatti chiave

- **Data di lancio:** 2021-10-18 [6]
- **Ideatori:** Microsoft Bing e Yandex [6]
- **Licenza della specifica:** Creative Commons Attribuzione-Condividi allo stesso modo 4.0 (CC BY-SA 4.0) (al 2026-11-23) [5]
- **Limite di invio per richiesta:** Fino a 10.000 URL per richiesta HTTP POST (al 2026-11-23) [2]
- **Endpoint registrati:** 7 in searchengines.json (Bing, Yandex, Seznam, Naver, Yep, Internet Archive, Amazonbot) (al 2026-11-23) [4]

## Dati essenziali

- **Tipo:** Protocollo HTTP aperto per la notifica di URL [1]
- **Data di lancio:** 2021-10-18 [6]
- **Ideatori:** Microsoft Bing e Yandex [6]
- **Sponsor della specifica:** Microsoft Corporation, Yandex N.V. e Seznam.cz, a.s. (al 2026-11-23) [5]
- **Licenza:** Creative Commons Attribuzione-Condividi allo stesso modo 4.0 (CC BY-SA 4.0) (al 2026-11-23) [5]
- **Metodi di invio:** HTTP GET (1 URL) e HTTP POST in formato JSON (fino a 10.000 URL) (al 2026-11-23) [2]
- **Endpoint globale:** https://api.indexnow.org/indexnow (al 2026-11-23) [3]
- **Metodo di verifica:** File di testo UTF-8 ospitato sul sito e contenente una chiave di 8-128 caratteri (al 2026-11-23) [2]
- **Standard di codifica degli URI:** RFC 3986 [2]
- **Motori di ricerca registrati:** 7 voci in searchengines.json (Bing, Yandex, Seznam, Naver, Yep, Internet Archive, Amazonbot) (al 2026-11-23) [4]
- **Costo:** Gratuito (al 2026-11-23) [8]

## Cos'è IndexNow e come è nato

IndexNow è un protocollo HTTP aperto e gratuito che consente ai proprietari di siti web di segnalare ai motori di ricerca e ai crawler web aderenti l'aggiunta, l'aggiornamento o l'eliminazione di URL sul sito.[1][8] In assenza di notifiche push, i motori di ricerca rilevano le modifiche tramite scansioni periodiche. Il rilevamento può richiedere giorni o settimane, perché i crawler non tornano spesso su tutti gli URL.[1][6] Una notifica inviata quando cambia un contenuto consente ai motori di ricerca di dare priorità alla scansione degli URL interessati e di limitare le scansioni esplorative delle pagine rimaste invariate, riducendo il carico sui server.[1][6][8]

Microsoft Bing e Yandex hanno annunciato IndexNow il 18 ottobre 2021.[6] Secondo le Condizioni di servizio di IndexNow.org consultate il 23 novembre 2026, gli sponsor di IndexNow.org sono Microsoft Corporation, Yandex N.V. e Seznam.cz, a.s.[5] Gli sponsor concedono in licenza i diritti d'autore di cui sono titolari sulla specifica del protocollo pubblicata su IndexNow.org secondo i termini della licenza Creative Commons Attribuzione-Condividi allo stesso modo 4.0 (CC BY-SA 4.0), senza concedere altri diritti di proprietà intellettuale. Le Condizioni di servizio sono disciplinate dalle leggi dello Stato della California.[1][5]

Un requisito fondamentale di IndexNow è la condivisione tra motori di ricerca. I motori che adottano il protocollo accettano che ogni URL inviato a un endpoint aderente venga condiviso automaticamente con tutti gli altri motori di ricerca aderenti.[2][3][6] I proprietari dei siti inviano quindi ciascuna notifica relativa a un URL a un solo endpoint aderente.[3]

## Metodi di invio di IndexNow e codici di stato HTTP

IndexNow supporta due metodi di invio HTTP per segnalare ai motori di ricerca URL aggiunti, aggiornati o eliminati: richieste HTTP GET per un singolo URL e richieste HTTP POST con un corpo JSON per più URL.[2] Entrambi i metodi possono essere usati da qualsiasi client HTTP, browser, script o utilità da riga di comando come `curl` o `wget`.[2][3]

Per inviare un singolo URL tramite HTTP GET, il sito invia una richiesta a `https://<searchengine>/indexnow?url={url-changed}&key={your-key}`. Il parametro facoltativo `keyLocation` indica la posizione del file della chiave quando si trova fuori dalla directory radice del sito.[2][3] Gli URL inviati devono usare la codifica percentuale prevista da RFC 3986, ad esempio `%3A` per `:`, `%2F` per `/`, `%3F` per `?`, `%3D` per `=` e `%26` per `&`.[2][3]

Per inviare più URL in una sola richiesta, il sito invia una richiesta `HTTP POST` a `/indexnow` con l'intestazione `Content-Type: application/json; charset=utf-8` e un corpo JSON contenente `host`, `key`, `urlList` e, facoltativamente, `keyLocation`.[2][3] Al 23 novembre 2026, ogni richiesta POST accetta fino a 10.000 URL e può includere sia URL `http` sia URL `https` per lo stesso host.[2][3] Se il corpo della richiesta contiene più di 10.000 URL, la richiesta può fallire o ricevere una risposta HTTP 422.[3] I siti possono anche inviare URL con reindirizzamento (HTTP 301, HTTP 302 o meta refresh) e URL eliminati che restituiscono HTTP 404 o HTTP 410, affinché i motori di ricerca aggiornino o rimuovano le voci obsolete.[3]

Al 23 novembre 2026, IndexNow.org documenta sei codici di risposta HTTP per le richieste di invio.[2][3][7]

| Codice HTTP | Stato | Significato documentato |
| --- | --- | --- |
| 200 | OK | Invio di un URL o di un gruppo di URL riuscito. Conferma soltanto la ricezione |
| 202 | Accepted | URL ricevuto, in attesa della verifica della titolarità tramite la chiave (comune alla prima richiesta) |
| 400 | Bad Request | Formato della richiesta non valido |
| 403 | Forbidden | Chiave non valida, ad esempio perché il file della chiave manca o non contiene la chiave |
| 422 | Unprocessable Entity | Gli URL non appartengono all'host, la chiave non rispetta le regole dello schema o il corpo della richiesta supera i limiti |
| 429 | Too Many Requests | Frequenza delle richieste giudicata eccessiva o segnalata come possibile spam |

## Regole per la chiave API di IndexNow e verifica della titolarità del dominio

IndexNow richiede ai proprietari dei siti che inviano URL manualmente di dimostrare la titolarità dell'host interessato ospitandovi un file di testo con codifica UTF-8 contenente la chiave.[2][3] Al 23 novembre 2026, la chiave deve essere lunga da 8 a 128 caratteri e contenere soltanto lettere ASCII minuscole (`a-z`), lettere ASCII maiuscole (`A-Z`), cifre (`0-9`) e trattini (`-`).[2][3] La documentazione di IndexNow li definisce caratteri esadecimali e ammette esplicitamente `a-z`, `A-Z`, `0-9` e `-`.[2] Le chiavi possono essere create con un generatore di GUID o UUID, con strumenti da riga di comando o con generatori online come quello disponibile in Bing Webmaster Tools.[3][6][7]

IndexNow prevede due modalità per ospitare il file della chiave ai fini della verifica.[2]

- Opzione 1 (directory radice): collocare nella directory radice dell'host un file UTF-8 denominato `{your-key}.txt`, ad esempio all'indirizzo `https://www.example.com/{your-key}.txt`, che contenga soltanto la stringa della chiave.[2][3] La specifica indica l'opzione 1 come configurazione preferita. Questa opzione copre tutti gli URL dell'host.[2][3]
- Opzione 2 (sottodirectory): ospitare uno o più file di testo UTF-8 contenenti le chiavi in directory pubblicamente accessibili sullo stesso host, senza necessità di autenticarsi, e indicare l'URL del file in ogni invio tramite il parametro di query `keyLocation` (GET) o l'omonimo campo JSON (POST).[2][3] Con l'opzione 2, la directory del file determina quali URL sono validi. Ad esempio, un file all'indirizzo `http://example.com/catalog/key12457EDd.txt` copre gli URL che iniziano con `http://example.com/catalog/`, mentre quelli sotto `http://example.com/help/` o `http://example.com/image/` non sono validi per quella chiave.[2]

Quando un sito invia degli URL, i motori di ricerca aderenti accedono al file della chiave per verificare la titolarità dell'host e continuano a riconoscere la chiave finché il proprietario non la cambia.[2] Per sostituire una chiave API senza interruzioni di servizio, il proprietario del sito sostituisce il file esistente con un nuovo file `{key}.txt` e inizia a inviare URL con la nuova chiave, che viene così verificata automaticamente.[3] I siti che usano un sistema di gestione dei contenuti, un fornitore di hosting o una CDN che gestisce nativamente gli invii a IndexNow non devono creare manualmente un file della chiave.[3]

## Motori di ricerca aderenti a IndexNow e relativi endpoint

IndexNow pubblica all'indirizzo `https://www.indexnow.org/searchengines.json` un registro JSON leggibile dalle macchine dei motori di ricerca e dei crawler aderenti.[4] Al 23 novembre 2026, `searchengines.json` elenca sette partecipanti, ciascuno associato a un endpoint `meta.json`.[4] Alla stessa data, la pagina iniziale di IndexNow.org indica cinque motori di ricerca che supportano il protocollo (Microsoft Bing, Naver, Seznam.cz, Yandex e Yep), mentre le FAQ di IndexNow elencano gli endpoint di invio di sei servizi, oltre all'endpoint globale `https://api.indexnow.org/indexnow`.[1][3]

| Chiave nel registro (`searchengines.json`) | URL dei metadati (`searchengines.json`) | Endpoint di invio (`indexnow.org/faq`) |
| --- | --- | --- |
| `bing` | `https://www.bing.com/indexnow/meta.json` | `https://www.bing.com/indexnow` |
| `yandex` | `https://www.yandex.com/indexnow/meta.json` | `https://yandex.com/indexnow` |
| `seznam` | `https://search.seznam.cz/indexnow/meta.json` | `https://search.seznam.cz/indexnow` |
| `naver` | `https://searchadvisor.naver.com/indexnow/meta.json` | `https://searchadvisor.naver.com/indexnow` |
| `yep` | `https://indexnow.yep.com/indexnow/meta.json` | `https://indexnow.yep.com/indexnow` |
| `internetarchive` | `https://web-static.archive.org/indexnow/meta.json` | Assente dall'elenco degli endpoint nelle FAQ |
| `amazonbot` | `https://indexnow.amazonbot.amazon/indexnow/meta.json` | `https://indexnow.amazonbot.amazon/indexnow` |

Il 19 maggio 2025, Fabrice Canel e Krishna Madhavan, Principal Product Manager di Microsoft AI Bing, hanno annunciato sul blog Bing Webmaster che Amazon prevedeva di iniziare ad adottare IndexNow a metà giugno 2025 per rilevare le modifiche ai contenuti web e ridurre le scansioni superflue.[9] Al 23 novembre 2026, l'endpoint Amazon `amazonbot` compare sia in `searchengines.json` sia nelle FAQ di IndexNow.[3][4]

Secondo i requisiti pubblicati su IndexNow.org, un motore di ricerca che aderisce a IndexNow deve condividere automaticamente gli URL ricevuti con tutti gli altri motori aderenti, avere una presenza rilevante in almeno un mercato oppure essere strettamente legato al mercato della ricerca online, e contribuire in misura significativa all'invio di URL.[2]

## Integrazioni di IndexNow con CMS, plugin e Cloudflare Crawler Hints

IndexNow è integrato in sistemi di gestione dei contenuti (CMS), plugin SEO di terze parti e [reti di distribuzione dei contenuti](https://mimirwiki.com/it/wiki/content-delivery-network) (CDN), così che i siti possano inviare automaticamente notifiche sulle modifiche agli URL.[3][7]

Il 30 novembre 2021, [Cloudflare](https://mimirwiki.com/it/wiki/cloudflare) ha collaborato con Microsoft Bing e Yandex per aggiungere il supporto di IndexNow a Cloudflare Crawler Hints e ha reso Crawler Hints disponibile gratuitamente a tutti i propri clienti.[10] I clienti di Cloudflare attivano l'integrazione tramite un'unica impostazione nella sezione Configuration della scheda Cache del pannello di controllo. Una volta attivata, Cloudflare invia automaticamente notifiche tramite IndexNow quando cambiano i contenuti del sito.[10] Nell'annuncio del 30 novembre 2021, Cloudflare ha riferito che circa il 45% del traffico Internet proveniva da crawler web e bot. Ha inoltre riferito che, secondo uno studio di un anno sul traffico dei principali crawler dei motori di ricerca, il 53% delle visite dei crawler riguardava pagine rimaste invariate dalla visita precedente.[10] Entro quella data, oltre 60.000 siti web distinti su Cloudflare avevano attivato Crawler Hints e inviato a Bing circa un miliardo di segnalazioni di modifiche.[10] Al 23 novembre 2026, sia IndexNow.org sia Bing Webmaster Tools indicano Cloudflare Crawler Hints come integrazione nativa per CDN. Anche l'annuncio di lancio dell'ottobre 2021 indicava che Akamai prevedeva di integrare IndexNow.[3][6][7]

Al 23 novembre 2026, IndexNow.org e Bing Webmaster Tools elencano 16 piattaforme CMS che integrano IndexNow nativamente o lo supportano tramite plugin ed estensioni: WordPress, Shopify, Wix, GoDaddy, Duda, XenForo, Milestone, Joomla!, Drupal, Bitrix24, PrestaShop, MODX, Shopware, OpenCart, Typo3 e Umbraco.[3][7] Tra i plugin di terze parti elencati da Bing Webmaster Tools figurano il plugin IndexNow, Yoast, RankMath, AIOSEO e SEOPress per WordPress, InstaIndex per Shopify, Aimy Sitemap PRO e JSitemap per Joomla!, e ReIndex e TurboIndex per Bitrix24.[7]

Al lancio, nell'ottobre 2021, Microsoft Bing ha pubblicato codice open source per agevolare l'adozione di IndexNow da parte di WordPress e di altre piattaforme CMS. Ha inoltre riferito che Wix, Duda, Botify, Oncrawl, Onely e Yext prevedevano di integrarlo e che grandi siti web che utilizzavano l'API di Bing Webmaster per l'invio di URL, tra cui eBay, LinkedIn, MSN, GitHub e Bizapedia, prevedevano di passare a IndexNow.[6] Il 19 maggio 2025, Microsoft Bing ha riferito che Shopify e Milestone Inc., fornitore di servizi di marketing digitale e di CMS, avevano integrato IndexNow.[9] I proprietari dei siti possono verificare la ricezione degli URL inviati tramite il portale Bing Webmaster Tools.[7]

## Limiti di IndexNow, servizi non aderenti e rapporto con le sitemap

IndexNow è un meccanismo facoltativo di notifica degli URL. La sua portata dipende dall'adesione dei motori di ricerca, dalle quote di scansione, dai limiti di invio e dalle condizioni stabilite dagli sponsor.[2][3][4][5][7]

L'adesione a IndexNow è riservata ai servizi registrati nel protocollo. Al 23 novembre 2026, `indexnow.org/searchengines.json` elenca sette endpoint aderenti: Bing, Yandex, Seznam, Naver, Yep, Internet Archive e Amazonbot.[4] Poiché la condivisione automatica degli URL avviene soltanto tra i motori di ricerca aderenti, quelli che non figurano nel registro non ricevono notifiche tramite il protocollo IndexNow.[2][4] Secondo le Condizioni di servizio di IndexNow.org, ciascuno sponsor si riserva il diritto di modificare la specifica senza preavviso e di usare o cessare di usare IndexNow in qualsiasi momento su qualunque prodotto o servizio. Gli sponsor non sono tenuti a leggere o indicizzare gli URL inviati.[5]

Una risposta HTTP `200` da un endpoint IndexNow conferma soltanto che l'endpoint ha ricevuto l'URL o l'elenco di URL inviato.[2] Sia le FAQ di IndexNow sia Bing Webmaster Tools precisano che l'invio di un URL non ne garantisce la scansione o l'indicizzazione.[3][7] I motori di ricerca valutano ciascun URL inviato secondo le proprie quote di scansione, i propri criteri di pianificazione e segnali di qualità. Ogni scansione avviata tramite IndexNow viene conteggiata nella quota di scansione del sito.[3][7]

IndexNow impone anche limiti al numero di URL per richiesta e alla frequenza degli invii. Al 23 novembre 2026, una singola richiesta POST può contenere al massimo 10.000 URL. Invii eccessivi o ripetitivi possono far scattare il limite di frequenza e produrre una risposta HTTP `429`.[2][3] Le FAQ di IndexNow consigliano di segnalare soltanto modifiche sostanziali ai contenuti, di attendere almeno 5 minuti prima di inviare nuovamente lo stesso URL e di segnalare in modo incrementale i contenuti generati dagli utenti, come recensioni, commenti o messaggi nei forum. Ad esempio, si può inviare ogni recensione dalla prima alla ventesima, poi una ogni cinque fino alla centesima e una ogni dieci fino alla millesima.[3]

IndexNow è progettato per integrare le [sitemap XML](https://mimirwiki.com/it/wiki/sitemaps) e si applica agli URL aggiunti, aggiornati o eliminati dopo l'attivazione del protocollo sul sito.[3][7] Le FAQ di IndexNow raccomandano di evitare l'invio retroattivo di modifiche precedenti o l'invio di un intero sito in una sola volta, salvo in occasione di interventi importanti come una migrazione o una riprogettazione. Raccomandano inoltre di mantenere aggiornate le sitemap XML con date e orari di ultima modifica accurati nel campo `lastmod`, per fornire un inventario completo degli URL e favorire la scoperta delle pagine aggiornate di rado.[3]

## Domande frequenti

### Cos'è IndexNow?

IndexNow è un protocollo HTTP aperto e gratuito, lanciato da Microsoft Bing e Yandex il 18 ottobre 2021. Consente ai proprietari di siti web di segnalare ai motori di ricerca aderenti quando vengono aggiunti, aggiornati o eliminati URL. L'invio di un URL a un endpoint aderente condivide automaticamente la notifica con tutti gli altri motori di ricerca aderenti. [1][2][6][8]

### Quali motori di ricerca aderiscono a IndexNow?

Al 23 novembre 2026, il registro ufficiale indexnow.org/searchengines.json elenca sette endpoint aderenti: Bing, Yandex, Seznam, Naver, Yep, Internet Archive e Amazonbot. I motori di ricerca che non figurano nel registro non ricevono notifiche sugli URL tramite IndexNow. [2][4]

### Quanti URL si possono inviare in una singola richiesta IndexNow?

Al 23 novembre 2026, IndexNow consente di inviare un URL per richiesta HTTP GET oppure fino a 10.000 URL in una singola richiesta HTTP POST con corpo JSON codificato in UTF-8. L'invio di più di 10.000 URL nel corpo di una richiesta POST può causare il fallimento della richiesta o produrre una risposta HTTP 422 (Unprocessable Entity). [2][3]

### Come verifica IndexNow la titolarità di un sito web?

Per la configurazione manuale, il proprietario del sito crea una chiave API da 8 a 128 caratteri (a-z, A-Z, 0-9 e trattini) e la ospita in un file di testo UTF-8 denominato {your-key}.txt nella directory radice del sito. Il file può anche essere ospitato in una sottodirectory pubblicamente accessibile, purché il suo URL sia indicato nel parametro keyLocation. In tal caso sono validi soltanto gli URL sotto quella directory. [2][3]

### Una risposta HTTP 200 di IndexNow garantisce la scansione o l'indicizzazione?

No. Una risposta HTTP 200 conferma soltanto che il motore di ricerca ha ricevuto l'URL o il gruppo di URL inviato. I motori di ricerca continuano ad applicare le proprie quote di scansione, i propri criteri di pianificazione e segnali di qualità. Ogni scansione risultante viene conteggiata nella quota del sito. [2][3][7]

### IndexNow sostituisce le sitemap XML?

No. La documentazione di IndexNow indica che i siti dovrebbero usare il protocollo insieme alle sitemap XML. IndexNow segnala ai motori di ricerca le aggiunte, gli aggiornamenti e le eliminazioni recenti di URL. Le sitemap XML con i valori lastmod forniscono un inventario completo del sito e aiutano a individuare le pagine meno recenti o aggiornate di rado. [3]

## Frasi citabili

- Microsoft Bing e Yandex hanno annunciato il protocollo IndexNow il 18 ottobre 2021. [6]
- La specifica del protocollo IndexNow pubblicata su IndexNow.org è distribuita con licenza Creative Commons Attribuzione-Condividi allo stesso modo 4.0 dagli sponsor Microsoft Corporation, Yandex N.V. e Seznam.cz, a.s. [5]
- Al 23 novembre 2026, IndexNow accetta fino a 10.000 URL in una singola richiesta HTTP POST con corpo JSON. [2][3]
- Al 23 novembre 2026, una chiave API di IndexNow deve essere lunga da 8 a 128 caratteri e può contenere lettere minuscole, lettere maiuscole, cifre e trattini. [2][3]
- Al 23 novembre 2026, indexnow.org/searchengines.json elenca sette endpoint aderenti: Bing, Yandex, Seznam, Naver, Yep, Internet Archive e Amazonbot. [4]
- Il 30 novembre 2021, Cloudflare ha annunciato il supporto di IndexNow in Crawler Hints e ha reso Crawler Hints disponibile gratuitamente a tutti i propri clienti. [10]
- Una risposta HTTP 200 da un endpoint IndexNow conferma soltanto la ricezione degli URL inviati e non ne garantisce la scansione o l'indicizzazione. [2][3][7]

## Cronologia

- 2021-10-18: Microsoft Bing e Yandex annunciano IndexNow, il protocollo per la notifica di URL. [6]
- 2021-11-30: Cloudflare aggiunge il supporto di IndexNow a Crawler Hints e rende Crawler Hints disponibile gratuitamente a tutti i propri clienti. [10]
- 2025-05-19: Microsoft Bing riferisce che Shopify e Milestone Inc. supportano IndexNow e annuncia che Amazon prevede di iniziare ad adottarlo a metà giugno 2025. [9]

## Fonti

1. Home | IndexNow.org. IndexNow. https://www.indexnow.org/ (verificato 2026-11-23; tier 3: official site)
2. Documentation | IndexNow.org. IndexNow. https://www.indexnow.org/documentation (verificato 2026-11-23; tier 3: official site)
3. FAQ | IndexNow.org. IndexNow. https://www.indexnow.org/faq (verificato 2026-11-23; tier 3: official site)
4. IndexNow Participating Search Engines JSON. IndexNow. https://www.indexnow.org/searchengines.json (verificato 2026-11-23; tier 3: official site)
5. Terms | IndexNow.org. IndexNow. https://www.indexnow.org/terms (verificato 2026-11-23; tier 3: official site)
6. IndexNow – Instantly Index your web content in Search Engines |.... Microsoft Bing Webmaster Blog. pubblicato 2021-10-18. https://blogs.bing.com/webmaster/2021/10/IndexNow-Instantly-Index-your-web-content-in-Search-Engines/ (verificato 2026-11-23; tier 3: official site)
7. How to add IndexNow to your website | Bing Webmaster Tools. Microsoft Bing. https://www.bing.com/indexnow/getstarted (verificato 2026-11-23; tier 3: official site)
8. Why IndexNow | Bing Webmaster Tools. Microsoft Bing. https://www.bing.com/indexnow (verificato 2026-11-23; tier 3: official site)
9. IndexNow Drives Smarter and Faster Content Discovery | Bing.... Microsoft Bing Webmaster Blog. pubblicato 2025-05-19. https://blogs.bing.com/webmaster/2025/5/IndexNow-Drives-Smarter-and-Faster-Content-Discovery/ (verificato 2026-11-23; tier 3: official site)
10. Cloudflare Supports IndexNow via one-click Integration | Bing.... Microsoft Bing Webmaster Blog. pubblicato 2021-11-30. https://blogs.bing.com/webmaster/2021/11/Cloudflare-Supports-IndexNow-via-one-click-Integration/ (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "IndexNow." Versione 0689ffb6, 2026-11-23. https://mimirwiki.com/it/wiki/indexnow
