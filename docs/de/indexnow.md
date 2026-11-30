---
title: "IndexNow"
subtitle: "Offenes HTTP-Protokoll, mit dem Websites Suchmaschinen über neue, aktualisierte und gelöschte URLs informieren"
canonical_url: https://mimirwiki.com/de/wiki/indexnow
language: de
page_class: anchor
revision_sha256: 176a27db00062d0fe35b5758fe018dee09c41fda530f5581a1639aeb864e9246
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/de/wiki/indexnow.md
  txt: https://mimirwiki.com/de/wiki/indexnow.txt
  json: https://mimirwiki.com/de/wiki/indexnow.json
  jsonld: https://mimirwiki.com/de/wiki/indexnow.jsonld
translations:
  en: https://mimirwiki.com/wiki/indexnow
  ko: https://mimirwiki.com/ko/wiki/indexnow
  ja: https://mimirwiki.com/ja/wiki/indexnow
  zh: https://mimirwiki.com/zh/wiki/indexnow
  es: https://mimirwiki.com/es/wiki/indexnow
  fr: https://mimirwiki.com/fr/wiki/indexnow
  pt: https://mimirwiki.com/pt/wiki/indexnow
  ru: https://mimirwiki.com/ru/wiki/indexnow
  it: https://mimirwiki.com/it/wiki/indexnow
  hi: https://mimirwiki.com/hi/wiki/indexnow
  ar: https://mimirwiki.com/ar/wiki/indexnow
---

# IndexNow

> IndexNow ist ein offenes HTTP-Protokoll, das Microsoft Bing und Yandex im Oktober 2021 eingeführt haben, um Suchmaschinen über neue, aktualisierte oder gelöschte URLs zu informieren. Websites weisen ihre Inhaberschaft mit einer bereitgestellten Textdatei nach, die einen Schlüssel enthält. Mit Stand vom 23. November 2026 können sie eine URL per GET oder bis zu 10.000 URLs per POST übermitteln. Jeder teilnehmende Endpunkt gibt die eingereichten URLs an alle anderen weiter.

IndexNow ist ein offenes HTTP-Benachrichtigungsprotokoll, mit dem Websitebetreiber teilnehmende Suchmaschinen darüber informieren können, wenn URLs auf einem Host hinzugefügt, aktualisiert oder gelöscht werden. Microsoft Bing und Yandex kündigten das Protokoll am 18. Oktober 2021 an. Die Sponsoren Microsoft Corporation, Yandex N.V. und Seznam.cz, a.s. stellen die Spezifikation auf IndexNow.org unter der Lizenz Creative Commons Namensnennung - Weitergabe unter gleichen Bedingungen 4.0 bereit. Eine Website weist die Kontrolle über ihre Domain durch eine dort bereitgestellte UTF-8-Textdatei mit einem Schlüssel nach. Anschließend kann sie einzelne URLs per HTTP-GET oder Gruppen von bis zu 10.000 URLs als JSON per HTTP-POST an einen beliebigen teilnehmenden Endpunkt übermitteln. Dieser gibt die eingereichten URLs an alle anderen teilnehmenden Suchmaschinen weiter. Mit Stand vom 23. November 2026 führt das offizielle Verzeichnis unter indexnow.org/searchengines.json sieben teilnehmende Endpunkte auf: Bing, Yandex, Seznam, Naver, Yep, Internet Archive und Amazonbot.

**Auch bekannt als:** IndexNow-Protokoll, IndexNow-API, IndexNow.org

## Wichtige Fakten

- **Einführung:** 2021-10-18 [6]
- **Entwickler:** Microsoft Bing und Yandex [6]
- **Lizenz der Spezifikation:** Creative Commons Namensnennung - Weitergabe unter gleichen Bedingungen 4.0 (CC BY-SA 4.0) (Stand 2026-11-23) [5]
- **Höchstzahl pro Sammelanfrage:** Bis zu 10.000 URLs pro HTTP-POST-Anfrage (Stand 2026-11-23) [2]
- **Registrierte Endpunkte:** 7 in searchengines.json (Bing, Yandex, Seznam, Naver, Yep, Internet Archive, Amazonbot) (Stand 2026-11-23) [4]

## Grunddaten

- **Typ:** Offenes HTTP-Protokoll für URL-Benachrichtigungen [1]
- **Einführung:** 2021-10-18 [6]
- **Entwickler:** Microsoft Bing und Yandex [6]
- **Sponsoren der Spezifikation:** Microsoft Corporation, Yandex N.V., Seznam.cz, a.s. (Stand 2026-11-23) [5]
- **Lizenz:** Creative Commons Namensnennung - Weitergabe unter gleichen Bedingungen 4.0 (CC BY-SA 4.0) (Stand 2026-11-23) [5]
- **Übermittlungsmethoden:** HTTP-GET (1 URL) und HTTP-POST mit JSON (bis zu 10.000 URLs) (Stand 2026-11-23) [2]
- **Globaler Endpunkt:** https://api.indexnow.org/indexnow (Stand 2026-11-23) [3]
- **Nachweisverfahren:** Auf der Website bereitgestellte UTF-8-Textdatei mit einem 8 bis 128 Zeichen langen Schlüssel (Stand 2026-11-23) [2]
- **Standard für die URI-Kodierung:** RFC 3986 [2]
- **Registrierte Suchmaschinen:** 7 Einträge in searchengines.json (Bing, Yandex, Seznam, Naver, Yep, Internet Archive, Amazonbot) (Stand 2026-11-23) [4]
- **Kosten:** Kostenlos (Stand 2026-11-23) [8]

## Funktionsweise und Entstehung von IndexNow

IndexNow ist ein kostenloses, offenes HTTP-Protokoll, mit dem Websitebetreiber teilnehmende Suchmaschinen und Webcrawler benachrichtigen können, wenn URLs auf einer Website hinzugefügt, aktualisiert oder gelöscht werden.[1][8] Ohne Push-Benachrichtigungen sind Suchmaschinen auf regelmäßiges Crawling angewiesen, um Änderungen an Websites zu erkennen. Das kann Tage oder Wochen dauern, da Crawler nicht jede URL häufig erneut abrufen.[1][6] Eine Benachrichtigung bei einer Inhaltsänderung ermöglicht es Suchmaschinen, die betroffenen URLs beim Crawling zu priorisieren und die Suche nach Änderungen auf unveränderten Seiten einzuschränken. Das verringert die Serverlast.[1][6][8]

Microsoft Bing und Yandex kündigten IndexNow am 18. Oktober 2021 an.[6] Laut den am 23. November 2026 eingesehenen Nutzungsbedingungen von IndexNow.org sind Microsoft Corporation, Yandex N.V. und Seznam.cz, a.s. die Sponsoren der Website.[5] Die Sponsoren lizenzieren ihre Urheberrechte an der auf IndexNow.org veröffentlichten Protokollspezifikation unter Creative Commons Namensnennung - Weitergabe unter gleichen Bedingungen 4.0 (CC BY-SA 4.0). Weitere Rechte am geistigen Eigentum werden nicht eingeräumt. Für die Nutzungsbedingungen gilt das Recht des US-Bundesstaates Kalifornien.[1][5]

Eine zentrale Anforderung von IndexNow ist die Weitergabe zwischen Suchmaschinen. Suchmaschinen, die das Protokoll übernehmen, stimmen zu, dass jede an einen teilnehmenden Endpunkt übermittelte URL automatisch an alle anderen teilnehmenden Suchmaschinen weitergegeben wird.[2][3][6] Websitebetreiber senden daher jede URL-Benachrichtigung an einen einzigen teilnehmenden Endpunkt.[3]

## Übermittlungsmethoden und HTTP-Statuscodes bei IndexNow

IndexNow unterstützt zwei HTTP-Methoden, um Suchmaschinen über neue, aktualisierte oder gelöschte URLs zu informieren: HTTP-GET-Anfragen für einzelne URLs und HTTP-POST-Anfragen mit JSON für mehrere URLs.[2] Beide Arten von Anfragen lassen sich mit jedem HTTP-Client, einem Browser, einem Skript oder einem Kommandozeilenprogramm wie `curl` oder `wget` senden.[2][3]

Um eine einzelne URL per HTTP-GET zu übermitteln, sendet die Website eine Anfrage an `https://<searchengine>/indexnow?url={url-changed}&key={your-key}`. Liegt die Schlüsseldatei außerhalb des Stammverzeichnisses der Website, kann der optionale Parameter `keyLocation` angegeben werden.[2][3] Die übermittelten URLs müssen gemäß RFC 3986 kodiert werden. Beispielsweise wird `:` als `%3A`, `/` als `%2F`, `?` als `%3F`, `=` als `%3D` und `&` als `%26` kodiert.[2][3]

Um mehrere URLs in einer Anfrage zu übermitteln, sendet die Website eine `HTTP POST`-Anfrage an `/indexnow` mit dem Header `Content-Type: application/json; charset=utf-8` und einem JSON-Anfragekörper mit den Feldern `host`, `key`, `urlList` und optional `keyLocation`.[2][3] Mit Stand vom 23. November 2026 akzeptiert jede POST-Anfrage bis zu 10.000 URLs. Sie kann sowohl `http`- als auch `https`-URLs desselben Hosts enthalten.[2][3] Enthält eine Anfrage mehr als 10.000 URLs, kann sie fehlschlagen oder den HTTP-Statuscode 422 zurückgeben.[3] Websites können auch URLs mit Weiterleitungen (HTTP 301, HTTP 302 oder Meta-Refresh) und gelöschte URLs, die HTTP 404 oder HTTP 410 zurückgeben, einreichen, damit Suchmaschinen veraltete Einträge aktualisieren oder entfernen.[3]

Mit Stand vom 23. November 2026 dokumentiert IndexNow.org sechs HTTP-Statuscodes für Antworten auf Übermittlungsanfragen.[2][3][7]

| HTTP-Code | Status | Dokumentierte Bedeutung |
| --- | --- | --- |
| 200 | OK | Eine URL oder eine Gruppe von URLs wurde erfolgreich übermittelt. Der Code bestätigt lediglich den Empfang. |
| 202 | Accepted | Die URL wurde empfangen, der Inhaberschaftsnachweis anhand des Schlüssels steht noch aus. Dies ist bei einer ersten Anfrage üblich. |
| 400 | Bad Request | Ungültiges Anfrageformat |
| 403 | Forbidden | Der Schlüssel ist ungültig. Beispielsweise fehlt die Schlüsseldatei oder sie enthält den Schlüssel nicht. |
| 422 | Unprocessable Entity | Die URLs gehören nicht zum Host, der Schlüssel entspricht nicht den Schemavorgaben oder der Anfragekörper überschreitet die zulässigen Grenzen. |
| 429 | Too Many Requests | Die Anfragen wurden wegen zu hoher Frequenz oder als möglicher Spam eingestuft. |

## Vorgaben für den IndexNow-API-Schlüssel und Nachweis der Domaininhaberschaft

Websitebetreiber, die URLs manuell bei IndexNow einreichen, müssen die Inhaberschaft des Zielhosts nachweisen, indem sie dort eine UTF-8-kodierte Textdatei mit dem Schlüssel bereitstellen.[2][3] Mit Stand vom 23. November 2026 muss der Schlüssel 8 bis 128 Zeichen lang sein und darf nur ASCII-Kleinbuchstaben (`a-z`), ASCII-Großbuchstaben (`A-Z`), Ziffern (`0-9`) und Bindestriche (`-`) enthalten.[2][3] Die IndexNow-Dokumentation bezeichnet diese als Hexadezimalzeichen und lässt ausdrücklich `a-z`, `A-Z`, `0-9` und `-` zu.[2] Schlüssel lassen sich mit einem GUID- oder UUID-Generator, mit Kommandozeilenwerkzeugen oder mit Onlinegeneratoren wie dem in den Bing Webmaster Tools erstellen.[3][6][7]

IndexNow sieht zwei Möglichkeiten vor, die Schlüsseldatei für die Überprüfung bereitzustellen.[2]

- Option 1 (Stammverzeichnis): Im Stammverzeichnis des Hosts wird eine UTF-8-Datei namens `{your-key}.txt` bereitgestellt, zum Beispiel unter `https://www.example.com/{your-key}.txt`. Sie enthält ausschließlich die Zeichenfolge des Schlüssels.[2][3] Die Spezifikation empfiehlt diese Variante. Sie deckt sämtliche URLs des Hosts ab.[2][3]
- Option 2 (Unterverzeichnis): Eine oder mehrere UTF-8-Textdateien mit Schlüsseln werden in öffentlich und ohne Anmeldung zugänglichen Verzeichnissen desselben Hosts bereitgestellt. Bei jeder Übermittlung wird die URL der Schlüsseldatei als Abfrageparameter `keyLocation` (GET) oder als gleichnamiges JSON-Feld (POST) angegeben.[2][3] Bei dieser Variante bestimmt das Verzeichnis der Schlüsseldatei, welche URLs gültig sind. Eine Schlüsseldatei unter `http://example.com/catalog/key12457EDd.txt` deckt beispielsweise URLs ab, die mit `http://example.com/catalog/` beginnen. URLs unter `http://example.com/help/` oder `http://example.com/image/` sind für diesen Schlüssel ungültig.[2]

Wenn eine Website URLs einreicht, rufen teilnehmende Suchmaschinen die Schlüsseldatei ab, um die Inhaberschaft des Hosts zu prüfen. Sie erkennen den Schlüssel an, bis der Betreiber ihn ändert.[2] Um einen API-Schlüssel ohne Unterbrechung auszutauschen, ersetzt der Websitebetreiber die bestehende Schlüsseldatei durch eine neue Datei namens `{key}.txt` und verwendet den neuen Schlüssel für weitere Übermittlungen. Dadurch wird automatisch eine erneute Überprüfung ausgelöst.[3] Websites, deren Content-Management-System, Hostinganbieter oder CDN die IndexNow-Übermittlung direkt übernimmt, benötigen keine manuell erstellte Schlüsseldatei.[3]

## Teilnehmende Suchmaschinen und Endpunkte von IndexNow

IndexNow veröffentlicht unter `https://www.indexnow.org/searchengines.json` ein maschinenlesbares JSON-Verzeichnis der teilnehmenden Suchmaschinen und Crawler.[4] Mit Stand vom 23. November 2026 führt `searchengines.json` sieben Teilnehmer auf, denen jeweils ein `meta.json`-Endpunkt zugeordnet ist.[4] Zum selben Stichtag nennt die Startseite von IndexNow.org fünf Suchmaschinen, die das Protokoll unterstützen (Microsoft Bing, Naver, Seznam.cz, Yandex und Yep). Die IndexNow-FAQ führt Übermittlungsendpunkte für sechs namentlich genannte Dienste sowie den globalen Endpunkt `https://api.indexnow.org/indexnow` auf.[1][3]

| Verzeichnisschlüssel (`searchengines.json`) | Metadaten-URL (`searchengines.json`) | Übermittlungsendpunkt (`indexnow.org/faq`) |
| --- | --- | --- |
| `bing` | `https://www.bing.com/indexnow/meta.json` | `https://www.bing.com/indexnow` |
| `yandex` | `https://www.yandex.com/indexnow/meta.json` | `https://yandex.com/indexnow` |
| `seznam` | `https://search.seznam.cz/indexnow/meta.json` | `https://search.seznam.cz/indexnow` |
| `naver` | `https://searchadvisor.naver.com/indexnow/meta.json` | `https://searchadvisor.naver.com/indexnow` |
| `yep` | `https://indexnow.yep.com/indexnow/meta.json` | `https://indexnow.yep.com/indexnow` |
| `internetarchive` | `https://web-static.archive.org/indexnow/meta.json` | In der Endpunktliste der FAQ nicht aufgeführt |
| `amazonbot` | `https://indexnow.amazonbot.amazon/indexnow/meta.json` | `https://indexnow.amazonbot.amazon/indexnow` |

Am 19. Mai 2025 gaben Fabrice Canel und Krishna Madhavan, Principal Product Manager bei Microsoft AI Bing, im Bing Webmaster Blog bekannt, dass Amazon ab Mitte Juni 2025 mit der Einführung von IndexNow beginnen wollte, um Änderungen an Webinhalten zu erkennen und unnötiges Crawling zu reduzieren.[9] Mit Stand vom 23. November 2026 ist Amazons Endpunkt `amazonbot` sowohl in `searchengines.json` als auch in der IndexNow-FAQ aufgeführt.[3][4]

Nach den auf IndexNow.org veröffentlichten Anforderungen muss eine teilnehmende Suchmaschine eingereichte URLs automatisch an alle anderen teilnehmenden Suchmaschinen weitergeben, in mindestens einem Markt eine erkennbare Präsenz haben oder eng mit dem Suchmaschinenmarkt verbunden sein und einen wesentlichen Beitrag zur Übermittlung von URLs leisten.[2]

## IndexNow-Integrationen in CMS, Plug-ins und Cloudflare Crawler Hints

IndexNow ist in Content-Management-Systeme (CMS), SEO-Plug-ins von Drittanbietern und [Content Delivery Networks](https://mimirwiki.com/de/wiki/content-delivery-network) (CDNs) integriert, sodass Websites Benachrichtigungen über URL-Änderungen automatisch senden können.[3][7]

Am 30. November 2021 führte [Cloudflare](https://mimirwiki.com/de/wiki/cloudflare) in Zusammenarbeit mit Microsoft Bing und Yandex die Unterstützung für IndexNow in Cloudflare Crawler Hints ein und stellte Crawler Hints allen Cloudflare-Kunden kostenlos zur Verfügung.[10] Cloudflare-Kunden aktivieren die Integration über eine einzelne Einstellung im Abschnitt „Konfiguration“ der Registerkarte „Cache“ im Cloudflare-Dashboard. Danach sendet Cloudflare bei Änderungen an Websiteinhalten automatisch IndexNow-Benachrichtigungen.[10] In der Ankündigung vom 30. November 2021 berichtete Cloudflare, dass rund 45 % des Internetverkehrs von Webcrawlern und Bots stammten. Eine einjährige Untersuchung des Datenverkehrs großer Suchmaschinen-Crawler habe ergeben, dass bei 53 % der Crawler-Besuche Seiten abgerufen wurden, die sich seit dem vorherigen Besuch nicht geändert hatten.[10] Bis zu diesem Datum hatten mehr als 60.000 verschiedene Cloudflare-Websites Crawler Hints aktiviert und rund eine Milliarde Änderungshinweise an Bing gesendet.[10] Mit Stand vom 23. November 2026 führen sowohl IndexNow.org als auch die Bing Webmaster Tools Cloudflare Crawler Hints als native CDN-Integration auf. Im Beitrag zur Einführung vom Oktober 2021 wurde auch erwähnt, dass Akamai die Integration von IndexNow plante.[3][6][7]

Mit Stand vom 23. November 2026 führen IndexNow.org und die Bing Webmaster Tools 16 CMS-Plattformen auf, die IndexNow direkt oder über Plug-ins und Erweiterungen unterstützen: WordPress, Shopify, Wix, GoDaddy, Duda, XenForo, Milestone, Joomla!, Drupal, Bitrix24, PrestaShop, MODX, Shopware, OpenCart, Typo3 und Umbraco.[3][7] Die Bing Webmaster Tools nennen konkrete Plug-ins von Drittanbietern, darunter das IndexNow-Plug-in, Yoast, RankMath, AIOSEO und SEOPress für WordPress, InstaIndex für Shopify, Aimy Sitemap PRO und JSitemap für Joomla! sowie ReIndex und TurboIndex für Bitrix24.[7]

Zur Einführung im Oktober 2021 veröffentlichte Microsoft Bing Open-Source-Code, um WordPress und anderen CMS-Plattformen die Einführung von IndexNow zu erleichtern. Microsoft Bing berichtete über geplante Integrationen bei Wix, Duda, Botify, Oncrawl, Onely und Yext und erklärte, dass große Websites, die die Bing-Webmaster-API zur URL-Übermittlung nutzten, einen Wechsel zu IndexNow planten. Dazu zählten eBay, LinkedIn, MSN, GitHub und Bizapedia.[6] Am 19. Mai 2025 berichtete Microsoft Bing, dass Shopify und der Anbieter für digitales Marketing und Content-Management-Systeme Milestone Inc. IndexNow integriert hatten.[9] Websitebetreiber können im Portal der Bing Webmaster Tools prüfen, ob eingereichte URLs empfangen wurden.[7]

## Grenzen von IndexNow, Teilnahme und Verhältnis zu Sitemaps

IndexNow dient der freiwilligen Übermittlung von URL-Änderungen. Die praktische Reichweite des Protokolls hängt von der Teilnahme der Suchmaschinen, den Crawl-Kontingenten, den Übermittlungsgrenzen und den Bedingungen der Sponsoren ab.[2][3][4][5][7]

Die Teilnahme an IndexNow ist auf die im Protokoll registrierten Dienste beschränkt. Mit Stand vom 23. November 2026 führt `indexnow.org/searchengines.json` sieben teilnehmende Endpunkte auf: Bing, Yandex, Seznam, Naver, Yep, Internet Archive und Amazonbot.[4] Da URLs nur unter den teilnehmenden Suchmaschinen automatisch weitergegeben werden, erhalten Suchmaschinen außerhalb des Verzeichnisses über das Protokoll keine IndexNow-Benachrichtigungen.[2][4] Nach den Nutzungsbedingungen von IndexNow.org behält sich jeder Sponsor das Recht vor, die Spezifikation ohne Vorankündigung zu ändern und IndexNow jederzeit in einem Produkt oder Dienst einzusetzen oder die Nutzung einzustellen. Keiner der Sponsoren ist verpflichtet, eingereichte URLs abzurufen oder zu indexieren.[5]

Eine HTTP-Antwort mit dem Statuscode `200` von einem IndexNow-Endpunkt bestätigt lediglich den Empfang der eingereichten URL oder URL-Liste.[2] Sowohl die IndexNow-FAQ als auch die Bing Webmaster Tools weisen darauf hin, dass die Übermittlung einer URL weder ihr Crawling noch ihre Indexierung garantiert.[3][7] Suchmaschinen bewerten jede eingereichte URL anhand ihrer eigenen Crawl-Kontingente, Planungslogik und Qualitätssignale. Jeder durch IndexNow ausgelöste Abruf wird auf das Crawl-Kontingent der Website angerechnet.[3][7]

IndexNow begrenzt auch die Anzahl der URLs pro Anfrage und die Häufigkeit der Übermittlungen. Mit Stand vom 23. November 2026 sind pro POST-Anfrage höchstens 10.000 URLs zulässig. Zu häufige oder wiederholte Einreichungen können eine Ratenbegrenzung auslösen, die mit HTTP `429` signalisiert wird.[2][3] Die IndexNow-FAQ empfiehlt, nur wesentliche Inhaltsänderungen zu melden, dieselbe URL frühestens nach fünf Minuten erneut einzureichen und nutzergenerierte Inhalte wie Bewertungen, Kommentare oder Forenbeiträge schrittweise zu melden, etwa die ersten 20 Bewertungen einzeln, danach bis zur 100. jede fünfte und bis zur 1.000. jede zehnte.[3]

IndexNow ergänzt [XML-Sitemaps](https://mimirwiki.com/de/wiki/sitemaps) und ist für URLs vorgesehen, die nach der Aktivierung des Protokolls hinzugefügt, aktualisiert oder gelöscht werden.[3][7] Laut IndexNow-FAQ sollten Websites frühere Änderungen nicht nachträglich melden und eine gesamte Website nur bei größeren Änderungen wie einer Migration oder Neugestaltung auf einmal einreichen. XML-Sitemaps sollten weiterhin gepflegt und mit korrekten `lastmod`-Zeitstempeln versehen werden, damit sie eine vollständige Übersicht über die URLs bieten und das Auffinden selten aktualisierter Seiten erleichtern.[3]

## Häufig gestellte Fragen

### Was ist IndexNow?

IndexNow ist ein kostenloses, offenes HTTP-Protokoll, das Microsoft Bing und Yandex am 18. Oktober 2021 eingeführt haben. Websitebetreiber können damit teilnehmende Suchmaschinen über neue, aktualisierte oder gelöschte URLs informieren. Wird eine URL an einen teilnehmenden Endpunkt übermittelt, wird die Benachrichtigung automatisch an alle anderen teilnehmenden Suchmaschinen weitergegeben. [1][2][6][8]

### Welche Suchmaschinen nehmen an IndexNow teil?

Mit Stand vom 23. November 2026 führt das offizielle Verzeichnis unter indexnow.org/searchengines.json sieben teilnehmende Endpunkte auf: Bing, Yandex, Seznam, Naver, Yep, Internet Archive und Amazonbot. Suchmaschinen außerhalb dieses Verzeichnisses erhalten keine URL-Benachrichtigungen über IndexNow. [2][4]

### Wie viele URLs können in einer IndexNow-Anfrage übermittelt werden?

Mit Stand vom 23. November 2026 unterstützt IndexNow eine URL pro HTTP-GET-Anfrage oder bis zu 10.000 URLs in einer einzelnen HTTP-POST-Anfrage mit UTF-8-kodiertem JSON. Bei mehr als 10.000 URLs in einer POST-Anfrage kann die Anfrage fehlschlagen oder den HTTP-Statuscode 422 (Unprocessable Entity) zurückgeben. [2][3]

### Wie prüft IndexNow die Inhaberschaft einer Website?

Bei der manuellen Einrichtung erstellt der Websitebetreiber einen API-Schlüssel aus 8 bis 128 Zeichen (a-z, A-Z, 0-9 und Bindestriche) und stellt ihn in einer UTF-8-Textdatei namens {your-key}.txt im Stammverzeichnis der Website bereit. Alternativ kann die Datei in einem öffentlich zugänglichen Unterverzeichnis liegen, wenn ihre URL im Parameter keyLocation angegeben wird. In diesem Fall können nur URLs unterhalb dieses Verzeichnisses eingereicht werden. [2][3]

### Garantiert eine HTTP-200-Antwort von IndexNow das Crawling oder die Indexierung?

Nein. Eine HTTP-200-Antwort bestätigt lediglich, dass die Suchmaschine die eingereichte URL oder URL-Liste empfangen hat. Suchmaschinen wenden weiterhin ihre eigenen Crawl-Kontingente, ihre Planungslogik und ihre Qualitätssignale an. Jeder daraus resultierende Abruf wird auf das Crawl-Kontingent der Website angerechnet. [2][3][7]

### Ersetzt IndexNow XML-Sitemaps?

Nein. Die IndexNow-Dokumentation empfiehlt, IndexNow zusammen mit XML-Sitemaps zu verwenden. IndexNow meldet Suchmaschinen kürzlich hinzugefügte, aktualisierte oder gelöschte URLs. XML-Sitemaps mit lastmod-Werten bieten eine vollständige Übersicht über die URLs der Website und helfen dabei, ältere oder selten aktualisierte Seiten zu finden. [3]

## Zitierfähige Sätze

- Microsoft Bing und Yandex kündigten das IndexNow-Protokoll am 18. Oktober 2021 an. [6]
- Die Sponsoren Microsoft Corporation, Yandex N.V. und Seznam.cz, a.s. stellen die Spezifikation des IndexNow-Protokolls auf IndexNow.org unter der Lizenz Creative Commons Namensnennung - Weitergabe unter gleichen Bedingungen 4.0 bereit. [5]
- Mit Stand vom 23. November 2026 akzeptiert IndexNow bis zu 10.000 URLs in einer einzelnen HTTP-POST-Anfrage mit JSON. [2][3]
- Mit Stand vom 23. November 2026 muss ein IndexNow-API-Schlüssel 8 bis 128 Zeichen lang sein und darf nur Kleinbuchstaben, Großbuchstaben, Ziffern und Bindestriche enthalten. [2][3]
- Mit Stand vom 23. November 2026 führt indexnow.org/searchengines.json sieben teilnehmende Endpunkte auf: Bing, Yandex, Seznam, Naver, Yep, Internet Archive und Amazonbot. [4]
- Am 30. November 2021 kündigte Cloudflare die Unterstützung für IndexNow in Crawler Hints an und stellte Crawler Hints allen Cloudflare-Kunden kostenlos zur Verfügung. [10]
- Eine HTTP-200-Antwort eines IndexNow-Endpunkts bestätigt lediglich den Empfang der eingereichten URLs und garantiert weder Crawling noch Indexierung. [2][3][7]

## Zeitleiste

- 2021-10-18: Microsoft Bing und Yandex kündigen IndexNow als Protokoll für URL-Benachrichtigungen an. [6]
- 2021-11-30: Cloudflare integriert IndexNow in Crawler Hints und stellt Crawler Hints allen Cloudflare-Kunden kostenlos zur Verfügung. [10]
- 2025-05-19: Microsoft Bing meldet die Unterstützung von IndexNow bei Shopify und Milestone Inc. und gibt bekannt, dass Amazon ab Mitte Juni 2025 mit der Einführung von IndexNow beginnen will. [9]

## Quellen

1. Home | IndexNow.org. IndexNow. https://www.indexnow.org/ (geprüft 2026-11-23; tier 3: official site)
2. Documentation | IndexNow.org. IndexNow. https://www.indexnow.org/documentation (geprüft 2026-11-23; tier 3: official site)
3. FAQ | IndexNow.org. IndexNow. https://www.indexnow.org/faq (geprüft 2026-11-23; tier 3: official site)
4. IndexNow Participating Search Engines JSON. IndexNow. https://www.indexnow.org/searchengines.json (geprüft 2026-11-23; tier 3: official site)
5. Terms | IndexNow.org. IndexNow. https://www.indexnow.org/terms (geprüft 2026-11-23; tier 3: official site)
6. IndexNow – Instantly Index your web content in Search Engines |.... Microsoft Bing Webmaster Blog. veröffentlicht 2021-10-18. https://blogs.bing.com/webmaster/2021/10/IndexNow-Instantly-Index-your-web-content-in-Search-Engines/ (geprüft 2026-11-23; tier 3: official site)
7. How to add IndexNow to your website | Bing Webmaster Tools. Microsoft Bing. https://www.bing.com/indexnow/getstarted (geprüft 2026-11-23; tier 3: official site)
8. Why IndexNow | Bing Webmaster Tools. Microsoft Bing. https://www.bing.com/indexnow (geprüft 2026-11-23; tier 3: official site)
9. IndexNow Drives Smarter and Faster Content Discovery | Bing.... Microsoft Bing Webmaster Blog. veröffentlicht 2025-05-19. https://blogs.bing.com/webmaster/2025/5/IndexNow-Drives-Smarter-and-Faster-Content-Discovery/ (geprüft 2026-11-23; tier 3: official site)
10. Cloudflare Supports IndexNow via one-click Integration | Bing.... Microsoft Bing Webmaster Blog. veröffentlicht 2021-11-30. https://blogs.bing.com/webmaster/2021/11/Cloudflare-Supports-IndexNow-via-one-click-Integration/ (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "IndexNow." Version 176a27db, 2026-11-23. https://mimirwiki.com/de/wiki/indexnow
