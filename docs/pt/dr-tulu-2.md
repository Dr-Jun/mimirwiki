---
title: "DR Tulu 2"
subtitle: "Agente aberto de pesquisa profunda de 4 bilhões de parâmetros do Allen Institute for AI treinado em ambientes de busca simulados"
canonical_url: https://mimirwiki.com/pt/wiki/dr-tulu-2
language: pt
page_class: entity
revision_sha256: e26108bfee0506b9728a95d62f785229428bd2821c5e80eb5442bde30066f327
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/dr-tulu-2.md
  txt: https://mimirwiki.com/pt/wiki/dr-tulu-2.txt
  json: https://mimirwiki.com/pt/wiki/dr-tulu-2.json
  jsonld: https://mimirwiki.com/pt/wiki/dr-tulu-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/dr-tulu-2
  ko: https://mimirwiki.com/ko/wiki/dr-tulu-2
  ja: https://mimirwiki.com/ja/wiki/dr-tulu-2
  zh: https://mimirwiki.com/zh/wiki/dr-tulu-2
  es: https://mimirwiki.com/es/wiki/dr-tulu-2
  de: https://mimirwiki.com/de/wiki/dr-tulu-2
  fr: https://mimirwiki.com/fr/wiki/dr-tulu-2
  ru: https://mimirwiki.com/ru/wiki/dr-tulu-2
  it: https://mimirwiki.com/it/wiki/dr-tulu-2
  hi: https://mimirwiki.com/hi/wiki/dr-tulu-2
  ar: https://mimirwiki.com/ar/wiki/dr-tulu-2
---

# DR Tulu 2

> Anunciado em 1º de dezembro de 2026, o DR Tulu 2 combina o modelo de 4 bilhões de parâmetros DR-Tulu2-4B (pós-treinado diretamente a partir do Qwen3.5-4B por aprendizado por reforço sem ajuste fino supervisionado nem destilação) com o DR-Anything, uma estrutura separada que constrói ambientes locais de busca simulados. O Ai2 publicou os pesos sob a licença Apache 2.0, o código de treinamento e avaliação no GitHub, um relatório técnico e três conjuntos de dados de domínio sob ODC-By (web geral, ciência e finanças). O Ai2 relatou pontuações de ponta entre os agentes abertos de DR comparados em 9 de 10 benchmarks e nenhuma lacuna observada entre simulação e realidade.

DR Tulu 2 (lançado como o modelo DR-Tulu2-4B) é um agente aberto de pesquisa profunda (deep research, DR) desenvolvido pelo Allen Institute for AI (Ai2) e colaboradores acadêmicos para realizar buscas em múltiplos turnos, leitura e síntese na web e em corpora de domínio.

**Também conhecido como:** DR-Tulu2-4B, DR-Anything, Ai2 DR Tulu 2

## Fatos principais

- **Desenvolvedor:** Allen Institute for AI (Ai2) e colaboradores universitários [4]
- **Data de lançamento:** 1º de dezembro de 2026 [1]
- **Modelo base e tamanho:** Qwen3.5-4B (4B parâmetros densos, contexto de 128K) [4]
- **Método de treinamento:** RL direto em ambientes simulados via DR-Anything [1]
- **Licença do modelo:** Apache 2.0 (conjuntos de dados licenciados à parte em ODC-By) [4]

## Dados básicos

- **Nome do projeto:** DR Tulu 2 (modelo: DR-Tulu2-4B) [1]
- **Estrutura:** DR-Anything (gerador de ambiente de busca simulado) [1]
- **Desenvolvedor:** Ai2, UW, Universidade de Waterloo, CMU [4]
- **Data de lançamento:** 1º de dezembro de 2026 [1]
- **Modelo base:** Qwen3.5-4B [4]
- **Parâmetros:** 4 bilhões (denso) [4]
- **Rollout de treinamento:** Contexto de 128K tokens; até 150 chamadas de ferramenta por rollout [4]
- **Domínios lançados:** Web geral, literatura científica, relatórios financeiros [1]
- **Licença do modelo:** Apache 2.0 [4]
- **Licença dos dados:** ODC-By (corpora web, científico e financeiro) [5]

## Visão geral do DR Tulu 2 e lançamento em dezembro de 2026

O DR Tulu 2 foi lançado em 1º de dezembro de 2026 pelo Allen Institute for AI (Ai2) em conjunto com pesquisadores da Universidade de Washington, da Universidade de Waterloo e da Universidade Carnegie Mellon, como o segundo de quatro lançamentos abertos do evento Beyond the Model do Ai2. O lançamento inclui o modelo de agente de 4 bilhões de parâmetros DR-Tulu2-4B, a estrutura de geração de ambientes DR-Anything, código aberto de avaliação e treinamento, um relatório técnico e três ambientes de busca por domínio.[1][4]

O Ai2 distingue o modelo de agente da estrutura de ambiente: o DR-Tulu2-4B é o modelo que formula consultas de busca iterativamente, abre páginas e sintetiza respostas ao longo de múltiplos turnos, enquanto o DR-Anything é a estrutura separada usada para sintetizar perguntas de pesquisa, verificadores e corpora locais de documentos para treinamento.[1][2]

## DR Tulu 2, DR-Anything e aprendizado por reforço simulado

Treinar agentes de pesquisa profunda com aprendizado por reforço (RL) usando APIs comerciais de busca web em tempo real é limitado por taxas por consulta, limites de taxa de requisições e latência de rede. O DR-Anything resolve esse gargalo recebendo uma coleção de documentos e um pequeno conjunto de perguntas iniciais, sintetizando perguntas de pesquisa fundamentadas e verificadores de avaliação, e expandindo um corpus local pesquisável (servido por índices BM25 locais) com páginas web que um agente provavelmente consultaria.[1][2][3]

O DR-Tulu2-4B é pós-treinado com aprendizado por reforço aplicado diretamente ao Qwen3.5-4B, sem ajuste fino supervisionado (SFT) nem destilação a partir de um modelo professor maior. De acordo com o cartão do modelo no Hugging Face, o modelo denso de 4B é treinado com uma janela de contexto de 128K tokens e até 150 chamadas de ferramenta por rollout, interagindo com ferramentas locais de busca e terminal web.[4]

## Benchmarks relatados e eficiência de treinamento do DR Tulu 2

Em seu relatório técnico e publicação de lançamento, o Ai2 relatou que o DR-Tulu2-4B alcançou precisão de ponta entre os agentes abertos de pesquisa profunda comparados em 9 de 10 benchmarks que abrangem pesquisa web geral, financeira e científica. O Ai2 afirmou que o DR-Tulu2-4B superou a linha de base aberta mais forte avaliada (Tongyi DeepResearch com sumarizador de páginas) por 9,7 pontos em média nos dez benchmarks, e superou em mais de 8 pontos em média um agente construído sobre o modelo muito maior Nemotron 3 Super 120B-A12B.[1][2]

Na Figura 4(a) do relatório técnico, o Ai2 comparou o treinamento na web ao vivo com o treinamento simulado em três tarefas após 200 atualizações de treinamento, relatando uma precisão média de 38,2 para o treinamento simulado contra 35,4 para o treinamento na web ao vivo, indicando nenhuma lacuna observada entre simulação e realidade nesses experimentos. Os autores também relataram um tempo de espera de busca por rollout 233 vezes mais rápido (0,8 segundo contra 186 segundos) e um custo experimental de busca 260 vezes menor (US$ 17,52 contra US$ 4.548) ao mover a busca para o modo offline.[2]

## Artefatos abertos, licenciamento e limites não verificados do DR Tulu 2

O Ai2 publicou os pesos do DR-Tulu2-4B no Hugging Face e suas receitas de treinamento Prime-RL, o cliente de avaliação Verifiers e o construtor local de índices BM25 no GitHub sob a licença Apache 2.0, sujeitos às Diretrizes de Uso Responsável do Ai2 para fins de pesquisa e educação. Os três conjuntos de dados de domínio associados no Hugging Face (allenai/dr-tulu2-web, allenai/dr-tulu2-science e allenai/dr-tulu2-finance) são distribuídos separadamente sob a licença ODC-By.[3][4][5][6][7]

Em 2 de dezembro de 2026, todos os números de precisão e custo provêm do próprio relatório técnico do Ai2 e de seu ambiente experimental controlado. A replicação independente por terceiros, a generalização para idiomas diferentes do inglês ou distribuições de documentos não vistas e os custos completos de operação em produção (em contraste com taxas experimentais de API de busca) permanecem sem verificação.[2]

## Perguntas frequentes

### Qual é a diferença entre o DR Tulu 2 e o DR-Anything?

DR Tulu 2 (lançado como DR-Tulu2-4B) é o modelo de agente de pesquisa profunda de 4 bilhões de parâmetros que realiza buscas e sintetiza respostas. DR-Anything é a estrutura separada construída pelo Ai2 para gerar automaticamente perguntas de treinamento, verificadores e ambientes locais de busca simulados. [1][2]

### Qual modelo base e método de treinamento o DR-Tulu2-4B utiliza?

O DR-Tulu2-4B é pós-treinado diretamente a partir do Qwen3.5-4B usando aprendizado por reforço em ambientes de busca simulados, sem ajuste fino supervisionado (SFT) nem destilação de um modelo professor. [4]

### Como o treinamento simulado se comparou ao treinamento com busca web ao vivo nos testes do Ai2?

Na Figura 4(a) do relatório técnico do Ai2 em 200 atualizações em três tarefas, o treinamento simulado atingiu precisão média de 38,2 contra 35,4 do treinamento na web ao vivo, reduzindo o tempo de espera de busca em 233 vezes e os custos experimentais de busca de US$ 4.548 para US$ 17,52. [2]

### Quais licenças se aplicam aos pesos, ao código e aos conjuntos de dados do DR Tulu 2?

Os pesos do modelo DR-Tulu2-4B e o repositório no GitHub são licenciados sob Apache 2.0, enquanto os três conjuntos de dados publicados no Hugging Face (web, ciência e finanças) possuem a licença ODC-By. [3][4][5][6][7]

## Frases citáveis

- O Ai2 lançou o DR Tulu 2 (DR-Tulu2-4B) e o DR-Anything em 1º de dezembro de 2026, juntamente com código, relatório técnico e ambientes de web, ciência e finanças. [1][2][3]
- O DR-Tulu2-4B é pós-treinado diretamente do Qwen3.5-4B por aprendizado por reforço sem SFT nem destilação, usando contexto de 128K e até 150 chamadas de ferramenta por rollout. [4][1]
- O Ai2 relatou resultados de ponta entre os agentes abertos de pesquisa profunda comparados em 9 de 10 benchmarks e um ganho médio de 9,7 pontos sobre o Tongyi DeepResearch. [1][2]
- Na comparação da Figura 4(a) do Ai2 em 200 atualizações em três tarefas, o treinamento simulado marcou 38,2 contra 35,4 no treinamento na web ao vivo, com busca experimental 233x mais rápida e 260x mais barata. [2]
- Os pesos do DR-Tulu2-4B e o código no GitHub são lançados sob Apache 2.0, enquanto os conjuntos de dados web, científico e financeiro no Hugging Face são licenciados sob ODC-By. [4][3][5][6][7]

## Linha do tempo

- 2026-12-01: O Allen Institute for AI (Ai2) e colaboradores universitários lançam o DR Tulu 2 (DR-Tulu2-4B), o DR-Anything, relatório técnico, código e pesos sob Apache 2.0 e três conjuntos de dados de busca simulada sob ODC-By. [1][2][3][4]

## Fontes

1. Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments. Allen Institute for AI (Ai2). publicado 2026-12-01. https://allenai.org/blog/dr-tulu2 (verificado 2026-12-02; tier 3: official site)
2. DR Tulu 2: Scaling Simulated Environments for Deep Research Agents. Allen Institute for AI (Ai2). publicado 2026-12-01. https://allenai.org/papers/dr-tulu2 (verificado 2026-12-02; tier 3: official site)
3. allenai/dr-tulu2 Official Repository. GitHub (Allen Institute for AI). publicado 2026-12-01. https://github.com/allenai/dr-tulu2 (verificado 2026-12-02; tier 3: official site)
4. allenai/DR-Tulu2-4B Model Card. Hugging Face. publicado 2026-12-01. https://huggingface.co/allenai/DR-Tulu2-4B (verificado 2026-12-02; tier 3: official site)
5. allenai/dr-tulu2-web Dataset Card. Hugging Face. publicado 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-web (verificado 2026-12-02; tier 3: official site)
6. allenai/dr-tulu2-science Dataset Card. Hugging Face. publicado 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-science (verificado 2026-12-02; tier 3: official site)
7. allenai/dr-tulu2-finance Dataset Card. Hugging Face. publicado 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-finance (verificado 2026-12-02; tier 3: official site)

## Citar esta página

Mimirwiki. "DR Tulu 2." Versão e26108bf, 2026-12-02. https://mimirwiki.com/pt/wiki/dr-tulu-2
