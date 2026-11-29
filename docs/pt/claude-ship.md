---
title: "Claude Ship"
subtitle: "Conjunto de agentes da Anthropic para revisar, corrigir e aprovar pull requests no GitHub"
canonical_url: https://mimirwiki.com/pt/wiki/claude-ship
language: pt
page_class: entity
revision_sha256: 13d98e1abe93d426820bd75e90c661fd2285c5153976023de25b1cb810dfd685
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/pt/wiki/claude-ship.md
  txt: https://mimirwiki.com/pt/wiki/claude-ship.txt
  json: https://mimirwiki.com/pt/wiki/claude-ship.json
  jsonld: https://mimirwiki.com/pt/wiki/claude-ship.jsonld
translations:
  en: https://mimirwiki.com/wiki/claude-ship
  ko: https://mimirwiki.com/ko/wiki/claude-ship
  ja: https://mimirwiki.com/ja/wiki/claude-ship
  zh: https://mimirwiki.com/zh/wiki/claude-ship
  es: https://mimirwiki.com/es/wiki/claude-ship
  de: https://mimirwiki.com/de/wiki/claude-ship
  fr: https://mimirwiki.com/fr/wiki/claude-ship
  ru: https://mimirwiki.com/ru/wiki/claude-ship
  it: https://mimirwiki.com/it/wiki/claude-ship
  hi: https://mimirwiki.com/hi/wiki/claude-ship
  ar: https://mimirwiki.com/ar/wiki/claude-ship
---

# Claude Ship

> O Claude Ship é o conjunto de três agentes da Anthropic para pull requests no GitHub, disponível nos planos Claude Team e Enterprise: Code Review (disponibilidade geral), PR Steward (beta pública) e Claude Approvals (beta pública). Anunciado em 2026-11-23, automatiza os achados de revisão de código, os commits de correção e as verificações de aprovação baseadas em políticas, deixando a aplicação das regras de merge para as configurações do repositório e as regras do GitHub.

Claude Ship é um conjunto de agentes de IA desenvolvido pela Anthropic para revisar pull requests no GitHub, enviar correções a eles e avaliar políticas de aprovação. Anunciado em 2026-11-23, o Claude Ship reúne três agentes: Code Review (com disponibilidade geral desde 2026-10-15), PR Steward (beta pública) e Claude Approvals (beta pública). O Claude Ship está disponível para os planos Claude Team e Enterprise e funciona em conjunto com as configurações do repositório e os controles de proteção de branch ou de rulesets do GitHub.

**Também conhecido como:** Agentes do Claude Ship, /ship

## Fatos principais

- **Desenvolvedor:** Anthropic [1]
- **Data do anúncio:** 2026-11-23 [1]
- **Status dos componentes:** Code Review: disponibilidade geral; PR Steward e Claude Approvals: beta pública (em 2026-11-24) [1]
- **Planos elegíveis:** Planos Claude Team e Enterprise no GitHub (em 2026-11-24) [4]

## Dados básicos

- **Desenvolvedor:** Anthropic [1]
- **Anunciado em:** 2026-11-23 [1]
- **Componentes:** Code Review, PR Steward, Claude Approvals [4]
- **Status do Code Review:** Disponibilidade geral (desde 2026-10-15; prévia de pesquisa em 2026-03-09) (em 2026-11-24) [3]
- **Status do PR Steward:** Beta pública (em 2026-11-24) [5]
- **Status do Claude Approvals:** Beta pública (em 2026-11-24) [6]
- **Plataforma:** GitHub (github.com; GitHub Enterprise Server com suporte para Code Review e PR Steward) (em 2026-11-24) [5]
- **Planos:** Claude Team e Enterprise (em 2026-11-24) [4]
- **Modelo de cobrança:** Cobrança por uso de tokens; o Claude Approvals não tem taxa base, mas os classificadores de políticas e as Code Reviews acionadas são cobrados por tokens (em 2026-11-24) [1]
- **Ponto de entrada na CLI:** Comando /ship no Claude Code [4]

## Visão geral do Claude Ship e histórico de lançamentos

O Claude Ship é um conjunto de agentes da [Anthropic](https://mimirwiki.com/pt/wiki/anthropic) projetados para conduzir pull requests do GitHub por revisão, correções e verificações de aprovação baseadas em políticas.[1][4] A Anthropic anunciou o Claude Ship em 2026-11-23, combinando seu produto Code Review já existente com dois novos agentes em beta pública, o PR Steward e o Claude Approvals.[1] Os veículos de tecnologia independentes TechCrunch e The Verge noticiaram o lançamento no mesmo dia.[11][12]

O Code Review é anterior ao lançamento mais amplo do Claude Ship: a Anthropic o introduziu em prévia de pesquisa para organizações Team e Enterprise em 2026-03-09 e anunciou sua disponibilidade geral em 2026-10-15.[2][3] Em 2026-11-24, o Code Review está em disponibilidade geral, enquanto o PR Steward e o Claude Approvals permanecem em beta pública, sem data anunciada para disponibilidade geral.[1][5][6] Os desenvolvedores também podem invocar `/ship` no Claude Code em pull requests individuais para enviar alterações, abrir um pull request, executar uma revisão e tratar comentários de revisão e verificações com falha.[1][4]

## Agentes do Claude Ship e fluxo de trabalho de pull requests

O Claude Ship divide o tratamento de pull requests entre três agentes que podem ser executados automaticamente em repositórios configurados.[1][4]

- **Code Review** analisa um pull request em relação à base de código ao redor por meio de vários agentes em paralelo, verifica os achados para filtrar falsos positivos, classifica os problemas por gravidade e publica um comentário de visão geral e comentários em linha nas linhas afetadas.[2][4] Os administradores podem selecionar os níveis de revisão `Quick`, `Standard` (padrão) ou `Deep` por repositório.[3] A Anthropic afirmou na disponibilidade geral que a maioria das revisões terminava em 6 a 10 minutos, contra cerca de 20 minutos durante a prévia de pesquisa.[2][3] Na equipe do Claude Code, a Anthropic relatou que os pull requests mesclados mais que dobraram de junho a setembro de 2026, enquanto a fração revertida caiu mais de 40%.[1]
- **PR Steward** monitora pull requests abertos em uma sessão na nuvem e envia commits para resolver verificações de CI com falha causadas por código alterado, conflitos de merge, comentários de revisão de pessoas ou de ferramentas de revisão como o Code Review, e a verificação do Claude Approvals.[1][5] Após cada envio, o PR Steward publica um comentário descrevendo o que mudou e como desfazer a mudança.[1] Os desenvolvedores podem orientar o PR Steward comentando `@claude` com instruções, ou interrompê-lo comentando `@claude stop` ou removendo o rótulo `claude-pr-steward-watching`.[1][5] Por padrão, o PR Steward ignora pull requests em rascunho, pull requests de forks, pull requests abertos por bots e autores sem acesso de escrita.[5] A documentação do produto afirma que o PR Steward foi projetado para não aprovar nem mesclar pull requests.[4][5]
- **Claude Approvals** avalia pull requests com base em um arquivo de política do repositório armazenado em `.claude/approvals.yml` e adiciona uma verificação de status `Claude Approvals` informando quem ainda precisa aprovar.[6] As regras da política podem especificar padrões de caminhos de arquivos, o número de vagas de aprovação humana exigidas, se o Claude apenas comenta ou pode publicar uma revisão de aprovação, e condições baseadas em fatos do pull request ou em classificadores em linguagem natural.[1][6] As condições não podem ler resultados de CI, por isso as verificações de CI devem continuar como verificações obrigatórias separadas no GitHub.[6] A Anthropic recomenda começar as políticas no modo `observe`, no qual a verificação informa o que a política decidiria sem bloquear merges.[1][6]

## Claude Ship e controles de merge do GitHub

O Claude Ship depende das configurações do repositório e dos controles de governança do GitHub para determinar o que pode ser efetivamente mesclado.[4] A Anthropic observa em sua documentação que o Claude Ship usa IA e pode deixar passar bugs, vulnerabilidades de segurança ou outros problemas, e aconselha as organizações a usar proteção de branch para exigir as aprovações desejadas antes do merge.[4]

No Claude Approvals, a verificação bloqueia um merge somente quando configurada como verificação obrigatória no GitHub, e normalmente não no modo observe.[4][6] A documentação também alerta que um pull request pode ser mesclado sem revisão de outro humano se a verificação não for obrigatória, se uma regra permitir que o autor ocupe a única vaga (`seats: 1`) ou definir `seats: 0`, se o GitHub contar a aprovação do Claude para uma única aprovação obrigatória, ou se uma regra permitir que o Claude aprove sem exigir que o Code Review seja aprovado antes.[6] Além disso, adicionar um arquivo de política `.claude/approvals.yml` interrompe as Code Reviews automáticas em arquivos cobertos, a menos que uma regra liste explicitamente `claude/code_review`.[6]

No lado do GitHub, a aplicação do merge ocorre por meio de recursos da plataforma, como as filas de merge de pull requests (disponíveis em geral desde 2023-07-12), as regras de revisores obrigatórios para rulesets de repositório (disponíveis em geral desde 2026-02-17, com suporte a aprovações por equipe e padrões de caminho com negação `!`) e a migração automática das regras clássicas de proteção de branch para rulesets de repositório (lançada em 2026-08-11).[8][9][10]

## Disponibilidade, configuração e cobrança do Claude Ship

O Claude Ship está disponível para os planos Claude Team e Enterprise em repositórios do GitHub desde 2026-11-24.[1][4] Um Owner na organização Claude ativa o Code Review e o PR Steward em Configurações da organização > Claude Ship no claude.ai, conecta uma conta do GitHub e vincula o GitHub App do Claude instalado por um proprietário da organização no GitHub; as revisões são executadas na infraestrutura da Anthropic sem adicionar arquivos de workflow aos repositórios.[5][7] O Claude Approvals é ativado quando os pré-requisitos são atendidos e alguém com permissão de merge adiciona `.claude/approvals.yml` ao branch padrão, embora um Owner da organização Claude possa desativar o Approvals em toda a organização.[1][6]

| Agente | Status (em 2026-11-24) | Ambiente GitHub | Exclusões de conformidade |
| --- | --- | --- | --- |
| Code Review | Disponibilidade geral | github.com e GitHub Enterprise Server | Zero Data Retention, configuração HIPAA, CMEK |
| PR Steward | Beta pública | github.com e GitHub Enterprise Server (porta 443) | Zero Data Retention, configuração HIPAA, CMEK |
| Claude Approvals | Beta pública | github.com (incluindo GitHub Enterprise Cloud) | Zero Data Retention, configuração HIPAA, CMEK; não pode ser iniciado com FERPA ou Access Transparency |

O uso do Code Review e do PR Steward é cobrado por tokens, e os administradores podem configurar limites mensais de gastos.[1][5] O Claude Approvals não tem taxa base, mas há cobranças por tokens para avaliações de classificadores e Code Reviews acionadas por uma política, inclusive no modo observe.[1][6] Executar `/ship` localmente no Claude Code conta como uso regular do Claude Code.[1] No anúncio de 2026-11-23, a Anthropic afirmou que organizações Claude Enterprise elegíveis poderiam resgatar pelo menos US$ 10.000 em créditos do Claude Ship até 2027-01-15, válidos por 30 dias após o resgate.[1]

## Perguntas frequentes

### Quais são os três agentes do Claude Ship?

O Claude Ship é composto por Code Review (disponibilidade geral), PR Steward (beta pública) e Claude Approvals (beta pública). O Code Review publica achados classificados por gravidade, o PR Steward envia commits de correção para verificações com falha, conflitos e comentários de revisão, e o Claude Approvals avalia pull requests com base em um arquivo de política do repositório. [1][4]

### O PR Steward pode aprovar ou mesclar um pull request do GitHub?

Não. A documentação da Anthropic afirma que o PR Steward foi projetado para não aprovar nem mesclar pull requests, e as equipes devem depender da proteção de branch ou dos rulesets do GitHub para exigir aprovações obrigatórias antes do merge. [4][5]

### Como funciona o modo observe do Claude Approvals?

No modo observe, a verificação Claude Approvals é executada nos pull requests e mostra o que a política em .claude/approvals.yml decidiria, sem impor bloqueio de merge. A cobrança por tokens continua valendo para as execuções de classificadores e para as Code Reviews acionadas pela política nesse modo. [1][6]

### Quais organizações não podem usar o Claude Ship?

Em 2026-11-24, o Claude Ship não está disponível para organizações com Zero Data Retention ativado, com a configuração HIPAA aplicada ou com chaves de criptografia gerenciadas pelo cliente (CMEK). Além disso, o Claude Approvals não pode ser iniciado em organizações com configurações de FERPA ou Access Transparency. [1][6]

## Frases citáveis

- A Anthropic anunciou o Claude Ship em 2026-11-23 para os planos Claude Team e Enterprise no GitHub. [1]
- O Code Review entrou em prévia de pesquisa em 2026-03-09 e alcançou disponibilidade geral em 2026-10-15. [2][3]
- Em 2026-11-24, o PR Steward e o Claude Approvals estão em beta pública. [5][6]
- O PR Steward foi projetado para não aprovar nem mesclar pull requests. [4][5]
- O Claude Approvals lê regras de um arquivo de política .claude/approvals.yml no repositório e não pode ler resultados de CI dentro das condições das regras. [6]
- O uso do Claude Ship é cobrado por tokens, incluindo avaliações de classificadores e Code Reviews acionadas por políticas no modo observe. [1][6]

## Linha do tempo

- 2026-03-09: A Anthropic introduz o Code Review para o Claude Code em prévia de pesquisa para organizações Team e Enterprise. [2]
- 2026-10-15: A Anthropic anuncia a disponibilidade geral do Code Review, com os níveis de revisão de repositório Quick, Standard e Deep. [3]
- 2026-11-23: A Anthropic anuncia o Claude Ship, reunindo o Code Review, já em disponibilidade geral, com o PR Steward e o Claude Approvals em beta pública. [1]

## Fontes

1. Introducing Claude Ship. Anthropic. publicado 2026-11-23. https://claude.com/resources/articles/introducing-claude-ship (verificado 2026-11-24; tier 3: official site)
2. Bringing Code Review to Claude Code. Anthropic. publicado 2026-03-09. https://claude.com/resources/articles/code-review (verificado 2026-11-24; tier 3: official site)
3. Code Review is now generally available. Anthropic. publicado 2026-10-15. https://claude.com/resources/articles/code-review-is-now-generally-available (verificado 2026-11-24; tier 3: official site)
4. Claude Ship - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/claude-ship (verificado 2026-11-24; tier 3: official site)
5. PR Steward - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/pr-steward (verificado 2026-11-24; tier 3: official site)
6. Claude Approvals - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/approvals (verificado 2026-11-24; tier 3: official site)
7. Set up Code Review - Claude Code Docs. Anthropic. https://code.claude.com/docs/en/code-review-setup (verificado 2026-11-24; tier 3: official site)
8. Required reviewer rule is now generally available. GitHub. publicado 2026-02-17. https://github.blog/changelog/2026-02-17-required-reviewer-rule-is-now-generally-available/ (verificado 2026-11-24; tier 3: official site)
9. Automatically migrate branch protection rules to repository rulesets. GitHub. publicado 2026-08-11. https://github.blog/changelog/2026-08-11-automatically-migrate-branch-protection-rules-to-repository-rulesets/ (verificado 2026-11-24; tier 3: official site)
10. Pull request merge queue is now generally available!. GitHub. publicado 2023-07-12. https://github.blog/changelog/2023-07-12-pull-request-merge-queue-is-now-generally-available/ (verificado 2026-11-24; tier 3: official site)
11. Anthropic launches Claude Ship, letting AI agents review, fix, and approve code changes. TechCrunch. publicado 2026-11-23. https://techcrunch.com/2026/11/23/anthropic-launches-claude-ship-letting-ai-agents-review-fix-and-approve-code-changes/ (verificado 2026-11-24; tier 2: academic or news)
12. Claude AI can review pull requests and ship fixes on its own now. The Verge. publicado 2026-11-23. https://www.theverge.com/ai-artificial-intelligence/1040134/anthropic-claude-ship-ai-pull-requests (verificado 2026-11-24; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Claude Ship." Versão 13d98e1a, 2026-11-24. https://mimirwiki.com/pt/wiki/claude-ship
