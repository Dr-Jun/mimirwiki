---
title: "XBRL (Extensible Business Reporting Language)"
subtitle: "Padrão aberto de relatórios digitais para marcar dados financeiros e empresariais em formato legível por máquina"
canonical_url: https://mimirwiki.com/pt/wiki/xbrl
language: pt
page_class: concept
revision_sha256: c7381ccae7e6ede1ccb4acd2595f9d5cc88a8ce9417ef18afac573e9204537e4
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/xbrl.md
  txt: https://mimirwiki.com/pt/wiki/xbrl.txt
  json: https://mimirwiki.com/pt/wiki/xbrl.json
  jsonld: https://mimirwiki.com/pt/wiki/xbrl.jsonld
translations:
  en: https://mimirwiki.com/wiki/xbrl
  ko: https://mimirwiki.com/ko/wiki/xbrl
  ja: https://mimirwiki.com/ja/wiki/xbrl
  zh: https://mimirwiki.com/zh/wiki/xbrl
  es: https://mimirwiki.com/es/wiki/xbrl
  de: https://mimirwiki.com/de/wiki/xbrl
  fr: https://mimirwiki.com/fr/wiki/xbrl
  ru: https://mimirwiki.com/ru/wiki/xbrl
  it: https://mimirwiki.com/it/wiki/xbrl
  hi: https://mimirwiki.com/hi/wiki/xbrl
  ar: https://mimirwiki.com/ar/wiki/xbrl
---

# XBRL (Extensible Business Reporting Language)

> O XBRL é um padrão aberto de relatórios digitais que marca dados financeiros e empresariais para que programas possam interpretar, validar e comparar automaticamente os valores divulgados. Uma taxonomia define os conceitos e suas relações, e um documento de instância associa a esses conceitos valores, períodos e unidades. O Inline XBRL (iXBRL) incorpora as marcações diretamente em documentos HTML ou XHTML e é exigido pelas regras da SEC dos Estados Unidos e pelo ESEF da União Europeia, entre outros regimes.

A Extensible Business Reporting Language (XBRL) é um padrão mundial aberto para estruturar relatórios empresariais e financeiros, associando aos valores divulgados marcações legíveis por máquina, definições e informações de contexto.

**Também conhecido como:** Extensible Business Reporting Language, iXBRL, Inline XBRL

## Fatos principais

- **Organização responsável pelo padrão:** XBRL International [1]
- **Componentes principais:** Taxonomia (conceitos) e fatos da instância (valores) [2]
- **Inline XBRL 1.1:** Recomendação publicada em 18 de novembro de 2013 [1]
- **Regras da SEC dos Estados Unidos:** Regra sobre XBRL de 2009 e regra sobre iXBRL de 2018 (17 CFR §232.405) [3]
- **Obrigação na União Europeia:** Regulamento (UE) 2019/815 sobre o ESEF (XHTML + iXBRL) [5]
- **Taxonomia global:** Taxonomia Contábil IFRS (Fundação IFRS) [7]

## Dados básicos

- **Categoria:** Padrão digital de relatórios empresariais [2]
- **Principal variante:** Inline XBRL (iXBRL) incorporado em HTML ou XHTML [1]
- **Regulamentação nos Estados Unidos:** 17 CFR §232.405 (arquivo de dados interativos) [4]
- **Regulamentação na União Europeia:** Regulamento Delegado (UE) 2019/815 da Comissão [5]
- **Supervisão na União Europeia:** ESMA (relatórios eletrônicos) [6]
- **Taxonomia contábil:** Taxonomia Contábil IFRS [7]

## Como as taxonomias se relacionam com os fatos reportados

O XBRL separa as definições comuns usadas nos relatórios dos valores específicos de cada empresa. Uma **taxonomia** funciona como um dicionário estruturado que define conceitos de reporte (como receita ou ativo total), rótulos, referências e relações matemáticas ou de apresentação.[2][7]

O relatório de cada empresa fornece **fatos**, associando cada valor divulgado a um conceito da taxonomia e a metadados de contexto, como a entidade que reporta, o período contábil, a moeda ou unidade de medida e a precisão. Essa estrutura permite que programas extraiam automaticamente indicadores comparáveis sem precisar coletá-los de texto não estruturado.[2]

## Inline XBRL (iXBRL) para leitura por pessoas e máquinas

Os documentos de instância do XBRL tradicional eram arquivos XML separados, destinados ao processamento por computador. As entidades obrigadas a apresentar relatórios precisavam preparar tanto um relatório HTML legível por pessoas quanto um anexo XBRL separado.[2] O **Inline XBRL (iXBRL)**, padronizado na Recomendação Inline XBRL 1.1 da XBRL International (18 de novembro de 2013), incorpora marcações XBRL legíveis por máquina diretamente em um documento HTML ou XHTML.[1][2]

Como a apresentação e os dados estruturados ficam no mesmo arquivo, reguladores e investidores podem ler a demonstração financeira formatada em um navegador, enquanto programas extraem os fatos exatamente como foram marcados.[1][2]

## Exigências da SEC dos Estados Unidos e da União Europeia (ESEF)

Nos Estados Unidos, a Comissão de Valores Mobiliários (Securities and Exchange Commission, SEC) passou a exigir dados interativos em XBRL para relatórios financeiros por meio da regra final de 10 de fevereiro de 2009. Mais tarde, a regra final de 16 de agosto de 2018 estabeleceu a transição gradual para o Inline XBRL das empresas operacionais e dos fundos abrangidos.[3][8] Os requisitos detalhados de apresentação constam do 17 CFR §232.405.[4]

Na União Europeia, o Regulamento Delegado (UE) 2019/815 da Comissão instituiu o Formato Eletrônico Único Europeu (ESEF), supervisionado pela Autoridade Europeia dos Valores Mobiliários e dos Mercados (ESMA). Os emitentes em mercados regulamentados da UE devem elaborar relatórios financeiros anuais em XHTML e marcar as demonstrações financeiras consolidadas preparadas segundo as IFRS com marcações XBRL alinhadas à Taxonomia Contábil IFRS da Fundação IFRS.[5][6][7]

## Abrangência por jurisdição e qualidade dos dados

O alcance exato das obrigações de apresentação, as datas de implementação gradual e as marcações de extensão específicas de cada empresa que são permitidas variam conforme a jurisdição, o tipo de documento apresentado e o período contábil.[4][5][6] Mesmo quando um documento segue a sintaxe do XBRL, a exatidão da marcação e a comparabilidade entre empresas dependem da escolha adequada dos conceitos e exigem validação independente.[2][7]

## Perguntas frequentes

### Como uma taxonomia XBRL e os fatos reportados funcionam em conjunto?

Uma taxonomia define conceitos padronizados de reporte, como os itens das IFRS ou do US GAAP, e as relações entre eles. Cada relatório associa a esses conceitos valores numéricos, períodos de referência e unidades específicos. [2][7]

### O que o Inline XBRL (iXBRL) acrescenta ao XBRL tradicional?

O iXBRL incorpora marcações XBRL legíveis por máquina diretamente em um arquivo HTML ou XHTML legível por pessoas, eliminando a necessidade de manter um documento separado para os dados em XML. [1][2]

### Como a SEC dos Estados Unidos e a União Europeia usam o XBRL?

A SEC exige a apresentação de dados interativos em Inline XBRL conforme o 17 CFR §232.405. Na UE, o regulamento do ESEF (2019/815) exige relatórios anuais em XHTML com marcações XBRL nas demonstrações financeiras consolidadas preparadas segundo as IFRS. [3][4][5][6]

### O XBRL garante automaticamente que os valores marcados por duas empresas sejam comparáveis?

Não. O XBRL padroniza a estrutura dos dados, mas a exatidão das marcações e o uso de extensões próprias variam conforme a entidade que apresenta o relatório. A comparabilidade exige validação separada. [2][7]

## Frases citáveis

- O XBRL vincula os conceitos de reporte definidos em uma taxonomia aos fatos específicos de cada empresa, que incluem valores, períodos e unidades. [2][7]
- O Inline XBRL (iXBRL 1.1, publicado em 18 de novembro de 2013) incorpora marcações XBRL em HTML ou XHTML, permitindo que um único documento seja lido por pessoas e interpretado automaticamente por programas. [1][2]
- A SEC dos Estados Unidos adotou o XBRL em 2009 e estabeleceu a transição das entidades abrangidas para o Inline XBRL por meio da regra de 16 de agosto de 2018, codificada no 17 CFR §232.405. [3][4][8]
- Nos termos do Regulamento Delegado (UE) 2019/815 (ESEF), os emitentes em mercados regulamentados elaboram relatórios financeiros anuais em XHTML com marcações XBRL nas demonstrações financeiras consolidadas preparadas segundo as IFRS. [5][6][7]

## Linha do tempo

- 2009-02-10: A SEC dos Estados Unidos publica a regra final que adota dados interativos em XBRL para relatórios financeiros (74 FR 6776). [8]
- 2013-11-18: A XBRL International publica a Recomendação Inline XBRL 1.1. [1]
- 2018-08-16: A SEC dos Estados Unidos publica a regra final que estabelece a adoção gradual do Inline XBRL pelas entidades abrangidas (83 FR 40846). [3]
- 2019-05-29: A União Europeia publica o Regulamento Delegado (UE) 2019/815 da Comissão, que institui o ESEF. [5]

## Fontes

1. Inline XBRL Part 1: Specification 1.1. XBRL International. publicado 2013-11-18. https://www.xbrl.org/Specification/inlinexbrl-part1/REC-2013-11-18/inlinexbrl-part1-REC-2013-11-18.html (verificado 2026-12-04; tier 2: academic or news)
2. XBRL and iXBRL: Choosing the Right Format. XBRL International. publicado 2019-10-10. https://www.xbrl.org/guidance/xbrl-and-ixbrl/ (verificado 2026-12-04; tier 2: academic or news)
3. Inline XBRL Filing of Tagged Data (SEC Final Rule, 83 FR 40846). U.S. Federal Register (govinfo.gov). publicado 2018-08-16. https://www.govinfo.gov/content/pkg/FR-2018-08-16/html/2018-14365.htm (verificado 2026-12-04; tier 1: government or public registry)
4. 17 CFR §232.405: Interactive Data File Submissions. Electronic Code of Federal Regulations (eCFR). publicado 2026-12-04. https://www.ecfr.gov/current/title-17/chapter-II/part-232/subject-group-ECFR6529c71dfe2cdfb/section-232.405 (verificado 2026-12-04; tier 1: government or public registry)
5. Commission Delegated Regulation (EU) 2019/815 (ESEF). EUR-Lex (European Union). publicado 2019-05-29. https://eur-lex.europa.eu/eli/reg_del/2019/815/oj/eng (verificado 2026-12-04; tier 1: government or public registry)
6. European Single Electronic Format (ESEF) Electronic Reporting. European Securities and Markets Authority (ESMA). publicado 2026-01-01. https://www.esma.europa.eu/issuer-disclosure/electronic-reporting (verificado 2026-12-04; tier 1: government or public registry)
7. IFRS Accounting Taxonomy. IFRS Foundation. publicado 2026-01-01. https://www.ifrs.org/issued-standards/ifrs-taxonomy/ (verificado 2026-12-04; tier 2: academic or news)
8. Interactive Data to Improve Financial Reporting (SEC Final Rule, 74 FR 6776). U.S. Federal Register (govinfo.gov). publicado 2009-02-10. https://www.govinfo.gov/content/pkg/FR-2009-02-10/html/E9-2334.htm (verificado 2026-12-04; tier 1: government or public registry)

## Citar esta página

Mimirwiki. "XBRL (Extensible Business Reporting Language)." Versão c7381cca, 2026-12-04. https://mimirwiki.com/pt/wiki/xbrl
