---
title: "MAI-Transcribe-2.5"
subtitle: "Modello multilingue di trascrizione del parlato sviluppato internamente da Microsoft AI"
canonical_url: https://mimirwiki.com/it/wiki/mai-transcribe-2-5
language: it
page_class: entity
revision_sha256: 2564b1d616bd850ef439e248916b92d9b90f060c9a4774141b32583b77247f57
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/mai-transcribe-2-5.md
  txt: https://mimirwiki.com/it/wiki/mai-transcribe-2-5.txt
  json: https://mimirwiki.com/it/wiki/mai-transcribe-2-5.json
  jsonld: https://mimirwiki.com/it/wiki/mai-transcribe-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mai-transcribe-2-5
  ko: https://mimirwiki.com/ko/wiki/mai-transcribe-2-5
  ja: https://mimirwiki.com/ja/wiki/mai-transcribe-2-5
  zh: https://mimirwiki.com/zh/wiki/mai-transcribe-2-5
  es: https://mimirwiki.com/es/wiki/mai-transcribe-2-5
  de: https://mimirwiki.com/de/wiki/mai-transcribe-2-5
  fr: https://mimirwiki.com/fr/wiki/mai-transcribe-2-5
  pt: https://mimirwiki.com/pt/wiki/mai-transcribe-2-5
  ru: https://mimirwiki.com/ru/wiki/mai-transcribe-2-5
  hi: https://mimirwiki.com/hi/wiki/mai-transcribe-2-5
  ar: https://mimirwiki.com/ar/wiki/mai-transcribe-2-5
---

# MAI-Transcribe-2.5

> MAI-Transcribe-2.5 è un modello multilingue di riconoscimento automatico del parlato (ASR) sviluppato internamente da Microsoft AI, successore di MAI-Transcribe-2. La scheda del modello del 1º dicembre 2026 indica il supporto per 65 lingue, con identificazione automatica della lingua, diarizzazione dei parlanti, marcatori temporali per singola parola e possibilità di favorire fino a 10.000 parole chiave. Nel benchmark Microsoft su 21 lingue, il tasso medio di errore sulle parole (WER) è del 7,45%. Il 3 dicembre 2026 OpenRouter ha reso disponibile l’API a 0,10 dollari l’ora, indicando il supporto per 60 lingue.

MAI-Transcribe-2.5 è un modello multilingue di riconoscimento automatico del parlato (ASR) sviluppato internamente da Microsoft AI come successore di MAI-Transcribe-2.

**Noto anche come:** MAI-Transcribe 2.5, microsoft/mai-transcribe-2.5

## Fatti chiave

- **Sviluppatore:** Microsoft AI [1]
- **Data della scheda del modello:** 1º dicembre 2026 [1]
- **Disponibilità su OpenRouter:** 3 dicembre 2026 (0,10 dollari l’ora) [2]
- **Lingue:** 65 (scheda del modello) / 60 (scheda OpenRouter) [1]
- **WER medio su 21 lingue:** 7,45% (rispetto al 9,50% di MAI-Transcribe-2) [1]
- **Limite di parole chiave:** Fino a 10.000 parole [1]

## Dati essenziali

- **Categoria:** Modello di IA per il riconoscimento automatico del parlato (ASR) [1]
- **Predecessore:** MAI-Transcribe-2 [1]
- **Funzionalità principali:** Diarizzazione, marcatori temporali per parola, stili Verbatim e Clean [2]
- **Posizione media su 21 lingue:** 1,05 (benchmark interno di Microsoft) [1]
- **Velocità su audio di lunga durata:** Inferenza fino a 10 volte più veloce (scheda del modello) [1]
- **Disponibilità dei pesi:** Pesi non pubblicati (modello accessibile tramite API) [2]

## Panoramica e funzionalità principali

MAI-Transcribe-2.5 è un modello proprietario di trascrizione del parlato (speech-to-text, STT) sviluppato internamente da Microsoft AI per la sottotitolazione, la trascrizione di riunioni, gli strumenti di accessibilità, l’analisi delle chiamate, i flussi di lavoro redazionali e gli agenti vocali.[1] La scheda del modello del 1º dicembre 2026 riporta tassi di errore inferiori a quelli di MAI-Transcribe-2 in tutte le lingue del benchmark e un’inferenza fino a 10 volte più veloce su audio di lunga durata.[1]

Tra le funzionalità principali figurano l’identificazione automatica della lingua nelle registrazioni multilingue, una diarizzazione dei parlanti migliorata (distinzione e assegnazione di un’etichetta a ciascun parlante), marcatori temporali per singola parola, la scelta tra gli stili di trascrizione Verbatim e Clean e la possibilità di favorire il riconoscimento di un massimo di 10.000 termini specialistici, per esempio quelli tratti da cataloghi di prodotti, elenchi di clienti o vocabolari clinici.[1][2]

## Benchmark di accuratezza e criteri di valutazione

Nel benchmark di accuratezza su 21 lingue condotto da Microsoft AI e riportato nella scheda del modello, MAI-Transcribe-2.5 ha ottenuto una posizione media in classifica di 1,05 e un tasso medio di errore sulle parole (WER, percentuale di parole sostituite, omesse o aggiunte) del 7,45%. Si tratta di circa il 22% di errori in meno rispetto al WER medio del 9,50% di MAI-Transcribe-2.[1]

Le guide indipendenti alla valutazione dell’ASR di Hugging Face e Artificial Analysis sottolineano che il WER e i risultati della diarizzazione dipendono in larga misura dai set di dati di prova, dalle condizioni audio, dalla normalizzazione del testo e dal lessico specialistico.[4][5] Al 4 dicembre 2026, i risultati del benchmark interno di Microsoft provengono direttamente dal produttore. Le classifiche indipendenti di terze parti si basano su valutazioni distinte dal benchmark Microsoft su 21 lingue.[1][6]

## Accesso tramite API e discrepanza nel numero di lingue

Il 3 dicembre 2026, MAI-Transcribe 2.5 è diventato disponibile su OpenRouter con l’identificativo microsoft/mai-transcribe-2.5 al prezzo dichiarato di 0,10 dollari per ora di audio.[2][3] Su OpenRouter, gli sviluppatori possono richiedere marcatori temporali per segmenti e parole tramite verbose_json e timestamp_granularities, attivare la diarizzazione dei parlanti tramite provider.options.azure.diarization.enabled, fornire elenchi di espressioni tramite provider.options.azure.phraseList.phrases e scegliere lo stile di trascrizione Verbatim o Clean tramite transcribeStyle.[2]

La documentazione delle due piattaforme riporta dati diversi: la scheda ufficiale di Microsoft, aggiornata il 1º dicembre 2026, indica il supporto per 65 lingue, mentre la pagina del modello su OpenRouter ne indica 60.[1][2] I dettagli dell’architettura del modello, il numero di parametri e la composizione del set di dati di addestramento non sono stati resi pubblici.[1]

## Casi d’uso e dettagli tecnici non divulgati

Microsoft AI propone MAI-Transcribe-2.5 per impieghi in produzione come la sottotitolazione di video, la stesura di appunti delle riunioni, gli strumenti di accessibilità, l’analisi delle chiamate all’assistenza clienti e i flussi di elaborazione per agenti vocali in tempo reale o in batch.[1][2] Il supporto per l’alternanza tra lingue nel parlato (code-switching) e per elenchi di espressioni fino a 10.000 parole mira a migliorare il riconoscimento della terminologia aziendale.[1][2]

Al 4 dicembre 2026, Microsoft non ha pubblicato i pesi del modello, il numero di parametri, i dettagli del corpus di addestramento o le fasce di prezzo per l’accesso diretto tramite Azure Foundry. La tariffa indicata su OpenRouter è di 0,10 dollari l’ora.[1][2]

## Domande frequenti

### Quante lingue supporta MAI-Transcribe-2.5?

La scheda di Microsoft AI del 1º dicembre 2026 indica il supporto per 65 lingue con identificazione automatica della lingua, mentre la scheda su OpenRouter ne indica 60. [1][2]

### Quanto è accurato MAI-Transcribe-2.5 rispetto a MAI-Transcribe-2?

Nel benchmark di Microsoft AI su 21 lingue, MAI-Transcribe-2.5 ha ottenuto un WER medio del 7,45%, rispetto al 9,50% di MAI-Transcribe-2, con circa il 22% di errori in meno. [1]

### Quanto costa l’API e come si attivano la diarizzazione o la priorità alle parole chiave?

OpenRouter indica una tariffa di 0,10 dollari l’ora. I parametri provider.options.azure consentono di attivare la diarizzazione, fornire elenchi di espressioni (fino a 10.000 termini) e scegliere lo stile di trascrizione Verbatim o Clean. [2]

### I pesi o le specifiche dell’architettura di MAI-Transcribe-2.5 sono pubblici?

No. Al 4 dicembre 2026, MAI-Transcribe-2.5 è un modello proprietario accessibile tramite API. Microsoft AI non ha divulgato i pesi, il numero di parametri o la composizione del set di dati di addestramento. [1][2]

## Frasi citabili

- La scheda di Microsoft AI del 1º dicembre 2026 indica che MAI-Transcribe-2.5 supporta 65 lingue e offre la diarizzazione dei parlanti, marcatori temporali per parola e la possibilità di favorire il riconoscimento di un massimo di 10.000 parole chiave. [1]
- Nel benchmark Microsoft su 21 lingue, MAI-Transcribe-2.5 ha registrato un WER medio del 7,45% (posizione media in classifica di 1,05), pari a circa il 22% di errori in meno rispetto al 9,50% di MAI-Transcribe-2. [1]
- Il 3 dicembre 2026 OpenRouter ha inserito a catalogo microsoft/mai-transcribe-2.5 a 0,10 dollari l’ora, indicando il supporto per 60 lingue rispetto alle 65 riportate nella scheda di Microsoft. [1][2]
- Le guide indipendenti all’ASR di Hugging Face e Artificial Analysis rilevano che il WER e l’accuratezza della diarizzazione variano sensibilmente a seconda dei set di dati e dei metodi di valutazione. [4][5]

## Cronologia

- 2026-12-01: Microsoft AI aggiorna la scheda di MAI-Transcribe-2.5, indicando il supporto per 65 lingue e un WER medio del 7,45%. [1]
- 2026-12-03: OpenRouter inserisce a catalogo microsoft/mai-transcribe-2.5 a 0,10 dollari l’ora con opzioni di configurazione per il provider Azure. [2][3]

## Fonti

1. MAI-Transcribe-2.5 Model Card. Microsoft AI. pubblicato 2026-12-01. https://microsoft.ai/pdf/MAI-Transcribe-2.5-Model-Card-Memo.pdf (verificato 2026-12-04; tier 3: official site)
2. MAI-Transcribe 2.5 - Speech-to-Text API Pricing. OpenRouter. pubblicato 2026-12-03. https://openrouter.ai/microsoft/mai-transcribe-2.5 (verificato 2026-12-04; tier 3: official site)
3. Microsoft API and Models. OpenRouter. pubblicato 2026-12-03. https://openrouter.ai/microsoft/ (verificato 2026-12-04; tier 3: official site)
4. Evaluation Metrics for ASR (Audio Course Chapter 5). Hugging Face. pubblicato 2024-01-01. https://huggingface.co/learn/audio-course/en/chapter5/evaluation (verificato 2026-12-04; tier 2: academic or news)
5. Speech to Text Benchmarking Methodology. Artificial Analysis. pubblicato 2026-01-01. https://artificialanalysis.ai/methodology/speech-to-text (verificato 2026-12-04; tier 2: academic or news)
6. Speech to Text (ASR) Providers Leaderboard & Comparison. Artificial Analysis. pubblicato 2026-12-04. https://artificialanalysis.ai/speech-to-text/non-streaming (verificato 2026-12-04; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "MAI-Transcribe-2.5." Versione 2564b1d6, 2026-12-04. https://mimirwiki.com/it/wiki/mai-transcribe-2-5
