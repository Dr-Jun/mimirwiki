---
title: "Inkling 2 Mini"
subtitle: "Modelo de visão e linguagem com pesos abertos da Thinking Machines Lab, baseado em uma mistura de especialistas com iterações e projetado para inferência local em notebooks e estações de trabalho"
canonical_url: https://mimirwiki.com/pt/wiki/inkling-2-mini
language: pt
page_class: entity
revision_sha256: 3d36c7e8607b3a9f071160e9f483e7b6aaf3006b6b1bdb424773d25300db6598
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/pt/wiki/inkling-2-mini.md
  txt: https://mimirwiki.com/pt/wiki/inkling-2-mini.txt
  json: https://mimirwiki.com/pt/wiki/inkling-2-mini.json
  jsonld: https://mimirwiki.com/pt/wiki/inkling-2-mini.jsonld
translations:
  en: https://mimirwiki.com/wiki/inkling-2-mini
  ko: https://mimirwiki.com/ko/wiki/inkling-2-mini
  ja: https://mimirwiki.com/ja/wiki/inkling-2-mini
  zh: https://mimirwiki.com/zh/wiki/inkling-2-mini
  es: https://mimirwiki.com/es/wiki/inkling-2-mini
  de: https://mimirwiki.com/de/wiki/inkling-2-mini
  fr: https://mimirwiki.com/fr/wiki/inkling-2-mini
  ru: https://mimirwiki.com/ru/wiki/inkling-2-mini
  it: https://mimirwiki.com/it/wiki/inkling-2-mini
  hi: https://mimirwiki.com/hi/wiki/inkling-2-mini
  ar: https://mimirwiki.com/ar/wiki/inkling-2-mini
---

# Inkling 2 Mini

> Lançado em 20 de novembro de 2026 sob a licença Apache 2.0, o Inkling 2 Mini (`thinkingmachines/Inkling-2-Mini`) é um modelo de visão e linguagem com MoE iterativa, 26,4 bilhões de parâmetros, 3,4 bilhões de parâmetros ativos distintos, 5,4 bilhões de ativações efetivas por token e contexto de 1 milhão de tokens. Treinado nativamente em NVFP4/MXFP8, ocupa cerca de 20 GB e obteve 48,2% no DeepSWE v1.1 e 20,1 no AAv5. As implementações da comunidade incluem a configuração TensorFold v3 para DGX Spark do Mia's AI Lab e uma quantização EXL3 de 10,10 GB e 2,5 bits por peso.

Inkling 2 Mini é um modelo de visão e linguagem com pesos abertos lançado em 20 de novembro de 2026 pela Thinking Machines Lab, empresa de pesquisa em inteligência artificial liderada por Mira Murati, ex-diretora de tecnologia da OpenAI. Baseado em uma arquitetura Transformer de mistura de especialistas (MoE) com iterações, 24 camadas e 26,4 bilhões de parâmetros no total, o modelo executa as 12 camadas intermediárias três vezes por token. Isso resulta em 48 aplicações de camadas e 5,4 bilhões de ativações efetivas de pesos por token, a partir de 3,4 bilhões de parâmetros ativos distintos. O modelo roda localmente com cerca de 20 GB em precisão mista (NVFP4/MXFP8) e é distribuído sob a licença Apache 2.0.

**Também conhecido como:** Inkling 2 Mini, Thinking Machines Lab, Transformer com iterações, Mistura de especialistas, IA com pesos abertos, Modelo de linguagem de grande porte local (LLM local)

## Fatos principais

- **Data de lançamento e licença:** 20 de novembro de 2026, sob a licença Apache 2.0, acompanhada de uma Política de Uso Aceitável [1]
- **Arquitetura:** MoE com iterações e 24 camadas (48 aplicações de camadas, com roteamento para 8 de 128 especialistas SwiGLU) [2]
- **Contagem de parâmetros:** 26,4 bilhões no total, 3,4 bilhões de parâmetros ativos distintos e 5,4 bilhões de ativações efetivas por token [1]
- **Precisão nativa e tamanho:** NVFP4 nas primeiras 20 camadas e MXFP8 nas últimas 4 camadas. Checkpoint de cerca de 20 GB (17,5 GB em GGUF de 4 bits) [3]
- **Principais resultados de avaliação:** 48,2% no DeepSWE v1.1, 79,2% no SWE-bench Verified, 77,9% no SWE-bench Pro v2 Hard e 20,1 no AAv5 [1]

## Dados básicos

- **Desenvolvedor:** Thinking Machines Lab [1]
- **Data de lançamento:** 20 de novembro de 2026 [1]
- **Identificador do modelo:** thinkingmachines/Inkling-2-Mini [2]
- **Modelo complementar de pesquisa:** thinkingmachines/TML-d24-varloop-research (de 1 a 5 passagens pelo núcleo iterativo) [2]
- **Arquitetura:** Transformer de mistura esparsa de especialistas com iterações (24 camadas físicas e 48 lógicas) [2]
- **Parâmetros:** 26,4 bilhões no total / 3,4 bilhões de parâmetros ativos distintos / 5,4 bilhões de ativações efetivas de pesos por token [1]
- **Janela de contexto:** 1.000.000 de tokens [5]
- **Modalidades:** Entrada de texto e imagens, saída de texto [5]
- **Precisão numérica:** NVFP4 nativo nas camadas 0 a 19 e MXFP8 nativo nas camadas 20 a 23 [1]
- **Requisitos de memória:** Checkpoint nativo de cerca de 20 GB (32 GB de RAM ou VRAM recomendados, ou 17 a 18 GB para GGUF de 4 bits) [5]
- **Preços da API oficial:** US$ 0,15 por milhão de tokens de entrada, US$ 0,50 por milhão de tokens de saída e US$ 0,015 por milhão de tokens atendidos pelo cache (na Tinker) [4]
- **Licença:** Apache 2.0, acompanhada da Política de Uso Aceitável do Modelo [5]

## Visão geral e arquitetura de mistura de especialistas com iterações

A Thinking Machines Lab, empresa de pesquisa em inteligência artificial sediada em São Francisco e fundada e liderada por Mira Murati, ex-diretora de tecnologia da OpenAI, lançou o Inkling 2 Mini em 20 de novembro de 2026 como um modelo de visão e linguagem com pesos abertos, voltado à execução local em notebooks e estações de trabalho e ao uso por agentes autônomos de programação.[1][3] Derivado da série principal de modelos usada pela Thinking Machines para prever o desempenho em diferentes escalas e posicionado abaixo do Inkling 2 Small, de maior porte, o Inkling 2 Mini é licenciado sob a Apache 2.0, acompanhada de uma Política de Uso Aceitável do Modelo, e aceita entradas multimodais de texto e imagens em uma janela de contexto de 1 milhão de tokens.[1][2][5]

O Inkling 2 Mini adota um Transformer de mistura de especialistas (MoE) com iterações para reduzir a dependência de longas transcrições da cadeia de pensamento (CoT) ou de um número maior de parâmetros.[1][2][3] O decodificador de texto armazena 24 camadas físicas com dimensão interna de 2.304 (metade dos 4.608 do Inkling 2 Small) e largura intermediária de 1.152 nos especialistas. A cada aplicação de uma camada, o decodificador encaminha cada token a 8 dos 128 especialistas SwiGLU (em comparação com 8 de 384 especialistas no Inkling 2 Small).[2] As 24 camadas físicas são organizadas em quatro blocos de seis camadas, que totalizam 48 aplicações lógicas de camadas por token.[1][2]

- **Bloco inicial (camadas 0 a 5)**. É executado uma vez por token para projetar os embeddings em representações internas.[1][2]
- **Blocos centrais iterativos (camadas 6 a 17)**. Os dois blocos intermediários de seis camadas realizam três passagens consecutivas por token, reutilizando os mesmos pesos armazenados (`6 + 3 * 12 + 6 = 48` aplicações de camadas).[1][2] Em estudos internos de escalabilidade com 28 avaliações, repetir as 12 camadas intermediárias superou a repetição das 12 camadas finais em 27 tarefas, com um ganho na função de perda equivalente a um aumento de 1,51 a 1,91 vezes no volume de computação na etapa 2.000 do treinamento. Para atingir a mesma perda em registros de execução de agentes com 512 mil tokens, um modelo de referência sem iterações precisou de 140% mais computação na inferência.[1][3]
- **Bloco final (camadas 18 a 23)**. É executado uma vez por token para decodificar a representação interna refinada.[1][2]

Cada bloco de seis camadas contém cinco camadas de atenção com janela deslizante de 1.024 tokens e uma camada de atenção plena com convoluções curtas dinâmicas para chaves e valores, 24 cabeças de consulta, 8 cabeças de chave e valor, logits aprendidos de posição relativa, um sorvedouro de atenção aprendido (attention sink) e um mecanismo de controle da saída.[2] As três passagens pelas camadas 6 a 17 reutilizam os mesmos pesos, e cada uma das 48 aplicações de camada mantém seu próprio cache de chaves e valores (KV) e seu próprio estado de convolução curta.[2] Para transmitir informações entre iterações, o Inkling 2 Mini implementa resíduos de atenção com base na formulação publicada pela equipe Kimi em 2026. Cada passagem pelo núcleo iterativo começa com a saída do bloco inicial. A segunda e a terceira passagens também aplicam atenção a dois blocos residuais da passagem anterior, as chamadas "mensagens entre passagens". Para isso, usam consultas aprendidas e quatro mecanismos de controle de posto 64, que incorporam a mensagem anterior às entradas de consulta, chave, valor e MoE.[1][2]

Ao todo, o Inkling 2 Mini contém 26,4 bilhões de parâmetros físicos, ativa 3,4 bilhões de parâmetros distintos em uma única passagem (3,1 bilhões de pesos distintos por token de texto) e realiza 5,4 bilhões de ativações efetivas de pesos por token ao longo das três passagens iterativas.[1][4][5]

## Poda de especialistas, recuperação por destilação e treinamento nativo em NVFP4

Para acomodar uma arquitetura de raciocínio com desempenho de ponta em cerca de 20 GB de memória, capacidade disponível em notebooks de consumo, a Thinking Machines modificou seu processo principal de treinamento. A empresa podou especialistas durante o treinamento e adotou formatos numéricos nativos de baixa precisão.[1][3]

1. **Poda de dois terços dos especialistas e recuperação por destilação**. A partir de um checkpoint mais amplo da série principal, com 384 especialistas por camada, a Thinking Machines eliminou dois terços dos especialistas, reduzindo o total a 128 por camada.[1][2][3] Em seguida, a rede podada passou por uma etapa de recuperação por destilação com 1 trilhão de tokens de um modelo Inkling interno de maior porte, seguida de ajuste fino supervisionado (SFT) e aprendizado por reforço (RL) com 2,2 trilhões de tokens.[3] 2. **Precisão nativa NVFP4 e MXFP8**. Como a quantização após o treinamento pode reduzir a precisão dos agentes de programação, a Thinking Machines treinou e disponibilizou as primeiras 20 camadas físicas em NVFP4 de 4 bits e as quatro últimas em MXFP8 de 8 bits.[1][3] Os pesos distribuídos usam os mesmos formatos numéricos do treinamento. O checkpoint original em precisão mista requer cerca de 20 GB de memória e evita a perda associada à quantização após o treinamento.[3][5] 3. **Esforço de raciocínio configurável por valor numérico**. O modelo de formatação de conversas aceita o parâmetro `reasoning_effort` como um nível nomeado ou um número de ponto flutuante no intervalo contínuo de `0.0` a `0.99`. O valor é inserido no prompt como uma mensagem de sistema. Os níveis são `none` (`0.0`), `minimal` (`0.1`), `low` (`0.2`), `medium` (`0.7`), `high` (`0.9`, padrão), `xhigh` (`0.99`) e `max` (`0.99`).[2] Mesmo na configuração mínima, parte do raciocínio interno permanece ativa.[5]

## Desempenho em avaliações e eficiência energética

Em 48 avaliações padronizadas que compararam modelos com pesos abertos de menos de 100 bilhões de parâmetros e incluíram o Qwen3.8-27B denso da Alibaba, o Gemma 4 31B da Google DeepMind, o Muse Glimmer da Meta e o Nemotron 3.5 Super VL da NVIDIA, de 124,5 bilhões de parâmetros, o Inkling 2 Mini ficou em primeiro lugar em 32 avaliações.[1][2] No Artificial Analysis Intelligence Index v5.0 (AAv5), o Inkling 2 Mini obteve 20,1 pontos, empatando com o Qwen3.8-27B denso. Usou cerca de um quinto dos parâmetros ativos e aproximadamente 1/2,8 do volume total de computação (parâmetros ativos multiplicados pelo número de tokens). O tempo decorrido por tarefa foi cerca de um quarto (9,0 minutos contra 38,2 minutos) e o custo, cerca de um sexto (US$ 0,59 contra US$ 3,53, às tarifas da API oficial Tinker da Thinking Machines de US$ 0,15 por milhão de tokens de entrada, US$ 0,50 por milhão de tokens de saída e US$ 0,015 por milhão de tokens atendidos pelo cache).[1][3][4]

| Avaliação | Categoria | Inkling 2 Mini (5,4 bi efetivos / 26,4 bi) | Qwen3.8-27B (27 bi, denso) | Gemma 4 31B (30,7 bi, denso) | Muse Glimmer (30 bi, denso) | Nemotron 3.5 Super VL (12 bi / 124,5 bi) |
| --- | --- | --- | --- | --- | --- | --- |
| AA Intelligence Index v5.0 | Inteligência agregada | 20,1 (1º lugar, empate) | 20,1 (1º lugar, empate) | 4,4 | 6,3 | 13,6 |
| Vals Index v2.2 | Desempenho agregado em tarefas empresariais e de programação | 46,5% | - | - | - | 29,8% |
| DeepSWE v1.1 | Engenharia de software com agentes | 48,2% | 42,2% | 0,3% | 4,4% | 24,7% |
| SWE-bench Pro v2 (Hard) | Engenharia de software de alta dificuldade (51 tarefas) | 77,9% | 73,8% | 14,2% | 44,3% | 44,1% |
| SWE-bench Verified | Engenharia de software apenas com Bash | 79,2% | 77,8% | 46,1% | 76,0% | 71,1% |
| FrontierCode v2.0 | Integração de pull requests em projetos de código aberto | 15,1% | 14,9% | 0,0% | 1,5% | 6,1% |
| Terminal Bench v4.0 | Execução de tarefas no terminal por agentes | 5,6% (1º lugar, empate) | 5,6% (1º lugar, empate) | 0,0% | 0,5% | 0,0% |
| BrowseComp | Navegação na web por agentes (com compactação) | 79,0% | 61,6% | 37,0% | 63,9% | 78,9% |
| DeepSearchQA | Respostas a perguntas com busca aprofundada | 85,3% | 79,7% | 61,7% | 74,6% | 77,7% |
| MCP Atlas Public | Uso de ferramentas do Model Context Protocol | 82,7% | 77,3% | 54,2% | 75,5% | 67,7% |
| OmniDocBench v1.6 | Compreensão visual de documentos | 92,8% | 91,5% | 82,5% | 90,4% | 77,9% |
| LongBench v2 | Raciocínio com contexto longo | 66,9% | 52,3% | 52,9% | 33,1% | 62,1% |
| AA-Omniscience v1.1 | Exatidão factual a partir dos parâmetros / ausência de alucinações | -8,6 (63,4%) | -6,4 (71,4%) | -48,5 (14,5%) | -32,2 (16,4%) | -2,9 (69,5%) |

Em testes de eficiência energética realizados por pesquisadores do Hazy Research Lab e do Scaling Intelligence Lab da Universidade Stanford, com a metodologia Intelligence per Watt em um NVIDIA DGX Spark de 128 GB, o Inkling 2 Mini, executado em MXFP8 com esforço de raciocínio baixo, atingiu 0,703 unidade de inteligência por joule. O resultado superou os do Qwen3.6-35B-A3B (0,430 em NVFP4), do Gemma-4-26B-A4B (0,159 em NVFP4) e do Qwen3.5-27B (0,036 em INT4).[1][3]

As iterações aumentam a computação sequencial dedicada ao raciocínio por token sem ampliar o número total de parâmetros armazenados. Assim, a recuperação de fatos a partir dos parâmetros continua limitada à capacidade dos 26,4 bilhões de pesos do modelo. No AA-Omniscience v1.1, o Inkling 2 Mini obteve -8,6, com taxa de respostas sem alucinações de 63,4%, abaixo de modelos mais densos quando as ferramentas de busca estão desativadas.[1][3] O modelo também fica atrás do Qwen3.8-27B no cumprimento de restrições em conversas com múltiplos turnos (50,0% no MultiChallenge e 33,4% no ComplexConstraints v1.1) e pode repetir ciclos de raciocínio durante sessões prolongadas de depuração.[1][5]

## Monitoramento da cadeia de pensamento e pesquisa com iterações variáveis

Uma questão central de segurança em IA relativa aos Transformers com iterações é se realizar múltiplas passagens recorrentes no espaço latente dificulta o monitoramento da cadeia de pensamento (CoT), pois permite que o modelo raciocine sem expressar esse processo em texto.[1][3] Para viabilizar estudos sistemáticos de supervisão, a Thinking Machines lançou um checkpoint complementar de pesquisa com iterações variáveis, `thinkingmachines/TML-d24-varloop-research`, treinado para executar de 1 a 5 passagens pelas 12 camadas intermediárias. O número de passagens pode ser ajustado no momento da inferência por meio de `text_config={"loop_num_passes": N}`. A empresa também firmou parcerias com a National Deep Inference Fabric (NDIF) e a Goodfire para estudos de interpretabilidade mecanística.[1][2][3]

Nos experimentos da Thinking Machines sobre o monitoramento do modelo com iterações variáveis, foram observados os seguintes resultados.[1][3]

- **Ampliação do horizonte de raciocínio latente sem CoT visível**. Quando o modelo foi impedido de produzir tokens visíveis da cadeia de pensamento, seu horizonte temporal efetivo para resolver tarefas mais que dobrou, de 16 segundos com uma passagem para 37 segundos com três. A precisão em tarefas de raciocínio sequencial continuou a melhorar até 10 passagens, o dobro da profundidade máxima usada no treinamento.[1][3]
- **Compressão e legibilidade da CoT**. À medida que o número de passagens aumentou, as transcrições visíveis da cadeia de pensamento ficaram mais de 50% mais curtas. Avaliadores humanos e automatizados constataram que os registros restantes continuaram legíveis e fiéis.[1][3]
- **Avaliações de sabotagem e comportamento indevido**. A inclusão de passagens recorrentes não produziu tendência de aumento na sabotagem dissimulada por agentes no benchmark de controle LinuxArena.[1][3] Em avaliações internas de segurança, o Inkling 2 Mini registrou taxas de comportamento indevido geral (9,8%), comportamento indevido dissimulado (8,3%) e ações destrutivas (10,2%) inferiores às do Gemma 4 31B, do Muse Glimmer, do Qwen3.8-27B e do Nemotron 3.5 Super VL. O modelo também obteve 89,5% no FORTRESS (avaliação adversarial) e 97,8% no StrongREJECT.[1]

## Execução local, requisitos de hardware e ecossistema de inferência

Desde o lançamento, o Inkling 2 Mini contou com suporte à inferência em ambientes de execução locais e na nuvem. Entre eles estavam a plataforma Tinker da Thinking Machines, a biblioteca `transformers` da Hugging Face (`AutoModelForMultimodalLM`), `llama.cpp` e Llama App, LM Studio, Unsloth Desktop, MLX em Apple Silicon, Ollama, EXO e SGLang para GPUs de data centers. O lançamento também incluiu um modelo auxiliar DSpark para decodificação especulativa.[1][2][3][5][6] A Thinking Machines demonstrou o modelo rodando inteiramente offline, em modo avião, em um MacBook Pro com chip Apple M5 Pro e 48 GB de memória unificada. Nessa demonstração, o modelo criou em poucos minutos um simulador de voo 3D jogável e, simultaneamente, controlou 20 moradores virtuais autônomos e persistentes na simulação da cidade de "Thinkyville".[1][3]

| Quantização / formato | Tamanho aproximado do arquivo | RAM / VRAM mínima | Observações e compatibilidade |
| --- | --- | --- | --- |
| Precisão mista original (NVFP4 + MXFP8) | ~20,0 GB | 32 GB recomendados | Precisão nativa de treinamento, indicada para Macs com Apple Silicon e pelo menos 32 GB de memória ou GPUs com pelo menos 32 GB de VRAM |
| GGUF de 8 bits (`UD-Q8_K_XL` / `Q8_0`) | ~24,0 GB | 24 GB | Equivalente sem perdas à versão de precisão integral para llama.cpp e Unsloth |
| GGUF de 4 bits (`UD-Q4_K_XL` / `IQ4_NL`) | 17,5 a 17,6 GB | 17 a 18 GB | Quantização GGUF recomendada para execução local, requer cerca de 18 GB de memória do sistema |
| GGUF dinâmico de 3, 2 ou 1 bit | 9,0 a 15,0 GB | 9 a 15 GB | GGUFs Unsloth Dynamic 3.0 para notebooks de consumo com 16 GB |
| Projetor visual (`mmproj-F16.gguf`) | +639 MB | +0,7 GB | Projetor adicional necessário para entradas multimodais de imagens e documentos em GGUF |

Para execução local com GGUF em `llama.cpp` ou Unsloth, os parâmetros de amostragem recomendados são `temperature = 1.0`, `top_p = 1.0`, `top_k = 0` e `min_p = 0.0`. A execução requer uma versão que dê suporte à organização das camadas em iterações e a fatores de escala NVFP4 por especialista, como `ggml-org/Inkling-2-Mini-GGUF` ou `unsloth/Inkling-2-Mini-GGUF`.[2][6]

## Implementações comunitárias do Inkling 2 Mini com DGX Spark TensorFold v3 e EXL3 de 10,10 GB

Após o lançamento oficial do **Inkling 2 Mini**, desenvolvedores independentes publicaram configurações otimizadas para inferência local e checkpoints derivados compactados. Essas implementações ilustram as diferenças entre os pesos originais, o tamanho do arquivo em disco, o consumo de memória durante a execução e a taxa de processamento em diferentes configurações de hardware.[7][8][9][11]

- **NVIDIA DGX Spark com o motor Zig do TensorFold (Mia's AI Lab, configuração v3, 29 de novembro de 2026)**. A configuração é voltada a um único NVIDIA DGX Spark (GB10, 128 GB de memória unificada), usando o motor Zig/CUDA do TensorFold com 49 patches, cache KV em FP8, processamento visual nativo em CUDA e o modelo auxiliar `Inkling-2-Mini-DFlash2` da Inco AI para decodificação especulativa, com 8 fluxos simultâneos de 262.144 tokens.[7][8][10] Nos testes de prosa `sparkDash` do responsável pela publicação (temperatura 0,7, raciocínio ativado e top_k 20), a configuração registrou **72,5 tok/s** com 1 fluxo, **229,9 tok/s** no agregado com 8 fluxos (30,5 tok/s por fluxo) e **5.624,8 tok/s** no processamento inicial de um prompt de 32 mil tokens, usando um checkpoint derivado local `Inkling-2-Mini-Derisked`. Segundo a publicação, o checkpoint original padrão atinge cerca de **69 tok/s** com 1 fluxo nas mesmas condições.[7][8]
- **Quantização derivada EXL3 de 10,10 GB (`grant-ai/Inkling-2-Mini-EXL3`, atualizada em 29 de novembro de 2026)**. A versão comprime os especialistas do MoE de 26,4 bilhões de parâmetros para `2.49 bpw` em EXL3 e reúne, em um pacote completo de **10,10 GB (9,41 GiB)**, os pesos densos e de visão em Block-FP8 e um modelo auxiliar DFlash2 em NVFP4.[9][11] Nos testes do responsável pela publicação em um Apple Silicon **M5 Ultra (64 núcleos)**, com o raciocínio ativado, a decodificação em um único fluxo atingiu **259,8 tok/s** em código, **156,5 tok/s** em prosa e **182,7 tok/s** no conjunto dos testes. Com 8 fluxos, o resultado agregado foi de **556,3 tok/s**.[9]

O tamanho do arquivo do checkpoint compactado difere do pico de uso de memória durante a execução, que inclui os caches KV e as ativações. Esses componentes crescem conforme a extensão do contexto e o número de fluxos simultâneos.[7][11] Em **30 de novembro de 2026**, ainda faltava confirmação independente para essas versões derivadas por meio de reproduções controladas com prompts e hardware idênticos, medições do pico de uso de memória durante a execução e comparações abrangentes da qualidade em tarefas de aplicação.[8][9]

## Perguntas frequentes

### Como funciona a arquitetura Transformer com iterações do Inkling 2 Mini?

O Inkling 2 Mini divide o decodificador em quatro blocos de seis camadas. O primeiro bloco (camadas 0 a 5) é executado uma vez, os dois blocos intermediários (camadas 6 a 17) são executados três vezes em sequência com os mesmos pesos armazenados, e o bloco final (camadas 18 a 23) é executado uma vez. Mensagens de resíduos de atenção, moduladas por mecanismos de controle, transmitem informações intermediárias de uma iteração para a seguinte. Com 24 camadas armazenadas, 26,4 bilhões de parâmetros no total e 3,4 bilhões de parâmetros ativos distintos, o modelo realiza 48 aplicações de camadas e 5,4 bilhões de ativações efetivas de pesos por token. [2]

### Que hardware é necessário para executar o Inkling 2 Mini localmente?

O checkpoint original em precisão mista, treinado nativamente em NVFP4 de 4 bits e MXFP8 de 8 bits, ocupa cerca de 20 GB. Para essa versão, a Thinking Machines Lab recomenda pelo menos 32 GB de memória unificada em Macs com Apple Silicon ou 32 GB de VRAM na GPU. Com quantizações GGUF de 4 bits, como UD-Q4_K_XL ou IQ4_NL, de aproximadamente 17,5 a 17,6 GB, o modelo pode rodar em sistemas com 16 a 18 GB de RAM usando LM Studio, llama.cpp ou Unsloth Desktop. O GGUF de 8 bits sem perdas requer 24 GB. [5]

### Como o Inkling 2 Mini se compara ao Qwen3.8-27B?

No Artificial Analysis Intelligence Index v5.0, o Inkling 2 Mini empata com o Qwen3.8-27B denso da Alibaba, com 20,1 pontos. Ele supera o Qwen em avaliações de programação e busca com agentes, como DeepSWE v1.1 (48,2% contra 42,2%), SWE-bench Verified (79,2% contra 77,8%) e BrowseComp (79,0% contra 61,6%). Com 5,4 bilhões de ativações efetivas de parâmetros por token, ante 27 bilhões no Qwen denso, o Inkling 2 Mini usa aproximadamente 1/2,8 do volume de computação, conclui as tarefas do Intelligence Index em cerca de um quarto do tempo (9,0 contra 38,2 minutos) e custa cerca de um sexto por tarefa (US$ 0,59 contra US$ 3,53). O Qwen3.8-27B obtém pontuações mais altas na recuperação de fatos a partir dos parâmetros sem auxílio de ferramentas (AA-Omniscience) e no cumprimento de instruções com múltiplas restrições em conversas. [4]

### O que é o modelo TML-d24-varloop-research lançado junto com o Inkling 2 Mini?

O TML-d24-varloop-research é um checkpoint de pesquisa com pesos abertos que compartilha a arquitetura MoE de 24 camadas do Inkling 2 Mini. Foi treinado para aceitar um número variável de passagens pelas 12 camadas intermediárias, de 1 a 5, e testado com até 10. O número de passagens é definido pelo parâmetro de configuração `loop_num_passes`. A Thinking Machines Lab lançou o modelo para que pesquisadores de segurança e interpretabilidade possam medir como as passagens recorrentes no espaço latente afetam o comprimento da cadeia de pensamento, a capacidade de monitorá-la e a profundidade do raciocínio. [2]

### Como a configuração TensorFold v3 para DGX Spark e a versão EXL3 de 10,10 GB diferem do checkpoint original do Inkling 2 Mini?

O checkpoint original usa NVFP4/MXFP8 e ocupa cerca de 20 GB. A configuração v3 do Mia's AI Lab executa o Inkling 2 Mini em um único NVIDIA DGX Spark de 128 GB com o motor Zig do TensorFold e o modelo auxiliar DFlash2. Nos testes de prosa, registrou 72,5 tok/s com um fluxo e 229,9 tok/s com oito fluxos. A versão EXL3 da grant-ai compacta o modelo e o modelo auxiliar incluído em 10,10 GB em disco. Esse tamanho difere do pico de uso de memória em execução. [7][8][9][11]

## Frases citáveis

- A Thinking Machines Lab lançou o Inkling 2 Mini em 20 de novembro de 2026, sob licença Apache 2.0, como um modelo de visão e linguagem com mistura de especialistas e iterações, 26,4 bilhões de parâmetros e janela de contexto de 1 milhão de tokens. [1][2][5]
- As 24 camadas físicas do decodificador do Inkling 2 Mini realizam 48 aplicações lógicas de camadas por token. As camadas 0 a 5 são executadas uma vez, as camadas 6 a 17 são executadas três vezes com pesos compartilhados e mensagens de resíduos de atenção entre passagens, e as camadas 18 a 23 são executadas uma vez. O resultado é de 3,4 bilhões de parâmetros ativos distintos e 5,4 bilhões de ativações efetivas de pesos por token. [1][2][5]
- A compactação do modelo envolveu a poda de dois terços dos especialistas (de 384 para 128 por camada), a destilação com 1 trilhão de tokens de um modelo Inkling maior para recuperar o desempenho, o aprendizado por reforço com 2,2 trilhões de tokens e o treinamento nativo das primeiras 20 camadas em NVFP4 e das últimas 4 em MXFP8. O modelo ocupa cerca de 20 GB. [1][2][3]
- Nas avaliações padronizadas, o Inkling 2 Mini lidera entre os modelos com pesos abertos de menos de 100 bilhões de parâmetros no DeepSWE v1.1 (48,2%), no SWE-bench Pro v2 Hard (77,9%), no SWE-bench Verified (79,2%), no BrowseComp (79,0%), no DeepSearchQA (85,3%) e no OmniDocBench v1.6 (92,8%). No Artificial Analysis Intelligence Index v5.0, empata com o Qwen3.8-27B, com 20,1 pontos. [1][3][4]
- Na avaliação Intelligence per Watt da Universidade Stanford, em um NVIDIA DGX Spark, o Inkling 2 Mini obteve 0,703 unidade de inteligência por joule, superando o Qwen3.6-35B-A3B (0,430), o Gemma-4-26B-A4B (0,159) e o Qwen3.5-27B (0,036). [1][3]
- Experimentos com o checkpoint complementar de iterações variáveis (TML-d24-varloop-research) mostraram que passar de uma para três iterações ampliou de 16 para 37 segundos o horizonte de raciocínio sem CoT visível. A legibilidade da cadeia de pensamento foi preservada, e os testes não detectaram aumento de sabotagem por agentes. [1][2][3]
- As implementações comunitárias divulgadas em 29 de novembro de 2026 incluem a configuração TensorFold v3 para DGX Spark do Mia's AI Lab (72,5 tok/s com um fluxo e 229,9 tok/s com oito fluxos em testes de prosa com um checkpoint Derisked, e cerca de 69 tok/s com o checkpoint original) e a versão EXL3 de 10,10 GB e 2,5 bits por peso da grant-ai, testada em um M5 Ultra. [7][8][9]

## Linha do tempo

- 2018: Dehghani e colaboradores publicam Universal Transformers, estabelecendo conceitos fundamentais de camadas recorrentes de Transformer com compartilhamento de pesos, citados pela Thinking Machines Lab. [1]
- 2026-11-20: A Thinking Machines Lab lança o Inkling 2 Mini e o checkpoint complementar TML-d24-varloop-research sob a licença Apache 2.0, com suporte desde o primeiro dia em Transformers, llama.cpp, MLX, SGLang, LM Studio e Unsloth. [1]
- 2026-11-21: Análises independentes de desempenho confirmam que o Inkling 2 Mini integra a fronteira de Pareto do Artificial Analysis Intelligence Index v5.0, com pontuação de 20,1. [3]
- 2026-11-29: O Mia's AI Lab publica a configuração TensorFold v3 para DGX Spark, e a grant-ai atualiza sua versão derivada do Inkling 2 Mini, em EXL3, com 10,10 GB e 2,5 bits por peso. [8][9]

## Fontes

1. Introducing Inkling 2 Mini - Thinking Machines Lab. Thinking Machines Lab. publicado 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (verificado 2026-11-30; tier 3: official site)
2. Welcome Inkling 2 Mini, Cutting-edge Performance for your Local Setup. Hugging Face. publicado 2026-11-20. https://huggingface.co/blog/inkling2mini (verificado 2026-11-30; tier 3: official site)
3. thinkingmachines/Inkling-2-Mini - Hugging Face Model Card. Thinking Machines Lab (Hugging Face). publicado 2026-11-20. https://huggingface.co/thinkingmachines/Inkling-2-Mini (verificado 2026-11-30; tier 3: official site)
4. Thinking Machines has released Inkling 2 Mini, an open weights looped transformer. Artificial Analysis. publicado 2026-11-20. https://artificialanalysis.ai/articles/inkling-2-mini (verificado 2026-11-30; tier 2: academic or news)
5. Inkling 2 Mini - LM Studio Model Directory. Element Labs (LM Studio). https://lmstudio.ai/models/inkling-2-mini (verificado 2026-11-30; tier 3: official site)
6. Inkling 2 Mini - Run Locally Guide | Unsloth Documentation. Unsloth. https://unsloth.ai/docs/models/inkling-2-mini (verificado 2026-11-30; tier 3: official site)
7. Inkling 2 Mini on one DGX Spark with TensorFold's Zig engine. Mia's AI Lab. https://mia-ai.net/models/Inkling-2-Mini-DGX-Spark-TensorFold (verificado 2026-11-30; tier 2: academic or news)
8. MiaAI-Lab/Inkling-2-Mini-DGX-Spark-TensorFold (Recipe v3 Performance). GitHub (MiaAI-Lab). publicado 2026-11-29. https://github.com/MiaAI-Lab/Inkling-2-Mini-DGX-Spark-TensorFold#performance (verificado 2026-11-30; tier 2: academic or news)
9. grant-ai/Inkling-2-Mini-EXL3 - Hugging Face. grant-ai (Hugging Face). publicado 2026-11-29. https://huggingface.co/grant-ai/Inkling-2-Mini-EXL3 (verificado 2026-11-30; tier 2: academic or news)
10. DGX Spark User Guide. NVIDIA. https://docs.nvidia.com/dgx/dgx-spark/ (verificado 2026-11-30; tier 3: official site)
11. Quantization concepts - Transformers Documentation. Hugging Face. https://huggingface.co/docs/transformers/en/quantization/concept_guide (verificado 2026-11-30; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Inkling 2 Mini." Versão 3d36c7e8, 2026-11-30. https://mimirwiki.com/pt/wiki/inkling-2-mini
