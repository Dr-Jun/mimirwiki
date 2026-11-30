---
title: "Sitemaps"
subtitle: "Protocole fondé sur XML pour répertorier les URL et les métadonnées d’un site web à l’intention des robots d’exploration des moteurs de recherche"
canonical_url: https://mimirwiki.com/fr/wiki/sitemaps
language: fr
page_class: anchor
revision_sha256: 3d58f6c5c88c74068ce50efe16c8944364e99c08c47618a67eda49c71ffc0a8d
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/fr/wiki/sitemaps.md
  txt: https://mimirwiki.com/fr/wiki/sitemaps.txt
  json: https://mimirwiki.com/fr/wiki/sitemaps.json
  jsonld: https://mimirwiki.com/fr/wiki/sitemaps.jsonld
translations:
  en: https://mimirwiki.com/wiki/sitemaps
  ko: https://mimirwiki.com/ko/wiki/sitemaps
  ja: https://mimirwiki.com/ja/wiki/sitemaps
  zh: https://mimirwiki.com/zh/wiki/sitemaps
  es: https://mimirwiki.com/es/wiki/sitemaps
  de: https://mimirwiki.com/de/wiki/sitemaps
  pt: https://mimirwiki.com/pt/wiki/sitemaps
  ru: https://mimirwiki.com/ru/wiki/sitemaps
  it: https://mimirwiki.com/it/wiki/sitemaps
  hi: https://mimirwiki.com/hi/wiki/sitemaps
  ar: https://mimirwiki.com/ar/wiki/sitemaps
---

# Sitemaps

> Sitemaps est un protocole XML soutenu par Google, Yahoo et Microsoft qui permet aux sites de signaler aux moteurs de recherche les URL à explorer et leurs métadonnées. Au 23 novembre 2026, la version 0.9 limite chaque sitemap ou index à 50 000 entrées et à 50 Mo sans compression. Elle accepte les flux RSS et Atom, les fichiers texte et les extensions. Le sitemap facilite la découverte des URL, dont l’indexation reste à la discrétion des moteurs.

Sitemaps est un protocole web fondé sur XML qui permet aux responsables de sites web de signaler aux moteurs de recherche les pages, images, vidéos et autres fichiers accessibles à leurs robots d’exploration, ainsi que des métadonnées telles que les dates de dernière modification. Soutenu par Google, Inc., Yahoo, Inc. et Microsoft Corporation par l’intermédiaire de sitemaps.org, le protocole définit, dans sa version 0.9, des schémas XML pour les sitemaps individuels (`urlset`) et les fichiers d’index de sitemaps (`sitemapindex`). Il prend aussi en charge les flux de syndication et les listes d’URL en texte brut. Au 23 novembre 2026, chaque fichier sitemap est limité à 50 000 URL et à 50 Mo (52 428 800 octets) sans compression. Les extensions XML des moteurs de recherche prennent en charge des contenus spécialisés tels que les images et les articles d’actualité. La publication d’un sitemap aide les robots des moteurs de recherche à découvrir les URL. Chaque moteur reste libre d’explorer ou d’indexer les entrées répertoriées.

**Aussi connu sous le nom de:** Protocole Sitemaps, Sitemap XML, sitemap.xml, Sitemaps 0.9

## Faits clés

- **Version du protocole:** 0.9 (http://www.sitemaps.org/schemas/sitemap/0.9) (au 2026-11-23) [1]
- **Organisations de soutien:** Google, Inc., Yahoo, Inc. et Microsoft Corporation [3]
- **Limites par fichier:** 50 000 URL et 50 Mo (52 428 800 octets) sans compression (au 2026-11-23) [1]
- **Encodage des caractères:** UTF-8 [1]
- **Licence de la spécification:** Licence Creative Commons Attribution - Partage dans les mêmes conditions (version 2.5) [3]

## Informations de base

- **Type:** Protocole web servant à signaler aux robots des moteurs de recherche les URL qu’ils peuvent explorer [1]
- **Organisations de soutien:** Google, Inc., Yahoo, Inc. et Microsoft Corporation [3]
- **Version du protocole:** 0.9 (au 2026-11-23) [1]
- **Espace de noms XML:** http://www.sitemaps.org/schemas/sitemap/0.9 (au 2026-11-23) [1]
- **Schémas XML:** sitemap.xsd (sitemaps) et siteindex.xsd (fichiers d’index de sitemaps) (au 2026-11-23) [2]
- **Formats pris en charge:** XML, RSS 2.0, Atom 0.3 ou 1.0 et texte brut en UTF-8 (au 2026-11-23) [1]
- **Nombre maximal d’entrées par fichier:** 50 000 URL par sitemap et 50 000 sitemaps par index (au 2026-11-23) [1]
- **Taille maximale par fichier:** 50 Mo (52 428 800 octets) sans compression, avec prise en charge de la compression gzip (au 2026-11-23) [1]
- **Longueur maximale de loc:** Moins de 2 048 caractères (au 2026-11-23) [1]
- **Licence de la spécification:** Licence Creative Commons Attribution - Partage dans les mêmes conditions (version 2.5) [3]
- **Nombre maximal d’index dans Google Search Console:** Jusqu’à 500 fichiers d’index de sitemaps par site (au 2025-12-10) [7]

## Présentation du protocole Sitemaps

Le protocole Sitemaps est une spécification fondée sur XML qui permet aux responsables de sites web de signaler aux moteurs de recherche les pages, images, vidéos et autres fichiers accessibles à leurs robots d’exploration.[1][5] Sitemaps.org est soutenu par Google, Inc., Yahoo, Inc. et Microsoft Corporation. Ces organisations concèdent les droits d’auteur qu’elles détiennent sur la spécification selon les termes de la licence Creative Commons Attribution - Partage dans les mêmes conditions (version 2.5).[3] Les conditions d’utilisation de Sitemaps.org n’obligent aucune de ces organisations à lire, indexer ou utiliser un sitemap publié. Chacune peut modifier ou interrompre sa prise en charge du protocole à tout moment.[3]

En plus de répertorier des URL, un sitemap peut indiquer les liens entre les fichiers et leurs métadonnées, notamment les dates de dernière modification et les [versions des pages dans d’autres langues](https://mimirwiki.com/fr/wiki/hreflang).[5] Le format principal repose sur un schéma XML. Le protocole Sitemaps et la recherche Google acceptent aussi les flux de syndication et les listes d’URL en texte brut.[1][6]

- **Sitemap XML**. Ce format extensible peut contenir des métadonnées sur les images, les vidéos, les articles d’actualité et les versions localisées des pages. De nombreux systèmes de gestion de contenu (CMS) génèrent des sitemaps XML automatiquement ou à l’aide d’extensions. Il peut toutefois être complexe de tenir à jour ces fichiers XML sur les sites volumineux ou qui évoluent rapidement.[1][6]
- **Flux RSS, mRSS et Atom**. Sitemaps.org prend en charge RSS 2.0 et Atom 0.3 ou 1.0. Le champ `link` fournit l’URL, et le champ facultatif `pubDate` (RSS) ou `updated` (Atom) fournit la date de modification.[1] Les flux ne répertorient souvent que les URL récentes et doivent être placés dans le répertoire de plus haut niveau à explorer.[1] Google accepte les flux RSS, mRSS et Atom 1.0 pour le HTML, les contenus textuels indexables et les métadonnées vidéo. Les métadonnées relatives aux images et aux articles d’actualité nécessitent des extensions XML.[6]
- **Sitemap en texte brut**. Ce fichier texte encodé en UTF-8 contient une URL complète par ligne, sans en-tête, pied de page ni métadonnées supplémentaires. Ce format se limite aux pages HTML et aux autres pages textuelles indexables.[1][6]

Les systèmes de gestion de contenu tels que WordPress, Wix et Blogger génèrent couramment un sitemap de façon automatique.[5] Selon la documentation de Google Search Central mise à jour le 10 décembre 2025, les sitemaps sont particulièrement utiles aux sites volumineux dont les liens internes peuvent ne pas couvrir les nouvelles pages, aux sites récents qui ont peu de liens externes et aux sites riches en vidéos, en images ou en contenus Google Actualités.[5] Les petits sites d’environ 500 pages ou moins peuvent se passer de sitemap lorsque toutes leurs pages sont accessibles par des liens depuis la page d’accueil et qu’ils comptent peu de pages multimédias ou d’actualité.[5]

## Format et éléments XML de Sitemaps

La version 0.9 du protocole Sitemaps définit un format de document XML encodé en UTF-8 dans l’espace de noms `http://www.sitemaps.org/schemas/sitemap/0.9`.[1] Deux fichiers officiels de définition de schéma XML permettent de valider les documents. Le schéma `http://www.sitemaps.org/schemas/sitemap/0.9/sitemap.xsd` sert à valider les sitemaps et `http://www.sitemaps.org/schemas/sitemap/0.9/siteindex.xsd` les fichiers d’index de sitemaps.[2]

Toutes les valeurs XML, y compris les URL, doivent respecter la RFC 3986 (URI), la RFC 3987 (IRI) et la norme XML. Cela implique d’utiliser le codage en pourcentage des URL pour les caractères non ASCII et les références d’entités XML pour cinq caractères réservés, à savoir l’esperluette (`&` devient `&amp;`), l’apostrophe droite (`'` devient `&apos;`), le guillemet double droit (`"` devient `&quot;`), le signe supérieur à (`>` devient `&gt;`) et le signe inférieur à (`<` devient `&lt;`).[1][2] Au 23 novembre 2026, la version 0.9 du protocole Sitemaps définit six éléments de base pour un fichier sitemap.[1]

| Élément | Statut | Rôle et règles applicables aux valeurs |
| --- | --- | --- |
| `urlset` | Obligatoire | Élément racine qui englobe le contenu du fichier et déclare l’espace de noms XML du protocole 0.9.[1] |
| `url` | Obligatoire | Élément parent de chaque entrée d’URL. Toutes les autres balises de l’entrée sont ses enfants.[1] |
| `loc` | Obligatoire | URL complète de la page, commençant par le protocole (par exemple `http` ou `https`) et se terminant par une barre oblique si le serveur l’exige. Elle doit comporter moins de 2 048 caractères.[1][2] |
| `lastmod` | Facultatif | Date de dernière modification de la page au format W3C Datetime (`YYYY-MM-DD` ou date et heure complètes au format ISO 8601 avec fuseau horaire). Elle consigne la date de mise à jour de la page indépendamment de la date de génération du sitemap et des en-têtes HTTP `If-Modified-Since` (304).[1][2] |
| `changefreq` | Facultatif | Estimation générale de la fréquence à laquelle la page est susceptible de changer. Les valeurs autorisées sont `always` (documents modifiés à chaque accès), `hourly`, `daily`, `weekly`, `monthly`, `yearly` et `never` (URL archivées).[1] |
| `priority` | Facultatif | Importance de l’URL par rapport aux autres URL du même site, sur une échelle de `0.0` à `1.0`, avec `0.5` comme valeur par défaut.[1] |

La spécification et la documentation de la recherche Google fixent des règles supplémentaires pour les URL répertoriées. Les entrées doivent contenir des URL absolues et complètes. Les chemins relatifs tels que `/mypage.html` sont invalides et Google tente d’explorer les URL telles qu’elles sont écrites.[2][6] Lorsque des URL HTTP et HTTPS coexistent, les responsables du site doivent ne répertorier qu’une seule version du protocole. Ils doivent aussi retirer les identifiants de session pour éviter une exploration incomplète et redondante, et, pour les pages à cadres, inclure à la fois les URL des jeux de cadres et celles du contenu des cadres.[2] L’ordre des URL dans un sitemap n’influe pas sur la façon dont les moteurs de recherche les traitent.[2] Google précise que les sitemaps peuvent influer sur le choix de l’URL canonique. Lorsque les versions pour ordinateur et pour mobile ont des URL distinctes, Google recommande de répertorier une seule version ou d’annoter les deux.[6]

## Fichiers d’index de sitemaps et limites de taille

Au 23 novembre 2026, les fichiers sitemap XML et en texte brut sont limités à 50 000 URL et à 50 Mo (52 428 800 octets) sans compression par fichier.[1][2][6] Pour réduire la consommation de bande passante, les responsables de sites peuvent compresser les sitemaps avec gzip. Le fichier décompressé doit respecter la limite de 50 Mo. La FAQ de sitemaps.org précise que gzip est le format à utiliser pour les sitemaps compressés.[1][2]

Lorsque la liste des URL d’un site dépasse 50 000 entrées ou 50 Mo, les URL doivent être réparties entre plusieurs fichiers sitemap, qui peuvent ensuite être regroupés dans un ou plusieurs fichiers d’index.[1][2][7] Un fichier d’index utilise le même encodage UTF-8 et le même espace de noms, `http://www.sitemaps.org/schemas/sitemap/0.9`, qu’un sitemap individuel.[1][7] Au 23 novembre 2026, chaque fichier d’index peut répertorier jusqu’à 50 000 sitemaps, doit respecter la limite de 50 Mo (52 428 800 octets) sans compression et peut être compressé avec gzip.[1][2][7]

Un fichier d’index utilise quatre éléments XML définis dans la version 0.9 du protocole.[1][7]

- `sitemapindex` (obligatoire). Élément racine qui englobe toutes les entrées correspondant aux sitemaps répertoriés.[1][7]
- `sitemap` (obligatoire). Élément parent de chaque entrée de sitemap et seul type d’élément enfant direct de `sitemapindex`.[1][7]
- `loc` (obligatoire). URL qui indique l’emplacement d’un sitemap et dont les caractères réservés sont échappés au moyen d’entités XML. Le sitemap peut être un fichier XML, RSS, Atom ou en texte brut.[1][7]
- `lastmod` (facultatif). Horodatage au format W3C Datetime qui indique la dernière modification du fichier sitemap référencé, indépendamment des dates de modification des pages qu’il répertorie.[1][7]

L’ajout de `lastmod` à un index permet une récupération incrémentale des sitemaps. Les robots peuvent ainsi ne récupérer que les sitemaps récemment mis à jour.[1][2] Sur les sites qui comptent des dizaines de millions d’URL, regrouper celles qui changent fréquemment dans un petit nombre de sitemaps et renseigner leur champ `lastmod` dans l’index aide les moteurs de recherche à découvrir rapidement les mises à jour.[1][2] Au 10 décembre 2025, Google Search Console permet aux propriétaires de sites de soumettre jusqu’à 500 fichiers d’index de sitemaps par site. La soumission de sitemaps distincts permet aussi de suivre les performances de chacun dans Search Console.[6][7]

## Emplacement, portée et découverte des fichiers sitemap

L’emplacement d’un fichier sitemap détermine quelles URL sont valides dans ce fichier.[1] Selon la règle de préfixe de chemin du protocole, un sitemap hébergé à l’adresse `http://example.com/catalog/sitemap.xml` peut répertorier les URL commençant par `http://example.com/catalog/`. Les URL relevant de répertoires voisins, comme `http://example.com/images/`, ou d’un autre schéma, comme `https://example.com/catalog/page1.php`, sont considérées comme invalides et écartées.[1] Toutes les URL d’un sitemap doivent utiliser le même protocole, le même hôte et le même numéro de port que le fichier sitemap. Un sitemap à l’adresse `http://www.example.com/sitemap.xml` ne peut pas inclure d’URL de `http://subdomain.example.com`, et un sitemap à l’adresse `http://www.example.com:100/sitemap.xml` impose ce numéro de port à toutes les URL répertoriées.[1][2]

La portée d’un sitemap se limite à son répertoire et aux sous-répertoires de celui-ci. Sitemaps.org et Google recommandent donc de placer le sitemap à la racine du serveur web (`http://example.com/sitemap.xml`) pour couvrir l’ensemble du site à partir d’un seul emplacement.[1][2][6] Il reste possible de créer des sitemaps distincts par répertoire lorsque les politiques de sécurité de l’organisation cloisonnent les droits d’écriture.[1][2] Pour la recherche Google, la soumission d’un sitemap directement dans Google Search Console lève la restriction liée au répertoire parent.[6]

Les fichiers d’index sont soumis à des règles analogues concernant l’hôte et la hiérarchie des répertoires. Les sitemaps référencés doivent se trouver sur le même hôte et dans le même répertoire que le fichier d’index ou dans l’un de ses sous-répertoires.[1][7] La soumission entre hôtes, qui consiste à héberger sur un seul hôte les sitemaps de plusieurs hôtes distincts, exige de prouver la propriété de chaque hôte cible.[1][7]

Après la publication d’un sitemap, la FAQ de sitemaps.org décrit trois façons d’en informer les moteurs de recherche. On peut le soumettre directement à l’aide des outils fournis par ces moteurs, leur envoyer une notification par ping ou déclarer son emplacement dans le fichier [robots.txt](https://mimirwiki.com/fr/wiki/robots-txt).[2] La spécification du protocole d’exclusion des robots (Robots Exclusion Protocol), publiée par l’Internet Engineering Task Force (IETF) en septembre 2022 sous le numéro RFC 9309, précise dans sa section 2.2 sur la syntaxe formelle que les implémentations des analyseurs de `robots.txt` peuvent définir des lignes supplémentaires, notamment des lignes Sitemaps.[4] En juin 2023, le blog Google Search Central a annoncé la suppression prochaine du point de terminaison utilisé par Google pour recevoir les notifications de sitemap par ping.[10]

## Extensions Sitemaps pour les images, les actualités et d’autres contenus

Les fichiers sitemap XML prennent en charge des extensions du protocole qui utilisent des espaces de noms XML supplémentaires pour des types de contenu spécialisés.[1][6] Google Search Central documente des extensions pour les images, les articles d’actualité, les vidéos et les [versions localisées des pages](https://mimirwiki.com/fr/wiki/hreflang). Ces extensions peuvent être utilisées dans des sitemaps dédiés ou combinées dans un sitemap XML existant.[5][6][8][9]

| Extension | Espace de noms XML | Éléments obligatoires | Limites documentées |
| --- | --- | --- | --- |
| Sitemaps 0.9 (protocole de base) | `http://www.sitemaps.org/schemas/sitemap/0.9` | `urlset`, `url`, `loc` (ou `sitemapindex`, `sitemap`, `loc`) | 50 000 URL ou sitemaps et 50 Mo sans compression[1][7] |
| Sitemaps d’images de Google | `http://www.google.com/schemas/sitemap-image/1.1` | `image:image`, `image:loc` | Jusqu’à 1 000 balises `image:image` par élément `url`[8] |
| Sitemaps Google Actualités | `http://www.google.com/schemas/sitemap-news/0.9` | `news:news`, `news:publication`, `news:name`, `news:language`, `news:publication_date` | Une balise `news:news` par élément `url`, jusqu’à 1 000 balises `news:news` par sitemap et uniquement des articles des deux derniers jours[9] |

L’extension de Google pour les sitemaps d’images aide Googlebot à découvrir des images qui pourraient autrement lui échapper, par exemple celles chargées par JavaScript.[8] Au 10 décembre 2025, chaque élément `url` peut contenir jusqu’à 1 000 éléments enfants `image:image`, chacun contenant une URL obligatoire dans `image:loc`.[8] Les images peuvent être hébergées sur un domaine distinct, par exemple celui d’un [réseau de diffusion de contenu](https://mimirwiki.com/fr/wiki/content-delivery-network), à condition que les deux domaines soient validés dans Google Search Console et que le fichier `robots.txt` autorise l’exploration.[8] Google a retiré de sa documentation sur les sitemaps d’images quatre balises auparavant documentées (`image:caption`, `image:geo_location`, `image:title` et `image:license`), à la suite d’un billet publié en mai 2022 sur le blog Google Search Central qui annonçait la suppression de certaines balises d’extension de sitemaps.[8][10]

L’extension de Google pour les sitemaps d’actualités permet aux éditeurs de presse de fournir les métadonnées de leurs articles. Ils peuvent enrichir un sitemap général ou tenir à jour un sitemap d’actualités dédié pour en effectuer un suivi distinct dans Search Console.[9] Les éditeurs mettent à jour leur sitemap d’actualités au fur et à mesure de la publication de nouveaux articles. Google Actualités explore ces sitemaps à la même fréquence que le reste du site.[9] Seuls les articles publiés au cours des deux derniers jours peuvent y figurer. Passé ce délai, les URL des articles ou leurs blocs `news:news` sont retirés. Si un sitemap d’actualités est temporairement vide, Search Console affiche un avertissement signalant que le sitemap est vide afin que l’éditeur puisse le vérifier, sans incidence sur la recherche Google.[9] Chaque élément `url` accepte une seule balise `news:news`, et un sitemap peut contenir jusqu’à 1 000 balises `news:news`.[9] Dans `news:publication`, la valeur de `news:name` doit correspondre au nom de la publication sur `news.google.com`, sans le texte entre parenthèses. La balise `news:language` utilise un code ISO 639 de deux ou trois lettres, avec `zh-cn` pour le chinois simplifié et `zh-tw` pour le chinois traditionnel.[9] La balise `news:publication_date` indique la date de publication initiale sur le site au format W3C Datetime (`YYYY-MM-DD`, `YYYY-MM-DDThh:mmTZD` ou `YYYY-MM-DDThh:mm:ssTZD`).[9]

Google Search Central indique aussi que les entrées vidéo d’un sitemap peuvent préciser la durée, la note et la classification par âge de la vidéo. Les flux RSS, mRSS et Atom 1.0 peuvent fournir des métadonnées vidéo en plus du HTML et du contenu textuel indexable.[5][6]

## Traitement des métadonnées et des limites de Sitemaps par les moteurs de recherche

Les moteurs de recherche traitent différemment les balises de métadonnées facultatives des sitemaps. Le protocole Sitemaps n’impose pas aux robots de lire ou d’indexer les URL répertoriées.[1][3] Les éléments `urlset`, `url` et `loc` sont obligatoires dans la version 0.9 du protocole. Sitemaps.org indique que la prise en charge des éléments facultatifs (`lastmod`, `changefreq` et `priority`) varie selon le moteur de recherche et renvoie les éditeurs à la documentation de chaque fournisseur.[1][2]

La spécification définit `changefreq` comme une indication générale destinée aux robots d’exploration.[1] Ceux-ci peuvent visiter les pages marquées `hourly` moins d’une fois par heure, les pages marquées `yearly` plus d’une fois par an et vérifier périodiquement si les URL marquées `never` ont changé de manière imprévue.[1] L’élément `priority` exprime l’importance relative des URL d’un même site sur une échelle de `0.0` à `1.0`, avec `0.5` comme valeur par défaut. Il ne compare pas les pages de domaines différents. Attribuer des valeurs élevées à toutes les URL ne permet pas de les distinguer, et la spécification comme la FAQ indiquent que `priority` ne devrait pas influer sur le classement des résultats de recherche.[1][2]

Le protocole précise que la balise `lastmod` est indépendante des en-têtes HTTP `If-Modified-Since` (304) et que les moteurs de recherche peuvent combiner ces deux signaux ou les évaluer différemment.[1] Selon la FAQ de sitemaps.org, fournir des dates de modification exactes pour les fichiers statiques ou des estimations fondées sur les données pour les pages dynamiques aide les robots à ignorer les URL inchangées, ce qui réduit la consommation de bande passante et la charge du processeur du serveur.[2] Selon la documentation de Google Search Central mise à jour le 10 décembre 2025, la balise `lastmod` dans les fichiers d’index peut aider Google à planifier l’exploration des sitemaps.[7]

Google indique ne privilégier aucun des formats suivants parmi les sitemaps XML, les flux RSS, mRSS et Atom 1.0, et les sitemaps en texte brut.[6] Google utilise les sitemaps pour découvrir des URL et comme signal susceptible d’influer sur le choix de l’URL canonique. Il précise que la présence d’une URL dans un sitemap ne garantit ni son exploration ni son indexation.[5][6] Les sitemaps fonctionnent de concert avec le fichier [robots.txt](https://mimirwiki.com/fr/wiki/robots-txt), qui indique les autorisations d’accès des robots conformément à la RFC 9309. Pour accéder aux contenus répertoriés dans les sitemaps, les robots doivent y être autorisés par `robots.txt`.[4][8] Selon les conditions d’utilisation de Sitemaps.org, Google, Yahoo et Microsoft se réservent chacun le droit d’utiliser le protocole partiellement ou de cesser de le prendre en charge dans n’importe lequel de leurs services.[3]

## Questions fréquentes

### Qu’est-ce qu’un sitemap ?

Un sitemap est un fichier lisible par machine dans lequel un site web répertorie les pages, vidéos, images et autres fichiers accessibles aux robots d’exploration, ainsi que des métadonnées telles que les dates de dernière modification et les versions dans d’autres langues. Les moteurs de recherche lisent les sitemaps pour découvrir et explorer les URL plus efficacement. [1][5]

### Combien d’URL un sitemap peut-il contenir et quelle est sa taille maximale ?

Au 23 novembre 2026, chaque fichier sitemap XML ou texte peut contenir jusqu’à 50 000 URL et ne doit pas dépasser 50 Mo (52 428 800 octets) sans compression. Un fichier d’index peut référencer jusqu’à 50 000 sitemaps sous la même limite de 50 Mo sans compression. Les fichiers peuvent être compressés avec gzip. [1][2][6][7]

### Quels éléments XML sont obligatoires dans un sitemap et dans un fichier d’index ?

Un sitemap XML standard doit contenir l’élément racine `urlset`, qui déclare l’espace de noms de la version 0.9, un élément parent `url` pour chaque entrée et un élément enfant `loc` contenant l’URL complète. Un fichier d’index requiert les éléments `sitemapindex`, `sitemap` et `loc`. L’élément enfant `lastmod` est facultatif. [1][7]

### La balise priority modifie-t-elle le classement des résultats de recherche ?

Selon le protocole Sitemaps et sa FAQ, `priority` indique l’importance d’une URL par rapport aux autres URL du même site sur une échelle de `0.0` à `1.0` (`0.5` par défaut). Cette balise ne permet pas de comparer les pages de sites différents et ne devrait pas modifier le classement des résultats de recherche. [1][2]

### Comment les moteurs de recherche découvrent-ils un fichier sitemap ?

La FAQ de sitemaps.org décrit la soumission directe aux moteurs de recherche, la notification par ping et la déclaration de l’emplacement du sitemap dans `robots.txt`. La RFC 9309 précise que les analyseurs de `robots.txt` peuvent prendre en charge des lignes Sitemaps. En juin 2023, le blog Google Search Central a annoncé la suppression prochaine du point de terminaison de Google pour les notifications de sitemap par ping. Google Search Console reste un moyen de soumission directe. [2][4][6][10]

### Tous les sites web ont-ils besoin d’un sitemap ?

Selon la documentation de Google Search Central mise à jour le 10 décembre 2025, les sitemaps sont utiles aux sites volumineux, aux sites récents qui ont peu de liens externes et aux sites riches en vidéos, en images ou en contenus d’actualité. Les petits sites d’environ 500 pages ou moins peuvent se passer de sitemap lorsque les liens internes donnent accès à toutes les pages et que le site comporte peu de pages multimédias ou d’actualité. [5]

## Phrases citables

- Sitemaps.org est soutenu par Google, Inc., Yahoo, Inc. et Microsoft Corporation. La spécification de son protocole est publiée sous licence Creative Commons Attribution - Partage dans les mêmes conditions (version 2.5). [3]
- Au 23 novembre 2026, la version 0.9 du protocole Sitemaps exige l’encodage UTF-8, l’espace de noms XML http://www.sitemaps.org/schemas/sitemap/0.9 et les éléments urlset, url et loc. La valeur de loc doit compter moins de 2 048 caractères. [1]
- Au 23 novembre 2026, un fichier sitemap peut contenir au maximum 50 000 URL et ne doit pas dépasser 50 Mo (52 428 800 octets) sans compression. Un fichier d’index peut répertorier au maximum 50 000 sitemaps sous la même limite de 50 Mo sans compression. [1][2]
- La version 0.9 du protocole Sitemaps fournit les schémas de validation XML sitemap.xsd et siteindex.xsd. Elle prend aussi en charge RSS 2.0, Atom 0.3 ou 1.0 et les fichiers en texte brut encodés en UTF-8. [1][2]
- La RFC 9309, publiée par l’IETF en septembre 2022, indique dans la description de la syntaxe formelle ABNF de robots.txt que les implémentations des analyseurs peuvent définir des lignes supplémentaires, notamment des lignes Sitemaps. [4]
- Au 10 décembre 2025, Google Search Console autorise jusqu’à 500 fichiers d’index de sitemaps par site. La soumission d’un sitemap dans Search Console lève la restriction de portée appliquée par défaut au répertoire parent. [6][7]
- Au 10 décembre 2025, l’extension de Google pour les sitemaps d’images (http://www.google.com/schemas/sitemap-image/1.1) autorise jusqu’à 1 000 balises image:image par élément url. Google a retiré de sa documentation les balises image:caption, image:geo_location, image:title et image:license. [8]
- L’extension de Google pour les sitemaps d’actualités (http://www.google.com/schemas/sitemap-news/0.9) autorise jusqu’à 1 000 entrées news:news par sitemap et les réserve aux articles publiés au cours des deux derniers jours. [9]

## Chronologie

- 2008-02-27: Sitemaps.org met à jour ses conditions d’utilisation, désigne Google, Inc., Yahoo, Inc. et Microsoft Corporation comme organisations de soutien et précise que la spécification est publiée sous licence Creative Commons Attribution - Partage dans les mêmes conditions 2.5. [3]
- 2016-11-21: Sitemaps.org met à jour sa FAQ pour documenter les limites de 50 Mo (52 428 800 octets) et de 50 000 URL ainsi que les schémas XML sitemap.xsd et siteindex.xsd. [2]
- 2022-05: Le blog Google Search Central annonce la suppression de certaines balises d’extension de sitemaps. [8][10]
- 2022-09: L’IETF publie la RFC 9309 sur le protocole d’exclusion des robots (Robots Exclusion Protocol). La description de la syntaxe formelle ABNF précise que les analyseurs de robots.txt peuvent définir des lignes supplémentaires, notamment des lignes Sitemaps. [4]
- 2023-06: Le blog Google Search Central annonce la suppression prochaine du point de terminaison utilisé par Google pour recevoir les notifications de sitemap par ping. [10]
- 2025-12-10: Google Search Central met à jour sa documentation de présentation des sitemaps, ainsi que celle consacrée aux fichiers d’index et aux sitemaps d’images. [5][7][8]

## Sources

1. sitemaps.org - Protocol. sitemaps.org. https://www.sitemaps.org/protocol.html (consulté 2026-11-23; tier 3: official site)
2. sitemaps.org - FAQ. sitemaps.org. publié 2016-11-21. https://www.sitemaps.org/faq.html (consulté 2026-11-23; tier 3: official site)
3. sitemaps.org - Terms of service. sitemaps.org. publié 2008-02-27. https://www.sitemaps.org/terms.html (consulté 2026-11-23; tier 3: official site)
4. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). publié 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (consulté 2026-11-23; tier 1: government or public registry)
5. What Is a Sitemap | Google Search Central | Documentation | Google for Developers. Google Search Central. publié 2025-12-10. https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview (consulté 2026-11-23; tier 3: official site)
6. Build and Submit a Sitemap | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap (consulté 2026-11-23; tier 3: official site)
7. Manage Your Sitemaps With Sitemap Index Files | Google Search Central | Documentation | Google for Developers. Google Search Central. publié 2025-12-10. https://developers.google.com/search/docs/crawling-indexing/sitemaps/large-sitemaps (consulté 2026-11-23; tier 3: official site)
8. Image Sitemaps | Google Search Central | Documentation | Google for Developers. Google Search Central. publié 2025-12-10. https://developers.google.com/search/docs/crawling-indexing/sitemaps/image-sitemaps (consulté 2026-11-23; tier 3: official site)
9. Create a News Sitemap | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/crawling-indexing/sitemaps/news-sitemap (consulté 2026-11-23; tier 3: official site)
10. Sitemaps ping endpoint is going away | Google Search Central Blog | Google for Developers. Google Search Central Blog. publié 2023-06. https://developers.google.com/search/blog/2023/06/sitemaps-lastmod-ping (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "Sitemaps." Version 3d58f6c5, 2026-11-23. https://mimirwiki.com/fr/wiki/sitemaps
