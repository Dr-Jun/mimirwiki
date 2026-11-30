---
title: "Model Context Protocol"
subtitle: "Protocole ouvert qui relie les applications d’IA à des outils et à des données externes"
canonical_url: https://mimirwiki.com/fr/wiki/model-context-protocol
language: fr
page_class: anchor
revision_sha256: 4bb6d0a356397f182fe2c662e966f874e53c333de61859b8d08a93d911fe2571
date_modified: 2026-11-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/fr/wiki/model-context-protocol.md
  txt: https://mimirwiki.com/fr/wiki/model-context-protocol.txt
  json: https://mimirwiki.com/fr/wiki/model-context-protocol.json
  jsonld: https://mimirwiki.com/fr/wiki/model-context-protocol.jsonld
translations:
  en: https://mimirwiki.com/wiki/model-context-protocol
  ko: https://mimirwiki.com/ko/wiki/model-context-protocol
  ja: https://mimirwiki.com/ja/wiki/model-context-protocol
  zh: https://mimirwiki.com/zh/wiki/model-context-protocol
  es: https://mimirwiki.com/es/wiki/model-context-protocol
  de: https://mimirwiki.com/de/wiki/model-context-protocol
  pt: https://mimirwiki.com/pt/wiki/model-context-protocol
  ru: https://mimirwiki.com/ru/wiki/model-context-protocol
  it: https://mimirwiki.com/it/wiki/model-context-protocol
  hi: https://mimirwiki.com/hi/wiki/model-context-protocol
  ar: https://mimirwiki.com/ar/wiki/model-context-protocol
---

# Model Context Protocol

> Le Model Context Protocol (MCP) est un protocole ouvert qui permet aux applications d’IA d’accéder à des outils et à des sources de données externes via une interface commune. Il utilise des messages JSON-RPC 2.0 sur stdio ou Streamable HTTP. Publié par Anthropic le 25 novembre 2024, il est hébergé depuis décembre 2025 par l’Agentic AI Foundation, sous l’égide de la Linux Foundation. La version en vigueur est la 2026-07-28.

Le Model Context Protocol (MCP) est un protocole ouvert qui normalise la manière dont les applications fondées sur de grands modèles de langage se connectent à des sources de données et à des outils externes. Les messages MCP suivent le format JSON-RPC 2.0 et circulent entre hôtes, clients et serveurs via deux mécanismes de transport standard, stdio et Streamable HTTP. Anthropic a publié le protocole en open source le 25 novembre 2024 et l’a apporté à l’Agentic AI Foundation, créée sous l’égide de la Linux Foundation, selon une annonce datée du 9 décembre 2025. Au 21 novembre 2026, la version en vigueur est la 2026-07-28, qui a rendu le protocole sans état.

**Aussi connu sous le nom de:** MCP

## Faits clés

- **Première publication:** 25 novembre 2024, par Anthropic [8]
- **Version actuelle du protocole:** 2026-07-28 (au 2026-11-21) [2]
- **Format des messages:** JSON-RPC 2.0 [1]
- **Transports standard:** stdio et Streamable HTTP [4]
- **Fondation d’accueil:** Agentic AI Foundation (Linux Foundation), annoncée le 9 décembre 2025 [9]

## Informations de base

- **Type:** Protocole ouvert reliant les applications fondées sur de grands modèles de langage à des sources de données et à des outils externes [1]
- **Développeur d’origine:** Anthropic [8]
- **Première publication:** 25 novembre 2024 [8]
- **Version actuelle:** 2026-07-28 (au 2026-11-21) [2]
- **Format des versions:** Chaîne de caractères représentant une date au format YYYY-MM-DD [2]
- **Format des messages:** JSON-RPC 2.0, encodé en UTF-8 [4]
- **Transports standard:** stdio, Streamable HTTP [4]
- **Fonctionnalités des serveurs:** Ressources, invites, outils [1]
- **Autorisation:** Facultative, fondée sur OAuth 2.1 pour les transports utilisant HTTP [5]
- **Entité juridique:** Model Context Protocol a Series of LF Projects, LLC [6]
- **Licence:** Licence Apache 2.0 pour le code et la spécification, CC BY 4.0 pour le reste de la documentation [6]
- **SDK officiels:** TypeScript, Python, C#, Go, Rust, Ruby, Java, Swift, PHP, Kotlin (au 2026-11-21) [7]

## Présentation du Model Context Protocol

Le Model Context Protocol (MCP) est un protocole ouvert qui relie les applications fondées sur de grands modèles de langage (LLM) à des sources de données et à des outils externes.[1] Sa spécification énonce trois objectifs : transmettre des informations contextuelles aux modèles de langage, mettre des outils et des fonctionnalités à la disposition des systèmes d’IA et permettre de créer des intégrations et des flux de travail composables.[1] La spécification cite le [Language Server Protocol](https://mimirwiki.com/fr/wiki/language-server-protocol) comme source d’inspiration. Ce protocole a normalisé la prise en charge des langages de programmation par les outils de développement, et MCP applique le même principe à l’ajout de contexte et d’outils aux applications d’IA.[1]

MCP distingue trois rôles. L’hôte est l’application fondée sur un LLM qui établit les connexions, le client est un connecteur intégré à l’hôte et le serveur est un service qui fournit du contexte et des fonctionnalités.[1] Les serveurs peuvent proposer des ressources (contexte et données), des invites (messages et flux de travail prédéfinis sous forme de modèles) et des outils (fonctions qu’un modèle peut exécuter). Les clients peuvent prendre en charge la sollicitation d’informations (elicitation), qui permet à un serveur de demander des renseignements complémentaires à l’utilisateur.[1]

[Anthropic](https://mimirwiki.com/fr/wiki/anthropic) a annoncé MCP en tant que norme open source le 25 novembre 2024. La publication comprenait la spécification et des kits de développement logiciel (SDK), la prise en charge des serveurs MCP locaux dans les applications Claude Desktop et un dépôt open source de serveurs MCP.[8] L’annonce attribuait la création du protocole chez Anthropic à David Soria Parra et Justin Spahr-Summers.[8]

## Format des messages et architecture du Model Context Protocol

Dans le Model Context Protocol, tous les messages suivent le format [JSON-RPC](https://mimirwiki.com/fr/wiki/json-rpc) 2.0 et doivent être encodés en UTF-8.[1][4] Les clients envoient des requêtes et des notifications, et les serveurs renvoient des réponses et des notifications. Dans la révision en vigueur, les requêtes JSON-RPC sont exclusivement émises par les clients et les réponses JSON-RPC par les serveurs.[4]

Depuis la révision 2026-07-28, MCP fonctionne sans état au niveau du protocole. La négociation initiale `initialize` des révisions antérieures a été supprimée. Chaque requête contient désormais sa version du protocole et les fonctionnalités du client dans un champ `_meta`.[3] Les serveurs doivent implémenter une méthode `server/discover` qui indique leur identité, les versions du protocole qu’ils prennent en charge et leurs fonctionnalités. Les clients peuvent l’appeler en premier, mais cet appel est facultatif.[2][3]

Lorsqu’un serveur a besoin d’informations du côté client en cours d’appel, il renvoie un résultat marqué `input_required` qui énumère les informations nécessaires. Le client soumet alors de nouveau la requête initiale en y joignant les réponses. La spécification appelle ce mécanisme « requêtes à plusieurs allers-retours » (Multi Round-Trip Requests, MRTR). Il remplace les requêtes émises par le serveur dans les révisions antérieures.[3] Les notifications de changement, par exemple celles qui signalent une modification de la liste des outils, sont transmises sur un flux de longue durée que le client ouvre avec une requête `subscriptions/listen`.[3]

## Transports et autorisation dans le Model Context Protocol

Le Model Context Protocol définit deux mécanismes de transport standard, stdio et Streamable HTTP. Avec stdio, le client lance le serveur comme sous-processus et les deux parties échangent, via les flux standard, des messages délimités par des sauts de ligne. Avec Streamable HTTP, chaque message est envoyé par une requête HTTP POST à un point de terminaison MCP unique, et la réponse prend la forme d’un objet JSON unique ou d’un flux d’événements envoyés par le serveur (Server-Sent Events, SSE) propre à la requête.[4] La sémantique du protocole est identique pour les deux transports. Les transports personnalisés sont autorisés s’ils conservent le format de message JSON-RPC, les schémas d’échange des messages et le modèle de métadonnées propre à chaque requête.[4]

Avec Streamable HTTP, certaines métadonnées sont également transmises dans les en-têtes HTTP afin que les intermédiaires puissent acheminer les requêtes sans analyser leur corps.[4] L’en-tête `MCP-Protocol-Version` indique la version du protocole, et la révision 2026-07-28 impose les en-têtes `Mcp-Method` et `Mcp-Name` dans les requêtes POST.[2][3]

L’autorisation est facultative dans MCP. Pour les transports utilisant HTTP, la spécification s’appuie sur [OAuth](https://mimirwiki.com/fr/wiki/oauth) 2.1 : un serveur MCP protégé joue le rôle de serveur de ressources OAuth 2.1, le client MCP celui de client OAuth 2.1, et les serveurs doivent publier les métadonnées de ressources protégées OAuth 2.0 (RFC 9728) pour permettre aux clients de localiser le serveur d’autorisation.[5] La spécification demande aux implémentations qui utilisent stdio de lire les informations d’identification dans l’environnement et de se passer de ce flux d’autorisation.[5]

## Versions du Model Context Protocol et révision 2026-07-28

Les versions du Model Context Protocol sont représentées par des dates au format `YYYY-MM-DD`. Chaque identifiant indique la dernière date à laquelle des modifications rompant la rétrocompatibilité ont été apportées. Les mises à jour rétrocompatibles conservent le même identifiant.[2] Au 21 novembre 2026, la version en vigueur est la 2026-07-28.[2] La page des versions du dépôt GitHub de la spécification recense les révisions 2024-11-05, 2025-03-26, 2025-06-18, 2025-11-25 et 2026-07-28.[10] Les clients et serveurs peuvent prendre en charge plusieurs versions à la fois. Si un serveur ne prend pas en charge la version demandée, il renvoie une erreur `UnsupportedProtocolVersionError` qui énumère les versions qu’il prend en charge.[2]

Dans leur annonce de la révision 2026-07-28, les responsables de la maintenance décrivent le passage d’un protocole bidirectionnel avec état à un protocole sans état fondé sur des requêtes et des réponses. Chaque instance de serveur derrière un répartiteur de charge peut ainsi traiter n’importe quelle requête.[11] Le journal des modifications recense les principaux changements suivants.[3]

| Domaine | Changement dans la révision 2026-07-28 |
| --- | --- |
| Sessions | Suppression des sessions au niveau du protocole et de l’en-tête `Mcp-Session-Id` |
| Négociation initiale | Suppression de `initialize` et envoi de la version et des fonctionnalités avec chaque requête |
| Découverte | Ajout de `server/discover`, obligatoire pour les serveurs |
| Informations demandées par le serveur au client | Remplacement des requêtes émises par le serveur par des requêtes à plusieurs allers-retours (MRTR) |
| Notifications | `subscriptions/listen` remplace le point de terminaison HTTP GET et les méthodes d’abonnement aux ressources |
| Tâches | Transfert du noyau expérimental vers l’extension `io.modelcontextprotocol/tasks` |
| Fonctionnalités déclarées obsolètes | Roots, Sampling, Logging, le transport HTTP+SSE et l’enregistrement dynamique des clients OAuth |

Les fonctionnalités déclarées obsolètes restent dans la spécification pendant au moins douze mois avant de pouvoir être supprimées, sauf en cas de procédure accélérée, pour laquelle le délai minimal est de quatre-vingt-dix jours.[2] Le 11 novembre 2026, les responsables principaux de la maintenance ont annoncé un calendrier de publication semestriel. Les révisions de la spécification sont généralement prévues pour le dernier mardi de mars et de septembre. La prochaine publication est prévue pour le 30 mars 2027 et devrait porter l’identifiant de version 2027-03-30.[12]

## Gouvernance et licences du Model Context Protocol

Le Model Context Protocol est hébergé par la [Linux Foundation](https://mimirwiki.com/fr/wiki/linux-foundation). Le 9 décembre 2025, celle-ci a annoncé la création de l’[Agentic AI Foundation](https://mimirwiki.com/fr/wiki/agentic-ai-foundation) (AAIF), avec trois projets fondateurs : MCP apporté par Anthropic, goose par Block et AGENTS.md par OpenAI.[9] Au lancement, les membres de niveau platine de la fondation étaient Amazon Web Services, Anthropic, Block, Bloomberg, [Cloudflare](https://mimirwiki.com/fr/wiki/cloudflare), Google, Microsoft et OpenAI.[9] Le document de gouvernance du projet indique que sa dénomination juridique est Model Context Protocol a Series of LF Projects, LLC.[6]

Les décisions techniques de MCP suivent une hiérarchie de responsables de la maintenance. Les contributeurs soumettent des tickets et des demandes de fusion. Les Maintainers supervisent des éléments du projet tels que les SDK et les groupes de travail, les Core Maintainers pilotent la spécification, et les Lead Maintainers ont le dernier mot.[6] Les membres siègent à titre individuel, et aucun siège n’est réservé aux entreprises. Au 21 novembre 2026, la page de gouvernance indique que David Soria Parra et Den Delimarsky sont les Lead Maintainers.[6] Les modifications de la spécification sont soumises sous forme de propositions d’amélioration de la spécification (Specification Enhancement Proposals, SEP).[6]

Les contributions au code et à la spécification sont soumises à la licence Apache 2.0. Le reste de la documentation est publié sous licence Creative Commons Attribution 4.0 International.[6]

## SDK, adoption et limites du Model Context Protocol

Le projet Model Context Protocol maintient des SDK officiels dans dix langages de programmation. Au 21 novembre 2026, la page des SDK classe TypeScript, Python, C#, Go, Rust et Ruby au niveau 1, Java au niveau 2, et Swift, PHP et Kotlin au niveau 3. Ces niveaux reflètent l’étendue des fonctionnalités, la prise en charge du protocole et l’engagement en matière de maintenance.[7] Chaque SDK adopte les nouvelles révisions du protocole selon son propre calendrier. Le jour de la publication de la révision 2026-07-28, les SDK TypeScript, Python, Go et C# la prenaient en charge.[7][11]

Les chiffres publiés sur l’adoption de MCP proviennent du projet et de sa fondation d’accueil. Le 9 décembre 2025, la Linux Foundation a indiqué que plus de 10 000 serveurs MCP avaient été publiés et que Claude, Cursor, Microsoft Copilot, Gemini, VS Code et ChatGPT avaient adopté le protocole.[9] Le 28 juillet 2026, les responsables de la maintenance ont indiqué que les SDK de niveau 1 étaient téléchargés près d’un demi-milliard de fois par mois et que les SDK TypeScript et Python avaient chacun dépassé le milliard de téléchargements cumulés.[11]

MCP est une spécification de protocole dont les garanties ont une portée limitée. La spécification indique que le protocole ne peut pas imposer le respect de ses propres principes de consentement et de sécurité. Elle demande donc aux hôtes d’obtenir le consentement explicite de l’utilisateur avant d’appeler un outil et de considérer les descriptions des outils comme non fiables, sauf si elles proviennent d’un serveur de confiance.[1] L’autorisation est facultative, et les extensions telles que Tasks et MCP Apps sont des ajouts optionnels qui se situent hors du noyau du protocole.[1][5] L’absence d’état concerne le protocole lui-même. Un serveur qui doit conserver un état d’un appel à l’autre peut fournir une référence explicite qui lui est ensuite renvoyée comme un argument ordinaire de l’outil.[3]

## Questions fréquentes

### Quelle est la version actuelle du Model Context Protocol ?

Au 21 novembre 2026, la version en vigueur est la 2026-07-28. Les versions sont représentées par des dates au format YYYY-MM-DD, et l’identifiant change uniquement lorsque des modifications rompent la rétrocompatibilité. [2]

### Qui assure la gouvernance du Model Context Protocol ?

La Linux Foundation héberge le projet sous la dénomination Model Context Protocol a Series of LF Projects, LLC. Anthropic a apporté le projet à l’Agentic AI Foundation, dont la création a été annoncée le 9 décembre 2025. Les décisions techniques relèvent des responsables de la maintenance à titre individuel, et les Lead Maintainers ont le dernier mot. [6][9]

### Quels formats de message et mécanismes de transport le Model Context Protocol utilise-t-il ?

Les messages MCP suivent le format JSON-RPC 2.0 et sont encodés en UTF-8. Les deux transports standard sont stdio, où le serveur est lancé comme sous-processus local, et Streamable HTTP, où chaque message est envoyé par une requête HTTP POST à un point de terminaison unique. [1][4]

### Le Model Context Protocol exige-t-il OAuth ?

Non. L’autorisation est facultative dans MCP. Lorsqu’elle est utilisée avec un transport HTTP, la spécification s’appuie sur OAuth 2.1. Les implémentations qui utilisent stdio lisent les informations d’identification dans l’environnement. [5]

### Qu’a changé la révision 2026-07-28 du Model Context Protocol ?

La révision a supprimé la négociation initiale initialize et les sessions au niveau du protocole, de sorte que chaque requête se suffit à elle-même. Elle a ajouté la méthode server/discover et les requêtes à plusieurs allers-retours (Multi Round-Trip Requests) et a déclaré obsolètes les fonctionnalités Roots, Sampling et Logging. [3]

### Pour quels langages existe-t-il des SDK officiels du Model Context Protocol ?

Au 21 novembre 2026, le projet recense des SDK officiels pour TypeScript, Python, C#, Go, Rust, Ruby, Java, Swift, PHP et Kotlin. Les six premiers sont classés au niveau 1. [7]

## Phrases citables

- Le Model Context Protocol utilise des messages JSON-RPC 2.0. [1]
- Au 21 novembre 2026, la version en vigueur du Model Context Protocol est la 2026-07-28. [2]
- Anthropic a publié le Model Context Protocol en open source le 25 novembre 2024. [8]
- Le 9 décembre 2025, la Linux Foundation a annoncé qu’Anthropic avait apporté le Model Context Protocol à l’Agentic AI Foundation, qui venait d’être créée. [9]
- Le Model Context Protocol définit deux mécanismes de transport standard, stdio et Streamable HTTP. [4]
- La révision 2026-07-28 du Model Context Protocol a supprimé la négociation initiale initialize et les sessions au niveau du protocole, qui est ainsi devenu sans état. [3]
- L’autorisation est facultative dans le Model Context Protocol et repose sur OAuth 2.1 pour les transports utilisant HTTP. [5]
- La prochaine révision de la spécification du Model Context Protocol est prévue pour le 30 mars 2027, selon l’annonce des responsables de la maintenance du 11 novembre 2026. [12]

## Chronologie

- 2024-11-25: Anthropic publie le Model Context Protocol en open source. [8]
- 2025-03-26: Publication de la révision 2025-03-26, qui déclare obsolète le transport HTTP+SSE. [10][3]
- 2025-06-18: Publication de la révision 2025-06-18. [10]
- 2025-11-25: Publication de la révision 2025-11-25, avec une prise en charge expérimentale des tâches. [10][12]
- 2025-12-09: La Linux Foundation annonce la création de l’Agentic AI Foundation, à laquelle Anthropic apporte le Model Context Protocol. [9]
- 2026-07-28: Publication de la révision 2026-07-28, qui rend le protocole sans état. [11][3]
- 2026-11-11: Les responsables principaux de la maintenance annoncent un calendrier de publication semestriel et prévoient la prochaine révision pour le 30 mars 2027. [12]

## Sources

1. Specification - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/2026-07-28 (consulté 2026-11-21; tier 3: official site)
2. Versioning - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/versioning (consulté 2026-11-21; tier 3: official site)
3. Key Changes - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/2026-07-28/changelog (consulté 2026-11-21; tier 3: official site)
4. Overview - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/2026-07-28/basic/transports (consulté 2026-11-21; tier 3: official site)
5. Authorization - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization (consulté 2026-11-21; tier 3: official site)
6. Governance and Stewardship - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/community/governance (consulté 2026-11-21; tier 3: official site)
7. SDKs - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/docs/sdk (consulté 2026-11-21; tier 3: official site)
8. Introducing the Model Context Protocol. Anthropic. publié 2024-11-25. https://www.anthropic.com/news/model-context-protocol (consulté 2026-11-21; tier 3: official site)
9. Linux Foundation Announces the Formation of the Agentic AI Foundation (AAIF), Anchored by New Project Contributions Including Model Context Protocol (MCP), goose and AGENTS.md. The Linux Foundation. publié 2025-12-09. https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation (consulté 2026-11-21; tier 3: official site)
10. Releases · modelcontextprotocol/modelcontextprotocol · GitHub. Model Context Protocol project (GitHub). https://github.com/modelcontextprotocol/modelcontextprotocol/releases (consulté 2026-11-21; tier 3: official site)
11. The 2026-07-28 Specification. Model Context Protocol Blog. publié 2026-07-28. https://blog.modelcontextprotocol.io/posts/2026-07-28/ (consulté 2026-11-21; tier 3: official site)
12. A More Predictable Release Cycle for MCP. Model Context Protocol Blog. publié 2026-11-11. https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/ (consulté 2026-11-21; tier 3: official site)

## Citer cette page

Mimirwiki. "Model Context Protocol." Version 4bb6d0a3, 2026-11-21. https://mimirwiki.com/fr/wiki/model-context-protocol
