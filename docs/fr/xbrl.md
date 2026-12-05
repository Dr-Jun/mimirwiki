---
title: "XBRL (Extensible Business Reporting Language)"
subtitle: "Norme ouverte de reporting numérique pour baliser les données financières et d’entreprise dans un format lisible par machine"
canonical_url: https://mimirwiki.com/fr/wiki/xbrl
language: fr
page_class: concept
revision_sha256: dc872261bfee9633b3e92c10d1b8105ed802f71779b2cab8bfbe932fe29bbe21
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/xbrl.md
  txt: https://mimirwiki.com/fr/wiki/xbrl.txt
  json: https://mimirwiki.com/fr/wiki/xbrl.json
  jsonld: https://mimirwiki.com/fr/wiki/xbrl.jsonld
translations:
  en: https://mimirwiki.com/wiki/xbrl
  ko: https://mimirwiki.com/ko/wiki/xbrl
  ja: https://mimirwiki.com/ja/wiki/xbrl
  zh: https://mimirwiki.com/zh/wiki/xbrl
  es: https://mimirwiki.com/es/wiki/xbrl
  de: https://mimirwiki.com/de/wiki/xbrl
  pt: https://mimirwiki.com/pt/wiki/xbrl
  ru: https://mimirwiki.com/ru/wiki/xbrl
  it: https://mimirwiki.com/it/wiki/xbrl
  hi: https://mimirwiki.com/hi/wiki/xbrl
  ar: https://mimirwiki.com/ar/wiki/xbrl
---

# XBRL (Extensible Business Reporting Language)

> XBRL est une norme ouverte de reporting numérique qui balise les informations financières et d’entreprise afin que les logiciels puissent analyser, valider et comparer automatiquement les chiffres déclarés. Une taxonomie définit les concepts et leurs relations. Un rapport d’instance associe à ces concepts des valeurs, des périodes et des unités. Inline XBRL (iXBRL) intègre les balises XBRL directement dans les documents HTML ou XHTML. Il est exigé notamment par la SEC aux États-Unis et par le règlement ESEF dans l’Union européenne.

L’Extensible Business Reporting Language (XBRL) est une norme mondiale ouverte qui structure les rapports financiers et d’entreprise en associant aux valeurs déclarées des balises lisibles par machine, des définitions et des éléments de contexte.

**Aussi connu sous le nom de:** Extensible Business Reporting Language, iXBRL, Inline XBRL

## Faits clés

- **Organisme responsable de la norme:** XBRL International [1]
- **Éléments principaux:** Taxonomie (concepts) et faits d’instance (valeurs) [2]
- **Inline XBRL 1.1:** Recommandation publiée le 18 novembre 2013 [1]
- **Règles de la SEC américaine:** Règle XBRL de 2009 et règle iXBRL de 2018 (17 CFR §232.405) [3]
- **Obligation dans l’Union européenne:** Règlement ESEF (UE) 2019/815 (XHTML et iXBRL) [5]
- **Taxonomie internationale:** Taxonomie comptable IFRS (IFRS Foundation) [7]

## Informations de base

- **Catégorie:** Norme de reporting numérique des entreprises [2]
- **Principale variante:** Inline XBRL (iXBRL) intégré à des documents HTML ou XHTML [1]
- **Réglementation américaine:** 17 CFR §232.405 (fichier de données interactives) [4]
- **Réglementation de l’Union européenne:** Règlement délégué (UE) 2019/815 de la Commission [5]
- **Supervision dans l’Union européenne:** Autorité européenne des marchés financiers (AEMF, ou ESMA), pour le reporting électronique [6]
- **Taxonomie comptable:** Taxonomie comptable IFRS [7]

## Lien entre les taxonomies et les faits déclarés

XBRL distingue les définitions communes des chiffres propres à chaque entreprise. Une **taxonomie** sert de dictionnaire structuré. Elle définit les concepts utilisés dans les rapports, comme le chiffre d’affaires ou le total de l’actif, ainsi que les libellés, les références et les relations de calcul ou de présentation.[2][7]

Le rapport d’une entreprise fournit des **faits**. Chaque valeur déclarée est associée à un concept de la taxonomie et à des métadonnées de contexte, comme l’entité déclarante, la période comptable, la devise ou l’unité de mesure, et la précision. Cette structure permet aux logiciels d’extraire automatiquement des indicateurs comparables sans avoir à les repérer dans du texte non structuré.[2]

## Inline XBRL (iXBRL), lisible par les personnes et les logiciels

Les documents d’instance XBRL classiques étaient des fichiers XML distincts destinés aux ordinateurs. Les déclarants devaient donc préparer à la fois un rapport HTML lisible par les personnes et une annexe XBRL séparée.[2] **Inline XBRL (iXBRL)**, normalisé par la recommandation Inline XBRL 1.1 de XBRL International du 18 novembre 2013, intègre les balises XBRL lisibles par machine directement dans un document HTML ou XHTML.[1][2]

La présentation et les données structurées figurent dans un même fichier. Les autorités de réglementation et les investisseurs peuvent ainsi consulter les états financiers mis en forme dans un navigateur, tandis que les logiciels peuvent extraire les faits exacts associés aux balises.[1][2]

## Obligations de la SEC américaine et de l’Union européenne (ESEF)

Aux États-Unis, la Securities and Exchange Commission (SEC) a d’abord rendu obligatoire l’usage de données interactives au format XBRL pour le reporting financier par sa règle définitive du 10 février 2009. Elle a ensuite adopté, le 16 août 2018, une règle définitive prévoyant le passage progressif à Inline XBRL pour les sociétés opérationnelles et les fonds concernés.[3][8] Les modalités de dépôt sont codifiées au 17 CFR §232.405.[4]

Dans l’Union européenne, le règlement délégué (UE) 2019/815 de la Commission a établi le format électronique unique européen (European Single Electronic Format, ESEF), sous la supervision de l’Autorité européenne des marchés financiers (AEMF, ou ESMA). Les émetteurs sur les marchés réglementés de l’Union doivent établir leurs rapports financiers annuels au format XHTML et baliser leurs états financiers consolidés établis selon les normes IFRS à l’aide de balises XBRL conformes à la taxonomie comptable IFRS de l’IFRS Foundation.[5][6][7]

## Champ d’application réglementaire et qualité des données

Le périmètre exact des obligations de dépôt, le calendrier de mise en œuvre progressive et les balises d’extension propres à chaque entreprise qui sont autorisées varient selon la juridiction, le type de dépôt et la période comptable.[4][5][6] Même lorsqu’un dépôt respecte la syntaxe XBRL, l’exactitude du balisage et la comparabilité entre entreprises dépendent du choix des concepts appropriés et nécessitent une validation indépendante.[2][7]

## Questions fréquentes

### Comment une taxonomie XBRL s’articule-t-elle avec les faits déclarés ?

La taxonomie définit des concepts et des relations normalisés, par exemple les postes comptables des normes IFRS ou des US GAAP. Chaque rapport associe à ces concepts des valeurs numériques précises, des périodes de référence et des unités. [2][7]

### Qu’apporte Inline XBRL (iXBRL) par rapport au XBRL classique ?

iXBRL intègre les balises XBRL lisibles par machine directement dans le fichier HTML ou XHTML destiné à la lecture. Il permet ainsi de réunir la présentation et les données XML dans un seul document. [1][2]

### Comment la SEC américaine et l’Union européenne utilisent-elles XBRL ?

La SEC exige le dépôt de données interactives au format Inline XBRL en application du 17 CFR §232.405. Dans l’Union européenne, le règlement ESEF (2019/815) impose des rapports financiers annuels au format XHTML et le balisage XBRL des états financiers consolidés établis selon les normes IFRS. [3][4][5][6]

### XBRL garantit-il automatiquement la comparabilité des chiffres balisés de deux entreprises ?

Non. XBRL normalise la structure des données, mais l’exactitude du balisage et l’usage de balises d’extension propres à chaque entreprise varient selon le déclarant. La comparabilité doit donc être vérifiée séparément. [2][7]

## Phrases citables

- XBRL relie les concepts définis dans une taxonomie aux faits propres à chaque entreprise, qui comportent des valeurs, des périodes et des unités. [2][7]
- Inline XBRL (iXBRL 1.1, publié le 18 novembre 2013) intègre les balises XBRL dans le HTML ou le XHTML, ce qui permet aux personnes et aux logiciels de lire le même document. [1][2]
- La SEC américaine a adopté XBRL en 2009 et a organisé le passage des déclarants concernés à Inline XBRL par sa règle du 16 août 2018, codifiée au 17 CFR §232.405. [3][4][8]
- En vertu du règlement délégué (UE) 2019/815 (ESEF), les émetteurs sur les marchés réglementés établissent leurs rapports financiers annuels au format XHTML et utilisent des balises XBRL pour leurs états financiers consolidés établis selon les normes IFRS. [5][6][7]

## Chronologie

- 2009-02-10: La SEC américaine publie sa règle définitive adoptant les données interactives au format XBRL pour le reporting financier (74 FR 6776). [8]
- 2013-11-18: XBRL International publie la recommandation Inline XBRL 1.1. [1]
- 2018-08-16: La SEC américaine publie sa règle définitive prévoyant le passage progressif des déclarants concernés à Inline XBRL (83 FR 40846). [3]
- 2019-05-29: L’Union européenne publie le règlement délégué (UE) 2019/815 de la Commission, qui établit le format ESEF. [5]

## Sources

1. Inline XBRL Part 1: Specification 1.1. XBRL International. publié 2013-11-18. https://www.xbrl.org/Specification/inlinexbrl-part1/REC-2013-11-18/inlinexbrl-part1-REC-2013-11-18.html (consulté 2026-12-04; tier 2: academic or news)
2. XBRL and iXBRL: Choosing the Right Format. XBRL International. publié 2019-10-10. https://www.xbrl.org/guidance/xbrl-and-ixbrl/ (consulté 2026-12-04; tier 2: academic or news)
3. Inline XBRL Filing of Tagged Data (SEC Final Rule, 83 FR 40846). U.S. Federal Register (govinfo.gov). publié 2018-08-16. https://www.govinfo.gov/content/pkg/FR-2018-08-16/html/2018-14365.htm (consulté 2026-12-04; tier 1: government or public registry)
4. 17 CFR §232.405: Interactive Data File Submissions. Electronic Code of Federal Regulations (eCFR). publié 2026-12-04. https://www.ecfr.gov/current/title-17/chapter-II/part-232/subject-group-ECFR6529c71dfe2cdfb/section-232.405 (consulté 2026-12-04; tier 1: government or public registry)
5. Commission Delegated Regulation (EU) 2019/815 (ESEF). EUR-Lex (European Union). publié 2019-05-29. https://eur-lex.europa.eu/eli/reg_del/2019/815/oj/eng (consulté 2026-12-04; tier 1: government or public registry)
6. European Single Electronic Format (ESEF) Electronic Reporting. European Securities and Markets Authority (ESMA). publié 2026-01-01. https://www.esma.europa.eu/issuer-disclosure/electronic-reporting (consulté 2026-12-04; tier 1: government or public registry)
7. IFRS Accounting Taxonomy. IFRS Foundation. publié 2026-01-01. https://www.ifrs.org/issued-standards/ifrs-taxonomy/ (consulté 2026-12-04; tier 2: academic or news)
8. Interactive Data to Improve Financial Reporting (SEC Final Rule, 74 FR 6776). U.S. Federal Register (govinfo.gov). publié 2009-02-10. https://www.govinfo.gov/content/pkg/FR-2009-02-10/html/E9-2334.htm (consulté 2026-12-04; tier 1: government or public registry)

## Citer cette page

Mimirwiki. "XBRL (Extensible Business Reporting Language)." Version dc872261, 2026-12-04. https://mimirwiki.com/fr/wiki/xbrl
