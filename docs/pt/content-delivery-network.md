---
title: "Rede de Distribuição de Conteúdo"
subtitle: "Rede geograficamente distribuída de servidores de cache que entrega conteúdo web a partir de locais próximos aos usuários finais"
canonical_url: https://mimirwiki.com/pt/wiki/content-delivery-network
language: pt
page_class: concept
revision_sha256: 4ecd25eb01feb172cd8302a4a38a4a50857d5b72378091682cbaadd44e11863f
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/content-delivery-network.md
  txt: https://mimirwiki.com/pt/wiki/content-delivery-network.txt
  json: https://mimirwiki.com/pt/wiki/content-delivery-network.json
  jsonld: https://mimirwiki.com/pt/wiki/content-delivery-network.jsonld
translations:
  en: https://mimirwiki.com/wiki/content-delivery-network
  ko: https://mimirwiki.com/ko/wiki/content-delivery-network
  ja: https://mimirwiki.com/ja/wiki/content-delivery-network
  zh: https://mimirwiki.com/zh/wiki/content-delivery-network
  es: https://mimirwiki.com/es/wiki/content-delivery-network
  de: https://mimirwiki.com/de/wiki/content-delivery-network
  fr: https://mimirwiki.com/fr/wiki/content-delivery-network
  ru: https://mimirwiki.com/ru/wiki/content-delivery-network
  it: https://mimirwiki.com/it/wiki/content-delivery-network
  hi: https://mimirwiki.com/hi/wiki/content-delivery-network
  ar: https://mimirwiki.com/ar/wiki/content-delivery-network
---

# Rede de Distribuição de Conteúdo

> Uma rede de distribuição de conteúdo (CDN) é um conjunto distribuído de servidores que armazena cópias de conteúdo web em locais próximos aos usuários finais. Atuando como um cache HTTP compartilhado e gerenciado entre clientes e servidores de origem, uma CDN reduz a latência, diminui a carga sobre os servidores de origem e melhora a disponibilidade. Documentos relacionados da IETF tratam do cache HTTP, de cabeçalhos de cache direcionados, da distribuição de serviços por anycast e da interconexão de CDNs.

Uma rede de distribuição de conteúdo (content delivery network, CDN) é um sistema geograficamente distribuído de servidores que armazena cópias de objetos web e atende às requisições dos clientes a partir de locais próximos aos usuários finais. Atuando como um cache HTTP compartilhado e gerenciado entre clientes e servidores de origem, uma CDN reduz a latência das respostas, diminui a carga sobre os servidores de origem e melhora a confiabilidade da entrega sob alto tráfego. Documentos relacionados da Força-Tarefa de Engenharia da Internet (Internet Engineering Task Force, IETF) tratam do cache HTTP (RFC 9111), do controle de cache direcionado para CDNs (RFC 9213), da distribuição de serviços por anycast (RFC 4786) e da interconexão de CDNs (RFC 6707 e RFC 7336). Implantações comerciais de CDNs distribuem tanto ativos estáticos quanto conteúdo web dinâmico por meio de pontos de presença (points of presence, PoPs) em todo o mundo, ao mesmo tempo que introduzem compromissos operacionais em relação à atualidade do cache, à exposição de segurança e à dependência de disponibilidade de terceiros.

**Também conhecido como:** CDN, Content Distribution Network, Rede de Distribuição de Conteúdo (CDN)

## Fatos principais

- **Classificação do cache:** Cache HTTP compartilhado e gerenciado [7]
- **Padrão de cache HTTP:** RFC 9111 (STD 98, junho de 2022) [1]
- **Cabeçalho de cache direcionado:** CDN-Cache-Control (RFC 9213, junho de 2022) [2]
- **Prática de roteamento anycast:** RFC 4786 (BCP 126, dezembro de 2006), IPv4 e IPv6 via IGP ou BGP [5]
- **Arcabouço de interconexão:** Declaração do problema CDNI (RFC 6707) e Arcabouço (RFC 7336) [4]

## Dados básicos

- **Categoria:** Infraestrutura de rede distribuída e cache HTTP compartilhado e gerenciado [7]
- **Nós de borda:** Data centers geograficamente dispersos chamados locais de borda (edge locations) ou pontos de presença (PoPs) [8]
- **Fontes de origem:** Servidores HTTP autoritativos, servidores web ou buckets de armazenamento de objetos [8]
- **Especificação de cache HTTP:** IETF RFC 9111 (STD 98, junho de 2022), que substitui a RFC 7234 [1]
- **Controle de cache direcionado:** Cabeçalho de resposta CDN-Cache-Control (IETF RFC 9213, junho de 2022) [2]
- **Diretivas direcionadas obrigatórias:** max-age, must-revalidate, no-store, no-cache, private [2]
- **Documento de prática anycast:** IETF RFC 4786 (BCP 126, dezembro de 2006) sobre IPv4 e IPv6 [5]
- **Declaração do problema CDNI:** IETF RFC 6707 (Informational, setembro de 2012) [3]
- **Arcabouço CDNI:** IETF RFC 7336 (Informational, agosto de 2014), que substitui a RFC 3466 [4]
- **Principais ativos servidos:** Ativos estáticos (HTML, CSS, JavaScript, imagens, mídia) e conteúdo web dinâmico [8]
- **Expiração padrão de cache no CloudFront:** 24 horas (mínimo de 0 segundo, sem máximo fixo) (em 2026-11-23) [8]
- **Salvaguarda de integridade no lado do cliente:** Subresource Integrity (SRI) para CDNs de ativos estáticos de terceiros [6]

## Arquitetura da rede de distribuição de conteúdo e pontos de presença

Uma rede de distribuição de conteúdo (CDN) funciona como um grupo geograficamente disperso de servidores de cache que armazena cópias duplicadas de dados web e atende às requisições dos clientes a partir de locais próximos aos usuários finais.[6][8] Os servidores de origem mantêm a versão definitiva de objetos web como páginas HTML, folhas de estilo (CSS), arquivos JavaScript, imagens e arquivos de mídia, e podem ser servidores web, servidores HTTP personalizados ou serviços de armazenamento de objetos, como buckets do Amazon S3.[6][8] Os locais de borda (edge locations), também chamados de pontos de presença (PoPs), são conjuntos de servidores em data centers dispersos, onde a CDN armazena em cache cópias desses objetos próximas aos visualizadores.[8]

Quando um cliente solicita um objeto servido por uma CDN, a rede encaminha a requisição para um local de borda que ofereça baixa latência.[8] Se uma cópia utilizável já estiver armazenada nesse local, o servidor a devolve diretamente, sem encaminhar a requisição ao servidor de origem.[7][8] Se o objeto não estiver presente, o servidor de borda obtém a versão definitiva no servidor de origem e armazena uma cópia para as requisições seguintes.[8] Como a distância geográfica afeta a latência de forma proporcional, colocar servidores mais perto dos usuários finais reduz o tempo de ida e volta da entrega.[6] Provedores comerciais como o Amazon CloudFront também roteiam requisições por uma rede backbone privada (a rede backbone da AWS), reduzindo o número de redes intermediárias percorridas, o que diminui o tempo até o primeiro byte e aumenta as taxas de transferência de dados, enquanto armazenam cópias em vários locais de borda para garantir disponibilidade.[8]

Na arquitetura HTTP, uma CDN atua como um cache compartilhado e gerenciado, implantado explicitamente pelos operadores de serviços para aliviar os servidores de origem da análise de requisições, da restauração de sessões baseada em cookies, de consultas a bancos de dados e da renderização de templates.[7] A RFC 6707 identifica três benefícios principais da implantação de CDNs para conteúdo cacheável: menor custo de entrega, melhor qualidade de experiência para os usuários finais e maior robustez na entrega.[3] As CDNs são amplamente usadas para servir bibliotecas estáticas (como Bootstrap e jQuery), sites estáticos completos e conteúdo web dinâmico.[6][8] Em 2026-11-23, o Amazon CloudFront passou a propagar as configurações de distribuição (servidores de origem, registros de log, nomes de domínio atribuídos ou personalizados e controles de acesso, como URLs assinadas e cookies assinados para conteúdo privado) para todos os locais de borda, enquanto busca os objetos sob demanda, oferecendo tanto distribuições padrão independentes quanto distribuições multilocatário por meio do CloudFront SaaS Manager.[8] Também em 2026-11-23, o CloudFront manteve os objetos em cache nos locais de borda por 24 horas por padrão (com mínimo de 0 segundo e sem máximo fixo), cobra pela transferência de dados de saída dos locais de borda e pelas requisições HTTP ou HTTPS, e não cobra taxa de transferência das origens da AWS (Amazon S3, Elastic Load Balancing e Amazon API Gateway) para o CloudFront.[8]

## Mecanismos de cache HTTP em redes de distribuição de conteúdo (RFC 9111)

O cache de uma rede de distribuição de conteúdo depende da especificação HTTP Caching, publicada pela Força-Tarefa de Engenharia da Internet (IETF) em junho de 2022 como RFC 9111 (STD 98), editada por R. Fielding (Adobe), M. Nottingham (Fastly) e J. Reschke (greenbytes), que substitui a RFC 7234.[1] A RFC 9111 define um cache HTTP como um armazenamento local de mensagens de resposta, junto com o subsistema que controla o armazenamento, a recuperação e a exclusão dessas mensagens, reduzindo o tempo de resposta e o consumo de largura de banda em requisições equivalentes subsequentes.[1]

O cache HTTP divide-se em caches privados, que atendem a um único usuário (normalmente dentro de um navegador web), e caches compartilhados, que ficam em intermediários entre clientes e servidores para atender a vários usuários.[1][7] A MDN Web Docs subdivide ainda mais os caches compartilhados em proxy caches, geralmente operados fora do controle do desenvolvedor do serviço, e caches gerenciados, implantados explicitamente pelos operadores de serviços, incluindo proxies reversos, CDNs e service workers que usam a Cache API.[7] Com a ampla adoção de HTTPS, os proxies de cache de rede no caminho geralmente apenas repassam o tráfego criptografado, sem inspecioná-lo nem armazenar suas respostas, exceto em ambientes corporativos controlados, nos quais um proxy de terminação TLS descriptografa o tráfego usando uma autoridade certificadora gerenciada pela organização.[7]

Um cache identifica respostas armazenadas por meio de uma chave de cache composta, no mínimo, pelo método da requisição e pela URI de destino, embora muitos caches implantados armazenem apenas respostas `GET`, indexadas pela URI.[1] Para recursos com negociação de conteúdo, os caches incorporam à chave de cache os cabeçalhos de requisição especificados no cabeçalho de resposta `Vary`.[1] A maioria dos itens em cache são respostas `200 (OK)` a requisições `GET`, embora redirecionamentos, respostas `404 (Not Found)` e respostas `206 (Partial Content)` também possam ser armazenados quando as regras permitirem.[1] Segundo a Seção 3 da RFC 9111, um cache compartilhado não deve armazenar uma resposta quando `no-store` está presente, quando `private` está presente sem permitir armazenamento compartilhado modificado, ou quando a requisição contém um cabeçalho `Authorization` sem uma diretiva de resposta que permita explicitamente o cache compartilhado. O armazenamento também exige um método reconhecido, um código de status final e um indicador de cacheabilidade, como `public`, `Expires`, `max-age`, `s-maxage`, uma extensão de cache ou um código de status heuristicamente cacheável.[1]

Respostas armazenadas podem estar em um de dois estados: frescas (reutilizáveis sem contatar o servidor de origem) ou obsoletas (exigindo validação na origem para serem renovadas, a menos que um cache desconectado seja autorizado a servir conteúdo obsoleto).[1][7] A frescor usa valores `delta-seconds` não negativos, limitados a `2147483648` (2^31, mais de 68 anos), para evitar estouro de inteiro.[1] Caches compartilhados informam o tempo decorrido desde o armazenamento pelo cabeçalho `Age`; por exemplo, uma resposta com `Cache-Control: max-age=604800` (uma semana), armazenada por um cache compartilhado por um dia, é servida com `Age: 86400`, deixando 518.400 segundos de frescor restante para os clientes a jusante.[7] Quando `Cache-Control` é omitido, o cache heurístico pode reutilizar respostas com cabeçalho `Last-Modified` por aproximadamente 10% do tempo decorrido desde a última modificação.[7] Como o cache HTTP básico não define um mecanismo de exclusão explícita, caches gerenciados como as CDNs oferecem purga fora de banda por meio de painéis, chamadas de API ou reinicializações, e podem executar lógica de cache personalizada, como regras em Varnish Configuration Language (VCL).[7]

| Cabeçalho ou diretiva | Escopo | Função no cache HTTP e de CDN |
| --- | --- | --- |
| `Cache-Control: max-age` | Caches privados e compartilhados | Define o tempo de frescor em segundos a partir da geração da resposta.[1][7] |
| `Cache-Control: s-maxage` | Caches compartilhados | Define o tempo de frescor especificamente para caches compartilhados.[1][2] |
| `Cache-Control: private` | Caches privados | Restringe o armazenamento de respostas personalizadas a caches de usuário único.[1][7] |
| `Cache-Control: no-store` | Todos os caches padrão | Impede que os caches armazenem a resposta.[1] |
| `Cache-Control: no-cache` | Todos os caches padrão | Exige validação na origem antes de reutilizar uma resposta armazenada.[1][2] |
| `Age` | Caches compartilhados | Informa os segundos decorridos desde a geração da resposta.[1][7] |
| `Expires` | HTTP/1.0 e HTTP/1.1 (legado) | Especifica a expiração do cache como um carimbo de data e hora explícito.[1][7] |
| `Vary` | Construção da chave de cache | Lista os cabeçalhos de requisição incorporados à chave de cache para negociação de conteúdo.[1] |

## Controle de cache HTTP direcionado e CDN-Cache-Control (RFC 9213)

As implantações de CDN frequentemente ficam dentro de topologias de cache em múltiplas camadas, ao lado de caches de servidores de origem, caches de rede de origem e caches de navegador, o que cria a necessidade de direcionar políticas de cache diferentes para cada classe de cache.[2] Embora `Cache-Control` inclua `s-maxage` para caches compartilhados, ele não oferece direcionamento consistente para outras diretivas, como `stale-while-revalidate`.[2] Implementações anteriores de CDN dependiam de cabeçalhos específicos de fornecedores, como `Surrogate-Control`, o que resultava em baixa interoperabilidade entre provedores.[2][7]

Em junho de 2022, a IETF publicou a RFC 9213 (Standards Track), Targeted HTTP Cache Control, de autoria de S. Ludin (Akamai), M. Nottingham (Fastly) e Y. Wu ([Cloudflare](https://mimirwiki.com/pt/wiki/cloudflare)).[2] A RFC 9213 estabelece uma convenção geral para cabeçalhos de resposta HTTP de controle de cache direcionado e define `CDN-Cache-Control` especificamente para caches de CDN.[2] Publicadores com uma relação de invalidação com sua CDN podem atribuir tempos de vida mais longos em `CDN-Cache-Control`, mantendo tempos mais curtos em `Cache-Control` para navegadores e outros intermediários.[2]

Os cabeçalhos de controle de cache direcionado são definidos como HTTP Dictionary Structured Fields, nos quais cada membro do dicionário é uma diretiva de cache de resposta HTTP (incluindo diretivas de extensão), com valores mapeados para os tipos Boolean, String, Token, Integer ou Decimal de Structured Fields.[2] Como o tratamento de erros difere do `Cache-Control`, as implementações usam um analisador de Structured Fields para os campos direcionados e ignoram qualquer campo vazio ou que produza erro de análise, recorrendo a outros mecanismos de controle de cache.[2]

Cada cache que implementa a RFC 9213 mantém uma lista ordenada de destino com nomes de cabeçalhos, da maior para a menor prioridade, como `[ExampleCDN-Cache-Control, CDN-Cache-Control]`.[2] Para cada resposta recebida, o cache seleciona o primeiro campo válido e não vazio da lista de destino para governar o comportamento de cache e ignora `Cache-Control` e `Expires` nessa resposta.[2] Campos direcionados ausentes da lista de destino de um cache devem ser repassados sem alterar o comportamento desse cache.[2] Caches que oferecem suporte devem implementar cinco diretivas dentro dos campos direcionados: `max-age`, `must-revalidate`, `no-store`, `no-cache` e `private`.[2] A precedência segue a de `Cache-Control`, portanto `no-store` e `no-cache` tornam `max-age` inoperante, e diretivas de extensão não reconhecidas são ignoradas.[2]

## Distribuição de serviços por anycast (RFC 4786)

O roteamento anycast, documentado na Best Current Practice da IETF RFC 4786 (BCP 126, dezembro de 2006) por J. Abley (Afilias Canada) e K. Lindqvist (Netnod Internet Exchange), torna um endereço de serviço acessível em dois ou mais nós discretos, e o sistema de roteamento entrega cada requisição do cliente a um deles.[5] A RFC 4786 descreve a prática para serviços da Internet em geral e usa servidores DNS como seu principal exemplo.[5] Para implantar anycast, um operador associa um endereço de serviço estável (IPv4 ou IPv6) a dois ou mais Anycast Nodes discretos e anuncia a acessibilidade desse endereço dentro de um sistema de roteamento.[5]

Quando um cliente envia pacotes a um endereço de serviço anycast, o sistema de roteamento direciona os datagramas a um dos nós disponíveis, com base na topologia da rede e na origem da requisição.[5] A região topológica de uma rede cujos pacotes alcançam um determinado nó é chamada de catchment (área de captação).[5] A RFC 4786 distingue dois escopos de implantação: o anycast de escopo local, que propaga rotas por meio de um Interior Gateway Protocol (IGP), de modo que um nó fique visível apenas dentro de um subconjunto do sistema de roteamento, e o anycast de escopo global, que anuncia a acessibilidade pela Internet global usando o Border Gateway Protocol (BGP, RFC 4271).[5] O anycast funciona sem exigir referências de servidores nem DNS de rodízio (round-robin), embora as aplicações possam combinar anycast com distribuição baseada em nomes quando necessário.[5]

A RFC 4786 documenta várias restrições operacionais inerentes à distribuição de serviços por anycast.[5]

- Estado e duração das transações: o anycast impõe limitações a transações de longa duração, ao estado de transações no servidor e à sincronização de dados entre nós.[5]
- Distribuição desigual de carga: o balanceamento de carga refinado entre nós anycast é difícil de alcançar, porque a topologia de roteamento determina o tamanho dos catchments, deixando as cargas de requisições e de tráfego geralmente desbalanceadas entre os nós, embora o anycast favoreça a confiabilidade e o escalonamento de granularidade grossa.[5]
- Monitoramento de disponibilidade: medir a disponibilidade é mais complexo sob anycast, porque a acessibilidade observada varia conforme a localização da rede do cliente, e a população de clientes atendida por cada nó não é estática nem confiavelmente determinística.[5]

## Padrões de interconexão de redes de distribuição de conteúdo (RFC 6707 e RFC 7336)

A Interconexão de Redes de Distribuição de Conteúdo (Content Delivery Network Interconnection, CDNI) permite que CDNs independentes operem em conjunto, de modo que uma CDN possa entregar conteúdo aos usuários finais em nome de outra.[3] O crescimento do tráfego de vídeo e multimídia levou operadores comerciais de CDN a ampliar sua capacidade, e muitos Network Service Providers (NSPs) passaram a implantar suas próprias CDNs.[3] Como uma única CDN pode não ter presença geográfica ou recursos suficientes próximos a todas as redes de acesso dos usuários finais, a interconexão de CDNs separadas reúne presenças e capacidades para a entrega ponta a ponta, dos Content Service Providers (CSPs) até os usuários finais.[3]

A IETF definiu esse problema na RFC 6707 (Informational, setembro de 2012, por B. Niven-Jenkins, F. Le Faucheur e N. Bitar) e estabeleceu a arquitetura geral na RFC 7336 (Informational, agosto de 2014, por L. Peterson, B. Davie e R. van Brandenburg); a RFC 7336 substitui a RFC 3466.[3][4] No modelo CDNI, um CSP contrata uma CDN autoritativa ou de montante (`uCDN`), que pode atender às requisições diretamente ou delegar a entrega a uma ou mais CDNs de jusante (`dCDN`), como uma CDN operada por um NSP. A última CDN de jusante, que atende ao usuário final, é a Delivering CDN.[3][4]

Durante um fluxo de entrega interconectado, um user agent primeiro contata a CDN de montante, que pode redirecionar a requisição por redirecionamento DNS ou HTTP para uma CDN de jusante mais próxima do usuário.[3][4] A RFC 7336 distingue o redirecionamento iterativo de requisições CDNI (em que a CDN de montante redireciona o cliente para o sistema de roteamento de requisições da CDN de jusante, com base em lógica local) do redirecionamento recursivo (em que a CDN de montante consulta primeiro a interface de redirecionamento da CDN de jusante e incorpora essa resposta, podendo redirecionar o cliente diretamente para um surrogate de jusante).[4] Se a CDN de jusante não tiver o item solicitado, ela o obtém da CDN de montante, que, quando necessário, o obtém do CSP.[3] As regras e os metadados da CDNI se aplicam a um `CDN-Domain` (um FQDN que representa um conjunto de conteúdo), enquanto um `Distinguished CDN-Domain` é alocado estritamente para aquisição ou redirecionamento entre CDNs e nunca aparece nas requisições dos clientes.[4]

| Interface CDNI | Momento da operação | Papel definido nas RFC 6707 e RFC 7336 |
| --- | --- | --- |
| CDNI Control Interface | Operações de bootstrap e de gatilho | Coordena ações administrativas e inclui a Trigger Interface para pré-posicionar, revalidar e purgar metadados e conteúdo mediante ações do CSP.[3][4] |
| CDNI Request Routing Interface | Síncrona e assíncrona | Lida com o redirecionamento DNS ou HTTP entre CDNs de montante e de jusante e troca anúncios dinâmicos de footprint.[3][4] |
| CDNI Metadata Interface | Síncrona ou assíncrona | Troca metadados de distribuição e políticas de entrega com escopo em CDN-Domains entre CDNs interconectadas.[3][4] |
| CDNI Logging Interface | Em tempo real e offline | Troca registros de entrega entre CDNs parceiras para contabilidade e visibilidade operacional.[3][4] |

## Limitações, obsolescência e riscos de segurança das redes de distribuição de conteúdo

As implantações de CDN envolvem compromissos operacionais e de segurança relacionados à obsolescência do cache, à privacidade em caches compartilhados, a interrupções de terceiros e à integridade dos ativos.[1][2][6][7]

Como o HTTP usa um modelo de frescor de ponta a ponta único, configurar tempos de frescor mais longos em uma CDN do que nos caches a jusante pode reduzir a eficiência dos caches a jusante.[2] A RFC 9213 ilustra essa interação com uma resposta servida com `Age: 1800`, `Cache-Control: max-age=600` e `CDN-Cache-Control: max-age=3600`: após 30 minutos, o objeto permanece fresco no cache da CDN, mas já aparece como obsoleto para os caches a jusante, regidos pelo limite de 600 segundos.[2] Além disso, um cache desconectado que não consegue alcançar um servidor de origem pode servir respostas obsoletas sob condições permitidas.[1]

Depender de uma CDN externa introduz uma dependência de disponibilidade de terceiros.[6] A MDN Web Docs observa que, se uma CDN de terceiros sofrer uma interrupção, for bloqueada em uma região ou encerrar suas operações de forma permanente, os sites que dependem dela deixam de funcionar.[6] Carregar bibliotecas de terceiros, como Bootstrap ou jQuery, a partir de um domínio de CDN externo também pode degradar o desempenho em alguns cenários: os navegadores precisam executar consultas DNS adicionais e estabelecer conexões com o host de terceiros, e os navegadores modernos particionam os caches HTTP por origem (usando dupla chave com a identidade do site de referência, para mitigar riscos de privacidade e de ataques de temporização). Assim, a mesma biblioteca de terceiros precisa ser baixada separadamente para cada site.[1][6]

Caches compartilhados de CDN também apresentam riscos de segurança e de isolamento de dados.[1][6][7] Comprometer uma CDN de terceiros permite que atacantes sirvam conteúdo malicioso aos visitantes de sites dependentes, o que torna necessárias salvaguardas no lado do cliente, como a Subresource Integrity (SRI), para ativos estáticos de terceiros.[6] Armazenar respostas personalizadas em um cache compartilhado sem marcá-las com `Cache-Control: private` pode expor os dados de um usuário a outros usuários, e a simples presença de um cookie não torna uma resposta HTTP privada.[7] A RFC 9111 identifica ainda o envenenamento de cache, ataques de temporização e o armazenamento de informações sensíveis como questões centrais de segurança dos sistemas de cache HTTP.[1]

## Perguntas frequentes

### O que é uma rede de distribuição de conteúdo (CDN)?

Uma rede de distribuição de conteúdo (CDN) é um grupo geograficamente distribuído de servidores que armazena cópias de conteúdo web e atende às requisições a partir de locais de borda próximos aos usuários finais. Atuando como um cache HTTP compartilhado e gerenciado entre clientes e servidores de origem, uma CDN reduz a latência, diminui a carga sobre os servidores de origem e melhora a disponibilidade. [6][7][8]

### Como o CDN-Cache-Control se diferencia do Cache-Control padrão?

As diretivas de Cache-Control padrão, definidas na RFC 9111, se aplicam amplamente a navegadores e caches compartilhados, com direcionamento por camada limitado. O CDN-Cache-Control, padronizado na RFC 9213 em junho de 2022, é um Dictionary Structured Field voltado especificamente para caches de CDN, para que os publicadores possam definir políticas de cache de CDN separadas, enquanto a CDN ignora Cache-Control e Expires nessa resposta. [2][7]

### O que é o roteamento anycast BGP segundo a RFC 4786?

O anycast BGP de escopo global, documentado na RFC 4786 (BCP 126), anuncia o mesmo endereço IP de serviço a partir de vários locais discretos, de modo que o sistema de roteamento escolhe o nó para cada requisição com base em sua topologia e no ponto de origem da requisição. Ele favorece a confiabilidade do serviço e o escalonamento de granularidade grossa, sem exigir referências DNS de rodízio, embora a carga de tráfego entre os nós tenda a permanecer desigual. [5]

### O que é a Interconexão de CDNs (CDNI)?

A Interconexão de CDNs (CDNI), descrita na RFC 6707 e enquadrada na RFC 7336, é uma relação entre CDNs separadas que permite a uma CDN autoritativa de montante delegar a entrega de conteúdo a uma CDN de jusante mais próxima dos usuários finais. Ela coordena a entrega em quatro áreas de interface: Control (incluindo uma Trigger Interface), Request Routing, Metadata e Logging. [3][4]

### Uma CDN pode expor dados pessoais de usuários ou servir conteúdo obsoleto?

Sim. Como a CDN opera como um cache compartilhado, armazenar respostas personalizadas sem a diretiva Cache-Control: private pode expor o conteúdo de um usuário a outros usuários, e cookies, por si só, não tornam uma resposta privada. Além disso, conceder à CDN um tempo de frescor maior do que o dos caches a jusante pode fazer com que as respostas cheguem já obsoletas a esses caches. [2][7]

### Quais riscos existem ao carregar bibliotecas estáticas de uma CDN de terceiros?

A MDN Web Docs lista três desvantagens em comparação com a hospedagem própria de ativos estáticos: uma interrupção, bloqueio regional ou encerramento de um provedor de terceiros pode quebrar os sites dependentes; uma CDN comprometida pode servir arquivos maliciosos, a menos que sejam adotados controles como a Subresource Integrity (SRI); e origens separadas acrescentam custos de consulta DNS e de conexão, enquanto a partição de cache do navegador impede o reaproveitamento de ativos entre sites. [6]

## Frases citáveis

- A IETF publicou a RFC 9111 (STD 98) em junho de 2022 como a especificação HTTP Caching em Standards Track, substituindo a RFC 7234. [1]
- A RFC 9213, publicada em junho de 2022 por autores da Akamai, Fastly e Cloudflare, define o cabeçalho de resposta HTTP CDN-Cache-Control para caches de CDN. [2]
- Segundo a RFC 9213, caches que implementam um campo de controle de cache direcionado devem oferecer suporte às diretivas max-age, must-revalidate, no-store, no-cache e private. [2]
- A RFC 4786 (BCP 126), publicada em dezembro de 2006, documenta práticas operacionais para distribuir serviços em múltiplos locais usando anycast IPv4 e IPv6 sobre IGP ou BGP. [5]
- As RFC 6707 (setembro de 2012) e RFC 7336 (agosto de 2014) definem a declaração do problema e o arcabouço para a Interconexão de Redes de Distribuição de Conteúdo (CDNI); a RFC 7336 substitui a RFC 3466. [3][4]
- Os navegadores modernos particionam os caches HTTP por origem por motivos de privacidade, o que exige o download separado de bibliotecas de CDN de terceiros em cada site. [6]
- Caches gerenciados, como as CDNs, permitem a exclusão explícita de respostas armazenadas por meio de painéis, chamadas de API ou reinicializações, uma capacidade fora da especificação básica de cache HTTP. [7]
- Em 2026-11-23, o Amazon CloudFront armazena objetos nos locais de borda por 24 horas por padrão, com tempo mínimo de expiração de 0 segundo e sem máximo fixo. [8]

## Linha do tempo

- 2006-12: A IETF publica a RFC 4786 (BCP 126), Operation of Anycast Services, documentando práticas de anycast IGP de escopo local e BGP de escopo global. [5]
- 2012-09: A IETF publica a RFC 6707, Content Distribution Network Interconnection (CDNI) Problem Statement, delimitando quatro interfaces CDNI. [3]
- 2014-08: A IETF publica a RFC 7336, Framework for Content Distribution Network Interconnection (CDNI), substituindo a RFC 3466. [4]
- 2022-06: A IETF publica a RFC 9111 (STD 98), HTTP Caching, substituindo a RFC 7234, junto com a RFC 9213, Targeted HTTP Cache Control, que padroniza o cabeçalho de resposta CDN-Cache-Control. [1][2]

## Fontes

1. RFC 9111: HTTP Caching. Internet Engineering Task Force (IETF). publicado 2022-06. https://www.rfc-editor.org/rfc/rfc9111.txt (verificado 2026-11-23; tier 1: government or public registry)
2. RFC 9213: Targeted HTTP Cache Control. Internet Engineering Task Force (IETF). publicado 2022-06. https://www.rfc-editor.org/rfc/rfc9213.txt (verificado 2026-11-23; tier 1: government or public registry)
3. RFC 6707: Content Distribution Network Interconnection (CDNI) Problem Statement. Internet Engineering Task Force (IETF). publicado 2012-09. https://www.rfc-editor.org/rfc/rfc6707.txt (verificado 2026-11-23; tier 1: government or public registry)
4. RFC 7336: Framework for Content Distribution Network Interconnection (CDNI). Internet Engineering Task Force (IETF). publicado 2014-08. https://www.rfc-editor.org/rfc/rfc7336.txt (verificado 2026-11-23; tier 1: government or public registry)
5. RFC 4786: Operation of Anycast Services. Internet Engineering Task Force (IETF). publicado 2006-12. https://www.rfc-editor.org/rfc/rfc4786.txt (verificado 2026-11-23; tier 1: government or public registry)
6. CDN - Glossary | MDN. MDN Web Docs. publicado 2025-07-11. https://developer.mozilla.org/en-US/docs/Glossary/CDN (verificado 2026-11-23; tier 3: official site)
7. HTTP caching - HTTP | MDN. MDN Web Docs. https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Caching (verificado 2026-11-23; tier 3: official site)
8. What is Amazon CloudFront? - Amazon CloudFront. Amazon Web Services. https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Introduction.html (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "Rede de Distribuição de Conteúdo." Versão 4ecd25eb, 2026-11-25. https://mimirwiki.com/pt/wiki/content-delivery-network
