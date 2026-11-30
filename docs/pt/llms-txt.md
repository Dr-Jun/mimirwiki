---
title: "llms.txt"
subtitle: "Proposta de arquivo Markdown que orienta agentes de IA até o conteúdo principal de um site"
canonical_url: https://mimirwiki.com/pt/wiki/llms-txt
language: pt
page_class: anchor
revision_sha256: 545b7295dc116980bb612099ed03c62ba8a5b70a0dace06fd1d82a286834912e
date_modified: 2026-11-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/pt/wiki/llms-txt.md
  txt: https://mimirwiki.com/pt/wiki/llms-txt.txt
  json: https://mimirwiki.com/pt/wiki/llms-txt.json
  jsonld: https://mimirwiki.com/pt/wiki/llms-txt.jsonld
translations:
  en: https://mimirwiki.com/wiki/llms-txt
  ko: https://mimirwiki.com/ko/wiki/llms-txt
  ja: https://mimirwiki.com/ja/wiki/llms-txt
  zh: https://mimirwiki.com/zh/wiki/llms-txt
  es: https://mimirwiki.com/es/wiki/llms-txt
  de: https://mimirwiki.com/de/wiki/llms-txt
  fr: https://mimirwiki.com/fr/wiki/llms-txt
  ru: https://mimirwiki.com/ru/wiki/llms-txt
  it: https://mimirwiki.com/it/wiki/llms-txt
  hi: https://mimirwiki.com/hi/wiki/llms-txt
  ar: https://mimirwiki.com/ar/wiki/llms-txt
---

# llms.txt

> llms.txt é uma proposta de convenção para a web. O arquivo Markdown, geralmente disponível em /llms.txt, oferece aos agentes de IA uma visão geral do site e links para versões simplificadas em Markdown de suas principais páginas. Jeremy Howard publicou a proposta em 2024-09-03 e lançou a versão 2 em agosto de 2026. A proposta está aberta à comunidade, e a publicação do arquivo é opcional.

llms.txt é uma proposta de convenção para a web segundo a qual um site publica um arquivo Markdown chamado llms.txt. O arquivo oferece aos grandes modelos de linguagem e aos agentes de IA uma visão geral concisa do site e links para conteúdos mais detalhados em um formato adequado a esses modelos. Jeremy Howard publicou a proposta em 2024-09-03 no site llmstxt.org e lançou uma segunda versão, a v2, em agosto de 2026. O arquivo pode ficar na raiz do site (/llms.txt) ou em qualquer subcaminho e segue uma ordem fixa de seções que analisadores sintáticos convencionais conseguem interpretar. O site llmstxt.org apresenta llms.txt como uma proposta aberta a contribuições da comunidade.

**Também conhecido como:** /llms.txt, O arquivo /llms.txt, Proposta llms.txt

## Fatos principais

- **Primeira publicação:** 2024-09-03 [1]
- **Versão atual:** v2 (agosto de 2026) (em 2026-11-21) [2]
- **Autor:** Jeremy Howard [1]
- **Conteúdo obrigatório:** Um cabeçalho H1 com o nome do projeto ou do site [1]
- **Localização:** /llms.txt na raiz do site ou em qualquer subcaminho [1]

## Dados básicos

- **Tipo:** Proposta de convenção para a web para um arquivo Markdown que serve de guia a LLMs e agentes de IA [1]
- **Autor:** Jeremy Howard [1]
- **Primeira publicação:** 2024-09-03 [1]
- **Versão atual:** v2 (agosto de 2026) (em 2026-11-21) [2]
- **Nome do arquivo:** llms.txt [1]
- **Localização:** Raiz do site (/llms.txt) ou qualquer subcaminho, como /docs/llms.txt [1]
- **Formato:** Markdown com ordem fixa de seções [1]
- **Conteúdo obrigatório:** Um cabeçalho H1 com o nome do projeto ou do site [1]
- **Descoberta:** Relações de link alternate (tipo text/markdown) e describedby [1]
- **Estado:** Proposta aberta a contribuições da comunidade [1]
- **Repositório:** github.com/AnswerDotAI/llms-txt (licença Apache-2.0) [3]
- **Ferramenta de referência:** Pacote Python llms-txt com o comando llms_txt2ctx [4]

## O que é llms.txt

llms.txt é uma proposta de arquivo [Markdown](https://mimirwiki.com/pt/wiki/markdown) que um site publica para oferecer aos grandes modelos de linguagem (LLMs) e aos agentes de IA um guia conciso de seu conteúdo.[1] A proposta parte da ideia de que as páginas da web são projetadas para leitores humanos. Em uma página HTML, as informações aparecem cercadas por elementos de navegação, publicidade e scripts, e a maioria dos sites é grande demais para caber na janela de contexto de um modelo.[1] Por isso, um arquivo llms.txt reúne em um só lugar informações básicas, orientações e links para arquivos Markdown mais detalhados.[1]

A proposta llms.txt tem duas partes. A primeira é o próprio arquivo `llms.txt`. A segunda é uma versão simplificada em Markdown de cada página que um agente possa precisar consultar, servida no mesmo URL da página original com a extensão `.md`.[1] A ideia é que os agentes leiam ou pesquisem no arquivo llms.txt, encontrem o que precisam e sigam os links pertinentes, de modo que os detalhes sejam recuperados apenas sob demanda.[1]

Jeremy Howard publicou a proposta llms.txt em 2024-09-03 e lançou uma versão revisada do texto, identificada como v2, em agosto de 2026.[1][2] A proposta é mantida no repositório AnswerDotAI/llms-txt no GitHub, sob a licença Apache-2.0.[3] Segundo a proposta, os arquivos llms.txt são usados principalmente em documentação de software.[1]

## Formato do arquivo llms.txt

Um arquivo llms.txt é escrito em Markdown e contém os seguintes elementos, em ordem fixa.[1]

- Uma marca de ordem de bytes (BOM) opcional
- Um cabeçalho H1 com o nome do projeto ou do site, que é o único elemento obrigatório
- Um bloco de citação com um breve resumo do projeto
- Zero ou mais seções em Markdown com informações mais detalhadas, que podem usar qualquer elemento exceto cabeçalhos
- Zero ou mais seções introduzidas por cabeçalhos H2, cada uma com uma lista de links para informações adicionais

Cada entrada em uma lista de links de llms.txt é um hiperlink Markdown no formato `[nome](url)`, que pode ser seguido por dois-pontos e observações sobre o arquivo vinculado.[1] Uma seção intitulada `Optional` reúne links secundários que um agente pode ignorar quando precisa de um contexto mais curto. Na v2, isso é apenas uma convenção, pois a ferramenta que atribuía um comportamento específico à seção deixou de fazer parte da proposta.[1][2]

A proposta adota Markdown em vez de um formato estruturado como XML porque os arquivos se destinam à leitura por modelos de linguagem e agentes. A estrutura fixa ainda permite o processamento com analisadores sintáticos convencionais e expressões regulares.[1]

## Localização e descoberta de llms.txt

Um arquivo llms.txt pode ficar na raiz de um site, em `/llms.txt`, ou em qualquer subcaminho, como `/docs/llms.txt`. Cada arquivo abrange os URLs sob o caminho em que está localizado. Quando mais de um arquivo se aplica, os agentes devem usar o mais específico.[1] A primeira versão da proposta permitia subcaminhos sem definir seu alcance. A v2 acrescentou essa regra.[2]

Para páginas individuais, a proposta llms.txt pede uma versão em Markdown no mesmo URL, seja acrescentando `.md` (`page.html.md`), seja substituindo a extensão (`page.md`). URLs sem nome de arquivo usam `index.html.md` ou `index.md`.[1] A primeira versão especificava apenas a forma com `.md` acrescentado.[2]

A versão 2 acrescentou a descoberta por meio de relações de link padronizadas. Um link com `rel="alternate"` e `type="text/markdown"` aponta para a versão em Markdown de uma página, enquanto `rel="describedby"` aponta para o arquivo llms.txt que a abrange. Ambas as relações podem ser declaradas em elementos HTML `link` ou em um cabeçalho HTTP `Link`.[1][2] Os tipos de relação `alternate` e `describedby` constam no registro de relações de link da IANA.[9] A proposta dispensa o prefixo de caminho `/.well-known/`, definido pela RFC 8615, porque os URIs desse tipo só existem na raiz da origem, enquanto muitos autores controlam apenas um caminho em um host compartilhado.[1][8]

## Diferenças entre llms.txt, robots.txt e sitemap.xml

llms.txt e [robots.txt](https://mimirwiki.com/pt/wiki/robots-txt) têm finalidades distintas. O Protocolo de Exclusão de Robôs (Robots Exclusion Protocol), publicado pela IETF como RFC 9309 em setembro de 2022, permite que os responsáveis por um serviço controlem como os rastreadores podem acessar seu conteúdo.[7] A proposta llms.txt atribui o controle de acesso ao robots.txt e descreve o conteúdo do llms.txt como informação consultada sob demanda, quando um agente precisa saber mais sobre um assunto para ajudar um usuário.[1]

llms.txt também difere de um [sitemap](https://mimirwiki.com/pt/wiki/sitemaps), que lista todas as páginas indexáveis do site destinadas à leitura por pessoas. A proposta apresenta três motivos pelos quais um sitemap não substitui llms.txt. Em geral, o sitemap não lista as versões das páginas adequadas à leitura por LLMs, não inclui URLs de sites externos e costuma abranger um conjunto de documentos grande demais para uma janela de contexto.[1] A proposta descreve llms.txt como uma visão geral que reúne conteúdo selecionado.[1]

O autor previa que llms.txt seria útil sobretudo para inferência, ou seja, no momento em que uma pergunta é respondida, e não para o treinamento de modelos. O texto da v2 informa que esse tem sido o uso do arquivo.[1]

## Adoção e ferramentas de llms.txt

O texto da v2 da proposta llms.txt, escrito por seu autor, afirma que milhares de sites publicam um arquivo llms.txt e que a OpenAI, a Anthropic e a API Gemini do Google disponibilizam esse arquivo em suas documentações para desenvolvedores.[1] O texto cita Mintlify, GitBook, Yoast SEO, AIOSEO e Wix entre as plataformas e os plugins que podem gerar o arquivo automaticamente.[1]

A documentação da Mintlify informa que a plataforma hospeda um arquivo llms.txt na raiz de cada projeto de documentação e também gera um arquivo chamado `llms-full.txt`.[10] O nome `llms-full.txt` vem de plataformas como essa e não consta da proposta em llmstxt.org.[1][10] Um exemplo publicado é o site de documentação do [Model Context Protocol](https://mimirwiki.com/pt/wiki/model-context-protocol), que disponibiliza um índice de suas páginas em `modelcontextprotocol.io/llms.txt`.[11]

O site llmstxt.org documenta o pacote Python `llms-txt`, que inclui uma ferramenta de linha de comando chamada `llms_txt2ctx`. Ela interpreta o arquivo llms.txt e gera a partir dele um arquivo de contexto em XML.[4] A primeira versão da proposta descrevia essa ferramenta. Na v2, a expansão de contexto deixou de fazer parte da proposta.[2]

## Estado e limitações de llms.txt

llms.txt é uma proposta. O site llmstxt.org descreve a especificação como aberta a contribuições da comunidade e mantém uma visão geral informal em um repositório público no GitHub.[1] A documentação do Lighthouse do Chrome, atualizada pela última vez em 2026-05-05, descreve llms.txt como uma convenção emergente. O Lighthouse considera a auditoria de llms.txt não aplicável quando o site retorna o código 404 para o arquivo, pois sua publicação é opcional. A auditoria só sinaliza a página se ocorrer um erro de servidor ao tentar obter o arquivo.[5]

A publicação de llms.txt é opcional para os recursos de pesquisa com IA do Google. A documentação da Central da Pesquisa Google, atualizada pela última vez em 2025-12-10, afirma que os responsáveis por sites podem aparecer nas Visões gerais criadas por IA (AI Overviews) ou no Modo IA (AI Mode) sem criar novos arquivos legíveis por máquina ou arquivos de texto para IA.[6]

llms.txt complementa outras convenções da web. O controle das permissões de rastreamento continua a cargo de robots.txt, e a indexação exaustiva de páginas é função do sitemap.[1][7] A proposta observa que um arquivo llms.txt pode fazer referência à marcação de dados estruturados usada no site para ajudar os modelos a interpretá-la em seu contexto.[1]

## Perguntas frequentes

### O que é llms.txt?

llms.txt é uma proposta de arquivo Markdown que um site publica para oferecer aos agentes de IA uma visão geral concisa do site e links para conteúdos mais detalhados. Jeremy Howard publicou a proposta em 2024-09-03. [1]

### Onde fica o arquivo llms.txt?

Na raiz, em /llms.txt, ou em qualquer subcaminho, como /docs/llms.txt. Cada arquivo abrange os URLs sob seu caminho. Quando vários arquivos se aplicam, prevalece o mais específico. [1]

### llms.txt é um padrão oficial da web?

O site llmstxt.org descreve llms.txt como uma proposta aberta a contribuições da comunidade. A documentação do Lighthouse do Chrome, atualizada pela última vez em 2026-05-05, considera llms.txt uma convenção emergente e trata o arquivo como opcional. [1][5]

### Qual é a diferença entre llms.txt e robots.txt?

robots.txt, especificado na RFC 9309, informa aos rastreadores que tipo de acesso ao site é permitido. llms.txt reúne conteúdo selecionado para que um agente encontre as informações principais do site sob demanda. [1][7]

### O Google exige llms.txt para as Visões gerais criadas por IA ou o Modo IA?

Não. A documentação da Central da Pesquisa Google, atualizada pela última vez em 2025-12-10, informa que novos arquivos legíveis por máquina e arquivos de texto para IA são dispensáveis para aparecer nesses recursos. [6]

### O que mudou na v2 de llms.txt?

A versão 2, publicada em agosto de 2026, acrescentou a descoberta por meio das relações de link alternate e describedby, passou a aceitar dois formatos de URL para as versões em Markdown das páginas, definiu o alcance de um arquivo em um subcaminho e retirou da proposta a ferramenta de expansão de contexto. [2]

## Frases citáveis

- Jeremy Howard publicou a proposta llms.txt em 2024-09-03. [1]
- A versão 2 da proposta llms.txt foi publicada em agosto de 2026. [2]
- O único elemento obrigatório de um arquivo llms.txt é um cabeçalho H1 com o nome do projeto ou do site. [1]
- Um arquivo llms.txt pode ficar na raiz de um site ou em qualquer subcaminho e abrange os URLs sob o caminho em que está localizado. [1]
- A versão 2 da proposta llms.txt recomenda as relações de link alternate, com o tipo text/markdown, e describedby para descoberta. [1]
- A documentação do Lighthouse do Chrome, atualizada pela última vez em 2026-05-05, descreve a publicação de um arquivo llms.txt como opcional. [5]
- A documentação da Central da Pesquisa Google afirma que novos arquivos legíveis por máquina e arquivos de texto para IA são dispensáveis para aparecer nas Visões gerais criadas por IA ou no Modo IA. [6]
- A proposta llms.txt é mantida no repositório AnswerDotAI/llms-txt no GitHub, sob a licença Apache-2.0. [3]

## Linha do tempo

- 2024-09-03: Jeremy Howard publica a proposta llms.txt. [1]
- 2026-08: É publicada a versão 2 da proposta llms.txt. [2]

## Fontes

1. The /llms.txt file, v2 – llms-txt. llmstxt.org. publicado 2024-09-03. https://llmstxt.org/ (verificado 2026-11-21; tier 3: official site)
2. Changes – llms-txt. llmstxt.org. publicado 2026-08. https://llmstxt.org/changes.html (verificado 2026-11-21; tier 3: official site)
3. GitHub - AnswerDotAI/llms-txt: The /llms.txt file, helping language models use your website. AnswerDotAI (GitHub). https://github.com/AnswerDotAI/llms-txt (verificado 2026-11-21; tier 3: official site)
4. Python module & CLI – llms-txt. llmstxt.org. https://llmstxt.org/intro.html (verificado 2026-11-21; tier 3: official site)
5. llms.txt | Lighthouse | Chrome for Developers. Google (Chrome for Developers). publicado 2026-05-05. https://developer.chrome.com/docs/lighthouse/agentic-browsing/llms-txt (verificado 2026-11-21; tier 3: official site)
6. AI Features and Your Website | Google Search Central | Documentation | Google for Developers. Google Search Central. publicado 2025-12-10. https://developers.google.com/search/docs/appearance/ai-features (verificado 2026-11-21; tier 3: official site)
7. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). publicado 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (verificado 2026-11-21; tier 1: government or public registry)
8. RFC 8615: Well-Known Uniform Resource Identifiers (URIs). Internet Engineering Task Force (IETF). publicado 2019-05. https://www.rfc-editor.org/rfc/rfc8615.txt (verificado 2026-11-21; tier 1: government or public registry)
9. Link Relations. Internet Assigned Numbers Authority (IANA). publicado 2026-06-12. https://www.iana.org/assignments/link-relations/link-relations.xhtml (verificado 2026-11-21; tier 1: government or public registry)
10. llms.txt - Mintlify. Mintlify. https://www.mintlify.com/docs/ai/llmstxt (verificado 2026-11-21; tier 3: official site)
11. Model Context Protocol (llms.txt documentation index). Model Context Protocol project. https://modelcontextprotocol.io/llms.txt (verificado 2026-11-21; tier 3: official site)

## Citar esta página

Mimirwiki. "llms.txt." Versão 545b7295, 2026-11-21. https://mimirwiki.com/pt/wiki/llms-txt
