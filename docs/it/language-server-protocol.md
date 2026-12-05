---
title: "Language Server Protocol (LSP)"
subtitle: "Protocollo aperto basato su JSON-RPC che standardizza la comunicazione tra editor di codice e server di linguaggio"
canonical_url: https://mimirwiki.com/it/wiki/language-server-protocol
language: it
page_class: concept
revision_sha256: 12be3ef4ead2c85b12e392ea51a67322806761a4130ae4b76e1f0ef68a2e279f
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/language-server-protocol.md
  txt: https://mimirwiki.com/it/wiki/language-server-protocol.txt
  json: https://mimirwiki.com/it/wiki/language-server-protocol.json
  jsonld: https://mimirwiki.com/it/wiki/language-server-protocol.jsonld
translations:
  en: https://mimirwiki.com/wiki/language-server-protocol
  ko: https://mimirwiki.com/ko/wiki/language-server-protocol
  ja: https://mimirwiki.com/ja/wiki/language-server-protocol
  zh: https://mimirwiki.com/zh/wiki/language-server-protocol
  es: https://mimirwiki.com/es/wiki/language-server-protocol
  de: https://mimirwiki.com/de/wiki/language-server-protocol
  fr: https://mimirwiki.com/fr/wiki/language-server-protocol
  pt: https://mimirwiki.com/pt/wiki/language-server-protocol
  ru: https://mimirwiki.com/ru/wiki/language-server-protocol
  hi: https://mimirwiki.com/hi/wiki/language-server-protocol
  ar: https://mimirwiki.com/ar/wiki/language-server-protocol
---

# Language Server Protocol (LSP)

> Il Language Server Protocol (LSP) è un protocollo standard basato su JSON-RPC 2.0, creato nel 2016 da Microsoft, Red Hat e Codenvy per rendere gli strumenti per i linguaggi di programmazione indipendenti dai singoli editor e IDE. L'editor funge da client e negozia all'avvio le funzionalità con il server di linguaggio, che esegue l'analisi in un processo autonomo. Uno stesso server, come clangd, può così essere usato da più editor. La versione 3.18, del 4 giugno 2026, è la specifica pubblicata più recente.

Il Language Server Protocol (LSP) è uno standard di comunicazione aperto che definisce come gli editor di codice e gli ambienti di sviluppo integrati (IDE) interagiscono con server di linguaggio separati per offrire funzionalità come il completamento automatico, la navigazione alla definizione e la ricerca dei riferimenti.

**Noto anche come:** LSP, Language Server Protocol

## Fatti chiave

- **Annuncio iniziale:** 27 giugno 2016 (Microsoft, Red Hat, Codenvy) [6]
- **Formato dei messaggi:** JSON-RPC 2.0 [5]
- **Specifica più recente:** Versione 3.18 (4 giugno 2026) [1]
- **Versione principale precedente della specifica:** Versione 3.17.0 (10 maggio 2022) [2]
- **Individuazione delle funzionalità:** Negoziazione delle funzionalità tra client e server durante l'inizializzazione [3]
- **Esempio di server:** clangd (server di linguaggio di LLVM per C e C++) [7]

## Dati essenziali

- **Categoria:** Protocollo per strumenti di sviluppo [1]
- **Autori originari:** Microsoft, Red Hat, Codenvy [6]
- **Meccanismo di comunicazione:** Richieste, risposte e notifiche JSON-RPC 2.0 [5]
- **Versione più recente:** 3.18.0 (2026-06-04) [3]
- **Operazioni principali:** Completamento, informazioni al passaggio del puntatore, navigazione alla definizione, ricerca dei riferimenti [4]
- **Sito ufficiale:** microsoft.github.io/language-server-protocol [1]

## Finalità e separazione tra client e server

Prima del Language Server Protocol (LSP), per aggiungere funzionalità avanzate come il completamento automatico, la diagnostica, la navigazione alla definizione e la ricerca dei riferimenti ai simboli occorreva sviluppare un plugin specifico per ogni combinazione di M editor e N linguaggi di programmazione.[4][6] Annunciato il 27 giugno 2016 da Microsoft, Red Hat e Codenvy, LSP ha ridotto le M × N integrazioni necessarie a M client e N server.[6]

Con LSP, l'editor o l'ambiente di sviluppo integrato (IDE) funge da client leggero. L'analisi sintattica, il controllo dei tipi e l'analisi semantica vengono eseguiti in un processo separato, quello del server di linguaggio, che può essere scritto in qualsiasi linguaggio.[1][4]

## Scambio di messaggi JSON-RPC 2.0 e negoziazione delle funzionalità

LSP prevede lo scambio di messaggi strutturati secondo la specifica JSON-RPC 2.0. Tra questi rientrano richieste, risposte e notifiche unidirezionali, trasmesse tramite flussi come lo standard input e lo standard output o tramite socket.[3][5]

Poiché editor e server di linguaggio possono implementare insiemi diversi di funzionalità, LSP le negozia durante lo scambio iniziale `initialize`. Il client dichiara le funzionalità dell'interfaccia utente e del protocollo che supporta, mentre il server indica esattamente quali funzionalità relative al linguaggio offre, come il completamento, la formattazione o i token semantici.[3][4]

## Evoluzione della specifica (dalla 3.17 alla 3.18)

Microsoft mantiene la specifica ufficiale di LSP su GitHub Pages, dove è consultabile pubblicamente.[1] La pubblicazione della versione 3.17.0 è stata registrata il 10 maggio 2022 nel registro delle modifiche della specifica. Per diversi anni, questa versione è stata il riferimento di base per editor e server moderni.[2]

Al 4 dicembre 2026, il portale ufficiale di LSP indica la versione 3.18 come la specifica più recente. Nel registro delle modifiche, la versione 3.18.0 è datata 4 giugno 2026.[1][3] Il sito menziona anche il lavoro correlato sul Language Server Index Format (LSIF), destinato a rappresentare informazioni sul codice calcolate in anticipo.[1]

## Esempi di implementazione e compatibilità

La documentazione di Visual Studio Code descrive una netta separazione tra un'estensione leggera dell'editor, che funge da client, e un processo indipendente per il server di linguaggio.[4] Un esempio ampiamente diffuso è clangd di LLVM, che offre il completamento del codice C e C++, la diagnostica di compilazione e i riferimenti incrociati a qualsiasi editor che supporti LSP.[7]

Poiché le funzionalità di LSP sono facoltative e cambiano da una versione all'altra, per conoscere quelle effettivamente supportate occorre consultare le note di rilascio del client dell'editor e del server di linguaggio in uso. La sola conformità al protocollo non basta a determinarle.[3][4]

## Domande frequenti

### Perché uno stesso server di linguaggio può essere usato da più editor?

LSP standardizza la comunicazione via JSON-RPC 2.0 tra l'editor, che funge da client, e un server di linguaggio separato. Qualsiasi editor che implementi un client LSP può quindi comunicare con qualsiasi server di linguaggio compatibile senza richiedere plugin specifici per ciascun linguaggio. [1][4][5]

### Come fanno un editor e un server di linguaggio a sapere quali funzionalità sono supportate?

Durante lo scambio di inizializzazione, client e server si scambiano oggetti che dichiarano esattamente quali funzionalità di LSP implementa ciascuno. [3]

### Qual è la versione più recente della specifica LSP?

Al 4 dicembre 2026, il sito ufficiale di LSP gestito da Microsoft indica la 3.18 come versione più recente della specifica, con la versione 3.18.0 datata 4 giugno 2026. [1][3]

### Qual è un esempio di server di linguaggio LSP ampiamente utilizzato?

clangd di LLVM è un noto server di linguaggio open source che offre funzionalità di analisi e assistenza alla scrittura del codice C e C++ agli editor compatibili con LSP. [7]

## Frasi citabili

- LSP separa gli editor di codice (client) dai processi di analisi del linguaggio (server) mediante messaggi JSON-RPC 2.0, consentendo a un singolo server di servire più editor. [1][4][5]
- Il 27 giugno 2016 Microsoft, Red Hat e Codenvy hanno annunciato pubblicamente la loro collaborazione allo sviluppo di un protocollo comune, il Language Server Protocol. [6]
- Durante l'inizializzazione, client e server LSP si scambiano dichiarazioni sulle funzionalità che implementano, così che ciascuna parte sappia quali funzionalità relative al linguaggio sono supportate. [3][4]
- Il sito ufficiale di LSP indica la versione 3.18 come la specifica più recente. La versione 3.18.0, datata 4 giugno 2026, succede alla 3.17.0 del 10 maggio 2022. [1][2][3]

## Cronologia

- 2016-06-27: Microsoft, Red Hat e Codenvy annunciano il Language Server Protocol per consentire l'uso degli stessi strumenti per i linguaggi di programmazione in più editor. [6]
- 2022-05-10: Il registro ufficiale delle modifiche riporta la pubblicazione della specifica LSP 3.17.0. [2]
- 2026-06-04: La specifica LSP 3.18.0 viene registrata come la versione ufficiale più recente. [1][3]

## Fonti

1. Official page for Language Server Protocol. Microsoft (GitHub Pages). pubblicato 2026-06-04. https://microsoft.github.io/language-server-protocol/ (verificato 2026-12-04; tier 3: official site)
2. Language Server Protocol Specification - 3.17. Microsoft. pubblicato 2022-05-10. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/ (verificato 2026-12-04; tier 3: official site)
3. Language Server Protocol Specification - 3.18. Microsoft. pubblicato 2026-06-04. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.18/specification/ (verificato 2026-12-04; tier 3: official site)
4. Language Server Extension Guide. Visual Studio Code Documentation. pubblicato 2026-12-02. https://code.visualstudio.com/api/language-extensions/language-server-extension-guide (verificato 2026-12-04; tier 3: official site)
5. JSON-RPC 2.0 Specification. JSON-RPC Working Group. pubblicato 2013-01-04. https://www.jsonrpc.org/specification (verificato 2026-12-04; tier 2: academic or news)
6. A Common Protocol for Languages. Visual Studio Code Blog. pubblicato 2016-06-27. https://code.visualstudio.com/blogs/2016/06/27/common-language-protocol (verificato 2026-12-04; tier 3: official site)
7. clangd - What is clangd?. LLVM Project. pubblicato 2026-01-01. https://clangd.llvm.org/ (verificato 2026-12-04; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Language Server Protocol (LSP)." Versione 12be3ef4, 2026-12-04. https://mimirwiki.com/it/wiki/language-server-protocol
