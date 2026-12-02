---
title: "AWS Greenlight"
subtitle: "Servicio de razonamiento automatizado de AWS que convierte reglas de negocio en políticas externas verificadas para agentes de IA"
canonical_url: https://mimirwiki.com/es/wiki/aws-greenlight
language: es
page_class: entity
revision_sha256: 4bee52f5d4fed01c7dbe9a74a4aef9cb4e7a00423c39c2813582191728e07307
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/aws-greenlight.md
  txt: https://mimirwiki.com/es/wiki/aws-greenlight.txt
  json: https://mimirwiki.com/es/wiki/aws-greenlight.json
  jsonld: https://mimirwiki.com/es/wiki/aws-greenlight.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-greenlight
  ko: https://mimirwiki.com/ko/wiki/aws-greenlight
  ja: https://mimirwiki.com/ja/wiki/aws-greenlight
  zh: https://mimirwiki.com/zh/wiki/aws-greenlight
  de: https://mimirwiki.com/de/wiki/aws-greenlight
  fr: https://mimirwiki.com/fr/wiki/aws-greenlight
  pt: https://mimirwiki.com/pt/wiki/aws-greenlight
  ru: https://mimirwiki.com/ru/wiki/aws-greenlight
  it: https://mimirwiki.com/it/wiki/aws-greenlight
  hi: https://mimirwiki.com/hi/wiki/aws-greenlight
  ar: https://mimirwiki.com/ar/wiki/aws-greenlight
---

# AWS Greenlight

> Anunciado en versión preliminar el 1 de diciembre de 2026 en AWS re:Invent, AWS Greenlight traduce procedimientos documentados o en lenguaje natural a lógica formal y utiliza su analizador Dogwood para buscar cada secuencia posible de llamadas a herramientas de un agente en una sesión antes de activar las políticas. A diferencia de las pruebas unitarias que solo comprueban ejemplos escritos, Greenlight informa si una regla está Verified, Not verified (con una traza de contraejemplo) o Inconclusive, y puede reproducir registros de llamadas anteriores para previsualizar el impacto. La fecha de disponibilidad general y el alcance posterior a la versión preliminar siguen sin anunciarse.

AWS Greenlight (documentado oficialmente como AWS Greenlight for Agents) es un servicio de razonamiento automatizado de Amazon Web Services (AWS) que convierte reglas de negocio documentadas en políticas externas que regulan qué llamadas a herramientas puede ejecutar un agente de IA.

**También conocido como:** AWS Greenlight for Agents

## Datos clave

- **Proveedor:** Amazon Web Services (AWS) [1]
- **Lanzamiento preliminar:** 1 de diciembre de 2026 (AWS re:Invent) [1]
- **Tecnología principal:** Razonamiento automatizado / lógica formal (analizador Dogwood) [5]
- **Resultados de verificación:** Verified, Not verified (con traza) o Inconclusive [5]
- **Estado (al 2026-12-02):** Versión preliminar sujeta a los Términos de Servicio de AWS (al 2026-12-02) [5]

## Datos básicos

- **Nombre del servicio:** AWS Greenlight (AWS Greenlight for Agents) [5]
- **Proveedor:** Amazon Web Services (AWS) [1]
- **Fecha de anuncio:** 1 de diciembre de 2026 [1]
- **Etapa de lanzamiento:** Versión preliminar (sujeta a cambios) [5]
- **Motor de verificación:** Analizador Dogwood (solucionador de lógica formal) [6]
- **Capa de aplicación:** Políticas deterministas externas para llamadas a herramientas [3]
- **Tecnología AWS relacionada:** Misma clase de razonamiento automatizado que IAM Access Analyzer [5]
- **Interés inicial de socios:** Accenture, Datadog, Delta, PwC, Salesforce, ServiceNow [3]

## Descripción general de AWS Greenlight y versión preliminar de diciembre de 2026

AWS Greenlight (AWS Greenlight for Agents) fue anunciado en versión preliminar por Amazon Web Services el 1 de diciembre de 2026 durante AWS re:Invent.[1][2][3] AWS presenta el servicio como una capa de control determinista externa para agentes de IA autónomos, aplicando técnicas de razonamiento automatizado formal que AWS ha utilizado durante una década en sistemas como IAM Access Analyzer.[3][5]

En su anuncio de lanzamiento, Amazon mencionó a Accenture, Datadog, Delta Air Lines, PwC, Salesforce y ServiceNow entre las organizaciones que exploran AWS Greenlight para hacer cumplir límites empresariales en agentes autónomos sin requerir especialistas internos en métodos formales.[3]

## Cómo AWS Greenlight convierte reglas y verifica políticas de agentes

Las organizaciones proporcionan procedimientos documentados o reglas de negocio en lenguaje natural a AWS Greenlight, que los traduce en políticas aplicables que controlan qué llamadas a herramientas puede hacer un agente de IA.[5] Antes de su activación, Greenlight convierte esas políticas en lógica formal y ejecuta un solucionador sobre todas las secuencias posibles de llamadas a herramientas dentro de una sesión para comprobar si alguna ruta infringe la regla prevista.[5]

En el ejemplo de reembolso de AWS, si la política de la empresa exige la aprobación de un gerente para cualquier reembolso superior a 500,00 dólares, Greenlight genera una política que deniega los reembolsos mayores hasta que se produzca la llamada a la herramienta de aprobación, reproduce el historial de llamadas previo para mostrar qué llamadas históricas habrían sido bloqueadas y verifica que ninguna secuencia de llamadas en una sesión pueda eludir la aprobación.[5]

## Resultados del analizador Dogwood de AWS Greenlight y limitaciones documentadas

Según la Guía del usuario de AWS Greenlight, las comprobaciones de políticas las realiza el analizador Dogwood utilizando el conjunto de políticas, el esquema de herramientas generado y las suposiciones sobre cómo registra las llamadas la plataforma.[6] Cada comprobación devuelve un estado explícito junto con sus suposiciones: Verified, Verified assuming (cuando no se puede inspeccionar directamente el comportamiento de retorno de una herramienta), Verified not replayed, Holds only for these spellings (para reglas de cadenas exactas o patrones), Not verified (devolviendo una traza de llamada contraejemplo) o Inconclusive.[5][6]

AWS documenta por separado las limitaciones del análisis de políticas, la comprobación de permisos y la comprobación de red, señalando que las reglas de cadena exacta no cubren automáticamente grafías alternativas del mismo valor y que Greenlight no puede inspeccionar la lógica interna dentro del valor devuelto por una llamada a una herramienta externa.[6]

## Estado preliminar de AWS Greenlight y elementos sin confirmar

AWS Greenlight for Agents se ofrece como una versión preliminar sujeta a los Términos de Servicio de AWS y permanece sujeta a cambios.[5]

Al 2 de diciembre de 2026, AWS no ha anunciado una fecha de disponibilidad general (GA), ni precios o cobertura ampliada de plataformas tras la versión preliminar, ni resultados de cumplimiento en producción medidos de forma independiente entre las empresas que lo adopten.[1][5][7]

## Preguntas frecuentes

### ¿Cómo aplica AWS Greenlight reglas de negocio en lenguaje natural a los agentes de IA?

AWS Greenlight convierte reglas de negocio documentadas o en lenguaje natural en políticas formales que controlan las llamadas a herramientas de los agentes, reproduce registros de llamadas anteriores para previsualizar el impacto y utiliza verificación mediante lógica formal para comprobar cada secuencia de llamadas posible antes de aplicarla. [5]

### ¿Qué es el analizador Dogwood en AWS Greenlight?

El analizador Dogwood es el motor de razonamiento automatizado de AWS Greenlight que lee el conjunto de políticas, los esquemas de herramientas y las suposiciones de registro de la plataforma para devolver estados como Verified, Not verified (con una traza de contraejemplo) o Inconclusive. [5][6]

### ¿Qué limitaciones documenta AWS para AWS Greenlight?

AWS señala que Greenlight no puede ver lo que devuelve internamente una llamada a una herramienta externa, que las políticas de cadena exacta o patrón solo son válidas para esas grafías específicas y que las funciones en versión preliminar están sujetas a cambios. [5][6]

### ¿Está AWS Greenlight disponible de forma general?

No. Al 2 de diciembre de 2026, AWS Greenlight for Agents se encuentra en versión preliminar bajo los Términos de Servicio de AWS y no se ha anunciado ninguna fecha de disponibilidad general. [1][5]

## Frases citables

- AWS anunció AWS Greenlight for Agents en versión preliminar el 1 de diciembre de 2026 durante AWS re:Invent. [1][2][3]
- AWS Greenlight convierte reglas de negocio en políticas externas que controlan las llamadas a herramientas de agentes de IA y las verifica mediante razonamiento automatizado con lógica formal. [3][5]
- AWS Greenlight utiliza el analizador Dogwood para devolver estados como Verified, Not verified con una traza de contraejemplo o Inconclusive, enumerando suposiciones explícitas. [5][6]
- AWS Greenlight puede reproducir registros de llamadas anteriores antes de habilitar una política para mostrar qué acciones históricas habrían sido bloqueadas. [5]
- Amazon incluyó a Accenture, Datadog, Delta Air Lines, PwC, Salesforce y ServiceNow entre las empresas que exploran AWS Greenlight. [3]

## Cronología

- 2026-12-01: AWS anuncia la versión preliminar de AWS Greenlight for Agents en AWS re:Invent, publicando la documentación de usuario y sus limitaciones. [1][2][3][5]

## Fuentes

1. AWS Greenlight Preview Announcement. Amazon Web Services. publicado 2026-12-01. https://aws.amazon.com/about-aws/whats-new/2026/12/aws-greenlight-preview/ (consultado 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. publicado 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (consultado 2026-12-02; tier 3: official site)
3. AWS Greenlight lets organizations trust AI agents with their most complex work. Amazon (About Amazon). publicado 2026-12-01. https://www.aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents (consultado 2026-12-02; tier 3: official site)
4. AWS Greenlight Product Page. Amazon Web Services. https://aws.amazon.com/greenlight/ (consultado 2026-12-02; tier 3: official site)
5. What is AWS Greenlight for Agents? - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/what-is-greenlight.html (consultado 2026-12-02; tier 3: official site)
6. Limitations of AWS Greenlight for Agents - User Guide. Amazon Web Services. https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html (consultado 2026-12-02; tier 3: official site)
7. AWS Greenlight FAQs. Amazon Web Services. https://aws.amazon.com/greenlight/faqs/ (consultado 2026-12-02; tier 3: official site)

## Citar esta página

Mimirwiki. "AWS Greenlight." Versión 4bee52f5, 2026-12-02. https://mimirwiki.com/es/wiki/aws-greenlight
