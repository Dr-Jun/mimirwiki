---
title: "ClaudeBot"
subtitle: "Webcrawler von Anthropic zur Sammlung öffentlich zugänglicher Webinhalte für das Training von KI-Modellen"
canonical_url: https://mimirwiki.com/de/wiki/claudebot
language: de
page_class: entity
revision_sha256: 919281e6b0979b80515198b7c21746c2db023ff26ebcaf247b48dfec25950ee7
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/de/wiki/claudebot.md
  txt: https://mimirwiki.com/de/wiki/claudebot.txt
  json: https://mimirwiki.com/de/wiki/claudebot.json
  jsonld: https://mimirwiki.com/de/wiki/claudebot.jsonld
translations:
  en: https://mimirwiki.com/wiki/claudebot
  ko: https://mimirwiki.com/ko/wiki/claudebot
  ja: https://mimirwiki.com/ja/wiki/claudebot
  zh: https://mimirwiki.com/zh/wiki/claudebot
  es: https://mimirwiki.com/es/wiki/claudebot
  fr: https://mimirwiki.com/fr/wiki/claudebot
  pt: https://mimirwiki.com/pt/wiki/claudebot
  ru: https://mimirwiki.com/ru/wiki/claudebot
  it: https://mimirwiki.com/it/wiki/claudebot
  hi: https://mimirwiki.com/hi/wiki/claudebot
  ar: https://mimirwiki.com/ar/wiki/claudebot
---

# ClaudeBot

> ClaudeBot ist der Trainings-Webcrawler von Anthropic, der öffentliche Webinhalte für generative KI-Modelle sammelt. Anthropic unterscheidet ihn von Claude-SearchBot für die Suchindizierung und von Claude-User für vom Nutzer ausgelöste Anfragen. Website-Betreiber können ClaudeBot über robots.txt sperren oder drosseln. Seit dem 30. Oktober 2026 erkennt Anthropic außerdem ein Trainings-Präferenzsignal aus dem Entwurf IETF aipref an.

ClaudeBot ist ein automatisierter Webcrawler, den Anthropic betreibt, um öffentlich verfügbare Webinhalte zu sammeln, die zum Training seiner generativen KI-Modelle, einschließlich Claude, beitragen können. Anthropic dokumentiert ClaudeBot zusammen mit zwei weiteren, separaten Web-Robotern: Claude-SearchBot für die Suchindizierung und Claude-User für den Abruf von Seiten als Reaktion auf vom Nutzer ausgelöste Anfragen. Website-Betreiber können ClaudeBot über robots.txt-Anweisungen nach RFC 9309 einschränken oder in der Anfragerate begrenzen, einschließlich der nicht standardisierten Erweiterung Crawl-delay. Seit dem 30. Oktober 2026 erkennt Anthropic ein maschinenlesbares Signal zur Untersagung des KI-Trainings an, das auf dem Entwurf der IETF-Arbeit aipref basiert. Betreiber von Websites berichteten 2024 über hohe Anfragevolumina von ClaudeBot, und das Formular Form S-1/A-3 von Anthropic vom 17. November 2026 legt laufende Rechtsstreitigkeiten über seine Crawling-Praktiken offen.

**Auch bekannt als:** Webcrawler von Anthropic, ClaudeBot-Crawler

## Wichtige Fakten

- **Betreiber:** Anthropic (Stand 2026-11-23) [4]
- **Produkt-Token:** ClaudeBot (Stand 2026-11-23) [4]
- **Angegebener Zweck:** Sammlung öffentlicher Webinhalte für das Training generativer KI-Modelle (Stand 2026-11-23) [4]
- **Begleitende Bots:** Claude-SearchBot (Suchindizierung) und Claude-User (vom Nutzer ausgelöste Seitenabrufe) (Stand 2026-11-23) [4]
- **Opt-out-Kontrollen:** robots.txt-Anweisungen, Crawl-delay-Erweiterung und Entwurf des IETF-aipref-Präferenzsignals (seit 30. Oktober 2026) (Stand 2026-11-23) [4]

## Grunddaten

- **Name:** ClaudeBot [4]
- **Typ:** Automatisierter Webcrawler (Trainings-Crawler) [4]
- **Betreiber:** Anthropic (Stand 2026-11-23) [4]
- **Juristische Person des Betreibers:** Anthropic, PBC (Public Benefit Corporation nach dem Recht von Delaware, San Francisco, Kalifornien) (Stand 2026-11-17) [2]
- **Produkt-Token:** ClaudeBot (Stand 2026-11-23) [4]
- **Angegebener Zweck:** Sammlung öffentlich verfügbarer Webinhalte für das Training von KI-Modellen (Stand 2026-11-23) [4]
- **Weitere Anthropic-Bots:** Claude-SearchBot (Suchindizierung), Claude-User (vom Nutzer veranlasster Abruf) (Stand 2026-11-23) [4]
- **Ausschlussprotokoll:** Robots Exclusion Protocol (robots.txt, IETF RFC 9309) [1]
- **Anweisung zur Ratenbegrenzung:** Crawl-delay (nicht standardisierte Erweiterung von robots.txt) (Stand 2026-11-23) [4]
- **Trainings-Präferenzsignal:** Entwurf des IETF-aipref-Signals „kein KI-Training“ (anerkannt seit 30. Oktober 2026) (Stand 2026-11-23) [4]
- **Richtlinie gegen Umgehung:** Umgeht keine CAPTCHAs auf gecrawlten Websites (Stand 2026-11-23) [4]
- **Datenschutzdokumentation:** Datenschutzerklärung von Anthropic (gültig ab 10. September 2026) und separate Datenschutzerklärung für Nicht-Nutzer (Stand 2026-09-10) [5]
- **Veröffentlichte URL der IP-Liste:** https://claude.com/crawling/bots.json (14 IPv4-Präfixe, creationTime 2026-10-20T00:00:00Z) (Stand 2026-11-23) [10]

## ClaudeBot und die Web-Robotersuite von Anthropic

ClaudeBot ist der Trainings-Webcrawler von [Anthropic](https://mimirwiki.com/de/wiki/anthropic) und Teil eines Systems aus drei Robotern, die Webinhalte sammeln, Suchergebnisse indizieren und Seiten für [Claude](https://mimirwiki.com/de/wiki/claude)-Nutzer abrufen.[4] Laut der Crawler-Dokumentation von Anthropic vom Stand 23. November 2026 unterteilt das Unternehmen den automatisierten Zugriff in drei benannte Roboter, damit Website-Betreiber getrennte Zugriffsrichtlinien für Modelltraining, Suchindizierung und vom Nutzer ausgelösten Abruf festlegen können.[4]

| Bot | Angegebene Funktion | Wirkung bei Deaktivierung über robots.txt |
| --- | --- | --- |
| ClaudeBot | Sammelt Webinhalte, die zum Training generativer KI-Modelle beitragen können | Signalisiert, dass künftige Inhalte der Website aus den Trainingsdatensätzen von Anthropic ausgeschlossen werden sollen |
| Claude-SearchBot | Navigiert durch Webinhalte und analysiert sie, um die Relevanz und Genauigkeit von Suchergebnissen zu verbessern | Verhindert die Indizierung von Website-Inhalten zur Suchoptimierung, was die Sichtbarkeit und Genauigkeit in den Suchergebnissen der Nutzer verringern kann |
| Claude-User | Ruft Websites als Reaktion auf Fragen von Claude-Nutzern auf | Verhindert den Abruf von Website-Inhalten als Antwort auf Nutzeranfragen, was die Sichtbarkeit bei vom Nutzer gesteuerter Websuche verringern kann |

Anthropic unterscheidet diese drei Crawler und Fetcher von den von Anthropic betriebenen Browsern, die Claude nutzt, um Aufgaben im Auftrag eines Nutzers zu erledigen, einschließlich Claude-Agent in Claude Duet. Diese sind separat dokumentiert.[4]

Laut Stand 23. November 2026 nennt Anthropic vier Betriebsgrundsätze für seine Web-Roboter.[4]

- Transparente Identifizierung über die drei dokumentierten Bot-Namen
- Zurückhaltende Crawl-Taktung pro Domain, einschließlich der Beachtung von `Crawl-delay`, wo angemessen
- Beachtung von Crawl-Verboten in `robots.txt`
- Respektierung von Schutzmaßnahmen gegen Umgehung, einschließlich des Verzichts auf das Umgehen von CAPTCHAs auf gecrawlten Websites

## Steuerung von ClaudeBot über robots.txt und IETF aipref

ClaudeBot befolgt websiteweite Zugriffsanweisungen, die in [robots.txt](https://mimirwiki.com/de/wiki/robots-txt) veröffentlicht sind, der Textdatei, die von der Internet Engineering Task Force (IETF) in RFC 9309 standardisiert wurde.[1][4] RFC 9309, im September 2022 veröffentlicht, spezifiziert und erweitert das Robots Exclusion Protocol, das Martijn Koster ursprünglich 1994 definiert hat.[1] Nach RFC 9309 gliedert eine `robots.txt`-Datei `allow`- und `disallow`-Regeln in Gruppen, die mit `user-agent`-Produkt-Tokens beginnen. Diese Tokens enthalten nur ASCII-Buchstaben, Unterstriche und Bindestriche. Crawler gleichen sie ohne Berücksichtigung der Groß- und Kleinschreibung ab und greifen auf die Platzhaltergruppe `user-agent: *` zurück, wenn keine spezifische Gruppe passt.[1] Die Pfadzuordnung beginnt beim ersten Oktett des URI-Pfads, sollte zwischen Groß- und Kleinschreibung unterscheiden und wendet die längste passende Regel an. RFC 9309 weist außerdem ausdrücklich darauf hin, dass `robots.txt`-Regeln keine Form der Zugriffsberechtigung sind.[1]

Um ClaudeBot von einer gesamten Website auszuschließen, weist Anthropic die Betreiber laut Dokumentation vom Stand 23. November 2026 an, `User-agent: ClaudeBot` und `Disallow: /` in die Datei `robots.txt` im Stammverzeichnis der Website aufzunehmen. Die Konfiguration sollte auf jeder Subdomain wiederholt werden, die ausgeschlossen werden soll.[4] Zur Begrenzung der Anfragehäufigkeit unterstützt Anthropic die nicht standardisierte Erweiterung `Crawl-delay` in `robots.txt`, etwa `User-agent: ClaudeBot` gefolgt von `Crawl-delay: 1`.[1][4]

Anthropic erklärt im Stand vom 23. November 2026, dass ein Widerspruch gegen das Crawling eine Aktualisierung von `robots.txt` erfordert.[4] Das Blockieren der IP-Adressen, von denen die Bots von Anthropic aus operieren, kann verhindern, dass die Crawler die Datei `robots.txt` einer Website lesen. Anthropic weist daher darauf hin, dass IP-Sperren nicht zuverlässig funktionieren und einen Widerspruch möglicherweise nicht dauerhaft garantieren.[4] Anthropic veröffentlicht seine Crawler-IP-Präfixe im JSON-Format unter `https://claude.com/crawling/bots.json`. Stand 23. November 2026 trägt die Datei den Wert `creationTime` `2026-10-20T00:00:00Z` und listet 14 IPv4-Präfixe auf, nämlich `216.73.216.0/22` und 13 einzelne Hosts mit `/32`-Adressen.[4][10]

Am 30. Oktober 2026 begann Anthropic, ein maschinenlesbares Präferenzsignal anzuerkennen, mit dem Website-Betreiber die Einstellung „kein KI-Training“ ausdrücken können.[4] Das Signal basiert auf einem Entwurf der IETF-Arbeitsgruppe `aipref`. Anthropic erklärt, die Unterstützung werde nach und nach weltweit in seinen Diensten eingeführt, und weist darauf hin, dass sich seine Auslegung zusammen mit dem Entwurfsstandard weiterentwickeln kann.[4] Für jeden Pfad haben `robots.txt`-Regeln, die `ClaudeBot` ausdrücklich nennen, Vorrang vor dem allgemeinen Präferenzsignal, auch wenn dieses eine andere Einstellung angibt. Wenn `robots.txt` `ClaudeBot` nicht erwähnt, wendet Anthropic die allgemeine Präferenzeinstellung an.[4]

## ClaudeBot in den Trainingsdaten- und Datenschutzrichtlinien von Anthropic

ClaudeBot sammelt öffentlich verfügbare Webinhalte, die eine Kategorie von Trainingsdaten darstellen, wie sie in der Datenschutzerklärung von Anthropic und in den Wertpapiereinreichungen beschrieben werden.[2][4][5] Die Datenschutzerklärung von Anthropic, gültig ab 10. September 2026, nennt sechs Quellen, aus denen Daten zum Training der Modelle von Anthropic erhoben oder empfangen werden.[5]

- Öffentlich verfügbare Informationen aus dem Internet
- Datensätze, die über kommerzielle Vereinbarungen mit Drittunternehmen bezogen wurden
- Von Nutzern oder Crowdworkern bereitgestellte Daten, einschließlich Eingaben und Ausgaben aus Diensten von Anthropic, sofern Nutzer dem nicht in den Kontoeinstellungen widersprechen
- Von Nutzern ausdrücklich abgegebenes Feedback zu Diensten von Anthropic
- Materialien, die zur Prüfung in Bezug auf Sicherheit, Schutz oder Richtlinien markiert wurden
- Intern von Anthropic erzeugte Daten

Die Datenschutzerklärung von Anthropic gilt laut eigener Aussage nicht für Inhalte, die im Auftrag von Geschäftskunden wie Enterprise-Konten verarbeitet werden. Dafür gelten Kundenverträge. Sie verweist auf eine separate Datenschutzerklärung für Nicht-Nutzer, die erläutert, wie große Sprachmodelle mit personenbezogenen Daten Dritter trainiert werden und welche Wahlmöglichkeiten für Nicht-Nutzer bestehen.[5] Selbst wenn ein Verbraucher über die Kontoeinstellungen einem Modelltraining widerspricht, erklärt Anthropic, dass Eingaben und Ausgaben dennoch zur Modellverbesserung verwendet werden können, wenn Gespräche zur Sicherheitsprüfung markiert oder über Feedback-Mechanismen ausdrücklich gemeldet werden.[5]

In Änderung Nr. 3 zum Formular S-1, das am 17. November 2026 bei [SEC EDGAR](https://mimirwiki.com/de/wiki/sec-edgar) eingereicht wurde (Registrierungsnummer 333-299633), erklärt Anthropic, PBC, dass das Unternehmen öffentlich verfügbare Informationen aus dem Internet, lizenzierte oder beauftragte Datensätze Dritter sowie synthetische Daten verwendet, die von den eigenen Modellen erzeugt werden. Dies betrifft sowohl die Vortraining- als auch die Nachtrainingsphase der Modellentwicklung.[2] Die Einreichung nennt Web-Scraping oder Web-Crawling, Buchscanning und andere Methoden als Wege, auf denen Anthropic öffentlich verfügbare Informationen erhebt.[2] Anthropic erklärt in derselben Einreichung, dass das Unternehmen zwar Schritte unternimmt, die mit geltendem Recht, Hinweisen in `robots.txt` und technischen Maßnahmen wie Paywalls oder Logins vereinbar sind, diese Bemühungen aber nicht immer erfolgreich sein müssen. Zudem kann Anthropic möglicherweise nicht überprüfen, ob erhobenes Material durch Datenschutz-, Urheber- oder andere Rechte am geistigen Eigentum geschützt ist.[2]

## ClaudeBot und die KI-Crawler-Steuerung von Cloudflare

ClaudeBot bewegt sich in einem breiteren Infrastrukturumfeld, in dem Netzwerkanbieter wie [Cloudflare](https://mimirwiki.com/de/wiki/cloudflare) automatisierten Datenverkehr klassifizieren und Website-Betreibern feingranulare Kontrollen über KI-Crawler anbieten.[6][7] In einer Verkehrsanalyse von Cloudflare vom 1. Juli 2025, die den Zeitraum von Mai 2024 bis Mai 2025 abdeckt, meldete das Unternehmen einen Anstieg des Verkehrs von KI- und Suchcrawlern um 18 %. Der Verkehr von [OpenAI](https://mimirwiki.com/de/wiki/openai)s [GPTBot](https://mimirwiki.com/de/wiki/gptbot) wuchs um 305 %, der von Googlebot um 96 %.[9]

Am 1. Juli 2026 führte Cloudflare für alle Kundentarife KI-Verkehrsoptionen ein, damit Website-Betreiber Such-, Agenten- und Trainingsverkehr getrennt erkennen und verwalten können.[7] Am selben Tag aktualisierte Cloudflare seine BotBase-Taxonomie. Jeder erfasste Bot wird nun nach Verhalten und nach Art des Betreiberzugangs klassifiziert. Dabei wurde die bisherige Trennung zwischen verifizierten Bots und signierten Agenten durch ein Feld mit den Werten `Direct` und `Intermediary` ersetzt.[6]

| BotBase-Klassifikationsdimension | Kategorie | Definition von Cloudflare (Dokumentation aktualisiert am 12. November 2026) |
| --- | --- | --- |
| Verhalten (verwaltete KI-Voreinstellung) | Training | Crawling zum Trainieren oder Feinabstimmen von Modellen |
| Verhalten (verwaltete KI-Voreinstellung) | Suche | Crawling zum Aufbau von Suchindizes oder RAG-Datenbanken |
| Verhalten (verwaltete KI-Voreinstellung) | Agent | Nutzergesteuerte Agenten, die im Auftrag einer Person eine Seite besuchen |
| Betreiberzugang | Direct | Wird von einem einzelnen, eng begrenzten Betreiber betrieben, meist auf eigener Infrastruktur |
| Betreiberzugang | Intermediary | Agentischer Dienst, der von vielen Endnutzern gesteuert wird und dadurch transitives Vertrauen einführt |

Laut der Dokumentation von Cloudflare zu verifizierten Bots (zuletzt aktualisiert am 12. November 2026) setzt der verifizierte Status eine deterministische Selbstidentifikation voraus. Diese erfolgt über kryptografische [Web Bot Auth](https://mimirwiki.com/de/wiki/web-bot-auth)-Signaturen, eine veröffentlichte IP-Liste mit stabilem User-Agent oder Reverse DNS. Hinzu kommt ein nicht missbräuchliches Verhalten, das `robots.txt` und Crawl-Anweisungen bei angemessenen Anfragefrequenzen befolgt.[6] Veraltete WAF-Kategorien wie `AI Crawler`, `AI Search` und `AI Assistant` bleiben aus Gründen der Abwärtskompatibilität neben der aktualisierten Taxonomie verfügbar.[6] Cloudflare führt die Nichtbeachtung der Anweisung `crawl-delay` in `robots.txt` als Richtlinienverstoß auf, der dazu führen kann, dass ein KI-Crawler aus der globalen Positivliste entfernt wird. Wiederholte Verstöße oder uneinheitliche Einhaltung über alle Bots einer Organisation hinweg können dazu führen, dass der verifizierte Status für alle Bots dieser Organisation entzogen wird.[6]

Am 15. September 2026 kündigte Cloudflare außerdem eine Einstellung „Disallow AI Training“ sowie eine Kennzeichnung „Accountable“ an. Damit können Website-Betreiber in der Suche indiziert bleiben und zugleich das KI-Training untersagen. Cloudflare erklärte, dass Apple, Google und Microsoft diese Einstellung beachten oder sich verpflichtet haben, dies zu tun.[8]

## Berichte von Verlagen und Scraping-Klagen gegen ClaudeBot

ClaudeBot hat öffentliche Betriebsberichte von Website-Administratoren über hohe Anfragevolumina ausgelöst, während die allgemeineren Web-Crawling-Praktiken von Anthropic Gegenstand von Gerichtsverfahren geworden sind.[2][3] Am 25. Juli 2024 berichtete *The Verge*, dass iFixit-CEO Kyle Wiens erklärt habe, ClaudeBot habe innerhalb von 24 Stunden fast eine Million Anfragen an die Server von iFixit gesendet. Dies habe Betriebsalarme ausgelöst und ein Eingreifen des DevOps-Teams von iFixit erforderlich gemacht.[3]

Die Nutzungsbedingungen von iFixit untersagten das Reproduzieren, Kopieren oder Verbreiten von Seiteninhalten ohne ausdrückliche vorherige schriftliche Genehmigung. Ausdrücklich eingeschlossen waren das Training von Modellen für maschinelles Lernen oder KI.[3] Auf Nachfrage von *404 Media* verwies Anthropic auf seine FAQ-Seite, die angibt, dass der Crawler über `robots.txt` blockiert werden kann.[3] Nachdem iFixit seiner Datei `robots.txt` eine Regel `crawl-delay` hinzugefügt hatte, sagte Wiens gegenüber *The Verge*, die Serverprotokolle zeigten, dass ClaudeBot aufgehört habe. Eine Stellungnahme von Anthropic durch Jennifer Martinez erklärte, Anthropic respektiere `robots.txt`, und der Crawler habe das Signal beachtet, sobald iFixit es umgesetzt hatte.[3]

Im selben Diskussionsthread vom Juli 2024, den Wiens auf X gestartet hatte, erklärten der Mitgründer von Read the Docs, Eric Holscher, und der CEO von Freelancer.com, Matt Barrie, dass ihre Websites ebenfalls von starkem Scraping durch den Crawler von Anthropic betroffen gewesen seien.[3] *The Verge* merkte außerdem an, dass das Linux-Mint-Webforum im April 2024 einen Ausfall einer Website auf die Serverbelastung durch das Scraping von ClaudeBot zurückführte.[3]

In Änderung Nr. 3 zum Formular S-1, eingereicht am 17. November 2026, gab Anthropic, PBC bekannt, dass seine Scraping-, Web-Crawling- und Datenerhebungsaktivitäten zu Rechtsstreitigkeiten geführt haben und weiterhin Gegenstand von Verfahren sind, in denen Gesetzesverstöße behauptet werden.[2] Konkret nennt die Einreichung `Reddit, Inc. v. Anthropic PBC`. In diesem Verfahren behauptet Reddit, Anthropic habe unrechtmäßig auf Beiträge zugegriffen, die auf der Plattform von Reddit gespeichert sind, und damit Reddits Rechte verletzt.[2] Anthropic reichte am 3. Juli 2025 einen Antrag auf Verweisung an das Bundesgericht ein (Notice of Removal). Der Fall wurde am 30. März 2026 an ein Gericht des Bundesstaates zurückverwiesen, und das Verfahren war zum 17. November 2026 weiterhin anhängig.[2] Anthropic legte zudem als Geschäftsrisiko offen, dass ein ungünstiger Vergleich oder ein ungünstiges Urteil in Crawling-Verfahren dazu führen könnte, bestimmte Scraping- oder Crawling-Techniken einzustellen, alternative Methoden der Datenerhebung zu entwickeln oder erhebliche Summen zu zahlen.[2]

## Häufig gestellte Fragen

### Wofür wird ClaudeBot verwendet?

Laut Stand 23. November 2026 nutzt Anthropic ClaudeBot, um öffentlich verfügbare Webinhalte zu sammeln, die zum Training seiner generativen KI-Modelle beitragen können. Anthropic betreibt Claude-SearchBot separat für die Suchindizierung und Claude-User für den Abruf von Webseiten als Reaktion auf Nutzeranfragen. [4]

### Wie können Website-Betreiber ClaudeBot sperren oder in der Rate begrenzen?

Website-Betreiber können ClaudeBot sperren, indem sie `User-agent: ClaudeBot` und `Disallow: /` in die Datei robots.txt im Stammverzeichnis jeder Domain und Subdomain aufnehmen, die ausgeschlossen werden soll. Die Crawl-Frequenz lässt sich außerdem mit der nicht standardisierten Erweiterung `Crawl-delay` drosseln. Seit dem 30. Oktober 2026 erkennt Anthropic zudem das Entwurfs-Präferenzsignal der IETF aipref gegen KI-Training an. [1][4]

### Verhindert das Sperren von ClaudeBot, dass Claude während eines Nutzergesprächs Seiten abruft?

Nein. Die Einschränkung von ClaudeBot signalisiert, dass künftige Inhalte der Website aus den Trainingsdatensätzen von Anthropic ausgeschlossen werden sollen. Der Abruf von Seiten auf Nutzeranfrage erfolgt über Claude-User, die Suchindizierung über Claude-SearchBot. Website-Betreiber können daher für jeden Bot separate robots.txt-Regeln festlegen. [4]

### Warum rät Anthropic davon ab, ClaudeBot allein über die IP-Adresse zu blockieren?

Laut Stand 23. November 2026 erklärt die Crawler-Dokumentation von Anthropic, dass das Blockieren der IP-Adressen seiner Bots die Crawler daran hindert, die Datei robots.txt einer Website zu lesen. IP-Blockierung kann daher einen Widerspruch nicht zuverlässig oder dauerhaft garantieren. Anthropic veröffentlicht eine Liste seiner Quell-IP-Adressen, damit Administratoren prüfen können, ob ein Crawler von Anthropic stammt. [4]

### Wie kategorisiert Cloudflare Trainings-Crawler wie ClaudeBot?

Nach der am 1. Juli 2026 eingeführten BotBase-Taxonomie klassifiziert Cloudflare Bots nach Verhaltensweisen wie Training (Trainieren oder Feinabstimmen von Modellen), Search (Suchindizes oder RAG-Datenbanken) und Agent (nutzergesteuertes Browsen), jeweils mit verwalteten Voreinstellungen für alle Tarife. Cloudflare verlangt außerdem, dass verifizierte Bots sich deterministisch identifizieren und robots.txt-Anweisungen einschließlich crawl-delay beachten. [6][7]

### Welche Rechtsstreitigkeiten über Web-Crawling hat Anthropic in SEC-Einreichungen offengelegt?

In Änderung Nr. 3 zum Formular S-1, das am 17. November 2026 bei der SEC eingereicht wurde, legte Anthropic, PBC anhängige Verfahren in `Reddit, Inc. v. Anthropic PBC` offen. Darin wird behauptet, auf Beiträge, die auf der Plattform von Reddit gespeichert sind, sei unrechtmäßig zugegriffen worden. Anthropic reichte am 3. Juli 2025 einen Antrag auf Verweisung an das Bundesgericht ein. Der Fall wurde am 30. März 2026 an ein Gericht des Bundesstaates zurückverwiesen. [2]

## Zitierfähige Sätze

- Laut Stand 23. November 2026 dokumentiert Anthropic drei Web-Roboter: ClaudeBot zur Erhebung von Trainingsdaten für KI-Modelle, Claude-SearchBot zur Suchindizierung und Claude-User für vom Nutzer ausgelöste Seitenabrufe. [4]
- Laut Stand 23. November 2026 erklärt Anthropic, dass seine Web-Bots robots.txt-Anweisungen beachten, die nicht standardisierte Erweiterung Crawl-delay unterstützen und keine CAPTCHAs umgehen. [4]
- Seit dem 30. Oktober 2026 erkennt Anthropic ein maschinenlesbares Signal „kein KI-Training“ an, das auf dem Entwurf der IETF-Arbeitsgruppe aipref basiert. Ausdrückliche ClaudeBot-Regeln in robots.txt haben dabei Vorrang. [4]
- RFC 9309, von der IETF im September 2022 veröffentlicht, spezifiziert das Robots Exclusion Protocol und stellt klar, dass robots.txt-Regeln keine Form der Zugriffsberechtigung sind. [1]
- Im Juli 2024 berichtete iFixit-CEO Kyle Wiens, dass ClaudeBot innerhalb von 24 Stunden fast eine Million Anfragen an die Server von iFixit gesendet habe, und dass der Crawler aufhörte, nachdem iFixit eine Crawl-delay-Anweisung in robots.txt ergänzt hatte. [3]
- Die Datenschutzerklärung von Anthropic, gültig ab 10. September 2026, nennt öffentlich verfügbare Internetinformationen als eine von sechs Datenquellen für das Training der Modelle von Anthropic. [5]
- In Änderung Nr. 3 zum Formular S-1, eingereicht bei der SEC am 17. November 2026, gab Anthropic, PBC an, dass Reddit, Inc. v. Anthropic PBC nach der Zurückverweisung an ein Gericht des Bundesstaates am 30. März 2026 weiterhin anhängig ist. [2]
- Die Verkehrsanalyse von Cloudflare vom 1. Juli 2025 meldete für den Zeitraum Mai 2024 bis Mai 2025 einen Anstieg des Verkehrs von KI- und Suchcrawlern um 18 %, wobei der GPTBot-Verkehr um 305 % und der Googlebot-Verkehr um 96 % zunahm. [9]

## Zeitleiste

- 2022-09: Die IETF veröffentlicht RFC 9309 und standardisiert damit das Robots Exclusion Protocol (robots.txt). [1]
- 2024-04: Das Linux-Mint-Webforum führt einen Ausfall einer Website auf die Serverbelastung durch das Scraping von ClaudeBot zurück. [3]
- 2024-07-25: The Verge berichtet, dass ClaudeBot innerhalb von 24 Stunden fast eine Million Anfragen an iFixit gesendet hat, und dass der Crawler aufhörte, nachdem iFixit eine Crawl-delay-Anweisung in robots.txt ergänzt hatte. [3]
- 2025-07-01: Cloudflare veröffentlicht eine Verkehrsanalyse für Crawler, die einen Anstieg des Verkehrs von KI- und Suchcrawlern um 18 % zwischen Mai 2024 und Mai 2025 meldet; GPTBot legte um 305 % zu, Googlebot um 96 %. [9]
- 2025-07-03: Anthropic reicht in Reddit, Inc. v. Anthropic PBC, einem Verfahren wegen unrechtmäßigen Zugriffs auf Reddit-Beiträge, einen Antrag auf Verweisung an das Bundesgericht ein. [2]
- 2026-03-30: Reddit, Inc. v. Anthropic PBC wird vom Bundesgericht an ein Gericht des Bundesstaates zurückverwiesen. [2]
- 2026-07-01: Cloudflare führt für alle Kunden separate Optionen für Such-, Agenten- und Trainingsverkehr ein und ergänzt in BotBase die Zugangskennzeichnungen Direct und Intermediary. [6][7]
- 2026-09-10: Die Datenschutzerklärung von Anthropic in ihrer aktualisierten Fassung tritt in Kraft und nennt öffentlich verfügbare Internetinformationen als eine von sechs Quellen für Modelltrainingsdaten. [5]
- 2026-09-15: Cloudflare kündigt die Einstellung „Disallow AI Training“ und die Kennzeichnung „Accountable“ an, mit denen Websites in der Suche indiziert bleiben und KI-Training untersagen können. Laut Cloudflare beachten Apple, Google und Microsoft diese Einstellung oder haben sich verpflichtet, dies zu tun. [8]
- 2026-10-30: Anthropic beginnt, ein maschinenlesbares Signal „kein KI-Training“ anzuerkennen, das auf dem Entwurf der IETF-Arbeitsgruppe aipref basiert. [4]
- 2026-11-17: Anthropic, PBC reicht Änderung Nr. 3 zum Formular S-1 bei der SEC ein und legt dabei Web-Crawling-Methoden, Grenzen bei der Einhaltung von robots.txt und anhängige Crawling-Verfahren offen. [2]

## Quellen

1. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). veröffentlicht 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (geprüft 2026-11-23; tier 1: government or public registry)
2. Anthropic, PBC - S-1/A-3. U.S. Securities and Exchange Commission (EDGAR). veröffentlicht 2026-11-17. https://www.sec.gov/Archives/edgar/data/2130357/000162828026074338/anthropicpbc-sx1ax3.htm (geprüft 2026-11-23; tier 1: government or public registry)
3. Anthropic’s crawler is ignoring websites’ anti-AI scraping policies | The Verge. The Verge. veröffentlicht 2024-07-25. https://www.theverge.com/2024/7/25/24205943/anthropic-ai-web-crawler-claudebot-ifixit-scraping-training-data (geprüft 2026-11-23; tier 2: academic or news)
4. Does Anthropic crawl data from the web, and how can site owners block the crawler? | Claude Help Center. Anthropic. https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler (geprüft 2026-11-23; tier 3: official site)
5. Privacy Policy \ Anthropic. Anthropic. veröffentlicht 2026-09-10. https://www.anthropic.com/legal/privacy (geprüft 2026-11-23; tier 3: official site)
6. Verified bots · Cloudflare bot solutions docs. Cloudflare. veröffentlicht 2026-11-12. https://developers.cloudflare.com/bots/concepts/bot/verified-bots/ (geprüft 2026-11-23; tier 3: official site)
7. Your site, your rules: new AI traffic options for all customers | Cloudflare Blog. The Cloudflare Blog. veröffentlicht 2026-07-01. https://blog.cloudflare.com/content-independence-day-ai-options/ (geprüft 2026-11-23; tier 3: official site)
8. Have it both ways: stay discoverable in search while disallowing AI training | Cloudflare Blog. The Cloudflare Blog. veröffentlicht 2026-09-15. https://blog.cloudflare.com/accountable-mixed-use-ai-crawlers/ (geprüft 2026-11-23; tier 3: official site)
9. From Googlebot to GPTBot: Who’s crawling your site in 2025 | Cloudflare Blog. The Cloudflare Blog. veröffentlicht 2025-07-01. https://blog.cloudflare.com/from-googlebot-to-gptbot-whos-crawling-your-site-in-2025/ (geprüft 2026-11-23; tier 3: official site)
10. Anthropic Crawler IP Prefixes (bots.json). Anthropic. veröffentlicht 2026-10-20. https://claude.com/crawling/bots.json (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "ClaudeBot." Version 919281e6, 2026-11-25. https://mimirwiki.com/de/wiki/claudebot
