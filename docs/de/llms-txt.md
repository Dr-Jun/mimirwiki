---
title: "llms.txt"
subtitle: "Vorgeschlagene Markdown-Datei, die KI-Agenten zu den wichtigsten Inhalten einer Website führt"
canonical_url: https://mimirwiki.com/de/wiki/llms-txt
language: de
page_class: anchor
revision_sha256: a320412b1bed8daf2ad1107492c858b88dcc6fa427db4bbcf7d2d881c19db2c5
date_modified: 2026-11-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/de/wiki/llms-txt.md
  txt: https://mimirwiki.com/de/wiki/llms-txt.txt
  json: https://mimirwiki.com/de/wiki/llms-txt.json
  jsonld: https://mimirwiki.com/de/wiki/llms-txt.jsonld
translations:
  en: https://mimirwiki.com/wiki/llms-txt
  ko: https://mimirwiki.com/ko/wiki/llms-txt
  ja: https://mimirwiki.com/ja/wiki/llms-txt
  zh: https://mimirwiki.com/zh/wiki/llms-txt
  es: https://mimirwiki.com/es/wiki/llms-txt
  fr: https://mimirwiki.com/fr/wiki/llms-txt
  pt: https://mimirwiki.com/pt/wiki/llms-txt
  ru: https://mimirwiki.com/ru/wiki/llms-txt
  it: https://mimirwiki.com/it/wiki/llms-txt
  hi: https://mimirwiki.com/hi/wiki/llms-txt
  ar: https://mimirwiki.com/ar/wiki/llms-txt
---

# llms.txt

> llms.txt ist eine vorgeschlagene Webkonvention. Eine Markdown-Datei, meist unter /llms.txt, gibt KI-Agenten einen kurzen Überblick über eine Website und verlinkt auf bereinigte Markdown-Fassungen ihrer wichtigsten Seiten. Jeremy Howard veröffentlichte den Vorschlag am 3. September 2024 und Version 2 im August 2026. Der Vorschlag ist offen für Beiträge aus der Community. Die Veröffentlichung der Datei ist freiwillig.

llms.txt ist eine vorgeschlagene Webkonvention, nach der eine Website eine Markdown-Datei namens llms.txt veröffentlicht. Sie gibt großen Sprachmodellen und KI-Agenten einen kurzen Überblick über die Website und verlinkt auf ausführlichere, für Sprachmodelle aufbereitete Inhalte. Jeremy Howard veröffentlichte den Vorschlag am 3. September 2024 auf llmstxt.org und legte im August 2026 eine zweite Fassung (v2) vor. Die Datei kann im Wurzelpfad der Website (/llms.txt) oder unter einem beliebigen Unterpfad liegen. Ihre Abschnitte folgen einer festen Reihenfolge, die sich mit herkömmlichen Parsern verarbeiten lässt. llmstxt.org stellt llms.txt als Vorschlag vor, zu dem die Community weiterhin Beiträge leisten kann.

**Auch bekannt als:** /llms.txt, Die Datei /llms.txt, Vorschlag zu llms.txt

## Wichtige Fakten

- **Erstveröffentlichung:** 2024-09-03 [1]
- **Aktuelle Version:** v2 (August 2026) (Stand 2026-11-21) [2]
- **Autor:** Jeremy Howard [1]
- **Erforderlicher Inhalt:** Eine H1-Überschrift mit dem Namen des Projekts oder der Website [1]
- **Speicherort:** /llms.txt im Wurzelpfad der Website oder unter einem beliebigen Unterpfad [1]

## Grunddaten

- **Typ:** Vorgeschlagene Webkonvention für eine Markdown-Übersichtsdatei für große Sprachmodelle und KI-Agenten [1]
- **Autor:** Jeremy Howard [1]
- **Erstveröffentlichung:** 2024-09-03 [1]
- **Aktuelle Version:** v2 (August 2026) (Stand 2026-11-21) [2]
- **Dateiname:** llms.txt [1]
- **Speicherort:** Wurzelpfad der Website (/llms.txt) oder ein beliebiger Unterpfad, etwa /docs/llms.txt [1]
- **Format:** Markdown mit fester Abschnittsreihenfolge [1]
- **Erforderlicher Inhalt:** Eine H1-Überschrift mit dem Namen des Projekts oder der Website [1]
- **Auffindbarkeit:** Linkrelationen alternate (Typ text/markdown) und describedby [1]
- **Status:** Vorschlag, offen für Beiträge aus der Community [1]
- **Repository:** github.com/AnswerDotAI/llms-txt (Apache-2.0-Lizenz) [3]
- **Referenzwerkzeug:** Python-Paket llms-txt mit dem Befehl llms_txt2ctx [4]

## Was ist llms.txt?

llms.txt ist ein Vorschlag für eine Datei im Format [Markdown](https://mimirwiki.com/de/wiki/markdown), die eine Website veröffentlicht, um großen Sprachmodellen (LLMs) und KI-Agenten einen kompakten Überblick über ihre Inhalte zu geben.[1] Der Vorschlag geht davon aus, dass Webseiten für menschliche Leser gestaltet sind. Auf einer HTML-Seite sind die eigentlichen Informationen von Navigationselementen, Werbung und Skripten umgeben, und die meisten Websites sind zu umfangreich für das Kontextfenster eines Modells.[1] Eine llms.txt-Datei bündelt daher kurze Hintergrundinformationen, Hinweise und Links zu ausführlicheren Markdown-Dateien.[1]

Der Vorschlag zu llms.txt besteht aus zwei Teilen. Der erste ist die Datei `llms.txt` selbst. Der zweite ist eine bereinigte Markdown-Fassung jeder Seite, die ein Agent benötigen könnte. Sie wird unter derselben URL wie die Originalseite mit der Endung `.md` bereitgestellt.[1] Agenten sollen die llms.txt-Datei lesen oder durchsuchen und den passenden Links folgen. So werden ausführliche Inhalte erst bei Bedarf abgerufen.[1]

Jeremy Howard veröffentlichte den Vorschlag zu llms.txt am 3. September 2024 und legte im August 2026 eine überarbeitete Fassung mit der Bezeichnung v2 vor.[1][2] Der Vorschlag wird im Repository AnswerDotAI/llms-txt auf GitHub unter der Apache-2.0-Lizenz gepflegt.[3] Dem Vorschlag zufolge kommen llms.txt-Dateien am häufigsten in Softwaredokumentationen zum Einsatz.[1]

## Dateiformat von llms.txt

Eine llms.txt-Datei ist in Markdown geschrieben und enthält die folgenden Bestandteile in fester Reihenfolge.[1]

- Eine optionale Byte-Reihenfolgemarkierung (Byte Order Mark, BOM)
- Eine H1-Überschrift mit dem Namen des Projekts oder der Website als einziger Pflichtbestandteil
- Einen Zitatblock mit einer kurzen Zusammenfassung des Projekts
- Beliebig viele optionale Markdown-Abschnitte mit ausführlicheren Informationen, die aus beliebigen Markdown-Elementen außer Überschriften bestehen können
- Beliebig viele optionale Abschnitte mit H2-Überschrift und jeweils einer Liste von Links zu weiterführenden Informationen

Jeder Eintrag in einer llms.txt-Linkliste ist ein Markdown-Link der Form `[name](url)`. Darauf können optional ein Doppelpunkt und Hinweise zur verlinkten Datei folgen.[1] Ein Abschnitt mit dem Titel „Optional“ enthält weiterführende Links von geringerer Priorität, die ein Agent bei Bedarf an einem kürzeren Kontext überspringen kann. In v2 ist der Abschnitt nur noch eine Konvention, da das Werkzeug, das ihn gesondert verarbeitete, nicht mehr Teil des Vorschlags ist.[1][2]

Der Vorschlag sieht Markdown vor, da Sprachmodelle und Agenten die Dateien lesen sollen. Ein strukturiertes Format wie XML ist dafür nicht vorgesehen. Der feste Aufbau erlaubt dennoch die Verarbeitung mit herkömmlichen Parsern und regulären Ausdrücken.[1]

## Speicherort und Auffindbarkeit von llms.txt

Eine llms.txt-Datei kann im Wurzelpfad einer Website unter `/llms.txt` oder unter einem beliebigen Unterpfad wie `/docs/llms.txt` liegen. Die Datei gilt für die URLs unterhalb ihres Pfads. Wenn mehrere Dateien für eine URL gelten, sollen Agenten die Datei mit dem spezifischsten Pfad verwenden.[1] Die erste Fassung des Vorschlags erlaubte Unterpfade, ohne deren Geltungsbereich festzulegen. Version 2 ergänzte diese Regel.[2]

Für einzelne Seiten sieht der Vorschlag eine Markdown-Fassung unter derselben URL vor. Dazu kann die Endung `.md` entweder angehängt (`page.html.md`) oder an die Stelle der bisherigen Endung gesetzt werden (`page.md`). Bei URLs ohne Dateinamen wird `index.html.md` oder `index.md` verwendet.[1] Die erste Fassung sah nur das Anhängen der Endung vor.[2]

Version 2 ergänzte die Auffindbarkeit über standardisierte Linkrelationen. Ein Link mit `rel="alternate"` und `type="text/markdown"` verweist auf die Markdown-Fassung einer Seite. `rel="describedby"` verweist auf die für diese Seite geltende llms.txt-Datei. Beide Links können als HTML-Elemente vom Typ `link` oder in einem HTTP-Header namens `Link` angegeben werden.[1][2] Die Relationstypen `alternate` und `describedby` sind im IANA-Register für Linkrelationen eingetragen.[9] Der Vorschlag verzichtet auf das in RFC 8615 definierte Pfadpräfix `/.well-known/`. Als Begründung nennt er, dass Well-known-URIs nur im Wurzelpfad eines Ursprungs angelegt werden können, während viele Autoren lediglich einen Pfad auf einem gemeinsam genutzten Host kontrollieren.[1][8]

## Unterschiede zwischen llms.txt, robots.txt und sitemap.xml

llms.txt und [robots.txt](https://mimirwiki.com/de/wiki/robots-txt) erfüllen unterschiedliche Aufgaben. Das Robots Exclusion Protocol, das die IETF im September 2022 als RFC 9309 veröffentlichte, ermöglicht es den Betreibern eines Dienstes, den Zugriff von Crawlern auf dessen Inhalte zu regeln.[7] Der Vorschlag zu llms.txt überlässt die Zugriffsregeln der Datei robots.txt. Er beschreibt die Inhalte von llms.txt als Informationen für den Abruf bei Bedarf, etwa wenn ein Agent bei der Unterstützung eines Nutzers Informationen zu einem Thema benötigt.[1]

Auch von einer [Sitemap](https://mimirwiki.com/de/wiki/sitemaps) unterscheidet sich llms.txt. Eine Sitemap listet alle indexierbaren, für Menschen lesbaren Seiten einer Website auf. Der Vorschlag nennt drei Gründe, weshalb eine Sitemap llms.txt nicht ersetzen kann. Sie führt häufig keine für LLMs lesbaren Seitenfassungen auf, enthält keine URLs externer Websites und erfasst Dokumente, deren Gesamtumfang üblicherweise ein Kontextfenster übersteigt.[1] llms.txt wird als redaktionell zusammengestellter Überblick beschrieben.[1]

Der Autor ging davon aus, dass llms.txt hauptsächlich bei der Inferenz nützlich sein würde, also beim Beantworten einer Frage, und nicht beim Modelltraining. Laut Version 2 entspricht dies der bisherigen Nutzung der Datei.[1]

## Verbreitung von llms.txt und verfügbare Werkzeuge

Laut der vom Autor verfassten Version 2 des Vorschlags veröffentlichen Tausende Websites eine llms.txt-Datei. Auch für die Entwicklerdokumentation von OpenAI, Anthropic und Googles Gemini API wird jeweils eine solche Datei bereitgestellt.[1] Als Beispiele für Plattformen und Plugins, die die Datei automatisch erzeugen können, nennt der Text Mintlify, GitBook, Yoast SEO, AIOSEO und Wix.[1]

Laut eigener Dokumentation stellt Mintlify im Wurzelpfad jedes Dokumentationsprojekts eine llms.txt-Datei bereit und erzeugt zusätzlich eine Datei namens `llms-full.txt`.[10] Der Name `llms-full.txt` stammt von solchen Plattformen und kommt im Vorschlag auf llmstxt.org nicht vor.[1][10] Ein öffentliches Beispiel ist die Dokumentationswebsite des [Model Context Protocol](https://mimirwiki.com/de/wiki/model-context-protocol), die unter `modelcontextprotocol.io/llms.txt` ein Verzeichnis ihrer Seiten bereitstellt.[11]

llmstxt.org dokumentiert das Python-Paket `llms-txt` mit dem Kommandozeilenwerkzeug `llms_txt2ctx`. Das Werkzeug liest eine llms.txt-Datei ein und erstellt daraus eine XML-Kontextdatei.[4] Die erste Fassung des Vorschlags beschrieb dieses Werkzeug. In Version 2 gehört die Erweiterung des Kontexts nicht mehr zum Vorschlag selbst.[2]

## Status und Grenzen von llms.txt

llms.txt ist ein Vorschlag. Laut llmstxt.org ist die Spezifikation offen für Beiträge aus der Community. Eine informelle Übersicht dazu wird in einem öffentlichen GitHub-Repository gepflegt.[1] Die zuletzt am 5. Mai 2026 aktualisierte Lighthouse-Dokumentation von Chrome bezeichnet llms.txt als eine Konvention, die sich noch herausbildet. Da die Bereitstellung der Datei freiwillig ist, stuft Lighthouse die llms.txt-Prüfung als nicht anwendbar ein, wenn eine Website für die Datei den HTTP-Statuscode 404 zurückgibt. Lighthouse beanstandet eine Seite nur, wenn beim Abruf ein Serverfehler auftritt.[5]

Für die KI-Suchfunktionen von Google ist die Veröffentlichung einer llms.txt-Datei keine Voraussetzung. Laut der zuletzt am 10. Dezember 2025 aktualisierten Dokumentation von Google Search Central müssen Websitebetreiber keine neuen maschinenlesbaren Dateien oder KI-Textdateien erstellen, damit ihre Inhalte in den KI-Übersichten (AI Overviews) oder im KI-Modus (AI Mode) erscheinen können.[6]

llms.txt ersetzt keine anderen Webkonventionen. Zugriffsregeln für Crawler legt weiterhin robots.txt fest. Das vollständige Verzeichnis der Seiten ist Aufgabe einer Sitemap.[1][7] Laut Vorschlag kann eine llms.txt-Datei auf das Markup für strukturierte Daten einer Website verweisen, damit Modelle dieses Markup im jeweiligen Kontext interpretieren können.[1]

## Häufig gestellte Fragen

### Was ist llms.txt?

llms.txt ist eine vorgeschlagene Markdown-Datei, die eine Website veröffentlicht, um KI-Agenten einen kurzen Überblick über die Website zu geben und auf ausführlichere Inhalte zu verlinken. Jeremy Howard veröffentlichte den Vorschlag am 3. September 2024. [1]

### Wo wird eine llms.txt-Datei abgelegt?

Im Wurzelpfad unter /llms.txt oder unter einem beliebigen Unterpfad wie /docs/llms.txt. Die Datei gilt für alle URLs unterhalb ihres Pfads. Treffen mehrere Dateien auf eine URL zu, gilt die Datei mit dem spezifischsten Pfad. [1]

### Ist llms.txt ein offizieller Webstandard?

llmstxt.org beschreibt llms.txt als Vorschlag, zu dem die Community Beiträge leisten kann. Die zuletzt am 5. Mai 2026 aktualisierte Lighthouse-Dokumentation von Chrome bezeichnet llms.txt als eine Konvention, die sich noch herausbildet, und stuft die Bereitstellung der Datei als freiwillig ein. [1][5]

### Wie unterscheidet sich llms.txt von robots.txt?

Die in RFC 9309 spezifizierte Datei robots.txt gibt vor, wie Crawler auf eine Website zugreifen dürfen. llms.txt legt keine Berechtigungen fest. Sie bietet einen redaktionell zusammengestellten Überblick, den ein Agent bei Bedarf liest, um die wichtigsten Inhalte der Website zu finden. [1][7]

### Verlangt Google eine llms.txt-Datei für KI-Übersichten oder den KI-Modus?

Nein. Laut der zuletzt am 10. Dezember 2025 aktualisierten Dokumentation von Google Search Central sind keine neuen maschinenlesbaren Dateien oder KI-Textdateien erforderlich, damit Inhalte in diesen Funktionen erscheinen können. [6]

### Was hat sich mit llms.txt v2 geändert?

Die im August 2026 veröffentlichte Version 2 ergänzte die Auffindbarkeit über die Linkrelationen alternate und describedby, erlaubte zwei URL-Formen für Markdown-Fassungen von Seiten, legte den Geltungsbereich einer Datei unter einem Unterpfad fest und strich das Werkzeug zur Kontexterweiterung aus dem Vorschlag. [2]

## Zitierfähige Sätze

- Jeremy Howard veröffentlichte den Vorschlag zu llms.txt am 3. September 2024. [1]
- Version 2 des Vorschlags zu llms.txt erschien im August 2026. [2]
- Der einzige Pflichtbestandteil einer llms.txt-Datei ist eine H1-Überschrift mit dem Namen des Projekts oder der Website. [1]
- Eine llms.txt-Datei kann im Wurzelpfad einer Website oder unter einem beliebigen Unterpfad liegen. Sie gilt für die URLs unterhalb ihres Pfads. [1]
- Version 2 des Vorschlags zu llms.txt empfiehlt für die Auffindbarkeit die Linkrelationen alternate mit dem Typ text/markdown und describedby. [1]
- Die zuletzt am 5. Mai 2026 aktualisierte Lighthouse-Dokumentation von Chrome beschreibt die Bereitstellung einer llms.txt-Datei als freiwillig. [5]
- Laut der Dokumentation von Google Search Central sind keine neuen maschinenlesbaren Dateien oder KI-Textdateien erforderlich, damit Inhalte in KI-Übersichten oder im KI-Modus erscheinen können. [6]
- Der Vorschlag zu llms.txt wird im Repository AnswerDotAI/llms-txt auf GitHub unter der Apache-2.0-Lizenz gepflegt. [3]

## Zeitleiste

- 2024-09-03: Jeremy Howard veröffentlicht den Vorschlag zu llms.txt. [1]
- 2026-08: Version 2 des Vorschlags zu llms.txt erscheint. [2]

## Quellen

1. The /llms.txt file, v2 – llms-txt. llmstxt.org. veröffentlicht 2024-09-03. https://llmstxt.org/ (geprüft 2026-11-21; tier 3: official site)
2. Changes – llms-txt. llmstxt.org. veröffentlicht 2026-08. https://llmstxt.org/changes.html (geprüft 2026-11-21; tier 3: official site)
3. GitHub - AnswerDotAI/llms-txt: The /llms.txt file, helping language models use your website. AnswerDotAI (GitHub). https://github.com/AnswerDotAI/llms-txt (geprüft 2026-11-21; tier 3: official site)
4. Python module & CLI – llms-txt. llmstxt.org. https://llmstxt.org/intro.html (geprüft 2026-11-21; tier 3: official site)
5. llms.txt | Lighthouse | Chrome for Developers. Google (Chrome for Developers). veröffentlicht 2026-05-05. https://developer.chrome.com/docs/lighthouse/agentic-browsing/llms-txt (geprüft 2026-11-21; tier 3: official site)
6. AI Features and Your Website | Google Search Central | Documentation | Google for Developers. Google Search Central. veröffentlicht 2025-12-10. https://developers.google.com/search/docs/appearance/ai-features (geprüft 2026-11-21; tier 3: official site)
7. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). veröffentlicht 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (geprüft 2026-11-21; tier 1: government or public registry)
8. RFC 8615: Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). veröffentlicht 2019-05. https://www.rfc-editor.org/rfc/rfc8615.txt (geprüft 2026-11-21; tier 1: government or public registry)
9. Link Relations. Internet Assigned Numbers Authority (IANA). veröffentlicht 2026-06-12. https://www.iana.org/assignments/link-relations/link-relations.xhtml (geprüft 2026-11-21; tier 1: government or public registry)
10. llms.txt - Mintlify. Mintlify. https://www.mintlify.com/docs/ai/llmstxt (geprüft 2026-11-21; tier 3: official site)
11. Model Context Protocol (llms.txt documentation index). Model Context Protocol project. https://modelcontextprotocol.io/llms.txt (geprüft 2026-11-21; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "llms.txt." Version a320412b, 2026-11-21. https://mimirwiki.com/de/wiki/llms-txt
