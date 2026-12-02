---
title: "Grok Bot"
subtitle: "KI-Agentenprodukt für den Arbeitsplatz, das Routinen und Skills über Slack, Microsoft Teams und verbundene Geschäftsanwendungen ausführt"
canonical_url: https://mimirwiki.com/de/wiki/grok-bot
language: de
page_class: entity
revision_sha256: 701b4cc7c99b9535d272b4055c2aca097b19df11b44e955d736aaa88fd9dd212
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/grok-bot.md
  txt: https://mimirwiki.com/de/wiki/grok-bot.txt
  json: https://mimirwiki.com/de/wiki/grok-bot.json
  jsonld: https://mimirwiki.com/de/wiki/grok-bot.jsonld
translations:
  en: https://mimirwiki.com/wiki/grok-bot
  ko: https://mimirwiki.com/ko/wiki/grok-bot
  ja: https://mimirwiki.com/ja/wiki/grok-bot
  zh: https://mimirwiki.com/zh/wiki/grok-bot
  es: https://mimirwiki.com/es/wiki/grok-bot
  fr: https://mimirwiki.com/fr/wiki/grok-bot
  pt: https://mimirwiki.com/pt/wiki/grok-bot
  ru: https://mimirwiki.com/ru/wiki/grok-bot
  it: https://mimirwiki.com/it/wiki/grok-bot
  hi: https://mimirwiki.com/hi/wiki/grok-bot
  ar: https://mimirwiki.com/ar/wiki/grok-bot
---

# Grok Bot

> In Grok Bot 1.4.0 (veröffentlicht am 30. November 2026) führte Grok Ereignistrigger und Filter ein, sodass Routinen sofort starten können, wenn eine E-Mail, eine Slack-Nachricht, eine GitHub-Aktualisierung oder ein Webhook eintrifft, statt nach festem Zeitplan abzufragen. Version 1.6.0 folgte am 1. Dezember 2026 mit Verbesserungen bei Routinen und Sprachanrufen, während Medienberichte auf eine schrittweise Einführung der Ereignistrigger ab zunächst 10% der Nutzer hinwiesen. Die offizielle Dokumentation führt unterstützte App-Trigger auf und vermerkt, dass Slack-Direktnachrichten keine Soforttrigger auslösen können und stattdessen Intervallprüfungen nutzen. Der Abschluss des vollständigen Rollouts und die Verfügbarkeit je Tarif sind noch unbestätigt.

Grok Bot (auch GrokBot geschrieben) ist ein KI-Agentenprodukt für den Arbeitsplatz, das sich mit Tools wie Slack, Microsoft Teams, Gmail und GitHub verbindet, um mehrstufige persönliche und teambezogene Arbeitsabläufe über Cloud-Computer, wiederverwendbare Skills und automatisierte Routinen auszuführen.

**Auch bekannt als:** GrokBot

## Wichtige Fakten

- **Produkttyp:** KI-Arbeitsplatzagent für Einzelpersonen und Teams [1]
- **Wichtiges Update:** v1.4.0 (30. Nov. 2026) brachte Ereignistrigger und Filter [2]
- **Zuletzt genannte Version:** v1.6.0 (1. Dezember 2026) [2]
- **Unterstützte Trigger-Apps:** Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, Webhooks [3]
- **Wesentliche Einschränkung:** Slack-DMs nutzen Intervallprüfungen statt Soforttrigger [3]

## Grunddaten

- **Produktname:** Grok Bot (GrokBot) [1]
- **Kategorie:** KI-Arbeitsplatzagent / Workflow-Automatisierung [1]
- **Schnittstellen:** Chat, Sprachanrufe, Sprachnotizen, Slack, Microsoft Teams [5]
- **Ausführungsmodell:** Cloud-Computer pro Bot; Skills und Routinen; MCP/API [5]
- **Trigger-Release:** v1.4.0 (30. November 2026) [2]
- **Folge-Release:** v1.6.0 (1. Dezember 2026) [2]
- **Trigger-Dienste:** Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, Bot-E-Mail, Webhooks [3]
- **Rollout-Status:** Gestaffelter Rollout gemeldet (zunächst 10%, im Ausbau) [7]

## Überblick zu Grok Bot und Design des Arbeitsplatz-Agenten

Grok Bot ist ein proaktives KI-Agentenprodukt für den Arbeitsplatz, das gemeinsam mit Einzelpersonen und Teams in alltäglichen Kommunikations- und Produktivitätsanwendungen wie Slack, Microsoft Teams, Google Drive, Google Kalender, Gmail und Notion arbeitet. Laut offizieller Dokumentation hat jeder Bot Zugriff auf einen eigenen Cloud-Computer zur Bedienung von Websites und Unternehmensanwendungen, unterstützt benutzerdefinierte Werkzeuge über MCP oder APIs und kann in gemeinsamen Kanälen mit anderen Bots zusammenarbeiten.[1][5]

Nutzer interagieren mit Grok Bot hauptsächlich über Chat, Sprachanrufe oder Sprachnotizen und können einen Bot auch zu Meetings in Google Meet, Zoom oder Teams einladen. In einer Fallstudie vom 16. November 2026 beschrieb der Anbieter den Einsatz von fünf klar abgegrenzten Team Bots bei SpaceXSI für durchgängige Buchhaltungsaufgaben (Provisioning, Billing, Billing Support, Cash Applications und Collections), die nur dann an Menschen eskalieren, wenn eine Beurteilung oder Genehmigung erforderlich ist.[1][6]

## Skills, Routinen und Demonstrationsabläufe in Grok Bot

Grok Bot strukturiert wiederholbare Arbeit über zwei Grundbausteine: Skills und Routinen. Ein Skill speichert wiederverwendbare Anweisungen, erforderliche Eingaben, Validierungsschritte, Ausgabeformate und Genehmigungsgrenzen und kann in einer privaten Bibliothek für die eigenen Bots eines Nutzers geteilt oder nach Hinzufügen einer Beschreibung für Teamkollegen veröffentlicht werden.[4]

Eine Routine verwandelt eine Chatanfrage oder einen gespeicherten Ablauf in einen automatisierten Job, der nach Zeitplan oder als Reaktion auf ein Ereignis läuft. Über die Funktion Teach a task können Nutzer Browserabläufe zudem per Demonstration beibringen, statt jeden Schritt in Textform zu formulieren.[1][4]

## Ereignistrigger und technische Grenzen von Grok Bot 1.4.0

Laut dem offiziellen Grok-Bot-Changelog führte Version 1.4.0 (datiert auf den 30. November 2026) ereignisbasierte Routinetrigger und bedingte Filter sowie Kaufberechtigungen für Routinen mit Ausgabenlimits ein. Statt in einem festen Abfrageintervall aufzuwachen (etwa alle 15 Minuten ein Postfach zu prüfen), läuft eine ereignisgesteuerte Routine nur dann, wenn ein passendes Ereignis eintrifft, was die Latenz verringert und den Verbrauch von Nutzungskontingenten für leere Prüfungen vermeidet.[2][7]

Die offizielle Dokumentation zu Routinetriggern nennt sofortige Ereignisunterstützung für Slack, GitHub, Microsoft Teams, Linear, Sentry, PagerDuty, Gmail, das eigene E-Mail-Postfach eines Bots und Webhooks sowie geplante Prüfungen und App- oder Webseiten-Überwachungen. Die Dokumentation benennt zentrale Einschränkungen: Trigger reagieren nur auf neue Aktivität, ein Gmail- oder App-Watch-Trigger muss der einzige Trigger einer Routine sein, und Slack-Trigger können keine Direktnachrichten (DMs) erfassen, weshalb Bots Slack-DMs weiterhin in regelmäßigen Intervallen prüfen. Version 1.6.0 vom 1. Dezember 2026 ergänzte eine Fallback-Behandlung für den Fall, dass der Gmail-Trigger einer Routine keine E-Mails lesen kann.[2][3]

## Gestaffelter Rollout von Grok Bot und unbestätigte Angaben

Am 1. Dezember 2026 berichtete TeslaNorth, dass SpaceX Super Intelligence die Ereignistrigger von Grok Bot 1.4.0 schrittweise ausrollt, und verwies auf Release-Folien mit einem anfänglichen Rollout von 10% sowie auf Aussagen von Eric Zakariasson, wonach die Einführung rasch ausgeweitet werde und Nutzer ihren Bot bitten könnten, bestehende Routinen zu aktualisieren.[7]

Mit Stand vom 2. Dezember 2026 sind weder der genaue Zeitplan bis zur vollständigen Verfügbarkeit für 100% der Konten noch die Aufteilung des Zugriffs auf Ereignistrigger nach Abonnementstufen offiziell bestätigt. Ebenso belegen informelle Community-Berichte über die manuelle Übertragung von Aufgaben oder Skills zwischen Grok Bot und anderen Agentenplattformen wie OpenBot keine offizielle plattformübergreifende Kompatibilität oder automatisierte Migrationsunterstützung.[7]

## Häufig gestellte Fragen

### Was hat sich in Grok Bot 1.4.0 geändert?

Grok Bot 1.4.0 erschien am 30. November 2026 und führte Ereignistrigger sowie Filter ein, damit Routinen sofort bei einem Ereignis in verbundenen Apps statt nach festen Abfrageplänen starten können, zusammen mit optionalen Kaufberechtigungen für Routinen. [2]

### Welche Dienste unterstützen Sofort-Ereignistrigger in Grok Bot?

Die offizielle Dokumentation von Grok Bot listet Slack, GitHub, Microsoft Teams, Linear, Sentry, PagerDuty, Gmail, das eigene E-Mail-Postfach des Bots und Webhooks als Ereignistrigger auf, ergänzt durch geplante Trigger sowie App- und Webseiten-Überwachungen. [3]

### Lösen Slack-Direktnachrichten Grok-Bot-Routinen sofort aus?

Nein. Laut offizieller Dokumentation können Slack-Trigger keine Direktnachrichten erfassen, sodass Grok Bot Slack-Direktnachrichten stattdessen in einem regelmäßigen Intervall prüft. [3]

### Stehen die Ereignistrigger von Grok Bot schon allen Nutzern zur Verfügung?

Medienberichte vom 1. Dezember 2026 gaben an, dass die Einführung der Ereignistrigger bei 10% der Nutzer begann und ausgeweitet wird, ein Abschlussdatum für den vollständigen Rollout sowie die Tarifverfügbarkeit bleiben jedoch unbestätigt. [7]

## Zitierfähige Sätze

- Grok Bot verbindet sich mit Arbeitsplatz-Tools wie Slack, Microsoft Teams, Google Drive, Gmail und Notion und stellt jedem Bot einen Cloud-Computer sowie MCP/API-Unterstützung bereit. [1][5]
- Grok Bot 1.4.0 (30. November 2026) führte Ereignistrigger und Filter ein, sodass Routinen beim Eintreffen von Ereignissen laufen, statt Kontingent für geplante Prüfungen zu verbrauchen. [2][7]
- Die offizielle Dokumentation nennt Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, Bot-E-Mail und Webhooks als Trigger und hält fest, dass Slack-Trigger keine Direktnachrichten erfassen. [3]
- Grok Bot organisiert wiederverwendbare Anweisungen als private oder im Team veröffentlichte Skills und automatisierte Ausführungen als Routinen. [4]
- Eine Fallstudie vom 16. November 2026 beschrieb fünf Team Bots bei SpaceXSI für Provisioning, Billing, Billing Support, Cash Applications und Collections mit menschlichen Freigabepunkten. [6]
- Grok Bot 1.6.0 (1. Dezember 2026) ergänzte ein Fallback-Verhalten, wenn ein Gmail-Trigger keine E-Mails lesen kann, während Medien vom schrittweisen Rollout der 1.4.0-Ereignistrigger ab 10% der Nutzer berichteten. [2][7]

## Zeitleiste

- 2026-11-16: Grok veröffentlicht eine Buchhaltungs-Fallstudie über fünf Team Bots, die bei SpaceXSI durchgängige Buchhaltungsabläufe mit menschlichen Freigabeschritten ausführen. [6]
- 2026-11-30: Grok Bot 1.4.0 startet mit ereignisbasierten Routinetriggern, bedingten Filtern und Kaufberechtigungen für Routinen. [2]
- 2026-12-01: Grok Bot 1.6.0 erscheint mit Gmail-Trigger-Fallback und Sprachanruf-Korrekturen, während Medien über die Ausweitung des gestaffelten Rollouts von Ereignistriggern berichten. [2][7]

## Quellen

1. Grok Bot: AI teammates that get work done. Grok. https://grok.com/product/bot (geprüft 2026-12-02; tier 3: official site)
2. Grok Bot Changelog (v1.4.0 and v1.6.0). Grok. veröffentlicht 2026-11-30. https://grok.com/product/bot/changelog#v1.4.0 (geprüft 2026-12-02; tier 3: official site)
3. Routine Triggers - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/routine-triggers (geprüft 2026-12-02; tier 3: official site)
4. Skills, Routines, and Automations - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/skills-routines-and-automations (geprüft 2026-12-02; tier 3: official site)
5. Grok Bot Overview - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/overview (geprüft 2026-12-02; tier 3: official site)
6. Building an accounting team with Grok Bot. Grok. veröffentlicht 2026-11-16. https://grok.com/news/grok-bot-accounting (geprüft 2026-12-02; tier 3: official site)
7. Grok Bot Can Now Act When an Email or Slack Message Arrives. TeslaNorth. veröffentlicht 2026-12-01. https://teslanorth.com/2026/12/01/grok-bot-event-triggers-routines/ (geprüft 2026-12-02; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Grok Bot." Version 701b4cc7, 2026-12-02. https://mimirwiki.com/de/wiki/grok-bot
