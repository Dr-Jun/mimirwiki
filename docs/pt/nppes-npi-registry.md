---
title: "NPPES e o Identificador Nacional de Prestadores (NPI)"
subtitle: "Sistema federal dos EUA que atribui identificadores de 10 dígitos a prestadores de serviços de saúde e os publica no NPI Registry"
canonical_url: https://mimirwiki.com/pt/wiki/nppes-npi-registry
language: pt
page_class: anchor
revision_sha256: dab4418b9824a804e4ccbc2f371844caa6606781a56862ef71ac47ad8b37c543
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/pt/wiki/nppes-npi-registry.md
  txt: https://mimirwiki.com/pt/wiki/nppes-npi-registry.txt
  json: https://mimirwiki.com/pt/wiki/nppes-npi-registry.json
  jsonld: https://mimirwiki.com/pt/wiki/nppes-npi-registry.jsonld
translations:
  en: https://mimirwiki.com/wiki/nppes-npi-registry
  ko: https://mimirwiki.com/ko/wiki/nppes-npi-registry
  ja: https://mimirwiki.com/ja/wiki/nppes-npi-registry
  zh: https://mimirwiki.com/zh/wiki/nppes-npi-registry
  es: https://mimirwiki.com/es/wiki/nppes-npi-registry
  de: https://mimirwiki.com/de/wiki/nppes-npi-registry
  fr: https://mimirwiki.com/fr/wiki/nppes-npi-registry
  ru: https://mimirwiki.com/ru/wiki/nppes-npi-registry
  it: https://mimirwiki.com/it/wiki/nppes-npi-registry
  hi: https://mimirwiki.com/hi/wiki/nppes-npi-registry
  ar: https://mimirwiki.com/ar/wiki/nppes-npi-registry
---

# NPPES e o Identificador Nacional de Prestadores (NPI)

> O NPPES é o sistema do Centers for Medicare & Medicaid Services (CMS) dos EUA que atribui os National Provider Identifiers (NPIs), identificadores padrão da HIPAA de 10 dígitos para prestadores de saúde. Seus dados públicos podem ser pesquisados no NPI Registry, consultados por uma API somente leitura e baixados em arquivos mensais e semanais. Um NPI não confirma que um prestador esteja licenciado ou credenciado.

O National Plan and Provider Enumeration System (NPPES) é o sistema por meio do qual os Centers for Medicare & Medicaid Services (CMS) dos EUA atribuem National Provider Identifiers (NPIs) a prestadores de serviços de saúde. O NPI é o identificador único padrão para prestadores de saúde, adotado nos termos da Health Insurance Portability and Accountability Act of 1996 (HIPAA): trata-se de um identificador numérico de 10 posições, com dígito verificador na 10ª posição, e sem informações sobre o prestador codificadas no número. O CMS publica a parte divulgável publicamente de cada registro do NPPES por meio do site de pesquisa NPI Registry, de uma API somente leitura e de arquivos para download. O CMS afirma que a emissão de um NPI não garante nem valida que um prestador esteja licenciado ou credenciado.

**Também conhecido como:** NPPES, National Plan and Provider Enumeration System, NPI, National Provider Identifier, NPI Registry, NPPES NPI Registry

## Fatos principais

- **Formato do identificador:** 10 dígitos numéricos, sendo o último um dígito verificador de Luhn [4]
- **Operador:** Centers for Medicare & Medicaid Services (CMS) [6]
- **Versão da API pública:** 2.1 (as versões 1.0 e 2.0 foram descontinuadas) (em 2026-11-21) [5]
- **Limite de resultados da API:** 200 registros por requisição, 1.200 por pesquisa usando skip (em 2026-11-21) [5]
- **Periodicidade dos arquivos em massa:** Arquivo mensal de substituição completa, arquivo semanal incremental (em 2026-11-21) [8]

## Dados básicos

- **Nome completo:** National Plan and Provider Enumeration System [6]
- **Operado por:** Centers for Medicare & Medicaid Services (CMS) [6]
- **Identificador emitido:** National Provider Identifier (NPI) [1]
- **Formato do identificador:** Numérico de 10 posições, dígito verificador na posição 10 [3]
- **Algoritmo do dígito verificador:** Fórmula de Luhn (módulo 10, “dobra-soma-dobra”) [4]
- **Base legal:** Simplificação Administrativa da HIPAA, 45 CFR Parte 162, Subparte D [2]
- **Regra final:** 69 FR 3434, publicada em 2004-01-23 [2]
- **Tipos de entidade:** Tipo 1 (indivíduos), Tipo 2 (organizações) [10]
- **Consulta pública:** NPI Registry, npiregistry.cms.hhs.gov [6]
- **API:** API JSON somente leitura, versão 2.1 (em 2026-11-21) [5]
- **Dados em massa:** Arquivo mensal de substituição completa, arquivos semanais incrementais, arquivo mensal de desativação, todos na Versão 2 (em 2026-11-21) [7]
- **Conjunto de códigos de especialidade:** Health Care Provider Taxonomy, mantido pelo National Uniform Claim Committee [11]

## Formato do National Provider Identifier e dígito verificador

O National Provider Identifier (NPI) atribuído pelo NPPES é definido na regulamentação federal como um identificador numérico de 10 posições, sendo a 10ª um dígito verificador, que não contém informação sobre o prestador de saúde.[3] O CMS descreve o NPI como livre de significado embutido (intelligence-free): os dígitos não codificam informações como o estado em que o prestador reside ou sua especialidade médica.[1]

Um documento de requisitos do CMS datado de 23 de janeiro de 2004 especifica que o NPI consiste em nove dígitos numéricos seguidos de um dígito verificador, e que os NPIs são inicialmente emitidos com primeiro dígito 1 ou 2 para não colidir com outros identificadores de emissores de cartão.[4] O dígito verificador é calculado com a fórmula de Luhn para o dígito verificador módulo 10 “dobra-soma-dobra”. Quando um NPI é usado como identificador de emissor de cartão em um cartão padrão de identificação de saúde, ele é precedido pelo prefixo 80840, no qual 80 indica aplicações de saúde e 840 indica os Estados Unidos, e o dígito verificador é sempre calculado como se esse prefixo estivesse presente. Para um NPI escrito sem o prefixo, isso é feito somando a constante 24 à soma de Luhn.[4] No exemplo trabalhado do CMS, o identificador de nove dígitos 123456789 gera o dígito verificador 3 e o NPI 1234567893.[4]

As regras de formato do documento do CMS estão resumidas abaixo.[4]

| Propriedade | Valor |
| --- | --- |
| Comprimento | 10 posições numéricas |
| Estrutura | Identificador de 9 dígitos seguido de 1 dígito verificador |
| Primeiro dígito na emissão inicial | 1 ou 2 |
| Algoritmo do dígito verificador | Fórmula de Luhn (módulo 10 “dobra-soma-dobra”) |
| Prefixo do emissor de cartão | 80840 |
| Constante somada quando o prefixo está ausente | 24 |

## Quem deve obter e usar um National Provider Identifier

O National Provider Identifier deve ser obtido por todo prestador de saúde coberto, termo que a Regra Final do NPI aplica a prestadores de saúde que transmitem qualquer informação de saúde em formato eletrônico em conexão com uma transação para a qual o Secretário do Departamento de Saúde e Serviços Humanos tenha adotado um padrão.[2] Nos termos do 45 CFR 162.410, um prestador coberto deve usar seu NPI para se identificar em transações padrão, divulgar o NPI, mediante solicitação, a qualquer entidade que precise dele para uma transação padrão, e comunicar mudanças nos dados obrigatórios no prazo de 30 dias após a mudança.[3] Planos de saúde e clearinghouses de saúde (health care clearinghouses) devem usar o NPI de qualquer prestador que tenha recebido um em transações padrão, e um plano de saúde não pode exigir que um prestador que já possui NPI obtenha outro.[3]

Um prestador de saúde que não seja entidade coberta também pode obter um NPI.[3] A regulamentação exige ainda que uma organização que seja prestador coberto assegure que os prescritores que são seus membros, empregados ou contratados, e que não são entidades cobertas por si mesmos, obtenham um NPI junto ao NPPES.[3] O preâmbulo da Regra Final cita enfermeiros registrados, higienistas dentais e técnicos como exemplos de pessoas que prestam cuidados de saúde sem necessariamente realizar transações cobertas, mas que, mesmo assim, são elegíveis para NPIs.[2]

A Regra Final do NPI foi publicada em 23 de janeiro de 2004 e entrou em vigor em 23 de maio de 2005, primeiro dia em que os prestadores puderam solicitar o identificador. Prestadores cobertos, clearinghouses de saúde e planos de saúde, exceto pequenos planos de saúde, tinham de cumprir a norma até 23 de maio de 2007, e os pequenos planos de saúde até 23 de maio de 2008.[2] O preâmbulo da Regra Final descreve o NPI como um identificador duradouro. No caso de um indivíduo, ele deve ser permanente, e no de uma organização não é necessário um novo NPI após mudança de propriedade, nome, endereço ou classificação de taxonomia.[2] Um NPI desativado não é atribuído a nenhum outro prestador.[3]

## Tipos de entidade no NPPES: NPIs Tipo 1 e Tipo 2

O NPPES atribui cada National Provider Identifier a um de dois tipos de entidade, escolhido na solicitação do NPI. O Tipo de Entidade 1 abrange indivíduos que prestam cuidados de saúde, como médicos, dentistas, enfermeiros, quiropraxistas, farmacêuticos e fisioterapeutas. O Tipo de Entidade 2 abrange organizações que prestam cuidados de saúde ou fornecem suprimentos de saúde, como hospitais, agências de saúde domiciliar, empresas de ambulância, clínicas em grupo, organizações de manutenção de saúde (HMOs), fornecedores de equipamentos médicos duráveis e farmácias.[10]

O formulário de solicitação CMS-10114 afirma que um empresário individual (sole proprietorship) é um indivíduo do Tipo de Entidade 1 e pode obter apenas um NPI, enquanto um indivíduo constituído como empresa pode manter um NPI do Tipo 1 em nome próprio e um NPI do Tipo 2 para a empresa.[10] Uma organização também pode obter NPIs separados para subpartes, que o formulário descreve como componentes de um prestador organizacional que podem estar em local diferente ou fornecer um tipo diferente de cuidado de saúde.[3][10] Na API do NPI Registry, os dois tipos aparecem como os valores `NPI-1` e `NPI-2`.[5]

Prestadores de saúde podem solicitar um NPI de três formas: online pelo NPPES, por meio de uma organização de Electronic File Interchange que envia os dados da solicitação em lote com a permissão do prestador, ou enviando por correio o formulário em papel CMS-10114 ao NPI Enumerator.[12] Um código primário de Healthcare Provider Taxonomy é obrigatório, e até 15 códigos de taxonomia podem ser informados.[9] O conjunto de códigos de taxonomia é mantido pelo National Uniform Claim Committee (NUCC), e cada código é um valor alfanumérico de dez caracteres organizado em três níveis: agrupamento de prestador, classificação e área de especialização.[11]

## Pesquisa no NPI Registry e API do NPPES (versão 2.1)

O NPI Registry, em npiregistry.cms.hhs.gov, é descrito pelo CMS como um diretório gratuito de todos os registros ativos de National Provider Identifier. Ele exibe as partes de um registro NPI que o CMS considera de relevância pública, incluindo o nome do prestador, a especialidade (taxonomia) e o endereço de atendimento.[6] Os registros podem ser pesquisados por número NPI, tipo de NPI, descrição de taxonomia, nome do prestador ou da organização, nome do responsável autorizado, cidade, estado, país e código postal. A pesquisa retorna apenas os primeiros 2.100 resultados correspondentes. Desde 25 de junho de 2024, o NPPES limita o número de consultas ao Registry que podem ser concluídas por hora, embora a página de pesquisa não informe o número por hora, e a mesma página afirma que consultas em massa devem usar o arquivo de disseminação de dados.[6]

A API do NPPES é uma interface somente leitura que retorna os dados do Registry em JSON e obtém seus dados do NPPES diariamente.[5] Em 2026-11-21, a única versão suportada é a 2.1: o CMS afirma que as versões 1.0 e 2.0 foram descontinuadas e que requisições sem o parâmetro de versão não funcionam mais, e lista a data prevista de descontinuação da versão 2.1 como “TBD” (a definir). O endpoint é `https://npiregistry.cms.hhs.gov/api/?version=2.1`.[5] Os limites de requisição documentados na página de ajuda da API são os seguintes.[5]

| Item | Valor em 2026-11-21 |
| --- | --- |
| Versão suportada | 2.1 |
| `limit` padrão | 10 |
| `limit` máximo | 200 resultados por requisição |
| `skip` máximo | 1.000 registros |
| Registros máximos para um conjunto de critérios | 1.200, em seis requisições |
| Formato de resposta | JSON |

Os parâmetros de pesquisa documentados para a versão 2.1 incluem `number`, `enumeration_type`, `taxonomy_description`, `first_name`, `last_name`, `organization_name`, `city`, `state`, `postal_code`, `country_code`, `limit` e `skip`, e a lista documentada não contém chave de API nem parâmetro de autenticação. Os campos de nome e código postal aceitam um curinga no final após pelo menos dois caracteres.[5] A resposta JSON contém um array de endereços cuja primeira entrada é o local de atendimento principal e cuja segunda entrada é o endereço postal, um array de taxonomias com até 15 entradas, um array de outros identificadores com até 50 entradas, e arrays para outros nomes, endpoints e locais de atendimento adicionais.[5]

## Arquivos para download de disseminação de dados do NPPES

Os dados do NPPES também são publicados como arquivos para download. O CMS começou a divulgar dados de prestadores do NPPES que são divulgáveis nos termos do Freedom of Information Act (FOIA) em setembro de 2007, em duas formas: o NPI Registry, um banco de dados somente de consulta atualizado diariamente, e o arquivo para download. O CMS não cobra nada para visualizar ou baixar os dados.[8] São produzidos três tipos de arquivo: um arquivo mensal completo de substituição, um arquivo incremental semanal e um arquivo completo de substituição de desativações. O arquivo semanal contém apenas os dados de uma determinada semana, incluindo NPIs recém-atribuídos, atualizações e NPIs recém-desativados, e deve ser usado em conjunto com o arquivo mensal mais recente.[8]

O download mensal é um arquivo ZIP que contém um documento de leitura (readme), um documento de valores de códigos, um arquivo de cabeçalho e um arquivo de dados separado por vírgulas, no qual cada valor é delimitado por aspas duplas. O CMS observa que o arquivo de dados ultrapassa 4 GB e que não há help desk nem suporte técnico para baixar ou usar o arquivo.[8] Desde 18 de junho de 2018, cada arquivo compactado também inclui três arquivos de referência: Other Name, Practice Location e Endpoint.[8] Para um NPI desativado, os arquivos divulgam apenas o NPI e sua data de desativação.[8]

Em 2026-11-21, a página de Arquivos NPI oferece apenas arquivos da Versão 2. O NPPES encerrou o suporte à Versão 1 dos arquivos mensais e semanais a partir de 3 de março de 2026, e a Versão 2 tem limites de caracteres ampliados para os campos First Name e Legal Business Name.[7] Em 2026-11-21, a página listava um arquivo mensal datado de 9 de novembro de 2026 (um ZIP de 1.079,11 MB), uma atualização mensal de desativação da mesma data e atualizações semanais cobrindo 2 a 8 de novembro e 9 a 15 de novembro de 2026.[7]

## O que o NPPES e o NPI Registry não verificam

O NPPES e o NPI Registry não verificam a licença nem as credenciais de um prestador. A página de pesquisa do Registry, a página de ajuda da API e a página de Arquivos NPI trazem o mesmo aviso do CMS: “A emissão de um NPI não garante nem valida que o prestador de saúde esteja licenciado ou credenciado.”[5][6][7] Os dados do Registry e dos arquivos para download são os informados ao NPPES pelo próprio prestador, por alguém agindo em seu nome ou pelo responsável autorizado de uma organização, e o CMS pede que os prestadores corrijam informações incorretas.[8]

Vários campos do NPPES que se assemelham a credenciais são fornecidos pelos próprios prestadores. Os elementos de dados divulgados para prestadores individuais incluem número de licença e código do estado da licença.[9] Os códigos de taxonomia são autosselecionados pelo prestador, e o NUCC afirma que o escopo da licença não está no âmbito do conjunto de códigos de taxonomia.[11] O próprio NPI não carrega informação sobre especialidade ou localização.[1]

Alguns dados do NPPES nunca são publicados. Números de Seguro Social (Social Security numbers), Números de Identificação de Contribuinte Individual do IRS (ITIN) e datas de nascimento foram considerados não divulgáveis nos termos do FOIA e não são liberados.[9] Em sentido contrário, um prestador com NPI ativo não pode optar por não divulgar nem suprimir seu registro.[8] O preâmbulo da Regra Final de 2004 também afirmou que os vínculos entre os diversos tipos de NPI não seriam mantidos no sistema de enumeração, e que informações de propriedade e de constituição societária não estariam contidas nele.[2]

## Perguntas frequentes

### O que é um número NPI?

Um National Provider Identifier (NPI) é o identificador único padrão da HIPAA para prestadores de saúde nos Estados Unidos. É um número de 10 dígitos com dígito verificador na última posição e sem informação codificada sobre o prestador, atribuído pelo NPPES, o sistema de enumeração do Centers for Medicare & Medicaid Services. [1][3][6]

### Ter um NPI significa que o prestador tem licença?

Não. O CMS afirma no NPI Registry que a emissão de um NPI não garante nem valida que um prestador de saúde esteja licenciado ou credenciado. Os dados do NPPES são informados pelos próprios prestadores, e os códigos de taxonomia são autosselecionados. [6][8][11]

### Como é calculado o dígito verificador do NPI?

O décimo dígito é um dígito verificador de Luhn (módulo 10, “dobra-soma-dobra”) calculado como se o prefixo 80840 precedesse o número. Quando o prefixo não é escrito, a constante 24 é somada à soma de Luhn. No exemplo do CMS, 123456789 produz o dígito verificador 3, resultando no NPI 1234567893. [4]

### Qual é a diferença entre um NPI Tipo 1 e um Tipo 2?

NPIs do Tipo de Entidade 1 são emitidos para indivíduos que prestam cuidados de saúde, incluindo empresários individuais, que podem obter apenas um NPI. NPIs do Tipo de Entidade 2 são emitidos para organizações, como hospitais, clínicas em grupo e farmácias, e para as suas subpartes. [10]

### Quais são os limites da API do NPI Registry?

Em 2026-11-21, a API suporta apenas a versão 2.1, retorna no máximo 200 resultados por requisição e permite que o parâmetro skip ignore até 1.000 registros, totalizando no máximo 1.200 registros por conjunto de critérios de pesquisa. O CMS direciona usuários em massa para o arquivo de disseminação de dados para download. [5][6]

### Com que frequência os dados públicos do NPPES são atualizados?

O CMS descreve o NPI Registry como atualizado diariamente, e a API obtém dados do NPPES diariamente. O arquivo completo para download é publicado mensalmente, e os arquivos incrementais são publicados semanalmente. [5][8]

## Frases citáveis

- O National Provider Identifier é um identificador numérico de 10 posições, com dígito verificador na 10ª posição. [3]
- O dígito verificador do NPI é calculado com a fórmula de Luhn como se o prefixo 80840 precedesse o número. [4]
- O CMS afirma que a emissão de um NPI não garante nem valida que um prestador de saúde esteja licenciado ou credenciado. [6]
- Em 2026-11-21, a API de consulta do NPPES NPI Registry suporta apenas a versão 2.1. [5]
- Em 2026-11-21, uma consulta à API do NPPES NPI Registry retorna no máximo 200 resultados por requisição. [5]
- O NPPES publica mensalmente um arquivo NPI completo de substituição e, semanalmente, um arquivo NPI incremental. [8]
- A Regra Final do NPI foi publicada no Federal Register em 23 de janeiro de 2004, em 69 FR 3434. [2]
- Números de Seguro Social, Números de Identificação de Contribuinte Individual do IRS e datas de nascimento mantidos no NPPES não são divulgados ao público. [9]

## Linha do tempo

- 2004-01-23: O Departamento de Saúde e Serviços Humanos publica a Regra Final do NPI (69 FR 3434), adotando o National Provider Identifier como identificador único padrão de saúde para prestadores de saúde. [2]
- 2005-05-23: A Regra Final do NPI entra em vigor e os prestadores de saúde podem começar a solicitar NPIs. [2]
- 2006-05-01: O processo Electronic File Interchange para atribuição em lote torna-se disponível. [9]
- 2007-05-23: Data de conformidade para prestadores de saúde cobertos, clearinghouses de saúde e planos de saúde, exceto pequenos planos de saúde. [2]
- 2007-05-30: O CMS publica o Aviso de Disseminação de Dados do NPPES (CMS-6060-N) no Federal Register. [9]
- 2008-05-23: Data de conformidade para pequenos planos de saúde. [2]
- 2018-06-18: O arquivo compactado para download do NPPES passa a incluir os arquivos de referência Other Name, Practice Location e Endpoint. [8]
- 2024-06-25: O NPPES começa a limitar o número de consultas ao NPI Registry que podem ser concluídas por hora. [6]
- 2026-03-03: O NPPES encerra o suporte à Versão 1 dos arquivos mensais e semanais para download. [7]

## Fontes

1. National Provider Identifier Standard (NPI) | CMS. Centers for Medicare & Medicaid Services. https://www.cms.gov/regulations-and-guidance/administrative-simplification/nationalprovidentstand (verificado 2026-11-21; tier 1: government or public registry)
2. HIPAA Administrative Simplification: Standard Unique Health Identifier for Health Care Providers. Federal Register, Department of Health and Human Services. publicado 2004-01-23. https://www.federalregister.gov/documents/2004/01/23/04-1149/hipaa-administrative-simplification-standard-unique-health-identifier-for-health-care-providers (verificado 2026-11-21; tier 1: government or public registry)
3. 45 CFR Part 162 Subpart D: Standard Unique Health Identifier for Health Care Providers. Electronic Code of Federal Regulations (eCFR). https://www.ecfr.gov/current/title-45/subtitle-A/subchapter-C/part-162/subpart-D (verificado 2026-11-21; tier 1: government or public registry)
4. Requirements for National Provider Identifier (NPI) and NPI Check Digit. Centers for Medicare & Medicaid Services. publicado 2004-01-23. https://www.cms.gov/Regulations-and-Guidance/Administrative-Simplification/NationalProvIdentStand/Downloads/NPIcheckdigit.pdf (verificado 2026-11-21; tier 1: government or public registry)
5. NPPES NPI Registry: NPPES API Help. Centers for Medicare & Medicaid Services. https://npiregistry.cms.hhs.gov/api-page (verificado 2026-11-21; tier 1: government or public registry)
6. NPPES NPI Registry: Search NPI Records. Centers for Medicare & Medicaid Services. https://npiregistry.cms.hhs.gov/search (verificado 2026-11-21; tier 1: government or public registry)
7. NPI Files. Centers for Medicare & Medicaid Services. https://download.cms.gov/nppes/NPI_Files.html (verificado 2026-11-21; tier 1: government or public registry)
8. Data Dissemination | CMS. Centers for Medicare & Medicaid Services. https://www.cms.gov/medicare/regulations-guidance/administrative-simplification/data-dissemination (verificado 2026-11-21; tier 1: government or public registry)
9. HIPAA Administrative Simplification: National Plan and Provider Enumeration System Data Dissemination. Federal Register, Centers for Medicare & Medicaid Services. publicado 2007-05-30. https://www.federalregister.gov/documents/2007/05/30/07-2651/hipaa-administrative-simplification-national-plan-and-provider-enumeration-system-data-dissemination (verificado 2026-11-21; tier 1: government or public registry)
10. CMS-10114 National Provider Identifier (NPI) Application/Update Form. Centers for Medicare & Medicaid Services. https://www.cms.gov/Medicare/CMS-Forms/CMS-Forms/downloads/CMS10114.pdf (verificado 2026-11-21; tier 1: government or public registry)
11. National Uniform Claim Committee - Provider Taxonomy. National Uniform Claim Committee. https://www.nucc.org/index.php/code-sets-mainmenu-41/provider-taxonomy-mainmenu-40 (verificado 2026-11-21; tier 3: official site)
12. How to Apply | CMS. Centers for Medicare & Medicaid Services. https://www.cms.gov/medicare/regulations-guidance/administrative-simplification/how-apply (verificado 2026-11-21; tier 1: government or public registry)

## Citar esta página

Mimirwiki. "NPPES e o Identificador Nacional de Prestadores (NPI)." Versão dab4418b, 2026-11-24. https://mimirwiki.com/pt/wiki/nppes-npi-registry
