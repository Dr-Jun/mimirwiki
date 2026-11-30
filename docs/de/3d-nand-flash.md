---
title: "3D-NAND-Flash"
subtitle: "Nichtflüchtige Flash-Speicherarchitektur, die Speicherzellen senkrecht übereinander anordnet, um die Speicherdichte zu erhöhen"
canonical_url: https://mimirwiki.com/de/wiki/3d-nand-flash
language: de
page_class: concept
revision_sha256: 8ad4020ad7df59250f007f7c18e88af4732f4220f32746302eabbf4305e0a093
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/3d-nand-flash.md
  txt: https://mimirwiki.com/de/wiki/3d-nand-flash.txt
  json: https://mimirwiki.com/de/wiki/3d-nand-flash.json
  jsonld: https://mimirwiki.com/de/wiki/3d-nand-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/3d-nand-flash
  ko: https://mimirwiki.com/ko/wiki/3d-nand-flash
  ja: https://mimirwiki.com/ja/wiki/3d-nand-flash
  zh: https://mimirwiki.com/zh/wiki/3d-nand-flash
  es: https://mimirwiki.com/es/wiki/3d-nand-flash
  fr: https://mimirwiki.com/fr/wiki/3d-nand-flash
  pt: https://mimirwiki.com/pt/wiki/3d-nand-flash
  ru: https://mimirwiki.com/ru/wiki/3d-nand-flash
  it: https://mimirwiki.com/it/wiki/3d-nand-flash
  hi: https://mimirwiki.com/hi/wiki/3d-nand-flash
  ar: https://mimirwiki.com/ar/wiki/3d-nand-flash
---

# 3D-NAND-Flash

> 3D-NAND-Flash ist eine nichtflüchtige Speichertechnologie, die Flash-Zellen vertikal stapelt und so die Speicherdichte pro Flächeneinheit erhöht. Zu den kommerziellen Produkten zählen die QLC-Client-SSDs von SK hynix mit 321 Schichten und 1 oder 2 TB. Das Vorabprogramm der ISSCC 2027 führt Forschungsbeiträge von SK hynix zu 375 Schichten, von Samsung zu 5XX Schichten und von Solidigm zu PLC mit 240 Schichten auf.

3D-NAND-Flash ist eine nichtflüchtige Halbleiterspeicherarchitektur, bei der Speicherzellen in Dutzenden bis Hunderten von Schichten übereinander angeordnet werden, statt sie ausschließlich in der Fläche zu verkleinern. Große Hersteller wie Samsung Electronics, SK hynix, KIOXIA und Solidigm kombinieren die vertikale Stapelung mit Verfahren zur Speicherung mehrerer Bits pro Zelle wie TLC (3 Bit pro Zelle), QLC (4 Bit pro Zelle) und PLC (5 Bit pro Zelle), um die Bitdichte für Client-SSDs und SSDs in KI-Rechenzentren zu erhöhen. Stand 30. November 2026 reichen die Aktivitäten der Branche von der kommerziellen Auslieferung von Produkten wie den QLC-Client-SSDs von SK hynix mit 321 Schichten bis zu Forschungsbeiträgen im Vorabprogramm der ISSCC 2027.

**Auch bekannt als:** 3D NAND, V-NAND, BiCS FLASH

## Wichtige Fakten

- **Speichertyp:** Nichtflüchtiger NAND-Flash-Speicher mit vertikal gestapelten Zellen [6]
- **Bits pro Zelle:** SLC (1 Bit), MLC (2 Bit), TLC (3 Bit), QLC (4 Bit), PLC (5 Bit) [3]
- **Lieferung von QLC-Produkten mit 321 Schichten durch SK hynix:** Lieferung der Client-SSD PQC21 (1 TB, 2 TB) an Dell seit April 2026 (Stand 2026-11-30) [3]
- **Beiträge in Sitzung 30 der ISSCC 2027:** SK hynix mit 375 Schichten, Samsung mit 5XX Schichten, Solidigm mit PLC und 240 Schichten (Stand 2026-11-23) [1]
- **Prognostizierter QLC-Anteil bei Client-SSDs:** IDC prognostiziert einen Anstieg von 22 % im Jahr 2025 auf 61 % im Jahr 2027 (Stand 2026-04-08) [3]

## Grunddaten

- **Technologieklasse:** Nichtflüchtiger 3D-Flash-Speicher [6]
- **Frühe Einführung von 3D-Flash (KIOXIA):** BiCS FLASH wurde 2007 vorgestellt [6]
- **Große Hersteller:** Samsung Electronics, SK hynix, KIOXIA, Solidigm [1]
- **Anzahl der Bits pro Zelle:** 1 (SLC), 2 (MLC), 3 (TLC), 4 (QLC), 5 (PLC) [3]
- **Wichtige Fachkonferenz:** IEEE ISSCC 2027 (Sitzung 30 am 17. Februar 2027) [1]
- **Beispiel für ein kommerzielles QLC-Produkt:** SK hynix PQC21 (QLC mit 321 Schichten, 1 TB und 2 TB) [3]

## 3D-NAND-Flash: vertikale Stapelung, Bits pro Zelle und SSD-Kapazität

3D-NAND-Flash erhöht die Speicherdichte, indem Speicherzellen vertikal gestapelt und ihre Abmessungen in der Fläche verkleinert werden. KIOXIA führte dieses Konzept 2007 mit BiCS FLASH ein.[6] Bei der Entwicklung von Flash-Speichern beschreiben drei Kenngrößen unterschiedliche Aspekte: Die Schichtzahl gibt an, wie viele Zellebenen auf einem Halbleiterchip (Die) übereinanderliegen. Die Zahl der Bits pro Zelle gibt an, wie viele Datenbits jede Zelle speichert. Die Kapazität des fertigen Solid-State-Laufwerks (SSD) ergibt sich aus dem Zusammenspiel mehrerer NAND-Chips mit einem Controller und dessen Firmware.[1][3]

Die technische Dokumentation von SK hynix unterscheidet bei NAND-Zellen zwischen Single-Level Cell (SLC, 1 Bit), Multi-Level Cell (MLC, 2 Bit), Triple-Level Cell (TLC, 3 Bit), Quadruple-Level Cell (QLC, 4 Bit) und Penta-Level Cell (PLC, 5 Bit).[3] Mehr Bits pro Zelle ermöglichen es, im selben physischen Volumen mehr Daten zu speichern. Verfahren wie SLC-Caching verbessern die Schreibleistung, indem eingehende Daten zunächst im 1-Bit-Modus geschrieben und anschließend in Zellen mit höherer Speicherdichte übertragen werden.[3]

## Forschungsbeiträge zu 3D-NAND-Flash im Vorabprogramm der ISSCC 2027

Das Vorabprogramm der ISSCC 2027 vom 23. November 2026 führt vier Forschungsbeiträge zu 3D-NAND in Sitzung 30 („3D NAND and RRAM Memories“) auf, die für den 17. Februar 2027 angesetzt ist.[1] Die Einträge kündigen die Vorstellung von Forschungsergebnissen auf der Fachkonferenz an. Eine kommerzielle Serienfertigung ist damit nicht bestätigt.[1]

- **Beitrag 30.1 (SK hynix)**: 3D-NAND-Flash mit 375 Schichten, 1 Tbit und 3 Bit pro Zelle (TLC), einer Ein-/Ausgabegeschwindigkeit (I/O) von 4,8 Gbit/s und einer um 60 % verbesserten Energieeffizienz.[1]
- **Beitrag 30.2 (KIOXIA)**: 3D-Flash-Speicher mit 128 Gbit und 1 Bit pro Zelle (SLC), wählbaren Seitengrößen von 8 kB, 4 kB und 1 kB sowie einer Energieeffizienz von 4,4 Millionen Ein-/Ausgabeoperationen pro Sekunde und Watt (IOPS/W).[1]
- **Beitrag 30.3 (Samsung Electronics)**: 3D-NAND-Flash mit 5XX Schichten, 1,5 Tbit und 3 Bit pro Zelle, gefertigt mittels Wafer-Bonding (WF-Bonding). Die Bitdichte beträgt 42 Gbit/mm², der Schreibdurchsatz 290 MB/s und die I/O-Datenrate 6,8 Gbit/s pro Pin.[1]
- **Beitrag 30.4 (Solidigm)**: 3D-NAND-Flash mit Floating-Gate-Zellen, 240 Schichten, 2,5 Tbit und 5 Bit pro Zelle (PLC). Der Speicher erreicht eine Bitdichte von 31 Gbit/mm² und ist für den Einsatz in SSDs in Hyperscale-Rechenzentren vorgesehen.[1]

## Kommerzielle Auslieferung von 3D-NAND-Flash und Entwicklungspläne für KI-Infrastruktur

Neben Konferenzbeiträgen veröffentlichen Speicherhersteller Informationen zum Stand der Markteinführung ihrer Produkte und Entwicklungspläne für ganze Systeme zur Verarbeitung von KI-Workloads.[2][3][4][5] Am 8. April 2026 gab SK hynix bekannt, Dell Technologies in großem Umfang mit der Client-SSD (cSSD) PQC21 auf Basis von QLC-NAND mit 321 Schichten zu beliefern. Die SSD ist mit 1 TB und 2 TB erhältlich. Das Unternehmen verwies auf Prognosen von IDC, nach denen der weltweite QLC-Anteil bei Client-SSDs von 22 % im Jahr 2025 auf 61 % im Jahr 2027 steigen soll.[3]

Auf der FMS 2026 (Future of Memory and Storage, 4. bis 6. August 2026 in Santa Clara, Kalifornien) skizzierte Samsung Electronics sein Konzept für eine 3D-Speicherarchitektur (3D Memory Architecture) mit zHBM, zNAND-O und V10 BV-NAND. Es soll den Anforderungen längerer KI-Kontexte und größerer Key-Value-Caches (KV-Caches) Rechnung tragen und Engpässe durch den Energiebedarf bei der Datenübertragung verringern.[2] In seiner Mitteilung zu den Finanzergebnissen des dritten Quartals 2026 vom 28. Oktober 2026 berichtete SK hynix zudem, dass das Unternehmen die Prüfung eines Börsengangs von Solidigm eingestellt habe und sein Angebot an Serverspeicherprodukten mit hoher Wertschöpfung ausbaue.[5]

## Quellenstand und unbestätigte Angaben zu 3D-NAND-Flash

Die technischen Angaben in diesem Artikel zu 3D-NAND-Flash beruhen auf dem Vorabprogramm der ISSCC 2027 vom 23. November 2026 und auf offiziellen Mitteilungen von Samsung Electronics, SK hynix und KIOXIA, die am 30. November 2026 überprüft wurden.[1][2][3][4][5][6] Mögliche Änderungen an den Beiträgen zur ISSCC 2027 vor ihrer Präsentation bleiben ebenso unbestätigt wie die Zeitpläne für die Serienfertigung, die Fertigungsausbeuten und die Verkaufspreise für die Bausteine mit 375 Schichten, mit 5XX Schichten und mit 240 PLC-Schichten.[1]

## Häufig gestellte Fragen

### Wie unterscheiden sich Schichtzahl, Bits pro Zelle und SSD-Kapazität bei 3D-NAND-Flash?

Die Schichtzahl gibt an, wie viele Ebenen von Speicherzellen auf einem einzelnen Chip übereinanderliegen. Die Zahl der Bits pro Zelle gibt an, wie viele Datenbits jede Zelle speichert, etwa 3 Bit bei TLC oder 4 Bit bei QLC. Die SSD-Kapazität bezeichnet den gesamten Speicherplatz des fertigen Laufwerks, das mehrere NAND-Chips und einen Controller umfasst. [1][3]

### Welche Beiträge zu 3D-NAND stehen im Vorabprogramm der ISSCC 2027?

Sitzung 30 des Vorabprogramms der ISSCC 2027 umfasst Beiträge von SK hynix zu TLC mit 375 Schichten und 1 Tbit, von KIOXIA zu SLC mit 128 Gbit, von Samsung Electronics zu TLC mit 5XX Schichten und 1,5 Tbit auf Basis von Wafer-Bonding und von Solidigm zu PLC mit 240 Schichten und 2,5 Tbit. [1]

### Kündigen die 3D-NAND-Beiträge der ISSCC 2027 eine Serienfertigung an?

Nein. Das Vorabprogramm der ISSCC 2027 führt Forschungsbeiträge auf, deren Präsentation für Februar 2027 geplant ist. Kommerzielle Lieferungen werden separat bekanntgegeben, etwa die im April 2026 von SK hynix gemeldete Auslieferung der QLC-Client-SSDs PQC21 mit 321 Schichten. [1][3]

### Was ist SLC-Caching bei SSDs mit QLC-3D-NAND?

Beim SLC-Caching arbeitet ein Teil des NAND-Flash-Speichers, dessen Zellen mehrere Bits speichern können, vorübergehend mit 1 Bit pro Zelle (SLC-Modus). Dadurch lassen sich eingehende Daten schnell schreiben, bevor sie in den QLC-Speicherbereich mit höherer Speicherdichte verschoben werden. [3]

## Zitierfähige Sätze

- KIOXIA führte 2007 den 3D-Flash-Speicher BiCS FLASH ein, der vertikale Zellstapelung mit der Verkleinerung der Zellabmessungen in der Fläche verbindet. [6]
- NAND-Flash-Zellen werden nach der Zahl der gespeicherten Bits pro Zelle in SLC (1 Bit), MLC (2 Bit), TLC (3 Bit), QLC (4 Bit) und PLC (5 Bit) eingeteilt. [3]
- Im April 2026 begann SK hynix, Dell Technologies mit seiner Client-SSD PQC21 auf Basis von QLC-NAND mit 321 Schichten und Kapazitäten von 1 TB und 2 TB zu beliefern. [3]
- Auf der FMS 2026 im August 2026 stellte Samsung Electronics seinen Entwicklungsplan für die 3D Memory Architecture mit zHBM, zNAND-O und V10 BV-NAND vor. [2]
- Das Vorabprogramm der ISSCC 2027 führt für Sitzung 30 Beiträge von SK hynix (TLC mit 375 Schichten), Samsung Electronics (TLC mit 5XX Schichten auf Basis von Wafer-Bonding), KIOXIA (SLC mit 128 Gbit) und Solidigm (PLC mit 240 Schichten) auf. [1]

## Zeitleiste

- 2007: KIOXIA führt den 3D-Flash-Speicher BiCS FLASH mit vertikal gestapelten Speicherzellen ein. [6]
- 2026-04-08: SK hynix gibt die Lieferung seiner QLC-Client-SSD PQC21 mit 321 Schichten und Kapazitäten von 1 TB und 2 TB an Dell Technologies bekannt. [3]
- 2026-08-04: Samsung Electronics stellt auf der FMS 2026 sein Konzept für die 3D Memory Architecture vor, zu der zNAND-O und V10 BV-NAND gehören. [2]
- 2026-11-23: Die ISSCC 2027 veröffentlicht ihr Vorabprogramm mit 3D-NAND-Beiträgen von SK hynix zu 375 Schichten, von Samsung zu 5XX Schichten und von Solidigm zu PLC mit 240 Schichten. [1]

## Quellen

1. ISSCC 2027 Advance Program (PDF). IEEE ISSCC. veröffentlicht 2026-11-23. https://submissions.mirasmart.com/ISSCC2027/PDF/ISSCC2027AdvanceProgram.pdf (geprüft 2026-11-30; tier 2: academic or news)
2. Samsung Presents Its Vision for Next-Generation AI Infrastructure with 3D Memory Architecture at FMS 2026. Samsung Semiconductor Global. veröffentlicht 2026-08-12. https://semiconductor.samsung.com/news-events/tech-blog/samsung-presents-its-vision-for-next-generation-ai-infrastructure-with-3d-memory-architecture-at-fms-2026/ (geprüft 2026-11-30; tier 3: official site)
3. SK hynix Begins Supply of 321-layer QLC NAND cSSD, Reinforcing AI PC Storage Leadership. SK hynix Newsroom. https://news.skhynix.com/en/begin-supply-321-layer-qlc-nand-cssd/ (geprüft 2026-11-30; tier 3: official site)
4. Samsung Electronics Investor Presentation: Memory Business 2026 V2 (PDF). Samsung Electronics. https://images.samsung.com/kdp/ir/business-introduction/Samsung_Investor_Presentation_Memory_2026_V2.pdf (geprüft 2026-11-30; tier 3: official site)
5. SK hynix Announces 3Q26 Financial Results. SK hynix Newsroom. https://news.skhynix.com/en/q3-2026-business-results/ (geprüft 2026-11-30; tier 3: official site)
6. 3D Flash Memory BiCS FLASH. KIOXIA Corporation. https://www.kioxia.com/en-jp/business/memory/bics.html (geprüft 2026-11-30; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "3D-NAND-Flash." Version 8ad4020a, 2026-11-30. https://mimirwiki.com/de/wiki/3d-nand-flash
