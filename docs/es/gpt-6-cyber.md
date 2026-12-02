---
title: "GPT-6 Cyber"
subtitle: "Modelo de IA especializado en ciberseguridad de OpenAI en el nivel Daybreak Red para investigación autorizada de vulnerabilidades"
canonical_url: https://mimirwiki.com/es/wiki/gpt-6-cyber
language: es
page_class: entity
revision_sha256: 1a73afa2ba1239c5d4c63c401d7f966c8d92fd155e05d920dfb5dcacd91a66c5
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/gpt-6-cyber.md
  txt: https://mimirwiki.com/es/wiki/gpt-6-cyber.txt
  json: https://mimirwiki.com/es/wiki/gpt-6-cyber.json
  jsonld: https://mimirwiki.com/es/wiki/gpt-6-cyber.jsonld
translations:
  en: https://mimirwiki.com/wiki/gpt-6-cyber
  ko: https://mimirwiki.com/ko/wiki/gpt-6-cyber
  ja: https://mimirwiki.com/ja/wiki/gpt-6-cyber
  zh: https://mimirwiki.com/zh/wiki/gpt-6-cyber
  de: https://mimirwiki.com/de/wiki/gpt-6-cyber
  fr: https://mimirwiki.com/fr/wiki/gpt-6-cyber
  pt: https://mimirwiki.com/pt/wiki/gpt-6-cyber
  ru: https://mimirwiki.com/ru/wiki/gpt-6-cyber
  it: https://mimirwiki.com/it/wiki/gpt-6-cyber
  hi: https://mimirwiki.com/hi/wiki/gpt-6-cyber
  ar: https://mimirwiki.com/ar/wiki/gpt-6-cyber
---

# GPT-6 Cyber

> Presentado inicialmente por OpenAI el 5 de noviembre de 2026, GPT-6 Cyber es una variante enfocada en seguridad de GPT-6 Astra y el sucesor de GPT-5.6 Cyber dentro del programa Daybreak Red de OpenAI. El 1 de diciembre de 2026, en AWS re:Invent, OpenAI y AWS ampliaron la disponibilidad de GPT-6 Cyber para clientes elegibles y aprobados en Amazon Bedrock junto con los modelos Daybreak Blue GPT-6 Sol y GPT-6 Luna. OpenAI también anunció hasta 25 millones de dólares en créditos de AWS financiados por OpenAI (50.000 dólares por cliente elegible de servicios esenciales, con vencimiento el 31 de marzo de 2027) y la integración prevista con AWS Continuum.

GPT-6 Cyber (listado en Amazon Bedrock como Daybreak Red: GPT-6 Cyber) es un modelo de IA especializado en ciberseguridad desarrollado por OpenAI para el descubrimiento autorizado de vulnerabilidades, la validación de exploits y la remediación defensiva.

**También conocido como:** Daybreak Red: GPT-6 Cyber, OpenAI GPT-6 Cyber

## Datos clave

- **Desarrollador:** OpenAI [1]
- **Lanzamiento inicial:** 5 de noviembre de 2026 [1]
- **Lanzamiento en Bedrock:** 1 de diciembre de 2026 (clientes elegibles) [2]
- **Nivel del programa:** Daybreak Red (variante de GPT-6 Astra) [6]
- **Ventana de contexto:** 1.050.000 tokens (Amazon Bedrock) [6]

## Datos básicos

- **Nombre del modelo:** GPT-6 Cyber (Daybreak Red: GPT-6 Cyber) [6]
- **Desarrollador:** OpenAI [1]
- **Anuncio inicial:** 5 de noviembre de 2026 [1]
- **Lanzamiento en Bedrock:** 1 de diciembre de 2026 [6]
- **Linaje:** Variante de GPT-6 Astra; sucesor de GPT-5.6 Cyber [6]
- **Política de acceso:** Restringido a clientes aprobados (Trusted Access) [6]
- **Ventana de contexto:** 1.050.000 tokens [6]
- **Ajuste fino:** No compatible en Amazon Bedrock [6]
- **Fin de vida útil mínimo:** No antes del 1 de diciembre de 2027 [6]
- **Programa de créditos:** Hasta $25M en total ($50K por cliente elegible) [2]

## Descripción general y linaje del modelo GPT-6 Cyber

GPT-6 Cyber es un modelo de IA especializado en ciberseguridad desarrollado por OpenAI y ubicado dentro del nivel Red del programa de seguridad Daybreak de OpenAI. Según la ficha del modelo en Amazon Bedrock, Daybreak Red: GPT-6 Cyber es una variante especializada en ciberseguridad de OpenAI GPT-6 Astra y el sucesor directo de GPT-5.6 Cyber.[6]

OpenAI presentó originalmente GPT-6 Cyber el 5 de noviembre de 2026, describiéndolo como un modelo entrenado para encontrar y validar vulnerabilidades explotables y ayudar en su remediación respetando límites de alcance estrictos definidos por los investigadores. OpenAI y AWS distinguen Daybreak Red (GPT-6 Cyber) de Daybreak Blue, que abarca a GPT-6 Sol y GPT-6 Luna.[1][2][3]

## Capacidades reportadas y alineación de alcance de GPT-6 Cyber

En su anuncio del 5 de noviembre de 2026, OpenAI informó que GPT-6 Cyber obtuvo una puntuación del 48,5% en ExploitGym, una prueba de referencia que mide si un modelo puede explotar una vulnerabilidad específica, frente al 32,1% de GPT-5.6 Cyber (una mejora relativa del 51%). OpenAI también indicó que investigadores internos utilizaron GPT-6 Cyber para desarrollar 948 exploits de escalada de privilegios en Linux e identificar 81 vulnerabilidades de alta gravedad previamente desconocidas en Firefox.[1]

Para limitar pruebas no intencionadas fuera de alcance, OpenAI entrenó a GPT-6 Cyber específicamente en el cumplimiento de límites. En la evaluación de alineación de OpenAI, el modelo evitó explotar servicios fuera de alcance en el 99,93% de las pruebas sin su prompt de despliegue y en el 100% de las pruebas con el prompt de despliegue.[1]

## GPT-6 Cyber en Amazon Bedrock y controles de gobernanza

El 1 de diciembre de 2026, en AWS re:Invent, OpenAI y AWS anunciaron que GPT-6 Cyber (Daybreak Red), junto con GPT-6 Sol y GPT-6 Luna (Daybreak Blue), estaban disponibles en Amazon Bedrock para clientes elegibles y aprobados en las regiones compatibles. En Bedrock, GPT-6 Cyber admite una ventana de contexto de 1.050.000 tokens, no admite ajuste fino y es accesible a través de los puntos de enlace bedrock-runtime y bedrock-mantle.[2][3][6]

Debido a su utilidad en seguridad ofensiva, el acceso en Amazon Bedrock está restringido bajo los programas AWS Trusted Access. Los clientes también deben elegir una configuración de retención de seguridad: inscribirse en Private Safety Processing (vista previa pública), que almacena el contenido retenido en un bucket de Amazon S3 propiedad del cliente cifrado con una clave de AWS KMS del cliente, o usar almacenamiento administrado por Amazon mediante el modo de retención de datos aws_review. Amazon Bedrock establece una fecha mínima de fin de vida útil no anterior al 1 de diciembre de 2027, con un período heredado de al menos seis meses.[6]

## Programa de créditos de GPT-6 Cyber, AWS Continuum y hoja de ruta

Junto con el lanzamiento en Bedrock, OpenAI anunció hasta 25 millones de dólares en créditos de AWS financiados por OpenAI para clientes elegibles de AWS en industrias de servicios esenciales, incluidos el sector sanitario y los servicios financieros. Cada organización que cumpla los requisitos puede recibir hasta 50.000 dólares para modelos Daybreak elegibles en Amazon Bedrock, con vencimiento de los créditos el 31 de marzo de 2027. La elegibilidad para el programa de créditos es independiente de la aprobación de acceso al modelo.[2][4][5]

OpenAI y AWS también anunciaron planes para conectar AWS Continuum para vulnerabilidades de código con Daybreak y Codex, de modo que los equipos de seguridad puedan priorizar fallos explotables usando evidencia en vivo de la red y los permisos de AWS, y citaron a JPMorgan Chase como cliente empresarial que aplica modelos Cyber de OpenAI en Bedrock para red teaming y pruebas de penetración. OpenAI adelantó además que GPT-6.2 Cyber llegará pronto a Bedrock, aunque su fecha exacta de lanzamiento, los desembolsos reales de créditos y los resultados medidos de despliegue empresarial siguen sin confirmarse al 2 de diciembre de 2026.[2][4]

## Preguntas frecuentes

### ¿Cuándo se lanzó por primera vez GPT-6 Cyber frente a su lanzamiento en Amazon Bedrock?

OpenAI presentó por primera vez GPT-6 Cyber el 5 de noviembre de 2026. El anuncio del 1 de diciembre de 2026 en AWS re:Invent amplió la disponibilidad a los clientes elegibles de Amazon Bedrock. [1][2]

### ¿Cuál es la diferencia entre Daybreak Red y Daybreak Blue en Amazon Bedrock?

Dentro del programa Daybreak de OpenAI en Amazon Bedrock, Daybreak Red hace referencia a GPT-6 Cyber, mientras que Daybreak Blue hace referencia a GPT-6 Sol y GPT-6 Luna. [2][3]

### ¿Quién puede acceder a GPT-6 Cyber en Amazon Bedrock?

El acceso está limitado a clientes elegibles y aprobados bajo los programas Trusted Access en las regiones de AWS compatibles. Los usuarios también deben habilitar Private Safety Processing con su propio bucket S3 y clave KMS o la retención de datos aws_review administrada por Amazon. [6]

### ¿Cómo funciona el programa de créditos de AWS OpenAI Daybreak?

OpenAI anunció hasta 25 millones de dólares en créditos de AWS financiados por OpenAI para clientes elegibles de AWS en sectores de servicios esenciales, ofreciendo hasta 50.000 dólares por cliente elegible para modelos Daybreak habilitados en Bedrock. Los créditos vencen el 31 de marzo de 2027 y la elegibilidad para los créditos es independiente de la aprobación de acceso al modelo. [2][5]

## Frases citables

- OpenAI presentó GPT-6 Cyber el 5 de noviembre de 2026, reportando una puntuación del 48,5% en ExploitGym frente al 32,1% de GPT-5.6 Cyber. [1]
- La documentación de AWS describe Daybreak Red: GPT-6 Cyber como una variante especializada en ciberseguridad de GPT-6 Astra y sucesora de GPT-5.6 Cyber con una ventana de contexto de 1.050.000 tokens. [6]
- El 1 de diciembre de 2026, OpenAI y AWS pusieron Daybreak Red (GPT-6 Cyber) y Daybreak Blue (GPT-6 Sol y GPT-6 Luna) a disposición de clientes elegibles en Amazon Bedrock. [2][3][4]
- OpenAI anunció hasta 25 millones de dólares en créditos de AWS financiados por OpenAI (50.000 dólares por cliente elegible de servicios esenciales) con vencimiento el 31 de marzo de 2027. [2][4][5]
- El acceso en Bedrock a GPT-6 Cyber requiere aprobación de Trusted Access y Private Safety Processing (S3/KMS del cliente) o retención aws_review administrada por Amazon. [6]
- OpenAI adelantó que GPT-6.2 Cyber llegará pronto a Amazon Bedrock, sin anunciar una fecha de lanzamiento específica. [2]

## Cronología

- 2026-11-05: OpenAI presenta GPT-6 Cyber, reportando mejoras en ExploitGym respecto a GPT-5.6 Cyber y evaluaciones de alineación de alcance para investigación de seguridad autorizada. [1]
- 2026-12-01: OpenAI y AWS lanzan Daybreak Red: GPT-6 Cyber y los modelos Daybreak Blue en Amazon Bedrock para clientes elegibles, junto con hasta 25 millones de dólares en créditos de AWS y la integración prevista con AWS Continuum. [2][3][4]
- 2027-03-31: Fecha de vencimiento programada para los créditos de AWS Daybreak financiados por OpenAI anunciados en AWS re:Invent 2026. [2]

## Fuentes

1. GPT-6 Cyber: Advancing the frontier of aligned cybersecurity agents. OpenAI. publicado 2026-11-05. https://openai.com/index/introducing-gpt-6-cyber/ (consultado 2026-12-02; tier 3: official site)
2. OpenAI and AWS expand partnership at re:Invent. OpenAI. publicado 2026-12-01. https://openai.com/index/openai-aws-reinvent-2026/ (consultado 2026-12-02; tier 3: official site)
3. Daybreak Red: GPT-6 Cyber and Daybreak Blue: GPT-6 Sol & GPT-6 Luna from OpenAI are now available on Amazon Bedrock. Amazon Web Services. publicado 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-6-cyber-blue-6-sol-luna-on-amazon-bedrock/ (consultado 2026-12-02; tier 3: official site)
4. AWS and OpenAI partner to help enterprises secure, build, and scale AI. Amazon (About Amazon). publicado 2026-12-01. https://www.aboutamazon.com/news/aws/aws-openai-partnership-enterprise-ai (consultado 2026-12-02; tier 3: official site)
5. OpenAI and AWS Partner Overview. OpenAI. https://openai.com/business/partners/aws/ (consultado 2026-12-02; tier 3: official site)
6. Daybreak Red: GPT-6 Cyber - Amazon Bedrock User Guide. Amazon Web Services. publicado 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-cyber.html (consultado 2026-12-02; tier 3: official site)

## Citar esta página

Mimirwiki. "GPT-6 Cyber." Versión 1a73afa2, 2026-12-02. https://mimirwiki.com/es/wiki/gpt-6-cyber
