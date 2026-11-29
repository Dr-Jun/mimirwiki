---
title: "LTX-2.5"
subtitle: "Generative Audio-Video-Modellfamilie von Lightricks für Videos mit mehreren Einstellungen in bis zu 4K, verfügbar über eine gehostete API, mit offenen Modellgewichten und über ComfyUI"
canonical_url: https://mimirwiki.com/de/wiki/ltx-2-5
language: de
page_class: entity
revision_sha256: b3491053dc1f8cda50e27b91232b887f08fbaf243d15550a37c56ae8dce0695b
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/ltx-2-5.md
  txt: https://mimirwiki.com/de/wiki/ltx-2-5.txt
  json: https://mimirwiki.com/de/wiki/ltx-2-5.json
  jsonld: https://mimirwiki.com/de/wiki/ltx-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/ltx-2-5
  ko: https://mimirwiki.com/ko/wiki/ltx-2-5
  ja: https://mimirwiki.com/ja/wiki/ltx-2-5
  zh: https://mimirwiki.com/zh/wiki/ltx-2-5
  es: https://mimirwiki.com/es/wiki/ltx-2-5
  fr: https://mimirwiki.com/fr/wiki/ltx-2-5
  pt: https://mimirwiki.com/pt/wiki/ltx-2-5
  ru: https://mimirwiki.com/ru/wiki/ltx-2-5
  it: https://mimirwiki.com/it/wiki/ltx-2-5
  hi: https://mimirwiki.com/hi/wiki/ltx-2-5
  ar: https://mimirwiki.com/ar/wiki/ltx-2-5
---

# LTX-2.5

> LTX-2.5 führt einen Diffusion Video Decoder und die native Generierung von Szenen mit mehreren Einstellungen ein, bei der Figuren und Stimmen über Schnitte hinweg konsistent bleiben. Das Modell erzeugt aus Text, Bildern oder Audio Videos in bis zu 4K und in fünf Seitenverhältnissen (16:9, 9:16, 1:1, 3:2 und 2:3). Lightricks stellt offene Modellgewichte unter der LTX-2.x Community License sowie Workflows für ComfyUI und LTX-Desktop bereit. Ein technischer Beitrag von Hugging Face vom 27. November 2026 zeigte, dass sich ein zehn Sekunden langer Clip mit Bild und Ton in 22 bis 23 Sekunden auf der Hälfte einer AWS-Trainium3-Instanz erzeugen ließ.

LTX-2.5 ist eine von Lightricks entwickelte Familie generativer KI-Modelle zur Erzeugung synchronisierter Video- und Audiospuren. Sie ist über die gehosteten API-Varianten ltx-2-5-fast und ltx-2-5-pro, als Checkpoints mit offenen Modellgewichten auf Hugging Face und über Integrationen für lokale Workflows verfügbar.

**Auch bekannt als:** Lightricks LTX-2.5, ltx-2-5-fast, ltx-2-5-pro

## Wichtige Fakten

- **Entwickler und Lizenz:** Lightricks veröffentlicht offene Modellgewichte auf Hugging Face unter dem `ltx-2.x-community-license-agreement`. (Stand 2026-11-29) [2]
- **Gehostete API-Varianten:** `ltx-2-5-fast` (schneller und kostengünstiger) und `ltx-2-5-pro` (höhere Bildqualität), bis zu 4K (Stand 2026-11-29) [1]
- **Kernfunktionen:** Erzeugung synchronisierter Video- und Audiospuren, Diffusion Video Decoder, native Generierung von Szenen mit mehreren Einstellungen und Videoerzeugung aus Text, Bildern oder Audio (Stand 2026-11-29) [1]
- **AWS-Trainium3-Benchmark (27. November 2026):** Nach dem Laden der Modelle erzeugte das Entwicklungsteam von Hugging Face einen zehn Sekunden langen Clip mit Bild und Ton in 22 bis 23 Sekunden auf der Hälfte einer `trn3.48xlarge`-Instanz mit insgesamt 64 NeuronCores. (Stand 2026-11-29) [3]

## Grunddaten

- **Modellfamilie:** LTX-2.5 (`ltx-2-5-fast`, `ltx-2-5-pro`, offene Modellgewichte) [1]
- **Entwickler:** Lightricks [2]
- **Modalitäten:** Text, Bilder, Audio oder Video als Eingabe, Video mit synchronisiertem Ton als Ausgabe [2]
- **Unterstützte Seitenverhältnisse:** 16:9, 9:16, 1:1, 3:2, 2:3 (bis zu 4K) [1]
- **Repository mit offenen Modellgewichten:** Hugging Face (`Lightricks/LTX-2.5`) [2]
- **Lizenz für offene Modellgewichte:** ltx-2.x-community-license-agreement [2]

## Modellarchitektur, Varianten und Generierung mehrerer Einstellungen

**LTX-2.5** ist eine Modellfamilie von Lightricks zur gemeinsamen Erzeugung von Video und Audio. Sie basiert auf einem **Diffusion Video Decoder** und einem verbesserten destillierten Modell. Die **native Generierung mehrerer Einstellungen** erzeugt in einem einzigen Durchlauf zusammenhängende Kameraeinstellungen, wobei Figuren, Beleuchtung, Bildstil und Stimmen über Schnitte hinweg konsistent bleiben [1][2].

In der Dokumentation zur gehosteten API bietet Lightricks LTX-2.5 in zwei Varianten an [1][5]: - **`ltx-2-5-fast`**: Auf hohe Geschwindigkeit und geringe Kosten ausgelegt. Die Variante unterstützt 720p und 1080p bei 24 oder 25 Bildern pro Sekunde (6 bis 20 Sekunden) und bei 48 oder 50 Bildern pro Sekunde (6 bis 10 Sekunden) sowie höhere Auflösungen bis zu 4K [1]. - **`ltx-2-5-pro`**: Auf höhere Bildqualität bei Auflösungen bis zu 4K ausgelegt. Unterstützt werden Querformat, Hochformat und quadratische Formate (`16:9`, `9:16`, `1:1`, `3:2` und `2:3`) [1].

Beide Varianten erzeugen Videos aus Text, Bildern oder Audio. Bei der Videoerzeugung aus Audio richtet sich die Dauer des Videos nach der Länge der Audioeingabe [1].

## Offene Modellgewichte und Bereitstellung für ComfyUI und LTX-Desktop

Neben der gehosteten LTX API und ihrem Änderungsprotokoll stellt Lightricks Checkpoints von **LTX-2.5** mit offenen Modellgewichten auf **Hugging Face** bereit (`Lightricks/LTX-2.5`, mit dem Tag `arxiv:2601.03233`). Sie stehen unter dem `ltx-2.x-community-license-agreement` und decken Generierungspipelines ab, die Text, Bilder, Audio oder Video als Vorgabe verwenden [2][4][5].

Für den lokalen oder selbst gehosteten Betrieb stehen Entwicklern die Open-Source-Dokumentation zu LTX von Lightricks, Beispielworkflows für Version 2.5 von **ComfyUI-LTXVideo** und die Dokumentation zu Modellen und LoRA in **LTX-Desktop** zur Verfügung [4][6][7].

## Fallstudie zum Betrieb auf AWS Trainium3 im November 2026

Am **27. November 2026** veröffentlichten die Hugging-Face-Entwickler David Corvoysier, Jingya Huang und Sayak Paul den technischen Blogbeitrag *Taking Trainium3 to the Track: Generating Videos with LTX-2.5*. Darin beschrieben sie, wie sie LTX-2.5 auf eine AWS-**Trainium3**-Instanz (`trn3.48xlarge` mit 64 NeuronCores) portierten und dafür optimierten [3].

Nach Angaben des Beitrags passte das Team zunächst die Pipeline an und lud die Modelle in den Speicher. Anschließend erzeugte es **einen zehn Sekunden langen Videoclip mit synchronisiertem Ton in 22 bis 23 Sekunden** und nutzte dafür die Hälfte der `trn3.48xlarge`-Instanz [3]. Das Ergebnis bezieht sich auf einen Test mit offenen Modellgewichten auf einem spezialisierten Beschleuniger und lässt sich keiner Tarifstufe der gehosteten Lightricks-API zuordnen [1][3].

## Nutzungswege im Vergleich und unbestätigte Vergleichsdaten

Die drei Wege unterscheiden sich in Betrieb und Anpassbarkeit. Die **gehostete LTX API** (`ltx-2-5-fast` und `ltx-2-5-pro`) stellt verwaltete Endpunkte bereit, deren Infrastruktur der Anbieter betreibt. Die **offenen Modellgewichte** (`Lightricks/LTX-2.5`, ComfyUI, LTX-Desktop) ermöglichen unter der Community-Lizenz Anpassungen und den Einsatz von LoRAs im lokalen oder selbst gehosteten Betrieb. Die Studie zu **AWS Trainium3** demonstriert den Betrieb auf dedizierten Cloud-Beschleunigern [1][2][3][6][7].

Mit Stand vom 29. November 2026 blieben unabhängige Benchmarks, die Trainium3 und konkurrierende GPU-Beschleuniger bei der Ausführung von LTX-2.5 unter gleichen Bedingungen vergleichen, ebenso unbestätigt wie vollständige Kompatibilitätsmatrizen über alle Versionen hinweg und Kostenvergleiche für den Einsatz als Dienst im Produktivbetrieb [3][5].

## Häufig gestellte Fragen

### Wie unterscheiden sich die gehostete API, die offenen Modellgewichte und die Fallstudie zu AWS Trainium3 bei LTX-2.5?

Die gehostete API bietet verwaltete Endpunkte für ltx-2-5-fast und ltx-2-5-pro mit Auflösungen bis zu 4K. Die offenen Modellgewichte auf Hugging Face stehen unter dem ltx-2.x-community-license-agreement und unterstützen selbst gehostete Workflows mit Python, ComfyUI und LTX-Desktop. Der Hugging-Face-Blogbeitrag vom 27. November 2026 beschreibt den Betrieb auf einem spezialisierten Beschleuniger. [1][2][3][6][7]

### Was bedeutet native Generierung mehrerer Einstellungen bei LTX-2.5?

Laut der Dokumentation von Lightricks kann LTX-2.5 in einem einzigen Generierungsdurchlauf mehrere zusammenhängende Kameraeinstellungen erzeugen. Figuren, Szenenbeleuchtung, Bildstil und Stimmen bleiben dabei über Schnitte hinweg konsistent. [1]

### Was berichtete Hugging Face über den Betrieb von LTX-2.5 auf AWS Trainium3?

In einem Beitrag vom 27. November 2026 berichteten Entwickler von Hugging Face, dass sie nach dem Laden der Modelle einen zehn Sekunden langen LTX-2.5-Clip mit synchronisiertem Ton in 22 bis 23 Sekunden erzeugten. Sie nutzten dafür die Hälfte einer AWS-Instanz vom Typ trn3.48xlarge mit insgesamt 64 NeuronCores. [3]

### Welche Lizenz gilt für das Repository mit offenen LTX-2.5-Modellgewichten auf Hugging Face?

Das Repository Lightricks/LTX-2.5 auf Hugging Face wird unter dem ltx-2.x-community-license-agreement bereitgestellt. [2][4]

## Zitierfähige Sätze

- Für LTX-2.5 bietet Lightricks die gehosteten API-Varianten ltx-2-5-fast und ltx-2-5-pro an. Sie unterstützen Videos mit synchronisiertem Ton in bis zu 4K und in fünf Seitenverhältnissen sowie die native Generierung von Szenen mit mehreren Einstellungen. [1][5]
- Die LTX-2.5-Checkpoints mit offenen Modellgewichten sind auf Hugging Face (Lightricks/LTX-2.5) unter dem ltx-2.x-community-license-agreement verfügbar. Ergänzend gibt es Open-Source-Dokumentation, ComfyUI-Workflows für Version 2.5 und die Dokumentation zu Modellen und LoRA in LTX-Desktop. [2][4][6][7]
- Am 27. November 2026 berichteten Entwickler von Hugging Face, dass sie nach dem Laden der Modelle einen zehn Sekunden langen LTX-2.5-Clip mit Bild und Ton in 22 bis 23 Sekunden erzeugten. Dafür nutzten sie die Hälfte einer AWS-Trainium3-Instanz vom Typ trn3.48xlarge mit insgesamt 64 NeuronCores. [3]
- Unabhängige Benchmarks zwischen verschiedenen Beschleunigern, die vollständige Kompatibilität zwischen den Versionen und Kostenvergleiche für LTX-2.5 als Dienst im Produktivbetrieb blieben mit Stand vom 29. November 2026 unbestätigt. [3][5]

## Zeitleiste

- 2026-11-27: Entwickler von Hugging Face veröffentlichen einen technischen Beitrag, der zeigt, wie LTX-2.5 auf der Hälfte einer AWS-Trainium3-Instanz vom Typ trn3.48xlarge in 22 bis 23 Sekunden einen zehn Sekunden langen Clip mit Bild und Ton erzeugt. [3]

## Quellen

1. LTX-2.5 | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/models/ltx-2-5/ (geprüft 2026-11-29; tier 3: official site)
2. Lightricks/LTX-2.5 Model Card. Lightricks (Hugging Face). https://huggingface.co/Lightricks/LTX-2.5 (geprüft 2026-11-29; tier 3: official site)
3. Taking Trainium3 to the Track: Generating Videos with LTX-2.5. Hugging Face Blog. veröffentlicht 2026-11-27. https://huggingface.co/blog/video-trainium3 (geprüft 2026-11-29; tier 2: academic or news)
4. LTX Open Source Documentation Overview. Lightricks (LTX Documentation). https://docs.ltx.io/open-source-model/getting-started/overview (geprüft 2026-11-29; tier 3: official site)
5. API Changelog | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/changelog/ (geprüft 2026-11-29; tier 3: official site)
6. ComfyUI-LTXVideo 2.5 Example Workflows README. GitHub (Lightricks/ComfyUI-LTXVideo). https://github.com/Lightricks/ComfyUI-LTXVideo/blob/master/example_workflows/2.5/README.md (geprüft 2026-11-29; tier 3: official site)
7. LTX-Desktop Models and LoRAs Documentation. GitHub (Lightricks/LTX-Desktop). https://github.com/Lightricks/LTX-Desktop/blob/main/docs/models-and-loras.md (geprüft 2026-11-29; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "LTX-2.5." Version b3491053, 2026-11-29. https://mimirwiki.com/de/wiki/ltx-2-5
