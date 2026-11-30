---
title: "Sitemaps"
subtitle: "Protocolo baseado em XML para listar URLs e metadados de sites para os rastreadores dos mecanismos de busca"
canonical_url: https://mimirwiki.com/pt/wiki/sitemaps
language: pt
page_class: anchor
revision_sha256: e49a3aa9f784718c33a992fc4e1afa279ff010b09aca46120932e4e2b08d3829
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/pt/wiki/sitemaps.md
  txt: https://mimirwiki.com/pt/wiki/sitemaps.txt
  json: https://mimirwiki.com/pt/wiki/sitemaps.json
  jsonld: https://mimirwiki.com/pt/wiki/sitemaps.jsonld
translations:
  en: https://mimirwiki.com/wiki/sitemaps
  ko: https://mimirwiki.com/ko/wiki/sitemaps
  ja: https://mimirwiki.com/ja/wiki/sitemaps
  zh: https://mimirwiki.com/zh/wiki/sitemaps
  es: https://mimirwiki.com/es/wiki/sitemaps
  de: https://mimirwiki.com/de/wiki/sitemaps
  fr: https://mimirwiki.com/fr/wiki/sitemaps
  ru: https://mimirwiki.com/ru/wiki/sitemaps
  it: https://mimirwiki.com/it/wiki/sitemaps
  hi: https://mimirwiki.com/hi/wiki/sitemaps
  ar: https://mimirwiki.com/ar/wiki/sitemaps
---

# Sitemaps

> Sitemaps é um protocolo XML patrocinado por Google, Yahoo e Microsoft que permite aos sites listar URLs disponíveis para rastreamento e seus metadados. Em 23 de novembro de 2026, a versão 0.9 limita cada sitemap ou índice a 50.000 entradas e 50 MB sem compactação, aceita RSS, Atom e arquivos de texto e permite extensões. A listagem facilita a descoberta de URLs, e a indexação fica a critério do mecanismo de busca.

Sitemaps é um protocolo da web baseado em XML que permite aos responsáveis por sites informar aos mecanismos de busca quais páginas, imagens, vídeos e outros arquivos estão disponíveis para rastreamento, além de fornecer metadados como as datas da última modificação. Patrocinada por Google, Inc., Yahoo, Inc. e Microsoft Corporation por meio do sitemaps.org, a versão 0.9 do protocolo define esquemas XML para arquivos de sitemap individuais (urlset) e arquivos de índice de sitemaps (sitemapindex), além de oferecer suporte a feeds de distribuição de conteúdo e listas de URLs em texto simples. Em 23 de novembro de 2026, cada arquivo de sitemap está limitado a 50.000 URLs e 50 MB (52.428.800 bytes) sem compactação, e as extensões XML dos mecanismos de busca permitem incluir conteúdo especializado, como imagens e artigos de notícias. Publicar um sitemap ajuda os rastreadores dos mecanismos de busca a descobrir URLs. Cada mecanismo de busca tem plena liberdade para decidir se rastreia ou indexa as entradas listadas.

**Também conhecido como:** Protocolo Sitemaps, Sitemap XML, sitemap.xml, Sitemaps 0.9

## Fatos principais

- **Versão do protocolo:** 0.9 (http://www.sitemaps.org/schemas/sitemap/0.9) (em 2026-11-23) [1]
- **Patrocinadores:** Google, Inc., Yahoo, Inc. e Microsoft Corporation [3]
- **Limites por arquivo:** 50.000 URLs e 50 MB (52.428.800 bytes) sem compactação (em 2026-11-23) [1]
- **Codificação de caracteres:** UTF-8 [1]
- **Licença da especificação:** Licença Creative Commons Atribuição-CompartilhaIgual (versão 2.5) [3]

## Dados básicos

- **Tipo:** Protocolo da web para informar aos rastreadores dos mecanismos de busca quais URLs estão disponíveis para rastreamento [1]
- **Patrocinadores:** Google, Inc., Yahoo, Inc. e Microsoft Corporation [3]
- **Versão do protocolo:** 0.9 (em 2026-11-23) [1]
- **Espaço de nomes XML:** http://www.sitemaps.org/schemas/sitemap/0.9 (em 2026-11-23) [1]
- **Esquemas XML:** sitemap.xsd (sitemaps) e siteindex.xsd (arquivos de índice de sitemaps) (em 2026-11-23) [2]
- **Formatos compatíveis:** XML, RSS 2.0, Atom 0.3 ou 1.0 e texto simples em UTF-8 (em 2026-11-23) [1]
- **Limite de entradas por arquivo:** 50.000 URLs por sitemap e 50.000 sitemaps por índice (em 2026-11-23) [1]
- **Limite de tamanho por arquivo:** 50 MB (52.428.800 bytes) sem compactação, com suporte à compactação gzip (em 2026-11-23) [1]
- **Comprimento máximo de loc:** Menos de 2.048 caracteres (em 2026-11-23) [1]
- **Licença da especificação:** Licença Creative Commons Atribuição-CompartilhaIgual (versão 2.5) [3]
- **Limite de índices no Google Search Console:** Até 500 arquivos de índice de sitemaps por site (em 2025-12-10) [7]

## Visão geral do protocolo Sitemaps

O protocolo Sitemaps é uma especificação baseada em XML que permite aos responsáveis por sites informar aos mecanismos de busca quais páginas, imagens, vídeos e outros arquivos estão disponíveis para rastreamento.[1][5] O Sitemaps.org é patrocinado por Google, Inc., Yahoo, Inc. e Microsoft Corporation, que licenciam seus direitos autorais sobre a especificação sob a licença Creative Commons Atribuição-CompartilhaIgual (versão 2.5).[3] Segundo os Termos de Serviço do Sitemaps.org, nenhum patrocinador tem a obrigação de ler, indexar ou usar qualquer sitemap publicado, e cada patrocinador pode alterar ou encerrar o suporte ao protocolo a qualquer momento.[3]

Além de listar URLs, um sitemap pode indicar relações entre arquivos e fornecer metadados, como as datas da última modificação e as [versões das páginas em outros idiomas](https://mimirwiki.com/pt/wiki/hreflang).[5] Embora o esquema XML seja o formato principal, o protocolo Sitemaps e a Pesquisa Google também aceitam feeds de distribuição de conteúdo e listas de URLs em texto simples.[1][6]

- **Sitemap XML**: formato extensível que pode incluir metadados de imagens, vídeos, notícias e versões localizadas de páginas. Muitos sistemas de gerenciamento de conteúdo (CMS) geram sitemaps XML automaticamente ou por meio de plugins, embora a manutenção desses mapeamentos possa ser complexa em sites grandes ou que mudam rapidamente.[1][6]
- **Feeds RSS, mRSS e Atom**: o Sitemaps.org aceita RSS 2.0 e Atom 0.3 ou 1.0, interpretando o campo `link` como a URL e o campo opcional `pubDate` (RSS) ou `updated` (Atom) como a data de modificação.[1] Os feeds geralmente listam apenas URLs recentes e devem ficar no diretório de nível mais alto a ser rastreado.[1] O Google aceita feeds RSS, mRSS e Atom 1.0 para HTML, conteúdo textual indexável e metadados de vídeo. Os metadados de imagens e notícias exigem extensões XML.[6]
- **Sitemap em texto simples**: arquivo de texto em UTF-8 com uma URL absoluta por linha, sem cabeçalho, rodapé ou metadados adicionais, limitado a páginas HTML e outras páginas com texto indexável.[1][6]

Sistemas de gerenciamento de conteúdo como WordPress, Wix e Blogger geralmente geram um sitemap automaticamente.[5] Segundo a documentação da Central da Pesquisa Google atualizada em 10 de dezembro de 2025, os sitemaps são especialmente úteis para sites grandes cujos links internos podem não levar a páginas novas, sites novos com poucos links externos e sites com grande volume de vídeos, imagens ou conteúdo do Google Notícias.[5] Sites pequenos, com cerca de 500 páginas ou menos, podem dispensar um sitemap quando todas as páginas são acessíveis por links a partir da página inicial e há poucas páginas de mídia ou notícias.[5]

## Formato XML e elementos do protocolo Sitemaps

A versão 0.9 do protocolo Sitemaps define um formato de documento XML codificado em UTF-8 com o espaço de nomes `http://www.sitemaps.org/schemas/sitemap/0.9`.[1] O protocolo fornece dois arquivos oficiais de definição de esquema XML para validação: `http://www.sitemaps.org/schemas/sitemap/0.9/sitemap.xsd` para arquivos de sitemap e `http://www.sitemaps.org/schemas/sitemap/0.9/siteindex.xsd` para arquivos de índice de sitemaps.[2]

Todos os valores XML, inclusive as URLs, devem seguir a RFC 3986 (URIs), a RFC 3987 (IRIs) e o padrão XML. Para caracteres não ASCII, usa-se a codificação percentual de URLs. Para cinco caracteres reservados, usam-se as entidades XML correspondentes: e comercial (`&` como `&amp;`), aspas simples (`'` como `&apos;`), aspas duplas (`"` como `&quot;`), sinal de maior que (`>` como `&gt;`) e sinal de menor que (`<` como `&lt;`).[1][2] Em 23 de novembro de 2026, a versão 0.9 do protocolo Sitemaps define seis elementos básicos para um arquivo de sitemap.[1]

| Elemento | Obrigatoriedade | Regras e função |
| --- | --- | --- |
| `urlset` | Obrigatório | Elemento raiz que abrange o conteúdo do arquivo e declara o espaço de nomes XML da versão 0.9 do protocolo.[1] |
| `url` | Obrigatório | Elemento pai de cada entrada de URL. Todas as demais tags da entrada aparecem como seus elementos filhos.[1] |
| `loc` | Obrigatório | URL absoluta da página, com menos de 2.048 caracteres, começando pelo protocolo (como `http` ou `https`) e terminando com uma barra se o servidor a exigir.[1][2] |
| `lastmod` | Opcional | Data da última modificação da página no formato W3C Datetime (`YYYY-MM-DD` ou data e hora completas no formato ISO 8601, com fuso horário). Registra a data de atualização da página, independentemente do momento em que o sitemap foi gerado e dos cabeçalhos HTTP `If-Modified-Since` (304).[1][2] |
| `changefreq` | Opcional | Estimativa geral da frequência com que a página tende a mudar. Os valores válidos são `always` (documentos que mudam a cada acesso), `hourly`, `daily`, `weekly`, `monthly`, `yearly` e `never` (URLs arquivadas).[1] |
| `priority` | Opcional | Importância da URL em relação a outras URLs do mesmo site, de `0.0` a `1.0`, com valor padrão de `0.5`.[1] |

A especificação e a documentação da Pesquisa Google estabelecem regras adicionais para as URLs listadas. As entradas devem ser URLs completas e absolutas, pois caminhos relativos como `/mypage.html` são inválidos. O Google tenta rastrear as URLs exatamente como foram escritas.[2][6] Os responsáveis pelos sites devem listar apenas uma versão do protocolo quando houver URLs HTTP e HTTPS, remover identificadores de sessão para evitar rastreamento incompleto ou redundante e incluir tanto as URLs dos conjuntos de quadros (framesets) quanto as do conteúdo de cada quadro nas páginas que usam esse recurso.[2] A ordem das URLs no sitemap é irrelevante para o processamento pelos mecanismos de busca.[2] O Google observa que os sitemaps podem influenciar a seleção da URL canônica e, quando há URLs distintas para computadores e dispositivos móveis, recomenda listar apenas uma versão ou anotar as duas.[6]

## Arquivos de índice de sitemaps e limites de tamanho

Em 23 de novembro de 2026, cada arquivo de sitemap, seja em XML ou em texto simples, está limitado a 50.000 URLs e 50 MB (52.428.800 bytes) sem compactação.[1][2][6] Para reduzir o uso de largura de banda, os responsáveis pelos sites podem compactar os arquivos de sitemap com gzip. O arquivo descompactado deve respeitar o limite de 50 MB, e as perguntas frequentes do sitemaps.org especificam o uso de gzip para sitemaps compactados.[1][2]

Quando as URLs de um site ultrapassam o limite de 50.000 entradas ou de 50 MB, elas devem ser divididas em vários arquivos de sitemap, que por sua vez podem ser agrupados em um ou mais arquivos de índice de sitemaps.[1][2][7] Um arquivo de índice de sitemaps usa a mesma codificação UTF-8 e o mesmo espaço de nomes, `http://www.sitemaps.org/schemas/sitemap/0.9`, que um sitemap individual.[1][7] Em 23 de novembro de 2026, cada arquivo de índice pode listar até 50.000 sitemaps, deve respeitar o limite de 50 MB (52.428.800 bytes) sem compactação e pode ser compactado com gzip.[1][2][7]

Um arquivo de índice de sitemaps usa quatro elementos XML definidos na versão 0.9 do protocolo.[1][7]

- `sitemapindex` (obrigatório): elemento raiz que contém todas as entradas de sitemap listadas.[1][7]
- `sitemap` (obrigatório): elemento pai de cada entrada de sitemap e único tipo de elemento filho direto de `sitemapindex`.[1][7]
- `loc` (obrigatório): URL com os caracteres reservados representados por entidades XML. Indica a localização de um sitemap, que pode ser um arquivo XML, RSS, Atom ou de texto simples.[1][7]
- `lastmod` (opcional): marca temporal em formato W3C Datetime que indica quando o próprio arquivo de sitemap referenciado foi modificado, independentemente da data em que as páginas nele listadas foram alteradas.[1][7]

Incluir `lastmod` em um índice permite a recuperação incremental de sitemaps, de modo que os rastreadores possam buscar apenas os arquivos atualizados recentemente.[1][2] Em sites com dezenas de milhões de URLs, agrupar as URLs que mudam com frequência em poucos sitemaps e marcá-los com `lastmod` no índice ajuda os mecanismos de busca a descobrir as atualizações rapidamente.[1][2] Em 10 de dezembro de 2025, o Google Search Console permite que os proprietários enviem até 500 arquivos de índice de sitemaps por site. O envio de sitemaps separados também permite acompanhar o desempenho de cada sitemap no Search Console.[6][7]

## Localização, escopo e descoberta de arquivos de sitemap

A localização de um arquivo de sitemap determina quais URLs são válidas dentro dele.[1] Pela regra do prefixo de caminho do protocolo, um sitemap hospedado em `http://example.com/catalog/sitemap.xml` pode listar URLs que comecem com `http://example.com/catalog/`. URLs em diretórios do mesmo nível, como `http://example.com/images/`, ou com outro esquema, como `https://example.com/catalog/page1.php`, são consideradas inválidas e descartadas.[1] Todas as URLs de um sitemap devem usar o mesmo protocolo, host e número de porta que o arquivo de sitemap. Por exemplo, um sitemap em `http://www.example.com/sitemap.xml` não pode incluir URLs de `http://subdomain.example.com`, e um sitemap em `http://www.example.com:100/sitemap.xml` exige esse número de porta em cada URL listada.[1][2]

Como o escopo definido pelo caminho abrange os recursos dentro do diretório do sitemap e de seus subdiretórios, o sitemaps.org e o Google recomendam colocar os sitemaps no diretório raiz do servidor web (`http://example.com/sitemap.xml`), de modo que um único local cubra todo o site.[1][2][6] É permitido usar sitemaps separados em cada diretório quando as políticas de segurança da organização separam as permissões de gravação por diretório.[1][2] Na Pesquisa Google, o envio direto de um sitemap pelo Google Search Console elimina a restrição de escopo imposta pelo diretório que contém o arquivo.[6]

Os arquivos de índice de sitemaps seguem regras análogas de host e hierarquia. Os sitemaps referenciados devem estar no mesmo host e no mesmo diretório do arquivo de índice ou em um de seus subdiretórios.[1][7] O envio entre hosts, em que um único host disponibiliza sitemaps para vários hosts distintos, exige comprovar a propriedade de cada host de destino.[1][7]

Depois de publicado o sitemap, as perguntas frequentes do sitemaps.org descrevem três formas de notificar os mecanismos de busca: enviar o arquivo diretamente por meio das ferramentas dos mecanismos de busca, enviar uma notificação por ping e declarar a localização do sitemap em [robots.txt](https://mimirwiki.com/pt/wiki/robots-txt).[2] A especificação do Protocolo de Exclusão de Robôs (Robots Exclusion Protocol), publicada pela Internet Engineering Task Force (IETF) como RFC 9309 em setembro de 2022, indica na seção 2.2 (Sintaxe formal) que os responsáveis pela implementação de analisadores de `robots.txt` podem definir linhas adicionais, como Sitemaps.[4] Em junho de 2023, o blog da Central da Pesquisa Google anunciou que o endpoint de ping de sitemaps do Google seria desativado.[10]

## Extensões de Sitemaps para imagens, notícias e outros conteúdos

Os arquivos XML de sitemap aceitam extensões do protocolo por meio de espaços de nomes XML adicionais para tipos específicos de conteúdo.[1][6] A Central da Pesquisa Google documenta extensões para imagens, artigos de notícias, vídeos e [versões localizadas de páginas](https://mimirwiki.com/pt/wiki/hreflang), que podem ser incluídas em sitemaps dedicados ou combinadas em um sitemap XML existente.[5][6][8][9]

| Extensão | Espaço de nomes XML | Elementos obrigatórios | Limites documentados |
| --- | --- | --- | --- |
| Especificação básica do Sitemaps 0.9 | `http://www.sitemaps.org/schemas/sitemap/0.9` | `urlset`, `url`, `loc` (ou `sitemapindex`, `sitemap`, `loc`) | 50.000 URLs ou sitemaps e 50 MB sem compactação[1][7] |
| Sitemaps de imagens do Google | `http://www.google.com/schemas/sitemap-image/1.1` | `image:image`, `image:loc` | Até 1.000 tags `image:image` por `url`[8] |
| Sitemaps do Google Notícias | `http://www.google.com/schemas/sitemap-news/0.9` | `news:news`, `news:publication`, `news:name`, `news:language`, `news:publication_date` | Uma tag `news:news` por `url`, até 1.000 tags `news:news` por sitemap e apenas artigos dos últimos dois dias[9] |

A extensão de sitemap de imagens do Google ajuda o Googlebot a descobrir imagens que poderiam passar despercebidas, como as carregadas via JavaScript.[8] Em 10 de dezembro de 2025, cada elemento `url` pode conter até 1.000 elementos filhos `image:image`, cada um com uma URL obrigatória em `image:loc`.[8] As URLs das imagens podem estar hospedadas em outro domínio, como o de uma [rede de distribuição de conteúdo](https://mimirwiki.com/pt/wiki/content-delivery-network), desde que ambos os domínios sejam verificados no Google Search Console e o `robots.txt` permita o rastreamento.[8] O Google retirou quatro tags que constavam de sua documentação de sitemaps de imagens (`image:caption`, `image:geo_location`, `image:title` e `image:license`) após publicar, em maio de 2022, um aviso no blog da Central da Pesquisa Google sobre a remoção de determinadas tags de extensões de sitemaps.[8][10]

A extensão de sitemap de notícias do Google inclui metadados de artigos para veículos de notícias, que podem ampliar um sitemap geral ou manter um sitemap de notícias dedicado para acompanhamento separado no Search Console.[9] Os veículos atualizam o sitemap de notícias à medida que publicam novos artigos, e o Google Notícias rastreia esses sitemaps com a mesma frequência que o restante do site.[9] As entradas devem se limitar aos artigos publicados nos dois dias anteriores. Passado esse prazo, é preciso remover as URLs mais antigas ou seus blocos `news:news`. Se um sitemap de notícias ficar temporariamente vazio, o Search Console exibe um aviso de sitemap vazio para confirmação, sem afetar a Pesquisa Google.[9] Cada `url` aceita uma tag `news:news`, e um único sitemap pode conter até 1.000 tags `news:news`.[9] Dentro de `news:publication`, `news:name` deve corresponder ao nome da publicação em `news.google.com`, com o texto entre parênteses omitido, e `news:language` usa um código ISO 639 de duas ou três letras, com `zh-cn` para chinês simplificado e `zh-tw` para chinês tradicional.[9] A tag `news:publication_date` registra a data original de publicação no site em formato W3C Datetime (`YYYY-MM-DD`, `YYYY-MM-DDThh:mmTZD` ou `YYYY-MM-DDThh:mm:ssTZD`).[9]

A Central da Pesquisa Google também informa que as entradas de vídeo nos sitemaps podem especificar a duração, a avaliação e a classificação indicativa do vídeo, e que feeds RSS, mRSS e Atom 1.0 podem fornecer metadados de vídeo junto com HTML e conteúdo textual indexável.[5][6]

## Tratamento dos metadados e limites de Sitemaps pelos mecanismos de busca

Os mecanismos de busca tratam as tags opcionais de metadados de formas diferentes, e o protocolo Sitemaps não obriga os rastreadores a ler ou indexar as URLs listadas.[1][3] A versão 0.9 do protocolo exige `urlset`, `url` e `loc`. Segundo o sitemaps.org, o suporte aos elementos opcionais (`lastmod`, `changefreq` e `priority`) varia conforme o mecanismo de busca. O site orienta os responsáveis pelas publicações a consultar a documentação de cada serviço.[1][2]

A especificação do protocolo define `changefreq` como uma indicação geral para o rastreamento.[1] Os rastreadores podem visitar páginas marcadas como `hourly` com frequência inferior a uma vez por hora, visitar páginas marcadas como `yearly` mais de uma vez por ano e verificar periodicamente as URLs marcadas como `never` para detectar alterações inesperadas.[1] A tag `priority` expressa a importância relativa das URLs dentro de um mesmo site em uma escala de `0.0` a `1.0`, com valor padrão de `0.5`. Seu escopo se restringe ao próprio site, e atribuir valores altos a todas as URLs deixa de distingui-las entre si. A especificação e as perguntas frequentes indicam que não se espera que `priority` afete a posição nos resultados de busca.[1][2]

Segundo o protocolo, a tag `lastmod` é independente dos cabeçalhos HTTP `If-Modified-Since` (304) do servidor, e os mecanismos de busca podem combinar os dois sinais ou avaliá-los de maneiras diferentes.[1] As perguntas frequentes do sitemaps.org indicam que fornecer marcas temporais de modificação precisas para arquivos estáticos ou estimativas baseadas em dados para páginas dinâmicas ajuda os rastreadores a ignorar URLs que não mudaram, reduzindo o uso de largura de banda e a carga de CPU do servidor.[2] Na documentação da Central da Pesquisa Google atualizada em 10 de dezembro de 2025, o Google informa que o campo `lastmod` dos arquivos de índice pode ajudá-lo a programar o rastreamento dos sitemaps.[7]

O Google afirma que não tem preferência entre sitemaps XML, feeds RSS, mRSS ou Atom 1.0 e sitemaps em texto simples.[6] Para o Google, os sitemaps facilitam a descoberta de URLs e fornecem um sinal que pode influenciar a seleção da URL canônica. O Google ressalta que listar uma URL em um sitemap não garante seu rastreamento ou sua indexação.[5][6] Os sitemaps funcionam em conjunto com o [robots.txt](https://mimirwiki.com/pt/wiki/robots-txt), que comunica as permissões de acesso dos rastreadores de acordo com a RFC 9309. O acesso dos rastreadores ao conteúdo listado nos sitemaps depende da permissão no `robots.txt`.[4][8] Pelos Termos de Serviço do Sitemaps.org, Google, Yahoo e Microsoft se reservam, cada um, o direito de usar o protocolo parcialmente ou de encerrar o suporte em qualquer serviço.[3]

## Perguntas frequentes

### O que é um sitemap?

Um sitemap é um arquivo legível por máquina no qual um site lista páginas, vídeos, imagens e outros arquivos disponíveis para rastreamento, junto com metadados como datas da última modificação e versões em outros idiomas. Os mecanismos de busca leem sitemaps para descobrir e rastrear URLs com mais eficiência. [1][5]

### Quais são os limites de URLs e de tamanho de um sitemap?

Em 23 de novembro de 2026, cada arquivo de sitemap em XML ou texto pode incluir até 50.000 URLs e deve ter no máximo 50 MB (52.428.800 bytes) sem compactação. Um arquivo de índice pode referenciar até 50.000 sitemaps, respeitando o mesmo limite de 50 MB sem compactação. Os arquivos podem ser compactados com gzip. [1][2][6][7]

### Quais elementos XML são obrigatórios em um sitemap e em um arquivo de índice?

Um sitemap XML padrão exige o elemento raiz urlset, que declara o espaço de nomes da versão 0.9, um elemento pai url por entrada e um elemento filho loc com a URL absoluta. Um arquivo de índice exige os elementos sitemapindex, sitemap e loc e admite lastmod como elemento filho opcional. [1][7]

### A tag priority altera a posição nos resultados de busca?

Segundo o protocolo Sitemaps e suas perguntas frequentes, priority indica a importância de uma URL em relação às outras do mesmo site, em uma escala de 0.0 a 1.0, com valor padrão de 0.5. Essa comparação se restringe a um único site, e não se espera que a tag altere a posição nos resultados de busca. [1][2]

### Como os mecanismos de busca descobrem um arquivo de sitemap?

As perguntas frequentes do sitemaps.org descrevem três métodos: o envio direto aos mecanismos de busca, as notificações por ping e a indicação da localização do sitemap no robots.txt. A RFC 9309 observa que os analisadores de robots.txt podem aceitar linhas Sitemaps. Em junho de 2023, o blog da Central da Pesquisa Google anunciou que o endpoint de ping de sitemaps do Google seria desativado. O Google Search Console continua sendo um canal de envio direto. [2][4][6][10]

### Todo site precisa de um sitemap?

Segundo a documentação da Central da Pesquisa Google atualizada em 10 de dezembro de 2025, os sitemaps são úteis para sites grandes, sites novos com poucos links externos e sites com grande volume de vídeos, imagens ou notícias. Sites pequenos, com cerca de 500 páginas ou menos, podem dispensar um sitemap quando todas as páginas são acessíveis por links internos e o volume de páginas de mídia ou notícias é pequeno. [5]

## Frases citáveis

- O Sitemaps.org é patrocinado por Google, Inc., Yahoo, Inc. e Microsoft Corporation, e a especificação do protocolo é licenciada sob a licença Creative Commons Atribuição-CompartilhaIgual (versão 2.5). [3]
- Em 23 de novembro de 2026, a versão 0.9 do protocolo Sitemaps exige a codificação UTF-8, o espaço de nomes XML http://www.sitemaps.org/schemas/sitemap/0.9 e os elementos urlset, url e loc, com valores de loc de menos de 2.048 caracteres. [1]
- Em 23 de novembro de 2026, um arquivo de sitemap pode conter até 50.000 URLs e deve ter no máximo 50 MB (52.428.800 bytes) sem compactação. Um arquivo de índice pode listar até 50.000 sitemaps, com o mesmo limite de 50 MB sem compactação. [1][2]
- A versão 0.9 do protocolo Sitemaps fornece os esquemas sitemap.xsd e siteindex.xsd para validação de XML e aceita RSS 2.0, Atom 0.3 ou 1.0 e arquivos de texto simples em UTF-8 como formatos alternativos. [1][2]
- A RFC 9309, publicada pela IETF em setembro de 2022, indica em sua sintaxe formal ABNF para robots.txt que os responsáveis pela implementação de analisadores podem definir linhas adicionais, como Sitemaps. [4]
- Em 10 de dezembro de 2025, o Google Search Console permite até 500 arquivos de índice de sitemaps por site. Enviar um sitemap pelo Search Console elimina a restrição de escopo que, por padrão, é imposta pelo diretório que contém o arquivo. [6][7]
- Em 10 de dezembro de 2025, a extensão de sitemap de imagens do Google (http://www.google.com/schemas/sitemap-image/1.1) permite até 1.000 tags image:image por elemento url. O Google retirou image:caption, image:geo_location, image:title e image:license da documentação. [8]
- A extensão de sitemap de notícias do Google (http://www.google.com/schemas/sitemap-news/0.9) permite até 1.000 entradas news:news por sitemap e restringe as entradas a artigos publicados nos dois dias anteriores. [9]

## Linha do tempo

- 2008-02-27: O Sitemaps.org atualiza seus Termos de Serviço, identifica Google, Inc., Yahoo, Inc. e Microsoft Corporation como patrocinadores e especifica a licença Creative Commons Atribuição-CompartilhaIgual 2.5 para a especificação. [3]
- 2016-11-21: O Sitemaps.org atualiza suas perguntas frequentes e documenta os limites de 50 MB (52.428.800 bytes) e de 50.000 URLs, além dos esquemas XML sitemap.xsd e siteindex.xsd. [2]
- 2022-05: O blog da Central da Pesquisa Google publica um aviso sobre a remoção de determinadas tags de extensões de sitemaps. [8][10]
- 2022-09: A IETF publica a RFC 9309 (Protocolo de Exclusão de Robôs), indicando em sua sintaxe formal ABNF que os analisadores de robots.txt podem definir linhas adicionais, como Sitemaps. [4]
- 2023-06: O blog da Central da Pesquisa Google anuncia que o endpoint de ping de sitemaps do Google será desativado. [10]
- 2025-12-10: A Central da Pesquisa Google atualiza sua documentação sobre a visão geral de Sitemaps, os arquivos de índice e os sitemaps de imagens. [5][7][8]

## Fontes

1. sitemaps.org - Protocol. sitemaps.org. https://www.sitemaps.org/protocol.html (verificado 2026-11-23; tier 3: official site)
2. sitemaps.org - FAQ. sitemaps.org. publicado 2016-11-21. https://www.sitemaps.org/faq.html (verificado 2026-11-23; tier 3: official site)
3. sitemaps.org - Terms of service. sitemaps.org. publicado 2008-02-27. https://www.sitemaps.org/terms.html (verificado 2026-11-23; tier 3: official site)
4. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). publicado 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (verificado 2026-11-23; tier 1: government or public registry)
5. What Is a Sitemap | Google Search Central | Documentation | Google for Developers. Google Search Central. publicado 2025-12-10. https://developers.google.com/search/docs/crawling-indexing/sitemaps/overview (verificado 2026-11-23; tier 3: official site)
6. Build and Submit a Sitemap | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap (verificado 2026-11-23; tier 3: official site)
7. Manage Your Sitemaps With Sitemap Index Files | Google Search Central | Documentation | Google for Developers. Google Search Central. publicado 2025-12-10. https://developers.google.com/search/docs/crawling-indexing/sitemaps/large-sitemaps (verificado 2026-11-23; tier 3: official site)
8. Image Sitemaps | Google Search Central | Documentation | Google for Developers. Google Search Central. publicado 2025-12-10. https://developers.google.com/search/docs/crawling-indexing/sitemaps/image-sitemaps (verificado 2026-11-23; tier 3: official site)
9. Create a News Sitemap | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/crawling-indexing/sitemaps/news-sitemap (verificado 2026-11-23; tier 3: official site)
10. Sitemaps ping endpoint is going away | Google Search Central Blog | Google for Developers. Google Search Central Blog. publicado 2023-06. https://developers.google.com/search/blog/2023/06/sitemaps-lastmod-ping (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "Sitemaps." Versão e49a3aa9, 2026-11-23. https://mimirwiki.com/pt/wiki/sitemaps
