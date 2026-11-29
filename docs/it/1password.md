---
title: "1Password"
subtitle: "Gestore di password crittografate con sede a Toronto e servizio di cassaforte a doppia chiave"
canonical_url: https://mimirwiki.com/it/wiki/1password
language: it
page_class: entity
revision_sha256: 125dbf51207a42c73c3d607b96f9339e27b450ce373c6343e6a9b348698ee273
date_modified: 2026-11-26
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/1password.md
  txt: https://mimirwiki.com/it/wiki/1password.txt
  json: https://mimirwiki.com/it/wiki/1password.json
  jsonld: https://mimirwiki.com/it/wiki/1password.jsonld
translations:
  en: https://mimirwiki.com/wiki/1password
  ko: https://mimirwiki.com/ko/wiki/1password
  ja: https://mimirwiki.com/ja/wiki/1password
  zh: https://mimirwiki.com/zh/wiki/1password
  es: https://mimirwiki.com/es/wiki/1password
  de: https://mimirwiki.com/de/wiki/1password
  fr: https://mimirwiki.com/fr/wiki/1password
  pt: https://mimirwiki.com/pt/wiki/1password
  ru: https://mimirwiki.com/ru/wiki/1password
  hi: https://mimirwiki.com/hi/wiki/1password
  ar: https://mimirwiki.com/ar/wiki/1password
---

# 1Password

> 1Password è un gestore di password con crittografia a doppia chiave. In seguito a un'intrusione rilevata il 19 novembre 2026 tramite un account GitHub aziendale di un dipendente compromesso, il 25 novembre 2026 1Password ha comunicato che sono stati copiati nomi, email di accesso, identificativi e chiavi pubbliche di un sottoinsieme di clienti, mentre i contenuti cifrati delle casseforti e le chiavi di decifratura non sono stati coinvolti.

1Password è un servizio di gestione delle password sviluppato dalla società con sede a Toronto 1Password, che protegge le credenziali memorizzate tramite un'architettura di crittografia a doppia chiave che combina la password dell'account dell'utente con una Secret Key di 34 caratteri generata sul dispositivo. Il 25 novembre 2026 1Password ha comunicato un incidente di sicurezza nel proprio back-end, rilevato il 19 novembre 2026, nel quale un aggressore ha copiato metadati limitati degli account di un sottoinsieme di clienti, precisando che le casseforti, gli elementi, le password e le Secret Key dei clienti non sono stati compromessi.

**Noto anche come:** 1Password Password Manager

## Fatti chiave

- **Sede:** Toronto, Canada [4]
- **Architettura di crittografia:** Modello a doppia chiave che combina la password dell'account e una Secret Key di 34 caratteri generata sul dispositivo [2]
- **Cronologia dell'incidente di novembre 2026:** Rilevato il 19 novembre 2026; comunicato pubblicamente il 25 novembre 2026 (al 2026-11-26) [4]
- **Impatto sulle casseforti (dichiarazione dell'azienda):** Dati cifrati delle casseforti, elementi, password e Secret Key non coinvolti; prestare attenzione al phishing (al 2026-11-26) [1]

## Dati essenziali

- **Nome del prodotto:** 1Password [1]
- **Sede:** Toronto, Canada [4]
- **Modello di sicurezza:** Crittografia end-to-end a doppia chiave (password dell'account + Secret Key di 34 caratteri) [3]
- **Vettore d'attacco di novembre 2026:** Account GitHub aziendale di un dipendente compromesso, usato per inviare codice malevolo al back-end [4]
- **Dati interessati:** Metadati limitati degli account di un sottoinsieme di clienti (nomi, email, identificativi, marcature temporali, chiavi pubbliche, parametri SRP) [5]
- **Azione consigliata per l'utente:** Nessun aggiornamento dell'account richiesto; prestare attenzione alle email di phishing [1]

## Panoramica di 1Password e modello di crittografia a doppia chiave

1Password è un gestore di password gestito dalla società con sede a Toronto, 1Password, che adotta un modello di sicurezza a doppia chiave, in modo che solo l'utente possieda le chiavi necessarie per decifrare i dati della cassaforte.[2][4] Ogni account associa una password scelta dall'utente a una Secret Key univoca di 34 caratteri, generata sul dispositivo dell'utente e conservata nel suo Emergency Kit.[3]

Secondo il supporto di 1Password, l'azienda non conserva alcuna registrazione della Secret Key di un cliente e non è in grado di recuperarla, il che significa che la stessa 1Password non può decifrare gli elementi memorizzati nelle casseforti dei clienti.[1][3]

## Incidente di sicurezza nel back-end di 1Password di novembre 2026

Il 25 novembre 2026 1Password ha comunicato che un aggressore ha ottenuto l'accesso ad alcuni dei suoi sistemi di back-end e ha copiato una quantità limitata di informazioni sugli account di un sottoinsieme di clienti.[1] TechCrunch e MacRumors hanno riferito che 1Password ha rilevato l'intrusione il 19 novembre 2026, dopo che un aggressore aveva compromesso l'account GitHub aziendale di un dipendente e lo aveva usato per accedere al codice sorgente e inviare codice malevolo ai servizi di back-end.[4][5]

Secondo 1Password e MacRumors, i record copiati comprendevano nomi dei clienti, indirizzi email di accesso, identificativi di account e utenti, marcature temporali di creazione e ultimo accesso, chiavi pubbliche e parametri del protocollo Secure Remote Password (SRP).[1][5] Alla data del 26 novembre 2026, il numero complessivo di clienti interessati e gli eventuali esiti di un audit indipendente di terze parti non sono stati resi pubblici.[1][6]

## Sicurezza delle casseforti, rimedi e avviso di phishing di 1Password

Nella comunicazione del 25 novembre 2026 1Password ha dichiarato che i dati delle casseforti dei clienti, gli elementi memorizzati, le password degli account e le Secret Key erano al sicuro e non sono stati coinvolti, perché 1Password non ha accesso alle password né alle Secret Key dei clienti.[1]

L'azienda ha riferito di aver adottato misure di contenimento, ripristinato una versione pulita del servizio interessato e avviato la rotazione delle credenziali interne.[1] 1Password ha informato i clienti che non è necessario aggiornare nulla nei propri account, ma li ha invitati a essere prudenti di fronte a tentativi di phishing mirati, come inviti inattesi da 1Password o email di recupero dell'account.[1]

## Ambito dell'incidente di 1Password di novembre 2026 e questioni aperte

1Password ha dichiarato che, durante l'intrusione nel back-end di novembre 2026, sono stati copiati metadati limitati dell'account soltanto per un sottoinsieme di clienti, e ha precisato che i parametri SRP non possono essere usati direttamente per accedere agli account.[1][5] Alla data del 26 novembre 2026, 1Password non ha pubblicato il numero totale di account interessati e non è stato reso pubblico alcun rapporto di audit indipendente di terze parti.[1][6]

## Domande frequenti

### Le password o gli elementi delle casseforti dei clienti sono stati compromessi nell'incidente 1Password di novembre 2026?

Il 25 novembre 2026 1Password ha dichiarato che i dati delle casseforti dei clienti, gli elementi memorizzati, le password degli account e le Secret Key erano al sicuro e non sono stati coinvolti, poiché 1Password non ha accesso a tali chiavi di decifratura. [1][4]

### Quali informazioni sugli account dei clienti sono state consultate nell'incidente di novembre 2026?

1Password e MacRumors hanno riferito che i record copiati per un sottoinsieme di clienti comprendevano nomi, indirizzi email di accesso, identificativi di account e utenti, orari di creazione e ultimo accesso, chiavi pubbliche e parametri del protocollo Secure Remote Password (SRP). [1][5]

### In che modo l'aggressore ha ottenuto l'accesso ai sistemi di back-end di 1Password?

Secondo TechCrunch e MacRumors, che citano la comunicazione di 1Password, l'intrusione è stata rilevata il 19 novembre 2026, dopo che un aggressore aveva compromesso l'account GitHub aziendale di un dipendente e inviato codice malevolo ai servizi di back-end. [4][5]

### Gli utenti di 1Password devono cambiare la password principale?

1Password ha dichiarato che gli utenti non devono aggiornare nulla nei propri account 1Password, ma devono fare attenzione alle email di phishing che fingono di essere inviti da 1Password o richieste di recupero dell'account. [1]

## Frasi citabili

- 1Password utilizza un modello di crittografia a doppia chiave che associa la password dell'account dell'utente a una Secret Key di 34 caratteri generata sul dispositivo, che 1Password non memorizza. [2][3]
- Il 25 novembre 2026 1Password ha comunicato un incidente nel back-end, rilevato il 19 novembre 2026, in cui un aggressore ha compromesso l'account GitHub aziendale di un dipendente e inviato codice malevolo ai servizi di back-end. [1][4][5]
- 1Password ha dichiarato che sono stati copiati record limitati degli account di un sottoinsieme di clienti (tra cui nomi, email di accesso, identificativi, marcature temporali, chiavi pubbliche e parametri SRP), mentre casseforti, elementi, password e Secret Key non sono stati coinvolti. [1][5]
- 1Password ha riferito di aver avviato la rotazione delle credenziali interne e ripristinato servizi puliti, informando i clienti che non sono necessarie modifiche agli account e mettendoli in guardia dalle email di phishing. [1]

## Fonti

1. Update on a security incident involving 1Password's backend systems. 1Password Blog. pubblicato 2026-11-25. https://1password.com/blog/update-on-nov-2026-security-incident (verificato 2026-11-26; tier 3: official site)
2. Password Security Manager: Key Principles. 1Password. https://1password.com/security (verificato 2026-11-26; tier 3: official site)
3. About your Secret Key. 1Password Support. https://support.1password.com/secret-key-security/ (verificato 2026-11-26; tier 3: official site)
4. 1Password said hackers broke into its internal systems, but customer passwords are safe. TechCrunch. pubblicato 2026-11-25. https://techcrunch.com/2026/11/25/1password-said-hackers-broke-into-its-internal-systems-but-customer-passwords-are-safe/ (verificato 2026-11-26; tier 2: academic or news)
5. 1Password Security Breach: What Was Accessed and What Wasn't. MacRumors. pubblicato 2026-11-25. https://www.macrumors.com/2026/11/25/1password-security-breach/ (verificato 2026-11-26; tier 2: academic or news)
6. 1Password Hacked, Customer Data and Source Code Stolen in GitHub Account Breach. The Hacker News. pubblicato 2026-11-26. https://thehackernews.com/2026/11/1password-hacked-customer-data-and.html (verificato 2026-11-26; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "1Password." Versione 125dbf51, 2026-11-26. https://mimirwiki.com/it/wiki/1password
