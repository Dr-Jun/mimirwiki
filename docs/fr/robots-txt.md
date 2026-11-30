---
title: "robots.txt"
subtitle: "Fichier texte brut relevant du protocole d’exclusion des robots (RFC 9309), qui indique aux robots d’exploration du Web les URI auxquelles ils peuvent accéder"
canonical_url: https://mimirwiki.com/fr/wiki/robots-txt
language: fr
page_class: anchor
revision_sha256: a9eb12dd56050627274b71c248736bbb9665789921c15f6adff7af8e2a10ec49
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/fr/wiki/robots-txt.md
  txt: https://mimirwiki.com/fr/wiki/robots-txt.txt
  json: https://mimirwiki.com/fr/wiki/robots-txt.json
  jsonld: https://mimirwiki.com/fr/wiki/robots-txt.jsonld
translations:
  en: https://mimirwiki.com/wiki/robots-txt
  ko: https://mimirwiki.com/ko/wiki/robots-txt
  ja: https://mimirwiki.com/ja/wiki/robots-txt
  zh: https://mimirwiki.com/zh/wiki/robots-txt
  es: https://mimirwiki.com/es/wiki/robots-txt
  de: https://mimirwiki.com/de/wiki/robots-txt
  pt: https://mimirwiki.com/pt/wiki/robots-txt
  ru: https://mimirwiki.com/ru/wiki/robots-txt
  it: https://mimirwiki.com/it/wiki/robots-txt
  hi: https://mimirwiki.com/hi/wiki/robots-txt
  ar: https://mimirwiki.com/ar/wiki/robots-txt
---

# robots.txt

> robots.txt est un fichier texte brut placé à la racine d’un site Web (/robots.txt). Il indique aux robots d’exploration les URI auxquelles ils peuvent ou non accéder selon le protocole d’exclusion des robots (RFC 9309). Martijn Koster a défini cette convention en 1994 et l’IETF l’a normalisée en septembre 2022. Ses règles sont indicatives et ne confèrent aucune autorisation d’accès.

robots.txt est un fichier texte brut encodé en UTF-8, disponible à la racine d’un service Web ou FTP, au chemin /robots.txt. Dans le cadre du protocole d’exclusion des robots (REP), il précise à quelles URI les clients automatisés, appelés robots d’exploration, peuvent ou non accéder. Martijn Koster a décrit cette convention pour la première fois en juin 1994, à la suite d’un consensus sur une liste de diffusion. En septembre 2022, l’Internet Engineering Task Force (IETF) l’a publiée sous la forme de la RFC 9309 dans le processus de normalisation de l’IETF. Le fichier contient des groupes identifiés par des directives User-agent, auxquelles sont associées des règles de chemin Allow et Disallow, ainsi que des entrées facultatives telles que Sitemap. La RFC 9309 définit les règles de robots.txt comme des consignes que les robots sont invités à respecter. Le protocole ne confère aucune autorisation d’accès et ne prévoit aucun mécanisme technique pour faire appliquer ces règles.

**Aussi connu sous le nom de:** /robots.txt, Protocole d’exclusion des robots (Robots Exclusion Protocol), REP, RFC 9309, Norme d’exclusion des robots (Robots Exclusion Standard)

## Faits clés

- **Norme:** RFC 9309 (processus de normalisation de l’IETF, septembre 2022) [1]
- **Auteur et date d’origine:** Martijn Koster (consensus sur une liste de diffusion le 30 juin 1994) [4]
- **Emplacement canonique:** /robots.txt à la racine du service (UTF-8, text/plain) [1]
- **Directives principales:** User-agent, Allow, Disallow (et Sitemap, facultative) [1]
- **Taille maximale du fichier pour Google:** 500 Kio. Le contenu au-delà de cette limite est ignoré. (au 2026-11-23) [6]

## Informations de base

- **Nom du protocole:** Protocole d’exclusion des robots (Robots Exclusion Protocol, REP) [1]
- **Spécification de l’IETF:** RFC 9309 (proposition de norme, septembre 2022) [3]
- **Auteurs de la RFC 9309:** Martijn Koster, Gary Illyes, Henner Zeller, Lizzi Sassman [3]
- **Date du consensus initial:** 30 juin 1994 [4]
- **Chemin du fichier:** /robots.txt (entièrement en minuscules, à la racine) [1]
- **Encodage et type de média:** UTF-8, text/plain [1]
- **Directives normalisées:** User-agent, Allow, Disallow [1]
- **Caractères spéciaux:** # (commentaire), * (caractère générique), $ (fin du motif de correspondance) [1]
- **Taille maximale du fichier pour Google:** 500 Kio (au 2026-11-23) [6]
- **Durée de mise en cache par défaut chez Google:** Jusqu’à 24 heures (au 2026-11-23) [6]
- **Analyseur de référence en C++:** github.com/google/robotstxt (licence Apache-2.0) [8]
- **Groupe de travail associé de l’IETF:** AI Preferences (aipref), actif sous la charte charter-ietf-aipref-01 (au 2026-11-23) [2]

## Définition et origine de robots.txt

robots.txt est un fichier texte brut servi à la racine d’un site Web ou d’un hôte FTP. Dans le cadre du protocole d’exclusion des robots (REP), il indique les URI auxquelles les robots d’exploration peuvent accéder.[1][5] Les responsables du service publient ce fichier pour que les clients automatisés, comme les robots des moteurs de recherche qui suivent les liens à des fins d’indexation, puissent déterminer les chemins à éviter avant de demander des ressources au site.[1][7]

Martijn Koster a décrit le protocole pour la première fois dans « A Standard for Robot Exclusion ». Il y a consigné le consensus atteint le 30 juin 1994 sur la liste de diffusion `robots` (`robots-request@nexor.co.uk`), puis débattu sur la liste de diffusion technique du World Wide Web (`www-talk@info.cern.ch`).[1][4] Ce document faisait suite à des incidents survenus en 1993 et 1994. Des robots du Web, également appelés *wanderers* ou *spiders*, envoyaient des requêtes à un rythme qui surchargeait les serveurs, récupéraient plusieurs fois les mêmes fichiers ou parcouraient des arborescences virtuelles profondes, des contenus temporaires ou dupliqués et des scripts CGI dont l’exécution pouvait avoir des effets tels que l’enregistrement d’un vote.[4] Le choix d’un fichier unique à l’adresse `/robots.txt` permettait à tout serveur Web existant de le servir sans configuration supplémentaire et aux robots de récupérer les règles en une seule requête. Le nom du fichier respectait les conventions des systèmes d’exploitation et présentait peu de risques de conflit de noms.[4]

Pendant 25 ans, le REP est resté une norme de fait sans reconnaissance officielle par un organisme de normalisation. Il était décrit dans la spécification de 1994 et dans un Internet-Draft de 1997 intitulé « A Method for Web Robots Control ».[4][5][8] Le format de 1994 ne comportait que les champs `User-agent` et `Disallow`, sans champ `Allow` ni prise en charge des caractères génériques.[4][5] En septembre 2022, l’Internet Engineering Task Force (IETF) a publié la RFC 9309 (« Robots Exclusion Protocol ») comme proposition de norme (*Proposed Standard*) dans son processus de normalisation (*Standards Track*). Martijn Koster, Gary Illyes, Henner Zeller et Lizzi Sassman en sont les auteurs. Le texte s’appuyait sur le projet individuel `draft-koster-rep`, sous la responsabilité de Murray Kucherawy, directeur du domaine concerné.[1][3] La RFC 9309 a défini une grammaire formelle pour le protocole, normalisé `Allow` et les caractères génériques, et précisé les règles de gestion des erreurs et de mise en cache.[1]

## Emplacement, format et portée du fichier robots.txt

Le fichier robots.txt doit se trouver à la racine du service, au chemin `/robots.txt`, entièrement en minuscules. Son URI suit la forme `scheme:[//authority]/robots.txt`, comme dans `https://www.example.com/robots.txt` ou `ftp://ftp.example.com/robots.txt`.[1][5] La RFC 9309 exige un encodage UTF-8 (RFC 3629), le type de média Internet `text/plain` (RFC 2046) et des fins de ligne CR, LF ou CRLF.[1][6] Dans l’implémentation de Google Search, les protocoles pris en charge sont HTTP et HTTPS, avec une requête HTTP GET non conditionnelle, et FTP, avec une commande `RETR` en mode anonyme.[6]

Les règles d’un fichier robots.txt s’appliquent uniquement à l’hôte, au protocole et au numéro de port exacts utilisés pour le récupérer.[6] Google précise les limites suivantes.[6]

- **Sous-domaines et sous-répertoires.** Un fichier à l’adresse `https://example.com/robots.txt` ne couvre pas `https://other.example.com/`. Un fichier placé dans un sous-répertoire, comme `/folder/robots.txt`, n’est pas valide.
- **Protocoles et ports.** Les règles de `https://example.com/` ne s’appliquent ni à `http://example.com/` ni à `ftp://example.com/`. Les ports standard (80 pour HTTP, 443 pour HTTPS et 21 pour FTP) sont traités comme le port implicite du nom d’hôte. Un port non standard, comme `:8181`, exige son propre fichier.
- **Noms de domaine internationalisés et adresses IP.** Les noms de domaine internationalisés (IDN) sont équivalents à leur forme Punycode (RFC 3492). Lorsque le nom d’hôte est une adresse IP, le fichier ne s’applique qu’à l’exploration effectuée à cette adresse.

Au 23 novembre 2026, Google limite la taille du fichier robots.txt à 500 kibioctets (Kio) et ignore tout contenu au-delà de cette limite.[6] Son analyseur ignore également les lignes non valides et un éventuel indicateur d’ordre des octets Unicode (BOM) en début de fichier, puis applique les règles valides présentes dans la réponse.[6]

## Directives, syntaxe et règles de correspondance de robots.txt

La syntaxe de robots.txt définie dans la RFC 9309 utilise la forme de Backus-Naur augmentée (ABNF, RFC 5234). Les lignes, constituées de paires clé-valeur, sont organisées en groupes d’une ou de plusieurs lignes `User-agent` suivies de règles `Allow` et `Disallow`.[1] Les noms de champs sont insensibles à la casse, les commentaires commencent par `#` et les robots devraient ignorer les règles `Allow` et `Disallow` qui précèdent la première ligne `User-agent`.[1][4][6]

| Directive ou symbole | Rôle dans la RFC 9309 et les implémentations des robots d’exploration |
| --- | --- |
| `User-agent` | Désigne le robot visé par un identifiant de produit (lettres ASCII, `_`, `-`) ou utilise `*` pour les règles par défaut. La comparaison est insensible à la casse.[1] |
| `Disallow` | Indique un préfixe de chemin d’URI commençant par `/` auquel le robot visé ne devrait pas accéder. Une valeur vide n’impose aucune restriction.[1][6] |
| `Allow` | Indique un préfixe de chemin d’URI commençant par `/` auquel le robot visé peut accéder. Cette directive permet d’autoriser des sous-chemins dans des répertoires visés par une interdiction.[1][6] |
| `Sitemap` | Entrée facultative autorisée par la RFC 9309 qui ne met pas fin à un groupe. Google la prend en charge avec l’URL complète d’un plan de site.[1][6] |

Chaque robot choisit un identifiant de produit qui devrait figurer comme sous-chaîne dans son en-tête HTTP `User-Agent` (RFC 9110). Il combine les règles de tous les groupes correspondant à cet identifiant.[1] Si aucun groupe spécifique ne correspond, le robot suit les règles du groupe `User-agent: *`, lorsqu’il est présent. En l’absence de l’un et de l’autre, ou si le fichier est vide, aucune règle ne s’applique.[1][4] La comparaison commence au premier octet du chemin et devrait être sensible à la casse.[1] Avant la comparaison, les octets hors ASCII et les caractères réservés de la RFC 3986 doivent être encodés avec le signe pour cent. Les caractères ASCII non réservés encodés de cette manière doivent être décodés.[1] La RFC 9309 exige la prise en charge de trois caractères spéciaux. `#` introduit un commentaire, `*` correspond à zéro ou plusieurs caractères quelconques et `$` marque la fin du motif de correspondance. Les caractères `*` et `$` pris au sens littéral sont comparés sous les formes `%2A` et `%24`.[1]

Lorsque plusieurs règles correspondent à une URI, les robots doivent appliquer la plus spécifique, celle dont le motif compte le plus d’octets.[1] Si une règle `Allow` et une règle `Disallow` présentent le même degré de spécificité, la règle `Allow` devrait être retenue. L’URI `/robots.txt` elle-même est implicitement autorisée.[1] La RFC 9309 permet aux robots d’interpréter d’autres entrées, comme celles des plans de site, tant qu’elles ne perturbent pas l’analyse des groupes.[1] Google prend en charge `user-agent`, `allow`, `disallow` et `sitemap`. Il ne prend pas en charge `crawl-delay`.[6] Selon le protocole Sitemaps, un plan de site XML est un document `<urlset>` encodé en UTF-8 qui contient des éléments `<url>` et `<loc>`. Chaque fichier est limité à 50 000 URL et à 50 Mo (52 428 800 octets) sans compression. Plusieurs plans de site peuvent être répertoriés dans un fichier `<sitemapindex>`.[10]

Pour réduire les divergences entre implémentations, Google a publié sous licence Apache-2.0, dans `github.com/google/robotstxt`, le code source de sa bibliothèque C++ de production pour l’analyse des fichiers robots.txt et la comparaison des chemins.[8] Le dépôt contient un programme de test en ligne de commande (`robots_main`) qui évalue un identifiant d’agent utilisateur et une URI conforme à la RFC 3986 à partir d’un fichier robots.txt local. Le code de sortie vaut 0 si l’accès est autorisé et 1 s’il est interdit.[8]

## Traitement des codes d’état HTTP et mise en cache de robots.txt

Les robots déterminent comment appliquer les règles de robots.txt en fonction du code d’état HTTP ou du résultat réseau obtenu lors de la récupération de `/robots.txt`.[1][6] La RFC 9309 définit des catégories de base pour les accès réussis, les redirections, les réponses signalant un fichier indisponible et les erreurs le rendant inaccessible. Les moteurs de recherche publient également leurs propres délais d’attente et politiques de mise en cache.[1][6]

| Classe de réponse | Spécification de la RFC 9309 | Traitement par les robots de Google (au 23 novembre 2026) |
| --- | --- | --- |
| `2xx` (succès) | Analyser et suivre les règles valides du fichier.[1] | Traiter le fichier robots.txt tel qu’il est fourni.[6] |
| `3xx` (redirection) | Suivre au moins cinq redirections consécutives (par exemple 301 ou 302), même entre différentes autorités d’URI. Appliquer les règles récupérées à l’autorité initiale. Au-delà de cinq redirections, les robots peuvent considérer le fichier comme indisponible.[1] | Suivre au moins cinq redirections, puis s’arrêter et traiter la réponse comme une erreur 404. Les redirections logiques par cadres, JavaScript ou balise meta refresh ne sont pas suivies.[6] |
| `4xx` (indisponible) | Un code HTTP de 400 à 499 indique que le fichier est indisponible. Les robots peuvent accéder à toutes les ressources du serveur.[1] | Toutes les erreurs 4xx sauf 429 sont traitées comme une absence de fichier robots.txt, sans restriction d’exploration. Les codes 4xx autres que 429, dont 401 et 403, ne réduisent pas la fréquence d’exploration.[6] |
| `5xx` et erreurs réseau (inaccessible) | Un code HTTP de 500 à 599 ou une erreur réseau laisse le fichier indéfini. Les robots doivent alors considérer que tout accès est interdit.[1] | Suspendre l’exploration pendant 12 heures tout en réessayant de récupérer le fichier. Pendant les 30 jours suivants, utiliser la dernière copie valide en cache, ou considérer qu’il n’y a aucune restriction si aucune copie n’est disponible. Au bout de 30 jours, reprendre l’exploration sans restriction si le site est généralement accessible, ou l’arrêter si le site présente des problèmes généraux de disponibilité.[6] |

Google traite les erreurs DNS, les expirations de délai, les réponses non valides, les connexions réinitialisées ou interrompues et les erreurs de transfert HTTP par blocs comme les erreurs de serveur 5xx.[6] En cas de réponse HTTP 503, Google tente de récupérer robots.txt plus fréquemment.[6]

Au 23 novembre 2026, Google conserve généralement le contenu d’un fichier robots.txt en cache pendant une durée maximale de 24 heures. Il peut conserver cette copie plus longtemps si les tentatives d’actualisation échouent en raison d’expirations de délai ou d’erreurs 5xx, et partager les règles mises en cache entre plusieurs de ses robots.[6] Google peut également allonger ou raccourcir la durée de mise en cache selon la valeur de `max-age` dans l’en-tête de réponse HTTP `Cache-Control`.[6]

## Portée indicative de robots.txt, sécurité et indexation

La RFC 9309 précise que les règles de robots.txt ne constituent pas une autorisation d’accès. Leur respect dépend de la volonté de chaque robot de suivre le protocole.[1][7] La spécification de 1994 indiquait qu’aucune partie ne faisait appliquer ces règles et que rien ne garantissait leur respect par tous les robots existants ou futurs.[4] Les clients automatisés malveillants, dont les outils de recherche de vulnérabilités et les collecteurs d’adresses électroniques utilisés pour le spam, ignorent couramment robots.txt.[5]

Comme `/robots.txt` est publiquement accessible à tout client, les chemins qui y figurent révèlent quels répertoires du serveur l’administrateur souhaite soustraire à l’exploration.[5] Robotstxt.org et Google précisent que robots.txt ne permet pas de dissimuler des informations confidentielles et que la protection de fichiers privés exige des contrôles d’accès, comme un mot de passe.[5][7] Google précise également que le REP ne s’applique ni aux outils de récupération déclenchés par les utilisateurs, comme les abonnements à des flux, ni aux robots employés pour protéger les utilisateurs, par exemple pour analyser des logiciels malveillants.[6]

Pour les moteurs de recherche, robots.txt permet de gérer le trafic d’exploration et la consommation de bande passante. L’indexation dépend du type de fichier et de directives distinctes.[7][9] Bloquer une page HTML, un PDF ou un autre document textuel dans robots.txt empêche Google de l’explorer. Google peut toutefois indexer l’URL sans la consulter si des pages externes y renvoient avec un texte de lien descriptif. Le résultat de recherche s’affiche alors sans description.[7] Pour empêcher qu’une page accessible à l’exploration apparaisse dans les résultats de recherche, il faut utiliser une directive propre à la page, par exemple `noindex` dans l’élément HTML `<meta name="robots">` ou dans l’en-tête de réponse HTTP `X-Robots-Tag`, ou bien restreindre l’accès par authentification.[7][9] Pour les fichiers multimédias, comme les images, les vidéos et les fichiers audio, Google indique que robots.txt peut empêcher leur apparition dans les résultats de Google Search. Le blocage de feuilles de style ou de scripts essentiels peut aussi empêcher Google d’afficher et d’analyser correctement les pages qui en dépendent.[7]

## robots.txt, groupe AIPREF de l’IETF et signalement des préférences aux robots d’IA

Au-delà de l’exploration par les moteurs de recherche, des travaux de normalisation font référence à robots.txt pour exprimer des préférences concernant l’utilisation de contenus dans le développement, le déploiement et l’usage des modèles d’intelligence artificielle (IA).[2] Au 23 novembre 2026, le groupe de travail AI Preferences (`aipref`) de l’IETF est actif dans le domaine Web and Internet Transport (`wit`) sous la charte approuvée `charter-ietf-aipref-01`. Il est coprésidé par Mark Nottingham et Suresh Krishnan, et Mike Bishop dirige le domaine.[2]

La charte d’`aipref` prévoit trois livrables. Le premier est un document de vocabulaire destiné au processus de normalisation (`draft-ietf-aipref-vocab`), qui décrit les préférences relatives aux contenus et à l’IA indépendamment du mode de transmission. Le deuxième est un ensemble de spécifications, également destinées à la normalisation (`draft-ietf-aipref-attach`), qui définissent comment associer ces préférences aux contenus dans les protocoles et formats de l’IETF. Le troisième est une méthode normalisée pour concilier plusieurs expressions de préférences.[2] Au 23 novembre 2026, les deux projets figurent dans le Datatracker de l’IETF avec des échéances fixées à août 2026.[2] La charte cite explicitement les URI bien connues (*Well-Known URIs*, RFC 8615), comme celle du protocole d’exclusion des robots (RFC 9309), et les champs d’en-tête des réponses HTTP comme moyens d’associer des préférences aux contenus. Elle demande aussi au groupe de travailler en liaison avec l’International Press Telecommunications Council (IPTC), la PLUS Coalition, le WHATWG et le W3C.[2]

Dans le respect du caractère indicatif de la RFC 9309, la charte d’`aipref` exclut de son champ quatre domaines. Il s’agit de l’application technique des préférences, des protocoles de la couche applicative destinés à authentifier ou à autoriser des clients ou des robots, des registres de préférences relatives aux contenus, et des mesures d’audit ou de transparence concernant l’entraînement de l’IA.[2] En dehors des organismes de normalisation, des fournisseurs d’infrastructures ont également mis en place des mécanismes qui distinguent la visibilité dans les moteurs de recherche de l’entraînement de l’IA. Le 15 septembre 2026, [Cloudflare](https://mimirwiki.com/fr/wiki/cloudflare) a annoncé des mécanismes de contrôle et une désignation « Accountable » qui forment un modèle commun avec Apple, Google et Microsoft. Ce modèle permet aux responsables de sites de rester visibles dans les moteurs de recherche tout en refusant l’utilisation de leurs contenus pour l’entraînement de l’IA.[11]

## Questions fréquentes

### Qu’est-ce qu’un fichier robots.txt ?

Un fichier robots.txt est un fichier texte brut encodé en UTF-8, placé au chemin /robots.txt à la racine d’un hôte Web ou FTP conformément au protocole d’exclusion des robots (RFC 9309). Il indique aux robots d’exploration les chemins d’URI auxquels ils peuvent ou non accéder sur cet hôte. Martijn Koster a décrit cette convention pour la première fois en juin 1994 et l’IETF a publié la RFC 9309 en septembre 2022. [1][4]

### Quelles directives de robots.txt la RFC 9309 prend-elle en charge ?

La RFC 9309 normalise trois directives principales, User-agent, Allow et Disallow, ainsi que trois caractères spéciaux. Le signe # introduit un commentaire, * représente une suite quelconque de caractères et $ marque la fin du motif de correspondance du chemin. Les robots peuvent aussi interpréter d’autres entrées, comme Sitemap, sans interrompre l’analyse des groupes. Au 23 novembre 2026, Google prend en charge User-agent, Allow, Disallow et Sitemap. Il ne prend pas en charge crawl-delay. [1][6]

### Comment les robots traitent-ils les erreurs HTTP 4xx et 5xx lors de la récupération de robots.txt ?

Selon la RFC 9309, les réponses HTTP de 400 à 499 indiquent que robots.txt est indisponible. Les robots peuvent alors accéder à toutes les ressources du serveur. Les réponses de 500 à 599 indiquent que le fichier est inaccessible et obligent les robots à considérer que tout accès est interdit. Au 23 novembre 2026, Google considère que les erreurs 4xx autres que 429 n’imposent aucune restriction d’exploration. En cas d’erreur 5xx, il suspend l’exploration pendant 12 heures, puis utilise sa dernière copie en cache pendant 30 jours au maximum. [1][6]

### Quelle est la taille maximale d’un fichier robots.txt pour Google ?

Au 23 novembre 2026, Google limite la taille du fichier robots.txt à 500 kibioctets (Kio). Son analyseur ignore tout contenu au-delà de cette limite. [6]

### Robots.txt empêche-t-il une page Web d’apparaître dans les résultats de recherche ou protège-t-il les fichiers privés ?

Non. La RFC 9309 précise que les règles de robots.txt ne constituent pas une autorisation d’accès et que les robots qui ne suivent pas le protocole peuvent ignorer le fichier. Google peut indexer l’URL d’une page dont l’exploration est bloquée sans la consulter si d’autres pages y renvoient. Pour exclure une page des résultats de recherche ou protéger des fichiers privés, il faut recourir, selon le cas, à des mécanismes tels que l’élément HTML meta robots, l’en-tête HTTP X-Robots-Tag ou la protection par mot de passe. [1][7][9]

### Quel est le lien entre le groupe de travail AIPREF de l’IETF et robots.txt ?

Au 23 novembre 2026, le groupe de travail AI Preferences (aipref) de l’IETF est actif. Il est chargé de normaliser un vocabulaire et des mécanismes protocolaires pour exprimer des préférences concernant la collecte et le traitement des contenus par les systèmes d’IA. Sa charte approuvée prévoit explicitement d’associer ces préférences aux contenus à l’aide d’URI bien connues (RFC 8615), comme celle du protocole d’exclusion des robots (RFC 9309), ainsi qu’au moyen de champs d’en-tête des réponses HTTP. [2]

## Phrases citables

- Martijn Koster a décrit pour la première fois le protocole d’exclusion des robots à la suite d’un consensus atteint sur une liste de diffusion le 30 juin 1994. [1][4]
- En septembre 2022, l’IETF a publié le protocole d’exclusion des robots sous la forme de la RFC 9309 dans son processus de normalisation. [1][3]
- La RFC 9309 exige que le fichier robots.txt soit encodé en UTF-8, servi avec le type de média text/plain et accessible au chemin /robots.txt, entièrement en minuscules. [1]
- Selon la RFC 9309, les robots appliquent la règle dont le motif de chemin correspondant compte le plus d’octets. À spécificité égale entre une règle Allow et une règle Disallow, la règle Allow a priorité. [1]
- Selon la RFC 9309, une réponse HTTP de 400 à 499 lors de la récupération de robots.txt permet d’accéder à toutes les ressources du serveur. Une réponse de 500 à 599 impose de considérer que tout accès est interdit. [1]
- Au 23 novembre 2026, Google limite la taille du fichier robots.txt à 500 Kio et ignore tout contenu au-delà de cette limite. [6]
- Google indique que le blocage d’une page Web dans robots.txt n’empêche pas son URL d’apparaître dans les résultats de Google Search si d’autres pages y renvoient. [7]
- Au 23 novembre 2026, le groupe de travail AI Preferences (aipref) de l’IETF est actif et chargé de définir comment associer aux contenus des préférences relatives à l’IA à l’aide de protocoles de l’IETF, notamment de la RFC 9309 et des champs d’en-tête des réponses HTTP. [2]

## Chronologie

- 1994-06-30: Un consensus est atteint sur une liste de diffusion au sujet du document « A Standard for Robot Exclusion », rédigé par Martijn Koster. [4]
- 1997: L’Internet-Draft « A Method for Web Robots Control » décrit le mécanisme d’exclusion de robots.txt. [5]
- 2022-09: L’IETF publie la RFC 9309 (« Robots Exclusion Protocol ») comme proposition de norme dans son processus de normalisation. [1][3]
- 2026-09-15: Cloudflare annonce, avec Apple, Google et Microsoft, des mécanismes de contrôle et une désignation « Accountable » pour permettre aux sites de rester visibles dans les moteurs de recherche tout en refusant l’utilisation de leurs contenus pour l’entraînement de l’IA. [11]

## Sources

1. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). publié 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (consulté 2026-11-23; tier 1: government or public registry)
2. AI Preferences (aipref). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/aipref/about/ (consulté 2026-11-23; tier 1: government or public registry)
3. RFC 9309 - Robots Exclusion Protocol. Internet Engineering Task Force (IETF). publié 2022-09. https://datatracker.ietf.org/doc/rfc9309/ (consulté 2026-11-23; tier 1: government or public registry)
4. A Standard for Robot Exclusion - The Web Robots Pages. robotstxt.org. publié 1994-06-30. https://www.robotstxt.org/orig.html (consulté 2026-11-23; tier 3: official site)
5. About /robots.txt - The Web Robots Pages. robotstxt.org. https://www.robotstxt.org/robotstxt.html (consulté 2026-11-23; tier 3: official site)
6. How Google Interprets the robots.txt Specification | Google Crawling Infrastructure | Crawling infrastructure | Google for Developers. Google Search Central. https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec (consulté 2026-11-23; tier 3: official site)
7. Robots.txt Introduction and Guide | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/crawling-indexing/robots/intro (consulté 2026-11-23; tier 3: official site)
8. GitHub - google/robotstxt: The repository contains Google's robots.txt parser and matcher as a C++ library (compliant to C++11).. Google (GitHub). https://github.com/google/robotstxt (consulté 2026-11-23; tier 3: official site)
9. Robots.txt - Glossary | MDN. MDN Web Docs. publié 2025-11-26. https://developer.mozilla.org/en-US/docs/Glossary/Robots.txt (consulté 2026-11-23; tier 3: official site)
10. sitemaps.org - Protocol. sitemaps.org. https://www.sitemaps.org/protocol.html (consulté 2026-11-23; tier 3: official site)
11. Have it both ways: stay discoverable in search while disallowing AI training | Cloudflare Blog. The Cloudflare Blog. publié 2026-09-15. https://blog.cloudflare.com/accountable-mixed-use-ai-crawlers/ (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "robots.txt." Version a9eb12dd, 2026-11-23. https://mimirwiki.com/fr/wiki/robots-txt
