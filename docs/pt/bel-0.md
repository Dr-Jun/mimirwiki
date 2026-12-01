---
title: "Bel-0"
subtitle: "Prévia de pesquisa da Belfort Labs que executa o Llama 3.1 8B Instruct da Meta sobre entradas criptografadas por meio de criptografia totalmente homomórfica"
canonical_url: https://mimirwiki.com/pt/wiki/bel-0
language: pt
page_class: entity
revision_sha256: 29feed62c4c8552ec36210efe8086e0b30469f5fbeca48cfcda76e177379a2a9
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/bel-0.md
  txt: https://mimirwiki.com/pt/wiki/bel-0.txt
  json: https://mimirwiki.com/pt/wiki/bel-0.json
  jsonld: https://mimirwiki.com/pt/wiki/bel-0.jsonld
translations:
  en: https://mimirwiki.com/wiki/bel-0
  ko: https://mimirwiki.com/ko/wiki/bel-0
  ja: https://mimirwiki.com/ja/wiki/bel-0
  zh: https://mimirwiki.com/zh/wiki/bel-0
  es: https://mimirwiki.com/es/wiki/bel-0
  de: https://mimirwiki.com/de/wiki/bel-0
  fr: https://mimirwiki.com/fr/wiki/bel-0
  ru: https://mimirwiki.com/ru/wiki/bel-0
  it: https://mimirwiki.com/it/wiki/bel-0
  hi: https://mimirwiki.com/hi/wiki/bel-0
  ar: https://mimirwiki.com/ar/wiki/bel-0
---

# Bel-0

> Bel-0 é uma prévia de pesquisa da Belfort Labs, lançada em 30 de novembro de 2026, que executa o Llama 3.1 8B Instruct da Meta sobre entradas criptografadas por meio de criptografia totalmente homomórfica (FHE) com segurança de 128 bits. Em oito GPUs NVIDIA B200, a Belfort registrou 4,8 segundos até o primeiro token e 1,7 token por segundo na decodificação. A prévia aceita até 128 tokens no prompt e 513 no total, usa uma chave secreta compartilhada, destina-se apenas a dados de teste e não fornece prova de execução correta.

Bel-0 é uma prévia pública de pesquisa apresentada pela Belfort Labs em 30 de novembro de 2026 que executa o modelo de linguagem de grande porte Llama 3.1 8B Instruct, da Meta, diretamente sobre prompts criptografados por meio de criptografia totalmente homomórfica (FHE). O cliente criptografa o prompt antes de enviá-lo, o servidor executa a inferência do transformador sobre o texto cifrado sem acessar o prompt, as ativações intermediárias ou a resposta em claro, e o cliente descriptografa os tokens recebidos. Como a prévia pública usa uma única chave secreta compartilhada entre todos os usuários e aceita apenas uma solicitação por vez, com até 128 tokens no prompt e 513 no total, a Belfort afirma que ela se destina exclusivamente a dados de teste.

**Também conhecido como:** Belfort Bel-0, Bel-Zero

## Fatos principais

- **Desenvolvedora e lançamento:** Belfort Labs (prévia pública de pesquisa lançada em 30 de novembro de 2026) [1]
- **Modelo de linguagem base:** Llama 3.1 8B Instruct da Meta (lançado em 23 de julho de 2024) [2]
- **Esquema criptográfico:** Criptografia totalmente homomórfica (FHE) com segurança de 128 bits [4]
- **Velocidade relatada (oito GPUs B200):** 4,8 s até o primeiro token e 1,7 token por segundo na decodificação, segundo medições da Belfort (em 2026-11-30) [4]
- **Limites de tokens da prévia:** Uma solicitação por vez, com até 128 tokens no prompt e 513 no total, e uso de uma chave compartilhada (em 2026-11-30) [5]

## Dados básicos

- **Desenvolvedora:** Belfort Labs [1]
- **Data de lançamento:** 30 de novembro de 2026 (prévia de pesquisa) [1]
- **Modelo base:** Llama 3.1 8B Instruct da Meta [7]
- **Criptografia:** Criptografia totalmente homomórfica (FHE, com segurança de 128 bits) [4]
- **Hardware de teste:** Oito GPUs NVIDIA B200 [4]
- **Modelo de chaves da prévia:** Uma única chave secreta compartilhada, apenas para dados de teste, com cerca de 45 GB de chaves de avaliação por chave secreta [5]

## Arquitetura de inferência criptografada do Bel-0 com FHE

Bel-0 aplica ao modelo Llama 3.1 8B Instruct da Meta a criptografia totalmente homomórfica (FHE), uma família de técnicas criptográficas estudada pelo projeto Privacy-Enhancing Cryptography do NIST que permite realizar cálculos diretamente sobre texto cifrado sem descriptografá-lo.[2][6][7] Na arquitetura cliente-servidor do Bel-0, descrita na Figura 6 do relatório técnico da Belfort, o cliente criptografa o prompt localmente, o servidor executa o processamento inicial do prompt (prefill) pelo transformador e gera os tokens sobre dados cifrados, sem acessar o prompt, as ativações intermediárias ou a saída em claro, e o cliente descriptografa a resposta final.[2][3]

A Belfort observa que a FHE protege a confidencialidade dos dados perante o servidor em nuvem, mas que metadados comuns, como o horário das solicitações, o endereço de rede e o tamanho dos dados transmitidos, continuam visíveis ao servidor. Os usuários ainda precisam confiar no software cliente, que detém a chave e tem acesso ao texto em claro antes da criptografia.[5]

## Desempenho, precisão e condições de custo do Bel-0 segundo a desenvolvedora

Em medições feitas pela Belfort Labs no servidor com **oito GPUs NVIDIA B200** e **nível de segurança de 128 bits**, o Bel-0 produziu o primeiro token cifrado em **4,8 segundos** (prefill) e gerou os tokens seguintes a **1,7 token por segundo** (cerca de 590 ms por token, ou aproximadamente um minuto para uma resposta de 100 tokens).[4] Esses resultados são específicos da configuração com oito GPUs B200 e têm como unidade o token, que pode corresponder a apenas parte de uma palavra.[4]

A Belfort relatou que a inferência criptografada do Bel-0 produziu resultados muito próximos dos obtidos com o Llama 3.1 8B sobre dados em claro, selecionando um próximo token diferente em 0,028% dos casos testados, nos quais os logits diferiram em até 0,015.[4] Para a comparação de custos (Figura 9), a Belfort estimou até **2.800 tokens por dólar** em uma configuração projetada para atender vários usuários em uma única GPU B200, prevista para um lançamento em produção em 2027. A prévia atende uma solicitação por vez.[4][5]

## Limitações e garantias de segurança da prévia pública do Bel-0

A documentação da Belfort Labs sobre as limitações e a cobertura da WIRED de 30 de novembro de 2026 destacam quatro restrições da prévia pública do Bel-0:[5][8] - **Uma solicitação por vez e limites de tokens**: A prévia processa uma solicitação por vez, limita os prompts a **128 tokens** e o contexto total, somadas a entrada e a saída, a **513 tokens**, devido ao aumento do consumo de memória da GPU pelo cache KV criptografado. Ela também não mantém o histórico da conversa.[5] - **Chave secreta compartilhada**: Todos os usuários da prévia pública compartilham uma única chave secreta, cuja semente de geração foi publicada no apêndice, para evitar o armazenamento de cerca de 45 GB de chaves de avaliação por usuário. Qualquer pessoa que obtenha texto cifrado da prévia pode descriptografá-lo, de modo que ela é adequada apenas para dados de teste não sensíveis.[5] - **Confidencialidade sem prova de execução**: Bel-0 protege a confidencialidade dos dados. O servidor não pode ler o prompt nem a saída, e a prévia não oferece prova criptográfica de que o servidor executou corretamente o cálculo solicitado.[5]

## Escopo e informações ainda não confirmadas sobre o Bel-0

As medições técnicas e as limitações da prévia descritas neste artigo sobre o Bel-0 têm como fontes a publicação no blog e o relatório de pesquisa da Belfort Labs de 30 de novembro de 2026, a página do projeto de FHE do NIST, a ficha do modelo Llama 3.1 8B Instruct da Meta e a cobertura da WIRED, verificada em 1º de dezembro de 2026.[1][2][3][4][5][6][7][8] Ainda não há confirmação independente da operação com vários usuários e chaves individuais, da reprodução dos resultados de desempenho por terceiros, dos preços e das datas de lançamento comercial, do suporte a conversas de vários turnos com contexto longo nem da afirmação da Belfort de que o Bel-0 é o primeiro modelo de linguagem de grande porte (LLM) com criptografia de ponta a ponta.[4][5]

## Perguntas frequentes

### O que é o Bel-0 e qual é seu modelo base?

Bel-0 é uma prévia pública de pesquisa lançada pela Belfort Labs em 30 de novembro de 2026. Ela executa o Llama 3.1 8B Instruct da Meta diretamente sobre prompts criptografados, usando criptografia totalmente homomórfica (FHE) com segurança de 128 bits. [1][2][4]

### É possível inserir dados pessoais ou corporativos sensíveis na prévia pública do Bel-0?

Não. A Belfort afirma expressamente que todos os usuários da prévia pública compartilham uma única chave secreta cuja semente foi publicada. Qualquer pessoa que obtenha um texto cifrado pode descriptografá-lo. A prévia destina-se apenas a dados de teste. [2][5]

### Qual é a velocidade do Bel-0 nos testes publicados pela Belfort?

Em oito GPUs NVIDIA B200, com segurança de 128 bits, a Belfort mediu 4,8 segundos até o primeiro token e 1,7 token por segundo na decodificação, o que corresponde a cerca de um minuto para 100 tokens. Em 0,028% dos casos testados, o próximo token diferiu daquele selecionado pelo Llama 3.1 8B sobre dados em claro. [4]

### O Bel-0 comprova que o servidor executou o modelo conforme solicitado?

Não. A Belfort distingue confidencialidade de verificabilidade. O servidor não pode ler o prompt nem a saída, e a prévia atual não fornece prova criptográfica de que o servidor executou exatamente o cálculo solicitado. [5]

## Frases citáveis

- Em 30 de novembro de 2026, a Belfort Labs lançou o Bel-0, uma prévia de pesquisa que executa o Llama 3.1 8B Instruct da Meta sobre entradas criptografadas por meio de criptografia totalmente homomórfica (FHE) com segurança de 128 bits. [1][2][4]
- Em oito GPUs NVIDIA B200, a Belfort mediu 4,8 segundos até o primeiro token e uma velocidade de decodificação de 1,7 token por segundo no Bel-0. [4]
- A prévia pública do Bel-0 processa uma solicitação por vez, limita os prompts a 128 tokens e o contexto total a 513 tokens e não mantém o histórico das conversas. [5]
- Todos os usuários da prévia pública do Bel-0 compartilham uma única chave secreta, o que economiza cerca de 45 GB de chaves de avaliação por usuário. A prévia destina-se exclusivamente a dados de teste e não comprova a execução correta dos cálculos. [5]

## Linha do tempo

- 2024-07-23: A Meta lança o Llama 3.1 8B Instruct, usado posteriormente como modelo base do Bel-0. [7]
- 2026-11-30: A Belfort Labs lança a prévia pública de pesquisa do Bel-0, que executa um modelo de linguagem de grande porte sobre dados cifrados com FHE, e publica os resultados de desempenho e as limitações. [1][4][5][8]

## Fontes

1. Bel-0 never sees your prompt. It still knows the answer.. Belfort Labs. publicado 2026-11-30. https://belfortlabs.com/blog/bel-0 (verificado 2026-12-01; tier 3: official site)
2. Introduction and key takeaways - Introducing Bel-0. Belfort Labs. publicado 2026-11-30. https://bel.belfortlabs.com/about/introduction (verificado 2026-12-01; tier 3: official site)
3. How Bel-0 works - Introducing Bel-0. Belfort Labs. publicado 2026-11-30. https://bel.belfortlabs.com/about/how-bel-0-works (verificado 2026-12-01; tier 3: official site)
4. Results: what Bel-0 achieves today - Introducing Bel-0. Belfort Labs. publicado 2026-11-30. https://bel.belfortlabs.com/about/results (verificado 2026-12-01; tier 3: official site)
5. Current limitations: where Bel-0 falls short today - Introducing Bel-0. Belfort Labs. publicado 2026-11-30. https://bel.belfortlabs.com/about/limitations (verificado 2026-12-01; tier 3: official site)
6. Privacy-Enhancing Cryptography: Fully Homomorphic Encryption (FHE). National Institute of Standards and Technology (NIST). https://csrc.nist.gov/Projects/pec/fhe (verificado 2026-12-01; tier 1: government or public registry)
7. meta-llama/Llama-3.1-8B-Instruct Model Card. Meta (Hugging Face). publicado 2024-07-23. https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct (verificado 2026-12-01; tier 3: official site)
8. An Actual End-to-End Encrypted AI Chatbot Has Arrived - Sort Of. WIRED. publicado 2026-11-30. https://www.wired.com/story/bel-zero-end-to-end-encrypted-llm-research-preview/ (verificado 2026-12-01; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Bel-0." Versão 29feed62, 2026-12-01. https://mimirwiki.com/pt/wiki/bel-0
