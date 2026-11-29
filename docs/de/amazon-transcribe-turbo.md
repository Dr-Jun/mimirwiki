---
title: "Amazon Transcribe Turbo"
subtitle: "Die nächste Generation des Sprache-zu-Text-Modells von AWS in der öffentlichen Vorschau für Batch-, Streaming- und Sprachagenten-Workloads"
canonical_url: https://mimirwiki.com/de/wiki/amazon-transcribe-turbo
language: de
page_class: entity
revision_sha256: d80a93a1ecaa3b8a9874105dd52d9860dec70e037e86ffb7709f88a3a1c4c466
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/amazon-transcribe-turbo.md
  txt: https://mimirwiki.com/de/wiki/amazon-transcribe-turbo.txt
  json: https://mimirwiki.com/de/wiki/amazon-transcribe-turbo.json
  jsonld: https://mimirwiki.com/de/wiki/amazon-transcribe-turbo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-transcribe-turbo
  ko: https://mimirwiki.com/ko/wiki/amazon-transcribe-turbo
  ja: https://mimirwiki.com/ja/wiki/amazon-transcribe-turbo
  zh: https://mimirwiki.com/zh/wiki/amazon-transcribe-turbo
  es: https://mimirwiki.com/es/wiki/amazon-transcribe-turbo
  fr: https://mimirwiki.com/fr/wiki/amazon-transcribe-turbo
  pt: https://mimirwiki.com/pt/wiki/amazon-transcribe-turbo
  ru: https://mimirwiki.com/ru/wiki/amazon-transcribe-turbo
  it: https://mimirwiki.com/it/wiki/amazon-transcribe-turbo
  hi: https://mimirwiki.com/hi/wiki/amazon-transcribe-turbo
  ar: https://mimirwiki.com/ar/wiki/amazon-transcribe-turbo
---

# Amazon Transcribe Turbo

> Am 25. November 2026 in der Region US East (Ohio) als öffentliche Vorschau gestartet, zielt Amazon Transcribe Turbo auf höhere Transkriptionsgenauigkeit und schnellere Reaktionen von Sprachagenten im Batch- und Streaming-Modus. AWS berichtet für Batch-Jobs etwa 16 % weniger Wortfehler in Portugiesisch, Französisch, Italienisch, Deutsch, Spanisch und Arabisch sowie etwa 6 % weniger Zeichenfehler in Chinesisch, Japanisch und Koreanisch. Die Streaming-Vorschau ergänzt Semantic Turn-Taking und Runtime ASR Hints für Englisch und fünf europäische Sprachen.

Amazon Transcribe Turbo ist das Modell der nächsten Generation für automatische Spracherkennung (ASR) von Amazon Web Services innerhalb von Amazon Transcribe. Es wurde am 25. November 2026 in der öffentlichen Vorschau für Contact-Center-, IVR- (Interactive Voice Response) und konversationelle Sprachagenten-Workloads eingeführt.

**Auch bekannt als:** Transcribe Turbo, AWS Amazon Transcribe Turbo

## Wichtige Fakten

- **Anbieter und Dienst:** Amazon Web Services (AWS), Teil von Amazon Transcribe (Stand 2026-11-29) [1]
- **Datum und Region der öffentlichen Vorschau:** 25. November 2026; Region US East (Ohio) (Batch-Englisch ist bereits in den meisten AWS-Regionen allgemein verfügbar) (Stand 2026-11-29) [2]
- **Sprachen der Batch- bzw. Streaming-Vorschau:** Batch ergänzt Portugiesisch, Französisch, Italienisch, Deutsch, Spanisch, Arabisch, Chinesisch, Japanisch und Koreanisch; Streaming umfasst Englisch, Portugiesisch, Französisch, Italienisch, Deutsch und Spanisch (Stand 2026-11-29) [2]
- **Streaming-Funktionen für Sprachagenten:** Semantic Turn-Taking und Runtime ASR Hints (inline benutzerdefiniertes Vokabular) (Stand 2026-11-29) [2]

## Grunddaten

- **Produktname:** Amazon Transcribe Turbo [1]
- **Entwickler:** Amazon Web Services (AWS) [1]
- **Übergeordneter Dienst:** Amazon Transcribe [3]
- **Veröffentlichungsstatus:** Öffentliche Vorschau (25. November 2026, US East Ohio); Batch-Englisch in den meisten Regionen allgemein verfügbar [2]
- **Hauptanwendungsfälle:** Contact Center, IVR-Systeme und Echtzeit-Sprachagenten [2]

## Überblick innerhalb von Amazon Transcribe

**Amazon Transcribe Turbo** ist das Sprache-zu-Text-Modell der nächsten Generation für **Amazon Transcribe**, den verwalteten Dienst von AWS für automatische Spracherkennung (ASR), der Audiodateien und Live-Audiostreams in Text umwandelt [1][3][7]. Turbo wurde am **25. November 2026** in der AWS-Region **US East (Ohio)** als öffentliche Vorschau angekündigt und ist für Contact Center, IVR-Pipelines (Interactive Voice Response) und KI-Sprachagenten konzipiert [1][2].

Innerhalb der übergeordneten Architektur von Amazon Transcribe wählen Entwickler zwischen asynchroner **Batch-Transkription** (Verarbeitung gespeicherter Audiodateien) und **Streaming-Transkription** in Echtzeit (Senden von Live-Audio über HTTP/2- oder WebSocket-Verbindungen). Die Abrechnung erfolgt nach dem Pay-as-you-go-Preismodell von Amazon Transcribe [3][4][6][7].

## Verfügbarkeit der Sprachen im Batch- und Streaming-Modus sowie gemeldete Genauigkeit

Zum Start der öffentlichen Vorschau am 25. November 2026 hat AWS die Sprachabdeckung und die gemeldeten Genauigkeitsverbesserungen für Batch- und Streaming-Modus getrennt ausgewiesen [2][5]:

| Modus | Sprachabdeckung der Vorschau | Von AWS gemeldeter Genauigkeitsgewinn gegenüber dem bisherigen Produktionsmodell |
| --- | --- | --- |
| **Batch-Transkription** | Englisch (bei Turbo bereits in den meisten AWS-Regionen allgemein verfügbar); die Vorschau ergänzt Portugiesisch, Französisch, Italienisch, Deutsch, Spanisch, Arabisch, Chinesisch, Japanisch und Koreanisch | Etwa **16 % weniger Wortfehler** in Portugiesisch, Französisch, Italienisch, Deutsch, Spanisch und Arabisch; etwa **6 % weniger Zeichenfehler** in Chinesisch, Japanisch und Koreanisch [2] |
| **Streaming-Transkription** | Englisch, Portugiesisch, Französisch, Italienisch, Deutsch und Spanisch | Etwa **14 % weniger Wortfehler** im Englischen; etwa **11 % weniger Wortfehler** in Portugiesisch, Französisch, Italienisch, Deutsch und Spanisch [2] |

Laut AWS formatiert Turbo im Batch- und im Streaming-Modus gesprochene Elemente wie Telefonnummern, Datumsangaben und Zahlen in die standardisierte Schreibweise [2]. Zum Start der Vorschau ist **Koreanisch** in der Batch-Vorschau enthalten, nicht aber in der anfänglichen Streaming-Vorschau [2][5].

## Funktionen für Sprachagenten: Semantic Turn-Taking und Runtime ASR Hints

Für Sprachagenten im Echtzeit-Streaming führt Amazon Transcribe Turbo neben der regulären Streaming-Transkription zwei spezielle Funktionen ein [1][2][4]: - **Semantic Turn-Taking**: Ermöglicht Sprachagenten, das Ende der Äußerung eines Anrufers anhand des Inhalts und der Sprechweise zu erkennen, statt sich allein auf feste Stille-Timeouts zu verlassen [1][2]. - **Runtime ASR Hints**: Ermöglicht Client-Anwendungen, bei jedem Gesprächsschritt benutzerdefiniertes Vokabular und konversationellen Kontext inline zu übergeben, damit sich der Erkenner dynamisch an erwartete Namen, Codes oder Fachbegriffe anpasst [2].

## Regionale Verfügbarkeit, Preiskontext und offene Fragen

Während Batch-Englisch auf Turbo bereits in den meisten AWS-Regionen allgemein verfügbar ist, wurde die öffentliche Vorschau für die mehrsprachigen Batch- und Streaming-Funktionen von Turbo in der Region **US East (Ohio)** gestartet. Die allgemeinen Preise und die Funktionsverfügbarkeit von Amazon Transcribe sind in der Preisübersicht des Dienstes und den Sprachtabellen von AWS dokumentiert [2][5][6].

Stand 29. November 2026 hat die öffentliche Ankündigung von AWS weder ein Datum für die allgemeine Verfügbarkeit (General Availability, GA) der Vorschau-Funktionen bestätigt noch einen Zeitplan für die Erweiterung des Turbo-Streamings um Koreanisch oder weitere Sprachen. Ebenso fehlen unabhängige Benchmarks von Drittanbietern zur Genauigkeit über die internen Vergleiche von AWS hinaus [1][2].

## Häufig gestellte Fragen

### Wie unterscheidet sich die Sprachunterstützung zwischen Batch- und Streaming-Modus in der Vorschau von Amazon Transcribe Turbo?

Zum Start der öffentlichen Vorschau am 25. November 2026 umfasst Batch-Turbo Englisch (bereits in den meisten AWS-Regionen allgemein verfügbar) sowie Portugiesisch, Französisch, Italienisch, Deutsch, Spanisch, Arabisch, Chinesisch, Japanisch und Koreanisch. Die Streaming-Vorschau von Turbo umfasst Englisch, Portugiesisch, Französisch, Italienisch, Deutsch und Spanisch, sodass Koreanisch zunächst nur im Batch-Modus verfügbar ist. [2][5]

### Welche Genauigkeitsverbesserungen hat AWS für Amazon Transcribe Turbo gemeldet?

Im Vergleich zum bisherigen Produktionsmodell meldete AWS für die Batch-Transkription etwa 16 % weniger Wortfehler in Portugiesisch, Französisch, Italienisch, Deutsch, Spanisch und Arabisch sowie etwa 6 % weniger Zeichenfehler in Chinesisch, Japanisch und Koreanisch. Für das Streaming nannte AWS etwa 14 % weniger Wortfehler im Englischen und etwa 11 % weniger in den fünf europäischen Sprachen. [2]

### Welche neuen Funktionen für Sprachagenten bietet Amazon Transcribe Turbo für Streaming?

Turbo bietet Semantic Turn-Taking, das erkennt, wann ein Sprecher fertig ist, anhand von Bedeutung und Sprechweise statt allein anhand von Stille, sowie Runtime ASR Hints, mit denen Anwendungen inline benutzerdefiniertes Vokabular und kontextbezogene Informationen pro Gesprächsschritt übergeben können. [1][2]

### Wo ist die öffentliche Vorschau von Amazon Transcribe Turbo verfügbar?

Die öffentliche Vorschau wurde am 25. November 2026 in der AWS-Region US East (Ohio) gestartet, während Batch-Englisch auf Turbo bereits in den meisten AWS-Regionen allgemein verfügbar ist. [2]

## Zitierfähige Sätze

- Am 25. November 2026 hat AWS Amazon Transcribe Turbo für Batch- und Streaming-Transkription in der öffentlichen Vorschau in der Region US East (Ohio) gestartet. [1][2]
- AWS berichtet, dass Amazon Transcribe Turbo im Batch-Modus Wortfehler um etwa 16 % in Portugiesisch, Französisch, Italienisch, Deutsch, Spanisch und Arabisch sowie Zeichenfehler um etwa 6 % in Chinesisch, Japanisch und Koreanisch reduziert. Im Streaming reduziert es Wortfehler um etwa 14 % im Englischen und um 11 % in fünf europäischen Sprachen. [2]
- Das Streaming von Amazon Transcribe Turbo führt für Sprachagenten Semantic Turn-Taking und Runtime ASR Hints mit inline benutzerdefiniertem Vokabular ein. [1][2][4]
- Amazon Transcribe bietet verwaltete Dienste für Batch- und Echtzeit-Streaming-Sprache-zu-Text mit dokumentierten sprachspezifischen Funktionen und einem Pay-as-you-go-Preismodell. [3][5][6][7]

## Zeitleiste

- 2026-11-25: AWS startet Amazon Transcribe Turbo in der öffentlichen Vorschau in US East (Ohio) mit mehrsprachigen Verbesserungen für Batch und Streaming, Semantic Turn-Taking und Runtime ASR Hints. [1][2]

## Quellen

1. Amazon Transcribe Turbo: more accurate transcripts and natural turn-taking for voice agents, now in public preview. Amazon Web Services (AWS). veröffentlicht 2026-11-25. https://aws.amazon.com/about-aws/whats-new/2026/11/transcribe-turbo-preview/ (geprüft 2026-11-29; tier 3: official site)
2. Getting Started With Amazon Transcribe Turbo and Voice Agent Features. AWS Builder Center. veröffentlicht 2026-11-25. https://builder.aws.com/content/3MbnTQKvOMxTZQbm34D6XV7hv8q/getting-started-with-amazon-transcribe-turbo-and-voice-agent-features (geprüft 2026-11-29; tier 3: official site)
3. What is Amazon Transcribe? - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html (geprüft 2026-11-29; tier 3: official site)
4. Transcribing streaming audio - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/streaming.html (geprüft 2026-11-29; tier 3: official site)
5. Supported languages and language-specific features - Amazon Transcribe. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html (geprüft 2026-11-29; tier 3: official site)
6. Amazon Transcribe Pricing. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/pricing/ (geprüft 2026-11-29; tier 3: official site)
7. Amazon Transcribe - Speech to Text. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/ (geprüft 2026-11-29; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Amazon Transcribe Turbo." Version d80a93a1, 2026-11-29. https://mimirwiki.com/de/wiki/amazon-transcribe-turbo
