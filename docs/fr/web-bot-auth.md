---
title: "Web Bot Auth"
subtitle: "Protocole d’authentification cryptographique des clients HTTP automatisés et des agents d’IA fondé sur les signatures de messages HTTP de la RFC 9421"
canonical_url: https://mimirwiki.com/fr/wiki/web-bot-auth
language: fr
page_class: anchor
revision_sha256: 29241791af2ab03fe0b77f28b14e59b64a966a20a8294469cf0dec4c139cca7e
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/fr/wiki/web-bot-auth.md
  txt: https://mimirwiki.com/fr/wiki/web-bot-auth.txt
  json: https://mimirwiki.com/fr/wiki/web-bot-auth.json
  jsonld: https://mimirwiki.com/fr/wiki/web-bot-auth.jsonld
translations:
  en: https://mimirwiki.com/wiki/web-bot-auth
  ko: https://mimirwiki.com/ko/wiki/web-bot-auth
  ja: https://mimirwiki.com/ja/wiki/web-bot-auth
  zh: https://mimirwiki.com/zh/wiki/web-bot-auth
  es: https://mimirwiki.com/es/wiki/web-bot-auth
  de: https://mimirwiki.com/de/wiki/web-bot-auth
  pt: https://mimirwiki.com/pt/wiki/web-bot-auth
  ru: https://mimirwiki.com/ru/wiki/web-bot-auth
  it: https://mimirwiki.com/it/wiki/web-bot-auth
  hi: https://mimirwiki.com/hi/wiki/web-bot-auth
  ar: https://mimirwiki.com/ar/wiki/web-bot-auth
---

# Web Bot Auth

> Web Bot Auth est un protocole d’authentification cryptographique des clients HTTP automatisés, dont les robots d’exploration et les agents d’IA, fondé sur les signatures de messages HTTP de la RFC 9421. Les clients signent leurs requêtes avec une clé privée et publient leurs clés publiques dans un répertoire JWKS, généralement à l’adresse /.well-known/http-message-signatures-directory, pour permettre aux serveurs de vérifier leur identité. Le groupe de travail webbotauth de l’IETF élabore la spécification.

Web Bot Auth est un protocole d’authentification cryptographique qui permet aux clients HTTP automatisés, tels que les robots d’exploration du Web et les agents d’IA, de signer leurs requêtes sortantes au moyen des signatures de messages HTTP définies par la RFC 9421. Les serveurs web peuvent ainsi vérifier leur identité. Les clients automatisés ajoutent les en-têtes Signature, Signature-Input et Signature-Agent à leurs requêtes et publient leurs clés publiques de signature dans un répertoire de clés web JSON (JSON Web Key Set, JWKS) servi via HTTPS, généralement à l’URI bien connue /.well-known/http-message-signatures-directory. Le groupe de travail Web Bot Auth (webbotauth) de l’Internet Engineering Task Force (IETF) élabore la spécification destinée à la voie de normalisation (Standards Track) dans le projet draft-ietf-webbotauth-httpsig-protocol, rédigé par Thibault Meunier de Cloudflare et Sandor Major de Google. En juillet 2025, Cloudflare a intégré Web Bot Auth, avec des clés de signature Ed25519, à son programme Verified Bots.

**Aussi connu sous le nom de:** webbotauth, Signatures de messages HTTP pour le trafic automatisé, Web Bot Auth selon la RFC 9421

## Faits clés

- **Norme de référence:** RFC 9421 (signatures de messages HTTP, février 2024) [1]
- **Instance de normalisation:** Groupe de travail Web Bot Auth (webbotauth) de l’IETF [2]
- **Spécification en cours d’élaboration:** draft-ietf-webbotauth-httpsig-protocol-01 (29 octobre 2026) (au 2026-11-23) [4]
- **URI bien connue du répertoire de clés:** /.well-known/http-message-signatures-directory [9]
- **Principaux en-têtes HTTP:** Signature, Signature-Input, Signature-Agent [9]

## Informations de base

- **Type:** Protocole d’authentification cryptographique HTTP pour les clients automatisés [5]
- **Norme de référence:** RFC 9421 : signatures de messages HTTP (février 2024) [1]
- **Groupe de travail:** Web Bot Auth (webbotauth) de l’IETF, domaine Web and Internet Transport (au 2026-11-23) [2]
- **Coprésidents du groupe de travail:** David Schinazi, Rifaat Shekh-Yusef (au 2026-11-23) [2]
- **Auteurs de la spécification:** Thibault Meunier (Cloudflare), Sandor Major (Google) (au 2026-11-23) [4]
- **Version actuelle du projet:** draft-ietf-webbotauth-httpsig-protocol-01 (publié le 29 octobre 2026) (au 2026-11-23) [4]
- **Chemin du répertoire de clés:** /.well-known/http-message-signatures-directory [9]
- **Type de média du répertoire:** application/http-message-signatures-directory+json [4]
- **Algorithme pris en charge par Cloudflare:** Ed25519 (clé web JSON de type OKP) (au 2026-10-08) [9]
- **Statut du projet:** Projet Internet (Internet-Draft) actif de l’IETF, destiné à la voie de normalisation (Standards Track) (au 2026-11-23) [4]
- **Dépôt de référence:** github.com/cloudflare/web-bot-auth (licence Apache-2.0) [12]

## Présentation de Web Bot Auth

Web Bot Auth est un protocole d’authentification cryptographique des clients HTTP automatisés, notamment les robots d’indexation des moteurs de recherche, les robots d’archivage du Web, les vérificateurs de liens, les robots qui collectent des données pour l’entraînement de modèles d’IA et les agents d’IA qui agissent pour le compte d’utilisateurs finaux.[2][5] Le protocole s’appuie sur la RFC 9421, une spécification de l’IETF publiée en février 2024 dans la voie de normalisation (Standards Track). Cette RFC définit les signatures de messages HTTP et permet de produire des signatures numériques détachées qui couvrent des composants sélectionnés d’un message HTTP.[1][4] Web Bot Auth intervient uniquement à la couche HTTP et laisse inchangées la couche de transport et la pile TLS, de sorte que les signatures restent vérifiables après le passage par des mandataires inverses, des passerelles et d’autres intermédiaires HTTP.[1][5]

Les mécanismes classiques d’identification des robots présentent des inconvénients opérationnels et des limites en matière de sécurité.[2][5] N’importe quel client peut usurper une chaîne `User-Agent`. De plus, cet en-tête remplit plusieurs fonctions lorsqu’un navigateur automatisé comme Chromium envoie une chaîne de navigateur standard pour garantir le bon affichage des pages.[5] Les listes d’adresses IP autorisées doivent être maintenues sur plusieurs plateformes infonuagiques où la propriété des adresses se répartit sur plusieurs niveaux. Les blocs d’adresses IP dédiés, quant à eux, entraînent des coûts d’acquisition, nécessitent une configuration spécialisée et ont un historique de réputation à prendre en compte.[5] Les secrets partagés, comme les jetons au porteur (Bearer) d’OAuth, exigent une procédure d’inscription pour chaque site et compliquent le renouvellement des clés à l’échelle du Web.[5]

Le projet `draft-ietf-webbotauth-httpsig-protocol` formule deux objectifs et deux contraintes pour répondre à ces besoins.[5] Les objectifs sont de maintenir la confiance accordée à un robot d’une requête à l’autre et de permettre, à titre facultatif, de lier les clés de signature à un point d’ancrage externe tel qu’un nom de domaine.[5] Les contraintes sont de préserver la simplicité de mise en œuvre pour les clients automatisés comme pour les sites web et de ne nécessiter aucune relation préalable entre le client et le serveur d’origine.[5] Cloudflare a proposé publiquement cette approche le 15 mai 2025 et a intégré les signatures de messages HTTP à son programme Verified Bots le 1er juillet 2025.[10][11]

## Signature et vérification des requêtes HTTP avec Web Bot Auth

Web Bot Auth utilise les signatures détachées définies par la RFC 9421 pour authentifier les requêtes HTTP sortantes sans reproduire les en-têtes du message dans le contenu d’un jeton distinct.[1][5] Un client automatisé sélectionne des champs d’en-tête HTTP et des composants dérivés, les sérialise dans une base de signature canonique selon les règles de la RFC 9421, puis calcule une signature numérique à l’aide d’une clé privée détenue par le fournisseur du robot.[1][5] La RFC 9421 définit notamment les algorithmes RSASSA-PSS avec SHA-512, RSASSA-PKCS1-v1_5 avec SHA-256, HMAC avec SHA-256, ECDSA avec les courbes P-256 et P-384, ainsi qu’EdDSA avec la courbe edwards25519 (Ed25519).[1] Les vecteurs de test de `draft-ietf-webbotauth-httpsig-protocol-01` couvrent RSASSA-PSS avec SHA-512 et Ed25519. L’implémentation de Cloudflare en production prend en charge Ed25519.[4][9]

Les requêtes signées comportent trois principaux champs d’en-tête HTTP.[1][9] L’en-tête `Signature-Input` énumère les composants du message couverts et les paramètres de métadonnées de la signature. L’en-tête `Signature` contient les octets de la signature encodés en base64. L’en-tête `Signature-Agent` indique l’URL HTTPS à laquelle le répertoire des clés publiques du client est accessible.[1][4][5][9] Comme les signatures de la RFC 9421 ne couvrent pas directement le corps des messages HTTP, les applications qui doivent en garantir l’intégrité utilisent un en-tête `Content-Digest` contenant une empreinte cryptographique du contenu.[1][9] La RFC 9421 définit également un en-tête facultatif `Accept-Signature`, qui permet au destinataire de demander la signature des messages HTTP suivants.[1]

Les paramètres de métadonnées normalisés de `Signature-Input` délimitent la portée et la durée de validité de la signature.[1][5][9]

| Paramètre ou en-tête | Rôle dans Web Bot Auth |
| --- | --- |
| `Signature-Agent` | Fournit l’URL HTTPS du répertoire des clés publiques du client, ce qui permet de le découvrir à partir de la requête elle-même.[4][5] |
| `Signature-Input` | Énumère les composants HTTP couverts, tels que `@authority` et `signature-agent`, ainsi que les métadonnées de la signature.[1][9] |
| `Signature` | Contient la signature cryptographique détachée calculée sur la base de signature mise sous forme canonique.[1][9] |
| `tag` | Identifie le contexte d’utilisation. Dans l’implémentation de Cloudflare, la valeur est `web-bot-auth` pour les requêtes des robots et `http-message-signatures-directory` pour les réponses signées du répertoire.[9] |
| `keyid` | Contient l’empreinte de la clé web JSON (JSON Web Key, JWK) encodée en base64url, qui identifie la clé publique à utiliser pour vérifier la signature.[5][9] |
| `created` et `expires` | Indiquent les horodatages Unix qui délimitent la période de validité de la signature afin de réduire le risque de rejeu.[5][9] |
| `nonce` | Fournit une valeur facultative propre à chaque requête, destinée à atténuer les attaques par rejeu.[9] |

## Répertoires de clés et modèle de confiance de Web Bot Auth

Web Bot Auth prévoit la publication des clés publiques de signature dans un répertoire de clés web JSON (JWKS) servi via HTTPS. Les vérificateurs peuvent ainsi découvrir les clés à partir de l’en-tête `Signature-Agent` de la requête.[4][5][6] Ce format de répertoire était défini séparément dans une série antérieure de projets individuels (`draft-meunier-http-message-signatures-directory`, mise à jour jusqu’à la révision 05 du 2 mars 2026), avant que le groupe de travail n’intègre la découverte des clés à `draft-ietf-webbotauth-httpsig-protocol`.[3][4][6] Le projet enregistre le type de média `application/http-message-signatures-directory+json` et l’URI bien connue `/.well-known/http-message-signatures-directory`.[4] Selon la RFC 8615, le préfixe de chemin `/.well-known/` est réservé à la racine d’une origine HTTP ou HTTPS. L’hébergement du répertoire à cet emplacement lie donc le jeu de clés à l’exploitant du domaine.[5][7]

Dans le modèle de confiance défini par `draft-ietf-webbotauth-httpsig-protocol-01`, l’URL HTTPS vérifiée de `Signature-Agent` sert d’identifiant persistant à l’agent.[5] Tant que cette URL n’a pas été résolue, la valeur de l’en-tête `Signature-Agent` constitue une déclaration non vérifiée. Les vérificateurs doivent attendre d’avoir résolu l’URL via TLS et validé la signature de la requête avec une clé fournie par le répertoire avant d’appliquer la politique d’accès.[5] L’identité étant liée à l’URL et le paramètre `keyid` désignant une clé précise, un exploitant peut renouveler ses clés sans rompre cette continuité en publiant une nouvelle clé à côté de l’ancienne, puis en retirant cette dernière.[5] Lorsqu’un vérificateur détient directement une clé sans avoir résolu l’URL, l’attribution repose sur l’empreinte `keyid`, qui ne permet pas de maintenir la continuité lors des renouvellements de clés.[5]

La consultation d’un répertoire de clés via TLS établit que l’hôte nommé dans l’URL a servi ce jeu de clés au moment de sa récupération. Une signature de requête valide prouve que le détenteur de l’une des clés privées correspondantes a signé les composants couverts.[5] Pour empêcher des tiers de reproduire le répertoire d’un autre exploitant et de revendiquer les clés qui y figurent, les réponses du répertoire peuvent porter des signatures de messages HTTP prouvant la possession de chaque clé privée correspondante.[4][9] Lorsqu’un vérificateur obtient des entrées de répertoire de plusieurs sources, l’entrée la plus récente prévaut d’après l’horodatage `created` de la signature du répertoire ou l’heure à laquelle le vérificateur l’a récupérée.[5] La vérification établit la continuité cryptographique et la possession des clés. La décision de faire confiance à un exploitant ou de l’autoriser à accéder au site relève de la politique du serveur d’origine.[5]

## Normalisation de Web Bot Auth à l’IETF

La normalisation de Web Bot Auth est menée par le groupe de travail Web Bot Auth (`webbotauth`) de l’Internet Engineering Task Force (IETF), au sein du domaine Web and Internet Transport (`wit`).[2] Au 23 novembre 2026, le groupe de travail est actif sous la charte approuvée `charter-ietf-webbotauth-01`. Il est coprésidé par David Schinazi et Rifaat Shekh-Yusef, et Mike Bishop est le directeur du domaine.[2] La charte définit trois catégories de livrables : des spécifications destinées à la voie de normalisation (Standards Track) pour authentifier les clients automatisés auprès de sites web destinés aux utilisateurs humains, des spécifications de la même catégorie pour transmettre des métadonnées supplémentaires sur les robots à l’origine des requêtes au moyen d’identifiants courants tels que les noms de domaine ou les URL, et des documents de bonnes pratiques (Best Current Practice) ou à caractère informatif (Informational) traitant du cycle de vie opérationnel, de la gestion des clés, des modalités de déploiement et des effets sur l’ouverture du Web.[2] Le groupe coordonne ses travaux avec les groupes AIPREF, HTTPBIS, OAUTH, TLS et WIMSE.[2]

Au 23 novembre 2026, le groupe de travail a adopté un projet Internet : `draft-ietf-webbotauth-httpsig-protocol-01` (« HTTP Message Signatures for automated traffic »), rédigé par Thibault Meunier de [Cloudflare](https://mimirwiki.com/fr/wiki/cloudflare) et Sandor Major de Google.[3][4][5] La révision `-01`, un document de 44 pages publié le 29 octobre 2026 dont l’expiration est prévue le 2 mai 2027, remplace la série antérieure de projets individuels `draft-meunier-webbotauth-httpsig-protocol`, qui avait elle-même remplacé `draft-meunier-web-bot-auth-architecture-05` après le 2 mars 2026.[3][4][5] La charte fixe comme échéances cibles avril 2026 pour soumettre à l’IESG les spécifications de normalisation sur l’authentification et les informations relatives aux robots, et août 2026 pour soumettre le document de bonnes pratiques opérationnelles (Best Current Practice).[2]

Outre le projet de protocole adopté, la page des documents de `webbotauth` recensait 14 projets Internet individuels connexes au 23 novembre 2026.[3] Ces propositions explorent des mécanismes complémentaires, notamment les registres de robots et les fiches d’agents de signature (Signature Agent Cards, `draft-meunier-webbotauth-registry-04`), les en-têtes signés de métadonnées d’agent (`draft-vilgalys-webbotauth-signed-agent-metadata-00`), les répertoires de clés hébergés (`draft-singh-webbotauth-hosted-directories-00`), l’authentification anonyme des robots (`draft-rescorla-anonymous-webbotauth-01`), la communication des résultats de vérification (`draft-suresh-webbotauth-verification-outcome-00`), les bonnes pratiques pour les robots d’exploration (`draft-illyes-webbotauth-cbcp-01`) et la publication de plages d’adresses IP au format JSON (`draft-illyes-webbotauth-jafar-01`).[3] En tant que projets Internet (Internet-Drafts), ces documents restent en cours d’élaboration et n’ont pas le statut officiel de RFC de l’IETF.[5][6]

## Implémentation et outils de Web Bot Auth chez Cloudflare

Web Bot Auth est déployé en production dans le cadre du programme Verified Bots de Cloudflare, qui a intégré les signatures de messages HTTP le 1er juillet 2025.[9][10] Selon la documentation de référence de Cloudflare pour les développeurs, mise à jour le 8 octobre 2026, l’intégration comporte quatre étapes : générer une paire de clés Ed25519 et convertir la clé publique en JWK (`kty: "OKP"`, `crv: "Ed25519"`, `x` encodé en base64url sans caractères de remplissage), héberger un répertoire JWKS signé via HTTPS à l’adresse `/.well-known/http-message-signatures-directory`, enregistrer le robot et l’URL du répertoire dans le tableau de bord Cloudflare en choisissant la méthode de vérification `Request Signature`, puis signer les requêtes sortantes.[9] Les réponses du répertoire doivent indiquer `Content-Type: application/http-message-signatures-directory+json` et inclure une signature de message HTTP par clé Ed25519. Chaque signature doit couvrir `@authority;req` et comporter les paramètres `tag="http-message-signatures-directory"`, `keyid`, `created` et `expires`.[9]

Au 8 octobre 2026, la vérification des requêtes par Cloudflare suit des versions antérieures des projets (`draft-meunier-web-bot-auth-architecture-02` et `draft-meunier-http-message-signatures-directory-03`) et impose des contraintes précises.[9] Les requêtes sortantes doivent contenir un en-tête `Signature-Agent` dont la valeur est une chaîne structurée entre guillemets doubles contenant une URI `https://`, inclure `signature-agent` et au moins `@authority` dans `Signature-Input`, utiliser uniquement des caractères ASCII dans les valeurs des composants et définir `tag="web-bot-auth"`.[9] Cloudflare rejette la syntaxe de dictionnaire pour `Signature-Agent` introduite dans les projets ultérieurs, ne prend pas en charge `@query-params` ni `@status` et rejette la requête si `Signature-Input` utilise l’un des paramètres de composant `sf`, `bs`, `key`, `req` ou `name` de la RFC 9421.[9] Cloudflare recommande d’envoyer un `nonce`. Au 8 octobre 2026, son vérificateur ne valide toutefois pas ces valeurs et ne conserve pas celles déjà rencontrées dans une base de données. Cloudflare recommande une durée de validité courte définie par `expires`, par exemple une minute, pour réduire la fenêtre de rejeu.[9] Les exploitants peuvent tester le format et la vérification de leurs requêtes à l’adresse `https://crawltest.com/cdn-cgi/web-bot-auth`, qui renvoie HTTP 200 si la vérification réussit avec une clé connue, HTTP 401 si la clé est inconnue ou si la vérification échoue, et HTTP 400 si le message est mal formé.[9]

Cloudflare décrit également un mécanisme expérimental de confiance transitive qui utilise l’en-tête `Forwarded` de la RFC 7239 (par exemple, la syntaxe `Forwarded: for="openai";use="reference"`) pour transmettre, à travers les intermédiaires, l’identité de l’exploitant du robot et ses engagements relatifs à l’utilisation du contenu. Cloudflare précise que cette fonctionnalité peut évoluer.[9] Les propriétaires de sites qui souhaitent valider les signatures sur leur serveur d’origine peuvent demander à l’assistance Cloudflare de désactiver la vérification de Cloudflare pour leur zone. Le champ `cf.bot_management.verified_bot` n’est alors plus renseigné par cette vérification et les robots vérifiés sont identifiés au moyen de méthodes de repli telles que la résolution DNS inverse.[9]

Cloudflare maintient à l’adresse `github.com/cloudflare/web-bot-auth` un dépôt de code source ouvert sous licence Apache-2.0 qui contient des paquets TypeScript (`http-message-sig`, `jsonwebkey-thumbprint`, `web-bot-auth`) et des bibliothèques Rust (`web-bot-auth`, `http-signature-directory`). Au 23 novembre 2026, le dépôt comptait 188 étoiles et 52 forks.[12] Le dépôt comprend des exemples de signature et de vérification pour des extensions de navigateur, pour Rust, pour un module d’extension Caddy et pour Cloudflare Workers, ainsi qu’un point d’accès de test de Cloudflare Research à l’adresse `http-message-signatures-example.research.cloudflare.com`.[12] La documentation du dépôt précise que le logiciel n’a pas fait l’objet d’un audit.[12]

## Périmètre, sécurité et limites de Web Bot Auth

Web Bot Auth porte sur l’authentification cryptographique des clients HTTP automatisés qui accèdent à du contenu web destiné principalement à des utilisateurs humains. La charte du groupe `webbotauth` de l’IETF exclut explicitement plusieurs questions connexes.[2] Sont hors périmètre l’authentification de l’accès aux API HTTP destinées aux machines ou aux interfaces entre agents, l’authentification de l’utilisateur final pour le compte duquel un agent agit, les protocoles autres que HTTP, l’identification non cryptographique, la définition d’un vocabulaire décrivant les intentions des robots, le suivi ou l’attribution de leur réputation, et la détection des robots qui choisissent de rester non authentifiés.[2] Web Bot Auth se distingue également du protocole d’exclusion des robots (Robots Exclusion Protocol, [robots.txt](https://mimirwiki.com/fr/wiki/robots-txt)), normalisé par la RFC 9309 en septembre 2022. Ce dernier énonce, pour chaque identifiant `user-agent`, des règles d’exploration dont le respect est volontaire, et précise explicitement qu’elles ne constituent pas une autorisation d’accès.[8]

La vérification cryptographique de Web Bot Auth a des limites définies.[5] Une signature valide confirme uniquement que la requête a été signée au moyen d’une clé privée correspondant à une clé publique publiée à l’URL `Signature-Agent` résolue. Elle ne certifie ni l’innocuité de l’exploitant ni l’autorisation d’une requête donnée.[5] Le protocole n’empêche pas un client d’abandonner une URL et d’en mettre une autre en service : le mécanisme est conçu pour les exploitants qui souhaitent conserver une identité reconnue d’une requête à l’autre.[5] Les requêtes signées restent vulnérables au rejeu pendant leur période de validité. Les exploitants limitent ce risque en choisissant les composants couverts et en réduisant l’intervalle entre `created` et `expires`.[5][9]

La découverte des clés à partir des requêtes introduit des risques opérationnels abordés dans les considérations de sécurité et de confidentialité de `draft-ietf-webbotauth-httpsig-protocol-01`.[4] Comme les vérificateurs consultent des URL HTTPS arbitraires fournies par les requêtes entrantes dans `Signature-Agent`, les serveurs doivent se protéger contre la falsification de requêtes côté serveur (Server-Side Request Forgery, SSRF), limiter les ressources consacrées à la récupération des répertoires et encadrer leur mise en cache.[4] La spécification souligne également les exigences relatives à TLS, les mesures à prendre en cas de compromission d’une clé, la nécessité d’éviter les secrets partagés et la réutilisation des clés, le traitement des signatures de test ou statiques, les interactions avec les mandataires inverses et les effets sur la confidentialité de l’identification des clients, de leur corrélation et des modalités d’accès aux répertoires.[4] En outre, la charte de `webbotauth` demande au groupe de travail de tenir compte de la charge opérationnelle pour les clients automatisés et les sites web, et d’éviter d’introduire des goulets d’étranglement dans l’architecture.[2]

## Questions fréquentes

### Qu’est-ce que Web Bot Auth ?

Web Bot Auth est un protocole d’authentification à la couche HTTP qui permet aux clients automatisés, tels que les robots d’exploration du Web et les agents d’IA, de signer cryptographiquement leurs requêtes sortantes au moyen des signatures de messages HTTP définies par la RFC 9421. Les serveurs vérifient ces signatures à l’aide des clés publiques publiées dans un répertoire de clés web JSON (JWKS). [1][4][5]

### Comment un serveur trouve-t-il les clés publiques d’un robot avec Web Bot Auth ?

Une requête signée comporte un en-tête Signature-Agent contenant l’URL HTTPS du répertoire de clés du robot. Le serveur récupère le jeu de clés web JSON (JWKS) à cette URL, généralement à l’emplacement /.well-known/http-message-signatures-directory, et sélectionne la clé correspondante à l’aide de l’empreinte indiquée par le paramètre keyid. [4][5][9]

### Web Bot Auth a-t-il été publié comme norme officielle de l’IETF sous forme de RFC ?

Au 23 novembre 2026, Web Bot Auth est en cours d’élaboration au sein du groupe de travail Web Bot Auth (webbotauth) de l’IETF. Sa spécification principale, draft-ietf-webbotauth-httpsig-protocol-01, est un projet Internet destiné à la voie de normalisation (Standards Track), publié le 29 octobre 2026. Elle n’a pas été publiée sous forme de RFC. [2][4][5]

### Quelles clés cryptographiques Cloudflare prend-il en charge pour Web Bot Auth ?

Au 8 octobre 2026, l’intégration de Web Bot Auth par Cloudflare prend en charge les clés de signature Ed25519 dont la partie publique est publiée sous forme de clé web JSON de type OKP à l’adresse /.well-known/http-message-signatures-directory. Les réponses du répertoire doivent inclure une signature de message HTTP pour chaque clé Ed25519 afin de prouver la possession de la clé privée correspondante. [9]

### Comment Web Bot Auth permet-il de renouveler les clés tout en préservant l’identité du robot ?

Dans draft-ietf-webbotauth-httpsig-protocol-01, l’URL HTTPS vérifiée de Signature-Agent sert d’identifiant à l’agent, tandis que keyid désigne une clé précise. Pour renouveler ses clés, l’exploitant publie la nouvelle clé publique dans le répertoire à côté de la clé existante, puis retire l’ancienne clé. L’identité reste ainsi liée à la même URL. [5]

### Web Bot Auth remplace-t-il robots.txt ou authentifie-t-il les utilisateurs finaux ?

Non. Le protocole d’exclusion des robots (RFC 9309) définit des règles d’accès pour les robots d’exploration dont le respect est volontaire. Web Bot Auth vérifie cryptographiquement l’identité des clients automatisés. La charte du groupe de travail webbotauth de l’IETF exclut explicitement l’authentification des utilisateurs finaux de son périmètre. [2][8]

## Phrases citables

- Web Bot Auth utilise des signatures numériques détachées définies par la RFC 9421 (signatures de messages HTTP, publiée en février 2024) pour authentifier les requêtes HTTP automatisées. [1][4]
- Au 23 novembre 2026, le groupe de travail Web Bot Auth (webbotauth) de l’IETF relève du domaine Web and Internet Transport et exerce son activité sous la charte approuvée charter-ietf-webbotauth-01. [2]
- Le projet draft-ietf-webbotauth-httpsig-protocol-01, adopté par le groupe de travail, a été publié le 29 octobre 2026 par Thibault Meunier de Cloudflare et Sandor Major de Google. [4][5]
- Dans draft-ietf-webbotauth-httpsig-protocol-01, l’URL HTTPS vérifiée de Signature-Agent sert d’identifiant à l’agent et permet de renouveler les clés tout en préservant la continuité de son identité. [5]
- Le projet draft-ietf-webbotauth-httpsig-protocol-01 définit l’URI bien connue /.well-known/http-message-signatures-directory et le type de média application/http-message-signatures-directory+json pour la publication de répertoires de clés JWKS. [4][7]
- Cloudflare a intégré les signatures de messages HTTP (Web Bot Auth) à son programme Verified Bots le 1er juillet 2025. [10]
- Au 8 octobre 2026, l’implémentation de Web Bot Auth par Cloudflare prend en charge les clés Ed25519 et exige que le répertoire à l’adresse /.well-known/http-message-signatures-directory fournisse des réponses signées via HTTPS. [9]
- Cloudflare maintient des bibliothèques Web Bot Auth à code source ouvert en TypeScript et en Rust, ainsi que des exemples, dans le dépôt github.com/cloudflare/web-bot-auth sous licence Apache-2.0. [12]

## Chronologie

- 2024-02: L’IETF publie la RFC 9421 (signatures de messages HTTP) en tant que spécification relevant de la voie de normalisation (Standards Track). [1]
- 2025-05-15: Cloudflare publie une première proposition de Thibault Meunier et Mari Galicer visant à vérifier le trafic des robots et des agents d’IA au moyen de signatures HTTP cryptographiques. [11]
- 2025-07-01: Cloudflare intègre les signatures de messages HTTP à son programme Verified Bots. [10]
- 2026-03-02: Thibault Meunier et Sandor Major publient la révision 05 de draft-meunier-web-bot-auth-architecture et de draft-meunier-http-message-signatures-directory. Ces documents sont ensuite remplacés par les projets de protocole et de répertoire de webbotauth. [3][6]
- 2026-10-08: Cloudflare met à jour sa documentation Web Bot Auth pour les développeurs. Elle présente les répertoires de clés Ed25519, la signature des requêtes et la prise en charge expérimentale de l’en-tête Forwarded de la RFC 7239. [9]
- 2026-10-29: Le groupe de travail webbotauth de l’IETF publie draft-ietf-webbotauth-httpsig-protocol-01 (« HTTP Message Signatures for automated traffic »). [3][4][5]

## Sources

1. RFC 9421: HTTP Message Signatures. Internet Engineering Task Force (IETF). publié 2024-02. https://www.rfc-editor.org/rfc/rfc9421.txt (consulté 2026-11-23; tier 1: government or public registry)
2. Web Bot Auth (webbotauth). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/about/ (consulté 2026-11-23; tier 1: government or public registry)
3. Web Bot Auth (webbotauth). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/documents/ (consulté 2026-11-23; tier 1: government or public registry)
4. draft-ietf-webbotauth-httpsig-protocol-01 - HTTP Message Signatures for automated traffic. Internet Engineering Task Force (IETF). publié 2026-10-29. https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/ (consulté 2026-11-23; tier 1: government or public registry)
5. draft-ietf-webbotauth-httpsig-protocol-01. Internet Engineering Task Force (IETF). publié 2026-10-29. https://datatracker.ietf.org/doc/html/draft-ietf-webbotauth-httpsig-protocol (consulté 2026-11-23; tier 1: government or public registry)
6. draft-meunier-http-message-signatures-directory-05 - HTTP Message Signatures Directory. Internet Engineering Task Force (IETF). publié 2026-03-02. https://datatracker.ietf.org/doc/draft-meunier-http-message-signatures-directory/ (consulté 2026-11-23; tier 1: government or public registry)
7. RFC 8615: Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). publié 2019-05. https://www.rfc-editor.org/rfc/rfc8615.txt (consulté 2026-11-23; tier 1: government or public registry)
8. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). publié 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (consulté 2026-11-23; tier 1: government or public registry)
9. Web Bot Auth · Cloudflare bot solutions docs. Cloudflare. publié 2026-10-08. https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/ (consulté 2026-11-23; tier 3: official site)
10. Message Signatures are now part of our Verified Bots Program, simplifying bot authentication | Cloudflare Blog. The Cloudflare Blog. publié 2025-07-01. https://blog.cloudflare.com/verified-bots-with-cryptography/ (consulté 2026-11-23; tier 3: official site)
11. Forget IPs: using cryptography to verify bot and agent traffic | Cloudflare Blog. The Cloudflare Blog. publié 2025-05-15. https://blog.cloudflare.com/web-bot-auth/ (consulté 2026-11-23; tier 3: official site)
12. GitHub - cloudflare/web-bot-auth: Sign and verify orchestrated HTTP requests · GitHub. Cloudflare (GitHub). https://github.com/cloudflare/web-bot-auth (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "Web Bot Auth." Version 29241791, 2026-11-23. https://mimirwiki.com/fr/wiki/web-bot-auth
