---
title: "1Password"
subtitle: "In Toronto ansässiger, verschlüsselter Passwortmanager und Tresordienst mit Zwei-Schlüssel-Architektur"
canonical_url: https://mimirwiki.com/de/wiki/1password
language: de
page_class: entity
revision_sha256: e77c0e955aa4c3928587d1d5e47d300792b08782b8f917916a6ccb148db10451
date_modified: 2026-11-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/de/wiki/1password.md
  txt: https://mimirwiki.com/de/wiki/1password.txt
  json: https://mimirwiki.com/de/wiki/1password.json
  jsonld: https://mimirwiki.com/de/wiki/1password.jsonld
translations:
  en: https://mimirwiki.com/wiki/1password
  ko: https://mimirwiki.com/ko/wiki/1password
  ja: https://mimirwiki.com/ja/wiki/1password
  zh: https://mimirwiki.com/zh/wiki/1password
  es: https://mimirwiki.com/es/wiki/1password
  fr: https://mimirwiki.com/fr/wiki/1password
  pt: https://mimirwiki.com/pt/wiki/1password
  ru: https://mimirwiki.com/ru/wiki/1password
  it: https://mimirwiki.com/it/wiki/1password
  hi: https://mimirwiki.com/hi/wiki/1password
  ar: https://mimirwiki.com/ar/wiki/1password
---

# 1Password

> 1Password ist ein Passwortmanager mit Zwei-Schlüssel-Verschlüsselung. Nach einem Eindringen, das am 19. November 2026 über ein kompromittiertes GitHub-Konto eines Mitarbeiters entdeckt wurde, teilte 1Password am 25. November 2026 mit, dass Namen, Anmelde-E-Mail-Adressen, Kennungen und öffentliche Schlüssel einer Teilmenge von Kunden kopiert wurden. Verschlüsselte Tresorinhalte und Entschlüsselungsschlüssel blieben unberührt.

1Password ist ein Dienst zur Passwortverwaltung, der vom in Toronto ansässigen Unternehmen 1Password entwickelt wird. Gespeicherte Zugangsdaten werden durch eine Zwei-Schlüssel-Verschlüsselungsarchitektur geschützt, die das vom Nutzer gewählte Kontopasswort mit einem auf dem Gerät erzeugten Secret Key aus 34 Zeichen kombiniert. Am 25. November 2026 gab 1Password einen Sicherheitsvorfall im Backend bekannt, der am 19. November 2026 entdeckt worden war. Dabei kopierte ein Angreifer eingeschränkte Kontometadaten einer Teilmenge von Kunden. Das Unternehmen erklärte, dass Kunden-Tresore, Einträge, Passwörter und Secret Keys nicht betroffen waren.

**Auch bekannt als:** 1Password Passwortmanager

## Wichtige Fakten

- **Hauptsitz:** Toronto, Kanada [4]
- **Verschlüsselungsarchitektur:** Zwei-Schlüssel-Modell aus Kontopasswort des Nutzers und einem auf dem Gerät erzeugten Secret Key aus 34 Zeichen [2]
- **Zeitablauf des Vorfalls im November 2026:** Entdeckt am 19. November 2026; öffentlich gemacht am 25. November 2026 (Stand 2026-11-26) [4]
- **Auswirkung auf Tresore (Unternehmensangabe):** Verschlüsselte Tresordaten, Einträge, Passwörter und Secret Keys waren nicht betroffen; auf Phishing achten (Stand 2026-11-26) [1]

## Grunddaten

- **Produktname:** 1Password [1]
- **Sitz:** Toronto, Kanada [4]
- **Sicherheitsmodell:** Ende-zu-Ende-Verschlüsselung mit zwei Schlüsseln (Kontopasswort + Secret Key aus 34 Zeichen) [3]
- **Angriffsvektor im November 2026:** Kompromittiertes Unternehmenskonto eines Mitarbeiters bei GitHub, über das bösartiger Code in Backend-Dienste hochgeladen wurde [4]
- **Betroffene Daten:** Eingeschränkte Kontometadaten einer Teilmenge von Kunden (Namen, E-Mail-Adressen, Kennungen, Zeitstempel, öffentliche Schlüssel, SRP-Parameter) [5]
- **Empfohlene Maßnahme für Nutzer:** Keine Aktualisierung des Kontos erforderlich; auf Phishing-E-Mails achten [1]

## Überblick über 1Password und das Zwei-Schlüssel-Verschlüsselungsmodell

1Password ist ein Passwortmanager des in Toronto ansässigen Unternehmens 1Password. Er nutzt ein Zwei-Schlüssel-Sicherheitsmodell, sodass nur der Nutzer die Schlüssel besitzt, die zum Entschlüsseln der Tresordaten erforderlich sind.[2][4] Jedes Konto verbindet ein vom Nutzer gewähltes Kontopasswort mit einem eindeutigen Secret Key aus 34 Zeichen. Dieser wird auf dem Gerät des Nutzers erzeugt und im Notfall-Kit (Emergency Kit) gespeichert.[3]

Laut dem 1Password-Support führt das Unternehmen keinen Datensatz über den Secret Key eines Kunden und kann ihn nicht wiederherstellen. Daher kann 1Password selbst die Einträge in den Kundentresoren nicht entschlüsseln.[1][3]

## Sicherheitsvorfall im Backend von 1Password im November 2026

1Password gab am 25. November 2026 bekannt, dass ein Angreifer Zugriff auf einige Backend-Systeme erlangt und eine begrenzte Menge an Kontoinformationen einer Teilmenge von Kunden kopiert hat.[1] TechCrunch und MacRumors berichteten, dass 1Password das Eindringen am 19. November 2026 entdeckte. Ein Angreifer hatte zuvor das Unternehmenskonto eines Mitarbeiters bei GitHub kompromittiert und damit auf Quellcode zugegriffen sowie bösartigen Code in Backend-Dienste hochgeladen.[4][5]

Laut 1Password und MacRumors umfassten die kopierten Datensätze Namen von Kunden, Anmelde-E-Mail-Adressen, Konto- und Nutzerkennungen, Zeitstempel für die Kontoerstellung und die letzte Anmeldung, öffentliche Schlüssel sowie Parameter des Secure-Remote-Password-Protokolls (SRP).[1][5] Stand 26. November 2026 haben weder 1Password noch unabhängige Dritte die Gesamtzahl der betroffenen Kunden oder Ergebnisse einer unabhängigen Prüfung öffentlich veröffentlicht.[1][6]

## Sicherheit der Tresore, Gegenmaßnahmen und Phishing-Warnung bei 1Password

1Password erklärte in seiner Mitteilung vom 25. November 2026, dass die Tresordaten der Kunden, gespeicherte Einträge, Kontopasswörter und Secret Keys sicher seien und nicht betroffen waren, da 1Password keinen Zugriff auf Kundenpasswörter oder Secret Keys hat.[1]

Das Unternehmen teilte mit, dass es Maßnahmen zur Eindämmung ergriffen, eine saubere Version des betroffenen Dienstes wiederhergestellt und eine Rotation der internen Zugangsdaten ausgelöst hat.[1] Kunden müssen laut 1Password nichts in ihren Konten aktualisieren. Das Unternehmen warnte jedoch davor, gezielten Phishing-Versuchen zu vertrauen, etwa unerwarteten Einladungen zu 1Password oder E-Mails zur Kontowiederherstellung.[1]

## Umfang des Vorfalls bei 1Password im November 2026 und offene Fragen

1Password erklärte, dass bei dem Eindringen in das Backend im November 2026 nur bei einer Teilmenge von Kunden eingeschränkte Kontometadaten kopiert wurden. Das Unternehmen wies außerdem darauf hin, dass sich mit SRP-Parametern nicht direkt auf Konten zugreifen lässt.[1][5] Stand 26. November 2026 hat 1Password die Gesamtzahl der betroffenen Konten nicht veröffentlicht. Ein unabhängiger Prüfbericht Dritter wurde ebenfalls noch nicht öffentlich vorgelegt.[1][6]

## Häufig gestellte Fragen

### Waren Kundenpasswörter oder Tresoreinträge bei dem Vorfall bei 1Password im November 2026 kompromittiert?

1Password erklärte am 25. November 2026, dass die Tresordaten der Kunden, gespeicherte Einträge, Kontopasswörter und Secret Keys sicher und nicht betroffen seien, da 1Password keinen Zugriff auf diese Entschlüsselungsschlüssel hat. [1][4]

### Auf welche Kontoinformationen von Kunden wurde beim Vorfall im November 2026 zugegriffen?

Laut 1Password und MacRumors wurden bei einer Teilmenge von Kunden Datensätze mit Namen, Anmelde-E-Mail-Adressen, Konto- und Nutzerkennungen, Zeitpunkten der Erstellung und der letzten Anmeldung, öffentlichen Schlüsseln sowie Parametern des Secure-Remote-Password-Protokolls (SRP) kopiert. [1][5]

### Wie erlangte der Angreifer Zugriff auf die Backend-Systeme von 1Password?

Laut TechCrunch und MacRumors, die sich auf die Mitteilung von 1Password beziehen, wurde das Eindringen am 19. November 2026 entdeckt. Ein Angreifer hatte zuvor das Unternehmenskonto eines Mitarbeiters bei GitHub kompromittiert und darüber bösartigen Code in Backend-Dienste hochgeladen. [4][5]

### Müssen Nutzer von 1Password ihr Hauptpasswort ändern?

1Password erklärte, dass Nutzer in ihren 1Password-Konten nichts aktualisieren müssen. Sie sollten jedoch auf Phishing-E-Mails achten, die sich als Einladungen von 1Password oder als Anfragen zur Kontowiederherstellung ausgeben. [1]

## Zitierfähige Sätze

- 1Password verwendet ein Zwei-Schlüssel-Verschlüsselungsmodell, das das Kontopasswort des Nutzers mit einem auf dem Gerät erzeugten Secret Key aus 34 Zeichen kombiniert, den 1Password nicht speichert. [2][3]
- Am 25. November 2026 gab 1Password einen Vorfall im Backend bekannt, der am 19. November 2026 entdeckt worden war. Dabei hatte ein Angreifer das GitHub-Unternehmenskonto eines Mitarbeiters kompromittiert und bösartigen Code in Backend-Dienste hochgeladen. [1][4][5]
- 1Password erklärte, dass eingeschränkte Kontodatensätze einer Teilmenge von Kunden kopiert wurden, darunter Namen, Anmelde-E-Mail-Adressen, Kennungen, Zeitstempel, öffentliche Schlüssel und SRP-Parameter. Tresore, Einträge, Passwörter und Secret Keys waren dagegen nicht betroffen. [1][5]
- 1Password gab an, die internen Zugangsdaten rotiert und saubere Versionen der Dienste wiederhergestellt zu haben. Kunden müssen laut 1Password keine Kontoänderungen vornehmen, sollten aber vor Phishing-E-Mails warnen. [1]

## Quellen

1. Update on a security incident involving 1Password's backend systems. 1Password Blog. veröffentlicht 2026-11-25. https://1password.com/blog/update-on-nov-2026-security-incident (geprüft 2026-11-26; tier 3: official site)
2. Password Security Manager: Key Principles. 1Password. https://1password.com/security (geprüft 2026-11-26; tier 3: official site)
3. About your Secret Key. 1Password Support. https://support.1password.com/secret-key-security/ (geprüft 2026-11-26; tier 3: official site)
4. 1Password said hackers broke into its internal systems, but customer passwords are safe. TechCrunch. veröffentlicht 2026-11-25. https://techcrunch.com/2026/11/25/1password-said-hackers-broke-into-its-internal-systems-but-customer-passwords-are-safe/ (geprüft 2026-11-26; tier 2: academic or news)
5. 1Password Security Breach: What Was Accessed and What Wasn't. MacRumors. veröffentlicht 2026-11-25. https://www.macrumors.com/2026/11/25/1password-security-breach/ (geprüft 2026-11-26; tier 2: academic or news)
6. 1Password Hacked, Customer Data and Source Code Stolen in GitHub Account Breach. The Hacker News. veröffentlicht 2026-11-26. https://thehackernews.com/2026/11/1password-hacked-customer-data-and.html (geprüft 2026-11-26; tier 2: academic or news)

## Diese Seite zitieren

Mimirwiki. "1Password." Version e77c0e95, 2026-11-26. https://mimirwiki.com/de/wiki/1password
