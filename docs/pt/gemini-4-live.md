---
title: "Gemini 4 Live"
subtitle: "Modelo de IA multimodal e de voz em tempo real do Google DeepMind"
canonical_url: https://mimirwiki.com/pt/wiki/gemini-4-live
language: pt
page_class: entity
revision_sha256: 791ae23eecbe76b56763796d42f474dc761aaea164ab0cacfacb32afcb834956
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/gemini-4-live.md
  txt: https://mimirwiki.com/pt/wiki/gemini-4-live.txt
  json: https://mimirwiki.com/pt/wiki/gemini-4-live.json
  jsonld: https://mimirwiki.com/pt/wiki/gemini-4-live.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-4-live
  ko: https://mimirwiki.com/ko/wiki/gemini-4-live
  ja: https://mimirwiki.com/ja/wiki/gemini-4-live
  zh: https://mimirwiki.com/zh/wiki/gemini-4-live
  es: https://mimirwiki.com/es/wiki/gemini-4-live
  de: https://mimirwiki.com/de/wiki/gemini-4-live
  fr: https://mimirwiki.com/fr/wiki/gemini-4-live
  ru: https://mimirwiki.com/ru/wiki/gemini-4-live
  it: https://mimirwiki.com/it/wiki/gemini-4-live
  hi: https://mimirwiki.com/hi/wiki/gemini-4-live
  ar: https://mimirwiki.com/ar/wiki/gemini-4-live
---

# Gemini 4 Live

> O Gemini 4 Live é o modelo de IA conversacional multimodal e de voz em tempo real do Google DeepMind, lançado em 2 de dezembro de 2026 junto com o Gemini 4 Live Translate, um modelo distinto. O Google informa um tempo de 0,39 segundo até o primeiro áudio, níveis de raciocínio ajustáveis, análise proativa de vídeo e mais de 2.000 vozes predefinidas. A distribuição abrange o Google AI Studio, a API Gemini Live, o aplicativo Gemini, o Search Live e o Antigravity.

O Gemini 4 Live é um modelo de IA conversacional multimodal e de voz em tempo real, anunciado pelo Google e pelo Google DeepMind em 2 de dezembro de 2026 como parte da família Gemini 4 Audio. Anunciado junto com o Gemini 4 Live Translate, um modelo distinto de tradução de fala para fala, o Gemini 4 Live processa fluxos de áudio, imagens, vídeo e texto para gerar respostas faladas com baixa latência. Segundo o Google, o Gemini 4 Live reduz o tempo até o primeiro áudio para 0,39 segundo, com velocidade mais de três vezes superior à do Gemini 3.8 Live, e acrescenta níveis de raciocínio ajustáveis, vídeo proativo e mais de 2.000 vozes predefinidas para desenvolvedores. Ambos os modelos incorporam marcas-d'água imperceptíveis SynthID ao áudio gerado e estão sendo disponibilizados gradualmente em produtos para consumidores e em versões preliminares de APIs para desenvolvedores.

**Também conhecido como:** Gemini 4 Audio, Gemini 4 Live Translate, gemini-4-live

## Fatos principais

- **Data do anúncio:** 2026-12-02 [1]
- **Tempo até o primeiro áudio:** 0,39 segundo (teste de desempenho do Google) (em 2026-12-03) [1]
- **Janela de contexto:** Até 128 mil tokens de entrada e 64 mil de saída (em 2026-12-03) [2]
- **Pontuação no Tau Voice v2:** 79,6% no nível alto de raciocínio (ante 65,1%) (em 2026-12-03) [1]
- **Vozes predefinidas para desenvolvedores:** Mais de 2.000 vozes (em 2026-12-03) [1]

## Dados básicos

- **Desenvolvedor:** Google DeepMind [2]
- **Família de modelos:** Gemini 4 Audio (Live e Live Translate) [2]
- **Modelos de base:** Gemini 3 Pro com extensões do Gemini 4 Hydrogen [2]
- **Modalidades de entrada em tempo real:** Áudio, imagens, vídeo e texto [2]
- **Modalidades de saída:** Áudio e texto (áudio com marca-d'água SynthID) (em 2026-12-03) [1]
- **Transporte da API:** WebSocket com estado (WSS), áudio PCM a 16 kHz na entrada e 24 kHz na saída [3]
- **Data de corte do conhecimento:** Janeiro de 2025 [2]
- **Modelo complementar:** Gemini 4 Live Translate (mais de 70 idiomas, entrada apenas de áudio) [2]
- **Distribuição:** Aplicativo Gemini, Search Live, Antigravity, AI Studio e API Gemini Live (em 2026-12-03) [2]

## Visão geral e arquitetura do Gemini 4 Live

O Gemini 4 Live é o modelo de áudio conversacional em tempo real do Google DeepMind na linha [Google Gemini](https://mimirwiki.com/pt/wiki/google-gemini). A ficha técnica **Gemini 4 Audio** reúne esse modelo e o modelo complementar de tradução Gemini 4 Live Translate.[1][2] Anunciado em 2 de dezembro de 2026, o Gemini 4 Live sucede o Gemini 3.8 Live, enquanto o Gemini 4 Live Translate sucede o Gemini 3.5 Live Translate.[1]

Segundo a ficha técnica do Google DeepMind, os modelos Gemini 4 Audio baseiam-se principalmente no Gemini 3 Pro, com recursos adicionais do Gemini 4 Hydrogen, e têm janeiro de 2025 como data de corte do conhecimento.[2] O Gemini 4 Live aceita áudio, imagens, vídeo e texto em uma janela de contexto de até 128 mil tokens e gera saídas de áudio e texto de até 64 mil tokens.[2] Na API Gemini Live, as sessões usam uma conexão WebSocket com estado (`WSS`) que aceita áudio PCM bruto de 16 bits em ordem little-endian a 16 kHz, imagens JPEG a até um quadro por segundo e texto. A conexão retorna áudio PCM bruto de 16 bits em ordem little-endian a 24 kHz.[3]

## Latência, raciocínio, vozes e vídeo proativo no Gemini 4 Live

O Gemini 4 Live foi desenvolvido para reduzir o tempo de espera até o início da resposta em conversas faladas. No anúncio de 2 de dezembro de 2026, o Google informou que o modelo reduz o tempo até o primeiro áudio para 0,39 segundo, ante mais de um segundo no Gemini 3.8 Live.[1] Na avaliação do Google, os 0,39 segundo correspondem à espera até o início da fala. A medição exclui o restante da resposta e não garante a mesma latência de ponta a ponta em qualquer rede ou dispositivo.[1][5]

Os desenvolvedores podem ajustar o nível de raciocínio do Gemini 4 Live para manter a rapidez nas interações simples e aplicar um raciocínio mais aprofundado a solicitações com várias etapas.[1][7] Quando precisa acionar ferramentas em segundo plano, o modelo pode responder de imediato ao interlocutor e continuar a conversa enquanto executa as ferramentas em paralelo.[1] Com o nível de raciocínio configurado como alto, o Gemini 4 Live obteve 79,6% no teste Tau Voice v2, ante 65,1% do Gemini 3.8 Live, segundo o Google.[1]

Para personalização de voz, o Google adicionou mais de 2.000 vozes expressivas predefinidas para o Gemini 4 Live e o Gemini 4 Live Translate no Google AI Studio e na API Gemini Live. No aplicativo Gemini, também adicionou vozes com sotaques locais dos Estados Unidos, do Reino Unido, da Índia, da Indonésia, da Coreia do Sul e do Brasil.[1][7] A replicação personalizada de voz no Gemini 4 Live está disponível para projetos de nível 3 da API Gemini, com verificação de consentimento verbal e mecanismos de segurança.[1]

O Gemini 4 Live também introduz o **vídeo proativo**, que pode ser ativado no Google AI Studio e está disponível em versão preliminar na API Gemini Live.[1] O recurso permite que um agente acompanhe, ao vivo, o vídeo de uma câmera ou o conteúdo de uma tela e fale quando detectar uma mudança visual relevante, sem esperar uma solicitação do usuário.[1][7] O Google citou o serviço de interpretação visual Aira, que está testando um protótipo de vídeo proativo para descrever o ambiente e os objetos que entram no campo de visão da câmera a pessoas cegas ou com baixa visão.[1][7] Nos testes de vídeo proativo avaliados pelo Google DeepMind, o Google informou ter obtido pontuações de destaque entre os sistemas capazes de processar fluxos contínuos. A avaliação incluiu o OmniInteract e os subconjuntos WEB e EGO, que representam 82,7% dos turnos do ProactiveVideoQA.[1][5]

## Comparação entre Gemini 4 Live e Gemini 4 Live Translate

O Gemini 4 Live e o Gemini 4 Live Translate compartilham a infraestrutura da API Gemini Live e a ficha técnica Gemini 4 Audio, mas têm funções distintas.[2][4] A documentação para desenvolvedores define o Live Agent baseado em `gemini-4-live` como um assistente multimodal que conversa por turnos, aceita interrupções durante a fala e oferece suporte a chamadas de função e à Pesquisa Google. Já o `gemini-4-live-translate` funciona como intérprete de fluxo contínuo, aceita apenas áudio como entrada e não oferece chamadas de ferramentas.[4]

| Critério | Gemini 4 Live (`gemini-4-live`) | Gemini 4 Live Translate (`gemini-4-live-translate`) |
| --- | --- | --- |
| Função principal | Assistente conversacional multimodal | Intérprete de fala para fala em tempo real |
| Modo de interação | Conversa por turnos, com possibilidade de interromper a fala em andamento | Fluxo contínuo, sem esperar a vez de falar |
| Modalidades de entrada | Áudio, imagens, vídeo e texto (até 128 mil tokens) | Apenas áudio (até 128 mil tokens) |
| Uso de ferramentas | Chamadas de função, Pesquisa Google e instruções de sistema | Apenas tradução (com instruções de sistema e sem ferramentas) |
| Idiomas | 70 idiomas compatíveis | Mais de 70 idiomas |

Segundo o Google, o Gemini 4 Live Translate reduz a espera até o início da tradução (Start Offset) de mais de três segundos para menos de dois segundos e acrescenta redução automática de eco na reprodução por alto-falantes e dispositivos vestíveis.[1][7] Em seu relatório de avaliação, o Google DeepMind comparou o Gemini 4 Live Translate com o Gemini 3.5 Live Translate, o OpenAI GPT Realtime Translate, o OpenAI GPT Live 1 e o Qwen 3.8 LiveTranslate. A avaliação abrangeu 1.500 trechos de fala e 12 pares de idiomas dos conjuntos FLORAS, ACL 60/60 e MCIF, com as métricas AutoMQM, UTMOSv2, similaridade e consistência WavLM, Start Offset e S2S ASR-StreamYAAL.[6]

## Distribuição, segurança e disponibilidade do Gemini 4 Live

A distribuição gradual do Gemini 4 Live começou em 2 de dezembro de 2026. A disponibilização em produtos para consumidores ocorreu separadamente da oferta de versões preliminares da API para desenvolvedores.[1][2] Em 3 de dezembro de 2026, o Gemini 4 Live estava disponível no aplicativo Gemini e no [Google Antigravity](https://mimirwiki.com/pt/wiki/google-antigravity-cli) (aplicativo para computador e modo de voz da interface de linha de comando, ou CLI). O modelo estava sendo disponibilizado gradualmente no Search Live, com respostas visuais em tempo real na tela, e estava em versão preliminar no Google AI Studio e na API Gemini Live.[1][2] O Gemini 4 Live Translate estava sendo disponibilizado gradualmente no aplicativo Google Tradutor para Android e iOS, no Google Meet para assinantes elegíveis do Google AI, no Google AI Studio e na API Gemini Live.[1][2] Ambos os modelos estão previstos para os óculos inteligentes do Google, com lançamento marcado para 10 de dezembro de 2026 e disponibilidade inicial do Live Translate nos Estados Unidos e na Coreia do Sul. Também está prevista a oferta de ambos por API no Gemini para empresas.[1][7] As integrações de telefonia e transmissão em tempo real incluem LiveKit, Agora e Stream.[1][3]

Todo áudio gerado pelo Gemini 4 Live e pelo Gemini 4 Live Translate leva uma marca-d'água imperceptível SynthID para permitir a detecção de fala gerada por IA.[1][7] Na avaliação conduzida segundo o Frontier Safety Framework do Google DeepMind, a análise do Gemini 4 Audio baseou-se nas avaliações do Gemini 3.7 Flash e do Gemini 4 Hydrogen. Nenhum dos dois atingiu os níveis de capacidade monitorados ou críticos (Tracked or Critical Capability Levels, T/CCLs), e o Google concluiu que é improvável que o Gemini 4 Audio atinja algum desses níveis.[2] Até 3 de dezembro de 2026, permaneciam sem confirmação as datas de disponibilidade geral da API e das modalidades empresariais, a precisão por idioma em condições reais de uso e as medições independentes de latência.[1][2]

## Perguntas frequentes

### Qual é a diferença entre o Gemini 4 Live e o Gemini 4 Live Translate?

O Gemini 4 Live é um assistente conversacional multimodal que funciona por turnos, aceita áudio, vídeo, imagens e texto e permite chamar ferramentas. O Gemini 4 Live Translate é um intérprete distinto que traduz de fala para fala em fluxo contínuo em mais de 70 idiomas, aceita apenas áudio como entrada e funciona sem chamadas de ferramentas. [2][4]

### O que mede a latência de 0,39 segundo informada pelo Google para o Gemini 4 Live?

Os 0,39 segundo correspondem ao tempo até o primeiro áudio, ou seja, à espera até o modelo começar a falar no teste em que o Google o comparou com o Gemini 3.8 Live. A medição exclui o restante da resposta e não garante a mesma latência em todas as redes e dispositivos. [1][5]

### O que é o vídeo proativo no Gemini 4 Live?

É um recurso para desenvolvedores que pode ser ativado no Google AI Studio e está disponível em versão preliminar na API Gemini Live. Permite que o Gemini 4 Live acompanhe, ao vivo, o vídeo de uma câmera ou o conteúdo de uma tela e fale ao detectar mudanças visuais relevantes, sem esperar uma solicitação. [1][7]

### Onde desenvolvedores e usuários podem acessar o Gemini 4 Live em dezembro de 2026?

O Gemini 4 Live está disponível no aplicativo Gemini e no Antigravity, está sendo disponibilizado gradualmente no Search Live e pode ser usado em versão preliminar no Google AI Studio e na API Gemini Live. O Google anunciou que oferecerá acesso empresarial por API no Gemini para empresas e suporte nos óculos inteligentes com lançamento previsto para 10 de dezembro de 2026. [1][2]

### O áudio gerado pelo Gemini 4 Live contém marca-d'água?

Sim. Segundo o Google, todo fluxo de áudio gerado pelo Gemini 4 Live e pelo Gemini 4 Live Translate contém uma marca-d'água imperceptível SynthID que permite detectar fala gerada por IA. [1][7]

## Frases citáveis

- O Google e o Google DeepMind anunciaram o Gemini 4 Live e o Gemini 4 Live Translate em 2 de dezembro de 2026 e reuniram os dois modelos na ficha técnica Gemini 4 Audio. [1][2]
- Segundo o Google, o Gemini 4 Live reduz o tempo até o primeiro áudio para 0,39 segundo, com velocidade mais de três vezes superior à do Gemini 3.8 Live. [1]
- O Gemini 4 Live aceita áudio, imagens, vídeo e texto em uma janela de contexto de até 128 mil tokens, gera saídas de até 64 mil tokens e tem janeiro de 2025 como data de corte do conhecimento. [2]
- Segundo o Google, com o nível de raciocínio configurado como alto, o Gemini 4 Live obteve 79,6% no Tau Voice v2, ante 65,1% do Gemini 3.8 Live. [1]
- Segundo o Google, o Gemini 4 Live Translate processa fluxos contínuos com entrada apenas de áudio em mais de 70 idiomas e reduz a espera até o início da tradução de mais de três segundos para menos de dois segundos. [1][4]
- Todo fluxo de áudio gerado pelo Gemini 4 Live e pelo Gemini 4 Live Translate contém uma marca-d'água imperceptível SynthID. [1][7]

## Linha do tempo

- 2025-01: Data de corte do conhecimento registrada na ficha técnica do Gemini 4 Audio. [2]
- 2026-12-02: O Google e o Google DeepMind anunciam o Gemini 4 Live e o Gemini 4 Live Translate, publicam a ficha técnica do Gemini 4 Audio e os relatórios de avaliação e iniciam a disponibilização dos modelos em produtos e em versões preliminares da API. [1][2][5][6]
- 2026-12-10: Data prevista para o lançamento dos óculos inteligentes do Google com Gemini 4 Live e Gemini 4 Live Translate integrados. [1][7]

## Fontes

1. Introducing Gemini 4 Live and Gemini 4 Live Translate. Google. publicado 2026-12-02. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/ (verificado 2026-12-03; tier 3: official site)
2. Gemini 4 Audio - Model Card - Google DeepMind. Google DeepMind. publicado 2026-12-02. https://deepmind.google/models/model-cards/gemini-4-audio/ (verificado 2026-12-03; tier 3: official site)
3. Gemini Live API overview - Google AI Studio. Google. https://aistudio.google.com/docs/live-api.md (verificado 2026-12-03; tier 3: official site)
4. Live translation with Gemini Live API - Google AI Studio. Google. https://aistudio.google.com/docs/live-api/live-translate.md (verificado 2026-12-03; tier 3: official site)
5. Gemini 4 Audio (Live) Model Evaluation. Google DeepMind. publicado 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-model-evaluation.pdf (verificado 2026-12-03; tier 3: official site)
6. Gemini 4 Audio (Live Translate) Model Evaluation. Google DeepMind. publicado 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-translate-model-evaluation.pdf (verificado 2026-12-03; tier 3: official site)
7. Google says its new Gemini 4 voice model is faster, and can speak before you do. The Verge. publicado 2026-12-02. https://www.theverge.com/tech/1048977/google-gemini-4-live-launch (verificado 2026-12-03; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Gemini 4 Live." Versão 791ae23e, 2026-12-03. https://mimirwiki.com/pt/wiki/gemini-4-live
