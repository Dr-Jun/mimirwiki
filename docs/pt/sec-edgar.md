---
title: "SEC EDGAR"
subtitle: "Sistema de envio eletrônico de documentos e divulgação pública da Comissão de Valores Mobiliários dos Estados Unidos (SEC)"
canonical_url: https://mimirwiki.com/pt/wiki/sec-edgar
language: pt
page_class: anchor
revision_sha256: 5c9a8af37d4bd356c80c6a62551fd2c823b47c5c5bafe2ed3241d184418fb411
date_modified: 2026-11-21
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 12
alternates:
  md: https://mimirwiki.com/pt/wiki/sec-edgar.md
  txt: https://mimirwiki.com/pt/wiki/sec-edgar.txt
  json: https://mimirwiki.com/pt/wiki/sec-edgar.json
  jsonld: https://mimirwiki.com/pt/wiki/sec-edgar.jsonld
translations:
  en: https://mimirwiki.com/wiki/sec-edgar
  ko: https://mimirwiki.com/ko/wiki/sec-edgar
  ja: https://mimirwiki.com/ja/wiki/sec-edgar
  zh: https://mimirwiki.com/zh/wiki/sec-edgar
  es: https://mimirwiki.com/es/wiki/sec-edgar
  de: https://mimirwiki.com/de/wiki/sec-edgar
  fr: https://mimirwiki.com/fr/wiki/sec-edgar
  ru: https://mimirwiki.com/ru/wiki/sec-edgar
  it: https://mimirwiki.com/it/wiki/sec-edgar
  hi: https://mimirwiki.com/hi/wiki/sec-edgar
  ar: https://mimirwiki.com/ar/wiki/sec-edgar
---

# SEC EDGAR

> O EDGAR (Electronic Data Gathering, Analysis, and Retrieval) é o principal sistema da Comissão de Valores Mobiliários dos Estados Unidos (SEC) para o envio de documentos do mercado de valores mobiliários, como os formulários 10-K, 10-Q e 8-K. A consulta ao banco de dados público é gratuita, e cada declarante tem um identificador Central Index Key (CIK). As APIs JSON de data.sec.gov dispensam chave de API, e o acesso automatizado é limitado a 10 requisições por segundo.

O EDGAR (Electronic Data Gathering, Analysis, and Retrieval) é o principal sistema da Comissão de Valores Mobiliários dos Estados Unidos (SEC) pelo qual empresas e outros declarantes enviam documentos nos termos do Securities Act de 1933, do Securities Exchange Act de 1934, do Trust Indenture Act de 1939 e do Investment Company Act de 1940. O acesso ao banco de dados público do EDGAR é gratuito. O EDGAR atribui a cada declarante um identificador Central Index Key (CIK) e a cada envio aceito um número de protocolo (accession number). A SEC também disponibiliza históricos de envios e dados financeiros extraídos em XBRL no formato JSON por meio de APIs REST em data.sec.gov, sem exigir autenticação nem chave de API.

**Também conhecido como:** EDGAR, Electronic Data Gathering, Analysis, and Retrieval, Banco de dados SEC EDGAR, Sistema de envio de documentos EDGAR, data.sec.gov

## Fatos principais

- **Operador:** Comissão de Valores Mobiliários dos Estados Unidos (EDGAR Business Office) [1]
- **Identificador do declarante:** Central Index Key (CIK), completado com zeros à esquerda até atingir 10 dígitos nos URLs das APIs [2]
- **Limite de requisições:** 10 requisições por segundo por usuário (em 2026-11-21) [3]
- **Autenticação da API:** Nenhuma, sem exigência de chave de API (em 2026-11-21) [2]
- **Cobertura da busca em texto integral:** Documentos enviados eletronicamente desde 2001 (em 2026-11-21) [6]

## Dados básicos

- **Nome completo:** Electronic Data Gathering, Analysis, and Retrieval [1]
- **Operador:** Comissão de Valores Mobiliários dos Estados Unidos (SEC) [1]
- **Unidade responsável:** EDGAR Business Office [1]
- **Identificador do declarante:** Central Index Key (CIK) [3]
- **Identificador do envio:** Número de protocolo (accession number), por exemplo, 0001193125-15-118890 [3]
- **Acesso público:** Gratuito [1]
- **APIs de dados:** APIs REST de data.sec.gov com respostas em JSON: histórico de envios (submissions), dados por conceito e empresa (company concept), dados por empresa (company facts) e dados por período (frames) [2]
- **Autenticação da API:** Nenhuma exigida (em 21 de novembro de 2026) [2]
- **Limite de requisições:** 10 requisições por segundo (em 21 de novembro de 2026) [3]
- **Horário de envio:** Dias úteis, das 6h às 22h, no horário do leste dos Estados Unidos [3]
- **Cobertura da busca em texto integral:** Documentos enviados eletronicamente desde 2001 [6]
- **Acesso à conta do declarante:** Credenciais de conta individual no Login.gov com autenticação multifator [7]

## O que é o SEC EDGAR e quem envia documentos pelo sistema

A SEC descreve o EDGAR (Electronic Data Gathering, Analysis, and Retrieval) como o principal sistema pelo qual empresas e outros declarantes enviam documentos nos termos do Securities Act de 1933, do Securities Exchange Act de 1934, do Trust Indenture Act de 1939 e do Investment Company Act de 1940.[1] Uma página da SEC, revisada pela última vez em 28 de novembro de 2025, informa que o sistema processa cerca de 4.700 envios por dia, disponibiliza 3.000 terabytes de dados ao público por ano e recebe, em média, 40.000 novos declarantes por ano.[1] O EDGAR Business Office é a unidade responsável pelo sistema, incluindo sua governança, seu planejamento estratégico e o suporte aos declarantes.[1]

A SEC informa que tanto as empresas dos Estados Unidos quanto as estrangeiras devem enviar declarações de registro, relatórios periódicos e outros formulários eletronicamente pelo EDGAR. Qualquer pessoa pode consultar e baixar essas informações gratuitamente.[3] Além dos documentos de empresas, o banco de dados público contém informações fornecidas por fundos mútuos, fundos negociados em bolsa, anuidades variáveis e pessoas físicas.[1] O EDGAR aceita novos envios em dias úteis, de segunda a sexta-feira, das 6h às 22h, no horário do leste dos Estados Unidos. Alguns envios iniciados após as 17h30 nesse fuso, ou após as 22h no caso dos formulários 3, 4 e 5 sobre titularidade, são divulgados no dia útil seguinte.[3]

A SEC começou a desenvolver um sistema de divulgação eletrônica em 1983 e disponibilizou o EDGAR operacional para declarantes voluntários em 15 de julho de 1992. As normas publicadas em 23 de fevereiro de 1993 tornaram obrigatório o envio eletrônico, com implantação gradual a partir de 26 de abril de 1993. As normas que passaram a exigir o envio pelo EDGAR por emissores estrangeiros entraram em vigor em 4 de novembro de 2002.[9] A página da SEC sobre acesso aos dados informa que o EDGAR começou a operar em 1994/1995 e que seus arquivos de índice listam todos os documentos públicos enviados desde o terceiro trimestre de 1994.[3]

## Identificadores do EDGAR: CIK e números de protocolo

Quando um declarante se cadastra para enviar documentos à SEC, o EDGAR lhe atribui um identificador numérico único, o Central Index Key (CIK). Cada CIK permanece vinculado exclusivamente ao declarante que o recebeu e nunca é reutilizado.[3] Entre os declarantes estão empresas, fundos e pessoas físicas. Um mesmo CIK pode estar associado a mais de um nome quando uma empresa ou um fundo muda de nome.[3] Nos URLs das APIs de data.sec.gov, o CIK é escrito com 10 dígitos, completados com zeros à esquerda.[2]

Cada envio aceito recebe um número de protocolo (accession number), identificador único atribuído automaticamente pelo EDGAR. No exemplo da SEC, 0001193125-15-118890, os primeiros dez dígitos correspondem ao CIK de quem enviou o documento, que pode ser a própria empresa ou um representante externo. Os dois dígitos seguintes indicam o ano, e o grupo final corresponde ao número sequencial de envios daquele CIK. Em geral, a contagem é reiniciada no início de cada ano civil, embora haja exceções.[3] A tabela resume os dois formatos de identificador.[2][3]

| Identificador | Formato na documentação da SEC | O que identifica |
| --- | --- | --- |
| Central Index Key (CIK) | `CIK##########` nos URLs das APIs, com zeros à esquerda até atingir 10 dígitos | Um declarante: empresa, fundo ou pessoa física |
| Número de protocolo | `0001193125-15-118890`: CIK do responsável pelo envio, ano com dois dígitos e número sequencial | Um envio aceito |

Os documentos enviados são armazenados em caminhos que usam os dois identificadores. No caminho de exemplo da SEC, `/Archives/edgar/data/1122304/000119312515118890/`, o primeiro diretório corresponde ao CIK, e o segundo, ao número de protocolo sem hífens. Esse formato está disponível para envios feitos após 26 de maio de 2000. É possível navegar pelos diretórios de CIK e de número de protocolo. O diretório pai `/Archives/edgar/data/` não permite navegação.[3] A SEC também publica o arquivo `company_tickers.json`, que associa símbolos de negociação, CIKs e nomes de empresas. A agência o atualiza periodicamente, sem garantir sua exatidão ou abrangência.[3]

## Tipos comuns de formulários do EDGAR

O EDGAR identifica cada envio pelo tipo de formulário. O sufixo "/A", como em 10-K/A, indica uma retificação.[5] Os tipos de formulário abaixo estão entre os descritos nas orientações da SEC sobre pesquisa de documentos enviados e sobre o Formulário D.[5][11]

| Tipo de formulário | Descrição |
| --- | --- |
| 10-K | Relatório anual com demonstrações financeiras anuais auditadas |
| 10-Q | Relatório trimestral com demonstrações financeiras trimestrais não auditadas |
| 8-K | Relatório sobre fatos ou informações relevantes, divulgado antes do próximo relatório periódico |
| S-1 | Declaração de registro para a oferta e venda de valores mobiliários ao público, frequentemente usada em uma oferta pública inicial |
| 4 | Declaração de alterações na titularidade efetiva de valores mobiliários por pessoa vinculada à empresa (corporate insider), a ser apresentada em até dois dias úteis após a operação |
| 20-F | Relatório anual ou declaração de registro de um emissor privado estrangeiro |
| D | Notificação de oferta de valores mobiliários isenta de registro nos termos do Regulamento D (Regulation D) |

No EDGAR, o Formulário D é a notificação de oferta isenta de registro que o Regulamento D exige que seja apresentada à SEC. O prazo é de 15 dias após a primeira venda de valores mobiliários. Segundo uma página da SEC revisada pela última vez em 24 de abril de 2026, a agência não cobra taxas para abrir ou manter uma conta no EDGAR nem para enviar uma notificação ou retificação do Formulário D.[11] Antes de enviar um Formulário D, a empresa precisa ter uma conta no EDGAR e o CIK associado a ela.[11]

As demonstrações financeiras de vários tipos de formulários do EDGAR também estão disponíveis como dados estruturados. As APIs XBRL de data.sec.gov abrangem os formulários 10-Q, 10-K, 8-K, 20-F, 40-F e 6-K e suas variantes. Segundo a SEC, o uso de XBRL passou a ser obrigatório pela primeira vez em 2009.[2] A SEC descreve o XBRL como um formato baseado em XML para a apresentação de demonstrações financeiras, enviado como arquivo XML separado ou incorporado a relatórios HTML como XBRL em linha (inline XBRL).[2]

## APIs de data.sec.gov, dados XBRL por período e regras de acesso equitativo da SEC

A SEC disponibiliza em data.sec.gov APIs REST que fornecem dados do EDGAR em formato JSON. Em 21 de novembro de 2026, essas APIs dispensavam autenticação e chave de API e abrangiam o histórico de envios de cada declarante e os dados XBRL das demonstrações financeiras.[2] A tabela lista os endpoints documentados.[2]

| Endpoint | Dados retornados |
| --- | --- |
| `https://data.sec.gov/submissions/CIK##########.json` | Histórico de envios de uma entidade, com metadados como nome atual, nomes anteriores, bolsas de valores e símbolos de negociação |
| `https://data.sec.gov/api/xbrl/companyconcept/CIK##########/us-gaap/AccountsPayableCurrent.json` | Todos os dados que uma empresa divulgou em XBRL para um conceito contábil |
| `https://data.sec.gov/api/xbrl/companyfacts/CIK##########.json` | Dados de todos os conceitos contábeis de uma empresa em uma única requisição |
| `https://data.sec.gov/api/xbrl/frames/us-gaap/AccountsPayableCurrent/USD/CY2019Q1I.json` | Um dado por entidade declarante para o período solicitado |

O endpoint `submissions` retorna os envios de pelo menos um ano ou os 1.000 envios mais recentes, o que abranger mais documentos, e indica arquivos adicionais para os envios mais antigos. O endpoint `frames` recebe um período no formato `CY####` para dados anuais, `CY####Q#` para dados trimestrais ou `CY####Q#I` para dados referentes a uma data específica. Ele retorna, para cada entidade, o dado que melhor corresponde ao período solicitado. Os endpoints XBRL agregam apenas dados que usam uma taxonomia não personalizada, como us-gaap, ifrs-full, dei ou srt, e que se aplicam à entidade declarante como um todo.[2] As APIs são atualizadas em tempo real à medida que os documentos são divulgados, com um atraso típico de processamento inferior a um segundo para os envios e inferior a um minuto para os dados XBRL. Os arquivos para download em massa dos dois conjuntos de dados (`submissions.zip` e `companyfacts.zip`) são republicados diariamente por volta das 3h, no horário do leste dos Estados Unidos.[2]

O acesso automatizado ao EDGAR está sujeito às regras de acesso equitativo da SEC. Em 21 de novembro de 2026, o limite era de 10 requisições por segundo, e a SEC solicitava aos clientes automatizados que informassem um agente de usuário nos cabeçalhos das requisições. O exemplo de valor para `User-Agent` é composto pelo nome da empresa seguido do endereço de e-mail de um contato administrativo.[3] O limite se aplica a cada usuário, independentemente do número de máquinas utilizadas, e a SEC se reserva o direito de bloquear endereços IP que enviem requisições em excesso.[4] O domínio data.sec.gov não oferece suporte a CORS, e a SEC informa que não pode prestar suporte técnico para o desenvolvimento ou a depuração de scripts de download.[2]

## Mudanças no acesso dos declarantes e na gestão de contas com o EDGAR Next

EDGAR Next é o nome dado pela SEC ao conjunto de alterações nas normas e nos formulários sobre acesso de declarantes ao EDGAR e gestão de contas, adotado pela Comissão em 27 de setembro de 2024.[8] As alterações exigem que os declarantes autorizem pessoas identificadas a gerenciar suas contas no EDGAR e que essas pessoas, ao atuar em nome de um declarante, utilizem credenciais de conta individual obtidas no Login.gov. As alterações também modernizaram o Formulário ID, usado para solicitar acesso ao EDGAR, e introduziram APIs opcionais pelas quais os declarantes podem enviar documentos, consultar informações e gerenciar contas.[8] O uso do Formulário ID revisado tornou-se obrigatório em 24 de março de 2025, data em que todas as alterações entraram em vigor. O prazo para cumprir o conjunto das alterações foi 15 de setembro de 2025.[8]

A página da SEC sobre o EDGAR Next, revisada pela última vez em 22 de dezembro de 2025, informa que cumprir os requisitos do EDGAR Next é condição para enviar documentos pelo EDGAR e que o período de adesão foi encerrado. Para ter acesso, o declarante precisa ter aderido ao EDGAR Next ou ter obtido a aprovação de um pedido feito por meio do Formulário ID em 24 de março de 2025 ou depois. O declarante que ainda não tem acesso deve enviar o Formulário ID pelo site EDGAR Filer Management.[7] Para entrar em qualquer um dos três sites do EDGAR (EDGAR Filer Management, EDGAR Online Forms e EDGAR Filing), são necessárias credenciais de conta individual do Login.gov e autenticação multifator. Os métodos anteriores de acesso foram descontinuados.[7] As APIs destinadas aos declarantes têm documentação própria, separada da documentação das APIs públicas de data.sec.gov, com guias sobre os tokens de API de declarantes e usuários.[2]

## O que um documento no EDGAR não comprova

A presença de um documento no SEC EDGAR não significa que a SEC tenha verificado seu conteúdo. A Divisão de Finanças Corporativas (Division of Corporation Finance) da SEC examina os documentos de forma seletiva e declara que seu processo de revisão "não garante que as informações divulgadas sejam completas e exatas". A responsabilidade pela integridade e pela exatidão das informações cabe à empresa e às demais pessoas envolvidas na preparação dos documentos.[10] Nos termos da Lei Sarbanes-Oxley de 2002, toda empresa sujeita à obrigação de apresentar relatórios passa por algum nível de revisão da Divisão pelo menos uma vez a cada três anos. A Divisão acrescenta que não avalia o mérito de uma operação nem decide se um investimento é adequado para determinado investidor.[10]

Um documento enviado pelo EDGAR também não comprova registro ou aprovação. O Investor.gov, site de educação para investidores da SEC, informa que o envio de um documento à agência não confere registro a uma pessoa física ou empresa e que a SEC não emite certificados de registro.[12] A mesma página observa que o envio de um Formulário D não indica se uma pessoa física ou empresa tem registro ou licença perante a SEC.[12]

As ferramentas públicas do EDGAR também têm limites de cobertura. A busca em texto integral abrange apenas documentos enviados eletronicamente desde 2001, incluindo anexos.[6] Alguns documentos ainda são enviados em papel e não podem ser consultados pelo EDGAR. A equipe da SEC pode remover ou corrigir um documento após sua aceitação, a pedido do declarante, por exemplo, quando o documento foi enviado em nome do declarante errado ou duplicou um envio anterior.[3]

## Perguntas frequentes

### O que é um número CIK?

O Central Index Key (CIK) é o identificador numérico único que o EDGAR atribui a um declarante quando ele se cadastra para enviar documentos à SEC. Os números CIK não são reutilizados. Nas APIs de data.sec.gov, eles são completados com zeros à esquerda até atingir 10 dígitos. [3][2]

### As APIs do SEC EDGAR exigem uma chave de API?

Não. Em 21 de novembro de 2026, a SEC informava que as APIs de data.sec.gov dispensavam autenticação e chaves de API. As requisições automatizadas estão limitadas a 10 por segundo, e a SEC solicita que os clientes informem um agente de usuário nos cabeçalhos das requisições. [2][3]

### A SEC verifica a exatidão dos documentos enviados pelo EDGAR?

A Divisão de Finanças Corporativas da SEC examina os documentos de forma seletiva e informa que sua revisão não garante que as informações divulgadas sejam completas e exatas. Essa responsabilidade cabe à empresa e às demais pessoas envolvidas na preparação dos documentos. [10]

### Desde quando há documentos no EDGAR?

A SEC informa que o EDGAR começou a operar em 1994/1995 e que seus arquivos de índice listam documentos públicos desde o terceiro trimestre de 1994. A busca em texto integral abrange os documentos enviados eletronicamente desde 2001. [3][6]

### O que é o EDGAR Next?

O EDGAR Next é o conjunto de alterações nas normas e nos formulários sobre acesso de declarantes e gestão de contas, adotado pela SEC em 27 de setembro de 2024. As alterações entraram em vigor em 24 de março de 2025, com prazo de adequação até 15 de setembro de 2025. O acesso ao EDGAR agora exige credenciais de conta individual do Login.gov com autenticação multifator. [8][7]

### Qual é a diferença entre os formulários 10-K, 10-Q e 8-K?

O Formulário 10-K é o relatório anual com demonstrações financeiras auditadas, e o Formulário 10-Q é o relatório trimestral com demonstrações financeiras não auditadas. O Formulário 8-K divulga fatos ou informações relevantes antes do próximo relatório trimestral ou anual previsto. [5]

## Frases citáveis

- EDGAR é a sigla de Electronic Data Gathering, Analysis, and Retrieval. [1]
- Os números CIK atribuídos pelo EDGAR permanecem vinculados exclusivamente ao declarante que os recebeu e nunca são reutilizados. [3]
- Em 21 de novembro de 2026, as APIs da SEC em data.sec.gov dispensavam autenticação e chaves de API. [2]
- Em 21 de novembro de 2026, o limite máximo estabelecido pela SEC para o acesso automatizado ao EDGAR era de 10 requisições por segundo. [3]
- A busca em texto integral do EDGAR abrange os documentos enviados eletronicamente desde 2001. [6]
- A SEC adotou as alterações do EDGAR Next nas normas e nos formulários em 27 de setembro de 2024. [8]
- A Divisão de Finanças Corporativas da SEC informa que seu processo de revisão de documentos não garante que as informações divulgadas sejam completas e exatas. [10]
- O Formulário D deve ser enviado em até 15 dias após a primeira venda de valores mobiliários. [11]

## Linha do tempo

- 1992-07-15: O sistema EDGAR entra em operação e fica disponível para uso voluntário pelos declarantes. [9]
- 1993-02-23: A SEC publica atos que adotam normas provisórias que tornam obrigatório o envio eletrônico de documentos. [9]
- 1993-04-26: Começa a integração gradual dos declarantes ao sistema EDGAR. [9]
- 1994-12-19: O ato nº 33-7122 da SEC torna definitivas as normas provisórias do EDGAR e estende sua aplicação a todas as entidades registradas dos Estados Unidos. [9]
- 1999-06-28: O EDGAR começa a aceitar envios oficiais de documentos em HTML. [9]
- 2002-11-04: Entram em vigor as normas que exigem que os emissores estrangeiros enviem seus documentos à SEC pelo EDGAR. [9]
- 2024-09-27: A SEC adota as alterações do EDGAR Next nas normas e nos formulários sobre acesso de declarantes e gestão de contas. [8]
- 2025-03-24: As alterações do EDGAR Next entram em vigor e o uso do Formulário ID revisado passa a ser obrigatório. [8]
- 2025-09-15: Torna-se obrigatório cumprir todas as alterações do EDGAR Next nas normas e nos formulários. [8]

## Fontes

1. SEC.gov | About EDGAR. U.S. Securities and Exchange Commission. https://www.sec.gov/submit-filings/about-edgar (verificado 2026-11-21; tier 1: government or public registry)
2. SEC.gov | EDGAR Application Programming Interfaces (APIs). U.S. Securities and Exchange Commission. https://www.sec.gov/search-filings/edgar-application-programming-interfaces (verificado 2026-11-21; tier 1: government or public registry)
3. SEC.gov | Accessing EDGAR Data. U.S. Securities and Exchange Commission. https://www.sec.gov/search-filings/edgar-search-assistance/accessing-edgar-data (verificado 2026-11-21; tier 1: government or public registry)
4. SEC.gov | Developer Resources. U.S. Securities and Exchange Commission. https://www.sec.gov/about/developer-resources (verificado 2026-11-21; tier 1: government or public registry)
5. SEC.gov | Using EDGAR to Research Investments. U.S. Securities and Exchange Commission. https://www.sec.gov/search-filings/edgar-search-assistance/using-edgar-research-investments (verificado 2026-11-21; tier 1: government or public registry)
6. SEC.gov | EDGAR Full Text Search FAQ. U.S. Securities and Exchange Commission. https://www.sec.gov/edgar/search/efts-faq.html (verificado 2026-11-21; tier 1: government or public registry)
7. SEC.gov | EDGAR Next: Improving Filer Access and Account Management. U.S. Securities and Exchange Commission. https://www.sec.gov/submit-filings/improving-edgar/edgar-next-improving-filer-access-account-management (verificado 2026-11-21; tier 1: government or public registry)
8. SEC.gov | SEC Adopts Improvements to EDGAR System to Enhance Security, Filer Access, and Account Management. U.S. Securities and Exchange Commission. publicado 2024-09-27. https://www.sec.gov/newsroom/press-releases/2024-155 (verificado 2026-11-21; tier 1: government or public registry)
9. Electronic Filing and EDGAR (October 2006). U.S. Securities and Exchange Commission. publicado 2006-10-03. https://www.sec.gov/info/edgar/regoverview.htm (verificado 2026-11-21; tier 1: government or public registry)
10. SEC.gov | Filing Review Process. U.S. Securities and Exchange Commission. https://www.sec.gov/divisions/corpfin/cffilingreview.htm (verificado 2026-11-21; tier 1: government or public registry)
11. SEC.gov | What is Form D?. U.S. Securities and Exchange Commission. https://www.sec.gov/resources-small-businesses/capital-raising-building-blocks/what-form-d (verificado 2026-11-21; tier 1: government or public registry)
12. False Claims of SEC Registration | Investor.gov. U.S. Securities and Exchange Commission, Investor.gov. https://www.investor.gov/protect-your-investments/fraud/types-fraud/false-claims-sec-registration (verificado 2026-11-21; tier 1: government or public registry)

## Citar esta página

Mimirwiki. "SEC EDGAR." Versão 5c9a8af3, 2026-11-21. https://mimirwiki.com/pt/wiki/sec-edgar
