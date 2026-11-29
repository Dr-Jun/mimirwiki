---
title: "Generative Engine Optimization"
subtitle: "Methoden und Kennzahlen zur Verbesserung der Sichtbarkeit und Zitierung von Webinhalten in Antworten generativer KI-Suchsysteme"
canonical_url: https://mimirwiki.com/de/wiki/generative-engine-optimization
language: de
page_class: concept
revision_sha256: 4321bc334c56e4c192d2f09226be301dc690340e0eb1aa77f02f416ecb94bcd8
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/de/wiki/generative-engine-optimization.md
  txt: https://mimirwiki.com/de/wiki/generative-engine-optimization.txt
  json: https://mimirwiki.com/de/wiki/generative-engine-optimization.json
  jsonld: https://mimirwiki.com/de/wiki/generative-engine-optimization.jsonld
translations:
  en: https://mimirwiki.com/wiki/generative-engine-optimization
  ko: https://mimirwiki.com/ko/wiki/generative-engine-optimization
  ja: https://mimirwiki.com/ja/wiki/generative-engine-optimization
  zh: https://mimirwiki.com/zh/wiki/generative-engine-optimization
  es: https://mimirwiki.com/es/wiki/generative-engine-optimization
  fr: https://mimirwiki.com/fr/wiki/generative-engine-optimization
  pt: https://mimirwiki.com/pt/wiki/generative-engine-optimization
  ru: https://mimirwiki.com/ru/wiki/generative-engine-optimization
  it: https://mimirwiki.com/it/wiki/generative-engine-optimization
  hi: https://mimirwiki.com/hi/wiki/generative-engine-optimization
  ar: https://mimirwiki.com/ar/wiki/generative-engine-optimization
---

# Generative Engine Optimization

> Generative Engine Optimization (GEO) bezeichnet eine Reihe inhaltlicher und struktureller Methoden, die die Sichtbarkeit und Zitierung von Webquellen in Antworten von KI-Suchsystemen erhöhen sollen. Der Begriff wurde im November 2023 von Aggarwal et al. zusammen mit dem Benchmark GEO-bench geprägt. GEO betrifft mehrstufige Retrieval- und Generierungspipelines, bei denen die gemessenen Effekte vom Retrieval-Status und von der Domäne abhängen.

Generative Engine Optimization (GEO) ist ein Paradigma der Webinhaltsoptimierung, das darauf abzielt, die Präsenz, Zitierwahrscheinlichkeit und Prominenz von Quelldokumenten in Antworten zu erhöhen, die von generativen Suchmaschinen synthetisiert werden. Pranjal Aggarwal, Vishvak Murahari, Tanmay Rajpurohit, Ashwin Kalyan, Karthik Narasimhan und Ameet Deshpande haben den Begriff am 16. November 2023 in arXiv:2311.09735 formal eingeführt. Die Arbeit wurde für die 30th ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD 2024) angenommen. Konventionelle Suchmaschinen liefern gerankte Linklisten. Generative Engines hingegen rufen Webdokumente über Suchbackends ab und nutzen große Sprachmodelle (LLMs), um fundierte, natürlichsprachliche Antworten mit eingebetteten Inline-Zitaten zu erzeugen. Eine kritische Übersichtsarbeit vom Juli 2026 beschreibt GEO als stochastische, nur teilweise beobachtbare Pipeline, die Crawling und Indexierung, Retrieval, Reranking, Zitierung und Faktentreue umfasst. Laut der Dokumentation von Google Search Central gelten für die KI-Funktionen der Google-Suche Stand 23. November 2026 die bestehenden technischen Anforderungen der Suche und die SEO-Grundlagen, ohne dass gesonderte Optimierungen nötig sind.

**Auch bekannt als:** GEO, Answer Engine Optimization, Conversational SEO

## Wichtige Fakten

- **Erstmals vorgeschlagen:** 2023-11-16 (arXiv:2311.09735; angenommen für KDD 2024) [1]
- **Urheber:** Aggarwal, Murahari, Rajpurohit, Kalyan, Narasimhan und Deshpande [1]
- **Erster Benchmark:** GEO-bench (10.000 Anfragen aus verschiedenen Domänen) [2]
- **Grundlegende Benchmark-Gewinne:** Bis zu 40 % Sichtbarkeitssteigerung in Benchmark-Tests; bis zu 37 % bei Perplexity.ai (Stand 2024-06-28) [2]
- **Anforderungen der Google-Suche:** Keine zusätzlichen technischen Anforderungen und keine speziellen Optimierungen über die technischen Anforderungen der Suche hinaus (Stand 2026-11-23) [7]

## Grunddaten

- **Typ:** Paradigma der Informationsbeschaffung und Webinhaltsoptimierung [1]
- **Abkürzung:** GEO [1]
- **Erstmals vorgeschlagen:** 2023-11-16 (arXiv:2311.09735 v1) [1]
- **Konferenzveröffentlichung:** 30th ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD '24), 25. bis 29. August 2024 [2]
- **Urheber:** Pranjal Aggarwal, Vishvak Murahari, Tanmay Rajpurohit, Ashwin Kalyan, Karthik Narasimhan, Ameet Deshpande [1]
- **Zugehörigkeiten der Autoren:** Indian Institute of Technology Delhi; Princeton University; unabhängige Forschende [2]
- **Erster Benchmark:** GEO-bench (10.000 mehrdomänige Nutzeranfragen) [2]
- **Ausgewertetes Literaturkorpus:** 45 Studien von November 2023 bis Juli 2026 (Martinez, 2026) (Stand 2026-07-15) [5]
- **Ergebnis der strukturellen Optimierung:** 17,3 % Gewinn bei der Zitationsrate und 18,5 % Gewinn bei der subjektiven Qualität über sechs Engines (GEO-SFE) (Stand 2026-03-31) [4]
- **Leitlinien der Google-Suche:** Die üblichen SEO-Grundlagen und die Snippet-Eignung gelten für AI Overviews und AI Mode (Stand 2026-11-23) [7]

## Was Generative Engine Optimization ist

Generative Engine Optimization (GEO) ist ein Rahmenwerk zur Verbesserung der Art und Weise, wie Webinhalte in Antworten generativer Suchmaschinen erscheinen und dort zugeschrieben werden.[1][2] Pranjal Aggarwal, Vishvak Murahari, Tanmay Rajpurohit, Ashwin Kalyan, Karthik Narasimhan und Ameet Deshpande prägten den Begriff in Version 1 ihres Preprints `arXiv:2311.09735` am 16. November 2023. Am 28. Juni 2024 veröffentlichten sie Revision v3 und legten die Arbeit in den Proceedings der 30th ACM SIGKDD Conference on Knowledge Discovery and Data Mining (KDD '24) vor, die vom 25. bis 29. August 2024 in Barcelona stattfand.[1][2] Die Autoren waren dem Indian Institute of Technology Delhi und der Princeton University zugehörig sowie als unabhängige Forschende in Seattle tätig.[2]

Die Arbeit formalisiert generative Engines (GEs) als Suchsysteme, die ein Suchmaschinen-Backend mit mehreren großen Sprachmodellen (LLMs) kombinieren. Als eingesetzte Beispiele nennt sie BingChat, Googles SGE und [Perplexity](https://mimirwiki.com/de/wiki/perplexity) (Perplexity.ai).[2] Formal bildet eine generative Engine eine Nutzeranfrage und optional einen Personalisierungskontext über modulare Schritte auf eine natürlichsprachliche Antwort ab. Ein Modell zur Umformulierung der Anfrage erweitert die Eingabe in Teilanfragen. Eine Suchmaschine ruft gerankte Webquellen ab, ein Zusammenfassungsmodell verdichtet jede Quelle, und ein Modell zur Antwortgenerierung schreibt eine strukturierte Antwort mit eingebetteten Inline-Zitaten.[2] Inline-Attribution gibt Nutzern die Möglichkeit, Aussagen zu überprüfen, und wirkt Halluzinationen von LLMs entgegen. Bewertet wird sie anhand des Citation Recall (ob Aussagen durch relevante Zitate gestützt werden) und der Citation Precision (ob die angehängten Zitate die Aussagen tatsächlich stützen).[2]

Generative Engine Optimization adressiert ein strukturelles Anliegen von Website-Betreibern und Content-Publishern.[1][2] Direkt synthetisierte Antworten verringern den Bedarf der Nutzer, auf Quellwebsites zu klicken, was den organischen Referral-Traffic senken kann. Proprietäre Generierungspipelines schränken zudem die Einsicht der Urheber darin ein, wie Seiten aufgenommen und zitiert werden.[2] Martinez' Übersicht aus dem Jahr 2026 durchsuchte die Literatur mit Suchbegriffsfamilien wie Answer Engine Optimization, Conversational SEO, AI-Suchsichtbarkeit und Citation Absorption.[6]

## Generative-Engine-Optimization-Rahmenwerk, Metriken und GEO-bench

Generative Engine Optimization (GEO) wurde von Aggarwal et al. zunächst als Black-Box-Optimierungsrahmen formalisiert. Dieser nimmt eine Quellwebseite als Eingabe und gibt eine überarbeitete Version mit angepasster Darstellung, angepasstem Textstil und Inhalt aus, um die Sichtbarkeit in proprietären generativen Engines zu erhöhen.[1][2] In dieser Formulierung will ein Publisher die Sichtbarkeits- bzw. Impressionsfunktion seiner Zitation innerhalb einer generierten Antwort maximieren. Die generative Engine wiederum wägt Zitations-Impression und Anfragerelevanz über eine undurchsichtige interne Funktion ab.[2]

Sichtbarkeit in generativen Engines unterscheidet sich vom durchschnittlichen Rang in konventionellen Suchergebnissen, wo Seiten in einer linearen Liste erscheinen.[2] Generative Antworten präsentieren strukturierte Prosa, die mehrere Inline-Zitate mit unterschiedlichen Passagenlängen, Platzierungen und Stilen verschachtelt.[2] Um die Attribution über diese Dimensionen hinweg zu bewerten, definiert das GEO-Rahmenwerk anpassbare Sichtbarkeitsmetriken. Diese erfassen Relevanz und Zitationseinfluss aus objektiver und subjektiver Perspektive.[2]

Um GEO-Strategien systematisch zu testen, veröffentlichten Aggarwal et al. GEO-bench, einen Benchmark mit 10.000 Nutzeranfragen aus verschiedenen Domänen, die jeweils mit relevanten Webquellen gepaart sind.[1][2] In den GEO-bench-Auswertungen berichteten die Autoren, dass GEO-Methoden die Quellensichtbarkeit um bis zu 40 % steigerten.[1][2] Das Hinzufügen von Quellenangaben, Direktzitaten aus relevanten Quellen und Statistiken führte über verschiedene Anfragen hinweg zu Sichtbarkeitssteigerungen von über 40 %. Die Wirksamkeit der Strategien variierte dabei erheblich je nach Domäne.[1][2] Die Autoren evaluierten ihre Methoden außerdem auf [Perplexity](https://mimirwiki.com/de/wiki/perplexity) (Perplexity.ai) als eingesetzter generativer Engine und berichteten Sichtbarkeitsgewinne von bis zu 37 %.[2]

## Empirische Studien zur Generative Engine Optimization in den Jahren 2025 und 2026

Die Forschung zur Generative Engine Optimization wurde 2025 und 2026 deutlich ausgeweitet. Sie umfasst nun kommerzielle KI-Suchplattformen, die Dokumentstruktur und methodische Audits.[3][4][5] Drei arXiv-Papiere vom September 2025 bis Juli 2026 veranschaulichen den Übergang von einzelnen benchmarkbasierten Inhaltsänderungen zu Vergleichen mehrerer Engines, strukturellem Engineering und kritischer Synthese.[3][4][5]

| Studie | Datum | Umfang | Zentrale berichtete Ergebnisse |
| --- | --- | --- | --- |
| Aggarwal et al. (arXiv:2311.09735 / KDD '24) | 2023-11-16 (v3: 2024-06-28) | GEO-bench mit 10.000 Anfragen und Perplexity.ai | Bis zu 40 % Sichtbarkeitsgewinn in Benchmark-Tests; über 40 % durch Quellenangaben, Direktzitate und Statistiken; bis zu 37 % bei Perplexity.ai.[1][2] |
| Chen et al. (arXiv:2509.08919) | 2025-09-10 | ChatGPT, Perplexity und Gemini im Vergleich zur Google-Suche über Branchen, Sprachen und Paraphrasen | Systematische Verzerrung zugunsten von Earned Media Dritter gegenüber markeneigenen und Social-Media-Quellen; große Unterschiede zwischen den Engines bei Domänenvielfalt, Aktualität und Empfindlichkeit gegenüber Formulierungen.[3] |
| Yu et al. (arXiv:2603.29979) | 2026-03-31 | Strukturelles Feature-Engineering (GEO-SFE) über sechs generative Engines | Optimierung auf Makro-, Meso- und Mikrostruktur steigerte die Zitationsrate um 17,3 % und die subjektive Qualität um 18,5 %, bei Erhalt der semantischen Integrität.[4] |
| Martinez (arXiv:2607.14035) | 2026-07-15 | Kritische Scoping-Übersicht über 45 Studien (November 2023 bis Juli 2026) | Modelliert GEO als mehrstufige stochastische Pipeline. Findet Belege, die sich auf bereits abgerufene Quellen konzentrieren, ohne stabilen plattformübergreifenden kausalen Effekt auf organische Auffindbarkeit oder Traffic.[5][6] |

Im September 2025 verglichen Mahe Chen, Xiaoxuan Wang, Kaiwen Chen und Nick Koudas [ChatGPT](https://mimirwiki.com/de/wiki/chatgpt), [Perplexity](https://mimirwiki.com/de/wiki/perplexity) und [Google Gemini](https://mimirwiki.com/de/wiki/google-gemini) mit der traditionellen Google-Websuche über mehrere Branchen, Sprachen und Anfrageparaphrasen.[3] Ihre kontrollierten Experimente ergaben, dass KI-Suchmaschinen eine systematische Verzerrung zugunsten von Earned Media (maßgeblichen Drittquellen) gegenüber markeneigenen und Social-Media-Inhalten aufweisen. Googles ausgewogenere Quellenmischung steht dem entgegen.[3] Die Studie dokumentierte außerdem erhebliche Unterschiede zwischen KI-Suchdiensten hinsichtlich Domänenvielfalt, Aktualität, sprachübergreifender Stabilität und Empfindlichkeit gegenüber Formulierungen. Daraus leiteten die Autoren vier Prioritäten für die Praxis ab: Inhalte für maschinelle Scannbarkeit und Begründung strukturieren, eine Earned-Media-Präsenz aufbauen, Taktiken nach Engine und Sprache zuschneiden sowie bei Nischenseiten die Verzerrung zugunsten großer Marken (Big-Brand-Bias) berücksichtigen.[3]

Im März 2026 stellten Junwei Yu, Mufeng Yang, Yepeng Ding und Hiroyuki Sato GEO-SFE vor, ein Framework für strukturelles Feature-Engineering, das neben semantischen Textänderungen auch das Dokumentlayout adressiert.[4] GEO-SFE zerlegt die Struktur von Webseiten in drei hierarchische Ebenen: Makrostruktur (Dokumentarchitektur), Mesostruktur (Informationsgliederung bzw. Chunking) und Mikrostruktur (visuelle Hervorhebung).[4] Bei der Auswertung architekturbewusster Strategien über sechs generative Engines berichteten die Autoren konsistente Verbesserungen von 17,3 % bei der Zitationsrate und 18,5 % bei der subjektiven Qualität, bei Erhalt der semantischen Integrität.[4]

Im Juli 2026 veröffentlichte Olivier Martinez eine kritische Scoping-Übersicht über 45 GEO-Studien, die zwischen dem 16. November 2023 und dem 14. Juli 2026 veröffentlicht oder angenommen wurden. Sie berücksichtigt außerdem einen früheren Preprint, der im Dezember 2023 auf EMNLP erschien, sowie einschlägige Literatur zur Evaluation von Retrieval-Augmented Generation.[5][6] Die Übersicht formalisiert GEO als mehrstufige Pipeline, die Search Activation, Crawling und Indexierung, Retrieval, Reranking und Kontextallokation, Zitierung, Prominenz, faktische Absorption, Faktentreue und Nutzerverhalten umfasst. Ergänzt wird dies durch einen Sichtbarkeitsvektor, der Auffindbarkeit, Zitierung, Absorption und wirtschaftliche Ergebnisse voneinander trennt.[5]

## Generative Engine Optimization und SEO, RAG, robots.txt und llms.txt

Generative Engine Optimization überschneidet sich mit Suchmaschinenoptimierung (SEO), Retrieval-Augmented Generation (RAG), Crawler-Zugriffskontrollen und neuen maschinenlesbaren Publikationskonventionen.[2][5][7][9] Konventionelle SEO zielt darauf ab, Seitenrankings in Linklisten zu verbessern. GEO richtet sich dagegen darauf, wie Sprachmodelle abgerufene Seiten aufnehmen, zusammenfassen und zitieren.[2] Da generative Suchmaschinen auf zugrunde liegende Suchindizes und Retrieval-Modelle angewiesen sind, bleiben vorgelagerte SEO-Mechanismen mit den nachgelagerten Zitationsergebnissen gekoppelt.[5][7] Martinez' Übersicht von 2026 merkt an, dass Eingriffe eine Pipelinestufe verbessern und dabei eine andere beeinträchtigen können. Insbesondere können Umformulierungen, die eng auf Zitierung zugeschnitten sind, das vorgelagerte Retrieval verschlechtern.[5][6]

Crawler-Zugriffsregeln bestimmen, ob Webinhalte überhaupt in generative Suchindizes gelangen.[7][9] Nach der [robots.txt](https://mimirwiki.com/de/wiki/robots-txt)-Konvention legen Website-Betreiber fest, welcher automatisierte Zugriff für Suchindexierungs-Bots und Crawler zulässig ist.[9] Google Search Central legt fest, dass das Zulassen von Crawling in `robots.txt` sowie auf Ebene von Content Delivery Networks (CDN) oder Hosting weiterhin eine grundlegende Voraussetzung dafür ist, in KI-Suchfunktionen zu erscheinen.[7] [OpenAI](https://mimirwiki.com/de/wiki/openai) pflegt eine separate Entwicklerdokumentation, die ihre Webcrawler beschreibt.[10] Auf der Ebene der Netzwerkinfrastruktur kündigte [Cloudflare](https://mimirwiki.com/de/wiki/cloudflare) am 1. Juli 2026 Traffic-Management-Optionen an, die allen Kunden zur Verfügung stehen. Sie trennen KI-Traffic in drei eigenständige Kategorien: Suche, Agenten und Training.[11]

Publisher diskutieren außerdem [llms.txt](https://mimirwiki.com/de/wiki/llms-txt), eine Web-Konvention, die Jeremy Howard am 3. September 2024 vorschlug und am 10. August 2026 auf Version 2 aktualisierte.[9] Der Vorschlag definiert eine kuratierte Markdown-Übersichtsdatei, die unter `/llms.txt` oder einem Unterpfad wie `/docs/llms.txt` abgelegt wird. Ergänzt wird sie durch saubere `.md`-Versionen einzelner Seiten, die über HTML-`<link>`-Elemente oder HTTP-`Link`-Header mit den Linkbeziehungen `alternate` (`type="text/markdown"`) und `describedby` gefunden werden.[9] Der Vorschlag grenzt `llms.txt` von `robots.txt` ab, das Crawler-Berechtigungen regelt, sowie von Sitemaps (`sitemap.xml`). Sitemaps listen alle indexierbaren, für Menschen lesbaren Seiten auf und sind insgesamt meist zu groß für ein LLM-Kontextfenster.[9] Außerdem vermeidet er das in RFC 8615 definierte Präfix `/.well-known/` auf Root-Ebene des Ursprungs, damit Autoren auf geteilten Hostings pfadbezogene Dateien veröffentlichen können.[9] Laut der Spezifikation v2 vom August 2026 wurde `llms.txt` bisher vor allem zur Inferenzzeit verwendet. Dokumentationsplattformen wie Mintlify und GitBook erzeugen die Datei automatisch. [OpenAI](https://mimirwiki.com/de/wiki/openai), [Anthropic](https://mimirwiki.com/de/wiki/anthropic) und Googles Gemini veröffentlichen `llms.txt`-Dateien für ihre Entwicklerdokumentation. Die Crawler-Dokumentationsseite von OpenAI verweist selbst auf `llms.txt` und `.md`-Seiten-URLs.[9][10]

## Plattformhinweise zur Generative Engine Optimization

Generative Engine Optimization hat explizite Hinweise der Google Search Central zu AI Overviews und AI Mode in der Google-Suche hervorgebracht.[7][8] Laut der offiziellen Dokumentation von Google vom 23. November 2026 bleiben grundlegende SEO-Praktiken für KI-Funktionen der Google-Suche relevant. Website-Betreiber benötigen keine zusätzlichen technischen Anforderungen und keine speziellen Optimierungen, um in AI Overviews oder AI Mode zu erscheinen.[7] Damit eine Seite als unterstützender Link in einer dieser Funktionen infrage kommt, muss sie indexiert und gemäß den üblichen technischen Anforderungen der Suche mit einem Snippet in der Google-Suche erscheinen können. Dies garantiert jedoch weder Crawling, Indexierung noch Auslieferung.[7]

Google beschreibt AI Overviews als Zusammenfassungen für Anfragen, bei denen eine Übersicht über die klassische Suche hinaus einen Mehrwert bietet. Laut Google werden sie häufig nicht ausgelöst. AI Mode wird als besonders hilfreich für Anfragen beschrieben, die weitere Erkundung, Schlussfolgerungen oder komplexe Vergleiche erfordern.[7] Beide Funktionen können eine Technik namens „Query Fan-out“ anwenden. Dabei werden während der Antwortgenerierung mehrere verwandte Suchen über Teilthemen und Datenquellen hinweg ausgeführt, um eine breitere Menge unterstützender Webseiten zu finden.[7] Da AI Overviews und AI Mode auf unterschiedlichen Modellen und Verfahren beruhen können, können die angezeigten Antworten und unterstützenden Links variieren.[7]

Google nennt die fortbestehenden SEO-Grundlagen, die für KI-Suchfunktionen gelten:[7]

- Crawling in `robots.txt` sowie in CDN- oder Hosting-Infrastruktur zulassen
- Seiten über interne Website-Links auffindbar machen
- Eine gute Seitenerfahrung bieten und wichtige Inhalte in Textform verfügbar halten
- Texte gegebenenfalls durch hochwertige Bilder und Videos ergänzen
- Sicherstellen, dass strukturierte Daten mit dem sichtbaren Text der Seite übereinstimmen
- Informationen im Merchant Center und im Unternehmensprofil aktuell halten

Im Google Search Central Blog veröffentlichte Google im Mai 2025 Hinweise zur Inhaltsperformance in seinen KI-Sucherlebnissen. Im Mai 2026 kündigte Google eine eigene Ressource zur Optimierung für generative KI in der Google-Suche an, und im Juni 2026 führte es Search Generative AI Performance Reports in der Search Console ein.[8]

## Methodische Grenzen und Evidenzgrenzen der Generative Engine Optimization

Generative Engine Optimization stößt auf erhebliche methodische und empirische Grenzen, die in Audits aus den Jahren 2025 und 2026 dokumentiert sind.[3][5][6] In seiner kritischen Übersicht vom Juli 2026 über 45 Studien weist Olivier Martinez darauf hin, dass kommerzielle Behauptungen die Angabe von Aggarwal et al. zu bis zu 40 % Sichtbarkeit zu einem allgemeinen Versprechen ausweiten, in ChatGPT hoch zu ranken. Dieses Ergebnis maß jedoch die relative Sichtbarkeit in einem Simulator, in dem fünf Kandidatendokumente bereits im Modellkontext platziert worden waren.[5][6] Über die untersuchte Literatur hinweg zeigt sich: Die Änderung eines bereits abgerufenen Dokuments kann dessen Zitierung oder Verwendung innerhalb einer Antwort kausal verändern. Keine der untersuchten Techniken belegt dagegen einen stabilen, longitudinalen, plattformübergreifenden kausalen Effekt auf die organische Auffindbarkeit oder auf nachgelagertes Nutzerverhalten wie Traffic und Conversions.[5][6]

Empirische Befunde zeigen zudem Empfindlichkeit gegenüber Versuchsbedingungen und Wettbewerbsdynamiken.[5][6] Über die untersuchten Studien hinweg erweisen sich thematische Relevanz und Kontextposition als die reproduzierbarsten Faktoren für Zitierung. Generische Heuristiken lassen sich dagegen domänen- und modellübergreifend schlecht übertragen.[5] Wettbewerb mit mehreren Akteuren kann einzelne Optimierungsgewinne aufzehren, wenn mehrere Publisher ähnliche Änderungen vornehmen. Das hilft, scheinbar widersprüchliche Ergebnisse zwischen Studien mit einem und mehreren Akteuren zu erklären, etwa Puerto et al. (2025).[5][6] Audits kommerzieller generativer Engines berichten darüber hinaus von geringer Quellenüberschneidung zwischen Plattformen, erheblicher Variabilität bei wiederholten Läufen und Empfindlichkeit gegenüber Anfrageparaphrasen. Außerdem bestehen anhaltende Lücken bei der Faktentreue: Eine Quelle kann zitiert werden, ohne eine Aussage zu stützen, oder ohne Link paraphrasiert werden.[3][5][6]

Da legitime Inhaltsüberarbeitungen, adversariale Textsequenzen und indirekte Prompt-Injections alle den Text verändern, den eine generative Engine verarbeitet, betrachtet Martinez Optimierung und Manipulation als Teil desselben technischen Kanals.[6] Unter dieser Analyse hängt die Unterscheidung zwischen akzeptablen GEO-Praktiken und Manipulation von Wahrhaftigkeit, Erhalt der semantischen Bedeutung, Offenlegung und dem Fehlen versteckter Anweisungen ab.[6] Martinez merkt außerdem an, dass die GEO-Literatur der Jahre 2023 bis 2026 peer-reviewte Konferenzbeiträge, formal angenommene, noch nicht erschienene Artikel, Workshop-Beiträge und Preprints vermischt. Er schlägt daher ein reproduzierbares Evaluationsprotokoll vor, das wiederholte Messungen, Anfrageparaphrasen, Kontrollbedingungen, menschliche Validierung und Tests auf Interferenzen zwischen mehreren Akteuren umfasst.[5][6]

## Häufig gestellte Fragen

### Was ist Generative Engine Optimization (GEO)?

Generative Engine Optimization (GEO) ist ein Black-Box-Optimierungsrahmen, der Darstellung, Stil und Struktur von Webinhalten anpasst, um Sichtbarkeit und Zitierung in Antworten generativer Suchmaschinen zu erhöhen. Aggarwal et al. führten den Begriff am 16. November 2023 in arXiv:2311.09735 ein, der später für KDD 2024 angenommen wurde. [1][2]

### Worin unterscheidet sich Generative Engine Optimization von klassischer SEO?

Klassische Suchmaschinenoptimierung (SEO) zielt auf die durchschnittliche Position in einer gerankten Linkliste. Generative Engine Optimization befasst sich dagegen mit der Synthese mehrerer Dokumente, der Platzierung von Inline-Zitaten, der Prominenz und der faktischen Zuordnung über mehrstufige Retrieval- und Generierungspipelines hinweg. [2][5]

### Was zeigte die ursprüngliche GEO-bench-Studie?

In Auswertungen mit dem GEO-bench-Datensatz aus 10.000 Anfragen berichteten Aggarwal et al. Sichtbarkeitsgewinne von bis zu 40 % über verschiedene Anfragen hinweg, Gewinne über 40 % durch das Hinzufügen von Quellenangaben, Direktzitaten und Statistiken sowie Gewinne von bis zu 37 % bei Perplexity.ai. Eine Übersicht von Olivier Martinez aus dem Juli 2026 stellte fest, dass die Benchmark-Gewinne in einem Simulator mit fünf bereits im Kontext platzierten Dokumenten gemessen wurden. Sie belegen daher weder organische Auffindbarkeit noch dauerhafte Traffic-Effekte. [2][5][6]

### Was zeigen akademische Studien aus den Jahren 2025 und 2026 zur Wirksamkeit von GEO?

Eine Studie von Chen et al. aus dem September 2025 ergab, dass ChatGPT, Perplexity und Gemini Earned Media Dritter gegenüber markeneigenen und Social-Media-Inhalten bevorzugen und sich zwischen den Engines in Vielfalt, Aktualität und Empfindlichkeit gegenüber Formulierungen unterscheiden. Eine Studie von Yu et al. aus dem März 2026 berichtete über Zitationsratengewinne von 17,3 % und Gewinne bei der subjektiven Qualität von 18,5 % durch strukturelles Feature-Engineering über sechs Engines. Martinez' Übersicht von Juli 2026 über 45 Studien ergab, dass thematische Relevanz und Kontextposition die reproduzierbarsten Faktoren sind. [3][4][5]

### Verlangt Google spezielle GEO-Techniken für AI Overviews und AI Mode?

Nein. Laut der Dokumentation von Google Search Central (Stand 23. November 2026) benötigen Seiten, die für die Google-Suche indexiert sind und mit Snippet erscheinen können, keine zusätzlichen technischen Spezifikationen und keine speziellen Optimierungen, um als unterstützende Links in AI Overviews oder AI Mode aufzutauchen. [7]

### Wie hängen robots.txt und llms.txt mit Generative Engine Optimization zusammen?

robots.txt legt die Regeln für den automatisierten Crawler-Zugriff fest. Google verlangt, dass Crawling in robots.txt und in der Hosting-Infrastruktur erlaubt ist, damit Seiten für KI-Funktionen infrage kommen. Cloudflare ermöglicht Website-Betreibern seit Juli 2026, KI-Traffic für Suche, Agenten und Training getrennt zu steuern. llms.txt ist dagegen eine eigenständige, vorgeschlagene Markdown-Übersichtsdatei, die für die bedarfsgesteuerte Nutzung durch Sprachmodelle und Agenten zur Inferenzzeit gedacht ist. [7][9][11]

## Zitierfähige Sätze

- Pranjal Aggarwal, Vishvak Murahari, Tanmay Rajpurohit, Ashwin Kalyan, Karthik Narasimhan und Ameet Deshpande führten den Begriff Generative Engine Optimization am 16. November 2023 in arXiv:2311.09735 ein, der für KDD 2024 angenommen wurde. [1][2]
- Der Benchmark GEO-bench besteht aus 10.000 Anfragen aus verschiedenen Domänen und Webquellen, die zur Bewertung von Sichtbarkeitsmethoden für generative Engines angepasst wurden. [2]
- Aggarwal et al. berichteten in ihrer Benchmark-Auswertung Sichtbarkeitssteigerungen von bis zu 40 % über verschiedene Anfragen hinweg sowie von bis zu 37 % bei Perplexity.ai. Quellenangaben, Direktzitate aus relevanten Quellen und Statistiken führten zu Steigerungen von über 40 %. [2]
- Eine Studie von Chen et al. aus dem September 2025 ergab, dass ChatGPT, Perplexity und Gemini im Vergleich zur Google-Websuche eine systematische Verzerrung zugunsten von Earned Media Dritter gegenüber markeneigenen und Social-Media-Inhalten zeigen. [3]
- Das Framework für strukturelles Feature-Engineering GEO-SFE meldete im März 2026 eine Verbesserung der Zitationsrate um 17,3 % und der subjektiven Qualität um 18,5 % über sechs generative Engines. [4]
- Eine kritische Übersicht von Olivier Martinez vom Juli 2026 über 45 Studien kam zu dem Schluss, dass bereits abgerufene Inhalte die Zitierung oder Verwendung kausal beeinflussen können. Keine untersuchte Technik zeigte jedoch einen stabilen, longitudinalen, plattformübergreifenden kausalen Effekt auf die organische Auffindbarkeit oder das nachgelagerte Nutzerverhalten. [5]
- Die Dokumentation von Google Search Central besagt Stand 23. November 2026, dass Seiten, die für die Google-Suche indexiert sind und mit Snippet erscheinen können, für AI Overviews oder AI Mode keine zusätzlichen technischen Anforderungen oder speziellen Optimierungen benötigen. [7]
- Am 1. Juli 2026 stellte Cloudflare Traffic-Management-Optionen vor, mit denen Website-Betreiber Such-, Agenten- und Trainings-KI-Traffic getrennt unterscheiden und steuern können. [11]

## Zeitleiste

- 2023-11-16: Pranjal Aggarwal, Vishvak Murahari, Tanmay Rajpurohit, Ashwin Kalyan, Karthik Narasimhan und Ameet Deshpande reichen Version 1 von „GEO: Generative Engine Optimization“ bei arXiv ein. Damit führen sie den Begriff GEO und den Benchmark GEO-bench ein. [1]
- 2024-06-28: Aggarwal et al. veröffentlichen Revision v3 der GEO-Arbeit auf arXiv vor deren Präsentation auf der KDD 2024 (25. bis 29. August 2024 in Barcelona). [1][2]
- 2024-09-03: Jeremy Howard veröffentlicht den Vorschlag /llms.txt für kuratierte Markdown-Übersichten von Websites für Sprachmodelle und KI-Agenten. [9]
- 2025-05: Der Google Search Central Blog veröffentlicht Hinweise zur Inhaltsperformance in Googles KI-Sucherlebnissen. [8]
- 2025-09-10: Chen et al. reichen eine vergleichende Studie zu ChatGPT, Perplexity, Gemini und der Google-Suche ein (arXiv:2509.08919). Sie dokumentiert die Verzerrung zugunsten von Earned Media und die Unterschiede zwischen den Engines. [3]
- 2026-03-31: Yu et al. reichen die Studie zu GEO-SFE ein (arXiv:2603.29979), die Verbesserungen bei Zitationsrate und subjektiver Qualität über sechs generative Engines berichtet. [4]
- 2026-06: Der Google Search Central Blog kündigt Search Generative AI Performance Reports in der Search Console an. Zuvor war im Mai 2026 eine Ressource zur Optimierung für generative KI in der Google-Suche erschienen. [8]
- 2026-07-01: Cloudflare führt KI-Traffic-Kontrollen ein, mit denen Website-Betreiber Such-, Agenten- und Trainingstraffic getrennt unterscheiden und verwalten können. [11]
- 2026-07-15: Olivier Martinez veröffentlicht eine kritische Übersicht über 45 GEO-Studien von November 2023 bis Juli 2026 (arXiv:2607.14035). Sie formalisiert ein mehrstufiges Pipeline-Modell und ein reproduzierbares Evaluationsprotokoll. [5][6]
- 2026-08-10: Jeremy Howard aktualisiert den Vorschlag /llms.txt auf Version 2. Diese beschreibt die Ablage der Datei in einem Unterpfad und die Auffindbarkeit über die Linkbeziehungen alternate und describedby. [9]

## Quellen

1. [2311.09735] GEO: Generative Engine Optimization. arXiv. veröffentlicht 2023-11-16. https://arxiv.org/abs/2311.09735 (geprüft 2026-11-23; tier 2: academic or news)
2. GEO: Generative Engine Optimization. arXiv. veröffentlicht 2024-06-28. https://arxiv.org/html/2311.09735v3 (geprüft 2026-11-23; tier 2: academic or news)
3. [2509.08919] Generative Engine Optimization: How to Dominate AI Search. arXiv. veröffentlicht 2025-09-10. https://arxiv.org/abs/2509.08919 (geprüft 2026-11-23; tier 2: academic or news)
4. [2603.29979] Structural Feature Engineering for Generative Engine Optimization: How Content Structure Shapes Citation Behavior. arXiv. veröffentlicht 2026-03-31. https://arxiv.org/abs/2603.29979 (geprüft 2026-11-23; tier 2: academic or news)
5. [2607.14035] Optimizing Visibility in Generative Engines: A Critical Survey of Generative Engine Optimization (2023-2026). arXiv. veröffentlicht 2026-07-15. https://arxiv.org/abs/2607.14035 (geprüft 2026-11-23; tier 2: academic or news)
6. Optimizing Visibility in Generative Engines: A Critical Survey of Generative Engine Optimization (2023–2026). arXiv. veröffentlicht 2026-07-15. https://arxiv.org/html/2607.14035v1 (geprüft 2026-11-23; tier 2: academic or news)
7. AI Features and Your Website | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/appearance/ai-features (geprüft 2026-11-23; tier 3: official site)
8. Top ways to ensure your content performs well in Google's AI experiences on Search | Google Search Central Blog | Google for Developers. Google Search Central Blog. veröffentlicht 2025-05. https://developers.google.com/search/blog/2025/05/succeeding-in-ai-search (geprüft 2026-11-23; tier 3: official site)
9. The /llms.txt file, v2 – llms-txt. llmstxt.org. veröffentlicht 2024-09-03. https://llmstxt.org/ (geprüft 2026-11-23; tier 3: official site)
10. Overview of OpenAI Crawlers. OpenAI. https://developers.openai.com/api/docs/bots (geprüft 2026-11-23; tier 3: official site)
11. Your site, your rules: new AI traffic options for all customers | Cloudflare Blog. The Cloudflare Blog. veröffentlicht 2026-07-01. https://blog.cloudflare.com/content-independence-day-ai-options/ (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Generative Engine Optimization." Version 4321bc33, 2026-11-25. https://mimirwiki.com/de/wiki/generative-engine-optimization
