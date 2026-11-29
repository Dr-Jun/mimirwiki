---
title: "Microsoft Copilot"
subtitle: "Assistente de IA generativa da Microsoft para consumidores e empresas, integrado ao Windows, ao Microsoft 365 e ao Azure"
canonical_url: https://mimirwiki.com/pt/wiki/microsoft-copilot
language: pt
page_class: entity
revision_sha256: ba9172df59e97cb246e1b1ea42ec1a046ba1be7d460e68bce28f432b09cff175
date_modified: 2026-11-23
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/microsoft-copilot.md
  txt: https://mimirwiki.com/pt/wiki/microsoft-copilot.txt
  json: https://mimirwiki.com/pt/wiki/microsoft-copilot.json
  jsonld: https://mimirwiki.com/pt/wiki/microsoft-copilot.jsonld
translations:
  en: https://mimirwiki.com/wiki/microsoft-copilot
  ko: https://mimirwiki.com/ko/wiki/microsoft-copilot
  ja: https://mimirwiki.com/ja/wiki/microsoft-copilot
  zh: https://mimirwiki.com/zh/wiki/microsoft-copilot
  es: https://mimirwiki.com/es/wiki/microsoft-copilot
  de: https://mimirwiki.com/de/wiki/microsoft-copilot
  fr: https://mimirwiki.com/fr/wiki/microsoft-copilot
  ru: https://mimirwiki.com/ru/wiki/microsoft-copilot
  it: https://mimirwiki.com/it/wiki/microsoft-copilot
  hi: https://mimirwiki.com/hi/wiki/microsoft-copilot
  ar: https://mimirwiki.com/ar/wiki/microsoft-copilot
---

# Microsoft Copilot

> Em novembro de 2026, o Microsoft Copilot abrange o Copilot Chat gratuito, com fundamentação na web, em copilot.cloud.microsoft; licenças pagas por assento do Microsoft 365 Copilot (complemento empresarial de US$ 30 por usuário/mês; US$ 18 a US$ 32 por usuário/mês nos pacotes Microsoft Copilot Business para pequenas e médias empresas); o plano avançado Microsoft 365 E7; e agentes do Copilot Studio e Cowork com cobrança por uso. No fim de 2026, a Microsoft ampliou seu catálogo de modelos além da OpenAI, integrando os modelos Claude da Anthropic como subprocessador aprovado.

O Microsoft Copilot é a principal família de assistentes de inteligência artificial generativa e plataformas de agentes da Microsoft Corporation, abrangendo interfaces web e móveis para consumidores, o Windows 11, as suítes de produtividade do Microsoft 365 e o Copilot Studio. Baseado em modelos fundacionais de ponta da OpenAI e da Anthropic, em conjunto com dados organizacionais do Microsoft Graph (Work IQ), oferece busca conversacional, síntese de documentos e código, e fluxos de trabalho empresariais autônomos com múltiplas etapas.

**Também conhecido como:** Microsoft 365 Copilot, Copilot Chat, Copilot Studio, Bing Chat

## Fatos principais

- **Desenvolvedora:** Microsoft Corporation (SEC CIK 0000789019) [1]
- **Preço do complemento empresarial:** US$ 30 por usuário/mês (com compromisso anual) (em 2026-11-23) [2]
- **Preços para pequenas e médias empresas:** Complemento de US$ 18/usuário/mês; US$ 23,50 a US$ 32/usuário/mês incluído no Microsoft 365 Business (em 2026-11-23) [2]
- **Limite de duração do turno do agente:** Duração máxima de 90 minutos por turno; 200 chamadas de ferramentas por turno no Copilot Studio (em 2026-11-23) [7]

## Dados básicos

- **Desenvolvedora:** Microsoft Corporation [1]
- **Endpoint web principal:** copilot.microsoft.com (consumidores) / copilot.cloud.microsoft (trabalho e escola) [4]
- **Arquitetura de fundamentação:** Microsoft Graph / Work IQ e índice de busca da Web do Bing [4]
- **Provedores de modelos fundacionais:** OpenAI (Serviço Azure OpenAI) e Anthropic (subprocessador Claude) [5]
- **Licenciamento empresarial:** Complemento Microsoft 365 Copilot, Microsoft 365 E7, Microsoft Copilot Business [3]
- **Plataforma de agentes:** Microsoft Copilot Studio (cobrança por uso ou por pacote de mensagens) [7]
- **Proteção de dados empresarial:** Prompts e respostas comerciais são excluídos do treinamento de modelos fundacionais [6]
- **Contexto de receita da controladora no exercício fiscal de 2026:** US$ 331.839 milhões (US$ 331,84 bilhões) de receita total da Microsoft no exercício de 2026, conforme o Formulário 10-K (exercício encerrado em 30 de junho de 2026) [1]

## Visão geral e arquitetura do produto

O Microsoft Copilot é a marca unificada e a estrutura técnica de orquestração dos assistentes de IA generativa da Microsoft Corporation nas superfícies de consumo, comerciais e de desenvolvedores [1][4]. Lançado originalmente em 2023 como Bing Chat e Microsoft 365 Copilot, antes de ser consolidado sob a marca Microsoft Copilot, a plataforma combina modelos de linguagem de grande porte (LLMs) com índices de busca na web, telemetria do sistema operacional e grafos organizacionais corporativos [1][4].

No núcleo arquitetural da oferta comercial está o **Work IQ** (anteriormente chamado de fundamentação via Microsoft Graph), que conecta os modelos fundacionais aos e-mails, chats do Microsoft Teams, sites do SharePoint, documentos do OneDrive e metadados de calendário do locatário, aplicando os controles de acesso baseado em funções (RBAC) existentes e os rótulos de sensibilidade do Microsoft Purview [4][6]. Quando um usuário corporativo autenticado envia um prompt em `copilot.cloud.microsoft` ou dentro de um aplicativo do Office, o orquestrador do Copilot realiza o pré-processamento e a recuperação semântica no escopo do Microsoft Graph permitido àquele usuário, enriquece o prompt com as citações recuperadas, encaminha a carga ao LLM selecionado e executa verificações pós-processamento de conformidade, fundamentação e IA Responsável antes de transmitir a resposta [4][6].

## Níveis do produto, Microsoft 365 E7 e preços

A Microsoft organiza o Copilot em acesso gratuito para consumidores, chat comercial básico, complementos de produtividade por assento e consumo de agentes por uso [2][3][4]:

| Nível / Plano | Público-alvo | Principais recursos | Preço (em nov. de 2026) |
| --- | --- | --- | --- |
| **Microsoft Copilot (Consumidor)** | Consumidores individuais | Chat com fundamentação na web, geração de imagens, voz, aplicativos para Windows e dispositivos móveis | Gratuito (com o plano pago Copilot Pro) [4] |
| **Microsoft Copilot Chat** | Usuários comerciais e educacionais do Microsoft Entra ID | Chat com fundamentação na web e Proteção de Dados Empresarial (EDP), Copilot Pages, agentes com cobrança por uso | Incluído em licenças elegíveis do M365; agentes cobrados por consumo [4] |
| **Microsoft Copilot Business** | Pequenas e médias empresas (até 300 usuários) | Copilot com fundamentação no trabalho em Word, Excel, PowerPoint, Outlook e Teams | Complemento de US$ 18/usuário/mês; US$ 23,50 a US$ 32/usuário/mês incluído no M365 Business [2] |
| **Microsoft 365 Copilot (Empresarial)** | Locatários empresariais (pré-requisitos E3/E5) | Fundamentação completa com Work IQ, habilidades incorporadas nos aplicativos, consumo de agentes do Copilot Studio incluído | US$ 30/usuário/mês (com compromisso anual) [2][3] |
| **Microsoft 365 E7** | Implantações empresariais de ponta | Suíte empresarial completa que reúne o M365 E5, o Microsoft 365 Copilot e recursos avançados de agentes | Preços por contrato empresarial [3] |

Além do licenciamento por assento, a Microsoft introduziu modelos de consumo medido para fluxos de trabalho autônomos especializados, incluindo **Copilot Cowork**, **Copilot Code** e **Copilot Autopilot**, que podem ser cobrados por uso por meio de uma assinatura vinculada do Azure ou por meio de pacotes de capacidade de Copilot Credit pré-adquiridos [3][5].

## Orquestração multimodelo e integração com a Anthropic

Embora as primeiras versões do Microsoft Copilot dependessem exclusivamente de modelos da OpenAI hospedados no Serviço Azure OpenAI, a Microsoft expandiu o Copilot para uma plataforma de orquestração multimodelo ao longo de 2025 e 2026 [4][5]. Conforme documentado nos termos de serviço comerciais e na documentação do Microsoft Learn, a Microsoft integra seus próprios modelos internos aos modelos de ponta da OpenAI e da Anthropic [4][5].

Especificamente, a Microsoft incorporou a **Anthropic** como subprocessador oficial dos Microsoft Online Services, permitindo que administradores empresariais e criadores no Copilot Studio habilitem os modelos Claude da Anthropic para raciocínio avançado, programação e fluxos de pesquisa com múltiplas etapas no Microsoft 365 Copilot, no Copilot Cowork e no Copilot Studio [5]. Quando os modelos da Anthropic são invocados, os dados do cliente continuam regidos pelos termos comerciais da Microsoft e pelos compromissos de Proteção de Dados Empresarial, embora as solicitações possam ser processadas na infraestrutura gerenciada da Anthropic, sob acordos de proteção de dados de subprocessadores, dependendo da disponibilidade regional [5][6].

## Cotas de execução do Copilot Studio e do runtime de agentes

O Microsoft Copilot Studio funciona como o ambiente de criação low-code e pro-code para criar agentes declarativos personalizados, fluxos de trabalho autônomos e agentes que operam computadores, publicados diretamente no Microsoft Copilot Chat e no Microsoft Teams [4][7]. Para evitar execuções descontroladas e gerenciar a orquestração de múltiplos agentes, a Microsoft impõe cotas de runtime e limites operacionais rígidos aos agentes do Copilot Studio [7]:

- **Duração máxima do turno**: um turno de orquestração de agente pode durar até **90 minutos** (5.400 segundos) antes de expirar [7].
- **Chamadas de ferramentas por turno**: um único turno suporta até **200 chamadas de ferramentas** entre conectores, ações e plugins [7].
- **Tempo limite de ferramentas e conectores individuais**: execuções síncronas padrão de ferramentas ou conectores expiram após **120 segundos** [7].
- **Tempo limite de fluxos de agente e de fluxos de trabalho**: execuções síncronas de fluxos embutidos do Power Automate ou de fluxos de agente têm um limite de **660 segundos** (11 minutos) [7].
- **Agentes conectados e externos**: chamadas delegadas a agentes internos conectados do Copilot Studio podem durar até **5.400 segundos** (90 minutos), enquanto invocações de agentes A2A/MCP externos expiram após **300 segundos** (5 minutos) [7].
- **Contexto da conversa e transmissão**: a orquestração mantém uma janela de contexto deslizante de **100 mensagens** por conversa, e as respostas transmitidas ao vivo no Microsoft Teams são limitadas a **2 minutos** por segmento de transmissão [7].

## Proteção de dados empresarial e governança

Para organizações comerciais, governamentais e educacionais que fazem login com uma conta do Microsoft Entra ID, a Microsoft aplica a **Proteção de Dados Empresarial (EDP)** nos termos do produto da Microsoft e no Adendo de Proteção de Dados (DPA) [6]. Sob a EDP, os prompts dos usuários, os arquivos enviados, os dados de fundamentação do Microsoft Graph e as respostas geradas são isolados logicamente por locatário, criptografados em trânsito e em repouso, e **nunca usados para treinar grandes modelos de linguagem fundacionais ou públicos** [6].

O Copilot herda estritamente as políticas de governança existentes do Microsoft Purview: se um documento estiver criptografado com os Serviços de Gerenciamento de Direitos (RMS) ou tiver um rótulo de sensibilidade que restrinja a extração, o Copilot ou bloqueia a sumarização ou propaga o rótulo restritivo e a marca d'água diretamente para o conteúdo gerado [6]. Os administradores podem auditar todas as interações de prompts, invocações de ferramentas de agentes e citações por meio do Microsoft Purview Audit, da Comunicação de Conformidade e do eDiscovery [6].

## Perguntas frequentes

### Qual é a diferença entre o Microsoft Copilot Chat e o Microsoft 365 Copilot?

O Microsoft Copilot Chat é o assistente básico com fundamentação na web, incluído sem custo adicional por assento para contas elegíveis do Microsoft Entra ID de trabalho e escola em copilot.cloud.microsoft, com Proteção de Dados Empresarial e acesso a agentes com cobrança por uso. O Microsoft 365 Copilot (US$ 30/usuário/mês para empresas) acrescenta a fundamentação do Work IQ (Microsoft Graph) sobre os e-mails, chats e arquivos do usuário, além de integração direta com Word, Excel, PowerPoint, Outlook e Teams. [2][4]

### Quanto custa o Microsoft Copilot Business para pequenas e médias empresas?

Para pequenas e médias empresas (até 300 licenças), o Microsoft Copilot Business está disponível como complemento avulso por US$ 18 por usuário por mês, ou incluído nos planos Microsoft 365 Business Basic, Standard ou Premium, com preços promocionais entre US$ 23,50 e US$ 32 por usuário por mês, com compromisso anual. [2]

### O Microsoft Copilot usa os modelos Claude da Anthropic além dos da OpenAI?

Sim. A Microsoft opera o Copilot em uma arquitetura multimodelo e designou a Anthropic como subprocessador oficial dos Online Services, permitindo que locatários empresariais usem os modelos Claude da Anthropic no Microsoft 365 Copilot, no Copilot Studio e no Copilot Cowork, junto com os modelos da OpenAI e da própria Microsoft. [4][5]

### Quais são os limites de execução e de chamadas de ferramentas para agentes no Microsoft Copilot Studio?

No fim de 2026, um turno de agente do Copilot Studio pode durar até 90 minutos (5.400 segundos) e executar até 200 chamadas de ferramentas por turno. Chamadas síncronas individuais de ferramentas expiram em 120 segundos, fluxos de agente em 660 segundos e chamadas a agentes externos em 300 segundos. [7]

### A Microsoft usa prompts corporativos do Copilot para treinar seus modelos fundacionais de IA?

Não. Sob os compromissos de Proteção de Dados Empresarial (EDP) para usuários comerciais do Microsoft Entra ID, os prompts, o contexto recuperado do Microsoft Graph e as respostas geradas permanecem isolados dentro dos limites do cliente e não são usados para treinar modelos fundacionais. [6]

## Frases citáveis

- O Microsoft 365 Copilot custa US$ 30 por usuário por mês nos planos empresariais, enquanto o Microsoft Copilot Business oferece um complemento de US$ 18 por usuário por mês e pacotes para pequenas e médias empresas de US$ 23,50 a US$ 32 por usuário por mês. [2][3]
- A Microsoft incorporou a Anthropic como subprocessador dos Online Services para fornecer os modelos Claude no Microsoft 365 Copilot, no Copilot Studio e no Copilot Cowork. [5]
- O Microsoft Copilot Studio impõe duração máxima de turno de 90 minutos (5.400 segundos) e até 200 chamadas de ferramentas por turno. [7]
- Chamadas individuais de ferramentas no Copilot Studio expiram após 120 segundos, fluxos de trabalho de agentes após 660 segundos e invocações de agentes externos após 300 segundos. [7]
- Sob a Proteção de Dados Empresarial (EDP), prompts e respostas de usuários comerciais do Microsoft Entra ID não são usados para treinar modelos fundacionais. [6]

## Linha do tempo

- 2023-02: A Microsoft lança o assistente de busca com IA generativa inicial sob o nome Bing Chat. [1]
- 2023-11: O Microsoft 365 Copilot torna-se geralmente disponível para clientes empresariais, e o Bing Chat é rebatizado como Microsoft Copilot. [1]
- 2026-06-30: A Microsoft encerra o exercício fiscal de 2026 com US$ 331,84 bilhões em receita anual, relatando em seu Formulário 10-K a expansão do Copilot pelo Microsoft 365, Windows, GitHub e pela infraestrutura de IA do Azure. [1]
- 2026-11: A Microsoft detalha o Microsoft 365 E7, os preços do Microsoft Copilot Business para pequenas e médias empresas (US$ 18 a US$ 32 por usuário/mês), a integração do subprocessador Claude da Anthropic e os limites de runtime ampliados do Copilot Studio de 90 minutos e 200 chamadas de ferramentas. [2][3][5][7]

## Fontes

1. Microsoft Corporation Form 10-K for the Fiscal Year Ended June 30, 2026. U.S. Securities and Exchange Commission (SEC). publicado 2026-07-29. https://www.sec.gov/Archives/edgar/data/789019/000119312526323660/msft-20260630.htm (verificado 2026-11-23; tier 1: government or public registry)
2. Microsoft Copilot Plans and Pricing - AI for Business | Microsoft 365. Microsoft Corporation. https://www.microsoft.com/en-us/copilot/pricing/business (verificado 2026-11-23; tier 3: official site)
3. License Options for Microsoft Copilot | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/plan/copilot-license-options (verificado 2026-11-23; tier 3: official site)
4. What is Microsoft Copilot? | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/plan/copilot-overview (verificado 2026-11-23; tier 3: official site)
5. Claude models from Anthropic in Microsoft Online Services | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/implement/connect-to-ai-subprocessor (verificado 2026-11-23; tier 3: official site)
6. Enterprise data protection in Microsoft Copilot and Microsoft Copilot Chat | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/copilot/plan/enterprise-data-protection (verificado 2026-11-23; tier 3: official site)
7. Agent runtime limits - Microsoft Copilot Studio | Microsoft Learn. Microsoft Learn. https://learn.microsoft.com/en-us/microsoft-copilot-studio/agents-experience/runtime-limits (verificado 2026-11-23; tier 3: official site)

## Citar esta página

Mimirwiki. "Microsoft Copilot." Versão ba9172df, 2026-11-23. https://mimirwiki.com/pt/wiki/microsoft-copilot
