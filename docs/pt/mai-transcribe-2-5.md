---
title: "MAI-Transcribe-2.5"
subtitle: "Modelo multilíngue de conversão de fala em texto desenvolvido internamente pela Microsoft AI"
canonical_url: https://mimirwiki.com/pt/wiki/mai-transcribe-2-5
language: pt
page_class: entity
revision_sha256: f0a88388cc658a67b797d8788bf0f2b87f9d677948f7fbc2be26ead4b6a235e0
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/mai-transcribe-2-5.md
  txt: https://mimirwiki.com/pt/wiki/mai-transcribe-2-5.txt
  json: https://mimirwiki.com/pt/wiki/mai-transcribe-2-5.json
  jsonld: https://mimirwiki.com/pt/wiki/mai-transcribe-2-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/mai-transcribe-2-5
  ko: https://mimirwiki.com/ko/wiki/mai-transcribe-2-5
  ja: https://mimirwiki.com/ja/wiki/mai-transcribe-2-5
  zh: https://mimirwiki.com/zh/wiki/mai-transcribe-2-5
  es: https://mimirwiki.com/es/wiki/mai-transcribe-2-5
  de: https://mimirwiki.com/de/wiki/mai-transcribe-2-5
  fr: https://mimirwiki.com/fr/wiki/mai-transcribe-2-5
  ru: https://mimirwiki.com/ru/wiki/mai-transcribe-2-5
  it: https://mimirwiki.com/it/wiki/mai-transcribe-2-5
  hi: https://mimirwiki.com/hi/wiki/mai-transcribe-2-5
  ar: https://mimirwiki.com/ar/wiki/mai-transcribe-2-5
---

# MAI-Transcribe-2.5

> O MAI-Transcribe-2.5 é um modelo multilíngue de reconhecimento automático de fala (ASR) desenvolvido pela Microsoft AI para suceder ao MAI-Transcribe-2. Segundo a ficha do modelo, de 1º de dezembro de 2026, ele oferece suporte a 65 idiomas com identificação automática do idioma, diarização de falantes, marcações de tempo por palavra e priorização de até 10.000 palavras-chave. A taxa média de erro de palavras (WER) foi de 7,45% no teste da Microsoft com 21 idiomas. Em 3 de dezembro de 2026, a OpenRouter passou a listar a API por US$ 0,10 por hora, com suporte declarado a 60 idiomas.

O MAI-Transcribe-2.5 é um modelo multilíngue de reconhecimento automático de fala (ASR) desenvolvido internamente pela Microsoft AI como sucessor do MAI-Transcribe-2.

**Também conhecido como:** MAI-Transcribe 2.5, microsoft/mai-transcribe-2.5

## Fatos principais

- **Desenvolvedor:** Microsoft AI [1]
- **Data da ficha do modelo:** 1º de dezembro de 2026 [1]
- **Lançamento na OpenRouter:** 3 de dezembro de 2026 (US$ 0,10 por hora) [2]
- **Idiomas:** 65 (ficha do modelo) / 60 (página da OpenRouter) [1]
- **WER média em 21 idiomas:** 7,45% (contra 9,50% do MAI-Transcribe-2) [1]
- **Limite de palavras-chave priorizadas:** Até 10.000 palavras [1]

## Dados básicos

- **Categoria:** Modelo de IA para conversão de fala em texto (ASR) [1]
- **Predecessor:** MAI-Transcribe-2 [1]
- **Principais recursos:** Diarização, marcações de tempo por palavra e estilos de transcrição literal e revisada [2]
- **Posição média em 21 idiomas:** 1,05 (teste interno da Microsoft) [1]
- **Velocidade em áudios longos:** Inferência até 10 vezes mais rápida (ficha do modelo) [1]
- **Pesos abertos:** Pesos não publicados (modelo acessível por API) [2]

## Visão geral e principais recursos

O MAI-Transcribe-2.5 é um modelo proprietário de conversão de fala em texto (STT), desenvolvido internamente pela Microsoft AI para criação de legendas, transcrição de reuniões, ferramentas de acessibilidade, análise de chamadas, fluxos de trabalho com conteúdo e agentes de voz.[1] A ficha do modelo, de 1º de dezembro de 2026, destaca taxas de erro menores em todos os idiomas avaliados em comparação com o MAI-Transcribe-2, além de inferência até 10 vezes mais rápida em áudios longos.[1]

Entre os principais recursos estão a identificação automática do idioma em gravações multilíngues, a diarização aprimorada (separação e rotulagem das falas por pessoa), as marcações de tempo por palavra, os estilos configuráveis de transcrição literal (Verbatim) e revisada (Clean) e a priorização de até 10.000 termos de um domínio específico, como os de catálogos de produtos, listas de clientes ou vocabulários clínicos.[1][2]

## Testes de precisão e contexto da avaliação

No teste de precisão em 21 idiomas da Microsoft AI, descrito na ficha do modelo, o MAI-Transcribe-2.5 obteve posição média de 1,05 e taxa média de erro de palavras (WER, a porcentagem de palavras substituídas, omitidas ou inseridas) de 7,45%. O resultado representa cerca de 22% menos erros em relação à WER média de 9,50% do MAI-Transcribe-2.[1]

Guias independentes de avaliação de ASR da Hugging Face e da Artificial Analysis destacam que a WER e os resultados da diarização dependem fortemente dos conjuntos de dados de teste, das condições do áudio, da normalização do texto e do vocabulário do domínio.[4][5] Em 4 de dezembro de 2026, os resultados do teste interno eram divulgados pela própria Microsoft, e as classificações de terceiros abrangiam avaliações independentes da bateria de testes da empresa em 21 idiomas.[1][6]

## Acesso à API e divergência na contagem de idiomas

Em 3 de dezembro de 2026, o MAI-Transcribe 2.5 ficou disponível na OpenRouter com o identificador de modelo microsoft/mai-transcribe-2.5 e preço anunciado de US$ 0,10 por hora de áudio.[2][3] Na OpenRouter, os desenvolvedores podem solicitar marcações de tempo por segmento e por palavra com verbose_json e timestamp_granularities, ativar a diarização de falantes com provider.options.azure.diarization.enabled, enviar listas de expressões com provider.options.azure.phraseList.phrases e escolher entre a transcrição literal (Verbatim) e a revisada (Clean) com transcribeStyle.[2]

A documentação das duas plataformas diverge quanto ao número de idiomas. A ficha oficial da Microsoft, atualizada em 1º de dezembro de 2026, informa suporte a 65 idiomas, enquanto a página do modelo na OpenRouter lista 60.[1][2] Os detalhes da arquitetura do modelo, a quantidade de parâmetros e a composição dos dados de treinamento não foram divulgados publicamente.[1]

## Casos de uso e detalhes técnicos não divulgados

A Microsoft AI apresenta o MAI-Transcribe-2.5 como um modelo para uso em produção, incluindo legendagem de vídeos, geração de notas de reuniões, ferramentas de acessibilidade, análise de chamadas de suporte ao cliente e fluxos de processamento para agentes de voz em tempo real ou em lote.[1][2] O suporte à alternância entre idiomas em uma mesma fala (code-switching) e a listas de expressões com até 10.000 palavras visa melhorar a precisão na transcrição de terminologia empresarial.[1][2]

Até 4 de dezembro de 2026, a Microsoft não havia divulgado os pesos do modelo, a quantidade de parâmetros, detalhes do corpus de treinamento nem as faixas de preço para acesso direto pelo Azure Foundry. O preço divulgado na OpenRouter era de US$ 0,10 por hora.[1][2]

## Perguntas frequentes

### A quantos idiomas o MAI-Transcribe-2.5 oferece suporte?

A ficha da Microsoft AI, de 1º de dezembro de 2026, informa suporte a 65 idiomas, com identificação automática do idioma. A página da OpenRouter informa 60 idiomas. [1][2]

### Como a precisão do MAI-Transcribe-2.5 se compara à do MAI-Transcribe-2?

No teste da Microsoft AI com 21 idiomas, o MAI-Transcribe-2.5 obteve uma WER média de 7,45%, contra 9,50% do MAI-Transcribe-2, cerca de 22% menos erros. [1]

### Quanto custa a API e como se ativam a diarização e a priorização de palavras-chave?

A OpenRouter lista o modelo por US$ 0,10 por hora e oferece, por meio dos parâmetros de provider.options.azure, diarização, listas de expressões com até 10.000 termos e os estilos de transcrição literal (Verbatim) e revisada (Clean). [2]

### Os pesos ou as especificações da arquitetura do MAI-Transcribe-2.5 estão disponíveis publicamente?

Não. Até 4 de dezembro de 2026, o MAI-Transcribe-2.5 era um modelo proprietário acessível por API, e a Microsoft AI não havia divulgado seus pesos, a quantidade de parâmetros nem a composição dos dados de treinamento. [1][2]

## Frases citáveis

- A ficha da Microsoft AI, de 1º de dezembro de 2026, informa que o MAI-Transcribe-2.5 oferece suporte a 65 idiomas, diarização de falantes, marcações de tempo por palavra e priorização de até 10.000 palavras-chave. [1]
- No teste da Microsoft com 21 idiomas, o MAI-Transcribe-2.5 registrou WER média de 7,45% e posição média de 1,05. A taxa representa cerca de 22% menos erros em relação aos 9,50% do MAI-Transcribe-2. [1]
- Em 3 de dezembro de 2026, a OpenRouter passou a listar microsoft/mai-transcribe-2.5 por US$ 0,10 por hora e informou suporte a 60 idiomas. A ficha da Microsoft informa 65 idiomas. [1][2]
- Guias independentes de ASR da Hugging Face e da Artificial Analysis observam que a WER e a precisão da diarização variam significativamente conforme os conjuntos de dados e os métodos de avaliação. [4][5]

## Linha do tempo

- 2026-12-01: A Microsoft AI atualiza a ficha do MAI-Transcribe-2.5, informando suporte a 65 idiomas e WER média de 7,45%. [1]
- 2026-12-03: A OpenRouter passa a listar microsoft/mai-transcribe-2.5 por US$ 0,10 por hora, com opções de configuração do provedor Azure. [2][3]

## Fontes

1. MAI-Transcribe-2.5 Model Card. Microsoft AI. publicado 2026-12-01. https://microsoft.ai/pdf/MAI-Transcribe-2.5-Model-Card-Memo.pdf (verificado 2026-12-04; tier 3: official site)
2. MAI-Transcribe 2.5 - Speech-to-Text API Pricing. OpenRouter. publicado 2026-12-03. https://openrouter.ai/microsoft/mai-transcribe-2.5 (verificado 2026-12-04; tier 3: official site)
3. Microsoft API and Models. OpenRouter. publicado 2026-12-03. https://openrouter.ai/microsoft/ (verificado 2026-12-04; tier 3: official site)
4. Evaluation Metrics for ASR (Audio Course Chapter 5). Hugging Face. publicado 2024-01-01. https://huggingface.co/learn/audio-course/en/chapter5/evaluation (verificado 2026-12-04; tier 2: academic or news)
5. Speech to Text Benchmarking Methodology. Artificial Analysis. publicado 2026-01-01. https://artificialanalysis.ai/methodology/speech-to-text (verificado 2026-12-04; tier 2: academic or news)
6. Speech to Text (ASR) Providers Leaderboard & Comparison. Artificial Analysis. publicado 2026-12-04. https://artificialanalysis.ai/speech-to-text/non-streaming (verificado 2026-12-04; tier 2: academic or news)

## Citar esta página

Mimirwiki. "MAI-Transcribe-2.5." Versão f0a88388, 2026-12-04. https://mimirwiki.com/pt/wiki/mai-transcribe-2-5
