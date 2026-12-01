---
title: "AWS Transform"
subtitle: "Serviço agêntico de migração para a nuvem e modernização contínua de software da Amazon Web Services"
canonical_url: https://mimirwiki.com/pt/wiki/aws-transform
language: pt
page_class: entity
revision_sha256: 0e24aa04c6fa0fe8576b0f337f13e52f77d65d046d03b76a2b525f1851ecdf0c
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/aws-transform.md
  txt: https://mimirwiki.com/pt/wiki/aws-transform.txt
  json: https://mimirwiki.com/pt/wiki/aws-transform.json
  jsonld: https://mimirwiki.com/pt/wiki/aws-transform.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-transform
  ko: https://mimirwiki.com/ko/wiki/aws-transform
  ja: https://mimirwiki.com/ja/wiki/aws-transform
  zh: https://mimirwiki.com/zh/wiki/aws-transform
  es: https://mimirwiki.com/es/wiki/aws-transform
  de: https://mimirwiki.com/de/wiki/aws-transform
  fr: https://mimirwiki.com/fr/wiki/aws-transform
  ru: https://mimirwiki.com/ru/wiki/aws-transform
  it: https://mimirwiki.com/it/wiki/aws-transform
  hi: https://mimirwiki.com/hi/wiki/aws-transform
  ar: https://mimirwiki.com/ar/wiki/aws-transform
---

# AWS Transform

> AWS Transform é um serviço da AWS para migração de cargas legadas para a nuvem, modernização de mainframe e Windows, e remediação contínua de dívida técnica em repositórios GitHub, GitLab e Bitbucket. A modernização contínua alcançou disponibilidade geral em 3 de agosto de 2026, e as atualizações do re:Invent de novembro de 2026 adicionaram migração centrada em aplicações, vínculos a eventos de ciclo de vida do AWS Health, uma prévia do agente de compilação de mainframe e suporte ao Amazon EBS Adaptive Volumes (gp3a e io2a) em 30 de novembro de 2026.

AWS Transform é um serviço agêntico de migração para a nuvem e modernização de software da Amazon Web Services (AWS) que ajuda empresas a migrar cargas de trabalho legadas de data centers, modernizar aplicações de mainframe e Windows, e analisar e remediar continuamente a dívida técnica em repositórios de código. Em 15 de junho de 2026, a AWS apresentou uma prévia da modernização contínua no AWS Transform, que alcançou disponibilidade geral em 3 de agosto de 2026 nas regiões da AWS com suporte e integração para repositórios GitHub, GitLab e Bitbucket. Antes e durante o AWS re:Invent em novembro de 2026, a AWS ampliou o AWS Transform com migração centrada em aplicações ao longo de todo o ciclo de vida, integração via OAuth e vinculação a eventos de ciclo de vida do AWS Health, uma prévia do agente de compilação para modernização de mainframe compatível com agentes de codificação do Model Context Protocol (MCP) e suporte ao Amazon EBS Adaptive Volumes para instâncias de teste e transição de migração.

**Também conhecido como:** Amazon Web Services Transform, Modernização contínua do AWS Transform

## Fatos principais

- **Provedor:** Amazon Web Services (AWS) [5]
- **Modernização contínua:** Prévia em 15 de junho de 2026; disponibilidade geral em 3 de agosto de 2026 [5]
- **Hospedagens de código compatíveis:** GitHub, GitLab e Bitbucket (com integração OAuth) (em 2026-12-01) [1]
- **Atualização de 29 de nov. de 2026:** Agente de compilação de modernização de mainframe (prévia, compatível com MCP) (em 2026-12-01) [2]
- **Atualização de 30 de nov. de 2026:** Amazon EBS Adaptive Volumes (gp3a, io2a) para testes e transição (em 2026-12-01) [2]

## Dados básicos

- **Desenvolvedor:** Amazon Web Services (AWS) [5]
- **Categoria do serviço:** Migração para a nuvem e modernização contínua de código [6]
- **Cargas de trabalho principais:** Migrações de data centers, mainframe, Windows e bases de código corporativas [6]
- **Conectores de repositórios:** Organizações do GitHub, grupos do GitLab, espaços de trabalho do Bitbucket [5]
- **Interfaces:** Aplicação web, CLI, Kiro Power e agentes de codificação compatíveis com MCP [2]
- **Integração de segurança:** AWS Security Agent e eventos planejados de ciclo de vida (PLE) do AWS Health [1]

## Recursos de modernização contínua do AWS Transform

O **AWS Transform** introduziu a modernização contínua em prévia em 15 de junho de 2026 e a lançou em disponibilidade geral em 3 de agosto de 2026 em todas as regiões da AWS onde o AWS Transform tem suporte.[5][6] O recurso se conecta a organizações do GitHub, grupos do GitLab e espaços de trabalho do Bitbucket para executar análises sob demanda ou agendadas em repositórios corporativos em busca de dívida técnica, problemas de segurança (integrados ao AWS Security Agent), prontidão agêntica, prontidão para modernização e critérios personalizados.[5][6]

Quando há remediação disponível, o **AWS Transform** executa a análise e as alterações de código dentro da conta da AWS do cliente e abre pull requests ou merge requests com atualizações validadas para revisão humana.[5] Antes do AWS re:Invent, em 19 de novembro de 2026, a AWS simplificou a integração inicial com conexões OAuth e criação automática de funções de execução, consolidou as remediações em um único pull request por repositório, adicionou definições de transformação personalizadas (habilidades) e integrou eventos planejados de ciclo de vida (PLE) do **AWS Health**, como avisos de fim de suporte de runtimes do AWS Lambda, diretamente ao código afetado.[1]

## Migração centrada em aplicações e agente de compilação de mainframe do AWS Transform

Em 19 de novembro de 2026, a AWS ampliou o **AWS Transform** com migração centrada em aplicações ao longo de todo o ciclo de vida, permitindo que as equipes descubram limites e dependências de aplicações, planejem, migrem, validem e acompanhem aplicações de negócios em vez de gerenciar servidores individuais isoladamente.[4]

Em 29 de novembro de 2026, o **AWS Transform for mainframe** lançou uma prévia do agente de compilação de modernização sem custo adicional nas regiões compatíveis.[2] A partir de requisitos aprovados e de uma arquitetura revisada por arquitetos, o agente automatiza a construção de uma única função de negócio ou de uma aplicação totalmente modernizada, entrega o código gerado e um relatório de cobertura de requisitos no Amazon S3, e pode ser acionado pela aplicação web do AWS Transform, Kiro, Claude Code, OpenAI Codex, Cursor ou qualquer agente de codificação compatível com o Model Context Protocol (MCP).[2]

## Suporte do AWS Transform ao Amazon EBS Adaptive Volumes

De acordo com o registro oficial de alterações do **AWS Transform** em 30 de novembro de 2026, o AWS Transform for migrations adicionou suporte ao **Amazon EBS Adaptive Volumes** para instâncias de teste e transição de migração.[2][3] As equipes podem escolher os tipos de volume General Purpose SSD Adaptive (`gp3a`) ou Provisioned IOPS SSD Adaptive (`io2a`) diretamente nos modelos de execução para que a cobrança acompanhe o armazenamento efetivamente usado, em vez da capacidade provisionada.[2]

A cobertura da indústria sobre o AWS re:Invent 2026 feita pela IT Pro destacou o lançamento como parte da iniciativa mais ampla da AWS de modernização corporativa durante a conferência.[7]

## Escopo e detalhes não confirmados do AWS Transform

Os cronogramas de recursos e detalhes técnicos deste artigo sobre o **AWS Transform** baseiam-se em anúncios do AWS DevOps Blog, publicações do AWS What's New, no registro de alterações e histórico de documentos do Guia do Usuário do AWS Transform e em reportagens da IT Pro verificadas em 1 de dezembro de 2026.[1][2][3][4][5][6][7] Resultados de migração específicos de clientes, comparativos independentes de economia de custos e datas de disponibilidade geral para a prévia do agente de compilação de modernização de mainframe permanecem não confirmados até 1 de dezembro de 2026.[2]

## Perguntas frequentes

### Quanto da migração e da gestão de dívida técnica o AWS Transform pode automatizar?

O AWS Transform automatiza a análise de dívida técnica, segurança e prontidão em todo o repositório sob demanda ou de forma agendada, gera pull requests de remediação validados na conta AWS do cliente para revisão humana, agrupa servidores em fluxos de trabalho de migração centrados em aplicações e, em prévia, compila código de mainframe modernizado com relatórios de cobertura de requisitos. [1][2][4][5]

### Quando a modernização contínua do AWS Transform alcançou disponibilidade geral?

A AWS anunciou a modernização contínua em prévia em 15 de junho de 2026 e a lançou em disponibilidade geral em 3 de agosto de 2026 em todas as regiões da AWS onde o AWS Transform tem suporte. [5][6]

### O que o AWS Transform adicionou em 29 e 30 de novembro de 2026?

Em 29 de novembro de 2026, o AWS Transform for mainframe adicionou uma prévia do agente de compilação de modernização compatível com a aplicação web, Kiro e agentes de codificação compatíveis com MCP. Em 30 de novembro de 2026, o AWS Transform for migrations adicionou suporte ao Amazon EBS Adaptive Volumes (gp3a e io2a) para instâncias de teste e transição. [2]

### Quais plataformas de código-fonte e ferramentas de desenvolvimento se integram ao AWS Transform?

A modernização contínua do AWS Transform conecta-se ao GitHub, GitLab e Bitbucket via OAuth. Os desenvolvedores também podem atuar por meio da aplicação web do AWS Transform, da CLI, do Kiro Power e de agentes de codificação compatíveis com MCP. [1][2][5]

## Frases citáveis

- A AWS apresentou a modernização contínua no AWS Transform em prévia em 15 de junho de 2026 e a tornou geralmente disponível em 3 de agosto de 2026. [5][6]
- A modernização contínua do AWS Transform conecta-se ao GitHub, GitLab e Bitbucket via OAuth e abre pull requests ou merge requests com remediações validadas executadas na conta AWS do cliente. [1][5]
- Em 19 de novembro de 2026, o AWS Transform adicionou migração centrada em aplicações abrangendo descoberta, planejamento, migração, validação e acompanhamento, além da integração de eventos planejados de ciclo de vida do AWS Health. [1][4]
- Em 29 de novembro de 2026, o AWS Transform for mainframe lançou sem custo extra uma prévia do agente de compilação de modernização que envia código e um relatório de cobertura para o Amazon S3. [2]
- O agente de compilação de mainframe do AWS Transform pode ser acionado pela aplicação web do AWS Transform, Kiro, Claude Code, OpenAI Codex, Cursor ou qualquer agente de codificação compatível com MCP. [2]
- Em 30 de novembro de 2026, o AWS Transform for migrations adicionou suporte ao Amazon EBS Adaptive Volumes (gp3a e io2a) em modelos de execução para instâncias de teste e transição. [2]

## Linha do tempo

- 2026-06-15: A AWS anuncia a prévia da modernização contínua no AWS Transform para detecção e remediação autônomas de dívida técnica. [6]
- 2026-08-03: A modernização contínua do AWS Transform alcança disponibilidade geral nas regiões da AWS compatíveis. [5]
- 2026-11-19: A AWS revela atualizações do re:Invent 2026, incluindo migração centrada em aplicações, integração de repositórios via OAuth, habilidades personalizadas e integração com eventos de ciclo de vida do AWS Health. [1][4]
- 2026-11-29: O AWS Transform for mainframe lança uma prévia do agente de compilação de modernização compatível com agentes de codificação MCP. [2]
- 2026-11-30: O AWS Transform for migrations adiciona suporte ao Amazon EBS Adaptive Volumes (gp3a e io2a) para instâncias de teste e transição. [2]

## Fontes

1. What's new in AWS Transform - continuous modernization for re:Invent 2026. AWS DevOps & Developer Productivity Blog. publicado 2026-11-19. https://aws.amazon.com/blogs/devops/whats-new-in-aws-transform-continuous-modernization-for-reinvent-2026/ (verificado 2026-12-01; tier 3: official site)
2. Change log - AWS Transform. AWS Documentation. publicado 2026-11-30. https://docs.aws.amazon.com/transform/latest/userguide/change-log.html (verificado 2026-12-01; tier 3: official site)
3. Document history for the AWS Transform User Guide. AWS Documentation. publicado 2026-11-29. https://docs.aws.amazon.com/transform/latest/userguide/doc-history.html (verificado 2026-12-01; tier 3: official site)
4. AWS Transform extends application-centric migration across the lifecycle. Amazon Web Services. publicado 2026-11-19. https://aws.amazon.com/about-aws/whats-new/2026/11/aws-transform-application-centric-migration/ (verificado 2026-12-01; tier 3: official site)
5. AWS Transform continuous modernization is now generally available. Amazon Web Services. publicado 2026-08-03. https://aws.amazon.com/about-aws/whats-new/2026/7/aws-transform-continuous-general-available/ (verificado 2026-12-01; tier 3: official site)
6. AWS launches a new continuous modernization capability in AWS Transform. Amazon Web Services. publicado 2026-06-15. https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-continuous-modernization/ (verificado 2026-12-01; tier 3: official site)
7. AWS has a chance to showcase its maturity at re:Invent 2026. IT Pro. publicado 2026-11-30. https://www.itpro.com/it-infrastructure/cloud-platforms/aws-has-a-chance-to-showcase-its-maturity-at-re-invent-2026 (verificado 2026-12-01; tier 2: academic or news)

## Citar esta página

Mimirwiki. "AWS Transform." Versão 0e24aa04, 2026-12-01. https://mimirwiki.com/pt/wiki/aws-transform
