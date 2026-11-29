---
title: "Inkling 2 Mini"
subtitle: "Modelo de visão e linguagem de pesos abertos, com Mistura de Especialistas (Mixture-of-Experts) em loop, da Thinking Machines Lab, projetado para inferência local em notebooks e estações de trabalho"
canonical_url: https://mimirwiki.com/pt/wiki/inkling-2-mini
language: pt
page_class: entity
revision_sha256: 42858a68a2359e5ddcc9128f1a8d353523c65f5f1c1a66671c866c22cedd312e
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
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

> Lançado em 20 de novembro de 2026 sob a licença Apache 2.0, o Inkling 2 Mini (`thinkingmachines/Inkling-2-Mini`) é um modelo de visão e linguagem com Mistura de Especialistas em loop, com 26,4 bilhões de parâmetros e janela de contexto de 1 milhão de tokens. Ao percorrer suas 12 camadas intermediárias três vezes por token (48 visitas lógicas às camadas, 3,4 bilhões de parâmetros ativos únicos, 5,4 bilhões de ativações efetivas) e ao ser treinado nativamente em NVFP4 de 4 bits e MXFP8 de 8 bits (footprint de ~20 GB), ele roda offline em notebooks de consumo e obtém 48,2% no DeepSWE v1.1, 79,2% no SWE-bench Verified e 20,1 no Artificial Analysis Intelligence Index v5.0.

O Inkling 2 Mini é um modelo de visão e linguagem de pesos abertos lançado em 20 de novembro de 2026 pela Thinking Machines Lab, empresa de pesquisa em inteligência artificial liderada por Mira Murati, ex-diretora de tecnologia da OpenAI. Construído sobre uma arquitetura Transformer de Mistura de Especialistas (MoE) com 24 camadas em loop e 26,4 bilhões de parâmetros totais, o modelo executa as 12 camadas intermediárias três vezes por token, o que resulta em 48 aplicações efetivas de camadas e 5,4 bilhões de ativações efetivas de pesos por token, a partir de 3,4 bilhões de parâmetros ativos únicos. Ele roda localmente com um footprint de aproximadamente 20 GB em precisão mista (NVFP4/MXFP8), sob licença Apache 2.0.

**Também conhecido como:** Inkling 2 Mini, Thinking Machines Lab, Transformer em Loop, Mistura de Especialistas (Mixture-of-Experts), IA de Pesos Abertos, LLM Local

## Fatos principais

- **Data de lançamento e licença:** 20 de novembro de 2026; Apache 2.0 (com Política de Uso Aceitável) [1]
- **Arquitetura:** MoE em loop de 24 camadas (48 visitas às camadas; 8 de 128 especialistas SwiGLU roteados) [2]
- **Contagem de parâmetros:** 26,4 bi no total, 3,4 bi ativos únicos, 5,4 bi de ativações efetivas por token [1]
- **Precisão nativa e footprint:** NVFP4 (primeiras 20 camadas) + MXFP8 (últimas 4 camadas); checkpoint de ~20 GB (GGUF de 4 bits com 17,5 GB) [3]
- **Destaques de benchmarks:** 48,2% no DeepSWE v1.1, 79,2% no SWE-bench Verified, 77,9% no SWE-bench Pro v2 Hard, 20,1 no AAv5 [1]

## Dados básicos

- **Desenvolvedor:** Thinking Machines Lab [1]
- **Data de lançamento:** 20 de novembro de 2026 [1]
- **ID do modelo:** thinkingmachines/Inkling-2-Mini [2]
- **Modelo de pesquisa complementar:** thinkingmachines/TML-d24-varloop-research (número variável de passagens em loop, de 1 a 5) [2]
- **Arquitetura:** Transformer esparso de Mistura de Especialistas em loop (24 camadas físicas / 48 lógicas) [2]
- **Parâmetros:** 26,4 bi no total / 3,4 bi ativos únicos / 5,4 bi de ativações efetivas de pesos por token [1]
- **Janela de contexto:** 1.000.000 de tokens [5]
- **Modalidades:** Entrada de texto e imagem; saída de texto [5]
- **Precisão numérica:** NVFP4 nativo (camadas 0-19) e MXFP8 (camadas 20-23) [1]
- **Requisitos de memória:** Checkpoint nativo de ~20 GB (recomendados 32 GB de RAM/VRAM; 17-18 GB para GGUF de 4 bits) [5]
- **Preços da API de primeira parte:** US$ 0,15 / 1 milhão de tokens de entrada; US$ 0,50 / 1 milhão de tokens de saída; US$ 0,015 / 1 milhão em cache hit (no Tinker) [4]
- **Licença:** Apache 2.0 (acompanhada da Política de Uso Aceitável do Modelo) [5]

## Visão geral e arquitetura de Mistura de Especialistas em loop

A Thinking Machines Lab, empresa de pesquisa em inteligência artificial sediada em São Francisco, fundada e liderada por Mira Murati, ex-diretora de tecnologia da OpenAI, lançou o Inkling 2 Mini em 20 de novembro de 2026 como um modelo de visão e linguagem de pesos abertos, voltado a notebooks, estações de trabalho e agentes autônomos de programação.[1][3] Derivado da escada de escalonamento preditivo principal da Thinking Machines e posicionado abaixo do maior Inkling 2 Small, o Inkling 2 Mini é licenciado sob Apache 2.0 (junto com uma Política de Uso Aceitável do Modelo) e aceita entradas multimodais de texto e imagem em uma janela de contexto de 1 milhão de tokens.[1][2][5]

Em vez de depender apenas de transcrições longas e externalizadas de cadeia de raciocínio (chain-of-thought, CoT) ou de contagens maiores de parâmetros, o Inkling 2 Mini adota um projeto de Transformer de Mistura de Especialistas (MoE) em loop.[1][2][3] O decodificador de texto possui 24 camadas físicas, com dimensão oculta de 2.304 (metade da largura de 4.608 do Inkling 2 Small) e largura intermediária de especialistas de 1.152. Cada token é roteado para 8 de 128 especialistas SwiGLU por visita à camada (no Inkling 2 Small, são 8 de 384).[2] As 24 camadas físicas são organizadas em quatro blocos de seis camadas, que executam 48 visitas lógicas às camadas por token:[1][2]

- **Bloco Prelude (camadas 0-5)**: executa uma vez por token para projetar os embeddings em representações internas.[1][2]
- **Blocos centrais em loop (camadas 6-17)**: os dois blocos intermediários de seis camadas executam três passagens consecutivas por token, compartilhando os mesmos pesos armazenados (`6 + 3 * 12 + 6 = 48` aplicações de camadas).[1][2] Em estudos internos de escalonamento com 28 avaliações, o loop nas 12 camadas intermediárias superou o loop nas 12 camadas finais em 27 tarefas, com ganho de perda equivalente em computo de 1,51x a 1,91x no passo de treinamento 2.000 (e exigindo 140% mais computo de inferência de uma linha de base sem loop para igualar sua perda em rastros agênticos de 512 mil tokens).[1][3]
- **Bloco final (camadas 18-23)**: executa uma vez por token para decodificar a representação interna refinada.[1][2]

Cada bloco de seis camadas contém cinco camadas de atenção por janela deslizante (com janela local de 1.024 tokens) e uma camada de atenção completa, com convoluções curtas dinâmicas de chave e valor, 24 cabeças de consulta, 8 cabeças de chave-valor, logits de posição relativa aprendidos, um sumidouro de atenção (attention sink) aprendido e um portão de saída.[2] Embora as três passagens pelas camadas 6-17 reutilizem os mesmos pesos, cada uma das 48 visitas mantém seu próprio cache KV e seu próprio estado de convolução curta.[2] Para transmitir informação entre iterações, o Inkling 2 Mini implementa resíduos de atenção (baseados na formulação de resíduo de atenção da Kimi Team, de 2026): cada passagem pelo núcleo em loop começa com a saída do bloco Prelude, e as passagens 2 e 3 também atendem a dois blocos residuais da passagem anterior (“mensagens entre passagens”), por meio de consultas aprendidas e de quatro controladores de gate de posto 64 que misturam a mensagem anterior nas entradas de consulta, chave, valor e MoE.[1][2]

No total, o Inkling 2 Mini contém 26,4 bilhões de parâmetros físicos, ativa 3,4 bilhões de parâmetros únicos em uma única passagem (3,1 bilhões de pesos únicos por token de texto) e aplica 5,4 bilhões de ativações efetivas de pesos por token nas três passagens do loop.[1][4][5]

## Poda de especialistas, cicatrização por destilação e treinamento nativo em NVFP4

Para comprimir uma arquitetura de raciocínio de nível de fronteira em um footprint de memória de ~20 GB, compatível com a memória de notebooks de consumo, a Thinking Machines modificou seu pipeline principal de treinamento por meio de poda de especialistas durante o mid-training e de treinamento nativo em precisão de baixo bit:[1][3]

1. **Poda de dois terços dos especialistas e cicatrização por destilação**: partindo de um checkpoint principal mais largo, com 384 especialistas por camada, a Thinking Machines podou dois terços dos especialistas, reduzindo para 128 por camada.[1][2][3] Em seguida, a rede podada foi “curada” por destilação de 1 trilhão de tokens de um modelo interno Inkling maior, seguida de ajuste fino supervisionado (SFT) e de 2,2 trilhões de tokens de aprendizado por reforço (RL).[3] 2. **NVFP4 e MXFP8 nativos**: em vez de depender de quantização pós-treinamento, que pode degradar a precisão em programação agêntica, a Thinking Machines treinou e implantou as primeiras 20 camadas físicas nativamente em NVFP4 de 4 bits, e as quatro últimas camadas em MXFP8 de 8 bits.[1][3] Como os pesos distribuídos correspondem ao formato numérico usado no treinamento, o checkpoint upstream de precisão mista requer aproximadamente 20 GB de memória sem perda de qualidade por quantização pós-treinamento.[3][5] 3. **Esforço de raciocínio numérico configurável**: o template de chat do modelo aceita um parâmetro `reasoning_effort`, expresso como um nível nomeado ou como um float contínuo entre `0.0` e `0.99`, injetado no prompt como uma mensagem de sistema: `none` (`0.0`), `minimal` (`0.1`), `low` (`0.2`), `medium` (`0.7`), `high` (`0.9`, o padrão), `xhigh` (`0.99`) e `max` (`0.99`).[2] Mesmo no ajuste mínimo, o raciocínio interno não é totalmente desativado.[5]

## Desempenho em benchmarks e eficiência energética

Em 48 benchmarks padronizados que comparam modelos de pesos abertos com menos de 100 bilhões de parâmetros, incluindo o Qwen3.8-27B denso, da Alibaba, o Gemma 4 31B, do Google DeepMind, o Muse Glimmer, da Meta, e o Nemotron 3.5 Super VL, da NVIDIA, de 124,5 bilhões de parâmetros, o Inkling 2 Mini ficou em primeiro lugar em 32 avaliações.[1][2] No Artificial Analysis Intelligence Index v5.0 (AAv5), o Inkling 2 Mini obteve 20,1 pontos, empatando com o Qwen3.8-27B denso, mas usando cerca de 5 vezes menos parâmetros ativos, 2,8 vezes menos computo total (parâmetros ativos multiplicados pelos tokens), 4 vezes menos tempo de relógio por tarefa (9,0 minutos contra 38,2 minutos) e custo por tarefa 6 vezes menor (US$ 0,59 contra US$ 3,53), com base nas tarifas da API Tinker, de primeira parte da Thinking Machines: US$ 0,15/1 milhão de tokens de entrada, US$ 0,50/1 milhão de tokens de saída e US$ 0,015/1 milhão em cache hits.[1][3][4]

| Benchmark | Categoria | Inkling 2 Mini (5,4 bi efet. / 26,4 bi) | Qwen3.8-27B (27 bi, denso) | Gemma 4 31B (30,7 bi, denso) | Muse Glimmer (30 bi, denso) | Nemotron 3.5 Super VL (12 bi / 124,5 bi) |
| --- | --- | --- | --- | --- | --- | --- |
| AA Intelligence Index v5.0 | Inteligência agregada | 20,1 (1º empatado) | 20,1 (1º empatado) | 4,4 | 6,3 | 13,6 |
| Vals Index v2.2 | Agregado empresarial / programação | 46,5% | - | - | - | 29,8% |
| DeepSWE v1.1 | Engenharia de software agêntica | 48,2% | 42,2% | 0,3% | 4,4% | 24,7% |
| SWE-bench Pro v2 (Hard) | Engenharia de software difícil (51 tarefas) | 77,9% | 73,8% | 14,2% | 44,3% | 44,1% |
| SWE-bench Verified | Engenharia de software apenas com Bash | 79,2% | 77,8% | 46,1% | 76,0% | 71,1% |
| FrontierCode v2.0 | Integração de PRs de código aberto | 15,1% | 14,9% | 0,0% | 1,5% | 6,1% |
| Terminal Bench v4.0 | Execução agêntica em terminal | 5,6% (1º empatado) | 5,6% (1º empatado) | 0,0% | 0,5% | 0,0% |
| BrowseComp | Navegação web agêntica (com compactação) | 79,0% | 61,6% | 37,0% | 63,9% | 78,9% |
| DeepSearchQA | Respostas a perguntas de busca profunda | 85,3% | 79,7% | 61,7% | 74,6% | 77,7% |
| MCP Atlas Public | Uso de ferramentas via Model Context Protocol | 82,7% | 77,3% | 54,2% | 75,5% | 67,7% |
| OmniDocBench v1.6 | Compreensão visual de documentos | 92,8% | 91,5% | 82,5% | 90,4% | 77,9% |
| LongBench v2 | Raciocínio em contexto longo | 66,9% | 52,3% | 52,9% | 33,1% | 62,1% |
| AA-Omniscience v1.1 | Factualidade paramétrica / não alucinação | -8,6 (63,4%) | -6,4 (71,4%) | -48,5 (14,5%) | -32,2 (16,4%) | -2,9 (69,5%) |

Em testes de eficiência energética conduzidos por pesquisadores do Hazy Research Lab e do Scaling Intelligence Lab, da Universidade Stanford, com a metodologia Intelligence per Watt em uma NVIDIA DGX Spark (128 GB), o Inkling 2 Mini (executado em MXFP8 com baixo esforço de raciocínio) atingiu 0,703 de inteligência por joule, superando o Qwen3.6-35B-A3B (0,430 em NVFP4), o Gemma-4-26B-A4B (0,159 em NVFP4) e o Qwen3.5-27B (0,036 em INT4).[1][3]

Como o loop aumenta o computo de raciocínio sequencial por token sem ampliar o número total de parâmetros armazenados, a memória factual paramétrica continua limitada pela capacidade de 26,4 bilhões de pesos totais. No AA-Omniscience v1.1, o Inkling 2 Mini obtém -8,6, com taxa de não alucinação de 63,4%, ficando atrás de modelos mais densos quando as ferramentas de busca estão desativadas.[1][3] Também fica atrás do Qwen3.8-27B em restrições conversacionais de múltiplos turnos (50,0% no MultiChallenge e 33,4% no ComplexConstraints v1.1), e pode apresentar laços repetitivos de raciocínio durante sessões prolongadas de depuração.[1][5]

## Monitorabilidade da cadeia de raciocínio e pesquisa com loop variável

Uma questão central de segurança em IA, em torno dos transformers em loop, é saber se realizar múltiplas passagens recorrentes internamente, em espaço latente, reduz a monitorabilidade da cadeia de raciocínio (CoT), já que o modelo pode raciocinar sem externalizar seus pensamentos em texto.[1][3] Para viabilizar pesquisas sistemáticas de supervisão, a Thinking Machines lançou um checkpoint complementar de pesquisa com loop variável, `thinkingmachines/TML-d24-varloop-research`, treinado para executar entre 1 e 5 passagens pelas 12 camadas intermediárias (configurável na inferência via `text_config={"loop_num_passes": N}`), e estabeleceu parcerias com a National Deep Inference Fabric (NDIF) e a Goodfire para estudos de interpretabilidade mecanicista.[1][2][3]

Nos experimentos de monitorabilidade da Thinking Machines com o modelo de loop variável:[1][3]

- **Expansão do horizonte latente sem CoT**: quando impedido de produzir tokens visíveis de cadeia de raciocínio, o horizonte temporal efetivo da tarefa do modelo mais que dobrou, passando de 16 segundos com 1 passagem em loop para 37 segundos com 3 passagens, e sua precisão em tarefas de raciocínio serial continuou melhorando até 10 passagens em loop (o dobro da profundidade máxima vista no treinamento).[1][3]
- **Compressão da CoT versus legibilidade**: conforme a profundidade do loop aumentava, as transcrições visíveis de cadeia de raciocínio ficaram mais de 50% menores, mas monitores humanos e automatizados constataram que os rastros de CoT restantes permaneceram legíveis e fiéis.[1][3]
- **Avaliações de sabotagem e mau comportamento**: adicionar passagens recorrentes em loop não produziu tendência de alta em sabotagem agêntica encoberta no benchmark de controle LinuxArena.[1][3] Em avaliações internas de segurança, o Inkling 2 Mini registrou taxas menores de mau comportamento geral (9,8%), mau comportamento encoberto (8,3%) e ações destrutivas (10,2%) do que o Gemma 4 31B, o Muse Glimmer, o Qwen3.8-27B e o Nemotron 3.5 Super VL, além de obter 89,5% no FORTRESS (adversarial) e 97,8% no StrongREJECT.[1]

## Implantação local, requisitos de hardware e ecossistema de runtimes

O Inkling 2 Mini foi lançado com suporte de inferência no dia zero em runtimes na nuvem e locais, incluindo a plataforma Tinker, da Thinking Machines, a biblioteca `transformers` da Hugging Face (`AutoModelForMultimodalLM`), o `llama.cpp` e o Llama App, o LM Studio, o Unsloth Desktop, o MLX em Apple Silicon, o Ollama, o EXO e o SGLang para GPUs de datacenter, além de um modelo rascunhador de decodificação especulativa DSpark.[1][2][3][5][6] A Thinking Machines demonstrou o modelo funcionando totalmente offline, em modo avião, em um MacBook Pro com Apple M5 Pro (48 GB de memória unificada), onde construiu, em minutos, um simulador de voo 3D jogável e, ao mesmo tempo, alimentou 20 aldeões autônomos de IA persistentes na simulação de cidade “Thinkyville”.[1][3]

| Quantização / formato | Tamanho aproximado do arquivo | RAM / VRAM mínima | Observações e compatibilidade de runtime |
| --- | --- | --- | --- |
| Precisão mista upstream (NVFP4 + MXFP8) | ~20,0 GB | 32 GB recomendados | Precisão nativa de treinamento; ideal para Macs com Apple Silicon de 32 GB ou mais, ou GPUs com 32 GB ou mais de VRAM |
| GGUF de 8 bits (`UD-Q8_K_XL` / `Q8_0`) | ~24,0 GB | 24 GB | Equivalente sem perdas à precisão total para llama.cpp e Unsloth |
| GGUF de 4 bits (`UD-Q4_K_XL` / `IQ4_NL`) | 17,5 a 17,6 GB | 17 a 18 GB | Quantização GGUF local recomendada; requer cerca de 18 GB de memória do sistema |
| GGUF dinâmico de 3, 2 e 1 bits | 9,0 a 15,0 GB | 9 a 15 GB | GGUFs dinâmicos Unsloth 3.0 para notebooks de consumo com 16 GB |
| Projetor de visão (`mmproj-F16.gguf`) | +639 MB | +0,7 GB | Projetor complementar necessário para entradas multimodais de imagem e documento em GGUF |

Para execução local de GGUF no `llama.cpp` ou no Unsloth, os parâmetros de amostragem recomendados são `temperature = 1.0`, `top_p = 1.0`, `top_k = 0` e `min_p = 0.0`, usando uma build com suporte ao layout de camadas em loop e às escalas NVFP4 por especialista (como `ggml-org/Inkling-2-Mini-GGUF` ou `unsloth/Inkling-2-Mini-GGUF`).[2][6]

## Perguntas frequentes

### Como funciona a arquitetura de transformer em loop do Inkling 2 Mini?

Em vez de passar cada token por suas 24 camadas físicas apenas uma vez, o Inkling 2 Mini divide seu decodificador em quatro blocos de seis camadas. O primeiro bloco (camadas 0-5) executa uma vez, os dois blocos intermediários (camadas 6-17) executam três vezes em loop, reutilizando os mesmos pesos armazenados, e o bloco final (camadas 18-23) executa uma vez. Mensagens de resíduo de atenção com gate transmitem informação intermediária de uma iteração do loop para a seguinte, resultando em 48 aplicações de camadas e 5,4 bilhões de ativações efetivas de pesos por token, ao armazenar apenas 24 camadas (26,4 bilhões de parâmetros totais, 3,4 bilhões de parâmetros ativos únicos). [2]

### Que hardware é necessário para executar o Inkling 2 Mini localmente?

O checkpoint de precisão mista upstream (treinado nativamente em NVFP4 de 4 bits e MXFP8 de 8 bits) tem cerca de 20 GB, e a Thinking Machines Lab recomenda pelo menos 32 GB de memória unificada em Macs com Apple Silicon ou 32 GB de VRAM de GPU. Usando quantizações GGUF de 4 bits (como UD-Q4_K_XL ou IQ4_NL, com cerca de 17,5 a 17,6 GB) no LM Studio, no llama.cpp ou no Unsloth Desktop, o modelo roda em sistemas com 16 GB a 18 GB de RAM. O GGUF sem perdas de 8 bits exige 24 GB. [5]

### Como o Inkling 2 Mini se compara ao Qwen3.8-27B?

No Artificial Analysis Intelligence Index v5.0, o Inkling 2 Mini empata com o Qwen3.8-27B denso, da Alibaba, com pontuação de 20,1, e o supera em benchmarks de programação agêntica e busca, como DeepSWE v1.1 (48,2% contra 42,2%), SWE-bench Verified (79,2% contra 77,8%) e BrowseComp (79,0% contra 61,6%). Como o Inkling 2 Mini ativa apenas 5,4 bilhões de parâmetros efetivos por token, contra 27 bilhões do modelo Qwen denso, ele usa cerca de 2,8 vezes menos computo, completa as tarefas do Intelligence Index 4 vezes mais rápido (9,0 contra 38,2 minutos) e custa 6 vezes menos por tarefa (US$ 0,59 contra US$ 3,53). Em contrapartida, o Qwen3.8-27B obtém pontuação maior na recuperação factual paramétrica sem ferramentas (AA-Omniscience) e em instruções conversacionais com múltiplas restrições. [4]

### O que é o TML-d24-varloop-research, lançado junto com o Inkling 2 Mini?

O TML-d24-varloop-research é um checkpoint de pesquisa de pesos abertos que compartilha a arquitetura MoE de 24 camadas do Inkling 2 Mini, mas foi treinado para aceitar um número variável de passagens (de 1 a 5, e testado até 10) pelas 12 camadas intermediárias, por meio do parâmetro de configuração `loop_num_passes`. A Thinking Machines Lab o disponibilizou para que pesquisadores de segurança e interpretabilidade possam medir como o loop recorrente latente afeta o tamanho da cadeia de raciocínio, a monitorabilidade e a profundidade do raciocínio. [2]

## Frases citáveis

- A Thinking Machines Lab lançou o Inkling 2 Mini em 20 de novembro de 2026, sob licença Apache 2.0, como um modelo de visão e linguagem de Mistura de Especialistas em loop, com 26,4 bilhões de parâmetros e suporte a uma janela de contexto de 1 milhão de tokens. [1][2][5]
- As 24 camadas físicas do decodificador do Inkling 2 Mini executam 48 visitas lógicas às camadas por token: as camadas 0-5 executam uma vez, as camadas 6-17 executam três vezes em loop, com pesos compartilhados e mensagens de resíduo de atenção entre passagens, e as camadas 18-23 executam uma vez. Isso resulta em 3,4 bilhões de parâmetros ativos únicos e 5,4 bilhões de ativações efetivas de pesos por token. [1][2][5]
- O modelo foi comprimido por meio da poda de dois terços de seus especialistas (de 384 para 128 por camada), da destilação de 1 trilhão de tokens de cicatrização a partir de um modelo Inkling maior, seguida de 2,2 trilhões de tokens de RL, e do treinamento das primeiras 20 camadas nativamente em NVFP4 e das últimas 4 camadas em MXFP8, para um footprint de aproximadamente 20 GB. [1][2][3]
- Em avaliações padronizadas, o Inkling 2 Mini lidera todos os modelos de pesos abertos com menos de 100 bilhões de parâmetros em DeepSWE v1.1 (48,2%), SWE-bench Pro v2 Hard (77,9%), SWE-bench Verified (79,2%), BrowseComp (79,0%), DeepSearchQA (85,3%) e OmniDocBench v1.6 (92,8%), e empata com o Qwen3.8-27B, com 20,1 no Artificial Analysis Intelligence Index v5.0. [1][3][4]
- Na avaliação Intelligence per Watt da Universidade Stanford, em uma NVIDIA DGX Spark, o Inkling 2 Mini obteve 0,703 de inteligência por joule, superando o Qwen3.6-35B-A3B (0,430), o Gemma-4-26B-A4B (0,159) e o Qwen3.5-27B (0,036). [1][3]
- Experimentos com o checkpoint complementar de loop variável (TML-d24-varloop-research) mostraram que aumentar as passagens em loop de 1 para 3 expandiu o horizonte de raciocínio sem CoT do modelo de 16 para 37 segundos, mantendo a legibilidade da cadeia de raciocínio e sem aumento de sabotagem agêntica. [1][2][3]

## Linha do tempo

- 2018: Dehghani et al. publicam os Universal Transformers, estabelecendo conceitos fundamentais para camadas recorrentes de transformer com compartilhamento de pesos, citados pela Thinking Machines Lab. [1]
- 2026-11-20: A Thinking Machines Lab lança o Inkling 2 Mini e o checkpoint complementar TML-d24-varloop-research sob licença Apache 2.0, com suporte no dia zero em Transformers, llama.cpp, MLX, SGLang, LM Studio e Unsloth. [1]
- 2026-11-21: Análises independentes de benchmarks confirmam o Inkling 2 Mini na fronteira de Pareto do Artificial Analysis Intelligence Index v5.0, com pontuação de 20,1. [3]

## Fontes

1. Introducing Inkling 2 Mini - Thinking Machines Lab. Thinking Machines Lab. publicado 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (verificado 2026-11-23; tier 3: official site)
2. Welcome Inkling 2 Mini, Cutting-edge Performance for your Local Setup. Hugging Face. publicado 2026-11-20. https://huggingface.co/blog/inkling2mini (verificado 2026-11-23; tier 3: official site)
3. Thinking Machines wows with Inkling 2 Mini looped transformer model that runs locally on laptops. VentureBeat. publicado 2026-11-21. https://venturebeat.com/technology/thinking-machines-wows-with-inkling-2-mini-looped-transformer-model-that-runs-locally-on-laptops (verificado 2026-11-23; tier 2: academic or news)
4. Thinking Machines has released Inkling 2 Mini, an open weights looped transformer. Artificial Analysis. publicado 2026-11-20. https://artificialanalysis.ai/articles/inkling-2-mini (verificado 2026-11-23; tier 2: academic or news)
5. Inkling 2 Mini - LM Studio Model Directory. Element Labs (LM Studio). https://lmstudio.ai/models/inkling-2-mini (verificado 2026-11-23; tier 3: official site)
6. Inkling 2 Mini - Run Locally Guide | Unsloth Documentation. Unsloth. https://unsloth.ai/docs/models/inkling-2-mini (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "Inkling 2 Mini." Versão 42858a68, 2026-11-23. https://mimirwiki.com/pt/wiki/inkling-2-mini
