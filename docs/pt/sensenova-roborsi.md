---
title: "SenseNova RoboRSI"
subtitle: "Framework de robótica com IA incorporada e modelo aberto de 27 bilhões de parâmetros da SenseTime que combinam políticas VLA e código como política de controle"
canonical_url: https://mimirwiki.com/pt/wiki/sensenova-roborsi
language: pt
page_class: entity
revision_sha256: d2ea405bfa6b9a64a7b95a2ac2909d61e5748fe342b11a38b3f42b488d4d5372
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/sensenova-roborsi.md
  txt: https://mimirwiki.com/pt/wiki/sensenova-roborsi.txt
  json: https://mimirwiki.com/pt/wiki/sensenova-roborsi.json
  jsonld: https://mimirwiki.com/pt/wiki/sensenova-roborsi.jsonld
translations:
  en: https://mimirwiki.com/wiki/sensenova-roborsi
  ko: https://mimirwiki.com/ko/wiki/sensenova-roborsi
  ja: https://mimirwiki.com/ja/wiki/sensenova-roborsi
  zh: https://mimirwiki.com/zh/wiki/sensenova-roborsi
  es: https://mimirwiki.com/es/wiki/sensenova-roborsi
  de: https://mimirwiki.com/de/wiki/sensenova-roborsi
  fr: https://mimirwiki.com/fr/wiki/sensenova-roborsi
  ru: https://mimirwiki.com/ru/wiki/sensenova-roborsi
  it: https://mimirwiki.com/it/wiki/sensenova-roborsi
  hi: https://mimirwiki.com/hi/wiki/sensenova-roborsi
  ar: https://mimirwiki.com/ar/wiki/sensenova-roborsi
---

# SenseNova RoboRSI

> SenseNova RoboRSI é o framework aberto de IA incorporada da SenseTime e seu modelo de 27 bilhões de parâmetros (SenseNova-RoboRSI-27B), lançados em novembro de 2026. O sistema combina políticas de visão, linguagem e ação (VLA) com controle robótico direto por código. A SenseTime informou 34,7 pontos no RoboDojo, ante 10,0 da versão Preview, e êxito em 9 de 10 testes de empilhamento de blocos no Piper X e em 6 de 10 testes de pegar e posicionar objetos no Piper.

SenseNova RoboRSI é um framework de inteligência artificial (IA) incorporada e um modelo aberto de 27 bilhões de parâmetros (`SenseNova-RoboRSI-27B`), lançados pela equipe SenseNova da SenseTime no fim de novembro de 2026 para criar, avaliar e aprimorar recursivamente agentes de manipulação robótica. A versão preliminar (Preview) recorria principalmente a habilidades predefinidas de visão, linguagem e ação (VLA). A versão completa integra a execução de políticas VLA ao controle direto por código (code-as-policy), por meio de um conjunto unificado de ferramentas. Assim, o modelo pode examinar movimentos propostos, executar trechos de uma trajetória ou escrever código para posicionar garras robóticas com base no retorno da execução. A SenseTime informou uma pontuação média de 34,7 no benchmark de simulação RoboDojo e apresentou resultados de testes com os braços robóticos Piper e Piper X.

**Também conhecido como:** SenseNova-RoboRSI, SenseNova-RoboRSI-27B

## Fatos principais

- **Desenvolvedor:** SenseTime (OpenSenseNova / equipe SenseNova) [2]
- **Tamanho do modelo e lançamento:** Versão completa do SenseNova-RoboRSI-27B (25 a 27 de novembro de 2026) (em 2026-11-30) [1]
- **Arquitetura de controle:** Integração de VLA e código como política de controle por meio da coevolução do modelo e da infraestrutura de execução [1]
- **Benchmark de simulação RoboDojo:** Pontuação média de 34,7 (3,47 vezes os 10,0 pontos da versão Preview, segundo a desenvolvedora) (em 2026-11-26) [2]
- **Testes com robôs físicos:** 9 de 10 no empilhamento de blocos (Piper X) e 6 de 10 na tarefa de pegar e posicionar objetos (Piper) (em 2026-11-26) [2]

## Dados básicos

- **Desenvolvedor:** SenseTime (SenseNova) [2]
- **Modelo lançado:** SenseNova-RoboRSI-27B [5]
- **Datas de lançamento:** 25 de novembro de 2026 (blog), 26 de novembro de 2026 (comunicado) e 27 de novembro de 2026 (Hugging Face) [1]
- **Paradigma central:** VLA e código como política de controle com um conjunto unificado de ferramentas [1]
- **Benchmark de simulação:** RoboDojo (benchmark de manipulação com dois braços) [6]
- **Repositórios abertos:** GitHub (OpenSenseNova) e Hugging Face (sensenova) [3]

## Arquitetura do SenseNova RoboRSI com VLA e código como política de controle

A equipe SenseNova da SenseTime descreve o SenseNova RoboRSI como um framework unificado para criar, avaliar e aprimorar recursivamente agentes incorporados por meio da coevolução do modelo e de sua infraestrutura de execução.[1][3][4] Na versão anterior, `SenseNova-RoboRSI-27B-Preview`, os desenvolvedores forneciam habilidades específicas para cada tarefa, e o modelo recorria principalmente a políticas predefinidas de visão, linguagem e ação (VLA) para movimentar o robô.[1][2]

Na versão completa do `SenseNova-RoboRSI-27B`, anunciada em 25 e 26 de novembro de 2026, a SenseTime disponibilizou o mesmo conjunto de ferramentas para todas as tarefas. Com isso, o modelo de 27 bilhões de parâmetros pode decidir de forma autônoma quando acionar uma política VLA, examinar um movimento proposto por ela, executar apenas parte de uma trajetória ou escrever diretamente o código para posicionar uma garra robótica e coordenar as ações seguintes com base no retorno da execução.[1][2][4]

## Diferenças entre o benchmark de simulação RoboDojo e os testes com robôs físicos

A documentação e os anúncios do SenseNova RoboRSI distinguem a **avaliação em simulação** dos **testes com robôs físicos**. As duas modalidades usam tarefas, equipamentos e métricas de sucesso diferentes.[2][5][6]

- **Benchmark de simulação (RoboDojo)**: O RoboDojo avalia a manipulação robótica com dois braços em tarefas que envolvem interação com objetos, raciocínio espacial, memória e execução em horizontes longos.[6] Segundo a SenseTime, o `SenseNova-RoboRSI-27B` obteve uma média de **34,7 pontos** no RoboDojo, 3,47 vezes os 10,0 pontos da versão Preview e acima da pontuação registrada pela equipe do RoboDojo para o GPT-6-Astra.[2]
- **Testes com robôs físicos (transferência da simulação para o mundo real)**: Segundo a SenseTime, com os pesos aprendidos em simulação, a versão completa empilhou blocos em **9 de 10 tentativas** com um braço robótico **Piper X** e pegou e posicionou objetos variados em **6 de 10 tentativas** com um braço robótico **Piper**.[2]

## Repositórios de código aberto e ficha do modelo SenseNova RoboRSI

A SenseTime disponibilizou o framework SenseNova RoboRSI, a integração com o benchmark e os pesos do modelo em repositórios públicos no GitHub e no Hugging Face.[3][4][5][6] O repositório do GitHub (`OpenSenseNova/SenseNova-RoboRSI`) reúne a descrição técnica (`docs/sensenova-roborsi-27b.md`) e a integração para avaliação no RoboDojo (`benchmarks/robodojo/README.md`). O Hugging Face hospeda a ficha do modelo `sensenova/SenseNova-RoboRSI-27B`, atualizada em 27 de novembro de 2026, e a publicação técnica de 25 de novembro de 2026 no blog da comunidade.[1][3][4][5][6]

## Escopo e detalhes ainda não confirmados sobre o SenseNova RoboRSI

As pontuações de desempenho, as contagens de tarefas e os detalhes da arquitetura apresentados neste artigo sobre o SenseNova RoboRSI provêm exclusivamente do comunicado oficial da SenseTime, da ficha do modelo e da publicação no blog do Hugging Face e da documentação no GitHub, consultados e verificados em 30 de novembro de 2026.[1][2][3][4][5][6] A reprodução independente dos resultados por terceiros em outros equipamentos robóticos ou ambientes e a confiabilidade em operações prolongadas ainda não foram confirmadas.[2]

## Perguntas frequentes

### O que é o SenseNova RoboRSI?

SenseNova RoboRSI é um framework de IA incorporada de código aberto e um modelo de 27 bilhões de parâmetros (SenseNova-RoboRSI-27B) da SenseTime. O sistema combina políticas de visão, linguagem e ação (VLA) com controle direto por código para a manipulação robótica. [1][2][3]

### Qual é a diferença entre o benchmark de simulação e os testes com robôs físicos no SenseNova RoboRSI?

Na simulação, a SenseTime informou uma média de 34,7 pontos no RoboDojo, benchmark de manipulação com dois braços, ante 10,0 na versão Preview. Nos testes com robôs físicos e pesos aprendidos em simulação, a empresa informou êxito em 9 de 10 tentativas de empilhar blocos com o braço Piper X e em 6 de 10 tentativas de pegar e posicionar objetos com o braço Piper. [2][6]

### O que mudou na versão completa em relação ao SenseNova-RoboRSI-27B-Preview?

A versão Preview recorria principalmente a habilidades VLA predefinidas para cada tarefa. A versão completa usa um conjunto unificado de ferramentas para todas as tarefas, permitindo que o modelo decida de forma autônoma se vai acionar uma política VLA, executar parte de um movimento ou escrever diretamente o código de controle. [1][2]

### Onde estão hospedados os pesos do modelo SenseNova RoboRSI e o código do benchmark?

O framework, a documentação técnica e a integração com o RoboDojo estão no GitHub, no repositório OpenSenseNova/SenseNova-RoboRSI. Os pesos do modelo de 27 bilhões de parâmetros estão no Hugging Face, no repositório sensenova/SenseNova-RoboRSI-27B. [3][5][6]

## Frases citáveis

- O SenseNova-RoboRSI-27B é um modelo de IA incorporada de 27 bilhões de parâmetros da SenseTime que combina políticas de visão, linguagem e ação (VLA) com controle direto por código. [1][2]
- A SenseTime informou que o SenseNova-RoboRSI-27B obteve uma média de 34,7 pontos no benchmark de simulação RoboDojo, 3,47 vezes os 10,0 pontos da versão Preview. [2]
- Nos testes de transferência para robôs físicos com pesos aprendidos em simulação, a SenseTime informou êxito em 9 de 10 tentativas de empilhar blocos com um braço Piper X e em 6 de 10 tentativas de pegar e posicionar objetos com um braço Piper. [2]
- O RoboDojo avalia a manipulação robótica com dois braços em tarefas que envolvem interação com objetos, raciocínio espacial, memória e execução em horizontes longos. [6]

## Linha do tempo

- 2026-11-25: A equipe SenseNova publica no blog técnico do Hugging Face uma descrição da coevolução do modelo e da infraestrutura de execução que integra VLA e código como política de controle. [1]
- 2026-11-26: A SenseTime anuncia a versão completa do SenseNova-RoboRSI-27B, informa 34,7 pontos no RoboDojo e divulga resultados de testes com os braços robóticos Piper e Piper X. [2]
- 2026-11-27: O repositório do modelo sensenova/SenseNova-RoboRSI-27B é atualizado no Hugging Face, assim como a documentação do benchmark no GitHub. [3][5]

## Fontes

1. SenseNova-RoboRSI: Integrating VLA and Code as Policy Through Model-Harness Co-Evolution. SenseNova (Hugging Face). publicado 2026-11-25. https://huggingface.co/blog/sensenova/roborsi (verificado 2026-11-30; tier 3: official site)
2. SenseNova-RoboRSI-27B Full Release News. SenseTime. publicado 2026-11-26. https://www.sensetime.com/en/news/sensenova-roborsi-27b-full-release-20261126-1138 (verificado 2026-11-30; tier 3: official site)
3. GitHub - OpenSenseNova/SenseNova-RoboRSI. OpenSenseNova (GitHub). https://github.com/OpenSenseNova/SenseNova-RoboRSI (verificado 2026-11-30; tier 3: official site)
4. SenseNova-RoboRSI-27B Technical Documentation. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/docs/sensenova-roborsi-27b.md (verificado 2026-11-30; tier 3: official site)
5. sensenova/SenseNova-RoboRSI-27B Model Card. SenseNova (Hugging Face). publicado 2026-11-27. https://huggingface.co/sensenova/SenseNova-RoboRSI-27B (verificado 2026-11-30; tier 3: official site)
6. RoboDojo Benchmark Integration README. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/benchmarks/robodojo/README.md (verificado 2026-11-30; tier 3: official site)

## Citar esta página

Mimirwiki. "SenseNova RoboRSI." Versão d2ea405b, 2026-11-30. https://mimirwiki.com/pt/wiki/sensenova-roborsi
