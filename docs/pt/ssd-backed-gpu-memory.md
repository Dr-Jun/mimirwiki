---
title: "Expansão de memória de GPU com suporte em SSD"
subtitle: "Arquitetura que amplia a memória efetiva da GPU além da HBM, usando SSDs NVMe de alta velocidade e software de acesso refinado a dados"
canonical_url: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
language: pt
page_class: concept
revision_sha256: 24f7dc522fcd0f88fdf2cb884530265cbcd004adadf8fdc5bf1437af0833c7b2
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory.md
  txt: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory.txt
  json: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory.json
  jsonld: https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory.jsonld
translations:
  en: https://mimirwiki.com/wiki/ssd-backed-gpu-memory
  ko: https://mimirwiki.com/ko/wiki/ssd-backed-gpu-memory
  ja: https://mimirwiki.com/ja/wiki/ssd-backed-gpu-memory
  zh: https://mimirwiki.com/zh/wiki/ssd-backed-gpu-memory
  es: https://mimirwiki.com/es/wiki/ssd-backed-gpu-memory
  de: https://mimirwiki.com/de/wiki/ssd-backed-gpu-memory
  fr: https://mimirwiki.com/fr/wiki/ssd-backed-gpu-memory
  ru: https://mimirwiki.com/ru/wiki/ssd-backed-gpu-memory
  it: https://mimirwiki.com/it/wiki/ssd-backed-gpu-memory
  hi: https://mimirwiki.com/hi/wiki/ssd-backed-gpu-memory
  ar: https://mimirwiki.com/ar/wiki/ssd-backed-gpu-memory
---

# Expansão de memória de GPU com suporte em SSD

> A expansão de memória de GPU com suporte em SSD amplia a memória efetiva da GPU além da memória de alta largura de banda (HBM), permitindo que as GPUs acessem dados de granularidade fina armazenados em SSDs NVMe de alta velocidade. No fim de novembro de 2026, a Kioxia e a NVIDIA demonstraram uma prova de conceito com um rack NVIDIA GB200 NVL72, 144 SSDs Kioxia XD8 de 7,68 TB (cerca de 1,1 PB de capacidade bruta em SSD) e o software NVIDIA SCADA, com meta de 2 trilhões de vetores.

A expansão de memória de GPU com suporte em SSD é uma arquitetura de armazenamento e memória para data centers que coloca grandes conjuntos de dados de IA em SSDs NVMe (solid-state drives) de alta velocidade, acessíveis diretamente pelas GPUs, para ampliar o espaço efetivo de memória além dos limites da memória de alta largura de banda (HBM), sem substituir a HBM. Em comunicados regionais de 25 a 27 de novembro de 2026 (América do Norte, Japão e Europa), a Kioxia e a NVIDIA divulgaram uma prova de conceito (PoC) em escala de rack, usando um rack NVIDIA GB200 NVL72 (18 nós de servidor), 144 SSDs NVMe Kioxia XD8 Series de 7,68 TB no formato E1.S, totalizando cerca de 1,1 PB de capacidade bruta de armazenamento em SSD, e o software NVIDIA SCADA (Scaled Accelerated Data Access), com suporte a acesso refinado de 512 bytes, visando um banco de dados de 2 trilhões de vetores.

**Também conhecido como:** Memória de GPU com suporte em SSD, Expansão de memória de GPU baseada em SSD

## Fatos principais

- **Plataforma de rack da PoC:** NVIDIA GB200 NVL72 (18 nós de servidor) (em 2026-11-26) [1]
- **Capacidade bruta de armazenamento em SSD:** Cerca de 1,1 PB (144 x SSDs NVMe Kioxia XD8 de 7,68 TB, formato E1.S) (em 2026-11-26) [1]
- **Camada de software e granularidade:** NVIDIA SCADA (Scaled Accelerated Data Access); acesso refinado de 512 bytes (em 2026-11-27) [5]
- **Escala-alvo informada pelo fornecedor:** Processamento potencial de um banco de dados de 2 trilhões de vetores (em 2026-11-26) [1]

## Dados básicos

- **Tipo de arquitetura:** Camada de memória efetiva de GPU ampliada por SSDs NVMe [1]
- **Empresas colaboradoras:** Kioxia Corporation e NVIDIA [1]
- **Sistema de rack:** NVIDIA GB200 NVL72 (18 nós de servidor) [4]
- **Hardware de SSD:** 144 SSDs NVMe Kioxia XD8 Series de 7,68 TB, formato EDSFF E1.S (cerca de 1,1 PB de capacidade bruta) [6]
- **Framework de software:** NVIDIA SCADA (Scaled Accelerated Data Access) / iniciativa Storage-Next [1]
- **Papel em relação à HBM:** Complementa os limites de capacidade da HBM; não substitui a HBM instalada [5]

## Por que sistemas de IA estendem a memória da GPU além da HBM

Servidores de IA modernos combinam GPUs com memória de alta largura de banda (HBM), cuja capacidade física limita quantos dados um rack pode manter diretamente na memória.[1][5] À medida que os conjuntos de dados de IA e os bancos de dados vetoriais crescem, processá-los apenas com HBM obriga a dividir as cargas de trabalho em partes menores e a movê-las repetidamente entre a memória da GPU e camadas de armazenamento mais lentas.[1]

A expansão de memória de GPU com suporte em SSD enfrenta esse gargalo ao combinar SSDs NVMe corporativos de alta densidade com software de acesso refinado a dados pela GPU, de modo que os SSDs possam absorver as partes do conjunto de trabalho que exigem mais capacidade, enquanto a HBM continua atendendo às necessidades de memória de computação ultrarrápida.[1][5]

## O que o número de 1,1 PB significa na prova de conceito Kioxia-NVIDIA de novembro de 2026

Entre 25 e 27 de novembro de 2026, a Kioxia publicou comunicados regionais na América do Norte (25 de novembro), no Japão (26 de novembro) e na Europa (27 de novembro), detalhando uma única prova de conceito conjunta com a NVIDIA, no âmbito da iniciativa Storage-Next da NVIDIA.[1][2][3]

| Componente da PoC | Especificação | Distinção importante |
| --- | --- | --- |
| Arquitetura do rack | NVIDIA GB200 NVL72 (18 nós de servidor) | Plataforma de servidor de IA em escala de rack |
| Conjunto de SSDs | 144 x Kioxia XD8 Series de 7,68 TB, formato E1.S NVMe | Cerca de 1,1 PB é a capacidade bruta de armazenamento em SSD, não a HBM instalada |
| Software de acesso | NVIDIA SCADA (Scaled Accelerated Data Access) | Oferece suporte a requisições refinadas de 512 bytes |
| Carga de trabalho-alvo | Banco de dados de 2 trilhões de vetores | Escala de processamento potencial informada pelo fornecedor |

O valor de cerca de 1,1 PB representa a capacidade bruta agregada de 144 SSDs NVMe no formato EDSFF E1.S (projetados segundo as especificações OCP Datacenter NVMe SSD, com até 7,68 TB por unidade), e não a capacidade de HBM instalada.[1][5][6]

## NVIDIA SCADA e acesso refinado de 512 bytes pela GPU

Os caminhos tradicionais de armazenamento buscam blocos grandes, o que desperdiça largura de banda quando as cargas de trabalho de IA precisam apenas de registros minúsculos.[5] Segundo relatos da Kioxia e da TrendForce, a biblioteca Scaled Accelerated Data Access (SCADA) da NVIDIA permite que as GPUs requisitem dados diretamente de SSDs NVMe em incrementos de 512 bytes, recuperando apenas as partes necessárias para bancos de dados vetoriais massivos e outras cargas de trabalho de IA intensivas em conhecimento.[1][5]

## Latência não verificada e comercialização em novembro de 2026

Até 28 de novembro de 2026, a colaboração Kioxia-NVIDIA é uma demonstração de prova de conceito; não foram divulgados dados de latência de produção, benchmarks de aplicações de ponta a ponta nem cronogramas de disponibilidade comercial.[1][5]

## Perguntas frequentes

### O que é a expansão de memória de GPU com suporte em SSD?

É uma arquitetura que combina SSDs NVMe corporativos com software de acesso refinado a dados pela GPU para ampliar o espaço efetivo de dados que um rack de GPUs pode acessar além dos limites de capacidade da HBM. [1][5]

### Que tipo de capacidade são os 1,1 PB da demonstração Kioxia-NVIDIA?

O valor de cerca de 1,1 PB é a capacidade bruta de armazenamento flash de 144 SSDs NVMe Kioxia XD8 Series de 7,68 TB no formato E1.S, instalados em um rack NVIDIA GB200 NVL72. Não se trata de capacidade de HBM instalada e não elimina a necessidade de HBM. [1][5][6]

### Como o NVIDIA SCADA acessa dados nos SSDs?

A biblioteca de software Scaled Accelerated Data Access (SCADA) da NVIDIA permite que as GPUs façam requisições refinadas de dados de 512 bytes aos SSDs NVMe, de modo que apenas as partes necessárias de grandes conjuntos de dados, como bancos de dados vetoriais, sejam recuperadas. [1][5]

### Há benchmarks de latência de produção ou datas de lançamento comercial disponíveis?

Não. Até 28 de novembro de 2026, a Kioxia e a NVIDIA apresentaram isso como uma demonstração de prova de conceito, sem publicar latência de serviço em produção nem um cronograma de comercialização. [1][5]

## Frases citáveis

- Em comunicados regionais de 25 a 27 de novembro de 2026, a Kioxia e a NVIDIA divulgaram uma prova de conceito em escala de rack que combina um rack NVIDIA GB200 NVL72, 144 SSDs NVMe Kioxia XD8 de 7,68 TB (cerca de 1,1 PB de capacidade bruta em SSD) e o software NVIDIA SCADA. [1][2][3][4]
- O valor de cerca de 1,1 PB representa a capacidade bruta de armazenamento NVMe em SSD que complementa a HBM, e não a capacidade de HBM instalada. [1][5]
- O NVIDIA SCADA oferece suporte a acesso refinado de 512 bytes a SSDs NVMe, com meta de cargas de trabalho como um banco de dados de 2 trilhões de vetores. [1][5]
- Os SSDs da série Kioxia XD8 seguem o formato EDSFF E1.S e a especificação OCP Datacenter NVMe SSD, com capacidades de até 7,68 TB. [6]

## Linha do tempo

- 2026-11-25: A Kioxia America anuncia a prova de conceito conjunta Kioxia-NVIDIA de expansão de memória de GPU com SSDs em escala de rack. [2]
- 2026-11-26: A Kioxia Corporation, no Japão, publica o anúncio correspondente, detalhando os 144 SSDs XD8 e o NVIDIA SCADA. [1]
- 2026-11-27: A Kioxia Europe publica seu comunicado regional e os relatórios da TrendForce sobre os testes de prova de conceito de 1,1 PB. [3][5]

## Fontes

1. Kioxia SSDs and NVIDIA SCADA Software Demonstrate Potential Memory Space Expansion Beyond 1 PB and Processing of 2 Trillion Vectors. Kioxia Corporation (Japan). publicado 2026-11-26. https://www.kioxia.com/en-jp/business/news/2026/20261126-1.html (verificado 2026-11-28; tier 3: official site)
2. Kioxia and NVIDIA Collaborate to Expand Effective High-Bandwidth GPU Memory Capacity. Kioxia America. publicado 2026-11-25. https://americas.kioxia.com/en-ca/business/news/2026/ssd-20261125-1.html (verificado 2026-11-28; tier 3: official site)
3. Kioxia Europe Press Release on Kioxia-NVIDIA GPU Memory Expansion Collaboration. Kioxia Europe. publicado 2026-11-27. https://europe.kioxia.com/content/dam/kioxia/en-europe/business/news/2026/asset/KIE_PR_20261127-1_EN.pdf (verificado 2026-11-28; tier 3: official site)
4. NVIDIA GB200 NVL72. NVIDIA. https://www.nvidia.com/en-us/data-center/gb200-nvl72/ (verificado 2026-11-28; tier 3: official site)
5. Kioxia, NVIDIA Begin 1.1 PB SSD-Based GPU Memory Expansion Tests to Address HBM Capacity Limits. TrendForce. publicado 2026-11-27. https://www.trendforce.com/news/2026/11/27/news-kioxia-nvidia-begin-1-1-pb-ssd-based-gpu-memory-expansion-tests-to-address-hbm-capacity-limits/ (verificado 2026-11-28; tier 2: academic or news)
6. KIOXIA XD8 Series Data Center NVMe SSDs. Kioxia Corporation. https://www.kioxia.com/en-jp/business/ssd/data-center-ssd/xd8.html (verificado 2026-11-28; tier 3: official site)

## Citar esta página

Mimirwiki. "Expansão de memória de GPU com suporte em SSD." Versão 24f7dc52, 2026-11-28. https://mimirwiki.com/pt/wiki/ssd-backed-gpu-memory
