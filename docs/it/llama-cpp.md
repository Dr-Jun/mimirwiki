---
title: "llama.cpp"
subtitle: "Motore di inferenza open source in C/C++ mantenuto da ggml-org per l'esecuzione locale di grandi modelli linguistici su hardware CPU e GPU"
canonical_url: https://mimirwiki.com/it/wiki/llama-cpp
language: it
page_class: entity
revision_sha256: da08edab5ee9c7fd61c3053ec0b4cf694a53d0e299019b1053a8456ae22262e5
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/llama-cpp.md
  txt: https://mimirwiki.com/it/wiki/llama-cpp.txt
  json: https://mimirwiki.com/it/wiki/llama-cpp.json
  jsonld: https://mimirwiki.com/it/wiki/llama-cpp.jsonld
translations:
  en: https://mimirwiki.com/wiki/llama-cpp
  ko: https://mimirwiki.com/ko/wiki/llama-cpp
  ja: https://mimirwiki.com/ja/wiki/llama-cpp
  zh: https://mimirwiki.com/zh/wiki/llama-cpp
  es: https://mimirwiki.com/es/wiki/llama-cpp
  de: https://mimirwiki.com/de/wiki/llama-cpp
  fr: https://mimirwiki.com/fr/wiki/llama-cpp
  pt: https://mimirwiki.com/pt/wiki/llama-cpp
  ru: https://mimirwiki.com/ru/wiki/llama-cpp
  hi: https://mimirwiki.com/hi/wiki/llama-cpp
  ar: https://mimirwiki.com/ar/wiki/llama-cpp
---

# llama.cpp

> llama.cpp è un motore di inferenza open source in C/C++ mantenuto da ggml-org per eseguire localmente grandi modelli linguistici su hardware consumer e workstation. Il 26 novembre 2026 ggml-org ha rilasciato una dashboard di benchmark AMD Ryzen e Radeon su Hugging Face che misura separatamente l'elaborazione del prompt PP512 e la generazione di token TG128, partendo da una profondità di contesto zero, per modelli, build e quantizzazioni.

llama.cpp è un motore di inferenza open source in C e C++ sviluppato nell'ambito di ggml-org per eseguire localmente grandi modelli linguistici su personal computer, workstation e GPU. Include l'utility `llama-bench` per la misurazione standardizzata del throughput e alimenta le installazioni locali precompilate distribuite tramite `llama-install.sh` e la separata applicazione desktop Llama. Il 26 novembre 2026 ggml-org ha lanciato una dashboard pubblica di benchmark per AMD Ryzen e Radeon su Hugging Face, che monitora separatamente il throughput dell'elaborazione del prompt (PP512) e della generazione di token (TG128) per modelli, build e quantizzazioni.

**Noto anche come:** llama.cpp, 라마닷시피피

## Fatti chiave

- **Manutentore / repository:** ggml-org (github.com/ggml-org/llama.cpp) (al 2026-11-28) [3]
- **Linguaggio di implementazione:** C / C++ (al 2026-11-28) [3]
- **Lancio della dashboard AMD di benchmark:** 26 novembre 2026 (Radeon 8060S gfx1151 e Radeon AI Pro R9700S gfx1201) (al 2026-11-26) [1]
- **Metriche principali di benchmark:** PP512 (512 token di input, nessuna generazione) e TG128 (128 token di output, profondità 0) (al 2026-11-26) [1]

## Dati essenziali

- **Tipo di software:** Motore di inferenza LLM open source locale [3]
- **Organizzazione:** ggml-org [3]
- **Linguaggi di programmazione:** C e C++ [3]
- **Strumento di benchmark:** llama-bench [4]
- **Hardware della dashboard AMD (nov 2026):** Radeon 8060S (gfx1151) e Radeon AI Pro R9700S (gfx1201) [1]
- **App desktop correlata:** App Llama (distribuita tramite llama-install.sh) [6]

## Architettura di llama.cpp ed ecosistema di inferenza locale

llama.cpp è un progetto open source in C/C++ ospitato sotto `ggml-org` che consente l'inferenza di grandi modelli linguistici su hardware locale senza ricorrere alle API cloud.[3] Accanto al motore di inferenza principale, il repository mantiene `llama-bench` per il benchmarking riproducibile da riga di comando su diversi formati di quantizzazione e backend hardware.[4] I binari precompilati sono confezionati tramite `llama-install.sh`, che supporta anche la separata applicazione desktop locale `llama.app`.[1][6]

## Come vengono misurate separatamente l'elaborazione del prompt PP512 e la generazione di token TG128

Il 26 novembre 2026 ggml-org ha rilasciato la dashboard llama.cpp x AMD Benchmark su Hugging Face Spaces per monitorare nel tempo le prestazioni di inferenza locale su hardware AMD Ryzen e Radeon, inizialmente con Radeon 8060S (`gfx1151`) e Radeon AI Pro R9700S (`gfx1201`).[1][2] Anziché condensare le prestazioni in un unico punteggio, la dashboard riporta due carichi di lavoro distinti in token al secondo (throughput medio, `avg_ts`), entrambi a profondità di contesto zero (`n_depth=0`):[1]

| Metrica di benchmark | Carico di lavoro misurato | Profondità di contesto iniziale | Cosa indica |
| --- | --- | --- | --- |
| PP512 | Elaborazione di 512 token di input senza generazione di testo | 0 (`n_depth=0`) | Velocità di ingestione del prompt / prefill |
| TG128 | Generazione di 128 token di output senza contesto preesistente | 0 (`n_depth=0`) | Velocità di decodifica autoregressiva |
| Scheda Context scaling | Throughput di generazione di token al crescere della lunghezza del contesto | Contesto crescente | Impatto della larghezza di banda di memoria con contesti più lunghi |

Gli utenti possono filtrare i risultati per hardware, modello, build di llama.cpp e formato di quantizzazione.[1][2]

## Flussi di benchmark settimanali pubblici

ggml-org pubblica sia i risultati di benchmark sottostanti sia i workflow automatizzati di GitHub Actions (come `bench-gfx1151.yml` in `llama-install.sh`) che eseguono ogni settimana, con `llama-bench`, i binari precompilati.[1][5] Rendere pubblici i workflow consente agli sviluppatori di verificare come gli aggiornamenti di kernel, build e modelli incidano nel tempo sul throughput dell'inferenza locale su AMD.[1]

## Limiti dei numeri di benchmark a novembre 2026

Al 28 novembre 2026, i valori di throughput della dashboard AMD riflettono configurazioni di test controllate a profondità zero e di scalabilità del contesto su specifico hardware di riferimento, non una velocità garantita su un dispositivo o una configurazione applicativa del singolo utente.[1] Inoltre, il throughput in token al secondo misura solo la velocità di esecuzione e non può valutare l'accuratezza o la qualità delle risposte di un modello.[1][4]

## Domande frequenti

### Che cos'è llama.cpp?

llama.cpp è un motore di inferenza open source in C/C++ mantenuto da ggml-org per eseguire localmente grandi modelli linguistici su CPU e GPU di consumo e workstation. [3]

### Come vengono misurate separatamente le velocità di elaborazione del prompt e di generazione della risposta?

Nella dashboard di benchmark AMD di ggml-org del 26 novembre 2026, PP512 misura l'elaborazione di 512 token di input senza generazione, mentre TG128 misura la generazione di 128 token di output senza contesto precedente. Entrambe partono da profondità di contesto zero e riportano la media dei token al secondo, mentre una scheda separata Context scaling traccia la velocità di generazione al crescere del contesto. [1][2]

### Quali GPU AMD erano incluse al lancio della dashboard di benchmark?

Le selezioni hardware iniziali nella dashboard su Hugging Face sono la AMD Radeon 8060S (gfx1151) e la Radeon AI Pro R9700S (gfx1201), testate settimanalmente tramite workflow pubblici su GitHub. [1][5]

### Punteggi più alti in token al secondo significano una qualità di risposta migliore?

No. PP512 e TG128 misurano il throughput di esecuzione con specifiche impostazioni di hardware, build e quantizzazione; non misurano la capacità di ragionamento o la qualità dell'output del modello. [1][4]

## Frasi citabili

- Il 26 novembre 2026 ggml-org ha lanciato la dashboard llama.cpp x AMD Benchmark su Hugging Face, che copre Radeon 8060S (gfx1151) e Radeon AI Pro R9700S (gfx1201). [1][2]
- La dashboard AMD di benchmark separa PP512 (elaborazione di 512 token di input senza generazione) e TG128 (generazione di 128 token senza contesto precedente), entrambi a profondità di contesto zero. [1]
- ggml-org esegue workflow pubblici di benchmark settimanali su binari precompilati distribuiti tramite llama-install.sh, il progetto di installazione alla base di llama.app. [1][5][6]
- llama.cpp è mantenuto in C e C++ sotto ggml-org e include l'utility di benchmark llama-bench. [3][4]

## Cronologia

- 2026-11-26: ggml-org lancia la dashboard pubblica llama.cpp x AMD Benchmark su Hugging Face per l'hardware AMD Ryzen e Radeon. [1][2]

## Fonti

1. Introducing the llama.cpp benchmark dashboard for AMD Ryzen and Radeon hardware. ggml-org (Hugging Face Blog). pubblicato 2026-11-26. https://huggingface.co/blog/ggml-org/llamacpp-amd-bench (verificato 2026-11-28; tier 2: academic or news)
2. llama.cpp x AMD Performance Explorer. ggml-org (Hugging Face Spaces). https://ggml-org-llamacpp-amd-bench.static.hf.space/index.html (verificato 2026-11-28; tier 2: academic or news)
3. ggml-org/llama.cpp: LLM inference in C/C++. GitHub (ggml-org). https://github.com/ggml-org/llama.cpp (verificato 2026-11-28; tier 2: academic or news)
4. llama-bench README. ggml-org (GitHub). https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/llama-bench/README.md (verificato 2026-11-28; tier 2: academic or news)
5. bench-gfx1151.yml Benchmark Workflow. ggml-org (GitHub). https://github.com/ggml-org/llama-install.sh/blob/master/.github/workflows/bench-gfx1151.yml (verificato 2026-11-28; tier 2: academic or news)
6. Llama - Your AI, on your computer. ggml-org / Llama. https://llama.app/ (verificato 2026-11-28; tier 3: official site)

## Cita questa pagina

Mimirwiki. "llama.cpp." Versione da08edab, 2026-11-28. https://mimirwiki.com/it/wiki/llama-cpp
