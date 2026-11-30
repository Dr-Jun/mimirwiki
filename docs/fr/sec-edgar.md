---
title: "SEC EDGAR"
subtitle: "Système de dépôt électronique et de diffusion publique de la Securities and Exchange Commission des États-Unis"
canonical_url: https://mimirwiki.com/fr/wiki/sec-edgar
language: fr
page_class: anchor
revision_sha256: 16123f867230f96909037473d9b432288e222dfcde70194176740734d3015087
date_modified: 2026-11-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/fr/wiki/sec-edgar.md
  txt: https://mimirwiki.com/fr/wiki/sec-edgar.txt
  json: https://mimirwiki.com/fr/wiki/sec-edgar.json
  jsonld: https://mimirwiki.com/fr/wiki/sec-edgar.jsonld
translations:
  en: https://mimirwiki.com/wiki/sec-edgar
  ko: https://mimirwiki.com/ko/wiki/sec-edgar
  ja: https://mimirwiki.com/ja/wiki/sec-edgar
  zh: https://mimirwiki.com/zh/wiki/sec-edgar
  es: https://mimirwiki.com/es/wiki/sec-edgar
  de: https://mimirwiki.com/de/wiki/sec-edgar
  pt: https://mimirwiki.com/pt/wiki/sec-edgar
  ru: https://mimirwiki.com/ru/wiki/sec-edgar
  it: https://mimirwiki.com/it/wiki/sec-edgar
  hi: https://mimirwiki.com/hi/wiki/sec-edgar
  ar: https://mimirwiki.com/ar/wiki/sec-edgar
---

# SEC EDGAR

> EDGAR (Electronic Data Gathering, Analysis, and Retrieval) est le principal système de dépôt de la SEC américaine pour les documents relatifs aux valeurs mobilières, dont les formulaires 10-K, 10-Q et 8-K. Sa base publique est consultable gratuitement et chaque déposant possède un identifiant Central Index Key (CIK). Les API JSON de data.sec.gov sont accessibles sans clé d’API, avec une limite de 10 requêtes par seconde pour l’accès automatisé.

EDGAR (Electronic Data Gathering, Analysis, and Retrieval) est le principal système de la Securities and Exchange Commission (SEC) des États-Unis par lequel les sociétés et les autres déposants transmettent des documents en application du Securities Act de 1933, du Securities Exchange Act de 1934, du Trust Indenture Act de 1939 et de l’Investment Company Act de 1940. L’accès à la base de données publique d’EDGAR est gratuit. EDGAR attribue à chaque déposant un identifiant appelé Central Index Key (CIK) et à chaque dépôt accepté un numéro de dépôt (accession number). La SEC publie également l’historique des dépôts et les données financières extraites au format XBRL sous forme de JSON via des API REST sur data.sec.gov, sans authentification ni clé d’API.

**Aussi connu sous le nom de:** EDGAR, Electronic Data Gathering, Analysis, and Retrieval, Base de données EDGAR de la SEC, Système de dépôt EDGAR, data.sec.gov

## Faits clés

- **Exploitant:** Securities and Exchange Commission des États-Unis (EDGAR Business Office) [1]
- **Identifiant du déposant:** Central Index Key (CIK), complété par des zéros à gauche pour atteindre 10 chiffres dans les URL des API [2]
- **Limite de débit des requêtes:** 10 requêtes par seconde et par utilisateur (au 2026-11-21) [3]
- **Authentification des API:** Aucune authentification ni clé d’API requise (au 2026-11-21) [2]
- **Périmètre de la recherche en texte intégral:** Dépôts électroniques depuis 2001 (au 2026-11-21) [6]

## Informations de base

- **Nom complet:** Electronic Data Gathering, Analysis, and Retrieval [1]
- **Exploitant:** Securities and Exchange Commission des États-Unis [1]
- **Service responsable:** EDGAR Business Office [1]
- **Identifiant du déposant:** Central Index Key (CIK) [3]
- **Identifiant du dépôt:** Numéro de dépôt (accession number), par exemple 0001193125-15-118890 [3]
- **Accès public:** Gratuit [1]
- **API de données:** API REST de data.sec.gov renvoyant du JSON : historique des dépôts (submissions), données par concept et par société (company concept), ensemble des données par société (company facts) et données par période calendaire (frames) [2]
- **Authentification des API:** Aucune requise (au 21 novembre 2026) [2]
- **Limite de débit:** 10 requêtes par seconde (au 21 novembre 2026) [3]
- **Horaires de dépôt:** Les jours ouvrables, de 6 h à 22 h, heure de l’Est des États-Unis [3]
- **Périmètre de la recherche en texte intégral:** Dépôts électroniques depuis 2001 [6]
- **Connexion des déposants:** Identifiants d’un compte individuel Login.gov avec authentification multifacteur [7]

## Qu’est-ce que SEC EDGAR et qui y dépose des documents ?

La SEC présente EDGAR (Electronic Data Gathering, Analysis, and Retrieval) comme le principal système utilisé par les sociétés et les autres déposants pour transmettre des documents en application du Securities Act de 1933, du Securities Exchange Act de 1934, du Trust Indenture Act de 1939 et de l’Investment Company Act de 1940.[1] D’après une page de la SEC dont la dernière révision date du 28 novembre 2025, le système traite environ 4 700 dépôts par jour, met 3 000 téraoctets de données à la disposition du public chaque année et accueille en moyenne 40 000 nouveaux déposants par an.[1] L’EDGAR Business Office est le service responsable du système. Il en assure la gouvernance, la planification stratégique et l’assistance aux déposants.[1]

La SEC indique que les sociétés américaines comme étrangères doivent déposer leurs déclarations d’enregistrement, leurs rapports périodiques et leurs autres formulaires par voie électronique dans EDGAR. Toute personne peut consulter et télécharger gratuitement ces informations.[3] Outre les dépôts des sociétés, la base publique contient des informations transmises par des fonds communs de placement, des fonds négociés en bourse, des régimes de rente variable et des particuliers.[1] EDGAR accepte les nouveaux dépôts les jours ouvrables, du lundi au vendredi, de 6 h à 22 h, heure de l’Est des États-Unis. Certains dépôts dont la transmission commence après 17 h 30, heure de l’Est, ou après 22 h pour les formulaires 3, 4 et 5 relatifs à la détention de titres, sont rendus publics le jour ouvrable suivant.[3]

La SEC a commencé à développer un système de diffusion électronique de l’information en 1983 et a ouvert le système EDGAR opérationnel aux déposants volontaires le 15 juillet 1992. Les règles publiées le 23 février 1993 ont rendu le dépôt électronique obligatoire, avec une mise en œuvre progressive à partir du 26 avril 1993. Les règles imposant aux émetteurs étrangers de déposer leurs documents via EDGAR sont entrées en vigueur le 4 novembre 2002.[9] La page de la SEC consacrée à l’accès aux données indique qu’EDGAR a démarré en 1994/1995 et que ses fichiers d’index recensent l’ensemble des dépôts publics à partir du troisième trimestre de 1994.[3]

## Identifiants EDGAR : CIK et numéros de dépôt

Lorsqu’un déposant s’inscrit pour transmettre des documents à la SEC, EDGAR lui attribue un identifiant numérique unique, le Central Index Key (CIK). Chaque CIK reste propre à son déposant et n’est jamais réattribué.[3] Les déposants comprennent des sociétés, des fonds et des particuliers. Plusieurs noms peuvent être associés à un même CIK lorsqu’une société ou un fonds a changé de nom.[3] Dans les URL des API de data.sec.gov, le CIK est écrit sur 10 chiffres, avec des zéros ajoutés à gauche si nécessaire.[2]

Chaque dépôt accepté reçoit un numéro de dépôt (accession number), un identifiant unique attribué automatiquement par EDGAR. Dans l’exemple de la SEC, 0001193125-15-118890, les dix premiers chiffres correspondent au CIK de l’entité qui a transmis le document. Il peut s’agir de la société elle-même ou d’un mandataire chargé du dépôt. Les deux chiffres suivants indiquent l’année, et le dernier groupe représente le numéro d’ordre du dépôt pour ce CIK. La numérotation est généralement remise à zéro au début de l’année civile, avec quelques exceptions.[3] Le tableau ci-dessous résume les deux formats d’identifiant.[2][3]

| Identifiant | Format dans la documentation de la SEC | Élément identifié |
| --- | --- | --- |
| Central Index Key (CIK) | `CIK##########` dans les URL des API, avec des zéros à gauche pour atteindre 10 chiffres | Un déposant (société, fonds ou particulier) |
| Numéro de dépôt (accession number) | `0001193125-15-118890` : CIK de l’entité qui transmet le document, année sur deux chiffres, numéro d’ordre | Un dépôt accepté |

Les documents déposés sont stockés à des chemins construits à partir des deux identifiants. Dans le chemin donné en exemple par la SEC, `/Archives/edgar/data/1122304/000119312515118890/`, le premier répertoire correspond au CIK et le second au numéro de dépôt sans tirets. Ce format est disponible pour les dépôts effectués après le 26 mai 2000. Les répertoires correspondant aux CIK et aux numéros de dépôt peuvent être parcourus. La navigation dans le répertoire parent `/Archives/edgar/data/` est désactivée.[3] La SEC publie également `company_tickers.json`, un fichier qui associe les symboles boursiers, les CIK et les noms des sociétés. Elle le met à jour périodiquement sans garantie d’exactitude ni d’exhaustivité.[3]

## Principaux types de formulaires EDGAR

EDGAR identifie chaque dépôt par un type de formulaire. Le suffixe « /A », comme dans 10-K/A, indique un dépôt modificatif.[5] Les types de formulaires ci-dessous figurent parmi ceux que la SEC décrit dans ses guides sur la recherche de dépôts et sur le formulaire D.[5][11]

| Type de formulaire | Description |
| --- | --- |
| 10-K | Rapport annuel comprenant des états financiers annuels audités |
| 10-Q | Rapport trimestriel comprenant des états financiers trimestriels non audités |
| 8-K | Rapport ponctuel sur des événements ou des informations significatifs, rendu public avant le prochain rapport périodique |
| S-1 | Déclaration d’enregistrement relative à l’offre et à la vente de titres au public, souvent dans le cadre d’une introduction en bourse |
| 4 | Déclaration des changements dans la détention effective de titres par un initié de la société, à déposer dans les deux jours ouvrables suivant l’opération |
| 20-F | Rapport annuel ou déclaration d’enregistrement d’un émetteur privé étranger |
| D | Avis relatif à une offre de titres bénéficiant d’une dispense d’enregistrement au titre de la Regulation D |

Le formulaire D disponible sur EDGAR est un avis d’offre dispensée d’enregistrement dont la Regulation D exige le dépôt auprès de la SEC. Il doit être déposé dans les 15 jours suivant la première vente de titres. D’après une page de la SEC dont la dernière révision date du 24 avril 2026, la SEC ne facture aucun frais pour l’ouverture ou la tenue d’un compte EDGAR, ni pour le dépôt d’un formulaire D initial ou modificatif.[11] Pour déposer un formulaire D, une société doit au préalable disposer d’un compte EDGAR et du CIK qui lui est associé.[11]

Les états financiers figurant dans plusieurs types de formulaires EDGAR sont également disponibles sous forme de données structurées. Les API XBRL de data.sec.gov couvrent les formulaires 10-Q, 10-K, 8-K, 20-F, 40-F et 6-K, ainsi que leurs variantes. La SEC indique qu’elle a exigé l’utilisation de XBRL pour la première fois en 2009.[2] Elle décrit XBRL comme un format fondé sur XML pour la communication des états financiers. Les données peuvent être déposées dans un fichier XML distinct ou intégrées aux rapports HTML sous forme de XBRL en ligne (Inline XBRL).[2]

## API de data.sec.gov, données XBRL par période et règles d’accès équitable de la SEC

Sur data.sec.gov, la SEC héberge des API de type REST qui fournissent les données d’EDGAR au format JSON. Au 21 novembre 2026, ces API ne nécessitent ni authentification ni clé d’API et couvrent l’historique des dépôts de chaque déposant ainsi que les données XBRL issues des états financiers.[2] Les points d’accès documentés sont présentés dans le tableau ci-dessous.[2]

| Point d’accès | Données renvoyées |
| --- | --- |
| `https://data.sec.gov/submissions/CIK##########.json` | Historique des dépôts d’une entité, avec des métadonnées telles que son nom actuel, ses anciens noms, ses places de cotation et ses symboles boursiers |
| `https://data.sec.gov/api/xbrl/companyconcept/CIK##########/us-gaap/AccountsPayableCurrent.json` | Toutes les données XBRL publiées par une société pour un concept donné |
| `https://data.sec.gov/api/xbrl/companyfacts/CIK##########.json` | Données de tous les concepts déclarés par une société, en une seule requête |
| `https://data.sec.gov/api/xbrl/frames/us-gaap/AccountsPayableCurrent/USD/CY2019Q1I.json` | Une donnée par entité déclarante pour la période calendaire demandée |

Le point d’accès `submissions` renvoie les dépôts couvrant au moins une année ou les 1 000 dépôts les plus récents, selon la formule qui en fournit le plus, et indique les fichiers supplémentaires contenant les dépôts antérieurs. Le point d’accès `frames` accepte une période au format `CY####` pour les données annuelles, `CY####Q#` pour les données trimestrielles ou `CY####Q#I` pour les données à une date donnée. Pour chaque entité, il renvoie la donnée qui correspond le mieux à la période calendaire demandée. Les points d’accès XBRL regroupent uniquement les données qui utilisent une taxonomie non personnalisée, telle que us-gaap, ifrs-full, dei ou srt, et qui se rapportent à l’ensemble de l’entité déclarante.[2] Les API sont mises à jour en temps réel à mesure que les dépôts sont diffusés. Le délai de traitement est généralement inférieur à une seconde pour l’historique des dépôts et à une minute pour les données XBRL. Les archives complètes des deux jeux de données (`submissions.zip` et `companyfacts.zip`) sont republiées chaque nuit vers 3 h, heure de l’Est des États-Unis.[2]

L’accès automatisé à EDGAR est soumis aux règles d’accès équitable de la SEC. Au 21 novembre 2026, le débit maximal est de 10 requêtes par seconde et la SEC demande aux clients automatisés d’indiquer un agent utilisateur dans les en-têtes de leurs requêtes. Dans l’exemple fourni, la valeur de l’en-tête `User-Agent` se compose du nom d’une société suivi de l’adresse électronique d’un contact administratif.[3] La limite s’applique à chaque utilisateur quel que soit le nombre de machines utilisées. La SEC se réserve le droit de bloquer les adresses IP qui envoient un nombre excessif de requêtes.[4] Le site data.sec.gov ne prend pas en charge le partage de ressources entre origines (CORS). La SEC indique qu’elle ne peut fournir d’assistance technique pour le développement ou le débogage de scripts de téléchargement.[2]

## EDGAR Next : évolution de l’accès des déposants et de la gestion des comptes

EDGAR Next est le nom donné par la SEC aux modifications des règles et des formulaires concernant l’accès des déposants à EDGAR et la gestion de leurs comptes, adoptées par la Commission le 27 septembre 2024.[8] Ces modifications imposent aux déposants d’habiliter des personnes nommément identifiées à gérer leurs comptes EDGAR. Les personnes qui agissent pour le compte d’un déposant doivent utiliser les identifiants d’un compte individuel obtenu auprès de Login.gov. Les modifications ont également modernisé le formulaire ID, qui sert à demander l’accès à EDGAR, et introduit des API facultatives permettant aux déposants de transmettre des documents, de récupérer des informations et de gérer leurs comptes.[8] L’utilisation du formulaire ID modifié est devenue obligatoire le 24 mars 2025, date d’entrée en vigueur de l’ensemble des modifications. La mise en conformité avec l’ensemble de ces modifications était exigée au plus tard le 15 septembre 2025.[8]

La page de la SEC consacrée à EDGAR Next, dont la dernière révision date du 22 décembre 2025, indique que le respect des exigences d’EDGAR Next est obligatoire pour effectuer des dépôts dans EDGAR et que la période d’inscription est close. Pour avoir accès au système, un déposant doit s’être inscrit à EDGAR Next ou avoir obtenu l’acceptation d’une demande au moyen du formulaire ID le 24 mars 2025 ou après cette date. Un déposant sans accès doit transmettre le formulaire ID sur le site EDGAR Filer Management.[7] La connexion à l’un des trois sites EDGAR (EDGAR Filer Management, EDGAR Online Forms et EDGAR Filing) exige les identifiants d’un compte individuel Login.gov et une authentification multifacteur. Les anciennes méthodes de connexion ont été supprimées.[7] Les API destinées aux déposants font l’objet d’une documentation distincte de celle des API publiques de data.sec.gov. Leurs guides décrivent les jetons d’API des déposants et des utilisateurs.[2]

## Ce qu’un dépôt dans EDGAR ne permet pas d’établir

La présence d’un dépôt dans SEC EDGAR ne signifie pas que la SEC en a vérifié le contenu. La Division of Corporation Finance de la SEC examine les dépôts de manière sélective et précise que cet examen « ne garantit pas que les informations publiées sont complètes et exactes ». La responsabilité de publier des informations complètes et exactes incombe à la société et aux autres personnes qui participent à la préparation de ses dépôts.[10] En vertu de la loi Sarbanes-Oxley de 2002, la Division soumet toute société tenue de publier des rapports à un examen d’une portée variable au moins une fois tous les trois ans. Elle précise qu’elle ne se prononce ni sur le bien-fondé d’une opération ni sur l’adéquation d’un placement à la situation d’un investisseur donné.[10]

Un dépôt dans EDGAR ne constitue pas non plus une preuve d’enregistrement ou d’approbation. Investor.gov, le site de la SEC consacré à l’information des investisseurs, indique qu’un dépôt auprès de la SEC ne confère à une personne physique ou à une entreprise aucun statut d’entité enregistrée auprès de la SEC et que celle-ci ne délivre aucun certificat d’enregistrement.[12] La même page précise que le dépôt d’un formulaire D ne renseigne pas sur l’enregistrement ou l’agrément d’une personne physique ou d’une entreprise auprès de la SEC.[12]

Les outils publics d’EDGAR ont aussi un périmètre limité. La recherche en texte intégral couvre uniquement les dépôts transmis par voie électronique depuis 2001, y compris les pièces jointes telles que les annexes.[6] Certains documents sont encore déposés sur papier et ne sont pas accessibles dans EDGAR. À la demande du déposant, le personnel de la SEC peut retirer ou corriger un dépôt après son acceptation, par exemple si le document a été transmis pour le mauvais déposant ou fait double emploi avec un dépôt antérieur.[3]

## Questions fréquentes

### Qu’est-ce qu’un numéro CIK ?

Le Central Index Key (CIK) est l’identifiant numérique unique qu’EDGAR attribue à un déposant lorsqu’il s’inscrit pour transmettre des documents à la SEC. Les CIK ne sont jamais réattribués. Dans les API de data.sec.gov, ils sont écrits sur 10 chiffres, avec des zéros ajoutés à gauche si nécessaire. [3][2]

### Les API EDGAR de la SEC exigent-elles une clé d’API ?

Non. Au 21 novembre 2026, la SEC indique que les API de data.sec.gov ne nécessitent ni authentification ni clé d’API. Les requêtes automatisées sont limitées à 10 par seconde et la SEC demande aux clients d’indiquer un agent utilisateur dans les en-têtes de leurs requêtes. [2][3]

### La SEC vérifie-t-elle l’exactitude des documents déposés dans EDGAR ?

La Division of Corporation Finance de la SEC examine les dépôts de manière sélective et précise que cet examen ne garantit pas que les informations publiées sont complètes et exactes. Cette responsabilité incombe à la société et aux autres personnes qui participent à la préparation de ses dépôts. [10]

### À quand remontent les dépôts dans EDGAR ?

La SEC indique qu’EDGAR a démarré en 1994/1995 et que ses fichiers d’index recensent les dépôts publics à partir du troisième trimestre de 1994. La recherche en texte intégral couvre les dépôts transmis par voie électronique depuis 2001. [3][6]

### Qu’est-ce qu’EDGAR Next ?

EDGAR Next désigne l’ensemble des modifications des règles et des formulaires concernant l’accès des déposants et la gestion de leurs comptes, adoptées par la SEC le 27 septembre 2024. Ces modifications sont entrées en vigueur le 24 mars 2025 et la mise en conformité était exigée au plus tard le 15 septembre 2025. La connexion à EDGAR exige désormais les identifiants d’un compte individuel Login.gov avec authentification multifacteur. [8][7]

### Quelle est la différence entre les formulaires 10-K, 10-Q et 8-K ?

Le formulaire 10-K est le rapport annuel comprenant les états financiers audités. Le formulaire 10-Q est le rapport trimestriel comprenant les états financiers non audités. Le formulaire 8-K est un rapport ponctuel qui rend publics des événements ou des informations significatifs avant la publication prévue du prochain rapport trimestriel ou annuel. [5]

## Phrases citables

- EDGAR est l’acronyme d’Electronic Data Gathering, Analysis, and Retrieval. [1]
- Les CIK attribués par EDGAR restent propres à chaque déposant et ne sont jamais réattribués. [3]
- Au 21 novembre 2026, les API de la SEC sur data.sec.gov ne nécessitent ni authentification ni clé d’API. [2]
- Au 21 novembre 2026, le débit maximal fixé par la SEC pour l’accès automatisé à EDGAR est de 10 requêtes par seconde. [3]
- La recherche en texte intégral d’EDGAR couvre les dépôts transmis par voie électronique depuis 2001. [6]
- La SEC a adopté les modifications des règles et des formulaires prévues par EDGAR Next le 27 septembre 2024. [8]
- La Division of Corporation Finance de la SEC indique que son examen des dépôts ne garantit pas que les informations publiées sont complètes et exactes. [10]
- Le formulaire D doit être déposé dans les 15 jours suivant la première vente de titres. [11]

## Chronologie

- 1992-07-15: Le système EDGAR devient opérationnel et accessible aux déposants volontaires. [9]
- 1993-02-23: La SEC publie des décisions adoptant des règles provisoires qui imposent le dépôt électronique. [9]
- 1993-04-26: L’intégration progressive des déposants au système EDGAR commence. [9]
- 1994-12-19: La décision no 33-7122 de la SEC rend définitives les règles provisoires d’EDGAR et les rend applicables à l’ensemble des entités américaines enregistrées. [9]
- 1999-06-28: EDGAR commence à accepter les dépôts officiels au format HTML. [9]
- 2002-11-04: Les règles imposant aux émetteurs étrangers d’effectuer leurs dépôts auprès de la SEC via EDGAR entrent en vigueur. [9]
- 2024-09-27: La SEC adopte les modifications des règles et des formulaires prévues par EDGAR Next concernant l’accès des déposants et la gestion de leurs comptes. [8]
- 2025-03-24: Les modifications prévues par EDGAR Next entrent en vigueur et l’utilisation du formulaire ID modifié devient obligatoire. [8]
- 2025-09-15: La mise en conformité avec l’ensemble des modifications des règles et des formulaires prévues par EDGAR Next devient obligatoire. [8]

## Sources

1. SEC.gov | About EDGAR. U.S. Securities and Exchange Commission. https://www.sec.gov/submit-filings/about-edgar (consulté 2026-11-21; tier 1: government or public registry)
2. SEC.gov | EDGAR Application Programming Interfaces (APIs). U.S. Securities and Exchange Commission. https://www.sec.gov/search-filings/edgar-application-programming-interfaces (consulté 2026-11-21; tier 1: government or public registry)
3. SEC.gov | Accessing EDGAR Data. U.S. Securities and Exchange Commission. https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data (consulté 2026-11-21; tier 1: government or public registry)
4. SEC.gov | Developer Resources. U.S. Securities and Exchange Commission. https://www.sec.gov/about/developer-resources (consulté 2026-11-21; tier 1: government or public registry)
5. SEC.gov | Using EDGAR to Research Investments. U.S. Securities and Exchange Commission. https://www.sec.gov/search-filings/edgar-search-assistance/using-edgar-research-investments (consulté 2026-11-21; tier 1: government or public registry)
6. SEC.gov | EDGAR Full Text Search FAQ. U.S. Securities and Exchange Commission. https://www.sec.gov/edgar/search/efts-faq.html (consulté 2026-11-21; tier 1: government or public registry)
7. SEC.gov | EDGAR Next: Improving Filer Access and Account Management. U.S. Securities and Exchange Commission. https://www.sec.gov/submit-filings/improving-edgar/edgar-next-improving-filer-access-account-management (consulté 2026-11-21; tier 1: government or public registry)
8. SEC.gov | SEC Adopts Improvements to EDGAR System to Enhance Security, Filer Access, and Account Management. U.S. Securities and Exchange Commission. publié 2024-09-27. https://www.sec.gov/newsroom/press-releases/2024-155 (consulté 2026-11-21; tier 1: government or public registry)
9. Electronic Filing and EDGAR (October 2006). U.S. Securities and Exchange Commission. publié 2006-10-03. https://www.sec.gov/info/edgar/regoverview.htm (consulté 2026-11-21; tier 1: government or public registry)
10. SEC.gov | Filing Review Process. U.S. Securities and Exchange Commission. https://www.sec.gov/divisions/corpfin/cffilingreview.htm (consulté 2026-11-21; tier 1: government or public registry)
11. SEC.gov | What is Form D?. U.S. Securities and Exchange Commission. https://www.sec.gov/resources-small-businesses/capital-raising-building-blocks/what-form-d (consulté 2026-11-21; tier 1: government or public registry)
12. False Claims of SEC Registration | Investor.gov. U.S. Securities and Exchange Commission, Investor.gov. https://www.investor.gov/protect-your-investments/fraud/types-fraud/false-claims-sec-registration (consulté 2026-11-21; tier 1: government or public registry)

## Citer cette page

Mimirwiki. "SEC EDGAR." Version 16123f86, 2026-11-21. https://mimirwiki.com/fr/wiki/sec-edgar
