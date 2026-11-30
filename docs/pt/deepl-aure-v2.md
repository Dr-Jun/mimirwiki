---
title: "DeepL Aure v2"
subtitle: "Modelo de tradução de fala para fala de ponta a ponta, em tempo real, que equipa o DeepL Voice em seis idiomas no lançamento"
canonical_url: https://mimirwiki.com/pt/wiki/deepl-aure-v2
language: pt
page_class: entity
revision_sha256: a4f7fe8b8461f0ff8b77b7312dded58db5ca867e7f2a907a73ed88c221162afa
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/deepl-aure-v2.md
  txt: https://mimirwiki.com/pt/wiki/deepl-aure-v2.txt
  json: https://mimirwiki.com/pt/wiki/deepl-aure-v2.json
  jsonld: https://mimirwiki.com/pt/wiki/deepl-aure-v2.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepl-aure-v2
  ko: https://mimirwiki.com/ko/wiki/deepl-aure-v2
  ja: https://mimirwiki.com/ja/wiki/deepl-aure-v2
  zh: https://mimirwiki.com/zh/wiki/deepl-aure-v2
  es: https://mimirwiki.com/es/wiki/deepl-aure-v2
  de: https://mimirwiki.com/de/wiki/deepl-aure-v2
  fr: https://mimirwiki.com/fr/wiki/deepl-aure-v2
  ru: https://mimirwiki.com/ru/wiki/deepl-aure-v2
  it: https://mimirwiki.com/it/wiki/deepl-aure-v2
  hi: https://mimirwiki.com/hi/wiki/deepl-aure-v2
  ar: https://mimirwiki.com/ar/wiki/deepl-aure-v2
---

# DeepL Aure v2

> O Aure v2 substitui as três etapas tradicionais de transcrição, tradução de texto e síntese de fala por um único modelo de tradução direta de fala para fala. Treinado com aprendizado por reforço, o modelo decide quando há contexto suficiente para começar a falar. Lançado em 26 de novembro de 2026 para inglês, alemão, francês, espanhol, japonês e coreano, é ativado automaticamente no DeepL Voice for Online Meetings, no DeepL Voice for In-Person Conversations e na API do DeepL Voice.

DeepL Aure v2 é um modelo de tradução de fala para fala de ponta a ponta, em tempo real, lançado pela DeepL em 26 de novembro de 2026, no Unmute Summit, em Tóquio, para equipar os produtos DeepL Voice e a API de voz da DeepL.

**Também conhecido como:** Aure v2, DeepL Voice Aure v2

## Fatos principais

- **Data de lançamento:** 26 de novembro de 2026 (Unmute Summit, Tóquio) (em 2026-11-30) [1]
- **Idiomas no lançamento (Aure v2):** 6 idiomas: inglês, alemão, francês, espanhol, japonês e coreano (tanto na entrada quanto na saída) (em 2026-11-30) [1]
- **Arquitetura:** Modelo de fala para fala de ponta a ponta, em uma única etapa, aprimorado com aprendizado por reforço (em 2026-11-30) [1]
- **Atraso em teste interno:** Atraso mediano 50% menor que o do Aure (mediana de 3,3 s por palavra no teste da DeepL de novembro de 2026) (em 2026-11-30) [3]

## Dados básicos

- **Desenvolvedora:** DeepL SE (fundada em 2017, com Jarek Kutylowski como CEO e Sebastian Enderlein como CTO) [1]
- **Data de lançamento:** 26 de novembro de 2026 (após o lançamento do Aure v1 em 11 de novembro de 2026) [1]
- **Tipo de modelo:** Modelo de tradução de fala para fala de ponta a ponta, em tempo real [1]
- **Idiomas compatíveis com o Aure v2:** Inglês, alemão, francês, espanhol, japonês e coreano (é necessário selecionar explicitamente o idioma de entrada) [3]
- **Produtos compatíveis:** DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations e API do DeepL Voice [1]
- **Segurança empresarial:** ISO 27001, SOC 2 Tipo II e RGPD (GDPR). Os dados das sessões são processados temporariamente em memória e não são usados para treinar modelos. [1]

## Arquitetura de ponta a ponta e otimização do tempo de resposta do DeepL Aure v2

A DeepL apresentou o **DeepL Aure v2** em **26 de novembro de 2026**, na primeira edição do Unmute Summit, em Tóquio. O modelo dá continuidade ao **Aure**, modelo de voz original apresentado em **11 de novembro de 2026** [1][2]. A versão de 11 de novembro do Aure priorizava a adaptação contínua da fala traduzida ao tom, à emoção, à ênfase e ao ritmo de quem fala, dispensando uma amostra fixa de voz. O Aure v2 substitui o encadeamento convencional de três etapas (transcrição da fala em texto, tradução do texto e síntese de fala a partir do texto) por uma única arquitetura de **fala para fala de ponta a ponta** [1][2].

A tradução simultânea exige determinar quando se dispõe de contexto gramatical suficiente, sobretudo em idiomas em que o verbo pode vir no fim da oração, como o alemão e o japonês. Por isso, a DeepL treinou o Aure v2 com **aprendizado por reforço**, recompensando traduções que combinam precisão e rapidez para começar [1]. Segundo a DeepL, isso permite ao Aure v2 preservar a identidade vocal e a expressividade, ao mesmo tempo que reduz em **50%** o atraso mediano da tradução em relação ao Aure [1][3].

## Idiomas do DeepL Aure v2 no lançamento e cobertura da plataforma DeepL Voice

A DeepL distingue a cobertura de idiomas do **Aure v2**, do **Aure (v1)** e da plataforma **DeepL Voice** como um todo [3][4]: - **Aure v2 (6 idiomas no lançamento)**: oferece suporte a **inglês, alemão, francês, espanhol, japonês e coreano** [1][3]. Tanto o idioma da fala original quanto o da tradução ouvida devem estar entre esses seis. É preciso selecionar explicitamente o idioma da fala original, pois o Aure v2 ainda não oferece detecção automática de idioma [3]. - **Aure (v1, 8 idiomas de saída)**: traduz para inglês, alemão, espanhol, francês, italiano, japonês, português e coreano a partir de qualquer idioma falado compatível com o DeepL Voice [2][3]. - **Plataforma DeepL Voice**: oferece tradução de voz para voz em 30 idiomas e legendas ao vivo em mais de 40 idiomas no Microsoft Teams, no Zoom Meetings, no Google Meet, nos aplicativos para conversas presenciais em iOS, Android e na web, e na **API do DeepL Voice**, baseada em WebSocket. A API oferece transmissão em fluxo contínuo em JSON ou MessagePack, suporte a termos falados e glossários em tempo real. Pares de idiomas incompatíveis são encaminhados automaticamente para modelos de voz anteriores da DeepL [3][4][5][6].

Para os pares de idiomas compatíveis, o Aure v2 é ativado automaticamente no DeepL Voice for Online Meetings, no DeepL Voice for In-Person Conversations e na API do DeepL Voice, sem configuração adicional [1][3].

## Testes internos do DeepL Aure v2, controles de privacidade e uso

Em **um estudo interno da DeepL** realizado em novembro de 2026, a empresa usou **gravações de fala real de 1 minuto em 10 pares de idiomas**, com transcrições validadas por pessoas. Os testes foram realizados por meio de **APIs públicas, sem a sobrecarga de processamento dos aplicativos**. A DeepL relatou que o Aure v2 reduziu o atraso mediano da tradução em **50%** em relação ao Aure: metade das palavras traduzidas era ouvida em até **3,3 segundos**, e o atraso aumentava **0,1 segundo** ao longo de um minuto contínuo. Segundo a empresa, o modelo também superou seis sistemas concorrentes avaliados pela métrica interna TQE e cometeu **32% menos erros de tradução no par inglês-japonês** que o Google Gemini 3.5 Live Translate [1][3]. A DeepL ressalta que os resultados podem diferir em conversas ao vivo [1][3].

A DeepL informou que o uso total do DeepL Voice cresceu mais de **oito vezes em relação ao mesmo período do ano anterior** no terceiro trimestre de 2026. O volume de minutos de reuniões traduzidos passou a cerca de sete vezes o do mesmo período do ano anterior, com mais de sete vezes no Japão e cinco vezes na Coreia do Sul [1]. Quanto à privacidade empresarial, a DeepL afirma que os dados de voz, as transcrições e as traduções são processados temporariamente em memória, apagados ao término das sessões conforme as configurações de retenção, criptografados em trânsito e excluídos do treinamento dos modelos da empresa. A DeepL conta com as certificações **ISO 27001** e **SOC 2 Tipo II** [1][3][4].

## Escopo da avaliação do DeepL Aure v2 e informações ainda não confirmadas

Todas as comparações atualmente disponíveis sobre a latência e a taxa de erros do Aure v2 vêm do teste da própria DeepL, realizado em novembro de 2026 com APIs públicas e gravações de um minuto, sem a sobrecarga de processamento dos aplicativos usados pelo público final [1][3]. Até **30 de novembro de 2026**, não haviam sido publicadas medições independentes de latência e precisão em conversas em coreano em tempo real, medições completas de ponta a ponta da sobrecarga dos aplicativos de reunião, nem datas exatas para a inclusão de novos idiomas ou da detecção automática de idioma no Aure v2 [1][3].

## Perguntas frequentes

### Quais idiomas o DeepL Aure v2 oferece no lançamento?

No lançamento, em 26 de novembro de 2026, o DeepL Aure v2 oferece suporte a seis idiomas: inglês, alemão, francês, espanhol, japonês e coreano. Tanto o idioma da fala original quanto o da tradução devem estar entre esses seis, e o idioma de entrada precisa ser selecionado explicitamente. [1][3]

### Como a cobertura de idiomas do DeepL Aure v2 se compara à do DeepL Voice?

O DeepL Voice oferece tradução de voz para voz em 30 idiomas e legendas ao vivo em mais de 40. O Aure v2 é usado nos pares formados pelos seis idiomas com os quais é compatível. Os demais pares usam automaticamente o Aure, que oferece oito idiomas de saída, ou modelos de voz anteriores da DeepL. [3][4]

### Quais produtos incluem o DeepL Aure v2?

O DeepL Aure v2 é ativado automaticamente, sem configuração adicional, no DeepL Voice for Online Meetings (Microsoft Teams, Zoom e Google Meet), no DeepL Voice for In-Person Conversations (iOS, Android e web) e na API do DeepL Voice, baseada em WebSocket. [1][4][5][6]

### A DeepL armazena perfis vocais dos usuários ou usa o áudio de reuniões para treinar modelos?

Não. A DeepL afirma que o Aure e o Aure v2 reproduzem a voz de quem fala de forma dinâmica, em memória, durante a sessão ao vivo, sem salvar um perfil vocal permanente. Segundo a empresa, os dados da sessão são apagados ao fim das chamadas, e os áudios e as transcrições de clientes empresariais não são usados para treinar os modelos. [1][3][4]

## Frases citáveis

- A DeepL lançou o Aure v2 em 26 de novembro de 2026, no Unmute Summit, em Tóquio, como um modelo de tradução direta de fala para fala de ponta a ponta, treinado com aprendizado por reforço. [1]
- No lançamento, o DeepL Aure v2 oferece suporte a seis idiomas (inglês, alemão, francês, espanhol, japonês e coreano) tanto na entrada quanto na saída, com seleção explícita do idioma de entrada. [1][3]
- No teste interno da DeepL de novembro de 2026, realizado via API com gravações de um minuto em 10 pares de idiomas, o Aure v2 reduziu o atraso mediano da tradução em 50% em relação ao Aure, para 3,3 segundos, e apresentou 32% menos erros no par inglês-japonês que o Google Gemini 3.5 Live Translate. [1][3]
- O Aure v2 é ativado automaticamente para os idiomas compatíveis no DeepL Voice for Online Meetings, no DeepL Voice for In-Person Conversations e na API do DeepL Voice, baseada em WebSocket. [1][6]

## Linha do tempo

- 2026-11-11: A DeepL apresenta o Aure, um modelo de tradução por inteligência artificial que preserva a expressividade da voz e oferece inicialmente oito idiomas de saída, entre eles o coreano. [2]
- 2026-11-26: A DeepL lança o Aure v2 no Unmute Summit, em Tóquio, com arquitetura de fala para fala de ponta a ponta em seis idiomas. [1]

## Fontes

1. DeepL introduces Aure v2, its fastest Voice AI translation model. DeepL. publicado 2026-11-26. https://www.deepl.com/en/press-release/aure-v2 (verificado 2026-11-30; tier 3: official site)
2. DeepL unveils Aure, its most lifelike Voice AI translation model yet. DeepL. publicado 2026-11-11. https://www.deepl.com/en/press-release/aure-voice-ai-model (verificado 2026-11-30; tier 3: official site)
3. Aure and Aure v2: The new standard for speed and accuracy. DeepL. https://www.deepl.com/en/products/voice/aure (verificado 2026-11-30; tier 3: official site)
4. DeepL Voice for Online Meetings. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-meetings (verificado 2026-11-30; tier 3: official site)
5. DeepL Voice for In-Person Conversations. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-conversations (verificado 2026-11-30; tier 3: official site)
6. DeepL Voice API - DeepL Documentation. DeepL. https://developers.deepl.com/docs/voice/overview (verificado 2026-11-30; tier 3: official site)

## Citar esta página

Mimirwiki. "DeepL Aure v2." Versão a4f7fe8b, 2026-11-30. https://mimirwiki.com/pt/wiki/deepl-aure-v2
