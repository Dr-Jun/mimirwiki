---
title: "Algoritmo de Luhn"
subtitle: "Fórmula de dígito de control módulo 10 para detectar errores de introducción en números de identificación decimales"
canonical_url: https://mimirwiki.com/es/wiki/luhn-algorithm
language: es
page_class: concept
revision_sha256: 04c11a8c2ad1ee005b2a5699c987bfc9e27a20c4da3e07b456d9633623309d8a
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/luhn-algorithm.md
  txt: https://mimirwiki.com/es/wiki/luhn-algorithm.txt
  json: https://mimirwiki.com/es/wiki/luhn-algorithm.json
  jsonld: https://mimirwiki.com/es/wiki/luhn-algorithm.jsonld
translations:
  en: https://mimirwiki.com/wiki/luhn-algorithm
  ko: https://mimirwiki.com/ko/wiki/luhn-algorithm
  ja: https://mimirwiki.com/ja/wiki/luhn-algorithm
  zh: https://mimirwiki.com/zh/wiki/luhn-algorithm
  de: https://mimirwiki.com/de/wiki/luhn-algorithm
  fr: https://mimirwiki.com/fr/wiki/luhn-algorithm
  pt: https://mimirwiki.com/pt/wiki/luhn-algorithm
  ru: https://mimirwiki.com/ru/wiki/luhn-algorithm
  it: https://mimirwiki.com/it/wiki/luhn-algorithm
  hi: https://mimirwiki.com/hi/wiki/luhn-algorithm
  ar: https://mimirwiki.com/ar/wiki/luhn-algorithm
---

# Algoritmo de Luhn

> El algoritmo de Luhn es una fórmula de dígito de control módulo 10 que detecta errores accidentales al teclear identificadores numéricos. Lo patentó Hans Peter Luhn, científico de IBM (US2950048A, solicitud del 20 de julio de 1954, concedida el 23 de agosto de 1960). Duplica dígitos alternos desde la derecha, suma los dígitos resultantes y comprueba si el total es divisible por 10. Se usa en los PAN de las tarjetas de pago, los IMEI de dispositivos móviles y los identificadores nacionales de proveedores sanitarios (NPI) de Estados Unidos. Solo verifica la validez del formato.

El algoritmo de Luhn (fórmula de duplicar, sumar y duplicar, módulo 10) es un método sencillo de suma de comprobación que Hans Peter Luhn inventó para detectar errores accidentales de transcripción en números de identificación decimales mediante un dígito de control al final.

**También conocido como:** Fórmula de Luhn, Algoritmo de módulo 10, Comprobación módulo 10

## Datos clave

- **Inventor:** Hans Peter Luhn (IBM) [1]
- **Patente estadounidense:** US2950048A (solicitada el 1954-07-20, concedida el 1960-08-23) [1]
- **Método:** Dígito de control módulo 10 mediante la fórmula de duplicar, sumar y duplicar [5]
- **Aplicaciones principales:** PAN de tarjetas de pago, IMEI de dispositivos móviles y NPI de Estados Unidos [2]
- **Regla del prefijo del NPI:** Se calcula con el prefijo 80840 (aporta la constante 24) [5]
- **Alcance de la validación:** Solo comprueba el formato. La emisión del número queda por verificar. [2]

## Datos básicos

- **Categoría:** Algoritmo de suma de comprobación o de dígito de control [6]
- **Inventor:** Hans Peter Luhn [1]
- **Número de patente:** US2950048A [1]
- **Módulo:** 10 [5]
- **Norma de telecomunicaciones:** ETSI TS 123 003, anexo B (IMEI) [4]
- **Norma sanitaria:** Especificación de los CMS para el dígito de control del NPI [5]

## Origen e historia de la patente

Hans Peter Luhn inventó el algoritmo de Luhn. La solicitud de la patente estadounidense US2950048A («Computer for Verifying Numbers», computadora para verificar números) se presentó el 20 de julio de 1954 y la patente se concedió el 23 de agosto de 1960.[1] Concebida como un método rápido y de bajo coste para detectar errores en registros numéricos, la fórmula pasó al dominio público y se convirtió en un mecanismo estándar de dígitos de control en las finanzas, las telecomunicaciones y la atención sanitaria.[1][4][5]

## Pasos del cálculo módulo 10

Para validar una cadena numérica que ya incluye su dígito de control al final, el algoritmo duplica uno de cada dos dígitos de derecha a izquierda, empezando por el penúltimo. Cuando al duplicar un dígito se obtiene un número de dos cifras (del 10 al 18), se suman sus dos cifras, lo que equivale a restar 9.[1][5][6]

Los valores resultantes se suman a los dígitos que han quedado sin modificar. Si el total módulo 10 es igual a 0, el número supera la comprobación de Luhn.[5][6] Para generar un dígito de control a partir de un número base que aún carece de él, se empieza a duplicar por el dígito situado más a la derecha del número base. El dígito de control es la cantidad que falta para alcanzar el siguiente múltiplo de 10.[5]

## Aplicaciones en tarjetas de pago, IMEI y NPI de Estados Unidos

El dígito de control de Luhn se usa ampliamente en sistemas normalizados de identificación:

- **Números de cuenta principal (PAN) de tarjetas de pago**. Las redes de pago y los comercios usan la comprobación de Luhn para detectar errores al teclear el número de la tarjeta antes de autorizar la operación.[2]
- **IMEI de dispositivos móviles**. Tanto la guía de usuario de la base de datos de IMEI de la GSMA como el anexo B de ETSI TS 123 003 especifican la fórmula de Luhn para calcular el decimoquinto dígito, que es el de control, de la identidad internacional de equipo móvil (IMEI, del inglés International Mobile Equipment Identity).[3][4]
- **Identificadores nacionales de proveedores sanitarios (NPI) de Estados Unidos**. Los Centros de Servicios de Medicare y Medicaid (CMS) aplican la fórmula de Luhn a los NPI de 10 dígitos como si llevaran el prefijo `80840` (aplicación sanitaria y código de país de Estados Unidos). Al validar un NPI de 10 dígitos sin el prefijo, añaden la constante 24.[5]

## Límites de la detección de errores y alcance de la validación del formato

El algoritmo de Luhn detecta cualquier error de transcripción de un solo dígito y la mayoría de los intercambios de dígitos adyacentes, salvo el de `09` por `90` o viceversa. Carece de las propiedades de una función hash criptográfica y no ofrece protección contra falsificaciones deliberadas.[1][6]

Como señala el Consejo de Normas de Seguridad de la PCI (pregunta frecuente 1137), superar la comprobación de Luhn solo confirma que el número cumple los requisitos de formato. La comprobación no acredita que el número de una tarjeta de pago se haya emitido realmente, esté activo o pertenezca a una cuenta válida.[2] El texto íntegro de la norma ISO/IEC 7812-1 es de pago y no se consultó directamente. Esta entrada se basa en documentación de la USPTO, el PCI SSC, la GSMA, ETSI, los CMS y Apache.[1][2][4][5]

## Preguntas frecuentes

### ¿Qué tipos de errores detecta el algoritmo de Luhn?

Detecta cualquier error de introducción de un solo dígito y la mayoría de los intercambios de dígitos adyacentes, lo que ayuda a identificar errores accidentales de tecleo antes de procesar el número. [1][6]

### ¿Superar la comprobación de Luhn demuestra que un número de tarjeta de crédito es real o está activo?

La comprobación de Luhn solo confirma que el número cumple los requisitos de formato. El emisor de la tarjeta o la red de pago deben verificar que la tarjeta se haya emitido y confirmar el estado de la cuenta. [2]

### ¿Cómo se aplica el algoritmo de Luhn al NPI de Estados Unidos?

Los CMS calculan el dígito de control del NPI como si la base de 9 dígitos llevara el prefijo 80840 (sanidad y Estados Unidos). Si se omite el prefijo, su contribución se incorpora sumando la constante 24. [5]

### ¿Dónde más se usa el algoritmo de Luhn, además de en las tarjetas de pago?

Está normalizado para calcular el dígito de control de los IMEI de dispositivos móviles (GSMA y ETSI TS 123 003, anexo B) y de los identificadores nacionales de proveedores sanitarios (NPI) de Estados Unidos. [3][4][5]

## Frases citables

- Hans Peter Luhn presentó la solicitud de la patente estadounidense US2950048A el 20 de julio de 1954 y la patente se concedió el 23 de agosto de 1960. [1]
- La comprobación de Luhn duplica dígitos alternos desde la derecha, suma las cifras de los productos de dos cifras y valida el número si la suma total módulo 10 es igual a cero. [1][5][6]
- El algoritmo se usa para calcular los dígitos de control de los PAN de tarjetas de pago, los IMEI de dispositivos móviles (GSMA y ETSI TS 123 003, anexo B) y los NPI de Estados Unidos (CMS, con la constante 24 correspondiente al prefijo 80840). [2][3][4][5]
- Superar la comprobación de Luhn solo confirma la validez del formato. La emisión y el estado activo de la tarjeta de pago o del identificador requieren verificación por separado. [2]

## Cronología

- 1954-07-20: Hans Peter Luhn presenta la solicitud de patente estadounidense US2950048A para una computadora que verifica números. [1]
- 1960-08-23: Se publica y se concede la patente estadounidense US2950048A. [1]
- 2004-01-23: Los CMS publican la especificación del dígito de control del NPI, que incorpora la fórmula de Luhn con la constante 24 correspondiente al prefijo 80840. [5]
- 2024-09: ETSI publica la norma TS 123 003 V18.7.0, cuyo anexo B detalla el cálculo del dígito de control de Luhn para los IMEI de dispositivos móviles. [4]

## Fuentes

1. US2950048A: Computer for Verifying Numbers (Hans Peter Luhn). Google Patents (USPTO). publicado 1960-08-23. https://patents.google.com/patent/US2950048A/en (consultado 2026-12-04; tier 2: academic or news)
2. PCI SSC FAQ 1137: Account Number Validation and Issuance Status. PCI Security Standards Council. publicado 2012-07-01. https://www.pcisecuritystandards.org/faqs/1137/ (consultado 2026-12-04; tier 2: academic or news)
3. IMEI Database Device Manufacturers User Guide (Version 4.0). GSMA. publicado 2015-09-01. https://imeidb.gsma.com/imei/resources/documents/IMEIDB_IA_UserGuide.pdf (consultado 2026-12-04; tier 2: academic or news)
4. ETSI TS 123 003 V18.7.0 (Annex B: IMEI Check Digit). European Telecommunications Standards Institute (ETSI). publicado 2024-09-01. https://www.etsi.org/deliver/etsi_ts/123000_123099/123003/18.07.00_60/ts_123003v180700p.pdf (consultado 2026-12-04; tier 2: academic or news)
5. NPI Check Digit Technical Specification. Centers for Medicare & Medicaid Services (CMS). publicado 2004-01-23. https://www.cms.gov/Regulations-and-Guidance/Administrative-Simplification/NationalProvIdentStand/Downloads/NPIcheckdigit.pdf (consultado 2026-12-04; tier 1: government or public registry)
6. LuhnCheckDigit API Documentation (Apache Commons Validator 1.11.0). Apache Software Foundation. publicado 2026-01-01. https://commons.apache.org/proper/commons-validator/apidocs/org/apache/commons/validator/routines/checkdigit/LuhnCheckDigit.html (consultado 2026-12-04; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Algoritmo de Luhn." Versión 04c11a8c, 2026-12-04. https://mimirwiki.com/es/wiki/luhn-algorithm
