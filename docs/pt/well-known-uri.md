---
title: "URIs Well-Known"
subtitle: "Padrão da IETF que reserva o prefixo de caminho /.well-known/ para metadados em toda a origem e descoberta de serviços"
canonical_url: https://mimirwiki.com/pt/wiki/well-known-uri
language: pt
page_class: anchor
revision_sha256: 5367be4ff9bfc0e7c499a88d008dc96cf7a37ba6c1be557befceb16ab3615e0b
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/pt/wiki/well-known-uri.md
  txt: https://mimirwiki.com/pt/wiki/well-known-uri.txt
  json: https://mimirwiki.com/pt/wiki/well-known-uri.json
  jsonld: https://mimirwiki.com/pt/wiki/well-known-uri.jsonld
translations:
  en: https://mimirwiki.com/wiki/well-known-uri
  ko: https://mimirwiki.com/ko/wiki/well-known-uri
  ja: https://mimirwiki.com/ja/wiki/well-known-uri
  zh: https://mimirwiki.com/zh/wiki/well-known-uri
  es: https://mimirwiki.com/es/wiki/well-known-uri
  de: https://mimirwiki.com/de/wiki/well-known-uri
  fr: https://mimirwiki.com/fr/wiki/well-known-uri
  ru: https://mimirwiki.com/ru/wiki/well-known-uri
  it: https://mimirwiki.com/it/wiki/well-known-uri
  hi: https://mimirwiki.com/hi/wiki/well-known-uri
  ar: https://mimirwiki.com/ar/wiki/well-known-uri
---

# URIs Well-Known

> URIs Well-Known são Identificadores Uniformes de Recursos cujo caminho começa com /.well-known/ para metadados em toda a origem e descoberta de serviços. Especificados na RFC 8615 da IETF (maio de 2019), que torna obsoleta a RFC 5785, aplicam-se a HTTP, HTTPS, WS e WSS. A IANA mantém o registro sob a política de Especificação Necessária para sufixos como security.txt, acme-challenge e openid-configuration.

URIs Well-Known são Identificadores Uniformes de Recursos (URI) cujo componente de caminho começa com o prefixo reservado /.well-known/ em esquemas de URI explicitamente definidos para suportá-los, incluindo HTTP, HTTPS, WS e WSS. Publicada pela Força-Tarefa de Engenharia da Internet (IETF) em maio de 2019 como RFC 8615, a especificação torna obsoleta a RFC 5785 (abril de 2010) e padroniza um local previsível para metadados em toda a origem e descoberta de protocolos, evitando colisões de caminhos. A Autoridade para Atribuição de Números da Internet (IANA) mantém o registro de URIs Well-Known sob a política de Especificação Necessária (Specification Required), com revisão por Especialista Designado (Designated Expert), listando sufixos permanentes e provisórios como security.txt, acme-challenge, oauth-authorization-server, oauth-protected-resource e openid-configuration. URIs well-known se aplicam apenas ao topo da hierarquia de caminhos de uma origem, e cada aplicação define seu próprio formato de metadados, tipos de mídia e escopo.

**Também conhecido como:** /.well-known/, Identificadores Uniformes de Recursos Well-Known, RFC 8615, RFC 5785, .well-known

## Fatos principais

- **Especificação atual:** RFC 8615 (maio de 2019, Trilha de Padrões) (em 2026-11-23) [1]
- **Prefixo de caminho reservado:** /.well-known/ na raiz da origem [1]
- **Especificação anterior:** RFC 5785 (abril de 2010, tornada obsoleta pela RFC 8615) [2]
- **Registro:** URIs Well-Known da IANA (criado em 2010-01-20, atualizado em 2026-10-26) (em 2026-11-23) [3]
- **Política de registro:** Especificação Necessária com revisão por Especialista Designado (RFC 8126) [1]

## Dados básicos

- **Tipo:** Padrão de internet para um prefixo de caminho de URI reservado [1]
- **Prefixo de caminho:** /.well-known/ [1]
- **Especificação atual:** RFC 8615 (maio de 2019, Trilha de Padrões) (em 2026-11-23) [1]
- **Autor (RFC 8615):** Mark Nottingham [1]
- **Torna obsoleta:** RFC 5785 (abril de 2010, Mark Nottingham e E. Hammer-Lahav) [2]
- **Atualiza:** RFC 7230 e RFC 7595 [1]
- **Esquemas de URI suportados:** http, https, ws, wss e outros esquemas explicitamente definidos para suportá-los [1]
- **Registro:** URIs Well-Known da IANA (iana.org/assignments/well-known-uris) [3]
- **Status do registro:** Criado em 2010-01-20; última atualização em 2026-10-26 (em 2026-11-23) [3]
- **Política de registro:** Especificação Necessária [3]
- **Especialista Designado:** Mark Nottingham (em 2026-11-23) [3]
- **Sintaxe do sufixo:** Produção segment-nz da RFC 3986 (sem o caractere /) [1]

## O que são URIs Well-Known

URIs Well-Known são Identificadores Uniformes de Recursos cujo componente de caminho começa com `/.well-known/` em esquemas de URI explicitamente definidos para oferecer locais well-known.[1] A Força-Tarefa de Engenharia da Internet (IETF) publicou a especificação atual, a RFC 8615, em Trilha de Padrões (Standards Track) em maio de 2019, de autoria de Mark Nottingham.[1] A RFC 8615 torna obsoleta a RFC 5785, publicada por Mark Nottingham e E. Hammer-Lahav em abril de 2010 para estabelecer o prefixo de caminho `/.well-known/` e o registro da Autoridade para Atribuição de Números da Internet (IANA).[1][2] A RFC 8615 também atualiza a RFC 7230 para reservar o prefixo em URIs `http` e `https`, e atualiza a RFC 7595 para que o registro de Esquemas de URI da IANA indique quais esquemas suportam URIs well-known.[1]

Aplicações web frequentemente precisam descobrir metadados de todo o site em uma origem antes de fazer uma requisição, como se observa no [Protocolo de Exclusão de Robôs](https://mimirwiki.com/pt/wiki/robots-txt) e na Platform for Privacy Preferences (P3P).[1][2] Mecanismos de metadados por recurso, como campos de cabeçalho HTTP ou WebDAV PROPFIND, podem introduzir latência percebida pelo cliente ou dificuldades de implantação nesses cenários.[1][2] HTTP também é usado como base para protocolos não Web que precisam localizar recursos em um host.[1] Designar caminhos fixos arbitrários na raiz do site arrisca colisões com outras localizações de protocolos e com recursos criados pela origem, além de invadir o controle que a origem tem sobre seu próprio espaço de URIs.[1]

Reservar o prefixo único `/.well-known/` isola localizações de descoberta definidas por protocolos e exige que as especificações registrem sufixos na IANA para evitar conflitos de nomes.[1][2] Além de `http` e `https`, a RFC 8615 reserva `/.well-known/` para URIs WebSocket (`ws`) e WebSocket seguro (`wss`), atualizados pela RFC 8307, e permite que outros esquemas de URI adotem URIs well-known quando suas definições de esquema explicitamente o permitirem.[1] A RFC 5785 observou que URIs well-known foram criados para expor informações de política e metadados de todo o site, diretamente ou por links para outros URIs, quando múltiplas trocas de mensagens ou verificações por recurso são impraticáveis, deixando a recuperação geral de informações e grandes espaços de nomes de URI fora de seu escopo pretendido.[2]

## Sintaxe e regras de escopo dos URIs Well-Known

URIs Well-Known seguem regras estritas de sintaxe e estrutura definidas na RFC 8615.[1] Para uma aplicação que registre o sufixo `example` em `http://www.example.com/`, o URI well-known correspondente é `http://www.example.com/.well-known/example`.[1] Todo sufixo registrado deve estar em conformidade com a produção `segment-nz` da RFC 3986, que proíbe o caractere `/` dentro do próprio nome registrado.[1] A RFC 8615 recomenda que as aplicações escolham nomes precisos e desencoraja o registro de termos genéricos, dando `example-metadata` ou `example.com-metadata` como exemplos preferidos em vez de `metadata`.[1]

Um registro deve referenciar uma especificação que defina o formato, os tipos de mídia associados e os esquemas de URI aplicáveis ao recurso obtido ao desreferenciar o URI.[1] Quando um registro omite esquemas de URI explícitos, assume-se `http` e `https`.[1] As aplicações usam a porta padrão do esquema, a menos que a especificação designe explicitamente outra porta.[1] Os registros também podem definir sintaxe para componentes de caminho adicionais, strings de consulta, identificadores de fragmento ou comportamentos específicos de protocolo, como o tratamento de métodos HTTP.[1]

A RFC 8615 deixa indefinidos o formato e o tipo de mídia do caminho base `/.well-known/`, e os clientes não devem esperar que exista um recurso nesse local.[1] URIs well-known são estritamente ancorados no topo da hierarquia de caminhos de um URI. Por exemplo, um caminho que começa na raiz, como `/.well-known/example`, qualifica-se como URI well-known, enquanto um caminho aninhado como `/foo/.well-known/example` não se qualifica.[1] A RFC 8615 deixa tanto a determinação do nome de host quanto o escopo dos metadados recuperados de um URI well-known para a especificação de cada aplicação.[1]

## Registro de URIs Well-Known da IANA e política de registro

URIs well-known devem ser registrados no registro de URIs Well-Known da IANA antes que as aplicações criem novos sufixos em `/.well-known/`.[1] Estabelecido pela RFC 5785 e criado em 2010-01-20, o registro é mantido pela IANA, que coordena os espaços de nomes de parâmetros de protocolo da IETF sob contrato com a ICANN para evitar atribuições conflitantes e apoiar a interoperabilidade.[2][3][8] Em 2026-11-23, a página do registro indica sua última atualização em 2026-10-26, lista Mark Nottingham como Especialista Designado e oferece downloads nos formatos XML, HTML, TXT e CSV.[3]

Pela RFC 8615, os registros seguem a política de Especificação Necessária definida na RFC 8126 (BCP 26, junho de 2017, que tornou obsoleta a RFC 5226) e exigem aprovação com base na orientação de um ou mais Especialistas Designados.[1][3][8] Os pedidos são enviados pela interface de registro da IANA ou por e-mail para a lista `wellknown-uri-review@ietf.org`.[1][3] Quando a RFC 5785 estabeleceu originalmente o fluxo de revisão, definiu uma meta de revisão de 14 dias para os Especialistas Designados e permitiu que pedidos não resolvidos fossem encaminhados ao Conselho de Direção de Engenharia da Internet (IESG) pelo endereço `iesg@iesg.org` após 21 dias.[2]

A RFC 8615 exige que cada pedido de registro forneça quatro campos obrigatórios, além de informações relacionadas opcionais:[1]

- **Sufixo de URI**: o nome relativo a `/.well-known/`
- **Controlador de alterações**: `IETF` para RFCs em Trilha de Padrões, ou a parte responsável por outras especificações
- **Documento(s) de especificação**: uma referência, preferencialmente com um URI recuperável, à especificação que o define
- **Status**: `permanent` ou `provisional`
- **Informações relacionadas** (opcional): citações de documentos adicionais

A RFC 8615 acrescentou a distinção de status ao modelo de quatro campos originalmente definido na RFC 5785.[1][2] Valores definidos por RFCs em Trilha de Padrões e outros padrões abertos (conforme a Seção 7.1.1 da RFC 2026) recebem status `permanent`, e os especialistas também podem conceder status `permanent` a outros valores comprovadamente em uso, após consultar a comunidade responsável pelo esquema de URI (normalmente na lista de e-mails do grupo de trabalho relevante ou em `art@ietf.org`).[1] Outras entradas recebem status `provisional`, que os especialistas podem posteriormente promover a `permanent` com base na adoção, ou remover em consulta com a comunidade caso não sejam usadas.[1] Especialistas ou outros terceiros também podem registrar sufixos não registrados amplamente implantados, desde que exista uma especificação de referência.[1] Em 2026-10-26, a tabela do registro da IANA também marca entradas aposentadas como `deprecated` (como `privacy-sandbox-attestations.json`, `related-website-set.json` e `tpcd`) ou `obsoleted` (como `http-opportunistic` e `mud`).[3]

## Sufixos well-known registrados de destaque

URIs Well-Known oferecem suporte a divulgação de segurança, emissão automatizada de certificados, metadados de identidade e autorização, e descoberta de protocolos em órgãos de padronização como IETF, W3C, OpenID Foundation, OASIS e ETSI.[3] Cinco sufixos permanentes no registro da IANA cobrem divulgação de segurança, automação de certificados e descoberta de identidade ou autorização:[3]

| Sufixo de URI | Especificação definidora | Status | Controlador de alterações | Data de registro |
| --- | --- | --- | --- | --- |
| `openid-configuration` | OpenID Connect Discovery 1.0 | permanent | OpenID Foundation Artifact Binding Working Group | 2013-08-27 |
| `acme-challenge` | RFC 8555, Seção 8.3 | permanent | IETF | 2016-08-18 |
| `oauth-authorization-server` | RFC 8414, Seção 3 | permanent | IESG | 2018-03-27 |
| `security.txt` | RFC 9116 | permanent | IETF | 2021-07-13 |
| `oauth-protected-resource` | RFC 9728, Seção 3 | permanent | IETF | 2024-10-22 |

`security.txt`, especificado na RFC 9116 (Informacional, abril de 2022) por E. Foudil e Y. Shafranovich, define um arquivo de texto simples legível por máquina no qual as organizações publicam práticas de divulgação de vulnerabilidades e canais de reporte para pesquisadores de segurança.[4] O formato usa campos de chave-valor por linha (incluindo `Contact`, `Expires`, `Encryption`, `Canonical`, `Policy`, `Acknowledgments`, `Preferred-Languages` e `Hiring`), aceita comentários com `#` e recomenda assinaturas em texto claro do OpenPGP (RFC 4880) combinadas com o campo `Canonical` para autenticar a localização do arquivo.[4]

`acme-challenge`, registrado sob a RFC 8555 (Trilha de Padrões, março de 2019), oferece suporte ao desafio HTTP definido pelo protocolo Automatic Certificate Management Environment (ACME).[3][5] O ACME automatiza a verificação de controle de domínio para certificados X.509 de Validação de Domínio (DV), bem como a emissão e a revogação de certificados entre autoridades certificadoras e solicitantes, substituindo etapas manuais e ad hoc de verificação.[5]

Três sufixos relacionados atendem à descoberta de [OAuth](https://mimirwiki.com/pt/wiki/oauth) 2.0 e OpenID Connect. `openid-configuration`, definido pelo OpenID Connect Discovery 1.0 (finalizado em fevereiro de 2014, com o conjunto de errata 2 publicado em 2023-12-15), expõe um documento JSON contendo a configuração de um OpenID Provider e as localizações dos endpoints OAuth 2.0, seguindo opcionalmente a descoberta de emissor via WebFinger (RFC 7033).[3][9] `oauth-authorization-server`, especificado na RFC 8414 (Trilha de Padrões, junho de 2018), generaliza esse formato de metadados JSON para servidores de autorização OAuth 2.0, anunciando campos como `issuer`, `authorization_endpoint`, `token_endpoint`, `jwks_uri`, `scopes_supported` e `response_types_supported`, seja por HTTPS, seja dentro de um JSON Web Token (JWT) assinado.[3][6] `oauth-protected-resource`, especificado na RFC 9728 (Trilha de Padrões, abril de 2025), fornece um documento de metadados JSON paralelo para recursos protegidos OAuth 2.0 (anunciando `resource`, `authorization_servers`, `jwks_uri`, `scopes_supported` e `bearer_methods_supported`), derivado de forma determinística de cada identificador de recurso, e permite que servidores de recursos anunciem URLs de metadados pelo cabeçalho `WWW-Authenticate`.[3][7]

Em 2026-10-26, o registro da IANA também inclui entradas permanentes como `webfinger` (RFC 7033), `caldav` e `carddav` (RFC 6764), `host-meta` e `host-meta.json` (RFC 6415), `assetlinks.json` (Google Inc.), `pki-validation` (CA/Browser Forum), `mta-sts.txt` (RFC 8461), `jmap` (RFC 8620), `sbom` (RFC 9472), `api-catalog` (RFC 9727), `agent-card.json` (Linux Foundation) e `webauthn` (W3C), juntamente com entradas provisórias como `gpc.json`, `change-password`, `did.json` e `tdmrep.json`.[3]

## Considerações de segurança dos URIs Well-Known

URIs Well-Known introduzem considerações de segurança tanto para projetistas de protocolos quanto para operadores de servidores, porque os recursos sob `/.well-known/` representam efetivamente uma origem inteira.[1] A RFC 8615 destaca ameaças gerais, incluindo exposição de dados sensíveis, ataques de negação de serviço, falhas de autenticação de servidor e cliente, ataques de DNS rebinding e cenários em que acesso limitado ao servidor permite a um atacante alterar a forma como os URIs well-known são servidos.[1] Operadores de servidores devem restringir o acesso de escrita às localizações well-known tanto pela configuração do servidor quanto pelas permissões do sistema de arquivos local, especialmente em origens compartilhadas onde várias entidades estão hospedadas juntas.[1] A RFC 8615 também observa que sistemas operacionais que ocultam diretórios com prefixo de ponto podem esconder dos administradores modificações não autorizadas dentro de um diretório `.well-known`.[1]

Para URIs `http` e `https`, os recursos well-known são acessíveis a navegadores e compartilham a fronteira de segurança da origem com cookies (RFC 6265), Web Storage e scripts carregados de outros caminhos da mesma origem.[1] Um atacante que explore uma vulnerabilidade de Cross-Site Scripting (XSS) em outro ponto da origem pode emitir requisições arbitrárias a recursos well-known.[1] A RFC 8615 lista mitigações e práticas para endpoints well-known acessíveis pelo navegador:[1]

- Criptografar informações sensíveis e evitar compressão de valores sensíveis, como tokens de autenticação ou senhas, para impedir sondagens de compressão no navegador
- Usar identificadores flexíveis, como nomes de cookies, para evitar colisões com outras aplicações na mesma origem, e definir os atributos de cookie `HttpOnly` e `Path`
- Enviar `X-Content-Type-Options: nosniff`, impor um tipo de mídia `Content-Type` específico da aplicação e aplicar os cabeçalhos `Content-Security-Policy` e `Referrer-Policy`

Especificações de aplicação devem definir explicitamente tanto as regras de descoberta quanto o escopo dos metadados, para evitar confusão de fronteiras entre origens.[1] A RFC 8615 alerta que aplicar metadados de `https://example.com/.well-known/example` a outro host ou porta, como `https://department.example.com`, `https://www.example.com` ou `https://www.example.com:8000`, pressupõe uma relação administrativa que pode não existir e pode conceder controle a um atacante.[1] Da mesma forma, usar um URI HTTPS well-known em um nome de host para inicializar um serviço separado, como e-mail, pode gerar grandes volumes de requisições HTTP indesejadas a servidores web que não implementam o URI, assemelhando-se a um ataque de negação de serviço.[1]

## Limitação de raiz de origem dos URIs Well-Known e llms.txt

URIs Well-Known são estritamente vinculados à raiz da hierarquia de caminhos de uma origem pela RFC 8615, o que significa que caminhos aninhados como `/foo/.well-known/example` não se qualificam como URIs well-known.[1] Essa restrição em nível de origem está alinhada a arquivos de descoberta de todo o site, como `/robots.txt` e `/sitemap.xml` (ver [Sitemaps](https://mimirwiki.com/pt/wiki/sitemaps)), mas cria limitações práticas para convenções que precisam de metadados por diretório ou de publicação em hosts compartilhados.[1][10]

A proposta [llms.txt](https://mimirwiki.com/pt/wiki/llms-txt), publicada por Jeremy Howard em 2024-09-03 e revisada como v2 em 2026-08-10, ilustra essa escolha arquitetural.[10] O llms.txt especifica que um arquivo de visão geral em Markdown chamado `llms.txt` seja colocado na raiz do site (`/llms.txt`) ou em qualquer subcaminho (como `/docs/llms.txt`), em que cada arquivo cobre as URLs de seu próprio diretório e os agentes aplicam o arquivo mais específico quando há vários arquivos.[10] Para descoberta programática, o llms.txt v2 recomenda relações de link padrão (`rel="alternate"` com `type="text/markdown"` para versões em Markdown das páginas e `rel="describedby"` para o arquivo `llms.txt` que as governa) entregues por elementos HTML `link` ou por cabeçalhos HTTP `Link`.[10]

Ao discutir padrões existentes, a especificação do llms.txt contrasta explicitamente seu modelo de subcaminhos com os URIs well-known da RFC 8615.[10] Como URIs well-known existem somente na raiz da origem, autores que controlam apenas um subdiretório em um host compartilhado (como um site de projeto no GitHub Pages) podem publicar arquivos em seu próprio diretório, mas não podem adicionar entradas ao espaço `/.well-known/` do host.[10] Ao funcionar como `index.html` em qualquer caminho, o `llms.txt` permite que qualquer publicador com acesso de escrita a um caminho descreva aquela seção específica de um site, um escopo por caminho que uma única localização na raiz da origem não consegue expressar.[10]

## Perguntas frequentes

### O que são URIs Well-Known?

URIs Well-Known são Identificadores Uniformes de Recursos cujo caminho começa com /.well-known/ em esquemas de URI explicitamente definidos para suportá-los, como HTTP, HTTPS, WS e WSS. Especificados na RFC 8615 da IETF, oferecem um local padronizado para metadados em toda a origem e descoberta de serviços, evitando colisões com o espaço de URIs da própria origem. [1]

### Em que a RFC 8615 difere da RFC 5785?

A RFC 8615 (maio de 2019) torna obsoleta a RFC 5785 (abril de 2010), atualiza a RFC 7230 para os esquemas http e https e atualiza a RFC 7595 para que o registro de Esquemas de URI da IANA acompanhe os esquemas que suportam URIs well-known. Ela também acrescenta os status de registro permanent e provisional, declara explicitamente a restrição de caminho na raiz da origem e amplia as orientações de segurança sobre interação com navegadores, escopo e diretórios ocultos. [1][2]

### Como novos sufixos de URI Well-Known são registrados?

As aplicações devem registrar novos sufixos no registro de URIs Well-Known da IANA sob a política de Especificação Necessária da RFC 8126, sujeita à revisão por Especialista Designado. Os pedidos são enviados pela interface de registro da IANA ou pela lista wellknown-uri-review@ietf.org e devem incluir o sufixo de URI, o controlador de alterações, o documento de especificação que o define e o status permanent ou provisional. [1][3][8]

### Quais são alguns sufixos well-known registrados de destaque?

Os sufixos permanentes no registro da IANA incluem security.txt (RFC 9116) para divulgação de vulnerabilidades, acme-challenge (RFC 8555) para validação automatizada de domínio na emissão de certificados, oauth-authorization-server (RFC 8414) e oauth-protected-resource (RFC 9728) para metadados OAuth 2.0, e openid-configuration para OpenID Connect Discovery 1.0. [3][4][5][6][7][9]

### Um URI Well-Known pode ser colocado em um subdiretório como /app/.well-known/?

Não. Pela RFC 8615, URIs well-known são ancorados estritamente no topo da hierarquia de caminhos, então /.well-known/example se qualifica como URI well-known, enquanto um caminho aninhado como /foo/.well-known/example não se qualifica. [1]

### Por que a proposta llms.txt coloca arquivos fora de /.well-known/?

A especificação do llms.txt observa que a RFC 8615 restringe os URIs well-known à raiz da origem, o que impede que autores que controlam apenas um subdiretório em um host compartilhado, como o GitHub Pages, publiquem sob /.well-known/. Colocar o llms.txt na raiz ou em qualquer subcaminho permite que cada arquivo descreva o próprio diretório, de forma semelhante ao index.html. [1][10]

## Frases citáveis

- A IETF publicou em maio de 2019 a RFC 8615, de autoria de Mark Nottingham, que define o prefixo de caminho /.well-known/ e torna obsoleta a RFC 5785. [1][2]
- A RFC 8615 reserva /.well-known/ em URIs HTTP, HTTPS, WS e WSS, e atualiza as RFCs 7230 e 7595. [1]
- URIs well-known são restritos ao topo da hierarquia de caminhos de uma origem, e os sufixos registrados devem estar em conformidade com a sintaxe segment-nz da RFC 3986, sem o caractere barra. [1]
- O registro de URIs Well-Known da IANA foi criado em 2010-01-20 e opera sob a política de Especificação Necessária da RFC 8126, com revisão por Especialista Designado. [1][3][8]
- Em 2026-11-23, o registro de URIs Well-Known da IANA indica 2026-10-26 como sua última atualização e nomeia Mark Nottingham como Especialista Designado. [3]
- O sufixo security.txt (RFC 9116) foi registrado como permanent em 2021-07-13, e o sufixo acme-challenge (RFC 8555, Seção 8.3) foi registrado como permanent em 2016-08-18. [3][4][5]
- O registro da IANA mantém sufixos permanentes para openid-configuration (2013-08-27), oauth-authorization-server (2018-03-27, RFC 8414) e oauth-protected-resource (2024-10-22, RFC 9728). [3][6][7][9]
- A proposta llms.txt omite o prefixo /.well-known/ porque URIs well-known existem apenas na raiz da origem e não podem ser publicados por autores que controlam apenas um subcaminho em um host compartilhado. [1][10]

## Linha do tempo

- 2010-01-20: A IANA cria o registro de URIs Well-Known. [3]
- 2010-04: A IETF publica a RFC 5785, de autoria de Mark Nottingham e E. Hammer-Lahav, que define o prefixo de caminho /.well-known/ e o procedimento de registro. [2]
- 2013-08-27: O sufixo openid-configuration é registrado como permanent no registro de URIs Well-Known da IANA. [3][9]
- 2016-08-18: O sufixo acme-challenge para validação de domínio HTTP do ACME é registrado como permanent no registro da IANA. [3][5]
- 2017-06: A IETF publica a RFC 8126 (BCP 26), atualizando o arcabouço de políticas de registro da IANA, incluindo a Especificação Necessária. [8]
- 2018-06: A IETF publica a RFC 8414 para Metadados do Servidor de Autorização OAuth 2.0, após o registro de oauth-authorization-server em 2018-03-27. [3][6]
- 2019-03: A IETF publica a RFC 8555, que especifica o protocolo Automatic Certificate Management Environment (ACME). [5]
- 2019-05: A IETF publica a RFC 8615, de Mark Nottingham, tornando obsoleta a RFC 5785 e atualizando as RFCs 7230 e 7595. [1]
- 2022-04: A IETF publica a RFC 9116, que define o formato de divulgação de vulnerabilidades security.txt, após o registro de security.txt em 2021-07-13. [3][4]
- 2025-04: A IETF publica a RFC 9728 para Metadados de Recurso Protegido OAuth 2.0, após o registro de oauth-protected-resource em 2024-10-22. [3][7]
- 2026-10-26: A IANA registra a última atualização do registro de URIs Well-Known até 2026-11-23. [3]

## Fontes

1. RFC 8615: Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). publicado 2019-05. https://www.rfc-editor.org/rfc/rfc8615.txt (verificado 2026-11-23; tier 1: government or public registry)
2. RFC 5785: Defining Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). publicado 2010-04. https://www.rfc-editor.org/rfc/rfc5785.txt (verificado 2026-11-23; tier 1: government or public registry)
3. Well-Known URIs. Internet Assigned Numbers Authority (IANA). publicado 2026-10-26. https://www.iana.org/assignments/well-known-uris (verificado 2026-11-23; tier 1: government or public registry)
4. RFC 9116: A File Format to Aid in Security Vulnerability Disclosure. Internet Engineering Task Force (IETF). publicado 2022-04. https://www.rfc-editor.org/rfc/rfc9116.txt (verificado 2026-11-23; tier 1: government or public registry)
5. RFC 8555: Automatic Certificate Management Environment (ACME). Internet Engineering Task Force (IETF). publicado 2019-03. https://www.rfc-editor.org/rfc/rfc8555.txt (verificado 2026-11-23; tier 1: government or public registry)
6. RFC 8414: OAuth 2.0 Authorization Server Metadata. Internet Engineering Task Force (IETF). publicado 2018-06. https://www.rfc-editor.org/rfc/rfc8414.txt (verificado 2026-11-23; tier 1: government or public registry)
7. RFC 9728: OAuth 2.0 Protected Resource Metadata. Internet Engineering Task Force (IETF). publicado 2025-04. https://www.rfc-editor.org/rfc/rfc9728.txt (verificado 2026-11-23; tier 1: government or public registry)
8. RFC 8126: Guidelines for Writing an IANA Considerations Section in RFCs. Internet Engineering Task Force (IETF). publicado 2017-06. https://www.rfc-editor.org/rfc/rfc8126.txt (verificado 2026-11-23; tier 1: government or public registry)
9. Final: OpenID Connect Discovery 1.0 incorporating errata set 2. OpenID Foundation. publicado 2023-12-15. https://openid.net/specs/openid-connect-discovery-1_0.html (verificado 2026-11-23; tier 3: official site)
10. The /llms.txt file, v2 – llms-txt. llmstxt.org. publicado 2024-09-03. https://llmstxt.org/ (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "URIs Well-Known." Versão 5367be4f, 2026-11-23. https://mimirwiki.com/pt/wiki/well-known-uri
