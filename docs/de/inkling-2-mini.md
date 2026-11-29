---
title: "Inkling 2 Mini"
subtitle: "Open-Weight-Vision-Sprachmodell von Thinking Machines Lab mit Looped-Mixture-of-Experts-Architektur, konzipiert für die lokale Inferenz auf Laptops und Workstations"
canonical_url: https://mimirwiki.com/de/wiki/inkling-2-mini
language: de
page_class: entity
revision_sha256: 337c376004216c62ccb5c1def67d44f8537462c7ed7521954b59eaac5aca409b
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/inkling-2-mini.md
  txt: https://mimirwiki.com/de/wiki/inkling-2-mini.txt
  json: https://mimirwiki.com/de/wiki/inkling-2-mini.json
  jsonld: https://mimirwiki.com/de/wiki/inkling-2-mini.jsonld
translations:
  en: https://mimirwiki.com/wiki/inkling-2-mini
  ko: https://mimirwiki.com/ko/wiki/inkling-2-mini
  ja: https://mimirwiki.com/ja/wiki/inkling-2-mini
  zh: https://mimirwiki.com/zh/wiki/inkling-2-mini
  es: https://mimirwiki.com/es/wiki/inkling-2-mini
  fr: https://mimirwiki.com/fr/wiki/inkling-2-mini
  pt: https://mimirwiki.com/pt/wiki/inkling-2-mini
  ru: https://mimirwiki.com/ru/wiki/inkling-2-mini
  it: https://mimirwiki.com/it/wiki/inkling-2-mini
  hi: https://mimirwiki.com/hi/wiki/inkling-2-mini
  ar: https://mimirwiki.com/ar/wiki/inkling-2-mini
---

# Inkling 2 Mini

> Am 20. November 2026 unter der Apache-2.0-Lizenz veröffentlicht, ist Inkling 2 Mini (`thinkingmachines/Inkling-2-Mini`) ein Vision-Sprachmodell mit 26,4 Milliarden Parametern, Looped-MoE-Architektur und einem Kontextfenster von 1 Million Token. Es durchläuft pro Token seine 12 mittleren Schichten dreimal (48 logische Schichtbesuche, 3,4 Mrd. eindeutige aktive Parameter, 5,4 Mrd. effektive Aktivierungen) und wurde nativ in 4-Bit-NVFP4 und 8-Bit-MXFP8 trainiert (ca. 20 GB Speicherbedarf). Es läuft offline auf Consumer-Laptops und erreicht 48,2 % auf DeepSWE v1.1, 79,2 % auf SWE-bench Verified und 20,1 im Artificial Analysis Intelligence Index v5.0.

Inkling 2 Mini ist ein Open-Weight-Vision-Sprachmodell, das am 20. November 2026 von Thinking Machines Lab veröffentlicht wurde, einem Forschungsunternehmen für künstliche Intelligenz, das von der ehemaligen Chief Technology Officer von OpenAI, Mira Murati, geleitet wird. Das Modell basiert auf einer Looped-Mixture-of-Experts-(MoE)-Transformer-Architektur mit 24 Schichten und 26,4 Milliarden Gesamtparametern. Die mittleren 12 Schichten werden pro Token dreimal ausgeführt, was 48 effektive Schichtanwendungen und 5,4 Milliarden effektive Gewichtsaktivierungen pro Token ergibt, bei 3,4 Milliarden eindeutigen aktiven Parametern. Das Modell läuft lokal mit einem gemischt-präzisen Speicherbedarf (NVFP4/MXFP8) von etwa 20 GB und steht unter der Apache-2.0-Lizenz.

**Auch bekannt als:** Inkling 2 Mini, Thinking Machines Lab, Looped Transformer, Mixture-of-Experts, Open-Weight-KI, Lokales LLM

## Wichtige Fakten

- **Veröffentlichung & Lizenz:** 20. November 2026; Apache 2.0 (mit Acceptable Use Policy) [1]
- **Architektur:** Looped MoE mit 24 Schichten (48 Schichtbesuche; 8 von 128 SwiGLU-Experten werden pro Besuch geroutet) [2]
- **Parameteranzahl:** 26,4 Mrd. gesamt, 3,4 Mrd. eindeutig aktiv, 5,4 Mrd. effektive Aktivierungen pro Token [1]
- **Native Präzision & Speicherbedarf:** NVFP4 (erste 20 Schichten) + MXFP8 (letzte 4 Schichten); ca. 20 GB Checkpoint (17,5 GB als 4-Bit-GGUF) [3]
- **Benchmark-Highlights:** 48,2 % DeepSWE v1.1, 79,2 % SWE-bench Verified, 77,9 % SWE-bench Pro v2 Hard, 20,1 AAv5 [1]

## Grunddaten

- **Entwickler:** Thinking Machines Lab [1]
- **Veröffentlichungsdatum:** 20. November 2026 [1]
- **Modell-ID:** thinkingmachines/Inkling-2-Mini [2]
- **Forschungsbegleiter:** thinkingmachines/TML-d24-varloop-research (variable Anzahl von 1 bis 5 Schleifendurchläufen) [2]
- **Architektur:** Looped sparse Mixture-of-Experts-Transformer (24 physische / 48 logische Schichten) [2]
- **Parameter:** 26,4 Mrd. gesamt / 3,4 Mrd. eindeutig aktiv / 5,4 Mrd. effektive Gewichtsaktivierungen pro Token [1]
- **Kontextfenster:** 1.000.000 Token [5]
- **Modalitäten:** Text- und Bildeingabe; Textausgabe [5]
- **Numerische Präzision:** Nativ NVFP4 (Schichten 0-19) und MXFP8 (Schichten 20-23) [1]
- **Speicheranforderungen:** ca. 20 GB nativer Checkpoint (32 GB RAM/VRAM empfohlen; 17-18 GB für 4-Bit-GGUF) [5]
- **Preise der First-Party-API:** 0,15 $ / 1 Mio. Input; 0,50 $ / 1 Mio. Output; 0,015 $ / 1 Mio. Cache-Treffer (auf Tinker) [4]
- **Lizenz:** Apache 2.0 (ergänzt durch die Model Acceptable Use Policy) [5]

## Überblick und Looped-Mixture-of-Experts-Architektur

Thinking Machines Lab, ein Forschungsunternehmen für künstliche Intelligenz mit Sitz in San Francisco, das von der ehemaligen Chief Technology Officer von OpenAI, Mira Murati, gegründet und geleitet wird, veröffentlichte Inkling 2 Mini am 20. November 2026 als Open-Weight-Vision-Sprachmodell für lokale Laptops, Desktop-Workstations und autonome Coding-Agenten.[1][3] Das Modell leitet sich von der Hauptlinie der prädiktiven Skalierungsreihe von Thinking Machines ab und ist unterhalb des größeren Modells Inkling 2 Small positioniert. Inkling 2 Mini steht unter der Apache-2.0-Lizenz (ergänzt durch eine Model Acceptable Use Policy) und unterstützt multimodale Text- und Bildeingaben über ein Kontextfenster von 1 Million Token.[1][2][5]

Anstatt sich allein auf lange, extern ausgegebene Gedankenketten (Chain-of-Thought, CoT) oder größere Parameterzahlen zu verlassen, setzt Inkling 2 Mini auf ein Looped-Mixture-of-Experts-(MoE)-Transformer-Design.[1][2][3] Der Text-Decoder umfasst 24 physische Schichten mit einer verborgenen Dimension von 2.304 (die Hälfte der Breite von 4.608 bei Inkling 2 Small) und einer Zwischenbreite von 1.152 pro Experte. Pro Schichtbesuch wird jedes Token an 8 von 128 SwiGLU-Experten geroutet (bei Inkling 2 Small sind es 8 von 384 Experten).[2] Die 24 physischen Schichten sind in vier Blöcke zu je sechs Schichten gegliedert, die pro Token 48 logische Schichtbesuche ausführen:[1][2]

- **Prelude-Block (Schichten 0-5)**: Wird einmal pro Token ausgeführt und projiziert die Embeddings in interne Repräsentationen.[1][2]
- **Looped-Core-Blöcke (Schichten 6-17)**: Die beiden mittleren Blöcke zu je sechs Schichten werden pro Token dreimal hintereinander ausgeführt und teilen sich dabei dieselben gespeicherten Gewichte (`6 + 3 * 12 + 6 = 48` Schichtanwendungen).[1][2] In internen Skalierungsstudien über 28 Evaluierungen übertraf das Looping der mittleren 12 Schichten das Looping der letzten 12 Schichten bei 27 Aufgaben. Es ergab zum Trainingsschritt 2.000 einen rechenäquivalenten Verlustgewinn von 1,51x bis 1,91x und hätte bei 512K-Token-Agenten-Traces für eine Baseline ohne Looping 140 % mehr Inferenzrechenleistung benötigt, um denselben Verlust zu erreichen.[1][3]
- **Final-Block (Schichten 18-23)**: Wird einmal pro Token ausgeführt und decodiert die verfeinerte interne Repräsentation.[1][2]

Jeder Block aus sechs Schichten besteht aus fünf Sliding-Window-Attention-Schichten (mit einem lokalen Fenster von 1.024 Token) und einer Full-Attention-Schicht mit dynamischen Key- und Value-Short-Convolutions, 24 Query-Köpfen, 8 Key-Value-Köpfen, gelernten relativen Positions-Logits, einer gelernten Attention Sink und einem Output-Gate.[2] Obwohl alle drei Durchläufe durch die Schichten 6-17 dieselben Parametergewichte nutzen, besitzt jeder der 48 Besuche einen eigenen KV-Cache und einen eigenen Short-Convolution-Zustand.[2] Um Informationen über Iterationen hinweg weiterzugeben, implementiert Inkling 2 Mini Attention Residuals (aufbauend auf der Attention-Residual-Formulierung des Kimi Team aus dem Jahr 2026). Jeder Durchlauf durch den Looped Core beginnt mit der Ausgabe des Prelude-Blocks. Die Durchläufe 2 und 3 greifen zusätzlich über gelernte Queries und vier Gating-Controller mit Rang 64 auf zwei Residual-Blöcke des vorangegangenen Durchlaufs zu („Cross-Pass-Nachrichten“). Diese Controller mischen die vorherige Nachricht in die Eingaben für Query, Key, Value und MoE ein.[1][2]

Insgesamt besitzt Inkling 2 Mini 26,4 Milliarden physische Parameter. Bei einem einzelnen Durchlauf sind 3,4 Milliarden eindeutige Parameter aktiv (3,1 Milliarden eindeutige Gewichte pro Text-Token). Über die drei Looping-Durchläufe ergeben sich 5,4 Milliarden effektive Gewichtsaktivierungen pro Token.[1][4][5]

## Expert-Pruning, Distillation-Heilung und native NVFP4-Training

Um eine Architektur mit Frontier-Reasoning-Fähigkeiten auf einen Speicherbedarf von etwa 20 GB zu komprimieren, der in den Arbeitsspeicher von Consumer-Laptops passt, modifizierte Thinking Machines seine Hauptlinie der Trainingspipeline durch Expert-Pruning während des Mid-Trainings und durch Training mit niedriger Bitbreite:[1][3]

1. **Entfernung von zwei Dritteln der Experten und Distillation-Heilung**: Ausgehend von einem breiteren Hauptlinien-Checkpoint mit 384 Experten pro Schicht entfernte Thinking Machines zwei Drittel der Experten, sodass 128 Experten pro Schicht verblieben.[1][2][3] Das beschnittene Netzwerk wurde anschließend „geheilt“. Dazu wurde mit 1 Billion Token aus einem größeren internen Inkling-Modell destilliert, gefolgt von Supervised Fine-Tuning (SFT) und 2,2 Billionen Token Reinforcement Learning (RL).[3] 2. **Native NVFP4- und MXFP8-Präzision**: Statt sich auf eine Post-Training-Quantisierung zu verlassen, die die Genauigkeit bei agentischem Programmieren verschlechtern kann, trainierte und deployte Thinking Machines die ersten 20 physischen Schichten nativ in 4-Bit-NVFP4 und die letzten vier Schichten in 8-Bit-MXFP8.[1][3] Da die verteilten Gewichte mit dem numerischen Format übereinstimmen, das während des Trainings verwendet wurde, benötigt der vorgelagerte Mixed-Precision-Checkpoint ohne Verlust durch Post-Training-Quantisierung etwa 20 GB Speicher.[3][5] 3. **Konfigurierbarer numerischer Reasoning-Aufwand**: Die Chat-Vorlage des Modells akzeptiert einen Parameter `reasoning_effort`, der entweder als benannte Stufe oder als kontinuierlicher Float-Wert zwischen `0.0` und `0.99` angegeben wird. Er wird als Systemnachricht in den Prompt eingefügt: `none` (`0.0`), `minimal` (`0.1`), `low` (`0.2`), `medium` (`0.7`), `high` (`0.9`, Standardwert), `xhigh` (`0.99`) und `max` (`0.99`).[2] Selbst bei der minimalen Einstellung ist das interne Reasoning nicht vollständig deaktiviert.[5]

## Benchmark-Leistung und Energieeffizienz

In 48 standardisierten Benchmarks im Vergleich mit Open-Weight-Modellen unter 100 Mrd. Parametern (darunter das dichte Modell Qwen3.8-27B von Alibaba, Gemma 4 31B von Google DeepMind, Muse Glimmer von Meta und Nemotron 3.5 Super VL mit 124,5 Mrd. Parametern von NVIDIA) belegte Inkling 2 Mini in 32 Evaluierungen den ersten Platz.[1][2] Im Artificial Analysis Intelligence Index v5.0 (AAv5) erreichte Inkling 2 Mini 20,1 Punkte und liegt damit gleichauf mit dem dichten Qwen3.8-27B. Dabei nutzt es etwa 5x weniger aktive Parameter, benötigt 2,8x weniger Gesamtrechenleistung (aktive Parameter multipliziert mit Token), braucht 4x weniger Echtzeit pro Aufgabe (9,0 gegenüber 38,2 Minuten) und kostet 6x weniger pro Aufgabe (0,59 $ gegenüber 3,53 $). Die Kosten beziehen sich auf die First-Party-Tarife von Thinking Machines über die Tinker-API: 0,15 $/1 Mio. Input, 0,50 $/1 Mio. Output und 0,015 $/1 Mio. Cache-Treffer.[1][3][4]

| Benchmark | Kategorie | Inkling 2 Mini (5,4 Mrd. eff. / 26,4 Mrd.) | Qwen3.8-27B (27B dicht) | Gemma 4 31B (30,7B dicht) | Muse Glimmer (30B dicht) | Nemotron 3.5 Super VL (12B / 124,5 Mrd.) |
| --- | --- | --- | --- | --- | --- | --- |
| AA Intelligence Index v5.0 | Aggregierte Intelligenz | 20,1 (geteilter 1. Platz) | 20,1 (geteilter 1. Platz) | 4,4 | 6,3 | 13,6 |
| Vals Index v2.2 | Aggregiert Enterprise / Coding | 46,5 % | - | - | - | 29,8 % |
| DeepSWE v1.1 | Agentisches Software Engineering | 48,2 % | 42,2 % | 0,3 % | 4,4 % | 24,7 % |
| SWE-bench Pro v2 (Hard) | Schweres Software Engineering (51 Aufgaben) | 77,9 % | 73,8 % | 14,2 % | 44,3 % | 44,1 % |
| SWE-bench Verified | Software Engineering nur mit Bash | 79,2 % | 77,8 % | 46,1 % | 76,0 % | 71,1 % |
| FrontierCode v2.0 | Zusammenführen von Open-Source-PRs | 15,1 % | 14,9 % | 0,0 % | 1,5 % | 6,1 % |
| Terminal Bench v4.0 | Ausführung von Terminal-Agenten | 5,6 % (geteilter 1. Platz) | 5,6 % (geteilter 1. Platz) | 0,0 % | 0,5 % | 0,0 % |
| BrowseComp | Agentisches Web-Browsing (mit Kompaktierung) | 79,0 % | 61,6 % | 37,0 % | 63,9 % | 78,9 % |
| DeepSearchQA | Beantwortung von Fragen mit Deep Search | 85,3 % | 79,7 % | 61,7 % | 74,6 % | 77,7 % |
| MCP Atlas Public | Werkzeugnutzung über das Model Context Protocol | 82,7 % | 77,3 % | 54,2 % | 75,5 % | 67,7 % |
| OmniDocBench v1.6 | Visuelles Dokumentenverständnis | 92,8 % | 91,5 % | 82,5 % | 90,4 % | 77,9 % |
| LongBench v2 | Reasoning mit langem Kontext | 66,9 % | 52,3 % | 52,9 % | 33,1 % | 62,1 % |
| AA-Omniscience v1.1 | Parametrische Faktentreue / Nicht-Halluzination | -8,6 (63,4 %) | -6,4 (71,4 %) | -48,5 (14,5 %) | -32,2 (16,4 %) | -2,9 (69,5 %) |

In Tests zur Energieeffizienz, die Forschende des Hazy Research Lab und des Scaling Intelligence Lab der Stanford University mit der Methode Intelligence per Watt auf einem NVIDIA DGX Spark (128 GB) durchführten, erreichte Inkling 2 Mini bei MXFP8-Präzision und niedrigem Reasoning-Aufwand 0,703 Intelligenz pro Joule. Damit übertraf es Qwen3.6-35B-A3B (0,430 bei NVFP4), Gemma-4-26B-A4B (0,159 bei NVFP4) und Qwen3.5-27B (0,036 bei INT4).[1][3]

Da Looping die sequenzielle Rechenleistung pro Token erhöht, ohne die Gesamtzahl der gespeicherten Parameter zu vergrößern, bleibt der parametrische Faktenabruf durch die Gesamtkapazität von 26,4 Mrd. Gewichten begrenzt. Bei AA-Omniscience v1.1 erreicht Inkling 2 Mini -8,6 Punkte bei einer Nicht-Halluzinationsrate von 63,4 %. Ohne aktivierte Suchwerkzeuge liegt es damit hinter dichteren Modellen.[1][3] Außerdem liegt es bei mehrstufigen Gesprächsbeschränkungen hinter Qwen3.8-27B (50,0 % bei MultiChallenge und 33,4 % bei ComplexConstraints v1.1). Zudem können bei längeren Debugging-Sitzungen repetitive Reasoning-Schleifen auftreten.[1][5]

## Überwachbarkeit der Gedankenkette und Variable-Loop-Forschung

Eine zentrale Frage der KI-Sicherheit bei Looped Transformers lautet, ob mehrere rekurrente Durchläufe im latenten Raum die Überwachbarkeit der Gedankenkette (Chain-of-Thought, CoT) verringern. Das Modell könnte dann denken, ohne seine Gedanken in Text auszugeben.[1][3] Um systematische Forschung zur Aufsicht zu ermöglichen, veröffentlichte Thinking Machines den begleitenden Forschungs-Checkpoint `thinkingmachines/TML-d24-varloop-research` mit variabler Schleifenzahl. Dieser wurde darauf trainiert, zwischen 1 und 5 Durchläufe durch die mittleren 12 Schichten auszuführen. Die Anzahl lässt sich zur Inferenzzeit über `text_config={"loop_num_passes": N}` konfigurieren. Außerdem arbeitete Thinking Machines mit dem National Deep Inference Fabric (NDIF) und Goodfire an Studien zur mechanistischen Interpretierbarkeit zusammen.[1][2][3]

In den Experimenten von Thinking Machines zur Überwachbarkeit mit dem Modell mit variabler Schleifenzahl zeigte sich Folgendes:[1][3]

- **Ausweitung des latenten Zeithorizonts ohne CoT**: Wenn das Modell daran gehindert wurde, sichtbare Gedanken-Token zu erzeugen, verdoppelte sich der effektive Zeithorizont der Aufgaben mehr als: von 16 Sekunden bei einem Schleifendurchlauf auf 37 Sekunden bei drei Durchläufen. Die Genauigkeit bei seriellen Reasoning-Aufgaben stieg weiter bis zu 10 Schleifendurchläufen, dem Doppelten der während des Trainings maximal gesehenen Tiefe.[1][3]
- **CoT-Kompression gegenüber Lesbarkeit**: Mit zunehmender Schleifentiefe wurden die sichtbaren Gedankenketten um mehr als 50 % kürzer. Menschliche und automatisierte Monitore stellten jedoch fest, dass die verbleibenden CoT-Spuren lesbar und getreu blieben.[1][3]
- **Sabotage- und Fehlverhaltensbewertungen**: Zusätzliche rekurrente Schleifendurchläufe führten zu keinem Anstieg verdeckter agentischer Sabotage im LinuxArena-Kontrollbenchmark.[1][3] Bei internen Sicherheitsbewertungen wies Inkling 2 Mini geringere Raten an allgemeinem Fehlverhalten (9,8 %), verdecktem Fehlverhalten (8,3 %) und destruktiven Aktionen (10,2 %) auf als Gemma 4 31B, Muse Glimmer, Qwen3.8-27B und Nemotron 3.5 Super VL. Zugleich erzielte es 89,5 % bei FORTRESS (adversarial) und 97,8 % bei StrongREJECT.[1]

## Lokale Bereitstellung, Hardwareanforderungen und Laufzeitumgebungen

Inkling 2 Mini war bereits am Starttag für die Inferenz in Cloud- und lokalen Laufzeitumgebungen verfügbar. Dazu gehörten die Plattform Tinker von Thinking Machines, Hugging Face `transformers` (`AutoModelForMultimodalLM`), `llama.cpp` und die Llama App, LM Studio, Unsloth Desktop, MLX auf Apple Silicon, Ollama, EXO sowie SGLang für Rechenzentrums-GPUs. Hinzu kam ein DSpark-Drafter-Modell für spekulatives Dekodieren.[1][2][3][5][6] Thinking Machines zeigte, dass das Modell vollständig offline im Flugmodus auf einem Apple M5 Pro MacBook Pro (48 GB Unified Memory) läuft. Dort wurde in wenigen Minuten ein spielbarer 3D-Flugsimulator erstellt. Gleichzeitig steuerte das Modell 20 dauerhafte autonome KI-Dorfbewohner in der Stadtsimulation „Thinkyville“.[1][3]

| Quantisierung / Format | Ungefähre Dateigröße | Mindest-RAM / VRAM | Hinweise & Kompatibilität der Laufzeitumgebung |
| --- | --- | --- | --- |
| Vorgelagerte Mixed Precision (NVFP4 + MXFP8) | ca. 20,0 GB | 32 GB empfohlen | Native Trainingspräzision; ideal für Apple-Silicon-Macs mit 32 GB oder mehr bzw. GPUs mit 32 GB oder mehr VRAM |
| 8-Bit-GGUF (`UD-Q8_K_XL` / `Q8_0`) | ca. 24,0 GB | 24 GB | Verlustfreies Äquivalent zur vollen Präzision für llama.cpp und Unsloth |
| 4-Bit-GGUF (`UD-Q4_K_XL` / `IQ4_NL`) | 17,5 - 17,6 GB | 17 - 18 GB | Empfohlene lokale GGUF-Quantisierung; benötigt ca. 18 GB Systemspeicher |
| Dynamisches 3-Bit- / 2-Bit- / 1-Bit-GGUF | 9,0 - 15,0 GB | 9 - 15 GB | Unsloth Dynamic 3.0 GGUFs für 16-GB-Consumer-Laptops |
| Vision-Projektor (`mmproj-F16.gguf`) | +639 MB | +0,7 GB | Zusätzlicher Projektor, der für multimodale Bild- und Dokumenteingaben im GGUF-Format nötig ist |

Für die lokale GGUF-Ausführung in `llama.cpp` oder Unsloth lauten die empfohlenen Sampling-Parameter `temperature = 1.0`, `top_p = 1.0`, `top_k = 0` und `min_p = 0.0`. Dabei wird ein Build mit Unterstützung für das Layout der Looped-Schichten und NVFP4-Skalen pro Experte verwendet, etwa `ggml-org/Inkling-2-Mini-GGUF` oder `unsloth/Inkling-2-Mini-GGUF`.[2][6]

## Häufig gestellte Fragen

### Wie funktioniert die Looped-Transformer-Architektur von Inkling 2 Mini?

Anstatt jedes Token nur einmal durch seine 24 physischen Schichten zu leiten, teilt Inkling 2 Mini seinen Decoder in vier Blöcke zu je sechs Schichten auf. Der erste Block (Schichten 0-5) läuft einmal, die beiden mittleren Blöcke (Schichten 6-17) laufen dreimal in einer Schleife und nutzen dabei dieselben gespeicherten Gewichte. Der letzte Block (Schichten 18-23) läuft einmal. Gesteuerte Attention-Residual-Nachrichten geben Zwischenergebnisse von einer Schleifeniteration zur nächsten weiter. So ergeben sich pro Token 48 Schichtanwendungen und 5,4 Milliarden effektive Gewichtsaktivierungen, während nur 24 Schichten gespeichert werden (26,4 Milliarden Parameter insgesamt, 3,4 Milliarden eindeutig aktiv). [2]

### Welche Hardware wird benötigt, um Inkling 2 Mini lokal auszuführen?

Der vorgelagerte Mixed-Precision-Checkpoint, der nativ in 4-Bit-NVFP4 und 8-Bit-MXFP8 trainiert wurde, ist etwa 20 GB groß. Thinking Machines Lab empfiehlt dafür mindestens 32 GB Unified Memory auf Apple-Silicon-Macs oder 32 GB GPU-VRAM. Mit 4-Bit-GGUF-Quantisierungen (etwa UD-Q4_K_XL oder IQ4_NL, rund 17,5 bis 17,6 GB) in LM Studio, llama.cpp oder Unsloth Desktop lässt sich das Modell auf Systemen mit 16 GB bis 18 GB RAM ausführen. Die verlustfreie 8-Bit-GGUF-Variante benötigt 24 GB. [5]

### Wie schneidet Inkling 2 Mini im Vergleich zu Qwen3.8-27B ab?

Im Artificial Analysis Intelligence Index v5.0 erreicht Inkling 2 Mini mit 20,1 Punkten denselben Wert wie das dichte Qwen3.8-27B von Alibaba. Gleichzeitig übertrifft es das Modell bei Benchmarks für agentisches Programmieren und Suche, darunter DeepSWE v1.1 (48,2 % gegenüber 42,2 %), SWE-bench Verified (79,2 % gegenüber 77,8 %) und BrowseComp (79,0 % gegenüber 61,6 %). Da Inkling 2 Mini pro Token nur 5,4 Mrd. effektive Parameter aktiviert, während das dichte Qwen-Modell 27 Mrd. nutzt, benötigt es etwa 2,8-mal weniger Rechenleistung. Es löst die Aufgaben des Intelligence Index 4-mal schneller (9,0 gegenüber 38,2 Minuten) und kostet pro Aufgabe 6-mal weniger (0,59 $ gegenüber 3,53 $). Qwen3.8-27B erzielt jedoch bessere Ergebnisse beim faktischen Abruf ohne Werkzeuge (AA-Omniscience) und bei Chat-Anweisungen mit mehreren Bedingungen. [4]

### Was ist das Modell TML-d24-varloop-research, das zusammen mit Inkling 2 Mini veröffentlicht wurde?

TML-d24-varloop-research ist ein Open-Weight-Forschungs-Checkpoint. Er nutzt dieselbe 24-schichtige MoE-Architektur wie Inkling 2 Mini, wurde aber darauf trainiert, eine variable Anzahl an Durchläufen (von 1 bis 5, getestet bis 10) durch die mittleren 12 Schichten zu verarbeiten. Die Steuerung erfolgt über den Konfigurationsparameter loop_num_passes. Thinking Machines Lab veröffentlichte das Modell, damit Forschende im Bereich Sicherheit und Interpretierbarkeit messen können, wie sich rekurrentes latentes Looping auf die Länge der Gedankenkette, die Überwachbarkeit und die Tiefe des Reasoning auswirkt. [2]

## Zitierfähige Sätze

- Thinking Machines Lab veröffentlichte Inkling 2 Mini am 20. November 2026 unter der Apache-2.0-Lizenz als Looped-Mixture-of-Experts-Vision-Sprachmodell mit 26,4 Milliarden Parametern und einem Kontextfenster von 1 Million Token. [1][2][5]
- Die 24 physischen Decoder-Schichten von Inkling 2 Mini führen pro Token 48 logische Schichtbesuche aus. Die Schichten 0-5 laufen einmal, die Schichten 6-17 werden mit geteilten Gewichten dreimal in einer Schleife ausgeführt, und zwischen den Durchläufen werden Attention-Residual-Nachrichten übertragen. Die Schichten 18-23 laufen einmal. Daraus ergeben sich 3,4 Mrd. eindeutige aktive Parameter und 5,4 Mrd. effektive Gewichtsaktivierungen pro Token. [1][2][5]
- Das Modell wurde komprimiert, indem zwei Drittel der Experten entfernt wurden (von 384 auf 128 pro Schicht). Anschließend wurde mit 1 Billion Heilungs-Token aus einem größeren Inkling-Modell destilliert, gefolgt von 2,2 Billionen RL-Token. Die ersten 20 Schichten wurden nativ in NVFP4 und die letzten 4 Schichten in MXFP8 trainiert, was zu einem Speicherbedarf von etwa 20 GB führt. [1][2][3]
- In standardisierten Evaluierungen führt Inkling 2 Mini alle Open-Weight-Modelle unter 100 Mrd. Parametern bei DeepSWE v1.1 (48,2 %), SWE-bench Pro v2 Hard (77,9 %), SWE-bench Verified (79,2 %), BrowseComp (79,0 %), DeepSearchQA (85,3 %) und OmniDocBench v1.6 (92,8 %) an. Im Artificial Analysis Intelligence Index v5.0 liegt es mit 20,1 Punkten gleichauf mit Qwen3.8-27B. [1][3][4]
- In der Bewertung Intelligence per Watt der Stanford University auf einem NVIDIA DGX Spark erreichte Inkling 2 Mini 0,703 Intelligenz pro Joule. Damit übertraf es Qwen3.6-35B-A3B (0,430), Gemma-4-26B-A4B (0,159) und Qwen3.5-27B (0,036). [1][3]
- Experimente mit dem begleitenden Variable-Loop-Checkpoint (TML-d24-varloop-research) zeigten, dass eine Erhöhung der Schleifendurchläufe von 1 auf 3 den latenten Reasoning-Horizont ohne CoT von 16 Sekunden auf 37 Sekunden ausweitete. Dabei blieb die Gedankenkette lesbar, und es zeigte sich kein Anstieg agentischer Sabotage. [1][2][3]

## Zeitleiste

- 2018: Dehghani et al. veröffentlichen Universal Transformers. Damit werden die grundlegenden Konzepte für rekurrente Transformer-Schichten mit geteilten Gewichten geschaffen, auf die sich Thinking Machines Lab bezieht. [1]
- 2026-11-20: Thinking Machines Lab veröffentlicht Inkling 2 Mini und den begleitenden Checkpoint TML-d24-varloop-research unter der Apache-2.0-Lizenz. Am Starttag wird die Unterstützung in Transformers, llama.cpp, MLX, SGLang, LM Studio und Unsloth bereitgestellt. [1]
- 2026-11-21: Unabhängige Benchmark-Analysen bestätigen, dass Inkling 2 Mini mit 20,1 Punkten im Artificial Analysis Intelligence Index v5.0 auf der Pareto-Front liegt. [3]

## Quellen

1. Introducing Inkling 2 Mini - Thinking Machines Lab. Thinking Machines Lab. veröffentlicht 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (geprüft 2026-11-23; tier 3: official site)
2. Welcome Inkling 2 Mini, Cutting-edge Performance for your Local Setup. Hugging Face. veröffentlicht 2026-11-20. https://huggingface.co/blog/inkling2mini (geprüft 2026-11-23; tier 3: official site)
3. Thinking Machines wows with Inkling 2 Mini looped transformer model that runs locally on laptops. VentureBeat. veröffentlicht 2026-11-21. https://venturebeat.com/technology/thinking-machines-wows-with-inkling-2-mini-looped-transformer-model-that-runs-locally-on-laptops (geprüft 2026-11-23; tier 2: academic or news)
4. Thinking Machines has released Inkling 2 Mini, an open weights looped transformer. Artificial Analysis. veröffentlicht 2026-11-20. https://artificialanalysis.ai/articles/inkling-2-mini (geprüft 2026-11-23; tier 2: academic or news)
5. Inkling 2 Mini - LM Studio Model Directory. Element Labs (LM Studio). https://lmstudio.ai/models/inkling-2-mini (geprüft 2026-11-23; tier 3: official site)
6. Inkling 2 Mini - Run Locally Guide | Unsloth Documentation. Unsloth. https://unsloth.ai/docs/models/inkling-2-mini (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Inkling 2 Mini." Version 337c3760, 2026-11-23. https://mimirwiki.com/de/wiki/inkling-2-mini
