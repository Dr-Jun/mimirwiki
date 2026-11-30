---
title: "Sitemaps"
subtitle: "Protocollo basato su XML per elencare gli URL e i metadati di un sito web destinati ai crawler dei motori di ricerca"
canonical_url: https://mimirwiki.com/it/wiki/sitemaps
language: it
page_class: anchor
revision_sha256: e62be739e8cd317939e285ca6ac08c557499da7a73d295bdca2c2eca98c21e5c
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/it/wiki/sitemaps.md
  txt: https://mimirwiki.com/it/wiki/sitemaps.txt
  json: https://mimirwiki.com/it/wiki/sitemaps.json
  jsonld: https://mimirwiki.com/it/wiki/sitemaps.jsonld
translations:
  en: https://mimirwiki.com/wiki/sitemaps
  ko: https://mimirwiki.com/ko/wiki/sitemaps
  ja: https://mimirwiki.com/ja/wiki/sitemaps
  zh: https://mimirwiki.com/zh/wiki/sitemaps
  es: https://mimirwiki.com/es/wiki/sitemaps
  de: https://mimirwiki.com/de/wiki/sitemaps
  fr: https://mimirwiki.com/fr/wiki/sitemaps
  pt: https://mimirwiki.com/pt/wiki/sitemaps
  ru: https://mimirwiki.com/ru/wiki/sitemaps
  hi: https://mimirwiki.com/hi/wiki/sitemaps
  ar: https://mimirwiki.com/ar/wiki/sitemaps
---

# Sitemaps

> Sitemaps è un protocollo XML sponsorizzato da Google, Yahoo e Microsoft che consente ai siti di segnalare ai motori di ricerca gli URL disponibili per la scansione e i relativi metadati. Al 23 novembre 2026, la versione 0.9 prevede un massimo di 50.000 voci e 50 MB senza compressione per ogni sitemap o file indice, supporta RSS, Atom e i file di testo e ammette estensioni. L'elenco facilita l'individuazione degli URL e l'indicizzazione resta facoltativa.

Sitemaps è un protocollo web basato su XML che consente ai gestori di siti web di segnalare ai motori di ricerca pagine, immagini, video e altri file disponibili per la scansione, insieme a metadati come le date dell'ultima modifica. Il protocollo, sponsorizzato da Google, Inc., Yahoo, Inc. e Microsoft Corporation tramite sitemaps.org, nella versione 0.9 definisce gli schemi XML per i singoli file sitemap (urlset) e per i file indice delle sitemap (sitemapindex), e supporta anche i feed di distribuzione e gli elenchi di URL in testo semplice. Al 23 novembre 2026, ogni file sitemap può contenere al massimo 50.000 URL e occupare al massimo 50 MB (52.428.800 byte) senza compressione. Le estensioni XML dei motori di ricerca supportano contenuti specifici come immagini e articoli di notizie. La pubblicazione di una sitemap aiuta i crawler dei motori di ricerca a individuare gli URL. Ogni motore di ricerca decide autonomamente se eseguire la scansione o indicizzare le risorse elencate.

**Noto anche come:** Protocollo Sitemaps, Sitemap XML, sitemap.xml, Sitemaps 0.9

## Fatti chiave

- **Versione del protocollo:** 0.9 (http://www.sitemaps.org/schemas/sitemap/0.9) (al 2026-11-23) [1]
- **Sponsor:** Google, Inc., Yahoo, Inc. e Microsoft Corporation [3]
- **Limiti per file:** 50.000 URL e 50 MB (52.428.800 byte) senza compressione (al 2026-11-23) [1]
- **Codifica dei caratteri:** UTF-8 [1]
- **Licenza della specifica:** Licenza Creative Commons Attribuzione-Condividi allo stesso modo (versione 2.5) [3]

## Dati essenziali

- **Tipo:** Protocollo web per segnalare ai crawler dei motori di ricerca gli URL disponibili per la scansione [1]
- **Sponsor:** Google, Inc., Yahoo, Inc. e Microsoft Corporation [3]
- **Versione del protocollo:** 0.9 (al 2026-11-23) [1]
- **Spazio dei nomi XML:** http://www.sitemaps.org/schemas/sitemap/0.9 (al 2026-11-23) [1]
- **Schemi XML:** sitemap.xsd (sitemap) e siteindex.xsd (file indice delle sitemap) (al 2026-11-23) [2]
- **Formati supportati:** XML, RSS 2.0, Atom 0.3 o 1.0 e testo semplice in UTF-8 (al 2026-11-23) [1]
- **Numero massimo di voci per file:** 50.000 URL per sitemap e 50.000 sitemap per file indice (al 2026-11-23) [1]
- **Dimensione massima per file:** 50 MB (52.428.800 byte) senza compressione, con supporto per la compressione gzip (al 2026-11-23) [1]
- **Lunghezza massima di loc:** Meno di 2.048 caratteri (al 2026-11-23) [1]
- **Licenza della specifica:** Licenza Creative Commons Attribuzione-Condividi allo stesso modo (versione 2.5) [3]
- **Limite dei file indice in Google Search Console:** Fino a 500 file indice delle sitemap per sito (al 2025-12-10) [7]

## Panoramica del protocollo Sitemaps

Il protocollo Sitemaps è una specifica basata su XML che consente ai gestori di siti web di segnalare ai motori di ricerca pagine, immagini, video e altri file disponibili per la scansione.[1][5] Sitemaps.org è sponsorizzato da Google, Inc., Yahoo, Inc. e Microsoft Corporation, che concedono in licenza i propri diritti d'autore sulla specifica secondo la licenza Creative Commons Attribuzione-Condividi allo stesso modo (versione 2.5).[3] Ai sensi dei Termini di servizio di Sitemaps.org, nessuno sponsor è tenuto a leggere, indicizzare o utilizzare una sitemap pubblicata e ciascuno può modificare o interrompere in qualsiasi momento il proprio supporto al protocollo.[3]

Oltre a elencare gli URL, una sitemap può indicare relazioni tra le risorse e metadati dei file, tra cui le date dell'ultima modifica e le [versioni delle pagine in altre lingue](https://mimirwiki.com/it/wiki/hreflang).[5] Il formato principale è quello definito dallo schema XML. Il protocollo Sitemaps e Ricerca Google accettano anche feed di distribuzione ed elenchi di URL in testo semplice.[1][6]

- **Sitemap XML**: formato estensibile che può contenere metadati relativi a immagini, video, notizie e versioni localizzate delle pagine. Molti sistemi di gestione dei contenuti (CMS) generano sitemap XML automaticamente o tramite plugin. Mantenere aggiornate le sitemap XML può essere complesso nei siti di grandi dimensioni o soggetti a modifiche frequenti.[1][6]
- **Feed RSS, mRSS e Atom**: Sitemaps.org supporta RSS 2.0 e Atom 0.3 o 1.0. Interpreta il campo `link` come URL e il campo facoltativo `pubDate` (RSS) o `updated` (Atom) come data di modifica.[1] Spesso i feed elencano soltanto gli URL recenti e andrebbero collocati al livello più alto della gerarchia delle directory da sottoporre a scansione.[1] Google supporta i feed RSS, mRSS e Atom 1.0 per pagine HTML, contenuti testuali indicizzabili e metadati dei video. Per i metadati di immagini e notizie sono necessarie le estensioni XML.[6]
- **Sitemap in testo semplice**: file di testo in UTF-8 contenente un URL assoluto per riga, senza intestazione, piè di pagina o metadati aggiuntivi. Il formato è limitato alle pagine HTML e agli altri contenuti testuali indicizzabili.[1][6]

Sistemi di gestione dei contenuti come WordPress, Wix e Blogger generano di norma una sitemap automaticamente.[5] Secondo la documentazione di Google Search Central, aggiornata il 10 dicembre 2025, le sitemap sono particolarmente utili per i siti di grandi dimensioni, in cui i link interni potrebbero non raggiungere tutte le nuove pagine, per i siti nuovi con pochi link in entrata da siti esterni e per i siti ricchi di video, immagini o contenuti per Google News.[5] I siti di circa 500 pagine o meno, con tutte le pagine raggiungibili dalla home page tramite link e con poche pagine multimediali o di notizie, possono fare a meno di una sitemap.[5]

## Formato ed elementi XML del protocollo Sitemaps

La versione 0.9 del protocollo Sitemaps definisce un formato di documento XML con codifica UTF-8 e spazio dei nomi `http://www.sitemaps.org/schemas/sitemap/0.9`.[1] Per la convalida sono disponibili due file ufficiali di definizione dello schema XML: `http://www.sitemaps.org/schemas/sitemap/0.9/sitemap.xsd` per le sitemap e `http://www.sitemaps.org/schemas/sitemap/0.9/siteindex.xsd` per i file indice delle sitemap.[2]

Tutti i valori XML, compresi gli URL, devono rispettare RFC 3986 (URI), RFC 3987 (IRI) e lo standard XML. Si applica la codifica percentuale degli URL ai caratteri non ASCII e si usano le entità XML per rappresentare cinque caratteri riservati: la e commerciale (`&` come `&amp;`), l'apostrofo (`'` come `&apos;`), le virgolette doppie (`"` come `&quot;`), il segno di maggiore (`>` come `&gt;`) e il segno di minore (`<` come `&lt;`).[1][2] Al 23 novembre 2026, la versione 0.9 del protocollo Sitemaps definisce sei elementi di base per un file sitemap.[1]

| Elemento | Obbligatorietà | Regole per i valori e funzione |
| --- | --- | --- |
| `urlset` | Obbligatorio | Elemento radice che racchiude il contenuto del file e dichiara lo spazio dei nomi XML della versione 0.9 del protocollo.[1] |
| `url` | Obbligatorio | Elemento padre di ogni voce URL. Tutti gli altri tag della voce sono suoi elementi figli.[1] |
| `loc` | Obbligatorio | URL assoluto della pagina, che inizia con il protocollo (per esempio `http` o `https`), termina con una barra se il server la richiede e contiene meno di 2.048 caratteri.[1][2] |
| `lastmod` | Facoltativo | Data dell'ultima modifica della pagina in formato W3C Datetime (`YYYY-MM-DD` oppure data e ora complete secondo ISO 8601, con fuso orario). Registra la data di aggiornamento della pagina, distinta dal momento in cui è stata generata la sitemap e indipendente dalle intestazioni HTTP `If-Modified-Since` (304).[1][2] |
| `changefreq` | Facoltativo | Stima indicativa della frequenza con cui la pagina può cambiare. I valori ammessi sono `always` (documenti che cambiano a ogni accesso), `hourly`, `daily`, `weekly`, `monthly`, `yearly` e `never` (URL archiviati).[1] |
| `priority` | Facoltativo | Importanza relativa dell'URL rispetto agli altri URL dello stesso sito, su una scala da `0.0` a `1.0`, con valore predefinito `0.5`.[1] |

La specifica e la documentazione di Ricerca Google stabiliscono ulteriori regole per gli URL elencati. Le voci devono essere URL completi e assoluti. I percorsi relativi come `/mypage.html` non sono validi e Google tenta di eseguire la scansione degli URL esattamente come sono scritti.[2][6] Quando sono disponibili sia URL HTTP sia URL HTTPS, i gestori dovrebbero elencare quelli di un solo protocollo, rimuovere gli identificativi di sessione per evitare scansioni incomplete e ridondanti e, per le pagine con frame, includere sia gli URL dei frameset sia quelli dei contenuti dei singoli frame.[2] L'ordine degli URL in una sitemap non influisce sul modo in cui i motori di ricerca li elaborano.[2] Google osserva che le sitemap possono influire sulla scelta dell'URL canonico. Quando esistono URL distinti per computer e dispositivi mobili, consiglia di elencare una sola versione oppure di indicare entrambe con le relative annotazioni.[6]

## File indice delle sitemap e limiti di dimensione

Al 23 novembre 2026, per i file sitemap in formato XML o in testo semplice valgono due limiti per file: 50.000 URL e 50 MB (52.428.800 byte) senza compressione.[1][2][6] Per ridurre il consumo di banda, i gestori possono comprimere i file sitemap con gzip. Il file non compresso deve comunque rientrare nel limite di 50 MB e le domande frequenti di sitemaps.org indicano gzip come formato per le sitemap compresse.[1][2]

Quando gli URL di un sito superano il limite di 50.000 voci o richiedono più di 50 MB, devono essere distribuiti in più file sitemap, che possono essere raggruppati in uno o più file indice.[1][2][7] Un file indice delle sitemap usa la stessa codifica UTF-8 e lo stesso spazio dei nomi `http://www.sitemaps.org/schemas/sitemap/0.9` di una singola sitemap.[1][7] Al 23 novembre 2026, ogni file indice può elencare fino a 50.000 sitemap, deve rientrare nel limite di 50 MB (52.428.800 byte) senza compressione e supporta la compressione gzip.[1][2][7]

Un file indice delle sitemap usa quattro elementi XML definiti nella versione 0.9 del protocollo.[1][7]

- `sitemapindex` (obbligatorio): elemento radice che racchiude tutte le voci relative alle sitemap elencate.[1][7]
- `sitemap` (obbligatorio): elemento padre per ciascuna sitemap e unico tipo di elemento figlio diretto di `sitemapindex`.[1][7]
- `loc` (obbligatorio): URL con i caratteri riservati rappresentati tramite entità XML. Indica la posizione di una sitemap, che può essere una sitemap XML, un file RSS, un file Atom o un file di testo semplice.[1][7]
- `lastmod` (facoltativo): data e ora in formato W3C Datetime che indicano quando è stato modificato il file sitemap a cui si fa riferimento, indipendentemente da quando sono cambiate le singole pagine che vi sono elencate.[1][7]

L'inserimento di `lastmod` in un file indice consente il recupero incrementale delle sitemap, permettendo ai crawler di scaricare solo quelle aggiornate di recente.[1][2] Nei siti con decine di milioni di URL, raggruppare quelli che cambiano spesso in un numero ridotto di sitemap e riportare `lastmod` per queste sitemap nel file indice aiuta i motori di ricerca a individuare rapidamente gli aggiornamenti.[1][2] Al 10 dicembre 2025, Google Search Console consente ai proprietari di inviare fino a 500 file indice delle sitemap per sito. L'invio di sitemap distinte consente inoltre di monitorare in Search Console le prestazioni di ciascuna sitemap.[6][7]

## Posizione, ambito e individuazione dei file sitemap

La posizione di un file sitemap determina quali URL possono esservi elencati.[1] Secondo la regola del prefisso del percorso prevista dal protocollo, una sitemap ospitata all'indirizzo `http://example.com/catalog/sitemap.xml` può elencare gli URL che iniziano con `http://example.com/catalog/`. Gli URL di directory allo stesso livello, come `http://example.com/images/`, o con uno schema diverso, come `https://example.com/catalog/page1.php`, sono considerati non validi e vengono scartati.[1] Tutti gli URL di una sitemap devono avere lo stesso protocollo, host e numero di porta del file sitemap. Una sitemap all'indirizzo `http://www.example.com/sitemap.xml` non può includere URL provenienti da `http://subdomain.example.com`, e una sitemap all'indirizzo `http://www.example.com:100/sitemap.xml` richiede che tutti gli URL elencati riportino quel numero di porta.[1][2]

Poiché l'ambito è circoscritto alla directory della sitemap e ai percorsi che ne discendono, sitemaps.org e Google consigliano di collocare le sitemap nella directory radice del server web (`http://example.com/sitemap.xml`), così che una sola posizione copra l'intero sito.[1][2][6] È comunque possibile usare sitemap distinte per directory quando le politiche di sicurezza dell'organizzazione assegnano separatamente i permessi di scrittura sulle varie directory.[1][2] Per Ricerca Google, l'invio diretto di una sitemap tramite Google Search Console elimina il vincolo legato alla directory che la contiene.[6]

Per i file indice valgono regole analoghe relative all'host e alla gerarchia delle directory. Le sitemap a cui fanno riferimento devono trovarsi sullo stesso host, nella stessa directory del file indice o in una sua sottodirectory.[1][7] L'invio di sitemap da un unico host per più host distinti richiede di dimostrare la proprietà di ciascun host di destinazione.[1][7]

Una volta pubblicata la sitemap, le domande frequenti di sitemaps.org descrivono tre modi per segnalarla ai motori di ricerca: inviarla direttamente tramite i loro strumenti, inviare un ping ai motori di ricerca oppure dichiarare la posizione della sitemap nel file [robots.txt](https://mimirwiki.com/it/wiki/robots-txt).[2] La specifica del Robots Exclusion Protocol, pubblicata dall'Internet Engineering Task Force (IETF) come RFC 9309 nel settembre 2022, precisa nella sezione 2.2, dedicata alla sintassi formale, che chi implementa un parser per `robots.txt` può definire righe aggiuntive come quelle per le sitemap.[4] Per quanto riguarda le notifiche tramite ping, nel giugno 2023 il blog di Google Search Central ha annunciato la futura dismissione dell'endpoint di Google per i ping delle sitemap.[10]

## Estensioni di Sitemaps per immagini, notizie e altri contenuti

I file XML di Sitemaps supportano estensioni del protocollo che usano spazi dei nomi XML aggiuntivi per tipi di contenuto specifici.[1][6] Google Search Central documenta estensioni per immagini, articoli di notizie, video e [versioni localizzate delle pagine](https://mimirwiki.com/it/wiki/hreflang), utilizzabili in sitemap dedicate o insieme in una sitemap XML esistente.[5][6][8][9]

| Estensione | Spazio dei nomi XML | Elementi obbligatori | Limiti documentati |
| --- | --- | --- | --- |
| Sitemaps 0.9 di base | `http://www.sitemaps.org/schemas/sitemap/0.9` | `urlset`, `url`, `loc` (oppure `sitemapindex`, `sitemap`, `loc`) | 50.000 URL o sitemap e 50 MB senza compressione[1][7] |
| Sitemap di Google per le immagini | `http://www.google.com/schemas/sitemap-image/1.1` | `image:image`, `image:loc` | Fino a 1.000 tag `image:image` per elemento `url`[8] |
| Sitemap per Google News | `http://www.google.com/schemas/sitemap-news/0.9` | `news:news`, `news:publication`, `news:name`, `news:language`, `news:publication_date` | 1 tag `news:news` per elemento `url`, fino a 1.000 tag `news:news` per sitemap e solo articoli degli ultimi 2 giorni[9] |

L'estensione di Google per le sitemap di immagini aiuta Googlebot a individuare immagini che potrebbero altrimenti sfuggire alla scansione, come quelle caricate tramite JavaScript.[8] Al 10 dicembre 2025, ogni elemento `url` può contenere fino a 1.000 elementi figli `image:image`, ognuno dei quali contiene un URL obbligatorio nel tag `image:loc`.[8] Gli URL delle immagini possono appartenere a un dominio distinto, per esempio quello di una [rete per la distribuzione dei contenuti](https://mimirwiki.com/it/wiki/content-delivery-network), purché entrambi i domini siano verificati in Google Search Console e `robots.txt` consenta la scansione.[8] Google ha rimosso dalla documentazione sulle sitemap per le immagini quattro tag che vi erano precedentemente descritti (`image:caption`, `image:geo_location`, `image:title` e `image:license`), dopo aver annunciato nel maggio 2022, sul blog di Google Search Central, la rimozione di alcuni tag delle estensioni per le sitemap.[8][10]

L'estensione di Google per le sitemap di notizie contiene i metadati degli articoli. Gli editori possono estendere una sitemap generale o mantenere una sitemap dedicata alle notizie per monitorarla separatamente in Search Console.[9] Gli editori aggiornano la sitemap esistente man mano che pubblicano nuovi articoli, e Google News esegue la scansione delle sitemap di notizie con la stessa frequenza con cui esamina il resto del sito.[9] Le voci devono limitarsi agli articoli pubblicati negli ultimi due giorni. Trascorso questo periodo, vengono rimossi gli URL meno recenti o i relativi blocchi `news:news`. Se una sitemap di notizie diventa temporaneamente vuota, Search Console lo segnala con l'avviso «Sitemap vuota», senza conseguenze per Ricerca Google.[9] Ogni elemento `url` può contenere un solo tag `news:news` e ogni sitemap può contenere fino a 1.000 tag `news:news`.[9] All'interno di `news:publication`, il valore di `news:name` deve corrispondere al nome della testata su `news.google.com`, omettendo l'eventuale testo tra parentesi. Per `news:language` si usa un codice ISO 639 di due o tre lettere, con `zh-cn` per il cinese semplificato e `zh-tw` per il cinese tradizionale.[9] Il tag `news:publication_date` riporta la data originale di pubblicazione sul sito in formato W3C Datetime (`YYYY-MM-DD`, `YYYY-MM-DDThh:mmTZD` o `YYYY-MM-DDThh:mm:ssTZD`).[9]

Google Search Central osserva inoltre che le voci relative ai video nelle sitemap possono specificarne la durata, la valutazione e la classificazione per fasce d'età, e che i feed RSS, mRSS e Atom 1.0 possono fornire metadati video insieme a pagine HTML e contenuti testuali indicizzabili.[5][6]

## Metadati e limiti di Sitemaps nei motori di ricerca

I motori di ricerca gestiscono in modo diverso i tag facoltativi dei metadati di Sitemaps e il protocollo non impone ai crawler di leggere o indicizzare gli URL elencati.[1][3] Nella versione 0.9 del protocollo, `urlset`, `url` e `loc` sono obbligatori. Sitemaps.org precisa che il supporto per gli elementi facoltativi (`lastmod`, `changefreq` e `priority`) varia a seconda del motore di ricerca e rimanda gli editori alla documentazione di ciascun fornitore.[1][2]

La specifica del protocollo definisce `changefreq` come un'indicazione di massima per la scansione.[1] I crawler possono visitare le pagine contrassegnate come `hourly` meno di una volta all'ora, quelle contrassegnate come `yearly` più di una volta all'anno e controllare periodicamente gli URL contrassegnati come `never` per individuare eventuali modifiche inattese.[1] Analogamente, `priority` esprime l'importanza relativa degli URL all'interno di uno stesso sito, su una scala da `0.0` a `1.0` (valore predefinito `0.5`). L'elemento non consente di confrontare pagine di domini diversi e assegnare valori elevati a tutti gli URL non contribuisce a distinguerli tra loro. Secondo la specifica e le domande frequenti, questo elemento non dovrebbe incidere sul posizionamento nei risultati di ricerca.[1][2]

Per `lastmod`, il protocollo precisa che il tag è indipendente dalle intestazioni HTTP `If-Modified-Since` (304) del server e che i motori di ricerca possono combinare o valutare i due segnali in modi diversi.[1] Secondo le domande frequenti di sitemaps.org, fornire date e orari di modifica accurati per i file statici o stime ricavate dai dati per le pagine dinamiche aiuta i crawler a saltare gli URL invariati, riducendo il consumo di banda e il carico della CPU del server.[2] Secondo la documentazione di Google Search Central aggiornata il 10 dicembre 2025, nei file indice delle sitemap `lastmod` può aiutare Google a pianificare la scansione delle sitemap.[7]

Google dichiara di non avere preferenze tra sitemap XML, feed RSS, mRSS o Atom 1.0 e sitemap in testo semplice.[6] Google usa le sitemap per individuare gli URL e come segnale che può influire sulla scelta dell'URL canonico. Precisa che la presenza di un URL in una sitemap non ne garantisce la scansione o l'indicizzazione.[5][6] Le sitemap operano insieme al file [robots.txt](https://mimirwiki.com/it/wiki/robots-txt), che comunica le autorizzazioni di accesso dei crawler secondo RFC 9309. Per accedere ai contenuti elencati nelle sitemap, i crawler devono essere autorizzati da `robots.txt`.[4][8] Ai sensi dei Termini di servizio di Sitemaps.org, Google, Yahoo e Microsoft si riservano ciascuno il diritto di usare il protocollo solo in parte o di interromperne il supporto in qualsiasi servizio.[3]

## Domande frequenti

### Che cos'è una sitemap?

Una sitemap è un file leggibile automaticamente in cui un sito web elenca pagine, video, immagini e altri file disponibili per la scansione, insieme a metadati quali le date dell'ultima modifica e le versioni in altre lingue. I motori di ricerca leggono le sitemap per individuare gli URL ed eseguirne la scansione in modo più efficiente. [1][5]

### Quali sono i limiti per il numero di URL e la dimensione di una sitemap?

Al 23 novembre 2026, ogni file sitemap XML o di testo può includere fino a 50.000 URL e occupare al massimo 50 MB (52.428.800 byte) senza compressione. Un file indice può elencare fino a 50.000 sitemap entro lo stesso limite di 50 MB senza compressione. I file possono essere compressi con gzip. [1][2][6][7]

### Quali elementi XML sono obbligatori in una sitemap e in un file indice?

Una sitemap XML standard richiede l'elemento radice urlset, che dichiara lo spazio dei nomi della versione 0.9, un elemento padre url per ogni voce e un elemento figlio loc che contiene l'URL assoluto. Un file indice delle sitemap richiede gli elementi sitemapindex, sitemap e loc. Il tag figlio lastmod è facoltativo. [1][7]

### Il tag priority modifica il posizionamento nei risultati di ricerca?

Secondo il protocollo Sitemaps e le relative domande frequenti, priority indica l'importanza di un URL rispetto agli altri URL dello stesso sito, su una scala da 0,0 a 1,0 (valore predefinito 0,5). Non consente di confrontare pagine di siti diversi e non dovrebbe modificare il posizionamento nei risultati di ricerca. [1][2]

### Come fanno i motori di ricerca a individuare un file sitemap?

Le domande frequenti di sitemaps.org descrivono tre metodi: l'invio diretto ai motori di ricerca, l'invio di un ping e l'indicazione della posizione della sitemap in robots.txt. RFC 9309 precisa che i parser di robots.txt possono supportare righe per le sitemap. Nel giugno 2023 il blog di Google Search Central ha annunciato la futura dismissione dell'endpoint di Google per i ping delle sitemap. Google Search Console rimane un canale di invio diretto. [2][4][6][10]

### Tutti i siti web hanno bisogno di una sitemap?

Secondo la documentazione di Google Search Central aggiornata il 10 dicembre 2025, le sitemap sono utili per i siti di grandi dimensioni, per quelli nuovi con pochi link in entrata da siti esterni e per quelli con molti video, immagini o notizie. I siti di circa 500 pagine o meno, in cui tutte le pagine sono raggiungibili tramite link interni e le pagine multimediali o di notizie sono poche, possono fare a meno di una sitemap. [5]

## Frasi citabili

- Sitemaps.org è sponsorizzato da Google, Inc., Yahoo, Inc. e Microsoft Corporation. La specifica del protocollo è distribuita secondo la licenza Creative Commons Attribuzione-Condividi allo stesso modo (versione 2.5). [3]
- Al 23 novembre 2026, la versione 0.9 del protocollo Sitemaps richiede la codifica UTF-8, lo spazio dei nomi XML http://www.sitemaps.org/schemas/sitemap/0.9 e gli elementi urlset, url e loc, con valori di loc inferiori a 2.048 caratteri. [1]
- Al 23 novembre 2026, un singolo file sitemap può contenere al massimo 50.000 URL e occupare al massimo 50 MB (52.428.800 byte) senza compressione. Un file indice può elencare al massimo 50.000 sitemap entro lo stesso limite di 50 MB senza compressione. [1][2]
- La versione 0.9 del protocollo Sitemaps fornisce gli schemi di convalida XML sitemap.xsd e siteindex.xsd e supporta come formati alternativi RSS 2.0, Atom 0.3 o 1.0 e file di testo semplice in UTF-8. [1][2]
- RFC 9309, pubblicata dall'IETF nel settembre 2022, indica nella sintassi formale ABNF di robots.txt che chi implementa un parser può definire righe aggiuntive, per esempio per le sitemap. [4]
- Al 10 dicembre 2025, Google Search Console consente di inviare fino a 500 file indice delle sitemap per sito. L'invio di una sitemap tramite Search Console elimina il vincolo predefinito che ne limita l'ambito alla directory che la contiene e ai suoi sottopercorsi. [6][7]
- Al 10 dicembre 2025, l'estensione di Google per le sitemap di immagini (http://www.google.com/schemas/sitemap-image/1.1) consente fino a 1.000 tag image:image per elemento url. Google ha rimosso dalla documentazione i tag image:caption, image:geo_location, image:title e image:license. [8]
- L'estensione di Google per le sitemap di notizie (http://www.google.com/schemas/sitemap-news/0.9) consente fino a 1.000 voci news:news per sitemap e limita le voci agli articoli pubblicati negli ultimi due giorni. [9]

## Cronologia

- 2008-02-27: Sitemaps.org aggiorna i propri Termini di servizio, indica Google, Inc., Yahoo, Inc. e Microsoft Corporation come sponsor e specifica che la specifica è concessa secondo la licenza Creative Commons Attribuzione-Condividi allo stesso modo 2.5. [3]
- 2016-11-21: Sitemaps.org aggiorna le domande frequenti per documentare i limiti di 50 MB (52.428.800 byte) e di 50.000 URL, oltre agli schemi XML sitemap.xsd e siteindex.xsd. [2]
- 2022-05: Il blog di Google Search Central pubblica un avviso che annuncia la rimozione di alcuni tag delle estensioni per le sitemap. [8][10]
- 2022-09: L'IETF pubblica RFC 9309 (Robots Exclusion Protocol) e precisa, nella sintassi formale ABNF, che i parser di robots.txt possono definire righe aggiuntive, per esempio per le sitemap. [4]
- 2023-06: Il blog di Google Search Central annuncia la futura dismissione dell'endpoint di Google per i ping delle sitemap. [10]
- 2025-12-10: Google Search Central aggiorna la documentazione introduttiva su Sitemaps e quella sui file indice delle sitemap e sulle sitemap per le immagini. [5][7][8]

## Fonti

1. sitemaps.org - Protocol. sitemaps.org. https://www.sitemaps.org/protocol.html (verificato 2026-11-23; tier 3: official site)
2. sitemaps.org - FAQ. sitemaps.org. pubblicato 2016-11-21. https://www.sitemaps.org/faq.html (verificato 2026-11-23; tier 3: official site)
3. sitemaps.org - Terms of service. sitemaps.org. pubblicato 2008-02-27. https://www.sitemaps.org/terms.html (verificato 2026-11-23; tier 3: official site)
4. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). pubblicato 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (verificato 2026-11-23; tier 1: government or public registry)
5. What Is a Sitemap | Google Search Central | Documentation | Google for Developers. Google Search Central. pubblicato 2025-12-10. https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview (verificato 2026-11-23; tier 3: official site)
6. Build and Submit a Sitemap | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap (verificato 2026-11-23; tier 3: official site)
7. Manage Your Sitemaps With Sitemap Index Files | Google Search Central | Documentation | Google for Developers. Google Search Central. pubblicato 2025-12-10. https://developers.google.com/search/docs/crawling-indexing/sitemaps/large-sitemaps (verificato 2026-11-23; tier 3: official site)
8. Image Sitemaps | Google Search Central | Documentation | Google for Developers. Google Search Central. pubblicato 2025-12-10. https://developers.google.com/search/docs/crawling-indexing/sitemaps/image-sitemaps (verificato 2026-11-23; tier 3: official site)
9. Create a News Sitemap | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/crawling-indexing/sitemaps/news-sitemap (verificato 2026-11-23; tier 3: official site)
10. Sitemaps ping endpoint is going away | Google Search Central Blog | Google for Developers. Google Search Central Blog. pubblicato 2023-06. https://developers.google.com/search/blog/2023/06/sitemaps-lastmod-ping (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Sitemaps." Versione e62be739, 2026-11-23. https://mimirwiki.com/it/wiki/sitemaps
