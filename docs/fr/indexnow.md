---
title: "IndexNow"
subtitle: "Protocole HTTP ouvert permettant aux sites web de signaler aux moteurs de recherche les ajouts, les mises à jour et les suppressions d’URL"
canonical_url: https://mimirwiki.com/fr/wiki/indexnow
language: fr
page_class: anchor
revision_sha256: 92769417fa793cd998c4d1a1055e3015d6a5494c485f52473f7c4e29b9441543
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/fr/wiki/indexnow.md
  txt: https://mimirwiki.com/fr/wiki/indexnow.txt
  json: https://mimirwiki.com/fr/wiki/indexnow.json
  jsonld: https://mimirwiki.com/fr/wiki/indexnow.jsonld
translations:
  en: https://mimirwiki.com/wiki/indexnow
  ko: https://mimirwiki.com/ko/wiki/indexnow
  ja: https://mimirwiki.com/ja/wiki/indexnow
  zh: https://mimirwiki.com/zh/wiki/indexnow
  es: https://mimirwiki.com/es/wiki/indexnow
  de: https://mimirwiki.com/de/wiki/indexnow
  pt: https://mimirwiki.com/pt/wiki/indexnow
  ru: https://mimirwiki.com/ru/wiki/indexnow
  it: https://mimirwiki.com/it/wiki/indexnow
  hi: https://mimirwiki.com/hi/wiki/indexnow
  ar: https://mimirwiki.com/ar/wiki/indexnow
---

# IndexNow

> IndexNow est un protocole HTTP ouvert lancé par Microsoft Bing et Yandex en octobre 2021 pour signaler aux moteurs de recherche les ajouts, les mises à jour et les suppressions d’URL. Les sites prouvent leur propriété en hébergeant un fichier texte contenant une clé. Au 23 novembre 2026, ils peuvent soumettre une URL par requête GET ou jusqu’à 10 000 par requête POST. Chaque point de terminaison participant transmet les URL reçues à tous les autres.

IndexNow est un protocole ouvert de notification par HTTP qui permet aux propriétaires de sites web d’informer les moteurs de recherche participants lorsqu’une URL d’un hôte est ajoutée, mise à jour ou supprimée. Microsoft Bing et Yandex ont annoncé le protocole le 18 octobre 2021. Sa spécification, publiée sur IndexNow.org, est mise à disposition sous licence Creative Commons Attribution - Partage dans les mêmes conditions 4.0 par les organismes qui parrainent le projet, Microsoft Corporation, Yandex N.V. et Seznam.cz, a.s. Un site prouve qu’il est propriétaire du domaine en y hébergeant un fichier texte encodé en UTF-8 qui contient une clé. Il envoie ensuite, à n’importe quel point de terminaison participant, une requête HTTP GET pour une seule URL ou une requête HTTP POST au format JSON pour un lot de 10 000 URL au maximum. Ce point de terminaison transmet les URL soumises à tous les autres moteurs de recherche participants. Au 23 novembre 2026, le registre officiel à l’adresse indexnow.org/searchengines.json répertorie sept points de terminaison participants : Bing, Yandex, Seznam, Naver, Yep, Internet Archive et Amazonbot.

**Aussi connu sous le nom de:** protocole IndexNow, API IndexNow, IndexNow.org

## Faits clés

- **Date de lancement:** 2021-10-18 [6]
- **Créateurs:** Microsoft Bing et Yandex [6]
- **Licence de la spécification:** Creative Commons Attribution - Partage dans les mêmes conditions 4.0 (CC BY-SA 4.0) (au 2026-11-23) [5]
- **Taille maximale d’un lot:** Jusqu’à 10 000 URL par requête HTTP POST (au 2026-11-23) [2]
- **Points de terminaison répertoriés:** 7 dans searchengines.json (Bing, Yandex, Seznam, Naver, Yep, Internet Archive, Amazonbot) (au 2026-11-23) [4]

## Informations de base

- **Type:** Protocole HTTP ouvert de notification des changements d’URL [1]
- **Date de lancement:** 2021-10-18 [6]
- **Créateurs:** Microsoft Bing et Yandex [6]
- **Organismes qui parrainent la spécification:** Microsoft Corporation, Yandex N.V., Seznam.cz, a.s. (au 2026-11-23) [5]
- **Licence:** Creative Commons Attribution - Partage dans les mêmes conditions 4.0 (CC BY-SA 4.0) (au 2026-11-23) [5]
- **Méthodes de soumission:** HTTP GET (1 URL) et HTTP POST au format JSON (jusqu’à 10 000 URL) (au 2026-11-23) [2]
- **Point de terminaison global:** https://api.indexnow.org/indexnow (au 2026-11-23) [3]
- **Méthode de vérification:** Fichier texte UTF-8 contenant une clé de 8 à 128 caractères, hébergé sur le site (au 2026-11-23) [2]
- **Norme d’encodage des URI:** RFC 3986 [2]
- **Moteurs de recherche répertoriés:** 7 entrées dans searchengines.json (Bing, Yandex, Seznam, Naver, Yep, Internet Archive, Amazonbot) (au 2026-11-23) [4]
- **Coût:** Gratuit (au 2026-11-23) [8]

## Présentation et origine d’IndexNow

IndexNow est un protocole HTTP gratuit et ouvert qui permet aux propriétaires de sites web de signaler aux moteurs de recherche et aux robots d’exploration participants les ajouts, les mises à jour et les suppressions d’URL sur leur site.[1][8] Sans notification envoyée par le site, les moteurs de recherche s’appuient sur une exploration périodique pour détecter les changements. Cette détection peut prendre des jours ou des semaines, car les robots ne revisitent pas fréquemment toutes les URL.[1][6] L’envoi d’une notification lors d’un changement de contenu permet aux moteurs de recherche d’explorer en priorité les URL concernées et de limiter l’exploration des pages inchangées, ce qui réduit la charge des serveurs.[1][6][8]

Microsoft Bing et Yandex ont annoncé IndexNow le 18 octobre 2021.[6] D’après les conditions d’utilisation d’IndexNow.org consultées le 23 novembre 2026, les organismes qui parrainent le site sont Microsoft Corporation, Yandex N.V. et Seznam.cz, a.s.[5] Ces organismes concèdent sous licence Creative Commons Attribution - Partage dans les mêmes conditions 4.0 (CC BY-SA 4.0) leurs droits d’auteur sur la spécification du protocole publiée sur IndexNow.org. Aucun autre droit de propriété intellectuelle n’est accordé, et les conditions d’utilisation sont régies par le droit de l’État de Californie.[1][5]

Le partage entre moteurs de recherche est une exigence fondamentale d’IndexNow. Les moteurs qui adoptent le protocole conviennent que toute URL soumise à un point de terminaison participant est automatiquement transmise à tous les autres moteurs de recherche participants.[2][3][6] Les propriétaires de sites web envoient donc chaque notification d’URL à un seul point de terminaison participant.[3]

## Méthodes de soumission et codes de statut HTTP d’IndexNow

IndexNow prend en charge deux méthodes HTTP pour signaler aux moteurs de recherche les URL ajoutées, mises à jour ou supprimées : une requête HTTP GET pour une seule URL et une requête HTTP POST au format JSON pour plusieurs URL.[2] Les deux types de requêtes peuvent être envoyés depuis n’importe quel client HTTP, navigateur, script ou utilitaire en ligne de commande tel que `curl` ou `wget`.[2][3]

Pour soumettre une URL par HTTP GET, un site envoie une requête à `https://<searchengine>/indexnow?url={url-changed}&key={your-key}`, avec le paramètre facultatif `keyLocation` lorsque le fichier de clé se trouve en dehors de la racine du site.[2][3] Les caractères réservés des URL soumises doivent être encodés conformément à la RFC 3986. Par exemple, `:` devient `%3A`, `/` devient `%2F`, `?` devient `%3F`, `=` devient `%3D` et `&` devient `%26`.[2][3]

Pour soumettre plusieurs URL dans une même requête, un site envoie une requête `HTTP POST` à `/indexnow` avec l’en-tête `Content-Type: application/json; charset=utf-8` et un corps JSON contenant `host`, `key`, `urlList` et, éventuellement, `keyLocation`.[2][3] Au 23 novembre 2026, chaque requête POST accepte jusqu’à 10 000 URL et peut combiner des URL `http` et `https` pour un même hôte.[2][3] Au-delà de 10 000 URL dans un même corps de requête, la requête peut échouer ou renvoyer un code HTTP 422.[3] Les sites peuvent aussi soumettre des URL redirigées (HTTP 301, HTTP 302 ou redirection par balise meta refresh) et des URL supprimées qui renvoient un code HTTP 404 ou HTTP 410, afin que les moteurs de recherche mettent à jour ou retirent les entrées obsolètes.[3]

Au 23 novembre 2026, IndexNow.org documente six codes de réponse HTTP pour les requêtes de soumission.[2][3][7]

| Code HTTP | Statut | Signification documentée |
| --- | --- | --- |
| 200 | OK | URL ou lot d’URL soumis avec succès. Seule la réception est confirmée |
| 202 | Accepté (Accepted) | URL reçue alors que la vérification de la propriété au moyen de la clé est en cours, ce qui est fréquent lors de la première requête |
| 400 | Requête incorrecte (Bad Request) | Format de requête invalide |
| 403 | Interdit (Forbidden) | Clé invalide, par exemple si le fichier de clé est introuvable ou si la clé n’y figure pas |
| 422 | Entité non traitable (Unprocessable Entity) | Les URL n’appartiennent pas à l’hôte, la clé ne respecte pas les règles du schéma ou le corps de la requête dépasse les limites |
| 429 | Trop de requêtes (Too Many Requests) | Fréquence des requêtes jugée excessive ou assimilée à du spam potentiel |

## Règles relatives à la clé d’API IndexNow et vérification de la propriété du domaine

IndexNow exige des propriétaires de sites web qui soumettent des URL manuellement qu’ils prouvent la propriété de l’hôte concerné en y hébergeant un fichier texte contenant une clé, encodé en UTF-8.[2][3] Au 23 novembre 2026, la clé doit comporter entre 8 et 128 caractères et contenir uniquement des lettres ASCII minuscules (`a-z`), des lettres ASCII majuscules (`A-Z`), des chiffres (`0-9`) et des traits d’union (`-`).[2][3] La documentation d’IndexNow qualifie ces caractères d’hexadécimaux tout en autorisant explicitement `a-z`, `A-Z`, `0-9` et `-`.[2] Les clés peuvent être créées à l’aide d’un générateur de GUID ou d’UUID, d’outils en ligne de commande ou de générateurs en ligne comme celui de Bing Webmaster Tools.[3][6][7]

IndexNow définit deux façons d’héberger le fichier de clé pour la vérification.[2]

- Option 1 (répertoire racine) : héberger à la racine de l’hôte un fichier UTF-8 nommé `{your-key}.txt`, par exemple `https://www.example.com/{your-key}.txt`, qui contient uniquement la chaîne de caractères de la clé.[2][3] La spécification présente cette option comme la configuration recommandée. Elle couvre toutes les URL de l’hôte.[2][3]
- Option 2 (sous-répertoire) : héberger un ou plusieurs fichiers texte UTF-8 contenant une clé dans des répertoires du même hôte accessibles au public sans authentification, puis indiquer l’URL du fichier de clé dans chaque soumission, au moyen du paramètre de requête `keyLocation` (GET) ou du champ JSON du même nom (POST).[2][3] Avec cette option, le répertoire qui contient le fichier de clé détermine quelles URL sont valides. Par exemple, un fichier de clé situé à l’adresse `http://example.com/catalog/key12457EDd.txt` couvre les URL qui commencent par `http://example.com/catalog/`. Les URL sous `http://example.com/help/` ou `http://example.com/image/` ne sont pas valides pour cette clé.[2]

Lorsqu’un site soumet des URL, les moteurs de recherche participants consultent le fichier de clé pour vérifier la propriété de l’hôte et continuent de reconnaître la clé jusqu’à ce que le propriétaire la modifie.[2] Pour renouveler une clé d’API sans interruption de service, le propriétaire du site remplace le fichier de clé existant par un nouveau fichier `{key}.txt` et commence à soumettre des URL avec la nouvelle clé, ce qui déclenche automatiquement une nouvelle vérification.[3] Les sites qui utilisent un système de gestion de contenu, un hébergeur ou un CDN qui gère nativement les soumissions IndexNow n’ont pas besoin de créer manuellement un fichier de clé.[3]

## Moteurs de recherche participants et points de terminaison IndexNow

IndexNow publie à l’adresse `https://www.indexnow.org/searchengines.json` un registre JSON des moteurs de recherche et des robots d’exploration participants, lisible par machine.[4] Au 23 novembre 2026, `searchengines.json` répertorie sept participants, chacun associé à un point de terminaison `meta.json`.[4] À la même date, la page d’accueil d’IndexNow.org cite cinq moteurs de recherche qui prennent en charge le protocole (Microsoft Bing, Naver, Seznam.cz, Yandex et Yep), tandis que la FAQ d’IndexNow répertorie les points de terminaison de soumission de six services nommés, ainsi que le point de terminaison global `https://api.indexnow.org/indexnow`.[1][3]

| Clé du registre (`searchengines.json`) | URL des métadonnées (`searchengines.json`) | Point de terminaison de soumission (`indexnow.org/faq`) |
| --- | --- | --- |
| `bing` | `https://www.bing.com/indexnow/meta.json` | `https://www.bing.com/indexnow` |
| `yandex` | `https://www.yandex.com/indexnow/meta.json` | `https://yandex.com/indexnow` |
| `seznam` | `https://search.seznam.cz/indexnow/meta.json` | `https://search.seznam.cz/indexnow` |
| `naver` | `https://searchadvisor.naver.com/indexnow/meta.json` | `https://searchadvisor.naver.com/indexnow` |
| `yep` | `https://indexnow.yep.com/indexnow/meta.json` | `https://indexnow.yep.com/indexnow` |
| `internetarchive` | `https://web-static.archive.org/indexnow/meta.json` | Absent de la liste des points de terminaison de la FAQ |
| `amazonbot` | `https://indexnow.amazonbot.amazon/indexnow/meta.json` | `https://indexnow.amazonbot.amazon/indexnow` |

Le 19 mai 2025, Fabrice Canel et Krishna Madhavan, responsables principaux de produit chez Microsoft AI Bing, ont annoncé sur le blog Bing Webmaster qu’Amazon prévoyait de commencer à adopter IndexNow à la mi-juin 2025 afin de détecter les changements de contenu sur le web et de réduire l’exploration inutile.[9] Au 23 novembre 2026, le point de terminaison `amazonbot` d’Amazon figure à la fois dans `searchengines.json` et dans la FAQ d’IndexNow.[3][4]

Selon les exigences publiées sur IndexNow.org, tout moteur de recherche participant doit transmettre automatiquement les URL soumises à tous les autres moteurs de recherche participants, avoir une présence notable sur au moins un marché ou être étroitement lié au marché de la recherche en ligne, et contribuer de manière significative aux soumissions d’URL.[2]

## Intégration d’IndexNow aux CMS, aux extensions et à Cloudflare Crawler Hints

IndexNow est intégré à des systèmes de gestion de contenu (CMS), à des extensions tierces de référencement naturel (SEO) et à des [réseaux de diffusion de contenu](https://mimirwiki.com/fr/wiki/content-delivery-network) (CDN), ce qui permet aux sites web de signaler automatiquement les changements d’URL.[3][7]

Le 30 novembre 2021, [Cloudflare](https://mimirwiki.com/fr/wiki/cloudflare) s’est associé à Microsoft Bing et à Yandex pour intégrer IndexNow à Cloudflare Crawler Hints et a mis Crawler Hints gratuitement à la disposition de tous ses clients.[10] Les clients de Cloudflare activent l’intégration à l’aide d’un seul réglage dans la section Configuration de l’onglet Cache du tableau de bord Cloudflare. Cloudflare envoie ensuite automatiquement des notifications IndexNow lorsque le contenu du site change.[10] Dans son annonce du 30 novembre 2021, Cloudflare a indiqué qu’environ 45 % du trafic Internet provenait de robots web, notamment de robots d’exploration. L’entreprise a également indiqué qu’une étude menée sur un an sur le trafic des principaux robots d’exploration des moteurs de recherche avait constaté que 53 % de leurs visites portaient sur des pages inchangées depuis la visite précédente.[10] À cette date, plus de 60 000 sites web distincts utilisant Cloudflare avaient activé Crawler Hints et envoyé à Bing environ un milliard de signaux de changement.[10] Au 23 novembre 2026, IndexNow.org et Bing Webmaster Tools répertorient Cloudflare Crawler Hints comme une intégration native pour les CDN. L’annonce de lancement d’octobre 2021 indiquait également qu’Akamai prévoyait d’intégrer IndexNow.[3][6][7]

Au 23 novembre 2026, IndexNow.org et Bing Webmaster Tools répertorient 16 plateformes de gestion de contenu qui prennent en charge IndexNow de façon native ou par l’intermédiaire de modules et d’extensions : WordPress, Shopify, Wix, GoDaddy, Duda, XenForo, Milestone, Joomla!, Drupal, Bitrix24, PrestaShop, MODX, Shopware, OpenCart, Typo3 et Umbraco.[3][7] Bing Webmaster Tools cite notamment les extensions tierces suivantes : l’extension IndexNow, Yoast, RankMath, AIOSEO et SEOPress pour WordPress, InstaIndex pour Shopify, Aimy Sitemap PRO et JSitemap pour Joomla!, ainsi que ReIndex et TurboIndex pour Bitrix24.[7]

Lors du lancement en octobre 2021, Microsoft Bing a publié du code open source pour aider WordPress et d’autres plateformes de gestion de contenu à adopter IndexNow. Microsoft Bing a aussi signalé des projets d’intégration chez Wix, Duda, Botify, Oncrawl, Onely et Yext, et indiqué que de grands sites utilisant l’API de soumission d’URL de Bing Webmaster, dont eBay, LinkedIn, MSN, GitHub et Bizapedia, prévoyaient de passer à IndexNow.[6] Le 19 mai 2025, Microsoft Bing a indiqué que Shopify et Milestone Inc., fournisseur de solutions de marketing numérique et de gestion de contenu, avaient intégré IndexNow.[9] Les propriétaires de sites web peuvent vérifier la réception des URL soumises dans le portail Bing Webmaster Tools.[7]

## Limites d’IndexNow, services non participants et articulation avec les plans de site

IndexNow repose sur l’envoi volontaire de notifications d’URL. Sa portée pratique dépend de la participation des moteurs de recherche, des quotas d’exploration, des limites de soumission et des conditions fixées par les organismes qui parrainent le protocole.[2][3][4][5][7]

La participation à IndexNow est limitée aux services inscrits au registre du protocole. Au 23 novembre 2026, `indexnow.org/searchengines.json` répertorie sept points de terminaison participants : Bing, Yandex, Seznam, Naver, Yep, Internet Archive et Amazonbot.[4] Le partage automatique d’URL s’effectuant uniquement entre moteurs de recherche participants, les moteurs absents du registre ne reçoivent pas de notifications par l’intermédiaire du protocole IndexNow.[2][4] Aux termes des conditions d’utilisation d’IndexNow.org, chaque organisme qui parraine le protocole se réserve le droit de modifier la spécification sans préavis et d’utiliser IndexNow ou de cesser de l’utiliser à tout moment sur tout produit ou service. Aucun de ces organismes n’est tenu de consulter ni d’indexer les URL soumises.[5]

Une réponse HTTP `200` d’un point de terminaison IndexNow confirme uniquement la réception de l’URL ou de la liste d’URL soumise.[2] La FAQ d’IndexNow et Bing Webmaster Tools précisent que la soumission d’une URL ne garantit ni son exploration ni son indexation.[3][7] Les moteurs de recherche évaluent chaque URL soumise selon leurs propres quotas d’exploration, leurs règles de planification et leurs signaux de qualité. Chaque exploration déclenchée par IndexNow est décomptée du quota d’exploration du site web.[3][7]

IndexNow impose également des limites de taille des lots et de fréquence des soumissions. Au 23 novembre 2026, une requête POST est limitée à 10 000 URL, et des soumissions excessives ou répétitives peuvent entraîner une limitation de débit signalée par le code HTTP `429`.[2][3] La FAQ d’IndexNow recommande de ne soumettre que les changements de contenu significatifs, d’attendre au moins 5 minutes avant de soumettre à nouveau la même URL et de signaler progressivement les contenus créés par les utilisateurs, comme les avis, les commentaires ou les messages de forum. Pour les avis, elle donne l’exemple suivant : signaler chacun des 20 premiers avis, puis un avis sur cinq jusqu’au 100e et un sur dix jusqu’au 1 000e.[3]

IndexNow est conçu pour compléter les [plans de site XML](https://mimirwiki.com/fr/wiki/sitemaps) et concerne les URL ajoutées, mises à jour ou supprimées après l’activation du protocole sur le site.[3][7] Selon la FAQ d’IndexNow, les sites doivent éviter de soumettre rétroactivement des modifications anciennes ou de soumettre l’intégralité d’un site en une seule fois, sauf lors d’opérations majeures telles qu’une migration ou une refonte. Ils doivent continuer à tenir à jour leurs plans de site XML avec des horodatages `lastmod` exacts, afin de fournir un inventaire complet des URL et de faciliter la découverte des pages rarement mises à jour.[3]

## Questions fréquentes

### Qu’est-ce qu’IndexNow ?

IndexNow est un protocole HTTP gratuit et ouvert lancé par Microsoft Bing et Yandex le 18 octobre 2021. Il permet aux propriétaires de sites web de signaler aux moteurs de recherche participants les ajouts, les mises à jour et les suppressions d’URL. La soumission d’une URL à un point de terminaison participant transmet automatiquement la notification à tous les autres moteurs de recherche participants. [1][2][6][8]

### Quels moteurs de recherche participent à IndexNow ?

Au 23 novembre 2026, le registre officiel à l’adresse indexnow.org/searchengines.json répertorie sept points de terminaison participants : Bing, Yandex, Seznam, Naver, Yep, Internet Archive et Amazonbot. Les moteurs de recherche absents de ce registre ne reçoivent pas de notifications d’URL par IndexNow. [2][4]

### Combien d’URL peut-on soumettre dans une même requête IndexNow ?

Au 23 novembre 2026, IndexNow permet de soumettre une URL par requête HTTP GET ou jusqu’à 10 000 URL dans une seule requête HTTP POST au format JSON encodé en UTF-8. Soumettre plus de 10 000 URL dans le corps d’une seule requête POST peut faire échouer la requête ou entraîner une réponse HTTP 422 (Unprocessable Entity). [2][3]

### Comment IndexNow vérifie-t-il la propriété d’un site web ?

Pour une configuration manuelle, le propriétaire du site crée une clé d’API de 8 à 128 caractères (a-z, A-Z, 0-9 et traits d’union) et l’héberge dans un fichier texte UTF-8 nommé {your-key}.txt à la racine du site. Il peut aussi héberger le fichier de clé dans un sous-répertoire accessible au public, à condition d’indiquer son URL dans le paramètre keyLocation. Dans ce cas, seules les URL situées sous ce répertoire peuvent être valablement soumises. [2][3]

### Une réponse HTTP 200 d’IndexNow garantit-elle l’exploration ou l’indexation ?

Non. Une réponse HTTP 200 confirme uniquement que le moteur de recherche a reçu l’URL ou le lot soumis. Les moteurs appliquent leurs propres quotas d’exploration, règles de planification et signaux de qualité. Chaque exploration qui en résulte est décomptée du quota d’exploration du site. [2][3][7]

### IndexNow remplace-t-il les plans de site XML ?

Non. La documentation d’IndexNow recommande d’utiliser le protocole en complément des plans de site XML. IndexNow signale aux moteurs de recherche les ajouts, les mises à jour et les suppressions d’URL récents. Les plans de site XML comportant des valeurs lastmod fournissent un inventaire complet du site et facilitent la découverte des pages anciennes ou rarement mises à jour. [3]

## Phrases citables

- Microsoft Bing et Yandex ont annoncé le protocole IndexNow le 18 octobre 2021. [6]
- La spécification du protocole IndexNow publiée sur IndexNow.org est mise à disposition sous licence Creative Commons Attribution - Partage dans les mêmes conditions 4.0 par les organismes qui la parrainent, Microsoft Corporation, Yandex N.V. et Seznam.cz, a.s. [5]
- Au 23 novembre 2026, IndexNow accepte jusqu’à 10 000 URL dans une seule requête HTTP POST au format JSON. [2][3]
- Au 23 novembre 2026, une clé d’API IndexNow doit comporter de 8 à 128 caractères et être composée de lettres minuscules, de lettres majuscules, de chiffres et de traits d’union. [2][3]
- Au 23 novembre 2026, indexnow.org/searchengines.json répertorie sept points de terminaison participants : Bing, Yandex, Seznam, Naver, Yep, Internet Archive et Amazonbot. [4]
- Le 30 novembre 2021, Cloudflare a annoncé la prise en charge d’IndexNow dans Crawler Hints et a mis Crawler Hints gratuitement à la disposition de ses clients. [10]
- Une réponse HTTP 200 d’un point de terminaison IndexNow confirme uniquement la réception des URL soumises et ne garantit ni leur exploration ni leur indexation. [2][3][7]

## Chronologie

- 2021-10-18: Microsoft Bing et Yandex annoncent IndexNow, le protocole de notification des changements d’URL. [6]
- 2021-11-30: Cloudflare intègre IndexNow à Crawler Hints et met Crawler Hints gratuitement à la disposition de tous ses clients. [10]
- 2025-05-19: Microsoft Bing indique que Shopify et Milestone Inc. prennent en charge IndexNow et annonce qu’Amazon prévoit de commencer à adopter le protocole à la mi-juin 2025. [9]

## Sources

1. Home | IndexNow.org. IndexNow. https://www.indexnow.org/ (consulté 2026-11-23; tier 3: official site)
2. Documentation | IndexNow.org. IndexNow. https://www.indexnow.org/documentation (consulté 2026-11-23; tier 3: official site)
3. FAQ | IndexNow.org. IndexNow. https://www.indexnow.org/faq (consulté 2026-11-23; tier 3: official site)
4. IndexNow Participating Search Engines JSON. IndexNow. https://www.indexnow.org/searchengines.json (consulté 2026-11-23; tier 3: official site)
5. Terms | IndexNow.org. IndexNow. https://www.indexnow.org/terms (consulté 2026-11-23; tier 3: official site)
6. IndexNow – Instantly Index your web content in Search Engines |.... Microsoft Bing Webmaster Blog. publié 2021-10-18. https://blogs.bing.com/webmaster/2021/10/IndexNow-Instantly-Index-your-web-content-in-Search-Engines/ (consulté 2026-11-23; tier 3: official site)
7. How to add IndexNow to your website | Bing Webmaster Tools. Microsoft Bing. https://www.bing.com/indexnow/getstarted (consulté 2026-11-23; tier 3: official site)
8. Why IndexNow | Bing Webmaster Tools. Microsoft Bing. https://www.bing.com/indexnow (consulté 2026-11-23; tier 3: official site)
9. IndexNow Drives Smarter and Faster Content Discovery | Bing.... Microsoft Bing Webmaster Blog. publié 2025-05-19. https://blogs.bing.com/webmaster/2025/5/IndexNow-Drives-Smarter-and-Faster-Content-Discovery/ (consulté 2026-11-23; tier 3: official site)
10. Cloudflare Supports IndexNow via one-click Integration | Bing.... Microsoft Bing Webmaster Blog. publié 2021-11-30. https://blogs.bing.com/webmaster/2021/11/Cloudflare-Supports-IndexNow-via-one-click-Integration/ (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "IndexNow." Version 92769417, 2026-11-23. https://mimirwiki.com/fr/wiki/indexnow
