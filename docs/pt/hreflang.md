---
title: "hreflang"
subtitle: "Atributo HTML e parâmetro de link que especifica o idioma e a região de destino dos recursos web vinculados"
canonical_url: https://mimirwiki.com/pt/wiki/hreflang
language: pt
page_class: anchor
revision_sha256: 647c5e25d3edd3df2df7da5cc70b6c741db6ad56ca20b08ab546f56b795dab2a
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/pt/wiki/hreflang.md
  txt: https://mimirwiki.com/pt/wiki/hreflang.txt
  json: https://mimirwiki.com/pt/wiki/hreflang.json
  jsonld: https://mimirwiki.com/pt/wiki/hreflang.jsonld
translations:
  en: https://mimirwiki.com/wiki/hreflang
  ko: https://mimirwiki.com/ko/wiki/hreflang
  ja: https://mimirwiki.com/ja/wiki/hreflang
  zh: https://mimirwiki.com/zh/wiki/hreflang
  es: https://mimirwiki.com/es/wiki/hreflang
  de: https://mimirwiki.com/de/wiki/hreflang
  fr: https://mimirwiki.com/fr/wiki/hreflang
  ru: https://mimirwiki.com/ru/wiki/hreflang
  it: https://mimirwiki.com/it/wiki/hreflang
  hi: https://mimirwiki.com/hi/wiki/hreflang
  ar: https://mimirwiki.com/ar/wiki/hreflang
---

# hreflang

> hreflang é um atributo HTML e um parâmetro de link que identifica o idioma e, opcionalmente, a região de um recurso vinculado, usando etiquetas BCP 47 do RFC 5646. Os sites publicam anotações hreflang em elementos HTML link, cabeçalhos HTTP Link ou sitemaps XML para que a Pesquisa Google encaminhe os usuários à versão localizada correspondente.

hreflang é um atributo HTML e um parâmetro de anotação de links que indica o idioma humano e, opcionalmente, a região de destino de um recurso web vinculado. Definido como atributo refletido no HTML Living Standard do WHATWG e usado com as etiquetas de idioma BCP 47 especificadas no RFC 5646 da IETF, hreflang não aciona nenhum comportamento nativo do navegador em elementos de âncora e serve como metadado para processadores externos de links. Na Pesquisa Google, os sites publicam anotações hreflang com a relação de link alternate por meio de elementos HTML link, cabeçalhos HTTP Link definidos no RFC 8288 ou sitemaps XML para conectar versões localizadas de uma página. O Google exige links recíprocos entre as variantes listadas e oferece suporte ao valor x-default para páginas padrão quando não há correspondência com nenhum idioma ou região listado.

**Também conhecido como:** atributo hreflang, tag hreflang, anotação hreflang, rel=alternate hreflang

## Fatos principais

- **Especificação HTML:** HTML Living Standard do WHATWG (atualizado em 2026-11-22) (em 2026-11-23) [1]
- **Padrão de etiquetas de idioma:** BCP 47 / RFC 5646 da IETF (setembro de 2009) [2]
- **Registro de subetiquetas:** Registro de Subetiquetas de Idioma da IANA (data do arquivo: 2026-11-18) (em 2026-11-23) [4]
- **Especificação do cabeçalho HTTP:** RFC 8288 da IETF (Web Linking, outubro de 2017) [3]
- **Métodos aceitos pelo Google:** Elementos HTML link, cabeçalhos HTTP Link e sitemaps XML (em 2026-11-23) [6]

## Dados básicos

- **Tipo:** Atributo HTML que indica o idioma humano do recurso identificado pelo URL vinculado [9]
- **Especificação HTML:** HTML Living Standard do WHATWG, seção 4.6 (atualizado em 2026-11-22) (em 2026-11-23) [1]
- **API do DOM:** HyperlinkElementUtils.hreflang (DOMString refletida) [1]
- **Sintaxe das etiquetas de idioma:** BCP 47 da IETF (RFC 5646, setembro de 2009, que substitui o RFC 4646) [2]
- **Registro de subetiquetas:** Registro de Subetiquetas de Idioma da IANA (data do arquivo: 2026-11-18) (em 2026-11-23) [4]
- **Especificação do cabeçalho HTTP:** RFC 8288 da IETF (Web Linking, outubro de 2017, que substitui o RFC 5988) [3]
- **Disponibilidade do elemento HTML link:** Elemento HTML link amplamente disponível nos navegadores desde julho de 2015 [8]
- **Métodos aceitos pelo Google:** Elementos HTML link, cabeçalhos HTTP Link e sitemaps XML (em 2026-11-23) [6]
- **Valor para a página padrão:** x-default (anunciado no Blog da Central da Pesquisa Google em abril de 2013) [10]
- **Regra de confirmação:** A Pesquisa Google exige links autorreferenciais e bidirecionais (em 2026-11-23) [6]

## O que é hreflang

hreflang é um atributo HTML e um parâmetro de anotação de links que indica o idioma humano e, opcionalmente, a região de destino de um recurso web vinculado.[6][9] Em HTML, os links são conexões conceituais entre dois recursos, criadas pelos elementos `a`, `area`, `form` e `link` e agrupadas em links para recursos externos, hiperlinks e links para recursos internos.[1]

Na seção 4.6.3 do HTML Living Standard do WHATWG, cuja última atualização foi em 2026-11-22, `hreflang` é definido como um atributo refletido do tipo `DOMString` no mixin de interface `HyperlinkElementUtils`.[1] A MDN Web Docs documenta tanto o elemento HTML `link`, que especifica relações entre o documento atual e um recurso externo, quanto o elemento de âncora HTML `a`, que cria hiperlinks. Segundo a MDN, ambos estão amplamente disponíveis nos navegadores desde julho de 2015.[8][9] No elemento `a`, a MDN observa que `hreflang` indica o idioma humano do recurso vinculado, não aciona nenhuma funcionalidade nativa do navegador e aceita as mesmas etiquetas de idioma que o atributo global `lang`.[9]

Na Pesquisa Google, os sites usam `hreflang` com a relação de link `alternate` para declarar versões localizadas de uma página por idioma ou região, de modo que os resultados da pesquisa encaminhem os usuários à versão correspondente ao seu idioma ou à sua região.[6]

## Etiquetas de idioma BCP 47 e RFC 5646 usadas em hreflang

Os valores de hreflang usam etiquetas de idioma BCP 47 especificadas no RFC 5646 da IETF ("Tags for Identifying Languages"), publicado em setembro de 2009.[2][5][9] Editado por A. Phillips e M. Davis, o RFC 5646 tornou obsoleto o RFC 4646, que havia substituído os RFCs 3066 e 1766. O RFC 5646 e o RFC 4647 compõem o BCP 47.[2][5]

Uma etiqueta de idioma BCP 47 consiste em uma ou mais subetiquetas alfanuméricas separadas por hífens (`-`, U+002D), na ordem `language-extlang-script-region-variant-extension-privateuse`.[2][5] Os tipos de subetiqueta se distinguem pelo comprimento, pela posição e pelos caracteres que contêm. Isso permite aos processadores identificar suas categorias sem uma cópia local do registro, exceto no caso de um conjunto fixo de etiquetas legadas registradas na época do RFC 3066.[2]

| Tipo de subetiqueta | Formato | Padrão de origem | Exemplos |
| --- | --- | --- | --- |
| Idioma principal | 2 a 3 letras (ou 5 a 8 letras registradas) | ISO 639 | `en`, `es`, `ast`, `mas` |
| Idioma estendido | 3 letras após uma subetiqueta de macrolíngua | ISO 639 | `zh-yue`, `ar-afb` |
| Sistema de escrita | 4 letras (introduzido no RFC 4646) | ISO 15924 | `zh-Hans`, `az-Latn` |
| Região | 2 letras ou 3 dígitos | ISO 3166-1 / M.49 da ONU | `fr-CA`, `en-GB`, `de-CH`, `es-419` |
| Variante | 5 a 8 caracteres alfanuméricos ou 1 dígito seguido de 3 caracteres alfanuméricos | Registro da IANA | Subetiquetas registradas de dialeto ou ortografia |
| Extensão e uso privado | Um único caractere alfanumérico (`x` é reservado para uso privado) | RFC 5646 | Extensões de um caractere e etiquetas de uso privado com `x-` |

Todas as subetiquetas válidas são mantidas em um único arquivo de texto simples, o Registro de Subetiquetas de Idioma da IANA (IANA Language Subtag Registry). Em 2026-11-23, a data do arquivo era 2026-11-18.[4][5] O registro adota um valor ISO 639 por idioma, selecionando um código de duas letras quando disponível ou um código de três letras nos demais casos. Com a publicação do RFC 5646, o registro incorporou mais de 7.000 códigos de três letras da ISO 639-3.[5] As entradas do registro contêm campos como `Type`, `Subtag`, `Description`, `Added`, `Suppress-Script`, `Scope`, `Deprecated` e `Preferred-Value`.[4][5] Por exemplo, a entrada `bh` (línguas biharis) traz 2026-06-14 como data de descontinuação e indica `Preferred-Value: bih`.[4]

O W3C afirma que as etiquetas de idioma em HTML e XML não fazem distinção entre maiúsculas e minúsculas. Escrever as subetiquetas de idioma em minúsculas, as de sistema de escrita com inicial maiúscula e as de região compostas por letras em maiúsculas é apenas uma convenção.[5] O W3C recomenda manter as etiquetas de idioma tão curtas quanto possível, omitindo as subetiquetas de região ou de sistema de escrita quando elas não acrescentam uma distinção útil e seguindo as indicações de `Suppress-Script`, como `Latn` para `en`, `es` e `fr`.[4][5] Para combinações antigas de idioma principal e estendido, como `zh-yue` ou `ar-afb`, o W3C observa que existe uma subetiqueta de idioma principal autônoma equivalente (`yue` ou `afb`) e recomenda usá-la quando possível.[5]

## Métodos de implementação de anotações hreflang

Em 2026-11-23, a documentação da Central da Pesquisa Google especificava três métodos equivalentes para publicar anotações hreflang: elementos HTML `link`, cabeçalhos HTTP `Link` e [sitemaps XML](https://mimirwiki.com/pt/wiki/sitemaps).[6] O Google trata os três métodos da mesma forma. Usar mais de um método nas mesmas páginas aumenta o trabalho de manutenção sem trazer um benefício adicional na Pesquisa Google.[6]

| Método | Localização e sintaxe | Uso típico |
| --- | --- | --- |
| Elementos HTML `link` | Elementos `link` em `head` com `rel="alternate"`, `hreflang` e `href` | Páginas HTML sem controle sobre o sitemap ou os cabeçalhos HTTP |
| Cabeçalhos HTTP `Link` | Entradas do cabeçalho `Link` separadas por vírgulas nas respostas a GET, com cada URL entre sinais de menor e maior, `rel="alternate"` e `hreflang` | Arquivos em formatos diferentes de HTML, como PDFs |
| Sitemap XML | Elementos filhos `xhtml:link` em cada elemento `loc`, com o namespace XML `xhtml` declarado | Gerenciamento centralizado de conjuntos de URLs com várias versões |

Em documentos HTML, os elementos `link` devem aparecer dentro de um elemento `head` bem formado, com um elemento `link` para cada variante, incluindo a própria página.[6][8] No XHTML 1.0, elementos vazios como `link` exigem uma barra no final.[8] O Google especifica que as anotações `hreflang` devem ficar em elementos `link` próprios, sem serem combinadas no mesmo elemento `link` com outros atributos que indiquem representações alternativas, como `media`.[6]

Para cabeçalhos HTTP, o RFC 8288 da IETF ("Web Linking", outubro de 2017, de M. Nottingham, que substitui o RFC 5988) define um modelo geral de links na web que abrange o contexto, o tipo de relação, o destino do link e atributos opcionais do destino. O RFC define como serializar os links no campo de cabeçalho HTTP `Link` e incorpora a sintaxe `Language-Tag` do RFC 5646.[3] Os tipos de relação registrados, incluindo `alternate`, são mantidos no registro de relações de links da IANA (IANA Link Relations).[3] Para a Pesquisa Google, o cabeçalho `Link` devolvido em resposta a uma solicitação GET do recurso lista todas as versões localizadas, separadas por vírgulas. Cada URL completo aparece entre sinais de menor e maior, seguido de `rel="alternate"` e `hreflang`. Todas as versões do recurso devolvem o mesmo cabeçalho.[6]

Em um [sitemap XML](https://mimirwiki.com/pt/wiki/sitemaps), cada versão localizada tem seu próprio elemento `loc` e elementos filhos `xhtml:link` que listam todas as variantes de idioma e região da página, incluindo a própria versão. O namespace `xhtml` deve ser declarado.[6] Quando uma página tem três versões, o sitemap contém três entradas `loc`, cada uma com o mesmo conjunto de três elementos filhos `xhtml:link`.[6]

## Regras de reciprocidade e de URLs para hreflang

A Pesquisa Google aplica as mesmas regras estruturais aos elementos HTML `link`, aos cabeçalhos HTTP `Link` e aos sitemaps XML para que cada URL de um conjunto de versões localizadas confirme os demais.[6]

- **Autorreferência e conjuntos completos.** Cada versão de uma página por idioma ou região deve listar a si própria e todas as demais variantes, de modo que todas as versões do conjunto tenham as mesmas anotações.[6]
- **Confirmação bidirecional.** Se duas páginas não apontam uma para a outra, o Google ignora as anotações. Essa regra impede que um site externo se declare arbitrariamente uma versão alternativa de uma página de outro site.[6]
- **Links bidirecionais parciais.** Quando é inviável manter links bidirecionais entre todos os idiomas, alguns idiomas podem ser omitidos em algumas páginas. O Google continua a processar os pares com links nas duas direções e recomenda estabelecer links bidirecionais entre as páginas dos novos idiomas e as versões nos idiomas de origem ou predominantes do site.[6]
- **URLs completos.** Cada URL alternativo deve incluir o esquema (`http` ou `https`), como em `https://example.com/foo`. URLs relativos ao protocolo (`//example.com/foo`) e caminhos relativos (`/foo`) ficam excluídos.[6]
- **Suporte a domínios diferentes.** Os URLs alternativos podem pertencer a domínios diferentes.[6]
- **Variante genérica de idioma.** Quando vários URLs regionais se destinam a falantes de um mesmo idioma, como `en-IE`, `en-CA` e `en-AU`, o Google recomenda fornecer uma entrada genérica de idioma (`en`) para usuários de regiões não especificadas. Essa entrada pode reutilizar um dos URLs regionais.[6]

O Google não usa subdomínios que indicam idioma nos URLs, como `en`, `en-gb`, `en-us` ou `de`, para inferir o público-alvo de uma página. Por isso, cada idioma ou região de destino deve ser associado explicitamente à versão correspondente por meio de anotações `hreflang`.[6]

## O valor x-default de hreflang para páginas padrão

O valor `x-default` de hreflang indica um URL padrão para visitantes cujo idioma ou região não corresponde a nenhuma das variantes explicitamente listadas na página.[6] Em abril de 2013, o Blog da Central da Pesquisa Google publicou um anúncio que apresentou o valor `x-default` de hreflang para páginas de destino internacionais. Mais tarde, listou uma publicação de maio de 2023 intitulada "How x-default can help you".[10]

A documentação da Central da Pesquisa Google destaca `x-default` sobretudo para páginas de seleção de idioma ou país e para páginas iniciais que redirecionam os visitantes automaticamente.[6] No exemplo documentado pelo Google, um site com páginas em inglês do Reino Unido (`en-GB`), inglês dos Estados Unidos (`en-US`), inglês genérico (`en`) e alemão (`de`) atribui `hreflang="x-default"` a `https://www.example.com/`, uma página de destino neutra com seletores de idioma e região.[6]

O valor `x-default` é aceito em elementos HTML `link`, cabeçalhos HTTP `Link` e sitemaps XML, juntamente com as etiquetas de idioma do padrão BCP 47.[6]

## Como a Pesquisa Google trata hreflang e sites multilíngues

A Pesquisa Google usa anotações hreflang para reconhecer versões localizadas de conteúdo equivalente e apresentar a versão que corresponde ao idioma ou às configurações regionais de quem pesquisa.[6] O Google distingue sites multilíngues, que oferecem conteúdo em mais de um idioma, como versões em inglês e francês para uma empresa canadense, de sites multirregionais, que se dirigem explicitamente a usuários de países diferentes, como Canadá e Estados Unidos. Um mesmo site pode se enquadrar nas duas categorias.[7]

A Pesquisa Google não usa `hreflang`, o atributo HTML `lang` nem os URLs para detectar o idioma de uma página.[6][7] O Google determina o idioma por meio de algoritmos que analisam o conteúdo visível da página e recomenda usar um único idioma por página tanto no conteúdo quanto na navegação, evitando traduções lado a lado.[6][7]

O Google documenta três situações comuns de uso de `hreflang`. A primeira ocorre em páginas nas quais apenas o modelo (navegação e rodapé) é traduzido, enquanto o conteúdo principal gerado pelos usuários permanece em um só idioma. A segunda envolve páginas com pequenas variações regionais no mesmo idioma, como o inglês voltado aos Estados Unidos, ao Reino Unido e à Irlanda. A terceira abrange páginas traduzidas integralmente para vários idiomas.[6] As versões localizadas de uma página só são tratadas como duplicatas quando o conteúdo principal permanece sem tradução.[6]

O Google recomenda atribuir um URL distinto a cada versão de idioma e conectá-las por meio de anotações `hreflang`.[7] Alterar o conteúdo dinamicamente com base em cookies ou nas configurações do navegador pode impedir que o Googlebot descubra todas as variantes, pois ele geralmente rastreia páginas a partir dos Estados Unidos e envia solicitações HTTP sem o cabeçalho `Accept-Language`.[7] O Google também desaconselha redirecionamentos automáticos com base no idioma presumido do usuário e recomenda hiperlinks que permitam a escolha manual da versão. Além disso, aceita palavras no idioma local nos URLs e nomes de domínio internacionalizados (Internationalized Domain Names, IDNs), com codificação UTF-8 e o escape apropriado dos caracteres nos URLs.[7]

## Perguntas frequentes

### O que é hreflang?

hreflang é um atributo HTML e um parâmetro de anotação de links que indica, por meio de etiquetas de idioma BCP 47, o idioma humano e, opcionalmente, a região de destino de um recurso web vinculado. Para a Pesquisa Google, os sites usam hreflang com a relação de link alternate para conectar versões localizadas de uma página. [2][6][9]

### Quais métodos podem ser usados para implementar hreflang na Pesquisa Google?

Em 2026-11-23, a Pesquisa Google aceitava três métodos equivalentes: elementos HTML link dentro de head, cabeçalhos HTTP Link na resposta (úteis para arquivos em formatos diferentes de HTML, como PDFs) e elementos filhos xhtml:link em sitemaps XML. Usar mais de um método ao mesmo tempo não traz benefícios adicionais na pesquisa. [6]

### Por que os links hreflang precisam ser bidirecionais?

A Pesquisa Google exige que cada página de um conjunto de versões localizadas faça referência a si própria e a todas as demais variantes e ignora os pares de páginas que não apontam uma para a outra. Essa regra de confirmação impede que outro site se declare arbitrariamente uma versão alternativa de uma página que não controla. [6]

### O que significa hreflang="x-default"?

O valor x-default indica uma página padrão para usuários cujo idioma ou região não corresponde a nenhuma etiqueta hreflang listada explicitamente. O Google anunciou x-default em abril de 2013 e documenta seu uso em páginas de seleção de idioma ou país e em páginas iniciais com redirecionamento automático. [6][10]

### A Pesquisa Google usa hreflang para detectar o idioma de uma página?

Não. A Pesquisa Google não usa hreflang, o atributo HTML lang nem os URLs para detectar o idioma de uma página. O Google determina o idioma por meio de algoritmos que analisam o conteúdo visível da página e usa hreflang para identificar versões localizadas do mesmo conteúdo. [6][7]

### Como são formatados os códigos de idioma e região em hreflang?

As etiquetas de idioma seguem o BCP 47 da IETF (RFC 5646) e combinam subetiquetas do Registro de Subetiquetas de Idioma da IANA separadas por hífens. Começam com uma subetiqueta de idioma principal de duas ou três letras da ISO 639, que pode ser seguida por uma subetiqueta de sistema de escrita de quatro letras da ISO 15924 ou uma subetiqueta de região de duas letras da ISO 3166-1 ou de três dígitos do padrão M.49 da ONU. As etiquetas de idioma não fazem distinção entre maiúsculas e minúsculas em HTML e XML. [2][4][5]

## Frases citáveis

- O HTML Living Standard do WHATWG, atualizado pela última vez em 2026-11-22, define hreflang como um atributo refletido do tipo DOMString no mixin de interface HyperlinkElementUtils. [1]
- A MDN Web Docs afirma que o atributo hreflang no elemento HTML a indica o idioma humano do recurso vinculado, não tem funcionalidade nativa e aceita os mesmos valores que o atributo global lang. [9]
- O RFC 5646 da IETF, publicado em setembro de 2009 como parte do BCP 47, especifica a sintaxe de subetiquetas separadas por hífens nas etiquetas de idioma e torna obsoleto o RFC 4646. [2]
- As subetiquetas válidas de idioma, sistema de escrita e região são mantidas no Registro de Subetiquetas de Idioma da IANA. Em 2026-11-23, a data do arquivo era 2026-11-18. [4][5]
- O RFC 8288 da IETF, publicado em outubro de 2017, especifica o campo de cabeçalho HTTP Link e faz referência à sintaxe Language-Tag do RFC 5646. [3]
- Em 2026-11-23, a documentação da Central da Pesquisa Google listava elementos HTML link, cabeçalhos HTTP Link e sitemaps XML como três métodos equivalentes para especificar anotações hreflang. [6]
- A Pesquisa Google ignora as anotações hreflang entre duas páginas, a menos que elas apontem uma para a outra e que cada página liste a si própria e todas as versões alternativas. [6]
- O Blog da Central da Pesquisa Google anunciou o valor x-default de hreflang para páginas de destino internacionais em abril de 2013. [10]

## Linha do tempo

- 2009-09: A IETF publica o RFC 5646 (Tags for Identifying Languages) como parte do BCP 47, tornando obsoleto o RFC 4646 e acrescentando mais de 7.000 códigos de idioma de três letras da ISO 639-3 ao Registro de Subetiquetas de Idioma da IANA. [2][5]
- 2013-04: O Blog da Central da Pesquisa Google publica um anúncio que apresenta o valor x-default de hreflang para páginas de destino internacionais. [10]
- 2015-07: Os elementos HTML link e a passam a estar amplamente disponíveis nos navegadores, conforme o acompanhamento da MDN Web Docs. [8][9]
- 2017-10: A IETF publica o RFC 8288 (Web Linking), que torna obsoleto o RFC 5988 e define a serialização do cabeçalho HTTP Link com a sintaxe de etiquetas de idioma do RFC 5646. [3]

## Fontes

1. HTML Standard. WHATWG. publicado 2026-11-22. https://html.spec.whatwg.org/multipage/links.html (verificado 2026-11-23; tier 1: government or public registry)
2. RFC 5646: Tags for Identifying Languages. Internet Engineering Task Force (IETF). publicado 2009-09. https://www.rfc-editor.org/rfc/rfc5646.txt (verificado 2026-11-23; tier 1: government or public registry)
3. RFC 8288: Web Linking. Internet Engineering Task Force (IETF). publicado 2017-10. https://www.rfc-editor.org/rfc/rfc8288.txt (verificado 2026-11-23; tier 1: government or public registry)
4. IANA Language Subtag Registry. Internet Assigned Numbers Authority (IANA). publicado 2026-11-18. https://www.iana.org/assignments/language-subtag-registry/language-subtag-registry (verificado 2026-11-23; tier 1: government or public registry)
5. Language tags in HTML and XML. World Wide Web Consortium (W3C). https://www.w3.org/International/articles/language-tags/ (verificado 2026-11-23; tier 1: government or public registry)
6. Localized Versions of your Pages | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/specialty/international/localized-versions (verificado 2026-11-23; tier 3: official site)
7. Managing Multi-Regional and Multilingual Sites | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/specialty/international/managing-multi-regional-sites (verificado 2026-11-23; tier 3: official site)
8. <link> HTML external resource link element - HTML | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/link (verificado 2026-11-23; tier 3: official site)
9. <a> HTML anchor element - HTML | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a (verificado 2026-11-23; tier 3: official site)
10. Introducing "x-default hreflang" for international landing pages | Google Search Central Blog | Google for Developers. Google Search Central Blog. publicado 2013-04. https://developers.google.com/search/blog/2013/04/x-default-hreflang-for-international-pages (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "hreflang." Versão 647c5e25, 2026-11-23. https://mimirwiki.com/pt/wiki/hreflang
