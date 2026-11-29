---
title: "ClaudeBot"
subtitle: "Rastreador da web operado pela Anthropic para coletar conteúdo público da internet destinado ao treinamento de modelos de IA"
canonical_url: https://mimirwiki.com/pt/wiki/claudebot
language: pt
page_class: entity
revision_sha256: 03a229cee80517f8ae84096f4f7693608de623610e325eda84e3525cdeb1e159
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/pt/wiki/claudebot.md
  txt: https://mimirwiki.com/pt/wiki/claudebot.txt
  json: https://mimirwiki.com/pt/wiki/claudebot.json
  jsonld: https://mimirwiki.com/pt/wiki/claudebot.jsonld
translations:
  en: https://mimirwiki.com/wiki/claudebot
  ko: https://mimirwiki.com/ko/wiki/claudebot
  ja: https://mimirwiki.com/ja/wiki/claudebot
  zh: https://mimirwiki.com/zh/wiki/claudebot
  es: https://mimirwiki.com/es/wiki/claudebot
  de: https://mimirwiki.com/de/wiki/claudebot
  fr: https://mimirwiki.com/fr/wiki/claudebot
  ru: https://mimirwiki.com/ru/wiki/claudebot
  it: https://mimirwiki.com/it/wiki/claudebot
  hi: https://mimirwiki.com/hi/wiki/claudebot
  ar: https://mimirwiki.com/ar/wiki/claudebot
---

# ClaudeBot

> O ClaudeBot é o rastreador da web voltado a treinamento, operado pela Anthropic para coletar conteúdo público destinado a modelos de IA generativa. A Anthropic o diferencia do Claude-SearchBot, usado para indexação de buscas, e do Claude-User, usado para requisições iniciadas pelo usuário. Proprietários de sites podem bloquear ou limitar o ClaudeBot pelo robots.txt e, desde 30 de outubro de 2026, a Anthropic também reconhece um sinal de preferência de treinamento baseado no rascunho IETF aipref.

O ClaudeBot é um rastreador automatizado da web operado pela Anthropic para coletar conteúdo publicamente disponível na internet que pode contribuir para o treinamento de seus modelos de IA generativa, incluindo o Claude. A Anthropic documenta o ClaudeBot junto com dois robôs web separados: o Claude-SearchBot, usado para indexação de buscas, e o Claude-User, usado para buscar páginas em resposta a consultas iniciadas pelo usuário. Proprietários de sites podem restringir ou limitar a taxa de requisições do ClaudeBot por meio de diretivas do robots.txt definidas na RFC 9309, incluindo a extensão não padronizada Crawl-delay. Desde 30 de outubro de 2026, a Anthropic passou a reconhecer um sinal legível por máquina de preferência contra treinamento com IA, baseado em um rascunho de trabalho do grupo IETF aipref. Operadores de sites relataram grande volume de requisições do ClaudeBot em 2024, e o Formulário S-1/A-3 da Anthropic, protocolado em 17 de novembro de 2026, divulga litígios em andamento sobre suas práticas de rastreamento da web.

**Também conhecido como:** Rastreador web da Anthropic, Rastreador ClaudeBot

## Fatos principais

- **Operador:** Anthropic (em 2026-11-23) [4]
- **Token do produto:** ClaudeBot (em 2026-11-23) [4]
- **Finalidade declarada:** Coleta de conteúdo público da web para treinamento de modelos de IA generativa (em 2026-11-23) [4]
- **Bots complementares:** Claude-SearchBot (indexação de buscas) e Claude-User (buscas de páginas iniciadas pelo usuário) (em 2026-11-23) [4]
- **Controles de exclusão:** Diretivas do robots.txt, extensão Crawl-delay e sinal de preferência do rascunho IETF aipref (desde 2026-10-30) (em 2026-11-23) [4]

## Dados básicos

- **Nome:** ClaudeBot [4]
- **Tipo:** Rastreador automatizado da web (rastreador de treinamento) [4]
- **Operador:** Anthropic (em 2026-11-23) [4]
- **Entidade jurídica operadora:** Anthropic, PBC (empresa de benefício público constituída em Delaware, San Francisco, Califórnia) (em 2026-11-17) [2]
- **Token do produto:** ClaudeBot (em 2026-11-23) [4]
- **Finalidade declarada:** Coleta de conteúdo público da web para treinamento de modelos de IA (em 2026-11-23) [4]
- **Outros robôs da Anthropic:** Claude-SearchBot (indexação de buscas), Claude-User (recuperação iniciada pelo usuário) (em 2026-11-23) [4]
- **Protocolo de exclusão:** Protocolo de Exclusão de Robôs (robots.txt, IETF RFC 9309) [1]
- **Diretiva de limite de taxa:** Crawl-delay (extensão não padronizada do robots.txt) (em 2026-11-23) [4]
- **Sinal de preferência de treinamento:** Sinal de rascunho IETF aipref contra treinamento com IA (reconhecido desde 2026-10-30) (em 2026-11-23) [4]
- **Política anticontorno:** Não tenta contornar CAPTCHAs em sites rastreados (em 2026-11-23) [4]
- **Documentação de privacidade:** Política de Privacidade da Anthropic (vigente desde 2026-09-10) e Política de Privacidade para Não Usuários, em separado (em 2026-09-10) [5]
- **URL da lista publicada de IPs:** https://claude.com/crawling/bots.json (14 prefixos IPv4, creationTime 2026-10-20T00:00:00Z) (em 2026-11-23) [10]

## ClaudeBot e o conjunto de robôs web da Anthropic

O ClaudeBot é o rastreador da web voltado a treinamento, operado pela [Anthropic](https://mimirwiki.com/pt/wiki/anthropic) como parte de um sistema de três robôs para coletar conteúdo da web, indexar resultados de busca e buscar páginas para usuários do [Claude](https://mimirwiki.com/pt/wiki/claude).[4] Em 23 de novembro de 2026, a documentação de rastreadores da Anthropic separava o acesso automatizado em três robôs nomeados, para que os proprietários de sites pudessem definir políticas de acesso distintas para treinamento de modelos, indexação de buscas e recuperação iniciada pelo usuário.[4]

| Robô | Função declarada | Efeito de desativar via robots.txt |
| --- | --- | --- |
| ClaudeBot | Coleta conteúdo da web que pode contribuir para o treinamento de modelos de IA generativa | Sinaliza que materiais futuros do site devem ser excluídos dos conjuntos de dados de treinamento de modelos de IA da Anthropic |
| Claude-SearchBot | Navega e analisa conteúdo da web para melhorar a relevância e a precisão dos resultados de busca | Impede a indexação do conteúdo do site para otimização de buscas, o que pode reduzir a visibilidade e a precisão nos resultados de busca do usuário |
| Claude-User | Acessa sites em resposta a perguntas feitas por usuários do Claude | Impede a recuperação do conteúdo do site em resposta a consultas de usuários, o que pode reduzir a visibilidade em buscas na web iniciadas pelo usuário |

A Anthropic distingue esses três rastreadores e buscadores dos navegadores hospedados pela Anthropic que o Claude usa para concluir tarefas em nome do usuário, incluindo o Claude-Agent no Claude Duet, que são documentados separadamente.[4]

Em 23 de novembro de 2026, a Anthropic lista quatro princípios operacionais para seus robôs web.[4]

- Identificação transparente pelos três nomes de robôs documentados
- Ritmo de rastreamento não intrusivo em domínios individuais, incluindo o respeito a `Crawl-delay` quando apropriado
- Respeito às diretivas de não rastreamento publicadas no `robots.txt`
- Respeito às tecnologias anticontorno, incluindo a abstenção de contornar CAPTCHAs em sites rastreados

## Controles do ClaudeBot pelo robots.txt e pelo IETF aipref

O ClaudeBot segue as diretivas de acesso do site publicadas no [robots.txt](https://mimirwiki.com/pt/wiki/robots-txt), arquivo de texto padronizado pela Força-Tarefa de Engenharia da Internet (IETF) na RFC 9309.[1][4] Publicada em setembro de 2022, a RFC 9309 especifica e estende o Protocolo de Exclusão de Robôs originalmente definido por Martijn Koster em 1994.[1] Pela RFC 9309, um arquivo `robots.txt` organiza regras `allow` e `disallow` em grupos encabeçados por tokens de produto `user-agent`, contendo apenas letras ASCII, sublinhados e hifens, que os rastreadores comparam sem diferenciar maiúsculas de minúsculas antes de recorrer ao grupo coringa `user-agent: *` caso nenhum grupo específico corresponda.[1] A correspondência de caminhos começa pelo primeiro octeto do caminho do URI, deve diferenciar maiúsculas de minúsculas e aplica a regra correspondente mais longa. A RFC 9309 também observa explicitamente que as regras do `robots.txt` não são uma forma de autorização de acesso.[1]

Para excluir o ClaudeBot de um site inteiro, a documentação da Anthropic, em 23 de novembro de 2026, orienta os proprietários a adicionar `User-agent: ClaudeBot` e `Disallow: /` ao arquivo `robots.txt` no diretório raiz do site, repetindo a configuração em cada subdomínio que desejarem excluir.[4] Para limitar a frequência de requisições, a Anthropic oferece suporte à extensão não padronizada `Crawl-delay` do `robots.txt` (por exemplo, `User-agent: ClaudeBot` seguido de `Crawl-delay: 1`).[1][4]

Em 23 de novembro de 2026, a Anthropic afirma que cancelar o rastreamento exige atualizar o `robots.txt`.[4] Bloquear os endereços IP de origem dos robôs da Anthropic pode impedir que os rastreadores leiam o arquivo `robots.txt` do site; por isso, a Anthropic observa que o bloqueio por IP pode não funcionar de forma confiável nem garantir de modo persistente a exclusão.[4] A Anthropic publica os prefixos de IP de seus rastreadores em formato JSON em `https://claude.com/crawling/bots.json`. Em 23 de novembro de 2026, o arquivo traz `creationTime` `2026-10-20T00:00:00Z` e lista 14 prefixos IPv4, sendo `216.73.216.0/22` e 13 endereços `/32` de host único.[4][10]

Em 30 de outubro de 2026, a Anthropic passou a reconhecer um sinal de preferência legível por máquina que permite aos proprietários de sites indicar uma configuração de "sem treinamento de IA".[4] O sinal é baseado em trabalho preliminar do grupo de trabalho `aipref` da IETF, e a Anthropic afirma que está implantando o suporte globalmente em seus serviços ao longo do tempo, ressaltando que sua interpretação pode evoluir junto com o rascunho do padrão.[4] Para qualquer caminho, as regras do `robots.txt` que mencionam explicitamente o `ClaudeBot` têm precedência sobre o sinal geral de preferência, mesmo que o sinal geral especifique uma configuração diferente. Quando o `robots.txt` não menciona o `ClaudeBot`, a Anthropic aplica a configuração geral de preferência.[4]

## O ClaudeBot nas políticas de dados de treinamento e de privacidade da Anthropic

O ClaudeBot coleta conteúdo publicamente disponível da web, que representa uma categoria de dados de treinamento descrita na Política de Privacidade da Anthropic e em documentos apresentados à SEC.[2][4][5] A Política de Privacidade da Anthropic, vigente desde 10 de setembro de 2026, enumera seis fontes de dados coletados ou recebidos para treinar os modelos da Anthropic.[5]

- Informações publicamente disponíveis na internet
- Conjuntos de dados obtidos por meio de acordos comerciais com empresas terceiras
- Dados fornecidos por usuários ou trabalhadores colaborativos (crowd workers), incluindo Entradas e Saídas dos Serviços da Anthropic, a menos que os usuários optem por sair nas configurações da conta
- Feedback fornecido explicitamente pelos usuários sobre os Serviços da Anthropic
- Materiais sinalizados para revisão de segurança, proteção ou política
- Dados gerados internamente pela Anthropic

A Política de Privacidade da Anthropic afirma que não se aplica a conteúdo processado em nome de clientes empresariais, como contas Enterprise, o qual é regido por contratos com o cliente. Ela direciona os leitores a uma Política de Privacidade para Não Usuários, em separado, com informações sobre como grandes modelos de linguagem são treinados com dados pessoais de terceiros e quais escolhas se aplicam a não usuários.[5] Mesmo quando um usuário de consumo opta por não participar do treinamento do modelo nas configurações da conta, a Anthropic afirma que Entradas e Saídas ainda podem ser usadas para aprimoramento do modelo se as conversas forem sinalizadas para revisão de segurança ou explicitamente reportadas por meio de mecanismos de feedback.[5]

Na Emenda nº 3 ao Formulário S-1, arquivada no [SEC EDGAR](https://mimirwiki.com/pt/wiki/sec-edgar) em 17 de novembro de 2026 (Registro nº 333-299633), a Anthropic, PBC afirma que utiliza informações públicas da internet, conjuntos de dados de terceiros licenciados ou encomendados e dados sintéticos gerados por seus próprios modelos, tanto nas etapas de pré-treinamento quanto de pós-treinamento do desenvolvimento de modelos.[2] O documento identifica técnicas de raspagem (web scraping) ou rastreamento da web, digitalização de livros e outros métodos como formas pelas quais a Anthropic coleta informações públicas.[2] No mesmo documento, a Anthropic afirma que, embora adote medidas destinadas a cumprir a lei aplicável, avisos do `robots.txt` e medidas técnicas como paywalls ou logins, esses esforços nem sempre podem ter êxito, e a Anthropic pode não conseguir verificar se o material coletado está protegido por leis de privacidade, direitos autorais ou outras leis de propriedade intelectual.[2]

## ClaudeBot e os controles de rastreadores de IA da Cloudflare

O ClaudeBot opera dentro de um ambiente de infraestrutura web mais amplo, no qual provedores de rede como a [Cloudflare](https://mimirwiki.com/pt/wiki/cloudflare) classificam o tráfego automatizado e oferecem aos proprietários de sites controles granulares sobre rastreadores de IA.[6][7] Em uma análise de tráfego de 1º de julho de 2025, cobrindo maio de 2024 a maio de 2025, a Cloudflare informou que o tráfego de rastreadores de IA e de busca aumentou 18%, com o [GPTBot](https://mimirwiki.com/pt/wiki/gptbot) da [OpenAI](https://mimirwiki.com/pt/wiki/openai) crescendo 305% e o Googlebot crescendo 96%.[9]

Em 1º de julho de 2026, a Cloudflare introduziu opções de tráfego de IA em todos os planos de clientes, para que os proprietários de sites possam distinguir e gerenciar separadamente o tráfego de Busca, Agente e Treinamento.[7] Na mesma data, a Cloudflare atualizou sua taxonomia BotBase, de modo que cada bot rastreado é classificado por comportamento e por tipo de acesso do operador. Isso substitui a separação anterior entre bots verificados e agentes assinados por um campo de acesso `Direct` versus `Intermediary`.[6]

| Dimensão de classificação BotBase | Categoria | Definição da Cloudflare (documentação atualizada em 2026-11-12) |
| --- | --- | --- |
| Comportamento (predefinição de IA gerenciada) | Treinamento | Rastreamento para treinar ou ajustar modelos |
| Comportamento (predefinição de IA gerenciada) | Busca | Rastreamento para construir índices de busca ou bases RAG |
| Comportamento (predefinição de IA gerenciada) | Agente | Agentes controlados pelo usuário que visitam uma página em nome de uma pessoa |
| Rótulo de acesso do operador | Direct | Operado por um único operador restrito, geralmente em infraestrutura própria |
| Rótulo de acesso do operador | Intermediary | Serviço agêntico conduzido por muitos usuários finais, introduzindo confiança transitiva |

Pela documentação de bots verificados da Cloudflare (última atualização em 12 de novembro de 2026), o status de verificado exige autoidentificação determinística por meio de assinaturas criptográficas do [Web Bot Auth](https://mimirwiki.com/pt/wiki/web-bot-auth), de uma lista publicada de IPs com user-agent estável ou de DNS reverso, combinada a um comportamento não abusivo que respeite o `robots.txt` e as diretivas de rastreamento em taxas de requisição razoáveis.[6] Categorias legadas do WAF, como `AI Crawler`, `AI Search` e `AI Assistant`, continuam disponíveis por compatibilidade junto à taxonomia atualizada.[6] A Cloudflare classifica como violação de política deixar de respeitar a diretiva `crawl-delay` do `robots.txt`, o que pode remover um rastreador de IA de sua lista global de permissões. A empresa observa que violações repetidas ou cumprimento inconsistente entre os bots de uma organização podem resultar na revogação do status de verificado para todos os bots operados por essa organização.[6]

Em 15 de setembro de 2026, a Cloudflare também anunciou uma configuração Disallow AI Training e uma designação Accountable, que permitem aos proprietários de sites continuar indexados para busca enquanto bloqueiam o treinamento de IA. A empresa afirmou que Apple, Google e Microsoft respeitam essa configuração ou se comprometeram a respeitá-la.[8]

## Relatos de editores e litígios sobre raspagem envolvendo o ClaudeBot

O ClaudeBot já motivou relatos operacionais públicos de administradores de sites sobre grande volume de requisições, enquanto as práticas gerais de rastreamento da web da Anthropic se tornaram objeto de processos judiciais.[2][3] Em 25 de julho de 2024, o *The Verge* informou que o CEO da iFixit, Kyle Wiens, afirmou que o ClaudeBot enviou quase um milhão de requisições aos servidores da iFixit em um período de 24 horas, acionando alarmes operacionais e exigindo intervenção da equipe de DevOps da iFixit.[3]

Os Termos de Uso da iFixit proibiam reproduzir, copiar ou distribuir o conteúdo do site sem permissão prévia expressa por escrito, incluindo especificamente o treinamento de modelos de aprendizado de máquina ou de IA.[3] Quando questionada pela 404 Media, a Anthropic direcionou para sua página de perguntas frequentes, que indica que seu rastreador é bloqueado pelo `robots.txt`.[3] Depois que a iFixit acrescentou uma regra `crawl-delay` ao seu arquivo `robots.txt`, Wiens disse ao *The Verge* que os registros do servidor mostravam que o ClaudeBot havia parado. A porta-voz da Anthropic, Jennifer Martinez, afirmou que a Anthropic respeita o `robots.txt` e que seu rastreador acatou o sinal assim que a iFixit o implementou.[3]

Na mesma discussão de julho de 2024 iniciada por Wiens no X, o cofundador da Read the Docs, Eric Holscher, e o CEO da Freelancer.com, Matt Barrie, afirmaram que seus sites também haviam sofrido raspagem intensa do rastreador da Anthropic.[3] O *The Verge* também registrou que, em abril de 2024, o fórum web Linux Mint atribuiu a indisponibilidade de um site à sobrecarga de servidor causada pela raspagem do ClaudeBot.[3]

Na Emenda nº 3 ao Formulário S-1, protocolada em 17 de novembro de 2026, a Anthropic, PBC divulgou que suas atividades de raspagem, rastreamento da web e coleta de dados resultaram em litígios que alegam violações da lei e continuam sendo objeto deles.[2] Especificamente, o documento cita `Reddit, Inc. v. Anthropic PBC`, no qual a Reddit alegou que a Anthropic acessou indevidamente publicações armazenadas na plataforma da Reddit, em violação aos direitos legais da empresa.[2] A Anthropic apresentou notificação de remoção ao tribunal federal em 3 de julho de 2025. O caso foi devolvido ao tribunal estadual em 30 de março de 2026, e a ação permanecia pendente em 17 de novembro de 2026.[2] A Anthropic também divulgou, como risco de negócio, que um acordo ou uma sentença desfavorável em litígios de rastreamento poderia exigir a descontinuação de determinadas técnicas de raspagem ou rastreamento, o desenvolvimento de métodos alternativos de coleta de dados ou o pagamento de somas substanciais.[2]

## Perguntas frequentes

### Para que o ClaudeBot é usado?

Em 23 de novembro de 2026, a Anthropic usa o ClaudeBot para coletar conteúdo público da web que pode contribuir para o treinamento de seus modelos de IA generativa. A Anthropic opera separadamente o Claude-SearchBot, para indexação de buscas, e o Claude-User, para buscar páginas da web em resposta a consultas de usuários. [4]

### Como os proprietários de sites podem bloquear ou limitar a taxa do ClaudeBot?

Os proprietários podem bloquear o ClaudeBot adicionando `User-agent: ClaudeBot` e `Disallow: /` ao arquivo robots.txt no diretório raiz de cada domínio e subdomínio que desejam excluir. Eles também podem reduzir a frequência de rastreamento com a extensão não padronizada Crawl-delay. Desde 30 de outubro de 2026, a Anthropic reconhece o sinal de preferência de rascunho IETF aipref contra treinamento com IA. [1][4]

### Bloquear o ClaudeBot impede o Claude de buscar páginas durante uma conversa com o usuário?

Não. Restringir o ClaudeBot sinaliza que o conteúdo futuro do site deve ser excluído dos conjuntos de dados de treinamento de modelos de IA da Anthropic. A recuperação de páginas iniciada pelo usuário usa o Claude-User, e a indexação de buscas usa o Claude-SearchBot, o que permite aos proprietários configurar regras separadas no robots.txt para cada bot. [4]

### Por que a Anthropic desaconselha bloquear o ClaudeBot apenas por endereço IP?

Em 23 de novembro de 2026, a documentação de rastreadores da Anthropic afirma que bloquear os endereços IP usados por seus bots impede os rastreadores de ler o arquivo robots.txt de um site. Assim, o bloqueio por IP pode não funcionar de forma confiável nem garantir a exclusão de modo persistente. A Anthropic publica uma lista de endereços IP de origem para que administradores verifiquem se um rastreador vem da Anthropic. [4]

### Como a Cloudflare categoriza rastreadores de treinamento como o ClaudeBot?

Pela taxonomia BotBase introduzida em 1º de julho de 2026, a Cloudflare classifica os bots por comportamentos, incluindo Treinamento, para treinar ou ajustar modelos; Busca, para construir índices de busca ou bases RAG; e Agente, para navegação controlada pelo usuário, com predefinições gerenciadas em todos os planos. A Cloudflare também exige que bots verificados se identifiquem de forma determinística e respeitem as diretivas do robots.txt, incluindo o crawl-delay. [6][7]

### Quais litígios sobre rastreamento da web a Anthropic divulgou em documentos da SEC?

Na Emenda nº 3 ao Formulário S-1, arquivada na SEC em 17 de novembro de 2026, a Anthropic, PBC divulgou o processo pendente Reddit, Inc. v. Anthropic PBC, que alega acesso indevido a publicações armazenadas na plataforma da Reddit. A Anthropic apresentou notificação de remoção ao tribunal federal em 3 de julho de 2025, e o caso foi devolvido ao tribunal estadual em 30 de março de 2026. [2]

## Frases citáveis

- Em 23 de novembro de 2026, a Anthropic documenta três robôs web: o ClaudeBot, para coleta de dados de treinamento de modelos de IA; o Claude-SearchBot, para indexação de buscas; e o Claude-User, para buscas de páginas iniciadas pelo usuário. [4]
- Em 23 de novembro de 2026, a Anthropic afirma que seus robôs web respeitam as diretivas do robots.txt, oferecem suporte à extensão não padronizada Crawl-delay e não tentam contornar CAPTCHAs. [4]
- Em 30 de outubro de 2026, a Anthropic passou a reconhecer um sinal legível por máquina de preferência contra treinamento com IA, baseado em trabalho preliminar do grupo IETF aipref, com regras explícitas do ClaudeBot no robots.txt tendo prioridade. [4]
- A RFC 9309, publicada pela IETF em setembro de 2022, especifica o Protocolo de Exclusão de Robôs e afirma que as regras do robots.txt não são uma forma de autorização de acesso. [1]
- Em julho de 2024, o CEO da iFixit, Kyle Wiens, relatou que o ClaudeBot enviou quase um milhão de requisições aos servidores da iFixit em 24 horas e parou depois que a iFixit adicionou uma diretiva crawl-delay ao robots.txt. [3]
- A Política de Privacidade da Anthropic, vigente desde 10 de setembro de 2026, lista informações públicas da internet entre seis fontes de dados usadas para treinar os modelos da Anthropic. [5]
- Na Emenda nº 3 ao Formulário S-1 arquivada na SEC em 17 de novembro de 2026, a Anthropic, PBC divulgou que o processo Reddit, Inc. v. Anthropic PBC permanecia pendente após ser devolvido ao tribunal estadual em 30 de março de 2026. [2]
- O relatório de análise de rastreadores da Cloudflare, de 1º de julho de 2025, informou que o tráfego de rastreadores de IA e de busca aumentou 18% entre maio de 2024 e maio de 2025, com o tráfego do GPTBot subindo 305% e o do Googlebot subindo 96%. [9]

## Linha do tempo

- 2022-09: A IETF publica a RFC 9309, padronizando o Protocolo de Exclusão de Robôs (robots.txt). [1]
- 2024-04: O fórum web Linux Mint atribui a indisponibilidade de um site à sobrecarga de servidor causada pela raspagem do ClaudeBot. [3]
- 2024-07-25: O The Verge informa que o ClaudeBot enviou quase um milhão de requisições à iFixit em 24 horas e parou depois que a iFixit adicionou uma diretiva crawl-delay ao robots.txt. [3]
- 2025-07-01: A Cloudflare publica uma análise de tráfego de rastreadores informando aumento de 18% no tráfego de rastreadores de IA e de busca entre maio de 2024 e maio de 2025, com o GPTBot em alta de 305% e o Googlebot em alta de 96%. [9]
- 2025-07-03: A Anthropic apresenta notificação de remoção ao tribunal federal no processo Reddit, Inc. v. Anthropic PBC, ação que alega acesso indevido a publicações da Reddit. [2]
- 2026-03-30: O processo Reddit, Inc. v. Anthropic PBC é devolvido do tribunal federal ao tribunal estadual. [2]
- 2026-07-01: A Cloudflare introduz opções separadas de tráfego de Busca, Agente e Treinamento para todos os clientes e adiciona os rótulos de acesso Direct e Intermediary na BotBase. [6][7]
- 2026-09-10: Entra em vigor a Política de Privacidade atualizada da Anthropic, que lista informações públicas da internet entre seis fontes de dados de treinamento de modelos. [5]
- 2026-09-15: A Cloudflare anuncia uma configuração Disallow AI Training e uma designação Accountable para permanecer indexado para busca enquanto bloqueia o treinamento de IA, e afirma que Apple, Google e Microsoft respeitam ou se comprometeram a respeitar a configuração. [8]
- 2026-10-30: A Anthropic começa a reconhecer um sinal legível por máquina de preferência contra treinamento com IA, baseado em trabalho preliminar do grupo IETF aipref. [4]
- 2026-11-17: A Anthropic, PBC protocola a Emenda nº 3 ao Formulário S-1 na SEC, divulgando métodos de rastreamento da web, limitações de conformidade com o robots.txt e litígios pendentes sobre rastreamento. [2]

## Fontes

1. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). publicado 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (verificado 2026-11-23; tier 1: government or public registry)
2. Anthropic, PBC - S-1/A-3. U.S. Securities and Exchange Commission (EDGAR). publicado 2026-11-17. https://www.sec.gov/Archives/edgar/data/2130357/000162828026074338/anthropicpbc-sx1ax3.htm (verificado 2026-11-23; tier 1: government or public registry)
3. Anthropic’s crawler is ignoring websites’ anti-AI scraping policies | The Verge. The Verge. publicado 2024-07-25. https://www.theverge.com/2024/7/25/24205943/anthropic-ai-web-crawler-claudebot-ifixit-scraping-training-data (verificado 2026-11-23; tier 2: academic or news)
4. Does Anthropic crawl data from the web, and how can site owners block the crawler? | Claude Help Center. Anthropic. https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler (verificado 2026-11-23; tier 3: official site)
5. Privacy Policy \ Anthropic. Anthropic. publicado 2026-09-10. https://www.anthropic.com/legal/privacy (verificado 2026-11-23; tier 3: official site)
6. Verified bots · Cloudflare bot solutions docs. Cloudflare. publicado 2026-11-12. https://developers.cloudflare.com/bots/concepts/bot/verified-bots/ (verificado 2026-11-23; tier 3: official site)
7. Your site, your rules: new AI traffic options for all customers | Cloudflare Blog. The Cloudflare Blog. publicado 2026-07-01. https://blog.cloudflare.com/content-independence-day-ai-options/ (verificado 2026-11-23; tier 3: official site)
8. Have it both ways: stay discoverable in search while disallowing AI training | Cloudflare Blog. The Cloudflare Blog. publicado 2026-09-15. https://blog.cloudflare.com/accountable-mixed-use-ai-crawlers/ (verificado 2026-11-23; tier 3: official site)
9. From Googlebot to GPTBot: Who’s crawling your site in 2025 | Cloudflare Blog. The Cloudflare Blog. publicado 2025-07-01. https://blog.cloudflare.com/from-googlebot-to-gptbot-whos-crawling-your-site-in-2025/ (verificado 2026-11-23; tier 3: official site)
10. Anthropic Crawler IP Prefixes (bots.json). Anthropic. publicado 2026-10-20. https://claude.com/crawling/bots.json (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "ClaudeBot." Versão 03a229ce, 2026-11-25. https://mimirwiki.com/pt/wiki/claudebot
