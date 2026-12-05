---
title: "XBRL (lenguaje extensible de informes empresariales)"
subtitle: "Estándar abierto de información digital para etiquetar datos financieros y empresariales en un formato legible por máquina"
canonical_url: https://mimirwiki.com/es/wiki/xbrl
language: es
page_class: concept
revision_sha256: f301a3a6256c1cd4f1560995e6b2a6e5bff8c637c6679e73133c3e3c747a9238
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/xbrl.md
  txt: https://mimirwiki.com/es/wiki/xbrl.txt
  json: https://mimirwiki.com/es/wiki/xbrl.json
  jsonld: https://mimirwiki.com/es/wiki/xbrl.jsonld
translations:
  en: https://mimirwiki.com/wiki/xbrl
  ko: https://mimirwiki.com/ko/wiki/xbrl
  ja: https://mimirwiki.com/ja/wiki/xbrl
  zh: https://mimirwiki.com/zh/wiki/xbrl
  de: https://mimirwiki.com/de/wiki/xbrl
  fr: https://mimirwiki.com/fr/wiki/xbrl
  pt: https://mimirwiki.com/pt/wiki/xbrl
  ru: https://mimirwiki.com/ru/wiki/xbrl
  it: https://mimirwiki.com/it/wiki/xbrl
  hi: https://mimirwiki.com/hi/wiki/xbrl
  ar: https://mimirwiki.com/ar/wiki/xbrl
---

# XBRL (lenguaje extensible de informes empresariales)

> XBRL es un estándar abierto de información digital que etiqueta los datos financieros y empresariales para que el software pueda interpretarlos, validarlos y comparar las cifras de forma automática. Una taxonomía define los conceptos y sus relaciones, y un documento de instancia asocia valores, períodos y unidades a esos conceptos. Inline XBRL (iXBRL) incorpora las etiquetas directamente en documentos HTML o XHTML. Su uso es obligatorio en marcos regulatorios como el de la SEC de Estados Unidos y el ESEF de la Unión Europea.

El lenguaje extensible de informes empresariales (XBRL, por sus siglas en inglés) es un estándar mundial abierto que estructura los informes empresariales y financieros mediante etiquetas legibles por máquina, definiciones e información contextual asociadas a los valores declarados.

**También conocido como:** Extensible Business Reporting Language, iXBRL, Inline XBRL

## Datos clave

- **Organismo responsable del estándar:** XBRL International [1]
- **Componentes principales:** Taxonomía (conceptos) y hechos de instancia (valores) [2]
- **Inline XBRL 1.1:** Recomendación publicada el 18 de noviembre de 2013 [1]
- **Normas de la SEC de Estados Unidos:** Norma sobre XBRL de 2009 y norma sobre iXBRL de 2018 (17 CFR §232.405) [3]
- **Obligación en la Unión Europea:** Reglamento (UE) 2019/815 sobre el ESEF (XHTML e iXBRL) [5]
- **Taxonomía mundial:** Taxonomía Contable NIIF (Fundación IFRS) [7]

## Datos básicos

- **Categoría:** Estándar de presentación digital de información empresarial [2]
- **Variante principal:** Inline XBRL (iXBRL) integrado en HTML o XHTML [1]
- **Normativa de Estados Unidos:** 17 CFR §232.405 (archivo de datos interactivos) [4]
- **Normativa de la Unión Europea:** Reglamento Delegado (UE) 2019/815 de la Comisión [5]
- **Supervisión en la Unión Europea:** ESMA (presentación electrónica de información) [6]
- **Taxonomía contable:** Taxonomía Contable NIIF [7]

## Relación entre las taxonomías y los hechos declarados

XBRL separa las definiciones comunes de los informes de las cifras propias de cada empresa. Una **taxonomía** funciona como un diccionario estructurado que define los conceptos sobre los que se informa (como los ingresos o el total de activos), así como sus etiquetas, referencias y relaciones matemáticas o de presentación.[2][7]

El informe de cada empresa aporta **hechos** y vincula cada valor declarado con un concepto de la taxonomía y con metadatos de contexto, como la entidad que presenta el informe, el período contable, la moneda o unidad de medida y la precisión. Esta estructura permite al software extraer automáticamente métricas comparables sin tener que buscarlas en texto no estructurado.[2]

## Inline XBRL (iXBRL) para la lectura por personas y programas

Los documentos de instancia de XBRL tradicional eran archivos XML separados destinados al procesamiento informático. Las entidades obligadas a presentar información debían preparar tanto un informe HTML legible por personas como un anexo XBRL independiente.[2] **Inline XBRL (iXBRL)**, normalizado en la Recomendación Inline XBRL 1.1 de XBRL International (18 de noviembre de 2013), incorpora etiquetas XBRL legibles por máquina directamente en un documento HTML o XHTML.[1][2]

Como la presentación y los datos estructurados se encuentran en un mismo archivo, los reguladores y los inversores pueden leer los estados financieros con su formato en un navegador, mientras que el software extrae los hechos etiquetados exactos del mismo documento.[1][2]

## Requisitos de la SEC de Estados Unidos y de la Unión Europea (ESEF)

En Estados Unidos, la Comisión de Bolsa y Valores (SEC, por sus siglas en inglés) exigió por primera vez el uso de datos interactivos en XBRL para la presentación de información financiera en su norma definitiva del 10 de febrero de 2009. Más adelante, adoptó la norma definitiva del 16 de agosto de 2018, que estableció la transición por fases a Inline XBRL para las empresas operativas y los fondos sujetos a ella.[3][8] Los requisitos detallados de presentación se recogen en 17 CFR §232.405.[4]

En la Unión Europea, el Reglamento Delegado (UE) 2019/815 de la Comisión estableció el formato electrónico único europeo (ESEF, por sus siglas en inglés), supervisado por la Autoridad Europea de Valores y Mercados (ESMA). Los emisores de los mercados regulados de la UE deben elaborar sus informes financieros anuales en XHTML y etiquetar los estados financieros consolidados elaborados conforme a las NIIF con etiquetas XBRL acordes con la Taxonomía Contable NIIF de la Fundación IFRS.[5][6][7]

## Alcance por jurisdicción y calidad de los datos

El alcance exacto de la obligación de presentar información, las fechas de aplicación gradual y las etiquetas de extensión propias de cada empresa que se permiten varían según la jurisdicción, el tipo de documento presentado y el período contable.[4][5][6] Incluso cuando un documento cumple la sintaxis de XBRL, la exactitud del etiquetado y la comparabilidad entre empresas dependen de que se elijan los conceptos adecuados y requieren una validación independiente.[2][7]

## Preguntas frecuentes

### ¿Cómo se relacionan una taxonomía XBRL y los hechos declarados?

Una taxonomía define conceptos normalizados y sus relaciones, como las partidas de las NIIF o de los principios contables estadounidenses (US GAAP). Cada informe asocia a esos conceptos valores numéricos, períodos de información y unidades concretos. [2][7]

### ¿Qué aporta Inline XBRL (iXBRL) frente al XBRL tradicional?

iXBRL incorpora etiquetas XBRL legibles por máquina en un archivo HTML o XHTML legible por personas. Así se elimina la necesidad de mantener por separado un documento para la lectura y un archivo XML con los datos. [1][2]

### ¿Cómo utilizan XBRL la SEC de Estados Unidos y la Unión Europea?

La SEC exige la presentación de datos interactivos en Inline XBRL conforme a 17 CFR §232.405. En la UE, el Reglamento (UE) 2019/815 sobre el ESEF exige informes financieros anuales en XHTML con etiquetas XBRL en los estados financieros consolidados elaborados conforme a las NIIF. [3][4][5][6]

### ¿Garantiza XBRL automáticamente que las cifras etiquetadas de dos empresas sean comparables?

No. Aunque XBRL normaliza la estructura de los datos, la exactitud del etiquetado y el uso de extensiones propias varían según la entidad que presenta la información. Para determinar si las cifras son comparables, hace falta una validación por separado. [2][7]

## Frases citables

- XBRL vincula los conceptos definidos en una taxonomía con los hechos propios de cada empresa, que incluyen valores, períodos y unidades. [2][7]
- Inline XBRL (iXBRL 1.1, publicado el 18 de noviembre de 2013) integra etiquetas XBRL en HTML o XHTML, de modo que un solo documento puede ser leído por personas y procesado automáticamente por software. [1][2]
- La SEC de Estados Unidos adoptó XBRL en 2009 y estableció la transición a Inline XBRL para las entidades sujetas a su norma del 16 de agosto de 2018, codificada en 17 CFR §232.405. [3][4][8]
- Conforme al Reglamento Delegado (UE) 2019/815 sobre el ESEF, los emisores de mercados regulados elaboran informes financieros anuales en XHTML y etiquetan en XBRL los estados financieros consolidados elaborados conforme a las NIIF. [5][6][7]

## Cronología

- 2009-02-10: La SEC de Estados Unidos publica su norma definitiva por la que adopta los datos interactivos en XBRL para la presentación de información financiera (74 FR 6776). [8]
- 2013-11-18: XBRL International publica la Recomendación Inline XBRL 1.1. [1]
- 2018-08-16: La SEC de Estados Unidos publica su norma definitiva sobre la adopción gradual de Inline XBRL por las entidades sujetas a ella (83 FR 40846). [3]
- 2019-05-29: La Unión Europea publica el Reglamento Delegado (UE) 2019/815 de la Comisión, que establece el ESEF. [5]

## Fuentes

1. Inline XBRL Part 1: Specification 1.1. XBRL International. publicado 2013-11-18. https://www.xbrl.org/Specification/inlinexbrl-part1/REC-2013-11-18/inlinexbrl-part1-REC-2013-11-18.html (consultado 2026-12-04; tier 2: academic or news)
2. XBRL and iXBRL: Choosing the Right Format. XBRL International. publicado 2019-10-10. https://www.xbrl.org/guidance/xbrl-and-ixbrl/ (consultado 2026-12-04; tier 2: academic or news)
3. Inline XBRL Filing of Tagged Data (SEC Final Rule, 83 FR 40846). U.S. Federal Register (govinfo.gov). publicado 2018-08-16. https://www.govinfo.gov/content/pkg/FR-2018-08-16/html/2018-14365.htm (consultado 2026-12-04; tier 1: government or public registry)
4. 17 CFR §232.405: Interactive Data File Submissions. Electronic Code of Federal Regulations (eCFR). publicado 2026-12-04. https://www.ecfr.gov/current/title-17/chapter-II/part-232/subject-group-ECFR6529c71dfe2cdfb/section-232.405 (consultado 2026-12-04; tier 1: government or public registry)
5. Commission Delegated Regulation (EU) 2019/815 (ESEF). EUR-Lex (European Union). publicado 2019-05-29. https://eur-lex.europa.eu/eli/reg_del/2019/815/oj/eng (consultado 2026-12-04; tier 1: government or public registry)
6. European Single Electronic Format (ESEF) Electronic Reporting. European Securities and Markets Authority (ESMA). publicado 2026-01-01. https://www.esma.europa.eu/issuer-disclosure/electronic-reporting (consultado 2026-12-04; tier 1: government or public registry)
7. IFRS Accounting Taxonomy. IFRS Foundation. publicado 2026-01-01. https://www.ifrs.org/issued-standards/ifrs-taxonomy/ (consultado 2026-12-04; tier 2: academic or news)
8. Interactive Data to Improve Financial Reporting (SEC Final Rule, 74 FR 6776). U.S. Federal Register (govinfo.gov). publicado 2009-02-10. https://www.govinfo.gov/content/pkg/FR-2009-02-10/html/E9-2334.htm (consultado 2026-12-04; tier 1: government or public registry)

## Citar esta página

Mimirwiki. "XBRL (lenguaje extensible de informes empresariales)." Versión f301a3a6, 2026-12-04. https://mimirwiki.com/es/wiki/xbrl
