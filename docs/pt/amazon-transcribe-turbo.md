---
title: "Amazon Transcribe Turbo"
subtitle: "Modelo de reconhecimento de fala da AWS de nova geração, em pré-visualização pública para cargas de trabalho em lote, streaming e agentes de voz"
canonical_url: https://mimirwiki.com/pt/wiki/amazon-transcribe-turbo
language: pt
page_class: entity
revision_sha256: 77001eb5140641bf96faf98de5ca74e215b26d2a6e8b6da6a3a2998f577884cc
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/amazon-transcribe-turbo.md
  txt: https://mimirwiki.com/pt/wiki/amazon-transcribe-turbo.txt
  json: https://mimirwiki.com/pt/wiki/amazon-transcribe-turbo.json
  jsonld: https://mimirwiki.com/pt/wiki/amazon-transcribe-turbo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-transcribe-turbo
  ko: https://mimirwiki.com/ko/wiki/amazon-transcribe-turbo
  ja: https://mimirwiki.com/ja/wiki/amazon-transcribe-turbo
  zh: https://mimirwiki.com/zh/wiki/amazon-transcribe-turbo
  es: https://mimirwiki.com/es/wiki/amazon-transcribe-turbo
  de: https://mimirwiki.com/de/wiki/amazon-transcribe-turbo
  fr: https://mimirwiki.com/fr/wiki/amazon-transcribe-turbo
  ru: https://mimirwiki.com/ru/wiki/amazon-transcribe-turbo
  it: https://mimirwiki.com/it/wiki/amazon-transcribe-turbo
  hi: https://mimirwiki.com/hi/wiki/amazon-transcribe-turbo
  ar: https://mimirwiki.com/ar/wiki/amazon-transcribe-turbo
---

# Amazon Transcribe Turbo

> Lançado em pré-visualização pública na região US East (Ohio) em 25 de novembro de 2026, o Amazon Transcribe Turbo visa maior precisão de transcrição e respostas mais ágeis de agentes de voz, nos modos em lote e em streaming. Segundo a AWS, nos trabalhos em lote há cerca de 16% menos erros de palavras em seis idiomas europeus e no árabe, e 6% menos erros de caracteres em chinês, japonês e coreano. A prévia de streaming acrescenta Detecção Semântica de Turnos (Semantic Turn-Taking) e Dicas de ASR em Tempo de Execução (Runtime ASR Hints) para inglês e cinco idiomas europeus.

O Amazon Transcribe Turbo é o modelo de reconhecimento automático de fala (ASR, na sigla em inglês) de nova geração do Amazon Transcribe, da Amazon Web Services, lançado em pré-visualização pública em 25 de novembro de 2026 para cargas de trabalho de central de atendimento, sistemas de resposta de voz interativa (IVR) e agentes de voz conversacionais.

**Também conhecido como:** Transcribe Turbo, AWS Amazon Transcribe Turbo

## Fatos principais

- **Provedor e serviço:** Amazon Web Services (AWS), parte do Amazon Transcribe (em 2026-11-29) [1]
- **Data e região da pré-visualização pública:** 25 de novembro de 2026; região US East (Ohio) (o inglês em lote já tem disponibilidade geral na maioria das Regiões da AWS) (em 2026-11-29) [2]
- **Idiomas do lote e da prévia de streaming:** O lote acrescenta português, francês, italiano, alemão, espanhol, árabe, chinês, japonês e coreano; o streaming cobre inglês, português, francês, italiano, alemão e espanhol (em 2026-11-29) [2]
- **Recursos de streaming para agentes de voz:** Detecção Semântica de Turnos (Semantic Turn-Taking) e Dicas de ASR em Tempo de Execução (Runtime ASR Hints), com vocabulário personalizado inline (em 2026-11-29) [2]

## Dados básicos

- **Nome do produto:** Amazon Transcribe Turbo [1]
- **Desenvolvedor:** Amazon Web Services (AWS) [1]
- **Serviço-mãe:** Amazon Transcribe [3]
- **Status de lançamento:** Pré-visualização pública (25 de nov. de 2026, US East Ohio); inglês em lote com disponibilidade geral na maioria das regiões [2]
- **Principais casos de uso:** Centrais de atendimento, sistemas IVR e agentes de voz em tempo real [2]

## Visão geral no contexto do Amazon Transcribe

O **Amazon Transcribe Turbo** é o modelo de conversão de fala em texto de nova geração do **Amazon Transcribe**, serviço gerenciado de reconhecimento automático de fala (ASR) da AWS, que converte arquivos de áudio e fluxos de áudio ao vivo em texto [1][3][7]. Anunciado em pré-visualização pública em **25 de novembro de 2026**, na Região **US East (Ohio)** da AWS, o Turbo foi projetado para centrais de atendimento, pipelines de sistemas de resposta de voz interativa (IVR) e agentes de voz com IA [1][2].

Na arquitetura mais ampla do Amazon Transcribe, os desenvolvedores escolhem entre a **transcrição em lote** assíncrona (processamento de arquivos de áudio armazenados) e a **transcrição em streaming** em tempo real (envio de áudio ao vivo por conexões HTTP/2 ou WebSocket), com cobrança de acordo com o modelo de pagamento por uso do Amazon Transcribe [3][4][6][7].

## Disponibilidade de idiomas e precisão relatada: lote versus streaming

No lançamento da pré-visualização pública, em 25 de novembro de 2026, a AWS separou a cobertura de idiomas e as melhorias de precisão relatadas entre os modos em lote e em streaming [2][5]:

| Modo | Cobertura de idiomas na prévia | Ganho de precisão relatado pela AWS em relação ao modelo de produção anterior |
| --- | --- | --- |
| **Transcrição em lote** | Inglês (já com disponibilidade geral no Turbo na maioria das Regiões da AWS); a prévia acrescenta português, francês, italiano, alemão, espanhol, árabe, chinês, japonês e coreano | Cerca de **16% menos erros de palavras** em português, francês, italiano, alemão, espanhol e árabe; cerca de **6% menos erros de caracteres** em chinês, japonês e coreano [2] |
| **Transcrição em streaming** | Inglês, português, francês, italiano, alemão e espanhol | Cerca de **14% menos erros de palavras** em inglês; cerca de **11% menos erros de palavras** em português, francês, italiano, alemão e espanhol [2] |

Tanto no modo em lote quanto no de streaming, a AWS afirma que o Turbo formata elementos da fala para a escrita padrão, como números de telefone, datas e números [2]. No lançamento da prévia, o **coreano** está incluído na cobertura da prévia em lote, e não no conjunto inicial de idiomas da prévia de streaming [2][5].

## Recursos para agentes de voz: Detecção Semântica de Turnos e Dicas de ASR em Tempo de Execução

Para agentes de voz em streaming em tempo real, o Amazon Transcribe Turbo apresenta dois recursos especializados, além da transcrição em streaming padrão [1][2][4]: - **Detecção Semântica de Turnos (Semantic Turn-Taking)**: permite que agentes de voz identifiquem quando o interlocutor terminou de falar com base no que foi dito e na forma como foi dito, em vez de depender apenas de tempos fixos de silêncio [1][2]. - **Dicas de ASR em Tempo de Execução (Runtime ASR Hints)**: permite que as aplicações cliente enviem vocabulário personalizado inline e contexto conversacional em cada turno do diálogo, para que o reconhecedor se adapte dinamicamente a nomes, códigos ou termos de domínio esperados [2].

## Disponibilidade regional, contexto de preços e questões em aberto

Embora a transcrição em lote em inglês no Turbo já tenha disponibilidade geral na maioria das Regiões da AWS, a pré-visualização pública de 25 de novembro de 2026 para os recursos multilíngues do Turbo em lote e em streaming foi lançada na região **US East (Ohio)**. Os preços gerais do Amazon Transcribe e a disponibilidade dos recursos constam nas páginas de preços e nas tabelas de idiomas do serviço na AWS [2][5][6].

Em 29 de novembro de 2026, o anúncio da pré-visualização pública da AWS não confirmou uma data de disponibilidade geral (GA) para os recursos em prévia, um cronograma para a expansão do streaming do Turbo para coreano ou outros idiomas, nem medições independentes de precisão por terceiros além das comparações internas da AWS [1][2].

## Perguntas frequentes

### Como o suporte a idiomas difere entre os modos em lote e em streaming na prévia do Amazon Transcribe Turbo?

No lançamento da pré-visualização pública, em 25 de novembro de 2026, o Turbo em lote cobre inglês (já com disponibilidade geral na maioria das Regiões da AWS), além de português, francês, italiano, alemão, espanhol, árabe, chinês, japonês e coreano. A prévia de streaming do Turbo cobre inglês, português, francês, italiano, alemão e espanhol, de modo que o coreano está inicialmente disponível apenas no modo em lote. [2][5]

### Quais melhorias de precisão a AWS relatou para o Amazon Transcribe Turbo?

Em comparação com o modelo de produção anterior, a AWS relatou cerca de 16% menos erros de palavras na transcrição em lote em português, francês, italiano, alemão, espanhol e árabe, cerca de 6% menos erros de caracteres em chinês, japonês e coreano e, no streaming, cerca de 14% menos erros de palavras em inglês e 11% menos nos cinco idiomas europeus. [2]

### Quais novos recursos para agentes de voz o Amazon Transcribe Turbo adiciona ao streaming?

O Turbo adiciona a Detecção Semântica de Turnos (Semantic Turn-Taking), que identifica quando o falante terminou com base no significado e na forma de fala, e não apenas no silêncio, e as Dicas de ASR em Tempo de Execução (Runtime ASR Hints), que permitem que as aplicações injetem vocabulário personalizado inline e contexto por turno. [1][2]

### Onde está disponível a pré-visualização pública do Amazon Transcribe Turbo?

A pré-visualização pública foi lançada em 25 de novembro de 2026 na Região US East (Ohio) da AWS, enquanto a transcrição em lote em inglês no Turbo já tem disponibilidade geral na maioria das Regiões da AWS. [2]

## Frases citáveis

- Em 25 de novembro de 2026, a AWS lançou o Amazon Transcribe Turbo em pré-visualização pública na Região US East (Ohio), para transcrição em lote e em streaming. [1][2]
- A AWS relata que o Amazon Transcribe Turbo em lote reduz os erros de palavras em cerca de 16% em português, francês, italiano, alemão, espanhol e árabe, e os erros de caracteres em cerca de 6% em chinês, japonês e coreano, enquanto o streaming reduz os erros de palavras em cerca de 14% em inglês e 11% em cinco idiomas europeus. [2]
- O streaming do Amazon Transcribe Turbo introduz a Detecção Semântica de Turnos (Semantic Turn-Taking) e as Dicas de ASR em Tempo de Execução (Runtime ASR Hints), com vocabulário personalizado inline, para agentes de voz. [1][2][4]
- O Amazon Transcribe oferece serviços gerenciados de conversão de fala em texto em lote e em streaming em tempo real, com recursos específicos por idioma documentados e cobrança por uso. [3][5][6][7]

## Linha do tempo

- 2026-11-25: A AWS lança o Amazon Transcribe Turbo em pré-visualização pública na US East (Ohio), com melhorias multilíngues em lote e em streaming, Detecção Semântica de Turnos e Dicas de ASR em Tempo de Execução. [1][2]

## Fontes

1. Amazon Transcribe Turbo: more accurate transcripts and natural turn-taking for voice agents, now in public preview. Amazon Web Services (AWS). publicado 2026-11-25. https://aws.amazon.com/about-aws/whats-new/2026/11/transcribe-turbo-preview/ (verificado 2026-11-29; tier 3: official site)
2. Getting Started With Amazon Transcribe Turbo and Voice Agent Features. AWS Builder Center. publicado 2026-11-25. https://builder.aws.com/content/3MbnTQKvOMxTZQbm34D6XV7hv8q/getting-started-with-amazon-transcribe-turbo-and-voice-agent-features (verificado 2026-11-29; tier 3: official site)
3. What is Amazon Transcribe? - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html (verificado 2026-11-29; tier 3: official site)
4. Transcribing streaming audio - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/streaming.html (verificado 2026-11-29; tier 3: official site)
5. Supported languages and language-specific features - Amazon Transcribe. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html (verificado 2026-11-29; tier 3: official site)
6. Amazon Transcribe Pricing. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/pricing/ (verificado 2026-11-29; tier 3: official site)
7. Amazon Transcribe - Speech to Text. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/ (verificado 2026-11-29; tier 3: official site)

## Citar esta página

Mimirwiki. "Amazon Transcribe Turbo." Versão 77001eb5, 2026-11-29. https://mimirwiki.com/pt/wiki/amazon-transcribe-turbo
