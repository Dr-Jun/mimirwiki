---
title: "Algoritmo de Luhn"
subtitle: "Fórmula de dígito verificador por módulo 10 para detectar erros de digitação em números de identificação decimais"
canonical_url: https://mimirwiki.com/pt/wiki/luhn-algorithm
language: pt
page_class: concept
revision_sha256: 10bfae8f3b1585c67665a90f3e9f8dcf6c8b9023445a93cff7ab1e595441d0b5
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/pt/wiki/luhn-algorithm.md
  txt: https://mimirwiki.com/pt/wiki/luhn-algorithm.txt
  json: https://mimirwiki.com/pt/wiki/luhn-algorithm.json
  jsonld: https://mimirwiki.com/pt/wiki/luhn-algorithm.jsonld
translations:
  en: https://mimirwiki.com/wiki/luhn-algorithm
  ko: https://mimirwiki.com/ko/wiki/luhn-algorithm
  ja: https://mimirwiki.com/ja/wiki/luhn-algorithm
  zh: https://mimirwiki.com/zh/wiki/luhn-algorithm
  es: https://mimirwiki.com/es/wiki/luhn-algorithm
  de: https://mimirwiki.com/de/wiki/luhn-algorithm
  fr: https://mimirwiki.com/fr/wiki/luhn-algorithm
  ru: https://mimirwiki.com/ru/wiki/luhn-algorithm
  it: https://mimirwiki.com/it/wiki/luhn-algorithm
  hi: https://mimirwiki.com/hi/wiki/luhn-algorithm
  ar: https://mimirwiki.com/ar/wiki/luhn-algorithm
---

# Algoritmo de Luhn

> O algoritmo de Luhn é uma fórmula de dígito verificador por módulo 10 patenteada pelo cientista da IBM Hans Peter Luhn (US2950048A, depositada em 20 de julho de 1954 e concedida em 23 de agosto de 1960). Para detectar erros de digitação, o algoritmo duplica dígitos alternados a partir da direita, soma os algarismos resultantes e verifica se o total é divisível por 10. É usado em números de cartões de pagamento (PAN), nos IMEIs de dispositivos móveis e nos identificadores nacionais de prestadores de serviços de saúde dos EUA (NPI), com validação limitada ao formato.

O algoritmo de Luhn (fórmula de duplicação, soma e duplicação por módulo 10) é um método simples de soma de verificação, criado por Hans Peter Luhn para detectar erros acidentais de transcrição em números de identificação decimais por meio de um dígito verificador no final da sequência.

**Também conhecido como:** Fórmula de Luhn, Algoritmo de módulo 10, Verificação por módulo 10

## Fatos principais

- **Inventor:** Hans Peter Luhn (IBM) [1]
- **Patente dos EUA:** US2950048A (depositada em 1954-07-20, concedida em 1960-08-23) [1]
- **Método:** Dígito verificador por módulo 10, com duplicação, soma e duplicação [5]
- **Principais aplicações:** PAN de cartões de pagamento, IMEI de dispositivos móveis e NPI dos EUA [2]
- **Regra do prefixo para o NPI:** Calculado com o prefixo 80840 (acréscimo da constante 24) [5]
- **Limite da validação:** A validação se limita ao formato e não comprova a emissão [2]

## Dados básicos

- **Categoria:** Algoritmo de soma de verificação ou de dígito verificador [6]
- **Inventor:** Hans Peter Luhn [1]
- **Número da patente:** US2950048A [1]
- **Módulo:** 10 [5]
- **Norma de telecomunicações:** ETSI TS 123 003, Anexo B (IMEI) [4]
- **Norma do setor de saúde:** Especificação do CMS para o dígito verificador do NPI [5]

## Origem e histórico da patente

O algoritmo de Luhn foi inventado por Hans Peter Luhn. O pedido da patente americana US2950048A, intitulada “Computer for Verifying Numbers” (computador para verificação de números), foi depositado em 20 de julho de 1954, e a patente foi concedida em 23 de agosto de 1960.[1] Criada como um método rápido e de baixo custo para detectar erros em registros numéricos, a fórmula entrou em domínio público e se tornou um método padrão de cálculo de dígitos verificadores nos setores financeiro, de telecomunicações e de saúde.[1][4][5]

## Etapas do cálculo por módulo 10

Para validar uma sequência numérica que já contém o dígito verificador no final, o algoritmo duplica um dígito a cada dois, da direita para a esquerda, começando pelo penúltimo. Sempre que a duplicação produz um número de dois algarismos (de 10 a 18), somam-se esses dois algarismos, o que equivale a subtrair 9.[1][5][6]

Os valores resultantes são somados aos dígitos que permaneceram inalterados. Se o resto da divisão do total por 10 for zero, o número passa na verificação de Luhn.[5][6] Para gerar um dígito verificador para uma sequência que ainda não o contém, a duplicação começa pelo último dígito da sequência. O dígito verificador é o valor que falta para que a soma atinja um múltiplo de 10.[5]

## Aplicações em cartões de pagamento, IMEI e NPI dos EUA

O dígito verificador de Luhn é amplamente utilizado em sistemas padronizados de identificação:

- **Números de conta principal (PAN) de cartões de pagamento**: redes de pagamento e comerciantes usam a verificação de Luhn para detectar números de cartão digitados incorretamente antes da autorização.[2]
- **IMEI de dispositivos móveis**: tanto o guia do usuário da base de dados de IMEI da GSMA quanto o Anexo B da norma ETSI TS 123 003 especificam a fórmula de Luhn para calcular o 15º dígito do identificador internacional de equipamento móvel (International Mobile Equipment Identity, IMEI), que funciona como dígito verificador.[3][4]
- **Identificadores nacionais de prestadores de serviços de saúde dos EUA (National Provider Identifiers, NPI)**: os Centers for Medicare & Medicaid Services (CMS) aplicam a fórmula de Luhn aos NPIs de 10 dígitos como se fossem precedidos pelo prefixo `80840` (aplicação na área da saúde e código de país dos EUA). Na prática, soma-se a constante 24 ao validar um NPI de 10 dígitos sem o prefixo.[5]

## Limites da detecção de erros e da verificação do formato

O algoritmo de Luhn detecta qualquer erro de transcrição de um único dígito e a maioria das trocas entre dígitos adjacentes, com exceção da troca entre `09` e `90`. O algoritmo não é uma função de hash criptográfico e não oferece proteção contra falsificação deliberada.[1][6]

Conforme destaca o PCI Security Standards Council (FAQ 1137), passar na verificação de Luhn só confirma a conformidade com o formato. Isso não comprova que um número de cartão de pagamento tenha sido emitido, esteja ativo ou pertença a uma conta válida.[2] O texto integral da norma ISO/IEC 7812-1, disponível mediante pagamento, não foi consultado diretamente. Este verbete baseia-se em documentação do USPTO, do PCI SSC, da GSMA, do ETSI, do CMS e da Apache.[1][2][4][5]

## Perguntas frequentes

### Que tipos de erro o algoritmo de Luhn detecta?

Ele detecta qualquer erro de digitação de um único dígito e a maioria das trocas entre dígitos adjacentes, ajudando a identificar erros acidentais antes do processamento. [1][6]

### Passar na verificação de Luhn comprova que um número de cartão de crédito foi emitido ou está ativo?

Não. Passar na verificação de Luhn só confirma a conformidade com o formato. A emissão do cartão e a situação da conta devem ser verificadas pelo emissor do cartão ou pela rede de pagamento. [2]

### Como o NPI dos EUA utiliza o algoritmo de Luhn de forma diferente?

O CMS calcula o dígito verificador do NPI como se a base de 9 dígitos fosse precedida pelo prefixo 80840 (área da saúde e Estados Unidos). Quando o prefixo é omitido, seu efeito é reproduzido somando-se a constante 24 à soma dos dígitos. [5]

### Onde mais o algoritmo de Luhn é usado além dos cartões de pagamento?

O algoritmo é padronizado para calcular o dígito verificador do IMEI de dispositivos móveis (GSMA e Anexo B da norma ETSI TS 123 003) e dos identificadores nacionais de prestadores de serviços de saúde dos EUA (NPI). [3][4][5]

## Frases citáveis

- Hans Peter Luhn depositou o pedido da patente americana US2950048A em 20 de julho de 1954, e a patente foi concedida em 23 de agosto de 1960. [1]
- A verificação de Luhn duplica dígitos alternados da direita para a esquerda e soma os algarismos dos produtos de dois dígitos. O número passa na verificação se o resto da divisão da soma total por 10 for zero. [1][5][6]
- O algoritmo é usado para calcular dígitos verificadores de PANs de cartões de pagamento, IMEIs de dispositivos móveis (GSMA e Anexo B da norma ETSI TS 123 003) e NPIs dos EUA (CMS, com a constante 24 correspondente ao prefixo 80840). [2][3][4][5]
- Passar na verificação de Luhn só confirma a validade do formato. A verificação não comprova que um cartão de pagamento ou identificador tenha sido emitido ou esteja ativo. [2]

## Linha do tempo

- 1954-07-20: Hans Peter Luhn deposita nos EUA o pedido de patente US2950048A para um computador que verifica números. [1]
- 1960-08-23: A patente americana US2950048A é publicada e concedida. [1]
- 2004-01-23: O CMS publica a especificação do dígito verificador do NPI, que incorpora a fórmula de Luhn com a constante 24 correspondente ao prefixo 80840. [5]
- 2024-09: O ETSI publica a norma TS 123 003 V18.7.0, cujo Anexo B detalha o cálculo do dígito verificador de Luhn para IMEIs de dispositivos móveis. [4]

## Fontes

1. US2950048A: Computer for Verifying Numbers (Hans Peter Luhn). Google Patents (USPTO). publicado 1960-08-23. https://patents.google.com/patent/US2950048A/en (verificado 2026-12-04; tier 2: academic or news)
2. PCI SSC FAQ 1137: Account Number Validation and Issuance Status. PCI Security Standards Council. publicado 2012-07-01. https://www.pcisecuritystandards.org/faqs/1137/ (verificado 2026-12-04; tier 2: academic or news)
3. IMEI Database Device Manufacturers User Guide (Version 4.0). GSMA. publicado 2015-09-01. https://imeidb.gsma.com/imei/resources/documents/IMEIDB_IA_UserGuide.pdf (verificado 2026-12-04; tier 2: academic or news)
4. ETSI TS 123 003 V18.7.0 (Annex B: IMEI Check Digit). European Telecommunications Standards Institute (ETSI). publicado 2024-09-01. https://www.etsi.org/deliver/etsi_ts/123000_123099/123003/18.07.00_60/ts_123003v180700p.pdf (verificado 2026-12-04; tier 2: academic or news)
5. NPI Check Digit Technical Specification. Centers for Medicare & Medicaid Services (CMS). publicado 2004-01-23. https://www.cms.gov/Regulations-and-Guidance/Administrative-Simplification/NationalProvIdentStand/Downloads/NPIcheckdigit.pdf (verificado 2026-12-04; tier 1: government or public registry)
6. LuhnCheckDigit API Documentation (Apache Commons Validator 1.11.0). Apache Software Foundation. publicado 2026-01-01. https://commons.apache.org/proper/commons-validator/apidocs/org/apache/commons/validator/routines/checkdigit/LuhnCheckDigit.html (verificado 2026-12-04; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Algoritmo de Luhn." Versão 10bfae8f, 2026-12-04. https://mimirwiki.com/pt/wiki/luhn-algorithm
