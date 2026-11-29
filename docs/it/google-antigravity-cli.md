---
title: "Google Antigravity CLI"
subtitle: "Interfaccia a riga di comando di Google (`agy`) per delegare dal terminale attività di sviluppo software ad agenti di programmazione con Skills e MCP"
canonical_url: https://mimirwiki.com/it/wiki/google-antigravity-cli
language: it
page_class: entity
revision_sha256: f0ee4bf60c6ed22c1f8f43115b312714767db3c0689d826fd625aca3126b49ac
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/google-antigravity-cli.md
  txt: https://mimirwiki.com/it/wiki/google-antigravity-cli.txt
  json: https://mimirwiki.com/it/wiki/google-antigravity-cli.json
  jsonld: https://mimirwiki.com/it/wiki/google-antigravity-cli.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity-cli
  ko: https://mimirwiki.com/ko/wiki/google-antigravity-cli
  ja: https://mimirwiki.com/ja/wiki/google-antigravity-cli
  zh: https://mimirwiki.com/zh/wiki/google-antigravity-cli
  es: https://mimirwiki.com/es/wiki/google-antigravity-cli
  de: https://mimirwiki.com/de/wiki/google-antigravity-cli
  fr: https://mimirwiki.com/fr/wiki/google-antigravity-cli
  pt: https://mimirwiki.com/pt/wiki/google-antigravity-cli
  ru: https://mimirwiki.com/ru/wiki/google-antigravity-cli
  hi: https://mimirwiki.com/hi/wiki/google-antigravity-cli
  ar: https://mimirwiki.com/ar/wiki/google-antigravity-cli
---

# Google Antigravity CLI

> Antigravity CLI fa parte dell'ecosistema di sviluppo di Google Antigravity, che comprende anche integrazioni con Google Cloud. Supporta attività di programmazione dal terminale, Skills personalizzate e flussi di lavoro per agenti guidati da specifiche. Il 26 novembre 2026, nella segnalazione GitHub #1890, un utente ha riportato un consumo della quota Gemini circa quattro volte maggiore nella versione 1.5.17 rispetto alla 1.5.16 usando `agy acp --agent` con agenti personalizzati. Un manutentore ha spiegato che per questi agenti si applica un tasso di detrazione dalla quota più elevato. Non è stato pubblicato un moltiplicatore fisso valido per tutti gli account e i modelli.

Google Antigravity CLI (`agy`) è l'interfaccia a riga di comando della piattaforma Google Antigravity per gli agenti di programmazione. Consente agli sviluppatori di eseguire flussi di lavoro strutturati per lo sviluppo software e di usare Skills riutilizzabili e integrazioni con il Model Context Protocol (MCP) direttamente dal terminale.

**Noto anche come:** Antigravity CLI, agy CLI, google-antigravity/antigravity-cli

## Fatti chiave

- **Sviluppatore ed ecosistema:** Google (piattaforma Google Antigravity e Google Cloud Codelabs) (al 2026-11-29) [7]
- **Eseguibile e repository della CLI:** `agy` (`github.com/google-antigravity/antigravity-cli`) (al 2026-11-29) [1]
- **Funzionalità principali:** Agenti di programmazione da terminale, Skills riutilizzabili, sviluppo guidato da specifiche e strumenti compatibili con il Model Context Protocol (MCP) (al 2026-11-29) [5]
- **Discussione sulla quota di novembre 2026:** Segnalazione GitHub #1890 (aperta il 26 novembre 2026) sul consumo della quota da parte degli agenti personalizzati nelle versioni 1.5.17 e 1.5.16 (al 2026-11-29) [1]

## Dati essenziali

- **Nome del prodotto:** Google Antigravity CLI (`agy`) [1]
- **Sviluppatore:** Google [7]
- **Categoria:** Interfaccia a riga di comando per agenti IA di programmazione [2]
- **Estensibilità:** Antigravity Skills, Model Context Protocol (MCP), agenti personalizzati [4]
- **Portale ufficiale:** antigravity.google [7]

## Panoramica e ruolo nella piattaforma Google Antigravity

**Google Antigravity CLI** (`agy`) è l'interfaccia da terminale della piattaforma di sviluppo basata su agenti **Google Antigravity** (`antigravity.google`). Permette agli sviluppatori di delegare ad agenti IA attività di programmazione, debugging e flussi di lavoro di progetto direttamente dalla riga di comando [2][3][7].

Google pubblica una serie di **Google Codelabs** ufficiali che introducono all'uso della CLI (*Accelerating Development with Antigravity CLI* e *Hands-on with Antigravity CLI*) e spiegano come iniziare a usarla su Google Cloud (*Get Started with Antigravity on Google Cloud*) [2][3][6].

## Skills, integrazione MCP e sviluppo guidato da specifiche

I Codelabs di Google illustrano tre schemi architetturali fondamentali per organizzare il lavoro con Antigravity CLI [4][5]: - **Antigravity Skills**: pacchetti di istruzioni riutilizzabili, scritti dai team per far sì che gli agenti seguano procedure, convenzioni e passaggi di verifica coerenti tra i diversi repository [4]. - **Model Context Protocol (MCP)**: collegamenti strutturati che permettono agli agenti da terminale di interagire con strumenti di sviluppo esterni e fonti di informazioni di contesto [5]. - **Sviluppo guidato da specifiche (Spec-Driven Development)**: flussi di lavoro in più passaggi, eseguiti dal terminale, che combinano specifiche, Skills e strumenti MCP per guidare l'esecuzione degli agenti in modo prevedibile [5].

## Discussione di novembre 2026 sul consumo della quota degli agenti personalizzati (segnalazione #1890)

Il **26 novembre 2026**, uno sviluppatore ha aperto la **segnalazione GitHub #1890** nel repository `google-antigravity/antigravity-cli`, con il titolo originale `[Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16` [1].

Nella discussione del repository ufficiale, un manutentore del progetto ha spiegato che agli agenti personalizzati avviati tramite `--agent` si applica un tasso di detrazione dalla quota più elevato rispetto agli agenti predefiniti [1]. Il valore di circa **quattro volte** deriva dal confronto tra le versioni `1.5.17` e `1.5.16` effettuato da un singolo utente nelle proprie condizioni di prova. Non è stato pubblicato ufficialmente come moltiplicatore universale valido per tutti gli account e i modelli [1].

## Ambito di applicazione e dettagli non confermati sulle regole della quota

Al 29 novembre 2026, la risposta del manutentore alla segnalazione GitHub #1890 conferma che all'uso degli agenti personalizzati si applica un tasso di detrazione più elevato. La documentazione ufficiale pubblica non specifica un moltiplicatore fisso valido per tutti gli account e i modelli, i limiti precisi delle regole per ciascuna fascia o eventuali tempistiche per rivedere il calcolo del consumo della quota degli agenti personalizzati [1].

## Domande frequenti

### Che cos'è Google Antigravity CLI?

Google Antigravity CLI (comando `agy`) è l'interfaccia a riga di comando di Google per delegare dal terminale attività di sviluppo software agli agenti di programmazione di Antigravity. Supporta Skills riutilizzabili, strumenti MCP e flussi di lavoro su Google Cloud. [2][4][5][6][7]

### Come varia il consumo della quota tra agenti predefiniti e agenti personalizzati in Antigravity CLI?

Nella segnalazione GitHub #1890, aperta il 26 novembre 2026, un manutentore del repository ha spiegato che agli agenti personalizzati si applica un tasso di detrazione dalla quota più elevato rispetto agli agenti predefiniti. La spiegazione è seguita alla segnalazione di un utente che aveva osservato un consumo della quota Gemini circa quattro volte maggiore nella versione 1.5.17 rispetto alla 1.5.16. [1]

### Il valore di quattro volte è un moltiplicatore fisso ufficiale per tutti gli utenti di Antigravity CLI?

No. Il valore deriva dalla segnalazione di un bug da parte di un utente che ha confrontato le versioni 1.5.17 e 1.5.16 nelle proprie condizioni di prova. Non è stato pubblicato ufficialmente un moltiplicatore fisso valido per tutti gli account e i modelli. [1]

### Quali tutorial ufficiali sono disponibili per imparare a usare Antigravity CLI?

Google Codelabs pubblica guide ufficiali sulle basi di Antigravity CLI, sull'uso pratico dal terminale, sulla creazione di Antigravity Skills, sui flussi di lavoro guidati da specifiche con Skills e MCP e sui primi passi con Google Cloud. [2][3][4][5][6]

## Frasi citabili

- Google Antigravity CLI (`agy`) è lo strumento da terminale di Google per gli agenti di programmazione, documentato nei Google Codelabs ufficiali e su antigravity.google. [2][3][6][7]
- Antigravity CLI consente di creare Skills riutilizzabili e di eseguire flussi di lavoro per agenti guidati da specifiche e integrati con strumenti compatibili con il Model Context Protocol (MCP). [4][5]
- Il 26 novembre 2026, nella segnalazione GitHub #1890 del repository google-antigravity/antigravity-cli, un utente ha riportato che `agy acp --agent <custom-agent>` consumava circa quattro volte più quota Gemini per token nella versione 1.5.17 rispetto alla 1.5.16. [1]
- Nella segnalazione #1890, un manutentore ha dichiarato che agli agenti personalizzati si applica un tasso di detrazione dalla quota più elevato. Resta da confermare l'esistenza di un moltiplicatore fisso valido per tutti gli account e i modelli. [1]

## Cronologia

- 2026-11-26: Nel repository google-antigravity/antigravity-cli viene aperta la segnalazione GitHub #1890, che riporta un maggiore consumo della quota Gemini per gli agenti personalizzati (`agy acp --agent`) nella versione 1.5.17 rispetto alla 1.5.16. [1]

## Fonti

1. [Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 (Issue #1890). GitHub (google-antigravity/antigravity-cli). pubblicato 2026-11-26. https://github.com/google-antigravity/antigravity-cli/issues/1890 (verificato 2026-11-29; tier 3: official site)
2. Accelerating Development with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/genai-for-dev-antigravity-cli (verificato 2026-11-29; tier 3: official site)
3. Hands-on with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/antigravity-cli-hands-on (verificato 2026-11-29; tier 3: official site)
4. Authoring Google Antigravity Skills. Google Codelabs. https://codelabs.developers.google.com/getting-started-with-antigravity-skills (verificato 2026-11-29; tier 3: official site)
5. Spec-Driven Development with Antigravity CLI - Structured Agent Workflows with Skills and MCP. Google Codelabs. https://codelabs.developers.google.com/sdd-agy-cli (verificato 2026-11-29; tier 3: official site)
6. Get Started with Antigravity on Google Cloud. Google Codelabs. https://codelabs.developers.google.com/get-started-with-antigravity-on-google-cloud (verificato 2026-11-29; tier 3: official site)
7. Google Antigravity. Google. https://antigravity.google/ (verificato 2026-11-29; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Google Antigravity CLI." Versione f0ee4bf6, 2026-11-29. https://mimirwiki.com/it/wiki/google-antigravity-cli
