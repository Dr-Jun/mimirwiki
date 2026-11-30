---
title: "Web Bot Auth"
subtitle: "Protocolo de autenticação criptográfica para clientes HTTP automatizados e agentes de IA, baseado nas assinaturas de mensagens HTTP do RFC 9421"
canonical_url: https://mimirwiki.com/pt/wiki/web-bot-auth
language: pt
page_class: anchor
revision_sha256: 663e46473ff7e5403c333b8f0ed5c034b5922cfdb9b14c0e5a6713544b98035e
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/pt/wiki/web-bot-auth.md
  txt: https://mimirwiki.com/pt/wiki/web-bot-auth.txt
  json: https://mimirwiki.com/pt/wiki/web-bot-auth.json
  jsonld: https://mimirwiki.com/pt/wiki/web-bot-auth.jsonld
translations:
  en: https://mimirwiki.com/wiki/web-bot-auth
  ko: https://mimirwiki.com/ko/wiki/web-bot-auth
  ja: https://mimirwiki.com/ja/wiki/web-bot-auth
  zh: https://mimirwiki.com/zh/wiki/web-bot-auth
  es: https://mimirwiki.com/es/wiki/web-bot-auth
  de: https://mimirwiki.com/de/wiki/web-bot-auth
  fr: https://mimirwiki.com/fr/wiki/web-bot-auth
  ru: https://mimirwiki.com/ru/wiki/web-bot-auth
  it: https://mimirwiki.com/it/wiki/web-bot-auth
  hi: https://mimirwiki.com/hi/wiki/web-bot-auth
  ar: https://mimirwiki.com/ar/wiki/web-bot-auth
---

# Web Bot Auth

> Web Bot Auth é um protocolo de autenticação criptográfica para clientes HTTP automatizados, como rastreadores da web e agentes de IA, baseado nas assinaturas de mensagens HTTP do RFC 9421. Os clientes assinam as requisições que enviam com uma chave privada e publicam as chaves públicas em um diretório JWKS, geralmente em /.well-known/http-message-signatures-directory, para que os servidores possam verificar sua identidade. O Grupo de Trabalho webbotauth da IETF desenvolve a especificação.

Web Bot Auth é um protocolo de autenticação criptográfica que permite a clientes HTTP automatizados, como rastreadores da web e agentes de IA, assinar as requisições que enviam usando as assinaturas de mensagens HTTP do RFC 9421, para que os servidores web possam verificar sua identidade. Os clientes automatizados incluem os cabeçalhos Signature, Signature-Input e Signature-Agent nas requisições e publicam suas chaves públicas de assinatura em um diretório de chaves no formato JSON Web Key Set (JWKS), disponibilizado via HTTPS, geralmente no URI conhecido /.well-known/http-message-signatures-directory. O Grupo de Trabalho Web Bot Auth (webbotauth) da Internet Engineering Task Force (IETF) está desenvolvendo a especificação da trilha de padronização (Standards Track) em draft-ietf-webbotauth-httpsig-protocol, de autoria de Thibault Meunier, da Cloudflare, e Sandor Major, do Google. Em julho de 2025, a Cloudflare incorporou o Web Bot Auth ao seu programa Verified Bots, com chaves de assinatura Ed25519.

**Também conhecido como:** webbotauth, Assinaturas de mensagens HTTP para tráfego automatizado, Web Bot Auth do RFC 9421

## Fatos principais

- **Padrão de base:** RFC 9421 (Assinaturas de mensagens HTTP, fevereiro de 2024) [1]
- **Órgão de padronização:** Grupo de Trabalho Web Bot Auth (webbotauth) da IETF [2]
- **Especificação em desenvolvimento:** draft-ietf-webbotauth-httpsig-protocol-01 (2026-10-29) (em 2026-11-23) [4]
- **Diretório de chaves em URI conhecido:** /.well-known/http-message-signatures-directory [9]
- **Principais cabeçalhos HTTP:** Signature, Signature-Input, Signature-Agent [9]

## Dados básicos

- **Tipo:** Protocolo de autenticação criptográfica em HTTP para clientes automatizados [5]
- **Padrão de base:** RFC 9421: Assinaturas de mensagens HTTP (fevereiro de 2024) [1]
- **Grupo de trabalho:** Web Bot Auth (webbotauth) da IETF, área de Transporte na Web e na Internet (Web and Internet Transport) (em 2026-11-23) [2]
- **Copresidentes do grupo de trabalho:** David Schinazi e Rifaat Shekh-Yusef (em 2026-11-23) [2]
- **Autores da especificação:** Thibault Meunier (Cloudflare) e Sandor Major (Google) (em 2026-11-23) [4]
- **Versão preliminar atual:** draft-ietf-webbotauth-httpsig-protocol-01 (publicada em 2026-10-29) (em 2026-11-23) [4]
- **Caminho do diretório de chaves:** /.well-known/http-message-signatures-directory [9]
- **Tipo de mídia do diretório:** application/http-message-signatures-directory+json [4]
- **Algoritmo aceito pela Cloudflare:** Ed25519 (chave JSON Web Key do tipo OKP) (em 2026-10-08) [9]
- **Situação da versão preliminar:** Internet-Draft ativo da IETF, com previsão de seguir a trilha de padronização (Standards Track) (em 2026-11-23) [4]
- **Repositório de referência:** github.com/cloudflare/web-bot-auth (licença Apache-2.0) [12]

## O que é Web Bot Auth

Web Bot Auth é um protocolo de autenticação criptográfica para clientes HTTP automatizados, incluindo rastreadores para indexação de buscas, sistemas de arquivamento da web, verificadores de links, rastreadores para treinamento de IA e agentes de IA que atuam em nome de usuários finais.[2][5] O protocolo se baseia no RFC 9421, a especificação da trilha de padronização da IETF para assinaturas de mensagens HTTP, publicada em fevereiro de 2024, que permite gerar assinaturas digitais destacadas para componentes selecionados de uma mensagem HTTP.[1][4] O Web Bot Auth opera exclusivamente na camada HTTP, sem alterar a camada de transporte nem a pilha TLS, de modo que as assinaturas continuam verificáveis mesmo quando passam por proxies reversos, gateways e outros intermediários HTTP.[1][5]

Os mecanismos convencionais de identificação de bots apresentam limitações operacionais e de segurança.[2][5] Qualquer cliente pode falsificar o valor de `User-Agent`. Esse cabeçalho também se torna ambíguo quando um navegador automatizado como o Chromium envia um valor típico de navegador para que a página seja renderizada corretamente.[5] As listas de endereços IP permitidos precisam ser mantidas em diferentes plataformas de nuvem, onde a titularidade dos endereços se distribui em camadas. Já os blocos de IP dedicados envolvem custos de aquisição, configuração especializada e um histórico prévio de reputação.[5] Segredos compartilhados, como tokens Bearer do OAuth, exigem cadastro em cada site e dificultam a rotação de chaves em escala da web.[5]

O documento `draft-ietf-webbotauth-httpsig-protocol` estabelece dois objetivos e duas restrições para atender a esses requisitos.[5] Os objetivos são preservar a relação de confiança com o bot entre requisições e permitir a vinculação opcional das chaves de assinatura a uma referência externa, como um nome de domínio.[5] As restrições são manter a simplicidade operacional para clientes automatizados e sites e dispensar qualquer relação prévia entre o cliente e o servidor de origem.[5] A Cloudflare propôs publicamente essa abordagem em 15 de maio de 2025 e incorporou as assinaturas de mensagens HTTP ao seu programa Verified Bots em 1º de julho de 2025.[10][11]

## Como o Web Bot Auth assina e verifica requisições HTTP

O Web Bot Auth usa as assinaturas destacadas definidas pelo RFC 9421 para autenticar as requisições HTTP enviadas sem duplicar os cabeçalhos da mensagem no conteúdo de um token separado.[1][5] O cliente automatizado seleciona campos de cabeçalho HTTP e componentes derivados, serializa esses elementos em uma base de assinatura canônica conforme as regras do RFC 9421 e calcula uma assinatura digital com uma chave privada mantida pelo provedor do bot.[1][5] O RFC 9421 define algoritmos como RSASSA-PSS com SHA-512, RSASSA-PKCS1-v1_5 com SHA-256, HMAC com SHA-256, ECDSA com as curvas P-256 e P-384 e EdDSA com a curva edwards25519 (Ed25519).[1] Os vetores de teste de `draft-ietf-webbotauth-httpsig-protocol-01` abrangem RSASSA-PSS com SHA-512 e Ed25519, enquanto a implementação da Cloudflare em produção oferece suporte a Ed25519.[4][9]

As requisições assinadas têm três campos principais de cabeçalho HTTP.[1][9] O cabeçalho `Signature-Input` lista os componentes da mensagem abrangidos pela assinatura e os parâmetros de metadados da assinatura. O cabeçalho `Signature` transporta os bytes da assinatura codificados em base64, e o cabeçalho `Signature-Agent` indica a URL HTTPS em que o diretório de chaves públicas do cliente pode ser consultado.[1][4][5][9] Como as assinaturas do RFC 9421 não abrangem diretamente o corpo das mensagens HTTP, as aplicações que precisam garantir a integridade do corpo recorrem a um cabeçalho `Content-Digest` com um hash criptográfico do conteúdo.[1][9] O RFC 9421 também define o cabeçalho opcional `Accept-Signature`, com o qual o destinatário pode solicitar que as mensagens HTTP subsequentes sejam assinadas.[1]

Os parâmetros padronizados de metadados em `Signature-Input` delimitam o escopo e o período de validade da assinatura.[1][5][9]

| Parâmetro ou cabeçalho | Função no Web Bot Auth |
| --- | --- |
| `Signature-Agent` | Transporta a URL HTTPS do diretório de chaves públicas do cliente, permitindo localizá-lo a partir da própria requisição.[4][5] |
| `Signature-Input` | Lista os componentes HTTP abrangidos (como `@authority` e `signature-agent`) e os metadados da assinatura.[1][9] |
| `Signature` | Contém a assinatura criptográfica destacada, calculada sobre a base de assinatura em forma canônica.[1][9] |
| `tag` | Identifica o contexto de aplicação. Na implementação da Cloudflare, usa `web-bot-auth` para requisições de bots e `http-message-signatures-directory` para respostas assinadas do diretório.[9] |
| `keyid` | Contém a impressão digital (thumbprint) da JSON Web Key (JWK), codificada em base64url, que indica qual chave pública verifica a assinatura.[5][9] |
| `created` e `expires` | Especificam marcas de tempo Unix que delimitam o período de validade da assinatura para reduzir a exposição a ataques de repetição.[5][9] |
| `nonce` | Fornece um valor opcional por requisição para mitigar ataques de repetição.[9] |

## Diretórios de chaves e modelo de confiança do Web Bot Auth

No Web Bot Auth, as chaves públicas de assinatura são publicadas em um diretório no formato JSON Web Key Set (JWKS), disponibilizado via HTTPS. Isso permite que os verificadores localizem as chaves a partir do cabeçalho `Signature-Agent` da própria requisição.[4][5][6] Versões preliminares individuais anteriores (`draft-meunier-http-message-signatures-directory`, atualizado até a revisão 05 em 2 de março de 2026) especificavam esse formato de diretório em separado, antes de o grupo de trabalho incorporar a descoberta de chaves a `draft-ietf-webbotauth-httpsig-protocol`.[3][4][6] O documento registra o tipo de mídia `application/http-message-signatures-directory+json` e o URI conhecido `/.well-known/http-message-signatures-directory`.[4] Pelo RFC 8615, o prefixo de caminho `/.well-known/` é reservado na raiz de uma origem HTTP ou HTTPS. Assim, hospedar o diretório nesse caminho vincula o conjunto de chaves ao operador do domínio.[5][7]

No modelo de confiança definido por `draft-ietf-webbotauth-httpsig-protocol-01`, a URL HTTPS verificada de `Signature-Agent` serve como identificador persistente do agente.[5] Antes de a URL ser consultada, o cabeçalho `Signature-Agent` representa uma alegação sem verificação. Os verificadores devem aguardar para aplicar a política de acesso até consultarem a URL via TLS e verificarem a assinatura da requisição com uma chave retornada pelo diretório.[5] Como a identidade está vinculada à URL e `keyid` seleciona uma chave específica, o operador pode fazer a rotação das chaves sem interromper essa continuidade, publicando a nova chave junto à existente e removendo a antiga posteriormente.[5] Quando um verificador dispõe diretamente de uma chave sem ter consultado uma URL, a atribuição da identidade se baseia na impressão digital indicada por `keyid`, que não preserva a continuidade após a rotação de chaves.[5]

Consultar o diretório de chaves via TLS estabelece que o host indicado na URL forneceu aquele conjunto de chaves no momento da consulta. Uma assinatura válida na requisição comprova que quem detém uma das chaves privadas correspondentes assinou os componentes abrangidos.[5] Para impedir que terceiros repliquem o diretório de outro operador e reivindiquem suas chaves, as respostas do diretório podem incluir assinaturas de mensagens HTTP que comprovem a posse de cada chave privada correspondente às chaves públicas listadas.[4][9] Quando um verificador obtém registros do diretório de várias fontes, prevalece o registro mais recente, conforme a marca de tempo `created` da assinatura do diretório ou o horário da consulta feita pelo próprio verificador.[5] A verificação comprova a continuidade criptográfica e a posse da chave. Cabe à política do servidor de origem determinar se um operador é confiável ou se tem autorização para acessar o site.[5]

## Padronização do Web Bot Auth na IETF

O Web Bot Auth está sendo padronizado pelo Grupo de Trabalho Web Bot Auth (`webbotauth`) da Internet Engineering Task Force (IETF), na área de Transporte na Web e na Internet (Web and Internet Transport, `wit`).[2] Em 23 de novembro de 2026, o grupo estava ativo sob o mandato aprovado `charter-ietf-webbotauth-01`, com David Schinazi e Rifaat Shekh-Yusef como copresidentes e Mike Bishop como diretor da área.[2] O mandato prevê três categorias de documentos: especificações da trilha de padronização para autenticar clientes automatizados perante sites voltados a usuários humanos, especificações da mesma trilha para transmitir metadados adicionais sobre os bots que fazem requisições por meio de identificadores amplamente usados, como nomes de domínio ou URLs, e documentos informativos ou de melhores práticas atuais (Best Current Practice) sobre ciclo de vida operacional, gestão de chaves, aspectos de implantação e efeitos sobre a abertura da web.[2] O grupo coordena seu trabalho com os grupos AIPREF, HTTPBIS, OAUTH, TLS e WIMSE.[2]

Em 23 de novembro de 2026, o grupo de trabalho havia adotado um Internet-Draft: `draft-ietf-webbotauth-httpsig-protocol-01` ("Assinaturas de mensagens HTTP para tráfego automatizado"), de autoria de Thibault Meunier, da [Cloudflare](https://mimirwiki.com/pt/wiki/cloudflare), e Sandor Major, do Google.[3][4][5] A revisão `-01`, um documento de 44 páginas publicado em 29 de outubro de 2026 e com expiração prevista para 2 de maio de 2027, substitui a série individual anterior `draft-meunier-webbotauth-httpsig-protocol`, que, após 2 de março de 2026, substituiu `draft-meunier-web-bot-auth-architecture-05`.[3][4][5] O mandato indica abril de 2026 como a data prevista para o envio ao IESG das especificações da trilha de padronização sobre autenticação e informações de bots, e agosto de 2026 para o envio do documento operacional de melhores práticas atuais.[2]

Além da versão preliminar do protocolo adotada pelo grupo, a página de documentos do `webbotauth` listava 14 Internet-Drafts individuais relacionados em 23 de novembro de 2026.[3] Essas propostas exploram mecanismos complementares, como registros de bots e cartões de agentes de assinatura (Signature Agent Cards) (`draft-meunier-webbotauth-registry-04`), cabeçalhos assinados com metadados de agentes (`draft-vilgalys-webbotauth-signed-agent-metadata-00`), diretórios de chaves hospedados (`draft-singh-webbotauth-hosted-directories-00`), autenticação anônima de bots (`draft-rescorla-anonymous-webbotauth-01`), comunicação de resultados de verificação (`draft-suresh-webbotauth-verification-outcome-00`), melhores práticas para rastreadores (`draft-illyes-webbotauth-cbcp-01`) e publicação de faixas de endereços IP em JSON (`draft-illyes-webbotauth-jafar-01`).[3] Esses Internet-Drafts continuam em desenvolvimento e ainda não têm a condição formal de RFC da IETF.[5][6]

## Implementação e ferramentas do Web Bot Auth na Cloudflare

O Web Bot Auth está em produção no programa Verified Bots da Cloudflare, que incorporou as assinaturas de mensagens HTTP em 1º de julho de 2025.[9][10] Conforme a documentação para desenvolvedores da Cloudflare, atualizada em 8 de outubro de 2026, a integração segue quatro etapas: gerar um par de chaves Ed25519 e converter a chave pública em uma JWK (`kty: "OKP"`, `crv: "Ed25519"`, `x` em base64url sem preenchimento), hospedar um diretório JWKS assinado via HTTPS em `/.well-known/http-message-signatures-directory`, cadastrar o bot e a URL do diretório no painel da Cloudflare usando o método de verificação `Request Signature` e assinar as requisições enviadas.[9] As respostas do diretório devem definir `Content-Type: application/http-message-signatures-directory+json` e incluir, para cada chave Ed25519, uma assinatura de mensagem HTTP que abranja `@authority;req`, com os parâmetros `tag="http-message-signatures-directory"`, `keyid`, `created` e `expires`.[9]

Em 8 de outubro de 2026, a verificação de requisições da Cloudflare seguia versões preliminares anteriores (`draft-meunier-web-bot-auth-architecture-02` e `draft-meunier-http-message-signatures-directory-03`) e impunha restrições específicas.[9] As requisições enviadas devem incluir `Signature-Agent` como uma cadeia estruturada entre aspas duplas contendo um URI `https://`, incluir `signature-agent` e, no mínimo, `@authority` em `Signature-Input`, usar apenas caracteres ASCII nos valores dos componentes e definir `tag="web-bot-auth"`.[9] A Cloudflare rejeita a sintaxe de dicionário para `Signature-Agent` introduzida em versões preliminares posteriores, não oferece suporte a `@query-params` nem a `@status` e rejeita a requisição na validação se `Signature-Input` usar os parâmetros de componente `sf`, `bs`, `key`, `req` ou `name` do RFC 9421.[9] A Cloudflare recomenda enviar um `nonce`. Em 8 de outubro de 2026, porém, seu verificador não validava esses valores nem registrava em um banco de dados os que já havia recebido. A empresa recomenda períodos curtos de validade, como um minuto, definidos por `expires` para limitar a janela de repetição.[9] Os operadores podem testar a formatação e a verificação de requisições em `https://crawltest.com/cdn-cgi/web-bot-auth`, que retorna HTTP 200 quando a verificação é bem-sucedida com uma chave conhecida, HTTP 401 quando a chave é desconhecida ou a verificação falha e HTTP 400 quando a mensagem está malformada.[9]

A Cloudflare também documenta um mecanismo experimental de confiança transitiva que usa o cabeçalho `Forwarded` do RFC 7239 para transmitir entre intermediários a identidade do operador do bot e seus compromissos quanto ao uso do conteúdo. A documentação apresenta `Forwarded: for="openai";use="reference"` como exemplo de sintaxe e indica que o mecanismo pode mudar.[9] Os responsáveis por sites que queiram validar as assinaturas no servidor de origem podem pedir ao suporte da Cloudflare que desative a verificação da Cloudflare na zona correspondente. Com isso, a Cloudflare deixa de preencher `cf.bot_management.verified_bot`, e os bots verificados passam a depender de métodos alternativos, como a validação por DNS reverso.[9]

A Cloudflare mantém, sob a licença Apache-2.0, um repositório de código aberto em `github.com/cloudflare/web-bot-auth`, com pacotes TypeScript (`http-message-sig`, `jsonwebkey-thumbprint`, `web-bot-auth`) e crates Rust (`web-bot-auth`, `http-signature-directory`). Em 23 de novembro de 2026, o repositório tinha 188 estrelas e 52 forks.[12] O repositório inclui exemplos de assinatura e verificação para extensões de navegador, Rust, um plugin do Caddy e Cloudflare Workers, além de um endpoint de teste da Cloudflare Research em `http-message-signatures-example.research.cloudflare.com`.[12] A documentação do repositório informa que o software não passou por auditoria.[12]

## Escopo, segurança e limitações do Web Bot Auth

O Web Bot Auth trata da autenticação criptográfica de clientes HTTP automatizados que acessam conteúdo da web destinado principalmente a usuários humanos. O mandato do grupo `webbotauth` da IETF exclui expressamente do escopo vários problemas relacionados.[2] Entre as exclusões estão a autenticação de acesso a APIs HTTP voltadas a máquinas ou a interfaces entre agentes, a autenticação do usuário final em nome de quem o agente atua, os protocolos que não usam HTTP, a identificação sem criptografia, a definição de um vocabulário para as intenções dos bots, o acompanhamento ou a atribuição de reputação a bots e a detecção de bots que optam por permanecer sem autenticação.[2] O Web Bot Auth também difere do Protocolo de Exclusão de Robôs (Robots Exclusion Protocol, [robots.txt](https://mimirwiki.com/pt/wiki/robots-txt)), padronizado pelo RFC 9309 em setembro de 2022. Esse protocolo expressa regras de rastreamento de adesão voluntária por token `user-agent` e declara explicitamente que essas regras não constituem autorização de acesso.[8]

A verificação criptográfica no Web Bot Auth tem limites de segurança definidos.[5] Uma assinatura válida confirma apenas que a requisição foi assinada com a chave privada correspondente a uma chave pública disponibilizada na URL consultada de `Signature-Agent`. Ela não certifica que o operador seja bem-intencionado nem que uma requisição específica esteja autorizada.[5] O protocolo permite que um cliente abandone uma URL e passe a usar outra, pois o mecanismo foi projetado para operadores que desejam ser reconhecidos de forma contínua entre requisições.[5] As requisições assinadas continuam vulneráveis a ataques de repetição durante a janela de validade. Os operadores limitam essa exposição escolhendo os componentes abrangidos pela assinatura e usando intervalos curtos entre `created` e `expires`.[5][9]

A descoberta de chaves a partir da própria requisição introduz riscos operacionais abordados nas considerações de segurança e privacidade de `draft-ietf-webbotauth-httpsig-protocol-01`.[4] Como os verificadores consultam URLs HTTPS arbitrárias fornecidas pelas requisições recebidas em `Signature-Agent`, os servidores devem se proteger contra a falsificação de requisições do lado do servidor (Server-Side Request Forgery, SSRF), limitar os recursos usados nas consultas aos diretórios e controlar o comportamento do cache.[4] A especificação também destaca os requisitos de TLS, a resposta ao comprometimento de chaves, a necessidade de evitar segredos compartilhados e a reutilização de chaves, o tratamento de assinaturas de teste ou estáticas, as interações com proxies reversos e as implicações para a privacidade da identificação e correlação de clientes e dos padrões de acesso a diretórios.[4] Além disso, o mandato do `webbotauth` orienta o grupo a levar em conta a carga operacional para os clientes automatizados e os sites e a evitar gargalos na arquitetura.[2]

## Perguntas frequentes

### O que é Web Bot Auth?

Web Bot Auth é um protocolo de autenticação na camada HTTP que permite a clientes automatizados, como rastreadores da web e agentes de IA, assinar criptograficamente as requisições que enviam usando as assinaturas de mensagens HTTP do RFC 9421. Os servidores verificam essas assinaturas com as chaves públicas publicadas em um diretório no formato JSON Web Key Set. [1][4][5]

### Como um servidor encontra as chaves públicas de um bot no Web Bot Auth?

Uma requisição assinada contém um cabeçalho Signature-Agent com a URL HTTPS do diretório de chaves do bot. O servidor consulta o JSON Web Key Set nessa URL, geralmente hospedado em /.well-known/http-message-signatures-directory, e seleciona a chave correspondente com base na impressão digital indicada pelo parâmetro keyid. [4][5][9]

### O Web Bot Auth é um padrão oficial publicado como RFC pela IETF?

Em 23 de novembro de 2026, o Web Bot Auth ainda estava em desenvolvimento no Grupo de Trabalho Web Bot Auth (webbotauth) da IETF. Sua especificação principal, draft-ietf-webbotauth-httpsig-protocol-01, é um Internet-Draft da trilha de padronização publicado em 29 de outubro de 2026 e ainda não havia sido publicada como RFC. [2][4][5]

### Quais chaves criptográficas a Cloudflare aceita no Web Bot Auth?

Em 8 de outubro de 2026, a integração do Web Bot Auth na Cloudflare oferecia suporte a chaves de assinatura Ed25519 publicadas como JSON Web Keys do tipo OKP em /.well-known/http-message-signatures-directory. As respostas do diretório devem incluir uma assinatura de mensagem HTTP para cada chave Ed25519, a fim de comprovar a posse da chave privada correspondente. [9]

### Como o Web Bot Auth faz a rotação de chaves sem perder a identidade do bot?

Em draft-ietf-webbotauth-httpsig-protocol-01, a URL HTTPS verificada de Signature-Agent serve como identificador do agente, enquanto keyid seleciona a chave específica. Para fazer a rotação, o operador publica a nova chave pública ao lado da existente no diretório e depois remove a antiga, preservando a continuidade da identidade na mesma URL. [5]

### O Web Bot Auth substitui o robots.txt ou autentica usuários finais?

Não. O Protocolo de Exclusão de Robôs (RFC 9309) define regras de adesão voluntária para o acesso de rastreadores, e o Web Bot Auth verifica criptograficamente a identidade de clientes automatizados. O mandato do Grupo de Trabalho webbotauth da IETF exclui explicitamente a autenticação de usuários finais de seu escopo. [2][8]

## Frases citáveis

- O Web Bot Auth usa assinaturas digitais destacadas, definidas pelo RFC 9421 (Assinaturas de mensagens HTTP, publicado em fevereiro de 2024), para autenticar requisições HTTP automatizadas. [1][4]
- Em 23 de novembro de 2026, o Grupo de Trabalho Web Bot Auth (webbotauth) da IETF atuava na área de Transporte na Web e na Internet (Web and Internet Transport) sob o mandato aprovado charter-ietf-webbotauth-01. [2]
- A versão preliminar draft-ietf-webbotauth-httpsig-protocol-01, adotada pelo grupo de trabalho, foi publicada em 29 de outubro de 2026 por Thibault Meunier, da Cloudflare, e Sandor Major, do Google. [4][5]
- Em draft-ietf-webbotauth-httpsig-protocol-01, a URL HTTPS verificada de Signature-Agent serve como identificador do agente e permite a rotação de chaves sem interromper a continuidade da identidade. [5]
- draft-ietf-webbotauth-httpsig-protocol-01 define o URI conhecido /.well-known/http-message-signatures-directory e o tipo de mídia application/http-message-signatures-directory+json para publicar diretórios de chaves no formato JWKS. [4][7]
- A Cloudflare incorporou as assinaturas de mensagens HTTP (Web Bot Auth) ao seu programa Verified Bots em 1º de julho de 2025. [10]
- Em 8 de outubro de 2026, a implementação do Web Bot Auth da Cloudflare oferecia suporte a chaves Ed25519 e exigia respostas assinadas do diretório via HTTPS em /.well-known/http-message-signatures-directory. [9]
- A Cloudflare mantém bibliotecas de código aberto e exemplos do Web Bot Auth em TypeScript e Rust em github.com/cloudflare/web-bot-auth, sob a licença Apache-2.0. [12]

## Linha do tempo

- 2024-02: A IETF publica o RFC 9421 (Assinaturas de mensagens HTTP) como especificação da trilha de padronização. [1]
- 2025-05-15: A Cloudflare publica uma proposta inicial de Thibault Meunier e Mari Galicer para verificar o tráfego de bots e agentes de IA com assinaturas criptográficas de mensagens HTTP. [11]
- 2025-07-01: A Cloudflare incorpora as assinaturas de mensagens HTTP ao programa Verified Bots. [10]
- 2026-03-02: Thibault Meunier e Sandor Major publicam a revisão 05 de draft-meunier-web-bot-auth-architecture e de draft-meunier-http-message-signatures-directory. Esses documentos são posteriormente substituídos pelas versões preliminares do protocolo e do diretório do webbotauth. [3][6]
- 2026-10-08: A Cloudflare atualiza a documentação do Web Bot Auth para desenvolvedores, abrangendo diretórios de chaves Ed25519, assinatura de requisições e suporte experimental ao cabeçalho Forwarded do RFC 7239. [9]
- 2026-10-29: O Grupo de Trabalho webbotauth da IETF publica draft-ietf-webbotauth-httpsig-protocol-01 (Assinaturas de mensagens HTTP para tráfego automatizado). [3][4][5]

## Fontes

1. RFC 9421: HTTP Message Signatures. Internet Engineering Task Force (IETF). publicado 2024-02. https://www.rfc-editor.org/rfc/rfc9421.txt (verificado 2026-11-23; tier 1: government or public registry)
2. Web Bot Auth (webbotauth). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/about/ (verificado 2026-11-23; tier 1: government or public registry)
3. Web Bot Auth (webbotauth). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/webbotauth/documents/ (verificado 2026-11-23; tier 1: government or public registry)
4. draft-ietf-webbotauth-httpsig-protocol-01 - HTTP Message Signatures for automated traffic. Internet Engineering Task Force (IETF). publicado 2026-10-29. https://datatracker.ietf.org/doc/draft-ietf-webbotauth-httpsig-protocol/ (verificado 2026-11-23; tier 1: government or public registry)
5. draft-ietf-webbotauth-httpsig-protocol-01. Internet Engineering Task Force (IETF). publicado 2026-10-29. https://datatracker.ietf.org/doc/html/draft-ietf-webbotauth-httpsig-protocol (verificado 2026-11-23; tier 1: government or public registry)
6. draft-meunier-http-message-signatures-directory-05 - HTTP Message Signatures Directory. Internet Engineering Task Force (IETF). publicado 2026-03-02. https://datatracker.ietf.org/doc/draft-meunier-http-message-signatures-directory/ (verificado 2026-11-23; tier 1: government or public registry)
7. RFC 8615: Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). publicado 2019-05. https://www.rfc-editor.org/rfc/rfc8615.txt (verificado 2026-11-23; tier 1: government or public registry)
8. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). publicado 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (verificado 2026-11-23; tier 1: government or public registry)
9. Web Bot Auth · Cloudflare bot solutions docs. Cloudflare. publicado 2026-10-08. https://developers.cloudflare.com/bots/reference/bot-verification/web-bot-auth/ (verificado 2026-11-23; tier 3: official site)
10. Message Signatures are now part of our Verified Bots Program, simplifying bot authentication | Cloudflare Blog. The Cloudflare Blog. publicado 2025-07-01. https://blog.cloudflare.com/verified-bots-with-cryptography/ (verificado 2026-11-23; tier 3: official site)
11. Forget IPs: using cryptography to verify bot and agent traffic | Cloudflare Blog. The Cloudflare Blog. publicado 2025-05-15. https://blog.cloudflare.com/web-bot-auth/ (verificado 2026-11-23; tier 3: official site)
12. GitHub - cloudflare/web-bot-auth: Sign and verify orchestrated HTTP requests · GitHub. Cloudflare (GitHub). https://github.com/cloudflare/web-bot-auth (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "Web Bot Auth." Versão 663e4647, 2026-11-23. https://mimirwiki.com/pt/wiki/web-bot-auth
