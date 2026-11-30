---
title: "llms.txt"
subtitle: "File Markdown proposto per indirizzare gli agenti di IA ai contenuti principali di un sito web"
canonical_url: https://mimirwiki.com/it/wiki/llms-txt
language: it
page_class: anchor
revision_sha256: a473d166b29b4d5325c098268dbdf8c5125168b2e8c29fde3a0dbe7c0d29dcfc
date_modified: 2026-11-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/it/wiki/llms-txt.md
  txt: https://mimirwiki.com/it/wiki/llms-txt.txt
  json: https://mimirwiki.com/it/wiki/llms-txt.json
  jsonld: https://mimirwiki.com/it/wiki/llms-txt.jsonld
translations:
  en: https://mimirwiki.com/wiki/llms-txt
  ko: https://mimirwiki.com/ko/wiki/llms-txt
  ja: https://mimirwiki.com/ja/wiki/llms-txt
  zh: https://mimirwiki.com/zh/wiki/llms-txt
  es: https://mimirwiki.com/es/wiki/llms-txt
  de: https://mimirwiki.com/de/wiki/llms-txt
  fr: https://mimirwiki.com/fr/wiki/llms-txt
  pt: https://mimirwiki.com/pt/wiki/llms-txt
  ru: https://mimirwiki.com/ru/wiki/llms-txt
  hi: https://mimirwiki.com/hi/wiki/llms-txt
  ar: https://mimirwiki.com/ar/wiki/llms-txt
---

# llms.txt

> llms.txt è una proposta di convenzione per il web. Prevede un file Markdown, di solito all’indirizzo /llms.txt, che offre agli agenti di IA una breve panoramica del sito e rimanda a versioni Markdown essenziali delle pagine principali. Jeremy Howard ha pubblicato la proposta il 3 settembre 2024 e la versione 2 nell’agosto 2026. La proposta è aperta alla comunità e la pubblicazione del file è facoltativa.

llms.txt è una proposta di convenzione per il web secondo cui un sito pubblica un file Markdown denominato llms.txt, che offre ai modelli linguistici di grandi dimensioni e agli agenti di IA una breve panoramica del sito e collegamenti a contenuti più dettagliati, facili da elaborare per questi modelli. Jeremy Howard ha pubblicato la proposta il 3 settembre 2024 su llmstxt.org e ne ha diffuso una seconda versione, v2, nell’agosto 2026. Il file può trovarsi alla radice del sito (/llms.txt) o in qualsiasi sottopercorso e presenta le sezioni in un ordine fisso, interpretabile dai normali parser. llmstxt.org presenta llms.txt come una proposta tuttora aperta ai contributi della comunità.

**Noto anche come:** /llms.txt, Il file /llms.txt, Proposta llms.txt

## Fatti chiave

- **Prima pubblicazione:** 2024-09-03 [1]
- **Versione attuale:** v2 (agosto 2026) (al 2026-11-21) [2]
- **Autore:** Jeremy Howard [1]
- **Contenuto obbligatorio:** Un titolo H1 con il nome del progetto o del sito [1]
- **Posizione:** /llms.txt alla radice del sito, oppure in qualsiasi sottopercorso [1]

## Dati essenziali

- **Tipo:** Proposta di convenzione per il web relativa a un file guida in Markdown destinato a LLM e agenti di IA [1]
- **Autore:** Jeremy Howard [1]
- **Prima pubblicazione:** 2024-09-03 [1]
- **Versione attuale:** v2 (agosto 2026) (al 2026-11-21) [2]
- **Nome del file:** llms.txt [1]
- **Posizione:** Radice del sito (/llms.txt) o qualsiasi sottopercorso, per esempio /docs/llms.txt [1]
- **Formato:** Markdown con sezioni in ordine fisso [1]
- **Contenuto obbligatorio:** Un titolo H1 con il nome del progetto o del sito [1]
- **Individuazione:** Relazioni di collegamento alternate (tipo text/markdown) e describedby [1]
- **Stato:** Proposta aperta ai contributi della comunità [1]
- **Repository:** github.com/AnswerDotAI/llms-txt (licenza Apache-2.0) [3]
- **Strumenti di riferimento:** Pacchetto Python llms-txt con il comando llms_txt2ctx [4]

## Che cos’è llms.txt

La proposta llms.txt prevede che un sito web pubblichi un file [Markdown](https://mimirwiki.com/it/wiki/markdown) per offrire ai modelli linguistici di grandi dimensioni (LLM) e agli agenti di IA una guida sintetica ai propri contenuti.[1] Secondo la proposta, le pagine web sono progettate per lettori umani: elementi di navigazione, pubblicità e script circondano le informazioni in una pagina HTML, e la maggior parte dei siti è troppo estesa per rientrare nella finestra di contesto di un modello.[1] Un file llms.txt riunisce quindi in un unico punto brevi informazioni introduttive, indicazioni e collegamenti a file Markdown più dettagliati.[1]

La proposta llms.txt si articola in due parti. La prima è il file `llms.txt` stesso. La seconda è una versione Markdown essenziale di ogni pagina che potrebbe servire a un agente, disponibile all’URL della pagina originale con l’estensione `.md`.[1] Si prevede che gli agenti leggano il file llms.txt o effettuino una ricerca al suo interno, individuino ciò che serve e seguano i collegamenti pertinenti, così da recuperare i contenuti dettagliati solo quando occorrono.[1]

Jeremy Howard ha pubblicato la proposta llms.txt il 3 settembre 2024 e ha diffuso un testo riveduto, denominato v2, nell’agosto 2026.[1][2] La proposta è mantenuta nel repository AnswerDotAI/llms-txt su GitHub con licenza Apache-2.0.[3] Secondo la proposta, i file llms.txt sono utilizzati soprattutto per la documentazione del software.[1]

## Formato del file llms.txt

Un file llms.txt è scritto in Markdown e contiene le parti seguenti in un ordine fisso.[1]

- Un indicatore facoltativo dell’ordine dei byte (BOM)
- Un titolo H1 con il nome del progetto o del sito, l’unico elemento obbligatorio
- Un blocco di citazione con un breve riepilogo del progetto
- Da zero a più sezioni Markdown, composte da elementi di qualsiasi tipo eccetto i titoli, con informazioni più dettagliate
- Da zero a più sezioni introdotte da titoli H2, ciascuna con un elenco di collegamenti a contenuti di approfondimento

Ogni voce di un elenco di collegamenti in llms.txt è un collegamento ipertestuale Markdown nella forma `[nome](url)`, eventualmente seguito da due punti e da note sul file collegato.[1] Una sezione intitolata Optional raccoglie collegamenti secondari che un agente può saltare quando serve un contesto più breve. Nella v2 si tratta di una semplice convenzione, perché gli strumenti che attribuivano alla sezione un significato operativo non fanno più parte della proposta.[1][2]

La proposta adotta Markdown al posto di un formato strutturato come XML perché i file sono destinati alla lettura da parte di modelli linguistici e agenti. La struttura fissa consente comunque di elaborarli con parser convenzionali ed espressioni regolari.[1]

## Posizione e individuazione di llms.txt

Un file llms.txt può essere collocato nel percorso radice di un sito web, `/llms.txt`, o in qualsiasi sottopercorso, come `/docs/llms.txt`. Il file si applica agli URL che ricadono sotto il percorso in cui si trova. Se a un URL si applicano più file, gli agenti dovrebbero usare quello più specifico.[1] La prima versione della proposta ammetteva i sottopercorsi senza definirne il significato. La v2 ha aggiunto questa regola.[2]

Per le singole pagine, la proposta llms.txt prevede una versione Markdown allo stesso URL, aggiungendo `.md` (`page.html.md`) oppure sostituendo l’estensione (`page.md`). Per gli URL privi di nome di file si usa `index.html.md` o `index.md`.[1] La prima versione specificava solo la forma con l’estensione aggiunta.[2]

La versione 2 ha introdotto l’individuazione tramite relazioni di collegamento standard. Un collegamento con `rel="alternate"` e `type="text/markdown"` punta alla versione Markdown di una pagina, mentre `rel="describedby"` punta al file llms.txt che si applica a quella pagina. Entrambi possono essere specificati tramite elementi HTML `link` o in un’intestazione HTTP `Link`.[1][2] I tipi di relazione `alternate` e `describedby` figurano nel registro IANA delle relazioni di collegamento.[9] La proposta non usa il prefisso di percorso `/.well-known/` definito dalla RFC 8615, poiché gli URI well-known sono disponibili solo alla radice dell’origine, mentre molti autori controllano soltanto un percorso su un host condiviso.[1][8]

## Differenze tra llms.txt, robots.txt e sitemap.xml

llms.txt e [robots.txt](https://mimirwiki.com/it/wiki/robots-txt) hanno funzioni diverse. Il Robots Exclusion Protocol, pubblicato dall’IETF come RFC 9309 nel settembre 2022, consente ai gestori dei servizi di stabilire in che modo i crawler possono accedere ai loro contenuti.[7] La proposta llms.txt affida a robots.txt il controllo dell’accesso e descrive il contenuto di llms.txt come informazione da consultare all’occorrenza, quando un agente ha bisogno di documentarsi su un argomento per assistere un utente.[1]

llms.txt si distingue anche da una [sitemap](https://mimirwiki.com/it/wiki/sitemaps), che elenca tutte le pagine indicizzabili del sito destinate alla lettura umana. Secondo la proposta, una sitemap non può svolgere la stessa funzione per tre ragioni: spesso non elenca le versioni delle pagine leggibili dagli LLM, non include URL di siti esterni e i documenti che comprende sono di solito troppo estesi, nel loro insieme, per rientrare in una finestra di contesto.[1] llms.txt è descritto come una panoramica basata su una selezione dei contenuti.[1]

L’autore prevedeva che llms.txt sarebbe stato utile soprattutto per l’inferenza, cioè al momento di rispondere a una domanda, anziché per l’addestramento dei modelli. Il testo della v2 riferisce che il file è stato usato in questo modo.[1]

## Adozione e strumenti per llms.txt

Il testo della v2 della proposta llms.txt, redatto dall’autore, afferma che migliaia di siti pubblicano un file llms.txt e che OpenAI, Anthropic e l’API Gemini di Google ne pubblicano uno per la rispettiva documentazione per sviluppatori.[1] Cita Mintlify, GitBook, Yoast SEO, AIOSEO e Wix tra le piattaforme e i plugin in grado di generare il file automaticamente.[1]

La documentazione di Mintlify indica che la piattaforma ospita un file llms.txt alla radice di ogni progetto di documentazione e genera anche un file denominato `llms-full.txt`.[10] Il nome `llms-full.txt` proviene da piattaforme di questo tipo e non compare nella proposta di llmstxt.org.[1][10] Un esempio pubblico è il sito di documentazione del [Model Context Protocol](https://mimirwiki.com/it/wiki/model-context-protocol), che rende disponibile un indice delle proprie pagine all’indirizzo `modelcontextprotocol.io/llms.txt`.[11]

Il sito llmstxt.org documenta un pacchetto Python, `llms-txt`, che include uno strumento a riga di comando denominato `llms_txt2ctx`. Lo strumento analizza un file llms.txt e ne ricava un file di contesto in XML.[4] La prima versione della proposta descriveva questo strumento. Nella v2, l’espansione del contesto non fa più parte della proposta.[2]

## Stato e limiti di llms.txt

llms.txt è una proposta. llmstxt.org descrive la specifica come aperta ai contributi della comunità e ne mantiene una panoramica informale in un repository GitHub pubblico.[1] La documentazione di Lighthouse per Chrome, aggiornata l’ultima volta il 5 maggio 2026, definisce llms.txt una convenzione emergente. Lighthouse considera il controllo di llms.txt non applicabile quando il sito restituisce un codice 404 per il file, poiché fornirlo è facoltativo, e segnala una pagina solo se si verifica un errore del server durante il recupero del file.[5]

La pubblicazione di llms.txt non è un requisito per le funzionalità di ricerca basate sull’IA di Google. La documentazione di Google Search Central, aggiornata l’ultima volta il 10 dicembre 2025, afferma che i gestori dei siti non devono creare nuovi file leggibili dalle macchine o file di testo per l’IA per comparire in AI Overviews o AI Mode.[6]

llms.txt non sostituisce le altre convenzioni del web. Le autorizzazioni dei crawler restano di competenza di robots.txt, mentre l’indice esaustivo delle pagine è una funzione della sitemap.[1][7] La proposta osserva che un file llms.txt può rimandare al markup dei dati strutturati usato sul sito, per aiutare i modelli a interpretarlo nel suo contesto.[1]

## Domande frequenti

### Che cos’è llms.txt?

llms.txt è un file Markdown proposto per dare agli agenti di IA una breve panoramica del sito web che lo pubblica e collegamenti a contenuti più dettagliati. Jeremy Howard ha pubblicato la proposta il 3 settembre 2024. [1]

### Dove si colloca un file llms.txt?

Nel percorso radice /llms.txt o in qualsiasi sottopercorso, per esempio /docs/llms.txt. Il file si applica agli URL sotto il percorso in cui si trova. Se più file si applicano allo stesso URL, vale quello più specifico. [1]

### llms.txt è uno standard web ufficiale?

llmstxt.org descrive llms.txt come una proposta aperta ai contributi della comunità. La documentazione di Lighthouse per Chrome, aggiornata l’ultima volta il 5 maggio 2026, lo definisce una convenzione emergente e considera facoltativa la pubblicazione del file. [1][5]

### In che cosa si distingue llms.txt da robots.txt?

robots.txt, definito nella RFC 9309, indica ai crawler quali modalità di accesso a un sito sono consentite. llms.txt non stabilisce autorizzazioni. Offre una selezione di contenuti che un agente consulta all’occorrenza per trovare le informazioni principali del sito. [1][7]

### Google richiede llms.txt per AI Overviews o AI Mode?

No. La documentazione di Google Search Central, aggiornata l’ultima volta il 10 dicembre 2025, indica che non occorrono nuovi file leggibili dalle macchine o file di testo per l’IA per comparire in queste funzionalità. [6]

### Che cosa è cambiato nella v2 di llms.txt?

La versione 2, pubblicata nell’agosto 2026, ha introdotto l’individuazione tramite le relazioni di collegamento alternate e describedby, ha ammesso due forme di URL per le versioni Markdown delle pagine, ha definito a quali URL si applica un file collocato in un sottopercorso e ha rimosso dalla proposta gli strumenti di espansione del contesto. [2]

## Frasi citabili

- Jeremy Howard ha pubblicato la proposta llms.txt il 3 settembre 2024. [1]
- La versione 2 della proposta llms.txt è stata pubblicata nell’agosto 2026. [2]
- L’unico elemento obbligatorio di un file llms.txt è un titolo H1 con il nome del progetto o del sito. [1]
- Un file llms.txt può essere collocato alla radice di un sito web o in qualsiasi sottopercorso e si applica agli URL sotto il percorso in cui si trova. [1]
- La versione 2 della proposta llms.txt raccomanda le relazioni di collegamento alternate, con tipo text/markdown, e describedby per l’individuazione. [1]
- La documentazione di Lighthouse per Chrome, aggiornata l’ultima volta il 5 maggio 2026, indica che pubblicare un file llms.txt è facoltativo. [5]
- La documentazione di Google Search Central afferma che non occorrono nuovi file leggibili dalle macchine o file di testo per l’IA per comparire in AI Overviews o AI Mode. [6]
- La proposta llms.txt è mantenuta nel repository AnswerDotAI/llms-txt su GitHub con licenza Apache-2.0. [3]

## Cronologia

- 2024-09-03: Jeremy Howard pubblica la proposta llms.txt. [1]
- 2026-08: Viene pubblicata la versione 2 della proposta llms.txt. [2]

## Fonti

1. The /llms.txt file, v2 – llms-txt. llmstxt.org. pubblicato 2024-09-03. https://llmstxt.org/ (verificato 2026-11-21; tier 3: official site)
2. Changes – llms-txt. llmstxt.org. pubblicato 2026-08. https://llmstxt.org/changes.html (verificato 2026-11-21; tier 3: official site)
3. GitHub - AnswerDotAI/llms-txt: The /llms.txt file, helping language models use your website. AnswerDotAI (GitHub). https://github.com/AnswerDotAI/llms-txt (verificato 2026-11-21; tier 3: official site)
4. Python module & CLI – llms-txt. llmstxt.org. https://llmstxt.org/intro.html (verificato 2026-11-21; tier 3: official site)
5. llms.txt | Lighthouse | Chrome for Developers. Google (Chrome for Developers). pubblicato 2026-05-05. https://developer.chrome.com/docs/lighthouse/agentic-browsing/llms-txt (verificato 2026-11-21; tier 3: official site)
6. AI Features and Your Website | Google Search Central | Documentation | Google for Developers. Google Search Central. pubblicato 2025-12-10. https://developers.google.com/search/docs/appearance/ai-features (verificato 2026-11-21; tier 3: official site)
7. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). pubblicato 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (verificato 2026-11-21; tier 1: government or public registry)
8. RFC 8615: Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). pubblicato 2019-05. https://www.rfc-editor.org/rfc/rfc8615.txt (verificato 2026-11-21; tier 1: government or public registry)
9. Link Relations. Internet Assigned Numbers Authority (IANA). pubblicato 2026-06-12. https://www.iana.org/assignments/link-relations/link-relations.xhtml (verificato 2026-11-21; tier 1: government or public registry)
10. llms.txt - Mintlify. Mintlify. https://www.mintlify.com/docs/ai/llmstxt (verificato 2026-11-21; tier 3: official site)
11. Model Context Protocol (llms.txt documentation index). Model Context Protocol project. https://modelcontextprotocol.io/llms.txt (verificato 2026-11-21; tier 3: official site)

## Cita questa pagina

Mimirwiki. "llms.txt." Versione a473d166, 2026-11-21. https://mimirwiki.com/it/wiki/llms-txt
