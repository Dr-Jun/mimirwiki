---
title: "Amazon Neptune Graph Sessions"
subtitle: "Mode de calcul géré pour les graphes dans Amazon Neptune Analytics, conçu pour les agents d’IA et les charges de travail intermittentes, avec réduction de la capacité à zéro"
canonical_url: https://mimirwiki.com/fr/wiki/amazon-neptune-graph-sessions
language: fr
page_class: entity
revision_sha256: f8a7fbe5a8b5d0a9c65c18698221e40d2ace59d39dfce40839f51a7ede658d0d
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/fr/wiki/amazon-neptune-graph-sessions.md
  txt: https://mimirwiki.com/fr/wiki/amazon-neptune-graph-sessions.txt
  json: https://mimirwiki.com/fr/wiki/amazon-neptune-graph-sessions.json
  jsonld: https://mimirwiki.com/fr/wiki/amazon-neptune-graph-sessions.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-neptune-graph-sessions
  ko: https://mimirwiki.com/ko/wiki/amazon-neptune-graph-sessions
  ja: https://mimirwiki.com/ja/wiki/amazon-neptune-graph-sessions
  zh: https://mimirwiki.com/zh/wiki/amazon-neptune-graph-sessions
  es: https://mimirwiki.com/es/wiki/amazon-neptune-graph-sessions
  de: https://mimirwiki.com/de/wiki/amazon-neptune-graph-sessions
  pt: https://mimirwiki.com/pt/wiki/amazon-neptune-graph-sessions
  ru: https://mimirwiki.com/ru/wiki/amazon-neptune-graph-sessions
  it: https://mimirwiki.com/it/wiki/amazon-neptune-graph-sessions
  hi: https://mimirwiki.com/hi/wiki/amazon-neptune-graph-sessions
  ar: https://mimirwiki.com/ar/wiki/amazon-neptune-graph-sessions
---

# Amazon Neptune Graph Sessions

> Amazon Neptune Graph Sessions est un mode de calcul pour les graphes d’Amazon Neptune Analytics, disponible depuis le 27 novembre 2026. Les sessions démarrent à 4 ou 8 s-NCU et peuvent doubler leur capacité mémoire initiale. Le calcul s’arrête après 15 minutes d’inactivité et reprend en moins de 20 secondes. Les données du graphe et les index vectoriels sont conservés.

Amazon Neptune Graph Sessions est un mode de calcul géré d’Amazon Neptune Analytics, mis à disposition générale par Amazon Web Services (AWS) le 27 novembre 2026. Il permet d’exécuter des graphes de plus petite taille en ajustant automatiquement la mémoire, en réduisant la capacité de calcul à zéro après 15 minutes d’inactivité et en la rétablissant automatiquement à l’arrivée de la requête suivante. Les graphes provisionnés de Neptune Analytics nécessitent au moins 16 m-NCU et des ressources de calcul dédiées qui restent actives en permanence. Les sessions de graphe démarrent à 4 ou 8 s-NCU et conservent les données du graphe, les index vectoriels et la configuration pendant l’arrêt. AWS a conçu ce mode pour les agents d’IA, les assistants GraphRAG et les charges d’analyse propres à chaque locataire ou intermittentes.

**Aussi connu sous le nom de:** Neptune Graph Sessions, Amazon Neptune Analytics Graph Sessions

## Faits clés

- **Disponibilité générale:** 27 novembre 2026 (AWS) [1]
- **Capacités initiales et maximales:** 4 s-NCU (jusqu’à 8 s-NCU) ou 8 s-NCU (jusqu’à 16 s-NCU) (au 2026-11-30) [1]
- **Arrêt et reprise automatiques:** Arrêt après 15 min d’inactivité, création en environ 30 s et reprise en moins de 20 s (au 2026-11-30) [2]
- **Régions AWS prises en charge:** 10 régions (est et ouest des États-Unis, Asie-Pacifique, Europe) (au 2026-11-30) [4]
- **Quotas par défaut par région:** 25 sessions au maximum, dont 10 actives au maximum (quotas ajustables) (au 2026-11-30) [4]

## Informations de base

- **Fournisseur:** Amazon Web Services (AWS) [1]
- **Service de rattachement:** Amazon Neptune Analytics [2]
- **Date de lancement:** 27 novembre 2026 [6]
- **Unité de capacité:** s-NCU (unités de capacité Neptune pour les sessions) [1]
- **Délai d’arrêt automatique en cas d’inactivité:** 15 minutes sans trafic [3]
- **Instantanés de graphe:** Non pris en charge par Graph Sessions [4]
- **Paramètre de configuration:** computeConfiguration (remplace provisionedMemory, désormais obsolète) [6]

## Architecture et mise à l’échelle d’Amazon Neptune Graph Sessions

Amazon Neptune Graph Sessions utilise le même moteur Neptune Analytics, les mêmes API, la même console et les mêmes autorisations AWS Identity and Access Management (IAM) que les graphes provisionnés de Neptune Analytics. Le mode modifie la façon dont les ressources de calcul sont allouées et facturées.[2][5] Les développeurs choisissent entre un graphe provisionné et une session de graphe à l’aide du paramètre obligatoire `computeConfiguration`, introduit le 27 novembre 2026, date à laquelle le paramètre `provisionedMemory` est devenu obsolète.[5][6]

Chaque session de graphe démarre avec une mémoire de travail de 4 ou 8 s-NCU (unités de capacité Neptune pour les sessions). Cette mémoire peut atteindre le double de la capacité initiale, soit jusqu’à 8 s-NCU pour une session de 4 s-NCU et jusqu’à 16 s-NCU pour une session de 8 s-NCU.[1] Selon AWS, la création d’une session de graphe prend environ 30 secondes. Ces sessions sont destinées aux charges de travail des agents d’IA, aux assistants GraphRAG et aux graphes isolés par locataire lorsque le trafic est intermittent ou imprévisible.[1][2]

## Arrêt automatique, reprise et facturation d’Amazon Neptune Graph Sessions

Amazon Neptune Graph Sessions gère automatiquement le cycle de vie des ressources de calcul, sans appel manuel de démarrage ou d’arrêt.[3] Lorsqu’une session est active, elle traite les requêtes à pleine performance du moteur et publie des métriques dans Amazon CloudWatch. Le calcul est facturé à la seconde en fonction de la mémoire utilisée, avec la capacité initiale choisie comme minimum facturable. Le stockage est facturé en plus.[3]

Après 15 minutes sans trafic, la session s’arrête automatiquement et sa capacité de calcul passe à zéro.[1][3] Pendant l’arrêt, AWS conserve les données du graphe, les index vectoriels et la configuration de la session. Les données n’ont donc pas à être rechargées. Seul le stockage conservé est facturé au compte, sans frais de calcul.[3][5] À l’arrivée d’une nouvelle requête, la session reprend automatiquement en moins de 20 secondes.[2][5]

## Comparaison entre Amazon Neptune Graph Sessions et les graphes provisionnés

La documentation d’AWS distingue Amazon Neptune Graph Sessions des graphes provisionnés de Neptune Analytics selon la continuité de la charge de travail, la capacité minimale et les fonctionnalités prises en charge.[1][4][5]

| Caractéristique | Neptune Graph Sessions | Graphes provisionnés |
| --- | --- | --- |
| Capacité minimale | 4 s-NCU ou 8 s-NCU | 16 m-NCU au minimum |
| Ressources de calcul | Capacité réduite à zéro après 15 min d’inactivité, reprise en moins de 20 s | Les ressources dédiées restent actives jusqu’à l’arrêt ou à la suppression du graphe |
| Charges de travail adaptées | Agents d’IA, GraphRAG, charges propres à chaque locataire, requêtes intermittentes | Pipelines fonctionnant en continu 24 h sur 24 et 7 j sur 7, besoins élevés en mémoire, exigences strictes de latence pour la première requête |
| Instantanés de graphe | Non pris en charge | Pris en charge (quota par défaut de 50 par région) |
| Quota par défaut par région | 25 sessions au total, dont 10 actives au maximum (quotas ajustables) | 10 graphes provisionnés (quota ajustable) |

Au 30 novembre 2026, Amazon Neptune Graph Sessions est disponible dans 10 régions AWS : `us-east-1`, `us-east-2`, `us-west-2`, `ap-south-1`, `ap-southeast-1`, `ap-southeast-2`, `ap-northeast-1`, `eu-central-1`, `eu-west-1` et `eu-north-1`.[4] Le débit augmente avec le nombre de vCPU et atteint environ 40 requêtes par seconde avec 4 vCPU. Si un compte atteint son quota de sessions de graphe actives (10 par défaut), une session arrêtée ne peut pas redémarrer automatiquement à l’arrivée d’une requête.[4]

## Périmètre et éléments non confirmés concernant Amazon Neptune Graph Sessions

Les caractéristiques d’Amazon Neptune Graph Sessions présentées dans cet article proviennent de l’annonce d’AWS du 27 novembre 2026 et du guide d’utilisation de Neptune Analytics, dont la documentation a été vérifiée le 30 novembre 2026.[1][2][3][4][5][6] Les montants facturés en conditions réelles, les mesures indépendantes de la latence des requêtes et les délais exacts de reprise pour différentes tailles de graphe restent à confirmer en dehors de la documentation d’AWS.[1][2]

## Questions fréquentes

### En quoi Amazon Neptune Graph Sessions diffère-t-il des graphes provisionnés de Neptune Analytics ?

Les sessions de Neptune Graph Sessions démarrent à 4 ou 8 s-NCU, contre un minimum de 16 m-NCU pour les graphes provisionnés. Elles arrêtent automatiquement le calcul après 15 minutes d’inactivité et reprennent en moins de 20 secondes. Les graphes provisionnés maintiennent des ressources de calcul dédiées actives en continu et prennent en charge les instantanés de graphe. [1][4][5]

### Les données du graphe sont-elles perdues lorsque la capacité d’une session Neptune Graph Sessions passe à zéro ?

Non. Lorsqu’une session s’arrête automatiquement après 15 minutes sans trafic, AWS conserve les données du graphe, les index vectoriels et la configuration. Aucun rechargement n’est nécessaire à la reprise et seul le stockage est facturé pendant l’arrêt. [3][5]

### Dans quelles régions AWS Amazon Neptune Graph Sessions est-il disponible ?

Au 30 novembre 2026, Neptune Graph Sessions est disponible dans 10 régions : us-east-1, us-east-2, us-west-2, ap-south-1, ap-southeast-1, ap-southeast-2, ap-northeast-1, eu-central-1, eu-west-1 et eu-north-1. [4]

### Quels quotas s’appliquent à Amazon Neptune Graph Sessions ?

Les quotas par défaut, ajustables pour chaque région, autorisent jusqu’à 25 sessions de graphe au total et jusqu’à 10 sessions actives simultanément. Lorsque le quota de sessions actives est atteint, les sessions arrêtées ne peuvent pas redémarrer automatiquement à l’arrivée d’une requête. [4]

## Phrases citables

- AWS a annoncé la disponibilité générale d’Amazon Neptune Graph Sessions le 27 novembre 2026. [1][6]
- Les sessions de Neptune Graph Sessions démarrent à 4 s-NCU (avec une capacité maximale de 8 s-NCU) ou à 8 s-NCU (avec une capacité maximale de 16 s-NCU), contre un minimum de 16 m-NCU pour les graphes provisionnés. [1]
- Une session de graphe Neptune se crée en environ 30 secondes, s’arrête automatiquement après 15 minutes sans trafic et reprend en moins de 20 secondes à l’arrivée d’une requête. [2][3]
- Pendant l’arrêt d’une session Neptune Graph Sessions, les données du graphe, les index vectoriels et la configuration sont conservés. Seul le stockage est facturé, sans frais de calcul. [3][5]
- Au 30 novembre 2026, Neptune Graph Sessions est disponible dans 10 régions AWS, ne prend pas en charge les instantanés de graphe et applique par défaut des quotas ajustables de 25 sessions au total et de 10 sessions actives par région. [4]

## Chronologie

- 2026-03-09: AWS étend la disponibilité d’Amazon Neptune Analytics à 14 régions AWS supplémentaires. [6]
- 2026-10-30: AWS ajoute à Neptune Analytics les algorithmes bfs.path, de détection de communautés de Leiden et de centralité de vecteur propre. [6]
- 2026-11-27: AWS annonce la disponibilité générale d’Amazon Neptune Graph Sessions et introduit le paramètre computeConfiguration. [1][6]

## Sources

1. Amazon Neptune introduces Neptune Graph Sessions, smaller graphs designed for agents that scale to zero and resume automatically. Amazon Web Services (AWS). publié 2026-11-27. https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-neptune-graph-sessions-generally-available/ (consulté 2026-11-30; tier 3: official site)
2. How Neptune Graph Sessions work - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/graph-sessions.html (consulté 2026-11-30; tier 3: official site)
3. Automatic stop and start for Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/managing-sessions-auto-stop-start.html (consulté 2026-11-30; tier 3: official site)
4. Limits for Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/analytics-limits.html (consulté 2026-11-30; tier 3: official site)
5. Choosing a graph type: provisioned graphs and Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/gettingStarted-graph-types.html (consulté 2026-11-30; tier 3: official site)
6. Changes and updates to Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/doc-history.html (consulté 2026-11-30; tier 3: official site)

## Citer cette page

Mimirwiki. "Amazon Neptune Graph Sessions." Version f8a7fbe5, 2026-11-30. https://mimirwiki.com/fr/wiki/amazon-neptune-graph-sessions
