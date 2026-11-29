---
title: "Cloudflare Workers"
subtitle: "Plateforme de calcul sans serveur de Cloudflare qui exécute JavaScript, TypeScript, Python, Rust et WebAssembly au sein d'isolats V8 et du runtime workerd"
canonical_url: https://mimirwiki.com/fr/wiki/cloudflare-workers
language: fr
page_class: entity
revision_sha256: 2c3d2608ba04e8558bfe9b11047db23dfb194e7de41eaf3a887a2d0091153e95
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/fr/wiki/cloudflare-workers.md
  txt: https://mimirwiki.com/fr/wiki/cloudflare-workers.txt
  json: https://mimirwiki.com/fr/wiki/cloudflare-workers.json
  jsonld: https://mimirwiki.com/fr/wiki/cloudflare-workers.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-workers
  ko: https://mimirwiki.com/ko/wiki/cloudflare-workers
  ja: https://mimirwiki.com/ja/wiki/cloudflare-workers
  zh: https://mimirwiki.com/zh/wiki/cloudflare-workers
  es: https://mimirwiki.com/es/wiki/cloudflare-workers
  de: https://mimirwiki.com/de/wiki/cloudflare-workers
  pt: https://mimirwiki.com/pt/wiki/cloudflare-workers
  ru: https://mimirwiki.com/ru/wiki/cloudflare-workers
  it: https://mimirwiki.com/it/wiki/cloudflare-workers
  hi: https://mimirwiki.com/hi/wiki/cloudflare-workers
  ar: https://mimirwiki.com/ar/wiki/cloudflare-workers
---

# Cloudflare Workers

> Cloudflare Workers est une plateforme de calcul sans serveur de Cloudflare qui exécute JavaScript, TypeScript, Python, Rust et WebAssembly sur l'ensemble de son réseau mondial, à l'aide d'isolats V8 et du runtime workerd. Annoncée en 2017, elle fournit des API conformes aux standards du web, la compatibilité avec Node.js et des liaisons de stockage. Au 2026-11-23, Cloudflare propose les plans Workers Free et Workers Paid à partir de 5 USD par mois.

Cloudflare Workers est une plateforme de calcul sans serveur exploitée par Cloudflare, Inc., qui exécute les applications des développeurs sur le réseau mondial de Cloudflare à l'aide d'isolats V8 et du runtime open source workerd. Annoncée le 29 septembre 2017, la plateforme prend en charge les charges de travail JavaScript, TypeScript, Python, Rust et WebAssembly (Wasm), avec les API de la plateforme web et un sous-ensemble des API Node.js implémenté nativement. Cloudflare a publié workerd, le runtime serveur JavaScript et WebAssembly qui sous-tend Cloudflare Workers, sous licence Apache-2.0 le 27 septembre 2022. Au 2026-11-23, Cloudflare propose un plan Workers Free limité à 100 000 requêtes par jour et un plan Workers Paid à partir de 5 USD par mois selon le modèle d'utilisation Standard, sans frais de sortie (egress) ni frais de bande passante.

**Aussi connu sous le nom de:** Workers, CF Workers, workerd

## Faits clés

- **Développeur:** Cloudflare, Inc. [2]
- **Modèle d'exécution:** Isolats V8 sur le réseau mondial de Cloudflare [6]
- **Runtime open source:** workerd (licence Apache-2.0) [10]
- **Limite du plan Workers Free:** 100 000 requêtes par jour, 10 ms de temps CPU par invocation (au 2026-11-23) [4]
- **Tarification de Workers Paid:** Minimum de 5 USD par mois (10 M de requêtes et 30 M de ms CPU inclus) (au 2026-11-23) [4]

## Informations de base

- **Développeur:** Cloudflare, Inc. (SEC CIK 0001477333) [2]
- **Annonce initiale:** 29 septembre 2017 [12]
- **Moteur d'exécution:** Moteur JavaScript V8 (isolats) [6]
- **Runtime open source:** workerd (licence Apache-2.0, bêta annoncée le 27 septembre 2022) [11]
- **Langages de premier plan:** JavaScript, TypeScript, Python, Rust (au 2026-11-23) [7]
- **Langages WebAssembly:** Cibles WebAssembly (Wasm) dont C, C++, Kotlin et Go (au 2026-11-23) [7]
- **Compatibilité Node.js:** Activée par défaut pour les dates de compatibilité au 2026-08-04 ou ultérieures (au 2026-11-23) [9]
- **Plan Workers Free:** 100 000 requêtes par jour ; 10 ms de temps CPU par invocation (au 2026-11-23) [4]
- **Plan Workers Paid:** Minimum de 5 USD par mois ; 10 millions de requêtes et 30 millions de ms CPU inclus ; pas de frais de sortie (au 2026-11-23) [4]
- **Mémoire par isolat:** 128 Mo (tas JavaScript et allocations WebAssembly) (au 2026-11-23) [5]
- **Taille et démarrage du Worker:** Bundle non compressé de 64 MiB ; limite de démarrage de 1 seconde (au 2026-11-23) [5]
- **Temps CPU maximum (Paid):** 5 minutes par requête HTTP (30 secondes par défaut) ; 15 minutes pour les Cron Triggers horaires ou plus espacés (au 2026-11-23) [5]

## Architecture à isolats V8 de Cloudflare Workers et runtime workerd

Cloudflare Workers exécute les applications utilisateur sur le moteur JavaScript V8, réparti sur le réseau mondial de serveurs distribués de [Cloudflare](https://mimirwiki.com/fr/wiki/cloudflare).[6] Chaque serveur exécute des instances du runtime Workers, et chaque instance héberge des centaines, voire des milliers d'isolats V8, qui sont des contextes d'exécution légers disposant chacun d'un bac à sable mémoire séparé.[6] Le runtime initialise un seul processus hôte V8 par conteneur et exécute les scripts utilisateur dans des isolats au sein de ce processus, alors que les architectures sans serveur fondées sur des conteneurs démarrent un processus de langage ou une machine virtuelle distincts pour chaque fonction.[6] La documentation de Cloudflare indique qu'un isolat V8 démarre environ cent fois plus vite et consomme un ordre de grandeur de mémoire en moins au démarrage qu'un processus Node.js dans un conteneur ou une machine virtuelle.[6]

Les requêtes routées vers un sous-domaine `*.workers.dev` ou un domaine géré par Cloudflare invoquent le gestionnaire `fetch(request, env, ctx)` exporté par un Worker, écrit avec la syntaxe ES modules, et reçoivent un objet `Response`.[6] Chaque instance de Worker traite les requêtes, y compris les requêtes concurrentes en attente d'entrées-sorties asynchrones, sur une boucle d'événements monothread.[6] Des isolats peuvent être évincés lorsque les ressources de l'hôte deviennent insuffisantes, lorsqu'un Worker atteint ses limites de ressources, ou lorsque le code présente un comportement suspect de contournement du bac à sable.[6] Comme rien ne garantit que deux requêtes atteignent la même instance d'un Worker, Cloudflare déconseille de stocker un état mutable dans la portée globale.[6]

Le runtime serveur open source qui alimente Cloudflare Workers est `workerd` (prononcé « worker-dee »), publié sur GitHub sous licence Apache-2.0.[10][11] Les développeurs utilisent `workerd` pour auto-héberger des applications compatibles Workers, exécuter des environnements de développement et de test locaux, ou faire fonctionner un proxy HTTP programmable en mode direct ou inverse.[10] Cloudflare documente six principes de conception pour `workerd` :[10]

- Conception orientée serveur, ciblant spécifiquement les charges de travail serveur, à l'exclusion des environnements CLI et GUI.[10]
- API intégrées fondées sur les standards, alignées sur les spécifications de la plateforme web telles que `fetch()`.[10]
- Nanoservices permettant à des composants déployables indépendamment d'appeler d'autres composants au sein du même thread et du même processus.[10]
- Déploiement homogène sur les machines d'un cluster afin de simplifier l'équilibrage de charge.[10]
- Liaisons de capacités reliant services et ressources externes par des références explicites, afin de réduire l'exposition aux falsifications de requêtes côté serveur (SSRF).[10]
- Rétrocompatibilité fondée sur les dates : chaque identifiant de version de `workerd` correspond à la date de compatibilité maximale qu'il prend en charge, ce qui préserve le comportement historique des API pour les anciennes dates de compatibilité.[10]

`workerd` se compile avec Bazel et est testé sous Linux et macOS (`x86-64` et `arm64`) ainsi que sous Windows (`x86-64`).[10] Sa configuration native utilise le format texte Cap'n Proto, et `workerd serve wrangler.jsonc` charge aussi les configurations Wrangler empaquetées via `esbuild`.[10] Au 2026-11-25, le dépôt GitHub `cloudflare/workerd` affichait 9,3 k étoiles, 846 forks et 14 147 commits.[10] Cloudflare avertit que `workerd` seul ne constitue pas un bac à sable durci suffisant contre les bogues d'implémentation et qu'il nécessite une machine virtuelle ou un bac à sable externe pour le code non fiable, tandis que le service Cloudflare Workers hébergé applique des couches de défense en profondeur supplémentaires.[10]

## API du runtime Cloudflare Workers, standards web et compatibilité Node.js

Cloudflare Workers implémente les API de la plateforme web afin que le code d'application puisse suivre les standards web JavaScript sur les navigateurs comme sur les runtimes serveur.[8] Ses API intégrées comprennent Fetch, Request, Response, Headers, Cache, Streams (`ReadableStream`, `WritableStream` et `TransformStream`), Web Crypto, WebSockets, sockets TCP, Encoding, EventSource, MessageChannel, Performance et minuteries, Scheduler, HTMLRewriter, appel de procédure à distance (RPC), contexte (`ctx`), liaisons (`env`) et gestionnaires d'événements couvrant les événements Fetch, Scheduled, Queue, Email, Alarm, Tail et Connect.[8]

La documentation des API runtime de Cloudflare indique que Workers réutilise les API de la plateforme web pour assurer l'interopérabilité entre les runtimes JavaScript WinterCG.[8] Dans l'écosystème plus large des standards, le Technical Committee 55 d'Ecma International, connu sous le nom de WinterTC (Technical Committee on Web-interoperable Server Runtimes), définit une API commune minimale partagée avec le web pour les runtimes JavaScript côté serveur, collabore avec WHATWG et le W3C sur les spécifications des API web, et publie des standards pour des API serveur interopérables.[1]

Pour exécuter des paquets npm qui dépendent de bibliothèques Node.js, Cloudflare Workers fournit un sous-ensemble des API Node.js selon deux mécanismes : des implémentations intégrées natives ciblant la version Current de Node.js, et des shims de remplissage (polyfills) injectés par Wrangler via `unenv`, dont les méthodes non implémentées sont soit sans effet, soit génératrices d'erreurs.[9] Le comportement à l'exécution est contrôlé par la date de compatibilité et les indicateurs de compatibilité du Worker.[8][9] Pour les dates de compatibilité au 2026-08-04 ou ultérieures, Cloudflare Workers active par défaut `nodejs_compat` et `nodejs_compat_v2`, tandis que les projets qui souhaitent s'en écarter ajoutent `no_nodejs_compat` et `no_nodejs_compat_v2`.[9] Les dates de compatibilité du 2024-09-23 au 2026-08-03 s'activent via l'indicateur `nodejs_compat`, qui active aussi l'injection automatique des polyfills `unenv` ; un indicateur distinct, `nodejs_als`, active `AsyncLocalStorage` seul.[9]

Au 2026-11-23, Cloudflare documente la couverture suivante de la compatibilité runtime avec Node.js :[9]

- Modules pris en charge nativement : `assert`, `AsyncLocalStorage`, `Buffer`, `crypto`, Debugger (via l'intégration Chrome DevTools), Diagnostics Channel, Errors, `EventEmitter`, `fs`, Globals, `http`, `https`, `net`, `path`, `process`, Punycode (obsolète), Query strings, `stream`, `StringDecoder`, `timers`, `url`, `util`, API Web Crypto, API Web Streams et `zlib`.[9]
- Modules partiellement pris en charge : Console, `dns`, Module, OS, Performance hooks, Test runner et `tls` (TLS/SSL).[9]
- Stubs non fonctionnels, qui ne servent qu'à l'import, activés avec `nodejs_compat` selon la date de compatibilité : `node:http2` (2025-09-01), `node:vm` (2025-10-01), `node:cluster`, `node:domain`, `node:trace_events` et `node:wasi` (2025-12-04), `node:_stream_wrap`, `node:dgram`, `node:inspector` et `node:sqlite` (2026-01-29), ainsi que `node:child_process`, `node:readline`, `node:repl`, `node:tty`, `node:v8` et `node:worker_threads` (2026-03-17).[9]

## Langages, outillage de développement et liaisons de plateforme de Cloudflare Workers

Cloudflare Workers prend en charge plusieurs langages de programmation, des outils de développement locaux, des frameworks web et des liaisons directes vers les services de la plateforme Cloudflare.[3][7] Au 2026-11-23, la plateforme propose un support de premier plan pour quatre langages : JavaScript, TypeScript, Python (via Python Workers) et Rust (étiqueté Beta dans la navigation de la documentation).[3][7] Grâce au support des binaires WebAssembly (Wasm), les développeurs peuvent aussi déployer des Workers écrits dans des langages compilés en Wasm, notamment C, C++, Kotlin et Go.[7]

Les développeurs construisent, testent et déploient des Workers à l'aide de l'interface en ligne de commande Wrangler, du plugin Cloudflare Vite, de Miniflare, de l'intégration Vitest, ainsi que de l'intégration CI/CD native via Workers Builds (avec les intégrations GitHub et GitLab) ou de pipelines externes tels que GitHub Actions et GitLab CI/CD.[3] Cloudflare publie des guides d'intégration pour des frameworks web et API, dont React, Vue, SvelteKit, Next.js (avec l'adaptateur OpenNext), Astro, React Router, Remix 3, Nuxt, Angular, Hono, TanStack Start, Qwik, Solid, FastAPI et Flask.[3] Les ressources statiques de l'interface peuvent être servies directement depuis le [réseau de diffusion de contenu](https://mimirwiki.com/fr/wiki/content-delivery-network) de Cloudflare et mises en cache avec la logique du Worker, et Smart Placement optimise le routage des requêtes back-end vers les magasins de données externes.[3] Au 2026-11-23, la documentation de Cloudflare Workers publie aussi un index [llms.txt](https://mimirwiki.com/fr/wiki/llms-txt), un fichier `llms-full.txt`, des vues [Markdown](https://mimirwiki.com/fr/wiki/markdown) par page, et renvoie vers les serveurs [Model Context Protocol](https://mimirwiki.com/fr/wiki/model-context-protocol) de Cloudflare.[3]

Dans le dépôt annuel de Cloudflare pour l'exercice 2025, déposé auprès de la [SEC EDGAR](https://mimirwiki.com/fr/wiki/sec-edgar), Cloudflare range Cloudflare Workers, Cloudflare Workers for Platforms (un environnement d'exécution géré multi-locataires, dans lequel les clients de la plateforme exécutent du code d'utilisateurs finaux) et Cloudflare Pages dans ses solutions de développement Compute.[2] Les Workers se connectent au stockage, au calcul, à l'IA et aux services média au moyen de liaisons `env` explicites :[2][3]

- Stockage et bases de données : Durable Objects (coordination temps réel avec état), D1 (base SQL sans serveur), Workers KV (stockage clé-valeur distribué mondialement, avec lectures mises en cache en périphérie), Queues (files de messages asynchrones sans frais de sortie), Hyperdrive (pooling de connexions, optimisation du routage et mise en cache des requêtes pour les bases externes) et R2 (stockage d'objets sans frais de sortie).[2][3]
- Calcul et IA : Workers AI (inférence de machine learning sur des GPU sans serveur), Workflows (exécution durable en plusieurs étapes avec nouvelles tentatives automatiques), Vectorize (base de données vectorielle pour les embeddings et la recherche sémantique), Browser Run (instances de navigateur sans serveur pilotées par programme), liaisons de services (appels HTTP et RPC `WorkerEntrypoint` entre Workers), Dynamic Worker Loaders et le Dispatcher de Workers for Platforms.[2][3]
- Liaisons média et opérationnelles : Cache, Images, Stream, Media Transformations, Assets, Analytics Engine, Rate Limiting, Secrets, Secrets Store (Beta), certificats mTLS et variables d'environnement.[3]

## Plans et tarification de Cloudflare Workers

Cloudflare Workers est proposé sous forme de plan Workers Free, de plan Workers Paid avec un minimum de compte mensuel de 5 USD, et de comptes Workers Enterprise sur contrat.[4] Les comptes sont par défaut sur Workers Free, qui offre des quotas d'utilisation quotidiens pour Workers, Pages Functions, Workers KV et Hyperdrive.[4] Workers Paid utilise le modèle d'utilisation Standard, accorde des quotas mensuels couvrant Workers, Pages Functions, Workers KV, Hyperdrive et Durable Objects, et n'applique aucun frais supplémentaire pour le transfert de données (sortie) ni pour la bande passante.[4] Toutes les Pages Functions suivent les mêmes règles de facturation que les Workers.[4] Les anciens modèles d'utilisation (Workers Unbound et Workers Bundled) subsistent dans certaines configurations anciennes, et Cloudflare a migré les Bundled Workers vers la tarification Standard le 1er mars 2024, avec une limite automatique de temps CPU de 50 millisecondes.[4]

Au 2026-11-23, Cloudflare publie la tarification suivante du calcul Workers pour les niveaux Free et Paid (Standard) :[4]

| Métrique | Workers Free | Workers Paid (Standard) |
| --- | --- | --- |
| Abonnement de base | 0 USD | 5 USD par mois minimum |
| Requêtes entrantes | 100 000 par jour | 10 millions par mois inclus, puis 0,30 USD par million supplémentaire |
| Durée (temps réel écoulé) | Aucun frais | Aucun frais et aucune limite |
| Temps CPU | 10 ms par invocation | 30 millions de ms CPU par mois inclus, puis 0,02 USD par million de ms CPU supplémentaires |
| Temps CPU maximum par invocation | 10 ms | 5 minutes en HTTP (30 secondes par défaut) ; 15 minutes pour les Cron Triggers horaires ou plus espacés |
| Requêtes de ressources statiques | Gratuites et illimitées | Gratuites et illimitées |

Cloudflare ne facture pas les sous-requêtes sortantes initiées par un Worker.[4] Les connexions WebSocket comptent pour une seule requête lors de la poignée de main Upgrade initiale, tandis que les messages routés n'entraînent aucun frais de requête par message.[4] Lorsque Workers Caching est activé, les succès de cache sont facturés au tarif par requête (y compris les ressources statiques et les appels de Worker à Worker), et le temps CPU n'est facturé que lorsque le Worker s'exécute sur un défaut de cache ou un contournement.[4] Les titulaires de compte peuvent configurer une limite de dépenses Workers qui bloque les nouvelles invocations une fois que les frais de requêtes et de CPU au-delà du quota dépassent un seuil choisi (hors frais d'abonnement de 5 USD), ou configurer des alertes par e-mail non bloquantes.[4]

La page de tarification de Workers de Cloudflare indique aussi, au 2026-11-23, les quotas et tarifs de dépassement pour des services de développement connexes :[4]

| Service et métrique | Workers Free | Workers Paid |
| --- | --- | --- |
| Événements Workers Logs écrits | 200 000 par jour (rétention de 3 jours) | 20 millions par mois inclus, puis 0,60 USD par million (rétention de 7 jours) |
| Événements Workers Trace Events Logpush | Non disponible | 10 millions de requêtes par mois incluses, puis 0,05 USD par million |
| Clés Workers KV lues | 100 000 par jour | 10 millions par mois inclus, puis 0,50 USD par million |
| Clés Workers KV écrites, supprimées ou listées | 1 000 par jour chacune | 1 million par mois inclus, puis 5,00 USD par million chacune |
| Stockage et espaces de noms Workers KV | 1 Go ; 1 000 espaces de noms | 1 Go (+0,50 USD/Go-mois) ; 1 000 premiers espaces de noms (+0,10 USD par espace de noms supplémentaire et par mois) |
| Requêtes de base de données Hyperdrive | 100 000 par jour | Illimitées |
| Opérations standard de Queues (par tranche de message de 64 Ko) | 10 000 par jour (rétention de 24 heures ; 10 000 files) | 1 million par mois (+0,40 USD par million ; rétention par défaut de 4 jours, jusqu'à 14 jours ; 10 000 premières files incluses, +0,10 USD par file supplémentaire et par mois) |
| Étapes et stockage de Workflows | 3 000 étapes par jour ; 1 Go-mois (requêtes partagées avec les Workers) | 500 000 étapes par mois (+0,80 USD par tranche de 100 000) ; 1 Go-mois (+0,20 USD/Go-mois) |
| Lignes D1 lues | 5 millions par jour | 25 milliards par mois inclus, puis 0,001 USD par million |
| Lignes D1 écrites | 100 000 par jour | 50 millions par mois inclus, puis 1,00 USD par million |
| Stockage et bases D1 | 5 Go au total ; 10 bases | 5 Go (+0,75 USD/Go-mois) ; 100 000 bases (+0,10 USD par base supplémentaire et par mois) |

Cloudflare indique que Workers Logs passera à la tarification Cloudflare Observability à partir du 1er décembre 2026, et que la facturation des étapes et du stockage de Workflows commencera à la date annoncée dans le journal des modifications de facturation de Workflows.[4] Queues mesure les opérations sur chaque message individuel par tranche de 64 Ko (1 Ko étant défini comme 1 000 octets, avec environ 100 octets de métadonnées internes), de sorte qu'une livraison typique consomme trois opérations (écriture, lecture et suppression) sans frais de sortie.[4]

## Limites opérationnelles et de ressources de Cloudflare Workers

Cloudflare Workers applique des limites de compte, d'exécution, de réseau et de déploiement, à la fois sur le plan Workers Free et sur le plan Workers Paid.[5] Au 2026-11-23, Cloudflare énumère les principales limites de compte et de plateforme suivantes :[5]

| Limite | Workers Free | Workers Paid |
| --- | --- | --- |
| Requêtes quotidiennes | 100 000 par jour (réinitialisées à 00:00 UTC) | Aucune limite |
| Temps CPU par requête HTTP | 10 ms | 5 minutes (30 secondes par défaut) |
| Temps CPU par Cron Trigger | 10 ms | 5 minutes (intervalle inférieur à 1 heure) ; 15 minutes (intervalle d'1 heure ou plus) |
| Mémoire par isolat | 128 Mo | 128 Mo |
| Sous-requêtes par invocation | 50 (1 000 vers les services internes) | 10 000 (configurable jusqu'à 10 millions) |
| Connexions sortantes simultanées en attente d'en-têtes | 6 | 6 |
| Variables d'environnement par Worker (secrets et texte) | 64 (5 Ko chacune) | 128 (5 Ko chacune) |
| Taille du bundle du Worker (non compressé) | 64 MiB | 64 MiB |
| Temps de démarrage du Worker (portée globale) | 1 seconde | 1 seconde |
| Workers par compte | 100 | 500 |
| Conservation des versions | 30 jours (100 plus récentes conservées) | 30 jours (100 plus récentes conservées) |
| Cron Triggers par compte | 5 | 1 000 |
| Fichiers de ressources statiques par version de Worker | 20 000 (25 MiB par fichier) | 100 000 (25 MiB par fichier) |

Le temps CPU ne compte que l'exécution active du script et exclut le temps d'attente des E/S réseau, comme `fetch()`, les lectures KV ou les requêtes de base de données.[5] Cloudflare indique qu'un Worker moyen consomme environ 2,2 ms de temps CPU par requête, tandis que les charges plus lourdes, comme l'authentification, le rendu côté serveur ou l'analyse de charges utiles volumineuses, utilisent typiquement 10 à 20 ms.[5] Dépasser la limite quotidienne de requêtes du plan Workers Free déclenche l'erreur 1027 (les routes peuvent être configurées en « fail open » pour contourner le Worker, ou en « fail closed » pour renvoyer la page d'erreur).[5] Dépasser les limites de CPU ou de mémoire renvoie l'erreur 1102 (`exceededCpu` ou `exceededMemory` dans les analyses et Logpush), et dépasser la limite de démarrage globale de 1 seconde fait rejeter le déploiement avec le code d'erreur 10021.[5]

La limite de mémoire de 128 Mo couvre à la fois le tas JavaScript et les allocations WebAssembly de l'isolat entier, qui peut traiter plusieurs requêtes simultanément.[5] Lorsqu'un isolat dépasse 128 Mo, le runtime laisse les requêtes en cours se terminer et achemine les nouvelles requêtes vers un isolat neuf, n'annulant les requêtes entrantes que sous charge extrême.[5] Les Workers déclenchés par HTTP n'ont pas de limite stricte de durée réelle tant que le client reste connecté, et `ctx.waitUntil()` peut prolonger l'exécution jusqu'à 30 secondes après la fin d'une réponse ou la déconnexion d'un client ; les Cron Triggers, les Durable Object Alarms et les consommateurs de Queues sont plafonnés à 15 minutes de durée réelle.[5] Lors des mises à jour courantes du runtime, les processus sur la version précédente disposent de jusqu'à 20 minutes pour terminer les réponses HTTP en streaming et les WebSockets existants.[5]

Chaque requête de premier niveau (y compris les Workers invoqués via des liaisons de services) autorise jusqu'à six connexions sortantes simultanées en attente d'en-têtes de réponse, couvrant `fetch()`, KV, Cache, R2, Queues, `connect()` TCP et les WebSockets sortants ; les connexions supplémentaires sont mises en file d'attente jusqu'à la réception des en-têtes.[5] Les limites de requêtes et de réponses plafonnent les URL à 16 Ko et les en-têtes totaux de requête ou de réponse à 128 Ko chacun, sans limite de taille de corps de réponse appliquée (sous réserve des plafonds de cache CDN de 512 Mo pour les plans Free, Pro et Business, et de 5 Go pour Enterprise).[5] Les limites de corps de requête entrante dépendent du plan Cloudflare du domaine : 100 Mo sur Free et Pro, 200 Mo sur Business, et jusqu'à 5 Go en libre-service sur Enterprise (HTTP 413 en cas de dépassement), tandis que les corps HTTP sortants envoyés depuis des Durable Objects ou des Containers sont par défaut de 100 MiB.[5] Les limites de routage autorisent 1 000 routes par zone (50 pendant `wrangler dev --remote` ou les sessions Quick Editor), 100 domaines personnalisés par zone et 1 000 zones routées par Worker.[5] Les plateformes multi-locataires qui ont besoin de plus de 500 Workers peuvent utiliser Workers for Platforms, qui prend en charge un nombre illimité de Workers utilisateurs.[5]

## Historique de Cloudflare Workers et informations opérationnelles

Cloudflare Workers a été présenté le 29 septembre 2017 sur le blog de Cloudflare, pendant la Birthday Week, comme moyen d'exécuter des JavaScript Service Workers à la périphérie du réseau de Cloudflare.[12] Une mise à jour datée du 13 mars 2018 a ensuite été ajoutée à cette annonce de lancement pour signaler la disponibilité de la plateforme.[12] Cinq ans après le lancement initial, le 27 septembre 2022, Cloudflare a annoncé la première version bêta de `workerd`, publiant en open source le code JavaScript et WebAssembly du runtime de Cloudflare Workers sous licence Apache-2.0.[11]

Le 1er mars 2024, Cloudflare a migré des comptes de l'ancienne tarification Bundled vers le modèle d'utilisation Standard.[4] À partir de la date de compatibilité 2024-09-23, l'activation de `nodejs_compat` a amené Wrangler à injecter automatiquement les polyfills `unenv`.[9] Les stubs d'import seul pour les modules Node.js tels que `node:http2`, `node:vm`, `node:sqlite`, `node:child_process` et `node:worker_threads` sont activés avec `nodejs_compat` pour les dates de compatibilité du 2025-09-01 au 2026-03-17, et pour les dates du 2026-08-04 ou ultérieures, Workers active par défaut `nodejs_compat` et `nodejs_compat_v2`.[9] Cloudflare a par ailleurs programmé l'adoption de la tarification Cloudflare Observability par Workers Logs le 1er décembre 2026.[4]

Dans le dépôt annuel de [Cloudflare](https://mimirwiki.com/fr/wiki/cloudflare) pour l'exercice 2025, déposé auprès de la [SEC EDGAR](https://mimirwiki.com/fr/wiki/sec-edgar), l'entreprise indique que l'usage de ses solutions de développement par les clients, dont Cloudflare Workers, a ouvert un nouveau marché pour elle dans le stockage et le calcul, et qu'elle estime être de plus en plus en concurrence avec les fournisseurs de cloud public pour les charges de travail de stockage et de calcul.[2] Dans les mêmes facteurs de risque, Cloudflare a signalé un incident opérationnel en juin 2025, au cours duquel l'infrastructure de stockage tierce utilisée par le service Workers KV est tombée en panne, provoquant une interruption de service de plusieurs heures qui a affecté une partie des services et des clients de Cloudflare.[2] Cloudflare a indiqué que la panne de juin 2025 n'avait pas d'impact significatif sur son activité, ses résultats d'exploitation ou sa situation financière.[2]

## Questions fréquentes

### Comment Cloudflare Workers exécute-t-il du code à l'aide d'isolats V8 ?

Cloudflare Workers exécute le moteur JavaScript V8 au sein de processus système partagés et alloue à chaque application utilisateur un isolat V8 léger, doté d'une mémoire isolée. Une seule instance du runtime exécute des centaines, voire des milliers d'isolats et bascule entre eux, en ne payant le coût de démarrage du processus runtime qu'une fois par conteneur. La documentation de Cloudflare indique que les isolats démarrent environ cent fois plus vite et consomment un ordre de grandeur de mémoire de démarrage en moins qu'un processus Node.js dans un conteneur ou une machine virtuelle. [6]

### Qu'est-ce que workerd et sous quelle licence est-il distribué ?

workerd (prononcé « worker-dee ») est le runtime serveur JavaScript et WebAssembly open source fondé sur le même code que celui qui alimente Cloudflare Workers, distribué sous licence Apache-2.0. Cloudflare a annoncé sa première version bêta le 27 septembre 2022, destinée au développement local, à l'auto-hébergement d'applications Workers et au proxy HTTP programmable. Cloudflare précise que workerd seul nécessite un bac à sable externe, tel qu'une machine virtuelle, lorsqu'il exécute du code non fiable. [10][11]

### Combien coûte Cloudflare Workers ?

Au 2026-11-23, Cloudflare propose un plan Workers Free gratuit avec 100 000 requêtes par jour et 10 millisecondes de temps CPU par invocation, ainsi qu'un plan Workers Paid avec un minimum de compte mensuel de 5 USD. Selon le modèle d'utilisation Standard, Workers Paid inclut 10 millions de requêtes et 30 millions de millisecondes CPU par mois, facture 0,30 USD par million de requêtes supplémentaire et 0,02 USD par million de millisecondes CPU supplémentaire, et n'applique aucun frais de durée ni de bande passante sortante. Les requêtes pour les ressources statiques et les sous-requêtes initiées par les Workers sont gratuites. [4]

### Quelles sont les principales limites de ressources des plans Cloudflare Workers Free et Paid ?

Au 2026-11-23, les plans Workers Free et Workers Paid appliquent tous deux 128 Mo de mémoire par isolat, une taille de bundle Worker non compressé de 64 MiB, une limite de démarrage de 1 seconde et 6 connexions sortantes simultanées en attente d'en-têtes de réponse. Workers Free plafonne le trafic quotidien à 100 000 requêtes, le temps CPU HTTP à 10 ms, les sous-requêtes à 50 par requête, et le nombre de comptes à 100 Workers et 5 Cron Triggers. Workers Paid supprime le plafond quotidien de requêtes et porte les limites à 5 minutes de temps CPU HTTP (30 secondes par défaut), 10 000 sous-requêtes par requête (configurable jusqu'à 10 millions), 500 Workers et 1 000 Cron Triggers. [5]

### Quels langages de programmation Cloudflare Workers prend-il en charge ?

Au 2026-11-23, Cloudflare Workers fournit un support de premier plan pour JavaScript, TypeScript, Python (via Python Workers) et Rust. Comme le runtime exécute aussi WebAssembly (Wasm), les développeurs peuvent compiler d'autres langages, dont C, C++, Kotlin et Go, pour les exécuter sur Workers. [7]

### Cloudflare Workers prend-il en charge les API Node.js ?

Oui. Au 2026-11-23, Cloudflare Workers implémente nativement dans le runtime un sous-ensemble des API Node.js, dont Buffer, crypto, fs, http, https, net, path, process, stream, timers, url, util, zlib et AsyncLocalStorage, complété par les polyfills unenv de Wrangler et des modules stubs d'import seul. Pour les dates de compatibilité au 2026-08-04 ou ultérieures, nodejs_compat et nodejs_compat_v2 sont tous deux activés par défaut sans indicateur supplémentaire. [9]

## Phrases citables

- Cloudflare a annoncé Cloudflare Workers le 29 septembre 2017 sur le blog de Cloudflare. [12]
- Cloudflare Workers exécute le code utilisateur dans des isolats V8 hébergés au sein de processus runtime partagés sur le réseau mondial de Cloudflare. [6]
- Cloudflare a présenté la première version bêta de workerd, le runtime JavaScript et WebAssembly qui alimente Cloudflare Workers, sous licence Apache-2.0 le 27 septembre 2022. [10][11]
- Au 2026-11-23, Cloudflare Workers fournit un support de premier plan pour JavaScript, TypeScript, Python et Rust, ainsi que des cibles de compilation WebAssembly (Wasm) dont C, C++, Kotlin et Go. [7]
- Pour les dates de compatibilité au 2026-08-04 ou ultérieures, Cloudflare Workers active par défaut nodejs_compat et nodejs_compat_v2. [9]
- Au 2026-11-23, le plan Workers Free autorise 100 000 requêtes par jour et 10 millisecondes de temps CPU par invocation, tandis que le plan Workers Paid a un minimum mensuel de 5 USD et inclut 10 millions de requêtes et 30 millions de millisecondes CPU par mois, sans frais de sortie. [4]
- Au 2026-11-23, Cloudflare Workers applique une limite de mémoire de 128 Mo par isolat, une taille de Worker non compressée de 64 MiB et une limite de démarrage de 1 seconde, sur les plans Free et Paid. [5]
- Le dépôt annuel de Cloudflare pour l'exercice 2025 auprès de la SEC indique qu'une défaillance, en juin 2025, de l'infrastructure de stockage tierce utilisée par Workers KV a causé une interruption de service de plusieurs heures, sans impact financier significatif. [2]

## Chronologie

- 2017-09-29: Cloudflare annonce Cloudflare Workers sur le blog de Cloudflare, en présentant des JavaScript Service Workers exécutés à la périphérie du réseau de Cloudflare. [12]
- 2018-03-13: Cloudflare ajoute une mise à jour à l'article de lancement de Cloudflare Workers de septembre 2017, signalant la disponibilité du service. [12]
- 2022-09-27: Cloudflare annonce la première version bêta de workerd, ouvrant en source le runtime JavaScript et WebAssembly de Cloudflare Workers sous licence Apache-2.0. [11]
- 2024-03-01: Cloudflare migre les comptes Bundled Workers hérités vers le modèle d'utilisation Standard et applique une limite automatique de temps CPU de 50 millisecondes aux Bundled Workers migrés. [4]
- 2024-09-23: Cloudflare Workers commence à injecter automatiquement les polyfills Wrangler unenv lorsque nodejs_compat est activé à partir de cette date de compatibilité. [9]
- 2025-06: Une défaillance de l'infrastructure de stockage tierce utilisée par Workers KV provoque une interruption de service de plusieurs heures, signalée dans le dépôt annuel SEC de Cloudflare pour l'exercice 2025. [2]
- 2026-08-04: Cloudflare Workers active par défaut nodejs_compat et nodejs_compat_v2 pour les Workers configurés avec cette date de compatibilité ou une date ultérieure. [9]

## Sources

1. WinterTC. Ecma International (WinterTC). https://wintertc.org/ (consulté 2026-11-23; tier 1: government or public registry)
2. cloud-20251231. U.S. Securities and Exchange Commission (EDGAR). https://www.sec.gov/Archives/edgar/data/1477333/000147733326000016/cloud-20251231.htm (consulté 2026-11-23; tier 1: government or public registry)
3. Overview · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/ (consulté 2026-11-23; tier 3: official site)
4. Pricing · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/platform/pricing/ (consulté 2026-11-23; tier 3: official site)
5. Limits · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/platform/limits/ (consulté 2026-11-23; tier 3: official site)
6. How Workers works · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/reference/how-workers-works/ (consulté 2026-11-23; tier 3: official site)
7. Languages · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/languages/ (consulté 2026-11-23; tier 3: official site)
8. Runtime APIs · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/runtime-apis/ (consulté 2026-11-23; tier 3: official site)
9. Node.js compatibility · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/runtime-apis/nodejs/ (consulté 2026-11-23; tier 3: official site)
10. GitHub - cloudflare/workerd: The JavaScript / Wasm runtime that powers Cloudflare Workers · GitHub. Cloudflare (GitHub). https://github.com/cloudflare/workerd (consulté 2026-11-23; tier 3: official site)
11. Introducing workerd: the Open Source Workers runtime | Cloudflare Blog. The Cloudflare Blog. publié 2022-09-27. https://blog.cloudflare.com/workerd-open-source-workers-runtime/ (consulté 2026-11-23; tier 3: official site)
12. Introducing Cloudflare Workers: Run JavaScript Service Workers at the Edge | Cloudflare Blog. The Cloudflare Blog. publié 2017-09-29. https://blog.cloudflare.com/introducing-cloudflare-workers/ (consulté 2026-11-23; tier 3: official site)

## Citer cette page

Mimirwiki. "Cloudflare Workers." Version 2c3d2608, 2026-11-25. https://mimirwiki.com/fr/wiki/cloudflare-workers
