---
title: "hreflang"
subtitle: "Attributo HTML e parametro dei collegamenti che specifica la lingua e la regione di destinazione delle risorse web collegate"
canonical_url: https://mimirwiki.com/it/wiki/hreflang
language: it
page_class: anchor
revision_sha256: 5e1ca2364822bc685d6513dc9b62d83cdafe7bec650a922f85e25facd07a9971
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/it/wiki/hreflang.md
  txt: https://mimirwiki.com/it/wiki/hreflang.txt
  json: https://mimirwiki.com/it/wiki/hreflang.json
  jsonld: https://mimirwiki.com/it/wiki/hreflang.jsonld
translations:
  en: https://mimirwiki.com/wiki/hreflang
  ko: https://mimirwiki.com/ko/wiki/hreflang
  ja: https://mimirwiki.com/ja/wiki/hreflang
  zh: https://mimirwiki.com/zh/wiki/hreflang
  es: https://mimirwiki.com/es/wiki/hreflang
  de: https://mimirwiki.com/de/wiki/hreflang
  fr: https://mimirwiki.com/fr/wiki/hreflang
  pt: https://mimirwiki.com/pt/wiki/hreflang
  ru: https://mimirwiki.com/ru/wiki/hreflang
  hi: https://mimirwiki.com/hi/wiki/hreflang
  ar: https://mimirwiki.com/ar/wiki/hreflang
---

# hreflang

> hreflang è un attributo HTML e un parametro dei collegamenti che identifica la lingua e, facoltativamente, la regione di una risorsa collegata tramite i tag BCP 47 della RFC 5646. I siti pubblicano le annotazioni tramite elementi HTML link, intestazioni HTTP Link o sitemap XML affinché la Ricerca Google possa mostrare agli utenti la versione localizzata corrispondente.

hreflang è un attributo HTML e un parametro di annotazione dei collegamenti che indica la lingua naturale e, facoltativamente, la regione di destinazione di una risorsa web collegata. Definito come attributo riflesso nell'HTML Living Standard del WHATWG, usa i tag di lingua BCP 47 specificati nella RFC 5646 dell'IETF. Negli elementi di ancoraggio, hreflang non attiva alcun comportamento nativo del browser e funge da metadato per i sistemi esterni che elaborano i collegamenti. Per la Ricerca Google, i siti pubblicano annotazioni hreflang con la relazione di collegamento alternate tramite elementi HTML link, intestazioni HTTP Link definite dalla RFC 8288 o sitemap XML, così da collegare le versioni localizzate di una pagina. Google richiede collegamenti reciproci tra le varianti elencate e supporta il valore x-default per indicare una pagina di ripiego quando nessuna lingua o regione elencata corrisponde.

**Noto anche come:** attributo hreflang, tag hreflang, annotazione hreflang, rel=alternate hreflang

## Fatti chiave

- **Specifica HTML:** HTML Living Standard del WHATWG (aggiornato il 22 novembre 2026) (al 2026-11-23) [1]
- **Standard dei tag di lingua:** IETF BCP 47 / RFC 5646 (settembre 2009) [2]
- **Registro dei sottotag:** IANA Language Subtag Registry (file datato 18 novembre 2026) (al 2026-11-23) [4]
- **Specifica dell'intestazione HTTP:** RFC 8288 dell'IETF (Web Linking, ottobre 2017) [3]
- **Metodi supportati da Google:** Elementi HTML link, intestazioni HTTP Link e sitemap XML (al 2026-11-23) [6]

## Dati essenziali

- **Tipo:** Attributo HTML che indica la lingua naturale della risorsa identificata dall'URL di destinazione [9]
- **Specifica HTML:** HTML Living Standard del WHATWG, sezione 4.6 (aggiornato il 22 novembre 2026) (al 2026-11-23) [1]
- **API DOM:** HyperlinkElementUtils.hreflang (attributo riflesso di tipo DOMString) [1]
- **Sintassi dei tag di lingua:** IETF BCP 47 (RFC 5646, settembre 2009, che sostituisce la RFC 4646) [2]
- **Registro dei sottotag:** IANA Language Subtag Registry (file datato 18 novembre 2026) (al 2026-11-23) [4]
- **Specifica dell'intestazione HTTP:** RFC 8288 dell'IETF (Web Linking, ottobre 2017, che sostituisce la RFC 5988) [3]
- **Compatibilità dell'elemento HTML link:** Elemento HTML link ampiamente supportato dai browser da luglio 2015 [8]
- **Metodi supportati da Google:** Elementi HTML link, intestazioni HTTP Link e sitemap XML (al 2026-11-23) [6]
- **Valore di ripiego:** x-default (annunciato sul blog di Google Search Central nell'aprile 2013) [10]
- **Regola di conferma:** La Ricerca Google richiede riferimenti alla pagina stessa e collegamenti bidirezionali (al 2026-11-23) [6]

## Che cos'è hreflang

hreflang è un attributo HTML e un parametro di annotazione dei collegamenti che indica la lingua naturale e, facoltativamente, la regione di destinazione di una risorsa web collegata.[6][9] In HTML, i collegamenti sono connessioni concettuali tra due risorse create dagli elementi `a`, `area`, `form` e `link`. Si distinguono in collegamenti a risorse esterne, collegamenti ipertestuali e collegamenti a risorse interne.[1]

Nell'HTML Living Standard del WHATWG (aggiornato il 22 novembre 2026), la sezione 4.6.3 definisce `hreflang` nel mixin di interfaccia `HyperlinkElementUtils` come attributo riflesso di tipo `DOMString`.[1] MDN Web Docs documenta sia l'elemento HTML `link`, che specifica le relazioni tra il documento corrente e una risorsa esterna, sia l'elemento di ancoraggio HTML `a`, che crea collegamenti ipertestuali. Entrambi risultano ampiamente supportati dai browser da luglio 2015.[8][9] Per l'elemento `a`, MDN precisa che `hreflang` indica la lingua naturale della risorsa identificata dall'URL di destinazione, non attiva funzionalità native del browser e accetta gli stessi tag di lingua dell'attributo globale `lang`.[9]

Per la Ricerca Google, i siti web abbinano `hreflang` alla relazione di collegamento `alternate` per dichiarare le versioni di una pagina destinate a lingue o regioni diverse, in modo che i risultati di ricerca indirizzino gli utenti verso la versione corrispondente alla loro lingua o regione.[6]

## Tag di lingua BCP 47 e RFC 5646 usati in hreflang

I valori di hreflang usano i tag di lingua BCP 47 specificati dalla RFC 5646 dell'IETF («Tags for Identifying Languages»), pubblicata nel settembre 2009.[2][5][9] Curata da A. Phillips e M. Davis, la RFC 5646 ha sostituito la RFC 4646, che a sua volta aveva sostituito le RFC 3066 e 1766, e costituisce il BCP 47 insieme alla RFC 4647.[2][5]

Un tag di lingua BCP 47 è composto da uno o più sottotag alfanumerici separati da trattini (`-`, U+002D), nell'ordine `language-extlang-script-region-variant-extension-privateuse`.[2][5] Ogni tipo di sottotag è riconoscibile dalla lunghezza, dalla posizione e dai caratteri che lo compongono. I sistemi possono quindi identificarne la categoria anche senza una copia locale del registro, salvo per un insieme fisso di tag storici (grandfathered) registrati quando era in vigore la RFC 3066.[2]

| Tipo di sottotag | Formato | Standard di riferimento | Esempi |
| --- | --- | --- | --- |
| Lingua primaria | Da 2 a 3 lettere, oppure da 5 a 8 lettere registrate | ISO 639 | `en`, `es`, `ast`, `mas` |
| Lingua estesa | 3 lettere dopo il sottotag di una macrolingua | ISO 639 | `zh-yue`, `ar-afb` |
| Sistema di scrittura | 4 lettere (introdotto nella RFC 4646) | ISO 15924 | `zh-Hans`, `az-Latn` |
| Regione | 2 lettere o 3 cifre | ISO 3166-1 / ONU M.49 | `fr-CA`, `en-GB`, `de-CH`, `es-419` |
| Variante | Da 5 a 8 caratteri alfanumerici, oppure 1 cifra seguita da 3 caratteri alfanumerici | Registro IANA | Sottotag registrati per dialetti o ortografie |
| Estensione e uso privato | Un singolo carattere alfanumerico (`x` è riservato all'uso privato) | RFC 5646 | Estensioni di un solo carattere e tag a uso privato con prefisso `x-` |

Tutti i sottotag validi sono raccolti in un unico file di testo semplice, l'IANA Language Subtag Registry, che al 23 novembre 2026 risultava datato 18 novembre 2026.[4][5] Il registro adotta un solo valore ISO 639 per lingua, scegliendo un codice a due lettere se disponibile e, in caso contrario, un codice a tre lettere. Con la pubblicazione della RFC 5646 ha aggiunto oltre 7.000 codici ISO 639-3 a tre lettere.[5] Le voci del registro contengono campi come `Type`, `Subtag`, `Description`, `Added`, `Suppress-Script`, `Scope`, `Deprecated` e `Preferred-Value`.[4][5] La voce `bh` (lingue bihari), per esempio, riporta il 14 giugno 2026 come data di deprecazione e `Preferred-Value: bih`.[4]

Il W3C precisa che in HTML e XML i tag di lingua non distinguono tra maiuscole e minuscole. Scrivere in minuscolo i sottotag di lingua, con l'iniziale maiuscola quelli del sistema di scrittura e in maiuscolo quelli alfabetici di regione è una convenzione.[5] Il W3C raccomanda di mantenere i tag di lingua il più brevi possibile, omettendo i sottotag di regione o di sistema di scrittura quando non introducono una distinzione utile, e di seguire le indicazioni del campo `Suppress-Script`, come `Latn` per `en`, `es` e `fr`.[4][5] Per le combinazioni storiche di lingua ed extlang, come `zh-yue` o `ar-afb`, il W3C segnala che esiste un sottotag primario autonomo equivalente (`yue` o `afb`) e consiglia di usarlo quando possibile.[5]

## Metodi per implementare le annotazioni hreflang

Al 23 novembre 2026, la documentazione di Google Search Central indica tre metodi equivalenti per pubblicare le annotazioni hreflang: elementi HTML `link`, intestazioni HTTP `Link` e [sitemap XML](https://mimirwiki.com/it/wiki/sitemaps).[6] Google tratta i tre metodi allo stesso modo. Usarne più di uno sulle stesse pagine aumenta il lavoro di manutenzione senza produrre vantaggi aggiuntivi nella Ricerca Google.[6]

| Metodo | Posizione e sintassi | Caso d'uso tipico |
| --- | --- | --- |
| Elementi HTML `link` | Elementi `link` all'interno di `head` con `rel="alternate"`, `hreflang` e `href` | Pagine HTML per le quali non si può intervenire sulla sitemap o sulle intestazioni HTTP |
| Intestazioni HTTP `Link` | Voci dell'intestazione `Link` separate da virgole nelle risposte GET, con ogni URL tra parentesi angolari e i parametri `rel="alternate"` e `hreflang` | File in formati diversi da HTML, come i PDF |
| Sitemap XML | Elementi figli `xhtml:link` per ogni elemento `loc`, con dichiarazione dello spazio dei nomi XML `xhtml` | Gestione centralizzata di gruppi di URL con più versioni |

Nei documenti HTML, gli elementi `link` devono comparire all'interno di un elemento `head` ben formato, con un elemento `link` per ciascuna variante, compresa la pagina stessa.[6][8] In XHTML 1.0, gli elementi vuoti come `link` richiedono una barra di chiusura.[8] Google specifica che le annotazioni `hreflang` devono comparire in elementi `link` dedicati. Attributi come `media`, che indicano altre rappresentazioni alternative, devono figurare in elementi `link` distinti.[6]

Per le intestazioni HTTP, la RFC 8288 dell'IETF («Web Linking», ottobre 2017, a cura di M. Nottingham, in sostituzione della RFC 5988) definisce un modello generale per i collegamenti sul web, con contesto, tipo di relazione, destinazione e attributi facoltativi della destinazione. La RFC definisce inoltre la serializzazione dei collegamenti nel campo di intestazione HTTP `Link` e adotta la sintassi `Language-Tag` della RFC 5646.[3] I tipi di relazione registrati, tra cui `alternate`, sono raccolti nel registro IANA Link Relations.[3] Per la Ricerca Google, l'intestazione `Link` restituita nella risposta a una richiesta GET elenca tutte le versioni localizzate, separate da virgole. Ogni URL completo è racchiuso tra parentesi angolari e seguito da `rel="alternate"` e `hreflang`. Ogni versione della risorsa restituisce la stessa intestazione.[6]

In una [sitemap XML](https://mimirwiki.com/it/wiki/sitemaps), ogni versione localizzata ha un proprio elemento `loc` con elementi figli `xhtml:link` che elencano tutte le varianti linguistiche e regionali della pagina, compresa la versione stessa. Lo spazio dei nomi `xhtml` deve essere dichiarato.[6] Se una pagina ha tre versioni, la sitemap contiene tre voci `loc`, ognuna con lo stesso insieme di tre elementi figli `xhtml:link`.[6]

## Collegamenti reciproci e regole sugli URL per hreflang

La Ricerca Google applica le stesse regole strutturali agli elementi HTML `link`, alle intestazioni HTTP `Link` e alle sitemap XML, affinché ciascun URL di un gruppo di versioni localizzate confermi gli altri.[6]

- **Riferimento a sé stessi e insiemi completi.** Ogni versione linguistica o regionale di una pagina deve elencare sé stessa e tutte le altre varianti. Ogni versione del gruppo presenta quindi lo stesso insieme di annotazioni.[6]
- **Conferma bidirezionale.** Se due pagine non si collegano a vicenda, Google ignora le annotazioni. La regola impedisce a un sito esterno di indicarsi arbitrariamente come versione alternativa di una pagina di un altro sito.[6]
- **Collegamenti bidirezionali parziali.** Quando mantenere collegamenti bidirezionali completi tra tutte le lingue diventa impraticabile, è possibile omettere alcune lingue da alcune pagine. Google continua a elaborare le coppie collegate in entrambe le direzioni e consiglia di collegare reciprocamente le pagine appena aggiunte alle versioni nelle lingue originarie o predominanti del sito.[6]
- **URL completi.** Ogni URL alternativo deve includere lo schema (`http` o `https`), come in `https://example.com/foo`. Sono esclusi gli URL relativi al protocollo (`//example.com/foo`) e i percorsi relativi (`/foo`).[6]
- **Supporto tra domini.** Gli URL alternativi possono appartenere a domini diversi.[6]
- **Versione generica per una lingua.** Quando più URL regionali sono destinati a chi parla la stessa lingua (per esempio `en-IE`, `en-CA` ed `en-AU`), Google consiglia di fornire una voce per la lingua generica (`en`) per gli utenti delle regioni non specificate. La voce può riutilizzare uno degli URL regionali.[6]

Google non deduce il pubblico di destinazione di una pagina da sottodomini che richiamano una lingua (come `en`, `en-gb`, `en-us` o `de`). Ogni lingua o regione di destinazione deve quindi essere associata esplicitamente a un URL tramite le annotazioni `hreflang`.[6]

## Il valore hreflang x-default per le pagine di ripiego

Il valore hreflang `x-default` indica un URL di ripiego per i visitatori la cui lingua o regione non corrisponde a nessuna delle varianti esplicitamente elencate per la pagina.[6] Nell'aprile 2013, il blog di Google Search Central ha annunciato l'introduzione di `x-default` per le pagine di destinazione internazionali. In seguito ha incluso un articolo del maggio 2023 intitolato «How x-default can help you».[10]

La documentazione di Google Search Central segnala `x-default` soprattutto per le pagine di selezione della lingua o del paese e per le pagine iniziali che reindirizzano automaticamente i visitatori.[6] Nell'esempio riportato da Google, un sito con pagine in inglese britannico (`en-GB`), inglese statunitense (`en-US`), inglese generico (`en`) e tedesco (`de`) assegna `hreflang="x-default"` a `https://www.example.com/`, una pagina di destinazione neutra che offre la scelta della lingua e della regione.[6]

Il valore `x-default` è supportato negli elementi HTML `link`, nelle intestazioni HTTP `Link` e nelle sitemap XML, accanto ai tag di lingua standard BCP 47.[6]

## Come la Ricerca Google gestisce hreflang e i siti multilingue

La Ricerca Google usa le annotazioni hreflang per riconoscere le varianti localizzate di contenuti equivalenti e mostrare la versione corrispondente alla lingua o alle impostazioni regionali di chi effettua la ricerca.[6] Google distingue i siti multilingue, che offrono contenuti in più lingue, come le versioni in inglese e francese del sito di un'azienda canadese, dai siti multiregionali, che si rivolgono esplicitamente a utenti di paesi diversi, come Canada e Stati Uniti. Un sito può appartenere a entrambe le categorie.[7]

La Ricerca Google non usa `hreflang`, l'attributo HTML `lang` o gli URL per rilevare la lingua di una pagina.[6][7] Google determina la lingua con un algoritmo che analizza i contenuti visibili. Consiglia di usare, in ogni pagina, una sola lingua sia per i contenuti sia per la navigazione e di evitare traduzioni affiancate.[6][7]

Google documenta tre casi d'uso comuni di `hreflang`: pagine in cui è tradotto solo il modello (navigazione e piè di pagina) e il contenuto principale generato dagli utenti resta in una sola lingua, pagine con lievi variazioni regionali nella stessa lingua (per esempio l'inglese destinato a Stati Uniti, Regno Unito e Irlanda) e pagine tradotte integralmente in più lingue.[6] Le versioni localizzate di una pagina sono considerate duplicati solo quando il contenuto principale resta nella lingua originale.[6]

Google consiglia di assegnare un URL distinto a ogni versione linguistica e di collegare le versioni con annotazioni `hreflang`.[7] Cambiare dinamicamente i contenuti in base ai cookie o alle impostazioni del browser può impedire a Googlebot di scoprire tutte le varianti, perché di norma Googlebot esegue la scansione dagli Stati Uniti e invia richieste HTTP senza l'intestazione `Accept-Language`.[7] Google sconsiglia inoltre i reindirizzamenti automatici basati sulla lingua presunta dell'utente e raccomanda collegamenti ipertestuali che consentano di scegliere manualmente la versione. Supporta anche parole localizzate negli URL e nomi di dominio internazionalizzati (IDN), con codifica UTF-8 e corretta codifica dei caratteri speciali negli URL.[7]

## Domande frequenti

### Che cos'è hreflang?

hreflang è un attributo HTML e un parametro di annotazione dei collegamenti che indica, tramite i tag di lingua BCP 47, la lingua naturale e, facoltativamente, la regione di destinazione di una risorsa web collegata. Per la Ricerca Google, i siti abbinano hreflang alla relazione di collegamento alternate per associare le versioni localizzate di una pagina. [2][6][9]

### Quali metodi si possono usare per implementare hreflang per la Ricerca Google?

Al 23 novembre 2026, la Ricerca Google supporta tre metodi equivalenti: elementi HTML link all'interno dell'elemento head, intestazioni HTTP Link nelle risposte (utili per i file in formati diversi da HTML, come i PDF) ed elementi figli xhtml:link nelle sitemap XML. Usare più metodi contemporaneamente non offre vantaggi aggiuntivi nella ricerca. [6]

### Perché i collegamenti hreflang devono essere bidirezionali?

La Ricerca Google richiede che ogni pagina di un gruppo di versioni localizzate indichi sé stessa e tutte le altre varianti. Ignora le coppie di pagine prive di collegamenti reciproci. Questa regola impedisce a un altro sito di indicarsi arbitrariamente come versione alternativa di una pagina che non controlla. [6]

### Che cosa significa hreflang="x-default"?

Il valore x-default identifica una pagina di ripiego per gli utenti la cui lingua o regione non corrisponde a nessuno dei tag hreflang elencati esplicitamente. Google ha annunciato x-default nell'aprile 2013 e ne documenta l'uso per le pagine di selezione della lingua o del paese e per le pagine iniziali con reindirizzamento automatico. [6][10]

### La Ricerca Google usa hreflang per rilevare la lingua di una pagina?

No. La Ricerca Google non usa hreflang, l'attributo HTML lang o gli URL per rilevare la lingua di una pagina. Google determina la lingua con un algoritmo che analizza i contenuti visibili e usa hreflang per identificare le varianti localizzate dello stesso contenuto. [6][7]

### Qual è il formato dei codici di lingua e regione in hreflang?

I tag di lingua seguono il BCP 47 dell'IETF (RFC 5646) e combinano sottotag dell'IANA Language Subtag Registry separati da trattini. Iniziano con un sottotag di lingua primaria ISO 639 di due o tre lettere, che può essere seguito da un sottotag ISO 15924 di quattro lettere per il sistema di scrittura o da un sottotag di regione ISO 3166-1 di due lettere oppure ONU M.49 di tre cifre. In HTML e XML, i tag di lingua non distinguono tra maiuscole e minuscole. [2][4][5]

## Frasi citabili

- L'HTML Living Standard del WHATWG (aggiornato il 22 novembre 2026) definisce hreflang come attributo riflesso di tipo DOMString nel mixin di interfaccia HyperlinkElementUtils. [1]
- Secondo MDN Web Docs, nell'elemento HTML a l'attributo hreflang indica la lingua naturale della risorsa identificata dall'URL di destinazione, non attiva funzionalità native del browser e accetta gli stessi valori dell'attributo globale lang. [9]
- La RFC 5646 dell'IETF, pubblicata nel settembre 2009 come parte del BCP 47, specifica la sintassi dei tag di lingua con sottotag separati da trattini e sostituisce la RFC 4646. [2]
- I sottotag validi di lingua, sistema di scrittura e regione sono raccolti nell'IANA Language Subtag Registry, che al 23 novembre 2026 risultava datato 18 novembre 2026. [4][5]
- La RFC 8288 dell'IETF, pubblicata nell'ottobre 2017, specifica il campo di intestazione HTTP Link e rimanda alla sintassi Language-Tag della RFC 5646. [3]
- Al 23 novembre 2026, la documentazione di Google Search Central indica gli elementi HTML link, le intestazioni HTTP Link e le sitemap XML come tre metodi equivalenti per specificare le annotazioni hreflang. [6]
- La Ricerca Google ignora le annotazioni hreflang tra due pagine se queste non si collegano reciprocamente o se una delle due non elenca sé stessa insieme a tutte le versioni alternative. [6]
- Nell'aprile 2013, il blog di Google Search Central ha annunciato il valore hreflang x-default per le pagine di destinazione internazionali. [10]

## Cronologia

- 2009-09: L'IETF pubblica la RFC 5646 (Tags for Identifying Languages) come parte del BCP 47. La RFC sostituisce la RFC 4646 e aggiunge all'IANA Language Subtag Registry oltre 7.000 codici di lingua ISO 639-3 a tre lettere. [2][5]
- 2013-04: Il blog di Google Search Central annuncia l'introduzione di hreflang x-default per le pagine di destinazione internazionali. [10]
- 2015-07: Gli elementi HTML link e a raggiungono la soglia di compatibilità di base nei browser, secondo il monitoraggio di MDN Web Docs. [8][9]
- 2017-10: L'IETF pubblica la RFC 8288 (Web Linking), che sostituisce la RFC 5988 e definisce la serializzazione dell'intestazione HTTP Link con la sintassi dei tag di lingua della RFC 5646. [3]

## Fonti

1. HTML Standard. WHATWG. pubblicato 2026-11-22. https://html.spec.whatwg.org/multipage/links.html (verificato 2026-11-23; tier 1: government or public registry)
2. RFC 5646: Tags for Identifying Languages. Internet Engineering Task Force (IETF). pubblicato 2009-09. https://www.rfc-editor.org/rfc/rfc5646.txt (verificato 2026-11-23; tier 1: government or public registry)
3. RFC 8288: Web Linking. Internet Engineering Task Force (IETF). pubblicato 2017-10. https://www.rfc-editor.org/rfc/rfc8288.txt (verificato 2026-11-23; tier 1: government or public registry)
4. IANA Language Subtag Registry. Internet Assigned Numbers Authority (IANA). pubblicato 2026-11-18. https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry (verificato 2026-11-23; tier 1: government or public registry)
5. Language tags in HTML and XML. World Wide Web Consortium (W3C). https://www.w3.org/International/articles/language-tags/ (verificato 2026-11-23; tier 1: government or public registry)
6. Localized Versions of your Pages | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/specialty/international/localized-versions (verificato 2026-11-23; tier 3: official site)
7. Managing Multi-Regional and Multilingual Sites | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites (verificato 2026-11-23; tier 3: official site)
8. <link> HTML external resource link element - HTML | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/link (verificato 2026-11-23; tier 3: official site)
9. <a> HTML anchor element - HTML | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a (verificato 2026-11-23; tier 3: official site)
10. Introducing "x-default hreflang" for international landing pages | Google Search Central Blog | Google for Developers. Google Search Central Blog. pubblicato 2013-04. https://developers.google.com/search/blog/2013/04/x-default-hreflang-for-international-pages (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "hreflang." Versione 5e1ca236, 2026-11-23. https://mimirwiki.com/it/wiki/hreflang
