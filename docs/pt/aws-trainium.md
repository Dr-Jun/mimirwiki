---
title: "AWS Trainium"
subtitle: "Família de aceleradores personalizados para data centers projetada pela Amazon Web Services para treinamento e inferência de IA"
canonical_url: https://mimirwiki.com/pt/wiki/aws-trainium
language: pt
page_class: entity
revision_sha256: d9dfb49203c11724335324120b76df8373ac8b1197ea47f00326471059986834
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/aws-trainium.md
  txt: https://mimirwiki.com/pt/wiki/aws-trainium.txt
  json: https://mimirwiki.com/pt/wiki/aws-trainium.json
  jsonld: https://mimirwiki.com/pt/wiki/aws-trainium.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-trainium
  ko: https://mimirwiki.com/ko/wiki/aws-trainium
  ja: https://mimirwiki.com/ja/wiki/aws-trainium
  zh: https://mimirwiki.com/zh/wiki/aws-trainium
  es: https://mimirwiki.com/es/wiki/aws-trainium
  de: https://mimirwiki.com/de/wiki/aws-trainium
  fr: https://mimirwiki.com/fr/wiki/aws-trainium
  ru: https://mimirwiki.com/ru/wiki/aws-trainium
  it: https://mimirwiki.com/it/wiki/aws-trainium
  hi: https://mimirwiki.com/hi/wiki/aws-trainium
  ar: https://mimirwiki.com/ar/wiki/aws-trainium
---

# AWS Trainium

> Abrangendo as gerações Trn1, Trn2 e Trainium3 de 3 nm (com escalabilidade de até 144 chips por Trn3 UltraServer), o AWS Trainium é programado por meio do AWS Neuron SDK, com suporte a PyTorch, JAX, HuggingFace e vLLM. Em 1º de dezembro de 2026, no AWS re:Invent, a Amazon apresentou o Trainium3SR em prévia limitada, combinando o Trainium3 para o pré-preenchimento (prefill) de prompts com um chip especializado baseado em SRAM para a decodificação de tokens, relatando até 2.200 tokens de saída por segundo no Amazon Ergo. A Amazon também informou que o Trainium4 mira 10 vezes a capacidade de computação do Trainium3 antes do lançamento previsto para 2027.

AWS Trainium é uma família de aceleradores personalizados de inteligência artificial para data centers projetada pela Amazon Web Services (AWS) para cargas de trabalho de treinamento e inferência de aprendizado profundo no Amazon EC2 e Amazon Bedrock.

**Também conhecido como:** Trainium, Trainium3, Trainium3SR, Trainium4

## Fatos principais

- **Projetista:** Amazon Web Services (AWS) [1]
- **Escala do Trn3 UltraServer:** Até 144 chips Trainium3 de 3 nm (362 PFLOPs FP8) [4]
- **Anúncio do Trainium3SR:** 1º de dezembro de 2026 (chip SRAM complementar de decodificação) [1]
- **Meta do Trainium4:** 10x a computação do Trainium3; lançamento previsto para 2027 (em 2026-12-02) [1]
- **Pilha de software:** AWS Neuron SDK (PyTorch, JAX, vLLM, NKI) [5]

## Dados básicos

- **Família de produtos:** AWS Trainium [1]
- **Desenvolvedor:** Amazon Web Services (AWS) [1]
- **Categoria:** Aceleradores de treinamento e inferência de IA para data centers [4]
- **Gerações:** Trn1, Trn2, Trainium3 (3 nm), Trainium3SR, Trainium4 [1]
- **Trn3 UltraServer:** Até 144 chips; NeuronSwitch-v1; 2 TB/s por chip [4]
- **Papel do Trainium3SR:** Prefill no Trainium3 + decodificação em chip baseado em SRAM [1]
- **Previsão do Trainium4:** 10x a computação do Trainium3 (meta do fornecedor, 2027) [1]
- **SDK:** AWS Neuron SDK [5]

## Visão geral do AWS Trainium e portfólio de silício personalizado da AWS

O AWS Trainium é a família de aceleradores de IA desenvolvida sob medida pela Amazon Web Services para treinar e servir modelos de aprendizado de máquina e IA generativa em larga escala.[1][4] Juntamente com os processadores Graviton para computação de propósito geral e os chips Nitro para segurança e redes, o Trainium integra o portfólio de silício personalizado da Amazon, que segundo a empresa superou uma taxa anualizada de receita de 25 bilhões de dólares no segundo trimestre de 2026.[1]

Ao longo das gerações, a AWS implantou instâncias Trn1 (com até 16 chips Trainium e rede de 100 Gbps), Trn2 UltraServers e Trn3 UltraServers baseados no primeiro chip de IA de 3 nm da AWS, o Trainium3.[4][6]

## AWS Trainium3 UltraServers e AWS Neuron SDK

De acordo com a documentação do AWS EC2, os Amazon EC2 Trn3 UltraServers escalam até 144 chips Trainium3, entregando até 362 PFLOPs em FP8, conectados via NeuronSwitch-v1 e NeuronLink-v4 a 2 TB/s de largura de banda por chip, com escalabilidade nos EC2 UltraClusters 3.0.[4] A AWS afirma que os Trn3 UltraServers oferecem desempenho até 4,4 vezes superior, largura de banda de memória 3,9 vezes maior e desempenho por watt 4 vezes melhor em comparação aos Trn2 UltraServers.[4]

As cargas de trabalho no Trainium são executadas por meio do AWS Neuron SDK, que fornece um compilador baseado em código aberto, runtime, ferramentas de perfilagem (Neuron Explorer) e a Neuron Kernel Interface (NKI), com suporte nativo a PyTorch, JAX, HuggingFace Optimum Neuron e vLLM sem necessidade de reescrever o código.[4][5]

## Arquitetura de inferência do AWS Trainium3SR e roteiro do Trainium4

Em 1º de dezembro de 2026, no AWS re:Invent, a Amazon revelou o Trainium3SR em prévia limitada para solucionar o gargalo de largura de banda de memória na geração de tokens.[1][2][3] Na pilha de inferência desagregada do Trainium3SR, o Trainium3 executa o pré-preenchimento de prompts intensivo em computação, enquanto um chip complementar especializado baseado em SRAM integrada executa a fase de decodificação, interligados por uma única rede de expansão de alta velocidade e SDK.[1] A Amazon informou que seu modelo de pesos abertos Amazon Ergo gera mais de 400 tokens de saída por segundo apenas no Trainium3 e até 2.200 tokens de saída por segundo quando combinado ao Trainium3SR.[1][7]

No mesmo anúncio de 1º de dezembro, a Amazon declarou que seu acelerador de próxima geração Trainium4 visa 10 vezes a capacidade computacional do Trainium3 para treinamento e inferência antes de um lançamento planejado para 2027 (previsto para o segundo semestre de 2027).[1]

## Detalhes não confirmados de desempenho e disponibilidade do AWS Trainium

Todas as comparações de desempenho do Trainium3, do Trainium3SR (incluindo o número de 2.200 tokens por segundo do Amazon Ergo) e a meta de computação de 10x do Trainium4 são especificações ou metas divulgadas pelo fornecedor até 2 de dezembro de 2026.[1][4]

Benchmarks independentes de terceiros para o Trainium3SR, datas de disponibilidade geral (GA), volumes de fornecimento e preços públicos sob demanda para o Trainium3SR e o Trainium4 permanecem não confirmados.[1][2]

## Perguntas frequentes

### Como o Trainium3 e o Trainium3SR dividem o trabalho de inferência de IA?

O Trainium3 executa a fase de pré-preenchimento intensiva em computação (leitura do prompt), enquanto o chip especializado baseado em SRAM do Trainium3SR executa a fase de decodificação limitada pela largura de banda de memória (geração de tokens de saída) dentro de uma única pilha integrada. [1]

### Qual desempenho a Amazon informou para o Trainium3SR?

A Amazon relatou que seu modelo Amazon Ergo alcança mais de 400 tokens de saída por segundo apenas no Trainium3 e chega a até 2.200 tokens de saída por segundo quando combinado com o Trainium3SR. [1][7]

### Qual é o status atual do AWS Trainium4?

A Amazon declarou em 1º de dezembro de 2026 que o Trainium4 tem como meta 10 vezes a computação do Trainium3 e está planejado para ser lançado em 2027, com produção e disponibilidade geral ainda por vir. [1]

### Quais frameworks de software funcionam com o AWS Trainium?

Os desenvolvedores utilizam o AWS Neuron SDK, que oferece suporte a PyTorch, JAX, HuggingFace Transformers e Optimum Neuron, vLLM e kernels personalizados via Neuron Kernel Interface (NKI). [4][5]

## Frases citáveis

- O portfólio de silício personalizado da Amazon (Trainium, Graviton e Nitro) superou uma taxa anualizada de receita de 25 bilhões de dólares no segundo trimestre de 2026. [1]
- Os Amazon EC2 Trn3 UltraServers escalam até 144 chips Trainium3 de 3 nm (362 PFLOPs FP8) com largura de banda NeuronLink-v4 de 2 TB/s por chip. [4]
- Em 1º de dezembro de 2026, a Amazon apresentou o Trainium3SR, combinando o Trainium3 para pré-preenchimento com um chip especializado baseado em SRAM para decodificação. [1][2][3]
- A Amazon informou que o Amazon Ergo atinge até 2.200 tokens de saída por segundo no Trainium3 e Trainium3SR combinados, contra mais de 400 tokens por segundo apenas no Trainium3. [1][7]
- A Amazon declarou que o Trainium4 visa 10 vezes a computação do Trainium3 antes de um lançamento planejado para 2027. [1]

## Linha do tempo

- 2026-Q2: O portfólio de silício personalizado da AWS (Trainium, Graviton, Nitro) ultrapassa uma taxa anualizada de receita de 25 bilhões de dólares. [1]
- 2026-12-01: A Amazon revela o Trainium3SR (chip complementar de decodificação baseado em SRAM) no AWS re:Invent e atualiza a meta de 10x em computação do Trainium4 para 2027. [1][2][3]
- 2027: Janela de lançamento prevista para o AWS Trainium4. [1]

## Fontes

1. Amazon unveils Trainium3SR, a faster AI inference chip, plus new Trainium, Graviton, and Nitro advancements. Amazon (About Amazon). publicado 2026-12-01. https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip (verificado 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. publicado 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (verificado 2026-12-02; tier 3: official site)
3. AWS re:Invent 2026 News Updates. Amazon (About Amazon). publicado 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (verificado 2026-12-02; tier 3: official site)
4. Amazon EC2 Trn3 UltraServers. Amazon Web Services. https://aws.amazon.com/ec2/instance-types/trn3/ (verificado 2026-12-02; tier 3: official site)
5. AWS Neuron SDK. Amazon Web Services. https://aws.amazon.com/ai/machine-learning/neuron/ (verificado 2026-12-02; tier 3: official site)
6. Recommended Trainium Instances - AWS Deep Learning AMIs. Amazon Web Services. https://docs.aws.amazon.com/dlami/latest/devguide/trainium.html (verificado 2026-12-02; tier 3: official site)
7. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). publicado 2026-12-01. https://www.aboutamazon.com/amazon-ergo (verificado 2026-12-02; tier 3: official site)

## Citar esta página

Mimirwiki. "AWS Trainium." Versão d9dfb492, 2026-12-02. https://mimirwiki.com/pt/wiki/aws-trainium
