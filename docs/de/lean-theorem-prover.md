---
title: "Lean (Theorembeweiser)"
subtitle: "Quelloffene funktionale Programmiersprache und interaktiver Beweisassistent (Lean 4)"
canonical_url: https://mimirwiki.com/de/wiki/lean-theorem-prover
language: de
page_class: entity
revision_sha256: 350b58ab4eaa53376889cf6abf2adec23f978a97493c31229a5e45b7c99e0694
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/de/wiki/lean-theorem-prover.md
  txt: https://mimirwiki.com/de/wiki/lean-theorem-prover.txt
  json: https://mimirwiki.com/de/wiki/lean-theorem-prover.json
  jsonld: https://mimirwiki.com/de/wiki/lean-theorem-prover.jsonld
translations:
  en: https://mimirwiki.com/wiki/lean-theorem-prover
  ko: https://mimirwiki.com/ko/wiki/lean-theorem-prover
  ja: https://mimirwiki.com/ja/wiki/lean-theorem-prover
  zh: https://mimirwiki.com/zh/wiki/lean-theorem-prover
  es: https://mimirwiki.com/es/wiki/lean-theorem-prover
  fr: https://mimirwiki.com/fr/wiki/lean-theorem-prover
  pt: https://mimirwiki.com/pt/wiki/lean-theorem-prover
  ru: https://mimirwiki.com/ru/wiki/lean-theorem-prover
  it: https://mimirwiki.com/it/wiki/lean-theorem-prover
  hi: https://mimirwiki.com/hi/wiki/lean-theorem-prover
  ar: https://mimirwiki.com/ar/wiki/lean-theorem-prover
---

# Lean (Theorembeweiser)

> Lean (Lean 4) ist eine quelloffene Programmiersprache und ein Beweisassistent unter der Apache-2.0-Lizenz, unterstützt von der Lean Focused Research Organization. Stand 2026-11-24 ist die neueste stabile Version v4.36.0 (2026-11-16); v4.37.0-rc1 (2026-11-18) ist ein Release Candidate. Am 2026-11-23 veröffentlichte Google DeepMind eine Lean-4-Bibliothek zur Verifikation von Quantenprogrammen samt Spezifikationen und Beweisen als Open Source.

Lean ist eine quelloffene Programmiersprache und ein interaktiver Beweisassistent, der für das Schreiben formal verifizierter mathematischer Beweise und Software entwickelt wurde. Das Repository wird unter der Apache-2.0-Lizenz veröffentlicht, und die Entwicklung wird von der Lean Focused Research Organization unterstützt. Lean 4 erschien am 2023-09-08 mit seiner ersten offiziellen Version (v4.0.0). Stand 2026-11-24 ist die neueste stabile Version Lean 4.36.0 (veröffentlicht am 2026-11-16). Lean 4.37.0-rc1 wurde am 2026-11-18 als Vorabversion (Release Candidate) veröffentlicht, gefolgt von einer passenden Mathlib-Vorabversion am 2026-11-19 und der öffentlichen Veröffentlichung von Verifikationsmaterialien für Quantenprogramme in Lean 4 durch Google DeepMind am 2026-11-23.

**Auch bekannt als:** Lean 4, Lean-Theorembeweiser, Programmiersprache Lean

## Wichtige Fakten

- **Neueste stabile Version:** v4.36.0 (2026-11-16) (Stand 2026-11-24) [5]
- **Aktueller Release Candidate:** v4.37.0-rc1 (2026-11-18, Vorabversion) (Stand 2026-11-24) [6]
- **Erste offizielle Version von Lean 4:** v4.0.0 (2023-09-08) [4]
- **Lizenz:** Apache-2.0 [3]

## Grunddaten

- **Typ:** Programmiersprache und interaktiver Beweisassistent [1]
- **Unterstützende Organisation:** Lean Focused Research Organization (Lean FRO) [2]
- **Lizenz:** Apache-2.0 [3]
- **Erste offizielle Version von Lean 4:** v4.0.0 (2023-09-08) [4]
- **Neueste stabile Version:** v4.36.0 (2026-11-16) (Stand 2026-11-24) [5]
- **Neueste Vorabversion:** v4.37.0-rc1 (2026-11-18) (Stand 2026-11-24) [6]
- **Wichtigste mathematische Bibliothek:** Mathlib (mathlib4) [4]
- **Quellcode-Repository:** github.com/leanprover/lean4 [3]
- **Offizielle Website:** lean-lang.org [1]

## Überblick und Organisation von Lean

Lean ist eine quelloffene Programmiersprache und ein Beweisassistent, mit dem Nutzer formale mathematische Beweise und verifizierte Software schreiben können.[1][3] Das Repository von Lean 4 wird unter der Apache-2.0-Lizenz veröffentlicht, und die Lean Focused Research Organization (Lean FRO) erklärt, dass sie das Wachstum von Lean unterstützt.[2][3]

Die Lean FRO gibt als Mission an, die kritischen Systeme und Fähigkeiten von Lean voranzubringen. Zu ihren Schwerpunkten zählen Skalierbarkeit, Benutzerfreundlichkeit, Beweisautomatisierung, Dokumentation, eine vielfältige Community sowie die Unterstützung von KI-Forschung und verifizierter Codesynthese.[2] Zu den eingebauten Automatisierungswerkzeugen, die die offizielle Lean-Website hervorhebt, gehören die Taktik `grind` für Induktion, algebraisches Schließen und SMT-ähnliches Schließen sowie `bv_decide` zur Entscheidung von Bitvektor-Gleichungen.[1] In den Versionshinweisen zu Lean 4.0.0 wird Mathlib als wichtigste mathematische Bibliothek von Lean (`mathlib4`) beschrieben. Projekte werden mit dem Build-Werkzeug `lake` und dem Toolchain-Manager `elan` verwaltet.[4][9]

## Versionshistorie von Lean 4 und Versionen im November 2026

Lean 4 erreichte seine erste offizielle Version `v4.0.0` am 2023-09-08. Damals kündigten die Entwickler an, ungefähr monatlich neue Nebenversionen zu veröffentlichen.[4]

| Version | Typ | Veröffentlichungsdatum | Anmerkungen |
| --- | --- | --- | --- |
| v4.0.0 | Stabil | 2023-09-08 | Erste offizielle Version von Lean 4 |
| v4.36.0 | Stabil (neueste Version Stand 2026-11-24) | 2026-11-16 | Neuestes stabiles Release-Tag auf GitHub |
| v4.37.0-rc1 | Release Candidate (Vorabversion) | 2026-11-18 | 370 übernommene Änderungen; vor der finalen Veröffentlichung noch änderbar |

Stand 2026-11-24 ist `v4.36.0` (veröffentlicht am 2026-11-16) die neueste stabile Version von Lean 4.[5] Am 2026-11-18 veröffentlichte das Projekt `v4.37.0-rc1`, ausdrücklich als Release Candidate und nicht als finale Version gekennzeichnet.[6] Die Versionshinweise verzeichnen 370 übernommene Änderungen, darunter 71 neue Funktionen, 159 Fehlerbehebungen, 108 Leistungsverbesserungen, 7 Refactorings, 4 Verbesserungen der Testsuite, 1 Verbesserung der Dokumentation und 20 sonstige Änderungen. Eine davon fügt die Option `shiftLeft.threshold` (Standardwert 65536) hinzu.[6] Am 2026-11-19 markierte `leanprover-community/mathlib4` die Vorabversion `v4.37.0-rc1`, um seine Toolchain auf den Release Candidate umzustellen.[7]

## Lean in der formalen Verifikation und die DeepMind-Veröffentlichung vom November 2026

Die Lean FRO nennt formale Mathematik sowie die Verifikation von Software und Hardware unter den Bereichen, in denen Lean eingesetzt wird.[1][2] Am 2026-11-23 kündigte Google DeepMind die öffentliche Veröffentlichung von Verifikationsmaterialien auf GitHub an. Diese betreffen Quantenprogramme, die von Agententeams auf Basis von [Google Gemini](https://mimirwiki.com/de/wiki/google-gemini) (Gemini 4) erzeugt und in Lean 4 geprüft wurden.[8][9]

Das quelloffene Repository (`google-deepmind/formal-quantum-computation`, Apache-2.0-Lizenz) basiert auf der Quanten-Hoare-Logik mit klassischen Variablen und hängt von `Mathlib4` sowie `QuantumInfo` (Teil von `Physlib`) ab.[9] Es gliedert sich in drei Teile: die Kernbibliothek `QuantumComputation` (Schaltkreise, Gatter, Register, Quanten-Hoare-Logik und Ressourcenzählung), `QuantumComputationSpecs` (formale Problemspezifikationen und Benchmark-Aufgaben) und einen Branch `discoveries`, der die berichteten Programme und Lean-Beweise enthält.[9][12]

Die zugrunde liegende Forschungsarbeit (`arXiv:2611.09822v3`) wurde erstmals am 2026-11-06 eingereicht und am 2026-11-16 überarbeitet. Das Ereignis vom 2026-11-23 war die öffentliche Veröffentlichung der Lean-Bibliothek, der Spezifikationen und der Beweise, über die am selben Tag The Next Web und QubitWire berichteten.[8][10][11][12] Sowohl DeepMind als auch QubitWire weisen darauf hin, dass die berichteten Ressourcenreduktionen (etwa eine 11,8-fache Verringerung einer kombinierten Metrik aus Qubit- und Operationskosten sowie 4.338 statt 5.650 fehlerkorrigierte Qubits für eine Berechnung zur Trägheitsfusion) mathematisch gegen formale Spezifikationen und Kostenmodelle verifiziert, nicht aber an physischer Quantenhardware gemessen wurden. Das Repository führt außerdem die explizite Kostenberechnung für klassische Berechnung und Kontrollfluss als geplante künftige Arbeit auf.[8][9][12]

## Geltungsbereich und Grenzen der Verifikation in Lean

Wie unabhängige Berichterstattung über die Veröffentlichung des DeepMind-Repositorys festhält, bestätigt ein maschinell geprüfter Lean-Beweis lediglich, dass ein Programm seine formale Spezifikation unter den modellierten Kostenannahmen erfüllt. Er belegt jedoch nicht von selbst, dass diese Spezifikationen oder Kostenmodelle jeden physischen Hardware-Engpass abbilden, und auch nicht, dass externe Parteien die Ergebnisse unabhängig reproduziert haben.[12]

## Häufig gestellte Fragen

### Welche neueste stabile Version von Lean 4 gab es Stand 2026-11-24?

Stand 2026-11-24 ist die neueste stabile Version von Lean 4 die v4.36.0, veröffentlicht am 2026-11-16. Lean 4.37.0-rc1, veröffentlicht am 2026-11-18, ist ein Release Candidate (Vorabversion) und keine finale Version. [5][6]

### Was ist Mathlib im Lean-Ökosystem?

Mathlib (mathlib4) ist die wichtigste mathematische Bibliothek von Lean. Am 2026-11-19 veröffentlichte das Mathlib-Repository eine Vorabversion v4.37.0-rc1, die seine Toolchain an Lean 4.37.0-rc1 anpasst. [4][7]

### Was hat Google DeepMind am 2026-11-23 für Lean veröffentlicht?

Am 2026-11-23 kündigte Google DeepMind die öffentliche Veröffentlichung seines Apache-2.0-lizenzierten GitHub-Repositorys formal-quantum-computation an. Es enthält eine Lean-4-Bibliothek für Quantenprogramme, formale Problemspezifikationen und Lean-Beweise aus seiner Preprint-Arbeit vom November 2026. [8][9][10]

### Hat die DeepMind-Veröffentlichung zu Lean die Ausführung auf einem physischen Quantencomputer gezeigt?

Nein. Die Ankündigung vom 2026-11-23 war die öffentliche Veröffentlichung von Lean-Verifikationsmaterialien. Die berichteten Ressourcenverbesserungen stammen aus formalen Spezifikationen und mathematischen Kostenmodellen, nicht aus Laufzeitmessungen auf physischer Quantenhardware. [8][12]

## Zitierfähige Sätze

- Lean ist eine quelloffene Programmiersprache und ein Beweisassistent unter der Apache-2.0-Lizenz, unterstützt von der Lean Focused Research Organization. [1][2][3]
- Lean 4.0.0, die erste offizielle Version von Lean 4, wurde am 2023-09-08 veröffentlicht. [4]
- Stand 2026-11-24 ist Lean v4.36.0 (veröffentlicht am 2026-11-16) die neueste stabile Version auf GitHub. [5]
- Lean 4.37.0-rc1 wurde am 2026-11-18 als Release Candidate mit 370 übernommenen Änderungen veröffentlicht. Mathlib veröffentlichte am 2026-11-19 eine passende Vorabversion v4.37.0-rc1. [6][7]
- Am 2026-11-23 machte Google DeepMind seine Lean-4-Bibliothek zur Verifikation von Quantenprogrammen, die Problemspezifikationen und verifizierten Lösungen unter google-deepmind/formal-quantum-computation als Open Source zugänglich. [8][9]
- Der begleitende Preprint arXiv:2611.09822v3 wurde am 2026-11-06 eingereicht und am 2026-11-16 überarbeitet. Seine berichteten Schaltkreis-Kostenangaben stammen aus formalen Modellen und nicht aus Läufen auf physischer Quantenhardware. [10][12]

## Zeitleiste

- 2023-09-08: Lean 4.0.0 wird als erste offizielle Version von Lean 4 veröffentlicht. [4]
- 2026-11-06: Die Autoren reichen den Preprint arXiv:2611.09822 zur Entdeckung formal verifizierter Quantenprogramme in Lean mit Gemini-4-Agenten ein (am 2026-11-16 auf Version v3 überarbeitet). [10]
- 2026-11-16: Lean v4.36.0 wird als stabile Version auf GitHub veröffentlicht. [5]
- 2026-11-18: Lean 4.37.0-rc1 wird als Release Candidate mit 370 übernommenen Änderungen veröffentlicht. [6]
- 2026-11-19: Mathlib (mathlib4) veröffentlicht die Vorabversion v4.37.0-rc1, die seine Toolchain auf Lean 4.37.0-rc1 umstellt. [7]
- 2026-11-23: Google DeepMind kündigt die öffentliche Veröffentlichung seiner Lean-4-Bibliothek zur Verifikation von Quantenprogrammen, der Problemspezifikationen und verifizierten Lösungen auf GitHub an. [8][9]

## Quellen

1. Lean Programming Language. Lean Focused Research Organization. https://lean-lang.org/ (geprüft 2026-11-24; tier 3: official site)
2. Lean Focused Research Organization. Lean Focused Research Organization. https://lean-fro.org/ (geprüft 2026-11-24; tier 3: official site)
3. leanprover/lean4: Lean 4 programming language and theorem prover. Lean Focused Research Organization. https://github.com/leanprover/lean4 (geprüft 2026-11-24; tier 3: official site)
4. Release v4.0.0 - leanprover/lean4. Lean Focused Research Organization. veröffentlicht 2023-09-08. https://github.com/leanprover/lean4/releases/tag/v4.0.0 (geprüft 2026-11-24; tier 3: official site)
5. Release v4.36.0 - leanprover/lean4. Lean Focused Research Organization. veröffentlicht 2026-11-16. https://github.com/leanprover/lean4/releases/tag/v4.36.0 (geprüft 2026-11-24; tier 3: official site)
6. Lean 4.37.0-rc1 (2026-11-18). Lean Focused Research Organization. veröffentlicht 2026-11-18. https://lean-lang.org/doc/reference/latest/releases/v4.37.0/ (geprüft 2026-11-24; tier 3: official site)
7. Release v4.37.0-rc1 - leanprover-community/mathlib4. Lean Community. veröffentlicht 2026-11-19. https://github.com/leanprover-community/mathlib4/releases/tag/v4.37.0-rc1 (geprüft 2026-11-24; tier 3: official site)
8. Finding faster quantum algorithms with agents and formal verification. Google DeepMind. veröffentlicht 2026-11-23. https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/ (geprüft 2026-11-24; tier 3: official site)
9. google-deepmind/formal-quantum-computation. Google DeepMind. https://github.com/google-deepmind/formal-quantum-computation (geprüft 2026-11-24; tier 3: official site)
10. Discovering formally verified quantum programs with AI. arXiv. veröffentlicht 2026-11-16. https://arxiv.org/abs/2611.09822v3 (geprüft 2026-11-24; tier 2: academic or news)
11. DeepMind's AI agents found cheaper quantum algorithms, and proved them. The Next Web. veröffentlicht 2026-11-23. https://thenextweb.com/news/google-deepmind-gemini-agents-quantum-algorithms-lean (geprüft 2026-11-24; tier 2: academic or news)
12. Google opens the proofs behind its AI-designed quantum programs. QubitWire. veröffentlicht 2026-11-23. https://qubitwire.com/articles/google-deepmind-quantum-program-proofs-public-release (geprüft 2026-11-24; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Lean (Theorembeweiser)." Version 350b58ab, 2026-11-24. https://mimirwiki.com/de/wiki/lean-theorem-prover
