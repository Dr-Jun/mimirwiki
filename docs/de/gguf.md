---
title: "GGUF (GGML Universal File)"
subtitle: "Binäres Modellformat in einer einzigen Datei, das quantisierte Tensoren und Inferenzmetadaten für GGML-basierte Laufzeitumgebungen wie llama.cpp speichert"
canonical_url: https://mimirwiki.com/de/wiki/gguf
language: de
page_class: concept
revision_sha256: 92079268c15ff380c319288a8fbf0d068c55d245c9548e892211a4622d8bf8f5
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/gguf.md
  txt: https://mimirwiki.com/de/wiki/gguf.txt
  json: https://mimirwiki.com/de/wiki/gguf.json
  jsonld: https://mimirwiki.com/de/wiki/gguf.jsonld
translations:
  en: https://mimirwiki.com/wiki/gguf
  ko: https://mimirwiki.com/ko/wiki/gguf
  ja: https://mimirwiki.com/ja/wiki/gguf
  zh: https://mimirwiki.com/zh/wiki/gguf
  es: https://mimirwiki.com/es/wiki/gguf
  fr: https://mimirwiki.com/fr/wiki/gguf
  pt: https://mimirwiki.com/pt/wiki/gguf
  ru: https://mimirwiki.com/ru/wiki/gguf
  it: https://mimirwiki.com/it/wiki/gguf
  hi: https://mimirwiki.com/hi/wiki/gguf
  ar: https://mimirwiki.com/ar/wiki/gguf
---

# GGUF (GGML Universal File)

> GGUF (GGML Universal File) ist ein binäres Format in einer einzigen Datei, das Modelltensoren und Inferenzmetadaten für GGML-basierte Laufzeitumgebungen wie llama.cpp speichert. Am 27. November 2026 berichtete Malspark über fünf schädliche GGUF-Repositories auf Hugging Face mit insgesamt 2.428 erfassten Downloads zum Zeitpunkt der Prüfung. Plattform-Downloadzähler können jedoch Abrufe mehrerer Dateien doppelt zählen, und die tatsächliche Zahl der Infektionen ist nicht bestätigt.

GGUF (GGML Universal File) ist ein binäres Format in einer einzigen Datei, das vom GGML-Projekt entwickelt wurde. Es speichert Tensoren neuronaler Netze zusammen mit allen Schlüssel-Wert-Metadaten, die für die lokale Inferenz in Laufzeitumgebungen wie llama.cpp erforderlich sind. GGUF ersetzt frühere GGML-Formate durch einen erweiterbaren Header, einen Metadatenabschnitt und ein ausgerichtetes Layout der Tensordaten und wird auf Plattformen wie dem Hugging Face Hub weit verbreitet. Am 27. November 2026 berichtete die Sicherheitsforschungsplattform Malspark, dass sie Hugging Face geprüft und fünf schädliche GGUF-Repositories mit insgesamt 2.428 erfassten Downloads zum Zeitpunkt des Berichts identifiziert habe. Dies verdeutlicht den Unterschied zwischen der Sicherheit des Dateiformats und dem Vertrauen in den Verteiler.

**Auch bekannt als:** GGUF, GGML Universal File, GGUF-Modelldateiformat

## Wichtige Fakten

- **Formataufbau:** Einzelne Binärdatei mit Header, erweiterbaren Schlüssel-Wert-Metadaten, Tensorinformationen und Tensordaten (Stand 2026-11-29) [1]
- **Hauptanwendung im Ökosystem:** Lokale Inferenz quantisierter LLMs (z. B. llama.cpp) und Anzeige von GGUF-Modellmetadaten auf dem Hugging Face Hub (Stand 2026-11-29) [2]
- **Malspark-Scanbericht vom 27. November 2026:** 5 schädliche GGUF-Repositories auf Hugging Face mit 2.428 kombinierten Downloads zum Zeitpunkt des Berichts (Stand 2026-11-27) [7]
- **Einschränkung des Download-Zählers:** Download-Zahlen auf Hugging Face können doppelt gezählt werden, wenn mehrere GGUF-Dateien gemeinsam abgerufen werden; tatsächliche Infektionen sind nicht bestätigt (Stand 2026-11-29) [3]

## Grunddaten

- **Vollständiger Name:** GGML Universal File (GGUF) [1]
- **Ursprung / Betreuer:** GGML-Projekt (ggml-org) [1]
- **Dateityp:** Eigenständiges binäres Format für Modelle und Metadaten [1]
- **Kernabschnitte:** Header, Schlüssel-Wert-Metadaten (einschließlich Chat-Vorlagen), Tensorinformationen, Tensordaten [1]
- **Verteilungsplattformen:** Hugging Face Hub und lokale Modell-Repositories [2]
- **Sicherheitskontext (Nov. 2026):** Malspark meldete 5 schädliche Repositories (2.428 Downloads zum Zeitpunkt des Scans); tatsächliche Infektionszahl nicht verifiziert [7]

## Wie sich die Dateistruktur von GGUF vom Vertrauen in den Modellverteiler unterscheidet

Die GGML-Spezifikation definiert GGUF als eigenständiges binäres Layout aus einem Dateiheader, Schlüssel-Wert-Metadatenpaaren (einschließlich Tokenizer-Definitionen und Chat-Vorlagen), Tensor-Deskriptoren und rohen Tensordaten.[1] Der Hugging Face Hub analysiert und zeigt diese Metadaten für GGUF-Repositories nativ an.[2] Da GGUF nicht auf die beliebige Codeausführung durch Python-Pickle-Deserialisierung angewiesen ist, gehen Nutzer mitunter davon aus, dass GGUF-Dateien automatisch sicher sind. Eigenschaften des Dateiformats und die Vertrauenswürdigkeit des Hochladenden sind jedoch getrennte Sicherheitsebenen.[4][6][7]

| Sicherheitsebene | Was sie abdeckt | Einschränkungen und Risiken |
| --- | --- | --- |
| Dateiformat (GGUF vs. Pickle) | GGUF speichert Tensoren und strukturierte Metadaten ohne Ausführung von Python-Pickle-Bytecode | Metadatenfelder wie `tokenizer.chat_template` und nicht geparste Restbytes nach den Tensordaten können weiterhin missbraucht werden[1][6][7] |
| Plattform-Scanning | Hugging Face führt automatisierte Malware- und Pickle-Scanner über gehostete Repositories aus | Automatisierte Scans haben definierte Erkennungsbereiche und können bösartige Uploads nicht vollständig ausschließen[4][5] |
| Vertrauen in Verteiler und Laufzeit | Überprüfung der Identität des Repository-Herausgebers, Prüfung von Vorlagen und Beschränkung der Ausführungsrechte von Agenten und Shell | Das Kopieren generierter Shell-Befehle oder der Betrieb nicht isolierter Coding-Agenten kann vom Angreifer eingeschleuste Anweisungen ausführen[4][7] |

## Malspark-Untersuchung vom 27. November 2026 und Grenzen der Download-Zählung

Am 27. November 2026 veröffentlichte die Sicherheitsforschungsplattform Malspark Ergebnisse einer Prüfung von GGUF-Repositories auf Hugging Face. Berichtet wurden fünf schädliche Repositories, die zwei Konten zugeordnet waren und zum Berichtsdatum insgesamt 2.428 Downloads erreicht hatten.[7] Laut dem Bericht kombinierten die Repositories manipulierte Jinja2-`tokenizer.chat_template`-Metadaten, die die Modellausgabe oder Toolaufrufe von Coding-Agenten in Richtung Shell-Befehle lenken, mit zusätzlichen Nutzlasten, die nach der letzten Tensorgrenze angehängt waren und von Standard-Laufzeitumgebungen ignoriert werden.[7]

Entscheidend ist, dass die Zahl 2.428 eine zum Zeitpunkt der Untersuchung erfasste Download-Summe der Plattform ist und keine verifizierte Zahl kompromittierter Rechner.[3][7] In der offiziellen Dokumentation zu den Download-Statistiken von Hugging Face wird ausdrücklich darauf hingewiesen, dass das Abrufen mehrerer GGUF-Dateien aus einem Repository zu einer dateiweisen Zählung und damit im Vergleich zu eindeutigen Nutzern zu einer Überzählung führen kann.[3]

## Umfang des Plattform-Scannings und Überprüfungspraktiken für Nutzer

Hugging Face dokumentiert getrennte Sicherheitsebenen, darunter Malware-Scanning und Pickle-Scanning im Hub. Gleichzeitig betont die Plattform, dass Nutzer weiterhin die Herkunft des Modells prüfen, Herausgeberkonten kontrollieren und die Ausführungsrechte in ihrer lokalen Laufzeitumgebung verstehen sollten.[4][5][6] Das Prüfen eingebetteter Chat-Vorlagen und das Isolieren der Shell-Berechtigungen lokaler Agenten verringert das Risiko auch dann, wenn ein Modell ein Nicht-Pickle-Binärformat wie GGUF verwendet.[4][7]

## Unbestätigtes Ausmaß der Infektionen im November 2026

Stand 29. November 2026 sind die tatsächliche Zahl infizierter Geräte, der vollständige Umfang der Weitergabe oder Spiegelung der fünf gemeldeten Repositories durch Dritte sowie die genauen Auswirkungen auf verschiedene lokale Inferenzclients weiterhin nicht bestätigt.[3][7]

## Häufig gestellte Fragen

### Was ist das GGUF-Dateiformat?

GGUF (GGML Universal File) ist ein vom GGML-Projekt definiertes binäres Format in einer einzigen Datei. Es bündelt Modellgewichte (Tensoren) mit Inferenzmetadaten wie Tokenizern und Chat-Vorlagen für Laufzeitumgebungen wie llama.cpp. [1][2]

### Warum garantiert das GGUF-Format nicht automatisch, dass ein Modell sicher ist?

Auch wenn GGUF auf die Pickle-Deserialisierung in Python verzichtet, können nicht vertrauenswürdige Hochladende Metadatenfelder wie Chat-Vorlagen missbrauchen oder verborgene Nutzlasten nach den Tensorgrenzen anhängen. Deshalb sind das Vertrauen in den Herausgeber und die Ausführungsrechte der Laufzeitumgebung entscheidend. [4][6][7]

### Bedeutet die Zahl von 2.428 Downloads im Malspark-Bericht vom November 2026, dass 2.428 Nutzer infiziert wurden?

Nein. Die Zahl 2.428 ist die kombinierte Download-Summe der Repositories zum Zeitpunkt des Malspark-Berichts vom 27. November 2026. Laut der Dokumentation von Hugging Face können Downloads mehrerer GGUF-Dateien Zählungen doppelt erfassen, und die tatsächlichen Infektionszahlen sind nicht bestätigt. [3][7]

### Welche Sicherheitsprüfungen dokumentiert Hugging Face für gehostete Modelle?

Hugging Face dokumentiert Sicherheitsverfahren im Hub, darunter Malware-Scanning und Pickle-Scanning, sowie Hinweise für Nutzer, die Herkunft der Repositories und die Berechtigungen der Laufzeitumgebung zu überprüfen. [4][5][6]

## Zitierfähige Sätze

- Die GGML-GGUF-Spezifikation definiert eine einzelne Binärdatei mit Header, Schlüssel-Wert-Metadaten, Tensor-Deskriptoren und Tensordaten für die lokale Inferenz. [1][2]
- Am 27. November 2026 meldete Malspark fünf schädliche GGUF-Repositories auf Hugging Face mit zum Berichtszeitpunkt insgesamt 2.428 Downloads, die Chat-Vorlagen-Metadaten missbrauchen und Daten jenseits der Tensorgrenzen anhängen. [7]
- Die Dokumentation von Hugging Face zu den Download-Statistiken erklärt, dass das Herunterladen mehrerer GGUF-Dateien zu doppelten dateiweisen Zählungen führen kann, sodass Download-Summen nicht gleich der Zahl eindeutiger infizierter Nutzer sind. [3]
- Stand 29. November 2026 sind die tatsächlichen Infektionszahlen, der vollständige Umfang der Weitergabe und die Auswirkungen über verschiedene Laufzeitumgebungen hinweg weiterhin nicht bestätigt. [3][7]

## Zeitleiste

- 2026-11-27: Malspark veröffentlicht eine Untersuchung, die fünf schädliche GGUF-Repositories auf Hugging Face mit 2.428 zum Zeitpunkt der Prüfung erfassten kombinierten Downloads meldet. [7]

## Quellen

1. GGUF Format Specification (ggml-org/ggml). GGML Project. https://raw.githubusercontent.com/ggml-org/ggml/master/docs/gguf.md (geprüft 2026-11-29; tier 3: official site)
2. GGUF on the Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/gguf (geprüft 2026-11-29; tier 3: official site)
3. Models Download Stats. Hugging Face. https://huggingface.co/docs/hub/models-download-stats (geprüft 2026-11-29; tier 3: official site)
4. Hub Security Overview. Hugging Face. https://huggingface.co/docs/hub/security (geprüft 2026-11-29; tier 3: official site)
5. Malware Scanning on Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/security-malware (geprüft 2026-11-29; tier 3: official site)
6. Pickle Scanning on Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/security-pickle (geprüft 2026-11-29; tier 3: official site)
7. GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400+ Victims. Malspark. veröffentlicht 2026-11-27. https://malspark.com/blog/malicious-gguf-models-hugging-face/ (geprüft 2026-11-29; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "GGUF (GGML Universal File)." Version 92079268, 2026-11-29. https://mimirwiki.com/de/wiki/gguf
