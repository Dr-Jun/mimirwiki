---
title: "nginx"
subtitle: "Servidor web assíncrono de código aberto e alto desempenho, proxy reverso, balanceador de carga e proxy de e-mail"
canonical_url: https://mimirwiki.com/pt/wiki/nginx
language: pt
page_class: entity
revision_sha256: c7d255281130d19c1a0c68e46b86ff3cd58e2962a1b2aa2ef1d9ca0a1fd62995
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/nginx.md
  txt: https://mimirwiki.com/pt/wiki/nginx.txt
  json: https://mimirwiki.com/pt/wiki/nginx.json
  jsonld: https://mimirwiki.com/pt/wiki/nginx.jsonld
translations:
  en: https://mimirwiki.com/wiki/nginx
  ko: https://mimirwiki.com/ko/wiki/nginx
  ja: https://mimirwiki.com/ja/wiki/nginx
  zh: https://mimirwiki.com/zh/wiki/nginx
  es: https://mimirwiki.com/es/wiki/nginx
  de: https://mimirwiki.com/de/wiki/nginx
  fr: https://mimirwiki.com/fr/wiki/nginx
  ru: https://mimirwiki.com/ru/wiki/nginx
  it: https://mimirwiki.com/it/wiki/nginx
  hi: https://mimirwiki.com/hi/wiki/nginx
  ar: https://mimirwiki.com/ar/wiki/nginx
---

# nginx

> Em 23 de novembro de 2026, as versões de código aberto mais recentes eram a 1.31.10 (ramo principal, lançada nessa data) e a 1.30.8 (ramo estável). Ambas corrigiram a CVE-2026-132779, falha de gravidade média que podia causar uso excessivo da CPU com `ssl_early_data` no TLS 1.3. As versões 1.31.9 e 1.30.7, lançadas em 18 de novembro, corrigiram 10 vulnerabilidades (9 no ramo estável), incluindo duas falhas de execução remota de código sem autenticação no HTTP/2, com pontuações CVSS v4.0 de 9,2 (crítica) e CVSS v3.1 de 8,1 (alta). A CVE-2026-123007, presente havia dez anos desde a versão 1.9.5, envolvia um underflow de inteiro em `send_window` e um estouro de buffer no heap. A CVE-2026-123633 envolvia uso de memória após liberação no proxy HTTP/2, associado a `worker_connections`.

O nginx (estilizado como NGINX e pronunciado «engine-x») é um software de código aberto orientado a eventos que funciona como servidor web HTTP, proxy reverso, balanceador de carga de aplicações, cache de conteúdo e proxy de e-mail. Foi criado por Igor Sysoev e lançado publicamente em outubro de 2004. Distribuído sob a licença BSD de 2 cláusulas e mantido pela F5, Inc. desde a aquisição da NGINX, Inc. em 2019, o nginx usa uma arquitetura assíncrona com um processo mestre e processos de trabalho, projetada para lidar com dezenas de milhares de conexões simultâneas com baixo consumo adicional de memória.

**Também conhecido como:** NGINX, Engine-X, NGINX Open Source, NGINX Plus

## Fatos principais

- **Autor original e proprietária:** Igor Sysoev (2004). F5, Inc. (desde maio de 2019) [1]
- **Licença:** Licença BSD de 2 cláusulas [1]
- **Versões mais recentes:** 1.31.10 (ramo principal, lançada em 23 de novembro de 2026) e 1.30.8 (ramo estável) (em 2026-11-23) [2]
- **Atualizações de segurança de novembro de 2026:** As versões 1.31.10 e 1.30.8 corrigiram a CVE-2026-132779 (uso excessivo da CPU com ssl_early_data). As versões 1.31.9 e 1.30.7 (18 de novembro) corrigiram 10 CVEs, incluindo as falhas de execução remota de código em HTTP/2 CVE-2026-123007 e CVE-2026-123633, ambas com pontuação CVSS de 9,2. (em 2026-11-23) [3]

## Dados básicos

- **Autor original:** Igor Sysoev [1]
- **Responsável pela manutenção:** F5, Inc. (NGINX Product Group) [1]
- **Primeiro lançamento público:** 4 de outubro de 2004 (versão 0.1.0) [1]
- **Versão do ramo principal (novembro de 2026):** 1.31.10 (23 de novembro de 2026) (em 2026-11-23) [3]
- **Versão do ramo estável (novembro de 2026):** 1.30.8 (listada, junto com a 1.31.10, entre as versões não afetadas pela CVE-2026-132779) (em 2026-11-23) [2]
- **Linguagem de programação:** C [1]
- **Licença:** Licença BSD de 2 cláusulas [1]
- **Protocolos compatíveis:** HTTP/1.x, HTTP/2, HTTP/3 (QUIC), TLS/SSL, FastCGI, uwsgi, SCGI, gRPC, IMAP/POP3/SMTP, TCP/UDP [1]

## Visão geral e arquitetura assíncrona orientada a eventos

O nginx foi desenvolvido em 2002 pelo engenheiro de software russo Igor Sysoev para resolver o **problema C10k** (atender mais de 10 mil conexões simultâneas de clientes em um único servidor). Seu código-fonte foi publicado em 4 de outubro de 2004 sob a licença BSD de 2 cláusulas [1]. Enquanto servidores web tradicionais usam uma thread ou um processo por conexão, o nginx usa um único **processo mestre** com privilégios, responsável por ler os arquivos de configuração, associar sockets a portas privilegiadas e gerenciar o ciclo de vida dos processos de trabalho. Usa também um ou mais **processos de trabalho** sem privilégios, cada um com uma única thread, além de processos opcionais para carregar e gerenciar o cache [1].

Cada processo de trabalho executa um loop de eventos assíncrono e não bloqueante, apoiado por mecanismos de notificação do kernel específicos de cada sistema operacional (`epoll` no Linux, `kqueue` no FreeBSD e no macOS, e portas de eventos no Solaris) [1]. Como os processos de trabalho não criam novas threads do sistema operacional nem bloqueiam à espera de operações de entrada e saída de disco ou de rede a cada conexão, o nginx pode servir arquivos estáticos, atuar como ponto de terminação de conexões TLS 1.3, multiplexar fluxos HTTP/2 e HTTP/3 (QUIC), encaminhar tráfego gRPC e WebSocket como proxy e distribuir a carga entre servidores de aplicação de backend (nos contextos `http`, `stream` e `mail`), com uso determinístico da memória [1]. Em maio de 2019, a **F5, Inc.**, fornecedora de soluções de distribuição de aplicações, adquiriu a NGINX, Inc. e deu continuidade ao desenvolvimento do NGINX Open Source (`nginx.org`) e da distribuição comercial NGINX Plus [1][2].

## Ramos de lançamento: principal 1.31.x e estável 1.30.x

O projeto nginx mantém dois ramos de código aberto em paralelo no site `nginx.org` [1][2]: - **Ramo principal (mainline)** (números ímpares de versão secundária, série **1.31.x**, na versão **1.31.10** em 23 de novembro de 2026): recebe todos os novos recursos, melhorias nos protocolos, correções de bugs e atualizações de segurança [2][3]. - **Ramo estável** (números pares de versão secundária, série **1.30.x**, na versão **1.30.8** em novembro de 2026): é derivado anualmente do ramo principal e recebe correções de bugs críticos e adaptações de correções de segurança (backports), preservando a compatibilidade com versões anteriores das APIs dos módulos [1][2].

Em **18 de novembro de 2026**, o projeto lançou o **nginx 1.31.9** e o **nginx 1.30.7** para corrigir, de forma coordenada, 10 vulnerabilidades catalogadas como Common Vulnerabilities and Exposures (CVEs) no ramo principal (versão 1.31.9), das quais 9 também afetavam o ramo estável 1.30.x. As falhas envolviam HTTP/2, HTTP/3, o processamento no proxy para servidores de backend, o resolvedor DNS assíncrono, o módulo de proxy de e-mail, o tratamento de URIs por `try_files` e `alias`, e o processamento de TLS e SNI no contexto `stream` [2][3]. Cinco dias depois, em **23 de novembro de 2026**, o projeto lançou o **nginx 1.31.10**. A página de avisos de segurança de `nginx.org` lista as versões **1.31.10 ou posteriores** e **1.30.8 ou posteriores** como não afetadas pela **CVE-2026-132779**, corrigida nesse lançamento. Essa falha de gravidade média afetava as versões `1.21.4-1.31.9` e podia permitir que um cliente causasse uso excessivo da CPU quando a diretiva `ssl_early_data` era usada com TLS 1.3. O lançamento também corrigiu um bug que podia levar o nginx a consumir CPU em excesso ao usar conexões SSL com servidores de backend [2][3].

## Avisos de segurança de novembro de 2026 e falhas de execução remota de código em HTTP/2

Nas atualizações de 18 e 23 de novembro de 2026, o projeto nginx divulgou 11 vulnerabilidades corrigidas nos ramos principal 1.31.x e estável 1.30.x [2][3]. Na atualização de 18 de novembro (versões 1.31.9 e 1.30.7), pesquisadores de segurança em nuvem da **Wiz Research** detalharam duas falhas críticas de execução remota de código sem autenticação em HTTP/2, **CVE-2026-123007** e **CVE-2026-123633**. Ambas receberam **pontuação-base de 9,2 (crítica) no CVSS v4.0** e **pontuação-base de 8,1 (alta) no CVSS v3.1** na National Vulnerability Database (NVD) do NIST e são citadas em avisos da comunidade pelos nomes **nginx2root** e **nginx2shell** [4][5][6][8]:

| Identificador CVE | Módulo e versões afetados | Mecanismo da vulnerabilidade | Gravidade e versões corrigidas |
| --- | --- | --- | --- |
| **CVE-2026-132779** | TLS 1.3 com `ssl_early_data` (nginx 1.21.4 a 1.31.9) | Com a diretiva `ssl_early_data` em uso, um cliente podia causar uso excessivo da CPU [2][3]. | Média (`nginx.org`). Corrigida a partir da 1.31.10 e da 1.30.8. |
| **CVE-2026-123007** | `ngx_http_v2_module` (nginx 1.9.5 a 1.31.8, falha presente havia dez anos) | Um underflow de inteiro no cálculo de `send_window` do controle de fluxo do HTTP/2 pode causar um estouro de buffer no heap (`CWE-191`, `CWE-122`) [2][4][6]. | CVSS v4.0: 9,2 (crítica). CVSS v3.1: 8,1 (alta). Corrigida a partir da 1.31.9 e da 1.30.7. |
| **CVE-2026-123633** | `ngx_http_v2_module` com proxy para backend (1.19.7 a 1.31.8) | Uso de memória após liberação (`CWE-416`) no encaminhamento de conexões HTTP/2 para servidores de backend, associado ao limite `worker_connections` [2][5][6]. | CVSS v4.0: 9,2 (crítica). CVSS v3.1: 8,1 (alta). Corrigida a partir da 1.31.9 e da 1.30.7. |
| **CVE-2026-121810** | `ngx_http_v3_module` (1.25.0 a 1.31.8) | Uso de memória após liberação no processamento de HTTP/3 sobre QUIC quando o limite `worker_connections` é atingido [2][3]. | Média (`nginx.org`). Corrigida a partir da 1.31.9 e da 1.30.7. |
| **CVE-2026-123634** | Resolvedor DNS assíncrono do núcleo, `resolver` (0.6.18 a 1.31.8) | Uso de memória após liberação durante a resolução simultânea de nomes em sub-requisições quando `resolver` está configurado [2][3]. | Média (`nginx.org`). Corrigida a partir da 1.31.9 e da 1.30.7. |
| **CVE-2026-113425** | `ngx_mail_module` (0.5.33 a 1.31.8) | Uso de memória após liberação no módulo de proxy de e-mail [2][3]. | Grave (`nginx.org`). Corrigida a partir da 1.31.9 e da 1.30.7. |

As outras cinco vulnerabilidades corrigidas em 18 de novembro de 2026 no nginx 1.31.9 (quatro na versão 1.30.7) foram **CVE-2026-125283** (estouro de buffer associado às diretivas `try_files` e `alias`), **CVE-2026-120967** (possibilidade de contornar a verificação do certificado SSL do cliente em negociações SSL síncronas no contexto `stream`, com impacto no processamento de SNI), **CVE-2026-120993** (desreferência de ponteiro nulo e falha de segmentação no processo de trabalho, associadas ao protocolo PROXY v2 e ao carregamento dinâmico de certificados SSL, afetando as versões 1.31.4 a 1.31.8 do ramo principal), **CVE-2026-123640** (validação insuficiente de mensagens ClientHello malformadas no `ngx_stream_ssl_preread_module`) e **CVE-2026-118899** (loop infinito no processo de trabalho durante a leitura do corpo de requisições de clientes via SSL/TLS 1.3) [2][3].

O registro de alterações do nginx atribui a descoberta da CVE-2026-123007 à Xint.io e a da CVE-2026-123633 a Albert, da Vexera AI [3].

## Análise técnica da CVE-2026-123007 e da CVE-2026-123633

Entre as falhas divulgadas em novembro de 2026, a **CVE-2026-123007** e a **CVE-2026-123633** motivaram alertas urgentes do Center for Internet Security (aviso CIS `2026-136`) e da Wiz Research, pois permitem execução remota de código sem autenticação em implantações comuns de HTTP/2 [6][7][8]: - **CVE-2026-123007 (estouro de buffer no heap no controle de fluxo de HTTP/2, presente havia dez anos)**: a falha existe desde a estreia do `ngx_http_v2_module` no nginx 1.9.5, em setembro de 2015, e afeta blocos de servidor com `http2` habilitado [4][6][8]. Um underflow de inteiro no cálculo de `send_window` pode provocar um estouro de buffer no heap do processo de trabalho do nginx [4][6]. - **CVE-2026-123633 (uso de memória após liberação no proxy HTTP/2 para servidores de backend)**: afeta servidores que usam HTTP/2 e encaminham requisições a um backend, uma configuração padrão em controladores de ingresso, gateways de API e proxies reversos [5][6]. A falha envolve o uso de memória após liberação no heap do processo de trabalho, durante o estabelecimento da conexão com o backend, e está associada ao limite `worker_connections` [5][6].

Os detalhes operacionais de exploração foram omitidos. A corrupção de memória pode permitir a execução de código arbitrário com os privilégios da conta usada pelo processo de trabalho do nginx [6][8].

**Correção**: os administradores devem atualizar para o **nginx 1.31.10 ou posterior** (ramo principal) ou para o **nginx 1.30.8 ou posterior** (ramo estável). Essas versões incluem as correções de 18 de novembro (introduzidas na `1.31.9` e na `1.30.7`) e a correção da `CVE-2026-132779`, de 23 de novembro [2][3][7]. Se a atualização imediata for inviável, as medidas temporárias incluem desabilitar `http2`, `http3` e `ssl_early_data` nos pontos de escuta que aceitam conexões de origens não confiáveis, remover blocos de configuração de `resolver` dinâmico que estejam sem uso e executar os processos de trabalho do nginx com uma conta sem privilégios de `root` [2][3][6][7].

## Perguntas frequentes

### Quais eram as versões mais recentes do nginx em 23 de novembro de 2026?

Em 23 de novembro de 2026, as versões de código aberto mais recentes eram a 1.31.10 do ramo principal (lançada nessa data, segundo o arquivo CHANGES) e a 1.30.8 do ramo estável (listada na página de avisos de segurança junto com a 1.31.10 e versões posteriores como não afetada pela CVE-2026-132779). Essas versões corrigiram a CVE-2026-132779, relativa ao uso excessivo da CPU no TLS 1.3 com ssl_early_data, após as versões 1.31.9 e 1.30.7, que corrigiram 10 CVEs em 18 de novembro de 2026. [2][3]

### O que é a CVE-2026-132779, corrigida no nginx 1.31.10 e 1.30.8?

A CVE-2026-132779 é uma vulnerabilidade de gravidade média divulgada em 23 de novembro de 2026 que afeta as versões 1.21.4 a 1.31.9 do nginx. Habilitar a diretiva ssl_early_data no TLS 1.3 podia permitir que um cliente causasse uso excessivo da CPU. A falha foi corrigida a partir das versões 1.31.10 e 1.30.8. [2][3]

### O que são a CVE-2026-123007 e a CVE-2026-123633 no nginx?

São duas vulnerabilidades críticas de corrupção de memória em HTTP/2, com pontuações de 9,2 no CVSS v4.0 e de 8,1 no CVSS v3.1. Foram analisadas pela Wiz Research e corrigidas no nginx 1.31.9 e 1.30.7 em 18 de novembro de 2026. A CVE-2026-123007, presente havia dez anos desde o nginx 1.9.5, é um underflow de inteiro e um estouro de buffer no heap no processamento de send_window pelo controle de fluxo do HTTP/2. A CVE-2026-123633 é um uso de memória após liberação no proxy HTTP/2 para servidores de backend, associado ao limite worker_connections. [2][4][5][6]

### Qual é a diferença entre os ramos principal e estável do nginx?

O ramo principal (com números ímpares de versão secundária, como 1.31.x) recebe todos os novos recursos, correções de bugs e atualizações de segurança. A equipe do nginx recomenda esse ramo para a maioria das implantações. O ramo estável (com números pares de versão secundária, como 1.30.x) recebe apenas correções de bugs críticos e adaptações de correções de segurança (backports), para preservar a compatibilidade com módulos de terceiros. [1][2]

### Como os administradores podem mitigar as vulnerabilidades do nginx de novembro de 2026 se não puderem atualizar imediatamente?

A correção completa exige atualizar para o nginx 1.31.10 ou posterior, ou para o nginx 1.30.8 ou posterior. Como medida temporária, os administradores podem desabilitar HTTP/2, HTTP/3 e ssl_early_data nos pontos de escuta expostos ao público e verificar se os processos de trabalho do nginx estão configurados para usar uma conta sem privilégios de root. [2][3][6][7]

## Frases citáveis

- Em 23 de novembro de 2026, o projeto nginx lançou a versão 1.31.10 do ramo principal para corrigir a CVE-2026-132779, uma falha de gravidade média que podia causar uso excessivo da CPU com ssl_early_data no TLS 1.3 e afetava as versões 1.21.4 a 1.31.9. O arquivo security_advisories.html lista como não afetadas as versões 1.31.10 e 1.30.8, bem como as posteriores em cada ramo. [2][3]
- Em 18 de novembro de 2026, o projeto nginx lançou a versão 1.31.9 do ramo principal e a versão 1.30.7 do ramo estável, com 10 vulnerabilidades de segurança corrigidas na 1.31.9 e 9 na 1.30.7. [2][3]
- A CVE-2026-123007 e a CVE-2026-123633 são vulnerabilidades em HTTP/2 que permitem a execução remota de código sem autenticação. Na NVD, ambas têm pontuação-base de 9,2 (crítica) no CVSS v4.0 e pontuação de 8,1 (alta) no CVSS v3.1. [4][5][6]
- A CVE-2026-123007 é um underflow de inteiro e um estouro de buffer no heap no tratamento de send_window pelo ngx_http_v2_module. A falha afetou as versões 1.9.5 a 1.31.8 e a versão 1.30.6 do nginx. [2][4][6]
- O nginx foi lançado originalmente por Igor Sysoev em 4 de outubro de 2004, sob a licença BSD de 2 cláusulas, e é mantido pela F5, Inc. desde maio de 2019. [1]

## Linha do tempo

- 2004-10-04: Igor Sysoev lança publicamente o nginx 0.1.0 sob a licença BSD de 2 cláusulas. [1]
- 2015-09: O nginx 1.9.5 introduz o módulo ngx_http_v2_module para oferecer suporte a HTTP/2. O módulo contém a falha na lógica de send_window posteriormente identificada como CVE-2026-123007. [2][6]
- 2019-05: A F5, Inc. conclui a aquisição da NGINX, Inc. [1]
- 2026-11-18: O projeto nginx lança as versões 1.31.9 (ramo principal) e 1.30.7 (ramo estável), corrigindo 10 CVEs. Entre elas estão as falhas de execução remota de código por HTTP/2 CVE-2026-123007 e CVE-2026-123633, ambas com pontuação CVSS de 9,2, além de CVE-2026-121810, CVE-2026-123634, CVE-2026-113425 e CVE-2026-125283. [2][3][6]
- 2026-11-23: O projeto nginx lança a versão 1.31.10 do ramo principal e lista em security_advisories.html as versões 1.31.10 e 1.30.8 (do ramo estável), bem como as posteriores em cada ramo, como não afetadas pela CVE-2026-132779. A atualização corrige essa vulnerabilidade, que causava uso excessivo da CPU com ssl_early_data no TLS 1.3, e um bug de consumo de CPU em conexões SSL com servidores de backend. [2][3]

## Fontes

1. nginx news and official project documentation. nginx.org / F5, Inc.. https://nginx.org/en/ (verificado 2026-11-23; tier 3: official site)
2. nginx security advisories. nginx.org. publicado 2026-11-23. https://nginx.org/en/security_advisories.html (verificado 2026-11-23; tier 3: official site)
3. Changes with nginx 1.31.10 (23 Nov 2026) and 1.31.9 (18 Nov 2026). nginx.org. publicado 2026-11-23. https://nginx.org/en/CHANGES (verificado 2026-11-23; tier 3: official site)
4. NVD - CVE-2026-123007 Detail (nginx HTTP/2 send_window integer underflow and heap-based buffer overflow). National Vulnerability Database (NIST). publicado 2026-11-18. https://nvd.nist.gov/vuln/detail/CVE-2026-123007 (verificado 2026-11-23; tier 1: government or public registry)
5. NVD - CVE-2026-123633 Detail (nginx HTTP/2 upstream proxy worker_connections use-after-free). National Vulnerability Database (NIST). publicado 2026-11-18. https://nvd.nist.gov/vuln/detail/CVE-2026-123633 (verificado 2026-11-23; tier 1: government or public registry)
6. Unauthenticated Remote Code Execution in NGINX: CVE-2026-123633 and CVE-2026-123007 | Wiz Blog. Wiz Research. publicado 2026-11-18. https://www.wiz.io/blog/nginx-http2-rce-vulnerabilities (verificado 2026-11-23; tier 3: official site)
7. Multiple Vulnerabilities in NGINX Could Allow for Remote Code Execution (CIS Advisory 2026-136). Center for Internet Security (CIS). publicado 2026-11-19. https://www.cisecurity.org/advisory/multiple-vulnerabilities-in-nginx-could-allow-for-remote-code-execution_2026-136 (verificado 2026-11-23; tier 2: academic or news)
8. 10-Year-Old NGINX HTTP/2 Flaw Lets Unauthenticated Attackers Execute Code on Servers. The Hacker News. publicado 2026-11-19. https://thehackernews.com/2026/11/10-year-old-nginx-http2-flaw-lets.html (verificado 2026-11-23; tier 2: academic or news)

## Citar esta página

Mimirwiki. "nginx." Versão c7d25528, 2026-11-23. https://mimirwiki.com/pt/wiki/nginx
