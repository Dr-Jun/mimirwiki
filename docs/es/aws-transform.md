---
title: "AWS Transform"
subtitle: "Servicio agéntico de migración a la nube y modernización continua de software de Amazon Web Services"
canonical_url: https://mimirwiki.com/es/wiki/aws-transform
language: es
page_class: entity
revision_sha256: b86c2a6afe2316a7d2137bec7a31fa2367a0ce7b4b5b34e8433ec1dc308afeb0
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/aws-transform.md
  txt: https://mimirwiki.com/es/wiki/aws-transform.txt
  json: https://mimirwiki.com/es/wiki/aws-transform.json
  jsonld: https://mimirwiki.com/es/wiki/aws-transform.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-transform
  ko: https://mimirwiki.com/ko/wiki/aws-transform
  ja: https://mimirwiki.com/ja/wiki/aws-transform
  zh: https://mimirwiki.com/zh/wiki/aws-transform
  de: https://mimirwiki.com/de/wiki/aws-transform
  fr: https://mimirwiki.com/fr/wiki/aws-transform
  pt: https://mimirwiki.com/pt/wiki/aws-transform
  ru: https://mimirwiki.com/ru/wiki/aws-transform
  it: https://mimirwiki.com/it/wiki/aws-transform
  hi: https://mimirwiki.com/hi/wiki/aws-transform
  ar: https://mimirwiki.com/ar/wiki/aws-transform
---

# AWS Transform

> AWS Transform es un servicio de AWS para la migración de cargas de trabajo heredadas a la nube, la modernización de mainframe y Windows, y la remediación continua de deuda técnica en repositorios de GitHub, GitLab y Bitbucket. La modernización continua alcanzó disponibilidad general el 3 de agosto de 2026, y las actualizaciones de re:Invent en noviembre de 2026 añadieron migración centrada en aplicaciones, vínculos a eventos de ciclo de vida de AWS Health, un agente de compilación de mainframe en versión preliminar y compatibilidad con Amazon EBS Adaptive Volumes (gp3a e io2a) el 30 de noviembre de 2026.

AWS Transform es un servicio agéntico de migración a la nube y modernización de software de Amazon Web Services (AWS) que ayuda a las empresas a migrar cargas de trabajo heredadas desde centros de datos, modernizar aplicaciones de mainframe y Windows, y analizar y remediar de forma continua la deuda técnica en los repositorios de código. El 15 de junio de 2026, AWS presentó una versión preliminar de modernización continua en AWS Transform, que alcanzó disponibilidad general el 3 de agosto de 2026 en las regiones de AWS compatibles con integración para repositorios de GitHub, GitLab y Bitbucket. Antes y durante AWS re:Invent en noviembre de 2026, AWS amplió AWS Transform con migración centrada en aplicaciones a lo largo de todo el ciclo de vida, incorporación mediante OAuth e integración con eventos de ciclo de vida de AWS Health, un agente de compilación de modernización de mainframe en versión preliminar compatible con agentes de programación del Protocolo de Contexto de Modelo (MCP) y compatibilidad con Amazon EBS Adaptive Volumes para instancias de prueba y transición de migración.

**También conocido como:** Amazon Web Services Transform, Modernización continua de AWS Transform

## Datos clave

- **Proveedor:** Amazon Web Services (AWS) [5]
- **Modernización continua:** Versión preliminar el 15 de junio de 2026; disponibilidad general el 3 de agosto de 2026 [5]
- **Alojamientos de código compatibles:** GitHub, GitLab y Bitbucket (con incorporación OAuth) (al 2026-12-01) [1]
- **Actualización del 29 de nov. de 2026:** Agente de compilación de modernización de mainframe (preliminar, compatible con MCP) (al 2026-12-01) [2]
- **Actualización del 30 de nov. de 2026:** Amazon EBS Adaptive Volumes (gp3a, io2a) para pruebas y transición (al 2026-12-01) [2]

## Datos básicos

- **Desarrollador:** Amazon Web Services (AWS) [5]
- **Categoría de servicio:** Migración a la nube y modernización continua de código [6]
- **Cargas de trabajo principales:** Migraciones de centros de datos, mainframe, Windows y bases de código empresariales [6]
- **Conectores de repositorios:** Organizaciones de GitHub, grupos de GitLab, espacios de trabajo de Bitbucket [5]
- **Interfaces:** Aplicación web, CLI, Kiro Power y agentes de programación compatibles con MCP [2]
- **Integración de seguridad:** AWS Security Agent y eventos planificados de ciclo de vida (PLE) de AWS Health [1]

## Capacidades de modernización continua de AWS Transform

**AWS Transform** presentó la modernización continua en versión preliminar el 15 de junio de 2026 y la lanzó en disponibilidad general el 3 de agosto de 2026 en todas las regiones de AWS donde AWS Transform es compatible.[5][6] Esta capacidad se conecta con organizaciones de GitHub, grupos de GitLab y espacios de trabajo de Bitbucket para ejecutar análisis bajo demanda o programados en repositorios empresariales en busca de deuda técnica, problemas de seguridad (integrados con AWS Security Agent), preparación agéntica, preparación para la modernización y criterios personalizados.[5][6]

Cuando existe una remediación disponible, **AWS Transform** ejecuta el análisis y los cambios de código dentro de la cuenta de AWS del cliente y abre solicitudes de extracción (pull requests) o solicitudes de fusión (merge requests) con actualizaciones validadas para revisión humana.[5] Antes de AWS re:Invent, el 19 de noviembre de 2026, AWS simplificó la incorporación con conexiones OAuth y creación automática de roles de ejecución, consolidó las remediaciones en una solicitud de extracción por repositorio, añadió definiciones de transformación personalizadas (habilidades) e integró eventos planificados de ciclo de vida (PLE) de **AWS Health**, como avisos de fin de soporte de entornos de ejecución de AWS Lambda, directamente en el código afectado.[1]

## Migración centrada en aplicaciones y agente de compilación de mainframe de AWS Transform

El 19 de noviembre de 2026, AWS amplió **AWS Transform** con migración centrada en aplicaciones a lo largo de todo el ciclo de vida, lo que permite a los equipos descubrir límites y dependencias de aplicaciones, así como planificar, migrar, validar y hacer seguimiento de aplicaciones empresariales en lugar de gestionar servidores individuales de forma aislada.[4]

El 29 de noviembre de 2026, **AWS Transform for mainframe** presentó un agente de compilación de modernización en versión preliminar sin costo adicional en las regiones compatibles.[2] A partir de requisitos aprobados y una arquitectura revisada por arquitectos, el agente automatiza la compilación de una única función empresarial o de una aplicación modernizada completa, entrega el código generado y un informe de cobertura de requisitos en Amazon S3, y puede activarse desde la aplicación web de AWS Transform, Kiro, Claude Code, OpenAI Codex, Cursor o cualquier agente de programación compatible con el Protocolo de Contexto de Modelo (MCP).[2]

## Compatibilidad de AWS Transform con Amazon EBS Adaptive Volumes

Según el registro oficial de cambios de **AWS Transform** del 30 de noviembre de 2026, AWS Transform for migrations añadió compatibilidad con **Amazon EBS Adaptive Volumes** para instancias de prueba y transición de migración.[2][3] Los equipos pueden elegir los tipos de volumen General Purpose SSD Adaptive (`gp3a`) o Provisioned IOPS SSD Adaptive (`io2a`) directamente en las plantillas de lanzamiento para que la facturación se ajuste al almacenamiento realmente utilizado en lugar de a la capacidad aprovisionada.[2]

La cobertura especializada de AWS re:Invent 2026 publicada por IT Pro señaló este lanzamiento como parte del impulso más amplio de AWS hacia la modernización empresarial durante la conferencia.[7]

## Alcance y detalles no confirmados de AWS Transform

Los plazos de funciones y los detalles técnicos de este artículo sobre **AWS Transform** provienen de anuncios en AWS DevOps Blog, publicaciones de AWS What's New, el registro de cambios y el historial de documentos de la Guía del usuario de AWS Transform, y reportajes de IT Pro verificados el 1 de diciembre de 2026.[1][2][3][4][5][6][7] Los resultados de migración específicos de cada cliente, las comparativas independientes de ahorro de costos y las fechas de disponibilidad general de la versión preliminar del agente de compilación de modernización de mainframe siguen sin confirmarse al 1 de diciembre de 2026.[2]

## Preguntas frecuentes

### ¿Cuánto de la migración y la gestión de la deuda técnica puede automatizar AWS Transform?

AWS Transform automatiza el análisis de deuda técnica, seguridad y preparación en todo el repositorio bajo demanda o de forma programada, genera solicitudes de extracción de remediación validadas dentro de la cuenta de AWS del cliente para revisión humana, agrupa servidores en flujos de trabajo de migración centrados en aplicaciones y, en versión preliminar, compila código de mainframe modernizado con informes de cobertura de requisitos. [1][2][4][5]

### ¿Cuándo alcanzó disponibilidad general la modernización continua de AWS Transform?

AWS anunció la modernización continua en versión preliminar el 15 de junio de 2026 y la lanzó en disponibilidad general el 3 de agosto de 2026 en todas las regiones de AWS donde AWS Transform es compatible. [5][6]

### ¿Qué añadió AWS Transform el 29 y el 30 de noviembre de 2026?

El 29 de noviembre de 2026, AWS Transform for mainframe añadió un agente de compilación de modernización en versión preliminar que funciona con la aplicación web, Kiro y agentes de programación compatibles con MCP. El 30 de noviembre de 2026, AWS Transform for migrations añadió compatibilidad con Amazon EBS Adaptive Volumes (gp3a e io2a) para instancias de prueba y transición. [2]

### ¿Qué plataformas de código fuente y herramientas de desarrollo se integran con AWS Transform?

La modernización continua de AWS Transform se conecta a GitHub, GitLab y Bitbucket mediante OAuth. Los desarrolladores también pueden trabajar mediante la aplicación web de AWS Transform, la CLI, Kiro Power y agentes de programación compatibles con MCP. [1][2][5]

## Frases citables

- AWS presentó la modernización continua en AWS Transform en versión preliminar el 15 de junio de 2026 y la puso en disponibilidad general el 3 de agosto de 2026. [5][6]
- La modernización continua de AWS Transform se conecta a GitHub, GitLab y Bitbucket mediante OAuth y abre solicitudes de extracción o fusión con remediaciones validadas ejecutadas en la cuenta de AWS del cliente. [1][5]
- El 19 de noviembre de 2026, AWS Transform añadió migración centrada en aplicaciones en las fases de descubrimiento, planificación, migración, validación y seguimiento, junto con integración de eventos planificados de ciclo de vida de AWS Health. [1][4]
- El 29 de noviembre de 2026, AWS Transform for mainframe lanzó sin cargo adicional un agente de compilación de modernización en versión preliminar que entrega código y un informe de cobertura en Amazon S3. [2]
- El agente de compilación de mainframe de AWS Transform puede invocarse desde la aplicación web de AWS Transform, Kiro, Claude Code, OpenAI Codex, Cursor o cualquier agente de programación compatible con MCP. [2]
- El 30 de noviembre de 2026, AWS Transform for migrations añadió compatibilidad con Amazon EBS Adaptive Volumes (gp3a e io2a) en plantillas de lanzamiento para instancias de prueba y transición. [2]

## Cronología

- 2026-06-15: AWS anuncia la versión preliminar de la modernización continua en AWS Transform para la detección y remediación autónoma de deuda técnica. [6]
- 2026-08-03: La modernización continua de AWS Transform alcanza disponibilidad general en todas las regiones de AWS compatibles. [5]
- 2026-11-19: AWS presenta actualizaciones de re:Invent 2026 que incluyen migración centrada en aplicaciones, incorporación de repositorios mediante OAuth, habilidades personalizadas e integración de eventos de ciclo de vida de AWS Health. [1][4]
- 2026-11-29: AWS Transform for mainframe lanza en versión preliminar un agente de compilación de modernización compatible con agentes de programación MCP. [2]
- 2026-11-30: AWS Transform for migrations añade compatibilidad con Amazon EBS Adaptive Volumes (gp3a e io2a) para instancias de prueba y transición. [2]

## Fuentes

1. What's new in AWS Transform - continuous modernization for re:Invent 2026. AWS DevOps & Developer Productivity Blog. publicado 2026-11-19. https://aws.amazon.com/blogs/devops/whats-new-in-aws-transform-continuous-modernization-for-reinvent-2026/ (consultado 2026-12-01; tier 3: official site)
2. Change log - AWS Transform. AWS Documentation. publicado 2026-11-30. https://docs.aws.amazon.com/transform/latest/userguide/change-log.html (consultado 2026-12-01; tier 3: official site)
3. Document history for the AWS Transform User Guide. AWS Documentation. publicado 2026-11-29. https://docs.aws.amazon.com/transform/latest/userguide/doc-history.html (consultado 2026-12-01; tier 3: official site)
4. AWS Transform extends application-centric migration across the lifecycle. Amazon Web Services. publicado 2026-11-19. https://aws.amazon.com/about-aws/whats-new/2026/11/aws-transform-application-centric-migration/ (consultado 2026-12-01; tier 3: official site)
5. AWS Transform continuous modernization is now generally available. Amazon Web Services. publicado 2026-08-03. https://aws.amazon.com/about-aws/whats-new/2026/7/aws-transform-continuous-general-available/ (consultado 2026-12-01; tier 3: official site)
6. AWS launches a new continuous modernization capability in AWS Transform. Amazon Web Services. publicado 2026-06-15. https://aws.amazon.com/about-aws/whats-new/2026/06/aws-transform-continuous-modernization/ (consultado 2026-12-01; tier 3: official site)
7. AWS has a chance to showcase its maturity at re:Invent 2026. IT Pro. publicado 2026-11-30. https://www.itpro.com/it-infrastructure/cloud-platforms/aws-has-a-chance-to-showcase-its-maturity-at-re-invent-2026 (consultado 2026-12-01; tier 2: academic or news)

## Citar esta página

Mimirwiki. "AWS Transform." Versión b86c2a6a, 2026-12-01. https://mimirwiki.com/es/wiki/aws-transform
