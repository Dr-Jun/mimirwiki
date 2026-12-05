---
title: "Algoritmo di Luhn"
subtitle: "Formula modulo 10 per il calcolo di una cifra di controllo che rileva errori di inserimento negli identificativi numerici decimali"
canonical_url: https://mimirwiki.com/it/wiki/luhn-algorithm
language: it
page_class: concept
revision_sha256: e89e2c8b83e0222a2f6e31d71ce1626b7af19194bcd740d8ef8cd14c4cef0d0a
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/it/wiki/luhn-algorithm.md
  txt: https://mimirwiki.com/it/wiki/luhn-algorithm.txt
  json: https://mimirwiki.com/it/wiki/luhn-algorithm.json
  jsonld: https://mimirwiki.com/it/wiki/luhn-algorithm.jsonld
translations:
  en: https://mimirwiki.com/wiki/luhn-algorithm
  ko: https://mimirwiki.com/ko/wiki/luhn-algorithm
  ja: https://mimirwiki.com/ja/wiki/luhn-algorithm
  zh: https://mimirwiki.com/zh/wiki/luhn-algorithm
  es: https://mimirwiki.com/es/wiki/luhn-algorithm
  de: https://mimirwiki.com/de/wiki/luhn-algorithm
  fr: https://mimirwiki.com/fr/wiki/luhn-algorithm
  pt: https://mimirwiki.com/pt/wiki/luhn-algorithm
  ru: https://mimirwiki.com/ru/wiki/luhn-algorithm
  hi: https://mimirwiki.com/hi/wiki/luhn-algorithm
  ar: https://mimirwiki.com/ar/wiki/luhn-algorithm
---

# Algoritmo di Luhn

> L’algoritmo di Luhn è una formula modulo 10 per rilevare errori accidentali di digitazione negli identificativi numerici. Fu brevettato dal ricercatore IBM Hans Peter Luhn (US2950048A, domanda depositata il 20 luglio 1954 e brevetto concesso il 23 agosto 1960). Raddoppia una cifra ogni due procedendo da destra, somma le singole cifre risultanti e verifica che il totale sia divisibile per 10. È usato per i PAN delle carte di pagamento, gli IMEI dei dispositivi mobili e gli identificativi statunitensi degli operatori sanitari (NPI). Verifica soltanto la validità del formato.

L’algoritmo di Luhn (formula modulo 10 detta «raddoppia, somma, raddoppia») è un semplice metodo di controllo inventato da Hans Peter Luhn per rilevare errori accidentali di trascrizione negli identificativi numerici decimali mediante una cifra di controllo finale.

**Noto anche come:** Formula di Luhn, Algoritmo modulo 10, Controllo modulo 10

## Fatti chiave

- **Inventore:** Hans Peter Luhn (IBM) [1]
- **Brevetto statunitense:** US2950048A (domanda depositata il 1954-07-20, brevetto concesso il 1960-08-23) [1]
- **Metodo:** Cifra di controllo modulo 10 con la formula «raddoppia, somma, raddoppia» [5]
- **Principali applicazioni:** PAN delle carte di pagamento, IMEI dei dispositivi mobili, NPI statunitensi [2]
- **Regola del prefisso NPI:** Calcolo con il prefisso 80840, che aggiunge la costante 24 [5]
- **Limite della verifica:** Verifica soltanto il formato, senza attestare l’effettiva assegnazione [2]

## Dati essenziali

- **Categoria:** Algoritmo di somma di controllo / cifra di controllo [6]
- **Inventore:** Hans Peter Luhn [1]
- **Numero di brevetto:** US2950048A [1]
- **Modulo:** 10 [5]
- **Norma per le telecomunicazioni:** ETSI TS 123 003, allegato B (IMEI) [4]
- **Specifica per il settore sanitario:** Specifica CMS sulla cifra di controllo dell’NPI [5]

## Origine e storia del brevetto

L’algoritmo di Luhn fu inventato da Hans Peter Luhn, che depositò il 20 luglio 1954 la domanda per il brevetto statunitense US2950048A («Computer for Verifying Numbers»), concesso il 23 agosto 1960.[1] Concepita come metodo rapido ed economico per rilevare errori nei dati numerici, la formula è entrata nel pubblico dominio ed è diventata un metodo standard per il calcolo delle cifre di controllo nei settori finanziario, delle telecomunicazioni e sanitario.[1][4][5]

## Passaggi del calcolo modulo 10

Per verificare una sequenza numerica che contiene già la cifra di controllo finale, l’algoritmo raddoppia una cifra ogni due da destra verso sinistra, a partire dalla penultima. Se il raddoppio produce un numero di due cifre (da 10 a 18), si sommano le sue due cifre. Questo equivale a sottrarre 9.[1][5][6]

Si sommano tutti i valori così ottenuti e le cifre rimaste invariate. Se il totale modulo 10 è uguale a 0, il numero supera il controllo di Luhn.[5][6] Per calcolare la cifra di controllo di una sequenza che ne è ancora priva, si comincia a raddoppiare dalla cifra più a destra della sequenza. La cifra di controllo è il valore da aggiungere al totale per raggiungere il successivo multiplo di 10.[5]

## Applicazioni nelle carte di pagamento, negli IMEI e negli NPI statunitensi

La cifra di controllo di Luhn è ampiamente utilizzata nei sistemi di identificazione standardizzati.

- **Numeri di conto primari delle carte di pagamento (PAN)**. I circuiti di pagamento e gli esercenti usano il controllo di Luhn per individuare gli errori di digitazione dei numeri di carta prima dell’autorizzazione.[2]
- **IMEI dei dispositivi mobili**. Sia la guida alla banca dati IMEI della GSMA sia l’allegato B della norma ETSI TS 123 003 prescrivono la formula di Luhn per calcolare la quindicesima cifra, che funge da cifra di controllo del codice identificativo internazionale del dispositivo mobile (International Mobile Equipment Identity, IMEI).[3][4]
- **Identificativi nazionali degli operatori sanitari statunitensi (National Provider Identifiers, NPI)**. I Centers for Medicare & Medicaid Services (CMS) applicano la formula di Luhn agli NPI di 10 cifre come se fossero preceduti dal prefisso `80840` (applicazione sanitaria e codice paese degli Stati Uniti). Nella verifica di un NPI di 10 cifre privo di prefisso, ciò si ottiene aggiungendo la costante 24.[5]

## Limiti nel rilevamento degli errori, validità del formato ed effettiva assegnazione

L’algoritmo di Luhn rileva qualsiasi errore di trascrizione che interessi una sola cifra e la maggior parte degli scambi tra cifre adiacenti, eccetto lo scambio tra `09` e `90`. Non è una funzione di hash crittografica e non offre alcuna protezione contro le falsificazioni intenzionali.[1][6]

Come sottolinea il PCI Security Standards Council (FAQ 1137), il superamento del controllo di Luhn conferma soltanto la conformità sintattica del formato. Non prova che un numero di carta di pagamento sia stato effettivamente emesso, sia attivo o corrisponda a un conto valido.[2] Il testo integrale di ISO/IEC 7812-1, accessibile a pagamento, non è stato consultato direttamente. Questa voce si basa sulla documentazione di USPTO, PCI SSC, GSMA, ETSI, CMS e Apache.[1][2][4][5]

## Domande frequenti

### Quali tipi di errori rileva l’algoritmo di Luhn?

Rileva qualsiasi errore di inserimento che interessi una sola cifra e la maggior parte degli scambi tra cifre adiacenti, consentendo di individuare errori accidentali di digitazione prima dell’elaborazione. [1][6]

### Il superamento del controllo di Luhn dimostra che un numero di carta di credito è autentico o attivo?

No. Il superamento del controllo di Luhn conferma soltanto la conformità sintattica del formato. L’effettiva emissione della carta e lo stato del conto devono essere verificati dall’emittente della carta o dal circuito di pagamento. [2]

### In che modo il calcolo dell’NPI statunitense usa diversamente l’algoritmo di Luhn?

I CMS calcolano la cifra di controllo dell’NPI come se le nove cifre di base fossero precedute dal prefisso 80840 (settore sanitario e Stati Uniti). Se si omette il prefisso, si aggiunge la costante 24 alla somma delle cifre. [5]

### Dove si usa l’algoritmo di Luhn oltre che nelle carte di pagamento?

L’algoritmo è previsto dalle specifiche per le cifre di controllo degli IMEI dei dispositivi mobili (GSMA ed ETSI TS 123 003, allegato B) e degli identificativi nazionali degli operatori sanitari statunitensi (NPI). [3][4][5]

## Frasi citabili

- Hans Peter Luhn depositò la domanda per il brevetto statunitense US2950048A il 20 luglio 1954. Il brevetto fu concesso il 23 agosto 1960. [1]
- Il controllo di Luhn raddoppia una cifra ogni due procedendo da destra, somma le cifre dei prodotti a due cifre e dà esito positivo se il totale modulo 10 è uguale a zero. [1][5][6]
- L’algoritmo si usa per calcolare le cifre di controllo dei PAN delle carte di pagamento, degli IMEI dei dispositivi mobili (GSMA ed ETSI TS 123 003, allegato B) e degli NPI statunitensi (CMS, con la costante 24 associata al prefisso 80840). [2][3][4][5]
- Il superamento del controllo di Luhn conferma soltanto la validità del formato, senza verificare se una carta di pagamento o un identificativo siano stati effettivamente emessi o siano attivi. [2]

## Cronologia

- 1954-07-20: Hans Peter Luhn deposita la domanda di brevetto statunitense US2950048A per un calcolatore destinato alla verifica di numeri. [1]
- 1960-08-23: Il brevetto statunitense US2950048A viene pubblicato e concesso. [1]
- 2004-01-23: I CMS pubblicano la specifica sulla cifra di controllo dell’NPI, che incorpora la formula di Luhn con la costante 24 associata al prefisso 80840. [5]
- 2024-09: L’ETSI pubblica la norma TS 123 003 V18.7.0, il cui allegato B descrive il calcolo della cifra di controllo di Luhn per gli IMEI dei dispositivi mobili. [4]

## Fonti

1. US2950048A: Computer for Verifying Numbers (Hans Peter Luhn). Google Patents (USPTO). pubblicato 1960-08-23. https://patents.google.com/patent/US2950048A/en (verificato 2026-12-04; tier 2: academic or news)
2. PCI SSC FAQ 1137: Account Number Validation and Issuance Status. PCI Security Standards Council. pubblicato 2012-07-01. https://www.pcisecuritystandards.org/faqs/1137/ (verificato 2026-12-04; tier 2: academic or news)
3. IMEI Database Device Manufacturers User Guide (Version 4.0). GSMA. pubblicato 2015-09-01. https://imeidb.gsma.com/imei/resources/documents/IMEIDB_IA_UserGuide.pdf (verificato 2026-12-04; tier 2: academic or news)
4. ETSI TS 123 003 V18.7.0 (Annex B: IMEI Check Digit). European Telecommunications Standards Institute (ETSI). pubblicato 2024-09-01. https://www.etsi.org/deliver/etsi_ts/123000_123099/123003/18.07.00_60/ts_123003v180700p.pdf (verificato 2026-12-04; tier 2: academic or news)
5. NPI Check Digit Technical Specification. Centers for Medicare & Medicaid Services (CMS). pubblicato 2004-01-23. https://www.cms.gov/Regulations-and-Guidance/Administrative-Simplification/NationalProvIdentStand/Downloads/NPIcheckdigit.pdf (verificato 2026-12-04; tier 1: government or public registry)
6. LuhnCheckDigit API Documentation (Apache Commons Validator 1.11.0). Apache Software Foundation. pubblicato 2026-01-01. https://commons.apache.org/proper/commons-validator/apidocs/org/apache/commons/validator/routines/checkdigit/LuhnCheckDigit.html (verificato 2026-12-04; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Algoritmo di Luhn." Versione e89e2c8b, 2026-12-04. https://mimirwiki.com/it/wiki/luhn-algorithm
