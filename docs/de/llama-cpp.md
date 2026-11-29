---
title: "llama.cpp"
subtitle: "Open-Source-Inferenz-Engine in C/C++, gepflegt von ggml-org, zum lokalen Ausführen großer Sprachmodelle auf CPU- und GPU-Hardware"
canonical_url: https://mimirwiki.com/de/wiki/llama-cpp
language: de
page_class: entity
revision_sha256: 7da0b75c1793485cbff0e28859bd8f261a049932ad788846700f0b27a9dee54f
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/llama-cpp.md
  txt: https://mimirwiki.com/de/wiki/llama-cpp.txt
  json: https://mimirwiki.com/de/wiki/llama-cpp.json
  jsonld: https://mimirwiki.com/de/wiki/llama-cpp.jsonld
translations:
  en: https://mimirwiki.com/wiki/llama-cpp
  ko: https://mimirwiki.com/ko/wiki/llama-cpp
  ja: https://mimirwiki.com/ja/wiki/llama-cpp
  zh: https://mimirwiki.com/zh/wiki/llama-cpp
  es: https://mimirwiki.com/es/wiki/llama-cpp
  fr: https://mimirwiki.com/fr/wiki/llama-cpp
  pt: https://mimirwiki.com/pt/wiki/llama-cpp
  ru: https://mimirwiki.com/ru/wiki/llama-cpp
  it: https://mimirwiki.com/it/wiki/llama-cpp
  hi: https://mimirwiki.com/hi/wiki/llama-cpp
  ar: https://mimirwiki.com/ar/wiki/llama-cpp
---

# llama.cpp

> llama.cpp ist eine Open-Source-Inferenz-Engine in C/C++, gepflegt von ggml-org, zum lokalen Ausführen großer Sprachmodelle auf Consumer- und Workstation-Hardware. Am 26. November 2026 veröffentlichte ggml-org auf Hugging Face ein Benchmark-Dashboard für AMD Ryzen und Radeon, das PP512-Prompt-Verarbeitung und TG128-Token-Generierung getrennt misst, jeweils ab Kontexttiefe null, über Modelle, Builds und Quantisierungen hinweg.

llama.cpp ist eine Open-Source-Inferenz-Engine in C und C++, die unter ggml-org entwickelt wird und das lokale Ausführen großer Sprachmodelle auf Privatrechnern, Workstations und GPUs ermöglicht. Sie umfasst das Dienstprogramm `llama-bench` für standardisierte Durchsatzmessungen und bildet die Grundlage für vorkompilierte lokale Installationen, die über `llama-install.sh` verteilt werden, sowie für die separate Llama-Desktopanwendung. Am 26. November 2026 startete ggml-org ein öffentliches Benchmark-Dashboard für AMD Ryzen- und Radeon-Hardware auf Hugging Face, das den Durchsatz bei der Prompt-Verarbeitung (PP512) und bei der Token-Generierung (TG128) getrennt über Modelle, Builds und Quantisierungen hinweg erfasst.

**Auch bekannt als:** llama.cpp, 라마닷시피피

## Wichtige Fakten

- **Maintainer / Repository:** ggml-org (github.com/ggml-org/llama.cpp) (Stand 2026-11-28) [3]
- **Implementierungssprache:** C / C++ (Stand 2026-11-28) [3]
- **Start des AMD-Benchmark-Dashboards:** 26. November 2026 (Radeon 8060S gfx1151 und Radeon AI Pro R9700S gfx1201) (Stand 2026-11-26) [1]
- **Zentrale Benchmark-Metriken:** PP512 (512 Eingabe-Token, keine Generierung) und TG128 (128 Ausgabe-Token, Tiefe 0) (Stand 2026-11-26) [1]

## Grunddaten

- **Softwaretyp:** Open-Source-Inferenz-Engine für lokale LLMs [3]
- **Organisation:** ggml-org [3]
- **Programmiersprachen:** C und C++ [3]
- **Benchmark-Werkzeug:** llama-bench [4]
- **AMD-Dashboard-Hardware (Nov. 2026):** Radeon 8060S (gfx1151) und Radeon AI Pro R9700S (gfx1201) [1]
- **Verwandte Desktopanwendung:** Llama-App (verteilt über llama-install.sh) [6]

## Architektur von llama.cpp und lokales Inferenz-Ökosystem

llama.cpp ist ein Open-Source-Projekt in C/C++ unter `ggml-org`, das die Inferenz großer Sprachmodelle auf lokaler Hardware ermöglicht, ohne auf Cloud-APIs angewiesen zu sein.[3] Neben der Inferenz-Engine pflegt das Repository `llama-bench` für reproduzierbare Benchmarks über die Kommandozeile, über Quantisierungsformate und Hardware-Backends hinweg.[4] Vorkompilierte Binärdateien werden über `llama-install.sh` paketiert, das auch der separaten lokalen Desktopanwendung `llama.app` zugrunde liegt.[1][6]

## Getrennte Messung von PP512-Prompt-Verarbeitung und TG128-Token-Generierung

Am 26. November 2026 veröffentlichte ggml-org das llama.cpp x AMD Benchmark Dashboard auf Hugging Face Spaces, um die lokale Inferenzleistung auf AMD Ryzen- und Radeon-Hardware über die Zeit zu verfolgen. Zunächst umfasste es Radeon 8060S (`gfx1151`) und Radeon AI Pro R9700S (`gfx1201`).[1][2] Anstatt die Leistung in einem einzigen Wert zusammenzufassen, weist das Dashboard zwei getrennte Arbeitslasten in Tokens pro Sekunde (mittlerer Durchsatz, `avg_ts`) aus, beide beginnend bei Kontexttiefe null (`n_depth=0`):[1]

| Benchmark-Metrik | Gemessene Arbeitslast | Startende Kontexttiefe | Was sie anzeigt |
| --- | --- | --- | --- |
| PP512 | Verarbeitung von 512 Eingabe-Token ohne Textgenerierung | 0 (`n_depth=0`) | Geschwindigkeit der Prompt-Verarbeitung (Prefill) |
| TG128 | Generierung von 128 Ausgabe-Token ohne vorhandenen Kontext | 0 (`n_depth=0`) | Geschwindigkeit der autoregressiven Dekodierung |
| Reiter „Context scaling“ | Token-Generierungsdurchsatz bei wachsender Kontextlänge | Wachsender Kontext | Auswirkung der Speicherbandbreite bei längerem Kontext |

Nutzer können Ergebnisse nach Hardware, Modell, llama.cpp-Build und Quantisierungsformat filtern.[1][2]

## Öffentliche wöchentliche Benchmark-Workflows

ggml-org veröffentlicht sowohl die zugrunde liegenden Benchmark-Ergebnisse als auch die automatisierten GitHub-Actions-Workflows (etwa `bench-gfx1151.yml` in `llama-install.sh`), die wöchentlich gegen vorkompilierte Binärdateien mit `llama-bench` laufen.[1][5] Die öffentlichen Workflows ermöglichen es Entwicklern, nachzuvollziehen, wie sich Updates an Kerneln, Builds und Modellen im Zeitverlauf auf den lokalen AMD-Inferenzdurchsatz auswirken.[1]

## Grenzen der Benchmark-Werte Stand November 2026

Stand 28. November 2026 spiegeln die Durchsatzwerte des AMD-Dashboards kontrollierte Testkonfigurationen mit Tiefe null und Kontextskalierung auf bestimmter Referenzhardware wider, nicht eine garantierte Geschwindigkeit auf dem Gerät eines einzelnen Nutzers oder in einer realen Anwendung.[1] Zudem misst der Durchsatz in Tokens pro Sekunde nur die Ausführungsgeschwindigkeit und kann die Genauigkeit oder Qualität der Antworten eines Modells nicht bewerten.[1][4]

## Häufig gestellte Fragen

### Was ist llama.cpp?

llama.cpp ist eine Open-Source-Inferenz-Engine in C/C++, gepflegt von ggml-org, zum lokalen Ausführen großer Sprachmodelle auf CPUs und GPUs von Consumer- und Workstation-Rechnern. [3]

### Wie werden Geschwindigkeiten für Prompt-Verarbeitung und Antwortgenerierung getrennt gemessen?

Im AMD-Benchmark-Dashboard von ggml-org vom 26. November 2026 misst PP512 die Verarbeitung von 512 Eingabe-Token ohne Generierung, während TG128 die Generierung von 128 Ausgabe-Token ohne vorherigen Kontext misst. Beide beginnen bei Kontexttiefe null und melden den mittleren Durchsatz in Tokens pro Sekunde. Ein separater Reiter „Context scaling“ verfolgt die Generierungsgeschwindigkeit bei wachsendem Kontext. [1][2]

### Welche AMD-GPUs waren beim Start des Benchmark-Dashboards enthalten?

Die ersten Hardware-Auswahlen im Hugging-Face-Dashboard sind AMD Radeon 8060S (gfx1151) und Radeon AI Pro R9700S (gfx1201), die wöchentlich über öffentliche GitHub-Workflows getestet werden. [1][5]

### Bedeuten höhere Tokens-pro-Sekunde-Werte eine bessere Antwortqualität?

Nein. PP512 und TG128 messen den Ausführungsdurchsatz unter bestimmten Hardware-, Build- und Quantisierungseinstellungen. Sie messen weder die Genauigkeit der Schlussfolgerungen eines Modells noch die Qualität seiner Ausgaben. [1][4]

## Zitierfähige Sätze

- Am 26. November 2026 startete ggml-org das llama.cpp x AMD Benchmark Dashboard auf Hugging Face, das Radeon 8060S (gfx1151) und Radeon AI Pro R9700S (gfx1201) abdeckt. [1][2]
- Das AMD-Benchmark-Dashboard trennt PP512 (Verarbeitung von 512 Eingabe-Token ohne Generierung) und TG128 (Generierung von 128 Token ohne vorherigen Kontext), wobei beide bei Kontexttiefe null beginnen. [1]
- ggml-org betreibt wöchentliche öffentliche Benchmark-Workflows auf vorkompilierten Binärdateien, die über llama-install.sh verteilt werden, dem Installationsprojekt hinter llama.app. [1][5][6]
- llama.cpp wird unter ggml-org in C und C++ entwickelt und enthält das Benchmark-Dienstprogramm llama-bench. [3][4]

## Zeitleiste

- 2026-11-26: ggml-org startet das öffentliche llama.cpp x AMD Benchmark Dashboard auf Hugging Face für AMD Ryzen- und Radeon-Hardware. [1][2]

## Quellen

1. Introducing the llama.cpp benchmark dashboard for AMD Ryzen and Radeon hardware. ggml-org (Hugging Face Blog). veröffentlicht 2026-11-26. https://huggingface.co/blog/ggml-org/llamacpp-amd-bench (geprüft 2026-11-28; tier 2: academic or news)
2. llama.cpp x AMD Performance Explorer. ggml-org (Hugging Face Spaces). https://ggml-org-llamacpp-amd-bench.static.hf.space/index.html (geprüft 2026-11-28; tier 2: academic or news)
3. ggml-org/llama.cpp: LLM inference in C/C++. GitHub (ggml-org). https://github.com/ggml-org/llama.cpp (geprüft 2026-11-28; tier 2: academic or news)
4. llama-bench README. ggml-org (GitHub). https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/llama-bench/README.md (geprüft 2026-11-28; tier 2: academic or news)
5. bench-gfx1151.yml Benchmark Workflow. ggml-org (GitHub). https://github.com/ggml-org/llama-install.sh/blob/master/.github/workflows/bench-gfx1151.yml (geprüft 2026-11-28; tier 2: academic or news)
6. Llama - Your AI, on your computer. ggml-org / Llama. https://llama.app/ (geprüft 2026-11-28; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "llama.cpp." Version 7da0b75c, 2026-11-28. https://mimirwiki.com/de/wiki/llama-cpp
