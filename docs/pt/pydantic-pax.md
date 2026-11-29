---
title: "Pydantic Pax"
subtitle: "Agente de programação para terminal orientado a plugins, construído sobre o SDK beta Pydantic AI Harness e lançado pela equipe Pydantic em 25 de novembro de 2026"
canonical_url: https://mimirwiki.com/pt/wiki/pydantic-pax
language: pt
page_class: entity
revision_sha256: 571b93fa99dee2fa74bd0bbe4262b413839bca79120696785fe585a2ca971342
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/pydantic-pax.md
  txt: https://mimirwiki.com/pt/wiki/pydantic-pax.txt
  json: https://mimirwiki.com/pt/wiki/pydantic-pax.json
  jsonld: https://mimirwiki.com/pt/wiki/pydantic-pax.jsonld
translations:
  en: https://mimirwiki.com/wiki/pydantic-pax
  ko: https://mimirwiki.com/ko/wiki/pydantic-pax
  ja: https://mimirwiki.com/ja/wiki/pydantic-pax
  zh: https://mimirwiki.com/zh/wiki/pydantic-pax
  es: https://mimirwiki.com/es/wiki/pydantic-pax
  de: https://mimirwiki.com/de/wiki/pydantic-pax
  fr: https://mimirwiki.com/fr/wiki/pydantic-pax
  ru: https://mimirwiki.com/ru/wiki/pydantic-pax
  it: https://mimirwiki.com/it/wiki/pydantic-pax
  hi: https://mimirwiki.com/hi/wiki/pydantic-pax
  ar: https://mimirwiki.com/ar/wiki/pydantic-pax
---

# Pydantic Pax

> Pydantic Pax (pydantic-ai-pax) é o agente de programação para terminal oficial construído sobre o SDK beta Pydantic AI Harness, lançado pela equipe Pydantic em 25 de novembro de 2026. Com arquitetura modular orientada a plugins, combina um pacote de capacidades Coder padrão e ferramentas de workspace em sandbox com suporte a agentes Pydantic AI personalizados, servidores MCP, rastreamento com Logfire e provedores de modelos intercambiáveis.

Pydantic Pax (distribuído como o pacote Python pydantic-ai-pax) é o agente de programação para terminal oficial desenvolvido pela equipe Pydantic sobre o SDK beta Pydantic AI Harness (pydantic-ai-harness), anunciado em 25 de novembro de 2026. Construído em torno de uma interface de terminal (TUI) modular e orientada a plugins, o Pax carrega um pacote de capacidades Coder padrão para edição de arquivos locais, busca, comandos de shell e gerenciamento de workspace, e trata sandboxes, integrações do Model Context Protocol (MCP) e rastreamento com Logfire como plugins que podem ser ativados ou desativados. Os desenvolvedores também podem fornecer seus próprios agentes Pydantic AI personalizados pela flag --agent, alternar entre qualquer provedor de modelos compatível com o Pydantic AI durante a sessão e salvar, retomar ou bifurcar sessões de terminal.

**Também conhecido como:** Pax, pydantic-ai-pax, Pydantic AI Harness, 파이댄틱 팍스

## Fatos principais

- **Data de lançamento e status do SDK:** Anunciado em 25 de novembro de 2026; o SDK Pydantic AI Harness subjacente foi lançado em beta (em 2026-11-25) [1]
- **Arquitetura e biblioteca de capacidades:** Interface de terminal orientada a plugins, construída sobre o pydantic-ai-harness (mais de 100 capacidades componíveis) (em 2026-11-25) [3]
- **Controles de workspace e plugins:** Pacote Coder (arquivos, grep e shell), sandboxes locais ou na nuvem (por exemplo, E2B, Modal), MCP e Logfire, ativados ou desativados por meio de /plugins (em 2026-11-25) [2]
- **Requisito de instalação:** Python 3.11 ou superior, via uvx pydantic-ai-pax ou uv tool install pydantic-ai-pax (em 2026-11-28) [7]

## Dados básicos

- **Desenvolvedor:** Equipe Pydantic [1]
- **Lançamento público inicial:** 25 de novembro de 2026 (junto com o SDK beta Pydantic AI Harness) [1]
- **Pacotes:** pydantic-ai-pax (agente de terminal), pydantic-ai-harness (SDK) [5]
- **Requisito de execução:** Python 3.11 ou superior [7]
- **Modelo de extensibilidade:** Sistema modular /plugins e flag --agent para agentes Pydantic AI personalizados [2]
- **Sandboxes e rastreamento suportados:** Sandboxes locais e na nuvem (E2B, Modal), servidores MCP, Pydantic Logfire [3]

## Como funcionam a execução em workspace e o sistema de plugins do Pax

Em vez de codificar um ciclo de programação fixo, o Pax adiciona uma interface de terminal sobre o SDK Pydantic AI Harness (pydantic-ai-harness), que fornece mais de 100 capacidades modulares, incluindo ferramentas de arquivos e shell, memória, subagentes, guardrails, fallbacks de modelos e sandboxes locais ou na nuvem, como E2B e Modal.[1][3][4] Dentro do Pax, cada subsistema principal é gerenciado como um plugin que o usuário pode ativar, desativar ou trocar dinamicamente pelo menu /plugins.[2][6][7]

| Camada | Componente | Comportamento operacional |
| --- | --- | --- |
| Workspace de programação padrão | Pacote de capacidades Coder | Oferece edição de arquivos, grep/busca, execução de shell e gerenciamento de contexto para repositórios locais[4] |
| Sistema de plugins (/plugins) | Coder, sandboxes, integrações MCP, rastreamento com Logfire | Plugins modulares que podem ser ativados ou desativados em tempo de execução; desativar o Coder transforma o Pax em um cliente de chat simples[2][7] |
| Injeção de agente personalizado | Flag --agent (por exemplo, módulo:agente) | Substitui o agente de programação padrão por um agente Pydantic AI do usuário dentro da mesma interface de terminal[1][2] |

## Alternância de modelos e gerenciamento de sessões

Como o Pax é construído diretamente sobre o Pydantic AI, ele funciona com qualquer provedor de modelos suportado pelo framework e permite trocar de modelo no meio da conversa ou configurar contas de fallback quando ocorrem limites de taxa.[2] As sessões de terminal são salvas automaticamente, para que os desenvolvedores possam retomar trabalhos anteriores, bifurcar conversas para o segundo plano, voltar a prompts anteriores ou importar sessões existentes de ferramentas como Claude Code e Codex.[2]

## Instalação via uv e nota sobre o nome no macOS

O Pax requer Python 3.11 ou superior e pode ser executado sem instalação permanente com uvx pydantic-ai-pax, ou instalado globalmente com uv tool install pydantic-ai-pax.[5][7] A documentação e os guias para desenvolvedores observam que o macOS inclui um utilitário de arquivamento integrado, não relacionado, em /bin/pax; por isso, usuários de macOS devem invocar pydantic-ai-pax diretamente ou verificar a precedência no PATH.[7]

## Estabilidade não verificada e precisão dos benchmarks em novembro de 2026

Em 28 de novembro de 2026, como o SDK Pydantic AI Harness subjacente está em beta, a compatibilidade final da API estável e a precisão independente de benchmarks de programação do mundo real para o Pax ainda não foram verificadas.[1][6]

## Perguntas frequentes

### Como funcionam os workspaces e os plugins no Pydantic Pax?

O Pax roda sobre o SDK Pydantic AI Harness e trata as ferramentas padrão do workspace Coder (edição de arquivos, grep e shell), as sandboxes (como E2B ou Modal), os servidores MCP e o rastreamento com Logfire como plugins modulares que podem ser ativados ou desativados pelo menu /plugins. [2][3][4][7]

### Os desenvolvedores podem executar seus próprios agentes Pydantic AI personalizados dentro do Pax?

Sim. Ao passar a flag --agent (como --agent meu_modulo:agente), um agente Pydantic AI personalizado é carregado diretamente na interface de terminal do Pax, no lugar do plugin Coder padrão. [1][2]

### Qual é a relação entre o Pax e o Pydantic AI Harness?

O Pydantic AI Harness (pydantic-ai-harness) é o SDK beta de capacidades e infraestrutura de agentes, com mais de 100 blocos de construção, enquanto o Pax (pydantic-ai-pax) é o agente de programação para terminal oficial construído sobre esse SDK. [1][3][5]

### Como instalar ou executar o Pydantic Pax?

Com Python 3.11 ou superior e uv, você pode executar uvx pydantic-ai-pax diretamente ou instalá-lo com uv tool install pydantic-ai-pax. No macOS, usar pydantic-ai-pax evita o conflito com /bin/pax. [7]

## Frases citáveis

- Em 25 de novembro de 2026, a equipe Pydantic lançou o Pax (pydantic-ai-pax), um agente de programação para terminal construído sobre o SDK beta Pydantic AI Harness (pydantic-ai-harness). [1][5][6]
- O Pydantic AI Harness oferece mais de 100 capacidades modulares, incluindo o pacote Coder, memória, subagentes, guardrails e sandboxes locais ou na nuvem (E2B, Modal). [3][4]
- O Pax gerencia Coder, sandboxes, integrações MCP e rastreamento com Logfire como plugins que podem ser ativados ou desativados em tempo de execução por meio de /plugins, e oferece suporte a agentes Pydantic AI personalizados pela flag --agent. [1][2][7]
- Em 28 de novembro de 2026, a compatibilidade estável do SDK pós-beta e os benchmarks independentes de precisão em tarefas reais do Pax continuam não verificados. [1][6]

## Linha do tempo

- 2026-11-25: A equipe Pydantic anuncia o Pax (pydantic-ai-pax) e lança o SDK Pydantic AI Harness em beta. [1][6]

## Fontes

1. Pax: the Pydantic AI coding agent for your terminal. Pydantic. publicado 2026-11-25. https://pydantic.dev/articles/pax-harness-beta (verificado 2026-11-28; tier 3: official site)
2. Pax Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/pax/ (verificado 2026-11-28; tier 3: official site)
3. Pydantic AI Harness Documentation. Pydantic Docs. https://pydantic.dev/docs/ai/harness/ (verificado 2026-11-28; tier 3: official site)
4. Coder Capability Documentation (pydantic-ai-harness). Pydantic (GitHub). https://github.com/pydantic/pydantic-ai-harness/blob/main/docs/coder.md (verificado 2026-11-28; tier 3: official site)
5. pydantic-ai-harness Package. Python Package Index (PyPI). https://pypi.org/project/pydantic-ai-harness/ (verificado 2026-11-28; tier 2: academic or news)
6. Pydantic releases Pax and seeks AI Harness beta feedback. Data Phoenix. publicado 2026-11. https://dataphoenix.info/news/pydantic-pax-harness-launch (verificado 2026-11-28; tier 2: academic or news)
7. How to Use Pax to Run a Plugin-First Coding Agent in Your Terminal. Ourex. publicado 2026-11. https://ourex.pro/blog/how-to-use-pax-pydantic-terminal-coding-agent/ (verificado 2026-11-28; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Pydantic Pax." Versão 571b93fa, 2026-11-28. https://mimirwiki.com/pt/wiki/pydantic-pax
