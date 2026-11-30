---
title: "Markdown"
subtitle: "Linguagem leve de marcação em texto simples, tipo de mídia text/markdown e especificações padronizadas como CommonMark e GFM"
canonical_url: https://mimirwiki.com/pt/wiki/markdown
language: pt
page_class: anchor
revision_sha256: 8c20b02e2d7da68fe9d13cb75ff14d6e0d99e9382c6b5434e93f6d30be5c529b
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/markdown.md
  txt: https://mimirwiki.com/pt/wiki/markdown.txt
  json: https://mimirwiki.com/pt/wiki/markdown.json
  jsonld: https://mimirwiki.com/pt/wiki/markdown.jsonld
translations:
  en: https://mimirwiki.com/wiki/markdown
  ko: https://mimirwiki.com/ko/wiki/markdown
  ja: https://mimirwiki.com/ja/wiki/markdown
  zh: https://mimirwiki.com/zh/wiki/markdown
  es: https://mimirwiki.com/es/wiki/markdown
  de: https://mimirwiki.com/de/wiki/markdown
  fr: https://mimirwiki.com/fr/wiki/markdown
  ru: https://mimirwiki.com/ru/wiki/markdown
  it: https://mimirwiki.com/it/wiki/markdown
  hi: https://mimirwiki.com/hi/wiki/markdown
  ar: https://mimirwiki.com/ar/wiki/markdown
---

# Markdown

> Markdown é uma linguagem leve de marcação criada em 2004 por John Gruber, com contribuições de Aaron Swartz, para escrever texto simples legível e convertê-lo em HTML. Entre suas variantes estão CommonMark e GitHub Flavored Markdown. A IETF registrou o tipo de mídia text/markdown no RFC 7763 em março de 2016. Propostas como llms.txt usam Markdown para fornecer documentação a agentes de IA.

Markdown é uma linguagem leve de marcação e uma família de sintaxes de formatação em texto simples que permitem converter texto legível em linguagens formais de marcação, como HTML. John Gruber desenvolveu o Markdown em 2004 com contribuições substanciais de Aaron Swartz e publicou uma descrição da sintaxe e um conversor em Perl chamado Markdown.pl sob uma licença de código aberto do tipo BSD. Como a descrição original deixava ambiguidades sintáticas e as implementações divergiam entre si, a especificação CommonMark foi lançada em 2014 para definir regras inequívocas de análise sintática. Em março de 2016, a Internet Engineering Task Force (IETF) registrou o tipo de mídia text/markdown no RFC 7763 e publicou orientações complementares no RFC 7764. Dialetos como o GitHub Flavored Markdown (GFM) ampliam o CommonMark com recursos como tabelas e listas de tarefas. Convenções da Web como llms.txt usam Markdown para fornecer documentação estruturada a grandes modelos de linguagem e agentes de IA.

**Também conhecido como:** text/markdown, CommonMark, GFM, GitHub Flavored Markdown

## Fatos principais

- **Criador:** John Gruber (com contribuições de Aaron Swartz) [2]
- **Lançamento inicial:** 2004 (Markdown 1.0.1 lançado em 17 de dezembro de 2004) [3]
- **Tipo de mídia MIME:** text/markdown (RFC 7763, março de 2016) [1]
- **Especificação formal de base:** CommonMark (lançado em 2014) [5]
- **Principal dialeto estendido:** GitHub Flavored Markdown (GFM), versão 0.29-gfm (6 de abril de 2019) (em 2026-11-23) [6]

## Dados básicos

- **Tipo:** Linguagem leve de marcação e sintaxe de formatação em texto simples [1]
- **Criador:** John Gruber (com contribuições substanciais de Aaron Swartz) [2]
- **Lançamento inicial:** 2004 [2]
- **Conversor original:** Markdown.pl 1.0.1 (Perl, 18 KB, 17 de dezembro de 2004, licença de código aberto do tipo BSD) [3]
- **Tipo de mídia MIME:** text/markdown (parâmetro obrigatório: charset, parâmetro opcional: variant) [1]
- **Documentos da IETF:** RFC 7763 e RFC 7764 (informativos, março de 2016, de autoria de S. Leonard) [2]
- **Especificação de base:** CommonMark (lançado em 2014, redigido por John MacFarlane) [7]
- **Implementações de referência:** cmark (C) e commonmark.js (JavaScript), sob licença BSD [7]
- **Mantenedores do CommonMark:** John MacFarlane, Martin Woodward, Jeff Atwood (em 2026-11-23) [5]
- **Especificação do GFM:** Versão 0.29-gfm (6 de abril de 2019), superconjunto estrito do CommonMark (em 2026-11-23) [6]
- **Convenção da Web para IA:** Usado na proposta llms.txt (arquivo /llms.txt e versões .md das páginas) [8]

## Origens e princípios de design do Markdown

O Markdown foi desenvolvido em 2004 por John Gruber, com contribuições substanciais de Aaron Swartz.[2][5] Gruber definiu o Markdown como uma sintaxe de formatação em texto simples e uma ferramenta escrita em Perl (`Markdown.pl`) que converte essa formatação em HTML estruturalmente válido.[3] O Markdown 1.0.1 (18 KB) foi publicado em 17 de dezembro de 2004 como software livre sob uma licença de código aberto do tipo BSD e foi a última atualização do `Markdown.pl`.[3][5]

O `Markdown.pl` exigia Perl 5.6.0 ou posterior e o módulo padrão `Digest::MD5`.[3] Por padrão, o conversor gerava tags no estilo XHTML para elementos vazios. Os autores podiam configurar a saída em HTML 4 com a opção de linha de comando `--html4tags` ou com a tag contêiner `MTMarkdownOptions` no Movable Type.[3] Entre os primeiros ambientes compatíveis documentados por Gruber estavam Movable Type 2.6 ou posterior (com integração opcional do SmartyPants 1.5 ou posterior para aspas tipográficas, travessões e reticências), Blosxom 2.0 ou posterior, BBEdit 6.1 ou posterior no Mac OS X (e BBEdit 5.1 ou posterior com MacPerl 5.6.1 no Mac OS 8.6 ou posterior), além da execução pela linha de comando do Unix.[3] Gruber também creditou a Aaron Swartz os comentários sobre a sintaxe, os testes e o utilitário `html2text`, agradeceu a Nathaniel Irons, Dan Benjamin, Daniel Bogan e Jason Perkins pelos comentários e mencionou a adaptação do Markdown para PHP feita por Michel Fortin.[3]

A legibilidade é o principal objetivo do Markdown. Um documento formatado deve poder ser publicado diretamente como texto simples, sem dar a impressão de conter instruções de formatação.[3][4] Gruber citou a influência de filtros anteriores de conversão de texto em HTML, como Setext, atx, Textile, reStructuredText, Grutatext e EtText. As convenções de e-mails em texto simples foram sua principal fonte de inspiração.[4] Gruber descreveu o HTML como um formato de publicação e o Markdown como um formato de escrita cuja sintaxe abrange um pequeno subconjunto das tags HTML.[1][4] Segundo o RFC 7764, Gruber criou o Markdown como um formato informal após dificuldades com o processamento estrito de XML e XHTML em feeds de sindicação. O documento faz referência ao experimento mental de Mark Pilgrim em que um trecho de XHTML inválido em uma publicação de blog causava problemas em outros sites por meio de trackbacks.[2] Comparando a Lei de Postel com a exigência de erros fatais do XML 1.0, o Markdown original rejeita o conceito de sintaxe inválida e funciona sem um órgão de padronização responsável.[1][2]

## Sintaxe do Markdown e HTML em linha

O Markdown usa caracteres imprimíveis de pontuação escolhidos para sugerir visualmente suas funções estruturais. Na sintaxe original, esses caracteres se limitam aos caracteres imprimíveis do US-ASCII.[1][4] A sintaxe divide os documentos em elementos de bloco (parágrafos, títulos, citações em bloco, listas, blocos de código e linhas horizontais ou separadores temáticos) e elementos em linha (links, ênfase, ênfase forte, trechos de código, imagens, links automáticos e escapes com barra invertida).[4][6]

| Elemento | Sintaxe original do Markdown | Acréscimos ou esclarecimentos do CommonMark |
| --- | --- | --- |
| Parágrafos | Uma ou mais linhas consecutivas separadas por linhas em branco. Admite quebras de linha manuais no texto-fonte | Mesma regra. Linhas em branco contêm apenas espaços ou tabulações |
| Quebras de linha explícitas | Dois ou mais espaços no fim da linha, seguidos de uma quebra de linha | Permite também uma barra invertida no fim da linha |
| Títulos | Estilo Setext (sublinhado com `=` para H1 ou `-` para H2) e estilo ATX (de 1 a 6 caracteres `#` no início da linha) | Padroniza as regras de espaços em branco e de precedência entre blocos |
| Citações em bloco | Prefixo `>` no estilo de e-mail. Admite omitir o prefixo em linhas de continuação, aninhar citações e incluir blocos | Blocos com `>` separados por linhas em branco permanecem como citações distintas |
| Listas não ordenadas | `*`, `+` ou `-` seguido de espaço em branco | A troca do caractere marcador inicia uma nova lista |
| Listas ordenadas | Números seguidos de `.` (os números do texto-fonte são ignorados na saída em HTML) | Permite os delimitadores `.` e `)`, preserva a numeração inicial e inicia uma nova lista quando o delimitador muda |
| Blocos de código | Linhas recuadas com quatro espaços ou uma tabulação | Admite blocos de código delimitados por acentos graves ou tils |

Para marcações fora da sintaxe do Markdown, os autores podem escrever HTML bruto diretamente no documento sem trocar de delimitadores.[4] No Markdown original, os elementos HTML de bloco (como `div`, `table`, `pre` e `p`) devem ser separados do texto ao redor por linhas em branco e não podem ter recuo inicial. A sintaxe Markdown no interior desses elementos fica sem processamento.[4] Elementos HTML em linha (como `span`, `cite` e `del`) podem aparecer dentro de parágrafos, itens de lista ou títulos, e a sintaxe Markdown no interior desses elementos é processada.[4]

O Markdown também aplica automaticamente o escape ao sinal de menor que e ao e comercial.[4] Quando o e comercial faz parte de uma entidade HTML existente, como `&copy;`, ou quando os sinais de menor e maior delimitam uma tag HTML, o Markdown preserva esses caracteres. Nos demais casos, os sinais de menor que e os ees comerciais literais são convertidos em entidades HTML.[4] Em trechos de código em linha e blocos de código Markdown, os sinais de menor e maior e os ees comerciais sempre passam por escape automático.[4]

## Registro do tipo de mídia do Markdown (RFC 7763 e RFC 7764)

O conteúdo em Markdown recebeu um tipo de mídia MIME oficial, `text/markdown`, quando a Internet Engineering Task Force (IETF) publicou o RFC 7763 em março de 2016.[1] Redigido por S. Leonard, da Penango, Inc., como um RFC informativo, o RFC 7763 define `text/markdown` para identificar documentos Markdown em elaboração em sistemas compatíveis com MIME, com inspiração em `text/troff` (RFC 4263).[1] O RFC 7763 descreve os editores com visualização em tempo real em tela dividida como um caso de uso central e cita a interoperabilidade entre editores para desktop (MarkdownPad, MultiMarkdown Composer), ferramentas de navegador (Dillinger, Markable), componentes integrados à Web (Discourse, GitHub) e editores de texto de uso geral (emacs, vi, Bloco de Notas).[1]

O RFC 7763 define um parâmetro obrigatório e outro opcional para o tipo de mídia `text/markdown`.[1] O parâmetro `charset` é obrigatório conforme a seção 4.2.1 do RFC 6838 e não tem valor padrão, pois as regras do Markdown original operam sobre caracteres e não exigem uma codificação específica.[1] O parâmetro opcional `variant` contém um identificador em US-ASCII sem distinção entre maiúsculas e minúsculas, que indica o dialeto Markdown pretendido. Os destinatários podem aplicar a variante indicada ou ignorá-la, e os nomes das variantes podem ser registrados no registro de variantes de Markdown da IANA, estabelecido na seção 6.1 do RFC 7763.[1]

O RFC 7764, documento informativo complementar de S. Leonard publicado junto com o RFC 7763 em março de 2016, documenta os princípios de design do Markdown, as estratégias de armazenamento local e os modelos de registro de variantes.[2] O RFC 7764 apresenta seis estratégias para preservar localmente os metadados do tipo de mídia e de seus parâmetros: mapeá-los para nomes e atributos de arquivos, armazenar cabeçalhos em arquivos adjacentes, acrescentar cabeçalhos MIME ao conteúdo, criar scripts locais em lote, pré-processar o Markdown e recorrer ao contexto. Também descreve práticas específicas para Subversion e Git.[2] O documento fornece modelos de registro para oito sintaxes comuns de Markdown: MultiMarkdown, GitHub-Flavored Markdown, Pandoc, Fountain (Fountain.io), CommonMark, `kramdown-rfc2629` (Markdown para RFCs), `rfc7328` (Pandoc2rfc) e PHP Markdown Extra.[2]

O RFC 7763 observa que o Markdown exibido apenas como texto simples apresenta riscos limitados à segurança quando os editores de texto tratam adequadamente os caracteres de controle, inclusive os caracteres Unicode que alteram a direção do texto.[1] Quando convertido para um formato de destino como HTML, o Markdown passa a estar sujeito aos riscos de segurança desse formato, como execução de scripts, redirecionamentos, downloads de conteúdo remoto e transmissão de informações de identificação pessoal. Também pode incorporar trechos de marcação formal bruta que exigem análise e sanitização.[1]

## Especificação CommonMark para Markdown

O CommonMark é uma especificação formal e inequívoca da sintaxe Markdown, lançada em 2014 para lidar com divergências na análise sintática entre implementações.[5] A descrição original da sintaxe de Gruber deixava casos limítrofes sem especificação, como o recuo de sublistas, as linhas em branco antes de citações em bloco, títulos ou blocos de código recuados, as regras de listas compactas e espaçadas, a mistura de marcadores de lista e a precedência entre elementos de bloco e em linha.[5][6] Os primeiros desenvolvedores de implementações consultavam o `Markdown.pl`, que continha erros e não recebia atualizações desde 17 de dezembro de 2004.[5] Na década seguinte, dezenas de implementações em várias linguagens de programação divergiram. Com isso, documentos idênticos passaram a ser exibidos de formas diferentes em sistemas como as wikis do GitHub e o Pandoc, sem gerar erros de sintaxe.[5][6] Os testes com o MDTest tornaram-se obsoletos, enquanto o BabelMark 2 e o Babelmark 3 comparavam os resultados de mais de 20 implementações.[5][7]

A iniciativa CommonMark foi lançada em 2014 por John MacFarlane (Pandoc), David Greenspan (Meteor), Vicent Marti (GitHub), Neil Williams (Reddit), Benjamin Dumke-von der Ehe (Stack Overflow / Stack Exchange) e Jeff Atwood (Discourse).[5][7] John MacFarlane redigiu a especificação com base em sua experiência na manutenção de `pandoc`, `peg-markdown` e `lunamark`. Kārlis Gaņģis contribuiu para as regras de ênfase, links e imagens.[7] Em 23 de novembro de 2026, o site `commonmark.org` listava John MacFarlane, Martin Woodward (GitHub) e Jeff Atwood como mantenedores.[5]

A especificação CommonMark é redigida em `spec.txt` como uma descrição declarativa dos elementos estruturais sob a perspectiva de quem escreve o documento.[7] Toda sequência de pontos de código Unicode constitui um documento CommonMark válido. Por segurança, `U+0000` é substituído pelo caractere de substituição Unicode `U+FFFD`.[6] Quando os espaços em branco definem a estrutura de blocos, as tabulações avançam até a próxima posição de tabulação, com intervalos de quatro caracteres. As tabulações internas são preservadas literalmente.[6] O CommonMark define um modelo de análise sintática em duas fases. A primeira determina a estrutura de blocos, incluindo blocos terminais, como títulos, parágrafos, separadores temáticos, blocos de código, blocos HTML e definições de referências de links, e blocos contêineres, como citações em bloco e listas. A segunda determina a estrutura dos elementos em linha. Os indicadores de estrutura de bloco sempre têm precedência sobre os indicadores de elementos em linha.[6]

Entre as diferenças documentadas em relação ao Markdown original, o CommonMark permite escapes com barra invertida para todos os símbolos de pontuação ASCII, aceita uma barra invertida no fim da linha para indicar uma quebra de linha explícita e admite títulos de links entre aspas simples tanto em links em linha quanto em links por referência. Também revisa as regras de blocos HTML para evitar retrocessos custosos durante a análise sintática, mantém como citações distintas os blocos com `>` separados por linhas em branco, inicia uma nova lista quando mudam os marcadores ou os delimitadores de listas ordenadas, preserva a numeração inicial das listas ordenadas e admite blocos de código delimitados por acentos graves ou tils.[7] O repositório da especificação (`github.com/commonmark/commonmark-spec`) inclui mais de 500 testes de conformidade que apresentam lado a lado o Markdown e o HTML correspondente. Os testes podem ser executados por meio de `test/spec_tests.py` e são exportados em JSON pelo pacote npm `commonmark-spec`. O repositório também inclui implementações de referência em C (`cmark`) e JavaScript (`commonmark.js`) sob licença BSD.[7] Em 23 de novembro de 2026, o site `commonmark.org` listava Discourse, GitHub, GitLab, Reddit, Qt, Stack Overflow / Stack Exchange e Swift entre os sites e projetos que haviam adotado o CommonMark.[5]

## GitHub Flavored Markdown (GFM)

O GitHub Flavored Markdown (GFM) é o dialeto de Markdown aceito para conteúdo de usuários no GitHub.com e no GitHub Enterprise.[6] Em 23 de novembro de 2026, a especificação formal do GFM era a versão 0.29-gfm, datada de 6 de abril de 2019 e baseada na especificação CommonMark de John MacFarlane.[6] O GFM é definido como um superconjunto estrito do CommonMark. Mantém o modelo de análise sintática em duas fases para blocos e elementos em linha, com extensões para o conteúdo de usuários do GitHub.[6]

A especificação do GFM define cinco extensões formais ao CommonMark:[6]

- Tabelas (seção 4.10), que acrescentam uma sintaxe para tabelas estruturadas como blocos terminais
- Itens de lista de tarefas (seção 5.3), que estendem os itens de lista do tipo contêiner para incluir caixas de seleção
- Texto tachado (seção 6.5), que acrescenta formatação em linha para indicar texto excluído
- Extensão de links automáticos (seção 6.9), que amplia o reconhecimento de links automáticos em relação ao CommonMark básico
- HTML bruto não permitido (seção 6.11), que filtra determinadas tags HTML brutas durante a renderização

Após a conversão do conteúdo GFM em HTML, o GitHub.com e o GitHub Enterprise aplicam etapas adicionais de pós-processamento e sanitização para manter a segurança e a consistência da exibição na plataforma.[6] O GitHub-Flavored Markdown também figura entre os oito modelos de registro de variantes documentados no RFC 7764.[2]

## Uso do Markdown em publicações e na proposta llms.txt

O Markdown é usado em grandes plataformas da Web, como Reddit, Stack Overflow, GitHub, GitLab e Discourse. Também é usado fora da Web em livros, artigos, apresentações de slides, cartas, notas de aula, textos acadêmicos, roteiros (por meio do Fountain), fórmulas matemáticas e documentos Internet-Draft ou RFC da IETF (`kramdown-rfc2629` e `rfc7328`).[1][2][5][6]

Nos fluxos de trabalho de IA e de documentação para a Web, o Markdown é o formato adotado pela proposta [llms.txt](https://mimirwiki.com/pt/wiki/llms-txt), publicada por Jeremy Howard em 3 de setembro de 2024 e atualizada para a versão 2 em 10 de agosto de 2026.[8] Como as páginas HTML convencionais apresentam o conteúdo principal cercado por elementos de navegação, publicidade e JavaScript, a proposta `llms.txt` prevê colocar um arquivo-guia em Markdown no caminho `/llms.txt` ou em um subcaminho como `/docs/llms.txt`. O arquivo oferece a grandes modelos de linguagem (LLMs) e agentes de IA uma introdução concisa e uma seleção de links.[8] Um arquivo `llms.txt` segue uma ordem fixa de seções em Markdown: uma marca de ordem de bytes opcional, um título H1 obrigatório para o site ou projeto, um resumo opcional em citação em bloco, seções opcionais no corpo do texto e seções H2 com listas de links em Markdown. Essa estrutura pode ser processada por modelos de linguagem, analisadores sintáticos convencionais ou expressões regulares.[8]

A proposta `llms.txt` também recomenda disponibilizar versões simplificadas em Markdown de páginas individuais no mesmo URL, acrescentando `.md` (`page.html.md`) ou substituindo a extensão (`page.md`). Para URLs de diretórios, recomenda usar `index.html.md` ou `index.md`.[8] Para facilitar a descoberta automatizada, a versão 2 da proposta `llms.txt` recomenda elementos HTML `link` ou cabeçalhos `Link` nas respostas HTTP, com `rel="alternate"` e `type="text/markdown"` (o tipo de mídia do RFC 7763) para as cópias das páginas em Markdown, e `rel="describedby"` para o arquivo `llms.txt` correspondente.[1][8] Segundo o texto da versão 2 de `llms.txt` em agosto de 2026, milhares de sites publicam arquivos `llms.txt`, plataformas de documentação como Mintlify e GitBook os geram automaticamente, e projetos de documentação de software com `nbdev` produzem por padrão versões `.md` das páginas, como ocorre na documentação de Answer.AI, fast.ai e FastHTML. O Lighthouse do Chrome inclui `llms.txt` nas auditorias de navegação por agentes, e provedores de IA como [OpenAI](https://mimirwiki.com/pt/wiki/openai), [Anthropic](https://mimirwiki.com/pt/wiki/anthropic) e [Google Gemini](https://mimirwiki.com/pt/wiki/google-gemini) publicam arquivos `llms.txt` para sua documentação destinada a desenvolvedores, ao lado de convenções da Web já estabelecidas, como [robots.txt](https://mimirwiki.com/pt/wiki/robots-txt) e [mapas de site](https://mimirwiki.com/pt/wiki/sitemaps).[8]

## Perguntas frequentes

### O que é Markdown?

Markdown é uma linguagem leve de marcação e uma sintaxe de formatação que mantém o texto simples legível e permite convertê-lo em linguagens formais de marcação como HTML. Sua sintaxe usa sinais de pontuação inspirados principalmente nas convenções de e-mails em texto simples e permite inserir HTML bruto em linha. [1][3][4]

### Quem criou o Markdown e quando ele foi lançado?

John Gruber desenvolveu o Markdown em 2004, com contribuições substanciais de Aaron Swartz. Em 17 de dezembro de 2004, Gruber lançou o Markdown 1.0.1, a última atualização do conversor original em Perl, Markdown.pl, sob uma licença de código aberto do tipo BSD. [2][3][5]

### Qual é o tipo de mídia MIME oficial do Markdown?

O tipo de mídia MIME oficial do Markdown é text/markdown, registrado pela IETF em março de 2016 por meio do RFC informativo 7763. O tipo exige o parâmetro charset, sem valor padrão, e aceita o parâmetro opcional variant em US-ASCII, sem distinção entre maiúsculas e minúsculas. O RFC 7764 fornece orientações complementares. [1][2]

### Qual é a relação entre CommonMark e o Markdown original?

O CommonMark é uma especificação inequívoca da sintaxe Markdown, lançada em 2014 para resolver ambiguidades de análise sintática e divergências de implementação surgidas após a descrição original de John Gruber e o Markdown.pl. Preserva os elementos fundamentais do Markdown e acrescenta blocos de código delimitados, uma sintaxe de quebra de linha explícita com barra invertida no fim da linha e mais de 500 exemplos de testes de conformidade. [5][7]

### Quais extensões o GitHub Flavored Markdown acrescenta ao CommonMark?

O GitHub Flavored Markdown (GFM), definido na versão 0.29-gfm (6 de abril de 2019) como um superconjunto estrito do CommonMark, acrescenta cinco extensões: tabelas, itens de lista de tarefas, texto tachado, reconhecimento ampliado de links automáticos e filtragem de HTML bruto não permitido. O GitHub.com e o GitHub Enterprise também aplicam pós-processamento e sanitização após converter GFM em HTML. [6]

### Como o Markdown é usado na proposta llms.txt para agentes de IA?

A proposta llms.txt usa um arquivo Markdown colocado em /llms.txt ou em um subcaminho como /docs/llms.txt. O arquivo segue uma ordem fixa de seções para que modelos de linguagem e agentes de IA possam ler uma visão geral do site e seguir links para a documentação detalhada. A proposta também prevê disponibilizar versões simplificadas em Markdown de páginas individuais em URLs com a extensão .md, localizáveis por meio de links com rel="alternate" e type="text/markdown". [8]

## Frases citáveis

- O Markdown foi desenvolvido em 2004 por John Gruber, com contribuições substanciais de Aaron Swartz. [2][5]
- John Gruber lançou o Markdown 1.0.1 como um script em Perl de 18 KB sob uma licença de código aberto do tipo BSD em 17 de dezembro de 2004. [3]
- O Markdown original aceita HTML bruto em linha, aplica automaticamente o escape aos sinais de menor que e aos ees comerciais literais, preservando as entidades HTML, e tem como principal inspiração sintática os e-mails em texto simples. [4]
- O RFC 7763, publicado pela Internet Engineering Task Force em março de 2016, registra o tipo de mídia text/markdown com o parâmetro obrigatório charset e o parâmetro opcional variant. [1]
- O RFC 7764, publicado em março de 2016 como documento informativo complementar ao RFC 7763, fornece modelos de registro para oito variantes de Markdown, entre elas MultiMarkdown, GitHub-Flavored Markdown, Pandoc e CommonMark. [2]
- A iniciativa de especificação do CommonMark começou em 2014 e oferece mais de 500 exemplos de testes de conformidade incorporados à especificação, além de implementações de referência em C (cmark) e JavaScript (commonmark.js) sob licença BSD. [5][7]
- A versão 0.29-gfm do GitHub Flavored Markdown (GFM), datada de 6 de abril de 2019, é um superconjunto estrito do CommonMark que define cinco extensões: tabelas, itens de lista de tarefas, texto tachado, reconhecimento ampliado de links automáticos e filtragem de HTML bruto não permitido. [6]
- A proposta llms.txt, publicada por Jeremy Howard em 3 de setembro de 2024 e atualizada para a versão 2 em 10 de agosto de 2026, usa arquivos Markdown em /llms.txt e versões .md de páginas localizáveis por meio de relações de link com type="text/markdown", para uso por modelos de linguagem e agentes de IA. [8]

## Linha do tempo

- 2004: John Gruber desenvolve o Markdown com contribuições substanciais de Aaron Swartz e publica uma sintaxe de formatação em texto simples e o conversor Markdown.pl, escrito em Perl. [2][3][5]
- 2004-12-17: John Gruber lança o Markdown 1.0.1, a última atualização do script original Markdown.pl. [3][5]
- 2014: John MacFarlane, David Greenspan, Vicent Marti, Neil Williams, Benjamin Dumke-von der Ehe e Jeff Atwood lançam a iniciativa de especificação do CommonMark. [5][7]
- 2016-03: A IETF publica o RFC informativo 7763, que registra o tipo de mídia text/markdown, e as orientações complementares do RFC 7764. [1][2]
- 2019-04-06: O GitHub publica a versão 0.29-gfm da especificação GitHub Flavored Markdown, baseada no CommonMark. [6]
- 2024-09-03: Jeremy Howard publica a proposta llms.txt, que usa arquivos Markdown para orientar modelos de linguagem e agentes de IA na navegação por sites. [8]
- 2026-08-10: A versão 2 da proposta llms.txt é atualizada em llmstxt.org e descreve arquivos Markdown com uma visão geral do site, versões .md de páginas e sua descoberta por meio de relações de link com type="text/markdown". [8]

## Fontes

1. RFC 7763: The text/markdown Media Type. Internet Engineering Task Force (IETF). publicado 2016-03. https://www.rfc-editor.org/rfc/rfc7763.txt (verificado 2026-11-23; tier 1: government or public registry)
2. RFC 7764: Guidance on Markdown: Design Philosophies, Stability Strategies, and Select Registrations. Internet Engineering Task Force (IETF). publicado 2016-03. https://www.rfc-editor.org/rfc/rfc7764.txt (verificado 2026-11-23; tier 1: government or public registry)
3. Daring Fireball: Markdown. Daring Fireball. https://daringfireball.net/projects/markdown/ (verificado 2026-11-23; tier 3: official site)
4. Daring Fireball: Markdown Syntax Documentation. Daring Fireball. https://daringfireball.net/projects/markdown/syntax (verificado 2026-11-23; tier 3: official site)
5. CommonMark. CommonMark. https://commonmark.org/ (verificado 2026-11-23; tier 3: official site)
6. GitHub Flavored Markdown Spec. GitHub. publicado 2019-04-06. https://github.github.com/gfm/ (verificado 2026-11-23; tier 3: official site)
7. GitHub - commonmark/commonmark-spec: CommonMark spec, with reference implementations in C and JavaScript · GitHub. CommonMark (GitHub). https://github.com/commonmark/commonmark-spec (verificado 2026-11-23; tier 3: official site)
8. The /llms.txt file, v2 – llms-txt. llmstxt.org. publicado 2024-09-03. https://llmstxt.org/ (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "Markdown." Versão 8c20b02e, 2026-11-23. https://mimirwiki.com/pt/wiki/markdown
