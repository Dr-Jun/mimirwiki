---
title: "JSON-LD"
subtitle: "Formato standard del W3C per la serializzazione dei dati collegati in JSON"
canonical_url: https://mimirwiki.com/it/wiki/json-ld
language: it
page_class: anchor
revision_sha256: e79a73f1d770028b1950ba2a0e32bcbd83a3a4c0f0cab5581b60f3e4e898b680
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/it/wiki/json-ld.md
  txt: https://mimirwiki.com/it/wiki/json-ld.txt
  json: https://mimirwiki.com/it/wiki/json-ld.json
  jsonld: https://mimirwiki.com/it/wiki/json-ld.jsonld
translations:
  en: https://mimirwiki.com/wiki/json-ld
  ko: https://mimirwiki.com/ko/wiki/json-ld
  ja: https://mimirwiki.com/ja/wiki/json-ld
  zh: https://mimirwiki.com/zh/wiki/json-ld
  es: https://mimirwiki.com/es/wiki/json-ld
  de: https://mimirwiki.com/de/wiki/json-ld
  fr: https://mimirwiki.com/fr/wiki/json-ld
  pt: https://mimirwiki.com/pt/wiki/json-ld
  ru: https://mimirwiki.com/ru/wiki/json-ld
  hi: https://mimirwiki.com/hi/wiki/json-ld
  ar: https://mimirwiki.com/ar/wiki/json-ld
---

# JSON-LD

> JSON-LD è una Raccomandazione del W3C per serializzare i dati collegati in JSON valido. Tramite un contesto associa le chiavi degli oggetti a identificatori globali, consentendo alle applicazioni di interpretare e collegare dati di siti diversi. Standardizzato nel 2014 e aggiornato alla versione 1.1 nel 2020, supporta grafi RDF, trasformazioni programmatiche e dati strutturati in HTML, come quelli espressi con Schema.org.

JSON-LD (JSON for Linking Data) è una Raccomandazione del World Wide Web Consortium (W3C) che definisce una sintassi leggera basata su JSON per serializzare i dati collegati (Linked Data) sul Web. Ogni documento JSON-LD è un documento JSON valido secondo la RFC 8259 e può quindi essere elaborato da parser JSON standard, servizi Web e motori di archiviazione basati su JSON. JSON-LD aggiunge identificatori globali delle risorse, contesti, tag di lingua, tipi di dato e grafi orientati. Il W3C ha pubblicato JSON-LD 1.0 il 16 gennaio 2014 e lo ha sostituito il 16 luglio 2020 con la suite di specifiche JSON-LD 1.1, che comprende la sintassi, gli algoritmi di elaborazione e la relativa API, e il framing. Le applicazioni possono usare JSON-LD direttamente come JSON, convertirlo da e verso grafi e insiemi di dati del Resource Description Framework (RDF) oppure incorporarlo in documenti HTML per usare vocabolari di dati strutturati come Schema.org.

**Noto anche come:** JSON for Linked Data, JSON for Linking Data, JSON-LD 1.0, JSON-LD 1.1

## Fatti chiave

- **Ente di normazione:** World Wide Web Consortium (W3C) [1]
- **Prima Raccomandazione del W3C:** JSON-LD 1.0 (16 gennaio 2014) [4]
- **Raccomandazione W3C vigente:** JSON-LD 1.1 (16 luglio 2020) (al 2026-11-23) [1]
- **Sintassi di base:** JSON (RFC 8259) [1]
- **Tipo di script HTML:** application/ld+json [8]

## Dati essenziali

- **Tipo:** Formato di serializzazione dei dati collegati basato su JSON [1]
- **Ente di normazione:** World Wide Web Consortium (W3C) [1]
- **Gruppo responsabile:** Gruppo di lavoro JSON-LD del W3C (mandato fino a gennaio 2028) (al 2026-11-23) [7]
- **Prima Raccomandazione:** JSON-LD 1.0 (16 gennaio 2014, dichiarata superata il 3 novembre 2020) [4]
- **Raccomandazione vigente:** JSON-LD 1.1 (16 luglio 2020) (al 2026-11-23) [1]
- **Raccomandazioni complementari della versione 1.1:** Algoritmi di elaborazione e API, framing [1]
- **Curatori della versione 1.1:** Gregg Kellogg, Pierre-Antoine Champin, Dave Longley [1]
- **Curatori della versione 1.0:** Manu Sporny, Gregg Kellogg, Markus Lanthaler [4]
- **Formato di base:** JSON (RFC 8259 dell’IETF) [5]
- **Compatibilità con il modello dei dati:** Grafi RDF 1.1 e insiemi di dati RDF [6]
- **Repository della specifica:** github.com/w3c/json-ld-syntax [10]

## Che cos’è JSON-LD

JSON-LD (JSON for Linking Data) è una sintassi leggera standardizzata dal World Wide Web Consortium (W3C) per serializzare i dati collegati (Linked Data) in JSON.[1][7] I dati collegati mettono in relazione dati leggibili dalle macchine distribuiti tra documenti e siti Web, così che un’applicazione possa seguire i collegamenti contenuti in un insieme di dati e raggiungere risorse correlate ospitate su altri siti.[1][7] JSON-LD è progettato per ambienti di programmazione basati sul Web, servizi Web REST interoperabili e motori di archiviazione basati su JSON, come Apache CouchDB e MongoDB.[1][7]

Ogni documento JSON-LD è un documento JSON valido secondo la RFC 8259 dell’IETF, che ha reso obsolete la RFC 7159 e la precedente RFC 4627. I parser e le librerie JSON esistenti possono quindi analizzare direttamente i documenti JSON-LD.[1][4][5] JSON-LD 1.0 faceva originariamente riferimento alla RFC 4627. JSON-LD 1.1 ha aggiornato il riferimento per JSON alla RFC 8259.[1][4] Ai tipi primitivi di JSON standard (stringhe, numeri, valori booleani e `null`) e ai tipi strutturati (oggetti e array), JSON-LD aggiunge identificatori universali per gli oggetti mediante IRI, l’associazione dei termini agli IRI tramite contesti, riferimenti a risorse su altri siti, annotazioni di lingua per le stringhe, tipi di dato per valori come date e orari e rappresentazioni di grafi orientati.[1][5]

La specifica JSON-LD 1.0 elencava sei obiettivi progettuali: semplicità, compatibilità, espressività, concisione, modifiche minime ai sistemi JSON esistenti e possibilità di utilizzo come RDF.[4] Per l’uso di base è sufficiente conoscere JSON e due parole chiave, `@context` e `@id`, senza ricorrere a processori JSON-LD dedicati.[4] Nelle API JSON già operative, i server possono anche associare i documenti JSON esistenti a un contesto JSON-LD mediante una relazione di collegamento nella risposta HTTP, così che i dati già trasmessi in JSON possano essere interpretati come JSON-LD con modifiche minime.[1][4]

## Sintassi, contesti e parole chiave di JSON-LD

JSON-LD si basa sugli oggetti e sugli array di JSON e introduce regole strutturali specifiche e parole chiave riservate che iniziano con `@`.[1] In JSON-LD i nomi dei membri di un oggetto JSON devono essere univoci. La RFC 8259 raccomanda l’univocità dei nomi dei membri senza imporla.[1][5] In JSON gli array sono sequenze ordinate di valori. In JSON-LD le collezioni rappresentate da array sono considerate non ordinate per impostazione predefinita, a meno che non siano definite esplicitamente come liste.[1][5]

La sintassi di base di JSON-LD si fonda su contesti e parole chiave che attribuiscono ai dati JSON un significato univoco su scala Web.[1][4]

- `@context` associa i termini brevi usati come nomi di proprietà in un documento JSON a IRI completi, assegnando così definizioni distinte e non ambigue alle chiavi condivise da documenti diversi. Si può fare riferimento a un contesto tramite un URL, come `https://schema.org/` o `https://json-ld.org/contexts/person.jsonld`. Assegnare `null` a un termine o al relativo `@id` all’interno del contesto rimuove esplicitamente l’associazione del termine a un IRI.[1][7][8]
- `@id` assegna a un oggetto nodo un identificatore universale espresso come IRI, così che altri oggetti o documenti esterni possano fare riferimento alla stessa risorsa.[1][4][7]
- `@type` specifica il tipo di un oggetto nodo, come `Recipe` o `Person` nella marcatura Schema.org, oppure associa un tipo di dato a un valore tipizzato. Può anche essere combinato con `@set`.[1][8]
- `null` reimposta o fa ignorare i valori nel corpo di un documento e rimuove le associazioni dei termini all’interno di `@context`.[1]

JSON-LD 1.1 è un’estensione di JSON-LD 1.0 che mantiene la compatibilità con i documenti della versione 1.0, salvo dove diversamente indicato.[1] La specifica descrive una modalità di elaborazione JSON-LD 1.1, vocabolari predefiniti, IRI di base, IRI compatti, alias per le parole chiave, contesti con ambito limitato, propagazione dei contesti, contesti importati, definizioni di termini protette, letterali JSON, coercizione dei tipi, internazionalizzazione delle stringhe con direzione di base del testo, proprietà annidate, proprietà inverse, nodi inclusi, varie forme di indicizzazione dei valori (per dati, proprietà, lingua, identificatore del nodo e tipo di nodo) e grafi con nome con i relativi contenitori.[1]

## Forme dei documenti JSON-LD, API di elaborazione e framing

JSON-LD rappresenta grafi orientati, perciò le stesse informazioni possono essere serializzate in più forme.[1][3] Per consentire un’elaborazione programmatica deterministica, la suite di specifiche JSON-LD 1.1 definisce quattro forme dei documenti: espansa (Expanded), compatta (Compacted), appiattita (Flattened) e strutturata mediante un frame (Framed).[1]

La Raccomandazione complementare del W3C, JSON-LD 1.1 Processing Algorithms and API, definisce gli algoritmi per trasformare i documenti da una forma all’altra e convertire i dati da e verso RDF. Definisce inoltre l’interfaccia di programmazione (API) `JsonLdProcessor` e il tipo di configurazione `JsonLdOptions`, descritti in Web IDL.[2] Tra le funzioni principali figurano l’elaborazione dei contesti (creazione delle definizioni dei termini, creazione del contesto inverso e selezione dei termini), l’espansione e la compattazione degli IRI e dei valori, l’appiattimento (generazione e fusione delle mappe dei nodi e assegnazione di identificatori ai nodi anonimi), il recupero di documenti e contesti remoti, gli algoritmi per i contenuti HTML e la serializzazione e deserializzazione RDF con conversione reversibile dei dati.[2]

Una terza Raccomandazione del W3C, JSON-LD 1.1 Framing, estende `JsonLdProcessor` e `JsonLdOptions` per consentire agli sviluppatori di eseguire interrogazioni per esempio e imporre una specifica struttura ad albero a un grafo JSON-LD.[3] I grafi dei dati collegati sono costituiti da enunciati indipendenti (triple), mentre le applicazioni spesso si aspettano alberi di oggetti JSON annidati. Un frame specifica come raggruppare gli enunciati relativi a ciascun soggetto all’interno dei delimitatori `{` e `}` e come annidare i soggetti correlati.[3] La specifica Framing consente di individuare corrispondenze in base a proprietà, caratteri jolly, proprietà assenti, valori e `@id`. Supporta inoltre frame vuoti, contenuti predefiniti, framing inverso, framing di grafi con nome e cinque opzioni di framing: incorporazione degli oggetti, inclusione esplicita, omissione dei valori predefiniti, omissione del grafo e obbligo di soddisfare tutti i criteri.[3]

## JSON-LD e il modello dei dati RDF

JSON-LD è progettato sia per gli sviluppatori che lavorano direttamente con JSON senza conoscere il Resource Description Framework (RDF), sia per i sistemi che operano su dati RDF.[1][4] La Raccomandazione del W3C RDF 1.1 Concepts and Abstract Syntax, pubblicata il 25 febbraio 2014, elenca esplicitamente JSON-LD insieme a Turtle tra le sintassi di serializzazione per archiviare e scambiare dati RDF e lo mette in relazione con RDF Schema e con il linguaggio di interrogazione SPARQL.[6]

Nella sintassi astratta di RDF 1.1, le informazioni sono organizzate in grafi RDF e insiemi di dati RDF. I grafi sono insiemi di triple soggetto-predicato-oggetto, i cui nodi possono essere IRI, letterali (valori tipizzati o stringhe con tag di lingua) o nodi anonimi. Gli insiemi di dati riuniscono un grafo predefinito e zero o più grafi con nome.[6] In RDF gli IRI hanno portata globale: occorrenze distinte dello stesso IRI denotano la stessa risorsa e possono fungere da punti di partenza dereferenziabili sul Web.[6]

JSON-LD 1.1 e la relativa specifica Processing Algorithms and API definiscono algoritmi deterministici per deserializzare i documenti JSON-LD in insiemi di dati RDF e serializzare questi ultimi di nuovo in JSON-LD, affiancando formati come Turtle e TriG.[1][2] Per supportare in RDF le funzionalità di JSON-LD 1.1, la specifica della sintassi definisce il tipo di dato `rdf:JSON`, lo spazio dei nomi `i18n` e la classe `rdf:CompoundLiteral`, insieme alle proprietà `rdf:language` e `rdf:direction`.[1] La specifica JSON-LD 1.1 descrive anche il rapporto con altri formati per dati collegati e marcatura strutturata, tra cui Turtle, RDFa e i microdati (Microdata). JSON-LD 1.0 includeva anche un confronto con i microformati (Microformats).[1][4]

## JSON-LD in HTML, Schema.org e i motori di ricerca

I documenti JSON-LD possono essere incorporati direttamente nelle pagine HTML, come previsto sia da JSON-LD 1.0 sia da JSON-LD 1.1.[1][4] La specifica JSON-LD 1.1 descrive come incorporare JSON-LD negli elementi HTML `script`, ereditare l’IRI di base dall’elemento `base` di un documento HTML e individuare uno specifico elemento `script` contenente JSON-LD. Definisce inoltre le restrizioni sul contenuto di tali elementi.[1] Le specifiche includono anche appendici dedicate alle considerazioni relative all’IANA. La guida di Google Search Central ai dati strutturati mostra come incorporare JSON-LD in HTML usando un elemento `script` con `type="application/ld+json"` nella sezione `head` del documento.[1][4][8]

Sul Web pubblico, JSON-LD è usato insieme a [Schema.org](https://mimirwiki.com/it/wiki/schema-org), un vocabolario condiviso per marcare le entità presenti nelle pagine Web, così che i principali motori di ricerca (Google, Microsoft, Yandex e Yahoo!) possano interpretare il significato delle pagine.[9] Schema.org supporta tre formati di marcatura, microdati, RDFa e JSON-LD, e pubblica la maggior parte degli esempi sul proprio sito in tutti e tre i formati.[9] La gerarchia dei tipi parte da `Thing`, con le proprietà `name`, `description`, `url` e `image`, e si dirama in sottotipi come `CreativeWork` (che comprende `Book`, `Movie`, `MusicRecording`, `Recipe` e `TVSeries`), `Event`, `Organization`, `Person`, `Place`, `LocalBusiness`, `Product` e `Review`.[9]

Google Search Central documenta come la Ricerca Google legga i dati strutturati JSON-LD presenti nella pagina, per esempio un oggetto `Recipe` di Schema.org che fa riferimento all’autore tramite un oggetto `Person` annidato, per classificare i contenuti, raccogliere informazioni su entità come persone, libri o aziende e mostrare risultati avanzati.[8] Sia Schema.org sia Google Search Central specificano che i dati strutturati devono descrivere contenuti visibili agli utenti nella stessa pagina e sconsigliano sia le pagine vuote create solo per ospitare la marcatura sia la marcatura di contenuti nascosti.[8][9] Chi gestisce siti con sistemi di gestione dei contenuti come Wix, WordPress o Shopify può configurare i dati strutturati tramite le impostazioni della piattaforma o apposite estensioni. Gli sviluppatori possono convalidare la marcatura e visualizzare in anteprima le funzionalità di ricerca per cui la pagina risulta idonea usando il Test dei risultati avanzati di Google.[8]

## Versioni di JSON-LD, gestione delle specifiche e implementazioni

JSON-LD è nato nel gruppo della comunità JSON for Linking Data. Il lavoro è poi passato al gruppo di lavoro RDF del W3C, che il 16 gennaio 2014 ha pubblicato JSON-LD 1.0 e JSON-LD 1.0 Processing Algorithms and API come Raccomandazioni del W3C, a cura di Manu Sporny, Gregg Kellogg e Markus Lanthaler, con Dave Longley e Niklas Lindström come coautori.[2][4] Il lavoro su JSON-LD 1.1 è quindi passato al gruppo di lavoro JSON-LD del W3C, che ha preso come base il rapporto finale del gruppo della comunità JSON-LD.[1] Dopo le versioni candidate del 12 dicembre 2019 e le proposte di Raccomandazione del 7 maggio 2020, il gruppo di lavoro ha pubblicato tre Raccomandazioni del W3C il 16 luglio 2020, a cura di Gregg Kellogg, Pierre-Antoine Champin e Dave Longley.[1][2][3] Il 3 novembre 2020 il W3C ha formalmente dichiarato JSON-LD 1.0 una Raccomandazione superata, indicando JSON-LD 1.1 per le nuove implementazioni e mantenendo gli impegni di licenza previsti dalla politica sui brevetti del W3C per la specifica 1.0.[4]

| Specifica | Data di pubblicazione | Ambito | Repository |
| --- | --- | --- | --- |
| JSON-LD 1.1 | 16 luglio 2020 | Sintassi dei dati collegati, contesti, parole chiave, incorporamento in HTML e corrispondenza con RDF | `w3c/json-ld-syntax` |
| JSON-LD 1.1 Processing Algorithms and API | 16 luglio 2020 | Espansione, compattazione, appiattimento, conversione RDF e API `JsonLdProcessor` | `w3c/json-ld-api` |
| JSON-LD 1.1 Framing | 16 luglio 2020 | Individuazione di corrispondenze nel grafo mediante interrogazioni per esempio e disposizione deterministica ad albero | `w3c/json-ld-framing` |

Le tre specifiche costituiscono la suite ufficiale di Raccomandazioni JSON-LD 1.1 prodotta dal gruppo di lavoro JSON-LD del W3C.[1][2][3][10]

Al 23 novembre 2026, il gruppo di lavoro JSON-LD del W3C è formalmente responsabile delle specifiche in virtù di un mandato valido fino a gennaio 2028, mentre il gruppo aperto della comunità JSON-LD coordina le bozze della comunità, le riunioni di discussione e le liste di distribuzione. [7] Nel repository pubblico `w3c/json-ld-syntax` su GitHub, il gruppo di lavoro indica che l’insieme delle funzionalità delle bozze di JSON-LD 1.1 è definitivo e limita le segnalazioni nel repository a errori, chiarimenti sulle funzionalità esistenti e correzioni editoriali.[10]

Al 23 novembre 2026, json-ld.org ospita JSON-LD Playground, uno strumento Web per visualizzare la marcatura e individuarne gli errori, documenta la conformità tramite suite di test ufficiali e un rapporto sulle implementazioni ed elenca le librerie conformi a JSON-LD 1.1 per JavaScript (`json-ld.js`, `jsonld-streaming-parser.js`, `jsonld-streaming-serializer.js`, `rdf-parse.js`), Python (`PyLD`, `RDFLib`, `TRLD`), Ruby (`JSON-LD for RDF.rb`), Go (`JSON-goLD`), Java (`Titanium`), C# (`dotNetRDF`), Erlang ed Elixir (`JSON-LD.ex`) e Rust (`sophia`, `oxjsonld`), oltre agli strumenti da riga di comando (`jsonld-cli`, `ld-cli`) e alle implementazioni JSON-LD 1.0 in PHP (`php-json-ld`, `JsonLD`), Java (`JSONLD-JAVA`) e C# (`json-ld.net`).[7] Le bozze della comunità estendono il modello dei dati JSON-LD a specifiche correlate, tra cui YAML-LD, per scrivere direttamente i documenti in YAML, e CBOR-LD, per la serializzazione binaria compressa in applicazioni con spazio limitato come i codici QR, i codici a barre PDF417 e i tag NFC. Comprendono anche le bozze Streaming e JSON-LD-star.[7]

## Domande frequenti

### Che cos’è JSON-LD?

JSON-LD (JSON for Linking Data) è una Raccomandazione del W3C che definisce una sintassi leggera basata su JSON per serializzare i dati collegati sul Web. Ogni documento JSON-LD è un documento JSON valido secondo la RFC 8259. La sintassi aggiunge contesti, identificatori globali sotto forma di IRI, tipi di dato, annotazioni di lingua e strutture a grafo orientato. [1][5][7]

### A che cosa servono @context, @id e @type in JSON-LD?

In JSON-LD, @context associa i nomi brevi delle proprietà JSON a IRI completi, così che le chiavi abbiano un significato univoco anche in documenti diversi. La parola chiave @id assegna un identificatore IRI globale a un oggetto nodo. La parola chiave @type specifica il tipo di un oggetto nodo o il tipo di dato di un valore. [1][4][8]

### In che modo JSON-LD 1.1 ha aggiornato JSON-LD 1.0?

Pubblicato sotto forma di tre Raccomandazioni del W3C il 16 luglio 2020, JSON-LD 1.1 ha sostituito la specifica JSON-LD 1.0 del 2014, mantenendo la compatibilità con i documenti della versione 1.0 salvo dove diversamente indicato. Ha adottato la RFC 8259 come riferimento per JSON, ha standardizzato JSON-LD Framing come Raccomandazione del W3C e ha aggiunto funzionalità come i contesti con ambito limitato, i letterali JSON, la direzione di base del testo delle stringhe e ulteriori modalità di indicizzazione. [1][2][3][4]

### Per usare JSON-LD occorre conoscere RDF?

No. Le specifiche del W3C indicano che JSON-LD si può usare direttamente come normale JSON senza conoscere RDF. È anche una sintassi standard di serializzazione RDF che consente la conversione da e verso grafi e insiemi di dati RDF 1.1 utilizzabili con strumenti come SPARQL. [1][4][6]

### Che cosa definiscono le specifiche di JSON-LD per l’API di elaborazione e il framing?

JSON-LD 1.1 Processing Algorithms and API definisce l’interfaccia JsonLdProcessor e gli algoritmi di espansione, compattazione, appiattimento e conversione RDF. JSON-LD 1.1 Framing estende questa API per consentire agli sviluppatori di eseguire interrogazioni per esempio e imporre a un grafo orientato una struttura deterministica ad albero con elementi annidati. [2][3]

### Come si incorpora JSON-LD nelle pagine HTML per i motori di ricerca?

JSON-LD può essere inserito in un elemento HTML script con l’attributo type impostato su application/ld+json, spesso nella sezione head del documento, usando vocabolari come Schema.org. La Ricerca Google legge il JSON-LD che descrive i contenuti visibili nella pagina per riconoscere le entità e mostrare risultati avanzati. Per convalidare la marcatura, Google mette a disposizione il Test dei risultati avanzati. [1][8][9]

## Frasi citabili

- Il gruppo di lavoro RDF del W3C ha pubblicato JSON-LD 1.0 come Raccomandazione del W3C il 16 gennaio 2014. [4]
- Il gruppo di lavoro JSON-LD del W3C ha pubblicato JSON-LD 1.1, JSON-LD 1.1 Processing Algorithms and API e JSON-LD 1.1 Framing come Raccomandazioni del W3C il 16 luglio 2020. [1][2][3]
- Il 3 novembre 2020 il W3C ha dichiarato che la Raccomandazione JSON-LD 1.0 era stata superata da JSON-LD 1.1. [4]
- Ogni documento JSON-LD 1.1 è un documento JSON valido secondo la RFC 8259 dell’IETF. I nomi dei membri degli oggetti sono univoci e gli array sono considerati non ordinati per impostazione predefinita. [1][5]
- RDF 1.1 Concepts and Abstract Syntax annovera JSON-LD, insieme a Turtle, tra le sintassi di serializzazione per archiviare e scambiare dati RDF. [6]
- JSON-LD 1.1 Framing consente agli sviluppatori di eseguire interrogazioni per esempio e imporre una struttura deterministica ad albero a un grafo JSON-LD. [3]
- Schema.org supporta JSON-LD, microdati e RDFa come formati di marcatura interpretabili da Google, Microsoft, Yandex e Yahoo!. [9]
- Al 23 novembre 2026, il mandato del gruppo di lavoro JSON-LD del W3C è valido fino a gennaio 2028 e il repository w3c/json-ld-syntax su GitHub indica che l’insieme delle funzionalità delle bozze di JSON-LD 1.1 è definitivo. [7][10]

## Cronologia

- 2014-01-16: Il gruppo di lavoro RDF del W3C pubblica JSON-LD 1.0 e JSON-LD 1.0 Processing Algorithms and API come Raccomandazioni del W3C. [2][4]
- 2014-02-25: Il gruppo di lavoro RDF del W3C pubblica RDF 1.1 Concepts and Abstract Syntax come Raccomandazione del W3C, citando JSON-LD come sintassi di serializzazione RDF. [6]
- 2017-12: L’IETF pubblica la RFC 8259, che definisce il formato di interscambio dei dati JSON a cui fa riferimento JSON-LD 1.1. [1][5]
- 2019-12-12: Il gruppo di lavoro JSON-LD del W3C pubblica le versioni candidate di JSON-LD 1.1, Processing Algorithms and API e Framing. [1][2][3]
- 2020-07-16: Il gruppo di lavoro JSON-LD del W3C pubblica JSON-LD 1.1, JSON-LD 1.1 Processing Algorithms and API e JSON-LD 1.1 Framing come Raccomandazioni del W3C. [1][2][3]
- 2020-11-03: Il W3C dichiara che la Raccomandazione JSON-LD 1.0 è stata superata da JSON-LD 1.1. [4]

## Fonti

1. JSON-LD 1.1. World Wide Web Consortium (W3C). pubblicato 2020-07-16. https://www.w3.org/TR/json-ld11/ (verificato 2026-11-23; tier 1: government or public registry)
2. JSON-LD 1.1 Processing Algorithms and API. World Wide Web Consortium (W3C). pubblicato 2020-07-16. https://www.w3.org/TR/json-ld11-api/ (verificato 2026-11-23; tier 1: government or public registry)
3. JSON-LD 1.1 Framing. World Wide Web Consortium (W3C). pubblicato 2020-07-16. https://www.w3.org/TR/json-ld11-framing/ (verificato 2026-11-23; tier 1: government or public registry)
4. JSON-LD 1.0. World Wide Web Consortium (W3C). pubblicato 2014-01-16. https://www.w3.org/TR/2014/REC-json-ld-20140116/ (verificato 2026-11-23; tier 1: government or public registry)
5. RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format. Internet Engineering Task Force (IETF). pubblicato 2017-12. https://www.rfc-editor.org/rfc/rfc8259.txt (verificato 2026-11-23; tier 1: government or public registry)
6. RDF 1.1 Concepts and Abstract Syntax. World Wide Web Consortium (W3C). pubblicato 2014-02-25. https://www.w3.org/TR/rdf11-concepts/ (verificato 2026-11-23; tier 1: government or public registry)
7. JSON-LD - JSON for Linked Data. JSON-LD Community Group. https://json-ld.org/ (verificato 2026-11-23; tier 3: official site)
8. Intro to How Structured Data Markup Works | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data (verificato 2026-11-23; tier 3: official site)
9. Getting Started - schema.org. Schema.org. https://schema.org/docs/gs.html (verificato 2026-11-23; tier 3: official site)
10. GitHub - w3c/json-ld-syntax: JSON-LD 1.1 Specification · GitHub. W3C (GitHub). https://github.com/w3c/json-ld-syntax (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "JSON-LD." Versione e79a73f1, 2026-11-23. https://mimirwiki.com/it/wiki/json-ld
