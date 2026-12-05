---
title: "DeepSeek-V4.1-Flash"
subtitle: "Modelo multimodal da DeepSeek com pesos abertos e arquitetura de mistura de especialistas, com 552 bilhões de parâmetros de base e 196 bilhões de parâmetros Engram"
canonical_url: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
language: pt
page_class: entity
revision_sha256: 19fd2d7ba999f398b9244267f2e351d07d0bcff4b9da1161c26c06ae641d33b2
date_modified: 2026-12-05
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash.md
  txt: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash.txt
  json: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash.json
  jsonld: https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-v4-1-flash
  ko: https://mimirwiki.com/ko/wiki/deepseek-v4-1-flash
  ja: https://mimirwiki.com/ja/wiki/deepseek-v4-1-flash
  zh: https://mimirwiki.com/zh/wiki/deepseek-v4-1-flash
  es: https://mimirwiki.com/es/wiki/deepseek-v4-1-flash
  de: https://mimirwiki.com/de/wiki/deepseek-v4-1-flash
  fr: https://mimirwiki.com/fr/wiki/deepseek-v4-1-flash
  ru: https://mimirwiki.com/ru/wiki/deepseek-v4-1-flash
  it: https://mimirwiki.com/it/wiki/deepseek-v4-1-flash
  hi: https://mimirwiki.com/hi/wiki/deepseek-v4-1-flash
  ar: https://mimirwiki.com/ar/wiki/deepseek-v4-1-flash
---

# DeepSeek-V4.1-Flash

> O DeepSeek-V4.1-Flash é um modelo multimodal de mistura de especialistas (MoE) com pesos abertos sob a licença MIT. A DeepSeek lançou o modelo em 10 de setembro de 2026, publicou o relatório técnico em 17 de setembro (arXiv:2609.19969) e lançou a atualização 1017 em 17 de outubro de 2026 (nome na API: deepseek-flash). A arquitetura assimétrica de codificador-decodificador causal combina 552 bilhões de parâmetros de base (8 bilhões ativos na entrada e 16 bilhões na saída) com 196 bilhões de parâmetros Engram, totalizando 748 bilhões, e oferece uma janela de contexto de 1 milhão de tokens. Em 3 de dezembro de 2026, a Axel Labs demonstrou a execução dos pesos da versão 1017 com uma única RTX 4090 de 24 GB e 468,1 GiB de RAM de servidor.

O DeepSeek-V4.1-Flash é um modelo multimodal de mistura de especialistas (Mixture-of-Experts, MoE) com pesos abertos, lançado pela DeepSeek em 10 de setembro de 2026 sob a licença MIT.

**Também conhecido como:** DeepSeek 4.1 Flash, DeepSeek-V4.1-Flash-1017, deepseek-flash

## Fatos principais

- **Desenvolvedora:** DeepSeek [1]
- **Lançamento inicial:** 10 de setembro de 2026 (atualização 1017: 17 de outubro de 2026) [1]
- **Arquitetura:** MoE assimétrica de codificador-decodificador causal + Engram [1]
- **Número de parâmetros:** 552 bilhões de base + 196 bilhões do Engram (748 bilhões no total) [2]
- **Parâmetros ativos:** 8 bilhões na entrada e 16 bilhões na saída [1]
- **Licença / contexto:** Licença MIT / até 1 milhão de tokens [3]

## Dados básicos

- **Categoria:** Modelo de linguagem multimodal com arquitetura MoE [1]
- **Licença:** MIT (pesos abertos) [3]
- **Relatório técnico:** arXiv:2609.19969 (17 de setembro de 2026) [2]
- **Nome do modelo na API:** deepseek-flash [5]
- **Checkpoint atualizado:** DeepSeek-V4.1-Flash-1017 (17 de outubro de 2026) [4]
- **Demonstração de dezembro de 2026:** Axel Labs: uma RTX 4090 e 468,1 GiB de RAM do servidor [7]

## Arquitetura MoE assimétrica e distribuição dos parâmetros

A DeepSeek apresentou o DeepSeek-V4.1-Flash em 10 de setembro de 2026 como o menor modelo de sua nova família de arquiteturas multimodais com compreensão visual nativa. O relatório técnico correspondente foi publicado em 17 de setembro de 2026 (arXiv:2609.19969).[1][2]

O modelo usa uma arquitetura assimétrica de mistura de especialistas (MoE) com codificador-decodificador causal. Ela ativa 8 bilhões de parâmetros para processar a entrada e 16 bilhões para gerar a saída, além de reduzir o consumo de memória do cache de chaves e valores (cache KV).[1] O relatório técnico distingue os **552 bilhões de parâmetros da rede de base** dos **196 bilhões de parâmetros Engram** (748 bilhões no total) e indica uma janela de contexto máxima de 1 milhão de tokens.[2]

## Pesos abertos, atualização 1017 e acesso pela API

A DeepSeek publicou os pesos iniciais do DeepSeek-V4.1-Flash no Hugging Face sob a licença MIT.[3] Em 17 de outubro de 2026, a empresa lançou um checkpoint atualizado, `DeepSeek-V4.1-Flash-1017`, e publicou a documentação da API que identifica `deepseek-flash` como o nome do modelo no serviço hospedado.[4][5][6] Os pesos abertos permitem executar o modelo em infraestrutura própria. A API hospedada pela DeepSeek oferece outra forma de usar o modelo.[4][5]

## Demonstração de 3 de dezembro de 2026 em um servidor com uma única RTX 4090

O DeepSeek-V4.1-Flash voltou a ser destaque na imprensa especializada no início de dezembro de 2026, após a Axel Labs publicar, em 3 de dezembro, uma demonstração da execução de `deepseek-ai/DeepSeek-V4.1-Flash-1017` (748 bilhões de parâmetros no total, na precisão original do lançamento, FP8 + MXFP4, sem requantização). O servidor usava uma única GPU NVIDIA GeForce RTX 4090 de 24 GB e uma CPU AMD EPYC 9534.[7]

A Axel Labs informou que a execução com seu Axel Engine ocupou 468,1 GiB de RAM residente no servidor. Em uma execução registrada, o modelo gerou 6.862 tokens de saída em 91,61 segundos para uma única solicitação de chat com o modo de raciocínio desativado. A taxa foi de 78,76 tokens por segundo na decodificação e de 74,91 tokens por segundo de ponta a ponta, incluindo 4,50 segundos até o primeiro token.[7]

## Limites da demonstração e alegações sem verificação

A taxa de geração divulgada na demonstração da Axel Labs se refere àquele processador de servidor, ao uso de 468,1 GiB de RAM, ao processamento de uma única solicitação e ao prompt específico usado no teste.[7] Até 5 de dezembro de 2026, não havia confirmação de que terceiros tivessem reproduzido o resultado de forma independente ou alcançado uma taxa equivalente em computadores de mesa comuns de uso doméstico.

## Perguntas frequentes

### Por que o DeepSeek-V4.1-Flash é descrito como um modelo de 552 bilhões e também de 748 bilhões de parâmetros?

O relatório técnico da DeepSeek distingue os 552 bilhões de parâmetros de base da MoE (8 bilhões ativos na entrada e 16 bilhões na saída) dos 196 bilhões de parâmetros Engram. A soma dos dois componentes é de 748 bilhões de parâmetros. [1][2][7]

### O DeepSeek-V4.1-Flash é de código aberto e como é acessado pela API?

A DeepSeek publicou os checkpoints original e 1017 no Hugging Face sob a licença MIT. Na API hospedada, o modelo é acessado pelo nome deepseek-flash. [3][4][5]

### A demonstração da Axel Labs em dezembro de 2026 significa que o DeepSeek-V4.1-Flash funciona em um PC comum para jogos?

Não. A demonstração usou uma única GPU RTX 4090 de 24 GB, uma CPU de servidor AMD EPYC 9534 e 468,1 GiB de RAM residente no servidor. Esse volume de RAM supera em muito o de um PC doméstico típico. [7]

### O que mudou no DeepSeek-V4.1-Flash-1017?

Lançado em 17 de outubro de 2026, o DeepSeek-V4.1-Flash-1017 é um checkpoint atualizado, publicado no Hugging Face junto com a atualização das notas de versão da API da DeepSeek. [4][5][6]

## Frases citáveis

- A DeepSeek lançou o DeepSeek-V4.1-Flash em 10 de setembro de 2026 sob a licença MIT, com compreensão visual nativa e arquitetura MoE assimétrica de codificador-decodificador causal. [1][3]
- O relatório técnico arXiv:2609.19969 distingue 552 bilhões de parâmetros de base (8 bilhões ativos na entrada e 16 bilhões na saída) de 196 bilhões de parâmetros Engram, que somam 748 bilhões. A janela de contexto é de 1 milhão de tokens. [1][2]
- A DeepSeek lançou o checkpoint atualizado DeepSeek-V4.1-Flash-1017 em 17 de outubro de 2026 e usa o nome deepseek-flash para o modelo em sua API hospedada. [4][5][6]
- Em 3 de dezembro de 2026, a Axel Labs demonstrou a execução dos pesos em FP8 + MXFP4, correspondentes a 748 bilhões de parâmetros, com uma única RTX 4090 de 24 GB, uma CPU AMD EPYC 9534 e 468,1 GiB de RAM residente no servidor. [7]

## Linha do tempo

- 2026-09-10: A DeepSeek anuncia o DeepSeek-V4.1-Flash, modelo multimodal MoE com pesos sob a licença MIT. [1][3]
- 2026-09-17: A DeepSeek submete o relatório técnico arXiv:2609.19969, que detalha os 552 bilhões de parâmetros de base, os 196 bilhões de parâmetros Engram e a janela de contexto de 1 milhão de tokens. [2]
- 2026-10-17: A DeepSeek lança o checkpoint DeepSeek-V4.1-Flash-1017 e atualiza a documentação da API para o modelo deepseek-flash. [4][5][6]
- 2026-12-03: A Axel Labs demonstra a execução do DeepSeek-V4.1-Flash-1017 (748 bilhões de parâmetros) com uma única RTX 4090 de 24 GB, uma CPU AMD EPYC 9534 e 468,1 GiB de RAM do servidor. [7]

## Fontes

1. Introducing DeepSeek-V4.1-Flash: Smarter, Faster, More Efficient. DeepSeek. publicado 2026-09-10. https://deepseek.com/en/news/deepseek-v4-1-flash/ (verificado 2026-12-05; tier 3: official site)
2. DeepSeek-V4.1-Flash Technical Report (arXiv:2609.19969). arXiv. publicado 2026-09-17. https://arxiv.org/html/2609.19969 (verificado 2026-12-05; tier 2: academic or news)
3. deepseek-ai/DeepSeek-V4.1-Flash Model Card. Hugging Face. publicado 2026-09-10. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash (verificado 2026-12-05; tier 2: academic or news)
4. deepseek-ai/DeepSeek-V4.1-Flash-1017 Model Card. Hugging Face. publicado 2026-10-17. https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1017 (verificado 2026-12-05; tier 2: academic or news)
5. DeepSeek-V4.1-Flash-1017 Release Announcement. DeepSeek API Docs. publicado 2026-10-17. https://api-docs.deepseek.com/news/news261017/ (verificado 2026-12-05; tier 3: official site)
6. DeepSeek API Updates and Release History. DeepSeek API Docs. publicado 2026-10-17. https://api-docs.deepseek.com/updates/ (verificado 2026-12-05; tier 3: official site)
7. Running DeepSeek-V4.1-Flash on One RTX 4090. Axel Labs. publicado 2026-12-03. https://axel-labs.com/research/deepseek-v4-1-flash-on-one-rtx-4090 (verificado 2026-12-05; tier 3: official site)

## Citar esta página

Mimirwiki. "DeepSeek-V4.1-Flash." Versão 19fd2d7b, 2026-12-05. https://mimirwiki.com/pt/wiki/deepseek-v4-1-flash
