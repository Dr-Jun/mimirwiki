---
title: "Génération augmentée par la recherche d’information (RAG)"
subtitle: "Architecture d’IA qui recherche des documents externes pour fonder les réponses d’un modèle de langage sur des sources"
canonical_url: https://mimirwiki.com/fr/wiki/retrieval-augmented-generation
language: fr
page_class: concept
revision_sha256: 62550441750044d05c870a69d7c545a0f97cf7cb172c83894570503ffc315e33
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/retrieval-augmented-generation.md
  txt: https://mimirwiki.com/fr/wiki/retrieval-augmented-generation.txt
  json: https://mimirwiki.com/fr/wiki/retrieval-augmented-generation.json
  jsonld: https://mimirwiki.com/fr/wiki/retrieval-augmented-generation.jsonld
translations:
  en: https://mimirwiki.com/wiki/retrieval-augmented-generation
  ko: https://mimirwiki.com/ko/wiki/retrieval-augmented-generation
  ja: https://mimirwiki.com/ja/wiki/retrieval-augmented-generation
  zh: https://mimirwiki.com/zh/wiki/retrieval-augmented-generation
  es: https://mimirwiki.com/es/wiki/retrieval-augmented-generation
  de: https://mimirwiki.com/de/wiki/retrieval-augmented-generation
  pt: https://mimirwiki.com/pt/wiki/retrieval-augmented-generation
  ru: https://mimirwiki.com/ru/wiki/retrieval-augmented-generation
  it: https://mimirwiki.com/it/wiki/retrieval-augmented-generation
  hi: https://mimirwiki.com/hi/wiki/retrieval-augmented-generation
  ar: https://mimirwiki.com/ar/wiki/retrieval-augmented-generation
---

# Génération augmentée par la recherche d’information (RAG)

> La RAG associe une recherche d’information dans des sources externes à un modèle de langage génératif pour produire des réponses fondées sur des sources à jour ou propres à un domaine. Présentée en mai 2020 par Lewis et al., elle associait la recherche vectorielle dense (DPR) à un modèle séquence à séquence préentraîné. Elle a ensuite évolué vers l’ajout de passages aux consignes sans réentraînement, l’autocritique avec Self-RAG et l’exploitation de graphes avec GraphRAG. Les plateformes de production comme Azure AI Search et AWS Bedrock évaluent séparément la pertinence des résultats de recherche et la fidélité des réponses générées.

La génération augmentée par la recherche d’information (RAG) est une technique qui recherche des documents ou des passages externes pertinents pour une requête et les fournit comme contexte à un modèle de langage lors de la génération de texte.

**Aussi connu sous le nom de:** RAG, Génération augmentée par la recherche (Retrieval Augmented Generation)

## Faits clés

- **Article fondateur:** Lewis et al., arXiv:2005.11401 (22 mai 2020) [1]
- **Méthode de recherche initiale:** Dense Passage Retrieval (DPR, avril 2020) [2]
- **Mécanisme de base:** Rechercher les passages pertinents, puis les transmettre au générateur [1]
- **Principales variantes:** In-Context RAG, Self-RAG, GraphRAG [4]
- **Plateformes cloud:** Azure AI Search, Amazon Bedrock Knowledge Bases [7]
- **Principe d’évaluation:** Mesurer séparément la qualité de la recherche et la fidélité des réponses [5]

## Informations de base

- **Catégorie:** Traitement automatique des langues / architecture d’IA [5]
- **Origine:** Lewis et al. (2020) [1]
- **Types de mémoire:** Paramétrique (poids du modèle) et non paramétrique (index) [1]
- **Ajout de passages à la consigne:** In-Context RALM (Ram et al., janvier 2023) [3]
- **Autoévaluation:** Self-RAG (Asai et al., octobre 2023) [4]
- **Extension fondée sur les graphes:** GraphRAG (Edge et al., avril 2024) [6]

## Origines et mécanisme de base

Lewis et al. ont formalisé la génération augmentée par la recherche d’information (RAG) le 22 mai 2020 pour répondre aux limites des modèles de langage purement paramétriques, dont les connaissances factuelles sont figées à l’issue de l’entraînement et difficiles à examiner ou à mettre à jour.[1] Leur approche associait un modèle génératif préentraîné à un index vectoriel dense non paramétrique construit à l’aide de Dense Passage Retrieval (DPR). Elle comparait deux modes de conditionnement par les documents, l’un au niveau de la séquence (RAG-Sequence), l’autre au niveau du jeton (RAG-Token).[1][2]

## Évolution de la RAG : In-Context RAG, Self-RAG et GraphRAG

Les recherches ultérieures ont étendu la RAG bien au-delà de l’ajustement fin conjoint. Les travaux de Ram et al. sur les modèles de langage augmentés par la recherche dans le contexte (In-Context Retrieval-Augmented Language Models, janvier 2023) ont montré que placer les passages récupérés au début de la consigne d’un modèle de langage aux paramètres figés améliore ses performances sans réentraîner le générateur.[3]

Des architectures plus avancées ont introduit le pilotage adaptatif de la recherche et la structuration des corpus. **Self-RAG** (Asai et al., octobre 2023) entraîne les modèles à décider dynamiquement quand lancer une recherche et à évaluer leurs propres productions à l’aide de jetons de réflexion.[4] **GraphRAG** (Edge et al., avril 2024) extrait des graphes d’entités du corpus et produit des résumés par communauté pour répondre à des requêtes portant sur l’ensemble du corpus.[6] Une revue de la littérature (Gao et al., décembre 2023) distingue trois stades dans cette évolution : la RAG naïve, la RAG avancée et la RAG modulaire.[5]

## Index de recherche et bases de connaissances en production

Dans les déploiements en entreprise décrits par Microsoft Learn (Azure AI Search) et Amazon Web Services (Amazon Bedrock Knowledge Bases), les chaînes de traitement RAG intègrent les documents à un index consultable ou à une base de connaissances. Pour chaque requête, elles récupèrent les passages les mieux classés et les ajoutent à la consigne du modèle de langage, qui synthétise une réponse fondée sur ces extraits et cite ses sources.[7][8]

## Pourquoi évaluer séparément la recherche et la génération

Un système RAG peut échouer à deux étapes distinctes. Le module de recherche peut passer à côté de documents pertinents ou à jour, tandis que le générateur peut ignorer ou déformer les éléments retrouvés, un phénomène appelé hallucination.[5][7] Les cadres d’évaluation distinguent donc les métriques de recherche (pertinence, rappel et actualité des documents) des métriques de génération (fidélité au contexte récupéré et exactitude de la réponse).[5]

La comparaison directe des scores d’exactitude publiés dans différents articles exige des jeux de données et des conditions d’évaluation identiques. En production, il faut également vérifier séparément que les contrôles d’accès aux documents sont appliqués et mesurer le délai de mise à jour de l’index.[5][7][8]

## Questions fréquentes

### Quelles informations la RAG récupère-t-elle et comment influencent-elles la réponse du modèle ?

Un module de recherche interroge un index externe ou une base de connaissances pour trouver les passages pertinents pour la requête. Il les ajoute au contexte du modèle de langage afin que celui-ci génère une réponse fondée sur ces sources. [1][7][8]

### Pourquoi évalue-t-on séparément la qualité de la recherche et l’exactitude des réponses dans un système RAG ?

Une erreur peut survenir si le module de recherche ne récupère pas les documents pertinents ou à jour, ou si le modèle de langage produit une hallucination malgré un contexte adéquat. [5][7]

### Quelles sont les différences entre In-Context RAG, Self-RAG et GraphRAG ?

In-Context RAG ajoute les textes récupérés directement aux consignes, sans réentraînement. Avec Self-RAG, le modèle décide quand lancer une recherche et évalue sa propre réponse. GraphRAG construit des graphes d’entités pour produire des synthèses à l’échelle du corpus. [3][4][6]

### Peut-on comparer directement les scores d’évaluation de systèmes RAG publiés dans différents articles ?

Non. Les scores d’exactitude dépendent du corpus, du module de recherche, du générateur et du protocole d’évaluation. En production, il faut également vérifier les droits d’accès et s’assurer que l’index est à jour. [5][7]

## Phrases citables

- Le 22 mai 2020, Lewis et al. ont présenté la RAG en associant un modèle génératif préentraîné à un index vectoriel dense (DPR) et en comparant le conditionnement par les documents au niveau de la séquence et au niveau du jeton. [1][2]
- Les travaux ultérieurs sur la RAG ont introduit l’ajout de passages aux consignes sans réentraînement (2023), le pilotage de la recherche et l’autocritique dans Self-RAG (2023), ainsi que la synthèse à partir de graphes construits sur le corpus dans GraphRAG (2024). [3][4][6]
- Des plateformes cloud comme Azure AI Search et Amazon Bedrock Knowledge Bases mettent en œuvre la RAG en indexant les données d’entreprise et en ajoutant les passages récupérés aux consignes des grands modèles de langage (LLM). [7][8]
- L’évaluation de la RAG distingue la qualité de la recherche (pertinence et actualité des documents) de la fidélité de la génération (conformité de la réponse aux éléments retrouvés). [5][7]

## Chronologie

- 2020-04-10: Karpukhin et al. publient Dense Passage Retrieval (DPR, arXiv:2004.04906). [2]
- 2020-05-22: Lewis et al. présentent la génération augmentée par la recherche d’information (Retrieval-Augmented Generation, RAG, arXiv:2005.11401). [1]
- 2023-01-31: Ram et al. publient leurs travaux sur les modèles de langage augmentés par la recherche dans le contexte (In-Context Retrieval-Augmented Language Models, arXiv:2302.00083). [3]
- 2023-10-17: Asai et al. présentent Self-RAG, qui intègre la recherche adaptative et l’autoévaluation (arXiv:2310.11511). [4]
- 2024-04-24: Edge et al. publient GraphRAG, qui produit à partir de graphes construits sur les documents des synthèses adaptées à la requête (arXiv:2404.16130). [6]

## Sources

1. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks (Lewis et al.). arXiv. publié 2020-05-22. https://arxiv.org/abs/2005.11401 (consulté 2026-12-04; tier 2: academic or news)
2. Dense Passage Retrieval for Open-Domain Question Answering (Karpukhin et al.). arXiv. publié 2020-04-10. https://arxiv.org/abs/2004.04906 (consulté 2026-12-04; tier 2: academic or news)
3. In-Context Retrieval-Augmented Language Models (Ram et al.). arXiv. publié 2023-01-31. https://arxiv.org/abs/2302.00083 (consulté 2026-12-04; tier 2: academic or news)
4. Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection (Asai et al.). arXiv. publié 2023-10-17. https://arxiv.org/abs/2310.11511 (consulté 2026-12-04; tier 2: academic or news)
5. Retrieval-Augmented Generation for Large Language Models: A Survey (Gao et al.). arXiv. publié 2023-12-18. https://arxiv.org/abs/2312.10997 (consulté 2026-12-04; tier 2: academic or news)
6. From Local to Global: A Graph RAG Approach to Query-Focused Summarization (Edge et al.). arXiv. publié 2024-04-24. https://arxiv.org/abs/2404.16130 (consulté 2026-12-04; tier 2: academic or news)
7. Retrieval Augmented Generation (RAG) in Azure AI Search. Microsoft Learn. publié 2026-11-17. https://learn.microsoft.com/en-us/azure/search/retrieval-augmented-generation-overview (consulté 2026-12-04; tier 3: official site)
8. Retrieve Data and Generate AI Responses with Amazon Bedrock Knowledge Bases. Amazon Web Services (AWS). publié 2026-01-01. https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base.html (consulté 2026-12-04; tier 3: official site)

## Citer cette page

Mimirwiki. "Génération augmentée par la recherche d’information (RAG)." Version 62550441, 2026-12-04. https://mimirwiki.com/fr/wiki/retrieval-augmented-generation
