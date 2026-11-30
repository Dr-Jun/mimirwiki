---
title: "JSON-RPC"
subtitle: "Zustandsloses, transportunabhängiges Protokoll für entfernte Prozeduraufrufe im JSON-Format"
canonical_url: https://mimirwiki.com/de/wiki/json-rpc
language: de
page_class: anchor
revision_sha256: a2ebdf0b341571f4665096242dc33035465c5e7b5ae0056bfbb976559f8a9a20
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/de/wiki/json-rpc.md
  txt: https://mimirwiki.com/de/wiki/json-rpc.txt
  json: https://mimirwiki.com/de/wiki/json-rpc.json
  jsonld: https://mimirwiki.com/de/wiki/json-rpc.jsonld
translations:
  en: https://mimirwiki.com/wiki/json-rpc
  ko: https://mimirwiki.com/ko/wiki/json-rpc
  ja: https://mimirwiki.com/ja/wiki/json-rpc
  zh: https://mimirwiki.com/zh/wiki/json-rpc
  es: https://mimirwiki.com/es/wiki/json-rpc
  fr: https://mimirwiki.com/fr/wiki/json-rpc
  pt: https://mimirwiki.com/pt/wiki/json-rpc
  ru: https://mimirwiki.com/ru/wiki/json-rpc
  it: https://mimirwiki.com/it/wiki/json-rpc
  hi: https://mimirwiki.com/hi/wiki/json-rpc
  ar: https://mimirwiki.com/ar/wiki/json-rpc
---

# JSON-RPC

> JSON-RPC ist ein zustandsloses, leichtgewichtiges Protokoll für entfernte Prozeduraufrufe (RPC). Es kodiert Anfragen, Antworten, Benachrichtigungen, Fehler und Stapelaufrufe in JSON. Die JSON-RPC Working Group veröffentlichte Version 2.0 im Jahr 2010 und aktualisierte sie 2013. Sie ist transportunabhängig und kann über HTTP, über Sockets oder innerhalb eines Prozesses eingesetzt werden. MCP, LSP und Ethereum-Clients verwenden sie zum Nachrichtenaustausch.

JSON-RPC ist ein zustandsloses, leichtgewichtiges Protokoll für entfernte Prozeduraufrufe (Remote Procedure Call, RPC), das Nachrichten in der JavaScript Object Notation (JSON) kodiert. Die JSON-RPC Working Group veröffentlichte Version 2.0 am 26. März 2010 auf Grundlage eines Entwurfs vom 24. Mai 2009 und aktualisierte den Spezifikationstext zuletzt am 4. Januar 2013. Mit Stand vom 23. November 2026 ist JSON-RPC 2.0 weiterhin die aktuelle Version. Die JSON-RPC-Spezifikation definiert Datenstrukturen und Verarbeitungsregeln für Anfragen, Antworten, Benachrichtigungen, Fehler und Stapelaufrufe. Die Wahl der Transportschicht überlässt sie den Implementierungen. JSON-RPC dient als grundlegendes Nachrichtenformat im Model Context Protocol (MCP), im Language Server Protocol (LSP), in den APIs von Ethereum-Ausführungsclients und im Open vSwitch Database Management Protocol (OVSDB).

**Auch bekannt als:** JSON-RPC 2.0, JSON-RPC 1.0, JSON Remote Procedure Call

## Wichtige Fakten

- **Aktuelle Version:** 2.0 (erstmals veröffentlicht am 26. März 2010, aktualisiert am 4. Januar 2013) (Stand 2026-11-23) [1]
- **Erste Version:** 1.0 (2005) [2]
- **Autor:** JSON-RPC Working Group [1]
- **Datenformat:** JSON (RFC 4627) [1]
- **Transport:** Transportunabhängig (innerhalb eines Prozesses, über Sockets, HTTP oder andere Nachrichtenkanäle) [1]

## Grunddaten

- **Typ:** Zustandsloses, leichtgewichtiges Protokoll für entfernte Prozeduraufrufe (RPC) [1]
- **Autor:** JSON-RPC Working Group [1]
- **Erste Version:** JSON-RPC 1.0 (2005) [2]
- **Aktuelle Version:** JSON-RPC 2.0 (erstmals veröffentlicht am 26. März 2010, aktualisiert am 4. Januar 2013) (Stand 2026-11-23) [1]
- **Datenformat:** JSON (vier primitive und zwei strukturierte Typen) [1]
- **JSON-Standard:** RFC 8259 (Dezember 2017, ersetzt RFC 7159 und RFC 4627) (Stand 2026-11-23) [4]
- **Transport:** Transportunabhängig (innerhalb eines Prozesses, über Sockets, HTTP oder andere Verfahren zum Nachrichtenaustausch) [1]
- **Nachrichtentypen:** Anfrage, Antwort, Benachrichtigung, Fehler und Stapel (Batch) [1]
- **Reservierte Fehlercodes:** -32768 bis -32000 (vordefiniert: -32700 sowie -32600 bis -32603, Serverfehler: -32000 bis -32099) [1]
- **Präfix für Erweiterungen:** rpc. (für optionale Systemerweiterungen reserviert) [1]
- **Schnittstellenbeschreibung:** OpenRPC-Spezifikation (Version 1.4.x, Ermittlungsmethode rpc.discover) (Stand 2026-11-23) [10]

## Was ist JSON-RPC?

JSON-RPC ist ein zustandsloses, leichtgewichtiges Protokoll für entfernte Prozeduraufrufe (Remote Procedure Call, RPC), das Methodenaufrufe und Antworten als Daten in der JavaScript Object Notation (JSON) kodiert.[1] Die Spezifikation von JSON-RPC 2.0 definiert eine kleine Menge von Datenstrukturen und Regeln zu ihrer Verarbeitung. Dadurch bleibt das Protokoll unabhängig von einem bestimmten Netzwerktransport.[1] Mit Stand vom 23. November 2026 ist JSON-RPC 2.0 weiterhin die aktuelle, von der JSON-RPC Working Group gepflegte Spezifikation. Sie wurde am 26. März 2010 auf Grundlage eines Entwurfs vom 24. Mai 2009 veröffentlicht. Der Spezifikationstext wurde zuletzt am 4. Januar 2013 aktualisiert.[1]

JSON-RPC verwendet das Typsystem von JSON. Es umfasst vier primitive Typen (Zeichenkette, Zahl, boolescher Wert und Null) und zwei strukturierte Typen (Objekt und Array).[1][4] Der Spezifikationstext von JSON-RPC 2.0 verweist für JSON auf RFC 4627.[1] Im Dezember 2017 veröffentlichte die Internet Engineering Task Force (IETF) RFC 8259 als Ersatz für RFC 7159. Dieser hatte zuvor RFC 4627 und dessen ursprüngliche Registrierung des Medientyps `application/json` abgelöst.[4] RFC 8259 stimmt die JSON-Grammatik mit ECMA-404 ab und hält fest, dass Implementierungen, die auf der obersten Ebene ausschließlich JSON-Objekte oder Arrays ausgeben, mit allen standardkonformen Parsern interoperabel bleiben. Dies entspricht der Verwendung einzelner Objekte und Stapel-Arrays in JSON-RPC.[1][4]

In JSON-RPC 2.0 erzeugt der Client Anfrageobjekte und verarbeitet Antwortobjekte. Der Server verarbeitet Anfrageobjekte und erzeugt Antwortobjekte.[1] Eine Implementierung kann gegenüber verschiedenen oder auch demselben Kommunikationspartner gleichzeitig beide Rollen übernehmen. Die Koordination bidirektionaler Sitzungen überlässt die Spezifikation höheren Schichten.[1] Beim Abgleich von Feldnamen zwischen Client und Server ist die Groß- und Kleinschreibung zu beachten. Die Spezifikation verwendet die Begriffe Funktion, Methode und Prozedur synonym.[1]

## Nachrichtenstruktur von JSON-RPC 2.0

JSON-RPC 2.0 definiert drei grundlegende Nachrichtenformen: das Anfrageobjekt, die Benachrichtigung und das Antwortobjekt.[1] Jedes spezifikationskonforme Anfrage- und Antwortobjekt enthält das Feld `jsonrpc`, dessen Zeichenkettenwert exakt `"2.0"` lauten muss.[1]

Ein Anfrageobjekt in JSON-RPC 2.0 dient zum Aufruf einer entfernten Methode und enthält bis zu vier Felder.[1]

- `jsonrpc`: Pflichtfeld mit der Protokollversion als Zeichenkette, stets `"2.0"`.
- `method`: Pflichtfeld mit dem Namen der aufzurufenden Prozedur als Zeichenkette. Methodennamen, die mit `rpc.` beginnen (die Buchstaben `rpc` gefolgt von einem Punkt, U+002E), sind für RPC-interne Methoden und optionale Systemerweiterungen reserviert.
- `params`: Optionaler strukturierter Wert mit den Aufrufargumenten. Falls angegeben, werden die Parameter entweder nach Position als JSON-Array in der vom Server erwarteten Reihenfolge oder nach Namen als JSON-Objekt übergeben. Im Objekt müssen die Feldnamen exakt den vom Server erwarteten Parameternamen entsprechen, einschließlich der Groß- und Kleinschreibung.
- `id`: Optionaler, vom Client festgelegter Bezeichner. Wenn das Feld vorhanden ist, muss sein Wert eine Zeichenkette, eine Zahl oder Null sein. Von Null als Anfrage-`id` wird abgeraten, da Antworten bei unbekannter `id` Null verwenden und JSON-RPC 1.0 für Benachrichtigungen eine `id` mit dem Wert Null verwendete. Numerische `id`-Werte sollten zudem keine Nachkommastellen enthalten, da binäre Gleitkommaformate viele Dezimalbrüche nur näherungsweise darstellen können.

Eine Benachrichtigung in JSON-RPC 2.0 ist ein Anfrageobjekt ohne das Feld `id`.[1] Das Fehlen der `id` signalisiert, dass der Client keine Antwort erwartet. Der Server darf auf eine Benachrichtigung kein Antwortobjekt zurückgeben. Das gilt auch für Benachrichtigungen in einem Stapel.[1] Da keine Antwort zurückgegeben wird, ist keine Bestätigung möglich. Der Client erhält auch keine Fehlermeldung, wenn beispielsweise ungültige Parameter oder ein interner Fehler auftreten.[1]

Auf jedes Anfrageobjekt außer einer Benachrichtigung muss ein JSON-RPC-2.0-Server mit genau einem JSON-Antwortobjekt antworten.[1] Ein Antwortobjekt enthält stets `"jsonrpc": "2.0"` und ein Feld `id`, das der `id` des Anfrageobjekts entspricht. Konnte der Server die `id` wegen eines Parsingfehlers oder einer ungültigen Anfrage nicht ermitteln, ist der Wert Null.[1] Jedes Antwortobjekt muss bei Erfolg das Feld `result` oder bei einem Fehler das Feld `error` enthalten. Beide Felder schließen einander im selben Antwortobjekt aus.[1]

## Fehlerobjekt und reservierte Codes in JSON-RPC 2.0

JSON-RPC 2.0 meldet Fehler bei Methodenaufrufen über ein strukturiertes Fehlerobjekt im Feld `error` des Antwortobjekts.[1] Das Fehlerobjekt hat zwei Pflichtfelder und ein optionales Feld. `code` ist eine Ganzzahl, die die Fehlerart angibt. `message` enthält eine kurze Beschreibung als Zeichenkette, möglichst in einem einzigen knappen Satz. Das optionale Feld `data` kann einen beliebigen, vom Server festgelegten primitiven oder strukturierten Wert mit zusätzlichen Fehlerinformationen enthalten.[1]

JSON-RPC 2.0 reserviert den ganzzahligen Bereich von -32768 bis einschließlich -32000 für vordefinierte Protokollfehler. Die Codes orientieren sich eng an den Fehlercodes von XML-RPC.[1] Noch nicht vergebene Codes in diesem Bereich bleiben für die künftige Verwendung reserviert. Ganzzahlen außerhalb des Bereichs von -32768 bis -32000 stehen für anwendungsspezifische Fehler zur Verfügung.[1]

| Code | Meldung | Bedeutung |
| --- | --- | --- |
| -32700 | Parsingfehler | Der Server hat ungültiges JSON empfangen oder beim Parsen des JSON-Texts ist ein Fehler aufgetreten. |
| -32600 | Ungültige Anfrage | Das gesendete JSON ist kein gültiges Anfrageobjekt. |
| -32601 | Methode nicht gefunden | Die angeforderte Methode existiert nicht oder ist nicht verfügbar. |
| -32602 | Ungültige Parameter | Die Methodenparameter sind ungültig. |
| -32603 | Interner Fehler | Ein interner JSON-RPC-Fehler ist aufgetreten. |
| -32000 bis -32099 | Serverfehler | Reserviert für implementierungsspezifische Serverfehler. |

Darauf aufbauende Protokolle nutzen dieses Fehlerschema und lassen den reservierten Bereich unverändert.[7] Die Spezifikation des Language Server Protocol (LSP) 3.17 behält die fünf grundlegenden JSON-RPC-Fehlercodes (-32700 sowie -32600 bis -32603) bei und kennzeichnet den Bereich von -32099 bis -32000 als für JSON-RPC reserviert. In diesem Bereich bleiben aus Gründen der Abwärtskompatibilität nur die älteren Codes -32002 (`ServerNotInitialized`) und -32001 (`UnknownErrorCode`) erhalten. Protokollspezifische Fehler wie -32803 (`RequestFailed`) und -32802 (`ServerCancelled`) sind in einem separaten Bereich ab -32899 definiert.[7]

## Stapelverarbeitung und Transportunabhängigkeit bei JSON-RPC

Mit JSON-RPC 2.0 kann ein Client mehrere Anfrageobjekte in einer einzigen Nachricht übertragen, indem er sie in einem JSON-Array zusammenfasst. Ein solches Array wird als Stapel (Batch) bezeichnet.[1] Nachdem der Server alle Anfragen im Stapel verarbeitet hat, gibt er ein JSON-Array zurück, das für jedes Anfrageobjekt, das keine Benachrichtigung ist, genau ein Antwortobjekt enthält.[1] Der Server kann die Anfragen parallel und in beliebiger Reihenfolge ausführen und die Antwortobjekte in beliebiger Reihenfolge zurückgeben. Der Client ordnet deshalb die Antworten anhand des Feldes `id` den jeweiligen Anfragen zu.[1]

JSON-RPC 2.0 definiert besondere Regeln für Fehler und Benachrichtigungen bei der Stapelverarbeitung.[1] Besteht der Inhalt einer Stapelnachricht aus ungültigem JSON oder einem leeren Array (`[]`), gibt der Server ein einzelnes Antwortobjekt mit dem Fehlercode -32700 (Parsingfehler) beziehungsweise -32600 (ungültige Anfrage) und `"id": null` zurück.[1] Enthält ein nicht leeres Array ungültige Elemente, liefert der Server ein Antwort-Array mit einem Fehlerobjekt für jede ungültige Anfrage (-32600) sowie den Antworten auf die gültigen Einträge.[1] Besteht ein Stapel ausschließlich aus Benachrichtigungen, darf der Server kein leeres Array zurückgeben und sollte überhaupt nichts zurücksenden.[1]

JSON-RPC 2.0 legt in seiner Kernspezifikation weder die Abgrenzung einzelner Nachrichten noch die Anbindung an bestimmte Transportverfahren fest. Dadurch lassen sich dieselben JSON-Strukturen innerhalb eines Prozesses, über Sockets, über HTTP oder in anderen Umgebungen zum Nachrichtenaustausch verwenden.[1] In einer früheren Entwicklungsphase des Protokolls veröffentlichten Jeffrey Damick und die JSON-RPC Working Group am 15. Januar 2008 den historischen Erweiterungsentwurf „JSON-RPC over HTTP“ für JSON-RPC 1.2.[3] Der Entwurf sah HTTP POST als bevorzugte Methode vor und beschrieb auch HTTP GET mit Base64- und URL-kodierten Parametern. Er wies darauf hin, dass ältere Clients und Proxys bei URIs mit mehr als 255 Byte scheitern könnten. Für die Header `Content-Type` und `Accept` gab er `application/json-rpc` vor und erlaubte auch `application/json` oder `application/jsonrequest`. Er verlangte `Content-Length` und ordnete den Ergebnissen HTTP-Statuscodes zu: 200 für erfolgreiche Anfragen, 204 für Benachrichtigungen, 400 für -32600, 404 für -32601 und 500 für -32700, -32602, -32603 sowie für Serverfehler (-32099 bis -32000).[3] Protokolle, die JSON-RPC einsetzen, definieren ihre eigenen Transportkonventionen. LSP stellt den UTF-8-kodierten JSON-RPC-2.0-Nutzdaten HTTP-artige ASCII-Header voran, darunter `Content-Length` und optional `Content-Type` (Standardwert `application/vscode-jsonrpc; charset=utf-8`). Die Header werden durch `\r\n\r\n` von den Nutzdaten getrennt. Ethereum-Ausführungsknoten akzeptieren üblicherweise HTTP-POST-Anfragen mit `Content-Type: application/json`.[7][8]

## Versionsgeschichte von JSON-RPC: von 1.0 bis 2.0

JSON-RPC 1.0 wurde 2005 als Peer-to-Peer-Protokoll für entfernte Prozeduraufrufe veröffentlicht. Zwei miteinander verbundene Peers konnten auf beiden Seiten Methoden aufrufen, entweder über einen Bytestrom, für den TCP/IP-Sockets empfohlen wurden, oder über mehrere HTTP-POST-Anfragen.[2] Ein Anfrageobjekt in JSON-RPC 1.0 enthielt drei Felder: `method`, `params` (ausschließlich ein Array mit Positionsparametern) und `id` (mit einem Wert beliebigen JSON-Typs).[2] Bei Benachrichtigungen hatte `id` den Wert `null`. Antwortobjekte enthielten stets sowohl `result` als auch `error`, wobei das jeweils unbenutzte Feld auf `null` gesetzt wurde.[2] Version 1.0 definierte außerdem das Feld `__jsonclass__` für Klassenhinweise, mit denen Peers typisierte Objekte über die Standardtypen von JSON hinaus instanziieren konnten.[2]

JSON-RPC 2.0 wurde am 26. März 2010 auf Grundlage eines Entwurfs vom 24. Mai 2009 veröffentlicht und am 4. Januar 2013 aktualisiert. Die Version vereinfachte das Protokoll zu einer Spezifikation für zustandslose Client-Server-Nachrichten und führte Änderungen ein, die die Nachrichtenformate auf Übertragungsebene mit Version 1.0 inkompatibel machen.[1] Implementierungen können die beiden Versionen anhand des Feldes `"jsonrpc": "2.0"` unterscheiden. Es ist in jedem Anfrage- und Antwortobjekt von JSON-RPC 2.0 vorhanden und fehlt in Objekten der Version 1.0.[1]

| Merkmal | JSON-RPC 1.0 (2005) | JSON-RPC 2.0 (2010, aktualisiert 2013) |
| --- | --- | --- |
| Versionskennung | Fehlt | Pflichtfeld `"jsonrpc": "2.0"` |
| Parameter (`params`) | Nur Array (nach Position) | Optionales Array (nach Position) oder Objekt (nach Namen) |
| Format von Benachrichtigungen | `"id": null` | Feld `id` fehlt |
| Antwortfelder `result` und `error` | Beide vorhanden, unbenutztes Feld auf `null` gesetzt | Schließen einander aus, nur eines darf vorhanden sein |
| Stapelanfragen | Nicht definiert | JSON-Array aus Anfrageobjekten |
| Klassenhinweise (`__jsonclass__`) | In der Spezifikation definiert | In der Spezifikation nicht enthalten |
| Kommunikationsmodell | Peer-to-Peer über einen Datenstrom oder HTTP | Zustandslose Client- und Serverrollen, transportunabhängig |

Die Spezifikation von JSON-RPC 2.0 empfiehlt, die Verarbeitung von Objekten der Version 1.0 zu erwägen, soweit dies praktikabel ist, auch ohne die Peer-to-Peer-Funktionen und Klassenhinweise dieser Version.[1] JSON-RPC 1.0 wurde auch nach der Veröffentlichung von Version 2.0 weiterhin in Netzwerkspezifikationen verwendet. Im Dezember 2013 veröffentlichte die IETF RFC 7047 mit dem Status „Informational“. Er definiert das Open vSwitch Database Management Protocol (OVSDB), das JSON-RPC 1.0 im JSON-Format als Übertragungsprotokoll zur Konfiguration virtueller Switch-Bridges, Ports, Tunnelschnittstellen, Warteschlangen und Richtlinien zur Dienstgüte verwendet.[5]

## Einsatz von JSON-RPC und OpenRPC-Werkzeuge

JSON-RPC 2.0 dient mehreren wichtigen Protokollen für Softwareentwicklung, KI und Blockchain als Nachrichtenebene.[6][7][8] Das [Model Context Protocol](https://mimirwiki.com/de/wiki/model-context-protocol) (MCP), dessen Spezifikation mit Stand vom 23. November 2026 zuletzt in der Version 2026-07-28 veröffentlicht wurde, verwendet JSON-RPC-2.0-Nachrichten zur Verbindung von LLM-Hostanwendungen, internen Clients und Servern, die Ressourcen, Prompts, Werkzeuge und Abläufe zur Abfrage von Eingaben beim Client bereitstellen.[6] MCP orientiert sich am von Microsoft gepflegten Language Server Protocol (LSP). Mit Stand vom 23. November 2026 ist dessen Spezifikation 3.17 archiviert, 3.18 als aktuell und 3.19 als bevorstehend aufgeführt. LSP überträgt JSON-RPC-2.0-Nachrichten zwischen Code-Editoren und Sprachservern für Funktionen wie Codevervollständigung, Diagnosen, Formatierung und Symbolnavigation.[6][7]

JSON-RPC 2.0 ist auch die Standardschnittstelle für den Zugriff auf Ethereum-Ausführungsknoten.[8][9] Jeder Ethereum-Ausführungsclient stellt eine einheitliche JSON-RPC-API bereit. Dadurch können Anwendungen mit austauschbaren Knotenimplementierungen den Zustand der Blockchain abfragen, frühere Blöcke und Transaktionsbelege abrufen und Transaktionen einreichen.[8][9] Die Ethereum-Dokumentation gliedert die wichtigsten Methoden in Gossip (`eth_blockNumber`, `eth_sendRawTransaction`), Zustand (`eth_getBalance`, `eth_getStorageAt`, `eth_getTransactionCount`, `eth_getCode`, `eth_call`, `eth_estimateGas`) und Verlauf (`eth_getBlockByNumber`, `eth_getTransactionReceipt`). Ganzzahlige Mengenangaben werden als kompakte Hexadezimalzeichenketten mit dem Präfix `"0x"` kodiert (`"0x0"` für null), unformatierte Byte-Arrays als Hexadezimalzeichenketten gerader Länge mit dem Präfix `"0x"`.[8] Die maßgebliche Spezifikation der Ethereum-Ausführungs-API wird unter der Lizenz CC0-1.0 im GitHub-Repository `ethereum/execution-apis` gepflegt und mit `speccheck` sowie der Testsuite `rpc-compat` des Simulators `hive` anhand von Clients validiert.[9] Ethereum-Konsensclients stellen eine eigene Beacon API bereit. Konsens- und Ausführungsclients tauschen interne Knotennachrichten über die Engine API aus.[8]

Die OpenRPC-Spezifikation (Version 1.4.x mit Stand vom 23. November 2026, Lizenz Apache-2.0) definiert ein programmiersprachenunabhängiges JSON-Format ausschließlich für JSON-RPC-2.0-APIs, mit dem sich deren Schnittstellen maschinenlesbar beschreiben und validieren lassen.[10] Ein OpenRPC-Dokument, das üblicherweise `openrpc.json` heißt, erfordert die Felder `openrpc`, `info` und `methods`. Es verwendet JSON Schema Draft 07 für Parameter- und Ergebnisdefinitionen und unterstützt GitHub Flavored [Markdown](https://mimirwiki.com/de/wiki/markdown) in Beschreibungsfeldern.[10] OpenRPC definiert außerdem die Methode `rpc.discover` zur Ermittlung von Diensten. Sie verwendet das in JSON-RPC 2.0 reservierte Erweiterungspräfix `rpc.` und liefert zur Laufzeit das OpenRPC-Schema einer API.[1][10] Projekte wie `ethereum/execution-apis` definieren ihre JSON-RPC-Methoden in OpenRPC-YAML-Dateien und erzeugen daraus ein validiertes `openrpc.json`-Dokument.[9]

## Häufig gestellte Fragen

### Was ist JSON-RPC?

JSON-RPC ist ein zustandsloses, leichtgewichtiges Protokoll für entfernte Prozeduraufrufe (RPC), das Anfragen, Antworten, Benachrichtigungen und Fehlerobjekte in JSON kodiert. Die JSON-RPC Working Group veröffentlichte Version 2.0 am 26. März 2010 und aktualisierte sie zuletzt am 4. Januar 2013. [1]

### Wie unterscheidet sich eine Benachrichtigung in JSON-RPC 2.0 von einer regulären Anfrage?

Eine reguläre Anfrage in JSON-RPC 2.0 enthält das Feld `id`, damit der Server sein Antwortobjekt dem Aufruf zuordnen kann. Bei einer Benachrichtigung fehlt das Feld `id`. Der Server darf darauf keine Antwort zurückgeben. Das gilt auch für Benachrichtigungen innerhalb eines Stapels. [1]

### Welche Fehlercodes sind in JSON-RPC 2.0 reserviert?

JSON-RPC 2.0 reserviert die ganzzahligen Fehlercodes von -32768 bis -32000 für vordefinierte Protokollfehler. -32700 steht für einen Parsingfehler, -32600 für eine ungültige Anfrage, -32601 für eine nicht gefundene Methode, -32602 für ungültige Parameter und -32603 für einen internen Fehler. Die Codes von -32000 bis -32099 sind für implementierungsspezifische Serverfehler reserviert. [1]

### Setzt JSON-RPC 2.0 HTTP als Transportprotokoll voraus?

Nein. JSON-RPC 2.0 ist transportunabhängig und definiert ausschließlich JSON-Datenstrukturen und Verarbeitungsregeln. Implementierungen können HTTP, Sockets oder andere Nachrichtenkanäle nutzen oder innerhalb eines Prozesses arbeiten. [1]

### Was hat sich von JSON-RPC 1.0 zu JSON-RPC 2.0 geändert?

JSON-RPC 2.0 führte das Pflichtfeld `"jsonrpc": "2.0"`, benannte Parameter in JSON-Objekten und Stapelanfragen in Form von Arrays ein. In Antworten schließen sich `result` und `error` nun gegenseitig aus. Bei Benachrichtigungen entfiel das bisherige Feld `"id": null`, und die Klassenhinweise über `__jsonclass__` aus Version 1.0 wurden gestrichen. [1][2]

### Welche wichtigen Protokolle und Spezifikationen verwenden JSON-RPC?

Das Model Context Protocol (MCP), das Language Server Protocol (LSP) und die APIs von Ethereum-Ausführungsclients verwenden JSON-RPC 2.0. Das Open vSwitch Database Management Protocol (RFC 7047) verwendet JSON-RPC 1.0. OpenRPC definiert ein standardisiertes maschinenlesbares Format zur Schnittstellenbeschreibung speziell für JSON-RPC-2.0-APIs. [5][6][7][8][10]

## Zitierfähige Sätze

- JSON-RPC 2.0 wurde am 26. März 2010 auf Grundlage eines Entwurfs vom 24. Mai 2009 veröffentlicht und erhielt am 4. Januar 2013 seine jüngste dokumentierte Aktualisierung. [1]
- Jedes Anfrage- und Antwortobjekt in JSON-RPC 2.0 muss ein Feld "jsonrpc" mit dem exakten Zeichenkettenwert "2.0" enthalten. [1]
- Ein Antwortobjekt in JSON-RPC 2.0 muss genau eines der beiden Felder "result" und "error" enthalten. [1]
- JSON-RPC 2.0 reserviert die ganzzahligen Fehlercodes von -32768 bis -32000 für vordefinierte Protokollfehler. Die Codes von -32000 bis -32099 sind für implementierungsspezifische Serverfehler vorgesehen. [1]
- Methodennamen mit dem Präfix "rpc." sind in JSON-RPC 2.0 für optionale Systemerweiterungen reserviert, etwa für die OpenRPC-Methode "rpc.discover" zur Ermittlung von Diensten. [1][10]
- Die IETF veröffentlichte im Dezember 2017 RFC 8259 zur Standardisierung des Datenaustauschformats JSON. Er ersetzte RFC 7159 und RFC 4627. [4]
- Das Model Context Protocol (Version 2026-07-28) und das Language Server Protocol (Version 3.17) verwenden beide JSON-RPC 2.0 als grundlegendes Nachrichtenformat. [6][7]
- Ethereum-Ausführungsclients implementieren eine standardisierte JSON-RPC-2.0-API, die im OpenRPC-Format im Repository ethereum/execution-apis unter der Lizenz CC0-1.0 spezifiziert ist. [8][9]

## Zeitleiste

- 2005: JSON-RPC.ORG veröffentlicht die Spezifikation von JSON-RPC 1.0 für entfernte Prozeduraufrufe zwischen Peers über Datenstromverbindungen und HTTP. [2]
- 2008-01-15: Jeffrey Damick und die JSON-RPC Working Group verfassen den historischen Entwurf „JSON-RPC over HTTP“ als Erweiterung für Version 1.2. [3]
- 2009-05-24: Die JSON-RPC Working Group erstellt den Entwurf, der später als Grundlage für JSON-RPC 2.0 dient. [1]
- 2010-03-26: Die JSON-RPC Working Group veröffentlicht die Spezifikation von JSON-RPC 2.0. [1]
- 2013-01-04: Die JSON-RPC Working Group veröffentlicht die jüngste dokumentierte Aktualisierung des Spezifikationstextes von JSON-RPC 2.0. [1]
- 2013-12: Die IETF veröffentlicht RFC 7047 mit dem Status „Informational“. Er definiert das Open vSwitch Database Management Protocol (OVSDB) auf Basis von JSON-RPC 1.0. [5]
- 2017-12: Die IETF veröffentlicht RFC 8259 als JSON-Spezifikation der Kategorie „Standards Track“. Er ersetzt RFC 7159 und RFC 4627. [4]
- 2026-07-28: Das Model-Context-Protocol-Projekt veröffentlicht die Spezifikationsversion 2026-07-28, die JSON-RPC-2.0-Nachrichten verwendet. [6]

## Quellen

1. JSON-RPC 2.0 Specification. JSON-RPC Working Group. veröffentlicht 2010-03-26. https://www.jsonrpc.org/specification (geprüft 2026-11-23; tier 3: official site)
2. JSON-RPC 1.0 Specification (2005). JSON-RPC Working Group. veröffentlicht 2005. https://www.jsonrpc.org/specification_v1 (geprüft 2026-11-23; tier 3: official site)
3. JSON-RPC over HTTP. JSON-RPC Working Group. veröffentlicht 2008-01-15. https://www.jsonrpc.org/historical/json-rpc-over-http.html (geprüft 2026-11-23; tier 3: official site)
4. RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format. Internet Engineering Task Force (IETF). veröffentlicht 2017-12. https://www.rfc-editor.org/rfc/rfc8259.txt (geprüft 2026-11-23; tier 1: government or public registry)
5. RFC 7047: The Open vSwitch Database Management Protocol. Internet Engineering Task Force (IETF). veröffentlicht 2013-12. https://www.rfc-editor.org/rfc/rfc7047.txt (geprüft 2026-11-23; tier 1: government or public registry)
6. Specification - Model Context Protocol. Model Context Protocol project. veröffentlicht 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28 (geprüft 2026-11-23; tier 3: official site)
7. Language Server Protocol Specification - 3.17. Microsoft (LSP). https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/ (geprüft 2026-11-23; tier 3: official site)
8. JSON-RPC API | ethereum.org. ethereum.org. https://ethereum.org/developers/docs/apis/json-rpc/ (geprüft 2026-11-23; tier 3: official site)
9. GitHub - ethereum/execution-apis: Collection of APIs provided by Ethereum execution layer clients · GitHub. Ethereum (GitHub). https://github.com/ethereum/execution-apis (geprüft 2026-11-23; tier 3: official site)
10. OpenRPC Specification | spec. OpenRPC. https://spec.open-rpc.org/ (geprüft 2026-11-23; tier 3: official site)

## Diese Seite zitieren

Mimirwiki. "JSON-RPC." Version a2ebdf0b, 2026-11-23. https://mimirwiki.com/de/wiki/json-rpc
