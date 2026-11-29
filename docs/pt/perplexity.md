---
title: "Perplexity"
subtitle: "Mecanismo de respostas com IA e plataforma de API para desenvolvedores de múltiplos provedores, oferecendo as APIs Agent, Orchestrator, Search, Context, Monitor, Embeddings e Decisions"
canonical_url: https://mimirwiki.com/pt/wiki/perplexity
language: pt
page_class: entity
revision_sha256: 939155e812e2d5cff189bff2aef3b9ad952f332b5f20dc0bf93e0ec4f2ca1130
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/perplexity.md
  txt: https://mimirwiki.com/pt/wiki/perplexity.txt
  json: https://mimirwiki.com/pt/wiki/perplexity.json
  jsonld: https://mimirwiki.com/pt/wiki/perplexity.jsonld
translations:
  en: https://mimirwiki.com/wiki/perplexity
  ko: https://mimirwiki.com/ko/wiki/perplexity
  ja: https://mimirwiki.com/ja/wiki/perplexity
  zh: https://mimirwiki.com/zh/wiki/perplexity
  es: https://mimirwiki.com/es/wiki/perplexity
  de: https://mimirwiki.com/de/wiki/perplexity
  fr: https://mimirwiki.com/fr/wiki/perplexity
  ru: https://mimirwiki.com/ru/wiki/perplexity
  it: https://mimirwiki.com/it/wiki/perplexity
  hi: https://mimirwiki.com/hi/wiki/perplexity
  ar: https://mimirwiki.com/ar/wiki/perplexity
---

# Perplexity

> O Perplexity opera um mecanismo de respostas com IA fundamentado na web e uma plataforma de APIs para desenvolvedores com sete serviços, composta pela API Agent (`POST https://api.perplexity.ai/v1/agent`), API Orchestrator, API Search (US$ 5,00 por 1.000 requisições padrão ou US$ 1,00 por 1.000 requisições Fast Search, com até 5 consultas por requisição), API Context, API Monitor (US$ 1,00 por 1.000 execuções ou URLs obtidas), API Embeddings e API Decisions. Após encerrar o suporte legado ao Sonar Chat Completions em 27 de setembro de 2026, o Perplexity direcionou os desenvolvedores para a API Agent, compatível com o Open Responses, que oferece acesso unificado a modelos da OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI, NVIDIA e Sonar, com pesquisa integrada de web, finanças e pessoas, sandboxes de código e ferramentas MCP.

O Perplexity é uma plataforma de pesquisa em inteligência artificial e de mecanismo de respostas que combina indexação da web em tempo real com grandes modelos de linguagem para entregar respostas fundamentadas em citações, pesquisa agêntica autônoma e APIs para desenvolvedores. Após o encerramento do suporte legado ao Sonar Chat Completions em 27 de setembro de 2026, a plataforma para desenvolvedores (`docs.perplexity.ai`) está organizada em sete serviços modulares: a API Agent de múltiplos provedores, a API Orchestrator, a API Search, a API Context, a API Monitor, a API Embeddings e a API Decisions, além da interface de linha de comando `pplx` e dos servidores oficiais do Model Context Protocol (MCP).

**Também conhecido como:** Perplexity, Agent API, Orchestrator API, Search API, PerplexityBot, Motor de Respostas

## Fatos principais

- **Conjunto de APIs da plataforma principal:** API Agent, API Orchestrator, API Search, API Context, API Monitor, API Embeddings, API Decisions [7]
- **Marco do encerramento do Sonar:** 27 de setembro de 2026 (suporte ao Sonar Chat Completions encerrado; chamadas síncronas redirecionadas para a API Agent) [5]
- **Recursos da API Agent:** Padrão Open Responses, 5 níveis de esforço (de fast a xhigh), roteamento entre múltiplos provedores, sandboxes, pesquisa de Finanças e de Pessoas [5]
- **Preços de Search e Monitor:** API Search: US$ 5,00 por 1.000 requisições (US$ 1,00 por 1.000 no Fast Search, até 5 consultas por requisição); API Monitor: US$ 1,00 por 1.000 execuções ou URLs [4]
- **Rastreadores web e feeds de IP:** PerplexityBot/1.0 (21 prefixos IPv4) e Perplexity-User/1.0 (10 prefixos IPv4); nenhum dos dois treina modelos fundacionais [1]

## Dados básicos

- **Nome da plataforma:** Perplexity (Plataforma de API e Mecanismo de Respostas) [7]
- **Endpoint principal do agente:** POST https://api.perplexity.ai/v1/agent [6]
- **Compatibilidade com padrões de API:** Padrão Open Responses (API Agent); formatos de requisição OpenAI e Anthropic (API Orchestrator) [5]
- **Famílias de modelos suportadas:** Perplexity Sonar, OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI, NVIDIA [5]
- **Predefinições de esforço do agente:** fast (padrão), low, medium, high, xhigh [5]
- **Preço da API Search:** US$ 5,00 / 1.000 requisições (web padrão); US$ 1,00 / 1.000 requisições (search_type: "fast") [4]
- **Preço da API Monitor:** US$ 0,001 por execução de Search bem-sucedida (US$ 1 por 1.000); US$ 0,001 por URL de página obtida contabilizada (US$ 1 por 1.000) [4]
- **Data de encerramento do Sonar legado:** 27 de setembro de 2026 (suporte ao Sonar Chat Completions encerrado) [5]
- **Integrações de CLI e MCP:** Interface de linha de comando Perplexity (pplx), Servidor MCP da API Perplexity, Servidor MCP do Perplexity Computer, Decider para Mac [7]
- **Rastreadores web oficiais:** PerplexityBot/1.0 (perplexitybot.json) e Perplexity-User/1.0 (perplexity-user.json) [1]

## Arquitetura da plataforma de API Perplexity em sete pilares

No final de 2026, o Perplexity evoluiu de um único endpoint de chat com busca integrada para uma plataforma modular de sete APIs para desenvolvedores (`docs.perplexity.ai`), acompanhada de SDKs oficiais em Python e TypeScript (`perplexity` e `@perplexity-ai/perplexity_ai`), da interface de linha de comando `pplx` (Perplexity CLI), do Servidor MCP da API Perplexity e do Servidor MCP do Perplexity Computer:[5][6][7]

1. **API Agent (`POST https://api.perplexity.ai/v1/agent`)**: Interface unificada de agente, compatível com o Open Responses e de múltiplos provedores, que executa um loop interno de raciocínio e uso de ferramentas e retorna um array `output` tipado, contendo itens `search_results` estruturados e itens `message` com citações.[5][6] 2. **API Orchestrator**: Gateway de roteamento entre múltiplos provedores que permite aos desenvolvedores chamar modelos da Anthropic, OpenAI, Google, xAI e modelos de pesos abertos com uma única chave de API do Perplexity, nos formatos de requisição OpenAI ou Anthropic. Oferece roteamento automático de modelos (`perplexity/auto`), failover entre implantações, preservação de raciocínio entre turnos e cache de prompts.[7] 3. **API Search (`POST /search`)**: API de recuperação pura que retorna resultados ranqueados da web em JSON, com o texto extraído das páginas no campo `snippet` de cada resultado, sem invocar um modelo generativo de linguagem e sem cobrar taxas por token.[4][7] 4. **API Context**: Extrai Markdown limpo, HTML, links de saída, destaques relevantes para a consulta e pontuações de atualidade e de critérios a partir de URLs conhecidas.[7] 5. **API Monitor**: Executa monitores de Search agendados ou disparados por eventos e monitores de URLs de página para acompanhar mudanças na web ao longo do tempo.[4][7] 6. **API Embeddings**: Gera representações vetoriais, incluindo Standard Embeddings, Contextualized Embeddings e Contextualized Embeddings v2.[4][7] 7. **API Decisions**: Produz estimativas de probabilidade calibradas para cargas de trabalho de previsão e de tomada de decisão (em conjunto com o cliente Decider para Mac).[4][7]

## Transição do Sonar Chat Completions para a API Agent

O Perplexity encerrou oficialmente o suporte ao endpoint legado do Sonar Chat Completions (`POST https://api.perplexity.ai/v1/sonar`) em 27 de setembro de 2026.[5] Para preservar a compatibilidade com implantações de produção existentes, as requisições síncronas e de streaming do Sonar continuam funcionando, pois são reformuladas automaticamente no backend como requisições da API Agent, modelo a modelo. Já as requisições assíncronas legadas do Sonar não são mais reformuladas nem suportadas e devem migrar para o modo em segundo plano (background mode) da API Agent.[5]

Diferentemente do Sonar Chat Completions, que aceitava um array `messages` restrito aos modelos Sonar do Perplexity e retornava um array `choices` não tipado, a API Agent aceita uma carga `input` e segue a especificação portável Open Responses.[5] Com uma única chave de API do Perplexity, os desenvolvedores podem escolher modelos de oito famílias: os próprios modelos Sonar do Perplexity, OpenAI (como `openai/gpt-5.6-luna`), Anthropic, Google, xAI, Z.AI, Moonshot AI e NVIDIA, com cadeias configuráveis de fallback de modelos.[4][5]

A API Agent inclui predefinições de `effort` voltadas à pesquisa (`fast`, `low`, `medium`, `high` e `xhigh`) e perfis (Profiles) versionados e reutilizáveis que pré-configuram limites de loop, orçamentos de tokens e ferramentas integradas:[5][7]

- **Pesquisa como código e fundamentação em múltiplas fontes**: Pesquisa web integrada, obtenção de URLs, pesquisa de finanças (Finance Search) e pesquisa de pessoas (People Search).[5]
- **Sandbox de execução de código**: Sandbox isolado em contêiner que executa código gerado para calcular resultados matemáticos exatos, analisar dados e retornar arquivos gerados dentro de uma única requisição à API.[5][7]
- **MCP e funções personalizadas**: Suporte nativo a servidores externos do Model Context Protocol (MCP), junto com ferramentas de função personalizadas definidas pelo chamador.[5]

## Mecânica de preços e cobrança das APIs Search, Monitor e Agent

O Perplexity adota um modelo de cobrança por uso em todas as APIs, sem assinatura mensal obrigatória.[6] Nas APIs Agent e Orchestrator, os custos de tokens são cobrados de forma transparente às taxas publicadas por modelo, junto com cobranças separadas por invocação ou por tempo de contêiner para as ferramentas (por exemplo, sandboxes de código são cobrados por bloco iniciado de 20 minutos de execução em contêiner, mais as pesquisas web do SDK executadas dentro do sandbox, enquanto certas invocações de ferramentas integradas são cobradas a US$ 1,00 por 1.000 invocações).[4][6]

Para cargas de recuperação e monitoramento, o Perplexity cobra estritamente por unidade de requisição ou de execução, sem cobrança de tokens:[4]

| Serviço de API | Modo / Unidade | Preço por 1.000 unidades | Custo por unidade e regras de cobrança |
| --- | --- | --- | --- |
| API Search | Pesquisa web padrão (`POST /search`) | US$ 5,00 / 1 mil requisições | US$ 0,005 por requisição bem-sucedida; uma única requisição pode agrupar um array de até 5 consultas (até 20 resultados) como 1 unidade de cobrança |
| API Search | Fast Search (`search_type: "fast"`) | US$ 1,00 / 1 mil requisições | US$ 0,001 por requisição bem-sucedida (recuperação de menor latência; até 5 consultas por requisição contam como 1 unidade de cobrança) |
| API Monitor | Execução de Search Monitor | US$ 1,00 / 1 mil execuções | US$ 0,001 por execução de Search bem-sucedida, independentemente do número de buscas ou resultados dentro da execução |
| API Monitor | Obtenção de Page Monitor | US$ 1,00 / 1 mil URLs | US$ 0,001 por URL obtida contabilizada em uma execução de Page bem-sucedida |

Na API Search, requisições inválidas, requisições limitadas por taxa (`429`) e erros upstream nunca são cobrados, enquanto uma resposta HTTP 200 válida é cobrada como uma unidade, mesmo que a consulta não retorne resultados.[4] Na API Monitor, execuções com falha ou ignoradas não geram cobrança.[4]

## Rastreadores do Perplexity (PerplexityBot e Perplexity-User) e regras de WAF

O Perplexity coleta e verifica informações da web por meio de dois user agents HTTP distintos, nenhum dos quais é usado para rastrear conteúdo para treinar modelos fundacionais de IA:[1]

1. **`PerplexityBot`**: O rastreador automatizado de indexação usado para exibir e vincular sites nos resultados de busca do Perplexity.[1] Ele respeita as diretivas do `robots.txt` (com alterações refletidas em aproximadamente 24 horas), envia a string de user agent `Mozilla/5.0 (compatible; PerplexityBot/1.0; +https://perplexity.ai/perplexitybot)` e publica sua lista oficial de IPs IPv4 permitidos em `https://www.perplexity.ai/perplexitybot.json`.[1] Na atualização do feed de `2026-11-18T16:30:18`, o `perplexitybot.json` lista 21 prefixos IPv4 `/32`: `107.20.236.150/32`, `18.210.92.235/32`, `18.97.1.228/32`, `18.97.9.96/32` até `18.97.9.103/32`, `3.222.232.239/32`, `3.224.62.45/32` e `3.41.218.160/32` até `3.41.218.167/32`.[2] 2. **`Perplexity-User`**: O buscador de ações do usuário em tempo real, acionado quando um usuário faz ao Perplexity uma pergunta que exige visitar uma página web específica para responder e citar.[1] Como as buscas são iniciadas diretamente por requisições do usuário, o `Perplexity-User` geralmente ignora as regras do `robots.txt`, identifica-se como `Mozilla/5.0 (compatible; Perplexity-User/1.0; +https://perplexity.ai/perplexity-user)` e publica sua lista de IPv4 permitidos em `https://www.perplexity.ai/perplexity-user.json` (que, na atualização de `2026-10-28T16:48:51`, lista 10 prefixos IPv4 `/32`: `18.97.43.80/32` até `18.97.43.87/32`, `34.193.163.52/32` e `44.208.221.197/32`).[1][3]

Para operadores de sites que usam Web Application Firewalls (WAF), como o Cloudflare WAF ou o AWS WAF, o Perplexity recomenda combinar a correspondência de substring em `http.user_agent` com a verificação do IP de origem contra os endpoints JSON ativos (`perplexitybot.json` e `perplexity-user.json`) em uma regra de alta prioridade do tipo `Skip` ou `Allow`. Observa também que o Bot Fight Mode gratuito do Cloudflare não pode ser contornado por regras personalizadas de WAF e pode ainda desafiar bots do Perplexity se permanecer ativado.[1]

## Perguntas frequentes

### O que aconteceu com a API Sonar Chat Completions do Perplexity?

O suporte ao Sonar Chat Completions foi encerrado em 27 de setembro de 2026, e a função foi substituída pela API Agent do Perplexity (POST https://api.perplexity.ai/v1/agent). As requisições síncronas e de streaming do Sonar existentes continuam funcionando, pois o Perplexity as reformula automaticamente no backend como chamadas da API Agent. Já as requisições assíncronas do Sonar não são mais suportadas e devem migrar para o modo em segundo plano (background mode) da API Agent. [5]

### Como a API Search do Perplexity é precificada e cobrada?

A API Search retorna, em JSON, resultados ranqueados da web com trechos de texto extraídos, sem invocar um LLM e sem cobrar taxas por token. A Search padrão custa US$ 5,00 por 1.000 requisições bem-sucedidas de POST /search (US$ 0,005 por requisição), e a Fast Search (search_type: "fast") custa US$ 1,00 por 1.000 requisições bem-sucedidas (US$ 0,001 por requisição). Uma única chamada a POST /search pode incluir um array de até cinco consultas e ainda assim é cobrada como uma única unidade de cobrança. Requisições inválidas, limitadas por taxa ou com falha não são cobradas. [4]

### Qual é a diferença entre a API Agent e a API Orchestrator do Perplexity?

A API Agent segue a especificação Open Responses e executa um loop agêntico completo de várias etapas, com ferramentas integradas (pesquisa web, Finance Search, People Search, obtenção de URLs, sandboxes de execução de código de 20 minutos e servidores MCP) e níveis de esforço pré-ajustados (fast, low, medium, high, xhigh). Ela retorna uma resposta com citações e resultados de busca tipados. A API Orchestrator é um gateway de modelos de múltiplos provedores que permite aos desenvolvedores chamar modelos da Anthropic, OpenAI, Google, xAI e modelos de pesos abertos nos formatos de requisição padrão da OpenAI ou da Anthropic, com roteamento perplexity/auto, failover entre implantações e cache de prompts. [7]

### Qual é a diferença entre PerplexityBot e Perplexity-User no robots.txt?

O PerplexityBot/1.0 é o rastreador automatizado de busca do Perplexity, que indexa sites para que possam aparecer nos resultados de busca do Perplexity. Ele obedece às regras do robots.txt (atualizadas em até 24 horas) e usa IPs publicados em perplexity.ai/perplexitybot.json. O Perplexity-User/1.0 busca páginas específicas sob demanda quando um usuário ativo faz uma pergunta ao Perplexity. Como age por pedido direto do usuário, geralmente ignora o robots.txt e usa IPs publicados em perplexity.ai/perplexity-user.json. Nenhum dos dois coleta dados para treinar modelos fundacionais de IA. [1]

## Frases citáveis

- O Perplexity encerrou o suporte ao Sonar Chat Completions legado em 27 de setembro de 2026, reformulando automaticamente as chamadas Sonar síncronas e de streaming em requisições da API Agent e descontinuando as requisições Sonar assíncronas em favor do modo em segundo plano. [5]
- A plataforma de API do Perplexity é composta por sete APIs principais: API Agent, API Orchestrator, API Search, API Context, API Monitor, API Embeddings e API Decisions, além da CLI pplx e dos servidores MCP. [4][7]
- A API Agent (POST https://api.perplexity.ai/v1/agent) segue o padrão Open Responses, oferece cinco níveis de esforço (fast, low, medium, high, xhigh) e roteia entre modelos da Sonar, OpenAI, Anthropic, Google, xAI, Z.AI, Moonshot AI e NVIDIA, com pesquisa integrada de web, finanças e pessoas, sandboxes de código e integração MCP. [5][6]
- A API Search do Perplexity cobra US$ 5,00 por 1.000 requisições padrão bem-sucedidas ou US$ 1,00 por 1.000 requisições Fast Search, sem taxas por token, contando uma requisição com um array de até cinco consultas como uma única unidade de cobrança. [4]
- O Perplexity opera dois agentes web, o PerplexityBot/1.0 (21 prefixos IPv4 /32 publicados em 18 de novembro de 2026) para indexação de busca e o Perplexity-User/1.0 (10 prefixos IPv4 /32 publicados em 28 de outubro de 2026) para buscas iniciadas pelo usuário, e afirma que nenhum dos dois rastreia conteúdo para treinar modelos fundacionais de IA. [1][2][3]

## Linha do tempo

- 2026-09-27: O Perplexity encerra oficialmente o suporte ao Sonar Chat Completions legado, migrando os desenvolvedores para a API Agent baseada no Open Responses. [5]
- 2026-10-28: O Perplexity atualiza o feed de lista de IPs permitidos publicado para o Perplexity-User (perplexity-user.json) com 10 prefixos /32. [3]
- 2026-11-18: O Perplexity atualiza o feed de lista de IPs permitidos publicado para o PerplexityBot (perplexitybot.json) com 21 prefixos /32. [2]

## Fontes

1. Perplexity Crawlers - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/resources/perplexity-crawlers (verificado 2026-11-23; tier 3: official site)
2. PerplexityBot Published IPv4 Prefixes (perplexitybot.json). Perplexity. publicado 2026-11-18. https://www.perplexity.ai/perplexitybot.json (verificado 2026-11-23; tier 3: official site)
3. Perplexity-User Published IPv4 Prefixes (perplexity-user.json). Perplexity. publicado 2026-10-28. https://www.perplexity.ai/perplexity-user.json (verificado 2026-11-23; tier 3: official site)
4. Pricing - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/getting-started/pricing (verificado 2026-11-23; tier 3: official site)
5. Migrate from Sonar to the Agent API - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/agent-api/migrate-from-sonar/overview (verificado 2026-11-23; tier 3: official site)
6. Agent API Quickstart - Perplexity API Documentation. Perplexity. https://docs.perplexity.ai/docs/agent-api/quickstart (verificado 2026-11-23; tier 3: official site)
7. Perplexity API Documentation Index (llms.txt). Perplexity. https://docs.perplexity.ai/llms.txt (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "Perplexity." Versão 939155e8, 2026-11-23. https://mimirwiki.com/pt/wiki/perplexity
