---
title: "DeepSeek"
subtitle: "Laboratório chinês de pesquisa em inteligência artificial que desenvolve os modelos fundacionais DeepSeek-V4, DeepSeek-R1 e DeepSeek-V3"
canonical_url: https://mimirwiki.com/pt/wiki/deepseek
language: pt
page_class: entity
revision_sha256: 81a9b3f61108f51efb27787b004d5a970491a4d026d7de414ea835e7244ebb27
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/deepseek.md
  txt: https://mimirwiki.com/pt/wiki/deepseek.txt
  json: https://mimirwiki.com/pt/wiki/deepseek.json
  jsonld: https://mimirwiki.com/pt/wiki/deepseek.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek
  ko: https://mimirwiki.com/ko/wiki/deepseek
  ja: https://mimirwiki.com/ja/wiki/deepseek
  zh: https://mimirwiki.com/zh/wiki/deepseek
  es: https://mimirwiki.com/es/wiki/deepseek
  de: https://mimirwiki.com/de/wiki/deepseek
  fr: https://mimirwiki.com/fr/wiki/deepseek
  ru: https://mimirwiki.com/ru/wiki/deepseek
  it: https://mimirwiki.com/it/wiki/deepseek
  hi: https://mimirwiki.com/hi/wiki/deepseek
  ar: https://mimirwiki.com/ar/wiki/deepseek
---

# DeepSeek

> Em novembro de 2026, a API da DeepSeek oferece dois modelos com contexto de 1 milhão de tokens e saída máxima de 384 mil tokens: deepseek-flash (DeepSeek-V4.1-Flash-1017) e deepseek-v4-pro (DeepSeek-V4-Pro-0813). Os preços fora de pico correspondem à metade dos preços de pico, e as APIs de Busca, Fetch, OCR e voz são cobradas à parte. Desde as 12:00 (horário de Pequim) de 18 de novembro de 2026, as chamadas de ferramentas de busca e de obtenção de páginas web no servidor, feitas durante a chamada a um modelo, não são mais cobradas. Modelos anteriores incluem o DeepSeek-V3 (671 bilhões de parâmetros totais e 37 bilhões ativados) e o modelo de raciocínio DeepSeek-R1.

DeepSeek é uma empresa chinesa de inteligência artificial cujos serviços são prestados pela Hangzhou DeepSeek Artificial Intelligence Co., Ltd., com sede registrada na China. Desenvolve grandes modelos de linguagem baseados nas arquiteturas Atenção Latente Multicabeça (Multi-head Latent Attention, MLA) e DeepSeekMoE, incluindo DeepSeek-V2, DeepSeek-V3, o modelo de raciocínio treinado por aprendizado por reforço DeepSeek-R1 e a série DeepSeek-V4, disponibilizada pela sua API.

**Também conhecido como:** Hangzhou DeepSeek Artificial Intelligence Co., Ltd., 深度求索

## Fatos principais

- **Entidade Jurídica:** Hangzhou DeepSeek Artificial Intelligence Co., Ltd. [7]
- **Modelos Atuais em Produção:** deepseek-flash (DeepSeek-V4.1-Flash-1017) e deepseek-v4-pro (DeepSeek-V4-Pro-0813) (em 2026-11-25) [1]
- **Contexto e Saída Máxima:** Janela de contexto de 1 milhão de tokens; até 384 mil tokens de saída máxima (em 2026-11-25) [1]
- **Marco de Pesos Abertos em Raciocínio:** DeepSeek-R1 (Licença MIT, janeiro de 2025) e DeepSeek-V3 (MoE de 671 bilhões/37 bilhões, dezembro de 2024) [4]

## Dados básicos

- **Nome Oficial:** Hangzhou DeepSeek Artificial Intelligence Co., Ltd. [7]
- **Endereço Registrado:** China [7]
- **Arquiteturas Principais:** Atenção Latente Multicabeça (MLA), DeepSeekMoE, Previsão de Múltiplos Tokens (Multi-Token Prediction, MTP) [5]
- **Modelos Principais da API (nov. 2026):** DeepSeek-V4.1-Flash-1017 (deepseek-flash), DeepSeek-V4-Pro-0813 (deepseek-v4-pro) [1]
- **Contexto e Saída da API:** Contexto de 1 milhão de tokens / saída de 384 mil tokens [1]
- **Limites de Concorrência da API:** 2.500 requisições simultâneas (deepseek-flash); 500 requisições simultâneas (deepseek-v4-pro) [2]
- **APIs Multimodais e de Ferramentas:** API de Busca, API de Fetch, API de análise de arquivos e OCR, Conversão de Fala em Texto (ASR), Conversão de Texto em Fala (TTS) [1]
- **Licença de Código Aberto (R1):** Licença MIT (pesos e código do DeepSeek-R1 e dos modelos destilados) [4]

## Visão Geral da Empresa e Fundamentos Arquiteturais

Os serviços da DeepSeek são prestados pela Hangzhou DeepSeek Artificial Intelligence Co., Ltd. [7]. A empresa publicou relatórios técnicos sobre as arquiteturas de seus modelos e lançou modelos de Mistura de Especialistas (Mixture-of-Experts, MoE) e modelos de raciocínio [4][5][6].

Os modelos da DeepSeek utilizam duas arquiteturas introduzidas no **DeepSeek-V2** (maio de 2024, 236 bilhões de parâmetros totais, com 21 bilhões ativados por token) e adotadas no **DeepSeek-V3** (dezembro de 2024, 671 bilhões de parâmetros totais, com 37 bilhões ativados por token) [5][6]: - **Atenção Latente Multicabeça (MLA)**: comprime o cache de Chave-Valor (Key-Value, KV) em um vetor latente para tornar a inferência mais eficiente [5][6]. - **DeepSeekMoE**: utiliza computação esparsa com especialistas roteados e compartilhados. O DeepSeek-V3 acrescenta uma estratégia sem perda auxiliar para balanceamento de carga e um objetivo de treinamento de Previsão de Múltiplos Tokens (MTP) [5][6]. O DeepSeek-V3 foi pré-treinado com 14,8 trilhões de tokens, usando treinamento de precisão mista em FP8, e seu relatório técnico informa que o treinamento completo exigiu 2,788 milhões de horas de GPU H800 [5].

## DeepSeek-R1 e Aprendizado por Reforço para Raciocínio

O artigo do DeepSeek-R1, submetido ao arXiv em 22 de janeiro de 2025, descreve o **DeepSeek-R1** e o **DeepSeek-R1-Zero** e relata que a capacidade de raciocínio de grandes modelos de linguagem pode ser estimulada por aprendizado por reforço (RL) puro, sem trajetórias de raciocínio rotuladas por humanos, e que comportamentos como autorreflexão e verificação surgiram durante o treinamento [4].

O `DeepSeek-R1-Zero` foi treinado com Otimização de Política Relativa por Grupo (Group Relative Policy Optimization, GRPO), sem uma fase de ajuste fino supervisionado antes do RL. Como apresentava baixa legibilidade e mistura de idiomas, o `DeepSeek-R1` usou um pipeline em múltiplas etapas, com dados de cadeia de pensamento de partida a frio (cold-start), amostragem por rejeição, RL e ajuste fino supervisionado [4]. O artigo relata desempenho equivalente ao do OpenAI-o1-1217 em tarefas de matemática, e que o OpenAI-o1-1217 supera o DeepSeek-R1 em tarefas de programação voltadas à engenharia [4]. A DeepSeek também disponibilizou publicamente seis modelos destilados, de 1,5 bilhão a 70 bilhões de parâmetros, baseados em modelos Qwen e Llama [4].

## Série DeepSeek-V4, Preços e Plataforma para Desenvolvedores (2026)

A API da DeepSeek (`api.deepseek.com`) incluiu o DeepSeek-V4-Pro e o DeepSeek-V4-Flash em 24 de abril de 2026 [3]. Em novembro de 2026, a página de preços lista dois modelos, cada um com **contexto de 1 milhão de tokens** e **saída máxima de 384 mil tokens** [1]:

| Nome do modelo | Versão do modelo | Entrada, acerto de cache (pico / fora de pico) | Entrada, falha de cache (pico / fora de pico) | Saída (pico / fora de pico) | Limite de concorrência |
| --- | --- | --- | --- | --- | --- |
| `deepseek-flash` | `DeepSeek-V4.1-Flash-1017` | US$ 0,006 / US$ 0,003 | US$ 0,30 / US$ 0,15 | US$ 1,20 / US$ 0,60 | 2.500 |
| `deepseek-v4-pro` | `DeepSeek-V4-Pro-0813` | US$ 0,044 / US$ 0,022 | US$ 1,32 / US$ 0,66 | US$ 3,96 / US$ 1,98 | 500 |

Os preços são por 1 milhão de tokens [1][2]. As tarifas fora de pico correspondem à metade das tarifas de pico. Os horários de pico são 01:00-04:00 e 06:00-10:00 UTC, de segunda a sexta-feira, exceto feriados públicos chineses [1]. Ambos os modelos oferecem modos com e sem raciocínio, saída em JSON, chamadas de ferramentas, a Responses API e uma API no formato da Anthropic. O suporte a visão está disponível no `deepseek-flash`, e não no `deepseek-v4-pro` [1]. Os nomes de modelo legados `deepseek-v4-flash` e `deepseek-v4-flash-vision-exp` são atendidos pelo DeepSeek-V4.1-Flash-1017 [1].

Segundo o registro de alterações, a versão GA do DeepSeek-V4-Pro foi disponibilizada em 13 de agosto de 2026, o DeepSeek-V4.1-Flash foi lançado em 10 de setembro de 2026 e foi atualizado para o DeepSeek-V4.1-Flash-1017 em 17 de outubro de 2026 [3].

## Busca Integrada na Web, APIs Utilitárias e Governança de Taxas

Em 13 de novembro de 2026, a DeepSeek abriu para desenvolvedores a busca na web, a entrada de arquivos, a leitura de URLs e recursos de segurança de modelo para o modelo `deepseek-flash` nas APIs Messages, Responses e Chat Completions, e ofereceu Search e Fetch, OCR, ASR e TTS como APIs independentes [3]. A página de preços lista os seguintes valores [1]: - **API de Busca (texto)**: US$ 0,75 por 1.000 requisições bem-sucedidas [1]. - **API de Fetch**: US$ 0,75 por 1.000 requisições bem-sucedidas [1]. - **Análise de arquivos e API de OCR**: US$ 0,225 por 1.000 páginas [1]. - **Conversão de Fala em Texto (ASR)**: preço de lista de US$ 0,116 por hora de áudio, preço promocional por tempo limitado de US$ 0,058 [1]. - **Conversão de Texto em Fala (TTS)**: preço de lista de US$ 0,45 por 10.000 caracteres, preço promocional por tempo limitado de US$ 0,225 [1].

A partir das 12:00 de 18 de novembro de 2026 (horário de Pequim, UTC+8), as chamadas de ferramentas de busca e de obtenção de páginas web no servidor, acionadas durante a chamada a um modelo, não são mais cobradas. Os resultados retornados são adicionados ao contexto do modelo e cobrados como uso de tokens do modelo [1].

Os limites de concorrência são calculados no nível da conta: 2.500 para `deepseek-flash` e 500 para `deepseek-v4-pro`. Requisições acima do limite recebem o código de erro HTTP 429 [2]. Os desenvolvedores podem passar o parâmetro `user_id`, que a DeepSeek usa para isolamento de segurança de conteúdo, isolamento de KVCache e isolamento de escalonamento. Para usuários regulares da API, todos os valores de `user_id` são somados para o limite de concorrência. Para contas com cotas de concorrência ampliadas, cada `user_id` também está limitado a 2.500 para `deepseek-flash` e 500 para `deepseek-v4-pro` [2].

## Governança de Dados e Política de Privacidade

De acordo com a Política de Privacidade da DeepSeek (última atualização em 10 de fevereiro de 2026), os serviços são prestados e controlados pela Hangzhou DeepSeek Artificial Intelligence Co., Ltd., com sede registrada na China [7]. A política afirma que a DeepSeek coleta, processa e armazena dados pessoais na **República Popular da China** [7]. Ela prevê o direito de optar por não permitir o uso de dados pessoais para treinar seus modelos ou otimizar suas tecnologias [7]. A política não abrange dados pessoais coletados de usuários finais de aplicativos que desenvolvedores criam sobre a plataforma aberta da DeepSeek; ela diz que o desenvolvedor que opera o aplicativo é o controlador desses dados [7]. A DeepSeek também disponibilizou publicamente modelos DeepSeek-R1 destilados [4].

## Perguntas frequentes

### Quais são os principais modelos de API da DeepSeek em novembro de 2026?

A API da DeepSeek lista dois modelos: deepseek-flash (versão DeepSeek-V4.1-Flash-1017) e deepseek-v4-pro (versão DeepSeek-V4-Pro-0813). Ambos têm contexto de 1 milhão de tokens e saída máxima de 384 mil tokens. [1][3]

### Como funcionam os preços de pico e fora de pico da API da DeepSeek?

As tarifas fora de pico correspondem à metade das tarifas de pico. Os horários de pico são 01:00-04:00 e 06:00-10:00 UTC, de segunda a sexta-feira, exceto feriados públicos chineses; todos os demais horários são fora de pico. Por exemplo, a entrada do deepseek-flash com falha de cache custa US$ 0,30 por 1 milhão de tokens no pico e US$ 0,15 fora de pico, e a saída custa US$ 1,20 no pico e US$ 0,60 fora de pico. [1]

### Como funcionam os limites de taxa da API da DeepSeek e os controles de concorrência por user_id?

Os limites de concorrência são calculados no nível da conta: 2.500 para deepseek-flash e 500 para deepseek-v4-pro. Requisições acima do limite recebem o código de erro HTTP 429. Para usuários regulares da API, todos os valores de user_id são somados para o limite. Para contas com cotas de concorrência ampliadas, cada user_id também está limitado a 2.500 para deepseek-flash e 500 para deepseek-v4-pro. [2]

### Quais inovações arquiteturais tornaram o DeepSeek-V3 e o DeepSeek-R1 notáveis?

O DeepSeek-V3 (671 bilhões de parâmetros totais, 37 bilhões ativos por token) combinou a Atenção Latente Multicabeça (MLA), para cache KV de baixo uso de memória, com um roteador DeepSeekMoE sem perda auxiliar e treinamento em FP8. O DeepSeek-R1 aplicou, em seguida, aprendizado por reforço puro em larga escala (GRPO) e treinamento em múltiplas etapas com partida a frio (cold-start), alcançando desempenho de raciocínio de fronteira sob a Licença MIT aberta. [4][5]

### Onde a DeepSeek armazena os dados enviados ao seu aplicativo web hospedado e à API?

A Política de Privacidade da DeepSeek afirma que a empresa coleta, processa e armazena dados pessoais na República Popular da China, e que os serviços são prestados e controlados pela Hangzhou DeepSeek Artificial Intelligence Co., Ltd. A política não abrange usuários finais de aplicativos que desenvolvedores criam sobre a plataforma aberta da DeepSeek. [4][7]

## Frases citáveis

- Os endpoints de produção da API da DeepSeek, deepseek-flash (DeepSeek-V4.1-Flash-1017) e deepseek-v4-pro (DeepSeek-V4-Pro-0813), oferecem janela de contexto de 1 milhão de tokens e até 384 mil tokens de saída. [1][3]
- As tarifas fora de pico da API da DeepSeek correspondem à metade das tarifas de pico; os horários de pico são 01:00-04:00 e 06:00-10:00 UTC, de segunda a sexta-feira, exceto feriados públicos chineses. [1]
- Os limites de concorrência da API da DeepSeek no nível da conta são 2.500 para deepseek-flash e 500 para deepseek-v4-pro; para contas com cotas ampliadas, os mesmos limites também se aplicam a cada user_id. [2]
- Desde as 12:00 de 18 de novembro de 2026 (horário de Pequim), as chamadas de ferramentas de busca e de obtenção de páginas web no servidor, acionadas durante a chamada a um modelo da DeepSeek, não são mais cobradas; os resultados retornados são cobrados como uso de tokens do modelo. [1]
- O DeepSeek-V3 é um modelo de Mistura de Especialistas com 671 bilhões de parâmetros, com 37 bilhões ativos por token, treinado com 14,8 trilhões de tokens, e o DeepSeek-R1 foi lançado sob a Licença MIT em janeiro de 2025. [4][5]

## Linha do tempo

- 2024-05: A DeepSeek publica o relatório técnico do DeepSeek-V2, que introduz a Atenção Latente Multicabeça (MLA) e uma arquitetura MoE de 236 bilhões/21 bilhões de parâmetros. [6]
- 2024-12: A DeepSeek lança o DeepSeek-V3, um modelo MoE de 671 bilhões de parâmetros (37 bilhões ativos), pré-treinado com 14,8 trilhões de tokens em precisão FP8. [5]
- 2025-01: A DeepSeek lança o DeepSeek-R1, o DeepSeek-R1-Zero e seis modelos de raciocínio destilados sob a Licença MIT de código aberto. [4]
- 2026-08-13: A versão GA do DeepSeek-V4-Pro é disponibilizada no aplicativo, na web e na API sob o nome de modelo deepseek-v4-pro. [1][3]
- 2026-10-17: O DeepSeek V4.1 Flash é atualizado para o DeepSeek-V4.1-Flash-1017, servido sob o nome de modelo deepseek-flash. [1][3]
- 2026-11-18: A partir das 12:00 (horário de Pequim), as chamadas de ferramentas de busca e de obtenção de páginas web no servidor, acionadas durante a chamada a um modelo, deixam de ser cobradas. [1]

## Fontes

1. DeepSeek API Models & Pricing (deepseek-flash, deepseek-v4-pro, Search, Fetch, OCR, Speech). DeepSeek Platform Documentation. https://api-docs.deepseek.com/quick_start/pricing (verificado 2026-11-25; tier 3: official site)
2. DeepSeek API Rate Limits and Concurrency Controls (user_id Isolation). DeepSeek Platform Documentation. https://api-docs.deepseek.com/quick_start/rate_limit (verificado 2026-11-25; tier 3: official site)
3. DeepSeek API Change Log and Release Notes (2025-2026). DeepSeek Platform Documentation. publicado 2026-11-13. https://api-docs.deepseek.com/updates (verificado 2026-11-25; tier 3: official site)
4. DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning (arXiv:2501.12948). DeepSeek-AI / arXiv. publicado 2025-01-22. https://arxiv.org/abs/2501.12948 (verificado 2026-11-23; tier 2: academic or news)
5. DeepSeek-V3 Technical Report (arXiv:2412.19437). DeepSeek-AI / arXiv. publicado 2024-12-27. https://arxiv.org/abs/2412.19437 (verificado 2026-11-23; tier 2: academic or news)
6. DeepSeek-V2: A Strong, Economical, and Efficient Mixture-of-Experts Language Model (arXiv:2405.04434). DeepSeek-AI / arXiv. publicado 2024-05-07. https://arxiv.org/abs/2405.04434 (verificado 2026-11-23; tier 2: academic or news)
7. DeepSeek Privacy Policy. Hangzhou DeepSeek Artificial Intelligence Co., Ltd.. https://cdn.deepseek.com/policies/en-US/deepseek-privacy-policy.html (verificado 2026-11-25; tier 3: official site)

## Citar esta página

Mimirwiki. "DeepSeek." Versão 81a9b3f6, 2026-11-25. https://mimirwiki.com/pt/wiki/deepseek
