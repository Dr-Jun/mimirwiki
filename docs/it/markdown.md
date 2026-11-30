---
title: "Markdown"
subtitle: "Linguaggio di marcatura leggero per testo semplice, tipo di contenuto text/markdown e specifiche standardizzate, tra cui CommonMark e GFM"
canonical_url: https://mimirwiki.com/it/wiki/markdown
language: it
page_class: anchor
revision_sha256: 84e0f3a99c847aa64847af196384efa44d4d2211b20f6c8d007c54d29a8ccff0
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/markdown.md
  txt: https://mimirwiki.com/it/wiki/markdown.txt
  json: https://mimirwiki.com/it/wiki/markdown.json
  jsonld: https://mimirwiki.com/it/wiki/markdown.jsonld
translations:
  en: https://mimirwiki.com/wiki/markdown
  ko: https://mimirwiki.com/ko/wiki/markdown
  ja: https://mimirwiki.com/ja/wiki/markdown
  zh: https://mimirwiki.com/zh/wiki/markdown
  es: https://mimirwiki.com/es/wiki/markdown
  de: https://mimirwiki.com/de/wiki/markdown
  fr: https://mimirwiki.com/fr/wiki/markdown
  pt: https://mimirwiki.com/pt/wiki/markdown
  ru: https://mimirwiki.com/ru/wiki/markdown
  hi: https://mimirwiki.com/hi/wiki/markdown
  ar: https://mimirwiki.com/ar/wiki/markdown
---

# Markdown

> Markdown è un linguaggio di marcatura leggero creato nel 2004 da John Gruber con il contributo di Aaron Swartz per scrivere testo semplice leggibile e convertibile in HTML. Tra le sue varianti figurano CommonMark e GitHub Flavored Markdown. L'IETF ha registrato il tipo di contenuto text/markdown nella RFC 7763 nel marzo 2016. Proposte come llms.txt usano Markdown per gli agenti di intelligenza artificiale.

Markdown è un linguaggio di marcatura leggero e una famiglia di sintassi di formattazione in testo semplice che consentono di convertire testo leggibile in linguaggi di marcatura formali come HTML. John Gruber sviluppò Markdown nel 2004 con il contributo sostanziale di Aaron Swartz e pubblicò sia una descrizione della sintassi sia un convertitore in Perl chiamato Markdown.pl, con una licenza open source di tipo BSD. Poiché la descrizione originale lasciava alcune ambiguità sintattiche e le implementazioni divergevano, nel 2014 fu avviata la specifica CommonMark per definire regole di analisi sintattica univoche. Nel marzo 2016 l'Internet Engineering Task Force (IETF) registrò il tipo di contenuto text/markdown nella RFC 7763 e pubblicò indicazioni complementari nella RFC 7764. Dialetti come GitHub Flavored Markdown (GFM) estendono CommonMark con funzionalità come le tabelle e gli elenchi di attività, mentre convenzioni del web come llms.txt usano Markdown per fornire documentazione strutturata ai modelli linguistici di grandi dimensioni e agli agenti di intelligenza artificiale.

**Noto anche come:** text/markdown, CommonMark, GFM, GitHub Flavored Markdown

## Fatti chiave

- **Autore:** John Gruber (con il contributo di Aaron Swartz) [2]
- **Prima pubblicazione:** 2004 (Markdown 1.0.1 pubblicato il 17 dicembre 2004) [3]
- **Tipo di contenuto MIME:** text/markdown (RFC 7763, marzo 2016) [1]
- **Specifica formale di base:** CommonMark (avviata nel 2014) [5]
- **Principale dialetto esteso:** GitHub Flavored Markdown (GFM), versione 0.29-gfm (6 aprile 2019) (al 2026-11-23) [6]

## Dati essenziali

- **Tipo:** Linguaggio di marcatura leggero e sintassi di formattazione in testo semplice [1]
- **Autore:** John Gruber (con il contributo sostanziale di Aaron Swartz) [2]
- **Prima pubblicazione:** 2004 [2]
- **Convertitore originale:** Markdown.pl 1.0.1 (Perl, 18 KB, 17 dicembre 2004, licenza open source di tipo BSD) [3]
- **Tipo di contenuto MIME:** text/markdown (parametro obbligatorio: charset; parametro facoltativo: variant) [1]
- **Documenti IETF:** RFC 7763 e RFC 7764 (categoria Informational, marzo 2016, autore S. Leonard) [2]
- **Specifica di base:** CommonMark (avviata nel 2014, redatta da John MacFarlane) [7]
- **Implementazioni di riferimento:** cmark (C) e commonmark.js (JavaScript), con licenza BSD [7]
- **Responsabili della manutenzione di CommonMark:** John MacFarlane, Martin Woodward, Jeff Atwood (al 2026-11-23) [5]
- **Specifica GFM:** Versione 0.29-gfm (6 aprile 2019), sovrainsieme proprio di CommonMark (al 2026-11-23) [6]
- **Convenzione web per l'IA:** Usato nella proposta llms.txt (file /llms.txt e versioni .md delle pagine) [8]

## Origini e principi di progettazione di Markdown

Markdown fu sviluppato nel 2004 da John Gruber con il contributo sostanziale di Aaron Swartz.[2][5] Gruber definì Markdown come una sintassi di formattazione in testo semplice e come uno strumento software in Perl (`Markdown.pl`) che converte quella formattazione in HTML strutturalmente valido.[3] Markdown 1.0.1 (18 KB) fu pubblicato il 17 dicembre 2004 come software libero con una licenza open source di tipo BSD e costituì l'ultimo aggiornamento di `Markdown.pl`.[3][5]

`Markdown.pl` richiedeva Perl 5.6.0 o successivo e il modulo standard `Digest::MD5`.[3] Per impostazione predefinita generava tag in stile XHTML per gli elementi vuoti. Gli autori potevano scegliere l'output in HTML 4 con l'opzione da riga di comando `--html4tags` o con il tag contenitore `MTMarkdownOptions` in Movable Type.[3] Tra i primi ambienti supportati documentati da Gruber figuravano Movable Type 2.6 o successivo (con integrazione facoltativa di SmartyPants 1.5 o successivo per virgolette tipografiche, trattini e puntini di sospensione), Blosxom 2.0 o successivo, BBEdit 6.1 o successivo su Mac OS X (e BBEdit 5.1 o successivo con MacPerl 5.6.1 su Mac OS 8.6 o successivo) e l'esecuzione da riga di comando in Unix.[3] Gruber attribuì inoltre ad Aaron Swartz i riscontri sulla sintassi, i test e l'utilità `html2text`, ringraziò Nathaniel Irons, Dan Benjamin, Daniel Bogan e Jason Perkins per le osservazioni e segnalò il porting di Markdown in PHP realizzato da Michel Fortin.[3]

La leggibilità è il principale obiettivo progettuale di Markdown: un documento formattato dovrebbe poter essere pubblicato direttamente come testo semplice senza dare l'impressione di contenere istruzioni di formattazione.[3][4] Gruber citò l'influenza di precedenti filtri di conversione da testo a HTML, tra cui Setext, atx, Textile, reStructuredText, Grutatext ed EtText. La fonte di ispirazione principale fu la posta elettronica in testo semplice.[4] Gruber descrisse HTML come un formato di pubblicazione e Markdown come un formato di scrittura la cui sintassi copre un piccolo sottoinsieme dei tag HTML.[1][4] Come documentato nella RFC 7764, Gruber progettò Markdown come formato informale in seguito alle difficoltà dell'elaborazione rigorosa di XML e XHTML nei feed di distribuzione dei contenuti. Richiamò l'esperimento mentale di Mark Pilgrim in cui l'XHTML non valido di un singolo articolo di blog interferiva con il funzionamento di altri siti tramite i trackback.[2] Nel quadro del confronto tra la legge di Postel e il requisito degli errori fatali di XML 1.0, il Markdown originale rifiuta il concetto di sintassi non valida e opera senza un ente preposto alla sua standardizzazione.[1][2]

## Sintassi Markdown e HTML in linea

Markdown usa caratteri di punteggiatura stampabili scelti perché richiamano visivamente la loro funzione strutturale. La sintassi originale si limita ai caratteri stampabili US-ASCII.[1][4] La sintassi distingue gli elementi a blocco (paragrafi, titoli, blocchi di citazione, elenchi, blocchi di codice e linee orizzontali o separatori tematici) dagli elementi in linea (collegamenti, enfasi, enfasi forte, frammenti di codice, immagini, collegamenti automatici e sequenze di escape con barra inversa).[4][6]

| Elemento | Sintassi del Markdown originale | Aggiunte o precisazioni di CommonMark |
| --- | --- | --- |
| Paragrafi | Una o più righe consecutive separate da righe vuote. Il testo può essere suddiviso su più righe nel sorgente | Stessa regola. Le righe vuote possono contenere solo spazi o tabulazioni |
| Interruzioni di riga forzate | Due o più spazi a fine riga, seguiti da un ritorno a capo | Ammette anche una barra inversa a fine riga |
| Titoli | Stile Setext (sottolineatura con `=` per H1 o `-` per H2) e stile ATX (da 1 a 6 caratteri `#` a inizio riga) | Uniforma le regole sugli spazi bianchi e sulla precedenza dei blocchi |
| Blocchi di citazione | Prefisso `>` come nella posta elettronica. Ammette righe di continuazione senza prefisso, annidamento e blocchi incorporati | I blocchi con prefisso `>` separati da righe vuote rimangono blocchi di citazione distinti |
| Elenchi non ordinati | `*`, `+` o `-` seguito da uno spazio bianco | Il cambio del carattere del punto elenco avvia un nuovo elenco |
| Elenchi ordinati | Numeri seguiti da `.` (i numeri nel sorgente vengono ignorati nell'output HTML) | Ammette i delimitatori `.` e `)`, conserva il numero iniziale e avvia un nuovo elenco al cambio del delimitatore |
| Blocchi di codice | Righe rientrate di quattro spazi o di una tabulazione | Aggiunge blocchi di codice delimitati da accenti gravi o tilde |

Per la marcatura che esula dalla sintassi Markdown, gli autori possono inserire HTML grezzo direttamente nel documento senza cambiare delimitatori.[4] Nel Markdown originale gli elementi HTML a blocco (come `div`, `table`, `pre` e `p`) devono essere separati dal testo circostante mediante righe vuote e non devono avere rientri iniziali. La sintassi Markdown al loro interno non viene elaborata.[4] Gli elementi HTML in linea (come `span`, `cite` e `del`) possono comparire all'interno di paragrafi, voci di elenco o titoli. La sintassi Markdown al loro interno viene elaborata.[4]

Markdown esegue automaticamente l'escape del segno di minore e della e commerciale.[4] Quando una e commerciale fa parte di un'entità HTML esistente, come `&copy;`, o quando le parentesi angolari delimitano un tag HTML, Markdown lascia questi caratteri invariati. Negli altri casi converte le occorrenze letterali del segno di minore e della e commerciale in entità HTML.[4] Nei frammenti di codice in linea e nei blocchi di codice Markdown, le parentesi angolari e le e commerciali vengono sempre sottoposte automaticamente a escape.[4]

## Registrazione del tipo di contenuto Markdown (RFC 7763 e RFC 7764)

I contenuti Markdown ottennero un tipo di contenuto MIME ufficiale, `text/markdown`, con la pubblicazione della RFC 7763 da parte dell'Internet Engineering Task Force (IETF) nel marzo 2016.[1] Redatta da S. Leonard di Penango, Inc. come RFC di categoria Informational, la RFC 7763 definisce `text/markdown` per identificare i documenti Markdown in corso di elaborazione nei sistemi compatibili con MIME, ispirandosi a `text/troff` (RFC 4263).[1] La RFC 7763 descrive come caso d'uso centrale gli editor a schermo diviso con anteprima in tempo reale e cita l'interoperabilità tra editor desktop (MarkdownPad, MultiMarkdown Composer), strumenti per browser (Dillinger, Markable), widget web integrati (Discourse, GitHub) ed editor di testo generici (emacs, vi, Notepad).[1]

La RFC 7763 definisce per il tipo di contenuto `text/markdown` un parametro obbligatorio e uno facoltativo.[1] Il parametro `charset` è obbligatorio ai sensi della sezione 4.2.1 della RFC 6838 e non ha un valore predefinito, poiché le regole del Markdown originale operano sui caratteri e non impongono una codifica specifica.[1] Il parametro facoltativo `variant` contiene un identificatore in US-ASCII che non distingue tra maiuscole e minuscole e indica il dialetto Markdown previsto. I destinatari possono applicare la variante indicata o ignorare il suggerimento. I nomi delle varianti possono essere registrati nel registro IANA Markdown Variants, istituito dalla sezione 6.1 della RFC 7763.[1]

La RFC 7764, documento complementare di categoria Informational pubblicato da S. Leonard insieme alla RFC 7763 nel marzo 2016, documenta i principi di progettazione di Markdown, le strategie di archiviazione locale e i modelli di registrazione delle varianti.[2] La RFC 7764 illustra sei strategie per conservare localmente i metadati relativi al tipo di contenuto e ai suoi parametri (associarli ai nomi e agli attributi dei file, salvare le intestazioni in file adiacenti, aggiungere intestazioni MIME al contenuto, creare script batch locali, preelaborare il Markdown e affidarsi al contesto), oltre a indicazioni specifiche per Subversion e Git.[2] Fornisce inoltre modelli di registrazione per otto sintassi Markdown diffuse: MultiMarkdown, GitHub-Flavored Markdown, Pandoc, Fountain (Fountain.io), CommonMark, `kramdown-rfc2629` (Markdown per le RFC), `rfc7328` (Pandoc2rfc) e PHP Markdown Extra.[2]

La RFC 7763 osserva che Markdown visualizzato esclusivamente come testo semplice comporta un rischio limitato per la sicurezza se gli editor di testo gestiscono correttamente i caratteri di controllo, compresi quelli Unicode che modificano la direzione del testo.[1] Quando Markdown viene convertito in un formato di destinazione come HTML, ne eredita le implicazioni per la sicurezza, tra cui l'esecuzione di script, i reindirizzamenti, lo scaricamento di contenuti remoti e la trasmissione di informazioni che consentono di identificare una persona. Può inoltre includere frammenti di marcatura formale grezza che richiedono analisi e sanitizzazione.[1]

## La specifica CommonMark per Markdown

CommonMark è una specifica formale e univoca della sintassi Markdown, avviata nel 2014 per risolvere le divergenze nell'analisi sintattica tra le implementazioni di Markdown.[5] La descrizione originale di Gruber lasciava indefiniti diversi casi limite, tra cui i rientri dei sottoelenchi, le righe vuote prima di blocchi di citazione, titoli o blocchi di codice rientrati, la distinzione tra elenchi compatti e non compatti, l'uso di marcatori diversi nello stesso elenco e la precedenza tra elementi a blocco ed elementi in linea.[5][6] I primi sviluppatori delle implementazioni consultarono `Markdown.pl`, che conteneva errori e non era stato aggiornato dal 17 dicembre 2004.[5] Nel decennio seguente decine di implementazioni in diversi linguaggi di programmazione cominciarono a divergere, tanto che documenti identici venivano resi in modo diverso su sistemi come i wiki di GitHub e Pandoc senza generare errori di sintassi.[5][6] I test inizialmente eseguiti con MDTest divennero obsoleti, mentre BabelMark 2 e Babelmark 3 confrontavano i risultati di oltre 20 implementazioni.[5][7]

Il progetto CommonMark fu avviato nel 2014 da John MacFarlane (Pandoc), David Greenspan (Meteor), Vicent Marti (GitHub), Neil Williams (Reddit), Benjamin Dumke-von der Ehe (Stack Overflow / Stack Exchange) e Jeff Atwood (Discourse).[5][7] John MacFarlane redasse la specifica basandosi sulla propria esperienza nella manutenzione di `pandoc`, `peg-markdown` e `lunamark`, con il contributo di Kārlis Gaņģis per enfasi, collegamenti e immagini.[7] Al 23 novembre 2026, `commonmark.org` indica John MacFarlane, Martin Woodward (GitHub) e Jeff Atwood come responsabili della manutenzione.[5]

In `spec.txt`, CommonMark è formulato come una descrizione dichiarativa degli elementi strutturali dal punto di vista di chi scrive il documento.[7] Ogni sequenza di punti di codice Unicode costituisce un documento CommonMark valido. Per ragioni di sicurezza, `U+0000` viene sostituito con il carattere sostitutivo Unicode `U+FFFD`.[6] Quando gli spazi bianchi determinano la struttura dei blocchi, le tabulazioni seguono posizioni di tabulazione distanziate di quattro caratteri. Le tabulazioni interne vengono conservate come tali.[6] CommonMark definisce un modello di analisi sintattica in due fasi. La prima determina la struttura a blocchi, distinguendo i blocchi foglia, come titoli, paragrafi, separatori tematici, blocchi di codice, blocchi HTML e definizioni di riferimenti per i collegamenti, dai blocchi contenitore, come i blocchi di citazione e gli elenchi. La seconda determina la struttura in linea. Gli indicatori della struttura a blocchi hanno sempre la precedenza su quelli della struttura in linea.[6]

Tra le differenze documentate rispetto al Markdown originale, CommonMark consente di usare la barra inversa come carattere di escape per tutti i simboli di punteggiatura ASCII, introduce la barra inversa a fine riga per le interruzioni di riga forzate, ammette titoli tra virgolette singole sia nei collegamenti in linea sia in quelli per riferimento, rivede le regole dei blocchi HTML per evitare operazioni di backtracking onerose, mantiene distinti i blocchi di citazione con prefisso `>` separati da righe vuote, avvia un nuovo elenco quando cambia il marcatore dei punti elenco o il delimitatore di un elenco ordinato, conserva il numero iniziale degli elenchi ordinati e supporta blocchi di codice delimitati da accenti gravi o tilde.[7] Il repository della specifica (`github.com/commonmark/commonmark-spec`) include oltre 500 test di conformità che affiancano Markdown e HTML, eseguibili tramite `test/spec_tests.py` ed esportati in formato JSON mediante il pacchetto npm `commonmark-spec`. Include inoltre implementazioni di riferimento con licenza BSD in C (`cmark`) e JavaScript (`commonmark.js`).[7] Al 23 novembre 2026, `commonmark.org` annovera Discourse, GitHub, GitLab, Reddit, Qt, Stack Overflow / Stack Exchange e Swift tra i siti e i progetti che hanno adottato CommonMark.[5]

## GitHub Flavored Markdown (GFM)

GitHub Flavored Markdown (GFM) è il dialetto di Markdown supportato per i contenuti degli utenti su GitHub.com e GitHub Enterprise.[6] Al 23 novembre 2026, la specifica formale di GFM è la versione 0.29-gfm, datata 6 aprile 2019 e basata sulla specifica CommonMark di John MacFarlane.[6] GFM è definito come un sovrainsieme proprio di CommonMark. Mantiene il modello di analisi in due fasi, per la struttura a blocchi e quella in linea, e definisce estensioni per i contenuti degli utenti di GitHub.[6]

La specifica GFM definisce cinque estensioni formali di CommonMark.[6]

- Tabelle (sezione 4.10), che aggiungono una sintassi strutturata per le tabelle come blocchi foglia
- Voci degli elenchi di attività (sezione 5.3), che estendono le voci di elenco, intese come blocchi contenitore, per consentire elenchi con caselle di spunta
- Testo barrato (sezione 6.5), che aggiunge la formattazione in linea per il testo cancellato
- Estensione dei collegamenti automatici (sezione 6.9), che amplia il riconoscimento automatico dei collegamenti rispetto a CommonMark di base
- Esclusione di determinati tag HTML grezzi (sezione 6.11), che filtra tag HTML specifici durante la resa

Dopo la conversione del contenuto GFM in HTML, GitHub.com e GitHub Enterprise eseguono ulteriori operazioni di post-elaborazione e sanitizzazione per mantenere la sicurezza e una visualizzazione uniforme sulla piattaforma.[6] GitHub-Flavored Markdown figura inoltre tra gli otto modelli di registrazione delle varianti documentati nella RFC 7764.[2]

## Uso di Markdown nell'editoria e in llms.txt

Markdown è usato su importanti piattaforme web, tra cui Reddit, Stack Overflow, GitHub, GitLab e Discourse, e anche al di fuori del web per libri, articoli, presentazioni, lettere, appunti di lezione, testi accademici, sceneggiature (tramite Fountain), formule matematiche, Internet-Draft e RFC dell'IETF (`kramdown-rfc2629` e `rfc7328`).[1][2][5][6]

Nella documentazione per l'IA e per il web, Markdown è il formato adottato dalla proposta [llms.txt](https://mimirwiki.com/it/wiki/llms-txt), pubblicata da Jeremy Howard il 3 settembre 2024 e aggiornata alla versione 2 il 10 agosto 2026.[8] Poiché nelle pagine HTML comuni le informazioni principali sono circondate da elementi di navigazione, pubblicità e codice JavaScript, la proposta `llms.txt` prevede di collocare un file guida in Markdown all'indirizzo `/llms.txt` o in un percorso come `/docs/llms.txt`, per fornire ai modelli linguistici di grandi dimensioni (LLM) e agli agenti di IA informazioni introduttive concise e collegamenti selezionati.[8] Un file `llms.txt` segue un ordine fisso delle sezioni Markdown: un indicatore dell'ordine dei byte facoltativo, un titolo H1 obbligatorio con il nome del sito o del progetto, un riepilogo facoltativo in un blocco di citazione, sezioni di testo facoltative e sezioni H2 contenenti elenchi di collegamenti in Markdown. Questa struttura consente di elaborarlo sia con modelli linguistici sia con analizzatori sintattici tradizionali o espressioni regolari.[8]

La proposta `llms.txt` raccomanda inoltre di rendere disponibili versioni Markdown ripulite delle singole pagine aggiungendo `.md` al relativo URL (`page.html.md`) o sostituendone l'estensione (`page.md`), oppure usando `index.html.md` o `index.md` per gli URL delle directory.[8] Per facilitare l'individuazione automatica, la versione 2 di `llms.txt` raccomanda l'uso di elementi HTML `link` o di intestazioni di risposta HTTP `Link`, con `rel="alternate"` e `type="text/markdown"` (il tipo di contenuto della RFC 7763) per le copie Markdown delle pagine e con `rel="describedby"` per il file `llms.txt` di riferimento.[1][8] Secondo il testo della versione 2 di `llms.txt` aggiornato ad agosto 2026, migliaia di siti web pubblicano file `llms.txt`, piattaforme di documentazione come Mintlify e GitBook li generano automaticamente, i progetti di documentazione software che usano `nbdev` producono per impostazione predefinita versioni `.md` delle pagine (tra cui la documentazione di Answer.AI, fast.ai e FastHTML), Lighthouse di Chrome include `llms.txt` nelle verifiche della navigazione tramite agenti e fornitori di IA come [OpenAI](https://mimirwiki.com/it/wiki/openai), [Anthropic](https://mimirwiki.com/it/wiki/anthropic) e [Google Gemini](https://mimirwiki.com/it/wiki/google-gemini) pubblicano file `llms.txt` per la documentazione destinata agli sviluppatori, accanto a convenzioni web già in uso come [robots.txt](https://mimirwiki.com/it/wiki/robots-txt) e le [sitemap](https://mimirwiki.com/it/wiki/sitemaps).[8]

## Domande frequenti

### Che cos'è Markdown?

Markdown è un linguaggio di marcatura leggero e una sintassi di formattazione progettata per mantenere leggibile il testo semplice e consentirne la conversione in linguaggi di marcatura formali come HTML. La sintassi usa caratteri di punteggiatura ispirati soprattutto alle convenzioni della posta elettronica in testo semplice e consente di inserire HTML grezzo in linea. [1][3][4]

### Chi ha creato Markdown e quando è stato pubblicato?

John Gruber sviluppò Markdown nel 2004 con il contributo sostanziale di Aaron Swartz. Il 17 dicembre 2004 Gruber pubblicò Markdown 1.0.1, l'ultimo aggiornamento del convertitore originale in Perl Markdown.pl, con una licenza open source di tipo BSD. [2][3][5]

### Qual è il tipo di contenuto MIME ufficiale di Markdown?

Il tipo di contenuto MIME ufficiale di Markdown è text/markdown, registrato dall'IETF nel marzo 2016 con la RFC 7763 di categoria Informational. Richiede il parametro charset, privo di un valore predefinito, e ammette il parametro facoltativo variant, espresso in US-ASCII senza distinzione tra maiuscole e minuscole. La RFC 7764 fornisce indicazioni complementari. [1][2]

### Qual è il rapporto tra CommonMark e il Markdown originale?

CommonMark è una specifica univoca della sintassi Markdown, avviata nel 2014 per risolvere le ambiguità di analisi sintattica e le divergenze tra implementazioni emerse dopo la descrizione originale di John Gruber e Markdown.pl. Conserva gli elementi di base di Markdown e aggiunge, tra l'altro, i blocchi di codice delimitati, la barra inversa a fine riga per le interruzioni di riga forzate e oltre 500 esempi per i test di conformità. [5][7]

### Quali estensioni aggiunge GitHub Flavored Markdown a CommonMark?

GitHub Flavored Markdown (GFM), definito nella versione 0.29-gfm del 6 aprile 2019 come sovrainsieme proprio di CommonMark, aggiunge cinque estensioni: tabelle, voci degli elenchi di attività, testo barrato, riconoscimento esteso dei collegamenti automatici ed esclusione di determinati tag HTML grezzi. GitHub.com e GitHub Enterprise eseguono anche operazioni di post-elaborazione e sanitizzazione dopo aver convertito GFM in HTML. [6]

### Come viene usato Markdown nella proposta llms.txt per gli agenti di IA?

La proposta llms.txt usa un file Markdown collocato all'indirizzo /llms.txt o in un percorso come /docs/llms.txt, con sezioni in ordine fisso, per consentire ai modelli linguistici e agli agenti di IA di leggere una panoramica del sito e seguire i collegamenti alla documentazione dettagliata. Propone inoltre di rendere disponibili versioni Markdown ripulite delle singole pagine a URL con estensione .md, individuabili tramite collegamenti con rel="alternate" e type="text/markdown". [8]

## Frasi citabili

- Markdown fu sviluppato nel 2004 da John Gruber con il contributo sostanziale di Aaron Swartz. [2][5]
- Il 17 dicembre 2004 John Gruber pubblicò Markdown 1.0.1 come script Perl da 18 KB con una licenza open source di tipo BSD. [3]
- Il Markdown originale supporta l'HTML grezzo in linea, applica automaticamente l'escape ai segni di minore e alle e commerciali letterali preservando le entità HTML e trae ispirazione per la sua sintassi soprattutto dalla posta elettronica in testo semplice. [4]
- La RFC 7763, pubblicata dall'Internet Engineering Task Force nel marzo 2016, registra il tipo di contenuto text/markdown con un parametro charset obbligatorio e un parametro variant facoltativo. [1]
- La RFC 7764, pubblicata nel marzo 2016 come documento informativo complementare alla RFC 7763, fornisce modelli di registrazione per otto varianti di Markdown, tra cui MultiMarkdown, GitHub-Flavored Markdown, Pandoc e CommonMark. [2]
- Il progetto della specifica CommonMark, avviato nel 2014, comprende oltre 500 esempi integrati per i test di conformità e implementazioni di riferimento con licenza BSD in C (cmark) e JavaScript (commonmark.js). [5][7]
- GitHub Flavored Markdown (GFM) versione 0.29-gfm, datata 6 aprile 2019, è un sovrainsieme proprio di CommonMark che definisce cinque estensioni: tabelle, voci degli elenchi di attività, testo barrato, riconoscimento esteso dei collegamenti automatici ed esclusione di determinati tag HTML grezzi. [6]
- La proposta llms.txt, pubblicata da Jeremy Howard il 3 settembre 2024 e aggiornata alla versione 2 il 10 agosto 2026, prevede per i modelli linguistici e gli agenti di IA file Markdown all'indirizzo /llms.txt e versioni .md delle pagine individuabili tramite collegamenti con type="text/markdown". [8]

## Cronologia

- 2004: John Gruber sviluppa Markdown con il contributo sostanziale di Aaron Swartz e pubblica una sintassi di formattazione in testo semplice e il convertitore in Perl Markdown.pl. [2][3][5]
- 2004-12-17: John Gruber pubblica Markdown 1.0.1, l'ultimo aggiornamento dello script originale Markdown.pl. [3][5]
- 2014: John MacFarlane, David Greenspan, Vicent Marti, Neil Williams, Benjamin Dumke-von der Ehe e Jeff Atwood avviano il progetto della specifica CommonMark. [5][7]
- 2016-03: L'IETF pubblica la RFC 7763 di categoria Informational, che registra il tipo di contenuto text/markdown, e le indicazioni complementari nella RFC 7764. [1][2]
- 2019-04-06: GitHub pubblica la versione 0.29-gfm della specifica GitHub Flavored Markdown, basata su CommonMark. [6]
- 2024-09-03: Jeremy Howard pubblica la proposta llms.txt, che usa file Markdown per orientare i modelli linguistici e gli agenti di IA nella consultazione dei siti web. [8]
- 2026-08-10: Su llmstxt.org viene aggiornata la versione 2 della proposta llms.txt, che descrive i file di panoramica in Markdown, le versioni .md delle pagine e il meccanismo per individuarle tramite collegamenti con type="text/markdown". [8]

## Fonti

1. RFC 7763: The text/markdown Media Type. Internet Engineering Task Force (IETF). pubblicato 2016-03. https://www.rfc-editor.org/rfc/rfc7763.txt (verificato 2026-11-23; tier 1: government or public registry)
2. RFC 7764: Guidance on Markdown: Design Philosophies, Stability Strategies, and Select Registrations. Internet Engineering Task Force (IETF). pubblicato 2016-03. https://www.rfc-editor.org/rfc/rfc7764.txt (verificato 2026-11-23; tier 1: government or public registry)
3. Daring Fireball: Markdown. Daring Fireball. https://daringfireball.net/projects/markdown/ (verificato 2026-11-23; tier 3: official site)
4. Daring Fireball: Markdown Syntax Documentation. Daring Fireball. https://daringfireball.net/projects/markdown/syntax (verificato 2026-11-23; tier 3: official site)
5. CommonMark. CommonMark. https://commonmark.org/ (verificato 2026-11-23; tier 3: official site)
6. GitHub Flavored Markdown Spec. GitHub. pubblicato 2019-04-06. https://github.github.com/gfm/ (verificato 2026-11-23; tier 3: official site)
7. GitHub - commonmark/commonmark-spec: CommonMark spec, with reference implementations in C and JavaScript · GitHub. CommonMark (GitHub). https://github.com/commonmark/commonmark-spec (verificato 2026-11-23; tier 3: official site)
8. The /llms.txt file, v2 – llms-txt. llmstxt.org. pubblicato 2024-09-03. https://llmstxt.org/ (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Markdown." Versione 84e0f3a9, 2026-11-23. https://mimirwiki.com/it/wiki/markdown
