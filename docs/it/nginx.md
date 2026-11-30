---
title: "nginx"
subtitle: "Server web asincrono open source ad alte prestazioni, reverse proxy, bilanciatore del carico e proxy per la posta elettronica"
canonical_url: https://mimirwiki.com/it/wiki/nginx
language: it
page_class: entity
revision_sha256: 4921eb4974c21ffce5b8cd21879bdc092ea175e4d1c98b991f733be244e2afd4
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/it/wiki/nginx.md
  txt: https://mimirwiki.com/it/wiki/nginx.txt
  json: https://mimirwiki.com/it/wiki/nginx.json
  jsonld: https://mimirwiki.com/it/wiki/nginx.jsonld
translations:
  en: https://mimirwiki.com/wiki/nginx
  ko: https://mimirwiki.com/ko/wiki/nginx
  ja: https://mimirwiki.com/ja/wiki/nginx
  zh: https://mimirwiki.com/zh/wiki/nginx
  es: https://mimirwiki.com/es/wiki/nginx
  de: https://mimirwiki.com/de/wiki/nginx
  fr: https://mimirwiki.com/fr/wiki/nginx
  pt: https://mimirwiki.com/pt/wiki/nginx
  ru: https://mimirwiki.com/ru/wiki/nginx
  hi: https://mimirwiki.com/hi/wiki/nginx
  ar: https://mimirwiki.com/ar/wiki/nginx
---

# nginx

> Al 23 novembre 2026, i rami di rilascio open source attuali di nginx sono la 1.31.10 (mainline, rilasciata il 23 novembre 2026) e la 1.30.8 (stable), che correggono CVE-2026-132779 (gravità media: con la direttiva ssl_early_data in TLS 1.3 un client può causare un consumo eccessivo di CPU). Seguono le release del 18 novembre 2026, la 1.31.9 (mainline) e la 1.30.7 (stable), che correggono 10 vulnerabilità di sicurezza, tra cui due gravi vulnerabilità di esecuzione remota di codice (RCE) in HTTP/2, senza autenticazione, valutate CVSS v4.0 9.2 (Critica) / CVSS v3.1 8.1 (Alta): CVE-2026-123007 (integer underflow e heap buffer overflow in send_window di HTTP/2, presente da 10 anni e introdotto in nginx 1.9.5) e CVE-2026-123633 (use-after-free nel proxy upstream HTTP/2 con worker_connections).

nginx (scritto NGINX e pronunciato «engine-x») è un server web HTTP open source basato su eventi, reverse proxy, bilanciatore del carico per applicazioni, cache dei contenuti e server proxy per la posta elettronica, creato originariamente da Igor Sysoev e rilasciato pubblicamente nell'ottobre 2004. Distribuito con licenza BSD a 2 clausole e mantenuto da F5, Inc. dall'acquisizione di NGINX, Inc. nel 2019, nginx utilizza un'architettura asincrona a processi master-worker progettata per gestire decine di migliaia di connessioni simultanee con un consumo di memoria minimo.

**Noto anche come:** NGINX, Engine-X, NGINX Open Source, NGINX Plus

## Fatti chiave

- **Autore originale e proprietario:** Igor Sysoev (2004); F5, Inc. (da maggio 2019) [1]
- **Licenza:** Licenza BSD a 2 clausole [1]
- **Ultime release:** 1.31.10 (mainline, rilasciata il 23 novembre 2026) e 1.30.8 (stable) (al 2026-11-23) [2]
- **Aggiornamenti di sicurezza di novembre 2026:** 1.31.10 / 1.30.8 correggono CVE-2026-132779 (consumo di CPU con ssl_early_data); 1.31.9 / 1.30.7 (18 novembre) hanno corretto 10 CVE, tra cui le RCE in HTTP/2 con CVSS 9.2 CVE-2026-123007 e CVE-2026-123633 (al 2026-11-23) [3]

## Dati essenziali

- **Autore originale:** Igor Sysoev [1]
- **Manutentore:** F5, Inc. (NGINX Product Group) [1]
- **Prima release pubblica:** 4 ottobre 2004 (versione 0.1.0) [1]
- **Release mainline (novembre 2026):** 1.31.10 (23 novembre 2026) (al 2026-11-23) [3]
- **Release stable (novembre 2026):** 1.30.8 (indicata come non vulnerabile a CVE-2026-132779 insieme alla 1.31.10) (al 2026-11-23) [2]
- **Linguaggio di scrittura:** C [1]
- **Licenza:** Licenza BSD a 2 clausole [1]
- **Protocolli supportati:** HTTP/1.x, HTTP/2, HTTP/3 (QUIC), TLS/SSL, FastCGI, uwsgi, SCGI, gRPC, IMAP/POP3/SMTP, TCP/UDP [1]

## Panoramica e architettura asincrona basata su eventi

nginx è stato progettato nel 2002 dall'ingegnere del software russo Igor Sysoev per risolvere il **problema C10k** (gestire oltre 10.000 connessioni client simultanee su un singolo server) e reso open source con licenza BSD a 2 clausole il 4 ottobre 2004 [1]. A differenza dei tradizionali server web con un thread o un processo per connessione, nginx impiega un singolo **processo master** con privilegi (responsabile della lettura dei file di configurazione, dell'associazione delle porte privilegiate e della gestione del ciclo di vita dei worker) e uno o più **processi worker** non privilegiati e monothread (oltre a processi opzionali per il caricamento e la gestione della cache) [1].

Ogni processo worker esegue un ciclo di eventi asincrono e non bloccante, basato sui meccanismi di notifica del kernel specifici di ciascun sistema operativo (`epoll` su Linux, `kqueue` su FreeBSD e macOS, ed event ports su Solaris) [1]. Poiché i processi worker non creano nuovi thread del sistema operativo né si bloccano in attesa di I/O su disco o di rete per ogni connessione, nginx serve asset statici, termina TLS 1.3, multiplexa stream HTTP/2 e HTTP/3 (QUIC), fa da proxy per il traffico gRPC e WebSocket e bilancia il carico verso server applicativi upstream (contesti `http`, `stream` e `mail`) con un utilizzo di memoria deterministico [1]. Nel maggio 2019 il fornitore di application delivery **F5, Inc.** ha acquisito NGINX, Inc., proseguendo lo sviluppo sia di NGINX Open Source (`nginx.org`) sia della distribuzione commerciale NGINX Plus [1][2].

## Rami di rilascio: mainline 1.31.x e stable 1.30.x

Il progetto nginx mantiene due rami di rilascio open source paralleli su `nginx.org` [1][2]: - **Ramo mainline** (numeri di versione minore dispari, attualmente **1.31.x**, alla **1.31.10** al 23 novembre 2026): riceve tutte le nuove funzionalità, i miglioramenti dei protocolli, le correzioni di bug e le patch di sicurezza [2][3]. - **Ramo stable** (numeri di versione minore pari, attualmente **1.30.x**, alla **1.30.8** a novembre 2026): derivato ogni anno dal ramo mainline; riceve correzioni critiche di bug e backport di sicurezza senza introdurre modifiche incompatibili all'API dei moduli [1][2].

Il **18 novembre 2026** il progetto ha rilasciato **nginx 1.31.9** e **nginx 1.30.7** per risolvere un lotto coordinato di 10 Common Vulnerabilities and Exposures (CVE) nella mainline 1.31.9 (9 delle quali interessavano anche la stable 1.30.x), che riguardano HTTP/2, HTTP/3, la gestione dei proxy upstream, il resolver DNS asincrono, il modulo proxy per la posta, la gestione degli URI di `try_files`/`alias` e l'elaborazione TLS/SNI di `stream` [2][3]. Cinque giorni dopo, il **23 novembre 2026**, il progetto ha rilasciato **nginx 1.31.10** (con la pagina degli avvisi di sicurezza di `nginx.org` che elenca le versioni **1.31.10+** e **1.30.8+** come non vulnerabili) per correggere **CVE-2026-132779** (un difetto di gravità media che interessa le versioni `1.21.4-1.31.9`, in cui l'uso della direttiva `ssl_early_data` in TLS 1.3 può consentire a un client di causare un consumo eccessivo di CPU) e un bug per cui nginx poteva monopolizzare la CPU se venivano usate connessioni SSL verso i backend [2][3].

## Avvisi di sicurezza di novembre 2026 e difetti RCE in HTTP/2

Con gli aggiornamenti del 18 e del 23 novembre 2026, il progetto nginx ha reso note 11 vulnerabilità corrette nei rami mainline 1.31.x e stable 1.30.x [2][3]. Nell'aggiornamento del 18 novembre (1.31.9 e 1.30.7), i ricercatori di sicurezza cloud di **Wiz Research** hanno descritto due gravi vulnerabilità di esecuzione remota di codice in HTTP/2, senza autenticazione, **CVE-2026-123007** e **CVE-2026-123633**, entrambe con un **punteggio base CVSS v4.0 di 9.2 (Critica)** e un **punteggio base CVSS v3.1 di 8.1 (Alta)** nel National Vulnerability Database (NVD) del NIST, e indicate nelle segnalazioni della comunità con i soprannomi **nginx2root** / **nginx2shell** [4][5][6][8]:

| Identificativo CVE | Modulo e versioni interessate | Meccanismo della vulnerabilità | Gravità / Corretta in |
| --- | --- | --- | --- |
| **CVE-2026-132779** | `ssl_early_data` di TLS 1.3 (nginx 1.21.4 - 1.31.9) | Con la direttiva `ssl_early_data`, un client potrebbe causare un consumo eccessivo di CPU [2][3]. | Media (`nginx.org`); corretta in 1.31.10+, 1.30.8+ |
| **CVE-2026-123007** | `ngx_http_v2_module` (nginx 1.9.5 - 1.31.8; difetto di 10 anni) | Integer underflow nella contabilizzazione del controllo di flusso `send_window` di HTTP/2 tramite frame `SETTINGS` e `WINDOW_UPDATE` costruiti ad arte, che porta a un heap-based buffer overflow (`CWE-191`, `CWE-122`) [2][4][6]. | CVSS v4.0: 9.2 Critica / v3.1: 8.1 Alta; corretta in 1.31.9+, 1.30.7+ |
| **CVE-2026-123633** | `ngx_http_v2_module` + proxy upstream (1.19.7 - 1.31.8) | Use-after-free (`CWE-416`) attivata quando una connessione client HTTP/2 fa da proxy verso un backend upstream mentre `worker_connections` è esaurito [2][5][6]. | CVSS v4.0: 9.2 Critica / v3.1: 8.1 Alta; corretta in 1.31.9+, 1.30.7+ |
| **CVE-2026-121810** | `ngx_http_v3_module` (1.25.0 - 1.31.8) | Use-after-free nell'elaborazione QUIC di HTTP/3 quando `worker_connections` è esaurito [2][3]. | Media (`nginx.org`); corretta in 1.31.9+, 1.30.7+ |
| **CVE-2026-123634** | `resolver` DNS asincrono del core (0.6.18 - 1.31.8) | Use-after-free durante la risoluzione simultanea di nomi nelle subrequest quando `resolver` è configurato [2][3]. | Media (`nginx.org`); corretta in 1.31.9+, 1.30.7+ |
| **CVE-2026-113425** | `ngx_mail_module` (0.5.33 - 1.31.8) | Use-after-free nel modulo proxy per la posta [2][3]. | Alta (`nginx.org`); corretta in 1.31.9+, 1.30.7+ |

Le restanti cinque vulnerabilità corrette il 18 novembre 2026 in nginx 1.31.9 (quattro in 1.30.7) sono **CVE-2026-125283** (un buffer overflow combinando le direttive `try_files` e `alias`), **CVE-2026-120967** (aggiramento della verifica del certificato client SSL tramite SNI negli handshake SSL sincroni di `stream`), **CVE-2026-120993** (dereferenziazione di puntatore NULL / segmentation fault del worker con PROXY protocol v2 e caricamento dinamico dei certificati SSL, che interessa la mainline 1.31.4 - 1.31.8), **CVE-2026-123640** (validazione insufficiente dei messaggi ClientHello malformati nel modulo `ngx_stream_ssl_preread_module`) e **CVE-2026-118899** (un ciclo infinito del processo worker durante la lettura dei corpi delle richieste client su SSL/TLS 1.3) [2][3].

Il changelog di nginx attribuisce CVE-2026-123007 a Xint.io e CVE-2026-123633 ad Albert di Vexera AI [3].

## Analisi tecnica di CVE-2026-123007 e CVE-2026-123633

Tra gli avvisi di novembre 2026, **CVE-2026-123007** e **CVE-2026-123633** hanno suscitato avvertimenti urgenti da parte del Center for Internet Security (CIS Advisory `2026-136`) e di Wiz Research, perché consentono l'esecuzione remota di codice senza autenticazione contro installazioni HTTP/2 standard [6][7][8]: - **CVE-2026-123007 (overflow nell'heap del controllo di flusso HTTP/2, presente da 10 anni)**: presente sin da quando `ngx_http_v2_module` è apparso in nginx 1.9.5 (settembre 2015), questo difetto si attiva su un'unica connessione TCP HTTP/2 in qualsiasi server block con `http2` abilitato [4][6][8]. Inviando frame HTTP/2 `SETTINGS` (`SETTINGS_INITIAL_WINDOW_SIZE`) e `WINDOW_UPDATE` costruiti ad arte mentre sono in coda frame di dati, un attaccante provoca un integer underflow nella contabilizzazione di `send_window`, che porta a un heap-based buffer overflow nel processo worker di nginx [4][6]. - **CVE-2026-123633 (use-after-free nel proxy upstream HTTP/2)**: interessa i server con HTTP/2 abilitato che fanno da proxy verso un backend upstream (`proxy_pass`, `fastcgi_pass`, `uwsgi_pass`, `scgi_pass` o `grpc_pass`), uno schema predefinito per ingress controller, API gateway e reverse proxy [5][6]. Aprendo connessioni concorrenti per esaurire `worker_connections` durante la configurazione della connessione upstream, un attaccante attiva una use-after-free nell'heap del processo worker [5][6].

Manipolando l'allocatore di pool di nginx (`ngx_pool_t`), un attaccante può sovrascrivere i puntatori a funzione nella memoria del worker ed eseguire codice arbitrario con i privilegi dell'utente del worker nginx [6][8].

**Rimedio**: gli amministratori dovrebbero aggiornare a **nginx 1.31.10+** (mainline) o **nginx 1.30.8+** (stable), che includono sia le correzioni del 18 novembre (`1.31.9+` / `1.30.7+`) sia la correzione del 23 novembre per `CVE-2026-132779` [2][3][7]. Quando non è possibile aggiornare immediatamente, le misure temporanee includono la disattivazione di `http2`, `http3` e `ssl_early_data` sui listener non fidati, la rimozione dei blocchi `resolver` dinamici dove non sono usati e la verifica che i processi worker di nginx girino con un account non privilegiato anziché come `root` [2][3][6][7].

## Domande frequenti

### Quali sono le ultime versioni di nginx al 23 novembre 2026?

Al 23 novembre 2026, le ultime versioni open source di nginx sono la 1.31.10 sul ramo mainline (rilasciata il 23 novembre 2026 secondo CHANGES) e la 1.30.8 sul ramo stable (indicata come non vulnerabile a CVE-2026-132779 insieme alla 1.31.10+ nella pagina degli avvisi di sicurezza). Correggono CVE-2026-132779 (consumo eccessivo di CPU in TLS 1.3 con ssl_early_data), dopo le release 1.31.9 e 1.30.7 del 18 novembre 2026, che avevano corretto 10 CVE. [2][3]

### Cos'è CVE-2026-132779 in nginx 1.31.10 e 1.30.8?

CVE-2026-132779 è una vulnerabilità di gravità media resa nota il 23 novembre 2026, che interessa nginx da 1.21.4 fino alla 1.31.9: abilitando la direttiva TLS 1.3 `ssl_early_data`, un client potrebbe causare un consumo eccessivo di CPU. È risolta in nginx 1.31.10+ e 1.30.8+. [2][3]

### Cosa sono CVE-2026-123007 e CVE-2026-123633 in nginx?

CVE-2026-123007 e CVE-2026-123633 sono due vulnerabilità critiche di corruzione della memoria in HTTP/2 (punteggio CVSS v4.0 9.2 / punteggio CVSS v3.1 8.1), analizzate da Wiz Research e corrette in nginx 1.31.9 e 1.30.7 il 18 novembre 2026. CVE-2026-123007 è un integer underflow e un heap buffer overflow di 10 anni fa nella gestione del controllo di flusso `send_window` di HTTP/2 (presente da nginx 1.9.5), mentre CVE-2026-123633 è una use-after-free attivata quando il proxy upstream HTTP/2 esaurisce `worker_connections`. [2][4][5][6]

### Qual è la differenza tra i rami mainline e stable di nginx?

Il ramo mainline di nginx (numeri di versione minore dispari, come 1.31.x) riceve tutte le nuove funzionalità, le correzioni di bug e gli aggiornamenti di sicurezza, ed è raccomandato dal team di nginx per la maggior parte delle installazioni. Il ramo stable (numeri di versione minore pari, come 1.30.x) riceve solo correzioni critiche di bug e backport di sicurezza, per preservare la compatibilità con i moduli di terze parti. [1][2]

### Come possono gli amministratori mitigare le vulnerabilità di nginx di novembre 2026 se non possono aggiornare immediatamente?

L'unica correzione completa è l'aggiornamento a nginx 1.31.10+ o 1.30.8+. Come soluzione temporanea, gli amministratori possono disattivare HTTP/2, HTTP/3 e ssl_early_data sui listener esposti pubblicamente e verificare che i processi worker di nginx non siano configurati per girare come root. [2][3][6][7]

## Frasi citabili

- Il 23 novembre 2026 nginx ha rilasciato la versione mainline 1.31.10 (con security_advisories.html che elenca 1.31.10+ e 1.30.8+ come non vulnerabili) per correggere CVE-2026-132779, un difetto di gravità media che causa un consumo eccessivo di CPU con ssl_early_data in TLS 1.3 (interessa le versioni 1.21.4-1.31.9). [2][3]
- Il 18 novembre 2026 nginx ha rilasciato la versione mainline 1.31.9 e la versione stable 1.30.7, correggendo 10 vulnerabilità di sicurezza nella 1.31.9 (9 nella 1.30.7). [2][3]
- CVE-2026-123007 e CVE-2026-123633 sono vulnerabilità HTTP/2 con punteggio base CVSS v4.0 di 9.2 (Critica) e punteggio CVSS v3.1 di 8.1 (Alta) nel NVD, che consentono l'esecuzione remota di codice senza autenticazione. [4][5][6]
- CVE-2026-123007 è un integer underflow e un heap buffer overflow nella gestione di send_window da parte di ngx_http_v2_module, che interessava le versioni da 1.9.5 fino alla 1.31.8 e alla 1.30.6 incluse. [2][4][6]
- nginx è stato originariamente rilasciato da Igor Sysoev il 4 ottobre 2004 con licenza BSD a 2 clausole ed è mantenuto da F5, Inc. dal maggio 2019. [1]

## Cronologia

- 2004-10-04: Igor Sysoev rilascia pubblicamente nginx 0.1.0 con licenza BSD a 2 clausole. [1]
- 2015-09: nginx 1.9.5 introduce ngx_http_v2_module per il supporto a HTTP/2, contenendo la logica latente di send_window che sarà poi identificata come CVE-2026-123007. [2][6]
- 2019-05: F5, Inc. completa l'acquisizione di NGINX, Inc. [1]
- 2026-11-18: nginx rilascia 1.31.9 (mainline) e 1.30.7 (stable), correggendo 10 CVE, tra cui le RCE in HTTP/2 con CVSS 9.2 CVE-2026-123007 e CVE-2026-123633, insieme a CVE-2026-121810, CVE-2026-123634, CVE-2026-113425 e CVE-2026-125283. [2][3][6]
- 2026-11-23: nginx rilascia la versione mainline 1.31.10 (e indica 1.31.10+ e la stable 1.30.8+ come non vulnerabili in security_advisories.html), correggendo CVE-2026-132779 (consumo eccessivo di CPU in TLS 1.3 con ssl_early_data) e un bug di consumo di CPU nelle connessioni SSL verso i backend. [2][3]

## Fonti

1. nginx news and official project documentation. nginx.org / F5, Inc.. https://nginx.org/en/ (verificato 2026-11-23; tier 3: official site)
2. nginx security advisories. nginx.org. pubblicato 2026-11-23. https://nginx.org/en/security_advisories.html (verificato 2026-11-23; tier 3: official site)
3. Changes with nginx 1.31.10 (23 Nov 2026) and 1.31.9 (18 Nov 2026). nginx.org. pubblicato 2026-11-23. https://nginx.org/en/CHANGES (verificato 2026-11-23; tier 3: official site)
4. NVD - CVE-2026-123007 Detail (nginx HTTP/2 send_window integer underflow and heap-based buffer overflow). National Vulnerability Database (NIST). pubblicato 2026-11-18. https://nvd.nist.gov/vuln/detail/CVE-2026-123007 (verificato 2026-11-23; tier 1: government or public registry)
5. NVD - CVE-2026-123633 Detail (nginx HTTP/2 upstream proxy worker_connections use-after-free). National Vulnerability Database (NIST). pubblicato 2026-11-18. https://nvd.nist.gov/vuln/detail/CVE-2026-123633 (verificato 2026-11-23; tier 1: government or public registry)
6. Unauthenticated Remote Code Execution in NGINX: CVE-2026-123633 and CVE-2026-123007 | Wiz Blog. Wiz Research. pubblicato 2026-11-18. https://www.wiz.io/blog/nginx-http2-rce-vulnerabilities (verificato 2026-11-23; tier 3: official site)
7. Multiple Vulnerabilities in NGINX Could Allow for Remote Code Execution (CIS Advisory 2026-136). Center for Internet Security (CIS). pubblicato 2026-11-19. https://www.cisecurity.org/advisory/multiple-vulnerabilities-in-nginx-could-allow-for-remote-code-execution_2026-136 (verificato 2026-11-23; tier 2: academic or news)
8. 10-Year-Old NGINX HTTP/2 Flaw Lets Unauthenticated Attackers Execute Code on Servers. The Hacker News. pubblicato 2026-11-19. https://thehackernews.com/2026/11/10-year-old-nginx-http2-flaw-lets.html (verificato 2026-11-23; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "nginx." Versione 4921eb49, 2026-11-23. https://mimirwiki.com/it/wiki/nginx
