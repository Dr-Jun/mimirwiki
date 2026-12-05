---
title: "Mistral Crash Dynamics (Crashtral)"
subtitle: "Modelo fundacional de física da Mistral AI para simular colisões frontais de veículos completos"
canonical_url: https://mimirwiki.com/pt/wiki/mistral-crashtral
language: pt
page_class: entity
revision_sha256: dfa23b1da08973452ab40ab31d54b79830e0e26f7211c23bb6537d92db71f0af
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/mistral-crashtral.md
  txt: https://mimirwiki.com/pt/wiki/mistral-crashtral.txt
  json: https://mimirwiki.com/pt/wiki/mistral-crashtral.json
  jsonld: https://mimirwiki.com/pt/wiki/mistral-crashtral.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-crashtral
  ko: https://mimirwiki.com/ko/wiki/mistral-crashtral
  ja: https://mimirwiki.com/ja/wiki/mistral-crashtral
  zh: https://mimirwiki.com/zh/wiki/mistral-crashtral
  es: https://mimirwiki.com/es/wiki/mistral-crashtral
  de: https://mimirwiki.com/de/wiki/mistral-crashtral
  fr: https://mimirwiki.com/fr/wiki/mistral-crashtral
  ru: https://mimirwiki.com/ru/wiki/mistral-crashtral
  it: https://mimirwiki.com/it/wiki/mistral-crashtral
  hi: https://mimirwiki.com/hi/wiki/mistral-crashtral
  ar: https://mimirwiki.com/ar/wiki/mistral-crashtral
---

# Mistral Crash Dynamics (Crashtral)

> Mistral Crash Dynamics, também chamado Crashtral, é o primeiro modelo fundacional de física da Mistral AI e integra a família de modelos especializados Forged com Timestral e Clipstral. Anunciado em 3 de dezembro de 2026 como versão preliminar, com um artigo técnico no arXiv (2612.04257v1), o modelo prevê em segundos a evolução da deformação estrutural do veículo inteiro em impactos frontais e generaliza a dinâmica das colisões para outros veículos. A publicação dos pesos abertos no Hugging Face está prevista para janeiro de 2027.

Mistral Crash Dynamics (Crashtral) é o primeiro modelo fundacional de física da Mistral AI. Ele prevê a deformação estrutural de veículos completos em simulações de impacto frontal.

**Também conhecido como:** Crashtral, Mistral Crash Dynamics, mistral-crash-dynamics-1.5b

## Fatos principais

- **Desenvolvedor:** Mistral AI [2]
- **Família de modelos:** Modelos Forged da Mistral [2]
- **Data do anúncio:** 3 de dezembro de 2026 (versão preliminar) [2]
- **Artigo científico:** arXiv:2612.04257v1 (2 de dezembro de 2026) [5]
- **Arquitetura:** Transformer multiescala Armadillo [5]
- **Publicação dos pesos abertos:** Prevista para janeiro de 2027 no Hugging Face [2]

## Dados básicos

- **Categoria:** Modelo fundacional de física [2]
- **Tamanho informado:** 1,5 bilhão de parâmetros (conforme a listagem da versão preliminar) [3]
- **Tarefa principal:** Previsão da deformação do veículo inteiro em colisões frontais [2]
- **Base de treinamento:** Simulações de colisão por análise de elementos finitos (FEA) [5]
- **Eficiência de adaptação:** De 6,8 a 27 vezes menos simulações para novos veículos [5]
- **Situação da certificação:** Versão preliminar para pesquisa e engenharia, sem caráter de ensaio regulatório [6]

## Visão geral e família de modelos Forged

Mistral Crash Dynamics (Crashtral) é o primeiro modelo fundacional de física da Mistral AI. Foi apresentado em 3 de dezembro de 2026 como parte da família de modelos especializados Forged, ao lado de Timestral e Clipstral.[1][2] A Mistral AI apresentou o modelo como uma opção para equipes de engenharia automotiva e industrial que buscam sistemas de IA soberana capazes de modelar o comportamento físico de produtos e proteger a propriedade intelectual.[2]

Anunciado como versão preliminar, o Crashtral aparece em catálogos de acompanhamento de modelos com 1,5 bilhão de parâmetros. Ele prevê, em segundos, como a estrutura de um veículo completo se deforma ao longo de um impacto frontal, ante as horas de processamento dos métodos convencionais de resolução numérica.[2][3][4] A Mistral AI informou que publicará os pesos abertos no Hugging Face em janeiro de 2027.[2]

## Arquitetura Armadillo e generalização em simulações por elementos finitos

No artigo técnico «Crashtral: A Foundation Model for Full-Vehicle Crash Simulation» (arXiv:2612.04257v1, publicado em 2 de dezembro de 2026), pesquisadores da Mistral descrevem a arquitetura Armadillo, um transformer multiescala que opera sobre regiões geodésicas representadas por tokens derivados dos elementos da malha, das peças e dos conectores do veículo.[5]

Treinado com um conjunto de simulações de colisão de veículos completos por análise de elementos finitos (FEA), o modelo apresenta leis de escala em diferentes geometrias e generaliza a dinâmica das colisões para veículos ausentes dos dados de treinamento.[2][5] Segundo o artigo, o ajuste fino do Crashtral exige de 6,8 a 27 vezes menos simulações para a adaptação a novos projetos de veículos e permite avaliar métricas relevantes para estudos de proteção em colisões, como o pulso de impacto e a intrusão no habitáculo.[5]

## Relação com os ensaios físicos de colisão e questões em aberto

O Crashtral destina-se a simulações nas fases iniciais de engenharia. As classificações de segurança veicular em condições reais e a conformidade regulatória continuam a seguir ensaios físicos padronizados de colisão, como as avaliações de impacto frontal e de sobreposição moderada realizadas por entidades como o Insurance Institute for Highway Safety (IIHS).[6][7] Os protocolos do IIHS servem de referência para ensaios de colisão frontal e não constituem validação oficial nem certificação do Crashtral.[6][7]

Em 4 de dezembro de 2026, ainda não haviam sido divulgados os pesos abertos do Crashtral, a licença específica do software, os termos de uso comercial nem os resultados de avaliações comparativas de engenharia feitas por terceiros independentes.[2][3]

## Adoção empresarial e publicação dos pesos abertos em janeiro de 2027

A Mistral AI vinculou o Crashtral à sua iniciativa empresarial Mistral Forge e informou que, em 2026, dez empresas líderes dos setores automotivo, aeroespacial, de semicondutores e de manufatura firmaram parcerias com a Mistral para aplicar IA soberana à engenharia. Entre elas estavam cinco das dez maiores empresas industriais da Europa.[1][2]

Com a publicação dos pesos abertos no Hugging Face prevista para janeiro de 2027, a Mistral pretende permitir que equipes de engenharia testem e façam o ajuste fino de modelos de simulação de colisão para veículos completos usando geometrias proprietárias, sem expor dados internos de projeto assistido por computador (CAD) ou de análise de elementos finitos (FEA) a serviços externos de nuvem.[2]

## Perguntas frequentes

### O que faz o Mistral Crash Dynamics (Crashtral)?

O Crashtral é um modelo fundacional de física treinado com dados de simulações de colisão por análise de elementos finitos (FEA). Em segundos, ele prevê como a estrutura de um veículo inteiro se deforma ao longo de um impacto frontal. [2][5]

### Quando os pesos do Crashtral estarão disponíveis ao público?

Em 3 de dezembro de 2026, a Mistral AI anunciou que o Crashtral estava em versão preliminar e que os pesos abertos seriam publicados no Hugging Face em janeiro de 2027. [2]

### O Crashtral substitui os ensaios físicos de colisão usados em classificações como as do IIHS?

Não. O Crashtral é uma versão preliminar de um modelo de simulação de engenharia destinada a acelerar o desenvolvimento de veículos. Ensaios físicos padronizados, como as avaliações de impacto frontal do IIHS, continuam a ser a referência para as classificações de segurança em condições reais. [6][7]

### Qual arquitetura neural o Crashtral utiliza?

Segundo o artigo arXiv:2612.04257v1, o Crashtral utiliza a arquitetura Armadillo, um transformer multiescala que opera sobre regiões geodésicas representadas por tokens derivados dos elementos da malha, das peças e dos conectores do veículo. [5]

## Frases citáveis

- Em 3 de dezembro de 2026, a Mistral AI anunciou o Mistral Crash Dynamics (Crashtral), seu primeiro modelo fundacional de física, como parte da família de modelos Forged. A publicação dos pesos abertos no Hugging Face está prevista para janeiro de 2027. [1][2][4]
- O Crashtral utiliza a arquitetura de transformer multiescala Armadillo, que opera sobre regiões geodésicas, e foi treinado com simulações de colisão por análise de elementos finitos (FEA). Com ajuste fino, requer de 6,8 a 27 vezes menos simulações na adaptação a novos veículos. [5]
- Em 4 de dezembro de 2026, o Crashtral estava em versão preliminar, com os pesos abertos e os termos definitivos da licença ainda por divulgar. O modelo não tem certificação para substituir ensaios físicos de segurança, como as avaliações frontais do IIHS. [2][3][6][7]
- A Mistral AI informou que dez empresas líderes dos setores automotivo, aeroespacial, de semicondutores e de manufatura firmaram parcerias com a Mistral em 2026 para aplicar IA soberana à engenharia. [2]

## Linha do tempo

- 2026-12-02: Pesquisadores da Mistral publicam o artigo «Crashtral: A Foundation Model for Full-Vehicle Crash Simulation» no arXiv (2612.04257v1). [5]
- 2026-12-03: A Mistral AI anuncia o Mistral Crash Dynamics (Crashtral) como versão preliminar da família de modelos Forged. [1][2]
- 2027-01: Publicação prevista dos pesos abertos do Crashtral no Hugging Face. [2]

## Fontes

1. Mistral Forge - Build AI Models That Know Your Enterprise. Mistral AI. publicado 2026-12-03. https://mistral.ai/products/forge/ (verificado 2026-12-04; tier 3: official site)
2. Mistral Crash Dynamics (Crashtral): Physics Foundation Model. Mistral AI. publicado 2026-12-03. https://mistral.ai/news/mistral-crash-dynamics/ (verificado 2026-12-04; tier 3: official site)
3. Mistral Crash Dynamics (Crashtral) Specifications. LLM Reference. publicado 2026-12-03. https://www.llmreference.com/model/mistral-crash-dynamics-1.5b (verificado 2026-12-04; tier 2: academic or news)
4. Introducing Mistral Crash Dynamics. Mistral AI (YouTube). publicado 2026-12-03. https://www.youtube.com/watch?v=mx3PYbXOKj8 (verificado 2026-12-04; tier 3: official site)
5. Crashtral: A Foundation Model for Full-Vehicle Crash Simulation. arXiv. publicado 2026-12-02. https://arxiv.org/html/2612.04257v1 (verificado 2026-12-04; tier 2: academic or news)
6. About Our Tests (Background Reference on Real-World Crash Testing). Insurance Institute for Highway Safety (IIHS). publicado 2026-01-01. https://www.iihs.org/ratings/about-our-tests (verificado 2026-12-04; tier 2: academic or news)
7. Moderate Overlap Front Test (Background Reference on Frontal Impact Testing). Insurance Institute for Highway Safety (IIHS). publicado 2026-01-01. https://www.iihs.org/ratings/about-our-tests/moderate-overlap-front (verificado 2026-12-04; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Mistral Crash Dynamics (Crashtral)." Versão dfa23b1d, 2026-12-04. https://mimirwiki.com/pt/wiki/mistral-crashtral
