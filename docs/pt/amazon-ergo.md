---
title: "Amazon Ergo"
subtitle: "Modelo de linguagem de mistura de especialistas com pesos abertos da Amazon Frontier Model Research para programação e agentes corporativos"
canonical_url: https://mimirwiki.com/pt/wiki/amazon-ergo
language: pt
page_class: entity
revision_sha256: b459806642e490b2b601058a269780864bebf9d024c0574b14942f069c92d06b
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/amazon-ergo.md
  txt: https://mimirwiki.com/pt/wiki/amazon-ergo.txt
  json: https://mimirwiki.com/pt/wiki/amazon-ergo.json
  jsonld: https://mimirwiki.com/pt/wiki/amazon-ergo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-ergo
  ko: https://mimirwiki.com/ko/wiki/amazon-ergo
  ja: https://mimirwiki.com/ja/wiki/amazon-ergo
  zh: https://mimirwiki.com/zh/wiki/amazon-ergo
  es: https://mimirwiki.com/es/wiki/amazon-ergo
  de: https://mimirwiki.com/de/wiki/amazon-ergo
  fr: https://mimirwiki.com/fr/wiki/amazon-ergo
  ru: https://mimirwiki.com/ru/wiki/amazon-ergo
  it: https://mimirwiki.com/it/wiki/amazon-ergo
  hi: https://mimirwiki.com/hi/wiki/amazon-ergo
  ar: https://mimirwiki.com/ar/wiki/amazon-ergo
---

# Amazon Ergo

> Anunciado em 1º de dezembro de 2026, o Amazon Ergo é o primeiro modelo de pesos abertos desenvolvido internamente pela Amazon, construído com 1,1 trilhão de parâmetros totais e 55 bilhões de parâmetros ativos por token. Ele oferece janela de contexto de 1 milhão de tokens e até 131.072 tokens de saída. Os pesos estão disponíveis para download no Hugging Face sob a licença Amazon Ergo Open-Weights License, e a AWS oferece hospedagem gerenciada no Amazon Bedrock por US$ 1,00 por milhão de tokens de entrada e US$ 3,00 por milhão de tokens de saída (nível Global CRIS Standard). SGLang e Miles lançaram suporte de execução e pós-treinamento desde o primeiro dia.

Amazon Ergo (Amazon Ergo-1.0) é um modelo de linguagem de mistura de especialistas (MoE) com pesos abertos desenvolvido pela Amazon Frontier Model Research (FMR) para engenharia de software e fluxos de trabalho de agentes corporativos em múltiplas etapas.

**Também conhecido como:** Amazon Ergo-1.0, Ergo-1.0, Amazon-FMR/Ergo

## Fatos principais

- **Desenvolvedora:** Amazon Frontier Model Research (FMR) [1]
- **Data de lançamento:** 1º de dezembro de 2026 [1]
- **Arquitetura:** Transformer MoE (1,1T totais, 55B ativos por token) [2]
- **Contexto e saída:** 1M tokens de contexto; máximo de 128K (131.072) saída [3]
- **Preços no Bedrock:** US$ 1,00 entrada / US$ 3,00 saída por 1M tokens (Global CRIS) [3]

## Dados básicos

- **Nome do modelo:** Amazon Ergo (Amazon Ergo-1.0) [3]
- **Desenvolvedora:** Amazon Frontier Model Research (FMR) [1]
- **Data de lançamento:** 1º de dezembro de 2026 [1]
- **Tipo de modelo:** Transformer MoE texto-para-texto com pesos abertos [3]
- **Parâmetros totais:** 1,1 trilhão [2]
- **Parâmetros ativos:** 55 bilhões por token (256 roteados top-8 + 1 compartilhado) [2]
- **Janela de contexto:** 1.000.000 tokens [3]
- **Máx. tokens de saída:** 131.072 tokens (128K) [3]
- **Licença:** Amazon Ergo Open-Weights License (vigente em 1º dez 2026) [4]
- **Corte de conhecimento:** Maio de 2026 (cartão AWS) / Junho de 2026 (cartão Hugging Face) [3]

## Visão geral do Amazon Ergo e lançamento em dezembro de 2026

O Amazon Ergo (listado oficialmente no Amazon Bedrock como Amazon Ergo-1.0) foi anunciado em 1º de dezembro de 2026 pela Amazon Frontier Model Research (FMR) durante o AWS re:Invent. O TechCrunch informou que o Ergo é o primeiro modelo de IA de pesos abertos desenvolvido internamente pela Amazon, projetado para engenharia de software de longo horizonte e fluxos de trabalho de agentes corporativos.[1][7]

Ao contrário de lançamentos exclusivamente proprietários, a Amazon publicou os pesos do modelo no Hugging Face sob o repositório Amazon-FMR/Ergo nas precisões MXFP4, MXFP8 e BF16, ao mesmo tempo em que lançou a inferência gerenciada no Amazon Bedrock. No mesmo dia, as equipes do SGLang e do Miles, em colaboração com a Amazon FMR e a NVIDIA, anunciaram suporte desde o primeiro dia em hardware NVIDIA Vera Rubin, GB300, B300 e B200, bem como suporte desde o primeiro dia para pós-treinamento por aprendizado por reforço.[2][3][6]

## Arquitetura e especificações técnicas do Amazon Ergo

O Amazon Ergo utiliza uma arquitetura transformer esparsa de mistura de especialistas (MoE) contendo 1,1 trilhão de parâmetros totais, dos quais 55 bilhões são ativados para cada token. De acordo com o cartão do modelo no Hugging Face e o blog técnico do SGLang, cada camada compreende 256 especialistas roteados (com 8 ativos por token) mais 1 especialista compartilhado, combinados com atenção híbrida de janela deslizante e atenção global.[2][6]

O Amazon Ergo é um modelo de entrada e saída de texto que suporta janela de contexto de entrada de 1 milhão de tokens e até 128K (131.072) tokens de saída. A documentação da AWS lista como principais casos de uso a engenharia de software (implementação de funcionalidades, refatoração, migração e automação DevOps) e fluxos profissionais como processamento de faturas e triagem de suporte, com compatibilidade para ambientes de programação incluindo Claude Code (via proxy LiteLLM), Codex, Kiro e OpenCode.[3][5]

A documentação entre os canais da própria Amazon apresenta uma pequena discrepância quanto à data de corte de conhecimento do modelo: o cartão do modelo no AWS Bedrock informa maio de 2026, enquanto o cartão Amazon-FMR/Ergo no Hugging Face lista junho de 2026. Nenhuma das fontes esclarece a diferença até 2 de dezembro de 2026.[2][3]

## Benchmarks divulgados, velocidade e preços do Amazon Ergo

Em seu anúncio de lançamento, a Amazon FMR informou que o Amazon Ergo ficou em primeiro lugar entre os modelos de pesos abertos dos Estados Unidos em sete benchmarks de programação avaliados, e em primeiro ou segundo lugar entre todos os modelos de pesos abertos comparados. No DeepSWE (pass@1), a Amazon registrou 74,2 para o Ergo (atrás apenas do Kimi K3.1 Pro, com 77,9), e na tabela independente AutomationBench-AA a Amazon reportou pontuação de 70,0.[1]

No Amazon Bedrock, a AWS afirma que o Amazon Ergo-1.0 opera a mais de 400 tokens de saída por segundo na infraestrutura AWS Trainium3, e o vice-presidente de chips da AWS, Ron Diamant, declarou ao TechCrunch que um modo turbo ultrapassa 2.000 tokens de saída por segundo (2.200 tokens de saída por segundo). Separadamente, o SGLang reportou até 76.115 tokens por segundo por GPU na NVIDIA Vera Rubin e 43.874 tokens por segundo por GPU na GB300 usando pesos MXFP4 em rastros de agentes de programação SemiAnalysis AgentX.[3][6][7]

Os preços sob demanda no Bedrock são de US$ 1,00 por milhão de tokens de entrada e US$ 3,00 por milhão de tokens de saída no nível Global CRIS Standard (US$ 1,10 na entrada e US$ 3,30 na saída no US CRIS), com os níveis Standard, Flex e Batch oferecidos pela mesma tarifa. Esses valores refletem tarifas gerenciadas do Bedrock e condições de teste de benchmarks, e não um custo total de propriedade verificado para implantações auto-hospedadas ou superioridade corporativa independente generalizada.[3]

## Licenciamento, privacidade e IA responsável no Amazon Ergo

O Amazon Ergo é distribuído sob a licença Amazon Ergo Open-Weights License, em vigor desde 1º de dezembro de 2026. A licença concede permissão gratuita para usar, executar, implantar, modificar, ajustar, distribuir, sublicenciar e vender cópias do modelo, mediante manutenção do aviso de licença e cumprimento da Política de Uso Aceitável anexa no Anexo A.[4]

A licença inclui um limite comercial para provedores de inferência hospedada: se um licenciado ou suas afiliadas operarem um negócio de Modelo como Serviço (fornecendo acesso via API de terceiros ou endpoint hospedado) com receita bruta agregada superior a US$ 20 milhões em qualquer período consecutivo de 12 meses, é necessário um acordo separado por escrito com a Amazon. Uso interno, pesquisa e utilização do Ergo para alimentar recursos nos próprios produtos do licenciado são excluídos dessa cláusula.[4]

De acordo com o cartão do modelo do AWS Bedrock e o AWS Responsible AI Service Card para o Amazon Ergo 1.0, as implantações gerenciadas no Bedrock operam com Retenção Zero de Dados (ZDR) e Acesso Zero de Operadores (ZOA), o que significa que prompts e respostas dos clientes não são armazenados nem usados para treinamento. A AWS observa que nem todas as proteções do cartão de serviço se aplicam quando organizações auto-hospedam pesos baixados do Hugging Face ou implantam variantes personalizadas via SageMaker AI, transferindo a responsabilidade operacional para a organização implantadora.[3][5]

## Perguntas frequentes

### O Amazon Ergo é totalmente de código aberto?

O Amazon Ergo é um modelo de pesos abertos lançado sob a licença Amazon Ergo Open-Weights License, em vez de uma licença de código aberto aprovada pela OSI. Ele permite uso, modificação, distribuição e implantação comercial gratuitos, mas exige conformidade com uma Política de Uso Aceitável e um acordo separado por escrito para provedores de Modelo como Serviço que ultrapassem US$ 20 milhões em receita bruta anual. [4]

### Qual é o tamanho do Amazon Ergo e qual comprimento de contexto ele suporta?

O Amazon Ergo é um transformer de mistura de especialistas com 1,1 trilhão de parâmetros totais e 55 bilhões de parâmetros ativos por token (8 de 256 especialistas roteados mais 1 especialista compartilhado por camada). Ele suporta janela de contexto de 1 milhão de tokens e até 131.072 tokens de saída. [2][3]

### Quanto custa o Amazon Ergo no Amazon Bedrock?

No Amazon Bedrock, o Amazon Ergo-1.0 custa US$ 1,00 por milhão de tokens de entrada e US$ 3,00 por milhão de tokens de saída no nível Global CRIS Standard, ou US$ 1,10 na entrada e US$ 3,30 na saída no nível US CRIS Standard. Os custos de auto-hospedagem dependem do hardware e da pilha de serviço do próprio usuário. [3]

### Por que os documentos da Amazon listam duas datas diferentes de corte de conhecimento para o Amazon Ergo?

O cartão do modelo do AWS Bedrock indica maio de 2026 como corte de conhecimento, enquanto o cartão Amazon-FMR/Ergo no Hugging Face indica junho de 2026. Até 2 de dezembro de 2026, a Amazon não reconciliou publicamente a diferença de um mês. [2][3]

## Frases citáveis

- A Amazon Frontier Model Research anunciou o Amazon Ergo em 1º de dezembro de 2026, publicando pesos abertos no Hugging Face e hospedagem gerenciada no Amazon Bedrock. [1][2][3]
- O Amazon Ergo usa uma arquitetura MoE de 1,1 trilhão de parâmetros totais e 55 bilhões ativos, com contexto de 1 milhão de tokens e máximo de 131.072 tokens de saída. [2][3][6]
- O Amazon Bedrock lista o Amazon Ergo-1.0 a US$ 1,00 por milhão de tokens de entrada e US$ 3,00 por milhão de tokens de saída (Global CRIS), com Retenção Zero de Dados e Acesso Zero de Operadores. [3][5]
- A licença Amazon Ergo Open-Weights License permite uso comercial e distribuição, mas exige um acordo separado por escrito para provedores de Modelo como Serviço que excedam US$ 20 milhões em receita bruta em 12 meses. [4]
- SGLang e Miles lançaram suporte desde o primeiro dia de serviço e pós-treinamento por RL para o Amazon Ergo em GPUs NVIDIA Vera Rubin e Blackwell em 1º de dezembro de 2026. [6]
- A documentação do AWS Bedrock indica corte de conhecimento de maio de 2026 para o Amazon Ergo-1.0, enquanto o cartão do modelo no Hugging Face indica junho de 2026. [3][2]

## Linha do tempo

- 2026-12-01: A Amazon Frontier Model Research anuncia o Amazon Ergo (Ergo-1.0), publica pesos abertos no Hugging Face, lança inferência gerenciada no Amazon Bedrock e coloca em vigor a licença Amazon Ergo Open-Weights License. [1][2][3][4]
- 2026-12-01: As equipes do SGLang e do Miles anunciam suporte desde o primeiro dia para serviço e pós-treinamento por aprendizado por reforço para o Amazon Ergo em GPUs NVIDIA Vera Rubin, GB300, B300 e B200. [6]

## Fontes

1. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). publicado 2026-12-01. https://www.aboutamazon.com/amazon-ergo (verificado 2026-12-02; tier 3: official site)
2. Amazon-FMR/Ergo Model Card. Hugging Face. publicado 2026-12-01. https://huggingface.co/Amazon-FMR/Ergo (verificado 2026-12-02; tier 3: official site)
3. Amazon Ergo-1.0 - Amazon Bedrock User Guide. Amazon Web Services. publicado 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html (verificado 2026-12-02; tier 3: official site)
4. Amazon Ergo Open-Weights License. Amazon Web Services. publicado 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html (verificado 2026-12-02; tier 3: official site)
5. AWS AI Service Card: Amazon Ergo 1.0. Amazon Web Services. publicado 2026-12-01. https://docs.aws.amazon.com/ai/responsible-ai/amazon-ergo/overview.html (verificado 2026-12-02; tier 3: official site)
6. SGLang and Miles Add Day-0 Support for Amazon Ergo. LMSYS Org. publicado 2026-12-01. https://www.lmsys.org/blog/2026-12-01-amazon-ergo (verificado 2026-12-02; tier 2: academic or news)
7. Amazon releases its first open-weight model, Ergo, to protect enterprise 'exhaust'. TechCrunch. publicado 2026-12-01. https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/ (verificado 2026-12-02; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Amazon Ergo." Versão b4598066, 2026-12-02. https://mimirwiki.com/pt/wiki/amazon-ergo
