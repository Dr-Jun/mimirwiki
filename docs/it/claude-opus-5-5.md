---
title: "Claude Opus 5.5"
subtitle: "Modello della famiglia Claude 5.5 di Anthropic, rilasciato il 22 settembre 2026, con finestra di contesto da 1 milione di token, output massimo di 128K e ID modello API claude-opus-5-5"
canonical_url: https://mimirwiki.com/it/wiki/claude-opus-5-5
language: it
page_class: entity
revision_sha256: e72e032b1567aac1b488613eef22df21239a9acec968afddc77f66ae55cfb4e7
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/claude-opus-5-5.md
  txt: https://mimirwiki.com/it/wiki/claude-opus-5-5.txt
  json: https://mimirwiki.com/it/wiki/claude-opus-5-5.json
  jsonld: https://mimirwiki.com/it/wiki/claude-opus-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-opus-5-5
  ko: https://mimirwiki.com/ko/wiki/claude-opus-5-5
  ja: https://mimirwiki.com/ja/wiki/claude-opus-5-5
  zh: https://mimirwiki.com/zh/wiki/claude-opus-5-5
  es: https://mimirwiki.com/es/wiki/claude-opus-5-5
  de: https://mimirwiki.com/de/wiki/claude-opus-5-5
  fr: https://mimirwiki.com/fr/wiki/claude-opus-5-5
  pt: https://mimirwiki.com/pt/wiki/claude-opus-5-5
  ru: https://mimirwiki.com/ru/wiki/claude-opus-5-5
  hi: https://mimirwiki.com/hi/wiki/claude-opus-5-5
  ar: https://mimirwiki.com/ar/wiki/claude-opus-5-5
---

# Claude Opus 5.5

> Claude Opus 5.5 (ID API: claude-opus-5-5) è un modello della famiglia Claude 5.5 rilasciato da Anthropic il 22 settembre 2026, che supporta input testuali e di immagini, output testuali, una finestra di contesto da 1 milione di token e fino a 128.000 token di output. Nel novembre 2026, uno studio preliminare sulla programmazione, relativo ad attività di debugging di nanoGPT, ha osservato un aumento del 19% dei turni del modello con una formulazione alternativa del compito, un dato distinto dai limiti di frequenza delle API.

Claude Opus 5.5 (ID modello API di Claude: claude-opus-5-5) è un modello linguistico di frontiera della famiglia Claude 5.5 di Anthropic, ufficialmente rilasciato il 22 settembre 2026. Secondo la documentazione ufficiale dei modelli di Anthropic, Claude Opus 5.5 accetta input testuali e di immagini, produce output testuali, supporta una finestra di contesto da 1 milione di token e consente fino a 128.000 token di output per risposta. Alla fine di novembre 2026, il modello ha suscitato nuova discussione tecnica in seguito a un esperimento preliminare di programmazione del ricercatore Xinya Du su attività di debugging di nanoGPT (in cui tutte le 81 esecuzioni hanno raggiunto correzioni corrette, mentre i turni del modello sono aumentati del 19% con una formulazione alternativa del compito), insieme a discussioni separate tra sviluppatori che confrontano i limiti di utilizzo degli abbonamenti personali.

**Noto anche come:** claude-opus-5-5, Anthropic Claude Opus 5.5, 클로드 오퍼스 5.5

## Fatti chiave

- **Data di rilascio e ID modello API:** Rilasciato il 22 settembre 2026; ID modello API: claude-opus-5-5 (al 2026-09-22) [1]
- **Modalità supportate:** Input testuali e di immagini; output testuali (al 2026-11-29) [2]
- **Finestra di contesto e limite di output:** Finestra di contesto da 1.000.000 di token; fino a 128.000 token di output massimi (al 2026-11-29) [2]
- **Studio preliminare di programmazione di novembre 2026:** 81 esecuzioni su 81 di debugging di nanoGPT hanno raggiunto correzioni corrette; i turni del modello sono aumentati del 19% a seconda della formulazione del compito (al 2026-11-29) [6]

## Dati essenziali

- **Sviluppatore:** Anthropic [1]
- **Famiglia di modelli:** Claude 5.5 [1]
- **Data di rilascio:** 22 settembre 2026 [1]
- **ID modello API di Claude:** claude-opus-5-5 [2]
- **Input / Output:** Input testuali e di immagini / output testuale [2]
- **Contesto / Output massimo:** 1.000.000 di token / 128.000 token [2]

## Input, output e specifiche API supportati

Introdotto da Anthropic il 22 settembre 2026, Claude Opus 5.5 è disponibile sulla Claude Developer Platform con l'identificatore di modello `claude-opus-5-5`.[1][2] La documentazione ufficiale del modello specifica il supporto per input testuali e di immagini con output testuali, una finestra di contesto da 1 milione di token e una lunghezza massima di output di 128.000 token.[2][3] La documentazione tecnica di Anthropic descrive inoltre i controlli per orientare il ragionamento esteso e gestire il costo in token, insieme ai limiti di frequenza delle API a livello di workspace, misurati in richieste e token al minuto.[4][5]

## Come interpretare i turni del modello negli esperimenti di programmazione e i limiti di utilizzo

Nel novembre 2026, due discussioni distinte che coinvolgono Claude Opus 5.5 hanno circolato nelle comunità di ingegneria dell'IA: uno studio preliminare di programmazione del ricercatore Xinya Du, che esamina come la formulazione del compito influisca sul comportamento di Claude Code, e post aneddotici della comunità sul consumo del proprio abbonamento.[5][6] Per leggere correttamente questi resoconti occorre distinguere tre metriche diverse.[4][5][6]

| Metrica | Cosa misura | Ambito osservato a novembre 2026 |
| --- | --- | --- |
| Turni sperimentali del modello | Numero di passaggi agentici di ragionamento e chiamate di strumenti necessari per completare un'attività di benchmark | Nello studio preliminare di Xinya Du del novembre 2026 sul debugging di nanoGPT, 81 esecuzioni su 81 hanno raggiunto correzioni corrette, mentre i turni del modello sono aumentati del 19% in specifiche condizioni di formulazione del compito[6] |
| Limiti di frequenza delle API e costo in token | Richieste e token al minuto, e token di input, output e ragionamento fatturati sull'API di Claude | Regolati dai livelli API documentati da Anthropic e dai controlli per orientare il ragionamento[4][5] |
| Utilizzo dell'abbonamento per il consumatore | Limiti di sessione riportati in modo aneddotico dai singoli utenti dei piani per il consumatore | Esperienze di singoli utenti; non intercambiabili con le metriche controllate delle API o dei benchmark[5] |

## Ambito dello studio preliminare di novembre 2026 sulla formulazione del compito in nanoGPT

Nello studio preliminare di novembre 2026 *Does Task Framing Change How Claude Code Works?*, Xinya Du ha testato Claude Opus 5.5 su 81 esecuzioni di debugging di nanoGPT.[6] Tutte le 81 esecuzioni hanno prodotto correzioni corrette dei bug, ma modificare la formulazione del prompt del compito ha portato a un aumento del 19% del numero di turni del modello necessari.[6] Poiché la misurazione è stata condotta su un solo modello, su una sola famiglia di codebase (nanoGPT) e con uno specifico protocollo di formulazione del prompt, la differenza del 19% nei turni vale rigorosamente per tali condizioni sperimentali e non può essere generalizzata a tutti i carichi di lavoro di programmazione.[6]

## Replica non verificata e impatto sulla fatturazione a novembre 2026

Al 29 novembre 2026 restano non verificati: la replica indipendente dell'aumento del 19% dei turni su altri modelli o su repository a orizzonte lungo, le effettive differenze di fatturazione API al variare della formulazione del compito, e le condizioni del piano o delle impostazioni di sessione alla base dei post aneddotici della comunità sugli abbonamenti.[5][6]

## Domande frequenti

### Quali input, output e limiti supporta Claude Opus 5.5?

Rilasciato il 22 settembre 2026 con ID API claude-opus-5-5, Claude Opus 5.5 supporta input testuali e di immagini, output testuali, una finestra di contesto da 1 milione di token e fino a 128.000 token di output. [1][2][3]

### Cosa ha rilevato l'esperimento di programmazione di novembre 2026 su Claude Opus 5.5?

Nello studio preliminare di Xinya Du sul debugging di nanoGPT, tutte le 81 esecuzioni hanno raggiunto correzioni corrette, mentre il numero di turni del modello è aumentato del 19% a seconda della formulazione del compito. Il risultato vale rigorosamente per quel modello, quel compito e quel setup sperimentale. [6]

### I turni del modello in un esperimento equivalgono ai limiti di frequenza delle API o ai limiti dell'abbonamento?

No. I turni sperimentali contano i passaggi dell'agente in un test specifico, mentre i limiti di frequenza delle API regolano richieste e token al minuto sulla Claude Platform, e i post sugli abbonamenti riflettono le esperienze dei singoli account. [4][5][6]

### Come possono gli sviluppatori gestire l'uso di token di ragionamento sull'API di Claude?

Anthropic fornisce documentazione sull'orientamento del ragionamento esteso e sui controlli dei costi, insieme alle linee guida pubblicate sui limiti di frequenza delle API. [4][5]

## Frasi citabili

- Anthropic ha rilasciato Claude Opus 5.5 (ID modello API: claude-opus-5-5) il 22 settembre 2026 come parte della famiglia di modelli Claude 5.5. [1][2]
- La documentazione ufficiale della Claude Platform elenca per Claude Opus 5.5 input testuali e di immagini, output testuali, una finestra di contesto da 1 milione di token e un limite di output massimo di 128.000 token. [2][3]
- Nello studio preliminare di Xinya Du del novembre 2026 sulle attività di debugging di nanoGPT, 81 esecuzioni su 81 hanno raggiunto correzioni corrette, mentre i turni del modello sono aumentati del 19% a seconda della formulazione del compito. [6]
- Al 29 novembre 2026 restano non verificati la replica indipendente tra modelli diversi, le differenze di fatturazione reali e le condizioni dei singoli piani alla base degli aneddoti della comunità sull'utilizzo. [5][6]

## Cronologia

- 2026-09-22: Anthropic presenta ufficialmente Claude Opus 5.5 (claude-opus-5-5) con una finestra di contesto da 1 milione di token e un output massimo di 128K. [1][2]
- 2026-11: Il ricercatore Xinya Du pubblica uno studio preliminare sugli effetti della formulazione del compito in Claude Code, usando Claude Opus 5.5 su attività di debugging di nanoGPT. [6]

## Fonti

1. Introducing Claude Opus 5.5. Anthropic. pubblicato 2026-09-22. https://www.anthropic.com/claude-opus-5-5 (verificato 2026-11-29; tier 3: official site)
2. Claude Opus 5.5 - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/models/opus-5-5/overview (verificato 2026-11-29; tier 3: official site)
3. Models overview - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/models/overview (verificato 2026-11-29; tier 3: official site)
4. Steering thinking and cost - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost (verificato 2026-11-29; tier 3: official site)
5. Rate limits - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/api/rate-limits (verificato 2026-11-29; tier 3: official site)
6. Does Task Framing Change How Claude Code Works? A Preliminary Study. Xinya Du. pubblicato 2026-11. https://xinyadu.github.io/blog/claude-code-sabotage.html (verificato 2026-11-29; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Claude Opus 5.5." Versione e72e032b, 2026-11-29. https://mimirwiki.com/it/wiki/claude-opus-5-5
