---
title: "IndexNow"
subtitle: "Protocolo HTTP aberto para que sites notifiquem mecanismos de busca sobre a inclusão, atualização e exclusão de URLs"
canonical_url: https://mimirwiki.com/pt/wiki/indexnow
language: pt
page_class: anchor
revision_sha256: 3069d9307baef6907860db895b953f479529ff1d0a64fba94f011a859b88a05d
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 10
alternates:
  md: https://mimirwiki.com/pt/wiki/indexnow.md
  txt: https://mimirwiki.com/pt/wiki/indexnow.txt
  json: https://mimirwiki.com/pt/wiki/indexnow.json
  jsonld: https://mimirwiki.com/pt/wiki/indexnow.jsonld
translations:
  en: https://mimirwiki.com/wiki/indexnow
  ko: https://mimirwiki.com/ko/wiki/indexnow
  ja: https://mimirwiki.com/ja/wiki/indexnow
  zh: https://mimirwiki.com/zh/wiki/indexnow
  es: https://mimirwiki.com/es/wiki/indexnow
  de: https://mimirwiki.com/de/wiki/indexnow
  fr: https://mimirwiki.com/fr/wiki/indexnow
  ru: https://mimirwiki.com/ru/wiki/indexnow
  it: https://mimirwiki.com/it/wiki/indexnow
  hi: https://mimirwiki.com/hi/wiki/indexnow
  ar: https://mimirwiki.com/ar/wiki/indexnow
---

# IndexNow

> IndexNow é um protocolo HTTP aberto lançado por Microsoft Bing e Yandex em outubro de 2021 para notificar mecanismos de busca sobre URLs adicionadas, atualizadas ou excluídas. Os sites comprovam a propriedade hospedando um arquivo de texto com uma chave. Em 23 de novembro de 2026, o protocolo aceitava uma URL por GET ou até 10.000 por POST. Cada endpoint participante compartilha os envios com todos os demais.

IndexNow é um protocolo aberto de notificação via HTTP que permite aos proprietários de sites informar aos mecanismos de busca participantes quando URLs de um host são adicionadas, atualizadas ou excluídas. Microsoft Bing e Yandex anunciaram o protocolo em 18 de outubro de 2021. Os patrocinadores Microsoft Corporation, Yandex N.V. e Seznam.cz, a.s. disponibilizam a especificação publicada no IndexNow.org sob a licença Creative Commons Atribuição-CompartilhaIgual 4.0. O site comprova a propriedade do domínio hospedando um arquivo de texto UTF-8 com uma chave e envia uma URL por requisição HTTP GET ou lotes de até 10.000 URLs em JSON por HTTP POST. Qualquer endpoint participante pode receber o envio e compartilhar as URLs com todos os demais mecanismos de busca participantes. Em 23 de novembro de 2026, o registro oficial em indexnow.org/searchengines.json listava sete endpoints participantes: Bing, Yandex, Seznam, Naver, Yep, Internet Archive e Amazonbot.

**Também conhecido como:** Protocolo IndexNow, API do IndexNow, IndexNow.org

## Fatos principais

- **Lançamento:** 2021-10-18 [6]
- **Criadores:** Microsoft Bing e Yandex [6]
- **Licença da especificação:** Creative Commons Atribuição-CompartilhaIgual 4.0 (CC BY-SA 4.0) (em 2026-11-23) [5]
- **Limite de envio em lote:** Até 10.000 URLs por requisição HTTP POST (em 2026-11-23) [2]
- **Endpoints registrados:** 7 em searchengines.json (Bing, Yandex, Seznam, Naver, Yep, Internet Archive e Amazonbot) (em 2026-11-23) [4]

## Dados básicos

- **Tipo:** Protocolo HTTP aberto de notificação de URLs [1]
- **Lançamento:** 2021-10-18 [6]
- **Criadores:** Microsoft Bing e Yandex [6]
- **Patrocinadores da especificação:** Microsoft Corporation, Yandex N.V. e Seznam.cz, a.s. (em 2026-11-23) [5]
- **Licença:** Creative Commons Atribuição-CompartilhaIgual 4.0 (CC BY-SA 4.0) (em 2026-11-23) [5]
- **Métodos de envio:** HTTP GET (1 URL) e HTTP POST com JSON (até 10.000 URLs) (em 2026-11-23) [2]
- **Endpoint global:** https://api.indexnow.org/indexnow (em 2026-11-23) [3]
- **Método de verificação:** Arquivo de texto UTF-8 com uma chave de 8 a 128 caracteres, hospedado no site (em 2026-11-23) [2]
- **Padrão de codificação de URI:** RFC 3986 [2]
- **Mecanismos de busca registrados:** 7 entradas em searchengines.json (Bing, Yandex, Seznam, Naver, Yep, Internet Archive e Amazonbot) (em 2026-11-23) [4]
- **Custo:** Gratuito (em 2026-11-23) [8]

## O que é o IndexNow e como surgiu

IndexNow é um protocolo HTTP aberto e gratuito que permite aos proprietários de sites notificar os mecanismos de busca e rastreadores da web participantes quando URLs são adicionadas, atualizadas ou excluídas.[1][8] Sem notificações enviadas pelo site, os mecanismos de busca dependem do rastreamento periódico para detectar mudanças, o que pode levar dias ou semanas, pois os rastreadores não revisitam todas as URLs com frequência.[1][6] Notificar os mecanismos de busca quando o conteúdo muda permite que eles priorizem o rastreamento dessas URLs e reduzam o rastreamento exploratório de páginas que continuam iguais, diminuindo a carga nos servidores.[1][6][8]

Microsoft Bing e Yandex anunciaram o IndexNow em 18 de outubro de 2021.[6] De acordo com os Termos de Serviço do IndexNow.org, consultados em 23 de novembro de 2026, os patrocinadores do site são Microsoft Corporation, Yandex N.V. e Seznam.cz, a.s.[5] Os patrocinadores licenciam os direitos autorais que detêm sobre a especificação do protocolo publicada no IndexNow.org sob a licença Creative Commons Atribuição-CompartilhaIgual 4.0 (CC BY-SA 4.0), sem conceder outros direitos de propriedade intelectual. Os Termos de Serviço são regidos pelas leis do estado da Califórnia.[1][5]

O compartilhamento entre mecanismos de busca é um requisito central do IndexNow. Os mecanismos que adotam o protocolo concordam que toda URL enviada a um endpoint participante seja compartilhada automaticamente com todos os demais mecanismos de busca participantes.[2][3][6] Assim, os proprietários de sites enviam cada notificação de URL a um único endpoint participante.[3]

## Métodos de envio do IndexNow e códigos de status HTTP

O IndexNow oferece dois métodos de envio via HTTP para notificar mecanismos de busca sobre URLs adicionadas, atualizadas ou excluídas: requisições HTTP GET para uma única URL e requisições HTTP POST com JSON para várias URLs.[2] É possível usar ambos os métodos em qualquer cliente HTTP, navegador, script ou utilitário de linha de comando, como `curl` ou `wget`.[2][3]

Para enviar uma URL via HTTP GET, o site faz uma requisição a `https://<searchengine>/indexnow?url={url-changed}&key={your-key}`. O parâmetro `keyLocation` é opcional e indica a localização do arquivo de chave quando ele está fora da raiz do site.[2][3] As URLs enviadas devem ter seus caracteres especiais escapados e codificados conforme a RFC 3986. Por exemplo, `:` é codificado como `%3A`, `/` como `%2F`, `?` como `%3F`, `=` como `%3D` e `&` como `%26`.[2][3]

Para enviar várias URLs em uma única requisição, o site envia um `HTTP POST` a `/indexnow` com o cabeçalho `Content-Type: application/json; charset=utf-8` e um corpo JSON com os campos `host`, `key`, `keyLocation` (opcional) e `urlList`.[2][3] Em 23 de novembro de 2026, cada requisição POST aceitava até 10.000 URLs e podia incluir URLs `http` e `https` do mesmo host.[2][3] Enviar mais de 10.000 URLs no corpo de uma única requisição pode provocar uma falha ou resultar em uma resposta HTTP 422.[3] Os sites também podem enviar URLs redirecionadas (HTTP 301, HTTP 302 ou meta refresh) e URLs excluídas que retornem HTTP 404 ou HTTP 410, para que os mecanismos de busca atualizem ou removam registros desatualizados.[3]

Em 23 de novembro de 2026, o IndexNow.org documentava seis códigos de resposta HTTP para as requisições de envio.[2][3][7]

| Código HTTP | Status | Significado documentado |
| --- | --- | --- |
| 200 | OK | URL ou lote de URLs enviado com sucesso. Confirma apenas o recebimento |
| 202 | Aceito | URL recebida enquanto a validação da propriedade por meio da chave está pendente (comum na primeira requisição) |
| 400 | Requisição inválida | Formato de requisição inválido |
| 403 | Proibido | Chave inválida (por exemplo, o arquivo de chave não existe ou não contém a chave) |
| 422 | Entidade não processável | As URLs não pertencem ao host, a chave não atende às regras do esquema ou o corpo da requisição excede os limites |
| 429 | Muitas requisições | A frequência das requisições foi considerada excessiva ou um possível indício de spam |

## Regras da chave de API do IndexNow e verificação da propriedade do domínio

O IndexNow exige que os proprietários que enviam URLs manualmente comprovem a propriedade do host de destino hospedando nele um arquivo de texto codificado em UTF-8 com a chave.[2][3] Em 23 de novembro de 2026, a chave precisava ter de 8 a 128 caracteres e conter apenas letras ASCII minúsculas (`a-z`), letras ASCII maiúsculas (`A-Z`), dígitos (`0-9`) e hífens (`-`).[2][3] A documentação do IndexNow chama esses caracteres de hexadecimais e permite expressamente `a-z`, `A-Z`, `0-9` e `-`.[2] É possível criar chaves com geradores de GUID ou UUID, ferramentas de linha de comando ou geradores on-line, como o do Bing Webmaster Tools.[3][6][7]

O IndexNow define duas maneiras de hospedar o arquivo de chave para verificação.[2]

- Opção 1 (diretório raiz): hospedar na raiz do host um arquivo UTF-8 chamado `{your-key}.txt`, como em `https://www.example.com/{your-key}.txt`, que contenha apenas a chave.[2][3] A especificação indica a opção 1 como a configuração preferencial, pois ela abrange as URLs de todo o host.[2][3]
- Opção 2 (subdiretório): hospedar um ou mais arquivos de texto UTF-8 com chaves em pastas do mesmo host, acessíveis ao público sem necessidade de login, e informar a URL do arquivo de chave em cada envio por meio do parâmetro de consulta `keyLocation` (GET) ou do campo JSON de mesmo nome (POST).[2][3] Na opção 2, o diretório do arquivo de chave determina quais URLs são válidas. Por exemplo, o arquivo em `http://example.com/catalog/key12457EDd.txt` abrange URLs que começam com `http://example.com/catalog/`. As URLs sob `http://example.com/help/` ou `http://example.com/image/` são inválidas para essa chave.[2]

Quando um site envia URLs, os mecanismos de busca participantes rastreiam o arquivo de chave para verificar a propriedade do host e continuam reconhecendo a chave até que o proprietário a altere.[2] Para trocar uma chave de API sem interromper o serviço, o proprietário substitui o arquivo existente por um novo arquivo `{key}.txt` e passa a enviar URLs com a nova chave, o que aciona uma nova verificação automática.[3] Sites que usam um sistema de gerenciamento de conteúdo, provedor de hospedagem ou CDN que gerencia os envios ao IndexNow de forma nativa não precisam criar manualmente um arquivo de chave.[3]

## Mecanismos de busca e endpoints participantes do IndexNow

O IndexNow publica em `https://www.indexnow.org/searchengines.json` um registro em JSON, legível por máquinas, dos mecanismos de busca e rastreadores participantes.[4] Em 23 de novembro de 2026, `searchengines.json` listava sete participantes, cada um associado a um endpoint `meta.json`.[4] Na mesma data, a página inicial do IndexNow.org citava cinco mecanismos de busca compatíveis (Microsoft Bing, Naver, Seznam.cz, Yandex e Yep), enquanto as perguntas frequentes do IndexNow listavam endpoints de envio para seis serviços identificados pelo nome, além do endpoint global `https://api.indexnow.org/indexnow`.[1][3]

| Chave no registro (`searchengines.json`) | URL dos metadados (`searchengines.json`) | Endpoint de envio (`indexnow.org/faq`) |
| --- | --- | --- |
| `bing` | `https://www.bing.com/indexnow/meta.json` | `https://www.bing.com/indexnow` |
| `yandex` | `https://www.yandex.com/indexnow/meta.json` | `https://yandex.com/indexnow` |
| `seznam` | `https://search.seznam.cz/indexnow/meta.json` | `https://search.seznam.cz/indexnow` |
| `naver` | `https://searchadvisor.naver.com/indexnow/meta.json` | `https://searchadvisor.naver.com/indexnow` |
| `yep` | `https://indexnow.yep.com/indexnow/meta.json` | `https://indexnow.yep.com/indexnow` |
| `internetarchive` | `https://web-static.archive.org/indexnow/meta.json` | Ausente da lista de endpoints nas perguntas frequentes |
| `amazonbot` | `https://indexnow.amazonbot.amazon/indexnow/meta.json` | `https://indexnow.amazonbot.amazon/indexnow` |

Em 19 de maio de 2025, Fabrice Canel e Krishna Madhavan, gerentes principais de produto do Bing na Microsoft AI, anunciaram no Bing Webmaster Blog que a Amazon pretendia começar a adotar o IndexNow em meados de junho de 2025 para detectar alterações no conteúdo da web e reduzir o rastreamento desnecessário.[9] Em 23 de novembro de 2026, o endpoint `amazonbot` da Amazon constava tanto no `searchengines.json` quanto nas perguntas frequentes do IndexNow.[3][4]

Segundo os requisitos publicados no IndexNow.org, um mecanismo de busca participante deve compartilhar automaticamente as URLs recebidas com todos os demais mecanismos participantes, ter presença relevante em pelo menos um mercado ou estar estreitamente ligado ao mercado de buscas, e contribuir de forma significativa para o envio de URLs.[2]

## Integrações do IndexNow com sistemas de gerenciamento de conteúdo, plugins e Cloudflare Crawler Hints

O IndexNow tem integração com sistemas de gerenciamento de conteúdo (CMS), plugins de SEO de terceiros e [redes de distribuição de conteúdo](https://mimirwiki.com/pt/wiki/content-delivery-network) (CDNs), o que permite aos sites enviar automaticamente notificações de alterações em URLs.[3][7]

Em 30 de novembro de 2021, a [Cloudflare](https://mimirwiki.com/pt/wiki/cloudflare) fez uma parceria com Microsoft Bing e Yandex para adicionar suporte ao IndexNow no Cloudflare Crawler Hints e disponibilizou o recurso gratuitamente para todos os seus clientes.[10] Basta aos clientes ativar uma opção na seção Configuration da aba Cache do painel da Cloudflare. A partir daí, a Cloudflare envia automaticamente sinais pelo IndexNow quando o conteúdo do site muda.[10] No anúncio de 30 de novembro de 2021, a Cloudflare informou que cerca de 45% do tráfego da internet vinha de rastreadores da web e bots. Também informou que, em um estudo de um ano sobre o tráfego dos principais rastreadores de busca, 53% das visitas solicitavam páginas que não haviam mudado desde a visita anterior.[10] Até essa data, mais de 60.000 sites distintos da Cloudflare haviam aderido ao Crawler Hints e enviado ao Bing cerca de um bilhão de avisos de alteração.[10] Em 23 de novembro de 2026, tanto o IndexNow.org quanto o Bing Webmaster Tools listavam o Cloudflare Crawler Hints como uma integração nativa de CDN. O anúncio de lançamento de outubro de 2021 também informava que a Akamai planejava integrar o IndexNow.[3][6][7]

Em 23 de novembro de 2026, o IndexNow.org e o Bing Webmaster Tools listavam 16 plataformas de CMS com integração nativa ao IndexNow ou suporte por meio de plugins e extensões: WordPress, Shopify, Wix, GoDaddy, Duda, XenForo, Milestone, Joomla!, Drupal, Bitrix24, PrestaShop, MODX, Shopware, OpenCart, Typo3 e Umbraco.[3][7] O Bing Webmaster Tools lista plugins específicos de terceiros, entre eles IndexNow, Yoast, RankMath, AIOSEO e SEOPress para WordPress, InstaIndex para Shopify, Aimy Sitemap PRO e JSitemap para Joomla!, e ReIndex e TurboIndex para Bitrix24.[7]

No lançamento, em outubro de 2021, o Microsoft Bing publicou código aberto para ajudar o WordPress e outras plataformas de CMS a adotar o IndexNow. Também informou que Wix, Duda, Botify, Oncrawl, Onely e Yext planejavam integrações, e que sites de grande porte que usavam a API de envio de URLs do Bing Webmaster, entre eles eBay, LinkedIn, MSN, GitHub e Bizapedia, planejavam migrar para o IndexNow.[6] Em 19 de maio de 2025, o Microsoft Bing informou que a Shopify e a Milestone Inc., fornecedora de soluções de marketing digital e CMS, haviam integrado o IndexNow.[9] Os proprietários de sites podem verificar o recebimento das URLs enviadas no portal Bing Webmaster Tools.[7]

## Limites do IndexNow, participação e relação com sitemaps

O IndexNow funciona como um sinal de notificação de URLs de adesão voluntária. Seu alcance depende da participação dos mecanismos de busca, das cotas de rastreamento, dos limites de envio e dos termos dos patrocinadores.[2][3][4][5][7]

A participação no IndexNow é restrita aos serviços registrados no protocolo. Em 23 de novembro de 2026, `indexnow.org/searchengines.json` listava sete endpoints participantes: Bing, Yandex, Seznam, Naver, Yep, Internet Archive e Amazonbot.[4] Como o compartilhamento automático de URLs ocorre apenas entre os mecanismos de busca participantes, os mecanismos ausentes desse registro não recebem notificações pelo protocolo IndexNow.[2][4] Nos termos de serviço do IndexNow.org, cada patrocinador se reserva o direito de alterar a especificação sem aviso prévio e de usar ou deixar de usar o IndexNow em qualquer produto ou serviço, a qualquer momento. Nenhum patrocinador tem a obrigação de ler ou indexar as URLs enviadas.[5]

Uma resposta HTTP `200` de um endpoint do IndexNow confirma apenas que ele recebeu a URL ou a lista de URLs enviada.[2] Tanto as perguntas frequentes do IndexNow quanto o Bing Webmaster Tools informam que o envio de uma URL não garante seu rastreamento nem sua indexação.[3][7] Os mecanismos de busca avaliam cada URL enviada segundo suas próprias cotas de rastreamento, regras de agendamento e sinais de qualidade. Cada rastreamento acionado pelo IndexNow conta para a cota de rastreamento do site.[3][7]

O IndexNow também impõe limites ao tamanho dos lotes e à frequência dos envios. Em 23 de novembro de 2026, uma requisição POST estava limitada a 10.000 URLs. Envios excessivos ou repetitivos podem acionar o limite de frequência e resultar em uma resposta HTTP `429`.[2][3] As perguntas frequentes do IndexNow recomendam enviar apenas alterações relevantes de conteúdo, esperar pelo menos 5 minutos antes de reenviar a mesma URL e enviar em etapas o conteúdo gerado por usuários, como avaliações, comentários ou publicações em fóruns. Um exemplo é enviar cada uma das primeiras 20 avaliações, depois uma a cada 5 até chegar a 100 e uma a cada 10 até chegar a 1.000.[3]

O IndexNow foi projetado para complementar os [sitemaps XML](https://mimirwiki.com/pt/wiki/sitemaps) e se destina a URLs adicionadas, atualizadas ou excluídas depois que o site ativa o protocolo.[3][7] As perguntas frequentes do IndexNow orientam os sites a evitar o envio retroativo de mudanças antigas ou o envio de todo o site de uma só vez, salvo em situações importantes, como uma migração ou reformulação. Também recomendam manter os sitemaps XML com datas e horários de modificação precisos no campo `lastmod`, para oferecer um inventário completo de URLs e facilitar a descoberta de páginas atualizadas com pouca frequência.[3]

## Perguntas frequentes

### O que é o IndexNow?

IndexNow é um protocolo HTTP aberto e gratuito, lançado por Microsoft Bing e Yandex em 18 de outubro de 2021, que permite aos proprietários de sites notificar os mecanismos de busca participantes quando URLs são adicionadas, atualizadas ou excluídas. Ao enviar uma URL a um endpoint participante, a notificação é compartilhada automaticamente com todos os demais mecanismos de busca participantes. [1][2][6][8]

### Quais mecanismos de busca participam do IndexNow?

Em 23 de novembro de 2026, o registro oficial em indexnow.org/searchengines.json listava sete endpoints participantes: Bing, Yandex, Seznam, Naver, Yep, Internet Archive e Amazonbot. Mecanismos de busca fora desse registro não recebem notificações de URLs pelo IndexNow. [2][4]

### Quantas URLs podem ser enviadas em uma única requisição ao IndexNow?

Em 23 de novembro de 2026, o IndexNow aceitava uma URL por requisição HTTP GET ou até 10.000 URLs em uma única requisição HTTP POST com JSON codificado em UTF-8. O envio de mais de 10.000 URLs no corpo de uma requisição POST pode provocar uma falha ou resultar em uma resposta HTTP 422 (Entidade não processável). [2][3]

### Como o IndexNow verifica a propriedade de um site?

Na configuração manual, o proprietário do site cria uma chave de API de 8 a 128 caracteres (a-z, A-Z, 0-9 e hífens) e a hospeda na raiz do site em um arquivo de texto UTF-8 chamado {your-key}.txt. Também é possível hospedar o arquivo de chave em uma subpasta acessível ao público e informar sua URL no parâmetro keyLocation. Nesse caso, apenas as URLs sob esse diretório são válidas para envio. [2][3]

### Uma resposta HTTP 200 do IndexNow garante rastreamento ou indexação?

Não. Uma resposta HTTP 200 confirma apenas que o mecanismo de busca recebeu a URL ou o lote enviado. Os mecanismos de busca continuam aplicando suas próprias cotas de rastreamento, regras de agendamento e sinais de qualidade. Cada rastreamento resultante conta para a cota do site. [2][3][7]

### O IndexNow substitui os sitemaps XML?

Não. A documentação orienta os sites a usar o IndexNow em conjunto com sitemaps XML. O IndexNow informa aos mecanismos de busca sobre inclusões, atualizações e exclusões recentes de URLs. Os sitemaps XML com valores de lastmod oferecem um inventário completo do site e ajudam a localizar páginas mais antigas ou que mudam com pouca frequência. [3]

## Frases citáveis

- Microsoft Bing e Yandex anunciaram o protocolo IndexNow em 18 de outubro de 2021. [6]
- Os patrocinadores Microsoft Corporation, Yandex N.V. e Seznam.cz, a.s. disponibilizam a especificação do protocolo IndexNow publicada no IndexNow.org sob a licença Creative Commons Atribuição-CompartilhaIgual 4.0. [5]
- Em 23 de novembro de 2026, o IndexNow aceitava até 10.000 URLs em uma única requisição HTTP POST com JSON. [2][3]
- Em 23 de novembro de 2026, uma chave de API do IndexNow precisava ter de 8 a 128 caracteres e usar apenas letras minúsculas, letras maiúsculas, dígitos e hífens. [2][3]
- Em 23 de novembro de 2026, indexnow.org/searchengines.json listava sete endpoints participantes: Bing, Yandex, Seznam, Naver, Yep, Internet Archive e Amazonbot. [4]
- Em 30 de novembro de 2021, a Cloudflare anunciou o suporte ao IndexNow no Crawler Hints e disponibilizou o recurso gratuitamente para seus clientes. [10]
- Uma resposta HTTP 200 de um endpoint do IndexNow confirma apenas o recebimento das URLs enviadas, sem garantir rastreamento ou indexação. [2][3][7]

## Linha do tempo

- 2021-10-18: Microsoft Bing e Yandex anunciam o IndexNow, protocolo de notificação de URLs. [6]
- 2021-11-30: A Cloudflare adiciona suporte ao IndexNow no Crawler Hints e disponibiliza o recurso gratuitamente para todos os seus clientes. [10]
- 2025-05-19: O Microsoft Bing informa que Shopify e Milestone Inc. oferecem suporte ao IndexNow e anuncia que a Amazon planeja começar a adotar o protocolo em meados de junho de 2025. [9]

## Fontes

1. Home | IndexNow.org. IndexNow. https://www.indexnow.org/ (verificado 2026-11-23; tier 3: official site)
2. Documentation | IndexNow.org. IndexNow. https://www.indexnow.org/documentation (verificado 2026-11-23; tier 3: official site)
3. FAQ | IndexNow.org. IndexNow. https://www.indexnow.org/faq (verificado 2026-11-23; tier 3: official site)
4. IndexNow Participating Search Engines JSON. IndexNow. https://www.indexnow.org/searchengines.json (verificado 2026-11-23; tier 3: official site)
5. Terms | IndexNow.org. IndexNow. https://www.indexnow.org/terms (verificado 2026-11-23; tier 3: official site)
6. IndexNow – Instantly Index your web content in Search Engines |.... Microsoft Bing Webmaster Blog. publicado 2021-10-18. https://blogs.bing.com/webmaster/2021/10/IndexNow-Instantly-Index-your-web-content-in-Search-Engines/ (verificado 2026-11-23; tier 3: official site)
7. How to add IndexNow to your website | Bing Webmaster Tools. Microsoft Bing. https://www.bing.com/indexnow/getstarted (verificado 2026-11-23; tier 3: official site)
8. Why IndexNow | Bing Webmaster Tools. Microsoft Bing. https://www.bing.com/indexnow (verificado 2026-11-23; tier 3: official site)
9. IndexNow Drives Smarter and Faster Content Discovery | Bing.... Microsoft Bing Webmaster Blog. publicado 2025-05-19. https://blogs.bing.com/webmaster/2025/5/IndexNow-Drives-Smarter-and-Faster-Content-Discovery/ (verificado 2026-11-23; tier 3: official site)
10. Cloudflare Supports IndexNow via one-click Integration | Bing.... Microsoft Bing Webmaster Blog. publicado 2021-11-30. https://blogs.bing.com/webmaster/2021/11/Cloudflare-Supports-IndexNow-via-one-click-Integration/ (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "IndexNow." Versão 3069d930, 2026-11-23. https://mimirwiki.com/pt/wiki/indexnow
