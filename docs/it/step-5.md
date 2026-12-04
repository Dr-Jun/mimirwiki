---
title: "Step 5"
subtitle: "Modello linguistico multimodale di ragionamento con capacità agentiche sviluppato da StepFun, con una finestra di contesto di 1 milione di token"
canonical_url: https://mimirwiki.com/it/wiki/step-5
language: it
page_class: entity
revision_sha256: 4144d75e052da18a3d1f7010b148ecec4b469e0642482134c0fd3484824ebf4d
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/step-5.md
  txt: https://mimirwiki.com/it/wiki/step-5.txt
  json: https://mimirwiki.com/it/wiki/step-5.json
  jsonld: https://mimirwiki.com/it/wiki/step-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/step-5
  ko: https://mimirwiki.com/ko/wiki/step-5
  ja: https://mimirwiki.com/ja/wiki/step-5
  zh: https://mimirwiki.com/zh/wiki/step-5
  es: https://mimirwiki.com/es/wiki/step-5
  de: https://mimirwiki.com/de/wiki/step-5
  fr: https://mimirwiki.com/fr/wiki/step-5
  pt: https://mimirwiki.com/pt/wiki/step-5
  ru: https://mimirwiki.com/ru/wiki/step-5
  hi: https://mimirwiki.com/hi/wiki/step-5
  ar: https://mimirwiki.com/ar/wiki/step-5
---

# Step 5

> Step 5 è il modello multimodale di ragionamento di punta di StepFun per la programmazione, i flussi di lavoro agentici e l'analisi di contesti estesi. Disponibile via API come `step-5`, accetta testo, immagini e video, con un contesto di 1 milione di token e un massimo di 64.000 token in uscita. Per milione di token, costa 1,00 USD in input (0,10 USD in caso di cache hit) e 2,70 USD in output. Su Artificial Analysis ha ottenuto 40 punti nell'Intelligence Index e 112 token/s, rispetto ai 29 punti e 78 token/s di Step 5 Preview.

Step 5 è il modello linguistico multimodale di punta dell'azienda cinese di intelligenza artificiale StepFun. Dotato di capacità di ragionamento e agentiche, è progettato per l'ingegneria del software, il lavoro intellettuale, la progettazione web, il ragionamento scientifico e i flussi di lavoro che prevedono l'uso di strumenti. Disponibile tramite l'API di StepFun con l'identificativo `step-5`, supporta una finestra di contesto di 1 milione di token, fino a 64.000 token in uscita e input di testo, immagini e video. Le tariffe ufficiali sono di 1,00 USD per milione di token di input in caso di cache miss, 0,10 USD per milione in caso di cache hit e 2,70 USD per milione di token in uscita. Dopo la pubblicazione di Step 5 Preview nel settembre 2026, la versione generale di Step 5 ha ottenuto punteggi e velocità di generazione superiori nelle valutazioni indipendenti di Artificial Analysis al 3 dicembre 2026.

**Noto anche come:** step-5, StepFun Step 5, Step 5 Preview

## Fatti chiave

- **Sviluppatore:** StepFun [2]
- **Contesto e output:** 1 milione di token di contesto / massimo 64.000 token in uscita (al 2026-12-03) [2]
- **Tariffe API (per milione di token):** 1,00 USD in input (0,10 USD in caso di cache hit) / 2,70 USD in output (al 2026-12-03) [3]
- **Artificial Analysis:** Punteggio di 40 (29 per la versione Preview) (al 2026-12-03) [5]

## Dati essenziali

- **Sviluppatore:** StepFun [2]
- **Identificativo del modello:** step-5 [2]
- **Modalità di input:** Testo, immagini, video [2]
- **Modalità di output:** Testo [2]
- **Finestra di contesto:** 1 milione di token (al 2026-12-03) [2]
- **Numero massimo di token in uscita:** 64.000 token (al 2026-12-03) [2]
- **Tariffe API di input e output:** 1,00 USD / 2,70 USD per milione di token (al 2026-12-03) [3]
- **Architettura della versione Preview:** 92 blocchi, Gated SWA + Sparse GQA [7]

## Specifiche tecniche e limiti degli input multimodali di Step 5

Step 5 (`step-5`) è il modello di punta di StepFun per i carichi di lavoro agentici, l'ingegneria del software, la progettazione web, le scene 3D, i prototipi interattivi, il ragionamento scientifico, la sicurezza informatica e la ricerca sull'intelligenza artificiale.[1][2] Secondo la documentazione di StepFun per gli sviluppatori, Step 5 offre una finestra di contesto di 1 milione di token, genera fino a 64.000 token in uscita e accetta testo, immagini e video in ingresso, restituendo testo.[2]

Step 5 accetta fino a 60 immagini per richiesta, tramite URL o codifica Base64, nei formati JPG/JPEG, PNG, WebP o GIF statico, con livelli di dettaglio configurabili `low` e `high`.[2] Per i video, l'API accetta file MP4, QuickTime o Matroska tramite URL, Base64 o riferimenti `stepfile://` dell'API Files. Tramite URL è consentito un solo file MP4 di dimensioni inferiori a 128 MB e si raccomanda una durata massima di cinque minuti.[2] Nella guida pratica della piattaforma, StepFun fornisce anche indicazioni specifiche per l'uso delle capacità di ragionamento di Step 5.[4]

## Architettura documentata per Step 5 Preview

In un articolo tecnico su Step 5 Preview, il team di StepFun ha illustrato le scelte architetturali adottate per supportare lunghe sequenze di azioni agentiche con uso intensivo di strumenti.[7] Step 5 Preview adottava un'architettura stretta e profonda, composta da 92 blocchi Transformer, che alternava l'attenzione a finestra scorrevole con gating (Gated Sliding Window Attention, SWA) a strati sparsi di attenzione globale basati sulla Sparse Grouped-Query Attention (Sparse GQA), per rendere più efficienti l'addestramento e l'inferenza su contesti estesi.[7]

StepFun ha inoltre descritto un sistema di costruzione dei dati concepito per gli agenti e guidato da principi definiti da esperti. Ha anche illustrato miglioramenti all'apprendimento per rinforzo per affrontare i problemi delle sequenze di esecuzione lunghe (rollout), tra cui il divario tra addestramento e inferenza, l'efficienza dei rollout, la gestione del contesto e l'attribuzione del credito.[7]

## Tariffe API e funzionamento della cache dei prompt

Secondo la documentazione tariffaria ufficiale di StepFun al 3 dicembre 2026, sia `step-5` sia `step-5-preview` costano 1,00 USD per milione di token di input in caso di cache miss, 0,10 USD per milione in caso di cache hit (uno sconto del 90%) e 2,70 USD per milione di token in uscita.[3][5]

StepFun specifica che, per `step-5` e `step-5-preview`, la tariffa di input in caso di cache miss include la scrittura di nuovi contenuti nella cache dei prompt. La fatturazione dei token in uscita comprende sia il ragionamento del modello sia la risposta finale. Le immagini in ingresso sono fatturate in token (169 per immagine per impostazione predefinita, oppure un numero calcolato in base alle dimensioni dell'immagine quando è attivo il parametro `detail`).[3]

## Confronto tra Step 5 e Step 5 Preview su Artificial Analysis

Artificial Analysis, piattaforma indipendente di valutazione comparativa, valuta su pagine separate la versione generale di Step 5 e Step 5 Preview, pubblicata nel settembre 2026 e poi deprecata.[5][6] Al 3 dicembre 2026, Step 5 ha ottenuto 40 punti nell'Intelligence Index di Artificial Analysis (contro i 29 di Step 5 Preview) e ha raggiunto una velocità di generazione di 112 token al secondo (da 78). Il tempo al primo token della risposta è sceso da 51,31 a 27,67 secondi, il tempo medio per attività da 24,1 a 7,9 minuti e il costo medio di valutazione per attività da 3,94 a 1,48 USD. Nell'intera suite di test, Step 5 ha generato 79,8 milioni di token contro i 129 milioni di Step 5 Preview.[5][6]

La disponibilità del servizio tramite l'API di StepFun è distinta dalla distribuzione dei pesi scaricabili del modello. Artificial Analysis indica Step 5 Preview come una versione a pesi aperti pubblicata nel settembre 2026. Al 3 dicembre 2026 restano da confermare i tempi esatti di completamento della distribuzione e le condizioni di licenza dei file scaricabili contenenti i pesi della versione generale di Step 5, così come le valutazioni esterne a lungo termine.[2][5][6]

## Domande frequenti

### Quali sono la finestra di contesto, il limite di output e le modalità supportate da Step 5?

Step 5 (`step-5`) supporta una finestra di contesto di 1 milione di token e genera fino a 64.000 token in uscita. Accetta testo, immagini (fino a 60 per richiesta) e video, e restituisce testo. [2]

### Quanto costa l'API di Step 5?

Al 3 dicembre 2026, StepFun indica per Step 5 una tariffa di 1,00 USD per milione di token di input in caso di cache miss, 0,10 USD per milione in caso di cache hit e 2,70 USD per milione di token in uscita. I token di ragionamento rientrano tra i token in uscita fatturati. [3]

### Come si confronta la versione generale di Step 5 con Step 5 Preview su Artificial Analysis?

Al 3 dicembre 2026, Artificial Analysis riporta per Step 5 un punteggio di 40 nell'Intelligence Index, una velocità di 112 token/s e un costo di 1,48 USD per attività. Per la versione deprecata Step 5 Preview del settembre 2026, i valori corrispondenti sono 29 punti, 78 token/s e 3,94 USD per attività. [5][6]

### L'accesso via API implica che i pesi scaricabili di Step 5 siano già definitivi?

La disponibilità via API e la distribuzione pubblica dei pesi sono distinte. Al 3 dicembre 2026, Step 5 è disponibile tramite l'API di StepFun. La documentazione esaminata non conferma ancora il calendario definitivo né le condizioni di pubblicazione dei pesi scaricabili della versione generale. [2][6]

## Frasi citabili

- Step 5 (`step-5`) è il modello multimodale di ragionamento di punta di StepFun. Supporta una finestra di contesto di 1 milione di token, fino a 64.000 token in uscita e input di testo, immagini e video. [2]
- Step 5 accetta fino a 60 immagini per richiesta e video nei formati MP4, QuickTime o Matroska tramite URL, Base64 o riferimenti dell'API Files. [2]
- Al 3 dicembre 2026, StepFun applica a `step-5` una tariffa di 1,00 USD per milione di token di input in caso di cache miss, 0,10 USD per milione in caso di cache hit e 2,70 USD per milione di token in uscita. [3]
- Il rapporto tecnico di StepFun su Step 5 Preview descrive un'architettura a 92 blocchi Transformer che alterna la Gated Sliding Window Attention a strati sparsi di attenzione globale basati sulla Sparse GQA. [7]
- Al 3 dicembre 2026, su Artificial Analysis Step 5 ha ottenuto 40 punti nell'Intelligence Index, con una velocità di generazione di 112 token/s e un costo medio di 1,48 USD per attività. [5]
- Rispetto alla versione deprecata Step 5 Preview del settembre 2026 (29 punti nell'Intelligence Index, 78 token/s e 24,1 minuti per attività), Step 5 ha ridotto il tempo medio per attività a 7,9 minuti e il volume di output da 129 a 79,8 milioni di token. [5][6]

## Cronologia

- 2026-09: StepFun pubblica Step 5 Preview, con un'architettura a 92 blocchi basata su Gated Sliding Window Attention e Sparse GQA. [6][7]
- 2026-12: StepFun rende disponibile sulla propria piattaforma la versione generale di Step 5 (`step-5`), con una finestra di contesto multimodale di 1 milione di token e risultati aggiornati nei benchmark di Artificial Analysis. [1][2][5]

## Fonti

1. Step 5 - StepFun. StepFun. https://www.stepfun.com/step-5/ (verificato 2026-12-03; tier 3: official site)
2. Step 5 - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/models/step-5 (verificato 2026-12-03; tier 3: official site)
3. Pricing and Rate Limits - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/pricing/details (verificato 2026-12-03; tier 3: official site)
4. Step 5 Reasoning - StepFun Open Platform Cookbook. StepFun. https://platform.stepfun.ai/cookbook/step-5-reasoning (verificato 2026-12-03; tier 3: official site)
5. Step 5 - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5 (verificato 2026-12-03; tier 2: academic or news)
6. Step 5 Preview - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5-preview (verificato 2026-12-03; tier 2: academic or news)
7. Step 5 Preview: Architecture and Training for Agentic Work. StepFun Team. https://platform.stepfun.ai/blog/inside-step-5-preview (verificato 2026-12-03; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Step 5." Versione 4144d75e, 2026-12-03. https://mimirwiki.com/it/wiki/step-5
