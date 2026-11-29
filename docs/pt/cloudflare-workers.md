---
title: "Cloudflare Workers"
subtitle: "Plataforma de execução serverless da Cloudflare que executa JavaScript, TypeScript, Python, Rust e WebAssembly em isolates V8 e no runtime workerd"
canonical_url: https://mimirwiki.com/pt/wiki/cloudflare-workers
language: pt
page_class: entity
revision_sha256: 7a3205c79595c6d065d0599c388502d0ca72093e393e5496515453d1eb7e3dc3
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/pt/wiki/cloudflare-workers.md
  txt: https://mimirwiki.com/pt/wiki/cloudflare-workers.txt
  json: https://mimirwiki.com/pt/wiki/cloudflare-workers.json
  jsonld: https://mimirwiki.com/pt/wiki/cloudflare-workers.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-workers
  ko: https://mimirwiki.com/ko/wiki/cloudflare-workers
  ja: https://mimirwiki.com/ja/wiki/cloudflare-workers
  zh: https://mimirwiki.com/zh/wiki/cloudflare-workers
  es: https://mimirwiki.com/es/wiki/cloudflare-workers
  de: https://mimirwiki.com/de/wiki/cloudflare-workers
  fr: https://mimirwiki.com/fr/wiki/cloudflare-workers
  ru: https://mimirwiki.com/ru/wiki/cloudflare-workers
  it: https://mimirwiki.com/it/wiki/cloudflare-workers
  hi: https://mimirwiki.com/hi/wiki/cloudflare-workers
  ar: https://mimirwiki.com/ar/wiki/cloudflare-workers
---

# Cloudflare Workers

> O Cloudflare Workers é uma plataforma de computação serverless da Cloudflare que executa JavaScript, TypeScript, Python, Rust e WebAssembly em toda a sua rede global, usando isolates V8 e o runtime workerd. Anunciada em 2017, oferece APIs padrão da web, compatibilidade com Node.js e bindings de armazenamento. Até 2026-11-23, a Cloudflare oferece os planos Workers Free e Workers Paid, este último a partir de US$ 5 por mês.

O Cloudflare Workers é uma plataforma de computação serverless operada pela Cloudflare, Inc. que executa aplicações de desenvolvedores em toda a rede global da Cloudflare, usando isolates V8 e o runtime de código aberto workerd. Anunciada em 29 de setembro de 2017, a plataforma executa cargas de trabalho em JavaScript, TypeScript, Python, Rust e WebAssembly (Wasm), com APIs da plataforma web e um subconjunto de APIs do Node.js implementado nativamente. A Cloudflare lançou o workerd, o runtime de servidor para JavaScript e WebAssembly por trás do Cloudflare Workers, sob a licença Apache-2.0 em 27 de setembro de 2022. Até 2026-11-23, a Cloudflare oferece o plano Workers Free, limitado a 100.000 requisições por dia, e o plano Workers Paid, a partir de US$ 5 por mês no modelo de uso Standard, sem taxas de egress ou de largura de banda.

**Também conhecido como:** Workers, CF Workers, workerd

## Fatos principais

- **Desenvolvedora:** Cloudflare, Inc. [2]
- **Modelo de execução:** Isolates V8 em toda a rede global da Cloudflare [6]
- **Runtime de código aberto:** workerd (licença Apache-2.0) [10]
- **Limite do plano Workers Free:** 100.000 requisições por dia, 10 ms de tempo de CPU por invocação (em 2026-11-23) [4]
- **Preço do plano Workers Paid:** Mínimo de US$ 5 por mês (10 milhões de requisições e 30 milhões de ms de CPU incluídos) (em 2026-11-23) [4]

## Dados básicos

- **Desenvolvedora:** Cloudflare, Inc. (SEC CIK 0001477333) [2]
- **Anúncio inicial:** 29 de setembro de 2017 [12]
- **Motor de execução:** Motor JavaScript V8 (isolates) [6]
- **Runtime de código aberto:** workerd (licença Apache-2.0, beta anunciado em 27 de setembro de 2022) [11]
- **Linguagens de primeira classe:** JavaScript, TypeScript, Python, Rust (em 2026-11-23) [7]
- **Linguagens WebAssembly:** Alvos WebAssembly (Wasm), incluindo C, C++, Kotlin e Go (em 2026-11-23) [7]
- **Compatibilidade com Node.js:** Habilitada por padrão para datas de compatibilidade em 2026-08-04 ou posteriores (em 2026-11-23) [9]
- **Plano Workers Free:** 100.000 requisições por dia; 10 ms de tempo de CPU por invocação (em 2026-11-23) [4]
- **Plano Workers Paid:** Mínimo de US$ 5 por mês; 10 milhões de requisições e 30 milhões de ms de CPU incluídos; sem taxas de egress (em 2026-11-23) [4]
- **Memória por isolate:** 128 MB (heap JavaScript e alocações WebAssembly) (em 2026-11-23) [5]
- **Tamanho e inicialização do Worker:** Bundle de 64 MiB descompactado; limite de 1 segundo para inicialização (em 2026-11-23) [5]
- **Tempo máximo de CPU (Paid):** 5 minutos por requisição HTTP (30 segundos por padrão); 15 minutos para Cron Triggers de periodicidade horária ou maior (em 2026-11-23) [5]

## Arquitetura de isolates V8 do Cloudflare Workers e runtime workerd

O Cloudflare Workers executa as aplicações dos usuários no motor JavaScript V8 em toda a rede global de servidores distribuídos da [Cloudflare](https://mimirwiki.com/pt/wiki/cloudflare).[6] Cada servidor executa instâncias do runtime do Workers, e cada instância do runtime hospeda centenas ou milhares de isolates V8, que são contextos de execução leves com sandboxes de memória separados.[6] O runtime inicializa um único processo host do V8 por contêiner e executa scripts de usuários dentro de isolates nesse processo, ao passo que arquiteturas serverless baseadas em contêineres iniciam um processo ou uma máquina virtual de linguagem separados para cada função.[6] A documentação da Cloudflare afirma que um isolate V8 inicia cerca de cem vezes mais rápido e consome uma ordem de magnitude menos memória na inicialização do que um processo Node.js em um contêiner ou máquina virtual.[6]

Requisições roteadas para um subdomínio `*.workers.dev` ou para um domínio gerenciado pela Cloudflare invocam o handler `fetch(request, env, ctx)` exportado por um Worker, escrito com a sintaxe de ES modules, e recebem um objeto `Response`.[6] Cada instância de Worker processa requisições, inclusive requisições concorrentes que aguardam operações de I/O assíncronas, em um event loop de thread única.[6] Isolates podem ser despejados quando os recursos do host ficam escassos, quando um Worker atinge seus limites de recursos ou quando o código apresenta comportamento suspeito de escape do sandbox.[6] Como não há garantia de que duas requisições cheguem à mesma instância de um Worker, a Cloudflare recomenda não armazenar estado mutável no escopo global.[6]

O runtime de servidor de código aberto que executa o Cloudflare Workers é o `workerd` (pronunciado "worker-dee"), publicado no GitHub sob a licença Apache-2.0.[10][11] Desenvolvedores usam o `workerd` para hospedar por conta própria aplicações compatíveis com Workers, executar ambientes de desenvolvimento e teste locais ou operar um proxy HTTP programável de encaminhamento ou de reversão.[10] A Cloudflare documenta seis princípios de design para o `workerd`:[10]

- Design voltado primeiro para servidores, focado em cargas de trabalho de servidor e excluindo ambientes de CLI e GUI.[10]
- APIs integradas baseadas em padrões, alinhadas às especificações da plataforma web, como `fetch()`.[10]
- Nanoserviços, permitindo que componentes implantados de forma independente invoquem uns aos outros dentro do mesmo thread e processo.[10]
- Implantação homogênea entre as máquinas de um cluster, para simplificar o balanceamento de carga.[10]
- Capability bindings, que vinculam serviços e recursos externos por meio de referências explícitas, para reduzir a exposição a server-side request forgery (SSRF).[10]
- Compatibilidade retroativa baseada em datas, na qual cada identificador de versão do `workerd` corresponde à data de compatibilidade máxima que ele suporta, preservando o comportamento histórico das APIs para datas de compatibilidade mais antigas.[10]

O `workerd` é compilado com Bazel e testado em Linux e macOS (`x86-64` e `arm64`), além de Windows (`x86-64`).[10] Sua configuração nativa usa o formato de texto do Cap'n Proto, e `workerd serve wrangler.jsonc` também carrega configurações do Wrangler empacotadas com `esbuild`.[10] Até 2026-11-25, o repositório `cloudflare/workerd` no GitHub registrava 9,3 mil estrelas, 846 forks e 14.147 commits.[10] A Cloudflare alerta que o `workerd` isolado não é adequado como único sandbox endurecido contra bugs de implementação e exige uma máquina virtual ou sandbox externo para código não confiável, enquanto o serviço hospedado Cloudflare Workers aplica camadas adicionais de defesa em profundidade.[10]

## APIs de runtime do Cloudflare Workers, padrões web e compatibilidade com Node.js

O Cloudflare Workers implementa APIs da plataforma web para que o código das aplicações siga os padrões web de JavaScript em navegadores e runtimes de servidor.[8] Suas APIs de runtime integradas incluem Fetch, Request, Response, Headers, Cache, Streams (`ReadableStream`, `WritableStream` e `TransformStream`), Web Crypto, WebSockets, sockets TCP, Encoding, EventSource, MessageChannel, Performance e timers, Scheduler, HTMLRewriter, chamada de procedimento remoto (RPC), Contexto (`ctx`), Bindings (`env`) e handlers de eventos para Fetch, Scheduled, Queue, Email, Alarm, Tail e Connect.[8]

A documentação de APIs de runtime da Cloudflare afirma que o Workers reutiliza APIs da plataforma web para garantir interoperabilidade entre runtimes JavaScript do WinterCG.[8] No ecossistema de padrões mais amplo, o Comitê Técnico 55 da Ecma International, conhecido como WinterTC (Technical Committee on Web-interoperable Server Runtimes), padroniza um conjunto mínimo de APIs comum à web para runtimes JavaScript do lado do servidor, colabora com a WHATWG e a W3C em especificações de APIs web e publica padrões de APIs interoperáveis para o servidor.[1]

Para executar pacotes npm que dependem de bibliotecas do Node.js, o Cloudflare Workers oferece um subconjunto de APIs do Node.js por meio de dois mecanismos: implementações nativas integradas, voltadas à versão Current do Node.js, e shims de polyfill injetados pelo Wrangler via `unenv`, cujos métodos não implementados não fazem nada (no-op) ou lançam erros.[9] O comportamento do runtime é controlado pela data de compatibilidade e pelas flags de compatibilidade de um Worker.[8][9] Para datas de compatibilidade em 2026-08-04 ou posteriores, o Cloudflare Workers habilita por padrão `nodejs_compat` e `nodejs_compat_v2`, enquanto projetos que optarem por não usá-las devem adicionar `no_nodejs_compat` e `no_nodejs_compat_v2`.[9] Datas de compatibilidade de 2024-09-23 a 2026-08-03 aderem pela flag `nodejs_compat`, que também habilita a injeção automática de polyfills do `unenv`; uma flag separada, `nodejs_als`, habilita apenas o `AsyncLocalStorage`.[9]

Até 2026-11-23, a Cloudflare documenta a seguinte cobertura de compatibilidade com o runtime Node.js:[9]

- Módulos com suporte nativo: `assert`, `AsyncLocalStorage`, `Buffer`, `crypto`, Debugger (via integração com o Chrome DevTools), Diagnostics Channel, Errors, `EventEmitter`, `fs`, Globals, `http`, `https`, `net`, `path`, `process`, Punycode (descontinuado), Query strings, `stream`, `StringDecoder`, `timers`, `url`, `util`, API Web Crypto, API Web Streams e `zlib`.[9]
- Módulos com suporte parcial: Console, `dns`, Module, OS, Performance hooks, Test runner e `tls` (TLS/SSL).[9]
- Stubs não funcionais que apenas permitem importação, habilitados com `nodejs_compat` conforme a data de compatibilidade: `node:http2` (2025-09-01), `node:vm` (2025-10-01), `node:cluster`, `node:domain`, `node:trace_events` e `node:wasi` (2025-12-04), `node:_stream_wrap`, `node:dgram`, `node:inspector` e `node:sqlite` (2026-01-29), e `node:child_process`, `node:readline`, `node:repl`, `node:tty`, `node:v8` e `node:worker_threads` (2026-03-17).[9]

## Linguagens, ferramentas de desenvolvimento e bindings do Cloudflare Workers

O Cloudflare Workers oferece suporte a várias linguagens de programação, ferramentas de desenvolvimento local, frameworks web e vinculações diretas a serviços da plataforma Cloudflare.[3][7] Até 2026-11-23, a plataforma lista suporte de primeira classe a quatro linguagens: JavaScript, TypeScript, Python (por meio de Python Workers) e Rust (rotulada como Beta na navegação da documentação).[3][7] Por meio do suporte a binários WebAssembly (Wasm), os desenvolvedores também podem implantar Workers escritos em linguagens compiladas para Wasm, incluindo C, C++, Kotlin e Go.[7]

Os desenvolvedores criam, testam e implantam Workers usando a CLI Wrangler, o Cloudflare Vite Plugin, o Miniflare, a integração com Vitest e o CI/CD integrado do Workers Builds (com integrações com GitHub e GitLab), ou pipelines externos como GitHub Actions e GitLab CI/CD.[3] A Cloudflare publica guias de frameworks para aplicações web e de API, incluindo React, Vue, SvelteKit, Next.js (usando o adaptador OpenNext), Astro, React Router, Remix 3, Nuxt, Angular, Hono, TanStack Start, Qwik, Solid, FastAPI e Flask.[3] Assets estáticos de front-end podem ser servidos diretamente pela [rede de distribuição de conteúdo](https://mimirwiki.com/pt/wiki/content-delivery-network) da Cloudflare e são armazenados em cache junto com a lógica do Worker, e o Smart Placement otimiza o roteamento de requisições de back-end em direção a armazenamentos de dados externos.[3] Até 2026-11-23, a documentação do Cloudflare Workers também publica um índice [llms.txt](https://mimirwiki.com/pt/wiki/llms-txt), o `llms-full.txt`, visualizações [Markdown](https://mimirwiki.com/pt/wiki/markdown) por página e links para os servidores do [Model Context Protocol](https://mimirwiki.com/pt/wiki/model-context-protocol) da Cloudflare.[3]

No formulário do ano fiscal de 2025 da Cloudflare registrado na [SEC EDGAR](https://mimirwiki.com/pt/wiki/sec-edgar), a empresa classifica o Cloudflare Workers, o Cloudflare Workers for Platforms (um ambiente de execução gerenciado multi-tenant no qual clientes de plataforma executam código de usuários finais) e o Cloudflare Pages dentro de suas soluções de desenvolvimento de Compute.[2] Os Workers se conectam a serviços de armazenamento, computação, IA e mídia por meio de `env` bindings explícitos:[2][3]

- Armazenamento e bancos de dados: Durable Objects (coordenação em tempo real com estado), D1 (banco SQL serverless), Workers KV (armazenamento chave-valor distribuído globalmente, com leituras em cache de borda), Queues (filas de mensagens assíncronas sem cobrança de egress), Hyperdrive (pool de conexões, otimização de roteamento e cache de consultas para bancos externos) e R2 (armazenamento de objetos sem taxas de egress).[2][3]
- Computação e IA: Workers AI (inferência de machine learning em GPUs serverless), Workflows (execução durável em múltiplas etapas com novas tentativas automáticas), Vectorize (banco de dados vetorial para embeddings e busca semântica), Browser Run (instâncias de navegador serverless programáticas), Service bindings (chamadas HTTP e RPC do tipo `WorkerEntrypoint` entre Workers), Dynamic Worker Loaders e o Dispatcher do Workers for Platforms.[2][3]
- Bindings de mídia e operação: Cache, Images, Stream, Media Transformations, Assets, Analytics Engine, Rate Limiting, Secrets, Secrets Store (Beta), certificados mTLS e variáveis de ambiente.[3]

## Planos e preços do Cloudflare Workers

O Cloudflare Workers é oferecido no plano Workers Free, no plano Workers Paid com mínimo mensal de conta de US$ 5 e em contas Workers Enterprise, sob contrato.[4] As contas são criadas por padrão no Workers Free, que oferece cotas diárias de uso para Workers, Pages Functions, Workers KV e Hyperdrive.[4] O Workers Paid usa o modelo de uso Standard, concede franquias mensais que cobrem Workers, Pages Functions, Workers KV, Hyperdrive e Durable Objects, e não aplica taxas adicionais de transferência de dados (egress) ou de largura de banda.[4] Todas as Pages Functions seguem as mesmas regras de cobrança dos Workers.[4] Os modelos de uso legados (Workers Unbound e Workers Bundled) ainda aparecem em algumas configurações antigas, e a Cloudflare migrou os Workers Bundled para o preço Standard em 1º de março de 2024, com um limite automático de CPU de 50 milissegundos.[4]

Até 2026-11-23, a Cloudflare publica os seguintes preços de computação do Workers nos níveis Free e Paid (Standard):[4]

| Métrica | Workers Free | Workers Paid (Standard) |
| --- | --- | --- |
| Assinatura base | US$ 0 | Mínimo de US$ 5 por mês |
| Requisições de entrada | 100.000 por dia | 10 milhões por mês incluídos, depois US$ 0,30 por milhão adicional |
| Duração (tempo de parede) | Sem cobrança | Sem cobrança e sem limite |
| Tempo de CPU | 10 ms por invocação | 30 milhões de ms de CPU por mês incluídos, depois US$ 0,02 por milhão adicional de ms |
| Tempo máximo de CPU por invocação | 10 ms | 5 minutos em HTTP (30 segundos por padrão); 15 minutos para Cron Triggers de periodicidade horária ou maior |
| Requisições de assets estáticos | Gratuitas e ilimitadas | Gratuitas e ilimitadas |

A Cloudflare não cobra por subrequisições de saída iniciadas por um Worker.[4] Conexões WebSocket contam como uma única requisição no handshake inicial de Upgrade, enquanto as mensagens roteadas não geram cobrança por requisição.[4] Quando o Workers Caching está habilitado, os acertos de cache são cobrados pela taxa por requisição (incluindo assets estáticos e chamadas entre Workers), e o tempo de CPU é cobrado somente quando o Worker é executado em um miss ou bypass de cache.[4] Os proprietários de contas podem configurar um limite de gastos do Workers que bloqueia novas invocações quando as cobranças de requisições e CPU que excedem a franquia ultrapassam um limite escolhido (sem contar a assinatura de US$ 5), ou configurar alertas de e-mail sem bloqueio.[4]

A página de preços do Cloudflare Workers também lista franquias e taxas excedentes para serviços complementares para desenvolvedores, em 2026-11-23:[4]

| Serviço e métrica | Workers Free | Workers Paid |
| --- | --- | --- |
| Eventos de Workers Logs gravados | 200.000 por dia (retenção de 3 dias) | 20 milhões por mês incluídos, depois US$ 0,60 por milhão (retenção de 7 dias) |
| Logpush de Workers Trace Events | Indisponível | 10 milhões de requisições por mês incluídas, depois US$ 0,05 por milhão |
| Chaves lidas do Workers KV | 100.000 por dia | 10 milhões por mês incluídas, depois US$ 0,50 por milhão |
| Chaves do Workers KV gravadas, excluídas ou listadas | 1.000 por dia cada | 1 milhão por mês incluído, depois US$ 5,00 por milhão cada |
| Armazenamento e namespaces do Workers KV | 1 GB; 1.000 namespaces | 1 GB (+US$ 0,50/GB-mês); primeiros 1.000 namespaces (+US$ 0,10 por namespace adicional/mês) |
| Consultas de banco do Hyperdrive | 100.000 por dia | Ilimitadas |
| Operações padrão do Queues (por fragmento de mensagem de 64 KB) | 10.000 por dia (retenção de 24 horas; 10.000 filas) | 1 milhão por mês (+US$ 0,40 por milhão; retenção padrão de 4 dias, até 14 dias; as primeiras 10.000 filas incluídas, +US$ 0,10 por fila adicional/mês) |
| Etapas e armazenamento do Workflows | 3.000 etapas por dia; 1 GB-mês (requisições compartilhadas com os Workers) | 500.000 etapas por mês (+US$ 0,80 por 100.000); 1 GB-mês (+US$ 0,20/GB-mês) |
| Linhas lidas no D1 | 5 milhões por dia | 25 bilhões por mês incluídos, depois US$ 0,001 por milhão |
| Linhas gravadas no D1 | 100.000 por dia | 50 milhões por mês incluídos, depois US$ 1,00 por milhão |
| Armazenamento e bancos do D1 | 5 GB no total; 10 bancos | 5 GB (+US$ 0,75/GB-mês); 100.000 bancos (+US$ 0,10 por banco adicional/mês) |

A Cloudflare informa que o Workers Logs passará a adotar os preços do Cloudflare Observability a partir de 1º de dezembro de 2026, e que a cobrança de etapas e armazenamento do Workflows começa na data anunciada no changelog de cobrança do Workflows.[4] O Queues mede operações em cada mensagem individual por fragmento de 64 KB (1 KB definido como 1.000 bytes, com cerca de 100 bytes de metadados internos), de modo que uma entrega típica consome três operações (gravação, leitura e exclusão), sem taxas de egress.[4]

## Limites operacionais e de recursos do Cloudflare Workers

O Cloudflare Workers aplica limites de conta, de execução, de rede e de implantação nos planos Workers Free e Workers Paid.[5] Até 2026-11-23, a Cloudflare lista os seguintes limites principais de conta e de plataforma:[5]

| Limite | Workers Free | Workers Paid |
| --- | --- | --- |
| Requisições diárias | 100.000 por dia (reinicia às 00:00 UTC) | Sem limite |
| Tempo de CPU por requisição HTTP | 10 ms | 5 minutos (30 segundos por padrão) |
| Tempo de CPU por Cron Trigger | 10 ms | 5 minutos (intervalo menor que 1 hora); 15 minutos (intervalo de 1 hora ou maior) |
| Memória por isolate | 128 MB | 128 MB |
| Subrequisições por invocação | 50 (1.000 para serviços internos) | 10.000 (configurável até 10 milhões) |
| Conexões de saída simultâneas aguardando headers | 6 | 6 |
| Variáveis de ambiente por Worker (secrets e textos) | 64 (5 KB cada) | 128 (5 KB cada) |
| Tamanho do bundle do Worker (descompactado) | 64 MiB | 64 MiB |
| Tempo de inicialização do Worker (escopo global) | 1 segundo | 1 segundo |
| Workers por conta | 100 | 500 |
| Retenção de versões | 30 dias (100 versões mais recentes mantidas) | 30 dias (100 versões mais recentes mantidas) |
| Cron Triggers por conta | 5 | 1.000 |
| Arquivos de assets estáticos por versão do Worker | 20.000 (25 MiB por arquivo) | 100.000 (25 MiB por arquivo) |

O tempo de CPU conta apenas a execução ativa do script e exclui o tempo de espera por I/O de rede, como `fetch()`, leituras do KV ou consultas a bancos de dados.[5] A Cloudflare informa que um Worker médio consome cerca de 2,2 ms de CPU por requisição, enquanto cargas de trabalho mais pesadas, que envolvem autenticação, renderização no servidor ou análise de payloads grandes, normalmente usam de 10 a 20 ms.[5] Exceder o limite diário de requisições do Workers Free dispara o Erro 1027 (com rotas configuráveis como fail open, para ignorar o Worker, ou fail closed, para retornar a página de erro).[5] Exceder os limites de CPU ou memória retorna o Erro 1102 (`exceededCpu` ou `exceededMemory` nas análises e no Logpush), e exceder o limite global de inicialização de 1 segundo rejeita a implantação com o código de erro 10021.[5]

O limite de 128 MB de memória abrange o heap JavaScript e as alocações WebAssembly de um isolate inteiro, que pode atender várias requisições concorrentes.[5] Quando um isolate ultrapassa 128 MB, o runtime permite que as requisições em andamento sejam concluídas e direciona novas requisições para um isolate novo, cancelando requisições recebidas somente sob carga extrema.[5] Workers acionados por HTTP não têm limite rígido de duração em tempo de parede enquanto o cliente permanecer conectado, e `ctx.waitUntil()` pode estender a execução por até 30 segundos após o término de uma resposta ou a desconexão do cliente. Cron Triggers, Alarms de Durable Objects e consumidores de Queues têm duração em tempo de parede limitada a 15 minutos.[5] Durante atualizações rotineiras do runtime, os processos da versão anterior têm até 20 minutos para drenar respostas HTTP em streaming e WebSockets existentes.[5]

Cada requisição de nível superior (incluindo Workers invocados por meio de Service bindings) permite até seis conexões de saída simultâneas aguardando os headers da resposta, considerando `fetch()`, KV, Cache, R2, Queues, `connect()` TCP e WebSockets de saída. As conexões adicionais ficam em fila até que os headers cheguem.[5] Os limites de requisição e resposta restringem URLs a 16 KB e os headers totais de requisição ou de resposta a 128 KB cada, sem limite imposto ao tamanho do corpo da resposta (sujeito aos limites de cache da CDN de 512 MB nos planos Free, Pro e Business e de 5 GB no Enterprise).[5] Os limites do corpo de requisições de entrada dependem do plano Cloudflare do domínio: 100 MB nos planos Free e Pro, 200 MB no Business e até 5 GB em autoatendimento no Enterprise (retornando HTTP 413 se excedido). Já os corpos de HTTP de saída enviados por Durable Objects ou Containers têm padrão de 100 MiB.[5] Os limites de roteamento permitem 1.000 rotas por zona (50 durante sessões de `wrangler dev --remote` ou Quick Editor), 100 domínios personalizados por zona e 1.000 zonas roteadas por Worker.[5] Plataformas multi-tenant que precisam de mais de 500 Workers podem usar o Workers for Platforms, que oferece um número ilimitado de Workers de usuários.[5]

## Histórico do Cloudflare Workers e divulgações operacionais

O Cloudflare Workers foi apresentado em 29 de setembro de 2017, no Cloudflare Blog, durante a Birthday Week, como uma forma de executar Service Workers de JavaScript na borda da rede da Cloudflare.[12] Uma atualização datada de 13 de março de 2018 foi posteriormente acrescentada ao anúncio de lançamento, registrando a disponibilidade da plataforma.[12] Cinco anos após o lançamento inicial, em 27 de setembro de 2022, a Cloudflare anunciou a primeira versão beta do `workerd`, liberando como software de código aberto, sob a licença Apache-2.0, o código de runtime em JavaScript e WebAssembly por trás do Cloudflare Workers.[11]

Em 1º de março de 2024, a Cloudflare migrou contas do antigo preço Bundled para o modelo de uso Standard.[4] A partir da data de compatibilidade 2024-09-23, habilitar `nodejs_compat` fazia com que o Wrangler injetasse polyfills do `unenv` automaticamente.[9] Stubs apenas de importação para módulos do Node.js, como `node:http2`, `node:vm`, `node:sqlite`, `node:child_process` e `node:worker_threads`, são habilitados com `nodejs_compat` em datas de compatibilidade de 2025-09-01 a 2026-03-17, e, para datas de compatibilidade de 2026-08-04 ou posteriores, os Workers habilitam `nodejs_compat` e `nodejs_compat_v2` por padrão.[9] A Cloudflare também programou a adoção, pelo Workers Logs, dos preços do Cloudflare Observability em 1º de dezembro de 2026.[4]

No formulário do ano fiscal de 2025 da [Cloudflare](https://mimirwiki.com/pt/wiki/cloudflare) registrado na [SEC EDGAR](https://mimirwiki.com/pt/wiki/sec-edgar), a empresa afirma que o uso de suas soluções de desenvolvimento pelos clientes, incluindo o Cloudflare Workers, abriu um novo mercado para ela em armazenamento e computação, e que acredita estar competindo cada vez mais com provedores de nuvem pública por cargas de trabalho de armazenamento e computação.[2] Nas mesmas divulgações de riscos, a Cloudflare relatou um incidente operacional em junho de 2025, no qual a infraestrutura de armazenamento de terceiros usada pelo serviço Workers KV falhou, causando uma interrupção de vários horas que afetou parte dos serviços e clientes da Cloudflare.[2] A Cloudflare afirmou que a interrupção de junho de 2025 não teve impacto material em seus negócios, resultados operacionais ou condição financeira.[2]

## Perguntas frequentes

### Como o Cloudflare Workers executa código usando isolates V8?

O Cloudflare Workers executa o motor JavaScript V8 dentro de processos compartilhados do sistema operacional e aloca um isolate V8 leve, com memória isolada, para cada aplicação de usuário. Uma única instância do runtime executa centenas ou milhares de isolates e alterna entre eles, pagando o custo de inicialização do processo do runtime apenas uma vez por contêiner. A documentação da Cloudflare informa que os isolates iniciam cerca de cem vezes mais rápido e consomem uma ordem de magnitude menos memória na inicialização do que um processo Node.js em um contêiner ou máquina virtual. [6]

### O que é o workerd e sob qual licença ele é distribuído?

O workerd (pronunciado "worker-dee") é o runtime de servidor JavaScript e WebAssembly de código aberto baseado no mesmo código que alimenta o Cloudflare Workers, distribuído sob a licença Apache-2.0. A Cloudflare anunciou sua primeira versão beta em 27 de setembro de 2022, para desenvolvimento local, hospedagem própria de aplicações Workers e proxy HTTP programável. A Cloudflare observa que o workerd isolado exige um sandbox externo, como uma máquina virtual, ao executar código não confiável. [10][11]

### Quanto custa o Cloudflare Workers?

Até 2026-11-23, a Cloudflare oferece o plano Workers Free, sem custo, com 100.000 requisições por dia e 10 milissegundos de tempo de CPU por invocação, além do plano Workers Paid, com mínimo mensal de conta de US$ 5. No modelo de uso Standard, o Workers Paid inclui 10 milhões de requisições e 30 milhões de milissegundos de CPU por mês, cobra US$ 0,30 por milhão adicional de requisições e US$ 0,02 por milhão adicional de milissegundos de CPU, e não aplica cobranças de duração nem de largura de banda de egress. Requisições de assets estáticos e subrequisições iniciadas pelo Worker são gratuitas. [4]

### Quais são os principais limites de recursos nos planos Free e Paid do Cloudflare Workers?

Até 2026-11-23, os planos Workers Free e Workers Paid aplicam 128 MB de memória por isolate, um bundle de 64 MiB descompactado, um limite de 1 segundo para inicialização e 6 conexões de saída simultâneas aguardando os headers da resposta. O Workers Free limita o tráfego diário a 100.000 requisições, o tempo de CPU em HTTP a 10 ms, as subrequisições a 50 por requisição e a conta a 100 Workers e 5 Cron Triggers. O Workers Paid remove o limite diário de requisições e amplia os limites para 5 minutos de tempo de CPU em HTTP (30 segundos por padrão), 10.000 subrequisições por requisição (configurável até 10 milhões), 500 Workers e 1.000 Cron Triggers. [5]

### Quais linguagens de programação o Cloudflare Workers suporta?

Até 2026-11-23, o Cloudflare Workers oferece suporte de primeira classe a JavaScript, TypeScript, Python (por meio de Python Workers) e Rust. Como o runtime também executa WebAssembly (Wasm), os desenvolvedores podem compilar linguagens adicionais, incluindo C, C++, Kotlin e Go, para rodar nos Workers. [7]

### O Cloudflare Workers oferece suporte a APIs do Node.js?

Sim. Até 2026-11-23, o Cloudflare Workers implementa nativamente, no runtime, um subconjunto de APIs do Node.js, incluindo Buffer, crypto, fs, http, https, net, path, process, stream, timers, url, util, zlib e AsyncLocalStorage, complementado por polyfills do unenv do Wrangler e por módulos stub apenas de importação. Para datas de compatibilidade em 2026-08-04 ou posteriores, nodejs_compat e nodejs_compat_v2 são habilitados por padrão, sem flags adicionais. [9]

## Frases citáveis

- A Cloudflare anunciou o Cloudflare Workers em 29 de setembro de 2017, no Cloudflare Blog. [12]
- O Cloudflare Workers executa código de usuários dentro de isolates V8 hospedados em processos de runtime compartilhados em toda a rede global da Cloudflare. [6]
- A Cloudflare lançou a primeira versão beta do workerd, o runtime JavaScript e WebAssembly que alimenta o Cloudflare Workers, sob a licença Apache-2.0, em 27 de setembro de 2022. [10][11]
- Até 2026-11-23, o Cloudflare Workers oferece suporte de primeira classe a JavaScript, TypeScript, Python e Rust, além de alvos de compilação WebAssembly (Wasm), incluindo C, C++, Kotlin e Go. [7]
- Para datas de compatibilidade em 2026-08-04 ou posteriores, o Cloudflare Workers habilita por padrão tanto nodejs_compat quanto nodejs_compat_v2. [9]
- Até 2026-11-23, o plano Workers Free permite 100.000 requisições por dia e 10 milissegundos de tempo de CPU por invocação, enquanto o plano Workers Paid tem mínimo mensal de US$ 5 e inclui 10 milhões de requisições e 30 milhões de milissegundos de CPU por mês, sem cobranças de egress. [4]
- Até 2026-11-23, o Cloudflare Workers aplica um limite de memória de 128 MB por isolate, um limite de tamanho descompactado do Worker de 64 MiB e um limite de inicialização de 1 segundo, tanto no plano Free quanto no Paid. [5]
- O formulário do ano fiscal de 2025 da Cloudflare na SEC divulga que uma falha de junho de 2025 na infraestrutura de armazenamento de terceiros usada pelo Workers KV causou uma interrupção de serviço de várias horas, sem impacto financeiro material. [2]

## Linha do tempo

- 2017-09-29: A Cloudflare anuncia o Cloudflare Workers no Cloudflare Blog, apresentando Service Workers de JavaScript executados na borda da rede da Cloudflare. [12]
- 2018-03-13: A Cloudflare acrescenta uma atualização à publicação de lançamento do Cloudflare Workers, de setembro de 2017, registrando a disponibilidade do serviço. [12]
- 2022-09-27: A Cloudflare anuncia a primeira versão beta do workerd, tornando de código aberto o runtime JavaScript e WebAssembly do Cloudflare Workers sob a licença Apache-2.0. [11]
- 2024-03-01: A Cloudflare migra contas Workers Bundled legadas para o modelo de uso Standard e aplica um limite automático de CPU de 50 milissegundos aos Workers Bundled migrados. [4]
- 2024-09-23: O Cloudflare Workers passa a injetar automaticamente os polyfills do unenv do Wrangler quando nodejs_compat está habilitado em datas de compatibilidade a partir desta. [9]
- 2025-06: Uma falha na infraestrutura de armazenamento de terceiros usada pelo Workers KV causa uma interrupção de serviço de várias horas, divulgada no formulário do ano fiscal de 2025 da Cloudflare na SEC. [2]
- 2026-08-04: O Cloudflare Workers habilita por padrão tanto nodejs_compat quanto nodejs_compat_v2 para Workers configurados com esta data de compatibilidade ou posterior. [9]

## Fontes

1. WinterTC. Ecma International (WinterTC). https://wintertc.org/ (verificado 2026-11-23; tier 1: government or public registry)
2. cloud-20251231. U.S. Securities and Exchange Commission (EDGAR). https://www.sec.gov/Archives/edgar/data/1477333/000147733326000016/cloud-20251231.htm (verificado 2026-11-23; tier 1: government or public registry)
3. Overview · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/ (verificado 2026-11-23; tier 3: official site)
4. Pricing · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/platform/pricing/ (verificado 2026-11-23; tier 3: official site)
5. Limits · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/platform/limits/ (verificado 2026-11-23; tier 3: official site)
6. How Workers works · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/reference/how-workers-works/ (verificado 2026-11-23; tier 3: official site)
7. Languages · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/languages/ (verificado 2026-11-23; tier 3: official site)
8. Runtime APIs · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/runtime-apis/ (verificado 2026-11-23; tier 3: official site)
9. Node.js compatibility · Cloudflare Workers docs. Cloudflare. https://developers.cloudflare.com/workers/runtime-apis/nodejs/ (verificado 2026-11-23; tier 3: official site)
10. GitHub - cloudflare/workerd: The JavaScript / Wasm runtime that powers Cloudflare Workers · GitHub. Cloudflare (GitHub). https://github.com/cloudflare/workerd (verificado 2026-11-23; tier 3: official site)
11. Introducing workerd: the Open Source Workers runtime | Cloudflare Blog. The Cloudflare Blog. publicado 2022-09-27. https://blog.cloudflare.com/workerd-open-source-workers-runtime/ (verificado 2026-11-23; tier 3: official site)
12. Introducing Cloudflare Workers: Run JavaScript Service Workers at the Edge | Cloudflare Blog. The Cloudflare Blog. publicado 2017-09-29. https://blog.cloudflare.com/introducing-cloudflare-workers/ (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "Cloudflare Workers." Versão 7a3205c7, 2026-11-25. https://mimirwiki.com/pt/wiki/cloudflare-workers
