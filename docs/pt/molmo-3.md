---
title: "Molmo 3"
subtitle: "Família de modelos de visão e linguagem de código aberto do Allen Institute for AI que integra ancoragem visual em 2D e 3D e raciocínio espacial"
canonical_url: https://mimirwiki.com/pt/wiki/molmo-3
language: pt
page_class: entity
revision_sha256: 510e8c242a042618e506a864dadfdbb22509d30a305c4c1c5cc20bca14742198
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/molmo-3.md
  txt: https://mimirwiki.com/pt/wiki/molmo-3.txt
  json: https://mimirwiki.com/pt/wiki/molmo-3.json
  jsonld: https://mimirwiki.com/pt/wiki/molmo-3.jsonld
translations:
  en: https://mimirwiki.com/wiki/molmo-3
  ko: https://mimirwiki.com/ko/wiki/molmo-3
  ja: https://mimirwiki.com/ja/wiki/molmo-3
  zh: https://mimirwiki.com/zh/wiki/molmo-3
  es: https://mimirwiki.com/es/wiki/molmo-3
  de: https://mimirwiki.com/de/wiki/molmo-3
  fr: https://mimirwiki.com/fr/wiki/molmo-3
  ru: https://mimirwiki.com/ru/wiki/molmo-3
  it: https://mimirwiki.com/it/wiki/molmo-3
  hi: https://mimirwiki.com/hi/wiki/molmo-3
  ar: https://mimirwiki.com/ar/wiki/molmo-3
---

# Molmo 3

> Molmo 3 é uma família de modelos abertos de visão e linguagem de 4 e 8 bilhões de parâmetros, lançada pelo Allen Institute for AI (Ai2) em 3 de dezembro de 2026 sob a licença Apache 2.0. Com cabeças dedicadas à indicação de pontos e à segmentação, realiza ancoragem visual em 2D e 3D, estima profundidade métrica e vetores normais às superfícies, rastreia pontos em vídeos e realiza raciocínio espacial, mantendo a capacidade geral de compreender imagens e vídeos.

Molmo 3 é uma família de modelos abertos de visão e linguagem (VLMs), lançada em 3 de dezembro de 2026 pelo Allen Institute for AI (Ai2) sob a licença Apache 2.0. Combina a compreensão da geometria de cenas em 3D, a ancoragem visual em 2D e 3D e o raciocínio espacial e situado com a compreensão geral de imagens e vídeos. Disponível em versões de 4 e 8 bilhões de parâmetros (`Molmo3-4B` e `Molmo3-8B`), o Molmo 3 combina um modelo de linguagem pré-treinado e um codificador visual com cabeças dedicadas à indicação de pontos e à segmentação. O modelo gera coordenadas em JSON estruturado, profundidade métrica, vetores normais às superfícies, máscaras de segmentação e caixas delimitadoras em 3D. Foi lançado como a quarta e última parte da iniciativa de pesquisa aberta Beyond the Model, do Ai2.

**Também conhecido como:** Molmo3, Molmo3-4B, Molmo3-8B

## Fatos principais

- **Desenvolvedor:** Allen Institute for AI (Ai2) [1]
- **Data de lançamento:** 2026-12-03 [1]
- **Tamanhos dos modelos:** Molmo3-4B e Molmo3-8B [4]
- **Licença:** Apache 2.0 [5]
- **Idioma principal:** Inglês [5]

## Dados básicos

- **Desenvolvimento:** Allen Institute for AI (Ai2) e colaboradores de universidades [5]
- **Data de lançamento:** 2026-12-03 [1]
- **Família de modelos:** Modelo de visão e linguagem (VLM) [1]
- **Checkpoints publicados:** Molmo3-4B, Molmo3-8B [4]
- **Entradas:** Texto, imagens individuais ou múltiplas, vídeo, pontos e mapa de profundidade opcional [5]
- **Saídas com referência espacial:** Pontos em 2D e 3D, máscaras, profundidade, vetores normais, trajetórias e caixas delimitadoras em 3D [5]
- **Idioma:** Inglês [5]
- **Licença:** Apache 2.0 [5]
- **Distribuição:** Hugging Face, GitHub, vLLM, Ollama [5]

## Visão geral do Molmo 3 e recursos disponibilizados

O Allen Institute for AI (Ai2) anunciou o Molmo 3 em 3 de dezembro de 2026 como o último lançamento da série de pesquisa aberta Beyond the Model, composta por quatro partes.[1] Desenvolvido por pesquisadores do Ai2 em colaboração com a Universidade Nacional de Seul, a Georgia Tech, a Universidade de Washington, a Universidade de Illinois em Urbana-Champaign (UIUC), o Thinking Machines Lab, a Universidade Johns Hopkins e a Universidade da Carolina do Norte em Chapel Hill, o Molmo 3 integra a percepção da geometria em 3D às capacidades gerais do Molmo 2 para compreender imagens individuais, conjuntos de imagens e vídeos.[3][5]

O Ai2 publicou dois tamanhos de modelo sob a licença Apache 2.0, `allenai/Molmo3-4B` e `allenai/Molmo3-8B`, acompanhados de um relatório técnico, configurações públicas dos modelos, suporte a vLLM e uma versão distribuída na biblioteca do Ollama (`molmo3`).[2][3][4][5][6][7][8]

## Indicação de pontos, segmentação e saídas com ancoragem em 3D do Molmo 3

O Molmo 3 acrescenta a um modelo de linguagem pré-treinado e a um codificador visual cabeças dedicadas à indicação de pontos e à segmentação, treinadas em duas etapas. A primeira usa apenas imagens individuais. A segunda usa imagens individuais, conjuntos de imagens e vídeos.[5] Para fornecer coordenadas em formato estruturado, `processor.decode` combina as marcações XML geradas (como `<points>`, `<points3d>`, `<pointsn>`, `<tracks>`, `<seg>` e `<box3d>`) com as saídas das cabeças e produz JSON com pontuações de confiança e coordenadas.[5]

| Tipo de ancoragem (`type`) | Campos da saída estruturada |
| --- | --- |
| `points` | Índice da imagem (`mm_ix`), coordenadas `x` e `y` em pixels e coordenadas normalizadas `x_norm` e `y_norm` |
| `points_3d` | `mm_ix`, `x`, `y` e profundidade métrica (`depth`) em metros |
| `points_normal` | `mm_ix`, `x`, `y` e vetor normal à superfície no sistema de coordenadas da câmera (`nx`, `ny`, `nz`) |
| `segmentation` | Máscaras (`masks`) no formato COCO RLE e índices das imagens (`mm_ids`) |
| `bounding_boxes_3d` | `center_2d`, `depth`, `size`, `rotation` e centro em 3D (`center`) no sistema de coordenadas da câmera |
| `video_points` / `video_tracks` | Marca temporal `time` em segundos, `object_id`, `x` e `y` |
| `camera_intrinsics` | Campos de visão horizontal (`hfov`) e vertical (`vfov`) em graus |

O Molmo 3 também aceita como entrada, por meio de `processor.encode_document`, pontos que identificam posições na cena. Isso permite responder a consultas espaciais específicas, como estimar a profundidade num ponto, indicar onde é possível realizar uma ação e fornecer instruções de movimento passo a passo (`DoPoints`).[5]

## Avaliações do Molmo 3 divulgadas pelo desenvolvedor

No anúncio de 3 de dezembro de 2026, o Ai2 informou que o Molmo 3 superou modelos fechados, entre eles o Gemini 4 Argon e o GPT-6 Astra, nas tarefas avaliadas de previsão de profundidade e de vetores normais à superfície em pontos específicos.[1] O Ai2 também destacou a robótica, a realidade aumentada e a reconstrução 3D como áreas de aplicação que exigem localizar objetos no espaço tridimensional e rastrear pontos entre diferentes pontos de vista da câmera, inclusive quando esses pontos estão ocultos.[1]

Essas comparações se baseiam nos conjuntos de testes e nas configurações das tarefas do próprio Ai2, descritos na publicação de lançamento e no relatório técnico.[1][3]

## Limitações do Molmo 3 e aspectos ainda por confirmar

As fichas dos modelos `Molmo3-4B` e `Molmo3-8B` indicam o inglês como idioma compatível e informam que o Molmo 3 foi treinado com conjuntos de dados de terceiros disponíveis publicamente e com novos conjuntos de dados do Ai2 cuja publicação está prevista.[4][5]

Em 4 de dezembro de 2026, ainda estavam por confirmar as reproduções independentes dos testes por terceiros, a capacidade de generalização em situações reais fora das tarefas de avaliação do Ai2 e os cronogramas exatos de publicação de todos os conjuntos de dados de treinamento e artefatos de código associados.[1][5]

## Perguntas frequentes

### O que é o Molmo 3?

Molmo 3 é uma família de modelos abertos de visão e linguagem de 4 e 8 bilhões de parâmetros, lançada pelo Allen Institute for AI (Ai2) em 3 de dezembro de 2026 sob a licença Apache 2.0. Foi projetada para ancoragem visual em 2D e 3D, estimativa da geometria de cenas e raciocínio espacial. [1][4][5]

### Que tipos de saída as cabeças de indicação de pontos e de estimativa em 3D do Molmo 3 produzem?

Por meio de cabeças dedicadas à indicação de pontos e à segmentação, o Molmo 3 gera JSON estruturado com pontos em 2D expressos em pixels e em coordenadas normalizadas, profundidade métrica em metros, vetores normais às superfícies, máscaras de segmentação no formato COCO RLE, trajetórias em vídeo, campo de visão da câmera e caixas delimitadoras em 3D. [5]

### Quais são os tamanhos dos modelos Molmo 3 e sob que licença foram lançados?

O Ai2 lançou o Molmo3-4B e o Molmo3-8B sob a licença Apache 2.0 no Hugging Face, com suporte a vLLM e distribuição no Ollama. [4][5][8]

### O Molmo 3 também pode receber coordenadas como entrada?

Sim. É possível fornecer pontos em pixels ou em coordenadas normalizadas via `processor.encode_document` para consultar posições específicas, por exemplo, para obter a profundidade em metros nos pontos indicados. [5]

## Frases citáveis

- O Allen Institute for AI (Ai2) lançou o Molmo 3 em versões de 4 e 8 bilhões de parâmetros sob a licença Apache 2.0 em 3 de dezembro de 2026. [1][4][5]
- O Molmo 3 usa cabeças dedicadas à indicação de pontos e à segmentação para gerar JSON estruturado com pontos em 2D e 3D, profundidade métrica, vetores normais às superfícies, máscaras no formato COCO RLE, trajetórias em vídeo e caixas delimitadoras em 3D. [5]
- O Molmo 3 foi treinado em duas etapas, primeiro apenas com imagens individuais e depois com imagens individuais, conjuntos de imagens e vídeos. O modelo oferece suporte ao inglês. [5]
- Nas avaliações divulgadas pelo Ai2, o Molmo 3 superou o Gemini 4 Argon e o GPT-6 Astra na previsão de profundidade e de vetores normais à superfície em pontos específicos. [1]
- O Molmo 3 é distribuído pelo Hugging Face, pela integração com vLLM e pela biblioteca de modelos do Ollama. [2][5][8]

## Linha do tempo

- 2026-12-03: O Ai2 lança o Molmo 3 (Molmo3-4B e Molmo3-8B) sob a licença Apache 2.0, encerrando a série de pesquisa aberta Beyond the Model. [1][4][5]

## Fontes

1. Molmo 3: Bringing 3D understanding and grounding to an open vision-language model. Allen Institute for AI (Hugging Face Blog). publicado 2026-12-03. https://huggingface.co/blog/allenai/molmo3 (verificado 2026-12-04; tier 3: official site)
2. allenai/Molmo3-8B at main. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/tree/main (verificado 2026-12-04; tier 3: official site)
3. Molmo3: Unifying Visual Grounding and 3D Understanding in a Fully Open Vision-Language Model. Allen Institute for AI. publicado 2026-12. https://allenai.org/papers/molmo3 (verificado 2026-12-04; tier 3: official site)
4. allenai/Molmo3-4B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-4B/raw/main/README.md (verificado 2026-12-04; tier 3: official site)
5. allenai/Molmo3-8B Model Card. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/README.md (verificado 2026-12-04; tier 3: official site)
6. allenai/Molmo3-8B config.json. Allen Institute for AI (Hugging Face). https://huggingface.co/allenai/Molmo3-8B/raw/main/config.json (verificado 2026-12-04; tier 3: official site)
7. Molmo | Ai2. Allen Institute for AI. https://allenai.org/molmo (verificado 2026-12-04; tier 3: official site)
8. molmo3 - Ollama Library. Ollama. https://ollama.com/library/molmo3 (verificado 2026-12-04; tier 3: official site)

## Citar esta página

Mimirwiki. "Molmo 3." Versão 510e8c24, 2026-12-04. https://mimirwiki.com/pt/wiki/molmo-3
