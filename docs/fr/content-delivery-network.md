---
title: "Réseau de diffusion de contenu"
subtitle: "Réseau géographiquement distribué de serveurs de cache qui délivre du contenu web depuis des emplacements proches des utilisateurs finaux"
canonical_url: https://mimirwiki.com/fr/wiki/content-delivery-network
language: fr
page_class: concept
revision_sha256: 0a1f1ed47bc365944507fd96aa3203def6f98a686b08dc0fd433eeeffc13ba37
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/content-delivery-network.md
  txt: https://mimirwiki.com/fr/wiki/content-delivery-network.txt
  json: https://mimirwiki.com/fr/wiki/content-delivery-network.json
  jsonld: https://mimirwiki.com/fr/wiki/content-delivery-network.jsonld
translations:
  en: https://mimirwiki.com/wiki/content-delivery-network
  ko: https://mimirwiki.com/ko/wiki/content-delivery-network
  ja: https://mimirwiki.com/ja/wiki/content-delivery-network
  zh: https://mimirwiki.com/zh/wiki/content-delivery-network
  es: https://mimirwiki.com/es/wiki/content-delivery-network
  de: https://mimirwiki.com/de/wiki/content-delivery-network
  pt: https://mimirwiki.com/pt/wiki/content-delivery-network
  ru: https://mimirwiki.com/ru/wiki/content-delivery-network
  it: https://mimirwiki.com/it/wiki/content-delivery-network
  hi: https://mimirwiki.com/hi/wiki/content-delivery-network
  ar: https://mimirwiki.com/ar/wiki/content-delivery-network
---

# Réseau de diffusion de contenu

> Un réseau de diffusion de contenu (CDN) est un ensemble distribué de serveurs qui stocke des copies de contenu web à des emplacements proches des utilisateurs finaux. Agissant comme un cache HTTP partagé et géré entre les clients et les serveurs d'origine, un CDN réduit la latence, diminue la charge des serveurs d'origine et améliore la disponibilité. Les documents de l'IETF associés couvrent la mise en cache HTTP, les en-têtes de cache ciblés, la distribution de services par anycast et l'interconnexion de CDN.

Un réseau de diffusion de contenu (Content Delivery Network, CDN) est un système de serveurs géographiquement distribués qui stocke des copies d'objets web et répond aux requêtes des clients depuis des emplacements proches des utilisateurs finaux. Agissant comme un cache HTTP partagé et géré entre les clients et les serveurs d'origine, un CDN réduit la latence des réponses, diminue la charge des serveurs d'origine et améliore la fiabilité de la diffusion en cas de trafic intense. Plusieurs documents de l'Internet Engineering Task Force (IETF) s'y rapportent : la mise en cache HTTP (RFC 9111), le contrôle de cache ciblé pour les CDN (RFC 9213), la distribution de services par anycast (RFC 4786) et l'interconnexion de CDN (RFC 6707 et RFC 7336). Les déploiements commerciaux de CDN distribuent aussi bien des ressources statiques que du contenu web dynamique via des points de présence (Points of Presence, PoP) répartis dans le monde, tout en introduisant des compromis opérationnels en matière de fraîcheur du cache, d'exposition en matière de sécurité et de dépendance à la disponibilité de tiers.

**Aussi connu sous le nom de:** CDN, Réseau de distribution de contenu (Content Distribution Network), Réseau de diffusion de contenu (Content Delivery Network, CDN)

## Faits clés

- **Classification du cache:** Cache HTTP partagé et géré [7]
- **Norme de mise en cache HTTP:** RFC 9111 (STD 98, juin 2022) [1]
- **En-tête de cache ciblé:** CDN-Cache-Control (RFC 9213, juin 2022) [2]
- **Pratique de routage anycast:** RFC 4786 (BCP 126, décembre 2006), IPv4 et IPv6 via IGP ou BGP [5]
- **Cadre d'interconnexion:** Énoncé du problème CDNI (RFC 6707) et cadre CDNI (RFC 7336) [4]

## Informations de base

- **Catégorie:** Infrastructure réseau distribuée et cache HTTP partagé et géré [7]
- **Nœuds de périphérie:** Centres de données répartis géographiquement, appelés emplacements périphériques (edge locations) ou points de présence (PoP) [8]
- **Sources d'origine:** Serveurs HTTP faisant autorité, serveurs web ou compartiments de stockage d'objets [8]
- **Spécification de mise en cache HTTP:** RFC 9111 de l'IETF (STD 98, juin 2022), remplaçant la RFC 7234 [1]
- **Contrôle de cache ciblé:** En-tête de réponse CDN-Cache-Control (RFC 9213 de l'IETF, juin 2022) [2]
- **Directives ciblées obligatoires:** max-age, must-revalidate, no-store, no-cache, private [2]
- **Document de pratique anycast:** RFC 4786 de l'IETF (BCP 126, décembre 2006) pour IPv4 et IPv6 [5]
- **Énoncé du problème CDNI:** RFC 6707 de l'IETF (Informational, septembre 2012) [3]
- **Cadre CDNI:** RFC 7336 de l'IETF (Informational, août 2014), remplaçant la RFC 3466 [4]
- **Principaux actifs diffusés:** Ressources statiques (HTML, CSS, JavaScript, images, médias) et contenu web dynamique [8]
- **Expiration du cache par défaut de CloudFront:** 24 heures (minimum 0 seconde, pas de maximum fixe) (au 2026-11-23) [8]
- **Garantie d'intégrité côté client:** Subresource Integrity (SRI) pour les CDN de ressources statiques tiers [6]

## Architecture des réseaux de diffusion de contenu et points de présence

Un réseau de diffusion de contenu (CDN) fonctionne comme un ensemble de serveurs de cache géographiquement répartis, qui stockent des copies de données web et répondent aux requêtes des clients depuis des emplacements proches des utilisateurs finaux.[6][8] Les serveurs d'origine détiennent la version de référence des objets web, tels que les pages HTML, les feuilles de style (CSS), les fichiers JavaScript, les images et les fichiers médias. Il peut s'agir de serveurs web, de serveurs HTTP personnalisés ou de services de stockage d'objets comme les compartiments Amazon S3.[6][8] Les emplacements périphériques (edge locations), également appelés points de présence (PoP), sont des ensembles de serveurs situés dans des centres de données répartis, où un CDN met en cache des copies de ces objets à proximité des visiteurs.[8]

Lorsqu'un client demande un objet servi via un CDN, le réseau achemine la requête vers un emplacement périphérique offrant une faible latence.[8] Si une copie utilisable est déjà stockée à cet emplacement, le serveur la renvoie directement sans transmettre la requête au serveur d'origine.[7][8] Si l'objet est absent, le serveur périphérique récupère la version de référence auprès du serveur d'origine et conserve une copie pour les requêtes suivantes.[8] La distance géographique influençant la latence de manière proportionnelle, rapprocher les serveurs des utilisateurs finaux raccourcit le temps d'aller-retour de la diffusion.[6] Des fournisseurs commerciaux comme Amazon CloudFront acheminent aussi les requêtes sur un réseau fédérateur privé (le réseau dorsal AWS) afin de réduire le nombre de réseaux intermédiaires traversés. Cela diminue le temps jusqu'au premier octet et augmente les débits de transfert, tout en stockant des copies sur plusieurs emplacements périphériques pour garantir la disponibilité.[8]

Dans l'architecture HTTP, un CDN joue le rôle de cache partagé et géré, déployé explicitement par les opérateurs de services pour décharger les serveurs d'origine de l'analyse des requêtes, de la restauration de sessions basée sur les cookies, des requêtes de base de données et du rendu des gabarits.[7] La RFC 6707 identifie trois avantages principaux du déploiement d'un CDN pour les contenus pouvant être mis en cache : un coût de diffusion réduit, une meilleure qualité d'expérience pour les utilisateurs finaux et une robustesse accrue de la diffusion.[3] Les CDN sont largement utilisés pour servir des bibliothèques statiques (comme Bootstrap et jQuery), des sites web statiques complets et du contenu web dynamique.[6][8] À la date du 2026-11-23, Amazon CloudFront propage les configurations de distribution (serveurs d'origine, journalisation, noms de domaine attribués ou personnalisés et contrôles d'accès tels que les URL signées et les cookies signés pour le contenu privé) vers tous les emplacements périphériques, tout en récupérant les objets à la demande. Il propose à la fois des distributions standard autonomes et des distributions multi-locataires via CloudFront SaaS Manager.[8] À la même date, CloudFront conserve par défaut les objets dans les emplacements périphériques pendant 24 heures (avec un minimum de 0 seconde et sans maximum fixe), facture le transfert de données sortantes depuis les emplacements périphériques ainsi que les requêtes HTTP ou HTTPS, et ne facture aucuns frais de transfert depuis les origines AWS (Amazon S3, Elastic Load Balancing et Amazon API Gateway) vers CloudFront.[8]

## Mécanismes de mise en cache HTTP dans les réseaux de diffusion de contenu (RFC 9111)

La mise en cache par les CDN repose sur la spécification HTTP Caching, publiée par l'Internet Engineering Task Force (IETF) en juin 2022 sous le numéro RFC 9111 (STD 98), rédigée par R. Fielding (Adobe), M. Nottingham (Fastly) et J. Reschke (greenbytes), qui remplace la RFC 7234.[1] La RFC 9111 définit un cache HTTP comme un espace de stockage local de messages de réponse, accompagné du sous-système qui contrôle leur stockage, leur récupération et leur suppression. Il réduit ainsi le temps de réponse et la consommation de bande passante lors de requêtes équivalentes ultérieures.[1]

La mise en cache HTTP distingue les caches privés, qui servent un seul utilisateur (généralement dans un navigateur web), et les caches partagés, placés sur des intermédiaires entre clients et serveurs pour servir plusieurs utilisateurs.[1][7] MDN Web Docs subdivise en outre les caches partagés en caches proxy, généralement exploités en dehors du contrôle du développeur du service, et en caches gérés, explicitement déployés par les opérateurs de services. Ces derniers incluent les reverse proxies, les CDN et les service workers utilisant l'API Cache.[7] Avec le chiffrement HTTPS généralisé, les caches proxy réseau placés sur le trajet transmettent généralement le trafic chiffré sans l'inspecter ni mettre en cache les réponses, sauf dans des environnements d'entreprise contrôlés où un proxy de terminaison TLS déchiffre le trafic à l'aide d'une autorité de certification gérée par l'organisation.[7]

Un cache identifie les réponses stockées à l'aide d'une clé de cache composée au minimum de la méthode de requête et de l'URI cible, bien que de nombreux caches déployés ne stockent que les réponses `GET` indexées par URI.[1] Pour les ressources soumises à la négociation de contenu, les caches intègrent à la clé de cache les en-têtes de requête spécifiés dans l'en-tête de réponse `Vary`.[1] La plupart des éléments mis en cache sont des réponses `200 (OK)` à des requêtes `GET`, mais les redirections, les réponses `404 (Not Found)` et les réponses `206 (Partial Content)` peuvent aussi être stockées lorsque les règles le permettent.[1] Selon la section 3 de la RFC 9111, un cache partagé doit éviter de stocker une réponse lorsque la directive `no-store` est présente, lorsque `private` est présent sans autoriser un stockage partagé modifié, ou lorsque la requête contient un en-tête `Authorization` sans directive de réponse autorisant explicitement la mise en cache partagée. Le stockage exige également une méthode reconnue, un code de statut final et un indicateur de mise en cache tel que `public`, `Expires`, `max-age`, `s-maxage`, une extension de cache ou un code de statut mis en cache de manière heuristique.[1]

Les réponses stockées existent dans l'un de deux états : fraîche (réutilisable sans contacter le serveur d'origine) ou périmée (nécessitant une validation auprès de l'origine pour être rafraîchie, sauf si un cache déconnecté est autorisé à servir du contenu périmé).[1][7] La fraîcheur utilise des valeurs `delta-seconds` non négatives plafonnées à `2147483648` (2^31, soit plus de 68 ans) pour éviter les dépassements d'entier.[1] Les caches partagés indiquent le temps écoulé depuis le stockage avec l'en-tête `Age`. Par exemple, une réponse portant `Cache-Control: max-age=604800` (une semaine), stockée pendant un jour par un cache partagé, est servie avec `Age: 86400`, ce qui laisse 518 400 secondes de fraîcheur restantes pour les clients en aval.[7] Lorsque `Cache-Control` est absent, la mise en cache heuristique peut réutiliser les réponses comportant un en-tête `Last-Modified` pendant environ 10 % du temps écoulé depuis la dernière modification.[7] Comme le HTTP de base ne définit aucun mécanisme de suppression explicite, les caches gérés tels que les CDN proposent une purge hors bande via des tableaux de bord, des appels d'API ou des redémarrages. Ils peuvent aussi exécuter une logique de cache personnalisée, comme des règles en Varnish Configuration Language (VCL).[7]

| En-tête ou directive | Portée | Fonction dans la mise en cache HTTP et CDN |
| --- | --- | --- |
| `Cache-Control: max-age` | Caches privés et partagés | Définit la durée de fraîcheur en secondes à compter de la génération de la réponse.[1][7] |
| `Cache-Control: s-maxage` | Caches partagés | Définit la durée de fraîcheur spécifiquement pour les caches partagés.[1][2] |
| `Cache-Control: private` | Caches privés | Limite le stockage des réponses personnalisées aux caches d'un seul utilisateur.[1][7] |
| `Cache-Control: no-store` | Tous les caches standard | Empêche les caches de stocker la réponse.[1] |
| `Cache-Control: no-cache` | Tous les caches standard | Exige une validation auprès de l'origine avant de réutiliser une réponse stockée.[1][2] |
| `Age` | Caches partagés | Indique le nombre de secondes écoulées depuis la génération de la réponse.[1][7] |
| `Expires` | HTTP/1.0 et HTTP/1.1 (héritage) | Précise l'expiration de la réponse sous forme d'horodatage explicite.[1][7] |
| `Vary` | Construction de la clé de cache | Liste les en-têtes de requête intégrés à la clé de cache pour la négociation de contenu.[1] |

## Contrôle de cache HTTP ciblé et CDN-Cache-Control (RFC 9213)

Les déploiements de CDN s'insèrent souvent dans des topologies de cache à plusieurs niveaux, avec les caches des serveurs d'origine, les caches du réseau d'origine et les caches des navigateurs. Cela crée un besoin d'appliquer des politiques de cache différentes à chaque catégorie de cache.[2] Si `Cache-Control` inclut `s-maxage` pour les caches partagés, il ne propose pas de ciblage cohérent pour d'autres directives telles que `stale-while-revalidate`.[2] Les premières implémentations de CDN reposaient sur des en-têtes propres à chaque fournisseur, comme `Surrogate-Control`, ce qui limitait l'interopérabilité entre fournisseurs.[2][7]

En juin 2022, l'IETF a publié la RFC 9213 (Standards Track), Targeted HTTP Cache Control, rédigée par S. Ludin (Akamai), M. Nottingham (Fastly) et Y. Wu ([Cloudflare](https://mimirwiki.com/fr/wiki/cloudflare)).[2] La RFC 9213 établit une convention générale pour les en-têtes de réponse HTTP de contrôle de cache ciblé et définit spécifiquement `CDN-Cache-Control` pour les caches de CDN.[2] Les éditeurs ayant une relation d'invalidation avec leur CDN peuvent attribuer des durées de vie plus longues dans `CDN-Cache-Control`, tout en conservant des durées plus courtes dans `Cache-Control` pour les navigateurs et autres intermédiaires.[2]

Les en-têtes de contrôle de cache ciblés sont définis comme des structures de dictionnaire HTTP (HTTP Dictionary Structured Fields). Chaque membre du dictionnaire est une directive de réponse de cache HTTP (y compris les directives d'extension), et ses valeurs sont associées aux types Boolean, String, Token, Integer ou Decimal des Structured Fields.[2] Comme la gestion des erreurs diffère de celle de `Cache-Control`, les implémentations utilisent un analyseur de Structured Fields pour les champs ciblés. Elles ignorent tout champ vide ou produisant une erreur d'analyse, en se rabattant sur les autres mécanismes de contrôle de cache.[2]

Chaque cache implémentant la RFC 9213 maintient une liste ordonnée de noms d'en-têtes cibles, de la priorité la plus haute à la plus basse, par exemple `[ExampleCDN-Cache-Control, CDN-Cache-Control]`.[2] Pour chaque réponse reçue, le cache sélectionne le premier champ valide et non vide de cette liste pour régir le comportement de mise en cache, et ignore `Cache-Control` et `Expires` pour cette réponse.[2] Les champs ciblés absents de la liste cible d'un cache doivent être transmis sans modifier le comportement de ce cache.[2] Les caches prenant en charge ce mécanisme doivent implémenter cinq directives dans les champs ciblés : `max-age`, `must-revalidate`, `no-store`, `no-cache` et `private`.[2] La précédence correspond à celle de `Cache-Control` : `no-store` et `no-cache` rendent `max-age` inopérant, et les directives d'extension non reconnues sont ignorées.[2]

## Distribution de services par anycast (RFC 4786)

Le routage anycast, documenté dans la Best Current Practice de l'IETF RFC 4786 (BCP 126, décembre 2006) par J. Abley (Afilias Canada) et K. Lindqvist (Netnod Internet Exchange), permet à une même adresse de service d'être joignable sur deux nœuds distincts ou plus. Le système de routage achemine chaque requête cliente vers l'un d'entre eux.[5] La RFC 4786 décrit cette pratique pour les services Internet en général et prend les serveurs DNS comme exemple principal.[5] Pour déployer l'anycast, un opérateur associe une adresse de service stable (IPv4 ou IPv6) à au moins deux nœuds anycast distincts et annonce l'accessibilité de cette adresse au sein d'un système de routage.[5]

Lorsqu'un client envoie des paquets vers une adresse de service anycast, le système de routage dirige les datagrammes vers l'un des nœuds disponibles, en fonction de la topologie du réseau et du point d'origine de la requête.[5] La région topologique d'un réseau dont les paquets atteignent un nœud donné s'appelle sa zone de desserte (catchment).[5] La RFC 4786 distingue deux portées de déploiement : l'anycast à portée locale, qui propage les routes via un protocole de passerelle intérieure (Interior Gateway Protocol, IGP) afin qu'un nœud ne soit visible que dans une partie du système de routage, et l'anycast à portée globale, qui annonce l'accessibilité sur l'Internet mondial à l'aide du protocole BGP (Border Gateway Protocol, RFC 4271).[5] L'anycast fonctionne sans renvoi de serveurs ni DNS à rotation, bien que les applications puissent combiner l'anycast avec une distribution basée sur les noms si nécessaire.[5]

La RFC 4786 documente plusieurs contraintes opérationnelles inhérentes à la distribution de services par anycast.[5]

- État et durée des transactions : l'anycast impose des contraintes sur les transactions de longue durée, l'état des transactions côté serveur et la synchronisation des données entre nœuds.[5]
- Répartition inégale de la charge : un équilibrage fin de la charge entre les nœuds anycast est difficile à obtenir, car la topologie du routage détermine la taille des zones de desserte. Les charges de requêtes et de trafic restent donc généralement déséquilibrées entre les nœuds, même si l'anycast favorise la fiabilité et une mise à l'échelle grossière.[5]
- Surveillance de la disponibilité : la mesure de la disponibilité est plus complexe avec l'anycast, car l'accessibilité observée varie selon le réseau du client. La population de clients servie par chaque nœud n'est ni statique ni réellement déterministe.[5]

## Normes d'interconnexion des réseaux de diffusion de contenu (RFC 6707 et RFC 7336)

L'interconnexion de réseaux de diffusion de contenu (Content Delivery Network Interconnection, CDNI) permet à des CDN autonomes de fonctionner ensemble, afin qu'un CDN puisse livrer du contenu aux utilisateurs finaux pour le compte d'un autre CDN.[3] La croissance du trafic vidéo et multimédia a poussé les opérateurs commerciaux de CDN à étendre leurs capacités, et a conduit de nombreux fournisseurs de services réseau (Network Service Providers, NSP) à déployer leurs propres CDN.[3] Comme un CDN unique peut ne pas disposer d'une présence géographique ou de ressources suffisantes à proximité de chaque réseau d'accès des utilisateurs, l'interconnexion de CDN distincts mutualise leurs implantations et leurs capacités. Elle assure ainsi une diffusion de bout en bout, des fournisseurs de contenu (Content Service Providers, CSP) jusqu'aux utilisateurs finaux.[3]

L'IETF a défini ce domaine dans la RFC 6707 (Informational, septembre 2012, par B. Niven-Jenkins, F. Le Faucheur et N. Bitar) et a établi l'architecture générale dans la RFC 7336 (Informational, août 2014, par L. Peterson, B. Davie et R. van Brandenburg). La RFC 7336 remplace la RFC 3466.[3][4] Dans le modèle CDNI, un CSP contracte avec un CDN faisant autorité ou amont (`uCDN`), qui peut servir lui-même les requêtes ou déléguer la diffusion à un ou plusieurs CDN aval (`dCDN`), comme un CDN exploité par un NSP. Le dernier CDN aval qui sert l'utilisateur final est le CDN de livraison (Delivering CDN).[3][4]

Lors d'un flux de diffusion interconnecté, l'agent utilisateur contacte d'abord le CDN amont, qui peut rediriger la requête via une redirection DNS ou HTTP vers un CDN aval plus proche de l'utilisateur.[3][4] La RFC 7336 distingue la redirection de requête CDNI itérative (le CDN amont redirige le client vers le système de routage des requêtes du CDN aval selon sa propre logique locale) de la redirection récursive (le CDN amont interroge d'abord l'interface de redirection du CDN aval et intègre sa réponse, pouvant éventuellement rediriger le client directement vers un surrogate aval).[4] Si le CDN aval ne possède pas l'élément demandé, il l'acquiert auprès du CDN amont, lequel l'acquiert auprès du CSP si nécessaire.[3] Les règles et métadonnées CDNI s'appliquent à un `CDN-Domain` (un FQDN représentant un ensemble de contenus), tandis qu'un `Distinguished CDN-Domain` est alloué strictement pour l'acquisition ou la redirection inter-CDN et n'apparaît jamais dans les requêtes des clients.[4]

| Interface CDNI | Moment d'exécution | Rôle défini dans les RFC 6707 et RFC 7336 |
| --- | --- | --- |
| CDNI Control Interface | Amorçage et opérations déclenchées | Coordonne les actions administratives et comprend l'interface de déclenchement (Trigger Interface) pour pré-positionner, revalider et purger les métadonnées et le contenu à la suite d'actions du CSP.[3][4] |
| CDNI Request Routing Interface | Synchrone et asynchrone | Gère la redirection DNS ou HTTP des requêtes entre CDN amont et aval, et échange les annonces dynamiques d'empreinte (footprint).[3][4] |
| CDNI Metadata Interface | Synchrone ou asynchrone | Échange les métadonnées de distribution et les politiques de livraison délimitées par CDN-Domain entre les CDN interconnectés.[3][4] |
| CDNI Logging Interface | Temps réel et différé | Échange les enregistrements de journalisation de livraison entre CDN pairs à des fins de comptabilité et de visibilité opérationnelle.[3][4] |

## Limites des réseaux de diffusion de contenu, obsolescence du cache et risques de sécurité

Les déploiements de CDN présentent des compromis opérationnels et de sécurité liés à l'obsolescence du cache, à la confidentialité des caches partagés, aux pannes de tiers et à l'intégrité des ressources.[1][2][6][7]

Comme HTTP repose sur un modèle de fraîcheur de bout en bout unique, configurer sur un CDN des durées de fraîcheur plus longues que sur les caches en aval peut réduire l'efficacité de ces derniers.[2] La RFC 9213 illustre cette interaction avec une réponse servie avec `Age: 1800`, `Cache-Control: max-age=600` et `CDN-Cache-Control: max-age=3600` : au bout de 30 minutes, l'objet reste frais pour le cache du CDN, alors qu'il apparaît déjà périmé pour les caches en aval régis par la limite de 600 secondes.[2] De plus, un cache déconnecté qui ne peut pas joindre un serveur d'origine peut servir des réponses périmées dans les conditions autorisées.[1]

Dépendre d'un CDN externe introduit une dépendance de disponibilité envers un tiers.[6] MDN Web Docs souligne que si un CDN tiers subit une panne, est bloqué dans une région ou cesse définitivement son activité, les sites qui en dépendent ne fonctionnent plus.[6] Charger des bibliothèques tierces comme Bootstrap ou jQuery depuis un domaine CDN externe peut aussi dégrader les performances dans certains cas. Les navigateurs doivent effectuer des résolutions DNS et des établissements de connexion supplémentaires vers l'hôte tiers. Par ailleurs, les navigateurs modernes cloisonnent les caches HTTP par origine (au moyen d'un double échantillonnage, ou double keying, avec l'identité du site référent, pour atténuer les risques liés à la vie privée et aux attaques par canal temporel). La même bibliothèque tierce doit donc être téléchargée séparément pour chaque site.[1][6]

Les caches CDN partagés présentent également des risques de sécurité et d'isolation des données.[1][6][7] La compromission d'un CDN tiers permet à des attaquants de servir du contenu malveillant aux visiteurs des sites dépendants, ce qui rend nécessaires des protections côté client, telles que Subresource Integrity (SRI), pour les ressources statiques tierces.[6] Stocker des réponses personnalisées dans un cache partagé sans les marquer `Cache-Control: private` peut exposer les données d'un utilisateur à d'autres utilisateurs, et la seule présence d'un cookie ne suffit pas à rendre une réponse HTTP privée.[7] La RFC 9111 identifie en outre l'empoisonnement de cache, les attaques par canal temporel et la mise en cache d'informations sensibles comme des considérations de sécurité essentielles pour les systèmes de cache HTTP.[1]

## Questions fréquentes

### Qu'est-ce qu'un réseau de diffusion de contenu (CDN) ?

Un réseau de diffusion de contenu (CDN) est un ensemble de serveurs géographiquement distribués qui stocke des copies de contenu web et répond aux requêtes depuis des emplacements périphériques proches des utilisateurs finaux. Agissant comme un cache HTTP partagé et géré entre les clients et les serveurs d'origine, un CDN réduit la latence, diminue la charge des serveurs d'origine et améliore la disponibilité. [6][7][8]

### En quoi CDN-Cache-Control diffère-t-il du Cache-Control standard ?

Les directives Cache-Control standard définies dans la RFC 9111 s'appliquent largement aux navigateurs et aux caches partagés, avec un ciblage limité par couche. CDN-Cache-Control, normalisé dans la RFC 9213 en juin 2022, est un champ structuré de dictionnaire spécifiquement destiné aux caches de CDN. Les éditeurs peuvent ainsi définir des politiques de cache CDN distinctes, le CDN ignorant alors Cache-Control et Expires pour cette réponse. [2][7]

### Qu'est-ce que le routage anycast BGP selon la RFC 4786 ?

L'anycast BGP à portée globale, documenté dans la RFC 4786 (BCP 126), annonce la même adresse IP de service depuis plusieurs emplacements distincts. Le système de routage choisit ainsi le nœud pour chaque requête en fonction de sa topologie et du point d'où provient la requête. Il favorise la fiabilité du service et une mise à l'échelle grossière sans nécessiter de renvois DNS à rotation, même si la charge de trafic entre les nœuds tend à rester inégale. [5]

### Qu'est-ce que l'interconnexion de CDN (CDNI) ?

L'interconnexion de CDN (CDNI), décrite dans la RFC 6707 et encadrée par la RFC 7336, est une relation entre des CDN distincts. Elle permet à un CDN amont faisant autorité de déléguer la diffusion de contenu à un CDN aval plus proche des utilisateurs finaux. Elle coordonne la diffusion à travers quatre domaines d'interface : Control (y compris une interface de déclenchement, Trigger Interface), Request Routing, Metadata et Logging. [3][4]

### Un CDN peut-il exposer des données personnelles ou servir du contenu périmé ?

Oui. Comme un CDN fonctionne comme un cache partagé, le stockage de réponses personnalisées sans la directive Cache-Control: private peut exposer le contenu d'un utilisateur à d'autres utilisateurs, et les seuls cookies ne suffisent pas à marquer une réponse comme privée. Par ailleurs, accorder à un CDN une durée de fraîcheur plus longue que celle des caches en aval peut faire arriver les réponses déjà périmées sur ces caches. [2][7]

### Quels risques présente le chargement de bibliothèques statiques depuis un CDN tiers ?

MDN Web Docs énumère trois inconvénients par rapport à l'hébergement autonome des ressources statiques. Une panne, un blocage régional ou un arrêt d'un tiers peut casser les sites qui en dépendent. Un CDN compromis peut servir des fichiers malveillants, sauf si des contrôles tels que Subresource Integrity (SRI) sont appliqués. Enfin, les origines distinctes ajoutent des résolutions DNS et une surcharge de connexion, tandis que le cloisonnement des caches du navigateur empêche la réutilisation d'un même actif entre sites. [6]

## Phrases citables

- L'IETF a publié la RFC 9111 (STD 98) en juin 2022 en tant que spécification HTTP Caching de la voie des normes (Standards Track), remplaçant la RFC 7234. [1]
- La RFC 9213, publiée en juin 2022 par des auteurs d'Akamai, de Fastly et de Cloudflare, définit l'en-tête de réponse HTTP CDN-Cache-Control pour les caches de CDN. [2]
- Selon la RFC 9213, les caches implémentant un champ de contrôle de cache ciblé doivent prendre en charge les directives max-age, must-revalidate, no-store, no-cache et private. [2]
- La RFC 4786 (BCP 126), publiée en décembre 2006, documente les pratiques opérationnelles de distribution de services sur plusieurs emplacements à l'aide de l'anycast IPv4 et IPv6 via IGP ou BGP. [5]
- Les RFC 6707 (septembre 2012) et RFC 7336 (août 2014) définissent l'énoncé du problème et le cadre de l'interconnexion de réseaux de diffusion de contenu (CDNI). La RFC 7336 remplace la RFC 3466. [3][4]
- Les navigateurs modernes cloisonnent les caches HTTP par origine pour des raisons de vie privée, ce qui impose un téléchargement séparé des bibliothèques de CDN tiers sur chaque site web. [6]
- Les caches gérés, tels que les CDN, permettent la suppression explicite des réponses stockées via des tableaux de bord, des appels d'API ou des redémarrages. Cette fonctionnalité sort du cadre de la spécification HTTP Caching de base. [7]
- À la date du 2026-11-23, Amazon CloudFront met en cache les objets dans les emplacements périphériques pendant 24 heures par défaut, avec une durée d'expiration minimale de 0 seconde et sans maximum fixe. [8]

## Chronologie

- 2006-12: L'IETF publie la RFC 4786 (BCP 126), Operation of Anycast Services, qui documente les pratiques d'anycast à portée locale via IGP et à portée globale via BGP. [5]
- 2012-09: L'IETF publie la RFC 6707, Content Distribution Network Interconnection (CDNI) Problem Statement, qui délimite quatre interfaces CDNI. [3]
- 2014-08: L'IETF publie la RFC 7336, Framework for Content Distribution Network Interconnection (CDNI), qui remplace la RFC 3466. [4]
- 2022-06: L'IETF publie la RFC 9111 (STD 98), HTTP Caching, qui remplace la RFC 7234, ainsi que la RFC 9213, Targeted HTTP Cache Control, qui normalise l'en-tête de réponse CDN-Cache-Control. [1][2]

## Sources

1. RFC 9111: HTTP Caching. Internet Engineering Task Force (IETF). publié 2022-06. https://www.rfc-editor.org/rfc/rfc9111.txt (consulté 2026-11-23; tier 1: government or public registry)
2. RFC 9213: Targeted HTTP Cache Control. Internet Engineering Task Force (IETF). publié 2022-06. https://www.rfc-editor.org/rfc/rfc9213.txt (consulté 2026-11-23; tier 1: government or public registry)
3. RFC 6707: Content Distribution Network Interconnection (CDNI) Problem Statement. Internet Engineering Task Force (IETF). publié 2012-09. https://www.rfc-editor.org/rfc/rfc6707.txt (consulté 2026-11-23; tier 1: government or public registry)
4. RFC 7336: Framework for Content Distribution Network Interconnection (CDNI). Internet Engineering Task Force (IETF). publié 2014-08. https://www.rfc-editor.org/rfc/rfc7336.txt (consulté 2026-11-23; tier 1: government or public registry)
5. RFC 4786: Operation of Anycast Services. Internet Engineering Task Force (IETF). publié 2006-12. https://www.rfc-editor.org/rfc/rfc4786.txt (consulté 2026-11-23; tier 1: government or public registry)
6. CDN - Glossary | MDN. MDN Web Docs. publié 2025-07-11. https://developer.mozilla.org/en-US/docs/Glossary/CDN (consulté 2026-11-23; tier 3: official site)
7. HTTP caching - HTTP | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching (consulté 2026-11-23; tier 3: official site)
8. What is Amazon CloudFront? - Amazon CloudFront. Amazon Web Services. https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "Réseau de diffusion de contenu." Version 0a1f1ed4, 2026-11-25. https://mimirwiki.com/fr/wiki/content-delivery-network
