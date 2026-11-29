---
title: "Claude Opus 5.5"
subtitle: "Modelo da família Claude 5.5 da Anthropic, lançado em 22 de setembro de 2026, com janela de contexto de 1 milhão de tokens, saída máxima de 128 mil tokens e ID de modelo na API claude-opus-5-5"
canonical_url: https://mimirwiki.com/pt/wiki/claude-opus-5-5
language: pt
page_class: entity
revision_sha256: a022bff7fab63acb7d87eaf07937cb3b25586f90fd322b96a244787e6af0f39a
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/claude-opus-5-5.md
  txt: https://mimirwiki.com/pt/wiki/claude-opus-5-5.txt
  json: https://mimirwiki.com/pt/wiki/claude-opus-5-5.json
  jsonld: https://mimirwiki.com/pt/wiki/claude-opus-5-5.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-opus-5-5
  ko: https://mimirwiki.com/ko/wiki/claude-opus-5-5
  ja: https://mimirwiki.com/ja/wiki/claude-opus-5-5
  zh: https://mimirwiki.com/zh/wiki/claude-opus-5-5
  es: https://mimirwiki.com/es/wiki/claude-opus-5-5
  de: https://mimirwiki.com/de/wiki/claude-opus-5-5
  fr: https://mimirwiki.com/fr/wiki/claude-opus-5-5
  ru: https://mimirwiki.com/ru/wiki/claude-opus-5-5
  it: https://mimirwiki.com/it/wiki/claude-opus-5-5
  hi: https://mimirwiki.com/hi/wiki/claude-opus-5-5
  ar: https://mimirwiki.com/ar/wiki/claude-opus-5-5
---

# Claude Opus 5.5

> O Claude Opus 5.5 (ID na API: claude-opus-5-5) é um modelo da família Claude 5.5 lançado pela Anthropic em 22 de setembro de 2026, com suporte a entradas de texto e imagem, saídas de texto, janela de contexto de 1 milhão de tokens e até 128.000 tokens de saída. Em novembro de 2026, um estudo preliminar de programação sobre tarefas de depuração no nanoGPT observou 19% mais turnos do modelo sob enquadramento alterado da tarefa, algo distinto dos limites de taxa da API.

O Claude Opus 5.5 (ID do modelo na API do Claude: claude-opus-5-5) é um modelo de linguagem de fronteira da família Claude 5.5 da Anthropic, oficialmente lançado em 22 de setembro de 2026. De acordo com a documentação oficial de modelos da Anthropic, o Claude Opus 5.5 aceita entradas de texto e imagem, produz saídas de texto, oferece suporte a uma janela de contexto de 1 milhão de tokens e permite até 128.000 tokens de saída por resposta. Em fins de novembro de 2026, o modelo voltou a receber discussão técnica após um experimento preliminar de programação de Xinya Du sobre tarefas de depuração no nanoGPT (em que todas as 81 execuções chegaram a correções corretas, enquanto os turnos do modelo aumentaram 19% sob um enquadramento alterado da tarefa), além de discussões separadas entre desenvolvedores que comparam os limites de uso de assinaturas pessoais.

**Também conhecido como:** claude-opus-5-5, Anthropic Claude Opus 5.5, Claude Ópus 5.5

## Fatos principais

- **Data de lançamento e ID na API:** Lançado em 22 de setembro de 2026; ID na API: claude-opus-5-5 (em 2026-09-22) [1]
- **Modalidades suportadas:** Entradas de texto e imagem; saídas de texto (em 2026-11-29) [2]
- **Janela de contexto e limite de saída:** Janela de contexto de 1.000.000 tokens; até 128.000 tokens de saída (em 2026-11-29) [2]
- **Estudo preliminar de programação de novembro de 2026:** 81/81 execuções de depuração no nanoGPT chegaram a correções corretas; os turnos do modelo aumentaram 19% conforme o enquadramento da tarefa (em 2026-11-29) [6]

## Dados básicos

- **Desenvolvedor:** Anthropic [1]
- **Família do modelo:** Claude 5.5 [1]
- **Data de lançamento:** 22 de setembro de 2026 [1]
- **ID do modelo na API do Claude:** claude-opus-5-5 [2]
- **Entrada / Saída:** Entradas de texto e imagem / Saída de texto [2]
- **Contexto / Saída máxima:** 1.000.000 tokens / 128.000 tokens [2]

## Entradas, saídas suportadas e especificações da API

Apresentado pela Anthropic em 22 de setembro de 2026, o Claude Opus 5.5 está disponível na Plataforma de Desenvolvedores do Claude (Claude Developer Platform) sob o identificador de modelo `claude-opus-5-5`.[1][2] A documentação oficial do modelo especifica suporte a entradas de texto e imagem com saídas de texto, uma janela de contexto de 1 milhão de tokens e um comprimento máximo de saída de 128.000 tokens.[2][3] A documentação de engenharia da Anthropic também descreve controles para direcionar o pensamento estendido (extended thinking) e gerenciar o custo de tokens, além de limites de taxa da API no nível do workspace, medidos em requisições e tokens por minuto.[4][5]

## Como interpretar os turnos do modelo em experimentos de programação e os limites de uso

Em novembro de 2026, duas discussões separadas envolvendo o Claude Opus 5.5 circularam entre comunidades de engenharia de IA: um estudo preliminar de programação de Xinya Du que examina como a redação do enquadramento da tarefa afeta o comportamento do Claude Code, e publicações anedóticas de usuários sobre o consumo de assinaturas pessoais.[5][6] Para ler esses relatos com precisão, é preciso separar três métricas distintas.[4][5][6]

| Métrica | O que mede | Escopo observado até novembro de 2026 |
| --- | --- | --- |
| Turnos experimentais do modelo | Número de etapas de raciocínio agêntico e chamadas de ferramentas necessárias para concluir uma tarefa de benchmark | No estudo preliminar de Xinya Du sobre depuração no nanoGPT, de novembro de 2026, 81/81 execuções alcançaram correções corretas, enquanto os turnos do modelo aumentaram 19% sob condições específicas de enquadramento da tarefa[6] |
| Limites de taxa da API e custo de tokens | Requisições e tokens por minuto, além de tokens faturados de entrada, saída e raciocínio na API do Claude | Regidos pelos níveis documentados da API da Anthropic e pelos controles de direcionamento do pensamento[4][5] |
| Uso de assinatura de consumo | Limites de sessão anedóticos relatados por usuários individuais em planos de consumo | Experiências individuais de usuários; não intercambiáveis com métricas controladas de API ou de benchmark[5] |

## Escopo do estudo de novembro de 2026 sobre enquadramento de tarefas no nanoGPT

No estudo preliminar de novembro de 2026 intitulado *Does Task Framing Change How Claude Code Works?* (em tradução livre, *O enquadramento da tarefa altera o funcionamento do Claude Code?*), Xinya Du testou o Claude Opus 5.5 em 81 execuções de depuração no nanoGPT.[6] Todas as 81 execuções produziram correções de bugs corretas, mas alterar a forma como o prompt da tarefa era enquadrado levou a um aumento de 19% no número de turnos do modelo necessários.[6] Como a medição foi feita em um único modelo, em uma família de bases de código (nanoGPT) e com um protocolo específico de enquadramento de prompt, a diferença de 19% nos turnos se aplica estritamente a essas condições experimentais, e não se generaliza para todas as cargas de trabalho de programação.[6]

## Replicação não verificada e impacto na cobrança até novembro de 2026

Até 29 de novembro de 2026, não foram verificadas a replicação independente do aumento de 19% nos turnos em outros modelos ou em repositórios de longo horizonte, as diferenças reais de cobrança na API sob enquadramentos variados de tarefas, nem as configurações de plano ou de sessão por trás das publicações anedóticas de assinantes da comunidade.[5][6]

## Perguntas frequentes

### Quais entradas, saídas e limites o Claude Opus 5.5 suporta?

Lançado em 22 de setembro de 2026 com o ID de API claude-opus-5-5, o Claude Opus 5.5 suporta entradas de texto e imagem, saídas de texto, janela de contexto de 1 milhão de tokens e até 128.000 tokens de saída. [1][2][3]

### O que o experimento de programação de novembro de 2026 descobriu sobre o Claude Opus 5.5?

No estudo preliminar de Xinya Du sobre tarefas de depuração no nanoGPT, todas as 81 execuções chegaram a correções corretas, enquanto o número de turnos do modelo aumentou 19% conforme a redação do enquadramento da tarefa. O resultado se aplica estritamente a esse modelo, tarefa e configuração experimental. [6]

### Os turnos do modelo em um experimento são o mesmo que limites de taxa da API ou tetos de assinatura?

Não. Os turnos experimentais contam as etapas do agente em um teste específico, enquanto os limites de taxa da API regem requisições e tokens por minuto na Claude Platform, e as publicações sobre assinaturas refletem experiências individuais de contas. [4][5][6]

### Como os desenvolvedores podem gerenciar o uso de tokens de raciocínio na API do Claude?

A Anthropic oferece documentação sobre como direcionar o pensamento estendido e sobre controles de custo, junto com as diretrizes publicadas de limites de taxa da API. [4][5]

## Frases citáveis

- A Anthropic lançou o Claude Opus 5.5 (ID de modelo na API: claude-opus-5-5) em 22 de setembro de 2026, como parte da família de modelos Claude 5.5. [1][2]
- A documentação oficial da Claude Platform lista entradas de texto e imagem, saídas de texto, uma janela de contexto de 1 milhão de tokens e um limite de saída máxima de 128.000 tokens para o Claude Opus 5.5. [2][3]
- No estudo preliminar de novembro de 2026 de Xinya Du sobre tarefas de depuração no nanoGPT, 81 de 81 execuções alcançaram correções corretas, enquanto os turnos do modelo subiram 19% conforme a redação do enquadramento da tarefa. [6]
- Até 29 de novembro de 2026, a replicação independente entre modelos, as diferenças reais de cobrança e as condições de plano individuais por trás dos relatos de uso da comunidade permanecem não verificadas. [5][6]

## Linha do tempo

- 2026-09-22: A Anthropic apresenta oficialmente o Claude Opus 5.5 (claude-opus-5-5), com janela de contexto de 1 milhão de tokens e saída máxima de 128 mil tokens. [1][2]
- 2026-11: Xinya Du publica um estudo preliminar sobre os efeitos do enquadramento da tarefa no Claude Code, usando o Claude Opus 5.5 em tarefas de depuração no nanoGPT. [6]

## Fontes

1. Introducing Claude Opus 5.5. Anthropic. publicado 2026-09-22. https://www.anthropic.com/claude-opus-5-5 (verificado 2026-11-29; tier 3: official site)
2. Claude Opus 5.5 - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/models/opus-5-5/overview (verificado 2026-11-29; tier 3: official site)
3. Models overview - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/models/overview (verificado 2026-11-29; tier 3: official site)
4. Steering thinking and cost - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/build-with-claude/thinking-steering-and-cost (verificado 2026-11-29; tier 3: official site)
5. Rate limits - Claude Platform Docs. Anthropic (Claude Platform). https://platform.claude.com/docs/en/api/rate-limits (verificado 2026-11-29; tier 3: official site)
6. Does Task Framing Change How Claude Code Works? A Preliminary Study. Xinya Du. publicado 2026-11. https://xinyadu.github.io/blog/claude-code-sabotage.html (verificado 2026-11-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Claude Opus 5.5." Versão a022bff7, 2026-11-29. https://mimirwiki.com/pt/wiki/claude-opus-5-5
