---
title: "GLM-5.4"
subtitle: "Modelo de linguagem multimodal para programação e raciocínio, desenvolvido pela Z.ai com a arquitetura Loop Transformer"
canonical_url: https://mimirwiki.com/pt/wiki/glm-5-4
language: pt
page_class: entity
revision_sha256: 46ddd5c8938273c36ba760e37903a5c1ac184ab0308f6ce242d4b184c9d6eba9
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/glm-5-4.md
  txt: https://mimirwiki.com/pt/wiki/glm-5-4.txt
  json: https://mimirwiki.com/pt/wiki/glm-5-4.json
  jsonld: https://mimirwiki.com/pt/wiki/glm-5-4.jsonld
translations:
  en: https://mimirwiki.com/wiki/glm-5-4
  ko: https://mimirwiki.com/ko/wiki/glm-5-4
  ja: https://mimirwiki.com/ja/wiki/glm-5-4
  zh: https://mimirwiki.com/zh/wiki/glm-5-4
  es: https://mimirwiki.com/es/wiki/glm-5-4
  de: https://mimirwiki.com/de/wiki/glm-5-4
  fr: https://mimirwiki.com/fr/wiki/glm-5-4
  ru: https://mimirwiki.com/ru/wiki/glm-5-4
  it: https://mimirwiki.com/it/wiki/glm-5-4
  hi: https://mimirwiki.com/hi/wiki/glm-5-4
  ar: https://mimirwiki.com/ar/wiki/glm-5-4
---

# GLM-5.4

> O GLM-5.4 é o principal modelo de linguagem multimodal da Z.ai para desenvolvimento de software, raciocínio e tarefas com agentes. Sua arquitetura Loop Transformer executa 28 camadas compartilhadas do GLM-5 em duas iterações. O modelo oferece uma janela de contexto de 1 milhão de tokens, gera até 128 mil tokens de saída e aceita entradas visuais de forma nativa. Em 3 de dezembro de 2026, estava disponível pela API da Z.ai, pelo ZCode, pelo AutoClaw, pelo Vercel AI Gateway e pelo Mistral Cloud.

O GLM-5.4 é o principal modelo de linguagem multimodal da Z.ai para programação, raciocínio e fluxos de trabalho com agentes. É o primeiro modelo da família GLM construído com a arquitetura Loop Transformer. Segundo a documentação para desenvolvedores da Z.ai, o GLM-5.4 reutiliza 28 camadas do modelo base GLM-5 em duas iterações por passagem para a frente, oferece uma janela de contexto de 1 milhão de tokens e gera até 128 mil tokens de saída. O modelo aceita texto, imagens, vídeos e arquivos como entrada. No início de dezembro de 2026, o GLM-5.4 foi disponibilizado na API da Z.ai, no ZCode e no AutoClaw, além de plataformas de terceiros como Vercel AI Gateway e Mistral Cloud.

**Também conhecido como:** GLM 5.4, zai/glm-5.4, Z.ai GLM-5.4

## Fatos principais

- **Desenvolvedor:** Z.ai [1]
- **Arquitetura:** Loop Transformer (28 camadas reutilizadas em 2 iterações) [1]
- **Janela de contexto:** 1 milhão de tokens (até 128 mil na saída) (em 2026-12-03) [1]
- **Preço no Vercel AI Gateway:** A partir de US$ 1,40 por milhão de tokens de entrada e US$ 4,40 por milhão de tokens de saída (em 2026-12-03) [4]

## Dados básicos

- **Desenvolvedor:** Z.ai [1]
- **Código do modelo:** glm-5.4 [1]
- **Arquitetura:** Loop Transformer [1]
- **Modalidades de entrada:** Texto, imagem, vídeo e arquivo [1]
- **Modalidade de saída:** Texto [1]
- **Tamanho do contexto:** 1 milhão de tokens (em 2026-12-03) [1]
- **Limite de tokens de saída:** 128 mil tokens (em 2026-12-03) [1]
- **Disponibilidade em plataformas parceiras:** Vercel AI Gateway, Mistral Cloud (em 2026-12-03) [2]

## Arquitetura Loop Transformer e especificações do GLM-5.4

O GLM-5.4 é o primeiro modelo da Z.ai construído com a arquitetura Loop Transformer. Essa arquitetura reutiliza 28 camadas do modelo base GLM-5 em duas iterações durante uma passagem para a frente, o que aumenta a profundidade do raciocínio sem acrescentar parâmetros.[1][3] Segundo a documentação da Z.ai, a combinação da reutilização de camadas em ciclo com um cache otimizado de chaves e valores (KV) e atenção esparsa mantém os custos de implantação sob controle com uma janela de contexto de 1 milhão de tokens e uma saída máxima de 128 mil tokens.[1]

Na API da Z.ai, em que é identificado pelo código `glm-5.4`, o modelo oferece modo de raciocínio, transmissão de mensagens em tempo real, chamadas de funções, cache de contexto e saída estruturada, como JSON.[1] A Z.ai afirma que parte do raciocínio antes expresso em tokens de saída passa a ocorrer de forma implícita nas iterações do modelo. A empresa informa uma taxa de geração em tempo real de até 200 tokens por segundo fora dos horários de pico e de 70 a 80 tokens por segundo sob carga de pico.[1][3]

## Entrada multimodal e programação generalizada no GLM-5.4

No AutoClaw, o antecessor GLM-5.3 aceitava apenas texto. O GLM-5.4 introduz suporte nativo a entradas visuais e aceita texto, vídeo e arquivos. Com isso, um único modelo pode interpretar capturas de tela, gráficos ou protótipos visuais e, em seguida, analisá-los ou gerar código sem trocar de modelo.[1][6] Pela API Chat Completion, os desenvolvedores enviam imagens em blocos de conteúdo `image_url`, usando URLs ou URLs de dados codificadas em Base64.[1]

A Z.ai apresenta o GLM-5.4 como o início da programação generalizada, em que a geração de código se estende para além da engenharia de software convencional e abrange a geração e edição de vídeos, o desenvolvimento de jogos, a criação de cenas 3D e o projeto mecânico ao estilo CAD.[1][3] A Z.ai recomenda as seguintes configurações da API: `temperature: 1`, `top_p: 0.95`, `reasoning_effort: max`, `thinking.type: enabled` e `thinking.clear_thinking: false`.[1]

## Disponibilização no GLM Coding Plan da Z.ai, no ZCode e no AutoClaw

A Z.ai disponibilizou o GLM-5.4 por meio de sua API de modelos e das assinaturas Personal e Team do GLM Coding Plan. Para os usuários de planos com cota semanal, a cota do GLM-5.4 passou a ser de 1,5 vez a do GLM-5.3.[1] Em 1º de dezembro de 2026, a Z.ai lançou o ZCode v4.1.2, com suporte ao uso do GLM-5.4 como agente principal e à seleção automática do GLM-5.3-Flash para os subagentes integrados configurados como Default.[5]

Em 3 de dezembro de 2026, a equipe do AutoClaw anunciou a disponibilização do GLM-5.4 na plataforma e destacou a capacidade do modelo de processar diretamente capturas de tela de páginas da web ou relatórios, carregar os documentos de um projeto inteiro em sua janela de contexto de 1 milhão de tokens sem resumi-los em lotes e verificar iterativamente as próprias respostas.[6]

## Disponibilidade em plataformas de terceiros e informações pendentes de confirmação

Provedores independentes de serviços em nuvem e de gateways anunciaram acesso ao GLM-5.4 no início de dezembro de 2026.[2][3] Em 1º de dezembro de 2026, a Vercel adicionou o GLM-5.4 ao Vercel AI Gateway com suporte a roteamento sem retenção de dados (Zero Data Retention, ZDR). Em 3 de dezembro de 2026, a página do modelo no Vercel AI Gateway indicava preços a partir de US$ 1,40 por milhão de tokens de entrada e US$ 4,40 por milhão de tokens de saída.[3][4]

Em 2 de dezembro de 2026, a Mistral anunciou que o GLM-5.4 estava disponível desde o primeiro dia no Mistral Cloud, em infraestrutura europeia, para clientes que desenvolvem agentes de programação e executam cargas de trabalho de IA soberana. A empresa observou que o Mistral Cloud oferece, por uma única API, modelos da Mistral e uma seleção de modelos de terceiros com pesos abertos.[2] Até 3 de dezembro de 2026, as fontes primárias consultadas não confirmavam datas oficiais de disponibilização pública ou termos de licença para os pesos do GLM-5.4 para download, nem a reprodução independente, por terceiros, dos resultados de testes de desempenho.[1][2]

## Perguntas frequentes

### O que é a arquitetura Loop Transformer usada no GLM-5.4?

Segundo a documentação da Z.ai, a arquitetura Loop Transformer do GLM-5.4 reutiliza 28 camadas do modelo base GLM-5 em duas iterações por passagem para a frente, aumentando a profundidade do raciocínio sem ampliar o número de parâmetros. [1][3]

### Qual é a janela de contexto do GLM-5.4 e quais modalidades ele aceita?

O GLM-5.4 oferece uma janela de contexto de 1 milhão de tokens e gera até 128 mil tokens de saída. Aceita texto, imagens, vídeos e arquivos como entrada e produz texto como saída. [1]

### Onde os desenvolvedores podiam acessar o GLM-5.4 em 3 de dezembro de 2026?

Os desenvolvedores podiam acessar o GLM-5.4 pela API de modelos da Z.ai, pelo GLM Coding Plan, pelo ZCode e pelo AutoClaw, além de plataformas de terceiros como o Vercel AI Gateway (a partir de US$ 1,40 por milhão de tokens de entrada e US$ 4,40 por milhão de tokens de saída) e o Mistral Cloud. [1][2][4][5][6]

### Os pesos do GLM-5.4 estavam disponíveis ao público para download em 3 de dezembro de 2026?

O Mistral Cloud informa que seu catálogo inclui modelos da Mistral e uma seleção de modelos de terceiros com pesos abertos. Em 3 de dezembro de 2026, a documentação consultada da Z.ai não especificava datas oficiais de lançamento nem condições de distribuição dos arquivos de pesos do GLM-5.4 para download. [1][2]

## Frases citáveis

- O GLM-5.4 é o primeiro modelo de ponta da Z.ai construído com a arquitetura Loop Transformer, que reutiliza 28 camadas do modelo base GLM-5 em duas iterações. [1]
- O GLM-5.4 oferece uma janela de contexto de 1 milhão de tokens, gera até 128 mil tokens de saída e aceita texto, imagens, vídeos e arquivos como entrada. [1]
- A Vercel adicionou o GLM-5.4 ao Vercel AI Gateway em 1º de dezembro de 2026 com suporte a retenção zero de dados. Em 3 de dezembro de 2026, os preços anunciados partiam de US$ 1,40 por milhão de tokens de entrada e US$ 4,40 por milhão de tokens de saída. [3][4]
- Em 2 de dezembro de 2026, a Mistral anunciou a disponibilidade do GLM-5.4 desde o primeiro dia no Mistral Cloud, em infraestrutura europeia. [2]
- O ZCode v4.1.2, lançado em 1º de dezembro de 2026, permite combinar o GLM-5.4 como agente principal com o GLM-5.3-Flash para os subagentes integrados configurados como Default. [5]
- Em 3 de dezembro de 2026, a equipe do AutoClaw anunciou a disponibilização do GLM-5.4 na plataforma como seu primeiro modelo de ponta com suporte nativo a entradas visuais. [6]

## Linha do tempo

- 2026-12-01: A Vercel anuncia a disponibilidade do GLM-5.4 no Vercel AI Gateway com retenção zero de dados. A Z.ai lança o ZCode v4.1.2 com integração ao GLM-5.4. [3][5]
- 2026-12-02: A Mistral anuncia a disponibilidade do GLM-5.4 desde o primeiro dia no Mistral Cloud, em infraestrutura europeia. [2]
- 2026-12-03: A equipe do AutoClaw anuncia o lançamento do GLM-5.4 na plataforma, com suporte nativo a entradas visuais e uma janela de contexto de 1 milhão de tokens. [6]

## Fontes

1. GLM-5.4 - Overview - Z.AI DEVELOPER DOCUMENT. Z.ai. https://docs.z.ai/guides/llm/glm-5.4 (verificado 2026-12-03; tier 3: official site)
2. GLM-5.4 is now available on Mistral Cloud, on day zero.. Mistral AI. publicado 2026-12-02. https://mistral.ai/news/glm-5-4/ (verificado 2026-12-03; tier 3: official site)
3. GLM 5.4 now available on AI Gateway. Vercel. publicado 2026-12-01. https://vercel.com/changelog/glm-5-4-now-available-on-ai-gateway (verificado 2026-12-03; tier 3: official site)
4. GLM 5.4 API, Pricing & Playground | Vercel AI Gateway. Vercel. https://vercel.com/ai-gateway/models/zai/glm-5.4 (verificado 2026-12-03; tier 3: official site)
5. ZCode Releases & Updates | GLM-5.4 Coding Agent. Z.ai. publicado 2026-12-01. https://zcode.z.ai/en/changelog (verificado 2026-12-03; tier 3: official site)
6. GLM-5.4 Is Live in AutoClaw: Z.ai's Flagship That Sees, Reads More and Thinks Deeper. AutoClaw Team (Z.ai). publicado 2026-12-03. https://autoclaw.z.ai/en/blog/model/GLM-5.4/ (verificado 2026-12-03; tier 3: official site)

## Citar esta página

Mimirwiki. "GLM-5.4." Versão 46ddd5c8, 2026-12-03. https://mimirwiki.com/pt/wiki/glm-5-4
