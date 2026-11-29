---
title: "Rust (Linguagem de Programação)"
subtitle: "Linguagem de programação de sistemas multiparadigma que impõe segurança de memória e segurança de threads em tempo de compilação, sem coletor de lixo"
canonical_url: https://mimirwiki.com/pt/wiki/rust-programming-language
language: pt
page_class: entity
revision_sha256: 1369c5aba77bddbd7d3690bbc23994983e67b871eb4cf048b38f622aecfabeba
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/rust-programming-language.md
  txt: https://mimirwiki.com/pt/wiki/rust-programming-language.txt
  json: https://mimirwiki.com/pt/wiki/rust-programming-language.json
  jsonld: https://mimirwiki.com/pt/wiki/rust-programming-language.jsonld
translations:
  en: https://mimirwiki.com/wiki/rust-programming-language
  ko: https://mimirwiki.com/ko/wiki/rust-programming-language
  ja: https://mimirwiki.com/ja/wiki/rust-programming-language
  zh: https://mimirwiki.com/zh/wiki/rust-programming-language
  es: https://mimirwiki.com/es/wiki/rust-programming-language
  de: https://mimirwiki.com/de/wiki/rust-programming-language
  fr: https://mimirwiki.com/fr/wiki/rust-programming-language
  ru: https://mimirwiki.com/ru/wiki/rust-programming-language
  it: https://mimirwiki.com/it/wiki/rust-programming-language
  hi: https://mimirwiki.com/hi/wiki/rust-programming-language
  ar: https://mimirwiki.com/ar/wiki/rust-programming-language
---

# Rust (Linguagem de Programação)

> Em 12 de novembro de 2026, a Rust Release Team lançou a versão estável marco Rust 1.100.0, dentro do ciclo de lançamentos de seis semanas. Após 10 anos e cinco tentativas anteriores de estabilização, a Rust 1.100.0 estabilizou o tipo never (!) em todas as posições de tipo (tornando core::convert::Infallible um alias de tipo para ! e definindo o fallback do tipo never como ! em todas as edições), junto com a trait central Allocator (std::alloc::Allocator para Box e Vec), core::mem::DropGuard, core::mem::conjure_zst, a verificação unused_dependencies da tabela [lints.cargo] do Cargo, um novo layout intermediário de build-dir e os cooldowns de dependências do Cargo (global-min-publish-age).

Rust é uma linguagem de programação de sistemas compilada, multiparadigma e de uso geral, originalmente projetada por Graydon Hoare na Mozilla Research em 2006. Alcançou a versão 1.0 em maio de 2015 e é mantida desde fevereiro de 2021 pela organização sem fins lucrativos Rust Foundation. Por meio de um sistema de tipos de posse (ownership), empréstimo (borrowing) e tempos de vida (lifetimes), aplicado em tempo de compilação, sem coletor de lixo nem ambiente de execução obrigatório, o Rust previne erros de segurança de memória (como a desreferenciação de ponteiros nulos ou pendentes e estouros de buffer) e corridas de dados (data races) em código concorrente.

**Também conhecido como:** Rust, rust-lang, rustc, Cargo, Rust 1.100.0

## Fatos principais

- **Organização Mantenedora:** The Rust Foundation (organização sem fins lucrativos 501(c)(6); presidente do Conselho Nell Shamrell-Harrington) (em 2026-11-23) [2]
- **Última Versão Estável:** Rust 1.100.0 (lançada em 12 de novembro de 2026) (em 2026-11-12) [4]
- **Edições da Linguagem:** Rust 2015, Rust 2018, Rust 2021 e Rust 2024 [3]
- **Recursos Principais da 1.100.0:** Tipo never (!) estabilizado, API std::alloc::Allocator, DropGuard, min-publish-age do Cargo (em 2026-11-12) [4]

## Dados básicos

- **Projetista Original:** Graydon Hoare (originalmente patrocinado pela Mozilla Research) [1]
- **Mantenedores:** The Rust Foundation e The Rust Project Teams [2]
- **Primeira Versão Estável (1.0.0):** 15 de maio de 2015 [3]
- **Versão Estável Atual:** 1.100.0 (12 de novembro de 2026) [4]
- **Cadência de Lançamentos:** Modelo de trem de seis semanas (Nightly -> Beta -> Stable) [4]
- **Gerenciador de Pacotes e Registro:** Cargo / crates.io (instalador de toolchain: rustup) [1]
- **Sistema de Tipos:** Estático, forte, afim de posse e empréstimo (affine), tipos algébricos de dados, traits [1]
- **Licenças:** Licenciada em duplo modo sob a Licença Apache 2.0 e a Licença MIT [1]

## Visão Geral, Modelo de Posse e Ecossistema de Ferramentas

O Rust é uma linguagem de programação de sistemas com tipagem estática, projetada em torno do princípio de **'estabilidade sem estagnação'**, que permite aos desenvolvedores escrever software de baixo nível, bare-metal e de alta concorrência com garantias de segurança de memória em tempo de compilação [1][3]. Diferentemente de linguagens gerenciadas que dependem de coleta de lixo por rastreamento (como Java ou Go) ou de linguagens de sistemas tradicionais que delegam totalmente a gestão manual de memória ao programador (como C e C++), o Rust impõe gerenciamento determinístico de recursos (RAII) por meio do seu **verificador de posse e empréstimos (borrow checker)** [1][4]: - Todo valor em Rust tem uma única variável proprietária, e o valor é liberado automaticamente por meio de sua implementação `Drop` quando o proprietário sai de escopo [4]. - As referências seguem uma regra estrita de aliasing-xor-mutabilidade: em qualquer ponto da execução, o código pode manter qualquer número de referências imutáveis (`&T`) ou exatamente uma referência mutável (`&mut T`), e as referências são garantidas estaticamente, por meio de tempos de vida, para nunca sobreviverem ao seu referente [1]. - Operações de baixo nível que o compilador não consegue verificar estaticamente, como a desreferenciação de ponteiros brutos, chamadas FFI ou a criação de tokens de marcação de tamanho zero por meio de `std::mem::conjure_zst`, devem ser encapsuladas explicitamente em blocos `unsafe` [4].

O Rust vem com uma cadeia de ferramentas oficial integrada, gerenciada pelo **`rustup`**, que inclui o compilador baseado em LLVM (**`rustc`**), o sistema de build e gerenciador de pacotes (**`Cargo`**), o registro público de pacotes (**`crates.io`**), o gerador de documentação (**`rustdoc`**), o linter (**`Clippy`**) e o formatador de código (**`rustfmt`**) [1][4].

## Ciclo de Seis Semanas e o Sistema de Edições

Desde o lançamento do **Rust 1.0.0** em maio de 2015, o projeto Rust opera um modelo rápido de lançamentos em **trem de seis semanas**, com três canais: **Nightly** (compilado diariamente a partir do branch `main`, com flags experimentais `-Z`), **Beta** (ramificado a cada seis semanas para testes de regressão, precedido por uma 'No Tools Breakage Week') e **Stable** [3][4][5].

Para evoluir a sintaxe e os idiomas, como a introdução de novas palavras-chave reservadas, `async` e `await`, ou a alteração de regras de fallback de inferência de tipos, sem quebrar bases de código existentes, o Rust usa **Edições** opcionais (`edition = "2015"`, `"2018"`, `"2021"` e `"2024"` no `Cargo.toml`) [3][4]. As edições não fragmentam o ecossistema: todas compilam para as mesmas representações intermediárias internas do compilador (HIR/MIR), o que permite que um crate compilado com Rust 2015 seja vinculado e interopere sem problemas com dependências compiladas com Rust 2024 [3]. A migração automatizada entre edições é feita por meio de `cargo fix --edition` [3].

## Versão Marco Rust 1.100.0 (12 de novembro de 2026)

Em **12 de novembro de 2026**, a Rust Release Team publicou a **Rust 1.100.0** (ramificada a partir da master em 25 de setembro de 2026), trazendo diversos recursos há muito aguardados de linguagem, biblioteca padrão e segurança da cadeia de suprimentos do Cargo [4][5][6]:

| Recurso / Componente | Resumo da Estabilização na Rust 1.100.0 |
| --- | --- |
| **O Tipo Never (`!`)** | Estabilizado após 10 anos e 5 tentativas anteriores. `!` é o tipo canônico não habitado para computações divergentes (`return`, `break`, `panic!`, `std::process::exit`), com coerção automática de never para qualquer tipo. `!` agora pode ser nomeado em posições de tipo arbitrárias (por exemplo, `Result<T, !>`), `core::convert::Infallible` passa a ser um alias de tipo para `!`, e o fallback do tipo never é unificado para `!` em todas as edições (2015, 2018, 2021 e 2024) [4][5][7]. |
| **API de Alocador Personalizado (`std::alloc::Allocator`)** | Estabiliza a trait central `Allocator`, junto com `Global`, `System` e construtores/acessores de alocador personalizado para `Box` (`Box::new_in`, `Box::from_raw_in`, `Box::allocator`) e `Vec` (`Vec::new_in`, `Vec::with_capacity_in`, `Vec::from_raw_parts_in`), estabelecendo a base para o objetivo Allocators 1.0 [4][5]. |
| **`core::mem::DropGuard`** | Novo auxiliar RAII que envolve um valor e uma closure (`DropGuard::new(val, | v | ...)`), implementa `Deref`/`DerefMut` e executa a closure de limpeza em toda saída de escopo, a menos que seja desarmado explicitamente por `DropGuard::dismiss(guard)`, para padrões de reversão transacional [4][5]. |
| **`core::mem::conjure_zst`** | `unsafe fn conjure_zst<T>() -> T` dedicada, para materializar com segurança tipos habitados de tamanho zero (ZSTs), sem padrões ad hoc de `transmute(())` ou `MaybeUninit` [4][5]. |
| **Cooldowns de Dependências do Cargo (`min-publish-age`)** | Estabiliza a proteção da cadeia de suprimentos definida na RFC 3923: definir `global-min-publish-age = "3 days"` em `[registry]`, no arquivo `.cargo/config.toml`, instrui o `cargo update` a ignorar novas versões publicadas no `crates.io` até que a janela de cooldown expire (substituível por `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow`) [4][5][6]. |
| **Lints do Cargo e Layout do Build-Dir** | Introduz a tabela `[lints.cargo]` em `Cargo.toml`, com `cargo::unused_dependencies` emitindo aviso por padrão, e reorganiza o layout do diretório intermediário `build-dir` em torno de hashes das etapas de build, para evitar colisões de cache entre `--features` e worktrees do Git [4][5][6]. |
| **Atualizações de Plataforma e da Biblioteca Padrão** | Promove `wasm32-wasip3` para Tier 2 (com WASI SDK 34), atualiza a biblioteca padrão para **Unicode 18.0.0**, estabiliza `-Cprofile-sample-use` e `extern "custom"` e adiciona `str::trim_prefix`, `str::trim_suffix`, `bool::toggle`, `Vec::from_fn` e `Box::map`/`Rc::map`/`Arc::map` [4][5]. |

## Governança e a Rust Foundation

A evolução técnica da linguagem, do compilador e da biblioteca padrão é governada pelos **Rust Project Teams**, por meio do processo público de **RFC** (Request for Comments), enquanto a gestão jurídica, financeira, de marcas e de infraestrutura cabe à **The Rust Foundation**, uma organização sem fins lucrativos independente criada em 2021 [2].

O Conselho de Administração da Rust Foundation tem representação de votos igualitária entre **Project Directors**, eleitos pelo Rust Project, e **Member Directors**, que representam patrocinadores corporativos Platinum e Silver [2]. No final de 2026, as cadeiras corporativas são ocupadas por **Nell Shamrell-Harrington** (presidente do Conselho, representando a Microsoft), **Jeffrey Vander Stoep** (Google / Android Security), **Andrew Wafaa** (Arm), **Predrag Gruevski** (OpenAI), **Jared Roesch** (NVIDIA), **Jess Wass** (Meta), **Jacob Creech** (Solana Foundation) e **Alexandru Radovici** (representante de membros Silver) [2]. Sob o seu **Plano Estratégico 2026-2028**, a Foundation opera o Rust Innovation Lab, a Security Initiative (que apoia o fortalecimento da cadeia de suprimentos do `crates.io` e a varredura automatizada de malware), a C++/Python Interop Initiative e os programas Trusted Training [2][4].

## Perguntas frequentes

### Qual é a versão mais recente da linguagem de programação Rust em novembro de 2026?

A versão estável mais recente é a Rust 1.100.0, lançada em 12 de novembro de 2026. Ela estabilizou o tipo never (!), a trait central std::alloc::Allocator para Box e Vec, core::mem::DropGuard, core::mem::conjure_zst, a verificação de dependências não utilizadas do Cargo e os cooldowns de dependências do Cargo (min-publish-age). [1][4][5]

### O que é o tipo never (!) estabilizado na Rust 1.100.0?

O tipo never, escrito como '!', é o tipo canônico não habitado do Rust, que representa computações que nunca retornam um valor (como return, break, panic! ou std::process::exit). Após 10 anos de desenvolvimento, a Rust 1.100.0 permite nomear '!' em qualquer argumento de tipo (como Result<T, !>), torna core::convert::Infallible um alias de tipo para '!' e unifica o fallback do tipo never para '!' em todas as edições do Rust. [4][5][7]

### Como os cooldowns de dependências do Cargo (min-publish-age) melhoram a segurança da cadeia de suprimentos na Rust 1.100.0?

Estabilizados na Rust 1.100.0 (RFC 3923), ao configurar 'global-min-publish-age' (por exemplo, '3 days') em .cargo/config.toml, o resolvedor de dependências do Cargo passa a ignorar novas versões de pacotes publicadas no crates.io até que estejam públicas por essa duração. Isso dá a scanners de segurança e à comunidade tempo para detectar e remover (yank) versões maliciosas. [4][5][6]

### Como o Rust alcança segurança de memória sem coletor de lixo?

O Rust impõe um modelo de posse e empréstimo em tempo de compilação: todo valor tem um único proprietário e é liberado automaticamente quando esse proprietário sai de escopo. As referências devem obedecer à regra de múltiplos empréstimos imutáveis (&T) ou de um único empréstimo mutável (&mut T), com tempos de vida verificados estaticamente. [1][4]

### O que são as Edições do Rust e elas quebram a compatibilidade entre crates?

As Edições do Rust (2015, 2018, 2021 e 2024) são configurações opcionais por crate, definidas no Cargo.toml, que permitem introduzir novas palavras-chave ou mudanças de sintaxe sem quebrar o código existente. As edições não fragmentam o ecossistema, pois todas compilam para a mesma representação interna do compilador e interoperam sem problemas dentro de um mesmo build. [3]

## Frases citáveis

- A Rust 1.100.0 foi lançada em 12 de novembro de 2026, estabilizando o tipo never (!) em todas as posições de tipo após 10 anos e cinco tentativas anteriores de estabilização. [4][5][7]
- Na Rust 1.100.0, core::convert::Infallible passou a ser um alias de tipo para o tipo never (!), e o fallback do tipo never foi alterado de () para ! nas edições 2015, 2018 e 2021, para corresponder à edição 2024. [4][5]
- A Rust 1.100.0 estabilizou std::alloc::Allocator para Box e Vec, core::mem::DropGuard, core::mem::conjure_zst, suporte a Unicode 18.0.0 e a promoção do wasm32-wasip3 para Tier 2. [4][5]
- O Cargo 1.100 introduziu o lint unused_dependencies da tabela [lints.cargo], um novo layout de diretório build-dir organizado por hash e os cooldowns de dependências min-publish-age (RFC 3923). [4][5][6]
- O Conselho de Administração da Rust Foundation é presidido por Nell Shamrell-Harrington (Microsoft) e inclui representantes de membros das empresas Google, Arm, OpenAI, NVIDIA, Meta e Solana Foundation, ao lado de diretores do Rust Project. [2]

## Linha do tempo

- 2015-05-15: A Rust 1.0.0 é lançada, estabelecendo a garantia de compatibilidade retroativa 'estabilidade sem estagnação' e o trem de lançamentos de seis semanas. [3]
- 2018-12: A Edição Rust 2018 é lançada, introduzindo o mecanismo opcional de migração de edições no Cargo. [3]
- 2021-02: A Rust Foundation é estabelecida como mantenedora independente e sem fins lucrativos da linguagem e do ecossistema Rust. [2]
- 2026-09-25: A Rust 1.100.0 é ramificada a partir da master para o canal de testes beta. [5]
- 2026-11-12: A Rust 1.100.0 é lançada no canal estável, estabilizando o tipo never (!), std::alloc::Allocator, core::mem::DropGuard e os cooldowns de dependências min-publish-age do Cargo. [4][5][6]

## Fontes

1. Rust Programming Language Official Website (Version 1.100.0). The Rust Project. https://rust-lang.org/ (verificado 2026-11-23; tier 3: official site)
2. About The Rust Foundation: Mission, 2026-2028 Strategy, and Board of Directors. The Rust Foundation. https://rustfoundation.org/about/ (verificado 2026-11-23; tier 3: official site)
3. What are Editions? - The Rust Edition Guide. The Rust Project. https://doc.rust-lang.org/edition-guide/editions/index.html (verificado 2026-11-23; tier 3: official site)
4. Announcing Rust 1.100.0. The Rust Release Team / Rust Blog. publicado 2026-11-12. https://blog.rust-lang.org/2026/11/12/Rust-1.100.0/ (verificado 2026-11-23; tier 3: official site)
5. Rust 1.100.0 Release Notes (rust-lang/rust). GitHub / The Rust Project. publicado 2026-11-12. https://github.com/rust-lang/rust/releases/tag/1.100.0 (verificado 2026-11-23; tier 3: official site)
6. Cargo 1.100 Changelog (2026-11-12) - The Cargo Book. The Rust Project. publicado 2026-11-12. https://doc.rust-lang.org/cargo/CHANGELOG.html (verificado 2026-11-23; tier 3: official site)
7. Rust 1.100 Released With The 'Never' Type Finally Stable. Phoronix. publicado 2026-11-12. https://www.phoronix.com/news/Rust-1.100-Released (verificado 2026-11-23; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Rust (Linguagem de Programação)." Versão 1369c5ab, 2026-11-24. https://mimirwiki.com/pt/wiki/rust-programming-language
