---
title: "robots.txt"
subtitle: "File di testo semplice del protocollo di esclusione dei robot (RFC 9309) che indica ai crawler web a quali URI possono accedere"
canonical_url: https://mimirwiki.com/it/wiki/robots-txt
language: it
page_class: anchor
revision_sha256: 1ef07b697d8f14b5e11cf9ca3064d79f8d4ff798c76adebebb4c8db7203eee76
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/it/wiki/robots-txt.md
  txt: https://mimirwiki.com/it/wiki/robots-txt.txt
  json: https://mimirwiki.com/it/wiki/robots-txt.json
  jsonld: https://mimirwiki.com/it/wiki/robots-txt.jsonld
translations:
  en: https://mimirwiki.com/wiki/robots-txt
  ko: https://mimirwiki.com/ko/wiki/robots-txt
  ja: https://mimirwiki.com/ja/wiki/robots-txt
  zh: https://mimirwiki.com/zh/wiki/robots-txt
  es: https://mimirwiki.com/es/wiki/robots-txt
  de: https://mimirwiki.com/de/wiki/robots-txt
  fr: https://mimirwiki.com/fr/wiki/robots-txt
  pt: https://mimirwiki.com/pt/wiki/robots-txt
  ru: https://mimirwiki.com/ru/wiki/robots-txt
  hi: https://mimirwiki.com/hi/wiki/robots-txt
  ar: https://mimirwiki.com/ar/wiki/robots-txt
---

# robots.txt

> robots.txt è un file di testo semplice nella radice di un sito (/robots.txt) che indica ai crawler a quali URI possono accedere secondo il protocollo di esclusione dei robot (RFC 9309). Martijn Koster definì la convenzione nel 1994 e l’IETF la standardizzò nel settembre 2022. Le regole sono indicative e non conferiscono autorizzazioni all’accesso.

robots.txt è un file di testo semplice con codifica UTF-8, pubblicato nel percorso radice /robots.txt di un servizio web o FTP. Specifica a quali URI i client automatizzati, detti crawler, possono o non possono accedere secondo il protocollo di esclusione dei robot (Robots Exclusion Protocol, REP). Martijn Koster documentò per la prima volta la convenzione nel giugno 1994, in seguito a un consenso raggiunto in una mailing list. Nel settembre 2022 l’Internet Engineering Task Force (IETF) la pubblicò come RFC 9309 nel percorso di standardizzazione (Standards Track). Il file è organizzato in gruppi identificati da User-agent, con regole Allow e Disallow per i percorsi e record facoltativi come Sitemap. La RFC 9309 definisce queste regole come indicazioni che i crawler sono invitati a rispettare. Il protocollo non conferisce autorizzazioni all’accesso e non impone tecnicamente il rispetto delle regole.

**Noto anche come:** /robots.txt, Protocollo di esclusione dei robot (Robots Exclusion Protocol), REP, RFC 9309, Standard di esclusione dei robot (Robots Exclusion Standard)

## Fatti chiave

- **Standard:** RFC 9309 (IETF Standards Track, settembre 2022) [1]
- **Autore originario e data:** Martijn Koster (consenso in mailing list del 30 giugno 1994) [4]
- **Posizione canonica:** /robots.txt nella radice del servizio (UTF-8, text/plain) [1]
- **Direttive principali:** User-agent, Allow, Disallow (più Sitemap, facoltativa) [1]
- **Dimensione massima per Google:** 500 KiB. Il contenuto oltre il limite viene ignorato (al 2026-11-23) [6]

## Dati essenziali

- **Nome del protocollo:** Protocollo di esclusione dei robot (Robots Exclusion Protocol, REP) [1]
- **Specifica IETF:** RFC 9309 (Proposed Standard, settembre 2022) [3]
- **Autori della RFC 9309:** Martijn Koster, Gary Illyes, Henner Zeller, Lizzi Sassman [3]
- **Data del consenso originario:** 1994-06-30 [4]
- **Percorso del file:** /robots.txt (tutto in minuscolo, nella directory radice) [1]
- **Codifica e tipo di contenuto:** UTF-8, text/plain [1]
- **Direttive standardizzate:** User-agent, Allow, Disallow [1]
- **Caratteri speciali:** # (commento), * (carattere jolly), $ (fine della corrispondenza) [1]
- **Dimensione massima per Google:** 500 KiB (al 2026-11-23) [6]
- **Durata predefinita della cache di Google:** Fino a 24 ore (al 2026-11-23) [6]
- **Parser di riferimento in C++:** github.com/google/robotstxt (licenza Apache-2.0) [8]
- **Gruppo di lavoro IETF correlato:** AI Preferences (aipref), attivo con il mandato charter-ietf-aipref-01 (al 2026-11-23) [2]

## Che cos’è robots.txt e come è nato

robots.txt è un file di testo semplice disponibile nel percorso radice di un sito web o di un host FTP. Secondo il protocollo di esclusione dei robot (REP), indica a quali URI possono accedere i crawler automatizzati.[1][5] I gestori del servizio pubblicano il file affinché i client automatizzati, come i crawler dei motori di ricerca che seguono i link per l’indicizzazione, possano individuare i percorsi da evitare prima di richiedere le risorse del sito.[1][7]

Martijn Koster documentò per la prima volta il protocollo in «A Standard for Robot Exclusion», riportando il consenso raggiunto il 30 giugno 1994 nella mailing list `robots` (`robots-request@nexor.co.uk`) e discusso nella mailing list Technical World Wide Web (`www-talk@info.cern.ch`).[1][4] Il documento affrontava problemi verificatisi nel 1993 e nel 1994. I robot del web, chiamati anche *wanderer* o *spider*, sovraccaricavano i server con richieste ravvicinate, recuperavano ripetutamente gli stessi file oppure esploravano alberi virtuali molto profondi, contenuti temporanei o duplicati e script CGI con effetti collaterali, come la registrazione di voti.[4] Si scelse un unico file in `/robots.txt` perché qualunque server web esistente poteva servirlo senza configurazioni aggiuntive, i crawler potevano ottenere le regole con una sola richiesta e il nome rispettava le convenzioni dei sistemi operativi con un rischio minimo di conflitti.[4]

Per 25 anni il REP fu uno standard di fatto, privo del riconoscimento formale di un ente di normazione. Era documentato nella specifica del 1994 e nella bozza Internet (Internet-Draft) del 1997 intitolata «A Method for Web Robots Control».[4][5][8] Il formato originario del 1994 prevedeva soltanto i campi `User-agent` e `Disallow`, senza il campo `Allow` né la possibilità di usare caratteri jolly per le corrispondenze.[4][5] Nel settembre 2022 l’Internet Engineering Task Force (IETF) pubblicò la RFC 9309 («Robots Exclusion Protocol») come Proposed Standard nello Standards Track. La specifica fu redatta da Martijn Koster, Gary Illyes, Henner Zeller e Lizzi Sassman a partire dalla bozza individuale `draft-koster-rep`, con Murray Kucherawy come direttore d’area responsabile.[1][3] La RFC 9309 introdusse una grammatica formale per il protocollo, standardizzò `Allow` e i caratteri jolly e definì regole per la gestione degli errori e della cache.[1]

## Posizione, formato e ambito di applicazione di robots.txt

Il file robots.txt deve essere collocato nella directory radice del servizio, nel percorso `/robots.txt` scritto interamente in minuscolo. L’URI ha la forma `scheme:[//authority]/robots.txt`, come in `https://www.example.com/robots.txt` o `ftp://ftp.example.com/robots.txt`.[1][5] La RFC 9309 richiede che il file sia codificato in UTF-8 (RFC 3629) e servito con il tipo di contenuto `text/plain` (RFC 2046), con terminatori di riga CR, LF o CRLF.[1][6] L’implementazione di Ricerca Google supporta HTTP e HTTPS, sui quali il file viene recuperato con una richiesta HTTP GET non condizionale, e FTP, per il quale usa il comando `RETR` in modalità anonima.[6]

Le regole di un file robots.txt valgono esclusivamente per l’host, il protocollo e il numero di porta da cui viene recuperato.[6] La documentazione di Google precisa questi limiti:[6]

- **Sottodomini e sottodirectory**: il file in `https://example.com/robots.txt` non si applica a `https://other.example.com/`. Un file in una sottodirectory, come `/folder/robots.txt`, non è valido.
- **Protocolli e porte**: le regole per `https://example.com/` non valgono per `http://example.com/` o `ftp://example.com/`. Le porte standard (80 per HTTP, 443 per HTTPS, 21 per FTP) sono equivalenti alla porta implicita del nome host, mentre le porte non standard, come `:8181`, richiedono un file proprio.
- **IDN e indirizzi IP**: i nomi di dominio internazionalizzati (IDN) sono equivalenti alle rispettive rappresentazioni in Punycode (RFC 3492). Se l’host è indicato con un indirizzo IP, il file si applica soltanto alla scansione effettuata tramite quell’indirizzo.

Al 23 novembre 2026, Google impone una dimensione massima di 500 kibibyte (KiB) per robots.txt e ignora il contenuto oltre quel limite.[6] Il parser di Google ignora anche le righe non valide e un eventuale indicatore Unicode dell’ordine dei byte (BOM) all’inizio del file, applicando le regole valide presenti nella risposta.[6]

## Direttive, sintassi e regole di corrispondenza di robots.txt

La sintassi di robots.txt definita nella RFC 9309 usa la forma aumentata di Backus-Naur (Augmented Backus-Naur Form, ABNF, RFC 5234) per organizzare le righe con coppie chiave-valore in gruppi. Ciascun gruppo è composto da una o più righe `User-agent` seguite da regole `Allow` e `Disallow`.[1] Nei nomi dei campi non si distingue tra maiuscole e minuscole, i commenti iniziano con `#` e i crawler dovrebbero ignorare le regole `Allow` e `Disallow` che precedono la prima riga `User-agent`.[1][4][6]

| Direttiva o simbolo | Funzione nella RFC 9309 e nelle implementazioni dei crawler |
| --- | --- |
| `User-agent` | Identifica il crawler destinatario tramite un identificatore di prodotto (*product token*) composto da lettere ASCII, `_` o `-`, oppure tramite `*` per le regole predefinite. Il confronto non distingue tra maiuscole e minuscole.[1] |
| `Disallow` | Specifica un prefisso di percorso URI che inizia con `/` e a cui il crawler corrispondente non dovrebbe accedere. Un valore vuoto non impone restrizioni.[1][6] |
| `Allow` | Specifica un prefisso di percorso URI che inizia con `/` e a cui il crawler corrispondente può accedere. Serve a consentire l’accesso a sottopercorsi di directory escluse.[1][6] |
| `Sitemap` | Record aggiuntivo che la RFC 9309 consente senza chiudere il gruppo. Google lo supporta indicando l’URL completo di una sitemap.[1][6] |

Ogni crawler seleziona il proprio identificatore di prodotto, che dovrebbe comparire come sottostringa nell’intestazione HTTP `User-Agent` (RFC 9110), e combina le regole di tutti i gruppi che corrispondono a tale identificatore.[1] Se non trova un gruppo specifico, segue il gruppo `User-agent: *`, se presente. Se non esiste nessuno dei due gruppi o il file è vuoto, non si applicano regole.[1][4] Il confronto parte dal primo ottetto del percorso e dovrebbe distinguere tra maiuscole e minuscole.[1] Prima del confronto, gli ottetti non ASCII e i caratteri riservati dalla RFC 3986 devono essere codificati con il meccanismo percentuale (*percent-encoding*), mentre i caratteri ASCII non riservati già codificati in questo modo devono essere decodificati.[1] La RFC 9309 richiede il supporto di tre caratteri speciali: `#` per i commenti, `*` per zero o più occorrenze di qualsiasi carattere e `$` per indicare la fine dello schema di corrispondenza. I caratteri letterali `*` e `$` vengono confrontati come `%2A` e `%24`.[1]

Se più regole corrispondono a un URI, i crawler devono applicare la più specifica, ossia quella il cui schema contiene il maggior numero di ottetti.[1] A parità di specificità tra una regola `Allow` e una `Disallow`, dovrebbe prevalere `Allow`. L’accesso all’URI `/robots.txt` è implicitamente consentito.[1] Secondo la RFC 9309, i crawler possono interpretare altri record, come quelli per le sitemap, purché questi non interferiscano con l’analisi dei gruppi.[1] Google supporta `user-agent`, `allow`, `disallow` e `sitemap`, ma non `crawl-delay`.[6] Secondo il protocollo Sitemaps, una sitemap XML è un documento UTF-8 con elemento `<urlset>` e voci `<url>` e `<loc>`. Ogni file può contenere fino a 50.000 URL e occupare al massimo 50 MB (52.428.800 byte) senza compressione. Più sitemap possono essere elencate in un file `<sitemapindex>`.[10]

Per ridurre le differenze di interpretazione tra implementazioni, Google ha pubblicato con licenza Apache-2.0 la libreria C++ che usa in produzione per analizzare robots.txt e valutare le corrispondenze, nel repository `github.com/google/robotstxt`.[8] Il repository include un eseguibile di test da riga di comando (`robots_main`) che verifica uno user agent e un URI conforme alla RFC 3986 rispetto a un file robots.txt locale. Restituisce il codice di uscita 0 se l’accesso è consentito e 1 se è vietato.[8]

## Gestione dei codici di stato HTTP e della cache di robots.txt

I crawler decidono come applicare le regole di robots.txt in base al codice di stato HTTP o all’esito della richiesta di rete con cui tentano di recuperare `/robots.txt`.[1][6] La RFC 9309 distingue tra accesso riuscito, reindirizzamenti, risposte che indicano l’indisponibilità del file ed errori che lo rendono irraggiungibile. I motori di ricerca pubblicano inoltre informazioni sui propri timeout e sulle politiche di cache.[1][6]

| Classe di risposta | Specifica RFC 9309 | Comportamento dei crawler di Google (al 23 novembre 2026) |
| --- | --- | --- |
| `2xx` (Successo) | Analizzare il file e rispettare le regole valide.[1] | Elaborano il file robots.txt ricevuto.[6] |
| `3xx` (Reindirizzamento) | Seguire almeno cinque reindirizzamenti consecutivi, per esempio 301 o 302, anche tra autorità diverse, e applicare le regole recuperate all’autorità iniziale. Dopo più di cinque reindirizzamenti, il crawler può considerare il file non disponibile.[1] | Seguono almeno cinque reindirizzamenti, poi si fermano e trattano la risposta come un 404. Non seguono i reindirizzamenti logici tramite frame, JavaScript o meta refresh.[6] |
| `4xx` (Non disponibile) | I codici HTTP da 400 a 499 indicano che il file non è disponibile. I crawler possono accedere a qualunque risorsa del server.[1] | Trattano tutti gli errori 4xx, eccetto il 429, come assenza di robots.txt e quindi di restrizioni alla scansione. I codici 4xx diversi da 429, compresi 401 e 403, non riducono la frequenza di scansione.[6] |
| `5xx` ed errori di rete (Irraggiungibile) | I codici HTTP da 500 a 599 e gli errori di rete lasciano il file indefinito. I crawler devono presumere che ogni accesso sia vietato.[1] | Sospendono la scansione per 12 ore mentre riprovano a recuperare il file. Per i 30 giorni successivi usano l’ultima copia valida in cache, oppure presumono che non ci siano restrizioni se non ne hanno una. Dopo 30 giorni, trattano come privo di restrizioni un sito generalmente raggiungibile, oppure interrompono la scansione se il sito presenta problemi generali di disponibilità.[6] |

Google tratta come errori del server 5xx anche gli errori DNS, i timeout, le risposte non valide, le connessioni reimpostate o interrotte e gli errori nella trasmissione HTTP a blocchi (*chunked encoding*).[6] In caso di risposta HTTP 503, Google riprova a recuperare robots.txt con maggiore frequenza.[6]

Al 23 novembre 2026, Google conserva in genere il contenuto di robots.txt in cache per un massimo di 24 ore. Può conservare la copia più a lungo se i tentativi di aggiornamento falliscono per timeout o errori 5xx e può condividere le regole in cache tra crawler diversi.[6] Google può anche aumentare o ridurre la durata della cache in base alla direttiva `max-age` dell’intestazione di risposta HTTP `Cache-Control`.[6]

## Limiti delle regole di robots.txt, sicurezza e indicizzazione

La RFC 9309 precisa che le regole di robots.txt non costituiscono un’autorizzazione all’accesso. Il rispetto delle regole dipende dalla scelta di ogni crawler di attenersi al protocollo.[1][7] La specifica originaria del 1994 osservava che nessun soggetto fa rispettare le regole e che non vi sono garanzie che tutti i robot, presenti o futuri, le seguano.[4] I client automatizzati malevoli ignorano abitualmente robots.txt. Tra questi rientrano gli scanner di vulnerabilità e gli strumenti usati dagli spammer per raccogliere indirizzi email.[5]

Poiché `/robots.txt` è pubblicamente accessibile a qualsiasi client, elencarvi dei percorsi rende visibili le directory del server che l’amministratore vuole escludere dalla scansione.[5] Sia robotstxt.org sia Google spiegano che robots.txt non può tenere nascosti i contenuti riservati e che per proteggere i file privati occorrono controlli di accesso, come una password.[5][7] Google documenta inoltre che il REP non si applica agli strumenti di recupero attivati dagli utenti, per esempio per la sottoscrizione a feed, né ai crawler usati per tutelare la sicurezza degli utenti, per esempio per analizzare il malware.[6]

Per i motori di ricerca, robots.txt serve a regolare il traffico di scansione e il consumo di banda. L’indicizzazione dipende invece dal tipo di file e da direttive distinte.[7][9] Bloccare in robots.txt una pagina HTML, un PDF o un altro documento testuale impedisce a Google di eseguirne la scansione. Google può comunque indicizzare l’URL senza visitarlo se pagine esterne vi rimandano con un testo del link descrittivo e può mostrarlo come risultato di ricerca senza descrizione.[7] Per evitare che una pagina accessibile ai crawler compaia nei risultati di ricerca occorrono direttive a livello della pagina, come `noindex` nell’elemento HTML `<meta name="robots">` o nell’intestazione di risposta HTTP `X-Robots-Tag`, oppure una restrizione dell’accesso tramite autenticazione.[7][9] Per i file multimediali, come immagini, video e audio, Google documenta che robots.txt può impedirne la comparsa nei risultati di Ricerca Google. Bloccare file essenziali, come fogli di stile o script, può compromettere la visualizzazione e l’analisi da parte di Google delle pagine che dipendono da tali risorse.[7]

## robots.txt, IETF AIPREF e indicazione delle preferenze per i crawler di IA

Oltre a essere usato per la scansione dei motori di ricerca, robots.txt è citato nei lavori di standardizzazione su come esprimere preferenze riguardo all’impiego dei contenuti nello sviluppo, nella messa in opera e nell’uso dei modelli di intelligenza artificiale (IA).[2] Al 23 novembre 2026, il gruppo di lavoro AI Preferences (`aipref`) dell’IETF è attivo nell’area Web and Internet Transport (`wit`) con il mandato approvato `charter-ietf-aipref-01`. È presieduto da Mark Nottingham e Suresh Krishnan, con Mike Bishop come direttore d’area.[2]

Il mandato di `aipref` prevede tre risultati: un documento di vocabolario destinato allo Standards Track (`draft-ietf-aipref-vocab`), che descriva le preferenze sull’uso dei contenuti per l’IA indipendentemente dal meccanismo con cui vengono comunicate, specifiche destinate allo Standards Track (`draft-ietf-aipref-attach`), che definiscano come associare tali preferenze ai contenuti nei protocolli e nei formati dell’IETF, e un metodo standard per conciliare più espressioni di preferenza.[2] Al 23 novembre 2026, entrambe le bozze figurano nell’IETF Datatracker con scadenze fissate ad agosto 2026.[2] Il mandato indica esplicitamente tra i meccanismi di associazione gli URI noti (Well-Known URIs, RFC 8615), come quello del protocollo di esclusione dei robot (RFC 9309), e i campi delle intestazioni di risposta HTTP. Prevede inoltre il coordinamento con l’International Press Telecommunications Council (IPTC), la PLUS Coalition, il WHATWG e il W3C.[2]

In linea con il carattere indicativo delle regole della RFC 9309, il mandato di `aipref` esclude quattro ambiti: l’applicazione tecnica delle preferenze, i protocolli a livello applicativo per autenticare o autorizzare client e crawler, i registri delle preferenze sui contenuti e le misure di verifica o trasparenza per l’addestramento dell’IA.[2] Al di fuori degli enti di standardizzazione, anche i fornitori di infrastrutture hanno introdotto controlli che distinguono la reperibilità nelle ricerche dall’uso dei contenuti per l’addestramento dell’IA. Il 15 settembre 2026 [Cloudflare](https://mimirwiki.com/it/wiki/cloudflare) ha annunciato controlli e una designazione denominata «Accountable», parte di un modello condiviso con Apple, Google e Microsoft che permette ai gestori dei siti di restare reperibili nelle ricerche vietando l’uso dei contenuti per l’addestramento dell’IA.[11]

## Domande frequenti

### Che cos’è un file robots.txt?

robots.txt è un file di testo semplice con codifica UTF-8, collocato in /robots.txt nella directory radice di un host web o FTP secondo il protocollo di esclusione dei robot (RFC 9309). Indica ai crawler automatizzati a quali percorsi URI dell’host possono o non possono accedere. Martijn Koster documentò la convenzione nel giugno 1994 e l’IETF pubblicò la RFC 9309 nel settembre 2022. [1][4]

### Quali direttive di robots.txt prevede la RFC 9309?

La RFC 9309 standardizza tre direttive principali, User-agent, Allow e Disallow, e tre caratteri speciali: # per i commenti, * come carattere jolly per sequenze di caratteri e $ per far coincidere la fine della corrispondenza con la fine del percorso. I crawler possono interpretare anche record aggiuntivi come Sitemap senza interrompere l’analisi del gruppo. Al 23 novembre 2026, Google supporta User-agent, Allow, Disallow e Sitemap, ma non crawl-delay. [1][6]

### Come gestiscono i crawler gli errori HTTP 4xx e 5xx per robots.txt?

Secondo la RFC 9309, le risposte HTTP da 400 a 499 indicano che robots.txt non è disponibile e i crawler possono accedere a qualsiasi risorsa del server. Le risposte da 500 a 599 indicano invece che il file è irraggiungibile e i crawler devono presumere che ogni accesso sia vietato. Al 23 novembre 2026, per gli errori 4xx diversi da 429, Google presume che non vi siano restrizioni alla scansione. In caso di errore 5xx, sospende la scansione per 12 ore, poi usa l’ultima copia in cache per un massimo di 30 giorni. [1][6]

### Qual è la dimensione massima di robots.txt per Google?

Al 23 novembre 2026, Google impone a robots.txt una dimensione massima di 500 kibibyte (KiB). Il parser di Google ignora il contenuto oltre quel limite. [6]

### robots.txt impedisce a una pagina web di comparire nei risultati di ricerca o protegge i file privati?

No. La RFC 9309 specifica che le regole di robots.txt non costituiscono un’autorizzazione all’accesso e che i crawler che non rispettano il protocollo possono ignorare il file. Google può indicizzare senza visitarlo l’URL di una pagina esclusa dalla scansione se altre pagine vi rimandano. Per escludere una pagina dai risultati o proteggere file privati occorrono meccanismi come l’elemento HTML meta robots, l’intestazione HTTP X-Robots-Tag o la protezione con password. [1][7][9]

### Che rapporto c’è tra il gruppo di lavoro IETF AIPREF e robots.txt?

Al 23 novembre 2026, il gruppo di lavoro AI Preferences (aipref) dell’IETF è attivo e ha il mandato di standardizzare un vocabolario e i meccanismi di associazione, a livello di protocollo, per esprimere preferenze sulla raccolta e sul trattamento dei contenuti da parte dei sistemi di IA. Il mandato approvato prevede espressamente l’associazione di tali preferenze tramite URI noti (Well-Known URIs, RFC 8615), come quello del protocollo di esclusione dei robot (RFC 9309), e tramite campi delle intestazioni di risposta HTTP. [2]

## Frasi citabili

- Martijn Koster documentò per la prima volta il protocollo di esclusione dei robot dopo il consenso raggiunto in una mailing list il 30 giugno 1994. [1][4]
- Nel settembre 2022 l’IETF pubblicò il protocollo di esclusione dei robot come RFC 9309 nello Standards Track. [1][3]
- La RFC 9309 richiede che il file robots.txt sia codificato in UTF-8, abbia tipo di contenuto text/plain e sia servito nel percorso /robots.txt, scritto interamente in minuscolo. [1]
- Secondo la RFC 9309, i crawler applicano la regola di percorso più specifica in base alla lunghezza in ottetti. A parità di specificità tra Allow e Disallow, prevale Allow. [1]
- Secondo la RFC 9309, se la richiesta di robots.txt riceve una risposta HTTP da 400 a 499, i crawler possono accedere a qualunque risorsa del server. Con una risposta da 500 a 599, devono presumere che ogni accesso sia vietato. [1]
- Al 23 novembre 2026, Google impone un limite di 500 KiB per il file robots.txt e ignora il contenuto oltre tale limite. [6]
- Google documenta che bloccare una pagina web in robots.txt non impedisce al suo URL di comparire nei risultati di Ricerca Google se altre pagine vi rimandano. [7]
- Al 23 novembre 2026, il gruppo di lavoro AI Preferences (aipref) dell’IETF è attivo e ha il mandato di specificare come associare ai contenuti le preferenze relative all’IA tramite protocolli IETF, tra cui la RFC 9309, e campi delle intestazioni di risposta HTTP. [2]

## Cronologia

- 1994-06-30: In una mailing list si raggiunge il consenso su «A Standard for Robot Exclusion», scritto da Martijn Koster. [4]
- 1997: La bozza Internet «A Method for Web Robots Control» documenta il meccanismo di esclusione basato su robots.txt. [5]
- 2022-09: L’IETF pubblica la RFC 9309 («Robots Exclusion Protocol») come Proposed Standard nello Standards Track. [1][3]
- 2026-09-15: Cloudflare annuncia, insieme ad Apple, Google e Microsoft, controlli e una designazione denominata «Accountable» che consentono ai siti di restare reperibili nelle ricerche vietando l’uso dei contenuti per l’addestramento dell’IA. [11]

## Fonti

1. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). pubblicato 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (verificato 2026-11-23; tier 1: government or public registry)
2. AI Preferences (aipref). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/aipref/about/ (verificato 2026-11-23; tier 1: government or public registry)
3. RFC 9309 - Robots Exclusion Protocol. Internet Engineering Task Force (IETF). pubblicato 2022-09. https://datatracker.ietf.org/doc/rfc9309/ (verificato 2026-11-23; tier 1: government or public registry)
4. A Standard for Robot Exclusion - The Web Robots Pages. robotstxt.org. pubblicato 1994-06-30. https://www.robotstxt.org/orig.html (verificato 2026-11-23; tier 3: official site)
5. About /robots.txt - The Web Robots Pages. robotstxt.org. https://www.robotstxt.org/robotstxt.html (verificato 2026-11-23; tier 3: official site)
6. How Google Interprets the robots.txt Specification | Google Crawling Infrastructure | Crawling infrastructure | Google for Developers. Google Search Central. https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec (verificato 2026-11-23; tier 3: official site)
7. Robots.txt Introduction and Guide | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/crawling-indexing/robots/intro (verificato 2026-11-23; tier 3: official site)
8. GitHub - google/robotstxt: The repository contains Google's robots.txt parser and matcher as a C++ library (compliant to C++11).. Google (GitHub). https://github.com/google/robotstxt (verificato 2026-11-23; tier 3: official site)
9. Robots.txt - Glossary | MDN. MDN Web Docs. pubblicato 2025-11-26. https://developer.mozilla.org/en-US/docs/Glossary/Robots.txt (verificato 2026-11-23; tier 3: official site)
10. sitemaps.org - Protocol. sitemaps.org. https://www.sitemaps.org/protocol.html (verificato 2026-11-23; tier 3: official site)
11. Have it both ways: stay discoverable in search while disallowing AI training | Cloudflare Blog. The Cloudflare Blog. pubblicato 2026-09-15. https://blog.cloudflare.com/accountable-mixed-use-ai-crawlers/ (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "robots.txt." Versione 1ef07b69, 2026-11-23. https://mimirwiki.com/it/wiki/robots-txt
