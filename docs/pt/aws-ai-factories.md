---
title: "AWS AI Factories"
subtitle: "Infraestrutura dedicada de IA, gerenciada pela AWS e implantada em centros de dados dos clientes"
canonical_url: https://mimirwiki.com/pt/wiki/aws-ai-factories
language: pt
page_class: entity
revision_sha256: 8ebb08bfe8c7b1a85a6c43accfd60e0fb19db87f51ea7e4bd03624a1bbe6883a
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/aws-ai-factories.md
  txt: https://mimirwiki.com/pt/wiki/aws-ai-factories.txt
  json: https://mimirwiki.com/pt/wiki/aws-ai-factories.json
  jsonld: https://mimirwiki.com/pt/wiki/aws-ai-factories.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-ai-factories
  ko: https://mimirwiki.com/ko/wiki/aws-ai-factories
  ja: https://mimirwiki.com/ja/wiki/aws-ai-factories
  zh: https://mimirwiki.com/zh/wiki/aws-ai-factories
  es: https://mimirwiki.com/es/wiki/aws-ai-factories
  de: https://mimirwiki.com/de/wiki/aws-ai-factories
  fr: https://mimirwiki.com/fr/wiki/aws-ai-factories
  ru: https://mimirwiki.com/ru/wiki/aws-ai-factories
  it: https://mimirwiki.com/it/wiki/aws-ai-factories
  hi: https://mimirwiki.com/hi/wiki/aws-ai-factories
  ar: https://mimirwiki.com/ar/wiki/aws-ai-factories
---

# AWS AI Factories

> O AWS AI Factories implanta hardware dedicado de IA e serviços da AWS, totalmente gerenciados, no centro de dados do cliente. O cliente fornece espaço, energia e refrigeração, e a AWS opera os clusters com aceleradores Trainium e GPUs NVIDIA, a rede e o Amazon Bedrock. Em 2 de dezembro de 2026, a AWS passou a oferecer modelos Claude, da Anthropic, e modelos da OpenAI para execução local pelo Amazon Bedrock no AWS AI Factories.

O AWS AI Factories é um serviço de infraestrutura gerenciada da Amazon Web Services (AWS) que implanta e opera recursos dedicados da AWS para computação, redes e armazenamento, além de serviços de software de IA, em um centro de dados próprio do cliente ou em uma instalação de colocation. Apresentado pela primeira vez em 2 de dezembro de 2025, o serviço usa o espaço físico, a energia elétrica e a refrigeração fornecidos pelo cliente, enquanto a AWS gerencia o hardware e os serviços segundo os padrões operacionais e de segurança das Regiões da AWS. Em 2 de dezembro de 2026, a AWS anunciou a disponibilidade local de modelos Claude, da Anthropic, e de modelos da OpenAI por meio do Amazon Bedrock no AWS AI Factories, mantendo a inferência, os prompts e as saídas nas instalações do cliente. Em uma iniciativa separada, a AWS e a Anthropic lançaram o Claude Managed Agents for Amazon Bedrock em versão de prévia pública em 14 Regiões da AWS.

**Também conhecido como:** Amazon Web Services AI Factories, AI Factories

## Fatos principais

- **Lançamento inicial:** 2025-12-02 [1]
- **Adição dos modelos Claude e OpenAI:** 2026-12-02 [2]
- **Prazo de implantação:** Cerca de 3 a 6 meses após a entrega das instalações à AWS (em 2026-12-03) [4]
- **Isolamento de segurança:** AWS Nitro v7 com Zero Operator Access (em 2026-12-03) [6]
- **Modelo de preços:** Preço personalizado após avaliação de cada cliente (em 2026-12-03) [4]

## Dados básicos

- **Provedor:** Amazon Web Services (AWS) [1]
- **Local de implantação:** Centros de dados próprios do cliente ou instalações de colocation [4]
- **Responsabilidade do cliente:** Espaço, energia elétrica e refrigeração do centro de dados [5]
- **Aceleradores de IA:** AWS Trainium (Trn3 e Trn4 UltraServers) e GPUs NVIDIA (P6/P7 UltraServers) (em 2026-12-03) [4]
- **Principais serviços de IA:** Amazon Bedrock e Amazon SageMaker AI [4]
- **Parceiros para modelos de execução local:** Anthropic (Claude) e OpenAI (a disponibilidade varia conforme a localização geográfica) (em 2026-12-03) [2]
- **Rede:** Elastic Fabric Adapter (EFA), NVLink e ponto de presença (PoP) privado do AWS Direct Connect [4]
- **Serviços de armazenamento:** Amazon S3 Express One Zone, Amazon EBS e Amazon FSx para Lustre [4]
- **Acesso ao console:** Console de Gerenciamento da AWS padrão e APIs da Região principal [4]

## Visão geral e arquitetura da infraestrutura do AWS AI Factories

O AWS AI Factories é um serviço de infraestrutura dedicada de IA para instalação local, lançado pela Amazon Web Services em 2 de dezembro de 2025 para empresas, setores regulados e órgãos do setor público com requisitos rigorosos de residência e soberania de dados.[1][3] Os clientes fornecem espaço físico, energia elétrica e refrigeração em centros de dados próprios ou em instalações alugadas de um provedor de colocation. A AWS implanta e gerencia de ponta a ponta todos os componentes de hardware e software, conforme os acordos de nível de serviço (SLAs) específicos de cada serviço.[4][5][6]

Cada instalação do AWS AI Factories usa a mesma arquitetura de computação, redes e armazenamento projetada pela AWS para suas Regiões públicas. A instalação aparece ao lado das Zonas de Disponibilidade nas contas AWS autorizadas do cliente, no Console de Gerenciamento da AWS padrão e nas APIs da Região principal.[4] Entre os aceleradores de IA compatíveis listados nas perguntas frequentes da AWS estão o [AWS Trainium](https://mimirwiki.com/pt/wiki/aws-trainium) (`Trn3 UltraServers` e `Trn4 UltraServers`) e as GPUs [NVIDIA](https://mimirwiki.com/pt/wiki/nvidia) (`P6-B300`, `P7-Rubin`, `P6e-GB200 UltraServers`, `P6e-GB300 UltraServers` e `P7-VeraRubin UltraServers`). Também são compatíveis as famílias de instâncias Amazon EC2 de uso geral (`M`), de computação (`C`), de memória (`R`) e de armazenamento (`I`).[4]

A rede usa uma malha sem bloqueio em escala de petabits com Elastic Fabric Adapter (EFA), NVLink, um ponto de presença (PoP) privado do AWS Direct Connect nas instalações para conectividade local e conexões da AWS Global Network com a Região principal da AWS.[3][4] O armazenamento inclui buckets de diretório do Amazon S3 Express One Zone, Amazon FSx para Lustre e Amazon EBS (`gp3`, `gp2`, `io1`, `io2`, `st1`, `sc1`).[4] Os clientes podem executar Amazon Bedrock, Amazon SageMaker AI, Amazon ECS, Amazon EKS, AWS Batch, NVIDIA AI Enterprise e NVIDIA Run:ai em implantações com várias contas de um único cliente ou em ambientes compartilhados por várias organizações de uma comunidade de confiança.[4]

## Ampliação da oferta de modelos para execução local no AWS AI Factories em dezembro de 2026

Em 2 de dezembro de 2026, durante o AWS re:Invent, a AWS anunciou que o AWS AI Factories passou a oferecer modelos [Claude](https://mimirwiki.com/pt/wiki/claude), da [Anthropic](https://mimirwiki.com/pt/wiki/anthropic), e modelos da [OpenAI](https://mimirwiki.com/pt/wiki/openai) para execução local por meio do Amazon Bedrock.[2][8] Nesse modelo de implantação, a inferência ocorre inteiramente nos aceleradores instalados no centro de dados do cliente e usa as mesmas APIs do Amazon Bedrock disponíveis nas Regiões da AWS. Os prompts e as respostas geradas permanecem dentro do perímetro de segurança do cliente.[2][5][6]

Segundo os anúncios da Amazon e da Anthropic, as famílias de modelos Claude compatíveis com o AWS AI Factories incluem [Claude Opus](https://mimirwiki.com/pt/wiki/claude-opus-5-5), Claude Sonnet, Claude Haiku e [Claude Fable](https://mimirwiki.com/pt/wiki/claude-fable-5-2). A disponibilidade do Claude Fable e dos modelos em geral varia conforme a localização geográfica e os territórios autorizados.[2][5][6] As organizações também podem conectar ferramentas cliente da Anthropic, incluindo Claude Code, Claude Cowork e a interface de bate-papo do Claude, aos endpoints do Amazon Bedrock em execução na sua instalação do AWS AI Factories.[6]

A AWS e a Anthropic afirmaram que nem a AWS nem os provedores de modelos de terceiros acessam o conteúdo dos clientes ou usam seus dados para treinar modelos.[4][6] O AWS Nitro v7 reforça o isolamento de segurança com o recurso Zero Operator Access para AWS Trainium e GPUs NVIDIA. O Amazon Bedrock também aplica o Zero Operator Access durante a inferência.[6][8] A Anthropic informou que os clientes e a AWS definem em conjunto os requisitos de nacionalidade e credenciais de segurança dos operadores e que o recurso Enterprise Frontier Safeguards, da Anthropic, está disponível em versão beta pública para essas implantações.[5] A Amazon e a Anthropic citaram Akbank (Turquia), Forlex (Brasil) e Petrobras (Brasil) entre as organizações que avaliam ou planejam implantações do AWS AI Factories. A página do produto da AWS também cita a HUMAIN.[3][5][6]

## Comparação entre AWS AI Factories e Claude Managed Agents for Amazon Bedrock

No contexto do anúncio de 2 de dezembro de 2026 sobre a execução local de modelos no AWS AI Factories, a AWS e a Anthropic apresentaram o **Claude Managed Agents for Amazon Bedrock**, um serviço separado, em prévia pública, com ambiente de implantação e escopo próprios.[6][7] A AWS publicou o anúncio da prévia em 1º de dezembro de 2026, e a Amazon e a Anthropic destacaram os dois lançamentos em conjunto em 2 de dezembro de 2026.[5][6][7]

| Aspecto | AWS AI Factories (Claude via Bedrock) | Claude Managed Agents for Amazon Bedrock |
| --- | --- | --- |
| Oferta principal | Hardware dedicado de IA e serviços gerenciados pela AWS no centro de dados do cliente | Ambiente gerenciado de execução de agentes, ajustado pela Anthropic e operado pela AWS |
| Ambiente de execução | Centro de dados próprio do cliente ou instalação de colocation (execução local) | Regiões públicas da AWS (14 Regiões no lançamento da prévia) |
| Estágio de lançamento (em 2026-12-03) | Disponível em localidades autorizadas mediante avaliação do cliente | Prévia pública |
| Estrutura de preços | Condições comerciais personalizadas para a infraestrutura e os modelos | Sem cobrança adicional pelo Managed Agents. Há cobrança pelo uso de modelos Claude e de recursos da AWS |
| Governança e isolamento | Zero Operator Access do AWS Nitro v7. Os prompts e as saídas permanecem nas instalações do cliente | Memória e sessões dos agentes no Bedrock, ferramentas e código na conta AWS do cliente, IAM, CloudTrail e CloudWatch |

No Claude Managed Agents for Amazon Bedrock, desenvolvedores definem agentes autônomos de longa duração que planejam, escrevem e executam código, acionam ferramentas e preservam a memória da sessão entre tarefas. Os dados são criptografados em repouso e não são compartilhados com a Anthropic.[6][7] O AWS AI Factories instala hardware físico de computação nas instalações do cliente. O Claude Managed Agents opera em 14 Regiões da AWS na América do Norte, na América do Sul, na Europa e na Ásia-Pacífico.[7]

## Prazo de implantação, preços e escopo atual do AWS AI Factories

A implantação de uma instalação do AWS AI Factories começa com o contato com a equipe de contas da AWS para definir os requisitos, avaliar se o local está pronto, preparar o centro de dados e definir a configuração do hardware.[4] A AWS estima que a implantação leve cerca de 3 a 6 meses após a conclusão dos preparativos e a entrega do centro de dados do cliente à AWS, dependendo da complexidade da configuração e da disponibilidade dos componentes.[4] Os clientes podem ampliar a capacidade ao longo do tempo, adotar gerações mais recentes de aceleradores do EC2 e reservar capacidade computacional por meio do Amazon EC2 Capacity Reservations.[4]

O AWS AI Factories não tem uma tabela pública de preços padronizados. Segundo a AWS, após uma avaliação inicial conjunta, o preço é definido para cada implantação de acordo com a localização, a escala, os aceleradores e serviços escolhidos e a infraestrutura já existente nas instalações.[4] Os preços comerciais dos modelos Claude e OpenAI no AWS AI Factories também são personalizados de acordo com os modelos selecionados e o uso, por meio das equipes de contas da Anthropic, da OpenAI ou da AWS.[4] Em 3 de dezembro de 2026, ainda não haviam sido divulgados publicamente a lista completa de países e localidades autorizados, as variantes exatas dos modelos da OpenAI compatíveis com execução local, os termos contratuais de cada cliente e as combinações de componentes de hardware.[2][4][5]

## Perguntas frequentes

### Onde ocorre a inferência dos modelos ao usar o Claude no AWS AI Factories?

Todo o processamento da inferência, incluindo os prompts e as respostas geradas, ocorre em aceleradores dedicados, gerenciados pela AWS e instalados no centro de dados próprio do cliente ou em uma instalação de colocation. Os dados permanecem dentro do perímetro físico e de segurança do cliente. [2][5][6]

### Qual é a diferença entre o AWS AI Factories e o Claude Managed Agents for Amazon Bedrock?

O AWS AI Factories implanta infraestrutura física dedicada de IA e o Amazon Bedrock no próprio centro de dados do cliente. O Claude Managed Agents for Amazon Bedrock é um serviço separado em nuvem, em prévia pública, que opera em 14 Regiões da AWS para executar agentes autônomos Claude de longa duração. [6][7]

### Os operadores da AWS ou os provedores de modelos podem acessar os dados dos clientes no AWS AI Factories?

A AWS e a Anthropic afirmam que o AWS Nitro v7 e o Amazon Bedrock aplicam o Zero Operator Access para AWS Trainium e GPUs NVIDIA. Com isso, nem os operadores da AWS nem os provedores de modelos acessam o conteúdo dos clientes ou o usam para treinar modelos. [2][4][6]

### Quanto tempo leva a implantação do AWS AI Factories e como o preço é definido?

A AWS estima um prazo de cerca de 3 a 6 meses após a preparação e a entrega do centro de dados do cliente à AWS. Os preços da infraestrutura e dos modelos Claude ou OpenAI para execução local são definidos em uma cotação personalizada após avaliação conjunta. [4]

### Quais aceleradores de IA são compatíveis com o AWS AI Factories?

Segundo as perguntas frequentes do AWS AI Factories em dezembro de 2026, as opções compatíveis incluem o AWS Trainium (Trn3 e Trn4 UltraServers) e as GPUs NVIDIA (P6-B300, P7-Rubin, P6e-GB200, P6e-GB300 e P7-VeraRubin UltraServers). É possível combinar vários tipos de aceleradores na mesma implantação. [4]

## Frases citáveis

- A Amazon Web Services apresentou o AWS AI Factories em 2 de dezembro de 2025 para implantar infraestrutura dedicada de IA, gerenciada pela AWS, nos centros de dados dos clientes. [1]
- Em 2 de dezembro de 2026, a AWS anunciou que os modelos Claude, da Anthropic, e os modelos da OpenAI passaram a estar disponíveis para execução local por meio do Amazon Bedrock no AWS AI Factories, com disponibilidade variável conforme a localização geográfica. [2]
- No AWS AI Factories, os clientes fornecem espaço, energia elétrica e refrigeração no centro de dados, enquanto a AWS implanta e opera a infraestrutura de acordo com os padrões de segurança das Regiões da AWS e os acordos de nível de serviço (SLAs) específicos de cada serviço. [4][5][6]
- O AWS Nitro v7 oferece Zero Operator Access para AWS Trainium e GPUs NVIDIA no AWS AI Factories. Nem a AWS nem os provedores de modelos usam dados dos clientes para treinar modelos. [4][6]
- A AWS estima que a implantação do AWS AI Factories leve cerca de 3 a 6 meses após a preparação e a entrega do centro de dados, com preço personalizado definido após avaliação conjunta. [4]
- O Claude Managed Agents for Amazon Bedrock é um serviço separado em nuvem, anunciado em 1º de dezembro de 2026 e disponível em prévia pública em 14 Regiões da AWS, sem cobrança adicional além do uso dos modelos e dos recursos da AWS. [7]

## Linha do tempo

- 2025-12-02: A AWS lança o AWS AI Factories para oferecer infraestrutura dedicada de IA, gerenciada pela AWS, em centros de dados dos clientes. [1]
- 2026-12-01: A AWS anuncia o Claude Managed Agents for Amazon Bedrock em prévia pública em 14 Regiões da AWS. [7]
- 2026-12-02: A AWS, a Amazon e a Anthropic anunciam a disponibilidade de modelos Claude, da Anthropic, e de modelos da OpenAI para execução local por meio do Amazon Bedrock no AWS AI Factories. [2][5][6]

## Fontes

1. Introducing AWS AI Factories - AWS. Amazon Web Services. publicado 2025-12-02. https://aws.amazon.com/about-aws/whats-new/2025/12/aws-ai-factories/ (verificado 2026-12-03; tier 3: official site)
2. AWS AI Factories now bring Anthropic and OpenAI models to customers' own data centers - AWS. Amazon Web Services. publicado 2026-12-02. https://aws.amazon.com/about-aws/whats-new/2026/12/ai-factories-frontiermodels-on-premises/ (verificado 2026-12-03; tier 3: official site)
3. Amazon Web Services | AI Factories. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/ (verificado 2026-12-03; tier 3: official site)
4. Amazon Web Services | AI Factories FAQs. Amazon Web Services. https://aws.amazon.com/about-aws/global-infrastructure/ai-factories/faqs/ (verificado 2026-12-03; tier 3: official site)
5. Run Claude on premises via AWS AI Factories | Claude by Anthropic. Anthropic. publicado 2026-12-02. https://claude.com/resources/articles/run-claude-on-premises-via-AWS-AI-factories (verificado 2026-12-03; tier 3: official site)
6. AWS and Anthropic bring Claude on-premises via AI Factories. Amazon. publicado 2026-12-02. https://www.aboutamazon.com/news/aws/aws-anthropic-claude-on-premises-managed-agents (verificado 2026-12-03; tier 3: official site)
7. Claude Managed Agents for Amazon Bedrock is now available in preview - AWS. Amazon Web Services. publicado 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/claude-managed-agents-amazon-bedrock-preview/ (verificado 2026-12-03; tier 3: official site)
8. AWS is making Anthropic Claude available on-premises for the first time | TechCrunch. TechCrunch. publicado 2026-12-02. https://techcrunch.com/2026/12/02/aws-is-making-anthropic-claude-available-on-premises-for-the-first-time/ (verificado 2026-12-03; tier 2: academic or news)

## Citar esta página

Mimirwiki. "AWS AI Factories." Versão 8ebb08bf, 2026-12-03. https://mimirwiki.com/pt/wiki/aws-ai-factories
