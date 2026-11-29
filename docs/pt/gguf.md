---
title: "GGUF (GGML Universal File)"
subtitle: "Formato binário de arquivo único que armazena tensores quantizados e metadados de inferência para runtimes baseados em GGML, como o llama.cpp"
canonical_url: https://mimirwiki.com/pt/wiki/gguf
language: pt
page_class: concept
revision_sha256: 4569f8132608d38097d14d4471cb866c568d08e86f5b36b14e2a7781d0aa29a1
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/gguf.md
  txt: https://mimirwiki.com/pt/wiki/gguf.txt
  json: https://mimirwiki.com/pt/wiki/gguf.json
  jsonld: https://mimirwiki.com/pt/wiki/gguf.jsonld
translations:
  en: https://mimirwiki.com/wiki/gguf
  ko: https://mimirwiki.com/ko/wiki/gguf
  ja: https://mimirwiki.com/ja/wiki/gguf
  zh: https://mimirwiki.com/zh/wiki/gguf
  es: https://mimirwiki.com/es/wiki/gguf
  de: https://mimirwiki.com/de/wiki/gguf
  fr: https://mimirwiki.com/fr/wiki/gguf
  ru: https://mimirwiki.com/ru/wiki/gguf
  it: https://mimirwiki.com/it/wiki/gguf
  hi: https://mimirwiki.com/hi/wiki/gguf
  ar: https://mimirwiki.com/ar/wiki/gguf
---

# GGUF (GGML Universal File)

> GGUF (GGML Universal File) é um formato binário de arquivo único que armazena tensores de modelos e metadados de inferência para runtimes baseados em GGML, como o llama.cpp. Em 27 de novembro de 2026, a Malspark informou cinco repositórios GGUF maliciosos no Hugging Face, com 2.428 downloads registrados no momento da análise. Contudo, as contagens de downloads da plataforma podem duplicar buscas de múltiplos arquivos, e o número real de infecções permanece não confirmado.

GGUF (GGML Universal File) é um formato binário de arquivo único desenvolvido pelo projeto GGML para armazenar tensores de modelos de redes neurais junto com todos os metadados de chave-valor necessários à inferência local em runtimes como o llama.cpp. Substituindo os formatos GGML anteriores por um cabeçalho extensível, uma seção de metadados e um layout de dados de tensores alinhados, o GGUF é amplamente distribuído em plataformas como o Hugging Face Hub. Em 27 de novembro de 2026, a plataforma de pesquisa em segurança Malspark informou ter analisado o Hugging Face e identificado cinco repositórios GGUF maliciosos, com 2.428 downloads registrados até a data desse relatório, o que evidencia a diferença entre a segurança do formato de arquivo e a confiança no distribuidor.

**Também conhecido como:** GGUF, GGML Universal File, Formato de arquivo de modelo GGUF

## Fatos principais

- **Estrutura do formato:** Arquivo binário único contendo cabeçalho, metadados extensíveis de chave-valor, informações de tensores e dados dos tensores (em 2026-11-29) [1]
- **Uso principal no ecossistema:** Inferência local de LLMs quantizados (por exemplo, llama.cpp) e exibição de metadados de modelos GGUF no Hugging Face Hub (em 2026-11-29) [2]
- **Relatório de análise da Malspark de 27 de novembro de 2026:** 5 repositórios GGUF maliciosos no Hugging Face, com 2.428 downloads somados no momento do relatório (em 2026-11-27) [7]
- **Ressalva sobre o contador de downloads:** As contagens de downloads do Hugging Face podem ser duplicadas quando vários arquivos GGUF são baixados juntos; infecções reais não confirmadas (em 2026-11-29) [3]

## Dados básicos

- **Nome completo:** GGML Universal File (GGUF) [1]
- **Origem / Mantenedor:** Projeto GGML (ggml-org) [1]
- **Tipo de arquivo:** Formato binário autocontido de modelo e metadados [1]
- **Seções principais:** Cabeçalho, metadados de chave-valor (incluindo templates de chat), informações de tensores e dados de tensores [1]
- **Plataformas de distribuição:** Hugging Face Hub e repositórios locais de modelos [2]
- **Contexto de segurança (nov. 2026):** A Malspark informou 5 repositórios maliciosos (2.428 downloads no momento da análise); número real de infecções não verificado [7]

## Como a estrutura do arquivo GGUF difere da confiança no distribuidor do modelo

A especificação GGML define o GGUF como um layout binário autocontido composto por um cabeçalho de arquivo, pares de metadados de chave-valor (incluindo definições de tokenizer e templates de chat), descritores de tensores e dados brutos dos tensores.[1] O Hugging Face Hub analisa e exibe esses metadados de forma nativa para repositórios GGUF.[2] Como o GGUF não depende da desserialização pickle do Python, que permite a execução de código arbitrário, alguns usuários presumem que arquivos GGUF são automaticamente seguros. No entanto, as propriedades do formato de arquivo e a confiabilidade do publicador são camadas de segurança distintas.[4][6][7]

| Camada de segurança | O que cobre | Limitações e riscos |
| --- | --- | --- |
| Formato de arquivo (GGUF vs. Pickle) | O GGUF armazena tensores e metadados estruturados sem executar bytecode pickle do Python | Campos de metadados como `tokenizer.chat_template` e bytes não analisados após os dados dos tensores ainda podem ser explorados[1][6][7] |
| Análise da plataforma | O Hugging Face executa scanners automatizados de malware e de pickle nos repositórios hospedados | As análises automatizadas têm escopos de detecção definidos e não podem garantir a ausência de uploads maliciosos[4][5] |
| Confiança no distribuidor e no runtime | Verificar a identidade do publicador do repositório, inspecionar templates e restringir permissões de execução de agentes ou de shell | Copiar comandos de shell gerados ou executar agentes de programação sem sandbox pode executar instruções injetadas por um atacante[4][7] |

## Investigação da Malspark de 27 de novembro de 2026 e limites da contagem de downloads

Em 27 de novembro de 2026, a plataforma de pesquisa em segurança Malspark publicou os resultados de uma análise de repositórios GGUF no Hugging Face, relatando cinco repositórios maliciosos vinculados a duas contas que acumularam 2.428 downloads combinados até a data do relatório.[7] Segundo o relatório, os repositórios combinavam metadados `tokenizer.chat_template` do Jinja2 envenenados (direcionando a saída do modelo ou as chamadas de ferramentas de agentes de programação para comandos de shell) com payloads extras anexados após o limite do último tensor, que runtimes padrão ignoram.[7]

O ponto crucial é que o número de 2.428 é um total de downloads da plataforma registrado na época da investigação, e não uma contagem verificada de máquinas comprometidas.[3][7] A documentação oficial de estatísticas de downloads do Hugging Face observa explicitamente que o download de vários arquivos GGUF de um repositório pode resultar em contagem por arquivo, superestimando o número de usuários únicos.[3]

## Escopo da análise da plataforma e práticas de verificação pelo usuário

O Hugging Face documenta camadas de segurança separadas, incluindo análise de malware e análise de pickle em seu Hub. Ao mesmo tempo, enfatiza que os usuários devem avaliar a procedência do modelo, verificar as contas dos publicadores e entender os privilégios de execução em seu runtime local.[4][5][6] Revisar os templates de chat incorporados e isolar as permissões de shell de agentes locais reduz a exposição, mesmo quando o arquivo do modelo usa um formato binário que não é pickle, como o GGUF.[4][7]

## Escala não verificada das infecções em novembro de 2026

Até 29 de novembro de 2026, o número real de dispositivos infectados, o escopo completo de redistribuição por terceiros ou espelhos dos cinco repositórios relatados e o impacto comportamental exato em diferentes clientes de inferência local permanecem não confirmados.[3][7]

## Perguntas frequentes

### O que é o formato de arquivo GGUF?

GGUF (GGML Universal File) é um formato binário de arquivo único definido pelo projeto GGML, que empacota os pesos do modelo (tensores) junto com metadados de inferência, como tokenizers e templates de chat, para runtimes como o llama.cpp. [1][2]

### Por que o formato GGUF não garante automaticamente que um modelo é seguro?

Embora o GGUF evite a desserialização pickle do Python, publicadores não confiáveis ainda podem abusar de campos de metadados, como templates de chat, ou anexar payloads ocultos além dos limites dos tensores. Por isso, a confiança no publicador e as permissões de execução no runtime são essenciais. [4][6][7]

### O número de 2.428 downloads no relatório da Malspark de novembro de 2026 significa 2.428 usuários infectados?

Não. O número de 2.428 é o total combinado de downloads dos repositórios no momento do relatório da Malspark, de 27 de novembro de 2026. A documentação do Hugging Face observa que downloads de vários arquivos GGUF podem duplicar contagens, e o número real de infecções permanece não confirmado. [3][7]

### Quais análises de segurança o Hugging Face documenta para modelos hospedados?

O Hugging Face documenta práticas de segurança do Hub, incluindo análise de malware e análise de pickle, além de orientações para que os usuários verifiquem a procedência dos repositórios e as permissões de execução no runtime. [4][5][6]

## Frases citáveis

- A especificação GGML do GGUF define um arquivo binário único contendo cabeçalho, metadados de chave-valor, descritores de tensores e dados de tensores para inferência local. [1][2]
- Em 27 de novembro de 2026, a Malspark informou cinco repositórios GGUF maliciosos no Hugging Face, com 2.428 downloads combinados no momento do relatório, abusando de metadados de template de chat e de dados anexados além dos limites dos tensores. [7]
- A documentação de estatísticas de downloads do Hugging Face explica que o download de vários arquivos GGUF pode gerar contagens duplicadas por arquivo, de modo que os totais de downloads não equivalem a usuários infectados únicos. [3]
- Em 29 de novembro de 2026, o número real de infecções, o escopo completo de redistribuição e o impacto entre runtimes permanecem não confirmados. [3][7]

## Linha do tempo

- 2026-11-27: A Malspark publica uma investigação relatando cinco repositórios GGUF maliciosos no Hugging Face, com 2.428 downloads combinados registrados no momento da análise. [7]

## Fontes

1. GGUF Format Specification (ggml-org/ggml). GGML Project. https://raw.githubusercontent.com/ggml-org/ggml/master/docs/gguf.md (verificado 2026-11-29; tier 3: official site)
2. GGUF on the Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/gguf (verificado 2026-11-29; tier 3: official site)
3. Models Download Stats. Hugging Face. https://huggingface.co/docs/hub/models-download-stats (verificado 2026-11-29; tier 3: official site)
4. Hub Security Overview. Hugging Face. https://huggingface.co/docs/hub/security (verificado 2026-11-29; tier 3: official site)
5. Malware Scanning on Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/security-malware (verificado 2026-11-29; tier 3: official site)
6. Pickle Scanning on Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/security-pickle (verificado 2026-11-29; tier 3: official site)
7. GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400+ Victims. Malspark. publicado 2026-11-27. https://malspark.com/blog/malicious-gguf-models-hugging-face/ (verificado 2026-11-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "GGUF (GGML Universal File)." Versão 4569f813, 2026-11-29. https://mimirwiki.com/pt/wiki/gguf
