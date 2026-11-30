---
title: "DeepSeek Harness"
subtitle: "Ambiente di esecuzione open source per agenti di IA, sviluppato da DeepSeek AI con un'architettura a plugin e connettori sperimentali per la messaggistica"
canonical_url: https://mimirwiki.com/it/wiki/deepseek-harness
language: it
page_class: entity
revision_sha256: ad15c70968e18b7c98b8e95da4d2617f70d0a0cb1f494d00bf204e7cd3ae41f5
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/deepseek-harness.md
  txt: https://mimirwiki.com/it/wiki/deepseek-harness.txt
  json: https://mimirwiki.com/it/wiki/deepseek-harness.json
  jsonld: https://mimirwiki.com/it/wiki/deepseek-harness.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-harness
  ko: https://mimirwiki.com/ko/wiki/deepseek-harness
  ja: https://mimirwiki.com/ja/wiki/deepseek-harness
  zh: https://mimirwiki.com/zh/wiki/deepseek-harness
  es: https://mimirwiki.com/es/wiki/deepseek-harness
  de: https://mimirwiki.com/de/wiki/deepseek-harness
  fr: https://mimirwiki.com/fr/wiki/deepseek-harness
  pt: https://mimirwiki.com/pt/wiki/deepseek-harness
  ru: https://mimirwiki.com/ru/wiki/deepseek-harness
  hi: https://mimirwiki.com/hi/wiki/deepseek-harness
  ar: https://mimirwiki.com/ar/wiki/deepseek-harness
---

# DeepSeek Harness

> DeepSeek Harness (dsh) è un ambiente di esecuzione open source per agenti di IA, sviluppato da DeepSeek AI e basato sui plugin di Cordis. È disponibile in anteprima per sviluppatori. La versione preliminare dsh-v0.2.3-alpha.3 del 28 novembre 2026 ha introdotto i pacchetti sperimentali di messaggistica istantanea @deepseek-ai/dsh-im e @deepseek-ai/dsh-im-bundle per Feishu/Lark e QQ, la gestione dei connettori MCP e plugin vocali.

DeepSeek Harness (`dsh`) è un ambiente e framework di esecuzione open source per agenti di IA sviluppato da DeepSeek AI. Si basa su Cordis e su un'architettura in cui ogni componente è un plugin. Distribuito in anteprima per sviluppatori tramite npm (`npx @deepseek-ai/dsh web`) e GitHub, separa il modello linguistico sottostante dall'ambiente che ospita le sessioni degli agenti, dai connettori per gli strumenti e dalle interfacce utente. La versione preliminare `dsh-v0.2.3-alpha.3`, pubblicata il 28 novembre 2026 (UTC), ha aggiunto plugin sperimentali per la messaggistica istantanea (IM), l'input vocale e la sintesi vocale, l'anteprima nativa dei file Office e una scheda Connettori per i server Model Context Protocol (MCP).

**Noto anche come:** dsh, @deepseek-ai/dsh

## Fatti chiave

- **Sviluppatore:** DeepSeek AI [1]
- **Architettura:** Ambiente di esecuzione basato su Cordis in cui ogni componente è un plugin [1]
- **Ultima versione preliminare:** dsh-v0.2.3-alpha.3 (pubblicata il 28 novembre 2026, UTC) (al 2026-11-30) [2]
- **Fase di sviluppo:** Anteprima per sviluppatori (sono previste modifiche che interrompono la compatibilità) (al 2026-11-30) [1]
- **Interfaccia web locale predefinita:** http://127.0.0.1:3080 tramite npx @deepseek-ai/dsh web (al 2026-11-30) [1]

## Dati essenziali

- **Nome del progetto:** DeepSeek Harness (dsh) [1]
- **Sviluppatore:** DeepSeek AI [1]
- **Framework per i plugin:** Cordis [1]
- **Requisiti di esecuzione:** Node.js (npm / pnpm) [1]
- **Tag della versione preliminare:** dsh-v0.2.3-alpha.3 (2026-11-28 UTC) [2]
- **Pacchetti sperimentali di messaggistica istantanea:** @deepseek-ai/dsh-im, @deepseek-ai/dsh-im-bundle [3]
- **Adattatori di messaggistica istantanea documentati:** Feishu/Lark (configurazione attiva), QQ (incluso, disattivato per impostazione predefinita) [4]

## Architettura di DeepSeek Harness e separazione dai modelli

DeepSeek Harness (`dsh`) è un ambiente di esecuzione open source per agenti, sviluppato da DeepSeek AI con un'architettura basata su Cordis in cui ogni componente è un plugin.[1][6] In uno stack di IA, DeepSeek Harness costituisce il livello di esecuzione, separato dal modello di base. Ospita le sessioni degli agenti, gestisce gli alberi dei file degli spazi di lavoro e i worktree Git, collega strumenti esterni e server Model Context Protocol (MCP) e visualizza le interfacce delle sessioni, come l'interfaccia web locale e le viste desktop.[1][2]

Il repository indica esplicitamente che DeepSeek Harness è in anteprima per sviluppatori, evolve rapidamente e introduce modifiche che interrompono la compatibilità.[1] Chi dispone di Node.js può avviare l'interfaccia web locale all'indirizzo `http://127.0.0.1:3080` con `npx @deepseek-ai/dsh web` (usando `--no-open` per impedire l'apertura automatica del browser) oppure compilare il progetto dal codice sorgente eseguendo `pnpm install`, `pnpm run build` e `pnpm dsh web`.[1]

## Funzionalità della versione v0.2.3-alpha.3 di DeepSeek Harness

Pubblicata il 28 novembre 2026 (UTC), la versione preliminare `dsh-v0.2.3-alpha.3` (commit `841f76d`) ha introdotto diversi plugin e aggiornamenti ai flussi di lavoro.[2][5] Tra le principali novità documentate nelle note di rilascio figurano l'input vocale con trascrizione tramite il servizio cloud di DeepSeek, un plugin sperimentale che usa la sintesi vocale di DeepSeek per leggere le risposte complete dell'assistente, un plugin sperimentale per l'anteprima nativa dei file Office nell'interfaccia desktop e un plugin sperimentale di messaggistica istantanea (IM) per avviare attività degli agenti e ricevere risposte nelle chat di gruppo e individuali.[2]

La stessa versione ha aggiunto alla pagina di gestione dei plugin una scheda Connettori per installare connettori ufficiali e configurare o testare server MCP personalizzati. Ha inoltre ampliato le opzioni di input per i sottoagenti, consentendo di cambiare modello e allegare immagini, ha abilitato lo staging e la creazione di commit nei worktree Git collegati e ha introdotto un sistema di revisione unificato per le pull request di GitHub e le merge request di GitLab.[2]

## Pacchetti e adattatori sperimentali di messaggistica istantanea di DeepSeek Harness

Al tag `dsh-v0.2.3-alpha.3`, DeepSeek Harness suddivide i componenti sperimentali di messaggistica in due pacchetti documentati: `@deepseek-ai/dsh-im` e `@deepseek-ai/dsh-im-bundle`.[3][4] `@deepseek-ai/dsh-im` è un host di messaggistica istantanea indipendente dalla piattaforma. Ammette le chat in base a regole, memorizza i messaggi ammessi con numeri di sequenza distinti per ogni chat, instrada i messaggi alle sessioni degli agenti che ospita attraverso la catena di gestione `im/message`, gestisce in modo persistente le consegne alla casella in arrivo e le ricevute di pubblicazione dei messaggi in uscita, ed espone gli strumenti `im_*`.[3]

`@deepseek-ai/dsh-im-bundle` riunisce questo host, il nucleo di messaggistica istantanea Satori, gli adattatori per Feishu/Lark e QQ e i comandi di chat con barra obliqua per collegare le chat ammesse a una sessione persistente condivisa dell'agente.[4] La documentazione specifica che il pacchetto va installato esplicitamente perché non è incluso per impostazione predefinita. Richiede un'applicazione Feishu e uno spazio di archiviazione locale persistente. Una modifica al profilo consente di configurare gli elenchi dei mittenti autorizzati e i permessi di scrittura. L'adattatore QQ è incluso e disattivato per impostazione predefinita.[4]

## Ambito e dettagli non confermati su DeepSeek Harness

Le funzionalità di DeepSeek Harness descritte in questa voce si basano sul repository pubblico su GitHub, sulle note di rilascio di `dsh-v0.2.3-alpha.3`, sui file README dei pacchetti sperimentali e sulla pagina ufficiale di DeepSeek dedicata a Harness, verificata il 30 novembre 2026.[1][2][3][4][5][6] Restano da confermare le tempistiche di stabilizzazione in vista della disponibilità generale, la manutenzione a lungo termine degli adattatori dei canali oltre l'ambito sperimentale documentato e i risultati di verifiche indipendenti sull'affidabilità in ambienti di produzione per periodi prolungati.[1][4]

## Domande frequenti

### Qual è la differenza tra il modello di IA, DeepSeek Harness e i plugin sperimentali di messaggistica istantanea?

Il modello di IA elabora ragionamenti e genera testo. DeepSeek Harness è l'ambiente di esecuzione basato su Cordis che gestisce le sessioni degli agenti, gli spazi di lavoro e gli strumenti MCP. I pacchetti sperimentali di messaggistica istantanea (@deepseek-ai/dsh-im e @deepseek-ai/dsh-im-bundle) collegano i canali di chat ammessi alle sessioni ospitate dall'ambiente. [1][2][3][4]

### Come si esegue DeepSeek Harness in locale?

Con Node.js installato, si può eseguire npx @deepseek-ai/dsh web per avviare l'interfaccia web locale all'indirizzo http://127.0.0.1:3080. In alternativa, si può clonare il repository GitHub ed eseguire pnpm install, pnpm run build e pnpm dsh web. [1]

### Quali piattaforme di messaggistica sono documentate in @deepseek-ai/dsh-im-bundle?

Al tag dsh-v0.2.3-alpha.3, @deepseek-ai/dsh-im-bundle include il nucleo di messaggistica istantanea Satori con adattatori per Feishu/Lark e QQ. Feishu richiede un'applicazione Feishu e uno spazio di archiviazione locale persistente. L'adattatore QQ è incluso e disattivato per impostazione predefinita. [4]

### DeepSeek Harness è considerato stabile per l'uso in produzione?

No. Il repository indica che DeepSeek Harness è in anteprima per sviluppatori ed evolve rapidamente con modifiche che interrompono la compatibilità. Il pacchetto di messaggistica istantanea è sperimentale e richiede un'installazione esplicita. [1][4]

## Frasi citabili

- DeepSeek Harness (dsh) è un ambiente di esecuzione open source per agenti di IA, sviluppato da DeepSeek AI con un'architettura a plugin basata su Cordis. [1]
- Il comando npx @deepseek-ai/dsh web avvia l'interfaccia web di DeepSeek Harness all'indirizzo predefinito http://127.0.0.1:3080. [1]
- La versione preliminare dsh-v0.2.3-alpha.3 (28 novembre 2026, UTC) ha aggiunto la messaggistica istantanea sperimentale, l'input vocale, la sintesi vocale, l'anteprima dei file Office nell'interfaccia desktop e una scheda Connettori per i server MCP. [2]
- @deepseek-ai/dsh-im funge da host di messaggistica istantanea indipendente dalla piattaforma e gestisce l'ammissione delle chat in base a regole, la memorizzazione delle sequenze per chat, le ricevute persistenti e le sessioni degli agenti che ospita. [3]
- @deepseek-ai/dsh-im-bundle è un pacchetto sperimentale a installazione facoltativa che riunisce il nucleo di messaggistica istantanea Satori, l'adattatore Feishu/Lark e l'adattatore QQ, disattivato per impostazione predefinita. [4]

## Cronologia

- 2026-11-28: DeepSeek AI pubblica la versione preliminare dsh-v0.2.3-alpha.3, che aggiunge plugin sperimentali di messaggistica istantanea, una scheda Connettori per i server MCP, funzionalità vocali e l'anteprima dei file Office. [2][5]

## Fonti

1. GitHub - deepseek-ai/deepseek-harness: DeepSeek Harness: Everything is a Plugin.. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness (verificato 2026-11-30; tier 3: official site)
2. Release v0.2.3-alpha.3 - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). pubblicato 2026-11-28. https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.3 (verificato 2026-11-30; tier 3: official site)
3. @deepseek-ai/dsh-im Package Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im/README.md (verificato 2026-11-30; tier 3: official site)
4. @deepseek-ai/dsh-im-bundle Package Bundle Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im-bundle/README.md (verificato 2026-11-30; tier 3: official site)
5. Releases - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness/releases (verificato 2026-11-30; tier 3: official site)
6. DeepSeek Harness. DeepSeek AI. https://www.deepseek.com/en/harness/ (verificato 2026-11-30; tier 3: official site)

## Cita questa pagina

Mimirwiki. "DeepSeek Harness." Versione ad15c709, 2026-11-30. https://mimirwiki.com/it/wiki/deepseek-harness
