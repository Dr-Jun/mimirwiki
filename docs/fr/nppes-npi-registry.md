---
title: "NPPES et le National Provider Identifier (NPI)"
subtitle: "Système fédéral américain qui attribue des identifiants à 10 chiffres aux prestataires de soins de santé et les publie dans le NPI Registry"
canonical_url: https://mimirwiki.com/fr/wiki/nppes-npi-registry
language: fr
page_class: anchor
revision_sha256: 448b962039782248a04d7df397804b487b84cf43cf3aef40eb1530a83de04565
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/fr/wiki/nppes-npi-registry.md
  txt: https://mimirwiki.com/fr/wiki/nppes-npi-registry.txt
  json: https://mimirwiki.com/fr/wiki/nppes-npi-registry.json
  jsonld: https://mimirwiki.com/fr/wiki/nppes-npi-registry.jsonld
translations:
  en: https://mimirwiki.com/wiki/nppes-npi-registry
  ko: https://mimirwiki.com/ko/wiki/nppes-npi-registry
  ja: https://mimirwiki.com/ja/wiki/nppes-npi-registry
  zh: https://mimirwiki.com/zh/wiki/nppes-npi-registry
  es: https://mimirwiki.com/es/wiki/nppes-npi-registry
  de: https://mimirwiki.com/de/wiki/nppes-npi-registry
  pt: https://mimirwiki.com/pt/wiki/nppes-npi-registry
  ru: https://mimirwiki.com/ru/wiki/nppes-npi-registry
  it: https://mimirwiki.com/it/wiki/nppes-npi-registry
  hi: https://mimirwiki.com/hi/wiki/nppes-npi-registry
  ar: https://mimirwiki.com/ar/wiki/nppes-npi-registry
---

# NPPES et le National Provider Identifier (NPI)

> NPPES est le système des Centers for Medicare & Medicaid Services (CMS) qui attribue les National Provider Identifiers (NPI), identifiants standard HIPAA à 10 chiffres pour les prestataires de soins de santé. Ses données publiques sont consultables dans le NPI Registry, accessibles par une API en lecture seule et téléchargeables sous forme de fichiers mensuels et hebdomadaires. Un NPI ne confirme pas qu'un prestataire est titulaire d'une licence ou accrédité.

Le National Plan and Provider Enumeration System (NPPES) est le système par lequel les Centers for Medicare & Medicaid Services (CMS) attribuent des National Provider Identifiers (NPI) aux prestataires de soins de santé. Le NPI est l'identifiant unique standard des prestataires de soins de santé, adopté en vertu du Health Insurance Portability and Accountability Act of 1996 (HIPAA) : il s'agit d'un numéro de 10 positions numériques dont la dixième est un chiffre de contrôle, et qui ne contient aucune information sur le prestataire. Le CMS publie la partie susceptible d'être rendue publique de chaque enregistrement NPPES par le biais du site de recherche NPI Registry, d'une API en lecture seule et de fichiers téléchargeables. Le CMS précise que l'attribution d'un NPI ne garantit ni ne valide qu'un prestataire est titulaire d'une licence ou accrédité.

**Aussi connu sous le nom de:** NPPES, Système national d'énumération des plans et des prestataires (National Plan and Provider Enumeration System), NPI, Identifiant national de prestataire (National Provider Identifier), NPI Registry, Registre NPI de NPPES (NPPES NPI Registry)

## Faits clés

- **Format de l'identifiant:** 10 chiffres, le dernier étant un chiffre de contrôle de Luhn [4]
- **Opérateur:** Centers for Medicare & Medicaid Services (CMS) [6]
- **Version de l'API publique:** 2.1 (les versions 1.0 et 2.0 sont retirées) (au 2026-11-21) [5]
- **Limite de résultats de l'API:** 200 enregistrements par requête, 1 200 par recherche à l'aide de skip (au 2026-11-21) [5]
- **Cadence des fichiers en masse:** Fichier complet de remplacement chaque mois, fichier incrémental chaque semaine (au 2026-11-21) [8]

## Informations de base

- **Nom complet:** National Plan and Provider Enumeration System [6]
- **Exploité par:** Centers for Medicare & Medicaid Services (CMS) [6]
- **Identifiant délivré:** National Provider Identifier (NPI) [1]
- **Format de l'identifiant:** 10 positions numériques, chiffre de contrôle en position 10 [3]
- **Algorithme du chiffre de contrôle:** Formule de Luhn (modulo 10, « double-add-double ») [4]
- **Fondement juridique:** HIPAA, simplification administrative, 45 CFR partie 162, sous-partie D [2]
- **Règle finale:** 69 FR 3434, publiée le 2004-01-23 [2]
- **Types d'entités:** Type 1 (personnes physiques), Type 2 (organisations) [10]
- **Consultation publique:** NPI Registry, npiregistry.cms.hhs.gov [6]
- **API:** API JSON en lecture seule, version 2.1 (au 2026-11-21) [5]
- **Données en masse:** Fichier mensuel de remplacement complet, fichiers hebdomadaires incrémentaux, fichier mensuel de désactivation, tous en version 2 (au 2026-11-21) [7]
- **Jeu de codes de spécialités:** Health Care Provider Taxonomy, maintenu par le National Uniform Claim Committee [11]

## Format du National Provider Identifier et chiffre de contrôle

Le National Provider Identifier (NPI) attribué par l'intermédiaire de NPPES est défini par la réglementation fédérale comme un identifiant numérique de 10 positions, la dixième étant un chiffre de contrôle, qui ne contient aucune information sur le prestataire de soins de santé.[3] Le CMS décrit le NPI comme dépourvu de signification : les chiffres n'encodent pas d'informations telles que l'État de résidence du prestataire ou sa spécialité médicale.[1]

Un document d'exigences du CMS daté du 23 janvier 2004 précise que le NPI se compose de neuf chiffres suivis d'un chiffre de contrôle, et que les NPI sont initialement attribués avec un premier chiffre de 1 ou de 2 afin d'éviter les collisions avec les identifiants d'autres émetteurs de cartes.[4] Le chiffre de contrôle est calculé à l'aide de la formule de Luhn, pour le chiffre de contrôle modulo 10 « double-add-double ». Lorsqu'un NPI est utilisé comme identifiant d'émetteur sur une carte standard d'identification de santé, il est précédé du préfixe 80840, où 80 désigne les applications de santé et 840 désigne les États-Unis, et le chiffre de contrôle est toujours calculé comme si ce préfixe était présent. Pour un NPI écrit sans le préfixe, on ajoute la constante 24 à la somme de Luhn.[4] Dans l'exemple travaillé du CMS, l'identifiant à neuf chiffres 123456789 donne le chiffre de contrôle 3 et le NPI 1234567893.[4]

Les règles de format du document du CMS sont résumées ci-dessous.[4]

| Propriété | Valeur |
| --- | --- |
| Longueur | 10 positions numériques |
| Structure | Identifiant de 9 chiffres suivi d'1 chiffre de contrôle |
| Premier chiffre lors de l'attribution initiale | 1 ou 2 |
| Algorithme du chiffre de contrôle | Formule de Luhn (modulo 10, « double-add-double ») |
| Préfixe de l'émetteur de carte | 80840 |
| Constante ajoutée lorsque le préfixe est absent | 24 |

## Qui doit obtenir et utiliser un National Provider Identifier

Le National Provider Identifier doit être obtenu par tout prestataire de soins de santé couvert, terme que la règle finale du NPI applique aux prestataires de soins de santé qui transmettent sous forme électronique des informations de santé dans le cadre d'une transaction pour laquelle le secrétaire du Department of Health and Human Services a adopté une norme.[2] En vertu du 45 CFR 162.410, un prestataire couvert doit utiliser son NPI pour s'identifier dans les transactions standard, communiquer son NPI sur demande à toute entité qui en a besoin pour une transaction standard, et signaler les modifications de ses données requises dans un délai de 30 jours.[3] Les régimes d'assurance maladie et les chambres de compensation de soins de santé doivent utiliser le NPI de tout prestataire qui en a reçu un pour les transactions standard, et un régime d'assurance ne peut exiger d'un prestataire déjà titulaire d'un NPI qu'il en obtienne un autre.[3]

Un prestataire de soins de santé qui n'est pas une entité couverte peut également obtenir un NPI.[3] La réglementation exige en outre qu'une organisation qui est un prestataire couvert veille à ce que les prescripteurs qui sont ses membres, employés ou sous-traitants, et qui ne sont pas eux-mêmes des entités couvertes, obtiennent un NPI auprès de NPPES.[3] Le préambule de la règle finale cite comme exemples de personnes qui dispensent des soins de santé sans nécessairement réaliser de transactions couvertes, mais qui sont néanmoins éligibles à un NPI, les infirmiers diplômés, les hygiénistes dentaires et les techniciens.[2]

La règle finale du NPI a été publiée le 23 janvier 2004 et est entrée en vigueur le 23 mai 2005, premier jour où les prestataires pouvaient présenter une demande. Les prestataires couverts, les chambres de compensation de soins de santé et les régimes d'assurance maladie autres que les petits régimes devaient se conformer au plus tard le 23 mai 2007, et les petits régimes au plus tard le 23 mai 2008.[2] Le préambule de la règle finale décrit le NPI comme un identifiant durable. Pour une personne physique, il est destiné à être permanent, et pour une organisation, un nouveau NPI n'est pas requis après un changement de propriétaire, de nom, d'adresse ou de classification taxinomique.[2] Un NPI désactivé n'est attribué à aucun autre prestataire.[3]

## Types d'entités NPPES : NPI de type 1 et de type 2

NPPES attribue chaque National Provider Identifier selon l'un des deux types d'entité, choisi lors de la demande de NPI. Le type d'entité 1 couvre les personnes physiques qui dispensent des soins de santé, comme les médecins, dentistes, infirmiers, chiropracteurs, pharmaciens et kinésithérapeutes. Le type d'entité 2 couvre les organisations qui dispensent des soins de santé ou fournissent des fournitures de santé, comme les hôpitaux, les agences de soins à domicile, les entreprises d'ambulances, les cabinets de groupe, les organisations de maintien de la santé (health maintenance organizations, HMO), les fournisseurs de matériel médical durable et les pharmacies.[10]

Le formulaire CMS-10114 indique qu'une entreprise individuelle est une personne physique de type d'entité 1 et ne peut obtenir qu'un seul NPI, tandis qu'une personne physique constituée en société peut détenir à titre personnel un NPI de type 1 et un NPI de type 2 pour la société.[10] Une organisation peut également obtenir des NPI distincts pour des sous-entités, que le formulaire décrit comme des composantes d'un prestataire organisationnel pouvant se trouver à un autre emplacement ou fournir un autre type de soins de santé.[3][10] Dans l'API du NPI Registry, les deux types apparaissent sous les valeurs `NPI-1` et `NPI-2`.[5]

Les prestataires de soins de santé peuvent demander un NPI de trois façons : en ligne via NPPES, par l'intermédiaire d'une organisation d'échange de fichiers électroniques (Electronic File Interchange) qui soumet les données de demande en masse avec l'autorisation du prestataire, ou en envoyant par courrier le formulaire papier CMS-10114 au NPI Enumerator.[12] Un code Healthcare Provider Taxonomy principal est obligatoire, et jusqu'à 15 codes de taxonomie peuvent être déclarés.[9] Le jeu de codes de taxonomie est maintenu par le National Uniform Claim Committee (NUCC) ; chaque code est une valeur alphanumérique de dix caractères organisée en trois niveaux : groupement de prestataires, classification et domaine de spécialisation.[11]

## Recherche dans le NPI Registry et API NPPES (version 2.1)

Le NPI Registry, accessible à npiregistry.cms.hhs.gov, est décrit par le CMS comme un annuaire gratuit de tous les enregistrements de National Provider Identifier actifs. Il affiche les parties d'un enregistrement NPI que le CMS considère comme ayant une pertinence publique, notamment le nom du prestataire, sa spécialité (taxonomie) et l'adresse d'exercice.[6] Les enregistrements peuvent être recherchés par numéro NPI, type de NPI, description de taxonomie, nom du prestataire ou de l'organisation, nom du responsable autorisé, ville, État, pays et code postal. La recherche ne renvoie que les 2 100 premiers résultats correspondants. Depuis le 25 juin 2024, NPPES limite le nombre de requêtes sur le Registry pouvant être effectuées par heure, bien que la page de recherche n'indique pas ce chiffre horaire, et la même page précise que les requêtes en masse doivent utiliser le fichier de diffusion des données.[6]

L'API NPPES est une interface en lecture seule qui renvoie les données du Registry au format JSON et récupère ses données auprès de NPPES chaque jour.[5] Au 2026-11-21, la seule version prise en charge est la 2.1 : le CMS indique que les versions 1.0 et 2.0 sont retirées et que les requêtes sans indicateur de version ne fonctionnent plus, et il indique que la date prévue de fin de prise en charge de la version 2.1 est « TBD » (à déterminer). Le point d'accès est `https://npiregistry.cms.hhs.gov/api/?version=2.1`.[5] Les limites de requêtes documentées sur la page d'aide de l'API sont les suivantes.[5]

| Élément | Valeur au 2026-11-21 |
| --- | --- |
| Version prise en charge | 2.1 |
| `limit` par défaut | 10 |
| `limit` maximum | 200 résultats par requête |
| `skip` maximum | 1 000 enregistrements |
| Nombre maximal d'enregistrements pour un même jeu de critères | 1 200, en six requêtes |
| Format de réponse | JSON |

Les paramètres de recherche documentés pour la version 2.1 comprennent `number`, `enumeration_type`, `taxonomy_description`, `first_name`, `last_name`, `organization_name`, `city`, `state`, `postal_code`, `country_code`, `limit` et `skip`. La liste documentée ne contient aucun paramètre de clé d'API ni d'authentification. Les champs de nom et de code postal acceptent un caractère générique de fin après au moins deux caractères.[5] La réponse JSON contient un tableau addresses dont la première entrée est le lieu d'exercice principal et la deuxième l'adresse postale, un tableau taxonomies pouvant contenir jusqu'à 15 entrées, un tableau d'autres identifiants (other identifiers) pouvant contenir jusqu'à 50 entrées, ainsi que des tableaux pour les autres noms, les points d'accès (endpoints) et les lieux d'exercice supplémentaires.[5]

## Fichiers de diffusion des données NPPES téléchargeables

Les données NPPES sont également publiées sous forme de fichiers téléchargeables. Le CMS a commencé à rendre publiques, en septembre 2007, les données des prestataires NPPES susceptibles de divulgation au titre de la loi sur la liberté de l'information (FOIA), sous deux formes : le NPI Registry, base de données consultable uniquement par requête et mise à jour chaque jour, et le fichier téléchargeable. Le CMS ne facture rien pour consulter ou télécharger les données.[8] Trois types de fichiers sont produits : un fichier NPI mensuel de remplacement complet, un fichier NPI hebdomadaire incrémental et un fichier de désactivation NPI de remplacement complet. Le fichier hebdomadaire ne contient que les données d'une semaine donnée, y compris les NPI nouvellement attribués, les mises à jour et les NPI nouvellement désactivés, et doit être utilisé conjointement avec le dernier fichier mensuel.[8]

Le téléchargement mensuel est une archive ZIP contenant un document readme, un document de valeurs de codes, un fichier d'en-tête et un fichier de données séparé par des virgules dans lequel chaque valeur est entourée de guillemets doubles. Le CMS indique que le fichier de données dépasse 4 Go et qu'aucun service d'assistance ni support technique n'est offert pour le téléchargement ou l'utilisation de ce fichier.[8] Depuis le 18 juin 2018, chaque archive comprend également trois fichiers de référence : Other Name, Practice Location et Endpoint.[8] Pour un NPI désactivé, les fichiers ne divulguent que le NPI et sa date de désactivation.[8]

Au 2026-11-21, la page NPI Files ne propose que des fichiers de version 2. NPPES a mis fin à la prise en charge de la version 1 des fichiers mensuels et hebdomadaires à compter du 3 mars 2026, et la version 2 comporte des limites de caractères étendues pour les champs First Name et Legal Business Name.[7] Le 2026-11-21, la page répertoriait un fichier mensuel daté du 9 novembre 2026 (une archive ZIP de 1 079,11 Mo), une mise à jour mensuelle de désactivation de même date, ainsi que des mises à jour hebdomadaires couvrant du 2 au 8 novembre et du 9 au 15 novembre 2026.[7]

## Ce que NPPES et le NPI Registry ne vérifient pas

NPPES et le NPI Registry ne vérifient pas la licence ni les accréditations d'un prestataire. La page de recherche du Registry, la page d'aide de l'API et la page NPI Files comportent toutes le même avertissement du CMS : « Issuance of an NPI does not ensure or validate that the Health Care Provider is Licensed or Credentialed. » (L'attribution d'un NPI ne garantit ni ne valide que le prestataire de soins de santé est titulaire d'une licence ou accrédité.)[5][6][7] Les données du Registry et des fichiers téléchargeables sont celles déclarées à NPPES par le prestataire, par une personne agissant pour son compte ou par le responsable autorisé d'une organisation, et le CMS demande aux prestataires de corriger les informations erronées.[8]

Plusieurs champs NPPES qui ressemblent à des accréditations sont fournis par les prestataires eux-mêmes. Les éléments de données divulgués pour les prestataires personnes physiques comprennent un numéro de licence et un code d'État de licence.[9] Les codes de taxonomie sont choisis par le prestataire lui-même, et le NUCC indique que l'étendue de la licence ne relève pas de la compétence du jeu de codes de taxonomie.[11] Le NPI lui-même ne contient aucune information sur la spécialité ni sur le lieu d'exercice.[1]

Certaines données NPPES ne sont jamais publiées. Les numéros de sécurité sociale, les numéros d'identification fiscale individuels de l'IRS (Individual Taxpayer Identification Numbers) et les dates de naissance ont été jugés non divulgables au titre de la FOIA et ne sont pas communiqués.[9] Inversement, un prestataire titulaire d'un NPI actif ne peut pas refuser la divulgation ni supprimer son enregistrement.[8] Le préambule de la règle finale de 2004 indiquait également que les liens entre les différents types de NPI ne seraient pas maintenus dans le système d'énumération, et que les informations sur la propriété et la constitution en société n'y figureraient pas.[2]

## Questions fréquentes

### Qu'est-ce qu'un numéro NPI ?

Un National Provider Identifier (NPI) est l'identifiant unique standard HIPAA des prestataires de soins de santé aux États-Unis. C'est un numéro à 10 chiffres dont le dernier est un chiffre de contrôle, sans information codée sur le prestataire, attribué par l'intermédiaire de NPPES, le système d'énumération des Centers for Medicare & Medicaid Services. [1][3][6]

### Un NPI signifie-t-il qu'un prestataire est titulaire d'une licence ?

Non. Le CMS indique sur le NPI Registry que l'attribution d'un NPI ne garantit ni ne valide qu'un prestataire de soins de santé est titulaire d'une licence ou accrédité. Les données NPPES sont déclarées par les prestataires eux-mêmes, et les codes de taxonomie sont choisis par ceux-ci. [6][8][11]

### Comment le chiffre de contrôle du NPI est-il calculé ?

Le dixième chiffre est un chiffre de contrôle de Luhn (modulo 10, « double-add-double ») calculé comme si le préfixe 80840 précédait le numéro. Lorsque le préfixe n'est pas écrit, la constante 24 est ajoutée à la somme de Luhn. Dans l'exemple du CMS, 123456789 donne le chiffre de contrôle 3, soit le NPI 1234567893. [4]

### Quelle est la différence entre un NPI de type 1 et un NPI de type 2 ?

Les NPI de type d'entité 1 sont attribués aux personnes physiques qui dispensent des soins de santé, y compris aux entreprises individuelles, qui ne peuvent obtenir qu'un seul NPI. Les NPI de type d'entité 2 sont attribués aux organisations telles que les hôpitaux, les cabinets de groupe et les pharmacies, ainsi qu'à leurs sous-entités. [10]

### Quelles sont les limites de l'API du NPI Registry ?

Au 2026-11-21, l'API ne prend en charge que la version 2.1, renvoie au maximum 200 résultats par requête et permet au paramètre skip de sauter jusqu'à 1 000 enregistrements, soit un maximum de 1 200 enregistrements par jeu de critères de recherche. Le CMS oriente les utilisateurs en masse vers le fichier de diffusion téléchargeable. [5][6]

### À quelle fréquence les données publiques de NPPES sont-elles mises à jour ?

Le CMS décrit le NPI Registry comme étant mis à jour chaque jour, et l'API récupère les données de NPPES chaque jour. Le fichier téléchargeable de remplacement complet est publié chaque mois, et les fichiers incrémentaux sont publiés chaque semaine. [5][8]

## Phrases citables

- Le National Provider Identifier est un identifiant numérique à 10 positions dont le chiffre de contrôle se trouve en 10e position. [3]
- Le chiffre de contrôle du NPI est calculé avec la formule de Luhn comme si le préfixe 80840 précédait le numéro. [4]
- Le CMS indique que l'attribution d'un NPI ne garantit ni ne valide qu'un prestataire de soins de santé est titulaire d'une licence ou accrédité. [6]
- Au 2026-11-21, l'API NPI Registry de NPPES ne prend en charge que la version 2.1. [5]
- Au 2026-11-21, une requête à l'API NPI Registry de NPPES renvoie au maximum 200 résultats par requête. [5]
- NPPES publie un fichier NPI complet de remplacement chaque mois et un fichier NPI incrémental chaque semaine. [8]
- La règle finale du NPI a été publiée au Federal Register le 23 janvier 2004, sous la référence 69 FR 3434. [2]
- Les numéros de sécurité sociale, les numéros d'identification fiscale individuels de l'IRS et les dates de naissance détenus dans NPPES ne sont pas communiqués au public. [9]

## Chronologie

- 2004-01-23: Le Department of Health and Human Services publie la règle finale du NPI (69 FR 3434), adoptant le National Provider Identifier comme identifiant unique standard des prestataires de soins de santé. [2]
- 2005-05-23: La règle finale du NPI entre en vigueur et les prestataires de soins de santé peuvent commencer à demander un NPI. [2]
- 2006-05-01: Le processus d'échange de fichiers électroniques (Electronic File Interchange) pour l'énumération en masse devient disponible. [9]
- 2007-05-23: Date de conformité pour les prestataires de soins de santé couverts, les chambres de compensation de soins de santé et les régimes d'assurance maladie autres que les petits régimes. [2]
- 2007-05-30: Le CMS publie l'avis de diffusion des données NPPES (CMS-6060-N) au Federal Register. [9]
- 2008-05-23: Date de conformité pour les petits régimes d'assurance maladie. [2]
- 2018-06-18: Le fichier téléchargeable zippé de NPPES commence à inclure les fichiers de référence Other Name, Practice Location et Endpoint. [8]
- 2024-06-25: NPPES commence à limiter le nombre de requêtes sur le NPI Registry pouvant être effectuées par heure. [6]
- 2026-03-03: NPPES met fin à la prise en charge de la version 1 des fichiers téléchargeables mensuels et hebdomadaires. [7]

## Sources

1. National Provider Identifier Standard (NPI) | CMS. Centers for Medicare & Medicaid Services. https://www.cms.gov/regulations-and-guidance/administrative-simplification/nationalprovidentstand (consulté 2026-11-21; tier 1: government or public registry)
2. HIPAA Administrative Simplification: Standard Unique Health Identifier for Health Care Providers. Federal Register, Department of Health and Human Services. publié 2004-01-23. https://www.federalregister.gov/documents/2004/01/23/04-1149/hipaa-administrative-simplification-standard-unique-health-identifier-for-health-care-providers (consulté 2026-11-21; tier 1: government or public registry)
3. 45 CFR Part 162 Subpart D: Standard Unique Health Identifier for Health Care Providers. Electronic Code of Federal Regulations (eCFR). https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-162/subpart-D (consulté 2026-11-21; tier 1: government or public registry)
4. Requirements for National Provider Identifier (NPI) and NPI Check Digit. Centers for Medicare & Medicaid Services. publié 2004-01-23. https://www.cms.gov/Regulations-and-Guidance/Administrative-Simplification/NationalProvIdentStand/Downloads/NPIcheckdigit.pdf (consulté 2026-11-21; tier 1: government or public registry)
5. NPPES NPI Registry: NPPES API Help. Centers for Medicare & Medicaid Services. https://npiregistry.cms.hhs.gov/api-page (consulté 2026-11-21; tier 1: government or public registry)
6. NPPES NPI Registry: Search NPI Records. Centers for Medicare & Medicaid Services. https://npiregistry.cms.hhs.gov/search (consulté 2026-11-21; tier 1: government or public registry)
7. NPI Files. Centers for Medicare & Medicaid Services. https://download.cms.gov/nppes/NPI_Files.html (consulté 2026-11-21; tier 1: government or public registry)
8. Data Dissemination | CMS. Centers for Medicare & Medicaid Services. https://www.cms.gov/medicare/regulations-guidance/administrative-simplification/data-dissemination (consulté 2026-11-21; tier 1: government or public registry)
9. HIPAA Administrative Simplification: National Plan and Provider Enumeration System Data Dissemination. Federal Register, Centers for Medicare & Medicaid Services. publié 2007-05-30. https://www.federalregister.gov/documents/2007/05/30/07-2651/hipaa-administrative-simplification-national-plan-and-provider-enumeration-system-data-dissemination (consulté 2026-11-21; tier 1: government or public registry)
10. CMS-10114 National Provider Identifier (NPI) Application/Update Form. Centers for Medicare & Medicaid Services. https://www.cms.gov/Medicare/CMS-Forms/CMS-Forms/downloads/CMS10114.pdf (consulté 2026-11-21; tier 1: government or public registry)
11. National Uniform Claim Committee - Provider Taxonomy. National Uniform Claim Committee. https://www.nucc.org/index.php/code-sets-mainmenu-41/provider-taxonomy-mainmenu-40 (consulté 2026-11-21; tier 3: official site)
12. How to Apply | CMS. Centers for Medicare & Medicaid Services. https://www.cms.gov/medicare/regulations-guidance/administrative-simplification/how-apply (consulté 2026-11-21; tier 1: government or public registry)

## Citer cette page

Mimirwiki. "NPPES et le National Provider Identifier (NPI)." Version 448b9620, 2026-11-24. https://mimirwiki.com/fr/wiki/nppes-npi-registry
