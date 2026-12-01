---
title: "Bel-0"
subtitle: "Version de recherche préliminaire de Belfort Labs qui exécute le modèle Llama 3.1 8B Instruct de Meta sur des entrées chiffrées au moyen du chiffrement entièrement homomorphe"
canonical_url: https://mimirwiki.com/fr/wiki/bel-0
language: fr
page_class: entity
revision_sha256: 6d4fd1beeeb08599d300f5e47975ea7a68da38c056e8c072e50aa941d23da115
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/bel-0.md
  txt: https://mimirwiki.com/fr/wiki/bel-0.txt
  json: https://mimirwiki.com/fr/wiki/bel-0.json
  jsonld: https://mimirwiki.com/fr/wiki/bel-0.jsonld
translations:
  en: https://mimirwiki.com/wiki/bel-0
  ko: https://mimirwiki.com/ko/wiki/bel-0
  ja: https://mimirwiki.com/ja/wiki/bel-0
  zh: https://mimirwiki.com/zh/wiki/bel-0
  es: https://mimirwiki.com/es/wiki/bel-0
  de: https://mimirwiki.com/de/wiki/bel-0
  pt: https://mimirwiki.com/pt/wiki/bel-0
  ru: https://mimirwiki.com/ru/wiki/bel-0
  it: https://mimirwiki.com/it/wiki/bel-0
  hi: https://mimirwiki.com/hi/wiki/bel-0
  ar: https://mimirwiki.com/ar/wiki/bel-0
---

# Bel-0

> Bel-0 est une version de recherche préliminaire publiée par Belfort Labs le 30 novembre 2026. Elle exécute Llama 3.1 8B Instruct de Meta sur des entrées chiffrées par chiffrement entièrement homomorphe (FHE), avec un niveau de sécurité de 128 bits. Sur huit GPU NVIDIA B200, Belfort a mesuré un délai de 4,8 s avant le premier jeton et une vitesse de décodage de 1,7 jeton/s. La version est limitée à 128 jetons par requête et à 513 jetons au total, utilise une clé secrète commune (données de test uniquement) et ne fournit aucune preuve de l’exactitude du calcul.

Bel-0 est une version de recherche préliminaire rendue publique par Belfort Labs le 30 novembre 2026. Elle exécute le grand modèle de langage Llama 3.1 8B Instruct de Meta directement sur des requêtes chiffrées au moyen du chiffrement entièrement homomorphe (FHE). Le client chiffre la requête avant de l’envoyer, le serveur effectue l’inférence du transformeur sur les données chiffrées sans accéder à la requête, aux activations ni à la réponse, puis le client déchiffre les jetons renvoyés. Comme cette version publique utilise une seule clé secrète commune à tous les utilisateurs et traite une seule requête à la fois, avec une limite de 128 jetons pour la requête et de 513 jetons au total, Belfort précise qu’elle est strictement réservée aux données de test.

**Aussi connu sous le nom de:** Belfort Bel-0, Bel-Zero

## Faits clés

- **Développeur et publication:** Belfort Labs (version de recherche préliminaire publique, 30 novembre 2026) [1]
- **Modèle de langage de base:** Llama 3.1 8B Instruct de Meta (publié le 23 juillet 2024) [2]
- **Schéma de chiffrement:** Chiffrement entièrement homomorphe (FHE), sécurité de 128 bits [4]
- **Vitesse annoncée (huit GPU B200):** 4,8 s avant le premier jeton et 1,7 jeton/s au décodage, selon les mesures de Belfort (au 2026-11-30) [4]
- **Limites de la version préliminaire:** Une requête à la fois, 128 jetons par requête et 513 au total au maximum, clé commune (au 2026-11-30) [5]

## Informations de base

- **Développeur:** Belfort Labs [1]
- **Date de publication:** 30 novembre 2026 (version de recherche préliminaire) [1]
- **Modèle de base:** Llama 3.1 8B Instruct de Meta [7]
- **Cryptographie:** Chiffrement entièrement homomorphe (FHE), sécurité de 128 bits [4]
- **Matériel de test:** Huit GPU NVIDIA B200 [4]
- **Gestion des clés (version préliminaire):** Clé secrète unique et commune (données de test uniquement, environ 45 Go de clés d’évaluation par clé secrète) [5]

## Architecture d’inférence chiffrée de Bel-0 par FHE

Bel-0 applique au modèle Llama 3.1 8B Instruct de Meta le chiffrement entièrement homomorphe (FHE), une famille de techniques cryptographiques étudiée par le projet Privacy-Enhancing Cryptography du NIST qui permet d’effectuer des calculs directement sur des données chiffrées sans les déchiffrer.[2][6][7] Dans l’architecture client-serveur de Bel-0 (figure 6 du rapport technique de Belfort), le client chiffre la requête localement. Le serveur effectue le traitement initial de la requête (*prefill*) et la génération des jetons sur les données chiffrées au moyen du transformeur, sans accéder à la requête en clair, aux activations intermédiaires ni à la sortie. Le client déchiffre ensuite la réponse finale.[2][3]

Belfort précise que le FHE préserve la confidentialité des données vis-à-vis du serveur distant. Les métadonnées habituelles des services infonuagiques, comme l’heure des requêtes, l’adresse réseau et la taille des données transmises, restent visibles pour le serveur. Les utilisateurs doivent aussi faire confiance au logiciel client, qui détient la clé et les données en clair avant le chiffrement.[5]

## Performances, précision et hypothèses de coût annoncées par Belfort Labs

Selon les mesures effectuées par Belfort Labs côté serveur, sur **huit GPU NVIDIA B200** et à un **niveau de sécurité de 128 bits**, Bel-0 a produit le premier jeton chiffré en **4,8 secondes** (phase de *prefill*), puis généré la suite de la réponse à **1,7 jeton par seconde** (environ 590 ms par jeton, soit environ une minute pour une réponse de 100 jetons).[4] Ces chiffres sont propres à la configuration à huit GPU B200 et s’expriment en jetons, qui constituent une unité distincte du mot.[4]

Belfort a indiqué que les résultats de l’inférence chiffrée de Bel-0 étaient très proches de ceux de Llama 3.1 8B exécuté en clair. Le jeton suivant sélectionné différait dans 0,028 % des cas testés (les scores bruts, ou *logits*, différaient d’au plus 0,015).[4] Pour la comparaison des coûts (figure 9), Belfort a estimé un rendement pouvant atteindre **2 800 jetons par dollar** dans une configuration multi-utilisateur où plusieurs utilisateurs se partageraient un GPU B200. Cette configuration est prévue pour une mise en production en 2027, tandis que la version préliminaire traite une seule requête à la fois.[4][5]

## Limites de la version publique de Bel-0 et garanties de sécurité

La documentation de Belfort Labs sur les limites du système et l’article de WIRED du 30 novembre 2026 soulignent quatre restrictions strictes de la version préliminaire publique de Bel-0 :[5][8] - **Une seule requête à la fois et plafonds de jetons** : la version préliminaire traite une seule requête à la fois. En raison de l’augmentation de la mémoire GPU occupée par le cache chiffré de clés et de valeurs (cache KV), elle limite la requête à **128 jetons** et le contexte combiné, entrée et sortie comprises, à **513 jetons**. Elle ne conserve pas l’historique des conversations.[5] - **Clé secrète commune** : tous les utilisateurs de la version publique partagent une seule clé secrète, dont la graine de génération est publiée en annexe, afin d’éviter de stocker environ 45 Go de clés d’évaluation par utilisateur. Quiconque obtient des données chiffrées par cette version peut les déchiffrer. Elle est donc réservée aux données de test non sensibles.[5] - **Confidentialité sans preuve de calcul** : Bel-0 garantit la confidentialité des données vis-à-vis du serveur, qui ne peut lire ni la requête ni la réponse. La version préliminaire ne fournit aucune preuve cryptographique que le serveur a exécuté fidèlement le calcul demandé.[5]

## Périmètre de Bel-0 et éléments restant à confirmer

Les mesures techniques et les limites de la version préliminaire présentées dans cet article sur Bel-0 proviennent du billet de blog et du rapport de recherche de Belfort Labs du 30 novembre 2026, de la page du NIST consacrée au FHE, de la fiche du modèle Llama 3.1 8B Instruct de Meta et de l’article de WIRED vérifié le 1er décembre 2026.[1][2][3][4][5][6][7][8] Plusieurs éléments restent sans confirmation indépendante : les déploiements multi-utilisateurs avec des clés propres à chaque utilisateur, la reproduction des mesures de performance par des tiers indépendants, les tarifs commerciaux et les dates de lancement, la prise en charge des conversations à plusieurs tours avec un contexte long, et l’affirmation de Belfort selon laquelle Bel-0 est le premier grand modèle de langage chiffré de bout en bout.[4][5]

## Questions fréquentes

### Qu’est-ce que Bel-0 et quel modèle de base utilise-t-il ?

Bel-0 est une version de recherche préliminaire rendue publique le 30 novembre 2026 par Belfort Labs. Elle exécute le modèle Llama 3.1 8B Instruct de Meta directement sur des requêtes chiffrées au moyen du chiffrement entièrement homomorphe (FHE), avec un niveau de sécurité de 128 bits. [1][2][4]

### Peut-on saisir des données sensibles, personnelles ou d’entreprise, dans la version publique de Bel-0 ?

Non. Belfort indique explicitement que tous les utilisateurs de la version publique partagent une seule clé secrète dont la graine de génération est publiée. Quiconque obtient les données chiffrées peut donc les déchiffrer. Cette version est réservée aux données de test. [2][5]

### Quelle est la vitesse de Bel-0 selon les mesures publiées par Belfort ?

Sur huit GPU NVIDIA B200 et à un niveau de sécurité de 128 bits, Belfort a mesuré un délai de 4,8 secondes avant le premier jeton et une vitesse de décodage de 1,7 jeton par seconde, soit environ une minute pour 100 jetons. Le jeton suivant sélectionné différait de celui de Llama 3.1 8B exécuté en clair dans 0,028 % des cas. [4]

### Bel-0 prouve-t-il que le serveur a exécuté fidèlement le modèle ?

Non. Belfort distingue la confidentialité de la vérifiabilité. Le serveur ne peut lire ni la requête ni la réponse, et la version préliminaire actuelle ne fournit aucune preuve cryptographique qu’il a exécuté exactement le calcul demandé. [5]

## Phrases citables

- Le 30 novembre 2026, Belfort Labs a publié Bel-0, une version de recherche préliminaire qui exécute Llama 3.1 8B Instruct de Meta sur des entrées chiffrées au moyen du chiffrement entièrement homomorphe (FHE), avec un niveau de sécurité de 128 bits. [1][2][4]
- Sur huit GPU NVIDIA B200, Belfort a mesuré pour Bel-0 un délai de 4,8 secondes avant le premier jeton et une vitesse de décodage de 1,7 jeton par seconde. [4]
- La version préliminaire publique de Bel-0 traite une seule requête à la fois, limite les requêtes à 128 jetons et le contexte total à 513 jetons, et ne conserve pas l’historique des conversations. [5]
- Tous les utilisateurs de la version préliminaire publique de Bel-0 partagent une seule clé secrète, ce qui évite de stocker environ 45 Go de clés d’évaluation par utilisateur. Cette version est strictement réservée aux données de test et ne fournit aucune preuve de l’exactitude du calcul. [5]

## Chronologie

- 2024-07-23: Meta publie Llama 3.1 8B Instruct, qui servira ensuite de modèle de base à Bel-0. [7]
- 2026-11-30: Belfort Labs lance la version de recherche préliminaire publique de Bel-0, qui exécute un grand modèle de langage sur des données chiffrées par FHE, et publie ses résultats de performance et ses limites. [1][4][5][8]

## Sources

1. Bel-0 never sees your prompt. It still knows the answer.. Belfort Labs. publié 2026-11-30. https://belfortlabs.com/blog/bel-0 (consulté 2026-12-01; tier 3: official site)
2. Introduction and key takeaways - Introducing Bel-0. Belfort Labs. publié 2026-11-30. https://bel.belfortlabs.com/about/introduction (consulté 2026-12-01; tier 3: official site)
3. How Bel-0 works - Introducing Bel-0. Belfort Labs. publié 2026-11-30. https://bel.belfortlabs.com/about/how-bel-0-works (consulté 2026-12-01; tier 3: official site)
4. Results: what Bel-0 achieves today - Introducing Bel-0. Belfort Labs. publié 2026-11-30. https://bel.belfortlabs.com/about/results (consulté 2026-12-01; tier 3: official site)
5. Current limitations: where Bel-0 falls short today - Introducing Bel-0. Belfort Labs. publié 2026-11-30. https://bel.belfortlabs.com/about/limitations (consulté 2026-12-01; tier 3: official site)
6. Privacy-Enhancing Cryptography: Fully Homomorphic Encryption (FHE). National Institute of Standards and Technology (NIST). https://csrc.nist.gov/Projects/pec/fhe (consulté 2026-12-01; tier 1: government or public registry)
7. meta-llama/Llama-3.1-8B-Instruct Model Card. Meta (Hugging Face). publié 2024-07-23. https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct (consulté 2026-12-01; tier 3: official site)
8. An Actual End-to-End Encrypted AI Chatbot Has Arrived - Sort Of. WIRED. publié 2026-11-30. https://www.wired.com/story/bel-zero-end-to-end-encrypted-llm-research-preview/ (consulté 2026-12-01; tier 2: academic or news)

## Citer cette page

Mimirwiki. "Bel-0." Version 6d4fd1be, 2026-12-01. https://mimirwiki.com/fr/wiki/bel-0
