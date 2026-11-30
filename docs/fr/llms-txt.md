---
title: "llms.txt"
subtitle: "Proposition de fichier Markdown qui oriente les agents d’IA vers les principaux contenus d’un site web"
canonical_url: https://mimirwiki.com/fr/wiki/llms-txt
language: fr
page_class: anchor
revision_sha256: 0c0b8ebdcfc5a3efb07b1b2dd0cf063787586f91a7157be84f91997f7194be73
date_modified: 2026-11-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/fr/wiki/llms-txt.md
  txt: https://mimirwiki.com/fr/wiki/llms-txt.txt
  json: https://mimirwiki.com/fr/wiki/llms-txt.json
  jsonld: https://mimirwiki.com/fr/wiki/llms-txt.jsonld
translations:
  en: https://mimirwiki.com/wiki/llms-txt
  ko: https://mimirwiki.com/ko/wiki/llms-txt
  ja: https://mimirwiki.com/ja/wiki/llms-txt
  zh: https://mimirwiki.com/zh/wiki/llms-txt
  es: https://mimirwiki.com/es/wiki/llms-txt
  de: https://mimirwiki.com/de/wiki/llms-txt
  pt: https://mimirwiki.com/pt/wiki/llms-txt
  ru: https://mimirwiki.com/ru/wiki/llms-txt
  it: https://mimirwiki.com/it/wiki/llms-txt
  hi: https://mimirwiki.com/hi/wiki/llms-txt
  ar: https://mimirwiki.com/ar/wiki/llms-txt
---

# llms.txt

> llms.txt est une proposition de convention pour le Web. Le fichier Markdown, généralement accessible à l’adresse /llms.txt, donne aux agents d’IA un bref aperçu d’un site et des liens vers des versions Markdown épurées de ses pages principales. Jeremy Howard a publié la proposition le 3 septembre 2024, puis sa deuxième version en août 2026. La proposition est ouverte aux contributions de la communauté et la publication du fichier est facultative.

llms.txt est une proposition de convention pour le Web selon laquelle un site publie un fichier Markdown nommé llms.txt. Ce fichier donne aux grands modèles de langage et aux agents d’intelligence artificielle un bref aperçu du site et des liens vers des contenus plus détaillés, dans un format adapté aux modèles de langage. Jeremy Howard a publié la proposition le 3 septembre 2024 sur llmstxt.org, puis une deuxième version, appelée v2, en août 2026. Le fichier peut se trouver à la racine du site (/llms.txt) ou sous n’importe quel sous-chemin. Ses sections suivent un ordre fixe que les analyseurs syntaxiques classiques peuvent traiter. Le site llmstxt.org présente llms.txt comme une proposition qui reste ouverte aux contributions de la communauté.

**Aussi connu sous le nom de:** /llms.txt, Le fichier /llms.txt, Proposition llms.txt

## Faits clés

- **Première publication:** 2024-09-03 [1]
- **Version actuelle:** v2 (août 2026) (au 2026-11-21) [2]
- **Auteur:** Jeremy Howard [1]
- **Contenu obligatoire:** Un titre H1 portant le nom du projet ou du site [1]
- **Emplacement:** /llms.txt à la racine du site, ou sous n’importe quel sous-chemin [1]

## Informations de base

- **Type:** Proposition de convention pour le Web définissant un fichier guide en Markdown destiné aux grands modèles de langage (LLM) et aux agents d’IA [1]
- **Auteur:** Jeremy Howard [1]
- **Première publication:** 2024-09-03 [1]
- **Version actuelle:** v2 (août 2026) (au 2026-11-21) [2]
- **Nom du fichier:** llms.txt [1]
- **Emplacement:** Racine du site (/llms.txt) ou n’importe quel sous-chemin, par exemple /docs/llms.txt [1]
- **Format:** Markdown avec un ordre fixe des sections [1]
- **Contenu obligatoire:** Un titre H1 portant le nom du projet ou du site [1]
- **Découverte:** Relations de lien alternate (type text/markdown) et describedby [1]
- **Statut:** Proposition ouverte aux contributions de la communauté [1]
- **Dépôt:** github.com/AnswerDotAI/llms-txt (licence Apache-2.0) [3]
- **Outils de référence:** Paquet Python llms-txt avec la commande llms_txt2ctx [4]

## Qu’est-ce que llms.txt ?

llms.txt est une proposition de fichier [Markdown](https://mimirwiki.com/fr/wiki/markdown) qu’un site web publie pour fournir aux grands modèles de langage (LLM) et aux agents d’IA un guide concis de son contenu.[1] La proposition part du constat que les pages web sont conçues pour des lecteurs humains. Sur une page HTML, les éléments de navigation, les publicités et les scripts entourent l’information. Par ailleurs, la plupart des sites web sont trop volumineux pour tenir dans la fenêtre de contexte d’un modèle.[1] Un fichier llms.txt rassemble donc en un seul endroit une brève présentation, des indications et des liens vers des fichiers Markdown plus détaillés.[1]

La proposition llms.txt comporte deux volets. Le premier est le fichier `llms.txt` lui-même. Le second consiste à fournir une version Markdown épurée de chaque page dont un agent pourrait avoir besoin, à la même adresse que la page d’origine, avec une extension `.md`.[1] Les agents sont censés lire le fichier llms.txt ou y effectuer une recherche, repérer ce dont ils ont besoin, puis suivre les liens pertinents pour ne récupérer les détails qu’à la demande.[1]

Jeremy Howard a publié la proposition llms.txt le 3 septembre 2024, puis un texte révisé, appelé v2, en août 2026.[1][2] La proposition est maintenue dans le dépôt AnswerDotAI/llms-txt sur GitHub sous licence Apache-2.0.[3] Selon la proposition, c’est dans la documentation logicielle que les fichiers llms.txt sont le plus utilisés.[1]

## Format du fichier llms.txt

Un fichier llms.txt est écrit en Markdown et contient les éléments suivants dans un ordre fixe.[1]

- Une marque d’ordre des octets (BOM) facultative
- Un titre H1 portant le nom du projet ou du site, seul élément obligatoire
- Un bloc de citation contenant un bref résumé du projet
- Zéro ou plusieurs sections Markdown de tout type, à l’exception des titres, contenant des informations plus détaillées
- Zéro ou plusieurs sections introduites par un titre H2, chacune contenant une liste de liens vers des informations complémentaires

Chaque entrée d’une liste de liens dans llms.txt est un lien Markdown de la forme `[name](url)`, éventuellement suivi de deux-points et de remarques sur le fichier lié.[1] Une section intitulée Optional contient des liens secondaires qu’un agent peut ignorer lorsqu’il a besoin d’un contexte plus court. Dans la v2, il s’agit d’une simple convention, car les outils qui attribuaient à cette section un comportement particulier ne font plus partie de la proposition.[1][2]

La proposition privilégie Markdown par rapport à un format structuré comme XML, car les fichiers sont destinés à être lus par des modèles de langage et des agents. Leur structure fixe permet aussi de les traiter avec des analyseurs syntaxiques classiques et des expressions régulières.[1]

## Emplacement et découverte de llms.txt

Un fichier llms.txt peut être placé à la racine d’un site web, à l’adresse `/llms.txt`, ou sous n’importe quel sous-chemin, par exemple `/docs/llms.txt`. Un fichier couvre les URL situées sous son chemin. Lorsque plusieurs fichiers s’appliquent, les agents sont censés utiliser le plus spécifique.[1] La première version de la proposition autorisait les sous-chemins sans en préciser la portée. La v2 a ajouté cette règle.[2]

Pour chaque page, la proposition llms.txt demande une version Markdown à la même adresse, soit en ajoutant `.md` (`page.html.md`), soit en remplaçant l’extension (`page.md`). Pour les URL sans nom de fichier, on utilise `index.html.md` ou `index.md`.[1] La première version ne prévoyait que l’ajout de l’extension.[2]

La version 2 a ajouté un mécanisme de découverte fondé sur des relations de lien normalisées. Un lien portant les attributs `rel="alternate"` et `type="text/markdown"` pointe vers la version Markdown d’une page. La relation `rel="describedby"` pointe vers le fichier llms.txt qui couvre cette page. Les deux relations peuvent être déclarées dans des éléments HTML `link` ou dans un en-tête HTTP `Link`.[1][2] Les types de relation `alternate` et `describedby` figurent dans le registre des relations de lien de l’IANA.[9] La proposition écarte le préfixe `/.well-known/` défini par la RFC 8615, car ces URI n’existent qu’à la racine de l’origine, alors que de nombreux auteurs ne contrôlent qu’un chemin sur un hôte partagé.[1][8]

## Différences entre llms.txt, robots.txt et sitemap.xml

llms.txt et [robots.txt](https://mimirwiki.com/fr/wiki/robots-txt) ont des fonctions différentes. Le protocole d’exclusion des robots (Robots Exclusion Protocol), publié par l’IETF en septembre 2022 sous la référence RFC 9309, permet aux responsables de services de définir les conditions dans lesquelles les robots d’exploration peuvent accéder à leur contenu.[7] La proposition llms.txt laisse le contrôle des accès à robots.txt et présente le contenu du fichier llms.txt comme une source d’information à consulter à la demande, lorsqu’un agent doit se renseigner sur un sujet pour aider un utilisateur.[1]

llms.txt se distingue également d’un [plan de site (sitemap)](https://mimirwiki.com/fr/wiki/sitemaps), qui recense toutes les pages indexables d’un site destinées aux lecteurs humains. La proposition donne trois raisons pour lesquelles un plan de site ne peut pas remplacer llms.txt. Il omet souvent les versions des pages adaptées aux modèles de langage, il ne contient pas d’URL de sites externes, et les documents qu’il recense dépassent généralement, pris ensemble, la capacité d’une fenêtre de contexte.[1] La proposition décrit llms.txt comme un aperçu fondé sur une sélection de contenus.[1]

L’auteur indiquait s’attendre à ce que llms.txt soit surtout utile pour l’inférence, c’est-à-dire au moment où le modèle répond à une question, plutôt que pour son entraînement. Le texte de la v2 indique que le fichier a été utilisé de cette manière.[1]

## Adoption et outils de llms.txt

Le texte de la v2 de la proposition llms.txt, rédigé par son auteur, indique que des milliers de sites publient un fichier llms.txt et qu’OpenAI, Anthropic et l’API Gemini de Google en publient un pour leur documentation destinée aux développeurs.[1] Il cite Mintlify, GitBook, Yoast SEO, AIOSEO et Wix parmi les plateformes et extensions capables de générer automatiquement ce fichier.[1]

La documentation de Mintlify indique que la plateforme héberge un fichier llms.txt à la racine de chaque projet de documentation et génère également un fichier nommé `llms-full.txt`.[10] Le nom `llms-full.txt` vient de plateformes de ce type et ne figure pas dans la proposition publiée sur llmstxt.org.[1][10] Le site de documentation du [Model Context Protocol](https://mimirwiki.com/fr/wiki/model-context-protocol) en offre un exemple public en mettant à disposition un index de ses pages à l’adresse `modelcontextprotocol.io/llms.txt`.[11]

Le site llmstxt.org présente le paquet Python `llms-txt`, qui comprend un outil en ligne de commande nommé `llms_txt2ctx`. Cet outil analyse un fichier llms.txt et génère à partir de celui-ci un fichier de contexte au format XML.[4] La première version de la proposition décrivait cet outil. Dans la v2, l’enrichissement du contexte ne fait plus partie de la proposition elle-même.[2]

## Statut et limites de llms.txt

llms.txt est une proposition. Le site llmstxt.org présente la spécification comme ouverte aux contributions de la communauté et en tient à jour une présentation informelle dans un dépôt public sur GitHub.[1] La documentation de Lighthouse pour Chrome, mise à jour le 5 mai 2026, qualifie llms.txt de convention émergente. Comme la publication du fichier est facultative, Lighthouse considère que son audit llms.txt ne s’applique pas lorsqu’un site renvoie une réponse 404 pour ce fichier. Il ne signale la page qu’en cas d’erreur du serveur lors de la récupération du fichier.[5]

La publication d’un fichier llms.txt est facultative pour les fonctionnalités de recherche avec IA de Google. La documentation de Google Search Central, mise à jour le 10 décembre 2025, indique que les responsables de sites n’ont pas besoin de créer de nouveaux fichiers lisibles par machine ni de fichiers texte destinés à l’IA pour que leur site figure dans les aperçus IA (AI Overviews) ou le mode IA (AI Mode).[6]

llms.txt ne remplace pas les autres conventions du Web. Il ne définit pas les autorisations des robots d’exploration, qui relèvent de robots.txt, et ne fournit pas l’index exhaustif des pages que fournit un plan de site.[1][7] La proposition précise qu’un fichier llms.txt peut renvoyer au balisage de données structurées utilisé sur un site pour aider les modèles à l’interpréter dans son contexte.[1]

## Questions fréquentes

### Qu’est-ce que llms.txt ?

llms.txt est une proposition de fichier Markdown qu’un site web publie pour donner aux agents d’IA un bref aperçu du site et des liens vers des contenus plus détaillés. Jeremy Howard a publié la proposition le 3 septembre 2024. [1]

### Où place-t-on un fichier llms.txt ?

À la racine du site, à l’adresse /llms.txt, ou sous n’importe quel sous-chemin, par exemple /docs/llms.txt. Un fichier couvre les URL situées sous son chemin. Lorsque plusieurs fichiers s’appliquent, le plus spécifique prévaut. [1]

### llms.txt est-il une norme officielle du Web ?

Le site llmstxt.org présente llms.txt comme une proposition ouverte aux contributions de la communauté. La documentation de Lighthouse pour Chrome, mise à jour le 5 mai 2026, le qualifie de convention émergente et précise que le fichier est facultatif. [1][5]

### En quoi llms.txt diffère-t-il de robots.txt ?

robots.txt, défini dans la RFC 9309, indique aux robots d’exploration dans quelles conditions ils peuvent accéder à un site. llms.txt ne fixe pas d’autorisations. Il présente une sélection de contenus qu’un agent peut consulter à la demande pour repérer les informations principales du site. [1][7]

### Google exige-t-il llms.txt pour les aperçus IA ou le mode IA ?

Non. La documentation de Google Search Central, mise à jour le 10 décembre 2025, indique qu’aucun nouveau fichier lisible par machine ni fichier texte destiné à l’IA n’est nécessaire pour figurer dans ces fonctionnalités. [6]

### Qu’est-ce qui a changé dans la v2 de llms.txt ?

Publiée en août 2026, la version 2 a ajouté la découverte au moyen des relations de lien alternate et describedby, autorisé deux formes d’URL pour les versions Markdown des pages, défini la portée des fichiers placés sous un sous-chemin et retiré de la proposition les outils d’enrichissement du contexte. [2]

## Phrases citables

- Jeremy Howard a publié la proposition llms.txt le 3 septembre 2024. [1]
- La version 2 de la proposition llms.txt a été publiée en août 2026. [2]
- Le seul élément obligatoire d’un fichier llms.txt est un titre H1 portant le nom du projet ou du site. [1]
- Un fichier llms.txt peut être placé à la racine d’un site web ou sous n’importe quel sous-chemin. Il couvre les URL situées sous son chemin. [1]
- La version 2 de la proposition llms.txt recommande les relations de lien alternate, avec le type text/markdown, et describedby pour la découverte. [1]
- La documentation de Lighthouse pour Chrome, mise à jour le 5 mai 2026, indique que la publication d’un fichier llms.txt est facultative. [5]
- La documentation de Google Search Central indique qu’aucun nouveau fichier lisible par machine ni fichier texte destiné à l’IA n’est nécessaire pour figurer dans les aperçus IA (AI Overviews) ou le mode IA (AI Mode). [6]
- La proposition llms.txt est maintenue dans le dépôt AnswerDotAI/llms-txt sur GitHub sous licence Apache-2.0. [3]

## Chronologie

- 2024-09-03: Jeremy Howard publie la proposition llms.txt. [1]
- 2026-08: Publication de la version 2 de la proposition llms.txt. [2]

## Sources

1. The /llms.txt file, v2 – llms-txt. llmstxt.org. publié 2024-09-03. https://llmstxt.org/ (consulté 2026-11-21; tier 3: official site)
2. Changes – llms-txt. llmstxt.org. publié 2026-08. https://llmstxt.org/changes.html (consulté 2026-11-21; tier 3: official site)
3. GitHub - AnswerDotAI/llms-txt: The /llms.txt file, helping language models use your website. AnswerDotAI (GitHub). https://github.com/AnswerDotAI/llms-txt (consulté 2026-11-21; tier 3: official site)
4. Python module & CLI – llms-txt. llmstxt.org. https://llmstxt.org/intro.html (consulté 2026-11-21; tier 3: official site)
5. llms.txt | Lighthouse | Chrome for Developers. Google (Chrome for Developers). publié 2026-05-05. https://developer.chrome.com/docs/lighthouse/agentic-browsing/llms-txt (consulté 2026-11-21; tier 3: official site)
6. AI Features and Your Website | Google Search Central | Documentation | Google for Developers. Google Search Central. publié 2025-12-10. https://developers.google.com/search/docs/appearance/ai-features (consulté 2026-11-21; tier 3: official site)
7. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). publié 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (consulté 2026-11-21; tier 1: government or public registry)
8. RFC 8615: Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). publié 2019-05. https://www.rfc-editor.org/rfc/rfc8615.txt (consulté 2026-11-21; tier 1: government or public registry)
9. Link Relations. Internet Assigned Numbers Authority (IANA). publié 2026-06-12. https://www.iana.org/assignments/link-relations/link-relations.xhtml (consulté 2026-11-21; tier 1: government or public registry)
10. llms.txt - Mintlify. Mintlify. https://www.mintlify.com/docs/ai/llmstxt (consulté 2026-11-21; tier 3: official site)
11. Model Context Protocol (llms.txt documentation index). Model Context Protocol project. https://modelcontextprotocol.io/llms.txt (consulté 2026-11-21; tier 3: official site)

## Citer cette page

Mimirwiki. "llms.txt." Version 0c0b8ebd, 2026-11-21. https://mimirwiki.com/fr/wiki/llms-txt
