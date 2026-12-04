---
title: "Prelude 9B"
subtitle: "Modelo de linguagem base multilíngue de código aberto com 9 bilhões de parâmetros, desenvolvido pelo consórcio OpenEuroLLM"
canonical_url: https://mimirwiki.com/pt/wiki/prelude-9b
language: pt
page_class: entity
revision_sha256: c4c3393645dcc2feef97a2a4a25940256b994885181e44d98d878388567aecaa
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/pt/wiki/prelude-9b.md
  txt: https://mimirwiki.com/pt/wiki/prelude-9b.txt
  json: https://mimirwiki.com/pt/wiki/prelude-9b.json
  jsonld: https://mimirwiki.com/pt/wiki/prelude-9b.jsonld
translations:
  en: https://mimirwiki.com/wiki/prelude-9b
  ko: https://mimirwiki.com/ko/wiki/prelude-9b
  ja: https://mimirwiki.com/ja/wiki/prelude-9b
  zh: https://mimirwiki.com/zh/wiki/prelude-9b
  es: https://mimirwiki.com/es/wiki/prelude-9b
  de: https://mimirwiki.com/de/wiki/prelude-9b
  fr: https://mimirwiki.com/fr/wiki/prelude-9b
  ru: https://mimirwiki.com/ru/wiki/prelude-9b
  it: https://mimirwiki.com/it/wiki/prelude-9b
  hi: https://mimirwiki.com/hi/wiki/prelude-9b
  ar: https://mimirwiki.com/ar/wiki/prelude-9b
---

# Prelude 9B

> O Prelude 9B é um modelo de linguagem base denso de código aberto, com 9,095 bilhões de parâmetros, desenvolvido pelo consórcio OpenEuroLLM e licenciado sob Apache 2.0. Foi treinado no supercomputador Leonardo, do CINECA, com cerca de 10 trilhões de tokens em 35 idiomas, com foco nas línguas europeias. Seus checkpoints, dados de treinamento, configurações e resultados de avaliação foram publicados para permitir ajustes finos posteriores.

O Prelude 9B é um modelo de linguagem base denso, exclusivamente textual, com 9,095 bilhões de parâmetros, lançado sob a licença Apache 2.0 pelo consórcio OpenEuroLLM, cofinanciado pela União Europeia. O modelo segue de perto a arquitetura Transformer do Qwen3, composta apenas por um decodificador, e recebeu internamente o codinome baby. Foi treinado com aproximadamente 10 trilhões de tokens usando 1.024 GPUs no supercomputador Leonardo, do CINECA. Concebido como base de pesquisa para ajuste fino posterior, o modelo não foi desenvolvido como assistente de conversação. O lançamento inclui checkpoints do modelo, dados da fase de aquecimento e estabilidade, código de empacotamento dos dados, registros de treinamento e resultados de avaliações comparativas.

**Também conhecido como:** Prelude 9B base, openeurollm/prelude-base, OpenEuroLLM Prelude

## Fatos principais

- **Desenvolvedor:** Consórcio OpenEuroLLM [1]
- **Parâmetros:** 9,095 bilhões (modelo denso) [4]
- **Tokens de treinamento:** Aproximadamente 10 trilhões [1]
- **Comprimento do contexto:** 4 mil tokens no treinamento, ampliado para 256 mil [1]
- **Licença:** Apache 2.0 [2]

## Dados básicos

- **Desenvolvedor:** Consórcio OpenEuroLLM (subvenção 101195233 da União Europeia) [1]
- **Tipo de modelo:** Transformer autorregressivo denso, composto apenas por um decodificador [2]
- **Parâmetros:** 9,095 bilhões [4]
- **Arquitetura de referência:** Qwen3 (36 camadas, dimensão oculta de 4.096) [2]
- **Tokenizador:** SentencePiece BPE de 256 mil (vocabulário de 262.145 tokens) [2]
- **Recursos computacionais de treinamento:** 256 nós e 1.024 GPUs no Leonardo (CINECA) [2]
- **Preparação dos dados:** Supercomputador LUMI da EuroHPC [3]
- **Idiomas:** 35 na análise dos dados (36 idiomas-alvo) [4]
- **Data de corte do conhecimento:** Fim de 2025 [1]
- **Licença:** Apache 2.0 [2]

## Arquitetura e configuração de treinamento do Prelude 9B

O Prelude 9B é um Transformer autorregressivo denso, exclusivamente textual, com 9,095 bilhões de parâmetros. Segue de perto a arquitetura do Qwen3 e usa embeddings de entrada e de saída com pesos independentes.[2][4] O modelo tem 36 camadas, dimensão oculta de 4.096, dimensão oculta de 12.288 nas redes feed-forward SwiGLU, 32 cabeças de atenção com 8 grupos de chave e valor (dimensão de 128 por cabeça), embeddings posicionais rotativos (RoPE) com base de 100.000, RMSNorm com QK-norm e precisão BF16.[2]

O OpenEuroLLM treinou um tokenizador SentencePiece BPE próprio, adaptado às línguas europeias, com vocabulário de 256 mil tokens (262.145 tokens, com preenchimento até 262.272). Também disponibiliza uma variante de 128 mil/131 mil tokens.[1][2] O treinamento ocorreu em 256 nós (1.024 GPUs) do supercomputador Leonardo, do CINECA, por 1.192.093 iterações, com cerca de 10 trilhões de tokens no total. O cronograma de aquecimento, estabilidade e decaimento (warmup-stable-decay, WSD) incluiu uma fase de aquecimento e estabilidade com 8 trilhões de tokens e uma fase de recozimento (annealing) com 2 trilhões de tokens. Em seguida, o contexto foi ampliado de 4 mil para 256 mil tokens.[1][2][3]

## Dados de treinamento do Prelude 9B e distribuição das línguas europeias

O corpus de treinamento do Prelude 9B foi preparado no supercomputador LUMI da EuroHPC, com descontaminação em relação aos conjuntos de avaliação e mascaramento de informações de identificação pessoal (PII).[3] A análise interativa dos dados do OpenEuroLLM registra 9,79 trilhões de tokens na versão publicada (9.786.924.145.585), distribuídos por 11 famílias de conjuntos de dados e 35 grupos linguísticos. A visão geral do projeto indica 36 línguas europeias como alvo, e a ficha do modelo lista 41 códigos de idiomas e sistemas de escrita.[2][4][5]

| Família de conjuntos de dados | Tokens na versão publicada | Participação |
| --- | --- | --- |
| `dclm-1.0` | 3,49 trilhões | 35,7% |
| `nemotron-cc-1.0` | 2,50 trilhões | 25,6% |
| `finepdfs-1.0.0` | 1,31 trilhão | 13,3% |
| `hplt-3.0` | 979,7 bilhões | 10,0% |
| `nemotron-cc-tower+-0.1` | 455,8 bilhões | 4,7% |
| `nemotron-cc-opus-1.1` | 354,7 bilhões | 3,6% |
| `finepdfs-edu-1.0.0` | 284,2 bilhões | 2,9% |
| `starcoder-0.0.0` | 276,9 bilhões | 2,8% |
| `olmo-mix-1124` / `megamath` / `finemath` | 133,8 bilhões no total | 1,4% |

Na composição geral dos dados de treinamento, textos em inglês, matemática e código representam cerca de 80%. Os 20% restantes se distribuem entre as demais línguas europeias.[1][2]

## Recursos abertos do Prelude 9B e avaliações do consórcio

O OpenEuroLLM lançou o Prelude 9B sob a licença Apache 2.0 e disponibilizou as ramificações `pre-anneal` e `post-anneal` do modelo, checkpoints intermediários salvos a cada 2.400 iterações, a coleção `baby` de dados da fase de aquecimento e estabilidade, o repositório de empacotamento `training-data-packer`, registros no Weights & Biases e pontuações das avaliações.[1][2][6][8][9] Segundo o consórcio, a coleção `flag`, usada no recozimento e na ampliação do contexto, ainda está sendo empacotada e tem publicação prevista para dezembro de 2026.[1][3]

No painel de avaliação do OpenEuroLLM, o `Prelude-base 9B` tem média de 0,67 em sete grupos de testes comparativos multilíngues descontaminados, em uma escala de 0 a 1. As pontuações são 0,48 no ARC Challenge MT, 0,87 no Belebele, 0,66 no Global MMLU, 0,62 no INCLUDE, 0,94 no MultiBLiMP, 0,44 no XCSQA e 0,65 no xHellaSwag. As médias divulgadas pelo consórcio para os demais modelos são 0,63 para o Apertus 8B, 0,58 para o EuroLLM 9B, 0,59 para o Llama 3.1 8B e 0,67 para o Qwen3.5 9B.[7] O OpenEuroLLM também publica conjuntos de avaliação separados para inglês, alemão, norueguês (NorEval) e finlandês (FIN-bench) e informa que o Prelude é compatível com `transformers`, `vLLM` e `SGLang`.[1][2][7]

## Limitações do Prelude 9B e lançamentos pendentes

O OpenEuroLLM informa que o Prelude 9B é estritamente um modelo base pré-treinado para prever o próximo token e que não passou por ajuste para seguir instruções, alinhamento ou filtragem de segurança.[1] O modelo não tem mecanismos de recusa, ajuste para conversação, acesso a informações em tempo real nem capacidade de usar ferramentas. Sua data de corte do conhecimento é o fim de 2025. O modelo não deve ser usado diretamente como chatbot ou em decisões de alto impacto sem ajuste fino adicional e medidas de segurança.[1]

Em 4 de dezembro de 2026, o modelo ajustado para seguir instruções (`prelude-instruct`) constava como em desenvolvimento, e a página do projeto indicava que um modelo denso de 32 bilhões de parâmetros seria lançado futuramente.[1][4] Como a página do anúncio do consórcio não informa uma data específica de publicação, ainda não há confirmação da data de lançamento público do `prelude-instruct`, da conclusão da publicação dos dados restantes de recozimento e ampliação do contexto, nem de reproduções independentes das avaliações por terceiros.[1][3]

## Perguntas frequentes

### O que é o Prelude 9B?

O Prelude 9B é o primeiro modelo de linguagem base de código aberto lançado oficialmente pelo consórcio OpenEuroLLM, cofinanciado pela União Europeia. É um modelo denso, exclusivamente textual, com 9,095 bilhões de parâmetros, lançado sob a licença Apache 2.0. [1][2][4]

### O Prelude 9B pode ser usado diretamente como chatbot?

Não. O OpenEuroLLM ressalta que o Prelude 9B é um modelo base pré-treinado que não passou por ajuste para seguir instruções, alinhamento ou filtragem de segurança. O consórcio recomenda ajuste fino e medidas de segurança antes de disponibilizá-lo aos usuários. [1]

### Quantos idiomas e tokens foram usados no treinamento do Prelude 9B?

O Prelude 9B foi treinado com aproximadamente 10 trilhões de tokens, dos quais 8 trilhões foram usados na fase de aquecimento e estabilidade e 2 trilhões na fase de recozimento. Cerca de 80% dos dados são textos em inglês, matemática e código, e 20% correspondem a outras línguas europeias. A página de análise dos dados registra 35 grupos linguísticos, e a visão geral do projeto lista 36 idiomas-alvo. [1][3][4][5]

### Quais recursos já são públicos e quais ainda serão lançados?

O modelo base, os checkpoints anteriores e posteriores ao recozimento, os checkpoints intermediários, os dados da fase de aquecimento e estabilidade, o código de empacotamento e as pontuações das avaliações estão disponíveis sob a licença Apache 2.0. A coleção `flag`, usada no recozimento e na ampliação do contexto, e o `prelude-instruct` constam como lançamentos futuros. [1][3][8][9]

## Frases citáveis

- O Prelude 9B é um Transformer denso com 9,095 bilhões de parâmetros, composto apenas por um decodificador, baseado na arquitetura do Qwen3 e licenciado sob Apache 2.0. [2][4]
- O OpenEuroLLM treinou o Prelude 9B com aproximadamente 10 trilhões de tokens em 256 nós (1.024 GPUs) do supercomputador Leonardo, do CINECA. [1][2]
- O Prelude 9B foi treinado com um contexto de 4 mil tokens, posteriormente ampliado para comportar 256 mil tokens. [1][2]
- A análise dos dados de pré-treinamento do OpenEuroLLM registra 9,79 trilhões de tokens na versão publicada, distribuídos por 11 famílias de conjuntos de dados e 35 idiomas. Cerca de 80% correspondem a textos em inglês, matemática e código. [1][5]
- O Prelude-base 9B obteve média de 0,67 nos sete grupos de testes comparativos multilíngues descontaminados do OpenEuroLLM. [7]

## Linha do tempo

- 2025-12: Data de corte do conhecimento nos dados de pré-treinamento do Prelude 9B (fim de 2025). [1]
- 2026-12: O OpenEuroLLM publica os pesos do modelo base Prelude 9B, os checkpoints anteriores e posteriores ao recozimento, os dados da fase de aquecimento e estabilidade e as avaliações. A publicação dos dados da coleção `flag` está prevista para dezembro de 2026. [1][3][8][9]

## Fontes

1. Prelude 9B: the first open model from OpenEuroLLM | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/blog/prelude-announcement (verificado 2026-12-04; tier 3: official site)
2. openeurollm/prelude-base model card (README.md). OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/raw/main/README.md (verificado 2026-12-04; tier 3: official site)
3. OpenEuroLLM Training Data Collection for Prelude 9B. OpenEuroLLM (GitHub). https://raw.githubusercontent.com/OpenEuroLLM/training-data-collection/main/baby/README.md (verificado 2026-12-04; tier 3: official site)
4. Prelude 9B | OpenEuroLLM. OpenEuroLLM. https://www.openeurollm.eu/prelude (verificado 2026-12-04; tier 3: official site)
5. Prelude release analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/data/collection (verificado 2026-12-04; tier 3: official site)
6. OpenEuroLLM/training-data-packer. OpenEuroLLM (GitHub). https://github.com/OpenEuroLLM/training-data-packer/ (verificado 2026-12-04; tier 3: official site)
7. Prelude benchmark analysis | OpenEuroLLM. OpenEuroLLM. https://openeurollm.eu/prelude/evals/base (verificado 2026-12-04; tier 3: official site)
8. openeurollm/prelude-base at pre-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/pre-anneal (verificado 2026-12-04; tier 3: official site)
9. openeurollm/prelude-base at post-anneal. OpenEuroLLM (Hugging Face). https://huggingface.co/openeurollm/prelude-base/tree/post-anneal (verificado 2026-12-04; tier 3: official site)

## Citar esta página

Mimirwiki. "Prelude 9B." Versão c4c33936, 2026-12-04. https://mimirwiki.com/pt/wiki/prelude-9b
