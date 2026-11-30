---
title: "nginx"
subtitle: "Serveur web asynchrone open source à hautes performances, proxy inverse, répartiteur de charge et proxy de messagerie"
canonical_url: https://mimirwiki.com/fr/wiki/nginx
language: fr
page_class: entity
revision_sha256: 1a731bf05acd8a37538c5bdc9c07641cedbf9a79c498c0a1d4d31a0eb792ac58
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/fr/wiki/nginx.md
  txt: https://mimirwiki.com/fr/wiki/nginx.txt
  json: https://mimirwiki.com/fr/wiki/nginx.json
  jsonld: https://mimirwiki.com/fr/wiki/nginx.jsonld
translations:
  en: https://mimirwiki.com/wiki/nginx
  ko: https://mimirwiki.com/ko/wiki/nginx
  ja: https://mimirwiki.com/ja/wiki/nginx
  zh: https://mimirwiki.com/zh/wiki/nginx
  es: https://mimirwiki.com/es/wiki/nginx
  de: https://mimirwiki.com/de/wiki/nginx
  pt: https://mimirwiki.com/pt/wiki/nginx
  ru: https://mimirwiki.com/ru/wiki/nginx
  it: https://mimirwiki.com/it/wiki/nginx
  hi: https://mimirwiki.com/hi/wiki/nginx
  ar: https://mimirwiki.com/ar/wiki/nginx
---

# nginx

> Au 23 novembre 2026, les versions open source courantes sont nginx 1.31.10 (branche principale, publiée ce jour-là) et 1.30.8 (branche stable). Elles corrigent CVE-2026-132779, une vulnérabilité de gravité moyenne liée à une utilisation excessive du processeur avec `ssl_early_data` sous TLS 1.3. Les versions 1.31.9 et 1.30.7, publiées le 18 novembre, ont corrigé dix vulnérabilités, dont neuf concernaient la branche stable. Parmi elles, CVE-2026-123007 et CVE-2026-123633 permettaient l'exécution de code à distance sans authentification via HTTP/2 et ont reçu des scores de 9,2 (critique) en CVSS v4.0 et de 8,1 (élevé) en CVSS v3.1.

nginx (stylisé NGINX et prononcé « engine-x ») est un logiciel open source à architecture événementielle qui fait office de serveur web HTTP, de proxy inverse, de répartiteur de charge applicative, de cache de contenu et de proxy de messagerie. Créé par Igor Sysoev, il a été rendu public en octobre 2004. Distribué sous licence BSD à deux clauses et maintenu par F5, Inc. depuis son acquisition de NGINX, Inc. en 2019, nginx repose sur une architecture asynchrone composée d'un processus maître et de processus de travail, conçue pour gérer des dizaines de milliers de connexions simultanées avec un faible surcoût en mémoire.

**Aussi connu sous le nom de:** NGINX, Engine-X, NGINX Open Source, NGINX Plus

## Faits clés

- **Auteur d'origine et propriétaire:** Igor Sysoev (2004) et F5, Inc. (depuis mai 2019) [1]
- **Licence:** Licence BSD à deux clauses [1]
- **Dernières versions:** 1.31.10 (branche principale, publiée le 23 novembre 2026) et 1.30.8 (branche stable) (au 2026-11-23) [2]
- **Mises à jour de sécurité de novembre 2026:** Les versions 1.31.10 et 1.30.8 corrigent CVE-2026-132779 (utilisation excessive du processeur avec ssl_early_data). Les versions 1.31.9 et 1.30.7 (18 novembre) ont corrigé dix vulnérabilités, dont CVE-2026-123007 et CVE-2026-123633, deux failles d'exécution de code à distance via HTTP/2 notées 9,2 en CVSS. (au 2026-11-23) [3]

## Informations de base

- **Auteur d'origine:** Igor Sysoev [1]
- **Responsable de la maintenance:** F5, Inc. (équipe produit NGINX) [1]
- **Première publication:** 4 octobre 2004 (version 0.1.0) [1]
- **Version de la branche principale (novembre 2026):** 1.31.10 (23 novembre 2026) (au 2026-11-23) [3]
- **Version de la branche stable (novembre 2026):** 1.30.8 (signalée comme non vulnérable à CVE-2026-132779, comme la version 1.31.10) (au 2026-11-23) [2]
- **Langage de programmation:** C [1]
- **Licence:** Licence BSD à deux clauses [1]
- **Protocoles pris en charge:** HTTP/1.x, HTTP/2, HTTP/3 (QUIC), TLS/SSL, FastCGI, uwsgi, SCGI, gRPC, IMAP/POP3/SMTP, TCP/UDP [1]

## Présentation et architecture asynchrone événementielle

nginx a été conçu en 2002 par l'ingénieur logiciel russe Igor Sysoev pour résoudre le **problème C10k**, qui consiste à gérer au moins 10 000 connexions clientes simultanées sur un seul serveur. Son code source a été publié sous licence BSD à deux clauses le 4 octobre 2004 [1]. Alors que les serveurs web traditionnels peuvent affecter un thread ou un processus à chaque connexion, nginx utilise un seul **processus maître** privilégié, chargé de lire les fichiers de configuration, d'ouvrir les ports privilégiés et de gérer le cycle de vie des processus de travail. Il utilise également un ou plusieurs **processus de travail** monothreads sans privilèges, ainsi que, facultativement, des processus de chargement et de gestion du cache [1].

Chaque processus de travail exécute une boucle événementielle asynchrone et non bloquante qui s'appuie sur les mécanismes de notification du noyau propres au système d'exploitation (`epoll` sous Linux, `kqueue` sous FreeBSD et macOS, et les ports d'événements sous Solaris) [1]. Comme les processus de travail ne créent pas de thread système pour chaque connexion et ne se bloquent pas sur les entrées-sorties disque ou réseau, nginx peut servir des ressources statiques, assurer la terminaison TLS 1.3, multiplexer des flux HTTP/2 et HTTP/3 (QUIC), relayer le trafic gRPC et WebSocket et répartir la charge entre les serveurs d'applications en amont (contextes `http`, `stream` et `mail`), avec une consommation de mémoire déterministe [1]. En mai 2019, **F5, Inc.**, fournisseur de solutions de mise à disposition d'applications, a acquis NGINX, Inc. et poursuivi le développement de NGINX Open Source (`nginx.org`) et de la distribution commerciale NGINX Plus [1][2].

## Branches de publication principale 1.31.x et stable 1.30.x

Le projet nginx maintient en parallèle deux branches de publication open source sur `nginx.org` [1][2]. - **Branche principale** (numéros de version mineure impairs, actuellement **1.31.x**, avec la version **1.31.10** au 23 novembre 2026). Elle reçoit l'ensemble des nouvelles fonctionnalités, des améliorations de protocoles, des corrections de bogues et des correctifs de sécurité [2][3]. - **Branche stable** (numéros de version mineure pairs, actuellement **1.30.x**, avec la version **1.30.8** en novembre 2026). Issue chaque année de la branche principale, elle reçoit les corrections de bogues critiques et les correctifs de sécurité rétroportés, tout en préservant la compatibilité ascendante des API de modules [1][2].

Le **18 novembre 2026**, le projet a publié **nginx 1.31.9** et **nginx 1.30.7** pour corriger, dans le cadre d'une publication coordonnée, dix vulnérabilités répertoriées dans le catalogue CVE sur la branche principale, dont neuf touchaient également la branche stable 1.30.x. Elles concernaient HTTP/2, HTTP/3, le traitement par le proxy en amont, le résolveur DNS asynchrone, le module proxy de messagerie, le traitement des URI par `try_files` et `alias`, ainsi que le traitement TLS/SNI dans `stream` [2][3]. Cinq jours plus tard, le **23 novembre 2026**, le projet a publié **nginx 1.31.10**. La page des avis de sécurité de `nginx.org` indique que les versions **1.31.10+** et **1.30.8+** ne sont pas vulnérables à **CVE-2026-132779**, une faille de gravité moyenne qui touchait les versions `1.21.4-1.31.9` et permettait à un client de provoquer une utilisation excessive du processeur lorsque la directive `ssl_early_data` était utilisée avec TLS 1.3. Cette publication a également corrigé un bogue susceptible d'entraîner une utilisation excessive du processeur lors de connexions SSL aux serveurs en amont [2][3].

## Avis de sécurité de novembre 2026 et failles d'exécution de code à distance via HTTP/2

Dans ses mises à jour des 18 et 23 novembre 2026, le projet nginx a annoncé la correction de onze vulnérabilités dans la branche principale 1.31.x et la branche stable 1.30.x [2][3]. Pour la mise à jour du 18 novembre (1.31.9 et 1.30.7), les chercheurs en sécurité du cloud de **Wiz Research** ont décrit deux vulnérabilités critiques permettant l'exécution de code à distance sans authentification via HTTP/2, **CVE-2026-123007** et **CVE-2026-123633**. La National Vulnerability Database (NVD) du NIST attribue à chacune un **score de base CVSS v4.0 de 9,2 (critique)** et un **score de base CVSS v3.1 de 8,1 (élevé)**. Les avis de la communauté les désignent sous les noms **nginx2root** et **nginx2shell** [4][5][6][8].

| Identifiant CVE | Module et versions concernés | Nature de la vulnérabilité | Gravité et versions corrigées |
| --- | --- | --- | --- |
| **CVE-2026-132779** | TLS 1.3 `ssl_early_data` (nginx 1.21.4 à 1.31.9) | Lorsque la directive `ssl_early_data` est utilisée, un client peut provoquer une utilisation excessive du processeur [2][3]. | Moyenne (`nginx.org`). Corrigée dans les versions 1.31.10+ et 1.30.8+. |
| **CVE-2026-123007** | `ngx_http_v2_module` (nginx 1.9.5 à 1.31.8, faille présente depuis dix ans) | Un passage sous la borne inférieure dans le calcul de la fenêtre de contrôle de flux HTTP/2 `send_window` peut provoquer un débordement de tampon sur le tas (`CWE-191`, `CWE-122`) [2][4][6]. | CVSS v4.0 : 9,2 (critique). CVSS v3.1 : 8,1 (élevé). Corrigée dans les versions 1.31.9+ et 1.30.7+. |
| **CVE-2026-123633** | `ngx_http_v2_module` et proxy vers un serveur en amont (1.19.7 à 1.31.8) | Utilisation de mémoire après libération (`CWE-416`) dans le traitement des connexions HTTP/2 relayées vers un serveur en amont [2][5][6]. | CVSS v4.0 : 9,2 (critique). CVSS v3.1 : 8,1 (élevé). Corrigée dans les versions 1.31.9+ et 1.30.7+. |
| **CVE-2026-121810** | `ngx_http_v3_module` (1.25.0 à 1.31.8) | Utilisation de mémoire après libération lors du traitement de HTTP/3 sur QUIC [2][3]. | Moyenne (`nginx.org`). Corrigée dans les versions 1.31.9+ et 1.30.7+. |
| **CVE-2026-123634** | Résolveur DNS asynchrone du noyau (`resolver`, 0.6.18 à 1.31.8) | Utilisation de mémoire après libération dans la résolution de noms pour les sous-requêtes [2][3]. | Moyenne (`nginx.org`). Corrigée dans les versions 1.31.9+ et 1.30.7+. |
| **CVE-2026-113425** | `ngx_mail_module` (0.5.33 à 1.31.8) | Utilisation de mémoire après libération dans le module proxy de messagerie [2][3]. | Majeure (`nginx.org`). Corrigée dans les versions 1.31.9+ et 1.30.7+. |

Les cinq autres vulnérabilités corrigées le 18 novembre 2026 dans nginx 1.31.9, dont quatre dans 1.30.7, sont **CVE-2026-125283** (débordement de tampon dans le traitement des directives `try_files` et `alias`), **CVE-2026-120967** (contournement de la vérification du certificat SSL client lors des négociations SSL synchrones dans `stream`), **CVE-2026-120993** (déréférencement d'un pointeur nul et erreur de segmentation dans un processus de travail lors du traitement du protocole PROXY v2 avec chargement dynamique de certificats SSL, dans les versions 1.31.4 à 1.31.8 de la branche principale), **CVE-2026-123640** (validation insuffisante des messages ClientHello mal formés dans `ngx_stream_ssl_preread_module`) et **CVE-2026-118899** (boucle infinie dans un processus de travail lors de la lecture du corps des requêtes clientes via SSL/TLS 1.3) [2][3].

Le journal des modifications de nginx attribue la découverte de CVE-2026-123007 à Xint.io et celle de CVE-2026-123633 à Albert, de Vexera AI [3].

## Analyse technique de CVE-2026-123007 et CVE-2026-123633

Parmi les avis de novembre 2026, **CVE-2026-123007** et **CVE-2026-123633** ont fait l'objet d'alertes urgentes du Center for Internet Security (avis CIS `2026-136`) et de Wiz Research, car elles permettent l'exécution de code à distance sans authentification sur des déploiements HTTP/2 standard [6][7][8]. - **CVE-2026-123007 (débordement de tampon sur le tas dans le contrôle de flux HTTP/2, présent depuis dix ans)**. La faille remonte à l'introduction de `ngx_http_v2_module` dans nginx 1.9.5 en septembre 2015 et concerne les blocs de configuration de serveur où `http2` est activé [4][6][8]. Elle tient à un passage sous la borne inférieure dans le calcul de `send_window`, qui peut entraîner un débordement de tampon sur le tas dans un processus de travail nginx [4][6]. - **CVE-2026-123633 (utilisation de mémoire après libération dans le proxy HTTP/2 vers un serveur en amont)**. La faille concerne les serveurs qui activent HTTP/2 et relaient les requêtes vers un serveur en amont, une configuration courante des contrôleurs Ingress, des passerelles d'API et des proxys inverses [5][6]. Elle peut entraîner la réutilisation d'une zone mémoire déjà libérée dans le tas d'un processus de travail [5][6].

La corruption de la mémoire peut permettre l'exécution de code arbitraire avec les privilèges du compte sous lequel s'exécute le processus de travail nginx [6][8].

**Correction**. Les administrateurs doivent passer à **nginx 1.31.10+** (branche principale) ou à **nginx 1.30.8+** (branche stable). Ces versions intègrent les correctifs du 18 novembre (`1.31.9+` et `1.30.7+`) ainsi que celui du 23 novembre pour `CVE-2026-132779` [2][3][7]. Si la mise à niveau doit être différée, les mesures temporaires consistent à désactiver `http2`, `http3` et `ssl_early_data` sur les points d'écoute exposés à du trafic non fiable, à supprimer les configurations dynamiques `resolver` inutilisées et à vérifier que les processus de travail nginx s'exécutent sous un compte sans privilèges, distinct de `root` [2][3][6][7].

## Questions fréquentes

### Quelles sont les dernières versions de nginx au 23 novembre 2026 ?

Au 23 novembre 2026, les dernières versions open source de nginx sont la 1.31.10 pour la branche principale, dont la publication à cette date figure dans le journal CHANGES, et la 1.30.8 pour la branche stable, que la page des avis de sécurité indique comme non vulnérable à CVE-2026-132779, comme les versions 1.31.10 et ultérieures. Elles corrigent CVE-2026-132779, une faille entraînant une utilisation excessive du processeur avec ssl_early_data sous TLS 1.3. Elles succèdent aux versions 1.31.9 et 1.30.7 du 18 novembre 2026, qui ont corrigé dix vulnérabilités répertoriées dans le catalogue CVE. [2][3]

### Qu'est-ce que la faille CVE-2026-132779 corrigée dans nginx 1.31.10 et 1.30.8 ?

CVE-2026-132779 est une vulnérabilité de gravité moyenne rendue publique le 23 novembre 2026. Elle touche les versions 1.21.4 à 1.31.9 de nginx. Lorsque la directive ssl_early_data est activée sous TLS 1.3, un client peut provoquer une utilisation excessive du processeur. La faille est corrigée dans nginx 1.31.10+ et 1.30.8+. [2][3]

### Que sont les failles CVE-2026-123007 et CVE-2026-123633 dans nginx ?

CVE-2026-123007 et CVE-2026-123633 sont deux vulnérabilités critiques de corruption de mémoire dans HTTP/2, analysées par Wiz Research et corrigées dans nginx 1.31.9 et 1.30.7 le 18 novembre 2026. Leurs scores sont de 9,2 en CVSS v4.0 et de 8,1 en CVSS v3.1. CVE-2026-123007, présente depuis dix ans à partir de nginx 1.9.5, associe un passage sous la borne inférieure dans le calcul de la fenêtre de contrôle de flux HTTP/2 send_window à un débordement de tampon sur le tas. CVE-2026-123633 correspond à une utilisation de mémoire après libération lors du relais de connexions HTTP/2 vers un serveur en amont. [2][4][5][6]

### Quelle est la différence entre la branche principale et la branche stable de nginx ?

La branche principale de nginx, dont les numéros de version mineure sont impairs (par exemple 1.31.x), reçoit toutes les nouvelles fonctionnalités, corrections de bogues et mises à jour de sécurité. L'équipe nginx la recommande pour la plupart des déploiements. La branche stable, dont les numéros de version mineure sont pairs (par exemple 1.30.x), reçoit uniquement les corrections de bogues critiques et les correctifs de sécurité rétroportés, afin de préserver la compatibilité des modules tiers. [1][2]

### Comment les administrateurs peuvent-ils atténuer les vulnérabilités de novembre 2026 s'ils ne peuvent pas mettre nginx à niveau immédiatement ?

Le seul correctif complet consiste à passer à nginx 1.31.10+ ou 1.30.8+. À titre provisoire, les administrateurs peuvent désactiver HTTP/2, HTTP/3 et ssl_early_data sur les points d'écoute publics et vérifier que les processus de travail nginx sont configurés pour s'exécuter sous un compte distinct de root. [2][3][6][7]

## Phrases citables

- Le 23 novembre 2026, le projet nginx a publié la version 1.31.10 de la branche principale pour corriger CVE-2026-132779. Cette faille de gravité moyenne concernait les versions 1.21.4 à 1.31.9 et entraînait une utilisation excessive du processeur avec ssl_early_data sous TLS 1.3. La page security_advisories.html indique que les versions 1.31.10+ et 1.30.8+ ne sont pas vulnérables. [2][3]
- Le projet nginx a publié la version 1.31.9 de la branche principale et la version 1.30.7 de la branche stable le 18 novembre 2026, corrigeant dix vulnérabilités dans la 1.31.9 et neuf dans la 1.30.7. [2][3]
- CVE-2026-123007 et CVE-2026-123633 sont des vulnérabilités HTTP/2 qui permettent l'exécution de code à distance sans authentification. La NVD leur attribue un score de base de 9,2 (critique) en CVSS v4.0 et de 8,1 (élevé) en CVSS v3.1. [4][5][6]
- CVE-2026-123007 associe un passage sous la borne inférieure d'un entier à un débordement de tampon sur le tas dans le traitement de send_window par ngx_http_v2_module. Elle touchait les versions 1.9.5 à 1.31.8 de nginx sur la branche principale et jusqu'à la version 1.30.6 sur la branche stable. [2][4][6]
- Igor Sysoev a publié nginx pour la première fois le 4 octobre 2004 sous licence BSD à deux clauses. F5, Inc. en assure la maintenance depuis mai 2019. [1]

## Chronologie

- 2004-10-04: Igor Sysoev publie nginx 0.1.0 sous licence BSD à deux clauses. [1]
- 2015-09: nginx 1.9.5 introduit le module ngx_http_v2_module pour la prise en charge de HTTP/2. Le module contient déjà le défaut de traitement de send_window qui sera identifié sous le numéro CVE-2026-123007. [2][6]
- 2019-05: F5, Inc. finalise l'acquisition de NGINX, Inc. [1]
- 2026-11-18: Le projet nginx publie les versions 1.31.9 (branche principale) et 1.30.7 (branche stable), qui corrigent dix vulnérabilités. Parmi elles figurent CVE-2026-123007 et CVE-2026-123633, deux failles d'exécution de code à distance via HTTP/2 notées 9,2 en CVSS, ainsi que CVE-2026-121810, CVE-2026-123634, CVE-2026-113425 et CVE-2026-125283. [2][3][6]
- 2026-11-23: Le projet nginx publie la version 1.31.10 de la branche principale. Elle corrige CVE-2026-132779, liée à une utilisation excessive du processeur avec ssl_early_data sous TLS 1.3, ainsi qu'un bogue d'utilisation du processeur lors de connexions SSL aux serveurs en amont. La page security_advisories.html signale les versions 1.31.10+ et les versions stables 1.30.8+ comme non vulnérables. [2][3]

## Sources

1. nginx news and official project documentation. nginx.org / F5, Inc.. https://nginx.org/en/ (consulté 2026-11-23; tier 3: official site)
2. nginx security advisories. nginx.org. publié 2026-11-23. https://nginx.org/en/security_advisories.html (consulté 2026-11-23; tier 3: official site)
3. Changes with nginx 1.31.10 (23 Nov 2026) and 1.31.9 (18 Nov 2026). nginx.org. publié 2026-11-23. https://nginx.org/en/CHANGES (consulté 2026-11-23; tier 3: official site)
4. NVD - CVE-2026-123007 Detail (nginx HTTP/2 send_window integer underflow and heap-based buffer overflow). National Vulnerability Database (NIST). publié 2026-11-18. https://nvd.nist.gov/vuln/detail/CVE-2026-123007 (consulté 2026-11-23; tier 1: government or public registry)
5. NVD - CVE-2026-123633 Detail (nginx HTTP/2 upstream proxy worker_connections use-after-free). National Vulnerability Database (NIST). publié 2026-11-18. https://nvd.nist.gov/vuln/detail/CVE-2026-123633 (consulté 2026-11-23; tier 1: government or public registry)
6. Unauthenticated Remote Code Execution in NGINX: CVE-2026-123633 and CVE-2026-123007 | Wiz Blog. Wiz Research. publié 2026-11-18. https://www.wiz.io/blog/nginx-http2-rce-vulnerabilities (consulté 2026-11-23; tier 3: official site)
7. Multiple Vulnerabilities in NGINX Could Allow for Remote Code Execution (CIS Advisory 2026-136). Center for Internet Security (CIS). publié 2026-11-19. https://www.cisecurity.org/advisory/multiple-vulnerabilities-in-nginx-could-allow-for-remote-code-execution_2026-136 (consulté 2026-11-23; tier 2: academic or news)
8. 10-Year-Old NGINX HTTP/2 Flaw Lets Unauthenticated Attackers Execute Code on Servers. The Hacker News. publié 2026-11-19. https://thehackernews.com/2026/11/10-year-old-nginx-http2-flaw-lets.html (consulté 2026-11-23; tier 2: academic or news)

## Citer cette page

Mimirwiki. "nginx." Version 1a731bf0, 2026-11-23. https://mimirwiki.com/fr/wiki/nginx
