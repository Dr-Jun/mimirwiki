---
title: "Microsoft 365"
subtitle: "Cloud-Produktivitätspaket von Microsoft, das Office-Apps, Exchange Online und Teams vereint"
canonical_url: https://mimirwiki.com/de/wiki/microsoft-365
language: de
page_class: entity
revision_sha256: 355a407186d209cc58b4aeb52d1aff5afec62986a0f44af41344ea61dab88028
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/microsoft-365.md
  txt: https://mimirwiki.com/de/wiki/microsoft-365.txt
  json: https://mimirwiki.com/de/wiki/microsoft-365.json
  jsonld: https://mimirwiki.com/de/wiki/microsoft-365.jsonld
translations:
  en: https://mimirwiki.com/wiki/microsoft-365
  ko: https://mimirwiki.com/ko/wiki/microsoft-365
  ja: https://mimirwiki.com/ja/wiki/microsoft-365
  zh: https://mimirwiki.com/zh/wiki/microsoft-365
  es: https://mimirwiki.com/es/wiki/microsoft-365
  fr: https://mimirwiki.com/fr/wiki/microsoft-365
  pt: https://mimirwiki.com/pt/wiki/microsoft-365
  ru: https://mimirwiki.com/ru/wiki/microsoft-365
  it: https://mimirwiki.com/it/wiki/microsoft-365
  hi: https://mimirwiki.com/hi/wiki/microsoft-365
  ar: https://mimirwiki.com/ar/wiki/microsoft-365
---

# Microsoft 365

> Microsoft 365 bündelt Office-Apps mit Cloud-Diensten wie Exchange Online und Teams. Eine öffentlich verfügbare Kopie des Post Incident Report von Microsoft vom 20. November 2026 führt den Ausfall vom 12. November 2026 (EX1550543/MO1550821) auf einen latenten Windows-Fehler in Exchange-Online-Gateway-Servern zurück, der durch kombinierte Wartungsarbeiten, verlagerten Teams-Datenverkehr und Lastspitzen ausgelöst wurde. Den Dienststatus prüfen Administratoren im Microsoft 365 Admin Center, auf der öffentlichen Statusseite von Microsoft oder über @MSFT365status auf X.

Microsoft 365 ist die Cloud-Produktivitätssuite von Microsoft für Organisationen und Privatpersonen. Sie vereint Office im Web, Microsoft Teams, Exchange Online, SharePoint Online, OneDrive for Business und Microsoft 365 Copilot. Am 12. November 2026 löste ein latenter Windows-Fehler in den Netzwerk-Gateway-Servern von Exchange Online einen großflächigen Ausfall von Microsoft 365 aus. Laut Reuters vom 24. November 2026 rief Microsoft daraufhin intern einen „Code Red“ aus, um die Vorbeugung und Wiederherstellung bei Störungen grundlegend zu überarbeiten.

**Auch bekannt als:** M365, Office 365

## Wichtige Fakten

- **Entwickler:** Microsoft Corporation [1]
- **Kanäle für Dienstintegrität:** Microsoft 365 Admin Center (admin.microsoft.com), öffentliche Statusseite, @MSFT365status auf X [2]
- **Kennungen des Ausfalls im November 2026:** EX1550543 / MO1550821 (Beginn 12. November 2026; aktive Auswirkungen endeten am 13. November 2026 um 16:10 Uhr) (Stand 2026-11-25) [4]
- **Gemeldete interne Reaktion:** Reuters berichtete am 24. November 2026 unter Berufung auf interne Memos, dass Microsoft einen „Code Red“ ausgerufen hat (Stand 2026-11-25) [5]

## Grunddaten

- **Produktname:** Microsoft 365 [1]
- **Entwickler:** Microsoft Corporation [1]
- **Zentrale Cloud-Dienste:** Exchange Online, Microsoft Teams, Office im Web, SharePoint Online, OneDrive for Business, Copilot [2]
- **Nachrichten-Backend:** Exchange Online (E-Mail, Kalender, Kontakte, Aufgaben; integriert in Microsoft Entra ID) [3]
- **Statusportal für Administratoren:** https://admin.microsoft.com (Seite „Dienstintegrität“) [2]
- **Post Incident Report vom November 2026:** EX1550543 / MO1550821 (datiert auf 20. November 2026) [4]

## Plattformüberblick Microsoft 365

Microsoft 365 ist eine abonnementbasierte Cloud-Lösung von Microsoft, die Kommunikation, Zusammenarbeit und Dokumentenproduktivität in Organisationen unterstützt.[1][2] Zu den unter Microsoft 365 überwachten Kerndiensten gehören Office im Web, Microsoft Teams, Exchange Online, SharePoint Online, OneDrive for Business und Microsoft 365 Copilot.[2][4]

Exchange Online ist der gehostete Nachrichtendienst von Microsoft 365. Er stellt E-Mail, Kalender, Kontakte und Aufgaben auf PCs, in Webbrowsern und auf Mobilgeräten bereit und ist zur Verwaltung von Identitäten und Richtlinien in Microsoft Entra ID integriert.[3]

## Ausfall von Exchange Online bei Microsoft 365 am 12. November 2026

Microsoft 365 war ab dem 12. November 2026 von einer großflächigen Dienststörung betroffen, die unter den Vorfallskennungen EX1550543 und MO1550821 erfasst wurde.[4] Laut einer öffentlich gehosteten Kopie des Post Incident Report von Microsoft vom 20. November 2026 hat ein latenter Windows-Fehler, der nur in einer bestimmten Exchange-Online-Konfiguration auftritt und in Standard-Windows-Installationen nicht vorhanden ist, dazu geführt, dass die von Exchange Online genutzten Netzwerk-Gateway-Server von Microsoft 365 unter Last nicht mehr reagierten.[4]

Dem Bericht zufolge haben drei zusammenwirkende Betriebsbedingungen den Fehler ausgelöst: eine durch geplante Wartung verringerte Produktionskapazität, eine Verlagerung des Microsoft-Teams-Datenverkehrs auf die Exchange-Online-Gateways sowie Spitzenlast im nordamerikanischen Datenverkehr.[4] Die automatische Umverteilung des Datenverkehrs verteilte die Last anschließend weltweit auf die verbleibenden funktionsfähigen Server. Dadurch waren der Zugriff auf Exchange-Postfächer und davon abhängige Funktionen in Copilot, Teams, SharePoint Online, OneDrive for Business, Defender, Purview, Fabric, Intune, Planner, Power Apps, To Do, Power BI und Universal Print beeinträchtigt.[4]

Microsoft verlängerte das Wiederholungsfenster für die Zustellung in Exchange Online auf 48 Stunden, damit eingereihte Nachrichten nicht als unzustellbar zurückgesendet werden. Die aktiven Auswirkungen für Kunden endeten laut Microsoft am 13. November 2026 um 16:10 Uhr, die letzten Kundenupdates wurden am 14. November 2026 um 4:15 Uhr veröffentlicht.[4] Die im Bericht genannten geplanten Maßnahmen zielen auf CY26 Q4 und CY27 Q1 ab. Dazu gehören die Isolierung von Netzwerk-Gateway-Pools nach Arbeitslast, die Begrenzung des Teams-Failovers auf betroffene Regionen und der Ausbau von Lasttests für Spitzenlast.[4]

## Medienberichte zum „Code Red“ bei Microsoft 365

Microsoft 365 rückte am 24. und 25. November 2026 erneut in den Fokus, nachdem Reuters unter Berufung auf interne Memos berichtet hatte, dass Microsoft einen „Code Red“ ausgerufen hat, um die Vorbeugung und Reaktion auf größere Ausfälle grundlegend zu überarbeiten.[5][7] Laut der Berichterstattung von The Next Web und 9to5Mac zum Reuters-Exklusivbericht bezeichnete Jason Henderson, President von M365 Core, den Ausfall als den kundenwirksamsten Vorfall in der Geschichte von Exchange Online. Er erklärte, der „Code Red“ mache diese Maßnahme zur höchsten Priorität des Teams.[5][6]

Derselbe Bericht zitierte ein Memo von Amanda Silver, Corporate Vice President, das einen „Nebel des Krieges“ (fog of war) während der Reaktion auf den Vorfall beschreibt. Demnach tauschten die Reaktionsteams über 11 Teams-Chats mehr als 11.000 Nachrichten aus, während Diagnosedaten in getrennten internen Tracking-Systemen lagen.[5] 9to5Mac berichtete außerdem, dass zum Höhepunkt des Ausfalls mehr als 80 Prozent der Gateway-Server nicht mehr reagierten, und dass Microsoft daran arbeitet, künftige Vorfälle in weniger als einer Stunde zu beheben.[6] Microsoft hat die vollständigen internen Memos nicht öffentlich veröffentlicht und auch keine Gesamtzahl der betroffenen Nutzer genannt.[5]

## Überwachung des Dienststatus von Microsoft 365

Administratoren von Microsoft 365 können auf der Seite „Dienstintegrität“ im Microsoft 365 Admin Center unter admin.microsoft.com prüfen, ob ein Problem ein bekannter Dienstvorfall ist.[2] Laut Microsoft-Dokumentation können Konten mit der Rolle Dienstsupport-Administrator oder Helpdesk-Administrator Updates zur Dienstintegrität direkt im Admin Center einsehen.[2]

Können sich Nutzer oder Administratoren während eines Ausfalls nicht im Microsoft 365 Admin Center anmelden, empfiehlt Microsoft, die öffentliche Statusseite von Microsoft auf bekannte Anmeldeprobleme zu prüfen. Außerdem sollte man @MSFT365status auf X folgen, um Updates zu ausgewählten Ereignissen zu erhalten.[2]

## Häufig gestellte Fragen

### Warum waren Outlook, Teams und Copilot während des Microsoft-365-Ausfalls vom 12. November 2026 gleichzeitig betroffen?

Laut einer öffentlichen Kopie des Post Incident Report von Microsoft vom 20. November 2026 (EX1550543/MO1550821) hat ein latenter Windows-Fehler dazu geführt, dass Netzwerk-Gateway-Server von Exchange Online bei kombinierter Wartung, verlagertem Teams-Datenverkehr und Spitzenlast in Nordamerika ausfielen. Dadurch waren Exchange Online sowie davon abhängige Funktionen in Teams, Copilot, SharePoint, OneDrive und weiteren Microsoft-365-Diensten beeinträchtigt. [4]

### Wo können Nutzer und Administratoren den Status von Microsoft 365 prüfen?

Administratoren können die Seite „Dienstintegrität“ im Microsoft 365 Admin Center (admin.microsoft.com) aufrufen. Ist die Anmeldung am Admin Center nicht möglich, empfiehlt Microsoft, die öffentliche Statusseite oder @MSFT365status auf X zu prüfen. [2]

### Was ist der im November 2026 gemeldete „Code Red“ bei Microsoft 365?

Reuters berichtete am 24. November 2026 unter Berufung auf interne Memos, dass Microsoft einen „Code Red“ ausgerufen hat. Dies ist eine Engineering-Initiative höchster Priorität, um die Vorbeugung von Ausfällen, die Diagnose und die Geschwindigkeit der Wiederherstellung nach dem Exchange-Online-Ausfall vom 12. bis 13. November zu verbessern. Die vollständigen internen Memos wurden nicht öffentlich veröffentlicht. [5][6][7]

### Welche langfristigen Korrekturen nennt der Post Incident Report von Microsoft vom 20. November 2026?

Die öffentliche Kopie des Berichts nennt Engineering-Maßnahmen für CY26 Q4 und CY27 Q1. Dazu gehören die Isolierung von Netzwerk-Gateway-Kapazitätspools nach Arbeitslast, die Begrenzung des Teams-Failovers auf betroffene Regionen, die Behebung der regionsübergreifenden Traffic-Kaskade und der Ausbau von Lasttests für Spitzenlast. [4]

## Zitierfähige Sätze

- Eine öffentlich gehostete Kopie des Post Incident Report von Microsoft vom 20. November 2026 (EX1550543/MO1550821) besagt, dass ein latenter Windows-Fehler in Exchange-Online-Gateway-Servern den Ausfall vom 12. November 2026 ausgelöst hat, der Exchange Online und davon abhängige Dienste von Microsoft 365 betraf. [4]
- Microsoft bestätigte, dass die aktiven Auswirkungen für Kunden am 13. November 2026 um 16:10 Uhr endeten, und veröffentlichte am 14. November 2026 um 4:15 Uhr die letzten Vorfallsupdates. [4]
- Reuters berichtete am 24. November 2026 unter Berufung auf interne Memos, dass Microsoft nach dem Ausfall einen „Code Red“ ausgerufen hat. Die vollständigen internen Memos und die Gesamtzahl der betroffenen Nutzer wurden von Microsoft nicht veröffentlicht. [5][6][7]
- Administratoren von Microsoft 365 können bekannte Dienstvorfälle über die Seite „Dienstintegrität“ im Microsoft 365 Admin Center (admin.microsoft.com), die öffentliche Statusseite oder @MSFT365status auf X verfolgen. [2]

## Quellen

1. Microsoft 365 for enterprise overview. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-365/enterprise/microsoft-365-overview?view=o365-worldwide (geprüft 2026-11-25; tier 3: official site)
2. How to check Microsoft 365 service health. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-365/enterprise/view-service-health?view=o365-worldwide (geprüft 2026-11-25; tier 3: official site)
3. Exchange Online service description. Microsoft Learn. https://learn.microsoft.com/en-us/office365/servicedescriptions/exchange-online-service-description/exchange-online-service-description (geprüft 2026-11-25; tier 3: official site)
4. Post Incident Report for Microsoft 365 (EX1550543 / MO1550821, Public Copy). Microsoft Corporation (hosted by 365fanatic.com). veröffentlicht 2026-11-20. https://www.365fanatic.com/wp-content/uploads/2026/11/postincidentreport-mo1550821.pdf (geprüft 2026-11-25; tier 2: academic or news)
5. Microsoft declares 'Code Red' after its worst email outage, Reuters reports. The Next Web. veröffentlicht 2026-11-24. https://thenextweb.com/news/microsoft-code-red-exchange-online-outage-memos-reuters (geprüft 2026-11-25; tier 2: academic or news)
6. Microsoft declares a Code Red in response to worst ever outage. 9to5Mac. veröffentlicht 2026-11-25. https://9to5mac.com/2026/11/25/microsoft-declares-a-code-red-in-response-to-worst-ever-outage/ (geprüft 2026-11-25; tier 2: academic or news)
7. Microsoft declares 'Code Red' after historic outage, internal memos show: Reuters exclusive. CTV News (Reuters). veröffentlicht 2026-11-24. https://www.ctvnews.ca/sci-tech/article/microsoft-declares-code-red-after-historic-outage-internal-memos-show-reuters-exclusive/ (geprüft 2026-11-25; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Microsoft 365." Version 355a4071, 2026-11-25. https://mimirwiki.com/de/wiki/microsoft-365
