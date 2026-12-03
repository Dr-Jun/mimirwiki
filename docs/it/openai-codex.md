---
title: "OpenAI Codex"
subtitle: "Suite di agenti di IA di OpenAI per l’ingegneria del software in ambienti locali e nel cloud"
canonical_url: https://mimirwiki.com/it/wiki/openai-codex
language: it
page_class: entity
revision_sha256: 99f3562954f5d1103c864b774932879e61df7fd7e978f4b26ac604dce7d51daf
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/openai-codex.md
  txt: https://mimirwiki.com/it/wiki/openai-codex.txt
  json: https://mimirwiki.com/it/wiki/openai-codex.json
  jsonld: https://mimirwiki.com/it/wiki/openai-codex.jsonld
translations:
  en: https://mimirwiki.com/wiki/openai-codex
  ko: https://mimirwiki.com/ko/wiki/openai-codex
  ja: https://mimirwiki.com/ja/wiki/openai-codex
  zh: https://mimirwiki.com/zh/wiki/openai-codex
  es: https://mimirwiki.com/es/wiki/openai-codex
  de: https://mimirwiki.com/de/wiki/openai-codex
  fr: https://mimirwiki.com/fr/wiki/openai-codex
  pt: https://mimirwiki.com/pt/wiki/openai-codex
  ru: https://mimirwiki.com/ru/wiki/openai-codex
  hi: https://mimirwiki.com/hi/wiki/openai-codex
  ar: https://mimirwiki.com/ar/wiki/openai-codex
---

# OpenAI Codex

> OpenAI Codex è la suite di agenti di OpenAI per l’ingegneria del software, disponibile tramite Codex CLI, l’app desktop di ChatGPT, gli IDE e gli spazi di lavoro remoti di Codex Cloud. Lanciata a maggio 2025 e generalmente disponibile da ottobre 2025, consente di delegare attività di programmazione, debugging e gestione delle pull request ad ambienti isolati. Nel cloud, il browser e il pannello desktop permettono di testare applicazioni in esecuzione senza configurare Playwright in locale.

OpenAI Codex è una suite di agenti di IA per l’ingegneria del software sviluppata da OpenAI. Consente di leggere e modificare basi di codice, eseguire test e comandi da terminale e proporre pull request da editor locali, dal terminale e da ambienti di lavoro remoti nel cloud. Presentata il 16 maggio 2025 come anteprima di ricerca nel cloud basata su codex-1, la suite è diventata generalmente disponibile il 6 ottobre 2025 con l’integrazione di Slack, il Codex SDK e strumenti di amministrazione degli spazi di lavoro. La modalità di esecuzione remota, Codex Cloud, esegue ogni attività in uno spazio di lavoro isolato nel cloud, con ambienti pubblicati riutilizzabili, checkout dei repository e funzionalità integrate Browser Use e Computer Use per testare applicazioni web e desktop in esecuzione. A dicembre 2026, OpenAI Codex supporta GPT-6.2 Astra e GPT-6.2 Sol, oltre a modelli delle serie GPT-6.1 e GPT-6, a seconda del piano e delle impostazioni dello spazio di lavoro.

**Noto anche come:** Codex, Codex Cloud, Codex CLI

## Fatti chiave

- **Lancio dell’anteprima di ricerca:** 2025-05-16 [1]
- **Disponibilità generale:** 2025-10-06 [2]
- **Modelli di punta attuali:** GPT-6.2 Astra e GPT-6.2 Sol (CLI 0.166.0 o successiva) (al 2026-12-03) [7]
- **Finestra di contesto di GPT-6.1 Sol:** 500.000 token per impostazione predefinita (al 2026-12-03) [7]
- **Test delle applicazioni nel cloud:** Browser Use integrato, pannello Desktop e anteprima HTTP privata (al 2026-12-03) [5]

## Dati essenziali

- **Sviluppatore:** OpenAI [1]
- **Categoria:** Agente di IA per l’ingegneria del software [1]
- **Interfacce e integrazioni:** Codex CLI, app desktop di ChatGPT, Codex Cloud (web, desktop e dispositivi mobili), Slack, SDK (al 2026-12-03) [2]
- **Servizi di hosting dei repository:** GitHub e GitLab, oltre a un ambiente predefinito senza repository (al 2026-12-03) [3]
- **Modelli supportati:** GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Sol/Terra, GPT-6 Sol/Luna (al 2026-12-03) [7]
- **Comando di installazione della CLI:** npm i -g @openai/codex [2]
- **Controlli per Enterprise:** Sezione Agent Security della console di amministrazione e file requirements.toml (al 2026-12-03) [5]

## Lancio di OpenAI Codex e disponibilità generale

[OpenAI](https://mimirwiki.com/it/wiki/openai) ha presentato OpenAI Codex il 16 maggio 2025 come anteprima di ricerca di un agente per l’ingegneria del software, eseguito nel cloud e accessibile da [ChatGPT](https://mimirwiki.com/it/wiki/chatgpt).[1] L’anteprima iniziale utilizzava `codex-1`, una versione di OpenAI o3 addestrata con apprendimento per rinforzo e ottimizzata per attività di programmazione. Inizialmente riservata agli utenti di ChatGPT Pro, Business ed Enterprise, il 3 giugno 2025 è stata estesa agli utenti di ChatGPT Plus, con la possibilità di abilitare l’accesso a Internet durante l’esecuzione delle attività.[1]

Il 6 ottobre 2025 OpenAI ha annunciato la disponibilità generale di OpenAI Codex negli editor, nel terminale (`@openai/codex`) e nel cloud, con accesso tramite l’account ChatGPT dell’utente.[2] La versione includeva un’integrazione con Slack per delegare attività di programmazione dai canali o dalle discussioni, il Codex SDK per integrare l’agente a riga di comando in flussi di lavoro personalizzati e strumenti di amministrazione degli spazi di lavoro, tra cui controlli degli ambienti, funzioni di monitoraggio e dashboard di analisi.[2]

## Confronto tra i flussi di lavoro locali di OpenAI Codex e Codex Cloud

OpenAI Codex distingue tra i flussi di sviluppo locali, che utilizzano per esempio Codex CLI o l’app desktop di ChatGPT sul computer dell’utente, e **Codex Cloud**, che esegue le attività di programmazione in spazi di lavoro remoti e isolati nel cloud.[3][7] In Codex Cloud, ogni attività viene eseguita in uno spazio di lavoro dedicato e prosegue anche quando il computer dell’utente è in sospensione. Gli sviluppatori possono avviare o rivedere il lavoro dalle app web, desktop o mobili.[3]

Codex Cloud può operare senza repository in un ambiente predefinito oppure eseguire il checkout di repository GitHub o GitLab collegati in ambienti pubblicati riutilizzabili, che conservano dipendenze, strumenti, variabili d’ambiente e segreti di rete per i servizi HTTPS autorizzati.[3][4] Dopo aver apportato le modifiche ed eseguito test, linter o strumenti di verifica dei tipi, Codex mostra registri del terminale e differenze tra le versioni dei file che l’utente può verificare prima di chiedere una revisione, eseguire il commit delle modifiche o aprire una pull request.[1][3]

| Aspetto | Codex in locale (CLI e app desktop) | Codex Cloud (spazio di lavoro remoto) |
| --- | --- | --- |
| Sede di esecuzione | Computer locale dell’utente | Spazio di lavoro remoto isolato nel cloud per ogni attività |
| Continuità di esecuzione | Il computer locale deve rimanere attivo | L’esecuzione prosegue mentre il computer locale è in sospensione |
| Riutilizzo della configurazione | Usa il file system locale e gli strumenti installati | Ambienti pubblicati riutilizzabili con stato e segreti di rete salvati |
| Verifica delle applicazioni | Browser locale e strumenti per sviluppatori | Browser Use nel cloud, pannello Desktop di Computer Use e anteprima HTTP privata |

## Browser, pannello Desktop e test delle applicazioni in OpenAI Codex Cloud

OpenAI Codex Cloud integra le funzionalità **Browser Use** e **Computer Use**. L’agente può avviare un’applicazione web sul computer nel cloud, aprire un indirizzo come `http://localhost:3000`, interagire con i controlli della pagina e verificare che lo stato dell’interfaccia si mantenga dopo il ricaricamento, senza dover installare Playwright.[5] Il 1º dicembre 2026, OpenAI ha presentato questi strumenti di verifica tramite browser e desktop nel cloud in un annuncio ufficiale della Developer Community.[6]

Quando un’attività apre il pannello laterale **Desktop**, gli sviluppatori possono osservare Codex mentre interagisce con il browser nel cloud o con le applicazioni desktop, selezionare **Take over** per assumere il controllo manuale di mouse e tastiera e selezionare **Return control** per far riprendere l’esecuzione all’agente.[5] Gli utenti possono anche esaminare un’applicazione in esecuzione direttamente nel proprio browser tramite un’anteprima HTTP privata o eseguire test ripetibili con Playwright, se necessario.[5] Negli spazi di lavoro Enterprise, Browser Use e Computer Use in Codex Cloud ereditano i requisiti di Global Agent Security. Gli amministratori possono personalizzarli tramite `requirements.toml` in **Admin Console** > **Agent Security** > **Codex Cloud**.[5]

## Modelli di OpenAI Codex, integrazione con ChatGPT Work e ambito d’uso

OpenAI Codex condivide con ChatGPT Work le modalità di utilizzo ed è dedicato allo sviluppo software e ai flussi di lavoro tecnici.[7] Secondo la documentazione del Centro assistenza di OpenAI al 3 dicembre 2026, nel selettore dei modelli di Codex gli utenti possono scegliere [GPT-6.2](https://mimirwiki.com/it/wiki/gpt-6-2) Astra, per attività di programmazione complesse che coinvolgono più servizi, o GPT-6.2 Sol, per operare con testo, immagini e strumenti. L’uso di GPT-6.2 Astra o GPT-6.2 Sol in Codex CLI richiede la versione `0.166.0` o successiva della CLI.[7]

A seconda del piano, della licenza assegnata all’utente e delle impostazioni dello spazio di lavoro, Codex rende disponibili anche GPT-6.1 Sol, con una finestra di contesto predefinita di 500.000 token e senza sovrapprezzo per i contesti estesi entro i limiti inclusi nell’abbonamento, GPT-6.1 Terra, GPT-6 Sol e GPT-6 Luna.[7] Nell’app desktop di ChatGPT, ChatGPT Voice offre anche un’interfaccia vocale in tempo reale per Codex, mentre [ChatGPT Dots](https://mimirwiki.com/it/wiki/chatgpt-dots) può delegare attività di programmazione nelle conversazioni di Codex.[7] Al 3 dicembre 2026, restano da confermare le tempistiche di distribuzione dei singoli aggiornamenti a livello di account e l’accuratezza rilevata dai benchmark di Codex Cloud su applicazioni web di terze parti di vario tipo.[5][7]

## Domande frequenti

### Qual è la differenza tra Codex Cloud e OpenAI Codex in locale?

Codex in locale viene eseguito sul computer dello sviluppatore tramite Codex CLI o l’app desktop. Codex Cloud esegue ogni attività in uno spazio di lavoro remoto e isolato nel cloud, che rimane attivo anche quando il computer locale è in sospensione e supporta ambienti pubblicati riutilizzabili. [3][7]

### Codex Cloud può testare nel browser un’applicazione web in esecuzione?

Sì. Codex Cloud integra Browser Use e Computer Use nel computer cloud assegnato all’attività. Codex può avviare un server locale, per esempio all’indirizzo localhost:3000, interagire con la pagina e mostrare il pannello Desktop, da cui gli utenti possono assumere il controllo o aprire un’anteprima HTTP privata. [5][6]

### Quali modelli sono disponibili in OpenAI Codex a dicembre 2026?

A seconda del piano di abbonamento e delle impostazioni dello spazio di lavoro, OpenAI Codex supporta GPT-6.2 Astra e GPT-6.2 Sol, che richiedono Codex CLI 0.166.0 o successiva, oltre a GPT-6.1 Sol, con una finestra di contesto predefinita di 500.000 token, GPT-6.1 Terra, GPT-6 Sol e GPT-6 Luna. [7]

### Come gestiscono gli amministratori Enterprise gli strumenti per browser e desktop di Codex Cloud?

Negli spazi di lavoro Enterprise, Browser Use e Computer Use ereditano le impostazioni di Global Agent Security e possono essere configurati tramite requirements.toml in Admin Console > Agent Security > Codex Cloud. [5]

## Frasi citabili

- OpenAI ha lanciato Codex il 16 maggio 2025 come anteprima di ricerca di un agente per l’ingegneria del software nel cloud e ne ha annunciato la disponibilità generale il 6 ottobre 2025. [1][2]
- Codex Cloud esegue ogni attività di programmazione in uno spazio di lavoro remoto e isolato che supporta repository GitHub e GitLab, ambienti pubblicati riutilizzabili e segreti di rete. [3][4]
- Codex Cloud offre Browser Use e Computer Use nel cloud, con un pannello Desktop che consente di assumere e restituire il controllo manualmente tramite le opzioni Take over e Return control, senza dover installare Playwright. [5]
- A dicembre 2026, OpenAI Codex supporta GPT-6.2 Astra e GPT-6.2 Sol, che richiedono Codex CLI 0.166.0 o successiva, e GPT-6.1 Sol, con una finestra di contesto predefinita di 500.000 token. [7]
- Negli spazi di lavoro Enterprise, Browser Use e Computer Use di Codex Cloud sono gestiti tramite Global Agent Security e il file requirements.toml nella console di amministrazione. [5]

## Cronologia

- 2025-05-16: OpenAI lancia un’anteprima di ricerca di Codex basata su codex-1 per gli utenti di ChatGPT Pro, Business ed Enterprise. [1]
- 2025-06-03: OpenAI estende Codex agli utenti di ChatGPT Plus e aggiunge la possibilità di accedere a Internet durante l’esecuzione delle attività nel cloud. [1]
- 2025-10-06: OpenAI annuncia la disponibilità generale di Codex insieme all’integrazione con Slack, al Codex SDK e agli strumenti di analisi per gli amministratori degli spazi di lavoro. [2]
- 2026-12-01: OpenAI presenta le funzionalità integrate di Codex Cloud per i test tramite browser e desktop nel cloud in un annuncio ufficiale alla community. [5][6]

## Fonti

1. Introducing Codex | OpenAI. OpenAI. pubblicato 2025-05-16. https://openai.com/index/introducing-codex/ (verificato 2026-12-03; tier 3: official site)
2. Codex is now generally available | OpenAI. OpenAI. pubblicato 2025-10-06. https://openai.com/index/codex-now-generally-available/ (verificato 2026-12-03; tier 3: official site)
3. Codex Cloud - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/cloud.md (verificato 2026-12-03; tier 3: official site)
4. Cloud environments - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/environments/cloud-environments.md (verificato 2026-12-03; tier 3: official site)
5. Browser - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/browser.md (verificato 2026-12-03; tier 3: official site)
6. ICYMI: Codex Cloud gets a browser and desktop - OpenAI Developer Community. OpenAI. pubblicato 2026-12-01. https://community.openai.com/t/icymi-codex-cloud-gets-a-browser-and-desktop/1423525 (verificato 2026-12-03; tier 3: official site)
7. ChatGPT Work and Codex | OpenAI Help Center. OpenAI. https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex (verificato 2026-12-03; tier 3: official site)

## Cita questa pagina

Mimirwiki. "OpenAI Codex." Versione 99f35629, 2026-12-03. https://mimirwiki.com/it/wiki/openai-codex
