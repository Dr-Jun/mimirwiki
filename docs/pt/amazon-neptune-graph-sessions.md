---
title: "Amazon Neptune Graph Sessions"
subtitle: "Modo gerenciado de computação para grafos com redução automática a zero no Amazon Neptune Analytics, voltado a agentes de IA e cargas de trabalho intermitentes"
canonical_url: https://mimirwiki.com/pt/wiki/amazon-neptune-graph-sessions
language: pt
page_class: entity
revision_sha256: bcde067bc8c20bea97654f8b3b870143a259c3da5115693217b634aa42bcf133
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/amazon-neptune-graph-sessions.md
  txt: https://mimirwiki.com/pt/wiki/amazon-neptune-graph-sessions.txt
  json: https://mimirwiki.com/pt/wiki/amazon-neptune-graph-sessions.json
  jsonld: https://mimirwiki.com/pt/wiki/amazon-neptune-graph-sessions.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-neptune-graph-sessions
  ko: https://mimirwiki.com/ko/wiki/amazon-neptune-graph-sessions
  ja: https://mimirwiki.com/ja/wiki/amazon-neptune-graph-sessions
  zh: https://mimirwiki.com/zh/wiki/amazon-neptune-graph-sessions
  es: https://mimirwiki.com/es/wiki/amazon-neptune-graph-sessions
  de: https://mimirwiki.com/de/wiki/amazon-neptune-graph-sessions
  fr: https://mimirwiki.com/fr/wiki/amazon-neptune-graph-sessions
  ru: https://mimirwiki.com/ru/wiki/amazon-neptune-graph-sessions
  it: https://mimirwiki.com/it/wiki/amazon-neptune-graph-sessions
  hi: https://mimirwiki.com/hi/wiki/amazon-neptune-graph-sessions
  ar: https://mimirwiki.com/ar/wiki/amazon-neptune-graph-sessions
---

# Amazon Neptune Graph Sessions

> O Amazon Neptune Graph Sessions é um modo de computação para grafos do Amazon Neptune Analytics, lançado em 27 de novembro de 2026, que pode reduzir a capacidade computacional a zero. As sessões começam com 4 s-NCU ou 8 s-NCU e podem usar até o dobro da memória inicial. Elas param automaticamente após 15 minutos de inatividade e retomam em menos de 20 segundos, preservando os dados do grafo e os índices vetoriais.

O Amazon Neptune Graph Sessions é um modo de computação gerenciado do Amazon Neptune Analytics que a Amazon Web Services (AWS) disponibilizou de forma geral em 27 de novembro de 2026. O modo executa grafos menores com ajuste automático de memória, redução automática da capacidade computacional a zero após 15 minutos de inatividade e retomada automática quando chega a próxima consulta. Enquanto os grafos provisionados do Neptune Analytics exigem no mínimo 16 m-NCU e recursos computacionais dedicados sempre ativos, as sessões de grafo começam com 4 s-NCU ou 8 s-NCU e preservam os dados do grafo, os índices vetoriais e a configuração enquanto estão paradas. A AWS projetou o modo para agentes de IA, assistentes GraphRAG e cargas de trabalho analíticas por locatário ou intermitentes.

**Também conhecido como:** Neptune Graph Sessions, Amazon Neptune Analytics Graph Sessions

## Fatos principais

- **Disponibilidade geral:** 27 de novembro de 2026 (AWS) [1]
- **Capacidade inicial e máxima:** 4 s-NCU (até 8 s-NCU) ou 8 s-NCU (até 16 s-NCU) (em 2026-11-30) [1]
- **Parada e retomada automáticas:** Parada após 15 min de inatividade, criação em cerca de 30 s e retomada em menos de 20 s (em 2026-11-30) [2]
- **Regiões da AWS com disponibilidade:** 10 regiões (leste e oeste dos EUA, Ásia-Pacífico e Europa) (em 2026-11-30) [4]
- **Cotas padrão por região:** Até 25 sessões no total e até 10 sessões ativas (cotas ajustáveis) (em 2026-11-30) [4]

## Dados básicos

- **Fornecedor:** Amazon Web Services (AWS) [1]
- **Serviço:** Amazon Neptune Analytics [2]
- **Data de lançamento:** 27 de novembro de 2026 [6]
- **Unidade de capacidade:** s-NCU (unidades de capacidade do Neptune para sessões) [1]
- **Tempo de inatividade até a parada automática:** 15 minutos sem tráfego [3]
- **Snapshots de grafos:** Sem suporte no Graph Sessions [4]
- **Parâmetro de configuração:** computeConfiguration (substitui o parâmetro descontinuado provisionedMemory) [6]

## Arquitetura e escalabilidade do Amazon Neptune Graph Sessions

O Amazon Neptune Graph Sessions usa o mesmo mecanismo do Neptune Analytics, as mesmas APIs, o mesmo console e as mesmas permissões do AWS Identity and Access Management (IAM) que os grafos provisionados do Neptune Analytics. O que muda é a forma de alocar e cobrar os recursos computacionais.[2][5] Os desenvolvedores escolhem entre um grafo provisionado e uma sessão de grafo por meio do parâmetro obrigatório `computeConfiguration`, introduzido em 27 de novembro de 2026, quando `provisionedMemory` foi descontinuado.[5][6]

Cada sessão de grafo começa com 4 s-NCU (unidades de capacidade do Neptune para sessões) ou 8 s-NCU de memória de trabalho e pode usar até o dobro da capacidade inicial (até 8 s-NCU para uma sessão de 4 s-NCU e até 16 s-NCU para uma sessão de 8 s-NCU).[1] Segundo a AWS, a criação de uma sessão de grafo leva cerca de 30 segundos. As sessões são voltadas a cargas de trabalho de agentes, assistentes GraphRAG e grafos isolados por locatário cujo tráfego é intermitente ou imprevisível.[1][2]

## Parada automática, retomada e cobrança no Amazon Neptune Graph Sessions

O Amazon Neptune Graph Sessions gerencia automaticamente o ciclo de vida dos recursos computacionais, sem exigir chamadas manuais para iniciar ou parar as sessões.[3] Enquanto está ativa, a sessão atende a consultas com o desempenho integral do mecanismo e emite métricas no Amazon CloudWatch. A cobrança inclui o armazenamento e o uso de recursos computacionais por segundo, com base na memória usada e respeitando a capacidade inicial escolhida como mínimo.[3]

Após 15 minutos sem tráfego, a sessão para automaticamente e a capacidade computacional cai a zero.[1][3] Enquanto a sessão está parada, a AWS preserva os dados do grafo, os índices vetoriais e a configuração, dispensando o recarregamento dos dados. Nesse período, a conta paga apenas pelo armazenamento dos dados preservados e não incorre em cobranças por computação.[3][5] Quando chega uma nova consulta, a sessão é retomada automaticamente em menos de 20 segundos.[2][5]

## Comparação entre o Amazon Neptune Graph Sessions e os grafos provisionados

A documentação da AWS diferencia o Amazon Neptune Graph Sessions dos grafos provisionados do Neptune Analytics pela continuidade da carga de trabalho, pela capacidade mínima e pelos recursos compatíveis.[1][4][5]

| Característica | Neptune Graph Sessions | Grafos provisionados |
| --- | --- | --- |
| Capacidade mínima | 4 s-NCU ou 8 s-NCU | Mínimo de 16 m-NCU |
| Comportamento dos recursos computacionais | A capacidade cai a zero após 15 min de inatividade e é retomada em menos de 20 s | Os recursos dedicados permanecem ativos até que o grafo seja parado ou excluído |
| Cargas de trabalho mais adequadas | Agentes de IA, GraphRAG, cargas por locatário e consultas intermitentes | Pipelines contínuos (24 horas por dia, 7 dias por semana), alta demanda de memória e requisitos rigorosos de latência para a primeira consulta |
| Snapshots de grafos | Sem suporte | Com suporte (cota padrão de 50 por região) |
| Cota padrão por região | 25 sessões no total, das quais até 10 ativas (cotas ajustáveis) | 10 grafos provisionados (cota ajustável) |

Em 30 de novembro de 2026, o Amazon Neptune Graph Sessions estava disponível em 10 regiões da AWS: `us-east-1`, `us-east-2`, `us-west-2`, `ap-south-1`, `ap-southeast-1`, `ap-southeast-2`, `ap-northeast-1`, `eu-central-1`, `eu-west-1` e `eu-north-1`.[4] A taxa de processamento aumenta com o número de vCPUs e chega a cerca de 40 solicitações por segundo com 4 vCPUs. Se a conta atingir a cota máxima de sessões de grafo ativas (10 por padrão), uma sessão parada não poderá ser iniciada automaticamente quando chegar uma consulta.[4]

## Escopo e detalhes ainda não confirmados sobre o Amazon Neptune Graph Sessions

As especificações do Amazon Neptune Graph Sessions apresentadas neste artigo constam do anúncio da AWS de 27 de novembro de 2026 e do guia do usuário do Neptune Analytics, verificados em 30 de novembro de 2026.[1][2][3][4][5][6] Os valores totais cobrados por cargas de trabalho reais, os resultados de testes independentes de latência das consultas e os tempos exatos de retomada para grafos de diferentes tamanhos ainda carecem de confirmação fora da documentação da AWS.[1][2]

## Perguntas frequentes

### Qual é a diferença entre o Amazon Neptune Graph Sessions e os grafos provisionados do Neptune Analytics?

As sessões do Neptune Graph Sessions começam com 4 ou 8 s-NCU, ante o mínimo de 16 m-NCU dos grafos provisionados. Os recursos computacionais das sessões são desativados automaticamente após 15 minutos de inatividade e voltam a operar em menos de 20 segundos. Os grafos provisionados mantêm recursos computacionais dedicados em funcionamento contínuo e oferecem suporte a snapshots de grafos. [1][4][5]

### Os dados do grafo são perdidos quando a capacidade de uma sessão do Neptune Graph Sessions cai a zero?

Não. Quando uma sessão para automaticamente após 15 minutos sem tráfego, a AWS preserva os dados do grafo, os índices vetoriais e a configuração. Assim, a sessão é retomada sem precisar recarregar os dados, e a cobrança durante a parada se limita ao armazenamento. [3][5]

### Em quais regiões da AWS o Amazon Neptune Graph Sessions está disponível?

Em 30 de novembro de 2026, o Neptune Graph Sessions estava disponível em 10 regiões: us-east-1, us-east-2, us-west-2, ap-south-1, ap-southeast-1, ap-southeast-2, ap-northeast-1, eu-central-1, eu-west-1 e eu-north-1. [4]

### Quais cotas se aplicam ao Amazon Neptune Graph Sessions?

As cotas padrão por região são ajustáveis e permitem até 25 sessões de grafo no total e até 10 sessões ativas simultaneamente. Quando o limite de sessões ativas é atingido, as sessões paradas não podem ser retomadas automaticamente ao receber uma consulta. [4]

## Frases citáveis

- A AWS lançou o Amazon Neptune Graph Sessions em disponibilidade geral em 27 de novembro de 2026. [1][6]
- As sessões do Neptune Graph Sessions começam com 4 s-NCU (com capacidade de até 8 s-NCU) ou 8 s-NCU (com capacidade de até 16 s-NCU), ante o mínimo de 16 m-NCU dos grafos provisionados. [1]
- A criação de uma sessão do Neptune Graph Sessions leva cerca de 30 segundos. A sessão para automaticamente após 15 minutos sem tráfego e é retomada em menos de 20 segundos quando chega uma consulta. [2][3]
- Enquanto estão paradas, as sessões do Neptune Graph Sessions preservam os dados do grafo, os índices vetoriais e a configuração. A cobrança se limita ao armazenamento, sem custos de computação. [3][5]
- Em 30 de novembro de 2026, o Neptune Graph Sessions estava disponível em 10 regiões da AWS, não oferecia suporte a snapshots de grafos e tinha cotas padrão ajustáveis de 25 sessões no total e 10 sessões ativas por região. [4]

## Linha do tempo

- 2026-03-09: A AWS amplia a disponibilidade do Amazon Neptune Analytics para mais 14 regiões da AWS. [6]
- 2026-10-30: A AWS atualiza o Neptune Analytics com os algoritmos bfs.path, de detecção de comunidades de Leiden e de centralidade de autovetor. [6]
- 2026-11-27: A AWS lança o Amazon Neptune Graph Sessions em disponibilidade geral e introduz o parâmetro computeConfiguration. [1][6]

## Fontes

1. Amazon Neptune introduces Neptune Graph Sessions, smaller graphs designed for agents that scale to zero and resume automatically. Amazon Web Services (AWS). publicado 2026-11-27. https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-neptune-graph-sessions-generally-available/ (verificado 2026-11-30; tier 3: official site)
2. How Neptune Graph Sessions work - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/graph-sessions.html (verificado 2026-11-30; tier 3: official site)
3. Automatic stop and start for Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/managing-sessions-auto-stop-start.html (verificado 2026-11-30; tier 3: official site)
4. Limits for Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/analytics-limits.html (verificado 2026-11-30; tier 3: official site)
5. Choosing a graph type: provisioned graphs and Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/gettingStarted-graph-types.html (verificado 2026-11-30; tier 3: official site)
6. Changes and updates to Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/doc-history.html (verificado 2026-11-30; tier 3: official site)

## Citar esta página

Mimirwiki. "Amazon Neptune Graph Sessions." Versão bcde067b, 2026-11-30. https://mimirwiki.com/pt/wiki/amazon-neptune-graph-sessions
