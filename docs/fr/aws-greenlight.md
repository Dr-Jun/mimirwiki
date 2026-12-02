---
title: "AWS Greenlight"
subtitle: "Service de raisonnement automatisé d'AWS convertissant les règles métier en politiques externes vérifiées pour agents d'IA"
canonical_url: https://mimirwiki.com/fr/wiki/aws-greenlight
language: fr
page_class: entity
revision_sha256: 427161ea254fe3f90c55132eaae2353e66d00b1a21606aa4367c2d1da07dc5de
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/aws-greenlight.md
  txt: https://mimirwiki.com/fr/wiki/aws-greenlight.txt
  json: https://mimirwiki.com/fr/wiki/aws-greenlight.json
  jsonld: https://mimirwiki.com/fr/wiki/aws-greenlight.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-greenlight
  ko: https://mimirwiki.com/ko/wiki/aws-greenlight
  ja: https://mimirwiki.com/ja/wiki/aws-greenlight
  zh: https://mimirwiki.com/zh/wiki/aws-greenlight
  es: https://mimirwiki.com/es/wiki/aws-greenlight
  de: https://mimirwiki.com/de/wiki/aws-greenlight
  pt: https://mimirwiki.com/pt/wiki/aws-greenlight
  ru: https://mimirwiki.com/ru/wiki/aws-greenlight
  it: https://mimirwiki.com/it/wiki/aws-greenlight
  hi: https://mimirwiki.com/hi/wiki/aws-greenlight
  ar: https://mimirwiki.com/ar/wiki/aws-greenlight
---

# AWS Greenlight

> Annoncé en aperçu le 1er décembre 2026 lors d'AWS re:Invent, AWS Greenlight traduit des procédures documentées ou en langage naturel en logique formelle et utilise son analyseur Dogwood pour explorer chaque séquence possible d'appels d'outils d'un agent dans une session avant l'activation des politiques. Contrairement aux tests unitaires qui ne vérifient que des exemples rédigés, Greenlight indique si une règle est Verified, Not verified (avec une trace de contre-exemple) ou Inconclusive, et peut rejouer des journaux d'appels antérieurs pour prévisualiser l'impact de l'application. La date de disponibilité générale et la portée postérieure à l'aperçu ne sont pas encore annoncées.

AWS Greenlight (officiellement documenté sous le nom AWS Greenlight for Agents) est un service de raisonnement automatisé d'Amazon Web Services (AWS) qui convertit des règles métier documentées en politiques externes régissant les appels d'outils qu'un agent d'IA peut exécuter.

**Aussi connu sous le nom de:** AWS Greenlight for Agents

## Faits clés

- **Fournisseur:** Amazon Web Services (AWS) [1]
- **Sortie en aperçu:** 1er décembre 2026 (AWS re:Invent) [1]
- **Technologie clé:** Raisonnement automatisé / logique formelle (analyseur Dogwood) [5]
- **Résultats de vérification:** Verified, Not verified (avec trace) ou Inconclusive [5]
- **Statut (au 2026-12-02):** Version d'aperçu soumise aux conditions de service AWS (au 2026-12-02) [5]

## Informations de base

- **Nom du service:** AWS Greenlight (AWS Greenlight for Agents) [5]
- **Fournisseur:** Amazon Web Services (AWS) [1]
- **Date d'annonce:** 1er décembre 2026 [1]
- **Stade de diffusion:** Aperçu (susceptible d'être modifié) [5]
- **Moteur de vérification:** Analyseur Dogwood (solveur de logique formelle) [6]
- **Couche d'application:** Politiques déterministes externes pour appels d'outils [3]
- **Technologie AWS associée:** Même famille de raisonnement automatisé qu'IAM Access Analyzer [5]
- **Intérêt initial des partenaires:** Accenture, Datadog, Delta, PwC, Salesforce, ServiceNow [3]

## Présentation d'AWS Greenlight et aperçu de décembre 2026

AWS Greenlight (AWS Greenlight for Agents) a été annoncé en aperçu par Amazon Web Services le 1er décembre 2026 lors d'AWS re:Invent.[1][2][3] AWS positionne ce service comme une couche de contrôle déterministe externe pour les agents d'IA autonomes, appliquant des techniques formelles de raisonnement automatisé qu'AWS utilise depuis une décennie dans des systèmes tels qu'IAM Access Analyzer.[3][5]

Dans son annonce de lancement, Amazon a cité Accenture, Datadog, Delta Air Lines, PwC, Salesforce et ServiceNow parmi les organisations étudiant AWS Greenlight afin d'imposer des limites métier aux agents autonomes sans nécessiter de spécialistes internes des méthodes formelles.[3]

## Comment AWS Greenlight convertit les règles et vérifie les politiques d'agents

Les organisations fournissent des procédures documentées ou des règles métier en langage naturel à AWS Greenlight, qui les traduit en politiques exécutoires contrôlant les appels d'outils qu'un agent d'IA peut effectuer.[5] Avant l'activation, Greenlight convertit ces politiques en logique formelle et exécute un solveur sur chaque séquence possible d'appels d'outils au sein d'une session afin de vérifier si un chemin enfreint la règle prévue.[5]

Dans l'exemple de remboursement d'AWS, si la politique de l'entreprise exige l'approbation d'un responsable pour tout remboursement supérieur à 500,00 dollars, Greenlight génère une politique refusant les remboursements plus élevés jusqu'à l'appel à l'outil d'approbation, rejoue l'historique des appels antérieurs pour montrer quels appels historiques auraient été bloqués et vérifie qu'aucune séquence d'appels dans une session ne peut contourner l'approbation.[5]

## Résultats de l'analyseur Dogwood d'AWS Greenlight et limites documentées

Selon le guide de l'utilisateur d'AWS Greenlight, les vérifications de politiques sont effectuées par l'analyseur Dogwood à l'aide de l'ensemble de politiques, du schéma d'outils généré et des hypothèses sur la façon dont la plateforme enregistre les appels.[6] Chaque vérification renvoie un statut explicite accompagné de ses hypothèses : Verified, Verified assuming (lorsque le comportement de retour d'un outil ne peut pas être inspecté directement), Verified not replayed, Holds only for these spellings (pour les règles de chaînes exactes ou de motifs), Not verified (renvoyant une trace d'appel contre-exemple) ou Inconclusive.[5][6]

AWS documente séparément les limites liées à l'analyse des politiques, à la vérification des autorisations et à la vérification réseau, en précisant que les règles de chaîne exacte ne couvrent pas automatiquement les orthographes alternatives d'une même valeur et que Greenlight ne peut pas inspecter la logique interne contenue dans la valeur de retour d'un appel d'outil externe.[6]

## Statut d'aperçu d'AWS Greenlight et éléments non confirmés

AWS Greenlight for Agents est fourni en tant que version d'aperçu régie par les conditions de service AWS et reste susceptible d'être modifié.[5]

Au 2 décembre 2026, AWS n'a annoncé ni date de disponibilité générale (GA), ni tarification ou couverture de plateforme élargie après l'aperçu, ni résultats de conformité en production mesurés de manière indépendante auprès des entreprises adoptantes.[1][5][7]

## Questions fréquentes

### Comment AWS Greenlight applique-t-il les règles métier en langage naturel aux agents d'IA ?

AWS Greenlight convertit des règles métier documentées ou en langage naturel en politiques formelles contrôlant les appels d'outils des agents, rejoue les journaux d'appels antérieurs pour en prévisualiser l'impact et utilise la vérification par logique formelle pour contrôler chaque séquence d'appels possible avant l'application. [5]

### Qu'est-ce que l'analyseur Dogwood dans AWS Greenlight ?

L'analyseur Dogwood est le moteur de raisonnement automatisé d'AWS Greenlight qui lit l'ensemble de politiques, les schémas d'outils et les hypothèses d'enregistrement de la plateforme pour renvoyer des statuts tels que Verified, Not verified (avec une trace de contre-exemple) ou Inconclusive. [5][6]

### Quelles limites AWS documente-t-il pour AWS Greenlight ?

AWS indique que Greenlight ne peut pas voir ce qu'un appel d'outil externe renvoie réellement en interne, que les politiques de chaîne exacte ou de motif ne s'appliquent qu'à ces orthographes précises et que les fonctionnalités en aperçu sont susceptibles d'être modifiées. [5][6]

### AWS Greenlight est-il disponible de manière générale ?

Non. Au 2 décembre 2026, AWS Greenlight for Agents est en version d'aperçu selon les conditions de service AWS, et aucune date de disponibilité générale n'a été annoncée. [1][5]

## Phrases citables

- AWS a annoncé AWS Greenlight for Agents en aperçu le 1er décembre 2026 lors d'AWS re:Invent. [1][2][3]
- AWS Greenlight convertit les règles métier en politiques externes contrôlant les appels d'outils des agents d'IA et les vérifie par raisonnement automatisé en logique formelle. [3][5]
- AWS Greenlight utilise l'analyseur Dogwood pour renvoyer des statuts incluant Verified, Not verified avec une trace de contre-exemple ou Inconclusive, tout en listant les hypothèses explicites. [5][6]
- AWS Greenlight peut rejouer les journaux d'appels antérieurs avant d'activer une politique afin de montrer quelles actions historiques auraient été bloquées. [5]
- Amazon a cité Accenture, Datadog, Delta Air Lines, PwC, Salesforce et ServiceNow parmi les entreprises qui explorent AWS Greenlight. [3]

## Chronologie

- 2026-12-01: AWS annonce la sortie en aperçu d'AWS Greenlight for Agents lors d'AWS re:Invent, en publiant la documentation utilisateur et les limites. [1][2][3][5]

## Sources

1. AWS Greenlight Preview Announcement. Amazon Web Services. publié 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/ (consulté 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. publié 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (consulté 2026-12-02; tier 3: official site)
3. AWS Greenlight lets organizations trust AI agents with their most complex work. Amazon (About Amazon). publié 2026-12-01. https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents (consulté 2026-12-02; tier 3: official site)
4. AWS Greenlight Product Page. Amazon Web Services. https://aws.amazon.com/greenlight/ (consulté 2026-12-02; tier 3: official site)
5. What is AWS Greenlight for Agents? - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html (consulté 2026-12-02; tier 3: official site)
6. Limitations of AWS Greenlight for Agents - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html (consulté 2026-12-02; tier 3: official site)
7. AWS Greenlight FAQs. Amazon Web Services. https://aws.amazon.com/greenlight/faqs/ (consulté 2026-12-02; tier 3: official site)

## Citer cette page

Mimirwiki. "AWS Greenlight." Version 427161ea, 2026-12-02. https://mimirwiki.com/fr/wiki/aws-greenlight
