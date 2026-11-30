---
title: "Model Context Protocol"
subtitle: "Protocolo aberto que conecta aplicações de IA a ferramentas e dados externos"
canonical_url: https://mimirwiki.com/pt/wiki/model-context-protocol
language: pt
page_class: anchor
revision_sha256: 6b50a5472f051cbab8cbf8c3bd624546af73434cf0caf187e8e50f49a435f8cc
date_modified: 2026-11-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/pt/wiki/model-context-protocol.md
  txt: https://mimirwiki.com/pt/wiki/model-context-protocol.txt
  json: https://mimirwiki.com/pt/wiki/model-context-protocol.json
  jsonld: https://mimirwiki.com/pt/wiki/model-context-protocol.jsonld
translations:
  en: https://mimirwiki.com/wiki/model-context-protocol
  ko: https://mimirwiki.com/ko/wiki/model-context-protocol
  ja: https://mimirwiki.com/ja/wiki/model-context-protocol
  zh: https://mimirwiki.com/zh/wiki/model-context-protocol
  es: https://mimirwiki.com/es/wiki/model-context-protocol
  de: https://mimirwiki.com/de/wiki/model-context-protocol
  fr: https://mimirwiki.com/fr/wiki/model-context-protocol
  ru: https://mimirwiki.com/ru/wiki/model-context-protocol
  it: https://mimirwiki.com/it/wiki/model-context-protocol
  hi: https://mimirwiki.com/hi/wiki/model-context-protocol
  ar: https://mimirwiki.com/ar/wiki/model-context-protocol
---

# Model Context Protocol

> O Model Context Protocol (MCP) é um protocolo aberto que permite a aplicações de IA acessar ferramentas e fontes de dados externas por uma interface comum. Usa mensagens JSON-RPC 2.0 sobre stdio ou Streamable HTTP. A Anthropic lançou o MCP em 2024-11-25, e a Agentic AI Foundation, ligada à Linux Foundation, abriga o projeto desde dezembro de 2025. A versão vigente é a 2026-07-28.

O Model Context Protocol (MCP) é um protocolo aberto que padroniza a forma como aplicações baseadas em grandes modelos de linguagem se conectam a fontes de dados e ferramentas externas. As mensagens do MCP seguem o formato JSON-RPC 2.0 e são trocadas entre aplicações hospedeiras, clientes e servidores por dois mecanismos de transporte padronizados, stdio e Streamable HTTP. A Anthropic lançou o protocolo como código aberto em 2024-11-25 e anunciou, em 2025-12-09, que o havia contribuído para a Agentic AI Foundation, criada sob a égide da Linux Foundation. Em 2026-11-21, a versão vigente era a 2026-07-28, revisão que tornou o protocolo sem estado.

**Também conhecido como:** MCP

## Fatos principais

- **Lançamento inicial:** 2024-11-25, pela Anthropic [8]
- **Versão vigente do protocolo:** 2026-07-28 (em 2026-11-21) [2]
- **Formato das mensagens:** JSON-RPC 2.0 [1]
- **Transportes padronizados:** stdio e Streamable HTTP [4]
- **Fundação responsável pelo projeto:** Agentic AI Foundation (Linux Foundation), anunciada em 2025-12-09 [9]

## Dados básicos

- **Tipo:** Protocolo aberto para conectar aplicações baseadas em LLMs a fontes de dados e ferramentas externas [1]
- **Desenvolvedora original:** Anthropic [8]
- **Lançamento inicial:** 2024-11-25 [8]
- **Versão vigente:** 2026-07-28 (em 2026-11-21) [2]
- **Formato da versão:** Data em formato textual, YYYY-MM-DD [2]
- **Formato das mensagens:** JSON-RPC 2.0 com codificação UTF-8 [4]
- **Transportes padronizados:** stdio, Streamable HTTP [4]
- **Funcionalidades do servidor:** Recursos, prompts e ferramentas [1]
- **Autorização:** Opcional, com base em OAuth 2.1 nos transportes que usam HTTP [5]
- **Entidade jurídica:** Model Context Protocol a Series of LF Projects, LLC [6]
- **Licença:** Apache License 2.0 para o código e a especificação, CC BY 4.0 para a demais documentação [6]
- **SDKs oficiais:** TypeScript, Python, C#, Go, Rust, Ruby, Java, Swift, PHP, Kotlin (em 2026-11-21) [7]

## O que é o Model Context Protocol

O Model Context Protocol (MCP) é um protocolo aberto que conecta aplicações baseadas em grandes modelos de linguagem (LLMs) a fontes de dados e ferramentas externas.[1] A especificação estabelece três objetivos: compartilhar informações de contexto com modelos de linguagem, disponibilizar ferramentas e funcionalidades a sistemas de IA e criar integrações e fluxos de trabalho que possam ser combinados entre si.[1] A especificação cita o [Language Server Protocol](https://mimirwiki.com/pt/wiki/language-server-protocol) como fonte de inspiração. Esse protocolo padronizou o suporte a linguagens de programação em diferentes ferramentas de desenvolvimento, e o MCP aplica a mesma ideia à inclusão de contexto e ferramentas em aplicações de IA.[1]

O MCP define três papéis. A aplicação hospedeira é a aplicação baseada em um LLM que inicia as conexões, o cliente é um conector dentro da aplicação hospedeira e o servidor é um serviço que fornece contexto e funcionalidades.[1] Os servidores podem oferecer recursos (contexto e dados), prompts (mensagens e fluxos de trabalho predefinidos) e ferramentas (funções que um modelo pode executar). Os clientes podem oferecer a funcionalidade de solicitação de informações (*elicitation*), pela qual o servidor pede mais informações ao usuário.[1]

A [Anthropic](https://mimirwiki.com/pt/wiki/anthropic) anunciou o MCP como padrão de código aberto em 2024-11-25. O lançamento incluiu a especificação e os kits de desenvolvimento de software (SDKs), suporte a servidores MCP locais nos aplicativos Claude Desktop e um repositório aberto de servidores MCP.[8] O anúncio atribuiu a criação do protocolo na Anthropic a David Soria Parra e Justin Spahr-Summers.[8]

## Formato das mensagens e arquitetura do Model Context Protocol

Todas as mensagens do Model Context Protocol seguem o formato [JSON-RPC](https://mimirwiki.com/pt/wiki/json-rpc) 2.0 e devem usar a codificação UTF-8.[1][4] Os clientes enviam solicitações e notificações, e os servidores enviam respostas e notificações. Na revisão vigente, esses são os únicos fluxos previstos: os servidores não iniciam solicitações JSON-RPC e os clientes não enviam respostas JSON-RPC.[4]

Desde a revisão 2026-07-28, o MCP é sem estado no nível do protocolo. A negociação inicial (`initialize`) das revisões anteriores foi removida, e cada solicitação agora inclui a versão do protocolo e as funcionalidades do cliente em um campo `_meta`.[3] Os servidores devem implementar o método `server/discover`, que informa as versões do protocolo aceitas, as funcionalidades disponíveis e a identidade do servidor. Os clientes podem chamar esse método primeiro, mas a chamada é opcional.[2][3]

Quando um servidor precisa de informações do lado do cliente durante uma chamada, retorna um resultado marcado como `input_required` que lista as informações necessárias. O cliente então reenvia a solicitação original com as respostas anexadas. A especificação chama esse padrão de solicitações com múltiplas idas e voltas (Multi Round-Trip Requests, MRTR). Ele substitui as solicitações iniciadas pelo servidor nas revisões anteriores.[3] As notificações de alteração são entregues em um fluxo de longa duração que o cliente abre com uma solicitação `subscriptions/listen`. Uma alteração na lista de ferramentas é um exemplo desse tipo de notificação.[3]

## Transportes e autorização no Model Context Protocol

O Model Context Protocol define dois transportes padronizados, stdio e Streamable HTTP. Com stdio, o cliente inicia o servidor como subprocesso, e os dois lados trocam mensagens delimitadas por quebras de linha pelos fluxos padrão. Com Streamable HTTP, cada mensagem é enviada por uma solicitação HTTP POST a um único endpoint MCP. A resposta chega como um único objeto JSON ou como um fluxo de eventos enviados pelo servidor (Server-Sent Events, SSE) restrito àquela solicitação.[4] A semântica do protocolo é idêntica nos dois transportes. Transportes personalizados são permitidos desde que preservem o formato das mensagens JSON-RPC, os padrões de troca de mensagens e o modelo de metadados por solicitação.[4]

No Streamable HTTP, determinados metadados também são incluídos nos cabeçalhos HTTP para que intermediários possam encaminhar solicitações sem analisar o corpo da mensagem.[4] A versão do protocolo é indicada no cabeçalho `MCP-Protocol-Version`, e a revisão 2026-07-28 exige os cabeçalhos `Mcp-Method` e `Mcp-Name` nas solicitações POST.[2][3]

A autorização é opcional no MCP. Para os transportes que usam HTTP, a especificação se baseia no [OAuth](https://mimirwiki.com/pt/wiki/oauth) 2.1. Um servidor MCP protegido atua como servidor de recursos OAuth 2.1, e o cliente MCP atua como cliente OAuth 2.1. Os servidores devem publicar os metadados de recursos protegidos do OAuth 2.0 (OAuth 2.0 Protected Resource Metadata, RFC 9728) para que os clientes possam localizar o servidor de autorização.[5] A especificação orienta as implementações que usam stdio a obter as credenciais do ambiente e a dispensar esse fluxo.[5]

## Versões do Model Context Protocol e a revisão 2026-07-28

As versões do Model Context Protocol são representadas por datas no formato `YYYY-MM-DD`. Cada identificador indica a data da última alteração que quebrou a compatibilidade com versões anteriores. Atualizações retrocompatíveis mantêm o identificador.[2] Em 2026-11-21, a versão vigente era a 2026-07-28.[2] A página de lançamentos do repositório da especificação no GitHub lista as revisões 2024-11-05, 2025-03-26, 2025-06-18, 2025-11-25 e 2026-07-28.[10] Clientes e servidores podem oferecer suporte a várias versões simultaneamente. Quando um servidor não aceita a versão solicitada, retorna um erro `UnsupportedProtocolVersionError` com a lista das versões que aceita.[2]

No anúncio da revisão 2026-07-28, os mantenedores descrevem a mudança de um protocolo bidirecional com estado para um protocolo sem estado, baseado em solicitações e respostas. Assim, qualquer instância do servidor por trás de um balanceador de carga pode processar qualquer solicitação.[11] O histórico de alterações registra as seguintes mudanças principais.[3]

| Área | Mudança na revisão 2026-07-28 |
| --- | --- |
| Sessões | Remoção das sessões no nível do protocolo e do cabeçalho `Mcp-Session-Id` |
| Negociação inicial | Remoção da negociação `initialize`. A versão e as funcionalidades passaram a ser enviadas em cada solicitação |
| Descoberta | Inclusão do método `server/discover`, obrigatório para servidores |
| Solicitação de informações ao cliente | As solicitações com múltiplas idas e voltas (MRTR) substituem as solicitações iniciadas pelo servidor |
| Notificações | `subscriptions/listen` substitui o endpoint HTTP GET e os métodos de inscrição em atualizações de recursos |
| Tarefas | Transferência do núcleo experimental para a extensão `io.modelcontextprotocol/tasks` |
| Funcionalidades descontinuadas | Roots, Sampling, Logging, o transporte HTTP+SSE e o registro dinâmico de clientes OAuth (OAuth Dynamic Client Registration) |

As funcionalidades descontinuadas permanecem na especificação por pelo menos doze meses antes de poderem ser removidas. Em casos excepcionais de remoção acelerada, o prazo mínimo é de noventa dias.[2] Em 2026-11-11, os mantenedores principais anunciaram um calendário semestral, com lançamentos da especificação geralmente previstos para a última terça-feira de março e de setembro. O próximo lançamento está previsto para 2027-03-30 e deve receber o identificador de versão 2027-03-30.[12]

## Governança e licenciamento do Model Context Protocol

O Model Context Protocol é abrigado pela [Linux Foundation](https://mimirwiki.com/pt/wiki/linux-foundation). Em 2025-12-09, a Linux Foundation anunciou a criação da [Agentic AI Foundation](https://mimirwiki.com/pt/wiki/agentic-ai-foundation) (AAIF), com três projetos fundadores: MCP, contribuído pela Anthropic, goose, pela Block, e AGENTS.md, pela OpenAI.[9] Os membros da categoria Platinum no lançamento da fundação eram Amazon Web Services, Anthropic, Block, Bloomberg, [Cloudflare](https://mimirwiki.com/pt/wiki/cloudflare), Google, Microsoft e OpenAI.[9] O documento de governança do projeto identifica sua entidade jurídica como Model Context Protocol a Series of LF Projects, LLC.[6]

As decisões técnicas do MCP seguem uma hierarquia de mantenedores. Os colaboradores abrem chamados e enviam propostas de alteração (*pull requests*). Os mantenedores (Maintainers) supervisionam componentes como os SDKs e os grupos de trabalho. Os mantenedores do núcleo (Core Maintainers) orientam a evolução da especificação, e os mantenedores principais (Lead Maintainers) têm a palavra final.[6] A participação é individual, sem vagas reservadas a empresas. Em 2026-11-21, a página de governança listava David Soria Parra e Den Delimarsky como mantenedores principais.[6] As mudanças na especificação são apresentadas como propostas de aprimoramento da especificação (Specification Enhancement Proposals, SEPs).[6]

As contribuições ao código e à especificação são feitas sob a Apache License 2.0. A demais documentação é publicada sob a licença Creative Commons Atribuição 4.0 Internacional.[6]

## SDKs, adoção e limites do Model Context Protocol

O projeto Model Context Protocol mantém SDKs oficiais em dez linguagens de programação. Em 2026-11-21, a página de SDKs classificava TypeScript, Python, C#, Go, Rust e Ruby no nível 1 (Tier 1), Java no nível 2 (Tier 2) e Swift, PHP e Kotlin no nível 3 (Tier 3). Os níveis refletem a abrangência das funcionalidades, o suporte ao protocolo e o compromisso de manutenção.[7] Cada SDK adota as novas revisões do protocolo em seu próprio ritmo. No dia do lançamento da revisão 2026-07-28, os SDKs de TypeScript, Python, Go e C# já ofereciam suporte a ela.[7][11]

Os números publicados sobre a adoção do MCP vêm do projeto e da fundação que o abriga. Em 2025-12-09, a Linux Foundation informou que mais de 10 mil servidores MCP haviam sido publicados e que Claude, Cursor, Microsoft Copilot, Gemini, VS Code e ChatGPT haviam adotado o protocolo.[9] Em 2026-07-28, os mantenedores informaram que os SDKs de nível 1 somavam quase meio bilhão de downloads por mês e que os SDKs de TypeScript e Python haviam ultrapassado, cada um, a marca de 1 bilhão de downloads acumulados.[11]

O MCP é uma especificação de protocolo, e algumas garantias estão fora de seu alcance. A especificação afirma que o protocolo não consegue impor seus próprios princípios de consentimento e segurança. Por isso, orienta as aplicações hospedeiras a obter o consentimento explícito do usuário antes de invocar qualquer ferramenta e a considerar as descrições de ferramentas não confiáveis, salvo quando vêm de um servidor confiável.[1] A autorização é opcional, e extensões como Tasks e MCP Apps são complementos de adoção voluntária que ficam fora do núcleo do protocolo.[1][5] A ausência de estado se aplica ao protocolo. Uma aplicação pode manter estado entre chamadas por meio de um identificador explícito emitido pelo servidor e devolvido como um argumento comum da ferramenta.[3]

## Perguntas frequentes

### Qual é a versão vigente do Model Context Protocol?

Em 2026-11-21, a versão vigente do protocolo era a 2026-07-28. As versões são representadas por datas no formato YYYY-MM-DD. O identificador só muda quando há alterações que quebram a compatibilidade com versões anteriores. [2]

### Quem governa o Model Context Protocol?

A Linux Foundation abriga o projeto sob a entidade jurídica Model Context Protocol a Series of LF Projects, LLC. A Anthropic contribuiu com o protocolo para a Agentic AI Foundation, anunciada em 2025-12-09. As decisões técnicas cabem aos mantenedores em caráter individual, e os mantenedores principais têm a palavra final. [6][9]

### Qual formato de mensagem e quais transportes o Model Context Protocol usa?

As mensagens do MCP seguem o formato JSON-RPC 2.0 com codificação UTF-8. Os dois transportes padronizados são stdio, em que o servidor é iniciado como subprocesso local, e Streamable HTTP, em que cada mensagem é enviada por HTTP POST a um único endpoint. [1][4]

### O Model Context Protocol exige OAuth?

Não. A autorização é opcional no MCP. Quando ela é usada em transportes baseados em HTTP, a especificação se baseia no OAuth 2.1. As implementações que usam stdio obtêm as credenciais do ambiente. [5]

### O que mudou na revisão 2026-07-28 do Model Context Protocol?

A revisão eliminou a negociação inicial `initialize` e as sessões no nível do protocolo, tornando cada solicitação autossuficiente. Também acrescentou o método `server/discover` e as solicitações com múltiplas idas e voltas (Multi Round-Trip Requests), além de descontinuar Roots, Sampling e Logging. [3]

### Quais linguagens têm SDKs oficiais do Model Context Protocol?

Em 2026-11-21, o projeto listava SDKs oficiais para TypeScript, Python, C#, Go, Rust, Ruby, Java, Swift, PHP e Kotlin. As seis primeiras linguagens estavam classificadas no nível 1 (Tier 1). [7]

## Frases citáveis

- O Model Context Protocol usa mensagens JSON-RPC 2.0. [1]
- Em 2026-11-21, a versão vigente do Model Context Protocol era a 2026-07-28. [2]
- A Anthropic lançou o Model Context Protocol como código aberto em 2024-11-25. [8]
- Em 2025-12-09, a Linux Foundation anunciou que a Anthropic havia contribuído com o Model Context Protocol para a recém-criada Agentic AI Foundation. [9]
- O Model Context Protocol define dois transportes padronizados, stdio e Streamable HTTP. [4]
- A revisão 2026-07-28 do Model Context Protocol removeu a negociação inicial `initialize` e as sessões no nível do protocolo, tornando-o sem estado. [3]
- A autorização é opcional no Model Context Protocol e se baseia no OAuth 2.1 nos transportes que usam HTTP. [5]
- O próximo lançamento da especificação do Model Context Protocol está previsto para 2027-03-30, segundo o anúncio dos mantenedores de 2026-11-11. [12]

## Linha do tempo

- 2024-11-25: A Anthropic lança o Model Context Protocol como código aberto. [8]
- 2025-03-26: É lançada a revisão 2025-03-26, que descontinua o transporte HTTP+SSE. [10][3]
- 2025-06-18: É lançada a revisão 2025-06-18. [10]
- 2025-11-25: É lançada a revisão 2025-11-25, com suporte experimental a tarefas. [10][12]
- 2025-12-09: A Linux Foundation anuncia a Agentic AI Foundation, para a qual a Anthropic contribui com o Model Context Protocol. [9]
- 2026-07-28: É lançada a revisão 2026-07-28, que torna o protocolo sem estado. [11][3]
- 2026-11-11: Os mantenedores principais anunciam um calendário semestral e indicam 2027-03-30 como a data prevista para o próximo lançamento. [12]

## Fontes

1. Specification - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/2026-07-28 (verificado 2026-11-21; tier 3: official site)
2. Versioning - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/versioning (verificado 2026-11-21; tier 3: official site)
3. Key Changes - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/2026-07-28/changelog (verificado 2026-11-21; tier 3: official site)
4. Overview - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/2026-07-28/basic/transports (verificado 2026-11-21; tier 3: official site)
5. Authorization - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization (verificado 2026-11-21; tier 3: official site)
6. Governance and Stewardship - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/community/governance (verificado 2026-11-21; tier 3: official site)
7. SDKs - Model Context Protocol. Model Context Protocol project. https://modelcontextprotocol.io/docs/sdk (verificado 2026-11-21; tier 3: official site)
8. Introducing the Model Context Protocol. Anthropic. publicado 2024-11-25. https://www.anthropic.com/news/model-context-protocol (verificado 2026-11-21; tier 3: official site)
9. Linux Foundation Announces the Formation of the Agentic AI Foundation (AAIF), Anchored by New Project Contributions Including Model Context Protocol (MCP), goose and AGENTS.md. The Linux Foundation. publicado 2025-12-09. https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation (verificado 2026-11-21; tier 3: official site)
10. Releases · modelcontextprotocol/modelcontextprotocol · GitHub. Model Context Protocol project (GitHub). https://github.com/modelcontextprotocol/modelcontextprotocol/releases (verificado 2026-11-21; tier 3: official site)
11. The 2026-07-28 Specification. Model Context Protocol Blog. publicado 2026-07-28. https://blog.modelcontextprotocol.io/posts/2026-07-28/ (verificado 2026-11-21; tier 3: official site)
12. A More Predictable Release Cycle for MCP. Model Context Protocol Blog. publicado 2026-11-11. https://blog.modelcontextprotocol.io/posts/mcp-release-cycle/ (verificado 2026-11-21; tier 3: official site)

## Citar esta página

Mimirwiki. "Model Context Protocol." Versão 6b50a547, 2026-11-21. https://mimirwiki.com/pt/wiki/model-context-protocol
