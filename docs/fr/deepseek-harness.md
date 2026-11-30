---
title: "DeepSeek Harness"
subtitle: "Environnement d’exécution open source pour agents d’IA, développé par DeepSeek AI et doté de connecteurs expérimentaux de messagerie"
canonical_url: https://mimirwiki.com/fr/wiki/deepseek-harness
language: fr
page_class: entity
revision_sha256: 2019e495d7c800074d2db271603ffaaa13eb0d6096461f83d17587801ced6118
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/deepseek-harness.md
  txt: https://mimirwiki.com/fr/wiki/deepseek-harness.txt
  json: https://mimirwiki.com/fr/wiki/deepseek-harness.json
  jsonld: https://mimirwiki.com/fr/wiki/deepseek-harness.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-harness
  ko: https://mimirwiki.com/ko/wiki/deepseek-harness
  ja: https://mimirwiki.com/ja/wiki/deepseek-harness
  zh: https://mimirwiki.com/zh/wiki/deepseek-harness
  es: https://mimirwiki.com/es/wiki/deepseek-harness
  de: https://mimirwiki.com/de/wiki/deepseek-harness
  pt: https://mimirwiki.com/pt/wiki/deepseek-harness
  ru: https://mimirwiki.com/ru/wiki/deepseek-harness
  it: https://mimirwiki.com/it/wiki/deepseek-harness
  hi: https://mimirwiki.com/hi/wiki/deepseek-harness
  ar: https://mimirwiki.com/ar/wiki/deepseek-harness
---

# DeepSeek Harness

> DeepSeek Harness (dsh) est un environnement d’exécution open source pour agents d’IA, développé par DeepSeek AI. Fondé sur les modules d’extension de Cordis, il est disponible en prévisualisation pour les développeurs. La préversion dsh-v0.2.3-alpha.3 du 28 novembre 2026 a introduit des paquets expérimentaux de messagerie instantanée (@deepseek-ai/dsh-im et @deepseek-ai/dsh-im-bundle pour Feishu/Lark et QQ), la gestion des connecteurs MCP et des modules vocaux.

DeepSeek Harness (`dsh`) est un environnement et un cadre d’exécution open source pour agents d’IA, développé par DeepSeek AI. Son architecture repose sur Cordis et traite chaque composant comme un module d’extension. Distribué en version de prévisualisation pour les développeurs via npm (`npx @deepseek-ai/dsh web`) et GitHub, il sépare le modèle de langage sous-jacent de l’hébergement des sessions d’agent, des connecteurs d’outils et des interfaces utilisateur. Sa préversion `dsh-v0.2.3-alpha.3`, publiée le 28 novembre 2026 (UTC), a ajouté des modules expérimentaux de messagerie instantanée (IM), la saisie vocale et la synthèse vocale, un aperçu natif des documents Office et un onglet « Connectors » pour les serveurs Model Context Protocol (MCP).

**Aussi connu sous le nom de:** dsh, @deepseek-ai/dsh

## Faits clés

- **Développeur:** DeepSeek AI [1]
- **Architecture:** Environnement d’exécution fondé sur Cordis, où chaque composant est un module d’extension [1]
- **Dernière préversion:** dsh-v0.2.3-alpha.3 (publiée le 28 novembre 2026, UTC) (au 2026-11-30) [2]
- **Stade de développement:** Prévisualisation pour les développeurs (ruptures de compatibilité prévues) (au 2026-11-30) [1]
- **Interface web locale par défaut:** http://127.0.0.1:3080 via npx @deepseek-ai/dsh web (au 2026-11-30) [1]

## Informations de base

- **Nom du projet:** DeepSeek Harness (dsh) [1]
- **Développeur:** DeepSeek AI [1]
- **Cadre de gestion des modules d’extension:** Cordis [1]
- **Environnement requis:** Node.js (npm / pnpm) [1]
- **Tag de la préversion:** dsh-v0.2.3-alpha.3 (2026-11-28 UTC) [2]
- **Paquets expérimentaux de messagerie instantanée:** @deepseek-ai/dsh-im, @deepseek-ai/dsh-im-bundle [3]
- **Adaptateurs de messagerie instantanée documentés:** Feishu/Lark (configuration opérationnelle documentée), QQ (inclus, désactivé par défaut) [4]

## Architecture de DeepSeek Harness et séparation des modèles

DeepSeek Harness (`dsh`) est un environnement d’exécution open source pour agents, créé par DeepSeek AI. Il repose sur Cordis et traite chaque composant comme un module d’extension.[1][6] Dans une pile logicielle d’IA, DeepSeek Harness fournit le cadre d’exécution et reste distinct du modèle de fondation lui-même. Il héberge les sessions d’agent, gère les arborescences de fichiers des espaces de travail et les arbres de travail Git (worktrees), connecte des outils externes et des serveurs Model Context Protocol (MCP), et affiche les interfaces de session, notamment son interface web locale et ses vues de bureau.[1][2]

Le dépôt indique explicitement que DeepSeek Harness est en prévisualisation pour les développeurs et évolue rapidement, avec des ruptures de compatibilité.[1] Les utilisateurs disposant de Node.js peuvent lancer l’interface web locale à l’adresse `http://127.0.0.1:3080` avec `npx @deepseek-ai/dsh web` (et l’option `--no-open` pour empêcher l’ouverture automatique du navigateur). Ils peuvent aussi compiler et lancer l’application à partir du code source avec `pnpm install`, `pnpm run build` et `pnpm dsh web`.[1]

## Fonctionnalités de DeepSeek Harness v0.2.3-alpha.3

Publiée le 28 novembre 2026 (UTC), la préversion `dsh-v0.2.3-alpha.3` (commit `841f76d`) a introduit plusieurs modules d’extension et amélioré les flux de travail.[2][5] Parmi les principaux ajouts figurent la saisie vocale par transcription dans le cloud de DeepSeek, un module expérimental qui utilise la synthèse vocale de DeepSeek pour lire les réponses de l’assistant une fois celles-ci terminées, un module expérimental d’aperçu natif des documents Office dans l’application de bureau et un module expérimental de messagerie instantanée (IM) permettant de lancer des tâches d’agent et de recevoir des réponses dans les conversations de groupe et les échanges privés.[2]

Cette même version a ajouté à la page de gestion des modules un onglet « Connectors » pour installer les connecteurs officiels et configurer ou tester des serveurs MCP personnalisés. Elle a également étendu les options d’entrée des sous-agents, avec la possibilité de changer de modèle et de joindre des images, permis d’indexer et de valider des modifications dans les arbres de travail Git liés, et fourni une interface commune de revue des demandes de fusion sur GitHub (pull requests) et GitLab (merge requests).[2]

## Paquets et adaptateurs expérimentaux de messagerie instantanée de DeepSeek Harness

Dans la version identifiée par le tag `dsh-v0.2.3-alpha.3`, la pile expérimentale de messagerie de DeepSeek Harness est répartie entre deux paquets documentés : `@deepseek-ai/dsh-im` et `@deepseek-ai/dsh-im-bundle`.[3][4] `@deepseek-ai/dsh-im` est un service hôte de messagerie instantanée indépendant des plateformes. Il autorise les conversations selon des règles, stocke les messages acceptés en leur attribuant des numéros de séquence propres à chaque conversation, achemine les messages vers les sessions d’agent hébergées par la chaîne de traitement séquentielle `im/message`, gère les livraisons persistantes dans la boîte de réception et les accusés de publication des messages sortants, et met à disposition les outils `im_*`.[3]

`@deepseek-ai/dsh-im-bundle` regroupe ce service hôte, le noyau de messagerie Satori, les adaptateurs Feishu/Lark et QQ ainsi que des commandes de conversation commençant par une barre oblique, qui permettent de relier les conversations autorisées à une session d’agent persistante et partagée.[4] La documentation précise que ce paquet est distribué séparément et doit être installé explicitement. Il nécessite une application Feishu et un stockage local persistant. Les listes d’expéditeurs autorisés et les permissions d’écriture se configurent par une modification du profil, et l’adaptateur QQ est inclus mais désactivé par défaut.[4]

## Périmètre de DeepSeek Harness et éléments non confirmés

Les fonctionnalités décrites dans cet article sur DeepSeek Harness s’appuient sur le dépôt public GitHub, les notes de version de `dsh-v0.2.3-alpha.3`, les fichiers README des paquets expérimentaux et la page officielle de DeepSeek consacrée au projet, vérifiée le 30 novembre 2026.[1][2][3][4][5][6] Le calendrier de stabilisation en vue d’une mise à disposition générale, la maintenance à long terme des adaptateurs de messagerie au-delà du périmètre expérimental documenté et les résultats d’évaluations indépendantes de la fiabilité en production sur la durée restent à confirmer.[1][4]

## Questions fréquentes

### Quels sont les rôles respectifs du modèle d’IA, de DeepSeek Harness et des modules expérimentaux de messagerie instantanée ?

Le modèle d’IA produit des raisonnements et du texte. DeepSeek Harness est l’environnement d’exécution fondé sur Cordis qui gère les sessions d’agent, les espaces de travail et les outils MCP. Les paquets expérimentaux de messagerie instantanée (@deepseek-ai/dsh-im et @deepseek-ai/dsh-im-bundle) relient les canaux de discussion autorisés à ces sessions hébergées. [1][2][3][4]

### Comment exécuter DeepSeek Harness en local ?

Une fois Node.js installé, les utilisateurs peuvent exécuter npx @deepseek-ai/dsh web pour lancer l’interface web locale à l’adresse http://127.0.0.1:3080. Ils peuvent aussi cloner le dépôt GitHub et exécuter pnpm install, pnpm run build et pnpm dsh web. [1]

### Quelles plateformes de messagerie sont documentées dans @deepseek-ai/dsh-im-bundle ?

Dans la version identifiée par le tag dsh-v0.2.3-alpha.3, @deepseek-ai/dsh-im-bundle comprend le noyau de messagerie Satori et des adaptateurs pour Feishu/Lark et QQ. Feishu nécessite une application Feishu et un stockage local persistant. L’adaptateur QQ est inclus et désactivé par défaut. [4]

### DeepSeek Harness est-il considéré comme suffisamment stable pour la production ?

Non. Le dépôt indique que DeepSeek Harness est en prévisualisation pour les développeurs et évolue rapidement, avec des ruptures de compatibilité. Le paquet de messagerie instantanée est signalé comme expérimental et son installation est facultative. [1][4]

## Phrases citables

- DeepSeek Harness (dsh) est un cadre d’exécution open source pour agents d’IA, développé par DeepSeek AI sur une architecture de modules d’extension fondée sur Cordis. [1]
- La commande npx @deepseek-ai/dsh web lance par défaut l’interface web de DeepSeek Harness à l’adresse http://127.0.0.1:3080. [1]
- La préversion dsh-v0.2.3-alpha.3 (28 novembre 2026, UTC) a ajouté la messagerie instantanée expérimentale, la saisie vocale, la synthèse vocale, l’aperçu des documents Office dans l’application de bureau et un onglet « Connectors » pour les serveurs MCP. [2]
- @deepseek-ai/dsh-im est un service hôte de messagerie instantanée indépendant des plateformes qui applique des règles d’autorisation des conversations, stocke les numéros de séquence par conversation, conserve les accusés de réception et gère les sessions d’agent hébergées. [3]
- @deepseek-ai/dsh-im-bundle est un paquet expérimental à installation facultative qui réunit le noyau de messagerie Satori, un adaptateur Feishu/Lark et un adaptateur QQ désactivé par défaut. [4]

## Chronologie

- 2026-11-28: DeepSeek AI publie la préversion dsh-v0.2.3-alpha.3, qui ajoute des modules expérimentaux de messagerie instantanée, l’onglet « Connectors » pour MCP, des fonctionnalités vocales et l’aperçu des documents Office. [2][5]

## Sources

1. GitHub - deepseek-ai/deepseek-harness: DeepSeek Harness: Everything is a Plugin.. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness (consulté 2026-11-30; tier 3: official site)
2. Release v0.2.3-alpha.3 - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). publié 2026-11-28. https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.3 (consulté 2026-11-30; tier 3: official site)
3. @deepseek-ai/dsh-im Package Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im/README.md (consulté 2026-11-30; tier 3: official site)
4. @deepseek-ai/dsh-im-bundle Package Bundle Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im-bundle/README.md (consulté 2026-11-30; tier 3: official site)
5. Releases - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness/releases (consulté 2026-11-30; tier 3: official site)
6. DeepSeek Harness. DeepSeek AI. https://www.deepseek.com/en/harness/ (consulté 2026-11-30; tier 3: official site)

## Citer cette page

Mimirwiki. "DeepSeek Harness." Version 2019e495, 2026-11-30. https://mimirwiki.com/fr/wiki/deepseek-harness
