---
title: "Claude Ship"
subtitle: "Suite di agenti Anthropic per esaminare, correggere e approvare le pull request su GitHub"
canonical_url: https://mimirwiki.com/it/wiki/claude-ship
language: it
page_class: entity
revision_sha256: 6577dd5da85a4ed213110058987381302963989c46f2a099f907c9a6da0cb8dc
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/it/wiki/claude-ship.md
  txt: https://mimirwiki.com/it/wiki/claude-ship.txt
  json: https://mimirwiki.com/it/wiki/claude-ship.json
  jsonld: https://mimirwiki.com/it/wiki/claude-ship.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-ship
  ko: https://mimirwiki.com/ko/wiki/claude-ship
  ja: https://mimirwiki.com/ja/wiki/claude-ship
  zh: https://mimirwiki.com/zh/wiki/claude-ship
  es: https://mimirwiki.com/es/wiki/claude-ship
  de: https://mimirwiki.com/de/wiki/claude-ship
  fr: https://mimirwiki.com/fr/wiki/claude-ship
  pt: https://mimirwiki.com/pt/wiki/claude-ship
  ru: https://mimirwiki.com/ru/wiki/claude-ship
  hi: https://mimirwiki.com/hi/wiki/claude-ship
  ar: https://mimirwiki.com/ar/wiki/claude-ship
---

# Claude Ship

> Claude Ship è la suite di Anthropic composta da tre agenti per le pull request su GitHub, disponibili per i piani Claude Team ed Enterprise: Code Review (disponibile al pubblico), PR Steward (beta pubblica) e Claude Approvals (beta pubblica). Annunciata il 2026-11-23, automatizza i risultati della revisione del codice, i commit di correzione e i controlli di approvazione basati su politiche, lasciando l'applicazione delle regole di merge alle impostazioni del repository e alle regole di GitHub.

Claude Ship è un insieme di agenti IA sviluppati da Anthropic per esaminare le pull request su GitHub, inviare correzioni e valutare le politiche di approvazione. Annunciato il 2026-11-23, Claude Ship raggruppa tre agenti: Code Review (disponibile al pubblico dal 2026-10-15), PR Steward (beta pubblica) e Claude Approvals (beta pubblica). Claude Ship è disponibile per i piani Claude Team ed Enterprise e opera insieme alle impostazioni del repository e ai controlli di protezione dei rami o alle regole (ruleset) di GitHub.

**Noto anche come:** Agenti Claude Ship, /ship

## Fatti chiave

- **Sviluppatore:** Anthropic [1]
- **Data dell'annuncio:** 2026-11-23 [1]
- **Stato dei componenti:** Code Review: disponibile al pubblico; PR Steward e Claude Approvals: beta pubblica (al 2026-11-24) [1]
- **Piani idonei:** Piani Claude Team ed Enterprise su GitHub (al 2026-11-24) [4]

## Dati essenziali

- **Sviluppatore:** Anthropic [1]
- **Annunciato:** 2026-11-23 [1]
- **Componenti:** Code Review, PR Steward, Claude Approvals [4]
- **Stato di Code Review:** Disponibile al pubblico (dal 2026-10-15; anteprima di ricerca 2026-03-09) (al 2026-11-24) [3]
- **Stato di PR Steward:** Beta pubblica (al 2026-11-24) [5]
- **Stato di Claude Approvals:** Beta pubblica (al 2026-11-24) [6]
- **Piattaforma:** GitHub (github.com; GitHub Enterprise Server supportato per Code Review e PR Steward) (al 2026-11-24) [5]
- **Piani:** Claude Team ed Enterprise (al 2026-11-24) [4]
- **Modello di fatturazione:** Fatturazione basata sull'uso dei token; Claude Approvals non prevede un costo fisso, ma i classificatori delle politiche e le Code Review attivate vengono fatturati in token (al 2026-11-24) [1]
- **Punto di accesso CLI:** Comando /ship in Claude Code [4]

## Panoramica di Claude Ship e cronologia delle versioni

Claude Ship è un insieme di agenti di [Anthropic](https://mimirwiki.com/it/wiki/anthropic) progettati per portare le pull request su GitHub attraverso la revisione, le correzioni e i controlli di approvazione basati su politiche.[1][4] Anthropic ha annunciato Claude Ship il 2026-11-23, combinando il prodotto esistente Code Review con due nuovi agenti in beta pubblica, PR Steward e Claude Approvals.[1] Le testate tecnologiche indipendenti TechCrunch e The Verge hanno riportato il lancio lo stesso giorno.[11][12]

Code Review precede il lancio più ampio di Claude Ship: Anthropic l'ha introdotto in anteprima di ricerca per le organizzazioni Team ed Enterprise il 2026-03-09 e ne ha annunciato la disponibilità generale il 2026-10-15.[2][3] Al 2026-11-24, Code Review è disponibile al pubblico, mentre PR Steward e Claude Approvals restano in beta pubblica senza una data annunciata per la disponibilità generale.[1][5][6] Gli sviluppatori possono inoltre richiamare `/ship` in Claude Code su singole pull request per inviare modifiche, aprire una pull request, avviare una revisione e rispondere ai feedback e ai controlli falliti.[1][4]

## Agenti di Claude Ship e flusso di lavoro delle pull request

Claude Ship ripartisce la gestione delle pull request tra tre agenti che possono essere eseguiti automaticamente sui repository configurati.[1][4]

- **Code Review** esamina una pull request rispetto al codice circostante tramite più agenti in parallelo, verifica i risultati per filtrare i falsi positivi, classifica i problemi per gravità e pubblica un commento di riepilogo e commenti in linea sulle righe interessate.[2][4] Gli amministratori possono selezionare i livelli di revisione `Quick`, `Standard` (predefinito) o `Deep` per ciascun repository.[3] Alla disponibilità generale, Anthropic ha dichiarato che la maggior parte delle revisioni si completava in 6-10 minuti, contro circa 20 minuti durante l'anteprima di ricerca.[2][3] Nel team di Claude Code, Anthropic ha riportato che le pull request unite sono più che raddoppiate tra giugno e settembre 2026, mentre la quota di quelle annullate è diminuita di oltre il 40%.[1]
- **PR Steward** monitora le pull request aperte in una sessione cloud e invia commit per risolvere i controlli CI falliti causati dal codice modificato, i conflitti di merge, i feedback di revisione di persone o strumenti di revisione come Code Review, e il controllo Claude Approvals.[1][5] Dopo ogni invio, PR Steward pubblica un commento che descrive le modifiche apportate e come annullarle.[1] Gli sviluppatori possono guidare PR Steward commentando `@claude` con istruzioni, oppure fermarlo commentando `@claude stop` o rimuovendo l'etichetta `claude-pr-steward-watching`.[1][5] Per impostazione predefinita, PR Steward ignora le pull request in bozza, quelle provenienti da fork, quelle aperte da bot e gli autori senza permessi di scrittura.[5] La documentazione del prodotto afferma che PR Steward è progettato per non approvare né unire le pull request.[4][5]
- **Claude Approvals** valuta le pull request rispetto a un file di politica del repository memorizzato in `.claude/approvals.yml` e aggiunge un controllo di stato `Claude Approvals` che indica chi deve ancora approvare.[6] Le regole della politica possono specificare pattern di percorso dei file, il numero di posti riservati all'approvazione umana, se Claude si limita a commentare o può pubblicare una revisione di approvazione, e condizioni basate sui fatti della pull request o su classificatori in linguaggio naturale.[1][6] Le condizioni non possono leggere i risultati della CI, quindi i controlli CI devono restare controlli obbligatori separati in GitHub.[6] Anthropic consiglia di avviare le politiche in modalità `observe`, in cui il controllo riporta cosa deciderebbe la politica senza bloccare i merge.[1][6]

## Claude Ship e i controlli di merge di GitHub

Claude Ship si affida alle impostazioni del repository e ai controlli di governance di GitHub per determinare cosa può effettivamente essere unito.[4] Nella propria documentazione, Anthropic avverte che Claude Ship utilizza l'IA e potrebbe non rilevare bug, vulnerabilità di sicurezza o altri problemi, e consiglia alle organizzazioni di usare la protezione dei rami per richiedere le approvazioni desiderate prima del merge.[4]

In Claude Approvals, il controllo blocca un merge solo se configurato come controllo obbligatorio in GitHub, e normalmente non in modalità observe.[4][6] La documentazione avverte inoltre che una pull request può essere unita senza la revisione di un altro essere umano se il controllo non è obbligatorio, se una regola consente all'autore di occupare l'unico posto (`seats: 1`) o imposta `seats: 0`, se GitHub conta l'approvazione di Claude come unica approvazione richiesta, oppure se una regola consente a Claude di approvare senza richiedere prima il superamento di Code Review.[6] Inoltre, l'aggiunta di un file di politica `.claude/approvals.yml` interrompe le Code Review automatiche sui file coperti, a meno che una regola non elenchi esplicitamente `claude/code_review`.[6]

Lato GitHub, l'applicazione dei merge avviene tramite funzionalità della piattaforma come le code di merge delle pull request (disponibili al pubblico dal 2023-07-12), le regole dei revisori obbligatori per i ruleset dei repository (disponibili al pubblico dal 2026-02-17, con approvazioni di team e pattern di esclusione dei percorsi con `!`) e la migrazione automatica dalle regole classiche di protezione dei rami ai ruleset dei repository (rilasciata il 2026-08-11).[8][9][10]

## Disponibilità, configurazione e fatturazione di Claude Ship

Al 2026-11-24, Claude Ship è disponibile per i piani Claude Team ed Enterprise per i repository GitHub.[1][4] Un Owner dell'organizzazione Claude attiva Code Review e PR Steward in Impostazioni organizzazione > Claude Ship su claude.ai, collega un account GitHub e associa la GitHub App di Claude installata da un proprietario dell'organizzazione GitHub; le revisioni vengono eseguite sull'infrastruttura di Anthropic senza aggiungere file di workflow ai repository.[5][7] Claude Approvals si attiva una volta soddisfatti i prerequisiti e quando qualcuno con permessi di merge aggiunge `.claude/approvals.yml` al branch predefinito, anche se un Owner dell'organizzazione Claude può disattivare Approvals a livello di organizzazione.[1][6]

| Agente | Stato (al 2026-11-24) | Ambiente GitHub | Esclusioni di conformità |
| --- | --- | --- | --- |
| Code Review | Disponibile al pubblico | github.com e GitHub Enterprise Server | Zero Data Retention, configurazione HIPAA, CMEK |
| PR Steward | Beta pubblica | github.com e GitHub Enterprise Server (porta 443) | Zero Data Retention, configurazione HIPAA, CMEK |
| Claude Approvals | Beta pubblica | github.com (incluso GitHub Enterprise Cloud) | Zero Data Retention, configurazione HIPAA, CMEK; non può essere avviato con FERPA o Access Transparency |

L'uso di Code Review e PR Steward viene fatturato in base ai token, e gli amministratori possono configurare limiti di spesa mensili.[1][5] Claude Approvals non prevede un costo fisso, ma si applicano addebiti in token per le valutazioni dei classificatori e le Code Review attivate da una politica, anche in modalità observe.[1][6] Eseguire `/ship` localmente in Claude Code conta come normale utilizzo di Claude Code.[1] Nell'annuncio del 2026-11-23, Anthropic ha dichiarato che le organizzazioni Claude Enterprise idonee potevano richiedere almeno 10.000 dollari di crediti Claude Ship entro il 2027-01-15, validi per 30 giorni dalla richiesta.[1]

## Domande frequenti

### Quali sono i tre agenti di Claude Ship?

Claude Ship è composto da Code Review (disponibile al pubblico), PR Steward (beta pubblica) e Claude Approvals (beta pubblica). Code Review pubblica risultati classificati per gravità, PR Steward invia commit di correzione per controlli falliti, conflitti e commenti di revisione, e Claude Approvals valuta le pull request rispetto a un file di politica del repository. [1][4]

### PR Steward può approvare o unire una pull request su GitHub?

No. La documentazione di Anthropic afferma che PR Steward è progettato per non approvare né unire le pull request, e i team devono affidarsi alla protezione dei rami o ai ruleset di GitHub per far rispettare le approvazioni richieste prima del merge. [4][5]

### Come funziona la modalità observe di Claude Approvals?

In modalità observe, il controllo Claude Approvals viene eseguito sulle pull request e mostra cosa deciderebbe la politica in `.claude/approvals.yml`, senza imporre un blocco al merge. La fatturazione in token si applica comunque alle esecuzioni dei classificatori e alle Code Review attivate dalla politica in modalità observe. [1][6]

### Quali organizzazioni non possono usare Claude Ship?

Al 2026-11-24, Claude Ship non è disponibile per le organizzazioni con Zero Data Retention attivo, con la configurazione HIPAA applicata o con chiavi di crittografia gestite dal cliente (CMEK). Inoltre, Claude Approvals non può essere avviato nelle organizzazioni con impostazioni FERPA o Access Transparency. [1][6]

## Frasi citabili

- Anthropic ha annunciato Claude Ship il 2026-11-23 per i piani Claude Team ed Enterprise su GitHub. [1]
- Code Review è entrato in anteprima di ricerca il 2026-03-09 e ha raggiunto la disponibilità generale il 2026-10-15. [2][3]
- Al 2026-11-24, PR Steward e Claude Approvals sono in beta pubblica. [5][6]
- PR Steward è progettato per non approvare né unire le pull request. [4][5]
- Claude Approvals legge le regole da un file di politica .claude/approvals.yml nel repository e non può leggere i risultati della CI nelle condizioni delle regole. [6]
- L'uso di Claude Ship viene fatturato in token, inclusi le valutazioni dei classificatori e le Code Review attivate dalla politica in modalità observe. [1][6]

## Cronologia

- 2026-03-09: Anthropic introduce Code Review per Claude Code in anteprima di ricerca per le organizzazioni Team ed Enterprise. [2]
- 2026-10-15: Anthropic annuncia la disponibilità generale di Code Review con i livelli di revisione del repository Quick, Standard e Deep. [3]
- 2026-11-23: Anthropic annuncia Claude Ship, raggruppando Code Review (disponibile al pubblico) con PR Steward e Claude Approvals in beta pubblica. [1]

## Fonti

1. Introducing Claude Ship. Anthropic. pubblicato 2026-11-23. https://claude.com/resources/articles/introducing-claude-ship (verificato 2026-11-24; tier 3: official site)
2. Bringing Code Review to Claude Code. Anthropic. pubblicato 2026-03-09. https://claude.com/resources/articles/code-review (verificato 2026-11-24; tier 3: official site)
3. Code Review is now generally available. Anthropic. pubblicato 2026-10-15. https://claude.com/resources/articles/code-review-is-now-generally-available (verificato 2026-11-24; tier 3: official site)
4. Claude Ship - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/claude-ship (verificato 2026-11-24; tier 3: official site)
5. PR Steward - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/pr-steward (verificato 2026-11-24; tier 3: official site)
6. Claude Approvals - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/approvals (verificato 2026-11-24; tier 3: official site)
7. Set up Code Review - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/code-review-setup (verificato 2026-11-24; tier 3: official site)
8. Required reviewer rule is now generally available. GitHub. pubblicato 2026-02-17. https://github.blog/changelog/2026-02-17-required-reviewer-rule-is-now-generally-available/ (verificato 2026-11-24; tier 3: official site)
9. Automatically migrate branch protection rules to repository rulesets. GitHub. pubblicato 2026-08-11. https://github.blog/changelog/2026-08-11-automatically-migrate-branch-protection-rules-to-repository-rulesets/ (verificato 2026-11-24; tier 3: official site)
10. Pull request merge queue is now generally available!. GitHub. pubblicato 2023-07-12. https://github.blog/changelog/2023-07-12-pull-request-merge-queue-is-now-generally-available/ (verificato 2026-11-24; tier 3: official site)
11. Anthropic launches Claude Ship, letting AI agents review, fix, and approve code changes. TechCrunch. pubblicato 2026-11-23. https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/ (verificato 2026-11-24; tier 2: academic or news)
12. Claude AI can review pull requests and ship fixes on its own now. The Verge. pubblicato 2026-11-23. https://www.theverge.com/ai-artificial-intelligence/1040134/anthropic-claude-ship-ai-pull-requests (verificato 2026-11-24; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Claude Ship." Versione 6577dd5d, 2026-11-24. https://mimirwiki.com/it/wiki/claude-ship
