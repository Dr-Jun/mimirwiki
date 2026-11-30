---
title: "Perplexity Time Machine"
subtitle: "Recurso de busca na web em uma data de referência e recuperação de cópias históricas na Search API e na Context API da Perplexity"
canonical_url: https://mimirwiki.com/pt/wiki/perplexity-time-machine
language: pt
page_class: concept
revision_sha256: 60bdbcd2ff66325dfc87ee0f8dca92ce90e2cba97722c9472363115255e719f6
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/perplexity-time-machine.md
  txt: https://mimirwiki.com/pt/wiki/perplexity-time-machine.txt
  json: https://mimirwiki.com/pt/wiki/perplexity-time-machine.json
  jsonld: https://mimirwiki.com/pt/wiki/perplexity-time-machine.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity-time-machine
  ko: https://mimirwiki.com/ko/wiki/perplexity-time-machine
  ja: https://mimirwiki.com/ja/wiki/perplexity-time-machine
  zh: https://mimirwiki.com/zh/wiki/perplexity-time-machine
  es: https://mimirwiki.com/es/wiki/perplexity-time-machine
  de: https://mimirwiki.com/de/wiki/perplexity-time-machine
  fr: https://mimirwiki.com/fr/wiki/perplexity-time-machine
  ru: https://mimirwiki.com/ru/wiki/perplexity-time-machine
  it: https://mimirwiki.com/it/wiki/perplexity-time-machine
  hi: https://mimirwiki.com/hi/wiki/perplexity-time-machine
  ar: https://mimirwiki.com/ar/wiki/perplexity-time-machine
---

# Perplexity Time Machine

> Ao enviar uma data e hora no formato RFC 3339 em `snapshot_as_of` para `POST /search` e `POST /v1/context`, desenvolvedores podem fazer buscas históricas sem incorporar informações posteriores ao instante definido e consultar as cópias correspondentes. O parâmetro aceita datas de até 365 dias no passado e rejeita datas futuras. Nos níveis de uso 1 a 5, há uma cota separada de 50 solicitações do Time Machine por API.

O Perplexity Time Machine é um recurso de recuperação histórica da Search API e da Context API da Perplexity que usa o parâmetro `snapshot_as_of` para buscar e recuperar páginas da web exclusivamente a partir de cópias salvas até o instante indicado.

**Também conhecido como:** Time Machine (API da Perplexity), snapshot_as_of

## Fatos principais

- **Parâmetro principal:** `snapshot_as_of` (data e hora no formato RFC 3339 com fuso horário) (em 2026-11-30) [1]
- **Intervalo de tempo aceito:** Datas e horários de até 365 dias antes da solicitação. Datas e horários futuros são rejeitados com HTTP 400. (em 2026-11-30) [1]
- **Endpoints compatíveis:** Search API (`POST /search`), Context API (`POST /v1/context`) e filtros das ferramentas `web_search` e `fetch_url` da Agent API (em 2026-11-30) [1]
- **Limite de uso (níveis 1 a 5):** 50 solicitações do Time Machine à Search API e 50 à Context API (HTTP 429 ao exceder o limite) (em 2026-11-30) [1]

## Dados básicos

- **Provedor:** Perplexity AI [1]
- **Nome do parâmetro:** `snapshot_as_of` [1]
- **Formato de data e hora:** RFC 3339 com fuso horário (`datetime` em Python, `Date` em TypeScript) [1]
- **Versões mínimas dos SDKs:** `perplexityai` >= 0.50.0 (Python), `@perplexity-ai/perplexity_ai` >= 0.45.0 (TypeScript) [1]
- **Alcance histórico máximo:** 365 dias antes da data da solicitação [1]
- **Preços básicos das APIs:** Search API: US$ 5,00 por mil solicitações (US$ 1,00 no Fast Search). Context API: cobrança por URL com status `ok` ou `not_modified`. [3]

## Como funciona o parâmetro `snapshot_as_of` do Perplexity Time Machine

O **Perplexity Time Machine** acrescenta o parâmetro `snapshot_as_of` a `POST /search` e `POST /v1/context` para definir um limite temporal. Assim, aplicações como avaliações de agentes e testes retrospectivos de previsões podem consultar apenas as informações que estavam disponíveis naquele momento [1][6][7]. Sempre que indexa uma página da web, a Perplexity armazena uma cópia com a data e hora em que ela foi salva. Quando `snapshot_as_of` é informado, a Perplexity usa a **data e hora em que a cópia foi salva**, independentemente das datas exibidas na página, e retorna a cópia mais recente salva até o instante indicado [1].

O parâmetro `snapshot_as_of` aceita data e hora no formato **RFC 3339** com fuso horário, como `2026-11-01T00:00:00Z`. Valores futuros ou de mais de **365 dias** atrás são rejeitados com HTTP 400 (`invalid_request`). Com esse parâmetro, as respostas de busca omitem o campo `last_updated` [1]. Nos SDKs oficiais, o suporte exige `perplexityai` **0.50.0 ou posterior** para Python (`datetime` com fuso horário) ou `@perplexity-ai/perplexity_ai` **0.45.0 ou posterior** para TypeScript (`Date`). O mesmo parâmetro está disponível nos filtros das ferramentas `web_search` e `fetch_url` da Agent API [1].

## Fluxo em duas etapas do Perplexity Time Machine com a Search API e a Context API

A Perplexity usa dois endpoints para localizar resultados históricos e recuperar o conteúdo integral das páginas [1][4][5]: - **Search API (`POST /search`)**: retorna resultados ordenados por relevância. Os campos `title`, `snippet` e `date` vêm da cópia salva até o instante definido em `snapshot_as_of` [1][6]. O parâmetro pode ser combinado com `search_domain_filter` e `search_language_filter`. Ele é incompatível com `search_recency_filter`, com os filtros de data padrão e com a busca de pessoas (People Search, `search_type: "people"`) [1]. As páginas sem uma cópia dentro do limite temporal são omitidas, de modo que a busca pode retornar menos resultados que `max_results` ou até nenhum [1]. - **Context API (`POST /v1/context`)**: aceita de 1 a 50 URLs e usa o mesmo limite temporal, `snapshot_as_of`, para retornar o conteúdo integral das páginas nos formatos solicitados em `formats` (`markdown` por padrão, com `html`, `links` e trechos da consulta em `highlights` como opções), além de um objeto de status para cada URL [1][2][7]. Se uma URL retornada pela Search API não tiver uma cópia recuperável até aquele instante, a Context API retorna `status.type: "no_content"` para essa URL e processa as demais normalmente. A aplicação pode filtrar as respostas por `status.type === "ok"` [1][7].

## Cotas do Perplexity Time Machine e cobrança das APIs

A Perplexity aplica cotas específicas às chamadas do Time Machine, separadas dos limites gerais de frequência de solicitações da Search API e da Context API [1]. Nos **níveis de uso 1 a 5**, cada conta pode fazer **50 solicitações do Time Machine** à Search API e **50 solicitações do Time Machine** à Context API. Cada solicitação consome uma unidade, mesmo que inclua várias consultas ou URLs. Ao exceder o limite, a API retorna HTTP `429`, salvo quando limites mais altos tiverem sido acordados com a equipe comercial da Perplexity [1].

Segundo os preços publicados pela Perplexity, as solicitações padrão à **Search API** custam **US$ 5,00 por mil solicitações bem-sucedidas** (US$ 0,005 por solicitação, com até cinco consultas em um único array). O Fast Search custa US$ 1,00 por mil solicitações. A **Context API** cobra por URL retornada com status `ok` ou `not_modified`. Os tokens usados na pontuação opcional por `criteria` são cobrados às tarifas de entrada da Decisions API [3].

## Cobertura do Perplexity Time Machine e detalhes não confirmados

Como o Time Machine usa cópias salvas quando a Perplexity rastreou uma página para seu índice da web, a disponibilidade depende de a URL ter sido arquivada até o instante indicado em `snapshot_as_of` [1]. Em **30 de novembro de 2026**, a documentação da Perplexity para desenvolvedores não informava a densidade de cópias históricas mantidas por domínio nem apresentava reproduções independentes, por terceiros, de testes de referência sobre a prevenção do vazamento de informações posteriores à data de referência [1][2].

## Perguntas frequentes

### Até que data no passado o Perplexity Time Machine pode buscar?

O Perplexity Time Machine aceita datas e horários no formato RFC 3339 de até 365 dias antes da data da solicitação. Valores futuros ou de mais de 365 dias atrás são rejeitados com HTTP 400. [1]

### Qual é a diferença entre usar o Time Machine na Search API e na Context API?

A Search API (`POST /search`) localiza resultados ordenados por relevância e retorna trechos das páginas conforme o limite temporal `snapshot_as_of`. A Context API (`POST /v1/context`) usa o mesmo limite para recuperar o conteúdo integral salvo dessas URLs em Markdown ou HTML, ou extrair links ou trechos relevantes. [1][2][7]

### Quais filtros são incompatíveis com `snapshot_as_of`?

Na Search API, `snapshot_as_of` funciona com `search_domain_filter` e `search_language_filter`. É incompatível com `search_recency_filter`, com os filtros de data e com a busca de pessoas (People Search, `search_type: "people"`). [1]

### O que acontece se uma página não tiver uma cópia salva até o instante solicitado?

Na Search API, as páginas sem cópia disponível até o instante indicado são omitidas, o que pode resultar em menos de `max_results` itens. Na Context API, cada URL sem cópia salva recebe `status.type: "no_content"`. [1][7]

## Frases citáveis

- O Perplexity Time Machine usa o parâmetro `snapshot_as_of` no formato RFC 3339 em `POST /search` e `POST /v1/context` para recuperar páginas da web exclusivamente de cópias salvas até o instante indicado. [1][6][7]
- O parâmetro `snapshot_as_of` rejeita datas e horários futuros e permite consultas até 365 dias antes da data da solicitação. [1]
- Nos níveis de uso 1 a 5 da Perplexity, o Time Machine permite até 50 solicitações à Search API e 50 à Context API, com cotas separadas. Ao exceder a cota, a API retorna HTTP 429. [1]
- O suporte oficial a `snapshot_as_of` nos SDKs exige `perplexityai` 0.50.0 ou posterior em Python ou `@perplexity-ai/perplexity_ai` 0.45.0 ou posterior em TypeScript. [1]

## Linha do tempo

- 2026-11: A Perplexity publica a documentação do Time Machine sobre o uso de `snapshot_as_of` na Search API, na Context API e nas ferramentas da Agent API. [1]

## Fontes

1. Time Machine - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/time-machine (verificado 2026-11-30; tier 3: official site)
2. Formats and freshness - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/formats-and-freshness (verificado 2026-11-30; tier 3: official site)
3. Pricing - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/getting-started/pricing (verificado 2026-11-30; tier 3: official site)
4. Perplexity Search API - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/search/quickstart (verificado 2026-11-30; tier 3: official site)
5. Context API quickstart - Perplexity. Perplexity AI. https://docs.perplexity.ai/docs/context/quickstart (verificado 2026-11-30; tier 3: official site)
6. Search the web - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/search-post (verificado 2026-11-30; tier 3: official site)
7. Fetch URL context - Perplexity. Perplexity AI. https://docs.perplexity.ai/api-reference/context-post (verificado 2026-11-30; tier 3: official site)

## Citar esta página

Mimirwiki. "Perplexity Time Machine." Versão 60bdbcd2, 2026-11-30. https://mimirwiki.com/pt/wiki/perplexity-time-machine
