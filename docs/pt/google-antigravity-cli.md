---
title: "Google Antigravity CLI"
subtitle: "Interface de linha de comando do Google (agy) para delegar tarefas de desenvolvimento de software a agentes de programação com Skills e MCP"
canonical_url: https://mimirwiki.com/pt/wiki/google-antigravity-cli
language: pt
page_class: entity
revision_sha256: da545f314a13416a13164825c7b4b5077f6a7a75966bd3bf32c3094a0fd4ef56
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/google-antigravity-cli.md
  txt: https://mimirwiki.com/pt/wiki/google-antigravity-cli.txt
  json: https://mimirwiki.com/pt/wiki/google-antigravity-cli.json
  jsonld: https://mimirwiki.com/pt/wiki/google-antigravity-cli.jsonld
translations:
  en: https://mimirwiki.com/wiki/google-antigravity-cli
  ko: https://mimirwiki.com/ko/wiki/google-antigravity-cli
  ja: https://mimirwiki.com/ja/wiki/google-antigravity-cli
  zh: https://mimirwiki.com/zh/wiki/google-antigravity-cli
  es: https://mimirwiki.com/es/wiki/google-antigravity-cli
  de: https://mimirwiki.com/de/wiki/google-antigravity-cli
  fr: https://mimirwiki.com/fr/wiki/google-antigravity-cli
  ru: https://mimirwiki.com/ru/wiki/google-antigravity-cli
  it: https://mimirwiki.com/it/wiki/google-antigravity-cli
  hi: https://mimirwiki.com/hi/wiki/google-antigravity-cli
  ar: https://mimirwiki.com/ar/wiki/google-antigravity-cli
---

# Google Antigravity CLI

> Parte do ecossistema de desenvolvimento do Google Antigravity, que inclui integrações com o Google Cloud, o Antigravity CLI oferece tarefas de programação pelo terminal, Skills personalizadas e fluxos de trabalho com agentes orientados por especificações. Em 26 de novembro de 2026, um usuário relatou na issue nº 1890 do GitHub que o consumo da cota do Gemini ao acionar agentes personalizados com `agy acp --agent` foi cerca de quatro vezes maior na versão 1.5.17 do que na 1.5.16. Um mantenedor explicou que esses agentes têm uma taxa de desconto da cota mais alta. Não foi publicado um multiplicador fixo válido para todas as contas e modelos.

O Google Antigravity CLI (`agy`) é a interface de linha de comando do Google para a plataforma de agentes de programação Antigravity. Ela permite executar fluxos estruturados de desenvolvimento de software, usar Skills reutilizáveis e acessar integrações com o Protocolo de Contexto de Modelo (Model Context Protocol, MCP) diretamente no terminal.

**Também conhecido como:** Antigravity CLI, agy CLI, google-antigravity/antigravity-cli

## Fatos principais

- **Desenvolvedor e ecossistema:** Google (plataforma Google Antigravity e tutoriais do Google Cloud no Codelabs) (em 2026-11-29) [7]
- **Executável e repositório:** `agy` (`github.com/google-antigravity/antigravity-cli`) (em 2026-11-29) [1]
- **Principais recursos:** Agentes de programação no terminal, Skills reutilizáveis, desenvolvimento orientado por especificações e ferramentas do Protocolo de Contexto de Modelo (MCP) (em 2026-11-29) [5]
- **Discussão sobre cotas em novembro de 2026:** Issue nº 1890 do GitHub (aberta em 26 de novembro de 2026), que compara o consumo da cota por agentes personalizados nas versões 1.5.17 e 1.5.16 (em 2026-11-29) [1]

## Dados básicos

- **Nome do produto:** Google Antigravity CLI (`agy`) [1]
- **Desenvolvedor:** Google [7]
- **Categoria:** Interface de linha de comando para agentes de programação com IA [2]
- **Recursos de extensão:** Antigravity Skills, Protocolo de Contexto de Modelo (MCP) e agentes personalizados [4]
- **Portal oficial:** antigravity.google [7]

## Visão geral e função na plataforma Google Antigravity

O **Google Antigravity CLI** (`agy`) é a interface de terminal da plataforma de desenvolvimento com agentes **Google Antigravity** (`antigravity.google`). Ela permite que profissionais de engenharia de software deleguem tarefas de programação e depuração, além de fluxos de trabalho de projetos, a agentes de IA sem sair da linha de comando [2][3][7].

O Google oferece uma série de tutoriais oficiais no **Google Codelabs** sobre os primeiros passos com a CLI (*Accelerating Development with Antigravity CLI* e *Hands-on with Antigravity CLI*) e sobre como começar a usar o Antigravity no Google Cloud (*Get Started with Antigravity on Google Cloud*) [2][3][6].

## Skills, integração com MCP e desenvolvimento orientado por especificações

Os tutoriais do Google Codelabs destacam três padrões de arquitetura para organizar o trabalho com o Antigravity CLI [4][5]: - **Antigravity Skills**: pacotes reutilizáveis de instruções que as equipes criam para que os agentes sigam os mesmos procedimentos, convenções e etapas de verificação em diferentes repositórios [4]. - **Protocolo de Contexto de Modelo (Model Context Protocol, MCP)**: conexões estruturadas que permitem aos agentes no terminal interagir com ferramentas externas de desenvolvimento e fontes de informações contextuais [5]. - **Desenvolvimento orientado por especificações (Spec-Driven Development)**: fluxos de trabalho em várias etapas no terminal que combinam especificações, Skills e ferramentas MCP para orientar a execução dos agentes de forma previsível [5].

## Discussão sobre o consumo da cota por agentes personalizados em novembro de 2026 (issue nº 1890)

Em **26 de novembro de 2026**, um desenvolvedor abriu a **issue nº 1890 do GitHub** no repositório `google-antigravity/antigravity-cli` com o título original `[Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16` [1].

Na discussão do repositório oficial, um mantenedor do projeto explicou que os agentes personalizados acionados com `--agent` são configurados para descontar da cota a uma taxa mais alta do que a aplicada na execução de agentes padrão [1]. O valor de cerca de **quatro vezes** foi observado por um usuário ao comparar as versões `1.5.17` e `1.5.16` nas condições específicas de seu teste. Não há publicação oficial que estabeleça esse valor como multiplicador universal para todas as contas e modelos [1].

## Limites de aplicação e detalhes da política ainda não confirmados

Até 29 de novembro de 2026, a resposta do mantenedor na issue nº 1890 do GitHub confirmava que o uso de agentes personalizados estava sujeito a uma taxa de desconto da cota mais alta. Nenhuma publicação oficial especificava um multiplicador fixo para todas as contas e modelos, os limites exatos da política para cada nível ou um cronograma para revisar a contabilização da cota dos agentes personalizados [1].

## Perguntas frequentes

### O que é o Google Antigravity CLI?

O Google Antigravity CLI (comando `agy`) é a interface de linha de comando do Google para delegar tarefas de desenvolvimento de software aos agentes de programação do Antigravity pelo terminal. Ela oferece suporte a Skills reutilizáveis, ferramentas MCP e fluxos de trabalho do Google Cloud. [2][4][5][6][7]

### Como o desconto da cota difere entre agentes padrão e agentes personalizados no Antigravity CLI?

Na issue nº 1890 do GitHub, aberta em 26 de novembro de 2026, um mantenedor do repositório explicou que os agentes personalizados têm uma taxa de desconto da cota mais alta do que os agentes padrão. A explicação veio após um usuário observar que o consumo da cota do Gemini na versão 1.5.17 foi cerca de quatro vezes o da versão 1.5.16. [1]

### O consumo de quatro vezes a cota é um multiplicador fixo oficial para todos os usuários do Antigravity CLI?

Não. O valor de quatro vezes vem de um relato de erro de um usuário que comparou as versões 1.5.17 e 1.5.16 em suas próprias condições de teste. Não foi publicado oficialmente um multiplicador fixo válido para todas as contas e modelos. [1]

### Quais são os tutoriais oficiais para aprender a usar o Antigravity CLI?

O Google Codelabs oferece tutoriais oficiais sobre os fundamentos do Antigravity CLI, o uso prático no terminal, a criação de Antigravity Skills, os fluxos de trabalho orientados por especificações com Skills e MCP e os primeiros passos no Google Cloud. [2][3][4][5][6]

## Frases citáveis

- O Google Antigravity CLI (`agy`) é a ferramenta de terminal do Google para agentes de programação, documentada nos tutoriais oficiais do Google Codelabs e em antigravity.google. [2][3][6][7]
- O Antigravity CLI permite criar Skills reutilizáveis e executar fluxos de trabalho com agentes orientados por especificações e integrados a ferramentas do Protocolo de Contexto de Modelo (MCP). [4][5]
- Em 26 de novembro de 2026, a issue nº 1890 do GitHub no repositório google-antigravity/antigravity-cli relatou que o consumo da cota do Gemini por token com `agy acp --agent <custom-agent>` na versão 1.5.17 foi cerca de quatro vezes o da versão 1.5.16. [1]
- Na issue nº 1890, um mantenedor afirmou que os agentes personalizados têm uma taxa de desconto da cota mais alta. Um multiplicador fixo válido para todas as contas e modelos permanece sem confirmação. [1]

## Linha do tempo

- 2026-11-26: É aberta a issue nº 1890 do GitHub no repositório google-antigravity/antigravity-cli, com um relato de maior consumo da cota do Gemini por agentes personalizados (`agy acp --agent`) na versão 1.5.17 em comparação com a 1.5.16. [1]

## Fontes

1. [Bug]: agy acp --agent <custom-agent> consumes 4x Gemini quota per token in 1.5.17 vs 1.5.16 (Issue #1890). GitHub (google-antigravity/antigravity-cli). publicado 2026-11-26. https://github.com/google-antigravity/antigravity-cli/issues/1890 (verificado 2026-11-29; tier 3: official site)
2. Accelerating Development with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/genai-for-dev-antigravity-cli (verificado 2026-11-29; tier 3: official site)
3. Hands-on with Antigravity CLI. Google Codelabs. https://codelabs.developers.google.com/antigravity-cli-hands-on (verificado 2026-11-29; tier 3: official site)
4. Authoring Google Antigravity Skills. Google Codelabs. https://codelabs.developers.google.com/getting-started-with-antigravity-skills (verificado 2026-11-29; tier 3: official site)
5. Spec-Driven Development with Antigravity CLI - Structured Agent Workflows with Skills and MCP. Google Codelabs. https://codelabs.developers.google.com/sdd-agy-cli (verificado 2026-11-29; tier 3: official site)
6. Get Started with Antigravity on Google Cloud. Google Codelabs. https://codelabs.developers.google.com/get-started-with-antigravity-on-google-cloud (verificado 2026-11-29; tier 3: official site)
7. Google Antigravity. Google. https://antigravity.google/ (verificado 2026-11-29; tier 3: official site)

## Citar esta página

Mimirwiki. "Google Antigravity CLI." Versão da545f31, 2026-11-29. https://mimirwiki.com/pt/wiki/google-antigravity-cli
