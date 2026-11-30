---
title: "JSON-RPC"
subtitle: "Protocolo de chamada de procedimento remoto sem estado, independente do transporte e com mensagens codificadas em JSON"
canonical_url: https://mimirwiki.com/pt/wiki/json-rpc
language: pt
page_class: anchor
revision_sha256: 9220afb5b54f1c1c96232a647ae082b6c35df2f88a9978ef462c74c694c5e4e1
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/pt/wiki/json-rpc.md
  txt: https://mimirwiki.com/pt/wiki/json-rpc.txt
  json: https://mimirwiki.com/pt/wiki/json-rpc.json
  jsonld: https://mimirwiki.com/pt/wiki/json-rpc.jsonld
translations:
  en: https://mimirwiki.com/wiki/json-rpc
  ko: https://mimirwiki.com/ko/wiki/json-rpc
  ja: https://mimirwiki.com/ja/wiki/json-rpc
  zh: https://mimirwiki.com/zh/wiki/json-rpc
  es: https://mimirwiki.com/es/wiki/json-rpc
  de: https://mimirwiki.com/de/wiki/json-rpc
  fr: https://mimirwiki.com/fr/wiki/json-rpc
  ru: https://mimirwiki.com/ru/wiki/json-rpc
  it: https://mimirwiki.com/it/wiki/json-rpc
  hi: https://mimirwiki.com/hi/wiki/json-rpc
  ar: https://mimirwiki.com/ar/wiki/json-rpc
---

# JSON-RPC

> JSON-RPC é um protocolo leve e sem estado de chamada de procedimento remoto (RPC) que codifica em JSON requisições, respostas, notificações, erros e chamadas em lote. A versão 2.0, publicada pelo Grupo de Trabalho do JSON-RPC em 2010 e atualizada em 2013, é independente do transporte e funciona por HTTP, por sockets ou dentro de um mesmo processo. MCP, LSP e clientes do Ethereum usam o protocolo para trocar mensagens.

JSON-RPC é um protocolo leve e sem estado de chamada de procedimento remoto (RPC) que codifica mensagens em JavaScript Object Notation (JSON). O Grupo de Trabalho do JSON-RPC publicou a versão 2.0 em 2010-03-26, com base em um rascunho de 2009-05-24, e atualizou o texto da especificação pela última vez em 2013-01-04. Em 2026-11-23, o JSON-RPC 2.0 continuava sendo a versão vigente. A especificação define as estruturas de dados de requisições, respostas, notificações, erros e lotes, bem como suas regras de processamento, e deixa a escolha da camada de transporte a cargo das implementações. O JSON-RPC é o formato básico de mensagens do Model Context Protocol (MCP), do Language Server Protocol (LSP), das APIs dos clientes de execução do Ethereum e do protocolo de gerenciamento de banco de dados do Open vSwitch (OVSDB).

**Também conhecido como:** JSON-RPC 2.0, JSON-RPC 1.0, Chamada de procedimento remoto em JSON

## Fatos principais

- **Versão vigente:** 2.0 (publicada em 2010-03-26 e atualizada em 2013-01-04) (em 2026-11-23) [1]
- **Primeira versão:** 1.0 (2005) [2]
- **Autor:** Grupo de Trabalho do JSON-RPC [1]
- **Formato de dados:** JSON (RFC 4627) [1]
- **Transporte:** Independente do transporte (dentro de um processo, por sockets, por HTTP ou por outros canais de mensagens) [1]

## Dados básicos

- **Tipo:** Protocolo leve e sem estado de chamada de procedimento remoto (RPC) [1]
- **Autor:** Grupo de Trabalho do JSON-RPC [1]
- **Primeira versão:** JSON-RPC 1.0 (2005) [2]
- **Versão vigente:** JSON-RPC 2.0 (publicada em 2010-03-26 e atualizada em 2013-01-04) (em 2026-11-23) [1]
- **Formato de dados:** JSON (quatro tipos primitivos e dois tipos estruturados) [1]
- **Padrão JSON:** RFC 8259 (dezembro de 2017, substitui as RFCs 7159 e 4627) (em 2026-11-23) [4]
- **Transporte:** Independente do transporte (dentro de um processo, por sockets, por HTTP ou por outros mecanismos de troca de mensagens) [1]
- **Tipos de mensagem:** Requisição, resposta, notificação, erro e lote [1]
- **Códigos de erro reservados:** -32768 a -32000 (predefinidos: -32700 e -32600 a -32603; de servidor: -32000 a -32099) [1]
- **Prefixo de extensão:** rpc. (reservado para extensões opcionais do sistema) [1]
- **Descrição da interface:** Especificação OpenRPC (versão 1.4.x, método de descoberta rpc.discover) (em 2026-11-23) [10]

## O que é JSON-RPC

JSON-RPC é um protocolo leve e sem estado de chamada de procedimento remoto (RPC) que codifica chamadas de métodos e suas respostas como dados em JavaScript Object Notation (JSON).[1] A especificação JSON-RPC 2.0 define um pequeno conjunto de estruturas de dados e regras para processá-las, mantendo o protocolo independente de qualquer transporte de rede específico.[1] Em 2026-11-23, o JSON-RPC 2.0 continuava sendo a especificação vigente mantida pelo Grupo de Trabalho do JSON-RPC. A versão foi publicada em 2010-03-26 a partir de um rascunho de 2009-05-24 e recebeu a última atualização do texto em 2013-01-04.[1]

O JSON-RPC usa o sistema de tipos do JSON, que compreende quatro tipos primitivos (cadeia de caracteres, número, booleano e nulo) e dois tipos estruturados (objeto e array).[1][4] O texto do JSON-RPC 2.0 cita a RFC 4627 como referência para o JSON.[1] Em dezembro de 2017, a Internet Engineering Task Force (IETF) publicou a RFC 8259 para substituir a RFC 7159, que já havia tornado obsoletos a RFC 4627 e seu registro original do tipo de mídia `application/json`.[4] A RFC 8259 alinha a gramática do JSON à ECMA-404 e observa que implementações que produzem somente objetos ou arrays JSON no nível superior do texto mantêm a interoperabilidade com todos os analisadores sintáticos conformes, em linha com o uso de objetos individuais e arrays em lote pelo JSON-RPC.[1][4]

No JSON-RPC 2.0, o cliente é a parte que emite objetos de requisição e processa objetos de resposta, enquanto o servidor processa objetos de requisição e emite objetos de resposta.[1] Uma única implementação pode desempenhar os dois papéis ao mesmo tempo, tanto perante interlocutores distintos quanto perante um mesmo interlocutor. A especificação deixa a coordenação de sessões bidirecionais a cargo das camadas superiores.[1] A correspondência entre nomes de membros no cliente e no servidor distingue maiúsculas de minúsculas, e a especificação trata os termos função, método e procedimento como equivalentes.[1]

## Estrutura das mensagens do JSON-RPC 2.0

O JSON-RPC 2.0 define três formas básicas de mensagem: o objeto de requisição, a notificação e o objeto de resposta.[1] Todo objeto de requisição ou de resposta conforme à especificação inclui um membro `jsonrpc` cujo valor, do tipo cadeia de caracteres, deve ser exatamente `"2.0"`.[1]

Um objeto de requisição do JSON-RPC 2.0 invoca um método remoto e contém até quatro membros.[1]

- `jsonrpc`: cadeia de caracteres obrigatória que especifica a versão do protocolo, sempre `"2.0"`.
- `method`: cadeia de caracteres obrigatória que identifica o procedimento a invocar. Os nomes de métodos que começam com `rpc.` (as letras `rpc` seguidas de um ponto, U+002E) são reservados para métodos internos do RPC e extensões opcionais do sistema.
- `params`: valor estruturado opcional que contém os argumentos da chamada. Quando presentes, os parâmetros são fornecidos por posição, em um array JSON na ordem esperada pelo servidor, ou por nome, em um objeto JSON cujos nomes de membros correspondem exatamente aos nomes de parâmetros esperados pelo servidor, incluindo maiúsculas e minúsculas.
- `id`: identificador opcional definido pelo cliente. Quando presente, deve ser uma cadeia de caracteres, um número ou um valor nulo. O uso de um valor nulo como `id` da requisição é desaconselhado porque respostas cujo `id` é desconhecido usam um valor nulo e o JSON-RPC 1.0 usava um `id` nulo para notificações. Valores numéricos de `id` também devem omitir a parte fracionária, pois formatos binários de ponto flutuante não conseguem representar exatamente muitas frações decimais.

Uma notificação do JSON-RPC 2.0 é um objeto de requisição que omite o membro `id`.[1] A ausência de `id` indica que o cliente não espera resposta, e o servidor não deve retornar um objeto de resposta a uma notificação, inclusive às que forem enviadas em lote.[1] Como não há resposta, não é possível confirmar o processamento de notificações, e o cliente não recebe aviso se ocorrerem erros como parâmetros inválidos ou uma falha interna.[1]

Para cada objeto de requisição que não seja uma notificação, o servidor JSON-RPC 2.0 deve retornar um único objeto de resposta JSON.[1] Um objeto de resposta sempre inclui `"jsonrpc": "2.0"` e um membro `id` igual ao `id` do objeto de requisição, ou nulo quando o servidor não consegue determinar o `id` devido a um erro de análise sintática ou a uma requisição inválida.[1] Cada objeto de resposta deve incluir o membro `result` em caso de sucesso ou o membro `error` em caso de falha. Os dois membros não podem aparecer juntos no mesmo objeto de resposta.[1]

## Objeto de erro e códigos reservados do JSON-RPC 2.0

O JSON-RPC 2.0 informa falhas de métodos por meio de um objeto de erro estruturado no membro `error` do objeto de resposta.[1] O objeto de erro contém dois membros obrigatórios, `code` (um número inteiro que identifica o tipo de erro) e `message` (uma breve descrição textual, de preferência limitada a uma frase concisa), e um membro opcional, `data`, que pode conter qualquer valor primitivo ou estruturado definido pelo servidor com informações adicionais sobre o erro.[1]

O JSON-RPC 2.0 reserva o intervalo de números inteiros de -32768 a -32000, inclusive, para erros predefinidos do protocolo, com códigos semelhantes aos códigos de falha do XML-RPC.[1] Os códigos ainda sem atribuição dentro desse intervalo ficam reservados para uso futuro, enquanto os números inteiros fora do intervalo de -32768 a -32000 estão disponíveis para erros definidos pela aplicação.[1]

| Código | Mensagem | Significado |
| --- | --- | --- |
| -32700 | Erro de análise sintática | O servidor recebeu JSON inválido ou ocorreu um erro ao analisar o texto JSON. |
| -32600 | Requisição inválida | O JSON enviado não é um objeto de requisição válido. |
| -32601 | Método não encontrado | O método solicitado não existe ou está indisponível. |
| -32602 | Parâmetros inválidos | Os parâmetros do método são inválidos. |
| -32603 | Erro interno | Ocorreu um erro interno no JSON-RPC. |
| -32000 a -32099 | Erro de servidor | Reservado para erros de servidor definidos pela implementação. |

Os protocolos que usam JSON-RPC adotam esse esquema de erros e preservam o intervalo reservado.[7] A especificação 3.17 do Language Server Protocol (LSP) mantém os cinco códigos de erro básicos do JSON-RPC (-32700 e -32600 a -32603), indica que o intervalo de -32099 a -32000 está reservado ao JSON-RPC (mantendo apenas os códigos legados -32002 `ServerNotInitialized` e -32001 `UnknownErrorCode` para compatibilidade com versões anteriores) e define erros específicos do protocolo, como -32803 (`RequestFailed`) e -32802 (`ServerCancelled`), em um intervalo separado que começa em -32899.[7]

## Processamento em lote e independência do transporte no JSON-RPC

O JSON-RPC 2.0 permite que o cliente transmita vários objetos de requisição em uma única mensagem, agrupando-os em um array JSON chamado lote.[1] Depois de processar todas as requisições do lote, o servidor retorna um array JSON com um objeto de resposta para cada objeto de requisição que não seja uma notificação.[1] O servidor pode executar as requisições do lote de forma concorrente e em qualquer ordem, e também pode retornar os objetos de resposta em qualquer ordem. O cliente associa as respostas às requisições pelo membro `id` de cada objeto.[1]

O JSON-RPC 2.0 define regras específicas para casos especiais de erros e notificações em lotes.[1] Se o conteúdo do lote for JSON inválido ou um array vazio (`[]`), o servidor retorna um único objeto de resposta com o código de erro -32700 (erro de análise sintática) ou -32600 (requisição inválida), respectivamente, e `"id": null`.[1] Se um array não vazio contiver elementos inválidos, o servidor retorna um array de respostas que inclui um objeto de erro de requisição inválida (-32600) para cada elemento inválido, além das respostas aos elementos válidos.[1] Se todos os itens de um lote forem notificações, o servidor não deve retornar um array vazio e deve se abster de enviar qualquer resposta.[1]

O JSON-RPC 2.0 deixa a delimitação de mensagens e a vinculação a mecanismos de transporte fora da especificação principal, o que permite usar as mesmas estruturas JSON dentro de um mesmo processo, por sockets, por HTTP ou em outros ambientes de troca de mensagens.[1] Em uma etapa anterior do desenvolvimento do protocolo, em 2008-01-15, Jeffrey Damick e o Grupo de Trabalho do JSON-RPC publicaram um rascunho histórico da extensão «JSON-RPC sobre HTTP», voltado para o JSON-RPC 1.2.[3] O rascunho indicava HTTP POST como método preferencial e também descrevia o uso de HTTP GET com parâmetros codificados em Base64 e em formato de URL, observando que clientes e proxies mais antigos poderiam falhar com URIs de mais de 255 bytes. O texto especificava `application/json-rpc` nos cabeçalhos `Content-Type` e `Accept` (também permitia `application/json` ou `application/jsonrequest`), exigia `Content-Length` e associava os códigos de status HTTP aos resultados: 200 para requisições bem-sucedidas, 204 para notificações, 400 para -32600, 404 para -32601 e 500 para -32700, -32602, -32603 e erros de servidor (-32099 a -32000).[3] Os protocolos que adotam JSON-RPC definem suas próprias convenções de transporte. O LSP usa cabeçalhos ASCII no estilo HTTP para delimitar o conteúdo JSON-RPC 2.0 codificado em UTF-8, com `Content-Length` e um `Content-Type` opcional (cujo valor padrão é `application/vscode-jsonrpc; charset=utf-8`), e separa os cabeçalhos do conteúdo com `\r\n\r\n`. Já os nós de execução do Ethereum normalmente aceitam requisições HTTP POST com `Content-Type: application/json`.[7][8]

## Histórico de versões do JSON-RPC: da 1.0 à 2.0

O JSON-RPC 1.0 foi publicado em 2005 como um protocolo de chamada de procedimento remoto ponto a ponto. Dois pares conectados podiam invocar métodos um no outro por um fluxo de bytes, com recomendação de uso de sockets TCP/IP, ou por meio de várias requisições HTTP POST.[2] Um objeto de requisição do JSON-RPC 1.0 continha três propriedades: `method`, `params` (obrigatoriamente um array posicional) e `id` (de qualquer tipo JSON).[2] As notificações usavam `null` como valor de `id`, e os objetos de resposta sempre continham as propriedades `result` e `error`, com `null` na propriedade não utilizada.[2] A versão 1.0 também incluía a propriedade `__jsonclass__` para indicar a classe, permitindo que os pares instanciassem objetos de tipos que iam além dos tipos padrão do JSON.[2]

O JSON-RPC 2.0, publicado em 2010-03-26 com base em um rascunho de 2009-05-24 e atualizado em 2013-01-04, simplificou o protocolo ao definir mensagens sem estado entre cliente e servidor e introduziu alterações que interromperam a compatibilidade com o formato de transmissão da versão 1.0.[1] As implementações podem distinguir as duas versões porque todo objeto de requisição ou de resposta do JSON-RPC 2.0 contém `"jsonrpc": "2.0"`, enquanto os objetos da versão 1.0 omitem esse membro.[1]

| Característica | JSON-RPC 1.0 (2005) | JSON-RPC 2.0 (2010, atualizado em 2013) |
| --- | --- | --- |
| Identificador de versão | Omitido | Membro obrigatório `"jsonrpc": "2.0"` |
| Parâmetros (`params`) | Somente array (por posição) | Array opcional (por posição) ou objeto opcional (por nome) |
| Formato da notificação | `"id": null` | Membro `id` omitido |
| `result` e `error` na resposta | Ambos presentes, com `null` no campo não utilizado | Mutuamente exclusivos, apenas um pode estar presente |
| Requisições em lote | Sem definição na especificação | Array JSON de objetos de requisição |
| Indicação de classe (`__jsonclass__`) | Definida na especificação | Omitida da especificação |
| Modelo de comunicação | Ponto a ponto por fluxo de dados ou HTTP | Papéis de cliente e servidor sem estado e independência do transporte |

O JSON-RPC 2.0 recomenda considerar, quando viável, o processamento de objetos da versão 1.0, mesmo sem os recursos de comunicação ponto a ponto e de indicação de classe dessa versão.[1] O JSON-RPC 1.0 continuou a aparecer em especificações de rede depois da publicação da versão 2.0. Em dezembro de 2013, a IETF publicou a RFC informativa 7047, que define o protocolo de gerenciamento de banco de dados do Open vSwitch (OVSDB). Esse protocolo usa JSON-RPC 1.0 sobre JSON como protocolo de transmissão para configurar pontes de comutadores virtuais, portas, interfaces de túnel, filas e políticas de qualidade de serviço.[5]

## Adoção do JSON-RPC e ferramentas OpenRPC

O JSON-RPC 2.0 funciona como camada de mensagens de vários protocolos importantes para o desenvolvimento de software, a inteligência artificial e as blockchains.[6][7][8] O [Model Context Protocol](https://mimirwiki.com/pt/wiki/model-context-protocol) (MCP), cuja versão mais recente da especificação em 2026-11-23 era a 2026-07-28, usa mensagens JSON-RPC 2.0 para conectar aplicações hospedeiras de grandes modelos de linguagem (LLMs), clientes internos e servidores que disponibilizam recursos, prompts, ferramentas e fluxos de solicitação de informações ao cliente.[6] O MCP se inspira no Language Server Protocol (LSP), mantido pela Microsoft, que transporta mensagens JSON-RPC 2.0 entre editores de código e servidores de linguagem para operações como preenchimento automático, diagnósticos, formatação e navegação por símbolos. Em 2026-11-23, a versão 3.17 da especificação estava arquivada, a 3.18 era indicada como vigente e a 3.19 como a próxima versão.[6][7]

O JSON-RPC 2.0 também é a interface padrão de cliente para os nós de execução do Ethereum.[8][9] Cada cliente de execução do Ethereum disponibiliza uma API JSON-RPC uniforme, permitindo que aplicações consultem o estado da blockchain, recuperem blocos históricos e recibos de transações e enviem transações usando implementações intercambiáveis de nós.[8][9] A documentação do Ethereum agrupa os métodos principais em propagação de informações (gossip: `eth_blockNumber`, `eth_sendRawTransaction`), estado (`eth_getBalance`, `eth_getStorageAt`, `eth_getTransactionCount`, `eth_getCode`, `eth_call`, `eth_estimateGas`) e histórico (`eth_getBlockByNumber`, `eth_getTransactionReceipt`). Quantidades inteiras são codificadas como cadeias hexadecimais compactas com o prefixo `"0x"` (`"0x0"` para zero), e arrays de bytes sem formatação são codificados como cadeias hexadecimais de comprimento par com o prefixo `"0x"`.[8] A especificação canônica da API de execução do Ethereum é mantida no repositório `ethereum/execution-apis` do GitHub sob a licença CC0-1.0 e validada com os clientes usando `speccheck` e o conjunto de testes `rpc-compat` do simulador `hive`.[9] Os clientes de consenso do Ethereum disponibilizam uma API separada, a Beacon API, e os clientes de consenso e de execução trocam mensagens internas do nó pela Engine API.[8]

Para descrever e validar interfaces JSON-RPC 2.0 em formato legível por máquina, a especificação OpenRPC (versão 1.4.x em 2026-11-23, sob licença Apache-2.0) define um formato JSON de descrição de interfaces, independente de linguagem de programação e exclusivo para APIs JSON-RPC 2.0.[10] Um documento OpenRPC, convencionalmente chamado `openrpc.json`, exige os campos `openrpc`, `info` e `methods`, usa o Draft 07 do JSON Schema para definir parâmetros e resultados e aceita [Markdown](https://mimirwiki.com/pt/wiki/markdown) no dialeto do GitHub (GitHub Flavored Markdown) nos campos de descrição.[10] O OpenRPC também define um método de descoberta de serviços chamado `rpc.discover`, que usa o prefixo reservado `rpc.` do JSON-RPC 2.0 para retornar, em tempo de execução, o esquema OpenRPC de uma API.[1][10] Projetos como `ethereum/execution-apis` definem seus métodos JSON-RPC em arquivos YAML no formato OpenRPC e os compilam em um documento `openrpc.json` validado.[9]

## Perguntas frequentes

### O que é JSON-RPC?

JSON-RPC é um protocolo leve e sem estado de chamada de procedimento remoto (RPC) que codifica requisições, respostas, notificações e objetos de erro em JSON. O Grupo de Trabalho do JSON-RPC publicou a versão 2.0 em 2010-03-26, e sua última atualização ocorreu em 2013-01-04. [1]

### Qual é a diferença entre uma notificação e uma requisição comum no JSON-RPC 2.0?

Uma requisição no JSON-RPC 2.0 inclui o membro id, que permite ao servidor associar o objeto de resposta à chamada. Uma notificação omite o membro id, e o servidor não deve enviar nenhuma resposta a ela, inclusive quando ela fizer parte de um lote. [1]

### Quais são os códigos de erro reservados no JSON-RPC 2.0?

O JSON-RPC 2.0 reserva os códigos de erro inteiros de -32768 a -32000 para erros predefinidos do protocolo. O código -32700 indica erro de análise sintática, -32600 indica requisição inválida, -32601 indica método não encontrado, -32602 indica parâmetros inválidos e -32603 indica erro interno. Os códigos de -32000 a -32099 são reservados para erros de servidor definidos pela implementação. [1]

### O JSON-RPC 2.0 exige HTTP como protocolo de transporte?

Não. O JSON-RPC 2.0 é independente do transporte e define apenas estruturas de dados JSON e regras de processamento. As implementações podem operar por HTTP, por sockets, dentro de um mesmo processo ou por outros canais de troca de mensagens. [1]

### O que mudou entre o JSON-RPC 1.0 e o JSON-RPC 2.0?

O JSON-RPC 2.0 introduziu o campo de versão obrigatório "jsonrpc": "2.0", os parâmetros nomeados em objetos JSON, os arrays de requisições em lote e a exclusão mútua entre os campos de resposta result e error. As notificações passaram a omitir id, antes expresso como "id": null, e o recurso de indicação de classe __jsonclass__ da versão 1.0 foi removido. [1][2]

### Quais são os principais protocolos e especificações que usam JSON-RPC?

O Model Context Protocol (MCP), o Language Server Protocol (LSP) e as APIs dos clientes de execução do Ethereum usam JSON-RPC 2.0, enquanto o protocolo de gerenciamento de banco de dados do Open vSwitch (RFC 7047) usa JSON-RPC 1.0. O OpenRPC define um formato padrão de descrição de interfaces legível por máquina, específico para APIs JSON-RPC 2.0. [5][6][7][8][10]

## Frases citáveis

- O JSON-RPC 2.0 foi publicado em 2010-03-26 a partir de um rascunho de 2009-05-24 e recebeu sua última atualização documentada em 2013-01-04. [1]
- Todo objeto de requisição ou de resposta do JSON-RPC 2.0 deve incluir um membro "jsonrpc" cujo valor seja exatamente a cadeia de caracteres "2.0". [1]
- Um objeto de resposta do JSON-RPC 2.0 deve conter exatamente um dos membros "result" e "error". [1]
- O JSON-RPC 2.0 reserva os códigos de erro inteiros de -32768 a -32000 para erros predefinidos do protocolo, com os códigos de -32000 a -32099 destinados a erros de servidor definidos pela implementação. [1]
- No JSON-RPC 2.0, os nomes de métodos que começam com "rpc." são reservados para extensões opcionais do sistema, como o método "rpc.discover" de descoberta de serviços do OpenRPC. [1][10]
- A IETF publicou a RFC 8259 em dezembro de 2017 para padronizar o formato de intercâmbio de dados JSON, em substituição às RFCs 7159 e 4627. [4]
- O Model Context Protocol (versão 2026-07-28) e o Language Server Protocol (versão 3.17) usam JSON-RPC 2.0 como formato básico de mensagens. [6][7]
- Os clientes de execução do Ethereum implementam uma API JSON-RPC 2.0 padronizada, especificada em formato OpenRPC no repositório ethereum/execution-apis, sob a licença CC0-1.0. [8][9]

## Linha do tempo

- 2005: O JSON-RPC.ORG publica a especificação JSON-RPC 1.0 para chamadas de procedimentos remotos ponto a ponto por conexões com fluxo de dados e por HTTP. [2]
- 2008-01-15: Jeffrey Damick e o Grupo de Trabalho do JSON-RPC elaboram o rascunho histórico da extensão JSON-RPC sobre HTTP para a versão 1.2. [3]
- 2009-05-24: O Grupo de Trabalho do JSON-RPC elabora o rascunho que mais tarde serve de base para o JSON-RPC 2.0. [1]
- 2010-03-26: O Grupo de Trabalho do JSON-RPC publica a especificação JSON-RPC 2.0. [1]
- 2013-01-04: O Grupo de Trabalho do JSON-RPC publica a última atualização documentada do texto da especificação JSON-RPC 2.0. [1]
- 2013-12: A IETF publica a RFC informativa 7047, que define o protocolo de gerenciamento de banco de dados do Open vSwitch (OVSDB) com base no JSON-RPC 1.0. [5]
- 2017-12: A IETF publica a RFC 8259, que substitui as RFCs 7159 e 4627 como especificação do JSON na trilha de padronização (Standards Track). [4]
- 2026-07-28: O projeto Model Context Protocol publica a versão 2026-07-28 da especificação, que usa mensagens JSON-RPC 2.0. [6]

## Fontes

1. JSON-RPC 2.0 Specification. JSON-RPC Working Group. publicado 2010-03-26. https://www.jsonrpc.org/specification (verificado 2026-11-23; tier 3: official site)
2. JSON-RPC 1.0 Specification (2005). JSON-RPC Working Group. publicado 2005. https://www.jsonrpc.org/specification_v1 (verificado 2026-11-23; tier 3: official site)
3. JSON-RPC over HTTP. JSON-RPC Working Group. publicado 2008-01-15. https://www.jsonrpc.org/historical/json-rpc-over-http.html (verificado 2026-11-23; tier 3: official site)
4. RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format. Internet Engineering Task Force (IETF). publicado 2017-12. https://www.rfc-editor.org/rfc/rfc8259.txt (verificado 2026-11-23; tier 1: government or public registry)
5. RFC 7047: The Open vSwitch Database Management Protocol. Internet Engineering Task Force (IETF). publicado 2013-12. https://www.rfc-editor.org/rfc/rfc7047.txt (verificado 2026-11-23; tier 1: government or public registry)
6. Specification - Model Context Protocol. Model Context Protocol project. publicado 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28 (verificado 2026-11-23; tier 3: official site)
7. Language Server Protocol Specification - 3.17. Microsoft (LSP). https://microsoft.github.io/language-server-protocol/specifications/lsp/3.17/specification/ (verificado 2026-11-23; tier 3: official site)
8. JSON-RPC API | ethereum.org. ethereum.org. https://ethereum.org/developers/docs/apis/json-rpc/ (verificado 2026-11-23; tier 3: official site)
9. GitHub - ethereum/execution-apis: Collection of APIs provided by Ethereum execution layer clients · GitHub. Ethereum (GitHub). https://github.com/ethereum/execution-apis (verificado 2026-11-23; tier 3: official site)
10. OpenRPC Specification | spec. OpenRPC. https://spec.open-rpc.org/ (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "JSON-RPC." Versão 9220afb5, 2026-11-23. https://mimirwiki.com/pt/wiki/json-rpc
