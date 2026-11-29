---
title: "Google Antigravity CLI"
subtitle: "Interface en ligne de commande de Google (`agy`) permettant de déléguer des tâches de développement logiciel à des agents de programmation à l’aide de Skills et de MCP"
canonical_url: https://mimirwiki.com/fr/wiki/google-antigravity-cli
language: fr
page_class: entity
revision_sha256: 43b8effdd577520c04a79a66d848efb1faf6cd5db3d0926aedf53768121b37f0
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/google-antigravity-cli.md
  txt: https://mimirwiki.com/fr/wiki/google-antigravity-cli.txt
  json: https://mimirwiki.com/fr/wiki/google-antigravity-cli.json
  jsonld: https://mimirwiki.com/fr/wiki/google-antigravity-cli.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity-cli
  ko: https://mimirwiki.com/ko/wiki/google-antigravity-cli
  ja: https://mimirwiki.com/ja/wiki/google-antigravity-cli
  zh: https://mimirwiki.com/zh/wiki/google-antigravity-cli
  es: https://mimirwiki.com/es/wiki/google-antigravity-cli
  de: https://mimirwiki.com/de/wiki/google-antigravity-cli
  pt: https://mimirwiki.com/pt/wiki/google-antigravity-cli
  ru: https://mimirwiki.com/ru/wiki/google-antigravity-cli
  it: https://mimirwiki.com/it/wiki/google-antigravity-cli
  hi: https://mimirwiki.com/hi/wiki/google-antigravity-cli
  ar: https://mimirwiki.com/ar/wiki/google-antigravity-cli
---

# Google Antigravity CLI

> Antigravity CLI fait partie de l’écosystème de développement Google Antigravity, qui comprend aussi des intégrations à Google Cloud. Elle prend en charge les tâches de programmation depuis un terminal, les Skills personnalisés et les processus de travail des agents guidés par des spécifications. Le 26 novembre 2026, un utilisateur a signalé dans le ticket GitHub nº 1890 une consommation de quota Gemini environ quatre fois plus élevée avec `agy acp --agent` en v1.5.17 qu’en v1.5.16. Un mainteneur a expliqué que les agents personnalisés étaient soumis à un taux de déduction plus élevé. Aucun multiplicateur fixe commun à tous les comptes et modèles n’a été publié.

Google Antigravity CLI (`agy`) est l’interface en ligne de commande de la plateforme d’agents de programmation Antigravity de Google. Elle permet aux développeurs d’exécuter des processus de développement logiciel structurés, d’utiliser des Skills réutilisables et de recourir à des intégrations fondées sur le Model Context Protocol (MCP), directement depuis un terminal.

**Aussi connu sous le nom de:** Antigravity CLI, agy CLI, google-antigravity/antigravity-cli

## Faits clés

- **Développeur et écosystème:** Google (plateforme Google Antigravity et Google Cloud Codelabs) (au 2026-11-29) [7]
- **Exécutable et dépôt:** `agy` (`github.com/google-antigravity/antigravity-cli`) (au 2026-11-29) [1]
- **Fonctionnalités principales:** Agents de programmation utilisables depuis un terminal, Skills réutilisables, développement guidé par les spécifications et outils Model Context Protocol (MCP) (au 2026-11-29) [5]
- **Discussion sur les quotas en novembre 2026:** Ticket GitHub nº 1890 (ouvert le 26 novembre 2026), qui compare la consommation de quota des agents personnalisés entre les versions 1.5.17 et 1.5.16 (au 2026-11-29) [1]

## Informations de base

- **Nom du produit:** Google Antigravity CLI (`agy`) [1]
- **Développeur:** Google [7]
- **Catégorie:** Interface en ligne de commande pour agents de programmation fondés sur l’IA [2]
- **Extensibilité:** Antigravity Skills, Model Context Protocol (MCP), agents personnalisés [4]
- **Site officiel:** antigravity.google [7]

## Présentation et rôle dans la plateforme Google Antigravity

**Google Antigravity CLI** (`agy`) est l’interface en ligne de commande de **Google Antigravity** (`antigravity.google`), une plateforme de développement fondée sur des agents. Elle permet aux développeurs de déléguer des tâches de programmation, de débogage et d’autres opérations liées à leurs projets à des agents d’IA sans quitter le terminal [2][3][7].

Google publie plusieurs **Google Codelabs** officiels consacrés à la prise en main de l’interface en ligne de commande (*Accelerating Development with Antigravity CLI* et *Hands-on with Antigravity CLI*) ainsi qu’aux premiers pas sur Google Cloud (*Get Started with Antigravity on Google Cloud*) [2][3][6].

## Skills, intégration de MCP et développement guidé par les spécifications

Les Codelabs de Google présentent trois principes d’architecture pour organiser le travail avec Antigravity CLI [4][5]: - **Antigravity Skills** : ensembles d’instructions réutilisables que les équipes rédigent pour que les agents appliquent les mêmes procédures, conventions et étapes de vérification d’un dépôt à l’autre [4]. - **Model Context Protocol (MCP)** : connexions structurées qui permettent aux agents utilisés depuis un terminal d’interagir avec des outils de développement externes et des sources d’informations contextuelles [5]. - **Développement guidé par les spécifications (Spec-Driven Development)** : processus en plusieurs étapes exécutés depuis le terminal, qui combinent des spécifications, des Skills et des outils MCP pour rendre l’exécution par les agents prévisible [5].

## Discussion de novembre 2026 sur la consommation de quota des agents personnalisés (ticket nº 1890)

Le **26 novembre 2026**, un développeur a ouvert le **ticket GitHub nº 1890** dans le dépôt `google-antigravity/antigravity-cli`, sous le titre `[Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16` [1].

Dans le fil de discussion du dépôt officiel, un mainteneur du projet a expliqué que les agents personnalisés lancés avec `--agent` étaient configurés avec un taux de déduction du quota plus élevé que celui appliqué à l’exécution des agents par défaut [1]. Le facteur d’environ **quatre** correspond à l’écart observé par un utilisateur entre les versions `1.5.17` et `1.5.16` dans ses propres conditions de test. Aucun multiplicateur universel applicable à tous les comptes et modèles n’a été officiellement publié [1].

## Portée de la politique de quotas et détails non confirmés

Au 29 novembre 2026, la réponse du mainteneur dans le ticket GitHub nº 1890 confirme que l’utilisation d’agents personnalisés est soumise à un taux de déduction plus élevé. Aucun document officiel public ne précise de multiplicateur fixe commun à tous les comptes et modèles, de limites exactes pour chaque niveau de service, ni de calendrier de révision du mode de calcul des quotas pour les agents personnalisés [1].

## Questions fréquentes

### Qu’est-ce que Google Antigravity CLI ?

Google Antigravity CLI (commande `agy`) est l’interface en ligne de commande de Google qui permet de déléguer des tâches de développement logiciel aux agents de programmation Antigravity depuis un terminal. Elle prend en charge les Skills réutilisables, les outils MCP et les processus de travail sur Google Cloud. [2][4][5][6][7]

### Comment le quota est-il décompté pour les agents par défaut et les agents personnalisés dans Antigravity CLI ?

Dans le ticket GitHub nº 1890, ouvert le 26 novembre 2026, un mainteneur du dépôt a expliqué que les agents personnalisés étaient soumis à un taux de déduction du quota supérieur à celui des agents par défaut. Cette réponse faisait suite au signalement d’un utilisateur qui avait observé une consommation de quota Gemini environ quatre fois plus élevée en v1.5.17 qu’en v1.5.16. [1]

### Le facteur quatre est-il un multiplicateur officiel fixe pour tous les utilisateurs d’Antigravity CLI ?

Non. Ce chiffre provient d’un signalement de bogue dans lequel un utilisateur compare les versions 1.5.17 et 1.5.16 dans ses propres conditions de test. Aucun multiplicateur fixe commun à tous les comptes et modèles n’a été officiellement publié. [1]

### Quels tutoriels officiels permettent d’apprendre à utiliser Antigravity CLI ?

Google Codelabs propose des tutoriels officiels sur les bases d’Antigravity CLI, son utilisation pratique dans un terminal, la création d’Antigravity Skills, les processus guidés par les spécifications avec Skills et MCP, et les premiers pas sur Google Cloud. [2][3][4][5][6]

## Phrases citables

- Google Antigravity CLI (`agy`) est l’outil de Google qui permet d’utiliser des agents de programmation depuis un terminal. Il est documenté dans les Google Codelabs officiels et sur antigravity.google. [2][3][6][7]
- Antigravity CLI permet de créer des Skills réutilisables et d’exécuter des processus de travail d’agents guidés par des spécifications et intégrant des outils Model Context Protocol (MCP). [4][5]
- Le 26 novembre 2026, le ticket GitHub nº 1890 du dépôt google-antigravity/antigravity-cli a signalé que `agy acp --agent <custom-agent>` consommait environ quatre fois plus de quota Gemini par jeton en v1.5.17 qu’en v1.5.16. [1]
- Dans le ticket nº 1890, un mainteneur a indiqué que les agents personnalisés étaient soumis à un taux de déduction du quota plus élevé. L’existence d’un multiplicateur fixe commun à tous les comptes et modèles reste à confirmer. [1]

## Chronologie

- 2026-11-26: Le ticket GitHub nº 1890 est ouvert dans le dépôt google-antigravity/antigravity-cli pour signaler que les agents personnalisés (`agy acp --agent`) consomment davantage de quota Gemini en v1.5.17 qu’en v1.5.16. [1]

## Sources

1. [Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 (Issue #1890). GitHub (google-antigravity/antigravity-cli). publié 2026-11-26. https://github.com/google-antigravity/antigravity-cli/issues/1890 (consulté 2026-11-29; tier 3: official site)
2. Accelerating Development with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/genai-for-dev-antigravity-cli (consulté 2026-11-29; tier 3: official site)
3. Hands-on with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/antigravity-cli-hands-on (consulté 2026-11-29; tier 3: official site)
4. Authoring Google Antigravity Skills. Google Codelabs. https://codelabs.developers.google.com/getting-started-with-antigravity-skills (consulté 2026-11-29; tier 3: official site)
5. Spec-Driven Development with Antigravity CLI - Structured Agent Workflows with Skills and MCP. Google Codelabs. https://codelabs.developers.google.com/sdd-agy-cli (consulté 2026-11-29; tier 3: official site)
6. Get Started with Antigravity on Google Cloud. Google Codelabs. https://codelabs.developers.google.com/get-started-with-antigravity-on-google-cloud (consulté 2026-11-29; tier 3: official site)
7. Google Antigravity. Google. https://antigravity.google/ (consulté 2026-11-29; tier 3: official site)

## Citer cette page

Mimirwiki. "Google Antigravity CLI." Version 43b8effd, 2026-11-29. https://mimirwiki.com/fr/wiki/google-antigravity-cli
