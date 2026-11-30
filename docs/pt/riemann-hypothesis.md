---
title: "Hipótese de Riemann"
subtitle: "Conjectura de 1859 sobre os zeros não triviais da função zeta de Riemann, demonstrada formalmente e verificada em Lean 4 em novembro de 2026"
canonical_url: https://mimirwiki.com/pt/wiki/riemann-hypothesis
language: pt
page_class: concept
revision_sha256: 4ce87058dfe4f8d8ae7c567c75048b29aef53e43fdf8d3bfe5f7bbda112a56bf
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/pt/wiki/riemann-hypothesis.md
  txt: https://mimirwiki.com/pt/wiki/riemann-hypothesis.txt
  json: https://mimirwiki.com/pt/wiki/riemann-hypothesis.json
  jsonld: https://mimirwiki.com/pt/wiki/riemann-hypothesis.jsonld
translations:
  en: https://mimirwiki.com/wiki/riemann-hypothesis
  ko: https://mimirwiki.com/ko/wiki/riemann-hypothesis
  ja: https://mimirwiki.com/ja/wiki/riemann-hypothesis
  zh: https://mimirwiki.com/zh/wiki/riemann-hypothesis
  es: https://mimirwiki.com/es/wiki/riemann-hypothesis
  de: https://mimirwiki.com/de/wiki/riemann-hypothesis
  fr: https://mimirwiki.com/fr/wiki/riemann-hypothesis
  ru: https://mimirwiki.com/ru/wiki/riemann-hypothesis
  it: https://mimirwiki.com/it/wiki/riemann-hypothesis
  hi: https://mimirwiki.com/hi/wiki/riemann-hypothesis
  ar: https://mimirwiki.com/ar/wiki/riemann-hypothesis
---

# Hipótese de Riemann

> Em 20 de novembro de 2026, o matemático Levent Alpoge, da Anthropic, publicou uma prova formal completa da Hipótese de Riemann e da Hipótese Generalizada de Riemann (GRH) para funções L de Dirichlet. A biblioteca reúne 17 milhões de linhas em 175.187 módulos (Lean e Mathlib v4.33.1) e foi desenvolvida em seis semanas com a IA Claude, usando uma cadeia de levantamentos teta entre grupos unitários definidos de comprimento proporcional a √X. Em 21 e 22 de novembro, a Lean FRO, a Mathlib Initiative e Andrew Sutherland, do MIT, certificaram que a biblioteca compila sem erros, usa apenas os três axiomas padrão do Lean, demonstra o enunciado exato de `RiemannHypothesis` na Mathlib e passa pela verificação independente de nanoda, con-leche, con-ron e lean4lean. Em um preprint separado, elaborado por Alessandro Masullo sem IA, foram identificadas lacunas em até oito horas.

A Hipótese de Riemann (RH), formulada pelo matemático alemão Bernhard Riemann em seu artigo de novembro de 1859, «Sobre o número de primos menores que uma grandeza dada», é uma conjectura fundamental da teoria analítica dos números. Ela afirma que todo zero não trivial da função zeta de Riemann ζ(s) está na reta crítica de parte real Re(s) = 1/2. Incluída em 1900 no Oitavo Problema de Hilbert e, em maio de 2000, entre os sete Problemas do Milênio do Instituto Clay de Matemática, com prêmio de US$ 1 milhão, a hipótese determina o termo de erro no teorema dos números primos e está ligada à distribuição dos primos.

**Também conhecido como:** RH, Hipótese Generalizada de Riemann, GRH, Oitavo Problema de Hilbert, Conjectura sobre a função zeta de Riemann

## Fatos principais

- **Autor da conjectura:** Bernhard Riemann (1859) [1]
- **Enunciado matemático:** Todo zero não trivial de ζ(s), e de L(χ, s) de Dirichlet sob a GRH, tem parte real Re(s) = 1/2 [1]
- **Prova formal de 20 de novembro de 2026:** Levent Alpoge (Anthropic), com a IA Claude, produziu 17 milhões de linhas de código Lean 4 em 175.187 módulos (em 2026-11-20) [3]
- **Verificação por núcleos independentes:** Certificada em 21 e 22 de novembro de 2026 pela Lean FRO, pela Mathlib Initiative e por Andrew Sutherland (MIT) (em 2026-11-22) [4]

## Dados básicos

- **Área:** Teoria analítica dos números / formas automórficas [1]
- **Autor da conjectura:** Georg Friedrich Bernhard Riemann (1826-1866), em 1859 [1]
- **Listas de problemas:** Oitavo Problema de Hilbert (1900) e Problema do Milênio do Instituto Clay de Matemática (prêmio de US$ 1.000.000, anunciado em 24 de maio de 2000) [2]
- **Autor da prova formal:** Levent Alpoge, em colaboração com a IA Claude da Anthropic (prova anunciada em 20 de novembro de 2026) [3]
- **Ambiente de verificação formal:** Lean v4.33.1 / Mathlib v4.33.1 (mais de 17.000.000 de linhas, 175.187 módulos e 61,57 GB de dados brutos da prova exportada) [5]
- **Teoremas verificados em Main.lean:** riemannHypothesis, riemannZeta_eq_zero_re e três teoremas da GRH para funções L de Dirichlet, além das desigualdades de Robin e Lagarias [5]
- **Verificadores de prova independentes:** Núcleo do Lean (leanchecker), nanoda (Rust), con-leche, con-ron (Rust) e lean4lean [4]

## Formulação matemática e distribuição dos números primos

A **função zeta de Riemann** $\zeta(s)$ é definida, para números complexos $s = \sigma + it$ com parte real $\text{Re}(s) = \sigma > 1$, pela série convergente de Dirichlet e pelo produto de Euler sobre todos os números primos $p$ [1]: $$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s} = \prod_{p \text{ primo}} \frac{1}{1 - p^{-s}}$$ Em seu artigo de 1859, apresentado à Academia de Ciências de Berlim, **Georg Friedrich Bernhard Riemann** (1826-1866) estendeu $\zeta(s)$ por continuação analítica a uma função meromorfa em todo o plano complexo $\mathbb{C}$, com um único polo simples em $s = 1$. A função satisfaz uma equação funcional simétrica que relaciona $\zeta(s)$ e $\zeta(1-s)$ [1].

Devido aos fatores gama na equação funcional, $\zeta(s)$ se anula nos inteiros pares negativos $s = -2, -4, -6, \dots$, conhecidos como **zeros triviais** [1][5]. Todos os demais zeros, chamados **zeros não triviais**, pertencem à faixa crítica $0 < \text{Re}(s) < 1$ [1][5]. A **Hipótese de Riemann (RH)** afirma que todo zero não trivial de $\zeta(s)$ está na **reta crítica** vertical $\text{Re}(s) = 1/2$ [1]. De forma equivalente, em termos da função de contagem de primos $\pi(x)$ e da integral logarítmica $\text{Li}(x)$, a RH fornece o limite ótimo de erro de ordem raiz quadrada $\pi(x) = \text{Li}(x) + O(\sqrt{x} \log x)$ [1][3].

David Hilbert incluiu a Hipótese de Riemann como o oitavo de seus 23 problemas no Congresso Internacional de Matemáticos, em Paris, em 9 de agosto de 1900. Em **24 de maio de 2000**, o **Instituto Clay de Matemática (CMI)** incluiu a hipótese entre os sete **Problemas do Milênio** e destinou um prêmio de US$ 1 milhão a uma prova verificada [1][2]. Antes de novembro de 2026, cálculos numéricos já haviam verificado que os primeiros $10^{13}$ (10 trilhões) de zeros não triviais estavam na reta crítica, enquanto a **Hipótese Generalizada de Riemann (GRH)** estendia a conjectura a todas as funções $L$ de Dirichlet $L(\chi, s)$ [1][5].

## Prova de Levent Alpoge e Claude em 20 de novembro de 2026

Em **20 de novembro de 2026**, um dia depois de sua empregadora, a Anthropic, concluir sua oferta pública inicial na Nasdaq, o matemático **Levent Alpoge** publicou uma nota explicativa de quatro páginas (`alpo.ge/remark.pdf`) e um arquivo compactado em 14 partes (`lean.tar.gz.part01` até `part14`). O arquivo continha uma formalização completa, sem hipóteses adicionais, no assistente de provas **Lean 4**, tanto da **Hipótese de Riemann** quanto da **Hipótese Generalizada de Riemann (GRH)** para funções $L$ de Dirichlet [3][4][8].

Segundo a cronologia apresentada por Alpoge, a prova foi desenvolvida ao longo de seis semanas, entre **6 de outubro e 16 de novembro de 2026**, em estreita colaboração com a IA **Claude**, da Anthropic [3][8]. Como apresentar o argumento sem simplificações em forma de artigo produziria mais de 250.000 páginas de texto ilegível, Alpoge optou por publicar todo o código Lean verificável por computador, composto de **17 milhões de linhas de código** distribuídas em **175.187 módulos Lean** [3][4][5].

Alpoge e Claude construíram um análogo, próprio dos corpos de números, do **método dos polinômios auxiliares de Stepanov**, que usa multiplicidades elevadas de divisores para demonstrar a Hipótese de Riemann sobre corpos de funções [3]: - Como é difícil obter diretamente sobre os inteiros $\mathbb{Z}$ as multiplicidades associadas a derivadas de ordem superior, a prova combina uma identidade de Parseval para uma forma quadrática de sinal definido ($qN = M_k + R$) e a fórmula explícita de Guinand-Weil com **levantamentos teta iterados** $U(X_0) \to U(X_1) \to \dots \to U(X_m)$ entre grupos unitários totalmente definidos, além de grupos ortogonais $O(2, n)$ [3]. - Cada levantamento teta reproduz uma ordem de multiplicidade de Stepanov. No passo que Alpoge destacou como o avanço decisivo sugerido por Claude, para uma soma de von Mangoldt $\sum_{n \le X} \Lambda(n)$ de comprimento $X$, a prova encadeia levantamentos teta em uma torre de comprimento **$m \approx \sqrt{X}$**. O controle de normas, níveis e divisibilidade recorre à **fórmula de Chowla-Selberg**, à **fórmula da massa de Siegel**, às **identidades de produto interno e de gangorra de Rallis**, à **desigualdade de inclinação de Bost** e a uma construção de **torre de Iwasawa** que usa a fórmula do traço de Behrend e representações de Galois associadas a representações automórficas cuspidais, algébricas regulares e polarizadas de $\text{GL}_n$ sobre corpos CM [3][9].

## Certificação independente pela Lean FRO, pela Mathlib e pelo MIT

Bases de código matemático produzidas com auxílio de IA exigem uma auditoria rigorosa para garantir que o enunciado formalizado não tenha sido alterado ou trivializado e que não tenham sido introduzidos axiomas próprios nem exploradas falhas do compilador. Em 12 de novembro de 2026, o matemático **Kevin Buzzard**, do Imperial College London, descreveu no blog Xena Project um protocolo de quatro etapas para essa auditoria [7]. A comunidade de verificação formal auditou imediatamente o repositório de Alpoge [4][5].

Em **21 de novembro de 2026**, a **Lean Focused Research Organization (Lean FRO)** e a **Mathlib Initiative** emitiram uma declaração conjunta certificando que a prova de Alpoge da Hipótese de Riemann era plenamente válida e atendia aos quatro critérios de verificação [4]. Paralelamente, o matemático **Andrew Sutherland**, do MIT, publicou um painel detalhado de verificação (`math.mit.edu/~drew/grh/`) que documentava os testes reproduzíveis realizados com o **Lean v4.33.1** e a **Mathlib v4.33.1** [5]:

| Critério de verificação | Resultado observado na auditoria até 22 de novembro de 2026 |
| --- | --- |
| **1. Compilação e reprodutibilidade** | Todos os **175.187 módulos** foram compilados sem erros em um ambiente isolado, sem acesso à rede e somente para leitura (`lake build Main`). A compilação reproduziu exatamente os **61.570.595.788 bytes** (61,57 GB) da exportação bruta da prova (`sha256: 5ea74b91...244e`) [4][5]. |
| **2. Auditoria dos axiomas e da integridade do ambiente** | O comando `#print axioms` confirmou que os cinco teoremas principais dependem **apenas** dos três axiomas fundamentais padrão do Lean (`propext`, `Classical.choice` e `Quot.sound`). Não havia axiomas definidos pelo usuário, e os 8.322 arquivos de cache `.olean` da Mathlib estavam intactos, byte por byte [5]. |
| **3. Correspondência exata dos enunciados** | Ferramentas independentes de comparação (`con-leche --compare` e sua versão em Rust, `con-ron --compare`) verificaram 1.468.418 declarações da solução em relação a 51.692 declarações do desafio. Elas confirmaram que `Main.lean` demonstra a definição exata de `RiemannHypothesis` na Mathlib (`∀ (s : ℂ) (_ : riemannZeta s = 0) (_ : ¬∃ n : ℕ, s = -2 * (n + 1)) (_ : s ≠ 1), s.re = 1 / 2`) e a **GRH para todas as funções L de Dirichlet** (`LFunction_ne_zero_of_half_lt_re`, `LFunction_eq_zero_re`, `LFunction_eq_zero_re_of_isPrimitive`) [4][5]. |
| **4. Verificação da prova por múltiplos núcleos** | Todos os módulos passaram pelo `leanchecker` e pelo `lean4lean` (verificado em Lean). A exportação inerte completa de 61,57 GB foi aceita de forma independente pelo núcleo em Rust **`nanoda`** (em 27 min e 42 s com 80 threads) e pelos verificadores baseados em teoria dos conjuntos e verificados formalmente **`con-leche`** (3 min e 15 s com 64 threads) e **`con-ron`** (7 min e 6 s com 64 threads) [4][5]. |

Como verificação adicional, inteiramente independente da definição analítica de $\zeta(s)$ na Mathlib, Sutherland combinou a prova de Alpoge com uma formalização independente da **desigualdade de Robin** ($\sigma(n) < e^{\gamma} n \log \log n$ para todo $n > 5040$) e da **desigualdade de Lagarias** ($\sigma(n) \le H_n + e^{H_n} \log H_n$ para todo $n > 0$), obtendo provas elementares incondicionais das duas desigualdades para a soma dos divisores [5].

## Preprint elaborado sem IA divulgado no mesmo dia e repercussões na matemática

No mesmo dia em que Alpoge divulgou sua prova (**20 de novembro de 2026**), o matemático **Ravi Vakil**, da Universidade Stanford, publicou uma versão preliminar de outro manuscrito, escrito inteiramente sem IA, em que o matemático italiano **Alessandro Maria Masullo** propunha uma prova da Hipótese Generalizada de Riemann. Masullo havia trabalhado no problema durante 12 anos sem usar IA e vinha revisando o manuscrito com Brian Conrad, professor de Stanford [6][8][9]. Como o anúncio de Alpoge tornou impraticável esperar mais um ano pelas revisões, Vakil divulgou o manuscrito de Masullo ainda em revisão. Em até oito horas, porém, atualizou a publicação para informar que vários matemáticos, com auxílio de ferramentas de verificação baseadas em IA, haviam identificado lacunas que o manuscrito não abordava [6].

Com a verificação formal da prova de 17 milhões de linhas de Alpoge por múltiplos núcleos, o foco da discussão matemática passou da validade da Hipótese de Riemann e da GRH para funções $L$ de Dirichlet à busca de simplificações conceituais, compreensíveis por pessoas, para a prova por levantamentos automórficos verificada por computador [3][4][9]. Até 22 de novembro de 2026, o escopo formal verificado abrangia a função zeta de Riemann clássica $\zeta(s)$ e as **funções $L$ de Dirichlet** para todos os módulos e caracteres. As funções zeta de Dedekind, as funções $L$ gerais de Hecke e as funções $L$ automórficas arbitrárias de posto superior não faziam parte dos enunciados formais verificados em `Main.lean` [5].

## Perguntas frequentes

### A Hipótese de Riemann foi demonstrada e verificada?

Sim. Em 20 de novembro de 2026, o matemático Levent Alpoge, em colaboração com a IA Claude da Anthropic, publicou uma prova formal de 17 milhões de linhas da Hipótese de Riemann e da Hipótese Generalizada de Riemann para funções L de Dirichlet no assistente de provas Lean 4. Em 21 e 22 de novembro de 2026, a Lean Focused Research Organization (FRO), a Mathlib Initiative e o matemático Andrew Sutherland, do MIT, certificaram que a prova compila sem erros, usa apenas axiomas padrão, corresponde ao enunciado oficial da Mathlib e passa pela verificação de múltiplos núcleos independentes. [3][4][5]

### O que afirma a Hipótese de Riemann?

Formulada por Bernhard Riemann em 1859, a Hipótese de Riemann afirma que todo zero não trivial da função zeta de Riemann ζ(s) é um número complexo com parte real exatamente igual a 1/2. Os zeros não triviais são as soluções de ζ(s) = 0 distintas dos inteiros pares negativos -2, -4, -6 e assim por diante. [1][5]

### Que método matemático Levent Alpoge e Claude usaram para demonstrar a Hipótese de Riemann?

A prova adapta aos inteiros o argumento de multiplicidade de Stepanov para corpos de funções. Combina uma identidade de Parseval para uma forma quadrática de sinal definido e a fórmula explícita de Guinand-Weil com uma cadeia de levantamentos teta iterados entre grupos unitários totalmente definidos, de comprimento proporcional a √X. O controle da cadeia recorre à fórmula de Chowla-Selberg, à fórmula da massa de Siegel, às identidades de gangorra de Rallis, à desigualdade de inclinação de Bost e à construção de uma torre de Iwasawa. [3][9]

### Como os matemáticos verificaram que uma prova de 17 milhões de linhas produzida com auxílio de IA não continha erros ocultos ou artifícios?

Seguindo o protocolo de verificação do Lean em quatro etapas, os auditores recompilaram todos os 175.187 módulos em um ambiente isolado e sem acesso à rede, gerando uma exportação inerte da prova de 61,57 GB. Confirmaram que a prova usava apenas os três axiomas padrão do Lean (propext, Classical.choice e Quot.sound), compararam os teoremas demonstrados com a definição inalterada de RiemannHypothesis na Mathlib e verificaram a exportação bruta com verificadores independentes escritos em linguagens diferentes, entre eles nanoda, con-leche, con-ron e lean4lean. Também deduziram as desigualdades elementares de Robin e Lagarias para a soma dos divisores. [4][5][7]

### O que aconteceu com a tentativa de prova que Alessandro Masullo elaborou sem IA e que foi divulgada em novembro de 2026?

Em 20 de novembro de 2026, Ravi Vakil, professor de Stanford, publicou uma versão ainda em revisão do manuscrito em que Alessandro Maria Masullo tentava demonstrar a GRH sem IA. Nas oito horas seguintes à publicação, matemáticos usando ferramentas de análise baseadas em IA identificaram lacunas no manuscrito de Masullo que continuam sem solução. A formalização de Alpoge em Lean 4 passou pela certificação completa dos núcleos de verificação. [4][6][9]

## Frases citáveis

- Formulada em 1859 por Bernhard Riemann e escolhida em 2000 como um dos Problemas do Milênio do Instituto Clay de Matemática, com prêmio de US$ 1 milhão, a Hipótese de Riemann afirma que todos os zeros não triviais da função zeta de Riemann têm parte real igual a 1/2. [1][2]
- Em 20 de novembro de 2026, Levent Alpoge publicou uma formalização em Lean 4 de 17 milhões de linhas, distribuídas em 175.187 módulos, que demonstra a Hipótese de Riemann e a Hipótese Generalizada de Riemann para funções L de Dirichlet. A formalização foi desenvolvida com a IA Claude da Anthropic. [3][4][5]
- Em 21 de novembro de 2026, a Lean FRO e a Mathlib Initiative certificaram que a prova de Alpoge da Hipótese de Riemann é válida, compila sem erros com a Mathlib, demonstra o enunciado exato da biblioteca e passa por verificadores de prova independentes, entre eles con-leche e con-ron. [4]
- O matemático Andrew Sutherland, do MIT, verificou que os 175.187 módulos de Alpoge em Lean v4.33.1 reproduzem uma exportação de 61.570.595.788 bytes usando apenas os três axiomas padrão (propext, Classical.choice e Quot.sound). A exportação foi aceita por nanoda, con-leche, con-ron, leanchecker e lean4lean, e os módulos implicam incondicionalmente as desigualdades de Robin e Lagarias para a soma dos divisores. [5]
- Em até oito horas, revisores identificaram problemas matemáticos em um manuscrito separado sobre a GRH, elaborado por Alessandro Maria Masullo sem IA e publicado por Ravi Vakil em 20 de novembro de 2026. [6][9]

## Linha do tempo

- 1859-11: Bernhard Riemann publica «Sobre o número de primos menores que uma grandeza dada», em que formula a Hipótese de Riemann. [1]
- 1900-08-09: David Hilbert inclui a Hipótese de Riemann como o Problema 8 em sua apresentação no Congresso Internacional de Matemáticos, em Paris. [2]
- 2000-05-24: Em Paris, o Instituto Clay de Matemática inclui a Hipótese de Riemann entre os sete Problemas do Milênio, com prêmio de US$ 1 milhão para cada problema. [1][2]
- 2026-10-06: Levent Alpoge inicia seis semanas de trabalho voltado à descoberta e à formalização de uma prova com a IA Claude da Anthropic, partindo dos determinantes de Stepanov e da desigualdade de inclinação de Bost. [3]
- 2026-11-16: Alpoge e Claude concluem a formalização em Lean 4 da Hipótese Generalizada de Riemann para funções L de Dirichlet, usando uma cadeia de levantamentos teta iterados de comprimento √X. [3]
- 2026-11-20: Alpoge torna públicos o arquivo remark.pdf e o arquivo da prova de 17 milhões de linhas em Lean 4. Separadamente, Ravi Vakil publica o manuscrito preliminar que Alessandro Masullo escreveu sem IA, no qual são identificadas lacunas em até oito horas. [3][6][9]
- 2026-11-21: A Lean FRO, a Mathlib Initiative e Andrew Sutherland (MIT) certificam de forma independente a correção da prova de Alpoge em Lean 4, com verificações em múltiplos núcleos independentes. [4][5][8]

## Fontes

1. Riemann Hypothesis - Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium/riemann-hypothesis/ (verificado 2026-11-23; tier 2: academic or news)
2. The Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/ (verificado 2026-11-23; tier 2: academic or news)
3. Remark on a Proof and Lean Formalization of the Riemann Hypothesis and Generalized Riemann Hypothesis. Levent Alpoge (alpo.ge). publicado 2026-11-20. https://alpo.ge/remark.pdf (verificado 2026-11-23; tier 3: official site)
4. Lean Verification of the Riemann Hypothesis: Joint Statement by the Lean FRO and the Mathlib Initiative. Lean Focused Research Organization & Mathlib Initiative. publicado 2026-11-21. https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ (verificado 2026-11-23; tier 3: official site)
5. RH Lean Proof: Verification Files and Independent Kernel Audit. Andrew Sutherland (Massachusetts Institute of Technology). publicado 2026-11-22. https://math.mit.edu/~drew/grh/ (verificado 2026-11-23; tier 2: academic or news)
6. Hurried Announcement: Alessandro Masullo GRH (with Nov 20-22 Updates). Ravi Vakil (Stanford University / Math 216 Blog). publicado 2026-11-20. https://math216.wordpress.com/2026/11/20/hurried-announcement-alessandro-masullo-grh/ (verificado 2026-11-23; tier 2: academic or news)
7. '...and the proof is checked in Lean' (Four Criteria for Verifying AI-Generated Lean Proofs). Kevin Buzzard (Xena Project). publicado 2026-11-12. https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/ (verificado 2026-11-23; tier 2: academic or news)
8. Two groups verify mathematician's claim that Claude helped prove mathematics problem. The Guardian. publicado 2026-11-21. https://www.theguardian.com/technology/2026/nov/21/anthropic-riemann-hypothesis-solved-claude-ai (verificado 2026-11-23; tier 2: academic or news)
9. AI claimed a solution to the 167-year-old Riemann hypothesis - and a human did, too. TechCrunch. publicado 2026-11-20. https://techcrunch.com/2026/11/20/ai-claimed-a-solution-to-the-167-year-old-riemann-hypothesis-and-a-human-did-too/ (verificado 2026-11-23; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Hipótese de Riemann." Versão 4ce87058, 2026-11-24. https://mimirwiki.com/pt/wiki/riemann-hypothesis
