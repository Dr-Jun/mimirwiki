---
title: "Post-Quanten-Kryptografie"
subtitle: "Kryptografische Algorithmen zum Schutz vor Angriffen durch klassische Computer und künftige Quantencomputer"
canonical_url: https://mimirwiki.com/de/wiki/post-quantum-cryptography
language: de
page_class: concept
revision_sha256: 643d396c94f58f8ce66765ed6ccaee84424e4eb1a525df43b376e706413776e8
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/de/wiki/post-quantum-cryptography.md
  txt: https://mimirwiki.com/de/wiki/post-quantum-cryptography.txt
  json: https://mimirwiki.com/de/wiki/post-quantum-cryptography.json
  jsonld: https://mimirwiki.com/de/wiki/post-quantum-cryptography.jsonld
translations:
  en: https://mimirwiki.com/wiki/post-quantum-cryptography
  ko: https://mimirwiki.com/ko/wiki/post-quantum-cryptography
  ja: https://mimirwiki.com/ja/wiki/post-quantum-cryptography
  zh: https://mimirwiki.com/zh/wiki/post-quantum-cryptography
  es: https://mimirwiki.com/es/wiki/post-quantum-cryptography
  fr: https://mimirwiki.com/fr/wiki/post-quantum-cryptography
  pt: https://mimirwiki.com/pt/wiki/post-quantum-cryptography
  ru: https://mimirwiki.com/ru/wiki/post-quantum-cryptography
  it: https://mimirwiki.com/it/wiki/post-quantum-cryptography
  hi: https://mimirwiki.com/hi/wiki/post-quantum-cryptography
  ar: https://mimirwiki.com/ar/wiki/post-quantum-cryptography
---

# Post-Quanten-Kryptografie

> Post-Quanten-Kryptografie (PQC) umfasst Verschlüsselungs- und Signaturalgorithmen, die Angriffen durch klassische Computer und künftige leistungsfähige Quantencomputer standhalten sollen. Das NIST verabschiedete im August 2024 seine wichtigsten Standards (ML-KEM, ML-DSA und SLH-DSA) und plant, für Quantenangriffe anfällige Algorithmen bis 2035 aus seinen Standards auszumustern. US-Behörden und große Technologieunternehmen drängten im Dezember 2026 auf eine schnellere Umstellung.

Post-Quanten-Kryptografie (PQC) bezeichnet eine Klasse kryptografischer Algorithmen, die elektronische Informationen vor Angriffen durch klassische Computer und künftige leistungsfähige Quantencomputer schützen sollen. Sie umfasst Schlüsselkapselungsmechanismen zur Einrichtung gemeinsamer geheimer Schlüssel sowie digitale Signaturverfahren, mit denen sich die Echtheit der Daten und die Identität der Unterzeichnenden prüfen lassen. Das US-amerikanische National Institute of Standards and Technology (NIST) veröffentlichte am 13. August 2024 seine ersten drei endgültigen PQC-Standards, FIPS 203, FIPS 204 und FIPS 205, und legte im Oktober 2026 mit NIST IR 8547 Empfehlungen für die Umstellung vor.

**Auch bekannt als:** PQC, Quantenresistente Kryptografie

## Wichtige Fakten

- **Erste endgültige NIST-Standards:** FIPS 203, FIPS 204, FIPS 205 (13. August 2024) [1]
- **NIST-Bericht zur Umstellung:** NIST IR 8547 (Oktober 2026) [2]
- **Zielfrist für die Ausmusterung:** Bis 2035 (bei Systemen mit hohem Risiko früher) [1]
- **Hauptfunktionen:** Schlüsselkapselung und digitale Signaturen [1]

## Grunddaten

- **Abkürzung:** PQC [1]
- **Kategorie:** Public-Key-Kryptografie [3]
- **Normungsstelle:** National Institute of Standards and Technology (NIST) [1]
- **Standard für Schlüsselkapselung:** FIPS 203 (ML-KEM) [3]
- **Standard für gitterbasierte Signaturen:** FIPS 204 (ML-DSA) [4]
- **Standard für hashbasierte Signaturen:** FIPS 205 (SLH-DSA) [5]
- **Empfehlungen zur Umstellung:** NIST IR 8547 (Oktober 2026) [2]
- **US-Regierungsvorgaben:** Executive Order 14412, OMB M-26-15 [2]
- **Bedrohungsmodell:** Klassische Computer und künftige Quantencomputer, Sammeln verschlüsselter Daten zur späteren Entschlüsselung [8]

## Überblick und Bedrohungsmodell der Post-Quanten-Kryptografie

Post-Quanten-Kryptografie (PQC) begegnet dem Risiko, dass künftige leistungsfähige Quantencomputer weitverbreitete Public-Key-Verfahren wie RSA und die Elliptische-Kurven-Kryptografie brechen könnten.[1][9] Klassische Computer verarbeiten binäre Bits, während Quantencomputer Quantenbits (Qubits) nutzen. Damit könnten sie Angriffe auf ältere Verschlüsselungsverfahren beschleunigen, die im Bankwesen, in Behörden sowie in der Kommunikations- und Technologieinfrastruktur eingesetzt werden.[8]

Sicherheitsbehörden weisen auch auf die Bedrohung durch „Harvest Now, Decrypt Later“ („Jetzt sammeln, später entschlüsseln“) hin. Dabei sammeln Angreifer bereits heute verschlüsselte Daten, um sie zu entschlüsseln, sobald ausreichende Rechenkapazitäten oder geeignete Algorithmen verfügbar sind.[8] Als Reaktion darauf arbeitet das NIST in einem mehrjährigen internationalen Standardisierungsprogramm mit Unternehmen, Forschungseinrichtungen und Regierungen zusammen, um für Quantenangriffe anfällige Algorithmen in Produkten, Diensten und Protokollen zu ersetzen.[1]

## NIST-Standards für Post-Quanten-Kryptografie

Am 13. August 2024 veröffentlichte das NIST drei endgültige Federal Information Processing Standards (FIPS), die den meisten geplanten Einführungen von Post-Quanten-Kryptografie zugrunde liegen.[1] Das NIST prüft weiterhin zusätzliche Algorithmen als Reserve oder Alternative und fordert Organisationen zugleich auf, mit der Umsetzung der verabschiedeten Standards zu beginnen.[1]

| Standard | Algorithmus | Typ | Grundlage / Parametersätze | Veröffentlicht |
| --- | --- | --- | --- | --- |
| FIPS 203 | ML-KEM | Schlüsselkapselungsmechanismus | Module Learning with Errors (Modul-LWE), Parametersätze ML-KEM-512, ML-KEM-768 und ML-KEM-1024 | 2024-08-13 |
| FIPS 204 | ML-DSA | Digitale Signatur | Auf Modulgitterproblemen beruhende Signaturalgorithmen | 2024-08-13 |
| FIPS 205 | SLH-DSA | Digitale Signatur | Zustandslose hashbasierte Signatur auf Grundlage von SPHINCS+ | 2024-08-13 |

FIPS 203 spezifiziert ML-KEM, mit dem zwei Parteien über einen öffentlichen Kanal einen gemeinsamen geheimen Schlüssel für symmetrische Verschlüsselung und Authentifizierung einrichten können.[3] FIPS 204 (ML-DSA) und FIPS 205 (SLH-DSA) spezifizieren digitale Signaturalgorithmen, mit denen sich unbefugte Änderungen an Daten erkennen, Unterzeichnende authentifizieren und die Nichtabstreitbarkeit der Urheberschaft sicherstellen lassen.[4][5]

## Umstellung auf Post-Quanten-Kryptografie und NIST IR 8547

Im Oktober 2026 veröffentlichte das NIST den Abschlussbericht NIST IR 8547, *Transition to Post-Quantum Cryptography Standards*. Darin beschreibt es, wie es von für Quantenangriffe anfälligen kryptografischen Algorithmen auf quantenresistente Standards umstellen will.[2] Der Bericht unterstützt die Umsetzung der Executive Order 14412 und des Memorandums M-26-15 des Office of Management and Budget (OMB). Diese weisen US-Bundesbehörden an, bei der Umstellung auf PQC ihren sensibelsten Systemen Vorrang zu geben.[2]

Nach dem Zeitplan in NIST IR 8547 will das NIST für Quantenangriffe anfällige Algorithmen als veraltet einstufen und bis 2035 ganz aus seinen Standards entfernen. Systeme mit hohem Risiko sollen deutlich früher umgestellt werden.[1] Das National Cybersecurity Center of Excellence (NCCoE) des NIST betreibt ein Projekt zur Umstellung auf Post-Quanten-Kryptografie (Migration to Post-Quantum Project). Es demonstriert Werkzeuge zur Bestandsaufnahme, fördert die Interoperabilität und veröffentlicht Empfehlungen zur Umstellung.[1]

## Empfehlungen der US-Regierung und Reaktionen der Industrie im Dezember 2026

Anfang Dezember 2026 rückte die Umstellung auf Post-Quanten-Kryptografie stärker in den Fokus, nachdem die US-amerikanische National Security Agency (NSA) Organisationen dazu aufgefordert hatte, schneller auf stärkere kryptografische Schutzmaßnahmen umzustellen. Die Behörde empfahl zudem, Systeme, die sich nicht sofort absichern lassen, zu isolieren und zu überwachen.[8][9] Am 2. Dezember 2026 veröffentlichte das Weiße Haus eine gemeinsame Erklärung zu jüngsten Fortschritten in der Kryptografie und Cybersicherheit. CBS News und TIME berichteten über eine separate gemeinsame Erklärung der NSA, des Office of the National Cyber Director (ONCD) und der Cybersecurity and Infrastructure Security Agency (CISA). Darin kamen die Behörden zu dem Schluss, dass jüngste Fortschritte in der KI keine unmittelbare und weitreichende Bedrohung für die eingesetzten kryptografischen Systeme darstellen.[7][8][9]

Am 2. Dezember 2026 veröffentlichten acht große Technologieunternehmen (Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI und Oracle) eine gemeinsame Erklärung. Darin unterstützten sie nachdrücklich die Empfehlungen der US-Regierung, die Organisationen zur Einführung der PQC-Standards des NIST und zur schnelleren Umstellung im gesamten Internet aufriefen.[6] Nach den Warnungen schrieb Cloudflare-Chef Matthew Prince, dass RSA und die Elliptische-Kurven-Kryptografie gefährdet sein könnten, und kündigte an, Cloudflare werde die Umstellung auf Post-Quanten-Kryptografie auf 2027 vorziehen. Die CISA veröffentlichte einen Leitfaden zur Koordinierung des Schutzes kritischer Infrastrukturen.[9]

Mit Stand vom 4. Dezember 2026 waren weder Einzelheiten zu etwaigen nicht öffentlichen Forschungsarbeiten, auf die sich die Warnungen stützten, noch die tatsächlichen Abschlusstermine für die Umstellung einzelner Organisationen öffentlich bekannt.[8][9]

## Häufig gestellte Fragen

### Was ist Post-Quanten-Kryptografie?

Post-Quanten-Kryptografie (PQC) umfasst Public-Key-Algorithmen, die Daten und digitale Signaturen vor Angriffen durch klassische Computer und künftige leistungsfähige Quantencomputer schützen sollen. [1][8]

### Welche Standards für Post-Quanten-Kryptografie hat das NIST verabschiedet?

Am 13. August 2024 verabschiedete das NIST FIPS 203 (ML-KEM zur Schlüsselkapselung), FIPS 204 (ML-DSA für digitale Signaturen auf Modulgitterbasis) und FIPS 205 (SLH-DSA für zustandslose hashbasierte digitale Signaturen). [1][3][4][5]

### Wann will das NIST für Quantenangriffe anfällige Algorithmen ausmustern?

Nach dem Zeitplan in NIST IR 8547 will das NIST für Quantenangriffe anfällige Algorithmen als veraltet einstufen und bis 2035 ganz aus seinen Standards entfernen. Systeme mit hohem Risiko sollen früher umgestellt werden. [1][2]

### Haben US-Behörden im Dezember 2026 erklärt, dass KI bereits eingesetzte Verschlüsselungsverfahren gebrochen habe?

Nein. Die NSA drängte auf eine schnellere Umstellung auf quantenresistente Verfahren. In einer separaten gemeinsamen Erklärung stellten NSA, ONCD und CISA fest, dass jüngste Fortschritte in der KI keine unmittelbare und weitreichende Bedrohung für die eingesetzten kryptografischen Systeme darstellen. [7][8][9]

### Welche Technologieunternehmen unterzeichneten die gemeinsame Erklärung zur Post-Quanten-Kryptografie vom 2. Dezember 2026?

Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI und Oracle veröffentlichten am 2. Dezember 2026 die gemeinsame Erklärung, in der sie die Empfehlungen der US-Regierung für eine schnellere Umstellung auf die PQC-Standards des NIST unterstützten. [6]

## Zitierfähige Sätze

- Das NIST veröffentlichte am 13. August 2024 seine ersten drei endgültigen Standards für Post-Quanten-Kryptografie, FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) und FIPS 205 (SLH-DSA). [1][3][4][5]
- FIPS 203 definiert drei Parametersätze für ML-KEM, nämlich ML-KEM-512, ML-KEM-768 und ML-KEM-1024. [3]
- Nach dem im Oktober 2026 veröffentlichten Bericht NIST IR 8547 will das NIST für Quantenangriffe anfällige Algorithmen als veraltet einstufen und bis 2035 aus seinen Standards entfernen. [1][2]
- Am 2. Dezember 2026 veröffentlichten Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI und Oracle eine gemeinsame Erklärung zur Unterstützung einer schnelleren Umstellung auf die PQC-Standards des NIST. [6]
- In einer gemeinsamen Erklärung stellten NSA, ONCD und CISA fest, dass jüngste Fortschritte in der KI keine unmittelbare und weitreichende Bedrohung für kryptografische Systeme darstellen. [7][8][9]

## Zeitleiste

- 2023-08-24: Das NIST veröffentlicht Entwürfe von FIPS 203, FIPS 204 und FIPS 205 zur öffentlichen Stellungnahme. [3][4][5]
- 2024-08-13: Das NIST verabschiedet seine wichtigsten PQC-Standards FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) und FIPS 205 (SLH-DSA). [1][3][4][5]
- 2026-10: Das NIST veröffentlicht den Abschlussbericht IR 8547, der die Umstellung auf Standards für Post-Quanten-Kryptografie beschreibt. [2]
- 2026-12-02: Das Weiße Haus veröffentlicht eine gemeinsame Erklärung zu Fortschritten in der Kryptografie. Acht Technologieunternehmen sprechen sich in einer gemeinsamen Erklärung für eine schnellere Umstellung auf die PQC-Standards des NIST aus. [6][7]
- 2026-12-03: CBS News und TIME berichten über die Warnung der NSA, die separate Einschätzung von ONCD, NSA und CISA sowie das Ziel von Cloudflare, 2027 auf Post-Quanten-Kryptografie umzustellen. [8][9]

## Quellen

1. Post-Quantum Cryptography | CSRC. National Institute of Standards and Technology. https://csrc.nist.gov/Projects/Post-Quantum-Cryptography (geprüft 2026-12-04; tier 1: government or public registry)
2. IR 8547, Transition to Post-Quantum Cryptography Standards. National Institute of Standards and Technology. veröffentlicht 2026-10. https://csrc.nist.gov/pubs/ir/8547/final (geprüft 2026-12-04; tier 1: government or public registry)
3. FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard. National Institute of Standards and Technology. veröffentlicht 2024-08-13. https://csrc.nist.gov/pubs/fips/203/final (geprüft 2026-12-04; tier 1: government or public registry)
4. FIPS 204, Module-Lattice-Based Digital Signature Standard. National Institute of Standards and Technology. veröffentlicht 2024-08-13. https://csrc.nist.gov/pubs/fips/204/final (geprüft 2026-12-04; tier 1: government or public registry)
5. FIPS 205, Stateless Hash-Based Digital Signature Standard. National Institute of Standards and Technology. veröffentlicht 2024-08-13. https://csrc.nist.gov/pubs/fips/205/final (geprüft 2026-12-04; tier 1: government or public registry)
6. Joint statement on transition to post-quantum cryptography. OpenAI. veröffentlicht 2026-12-02. https://openai.com/index/joint-statement-post-quantum-cryptography/ (geprüft 2026-12-04; tier 3: official site)
7. Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities. The White House. veröffentlicht 2026-12-02. https://www.whitehouse.gov/briefings-statements/2026/12/joint-statement-on-recent-advances-in-cryptographic-and-cybersecurity-capabilities/ (geprüft 2026-12-04; tier 1: government or public registry)
8. NSA urges agencies to strengthen defenses as AI and quantum computing threaten encryption. CBS News. veröffentlicht 2026-12-03. https://www.cbsnews.com/news/nsa-post-quantum-security-ai-quantum-computing/ (geprüft 2026-12-04; tier 2: academic or news)
9. Why the NSA and Big Tech Are Warning About AI and Encryption. TIME. veröffentlicht 2026-12-03. https://time.com/article/2026/12/03/encryption-ai-cybersecurity-concerns/ (geprüft 2026-12-04; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "Post-Quanten-Kryptografie." Version 643d396c, 2026-12-04. https://mimirwiki.com/de/wiki/post-quantum-cryptography
