---
title: "DeepSeek Harness"
subtitle: "Ambiente de execução de agentes de IA de código aberto, baseado em plugins e desenvolvido pela DeepSeek AI, com conectores experimentais de mensagens instantâneas"
canonical_url: https://mimirwiki.com/pt/wiki/deepseek-harness
language: pt
page_class: entity
revision_sha256: c4843c085eb4f93329d41bfe00f4af1669c9f6dcc586c66358a74bd7a6109d52
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/deepseek-harness.md
  txt: https://mimirwiki.com/pt/wiki/deepseek-harness.txt
  json: https://mimirwiki.com/pt/wiki/deepseek-harness.json
  jsonld: https://mimirwiki.com/pt/wiki/deepseek-harness.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepseek-harness
  ko: https://mimirwiki.com/ko/wiki/deepseek-harness
  ja: https://mimirwiki.com/ja/wiki/deepseek-harness
  zh: https://mimirwiki.com/zh/wiki/deepseek-harness
  es: https://mimirwiki.com/es/wiki/deepseek-harness
  de: https://mimirwiki.com/de/wiki/deepseek-harness
  fr: https://mimirwiki.com/fr/wiki/deepseek-harness
  ru: https://mimirwiki.com/ru/wiki/deepseek-harness
  it: https://mimirwiki.com/it/wiki/deepseek-harness
  hi: https://mimirwiki.com/hi/wiki/deepseek-harness
  ar: https://mimirwiki.com/ar/wiki/deepseek-harness
---

# DeepSeek Harness

> DeepSeek Harness (dsh) é o ambiente de execução de agentes de IA de código aberto da DeepSeek AI, baseado em plugins do Cordis e disponível em versão preliminar para desenvolvedores. A pré-versão dsh-v0.2.3-alpha.3, de 28 de novembro de 2026, introduziu pacotes experimentais de mensagens instantâneas (@deepseek-ai/dsh-im e @deepseek-ai/dsh-im-bundle, para Feishu/Lark e QQ), gerenciamento de conectores MCP e plugins de voz.

DeepSeek Harness (`dsh`) é um ambiente e framework de execução de agentes de IA de código aberto, desenvolvido pela DeepSeek AI sobre uma arquitetura em que tudo é um plugin, baseada no Cordis. Disponibilizado em versão preliminar para desenvolvedores via npm (`npx @deepseek-ai/dsh web`) e GitHub, ele separa o modelo de linguagem subjacente da hospedagem de sessões de agentes, dos conectores de ferramentas e das interfaces de usuário. A pré-versão `dsh-v0.2.3-alpha.3`, publicada em 28 de novembro de 2026 (UTC), adicionou plugins experimentais de mensagens instantâneas (IM), entrada por voz, síntese de fala, visualização nativa de arquivos do Office e uma aba Conectores para servidores do Model Context Protocol (MCP).

**Também conhecido como:** dsh, @deepseek-ai/dsh

## Fatos principais

- **Desenvolvedor:** DeepSeek AI [1]
- **Arquitetura:** Ambiente de execução baseado no Cordis em que tudo é um plugin [1]
- **Pré-versão mais recente:** dsh-v0.2.3-alpha.3 (publicada em 28 de novembro de 2026, UTC) (em 2026-11-30) [2]
- **Estágio de desenvolvimento:** Versão preliminar para desenvolvedores, com previsão de mudanças que rompem a compatibilidade (em 2026-11-30) [1]
- **Interface web local padrão:** http://127.0.0.1:3080 via npx @deepseek-ai/dsh web (em 2026-11-30) [1]

## Dados básicos

- **Nome do projeto:** DeepSeek Harness (dsh) [1]
- **Desenvolvedor:** DeepSeek AI [1]
- **Framework de plugins:** Cordis [1]
- **Requisito de execução:** Node.js (npm / pnpm) [1]
- **Tag da pré-versão:** dsh-v0.2.3-alpha.3 (2026-11-28 UTC) [2]
- **Pacotes experimentais de mensagens instantâneas:** @deepseek-ai/dsh-im, @deepseek-ai/dsh-im-bundle [3]
- **Adaptadores de mensagens instantâneas documentados:** Feishu/Lark (configuração ativa), QQ (incluído, desativado por padrão) [4]

## Arquitetura do DeepSeek Harness e separação entre o ambiente de execução e os modelos

DeepSeek Harness (`dsh`) é um ambiente de execução de agentes de código aberto criado pela DeepSeek AI com uma arquitetura baseada no Cordis em que tudo é um plugin.[1][6] Em uma pilha de IA, o DeepSeek Harness funciona como a infraestrutura de execução, separada do modelo fundacional. Ele hospeda sessões de agentes, gerencia árvores de arquivos dos espaços de trabalho e árvores de trabalho do Git (worktrees), conecta ferramentas externas e servidores do Model Context Protocol (MCP) e renderiza interfaces para as sessões, como a interface web local e as visualizações para desktop.[1][2]

O repositório identifica explicitamente o DeepSeek Harness como uma versão preliminar para desenvolvedores, em rápida evolução e sujeita a mudanças que rompem a compatibilidade.[1] Com o Node.js, é possível iniciar a interface web local em `http://127.0.0.1:3080` com `npx @deepseek-ai/dsh web` (use `--no-open` para impedir a abertura automática do navegador) ou compilar o projeto a partir do código-fonte com `pnpm install`, `pnpm run build` e `pnpm dsh web`.[1]

## Recursos da pré-versão v0.2.3-alpha.3 do DeepSeek Harness

Publicada em 28 de novembro de 2026 (UTC), a pré-versão `dsh-v0.2.3-alpha.3` (commit `841f76d`) introduziu novos plugins e atualizações nos fluxos de trabalho.[2][5] Entre as principais novidades documentadas nas notas da versão estão a entrada por voz com transcrição na nuvem da DeepSeek, um plugin experimental que usa a síntese de fala da DeepSeek para ler as respostas do assistente após sua conclusão, um plugin experimental de visualização nativa de arquivos do Office no desktop e um plugin experimental de mensagens instantâneas (IM) para iniciar tarefas de agentes e receber respostas em conversas em grupo e individuais.[2]

A mesma versão adicionou à página de gerenciamento de plugins uma aba Conectores para instalar conectores oficiais e configurar ou testar servidores MCP personalizados. Também ampliou as opções de entrada dos subagentes, com troca de modelo e anexos de imagem, permitiu preparar alterações para commit e efetuar commits em árvores de trabalho vinculadas do Git e adicionou suporte unificado à revisão de pull requests do GitHub e merge requests do GitLab.[2]

## Pacotes e adaptadores experimentais de mensagens instantâneas do DeepSeek Harness

Na tag `dsh-v0.2.3-alpha.3`, o DeepSeek Harness divide sua infraestrutura experimental de mensagens instantâneas em dois pacotes documentados: `@deepseek-ai/dsh-im` e `@deepseek-ai/dsh-im-bundle`.[3][4] O `@deepseek-ai/dsh-im` é um serviço de mensagens instantâneas independente de plataforma. Ele autoriza conversas conforme regras, armazena as mensagens autorizadas com números de sequência por conversa, encaminha mensagens às sessões de agentes hospedadas por meio do fluxo sequencial `im/message`, gerencia entregas persistentes à caixa de entrada e confirmações de publicação de mensagens de saída, e disponibiliza as ferramentas `im_*`.[3]

O `@deepseek-ai/dsh-im-bundle` reúne esse serviço, o núcleo de mensagens instantâneas do Satori, os adaptadores para Feishu/Lark e QQ e comandos de conversa iniciados por barra para conectar as conversas autorizadas a uma sessão de agente persistente e compartilhada.[4] A documentação informa que o pacote exige instalação explícita, um aplicativo Feishu e armazenamento local persistente. As listas de remetentes autorizados e as permissões de escrita são configuradas por meio de uma alteração no perfil. O adaptador para QQ vem incluído e fica desativado por padrão.[4]

## Escopo e aspectos ainda sem confirmação sobre o DeepSeek Harness

Os recursos descritos neste artigo sobre o DeepSeek Harness baseiam-se no repositório público do GitHub, nas notas da pré-versão `dsh-v0.2.3-alpha.3`, nos arquivos README dos pacotes experimentais e na página oficial do DeepSeek Harness, verificada em 30 de novembro de 2026.[1][2][3][4][5][6] Permanecem sem confirmação os prazos de estabilização para a disponibilidade geral, a manutenção dos adaptadores de canais a longo prazo para além do escopo experimental documentado e os resultados de avaliações independentes de confiabilidade em produção por períodos prolongados.[1][4]

## Perguntas frequentes

### Qual é a diferença entre o modelo de IA, o DeepSeek Harness e os plugins experimentais de mensagens instantâneas?

O modelo de IA gera raciocínio e texto. O DeepSeek Harness é o ambiente de execução baseado no Cordis que gerencia sessões de agentes, espaços de trabalho e ferramentas MCP. Os pacotes experimentais de mensagens instantâneas (@deepseek-ai/dsh-im e @deepseek-ai/dsh-im-bundle) conectam os canais de conversa autorizados às sessões hospedadas. [1][2][3][4]

### Como executar o DeepSeek Harness localmente?

Com o Node.js instalado, execute npx @deepseek-ai/dsh web para iniciar a interface web local em http://127.0.0.1:3080. Outra opção é clonar o repositório no GitHub e executar pnpm install, pnpm run build e pnpm dsh web. [1]

### Quais plataformas de mensagens estão documentadas no @deepseek-ai/dsh-im-bundle?

Na tag dsh-v0.2.3-alpha.3, o @deepseek-ai/dsh-im-bundle inclui o núcleo de mensagens instantâneas do Satori e adaptadores para Feishu/Lark e QQ. O Feishu exige um aplicativo Feishu e armazenamento local persistente. O adaptador para QQ vem incluído e fica desativado por padrão. [4]

### O DeepSeek Harness é considerado estável para uso em produção?

Não. O repositório informa que o DeepSeek Harness está em versão preliminar para desenvolvedores, evolui rapidamente e está sujeito a mudanças que rompem a compatibilidade. O pacote de mensagens instantâneas é experimental e exige instalação explícita. [1][4]

## Frases citáveis

- DeepSeek Harness (dsh) é um ambiente de execução de agentes de IA de código aberto, criado pela DeepSeek AI sobre uma arquitetura de plugins baseada no Cordis. [1]
- O comando npx @deepseek-ai/dsh web inicia a interface web do DeepSeek Harness em http://127.0.0.1:3080 por padrão. [1]
- A pré-versão dsh-v0.2.3-alpha.3, de 28 de novembro de 2026 (UTC), adicionou mensagens instantâneas experimentais, entrada por voz, síntese de fala, visualização de arquivos do Office no desktop e uma aba Conectores para servidores MCP. [2]
- O @deepseek-ai/dsh-im funciona como um serviço de mensagens instantâneas independente de plataforma que gerencia a autorização de conversas por regras, o armazenamento de mensagens com numeração sequencial por conversa, as confirmações persistentes e as sessões de agentes hospedadas. [3]
- O @deepseek-ai/dsh-im-bundle é um pacote experimental de instalação opcional que reúne o núcleo de mensagens instantâneas do Satori, o adaptador para Feishu/Lark e o adaptador para QQ, desativado por padrão. [4]

## Linha do tempo

- 2026-11-28: A DeepSeek AI publica a pré-versão dsh-v0.2.3-alpha.3, que adiciona plugins experimentais de mensagens instantâneas, uma aba Conectores para servidores MCP, recursos de voz e visualização de arquivos do Office. [2][5]

## Fontes

1. GitHub - deepseek-ai/deepseek-harness: DeepSeek Harness: Everything is a Plugin.. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness (verificado 2026-11-30; tier 3: official site)
2. Release v0.2.3-alpha.3 - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). publicado 2026-11-28. https://github.com/deepseek-ai/deepseek-harness/releases/tag/dsh-v0.2.3-alpha.3 (verificado 2026-11-30; tier 3: official site)
3. @deepseek-ai/dsh-im Package Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im/README.md (verificado 2026-11-30; tier 3: official site)
4. @deepseek-ai/dsh-im-bundle Package Bundle Reference (dsh-v0.2.3-alpha.3). DeepSeek AI (GitHub). https://raw.githubusercontent.com/deepseek-ai/deepseek-harness/dsh-v0.2.3-alpha.3/packages/experimental/im-bundle/README.md (verificado 2026-11-30; tier 3: official site)
5. Releases - deepseek-ai/deepseek-harness. DeepSeek AI (GitHub). https://github.com/deepseek-ai/deepseek-harness/releases (verificado 2026-11-30; tier 3: official site)
6. DeepSeek Harness. DeepSeek AI. https://www.deepseek.com/en/harness/ (verificado 2026-11-30; tier 3: official site)

## Citar esta página

Mimirwiki. "DeepSeek Harness." Versão c4843c08, 2026-11-30. https://mimirwiki.com/pt/wiki/deepseek-harness
