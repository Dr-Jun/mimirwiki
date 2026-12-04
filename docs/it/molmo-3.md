---
title: "Molmo 3"
subtitle: "Famiglia di modelli visione-linguaggio open source dell’Allen Institute for AI che integra l’ancoraggio visivo in 2D e 3D con il ragionamento spaziale"
canonical_url: https://mimirwiki.com/it/wiki/molmo-3
language: it
page_class: entity
revision_sha256: 723000eaac4748ca036560e78e9cb7802af947164d4de6f1f83fdfc28567df2c
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/molmo-3.md
  txt: https://mimirwiki.com/it/wiki/molmo-3.txt
  json: https://mimirwiki.com/it/wiki/molmo-3.json
  jsonld: https://mimirwiki.com/it/wiki/molmo-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/molmo-3
  ko: https://mimirwiki.com/ko/wiki/molmo-3
  ja: https://mimirwiki.com/ja/wiki/molmo-3
  zh: https://mimirwiki.com/zh/wiki/molmo-3
  es: https://mimirwiki.com/es/wiki/molmo-3
  de: https://mimirwiki.com/de/wiki/molmo-3
  fr: https://mimirwiki.com/fr/wiki/molmo-3
  pt: https://mimirwiki.com/pt/wiki/molmo-3
  ru: https://mimirwiki.com/ru/wiki/molmo-3
  hi: https://mimirwiki.com/hi/wiki/molmo-3
  ar: https://mimirwiki.com/ar/wiki/molmo-3
---

# Molmo 3

> Molmo 3 è una famiglia di modelli aperti di visione e linguaggio da 4 e 8 miliardi di parametri, pubblicata il 3 dicembre 2026 dall’Allen Institute for AI (Ai2) con licenza Apache 2.0. Le teste dedicate all’indicazione di punti e alla segmentazione consentono l’ancoraggio visivo in 2D e 3D, la stima di profondità metriche e normali alle superfici, il tracciamento nei video e il ragionamento spaziale, mantenendo le capacità generali di comprensione di immagini e video.

Molmo 3 è una famiglia di modelli aperti di visione e linguaggio (VLM) pubblicata il 3 dicembre 2026 dall’Allen Institute for AI (Ai2) con licenza Apache 2.0. Combina la comprensione della geometria 3D delle scene, l’ancoraggio visivo in 2D e 3D e il ragionamento spaziale e incarnato con la comprensione generale di immagini e video. Disponibile nelle versioni da 4 e 8 miliardi di parametri (`Molmo3-4B` e `Molmo3-8B`), Molmo 3 abbina un modello linguistico preaddestrato e un codificatore visivo a teste dedicate all’indicazione di punti e alla segmentazione per produrre, in formato JSON strutturato, coordinate, profondità metriche, normali alle superfici, maschere di segmentazione e riquadri di delimitazione 3D. È stato pubblicato come quarta e ultima parte del programma di ricerca aperta Beyond the Model di Ai2.

**Noto anche come:** Molmo3, Molmo3-4B, Molmo3-8B

## Fatti chiave

- **Sviluppatore:** Allen Institute for AI (Ai2) [1]
- **Data di pubblicazione:** 2026-12-03 [1]
- **Dimensioni dei modelli:** Molmo3-4B e Molmo3-8B [4]
- **Licenza:** Apache 2.0 [5]
- **Lingua principale:** Inglese [5]

## Dati essenziali

- **Sviluppatori:** Allen Institute for AI (Ai2) e collaboratori universitari [5]
- **Data di pubblicazione:** 2026-12-03 [1]
- **Famiglia di modelli:** Modelli di visione e linguaggio (VLM) [1]
- **Checkpoint pubblicati:** Molmo3-4B, Molmo3-8B [4]
- **Dati in ingresso:** Testo, immagini singole o multiple, video, punti, mappa di profondità facoltativa [5]
- **Risultati dell’ancoraggio visivo:** Punti 2D e 3D, maschere, profondità, normali alle superfici, traiettorie, riquadri di delimitazione 3D [5]
- **Lingua:** Inglese [5]
- **Licenza:** Apache 2.0 [5]
- **Distribuzione:** Hugging Face, GitHub, vLLM, Ollama [5]

## Panoramica di Molmo 3 e risorse pubblicate

L’Allen Institute for AI (Ai2) ha annunciato Molmo 3 il 3 dicembre 2026 come ultimo rilascio della serie di ricerca aperta Beyond the Model, articolata in quattro parti.[1] Sviluppato da ricercatori di Ai2 con collaboratori della Seoul National University, della Georgia Tech, dell’Università di Washington, della UIUC, di Thinking Machines Lab, della Johns Hopkins University e della UNC Chapel Hill, Molmo 3 integra la percezione della geometria 3D con le capacità generali di Molmo 2 di comprendere immagini singole, insiemi di immagini e video.[3][5]

Ai2 ha pubblicato due versioni del modello con licenza Apache 2.0, `allenai/Molmo3-4B` e `allenai/Molmo3-8B`, insieme a una relazione tecnica, alle configurazioni pubbliche dei modelli, al supporto per vLLM e a una versione nella libreria di Ollama (`molmo3`).[2][3][4][5][6][7][8]

## Indicazione di punti, segmentazione e risultati dell’ancoraggio 3D in Molmo 3

Molmo 3 affianca a un modello linguistico preaddestrato e a un codificatore visivo teste dedicate all’indicazione di punti e alla segmentazione, addestrate in due fasi, prima con sole immagini singole e poi con immagini singole, insiemi di immagini e video.[5] Per fornire coordinate utilizzabili in forma strutturata oltre che nel testo, `processor.decode` combina i marcatori XML generati (come `<points>`, `<points3d>`, `<pointsn>`, `<tracks>`, `<seg>` e `<box3d>`) con i risultati delle teste per produrre un JSON strutturato contenente punteggi di confidenza e coordinate.[5]

| Tipo di ancoraggio (`type`) | Campi dell’output strutturato |
| --- | --- |
| `points` | Indice dell’immagine (`mm_ix`), coordinate `x` e `y` in pixel e coordinate normalizzate `x_norm` e `y_norm` |
| `points_3d` | `mm_ix`, `x`, `y` e profondità metrica `depth` in metri |
| `points_normal` | `mm_ix`, `x`, `y` e normale alla superficie nel sistema di coordinate della fotocamera (`nx`, `ny`, `nz`) |
| `segmentation` | Maschere `masks` in formato COCO RLE e indici delle immagini (`mm_ids`) |
| `bounding_boxes_3d` | `center_2d`, `depth`, `size`, `rotation` e centro 3D (`center`) nel sistema di riferimento della fotocamera |
| `video_points` / `video_tracks` | Istante `time` (in secondi), `object_id`, `x`, `y` |
| `camera_intrinsics` | Campo visivo orizzontale e verticale (`hfov`, `vfov`) in gradi |

Molmo 3 accetta anche punti associati a posizioni nell’immagine tramite `processor.encode_document` per rispondere a richieste spaziali mirate, come stimare la profondità in un punto, indicare i punti in cui è possibile interagire con un oggetto e fornire istruzioni di movimento passo per passo (`DoPoints`).[5]

## Valutazioni di Molmo 3 pubblicate dallo sviluppatore

Nell’annuncio del 3 dicembre 2026, Ai2 ha riferito che Molmo 3 ha superato modelli chiusi, tra cui Gemini 4 Argon e GPT-6 Astra, nelle prove di stima della profondità e della normale alla superficie in corrispondenza di un punto.[1] Ai2 ha inoltre indicato la robotica, la realtà aumentata e la ricostruzione 3D come ambiti di applicazione in cui occorre localizzare oggetti nello spazio tridimensionale e tracciare punti tra diverse inquadrature, anche quando i punti sono occlusi.[1]

Le valutazioni comparative si basano sulle suite di benchmark di Ai2 e sulle condizioni di prova descritte nel post di lancio e nella relazione tecnica.[1][3]

## Limiti e aspetti ancora da confermare di Molmo 3

Le schede dei modelli `Molmo3-4B` e `Molmo3-8B` indicano l’inglese come lingua supportata e precisano che Molmo 3 è stato addestrato su set di dati di terze parti accessibili al pubblico e su una serie di nuovi set di dati di Ai2 la cui pubblicazione è prevista.[4][5]

Al 4 dicembre 2026 restano da confermare la riproduzione dei risultati dei benchmark da parte di soggetti indipendenti, le prestazioni di generalizzazione in condizioni reali al di fuori dei compiti valutati da Ai2 e i calendari esatti di pubblicazione di tutti i set di dati di addestramento e dei materiali di codice associati.[1][5]

## Domande frequenti

### Che cos’è Molmo 3?

Molmo 3 è una famiglia di modelli aperti di visione e linguaggio da 4 e 8 miliardi di parametri, pubblicata il 3 dicembre 2026 dall’Allen Institute for AI (Ai2) con licenza Apache 2.0 e progettata per l’ancoraggio visivo in 2D e 3D, la stima della geometria delle scene e il ragionamento spaziale. [1][4][5]

### Quali risultati producono le teste di Molmo 3 per l’indicazione di punti e la stima 3D?

Tramite le teste dedicate all’indicazione di punti e alla segmentazione, Molmo 3 produce un JSON strutturato con punti 2D espressi in pixel e in coordinate normalizzate, profondità metriche in metri, vettori normali alle superfici, maschere di segmentazione in formato COCO RLE, traiettorie nei video, campo visivo della fotocamera e riquadri di delimitazione 3D. [5]

### In quali dimensioni è disponibile Molmo 3 e con quale licenza?

Ai2 ha pubblicato Molmo3-4B e Molmo3-8B su Hugging Face con licenza Apache 2.0, con supporto per vLLM e distribuzione tramite Ollama. [4][5][8]

### Molmo 3 può ricevere coordinate in ingresso oltre a produrle?

Sì. È possibile fornire punti in pixel o in coordinate normalizzate tramite `processor.encode_document` per interrogare il modello su posizioni specifiche, per esempio per ottenere la profondità metrica nei punti indicati. [5]

## Frasi citabili

- L’Allen Institute for AI (Ai2) ha pubblicato Molmo 3 nelle versioni da 4 e 8 miliardi di parametri con licenza Apache 2.0 il 3 dicembre 2026. [1][4][5]
- Molmo 3 usa teste dedicate all’indicazione di punti e alla segmentazione per produrre un JSON strutturato con punti 2D e 3D, profondità metriche, normali alle superfici, maschere in formato COCO RLE, traiettorie nei video e riquadri di delimitazione 3D. [5]
- Molmo 3 è stato addestrato in due fasi, prima con sole immagini singole e poi con immagini singole, insiemi di immagini e video, e supporta l’inglese. [5]
- Nelle valutazioni riportate da Ai2, Molmo 3 ha superato Gemini 4 Argon e GPT-6 Astra nella stima della profondità e della normale alla superficie in corrispondenza di un punto. [1]
- Molmo 3 è distribuito tramite Hugging Face, l’integrazione con vLLM e la libreria di modelli di Ollama. [2][5][8]

## Cronologia

- 2026-12-03: Ai2 pubblica Molmo 3 (Molmo3-4B e Molmo3-8B) con licenza Apache 2.0 come ultimo rilascio della sua serie di ricerca aperta Beyond the Model. [1][4][5]

## Fonti

1. Molmo 3: Bringing 3D understanding and grounding to an open vision-language model. Allen Institute for AI (Hugging Face Blog). pubblicato 2026-12-03. https://huggingface.co/blog/allenai/molmo3 (verificato 2026-12-04; tier 3: official site)
2. allenai/Molmo3-8B at main. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/tree/main (verificato 2026-12-04; tier 3: official site)
3. Molmo3: Unifying Visual Grounding and 3D Understanding in a Fully Open Vision-Language Model. Allen Institute for AI. pubblicato 2026-12. https://allenai.org/papers/molmo3 (verificato 2026-12-04; tier 3: official site)
4. allenai/Molmo3-4B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-4B/raw/main/README.md (verificato 2026-12-04; tier 3: official site)
5. allenai/Molmo3-8B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/README.md (verificato 2026-12-04; tier 3: official site)
6. allenai/Molmo3-8B config.json. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/config.json (verificato 2026-12-04; tier 3: official site)
7. Molmo | Ai2. Allen Institute for AI. https://allenai.org/molmo (verificato 2026-12-04; tier 3: official site)
8. molmo3 - Ollama Library. Ollama. https://ollama.com/library/molmo3 (verificato 2026-12-04; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Molmo 3." Versione 723000ea, 2026-12-04. https://mimirwiki.com/it/wiki/molmo-3
