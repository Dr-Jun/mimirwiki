---
title: "Retrieval-Augmented Generation (RAG)"
subtitle: "KI-Architektur, die externe Dokumente abruft und als Grundlage für Antworten eines Sprachmodells nutzt"
canonical_url: https://mimirwiki.com/de/wiki/retrieval-augmented-generation
language: de
page_class: concept
revision_sha256: acb593a30a25181aedc7fb82f888389514d7b39283c88857515604011ce505a3
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/retrieval-augmented-generation.md
  txt: https://mimirwiki.com/de/wiki/retrieval-augmented-generation.txt
  json: https://mimirwiki.com/de/wiki/retrieval-augmented-generation.json
  jsonld: https://mimirwiki.com/de/wiki/retrieval-augmented-generation.jsonld
translations:
  en: https://mimirwiki.com/wiki/retrieval-augmented-generation
  ko: https://mimirwiki.com/ko/wiki/retrieval-augmented-generation
  ja: https://mimirwiki.com/ja/wiki/retrieval-augmented-generation
  zh: https://mimirwiki.com/zh/wiki/retrieval-augmented-generation
  es: https://mimirwiki.com/es/wiki/retrieval-augmented-generation
  fr: https://mimirwiki.com/fr/wiki/retrieval-augmented-generation
  pt: https://mimirwiki.com/pt/wiki/retrieval-augmented-generation
  ru: https://mimirwiki.com/ru/wiki/retrieval-augmented-generation
  it: https://mimirwiki.com/it/wiki/retrieval-augmented-generation
  hi: https://mimirwiki.com/hi/wiki/retrieval-augmented-generation
  ar: https://mimirwiki.com/ar/wiki/retrieval-augmented-generation
---

# Retrieval-Augmented Generation (RAG)

> Retrieval-Augmented Generation (RAG) kombiniert den Abruf externer Informationen mit einem generativen Sprachmodell, damit Antworten auf aktuellen oder fachspezifischen Quellen beruhen. Lewis et al. stellten das Verfahren im Mai 2020 vor und kombinierten die Suche in einem dichten Vektorindex (DPR) mit einem vortrainierten Sequenz-zu-Sequenz-Modell. Spätere Varianten nutzen In-Context-Prompting ohne zusätzliches Training, die Selbstprüfung von Self-RAG oder GraphRAG. Plattformen wie Azure AI Search und AWS Bedrock bewerten getrennt, wie relevant die abgerufenen Texte sind und wie genau die Antwort ihren Inhalt wiedergibt.

Retrieval-Augmented Generation (RAG) ist ein Verfahren, das für eine Anfrage relevante externe Dokumente oder Textpassagen abruft und sie einem Sprachmodell bei der Textgenerierung als Kontext bereitstellt.

**Auch bekannt als:** RAG, Retrieval Augmented Generation

## Wichtige Fakten

- **Grundlegende Publikation:** Lewis et al., arXiv:2005.11401 (22. Mai 2020) [1]
- **Grundlage des Informationsabrufs:** Dense Passage Retrieval (DPR, April 2020) [2]
- **Funktionsprinzip:** Relevante Textabschnitte abrufen und dem Generator als Kontext bereitstellen [1]
- **Wichtige Varianten:** In-Context RAG, Self-RAG, GraphRAG [4]
- **Cloud-Plattformen:** Azure AI Search, Amazon Bedrock Knowledge Bases [7]
- **Bewertungsprinzip:** Abrufqualität und Übereinstimmung der Antwort mit den Quellen getrennt messen [5]

## Grunddaten

- **Kategorie:** Verarbeitung natürlicher Sprache / KI-Architektur [5]
- **Ursprung:** Lewis et al. (2020) [1]
- **Speichertypen:** Parametrisch (Modellgewichte) und nichtparametrisch (Index) [1]
- **Prompting-Ansatz:** In-Context RALM (Ram et al., Januar 2023) [3]
- **Selbstreflexion:** Self-RAG (Asai et al., Oktober 2023) [4]
- **Graphbasierte Erweiterung:** GraphRAG (Edge et al., April 2024) [6]

## Ursprung und Funktionsweise

Lewis et al. formalisierten Retrieval-Augmented Generation (RAG) am 22. Mai 2020, um eine Einschränkung rein parametrischer Sprachmodelle zu beheben. Deren Faktenwissen wird beim Training festgelegt und lässt sich anschließend nur schwer überprüfen oder aktualisieren.[1] Ihr Ansatz koppelte ein vortrainiertes generatives Modell mit einem nichtparametrischen, per Dense Passage Retrieval (DPR) aufgebauten Index aus dichten Vektoren. Sie verglichen dabei zwei Varianten, bei denen die abgerufenen Dokumente die Generierung entweder auf Sequenzebene (RAG-Sequence) oder auf Tokenebene (RAG-Token) beeinflussen.[1][2]

## Weiterentwicklung durch In-Context RAG, Self-RAG und GraphRAG

Spätere Arbeiten entwickelten RAG weit über die gemeinsame Feinabstimmung der Komponenten hinaus. Die Arbeit zu In-Context Retrieval-Augmented Language Models (Ram et al., Januar 2023) zeigte, dass sich die Leistung steigern lässt, indem abgerufene Textpassagen direkt an den Anfang des Prompts eines Sprachmodells mit unveränderten Gewichten gesetzt werden. Der Generator muss dafür nicht erneut trainiert werden.[3]

Weiterentwickelte Architekturen ergänzten adaptive Steuerung und strukturierte Textkorpora. Bei **Self-RAG** (Asai et al., Oktober 2023) lernen Modelle, situationsabhängig zu entscheiden, wann sie Informationen abrufen, und ihre eigenen Ausgaben mithilfe von Reflexionstokens zu bewerten.[4] **GraphRAG** (Edge et al., April 2024) gewinnt aus dem Korpus Entitätsgraphen und Zusammenfassungen der darin erkannten Gruppen, um Fragen zum gesamten Korpus zu beantworten.[6] Eine Übersichtsarbeit von Gao et al. (Dezember 2023) unterscheidet die Entwicklungsstufen Naive RAG, Advanced RAG und Modular RAG.[5]

## Suchindizes und Wissensbasen im Produktivbetrieb

In den von Microsoft Learn (Azure AI Search) und Amazon Web Services (Amazon Bedrock Knowledge Bases) dokumentierten Unternehmensanwendungen übernehmen RAG-Pipelines Dokumente in einen durchsuchbaren Index oder eine Wissensbasis. Für jede Nutzeranfrage rufen sie die am höchsten eingestuften Belegpassagen ab und fügen diese Auszüge in den Prompt des Sprachmodells ein. Das Modell erstellt daraus eine auf den Quellen beruhende Antwort mit Quellenangaben.[7][8]

## Warum Abruf und Generierung getrennt bewertet werden

In einem RAG-System können an zwei Stellen Fehler auftreten. Die Abrufkomponente kann relevante oder aktuelle Dokumente übersehen. Bei der Generierung kann das Modell die abgerufenen Belege ignorieren oder verfälschen (Halluzination).[5][7] Daher unterscheiden Bewertungsverfahren zwischen Kennzahlen für den Abruf (Relevanz, Vollständigkeit des Abrufs bzw. Recall und Aktualität) und Kennzahlen für die Generierung (Übereinstimmung mit dem abgerufenen Kontext und Korrektheit der Antwort).[5]

Die in verschiedenen Forschungsarbeiten angegebenen Genauigkeitswerte sind nur dann direkt vergleichbar, wenn dieselben Datensätze und Bewertungsbedingungen zugrunde liegen. Im Produktivbetrieb muss zudem eigens geprüft werden, ob die Zugriffsbeschränkungen für Dokumente durchgesetzt werden und mit welcher Verzögerung der Index aktualisiert wird.[5][7][8]

## Häufig gestellte Fragen

### Was ruft RAG ab und wie beeinflusst das die Antwort des Modells?

Die Abrufkomponente durchsucht einen externen Index oder eine Wissensbasis nach Textpassagen, die für die Nutzeranfrage relevant sind. Sie stellt dem Sprachmodell diese Passagen als Kontext bereit, damit es seine Antwort auf diese Quellen stützt. [1][7][8]

### Warum werden bei RAG die Abrufqualität und die Korrektheit der Antwort getrennt bewertet?

Ein Fehler kann auftreten, weil die Abrufkomponente die passenden oder aktuellen Dokumente nicht gefunden hat oder weil das Sprachmodell trotz des passenden Kontexts halluziniert. [5][7]

### Wie unterscheiden sich In-Context RAG, Self-RAG und GraphRAG?

In-Context RAG fügt abgerufene Texte ohne erneutes Training direkt in Prompts ein. Bei Self-RAG entscheidet das Modell selbst, wann es Informationen abruft, und bewertet seine eigene Ausgabe. GraphRAG erstellt Entitätsgraphen, um Informationen aus dem gesamten Korpus zusammenzuführen. [3][4][6]

### Lassen sich die RAG-Benchmark-Ergebnisse verschiedener Arbeiten direkt vergleichen?

Nein. Die Genauigkeitswerte hängen vom zugrunde liegenden Korpus, von der Abrufkomponente, vom Generator und vom Bewertungsprotokoll ab. Im Produktivbetrieb müssen außerdem die Zugriffsberechtigungen und die Aktualität des Index geprüft werden. [5][7]

## Zitierfähige Sätze

- Lewis et al. (22. Mai 2020) führten RAG ein, indem sie ein vortrainiertes generatives Modell mit einem dichten Vektorindex (DPR) kombinierten. Sie verglichen Varianten, bei denen die abgerufenen Dokumente die Generierung auf Sequenzebene oder auf Tokenebene beeinflussen. [1][2]
- Spätere Forschungsarbeiten führten In-Context-Prompting ohne zusätzliches Training (2023), adaptiven Abruf und Selbstprüfung mit Self-RAG (2023) sowie die Zusammenfassung von Korpusinhalten anhand von Graphen mit GraphRAG (2024) ein. [3][4][6]
- Cloud-Plattformen wie Azure AI Search und Amazon Bedrock Knowledge Bases setzen RAG um, indem sie Unternehmensdaten indexieren und abgerufene Textpassagen in die Prompts großer Sprachmodelle (LLMs) einfügen. [7][8]
- Bei der Bewertung von RAG werden die Qualität des Abrufs (Relevanz und Aktualität) und die Übereinstimmung der generierten Ausgabe mit den abgerufenen Belegen getrennt beurteilt. [5][7]

## Zeitleiste

- 2020-04-10: Karpukhin et al. veröffentlichen Dense Passage Retrieval (DPR, arXiv:2004.04906). [2]
- 2020-05-22: Lewis et al. stellen Retrieval-Augmented Generation (RAG, arXiv:2005.11401) vor. [1]
- 2023-01-31: Ram et al. veröffentlichen ihre Arbeit zu In-Context Retrieval-Augmented Language Models (arXiv:2302.00083). [3]
- 2023-10-17: Asai et al. stellen Self-RAG mit adaptivem Informationsabruf und Selbstreflexion vor (arXiv:2310.11511). [4]
- 2024-04-24: Edge et al. veröffentlichen GraphRAG, das anhand von Dokumentgraphen auf die jeweilige Anfrage zugeschnittene Zusammenfassungen erstellt (arXiv:2404.16130). [6]

## Quellen

1. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al.). arXiv. veröffentlicht 2020-05-22. https://arxiv.org/abs/2005.11401 (geprüft 2026-12-04; tier 2: academic or news)
2. Dense Passage Retrieval for Open-Domain Question Answering (Karpukhin et al.). arXiv. veröffentlicht 2020-04-10. https://arxiv.org/abs/2004.04906 (geprüft 2026-12-04; tier 2: academic or news)
3. In-Context Retrieval-Augmented Language Models (Ram et al.). arXiv. veröffentlicht 2023-01-31. https://arxiv.org/abs/2302.00083 (geprüft 2026-12-04; tier 2: academic or news)
4. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection (Asai et al.). arXiv. veröffentlicht 2023-10-17. https://arxiv.org/abs/2310.11511 (geprüft 2026-12-04; tier 2: academic or news)
5. Retrieval-Augmented Generation for Large Language Models: A Survey (Gao et al.). arXiv. veröffentlicht 2023-12-18. https://arxiv.org/abs/2312.10997 (geprüft 2026-12-04; tier 2: academic or news)
6. From Local to Global: A Graph RAG Approach to Query-Focused Summarization (Edge et al.). arXiv. veröffentlicht 2024-04-24. https://arxiv.org/abs/2404.16130 (geprüft 2026-12-04; tier 2: academic or news)
7. Retrieval Augmented Generation (RAG) in Azure AI Search. Microsoft Learn. veröffentlicht 2026-11-17. https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview (geprüft 2026-12-04; tier 3: official site)
8. Retrieve Data and Generate AI Responses with Amazon Bedrock Knowledge Bases. Amazon Web Services (AWS). veröffentlicht 2026-01-01. https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html (geprüft 2026-12-04; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Retrieval-Augmented Generation (RAG)." Version acb593a3, 2026-12-04. https://mimirwiki.com/de/wiki/retrieval-augmented-generation
