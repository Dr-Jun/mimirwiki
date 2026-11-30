---
title: "JSON-LD"
subtitle: "Formato padronizado pelo W3C para serializar dados vinculados em JSON"
canonical_url: https://mimirwiki.com/pt/wiki/json-ld
language: pt
page_class: anchor
revision_sha256: ef5b8f259f9b3d147460dfd8b3e5cf3100c80a6ec281f70c3cc4659e453ae409
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/pt/wiki/json-ld.md
  txt: https://mimirwiki.com/pt/wiki/json-ld.txt
  json: https://mimirwiki.com/pt/wiki/json-ld.json
  jsonld: https://mimirwiki.com/pt/wiki/json-ld.jsonld
translations:
  en: https://mimirwiki.com/wiki/json-ld
  ko: https://mimirwiki.com/ko/wiki/json-ld
  ja: https://mimirwiki.com/ja/wiki/json-ld
  zh: https://mimirwiki.com/zh/wiki/json-ld
  es: https://mimirwiki.com/es/wiki/json-ld
  de: https://mimirwiki.com/de/wiki/json-ld
  fr: https://mimirwiki.com/fr/wiki/json-ld
  ru: https://mimirwiki.com/ru/wiki/json-ld
  it: https://mimirwiki.com/it/wiki/json-ld
  hi: https://mimirwiki.com/hi/wiki/json-ld
  ar: https://mimirwiki.com/ar/wiki/json-ld
---

# JSON-LD

> JSON-LD é uma Recomendação do W3C para serializar dados vinculados em JSON válido. Um contexto associa as chaves dos objetos a identificadores globais, permitindo interpretar e vincular dados entre sites. Padronizado em 2014 e atualizado para a versão 1.1 em 2020, o formato oferece suporte a grafos RDF, transformações programáticas e dados estruturados em HTML, como os do Schema.org.

JSON-LD (JSON for Linking Data) é uma Recomendação do World Wide Web Consortium (W3C) que define uma sintaxe leve, baseada em JSON, para serializar dados vinculados (Linked Data) na Web. Todo documento JSON-LD é um JSON válido segundo a RFC 8259, o que permite seu processamento por analisadores JSON convencionais, serviços Web e mecanismos de armazenamento baseados em JSON. A sintaxe acrescenta identificadores globais de recursos, contextos, etiquetas de idioma, tipos de dados e grafos direcionados. O W3C publicou o JSON-LD 1.0 em 2014-01-16 e o substituiu pelo conjunto de especificações do JSON-LD 1.1, publicado em 2020-07-16, que abrange a sintaxe, os algoritmos e a API de processamento e o enquadramento (framing). As aplicações podem usar JSON-LD diretamente como JSON, convertê-lo de e para grafos e conjuntos de dados do Resource Description Framework (RDF) ou incorporá-lo em documentos HTML com vocabulários de dados estruturados como Schema.org.

**Também conhecido como:** JSON para dados vinculados (JSON for Linked Data), JSON para vincular dados (JSON for Linking Data), JSON-LD 1.0, JSON-LD 1.1

## Fatos principais

- **Organismo de padronização:** World Wide Web Consortium (W3C) [1]
- **Primeira Recomendação do W3C:** JSON-LD 1.0 (2014-01-16) [4]
- **Recomendação vigente do W3C:** JSON-LD 1.1 (2020-07-16) (em 2026-11-23) [1]
- **Sintaxe de base:** JSON (RFC 8259) [1]
- **Tipo do elemento script em HTML:** application/ld+json [8]

## Dados básicos

- **Tipo:** Formato de serialização de dados vinculados baseado em JSON [1]
- **Organização de padronização:** World Wide Web Consortium (W3C) [1]
- **Grupo responsável:** Grupo de Trabalho de JSON-LD do W3C (mandato até janeiro de 2028) (em 2026-11-23) [7]
- **Primeira Recomendação:** JSON-LD 1.0 (2014-01-16, formalmente substituída em 2020-11-03) [4]
- **Recomendação vigente:** JSON-LD 1.1 (2020-07-16) (em 2026-11-23) [1]
- **Recomendações complementares da versão 1.1:** Algoritmos e API de processamento, e enquadramento [1]
- **Editores da versão 1.1:** Gregg Kellogg, Pierre-Antoine Champin, Dave Longley [1]
- **Editores da versão 1.0:** Manu Sporny, Gregg Kellogg, Markus Lanthaler [4]
- **Formato de base:** JSON (RFC 8259 da IETF) [5]
- **Compatibilidade com modelos de dados:** Grafos RDF 1.1 e conjuntos de dados RDF [6]
- **Repositório da especificação:** github.com/w3c/json-ld-syntax [10]

## O que é JSON-LD

JSON-LD (JSON for Linking Data) é uma sintaxe leve, padronizada pelo World Wide Web Consortium (W3C), para serializar dados vinculados em JSON.[1][7] Os dados vinculados (Linked Data) conectam dados legíveis por máquina em diferentes documentos e sites, permitindo que uma aplicação siga os links incorporados em um conjunto de dados até recursos relacionados hospedados em outros sites.[1][7] O JSON-LD foi concebido para ambientes de programação baseados na Web, serviços Web REST interoperáveis e mecanismos de armazenamento baseados em JSON, como Apache CouchDB e MongoDB.[1][7]

Todo documento JSON-LD é um JSON válido conforme a RFC 8259 da IETF, que tornou obsoletas a RFC 7159 e, antes dela, a RFC 4627. Assim, analisadores e bibliotecas JSON existentes podem interpretar documentos JSON-LD diretamente.[1][4][5] O JSON-LD 1.0 fazia referência à RFC 4627, e o JSON-LD 1.1 passou a adotar a RFC 8259 como referência para o JSON.[1][4] Além dos tipos primitivos do JSON padrão (cadeias de caracteres, números, booleanos e `null`) e dos tipos estruturados (objetos e arrays), o JSON-LD acrescenta identificadores universais de objetos por meio de IRIs, associação de termos a IRIs por meio de contextos, referências a recursos em outros sites, indicação de idioma para cadeias de caracteres, tipos de dados para valores como datas e horas e representações de grafos direcionados.[1][5]

A especificação JSON-LD 1.0 enumerava seis objetivos de projeto: simplicidade, compatibilidade, expressividade, concisão, alterações mínimas em sistemas JSON existentes e possibilidade de uso como RDF.[4] O uso básico requer familiaridade com JSON e com duas palavras-chave, `@context` e `@id`, e dispensa processadores específicos de JSON-LD.[4] Em APIs JSON em operação, os servidores também podem associar documentos JSON existentes a um contexto JSON-LD por meio de uma relação de link na resposta HTTP, permitindo que os dados JSON já transmitidos sejam interpretados como JSON-LD com alterações mínimas.[1][4]

## Sintaxe, contextos e palavras-chave do JSON-LD

O JSON-LD usa objetos e arrays JSON e introduz regras estruturais próprias e palavras-chave reservadas com o prefixo `@`.[1] No JSON-LD, os nomes dos membros de um objeto JSON devem ser únicos. A RFC 8259 trata essa unicidade apenas como recomendação.[1][5] No JSON convencional, os arrays são sequências ordenadas de valores. No JSON-LD, as coleções representadas por arrays são desordenadas por padrão, a menos que sejam definidas explicitamente como listas.[1][5]

A sintaxe básica do JSON-LD se apoia em contextos e palavras-chave que atribuem significado inequívoco aos dados JSON em toda a Web.[1][4]

- `@context`: associa termos curtos usados como nomes de propriedades em um documento JSON a IRIs completos, permitindo que chaves usadas em diferentes documentos JSON tenham definições distintas e inequívocas. Um contexto pode ser referenciado por URL, como `https://schema.org/` ou `https://json-ld.org/contexts/person.jsonld`. Atribuir `null` a um termo ou ao seu `@id` dentro de um contexto desfaz explicitamente a associação do termo a um IRI.[1][7][8]
- `@id`: atribui a um objeto de nó um identificador universal, expresso como IRI, para que outros objetos ou documentos externos possam referenciar o mesmo recurso.[1][4][7]
- `@type`: especifica o tipo de um objeto de nó, como `Recipe` ou `Person` na marcação Schema.org, ou associa um tipo de dado a um valor tipado. Também pode ser combinado com `@set`.[1][8]
- `null`: redefine ou faz com que sejam ignorados valores no corpo do documento e desfaz associações de termos dentro de `@context`.[1]

O JSON-LD 1.1 é um superconjunto do JSON-LD 1.0 e mantém a compatibilidade com os documentos da versão 1.0, salvo nas exceções indicadas. Sua especificação descreve um modo de processamento JSON-LD 1.1, vocabulários padrão, IRIs de base, IRIs compactos, aliases para palavras-chave, contextos com escopo, propagação de contextos, contextos importados, definições protegidas de termos, literais JSON, coerção de tipos, internacionalização de cadeias de caracteres com direção de base, propriedades aninhadas, propriedades inversas, nós incluídos, várias formas de indexação de valores (por dados, por propriedade, por idioma, por identificador de nó e por tipo de nó) e grafos nomeados com contêineres de grafos.[1]

## Formas de documentos JSON-LD, API de processamento e enquadramento

O JSON-LD representa grafos direcionados, de modo que a mesma informação pode ser serializada em diferentes estruturas.[1][3] Para permitir o processamento programático determinístico, o conjunto de especificações do JSON-LD 1.1 define quatro formas de documento: expandida (Expanded), compactada (Compacted), achatada (Flattened) e enquadrada (Framed).[1]

A Recomendação complementar do W3C, JSON-LD 1.1 Processing Algorithms and API (Algoritmos e API de processamento), define algoritmos para transformar documentos entre essas formas e converter dados de e para RDF. Também define a interface de programação de aplicações (API) `JsonLdProcessor` e o tipo de configuração `JsonLdOptions`, descritos em Web IDL.[2] As principais operações incluem processamento de contextos (criação de definições de termos, criação de contextos inversos e seleção de termos), expansão (de IRIs e valores), compactação (de IRIs e valores), achatamento (geração e fusão de mapas de nós e atribuição de identificadores a nós em branco), obtenção de documentos e contextos remotos, algoritmos para conteúdo HTML e serialização e desserialização de RDF com conversão de ida e volta dos dados.[2]

Uma terceira Recomendação do W3C, JSON-LD 1.1 Framing (Enquadramento), estende `JsonLdProcessor` e `JsonLdOptions` para permitir consultas por exemplo e impor uma estrutura de árvore específica a um grafo JSON-LD.[3] Os grafos de dados vinculados são compostos por declarações independentes (triplas), e as aplicações muitas vezes esperam árvores de objetos JSON aninhados. Um quadro define como as declarações sobre cada sujeito são agrupadas entre os delimitadores `{` e `}` e como os sujeitos relacionados são aninhados.[3] A especificação de enquadramento permite correspondência por propriedades, curingas, propriedades ausentes, valores e `@id`. Também oferece suporte a quadros vazios, conteúdo padrão, enquadramento inverso, enquadramento de grafos nomeados e cinco opções de enquadramento: incorporação de objetos, inclusão explícita, omissão do valor padrão, omissão do grafo e exigência de correspondência de todos os critérios.[3]

## JSON-LD e o modelo de dados RDF

O JSON-LD foi concebido tanto para desenvolvedores que trabalham diretamente com JSON sem conhecer o Resource Description Framework (RDF) quanto para sistemas que operam sobre dados RDF.[1][4] A Recomendação do W3C RDF 1.1 Concepts and Abstract Syntax (Conceitos e sintaxe abstrata do RDF 1.1), publicada em 2014-02-25, cita expressamente JSON-LD e Turtle como sintaxes de serialização para armazenar e trocar dados RDF e relaciona o JSON-LD ao RDF Schema e à linguagem de consulta SPARQL.[6]

Na sintaxe abstrata do RDF 1.1, as informações são organizadas em grafos RDF e conjuntos de dados RDF. Os grafos são conjuntos de triplas no formato sujeito, predicado e objeto, com nós que podem ser IRIs, literais (valores tipados ou cadeias de caracteres com etiquetas de idioma) ou nós em branco. Os conjuntos de dados reúnem um grafo padrão e zero ou mais grafos nomeados.[6] Os IRIs têm escopo global no RDF. Ocorrências separadas do mesmo IRI denotam o mesmo recurso e podem servir como pontos de partida que podem ser resolvidos na Web.[6]

O JSON-LD 1.1 e sua especificação de algoritmos e API de processamento definem algoritmos determinísticos para desserializar documentos JSON-LD em conjuntos de dados RDF e serializar esses conjuntos de volta para JSON-LD. Nesse contexto, JSON-LD é usado ao lado de formatos como Turtle e TriG.[1][2] Para dar suporte aos recursos do JSON-LD 1.1 no RDF, a especificação da sintaxe define o tipo de dado `rdf:JSON`, o espaço de nomes `i18n` e a classe `rdf:CompoundLiteral`, com as propriedades `rdf:language` e `rdf:direction`.[1] A especificação JSON-LD 1.1 também descreve a relação do JSON-LD com outros formatos de dados vinculados e de marcação estruturada, como Turtle, RDFa e Microdata. O JSON-LD 1.0 também trazia uma comparação com Microformats.[1][4]

## JSON-LD em HTML, Schema.org e mecanismos de busca

Os documentos JSON-LD podem ser incorporados diretamente em páginas HTML, recurso definido tanto no JSON-LD 1.0 quanto no JSON-LD 1.1.[1][4] A especificação JSON-LD 1.1 trata da incorporação de JSON-LD em elementos `script` do HTML, da herança do IRI de base a partir do elemento `base` de um documento HTML, das restrições de conteúdo para elementos `script` com JSON-LD e da localização de um elemento `script` específico com JSON-LD.[1] As especificações também incluem apêndices com considerações para a IANA. O guia de dados estruturados da Central da Pesquisa Google demonstra a incorporação em HTML com um elemento `script` cujo atributo é `type="application/ld+json"`, inserido no `head` do documento.[1][4][8]

Na Web pública, o JSON-LD é usado com [Schema.org](https://mimirwiki.com/pt/wiki/schema-org), um vocabulário compartilhado para marcar entidades em páginas da Web, permitindo que os principais mecanismos de busca (Google, Microsoft, Yandex e Yahoo!) interpretem o significado do conteúdo das páginas.[9] O Schema.org oferece suporte a três formatos de marcação, Microdata, RDFa e JSON-LD, e publica a maioria dos exemplos de seu site nos três formatos.[9] Sua hierarquia de tipos começa em `Thing` (com as propriedades `name`, `description`, `url` e `image`) e se desdobra em subtipos como `CreativeWork` (que inclui `Book`, `Movie`, `MusicRecording`, `Recipe` e `TVSeries`), `Event`, `Organization`, `Person`, `Place`, `LocalBusiness`, `Product` e `Review`.[9]

A Central da Pesquisa Google descreve como a Pesquisa Google lê dados estruturados JSON-LD na própria página, como um objeto `Recipe` do Schema.org que referencia um objeto `Person` aninhado para identificar o autor. Essa leitura permite classificar o conteúdo da página, coletar informações sobre entidades como pessoas, livros ou empresas e exibir resultados avançados.[8] Tanto o Schema.org quanto a Central da Pesquisa Google especificam que os dados estruturados devem descrever conteúdo visível aos usuários na própria página e desaconselham páginas vazias criadas apenas para conter a marcação, bem como a marcação de conteúdo oculto.[8][9] Proprietários de sites que usam sistemas de gerenciamento de conteúdo como Wix, WordPress ou Shopify podem configurar dados estruturados nas configurações da plataforma ou por meio de plugins. Desenvolvedores podem usar o Teste de pesquisa aprimorada do Google para validar a marcação e visualizar os recursos de pesquisa para os quais a página pode ser elegível.[8]

## Versões, governança e implementações do JSON-LD

O JSON-LD surgiu no Grupo Comunitário JSON for Linking Data (JSON for Linking Data Community Group) e passou ao Grupo de Trabalho de RDF do W3C. Esse grupo publicou o JSON-LD 1.0 e o JSON-LD 1.0 Processing Algorithms and API como Recomendações do W3C em 2014-01-16. Manu Sporny, Gregg Kellogg e Markus Lanthaler foram os editores, e Dave Longley e Niklas Lindström participaram como coautores.[2][4] O trabalho sobre o JSON-LD 1.1 passou então ao Grupo de Trabalho de JSON-LD do W3C e se baseou no relatório final do Grupo Comunitário de JSON-LD.[1] Após a publicação das versões candidatas em 2019-12-12 e das propostas de Recomendação em 2020-05-07, o Grupo de Trabalho publicou três Recomendações do W3C em 2020-07-16, editadas por Gregg Kellogg, Pierre-Antoine Champin e Dave Longley.[1][2][3] Em 2020-11-03, o W3C classificou formalmente o JSON-LD 1.0 como Recomendação substituída e orientou que novas implementações adotassem o JSON-LD 1.1. Os compromissos de licenciamento da Política de Patentes do W3C para a especificação 1.0 foram mantidos.[4]

| Especificação | Data de publicação | Escopo | Repositório |
| --- | --- | --- | --- |
| JSON-LD 1.1 | 2020-07-16 | Sintaxe de dados vinculados, contextos, palavras-chave, incorporação em HTML e mapeamento para RDF | `w3c/json-ld-syntax` |
| JSON-LD 1.1 Processing Algorithms and API (Algoritmos e API de processamento) | 2020-07-16 | Expansão, compactação, achatamento, conversão de RDF e API `JsonLdProcessor` | `w3c/json-ld-api` |
| JSON-LD 1.1 Framing (Enquadramento) | 2020-07-16 | Correspondência em grafos por consulta por exemplo e organização determinística em árvore | `w3c/json-ld-framing` |

As três especificações formam o conjunto oficial de Recomendações do JSON-LD 1.1, produzido pelo Grupo de Trabalho de JSON-LD do W3C.[1][2][3][10]

Em 2026-11-23, o Grupo de Trabalho de JSON-LD do W3C era responsável pela governança formal da especificação, com mandato até janeiro de 2028. O Grupo Comunitário de JSON-LD, aberto à participação, coordenava os rascunhos da comunidade, as reuniões de discussão e as listas de discussão por e-mail.[7] No repositório público `w3c/json-ld-syntax` do GitHub, o Grupo de Trabalho informa que os rascunhos do JSON-LD 1.1 têm seu conjunto de funcionalidades congelado. Os registros no repositório ficam restritos a relatos de erros, esclarecimentos sobre funcionalidades existentes e correções editoriais.[10]

Em 2026-11-23, o site json-ld.org hospedava a ferramenta on-line JSON-LD Playground para depurar e visualizar marcações, acompanhava a conformidade por meio de suítes oficiais de testes e de um relatório de implementação e listava bibliotecas compatíveis com JSON-LD 1.1 em JavaScript (`json-ld.js`, `jsonld-streaming-parser.js`, `jsonld-streaming-serializer.js`, `rdf-parse.js`), Python (`PyLD`, `RDFLib`, `TRLD`), Ruby (`JSON-LD for RDF.rb`), Go (`JSON-goLD`), Java (`Titanium`), C# (`dotNetRDF`), Erlang e Elixir (`JSON-LD.ex`) e Rust (`sophia`, `oxjsonld`), além de ferramentas de linha de comando (`jsonld-cli`, `ld-cli`). O site também listava implementações do JSON-LD 1.0 em PHP (`php-json-ld`, `JsonLD`), Java (`JSONLD-JAVA`) e C# (`json-ld.net`).[7] Os rascunhos da comunidade estendem o modelo de dados do JSON-LD a especificações relacionadas. Entre elas estão YAML-LD, voltada à escrita manual em YAML, e CBOR-LD, voltada à serialização binária compactada em aplicações com espaço limitado, como códigos QR, códigos de barras PDF417 e etiquetas NFC. Também há rascunhos sobre processamento em fluxo (Streaming) e JSON-LD-star.[7]

## Perguntas frequentes

### O que é JSON-LD?

JSON-LD (JSON for Linking Data) é uma Recomendação do W3C que define uma sintaxe leve, baseada em JSON, para serializar dados vinculados na Web. Todo documento JSON-LD é um JSON válido segundo a RFC 8259, com recursos adicionais como contextos, identificadores globais expressos como IRIs, tipos de dados, indicações de idioma e estruturas de grafos direcionados. [1][5][7]

### Para que servem @context, @id e @type no JSON-LD?

No JSON-LD, @context associa nomes curtos de propriedades JSON a IRIs completos, conferindo às chaves significados inequívocos entre documentos. A palavra-chave @id atribui um identificador global, expresso como IRI, a um objeto de nó. Já @type especifica o tipo de um objeto de nó ou o tipo de dado de um valor. [1][4][8]

### O que mudou do JSON-LD 1.0 para o JSON-LD 1.1?

Publicado em três Recomendações do W3C em 2020-07-16, o JSON-LD 1.1 substituiu a especificação JSON-LD 1.0 de 2014 e manteve a compatibilidade com documentos da versão 1.0, salvo nas exceções indicadas. A versão 1.1 adotou a RFC 8259 como referência para o JSON, padronizou o enquadramento (JSON-LD Framing) como Recomendação do W3C e acrescentou recursos como contextos com escopo, literais JSON, direção de base para cadeias de caracteres e modos adicionais de indexação. [1][2][3][4]

### É preciso conhecer RDF para usar JSON-LD?

As especificações do W3C indicam que é possível usar JSON-LD diretamente como JSON convencional sem conhecer RDF. JSON-LD também serve como sintaxe padrão de serialização do RDF, com conversão nos dois sentidos entre JSON-LD e grafos e conjuntos de dados RDF 1.1 para uso com ferramentas como SPARQL. [1][4][6]

### O que são as especificações de API de processamento e de enquadramento do JSON-LD?

A especificação JSON-LD 1.1 Processing Algorithms and API define a interface JsonLdProcessor e os algoritmos de expansão, compactação, achatamento e conversão de RDF. A especificação JSON-LD 1.1 Framing estende essa API para permitir consultas por exemplo e impor uma estrutura determinística de árvore aninhada a um grafo direcionado. [2][3]

### Como incorporar JSON-LD em páginas HTML para mecanismos de busca?

O JSON-LD pode ser inserido em um elemento script do HTML com o atributo type definido como application/ld+json, frequentemente no head do documento, usando vocabulários como Schema.org. A Pesquisa Google lê o JSON-LD que descreve conteúdo visível na própria página para identificar entidades e exibir resultados avançados. O Google oferece o Teste de pesquisa aprimorada para validar a marcação. [1][8][9]

## Frases citáveis

- O Grupo de Trabalho de RDF do W3C publicou o JSON-LD 1.0 como Recomendação do W3C em 2014-01-16. [4]
- O Grupo de Trabalho de JSON-LD do W3C publicou JSON-LD 1.1, JSON-LD 1.1 Processing Algorithms and API e JSON-LD 1.1 Framing como Recomendações do W3C em 2020-07-16. [1][2][3]
- Em 2020-11-03, o W3C classificou o JSON-LD 1.0 como Recomendação substituída pelo JSON-LD 1.1. [4]
- Todo documento JSON-LD 1.1 é um JSON válido segundo a RFC 8259 da IETF. Os nomes dos membros de cada objeto são únicos, e os arrays são tratados como desordenados por padrão. [1][5]
- A especificação RDF 1.1 Concepts and Abstract Syntax cita JSON-LD e Turtle como sintaxes de serialização para armazenar e trocar dados RDF. [6]
- A especificação JSON-LD 1.1 Framing permite que desenvolvedores façam consultas por exemplo e imponham uma estrutura de árvore determinística a um grafo JSON-LD. [3]
- O Schema.org oferece suporte a JSON-LD, Microdata e RDFa como formatos de marcação interpretados por Google, Microsoft, Yandex e Yahoo!. [9]
- Em 2026-11-23, o mandato do Grupo de Trabalho de JSON-LD do W3C se estendia até janeiro de 2028, e o repositório w3c/json-ld-syntax no GitHub indicava que o conjunto de funcionalidades dos rascunhos do JSON-LD 1.1 estava congelado. [7][10]

## Linha do tempo

- 2014-01-16: O Grupo de Trabalho de RDF do W3C publica JSON-LD 1.0 e JSON-LD 1.0 Processing Algorithms and API como Recomendações do W3C. [2][4]
- 2014-02-25: O Grupo de Trabalho de RDF do W3C publica RDF 1.1 Concepts and Abstract Syntax como Recomendação do W3C e cita JSON-LD como sintaxe de serialização de RDF. [6]
- 2017-12: A IETF publica a RFC 8259, que define o formato de intercâmbio de dados JSON adotado como referência pelo JSON-LD 1.1. [1][5]
- 2019-12-12: O Grupo de Trabalho de JSON-LD do W3C publica versões candidatas das especificações de sintaxe, algoritmos e API de processamento e enquadramento do JSON-LD 1.1. [1][2][3]
- 2020-07-16: O Grupo de Trabalho de JSON-LD do W3C publica JSON-LD 1.1, JSON-LD 1.1 Processing Algorithms and API e JSON-LD 1.1 Framing como Recomendações do W3C. [1][2][3]
- 2020-11-03: O W3C classifica o JSON-LD 1.0 como Recomendação substituída pelo JSON-LD 1.1. [4]

## Fontes

1. JSON-LD 1.1. World Wide Web Consortium (W3C). publicado 2020-07-16. https://www.w3.org/TR/json-ld11/ (verificado 2026-11-23; tier 1: government or public registry)
2. JSON-LD 1.1 Processing Algorithms and API. World Wide Web Consortium (W3C). publicado 2020-07-16. https://www.w3.org/TR/json-ld11-api/ (verificado 2026-11-23; tier 1: government or public registry)
3. JSON-LD 1.1 Framing. World Wide Web Consortium (W3C). publicado 2020-07-16. https://www.w3.org/TR/json-ld11-framing/ (verificado 2026-11-23; tier 1: government or public registry)
4. JSON-LD 1.0. World Wide Web Consortium (W3C). publicado 2014-01-16. https://www.w3.org/TR/2014/REC-json-ld-20140116/ (verificado 2026-11-23; tier 1: government or public registry)
5. RFC 8259: The JavaScript Object Notation (JSON) Data Interchange Format. Internet Engineering Task Force (IETF). publicado 2017-12. https://www.rfc-editor.org/rfc/rfc8259.txt (verificado 2026-11-23; tier 1: government or public registry)
6. RDF 1.1 Concepts and Abstract Syntax. World Wide Web Consortium (W3C). publicado 2014-02-25. https://www.w3.org/TR/rdf11-concepts/ (verificado 2026-11-23; tier 1: government or public registry)
7. JSON-LD - JSON for Linked Data. JSON-LD Community Group. https://json-ld.org/ (verificado 2026-11-23; tier 3: official site)
8. Intro to How Structured Data Markup Works | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data (verificado 2026-11-23; tier 3: official site)
9. Getting Started - schema.org. Schema.org. https://schema.org/docs/gs.html (verificado 2026-11-23; tier 3: official site)
10. GitHub - w3c/json-ld-syntax: JSON-LD 1.1 Specification · GitHub. W3C (GitHub). https://github.com/w3c/json-ld-syntax (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "JSON-LD." Versão ef5b8f25, 2026-11-23. https://mimirwiki.com/pt/wiki/json-ld
