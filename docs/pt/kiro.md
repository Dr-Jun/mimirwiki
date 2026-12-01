---
title: "Kiro"
subtitle: "Suíte de desenvolvimento de software com IA agêntica da Amazon Web Services abrangendo IDE, VS Code, CLI, Web, dispositivos móveis e Shared Kiro Crew"
canonical_url: https://mimirwiki.com/pt/wiki/kiro
language: pt
page_class: entity
revision_sha256: 837d913b8cc31741c9d1d881c5c91ba0bbd4a6374885ff44c82a50a44e32326e
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/kiro.md
  txt: https://mimirwiki.com/pt/wiki/kiro.txt
  json: https://mimirwiki.com/pt/wiki/kiro.json
  jsonld: https://mimirwiki.com/pt/wiki/kiro.jsonld
translations:
  en: https://mimirwiki.com/wiki/kiro
  ko: https://mimirwiki.com/ko/wiki/kiro
  ja: https://mimirwiki.com/ja/wiki/kiro
  zh: https://mimirwiki.com/zh/wiki/kiro
  es: https://mimirwiki.com/es/wiki/kiro
  de: https://mimirwiki.com/de/wiki/kiro
  fr: https://mimirwiki.com/fr/wiki/kiro
  ru: https://mimirwiki.com/ru/wiki/kiro
  it: https://mimirwiki.com/it/wiki/kiro
  hi: https://mimirwiki.com/hi/wiki/kiro
  ar: https://mimirwiki.com/ar/wiki/kiro
---

# Kiro

> Kiro é a suíte de desenvolvimento de software com IA agêntica da AWS em IDE, VS Code, CLI, Web, dispositivos móveis e Kiro Crew. Em 30 de novembro e 1º de dezembro de 2026, a AWS lançou o Shared Kiro Crew para espaços de trabalho em equipe com memória compartilhada e atribuição por usuário, sincronização de memória entre dispositivos e gerenciamento corporativo com disponibilidade geral contendo políticas Kiro Governance Language (KGL) e métricas OpenTelemetry.

Kiro é uma suíte de desenvolvimento de software com IA agêntica desenvolvida pela Amazon Web Services (AWS) que abrange um Kiro IDE independente, uma extensão nativa para Visual Studio Code, uma interface de linha de comando (CLI), Kiro Web, aplicativos para iOS e Android e um espaço de trabalho persistente para agentes chamado Kiro Crew. A plataforma combina desenvolvimento orientado por especificações, arquivos steering, integrações com Model Context Protocol (MCP), fluxos de trabalho e memória entre dispositivos para que agentes de IA possam planejar, implementar e testar código entre sessões. Em 30 de novembro e 1º de dezembro de 2026, durante o AWS re:Invent, a AWS apresentou o Shared Kiro Crew (versão 0.14.0) para colaboração em equipe, sincronização de memória em toda a conta entre clientes e disponibilidade geral do gerenciamento corporativo do Kiro com Kiro Governance Language (KGL) e observabilidade OpenTelemetry.

**Também conhecido como:** AWS Kiro, Kiro IDE, Kiro Crew

## Fatos principais

- **Desenvolvedor:** Amazon Web Services (AWS) [1]
- **Clientes suportados:** Kiro IDE, extensão do VS Code, CLI, Web, iOS, Android, Kiro Crew (em 2026-12-01) [1]
- **Shared Kiro Crew:** Versão 0.14.0 lançada de 30 de nov. a 1º de dez. de 2026 com chave de API Crew (em 2026-12-01) [2]
- **Governança corporativa:** Disponível em 1º de dez. de 2026 com política como código KGL e métricas OpenTelemetry (em 2026-12-01) [3]
- **Extensão do VS Code:** Disponibilidade geral em 20 de nov. de 2026 no macOS, Windows e Linux [6]

## Dados básicos

- **Desenvolvedor:** Amazon Web Services (AWS) [1]
- **Categoria:** Ambiente de desenvolvimento de software com IA agêntica [1]
- **Componentes principais:** Kiro IDE, Kiro for VS Code, Kiro CLI, Kiro Web, Móvel, Kiro Crew [1]
- **Formato do espaço:** Pasta .kiro compartilhada (especificações, arquivos steering, habilidades, hooks, MCP) [6]
- **Linguagem de políticas:** Kiro Governance Language (KGL) [3]
- **Observabilidade:** Métricas OpenTelemetry e eventos em tempo real com habilitação de VPC [3]

## Suíte de produtos Kiro e extensão do VS Code

**Kiro** é uma plataforma de desenvolvimento com IA da Amazon Web Services projetada para oferecer suporte tanto a alterações interativas rápidas (sessões vibe) quanto ao desenvolvimento estruturado orientado por especificações que traduz solicitações de recursos em requisitos, documentos de design e listas de tarefas rastreáveis.[1][6] Ao longo de 2026, a AWS expandiu o Kiro para incluir Kiro IDE, Kiro CLI, Kiro Web, Kiro para iOS e Android e Kiro Crew, além de bots persistentes do Kiro que mantêm seus próprios tópicos, memória e espaço de trabalho para tarefas contínuas como revisões de código e triagem de problemas.[1]

Em 20 de novembro de 2026, a AWS lançou o **Kiro for VS Code** em disponibilidade geral para macOS, Windows e Linux por meio do VS Code Marketplace e do Open VSX em todos os planos do Kiro sem alterar a cobrança.[6] O Kiro for VS Code lê a mesma pasta de projeto `.kiro` que o Kiro IDE, permitindo que as equipes compartilhem especificações, arquivos steering, habilidades, hooks, powers e configurações de servidores MCP entre editores.[6]

## Kiro Crew para equipes e espaços de trabalho compartilhados

Em 30 de novembro e 1º de dezembro de 2026, a AWS apresentou o **Shared Kiro Crew** (Kiro Crew versão 0.14.0), expandindo o Kiro Crew de um ambiente persistente para um único desenvolvedor para um espaço de trabalho compartilhado para toda uma equipe de engenharia.[1][2][5] Em um crew compartilhado, colegas compartilham memória, habilidades, agendamentos, webhooks, ferramentas conectadas, permissões de ferramentas e um orçamento de inferência, enquanto desenvolvedores individuais mantêm sessões privadas separadas para trabalho pessoal.[2]

Cada crew compartilhado é executado no hardware escolhido pelo cliente sob sua própria identidade usando uma chave de API Crew criada no Console da AWS, de modo que o uso é cobrado no assento do crew e não em um usuário individual.[5] Cada atribuição de tarefa, correção e aprovação dentro de um crew compartilhado é atribuída à pessoa que a realizou, e o Console da AWS exibe a integridade do crew, a última pulsação e a contagem de usuários conectados.[2][5]

## Sincronização de memória do Kiro em toda a conta

Após a introdução da memória local no Kiro IDE e na CLI em outubro de 2026, a AWS lançou a sincronização de memória do **Kiro** em toda a conta em 30 de novembro e 1º de dezembro de 2026.[4][5] Enquanto os arquivos steering armazenam regras explícitas criadas pelos desenvolvedores, a memória do Kiro registra convenções, comandos de repositório e correções aprendidas durante o trabalho.[4][6]

Com a sincronização de conta habilitada (incluindo sessões locais V3 da CLI 3.8.0 e Kiro IDE), as memórias acompanham o desenvolvedor entre máquinas, Kiro Web, Kiro para iOS e Android e Kiro Crew, e podem ser pesquisadas, filtradas, importadas, exportadas ou excluídas pelo Kiro Web.[4][5] Para perfis gerenciados pelo AWS IAM Identity Center ou por um provedor de identidade externo, um administrador deve primeiro habilitar a sincronização de memória da conta.[5]

## Gerenciamento corporativo do Kiro, KGL e observabilidade

Em 1º de dezembro de 2026, a AWS lançou o **gerenciamento corporativo do Kiro** em disponibilidade geral, habilitado por padrão para novos clientes do Kiro e disponível por adesão opcional no console do Kiro para clientes existentes.[3] O lançamento concentra-se em três áreas de governança: controles granulares em perfis, grupos e usuários; política como código por meio da **Kiro Governance Language (KGL)** e APIs; e visibilidade em tempo quase real por meio de métricas do **OpenTelemetry** e eventos em tempo real com habilitação de VPC.[3]

Os administradores podem permitir, negar ou exigir confirmação do desenvolvedor para modelos de IA específicos, registros e ferramentas MCP aprovados, busca e obtenção na web, comandos de shell, leituras e gravações de arquivos, distribuição de arquivos steering, subagentes, memória, sessões em nuvem, regras de sandbox, criação de chaves de API, login por código de dispositivo, registro de prompts e controles de custos.[3]

## Escopo do Kiro e detalhes não confirmados

Os recursos, números de versão e datas de lançamento neste artigo sobre o **Kiro** são baseados no AWS News Blog e em publicações oficiais do blog e changelogs do Kiro verificados em 1º de dezembro de 2026.[1][2][3][4][5][6] Taxas reais de adoção organizacional, benchmarks independentes de produtividade e preços por nível de assento corporativo para o Shared Kiro Crew permanecem não confirmados até 1º de dezembro de 2026.[2][5]

## Perguntas frequentes

### Como o Shared Kiro Crew gerencia o conhecimento da equipe, as permissões e o uso?

No Shared Kiro Crew, colegas compartilham memória, habilidades, agendamentos, webhooks, ferramentas conectadas e um orçamento de inferência em um espaço de trabalho, mantendo as sessões pessoais de agente separadas. Cada crew conecta-se com sua própria chave de API Crew e cobrança de assento no Console da AWS, e cada solicitação, correção e aprovação é registrada em nome do membro da equipe que a realizou. [2][5]

### Como o gerenciamento corporativo do Kiro aplica políticas organizacionais?

Com disponibilidade geral desde 1º de dezembro de 2026, o gerenciamento corporativo do Kiro permite aos administradores definir políticas de organização, grupo e usuário usando a Kiro Governance Language (KGL) e APIs. As políticas podem permitir, negar ou solicitar confirmação para modelos, servidores MCP, comandos de shell, acesso a arquivos, memória e controles de custos, combinados com métricas do OpenTelemetry e eventos em tempo real. [3]

### Qual é a diferença entre os arquivos steering do Kiro e a memória do Kiro?

Arquivos steering armazenam regras explícitas escritas e mantidas pelos desenvolvedores, enquanto a memória captura automaticamente preferências, comandos de repositório e correções descobertas durante as sessões. Desde 30 de novembro e 1º de dezembro de 2026, as memórias podem ser sincronizadas entre Kiro IDE, CLI, Web, aplicativos móveis e Kiro Crew. [4][5]

### As equipes podem misturar Kiro IDE e Visual Studio Code no mesmo projeto?

Sim. O Kiro for VS Code (em disponibilidade geral desde 20 de novembro de 2026 no macOS, Windows e Linux) lê a mesma pasta .kiro que o Kiro IDE, portanto especificações, arquivos steering, habilidades, hooks, powers e configurações de servidores MCP funcionam bidirecionalmente sem alterações. [6]

## Frases citáveis

- A AWS lançou o Kiro for VS Code em disponibilidade geral em 20 de novembro de 2026 para macOS, Windows e Linux, compartilhando a mesma pasta de projeto .kiro que o Kiro IDE. [6]
- O Shared Kiro Crew (versão 0.14.0) permite que uma equipe de engenharia compartilhe um espaço de trabalho persistente de agentes, memória, habilidades, ferramentas conectadas e orçamento de inferência, atribuindo cada ação ao seu autor. [2][5]
- Um Shared Kiro Crew conecta-se por meio de uma chave de API Crew configurada no Console da AWS e possui seu próprio assento faturado separado dos assentos individuais de desenvolvedor. [5]
- A sincronização de memória do Kiro em toda a conta conecta Kiro IDE, Kiro CLI (3.8.0), Kiro Web, Kiro para iOS e Android e Kiro Crew, exigindo habilitação pelo administrador para IAM Identity Center ou provedores de identidade externos. [4][5]
- O gerenciamento corporativo do Kiro atingiu disponibilidade geral em 1º de dezembro de 2026 com política como código Kiro Governance Language (KGL), controles granulares de perfil/grupo/usuário e observabilidade OpenTelemetry. [3]
- O gerenciamento corporativo do Kiro está habilitado por padrão para novos clientes do Kiro e disponível como opção no console para clientes existentes a partir de 1º de dezembro de 2026. [3]

## Linha do tempo

- 2026-10-01: A AWS introduz recursos de memória local no Kiro IDE e no Kiro CLI. [4]
- 2026-11-20: A AWS lança o Kiro for VS Code em disponibilidade geral no macOS, Windows e Linux por meio do VS Code Marketplace e do Open VSX. [6]
- 2026-11-30: No AWS re:Invent, a AWS revela o Shared Kiro Crew (0.14.0), a sincronização de memória do Kiro CLI 3.8.0 e o gerenciamento de memória do Kiro Web. [1][5]
- 2026-12-01: O Kiro publica lançamentos detalhados do Shared Kiro Crew, da sincronização de memória entre dispositivos e do gerenciamento corporativo do Kiro em disponibilidade geral com KGL e OpenTelemetry. [2][3][4]

## Fontes

1. AWS builds new paths from idea to app for developers. AWS News Blog. publicado 2026-11-30. https://aws.amazon.com/blogs/aws/aws-builds-new-paths-from-idea-to-app-for-developers/ (verificado 2026-12-01; tier 3: official site)
2. Shared Kiro Crew: one AI agent workspace for your whole team. Kiro (AWS). publicado 2026-12-01. https://kiro.dev/blog/crew-for-teams/ (verificado 2026-12-01; tier 3: official site)
3. Kiro enterprise management offers policy-as-code governance and OpenTelemetry observability. Kiro (AWS). publicado 2026-12-01. https://kiro.dev/blog/enterprise-management/ (verificado 2026-12-01; tier 3: official site)
4. Your memories now carry across Kiro and into Kiro Crew. Kiro (AWS). publicado 2026-12-01. https://kiro.dev/blog/memory/ (verificado 2026-12-01; tier 3: official site)
5. Changelog - Kiro. Kiro (AWS). publicado 2026-11-30. https://kiro.dev/changelog/ (verificado 2026-12-01; tier 3: official site)
6. Introducing Kiro for VS Code. Kiro (AWS). publicado 2026-11-20. https://kiro.dev/blog/kiro-for-vs-code/ (verificado 2026-12-01; tier 3: official site)

## Citar esta página

Mimirwiki. "Kiro." Versão 837d913b, 2026-12-01. https://mimirwiki.com/pt/wiki/kiro
