---
title: "Markdown"
subtitle: "Leichtgewichtige Auszeichnungssprache für Klartext, Medientyp text/markdown und standardisierte Spezifikationen wie CommonMark und GFM"
canonical_url: https://mimirwiki.com/de/wiki/markdown
language: de
page_class: anchor
revision_sha256: 192a7b0d456fbf3107ffac6b418bff4235bc8c2b54f61038e591c91d0d7357d2
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/markdown.md
  txt: https://mimirwiki.com/de/wiki/markdown.txt
  json: https://mimirwiki.com/de/wiki/markdown.json
  jsonld: https://mimirwiki.com/de/wiki/markdown.jsonld
translations:
  en: https://mimirwiki.com/wiki/markdown
  ko: https://mimirwiki.com/ko/wiki/markdown
  ja: https://mimirwiki.com/ja/wiki/markdown
  zh: https://mimirwiki.com/zh/wiki/markdown
  es: https://mimirwiki.com/es/wiki/markdown
  fr: https://mimirwiki.com/fr/wiki/markdown
  pt: https://mimirwiki.com/pt/wiki/markdown
  ru: https://mimirwiki.com/ru/wiki/markdown
  it: https://mimirwiki.com/it/wiki/markdown
  hi: https://mimirwiki.com/hi/wiki/markdown
  ar: https://mimirwiki.com/ar/wiki/markdown
---

# Markdown

> Markdown ist eine leichtgewichtige Auszeichnungssprache, die John Gruber 2004 mit Beiträgen von Aaron Swartz entwickelte. Sie ermöglicht es, lesbaren Klartext zu schreiben und in HTML umzuwandeln. Zu ihren Varianten zählen CommonMark und GitHub Flavored Markdown. Die IETF registrierte den Medientyp text/markdown im März 2016 in RFC 7763. Vorschläge wie llms.txt nutzen Markdown für KI-Agenten.

Markdown ist eine leichtgewichtige Auszeichnungssprache und bezeichnet eine Familie von Syntaxvarianten, mit denen sich lesbarer Klartext formatieren und in formale Auszeichnungssprachen wie HTML umwandeln lässt. John Gruber entwickelte Markdown 2004 mit wesentlichen Beiträgen von Aaron Swartz. Er veröffentlichte eine Syntaxbeschreibung und das Perl-Konvertierungsprogramm Markdown.pl unter einer BSD-ähnlichen Open-Source-Lizenz. Da die ursprüngliche Beschreibung syntaktische Mehrdeutigkeiten offenließ und sich die Implementierungen unterschiedlich entwickelten, wurde 2014 die CommonMark-Spezifikation mit dem Ziel eingeführt, eindeutige Regeln für die Syntaxanalyse festzulegen. Im März 2016 registrierte die Internet Engineering Task Force (IETF) den Medientyp text/markdown in RFC 7763 und veröffentlichte ergänzende Hinweise in RFC 7764. Dialekte wie GitHub Flavored Markdown (GFM) erweitern CommonMark unter anderem um Tabellen und Aufgabenlisten. Webkonventionen wie llms.txt nutzen Markdown, um großen Sprachmodellen und KI-Agenten strukturierte Dokumentation bereitzustellen.

**Auch bekannt als:** text/markdown, CommonMark, GFM, GitHub Flavored Markdown

## Wichtige Fakten

- **Entwickler:** John Gruber (mit Beiträgen von Aaron Swartz) [2]
- **Erstveröffentlichung:** 2004 (Markdown 1.0.1 erschien am 17. Dezember 2004) [3]
- **MIME-Medientyp:** text/markdown (RFC 7763, März 2016) [1]
- **Formale Kernspezifikation:** CommonMark (2014 eingeführt) [5]
- **Bedeutender erweiterter Dialekt:** GitHub Flavored Markdown (GFM), Version 0.29-gfm (6. April 2019) (Stand 2026-11-23) [6]

## Grunddaten

- **Typ:** Leichtgewichtige Auszeichnungssprache und Formatierungssyntax für Klartext [1]
- **Entwickler:** John Gruber (mit wesentlichen Beiträgen von Aaron Swartz) [2]
- **Erstveröffentlichung:** 2004 [2]
- **Ursprüngliches Konvertierungsprogramm:** Markdown.pl 1.0.1 (Perl, 18 KB, 17. Dezember 2004, BSD-ähnliche Open-Source-Lizenz) [3]
- **MIME-Medientyp:** text/markdown (Pflichtparameter: charset, optionaler Parameter: variant) [1]
- **IETF-Dokumente:** RFC 7763 und RFC 7764 (Kategorie Informational, März 2016, Autor S. Leonard) [2]
- **Kernspezifikation:** CommonMark (2014 eingeführt, verfasst von John MacFarlane) [7]
- **Referenzimplementierungen:** cmark (C) und commonmark.js (JavaScript), jeweils unter BSD-Lizenz [7]
- **Projektverantwortliche für CommonMark:** John MacFarlane, Martin Woodward, Jeff Atwood (Stand 2026-11-23) [5]
- **GFM-Spezifikation:** Version 0.29-gfm (6. April 2019), echte Obermenge von CommonMark (Stand 2026-11-23) [6]
- **Webkonvention für KI:** Verwendung im Vorschlag llms.txt (/llms.txt und Seitenfassungen mit der Endung .md) [8]

## Entstehung und Gestaltungsprinzipien von Markdown

John Gruber entwickelte Markdown 2004 mit wesentlichen Beiträgen von Aaron Swartz.[2][5] Grubers Definition von Markdown umfasste zwei Bestandteile: eine Formatierungssyntax für Klartext und ein in Perl geschriebenes Programm (`Markdown.pl`), das entsprechend formatierten Klartext in strukturell gültiges HTML umwandelt.[3] Markdown 1.0.1 (18 KB) erschien am 17. Dezember 2004 als freie Software unter einer BSD-ähnlichen Open-Source-Lizenz und war zugleich die letzte Aktualisierung von `Markdown.pl`.[3][5]

`Markdown.pl` setzte Perl 5.6.0 oder neuer und das Standardmodul `Digest::MD5` voraus.[3] Standardmäßig erzeugte das Programm Tags für leere Elemente in XHTML-Schreibweise. Die Ausgabe als HTML 4 ließ sich über die Kommandozeilenoption `--html4tags` oder das Container-Tag `MTMarkdownOptions` in Movable Type einstellen.[3] Zu den von Gruber dokumentierten früh unterstützten Umgebungen gehörten Movable Type ab Version 2.6 (mit optionaler Einbindung von SmartyPants ab Version 1.5 für typografische Anführungszeichen, Striche und Auslassungspunkte), Blosxom ab Version 2.0, BBEdit ab Version 6.1 unter Mac OS X, BBEdit ab Version 5.1 mit MacPerl 5.6.1 unter Mac OS ab Version 8.6 sowie die Unix-Kommandozeile.[3] Gruber würdigte außerdem Aaron Swartz für Rückmeldungen zur Syntax, Tests und das Hilfsprogramm `html2text`. Er dankte Nathaniel Irons, Dan Benjamin, Daniel Bogan und Jason Perkins für ihre Rückmeldungen und verwies auf Michel Fortins PHP-Portierung von Markdown.[3]

Lesbarkeit ist das wichtigste Gestaltungsziel von Markdown. Ein formatiertes Dokument soll sich direkt als Klartext veröffentlichen lassen, ohne dass die Formatierungsanweisungen als solche ins Auge fallen.[3][4] Gruber nannte frühere Text-zu-HTML-Filter wie Setext, atx, Textile, reStructuredText, Grutatext und EtText als Einflüsse. Die wichtigste Inspirationsquelle waren E-Mails im Klartextformat.[4] Gruber beschrieb HTML als Publikationsformat und Markdown als Format zum Schreiben, dessen Syntax einen kleinen Teil der HTML-Tags abdeckt.[1][4] Laut RFC 7764 entwarf Gruber Markdown als informelles Format, nachdem die strikte Verarbeitung von XML und XHTML in syndizierten Feeds Schwierigkeiten bereitet hatte. Dabei verwies er auf ein Gedankenexperiment von Mark Pilgrim, in dem ungültiges XHTML in einem Blogbeitrag über Trackbacks Störungen auf anderen Websites verursachte.[2] Im Vergleich zwischen Postels Gesetz und der XML-1.0-Vorgabe für schwerwiegende Fehler folgt das ursprüngliche Markdown einem Ansatz, der keine ungültige Syntax kennt und ohne übergeordnetes Normungsgremium auskommt.[1][2]

## Markdown-Syntax und Inline-HTML

Markdown verwendet darstellbare Satz- und Sonderzeichen, deren Form an ihre jeweilige Funktion in der Dokumentstruktur erinnert. Die ursprüngliche Syntax beschränkt sich auf darstellbare US-ASCII-Zeichen.[1][4] Die Syntax unterscheidet Blockelemente (Absätze, Überschriften, Blockzitate, Listen, Codeblöcke sowie horizontale Linien bzw. thematische Trennlinien) und Inline-Elemente (Links, Hervorhebungen, starke Hervorhebungen, Inline-Code, Bilder, automatische Links und Maskierungen durch einen umgekehrten Schrägstrich).[4][6]

| Element | Ursprüngliche Markdown-Syntax | Ergänzungen oder Präzisierungen in CommonMark |
| --- | --- | --- |
| Absätze | Eine oder mehrere aufeinanderfolgende Zeilen, durch Leerzeilen von anderen Absätzen getrennt. Feste Zeilenumbrüche im Quelltext sind möglich | Dieselbe Regel. Leerzeilen enthalten höchstens Leerzeichen oder Tabulatoren |
| Erzwungene Zeilenumbrüche | Zwei oder mehr Leerzeichen unmittelbar vor einem Zeilenumbruch | Erlaubt zusätzlich einen umgekehrten Schrägstrich am Zeilenende |
| Überschriften | Setext-Stil (Unterstreichung mit `=` für H1 oder `-` für H2) und ATX-Stil (1 bis 6 Zeichen `#` am Zeilenanfang) | Einheitliche Regeln für Leerraum und den Vorrang von Blockelementen |
| Blockzitate | Vorangestelltes `>` wie in E-Mails. Unterstützt Fortsetzungszeilen ohne `>`, Verschachtelung und eingebettete Blöcke | Durch Leerzeilen getrennte `>`-Blöcke bleiben eigenständige Blockzitate |
| Ungeordnete Listen | `*`, `+` oder `-`, gefolgt von Leerraum | Ein Wechsel des Aufzählungszeichens beginnt eine neue Liste |
| Geordnete Listen | Zahlen, gefolgt von `.` (die Zahlen im Quelltext bleiben bei der HTML-Ausgabe unberücksichtigt) | Erlaubt `.` oder `)` als Trennzeichen, übernimmt die Startzahl und beginnt bei einem Wechsel des Trennzeichens eine neue Liste |
| Codeblöcke | Eingerückte Zeilen (vier Leerzeichen oder ein Tabulator) | Ergänzt abgegrenzte Codeblöcke mit Backticks oder Tilden als Begrenzungszeichen |

Für Auszeichnungen, die nicht zur Markdown-Syntax gehören, lässt sich Roh-HTML direkt in das Dokument schreiben, ohne zu anderen Begrenzungszeichen wechseln zu müssen.[4] Im ursprünglichen Markdown müssen HTML-Blockelemente wie `div`, `table`, `pre` und `p` durch Leerzeilen vom umgebenden Text getrennt sein und ohne Einrückung beginnen. Markdown-Syntax innerhalb dieser Elemente wird nicht verarbeitet.[4] HTML-Inline-Elemente wie `span`, `cite` und `del` können innerhalb von Absätzen, Listeneinträgen oder Überschriften vorkommen. Markdown-Syntax innerhalb dieser Inline-Elemente wird verarbeitet.[4]

Markdown maskiert außerdem Kleiner-als-Zeichen und kaufmännische Und-Zeichen automatisch.[4] Ist ein kaufmännisches Und Teil einer vorhandenen HTML-Entität wie `&copy;` oder begrenzen spitze Klammern ein HTML-Tag, bleiben die Zeichen erhalten. In allen anderen Fällen werden wörtlich gemeinte Kleiner-als-Zeichen und kaufmännische Und-Zeichen in HTML-Entitäten umgewandelt.[4] In Inline-Code und Codeblöcken maskiert Markdown spitze Klammern und kaufmännische Und-Zeichen stets automatisch.[4]

## Registrierung des Markdown-Medientyps (RFC 7763 und RFC 7764)

Markdown-Inhalte erhielten mit der Veröffentlichung von RFC 7763 durch die Internet Engineering Task Force (IETF) im März 2016 den offiziellen MIME-Medientyp `text/markdown`.[1] S. Leonard von Penango, Inc. verfasste RFC 7763 in der Kategorie Informational. In Anlehnung an `text/troff` (RFC 4263) definiert der RFC `text/markdown` zur Kennzeichnung von Markdown-Dokumenten in Bearbeitung auf Systemen, die MIME unterstützen.[1] RFC 7763 beschreibt Editoren mit geteilter Ansicht und Live-Vorschau als zentralen Anwendungsfall und nennt die Interoperabilität zwischen Desktop-Editoren (MarkdownPad, MultiMarkdown Composer), Browser-Werkzeugen (Dillinger, Markable), integrierten Web-Widgets (Discourse, GitHub) und universellen Texteditoren (emacs, vi, Notepad).[1]

RFC 7763 definiert für den Medientyp `text/markdown` einen Pflichtparameter und einen optionalen Parameter.[1] Der Parameter `charset` ist nach Abschnitt 4.2.1 von RFC 6838 vorgeschrieben und hat keinen Standardwert, da die ursprünglichen Markdown-Regeln auf Zeichenebene arbeiten und keine bestimmte Zeichenkodierung voraussetzen.[1] Der optionale Parameter `variant` enthält eine Kennung aus US-ASCII-Zeichen, bei der Groß- und Kleinschreibung keine Rolle spielen. Sie dient als Hinweis auf den vorgesehenen Markdown-Dialekt. Empfänger können die angegebene Variante anwenden oder den Hinweis ignorieren. Die Namen der Varianten lassen sich im IANA-Register für Markdown-Varianten eintragen, das Abschnitt 6.1 von RFC 7763 einrichtet.[1]

Das ergänzende Dokument RFC 7764, das S. Leonard im März 2016 zusammen mit RFC 7763 in der Kategorie Informational veröffentlichte, beschreibt die Gestaltungsprinzipien von Markdown, Strategien zur lokalen Speicherung und Vorlagen zur Registrierung von Varianten.[2] RFC 7764 nennt sechs Strategien zur lokalen Aufbewahrung von Metadaten zu Medientyp und Parametern: Zuordnung zu Dateinamen und Dateiattributen, Speicherung von Headern in Begleitdateien, Ergänzung der Inhalte um MIME-Header, Erstellung lokaler Stapelverarbeitungsskripte, Vorverarbeitung von Markdown und Ableitung aus dem Kontext. Hinzu kommen Vorgehensweisen für Subversion und Git.[2] Das Dokument enthält auch Registrierungsvorlagen für acht verbreitete Markdown-Syntaxvarianten: MultiMarkdown, GitHub-Flavored Markdown, Pandoc, Fountain (Fountain.io), CommonMark, `kramdown-rfc2629` (Markdown für RFCs), `rfc7328` (Pandoc2rfc) und PHP Markdown Extra.[2]

RFC 7763 weist darauf hin, dass Markdown bei reiner Klartextanzeige nur ein begrenztes Sicherheitsrisiko darstellt, wenn Texteditoren Steuerzeichen korrekt verarbeiten. Dazu zählen auch Unicode-Zeichen, die die Textrichtung ändern.[1] Bei der Umwandlung von Markdown in Zielformate wie HTML kommen deren Sicherheitsrisiken hinzu, darunter Skriptausführung, Weiterleitungen, das Laden externer Inhalte und die Übertragung personenbezogener Daten. Markdown kann zudem eingebettete Abschnitte mit unverarbeiteter formaler Auszeichnung enthalten, die geprüft und bereinigt werden müssen.[1]

## CommonMark-Spezifikation für Markdown

CommonMark ist eine formale und eindeutige Spezifikation der Markdown-Syntax. Das Projekt begann 2014, um Unterschiede bei der Syntaxanalyse zwischen Markdown-Implementierungen zu beheben.[5] Grubers ursprüngliche Syntaxbeschreibung ließ Grenzfälle offen. Dazu gehörten die Einrückung von Unterlisten, Leerzeilen vor Blockzitaten, Überschriften oder eingerückten Codeblöcken, die Regeln für kompakte und lockere Listen, gemischte Listenzeichen sowie der Vorrang von Block- und Inline-Elementen.[5][6] Frühe Implementierungen orientierten sich an `Markdown.pl`, das Fehler enthielt und seit dem 17. Dezember 2004 nicht mehr aktualisiert worden war.[5] Im folgenden Jahrzehnt entwickelten sich Dutzende Implementierungen in verschiedenen Programmiersprachen auseinander. Dadurch wurden identische Dokumente in Systemen wie GitHub-Wikis und Pandoc unterschiedlich dargestellt, ohne dass Syntaxfehler auftraten.[5][6] Das frühere Testverfahren mit MDTest war inzwischen überholt. BabelMark 2 und Babelmark 3 verglichen die Ausgaben von mehr als 20 Implementierungen.[5][7]

John MacFarlane (Pandoc), David Greenspan (Meteor), Vicent Marti (GitHub), Neil Williams (Reddit), Benjamin Dumke-von der Ehe (Stack Overflow / Stack Exchange) und Jeff Atwood (Discourse) starteten 2014 das CommonMark-Projekt.[5][7] John MacFarlane verfasste die Spezifikation auf Grundlage seiner Erfahrungen mit der Pflege von `pandoc`, `peg-markdown` und `lunamark`. Kārlis Gaņģis steuerte Beiträge zu Hervorhebungen, Links und Bildern bei.[7] Mit Stand vom 23. November 2026 führt `commonmark.org` John MacFarlane, Martin Woodward (GitHub) und Jeff Atwood als Projektverantwortliche auf.[5]

CommonMark ist in `spec.txt` als deklarative Beschreibung der Strukturelemente aus Sicht der Schreibenden formuliert.[7] Jede Folge von Unicode-Codepunkten bildet ein gültiges CommonMark-Dokument. Aus Sicherheitsgründen wird `U+0000` durch das Unicode-Ersatzzeichen `U+FFFD` ersetzt.[6] Wo Leerraum die Blockstruktur bestimmt, liegen die Tabstopps im Abstand von vier Zeichen. Innerhalb des Textes bleiben Tabulatorzeichen unverändert.[6] CommonMark definiert eine zweiphasige Syntaxanalyse. In der ersten Phase wird die Blockstruktur bestimmt. Dazu gehören Blattblöcke wie Überschriften, Absätze, thematische Trennlinien, Codeblöcke, HTML-Blöcke und Linkreferenzdefinitionen sowie Containerblöcke wie Blockzitate und Listen. In der zweiten Phase wird die Inline-Struktur bestimmt. Kennzeichen der Blockstruktur haben stets Vorrang vor Kennzeichen der Inline-Struktur.[6]

Zu den dokumentierten Abweichungen vom ursprünglichen Markdown zählt, dass CommonMark alle ASCII-Satzzeichen mit einem umgekehrten Schrägstrich maskieren kann und einen solchen Schrägstrich am Zeilenende als erzwungenen Zeilenumbruch zulässt. CommonMark erlaubt einfache Anführungszeichen für Linktitel sowohl in Inline- als auch in Referenzlinks, und seine Regeln für HTML-Blöcke vermeiden aufwendiges Zurückverfolgen bei der Syntaxanalyse. Durch Leerzeilen getrennte `>`-Blöcke bleiben eigenständige Blockzitate. Ein Wechsel des Aufzählungszeichens oder des Trennzeichens einer geordneten Liste beginnt eine neue Liste. Die Startzahl geordneter Listen bleibt erhalten, und Codeblöcke lassen sich mit Backticks oder Tilden begrenzen.[7] Das Repository der Spezifikation (`github.com/commonmark/commonmark-spec`) enthält mehr als 500 Konformitätstests mit jeweils gegenübergestelltem Markdown und HTML. Die Tests lassen sich über `test/spec_tests.py` ausführen und werden über das npm-Paket `commonmark-spec` als JSON bereitgestellt. Hinzu kommen Referenzimplementierungen unter BSD-Lizenz in C (`cmark`) und JavaScript (`commonmark.js`).[7] Mit Stand vom 23. November 2026 nennt `commonmark.org` unter anderem Discourse, GitHub, GitLab, Reddit, Qt, Stack Overflow / Stack Exchange und Swift als Websites und Projekte, die CommonMark übernommen haben.[5]

## GitHub Flavored Markdown (GFM)

GitHub Flavored Markdown (GFM) ist der Markdown-Dialekt, den GitHub.com und GitHub Enterprise für von Nutzern erstellte Inhalte unterstützen.[6] Mit Stand vom 23. November 2026 ist die formale GFM-Spezifikation die Version 0.29-gfm vom 6. April 2019. Sie basiert auf John MacFarlanes CommonMark-Spezifikation.[6] GFM ist als echte Obermenge von CommonMark definiert. Es behält dessen zweiphasige Syntaxanalyse für Block- und Inline-Strukturen bei und legt Erweiterungen für von Nutzern erstellte Inhalte auf GitHub fest.[6]

Die GFM-Spezifikation definiert fünf Erweiterungen gegenüber CommonMark:[6]

- Tabellen (Abschnitt 4.10) ergänzen eine Syntax für strukturierte Tabellen als Blattblöcke
- Aufgabenlisteneinträge (Abschnitt 5.3) erweitern Listeneinträge als Containerblöcke um Kontrollkästchen
- Durchstreichen (Abschnitt 6.5) ergänzt ein Inline-Format für als gelöscht gekennzeichneten Text
- Die Autolink-Erweiterung (Abschnitt 6.9) erkennt mehr automatische Links als CommonMark
- Die Regeln für unzulässiges Roh-HTML (Abschnitt 6.11) filtern bestimmte HTML-Tags bei der Ausgabe

Nach der Umwandlung von GFM in HTML führen GitHub.com und GitHub Enterprise weitere Verarbeitungsschritte durch und bereinigen die Ausgabe, um die Sicherheit und eine einheitliche Darstellung auf der Plattform zu gewährleisten.[6] GitHub-Flavored Markdown zählt außerdem zu den acht Varianten, für die RFC 7764 Registrierungsvorlagen enthält.[2]

## Markdown im Publikationswesen und in llms.txt

Markdown kommt auf großen Webplattformen wie Reddit, Stack Overflow, GitHub, GitLab und Discourse zum Einsatz. Außerhalb des Webs wird es unter anderem für Bücher, Artikel, Folienpräsentationen, Briefe, Vorlesungsnotizen, wissenschaftliche Texte, Drehbücher (über Fountain), mathematische Formeln sowie Internet-Drafts und RFCs der IETF (`kramdown-rfc2629` und `rfc7328`) verwendet.[1][2][5][6]

In der Webdokumentation für KI dient Markdown als Grundlage für den Vorschlag [llms.txt](https://mimirwiki.com/de/wiki/llms-txt), den Jeremy Howard am 3. September 2024 veröffentlichte und am 10. August 2026 auf Version 2 aktualisierte.[8] Da gewöhnliche HTML-Seiten ihre wesentlichen Inhalte mit Navigation, Werbung und JavaScript umgeben, schlägt `llms.txt` vor, eine Markdown-Übersicht unter `/llms.txt` oder einem Unterpfad wie `/docs/llms.txt` bereitzustellen. Sie soll großen Sprachmodellen (Large Language Models, LLMs) und KI-Agenten knappe Hintergrundinformationen und ausgewählte Links liefern.[8] Eine `llms.txt`-Datei hält eine feste Reihenfolge von Markdown-Abschnitten ein: eine optionale Byte-Reihenfolge-Markierung, einen obligatorischen Website- oder Projekttitel als H1, eine optionale Zusammenfassung als Blockzitat, optionale Haupttextabschnitte sowie H2-Abschnitte mit Listen von Markdown-Links. So lässt sich die Datei sowohl von Sprachmodellen als auch mit herkömmlichen Parsern oder regulären Ausdrücken verarbeiten.[8]

Der Vorschlag `llms.txt` empfiehlt außerdem, bereinigte Markdown-Fassungen einzelner Seiten unter derselben URL mit angehängtem `.md` (`page.html.md`) oder mit ersetzter Dateiendung (`page.md`) bereitzustellen. Für Verzeichnis-URLs empfiehlt er `index.html.md` oder `index.md`.[8] Damit diese Dateien automatisch gefunden werden können, empfiehlt `llms.txt` v2 HTML-`link`-Elemente oder HTTP-Antwortheader vom Typ `Link`. Für die Markdown-Fassungen der Seiten sollen `rel="alternate"` und `type="text/markdown"` (der Medientyp aus RFC 7763) verwendet werden, für die zugehörige `llms.txt`-Datei `rel="describedby"`.[1][8] Laut dem Text von `llms.txt` v2 vom August 2026 veröffentlichen Tausende Websites `llms.txt`-Dateien. Dokumentationsplattformen wie Mintlify und GitBook erzeugen sie automatisch. Projekte, die ihre Softwaredokumentation mit `nbdev` erstellen, erzeugen standardmäßig `.md`-Fassungen ihrer Seiten, darunter die Dokumentationen von Answer.AI, fast.ai und FastHTML. Das in Chrome verfügbare Lighthouse berücksichtigt `llms.txt` bei Prüfungen zur Webnavigation durch KI-Agenten. KI-Anbieter wie [OpenAI](https://mimirwiki.com/de/wiki/openai), [Anthropic](https://mimirwiki.com/de/wiki/anthropic) und [Google Gemini](https://mimirwiki.com/de/wiki/google-gemini) veröffentlichen für ihre Entwicklerdokumentationen `llms.txt`-Dateien neben bestehenden Webkonventionen wie [robots.txt](https://mimirwiki.com/de/wiki/robots-txt) und [Sitemaps](https://mimirwiki.com/de/wiki/sitemaps).[8]

## Häufig gestellte Fragen

### Was ist Markdown?

Markdown ist eine leichtgewichtige Auszeichnungssprache und Formatierungssyntax für Klartext. Damit formatierte Dokumente bleiben als Klartext lesbar und lassen sich in formale Auszeichnungssprachen wie HTML umwandeln. Die Syntax nutzt Satz- und Sonderzeichen, die vor allem an Klartext-E-Mails angelehnt sind. Im Fließtext lässt sich auch direkt HTML verwenden. [1][3][4]

### Wer entwickelte Markdown und wann wurde es veröffentlicht?

John Gruber entwickelte Markdown 2004 mit wesentlichen Beiträgen von Aaron Swartz. Am 17. Dezember 2004 veröffentlichte Gruber Markdown 1.0.1, die letzte Aktualisierung des ursprünglichen Perl-Konvertierungsprogramms Markdown.pl, unter einer BSD-ähnlichen Open-Source-Lizenz. [2][3][5]

### Wie lautet der offizielle MIME-Medientyp für Markdown?

Der offizielle MIME-Medientyp für Markdown ist text/markdown. Die IETF registrierte ihn im März 2016 mit RFC 7763 der Kategorie Informational. Der Pflichtparameter charset hat keinen Standardwert. Der optionale Parameter variant enthält eine US-ASCII-Kennung, bei der Groß- und Kleinschreibung keine Rolle spielen. RFC 7764 enthält ergänzende Hinweise. [1][2]

### Wie verhält sich CommonMark zum ursprünglichen Markdown?

CommonMark ist eine eindeutige Spezifikation der Markdown-Syntax, deren Entwicklung 2014 begann. Sie behebt Mehrdeutigkeiten bei der Syntaxanalyse und Unterschiede zwischen Implementierungen, die nach John Grubers ursprünglicher Beschreibung und Markdown.pl entstanden waren. Sie behält die Kernelemente von Markdown bei und ergänzt abgegrenzte Codeblöcke, erzwungene Zeilenumbrüche durch einen umgekehrten Schrägstrich am Zeilenende sowie mehr als 500 Beispiele für Konformitätstests. [5][7]

### Um welche Funktionen erweitert GitHub Flavored Markdown CommonMark?

GitHub Flavored Markdown (GFM) ist in Version 0.29-gfm vom 6. April 2019 als echte Obermenge von CommonMark spezifiziert. Es ergänzt Tabellen, Aufgabenlisteneinträge, durchgestrichenen Text, erweiterte automatische Links und Regeln für unzulässiges Roh-HTML. GitHub.com und GitHub Enterprise verarbeiten und bereinigen die Ausgabe nach der Umwandlung von GFM in HTML zusätzlich. [6]

### Wie nutzt der Vorschlag llms.txt Markdown für KI-Agenten?

Der Vorschlag llms.txt sieht eine Markdown-Datei unter /llms.txt oder einem Unterpfad wie /docs/llms.txt vor. Durch die feste Reihenfolge der Abschnitte können Sprachmodelle und KI-Agenten eine Übersicht über die Website lesen und Links zu ausführlicher Dokumentation folgen. Der Vorschlag sieht auch bereinigte Markdown-Fassungen einzelner Seiten unter .md-URLs vor, die sich über Links mit rel="alternate" und type="text/markdown" finden lassen. [8]

## Zitierfähige Sätze

- John Gruber entwickelte Markdown 2004 mit wesentlichen Beiträgen von Aaron Swartz. [2][5]
- John Gruber veröffentlichte Markdown 1.0.1 am 17. Dezember 2004 als 18 KB großes Perl-Skript unter einer BSD-ähnlichen Open-Source-Lizenz. [3]
- Das ursprüngliche Markdown erlaubt Roh-HTML im Fließtext, maskiert wörtlich gemeinte Kleiner-als-Zeichen und kaufmännische Und-Zeichen automatisch und lässt vorhandene HTML-Entitäten unverändert. Klartext-E-Mails waren die wichtigste Inspirationsquelle für die Syntax. [4]
- RFC 7763, den die Internet Engineering Task Force im März 2016 veröffentlichte, registriert den Medientyp text/markdown mit dem Pflichtparameter charset und dem optionalen Parameter variant. [1]
- RFC 7764 erschien im März 2016 als informatives Begleitdokument zu RFC 7763. Es enthält Registrierungsvorlagen für acht Markdown-Varianten, darunter MultiMarkdown, GitHub-Flavored Markdown, Pandoc und CommonMark. [2]
- Die Arbeit an der CommonMark-Spezifikation begann 2014. Das Projekt stellt mehr als 500 integrierte Beispiele für Konformitätstests sowie Referenzimplementierungen unter BSD-Lizenz in C (cmark) und JavaScript (commonmark.js) bereit. [5][7]
- GitHub Flavored Markdown (GFM) in Version 0.29-gfm vom 6. April 2019 ist eine echte Obermenge von CommonMark und definiert fünf Erweiterungen: Tabellen, Aufgabenlisteneinträge, durchgestrichenen Text, erweiterte automatische Links und Regeln für unzulässiges Roh-HTML. [6]
- Jeremy Howard veröffentlichte den Vorschlag llms.txt am 3. September 2024 und aktualisierte ihn am 10. August 2026 auf Version 2. Der Vorschlag sieht für Sprachmodelle und KI-Agenten Markdown-Dateien unter /llms.txt sowie .md-Fassungen einzelner Seiten vor, die anhand von Link-Beziehungen mit type="text/markdown" gefunden werden können. [8]

## Zeitleiste

- 2004: John Gruber entwickelt Markdown mit wesentlichen Beiträgen von Aaron Swartz und veröffentlicht eine Formatierungssyntax für Klartext sowie das Perl-Konvertierungsprogramm Markdown.pl. [2][3][5]
- 2004-12-17: John Gruber veröffentlicht Markdown 1.0.1, die letzte Aktualisierung des ursprünglichen Skripts Markdown.pl. [3][5]
- 2014: John MacFarlane, David Greenspan, Vicent Marti, Neil Williams, Benjamin Dumke-von der Ehe und Jeff Atwood beginnen mit der Arbeit an der CommonMark-Spezifikation. [5][7]
- 2016-03: Die IETF veröffentlicht RFC 7763 in der Kategorie Informational und registriert damit den Medientyp text/markdown. Ergänzende Hinweise erscheinen in RFC 7764. [1][2]
- 2019-04-06: GitHub veröffentlicht Version 0.29-gfm der auf CommonMark basierenden Spezifikation für GitHub Flavored Markdown. [6]
- 2024-09-03: Jeremy Howard veröffentlicht den Vorschlag llms.txt, der Markdown-Dateien zur Orientierung von Sprachmodellen und KI-Agenten auf Websites vorsieht. [8]
- 2026-08-10: Auf llmstxt.org wird Version 2 des Vorschlags llms.txt veröffentlicht. Sie beschreibt Übersichtsdateien in Markdown, .md-Fassungen von Webseiten und deren automatische Erkennung über Link-Beziehungen mit type="text/markdown". [8]

## Quellen

1. RFC 7763: The text/markdown Media Type. Internet Engineering Task Force (IETF). veröffentlicht 2016-03. https://www.rfc-editor.org/rfc/rfc7763.txt (geprüft 2026-11-23; tier 1: government or public registry)
2. RFC 7764: Guidance on Markdown: Design Philosophies, Stability Strategies, and Select Registrations. Internet Engineering Task Force (IETF). veröffentlicht 2016-03. https://www.rfc-editor.org/rfc/rfc7764.txt (geprüft 2026-11-23; tier 1: government or public registry)
3. Daring Fireball: Markdown. Daring Fireball. https://daringfireball.net/projects/markdown/ (geprüft 2026-11-23; tier 3: official site)
4. Daring Fireball: Markdown Syntax Documentation. Daring Fireball. https://daringfireball.net/projects/markdown/syntax (geprüft 2026-11-23; tier 3: official site)
5. CommonMark. CommonMark. https://commonmark.org/ (geprüft 2026-11-23; tier 3: official site)
6. GitHub Flavored Markdown Spec. GitHub. veröffentlicht 2019-04-06. https://github.github.com/gfm/ (geprüft 2026-11-23; tier 3: official site)
7. GitHub - commonmark/commonmark-spec: CommonMark spec, with reference implementations in C and JavaScript · GitHub. CommonMark (GitHub). https://github.com/commonmark/commonmark-spec (geprüft 2026-11-23; tier 3: official site)
8. The /llms.txt file, v2 – llms-txt. llmstxt.org. veröffentlicht 2024-09-03. https://llmstxt.org/ (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "Markdown." Version 192a7b0d, 2026-11-23. https://mimirwiki.com/de/wiki/markdown
