---
title: "Grok Bot"
subtitle: "Produto de agente de IA corporativo que executa rotinas e habilidades no Slack, Microsoft Teams e aplicativos empresariais conectados"
canonical_url: https://mimirwiki.com/pt/wiki/grok-bot
language: pt
page_class: entity
revision_sha256: b0eb89de87dee07227eb423daa588eef4e18d09f94fe35b5ff0fa1674ddbfeb3
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/grok-bot.md
  txt: https://mimirwiki.com/pt/wiki/grok-bot.txt
  json: https://mimirwiki.com/pt/wiki/grok-bot.json
  jsonld: https://mimirwiki.com/pt/wiki/grok-bot.jsonld
translations:
  en: https://mimirwiki.com/wiki/grok-bot
  ko: https://mimirwiki.com/ko/wiki/grok-bot
  ja: https://mimirwiki.com/ja/wiki/grok-bot
  zh: https://mimirwiki.com/zh/wiki/grok-bot
  es: https://mimirwiki.com/es/wiki/grok-bot
  de: https://mimirwiki.com/de/wiki/grok-bot
  fr: https://mimirwiki.com/fr/wiki/grok-bot
  ru: https://mimirwiki.com/ru/wiki/grok-bot
  it: https://mimirwiki.com/it/wiki/grok-bot
  hi: https://mimirwiki.com/hi/wiki/grok-bot
  ar: https://mimirwiki.com/ar/wiki/grok-bot
---

# Grok Bot

> No Grok Bot 1.4.0 (lançado em 30 de novembro de 2026), a Grok adicionou gatilhos de eventos e filtros para que as rotinas iniciem imediatamente quando chega um e-mail, mensagem no Slack, atualização no GitHub ou webhook, em vez de consultar em horários fixos. A versão 1.6.0 veio em seguida em 1º de dezembro de 2026 com aprimoramentos em rotinas e chamadas de voz, enquanto a cobertura da mídia apontou que os gatilhos de eventos foram liberados em etapas a partir de 10% dos usuários. A documentação oficial detalha os gatilhos de aplicativos compatíveis e observa que mensagens diretas no Slack não disparam gatilhos instantâneos, usando verificações em intervalos. A conclusão total da distribuição e a disponibilidade por plano permanecem sem confirmação.

Grok Bot (também escrito GrokBot) é um produto de agente de IA para o ambiente de trabalho que se conecta a ferramentas como Slack, Microsoft Teams, Gmail e GitHub para executar fluxos de trabalho pessoais e de equipe em várias etapas usando computadores na nuvem, habilidades reutilizáveis e rotinas automatizadas.

**Também conhecido como:** GrokBot

## Fatos principais

- **Tipo de produto:** Agente de IA corporativo para indivíduos e equipes [1]
- **Atualização principal:** v1.4.0 (30 nov 2026) adicionou gatilhos de eventos e filtros [2]
- **Versão mais recente:** v1.6.0 (1º de dezembro de 2026) [2]
- **Apps com gatilhos:** Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, webhooks [3]
- **Limitação relevante:** DMs do Slack usam checagens por intervalo, não gatilho instantâneo [3]

## Dados básicos

- **Nome do produto:** Grok Bot (GrokBot) [1]
- **Categoria:** Agente de IA corporativo / automação de fluxos [1]
- **Interfaces:** Chat, chamadas de voz, notas de voz, Slack, Microsoft Teams [5]
- **Modelo de execução:** Computador na nuvem por Bot; habilidades e rotinas; MCP/API [5]
- **Lançamento dos gatilhos:** v1.4.0 (30 de novembro de 2026) [2]
- **Versão seguinte:** v1.6.0 (1º de dezembro de 2026) [2]
- **Serviços com gatilho:** Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, e-mail do Bot, webhooks [3]
- **Status da distribuição:** Liberação gradual relatada (10% inicial, em expansão) [7]

## Visão geral do Grok Bot e design do agente corporativo

O Grok Bot é um produto proativo de agente de IA para o ambiente de trabalho projetado para atuar ao lado de pessoas e equipes dentro de aplicativos cotidianos de comunicação e produtividade, como Slack, Microsoft Teams, Google Drive, Google Agenda, Gmail e Notion. Segundo a documentação oficial, cada Bot tem acesso ao seu próprio computador na nuvem para operar sites e aplicações corporativas, oferece suporte a ferramentas personalizadas via MCP ou APIs e pode colaborar com outros Bots em canais compartilhados.[1][5]

Os usuários interagem com o Grok Bot principalmente por chat, chamadas de voz ou notas de voz, e também podem convidar um Bot para reuniões no Google Meet, Zoom ou Teams. Em um estudo de caso de 16 de novembro de 2026, a fornecedora descreveu a implantação de cinco Team Bots com escopo definido na SpaceXSI para conduzir funções contábeis de ponta a ponta (Provisioning, Billing, Billing Support, Cash Applications e Collections), escalando para humanos apenas quando julgamento ou aprovação é necessário.[1][6]

## Habilidades, rotinas e fluxos por demonstração no Grok Bot

O Grok Bot organiza tarefas repetíveis em torno de dois elementos centrais: habilidades (skills) e rotinas (routines). Uma habilidade armazena instruções reutilizáveis, entradas obrigatórias, etapas de validação, formatos de saída e limites de aprovação, podendo ficar em uma biblioteca privada compartilhada entre os Bots de um usuário ou ser publicada para colegas de equipe após a inclusão de uma descrição.[4]

Uma rotina transforma uma solicitação no chat ou um fluxo salvo em um trabalho automatizado executado conforme um agendamento ou em resposta a um evento. Os usuários também podem ensinar fluxos de trabalho no navegador por demonstração usando o recurso Teach a task, em vez de escrever cada etapa em texto.[1][4]

## Gatilhos de eventos e limites técnicos do Grok Bot 1.4.0

De acordo com o registro oficial de alterações do Grok Bot, a versão 1.4.0 (datada de 30 de novembro de 2026) introduziu gatilhos de rotina baseados em eventos e filtros condicionais, além de permissões de compra em rotinas com limites de gasto. Em vez de despertar em um intervalo fixo de consulta (como verificar a caixa de entrada a cada 15 minutos), uma rotina acionada por evento só é executada quando um evento compatível chega, reduzindo a latência e evitando o gasto de créditos de uso em verificações vazias.[2][7]

A documentação oficial de gatilhos de rotina lista suporte a eventos instantâneos para Slack, GitHub, Microsoft Teams, Linear, Sentry, PagerDuty, Gmail, a própria caixa de e-mail do Bot e webhooks, além de verificações agendadas e monitoramento de aplicativos ou páginas web. A documentação especifica restrições importantes: os gatilhos agem apenas sobre novas atividades, um gatilho do Gmail ou de monitoramento de aplicativo deve ser o único gatilho de uma rotina, e os gatilhos do Slack não conseguem ouvir mensagens diretas (DMs), de modo que os Bots continuam verificando DMs do Slack em intervalos periódicos. A versão 1.6.0, em 1º de dezembro de 2026, adicionou tratamento de contingência quando o gatilho do Gmail de uma rotina não consegue ler mensagens.[2][3]

## Liberação gradual do Grok Bot e itens sem confirmação

Em 1º de dezembro de 2026, o TeslaNorth relatou que a SpaceX Super Intelligence estava distribuindo progressivamente os gatilhos de eventos do Grok Bot 1.4.0, citando slides de lançamento que mencionavam uma liberação inicial de 10% e declarações de Eric Zakariasson de que a distribuição estava se expandindo rapidamente e que os usuários podiam pedir ao seu Bot para atualizar rotinas existentes.[7]

Em 2 de dezembro de 2026, o prazo exato para atingir 100% de disponibilidade nas contas e o detalhamento do acesso aos gatilhos de eventos por plano de assinatura ainda não haviam sido confirmados oficialmente. Da mesma forma, relatos informais da comunidade descrevendo a migração manual de tarefas ou habilidades entre o Grok Bot e outras plataformas de agentes, como o OpenBot, não comprovam compatibilidade oficial entre plataformas nem suporte automatizado de migração.[7]

## Perguntas frequentes

### O que mudou no Grok Bot 1.4.0?

Lançado em 30 de novembro de 2026, o Grok Bot 1.4.0 trouxe gatilhos de eventos e filtros para que as rotinas comecem imediatamente quando ocorre um evento em aplicativos conectados, em vez de depender de agendamentos fixos de consulta, além de permissões opcionais de compra em rotinas. [2]

### Quais serviços têm suporte a gatilhos de eventos instantâneos no Grok Bot?

A documentação oficial do Grok Bot lista Slack, GitHub, Microsoft Teams, Linear, Sentry, PagerDuty, Gmail, a própria caixa de e-mail do Bot e webhooks como gatilhos de eventos, além de gatilhos agendados e monitoramento de aplicativos ou páginas web. [3]

### Mensagens diretas no Slack disparam rotinas do Grok Bot instantaneamente?

Não. A documentação oficial informa que os gatilhos do Slack não conseguem ouvir mensagens diretas, portanto o Grok Bot verifica mensagens diretas do Slack em intervalos periódicos. [3]

### Os gatilhos de eventos do Grok Bot já estão disponíveis para todos os usuários?

A cobertura da imprensa em 1º de dezembro de 2026 informou que os gatilhos de eventos começaram a ser liberados para 10% dos usuários e estavam em expansão, mas a data de conclusão total e a disponibilidade por plano permanecem sem confirmação. [7]

## Frases citáveis

- O Grok Bot se conecta a ferramentas corporativas como Slack, Microsoft Teams, Google Drive, Gmail e Notion, oferecendo a cada Bot um computador na nuvem e suporte a MCP/API. [1][5]
- O Grok Bot 1.4.0 (30 de novembro de 2026) introduziu gatilhos de eventos e filtros para que as rotinas executem quando eventos chegam, em vez de gastar uso em verificações agendadas. [2][7]
- A documentação oficial lista Slack, GitHub, Teams, Linear, Sentry, PagerDuty, Gmail, e-mail do Bot e webhooks como gatilhos, e afirma que os gatilhos do Slack não ouvem mensagens diretas. [3]
- O Grok Bot organiza instruções reutilizáveis como habilidades privadas ou publicadas para a equipe e execuções automatizadas como rotinas. [4]
- Um estudo de caso de 16 de novembro de 2026 descreveu cinco Team Bots na SpaceXSI atuando em Provisioning, Billing, Billing Support, Cash Applications e Collections com pontos de aprovação humana. [6]
- O Grok Bot 1.6.0 (1º de dezembro de 2026) adicionou comportamento de contingência quando um gatilho do Gmail não consegue ler e-mails, enquanto a mídia relatou a liberação dos gatilhos da versão 1.4.0 a partir de 10% dos usuários. [2][7]

## Linha do tempo

- 2026-11-16: A Grok publica um estudo de caso contábil detalhando cinco Team Bots executando fluxos contábeis completos com etapas de aprovação humana na SpaceXSI. [6]
- 2026-11-30: O Grok Bot 1.4.0 é lançado com gatilhos de rotina baseados em eventos, filtros condicionais e permissões de compra em rotinas. [2]
- 2026-12-01: O Grok Bot 1.6.0 é lançado com contingência para gatilho do Gmail e correções em chamadas de voz, enquanto a mídia relata a expansão gradual dos gatilhos de eventos. [2][7]

## Fontes

1. Grok Bot: AI teammates that get work done. Grok. https://grok.com/product/bot (verificado 2026-12-02; tier 3: official site)
2. Grok Bot Changelog (v1.4.0 and v1.6.0). Grok. publicado 2026-11-30. https://grok.com/product/bot/changelog#v1.4.0 (verificado 2026-12-02; tier 3: official site)
3. Routine Triggers - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/routine-triggers (verificado 2026-12-02; tier 3: official site)
4. Skills, Routines, and Automations - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/skills-routines-and-automations (verificado 2026-12-02; tier 3: official site)
5. Grok Bot Overview - Grok Bot Documentation. Grok Docs. https://docs.grok.com/grok-bot/overview (verificado 2026-12-02; tier 3: official site)
6. Building an accounting team with Grok Bot. Grok. publicado 2026-11-16. https://grok.com/news/grok-bot-accounting (verificado 2026-12-02; tier 3: official site)
7. Grok Bot Can Now Act When an Email or Slack Message Arrives. TeslaNorth. publicado 2026-12-01. https://teslanorth.com/2026/12/01/grok-bot-event-triggers-routines/ (verificado 2026-12-02; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Grok Bot." Versão b0eb89de, 2026-12-02. https://mimirwiki.com/pt/wiki/grok-bot
