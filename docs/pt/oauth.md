---
title: "OAuth"
subtitle: "Estrutura aberta de autorização padronizada pela IETF para acesso delegado via HTTP com tokens de acesso"
canonical_url: https://mimirwiki.com/pt/wiki/oauth
language: pt
page_class: anchor
revision_sha256: aa1b4f89a9df6e5c1a4764bfadbeead2c09e54fa15ac007a1ac2920cd9d98a62
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/pt/wiki/oauth.md
  txt: https://mimirwiki.com/pt/wiki/oauth.txt
  json: https://mimirwiki.com/pt/wiki/oauth.json
  jsonld: https://mimirwiki.com/pt/wiki/oauth.jsonld
translations:
  en: https://mimirwiki.com/wiki/oauth
  ko: https://mimirwiki.com/ko/wiki/oauth
  ja: https://mimirwiki.com/ja/wiki/oauth
  zh: https://mimirwiki.com/zh/wiki/oauth
  es: https://mimirwiki.com/es/wiki/oauth
  de: https://mimirwiki.com/de/wiki/oauth
  fr: https://mimirwiki.com/fr/wiki/oauth
  ru: https://mimirwiki.com/ru/wiki/oauth
  it: https://mimirwiki.com/it/wiki/oauth
  hi: https://mimirwiki.com/hi/wiki/oauth
  ar: https://mimirwiki.com/ar/wiki/oauth
---

# OAuth

> OAuth é uma estrutura de autorização da IETF que permite a um aplicativo acessar recursos HTTP com um token emitido por um servidor de autorização, sem receber as credenciais do proprietário do recurso. O OAuth 2.0 foi publicado na RFC 6749 em outubro de 2012 e atualizado pela RFC 9700 em janeiro de 2025. O OpenID Connect e o Model Context Protocol usam OAuth para autorização.

OAuth é uma estrutura aberta de autorização para serviços HTTP que permite a um aplicativo de terceiros obter acesso limitado a recursos protegidos, em nome do proprietário do recurso ou em nome próprio, usando um token de acesso. Inicialmente estabilizado como especificação comunitária em outubro de 2007 e documentado como OAuth 1.0 na RFC 5849 (abril de 2010), o protocolo foi substituído pelo OAuth 2.0 na trilha de padronização da IETF, com a publicação das RFCs 6749 e 6750 em outubro de 2012. Especificações posteriores da IETF ampliaram o OAuth 2.0 com a chave de prova para troca de código (Proof Key for Code Exchange, RFC 7636), os metadados do servidor de autorização (RFC 8414), as melhores práticas atuais de segurança do OAuth 2.0 (RFC 9700, BCP 240) e os metadados de recursos protegidos (RFC 9728). Em 23 de novembro de 2026, o Grupo de Trabalho OAuth da IETF desenvolvia o OAuth 2.1 (draft-ietf-oauth-v2-1-17) para reunir o OAuth 2.0 e seus requisitos de segurança posteriores em uma única especificação.

**Também conhecido como:** OAuth 2.0, OAuth 2.1, OAuth 1.0, A estrutura de autorização OAuth 2.0, RFC 6749

## Fatos principais

- **Órgão de padronização:** Grupo de Trabalho OAuth da Internet Engineering Task Force (IETF) [8]
- **Especificação principal:** RFC 6749 (OAuth 2.0, outubro de 2012) [1]
- **Melhores práticas de segurança (BCP):** RFC 9700 / BCP 240 (janeiro de 2025) [6]
- **Papéis:** Proprietário do recurso, servidor de recursos, cliente, servidor de autorização [1]
- **Situação do rascunho do OAuth 2.1:** draft-ietf-oauth-v2-1-17 (Internet-Draft ativo, atualizado em 30 de outubro de 2026) (em 2026-11-23) [8]

## Dados básicos

- **Tipo:** Estrutura de autorização para HTTP [1]
- **Órgão de padronização:** Grupo de Trabalho OAuth da Internet Engineering Task Force (IETF) [8]
- **OAuth 1.0:** Estabilizado em outubro de 2007. Revisão A em junho de 2009. RFC 5849 (informativa, abril de 2010) [4]
- **Estrutura OAuth 2.0:** RFC 6749 (trilha de padronização, outubro de 2012, editor D. Hardt) [1]
- **Uso de tokens ao portador:** RFC 6750 (trilha de padronização, outubro de 2012, com uso obrigatório de TLS) [2]
- **PKCE:** RFC 7636 (trilha de padronização, setembro de 2015) [3]
- **Metadados do servidor:** RFC 8414 (trilha de padronização, junho de 2018) [5]
- **Melhores práticas de segurança (BCP):** RFC 9700 / BCP 240 (janeiro de 2025, atualiza as RFCs 6749, 6750 e 6819) [6]
- **Metadados de recursos protegidos:** RFC 9728 (trilha de padronização, abril de 2025) [7]
- **Situação do OAuth 2.1:** Internet-Draft ativo draft-ietf-oauth-v2-1-17 (atualizado em 30 de outubro de 2026, com expiração em 4 de maio de 2027) (em 2026-11-23) [8]
- **Papéis no OAuth 2.0:** Proprietário do recurso, servidor de recursos, cliente, servidor de autorização [1]
- **Protocolos baseados no OAuth 2.0:** OpenID Connect, UMA 2.0, IndieAuth [9]

## Origens do OAuth e transição do OAuth 1.0 para o OAuth 2.0

O OAuth separa o papel do cliente de terceiros do papel do proprietário do recurso, de modo que um aplicativo possa acessar recursos HTTP com um token de acesso emitido por um servidor de autorização, sem precisar manter as credenciais do proprietário.[1] No modelo tradicional de compartilhamento de senhas entre cliente e servidor, os aplicativos de terceiros precisavam armazenar as senhas dos usuários em texto claro e recebiam acesso amplo, sem limites de escopo ou de validade. Revogar o acesso de um aplicativo exigia alterar a senha, e o comprometimento de um aplicativo expunha a senha do usuário e todos os dados protegidos.[1]

O OAuth 1.0 foi criado por uma pequena comunidade de desenvolvedores web para permitir o acesso delegado a recursos protegidos.[4] A especificação foi estabilizada na versão 1.0 em outubro de 2007 e revisada em junho de 2009 com o nome OAuth Core 1.0 Revision A (`oauth.net/core/1.0a`).[4] Os autores originais transferiram o controle das alterações à IETF, que publicou em abril de 2010 a RFC 5849 (editada por E. Hammer-Lahav), um documento informativo que abrangia a revisão A e as erratas registradas.[4] O OAuth 1.0 definia três papéis: cliente (originalmente Consumer), servidor (originalmente Service Provider) e proprietário do recurso (originalmente User).[4] Usava três classes de credenciais compostas de um identificador e um segredo compartilhado (credenciais do cliente, temporárias e de token) e autenticava requisições HTTP com valores de uso único (nonces), marcas de tempo e assinaturas criptográficas (`HMAC-SHA1`, `RSA-SHA1` ou `PLAINTEXT`).[4]

Em outubro de 2012, a IETF publicou o OAuth 2.0 na trilha de padronização com a RFC 6749 (editada por D. Hardt), juntamente com a RFC 6750 sobre o uso de tokens ao portador (de M. Jones e D. Hardt).[1][2] A RFC 6749 substitui a RFC 5849 e a torna obsoleta.[1] O OAuth 2.0 foi projetado para HTTP e não oferece retrocompatibilidade com o OAuth 1.0, embora as duas versões possam coexistir em uma rede e uma implementação possa oferecer suporte a ambas.[1] O uso do OAuth 2.0 com protocolos diferentes do HTTP está fora do escopo da RFC 6749.[1]

## Papéis, endpoints, tokens e tipos de concessão no OAuth 2.0

Na RFC 6749, o OAuth 2.0 define quatro papéis para o acesso delegado a recursos HTTP.[1]

| Papel | Definição na RFC 6749 |
| --- | --- |
| Proprietário do recurso | Entidade capaz de conceder acesso a um recurso protegido. Quando é uma pessoa, recebe o nome de usuário final |
| Servidor de recursos | Servidor que hospeda os recursos protegidos e aceita e responde a requisições que usam tokens de acesso |
| Cliente | Aplicativo que faz requisições a recursos protegidos em nome do proprietário do recurso e com sua autorização |
| Servidor de autorização | Servidor que emite tokens de acesso para o cliente após autenticar o proprietário do recurso e obter a autorização |

O servidor de autorização e o servidor de recursos podem funcionar no mesmo servidor ou como entidades separadas. Um único servidor de autorização pode emitir tokens de acesso aceitos por vários servidores de recursos.[1] A RFC 6749 define dois endpoints no servidor de autorização, o endpoint de autorização e o endpoint de token, além do endpoint de redirecionamento do cliente.[1] No fluxo abstrato, o cliente obtém uma concessão de autorização do proprietário do recurso, troca essa concessão no servidor de autorização por um token com escopo, prazo de validade e atributos de acesso específicos, e apresenta o token ao servidor de recursos.[1][2] Em alguns fluxos, o cliente apresenta suas próprias credenciais diretamente ao servidor de autorização para obter um token de acesso sem uma concessão do proprietário do recurso.[1][2]

A RFC 6750 especifica como os clientes apresentam tokens de acesso ao portador via HTTP/1.1 com o protocolo de segurança da camada de transporte (Transport Layer Security, TLS), cuja implementação e cujo uso são obrigatórios.[2] Qualquer parte que possua um token ao portador pode usá-lo para acessar os recursos associados sem provar que possui material de chave criptográfica. Por isso, é necessário proteger esses tokens contra divulgação durante o armazenamento e o transporte.[2] A RFC 6750 define três métodos de transmissão: o campo de cabeçalho `Authorization` da requisição com o esquema `Bearer` (`Authorization: Bearer <token>`), um parâmetro no corpo da requisição codificado como formulário e um parâmetro de consulta na URI. O cliente só pode usar um método por requisição.[2] A RFC também registra na IANA o tipo de token de acesso `Bearer` e os valores de erro `invalid_request`, `invalid_token` e `insufficient_scope` do cabeçalho `WWW-Authenticate`.[2]

A RFC 6749 define quatro tipos de concessão de autorização: código de autorização, concessão implícita, credenciais de senha do proprietário do recurso e credenciais do cliente. Ela também prevê a emissão de tokens de atualização e um mecanismo de concessões de extensão.[1] Especificações posteriores da IETF acrescentaram fluxos como a concessão de autorização de dispositivo (RFC 8628), destinada a dispositivos sem navegador ou teclado.[9] As orientações de segurança posteriores da RFC 9700 desaconselham modos de operação menos seguros. O site da comunidade OAuth classifica as concessões implícita e por senha como legadas, e o OAuth 2.1 omite ambas.[6][9][10]

## PKCE no OAuth 2.0 e melhores práticas atuais de segurança (RFC 9700)

Os clientes públicos do OAuth 2.0 que usam a concessão por código de autorização são vulneráveis a ataques de interceptação do código de autorização. Para tratar dessa vulnerabilidade, em setembro de 2015 a IETF publicou a chave de prova para troca de código (Proof Key for Code Exchange, PKCE, pronunciado "pixy") na RFC 7636 (de N. Sakimura, J. Bradley e N. Agarwal).[3] Nesse ataque, em um dispositivo do usuário final, como um smartphone, um aplicativo malicioso registra o mesmo esquema de URI personalizado de um aplicativo nativo legítimo que usa OAuth 2.0, intercepta o código de autorização devolvido pelo mecanismo de redirecionamento entre aplicativos do sistema operacional e troca o código por um token de acesso.[3]

O PKCE mitiga a interceptação ao exigir que o cliente gere um `code_verifier` único e criptograficamente aleatório para cada requisição de autorização e envie ao endpoint de autorização um valor transformado, chamado `code_challenge`.[3] Ao enviar o código de autorização ao endpoint de token, o cliente inclui o `code_verifier` original, para que o servidor de autorização possa verificar o vínculo antes de emitir os tokens.[3] A RFC 7636 define dois valores iniciais para `code_challenge_method`: `plain`, que mitiga o risco quando apenas as respostas de autorização podem ser observadas, e `S256`, que também mitiga cenários em que um atacante consegue ler as requisições de autorização, por exemplo, por meio de registros HTTP vazados do sistema operacional.[3]

Em janeiro de 2025, a IETF publicou as melhores práticas atuais de segurança do OAuth 2.0 na RFC 9700 (BCP 240, de T. Lodderstedt, J. Bradley, A. Labunets e D. Fett), atualizando as RFCs 6749, 6750 e 6819.[6] A RFC 9700 trata de fragilidades de implementações em uso, implantações com requisitos elevados de segurança (incluindo serviços bancários abertos, saúde digital, governo eletrônico e assinaturas eletrônicas), relações dinâmicas entre cliente e servidor e mudanças nos navegadores que afetam o tratamento de fragmentos de URL durante redirecionamentos.[6] Entre seus requisitos centrais estão as seguintes medidas.[6]

- Correspondência exata de caracteres ao comparar as URIs de redirecionamento do cliente com as URIs registradas previamente, exceto pelos números de porta nas URIs de redirecionamento para localhost de aplicativos nativos
- Proibição de expor redirecionadores abertos nos clientes e nos servidores de autorização
- Proteção obrigatória contra falsificação de requisições entre sites (Cross-Site Request Forgery, CSRF) por meio de PKCE (quando o suporte do servidor de autorização for confirmado), do parâmetro `nonce` do OpenID Connect ou de tokens CSRF de uso único em `state` vinculados ao agente de usuário
- Defesas obrigatórias contra ataques de confusão entre servidores (mix-up) quando o cliente interage com mais de um servidor de autorização, por meio do parâmetro `iss` (RFC 9207), de uma declaração `iss` em um token de identidade ou em uma resposta JARM, ou de URIs de redirecionamento distintas
- PKCE obrigatório para clientes públicos na concessão por código de autorização, PKCE recomendado para clientes confidenciais e uso condicional de `nonce` por clientes confidenciais do OpenID Connect
- Descontinuação de modos de operação menos seguros ou inseguros, com orientações sobre tokens de acesso vinculados ao remetente, tokens de acesso restritos ao público destinatário e proteção de tokens de atualização

Outras especificações do Grupo de Trabalho OAuth da IETF atendem a requisitos de segurança mais elevados e de ciclo de vida dos tokens. Entre elas estão as requisições de autorização enviadas diretamente ao servidor (Pushed Authorization Requests, PAR, RFC 9126), a demonstração de prova de posse (Demonstration of Proof of Possession, DPoP, RFC 9449), o TLS mútuo (RFC 8705), o perfil JWT para tokens de acesso (RFC 9068), a introspecção de tokens (RFC 7662), a revogação de tokens (RFC 7009), a troca de tokens (RFC 8693), as requisições de autorização detalhadas (Rich Authorization Requests, RAR, RFC 9396), o desafio de autenticação reforçada (Step-up Authentication Challenge, RFC 9470) e a segurança de fluxos entre dispositivos (RFC 10027).[9]

## Especificações de metadados e descoberta no OAuth 2.0

O OAuth 2.0 pressupunha originalmente relações estáticas, nas quais os clientes já conheciam as URLs dos servidores no momento da implantação. Especificações posteriores da IETF acrescentaram a descoberta de metadados JSON em [URIs conhecidas (well-known URIs)](https://mimirwiki.com/pt/wiki/well-known-uri) para ambientes dinâmicos.[5][6][7]

A especificação de metadados do servidor de autorização OAuth 2.0, publicada na trilha de padronização como RFC 8414 em junho de 2018 (de M. Jones, N. Sakimura e J. Bradley), generaliza o OpenID Connect Discovery 1.0 em um formato compatível para implantações mais amplas do OAuth 2.0.[5] Os clientes recuperam um documento JSON de um endereço `.well-known` (conforme a RFC 5785) derivado da URL `issuer` do servidor de autorização. Essa URL usa o esquema `https`, não contém componentes de consulta ou fragmento e também ajuda a prevenir ataques de confusão entre servidores.[5] Os metadados podem ser fornecidos como JSON autodeclarado via HTTPS ou como declarações assinadas em um JSON Web Token (JWT).[5] Entre os parâmetros de metadados registrados estão `issuer`, `authorization_endpoint`, `token_endpoint`, `jwks_uri`, `registration_endpoint` (RFC 7591), `scopes_supported`, `response_types_supported`, `response_modes_supported` (com `query` e `fragment` como padrões e `form_post` também definido) e `grant_types_supported`.[5]

A especificação de metadados de recursos protegidos do OAuth 2.0, publicada na trilha de padronização como RFC 9728 em abril de 2025 (de M.B. Jones, P. Hunt e A. Parecki), define um formato paralelo de metadados JSON que permite a clientes e servidores de autorização descobrir como interagir com um recurso protegido por OAuth 2.0.[7] Cada recurso protegido publica seus metadados em um endereço `.well-known` (conforme a RFC 8615), derivado de forma determinística de seu identificador de recurso `https`. Os metadados podem ser autodeclarados ou fornecidos como declarações assinadas em um JWT.[7] Entre os parâmetros registrados estão `resource` (obrigatório), `authorization_servers` (uma lista de identificadores de emissores conforme a RFC 8414), `jwks_uri`, `scopes_supported` e `bearer_methods_supported` (`header`, `body` e `query`).[7] A RFC 9728 também define como os recursos protegidos usam o cabeçalho HTTP `WWW-Authenticate` para informar dinamicamente aos clientes a URL dos metadados do recurso protegido.[7]

Para a integração automatizada de clientes, a RFC 7591 especifica o protocolo de registro dinâmico de clientes do OAuth 2.0, e a RFC 7592 define um mecanismo experimental para gerenciar esse registro.[5][9] Em 23 de novembro de 2026, o Grupo de Trabalho OAuth também desenvolvia a especificação de documentos de metadados de identificadores de clientes (Client ID Metadata Documents, `draft-ietf-oauth-client-id-metadata-document-00`), ao lado de outros rascunhos do grupo, como Cross-App Access (XAA).[9][12]

## Consolidação do OAuth 2.1 e situação do rascunho na IETF

O OAuth 2.1 é uma especificação em desenvolvimento pelo Grupo de Trabalho OAuth da IETF. Seu objetivo é reunir o OAuth 2.0 (RFC 6749), o uso de tokens ao portador (RFC 6750) e especificações posteriores em um único documento.[8][10] A especificação incorpora mudanças da RFC 7636 (PKCE), da RFC 8252 (OAuth 2.0 para aplicativos nativos), da RFC 10017 (OAuth para aplicativos executados no navegador) e da RFC 9700 (melhores práticas atuais de segurança do OAuth 2.0).[6][10]

Em 23 de novembro de 2026, o `draft-ietf-oauth-v2-1-17` (de Dick Hardt, Aaron Parecki como editor e Torsten Lodderstedt, em substituição ao `draft-parecki-oauth-v2-1`) era um Internet-Draft ativo, destinado à trilha de padronização. Se aprovado, tornaria obsoletas as RFCs 6749 e 6750.[8] O IETF Datatracker registra 30 de outubro de 2026 como a data da última atualização da revisão 17 (com data de 31 de outubro de 2026 no rascunho) e 4 de maio de 2027 como a data de expiração. O Grupo de Trabalho OAuth estabeleceu dezembro de 2026 como meta para enviar o rascunho ao IESG.[8] A IETF classifica um Internet-Draft como trabalho em andamento, e o documento ainda não havia sido publicado como RFC definitiva.[8] Os arquivos-fonte e o sistema de acompanhamento de questões do rascunho são mantidos em `github.com/oauth-wg/oauth-v2-1`.[8]

A documentação da comunidade OAuth para o OAuth 2.1 identifica sete diferenças principais em relação ao OAuth 2.0, refletidas na estrutura do `draft-ietf-oauth-v2-1-17` em 23 de novembro de 2026.[8][10]

| Área | Regra no OAuth 2.1 (draft-ietf-oauth-v2-1-17) |
| --- | --- |
| PKCE | Obrigatório para todos os clientes OAuth que usam o fluxo de código de autorização |
| URIs de redirecionamento | Devem ser comparadas por correspondência exata de caracteres |
| Concessão implícita | Omitida (`response_type=token` removido) |
| Concessão por credenciais de senha do proprietário do recurso | Omitida |
| Tokens ao portador em componentes de consulta de URIs | Omitidos. As requisições a recursos usam o campo de cabeçalho `Authorization` ou um parâmetro no corpo codificado como formulário |
| Tokens de atualização de clientes públicos | Devem ser vinculados ao remetente ou passar por rotação |
| Definições dos tipos de cliente | A distinção entre clientes públicos e confidenciais passa a depender apenas de o cliente ter ou não credenciais |

Além de abordar os tokens ao portador, o `draft-ietf-oauth-v2-1-17` inclui uma seção dedicada aos tokens de acesso vinculados ao remetente e limita os tipos de concessão centrais a código de autorização, credenciais do cliente, token de atualização e concessões de extensão.[8]

## OAuth na autorização do OpenID Connect e do Model Context Protocol

O OAuth 2.0 é a camada de autorização que serve de base a protocolos como OpenID Connect (OpenID Foundation), UMA 2.0 (Kantara) e IndieAuth (W3C), bem como à autorização de transporte no [Model Context Protocol](https://mimirwiki.com/pt/wiki/model-context-protocol) (MCP).[9][11][12]

O OpenID Connect é um protocolo interoperável de autenticação baseado nas RFCs 6749 e 6750. Ele permite que aplicativos verifiquem a identidade do usuário final com base na autenticação realizada por um servidor de autorização, chamado provedor OpenID (OpenID Provider, OP) ou provedor de identidade (Identity Provider, IDP), e recuperem declarações sobre o perfil do usuário em um endpoint `UserInfo` no estilo REST.[11] Os aplicativos que delegam a autenticação do usuário a um OP são chamados de partes confiantes (Relying Parties, RPs).[11] Em um fluxo OpenID Connect, a RP envia uma requisição de autenticação ao OP, que autentica o usuário final, obtém a autorização e responde com um token de identidade. Esse token contém, no mínimo, uma declaração `sub` (sujeito) e metadados de autenticação e, em geral, vem acompanhado de um token de acesso.[11] O OpenID Connect usa HTTPS/TLS para criptografar o transporte e estruturas JSON Web Token (JWT) quando são necessárias assinaturas em clientes web, móveis e JavaScript. Também oferece recursos opcionais como criptografia de dados de identidade, descoberta de provedores e encerramento de sessão.[11] A OpenID Foundation contrasta essa arquitetura baseada em JSON e REST com protocolos de identidade baseados em XML, como OpenID 2.0 e SAML.[11]

A especificação do Model Context Protocol (versão 2026-07-28) define autorização opcional na camada de transporte para mecanismos baseados em HTTP. Implementações que usam transporte STDIO obtêm as credenciais do ambiente.[12] Na autorização MCP, um servidor MCP protegido atua como servidor de recursos OAuth 2.1, um cliente MCP atua como cliente OAuth 2.1 e faz requisições em nome do proprietário do recurso, e um servidor de autorização interage com o usuário e emite tokens de acesso.[12] A versão 2026-07-28 especifica um subconjunto dos padrões OAuth e OpenID Connect em 23 de novembro de 2026.[12]

- Fluxo principal e tokens: rascunho do OAuth 2.1 da IETF (`draft-ietf-oauth-v2-1-13`) e uso de tokens ao portador (RFC 6750)
- Descoberta de recursos protegidos: metadados de recursos protegidos do OAuth 2.0 (RFC 9728) obrigatórios em servidores e clientes MCP. Os servidores MCP retornam respostas HTTP 401 com o cabeçalho `WWW-Authenticate: Bearer`, que inclui `resource_metadata` (por exemplo, `/.well-known/oauth-protected-resource`) e, opcionalmente, `scope` para orientar a autorização com privilégios mínimos e a ampliação da autorização quando necessário
- Descoberta do servidor de autorização: os servidores de autorização devem fornecer metadados de servidor de autorização OAuth 2.0 (RFC 8414) ou OpenID Connect Discovery 1.0, e os clientes MCP devem oferecer suporte a ambos
- Vinculação ao recurso e ao emissor: uso obrigatório de indicadores de recursos para OAuth 2.0 (RFC 8707), com um parâmetro `resource` que contém a URI canônica do servidor MCP nas requisições de autorização e de token. Antes de enviar um código de autorização a um endpoint de token, é necessário validar o parâmetro `iss` da RFC 9207 comparando-o com o emissor registrado
- Registro de clientes: documentos de metadados de identificadores de clientes OAuth (`draft-ietf-oauth-client-id-metadata-document-00`), registro prévio ou registro dinâmico de clientes (RFC 7591 e OpenID Connect Dynamic Client Registration 1.0). O uso da RFC 7591 é desaconselhado no MCP e mantido para fins de retrocompatibilidade

## Perguntas frequentes

### O que é OAuth?

OAuth é uma estrutura de autorização da IETF para serviços HTTP que permite a um aplicativo de terceiros obter acesso limitado a recursos protegidos com um token emitido por um servidor de autorização, sem receber as credenciais do proprietário do recurso. O OAuth 2.0 foi publicado na trilha de padronização da IETF pelas RFCs 6749 e 6750 em outubro de 2012. [1][2]

### Quais são os quatro papéis no OAuth 2.0?

A RFC 6749 define quatro papéis: o proprietário do recurso (entidade capaz de conceder acesso a um recurso protegido, chamada de usuário final quando é uma pessoa), o servidor de recursos (que hospeda os recursos protegidos), o cliente (aplicativo que faz requisições autorizadas a recursos protegidos) e o servidor de autorização (que autentica o proprietário do recurso e emite tokens de acesso). [1]

### O que é PKCE e por que ele é usado no OAuth 2.0?

A chave de prova para troca de código (Proof Key for Code Exchange, PKCE), especificada na RFC 7636 em setembro de 2015, mitiga ataques de interceptação e injeção de códigos de autorização na concessão por código de autorização. Para isso, vincula a requisição de autorização à requisição de token por meio de um verificador de código aleatório, gerado dinamicamente, e de um desafio derivado desse verificador. A RFC 9700 exige PKCE para clientes públicos e recomenda seu uso para clientes confidenciais. [3][6]

### O que mudou com a RFC 9700, que estabelece as melhores práticas atuais de segurança do OAuth 2.0?

Publicada em janeiro de 2025 como BCP 240, a RFC 9700 atualiza as RFCs 6749, 6750 e 6819. Ela exige correspondência exata de caracteres para URIs de redirecionamento, exceto quanto aos números de porta em URIs de redirecionamento para localhost de aplicativos nativos. Também proíbe redirecionadores abertos, exige proteção contra CSRF e defesas contra ataques de confusão entre servidores, como o parâmetro `iss` da RFC 9207, torna o PKCE obrigatório para clientes públicos e desaconselha modos de operação menos seguros. [6]

### O OAuth 2.1 já é um padrão definitivo?

Em 23 de novembro de 2026, o OAuth 2.1 era um Internet-Draft ativo do Grupo de Trabalho OAuth da IETF (draft-ietf-oauth-v2-1-17, atualizado em 30 de outubro de 2026, com expiração em 4 de maio de 2027). O grupo tinha como meta enviá-lo ao IESG em dezembro de 2026. O rascunho consolida o OAuth 2.0 e RFCs posteriores, omite as concessões implícita e por credenciais de senha do proprietário do recurso e os tokens ao portador em componentes de consulta de URIs, e exige PKCE para todos os clientes que usam o fluxo de código de autorização. [8][10]

### Como o OpenID Connect e o Model Context Protocol usam OAuth?

O OpenID Connect é um protocolo de autenticação baseado no OAuth 2.0 (RFCs 6749 e 6750), no qual um provedor OpenID retorna um token de identidade e um endpoint `UserInfo` fornece declarações sobre o perfil do usuário. A versão 2026-07-28 da especificação do Model Context Protocol usa o OAuth 2.1 e as RFCs 6750, 8414, 9728, 8707 e 9207 para autorização opcional no transporte HTTP, tratando um servidor MCP protegido como servidor de recursos OAuth 2.1. [11][12]

## Frases citáveis

- O OAuth 1.0 foi estabilizado em outubro de 2007, recebeu a revisão A em junho de 2009 e foi publicado como RFC informativa 5849 em abril de 2010. [4]
- A RFC 6749, publicada na trilha de padronização da IETF em outubro de 2012, define a estrutura de autorização OAuth 2.0 e torna obsoleta a RFC 5849. [1]
- A RFC 6750 define o uso de tokens ao portador via HTTP para acessar recursos protegidos por OAuth 2.0 e exige o protocolo de segurança da camada de transporte (Transport Layer Security, TLS). [2]
- A RFC 7636, publicada em setembro de 2015, especifica a chave de prova para troca de código (Proof Key for Code Exchange, PKCE) para mitigar ataques de interceptação do código de autorização contra clientes públicos OAuth 2.0. [3]
- As RFCs 8414 (junho de 2018) e 9728 (abril de 2025) definem documentos de metadados JSON disponibilizados em URIs .well-known para servidores de autorização e recursos protegidos do OAuth 2.0. [5][7]
- A RFC 9700 (BCP 240), publicada em janeiro de 2025, atualiza as RFCs 6749, 6750 e 6819 com as melhores práticas atuais de segurança do OAuth 2.0. [6]
- Em 23 de novembro de 2026, o OAuth 2.1 era um Internet-Draft ativo da IETF (draft-ietf-oauth-v2-1-17, atualizado em 30 de outubro de 2026) que, se aprovado, tornaria obsoletas as RFCs 6749 e 6750. [8]
- A versão 2026-07-28 da especificação do Model Context Protocol exige que servidores MCP protegidos que usam autorização HTTP implementem a RFC 9728 e que os clientes MCP enviem o parâmetro `resource` da RFC 8707. [12]

## Linha do tempo

- 2007-10: Desenvolvedores web estabilizam o protocolo OAuth 1.0. [4]
- 2009-06: A revisão A do OAuth Core 1.0 é publicada em oauth.net/core/1.0a. [4]
- 2010-04: A IETF publica a RFC 5849, sobre o protocolo OAuth 1.0, como RFC informativa. [4]
- 2012-10: A IETF publica a RFC 6749, sobre a estrutura de autorização OAuth 2.0, e a RFC 6750, sobre o uso de tokens ao portador, na trilha de padronização, tornando obsoleta a RFC 5849. [1][2]
- 2015-09: A IETF publica a RFC 7636, que especifica a chave de prova para troca de código (Proof Key for Code Exchange, PKCE) para clientes públicos OAuth. [3]
- 2018-06: A IETF publica a RFC 8414, que define os metadados do servidor de autorização OAuth 2.0. [5]
- 2025-01: A IETF publica a RFC 9700 (BCP 240), que estabelece as melhores práticas atuais de segurança do OAuth 2.0 e atualiza as RFCs 6749, 6750 e 6819. [6]
- 2025-04: A IETF publica a RFC 9728, que define os metadados de recursos protegidos do OAuth 2.0. [7]
- 2026-07-28: A versão 2026-07-28 da especificação do Model Context Protocol especifica o uso do OAuth 2.1 e das RFCs 9728, 8414, 8707 e 9207 para autorização em transportes baseados em HTTP. [12]
- 2026-10-30: O IETF Datatracker registra a revisão 17 do Internet-Draft do OAuth 2.1 (draft-ietf-oauth-v2-1-17), com data de expiração em 4 de maio de 2027 e meta do grupo de trabalho de enviá-lo ao IESG em dezembro de 2026. [8]

## Fontes

1. RFC 6749: The OAuth 2.0 Authorization Framework. Internet Engineering Task Force (IETF). publicado 2012-10. https://www.rfc-editor.org/rfc/rfc6749.txt (verificado 2026-11-23; tier 1: government or public registry)
2. RFC 6750: The OAuth 2.0 Authorization Framework: Bearer Token Usage. Internet Engineering Task Force (IETF). publicado 2012-10. https://www.rfc-editor.org/rfc/rfc6750.txt (verificado 2026-11-23; tier 1: government or public registry)
3. RFC 7636: Proof Key for Code Exchange by OAuth Public Clients. Internet Engineering Task Force (IETF). publicado 2015-09. https://www.rfc-editor.org/rfc/rfc7636.txt (verificado 2026-11-23; tier 1: government or public registry)
4. RFC 5849: The OAuth 1.0 Protocol. Internet Engineering Task Force (IETF). publicado 2010-04. https://www.rfc-editor.org/rfc/rfc5849.txt (verificado 2026-11-23; tier 1: government or public registry)
5. RFC 8414: OAuth 2.0 Authorization Server Metadata. Internet Engineering Task Force (IETF). publicado 2018-06. https://www.rfc-editor.org/rfc/rfc8414.txt (verificado 2026-11-23; tier 1: government or public registry)
6. RFC 9700: Best Current Practice for OAuth 2.0 Security. Internet Engineering Task Force (IETF). publicado 2025-01. https://www.rfc-editor.org/rfc/rfc9700.txt (verificado 2026-11-23; tier 1: government or public registry)
7. RFC 9728: OAuth 2.0 Protected Resource Metadata. Internet Engineering Task Force (IETF). publicado 2025-04. https://www.rfc-editor.org/rfc/rfc9728.txt (verificado 2026-11-23; tier 1: government or public registry)
8. draft-ietf-oauth-v2-1-17 - The OAuth 2.1 Authorization Framework. Internet Engineering Task Force (IETF). publicado 2026-10-30. https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/ (verificado 2026-11-23; tier 1: government or public registry)
9. OAuth 2.0 - OAuth. OAuth Community Site. https://oauth.net/2/ (verificado 2026-11-23; tier 3: official site)
10. OAuth 2.1. OAuth Community Site. https://oauth.net/2.1/ (verificado 2026-11-23; tier 3: official site)
11. How OpenID Connect Works - OpenID Foundation. OpenID Foundation. publicado 2023-02-14. https://openid.net/developers/how-connect-works/ (verificado 2026-11-23; tier 3: official site)
12. Authorization - Model Context Protocol. Model Context Protocol project. publicado 2026-07-28. https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "OAuth." Versão aa1b4f89, 2026-11-23. https://mimirwiki.com/pt/wiki/oauth
