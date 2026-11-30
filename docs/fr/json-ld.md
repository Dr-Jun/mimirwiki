---
title: "JSON-LD"
subtitle: "Format normalisé par le W3C pour la sérialisation des données liées en JSON"
canonical_url: https://mimirwiki.com/fr/wiki/json-ld
language: fr
page_class: anchor
revision_sha256: 1a70d7f83d8ca9d42219bfb44aa60287da018cda2415d279ca727c878d24a671
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/fr/wiki/json-ld.md
  txt: https://mimirwiki.com/fr/wiki/json-ld.txt
  json: https://mimirwiki.com/fr/wiki/json-ld.json
  jsonld: https://mimirwiki.com/fr/wiki/json-ld.jsonld
translations:
  en: https://mimirwiki.com/wiki/json-ld
  ko: https://mimirwiki.com/ko/wiki/json-ld
  ja: https://mimirwiki.com/ja/wiki/json-ld
  zh: https://mimirwiki.com/zh/wiki/json-ld
  es: https://mimirwiki.com/es/wiki/json-ld
  de: https://mimirwiki.com/de/wiki/json-ld
  pt: https://mimirwiki.com/pt/wiki/json-ld
  ru: https://mimirwiki.com/ru/wiki/json-ld
  it: https://mimirwiki.com/it/wiki/json-ld
  hi: https://mimirwiki.com/hi/wiki/json-ld
  ar: https://mimirwiki.com/ar/wiki/json-ld
---

# JSON-LD

> JSON-LD est une recommandation du W3C pour sérialiser des données liées en JSON valide. Un contexte associe les clés des objets à des identifiants globaux, ce qui permet aux applications d’interpréter et de relier des données entre sites web. Normalisé en 2014 et mis à jour en 2020 avec la version 1.1, JSON-LD prend en charge les graphes RDF, les transformations programmatiques et les données structurées en HTML, notamment celles qui utilisent Schema.org.

JSON-LD (JSON for Linking Data) est une recommandation du World Wide Web Consortium (W3C) qui définit une syntaxe légère fondée sur JSON pour sérialiser des données liées sur le Web. Tout document JSON-LD est un document JSON valide au sens de la RFC 8259. Les analyseurs syntaxiques JSON standard, les services web et les moteurs de stockage fondés sur JSON peuvent donc le traiter. JSON-LD ajoute des identifiants globaux de ressources, des contextes, des étiquettes de langue, des types de données et des graphes orientés. Le W3C a publié JSON-LD 1.0 le 16 janvier 2014, puis l’a remplacé par la série de spécifications JSON-LD 1.1 publiée le 16 juillet 2020, qui couvre la syntaxe, les algorithmes de traitement et leur API, ainsi que la mise en cadre (framing). Les applications peuvent traiter JSON-LD directement comme du JSON, le convertir en graphes et jeux de données RDF (Resource Description Framework) et inversement, ou l’intégrer à des documents HTML pour utiliser des vocabulaires de données structurées tels que Schema.org.

**Aussi connu sous le nom de:** JSON for Linked Data, JSON for Linking Data, JSON-LD 1.0, JSON-LD 1.1

## Faits clés

- **Organisme de normalisation:** World Wide Web Consortium (W3C) [1]
- **Première recommandation du W3C:** JSON-LD 1.0 (2014-01-16) [4]
- **Recommandation actuelle du W3C:** JSON-LD 1.1 (2020-07-16) (au 2026-11-23) [1]
- **Syntaxe de base:** JSON (RFC 8259) [1]
- **Type du script HTML:** application/ld+json [8]

## Informations de base

- **Type:** Format de sérialisation des données liées fondé sur JSON [1]
- **Organisme de normalisation:** World Wide Web Consortium (W3C) [1]
- **Groupe responsable:** Groupe de travail JSON-LD du W3C (charte en vigueur jusqu’en janvier 2028) (au 2026-11-23) [7]
- **Première recommandation:** JSON-LD 1.0 (2014-01-16, remplacée le 2020-11-03) [4]
- **Recommandation actuelle:** JSON-LD 1.1 (2020-07-16) (au 2026-11-23) [1]
- **Recommandations complémentaires de la version 1.1:** Algorithmes de traitement et API, mise en cadre (framing) [1]
- **Éditeurs de la version 1.1:** Gregg Kellogg, Pierre-Antoine Champin, Dave Longley [1]
- **Éditeurs de la version 1.0:** Manu Sporny, Gregg Kellogg, Markus Lanthaler [4]
- **Format de base:** JSON (RFC 8259 de l’IETF) [5]
- **Compatibilité des modèles de données:** Graphes RDF 1.1 et jeux de données RDF [6]
- **Dépôt de la spécification:** github.com/w3c/json-ld-syntax [10]

## Présentation de JSON-LD

JSON-LD (JSON for Linking Data) est une syntaxe légère normalisée par le World Wide Web Consortium (W3C) pour sérialiser des données liées en JSON.[1][7] Les données liées relient entre elles des données lisibles par machine qui se trouvent dans différents documents et sites web. Une application peut ainsi suivre les liens incorporés à un jeu de données pour accéder à des ressources connexes hébergées sur d’autres sites.[1][7] JSON-LD est conçu pour les environnements de programmation web, les services web REST interopérables et les moteurs de stockage fondés sur JSON, tels qu’Apache CouchDB et MongoDB.[1][7]

Tout document JSON-LD est un document JSON valide au sens de la RFC 8259 de l’IETF, qui a remplacé la RFC 7159 et, indirectement, la RFC 4627. Les analyseurs syntaxiques et bibliothèques JSON existants peuvent donc traiter directement les documents JSON-LD.[1][4][5] JSON-LD 1.0 prenait initialement pour référence la RFC 4627, tandis que JSON-LD 1.1 s’appuie sur la RFC 8259 pour définir le format JSON de base.[1][4] Aux types primitifs du JSON standard (chaînes de caractères, nombres, booléens et `null`) et à ses types structurés (objets et tableaux), JSON-LD ajoute des identifiants universels d’objets sous forme d’IRI, l’association de termes à des IRI au moyen de contextes, des références à des ressources sur d’autres sites, des annotations de langue pour les chaînes, des types de données pour les valeurs, comme les dates et les heures, et la représentation de graphes orientés.[1][5]

La spécification JSON-LD 1.0 énonçait six objectifs de conception : simplicité, compatibilité, expressivité, concision, modifications minimales des systèmes JSON existants et possibilité d’utiliser JSON-LD comme RDF.[4] Un usage élémentaire de JSON-LD demande de connaître JSON et deux mots-clés, `@context` et `@id`. Il peut se passer d’un processeur JSON-LD dédié.[4] Dans les API JSON déployées, les serveurs peuvent aussi associer des documents JSON existants à un contexte JSON-LD au moyen d’une relation de lien dans la réponse HTTP. Les données JSON déjà échangées peuvent ainsi être interprétées comme du JSON-LD moyennant des modifications minimes.[1][4]

## Syntaxe, contextes et mots-clés de JSON-LD

JSON-LD s’appuie sur les objets et les tableaux JSON et introduit des règles de structure propres ainsi que des mots-clés réservés commençant par `@`.[1] Dans un objet JSON-LD, les noms des membres doivent être uniques. La RFC 8259 recommande simplement leur unicité dans les objets JSON.[1][5] En JSON ordinaire, les tableaux sont des suites ordonnées de valeurs. En JSON-LD, les collections représentées par des tableaux sont non ordonnées par défaut, sauf si elles sont explicitement définies comme des listes.[1][5]

La syntaxe de JSON-LD repose sur des contextes et des mots-clés qui donnent aux données JSON un sens non ambigu à l’échelle du Web.[1][4]

- `@context` : associe des noms de propriétés courts dans un document JSON à des IRI complets, de sorte que les clés employées dans différents documents JSON aient des définitions distinctes et non ambiguës. Un contexte peut être référencé par une URL, comme `https://schema.org/` ou `https://json-ld.org/contexts/person.jsonld`. Attribuer `null` à un terme ou à son `@id` dans un contexte dissocie explicitement ce terme de tout IRI.[1][7][8]
- `@id` : attribue à un objet nœud un identifiant universel exprimé sous forme d’IRI, de sorte que d’autres objets ou des documents externes puissent faire référence à la même ressource.[1][4][7]
- `@type` : indique le type d’un objet nœud, par exemple `Recipe` ou `Person` dans un balisage Schema.org, ou associe un type de données à une valeur typée. Ce mot-clé peut aussi être combiné avec `@set`.[1][8]
- `null` : réinitialise ou fait ignorer des valeurs dans le corps d’un document et supprime les associations de termes dans `@context`.[1]

JSON-LD 1.1 étend JSON-LD 1.0 et reste compatible avec les documents de la version 1.0, sauf exception signalée.[1] Sa spécification décrit un mode de traitement JSON-LD 1.1, les vocabulaires par défaut, les IRI de base, les IRI compacts, les alias de mots-clés, les contextes à portée limitée, la propagation et l’importation des contextes, les définitions de termes protégées, les littéraux JSON, la coercition de type, l’internationalisation des chaînes avec direction de base, les propriétés imbriquées et inverses, les nœuds inclus, plusieurs formes d’indexation des valeurs (par données, par propriété, par langue, par identifiant de nœud ou par type de nœud) et les graphes nommés avec des conteneurs de graphes.[1]

## Formes des documents JSON-LD, API de traitement et mise en cadre

JSON-LD représente des graphes orientés, ce qui permet de sérialiser les mêmes informations sous plusieurs formes.[1][3] Pour permettre un traitement programmatique déterministe, la série de spécifications JSON-LD 1.1 définit quatre formes de documents : développée (Expanded), compactée (Compacted), aplatie (Flattened) et mise en cadre (Framed).[1]

La recommandation complémentaire du W3C intitulée JSON-LD 1.1 Processing Algorithms and API définit les algorithmes qui permettent de passer d’une forme de document à une autre et de convertir des données vers et depuis RDF. Elle définit également l’interface de programmation d’applications (API) `JsonLdProcessor` et le type de configuration `JsonLdOptions`, décrits en Web IDL.[2] Les principales opérations comprennent le traitement des contextes (création des définitions de termes, création d’un contexte inverse et sélection des termes), l’expansion (développement des IRI et des valeurs), la compaction (réduction des IRI et des valeurs), l’aplatissement (génération et fusion de tables de nœuds et attribution d’identifiants aux nœuds anonymes), la récupération de documents et de contextes distants, les algorithmes de traitement du contenu HTML, ainsi que la sérialisation et la désérialisation RDF avec conversion aller-retour des données.[2]

Une troisième recommandation du W3C, JSON-LD 1.1 Framing, étend `JsonLdProcessor` et `JsonLdOptions` pour permettre aux développeurs d’interroger un graphe JSON-LD par l’exemple et de lui imposer une structure arborescente précise.[3] Les graphes de données liées se composent d’énoncés indépendants, appelés triplets, tandis que les applications attendent souvent des arborescences d’objets JSON imbriqués. Un cadre précise comment regrouper les énoncés concernant chaque sujet entre les délimiteurs `{` et `}`, et comment imbriquer les sujets liés.[3] La spécification de mise en cadre permet d’établir des correspondances à partir de propriétés, de caractères génériques, de propriétés absentes, de valeurs et de `@id`. Elle prend aussi en charge les cadres vides, le contenu par défaut, la mise en cadre inverse, la mise en cadre de graphes nommés et cinq options de mise en cadre : l’imbrication des objets, l’inclusion explicite, l’omission des valeurs par défaut, l’omission du graphe et l’exigence de correspondance sur tous les critères.[3]

## JSON-LD et le modèle de données RDF

JSON-LD s’adresse aussi bien aux développeurs qui travaillent directement avec JSON sans connaître le Resource Description Framework (RDF) qu’aux systèmes qui traitent des données RDF.[1][4] La recommandation du W3C RDF 1.1 Concepts and Abstract Syntax, publiée le 25 février 2014, cite explicitement JSON-LD aux côtés de Turtle comme syntaxe de sérialisation pour stocker et échanger des données RDF. Elle établit également des liens avec RDF Schema et le langage de requête SPARQL.[6]

Dans la syntaxe abstraite de RDF 1.1, les informations sont organisées en graphes et en jeux de données RDF. Les graphes sont des ensembles de triplets sujet-prédicat-objet dont les nœuds peuvent être des IRI, des littéraux (valeurs typées ou chaînes munies d’une étiquette de langue) ou des nœuds anonymes. Les jeux de données réunissent un graphe par défaut et zéro ou plusieurs graphes nommés.[6] En RDF, les IRI ont une portée globale : différentes occurrences d’un même IRI désignent la même ressource et peuvent servir de points de départ déréférençables sur le Web.[6]

JSON-LD 1.1 et sa spécification sur les algorithmes de traitement et l’API définissent des algorithmes déterministes pour désérialiser des documents JSON-LD en jeux de données RDF et sérialiser des jeux de données RDF en JSON-LD. JSON-LD s’inscrit ainsi aux côtés de formats comme Turtle et TriG.[1][2] Pour prendre en charge les fonctionnalités de JSON-LD 1.1 dans RDF, la spécification de syntaxe définit le type de données `rdf:JSON`, l’espace de noms `i18n` et la classe `rdf:CompoundLiteral`, ainsi que les propriétés `rdf:language` et `rdf:direction`.[1] La spécification JSON-LD 1.1 décrit également les liens entre JSON-LD et d’autres formats de données liées ou de balisage structuré, dont Turtle, RDFa et les microdonnées (Microdata). La version 1.0 le comparait aussi aux microformats (Microformats).[1][4]

## JSON-LD dans le HTML, Schema.org et les moteurs de recherche

Les documents JSON-LD peuvent être intégrés directement dans des pages HTML, comme le prévoient les spécifications JSON-LD 1.0 et 1.1.[1][4] La spécification JSON-LD 1.1 décrit l’intégration de JSON-LD dans les éléments HTML `script`, l’héritage de l’IRI de base à partir de l’élément `base` du document HTML, les restrictions applicables au contenu des éléments `script` JSON-LD et la manière de repérer un élément `script` JSON-LD précis.[1] Les spécifications comprennent aussi des annexes consacrées aux considérations relatives à l’IANA. Le guide des données structurées de Google Search Central montre comment intégrer des données au HTML en plaçant dans le `head` du document un élément `script` muni de l’attribut `type="application/ld+json"`.[1][4][8]

Sur le Web public, JSON-LD est utilisé avec [Schema.org](https://mimirwiki.com/fr/wiki/schema-org), un vocabulaire commun qui sert à baliser les entités décrites dans les pages web pour que les principaux moteurs de recherche (Google, Microsoft, Yandex et Yahoo!) puissent interpréter le sens de ces pages.[9] Schema.org prend en charge trois formats de balisage, les microdonnées (Microdata), RDFa et JSON-LD, et présente la plupart des exemples de son site dans chacun de ces formats.[9] Sa hiérarchie de types part de `Thing`, qui possède les propriétés `name`, `description`, `url` et `image`, et se ramifie en sous-types tels que `CreativeWork` (qui comprend notamment `Book`, `Movie`, `MusicRecording`, `Recipe` et `TVSeries`), `Event`, `Organization`, `Person`, `Place`, `LocalBusiness`, `Product` et `Review`.[9]

Google Search Central explique comment la recherche Google lit les données structurées JSON-LD intégrées à une page, par exemple un objet Schema.org de type `Recipe` qui référence un objet `Person` imbriqué pour désigner l’auteur. La recherche Google s’en sert pour classer le contenu des pages, recueillir des informations sur des entités telles que des personnes, des livres ou des entreprises et afficher des résultats enrichis.[8] Schema.org et Google Search Central précisent que les données structurées doivent décrire le contenu visible par les utilisateurs sur la page concernée. Ils déconseillent de créer des pages vides destinées uniquement à contenir du balisage ou de baliser du contenu masqué.[8][9] Les propriétaires de sites qui utilisent des systèmes de gestion de contenu comme Wix, WordPress ou Shopify peuvent configurer les données structurées dans les paramètres de la plateforme ou au moyen d’extensions. Les développeurs peuvent valider le balisage et prévisualiser les fonctionnalités de recherche auxquelles la page est admissible à l’aide du test des résultats enrichis de Google.[8]

## Versions de JSON-LD, gouvernance et implémentations

JSON-LD a vu le jour au sein du groupe communautaire JSON for Linking Data, avant que ses travaux ne soient transférés au groupe de travail RDF du W3C. Ce dernier a publié JSON-LD 1.0 et JSON-LD 1.0 Processing Algorithms and API comme recommandations du W3C le 16 janvier 2014. Manu Sporny, Gregg Kellogg et Markus Lanthaler en étaient les éditeurs, et Dave Longley et Niklas Lindström les coauteurs.[2][4] Les travaux sur JSON-LD 1.1 ont ensuite été confiés au groupe de travail JSON-LD du W3C, qui s’est appuyé sur le rapport final du groupe communautaire JSON-LD.[1] Après la publication de versions candidates le 12 décembre 2019 et de propositions de recommandation le 7 mai 2020, le groupe de travail a publié trois recommandations du W3C le 16 juillet 2020, sous la direction éditoriale de Gregg Kellogg, Pierre-Antoine Champin et Dave Longley.[1][2][3] Le 3 novembre 2020, le W3C a officiellement donné à JSON-LD 1.0 le statut de recommandation remplacée, invitant à utiliser JSON-LD 1.1 pour les nouvelles implémentations tout en maintenant les engagements de licence relatifs à la spécification 1.0 en vertu de sa politique en matière de brevets.[4]

| Spécification | Date de publication | Périmètre | Dépôt |
| --- | --- | --- | --- |
| JSON-LD 1.1 | 2020-07-16 | Syntaxe des données liées, contextes, mots-clés, intégration dans le HTML, correspondance avec RDF | `w3c/json-ld-syntax` |
| JSON-LD 1.1 Processing Algorithms and API | 2020-07-16 | Expansion, compaction, aplatissement, conversion RDF, API `JsonLdProcessor` | `w3c/json-ld-api` |
| JSON-LD 1.1 Framing | 2020-07-16 | Recherche de correspondances dans un graphe par requête par l’exemple et structuration arborescente déterministe | `w3c/json-ld-framing` |

Ces trois spécifications forment la série officielle de recommandations JSON-LD 1.1 produite par le groupe de travail JSON-LD du W3C.[1][2][3][10]

Au 23 novembre 2026, le groupe de travail JSON-LD du W3C assure la gouvernance formelle des spécifications en vertu d’une charte en vigueur jusqu’en janvier 2028. Le groupe communautaire ouvert JSON-LD coordonne les brouillons communautaires, les réunions de discussion et les listes de diffusion.[7] Dans le dépôt public `w3c/json-ld-syntax` sur GitHub, le groupe de travail signale que les fonctionnalités des brouillons de JSON-LD 1.1 sont gelées. Les tickets du dépôt se limitent donc aux signalements de bogues, aux clarifications des fonctionnalités existantes et aux corrections éditoriales.[10]

Au 23 novembre 2026, json-ld.org héberge JSON-LD Playground, un outil web de débogage et de visualisation du balisage. Le site suit la conformité au moyen de suites de tests officielles et d’un rapport d’implémentation. Il répertorie les bibliothèques conformes à JSON-LD 1.1 en JavaScript (`json-ld.js`, `jsonld-streaming-parser.js`, `jsonld-streaming-serializer.js`, `rdf-parse.js`), Python (`PyLD`, `RDFLib`, `TRLD`), Ruby (`JSON-LD for RDF.rb`), Go (`JSON-goLD`), Java (`Titanium`), C# (`dotNetRDF`), Erlang et Elixir (`JSON-LD.ex`) et Rust (`sophia`, `oxjsonld`), ainsi que les outils en ligne de commande (`jsonld-cli`, `ld-cli`). Il répertorie aussi des implémentations de JSON-LD 1.0 en PHP (`php-json-ld`, `JsonLD`), Java (`JSONLD-JAVA`) et C# (`json-ld.net`).[7] Des brouillons communautaires étendent le modèle de données JSON-LD à des spécifications connexes, notamment YAML-LD pour la rédaction manuelle de documents YAML et CBOR-LD pour la sérialisation binaire compressée dans les usages où l’espace est limité, comme les codes QR, les codes-barres PDF417 et les étiquettes NFC. Ils comprennent également les projets Streaming et JSON-LD-star.[7]

## Questions fréquentes

### Qu’est-ce que JSON-LD ?

JSON-LD (JSON for Linking Data) est une recommandation du W3C qui définit une syntaxe légère fondée sur JSON pour sérialiser des données liées sur le Web. Tout document JSON-LD est un document JSON valide au sens de la RFC 8259. JSON-LD y ajoute des contextes, des identifiants globaux sous forme d’IRI, des types de données, des annotations de langue et des structures de graphes orientés. [1][5][7]

### À quoi servent @context, @id et @type dans JSON-LD ?

Dans JSON-LD, @context associe des noms de propriétés JSON courts à des IRI complets, de sorte que les clés aient un sens non ambigu d’un document à l’autre. Le mot-clé @id attribue un identifiant global sous forme d’IRI à un objet nœud, et @type indique le type d’un objet nœud ou le type de données d’une valeur. [1][4][8]

### Quelles mises à jour JSON-LD 1.1 a-t-il apportées à JSON-LD 1.0 ?

Publiée le 16 juillet 2020 sous la forme de trois recommandations du W3C, la version JSON-LD 1.1 a remplacé la spécification JSON-LD 1.0 de 2014 tout en préservant la compatibilité avec les documents de la version 1.0, sauf exception signalée. Elle a adopté la RFC 8259 comme référence pour le format JSON de base, normalisé la mise en cadre de JSON-LD sous la forme d’une recommandation du W3C et ajouté des fonctionnalités comme les contextes à portée limitée, les littéraux JSON, la direction de base des chaînes et de nouveaux modes d’indexation. [1][2][3][4]

### Faut-il connaître RDF pour utiliser JSON-LD ?

Non. Les spécifications du W3C indiquent que JSON-LD peut être utilisé directement comme du JSON ordinaire, sans connaître RDF. JSON-LD sert aussi de syntaxe normalisée de sérialisation RDF et permet des conversions dans les deux sens avec les graphes et jeux de données RDF 1.1, pour des outils comme SPARQL. [1][4][6]

### Que définissent les spécifications de l’API de traitement et de mise en cadre de JSON-LD ?

JSON-LD 1.1 Processing Algorithms and API définit l’interface JsonLdProcessor et les algorithmes d’expansion, de compaction, d’aplatissement et de conversion RDF. JSON-LD 1.1 Framing étend cette API pour permettre aux développeurs d’interroger un graphe orienté par l’exemple et de lui imposer une structure arborescente imbriquée et déterministe. [2][3]

### Comment intégrer JSON-LD à une page HTML pour les moteurs de recherche ?

JSON-LD peut être placé dans un élément HTML script dont l’attribut type a pour valeur application/ld+json, souvent dans l’élément head du document, en utilisant un vocabulaire comme Schema.org. La recherche Google lit les données JSON-LD intégrées à la page qui décrivent son contenu visible afin d’identifier les entités et d’afficher des résultats enrichis. Google fournit le test des résultats enrichis pour valider le balisage. [1][8][9]

## Phrases citables

- Le groupe de travail RDF du W3C a publié JSON-LD 1.0 comme recommandation du W3C le 16 janvier 2014. [4]
- Le groupe de travail JSON-LD du W3C a publié JSON-LD 1.1, JSON-LD 1.1 Processing Algorithms and API et JSON-LD 1.1 Framing comme recommandations du W3C le 16 juillet 2020. [1][2][3]
- Le 3 novembre 2020, le W3C a donné à JSON-LD 1.0 le statut de recommandation remplacée au profit de JSON-LD 1.1. [4]
- Tout document JSON-LD 1.1 est un document JSON valide au sens de la RFC 8259 de l’IETF. Les noms des membres d’un même objet sont uniques et les tableaux sont considérés comme non ordonnés par défaut. [1][5]
- RDF 1.1 Concepts and Abstract Syntax cite JSON-LD aux côtés de Turtle comme syntaxe de sérialisation pour stocker et échanger des données RDF. [6]
- JSON-LD 1.1 Framing permet aux développeurs d’interroger un graphe JSON-LD par l’exemple et de lui imposer une structure arborescente déterministe. [3]
- Schema.org prend en charge JSON-LD, les microdonnées (Microdata) et RDFa comme formats de balisage interprétés par Google, Microsoft, Yandex et Yahoo!. [9]
- Au 23 novembre 2026, la charte du groupe de travail JSON-LD du W3C est en vigueur jusqu’en janvier 2028 et le dépôt GitHub w3c/json-ld-syntax indique que les fonctionnalités des brouillons de JSON-LD 1.1 sont gelées. [7][10]

## Chronologie

- 2014-01-16: Le groupe de travail RDF du W3C publie JSON-LD 1.0 et JSON-LD 1.0 Processing Algorithms and API comme recommandations du W3C. [2][4]
- 2014-02-25: Le groupe de travail RDF du W3C publie RDF 1.1 Concepts and Abstract Syntax comme recommandation du W3C et y cite JSON-LD comme syntaxe de sérialisation RDF. [6]
- 2017-12: L’IETF publie la RFC 8259, qui définit le format d’échange de données JSON auquel se réfère JSON-LD 1.1. [1][5]
- 2019-12-12: Le groupe de travail JSON-LD du W3C publie des versions candidates de JSON-LD 1.1 et des spécifications relatives aux algorithmes de traitement et à l’API ainsi qu’à la mise en cadre. [1][2][3]
- 2020-07-16: Le groupe de travail JSON-LD du W3C publie JSON-LD 1.1, JSON-LD 1.1 Processing Algorithms and API et JSON-LD 1.1 Framing comme recommandations du W3C. [1][2][3]
- 2020-11-03: Le W3C donne à JSON-LD 1.0 le statut de recommandation remplacée au profit de JSON-LD 1.1. [4]

## Sources

1. JSON-LD 1.1. World Wide Web Consortium (W3C). publié 2020-07-16. https://www.w3.org/TR/json-ld11/ (consulté 2026-11-23; tier 1: government or public registry)
2. JSON-LD 1.1 Processing Algorithms and API. World Wide Web Consortium (W3C). publié 2020-07-16. https://www.w3.org/TR/json-ld11-api/ (consulté 2026-11-23; tier 1: government or public registry)
3. JSON-LD 1.1 Framing. World Wide Web Consortium (W3C). publié 2020-07-16. https://www.w3.org/TR/json-ld11-framing/ (consulté 2026-11-23; tier 1: government or public registry)
4. JSON-LD 1.0. World Wide Web Consortium (W3C). publié 2014-01-16. https://www.w3.org/TR/2014/REC-json-ld-20140116/ (consulté 2026-11-23; tier 1: government or public registry)
5. RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format. Internet Engineering Task Force (IETF). publié 2017-12. https://www.rfc-editor.org/rfc/rfc8259.txt (consulté 2026-11-23; tier 1: government or public registry)
6. RDF 1.1 Concepts and Abstract Syntax. World Wide Web Consortium (W3C). publié 2014-02-25. https://www.w3.org/TR/rdf11-concepts/ (consulté 2026-11-23; tier 1: government or public registry)
7. JSON-LD - JSON for Linked Data. JSON-LD Community Group. https://json-ld.org/ (consulté 2026-11-23; tier 3: official site)
8. Intro to How Structured Data Markup Works | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data (consulté 2026-11-23; tier 3: official site)
9. Getting Started - schema.org. Schema.org. https://schema.org/docs/gs.html (consulté 2026-11-23; tier 3: official site)
10. GitHub - w3c/json-ld-syntax: JSON-LD 1.1 Specification · GitHub. W3C (GitHub). https://github.com/w3c/json-ld-syntax (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "JSON-LD." Version 1a70d7f8, 2026-11-23. https://mimirwiki.com/fr/wiki/json-ld
