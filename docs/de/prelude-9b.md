---
title: "Prelude 9B"
subtitle: "Mehrsprachiges Open-Source-Basissprachmodell des OpenEuroLLM-Konsortiums mit 9 Milliarden Parametern"
canonical_url: https://mimirwiki.com/de/wiki/prelude-9b
language: de
page_class: entity
revision_sha256: 9f02c86d9cd9ed0ffe67a8bab9620c612200638586de47f1a972d05bd33c92d9
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/de/wiki/prelude-9b.md
  txt: https://mimirwiki.com/de/wiki/prelude-9b.txt
  json: https://mimirwiki.com/de/wiki/prelude-9b.json
  jsonld: https://mimirwiki.com/de/wiki/prelude-9b.jsonld
translations:
  en: https://mimirwiki.com/wiki/prelude-9b
  ko: https://mimirwiki.com/ko/wiki/prelude-9b
  ja: https://mimirwiki.com/ja/wiki/prelude-9b
  zh: https://mimirwiki.com/zh/wiki/prelude-9b
  es: https://mimirwiki.com/es/wiki/prelude-9b
  fr: https://mimirwiki.com/fr/wiki/prelude-9b
  pt: https://mimirwiki.com/pt/wiki/prelude-9b
  ru: https://mimirwiki.com/ru/wiki/prelude-9b
  it: https://mimirwiki.com/it/wiki/prelude-9b
  hi: https://mimirwiki.com/hi/wiki/prelude-9b
  ar: https://mimirwiki.com/ar/wiki/prelude-9b
---

# Prelude 9B

> Prelude 9B ist ein dichtes Open-Source-Basissprachmodell des OpenEuroLLM-Konsortiums mit 9,095 Milliarden Parametern und Apache-2.0-Lizenz. Es wurde auf dem CINECA-Supercomputer Leonardo mit rund 10 Billionen Tokens in 35 Sprachen mit europäischem Schwerpunkt trainiert. Checkpoints, Trainingsdaten, Konfigurationen und Evaluierungsergebnisse stehen als Grundlage für weiteres Fine-Tuning bereit.

Prelude 9B ist ein dichtes, rein textbasiertes Basissprachmodell mit 9,095 Milliarden Parametern, das das von der EU kofinanzierte OpenEuroLLM-Konsortium unter der Apache-2.0-Lizenz veröffentlicht hat. Das Modell orientiert sich eng an der Decoder-only-Transformer-Architektur von Qwen3, trug intern den Codenamen „baby“ und wurde mit rund 10 Billionen Tokens auf 1.024 GPUs des CINECA-Supercomputers Leonardo trainiert. Es ist als Forschungsgrundlage für anschließendes Fine-Tuning konzipiert und nicht als Chat-Assistent. Die Veröffentlichung umfasst Modell-Checkpoints, Trainingsdaten aus der Warmup- und Stabilphase, Code zum Packen der Trainingsdaten, Trainingsprotokolle und Benchmark-Ergebnisse.

**Auch bekannt als:** Prelude 9B base, openeurollm/prelude-base, OpenEuroLLM Prelude

## Wichtige Fakten

- **Entwickler:** OpenEuroLLM-Konsortium [1]
- **Parameter:** 9,095 Milliarden (dichtes Modell) [4]
- **Trainingstokens:** Rund 10 Billionen [1]
- **Kontextlänge:** Mit 4.000 Tokens trainiert, auf 256.000 Tokens erweitert [1]
- **Lizenz:** Apache 2.0 [2]

## Grunddaten

- **Entwickler:** OpenEuroLLM-Konsortium (EU-Fördernummer 101195233) [1]
- **Modelltyp:** Dichter autoregressiver Decoder-only-Transformer [2]
- **Parameter:** 9,095 Milliarden [4]
- **Architekturgrundlage:** Qwen3 (36 Schichten, interne Dimension 4.096) [2]
- **Tokenizer:** SentencePiece-BPE mit 256k (262.145 Vokabulareinträge) [2]
- **Trainingshardware:** 256 Rechenknoten mit 1.024 GPUs, Leonardo (CINECA) [2]
- **Datenaufbereitung:** EuroHPC-Supercomputer LUMI [3]
- **Sprachen:** 35 in der Datenanalyse (36 Zielsprachen) [4]
- **Wissensstand:** Ende 2025 [1]
- **Lizenz:** Apache 2.0 [2]

## Architektur und Trainingskonfiguration von Prelude 9B

Prelude 9B ist ein dichter, rein textbasierter autoregressiver Transformer mit 9,095 Milliarden Parametern. Er folgt eng der Qwen3-Architektur und verwendet getrennte Eingabe- und Ausgabe-Embeddings.[2][4] Das Modell hat 36 Schichten, eine interne Dimension von 4.096, eine interne Dimension von 12.288 in den SwiGLU-Feedforward-Blöcken und 32 Attention-Köpfe mit 8 Key-Value-Gruppen und einer Dimension von 128 pro Kopf. Es verwendet RoPE-Positions-Embeddings mit einer Basis von 100.000, RMSNorm mit QK-Norm und BF16-Präzision.[2]

OpenEuroLLM trainierte einen eigenen, auf europäische Sprachen zugeschnittenen SentencePiece-BPE-Tokenizer mit einem 256k-Vokabular (262.145 Tokens, auf 262.272 aufgefüllt). Eine Variante mit 128k/131k ist ebenfalls verfügbar.[1][2] Das Training lief über 1.192.093 Iterationen auf 256 Rechenknoten mit insgesamt 1.024 GPUs des CINECA-Supercomputers Leonardo und umfasste rund 10 Billionen Tokens. Der Lernratenplan nach dem Warmup-Stable-Decay-Verfahren (WSD) bestand aus einer Warmup- und Stabilphase mit 8 Billionen Tokens und einer Annealing-Phase mit 2 Billionen Tokens. Anschließend wurde das Kontextfenster von 4.000 auf 256.000 Tokens erweitert.[1][2][3]

## Trainingsdaten und europäische Sprachen in Prelude 9B

Der Trainingskorpus von Prelude 9B wurde auf dem EuroHPC-Supercomputer LUMI aufbereitet. Dabei wurden Überschneidungen mit Benchmark-Daten entfernt und personenbezogene Informationen (Personally Identifiable Information, PII) maskiert.[3] Die interaktive Datenanalyse von OpenEuroLLM dokumentiert 9,79 Billionen Tokens (9.786.924.145.585) in den veröffentlichten Trainingsdaten, verteilt auf 11 Datensatzfamilien und 35 Sprachgruppen. Die Projektübersicht nennt 36 europäische Zielsprachen, während die Modellkarte 41 Codes für Sprachen und Schriftsysteme aufführt.[2][4][5]

| Datensatzfamilie | Veröffentlichte Tokens | Anteil |
| --- | --- | --- |
| `dclm-1.0` | 3,49 Billionen | 35,7 % |
| `nemotron-cc-1.0` | 2,50 Billionen | 25,6 % |
| `finepdfs-1.0.0` | 1,31 Billionen | 13,3 % |
| `hplt-3.0` | 979,7 Milliarden | 10,0 % |
| `nemotron-cc-tower+-0.1` | 455,8 Milliarden | 4,7 % |
| `nemotron-cc-opus-1.1` | 354,7 Milliarden | 3,6 % |
| `finepdfs-edu-1.0.0` | 284,2 Milliarden | 2,9 % |
| `starcoder-0.0.0` | 276,9 Milliarden | 2,8 % |
| `olmo-mix-1124` / `megamath` / `finemath` | zusammen 133,8 Milliarden | 1,4 % |

Insgesamt entfallen rund 80 % der Trainingsdaten auf englischsprachige Texte, mathematische Inhalte und Programmcode. Die übrigen 20 % verteilen sich auf die anderen europäischen Sprachen.[1][2]

## Öffentlich verfügbare Materialien und Benchmark-Ergebnisse des Konsortiums

OpenEuroLLM veröffentlichte Prelude 9B unter der Apache-2.0-Lizenz zusammen mit den Modellzweigen `pre-anneal` und `post-anneal`, den alle 2.400 Iterationen gespeicherten Zwischen-Checkpoints, der Trainingsdatensammlung `baby` aus der Warmup- und Stabilphase, dem Repository `training-data-packer` zum Packen der Trainingsdaten, Protokollen in Weights & Biases und Evaluierungsergebnissen.[1][2][6][8][9] Nach Angaben des Konsortiums wird die für das Annealing und die Kontexterweiterung verwendete Datensammlung `flag` noch gepackt. Ihre Veröffentlichung ist für Dezember 2026 vorgesehen.[1][3]

Auf dem Evaluierungsdashboard von OpenEuroLLM erreicht `Prelude-base 9B` über sieben mehrsprachige Benchmark-Gruppen, die um Überschneidungen mit den Trainingsdaten bereinigt wurden, im Mittel 0,67 auf einer Skala von 0 bis 1 (ARC Challenge MT 0,48, Belebele 0,87, Global MMLU 0,66, INCLUDE 0,62, MultiBLiMP 0,94, XCSQA 0,44 und xHellaSwag 0,65). Für Apertus 8B gibt das Konsortium einen Mittelwert von 0,63 an, für EuroLLM 9B 0,58, für Llama 3.1 8B 0,59 und für Qwen3.5 9B 0,67.[7] OpenEuroLLM veröffentlicht außerdem eigene Testsammlungen für Englisch, Deutsch, Norwegisch (NorEval) und Finnisch (FIN-bench) und gibt an, dass Prelude mit `transformers`, `vLLM` und `SGLang` kompatibel ist.[1][2][7]

## Einschränkungen und ausstehende Veröffentlichungen von Prelude 9B

Nach Angaben von OpenEuroLLM ist Prelude 9B ein ausschließlich auf die Vorhersage des nächsten Tokens vortrainiertes Basismodell, das weder durch Instruction-Tuning noch durch Alignment oder Sicherheitsfilter angepasst wurde.[1] Das Modell verfügt weder über ein antrainiertes Verhalten zur Ablehnung von Anfragen noch über Dialogoptimierung, Echtzeitzugriff oder die Fähigkeit zur Werkzeugnutzung. Sein Wissensstand reicht bis Ende 2025. Ohne weiteres Fine-Tuning und Sicherheitsmaßnahmen sollte es weder direkt als Chatbot noch für Entscheidungen mit schwerwiegenden Folgen eingesetzt werden.[1]

Mit Stand vom 4. Dezember 2026 ist eine per Instruction-Tuning angepasste Modellvariante (`prelude-instruct`) als in Arbeit aufgeführt. Auf der Projektseite ist zudem ein dichtes Modell mit 32 Milliarden Parametern angekündigt.[1][4] Da die Ankündigungsseite des Konsortiums kein eigenes Veröffentlichungsdatum nennt, bleiben die Veröffentlichungstermine für `prelude-instruct`, der Abschluss der noch ausstehenden Datenveröffentlichungen zum Annealing und zur Kontexterweiterung sowie unabhängige Reproduktionen der Benchmark-Ergebnisse durch Dritte unbestätigt.[1][3]

## Häufig gestellte Fragen

### Was ist Prelude 9B?

Prelude 9B ist das erste offizielle Open-Source-Basissprachmodell des von der EU kofinanzierten OpenEuroLLM-Konsortiums. Es ist ein dichtes, rein textbasiertes Modell mit 9,095 Milliarden Parametern und wurde unter der Apache-2.0-Lizenz veröffentlicht. [1][2][4]

### Kann Prelude 9B direkt als Chatbot eingesetzt werden?

Nein. OpenEuroLLM weist darauf hin, dass Prelude 9B ein vortrainiertes Basismodell ohne Instruction-Tuning, Alignment und Sicherheitsfilter ist. Das Konsortium empfiehlt weiteres Fine-Tuning und Sicherheitsmaßnahmen vor dem Einsatz in Anwendungen mit Nutzerkontakt. [1]

### Wie viele Sprachen und Tokens wurden für das Training von Prelude 9B verwendet?

Prelude 9B wurde mit rund 10 Billionen Tokens trainiert, davon 8 Billionen in der Warmup- und Stabilphase und 2 Billionen in der Annealing-Phase. Rund 80 % entfielen auf englischsprachige Texte, mathematische Inhalte und Programmcode und 20 % auf andere europäische Sprachen. Die Datenanalyse erfasst 35 Sprachgruppen, die Projektübersicht nennt 36 Zielsprachen. [1][3][4][5]

### Welche Materialien sind bereits öffentlich und welche stehen noch aus?

Das Basismodell, die Checkpoints vor und nach dem Annealing, die Zwischen-Checkpoints, die Daten der Warmup- und Stabilphase, der Code zum Packen der Trainingsdaten und die Evaluierungsergebnisse sind unter Apache 2.0 öffentlich verfügbar. Die Datensammlung `flag` für das Annealing und die Kontexterweiterung sowie `prelude-instruct` sind angekündigt. [1][3][8][9]

## Zitierfähige Sätze

- Prelude 9B ist ein dichter Decoder-only-Transformer mit 9,095 Milliarden Parametern, der der Qwen3-Architektur folgt und unter Apache 2.0 lizenziert ist. [2][4]
- OpenEuroLLM trainierte Prelude 9B auf 256 Rechenknoten mit 1.024 GPUs des CINECA-Supercomputers Leonardo mit insgesamt rund 10 Billionen Tokens. [1][2]
- Prelude 9B wurde mit einer Kontextlänge von 4.000 Tokens trainiert und anschließend auf eine Kontextlänge von 256.000 Tokens erweitert. [1][2]
- Die Analyse der Vortrainingsdaten von OpenEuroLLM weist 9,79 Billionen veröffentlichte Tokens aus 11 Datensatzfamilien und 35 Sprachen aus. Rund 80 % entfallen auf englischsprachige Texte, mathematische Inhalte und Programmcode. [1][5]
- Prelude-base 9B erreicht in den sieben mehrsprachigen Benchmark-Gruppen von OpenEuroLLM, die um Überschneidungen mit den Trainingsdaten bereinigt wurden, einen Mittelwert von 0,67. [7]

## Zeitleiste

- 2025-12: Zeitlicher Stichtag für die Vortrainingsdaten von Prelude 9B (Ende 2025). [1]
- 2026-12: OpenEuroLLM veröffentlicht die Gewichte des Basismodells Prelude 9B, die Checkpoints vor und nach dem Annealing, die Daten der Warmup- und Stabilphase sowie die Evaluierungsergebnisse. Die Veröffentlichung der Datensammlung `flag` ist für Dezember 2026 vorgesehen. [1][3][8][9]

## Quellen

1. Prelude 9B: the first open model from OpenEuroLLM | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/blog/prelude-announcement (geprüft 2026-12-04; tier 3: official site)
2. openeurollm/prelude-base model card (README.md). OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/raw/main/README.md (geprüft 2026-12-04; tier 3: official site)
3. OpenEuroLLM Training Data Collection for Prelude 9B. OpenEuroLLM (GitHub). https://raw.githubusercontent.com/OpenEuroLLM/training-data-collection/main/baby/README.md (geprüft 2026-12-04; tier 3: official site)
4. Prelude 9B | OpenEuroLLM. OpenEuroLLM. https://www.openeurollm.eu/prelude (geprüft 2026-12-04; tier 3: official site)
5. Prelude release analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/data/collection (geprüft 2026-12-04; tier 3: official site)
6. OpenEuroLLM/training-data-packer. OpenEuroLLM (GitHub). https://github.com/OpenEuroLLM/training-data-packer/ (geprüft 2026-12-04; tier 3: official site)
7. Prelude benchmark analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/evals/base (geprüft 2026-12-04; tier 3: official site)
8. openeurollm/prelude-base at pre-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/pre-anneal (geprüft 2026-12-04; tier 3: official site)
9. openeurollm/prelude-base at post-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/post-anneal (geprüft 2026-12-04; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Prelude 9B." Version 9f02c86d, 2026-12-04. https://mimirwiki.com/de/wiki/prelude-9b
