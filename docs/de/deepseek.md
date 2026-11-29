---
title: "DeepSeek"
subtitle: "Chinesisches Forschungslabor für künstliche Intelligenz, das die Basismodelle DeepSeek-V4, DeepSeek-R1 und DeepSeek-V3 entwickelt"
canonical_url: https://mimirwiki.com/de/wiki/deepseek
language: de
page_class: entity
revision_sha256: 5edf807a07f148a30d49375c5dc8cb1fb8634ee345da7591ec832424805b76fa
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/deepseek.md
  txt: https://mimirwiki.com/de/wiki/deepseek.txt
  json: https://mimirwiki.com/de/wiki/deepseek.json
  jsonld: https://mimirwiki.com/de/wiki/deepseek.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek
  ko: https://mimirwiki.com/ko/wiki/deepseek
  ja: https://mimirwiki.com/ja/wiki/deepseek
  zh: https://mimirwiki.com/zh/wiki/deepseek
  es: https://mimirwiki.com/es/wiki/deepseek
  fr: https://mimirwiki.com/fr/wiki/deepseek
  pt: https://mimirwiki.com/pt/wiki/deepseek
  ru: https://mimirwiki.com/ru/wiki/deepseek
  it: https://mimirwiki.com/it/wiki/deepseek
  hi: https://mimirwiki.com/hi/wiki/deepseek
  ar: https://mimirwiki.com/ar/wiki/deepseek
---

# DeepSeek

> Stand November 2026 führt die DeepSeek-API zwei Modelle mit einer Kontextlänge von 1 Mio. Token und maximal 384K Ausgabe-Token: deepseek-flash (DeepSeek-V4.1-Flash-1017) und deepseek-v4-pro (DeepSeek-V4-Pro-0813). Die Preise außerhalb der Spitzenzeiten betragen die Hälfte der Spitzenpreise. Such-, Fetch-, OCR- und Sprach-APIs werden separat angeboten. Seit 12:00 Pekinger Zeit am 18. November 2026 werden serverseitige Such- und Web-Fetch-Tool-Aufrufe, die beim Modellaufruf ausgelöst werden, nicht mehr berechnet. Frühere Modelle sind DeepSeek-V3 (671 Mrd. Parameter insgesamt, 37 Mrd. aktiviert) und das Reasoning-Modell DeepSeek-R1.

DeepSeek ist ein chinesisches Unternehmen für künstliche Intelligenz. Die Dienste werden von der Hangzhou DeepSeek Artificial Intelligence Co., Ltd. erbracht, deren eingetragener Sitz in China liegt. Das Unternehmen entwickelt große Sprachmodelle auf Basis der Architekturen Multi-head Latent Attention (MLA) und DeepSeekMoE, darunter DeepSeek-V2, DeepSeek-V3, das auf Reinforcement Learning basierende Reasoning-Modell DeepSeek-R1 sowie die DeepSeek-V4-Serie, die über die API des Unternehmens bereitgestellt wird.

**Auch bekannt als:** Hangzhou DeepSeek Artificial Intelligence Co., Ltd., 深度求索

## Wichtige Fakten

- **Juristische Personen:** Hangzhou DeepSeek Artificial Intelligence Co., Ltd. [7]
- **Aktuelle Produktionsmodelle:** deepseek-flash (DeepSeek-V4.1-Flash-1017) und deepseek-v4-pro (DeepSeek-V4-Pro-0813) (Stand 2026-11-25) [1]
- **Kontext und maximale Ausgabe:** Kontextfenster von 1 Mio. Token; bis zu 384K maximale Ausgabe-Token (Stand 2026-11-25) [1]
- **Meilenstein bei Open-Weight-Reasoning-Modellen:** DeepSeek-R1 (MIT-Lizenz, Januar 2025) und DeepSeek-V3 (671 Mrd./37 Mrd. MoE, Dezember 2024) [4]

## Grunddaten

- **Offizieller Name:** Hangzhou DeepSeek Artificial Intelligence Co., Ltd. [7]
- **Eingetragener Sitz:** China [7]
- **Zentrale Architekturen:** Multi-head Latent Attention (MLA), DeepSeekMoE, Multi-Token Prediction (MTP) [5]
- **Wichtigste API-Modelle (Nov. 2026):** DeepSeek-V4.1-Flash-1017 (deepseek-flash), DeepSeek-V4-Pro-0813 (deepseek-v4-pro) [1]
- **API-Kontext und -Ausgabe:** Kontextlänge von 1 Mio. Token / maximal 384K Ausgabe [1]
- **API-Gleichzeitigkeitsgrenzen:** 2.500 gleichzeitige Anfragen (deepseek-flash); 500 gleichzeitige Anfragen (deepseek-v4-pro) [2]
- **Multimodale und Tool-APIs:** Such-API, Fetch-API, API für Dateiverarbeitung und OCR, Speech to Text (ASR), Text to Speech (TTS) [1]
- **Open-Source-Lizenz (R1):** MIT-Lizenz (Gewichte und Code für DeepSeek-R1 und die destillierten Modelle) [4]

## Unternehmensüberblick und architektonische Grundlagen

Die Dienste von DeepSeek werden von der Hangzhou DeepSeek Artificial Intelligence Co., Ltd. erbracht [7]. Das Unternehmen hat technische Berichte zu seinen Modellarchitekturen veröffentlicht und Mixture-of-Experts-(MoE)-Modelle sowie Reasoning-Modelle freigegeben [4][5][6].

Die Modelle von DeepSeek nutzen zwei Architekturen, die in **DeepSeek-V2** (Mai 2024, 236 Mrd. Parameter insgesamt, 21 Mrd. pro Token aktiviert) eingeführt und in **DeepSeek-V3** (Dezember 2024, 671 Mrd. Parameter insgesamt, 37 Mrd. pro Token aktiviert) übernommen wurden [5][6]: - **Multi-head Latent Attention (MLA)**: Komprimiert den Key-Value-(KV-)Cache in einen latenten Vektor, um die Inferenz effizient zu gestalten [5][6]. - **DeepSeekMoE**: Nutzt dünnbesetzte Berechnung mit gerouteten und geteilten Experten. DeepSeek-V3 ergänzt eine Strategie ohne Hilfsverlust (auxiliary-loss-free) zum Lastausgleich sowie das Trainingsziel der Multi-Token Prediction (MTP) [5][6]. DeepSeek-V3 wurde mit 14,8 Billionen Token vortrainiert, wobei FP8-Mixed-Precision-Training zum Einsatz kam. Laut technischem Bericht erforderte das gesamte Training 2,788 Mio. H800-GPU-Stunden [5].

## DeepSeek-R1 und Reinforcement Learning für logisches Schlussfolgern

Das DeepSeek-R1-Paper, das am 22. Januar 2025 auf arXiv eingereicht wurde, beschreibt **DeepSeek-R1** und **DeepSeek-R1-Zero**. Es berichtet, dass sich die Schlussfolgerungsfähigkeiten großer Sprachmodelle allein durch reines Reinforcement Learning (RL) anregen lassen, ohne von Menschen annotierte Denkpfade, und dass Verhaltensweisen wie Selbstreflexion und Verifikation während des Trainings entstanden [4].

`DeepSeek-R1-Zero` wurde mit Group Relative Policy Optimization (GRPO) trainiert, ohne eine Phase der überwachten Feinabstimmung (Supervised Fine-Tuning) vor dem RL. Da es eine schlechte Lesbarkeit und Sprachmischung aufwies, verwendete `DeepSeek-R1` eine mehrstufige Pipeline mit Cold-Start-Chain-of-Thought-Daten, Rejection Sampling, RL und überwachter Feinabstimmung [4]. Das Paper berichtet eine Leistung auf dem Niveau von OpenAI-o1-1217 bei Mathematikaufgaben und dass OpenAI-o1-1217 bei ingenieurorientierten Programmieraufgaben besser abschneidet als DeepSeek-R1 [4]. DeepSeek stellte außerdem sechs destillierte Modelle mit 1,5 bis 70 Mrd. Parametern öffentlich zur Verfügung, die auf Qwen- und Llama-Modellen basieren [4].

## DeepSeek-V4-Serie, Preise und Entwicklerplattform (2026)

Die API von DeepSeek (`api.deepseek.com`) nahm DeepSeek-V4-Pro und DeepSeek-V4-Flash am 24. April 2026 auf [3]. Stand November 2026 listet die Preisseite zwei Modelle, jeweils mit einer **Kontextlänge von 1 Mio. Token** und einer **maximalen Ausgabe von 384K** [1]:

| Modellname | Modellversion | Eingabe, Cache-Treffer (Spitze / außerhalb der Spitze) | Eingabe, Cache-Fehlschlag (Spitze / außerhalb der Spitze) | Ausgabe (Spitze / außerhalb der Spitze) | Gleichzeitigkeitsgrenze |
| --- | --- | --- | --- | --- | --- |
| `deepseek-flash` | `DeepSeek-V4.1-Flash-1017` | $0,006 / $0,003 | $0,30 / $0,15 | $1,20 / $0,60 | 2.500 |
| `deepseek-v4-pro` | `DeepSeek-V4-Pro-0813` | $0,044 / $0,022 | $1,32 / $0,66 | $3,96 / $1,98 | 500 |

Die Preise gelten pro 1 Mio. Token [1][2]. Außerhalb der Spitzenzeiten liegen die Preise bei der Hälfte der Spitzenpreise. Spitzenzeiten sind 01:00-04:00 und 06:00-10:00 UTC, montags bis freitags, mit Ausnahme chinesischer Feiertage [1]. Beide Modelle unterstützen den Thinking- und den Non-Thinking-Modus, JSON-Ausgabe, Tool-Aufrufe, die Responses API und eine API im Anthropic-Format. Vision wird von `deepseek-flash` unterstützt, von `deepseek-v4-pro` dagegen nicht [1]. Die älteren Modellnamen `deepseek-v4-flash` und `deepseek-v4-flash-vision-exp` werden von DeepSeek-V4.1-Flash-1017 bereitgestellt [1].

Laut Änderungsprotokoll wurde die allgemeine Verfügbarkeit (GA) von DeepSeek-V4-Pro am 13. August 2026 ausgerollt. DeepSeek-V4.1-Flash wurde am 10. September 2026 veröffentlicht und am 17. Oktober 2026 auf DeepSeek-V4.1-Flash-1017 aktualisiert [3].

## Integrierte Websuche, Hilfs-APIs und Ratenverwaltung

Am 13. November 2026 öffnete DeepSeek Entwicklern für das Modell `deepseek-flash` in seinen Messages-, Responses- und Chat-Completions-APIs die Websuche, Dateieingabe, das Lesen von URLs und Sicherheitsfunktionen des Modells. Zudem bot das Unternehmen Search und Fetch, OCR, ASR und TTS als eigenständige APIs an [3]. Die Preisseite listet folgende Preise [1]: - **Such-API (Text)**: $0,75 pro 1.000 erfolgreiche Anfragen [1]. - **Fetch-API**: $0,75 pro 1.000 erfolgreiche Anfragen [1]. - **Dateiverarbeitung und OCR-API**: $0,225 pro 1.000 Seiten [1]. - **Speech to Text (ASR)**: Listenpreis $0,116 pro Stunde Audio, zeitlich begrenzter Preis $0,058 [1]. - **Text to Speech (TTS)**: Listenpreis $0,45 pro 10.000 Zeichen, zeitlich begrenzter Preis $0,225 [1].

Ab 12:00 Uhr am 18. November 2026 (Pekinger Zeit, UTC+8) werden serverseitige Such- und Web-Fetch-Tool-Aufrufe, die beim Aufruf eines Modells ausgelöst werden, nicht mehr berechnet. Die dabei zurückgegebenen Ergebnisse werden dem Modellkontext hinzugefügt und als Modell-Token-Nutzung abgerechnet [1].

Die Gleichzeitigkeitsgrenzen werden auf Kontoebene berechnet: 2.500 für `deepseek-flash` und 500 für `deepseek-v4-pro`. Anfragen über dem Limit erhalten den HTTP-Fehlercode 429 [2]. Entwickler können den Parameter `user_id` übergeben, den DeepSeek für die Isolation von Inhaltssicherheit, KVCache und Scheduling nutzt. Bei regulären API-Nutzern werden alle `user_id`-Werte für das Gleichzeitigkeitslimit zusammengerechnet. Bei Konten mit erhöhten Gleichzeitigkeitskontingenten ist außerdem jede `user_id` auf 2.500 für `deepseek-flash` und 500 für `deepseek-v4-pro` begrenzt [2].

## Datenverwaltung und Datenschutzrichtlinie

Laut der Datenschutzrichtlinie von DeepSeek (zuletzt aktualisiert am 10. Februar 2026) werden die Dienste von der Hangzhou DeepSeek Artificial Intelligence Co., Ltd. erbracht und kontrolliert, deren eingetragener Sitz in China liegt [7]. Die Richtlinie besagt, dass DeepSeek personenbezogene Daten in der **Volksrepublik China** erhebt, verarbeitet und speichert [7]. Sie nennt ein Widerspruchsrecht gegen die Nutzung personenbezogener Daten für das Training der Modelle oder die Optimierung der Technologien [7]. Die Richtlinie erstreckt sich nicht auf personenbezogene Daten, die von Endnutzern von Anwendungen erhoben werden, die Entwickler auf der offenen Plattform von DeepSeek erstellen. Sie besagt, dass der Entwickler, der die Anwendung betreibt, für diese Daten der Verantwortliche ist [7]. DeepSeek hat zudem destillierte DeepSeek-R1-Modelle öffentlich zugänglich gemacht [4].

## Häufig gestellte Fragen

### Welches sind die wichtigsten API-Modelle von DeepSeek Stand November 2026?

Die API von DeepSeek führt zwei Modelle: deepseek-flash (Modellversion DeepSeek-V4.1-Flash-1017) und deepseek-v4-pro (Modellversion DeepSeek-V4-Pro-0813). Beide haben eine Kontextlänge von 1 Mio. Token und eine maximale Ausgabe von 384K. [1][3]

### Wie funktionieren die Preise von DeepSeek innerhalb und außerhalb der Spitzenzeiten?

Die Preise außerhalb der Spitzenzeiten betragen die Hälfte der Spitzenpreise. Spitzenzeiten sind 01:00-04:00 und 06:00-10:00 UTC, montags bis freitags, mit Ausnahme chinesischer Feiertage. Alle übrigen Stunden gelten als außerhalb der Spitzenzeiten. Beispiel: Die Eingabe von deepseek-flash bei Cache-Fehlschlag kostet in der Spitze $0,30 pro 1 Mio. Token und außerhalb der Spitze $0,15. Die Ausgabe kostet in der Spitze $1,20 und außerhalb der Spitze $0,60. [1]

### Wie funktionieren die Ratenlimits der DeepSeek-API und die Gleichzeitigkeitskontrollen über user_id?

Die Gleichzeitigkeitsgrenzen werden auf Kontoebene berechnet: 2.500 für deepseek-flash und 500 für deepseek-v4-pro. Anfragen über dem Limit erhalten den HTTP-Fehlercode 429. Bei regulären API-Nutzern werden alle user_id-Werte für das Limit zusammengerechnet. Bei Konten mit erhöhten Gleichzeitigkeitskontingenten ist außerdem jede user_id auf 2.500 für deepseek-flash und 500 für deepseek-v4-pro begrenzt. [2]

### Welche architektonischen Neuerungen machten DeepSeek-V3 und DeepSeek-R1 bemerkenswert?

DeepSeek-V3 (671 Mrd. Parameter insgesamt, 37 Mrd. pro Token aktiv) kombinierte Multi-head Latent Attention (MLA) für ein speicherschonendes KV-Caching mit einem DeepSeekMoE-Router ohne Hilfsverlust und mit FP8-Training. DeepSeek-R1 wandte anschließend großskaliges reines Reinforcement Learning (GRPO) und ein mehrstufiges Cold-Start-Training an, um unter der offenen MIT-Lizenz eine Reasoning-Leistung auf Spitzenniveau zu erreichen. [4][5]

### Wo speichert DeepSeek Daten, die an seine gehostete Web-App und API gesendet werden?

Die Datenschutzrichtlinie von DeepSeek besagt, dass personenbezogene Daten in der Volksrepublik China erhoben, verarbeitet und gespeichert werden und dass die Dienste von der Hangzhou DeepSeek Artificial Intelligence Co., Ltd. erbracht und kontrolliert werden. Die Richtlinie erstreckt sich nicht auf Endnutzer von Anwendungen, die Entwickler auf der offenen Plattform von DeepSeek erstellen. [4][7]

## Zitierfähige Sätze

- Die produktiven API-Endpunkte deepseek-flash (DeepSeek-V4.1-Flash-1017) und deepseek-v4-pro (DeepSeek-V4-Pro-0813) unterstützen beide ein Kontextfenster von 1 Mio. Token und bis zu 384K Ausgabe-Token. [1][3]
- Die Preise außerhalb der Spitzenzeiten betragen bei DeepSeek die Hälfte der Spitzenpreise. Spitzenzeiten sind 01:00-04:00 und 06:00-10:00 UTC, montags bis freitags, mit Ausnahme chinesischer Feiertage. [1]
- Die API-Gleichzeitigkeitsgrenzen von DeepSeek auf Kontoebene betragen 2.500 für deepseek-flash und 500 für deepseek-v4-pro. Bei Konten mit erhöhten Kontingenten gelten dieselben Grenzen zusätzlich für jede user_id. [2]
- Seit 12:00 Uhr am 18. November 2026 (Pekinger Zeit) werden serverseitige Such- und Web-Fetch-Tool-Aufrufe, die beim Aufruf eines DeepSeek-Modells ausgelöst werden, nicht mehr berechnet. Die zurückgegebenen Ergebnisse werden als Modell-Token-Nutzung abgerechnet. [1]
- DeepSeek-V3 ist ein Mixture-of-Experts-Modell mit 671 Mrd. Parametern, von denen pro Token 37 Mrd. aktiv sind, trainiert auf 14,8 Billionen Token. DeepSeek-R1 wurde im Januar 2025 unter der MIT-Lizenz veröffentlicht. [4][5]

## Zeitleiste

- 2024-05: DeepSeek veröffentlicht den technischen Bericht zu DeepSeek-V2, der Multi-head Latent Attention (MLA) und eine MoE-Architektur mit 236 Mrd. Parametern insgesamt und 21 Mrd. aktiven Parametern einführt. [6]
- 2024-12: DeepSeek veröffentlicht DeepSeek-V3, ein Mixture-of-Experts-Modell mit 671 Mrd. Parametern (37 Mrd. aktiv), vortrainiert auf 14,8 Billionen Token mit FP8-Präzision. [5]
- 2025-01: DeepSeek veröffentlicht DeepSeek-R1, DeepSeek-R1-Zero und sechs destillierte Reasoning-Modelle unter der quelloffenen MIT-Lizenz. [4]
- 2026-08-13: Die GA-Version von DeepSeek-V4-Pro wird in der App, im Web und in der API unter dem Modellnamen deepseek-v4-pro ausgerollt. [1][3]
- 2026-10-17: DeepSeek V4.1 Flash wird auf DeepSeek-V4.1-Flash-1017 aktualisiert und unter dem Modellnamen deepseek-flash bereitgestellt. [1][3]
- 2026-11-18: Ab 12:00 Uhr Pekinger Zeit werden serverseitige Such- und Web-Fetch-Tool-Aufrufe, die beim Aufruf eines Modells ausgelöst werden, nicht mehr berechnet. [1]

## Quellen

1. DeepSeek API Models & Pricing (deepseek-flash, deepseek-v4-pro, Search, Fetch, OCR, Speech). DeepSeek Platform Documentation. https://api-docs.deepseek.com/quick_start/pricing (geprüft 2026-11-25; tier 3: official site)
2. DeepSeek API Rate Limits and Concurrency Controls (user_id Isolation). DeepSeek Platform Documentation. https://api-docs.deepseek.com/quick_start/rate_limit (geprüft 2026-11-25; tier 3: official site)
3. DeepSeek API Change Log and Release Notes (2025-2026). DeepSeek Platform Documentation. veröffentlicht 2026-11-13. https://api-docs.deepseek.com/updates (geprüft 2026-11-25; tier 3: official site)
4. DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning (arXiv:2501.12948). DeepSeek-AI / arXiv. veröffentlicht 2025-01-22. https://arxiv.org/abs/2501.12948 (geprüft 2026-11-23; tier 2: academic or news)
5. DeepSeek-V3 Technical Report (arXiv:2412.19437). DeepSeek-AI / arXiv. veröffentlicht 2024-12-27. https://arxiv.org/abs/2412.19437 (geprüft 2026-11-23; tier 2: academic or news)
6. DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model (arXiv:2405.04434). DeepSeek-AI / arXiv. veröffentlicht 2024-05-07. https://arxiv.org/abs/2405.04434 (geprüft 2026-11-23; tier 2: academic or news)
7. DeepSeek Privacy Policy. Hangzhou DeepSeek Artificial Intelligence Co., Ltd.. https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html (geprüft 2026-11-25; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "DeepSeek." Version 5edf807a, 2026-11-25. https://mimirwiki.com/de/wiki/deepseek
