---
title: "Lean (Provador de Teoremas)"
subtitle: "Linguagem de programação funcional de código aberto e assistente de provas interativo (Lean 4)"
canonical_url: https://mimirwiki.com/pt/wiki/lean-theorem-prover
language: pt
page_class: entity
revision_sha256: 6dba8ecb348ba0e002043ab728c37f8dfbd6dc81bf9b802fa99736f69361730a
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 12
alternates:
  md: https://mimirwiki.com/pt/wiki/lean-theorem-prover.md
  txt: https://mimirwiki.com/pt/wiki/lean-theorem-prover.txt
  json: https://mimirwiki.com/pt/wiki/lean-theorem-prover.json
  jsonld: https://mimirwiki.com/pt/wiki/lean-theorem-prover.jsonld
translations:
  en: https://mimirwiki.com/wiki/lean-theorem-prover
  ko: https://mimirwiki.com/ko/wiki/lean-theorem-prover
  ja: https://mimirwiki.com/ja/wiki/lean-theorem-prover
  zh: https://mimirwiki.com/zh/wiki/lean-theorem-prover
  es: https://mimirwiki.com/es/wiki/lean-theorem-prover
  de: https://mimirwiki.com/de/wiki/lean-theorem-prover
  fr: https://mimirwiki.com/fr/wiki/lean-theorem-prover
  ru: https://mimirwiki.com/ru/wiki/lean-theorem-prover
  it: https://mimirwiki.com/it/wiki/lean-theorem-prover
  hi: https://mimirwiki.com/hi/wiki/lean-theorem-prover
  ar: https://mimirwiki.com/ar/wiki/lean-theorem-prover
---

# Lean (Provador de Teoremas)

> Lean (Lean 4) é uma linguagem de programação e um assistente de provas de código aberto, publicado sob a licença Apache-2.0 e apoiado pela Lean Focused Research Organization. Em 2026-11-24, sua versão estável mais recente é a v4.36.0 (2026-11-16), e a v4.37.0-rc1 (2026-11-18) é uma versão candidata a lançamento. Em 2026-11-23, a Google DeepMind disponibilizou como código aberto uma biblioteca, especificações e provas em Lean 4 para verificação de programas quânticos.

Lean é uma linguagem de programação de código aberto e um assistente de provas interativo, projetado para escrever provas matemáticas e software formalmente verificados. Seu repositório é publicado sob a licença Apache-2.0, e o desenvolvimento é apoiado pela Lean Focused Research Organization. O Lean 4 teve sua primeira versão oficial (v4.0.0) em 2023-09-08. Em 2026-11-24, a versão estável mais recente é a v4.36.0 (lançada em 2026-11-16), enquanto a v4.37.0-rc1 foi publicada em 2026-11-18 como versão candidata a lançamento (pré-lançamento), seguida de um pré-lançamento correspondente do Mathlib em 2026-11-19 e da divulgação pública, em 2026-11-23, de materiais da Google DeepMind para verificação de programas quânticos em Lean 4.

**Também conhecido como:** Lean 4, Provador de teoremas Lean, Linguagem de programação Lean

## Fatos principais

- **Versão estável mais recente:** v4.36.0 (2026-11-16) (em 2026-11-24) [5]
- **Versão candidata atual:** v4.37.0-rc1 (2026-11-18, pré-lançamento) (em 2026-11-24) [6]
- **Primeira versão oficial do Lean 4:** v4.0.0 (2023-09-08) [4]
- **Licença:** Apache-2.0 [3]

## Dados básicos

- **Tipo:** Linguagem de programação e assistente de provas interativo [1]
- **Organização de apoio:** Lean Focused Research Organization (Lean FRO) [2]
- **Licença:** Apache-2.0 [3]
- **Primeira versão oficial do Lean 4:** v4.0.0 (2023-09-08) [4]
- **Versão estável mais recente:** v4.36.0 (2026-11-16) (em 2026-11-24) [5]
- **Pré-lançamento mais recente:** v4.37.0-rc1 (2026-11-18) (em 2026-11-24) [6]
- **Principal biblioteca matemática:** Mathlib (mathlib4) [4]
- **Repositório de código-fonte:** github.com/leanprover/lean4 [3]
- **Site oficial:** lean-lang.org [1]

## Visão geral e organização do Lean

O Lean é uma linguagem de programação e um assistente de provas de código aberto que permite escrever provas matemáticas formais e software verificado.[1][3] O repositório do Lean 4 é publicado sob a licença Apache-2.0, e a Lean Focused Research Organization (Lean FRO) afirma que apoia o crescimento do Lean.[2][3]

A Lean FRO afirma que sua missão é avançar nos sistemas e capacidades críticos do Lean, e lista como áreas de foco a escalabilidade, a usabilidade, a automação de provas, a documentação, uma comunidade diversificada e o apoio à pesquisa em IA e à síntese de código verificado.[2] Exemplos de automação integrada destacados no site oficial do Lean incluem a tática `grind`, para indução, raciocínio algébrico e raciocínio em estilo SMT, e `bv_decide`, para decidir equações de vetores de bits.[1] As notas de lançamento do Lean 4.0.0 descrevem o Mathlib como a principal biblioteca matemática do Lean (`mathlib4`), e os projetos são gerenciados com a ferramenta de build `lake` e o gerenciador de toolchains `elan`.[4][9]

## Histórico de lançamentos do Lean 4 e versões de novembro de 2026

O Lean 4 teve sua primeira versão oficial com a `v4.0.0` em 2023-09-08, quando os desenvolvedores anunciaram planos para lançamentos menores aproximadamente mensais.[4]

| Versão | Tipo | Data de lançamento | Observações |
| --- | --- | --- | --- |
| v4.0.0 | Estável | 2023-09-08 | Primeira versão oficial do Lean 4 |
| v4.36.0 | Estável (mais recente em 2026-11-24) | 2026-11-16 | Tag de versão estável mais recente no GitHub |
| v4.37.0-rc1 | Versão candidata (pré-lançamento) | 2026-11-18 | 370 mudanças incorporadas; sujeita a alterações antes do lançamento final |

Em 2026-11-24, a `v4.36.0` (lançada em 2026-11-16) é a versão estável mais recente do Lean 4.[5] Em 2026-11-18, o projeto publicou a `v4.37.0-rc1`, explicitamente rotulada como versão candidata a lançamento, e não como versão final.[6] As notas de lançamento registram 370 mudanças incorporadas, incluindo 71 novos recursos, 159 correções, 108 melhorias de desempenho, 7 alterações de refatoração, 4 melhorias na suíte de testes, 1 melhoria na documentação e 20 outras alterações, uma das quais adiciona a opção `shiftLeft.threshold` (padrão 65536).[6] Em 2026-11-19, o `leanprover-community/mathlib4` marcou o pré-lançamento `v4.37.0-rc1` para atualizar sua toolchain para a versão candidata.[7]

## O Lean na verificação formal e a divulgação da DeepMind de novembro de 2026

A Lean FRO cita a matemática formal e a verificação de software e hardware entre os campos em que o Lean é aplicado.[1][2] Em 2026-11-23, a Google DeepMind anunciou a divulgação pública, no GitHub, de materiais de verificação para programas quânticos sintetizados por equipes de agentes do [Google Gemini](https://mimirwiki.com/pt/wiki/google-gemini) (Gemini 4) e verificados em Lean 4.[8][9]

O repositório de código aberto (`google-deepmind/formal-quantum-computation`, licença Apache-2.0) é baseado na lógica de Hoare quântica com variáveis clássicas e depende do `Mathlib4` e do `QuantumInfo` (parte do `Physlib`).[9] Ele separa três partes: a biblioteca central `QuantumComputation` (circuitos, portas, registradores, lógica de Hoare quântica e contagem de recursos), `QuantumComputationSpecs` (especificações formais de problemas e desafios de benchmark) e um ramo `discoveries`, que contém os programas relatados e as provas em Lean.[9][12]

O preprint de pesquisa subjacente (`arXiv:2611.09822v3`) foi enviado pela primeira vez em 2026-11-06 e revisado em 2026-11-16. O evento noticioso de 2026-11-23 foi a divulgação pública da biblioteca, das especificações e das provas em Lean, coberta naquele dia pelo The Next Web e pelo QubitWire.[8][10][11][12] Tanto a DeepMind quanto o QubitWire observam que as reduções de recursos relatadas (como uma redução de 11,8x em uma métrica combinada de custo de qubits e operações, e 4.338 contra 5.650 qubits com correção de erros para um cálculo de fusão por confinamento inercial) são verificadas matematicamente em relação a especificações formais e modelos de custo, e não medidas em hardware quântico físico. O repositório também lista, como trabalho futuro planejado, a contabilização explícita do processamento clássico e do controle de fluxo.[8][9][12]

## Escopo e limites da verificação em Lean

Como observado em cobertura independente da divulgação do repositório da DeepMind, uma prova em Lean verificada por máquina confirma que um programa satisfaz sua especificação formal sob as premissas de custo modeladas. No entanto, ela não estabelece, por si só, que essas especificações ou modelos de custo correspondam a todos os gargalos de hardware físico, nem que terceiros tenham reproduzido de forma independente os resultados.[12]

## Perguntas frequentes

### Qual é a versão estável mais recente do Lean 4 em 2026-11-24?

Em 2026-11-24, a versão estável mais recente do Lean 4 é a v4.36.0, lançada em 2026-11-16. A Lean 4.37.0-rc1, publicada em 2026-11-18, é uma versão candidata (pré-lançamento), e não uma versão final. [5][6]

### O que é o Mathlib no ecossistema Lean?

O Mathlib (mathlib4) é a principal biblioteca matemática do Lean. Em 2026-11-19, o repositório do Mathlib publicou o pré-lançamento v4.37.0-rc1, atualizando sua toolchain para corresponder à Lean 4.37.0-rc1. [4][7]

### O que a Google DeepMind divulgou para o Lean em 2026-11-23?

Em 2026-11-23, a Google DeepMind anunciou a divulgação pública de seu repositório no GitHub formal-quantum-computation, sob licença Apache-2.0, contendo uma biblioteca de programas quânticos em Lean 4, especificações formais de problemas e provas em Lean do seu preprint de novembro de 2026. [8][9][10]

### O lançamento da DeepMind para o Lean demonstrou execução em um computador quântico físico?

Não. O anúncio de 2026-11-23 foi a divulgação pública de materiais de verificação em Lean, e as melhorias de recursos relatadas vêm de especificações formais e modelos matemáticos de custo, e não de medições em hardware quântico físico. [8][12]

## Frases citáveis

- O Lean é uma linguagem de programação e um assistente de provas de código aberto, licenciado sob Apache-2.0 e apoiado pela Lean Focused Research Organization. [1][2][3]
- O Lean 4.0.0, a primeira versão oficial do Lean 4, foi publicado em 2023-09-08. [4]
- Em 2026-11-24, a v4.36.0 do Lean (lançada em 2026-11-16) é a versão estável mais recente no GitHub. [5]
- A Lean 4.37.0-rc1 foi publicada em 2026-11-18 como versão candidata, com 370 mudanças incorporadas, e o Mathlib publicou um pré-lançamento v4.37.0-rc1 correspondente em 2026-11-19. [6][7]
- Em 2026-11-23, a Google DeepMind disponibilizou como código aberto sua biblioteca de verificação de programas quânticos em Lean 4, as especificações de problemas e as soluções verificadas em google-deepmind/formal-quantum-computation. [8][9]
- O preprint associado, arXiv:2611.09822v3, foi enviado em 2026-11-06 e revisado em 2026-11-16, e suas cifras de custo de circuitos relatadas são derivadas de modelos formais, e não de execuções em hardware quântico físico. [10][12]

## Linha do tempo

- 2023-09-08: O Lean 4.0.0 é lançado como a primeira versão oficial do Lean 4. [4]
- 2026-11-06: Os autores enviam o preprint arXiv:2611.09822 sobre a descoberta de programas quânticos formalmente verificados em Lean com agentes Gemini 4 (revisado para a v3 em 2026-11-16). [10]
- 2026-11-16: A Lean v4.36.0 é publicada como versão estável no GitHub. [5]
- 2026-11-18: A Lean 4.37.0-rc1 é publicada como versão candidata, com 370 mudanças incorporadas. [6]
- 2026-11-19: O Mathlib (mathlib4) publica o pré-lançamento v4.37.0-rc1, atualizando sua toolchain para a Lean 4.37.0-rc1. [7]
- 2026-11-23: A Google DeepMind anuncia a divulgação pública de sua biblioteca de verificação de programas quânticos em Lean 4, das especificações de problemas e das soluções verificadas no GitHub. [8][9]

## Fontes

1. Lean Programming Language. Lean Focused Research Organization. https://lean-lang.org/ (verificado 2026-11-24; tier 3: official site)
2. Lean Focused Research Organization. Lean Focused Research Organization. https://lean-fro.org/ (verificado 2026-11-24; tier 3: official site)
3. leanprover/lean4: Lean 4 programming language and theorem prover. Lean Focused Research Organization. https://github.com/leanprover/lean4 (verificado 2026-11-24; tier 3: official site)
4. Release v4.0.0 - leanprover/lean4. Lean Focused Research Organization. publicado 2023-09-08. https://github.com/leanprover/lean4/releases/tag/v4.0.0 (verificado 2026-11-24; tier 3: official site)
5. Release v4.36.0 - leanprover/lean4. Lean Focused Research Organization. publicado 2026-11-16. https://github.com/leanprover/lean4/releases/tag/v4.36.0 (verificado 2026-11-24; tier 3: official site)
6. Lean 4.37.0-rc1 (2026-11-18). Lean Focused Research Organization. publicado 2026-11-18. https://lean-lang.org/doc/reference/latest/releases/v4.37.0/ (verificado 2026-11-24; tier 3: official site)
7. Release v4.37.0-rc1 - leanprover-community/mathlib4. Lean Community. publicado 2026-11-19. https://github.com/leanprover-community/mathlib4/releases/tag/v4.37.0-rc1 (verificado 2026-11-24; tier 3: official site)
8. Finding faster quantum algorithms with agents and formal verification. Google DeepMind. publicado 2026-11-23. https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/ (verificado 2026-11-24; tier 3: official site)
9. google-deepmind/formal-quantum-computation. Google DeepMind. https://github.com/google-deepmind/formal-quantum-computation (verificado 2026-11-24; tier 3: official site)
10. Discovering formally verified quantum programs with AI. arXiv. publicado 2026-11-16. https://arxiv.org/abs/2611.09822v3 (verificado 2026-11-24; tier 2: academic or news)
11. DeepMind's AI agents found cheaper quantum algorithms, and proved them. The Next Web. publicado 2026-11-23. https://thenextweb.com/news/google-deepmind-gemini-agents-quantum-algorithms-lean (verificado 2026-11-24; tier 2: academic or news)
12. Google opens the proofs behind its AI-designed quantum programs. QubitWire. publicado 2026-11-23. https://qubitwire.com/articles/google-deepmind-quantum-program-proofs-public-release (verificado 2026-11-24; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Lean (Provador de Teoremas)." Versão 6dba8ecb, 2026-11-24. https://mimirwiki.com/pt/wiki/lean-theorem-prover
