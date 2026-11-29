---
title: "Grok"
subtitle: "Família de modelos de inteligência artificial generativa, API para desenvolvedores e conjunto de aplicações agênticas desenvolvido pela xAI (SpaceX Super Intelligence LLC)"
canonical_url: https://mimirwiki.com/pt/wiki/grok
language: pt
page_class: entity
revision_sha256: a3259f16192d69dec4f205e431dde9920e1e0206241440dd632ffd5d8cd22a30
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/grok.md
  txt: https://mimirwiki.com/pt/wiki/grok.txt
  json: https://mimirwiki.com/pt/wiki/grok.json
  jsonld: https://mimirwiki.com/pt/wiki/grok.jsonld
translations:
  en: https://mimirwiki.com/wiki/grok
  ko: https://mimirwiki.com/ko/wiki/grok
  ja: https://mimirwiki.com/ja/wiki/grok
  zh: https://mimirwiki.com/zh/wiki/grok
  es: https://mimirwiki.com/es/wiki/grok
  de: https://mimirwiki.com/de/wiki/grok
  fr: https://mimirwiki.com/fr/wiki/grok
  ru: https://mimirwiki.com/ru/wiki/grok
  it: https://mimirwiki.com/it/wiki/grok
  hi: https://mimirwiki.com/hi/wiki/grok
  ar: https://mimirwiki.com/ar/wiki/grok
---

# Grok

> Desenvolvido pela xAI (SpaceX Super Intelligence LLC), o Grok abrange desde a versão de pesos abertos Grok-1, um modelo de mistura de especialistas (Mixture-of-Experts, MoE) com 314 bilhões de parâmetros e licença Apache 2.0, e o Grok-2 (2024), até o modelo principal de fim de 2026, o Grok 4.7 (`grok-4.7`). Este tem janela de contexto de 500.000 tokens, data de corte de conhecimento em maio de 2026, raciocínio criptografado configurável e preço na API de US$ 2,00 por milhão de tokens de entrada e US$ 6,00 por milhão de tokens de saída. Em 12 de outubro de 2026, a xAI lançou a X Subscription (Free US$ 0, Plus US$ 8, Premium US$ 30, Super US$ 100 e Ultra US$ 200 por mês), que reúne Grok, Grok Bot, agentes de programação do Cursor e X Premium em um único pool compartilhado de uso semanal de IA.

Grok é uma família de modelos de inteligência artificial generativa, APIs para desenvolvedores e aplicações conversacionais e de programação desenvolvidas pela xAI (que em 2026 opera sob a SpaceX Super Intelligence LLC / SpaceXSI) e integradas ao `grok.com`, aos aplicativos móveis, à plataforma social X e ao ambiente de programação Cursor. Ao final de 2026, o modelo principal é o Grok 4.7 (`grok-4.7`), de raciocínio e programação, acompanhado de modelos dedicados de voz, de geração de imagens (Imagine) e de geração de vídeos (Imagine). O Grok é oferecido a desenvolvedores pela Responses API da xAI e a consumidores e equipes pela assinatura unificada X Subscription.

**Também conhecido como:** Grok, xAI, SpaceX Super Intelligence, Grok 4.7, The X Subscription, Grok-1

## Fatos principais

- **Developer & Corporate Entity:** xAI / SpaceX Super Intelligence LLC (SpaceXSI); subscriptions sold by X Subscription Corp. [4]
- **Flagship 2026 Model:** Grok 4.7 (grok-4.7): 500K-token context, May 2026 knowledge cutoff, $2.00 / $6.00 per 1M input/output tokens [2]
- **Multimodal & Agent Suite:** Grok Chat, Grok Build, Grok Bot, Imagine (Image 2.0 & Video 1.5), Voice API (grok-voice-3.0), Grokipedia [3]
- **The X Subscription (Oct 12, 2026):** Unified plan bundling Grok, Grok Bot, Cursor, and X Premium ($0 Free, $8 Plus, $30 Premium, $100 Super, $200 Ultra) [4]
- **Open-Weight Release:** Grok-1 (xai-org/grok-1): 314B-parameter 8-expert MoE (2 active per token), 64 layers, Apache 2.0 license [7]

## Dados básicos

- **Desenvolvedora:** xAI (SpaceX Super Intelligence LLC / SpaceXSI) [4]
- **Modelo principal:** Grok 4.7 (grok-4.7) [1]
- **Janela de contexto:** 500.000 tokens (Grok 4.7); 8.192 tokens (Grok-1 de pesos abertos) [2]
- **Corte de conhecimento:** Maio de 2026 (Grok 4.7) [2]
- **Preço da API do Grok 4.7:** US$ 2,00 / 1 milhão de tokens de entrada; US$ 6,00 / 1 milhão de tokens de saída [1]
- **Preços das APIs de voz e mídia:** STS US$ 0,08/min; TTS US$ 15/1 milhão de caracteres; STT US$ 0,10 a US$ 0,20/hora; imagem a partir de US$ 0,02/imagem; vídeo a partir de US$ 0,02/segundo [1]
- **Níveis de limite de taxa da API:** Tier 0 (US$ 0) a Tier 4 (US$ 5.000+ de gasto cumulativo desde 1º de janeiro de 2026): até 500 RPS e 100 milhões de TPM nos Grok 4.5 a 4.7 [3]
- **Níveis da The X Subscription:** Free (US$ 0), Plus (US$ 8/mês), Premium (US$ 30/mês, 4x), Super (US$ 100/mês, 15x), Ultra (US$ 200/mês, 50x) [6]
- **Plataformas parceiras de nuvem:** API da xAI (api.x.ai/v1), Google Cloud Vertex AI, Microsoft Foundry [1]
- **Licença de pesos abertos:** Apache 2.0 (checkpoint Grok-1 de 314 bilhões de parâmetros em github.com/xai-org/grok-1) [7]

## Evolução do Grok-1 e do Grok-2 até a SpaceX Super Intelligence

O Grok foi criado pela xAI para oferecer raciocínio conversacional, assistência em programação e síntese de informações em tempo real integrada à rede social X.[7][8] Em sua primeira geração, a xAI publicou o checkpoint base de pesos abertos Grok-1 (`github.com/xai-org/grok-1` e `huggingface.co/xai-org/grok-1`) sob licença Apache 2.0, com código de inferência de referência em JAX.[7] O Grok-1 é um modelo de linguagem de mistura de especialistas (Mixture-of-Experts, MoE) com 314 bilhões de parâmetros, 64 camadas de transformadores, 8 especialistas por camada com 2 ativados por token, dimensão de embedding de 6.144, 48 cabeçalhos de atenção de consulta e 8 de chave/valor, codificações posicionais rotatórias (RoPE), vocabulário SentencePiece de 131.072 tokens, fragmentação de ativações, suporte à quantização de 8 bits e comprimento máximo de sequência de 8.192 tokens.[7]

Em agosto de 2024, a xAI lançou o Grok-2. Em 12 de dezembro de 2024, veio uma versão aprimorada (`grok-2-1212` e `grok-2-vision-1212`), que rodava três vezes mais rápido, teve acesso gratuito na plataforma X junto com busca na web em tempo real, citações de fontes em linha, um botão "Grok" na linha do tempo e o gerador de imagens fotorrealistas autorregressivo Aurora, e reduziu o preço da API para US$ 2 por milhão de tokens de entrada e US$ 10 por milhão de tokens de saída.[8]

Em 2026, a documentação para desenvolvedores, os anúncios e o portal de preços da xAI passaram a operar sob a entidade corporativa SpaceX Super Intelligence LLC (com a marca SpaceXSI e os perfis @SpaceXSI e @grok), enquanto as assinaturas individuais e de equipes para consumidores são vendidas exclusivamente pela X Subscription Corp.[1][4][5] O portfólio de produtos foi além do chat e passou a formar uma suíte completa, composta por Grok Chat, Grok Build (programação agêntica), Grok Bot (colegas de equipe de IA autônomos), Grok Imagine (geração de imagens e vídeos), Grok Voice e Grokipedia.[3][4]

## Grok 4.7 e o catálogo de modelos multimodais

Em novembro de 2026, o Grok 4.7 (`grok-4.7`) é o modelo fundacional principal de toda a plataforma Grok e da API da xAI, recomendado para todas as cargas de trabalho de texto, chat e engenharia de software.[1][2] O Grok 4.7 tem janela de contexto de 500.000 tokens, esforço de raciocínio configurável, data de corte de conhecimento em maio de 2026 e preço de tabela de US$ 2,00 por milhão de tokens de entrada e US$ 6,00 por milhão de tokens de saída (redução de 40% no custo de saída em comparação com o preço de US$ 2/US$ 10 do Grok-2).[1][2][8]

Os principais comportamentos técnicos do Grok 4.7 e da linha Grok 4.x na API incluem:[2][3]

- **Conteúdo de raciocínio criptografado**: Na Responses API da xAI (`POST https://api.x.ai/v1/responses`), o `grok-4.7` sempre retorna `reasoning.encrypted_content` em seu payload, mesmo quando o parâmetro `include` da requisição não solicita isso explicitamente.[2]
- **Ordenação flexível de papéis e regras de parâmetros**: Os modelos de chat aceitam qualquer ordem dos papéis `system`, `user` e `assistant` nos contextos de conversa.[2] Para o `grok-4.20` e todos os modelos mais novos, `logprobs` e `top_logprobs` não são suportados e são ignorados silenciosamente se forem enviados.[2]
- **Restrições de entrada visual**: Os modelos Grok com capacidade de imagem aceitam arquivos `jpg`/`jpeg` e `png` de até 20 MiB por imagem, sem limite para o número de imagens por requisição (dentro da janela de contexto de tokens), e aceitam prompts com imagens e texto intercalados em qualquer ordem.[2]
- **Ancoragem explícita em tempo real**: Por padrão, os modelos da API Grok não têm acesso a eventos atuais após sua data de corte de treinamento de maio de 2026, a menos que o chamador habilite ferramentas de busca no servidor (Web Search, X Search, Collections RAG, Code Execution ou Remote MCP Tools).[1][2]

No catálogo mais amplo da API da xAI (detalhado nas especificações de limites de taxa e preços de novembro de 2026), a xAI oferece várias famílias de modelos:[1][2][3]

| Família de modelos / endpoint | Identificadores de modelo ativos | Preço / especificações principais |
| --- | --- | --- |
| Linguagem e raciocínio principais | `grok-4.7` (mais recente), `grok-4.6`, `grok-4.5`, `grok-4.3` | Contexto de 500 mil (`grok-4.7`); US$ 2,00 / 1 milhão de entrada, US$ 6,00 / 1 milhão de saída |
| Agentes especializados e programação | `grok-build-0.1`, `grok-4.20-multi-agent-0309`, `grok-4.20-0309-reasoning`, `grok-4.20-0309-non-reasoning` | Alimenta o Grok Build para programação agêntica, refatoração e fluxos de trabalho multiagente |
| Geração de imagens (Imagine) | `grok-imagine-image-2.0` (Image 2.0), `grok-imagine-image` | Geração em 1K / 2K, edição e edição de múltiplas imagens a partir de US$ 0,02 / imagem |
| Geração de vídeos (Imagine) | `grok-imagine-video-1.5` (Video 1.5), `grok-imagine-video-1.5-lite`, `grok-imagine-video` | 480p / 720p / 1080p (até 15 s em 1080p nos planos Super/Ultra), imagem para vídeo, referência para vídeo, edição e extensão; a partir de US$ 0,02 / s |
| API de voz e áudio | `grok-voice-3.0`, Text to Speech (TTS), Speech to Text (STT) | Speech-to-Speech (STS): US$ 0,08/min; TTS: US$ 15,00/1 milhão de caracteres; STT em lote: US$ 0,10/h; STT em streaming: US$ 0,20/h |

## Arquitetura da API da xAI, integrações em nuvem e níveis de limite de taxa

A plataforma para desenvolvedores da xAI expõe a moderna Responses API (`https://api.x.ai/v1/responses`), uma interface REST compatível com a OpenAI, o pacote nativo `xai_sdk` para Python, baseado em gRPC, e integrações oficiais com o Vercel AI SDK (`@ai-sdk/xai`), o Google Cloud Vertex AI e o Microsoft Foundry.[1][3] Entre os recursos avançados de API para empresas estão Prompt Caching, Context Compaction, Priority Processing, Custom Moderation Controls, Batch API, Deferred Completions, Async Requests, WebSocket Mode, autenticação mTLS, Regional Endpoints e Output Watermarking.[1][3]

Cada equipe da API da xAI está sujeita a limites de taxa por modelo, em duas dimensões: requisições por segundo (RPS) e tokens por minuto (TPM) para modelos de linguagem, ou sessões simultâneas (CST) e RPS para endpoints de voz.[3] O limite de requisições por segundo de uma equipe deriva de seu orçamento por minuto (`RPM / 48`, com mínimo de 2 RPS), para evitar o esgotamento por rajadas em um único segundo.[3] Todos os tokens de prompt (texto, imagem, áudio), tokens de conclusão, tokens de raciocínio e tokens de prompt em cache contam para o limite TPM do modelo.[3] Os níveis de limite de taxa são liberados automaticamente e de forma permanente (nunca rebaixados), com base no gasto cumulativo na API desde 1º de janeiro de 2026:[3]

| Nível de limite de taxa | Limite de gasto cumulativo (desde 1º de janeiro de 2026) | `grok-4.7` / `4.6` / `4.5` (RPS / TPM) | `grok-4.3` / `grok-build-0.1` / `4.20` (RPS / TPM) | `grok-4.20-multi-agent` (RPS / TPM) | `grok-imagine-image-2.0` (RPS) | `grok-imagine-video-1.5` (RPS) | `grok-voice-3.0` (CST) |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Tier 0 | US$ 0 (padrão) | 150 RPS / 50M TPM | 37 RPS / 10M TPM | 9 RPS / 2,5M TPM | 6 RPS | 10 RPS | 10 CST |
| Tier 1 | US$ 50 | 172 RPS / 53M TPM | 50 RPS / 15M TPM | 12 RPS / 3,7M TPM | 12 RPS | 20 RPS | 20 CST |
| Tier 2 | US$ 250 | 208 RPS / 60M TPM | 75 RPS / 25M TPM | 18 RPS / 6,2M TPM | 25 RPS | 39 RPS | 50 CST |
| Tier 3 | US$ 1.000 | 312 RPS / 74M TPM | 125 RPS / 45M TPM | 31 RPS / 11M TPM | 50 RPS | 79 RPS | 100 CST |
| Tier 4 | US$ 5.000 | 500 RPS / 100M TPM | 208 RPS / 85M TPM | 56 RPS / 21M TPM | 100 RPS | 158 RPS | 200 CST |
| Enterprise | Personalizado (via sales@x.ai) | Personalizado | Personalizado | Personalizado | Personalizado | Personalizado | Personalizado |

## A X Subscription: unificação de Grok, Grok Bot, Cursor e X Premium

Em 12 de outubro de 2026, a xAI apresentou a X Subscription, um plano de assinatura global consolidado que reúne quatro produtos sob uma única conta de cobrança e um pool compartilhado de uso semanal de IA: Grok (Chat, Voice, Imagine e Build), Grok Bot (colegas de equipe de IA autônomos), o IDE Cursor e os agentes de programação em nuvem do Cursor (incluindo hospedagem de código pelo Origin e revisões de código com IA pelo Bugbot), além dos benefícios da rede social X Premium.[4][5][6]

Cada plano pago oferece um pool semanalmente renovado de uso de modelos Grok, compartilhado entre os aplicativos web e móveis do Grok, a aba Grok no X, o Grok Bot e o Cursor. Isso proporciona pelo menos o dobro de uso de programação com modelos Grok em comparação com o plano Cursor standalone legado equivalente (e 3 vezes mais uso de programação nos planos Team em relação aos antigos Cursor Teams).[4][5] Assinantes existentes do SuperGrok, do Cursor e do X Premium standalone podem manter opcionalmente seus planos legados ou migrar para a X Subscription, com reembolso proporcional automático pelo tempo não utilizado (exceto assinaturas do Cursor feitas pela Apple App Store, que devem ser canceladas diretamente pela Apple).[4][6]

| Nível do plano | Preço mensal | Preço anual | Pool compartilhado de uso semanal de IA | Principais recursos incluídos no Grok, Cursor e X |
| --- | --- | --- | --- | --- |
| Free | US$ 0 / mês | US$ 0 / ano | Limitado | Acesso diário ao Grok, cota inicial do agente de programação do Cursor, X padrão, 6,00% de APY no X Money e 3% de cashback (com depósito direto) |
| Plus | US$ 8 / mês | US$ 80 / ano (US$ 7/mês) | Base (1x) | Pool compartilhado Grok + Cursor, Grok Chat/Voice/Imagine/Build, acesso à API do Grok, selo de verificação do X Premium, menos anúncios na linha do tempo, ferramentas para criadores (sem Grok Bot; não disponível para Teams) |
| Premium | US$ 30 / mês | US$ 300 / ano (US$ 25/mês) | 4x o Plus | Libera o Grok Bot, os modelos Grok mais recentes, agentes e automações do Cursor na nuvem, hospedagem de código Origin, revisões de código com IA pelo Bugbot, rolagem sem anúncios na maior parte das superfícies do X e 6,00% de APY no X Money (antes, US$ 90/mês combinados para SuperGrok + Cursor Pro + X Premium+) |
| Super | US$ 100 / mês | US$ 1.000 / ano (US$ 84/mês) | 15x o Plus | Tudo do Premium, mais geração de vídeos de 15 segundos em 1080p, respostas ultrarrápidas e acesso prioritário em horários de pico |
| Ultra | US$ 200 / mês | US$ 2.000 / ano (US$ 167/mês) | 50x o Plus | Tudo do Super, com cota semanal de uso de IA 50x o Plus para usuários avançados |
| Teams | US$ 30 a US$ 200 / assento / mês | US$ 300 a US$ 2.000 / assento / ano | 4x a 50x o Plus por assento | Assentos Premium, Super e Ultra combinados livremente, cobrança centralizada, análises de uso, SSO com SAML/OIDC, conformidade SOC 2, marketplace da equipe para regras, skills e plugins internos |

Embora os planos pagos incluam acesso ao console da API do Grok, o consumo direto de tokens da API é cobrado separadamente às tarifas padrão da API e não consome o pool semanal de uso da assinatura.[5] Da mesma forma, modelos de terceiros que não são Grok continuam selecionáveis no Cursor nos planos Premium, Super e Ultra, mas são cobrados separadamente pelos preços de lista da API, por meio de recargas pré-pagas e créditos de Uso Adicional, e não consomem o pool de uso de Grok incluído.[4][5][6]

## Perguntas frequentes

### Quais são as especificações e os preços da API do Grok 4.7?

O Grok 4.7 (`grok-4.7`) é o principal modelo de linguagem, programação e raciocínio da xAI no fim de 2026. Ele oferece janela de contexto de 500.000 tokens, esforço de raciocínio configurável (sempre retornando `reasoning.encrypted_content` na Responses API), data de corte de conhecimento em maio de 2026 e entradas de imagem ilimitadas de até 20 MiB por arquivo JPEG/PNG. O preço padrão da API é US$ 2,00 por milhão de tokens de entrada e US$ 6,00 por milhão de tokens de saída. [2]

### O que está incluído na The X Subscription anunciada em outubro de 2026?

Apresentada em 12 de outubro de 2026, a The X Subscription reúne o Grok (Chat, Voice, geração de imagens e vídeos Imagine e Grok Build), os colegas de equipe de IA Grok Bot, o editor de código Cursor e seus agentes na nuvem (incluindo hospedagem de código Origin e revisões de código com IA pelo Bugbot) e o X Premium em um único plano com pool compartilhado de uso semanal de IA. Os níveis são Free (US$ 0), Plus (US$ 8/mês ou US$ 80/ano), Premium (US$ 30/mês ou US$ 300/ano, com 4x o uso do Plus, substituindo US$ 90/mês em planos separados de SuperGrok, Cursor Pro e X Premium+), Super (US$ 100/mês ou US$ 1.000/ano, com 15x o uso do Plus) e Ultra (US$ 200/mês ou US$ 2.000/ano, com 50x o uso do Plus). [4]

### A The X Subscription cobre modelos de terceiros no Cursor ou cobranças diretas de tokens da API do Grok?

Não. O pool semanal de uso da The X Subscription cobre os modelos Grok usados nos aplicativos do Grok, no X, no Grok Bot (nos planos Premium e superiores) e no Cursor. Modelos de terceiros no Cursor continuam disponíveis nos planos Premium, Super e Ultra, mas são cobrados separadamente pelos preços de lista da API desde o primeiro token, por meio de recargas pré-pagas. Da mesma forma, as chamadas diretas à API do Grok são cobradas separadamente às tarifas padrão por token da API. [6]

### Como funcionam os níveis de limite de taxa da API da xAI?

Os limites de taxa da API da xAI são aplicados por modelo, em requisições por segundo (RPS, calculado como RPM / 48, com mínimo de 2) e tokens por minuto (TPM, contando tokens de prompt, conclusão, raciocínio e em cache). Os níveis são liberados automaticamente e de forma permanente com base no gasto cumulativo desde 1º de janeiro de 2026: Tier 0 (US$ 0), Tier 1 (US$ 50), Tier 2 (US$ 250), Tier 3 (US$ 1.000) e Tier 4 (US$ 5.000). Para Grok 4.5, 4.6 e 4.7, os limites vão de 150 RPS e 50M TPM no Tier 0 até 500 RPS e 100M TPM no Tier 4. [3]

## Frases citáveis

- Em novembro de 2026, o modelo de linguagem principal da xAI é o Grok 4.7 (`grok-4.7`), com janela de contexto de 500.000 tokens, data de corte de conhecimento em maio de 2026, conteúdo de raciocínio criptografado obrigatório na Responses API e preço de US$ 2,00 por milhão de tokens de entrada e US$ 6,00 por milhão de tokens de saída. [1][2]
- O checkpoint de pesos abertos Grok-1 da xAI (xai-org/grok-1) é um modelo de mistura de especialistas (MoE) de 314 bilhões de parâmetros, com licença Apache 2.0, 64 camadas, 8 especialistas por camada (2 utilizados por token), dimensão de embedding de 6.144 e janela de contexto de 8.192 tokens. [7]
- Em 12 de outubro de 2026, a xAI (SpaceX Super Intelligence LLC) lançou a The X Subscription, que combina Grok, Grok Bot, Cursor e X Premium em uma única assinatura com pool compartilhado de uso semanal de IA, em cinco níveis: Free (US$ 0), Plus (US$ 8/mês), Premium (US$ 30/mês, 4x o Plus), Super (US$ 100/mês, 15x o Plus) e Ultra (US$ 200/mês, 50x o Plus). [4][5][6]
- Na API da xAI, os níveis de limite de taxa escalam de forma permanente com base no gasto cumulativo desde 1º de janeiro de 2026, do Tier 0 (padrão de US$ 0: 150 RPS e 50M TPM nos Grok 4.5/4.6/4.7) até o Tier 4 (gasto de US$ 5.000+: 500 RPS e 100M TPM nos Grok 4.5/4.6/4.7). [3]
- A suíte multimodal de API da xAI inclui a Grok Voice API (Speech-to-Speech a US$ 0,08/minuto, TTS a US$ 15,00/1 milhão de caracteres, STT a US$ 0,10/hora em lote e US$ 0,20/hora em streaming), o Imagine Image 2.0 (a partir de US$ 0,02/imagem) e o Imagine Video 1.5 (a partir de US$ 0,02/segundo nas resoluções 480p, 720p e 1080p). [1][2][3]

## Linha do tempo

- 2024-03: A xAI publica o checkpoint Grok-1 de pesos abertos, com 314 bilhões de parâmetros e arquitetura de mistura de especialistas, e o código em JAX sob licença Apache 2.0. [7]
- 2024-12-12: A xAI disponibiliza o Grok-2 mais rápido (grok-2-1212 e grok-2-vision-1212) gratuitamente para todos os usuários do X, lança o gerador de imagens Aurora e reduz o preço da API para US$ 2/US$ 10 por milhão de tokens. [8]
- 2026-05: Data de corte de conhecimento do modelo principal Grok 4.7. [2]
- 2026-10-12: A xAI (SpaceX Super Intelligence LLC) lança a The X Subscription, unificando Grok, Grok Bot, Cursor e X Premium em um único plano e em um pool de uso compartilhado. [4]
- 2026-11-13: A xAI atualiza sua programação de limites de taxa da API, abrangendo Grok 4.7, Grok Build 0.1, Imagine Image 2.0, Imagine Video 1.5 e Grok Voice 3.0. [3]

## Fontes

1. Grok API Documentation Overview | SpaceXSI Docs. xAI (SpaceX Super Intelligence LLC). https://docs.x.ai/overview (verificado 2026-11-23; tier 3: official site)
2. Grok Models & Pricing | SpaceXSI Docs. xAI (SpaceX Super Intelligence LLC). publicado 2026-09-21. https://docs.x.ai/developers/models (verificado 2026-11-23; tier 3: official site)
3. Rate Limits | SpaceXSI Docs. xAI (SpaceX Super Intelligence LLC). publicado 2026-11-13. https://docs.x.ai/developers/rate-limits (verificado 2026-11-23; tier 3: official site)
4. Introducing The X Subscription | SpaceXSI. xAI (SpaceX Super Intelligence LLC). publicado 2026-10-12. https://x.ai/news/x-subscription (verificado 2026-11-23; tier 3: official site)
5. Pricing: Compare Plans | SpaceXSI. xAI (SpaceX Super Intelligence LLC). https://x.ai/pricing (verificado 2026-11-23; tier 3: official site)
6. The X Subscription Pricing | SpaceXSI Docs. xAI (SpaceX Super Intelligence LLC). publicado 2026-10-11. https://docs.x.ai/x-subscription/pricing (verificado 2026-11-23; tier 3: official site)
7. Grok-1 Open Release Repository and Model Specifications (xai-org/grok-1). xAI. https://raw.githubusercontent.com/xai-org/grok-1/main/README.md (verificado 2026-11-23; tier 3: official site)
8. Bringing Grok to Everyone | SpaceXSI. xAI (SpaceX Super Intelligence LLC). publicado 2024-12-12. https://x.ai/news/grok-1212 (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "Grok." Versão a3259f16, 2026-11-23. https://mimirwiki.com/pt/wiki/grok
