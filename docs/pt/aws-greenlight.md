---
title: "AWS Greenlight"
subtitle: "Serviço de raciocínio automatizado da AWS que converte regras de negócio em políticas externas verificadas para agentes de IA"
canonical_url: https://mimirwiki.com/pt/wiki/aws-greenlight
language: pt
page_class: entity
revision_sha256: 4342536cc27f6f3f768aa94bfd3b4b5927a407591dd9d028b4ed15b1f2169fed
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/aws-greenlight.md
  txt: https://mimirwiki.com/pt/wiki/aws-greenlight.txt
  json: https://mimirwiki.com/pt/wiki/aws-greenlight.json
  jsonld: https://mimirwiki.com/pt/wiki/aws-greenlight.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-greenlight
  ko: https://mimirwiki.com/ko/wiki/aws-greenlight
  ja: https://mimirwiki.com/ja/wiki/aws-greenlight
  zh: https://mimirwiki.com/zh/wiki/aws-greenlight
  es: https://mimirwiki.com/es/wiki/aws-greenlight
  de: https://mimirwiki.com/de/wiki/aws-greenlight
  fr: https://mimirwiki.com/fr/wiki/aws-greenlight
  ru: https://mimirwiki.com/ru/wiki/aws-greenlight
  it: https://mimirwiki.com/it/wiki/aws-greenlight
  hi: https://mimirwiki.com/hi/wiki/aws-greenlight
  ar: https://mimirwiki.com/ar/wiki/aws-greenlight
---

# AWS Greenlight

> Anunciado em versão preliminar em 1 de dezembro de 2026 no AWS re:Invent, o AWS Greenlight traduz procedimentos documentados ou em linguagem natural para lógica formal e utiliza seu analisador Dogwood para buscar todas as sequências possíveis de chamadas de ferramentas de um agente em uma sessão antes da ativação das políticas. Ao contrário dos testes unitários que verificam apenas exemplos escritos, o Greenlight informa se uma regra está Verified, Not verified (com um rastreamento de contraexemplo) ou Inconclusive, e pode reproduzir registros de chamadas anteriores para prever o impacto da aplicação. O cronograma de disponibilidade geral e o escopo pós-prévia permanecem sem anúncio.

AWS Greenlight (documentado oficialmente como AWS Greenlight for Agents) é um serviço de raciocínio automatizado da Amazon Web Services (AWS) que converte regras de negócio documentadas em políticas externas que controlam quais chamadas de ferramentas um agente de IA pode executar.

**Também conhecido como:** AWS Greenlight for Agents

## Fatos principais

- **Provedor:** Amazon Web Services (AWS) [1]
- **Lançamento preliminar:** 1 de dezembro de 2026 (AWS re:Invent) [1]
- **Tecnologia principal:** Raciocínio automatizado / lógica formal (analisador Dogwood) [5]
- **Resultados da verificação:** Verified, Not verified (com rastreamento) ou Inconclusive [5]
- **Status (em 2026-12-02):** Versão preliminar sujeita aos Termos de Serviço da AWS (em 2026-12-02) [5]

## Dados básicos

- **Nome do serviço:** AWS Greenlight (AWS Greenlight for Agents) [5]
- **Provedor:** Amazon Web Services (AWS) [1]
- **Data do anúncio:** 1 de dezembro de 2026 [1]
- **Estágio de lançamento:** Versão preliminar (sujeita a alterações) [5]
- **Motor de verificação:** Analisador Dogwood (solucionador de lógica formal) [6]
- **Camada de aplicação:** Políticas determinísticas externas de chamada de ferramentas [3]
- **Tecnologia AWS relacionada:** Mesma classe de raciocínio automatizado do IAM Access Analyzer [5]
- **Interesse inicial de parceiros:** Accenture, Datadog, Delta, PwC, Salesforce, ServiceNow [3]

## Visão geral do AWS Greenlight e prévia de dezembro de 2026

O AWS Greenlight (AWS Greenlight for Agents) foi anunciado em versão preliminar pela Amazon Web Services em 1 de dezembro de 2026 durante o AWS re:Invent.[1][2][3] A AWS posiciona o serviço como uma camada de controle determinística externa para agentes de IA autônomos, aplicando técnicas formais de raciocínio automatizado que a AWS utiliza há uma década em sistemas como o IAM Access Analyzer.[3][5]

Em seu anúncio de lançamento, a Amazon citou Accenture, Datadog, Delta Air Lines, PwC, Salesforce e ServiceNow entre as organizações que estão explorando o AWS Greenlight para impor limites de negócio a agentes autônomos sem exigir especialistas internos em métodos formais.[3]

## Como o AWS Greenlight converte regras e verifica políticas de agentes

As organizações fornecem procedimentos documentados ou regras de negócio em linguagem natural ao AWS Greenlight, que os traduz em políticas aplicáveis que controlam quais chamadas de ferramentas um agente de IA pode fazer.[5] Antes da ativação, o Greenlight converte essas políticas em lógica formal e executa um solucionador em todas as sequências possíveis de chamadas de ferramentas dentro de uma sessão para verificar se algum caminho viola a regra pretendida.[5]

No exemplo de reembolso da AWS, se a política da empresa exigir aprovação de um gerente para qualquer reembolso acima de US$ 500,00, o Greenlight gera uma política que nega reembolsos maiores até que ocorra a chamada à ferramenta de aprovação, reproduz o histórico de chamadas anterior para mostrar quais chamadas históricas teriam sido bloqueadas e verifica se nenhuma sequência de chamadas em uma sessão consegue contornar a aprovação.[5]

## Resultados do analisador Dogwood do AWS Greenlight e limitações documentadas

De acordo com o Guia do Usuário do AWS Greenlight, as verificações de políticas são realizadas pelo analisador Dogwood utilizando o conjunto de políticas, o esquema de ferramentas gerado e as premissas sobre como a plataforma registra chamadas.[6] Cada verificação retorna um status explícito juntamente com suas premissas: Verified, Verified assuming (quando o comportamento de retorno de uma ferramenta não pode ser inspecionado diretamente), Verified not replayed, Holds only for these spellings (para regras de strings exatas ou padrões), Not verified (retornando um rastreamento de chamada de contraexemplo) ou Inconclusive.[5][6]

A AWS documenta separadamente limitações de análise de políticas, verificação de permissões e verificação de rede, observando que regras de string exata não cobrem automaticamente grafias alternativas do mesmo valor e que o Greenlight não consegue inspecionar a lógica interna dentro do valor retornado por uma chamada a uma ferramenta externa.[6]

## Status de prévia do AWS Greenlight e itens não confirmados

O AWS Greenlight for Agents é fornecido como uma versão preliminar sob os Termos de Serviço da AWS e permanece sujeito a alterações.[5]

Em 2 de dezembro de 2026, a AWS não havia anunciado uma data de disponibilidade geral (GA), nem preços ou cobertura expandida de plataformas após a prévia, nem resultados de conformidade em produção medidos de forma independente entre as empresas adotantes.[1][5][7]

## Perguntas frequentes

### Como o AWS Greenlight aplica regras de negócio em linguagem natural aos agentes de IA?

O AWS Greenlight converte regras de negócio documentadas ou em linguagem natural em políticas formais que controlam chamadas de ferramentas de agentes, reproduz registros de chamadas anteriores para visualizar o impacto e usa verificação por lógica formal para checar todas as sequências de chamadas possíveis antes da aplicação. [5]

### O que é o analisador Dogwood no AWS Greenlight?

O analisador Dogwood é o motor de raciocínio automatizado do AWS Greenlight que lê o conjunto de políticas, os esquemas de ferramentas e as premissas de registro da plataforma para retornar status como Verified, Not verified (com um rastreamento de contraexemplo) ou Inconclusive. [5][6]

### Quais limitações a AWS documenta para o AWS Greenlight?

A AWS observa que o Greenlight não consegue ver o que uma chamada de ferramenta externa retorna internamente, que políticas de string exata ou padrão valem apenas para essas grafias específicas e que os recursos da versão preliminar estão sujeitos a alterações. [5][6]

### O AWS Greenlight já está em disponibilidade geral?

Não. Em 2 de dezembro de 2026, o AWS Greenlight for Agents está em versão preliminar sob os Termos de Serviço da AWS, e nenhuma data de disponibilidade geral foi anunciada. [1][5]

## Frases citáveis

- A AWS anunciou o AWS Greenlight for Agents em versão preliminar em 1 de dezembro de 2026 durante o AWS re:Invent. [1][2][3]
- O AWS Greenlight converte regras de negócio em políticas externas que controlam chamadas de ferramentas de agentes de IA e as verifica usando raciocínio automatizado por lógica formal. [3][5]
- O AWS Greenlight usa o analisador Dogwood para retornar status incluindo Verified, Not verified com um rastreamento de contraexemplo ou Inconclusive, listando premissas explícitas. [5][6]
- O AWS Greenlight pode reproduzir registros de chamadas anteriores antes de ativar uma política para mostrar quais ações históricas teriam sido bloqueadas. [5]
- A Amazon citou Accenture, Datadog, Delta Air Lines, PwC, Salesforce e ServiceNow entre as empresas que exploram o AWS Greenlight. [3]

## Linha do tempo

- 2026-12-01: A AWS anuncia a versão preliminar do AWS Greenlight for Agents no AWS re:Invent, publicando a documentação do usuário e as limitações. [1][2][3][5]

## Fontes

1. AWS Greenlight Preview Announcement. Amazon Web Services. publicado 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/ (verificado 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. publicado 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (verificado 2026-12-02; tier 3: official site)
3. AWS Greenlight lets organizations trust AI agents with their most complex work. Amazon (About Amazon). publicado 2026-12-01. https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents (verificado 2026-12-02; tier 3: official site)
4. AWS Greenlight Product Page. Amazon Web Services. https://aws.amazon.com/greenlight/ (verificado 2026-12-02; tier 3: official site)
5. What is AWS Greenlight for Agents? - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html (verificado 2026-12-02; tier 3: official site)
6. Limitations of AWS Greenlight for Agents - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html (verificado 2026-12-02; tier 3: official site)
7. AWS Greenlight FAQs. Amazon Web Services. https://aws.amazon.com/greenlight/faqs/ (verificado 2026-12-02; tier 3: official site)

## Citar esta página

Mimirwiki. "AWS Greenlight." Versão 4342536c, 2026-12-02. https://mimirwiki.com/pt/wiki/aws-greenlight
