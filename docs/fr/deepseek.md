---
title: "DeepSeek"
subtitle: "Laboratoire chinois de recherche en intelligence artificielle qui développe les modèles de fondation DeepSeek-V4, DeepSeek-R1 et DeepSeek-V3"
canonical_url: https://mimirwiki.com/fr/wiki/deepseek
language: fr
page_class: entity
revision_sha256: d67d17ebac08340f1d768166d537c7ce415d90cbc8287e565edf4414c7764fc4
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/deepseek.md
  txt: https://mimirwiki.com/fr/wiki/deepseek.txt
  json: https://mimirwiki.com/fr/wiki/deepseek.json
  jsonld: https://mimirwiki.com/fr/wiki/deepseek.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek
  ko: https://mimirwiki.com/ko/wiki/deepseek
  ja: https://mimirwiki.com/ja/wiki/deepseek
  zh: https://mimirwiki.com/zh/wiki/deepseek
  es: https://mimirwiki.com/es/wiki/deepseek
  de: https://mimirwiki.com/de/wiki/deepseek
  pt: https://mimirwiki.com/pt/wiki/deepseek
  ru: https://mimirwiki.com/ru/wiki/deepseek
  it: https://mimirwiki.com/it/wiki/deepseek
  hi: https://mimirwiki.com/hi/wiki/deepseek
  ar: https://mimirwiki.com/ar/wiki/deepseek
---

# DeepSeek

> En novembre 2026, l'API de DeepSeek propose deux modèles dotés d'une fenêtre de contexte de 1M et d'une sortie maximale de 384K : deepseek-flash (DeepSeek-V4.1-Flash-1017) et deepseek-v4-pro (DeepSeek-V4-Pro-0813). Les tarifs en heures creuses sont la moitié des tarifs en heures de pointe, et les API de recherche, de récupération de pages, d'OCR et de traitement de la parole sont proposées séparément. Depuis le 18 novembre 2026 à 12h00 (heure de Pékin), les appels d'outils de recherche et de récupération web côté serveur effectués lors d'un appel au modèle ne sont plus facturés. Parmi les modèles antérieurs figurent DeepSeek-V3 (671 Md de paramètres au total, dont 37 Md activés) et le modèle de raisonnement DeepSeek-R1.

DeepSeek est une entreprise chinoise d'intelligence artificielle dont les services sont fournis par Hangzhou DeepSeek Artificial Intelligence Co., Ltd., société dont le siège social est situé en Chine. Elle développe de grands modèles de langage fondés sur les architectures Multi-head Latent Attention (MLA) et DeepSeekMoE, notamment DeepSeek-V2, DeepSeek-V3, le modèle de raisonnement entraîné par apprentissage par renforcement DeepSeek-R1, et la série DeepSeek-V4 proposée via son API.

**Aussi connu sous le nom de:** Hangzhou DeepSeek Artificial Intelligence Co., Ltd., 深度求索

## Faits clés

- **Entités juridiques:** Hangzhou DeepSeek Artificial Intelligence Co., Ltd. [7]
- **Modèles de production actuels:** deepseek-flash (DeepSeek-V4.1-Flash-1017) et deepseek-v4-pro (DeepSeek-V4-Pro-0813) (au 2026-11-25) [1]
- **Contexte et sortie maximale:** Fenêtre de contexte de 1 M de jetons ; jusqu'à 384 K jetons de sortie maximum (au 2026-11-25) [1]
- **Jalon des modèles de raisonnement à poids ouverts:** DeepSeek-R1 (licence MIT, janvier 2025) et DeepSeek-V3 (MoE 671 Md/37 Md, décembre 2024) [4]

## Informations de base

- **Dénomination officielle:** Hangzhou DeepSeek Artificial Intelligence Co., Ltd. [7]
- **Siège social:** Chine [7]
- **Architectures principales:** Multi-head Latent Attention (MLA), DeepSeekMoE, Multi-Token Prediction (MTP) [5]
- **Modèles API phares (nov. 2026):** DeepSeek-V4.1-Flash-1017 (deepseek-flash), DeepSeek-V4-Pro-0813 (deepseek-v4-pro) [1]
- **Contexte et sortie de l'API:** Longueur de contexte de 1M / sortie maximale de 384K [1]
- **Limites de requêtes simultanées de l'API:** 2 500 requêtes simultanées (deepseek-flash) ; 500 requêtes simultanées (deepseek-v4-pro) [2]
- **API multimodales et d'outils:** API de recherche, API de récupération, analyse de fichiers et OCR, reconnaissance vocale (ASR), synthèse vocale (TTS) [1]
- **Licence open source (R1):** Licence MIT (poids et code de DeepSeek-R1 et des modèles distillés) [4]

## Présentation de l'entreprise et fondements architecturaux

Les services de DeepSeek sont fournis par Hangzhou DeepSeek Artificial Intelligence Co., Ltd. [7]. La société a publié des rapports techniques sur ses architectures de modèles et a diffusé des modèles à mélange d'experts (Mixture-of-Experts, MoE) ainsi que des modèles de raisonnement [4][5][6].

Les modèles de DeepSeek reposent sur deux architectures introduites avec **DeepSeek-V2** (mai 2024, 236 Md de paramètres au total dont 21 Md activés par jeton) et adoptées dans **DeepSeek-V3** (décembre 2024, 671 Md de paramètres au total dont 37 Md activés par jeton) [5][6] : - **Multi-head Latent Attention (MLA)** : compresse le cache clé-valeur (KV) dans un vecteur latent afin de rendre l'inférence plus efficace [5][6]. - **DeepSeekMoE** : utilise un calcul parcimonieux avec des experts routés et des experts partagés. DeepSeek-V3 ajoute une stratégie sans perte auxiliaire pour l'équilibrage de charge ainsi qu'un objectif d'entraînement de prédiction multi-jetons (Multi-Token Prediction, MTP) [5][6]. DeepSeek-V3 a été pré-entraîné sur 14,8 billions de jetons avec un entraînement en précision mixte FP8, et son rapport technique indique que l'entraînement complet a nécessité 2,788 millions d'heures GPU H800 [5].

## DeepSeek-R1 et apprentissage par renforcement pour le raisonnement

L'article sur DeepSeek-R1, soumis à arXiv le 22 janvier 2025, décrit **DeepSeek-R1** et **DeepSeek-R1-Zero**. Il rapporte que les capacités de raisonnement des grands modèles de langage peuvent être stimulées par un apprentissage par renforcement pur (RL), sans trajectoires de raisonnement annotées par des humains, et que des comportements tels que l'auto-réflexion et la vérification sont apparus pendant l'entraînement [4].

`DeepSeek-R1-Zero` a été entraîné avec l'optimisation de politique relative par groupe (Group Relative Policy Optimization, GRPO), sans phase de réglage fin supervisé préalable au RL. En raison de sa faible lisibilité et du mélange de langues qu'il produisait, `DeepSeek-R1` a suivi un pipeline en plusieurs étapes combinant des données de chaîne de pensée de démarrage à froid, un échantillonnage par rejet, du RL et un réglage fin supervisé [4]. L'article rapporte des performances comparables à OpenAI-o1-1217 sur les tâches mathématiques, et qu'OpenAI-o1-1217 surpasse DeepSeek-R1 sur les tâches de programmation orientées ingénierie [4]. DeepSeek a également rendu publics six modèles distillés, de 1,5 Md à 70 Md de paramètres, basés sur les modèles Qwen et Llama [4].

## Série DeepSeek-V4, tarification et plateforme pour développeurs (2026)

L'API de DeepSeek (`api.deepseek.com`) a ajouté DeepSeek-V4-Pro et DeepSeek-V4-Flash le 24 avril 2026 [3]. En novembre 2026, la page tarifaire liste deux modèles, chacun avec une **fenêtre de contexte de 1M** et une **sortie maximale de 384K** [1] :

| Nom du modèle | Version du modèle | Entrée, cache atteint (heures de pointe / heures creuses) | Entrée, cache non atteint (heures de pointe / heures creuses) | Sortie (heures de pointe / heures creuses) | Limite de requêtes simultanées |
| --- | --- | --- | --- | --- | --- |
| `deepseek-flash` | `DeepSeek-V4.1-Flash-1017` | $0.006 / $0.003 | $0.30 / $0.15 | $1.20 / $0.60 | 2,500 |
| `deepseek-v4-pro` | `DeepSeek-V4-Pro-0813` | $0.044 / $0.022 | $1.32 / $0.66 | $3.96 / $1.98 | 500 |

Les prix sont exprimés par million de jetons [1][2]. Les tarifs en heures creuses sont la moitié des tarifs en heures de pointe. Les heures de pointe sont de 01:00 à 04:00 et de 06:00 à 10:00 UTC, du lundi au vendredi, hors jours fériés chinois [1]. Les deux modèles prennent en charge les modes de réflexion (thinking) et sans réflexion, la sortie JSON, les appels d'outils, l'API Responses et une API au format Anthropic. La vision est prise en charge par `deepseek-flash` mais pas par `deepseek-v4-pro` [1]. Les anciens noms de modèles `deepseek-v4-flash` et `deepseek-v4-flash-vision-exp` sont servis par DeepSeek-V4.1-Flash-1017 [1].

Selon le journal des modifications, la version finale (GA) de DeepSeek-V4-Pro a été déployée le 13 août 2026, DeepSeek-V4.1-Flash a été publié le 10 septembre 2026, puis mis à niveau vers DeepSeek-V4.1-Flash-1017 le 17 octobre 2026 [3].

## Recherche web intégrée, API utilitaires et gouvernance des débits

Le 13 novembre 2026, DeepSeek a ouvert aux développeurs la recherche web, la saisie de fichiers, la lecture d'URL et les fonctions de sécurité des modèles pour le modèle `deepseek-flash`, dans ses API Messages, Responses et Chat Completions. Elle a aussi proposé les API Search et Fetch, OCR, ASR et TTS en tant qu'API autonomes [3]. La page tarifaire indique les prix suivants [1] : - **API Search (texte)** : 0,75 $ pour 1 000 requêtes réussies [1]. - **API Fetch** : 0,75 $ pour 1 000 requêtes réussies [1]. - **Analyse de fichiers et API OCR** : 0,225 $ pour 1 000 pages [1]. - **Reconnaissance vocale (ASR)** : prix catalogue de 0,116 $ par heure d'audio, prix promotionnel limité dans le temps de 0,058 $ [1]. - **Synthèse vocale (TTS)** : prix catalogue de 0,45 $ pour 10 000 caractères, prix promotionnel limité dans le temps de 0,225 $ [1].

À partir du 18 novembre 2026 à 12h00 (heure de Pékin, UTC+8), les appels d'outils de recherche et de récupération web côté serveur déclenchés lors de l'appel à un modèle ne sont plus facturés. Les résultats renvoyés sont ajoutés au contexte du modèle et facturés comme une consommation de jetons du modèle [1].

Les limites de requêtes simultanées sont calculées au niveau du compte : 2 500 pour `deepseek-flash` et 500 pour `deepseek-v4-pro`. Les requêtes au-delà de la limite reçoivent un code d'erreur HTTP 429 [2]. Les développeurs peuvent transmettre un paramètre `user_id`, que DeepSeek utilise pour l'isolation de la sécurité des contenus, l'isolation du KVCache et l'isolation de l'ordonnancement. Pour les utilisateurs ordinaires de l'API, toutes les valeurs de `user_id` sont cumulées pour la limite de requêtes simultanées. Pour les comptes disposant de quotas de simultanéité augmentés, chaque `user_id` est également limité à 2 500 pour `deepseek-flash` et 500 pour `deepseek-v4-pro` [2].

## Gouvernance des données et politique de confidentialité

Selon la politique de confidentialité de DeepSeek (dernière mise à jour le 10 février 2026), les services sont fournis et contrôlés par Hangzhou DeepSeek Artificial Intelligence Co., Ltd., dont le siège social est en Chine [7]. La politique indique que DeepSeek collecte, traite et stocke les données personnelles en **République populaire de Chine** [7]. Elle prévoit un droit de refuser l'utilisation des données personnelles pour l'entraînement de ses modèles ou l'optimisation de ses technologies [7]. Elle ne couvre pas les données personnelles collectées auprès des utilisateurs finaux des applications que les développeurs créent sur la plateforme ouverte de DeepSeek ; elle précise que le développeur qui exploite l'application est le responsable du traitement de ces données [7]. DeepSeek a également rendu publics des modèles DeepSeek-R1 distillés [4].

## Questions fréquentes

### Quels sont les principaux modèles de l'API de DeepSeek en novembre 2026 ?

L'API de DeepSeek propose deux modèles : deepseek-flash (version du modèle DeepSeek-V4.1-Flash-1017) et deepseek-v4-pro (version du modèle DeepSeek-V4-Pro-0813). Tous deux disposent d'une fenêtre de contexte de 1M et d'une sortie maximale de 384K. [1][3]

### Comment fonctionne la tarification de l'API de DeepSeek en heures de pointe et en heures creuses ?

Les tarifs en heures creuses sont la moitié des tarifs en heures de pointe. Les heures de pointe sont de 01:00 à 04:00 et de 06:00 à 10:00 UTC, du lundi au vendredi, hors jours fériés chinois ; toutes les autres heures sont des heures creuses. Par exemple, pour deepseek-flash, l'entrée dont le cache n'est pas atteint coûte 0,30 $ par million de jetons en heures de pointe et 0,15 $ en heures creuses, et la sortie coûte 1,20 $ en heures de pointe et 0,60 $ en heures creuses. [1]

### Comment fonctionnent les limites de débit de l'API de DeepSeek et les contrôles de simultanéité par user_id ?

Les limites de simultanéité sont calculées au niveau du compte : 2 500 pour deepseek-flash et 500 pour deepseek-v4-pro. Les requêtes au-delà de la limite reçoivent un code d'erreur HTTP 429. Pour les utilisateurs ordinaires de l'API, toutes les valeurs de user_id sont cumulées pour la limite. Pour les comptes disposant de quotas de simultanéité augmentés, chaque user_id est également limité à 2 500 pour deepseek-flash et 500 pour deepseek-v4-pro. [2]

### Quelles innovations architecturales ont rendu DeepSeek-V3 et DeepSeek-R1 remarquables ?

DeepSeek-V3 (671 Md de paramètres au total, 37 Md actifs par jeton) combinait Multi-head Latent Attention (MLA), pour une mise en cache KV peu coûteuse en mémoire, un routeur DeepSeekMoE sans perte auxiliaire et un entraînement en FP8. DeepSeek-R1 a ensuite appliqué un apprentissage par renforcement pur à grande échelle (GRPO) et un entraînement en plusieurs étapes avec démarrage à froid, afin d'atteindre des performances de raisonnement de pointe sous licence MIT ouverte. [4][5]

### Où DeepSeek stocke-t-elle les données envoyées à son application web hébergée et à son API ?

La politique de confidentialité de DeepSeek indique qu'elle collecte, traite et stocke les données personnelles en République populaire de Chine, et que les services sont fournis et contrôlés par Hangzhou DeepSeek Artificial Intelligence Co., Ltd. La politique ne couvre pas les utilisateurs finaux des applications que les développeurs créent sur la plateforme ouverte de DeepSeek. [4][7]

## Phrases citables

- Les points de terminaison de production de DeepSeek, deepseek-flash (DeepSeek-V4.1-Flash-1017) et deepseek-v4-pro (DeepSeek-V4-Pro-0813), prennent tous deux en charge une fenêtre de contexte de 1 M de jetons et jusqu'à 384 K jetons de sortie. [1][3]
- Les tarifs en heures creuses de l'API de DeepSeek sont la moitié de ses tarifs en heures de pointe ; les heures de pointe sont de 01:00 à 04:00 et de 06:00 à 10:00 UTC, du lundi au vendredi, hors jours fériés chinois. [1]
- Les limites de simultanéité de l'API au niveau du compte sont de 2 500 pour deepseek-flash et de 500 pour deepseek-v4-pro ; pour les comptes disposant de quotas augmentés, les mêmes limites s'appliquent également à chaque user_id. [2]
- Depuis le 18 novembre 2026 à 12h00 (heure de Pékin), les appels d'outils de recherche et de récupération web côté serveur déclenchés lors de l'appel à un modèle DeepSeek ne sont plus facturés ; les résultats renvoyés sont facturés comme une consommation de jetons du modèle. [1]
- DeepSeek-V3 est un modèle à mélange d'experts de 671 Md de paramètres, dont 37 Md actifs par jeton, entraîné sur 14,8 billions de jetons, et DeepSeek-R1 a été publié sous licence MIT en janvier 2025. [4][5]

## Chronologie

- 2024-05: DeepSeek publie le rapport technique de DeepSeek-V2, qui présente Multi-head Latent Attention (MLA) et une architecture MoE de 236 Md de paramètres (21 Md actifs). [6]
- 2024-12: DeepSeek publie DeepSeek-V3, un modèle à mélange d'experts de 671 Md de paramètres (37 Md actifs), pré-entraîné sur 14,8 billions de jetons en précision FP8. [5]
- 2025-01: DeepSeek publie DeepSeek-R1, DeepSeek-R1-Zero et six modèles de raisonnement distillés sous licence open source MIT. [4]
- 2026-08-13: La version finale (GA) de DeepSeek-V4-Pro est déployée sur l'application, le web et l'API sous le nom de modèle deepseek-v4-pro. [1][3]
- 2026-10-17: DeepSeek V4.1 Flash est mis à niveau vers DeepSeek-V4.1-Flash-1017, servi sous le nom de modèle deepseek-flash. [1][3]
- 2026-11-18: À partir de 12h00 (heure de Pékin), les appels d'outils de recherche et de récupération web côté serveur déclenchés lors de l'appel à un modèle ne sont plus facturés. [1]

## Sources

1. DeepSeek API Models & Pricing (deepseek-flash, deepseek-v4-pro, Search, Fetch, OCR, Speech). DeepSeek Platform Documentation. https://api-docs.deepseek.com/quick_start/pricing (consulté 2026-11-25; tier 3: official site)
2. DeepSeek API Rate Limits and Concurrency Controls (user_id Isolation). DeepSeek Platform Documentation. https://api-docs.deepseek.com/quick_start/rate_limit (consulté 2026-11-25; tier 3: official site)
3. DeepSeek API Change Log and Release Notes (2025-2026). DeepSeek Platform Documentation. publié 2026-11-13. https://api-docs.deepseek.com/updates (consulté 2026-11-25; tier 3: official site)
4. DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning (arXiv:2501.12948). DeepSeek-AI / arXiv. publié 2025-01-22. https://arxiv.org/abs/2501.12948 (consulté 2026-11-23; tier 2: academic or news)
5. DeepSeek-V3 Technical Report (arXiv:2412.19437). DeepSeek-AI / arXiv. publié 2024-12-27. https://arxiv.org/abs/2412.19437 (consulté 2026-11-23; tier 2: academic or news)
6. DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model (arXiv:2405.04434). DeepSeek-AI / arXiv. publié 2024-05-07. https://arxiv.org/abs/2405.04434 (consulté 2026-11-23; tier 2: academic or news)
7. DeepSeek Privacy Policy. Hangzhou DeepSeek Artificial Intelligence Co., Ltd.. https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html (consulté 2026-11-25; tier 3: official site)

## Citer cette page

Mimirwiki. "DeepSeek." Version d67d17eb, 2026-11-25. https://mimirwiki.com/fr/wiki/deepseek
