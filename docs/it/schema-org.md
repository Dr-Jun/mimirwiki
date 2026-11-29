---
title: "Schema.org"
subtitle: "Vocabolario condiviso per i dati strutturati, usato per annotare le pagine web destinate a motori di ricerca e altre applicazioni"
canonical_url: https://mimirwiki.com/it/wiki/schema-org
language: it
page_class: anchor
revision_sha256: 611bc98adb091abc4f3d64fbcd4504624f42c66b54b0232e896557d170f1aec3
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/it/wiki/schema-org.md
  txt: https://mimirwiki.com/it/wiki/schema-org.txt
  json: https://mimirwiki.com/it/wiki/schema-org.json
  jsonld: https://mimirwiki.com/it/wiki/schema-org.jsonld
translations:
  en: https://mimirwiki.com/wiki/schema-org
  ko: https://mimirwiki.com/ko/wiki/schema-org
  ja: https://mimirwiki.com/ja/wiki/schema-org
  zh: https://mimirwiki.com/zh/wiki/schema-org
  es: https://mimirwiki.com/es/wiki/schema-org
  de: https://mimirwiki.com/de/wiki/schema-org
  fr: https://mimirwiki.com/fr/wiki/schema-org
  pt: https://mimirwiki.com/pt/wiki/schema-org
  ru: https://mimirwiki.com/ru/wiki/schema-org
  hi: https://mimirwiki.com/hi/wiki/schema-org
  ar: https://mimirwiki.com/ar/wiki/schema-org
---

# Schema.org

> Schema.org è un vocabolario condiviso per i dati strutturati, fondato nel 2011 da Google, Microsoft, Yahoo e Yandex per descrivere entità come prodotti, ricette, eventi e organizzazioni nelle pagine web. Gli editori lo codificano con JSON-LD, Microdata o RDFa. Alla Versione 30.1 (2026-09-16) il vocabolario definisce 826 tipi e 1.540 proprietà, sotto licenza CC BY-SA 3.0.

Schema.org è un vocabolario collaborativo di tipi e proprietà utilizzato per incorporare dati strutturati nelle pagine web destinate a motori di ricerca e ad altre applicazioni. Fondato nel 2011 da Google, Microsoft, Yahoo e Yandex, il progetto mantiene una gerarchia condivisa a ereditarietà multipla derivata da RDF Schema e pubblica la propria rappresentazione canonica leggibile dalle macchine in RDF/Turtle. Gli editori web codificano i termini di Schema.org nelle pagine HTML usando JSON-LD, Microdata o RDFa. A partire dalla Versione 30.1 (pubblicata il 2026-09-16), il vocabolario definisce 826 tipi, 1.540 proprietà, 19 tipi di dato, 96 enumerazioni e 544 membri di enumerazione. L'evoluzione quotidiana è coordinata dal W3C Schema.org Community Group e dal suo repository pubblico su GitHub, mentre uno Steering Group approva le release formali.

**Noto anche come:** schema.org, vocabolario Schema.org, Schema markup

## Fatti chiave

- **Fondazione:** 2011 (Google, Microsoft, Yahoo, Yandex) [4]
- **Ultima release:** Versione 30.1 (2026-09-16) (al 2026-11-23) [2]
- **Dimensione del vocabolario:** 826 tipi, 1.540 proprietà, 19 tipi di dato, 96 enumerazioni, 544 membri di enumerazione (al 2026-11-23) [3]
- **Codifiche supportate:** JSON-LD, Microdata, RDFa [5]
- **Licenza degli schemi:** Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0) [6]

## Dati essenziali

- **Tipo:** Vocabolario condiviso per i dati strutturati del Web [1]
- **Fondazione:** 2011 [4]
- **Aziende fondatrici:** Google, Microsoft, Yahoo, Yandex [1]
- **Governance:** Steering Group di Schema.org e W3C Schema.org Community Group [1]
- **Presidente dello Steering Group:** R.V. Guha (al 2026-11-23) [1]
- **Community Group:** W3C Schema.org Community Group (510 partecipanti; avviato il 2015-03-31) (al 2026-11-23) [7]
- **Ultima release:** Versione 30.1 (2026-09-16) (al 2026-11-23) [2]
- **Dimensione del vocabolario:** 826 tipi, 1.540 proprietà, 19 tipi di dato, 96 enumerazioni, 544 membri di enumerazione (al 2026-11-23) [3]
- **Rappresentazione canonica:** RDF/Turtle [4]
- **Formati di markup:** JSON-LD, Microdata, RDFa [5]
- **Licenze:** CC BY-SA 3.0 (schemi, documentazione, esempi); Apache-2.0 (software del sito) [6]
- **Repository:** github.com/schemaorg/schemaorg (5.741 commit, 6,3 mila stelle) (al 2026-11-23) [8]

## Cos'è Schema.org

Schema.org è un'attività collaborativa che crea, mantiene e promuove schemi per i dati strutturati su Internet.[1] Google, Microsoft, Yahoo e Yandex hanno fondato Schema.org nel 2011 come iniziativa congiunta, sullo spirito di [sitemaps](https://mimirwiki.com/it/wiki/sitemaps) (`sitemaps.org`), in modo che i webmaster potessero adottare un unico vocabolario di markup compreso dai principali motori di ricerca.[4][6] Il nome di dominio `schema.org` è stato messo a disposizione dal progetto OpenDomain.[6]

Gli elementi HTML standard indicano ai browser come visualizzare il contenuto della pagina, ad esempio formattando un titolo con l'elemento `h1`, ma lasciano ambiguo il tipo di entità sottostante.[5] Schema.org aggiunge etichette esplicite leggibili dalle macchine per entità come film, persone, organizzazioni, prodotti ed eventi, così che i motori di ricerca e altri software possano interpretare il contenuto delle pagine in modo coerente tra siti diversi, riducendo la dipendenza da estrazioni automatiche soggette a errori.[5][6] Molti termini iniziali si ispirano a precedenti iniziative, tra cui Microformats, FOAF e OpenCyc.[6]

Schema.org opera come iniziativa collaborativa che documenta schemi supportati dai motori di ricerca partecipanti, distinta dagli organismi di standardizzazione formali come il W3C o l'IETF.[6] Le pagine web scritte in qualsiasi lingua possono includere markup di Schema.org, mentre i termini del vocabolario e la documentazione del sito Schema.org sono scritti in inglese.[6] Insieme a protocolli come Facebook Open Graph, Schema.org fornisce un markup granulare per descrivere più entità distinte e componenti distinti su un'unica pagina web.[6]

## Modello dei dati e struttura del vocabolario di Schema.org

Schema.org utilizza un modello di dati generico derivato da RDF Schema, a sua volta derivato da CycL.[4] I suoi schemi sono organizzati come una gerarchia di tipi a ereditarietà multipla, in cui ogni tipo può ereditare proprietà da più tipi genitori.[4] La radice più generale è `Thing`, che fornisce proprietà fondamentali come `name`, `description`, `url` e `image`, mentre i tipi più specifici ereditano da genitori più generali; ad esempio, `LocalBusiness` è un sottotipo sia di `Place` sia di `Organization`.[5]

Le proprietà in Schema.org possono avere più domini (`domainIncludes`) e più codomini (`rangeIncludes`), una scelta pragmatica che evita di creare tipi intermedi artificiali al solo scopo di raggruppare proprietà.[4] Tramite tipi di metalivello come `Class` e `Property`, lo schema supporta la riflessione e può rappresentare le proprie definizioni.[4] La rappresentazione canonica leggibile dalle macchine di Schema.org è pubblicata in RDF/Turtle, con formati aggiuntivi come RDF e [JSON-LD](https://mimirwiki.com/it/wiki/json-ld) disponibili nella pagina della documentazione per sviluppatori.[3][4]

A partire dalla Versione 30.1, pubblicata il 2026-09-16 (consultata il 2026-11-23), Schema.org definisce le seguenti componenti del vocabolario.[2][3]

| Componente | Conteggio (Versione 30.1, al 2026-11-23) |
| --- | --- |
| Tipi | 826 |
| Proprietà | 1.540 |
| Tipi di dato | 19 |
| Enumerazioni | 96 |
| Membri di enumerazione | 544 |

Tra i gruppi di tipi di uso comune figurano le opere creative (`CreativeWork`, `Book`, `Movie`, `MusicRecording`, `Recipe`, `TVSeries`), gli oggetti multimediali incorporati (`AudioObject`, `ImageObject`, `VideoObject`), `Event`, le entità sanitarie e mediche (`MedicalEntity`), `Organization`, `Person`, `Place` (`LocalBusiness`, `Restaurant`), `Product` e `Offer` (`AggregateOffer`), `Review` e `AggregateRating`, e `Action`, oltre ai tipi di dato primitivi per valori come testo e numeri.[3] Tra le proprietà di collegamento generali figurano `mainEntity` e `mainEntityOfPage`, che identificano l'entità principale descritta da una pagina, insieme a `url`, `sameAs` e `about`.[4]

Schema.org segue un modello di conformità pragmatico basato sul principio di robustezza (Postel's Law), che tratta le associazioni tra tipi e proprietà come linee guida.[4] Una singola descrizione di entità può combinare proprietà di più tipi indipendenti, come `Book` e `Product`, e gli editori spesso forniscono stringhe di testo semplice o URL dove sono attesi tipi di entità strutturati; tipi come `Role` e `URL` possono essere usati con qualsiasi proprietà.[4][5] Ogni proprietà può avere più valori, che per impostazione predefinita rappresentano un insieme non ordinato secondo le triple RDF.[4] Quando sono necessarie semantiche di ordinamento o di raccolta, gli editori possono usare le liste RDF (`rdf:List`, espresse con `@list` in JSON-LD) o i contenitori RDF (`rdf:Seq`, `rdf:Bag`, `rdf:Alt`), con il codominio atteso della proprietà che si applica ai singoli elementi della raccolta per i parser che li supportano.[4]

Schema.org raggruppa le aree specializzate in sezioni ospitate (`auto`, `bib`, `health-lifesci`, `meta` e `pending`) che fungono da viste su un'unica collezione di definizioni.[3] I termini in fase di discussione risiedono in `pending` e possono cambiare prima di raggiungere un consenso, `meta` contiene il vocabolario interno per le definizioni tecniche e le funzioni del sito, e `attic` archivia i termini obsoleti o non accettati, il cui uso è sconsigliato agli editori.[3] A differenza dei termini principali, `pending`, `meta` e `attic` possono essere aggiornati senza una release completa.[3] Estensioni esterne indipendenti, come GS1 Web Vocabulary e Croissant (un vocabolario di metadati della comunità per i dataset di machine learning), estendono Schema.org senza l'approvazione ufficiale dello Steering Group.[3]

## Codifiche e identificatori dei termini di Schema.org

I termini di Schema.org possono essere incorporati nelle pagine web tramite tre formati di serializzazione principali: [JSON-LD](https://mimirwiki.com/it/wiki/json-ld), Microdata e RDFa.[4][5][6] Al lancio del progetto, Schema.org ha inizialmente privilegiato Microdata come scelta pragmatica, per poi ampliare la documentazione e gli esempi a RDFa e JSON-LD, osservando che attività come mescolare vocabolari o invertire le relazioni tra proprietà sono più difficili in Microdata.[6]

| Formato | Meccanismo di codifica | Specifica e note |
| --- | --- | --- |
| JSON-LD | Oggetto JSON incorporato in elementi HTML `script` con `type="application/ld+json"`, che usa `@context` e `@type` | Raccomandazione W3C (`JSON-LD 1.1` pubblicato il 2020-07-16, che sostituisce `JSON-LD 1.0` del 2014-01-16); compatibile al 100% con JSON (RFC 8259) e interoperabile con i grafi RDF |
| Microdata | Attributi HTML5 inline `itemscope`, `itemtype` e `itemprop` sugli elementi di contenuto, con nuovi blocchi `itemscope` annidati per gli elementi incorporati | Introdotto con HTML5; i tipi di elemento sono indicati con URL di Schema.org come `https://schema.org/Movie` |
| RDFa (RDFa Lite) | Attributi HTML inline `vocab="https://schema.org/"`, `typeof` e `property` sugli elementi di contenuto | Corrisponde quasi in modo isomorfo a Microdata (`itemprop` diventa `property`, `itemtype` diventa `typeof`, e `itemscope` viene omesso) |

La tabella sopra riassume i dettagli di codifica documentati in Schema.org, Google Search Central e nelle specifiche W3C.[4][5][9][10] Nel markup HTML, Schema.org documenta anche schemi leggibili dalle macchine per la disambiguazione: elementi HTML `time` con attributi `datetime` nel formato `YYYY-MM-DD` (opzionalmente seguito da `T` e `hh:mm` o `hh:mm:ss`) per date e orari, elementi HTML `link` con `href` per enumerazioni e riferimenti canonici, ed elementi HTML `meta` con `content` per valori impliciti.[5]

Schema.org è stato lanciato su un sito `http:` con identificatori di termini RDF che usano URL `http://schema.org/`, per poi migrare il proprio sito pubblico e gli esempi di documentazione preferiti a `https://schema.org/`.[7] La documentazione di Schema.org afferma che sia `https://schema.org` sia `http://schema.org` restano validi e ampiamente compresi nel markup dei dati strutturati.[7] Dopo il passaggio all'hosting di file statici, Schema.org ha sostituito la negoziazione dei contenuti HTTP per il contesto JSON-LD remoto con un header HTTP `Link` che punta a `/docs/jsonldcontext.jsonld` con `rel="alternate"` e `type="application/ld+json"`.[7] Poiché il documento di contesto mantiene `http:` come URL di base, affinché i parser RDF esistenti in tutto il mondo non modifichino silenziosamente le triple emesse, Dan Brickley ha osservato il 2026-10-30 che i parser JSON-LD continuano a emettere triple `http://` anche quando il markup fa riferimento a `https://schema.org`, e ha consigliato ai consumatori dei dati di normalizzare gli identificatori quando aggregano i dati di Schema.org.[7]

## Governance, repository e licenza di Schema.org

Schema.org è governato da una struttura a due livelli composta da uno Steering Group e dal W3C Schema.org Community Group.[1] Lo Steering Group esercita la supervisione generale, gestisce le decisioni operative e approva le release formali.[1] Il co-fondatore R.V. Guha, che ha avviato Schema.org presso Google, presiede lo Steering Group a titolo individuale (al 2026-11-23), insieme a rappresentanti delle aziende fondatrici Google, Microsoft, Yahoo e Yandex, a un rappresentante del W3C e a importanti contributori della comunità.[1] Nell'aprile 2015, lo Steering Group ha ampliato all'unanimità la propria composizione, aggiungendo Stéphane Corlosquet, Martin Hepp (autore di GoodRelations) e un seggio per il W3C.[1] Le discussioni dello Steering Group sono pubbliche, con verbali pubblicati su GitHub e collegati dalla issue #1.[1]

Il W3C Schema.org Community Group è stato proposto da Dan Brickley e avviato il 2015-03-31; nell'aprile 2015 è diventato il principale forum pubblico per la discussione quotidiana sugli schemi, la preparazione delle proposte e la revisione delle estensioni.[1][7] La partecipazione è aperta a chiunque disponga di un account W3C e sottoscriva il Community Contributor License Agreement del W3C; il W3C precisa che ospitare il gruppo non implica un'approvazione da parte dei membri o dello staff del W3C.[1][7] Al 2026-11-23, il Community Group conta 510 partecipanti e sei presidenti elencati: Dan Brickley, Dan Scott, Stéphane Corlosquet, Phil Barker, Phil Archer e Ryan Levering.[7] Dan Brickley gestisce anche le attività quotidiane e ricopre il ruolo di webmaster del progetto, presiedendo il Community Group per conto di Schema.org indipendentemente dal suo ruolo di rappresentante di Google nello Steering Group.[1] Le discussioni si svolgono nella mailing list `public-schemaorg@w3.org` e su GitHub, mentre gruppi di comunità W3C correlati coordinano il lavoro sui domini in aree tra cui salute e medicina, sport, archivi, bibliografia e automotive.[1][7]

Schema.org mantiene i propri schemi (`data`), la documentazione (`docs`), i template, `versions.json` e il software del sito (`software`, in parte importato dal sottomodulo `sdopythonapp`) nel repository pubblico GitHub `github.com/schemaorg/schemaorg`.[8] Al 2026-11-23, il repository registra 5.741 commit, 6,3 mila stelle, 975 fork, 388 osservatori, 301 issue aperte e 14 pull request aperte.[8] La issue #1 funge da indice di pianificazione delle release, le issue #2 e #3 organizzano il lavoro su vocabolario e strumenti, i test di integrazione continua verificano le pull request e le bozze di release sono predisposte su `staging.schema.org`.[1][2][8] Le linee guida per i contributi del progetto privilegiano correzioni e aggiunte incrementali supportate da applicazioni reali che le utilizzano, tra cui analytics web, componenti aggiuntivi per browser e strumenti cloud, oltre ai motori di ricerca, e danno rilievo all'usabilità locale e all'allineamento con standard esterni come GoodRelations, GS1, IPTC rNews, MARC, BibFrame, FRBR, BBC, European Broadcasting Union, Music Ontology e MusicBrainz.[8]

Schema.org pubblica le definizioni degli schemi, la documentazione del sito, i contenuti del blog e gli esempi di markup con licenza Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0).[6] Il software di supporto usato per gestire il sito di Schema.org è rilasciato con licenza open source Apache-2.0.[6][8]

## Storia delle release di Schema.org

Schema.org pubblica release formali con versione dopo la revisione dello Steering Group e della più ampia comunità, con un riepilogo della release corrente ospitato su `https://schema.org/version/latest`.[2][8] Al 2026-11-23, l'ultima release pubblicata è la Versione 30.1, rilasciata il 2026-09-16.[2]

La Versione 30.1 (2026-09-16) ha introdotto vocabolario a supporto della scoperta dei Passaporti Digitali di Prodotto dell'UE, aggiungendo la classe `DigitalProductPassport`, `hasDigitalProductPassport`, `EnvironmentalProductDeclaration` e `DeclarationOfConformity` (come sottotipi di `Certification`), e le proprietà di prodotto `authorizedRepresentative`, `importer`, `recycledContentPercentage` e `substanceOfConcern`.[2] La stessa release ha aggiunto proprietà per i feed della vendita al dettaglio, tra cui `consumerNotice`, `isOftenBoughtWith`, `specification`, `valueGroup`, `itemPopularity`, `minimumOrderValue` e il valore di enumerazione `MaximumRetailPrice`; ha documentato esplicitamente il supporto per le liste ordinate, ha aggiornato le statistiche d'uso dei termini, ha aggiunto `Ophthalmology` e `Audiology` a `MedicalSpecialty` e ha promosso i termini `pending` adottati alla disponibilità generale.[2]

Tra le principali release recenti precedenti alla Versione 30.1 figurano le seguenti tappe.[2]

| Versione | Data di rilascio | Aggiunte e modifiche rilevanti |
| --- | --- | --- |
| 30.1 | 2026-09-16 | Tipi e proprietà del Passaporto Digitale di Prodotto UE, vocabolario per i feed della vendita al dettaglio, documentazione delle liste ordinate, promozioni da pending a disponibilità generale |
| 30.0 | 2026-03-19 | Annotazioni ed esportazioni di equivalenza per GS1, Dublin Core e Open Graph; esempi di Passaporto Digitale di Prodotto UE allineati a UN/CEFACT; classi `Credential` ed `Error`; `Quantity` ora eredita da `DataType` |
| 29.4 | 2025-12-08 | `ConferenceEvent`, `PerformingArtsEvent`, `InstantaneousEvent`, azioni di autenticazione (`AuthenticateAction`, `LoginAction`, `ResetPasswordAction`), `OperatingSystem`, `RuntimePlatform`, `SequentialArt` (che deprezza `GraphicNovel`), equivalenze OWL per UN/CEFACT, OWL, OMG e GS1 |
| 29.3 | 2025-09-04 | Intervallo ampliato per `recipeIngredient`; aggiunti `OnlineMarketplace` e `hasStore` / `isStoreOn` |
| 29.0 | 2025-03-24 | Vocabolario `FinancialIncentive`, proprietà European Legislation Identifier (ELI) su `Legislation`, tipi di spedizione rivisti (`ShippingConditions`, `ShippingService`, con deprecazione di `DeliveryTimeSettings`) |
| 28.0 | 2024-09-17 | Tipi per programmi fedeltà e di affiliazione (`MemberProgram`, `MemberProgramTier`, `TierBenefitEnumeration`) |
| 27.02 | 2024-07-01 | Migrazione del sito di staging editoriale da `webschemas.org` a `staging.schema.org` |
| 27.01 | 2024-06-24 | Restyling del sito di Schema.org |
| 27.0 | 2024-05-20 | Aggiunti `hasGS1DigitalLink` e `certificationRating` |

Le release patch 29.1 (2025-04-25) e 29.2 (2025-05-13) hanno corretto regressioni introdotte nella Versione 29.0 e aggiunto proprietà e tipi come `pronouns`, `companyRegistration`, `Cooperative` e `referee`.[2] Anche i termini in `pending`, `meta` e `attic` possono essere aggiornati tra una release completa e l'altra.[3]

## Uso e limiti di Schema.org nei motori di ricerca

Il markup di Schema.org è usato dai motori di ricerca, tra cui Google, Microsoft, Yahoo e Yandex, per interpretare le entità delle pagine e alimentare i risultati di ricerca arricchiti.[5][6][9] Google Search Central documenta le funzionalità di dati strutturati per tipologie di contenuto come Article, Breadcrumb, elenco di corsi, Dataset, forum di discussione, Event, fact check, metadati delle immagini, annunci di lavoro, attività locali, Organization, snippet di prodotto, inserzioni dei commercianti, pagine profilo, Q&A, Recipe, snippet di recensioni, applicazioni software, Speakable, contenuti in abbonamento o a pagamento, affitti per vacanze e Video.[9] Per le pagine di ricette, ad esempio, i dati strutturati etichettano ingredienti, calorie e tempi di cottura, così che Google Search possa mostrare risultati arricchiti e supportare il filtraggio per attributo.[9] I sistemi di gestione dei contenuti come Wix, WordPress e Shopify offrono impostazioni integrate o plugin per aggiungere dati strutturati senza modificare direttamente l'HTML.[9]

Gli editori possono verificare sintassi e struttura con due strumenti di convalida principali documentati nelle fonti: lo Schema.org Markup Validator, che controlla le strutture di Schema.org e segnala le collezioni RDF (`List`, `Bag`, `Seq`, `Alt`), e il Rich Results Test di Google, che convalida i dati strutturati e mostra in anteprima le funzionalità di Google Search idonee.[4][9]

Schema.org e la documentazione dei motori di ricerca identificano diversi limiti pratici nell'uso dei dati strutturati:

- **Visualizzazione selettiva delle funzionalità**: la FAQ di Schema.org afferma che i motori di ricerca non mostrano ogni tipo di informazione definito in Schema.org, e gli editori devono consultare la documentazione di ciascun motore di ricerca per le funzionalità supportate specifiche.[6]
- **Requisito del contenuto visibile**: sia le linee guida di Schema.org sia la Google Search Central chiedono agli editori di annotare solo il contenuto visibile agli utenti nella pagina, evitando pagine vuote create unicamente per ospitare dati strutturati ed evitando markup nascosto anche quando i dati sottostanti sono accurati.[5][6][9]
- **Markup facoltativo e parziale**: annotare ogni proprietà di un elemento è facoltativo; quando non esiste un sottotipo esatto, gli editori possono lasciare il contenuto non annotato, usare un tipo genitore più generico come `Person`, oppure definire un'estensione.[6]
- **Ambito ontologico limitato**: Schema.org semplifica i contenuti web per la pubblicazione pratica e lascia le ontologie di dominio complete a vocabolari indipendenti ed estensioni esterne.[4][8]
- **Eterogeneità di parser e identificatori**: Schema.org non richiede a tutti i parser di implementare collezioni o contenitori RDF, e il corpus del Web mescola identificatori `http://` e `https://` in Microdata, RDFa e JSON-LD, costringendo i consumatori dei dati a gestire la normalizzazione e i valori stringa abbreviati.[4][7]

## Domande frequenti

### Cos'è Schema.org?

Schema.org è un vocabolario collaborativo di tipi e proprietà usato per aggiungere dati strutturati leggibili dalle macchine alle pagine web. Google, Microsoft, Yahoo e Yandex hanno fondato l'iniziativa nel 2011 affinché i siti potessero usare un unico vocabolario di markup condiviso tra i principali motori di ricerca e altre applicazioni. [1][4]

### Schema.org è un organismo di standardizzazione formale come il W3C?

No. Schema.org si descrive come un'iniziativa collaborativa che documenta schemi supportati dai principali motori di ricerca, distinta dagli organismi di standardizzazione formali come il W3C o l'IETF. Il W3C ospita lo Schema.org Community Group come forum pubblico di discussione, e l'ospitalità del W3C non implica un'approvazione da parte dei membri o dello staff del W3C. [6][7]

### Quali formati di markup si possono usare con Schema.org?

Gli editori possono codificare i termini di Schema.org nelle pagine web usando JSON-LD, Microdata o RDFa (incluso RDFa Lite). La rappresentazione canonica leggibile dalle macchine del vocabolario di Schema.org è pubblicata in RDF/Turtle. [4][5][6]

### Quanto è grande il vocabolario di Schema.org?

Alla Versione 30.1, pubblicata il 2026-09-16 (consultata il 2026-11-23), il vocabolario di Schema.org contiene 826 tipi, 1.540 proprietà, 19 tipi di dato, 96 enumerazioni e 544 membri di enumerazione. Include anche sezioni ospitate come pending per i termini in revisione e un archivio attic per i termini obsoleti. [2][3]

### Con quali licenze sono rilasciati i vocabolari e il software di Schema.org?

Gli schemi, la documentazione del sito, i contenuti del blog e gli esempi di markup di Schema.org sono rilasciati con licenza Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0). Il software di supporto usato per pubblicare il sito è rilasciato con licenza open source Apache-2.0. [6][8]

### Ogni tipo di Schema.org viene mostrato nei risultati dei motori di ricerca?

No. Secondo la FAQ di Schema.org, i motori di ricerca non mostrano ogni tipo di informazione definito nel vocabolario, e ciascun motore di ricerca documenta quali funzionalità e tipi supporta. Anche Google Search Central afferma che i dati strutturati di una pagina devono descrivere il contenuto visibile ai visitatori di quella pagina. [6][9]

## Frasi citabili

- Schema.org è stato fondato nel 2011 da Google, Microsoft, Yahoo e Yandex per fornire un vocabolario condiviso di dati strutturati per le pagine web. [1][4]
- Il W3C Schema.org Community Group è stato proposto e avviato il 2015-03-31 come forum pubblico per discutere modifiche ed estensioni di Schema.org. [7]
- Al 2026-11-23, l'ultima release pubblicata di Schema.org è la Versione 30.1, rilasciata il 2026-09-16. [2]
- Al 2026-11-23, il vocabolario di Schema.org è composto da 826 tipi, 1.540 proprietà, 19 tipi di dato, 96 enumerazioni e 544 membri di enumerazione. [3]
- Il markup di Schema.org può essere codificato nelle pagine web con JSON-LD, Microdata o RDFa, mentre la rappresentazione canonica leggibile dalle macchine dello schema è in RDF/Turtle. [4][5]
- Gli schemi, la documentazione del sito, i contenuti del blog e gli esempi di markup di Schema.org sono concessi in licenza Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0), mentre il software di supporto del sito usa la licenza Apache-2.0. [6][8]
- JSON-LD 1.1 è stato pubblicato come Raccomandazione W3C il 2020-07-16, sostituendo la Raccomandazione JSON-LD 1.0 del 2014-01-16. [10]
- La documentazione di Google Search Central afferma che i dati strutturati di una pagina devono descrivere il contenuto visibile agli utenti di quella pagina. [9]

## Cronologia

- 2011: Google, Microsoft, Yahoo e Yandex lanciano Schema.org per fornire un vocabolario condiviso di dati strutturati per le pagine web. [4][8]
- 2014-01-16: Il W3C pubblica JSON-LD 1.0 come Raccomandazione W3C. [10]
- 2015-03-31: Dan Brickley propone e avvia il W3C Schema.org Community Group. [7]
- 2015-04: Lo Steering Group di Schema.org si amplia con i contributori della comunità Stéphane Corlosquet e Martin Hepp più un rappresentante del W3C, e il W3C Community Group diventa il principale forum di collaborazione. [1]
- 2020-07-16: Il W3C pubblica JSON-LD 1.1 come Raccomandazione W3C, sostituendo JSON-LD 1.0. [10]
- 2024-07-01: Schema.org rilascia la Versione 27.02, migrando il sito di staging editoriale da webschemas.org a staging.schema.org. [2]
- 2025-03-24: Schema.org rilascia la Versione 29.0 con nuovo vocabolario per gli incentivi finanziari, proprietà European Legislation Identifier (ELI) e schemi di spedizione rivisti. [2]
- 2026-03-19: Schema.org rilascia la Versione 30.0, aggiungendo annotazioni di equivalenza per GS1, Dublin Core e Open Graph insieme a esempi di Passaporto Digitale di Prodotto UE. [2]
- 2026-09-16: Schema.org rilascia la Versione 30.1, aggiungendo tipi di Passaporto Digitale di Prodotto UE, proprietà per i feed della vendita al dettaglio e documentazione esplicita per le liste ordinate. [2]

## Fonti

1. About - Schema.org. Schema.org. https://schema.org/docs/about.html (verificato 2026-11-23; tier 3: official site)
2. Release listing - schema.org. Schema.org. pubblicato 2026-09-16. https://schema.org/docs/releases.html (verificato 2026-11-23; tier 3: official site)
3. Schemas - Schema.org. Schema.org. https://schema.org/docs/schemas.html (verificato 2026-11-23; tier 3: official site)
4. Data model - Schema.org. Schema.org. https://schema.org/docs/datamodel.html (verificato 2026-11-23; tier 3: official site)
5. Getting Started - schema.org. Schema.org. https://schema.org/docs/gs.html (verificato 2026-11-23; tier 3: official site)
6. FAQ - schema.org. Schema.org. https://schema.org/docs/faq.html (verificato 2026-11-23; tier 3: official site)
7. Schema.org Community Group. World Wide Web Consortium (W3C). https://www.w3.org/community/schemaorg/ (verificato 2026-11-23; tier 1: government or public registry)
8. GitHub - schemaorg/schemaorg: Schema.org - schemas and supporting software · GitHub. Schema.org (GitHub). https://github.com/schemaorg/schemaorg (verificato 2026-11-23; tier 3: official site)
9. Intro to How Structured Data Markup Works | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data (verificato 2026-11-23; tier 3: official site)
10. JSON-LD 1.1. World Wide Web Consortium (W3C). pubblicato 2020-07-16. https://www.w3.org/TR/json-ld11/ (verificato 2026-11-23; tier 1: government or public registry)

## Cita questa pagina

Mimirwiki. "Schema.org." Versione 611bc98a, 2026-11-24. https://mimirwiki.com/it/wiki/schema-org
