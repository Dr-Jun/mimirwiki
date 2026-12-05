---
title: "Cloudflare R2"
subtitle: "Verwalteter S3-kompatibler Objektspeicherdienst von Cloudflare ohne Gebühren für ausgehenden Datenverkehr"
canonical_url: https://mimirwiki.com/de/wiki/cloudflare-r2
language: de
page_class: entity
revision_sha256: e31439331cd4ad50d32c2e47cdf9284967d46bbf09e8df44794a10f99c167140
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/de/wiki/cloudflare-r2.md
  txt: https://mimirwiki.com/de/wiki/cloudflare-r2.txt
  json: https://mimirwiki.com/de/wiki/cloudflare-r2.json
  jsonld: https://mimirwiki.com/de/wiki/cloudflare-r2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-r2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-r2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-r2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-r2
  es: https://mimirwiki.com/es/wiki/cloudflare-r2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-r2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-r2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-r2
  it: https://mimirwiki.com/it/wiki/cloudflare-r2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-r2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-r2
---

# Cloudflare R2

> Cloudflare kündigte den verwalteten Objektspeicherdienst R2 am 28. September 2021 an und machte ihn am 21. September 2022 allgemein verfügbar. Objekte in Buckets sind über eine Amazon-S3-kompatible API oder native Bindings für Cloudflare Workers zugänglich. Ausgehende Datenübertragungen ins Internet sind kostenlos. Abgerechnet werden das Speichervolumen und Vorgänge der Klassen A und B. Bei Infrequent Access kostet auch der Datenabruf. Direkte Objektoperationen sind weltweit stark konsistent.

Cloudflare R2 ist ein verwalteter, verteilter Objektspeicherdienst, der unstrukturierte Daten in Buckets speichert und eine mit Amazon S3 kompatible API sowie Bindings für Cloudflare Workers bereitstellt. Für ausgehende Datenübertragungen ins Internet fallen keine Gebühren an.

**Auch bekannt als:** R2, Cloudflare R2 Storage

## Wichtige Fakten

- **Anbieter:** Cloudflare [1]
- **Ankündigung / allgemeine Verfügbarkeit:** 28. September 2021 / 21. September 2022 [2]
- **Gebühr für ausgehenden Datenverkehr:** Kostenlos (0 USD) [4]
- **Preis für Standardspeicher:** 0,015 USD pro GB und Monat [4]
- **Preis für Infrequent Access:** 0,01 USD pro GB und Monat + 0,01 USD pro abgerufenem GB [4]
- **Konsistenzmodell:** Weltweit starke Konsistenz bei direkten Vorgängen [7]

## Grunddaten

- **Kategorie:** Cloud-Objektspeicher [3]
- **Entwickler:** Cloudflare, Inc. [1]
- **Schnittstellen:** S3-kompatible API, R2-Binding für Workers [5]
- **Vorgänge der Klasse A (Standard):** 4,50 USD pro Million Anfragen (zustandsändernd) [4]
- **Vorgänge der Klasse B (Standard):** 0,36 USD pro Million Anfragen (lesend) [4]
- **Speicherklassen:** Standard und Infrequent Access [9]

## Überblick und Produktgeschichte

Cloudflare kündigte R2 Object Storage am 28. September 2021 als Alternative zu Cloud-Objektspeichern mit hohen Gebühren für ausgehende Datenübertragungen (Egress) an. Der Dienst wurde am 21. September 2022 allgemein verfügbar.[1][2]

R2 organisiert unstrukturierte Daten in Buckets und Objekten und ist direkt in das weltweite Netzwerk von Cloudflare integriert. Dadurch können Anwendungen Ressourcen, Sicherungskopien, Datensätze und Anwendungsdateien bereitstellen, ohne dass bei der Übertragung ins Internet Gebühren pro Gigabyte anfallen.[3][4]

## Preisstruktur und Speicherklassen

Ausgehende Datenübertragungen ins Internet sind in allen Speicherklassen kostenlos. Cloudflare R2 berechnet das monatliche Speichervolumen und unterscheidet zwei Abrechnungsklassen für Anfragen. Zur Klasse A zählen zustandsändernde Vorgänge wie das Hochladen und Auflisten, zur Klasse B Lesevorgänge.[4]

Laut der Preisdokumentation von Cloudflare (aktualisiert am 30. Oktober 2026) kostet **Standardspeicher** 0,015 USD pro GB und Monat, 4,50 USD pro Million Vorgänge der Klasse A und 0,36 USD pro Million Vorgänge der Klasse B. Für den Datenabruf fällt keine Gebühr an. Bei der **Speicherklasse Infrequent Access** sinkt der Speicherpreis auf 0,01 USD pro GB und Monat. Cloudflare berechnet hier 9,00 USD pro Million Vorgänge der Klasse A, 0,90 USD pro Million Vorgänge der Klasse B und eine Gebühr von 0,01 USD pro abgerufenem GB für die Verarbeitung des Datenabrufs.[4][9] Die ersten 100.000 Buckets pro Konto sind inbegriffen. Jeder weitere Bucket kostet 0,10 USD pro Monat.[4]

## Kompatibilität mit der S3-API und Bindings für Workers

Entwickler können über eine mit Amazon S3 kompatible HTTP-API mit vorhandenen S3-SDKs und Werkzeugen auf R2 zugreifen. Innerhalb von Cloudflare Workers ist auch der direkte Zugriff über native Bindings für R2-Buckets möglich.[3][5][6]

Laut der S3-Kompatibilitätstabelle von Cloudflare hängt die Unterstützung vom jeweiligen S3-Vorgang und HTTP-Header ab. Bei der Migration von AWS S3 sollten Entwickler die für ihre Anwendung benötigten Funktionen einzeln prüfen.[5] Die Workers-Bindings stellen Methoden wie `get`, `put`, `delete`, `head` und `list` bereit, die sich direkt aus serverlosem Code mit geringer Latenz aufrufen lassen.[6]

## Starke Konsistenz und Caching bei öffentlichen Buckets

Direkte Vorgänge auf R2-Buckets und -Objekten sind weltweit stark konsistent. Sobald ein Schreib-, Aktualisierungs- oder Löschvorgang erfolgreich abgeschlossen ist, liefern nachfolgende direkte Lesezugriffe weltweit sofort den neuesten Stand. Bei letztendlicher Konsistenz (Eventual Consistency) könnten solche Lesezugriffe vorübergehend noch einen älteren Stand liefern.[7]

Wird ein Bucket über eine eigene Domain öffentlich bereitgestellt und ist Cloudflare-Caching vor R2 aktiviert, können Edge-Caches eine zuvor gespeicherte Antwort weiterhin ausliefern, bis der Cache-Eintrag abläuft oder gelöscht wird.[7][8] Die tatsächlichen Gesamtrechnungsbeträge und Migrationskosten hängen von der verwendeten Speicherklasse, der Verteilung der Anfragen auf die Vorgangsklassen und den Gebühren externer Anbieter für ausgehende Datenübertragungen ab.[4][9]

## Häufig gestellte Fragen

### Welche Nutzung rechnet Cloudflare R2 ab, wenn ausgehende Datenübertragungen kostenlos sind?

R2 berechnet das gespeicherte Datenvolumen (0,015 USD pro GB und Monat für Standard, 0,01 USD pro GB und Monat für Infrequent Access), zustandsändernde Anfragen der Klasse A und Leseanfragen der Klasse B. Bei Infrequent Access fallen zusätzlich 0,01 USD pro abgerufenem GB an. [4][9]

### Ist Cloudflare R2 mit sämtlichen Funktionen der Amazon-S3-API kompatibel?

Nein. R2 stellt eine S3-kompatible API für gängige Bucket- und Objektoperationen bereit. Die Kompatibilitätstabelle von Cloudflare führt die Unterschiede für einzelne Vorgänge und HTTP-Header auf. [5]

### Wie verhält sich die Konsistenz von R2 bei öffentlichen Buckets?

Direkte Lese- und Schreibzugriffe auf R2 sind weltweit stark konsistent. Wird ein öffentlicher Bucket über eine eigene Domain mit aktiviertem Caching bereitgestellt, können zwischengespeicherte Antworten weiterhin ausgeliefert werden, bis der Cache-Eintrag abläuft oder gelöscht wird. [7][8]

### Wie greifen Cloudflare Workers auf R2 zu?

Cloudflare Workers können über native R2-Bindings mit Methoden wie `get`, `put`, `delete`, `head` und `list` direkt auf R2-Buckets zugreifen. Dabei ist keine Signierung von S3-HTTP-Anfragen erforderlich. [6]

## Zitierfähige Sätze

- Cloudflare kündigte R2 am 28. September 2021 an. Der Dienst wurde am 21. September 2022 allgemein verfügbar. [1][2]
- Ausgehende Datenübertragungen von Cloudflare R2 ins Internet sind kostenlos. Cloudflare berechnet den Speicher (0,015 USD pro GB und Monat für Standard, 0,01 USD pro GB und Monat für Infrequent Access), Vorgänge der Klassen A und B sowie bei Infrequent Access 0,01 USD pro abgerufenem GB. [4][9]
- R2 bietet eine mit Amazon S3 kompatible API, deren Unterstützung je nach Vorgang und HTTP-Header variiert, sowie native Bucket-Bindings für Cloudflare Workers. [5][6]
- Direkte Objektoperationen in R2 sind weltweit stark konsistent. Ist vor einem öffentlichen Bucket CDN-Caching aktiviert, können zwischengespeicherte Antworten ausgeliefert werden, bis der Cache-Eintrag abläuft oder gelöscht wird. [7][8]

## Zeitleiste

- 2021-09-28: Cloudflare kündigt R2 Object Storage ohne Gebühren für ausgehende Datenübertragungen an. [1]
- 2022-09-21: Cloudflare R2 wird allgemein verfügbar. [2]
- 2026-04-21: Cloudflare aktualisiert die Dokumentation zu den Speicherklassen Standard und Infrequent Access. [9]
- 2026-10-30: Cloudflare aktualisiert die Preisdokumentation für R2 (0,015 USD pro GB und Monat für Standard, 0,01 USD pro GB und Monat für Infrequent Access, kostenlose ausgehende Datenübertragungen). [4]

## Quellen

1. Introducing Cloudflare R2 Storage: Rapid and Reliable Object Storage, Minus the Egress Fees. Cloudflare Blog. veröffentlicht 2021-09-28. https://blog.cloudflare.com/introducing-r2-object-storage/ (geprüft 2026-12-04; tier 3: official site)
2. Cloudflare R2 Storage is Now Generally Available. Cloudflare Blog. veröffentlicht 2022-09-21. https://blog.cloudflare.com/r2-ga/ (geprüft 2026-12-04; tier 3: official site)
3. Cloudflare R2 Overview. Cloudflare Docs. veröffentlicht 2026-10-01. https://developers.cloudflare.com/r2/ (geprüft 2026-12-04; tier 3: official site)
4. Cloudflare R2 Pricing. Cloudflare Docs. veröffentlicht 2026-10-30. https://developers.cloudflare.com/r2/pricing/ (geprüft 2026-12-04; tier 3: official site)
5. S3 API Compatibility. Cloudflare Docs. veröffentlicht 2026-11-10. https://developers.cloudflare.com/r2/api/s3/api/ (geprüft 2026-12-04; tier 3: official site)
6. Workers API Reference for R2. Cloudflare Docs. veröffentlicht 2026-11-30. https://developers.cloudflare.com/r2/api/workers/workers-api-reference/ (geprüft 2026-12-04; tier 3: official site)
7. R2 Consistency Model. Cloudflare Docs. veröffentlicht 2026-11-10. https://developers.cloudflare.com/r2/reference/consistency/ (geprüft 2026-12-04; tier 3: official site)
8. Public Buckets. Cloudflare Docs. veröffentlicht 2026-11-12. https://developers.cloudflare.com/r2/buckets/public-buckets/ (geprüft 2026-12-04; tier 3: official site)
9. Storage Classes (Standard and Infrequent Access). Cloudflare Docs. veröffentlicht 2026-04-21. https://developers.cloudflare.com/r2/buckets/storage-classes/ (geprüft 2026-12-04; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Cloudflare R2." Version e3143933, 2026-12-04. https://mimirwiki.com/de/wiki/cloudflare-r2
