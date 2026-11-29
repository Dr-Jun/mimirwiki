---
title: "LTX-2.5"
subtitle: "Família de modelos generativos de áudio e vídeo da Lightricks com geração de vídeos de múltiplos planos em até 4K por meio de API hospedada, pesos abertos e ComfyUI"
canonical_url: https://mimirwiki.com/pt/wiki/ltx-2-5
language: pt
page_class: entity
revision_sha256: 8278d4f4b11ee2300243ed54d1d5340ca750bf3d77bece1f87dae2220c334eff
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/ltx-2-5.md
  txt: https://mimirwiki.com/pt/wiki/ltx-2-5.txt
  json: https://mimirwiki.com/pt/wiki/ltx-2-5.json
  jsonld: https://mimirwiki.com/pt/wiki/ltx-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/ltx-2-5
  ko: https://mimirwiki.com/ko/wiki/ltx-2-5
  ja: https://mimirwiki.com/ja/wiki/ltx-2-5
  zh: https://mimirwiki.com/zh/wiki/ltx-2-5
  es: https://mimirwiki.com/es/wiki/ltx-2-5
  de: https://mimirwiki.com/de/wiki/ltx-2-5
  fr: https://mimirwiki.com/fr/wiki/ltx-2-5
  ru: https://mimirwiki.com/ru/wiki/ltx-2-5
  it: https://mimirwiki.com/it/wiki/ltx-2-5
  hi: https://mimirwiki.com/hi/wiki/ltx-2-5
  ar: https://mimirwiki.com/ar/wiki/ltx-2-5
---

# LTX-2.5

> O LTX-2.5 introduz um decodificador de vídeo por difusão e a geração nativa de cenas com múltiplos planos, mantendo personagens e vozes consistentes entre cortes. Gera vídeo em até 4K a partir de texto, imagem ou áudio, nas proporções 16:9, 9:16, 1:1, 3:2 e 2:3. A Lightricks distribui os pesos abertos sob a licença comunitária LTX-2.x e oferece fluxos de trabalho para ComfyUI e LTX-Desktop. Em 27 de novembro de 2026, uma publicação técnica do Hugging Face demonstrou a geração de um clipe de 10 segundos com áudio e vídeo em 22 a 23 segundos, usando metade de uma instância AWS Trainium3.

LTX-2.5 é uma família de modelos de IA generativa da Lightricks que gera vídeo e áudio sincronizados. A família é distribuída em duas variantes de API hospedada (ltx-2-5-fast e ltx-2-5-pro), além de checkpoints com pesos abertos no Hugging Face e integrações com fluxos de trabalho locais.

**Também conhecido como:** Lightricks LTX-2.5, ltx-2-5-fast, ltx-2-5-pro

## Fatos principais

- **Desenvolvedora e licença:** Lightricks. Os pesos abertos são distribuídos no Hugging Face sob a licença ltx-2.x-community-license-agreement (em 2026-11-29) [2]
- **Variantes da API hospedada:** `ltx-2-5-fast` (maior velocidade e menor custo) e `ltx-2-5-pro` (maior fidelidade), com saída em até 4K (em 2026-11-29) [1]
- **Principais recursos:** Geração de áudio e vídeo sincronizados, decodificador de vídeo por difusão, geração nativa de cenas com múltiplos planos e geração de vídeo a partir de texto, imagem ou áudio (em 2026-11-29) [1]
- **Teste de desempenho no AWS Trainium3 (27 de novembro de 2026):** Após carregar os modelos, a equipe de engenharia do Hugging Face gerou um clipe de 10 segundos com áudio e vídeo em 22 a 23 segundos, usando metade de uma máquina `trn3.48xlarge` equipada com 64 NeuronCores (em 2026-11-29) [3]

## Dados básicos

- **Família de modelos:** LTX-2.5 (`ltx-2-5-fast`, `ltx-2-5-pro`, pesos abertos) [1]
- **Desenvolvedora:** Lightricks [2]
- **Modalidades:** Entrada de texto, imagem, áudio ou vídeo, com saída de áudio e vídeo sincronizados [2]
- **Proporções de tela compatíveis:** 16:9, 9:16, 1:1, 3:2 e 2:3 (até 4K) [1]
- **Repositório de pesos abertos:** Hugging Face (`Lightricks/LTX-2.5`) [2]
- **Licença dos pesos abertos:** ltx-2.x-community-license-agreement [2]

## Arquitetura, variantes e geração de múltiplos planos

**LTX-2.5** é a família de modelos da Lightricks para geração conjunta de vídeo e áudio. A família incorpora um **decodificador de vídeo por difusão** (Diffusion Video Decoder), um modelo destilado aprimorado e **geração nativa de múltiplos planos**. Esse recurso produz vários planos encadeados em uma única execução, mantendo consistentes os personagens, a iluminação, o estilo visual e as vozes entre os cortes [1][2].

A documentação da API hospedada da Lightricks apresenta duas variantes do LTX-2.5 [1][5]: - **`ltx-2-5-fast`**: otimizada para maior velocidade e menor custo, oferece 720p e 1080p a 24 ou 25 quadros por segundo (6 a 20 segundos) e a 48 ou 50 quadros por segundo (6 a 10 segundos), além de resoluções mais altas, de até 4K [1]. - **`ltx-2-5-pro`**: voltada à geração com maior fidelidade visual, oferece resolução de até 4K em formatos horizontais, verticais e quadrados (`16:9`, `9:16`, `1:1`, `3:2` e `2:3`) [1].

As duas variantes geram vídeo a partir de texto, imagem ou áudio. Na geração a partir de áudio, a duração do vídeo acompanha a do áudio de entrada [1].

## Distribuição de pesos abertos e fluxos de trabalho no ComfyUI e no LTX-Desktop

À parte da API hospedada do LTX e de seu histórico de alterações, a Lightricks distribui checkpoints do **LTX-2.5** com pesos abertos no **Hugging Face** (`Lightricks/LTX-2.5`, com a etiqueta `arxiv:2601.03233`), sob a licença `ltx-2.x-community-license-agreement`. Os checkpoints abrangem fluxos de geração condicionados por texto, imagem, áudio e vídeo [2][4][5].

Para executar o LTX-2.5 localmente ou em infraestrutura própria, desenvolvedores podem consultar a documentação de código aberto do LTX mantida pela Lightricks, os fluxos de trabalho de exemplo específicos do **ComfyUI-LTXVideo** 2.5 e a documentação de modelos e LoRA do **LTX-Desktop** [4][6][7].

## Estudo de caso de execução no AWS Trainium3 em novembro de 2026

Em **27 de novembro de 2026**, os engenheiros do Hugging Face David Corvoysier, Jingya Huang e Sayak Paul publicaram o artigo técnico *Taking Trainium3 to the Track: Generating Videos with LTX-2.5*. O artigo documenta como a equipe adaptou e otimizou o LTX-2.5 para execução em uma instância AWS **Trainium3** (`trn3.48xlarge`, equipada com 64 NeuronCores) [3].

Segundo o artigo, depois de adaptar o fluxo de geração e carregar os modelos na memória, a equipe gerou **um clipe de 10 segundos com som sincronizado em 22 a 23 segundos**, usando metade da máquina `trn3.48xlarge` [3]. A demonstração técnica trata da execução do LTX-2.5 com pesos abertos em um acelerador especializado e é independente das modalidades comerciais da API hospedada da Lightricks [1][3].

## Comparação das formas de uso e testes de desempenho ainda sem confirmação

As três formas de acesso atendem a necessidades distintas. A **API hospedada do LTX** (`ltx-2-5-fast` e `ltx-2-5-pro`) oferece endpoints gerenciados e dispensa o usuário de administrar a infraestrutura. Os **pesos abertos** (`Lightricks/LTX-2.5`, ComfyUI e LTX-Desktop) permitem personalizar o modelo e usar adaptadores LoRA localmente ou em infraestrutura própria, sob a licença comunitária. O estudo com o **AWS Trainium3** demonstra a execução em aceleradores dedicados na nuvem [1][2][3][6][7].

Até 29 de novembro de 2026, ainda não havia confirmação de testes independentes que comparassem o desempenho do LTX-2.5 no Trainium3 e em GPUs concorrentes sob condições equivalentes, de matrizes completas de compatibilidade entre versões nem de comparações de custos de serviço em ambientes reais de produção [3][5].

## Perguntas frequentes

### Quais são as diferenças entre a API hospedada, os pesos abertos e o estudo de caso do LTX-2.5 no AWS Trainium3?

A API hospedada oferece endpoints gerenciados para ltx-2-5-fast e ltx-2-5-pro, com resolução de até 4K. Os pesos abertos do Hugging Face, distribuídos sob a licença ltx-2.x-community-license-agreement, permitem executar fluxos de trabalho com Python, ComfyUI e LTX-Desktop em infraestrutura própria. O artigo do Hugging Face de 27 de novembro de 2026 apresenta um estudo de caso de execução no acelerador especializado Trainium3. [1][2][3][6][7]

### O que é a geração nativa de múltiplos planos no LTX-2.5?

Segundo a documentação da Lightricks, o recurso permite que o LTX-2.5 gere vários planos encadeados em uma única execução, mantendo consistentes os personagens, a iluminação da cena, o estilo visual e as vozes entre os cortes. [1]

### Que resultado o Hugging Face relatou ao executar o LTX-2.5 no AWS Trainium3?

Em uma publicação de 27 de novembro de 2026, engenheiros do Hugging Face relataram ter gerado um clipe de 10 segundos com áudio sincronizado no LTX-2.5 em 22 a 23 segundos, após carregar os modelos. O teste usou metade de uma máquina AWS trn3.48xlarge equipada com 64 NeuronCores. [3]

### Qual licença se aplica ao repositório de pesos abertos do LTX-2.5 no Hugging Face?

O repositório Lightricks/LTX-2.5 no Hugging Face é distribuído sob a licença ltx-2.x-community-license-agreement. [2][4]

## Frases citáveis

- O LTX-2.5 da Lightricks oferece as variantes de API hospedada ltx-2-5-fast e ltx-2-5-pro, com geração de áudio e vídeo sincronizados em até 4K em cinco proporções de tela e geração nativa de cenas com múltiplos planos. [1][5]
- Os checkpoints com pesos abertos do LTX-2.5 são publicados no Hugging Face (Lightricks/LTX-2.5) sob a licença ltx-2.x-community-license-agreement. A distribuição é acompanhada de documentação de código aberto, fluxos de trabalho do ComfyUI 2.5 e documentação de modelos e LoRA do LTX-Desktop. [2][4][6][7]
- Em 27 de novembro de 2026, engenheiros do Hugging Face relataram ter gerado um clipe de 10 segundos com áudio e vídeo no LTX-2.5 em 22 a 23 segundos, após carregar os modelos, usando metade de uma instância AWS Trainium3 trn3.48xlarge equipada com 64 NeuronCores. [3]
- Até 29 de novembro de 2026, ainda não estavam confirmados testes independentes de desempenho do LTX-2.5 entre diferentes aceleradores, a compatibilidade completa entre versões nem comparações de custos de serviço em condições reais de uso. [3][5]

## Linha do tempo

- 2026-11-27: Engenheiros do Hugging Face publicam um artigo técnico que demonstra a geração, em 22 a 23 segundos, de um clipe de 10 segundos com áudio e vídeo no LTX-2.5, usando metade de uma instância AWS Trainium3 trn3.48xlarge. [3]

## Fontes

1. LTX-2.5 | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/models/ltx-2-5/ (verificado 2026-11-29; tier 3: official site)
2. Lightricks/LTX-2.5 Model Card. Lightricks (Hugging Face). https://huggingface.co/Lightricks/LTX-2.5 (verificado 2026-11-29; tier 3: official site)
3. Taking Trainium3 to the Track: Generating Videos with LTX-2.5. Hugging Face Blog. publicado 2026-11-27. https://huggingface.co/blog/video-trainium3 (verificado 2026-11-29; tier 2: academic or news)
4. LTX Open Source Documentation Overview. Lightricks (LTX Documentation). https://docs.ltx.io/open-source-model/getting-started/overview (verificado 2026-11-29; tier 3: official site)
5. API Changelog | LTX Documentation. Lightricks (LTX Documentation). https://docs.ltx.io/changelog/ (verificado 2026-11-29; tier 3: official site)
6. ComfyUI-LTXVideo 2.5 Example Workflows README. GitHub (Lightricks/ComfyUI-LTXVideo). https://github.com/Lightricks/ComfyUI-LTXVideo/blob/master/example_workflows/2.5/README.md (verificado 2026-11-29; tier 3: official site)
7. LTX-Desktop Models and LoRAs Documentation. GitHub (Lightricks/LTX-Desktop). https://github.com/Lightricks/LTX-Desktop/blob/main/docs/models-and-loras.md (verificado 2026-11-29; tier 3: official site)

## Citar esta página

Mimirwiki. "LTX-2.5." Versão 8278d4f4, 2026-11-29. https://mimirwiki.com/pt/wiki/ltx-2-5
