---
title: "hreflang"
subtitle: "HTML-Attribut und Linkparameter zur Angabe der Sprache und Zielregion verlinkter Webressourcen"
canonical_url: https://mimirwiki.com/de/wiki/hreflang
language: de
page_class: anchor
revision_sha256: 40da85a6e4c3adc7051ddc53339cdd65de1a5901bc255540dfbd29f6f2bef64a
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/de/wiki/hreflang.md
  txt: https://mimirwiki.com/de/wiki/hreflang.txt
  json: https://mimirwiki.com/de/wiki/hreflang.json
  jsonld: https://mimirwiki.com/de/wiki/hreflang.jsonld
translations:
  en: https://mimirwiki.com/wiki/hreflang
  ko: https://mimirwiki.com/ko/wiki/hreflang
  ja: https://mimirwiki.com/ja/wiki/hreflang
  zh: https://mimirwiki.com/zh/wiki/hreflang
  es: https://mimirwiki.com/es/wiki/hreflang
  fr: https://mimirwiki.com/fr/wiki/hreflang
  pt: https://mimirwiki.com/pt/wiki/hreflang
  ru: https://mimirwiki.com/ru/wiki/hreflang
  it: https://mimirwiki.com/it/wiki/hreflang
  hi: https://mimirwiki.com/hi/wiki/hreflang
  ar: https://mimirwiki.com/ar/wiki/hreflang
---

# hreflang

> hreflang ist ein HTML-Attribut und Linkparameter, der mit Sprachkennzeichnungen nach BCP 47 (RFC 5646) die Sprache und optional die Region einer verlinkten Ressource angibt. Websites hinterlegen hreflang-Annotationen in HTML-link-Elementen, HTTP-Link-Headern oder XML-Sitemaps, damit die Google-Suche Nutzern die passende lokalisierte Fassung einer Seite anzeigen kann.

hreflang ist ein HTML-Attribut und ein Parameter zur Annotation von Links, der die natürliche Sprache und optional die Zielregion einer verlinkten Webressource angibt. hreflang ist im WHATWG HTML Living Standard als reflektiertes Attribut definiert und verwendet Sprachkennzeichnungen nach BCP 47, die im IETF-RFC 5646 spezifiziert sind. Bei Ankerelementen löst es kein eingebautes Browserverhalten aus und dient externen Systemen, die Links auswerten, als Metadatum. Für die Google-Suche veröffentlichen Websites hreflang-Annotationen mit der Linkrelation alternate über HTML-link-Elemente, HTTP-Link-Header nach RFC 8288 oder XML-Sitemaps, um lokalisierte Fassungen einer Seite miteinander zu verknüpfen. Google verlangt wechselseitige Verweise zwischen den aufgeführten Varianten und unterstützt den Wert x-default für Ausweichseiten, wenn keine der angegebenen Sprachen oder Regionen zutrifft.

**Auch bekannt als:** hreflang-Attribut, hreflang-Tag, hreflang-Annotation, rel=alternate hreflang

## Wichtige Fakten

- **HTML-Spezifikation:** WHATWG HTML Living Standard (aktualisiert am 22. November 2026) (Stand 2026-11-23) [1]
- **Standard für Sprachkennzeichnungen:** IETF BCP 47 / RFC 5646 (September 2009) [2]
- **Register für Subtags:** IANA Language Subtag Registry (Dateidatum: 18. November 2026) (Stand 2026-11-23) [4]
- **Spezifikation für HTTP-Header:** IETF-RFC 8288 (Web Linking, Oktober 2017) [3]
- **Von Google unterstützte Methoden:** HTML-link-Elemente, HTTP-Link-Header und XML-Sitemaps (Stand 2026-11-23) [6]

## Grunddaten

- **Typ:** HTML-Attribut, das auf die natürliche Sprache der unter einer URL verlinkten Ressource hinweist [9]
- **HTML-Spezifikation:** WHATWG HTML Living Standard, Abschnitt 4.6 (aktualisiert am 22. November 2026) (Stand 2026-11-23) [1]
- **DOM-API:** HyperlinkElementUtils.hreflang (reflektiertes Attribut vom Typ DOMString) [1]
- **Syntax der Sprachkennzeichnungen:** IETF BCP 47 (RFC 5646, September 2009; ersetzt RFC 4646) [2]
- **Register für Subtags:** IANA Language Subtag Registry (Dateidatum: 18. November 2026) (Stand 2026-11-23) [4]
- **Spezifikation für HTTP-Header:** IETF-RFC 8288 (Web Linking, Oktober 2017; ersetzt RFC 5988) [3]
- **Browserverfügbarkeit des HTML-link-Elements:** Seit Juli 2015 browserübergreifend in breitem Umfang verfügbar [8]
- **Von Google unterstützte Methoden:** HTML-link-Elemente, HTTP-Link-Header und XML-Sitemaps (Stand 2026-11-23) [6]
- **Ausweichwert:** x-default (im April 2013 im Google Search Central Blog angekündigt) [10]
- **Bestätigungsregel:** Die Google-Suche verlangt Selbstverweise und wechselseitige Verweise (Stand 2026-11-23) [6]

## Was ist hreflang?

hreflang ist ein HTML-Attribut und ein Parameter zur Annotation von Links, der die natürliche Sprache und optional die Zielregion einer verlinkten Webressource angibt.[6][9] In HTML sind Links logische Verbindungen zwischen zwei Ressourcen, die durch die Elemente `a`, `area`, `form` und `link` hergestellt werden. Sie werden in Links zu externen Ressourcen, Hyperlinks und Links zu internen Ressourcen unterteilt.[1]

Abschnitt 4.6.3 des WHATWG HTML Living Standard (zuletzt aktualisiert am 22. November 2026) definiert `hreflang` im Schnittstellen-Mixin `HyperlinkElementUtils` als reflektiertes Attribut vom Typ `DOMString`.[1] MDN Web Docs dokumentiert sowohl das HTML-Element `link`, das Beziehungen zwischen dem aktuellen Dokument und einer externen Ressource angibt, als auch das HTML-Ankerelement `a`, das Hyperlinks erstellt. Laut MDN sind beide Elemente seit Juli 2015 browserübergreifend in breitem Umfang verfügbar.[8][9] Für das Element `a` weist MDN darauf hin, dass `hreflang` die natürliche Sprache der unter der URL verlinkten Ressource angibt, keine eingebaute Browserfunktion auslöst und dieselben Sprachkennzeichnungen wie das globale Attribut `lang` akzeptiert.[9]

Für die Google-Suche kombinieren Websites `hreflang` mit der Linkrelation `alternate`, um Sprach- oder Regionalfassungen einer Seite anzugeben. So können die Suchergebnisse Nutzer zur Fassung für ihre Sprache oder Region führen.[6]

## Sprachkennzeichnungen nach BCP 47 und RFC 5646 in hreflang

hreflang-Werte verwenden Sprachkennzeichnungen nach BCP 47, die der im September 2009 veröffentlichte IETF-RFC 5646 („Tags for Identifying Languages“) spezifiziert.[2][5][9] Der von A. Phillips und M. Davis redigierte RFC 5646 löste RFC 4646 ab, der zuvor RFC 3066 und RFC 1766 ersetzt hatte. Zusammen mit RFC 4647 bildet RFC 5646 den Standard BCP 47.[2][5]

Eine Sprachkennzeichnung nach BCP 47 besteht aus einem oder mehreren alphanumerischen Teilkennzeichen (Subtags), die durch Bindestriche (`-`, U+002D) getrennt sind. Die Reihenfolge lautet `language-extlang-script-region-variant-extension-privateuse`.[2][5] Die Subtag-Typen unterscheiden sich nach Länge, Position und enthaltenen Zeichen. Auswertende Systeme können sie daher ohne lokale Kopie des Registers erkennen. Eine Ausnahme bildet eine festgelegte Gruppe aus Kompatibilitätsgründen beibehaltener Sprachkennzeichnungen, die zur Zeit von RFC 3066 registriert wurden.[2]

| Subtag-Typ | Format | Zugrunde liegender Standard | Beispiele |
| --- | --- | --- | --- |
| Primärsprache | 2 bis 3 Buchstaben (oder registrierte Codes aus 5 bis 8 Buchstaben) | ISO 639 | `en`, `es`, `ast`, `mas` |
| Erweiterte Sprachangabe | 3 Buchstaben nach dem Subtag einer Makrosprache | ISO 639 | `zh-yue`, `ar-afb` |
| Schrift | 4 Buchstaben (mit RFC 4646 eingeführt) | ISO 15924 | `zh-Hans`, `az-Latn` |
| Region | 2 Buchstaben oder 3 Ziffern | ISO 3166-1 / UN M.49 | `fr-CA`, `en-GB`, `de-CH`, `es-419` |
| Variante | 5 bis 8 alphanumerische Zeichen oder 1 Ziffer gefolgt von 3 alphanumerischen Zeichen | IANA-Register | Registrierte Subtags für Dialekte oder Schreibweisen |
| Erweiterung und private Nutzung | Einzelnes alphanumerisches Kennzeichen (`x` ist für die private Nutzung reserviert) | RFC 5646 | Einzeichen-Kennzeichen für Erweiterungen und Sprachkennzeichnungen mit `x-` zur privaten Nutzung |

Alle gültigen Subtags werden in einer einzigen Klartextdatei gepflegt, der IANA Language Subtag Registry. Am 23. November 2026 hatte diese Datei das Datum 18. November 2026.[4][5] Das Register übernimmt pro Sprache einen Wert aus ISO 639 und wählt, sofern verfügbar, einen zweibuchstabigen, andernfalls einen dreibuchstabigen Code. Mit der Veröffentlichung von RFC 5646 kamen mehr als 7.000 dreibuchstabige Codes aus ISO 639-3 hinzu.[5] Die Registereinträge enthalten Felder wie `Type`, `Subtag`, `Description`, `Added`, `Suppress-Script`, `Scope`, `Deprecated` und `Preferred-Value`.[4][5] Der Eintrag `bh` (Bihari-Sprachen) ist beispielsweise seit dem 14. Juni 2026 als veraltet gekennzeichnet und enthält `Preferred-Value: bih`.[4]

Laut W3C spielt die Groß- und Kleinschreibung bei Sprachkennzeichnungen in HTML und XML keine Rolle. Sprach-Subtags kleinzuschreiben, Schrift-Subtags mit einem Großbuchstaben zu beginnen und alphabetische Regions-Subtags vollständig großzuschreiben, ist eine Konvention.[5] Das W3C empfiehlt, Sprachkennzeichnungen möglichst kurz zu halten, Regions- oder Schrift-Subtags ohne zusätzlichen Unterscheidungswert wegzulassen und Einträge unter `Suppress-Script` zu beachten, etwa `Latn` für `en`, `es` und `fr`.[4][5] Für ältere Kombinationen aus Sprach-Subtag und erweiterter Sprachangabe wie `zh-yue` oder `ar-afb` verweist das W3C auf gleichwertige eigenständige Primärsprach-Subtags (`yue` oder `afb`) und empfiehlt, diese nach Möglichkeit zu verwenden.[5]

## Methoden zur Implementierung von hreflang-Annotationen

Die Dokumentation von Google Search Central nennt mit Stand vom 23. November 2026 drei gleichwertige Methoden zur Bereitstellung von hreflang-Annotationen: HTML-Elemente vom Typ `link`, HTTP-Header vom Typ `Link` und [XML-Sitemaps](https://mimirwiki.com/de/wiki/sitemaps).[6] Google behandelt alle drei Methoden gleich. Mehrere Methoden für dieselben Seiten zu verwenden, erhöht den Pflegeaufwand und bringt keinen zusätzlichen Vorteil in der Google-Suche.[6]

| Methode | Platzierung und Syntax | Typischer Einsatz |
| --- | --- | --- |
| HTML-Elemente vom Typ `link` | `link`-Elemente in `head` mit `rel="alternate"`, `hreflang` und `href` | HTML-Seiten, bei denen Sitemap oder HTTP-Header nicht angepasst werden können |
| HTTP-Header vom Typ `Link` | Durch Kommas getrennte Einträge im `Link`-Header von GET-Antworten, jeweils mit der URL in spitzen Klammern sowie `rel="alternate"` und `hreflang` | Dateien außerhalb des HTML-Formats, etwa PDFs |
| XML-Sitemap | `xhtml:link`-Kindelemente unter jedem `loc`-Element bei deklariertem XML-Namensraum `xhtml` | Zentrale Verwaltung von URL-Gruppen mit mehreren Fassungen |

In HTML-Dokumenten müssen die `link`-Elemente innerhalb eines wohlgeformten `head`-Elements stehen. Für jede Variante ist ein `link`-Element erforderlich, auch für die jeweilige Seite selbst.[6][8] In XHTML 1.0 benötigen leere Elemente wie `link` einen abschließenden Schrägstrich.[8] Google schreibt vor, dass hreflang-Annotationen in eigenen `link`-Elementen stehen und nicht mit Attributen für andere alternative Darstellungen wie `media` im selben `link`-Element kombiniert werden.[6]

Für HTTP-Header definiert der IETF-RFC 8288 („Web Linking“, Oktober 2017, von M. Nottingham, ersetzt RFC 5988) ein allgemeines Modell für Weblinks mit Linkkontext, Linkrelationstyp, Linkziel und optionalen Zielattributen. Er legt die Serialisierung der Links im HTTP-Headerfeld `Link` fest und übernimmt die Syntax für `Language-Tag` aus RFC 5646.[3] Registrierte Linkrelationstypen einschließlich `alternate` werden im IANA-Register Link Relations geführt.[3] Für die Google-Suche führt der `Link`-Header der GET-Antwort einer Ressource alle lokalisierten Fassungen durch Kommas getrennt auf. Jede vollständige URL steht in spitzen Klammern, gefolgt von `rel="alternate"` und `hreflang`. Jede Fassung der Ressource liefert denselben Header zurück.[6]

In einer [XML-Sitemap](https://mimirwiki.com/de/wiki/sitemaps) hat jede lokalisierte Fassung ein eigenes `loc`-Element. Dessen `xhtml:link`-Kindelemente führen bei deklariertem Namensraum `xhtml` alle Sprach- und Regionalfassungen der Seite auf, einschließlich der jeweiligen Fassung selbst.[6] Hat eine Seite drei Fassungen, enthält die Sitemap drei `loc`-Einträge, die jeweils dieselben drei `xhtml:link`-Kindelemente enthalten.[6]

## Wechselseitige Verlinkung und URL-Regeln für hreflang

Für HTML-Elemente vom Typ `link`, HTTP-Header vom Typ `Link` und XML-Sitemaps wendet die Google-Suche dieselben Strukturregeln an. So bestätigt jede URL in einer Gruppe lokalisierter Fassungen die übrigen URLs.[6]

- **Selbstverweise und vollständige Gruppen.** Jede Sprach- oder Regionalfassung einer Seite muss sich selbst und alle anderen Varianten aufführen. Dadurch enthält jede Fassung der Gruppe dieselben Annotationen.[6]
- **Wechselseitige Bestätigung.** Verweisen zwei Seiten nicht gegenseitig aufeinander, ignoriert Google die Annotationen. Diese Regel verhindert, dass eine fremde Website sich beliebig als alternative Fassung einer Seite einer anderen Website ausgibt.[6]
- **Teilweise wechselseitige Verlinkung.** Wenn sich vollständige wechselseitige Verweise zwischen allen Sprachen nur schwer pflegen lassen, können auf manchen Seiten einzelne Sprachen weggelassen werden. Google verarbeitet weiterhin Paare mit wechselseitigen Verweisen und empfiehlt, neu hinzugefügte Sprachfassungen wechselseitig mit den Fassungen in der ursprünglichen oder vorherrschenden Sprache der Website zu verlinken.[6]
- **Vollständige URLs.** Jede alternative URL muss ihr Protokollschema (`http` oder `https`) enthalten, wie in `https://example.com/foo`. Protokollrelative URLs (`//example.com/foo`) und relative Pfade (`/foo`) sind ausgeschlossen.[6]
- **Domainübergreifende Verlinkung.** Alternative URLs können auf unterschiedlichen Domains liegen.[6]
- **Allgemeiner Eintrag für eine Sprache.** Wenn mehrere regionale URLs auf Nutzer derselben Sprache ausgerichtet sind, etwa `en-IE`, `en-CA` und `en-AU`, empfiehlt Google einen allgemeinen Spracheintrag (`en`) für Nutzer in Regionen ohne eigenen Eintrag. Dafür kann eine der regionalen URLs verwendet werden.[6]

Google leitet die Zielgruppe einer Seite nicht aus sprachspezifischen Subdomains wie `en`, `en-gb`, `en-us` oder `de` ab. Daher muss jede Zielsprache oder Zielregion ausdrücklich über hreflang-Annotationen zugeordnet werden.[6]

## Der hreflang-Wert x-default für Ausweichseiten

Der hreflang-Wert `x-default` kennzeichnet eine Ausweich-URL für Besucher, deren Sprache oder Region keiner der auf einer Seite ausdrücklich aufgeführten Varianten entspricht.[6] Der Google Search Central Blog kündigte `x-default` im April 2013 für internationale Einstiegsseiten an und führte später einen Blogbeitrag vom Mai 2023 mit dem Titel „How x-default can help you“ auf.[10]

Die Dokumentation von Google Search Central hebt `x-default` besonders für Seiten zur Sprach- oder Länderauswahl sowie für Startseiten hervor, die Besucher automatisch weiterleiten.[6] In Googles Beispiel bietet eine Website Seiten in britischem Englisch (`en-GB`), US-amerikanischem Englisch (`en-US`), allgemeinem Englisch (`en`) und Deutsch (`de`) an. Sie weist `hreflang="x-default"` der URL `https://www.example.com/` zu, einer neutralen Einstiegsseite mit Sprach- und Regionsauswahl.[6]

Der Wert `x-default` wird neben den regulären Sprachkennzeichnungen nach BCP 47 in HTML-Elementen vom Typ `link`, HTTP-Headern vom Typ `Link` und XML-Sitemaps unterstützt.[6]

## Wie die Google-Suche hreflang und mehrsprachige Websites verarbeitet

Die Google-Suche nutzt hreflang-Annotationen, um lokalisierte Fassungen gleichwertiger Inhalte zu erkennen und die Fassung anzuzeigen, die zur Sprache oder zu den Regionseinstellungen der suchenden Person passt.[6] Google unterscheidet zwischen mehrsprachigen Websites, die Inhalte in mehreren Sprachen anbieten, etwa auf Englisch und Französisch für ein kanadisches Unternehmen, und multiregionalen Websites, die sich gezielt an Nutzer in verschiedenen Ländern wie Kanada und den Vereinigten Staaten richten. Eine Website kann beides sein.[7]

Zur Erkennung der Sprache einer Seite verwendet die Google-Suche weder `hreflang` noch das HTML-Attribut `lang` oder die URL.[6][7] Google ermittelt die Seitensprache algorithmisch anhand der sichtbaren Inhalte und empfiehlt, pro Seite dieselbe Sprache für Inhalt und Navigation zu verwenden und auf nebeneinander angeordnete Übersetzungen zu verzichten.[6][7]

Google beschreibt drei typische Einsatzfälle für `hreflang`: Seiten, bei denen nur die Vorlage mit Navigation und Fußzeile übersetzt ist, während die von Nutzern erstellten Hauptinhalte in einer einzigen Sprache bleiben, Seiten mit kleineren regionalen Abweichungen innerhalb einer Sprache, etwa Englisch für die USA, das Vereinigte Königreich und Irland, und vollständig in mehrere Sprachen übersetzte Seiten.[6] Lokalisierte Fassungen einer Seite gelten nur dann als Duplikate, wenn der Hauptinhalt unübersetzt bleibt.[6]

Google empfiehlt, jeder Sprachfassung eine eigene URL zuzuweisen und die Fassungen über hreflang-Annotationen zu verknüpfen.[7] Wenn sich Inhalte abhängig von Cookies oder Browsereinstellungen dynamisch ändern, findet Googlebot möglicherweise nicht alle Varianten. Googlebot crawlt in der Regel von den Vereinigten Staaten aus und sendet HTTP-Anfragen ohne `Accept-Language`-Header.[7] Google rät zudem von automatischen Weiterleitungen anhand der vermuteten Nutzersprache ab und bevorzugt Hyperlinks, über die Nutzer die Fassung selbst auswählen können. Google unterstützt lokalisierte Wörter in URLs und internationalisierte Domainnamen (IDNs) bei Verwendung von UTF-8 und korrekter Maskierung von Zeichen in URLs.[7]

## Häufig gestellte Fragen

### Was ist hreflang?

hreflang ist ein HTML-Attribut und ein Parameter zur Annotation von Links, der mit Sprachkennzeichnungen nach BCP 47 die natürliche Sprache und optional die Zielregion einer verlinkten Webressource angibt. Für die Google-Suche kombinieren Websites hreflang mit der Linkrelation alternate, um lokalisierte Fassungen einer Seite miteinander zu verknüpfen. [2][6][9]

### Mit welchen Methoden lässt sich hreflang für die Google-Suche implementieren?

Mit Stand vom 23. November 2026 unterstützt die Google-Suche drei gleichwertige Methoden: HTML-link-Elemente innerhalb des head-Elements, HTTP-Link-Header in Antworten (etwa für Dateien außerhalb des HTML-Formats wie PDFs) und xhtml:link-Kindelemente in XML-Sitemaps. Die gleichzeitige Verwendung mehrerer Methoden bringt keinen zusätzlichen Vorteil in der Suche. [6]

### Warum müssen hreflang-Verweise wechselseitig sein?

Die Google-Suche verlangt, dass jede Seite in einer Gruppe lokalisierter Fassungen auf sich selbst und alle anderen Varianten verweist. Sie ignoriert Paare ohne wechselseitige Verweise. Diese Bestätigungsregel verhindert, dass eine andere Website sich beliebig als alternative Fassung einer Seite ausgibt, über die sie keine Kontrolle hat. [6]

### Was bedeutet hreflang="x-default"?

Der Wert x-default kennzeichnet eine Ausweichseite für Nutzer, deren Sprache oder Region keiner ausdrücklich aufgeführten hreflang-Kennzeichnung entspricht. Google kündigte x-default im April 2013 an und dokumentiert seine Verwendung für Seiten zur Sprach- oder Länderauswahl sowie für automatisch weiterleitende Startseiten. [6][10]

### Verwendet die Google-Suche hreflang, um die Sprache einer Seite zu erkennen?

Nein. Die Google-Suche verwendet zur Spracherkennung weder hreflang noch das HTML-Attribut lang oder URLs. Sie ermittelt die Seitensprache algorithmisch anhand der sichtbaren Inhalte und verwendet hreflang, um lokalisierte Fassungen derselben Inhalte zu erkennen. [6][7]

### Wie sind die Sprach- und Regionscodes für hreflang aufgebaut?

Die Sprachkennzeichnungen folgen IETF BCP 47 (RFC 5646) und bestehen aus durch Bindestriche getrennten Subtags aus der IANA Language Subtag Registry. Sie beginnen mit einem zwei- oder dreibuchstabigen Primärsprach-Subtag nach ISO 639. Darauf kann ein vierbuchstabiges Schrift-Subtag nach ISO 15924 oder ein Regions-Subtag aus zwei Buchstaben nach ISO 3166-1 oder drei Ziffern nach UN M.49 folgen. In HTML und XML spielt die Groß- und Kleinschreibung bei Sprachkennzeichnungen keine Rolle. [2][4][5]

## Zitierfähige Sätze

- Der WHATWG HTML Living Standard (zuletzt aktualisiert am 22. November 2026) definiert hreflang im Schnittstellen-Mixin HyperlinkElementUtils als reflektiertes Attribut vom Typ DOMString. [1]
- Laut MDN Web Docs gibt das Attribut hreflang am HTML-Element a einen Hinweis auf die natürliche Sprache der unter der URL verlinkten Ressource, hat keine eingebaute Funktion und akzeptiert dieselben Werte wie das globale Attribut lang. [9]
- Der im September 2009 als Teil von BCP 47 veröffentlichte IETF-RFC 5646 spezifiziert die Syntax von Sprachkennzeichnungen mit durch Bindestriche getrennten Subtags und ersetzt RFC 4646. [2]
- Gültige Sprach-, Schrift- und Regions-Subtags werden in der IANA Language Subtag Registry gepflegt. Am 23. November 2026 hatte die Registerdatei das Datum 18. November 2026. [4][5]
- Der im Oktober 2017 veröffentlichte IETF-RFC 8288 spezifiziert das HTTP-Headerfeld Link und verweist auf die Syntax für Language-Tag aus RFC 5646. [3]
- Mit Stand vom 23. November 2026 nennt die Dokumentation von Google Search Central HTML-link-Elemente, HTTP-Link-Header und XML-Sitemaps als drei gleichwertige Methoden zur Angabe von hreflang-Annotationen. [6]
- Die Google-Suche ignoriert hreflang-Annotationen zwischen zwei Seiten, wenn diese nicht wechselseitig aufeinander verweisen oder eine der Seiten sich selbst oder eine alternative Fassung nicht aufführt. [6]
- Der Google Search Central Blog kündigte den hreflang-Wert x-default im April 2013 für internationale Einstiegsseiten an. [10]

## Zeitleiste

- 2009-09: Die IETF veröffentlicht RFC 5646 („Tags for Identifying Languages“) als Teil von BCP 47. Damit wird RFC 4646 abgelöst, und mehr als 7.000 dreibuchstabige Sprachcodes nach ISO 639-3 werden in die IANA Language Subtag Registry aufgenommen. [2][5]
- 2013-04: Der Google Search Central Blog kündigt den hreflang-Wert x-default für internationale Einstiegsseiten an. [10]
- 2015-07: Die HTML-Elemente link und a erreichen laut MDN Web Docs den Status „Baseline“ für breite Browserverfügbarkeit. [8][9]
- 2017-10: Die IETF veröffentlicht RFC 8288 („Web Linking“). Der RFC ersetzt RFC 5988 und legt die Serialisierung im HTTP-Link-Header unter Verwendung der Syntax für Sprachkennzeichnungen aus RFC 5646 fest. [3]

## Quellen

1. HTML Standard. WHATWG. veröffentlicht 2026-11-22. https://html.spec.whatwg.org/multipage/links.html (geprüft 2026-11-23; tier 1: government or public registry)
2. RFC 5646: Tags for Identifying Languages. Internet Engineering Task Force (IETF). veröffentlicht 2009-09. https://www.rfc-editor.org/rfc/rfc5646.txt (geprüft 2026-11-23; tier 1: government or public registry)
3. RFC 8288: Web Linking. Internet Engineering Task Force (IETF). veröffentlicht 2017-10. https://www.rfc-editor.org/rfc/rfc8288.txt (geprüft 2026-11-23; tier 1: government or public registry)
4. IANA Language Subtag Registry. Internet Assigned Numbers Authority (IANA). veröffentlicht 2026-11-18. https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry (geprüft 2026-11-23; tier 1: government or public registry)
5. Language tags in HTML and XML. World Wide Web Consortium (W3C). https://www.w3.org/International/articles/language-tags/ (geprüft 2026-11-23; tier 1: government or public registry)
6. Localized Versions of your Pages | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/specialty/international/localized-versions (geprüft 2026-11-23; tier 3: official site)
7. Managing Multi-Regional and Multilingual Sites | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites (geprüft 2026-11-23; tier 3: official site)
8. <link> HTML external resource link element - HTML | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/link (geprüft 2026-11-23; tier 3: official site)
9. <a> HTML anchor element - HTML | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a (geprüft 2026-11-23; tier 3: official site)
10. Introducing "x-default hreflang" for international landing pages | Google Search Central Blog | Google for Developers. Google Search Central Blog. veröffentlicht 2013-04. https://developers.google.com/search/blog/2013/04/x-default-hreflang-for-international-pages (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "hreflang." Version 40da85a6, 2026-11-23. https://mimirwiki.com/de/wiki/hreflang
