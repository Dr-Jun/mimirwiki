---
title: "Mistral Crash Dynamics (Crashtral)"
subtitle: "Physik-Grundlagenmodell von Mistral AI zur Simulation von Frontalaufprallen auf Gesamtfahrzeugebene"
canonical_url: https://mimirwiki.com/de/wiki/mistral-crashtral
language: de
page_class: entity
revision_sha256: 2f90bdfb3f9365c674ec9886715117a7f5ad8b0abb57be67be9c5ba57b757111
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/de/wiki/mistral-crashtral.md
  txt: https://mimirwiki.com/de/wiki/mistral-crashtral.txt
  json: https://mimirwiki.com/de/wiki/mistral-crashtral.json
  jsonld: https://mimirwiki.com/de/wiki/mistral-crashtral.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-crashtral
  ko: https://mimirwiki.com/ko/wiki/mistral-crashtral
  ja: https://mimirwiki.com/ja/wiki/mistral-crashtral
  zh: https://mimirwiki.com/zh/wiki/mistral-crashtral
  es: https://mimirwiki.com/es/wiki/mistral-crashtral
  fr: https://mimirwiki.com/fr/wiki/mistral-crashtral
  pt: https://mimirwiki.com/pt/wiki/mistral-crashtral
  ru: https://mimirwiki.com/ru/wiki/mistral-crashtral
  it: https://mimirwiki.com/it/wiki/mistral-crashtral
  hi: https://mimirwiki.com/hi/wiki/mistral-crashtral
  ar: https://mimirwiki.com/ar/wiki/mistral-crashtral
---

# Mistral Crash Dynamics (Crashtral)

> Mistral Crash Dynamics (Crashtral) ist das erste Physik-Grundlagenmodell von Mistral AI und gehört wie Timestral und Clipstral zur spezialisierten Modellfamilie Forged. Es wurde am 3. Dezember 2026 als frühe Vorschau mit einer begleitenden arXiv-Arbeit (2612.04257v1) angekündigt. Bei einem Frontalaufprall sagt Crashtral den zeitlichen Verlauf der Verformung der gesamten Fahrzeugstruktur in Sekunden voraus. Das Modell überträgt die erlernte Aufprallphysik auf andere Fahrzeuge. Die Modellgewichte sollen im Januar 2027 auf Hugging Face veröffentlicht werden.

Mistral Crash Dynamics (Crashtral) ist das erste Physik-Grundlagenmodell von Mistral AI. Es sagt in Frontalaufprallsimulationen die Verformung der gesamten Fahrzeugstruktur voraus.

**Auch bekannt als:** Crashtral, Mistral Crash Dynamics, mistral-crash-dynamics-1.5b

## Wichtige Fakten

- **Entwickler:** Mistral AI [2]
- **Modellfamilie:** Forged-Modelle von Mistral [2]
- **Ankündigungsdatum:** 3. Dezember 2026 (frühe Vorschau) [2]
- **Forschungsarbeit:** arXiv:2612.04257v1 (2. Dezember 2026) [5]
- **Architektur:** Armadillo-Transformer mit mehreren Skalen [5]
- **Veröffentlichung der Modellgewichte:** Für Januar 2027 auf Hugging Face geplant [2]

## Grunddaten

- **Kategorie:** Physik-Grundlagenmodell [2]
- **Angegebene Modellgröße:** 1,5 Milliarden Parameter (Angabe zur Vorschauversion) [3]
- **Hauptaufgabe:** Vorhersage der Verformung der gesamten Fahrzeugstruktur bei einem Frontalaufprall [2]
- **Trainingsgrundlage:** Aufprallsimulationen mittels Finite-Elemente-Analyse (FEA) [5]
- **Effizienz der Anpassung:** Um den Faktor 6,8 bis 27 geringerer Simulationsbedarf für neue Fahrzeuge [5]
- **Zertifizierungsstatus:** Vorschau für Forschung und Entwicklung ohne Status als behördliches Prüfverfahren [6]

## Überblick und Einordnung in die Forged-Modellfamilie

Mistral Crash Dynamics (Crashtral) ist das erste Physik-Grundlagenmodell von Mistral AI. Das Unternehmen stellte es am 3. Dezember 2026 als Teil seiner spezialisierten Modellfamilie Forged vor, zu der auch Timestral und Clipstral gehören.[1][2] Mistral AI richtete das Modell an Entwicklungsteams in der Automobilbranche und anderen Industriezweigen, die mit souveränen KI-Systemen das physikalische Verhalten ihrer Produkte modellieren und dabei ihr geistiges Eigentum schützen wollen.[2]

Crashtral wurde als frühe Vorschau angekündigt. Modellverzeichnisse führen es mit 1,5 Milliarden Parametern. Das Modell sagt in Sekunden voraus, wie sich die gesamte Fahrzeugstruktur bei einem Frontalaufprall im Zeitverlauf verformt. Herkömmliche numerische Löser benötigen dafür Stunden.[2][3][4] Laut Mistral AI sollen die Modellgewichte im Januar 2027 auf Hugging Face veröffentlicht werden.[2]

## Armadillo-Architektur und Generalisierung bei Finite-Elemente-Simulationen

In der am 2. Dezember 2026 veröffentlichten Facharbeit „Crashtral: A Foundation Model for Full-Vehicle Crash Simulation“ (arXiv:2612.04257v1) beschreiben Forschende von Mistral die Armadillo-Architektur. Der Transformer arbeitet auf mehreren Skalen mit geodätischen Teilbereichen, die aus Elementen des Fahrzeugnetzes, Bauteilen und Verbindungselementen gebildet und als Tokens codiert werden.[5]

Das Modell wurde mit Finite-Elemente-Aufprallsimulationen (FEA) ganzer Fahrzeuge trainiert. Es zeigt Skalierungsgesetze über verschiedene Fahrzeuggeometrien hinweg und überträgt die erlernte Aufprallphysik auf Fahrzeuge, die im Training nicht vorkamen.[2][5] Laut der Facharbeit sinkt die Zahl der für die Feinabstimmung auf neue Fahrzeugentwürfe benötigten Simulationen um den Faktor 6,8 bis 27. Das Modell unterstützt für die Bewertung der Crashsicherheit relevante Größen wie den Beschleunigungsverlauf beim Aufprall (Crashpuls) und die Intrusion in den Fahrgastraum.[5]

## Einordnung gegenüber physischen Crashtests und offene Fragen

Crashtral ist für Simulationen in frühen Entwicklungsphasen vorgesehen. Für die Sicherheitsbewertung realer Fahrzeuge und den Nachweis der Einhaltung regulatorischer Vorgaben bleiben standardisierte physische Crashtests maßgeblich, etwa die Frontalaufpralltests des Insurance Institute for Highway Safety (IIHS), zu denen Prüfungen mit moderater Überdeckung gehören.[6][7] Die IIHS-Prüfprotokolle dienen als Hintergrundquellen für Frontalaufpralltests. Eine offizielle Validierung oder Zertifizierung von Crashtral durch diese Protokolle liegt nicht vor.[6][7]

Stand 4. Dezember 2026 waren weder die Modellgewichte noch die genaue Softwarelizenz, die kommerziellen Nutzungsbedingungen oder unabhängige technische Vergleichstests von Dritten veröffentlicht.[2][3]

## Einsatz in Unternehmen und geplante Veröffentlichung der Modellgewichte im Januar 2027

Mistral AI stellte Crashtral in den Zusammenhang seiner Unternehmensinitiative Mistral Forge. Nach Angaben des Unternehmens arbeiteten 2026 zehn führende Industrieunternehmen aus der Automobilindustrie, der Luft- und Raumfahrt, der Halbleiterindustrie und der Fertigung mit Mistral an souveräner KI für die technische Entwicklung. Darunter waren fünf der zehn führenden Industrieunternehmen Europas.[1][2]

Mit der für Januar 2027 geplanten Veröffentlichung der Modellgewichte auf Hugging Face will Mistral Entwicklungsteams ermöglichen, Modelle für Aufprallsimulationen ganzer Fahrzeuge anhand firmeneigener Fahrzeuggeometrien zu testen und feinabzustimmen, ohne interne CAD- oder FEA-Datensätze an externe Cloud-Dienste weiterzugeben.[2]

## Häufig gestellte Fragen

### Was macht Mistral Crash Dynamics (Crashtral)?

Crashtral ist ein Physik-Grundlagenmodell, das in Sekunden den zeitlichen Verlauf der Verformung der gesamten Fahrzeugstruktur bei einem Frontalaufprall vorhersagt. Es wurde mit Daten aus Aufprallsimulationen mittels Finite-Elemente-Analyse (FEA) trainiert. [2][5]

### Wann werden die Modellgewichte von Crashtral öffentlich verfügbar sein?

Mistral AI kündigte am 3. Dezember 2026 an, dass Crashtral als frühe Vorschau vorliegt und die Modellgewichte im Januar 2027 auf Hugging Face veröffentlicht werden sollen. [2]

### Ersetzt Crashtral physische Crashtests, wie sie für die Sicherheitsbewertungen des IIHS durchgeführt werden?

Nein. Crashtral ist eine Vorschau eines Simulationsmodells, das die Fahrzeugentwicklung beschleunigen soll. Standardisierte physische Crashtests wie die Frontalaufpralltests des IIHS bleiben der Maßstab für die Sicherheitsbewertung realer Fahrzeuge. [6][7]

### Welche neuronale Architektur verwendet Crashtral?

Laut arXiv:2612.04257v1 verwendet Crashtral die Armadillo-Architektur. Dieser Transformer arbeitet auf mehreren Skalen mit geodätischen Teilbereichen, die aus Elementen des Fahrzeugnetzes, Bauteilen und Verbindungselementen gebildet und als Tokens codiert werden. [5]

## Zitierfähige Sätze

- Mistral AI kündigte Mistral Crash Dynamics (Crashtral) am 3. Dezember 2026 als sein erstes Physik-Grundlagenmodell in der Modellfamilie Forged an. Die Veröffentlichung der Modellgewichte auf Hugging Face ist für Januar 2027 geplant. [1][2][4]
- Crashtral nutzt die Armadillo-Transformer-Architektur, die auf mehreren Skalen mit geodätischen Teilbereichen arbeitet. Das Modell wurde mit FEA-Aufprallsimulationen trainiert und benötigt bei der Feinabstimmung auf neue Fahrzeuge um den Faktor 6,8 bis 27 weniger Simulationen. [5]
- Stand 4. Dezember 2026 lag Crashtral als frühe Vorschau vor. Die Modellgewichte und die endgültigen Lizenzbedingungen waren noch unveröffentlicht. Eine Zertifizierung als Ersatz für physische Sicherheitstests wie die Frontalaufpralltests des IIHS lag nicht vor. [2][3][6][7]
- Mistral AI berichtete, dass 2026 zehn führende Industrieunternehmen aus der Automobilindustrie, der Luft- und Raumfahrt, der Halbleiterindustrie und der Fertigung mit Mistral an souveräner KI für die technische Entwicklung arbeiteten. [2]

## Zeitleiste

- 2026-12-02: Forschende von Mistral veröffentlichen „Crashtral: A Foundation Model for Full-Vehicle Crash Simulation“ auf arXiv (2612.04257v1). [5]
- 2026-12-03: Mistral AI kündigt Mistral Crash Dynamics (Crashtral) als frühe Vorschau in seiner Forged-Modellfamilie an. [1][2]
- 2027-01: Geplante Veröffentlichung der Modellgewichte von Crashtral auf Hugging Face. [2]

## Quellen

1. Mistral Forge - Build AI Models That Know Your Enterprise. Mistral AI. veröffentlicht 2026-12-03. https://mistral.ai/products/forge/ (geprüft 2026-12-04; tier 3: official site)
2. Mistral Crash Dynamics (Crashtral): Physics Foundation Model. Mistral AI. veröffentlicht 2026-12-03. https://mistral.ai/news/mistral-crash-dynamics/ (geprüft 2026-12-04; tier 3: official site)
3. Mistral Crash Dynamics (Crashtral) Specifications. LLM Reference. veröffentlicht 2026-12-03. https://www.llmreference.com/model/mistral-crash-dynamics-1.5b (geprüft 2026-12-04; tier 2: academic or news)
4. Introducing Mistral Crash Dynamics. Mistral AI (YouTube). veröffentlicht 2026-12-03. https://www.youtube.com/watch?v=mx3PYbXOKj8 (geprüft 2026-12-04; tier 3: official site)
5. Crashtral: A Foundation Model for Full-Vehicle Crash Simulation. arXiv. veröffentlicht 2026-12-02. https://arxiv.org/html/2612.04257v1 (geprüft 2026-12-04; tier 2: academic or news)
6. About Our Tests (Background Reference on Real-World Crash Testing). Insurance Institute for Highway Safety (IIHS). veröffentlicht 2026-01-01. https://www.iihs.org/ratings/about-our-tests (geprüft 2026-12-04; tier 2: academic or news)
7. Moderate Overlap Front Test (Background Reference on Frontal Impact Testing). Insurance Institute for Highway Safety (IIHS). veröffentlicht 2026-01-01. https://www.iihs.org/ratings/about-our-tests/moderate-overlap-front (geprüft 2026-12-04; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Mistral Crash Dynamics (Crashtral)." Version 2f90bdfb, 2026-12-04. https://mimirwiki.com/de/wiki/mistral-crashtral
