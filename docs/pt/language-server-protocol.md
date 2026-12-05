---
title: "Language Server Protocol (LSP)"
subtitle: "Protocolo aberto baseado em JSON-RPC que padroniza a comunicação entre editores de código e servidores de linguagem"
canonical_url: https://mimirwiki.com/pt/wiki/language-server-protocol
language: pt
page_class: concept
revision_sha256: ffad685d39ad92400ae124fdc4d0a3eedf46548d27f8f1228fed9ea0439779e5
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/language-server-protocol.md
  txt: https://mimirwiki.com/pt/wiki/language-server-protocol.txt
  json: https://mimirwiki.com/pt/wiki/language-server-protocol.json
  jsonld: https://mimirwiki.com/pt/wiki/language-server-protocol.jsonld
translations:
  en: https://mimirwiki.com/wiki/language-server-protocol
  ko: https://mimirwiki.com/ko/wiki/language-server-protocol
  ja: https://mimirwiki.com/ja/wiki/language-server-protocol
  zh: https://mimirwiki.com/zh/wiki/language-server-protocol
  es: https://mimirwiki.com/es/wiki/language-server-protocol
  de: https://mimirwiki.com/de/wiki/language-server-protocol
  fr: https://mimirwiki.com/fr/wiki/language-server-protocol
  ru: https://mimirwiki.com/ru/wiki/language-server-protocol
  it: https://mimirwiki.com/it/wiki/language-server-protocol
  hi: https://mimirwiki.com/hi/wiki/language-server-protocol
  ar: https://mimirwiki.com/ar/wiki/language-server-protocol
---

# Language Server Protocol (LSP)

> O Language Server Protocol (LSP) é um protocolo padrão baseado em JSON-RPC 2.0, criado em 2016 pela Microsoft, pela Red Hat e pela Codenvy para desvincular as ferramentas de linguagem de programação de editores de código e IDEs específicos. O protocolo separa o editor (cliente) do processo de análise (servidor de linguagem) e permite que ambos negociem os recursos disponíveis na inicialização. Assim, um mesmo servidor, como o clangd, pode atender a vários editores. A versão 3.18, de 4 de junho de 2026, é a especificação mais recente publicada.

O Language Server Protocol (LSP) é um padrão aberto de comunicação que define como editores de código e ambientes de desenvolvimento integrados (IDEs) interagem com servidores de linguagem independentes para oferecer recursos como preenchimento automático de código, navegação até a definição e busca de referências.

**Também conhecido como:** LSP, Language Server Protocol

## Fatos principais

- **Anúncio inicial:** 27 de junho de 2016 (Microsoft, Red Hat e Codenvy) [6]
- **Formato das mensagens:** JSON-RPC 2.0 [5]
- **Especificação mais recente:** Versão 3.18 (4 de junho de 2026) [1]
- **Versão de referência anterior:** Versão 3.17.0 (10 de maio de 2022) [2]
- **Identificação dos recursos disponíveis:** Negociação de recursos entre cliente e servidor na inicialização [3]
- **Exemplo de servidor:** clangd (servidor de linguagem do LLVM para C e C++) [7]

## Dados básicos

- **Categoria:** Protocolo para ferramentas de desenvolvimento [1]
- **Criadores:** Microsoft, Red Hat e Codenvy [6]
- **Comunicação:** Solicitações, respostas e notificações em JSON-RPC 2.0 [5]
- **Versão mais recente:** 3.18.0 (2026-06-04) [3]
- **Operações principais:** Preenchimento de código, informações ao passar o cursor, navegação até a definição e busca de referências [4]
- **Site oficial:** microsoft.github.io/language-server-protocol [1]

## Finalidade e desacoplamento entre cliente e servidor

Antes do Language Server Protocol (LSP), oferecer recursos avançados de suporte a linguagens, como preenchimento automático de código, diagnósticos, navegação até a definição e busca de referências a símbolos, exigia desenvolver um plugin específico para cada combinação de M editores e N linguagens de programação.[4][6] Anunciado em 27 de junho de 2016 pela Microsoft, pela Red Hat e pela Codenvy, o LSP reduziu as M × N integrações a M clientes e N servidores.[6]

Com o LSP, o editor ou ambiente de desenvolvimento integrado (IDE) atua como cliente leve, enquanto a análise sintática, a verificação de tipos e a análise semântica são executadas em um processo separado, o servidor de linguagem, que pode ser escrito em qualquer linguagem de programação.[1][4]

## Mensagens em JSON-RPC 2.0 e negociação de recursos

O LSP usa mensagens estruturadas conforme a especificação JSON-RPC 2.0. As solicitações, respostas e notificações unidirecionais são transmitidas por canais como os fluxos de entrada e saída padrão ou por sockets.[3][5]

Como o suporte a recursos varia entre editores e servidores de linguagem, o LSP negocia os recursos disponíveis durante a troca inicial de mensagens. O cliente declara quais recursos da interface e do protocolo aceita, e o servidor informa exatamente quais recursos de linguagem oferece, como preenchimento de código, formatação ou tokens semânticos.[3][4]

## Evolução da especificação (da versão 3.17 à 3.18)

A Microsoft mantém a especificação oficial do LSP disponível publicamente no GitHub Pages.[1] A versão 3.17.0 foi publicada no histórico de alterações da especificação em 10 de maio de 2022 e serviu durante vários anos como referência para editores e servidores modernos.[2]

Em 4 de dezembro de 2026, o portal oficial do LSP apresenta a versão 3.18 como a especificação mais recente e registra a versão 3.18.0 com data de 4 de junho de 2026 no histórico de alterações.[1][3] O site também menciona o trabalho relacionado ao Language Server Index Format (LSIF), voltado ao pré-cálculo de informações de análise de código.[1]

## Implementações e compatibilidade

A documentação do Visual Studio Code descreve uma separação clara entre uma extensão leve do editor (cliente) e um processo independente que atua como servidor de linguagem.[4] Um exemplo amplamente utilizado é o clangd, do LLVM, que oferece preenchimento de código em C e C++, diagnósticos de compilação e referências cruzadas a qualquer editor compatível com o LSP.[7]

Como os recursos do LSP são opcionais e evoluem a cada versão, a compatibilidade com o protocolo, por si só, não define quais recursos estão disponíveis. O conjunto exato depende do cliente do editor e do que é documentado nas notas de versão do servidor de linguagem.[3][4]

## Perguntas frequentes

### Por que um mesmo servidor de linguagem pode ser usado em vários editores?

O LSP padroniza a comunicação entre o cliente do editor e um servidor de linguagem independente por meio do JSON-RPC 2.0. Assim, qualquer editor que implemente um cliente LSP pode se comunicar com qualquer servidor de linguagem sem precisar de plugins específicos para cada linguagem. [1][4][5]

### Como o editor e o servidor de linguagem sabem quais recursos são compatíveis?

Na troca inicial de mensagens, o cliente e o servidor trocam objetos que declaram exatamente quais recursos do LSP cada parte implementa. [3]

### Qual é a versão mais recente da especificação do LSP?

Em 4 de dezembro de 2026, o site oficial do LSP, mantido pela Microsoft, lista a versão 3.18 como a especificação mais recente e registra a versão 3.18.0 com data de 4 de junho de 2026. [1][3]

### Qual é um exemplo de servidor de linguagem LSP amplamente utilizado?

O clangd, do LLVM, é um servidor de linguagem de código aberto amplamente utilizado que oferece recursos de análise de código C e C++ a editores compatíveis com o LSP. [7]

## Frases citáveis

- O LSP separa os editores de código (clientes) dos processos de análise de linguagem (servidores) por meio de mensagens em JSON-RPC 2.0, permitindo que um mesmo servidor atenda a vários editores. [1][4][5]
- A Microsoft, a Red Hat e a Codenvy anunciaram publicamente a colaboração para criar o Language Server Protocol em 27 de junho de 2016. [6]
- Durante a inicialização, os clientes e os servidores LSP trocam declarações de recursos para que ambas as partes saibam quais funcionalidades de linguagem são compatíveis. [3][4]
- O site oficial do LSP lista a versão 3.18 como a especificação mais recente. A versão 3.18.0, de 4 de junho de 2026, sucede a versão 3.17.0, de 10 de maio de 2022. [1][2][3]

## Linha do tempo

- 2016-06-27: A Microsoft, a Red Hat e a Codenvy anunciam o Language Server Protocol para permitir o uso de ferramentas de linguagem em diferentes editores. [6]
- 2022-05-10: O lançamento da especificação LSP 3.17.0 é registrado no histórico oficial de alterações. [2]
- 2026-06-04: O lançamento da especificação LSP 3.18.0 é registrado como a versão oficial mais recente. [1][3]

## Fontes

1. Official page for Language Server Protocol. Microsoft (GitHub Pages). publicado 2026-06-04. https://microsoft.github.io/language-server-protocol/ (verificado 2026-12-04; tier 3: official site)
2. Language Server Protocol Specification - 3.17. Microsoft. publicado 2022-05-10. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/ (verificado 2026-12-04; tier 3: official site)
3. Language Server Protocol Specification - 3.18. Microsoft. publicado 2026-06-04. https://microsoft.github.io/language-server-protocol/specifications/lsp/3.18/specification/ (verificado 2026-12-04; tier 3: official site)
4. Language Server Extension Guide. Visual Studio Code Documentation. publicado 2026-12-02. https://code.visualstudio.com/api/language-extensions/language-server-extension-guide (verificado 2026-12-04; tier 3: official site)
5. JSON-RPC 2.0 Specification. JSON-RPC Working Group. publicado 2013-01-04. https://www.jsonrpc.org/specification (verificado 2026-12-04; tier 2: academic or news)
6. A Common Protocol for Languages. Visual Studio Code Blog. publicado 2016-06-27. https://code.visualstudio.com/blogs/2016/06/27/common-language-protocol (verificado 2026-12-04; tier 3: official site)
7. clangd - What is clangd?. LLVM Project. publicado 2026-01-01. https://clangd.llvm.org/ (verificado 2026-12-04; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Language Server Protocol (LSP)." Versão ffad685d, 2026-12-04. https://mimirwiki.com/pt/wiki/language-server-protocol
