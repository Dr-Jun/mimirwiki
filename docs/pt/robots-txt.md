---
title: "robots.txt"
subtitle: "Arquivo de texto simples do Protocolo de Exclusão de Robôs (RFC 9309) que indica aos rastreadores da web quais URIs podem acessar"
canonical_url: https://mimirwiki.com/pt/wiki/robots-txt
language: pt
page_class: anchor
revision_sha256: ce98c242db09ecdc5338b64c154360bbbeedc1ef15cc4930f87d0767ef3753c8
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 11
alternates:
  md: https://mimirwiki.com/pt/wiki/robots-txt.md
  txt: https://mimirwiki.com/pt/wiki/robots-txt.txt
  json: https://mimirwiki.com/pt/wiki/robots-txt.json
  jsonld: https://mimirwiki.com/pt/wiki/robots-txt.jsonld
translations:
  en: https://mimirwiki.com/wiki/robots-txt
  ko: https://mimirwiki.com/ko/wiki/robots-txt
  ja: https://mimirwiki.com/ja/wiki/robots-txt
  zh: https://mimirwiki.com/zh/wiki/robots-txt
  es: https://mimirwiki.com/es/wiki/robots-txt
  de: https://mimirwiki.com/de/wiki/robots-txt
  fr: https://mimirwiki.com/fr/wiki/robots-txt
  ru: https://mimirwiki.com/ru/wiki/robots-txt
  it: https://mimirwiki.com/it/wiki/robots-txt
  hi: https://mimirwiki.com/hi/wiki/robots-txt
  ar: https://mimirwiki.com/ar/wiki/robots-txt
---

# robots.txt

> O robots.txt é um arquivo de texto simples na raiz de um site (/robots.txt) que indica aos rastreadores quais URIs podem ou não acessar, conforme o Protocolo de Exclusão de Robôs (RFC 9309). Martijn Koster definiu a convenção em 1994, e a IETF a padronizou em setembro de 2022. As regras são orientativas e não conferem autorização de acesso.

O robots.txt é um arquivo de texto simples em UTF-8 hospedado no caminho /robots.txt, na raiz de um serviço web ou FTP. De acordo com o Protocolo de Exclusão de Robôs (Robots Exclusion Protocol, REP), ele especifica quais URIs os clientes automatizados, conhecidos como rastreadores, podem ou não acessar. Martijn Koster documentou a convenção pela primeira vez em junho de 1994, após um consenso em uma lista de discussão, e a Internet Engineering Task Force (IETF) a publicou em setembro de 2022 como RFC 9309, na trilha de padronização (Standards Track). O arquivo organiza os registros User-agent em grupos associados a regras de caminho Allow e Disallow e pode incluir registros opcionais como Sitemap. A RFC 9309 define essas regras como solicitações que os rastreadores devem procurar respeitar. O protocolo não concede autorização de acesso nem dispõe de mecanismos técnicos para impor o cumprimento das regras.

**Também conhecido como:** /robots.txt, Protocolo de Exclusão de Robôs, REP, RFC 9309, Padrão de Exclusão de Robôs

## Fatos principais

- **Padrão:** RFC 9309 (trilha de padronização da IETF, setembro de 2022) [1]
- **Autor original e data:** Martijn Koster (consenso em lista de discussão em 1994-06-30) [4]
- **Localização canônica:** /robots.txt na raiz do serviço (UTF-8, text/plain) [1]
- **Diretivas principais:** User-agent, Allow e Disallow (com Sitemap opcional) [1]
- **Limite de tamanho do arquivo no Google:** 500 KiB. O conteúdo que excede esse limite é ignorado. (em 2026-11-23) [6]

## Dados básicos

- **Nome do protocolo:** Protocolo de Exclusão de Robôs (REP) [1]
- **Especificação da IETF:** RFC 9309 (Proposed Standard, setembro de 2022) [3]
- **Autores da RFC 9309:** Martijn Koster, Gary Illyes, Henner Zeller, Lizzi Sassman [3]
- **Data do consenso original:** 1994-06-30 [4]
- **Caminho do arquivo:** /robots.txt (inteiramente em minúsculas, no diretório raiz) [1]
- **Codificação e tipo de mídia:** UTF-8, text/plain [1]
- **Diretivas padronizadas:** User-agent, Allow, Disallow [1]
- **Caracteres especiais:** # (comentário), * (curinga), $ (fim da correspondência) [1]
- **Limite de tamanho do arquivo no Google:** 500 KiB (em 2026-11-23) [6]
- **Duração padrão do cache no Google:** Até 24 horas (em 2026-11-23) [6]
- **Analisador de referência em C++:** github.com/google/robotstxt (licença Apache-2.0) [8]
- **Grupo de trabalho relacionado da IETF:** AI Preferences (aipref), ativo sob o mandato charter-ietf-aipref-01 (em 2026-11-23) [2]

## O que é o robots.txt e como surgiu

O robots.txt é um arquivo de texto simples disponibilizado na raiz de um site ou servidor FTP para indicar, conforme o Protocolo de Exclusão de Robôs (REP), quais URIs os rastreadores automatizados podem acessar.[1][5] Os responsáveis pelo serviço publicam o arquivo para que clientes automatizados, como os rastreadores de mecanismos de busca que seguem links para indexação, possam identificar quais caminhos devem evitar antes de solicitar recursos do site.[1][7]

Martijn Koster documentou o protocolo pela primeira vez em "A Standard for Robot Exclusion". O documento registrou um consenso alcançado em 30 de junho de 1994 na lista de discussão `robots` (`robots-request@nexor.co.uk`) e debatido na lista técnica da World Wide Web (`www-talk@info.cern.ch`).[1][4] O documento tratava de incidentes ocorridos em 1993 e 1994, nos quais robôs da web (também chamados de wanderers ou spiders) enviavam solicitações em rápida sucessão, sobrecarregando servidores, buscavam repetidamente os mesmos arquivos ou percorriam árvores virtuais com muitos níveis, conteúdo temporário ou duplicado e scripts CGI com efeitos colaterais, como registrar um voto.[4] Optou-se por um único arquivo em `/robots.txt` porque qualquer servidor web existente podia disponibilizá-lo sem configuração adicional, os rastreadores podiam obter as regras em uma única solicitação e o nome do arquivo atendia às convenções dos sistemas operacionais com risco mínimo de conflito.[4]

Durante 25 anos, o REP funcionou como padrão informal de facto, sem o respaldo formal de um organismo de padronização. Ele foi documentado na especificação de 1994 e no Internet-Draft de 1997 intitulado "A Method for Web Robots Control".[4][5][8] O formato original de 1994 incluía apenas os campos `User-agent` e `Disallow`, sem o campo `Allow` nem correspondência por curingas.[4][5] Em setembro de 2022, a Internet Engineering Task Force (IETF) publicou a RFC 9309 ("Robots Exclusion Protocol") com o status de Proposed Standard na trilha de padronização. A RFC foi escrita por Martijn Koster, Gary Illyes, Henner Zeller e Lizzi Sassman com base no rascunho individual `draft-koster-rep`, tendo Murray Kucherawy como diretor de área responsável.[1][3] A RFC 9309 acrescentou uma gramática formal para o protocolo, padronizou `Allow` e os caracteres curinga e estabeleceu regras para o tratamento de erros e o uso de cache.[1]

## Localização, formato e escopo do arquivo robots.txt

O arquivo robots.txt deve ficar no caminho `/robots.txt`, inteiramente em minúsculas, no diretório raiz do serviço, seguindo o formato de URI `scheme:[//authority]/robots.txt` (por exemplo, `https://www.example.com/robots.txt` ou `ftp://ftp.example.com/robots.txt`).[1][5] A RFC 9309 exige que o arquivo seja codificado em UTF-8 (RFC 3629) e servido com o tipo de mídia `text/plain` (RFC 2046), usando CR, LF ou CRLF como terminadores de linha.[1][6] Na implementação da Pesquisa Google, há suporte a HTTP e HTTPS (com obtenção por solicitação HTTP GET não condicional) e a FTP (com obtenção por comando `RETR` anônimo).[6]

As regras de um arquivo robots.txt aplicam-se apenas ao host, ao protocolo e ao número de porta exatos de onde o arquivo foi obtido.[6] A documentação do Google delimita o escopo da seguinte forma.[6]

- **Subdomínios e subdiretórios.** O arquivo em `https://example.com/robots.txt` não abrange `https://other.example.com/`. Um arquivo em um subdiretório, como `/folder/robots.txt`, é inválido.
- **Protocolos e portas.** As regras de `https://example.com/` não se aplicam a `http://example.com/` nem a `ftp://example.com/`. As portas padrão (80 para HTTP, 443 para HTTPS e 21 para FTP) equivalem ao uso do mesmo host sem porta explícita. Portas não padrão, como `:8181`, exigem um arquivo próprio.
- **IDNs e endereços IP.** Os nomes de domínio internacionalizados (IDNs) equivalem às suas formas em Punycode (RFC 3492). Um arquivo hospedado em um host identificado por endereço IP aplica-se apenas ao rastreamento feito por meio desse endereço.

Em 23 de novembro de 2026, o Google aplicava um limite de 500 kibibytes (KiB) ao tamanho do arquivo robots.txt e ignorava todo conteúdo que excedesse esse limite.[6] O analisador do Google também ignora linhas inválidas, inclusive uma marca de ordem de bytes Unicode (Byte Order Mark, BOM) no início do arquivo, e aplica as regras válidas encontradas na resposta.[6]

## Diretivas, sintaxe e regras de correspondência do robots.txt

A sintaxe do robots.txt definida na RFC 9309 usa a forma aumentada de Backus-Naur (Augmented Backus-Naur Form, ABNF, RFC 5234) para organizar linhas de chave e valor em grupos compostos por uma ou mais linhas `User-agent`, seguidas de regras `Allow` e `Disallow`.[1] Os nomes dos campos não distinguem maiúsculas de minúsculas, os comentários começam com `#` e os rastreadores devem ignorar regras `Allow` e `Disallow` que apareçam antes da primeira linha `User-agent`.[1][4][6]

| Diretiva ou símbolo | Função na RFC 9309 e nas implementações dos rastreadores |
| --- | --- |
| `User-agent` | Identifica o rastreador ao qual as regras se destinam pelo identificador do produto (letras ASCII, `_` e `-`) ou usa `*` para as regras padrão. A comparação não distingue maiúsculas de minúsculas.[1] |
| `Disallow` | Especifica um prefixo de caminho de URI, iniciado por `/`, que o rastreador correspondente não deve acessar. Um valor vazio não impõe restrições.[1][6] |
| `Allow` | Especifica um prefixo de caminho de URI, iniciado por `/`, que o rastreador correspondente pode acessar. Permite liberar subcaminhos dentro de diretórios bloqueados.[1][6] |
| `Sitemap` | Registro complementar que a RFC 9309 permite incluir sem encerrar um grupo. O Google aceita esse registro com a URL completa de um sitemap.[1][6] |

Cada rastreador seleciona seu identificador de produto, que deve aparecer como parte do valor de seu cabeçalho HTTP `User-Agent` (RFC 9110), e combina as regras de todos os grupos que correspondem a esse identificador.[1] Se nenhum grupo específico corresponder, o rastreador segue o grupo `User-agent: *`, quando presente. Se nenhum dos dois existir ou se o arquivo estiver vazio, nenhuma regra se aplica.[1][4] A comparação começa no primeiro octeto do caminho e deve distinguir maiúsculas de minúsculas.[1] Antes da comparação, os octetos fora do conjunto ASCII e os caracteres reservados pela RFC 3986 devem ser codificados em porcentagem, enquanto os caracteres ASCII não reservados que estiverem nessa forma devem ser decodificados.[1] A RFC 9309 exige suporte a três caracteres especiais. O `#` inicia comentários, o `*` corresponde a zero ou mais ocorrências de qualquer caractere e o `$` marca o fim do padrão de correspondência. Os caracteres literais `*` e `$` são comparados como `%2A` e `%24`, respectivamente.[1]

Quando várias regras correspondem a um URI, os rastreadores devem aplicar a mais específica, definida como a que tem o padrão com mais octetos.[1] Se uma regra `Allow` e uma regra `Disallow` tiverem a mesma especificidade, deve-se usar `Allow`. O próprio URI `/robots.txt` é permitido implicitamente.[1] De acordo com a RFC 9309, os rastreadores podem interpretar outros registros, como os de sitemap, desde que eles não interfiram na análise dos grupos.[1] O Google aceita `user-agent`, `allow`, `disallow` e `sitemap`, mas não oferece suporte a `crawl-delay`.[6] Pelo protocolo Sitemaps, um sitemap XML é um documento `<urlset>` em UTF-8 com entradas `<url>` e `<loc>`. Cada arquivo comporta até 50.000 URLs e tem limite de 50 MB (52.428.800 bytes) sem compactação. Um arquivo `<sitemapindex>` pode listar vários sitemaps.[10]

Para reduzir diferenças de interpretação entre implementações, o Google publicou o código-fonte da biblioteca C++ que usa em produção para analisar robots.txt e fazer a correspondência de regras, em `github.com/google/robotstxt`, sob a licença Apache-2.0.[8] O repositório inclui um executável de teste para linha de comando (`robots_main`) que verifica um user-agent e um URI conforme a RFC 3986 usando um arquivo robots.txt local. O código de saída é 0 se o acesso for permitido e 1 se não for.[8]

## Tratamento de códigos de status HTTP e uso de cache no robots.txt

Os rastreadores determinam como aplicar as regras do robots.txt com base no código de status HTTP ou no resultado da operação de rede ao buscar `/robots.txt`.[1][6] A RFC 9309 define categorias básicas para acessos bem-sucedidos, redirecionamentos, respostas de indisponibilidade e erros que tornam o arquivo inacessível. Os mecanismos de busca publicam prazos operacionais e políticas de cache adicionais.[1][6]

| Classe de resposta | Especificação da RFC 9309 | Comportamento dos rastreadores do Google em 23 de novembro de 2026 |
| --- | --- | --- |
| `2xx` (sucesso) | Analisar o arquivo e seguir as regras válidas.[1] | Processar o arquivo robots.txt recebido.[6] |
| `3xx` (redirecionamento) | Seguir pelo menos cinco redirecionamentos consecutivos (como 301 ou 302), mesmo entre autoridades distintas, e aplicar à autoridade inicial as regras obtidas. Após mais de cinco redirecionamentos, o rastreador pode considerar o arquivo indisponível.[1] | Seguir pelo menos cinco etapas de redirecionamento, interromper a busca e tratar a resposta como 404. Redirecionamentos lógicos por frames, JavaScript ou meta refresh não são seguidos.[6] |
| `4xx` (indisponível) | Os códigos HTTP de 400 a 499 indicam que o arquivo está indisponível. Os rastreadores podem acessar qualquer recurso do servidor.[1] | Todos os erros 4xx, exceto 429, são tratados como ausência de robots.txt, sem restrições de rastreamento. Códigos 4xx diferentes de 429, inclusive 401 e 403, não reduzem a taxa de rastreamento.[6] |
| `5xx` e erros de rede (inacessível) | Os códigos HTTP de 500 a 599 e os erros de rede deixam o arquivo indefinido. Os rastreadores devem presumir que todo acesso está proibido.[1] | Suspender o rastreamento por 12 horas enquanto são feitas novas tentativas. Nos 30 dias seguintes, usar a última cópia válida em cache ou presumir que não há restrições se não houver cópia. Após 30 dias, considerar um site geralmente disponível como irrestrito ou suspender o rastreamento caso ele tenha problemas de disponibilidade generalizados.[6] |

O Google trata erros de DNS, tempos de espera esgotados, respostas inválidas, conexões reiniciadas ou interrompidas e erros na transferência HTTP em blocos da mesma forma que erros de servidor 5xx.[6] Ao receber uma resposta HTTP 503, o Google tenta obter o robots.txt com maior frequência.[6]

Em 23 de novembro de 2026, o Google geralmente mantinha o conteúdo do robots.txt em cache por até 24 horas. A versão em cache podia ser mantida por mais tempo quando as tentativas de atualização falhavam por tempo de espera esgotado ou por erros 5xx, e diferentes rastreadores do Google podiam compartilhar as regras em cache.[6] O Google também pode aumentar ou diminuir a validade do cache com base na diretiva `max-age` do cabeçalho de resposta HTTP `Cache-Control`.[6]

## Caráter orientativo do robots.txt, segurança e indexação

A RFC 9309 estabelece que as regras do robots.txt não constituem autorização de acesso e que seu cumprimento depende de cada rastreador optar por seguir o protocolo.[1][7] A especificação original de 1994 observava que nenhuma entidade impõe o cumprimento das regras e que não há garantia de que todos os robôs atuais ou futuros as respeitem.[4] Clientes automatizados maliciosos, como scanners de vulnerabilidades e coletores de endereços de e-mail usados por spammers, costumam ignorar o robots.txt.[5]

Como `/robots.txt` é público e acessível a qualquer cliente, listar caminhos no arquivo revela quais diretórios do servidor o administrador quer que os rastreadores evitem.[5] Tanto o robotstxt.org quanto o Google explicam que o robots.txt não mantém conteúdo confidencial oculto e que proteger arquivos privados exige controles de acesso, como proteção por senha.[5][7] O Google também informa que o REP não se aplica a mecanismos de busca de conteúdo acionados pelo usuário, como assinaturas de feeds, nem a rastreadores operados para proteger a segurança dos usuários, como os usados para analisar malware.[6]

Nos mecanismos de busca, o robots.txt controla o tráfego de rastreamento e o consumo de largura de banda. A indexação depende do tipo de arquivo e de diretivas distintas.[7][9] Bloquear uma página HTML, um PDF ou outro documento textual no robots.txt impede que o Google rastreie a página. Ainda assim, o Google pode indexar a URL sem visitá-la se páginas externas apontarem para ela com texto de âncora descritivo. Nesse caso, o resultado de pesquisa pode aparecer sem descrição.[7] Para impedir que uma página rastreável apareça nos resultados de pesquisa, é preciso usar diretivas no nível da página, como o elemento HTML `<meta name="robots">` (por exemplo, com `noindex`) ou o cabeçalho de resposta HTTP `X-Robots-Tag`, ou restringir o acesso por autenticação.[7][9] Para arquivos de mídia, como imagens, vídeos e áudio, o Google informa que o robots.txt impede que esses arquivos apareçam nos resultados da Pesquisa Google. Bloquear folhas de estilo ou scripts essenciais pode impedir que o Google renderize e analise corretamente as páginas que dependem desses recursos.[7]

## robots.txt, AIPREF da IETF e sinalização de preferências para rastreadores de IA

Além do uso no rastreamento por mecanismos de busca, o robots.txt é citado em trabalhos de padronização sobre como expressar preferências relativas ao uso de conteúdo no desenvolvimento, na implantação e no uso de modelos de inteligência artificial (IA).[2] Em 23 de novembro de 2026, o grupo de trabalho AI Preferences (`aipref`) da IETF estava ativo na área Web and Internet Transport (`wit`), sob o mandato aprovado `charter-ietf-aipref-01`, com Mark Nottingham e Suresh Krishnan na presidência e Mike Bishop como diretor de área.[2]

O mandato do `aipref` prevê três entregas. A primeira é um documento de vocabulário na trilha de padronização (`draft-ietf-aipref-vocab`), que descreve preferências relativas ao uso de conteúdo em IA independentemente do mecanismo pelo qual são comunicadas. A segunda consiste em especificações, também na trilha de padronização (`draft-ietf-aipref-attach`), para associar essas preferências a conteúdos em protocolos e formatos da IETF. A terceira é um método padronizado para conciliar múltiplas manifestações de preferências.[2] Em 23 de novembro de 2026, os dois rascunhos constavam no IETF Datatracker com marcos previstos para agosto de 2026.[2] O mandato identifica explicitamente os URIs conhecidos (Well-Known URIs, RFC 8615), como o usado pelo Protocolo de Exclusão de Robôs (RFC 9309), e os campos de cabeçalho de resposta HTTP como mecanismos de associação. Também orienta o grupo a manter contato com o International Press Telecommunications Council (IPTC), a PLUS Coalition, o WHATWG e o W3C.[2]

Em consonância com o caráter orientativo da RFC 9309, o mandato do `aipref` exclui quatro áreas de seu escopo. São elas a imposição técnica das preferências, os protocolos de camada de aplicação para autenticar ou autorizar clientes ou rastreadores, os registros de preferências relativas a conteúdo e as medidas de auditoria ou transparência para o treinamento de IA.[2] Fora dos organismos de padronização, fornecedores de infraestrutura também introduziram controles que separam a descoberta em mecanismos de busca do treinamento de IA. Em 15 de setembro de 2026, a [Cloudflare](https://mimirwiki.com/pt/wiki/cloudflare) anunciou controles e uma designação chamada Accountable, que compõem um modelo compartilhado com Apple, Google e Microsoft para que os responsáveis por sites possam mantê-los localizáveis nas buscas e, ao mesmo tempo, impedir seu uso para treinamento de IA.[11]

## Perguntas frequentes

### O que é um arquivo robots.txt?

O robots.txt é um arquivo de texto simples em UTF-8 colocado em /robots.txt, no diretório raiz de um servidor web ou FTP, conforme o Protocolo de Exclusão de Robôs (RFC 9309). Ele indica aos rastreadores automatizados quais caminhos de URI nesse host eles podem ou não acessar. Martijn Koster documentou a convenção pela primeira vez em junho de 1994, e a IETF publicou a RFC 9309 em setembro de 2022. [1][4]

### Quais diretivas o robots.txt aceita segundo a RFC 9309?

A RFC 9309 padroniza três diretivas principais (User-agent, Allow e Disallow) e os caracteres especiais # para comentários, * para sequências de caracteres arbitrárias e $ para marcar o fim do caminho na correspondência. Os rastreadores também podem interpretar registros adicionais, como Sitemap, sem interromper a análise dos grupos. Em 23 de novembro de 2026, o Google aceitava User-agent, Allow, Disallow e Sitemap e não oferecia suporte a crawl-delay. [1][6]

### Como os rastreadores tratam erros HTTP 4xx e 5xx ao buscar o robots.txt?

Segundo a RFC 9309, respostas HTTP de 400 a 499 indicam que o robots.txt está indisponível, de modo que os rastreadores podem acessar qualquer recurso do servidor. Respostas HTTP de 500 a 599 indicam que o arquivo está inacessível e exigem que todo acesso seja considerado proibido. Em 23 de novembro de 2026, o Google tratava erros 4xx diferentes de 429 como ausência de restrições de rastreamento. Diante de erros 5xx, suspendia o rastreamento por 12 horas antes de recorrer à última cópia em cache por até 30 dias. [1][6]

### Qual é o limite de tamanho do arquivo robots.txt no Google?

Em 23 de novembro de 2026, o Google aplicava um limite de 500 kibibytes (KiB) ao tamanho do arquivo robots.txt. O analisador do Google ignora qualquer conteúdo que exceda esse limite. [6]

### O robots.txt impede que uma página apareça nos resultados de pesquisa ou protege arquivos privados?

Não. A RFC 9309 estabelece explicitamente que as regras do robots.txt não constituem autorização de acesso, e os rastreadores que não seguem o protocolo podem ignorar o arquivo. O Google ainda pode indexar uma URL bloqueada sem visitá-la se outras páginas tiverem links para ela. Excluir uma página dos resultados de pesquisa ou proteger arquivos privados exige mecanismos próprios, como o elemento HTML meta robots, o cabeçalho HTTP X-Robots-Tag ou a proteção por senha. [1][7][9]

### Qual é a relação entre o grupo de trabalho AIPREF da IETF e o robots.txt?

Em 23 de novembro de 2026, o grupo de trabalho AI Preferences (aipref) da IETF estava ativo e tinha o mandato de padronizar um vocabulário e métodos, em protocolos, para associar ao conteúdo preferências sobre sua coleta e seu processamento por sistemas de IA. O mandato aprovado prevê explicitamente que essas preferências possam ser associadas por meio de URIs conhecidos (Well-Known URIs, RFC 8615), como o usado pelo Protocolo de Exclusão de Robôs (RFC 9309), e por campos de cabeçalho de resposta HTTP. [2]

## Frases citáveis

- Martijn Koster documentou pela primeira vez o Protocolo de Exclusão de Robôs após um consenso alcançado em uma lista de discussão em 30 de junho de 1994. [1][4]
- A IETF publicou o Protocolo de Exclusão de Robôs como RFC 9309, na trilha de padronização, em setembro de 2022. [1][3]
- A RFC 9309 exige que o arquivo robots.txt seja codificado em UTF-8, tenha o tipo de mídia text/plain e seja servido no caminho /robots.txt, inteiramente em minúsculas. [1]
- Segundo a RFC 9309, os rastreadores aplicam a regra de caminho correspondente mais específica, determinada pelo número de octetos do padrão. Se uma regra Allow e uma regra Disallow tiverem a mesma especificidade, a regra Allow tem precedência. [1]
- Segundo a RFC 9309, respostas HTTP de 400 a 499 para o robots.txt permitem o acesso a qualquer recurso do servidor, enquanto respostas de 500 a 599 exigem que todo acesso seja considerado proibido. [1]
- Em 23 de novembro de 2026, o Google aplicava um limite de 500 KiB ao arquivo robots.txt e ignorava qualquer conteúdo que excedesse esse limite. [6]
- O Google informa que bloquear uma página no robots.txt não impede que sua URL apareça nos resultados da Pesquisa Google se outras páginas tiverem links para ela. [7]
- Em 23 de novembro de 2026, o grupo de trabalho AI Preferences (aipref) da IETF estava ativo e tinha o mandato de especificar como associar preferências sobre o uso de conteúdo em IA por meio de mecanismos da IETF, entre eles a RFC 9309 e os campos de cabeçalho de resposta HTTP. [2]

## Linha do tempo

- 1994-06-30: Uma lista de discussão chega a um consenso sobre "A Standard for Robot Exclusion", de autoria de Martijn Koster. [4]
- 1997: O Internet-Draft "A Method for Web Robots Control" documenta o mecanismo de exclusão do robots.txt. [5]
- 2022-09: A IETF publica a RFC 9309 ("Robots Exclusion Protocol") com o status de Proposed Standard na trilha de padronização. [1][3]
- 2026-09-15: A Cloudflare anuncia, com Apple, Google e Microsoft, controles e a designação Accountable para manter sites localizáveis nas buscas e impedir seu uso para treinamento de IA. [11]

## Fontes

1. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). publicado 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (verificado 2026-11-23; tier 1: government or public registry)
2. AI Preferences (aipref). Internet Engineering Task Force (IETF). https://datatracker.ietf.org/wg/aipref/about/ (verificado 2026-11-23; tier 1: government or public registry)
3. RFC 9309 - Robots Exclusion Protocol. Internet Engineering Task Force (IETF). publicado 2022-09. https://datatracker.ietf.org/doc/rfc9309/ (verificado 2026-11-23; tier 1: government or public registry)
4. A Standard for Robot Exclusion - The Web Robots Pages. robotstxt.org. publicado 1994-06-30. https://www.robotstxt.org/orig.html (verificado 2026-11-23; tier 3: official site)
5. About /robots.txt - The Web Robots Pages. robotstxt.org. https://www.robotstxt.org/robotstxt.html (verificado 2026-11-23; tier 3: official site)
6. How Google Interprets the robots.txt Specification | Google Crawling Infrastructure | Crawling infrastructure | Google for Developers. Google Search Central. https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec (verificado 2026-11-23; tier 3: official site)
7. Robots.txt Introduction and Guide | Google Search Central | Documentation | Google for Developers. Google Search Central. https://developers.google.com/search/docs/crawling-indexing/robots/intro (verificado 2026-11-23; tier 3: official site)
8. GitHub - google/robotstxt: The repository contains Google's robots.txt parser and matcher as a C++ library (compliant to C++11).. Google (GitHub). https://github.com/google/robotstxt (verificado 2026-11-23; tier 3: official site)
9. Robots.txt - Glossary | MDN. MDN Web Docs. publicado 2025-11-26. https://developer.mozilla.org/en-US/docs/Glossary/Robots.txt (verificado 2026-11-23; tier 3: official site)
10. sitemaps.org - Protocol. sitemaps.org. https://www.sitemaps.org/protocol.html (verificado 2026-11-23; tier 3: official site)
11. Have it both ways: stay discoverable in search while disallowing AI training | Cloudflare Blog. The Cloudflare Blog. publicado 2026-09-15. https://blog.cloudflare.com/accountable-mixed-use-ai-crawlers/ (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "robots.txt." Versão ce98c242, 2026-11-23. https://mimirwiki.com/pt/wiki/robots-txt
