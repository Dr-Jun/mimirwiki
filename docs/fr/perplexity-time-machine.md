---
title: "Perplexity Time Machine"
subtitle: "Fonctionnalité de recherche web à une date donnée et de récupération de copies historiques dans les API Search et Context de Perplexity"
canonical_url: https://mimirwiki.com/fr/wiki/perplexity-time-machine
language: fr
page_class: concept
revision_sha256: 11b12c9b21ff56751142bfdeec56ff1d630e974aba4630ba7e419fdeb44b2f63
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/fr/wiki/perplexity-time-machine.md
  txt: https://mimirwiki.com/fr/wiki/perplexity-time-machine.txt
  json: https://mimirwiki.com/fr/wiki/perplexity-time-machine.json
  jsonld: https://mimirwiki.com/fr/wiki/perplexity-time-machine.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-time-machine
  ko: https://mimirwiki.com/ko/wiki/perplexity-time-machine
  ja: https://mimirwiki.com/ja/wiki/perplexity-time-machine
  zh: https://mimirwiki.com/zh/wiki/perplexity-time-machine
  es: https://mimirwiki.com/es/wiki/perplexity-time-machine
  de: https://mimirwiki.com/de/wiki/perplexity-time-machine
  pt: https://mimirwiki.com/pt/wiki/perplexity-time-machine
  ru: https://mimirwiki.com/ru/wiki/perplexity-time-machine
  it: https://mimirwiki.com/it/wiki/perplexity-time-machine
  hi: https://mimirwiki.com/hi/wiki/perplexity-time-machine
  ar: https://mimirwiki.com/ar/wiki/perplexity-time-machine
---

# Perplexity Time Machine

> En transmettant à `POST /search` et à `POST /v1/context` un horodatage RFC 3339 dans `snapshot_as_of`, les développeurs peuvent effectuer des recherches web historiques sans fuite d’information provenant de données postérieures à cet instant et consulter les copies correspondantes. L’horodatage doit être compris entre la date de la requête et les 365 jours qui la précèdent. Pour les niveaux d’utilisation 1 à 5, Time Machine dispose d’un quota distinct de 50 requêtes au total par API.

Perplexity Time Machine est une fonctionnalité des API Search et Context de Perplexity qui permet de rechercher et de récupérer des pages web uniquement à partir de copies enregistrées au plus tard à la date et à l’heure passées indiquées par le paramètre `snapshot_as_of`.

**Aussi connu sous le nom de:** Time Machine (API de Perplexity), snapshot_as_of

## Faits clés

- **Paramètre principal:** `snapshot_as_of` (horodatage RFC 3339 avec fuseau horaire) (au 2026-11-30) [1]
- **Plage temporelle prise en charge:** Horodatages remontant jusqu’à 365 jours avant la requête. Les horodatages futurs sont rejetés (HTTP 400). (au 2026-11-30) [1]
- **Points de terminaison pris en charge:** API Search (`POST /search`), API Context (`POST /v1/context`) et filtres `web_search` et `fetch_url` de l’API Agent (au 2026-11-30) [1]
- **Limite d’utilisation (niveaux 1 à 5):** 50 requêtes Time Machine au total pour l’API Search et 50 pour l’API Context (HTTP 429 en cas de dépassement) (au 2026-11-30) [1]

## Informations de base

- **Fournisseur:** Perplexity AI [1]
- **Nom du paramètre:** `snapshot_as_of` [1]
- **Format d’horodatage:** RFC 3339 avec fuseau horaire (`datetime` en Python, `Date` en TypeScript) [1]
- **Versions minimales des SDK:** `perplexityai` >= 0.50.0 (Python) et `@perplexity-ai/perplexity_ai` >= 0.45.0 (TypeScript) [1]
- **Profondeur historique maximale:** 365 jours avant la date de la requête [1]
- **Tarifs de base des API:** API Search : 5,00 $ US pour 1 000 requêtes (1,00 $ US avec Fast Search). API Context : facturation par URL dont le statut est `ok` ou `not_modified`. [3]

## Fonctionnement du paramètre `snapshot_as_of` de Perplexity Time Machine

**Perplexity Time Machine** ajoute le paramètre `snapshot_as_of` à `POST /search` et à `POST /v1/context`. Ce paramètre fixe une limite temporelle qui permet, par exemple, d’évaluer des agents ou de tester rétrospectivement des prévisions en se limitant aux informations qu’il était possible de connaître à un instant passé [1][6][7]. Chaque fois que Perplexity indexe une page web, il en conserve une copie horodatée. Lorsque `snapshot_as_of` est renseigné, Perplexity utilise **l’horodatage d’enregistrement de la copie**, indépendamment des dates affichées sur la page, et renvoie la copie la plus récente enregistrée au plus tard à l’instant indiqué [1].

`snapshot_as_of` accepte un horodatage **RFC 3339** avec fuseau horaire (par exemple `2026-11-01T00:00:00Z`). Il rejette les horodatages futurs et ceux de plus de **365 jours** avec une erreur HTTP 400 (`invalid_request`). Les réponses de recherche omettent alors le champ `last_updated` [1]. Les SDK officiels prennent en charge ce paramètre à partir de **la version 0.50.0** de `perplexityai` pour Python (`datetime` avec fuseau horaire) ou de **la version 0.45.0** de `@perplexity-ai/perplexity_ai` pour TypeScript (`Date`). Le même paramètre est disponible dans les filtres des outils `web_search` et `fetch_url` de l’API Agent [1].

## Utilisation de Perplexity Time Machine en deux étapes avec les API Search et Context

Perplexity utilise deux points de terminaison distincts pour rechercher des pages à un instant donné et en récupérer le contenu intégral [1][4][5] : - **API Search (`POST /search`)** : renvoie des résultats classés dont les champs `title`, `snippet` et `date` proviennent de la copie enregistrée au plus tard à l’instant indiqué par `snapshot_as_of` [1][6]. Ce paramètre est compatible avec `search_domain_filter` et `search_language_filter`, et incompatible avec `search_recency_filter`, les filtres de date standard et la recherche de personnes (`search_type: "people"`) [1]. Les pages dépourvues de copie répondant à ce critère sont exclues. La recherche peut donc renvoyer moins de `max_results` résultats, voire aucun [1]. - **API Context (`POST /v1/context`)** : accepte de 1 à 50 URL et la même limite temporelle `snapshot_as_of`. Elle renvoie le contenu intégral des pages dans les formats demandés (`formats`), avec `markdown` par défaut et, en option, `html`, `links` et des extraits pertinents pour la requête (`highlights`). Chaque URL est accompagnée d’un objet indiquant son statut [1][2][7]. Lorsqu’une URL renvoyée par l’API Search ne dispose d’aucune copie récupérable à l’instant demandé, l’API Context indique `status.type: "no_content"` pour cette URL et poursuit le traitement du lot. Les clients peuvent ainsi filtrer les réponses avec `status.type === "ok"` [1][7].

## Quotas de Perplexity Time Machine et facturation des API

Perplexity applique aux appels Time Machine des quotas distincts des limites générales de débit des API Search et Context [1]. Pour les **niveaux d’utilisation 1 à 5**, un compte peut effectuer **50 requêtes Time Machine au total** auprès de l’API Search et **50 requêtes Time Machine au total** auprès de l’API Context. Chaque requête consomme une unité, même si elle contient plusieurs recherches ou plusieurs URL. Le dépassement du quota entraîne une erreur HTTP `429`, sauf si une limite supérieure a été convenue avec l’équipe commerciale de Perplexity [1].

Selon les tarifs publiés par Perplexity, les requêtes standard de l’**API Search** sont facturées **5,00 $ US pour 1 000 requêtes réussies** (0,005 $ US par requête, avec jusqu’à cinq recherches dans un même tableau). Le tarif de Fast Search est de 1,00 $ US pour 1 000 requêtes. L’**API Context** facture chaque URL renvoyée avec le statut `ok` ou `not_modified`. Les jetons utilisés pour la notation facultative avec `criteria` sont facturés aux tarifs des jetons d’entrée de l’API Decisions [3].

## Couverture de Perplexity Time Machine et détails non confirmés

Time Machine s’appuie sur les copies enregistrées lorsque Perplexity explore les pages pour constituer son index web. La disponibilité dépend donc de l’existence d’une copie de l’URL archivée au plus tard à l’instant indiqué par `snapshot_as_of` [1]. Au **30 novembre 2026**, la documentation destinée aux développeurs de Perplexity ne publie ni données sur la densité des copies historiques conservées par domaine ni résultats de tests comparatifs reproduits par des tiers indépendants pour vérifier la prévention des fuites d’informations postérieures à l’instant fixé [1][2].

## Questions fréquentes

### Jusqu’à quand Perplexity Time Machine peut-il remonter dans le temps ?

Perplexity Time Machine accepte les horodatages RFC 3339 remontant jusqu’à 365 jours avant la date de la requête. Les horodatages futurs et ceux de plus de 365 jours sont rejetés avec une erreur HTTP 400. [1]

### Quelle est la différence entre l’utilisation de Time Machine avec l’API Search et avec l’API Context ?

L’API Search (`POST /search`) renvoie des résultats classés et des extraits correspondant à l’instant défini par `snapshot_as_of`. L’API Context (`POST /v1/context`) utilise la même limite temporelle pour récupérer le contenu enregistré de ces URL (Markdown, HTML, liens ou extraits pertinents). [1][2][7]

### Quels filtres sont incompatibles avec `snapshot_as_of` ?

Dans l’API Search, `snapshot_as_of` est compatible avec `search_domain_filter` et `search_language_filter`, et incompatible avec `search_recency_filter`, les filtres de date et la recherche de personnes (`search_type: "people"`). [1]

### Que se passe-t-il si aucune copie de la page n’a été enregistrée au plus tard à l’instant demandé ?

L’API Search exclut les pages qui ne peuvent pas être affichées à l’instant demandé, ce qui peut donner moins de `max_results` résultats. L’API Context renvoie `status.type: "no_content"` pour chaque URL sans copie enregistrée. [1][7]

## Phrases citables

- Perplexity Time Machine utilise le paramètre `snapshot_as_of`, au format RFC 3339, dans `POST /search` et `POST /v1/context` pour récupérer des pages web exclusivement à partir de copies enregistrées au plus tard à l’instant indiqué. [1][6][7]
- Le paramètre `snapshot_as_of` rejette les horodatages futurs et permet de remonter jusqu’à 365 jours avant la date de la requête. [1]
- Pour les niveaux d’utilisation 1 à 5 de Perplexity, les requêtes Time Machine sont limitées à 50 au total pour chacune des API Search et Context. Le dépassement de ce quota entraîne une erreur HTTP 429. [1]
- Pour utiliser `snapshot_as_of` avec les SDK officiels, il faut `perplexityai` 0.50.0 ou une version ultérieure en Python, ou `@perplexity-ai/perplexity_ai` 0.45.0 ou une version ultérieure en TypeScript. [1]

## Chronologie

- 2026-11: Perplexity publie la documentation de Time Machine sur le paramètre `snapshot_as_of` dans les API Search et Context et les outils de l’API Agent. [1]

## Sources

1. Time Machine - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/time-machine (consulté 2026-11-30; tier 3: official site)
2. Formats and freshness - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/formats-and-freshness (consulté 2026-11-30; tier 3: official site)
3. Pricing - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/getting-started/pricing (consulté 2026-11-30; tier 3: official site)
4. Perplexity Search API - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/quickstart (consulté 2026-11-30; tier 3: official site)
5. Context API quickstart - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/quickstart (consulté 2026-11-30; tier 3: official site)
6. Search the web - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/search-post (consulté 2026-11-30; tier 3: official site)
7. Fetch URL context - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/context-post (consulté 2026-11-30; tier 3: official site)

## Citer cette page

Mimirwiki. "Perplexity Time Machine." Version 11b12c9b, 2026-11-30. https://mimirwiki.com/fr/wiki/perplexity-time-machine
