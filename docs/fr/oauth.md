---
title: "OAuth"
subtitle: "Cadre d’autorisation ouvert normalisé par l’IETF pour déléguer l’accès à des ressources HTTP au moyen de jetons d’accès"
canonical_url: https://mimirwiki.com/fr/wiki/oauth
language: fr
page_class: anchor
revision_sha256: dfc35ab40d564a36f14e8628d0cf8f40fa68ec863bf785c6df83b37872269e06
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/fr/wiki/oauth.md
  txt: https://mimirwiki.com/fr/wiki/oauth.txt
  json: https://mimirwiki.com/fr/wiki/oauth.json
  jsonld: https://mimirwiki.com/fr/wiki/oauth.jsonld
translations:
  en: https://mimirwiki.com/wiki/oauth
  ko: https://mimirwiki.com/ko/wiki/oauth
  ja: https://mimirwiki.com/ja/wiki/oauth
  zh: https://mimirwiki.com/zh/wiki/oauth
  es: https://mimirwiki.com/es/wiki/oauth
  de: https://mimirwiki.com/de/wiki/oauth
  pt: https://mimirwiki.com/pt/wiki/oauth
  ru: https://mimirwiki.com/ru/wiki/oauth
  it: https://mimirwiki.com/it/wiki/oauth
  hi: https://mimirwiki.com/hi/wiki/oauth
  ar: https://mimirwiki.com/ar/wiki/oauth
---

# OAuth

> OAuth est un cadre d’autorisation de l’IETF qui permet à une application d’accéder à des ressources HTTP avec un jeton délivré par un serveur d’autorisation, sans recevoir les identifiants du propriétaire de la ressource. Publié sous le nom d’OAuth 2.0 dans la RFC 6749 en octobre 2012 et mis à jour par la RFC 9700 en janvier 2025, il est utilisé par OpenID Connect et pour l’autorisation dans le Model Context Protocol.

OAuth est un cadre d’autorisation ouvert pour les services HTTP. Il permet à une application tierce d’obtenir, au moyen d’un jeton d’accès, un accès limité à des ressources protégées pour le compte du propriétaire de la ressource ou pour son propre compte. Stabilisé en octobre 2007 sous la forme d’une spécification communautaire, puis documenté sous le nom d’OAuth 1.0 dans la RFC 5849 en avril 2010, le protocole a été remplacé dans la filière de normalisation de l’IETF par OAuth 2.0, publié en octobre 2012 dans les RFC 6749 et 6750. Des spécifications ultérieures de l’IETF ont étendu OAuth 2.0 avec la clé de preuve pour l’échange de code (Proof Key for Code Exchange, RFC 7636), les métadonnées du serveur d’autorisation (RFC 8414), les bonnes pratiques de sécurité pour OAuth 2.0 (RFC 9700, BCP 240) et les métadonnées des ressources protégées (RFC 9728). Au 23 novembre 2026, le groupe de travail OAuth de l’IETF élabore OAuth 2.1 (draft-ietf-oauth-v2-1-17) pour regrouper OAuth 2.0 et ses exigences de sécurité ultérieures dans une seule spécification.

**Aussi connu sous le nom de:** OAuth 2.0, OAuth 2.1, OAuth 1.0, Le cadre d’autorisation OAuth 2.0, RFC 6749

## Faits clés

- **Organisme de normalisation:** Groupe de travail OAuth de l’Internet Engineering Task Force (IETF) [8]
- **Spécification principale:** RFC 6749 (OAuth 2.0, octobre 2012) [1]
- **Bonnes pratiques de sécurité:** RFC 9700 / BCP 240 (janvier 2025) [6]
- **Rôles:** Propriétaire de la ressource, serveur de ressources, client, serveur d’autorisation [1]
- **État du projet OAuth 2.1:** draft-ietf-oauth-v2-1-17 (Internet-Draft actif, mis à jour le 30 octobre 2026) (au 2026-11-23) [8]

## Informations de base

- **Type:** Cadre d’autorisation pour HTTP [1]
- **Organisme de normalisation:** Groupe de travail OAuth de l’Internet Engineering Task Force (IETF) [8]
- **OAuth 1.0:** Stabilisé en octobre 2007, révision A en juin 2009, RFC 5849 (statut informatif, avril 2010) [4]
- **Cadre OAuth 2.0:** RFC 6749 (filière de normalisation, octobre 2012, sous la direction éditoriale de D. Hardt) [1]
- **Utilisation des jetons au porteur:** RFC 6750 (filière de normalisation, octobre 2012, TLS obligatoire) [2]
- **PKCE:** RFC 7636 (filière de normalisation, septembre 2015) [3]
- **Métadonnées du serveur d’autorisation:** RFC 8414 (filière de normalisation, juin 2018) [5]
- **Bonnes pratiques de sécurité:** RFC 9700 / BCP 240 (janvier 2025, met à jour les RFC 6749, 6750 et 6819) [6]
- **Métadonnées des ressources protégées:** RFC 9728 (filière de normalisation, avril 2025) [7]
- **État d’OAuth 2.1:** Internet-Draft actif draft-ietf-oauth-v2-1-17 (mis à jour le 30 octobre 2026, expire le 4 mai 2027) (au 2026-11-23) [8]
- **Rôles d’OAuth 2.0:** Propriétaire de la ressource, serveur de ressources, client, serveur d’autorisation [1]
- **Protocoles fondés sur OAuth 2.0:** OpenID Connect, UMA 2.0, IndieAuth [9]

## Origines d’OAuth et passage d’OAuth 1.0 à OAuth 2.0

OAuth distingue le rôle du client tiers de celui du propriétaire de la ressource. Une application peut ainsi accéder à des ressources HTTP à l’aide d’un jeton d’accès délivré par un serveur d’autorisation, sans détenir les identifiants du propriétaire.[1] Dans le modèle traditionnel de partage de mots de passe entre client et serveur, les applications tierces devaient stocker les mots de passe des utilisateurs en clair et obtenaient un accès étendu, sans limite de périmètre ni de durée. Il était impossible de révoquer l’accès d’une application en particulier sans changer le mot de passe, et la compromission d’une application exposait le mot de passe de l’utilisateur et toutes les données protégées.[1]

OAuth 1.0 a été créé par un petit groupe de développeurs web pour permettre la délégation de l’accès à des ressources protégées.[4] La version 1.0 de la spécification a été stabilisée en octobre 2007, puis révisée en juin 2009 sous le nom d’OAuth Core 1.0 Revision A (`oauth.net/core/1.0a`).[4] Les auteurs d’origine ont confié à l’IETF la gestion des modifications. En avril 2010, l’IETF a publié la RFC 5849, sous la direction éditoriale d’E. Hammer-Lahav, en tant que document informatif intégrant la révision A et les errata signalés.[4] OAuth 1.0 définissait trois rôles : le client (appelé à l’origine *Consumer*), le serveur (*Service Provider*) et le propriétaire de la ressource (*User*).[4] Le protocole utilisait trois catégories de justificatifs d’authentification composés d’un identifiant et d’un secret partagé : les justificatifs du client, les justificatifs temporaires et les justificatifs associés aux jetons. Il authentifiait les requêtes HTTP au moyen de valeurs à usage unique (*nonces*), d’horodatages et de signatures cryptographiques (`HMAC-SHA1`, `RSA-SHA1` ou `PLAINTEXT`).[4]

En octobre 2012, l’IETF a publié OAuth 2.0 dans la filière de normalisation, avec la RFC 6749, sous la direction éditoriale de D. Hardt, et la RFC 6750 sur l’utilisation des jetons au porteur, rédigée par M. Jones et D. Hardt.[1][2] La RFC 6749 remplace la RFC 5849 et la rend obsolète.[1] OAuth 2.0 est conçu pour HTTP et n’est pas rétrocompatible avec OAuth 1.0. Les deux versions peuvent toutefois coexister sur un réseau, et une même implémentation peut prendre en charge les deux.[1] L’utilisation d’OAuth 2.0 avec des protocoles autres que HTTP sort du champ de la RFC 6749.[1]

## Rôles, points de terminaison, jetons et types d’octroi dans OAuth 2.0

La RFC 6749 définit quatre rôles dans OAuth 2.0 pour la délégation de l’accès à des ressources HTTP.[1]

| Rôle | Définition dans la RFC 6749 |
| --- | --- |
| Propriétaire de la ressource | Entité capable d’accorder l’accès à une ressource protégée. Lorsqu’il s’agit d’une personne, on parle d’utilisateur final. |
| Serveur de ressources | Serveur qui héberge les ressources protégées, accepte les requêtes présentées avec des jetons d’accès et y répond. |
| Client | Application qui envoie des requêtes d’accès à des ressources protégées pour le compte du propriétaire de la ressource et avec son autorisation. |
| Serveur d’autorisation | Serveur qui délivre des jetons d’accès au client après avoir authentifié le propriétaire de la ressource et obtenu son autorisation. |

Le serveur d’autorisation et le serveur de ressources peuvent fonctionner sur le même serveur ou constituer des entités distinctes. Un seul serveur d’autorisation peut délivrer des jetons d’accès acceptés par plusieurs serveurs de ressources.[1] La RFC 6749 définit deux points de terminaison du serveur d’autorisation, le point de terminaison d’autorisation et celui de délivrance des jetons, ainsi que le point de terminaison de redirection du client.[1] Dans le déroulement général, le client obtient une autorisation du propriétaire de la ressource, l’échange auprès du serveur d’autorisation contre un jeton d’accès associé à un périmètre, à une durée de validité et à des attributs d’accès précis, puis présente ce jeton au serveur de ressources.[1][2] Dans certains flux, le client présente directement ses propres identifiants au serveur d’autorisation pour obtenir un jeton d’accès sans autorisation du propriétaire de la ressource.[1][2]

La RFC 6750 précise comment les clients présentent les jetons d’accès au porteur sur HTTP/1.1 avec le protocole de sécurité de la couche de transport (TLS), dont l’implémentation et l’utilisation sont obligatoires.[2] Toute partie qui détient un jeton au porteur peut l’utiliser pour accéder aux ressources associées sans prouver qu’elle possède une clé cryptographique. Ces jetons doivent donc être protégés contre la divulgation pendant leur stockage et leur transmission.[2] La RFC 6750 définit trois modes de transmission : le champ d’en-tête de requête `Authorization` avec le schéma `Bearer` (`Authorization: Bearer <token>`), un paramètre du corps de la requête encodé comme un formulaire ou un paramètre de la chaîne de requête de l’URI. Le client ne doit utiliser qu’un seul de ces modes par requête.[2] La RFC enregistre également auprès de l’IANA le type de jeton d’accès `Bearer` et les valeurs d’erreur `invalid_request`, `invalid_token` et `insufficient_scope` de `WWW-Authenticate`.[2]

La RFC 6749 définit quatre types d’octroi d’autorisation : le code d’autorisation (*Authorization Code*), l’octroi implicite (*Implicit*), les identifiants du propriétaire de la ressource (*Resource Owner Password Credentials*) et les identifiants du client (*Client Credentials*). Elle prévoit aussi la délivrance de jetons de rafraîchissement et un mécanisme d’extension des types d’octroi.[1] Des spécifications ultérieures de l’IETF ont ajouté des flux comme l’octroi d’autorisation pour appareils (*Device Authorization Grant*, RFC 8628), destiné aux appareils sans navigateur ou sans clavier.[9] Les recommandations de sécurité de la RFC 9700 déconseillent les modes de fonctionnement moins sûrs. Le site de la communauté OAuth présente les octrois implicite et par mot de passe comme des mécanismes hérités, et OAuth 2.1 écarte ces deux types d’octroi.[6][9][10]

## PKCE dans OAuth 2.0 et bonnes pratiques de sécurité (RFC 9700)

Les clients publics OAuth 2.0 qui utilisent l’octroi par code d’autorisation sont exposés à des attaques par interception du code. Pour y remédier, l’IETF a publié en septembre 2015 la RFC 7636, qui définit la clé de preuve pour l’échange de code (*Proof Key for Code Exchange*, PKCE, prononcé « pixy »), sous la plume de N. Sakimura, J. Bradley et N. Agarwal.[3] Dans cette attaque visant un terminal tel qu’un smartphone, une application malveillante enregistre le même schéma d’URI personnalisé qu’une application native OAuth 2.0 légitime. Elle intercepte le code d’autorisation renvoyé par le mécanisme de redirection entre applications du système d’exploitation, puis l’échange contre un jeton d’accès.[3]

PKCE atténue le risque lié à l’interception en imposant au client de générer pour chaque demande d’autorisation un `code_verifier` unique, issu d’un générateur aléatoire cryptographiquement sûr, puis d’envoyer au point de terminaison d’autorisation une valeur dérivée, le `code_challenge`.[3] Lorsqu’il soumet le code d’autorisation au point de terminaison de délivrance des jetons, le client joint le `code_verifier` d’origine. Le serveur d’autorisation peut ainsi vérifier la correspondance avant de délivrer les jetons.[3] La RFC 7636 définit deux valeurs initiales de `code_challenge_method` : `plain`, qui protège lorsque l’attaquant ne peut observer que les réponses d’autorisation, et `S256`, qui protège aussi lorsque l’attaquant peut lire les demandes d’autorisation, par exemple à la suite d’une fuite des journaux HTTP du système d’exploitation.[3]

En janvier 2025, l’IETF a publié la RFC 9700 (BCP 240, rédigée par T. Lodderstedt, J. Bradley, A. Labunets et D. Fett), consacrée aux bonnes pratiques de sécurité pour OAuth 2.0, qui met à jour les RFC 6749, 6750 et 6819.[6] La RFC 9700 traite des faiblesses observées dans les implémentations, des déploiements à fortes exigences de sécurité, notamment dans les services bancaires ouverts, la santé numérique, l’administration électronique et les signatures électroniques, des relations dynamiques entre clients et serveurs, ainsi que des changements dans les navigateurs qui affectent le traitement des fragments d’URL lors des redirections.[6] Ses principales exigences comprennent les mesures suivantes.[6]

- Comparaison exacte des chaînes de caractères entre les URI de redirection du client et les URI préenregistrées, sauf pour les numéros de port des URI de redirection vers `localhost` des applications natives
- Interdiction d’exposer des mécanismes de redirection ouverte sur les clients et les serveurs d’autorisation
- Protection obligatoire contre la falsification de requêtes intersites (*Cross-Site Request Forgery*, CSRF), à l’aide de PKCE lorsque sa prise en charge par le serveur d’autorisation a été vérifiée, du paramètre `nonce` d’OpenID Connect ou de jetons CSRF à usage unique placés dans `state` et liés à l’agent utilisateur
- Protection obligatoire contre les attaques par confusion (*mix-up*) lorsqu’un client interagit avec plusieurs serveurs d’autorisation, au moyen du paramètre `iss` (RFC 9207), d’une assertion `iss` dans un jeton d’identité ou une réponse JARM, ou d’URI de redirection distinctes
- PKCE obligatoire pour les clients publics qui utilisent l’octroi par code d’autorisation, PKCE recommandé pour les clients confidentiels et utilisation de `nonce` sous certaines conditions par les clients confidentiels OpenID Connect
- Abandon recommandé des modes de fonctionnement moins sûrs ou non sécurisés, accompagné de recommandations sur les jetons d’accès liés à l’émetteur de la requête, les jetons d’accès limités à des destinataires et la protection des jetons de rafraîchissement

D’autres spécifications du groupe de travail OAuth de l’IETF répondent à des exigences de sécurité renforcée et de gestion du cycle de vie des jetons. Elles couvrent les demandes d’autorisation transmises directement au serveur (*Pushed Authorization Requests*, PAR, RFC 9126), la démonstration de la preuve de possession (*Demonstration of Proof of Possession*, DPoP, RFC 9449), le TLS mutuel (RFC 8705), le profil JWT pour les jetons d’accès (RFC 9068), l’introspection des jetons (RFC 7662), la révocation des jetons (RFC 7009), l’échange de jetons (RFC 8693), les demandes d’autorisation détaillées (*Rich Authorization Requests*, RAR, RFC 9396), la demande d’authentification renforcée (*Step-up Authentication Challenge*, RFC 9470) et la sécurité des flux entre appareils (RFC 10027).[9]

## Spécifications de métadonnées et de découverte dans OAuth 2.0

OAuth 2.0 supposait à l’origine des relations statiques, dans lesquelles les clients connaissaient les URL des serveurs dès le déploiement. Des spécifications ultérieures de l’IETF ont introduit, pour les environnements dynamiques, la découverte de métadonnées JSON à des [URI bien connues](https://mimirwiki.com/fr/wiki/well-known-uri).[5][6][7]

La spécification des métadonnées du serveur d’autorisation OAuth 2.0, publiée dans la filière de normalisation en juin 2018 sous la forme de la RFC 8414 par M. Jones, N. Sakimura et J. Bradley, généralise OpenID Connect Discovery 1.0 dans un format compatible afin de couvrir davantage de déploiements OAuth 2.0.[5] Les clients récupèrent un document JSON à un emplacement `.well-known` (conformément à la RFC 5785) dérivé de l’URL `issuer` du serveur d’autorisation. Cette URL utilise le schéma `https`, ne comporte ni chaîne de requête ni fragment, et contribue à prévenir les attaques par confusion.[5] Les métadonnées peuvent être transmises par HTTPS sous forme de données JSON déclarées par le serveur lui-même ou sous forme d’assertions signées dans un JSON Web Token (JWT).[5] Les paramètres de métadonnées enregistrés comprennent `issuer`, `authorization_endpoint`, `token_endpoint`, `jwks_uri`, `registration_endpoint` (RFC 7591), `scopes_supported`, `response_types_supported`, `response_modes_supported` (avec `query` et `fragment` par défaut, et `form_post` également défini) et `grant_types_supported`.[5]

La spécification des métadonnées des ressources protégées OAuth 2.0, publiée dans la filière de normalisation en avril 2025 sous la forme de la RFC 9728 par M. B. Jones, P. Hunt et A. Parecki, définit un format JSON analogue qui permet aux clients et aux serveurs d’autorisation de découvrir comment interagir avec une ressource protégée par OAuth 2.0.[7] Chaque ressource protégée publie ses métadonnées à un emplacement `.well-known` (conformément à la RFC 8615), dérivé de façon déterministe de son identifiant de ressource `https`. Les métadonnées sont soit déclarées par la ressource elle-même, soit signées sous forme d’assertions JWT.[7] Les paramètres enregistrés comprennent `resource` (obligatoire), `authorization_servers` (une liste d’identifiants d’émetteur conformes à la RFC 8414), `jwks_uri`, `scopes_supported` et `bearer_methods_supported` (`header`, `body` et `query`).[7] La RFC 9728 définit aussi la manière dont les ressources protégées utilisent l’en-tête HTTP `WWW-Authenticate` pour communiquer dynamiquement aux clients l’URL de leurs métadonnées.[7]

Pour l’intégration automatisée des clients, la RFC 7591 spécifie le protocole d’enregistrement dynamique des clients OAuth 2.0 et la RFC 7592 définit un mécanisme expérimental de gestion de cet enregistrement.[5][9] Au 23 novembre 2026, le groupe de travail OAuth élabore aussi une spécification sur les documents de métadonnées d’identifiant client (*Client ID Metadata Documents*, `draft-ietf-oauth-client-id-metadata-document-00`), parallèlement à d’autres projets comme Cross-App Access (XAA).[9][12]

## Consolidation des spécifications dans OAuth 2.1 et état du projet à l’IETF

OAuth 2.1 est un projet de spécification en cours au sein du groupe de travail OAuth de l’IETF. Il vise à regrouper OAuth 2.0 (RFC 6749), l’utilisation des jetons au porteur (RFC 6750) et les spécifications ultérieures dans un même document.[8][10] Il intègre des changements issus de la RFC 7636 (PKCE), de la RFC 8252 (OAuth 2.0 pour les applications natives), de la RFC 10017 (OAuth pour les applications exécutées dans un navigateur) et de la RFC 9700 (bonnes pratiques de sécurité pour OAuth 2.0).[6][10]

Au 23 novembre 2026, `draft-ietf-oauth-v2-1-17`, rédigé par Dick Hardt, Aaron Parecki, qui en assure la direction éditoriale, et Torsten Lodderstedt, remplace `draft-parecki-oauth-v2-1`. Il s’agit d’un Internet-Draft actif destiné à la filière de normalisation. S’il est approuvé, il rendra obsolètes les RFC 6749 et 6750.[8] L’IETF Datatracker indique que la révision 17 a été mise à jour le 30 octobre 2026, que le projet est daté du 31 octobre 2026 et qu’il expire le 4 mai 2027. Le groupe de travail OAuth prévoit de le soumettre à l’IESG en décembre 2026.[8] L’IETF considère les Internet-Drafts comme des travaux en cours. Le document n’a pas été publié sous forme de RFC définitive.[8] Le code source du projet et le suivi des questions sont hébergés à l’adresse `github.com/oauth-wg/oauth-v2-1`.[8]

La documentation de la communauté OAuth sur OAuth 2.1 recense sept différences majeures par rapport à OAuth 2.0, qui se retrouvent dans la structure de `draft-ietf-oauth-v2-1-17` au 23 novembre 2026.[8][10]

| Domaine | Règle d’OAuth 2.1 (draft-ietf-oauth-v2-1-17) |
| --- | --- |
| PKCE | Obligatoire pour tous les clients OAuth qui utilisent le flux par code d’autorisation |
| URI de redirection | La comparaison doit reposer sur une correspondance exacte des chaînes de caractères |
| Octroi implicite | Supprimé, de même que `response_type=token` |
| Octroi par identifiants du propriétaire de la ressource | Supprimé |
| Jetons au porteur dans les chaînes de requête des URI | Mode de transmission supprimé. Les requêtes d’accès aux ressources utilisent le champ d’en-tête `Authorization` ou un paramètre du corps encodé comme un formulaire |
| Jetons de rafraîchissement des clients publics | Doivent être liés à l’émetteur de la requête ou faire l’objet d’une rotation |
| Définition des types de clients | La distinction entre clients publics et confidentiels est simplifiée et repose sur la possession ou non d’identifiants par le client |

Outre les jetons au porteur, `draft-ietf-oauth-v2-1-17` comporte une section consacrée aux jetons d’accès liés à l’émetteur de la requête. Le projet limite les types d’octroi principaux au code d’autorisation, aux identifiants du client, au jeton de rafraîchissement et aux types d’octroi définis par extension.[8]

## OAuth dans OpenID Connect et dans l’autorisation du Model Context Protocol

OAuth 2.0 constitue la couche d’autorisation sur laquelle reposent notamment OpenID Connect (OpenID Foundation), UMA 2.0 (Kantara), IndieAuth (W3C) et l’autorisation au niveau du transport dans le [Model Context Protocol](https://mimirwiki.com/fr/wiki/model-context-protocol) (MCP).[9][11][12]

OpenID Connect est un protocole d’authentification interopérable fondé sur les RFC 6749 et 6750. Il permet aux applications de vérifier l’identité de l’utilisateur final à partir de l’authentification effectuée par un serveur d’autorisation appelé fournisseur OpenID (*OpenID Provider*, OP) ou fournisseur d’identité (*Identity Provider*, IDP), puis de récupérer les assertions du profil de l’utilisateur auprès d’un point de terminaison UserInfo de type REST.[11] Les applications qui délèguent l’authentification de l’utilisateur à un OP sont appelées parties utilisatrices (*Relying Parties*, RP).[11] Dans un flux OpenID Connect, la RP envoie une demande d’authentification à l’OP, qui authentifie l’utilisateur final, obtient l’autorisation et renvoie un jeton d’identité contenant au minimum une assertion `sub` qui identifie le sujet, ainsi que des métadonnées d’authentification. Le jeton d’identité est généralement accompagné d’un jeton d’accès.[11] OpenID Connect s’appuie sur HTTPS/TLS pour le chiffrement du transport et sur le format JSON Web Token (JWT) lorsque des signatures sont nécessaires pour les clients web, mobiles ou JavaScript. Il prend en charge des fonctions facultatives telles que le chiffrement des données d’identité, la découverte du fournisseur et la fermeture de session.[11] L’OpenID Foundation distingue cette architecture fondée sur JSON et REST des protocoles d’identité qui reposent sur XML, tels qu’OpenID 2.0 et SAML.[11]

La spécification du Model Context Protocol (version du 28 juillet 2026) définit une autorisation facultative au niveau du transport pour les transports fondés sur HTTP. Les implémentations qui utilisent le transport STDIO récupèrent leurs identifiants dans l’environnement.[12] Dans le mécanisme d’autorisation de MCP, un serveur MCP protégé joue le rôle de serveur de ressources OAuth 2.1, un client MCP joue le rôle de client OAuth 2.1 qui émet des requêtes pour le compte d’un propriétaire de ressource, et un serveur d’autorisation interagit avec l’utilisateur et délivre les jetons d’accès.[12] Au 23 novembre 2026, la version du 28 juillet 2026 spécifie un sous-ensemble des normes OAuth et OpenID Connect.[12]

- Flux principal et jetons : projet OAuth 2.1 de l’IETF (`draft-ietf-oauth-v2-1-13`) et spécification d’utilisation des jetons au porteur (RFC 6750)
- Découverte des ressources protégées : prise en charge obligatoire des métadonnées des ressources protégées OAuth 2.0 (RFC 9728) par les serveurs et les clients MCP. Les serveurs MCP renvoient des réponses HTTP 401 avec un en-tête `WWW-Authenticate: Bearer` qui contient `resource_metadata` (par exemple `/.well-known/oauth-protected-resource`) et, le cas échéant, des indications dans `scope` pour limiter les privilèges au minimum nécessaire ou demander une autorisation renforcée
- Découverte du serveur d’autorisation : les serveurs d’autorisation doivent fournir les métadonnées de serveur d’autorisation OAuth 2.0 (RFC 8414) ou celles d’OpenID Connect Discovery 1.0. Les clients MCP doivent prendre en charge les deux mécanismes
- Liaison à la ressource et à l’émetteur : utilisation obligatoire des indicateurs de ressource pour OAuth 2.0 (RFC 8707), avec un paramètre `resource` contenant l’URI canonique du serveur MCP dans les demandes d’autorisation et de jeton. Le paramètre `iss` de la RFC 9207 doit être vérifié par rapport à l’émetteur enregistré avant l’envoi du code d’autorisation à un point de terminaison de délivrance des jetons
- Enregistrement des clients : documents de métadonnées d’identifiant client OAuth (`draft-ietf-oauth-client-id-metadata-document-00`), préenregistrement ou enregistrement dynamique des clients (RFC 7591 et OpenID Connect Dynamic Client Registration 1.0). Dans MCP, l’utilisation de la RFC 7591 est déconseillée et maintenue à des fins de rétrocompatibilité

## Questions fréquentes

### Qu’est-ce qu’OAuth ?

OAuth est un cadre d’autorisation de l’IETF pour les services HTTP qui permet à une application tierce d’obtenir un accès limité à des ressources protégées au moyen d’un jeton d’accès délivré par un serveur d’autorisation, sans recevoir les identifiants du propriétaire de la ressource. OAuth 2.0 a été publié en octobre 2012 dans la filière de normalisation de l’IETF, dans les RFC 6749 et 6750. [1][2]

### Quels sont les quatre rôles dans OAuth 2.0 ?

La RFC 6749 définit quatre rôles : le propriétaire de la ressource, entité capable d’accorder l’accès à une ressource protégée et appelée utilisateur final lorsqu’il s’agit d’une personne ; le serveur de ressources, qui héberge les ressources protégées ; le client, application qui envoie des requêtes d’accès aux ressources protégées avec autorisation ; et le serveur d’autorisation, qui authentifie le propriétaire de la ressource et délivre les jetons d’accès. [1]

### Qu’est-ce que PKCE et pourquoi l’utiliser dans OAuth 2.0 ?

La clé de preuve pour l’échange de code (Proof Key for Code Exchange, PKCE), spécifiée en septembre 2015 dans la RFC 7636, atténue les attaques par interception ou injection de code dans l’octroi par code d’autorisation. Elle lie la demande d’autorisation à la demande de jeton au moyen d’un code de vérification aléatoire généré pour la demande et d’une valeur de défi dérivée de ce code. La RFC 9700 impose PKCE aux clients publics et le recommande aux clients confidentiels. [3][6]

### Quels changements apporte la RFC 9700 sur les bonnes pratiques de sécurité d’OAuth 2.0 ?

Publiée en janvier 2025 comme BCP 240, la RFC 9700 met à jour les RFC 6749, 6750 et 6819. Elle impose une comparaison exacte des URI de redirection, sauf pour les numéros de port des URI de redirection vers localhost des applications natives. Elle interdit les redirections ouvertes, impose une protection contre la CSRF et les attaques par confusion, par exemple au moyen du paramètre iss de la RFC 9207, rend PKCE obligatoire pour les clients publics et déconseille les modes de fonctionnement moins sûrs. [6]

### OAuth 2.1 est-il une norme définitive ?

Au 23 novembre 2026, OAuth 2.1 est un Internet-Draft actif du groupe de travail OAuth de l’IETF (draft-ietf-oauth-v2-1-17, mis à jour le 30 octobre 2026 et expirant le 4 mai 2027). Le groupe de travail prévoit de le soumettre à l’IESG en décembre 2026. Le projet regroupe OAuth 2.0 et des RFC ultérieures, supprime l’octroi implicite et l’octroi par identifiants du propriétaire de la ressource, écarte la transmission de jetons au porteur dans les chaînes de requête des URI et impose PKCE à tous les clients qui utilisent le flux par code d’autorisation. [8][10]

### Comment OpenID Connect et le Model Context Protocol utilisent-ils OAuth ?

OpenID Connect est un protocole d’authentification fondé sur OAuth 2.0 (RFC 6749 et RFC 6750). Un fournisseur OpenID renvoie un jeton d’identité, et un point de terminaison UserInfo fournit les assertions du profil de l’utilisateur. La version du 28 juillet 2026 de la spécification du Model Context Protocol s’appuie sur OAuth 2.1 et les RFC 6750, 8414, 9728, 8707 et 9207 pour l’autorisation facultative du transport HTTP. Un serveur MCP protégé y joue le rôle de serveur de ressources OAuth 2.1. [11][12]

## Phrases citables

- OAuth 1.0 a été stabilisé en octobre 2007, révisé en juin 2009 sous le nom de révision A, puis publié en avril 2010 sous la forme de la RFC 5849 à statut informatif. [4]
- La RFC 6749, publiée dans la filière de normalisation de l’IETF en octobre 2012, définit le cadre d’autorisation OAuth 2.0 et rend la RFC 5849 obsolète. [1]
- La RFC 6750 définit l’utilisation des jetons au porteur sur HTTP pour accéder aux ressources protégées par OAuth 2.0 et impose le protocole de sécurité de la couche de transport (TLS). [2]
- La RFC 7636, publiée en septembre 2015, spécifie la clé de preuve pour l’échange de code (Proof Key for Code Exchange, PKCE) pour atténuer les attaques par interception du code d’autorisation visant les clients publics OAuth 2.0. [3]
- Les RFC 8414 (juin 2018) et 9728 (avril 2025) définissent des documents de métadonnées JSON accessibles à des URI .well-known pour les serveurs d’autorisation et les ressources protégées OAuth 2.0. [5][7]
- La RFC 9700 (BCP 240), publiée en janvier 2025, met à jour les RFC 6749, 6750 et 6819 en définissant les bonnes pratiques de sécurité pour OAuth 2.0. [6]
- Au 23 novembre 2026, OAuth 2.1 est un Internet-Draft actif de l’IETF (draft-ietf-oauth-v2-1-17, mis à jour le 30 octobre 2026) qui, s’il est approuvé, rendra obsolètes les RFC 6749 et 6750. [8]
- La version du 28 juillet 2026 de la spécification du Model Context Protocol impose aux serveurs MCP protégés qui utilisent l’autorisation HTTP d’implémenter la RFC 9728, et aux clients MCP d’envoyer le paramètre resource défini dans la RFC 8707. [12]

## Chronologie

- 2007-10: Des développeurs web stabilisent le protocole OAuth 1.0. [4]
- 2009-06: La révision A d’OAuth Core 1.0 est publiée à l’adresse oauth.net/core/1.0a. [4]
- 2010-04: L’IETF publie la RFC 5849 (Le protocole OAuth 1.0) avec un statut informatif. [4]
- 2012-10: L’IETF publie dans la filière de normalisation la RFC 6749 (Le cadre d’autorisation OAuth 2.0) et la RFC 6750 (Utilisation des jetons au porteur), qui rendent la RFC 5849 obsolète. [1][2]
- 2015-09: L’IETF publie la RFC 7636, qui spécifie la clé de preuve pour l’échange de code (Proof Key for Code Exchange, PKCE) pour les clients publics OAuth. [3]
- 2018-06: L’IETF publie la RFC 8414, qui définit les métadonnées des serveurs d’autorisation OAuth 2.0. [5]
- 2025-01: L’IETF publie la RFC 9700 (BCP 240), qui établit les bonnes pratiques de sécurité pour OAuth 2.0 et met à jour les RFC 6749, 6750 et 6819. [6]
- 2025-04: L’IETF publie la RFC 9728, qui définit les métadonnées des ressources protégées OAuth 2.0. [7]
- 2026-07-28: La version du 28 juillet 2026 de la spécification du Model Context Protocol prévoit l’utilisation d’OAuth 2.1 et des RFC 9728, 8414, 8707 et 9207 pour l’autorisation des transports fondés sur HTTP. [12]
- 2026-10-30: L’IETF Datatracker enregistre la révision 17 de l’Internet-Draft OAuth 2.1 (draft-ietf-oauth-v2-1-17). Elle expire le 4 mai 2027 et le groupe de travail prévoit de la soumettre à l’IESG en décembre 2026. [8]

## Sources

1. RFC 6749: The OAuth 2.0 Authorization Framework. Internet Engineering Task Force (IETF). publié 2012-10. https://www.rfc-editor.org/rfc/rfc6749.txt (consulté 2026-11-23; tier 1: government or public registry)
2. RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage. Internet Engineering Task Force (IETF). publié 2012-10. https://www.rfc-editor.org/rfc/rfc6750.txt (consulté 2026-11-23; tier 1: government or public registry)
3. RFC 7636: Proof Key for Code Exchange by OAuth Public Clients. Internet Engineering Task Force (IETF). publié 2015-09. https://www.rfc-editor.org/rfc/rfc7636.txt (consulté 2026-11-23; tier 1: government or public registry)
4. RFC 5849: The OAuth 1.0 Protocol. Internet Engineering Task Force (IETF). publié 2010-04. https://www.rfc-editor.org/rfc/rfc5849.txt (consulté 2026-11-23; tier 1: government or public registry)
5. RFC 8414: OAuth 2.0 Authorization Server Metadata. Internet Engineering Task Force (IETF). publié 2018-06. https://www.rfc-editor.org/rfc/rfc8414.txt (consulté 2026-11-23; tier 1: government or public registry)
6. RFC 9700: Best Current Practice for OAuth 2.0 Security. Internet Engineering Task Force (IETF). publié 2025-01. https://www.rfc-editor.org/rfc/rfc9700.txt (consulté 2026-11-23; tier 1: government or public registry)
7. RFC 9728: OAuth 2.0 Protected Resource Metadata. Internet Engineering Task Force (IETF). publié 2025-04. https://www.rfc-editor.org/rfc/rfc9728.txt (consulté 2026-11-23; tier 1: government or public registry)
8. draft-ietf-oauth-v2-1-17 - The OAuth 2.1 Authorization Framework. Internet Engineering Task Force (IETF). publié 2026-10-30. https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/ (consulté 2026-11-23; tier 1: government or public registry)
9. OAuth 2.0 - OAuth. OAuth Community Site. https://oauth.net/2/ (consulté 2026-11-23; tier 3: official site)
10. OAuth 2.1. OAuth Community Site. https://oauth.net/2.1/ (consulté 2026-11-23; tier 3: official site)
11. How OpenID Connect Works - OpenID Foundation. OpenID Foundation. publié 2023-02-14. https://openid.net/developers/how-connect-works/ (consulté 2026-11-23; tier 3: official site)
12. Authorization - Model Context Protocol. Model Context Protocol project. publié 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "OAuth." Version dfc35ab4, 2026-11-23. https://mimirwiki.com/fr/wiki/oauth
