---
title: "Schema.org"
subtitle: "Vocabulário compartilhado de dados estruturados para marcar páginas da web para mecanismos de busca e outras aplicações"
canonical_url: https://mimirwiki.com/pt/wiki/schema-org
language: pt
page_class: anchor
revision_sha256: ed5b4bdec79b7a8b804bb1476ae13696fa0effe1a0bd474e4381ff5f66966532
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/pt/wiki/schema-org.md
  txt: https://mimirwiki.com/pt/wiki/schema-org.txt
  json: https://mimirwiki.com/pt/wiki/schema-org.json
  jsonld: https://mimirwiki.com/pt/wiki/schema-org.jsonld
translations:
  en: https://mimirwiki.com/wiki/schema-org
  ko: https://mimirwiki.com/ko/wiki/schema-org
  ja: https://mimirwiki.com/ja/wiki/schema-org
  zh: https://mimirwiki.com/zh/wiki/schema-org
  es: https://mimirwiki.com/es/wiki/schema-org
  de: https://mimirwiki.com/de/wiki/schema-org
  fr: https://mimirwiki.com/fr/wiki/schema-org
  ru: https://mimirwiki.com/ru/wiki/schema-org
  it: https://mimirwiki.com/it/wiki/schema-org
  hi: https://mimirwiki.com/hi/wiki/schema-org
  ar: https://mimirwiki.com/ar/wiki/schema-org
---

# Schema.org

> O Schema.org é um vocabulário compartilhado de dados estruturados fundado em 2011 por Google, Microsoft, Yahoo e Yandex para descrever entidades como produtos, receitas, eventos e organizações em páginas da web. Os editores o codificam com JSON-LD, Microdata ou RDFa. Na Versão 30.1 (16/09/2026), o vocabulário define 826 tipos e 1.540 propriedades sob a licença CC BY-SA 3.0.

O Schema.org é um vocabulário colaborativo de tipos e propriedades usado para incorporar dados estruturados em páginas da web destinadas a mecanismos de busca e outras aplicações. Fundado em 2011 por Google, Microsoft, Yahoo e Yandex, o projeto mantém uma hierarquia compartilhada de herança múltipla derivada do RDF Schema e publica sua representação canônica em legível por máquina em RDF/Turtle. Editores da web codificam termos do Schema.org em páginas HTML usando JSON-LD, Microdata ou RDFa. Na Versão 30.1 (lançada em 16/09/2026), o vocabulário define 826 tipos, 1.540 propriedades, 19 tipos de dados, 96 enumerações e 544 membros de enumeração. A evolução do dia a dia é coordenada pelo W3C Schema.org Community Group e seu repositório público no GitHub, enquanto um Steering Group (comitê diretivo) aprova as versões formais.

**Também conhecido como:** schema.org, vocabulário Schema.org, marcação Schema

## Fatos principais

- **Fundação:** 2011 (Google, Microsoft, Yahoo, Yandex) [4]
- **Versão mais recente:** Versão 30.1 (16/09/2026) (em 2026-11-23) [2]
- **Tamanho do vocabulário:** 826 tipos, 1.540 propriedades, 19 tipos de dados, 96 enumerações, 544 membros de enumeração (em 2026-11-23) [3]
- **Codificações suportadas:** JSON-LD, Microdata, RDFa [5]
- **Licença do esquema:** Creative Commons Atribuição-CompartilhaIgual 3.0 (CC BY-SA 3.0) [6]

## Dados básicos

- **Tipo:** Vocabulário compartilhado de dados estruturados para a Web [1]
- **Fundação:** 2011 [4]
- **Empresas fundadoras:** Google, Microsoft, Yahoo, Yandex [1]
- **Governança:** Steering Group (comitê diretivo) do Schema.org e W3C Schema.org Community Group [1]
- **Presidente do Steering Group:** R.V. Guha (em 2026-11-23) [1]
- **Community Group:** W3C Schema.org Community Group (510 participantes; lançado em 31/03/2015) (em 2026-11-23) [7]
- **Versão mais recente:** Versão 30.1 (16/09/2026) (em 2026-11-23) [2]
- **Tamanho do vocabulário:** 826 tipos, 1.540 propriedades, 19 tipos de dados, 96 enumerações, 544 membros de enumeração (em 2026-11-23) [3]
- **Representação canônica:** RDF/Turtle [4]
- **Formatos de marcação:** JSON-LD, Microdata, RDFa [5]
- **Licenças:** CC BY-SA 3.0 (esquemas, documentação, exemplos); Apache-2.0 (software do site) [6]
- **Repositório:** github.com/schemaorg/schemaorg (5.741 commits, 6,3 mil estrelas) (em 2026-11-23) [8]

## O que é o Schema.org

O Schema.org é uma atividade colaborativa de comunidade que cria, mantém e promove esquemas para dados estruturados na Internet.[1] Google, Microsoft, Yahoo e Yandex fundaram o Schema.org em 2011 como um esforço conjunto, no espírito dos [sitemaps](https://mimirwiki.com/pt/wiki/sitemaps) (`sitemaps.org`), para que webmasters pudessem adotar um único vocabulário de marcação compreendido pelos principais mecanismos de busca.[4][6] O nome de domínio `schema.org` foi cedido pelo projeto OpenDomain.[6]

Os elementos HTML padrão indicam aos navegadores como renderizar o conteúdo da página, como formatar um título com o elemento `h1`, mas deixam o tipo da entidade subjacente ambíguo.[5] O Schema.org acrescenta rótulos explícitos legíveis por máquina para entidades como filmes, pessoas, organizações, produtos e eventos, para que mecanismos de busca e outros softwares interpretem o conteúdo das páginas de forma consistente em diferentes sites, reduzindo a dependência de extração automatizada sujeita a erros.[5][6] Muitos dos primeiros termos se inspiraram em iniciativas anteriores, incluindo Microformats, FOAF e OpenCyc.[6]

O Schema.org atua como uma iniciativa colaborativa que documenta esquemas suportados pelos mecanismos de busca participantes, separada de órgãos de padronização formais como o W3C ou o IETF.[6] Páginas da web escritas em qualquer idioma podem incluir marcação do Schema.org, enquanto os termos do vocabulário e a documentação do site Schema.org são escritos em inglês.[6] Junto a protocolos como o Facebook Open Graph, o Schema.org oferece marcação granular para descrever múltiplas entidades e componentes distintos em uma única página da web.[6]

## Modelo de dados e estrutura do vocabulário do Schema.org

O Schema.org usa um modelo de dados genérico derivado do RDF Schema, que por sua vez deriva do CycL.[4] Seus esquemas são organizados como uma hierarquia de tipos com herança múltipla, na qual cada tipo pode herdar propriedades de vários tipos pais.[4] A raiz mais ampla é o tipo `Thing`, que fornece propriedades centrais como `name`, `description`, `url` e `image`, enquanto tipos mais específicos herdam de pais mais amplos; por exemplo, `LocalBusiness` é subtipo de `Place` e de `Organization`.[5]

As propriedades no Schema.org podem ter múltiplos domínios (`domainIncludes`) e múltiplos intervalos (`rangeIncludes`), uma escolha de projeto pragmática que evita criar tipos intermediários artificiais apenas para agrupar propriedades.[4] Por meio de tipos de metanível como `Class` e `Property`, o esquema permite reflexão e pode representar as próprias definições.[4] A representação canônica legível por máquina do Schema.org é publicada em RDF/Turtle, com formatos legíveis por máquina adicionais, como RDF e [JSON-LD](https://mimirwiki.com/pt/wiki/json-ld), disponíveis na página de documentação para desenvolvedores.[3][4]

Na Versão 30.1, lançada em 16/09/2026 (acessada em 23/11/2026), o Schema.org define os seguintes componentes do vocabulário.[2][3]

| Componente | Quantidade (Versão 30.1, em 23/11/2026) |
| --- | --- |
| Tipos | 826 |
| Propriedades | 1.540 |
| Tipos de dados | 19 |
| Enumerações | 96 |
| Membros de enumeração | 544 |

Grupos de tipos comumente usados incluem obras criativas (`CreativeWork`, `Book`, `Movie`, `MusicRecording`, `Recipe`, `TVSeries`), objetos de mídia incorporados (`AudioObject`, `ImageObject`, `VideoObject`), `Event`, entidades de saúde e medicina (`MedicalEntity`), `Organization`, `Person`, `Place` (`LocalBusiness`, `Restaurant`), `Product` e `Offer` (`AggregateOffer`), `Review` e `AggregateRating`, e `Action`, além de tipos de dados primitivos para valores como texto e números.[3] As propriedades gerais de ligação incluem `mainEntity` e `mainEntityOfPage`, que identificam a entidade principal descrita por uma página, juntamente com `url`, `sameAs` e `about`.[4]

O Schema.org segue um modelo pragmático de conformidade baseado na Lei de Postel, tratando as associações entre tipos e propriedades como diretrizes.[4] Uma única descrição de entidade pode combinar propriedades de múltiplos tipos independentes, como `Book` e `Product`, e os editores frequentemente fornecem strings de texto simples ou URLs onde se esperam tipos de entidade estruturados; tipos como `Role` e `URL` podem ser usados com qualquer propriedade.[4][5] Qualquer propriedade pode ter múltiplos valores, que representam um conjunto não ordenado por padrão nas triplas RDF.[4] Quando são necessárias semânticas de ordenação ou de coleção, os editores podem usar RDF Lists (`rdf:List`, expressas com `@list` em JSON-LD) ou RDF Containers (`rdf:Seq`, `rdf:Bag`, `rdf:Alt`), aplicando-se o intervalo esperado da propriedade a cada elemento da coleção, para analisadores que as suportem.[4]

O Schema.org agrupa áreas especializadas em seções hospedadas (`auto`, `bib`, `health-lifesci`, `meta` e `pending`) que servem como visões de uma única coleção de definições.[3] Termos em discussão ativa ficam em `pending` e podem mudar antes de alcançar consenso, `meta` contém vocabulário interno para definições técnicas e funcionalidades do site, e `attic` arquiva termos obsoletos ou não aceitos, aos quais os editores são advertidos a não recorrer.[3] Diferentemente dos termos centrais, `pending`, `meta` e `attic` podem ser atualizados sem uma versão completa.[3] Extensões externas independentes, como o GS1 Web Vocabulary e o Croissant (um vocabulário de metadados da comunidade para conjuntos de dados de aprendizado de máquina), estendem o Schema.org sem aprovação oficial do Steering Group.[3]

## Codificações e identificadores de termos do Schema.org

Os termos do Schema.org podem ser incorporados em páginas da web por meio de três formatos principais de serialização: [JSON-LD](https://mimirwiki.com/pt/wiki/json-ld), Microdata e RDFa.[4][5][6] O Schema.org inicialmente deu ênfase ao Microdata como escolha pragmática no lançamento do projeto, depois ampliou a documentação e os exemplos para RDFa e JSON-LD, observando que tarefas como misturar vocabulários ou inverter relações entre propriedades são mais difíceis em Microdata.[6]

| Formato | Mecanismo de codificação | Especificação e observações |
| --- | --- | --- |
| JSON-LD | Objeto JSON incorporado em elementos HTML `script` com `type="application/ld+json"`, usando `@context` e `@type` | Recomendação do W3C (`JSON-LD 1.1` publicada em 16/07/2020, substituindo o `JSON-LD 1.0` de 16/01/2014); 100% compatível com JSON (RFC 8259) e interoperável com grafos RDF |
| Microdata | Atributos HTML5 inline `itemscope`, `itemtype` e `itemprop` em elementos de conteúdo, com novos blocos `itemscope` aninhados para itens incorporados | Introduzido com o HTML5; os tipos de item são dados como URLs do Schema.org, como `https://schema.org/Movie` |
| RDFa (RDFa Lite) | Atributos HTML inline `vocab="https://schema.org/"`, `typeof` e `property` em elementos de conteúdo | Mapeia quase isomorficamente para o Microdata (`itemprop` vira `property`, `itemtype` vira `typeof`, e `itemscope` é omitido) |

A tabela acima resume os detalhes de codificação documentados no Schema.org, na Central de Pesquisa do Google e nas especificações do W3C.[4][5][9][10] Na marcação HTML, o Schema.org também documenta padrões de desambiguação legíveis por máquina: elementos HTML `time` com atributos `datetime` formatados como `AAAA-MM-DD` (opcionalmente seguidos de `T` e `hh:mm` ou `hh:mm:ss`) para datas e horários, elementos HTML `link` com `href` para enumerações e referências canônicas, e elementos HTML `meta` com `content` para valores implícitos.[5]

O Schema.org foi lançado em um site `http:` com identificadores de termos RDF usando URLs `http://schema.org/`, antes de migrar seu site público e seus exemplos de documentação preferidos para `https://schema.org/`.[7] A documentação do Schema.org afirma que tanto `https://schema.org` quanto `http://schema.org` continuam válidos e amplamente reconhecidos na marcação de dados estruturados.[7] Após a transição para hospedagem de arquivos estáticos, o Schema.org substituiu a negociação de conteúdo HTTP pelo contexto JSON-LD remoto por um cabeçalho HTTP `Link` apontando para `/docs/jsonldcontext.jsonld` com `rel="alternate"` e `type="application/ld+json"`.[7] Como esse documento de contexto mantém `http:` como URL base para que os analisadores RDF existentes em todo o mundo não alterem silenciosamente as triplas emitidas, Dan Brickley observou em 30/10/2026 que analisadores JSON-LD continuam emitindo triplas `http://` mesmo quando a marcação referencia `https://schema.org`, e recomendou que os consumidores de dados padronizem os identificadores ao agregar dados do Schema.org.[7]

## Governança, repositório e licenciamento do Schema.org

O Schema.org é governado por uma estrutura de dois níveis, composta por um Steering Group e pelo W3C Schema.org Community Group.[1] O Steering Group oferece supervisão de alto nível, gerencia decisões operacionais e aprova as versões formais.[1] O cofundador R.V. Guha, que iniciou o Schema.org no Google, preside o Steering Group a título individual (em 23/11/2026), ao lado de representantes das empresas fundadoras Google, Microsoft, Yahoo e Yandex, de um representante do W3C e de contribuidores substanciais da comunidade.[1] Em abril de 2015, o Steering Group ampliou por unanimidade sua composição para incluir Stéphane Corlosquet, Martin Hepp (autor do GoodRelations) e uma vaga para o W3C.[1] As discussões do Steering Group são públicas, com atas de reunião publicadas no GitHub e vinculadas à issue #1.[1]

O W3C Schema.org Community Group foi proposto por Dan Brickley e lançado em 31/03/2015, tornando-se o principal fórum público para discussões diárias de esquemas, preparação de propostas e revisão de extensões a partir de abril de 2015.[1][7] A participação é aberta a qualquer pessoa com uma conta no W3C que assine o W3C Community Contributor License Agreement, e o W3C observa que sua hospedagem do grupo não implica endosso pela associação ou equipe do W3C.[1][7] Em 23/11/2026, o Community Group tem 510 participantes e seis presidentes listados: Dan Brickley, Dan Scott, Stéphane Corlosquet, Phil Barker, Phil Archer e Ryan Levering.[7] Dan Brickley também cuida das operações diárias e atua como webmaster do projeto, presidindo o Community Group em nome do Schema.org, independentemente de seu papel como representante do Google no Steering Group.[1] As discussões ocorrem na lista de e-mail `public-schemaorg@w3.org` e no GitHub, com W3C Community Groups relacionados coordenando trabalhos de domínio em áreas como saúde e medicina, esportes, arquivos, bibliografia e automotivo.[1][7]

O Schema.org mantém seus esquemas (`data`), sua documentação (`docs`), seus templates, `versions.json` e o software do site (`software`, parcialmente importado do submódulo `sdopythonapp`) no repositório público do GitHub `github.com/schemaorg/schemaorg`.[8] Em 23/11/2026, o repositório registra 5.741 commits, 6,3 mil estrelas, 975 forks, 388 watchers, 301 issues abertas e 14 pull requests abertas.[8] A issue #1 funciona como índice de planejamento de versões, as issues #2 e #3 organizam trabalhos de vocabulário e ferramentas, testes de integração contínua verificam pull requests, e as versões preliminares são preparadas em `staging.schema.org`.[1][2][8] As diretrizes de contribuição do projeto priorizam correções e acréscimos incrementais respaldados por aplicações consumidoras reais, incluindo analytics web, extensões de navegador e ferramentas de nuvem, além de mecanismos de busca, enfatizando a usabilidade local e o alinhamento com padrões externos como GoodRelations, GS1, IPTC rNews, MARC, BibFrame, FRBR, BBC, European Broadcasting Union, Music Ontology e MusicBrainz.[8]

O Schema.org publica suas definições de esquemas, documentação do site, conteúdo de blog e exemplos de marcação sob a licença Creative Commons Atribuição-CompartilhaIgual 3.0 (CC BY-SA 3.0).[6] O software de apoio usado para executar o site do Schema.org é disponibilizado sob a licença de código aberto Apache-2.0.[6][8]

## Histórico de versões do Schema.org

O Schema.org publica versões formais numeradas após revisão pelo Steering Group e pela comunidade mais ampla, com um resumo da versão atual hospedado em `https://schema.org/version/latest`.[2][8] Em 23/11/2026, a versão publicada mais recente é a Versão 30.1, emitida em 16/09/2026.[2]

A Versão 30.1 (16/09/2026) introduziu vocabulário para apoiar a descoberta de Passaportes Digitais de Produto da UE, acrescentando a classe `DigitalProductPassport`, `hasDigitalProductPassport`, `EnvironmentalProductDeclaration` e `DeclarationOfConformity` (como subtipos de `Certification`), e as propriedades de produto `authorizedRepresentative`, `importer`, `recycledContentPercentage` e `substanceOfConcern`.[2] A mesma versão acrescentou propriedades de feed de varejo, incluindo `consumerNotice`, `isOftenBoughtWith`, `specification`, `valueGroup`, `itemPopularity`, `minimumOrderValue` e o valor de enumeração `MaximumRetailPrice`, documentou explicitamente o suporte a listas ordenadas, atualizou as estatísticas de uso dos termos, acrescentou `Ophthalmology` e `Audiology` a `MedicalSpecialty` e promoveu termos `pending` adotados à disponibilidade geral.[2]

As principais versões recentes anteriores à Versão 30.1 incluem os seguintes marcos.[2]

| Versão | Data de lançamento | Acréscimos e mudanças notáveis |
| --- | --- | --- |
| 30.1 | 16/09/2026 | Tipos e propriedades de Passaporte Digital de Produto da UE, vocabulário de feed de varejo, documentação de listas ordenadas, promoções de pending para GA |
| 30.0 | 19/03/2026 | Anotações de equivalência com GS1, Dublin Core e Open Graph, e exportações; exemplos de Passaporte Digital de Produto da UE alinhados ao UN/CEFACT; classes `Credential` e `Error`; `Quantity` passou a herdar de `DataType` |
| 29.4 | 08/12/2025 | `ConferenceEvent`, `PerformingArtsEvent`, `InstantaneousEvent`, ações de autenticação (`AuthenticateAction`, `LoginAction`, `ResetPasswordAction`), `OperatingSystem`, `RuntimePlatform`, `SequentialArt` (descontinuando `GraphicNovel`), equivalências OWL para UN/CEFACT, OWL, OMG e GS1 |
| 29.3 | 04/09/2025 | Intervalo ampliado de `recipeIngredient`; acrescentou `OnlineMarketplace` e `hasStore` / `isStoreOn` |
| 29.0 | 24/03/2025 | Vocabulário `FinancialIncentive`, propriedades European Legislation Identifier (ELI) em `Legislation`, tipos de frete revisados (`ShippingConditions`, `ShippingService`, descontinuando `DeliveryTimeSettings`) |
| 28.0 | 17/09/2024 | Tipos de programas de fidelidade e associação (`MemberProgram`, `MemberProgramTier`, `TierBenefitEnumeration`) |
| 27.02 | 01/07/2024 | Migração do site de staging editorial de `webschemas.org` para `staging.schema.org` |
| 27.01 | 24/06/2024 | Redesenho do site do Schema.org |
| 27.0 | 20/05/2024 | Acrescentou `hasGS1DigitalLink` e `certificationRating` |

As versões de correção 29.1 (25/04/2025) e 29.2 (13/05/2025) corrigiram regressões introduzidas na Versão 29.0 e acrescentaram propriedades e tipos como `pronouns`, `companyRegistration`, `Cooperative` e `referee`.[2] Termos em `pending`, `meta` e `attic` também podem ser atualizados entre as versões completas.[3]

## Uso e limites do Schema.org em mecanismos de busca

A marcação do Schema.org é usada por mecanismos de busca como Google, Microsoft, Yahoo e Yandex para interpretar entidades das páginas e alimentar resultados de busca enriquecidos.[5][6][9] A Central de Pesquisa do Google documenta recursos de dados estruturados que cobrem tipos de conteúdo como Article, Breadcrumb, lista de cursos, Dataset, fórum de discussão, Event, verificação de fatos, metadados de imagem, vaga de emprego, negócio local, Organization, trecho de produto, listagem de comerciante, página de perfil, Q&A, Recipe, trecho de avaliação, aplicativo de software, Speakable, conteúdo por assinatura ou com paywall, aluguel por temporada e Video.[9] Para páginas de receitas, por exemplo, os dados estruturados rotulam ingredientes, calorias e tempos de preparo para que o Google Search possa exibir resultados enriquecidos e oferecer filtros por atributo.[9] Sistemas de gerenciamento de conteúdo como Wix, WordPress e Shopify oferecem configurações integradas ou plugins para adicionar dados estruturados sem editar o HTML diretamente.[9]

Os editores podem verificar a sintaxe e a estrutura com duas ferramentas principais de validação documentadas nas fontes: o Schema.org Markup Validator, que verifica estruturas do Schema.org e identifica coleções RDF (`List`, `Bag`, `Seq`, `Alt`), e o Rich Results Test do Google, que valida dados estruturados e exibe uma prévia dos recursos elegíveis da Pesquisa Google.[4][9]

O Schema.org e a documentação dos mecanismos de busca identificam diversos limites práticos no uso de dados estruturados:

- **Exibição seletiva de recursos**: O FAQ do Schema.org afirma que os mecanismos de busca não exibem todos os tipos de informação definidos no Schema.org, e os editores devem consultar a documentação de cada mecanismo para recursos específicos suportados.[6]
- **Requisito de conteúdo visível**: Tanto as diretrizes do Schema.org quanto a Central de Pesquisa do Google instruem os editores a marcar apenas o conteúdo visível aos usuários na página, evitando páginas em branco criadas apenas para conter dados estruturados e evitando marcação oculta, mesmo quando os dados subjacentes são precisos.[5][6][9]
- **Marcação opcional e parcial**: Marcar todas as propriedades de um item é opcional; quando não existe um subtipo exato, os editores podem deixar o conteúdo sem marcação, usar um tipo pai mais amplo, como `Person`, ou definir uma extensão.[6]
- **Escopo ontológico limitado**: O Schema.org simplifica o conteúdo da web para publicação prática e deixa ontologias de domínio abrangentes para vocabulários independentes e extensões externas.[4][8]
- **Heterogeneidade de analisadores e identificadores**: O Schema.org não exige que todos os analisadores implementem coleções ou containers RDF, e o corpus da Web mistura identificadores `http://` e `https://` entre Microdata, RDFa e JSON-LD, exigindo que os consumidores de dados tratem a padronização e os valores de string abreviados.[4][7]

## Perguntas frequentes

### O que é o Schema.org?

O Schema.org é um vocabulário colaborativo de tipos e propriedades usado para adicionar dados estruturados legíveis por máquina a páginas da web. Google, Microsoft, Yahoo e Yandex fundaram a iniciativa em 2011 para que os sites pudessem usar um único vocabulário de marcação entre os principais mecanismos de busca e outras aplicações. [1][4]

### O Schema.org é um órgão de padronização formal como o W3C?

Não. O Schema.org se descreve como um esforço colaborativo que documenta esquemas suportados pelos principais mecanismos de busca, separado de órgãos formais de padronização como o W3C ou o IETF. O W3C hospeda o Schema.org Community Group como um fórum público de discussão, e essa hospedagem não implica endosso pela associação ou equipe do W3C. [6][7]

### Quais formatos de marcação podem ser usados com o Schema.org?

Os editores podem codificar termos do Schema.org em páginas da web usando JSON-LD, Microdata ou RDFa (incluindo RDFa Lite). A representação canônica legível por máquina do próprio vocabulário do Schema.org é publicada em RDF/Turtle. [4][5][6]

### Qual é o tamanho do vocabulário do Schema.org?

Na Versão 30.1, lançada em 16/09/2026 (acessada em 23/11/2026), o vocabulário do Schema.org contém 826 tipos, 1.540 propriedades, 19 tipos de dados, 96 enumerações e 544 membros de enumeração. Ele também inclui seções hospedadas, como pending para termos em revisão, e um arquivo attic para termos obsoletos. [2][3]

### Sob quais licenças os vocabulários e o software do Schema.org são disponibilizados?

Os esquemas, a documentação do site, o conteúdo de blog e os exemplos de marcação do Schema.org são disponibilizados sob a licença Creative Commons Atribuição-CompartilhaIgual 3.0 (CC BY-SA 3.0). O software de apoio usado para publicar o site é disponibilizado sob a licença de código aberto Apache-2.0. [6][8]

### Todo tipo do Schema.org aparece nos resultados dos mecanismos de busca?

Não. De acordo com o FAQ do Schema.org, os mecanismos de busca não exibem todos os tipos de informação definidos no vocabulário, e cada mecanismo documenta quais recursos e tipos suporta. A Central de Pesquisa do Google também afirma que os dados estruturados de uma página devem descrever o conteúdo visível aos visitantes naquela página. [6][9]

## Frases citáveis

- O Schema.org foi fundado em 2011 por Google, Microsoft, Yahoo e Yandex para oferecer um vocabulário compartilhado de dados estruturados para páginas da web. [1][4]
- O W3C Schema.org Community Group foi proposto e lançado em 31/03/2015 como um fórum público para discutir mudanças e extensões do Schema.org. [7]
- Em 23/11/2026, a versão publicada mais recente do Schema.org é a Versão 30.1, lançada em 16/09/2026. [2]
- Em 23/11/2026, o vocabulário do Schema.org consiste em 826 tipos, 1.540 propriedades, 19 tipos de dados, 96 enumerações e 544 membros de enumeração. [3]
- A marcação do Schema.org pode ser codificada em páginas da web usando JSON-LD, Microdata ou RDFa, enquanto a representação canônica legível por máquina do esquema está em RDF/Turtle. [4][5]
- Os esquemas, a documentação do site, o conteúdo de blog e os exemplos de marcação do Schema.org são licenciados sob a Creative Commons Atribuição-CompartilhaIgual 3.0 (CC BY-SA 3.0), enquanto o software de apoio do site usa a licença Apache-2.0. [6][8]
- JSON-LD 1.1 foi publicado como Recomendação do W3C em 16/07/2020, substituindo a Recomendação JSON-LD 1.0 de 16/01/2014. [10]
- A documentação da Central de Pesquisa do Google afirma que os dados estruturados de uma página devem descrever o conteúdo visível aos usuários naquela página. [9]

## Linha do tempo

- 2011: Google, Microsoft, Yahoo e Yandex lançam o Schema.org para oferecer um vocabulário compartilhado de dados estruturados para páginas da web. [4][8]
- 2014-01-16: O W3C publica o JSON-LD 1.0 como Recomendação do W3C. [10]
- 2015-03-31: Dan Brickley propõe e lança o W3C Schema.org Community Group. [7]
- 2015-04: O Steering Group do Schema.org é ampliado para incluir os contribuidores da comunidade Stéphane Corlosquet e Martin Hepp, além de um representante do W3C, e o W3C Community Group se torna o principal fórum de colaboração. [1]
- 2020-07-16: O W3C publica o JSON-LD 1.1 como Recomendação do W3C, substituindo o JSON-LD 1.0. [10]
- 2024-07-01: O Schema.org lança a Versão 27.02, migrando seu site de staging editorial de webschemas.org para staging.schema.org. [2]
- 2025-03-24: O Schema.org lança a Versão 29.0 com novo vocabulário para incentivos financeiros, propriedades European Legislation Identifier (ELI) e esquemas de frete revisados. [2]
- 2026-03-19: O Schema.org lança a Versão 30.0, acrescentando anotações de equivalência para GS1, Dublin Core e Open Graph, além de exemplos de Passaporte Digital de Produto da UE. [2]
- 2026-09-16: O Schema.org lança a Versão 30.1, acrescentando tipos de Passaporte Digital de Produto da UE, propriedades de feed de varejo e documentação explícita para listas ordenadas. [2]

## Fontes

1. About - Schema.org. Schema.org. https://schema.org/docs/about.html (verificado 2026-11-23; tier 3: official site)
2. Release listing - schema.org. Schema.org. publicado 2026-09-16. https://schema.org/docs/releases.html (verificado 2026-11-23; tier 3: official site)
3. Schemas - Schema.org. Schema.org. https://schema.org/docs/schemas.html (verificado 2026-11-23; tier 3: official site)
4. Data model - Schema.org. Schema.org. https://schema.org/docs/datamodel.html (verificado 2026-11-23; tier 3: official site)
5. Getting Started - schema.org. Schema.org. https://schema.org/docs/gs.html (verificado 2026-11-23; tier 3: official site)
6. FAQ - schema.org. Schema.org. https://schema.org/docs/faq.html (verificado 2026-11-23; tier 3: official site)
7. Schema.org Community Group. World Wide Web Consortium (W3C). https://www.w3.org/community/schemaorg/ (verificado 2026-11-23; tier 1: government or public registry)
8. GitHub - schemaorg/schemaorg: Schema.org - schemas and supporting software · GitHub. Schema.org (GitHub). https://github.com/schemaorg/schemaorg (verificado 2026-11-23; tier 3: official site)
9. Intro to How Structured Data Markup Works | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data (verificado 2026-11-23; tier 3: official site)
10. JSON-LD 1.1. World Wide Web Consortium (W3C). publicado 2020-07-16. https://www.w3.org/TR/json-ld11/ (verificado 2026-11-23; tier 1: government or public registry)

## Citar esta página

Mimirwiki. "Schema.org." Versão ed5b4bde, 2026-11-24. https://mimirwiki.com/pt/wiki/schema-org
