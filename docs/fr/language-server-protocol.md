---
title: "Language Server Protocol (LSP)"
subtitle: "Protocole ouvert fondé sur JSON-RPC qui normalise la communication entre les éditeurs de code et les serveurs de langage"
canonical_url: https://mimirwiki.com/fr/wiki/language-server-protocol
language: fr
page_class: concept
revision_sha256: 31835f40c5ff6f20adaa77bfdeb2075a46bcd1d4f5ad20bf28629ca7c82a6f5f
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/language-server-protocol.md
  txt: https://mimirwiki.com/fr/wiki/language-server-protocol.txt
  json: https://mimirwiki.com/fr/wiki/language-server-protocol.json
  jsonld: https://mimirwiki.com/fr/wiki/language-server-protocol.jsonld
translations:
  en: https://mimirwiki.com/wiki/language-server-protocol
  ko: https://mimirwiki.com/ko/wiki/language-server-protocol
  ja: https://mimirwiki.com/ja/wiki/language-server-protocol
  zh: https://mimirwiki.com/zh/wiki/language-server-protocol
  es: https://mimirwiki.com/es/wiki/language-server-protocol
  de: https://mimirwiki.com/de/wiki/language-server-protocol
  pt: https://mimirwiki.com/pt/wiki/language-server-protocol
  ru: https://mimirwiki.com/ru/wiki/language-server-protocol
  it: https://mimirwiki.com/it/wiki/language-server-protocol
  hi: https://mimirwiki.com/hi/wiki/language-server-protocol
  ar: https://mimirwiki.com/ar/wiki/language-server-protocol
---

# Language Server Protocol (LSP)

> Le Language Server Protocol (LSP) est un protocole normalisé fondé sur JSON-RPC 2.0, créé en 2016 par Microsoft, Red Hat et Codenvy pour rendre les outils propres aux langages de programmation indépendants des éditeurs de code et des IDE. L’éditeur agit comme client d’un processus d’analyse autonome, le serveur de langage, et négocie avec lui les fonctionnalités à l’initialisation. Un même serveur, comme clangd, peut ainsi servir plusieurs éditeurs. La version 3.18, publiée le 4 juin 2026, est la plus récente de la spécification.

Le Language Server Protocol (LSP) est une norme de communication ouverte qui définit comment les éditeurs de code et les environnements de développement intégrés (IDE) communiquent avec des serveurs de langage distincts pour proposer des fonctions telles que la complétion automatique, l’accès à la définition et la recherche de références.

**Aussi connu sous le nom de:** LSP, Language Server Protocol

## Faits clés

- **Annonce initiale:** 27 juin 2016 (Microsoft, Red Hat, Codenvy) [6]
- **Format des messages:** JSON-RPC 2.0 [5]
- **Dernière version de la spécification:** Version 3.18 (4 juin 2026) [1]
- **Version majeure précédente de la spécification:** Version 3.17.0 (10 mai 2022) [2]
- **Découverte des fonctionnalités:** Négociation des fonctionnalités entre le client et le serveur à l’initialisation [3]
- **Exemple de serveur:** clangd (serveur de langage C et C++ du projet LLVM) [7]

## Informations de base

- **Catégorie:** Protocole pour les outils de développement [1]
- **Créateurs:** Microsoft, Red Hat, Codenvy [6]
- **Mécanisme de communication:** Requêtes, réponses et notifications JSON-RPC 2.0 [5]
- **Dernière version:** 3.18.0 (2026-06-04) [3]
- **Principales opérations:** Complétion, informations au survol, accès à la définition, recherche de références [4]
- **Site officiel:** microsoft.github.io/language-server-protocol [1]

## Objectif et découplage du client et du serveur

Avant le Language Server Protocol (LSP), l’ajout de fonctions avancées telles que la complétion automatique, les diagnostics, l’accès à la définition et la recherche de références à des symboles exigeait de créer une extension spécifique pour chaque combinaison parmi M éditeurs et N langages de programmation.[4][6] Annoncé le 27 juin 2016 par Microsoft, Red Hat et Codenvy, le LSP a ramené ces M × N intégrations à M clients et N serveurs.[6]

Avec le LSP, l’éditeur ou l’environnement de développement intégré (IDE) joue le rôle de client léger. L’analyse syntaxique, la vérification des types et l’analyse sémantique s’exécutent dans un processus distinct, le serveur de langage, qui peut être écrit dans n’importe quel langage.[1][4]

## Messages JSON-RPC 2.0 et négociation des fonctionnalités

Le LSP permet d’échanger des messages structurés selon la spécification JSON-RPC 2.0, notamment des requêtes, des réponses et des notifications unidirectionnelles. Ces messages transitent par des flux, par exemple via les entrées et sorties standard ou des sockets.[3][5]

La prise en charge des fonctionnalités varie selon les éditeurs et les serveurs de langage. Le LSP prévoit donc une négociation lors de l’échange initial `initialize`. Le client déclare les fonctionnalités d’interface et de protocole qu’il prend en charge, puis le serveur indique précisément les fonctions de langage qu’il fournit, comme la complétion, le formatage du code ou les jetons sémantiques.[3][4]

## Évolution de la spécification (de la version 3.17 à la version 3.18)

Microsoft tient à jour la spécification officielle du LSP, accessible publiquement sur GitHub Pages.[1] La version 3.17.0 a été publiée dans le journal des modifications de la spécification le 10 mai 2022 et a servi de référence pendant plusieurs années aux éditeurs et aux serveurs modernes.[2]

Au 4 décembre 2026, le portail officiel du LSP indique que la version 3.18 est la plus récente de la spécification et date la version 3.18.0 du 4 juin 2026 dans son journal des modifications.[1][3] Le site mentionne également les travaux connexes sur le Language Server Index Format (LSIF), destiné à précalculer les informations d’analyse du code.[1]

## Exemples d’implémentation et compatibilité

La documentation de Visual Studio Code décrit une séparation nette entre une extension légère de l’éditeur, qui fait office de client, et un processus indépendant qui exécute le serveur de langage.[4] Le serveur clangd du projet LLVM, largement déployé, fournit à tout éditeur compatible avec le LSP la complétion du code C et C++, les diagnostics de compilation et les références croisées.[7]

Les fonctionnalités du LSP sont facultatives et évoluent au fil des versions. Pour connaître précisément les fonctions prises en charge, il faut donc consulter les notes de version du client de l’éditeur et du serveur de langage concernés. La conformité au protocole, à elle seule, ne suffit pas à les déterminer.[3][4]

## Questions fréquentes

### Pourquoi un même serveur de langage peut-il être utilisé avec plusieurs éditeurs ?

Le LSP normalise les échanges entre un éditeur client et un serveur de langage distinct au moyen de JSON-RPC 2.0. Tout éditeur doté d’un client LSP peut ainsi communiquer avec n’importe quel serveur de langage compatible sans installer d’extension propre à chaque langage. [1][4][5]

### Comment un éditeur et un serveur de langage déterminent-ils les fonctionnalités prises en charge ?

Lors de l’échange d’initialisation, le client et le serveur s’envoient des objets qui déclarent précisément les fonctionnalités du LSP que chacun met en œuvre. [3]

### Quelle est la dernière version de la spécification du LSP ?

Au 4 décembre 2026, le site officiel du LSP de Microsoft indique que la version 3.18 est la plus récente de la spécification et que la version 3.18.0 date du 4 juin 2026. [1][3]

### Quel est un exemple de serveur de langage LSP largement utilisé ?

clangd, qui fait partie du projet LLVM, est un serveur de langage open source largement utilisé. Il fournit des fonctions d’analyse du code C et C++ aux éditeurs compatibles avec le LSP. [7]

## Phrases citables

- Le LSP sépare les éditeurs de code (clients) des processus d’analyse des langages (serveurs), qui communiquent par des messages JSON-RPC 2.0. Un même serveur peut ainsi servir plusieurs éditeurs. [1][4][5]
- Le 27 juin 2016, Microsoft, Red Hat et Codenvy ont annoncé publiquement leur collaboration autour d’un protocole commun, le Language Server Protocol. [6]
- Lors de l’initialisation, les clients et les serveurs LSP déclarent leurs fonctionnalités respectives afin que chacun sache quelles fonctions de langage sont prises en charge. [3][4]
- Le site officiel du LSP indique que la version 3.18 est la plus récente de la spécification. La version 3.18.0, datée du 4 juin 2026, succède à la version 3.17.0, datée du 10 mai 2022. [1][2][3]

## Chronologie

- 2016-06-27: Microsoft, Red Hat et Codenvy annoncent le Language Server Protocol, conçu pour permettre l’utilisation d’outils de langage dans plusieurs éditeurs. [6]
- 2022-05-10: Le journal officiel des modifications consigne la publication de la version 3.17.0 de la spécification du LSP. [2]
- 2026-06-04: La version 3.18.0 de la spécification du LSP est publiée et indiquée comme la version officielle la plus récente. [1][3]

## Sources

1. Official page for Language Server Protocol. Microsoft (GitHub Pages). publié 2026-06-04. https://microsoft.github.io/language-server-protocol/ (consulté 2026-12-04; tier 3: official site)
2. Language Server Protocol Specification - 3.17. Microsoft. publié 2022-05-10. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/ (consulté 2026-12-04; tier 3: official site)
3. Language Server Protocol Specification - 3.18. Microsoft. publié 2026-06-04. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.18/specification/ (consulté 2026-12-04; tier 3: official site)
4. Language Server Extension Guide. Visual Studio Code Documentation. publié 2026-12-02. https://code.visualstudio.com/api/language-extensions/language-server-extension-guide (consulté 2026-12-04; tier 3: official site)
5. JSON-RPC 2.0 Specification. JSON-RPC Working Group. publié 2013-01-04. https://www.jsonrpc.org/specification (consulté 2026-12-04; tier 2: academic or news)
6. A Common Protocol for Languages. Visual Studio Code Blog. publié 2016-06-27. https://code.visualstudio.com/blogs/2016/06/27/common-language-protocol (consulté 2026-12-04; tier 3: official site)
7. clangd - What is clangd?. LLVM Project. publié 2026-01-01. https://clangd.llvm.org/ (consulté 2026-12-04; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Language Server Protocol (LSP)." Version 31835f40, 2026-12-04. https://mimirwiki.com/fr/wiki/language-server-protocol
