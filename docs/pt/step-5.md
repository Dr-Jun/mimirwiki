---
title: "Step 5"
subtitle: "Modelo de linguagem multimodal para raciocínio e tarefas de agentes, desenvolvido pela StepFun, com janela de contexto de 1 milhão de tokens"
canonical_url: https://mimirwiki.com/pt/wiki/step-5
language: pt
page_class: entity
revision_sha256: 327ae04df1e6d11c52942252c43b95de17304968ef8914e9171391e92a92c2c1
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/step-5.md
  txt: https://mimirwiki.com/pt/wiki/step-5.txt
  json: https://mimirwiki.com/pt/wiki/step-5.json
  jsonld: https://mimirwiki.com/pt/wiki/step-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/step-5
  ko: https://mimirwiki.com/ko/wiki/step-5
  ja: https://mimirwiki.com/ja/wiki/step-5
  zh: https://mimirwiki.com/zh/wiki/step-5
  es: https://mimirwiki.com/es/wiki/step-5
  de: https://mimirwiki.com/de/wiki/step-5
  fr: https://mimirwiki.com/fr/wiki/step-5
  ru: https://mimirwiki.com/ru/wiki/step-5
  it: https://mimirwiki.com/it/wiki/step-5
  hi: https://mimirwiki.com/hi/wiki/step-5
  ar: https://mimirwiki.com/ar/wiki/step-5
---

# Step 5

> O Step 5 é o principal modelo de raciocínio multimodal da StepFun para programação, fluxos de trabalho com agentes e análise de contextos longos. Na API, o modelo `step-5` aceita texto, imagens e vídeos, tem contexto de 1 milhão de tokens e gera até 64 mil tokens. Por milhão de tokens, custa US$ 1,00 na entrada (US$ 0,10 com acerto no cache) e US$ 2,70 na saída. Na Artificial Analysis, atingiu 40 pontos no Índice de Inteligência e 112 tokens/s, ante 29 pontos e 78 tokens/s do Step 5 Preview.

O Step 5 é o principal modelo de linguagem multimodal da empresa chinesa de inteligência artificial StepFun. Foi desenvolvido para raciocínio e tarefas de agentes em engenharia de software, trabalho intelectual, design para a web, raciocínio científico e fluxos de trabalho que utilizam ferramentas. Disponível na API da StepFun com o identificador `step-5`, o modelo aceita texto, imagens e vídeos, tem uma janela de contexto de 1 milhão de tokens e gera até 64 mil tokens por resposta. Os preços oficiais são de US$ 1,00 por milhão de tokens de entrada sem acerto no cache, US$ 0,10 por milhão de tokens de entrada com acerto no cache e US$ 2,70 por milhão de tokens de saída. Após o lançamento do Step 5 Preview em setembro de 2026, a versão geral do Step 5 obteve pontuações mais altas e maior velocidade nas avaliações independentes da Artificial Analysis, segundo os resultados disponíveis em 3 de dezembro de 2026.

**Também conhecido como:** step-5, StepFun Step 5, Step 5 Preview

## Fatos principais

- **Desenvolvedora:** StepFun [2]
- **Contexto e saída:** 1 milhão de tokens de contexto / até 64 mil tokens de saída (em 2026-12-03) [2]
- **Preços da API (por milhão de tokens):** US$ 1,00 na entrada (US$ 0,10 com acerto no cache) / US$ 2,70 na saída (em 2026-12-03) [3]
- **Artificial Analysis:** 40 pontos (29 no Preview) (em 2026-12-03) [5]

## Dados básicos

- **Desenvolvedora:** StepFun [2]
- **Identificador do modelo:** step-5 [2]
- **Modalidades de entrada:** Texto, imagem e vídeo [2]
- **Modalidade de saída:** Texto [2]
- **Janela de contexto:** 1 milhão de tokens (em 2026-12-03) [2]
- **Limite de tokens de saída:** 64 mil tokens (em 2026-12-03) [2]
- **Preços de entrada e saída na API:** US$ 1,00 / US$ 2,70 por milhão de tokens (em 2026-12-03) [3]
- **Arquitetura do Preview:** 92 blocos, Gated SWA + Sparse GQA [7]

## Especificações técnicas do Step 5 e limites das entradas multimodais

O Step 5 (`step-5`) é o principal modelo da StepFun para tarefas de agentes, engenharia de software, design para a web, criação de cenas em 3D, protótipos interativos, raciocínio científico, segurança cibernética e pesquisa em IA.[1][2] Segundo a documentação da StepFun para desenvolvedores, o Step 5 tem uma janela de contexto de 1 milhão de tokens, gera até 64 mil tokens de saída e aceita texto, imagens e vídeos como entrada, com saída em texto.[2]

O Step 5 aceita até 60 imagens por solicitação, enviadas por URL ou em Base64, nos formatos JPG/JPEG, PNG, WebP ou GIF estático, com níveis de detalhe configuráveis `low` e `high`.[2] Para vídeos, a API aceita arquivos MP4, QuickTime ou Matroska por URL, em Base64 ou por referências `stepfile://` da API de arquivos. O envio por URL está limitado a um único arquivo MP4 com menos de 128 MB, e a duração recomendada é de até cinco minutos.[2] A StepFun também oferece orientações específicas sobre o uso do raciocínio no Step 5 no guia prático da plataforma.[4]

## Arquitetura descrita na documentação do Step 5 Preview

Em uma publicação técnica sobre o Step 5 Preview, a equipe da StepFun detalhou as escolhas de arquitetura feitas para lidar com sequências longas de ações de agentes com uso intensivo de ferramentas.[7] O Step 5 Preview usava uma arquitetura estreita e profunda com 92 blocos Transformer, que intercalava atenção com janela deslizante e mecanismo de controle (Gated Sliding Window Attention, Gated SWA) com camadas esparsas de atenção global que empregavam atenção esparsa com consultas agrupadas (Sparse Grouped-Query Attention, Sparse GQA). Essa arquitetura visava tornar mais eficientes o treinamento e a inferência com contextos longos.[7]

A StepFun também descreveu um sistema de construção de dados voltado a agentes desde a concepção e orientado por princípios definidos por especialistas. A equipe apresentou ainda melhorias no aprendizado por reforço para lidar com desafios de trajetórias longas, entre eles a discrepância entre treinamento e inferência, a eficiência da geração de trajetórias, o gerenciamento do contexto e a atribuição de crédito às ações.[7]

## Preços da API e funcionamento do cache de prompts

Segundo a tabela oficial de preços da StepFun em 3 de dezembro de 2026, tanto `step-5` quanto `step-5-preview` custavam US$ 1,00 por milhão de tokens de entrada sem acerto no cache, US$ 0,10 por milhão de tokens de entrada com acerto no cache (um desconto de 90%) e US$ 2,70 por milhão de tokens de saída.[3][5]

A StepFun informa que, para `step-5` e `step-5-preview`, a tarifa de entrada sem acerto no cache inclui a gravação de novos conteúdos no cache de prompts. A cobrança pelos tokens de saída abrange tanto o raciocínio do modelo quanto a resposta final. As imagens de entrada são cobradas em tokens, com 169 tokens por imagem por padrão ou uma quantidade que varia conforme as dimensões da imagem quando `detail` está ativado.[3]

## Comparação entre o Step 5 e o Step 5 Preview na Artificial Analysis

A plataforma independente de avaliação Artificial Analysis analisa em páginas separadas a versão geral do Step 5 e o Step 5 Preview, lançado em setembro de 2026 e descontinuado.[5][6] Em 3 de dezembro de 2026, o Step 5 registrava 40 pontos no Índice de Inteligência da Artificial Analysis (ante 29 do Step 5 Preview), velocidade de geração de 112 tokens por segundo (ante 78), tempo de 27,67 segundos até o primeiro token da resposta (ante 51,31), duração média de 7,9 minutos por tarefa (ante 24,1) e custo médio de avaliação de US$ 1,48 por tarefa (ante US$ 3,94). No conjunto de testes, o Step 5 gerou 79,8 milhões de tokens de saída, ante 129 milhões do Preview.[5][6]

A disponibilidade na API da StepFun e a distribuição dos pesos do modelo para download são independentes. A Artificial Analysis classifica o Step 5 Preview, de setembro de 2026, como um lançamento com pesos abertos. Em 3 de dezembro de 2026, ainda não havia confirmação do cronograma exato de disponibilização nem das condições de licenciamento dos pesos da versão geral do Step 5 para download. As avaliações externas de longo prazo também continuavam sem confirmação.[2][5][6]

## Perguntas frequentes

### Qual é a janela de contexto do Step 5, qual é o limite de saída e quais modalidades ele aceita?

O Step 5 (`step-5`) tem uma janela de contexto de 1 milhão de tokens, aceita texto, imagens (até 60 por solicitação) e vídeos como entrada e gera até 64 mil tokens de saída em texto. [2]

### Quanto custa usar o Step 5 pela API?

Em 3 de dezembro de 2026, a StepFun cobrava US$ 1,00 por milhão de tokens de entrada sem acerto no cache, US$ 0,10 por milhão de tokens de entrada com acerto no cache e US$ 2,70 por milhão de tokens de saída. Os tokens de raciocínio são cobrados como tokens de saída. [3]

### Como a versão geral do Step 5 se compara ao Step 5 Preview na Artificial Analysis?

Em 3 de dezembro de 2026, a Artificial Analysis registrava 40 pontos no Índice de Inteligência, 112 tokens/s e US$ 1,48 por tarefa para o Step 5. O Step 5 Preview, lançado em setembro de 2026 e descontinuado, registrava 29 pontos, 78 tokens/s e US$ 3,94 por tarefa. [5][6]

### O acesso pela API significa que os pesos do Step 5 para download já estão finalizados?

A disponibilidade na API e a distribuição pública dos pesos são independentes. Em 3 de dezembro de 2026, o Step 5 estava disponível na API da StepFun, e a documentação consultada ainda não confirmava o cronograma definitivo nem as condições para a disponibilização pública dos pesos da versão geral para download. [2][6]

## Frases citáveis

- O Step 5 (`step-5`) é o principal modelo de raciocínio multimodal da StepFun, com janela de contexto de 1 milhão de tokens, limite de 64 mil tokens de saída e suporte a texto, imagens e vídeos como entrada. [2]
- O Step 5 aceita até 60 imagens por solicitação e recebe vídeos em MP4, QuickTime ou Matroska por URL, em Base64 ou por referências da API de arquivos. [2]
- Em 3 de dezembro de 2026, a StepFun cobrava pelo `step-5` US$ 1,00 por milhão de tokens de entrada sem acerto no cache, US$ 0,10 por milhão de tokens de entrada com acerto no cache e US$ 2,70 por milhão de tokens de saída. [3]
- O relatório técnico da StepFun sobre o Step 5 Preview descreve uma arquitetura de 92 blocos Transformer que intercala Gated Sliding Window Attention com camadas esparsas de atenção global que usam Sparse GQA. [7]
- Na Artificial Analysis, em 3 de dezembro de 2026, o Step 5 registrava 40 pontos no Índice de Inteligência, velocidade de geração de 112 tokens/s e custo médio de US$ 1,48 por tarefa. [5]
- Em comparação com o Step 5 Preview, lançado em setembro de 2026 e descontinuado, que registrava 29 pontos no Índice de Inteligência, 78 tokens/s e 24,1 minutos por tarefa, o Step 5 reduziu o tempo médio por tarefa para 7,9 minutos e o volume de saída de 129 milhões para 79,8 milhões de tokens. [5][6]

## Linha do tempo

- 2026-09: A StepFun lança o Step 5 Preview com uma arquitetura de 92 blocos que combina Gated Sliding Window Attention e Sparse GQA. [6][7]
- 2026-12: A StepFun disponibiliza em sua plataforma a versão geral do Step 5 (`step-5`), com janela de contexto multimodal de 1 milhão de tokens e resultados atualizados nas avaliações da Artificial Analysis. [1][2][5]

## Fontes

1. Step 5 - StepFun. StepFun. https://www.stepfun.com/step-5/ (verificado 2026-12-03; tier 3: official site)
2. Step 5 - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/models/step-5 (verificado 2026-12-03; tier 3: official site)
3. Pricing and Rate Limits - StepFun Documentation. StepFun. https://platform.stepfun.ai/docs/en/guides/pricing/details (verificado 2026-12-03; tier 3: official site)
4. Step 5 Reasoning - StepFun Open Platform Cookbook. StepFun. https://platform.stepfun.ai/cookbook/step-5-reasoning (verificado 2026-12-03; tier 3: official site)
5. Step 5 - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5 (verificado 2026-12-03; tier 2: academic or news)
6. Step 5 Preview - Intelligence, Performance & Price Analysis. Artificial Analysis. https://artificialanalysis.ai/models/step-5-preview (verificado 2026-12-03; tier 2: academic or news)
7. Step 5 Preview: Architecture and Training for Agentic Work. StepFun Team. https://platform.stepfun.ai/blog/inside-step-5-preview (verificado 2026-12-03; tier 3: official site)

## Citar esta página

Mimirwiki. "Step 5." Versão 327ae04d, 2026-12-03. https://mimirwiki.com/pt/wiki/step-5
