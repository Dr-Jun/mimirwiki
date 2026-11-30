---
title: "Amazon Neptune Graph Sessions"
subtitle: "Verwalteter Rechenmodus für Graphen in Amazon Neptune Analytics, der für KI-Agenten und sporadische Arbeitslasten ausgelegt ist und die Rechenkapazität auf null skalieren kann"
canonical_url: https://mimirwiki.com/de/wiki/amazon-neptune-graph-sessions
language: de
page_class: entity
revision_sha256: a2e04708f62912e55a2eebebcc7a3d8870b56a9a038370d73bf0756b0dfbbcf4
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/amazon-neptune-graph-sessions.md
  txt: https://mimirwiki.com/de/wiki/amazon-neptune-graph-sessions.txt
  json: https://mimirwiki.com/de/wiki/amazon-neptune-graph-sessions.json
  jsonld: https://mimirwiki.com/de/wiki/amazon-neptune-graph-sessions.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-neptune-graph-sessions
  ko: https://mimirwiki.com/ko/wiki/amazon-neptune-graph-sessions
  ja: https://mimirwiki.com/ja/wiki/amazon-neptune-graph-sessions
  zh: https://mimirwiki.com/zh/wiki/amazon-neptune-graph-sessions
  es: https://mimirwiki.com/es/wiki/amazon-neptune-graph-sessions
  fr: https://mimirwiki.com/fr/wiki/amazon-neptune-graph-sessions
  pt: https://mimirwiki.com/pt/wiki/amazon-neptune-graph-sessions
  ru: https://mimirwiki.com/ru/wiki/amazon-neptune-graph-sessions
  it: https://mimirwiki.com/it/wiki/amazon-neptune-graph-sessions
  hi: https://mimirwiki.com/hi/wiki/amazon-neptune-graph-sessions
  ar: https://mimirwiki.com/ar/wiki/amazon-neptune-graph-sessions
---

# Amazon Neptune Graph Sessions

> Amazon Neptune Graph Sessions ist seit dem 27. November 2026 ein Rechenmodus in Amazon Neptune Analytics, der auf null skalieren kann. Sitzungen starten mit 4 oder 8 s-NCU und können ihren Arbeitsspeicher bis auf das Doppelte erweitern. Nach 15 Minuten Inaktivität werden die Rechenressourcen automatisch gestoppt. Die Sitzung nimmt den Betrieb in weniger als 20 Sekunden wieder auf. Graphdaten und Vektorindizes bleiben erhalten.

Amazon Neptune Graph Sessions ist ein verwalteter Rechenmodus in Amazon Neptune Analytics, den Amazon Web Services (AWS) am 27. November 2026 allgemein verfügbar machte. Der Modus führt kleinere Graphen mit automatischer Speicherskalierung aus, skaliert die Rechenkapazität nach 15 Minuten Inaktivität automatisch auf null und nimmt den Betrieb bei der nächsten Abfrage automatisch wieder auf. Bereitgestellte Neptune-Analytics-Graphen erfordern mindestens 16 m-NCU und dauerhaft aktive, dedizierte Rechenressourcen. Graphsitzungen starten dagegen mit 4 s-NCU oder 8 s-NCU und behalten im gestoppten Zustand ihre Graphdaten, Vektorindizes und Konfiguration. AWS hat den Modus für KI-Agenten, GraphRAG-Assistenten sowie mandantenspezifische oder sporadische Analysearbeitslasten entwickelt.

**Auch bekannt als:** Neptune Graph Sessions, Amazon Neptune Analytics Graph Sessions

## Wichtige Fakten

- **Allgemeine Verfügbarkeit:** 27. November 2026 (AWS) [1]
- **Startkapazität und Obergrenze:** 4 s-NCU (bis zu 8 s-NCU) oder 8 s-NCU (bis zu 16 s-NCU) (Stand 2026-11-30) [1]
- **Automatischer Stopp und Wiederaufnahme:** Stopp nach 15 Min. Inaktivität, Erstellung in ca. 30 Sek., Wiederaufnahme in weniger als 20 Sek. (Stand 2026-11-30) [2]
- **Verfügbare AWS-Regionen:** 10 Regionen (USA Ost und West, Asien-Pazifik, Europa) (Stand 2026-11-30) [4]
- **Standardkontingente pro Region:** Maximal 25 Sitzungen insgesamt und 10 aktive Sitzungen (anpassbar) (Stand 2026-11-30) [4]

## Grunddaten

- **Anbieter:** Amazon Web Services (AWS) [1]
- **Übergeordneter Dienst:** Amazon Neptune Analytics [2]
- **Veröffentlichungsdatum:** 27. November 2026 [6]
- **Kapazitätseinheit:** s-NCU (Neptune-Kapazitätseinheiten für Sitzungen) [1]
- **Inaktivitätsdauer bis zum automatischen Stopp:** 15 Minuten ohne Datenverkehr [3]
- **Graph-Snapshots:** Für Graph Sessions nicht unterstützt [4]
- **Konfigurationsparameter:** computeConfiguration (ersetzt den als veraltet eingestuften Parameter provisionedMemory) [6]

## Architektur und Skalierung von Amazon Neptune Graph Sessions

Amazon Neptune Graph Sessions nutzt dieselbe Neptune-Analytics-Engine, dieselben APIs, dieselbe Konsole und dieselben Berechtigungen in AWS Identity and Access Management (IAM) wie bereitgestellte Neptune-Analytics-Graphen. Die Zuweisung und Abrechnung der Rechenressourcen unterscheiden sich jedoch.[2][5] Entwickler wählen mit dem Pflichtparameter `computeConfiguration` zwischen einem bereitgestellten Graphen und einer Graphsitzung. AWS führte den Parameter am 27. November 2026 ein und stufte gleichzeitig `provisionedMemory` als veraltet ein.[5][6]

Jede Graphsitzung startet mit 4 s-NCU (Neptune-Kapazitätseinheiten für Sitzungen) oder 8 s-NCU Arbeitsspeicher und kann diesen bis auf das Doppelte der Startkapazität erweitern (bis zu 8 s-NCU bei einem Start mit 4 s-NCU und bis zu 16 s-NCU bei einem Start mit 8 s-NCU).[1] Laut AWS dauert die Erstellung einer Graphsitzung etwa 30 Sekunden. Der Modus richtet sich an agentenbasierte Arbeitslasten, GraphRAG-Assistenten und getrennte Graphen pro Mandant mit sporadischem oder schwer vorhersehbarem Datenverkehr.[1][2]

## Automatischer Stopp, Wiederaufnahme und Abrechnung bei Amazon Neptune Graph Sessions

Amazon Neptune Graph Sessions verwaltet den Lebenszyklus der Rechenressourcen automatisch. Manuelle Aufrufe zum Starten oder Stoppen sind nicht erforderlich.[3] Im laufenden Betrieb verarbeitet eine Sitzung Abfragen mit voller Leistung der Engine und gibt Metriken an Amazon CloudWatch aus. Die Rechenressourcen werden sekundengenau nach dem belegten Arbeitsspeicher abgerechnet, mindestens jedoch auf Basis der gewählten Startkapazität. Hinzu kommen Kosten für den Datenspeicher.[3]

Nach 15 Minuten ohne Datenverkehr stoppt die Sitzung automatisch und skaliert die Rechenkapazität auf null.[1][3] AWS behält im gestoppten Zustand die Graphdaten, Vektorindizes und Konfiguration der Sitzung bei. Die Daten müssen daher nicht erneut geladen werden. Für das AWS-Konto fallen in dieser Zeit nur Kosten für den belegten Datenspeicher an.[3][5] Geht eine neue Abfrage ein, nimmt die Sitzung den Betrieb automatisch in weniger als 20 Sekunden wieder auf.[2][5]

## Amazon Neptune Graph Sessions im Vergleich zu bereitgestellten Graphen

Die AWS-Dokumentation unterscheidet Amazon Neptune Graph Sessions und bereitgestellte Neptune-Analytics-Graphen nach der Kontinuität der Arbeitslast, der Mindestkapazität und den unterstützten Funktionen.[1][4][5]

| Merkmal | Neptune Graph Sessions | Bereitgestellte Graphen |
| --- | --- | --- |
| Mindestkapazität | 4 s-NCU oder 8 s-NCU | Mindestens 16 m-NCU |
| Verhalten der Rechenressourcen | Skaliert nach 15 Min. Inaktivität auf null, Wiederaufnahme in weniger als 20 Sek. | Dedizierte Rechenressourcen bleiben bis zum Stoppen oder Löschen des Graphen aktiv |
| Besonders geeignete Arbeitslasten | KI-Agenten, GraphRAG, mandantenspezifische Arbeitslasten, sporadische Abfragen | Kontinuierliche Datenpipelines im Rund-um-die-Uhr-Betrieb, hoher Arbeitsspeicherbedarf, strenge Latenzanforderungen für die erste Abfrage |
| Graph-Snapshots | Nicht unterstützt | Unterstützt (Standardkontingent von 50 pro Region) |
| Standardkontingent pro Region | 25 Sitzungen insgesamt, davon bis zu 10 gleichzeitig aktiv (anpassbar) | 10 bereitgestellte Graphen (anpassbar) |

Stand 30. November 2026 ist Amazon Neptune Graph Sessions in 10 AWS-Regionen verfügbar: `us-east-1`, `us-east-2`, `us-west-2`, `ap-south-1`, `ap-southeast-1`, `ap-southeast-2`, `ap-northeast-1`, `eu-central-1`, `eu-west-1` und `eu-north-1`.[4] Der Durchsatz steigt mit der Anzahl der vCPUs und erreicht bei 4 vCPUs etwa 40 Anfragen pro Sekunde. Hat ein AWS-Konto das Kontingent für gleichzeitig aktive Graphsitzungen erreicht (standardmäßig 10), kann eine gestoppte Sitzung bei Eingang einer Abfrage nicht automatisch starten.[4]

## Quellenlage und unbestätigte Angaben zu Amazon Neptune Graph Sessions

Die technischen Angaben zu Amazon Neptune Graph Sessions in diesem Artikel stammen aus der AWS-Ankündigung vom 27. November 2026 und dem Benutzerhandbuch zu Neptune Analytics. Die Quellen wurden am 30. November 2026 überprüft.[1][2][3][4][5][6] Außerhalb der AWS-Dokumentation gibt es bislang keine Bestätigung für die Gesamtkosten realer Arbeitslasten oder die genauen Wiederaufnahmezeiten bei unterschiedlichen Graphgrößen. Auch unabhängige Benchmarks zur Abfragelatenz stehen aus.[1][2]

## Häufig gestellte Fragen

### Wie unterscheidet sich Amazon Neptune Graph Sessions von bereitgestellten Neptune-Analytics-Graphen?

Neptune Graph Sessions startet mit 4 oder 8 s-NCU, stoppt die Rechenressourcen nach 15 Minuten Inaktivität automatisch und nimmt den Betrieb in weniger als 20 Sekunden wieder auf. Bereitgestellte Graphen benötigen mindestens 16 m-NCU, halten dedizierte Rechenressourcen durchgehend aktiv und unterstützen Graph-Snapshots. [1][4][5]

### Gehen Graphdaten verloren, wenn eine Neptune-Graphsitzung auf null skaliert?

Nein. Wenn eine Sitzung nach 15 Minuten ohne Datenverkehr automatisch stoppt, behält AWS ihre Graphdaten, Vektorindizes und Konfiguration bei. Bei der Wiederaufnahme müssen die Daten nicht erneut geladen werden. Im gestoppten Zustand berechnet AWS nur den Datenspeicher. [3][5]

### In welchen AWS-Regionen ist Amazon Neptune Graph Sessions verfügbar?

Stand 30. November 2026 ist Neptune Graph Sessions in 10 Regionen verfügbar: us-east-1, us-east-2, us-west-2, ap-south-1, ap-southeast-1, ap-southeast-2, ap-northeast-1, eu-central-1, eu-west-1 und eu-north-1. [4]

### Welche Kontingente gelten für Amazon Neptune Graph Sessions?

Die anpassbaren Standardkontingente pro Region erlauben bis zu 25 Graphsitzungen insgesamt und bis zu 10 gleichzeitig aktive Sitzungen. Sobald die Obergrenze für aktive Sitzungen erreicht ist, können gestoppte Sitzungen bei eingehenden Abfragen nicht automatisch starten. [4]

## Zitierfähige Sätze

- AWS machte Amazon Neptune Graph Sessions am 27. November 2026 allgemein verfügbar. [1][6]
- Neptune Graph Sessions startet mit 4 s-NCU (erweiterbar auf bis zu 8 s-NCU) oder 8 s-NCU (erweiterbar auf bis zu 16 s-NCU). Bereitgestellte Graphen benötigen mindestens 16 m-NCU. [1]
- Eine Neptune-Graphsitzung wird in etwa 30 Sekunden erstellt, stoppt nach 15 Minuten ohne Datenverkehr automatisch und nimmt bei Eingang einer Abfrage den Betrieb in weniger als 20 Sekunden wieder auf. [2][3]
- Gestoppte Neptune-Graphsitzungen behalten ihre Graphdaten, Vektorindizes und Konfiguration. AWS berechnet in dieser Zeit nur den Datenspeicher. [3][5]
- Stand 30. November 2026 ist Neptune Graph Sessions in 10 AWS-Regionen verfügbar und unterstützt keine Graph-Snapshots. Pro Region gelten anpassbare Standardkontingente von 25 Sitzungen insgesamt und 10 gleichzeitig aktiven Sitzungen. [4]

## Zeitleiste

- 2026-03-09: AWS weitet die Verfügbarkeit von Amazon Neptune Analytics auf 14 weitere AWS-Regionen aus. [6]
- 2026-10-30: AWS ergänzt Neptune Analytics um bfs.path, das Leiden-Verfahren zur Erkennung von Gemeinschaften und Algorithmen zur Berechnung der Eigenvektorzentralität. [6]
- 2026-11-27: AWS macht Amazon Neptune Graph Sessions allgemein verfügbar und führt den Parameter computeConfiguration ein. [1][6]

## Quellen

1. Amazon Neptune introduces Neptune Graph Sessions, smaller graphs designed for agents that scale to zero and resume automatically. Amazon Web Services (AWS). veröffentlicht 2026-11-27. https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-neptune-graph-sessions-generally-available/ (geprüft 2026-11-30; tier 3: official site)
2. How Neptune Graph Sessions work - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/graph-sessions.html (geprüft 2026-11-30; tier 3: official site)
3. Automatic stop and start for Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/managing-sessions-auto-stop-start.html (geprüft 2026-11-30; tier 3: official site)
4. Limits for Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/analytics-limits.html (geprüft 2026-11-30; tier 3: official site)
5. Choosing a graph type: provisioned graphs and Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/gettingStarted-graph-types.html (geprüft 2026-11-30; tier 3: official site)
6. Changes and updates to Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/doc-history.html (geprüft 2026-11-30; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Amazon Neptune Graph Sessions." Version a2e04708, 2026-11-30. https://mimirwiki.com/de/wiki/amazon-neptune-graph-sessions
