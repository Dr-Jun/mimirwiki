---
title: "Schema.org"
subtitle: "Vocabulaire partagé de données structurées pour le balisage des pages web destiné aux moteurs de recherche et à d'autres applications"
canonical_url: https://mimirwiki.com/fr/wiki/schema-org
language: fr
page_class: anchor
revision_sha256: 47ed236172bffd8c2fa1b993c769bbbcf52475d8d724dfa1b7d67f631ab31da1
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/fr/wiki/schema-org.md
  txt: https://mimirwiki.com/fr/wiki/schema-org.txt
  json: https://mimirwiki.com/fr/wiki/schema-org.json
  jsonld: https://mimirwiki.com/fr/wiki/schema-org.jsonld
translations:
  en: https://mimirwiki.com/wiki/schema-org
  ko: https://mimirwiki.com/ko/wiki/schema-org
  ja: https://mimirwiki.com/ja/wiki/schema-org
  zh: https://mimirwiki.com/zh/wiki/schema-org
  es: https://mimirwiki.com/es/wiki/schema-org
  de: https://mimirwiki.com/de/wiki/schema-org
  pt: https://mimirwiki.com/pt/wiki/schema-org
  ru: https://mimirwiki.com/ru/wiki/schema-org
  it: https://mimirwiki.com/it/wiki/schema-org
  hi: https://mimirwiki.com/hi/wiki/schema-org
  ar: https://mimirwiki.com/ar/wiki/schema-org
---

# Schema.org

> Schema.org est un vocabulaire partagé de données structurées fondé en 2011 par Google, Microsoft, Yahoo et Yandex pour décrire des entités telles que des produits, des recettes, des événements ou des organisations sur les pages web. Les éditeurs l'encodent en JSON-LD, Microdata ou RDFa. Depuis la version 30.1 (2026-09-16), le vocabulaire définit 826 types et 1 540 propriétés, sous licence CC BY-SA 3.0.

Schema.org est un vocabulaire collaboratif de types et de propriétés utilisé pour intégrer des données structurées dans les pages web à l'intention des moteurs de recherche et d'autres applications. Fondé en 2011 par Google, Microsoft, Yahoo et Yandex, le projet maintient une hiérarchie partagée à héritage multiple dérivée de RDF Schema et publie sa représentation machine canonique en RDF/Turtle. Les éditeurs de sites web encodent les termes Schema.org dans les pages HTML au moyen de JSON-LD, de Microdata ou de RDFa. Depuis la version 30.1 (publiée le 2026-09-16), le vocabulaire définit 826 types, 1 540 propriétés, 19 types de données, 96 énumérations et 544 membres d'énumération. L'évolution au quotidien est coordonnée par le groupe communautaire W3C Schema.org Community Group et son dépôt public GitHub, tandis qu'un comité de pilotage (Steering Group) approuve les versions officielles.

**Aussi connu sous le nom de:** schema.org, Vocabulaire Schema.org, Balisage Schema

## Faits clés

- **Fondé:** 2011 (Google, Microsoft, Yahoo, Yandex) [4]
- **Dernière version:** Version 30.1 (2026-09-16) (au 2026-11-23) [2]
- **Taille du vocabulaire:** 826 types, 1 540 propriétés, 19 types de données, 96 énumérations, 544 membres d'énumération (au 2026-11-23) [3]
- **Encodages pris en charge:** JSON-LD, Microdata, RDFa [5]
- **Licence du schéma:** Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0) [6]

## Informations de base

- **Type:** Vocabulaire partagé de données structurées pour le Web [1]
- **Fondé:** 2011 [4]
- **Entreprises fondatrices:** Google, Microsoft, Yahoo, Yandex [1]
- **Gouvernance:** Comité de pilotage de Schema.org (Steering Group) et groupe communautaire W3C Schema.org Community Group [1]
- **Président du comité de pilotage:** R.V. Guha (au 2026-11-23) [1]
- **Groupe communautaire:** W3C Schema.org Community Group (510 participants ; lancé le 2015-03-31) (au 2026-11-23) [7]
- **Dernière version:** Version 30.1 (2026-09-16) (au 2026-11-23) [2]
- **Taille du vocabulaire:** 826 types, 1 540 propriétés, 19 types de données, 96 énumérations, 544 membres d'énumération (au 2026-11-23) [3]
- **Représentation canonique:** RDF/Turtle [4]
- **Formats de balisage:** JSON-LD, Microdata, RDFa [5]
- **Licences:** CC BY-SA 3.0 (schémas, documentation, exemples) ; Apache-2.0 (logiciel du site) [6]
- **Dépôt:** github.com/schemaorg/schemaorg (5 741 commits, 6,3 k étoiles) (au 2026-11-23) [8]

## Qu'est-ce que Schema.org

Schema.org est une activité collaborative communautaire qui crée, maintient et promeut des schémas pour les données structurées sur Internet.[1] Google, Microsoft, Yahoo et Yandex ont fondé Schema.org en 2011 comme un effort commun, dans l'esprit des [sitemaps](https://mimirwiki.com/fr/wiki/sitemaps) (`sitemaps.org`), afin que les webmestres puissent adopter un même vocabulaire de balisage compris par les principaux moteurs de recherche.[4][6] Le nom de domaine `schema.org` a été apporté par le projet OpenDomain.[6]

Les éléments HTML standard indiquent aux navigateurs comment afficher le contenu d'une page, par exemple en mettant en forme un titre avec un élément `h1`, sans préciser le type d'entité sous-jacent.[5] Schema.org ajoute des étiquettes explicites lisibles par machine pour des entités telles que des films, des personnes, des organisations, des produits et des événements, afin que les moteurs de recherche et d'autres logiciels interprètent le contenu des pages de manière cohérente d'un site à l'autre, en réduisant la dépendance à une extraction automatique sujette aux erreurs.[5][6] De nombreux termes initiaux s'inspirent de travaux antérieurs, notamment Microformats, FOAF et OpenCyc.[6]

Schema.org est une initiative collaborative qui documente les schémas pris en charge par les moteurs de recherche participants, distincte des organismes de normalisation officiels tels que le W3C ou l'IETF.[6] Les pages web rédigées dans n'importe quelle langue peuvent inclure du balisage Schema.org, tandis que les termes du vocabulaire et la documentation du site Schema.org sont rédigés en anglais.[6] Comme des protocoles tels que Facebook Open Graph, Schema.org permet un balisage granulaire décrivant plusieurs entités et composants distincts sur une même page web.[6]

## Modèle de données et structure du vocabulaire de Schema.org

Schema.org utilise un modèle de données générique dérivé de RDF Schema, lui-même dérivé de CycL.[4] Ses schémas sont organisés en une hiérarchie de types à héritage multiple, dans laquelle chaque type peut hériter de propriétés de plusieurs types parents.[4] Le type le plus général est `Thing`, qui fournit des propriétés de base telles que `name`, `description`, `url` et `image`, tandis que les types plus spécifiques héritent de parents plus généraux ; par exemple, `LocalBusiness` est un sous-type à la fois de `Place` et de `Organization`.[5]

Les propriétés de Schema.org peuvent avoir plusieurs domaines (`domainIncludes`) et plusieurs plages (`rangeIncludes`), un choix de conception pragmatique qui évite de créer des types intermédiaires artificiels uniquement pour regrouper des propriétés.[4] Grâce à des types de méta-niveau tels que `Class` et `Property`, le schéma permet la réflexion et peut représenter ses propres définitions.[4] La représentation canonique lisible par machine de Schema.org est publiée en RDF/Turtle, avec d'autres formats lisibles par machine tels que RDF et [JSON-LD](https://mimirwiki.com/fr/wiki/json-ld), disponibles sur la page de documentation pour développeurs.[3][4]

Depuis la version 30.1, publiée le 2026-09-16 (consultée le 2026-11-23), Schema.org définit les composantes suivantes du vocabulaire.[2][3]

| Composante | Nombre (version 30.1, au 2026-11-23) |
| --- | --- |
| Types | 826 |
| Propriétés | 1 540 |
| Types de données | 19 |
| Énumérations | 96 |
| Membres d'énumération | 544 |

Les groupes de types couramment utilisés comprennent les œuvres créatives (`CreativeWork`, `Book`, `Movie`, `MusicRecording`, `Recipe`, `TVSeries`), les objets multimédias intégrés (`AudioObject`, `ImageObject`, `VideoObject`), `Event`, les entités de santé et médicales (`MedicalEntity`), `Organization`, `Person`, `Place` (`LocalBusiness`, `Restaurant`), `Product` et `Offer` (`AggregateOffer`), `Review` et `AggregateRating`, ainsi que `Action`, auxquels s'ajoutent des types de données primitifs pour des valeurs telles que le texte et les nombres.[3] Les propriétés de liaison générales incluent `mainEntity` et `mainEntityOfPage`, qui identifient l'entité principale décrite par une page, ainsi que `url`, `sameAs` et `about`.[4]

Schema.org suit un modèle de conformité pragmatique fondé sur la loi de Postel, et traite les associations entre types et propriétés comme des recommandations.[4] Une même description d'entité peut combiner des propriétés provenant de plusieurs types indépendants, comme `Book` et `Product`, et les éditeurs fournissent souvent des chaînes de texte brut ou des URL là où des types d'entités structurés sont attendus ; des types tels que `Role` et `URL` peuvent être utilisés avec n'importe quelle propriété.[4][5] Toute propriété peut porter plusieurs valeurs, qui représentent par défaut un ensemble non ordonné selon les triplets RDF.[4] Lorsque des sémantiques d'ordre ou de collection sont nécessaires, les éditeurs peuvent utiliser des listes RDF (`rdf:List`, exprimées avec `@list` en JSON-LD) ou des conteneurs RDF (`rdf:Seq`, `rdf:Bag`, `rdf:Alt`), la plage attendue de la propriété s'appliquant aux éléments individuels de la collection pour les analyseurs qui les prennent en charge.[4]

Schema.org regroupe les domaines spécialisés dans des sections hébergées (`auto`, `bib`, `health-lifesci`, `meta` et `pending`) qui servent de vues sur un ensemble unique de définitions.[3] Les termes en cours de discussion se trouvent dans `pending` et peuvent changer avant d'atteindre un consensus, `meta` contient le vocabulaire interne des définitions techniques et des fonctions du site, et `attic` archive les termes obsolètes ou non retenus que les éditeurs sont invités à ne pas utiliser.[3] Contrairement aux termes principaux, `pending`, `meta` et `attic` peuvent être mis à jour sans publication complète.[3] Des extensions externes indépendantes, comme le vocabulaire web GS1 et Croissant (un vocabulaire de métadonnées communautaire pour les jeux de données d'apprentissage automatique), étendent Schema.org sans approbation officielle du comité de pilotage.[3]

## Encodages et identifiants des termes de Schema.org

Les termes de Schema.org peuvent être intégrés dans les pages web au moyen de trois formats de sérialisation principaux : [JSON-LD](https://mimirwiki.com/fr/wiki/json-ld), Microdata et RDFa.[4][5][6] Schema.org a d'abord privilégié Microdata comme choix pragmatique au lancement du projet, puis a étendu sa documentation et ses exemples à RDFa et JSON-LD, en notant que des tâches telles que le mélange de vocabulaires ou l'inversion de relations entre propriétés sont plus difficiles avec Microdata.[6]

| Format | Mécanisme d'encodage | Spécification et remarques |
| --- | --- | --- |
| JSON-LD | Objet JSON intégré dans des éléments HTML `script` avec `type="application/ld+json"`, utilisant `@context` et `@type` | Recommandation du W3C (`JSON-LD 1.1` publiée le 2020-07-16, remplaçant `JSON-LD 1.0` du 2014-01-16) ; compatible à 100 % avec JSON (RFC 8259) et interopérable avec les graphes RDF |
| Microdata | Attributs HTML5 en ligne `itemscope`, `itemtype` et `itemprop` sur les éléments de contenu, avec des blocs `itemscope` imbriqués pour les éléments intégrés | Introduit avec HTML5 ; les types d'éléments sont donnés sous forme d'URL Schema.org telles que `https://schema.org/Movie` |
| RDFa (RDFa Lite) | Attributs HTML en ligne `vocab="https://schema.org/"`, `typeof` et `property` sur les éléments de contenu | Correspond presque de façon isomorphe à Microdata (`itemprop` devient `property`, `itemtype` devient `typeof`, et `itemscope` est omis) |

Le tableau ci-dessus résume les détails d'encodage documentés dans Schema.org, Google Search Central et les spécifications du W3C.[4][5][9][10] Dans le balisage HTML, Schema.org documente aussi des schémas de désambiguïsation lisibles par machine : les éléments HTML `time` avec un attribut `datetime` au format `YYYY-MM-DD` (éventuellement suivi de `T` et de `hh:mm` ou `hh:mm:ss`) pour les dates et les heures, les éléments HTML `link` avec `href` pour les énumérations et les références canoniques, et les éléments HTML `meta` avec `content` pour les valeurs implicites.[5]

Schema.org a été lancé sur un site `http:` avec des identifiants de termes RDF utilisant des URL `http://schema.org/`, avant de migrer son site public et ses exemples de documentation privilégiés vers `https://schema.org/`.[7] La documentation de Schema.org précise que `https://schema.org` et `http://schema.org` restent tous deux valides et largement compris dans le balisage de données structurées.[7] Après la transition vers un hébergement de fichiers statiques, Schema.org a remplacé la négociation de contenu HTTP pour son contexte JSON-LD distant par un en-tête HTTP `Link` pointant vers `/docs/jsonldcontext.jsonld` avec `rel="alternate"` et `type="application/ld+json"`.[7] Comme ce document de contexte conserve `http:` comme URL de base afin que les analyseurs RDF existants dans le monde ne modifient pas silencieusement les triplets émis, Dan Brickley a indiqué le 2026-10-30 que les analyseurs JSON-LD continuent d'émettre des triplets `http://` même lorsque le balisage référence `https://schema.org`, et a conseillé aux consommateurs de données de normaliser les identifiants lors de l'agrégation des données Schema.org.[7]

## Gouvernance, dépôt et licences de Schema.org

La gouvernance de Schema.org repose sur une structure à deux niveaux composée d'un comité de pilotage (Steering Group) et du groupe communautaire W3C Schema.org Community Group.[1] Le comité de pilotage assure une supervision de haut niveau, gère les décisions opérationnelles et approuve les versions officielles.[1] Le cofondateur R.V. Guha, qui a initié Schema.org chez Google, préside le comité de pilotage à titre personnel (au 2026-11-23), aux côtés de représentants des entreprises fondatrices Google, Microsoft, Yahoo et Yandex, d'un représentant du W3C et de contributeurs communautaires importants.[1] En avril 2015, le comité de pilotage a élargi à l'unanimité sa composition en accueillant Stéphane Corlosquet, Martin Hepp (auteur de GoodRelations) et un siège pour le W3C.[1] Les discussions du comité de pilotage sont publiques, et les comptes rendus de réunion sont publiés sur GitHub et liés depuis le ticket n° 1.[1]

Le groupe communautaire W3C Schema.org Community Group a été proposé par Dan Brickley et lancé le 2015-03-31 ; il est devenu en avril 2015 le principal forum public pour les discussions quotidiennes sur les schémas, la préparation des propositions et l'examen des extensions.[1][7] La participation est ouverte à toute personne disposant d'un compte W3C qui signe le Contributor License Agreement communautaire du W3C, et le W3C précise que son hébergement du groupe n'implique pas l'approbation de ses membres ou de son personnel.[1][7] Au 2026-11-23, le groupe communautaire compte 510 participants et six présidents référencés : Dan Brickley, Dan Scott, Stéphane Corlosquet, Phil Barker, Phil Archer et Ryan Levering.[7] Dan Brickley assure aussi la gestion quotidienne et le rôle de webmestre du projet, et préside le groupe communautaire au nom de Schema.org, indépendamment de son rôle de représentant de Google au sein du comité de pilotage.[1] Les discussions se déroulent sur la liste de diffusion `public-schemaorg@w3.org` et sur GitHub, des groupes communautaires W3C connexes coordonnant les travaux sur des domaines tels que la santé et la médecine, le sport, les archives, la bibliographie et l'automobile.[1][7]

Schema.org gère ses schémas (`data`), sa documentation (`docs`), ses modèles, `versions.json` et son logiciel de site (`software`, en partie importé du sous-module `sdopythonapp`) dans le dépôt public GitHub `github.com/schemaorg/schemaorg`.[8] Au 2026-11-23, le dépôt compte 5 741 commits, 6,3 k étoiles, 975 forks, 388 surveillants, 301 tickets ouverts et 14 demandes de tirage (pull requests) ouvertes.[8] Le ticket n° 1 sert d'index de planification des versions, les tickets n° 2 et n° 3 organisent les travaux sur le vocabulaire et l'outillage, des tests d'intégration continue vérifient les demandes de tirage, et les versions préliminaires sont mises en place sur `staging.schema.org`.[1][2][8] Les lignes directrices de contribution du projet privilégient les corrections et ajouts progressifs, appuyés sur des applications consommatrices réelles, notamment l'analyse web, les extensions de navigateur et les outils cloud, en plus des moteurs de recherche, et mettent l'accent sur la facilité d'usage local et l'alignement avec des normes externes telles que GoodRelations, GS1, IPTC rNews, MARC, BibFrame, FRBR, BBC, l'Union européenne de radio-télévision (UER/EBU), Music Ontology et MusicBrainz.[8]

Schema.org publie les définitions de ses schémas, sa documentation de site, son contenu de blog et ses exemples de balisage sous la licence Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0).[6] Le logiciel utilisé pour faire fonctionner le site Schema.org est publié sous la licence open source Apache-2.0.[6][8]

## Historique des versions de Schema.org

Schema.org publie des versions officielles numérotées après examen par le comité de pilotage et la communauté élargie, avec un résumé de la version actuelle disponible à `https://schema.org/version/latest`.[2][8] Au 2026-11-23, la dernière version publiée est la version 30.1, diffusée le 2026-09-16.[2]

La version 30.1 (2026-09-16) a introduit un vocabulaire permettant de découvrir les passeports numériques de produits de l'UE (EU Digital Product Passports), avec la classe `DigitalProductPassport`, `hasDigitalProductPassport`, `EnvironmentalProductDeclaration` et `DeclarationOfConformity` (sous-types de `Certification`), ainsi que les propriétés de produit `authorizedRepresentative`, `importer`, `recycledContentPercentage` et `substanceOfConcern`.[2] La même version a ajouté des propriétés de flux de vente au détail, notamment `consumerNotice`, `isOftenBoughtWith`, `specification`, `valueGroup`, `itemPopularity`, `minimumOrderValue` et la valeur d'énumération `MaximumRetailPrice`. Elle a documenté explicitement la prise en charge des listes ordonnées, mis à jour les statistiques d'usage des termes, ajouté `Ophthalmology` et `Audiology` à `MedicalSpecialty`, et promu des termes `pending` adoptés à la disponibilité générale.[2]

Les principales versions récentes antérieures à la version 30.1 comprennent les jalons suivants.[2]

| Version | Date de publication | Ajouts et modifications notables |
| --- | --- | --- |
| 30.1 | 2026-09-16 | Types et propriétés de passeport numérique de produit de l'UE, vocabulaire des flux de vente au détail, documentation des listes ordonnées, promotions de termes pending en disponibilité générale |
| 30.0 | 2026-03-19 | Annotations et exports d'équivalence GS1, Dublin Core et Open Graph ; exemples de passeports numériques de produits de l'UE alignés sur UN/CEFACT ; classes `Credential` et `Error` ; `Quantity` passe à l'héritage de `DataType` |
| 29.4 | 2025-12-08 | `ConferenceEvent`, `PerformingArtsEvent`, `InstantaneousEvent`, actions d'authentification (`AuthenticateAction`, `LoginAction`, `ResetPasswordAction`), `OperatingSystem`, `RuntimePlatform`, `SequentialArt` (qui déconseille `GraphicNovel`), équivalences OWL pour UN/CEFACT, OWL, OMG et GS1 |
| 29.3 | 2025-09-04 | Plage élargie de `recipeIngredient` ; ajout de `OnlineMarketplace` et de `hasStore` / `isStoreOn` |
| 29.0 | 2025-03-24 | Vocabulaire `FinancialIncentive`, propriétés ELI (European Legislation Identifier) sur `Legislation`, types d'expédition révisés (`ShippingConditions`, `ShippingService`, et déconseillant `DeliveryTimeSettings`) |
| 28.0 | 2024-09-17 | Types de programmes de fidélité et d'adhésion (`MemberProgram`, `MemberProgramTier`, `TierBenefitEnumeration`) |
| 27.02 | 2024-07-01 | Migration du site de préproduction éditorial de `webschemas.org` vers `staging.schema.org` |
| 27.01 | 2024-06-24 | Refonte du site Schema.org |
| 27.0 | 2024-05-20 | Ajout de `hasGS1DigitalLink` et `certificationRating` |

Les versions correctives 29.1 (2025-04-25) et 29.2 (2025-05-13) ont corrigé des régressions introduites par la version 29.0 et ajouté des propriétés et types tels que `pronouns`, `companyRegistration`, `Cooperative` et `referee`.[2] Les termes des sections `pending`, `meta` et `attic` peuvent aussi être mis à jour entre les versions complètes.[3]

## Usage et limites de Schema.org dans les moteurs de recherche

Le balisage Schema.org est utilisé par des moteurs de recherche tels que Google, Microsoft, Yahoo et Yandex pour interpréter les entités des pages et alimenter des résultats de recherche enrichis.[5][6][9] Google Search Central documente les fonctionnalités de données structurées couvrant des types de contenu tels que Article, Breadcrumb, liste de cours, Dataset, forum de discussion, Event, vérification des faits, métadonnées d'image, offre d'emploi, entreprise locale, Organization, extrait de produit, annonce marchande, page de profil, Q&A, Recipe, extrait d'avis, application logicielle, Speakable, contenu par abonnement ou payant, location de vacances et Video.[9] Pour les pages de recettes, par exemple, les données structurées étiquettent les ingrédients, les calories et les temps de cuisson afin que Google Search puisse afficher des résultats enrichis et permettre un filtrage par attribut.[9] Les systèmes de gestion de contenu tels que Wix, WordPress et Shopify proposent des paramètres intégrés ou des extensions pour ajouter des données structurées sans modifier directement le HTML.[9]

Les éditeurs peuvent vérifier la syntaxe et la structure avec deux outils de validation principaux documentés dans les sources : le Schema.org Markup Validator, qui contrôle les structures Schema.org et signale les collections RDF (`List`, `Bag`, `Seq`, `Alt`), et le Rich Results Test de Google, qui valide les données structurées et prévisualise les fonctionnalités de Google Search éligibles.[4][9]

La documentation de Schema.org et des moteurs de recherche identifie plusieurs limites pratiques de l'usage des données structurées :

- **Affichage sélectif** : La FAQ de Schema.org indique que les moteurs de recherche n'affichent pas tous les types d'informations définis dans Schema.org, et que les éditeurs doivent consulter la documentation de chaque moteur pour connaître les fonctionnalités prises en charge.[6]
- **Exigence de contenu visible** : Les recommandations de Schema.org et la documentation de Google Search Central demandent aux éditeurs de ne baliser que le contenu visible par les utilisateurs sur la page, en évitant les pages vides créées uniquement pour accueillir des données structurées, ainsi que le balisage caché, même lorsque les données sous-jacentes sont exactes.[5][6][9]
- **Balisage facultatif et partiel** : Baliser chaque propriété d'un élément est facultatif ; lorsqu'aucun sous-type exact n'existe, les éditeurs peuvent laisser le contenu non balisé, utiliser un type parent plus général tel que `Person`, ou définir une extension.[6]
- **Portée ontologique limitée** : Schema.org simplifie le contenu web à des fins de publication pratique et laisse les ontologies de domaine complètes aux vocabulaires indépendants et aux extensions externes.[4][8]
- **Hétérogénéité des analyseurs et des identifiants** : Schema.org n'exige pas que tous les analyseurs implémentent les collections ou conteneurs RDF, et le corpus du Web mélange des identifiants `http://` et `https://` entre Microdata, RDFa et JSON-LD, ce qui oblige les consommateurs de données à gérer la normalisation et les valeurs textuelles raccourcies.[4][7]

## Questions fréquentes

### Qu'est-ce que Schema.org ?

Schema.org est un vocabulaire collaboratif de types et de propriétés utilisé pour ajouter des données structurées lisibles par machine aux pages web. Google, Microsoft, Yahoo et Yandex ont fondé l'initiative en 2011 afin que les sites web puissent utiliser un même vocabulaire de balisage avec les principaux moteurs de recherche et d'autres applications. [1][4]

### Schema.org est-il un organisme de normalisation officiel comme le W3C ?

Non. Schema.org se présente comme un effort collaboratif qui documente les schémas pris en charge par les principaux moteurs de recherche, distinct des organismes de normalisation officiels tels que le W3C ou l'IETF. Le W3C héberge le groupe communautaire Schema.org Community Group comme forum public de discussion, et cet hébergement n'implique pas l'approbation des membres ou du personnel du W3C. [6][7]

### Quels formats de balisage peut-on utiliser avec Schema.org ?

Les éditeurs peuvent encoder les termes Schema.org dans les pages web au moyen de JSON-LD, de Microdata ou de RDFa (y compris RDFa Lite). La représentation canonique lisible par machine du vocabulaire Schema.org lui-même est publiée en RDF/Turtle. [4][5][6]

### Quelle est la taille du vocabulaire Schema.org ?

Depuis la version 30.1, publiée le 2026-09-16 (consultée le 2026-11-23), le vocabulaire Schema.org compte 826 types, 1 540 propriétés, 19 types de données, 96 énumérations et 544 membres d'énumération. Il comprend aussi des sections hébergées telles que pending pour les termes en cours d'examen, ainsi qu'une archive attic pour les termes obsolètes. [2][3]

### Sous quelles licences les vocabulaires et logiciels de Schema.org sont-ils publiés ?

Les schémas, la documentation du site, le contenu du blog et les exemples de balisage de Schema.org sont publiés sous la licence Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0). Le logiciel qui sert à publier le site est publié sous la licence open source Apache-2.0. [6][8]

### Chaque type Schema.org apparaît-il dans les résultats des moteurs de recherche ?

Non. Selon la FAQ de Schema.org, les moteurs de recherche n'affichent pas tous les types d'informations définis dans le vocabulaire, et chaque moteur documente les fonctionnalités et types qu'il prend en charge. Google Search Central indique également que les données structurées d'une page doivent décrire le contenu visible par les visiteurs de cette page. [6][9]

## Phrases citables

- Schema.org a été fondé en 2011 par Google, Microsoft, Yahoo et Yandex pour fournir un vocabulaire partagé de données structurées destiné aux pages web. [1][4]
- Le groupe communautaire W3C Schema.org Community Group a été proposé et lancé le 2015-03-31 comme forum public de discussion sur les modifications et extensions de Schema.org. [7]
- Au 2026-11-23, la dernière version publiée de Schema.org est la version 30.1, diffusée le 2026-09-16. [2]
- Au 2026-11-23, le vocabulaire Schema.org se compose de 826 types, 1 540 propriétés, 19 types de données, 96 énumérations et 544 membres d'énumération. [3]
- Le balisage Schema.org peut être encodé dans les pages web au moyen de JSON-LD, de Microdata ou de RDFa, la représentation machine canonique du schéma étant en RDF/Turtle. [4][5]
- Les schémas, la documentation du site, le contenu du blog et les exemples de balisage de Schema.org sont sous licence Creative Commons Attribution-ShareAlike 3.0 (CC BY-SA 3.0), tandis que le logiciel du site utilise la licence Apache-2.0. [6][8]
- JSON-LD 1.1 a été publié comme Recommandation du W3C le 2020-07-16, remplaçant la Recommandation JSON-LD 1.0 du 2014-01-16. [10]
- La documentation de Google Search Central indique que les données structurées d'une page doivent décrire le contenu visible par les utilisateurs de cette page. [9]

## Chronologie

- 2011: Google, Microsoft, Yahoo et Yandex lancent Schema.org pour fournir un vocabulaire partagé de données structurées destiné aux pages web. [4][8]
- 2014-01-16: Le W3C publie JSON-LD 1.0 comme Recommandation du W3C. [10]
- 2015-03-31: Dan Brickley propose et lance le groupe communautaire W3C Schema.org Community Group. [7]
- 2015-04: Le comité de pilotage de Schema.org s'élargit pour accueillir les contributeurs communautaires Stéphane Corlosquet et Martin Hepp ainsi qu'un représentant du W3C, et le groupe communautaire du W3C devient le principal forum de collaboration. [1]
- 2020-07-16: Le W3C publie JSON-LD 1.1 comme Recommandation du W3C, remplaçant JSON-LD 1.0. [10]
- 2024-07-01: Schema.org publie la version 27.02, migrant son site de préproduction éditorial de webschemas.org vers staging.schema.org. [2]
- 2025-03-24: Schema.org publie la version 29.0 avec un nouveau vocabulaire pour les incitations financières, les propriétés ELI (European Legislation Identifier) et des schémas d'expédition révisés. [2]
- 2026-03-19: Schema.org publie la version 30.0, ajoutant des annotations d'équivalence pour GS1, Dublin Core et Open Graph ainsi que des exemples de passeports numériques de produits de l'UE. [2]
- 2026-09-16: Schema.org publie la version 30.1, ajoutant des types de passeports numériques de produits de l'UE, des propriétés de flux de vente au détail et une documentation explicite des listes ordonnées. [2]

## Sources

1. About - Schema.org. Schema.org. https://schema.org/docs/about.html (consulté 2026-11-23; tier 3: official site)
2. Release listing - schema.org. Schema.org. publié 2026-09-16. https://schema.org/docs/releases.html (consulté 2026-11-23; tier 3: official site)
3. Schemas - Schema.org. Schema.org. https://schema.org/docs/schemas.html (consulté 2026-11-23; tier 3: official site)
4. Data model - Schema.org. Schema.org. https://schema.org/docs/datamodel.html (consulté 2026-11-23; tier 3: official site)
5. Getting Started - schema.org. Schema.org. https://schema.org/docs/gs.html (consulté 2026-11-23; tier 3: official site)
6. FAQ - schema.org. Schema.org. https://schema.org/docs/faq.html (consulté 2026-11-23; tier 3: official site)
7. Schema.org Community Group. World Wide Web Consortium (W3C). https://www.w3.org/community/schemaorg/ (consulté 2026-11-23; tier 1: government or public registry)
8. GitHub - schemaorg/schemaorg: Schema.org - schemas and supporting software · GitHub. Schema.org (GitHub). https://github.com/schemaorg/schemaorg (consulté 2026-11-23; tier 3: official site)
9. Intro to How Structured Data Markup Works | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data (consulté 2026-11-23; tier 3: official site)
10. JSON-LD 1.1. World Wide Web Consortium (W3C). publié 2020-07-16. https://www.w3.org/TR/json-ld11/ (consulté 2026-11-23; tier 1: government or public registry)

## Citer cette page

Mimirwiki. "Schema.org." Version 47ed2361, 2026-11-24. https://mimirwiki.com/fr/wiki/schema-org
