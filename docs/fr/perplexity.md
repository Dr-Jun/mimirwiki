---
title: "Perplexity"
subtitle: "Moteur de réponses fondé sur l'IA et plateforme API multi-fournisseurs pour développeurs, proposant les API Agent, Orchestrator, Search, Context, Monitor, Embeddings et Decisions"
canonical_url: https://mimirwiki.com/fr/wiki/perplexity
language: fr
page_class: entity
revision_sha256: c777db62c6d7cbffcfa47576919411c86c5e257f191f03d25a3a432ca1f63813
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/perplexity.md
  txt: https://mimirwiki.com/fr/wiki/perplexity.txt
  json: https://mimirwiki.com/fr/wiki/perplexity.json
  jsonld: https://mimirwiki.com/fr/wiki/perplexity.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity
  ko: https://mimirwiki.com/ko/wiki/perplexity
  ja: https://mimirwiki.com/ja/wiki/perplexity
  zh: https://mimirwiki.com/zh/wiki/perplexity
  es: https://mimirwiki.com/es/wiki/perplexity
  de: https://mimirwiki.com/de/wiki/perplexity
  pt: https://mimirwiki.com/pt/wiki/perplexity
  ru: https://mimirwiki.com/ru/wiki/perplexity
  it: https://mimirwiki.com/it/wiki/perplexity
  hi: https://mimirwiki.com/hi/wiki/perplexity
  ar: https://mimirwiki.com/ar/wiki/perplexity
---

# Perplexity

> Perplexity exploite un moteur de réponses par IA fondé sur le web et une plateforme de API pour développeurs comprenant sept services : l'API Agent (`POST https://api.perplexity.ai/v1/agent`), l'API Orchestrator, l'API Search (5,00 $ pour 1 000 requêtes standard ou 1,00 $ pour 1 000 requêtes Fast Search, avec jusqu'à 5 requêtes par requête), l'API Context, l'API Monitor (1,00 $ pour 1 000 exécutions ou URL récupérées), l'API Embeddings et l'API Decisions. Après l'arrêt de la prise en charge des anciennes Sonar Chat Completions le 27 septembre 2026, Perplexity a orienté les développeurs vers l'API Agent, compatible avec Open Responses, qui donne un accès unifié aux modèles d'OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI, NVIDIA et Sonar, avec une recherche intégrée sur le web, la finance et les personnes, des bacs à sable de code et des outils MCP.

Perplexity est une plateforme de recherche en intelligence artificielle et de moteur de réponses qui combine l'indexation du web en temps réel avec de grands modèles de langage pour fournir des réponses sourcées, une recherche agentique autonome et des API pour développeurs. Après la fin de la prise en charge des anciennes Sonar Chat Completions le 27 septembre 2026, la plateforme pour développeurs de Perplexity (`docs.perplexity.ai`) s'organise autour de sept services modulaires : l'API Agent multi-fournisseurs, l'API Orchestrator, l'API Search, l'API Context, l'API Monitor, l'API Embeddings et l'API Decisions, ainsi que l'interface en ligne de commande `pplx` et les serveurs officiels du Model Context Protocol (MCP).

**Aussi connu sous le nom de:** Perplexity, Agent API, Orchestrator API, Search API, PerplexityBot, Moteur de réponses

## Faits clés

- **Ensemble des API de la plateforme:** API Agent, API Orchestrator, API Search, API Context, API Monitor, API Embeddings, API Decisions [7]
- **Jalon de fin de vie de Sonar:** 27 septembre 2026 (fin de la prise en charge des Sonar Chat Completions ; les appels synchrones ont été reformulés vers l'API Agent) [5]
- **Capacités de l'API Agent:** Standard Open Responses, 5 niveaux d'effort (de fast à xhigh), routage multi-fournisseurs, bacs à sable, recherche financière et sur les personnes [5]
- **Tarification des API Search et Monitor:** API Search : 5,00 $ / 1 000 requêtes (1,00 $ / 1 000 pour Fast Search, jusqu'à 5 requêtes par requête) ; API Monitor : 1,00 $ / 1 000 exécutions ou URL [4]
- **Robots d'exploration et plages IP publiées:** PerplexityBot/1.0 (21 préfixes IPv4) et Perplexity-User/1.0 (10 préfixes IPv4) ; aucun des deux n'entraîne de modèles de fondation [1]

## Informations de base

- **Nom de la plateforme:** Perplexity (plateforme API Perplexity et moteur de réponses) [7]
- **Point de terminaison principal de l'agent:** POST https://api.perplexity.ai/v1/agent [6]
- **Compatibilité avec les standards d'API:** Standard Open Responses (API Agent) ; formats de requête OpenAI et Anthropic (API Orchestrator) [5]
- **Familles de modèles prises en charge:** Perplexity Sonar, OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI, NVIDIA [5]
- **Préréglages d'effort de l'agent:** fast (par défaut), low, medium, high, xhigh [5]
- **Tarification de l'API Search:** 5,00 $ / 1 000 requêtes (recherche web standard) ; 1,00 $ / 1 000 requêtes (`search_type: "fast"`) [4]
- **Tarification de l'API Monitor:** 0,001 $ par exécution Search réussie (1 $ / 1 000) ; 0,001 $ par URL de page comptabilisée (1 $ / 1 000) [4]
- **Date de fin de vie de Sonar:** 27 septembre 2026 (fin de la prise en charge des Sonar Chat Completions) [5]
- **Intégrations CLI et MCP:** Interface en ligne de commande Perplexity (`pplx`), serveur MCP de l'API Perplexity, serveur MCP de Perplexity Computer, Decider pour Mac [7]
- **Robots d'exploration officiels:** PerplexityBot/1.0 (perplexitybot.json) et Perplexity-User/1.0 (perplexity-user.json) [1]

## Architecture de la plateforme API Perplexity en sept piliers

À la fin de 2026, Perplexity est passée d'un point de terminaison de chat unique enrichi par la recherche à une plateforme modulaire de sept API pour développeurs (`docs.perplexity.ai`), accompagnée de SDK officiels en Python et TypeScript (`perplexity` et `@perplexity-ai/perplexity_ai`), de l'interface en ligne de commande `pplx` (Perplexity CLI), du serveur MCP de l'API Perplexity et du serveur MCP de Perplexity Computer :[5][6][7]

1. **API Agent (`POST https://api.perplexity.ai/v1/agent`)** : interface agentique unifiée et compatible avec Open Responses, multi-fournisseurs, qui exécute une boucle interne de raisonnement et d'appel d'outils et renvoie un tableau `output` typé contenant des éléments `search_results` structurés et des éléments `message` sourcés.[5][6] 2. **API Orchestrator** : passerelle de routage multi-fournisseurs permettant aux développeurs d'appeler les modèles d'Anthropic, d'OpenAI, de Google, de xAI et les modèles à poids ouverts avec une seule clé API Perplexity, au format de requête OpenAI ou Anthropic. Elle prend en charge le routage automatique des modèles (`perplexity/auto`), le basculement en cas de panne d'un déploiement, la conservation du raisonnement d'un tour à l'autre et la mise en cache des prompts.[7] 3. **API Search (`POST /search`)** : API de recherche pure, qui renvoie au format JSON des résultats web classés, avec le texte extrait de chaque page dans le champ `snippet` de chaque résultat, sans faire appel à un modèle de langage génératif et sans frais de jetons.[4][7] 4. **API Context** : extrait du Markdown propre, du HTML, les liens sortants, des passages pertinents par rapport à la requête ainsi que des scores de fraîcheur et de critères à partir d'URL connues.[7] 5. **API Monitor** : exécute des moniteurs de recherche planifiés ou déclenchés par un événement, ainsi que des moniteurs de pages, afin de suivre l'évolution du web dans le temps.[4][7] 6. **API Embeddings** : génère des représentations vectorielles, notamment des Standard Embeddings, des Contextualized Embeddings et des Contextualized Embeddings v2.[4][7] 7. **API Decisions** : produit des estimations de probabilité calibrées pour les charges de travail de prévision et de prise de décision (en complément du client Decider pour Mac).[4][7]

## Passage des Sonar Chat Completions à l'API Agent

Perplexity a officiellement mis fin à la prise en charge de son ancien point de terminaison Sonar Chat Completions (`POST https://api.perplexity.ai/v1/sonar`) le 27 septembre 2026.[5] Pour préserver la compatibilité ascendante des déploiements en production existants, les requêtes Sonar synchrones et en flux continuent de fonctionner, car elles sont automatiquement reformulées côté serveur en requêtes de l'API Agent, modèle par modèle. En revanche, les anciennes requêtes Sonar asynchrones ne sont plus reformulées ni prises en charge et doivent migrer vers le mode arrière-plan de l'API Agent.[5]

Contrairement aux Sonar Chat Completions, qui acceptaient un tableau `messages` limité aux modèles Sonar de Perplexity et renvoyaient un tableau `choices` non typé, l'API Agent accepte une charge utile `input` et respecte la spécification portable Open Responses.[5] Avec une seule clé API Perplexity, les développeurs peuvent choisir des modèles parmi huit familles : les modèles Sonar de Perplexity, OpenAI (par exemple `openai/gpt-5.6-luna`), Anthropic, Google, xAI, Z.AI, Moonshot AI et NVIDIA, avec des chaînes de repli configurables.[4][5]

L'API Agent comprend des préréglages d'`effort` optimisés pour la recherche (`fast`, `low`, `medium`, `high` et `xhigh`) ainsi que des profils versionnés et réutilisables, qui préconfigurent les bornes de boucle, les budgets de jetons et les outils intégrés :[5][7]

- **Recherche comme code et ancrage multi-sources** : recherche web intégrée, récupération d'URL, recherche financière et recherche de personnes.[5]
- **Bac à sable d'exécution de code** : conteneur isolé qui exécute le code généré pour calculer des résultats mathématiques exacts, analyser des données et renvoyer des fichiers générés au sein d'une même requête API.[5][7]
- **MCP et fonctions personnalisées** : prise en charge native des serveurs externes du Model Context Protocol (MCP), en complément des outils de fonctions définis par l'appelant.[5]

## Mécanismes de tarification et de facturation des API Search, Monitor et Agent

Perplexity applique un modèle de facturation à l'usage pour l'ensemble de ses API, sans abonnement mensuel obligatoire.[6] Sur les API Agent et Orchestrator, les coûts en jetons sont facturés de façon transparente aux tarifs publiés par modèle, auxquels s'ajoutent des frais distincts par invocation d'outil ou par durée d'exécution du conteneur. Par exemple, les bacs à sable de code sont facturés par tranche de 20 minutes d'exécution commencée, plus les recherches web SDK effectuées à l'intérieur du bac à sable, tandis que certaines invocations d'outils intégrés sont facturées 1,00 $ pour 1 000 invocations.[4][6]

Pour les charges de travail de recherche et de surveillance, Perplexity facture strictement à l'unité de requête ou d'exécution, sans aucuns frais en jetons :[4]

| Service API | Mode / unité | Prix pour 1 000 unités | Coût par unité et règles de facturation |
| --- | --- | --- | --- |
| API Search | Recherche web standard (`POST /search`) | 5,00 $ / 1 000 requêtes | 0,005 $ par requête réussie ; une seule requête peut regrouper un tableau de jusqu'à 5 requêtes (jusqu'à 20 résultats) et compte pour 1 unité de facturation |
| API Search | Fast Search (`search_type: "fast"`) | 1,00 $ / 1 000 requêtes | 0,001 $ par requête réussie (récupération à plus faible latence ; jusqu'à 5 requêtes par requête comptées pour 1 unité de facturation) |
| API Monitor | Exécution d'un moniteur de recherche | 1,00 $ / 1 000 exécutions | 0,001 $ par exécution de recherche réussie, quel que soit le nombre de recherches ou de résultats dans l'exécution |
| API Monitor | Récupération d'un moniteur de page | 1,00 $ / 1 000 URL | 0,001 $ par URL récupérée et comptabilisée dans une exécution de page réussie |

Sur l'API Search, les requêtes non valides, les requêtes limitées en débit (`429`) et les erreurs en amont ne sont jamais facturées, tandis qu'une réponse HTTP 200 valide est facturée comme une unité, même si la requête ne correspond à aucun résultat.[4] Sur l'API Monitor, les exécutions échouées ou ignorées ne donnent lieu à aucune facturation.[4]

## Robots d'exploration de Perplexity (PerplexityBot et Perplexity-User) et règles WAF

Perplexity collecte et vérifie des informations web à l'aide de deux agents HTTP distincts, dont aucun n'est utilisé pour explorer du contenu destiné à entraîner des modèles de fondation d'IA :[1]

1. **`PerplexityBot`** : robot d'indexation automatisé qui sert à faire apparaître et à relier des sites dans les résultats de recherche de Perplexity.[1] Il respecte les directives de `robots.txt` (les modifications sont prises en compte en environ 24 heures), envoie la chaîne d'agent utilisateur `Mozilla/5.0 (compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot)` et publie sa liste d'adresses IPv4 autorisées à l'adresse `https://www.perplexity.ai/perplexitybot.json`.[1] Selon la mise à jour du flux du `2026-11-18T16:30:18`, `perplexitybot.json` répertorie 21 préfixes IPv4 `/32` : `107.20.236.150/32`, `18.210.92.235/32`, `18.97.1.228/32`, `18.97.9.96/32` à `18.97.9.103/32`, `3.222.232.239/32`, `3.224.62.45/32` et `3.41.218.160/32` à `3.41.218.167/32`.[2] 2. **`Perplexity-User`** : récupérateur d'actions utilisateur en temps réel, déclenché lorsqu'un utilisateur pose à Perplexity une question qui exige de consulter une page web précise pour répondre et citer ses sources.[1] Comme les récupérations sont initiées directement par des requêtes d'utilisateurs, `Perplexity-User` ignore généralement les règles de `robots.txt`. Il s'identifie avec la chaîne `Mozilla/5.0 (compatible; Perplexity-User/1.0; +https://perplexity.ai/perplexity-user)` et publie sa liste d'adresses IPv4 à l'adresse `https://www.perplexity.ai/perplexity-user.json`. Selon la mise à jour du `2026-10-28T16:48:51`, cette liste comprend 10 préfixes IPv4 `/32` : `18.97.43.80/32` à `18.97.43.87/32`, `34.193.163.52/32` et `44.208.221.197/32`.[1][3]

Pour les exploitants de sites utilisant des pare-feux d'applications web (WAF) tels que Cloudflare WAF ou AWS WAF, Perplexity recommande de combiner la recherche de sous-chaîne dans `http.user_agent` avec la vérification de l'adresse IP source par rapport aux points de terminaison JSON en temps réel (`perplexitybot.json` et `perplexity-user.json`) dans une règle `Skip` ou `Allow` de priorité élevée. Perplexity précise que le mode Bot Fight gratuit de Cloudflare ne peut pas être contourné par des règles WAF personnalisées et qu'il peut encore soumettre les robots de Perplexity à un défi s'il reste activé.[1]

## Questions fréquentes

### Qu'est-il advenu de l'API Sonar Chat Completions de Perplexity ?

La prise en charge des Sonar Chat Completions a pris fin le 27 septembre 2026 et a été remplacée par l'API Agent de Perplexity (POST https://api.perplexity.ai/v1/agent). Les requêtes Sonar synchrones et en flux existantes continuent de fonctionner, car Perplexity les reformule automatiquement côté serveur en appels à l'API Agent. En revanche, les requêtes Sonar asynchrones ne sont plus prises en charge et doivent migrer vers le mode arrière-plan de l'API Agent. [5]

### Comment l'API Search de Perplexity est-elle tarifée et facturée ?

L'API Search renvoie au format JSON des résultats web classés, accompagnés d'extraits de texte, sans faire appel à un LLM et sans frais de jetons. La recherche standard coûte 5,00 $ pour 1 000 requêtes `POST /search` réussies (0,005 $ par requête), et Fast Search (`search_type: "fast"`) coûte 1,00 $ pour 1 000 requêtes réussies (0,001 $ par requête). Un seul appel `POST /search` peut contenir un tableau de jusqu'à cinq requêtes et n'est compté que pour une unité de facturation. Les requêtes invalides, limitées en débit ou échouées ne sont pas facturées. [4]

### Quelle est la différence entre l'API Agent et l'API Orchestrator de Perplexity ?

L'API Agent suit la spécification Open Responses et exécute une boucle agentique complète en plusieurs étapes, avec des outils intégrés (recherche web, recherche financière, recherche de personnes, récupération d'URL, bacs à sable d'exécution de code de 20 minutes et serveurs MCP) et des niveaux d'effort préréglés (fast, low, medium, high, xhigh). Elle renvoie une réponse sourcée et des résultats de recherche typés. L'API Orchestrator est une passerelle de modèles multi-fournisseurs qui permet d'appeler les modèles d'Anthropic, d'OpenAI, de Google, de xAI et les modèles à poids ouverts aux formats de requête standard OpenAI ou Anthropic, avec routage `perplexity/auto`, basculement en cas de panne et mise en cache des prompts. [7]

### Quelle est la différence entre PerplexityBot et Perplexity-User dans robots.txt ?

PerplexityBot/1.0 est le robot d'exploration automatisé de Perplexity qui indexe les sites afin qu'ils puissent apparaître dans les résultats de recherche de Perplexity. Il respecte les règles de robots.txt (mises à jour sous 24 heures) et utilise les adresses IP publiées à l'adresse perplexity.ai/perplexitybot.json. Perplexity-User/1.0 récupère des pages précises à la demande lorsqu'un utilisateur pose une question en direct à Perplexity. Comme il agit sur demande directe d'un utilisateur, il ignore généralement robots.txt et utilise les adresses IP publiées à l'adresse perplexity.ai/perplexity-user.json. Aucun des deux robots ne collecte de données pour entraîner des modèles de fondation d'IA. [1]

## Phrases citables

- Perplexity a mis fin à la prise en charge des anciennes Sonar Chat Completions le 27 septembre 2026. Elle reformule automatiquement les appels Sonar synchrones et en flux en requêtes de l'API Agent, et a abandonné les requêtes Sonar asynchrones au profit du mode arrière-plan. [5]
- La plateforme API Perplexity se compose de sept API principales : API Agent, API Orchestrator, API Search, API Context, API Monitor, API Embeddings et API Decisions, ainsi que l'interface `pplx` et les serveurs MCP. [4][7]
- L'API Agent (POST https://api.perplexity.ai/v1/agent) suit la norme Open Responses, propose cinq niveaux d'effort (fast, low, medium, high, xhigh) et route les requêtes vers les modèles Sonar, OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI et NVIDIA, avec recherche intégrée sur le web, la finance et les personnes, bacs à sable de code et intégration MCP. [5][6]
- L'API Search de Perplexity facture 5,00 $ pour 1 000 requêtes standard réussies ou 1,00 $ pour 1 000 requêtes Fast Search, sans frais de jetons, et compte une requête contenant un tableau de jusqu'à cinq requêtes comme une seule unité de facturation. [4]
- Perplexity exploite deux agents web : PerplexityBot/1.0 (21 préfixes IPv4 `/32` publiés au 18 novembre 2026) pour l'indexation des recherches, et Perplexity-User/1.0 (10 préfixes IPv4 `/32` publiés au 28 octobre 2026) pour les récupérations déclenchées par l'utilisateur. Elle affirme qu'aucun des deux n'explore de contenu pour entraîner des modèles de fondation d'IA. [1][2][3]

## Chronologie

- 2026-09-27: Perplexity met fin à la prise en charge officielle des anciennes Sonar Chat Completions et oriente les développeurs vers l'API Agent, fondée sur Open Responses. [5]
- 2026-10-28: Perplexity met à jour le flux de la liste d'adresses IPv4 publiée pour Perplexity-User (perplexity-user.json) avec 10 préfixes `/32`. [3]
- 2026-11-18: Perplexity met à jour le flux de la liste d'adresses IPv4 publiée pour PerplexityBot (perplexitybot.json) avec 21 préfixes `/32`. [2]

## Sources

1. Perplexity Crawlers - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/resources/perplexity-crawlers (consulté 2026-11-23; tier 3: official site)
2. PerplexityBot Published IPv4 Prefixes (perplexitybot.json). Perplexity. publié 2026-11-18. https://www.perplexity.ai/perplexitybot.json (consulté 2026-11-23; tier 3: official site)
3. Perplexity-User Published IPv4 Prefixes (perplexity-user.json). Perplexity. publié 2026-10-28. https://www.perplexity.ai/perplexity-user.json (consulté 2026-11-23; tier 3: official site)
4. Pricing - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/getting-started/pricing (consulté 2026-11-23; tier 3: official site)
5. Migrate from Sonar to the Agent API - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/agent-api/migrate-from-sonar/overview (consulté 2026-11-23; tier 3: official site)
6. Agent API Quickstart - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/agent-api/quickstart (consulté 2026-11-23; tier 3: official site)
7. Perplexity API Documentation Index (llms.txt). Perplexity. https://docs.perplexity.ai/llms.txt (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "Perplexity." Version c777db62, 2026-11-23. https://mimirwiki.com/fr/wiki/perplexity
