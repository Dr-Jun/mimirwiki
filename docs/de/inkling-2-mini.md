---
title: "Inkling 2 Mini"
subtitle: "Vision-Sprachmodell mit offenen Gewichten und einer Mixture-of-Experts-Architektur mit Schleifen, entwickelt von Thinking Machines Lab für die lokale Inferenz auf Laptops und Workstations"
canonical_url: https://mimirwiki.com/de/wiki/inkling-2-mini
language: de
page_class: entity
revision_sha256: 13997e9dea504101b7bc3357b937f86646fa02ee0d2d1d0d9e41619d06bbb38a
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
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

> Inkling 2 Mini (`thinkingmachines/Inkling-2-Mini`) erschien am 20. November 2026 unter Apache 2.0. Das Vision-Sprachmodell mit MoE-Schleifen hat 26,4 Mrd. Parameter, davon 3,4 Mrd. unterschiedliche aktive, und erreicht 5,4 Mrd. effektive Gewichtsaktivierungen pro Token. Das Kontextfenster umfasst 1 Mio. Token. Das Modell wurde nativ in NVFP4/MXFP8 trainiert (rund 20 GB) und erreicht 48,2 % in DeepSWE v1.1 sowie 20,1 Punkte im AAv5. Zu den Community-Implementierungen gehören TensorFold v3 für DGX Spark von Mia's AI Lab und eine 10,10 GB große EXL3-Quantisierung mit 2,5 Bit pro Gewicht.

Inkling 2 Mini ist ein Vision-Sprachmodell mit offenen Gewichten, das am 20. November 2026 von Thinking Machines Lab veröffentlicht wurde, einem KI-Forschungsunternehmen unter der Leitung der ehemaligen OpenAI-Technikchefin Mira Murati. Das Modell basiert auf einem 24-schichtigen Mixture-of-Experts-Transformer (MoE) mit Schleifen und insgesamt 26,4 Milliarden Parametern. Pro Token durchläuft es die mittleren zwölf Schichten dreimal. Dadurch ergeben sich 48 Schichtanwendungen und 5,4 Milliarden effektive Gewichtsaktivierungen pro Token bei 3,4 Milliarden unterschiedlichen aktiven Parametern. Das Modell lässt sich in gemischter Präzision (NVFP4/MXFP8) mit einem Speicherbedarf von rund 20 GB lokal ausführen und steht unter der Apache-2.0-Lizenz.

**Auch bekannt als:** Inkling 2 Mini, Thinking Machines Lab, Transformer mit Schleifen (Looped Transformer), Mixture of Experts (MoE), KI mit offenen Gewichten, Lokales großes Sprachmodell (LLM)

## Wichtige Fakten

- **Veröffentlichungsdatum und Lizenz:** 20. November 2026, Apache 2.0 mit Richtlinie zur zulässigen Nutzung [1]
- **Architektur:** MoE mit Schleifen und 24 Schichten (48 Schichtanwendungen, Auswahl von 8 aus 128 SwiGLU-Experten) [2]
- **Parameterzahlen:** 26,4 Mrd. insgesamt, 3,4 Mrd. unterschiedliche aktive Parameter, 5,4 Mrd. effektive Gewichtsaktivierungen pro Token [1]
- **Native Präzision und Speicherbedarf:** NVFP4 in den ersten 20 Schichten, MXFP8 in den letzten 4. Checkpoint rund 20 GB, 4-Bit-GGUF 17,5 GB [3]
- **Benchmark-Ergebnisse:** 48,2 % in DeepSWE v1.1, 79,2 % in SWE-bench Verified, 77,9 % in SWE-bench Pro v2 Hard, 20,1 Punkte im AAv5 [1]

## Grunddaten

- **Entwickler:** Thinking Machines Lab [1]
- **Veröffentlichungsdatum:** 20. November 2026 [1]
- **Modell-ID:** thinkingmachines/Inkling-2-Mini [2]
- **Begleitendes Forschungsmodell:** thinkingmachines/TML-d24-varloop-research (variabel 1 bis 5 Schleifendurchläufe) [2]
- **Architektur:** Sparsamer Mixture-of-Experts-Transformer mit Schleifen (24 physische und 48 logische Schichten) [2]
- **Parameter:** 26,4 Mrd. insgesamt, 3,4 Mrd. unterschiedliche aktive Parameter, 5,4 Mrd. effektive Gewichtsaktivierungen pro Token [1]
- **Kontextfenster:** 1.000.000 Token [5]
- **Modalitäten:** Text- und Bildeingabe, Textausgabe [5]
- **Numerische Präzision:** Natives NVFP4 in den Schichten 0 bis 19 und MXFP8 in den Schichten 20 bis 23 [1]
- **Speicheranforderungen:** Rund 20 GB für den nativen Checkpoint (32 GB RAM oder VRAM empfohlen, 17 bis 18 GB für 4-Bit-GGUF) [5]
- **API-Preise des Entwicklers:** 0,15 US-Dollar pro 1 Mio. Eingabetoken, 0,50 US-Dollar pro 1 Mio. Ausgabetoken und 0,015 US-Dollar pro 1 Mio. Cache-Treffer (auf Tinker) [4]
- **Lizenz:** Apache 2.0 mit ergänzender Richtlinie zur zulässigen Nutzung des Modells [5]

## Überblick und Mixture-of-Experts-Architektur mit Schleifen

Thinking Machines Lab, ein von der ehemaligen OpenAI-Technikchefin Mira Murati gegründetes und geleitetes KI-Forschungsunternehmen aus San Francisco, veröffentlichte Inkling 2 Mini am 20. November 2026 als Vision-Sprachmodell mit offenen Gewichten. Es ist auf den lokalen Betrieb auf Laptops und Desktop-Workstations sowie auf autonome Programmieragenten ausgelegt.[1][3] Inkling 2 Mini geht aus der zentralen Modellreihe von Thinking Machines zur Untersuchung vorhersagbarer Skalierung hervor und ist unterhalb des größeren Inkling 2 Small angesiedelt. Es steht unter Apache 2.0 mit einer ergänzenden Richtlinie zur zulässigen Nutzung des Modells und verarbeitet Text- und Bildeingaben in einem Kontextfenster von einer Million Token.[1][2][5]

Inkling 2 Mini setzt auf einen Mixture-of-Experts-Transformer (MoE) mit Schleifen und stützt sich damit nicht ausschließlich auf lange, als Text ausgegebene Schlussfolgerungsketten (Chain of Thought, CoT) oder höhere Parameterzahlen.[1][2][3] Der Textdecoder speichert 24 physische Schichten mit einer internen Dimension von 2.304, halb so breit wie bei Inkling 2 Small mit 4.608. Die Zwischendimension der Experten beträgt 1.152. Bei jeder Schichtanwendung wird jedes Token an 8 von 128 SwiGLU-Experten weitergeleitet, gegenüber 8 von 384 bei Inkling 2 Small.[2] Die 24 physischen Schichten sind in vier Blöcke zu je sechs Schichten gegliedert. Daraus ergeben sich 48 logische Schichtanwendungen pro Token:[1][2]

- **Eingangsblock (Schichten 0 bis 5)**. Wird einmal pro Token durchlaufen und projiziert die Einbettungen in interne Repräsentationen.[1][2]
- **Kernblöcke mit Schleifen (Schichten 6 bis 17)**. Die beiden mittleren Sechs-Schichten-Blöcke werden pro Token dreimal hintereinander mit denselben gespeicherten Gewichten durchlaufen (`6 + 3 * 12 + 6 = 48` Schichtanwendungen).[1][2] In internen Skalierungsstudien mit 28 Auswertungen schnitten Schleifen über die mittleren zwölf Schichten bei 27 Aufgaben besser ab als Schleifen über die letzten zwölf Schichten. Bei Trainingsschritt 2.000 entsprach die Verbesserung des Verlustwerts einem Rechenaufwandsvorteil um den Faktor 1,51 bis 1,91. Bei protokollierten Agentenabläufen mit 512.000 Token benötigte ein Vergleichsmodell ohne Schleifen 140 % mehr Inferenzrechenaufwand, um denselben Verlustwert zu erreichen.[1][3]
- **Abschlussblock (Schichten 18 bis 23)**. Wird einmal pro Token durchlaufen und dekodiert die verfeinerte interne Repräsentation.[1][2]

Jeder Sechs-Schichten-Block enthält fünf Attention-Schichten mit gleitendem Fenster von jeweils 1.024 Token und eine Schicht mit vollständiger Attention. Letztere nutzt dynamische kurze Faltungen für Schlüssel und Werte, 24 Query-Köpfe, 8 Key-Value-Köpfe, gelernte Logits für relative Positionen, einen gelernten Attention Sink und ein Ausgabegate.[2] Alle drei Durchläufe durch die Schichten 6 bis 17 verwenden dieselben Gewichte. Jede der 48 Schichtanwendungen hat einen eigenen KV-Cache und einen eigenen Zustand für die kurzen Faltungen.[2] Für den Informationsaustausch zwischen den Durchläufen verwendet Inkling 2 Mini Attention-Residualverbindungen, die auf der Formulierung des Kimi-Teams von 2026 aufbauen. Jeder Durchlauf durch die Kernblöcke beginnt mit der Ausgabe des Eingangsblocks. Der zweite und dritte Durchlauf greifen zusätzlich per Attention auf zwei Residualblöcke aus dem jeweils vorherigen Durchlauf zu. Gelernte Queries und vier Gate-Controller mit Rang 64 mischen diese Nachrichten in die Eingaben für Query, Key, Value und MoE ein.[1][2]

Inkling 2 Mini enthält insgesamt 26,4 Milliarden physische Parameter. In einem einzelnen Durchlauf aktiviert es 3,4 Milliarden unterschiedliche Parameter (3,1 Milliarden unterschiedliche Gewichte pro Texttoken). Über die drei Schleifendurchläufe ergeben sich 5,4 Milliarden effektive Gewichtsaktivierungen pro Token.[1][4][5]

## Reduktion der Expertenzahl, Wiederherstellung durch Destillation und natives NVFP4-Training

Um eine für anspruchsvolle Schlussfolgerungsaufgaben ausgelegte Architektur auf einen Speicherbedarf von rund 20 GB zu bringen, der sich mit handelsüblichen Laptops abdecken lässt, änderte Thinking Machines seinen regulären Trainingsablauf. Dazu entfernte das Unternehmen während des Trainings einen Teil der Experten und trainierte nativ mit niedriger Bitbreite.[1][3]

1. **Entfernung von zwei Dritteln der Experten und Wiederherstellung durch Destillation**. Aus einem breiteren Checkpoint der Hauptmodellreihe mit 384 Experten je Schicht entfernte Thinking Machines zwei Drittel der Experten. Pro Schicht verblieben 128 Experten.[1][2][3] Anschließend wurde das reduzierte Modell mit einer Billion Token aus einem größeren internen Inkling-Modell durch Wissensdestillation nachtrainiert. Darauf folgten überwachtes Feintraining (Supervised Fine-Tuning, SFT) und bestärkendes Lernen (Reinforcement Learning, RL) mit 2,2 Billionen Token.[3] 2. **Native Präzision in NVFP4 und MXFP8**. Thinking Machines trainierte und veröffentlichte die ersten 20 physischen Schichten nativ in 4-Bit-NVFP4 und die letzten vier Schichten in 8-Bit-MXFP8. Damit umging das Unternehmen die nachträgliche Quantisierung, die die Genauigkeit bei agentengestützten Programmieraufgaben beeinträchtigen kann.[1][3] Die veröffentlichten Gewichte liegen im selben Zahlenformat wie beim Training vor. Der Original-Checkpoint in gemischter Präzision benötigt daher rund 20 GB Speicher und vermeidet Verluste durch nachträgliche Quantisierung.[3][5] 3. **Einstellbarer Aufwand für Schlussfolgerungen**. Die Chat-Vorlage akzeptiert den Parameter `reasoning_effort` als benannte Stufe oder als kontinuierlichen Gleitkommawert zwischen `0.0` und `0.99`. Die Einstellung wird als Systemnachricht in den Prompt eingefügt. Verfügbar sind `none` (`0.0`), `minimal` (`0.1`), `low` (`0.2`), `medium` (`0.7`), `high` (`0.9`, Standard), `xhigh` (`0.99`) und `max` (`0.99`).[2] Auch auf der niedrigsten Stufe bleiben interne Schlussfolgerungen teilweise aktiv.[5]

## Benchmark-Leistung und Energieeffizienz

In einem Vergleich anhand von 48 standardisierten Benchmarks für Modelle mit offenen Gewichten und weniger als 100 Milliarden Parametern belegte Inkling 2 Mini in 32 Auswertungen den ersten Platz. Zum Vergleichsfeld gehörten Alibabas dichtes Qwen3.8-27B, Gemma 4 31B von Google DeepMind, Metas Muse Glimmer sowie NVIDIAs Nemotron 3.5 Super VL mit 124,5 Milliarden Parametern.[1][2] Im Artificial Analysis Intelligence Index v5.0 (AAv5) erreichte Inkling 2 Mini mit 20,1 Punkten denselben Wert wie das dichte Qwen3.8-27B. Dabei kam es mit rund einem Fünftel der aktiven Parameter und einem um den Faktor 2,8 geringeren Gesamtrechenaufwand aus, gemessen als Produkt aus aktiven Parametern und Token. Die tatsächlich verstrichene Zeit je Aufgabe war um den Faktor 4 kürzer (9,0 gegenüber 38,2 Minuten), die Kosten je Aufgabe um den Faktor 6 niedriger (0,59 gegenüber 3,53 US-Dollar). Die Berechnung beruht auf den Preisen der Tinker-API von Thinking Machines von 0,15 US-Dollar pro Million Eingabetoken, 0,50 US-Dollar pro Million Ausgabetoken und 0,015 US-Dollar pro Million Cache-Treffer.[1][3][4]

| Benchmark | Kategorie | Inkling 2 Mini (5,4 Mrd. eff. / 26,4 Mrd.) | Qwen3.8-27B (27 Mrd., dicht) | Gemma 4 31B (30,7 Mrd., dicht) | Muse Glimmer (30 Mrd., dicht) | Nemotron 3.5 Super VL (12 Mrd. / 124,5 Mrd.) |
| --- | --- | --- | --- | --- | --- | --- |
| AA Intelligence Index v5.0 | Gesamtindex für Intelligenz | 20,1 (geteilter 1. Platz) | 20,1 (geteilter 1. Platz) | 4,4 | 6,3 | 13,6 |
| Vals Index v2.2 | Gesamtindex für Unternehmens- und Programmieraufgaben | 46,5 % | - | - | - | 29,8 % |
| DeepSWE v1.1 | Agentengestützte Softwareentwicklung | 48,2 % | 42,2 % | 0,3 % | 4,4 % | 24,7 % |
| SWE-bench Pro v2 (Hard) | Schwierige Softwareentwicklungsaufgaben (51 Aufgaben) | 77,9 % | 73,8 % | 14,2 % | 44,3 % | 44,1 % |
| SWE-bench Verified | Softwareentwicklung ausschließlich mit Bash | 79,2 % | 77,8 % | 46,1 % | 76,0 % | 71,1 % |
| FrontierCode v2.0 | Zusammenführen von Pull Requests in Open-Source-Projekten | 15,1 % | 14,9 % | 0,0 % | 1,5 % | 6,1 % |
| Terminal Bench v4.0 | Ausführung von Terminalaufgaben durch Agenten | 5,6 % (geteilter 1. Platz) | 5,6 % (geteilter 1. Platz) | 0,0 % | 0,5 % | 0,0 % |
| BrowseComp | Agentengestützte Webrecherche (mit Kontextkomprimierung) | 79,0 % | 61,6 % | 37,0 % | 63,9 % | 78,9 % |
| DeepSearchQA | Beantwortung von Fragen mit vertiefter Recherche | 85,3 % | 79,7 % | 61,7 % | 74,6 % | 77,7 % |
| MCP Atlas Public | Werkzeugnutzung über das Model Context Protocol | 82,7 % | 77,3 % | 54,2 % | 75,5 % | 67,7 % |
| OmniDocBench v1.6 | Visuelles Dokumentverständnis | 92,8 % | 91,5 % | 82,5 % | 90,4 % | 77,9 % |
| LongBench v2 | Schlussfolgern mit langem Kontext | 66,9 % | 52,3 % | 52,9 % | 33,1 % | 62,1 % |
| AA-Omniscience v1.1 | Faktentreue aus Parameterwissen und Anteil ohne Halluzinationen | -8,6 (63,4 %) | -6,4 (71,4 %) | -48,5 (14,5 %) | -32,2 (16,4 %) | -2,9 (69,5 %) |

Forschende des Hazy Research Lab und des Scaling Intelligence Lab der Stanford University untersuchten die Energieeffizienz auf einem NVIDIA DGX Spark mit 128 GB nach der Methode Intelligence per Watt. Inkling 2 Mini erzielte in MXFP8 mit niedrigem Schlussfolgerungsaufwand 0,703 Intelligenzeinheiten pro Joule und lag damit vor Qwen3.6-35B-A3B (0,430 in NVFP4), Gemma-4-26B-A4B (0,159 in NVFP4) und Qwen3.5-27B (0,036 in INT4).[1][3]

Die Schleifen erhöhen den sequenziellen Rechenaufwand für Schlussfolgerungen pro Token bei gleichbleibender Zahl gespeicherter Parameter. Der Abruf von Fakten aus den Modellgewichten bleibt daher durch die insgesamt 26,4 Milliarden Gewichte begrenzt. In AA-Omniscience v1.1 erzielt Inkling 2 Mini einen Wert von -8,6 bei einem Anteil von 63,4 % ohne Halluzinationen und liegt bei deaktivierten Suchwerkzeugen hinter dichteren Modellen.[1][3] Auch bei der Einhaltung von Vorgaben über mehrere Gesprächsrunden bleibt das Modell hinter Qwen3.8-27B zurück (50,0 % in MultiChallenge und 33,4 % in ComplexConstraints v1.1). Bei längeren Debugging-Sitzungen kann es in wiederkehrende Schlussfolgerungsschleifen geraten.[1][5]

## Überwachbarkeit von Schlussfolgerungsketten und Forschung mit variablen Schleifen

Eine zentrale Frage der KI-Sicherheit bei Transformern mit Schleifen ist, ob wiederholte interne Durchläufe im latenten Raum die Überwachbarkeit von Schlussfolgerungsketten (Chain of Thought, CoT) einschränken, weil das Modell Schlussfolgerungen ziehen kann, ohne sie als Text auszugeben.[1][3] Für die systematische Erforschung der Überwachbarkeit veröffentlichte Thinking Machines den begleitenden Forschungs-Checkpoint `thinkingmachines/TML-d24-varloop-research` mit variabler Schleifenzahl. Das Modell wurde für einen bis fünf Durchläufe durch die mittleren zwölf Schichten trainiert. Die Anzahl lässt sich bei der Inferenz über `text_config={"loop_num_passes": N}` einstellen. Für Studien zur mechanistischen Interpretierbarkeit arbeitete Thinking Machines mit der National Deep Inference Fabric (NDIF) und Goodfire zusammen.[1][2][3]

Die Experimente von Thinking Machines zur Überwachbarkeit des Modells mit variabler Schleifenzahl ergaben Folgendes.[1][3]

- **Längerer Zeithorizont ohne sichtbare CoT**. Wenn das Modell keine sichtbaren CoT-Token ausgeben durfte, stieg sein effektiver Aufgabenzeithorizont von 16 Sekunden bei einem Schleifendurchlauf auf 37 Sekunden bei drei Durchläufen und damit auf mehr als das Doppelte. Die Genauigkeit bei Aufgaben mit aufeinanderfolgenden Schlussfolgerungsschritten nahm bis zu zehn Durchläufen weiter zu. Das entspricht der doppelten maximalen Durchlauftiefe im Training.[1][3]
- **Kürzere und weiterhin nachvollziehbare Schlussfolgerungsketten**. Mit zunehmender Zahl der Durchläufe wurde der ausgegebene CoT-Text um mehr als 50 % kürzer. Menschliche und automatisierte Prüfinstanzen bewerteten die verbleibenden CoT-Spuren weiterhin als verständlich und als getreue Wiedergabe der Schlussfolgerungen.[1][3]
- **Tests zu Sabotage und Fehlverhalten**. Zusätzliche Schleifendurchläufe führten im Kontrollbenchmark LinuxArena zu keinem Anstieg verdeckter Sabotage durch Agenten.[1][3] In internen Sicherheitstests zeigte Inkling 2 Mini geringere Raten allgemeinen Fehlverhaltens (9,8 %), verdeckten Fehlverhaltens (8,3 %) und destruktiver Handlungen (10,2 %) als Gemma 4 31B, Muse Glimmer, Qwen3.8-27B und Nemotron 3.5 Super VL. Im adversarialen FORTRESS-Test erzielte es 89,5 % und in StrongREJECT 97,8 %.[1]

## Lokaler Betrieb, Hardwareanforderungen und Laufzeitumgebungen

Inkling 2 Mini wurde ab dem Veröffentlichungstag von mehreren Cloud- und lokalen Laufzeitumgebungen unterstützt. Dazu zählten Tinker von Thinking Machines, Hugging Face `transformers` (`AutoModelForMultimodalLM`), `llama.cpp` und Llama App, LM Studio, Unsloth Desktop, MLX auf Apple Silicon, Ollama, EXO und SGLang für Rechenzentrums-GPUs. Zusätzlich stand ein DSpark-Entwurfsmodell für spekulatives Dekodieren zur Verfügung.[1][2][3][5][6] Thinking Machines demonstrierte den vollständig lokalen Betrieb im Flugmodus auf einem Apple MacBook Pro mit M5 Pro und 48 GB gemeinsam genutztem Speicher. Das Modell erstellte innerhalb weniger Minuten einen spielbaren 3D-Flugsimulator und steuerte gleichzeitig 20 dauerhaft aktive autonome KI-Dorfbewohner in der Ortssimulation „Thinkyville“.[1][3]

| Quantisierung / Format | Ungefähre Dateigröße | Mindestbedarf an RAM / VRAM | Hinweise und Laufzeitkompatibilität |
| --- | --- | --- | --- |
| Original in gemischter Präzision (NVFP4 + MXFP8) | ca. 20,0 GB | 32 GB empfohlen | Native Trainingspräzision, besonders geeignet für Macs mit Apple Silicon und mindestens 32 GB Speicher oder GPUs mit mindestens 32 GB VRAM |
| 8-Bit-GGUF (`UD-Q8_K_XL` / `Q8_0`) | ca. 24,0 GB | 24 GB | Verlustfreies Äquivalent zur vollen Präzision für llama.cpp und Unsloth |
| 4-Bit-GGUF (`UD-Q4_K_XL` / `IQ4_NL`) | 17,5 bis 17,6 GB | 17 bis 18 GB | Empfohlene GGUF-Quantisierung für den lokalen Betrieb, benötigt rund 18 GB Systemspeicher |
| Dynamisches GGUF mit 3, 2 oder 1 Bit | 9,0 bis 15,0 GB | 9 bis 15 GB | GGUF-Dateien im Format Unsloth Dynamic 3.0 für handelsübliche Laptops mit 16 GB Speicher |
| Vision-Projektor (`mmproj-F16.gguf`) | zusätzlich 639 MB | zusätzlich 0,7 GB | Zusatzprojektor, der für multimodale Bild- und Dokumenteingaben im GGUF-Format erforderlich ist |

Für die lokale Ausführung von GGUF in `llama.cpp` oder Unsloth werden die Sampling-Parameter `temperature = 1.0`, `top_p = 1.0`, `top_k = 0` und `min_p = 0.0` empfohlen. Die verwendete Version muss die Schichtanordnung mit Schleifen und NVFP4-Skalierungsfaktoren pro Experte unterstützen, wie bei `ggml-org/Inkling-2-Mini-GGUF` oder `unsloth/Inkling-2-Mini-GGUF`.[2][6]

## Community-Implementierungen für Inkling 2 Mini mit DGX Spark TensorFold v3 und EXL3 mit 10,10 GB

Nach der Veröffentlichung von **Inkling 2 Mini** durch den Entwickler stellten unabhängige Anbieter optimierte Konfigurationen zur lokalen Bereitstellung und komprimierte Modellvarianten bereit. Die Beispiele verdeutlichen die Unterschiede zwischen den Originalgewichten, der Dateigröße auf dem Datenträger, dem Speicherbedarf zur Laufzeit und dem hardwareabhängigen Durchsatz.[7][8][9][11]

- **NVIDIA DGX Spark mit der Zig-Engine von TensorFold (Mia's AI Lab, Konfiguration v3, 29. November 2026)**. Die Konfiguration ist für einen einzelnen NVIDIA DGX Spark mit GB10 und 128 GB gemeinsam genutztem Speicher ausgelegt. Sie nutzt die Zig/CUDA-Engine von TensorFold mit 49 Patches, einem FP8-KV-Cache, nativer CUDA-Bildverarbeitung und Inco AIs spekulativem Entwurfsmodell `Inkling-2-Mini-DFlash2` für acht parallele Streams mit je 262.144 Token.[7][8][10] In den `sparkDash`-Prosatests des Anbieters (Temperatur 0,7, Schlussfolgern aktiviert, `top_k` 20) erreichte die Konfiguration mit einem lokalen, abgeleiteten Checkpoint `Inkling-2-Mini-Derisked` **72,5 Token/s** bei einem Stream, **229,9 Token/s** insgesamt bei acht Streams (30,5 Token/s pro Stream) und **5.624,8 Token/s** bei der Vorverarbeitung (Prefill) eines Prompts mit 32.000 Token. Der Anbieter gab für den unveränderten Original-Checkpoint unter denselben Einstellungen rund **69 Token/s** bei einem Stream an.[7][8]
- **Abgeleitete EXL3-Quantisierung mit 10,10 GB (`grant-ai/Inkling-2-Mini-EXL3`, aktualisiert am 29. November 2026)**. Das Gesamtpaket mit **10,10 GB (9,41 GiB)** enthält eine EXL3-Quantisierung der MoE-Experten des 26,4-Milliarden-Parameter-Modells mit `2.49 bpw` (Bit pro Gewicht), dichte Gewichte und Gewichte für die Bildverarbeitung in Block-FP8 sowie ein mitgeliefertes DFlash2-Entwurfsmodell in NVFP4.[9][11] In den Benchmarks des Anbieters auf einem Apple Silicon **M5 Ultra (64 Kerne)** mit aktiviertem Schlussfolgern erreichte die Variante bei einem Stream eine Dekodierrate von **259,8 Token/s** für Code, **156,5 Token/s** für Prosa und **182,7 Token/s** in der gemeinsamen Auswertung. Über acht Streams betrug die Rate in der gemeinsamen Auswertung **556,3 Token/s**.[9]

Der maximale Speicherbedarf zur Laufzeit umfasst neben den Gewichten auch KV-Caches und Aktivierungen, deren Umfang mit der Kontextlänge und der Zahl paralleler Streams wächst. Die Dateigröße des komprimierten Checkpoints ist eine separate Größe.[7][11] Mit Stand vom **30. November 2026** liegen für diese abgeleiteten Varianten keine bestätigten unabhängigen Reproduktionen unter kontrollierten Bedingungen mit identischen Prompts und identischer Hardware vor. Auch der gemessene maximale Speicherbedarf zur Laufzeit und umfassende Qualitätsvergleiche bei nachgelagerten Aufgaben sind noch unbestätigt.[8][9]

## Häufig gestellte Fragen

### Wie funktioniert die Transformer-Architektur mit Schleifen von Inkling 2 Mini?

Inkling 2 Mini teilt seinen Decoder in vier Blöcke mit je sechs Schichten. Der erste Block (Schichten 0 bis 5) wird einmal durchlaufen, die beiden mittleren Blöcke (Schichten 6 bis 17) dreimal mit denselben gespeicherten Gewichten und der letzte Block (Schichten 18 bis 23) einmal. Über Gate-gesteuerte Attention-Residualverbindungen gelangen Zwischenergebnisse von einem Schleifendurchlauf zum nächsten. So ergeben sich pro Token 48 Schichtanwendungen und 5,4 Milliarden effektive Gewichtsaktivierungen bei 24 gespeicherten Schichten mit insgesamt 26,4 Milliarden Parametern und 3,4 Milliarden unterschiedlichen aktiven Parametern. [2]

### Welche Hardware ist für den lokalen Betrieb von Inkling 2 Mini erforderlich?

Der Original-Checkpoint in gemischter Präzision wurde nativ in 4-Bit-NVFP4 und 8-Bit-MXFP8 trainiert und ist rund 20 GB groß. Thinking Machines Lab empfiehlt dafür mindestens 32 GB gemeinsam genutzten Speicher auf Macs mit Apple Silicon oder 32 GB GPU-VRAM. Mit 4-Bit-GGUF-Quantisierungen wie UD-Q4_K_XL oder IQ4_NL (rund 17,5 bis 17,6 GB) lässt sich das Modell in LM Studio, llama.cpp oder Unsloth Desktop auf Systemen mit 16 bis 18 GB RAM ausführen. Verlustfreies 8-Bit-GGUF benötigt 24 GB. [5]

### Wie schneidet Inkling 2 Mini im Vergleich zu Qwen3.8-27B ab?

Im Artificial Analysis Intelligence Index v5.0 erreicht Inkling 2 Mini mit 20,1 Punkten denselben Wert wie Alibabas dichtes Qwen3.8-27B. Bei Benchmarks für agentengestütztes Programmieren und Recherchieren liegt es vorn, darunter DeepSWE v1.1 (48,2 % gegenüber 42,2 %), SWE-bench Verified (79,2 % gegenüber 77,8 %) und BrowseComp (79,0 % gegenüber 61,6 %). Mit 5,4 Milliarden effektiven Parameteraktivierungen pro Token gegenüber 27 Milliarden beim dichten Qwen-Modell benötigt Inkling 2 Mini rund ein 2,8stel des Rechenaufwands, erledigt die Aufgaben des Intelligence Index etwa viermal so schnell (9,0 gegenüber 38,2 Minuten) und kostet je Aufgabe rund ein Sechstel (0,59 gegenüber 3,53 US-Dollar). Qwen3.8-27B erzielt höhere Werte beim Abruf von Fakten aus den Modellgewichten ohne Werkzeuge (AA-Omniscience) und beim Befolgen von Chat-Anweisungen mit mehreren Vorgaben. [4]

### Was ist das zusammen mit Inkling 2 Mini veröffentlichte Modell TML-d24-varloop-research?

TML-d24-varloop-research ist ein Forschungs-Checkpoint mit offenen Gewichten, der die MoE-Architektur mit 24 Schichten von Inkling 2 Mini übernimmt. Er wurde für eine variable Anzahl von Durchläufen durch die mittleren zwölf Schichten trainiert, einstellbar über `loop_num_passes`. Das Training umfasste einen bis fünf Durchläufe, die Tests bis zu zehn. Thinking Machines Lab veröffentlichte das Modell, damit Forschende zur KI-Sicherheit und Interpretierbarkeit messen können, wie sich wiederholte Durchläufe im latenten Raum auf die Länge und Überwachbarkeit von Schlussfolgerungsketten sowie auf die Tiefe der Schlussfolgerungen auswirken. [2]

### Wie unterscheiden sich die Konfiguration DGX Spark TensorFold v3 und die 10,10 GB große EXL3-Variante vom Original-Checkpoint von Inkling 2 Mini?

Der Original-Checkpoint liegt in NVFP4/MXFP8 vor und ist rund 20 GB groß. Die Konfiguration v3 von Mia's AI Lab betreibt Inkling 2 Mini auf einem einzelnen NVIDIA DGX Spark mit 128 GB, der Zig-Engine von TensorFold und einem DFlash2-Entwurfsmodell. In den Prosatests erreichte sie mit einem Stream 72,5 Token/s und mit acht Streams insgesamt 229,9 Token/s. Die EXL3-Variante von grant-ai komprimiert das Modell samt Entwurfsmodell auf 10,10 GB auf dem Datenträger. Der maximale Speicherbedarf zur Laufzeit ist eine separate Messgröße. [7][8][9][11]

## Zitierfähige Sätze

- Thinking Machines Lab veröffentlichte Inkling 2 Mini am 20. November 2026 unter der Apache-2.0-Lizenz als Vision-Sprachmodell mit einer Mixture-of-Experts-Architektur mit Schleifen, 26,4 Milliarden Parametern und einem Kontextfenster von einer Million Token. [1][2][5]
- Die 24 physischen Decoderschichten von Inkling 2 Mini ergeben 48 logische Schichtanwendungen pro Token. Die Schichten 0 bis 5 werden einmal durchlaufen, die Schichten 6 bis 17 dreimal mit gemeinsamen Gewichten und Nachrichten über Attention-Residualverbindungen zwischen den Durchläufen und die Schichten 18 bis 23 einmal. Daraus ergeben sich 3,4 Milliarden unterschiedliche aktive Parameter und 5,4 Milliarden effektive Gewichtsaktivierungen pro Token. [1][2][5]
- Zur Komprimierung entfernte Thinking Machines zwei Drittel der Experten (von 384 auf 128 pro Schicht) und trainierte das Modell zunächst durch Wissensdestillation mit einer Billion Token aus einem größeren Inkling-Modell nach. Darauf folgte bestärkendes Lernen mit 2,2 Billionen Token. Das native Training der ersten 20 Schichten in NVFP4 und der letzten vier in MXFP8 ergibt einen Speicherbedarf von rund 20 GB. [1][2][3]
- In standardisierten Tests führt Inkling 2 Mini unter den Modellen mit offenen Gewichten und weniger als 100 Milliarden Parametern in DeepSWE v1.1 (48,2 %), SWE-bench Pro v2 Hard (77,9 %), SWE-bench Verified (79,2 %), BrowseComp (79,0 %), DeepSearchQA (85,3 %) und OmniDocBench v1.6 (92,8 %). Im Artificial Analysis Intelligence Index v5.0 erreicht es mit 20,1 Punkten denselben Wert wie Qwen3.8-27B. [1][3][4]
- In der Intelligence-per-Watt-Auswertung der Stanford University auf einem NVIDIA DGX Spark erzielte Inkling 2 Mini 0,703 Intelligenzeinheiten pro Joule und lag damit vor Qwen3.6-35B-A3B (0,430), Gemma-4-26B-A4B (0,159) und Qwen3.5-27B (0,036). [1][3]
- Experimente mit dem begleitenden Checkpoint TML-d24-varloop-research zeigten, dass eine Erhöhung von einem auf drei Schleifendurchläufe den Zeithorizont für Schlussfolgerungen ohne sichtbare CoT von 16 auf 37 Sekunden verlängerte. Die Schlussfolgerungsketten blieben nachvollziehbar, und Sabotage durch Agenten nahm nicht zu. [1][2][3]
- Zu den am 29. November 2026 gemeldeten Community-Implementierungen zählen die Konfiguration DGX Spark TensorFold v3 von Mia's AI Lab (72,5 Token/s mit einem Stream und 229,9 Token/s mit acht Streams bei Prosatests auf einem Derisked-Checkpoint, rund 69 Token/s mit dem Original-Checkpoint) und die auf einem M5 Ultra getestete EXL3-Variante von grant-ai mit 10,10 GB und 2,5 Bit pro Gewicht. [7][8][9]

## Zeitleiste

- 2018: Dehghani et al. veröffentlichen Universal Transformers und legen damit Grundlagen für rekurrente Transformer-Schichten mit gemeinsam genutzten Gewichten, auf die sich Thinking Machines Lab beruft. [1]
- 2026-11-20: Thinking Machines Lab veröffentlicht Inkling 2 Mini und den begleitenden Checkpoint TML-d24-varloop-research unter der Apache-2.0-Lizenz. Transformers, llama.cpp, MLX, SGLang, LM Studio und Unsloth unterstützen das Modell ab dem Veröffentlichungstag. [1]
- 2026-11-21: Unabhängige Benchmark-Analysen bestätigen, dass Inkling 2 Mini mit 20,1 Punkten auf der Pareto-Front des Artificial Analysis Intelligence Index v5.0 liegt. [3]
- 2026-11-29: Mia's AI Lab veröffentlicht die Konfiguration DGX Spark TensorFold v3, und grant-ai aktualisiert seine von Inkling 2 Mini abgeleitete EXL3-Variante mit 10,10 GB und 2,5 Bit pro Gewicht. [8][9]

## Quellen

1. Introducing Inkling 2 Mini - Thinking Machines Lab. Thinking Machines Lab. veröffentlicht 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (geprüft 2026-11-30; tier 3: official site)
2. Welcome Inkling 2 Mini, Cutting-edge Performance for your Local Setup. Hugging Face. veröffentlicht 2026-11-20. https://huggingface.co/blog/inkling2mini (geprüft 2026-11-30; tier 3: official site)
3. thinkingmachines/Inkling-2-Mini - Hugging Face Model Card. Thinking Machines Lab (Hugging Face). veröffentlicht 2026-11-20. https://huggingface.co/thinkingmachines/Inkling-2-Mini (geprüft 2026-11-30; tier 3: official site)
4. Thinking Machines has released Inkling 2 Mini, an open weights looped transformer. Artificial Analysis. veröffentlicht 2026-11-20. https://artificialanalysis.ai/articles/inkling-2-mini (geprüft 2026-11-30; tier 2: academic or news)
5. Inkling 2 Mini - LM Studio Model Directory. Element Labs (LM Studio). https://lmstudio.ai/models/inkling-2-mini (geprüft 2026-11-30; tier 3: official site)
6. Inkling 2 Mini - Run Locally Guide | Unsloth Documentation. Unsloth. https://unsloth.ai/docs/models/inkling-2-mini (geprüft 2026-11-30; tier 3: official site)
7. Inkling 2 Mini on one DGX Spark with TensorFold's Zig engine. Mia's AI Lab. https://mia-ai.net/models/Inkling-2-Mini-DGX-Spark-TensorFold (geprüft 2026-11-30; tier 2: academic or news)
8. MiaAI-Lab/Inkling-2-Mini-DGX-Spark-TensorFold (Recipe v3 Performance). GitHub (MiaAI-Lab). veröffentlicht 2026-11-29. https://github.com/MiaAI-Lab/Inkling-2-Mini-DGX-Spark-TensorFold#performance (geprüft 2026-11-30; tier 2: academic or news)
9. grant-ai/Inkling-2-Mini-EXL3 - Hugging Face. grant-ai (Hugging Face). veröffentlicht 2026-11-29. https://huggingface.co/grant-ai/Inkling-2-Mini-EXL3 (geprüft 2026-11-30; tier 2: academic or news)
10. DGX Spark User Guide. NVIDIA. https://docs.nvidia.com/dgx/dgx-spark/ (geprüft 2026-11-30; tier 3: official site)
11. Quantization concepts - Transformers Documentation. Hugging Face. https://huggingface.co/docs/transformers/en/quantization/concept_guide (geprüft 2026-11-30; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Inkling 2 Mini." Version 13997e9d, 2026-11-30. https://mimirwiki.com/de/wiki/inkling-2-mini
