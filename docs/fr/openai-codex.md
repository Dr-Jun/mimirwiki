---
title: "OpenAI Codex"
subtitle: "Suite d’agents d’IA d’OpenAI pour le génie logiciel, en local et dans le cloud"
canonical_url: https://mimirwiki.com/fr/wiki/openai-codex
language: fr
page_class: entity
revision_sha256: 045550ae67a6adcfed068940a480ae8a760988e4db6c73d8857da7180c55df4c
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/openai-codex.md
  txt: https://mimirwiki.com/fr/wiki/openai-codex.txt
  json: https://mimirwiki.com/fr/wiki/openai-codex.json
  jsonld: https://mimirwiki.com/fr/wiki/openai-codex.jsonld
translations:
  en: https://mimirwiki.com/wiki/openai-codex
  ko: https://mimirwiki.com/ko/wiki/openai-codex
  ja: https://mimirwiki.com/ja/wiki/openai-codex
  zh: https://mimirwiki.com/zh/wiki/openai-codex
  es: https://mimirwiki.com/es/wiki/openai-codex
  de: https://mimirwiki.com/de/wiki/openai-codex
  pt: https://mimirwiki.com/pt/wiki/openai-codex
  ru: https://mimirwiki.com/ru/wiki/openai-codex
  it: https://mimirwiki.com/it/wiki/openai-codex
  hi: https://mimirwiki.com/hi/wiki/openai-codex
  ar: https://mimirwiki.com/ar/wiki/openai-codex
---

# OpenAI Codex

> OpenAI Codex est une suite d’agents de génie logiciel accessible via Codex CLI, l’application de bureau ChatGPT, les environnements de développement intégrés (IDE) et les espaces de travail distants de Codex Cloud. Lancé en mai 2025 et accessible à tous depuis octobre 2025, Codex permet de déléguer des tâches de programmation, de débogage et de préparation de demandes de fusion à des environnements isolés. Dans le cloud, il permet de tester des applications en cours d’exécution dans un navigateur ou un panneau de bureau, sans configurer Playwright en local.

OpenAI Codex est une suite d’agents d’intelligence artificielle développée par OpenAI pour le génie logiciel. Elle permet de consulter et de modifier des bases de code, d’exécuter des tests et des commandes dans un terminal, et de proposer des demandes de fusion (pull requests) depuis des éditeurs locaux, le terminal ou des espaces de travail distants dans le cloud. Lancé le 16 mai 2025 en tant qu’aperçu de recherche dans le cloud reposant sur codex-1, OpenAI Codex est devenu accessible à tous le 6 octobre 2025, avec une intégration à Slack, le SDK Codex et des outils d’administration des espaces de travail. Son mode d’exécution à distance, Codex Cloud, traite chaque tâche dans un espace de travail isolé dans le cloud. Il permet d’utiliser des environnements publiés réutilisables, de récupérer le code des dépôts et de tester des applications web et de bureau en cours d’exécution grâce aux fonctions intégrées Browser Use et Computer Use. En décembre 2026, OpenAI Codex prend en charge GPT-6.2 Astra et GPT-6.2 Sol ainsi que des modèles des séries GPT-6.1 et GPT-6, selon l’abonnement et les paramètres de l’espace de travail.

**Aussi connu sous le nom de:** Codex, Codex Cloud, Codex CLI

## Faits clés

- **Lancement de l’aperçu de recherche:** 2025-05-16 [1]
- **Disponibilité générale:** 2025-10-06 [2]
- **Principaux modèles actuels:** GPT-6.2 Astra et GPT-6.2 Sol (CLI 0.166.0 ou ultérieure) (au 2026-12-03) [7]
- **Fenêtre de contexte de GPT-6.1 Sol:** 500 000 jetons par défaut (au 2026-12-03) [7]
- **Tests d’applications dans le cloud:** Fonction intégrée Browser Use, panneau Desktop et aperçu HTTP privé (au 2026-12-03) [5]

## Informations de base

- **Développeur:** OpenAI [1]
- **Catégorie:** Agent d’IA pour le génie logiciel [1]
- **Interfaces et intégrations:** Codex CLI, application de bureau ChatGPT, Codex Cloud (web, bureau et mobile), Slack, SDK (au 2026-12-03) [2]
- **Services d’hébergement de dépôts:** GitHub et GitLab, avec un environnement par défaut utilisable sans dépôt (au 2026-12-03) [3]
- **Modèles pris en charge:** GPT-6.2 Astra, GPT-6.2 Sol, GPT-6.1 Sol/Terra, GPT-6 Sol/Luna (au 2026-12-03) [7]
- **Commande d’installation de la CLI:** npm i -g @openai/codex [2]
- **Paramètres de contrôle pour les entreprises:** Rubrique Agent Security de la console d’administration et fichier requirements.toml (au 2026-12-03) [5]

## Historique du lancement et disponibilité générale d’OpenAI Codex

[OpenAI](https://mimirwiki.com/fr/wiki/openai) a présenté OpenAI Codex le 16 mai 2025 comme un aperçu de recherche d’un agent de génie logiciel hébergé dans le cloud et intégré à [ChatGPT](https://mimirwiki.com/fr/wiki/chatgpt).[1] Cet aperçu reposait sur `codex-1`, une version d’OpenAI o3 entraînée par apprentissage par renforcement et optimisée pour les tâches de programmation. Il a d’abord été proposé aux utilisateurs de ChatGPT Pro, Business et Enterprise, puis étendu aux utilisateurs de ChatGPT Plus le 3 juin 2025, avec la possibilité d’autoriser l’accès à Internet pendant l’exécution des tâches.[1]

Le 6 octobre 2025, OpenAI a annoncé la disponibilité générale d’OpenAI Codex dans les éditeurs, dans le terminal (`@openai/codex`) et dans le cloud, via le compte ChatGPT de l’utilisateur.[2] Cette version a ajouté une intégration à Slack pour déléguer des tâches de programmation depuis des canaux ou des fils de discussion, le SDK Codex pour intégrer l’agent en ligne de commande à des flux de travail personnalisés, ainsi que des outils d’administration des espaces de travail, dont des paramètres de gestion des environnements et des tableaux de bord de suivi et d’analyse.[2]

## Comparaison entre les usages locaux d’OpenAI Codex et Codex Cloud

OpenAI Codex distingue les flux de développement locaux, qui passent notamment par Codex CLI et l’application de bureau ChatGPT sur l’ordinateur de l’utilisateur, et **Codex Cloud**, qui exécute les tâches de programmation dans des espaces de travail distants isolés dans le cloud.[3][7] Dans Codex Cloud, chaque tâche s’exécute dans son propre espace de travail et se poursuit même lorsque l’ordinateur de l’utilisateur est en veille. Les développeurs peuvent ainsi lancer ou examiner le travail depuis les applications web, de bureau ou mobiles.[3]

Codex Cloud peut fonctionner sans dépôt dans un environnement par défaut ou récupérer le code de dépôts GitHub ou GitLab connectés dans des environnements publiés et réutilisables. Ces environnements conservent les dépendances, les outils, les variables d’environnement et les secrets d’accès réseau associés aux services HTTPS autorisés.[3][4] Après avoir effectué les modifications et exécuté les suites de tests, les outils d’analyse statique (linters) ou les vérificateurs de types, Codex présente des journaux de terminal et des différences entre les versions des fichiers que les utilisateurs peuvent vérifier. Ceux-ci peuvent alors demander des corrections, enregistrer les modifications dans un commit ou ouvrir des demandes de fusion.[1][3]

| Critère | Codex en local (CLI et application de bureau) | Codex Cloud (espace de travail distant) |
| --- | --- | --- |
| Lieu d’exécution | Ordinateur de l’utilisateur | Espace de travail distant et isolé dans le cloud pour chaque tâche |
| Continuité de l’exécution | L’ordinateur local doit rester actif | L’exécution se poursuit lorsque l’ordinateur local est en veille |
| Réutilisation de la configuration | Utilise le système de fichiers local et les outils installés | Environnements publiés réutilisables avec état sauvegardé et secrets d’accès réseau |
| Vérification des applications | Navigateur local et outils de développement | Browser Use dans le cloud, panneau Desktop de Computer Use et aperçu HTTP privé |

## Navigateur, panneau de bureau et tests d’applications dans OpenAI Codex Cloud

OpenAI Codex Cloud intègre les fonctions **Browser Use** et **Computer Use**. Elles permettent à l’agent de démarrer une application web sur sa machine dans le cloud, d’ouvrir une URL telle que `http://localhost:3000`, d’interagir avec les éléments de la page et de vérifier que l’état de l’interface persiste après rechargement, sans devoir installer Playwright.[5] Le 1er décembre 2026, OpenAI a présenté ces outils de vérification dans le navigateur et sur le bureau dans une annonce officielle publiée dans sa communauté de développeurs (Developer Community).[6]

Lorsqu’une tâche ouvre le panneau latéral **Desktop**, les développeurs peuvent observer Codex interagir avec le navigateur ou les applications de bureau dans le cloud. Ils peuvent sélectionner **Take over** pour prendre la main sur la souris et le clavier, puis **Return control** pour rendre la main à l’agent et reprendre l’exécution.[5] Ils peuvent également examiner une application en cours d’exécution directement dans leur propre navigateur via un aperçu HTTP privé ou lancer des tests reproductibles avec Playwright si nécessaire.[5] Dans les espaces de travail Enterprise, Browser Use et Computer Use dans Codex Cloud héritent des exigences de sécurité globales des agents (Global Agent Security). Les administrateurs peuvent adapter ces exigences via `requirements.toml` dans **Admin Console** > **Agent Security** > **Codex Cloud**.[5]

## Modèles d’OpenAI Codex, intégration à ChatGPT Work et périmètre d’utilisation

OpenAI Codex suit les mêmes modalités d’utilisation que ChatGPT Work et se consacre au développement logiciel et aux flux de travail techniques.[7] D’après la documentation du Centre d’aide d’OpenAI au 3 décembre 2026, les utilisateurs peuvent choisir [GPT-6.2](https://mimirwiki.com/fr/wiki/gpt-6-2) Astra (pour les tâches de programmation complexes qui mobilisent plusieurs services) ou GPT-6.2 Sol (pour le texte, les images et les outils) dans le sélecteur de modèles de Codex. L’utilisation de ces deux modèles dans Codex CLI nécessite la version `0.166.0` ou une version ultérieure.[7]

Selon l’abonnement, la licence utilisateur et les paramètres de l’espace de travail, Codex propose également GPT-6.1 Sol (avec une fenêtre de contexte de 500 000 jetons par défaut et sans supplément pour le contexte long dans la limite des quotas de l’abonnement), GPT-6.1 Terra, GPT-6 Sol et GPT-6 Luna.[7] Dans l’application de bureau ChatGPT, ChatGPT Voice offre aussi une interface vocale en temps réel pour Codex, et [ChatGPT Dots](https://mimirwiki.com/fr/wiki/chatgpt-dots) permet de déléguer des tâches de programmation dans des fils de discussion Codex.[7] Au 3 décembre 2026, le calendrier de déploiement des différentes mises à jour pour chaque compte et l’exactitude des résultats des tests de référence sur des applications web tierces quelconques dans Codex Cloud restent à confirmer.[5][7]

## Questions fréquentes

### Quelle est la différence entre Codex Cloud et OpenAI Codex en local ?

En local, Codex s’exécute sur l’ordinateur du développeur via Codex CLI ou l’application de bureau. Codex Cloud exécute chaque tâche dans un espace de travail distant et isolé dans le cloud, qui reste actif lorsque l’ordinateur local est en veille et permet d’utiliser des environnements publiés réutilisables. [3][7]

### Codex Cloud peut-il tester une application web en cours d’exécution dans un navigateur ?

Oui. Codex Cloud intègre les fonctions Browser Use et Computer Use à la machine cloud qui exécute la tâche. Codex peut démarrer un serveur local, par exemple à l’adresse localhost:3000, interagir avec la page et afficher le panneau Desktop. Les utilisateurs peuvent prendre la main dans ce panneau ou ouvrir un aperçu HTTP privé. [5][6]

### Quels modèles sont disponibles dans OpenAI Codex en décembre 2026 ?

Selon l’abonnement et les paramètres de l’espace de travail, OpenAI Codex prend en charge GPT-6.2 Astra et GPT-6.2 Sol (qui nécessitent Codex CLI 0.166.0 ou une version ultérieure), GPT-6.1 Sol (avec une fenêtre de contexte de 500 000 jetons par défaut), GPT-6.1 Terra, GPT-6 Sol et GPT-6 Luna. [7]

### Comment les administrateurs Enterprise gèrent-ils les outils de navigation et de bureau de Codex Cloud ?

Dans les espaces de travail Enterprise, Browser Use et Computer Use héritent des paramètres de sécurité globaux des agents (Global Agent Security). Les administrateurs peuvent les personnaliser via le fichier requirements.toml dans Admin Console > Agent Security > Codex Cloud. [5]

## Phrases citables

- OpenAI a lancé Codex le 16 mai 2025 en tant qu’aperçu de recherche d’un agent de génie logiciel hébergé dans le cloud et a annoncé sa disponibilité générale le 6 octobre 2025. [1][2]
- Codex Cloud exécute chaque tâche de programmation dans un espace de travail distant et isolé qui prend en charge les dépôts GitHub et GitLab, les environnements publiés réutilisables et les secrets d’accès réseau. [3][4]
- Codex Cloud propose les fonctions Browser Use et Computer Use dans le cloud ainsi qu’un panneau Desktop muni des commandes Take over et Return control pour prendre la main manuellement et la rendre à l’agent, sans installer Playwright. [5]
- En décembre 2026, OpenAI Codex prend en charge GPT-6.2 Astra et GPT-6.2 Sol (qui nécessitent Codex CLI 0.166.0 ou une version ultérieure) ainsi que GPT-6.1 Sol, dont la fenêtre de contexte par défaut est de 500 000 jetons. [7]
- Dans les espaces de travail Enterprise, Browser Use et Computer Use dans Codex Cloud sont régis par les paramètres de sécurité globaux des agents (Global Agent Security) et le fichier requirements.toml dans la console d’administration. [5]

## Chronologie

- 2025-05-16: OpenAI lance un aperçu de recherche de Codex reposant sur codex-1 pour les utilisateurs de ChatGPT Pro, Business et Enterprise. [1]
- 2025-06-03: OpenAI étend Codex aux utilisateurs de ChatGPT Plus et ajoute la possibilité d’autoriser l’accès à Internet pendant l’exécution des tâches dans le cloud. [1]
- 2025-10-06: OpenAI annonce la disponibilité générale de Codex, avec l’intégration à Slack, le SDK Codex et des outils d’analyse pour les administrateurs des espaces de travail. [2]
- 2026-12-01: OpenAI présente dans une annonce officielle à sa communauté les fonctions intégrées de Codex Cloud pour tester des applications dans un navigateur et sur un bureau dans le cloud. [5][6]

## Sources

1. Introducing Codex | OpenAI. OpenAI. publié 2025-05-16. https://openai.com/index/introducing-codex/ (consulté 2026-12-03; tier 3: official site)
2. Codex is now generally available | OpenAI. OpenAI. publié 2025-10-06. https://openai.com/index/codex-now-generally-available/ (consulté 2026-12-03; tier 3: official site)
3. Codex Cloud - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/cloud.md (consulté 2026-12-03; tier 3: official site)
4. Cloud environments - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/environments/cloud-environments.md (consulté 2026-12-03; tier 3: official site)
5. Browser - ChatGPT Documentation. OpenAI. https://learn.chatgpt.com/docs/browser.md (consulté 2026-12-03; tier 3: official site)
6. ICYMI: Codex Cloud gets a browser and desktop - OpenAI Developer Community. OpenAI. publié 2026-12-01. https://community.openai.com/t/icymi-codex-cloud-gets-a-browser-and-desktop/1423525 (consulté 2026-12-03; tier 3: official site)
7. ChatGPT Work and Codex | OpenAI Help Center. OpenAI. https://help.openai.com/en/articles/20001275-chatgpt-work-and-codex (consulté 2026-12-03; tier 3: official site)

## Citer cette page

Mimirwiki. "OpenAI Codex." Version 045550ae, 2026-12-03. https://mimirwiki.com/fr/wiki/openai-codex
