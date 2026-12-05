---
title: "Algorithme de Luhn"
subtitle: "Formule de calcul d’un chiffre de contrôle modulo 10 pour détecter les erreurs de saisie dans les identifiants décimaux"
canonical_url: https://mimirwiki.com/fr/wiki/luhn-algorithm
language: fr
page_class: concept
revision_sha256: cb7e68bd751e6d8953750ccb656447904974430d56cc3ed953af38b746826052
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/luhn-algorithm.md
  txt: https://mimirwiki.com/fr/wiki/luhn-algorithm.txt
  json: https://mimirwiki.com/fr/wiki/luhn-algorithm.json
  jsonld: https://mimirwiki.com/fr/wiki/luhn-algorithm.jsonld
translations:
  en: https://mimirwiki.com/wiki/luhn-algorithm
  ko: https://mimirwiki.com/ko/wiki/luhn-algorithm
  ja: https://mimirwiki.com/ja/wiki/luhn-algorithm
  zh: https://mimirwiki.com/zh/wiki/luhn-algorithm
  es: https://mimirwiki.com/es/wiki/luhn-algorithm
  de: https://mimirwiki.com/de/wiki/luhn-algorithm
  pt: https://mimirwiki.com/pt/wiki/luhn-algorithm
  ru: https://mimirwiki.com/ru/wiki/luhn-algorithm
  it: https://mimirwiki.com/it/wiki/luhn-algorithm
  hi: https://mimirwiki.com/hi/wiki/luhn-algorithm
  ar: https://mimirwiki.com/ar/wiki/luhn-algorithm
---

# Algorithme de Luhn

> L’algorithme de Luhn est une formule de contrôle modulo 10 qui détecte les erreurs accidentelles de saisie dans les identifiants numériques. Son inventeur, Hans Peter Luhn, chercheur chez IBM, a déposé la demande de brevet US2950048A le 20 juillet 1954. Le brevet a été délivré le 23 août 1960. L’algorithme double un chiffre sur deux en partant de la droite, additionne les chiffres obtenus et vérifie que la somme est divisible par 10. Il vérifie uniquement le format des numéros de carte (PAN), des identifiants d’appareils mobiles (IMEI) et des identifiants nationaux des prestataires de soins aux États-Unis (NPI).

L’algorithme de Luhn, aussi appelé formule de doublement et d’addition modulo 10, est une méthode simple de somme de contrôle inventée par Hans Peter Luhn. Il utilise un chiffre de contrôle placé en fin de numéro pour détecter les erreurs accidentelles de transcription dans les identifiants décimaux.

**Aussi connu sous le nom de:** Formule de Luhn, Algorithme modulo 10, Contrôle modulo 10

## Faits clés

- **Inventeur:** Hans Peter Luhn (IBM) [1]
- **Brevet américain:** US2950048A (demande déposée le 20 juillet 1954, brevet délivré le 23 août 1960) [1]
- **Méthode:** Chiffre de contrôle calculé par doublement et addition modulo 10 [5]
- **Principales applications:** PAN des cartes de paiement, IMEI des appareils mobiles et NPI aux États-Unis [2]
- **Règle du préfixe NPI:** Calcul avec le préfixe 80840, qui ajoute la constante 24 [5]
- **Limite de la validation:** Seul le format est vérifié. L’attribution effective de l’identifiant reste à confirmer. [2]

## Informations de base

- **Catégorie:** Algorithme de somme de contrôle et de calcul d’un chiffre de contrôle [6]
- **Inventeur:** Hans Peter Luhn [1]
- **Numéro de brevet:** US2950048A [1]
- **Module:** 10 [5]
- **Norme de télécommunications:** ETSI TS 123 003, annexe B (IMEI) [4]
- **Spécification du secteur de la santé:** Spécification du chiffre de contrôle du NPI publiée par les CMS [5]

## Origine et historique du brevet

L’algorithme de Luhn a été inventé par Hans Peter Luhn. La demande de brevet américain US2950048A, intitulée « Computer for Verifying Numbers » (calculateur de vérification de numéros), a été déposée le 20 juillet 1954. Le brevet a été délivré le 23 août 1960.[1] Conçue pour détecter rapidement et à faible coût les erreurs dans les enregistrements numériques, la formule est entrée dans le domaine public et est devenue une méthode standard de calcul des chiffres de contrôle dans la finance, les télécommunications et la santé.[1][4][5]

## Étapes du calcul modulo 10

Pour valider une suite de chiffres qui comprend déjà son chiffre de contrôle final, l’algorithme double un chiffre sur deux de droite à gauche, en commençant par l’avant-dernier. Lorsque le doublement donne un nombre à deux chiffres (de 10 à 18), on additionne ses deux chiffres, ce qui revient à soustraire 9 au nombre obtenu.[1][5][6]

On additionne toutes les valeurs obtenues et les chiffres restés inchangés. Le numéro satisfait au contrôle de Luhn si le total modulo 10 est égal à 0.[5][6] Pour calculer le chiffre de contrôle d’un numéro qui en est dépourvu, on commence le doublement par le chiffre le plus à droite. Le chiffre de contrôle est alors la valeur à ajouter pour atteindre le premier multiple de 10 supérieur ou égal au total.[5]

## Applications aux cartes de paiement, aux IMEI et aux NPI américains

Le chiffre de contrôle de Luhn est largement utilisé dans les systèmes d’identification normalisés.

- **Numéros de compte principaux (PAN) des cartes de paiement.** Les réseaux de paiement et les commerçants utilisent le contrôle de Luhn pour détecter les erreurs de saisie dans les numéros de carte avant l’autorisation du paiement.[2]
- **Identifiants IMEI des appareils mobiles.** Le guide d’utilisation de la base de données IMEI de la GSMA et l’annexe B de la norme ETSI TS 123 003 prescrivent la formule de Luhn pour calculer le chiffre de contrôle de l’identifiant international d’équipement mobile (International Mobile Equipment Identity, IMEI), situé en 15e position.[3][4]
- **Identifiants nationaux des prestataires de soins aux États-Unis (National Provider Identifiers, NPI).** Les Centers for Medicare & Medicaid Services (CMS) appliquent la formule de Luhn aux NPI à 10 chiffres comme s’ils étaient précédés de `80840` (application de santé et code pays des États-Unis). Lors de la validation d’un NPI à 10 chiffres sans ce préfixe, ils ajoutent la constante 24.[5]

## Limites de la détection des erreurs et portée du contrôle de format

L’algorithme de Luhn détecte toute erreur de transcription portant sur un seul chiffre et la plupart des inversions de deux chiffres adjacents, à l’exception de l’inversion entre `09` et `90`. Il ne constitue pas une fonction de hachage cryptographique et n’offre aucune protection contre la falsification délibérée.[1][6]

Comme le souligne le PCI Security Standards Council dans sa FAQ 1137, la réussite du contrôle de Luhn atteste uniquement la conformité syntaxique du numéro. Elle ne permet pas d’établir qu’un numéro de carte de paiement a effectivement été émis, qu’il est actif ou qu’il est associé à un compte valide.[2] Le texte intégral de la norme ISO/IEC 7812-1, dont l’accès est payant, n’a pas été consulté directement. Cet article s’appuie sur la documentation de l’USPTO, du PCI SSC, de la GSMA, de l’ETSI, des CMS et d’Apache.[1][2][4][5]

## Questions fréquentes

### Quels types d’erreurs l’algorithme de Luhn détecte-t-il ?

Il détecte toute erreur de saisie portant sur un seul chiffre et la plupart des inversions de deux chiffres adjacents. Il permet ainsi de repérer les fautes de frappe avant le traitement. [1][6]

### La réussite du contrôle de Luhn prouve-t-elle qu’un numéro de carte de crédit existe ou qu’il est actif ?

Non. Le contrôle de Luhn vérifie uniquement la conformité du format. L’émission effective de la carte et l’état du compte doivent être vérifiés par l’émetteur de la carte ou par le réseau de paiement. [2]

### Quelle particularité présente l’application de l’algorithme de Luhn au NPI américain ?

Les CMS calculent le chiffre de contrôle du NPI comme si les neuf chiffres de base étaient précédés du préfixe 80840 (santé et États-Unis). Lorsque le préfixe est omis, on ajoute la constante 24 à la somme des chiffres. [5]

### Dans quels autres domaines l’algorithme de Luhn est-il utilisé ?

Il est prescrit pour le calcul du chiffre de contrôle des IMEI d’appareils mobiles (GSMA et ETSI TS 123 003, annexe B) et des identifiants nationaux des prestataires de soins aux États-Unis (NPI). [3][4][5]

## Phrases citables

- Hans Peter Luhn a déposé la demande de brevet américain US2950048A le 20 juillet 1954. Le brevet a été délivré le 23 août 1960. [1]
- Le contrôle de Luhn double un chiffre sur deux de droite à gauche, additionne les deux chiffres de chaque produit à deux chiffres et valide le numéro si le total modulo 10 est égal à zéro. [1][5][6]
- L’algorithme sert à calculer les chiffres de contrôle des PAN de cartes de paiement, des IMEI d’appareils mobiles (GSMA et ETSI TS 123 003, annexe B) et des NPI américains (les CMS emploient la constante 24 associée au préfixe 80840). [2][3][4][5]
- La réussite du contrôle de Luhn confirme uniquement la validité du format. Elle ne permet pas de vérifier qu’une carte de paiement ou un identifiant a effectivement été émis ou est actif. [2]

## Chronologie

- 1954-07-20: Hans Peter Luhn dépose la demande de brevet américain US2950048A pour un calculateur de vérification de numéros. [1]
- 1960-08-23: Le brevet américain US2950048A est publié et délivré. [1]
- 2004-01-23: Les CMS publient la spécification du chiffre de contrôle du NPI, qui intègre la formule de Luhn et la constante 24 associée au préfixe 80840. [5]
- 2024-09: L’ETSI publie la version V18.7.0 de la norme TS 123 003, dont l’annexe B détaille le calcul du chiffre de contrôle de Luhn pour les IMEI d’appareils mobiles. [4]

## Sources

1. US2950048A: Computer for Verifying Numbers (Hans Peter Luhn). Google Patents (USPTO). publié 1960-08-23. https://patents.google.com/patent/US2950048A/en (consulté 2026-12-04; tier 2: academic or news)
2. PCI SSC FAQ 1137: Account Number Validation and Issuance Status. PCI Security Standards Council. publié 2012-07-01. https://www.pcisecuritystandards.org/faqs/1137/ (consulté 2026-12-04; tier 2: academic or news)
3. IMEI Database Device Manufacturers User Guide (Version 4.0). GSMA. publié 2015-09-01. https://imeidb.gsma.com/imei/resources/documents/IMEIDB_IA_UserGuide.pdf (consulté 2026-12-04; tier 2: academic or news)
4. ETSI TS 123 003 V18.7.0 (Annex B: IMEI Check Digit). European Telecommunications Standards Institute (ETSI). publié 2024-09-01. https://www.etsi.org/deliver/etsi_ts/123000_123099/123003/18.07.00_60/ts_123003v180700p.pdf (consulté 2026-12-04; tier 2: academic or news)
5. NPI Check Digit Technical Specification. Centers for Medicare & Medicaid Services (CMS). publié 2004-01-23. https://www.cms.gov/Regulations-and-Guidance/Administrative-Simplification/NationalProvIdentStand/Downloads/NPIcheckdigit.pdf (consulté 2026-12-04; tier 1: government or public registry)
6. LuhnCheckDigit API Documentation (Apache Commons Validator 1.11.0). Apache Software Foundation. publié 2026-01-01. https://commons.apache.org/proper/commons-validator/apidocs/org/apache/commons/validator/routines/checkdigit/LuhnCheckDigit.html (consulté 2026-12-04; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Algorithme de Luhn." Version cb7e68bd, 2026-12-04. https://mimirwiki.com/fr/wiki/luhn-algorithm
