---
title: "Cerebras Systems"
subtitle: "Empresa americana de hardware para IA que desenvolve processadores em escala de wafer e sistemas de inferência"
canonical_url: https://mimirwiki.com/pt/wiki/cerebras-systems
language: pt
page_class: entity
revision_sha256: ba31839681783427afc7de2d5e33c8745ac9610e98f7b53e087e57fbcca3b1a3
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/cerebras-systems.md
  txt: https://mimirwiki.com/pt/wiki/cerebras-systems.txt
  json: https://mimirwiki.com/pt/wiki/cerebras-systems.json
  jsonld: https://mimirwiki.com/pt/wiki/cerebras-systems.jsonld
translations:
  en: https://mimirwiki.com/wiki/cerebras-systems
  ko: https://mimirwiki.com/ko/wiki/cerebras-systems
  ja: https://mimirwiki.com/ja/wiki/cerebras-systems
  zh: https://mimirwiki.com/zh/wiki/cerebras-systems
  es: https://mimirwiki.com/es/wiki/cerebras-systems
  de: https://mimirwiki.com/de/wiki/cerebras-systems
  fr: https://mimirwiki.com/fr/wiki/cerebras-systems
  ru: https://mimirwiki.com/ru/wiki/cerebras-systems
  it: https://mimirwiki.com/it/wiki/cerebras-systems
  hi: https://mimirwiki.com/hi/wiki/cerebras-systems
  ar: https://mimirwiki.com/ar/wiki/cerebras-systems
---

# Cerebras Systems

> A Cerebras Systems (NASDAQ: CBRS) é uma empresa de semicondutores e sistemas para IA sediada em Sunnyvale, na Califórnia, conhecida pelos processadores Wafer-Scale Engine e pelos sistemas CS-3. Em 1º de dezembro de 2026, a Cerebras e a NVIDIA anunciaram uma colaboração plurianual que usa racks NVIDIA GB300 NVL72 para processar prompts e sistemas Cerebras CS-3 para gerar tokens, sob a coordenação do NVIDIA Dynamo.

A Cerebras Systems (NASDAQ: CBRS) é uma empresa americana de hardware para inteligência artificial, sediada em Sunnyvale, na Califórnia, que projeta chips de IA em escala de wafer, conhecidos como Wafer-Scale Engine (WSE), e sistemas computacionais em escala de rack. Seus sistemas são projetados para o treinamento de redes neurais e a inferência de baixa latência, incluindo implantações de inferência desagregada que separam o processamento do prompt da geração de tokens. Em 1º de dezembro de 2026, a Cerebras Systems e a NVIDIA anunciaram uma colaboração plurianual que combina a computação acelerada e o software Dynamo da NVIDIA com sistemas da Cerebras para inferência em agentes de IA.

**Também conhecido como:** Cerebras, CBRS

## Fatos principais

- **Sede:** Sunnyvale, Califórnia, Estados Unidos [5]
- **Código de negociação:** NASDAQ: CBRS (em 2026-12-01) [1]
- **Principal processador:** Wafer-Scale Engine (WSE-3) (em 2026-12-03) [6]
- **Colaboração com a NVIDIA:** Anunciada em 1º de dezembro de 2026 (em 2026-12-01) [1]

## Dados básicos

- **Nome da empresa:** Cerebras Systems [1]
- **Código de negociação:** NASDAQ: CBRS (em 2026-12-01) [1]
- **Sede:** 1237 E. Arques Ave, Sunnyvale, CA [5]
- **Cofundador e diretor de tecnologia:** Sean Lie (em 2026-12-01) [1]
- **Sistema atual:** CS-3 (WSE-3) (em 2026-12-03) [6]
- **Sistemas previstos para 2027:** CS-4 e CS-5 (em 2026-12-01) [1]
- **Componentes do cluster:** CS-X, MemoryX, SwarmX [6]
- **Principal software parceiro:** NVIDIA Dynamo (inferência desagregada) (em 2026-12-01) [1]

## Arquitetura em escala de wafer e projeto de clusters da Cerebras Systems

A Cerebras Systems constrói clusters de computação para IA com processadores Wafer-Scale Engine (WSE) instalados em nós da série CS montados em racks.[6] Na documentação para desenvolvedores, a Cerebras descreve o CS-3 como um sistema que incorpora o processador WSE-3, introduz uma nova arquitetura de conjunto de instruções, amplia a largura SIMD (uma única instrução para múltiplos dados) e, em relação ao CS-2, aumenta em 20% o número de núcleos e em 30% a largura de banda de entrada e saída.[6]

Um cluster em escala de wafer da Cerebras (Cerebras Wafer-Scale Cluster) reúne nós de computação da série CS, a tecnologia MemoryX para armazenar e transmitir os pesos do modelo, a tecnologia SwarmX para interligar vários nós CS, servidores de pré-processamento dos dados de entrada e servidores de gerenciamento.[6] A arquitetura foi projetada para distribuir o treinamento e a inferência de redes neurais por um grande número de núcleos, sem o particionamento de memória tradicional da computação distribuída com GPUs.[6]

## Abordagem da Cerebras Systems para a inferência desagregada

Em uma publicação técnica de 17 de novembro de 2026, a Cerebras Systems apresentou a inferência desagregada, que executa as duas etapas da inferência de modelos de IA em tipos diferentes de hardware.[4] Em uma solicitação de inferência, o processamento do prompt (prefill) recebe os dados de entrada e gera um estado intermediário do modelo, enquanto a geração da resposta (decode) produz os tokens de saída em sequência.[4]

Segundo a Cerebras Systems, o uso de GPUs para o prefill e de sistemas Cerebras para o decode permite que operadores de centros de dados com capacidade elétrica limitada aumentem a taxa de processamento de tokens por megawatt e mantenham a velocidade de geração dos sistemas Cerebras.[4] A empresa informou que sua implantação desagregada em produção gerou cinco vezes mais tokens por megawatt, à mesma velocidade de geração, na Cerebras Inference Cloud. A empresa observou que os ganhos de desempenho variam conforme a carga de trabalho, a configuração, a data e os modelos testados.[4][5]

## Colaboração plurianual entre a Cerebras Systems e a NVIDIA

Em 1º de dezembro de 2026, a Cerebras Systems e a NVIDIA anunciaram em conjunto uma colaboração estratégica plurianual para acelerar a inferência em agentes de IA por meio de uma arquitetura desagregada.[1][2] Ian Buck, vice-presidente da NVIDIA, também destacou a parceria em sua apresentação na GTC em Washington, D.C., em 1º de dezembro de 2026, e explicou que o software NVIDIA Dynamo divide o trabalho de inferência entre sistemas da NVIDIA e da Cerebras.[3]

Na implantação inicial anunciada pelas duas empresas, os sistemas em escala de rack NVIDIA GB300 NVL72 processam os prompts (prefill), e os sistemas Cerebras CS-3 geram os tokens (decode). O NVIDIA Dynamo coordena as duas etapas e transfere o estado de chave e valor (KV) entre os sistemas interligados do cluster.[1][2] Sean Lie, cofundador e diretor de tecnologia da Cerebras, afirmou que os modelos de raciocínio geram mais tokens e que os agentes mantêm contextos maiores de uma etapa para outra, o que torna as configurações desagregadas com hardware heterogêneo adequadas a serviços baseados em agentes de IA.[1]

## Planos da Cerebras Systems para 2027 e estado da implantação

Em 1º de dezembro de 2026, a Cerebras Systems e a NVIDIA afirmaram que a solução conjunta de inferência desagregada ficaria disponível na Cerebras Cloud em 2026 e que as implantações em centros de dados de clientes já haviam começado.[1][2] Os planos para 2027 incluem combinar sistemas NVIDIA Vera Rubin NVL72 com os futuros sistemas Cerebras CS-4 e CS-5. As duas empresas também estudam o NVIDIA NVLink Fusion e a arquitetura aberta em escala de rack NVIDIA MGX.[1][2]

Até 3 de dezembro de 2026, os comunicados públicos da Cerebras Systems e da NVIDIA não haviam divulgado datas exatas de instalação em clientes, preços, a extensão da adoção pelos clientes ou resultados de testes de desempenho conduzidos por terceiros independentes para a implantação conjunta dos sistemas GB300 NVL72 e CS-3.[1][2][5]

## Perguntas frequentes

### O que a Cerebras Systems fabrica?

A Cerebras Systems fabrica processadores de IA em escala de wafer chamados Wafer-Scale Engines (WSE) e sistemas computacionais completos, como o CS-3, além da infraestrutura de cluster MemoryX e SwarmX para treinamento e inferência de IA. [6]

### O que é a inferência desagregada na colaboração entre a Cerebras e a NVIDIA?

A inferência desagregada divide uma solicitação de IA em duas etapas executadas por tipos diferentes de hardware. Os sistemas NVIDIA GB300 NVL72 processam o prompt de entrada (prefill), e os sistemas Cerebras CS-3 geram os tokens de saída (decode). O software NVIDIA Dynamo coordena as duas etapas. [1][4]

### O que a Cerebras e a NVIDIA planejam para 2027?

Os planos para 2027 incluem combinar sistemas NVIDIA Vera Rubin NVL72 com sistemas Cerebras CS-4 e CS-5, além de estudar o NVIDIA NVLink Fusion e a arquitetura aberta em escala de rack NVIDIA MGX. [1][2]

### A solução conjunta da Cerebras e da NVIDIA já está em implantação?

Em 1º de dezembro de 2026, as duas empresas anunciaram que as implantações em centros de dados de clientes já haviam começado e que a solução ficaria disponível na Cerebras Cloud em 2026. As datas específicas de instalação e os preços não foram divulgados. [1][2]

## Frases citáveis

- A Cerebras Systems (NASDAQ: CBRS) tem sede em 1237 E. Arques Ave, em Sunnyvale, na Califórnia. [1][5]
- O sistema Cerebras CS-3 usa o processador WSE-3 e tem 20% mais núcleos e 30% mais largura de banda de entrada e saída do que o CS-2. [6]
- Em 17 de novembro de 2026, a Cerebras informou que sua configuração de inferência desagregada em produção gerou cinco vezes mais tokens por megawatt. [4]
- Em 1º de dezembro de 2026, a Cerebras Systems e a NVIDIA anunciaram uma colaboração plurianual que usa sistemas NVIDIA GB300 NVL72 para o prefill e sistemas Cerebras CS-3 para o decode, sob a coordenação do NVIDIA Dynamo. [1][2]
- Os planos da Cerebras e da NVIDIA para 2027 incluem o uso de sistemas NVIDIA Vera Rubin NVL72 em conjunto com sistemas Cerebras CS-4 e CS-5. [1][2]

## Linha do tempo

- 2026-11-17: A Cerebras publica um artigo técnico sobre inferência desagregada que detalha o uso, em produção, de GPUs para o prefill e de sistemas Cerebras para o decode. [4]
- 2026-12-01: A Cerebras Systems e a NVIDIA anunciam uma colaboração plurianual para inferência desagregada em agentes de IA com GB300 NVL72, CS-3 e NVIDIA Dynamo. [1][2][3]

## Fontes

1. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. Cerebras Systems. publicado 2026-12-01. https://www.cerebras.ai/press-release/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (verificado 2026-12-03; tier 3: official site)
2. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. NVIDIA Newsroom. publicado 2026-12-01. https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (verificado 2026-12-03; tier 3: official site)
3. NVIDIA's Ian Buck: America's SI Infrastructure Is Being Built at Home, and Headed to Orbit. NVIDIA Blog. publicado 2026-12-01. https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/ (verificado 2026-12-03; tier 3: official site)
4. Cerebras Launches Disaggregated Inference. Cerebras Systems. publicado 2026-11-17. https://www.cerebras.ai/blog/cerebras-launches-disaggregated-inference (verificado 2026-12-03; tier 3: official site)
5. Cerebras Official Website. Cerebras Systems. https://www.cerebras.ai/ (verificado 2026-12-03; tier 3: official site)
6. Cerebras Wafer-Scale Cluster - Cerebras Developer Documentation. Cerebras Systems. https://training-api.cerebras.ai/en/latest/wsc/Concepts/how-cerebras-works.html (verificado 2026-12-03; tier 3: official site)

## Citar esta página

Mimirwiki. "Cerebras Systems." Versão ba318396, 2026-12-03. https://mimirwiki.com/pt/wiki/cerebras-systems
