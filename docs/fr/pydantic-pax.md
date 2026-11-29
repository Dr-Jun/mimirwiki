---
title: "Pydantic Pax"
subtitle: "Agent de programmation en terminal à architecture modulaire par plugins, construit sur le SDK Pydantic AI Harness en version bêta et lancé par l'équipe Pydantic le 25 novembre 2026"
canonical_url: https://mimirwiki.com/fr/wiki/pydantic-pax
language: fr
page_class: entity
revision_sha256: 1fadc59d43d672de1039c49151c862f2876510e7acea9b536c3420b0399b7e8b
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/pydantic-pax.md
  txt: https://mimirwiki.com/fr/wiki/pydantic-pax.txt
  json: https://mimirwiki.com/fr/wiki/pydantic-pax.json
  jsonld: https://mimirwiki.com/fr/wiki/pydantic-pax.jsonld
translations:
  en: https://mimirwiki.com/wiki/pydantic-pax
  ko: https://mimirwiki.com/ko/wiki/pydantic-pax
  ja: https://mimirwiki.com/ja/wiki/pydantic-pax
  zh: https://mimirwiki.com/zh/wiki/pydantic-pax
  es: https://mimirwiki.com/es/wiki/pydantic-pax
  de: https://mimirwiki.com/de/wiki/pydantic-pax
  pt: https://mimirwiki.com/pt/wiki/pydantic-pax
  ru: https://mimirwiki.com/ru/wiki/pydantic-pax
  it: https://mimirwiki.com/it/wiki/pydantic-pax
  hi: https://mimirwiki.com/hi/wiki/pydantic-pax
  ar: https://mimirwiki.com/ar/wiki/pydantic-pax
---

# Pydantic Pax

> Pydantic Pax (pydantic-ai-pax) est l'agent de programmation en terminal officiel construit sur le SDK Pydantic AI Harness en version bêta, publié par l'équipe Pydantic le 25 novembre 2026. Doté d'une architecture modulaire orientée plugins, il associe un ensemble de capacités Coder par défaut et des outils d'espace de travail en bac à sable à la prise en charge d'agents Pydantic AI personnalisés, de serveurs MCP, du traçage Logfire et de fournisseurs de modèles interchangeables.

Pydantic Pax (distribué sous le nom de paquet Python pydantic-ai-pax) est l'agent de programmation en terminal officiel développé par l'équipe Pydantic au-dessus du SDK Pydantic AI Harness (pydantic-ai-harness), en version bêta, annoncé le 25 novembre 2026. Construit autour d'une interface utilisateur terminal (TUI) modulaire et orientée plugins, Pax charge par défaut un ensemble de capacités Coder pour la modification de fichiers locaux, la recherche, les commandes shell et la gestion de l'espace de travail. Les bacs à sable (sandboxes), les intégrations Model Context Protocol (MCP) et le traçage Logfire sont traités comme des plugins activables ou désactivables. Les développeurs peuvent aussi fournir leurs propres agents Pydantic AI via l'option --agent, changer de fournisseur de modèle pris en charge par Pydantic AI en cours de session, et sauvegarder, reprendre ou bifurquer des sessions de terminal.

**Aussi connu sous le nom de:** Pax, pydantic-ai-pax, Pydantic AI Harness, 파이댄틱 팍스

## Faits clés

- **Date de sortie et statut du SDK:** Annoncé le 25 novembre 2026 ; le SDK Pydantic AI Harness sous-jacent est publié en version bêta (au 2026-11-25) [1]
- **Architecture et bibliothèque de capacités:** Interface terminal orientée plugins, construite sur pydantic-ai-harness (plus de 100 capacités composables) (au 2026-11-25) [3]
- **Contrôles de l'espace de travail et des plugins:** Ensemble Coder (fichiers, grep, shell), bacs à sable locaux ou cloud (par ex. E2B, Modal), MCP et Logfire, activables via /plugins (au 2026-11-25) [2]
- **Prérequis d'installation:** Python 3.11 ou plus récent, via uvx pydantic-ai-pax ou uv tool install pydantic-ai-pax (au 2026-11-28) [7]

## Informations de base

- **Développeur:** Équipe Pydantic [1]
- **Première publication:** 25 novembre 2026 (avec le SDK Pydantic AI Harness en version bêta) [1]
- **Paquets:** pydantic-ai-pax (agent terminal), pydantic-ai-harness (SDK) [5]
- **Version d'exécution requise:** Python 3.11 ou plus récent [7]
- **Modèle d'extensibilité:** Système modulaire /plugins et option --agent pour les agents Pydantic AI personnalisés [2]
- **Bacs à sable et traçage pris en charge:** Bacs à sable locaux et cloud (E2B, Modal), serveurs MCP, Pydantic Logfire [3]

## Fonctionnement de l'exécution dans l'espace de travail et du système de plugins de Pax

Plutôt que d'imposer une boucle de programmation figée, Pax superpose une interface utilisateur terminal au SDK Pydantic AI Harness (pydantic-ai-harness). Ce SDK fournit plus de 100 capacités modulaires, notamment des outils de fichiers et de shell, la mémoire, les sous-agents, les garde-fous, les replis de modèles et les bacs à sable locaux ou cloud tels qu'E2B et Modal.[1][3][4] Dans Pax, chaque sous-système majeur est géré comme un plugin que l'utilisateur peut activer, désactiver ou remplacer à la volée via le menu /plugins.[2][6][7]

| Couche | Composant | Comportement opérationnel |
| --- | --- | --- |
| Espace de travail de programmation par défaut | Ensemble de capacités Coder | Fournit l'édition de fichiers, la recherche avec grep, l'exécution de commandes shell et la gestion du contexte pour les dépôts locaux[4] |
| Système de plugins (/plugins) | Coder, bacs à sable, intégrations MCP, traçage Logfire | Plugins modulaires activables ou désactivables à l'exécution ; désactiver Coder transforme Pax en simple client de chat[2][7] |
| Injection d'agent personnalisé | Option --agent (par ex. module:agent) | Remplace l'agent de programmation par défaut par un agent Pydantic AI propre à l'utilisateur, dans la même interface terminal[1][2] |

## Changement de modèle et gestion des sessions

Comme Pax s'appuie directement sur Pydantic AI, il fonctionne avec tout fournisseur de modèles pris en charge par ce framework. Il permet de changer de modèle en cours de conversation ou de configurer des comptes de secours lorsque des limites de débit sont atteintes.[2] Les sessions de terminal sont sauvegardées automatiquement, afin que les développeurs puissent reprendre un travail antérieur, bifurquer des conversations en arrière-plan, revenir sur des invites ou importer des sessions existantes depuis des outils tels que Claude Code et Codex.[2]

## Installation via uv et note sur le nom de commande sous macOS

Pax nécessite Python 3.11 ou plus récent. Il peut être lancé sans installation permanente avec uvx pydantic-ai-pax, ou installé globalement avec uv tool install pydantic-ai-pax.[5][7] La documentation et les guides pour développeurs signalent que macOS inclut un utilitaire d'archivage intégré sans rapport, situé à /bin/pax. Les utilisateurs de macOS doivent donc appeler pydantic-ai-pax directement ou vérifier l'ordre de priorité dans le PATH.[7]

## Stabilité et exactitude des benchmarks non vérifiées en novembre 2026

Au 28 novembre 2026, le SDK Pydantic AI Harness sous-jacent étant en version bêta, la compatibilité définitive de son API stable et l'exactitude indépendante des benchmarks de programmation réels de Pax n'ont pas encore été vérifiées.[1][6]

## Questions fréquentes

### Comment fonctionnent les espaces de travail et les plugins dans Pydantic Pax ?

Pax s'exécute sur le SDK Pydantic AI Harness et traite ses outils d'espace de travail Coder par défaut (édition de fichiers, grep, shell), ses bacs à sable (tels qu'E2B ou Modal), ses serveurs MCP et son traçage Logfire comme des plugins modulaires, activables depuis le menu /plugins. [2][3][4][7]

### Les développeurs peuvent-ils exécuter leurs propres agents Pydantic AI dans Pax ?

Oui. L'option --agent (par exemple --agent my_module:agent) charge directement un agent Pydantic AI personnalisé dans l'interface terminal de Pax, à la place du plugin Coder par défaut. [1][2]

### Quelle est la relation entre Pax et Pydantic AI Harness ?

Pydantic AI Harness (pydantic-ai-harness) est le SDK bêta de capacités et d'infrastructure d'agents, qui compte plus de 100 briques de base. Pax (pydantic-ai-pax) est l'agent de programmation en terminal officiel construit au-dessus de ce SDK. [1][3][5]

### Comment installer ou lancer Pydantic Pax ?

Avec Python 3.11 ou plus récent et uv, vous pouvez exécuter directement uvx pydantic-ai-pax ou l'installer avec uv tool install pydantic-ai-pax. Sous macOS, utiliser pydantic-ai-pax évite le conflit avec /bin/pax. [7]

## Phrases citables

- Le 25 novembre 2026, l'équipe Pydantic a publié Pax (pydantic-ai-pax), un agent de programmation en terminal construit sur le SDK Pydantic AI Harness (pydantic-ai-harness) en version bêta. [1][5][6]
- Pydantic AI Harness fournit plus de 100 capacités modulaires, dont l'ensemble Coder, la mémoire, les sous-agents, les garde-fous et les bacs à sable locaux ou cloud (E2B, Modal). [3][4]
- Pax gère Coder, les bacs à sable, les intégrations MCP et le traçage Logfire comme des plugins activables ou désactivables à l'exécution via /plugins, et prend en charge les agents Pydantic AI personnalisés via --agent. [1][2][7]
- Au 28 novembre 2026, la compatibilité du SDK stable après la version bêta et les benchmarks indépendants de précision sur des tâches réelles pour Pax restent non vérifiés. [1][6]

## Chronologie

- 2026-11-25: L'équipe Pydantic annonce Pax (pydantic-ai-pax) et publie le SDK Pydantic AI Harness en version bêta. [1][6]

## Sources

1. Pax: the Pydantic AI coding agent for your terminal. Pydantic. publié 2026-11-25. https://pydantic.dev/articles/pax-harness-beta (consulté 2026-11-28; tier 3: official site)
2. Pax Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/pax/ (consulté 2026-11-28; tier 3: official site)
3. Pydantic AI Harness Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/harness/ (consulté 2026-11-28; tier 3: official site)
4. Coder Capability Documentation (pydantic-ai-harness). Pydantic (GitHub). https://github.com/pydantic/pydantic-ai-harness/blob/main/docs/coder.md (consulté 2026-11-28; tier 3: official site)
5. pydantic-ai-harness Package. Python Package Index (PyPI). https://pypi.org/project/pydantic-ai-harness/ (consulté 2026-11-28; tier 2: academic or news)
6. Pydantic releases Pax and seeks AI Harness beta feedback. Data Phoenix. publié 2026-11. https://dataphoenix.info/news/pydantic-pax-harness-launch (consulté 2026-11-28; tier 2: academic or news)
7. How to Use Pax to Run a Plugin-First Coding Agent in Your Terminal. Ourex. publié 2026-11. https://ourex.pro/blog/how-to-use-pax-pydantic-terminal-coding-agent/ (consulté 2026-11-28; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Pydantic Pax." Version 1fadc59d, 2026-11-28. https://mimirwiki.com/fr/wiki/pydantic-pax
