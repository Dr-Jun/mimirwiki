---
title: "GPT-6 Cyber"
subtitle: "Modelo de IA especializado em cibersegurança da OpenAI na camada Daybreak Red para pesquisa autorizada de vulnerabilidades"
canonical_url: https://mimirwiki.com/pt/wiki/gpt-6-cyber
language: pt
page_class: entity
revision_sha256: 2b280628a4e5f855aca770963030a8d79397de32a2aec65fe370a722e41f6486
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/gpt-6-cyber.md
  txt: https://mimirwiki.com/pt/wiki/gpt-6-cyber.txt
  json: https://mimirwiki.com/pt/wiki/gpt-6-cyber.json
  jsonld: https://mimirwiki.com/pt/wiki/gpt-6-cyber.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-6-cyber
  ko: https://mimirwiki.com/ko/wiki/gpt-6-cyber
  ja: https://mimirwiki.com/ja/wiki/gpt-6-cyber
  zh: https://mimirwiki.com/zh/wiki/gpt-6-cyber
  es: https://mimirwiki.com/es/wiki/gpt-6-cyber
  de: https://mimirwiki.com/de/wiki/gpt-6-cyber
  fr: https://mimirwiki.com/fr/wiki/gpt-6-cyber
  ru: https://mimirwiki.com/ru/wiki/gpt-6-cyber
  it: https://mimirwiki.com/it/wiki/gpt-6-cyber
  hi: https://mimirwiki.com/hi/wiki/gpt-6-cyber
  ar: https://mimirwiki.com/ar/wiki/gpt-6-cyber
---

# GPT-6 Cyber

> Apresentado inicialmente pela OpenAI em 5 de novembro de 2026, o GPT-6 Cyber é uma variante focada em segurança do GPT-6 Astra e o sucessor do GPT-5.6 Cyber dentro do programa Daybreak Red da OpenAI. Em 1º de dezembro de 2026, no AWS re:Invent, a OpenAI e a AWS ampliaram a disponibilidade do GPT-6 Cyber para clientes elegíveis e aprovados no Amazon Bedrock ao lado dos modelos Daybreak Blue GPT-6 Sol e GPT-6 Luna. A OpenAI também anunciou até 25 milhões de dólares em créditos da AWS financiados pela OpenAI (50.000 dólares por cliente elegível de serviços essenciais, com vencimento em 31 de março de 2027) e a integração planejada com o AWS Continuum.

GPT-6 Cyber (listado no Amazon Bedrock como Daybreak Red: GPT-6 Cyber) é um modelo de IA especializado em cibersegurança desenvolvido pela OpenAI para descoberta autorizada de vulnerabilidades, validação de exploits e remediação defensiva.

**Também conhecido como:** Daybreak Red: GPT-6 Cyber, OpenAI GPT-6 Cyber

## Fatos principais

- **Desenvolvedor:** OpenAI [1]
- **Lançamento inicial:** 5 de novembro de 2026 [1]
- **Lançamento no Bedrock:** 1º de dezembro de 2026 (clientes elegíveis) [2]
- **Camada do programa:** Daybreak Red (variante do GPT-6 Astra) [6]
- **Janela de contexto:** 1.050.000 tokens (Amazon Bedrock) [6]

## Dados básicos

- **Nome do modelo:** GPT-6 Cyber (Daybreak Red: GPT-6 Cyber) [6]
- **Desenvolvedor:** OpenAI [1]
- **Anúncio inicial:** 5 de novembro de 2026 [1]
- **Lançamento no Bedrock:** 1º de dezembro de 2026 [6]
- **Linhagem:** Variante do GPT-6 Astra; sucessor do GPT-5.6 Cyber [6]
- **Política de acesso:** Restrito a clientes aprovados (Trusted Access) [6]
- **Janela de contexto:** 1.050.000 tokens [6]
- **Ajuste fino:** Não suportado no Amazon Bedrock [6]
- **Fim de vida útil mínimo:** Não antes de 1º de dezembro de 2027 [6]
- **Programa de créditos:** Até US$ 25M no total (US$ 50K por cliente elegível) [2]

## Visão geral e linhagem do modelo GPT-6 Cyber

O GPT-6 Cyber é um modelo de IA especializado em cibersegurança desenvolvido pela OpenAI e posicionado na camada Red do programa de segurança Daybreak da OpenAI. De acordo com o cartão do modelo no Amazon Bedrock, o Daybreak Red: GPT-6 Cyber é uma variante especializada em cibersegurança do OpenAI GPT-6 Astra e o sucessor direto do GPT-5.6 Cyber.[6]

A OpenAI apresentou originalmente o GPT-6 Cyber em 5 de novembro de 2026, descrevendo-o como um modelo treinado para encontrar e validar vulnerabilidades exploráveis e auxiliar na remediação, respeitando limites rígidos de escopo definidos pelos pesquisadores. A OpenAI e a AWS distinguem o Daybreak Red (GPT-6 Cyber) do Daybreak Blue, que engloba o GPT-6 Sol e o GPT-6 Luna.[1][2][3]

## Capacidades relatadas e alinhamento de escopo do GPT-6 Cyber

Em seu anúncio de 5 de novembro de 2026, a OpenAI informou que o GPT-6 Cyber atingiu 48,5% no ExploitGym, um benchmark que mede se um modelo consegue explorar uma vulnerabilidade especificada, acima dos 32,1% do GPT-5.6 Cyber (uma melhoria relativa de 51%). A OpenAI também declarou que pesquisadores internos usaram o GPT-6 Cyber para desenvolver 948 exploits de escalonamento de privilégios no Linux e identificar 81 vulnerabilidades de alta gravidade anteriormente desconhecidas no Firefox.[1]

Para limitar testes não intencionais fora do escopo, a OpenAI treinou o GPT-6 Cyber especificamente na conformidade com limites. Na avaliação de alinhamento da OpenAI, o modelo evitou explorar serviços fora do escopo em 99,93% dos testes sem seu prompt de implantação e em 100% dos testes com o prompt de implantação.[1]

## GPT-6 Cyber no Amazon Bedrock e controles de governança

Em 1º de dezembro de 2026, no AWS re:Invent, a OpenAI e a AWS anunciaram que o GPT-6 Cyber (Daybreak Red) e os modelos GPT-6 Sol e GPT-6 Luna (Daybreak Blue) estavam disponíveis no Amazon Bedrock para clientes elegíveis e aprovados nas regiões suportadas. No Bedrock, o GPT-6 Cyber oferece uma janela de contexto de 1.050.000 tokens, não oferece suporte a ajuste fino e pode ser acessado pelos endpoints bedrock-runtime e bedrock-mantle.[2][3][6]

Devido à sua utilidade em segurança ofensiva, o acesso no Amazon Bedrock é restrito pelos programas AWS Trusted Access. Os clientes também devem escolher uma configuração de retenção de segurança: inscrever-se no Private Safety Processing (prévia pública), que armazena o conteúdo retido em um bucket do Amazon S3 de propriedade do cliente criptografado com uma chave do AWS KMS do cliente, ou usar o armazenamento gerenciado pela Amazon por meio do modo de retenção de dados aws_review. O Amazon Bedrock lista uma data mínima de fim de vida útil não anterior a 1º de dezembro de 2027, com um período legado de pelo menos seis meses.[6]

## Programa de créditos do GPT-6 Cyber, AWS Continuum e roteiro

Junto com o lançamento no Bedrock, a OpenAI anunciou até 25 milhões de dólares em créditos da AWS financiados pela OpenAI para clientes elegíveis da AWS em setores de serviços essenciais, incluindo saúde e serviços financeiros. Cada organização qualificada pode receber até 50.000 dólares para uso em modelos Daybreak elegíveis no Amazon Bedrock, com vencimento dos créditos em 31 de março de 2027. A elegibilidade para o programa de créditos é separada da aprovação de acesso ao modelo.[2][4][5]

A OpenAI e a AWS também anunciaram planos para conectar o AWS Continuum para vulnerabilidades de código ao Daybreak e ao Codex, permitindo que as equipes de segurança priorizem falhas exploráveis usando evidências em tempo real de rede e permissões da AWS, e citaram o JPMorgan Chase como cliente corporativo que aplica modelos Cyber da OpenAI no Bedrock para red teaming e testes de penetração. A OpenAI ainda deu uma prévia de que o GPT-6.2 Cyber chegará em breve ao Bedrock, embora a data exata de lançamento, os desembolsos efetivos de créditos e os resultados medidos de implantação corporativa permaneçam sem confirmação em 2 de dezembro de 2026.[2][4]

## Perguntas frequentes

### Quando o GPT-6 Cyber foi lançado inicialmente em comparação ao lançamento no Amazon Bedrock?

A OpenAI apresentou inicialmente o GPT-6 Cyber em 5 de novembro de 2026. O anúncio de 1º de dezembro de 2026 no AWS re:Invent ampliou a disponibilidade para clientes elegíveis do Amazon Bedrock. [1][2]

### Qual é a diferença entre Daybreak Red e Daybreak Blue no Amazon Bedrock?

Dentro do programa Daybreak da OpenAI no Amazon Bedrock, Daybreak Red refere-se ao GPT-6 Cyber, enquanto Daybreak Blue refere-se ao GPT-6 Sol e ao GPT-6 Luna. [2][3]

### Quem pode acessar o GPT-6 Cyber no Amazon Bedrock?

O acesso é limitado a clientes elegíveis e aprovados nos programas Trusted Access em regiões da AWS suportadas. Os usuários também devem habilitar o Private Safety Processing com seu próprio bucket S3 e chave KMS ou a retenção de dados aws_review gerenciada pela Amazon. [6]

### Como funciona o programa de créditos da AWS OpenAI Daybreak?

A OpenAI anunciou até 25 milhões de dólares em créditos da AWS financiados pela OpenAI para clientes elegíveis da AWS em setores de serviços essenciais, oferecendo até 50.000 dólares por cliente elegível para modelos Daybreak qualificados no Bedrock. Os créditos expiram em 31 de março de 2027, e a elegibilidade aos créditos é independente da aprovação de acesso ao modelo. [2][5]

## Frases citáveis

- A OpenAI apresentou o GPT-6 Cyber em 5 de novembro de 2026, relatando pontuação de 48,5% no ExploitGym em comparação com 32,1% do GPT-5.6 Cyber. [1]
- A documentação da AWS descreve o Daybreak Red: GPT-6 Cyber como uma variante especializada em cibersegurança do GPT-6 Astra e sucessor do GPT-5.6 Cyber com janela de contexto de 1.050.000 tokens. [6]
- Em 1º de dezembro de 2026, a OpenAI e a AWS disponibilizaram o Daybreak Red (GPT-6 Cyber) e o Daybreak Blue (GPT-6 Sol e GPT-6 Luna) no Amazon Bedrock para clientes elegíveis. [2][3][4]
- A OpenAI anunciou até 25 milhões de dólares em créditos da AWS financiados pela OpenAI (50.000 dólares por cliente elegível de serviços essenciais) com vencimento em 31 de março de 2027. [2][4][5]
- O acesso ao GPT-6 Cyber no Bedrock exige aprovação no Trusted Access e Private Safety Processing (S3/KMS do cliente) ou retenção aws_review gerenciada pela Amazon. [6]
- A OpenAI antecipou que o GPT-6.2 Cyber chegará em breve ao Amazon Bedrock, sem anunciar uma data específica de lançamento. [2]

## Linha do tempo

- 2026-11-05: A OpenAI apresenta o GPT-6 Cyber, relatando avanços no ExploitGym em relação ao GPT-5.6 Cyber e avaliações de alinhamento de escopo para pesquisa de segurança autorizada. [1]
- 2026-12-01: OpenAI e AWS lançam o Daybreak Red: GPT-6 Cyber e modelos Daybreak Blue no Amazon Bedrock para clientes elegíveis, junto com até 25 milhões de dólares em créditos da AWS e integração planejada com o AWS Continuum. [2][3][4]
- 2027-03-31: Data programada de expiração dos créditos da AWS Daybreak financiados pela OpenAI anunciados no AWS re:Invent 2026. [2]

## Fontes

1. GPT-6 Cyber: Advancing the frontier of aligned cybersecurity agents. OpenAI. publicado 2026-11-05. https://openai.com/index/introducing-gpt-6-cyber/ (verificado 2026-12-02; tier 3: official site)
2. OpenAI and AWS expand partnership at re:Invent. OpenAI. publicado 2026-12-01. https://openai.com/index/openai-aws-reinvent-2026/ (verificado 2026-12-02; tier 3: official site)
3. Daybreak Red: GPT-6 Cyber and Daybreak Blue: GPT-6 Sol & GPT-6 Luna from OpenAI are now available on Amazon Bedrock. Amazon Web Services. publicado 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/ (verificado 2026-12-02; tier 3: official site)
4. AWS and OpenAI partner to help enterprises secure, build, and scale AI. Amazon (About Amazon). publicado 2026-12-01. https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai (verificado 2026-12-02; tier 3: official site)
5. OpenAI and AWS Partner Overview. OpenAI. https://openai.com/business/partners/aws/ (verificado 2026-12-02; tier 3: official site)
6. Daybreak Red: GPT-6 Cyber - Amazon Bedrock User Guide. Amazon Web Services. publicado 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-cyber.html (verificado 2026-12-02; tier 3: official site)

## Citar esta página

Mimirwiki. "GPT-6 Cyber." Versão 2b280628, 2026-12-02. https://mimirwiki.com/pt/wiki/gpt-6-cyber
