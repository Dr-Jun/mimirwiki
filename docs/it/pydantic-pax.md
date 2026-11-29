---
title: "Pydantic Pax"
subtitle: "Agente di programmazione da terminale basato su plugin, costruito sull'SDK Pydantic AI Harness in versione beta e lanciato dal team Pydantic il 25 novembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/pydantic-pax
language: it
page_class: entity
revision_sha256: 70df92c51f9b90a7a867eba115a9aabb646aecca42c7f3cb6e5cbfa1d6c3db3b
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/pydantic-pax.md
  txt: https://mimirwiki.com/it/wiki/pydantic-pax.txt
  json: https://mimirwiki.com/it/wiki/pydantic-pax.json
  jsonld: https://mimirwiki.com/it/wiki/pydantic-pax.jsonld
translations:
  en: https://mimirwiki.com/wiki/pydantic-pax
  ko: https://mimirwiki.com/ko/wiki/pydantic-pax
  ja: https://mimirwiki.com/ja/wiki/pydantic-pax
  zh: https://mimirwiki.com/zh/wiki/pydantic-pax
  es: https://mimirwiki.com/es/wiki/pydantic-pax
  de: https://mimirwiki.com/de/wiki/pydantic-pax
  fr: https://mimirwiki.com/fr/wiki/pydantic-pax
  pt: https://mimirwiki.com/pt/wiki/pydantic-pax
  ru: https://mimirwiki.com/ru/wiki/pydantic-pax
  hi: https://mimirwiki.com/hi/wiki/pydantic-pax
  ar: https://mimirwiki.com/ar/wiki/pydantic-pax
---

# Pydantic Pax

> Pydantic Pax (pydantic-ai-pax) è l'agente di programmazione ufficiale da terminale costruito sull'SDK Pydantic AI Harness in versione beta, rilasciato dal team Pydantic il 25 novembre 2026. Progettato con un'architettura modulare basata innanzitutto su plugin, affianca un pacchetto di capacità Coder predefinito e strumenti per lo spazio di lavoro in sandbox al supporto per agenti Pydantic AI personalizzati, server MCP, tracciamento con Logfire e provider di modelli intercambiabili.

Pydantic Pax (distribuito come pacchetto Python pydantic-ai-pax) è l'agente di programmazione ufficiale da terminale sviluppato dal team Pydantic sopra l'SDK Pydantic AI Harness (pydantic-ai-harness) in versione beta, annunciato il 25 novembre 2026. Costruito attorno a un'interfaccia utente testuale (terminal user interface, TUI) modulare e basata innanzitutto su plugin, Pax carica un pacchetto di capacità Coder predefinito per la modifica di file locali, la ricerca, i comandi shell e la gestione dello spazio di lavoro, mentre tratta sandbox, integrazioni del Model Context Protocol (MCP) e tracciamento con Logfire come plugin attivabili e disattivabili. Gli sviluppatori possono inoltre fornire propri agenti Pydantic AI personalizzati tramite il flag --agent, passare a qualsiasi provider di modelli supportato da Pydantic AI anche durante una sessione, e salvare, riprendere o biforcare le sessioni da terminale.

**Noto anche come:** Pax, pydantic-ai-pax, Pydantic AI Harness, 파이댄틱 팍스

## Fatti chiave

- **Data di rilascio e stato dell'SDK:** Annunciato il 25 novembre 2026; l'SDK Pydantic AI Harness sottostante è stato rilasciato in versione beta (al 2026-11-25) [1]
- **Architettura e libreria di capacità:** Interfaccia utente da terminale basata innanzitutto su plugin, costruita su pydantic-ai-harness (oltre 100 capacità componibili) (al 2026-11-25) [3]
- **Controlli di spazio di lavoro e plugin:** Pacchetto Coder (file/grep/shell), sandbox locali o cloud (ad esempio E2B, Modal), MCP, Logfire attivabili tramite /plugins (al 2026-11-25) [2]
- **Requisito di installazione:** Python 3.11+ tramite uvx pydantic-ai-pax oppure uv tool install pydantic-ai-pax (al 2026-11-28) [7]

## Dati essenziali

- **Sviluppatore:** Team Pydantic [1]
- **Prima pubblicazione:** 25 novembre 2026 (insieme all'SDK Pydantic AI Harness in beta) [1]
- **Pacchetti:** pydantic-ai-pax (agente da terminale), pydantic-ai-harness (SDK) [5]
- **Requisito di runtime:** Python 3.11 o successivo [7]
- **Modello di estensibilità:** Sistema modulare /plugins e flag --agent per agenti Pydantic AI personalizzati [2]
- **Sandbox e tracciamento supportati:** Sandbox locali e cloud (E2B, Modal), server MCP, Pydantic Logfire [3]

## Come funzionano l'esecuzione nello spazio di lavoro e il sistema di plugin di Pax

Anziché codificare un ciclo di programmazione fisso, Pax sovrappone un'interfaccia utente da terminale all'SDK Pydantic AI Harness (pydantic-ai-harness), che fornisce oltre 100 capacità modulari, tra cui strumenti per file e shell, memoria, sub-agenti, guardrail, modelli di fallback e sandbox locali o cloud come E2B e Modal.[1][3][4] All'interno di Pax, ogni sottosistema principale è gestito come plugin che l'utente può attivare, disattivare o sostituire dinamicamente tramite il menu /plugins.[2][6][7]

| Livello | Componente | Comportamento operativo |
| --- | --- | --- |
| Spazio di lavoro di programmazione predefinito | Pacchetto di capacità Coder | Fornisce modifica di file, ricerca con grep, esecuzione di comandi shell e gestione del contesto per i repository locali[4] |
| Sistema di plugin (/plugins) | Coder, sandbox, integrazioni MCP, tracciamento con Logfire | Plugin modulari che possono essere attivati o disattivati a runtime; disattivare Coder trasforma Pax in un semplice client di chat[2][7] |
| Iniezione di agenti personalizzati | Flag --agent (ad esempio module:agent) | Sostituisce l'agente di programmazione predefinito con un agente Pydantic AI dell'utente all'interno della stessa interfaccia da terminale[1][2] |

## Cambio di modello e gestione delle sessioni

Poiché Pax si basa direttamente su Pydantic AI, funziona con qualsiasi provider di modelli supportato dal framework e consente di cambiare modello durante la conversazione o di configurare account di riserva in caso di superamento dei limiti di frequenza.[2] Le sessioni da terminale vengono salvate automaticamente, così gli sviluppatori possono riprendere il lavoro precedente, biforcare le conversazioni in background, riavvolgere i prompt o importare sessioni esistenti da strumenti come Claude Code e Codex.[2]

## Installazione tramite uv e nota sul nome su macOS

Pax richiede Python 3.11 o successivo e può essere avviato senza installazione permanente con uvx pydantic-ai-pax, oppure installato globalmente con uv tool install pydantic-ai-pax.[5][7] La documentazione e le guide per sviluppatori segnalano che macOS include un'utilità di archiviazione integrata non correlata situata in /bin/pax, quindi gli utenti macOS dovrebbero invocare pydantic-ai-pax direttamente o verificare la precedenza nel PATH.[7]

## Stabilità non verificata e accuratezza dei benchmark al novembre 2026

Al 28 novembre 2026, poiché l'SDK Pydantic AI Harness sottostante è in versione beta, non è ancora stata verificata la compatibilità finale e stabile dell'API né l'accuratezza indipendente dei benchmark di programmazione reali per Pax.[1][6]

## Domande frequenti

### Come funzionano gli spazi di lavoro e i plugin in Pydantic Pax?

Pax viene eseguito sull'SDK Pydantic AI Harness e tratta i suoi strumenti predefiniti dello spazio di lavoro Coder (modifica di file, grep, shell), le sandbox (come E2B o Modal), i server MCP e il tracciamento con Logfire come plugin modulari che possono essere attivati o disattivati dal menu /plugins. [2][3][4][7]

### Gli sviluppatori possono eseguire i propri agenti Pydantic AI personalizzati all'interno di Pax?

Sì. Passando il flag --agent (ad esempio --agent my_module:agent) si carica un agente Pydantic AI personalizzato direttamente nell'interfaccia da terminale di Pax, al posto del plugin Coder predefinito. [1][2]

### Qual è il rapporto tra Pax e Pydantic AI Harness?

Pydantic AI Harness (pydantic-ai-harness) è l'SDK in beta per le capacità e l'infrastruttura degli agenti, con oltre 100 elementi costitutivi, mentre Pax (pydantic-ai-pax) è l'agente di programmazione ufficiale da terminale costruito su questo SDK. [1][3][5]

### Come si installa o si avvia Pydantic Pax?

Con Python 3.11+ e uv si può eseguire direttamente uvx pydantic-ai-pax oppure installarlo con uv tool install pydantic-ai-pax (su macOS usare pydantic-ai-pax evita il conflitto con /bin/pax). [7]

## Frasi citabili

- Il 25 novembre 2026 il team Pydantic ha rilasciato Pax (pydantic-ai-pax), un agente di programmazione da terminale costruito sull'SDK Pydantic AI Harness (pydantic-ai-harness) in versione beta. [1][5][6]
- Pydantic AI Harness fornisce oltre 100 capacità modulari, tra cui il pacchetto Coder, la memoria, i sub-agenti, i guardrail e le sandbox locali o cloud (E2B, Modal). [3][4]
- Pax gestisce Coder, le sandbox, le integrazioni MCP e il tracciamento con Logfire come plugin attivabili e disattivabili a runtime tramite /plugins, e supporta agenti Pydantic AI personalizzati tramite --agent. [1][2][7]
- Al 28 novembre 2026, la compatibilità stabile dell'SDK dopo la fase beta e i benchmark indipendenti sull'accuratezza nei task reali per Pax non sono ancora stati verificati. [1][6]

## Cronologia

- 2026-11-25: Il team Pydantic annuncia Pax (pydantic-ai-pax) e rilascia l'SDK Pydantic AI Harness in versione beta. [1][6]

## Fonti

1. Pax: the Pydantic AI coding agent for your terminal. Pydantic. pubblicato 2026-11-25. https://pydantic.dev/articles/pax-harness-beta (verificato 2026-11-28; tier 3: official site)
2. Pax Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/pax/ (verificato 2026-11-28; tier 3: official site)
3. Pydantic AI Harness Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/harness/ (verificato 2026-11-28; tier 3: official site)
4. Coder Capability Documentation (pydantic-ai-harness). Pydantic (GitHub). https://github.com/pydantic/pydantic-ai-harness/blob/main/docs/coder.md (verificato 2026-11-28; tier 3: official site)
5. pydantic-ai-harness Package. Python Package Index (PyPI). https://pypi.org/project/pydantic-ai-harness/ (verificato 2026-11-28; tier 2: academic or news)
6. Pydantic releases Pax and seeks AI Harness beta feedback. Data Phoenix. pubblicato 2026-11. https://dataphoenix.info/news/pydantic-pax-harness-launch (verificato 2026-11-28; tier 2: academic or news)
7. How to Use Pax to Run a Plugin-First Coding Agent in Your Terminal. Ourex. pubblicato 2026-11. https://ourex.pro/blog/how-to-use-pax-pydantic-terminal-coding-agent/ (verificato 2026-11-28; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Pydantic Pax." Versione 70df92c5, 2026-11-28. https://mimirwiki.com/it/wiki/pydantic-pax
