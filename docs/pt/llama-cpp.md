---
title: "llama.cpp"
subtitle: "Motor de inferência de código aberto em C/C++ mantido pelo ggml-org para executar grandes modelos de linguagem localmente em hardware de CPU e GPU"
canonical_url: https://mimirwiki.com/pt/wiki/llama-cpp
language: pt
page_class: entity
revision_sha256: c3278533985a2af2b323771c8028e0b42e0939fcdecbea62769657c3b6da041b
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/llama-cpp.md
  txt: https://mimirwiki.com/pt/wiki/llama-cpp.txt
  json: https://mimirwiki.com/pt/wiki/llama-cpp.json
  jsonld: https://mimirwiki.com/pt/wiki/llama-cpp.jsonld
translations:
  en: https://mimirwiki.com/wiki/llama-cpp
  ko: https://mimirwiki.com/ko/wiki/llama-cpp
  ja: https://mimirwiki.com/ja/wiki/llama-cpp
  zh: https://mimirwiki.com/zh/wiki/llama-cpp
  es: https://mimirwiki.com/es/wiki/llama-cpp
  de: https://mimirwiki.com/de/wiki/llama-cpp
  fr: https://mimirwiki.com/fr/wiki/llama-cpp
  ru: https://mimirwiki.com/ru/wiki/llama-cpp
  it: https://mimirwiki.com/it/wiki/llama-cpp
  hi: https://mimirwiki.com/hi/wiki/llama-cpp
  ar: https://mimirwiki.com/ar/wiki/llama-cpp
---

# llama.cpp

> llama.cpp é um motor de inferência de código aberto em C/C++ mantido pelo ggml-org para executar grandes modelos de linguagem localmente em hardware de consumo e de estação de trabalho. Em 26 de novembro de 2026, o ggml-org lançou no Hugging Face um painel de benchmarks para AMD Ryzen e Radeon que mede separadamente o processamento de prompt PP512 e a geração de tokens TG128, a partir da profundidade de contexto zero, entre modelos, builds e quantizações.

llama.cpp é um motor de inferência de código aberto em C e C++ desenvolvido no âmbito do ggml-org para executar grandes modelos de linguagem localmente em computadores pessoais, estações de trabalho e GPUs. Inclui o utilitário `llama-bench` para medição padronizada de throughput e alimenta instalações locais pré-compiladas distribuídas por meio do `llama-install.sh` e do aplicativo de desktop Llama, que é separado. Em 26 de novembro de 2026, o ggml-org lançou no Hugging Face um painel público de benchmarks para AMD Ryzen e Radeon que acompanha separadamente o throughput de processamento de prompt (PP512) e de geração de tokens (TG128) entre modelos, builds e quantizações.

**Também conhecido como:** llama.cpp, 라마닷시피피

## Fatos principais

- **Mantenedor / repositório:** ggml-org (github.com/ggml-org/llama.cpp) (em 2026-11-28) [3]
- **Linguagem de implementação:** C / C++ (em 2026-11-28) [3]
- **Lançamento do painel de benchmarks AMD:** 26 de novembro de 2026 (Radeon 8060S gfx1151 e Radeon AI Pro R9700S gfx1201) (em 2026-11-26) [1]
- **Métricas principais de benchmark:** PP512 (512 tokens de entrada, sem geração) e TG128 (128 tokens de saída, profundidade 0) (em 2026-11-26) [1]

## Dados básicos

- **Tipo de software:** Motor de inferência local de LLM de código aberto [3]
- **Organização:** ggml-org [3]
- **Linguagens de programação:** C e C++ [3]
- **Ferramenta de benchmark:** llama-bench [4]
- **Hardware do painel AMD (nov. 2026):** Radeon 8060S (gfx1151) e Radeon AI Pro R9700S (gfx1201) [1]
- **Aplicativo de desktop relacionado:** Aplicativo Llama (distribuído via llama-install.sh) [6]

## Arquitetura do llama.cpp e ecossistema de inferência local

O llama.cpp é um projeto de código aberto em C/C++ hospedado sob `ggml-org` que possibilita a inferência de grandes modelos de linguagem em hardware local, sem depender de APIs em nuvem.[3] Junto com o motor de inferência principal, o repositório mantém o `llama-bench` para benchmarking reproduzível por linha de comando entre formatos de quantização e backends de hardware.[4] Binários pré-compilados são empacotados por meio do `llama-install.sh`, que também sustenta o aplicativo de desktop local separado `llama.app`.[1][6]

## Como o processamento de prompt PP512 e a geração de tokens TG128 são medidos separadamente

Em 26 de novembro de 2026, o ggml-org lançou o painel llama.cpp x AMD Benchmark no Hugging Face Spaces para acompanhar o desempenho da inferência local ao longo do tempo em hardware AMD Ryzen e Radeon, inicialmente com as GPUs Radeon 8060S (`gfx1151`) e Radeon AI Pro R9700S (`gfx1201`).[1][2] Em vez de condensar o desempenho em uma única pontuação, o painel informa duas cargas de trabalho distintas em tokens por segundo (throughput médio, `avg_ts`), ambas começando na profundidade de contexto zero (`n_depth=0`):[1]

| Métrica de benchmark | Carga de trabalho medida | Profundidade de contexto inicial | O que indica |
| --- | --- | --- | --- |
| PP512 | Processamento de 512 tokens de entrada sem geração de texto | 0 (`n_depth=0`) | Velocidade de ingestão do prompt / preenchimento (prefill) |
| TG128 | Geração de 128 tokens de saída sem contexto pré-existente | 0 (`n_depth=0`) | Velocidade de decodificação autorregressiva |
| Aba de escalonamento de contexto | Throughput de geração de tokens conforme o comprimento do contexto aumenta | Contexto crescente | Impacto da largura de banda de memória em contextos mais longos |

Os usuários podem filtrar os resultados por hardware, modelo, build do llama.cpp e formato de quantização.[1][2]

## Fluxos públicos e semanais de benchmark reproduzíveis

O ggml-org publica tanto os resultados subjacentes dos benchmarks quanto os fluxos automatizados do GitHub Actions (como o `bench-gfx1151.yml` no `llama-install.sh`) que são executados semanalmente sobre binários pré-compilados usando o `llama-bench`.[1][5] Tornar os fluxos públicos permite que desenvolvedores verifiquem como atualizações de kernel, build e modelo afetam o throughput da inferência local em AMD ao longo do tempo.[1]

## Limites dos números de benchmark em novembro de 2026

Em 28 de novembro de 2026, os valores de throughput no painel AMD refletem configurações de teste controladas, de profundidade zero e de escalonamento de contexto, em hardware de referência específico, e não uma velocidade garantida em qualquer dispositivo individual ou configuração real de aplicação.[1] Além disso, o throughput em tokens por segundo mede apenas a velocidade de execução e não avalia a precisão ou a qualidade das respostas de um modelo.[1][4]

## Perguntas frequentes

### O que é o llama.cpp?

O llama.cpp é um motor de inferência de código aberto em C/C++ mantido pelo ggml-org para executar grandes modelos de linguagem localmente em CPUs e GPUs de consumo e de estação de trabalho. [3]

### Como as velocidades de processamento de prompt e de geração de respostas são medidas separadamente?

No painel de benchmarks AMD do ggml-org, lançado em 26 de novembro de 2026, o PP512 mede o processamento de 512 tokens de entrada sem geração, enquanto o TG128 mede a geração de 128 tokens de saída sem contexto prévio. Ambos começam na profundidade de contexto zero e informam a média de tokens por segundo, e uma aba separada de Escalonamento de contexto acompanha a velocidade de geração conforme o contexto cresce. [1][2]

### Quais GPUs AMD estavam incluídas no lançamento do painel de benchmarks?

As seleções iniciais de hardware no painel do Hugging Face são as AMD Radeon 8060S (gfx1151) e Radeon AI Pro R9700S (gfx1201), testadas semanalmente por meio de fluxos públicos do GitHub. [1][5]

### Pontuações mais altas de tokens por segundo significam melhor qualidade de resposta?

Não. PP512 e TG128 medem o throughput de execução sob configurações específicas de hardware, build e quantização; eles não medem a precisão do raciocínio do modelo nem a qualidade da saída. [1][4]

## Frases citáveis

- Em 26 de novembro de 2026, o ggml-org lançou o painel llama.cpp x AMD Benchmark no Hugging Face, cobrindo as Radeon 8060S (gfx1151) e Radeon AI Pro R9700S (gfx1201). [1][2]
- O painel AMD de benchmarks separa o PP512 (processamento de 512 tokens de entrada sem geração) e o TG128 (geração de 128 tokens sem contexto prévio), ambos começando na profundidade de contexto zero. [1]
- O ggml-org executa fluxos públicos semanais de benchmark sobre binários pré-compilados distribuídos pelo llama-install.sh, o projeto de instalação por trás do llama.app. [1][5][6]
- O llama.cpp é mantido em C e C++ sob o ggml-org e inclui o utilitário de benchmarking llama-bench. [3][4]

## Linha do tempo

- 2026-11-26: O ggml-org lança o painel público llama.cpp x AMD Benchmark no Hugging Face para hardware AMD Ryzen e Radeon. [1][2]

## Fontes

1. Introducing the llama.cpp benchmark dashboard for AMD Ryzen and Radeon hardware. ggml-org (Hugging Face Blog). publicado 2026-11-26. https://huggingface.co/blog/ggml-org/llamacpp-amd-bench (verificado 2026-11-28; tier 2: academic or news)
2. llama.cpp x AMD Performance Explorer. ggml-org (Hugging Face Spaces). https://ggml-org-llamacpp-amd-bench.static.hf.space/index.html (verificado 2026-11-28; tier 2: academic or news)
3. ggml-org/llama.cpp: LLM inference in C/C++. GitHub (ggml-org). https://github.com/ggml-org/llama.cpp (verificado 2026-11-28; tier 2: academic or news)
4. llama-bench README. ggml-org (GitHub). https://raw.githubusercontent.com/ggml-org/llama.cpp/master/tools/llama-bench/README.md (verificado 2026-11-28; tier 2: academic or news)
5. bench-gfx1151.yml Benchmark Workflow. ggml-org (GitHub). https://github.com/ggml-org/llama-install.sh/blob/master/.github/workflows/bench-gfx1151.yml (verificado 2026-11-28; tier 2: academic or news)
6. Llama - Your AI, on your computer. ggml-org / Llama. https://llama.app/ (verificado 2026-11-28; tier 3: official site)

## Citar esta página

Mimirwiki. "llama.cpp." Versão c3278533, 2026-11-28. https://mimirwiki.com/pt/wiki/llama-cpp
