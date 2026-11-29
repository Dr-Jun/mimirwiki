---
title: "Lablup AI:GO"
subtitle: "Aplicativo de desktop local da Lablup que executa modelos de pesos abertos e agentes de arquivos em sandbox (Cowork) diretamente em computadores pessoais, atualizado para a versão 2.0 em 27 de novembro de 2026"
canonical_url: https://mimirwiki.com/pt/wiki/lablup-ai-go
language: pt
page_class: entity
revision_sha256: 4c7c394aa69e1ff9d12ac2500bc7ffd7c98e02fb38aa7dbe30e7ed72c25b4923
date_modified: 2026-11-28
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/lablup-ai-go.md
  txt: https://mimirwiki.com/pt/wiki/lablup-ai-go.txt
  json: https://mimirwiki.com/pt/wiki/lablup-ai-go.json
  jsonld: https://mimirwiki.com/pt/wiki/lablup-ai-go.jsonld
translations:
  en: https://mimirwiki.com/wiki/lablup-ai-go
  ko: https://mimirwiki.com/ko/wiki/lablup-ai-go
  ja: https://mimirwiki.com/ja/wiki/lablup-ai-go
  zh: https://mimirwiki.com/zh/wiki/lablup-ai-go
  es: https://mimirwiki.com/es/wiki/lablup-ai-go
  de: https://mimirwiki.com/de/wiki/lablup-ai-go
  fr: https://mimirwiki.com/fr/wiki/lablup-ai-go
  ru: https://mimirwiki.com/ru/wiki/lablup-ai-go
  it: https://mimirwiki.com/it/wiki/lablup-ai-go
  hi: https://mimirwiki.com/hi/wiki/lablup-ai-go
  ar: https://mimirwiki.com/ar/wiki/lablup-ai-go
---

# Lablup AI:GO

> O Lablup AI:GO é um aplicativo de desktop local da empresa sul-coreana de infraestrutura de IA Lablup, que executa modelos de IA de pesos abertos e agentes autônomos diretamente em computadores pessoais, sem servidores de nuvem. Lançado como AI:GO 2.0 em 27 de novembro de 2026, introduz o Cowork, para operações de arquivos restritas a pastas e protegidas por um sandbox no nível do sistema operacional baseado no Microsoft Execution Containers (MXC), e fluxos de trabalho multiagente do Squad.

O Lablup AI:GO (desenvolvido a partir do Backend.AI:GO, apresentado pela primeira vez na CES 2026) é um aplicativo de desktop local desenvolvido pela Lablup, empresa sul-coreana de software de infraestrutura de IA, que executa modelos abertos de linguagem, visão, imagem e fala diretamente em computadores pessoais, sem depender de servidores de nuvem externos. Lançado como AI:GO 2.0 em 27 de novembro de 2026 como um download gratuito, sem necessidade de login, para indivíduos e equipes, junto com o AI:GO Enterprise para organizações, a versão introduz o Cowork, um agente orientado a ações que lê e edita arquivos dentro de pastas designadas pelo usuário, e o Squad, para fluxos de trabalho em equipe com múltiplos agentes. Para limitar os riscos da execução local, o AI:GO 2.0 integra um sandbox no nível do sistema operacional baseado no Microsoft Execution Containers (MXC), que bloqueia, por padrão, acessos não autorizados ao sistema de arquivos e à rede.

**Também conhecido como:** AI:GO, AI:GO 2.0, Backend.AI:GO, 래블업 에이아이고

## Fatos principais

- **Data de lançamento do AI:GO 2.0:** 27 de novembro de 2026 (sucessor do Backend.AI:GO, apresentado na CES 2026) (em 2026-11-27) [1]
- **Suporte a modelos locais:** Modelos abertos de linguagem, visão, imagem e fala (por exemplo, Gemma, Qwen, GPT-OSS) com quantização (em 2026-11-27) [1]
- **Recursos de agentes e espaço de trabalho:** Cowork (leitura e edição de arquivos restritas a pastas) e Squad (colaboração multiagente baseada em papéis) (em 2026-11-27) [2]
- **Isolamento de segurança:** Sandbox no nível do sistema operacional baseado no Microsoft Execution Containers (MXC), que bloqueia acessos a pastas externas e à rede não autorizados (em 2026-11-27) [4]

## Dados básicos

- **Desenvolvedor:** Lablup Inc. (Coreia do Sul) [1]
- **Categoria:** Aplicativo de desktop de IA local (on-device) e arcabouço de agentes [1]
- **Versão principal:** AI:GO 2.0 (27 de novembro de 2026; anteriormente Backend.AI:GO na CES 2026) [1]
- **Principais recursos de agentes:** Cowork (espaço de trabalho em pasta designada) e Squad (fluxos de trabalho multiagente) [2]
- **Arquitetura de sandbox:** Sandbox no nível do sistema operacional Microsoft Execution Containers (MXC) [4]
- **Edições e preços:** Gratuita (sem login) para indivíduos e equipes; AI:GO Enterprise para organizações [6]

## Como funcionam a execução local e as operações do Cowork em pastas designadas

O AI:GO 2.0 executa modelos de pesos abertos diretamente no computador pessoal do usuário, sem enviar arquivos a APIs de nuvem externas. Ele oferece suporte a modelos quantizados e a testes de velocidade de hardware, para que os usuários possam ajustar o tamanho dos modelos à memória do seu PC.[1][3][5] De acordo com a documentação do Cowork da Lablup e com os materiais de lançamento, o trabalho dos agentes restrito a pastas fica isolado dentro de um sandbox no nível do sistema operacional.[2][4]

| Recurso | Ambiente de execução | Limite de segurança e permissões |
| --- | --- | --- |
| Modelos abertos locais | Executa modelos Gemma, Qwen, GPT-OSS, de visão, imagem e fala offline, no hardware do PC local | Não requer conta em nuvem nem login; os dados permanecem no dispositivo em fluxos de trabalho locais[1][5] |
| Cowork (agente de pasta designada) | Lê e modifica arquivos dentro de uma pasta de trabalho anexada pelo usuário, para organização em lote, refatoração de código e análise | Protegido pelo sandbox do Microsoft Execution Containers (MXC), que bloqueia o acesso fora do espaço de trabalho e chamadas de rede não autorizadas[2][4] |
| Squad (modo multiagente) | Coordena agentes locais especializados por papel em tarefas complexas de várias etapas | Ações sensíveis, como exclusão ou transações externas, exigem aprovação explícita do usuário[3][4] |

## Evolução do Backend.AI:GO (CES 2026) para o AI:GO 2.0

A Lablup apresentou pela primeira vez seu produto de desktop com processamento local sob o nome Backend.AI:GO na CES 2026, em janeiro de 2026, antes de formalizar o nome do produto como AI:GO com o lançamento da versão 2.0, em 27 de novembro de 2026.[1][7] A versão 2.0 amplia o aplicativo, que antes se limitava a chats locais de turno único, para um ambiente de agentes de desktop orientado à execução, que combina chat de texto, geração de imagens, transcrição de fala, tradução de documentos em tempo real, automação de espaço de trabalho com o Cowork e colaboração com o Squad.[3][5]

## Edição gratuita e AI:GO Enterprise

A Lablup distribui o AI:GO 2.0 gratuitamente, sem necessidade de login obrigatório, por meio de seu site oficial, para usuários individuais e de equipes.[1][6] Para empresas e instituições de pesquisa, a Lablup oferece uma edição comercial, o AI:GO Enterprise, com suporte à distribuição centralizada de políticas organizacionais e à operação em rede fechada, isolada da internet (air-gapped).[1][6]

## Benchmarks não verificados e tratamento de conectores externos até novembro de 2026

Até 28 de novembro de 2026, benchmarks independentes de desempenho entre sistemas operacionais, em configurações específicas de hardware e modelos, bem como os fluxos detalhados de tratamento de dados quando as conexões externas opcionais estão ativadas, não foram verificados de forma independente.[1][2]

## Perguntas frequentes

### Em que ambiente o Lablup AI:GO pode executar modelos locais e tarefas do Cowork restritas a pastas?

O AI:GO 2.0 executa modelos de pesos abertos localmente em computadores pessoais, sem servidores de nuvem. Quando o usuário anexa uma pasta de trabalho específica ao Cowork, o agente lê e edita arquivos somente dentro dessa pasta, sob um sandbox no nível do sistema operacional baseado no Microsoft Execution Containers (MXC). [1][2][4]

### Como o AI:GO 2.0 impede que agentes de IA locais danifiquem arquivos do sistema?

O AI:GO 2.0 integra um sandbox no nível do sistema operacional baseado no Microsoft Execution Containers (MXC), que bloqueia o acesso fora das pastas designadas e restringe, por padrão, conexões de rede não autorizadas, além de exigir aprovação do usuário para ações sensíveis. [4]

### O Lablup AI:GO 2.0 é gratuito?

Sim. Indivíduos e equipes podem baixar e usar o AI:GO 2.0 gratuitamente, sem login, enquanto organizações que precisam de gestão de políticas e implantação em rede isolada podem usar a edição comercial AI:GO Enterprise. [1][6]

### Qual é a relação entre o AI:GO 2.0 e o Backend.AI:GO?

O AI:GO 2.0 (lançado em 27 de novembro de 2026) é o sucessor formal do Backend.AI:GO, que a Lablup apresentou pela primeira vez como uma solução de IA local na CES 2026. [1][7]

## Frases citáveis

- Em 27 de novembro de 2026, a Lablup lançou oficialmente o AI:GO 2.0, sucessor do Backend.AI:GO apresentado na CES 2026. [1][7]
- O AI:GO 2.0 executa localmente, em computadores pessoais, modelos abertos de linguagem, visão, imagem e fala, sem servidores de nuvem nem login obrigatório. [1][5]
- O AI:GO 2.0 introduz o Cowork, para operações de arquivos em pastas designadas, e o Squad, para fluxos de trabalho multiagente, isolados por um sandbox no nível do sistema operacional baseado no Microsoft Execution Containers (MXC). [2][3][4]
- Junto com a edição gratuita, a Lablup oferece o AI:GO Enterprise, para distribuição de políticas organizacionais e implantação em rede fechada. [1][6]

## Linha do tempo

- 2026-01: A Lablup apresenta sua solução de IA para desktop com processamento local, o Backend.AI:GO, na CES 2026. [7]
- 2026-11-27: A Lablup lança o AI:GO 2.0, com os agentes de espaço de trabalho Cowork, o modo multiagente Squad e o isolamento por MXC. [1][3][4]

## Fontes

1. Lablup Launches AI:GO 2.0, a Local AI Agent Free from Cloud Costs and Security Concerns. Lablup. publicado 2026-11-27. https://www.lablup.com/press/2026-11-lablup-launches-ai-go-v2 (verificado 2026-11-28; tier 3: official site)
2. Cowork Overview - AI:GO Manual. Lablup (Backend.AI:GO Documentation). https://go.backend.ai/en/manual/cowork/overview/ (verificado 2026-11-28; tier 3: official site)
3. Lablup Launches Local AI App 'AI:GO 2.0' Running Agents on Personal PCs. ETNews. publicado 2026-11-27. https://www.etnews.com/20261127000331 (verificado 2026-11-28; tier 2: academic or news)
4. Running AI on Personal PCs Without the Cloud: Lablup Releases 'AI:GO 2.0'. ZDNet Korea. publicado 2026-11-27. https://zdnet.co.kr/view/?no=20261127153208 (verificado 2026-11-28; tier 2: academic or news)
5. Lablup Launches 'AI:GO 2.0' Running AI Agents on Personal PCs Without Cloud Dependency. AI Times Korea. publicado 2026-11-27. https://www.aitimes.kr/news/articleView.html?idxno=42914 (verificado 2026-11-28; tier 2: academic or news)
6. Lablup Launches Cloud-Free Local AI Desktop App AI:GO 2.0. HelloT. publicado 2026-11-27. https://www.hellot.net/news/article.html?no=116716 (verificado 2026-11-28; tier 2: academic or news)
7. Lablup Unveils On-Device Product 'Backend.AI:GO' at CES 2026. Maeil Business Newspaper (MK). publicado 2026-01. https://www.mk.co.kr/news/business/11923297 (verificado 2026-11-28; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Lablup AI:GO." Versão 4c7c394a, 2026-11-28. https://mimirwiki.com/pt/wiki/lablup-ai-go
