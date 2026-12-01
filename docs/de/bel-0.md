---
title: "Bel-0"
subtitle: "Forschungsvorschau von Belfort Labs, die Metas Llama 3.1 8B Instruct mittels vollständig homomorpher Verschlüsselung auf verschlüsselten Eingaben ausführt"
canonical_url: https://mimirwiki.com/de/wiki/bel-0
language: de
page_class: entity
revision_sha256: 8e589f4e7e516ab4be434e4837579c93c154670dd4c37edda2d9400757da756c
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/de/wiki/bel-0.md
  txt: https://mimirwiki.com/de/wiki/bel-0.txt
  json: https://mimirwiki.com/de/wiki/bel-0.json
  jsonld: https://mimirwiki.com/de/wiki/bel-0.jsonld
translations:
  en: https://mimirwiki.com/wiki/bel-0
  ko: https://mimirwiki.com/ko/wiki/bel-0
  ja: https://mimirwiki.com/ja/wiki/bel-0
  zh: https://mimirwiki.com/zh/wiki/bel-0
  es: https://mimirwiki.com/es/wiki/bel-0
  fr: https://mimirwiki.com/fr/wiki/bel-0
  pt: https://mimirwiki.com/pt/wiki/bel-0
  ru: https://mimirwiki.com/ru/wiki/bel-0
  it: https://mimirwiki.com/it/wiki/bel-0
  hi: https://mimirwiki.com/hi/wiki/bel-0
  ar: https://mimirwiki.com/ar/wiki/bel-0
---

# Bel-0

> Bel-0 ist eine Forschungsvorschau von Belfort Labs vom 30. November 2026. Sie führt Metas Llama 3.1 8B Instruct auf verschlüsselten Eingaben mit vollständig homomorpher Verschlüsselung (FHE) bei 128 Bit Sicherheit aus. Auf acht NVIDIA-B200-GPUs maß Belfort 4,8 Sekunden bis zum ersten Token und danach 1,7 Tokens pro Sekunde. Die Vorschau erlaubt 128 Prompt-Tokens und insgesamt 513 Tokens, verwendet einen gemeinsamen geheimen Schlüssel und ist nur für Testdaten vorgesehen. Einen Nachweis der korrekten Berechnung liefert sie nicht.

Bel-0 ist eine öffentliche Forschungsvorschau, die Belfort Labs am 30. November 2026 vorstellte. Sie führt Metas großes Sprachmodell Llama 3.1 8B Instruct mittels vollständig homomorpher Verschlüsselung (FHE) direkt auf verschlüsselten Prompts aus. Der Client verschlüsselt den Prompt vor der Übermittlung. Der Server führt die Transformer-Inferenz auf dem Chiffrat aus, ohne den Prompt, die Aktivierungen oder die Antwort im Klartext zu sehen. Der Client entschlüsselt die zurückgegebenen Tokens. Da in der öffentlichen Vorschau alle Nutzer denselben geheimen Schlüssel verwenden und jeweils nur eine Anfrage mit bis zu 128 Prompt-Tokens und insgesamt bis zu 513 Tokens verarbeitet wird, ist sie laut Belfort ausschließlich für Testdaten bestimmt.

**Auch bekannt als:** Belfort Bel-0, Bel-Zero

## Wichtige Fakten

- **Entwickler und Veröffentlichung:** Belfort Labs (öffentliche Forschungsvorschau, 30. November 2026) [1]
- **Zugrunde liegendes Sprachmodell:** Meta Llama 3.1 8B Instruct (veröffentlicht am 23. Juli 2024) [2]
- **Verschlüsselungsverfahren:** Vollständig homomorphe Verschlüsselung (FHE) mit 128 Bit Sicherheit [4]
- **Gemeldete Geschwindigkeit (acht B200-GPUs):** 4,8 s bis zum ersten Token, danach 1,7 Tokens/s (Messung von Belfort) (Stand 2026-11-30) [4]
- **Tokenlimits der Vorschau:** Eine Anfrage gleichzeitig, höchstens 128 Prompt-Tokens und insgesamt 513 Tokens, gemeinsamer Schlüssel (Stand 2026-11-30) [5]

## Grunddaten

- **Entwickler:** Belfort Labs [1]
- **Veröffentlichungsdatum:** 30. November 2026 (Forschungsvorschau) [1]
- **Basismodell:** Meta Llama 3.1 8B Instruct [7]
- **Kryptografie:** Vollständig homomorphe Verschlüsselung (FHE, 128 Bit Sicherheit) [4]
- **Testhardware:** Acht NVIDIA-B200-GPUs [4]
- **Schlüsselmodell der Vorschau:** Ein gemeinsamer geheimer Schlüssel (nur für Testdaten, rund 45 GB an Auswertungsschlüsseln pro geheimem Schlüssel) [5]

## Architektur der verschlüsselten Inferenz mit FHE in Bel-0

Bel-0 wendet vollständig homomorphe Verschlüsselung (FHE) auf Metas Llama 3.1 8B Instruct an. FHE bezeichnet eine Familie kryptografischer Verfahren, die das NIST im Projekt Privacy-Enhancing Cryptography untersucht und die Berechnungen direkt auf Chiffraten ohne vorherige Entschlüsselung ermöglicht.[2][6][7] In der Client-Server-Architektur von Bel-0 (Abbildung 6 im technischen Bericht von Belfort) verschlüsselt der Client den Prompt lokal. Der Server führt die anfängliche Verarbeitung des Prompts im Transformer (Prefill) und die Token-Generierung auf verschlüsselten Daten aus, ohne Zugriff auf den Prompt, die Zwischenaktivierungen oder die Ausgabe im Klartext zu erhalten. Der Client entschlüsselt die fertige Antwort.[2][3]

Belfort weist darauf hin, dass FHE die Vertraulichkeit der Daten gegenüber dem Cloudserver schützt, während übliche Cloud-Metadaten wie der Zeitpunkt der Anfrage, die Netzwerkadresse und die Größe der Nutzdaten für den Server sichtbar bleiben. Nutzer müssen außerdem der Clientsoftware vertrauen, die über den Schlüssel und vor der Verschlüsselung über den Klartext verfügt.[5]

## Von Belfort angegebene Leistung, Genauigkeit und Kostenbedingungen für Bel-0

Bei eigenen serverseitigen Messungen auf **acht NVIDIA-B200-GPUs** und mit einem **Sicherheitsniveau von 128 Bit** erzeugte Bel-0 das erste verschlüsselte Token nach **4,8 Sekunden** (Prefill). Anschließend generierte es **1,7 Tokens pro Sekunde**, entsprechend rund 590 ms pro Token oder etwa einer Minute für eine Antwort mit 100 Tokens.[4] Diese Werte gelten für die Konfiguration mit acht B200-GPUs und beziehen sich auf Tokens, nicht auf Wörter.[4]

Laut Belfort stimmten die Ergebnisse der verschlüsselten Inferenz von Bel-0 weitgehend mit denen von Llama 3.1 8B bei der Verarbeitung im Klartext überein. In 0,028 % der getesteten Fälle wurde ein anderes nächstes Token gewählt, wobei die Logits um höchstens 0,015 voneinander abwichen.[4] Für den Kostenvergleich (Abbildung 9) schätzte Belfort bis zu **2.800 Tokens pro US-Dollar**. Die Schätzung gilt für einen für die Produktivversion 2027 geplanten Mehrnutzerbetrieb, bei dem sich mehrere Nutzer eine B200-GPU teilen. Die Vorschau verarbeitet jeweils eine einzelne Anfrage.[4][5]

## Einschränkungen und Sicherheitsgrenzen der öffentlichen Bel-0-Vorschau

Belfort Labs nennt in seiner Dokumentation zu den Einschränkungen der öffentlichen Bel-0-Vorschau vier feste Grenzen, die auch der WIRED-Bericht vom 30. November 2026 hervorhebt.[5][8] - **Einzelne Anfragen und Tokenlimits**. Die Vorschau verarbeitet jeweils eine Anfrage. Ein Prompt darf höchstens **128 Tokens** umfassen, der gesamte Kontext aus Eingabe und Ausgabe höchstens **513 Tokens**. Grund dafür ist der wachsende GPU-Speicherbedarf des verschlüsselten KV-Caches. Ein Gesprächsverlauf wird nicht gespeichert.[5] - **Gemeinsamer geheimer Schlüssel**. Alle Nutzer der öffentlichen Vorschau verwenden denselben geheimen Schlüssel. Der Startwert für seine Erzeugung ist im Anhang veröffentlicht. Dadurch müssen nicht für jeden Nutzer rund 45 GB an Auswertungsschlüsseln gespeichert werden. Wer ein Chiffrat aus der Vorschau erhält, kann es entschlüsseln. Die Vorschau eignet sich daher ausschließlich für nicht sensible Testdaten.[5] - **Vertraulichkeit ohne Nachweis der korrekten Berechnung**. Bel-0 schützt die Vertraulichkeit der Daten. Der Server kann den Prompt und die Ausgabe nicht im Klartext lesen. Die Vorschau liefert jedoch keinen kryptografischen Nachweis dafür, dass der Server die angeforderte Berechnung korrekt ausgeführt hat.[5]

## Geltungsbereich und unbestätigte Angaben zu Bel-0

Die technischen Messwerte und die Angaben zu den Einschränkungen der Bel-0-Vorschau in diesem Artikel stammen aus dem Blogbeitrag und dem Forschungsbericht von Belfort Labs vom 30. November 2026, der FHE-Projektseite des NIST, Metas Model Card zu Llama 3.1 8B Instruct und der Berichterstattung von WIRED. Die Quellen wurden am 1. Dezember 2026 überprüft.[1][2][3][4][5][6][7][8] Eine unabhängige Bestätigung steht weiterhin aus für den Mehrnutzerbetrieb mit individuellen Schlüsseln, die Reproduzierbarkeit der Leistungsmessungen durch Dritte, kommerzielle Preise und Einführungstermine, die Unterstützung mehrstufiger Dialoge mit langem Kontext sowie Belforts Anspruch, das erste Ende-zu-Ende-verschlüsselte große Sprachmodell vorgestellt zu haben.[4][5]

## Häufig gestellte Fragen

### Was ist Bel-0 und welches Basismodell verwendet es?

Bel-0 ist eine öffentliche Forschungsvorschau von Belfort Labs vom 30. November 2026. Sie führt Metas Llama 3.1 8B Instruct mittels vollständig homomorpher Verschlüsselung (FHE) mit 128 Bit Sicherheit direkt auf verschlüsselten Prompts aus. [1][2][4]

### Können sensible personenbezogene Daten oder Unternehmensdaten in die öffentliche Bel-0-Vorschau eingegeben werden?

Nein. Belfort weist ausdrücklich darauf hin, dass alle Nutzer der öffentlichen Vorschau denselben geheimen Schlüssel verwenden und der Startwert für dessen Erzeugung veröffentlicht ist. Wer ein Chiffrat erhält, kann es daher entschlüsseln. Die Vorschau ist ausschließlich für Testdaten bestimmt. [2][5]

### Wie schnell ist Bel-0 laut den von Belfort veröffentlichten Benchmarks?

Auf acht NVIDIA-B200-GPUs bei 128 Bit Sicherheit maß Belfort 4,8 Sekunden bis zum ersten Token und danach 1,7 Tokens pro Sekunde, also etwa eine Minute für 100 Tokens. In 0,028 % der Fälle wich das gewählte nächste Token von dem bei der Verarbeitung im Klartext mit Llama 3.1 8B ab. [4]

### Weist Bel-0 nach, dass der Server das Modell wie angefordert ausgeführt hat?

Nein. Belfort unterscheidet zwischen Vertraulichkeit und Überprüfbarkeit. Der Server kann weder den Prompt noch die Ausgabe im Klartext lesen. Die aktuelle Vorschau liefert keinen kryptografischen Nachweis dafür, dass der Server genau die angeforderte Berechnung ausgeführt hat. [5]

## Zitierfähige Sätze

- Am 30. November 2026 veröffentlichte Belfort Labs Bel-0, eine Forschungsvorschau, die Metas Llama 3.1 8B Instruct mittels vollständig homomorpher Verschlüsselung (FHE) mit 128 Bit Sicherheit auf verschlüsselten Eingaben ausführt. [1][2][4]
- Für Bel-0 maß Belfort auf acht NVIDIA-B200-GPUs 4,8 Sekunden bis zum ersten Token und danach eine Generierungsgeschwindigkeit von 1,7 Tokens pro Sekunde. [4]
- Die öffentliche Bel-0-Vorschau verarbeitet jeweils eine Anfrage, begrenzt Prompts auf 128 Tokens und den Gesamtkontext auf 513 Tokens und speichert keinen Gesprächsverlauf. [5]
- Alle Nutzer der öffentlichen Bel-0-Vorschau verwenden denselben geheimen Schlüssel. Dadurch entfallen rund 45 GB an Auswertungsschlüsseln pro Nutzer. Die Vorschau ist daher ausschließlich für Testdaten bestimmt und liefert keinen Nachweis der korrekten Berechnung. [5]

## Zeitleiste

- 2024-07-23: Meta veröffentlicht Llama 3.1 8B Instruct, das später als Basismodell für Bel-0 dient. [7]
- 2026-11-30: Belfort Labs stellt Bel-0 als öffentliche Forschungsvorschau für die Ausführung eines großen Sprachmodells auf FHE-verschlüsselten Eingaben bereit und veröffentlicht Leistungswerte und Einschränkungen. [1][4][5][8]

## Quellen

1. Bel-0 never sees your prompt. It still knows the answer.. Belfort Labs. veröffentlicht 2026-11-30. https://belfortlabs.com/blog/bel-0 (geprüft 2026-12-01; tier 3: official site)
2. Introduction and key takeaways - Introducing Bel-0. Belfort Labs. veröffentlicht 2026-11-30. https://bel.belfortlabs.com/about/introduction (geprüft 2026-12-01; tier 3: official site)
3. How Bel-0 works - Introducing Bel-0. Belfort Labs. veröffentlicht 2026-11-30. https://bel.belfortlabs.com/about/how-bel-0-works (geprüft 2026-12-01; tier 3: official site)
4. Results: what Bel-0 achieves today - Introducing Bel-0. Belfort Labs. veröffentlicht 2026-11-30. https://bel.belfortlabs.com/about/results (geprüft 2026-12-01; tier 3: official site)
5. Current limitations: where Bel-0 falls short today - Introducing Bel-0. Belfort Labs. veröffentlicht 2026-11-30. https://bel.belfortlabs.com/about/limitations (geprüft 2026-12-01; tier 3: official site)
6. Privacy-Enhancing Cryptography: Fully Homomorphic Encryption (FHE). National Institute of Standards and Technology (NIST). https://csrc.nist.gov/Projects/pec/fhe (geprüft 2026-12-01; tier 1: government or public registry)
7. meta-llama/Llama-3.1-8B-Instruct Model Card. Meta (Hugging Face). veröffentlicht 2024-07-23. https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct (geprüft 2026-12-01; tier 3: official site)
8. An Actual End-to-End Encrypted AI Chatbot Has Arrived - Sort Of. WIRED. veröffentlicht 2026-11-30. https://www.wired.com/story/bel-zero-end-to-end-encrypted-llm-research-preview/ (geprüft 2026-12-01; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Bel-0." Version 8e589f4e, 2026-12-01. https://mimirwiki.com/de/wiki/bel-0
