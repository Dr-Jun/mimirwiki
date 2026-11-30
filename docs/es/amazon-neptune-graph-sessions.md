---
title: "Amazon Neptune Graph Sessions"
subtitle: "Modo administrado de cómputo para grafos en Amazon Neptune Analytics que escala a cero, diseñado para agentes de IA y cargas de trabajo intermitentes"
canonical_url: https://mimirwiki.com/es/wiki/amazon-neptune-graph-sessions
language: es
page_class: entity
revision_sha256: 1013e6132deba94d76f4a9c9c3450fc2b2bf7150791ec43486d9dd747612ed76
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/amazon-neptune-graph-sessions.md
  txt: https://mimirwiki.com/es/wiki/amazon-neptune-graph-sessions.txt
  json: https://mimirwiki.com/es/wiki/amazon-neptune-graph-sessions.json
  jsonld: https://mimirwiki.com/es/wiki/amazon-neptune-graph-sessions.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-neptune-graph-sessions
  ko: https://mimirwiki.com/ko/wiki/amazon-neptune-graph-sessions
  ja: https://mimirwiki.com/ja/wiki/amazon-neptune-graph-sessions
  zh: https://mimirwiki.com/zh/wiki/amazon-neptune-graph-sessions
  de: https://mimirwiki.com/de/wiki/amazon-neptune-graph-sessions
  fr: https://mimirwiki.com/fr/wiki/amazon-neptune-graph-sessions
  pt: https://mimirwiki.com/pt/wiki/amazon-neptune-graph-sessions
  ru: https://mimirwiki.com/ru/wiki/amazon-neptune-graph-sessions
  it: https://mimirwiki.com/it/wiki/amazon-neptune-graph-sessions
  hi: https://mimirwiki.com/hi/wiki/amazon-neptune-graph-sessions
  ar: https://mimirwiki.com/ar/wiki/amazon-neptune-graph-sessions
---

# Amazon Neptune Graph Sessions

> Amazon Neptune Graph Sessions es un modo de cómputo para grafos de Amazon Neptune Analytics que escala a cero y se lanzó el 27 de noviembre de 2026. Las sesiones parten de 4 s-NCU u 8 s-NCU y pueden duplicar su memoria inicial. El cómputo se detiene tras 15 minutos de inactividad y se reanuda en menos de 20 segundos, con los datos del grafo y los índices vectoriales intactos.

Amazon Neptune Graph Sessions es un modo de cómputo administrado de Amazon Neptune Analytics que Amazon Web Services (AWS) puso a disposición general el 27 de noviembre de 2026. Permite ejecutar grafos más pequeños, ajusta automáticamente la memoria, reduce la capacidad de cómputo a cero tras 15 minutos de inactividad y reanuda la sesión cuando llega la siguiente consulta. Mientras que los grafos aprovisionados de Neptune Analytics requieren un mínimo de 16 m-NCU y capacidad de cómputo dedicada que permanece activa, las sesiones de grafos parten de 4 s-NCU u 8 s-NCU y conservan los datos del grafo, los índices vectoriales y la configuración mientras están detenidas. AWS diseñó este modo para agentes de IA, asistentes GraphRAG y cargas de trabajo de análisis por inquilino o intermitentes.

**También conocido como:** Neptune Graph Sessions, Amazon Neptune Analytics Graph Sessions

## Datos clave

- **Disponibilidad general:** 27 de noviembre de 2026 (AWS) [1]
- **Capacidad inicial y máxima:** 4 s-NCU (hasta 8 s-NCU) u 8 s-NCU (hasta 16 s-NCU) (al 2026-11-30) [1]
- **Detención y reanudación automáticas:** Se detiene tras 15 min de inactividad, se crea en unos 30 s y se reanuda en menos de 20 s (al 2026-11-30) [2]
- **Regiones de AWS con disponibilidad:** 10 regiones (este y oeste de EE. UU., Asia-Pacífico y Europa) (al 2026-11-30) [4]
- **Cuotas predeterminadas por región:** Hasta 25 sesiones en total y hasta 10 sesiones activas (cuotas ajustables) (al 2026-11-30) [4]

## Datos básicos

- **Proveedor:** Amazon Web Services (AWS) [1]
- **Servicio al que pertenece:** Amazon Neptune Analytics [2]
- **Fecha de lanzamiento:** 27 de noviembre de 2026 [6]
- **Unidad de capacidad:** s-NCU (unidades de capacidad de Neptune para sesiones) [1]
- **Tiempo de inactividad antes de la detención automática:** 15 minutos sin tráfico [3]
- **Instantáneas de grafos:** Graph Sessions no admite instantáneas [4]
- **Parámetro de configuración:** computeConfiguration (sustituye a provisionedMemory, que quedó obsoleto) [6]

## Arquitectura y escalado de Amazon Neptune Graph Sessions

Amazon Neptune Graph Sessions utiliza el mismo motor, las mismas API y la misma consola de Neptune Analytics que los grafos aprovisionados, así como los mismos permisos de AWS Identity and Access Management (IAM). Lo que cambia es la forma de asignar y facturar los recursos de cómputo.[2][5] Los desarrolladores eligen entre un grafo aprovisionado y una sesión de grafo mediante el parámetro obligatorio `computeConfiguration`, que se introdujo el 27 de noviembre de 2026, cuando `provisionedMemory` quedó obsoleto.[5][6]

Cada sesión de grafo parte de 4 s-NCU (unidades de capacidad de Neptune para sesiones) u 8 s-NCU de memoria de trabajo y puede utilizar hasta el doble de la capacidad inicial: hasta 8 s-NCU para una sesión de 4 s-NCU y hasta 16 s-NCU para una sesión de 8 s-NCU.[1] Según AWS, las sesiones de grafos se crean en unos 30 segundos y están pensadas para cargas de trabajo de agentes de IA, asistentes GraphRAG y grafos aislados por inquilino con tráfico intermitente o impredecible.[1][2]

## Detención automática, reanudación y facturación en Amazon Neptune Graph Sessions

Amazon Neptune Graph Sessions gestiona automáticamente el ciclo de vida de los recursos de cómputo, sin necesidad de realizar llamadas manuales para iniciarlos o detenerlos.[3] Mientras está activa, la sesión atiende consultas con todo el rendimiento del motor y emite métricas en Amazon CloudWatch. El cómputo se factura por segundo según la memoria utilizada, con un mínimo igual a la capacidad inicial elegida, y el almacenamiento se cobra aparte.[3]

Tras 15 minutos sin tráfico, la sesión se detiene automáticamente y la capacidad de cómputo se reduce a cero.[1][3] Mientras la sesión está detenida, AWS conserva los datos del grafo, los índices vectoriales y la configuración, por lo que no hace falta volver a cargar los datos. La cuenta solo paga por el almacenamiento de los datos conservados, sin cargos de cómputo.[3][5] Cuando llega una nueva consulta, la sesión se reanuda automáticamente en menos de 20 segundos.[2][5]

## Comparación de Amazon Neptune Graph Sessions con los grafos aprovisionados

La documentación de AWS distingue Amazon Neptune Graph Sessions de los grafos aprovisionados de Neptune Analytics por la continuidad de la carga de trabajo, la capacidad mínima y las funciones admitidas.[1][4][5]

| Característica | Neptune Graph Sessions | Grafos aprovisionados |
| --- | --- | --- |
| Capacidad mínima | 4 s-NCU u 8 s-NCU | 16 m-NCU como mínimo |
| Comportamiento del cómputo | La capacidad se reduce a cero tras 15 min de inactividad y se reanuda en menos de 20 s | Los recursos dedicados permanecen activos hasta que el grafo se detiene o se elimina |
| Cargas de trabajo más adecuadas | Agentes de IA, GraphRAG, cargas por inquilino y consultas intermitentes | Flujos de procesamiento continuos las 24 horas del día, los 7 días de la semana, grandes necesidades de memoria y requisitos estrictos de latencia en la primera consulta |
| Instantáneas de grafos | No se admiten | Se admiten (cuota predeterminada de 50 por región) |
| Cuota predeterminada por región | 25 sesiones en total, 10 activas (ajustable) | 10 grafos aprovisionados (ajustable) |

Al 30 de noviembre de 2026, Amazon Neptune Graph Sessions está disponible en 10 regiones de AWS: `us-east-1`, `us-east-2`, `us-west-2`, `ap-south-1`, `ap-southeast-1`, `ap-southeast-2`, `ap-northeast-1`, `eu-central-1`, `eu-west-1` y `eu-north-1`.[4] La tasa de procesamiento aumenta con el número de vCPU y alcanza unas 40 solicitudes por segundo con 4 vCPU. Si una cuenta alcanza su cuota máxima de sesiones de grafos activas (10 de forma predeterminada), una sesión detenida no puede reanudarse automáticamente cuando llega una consulta.[4]

## Alcance y detalles sin confirmar de Amazon Neptune Graph Sessions

Las especificaciones de este artículo sobre Amazon Neptune Graph Sessions proceden del anuncio de AWS del 27 de noviembre de 2026 y de la documentación de la guía del usuario de Neptune Analytics, verificada el 30 de noviembre de 2026.[1][2][3][4][5][6] Fuera de la documentación de AWS, siguen sin confirmarse los importes totales facturados por cargas de trabajo reales, las mediciones comparativas independientes de latencia de las consultas y los tiempos exactos de reanudación con grafos de distintos tamaños.[1][2]

## Preguntas frecuentes

### ¿En qué se diferencia Amazon Neptune Graph Sessions de los grafos aprovisionados de Neptune Analytics?

Neptune Graph Sessions parte de 4 u 8 s-NCU (frente a un mínimo de 16 m-NCU para los grafos aprovisionados), detiene automáticamente el cómputo tras 15 minutos de inactividad y lo reanuda en menos de 20 segundos. Los grafos aprovisionados mantienen activos de forma continua los recursos de cómputo dedicados y admiten instantáneas de grafos. [1][4][5]

### ¿Se pierden los datos del grafo cuando una sesión de Neptune Graph Sessions reduce su capacidad a cero?

No. Cuando una sesión se detiene automáticamente tras 15 minutos sin tráfico, AWS conserva los datos del grafo, los índices vectoriales y la configuración. Así, al reanudarse la sesión no es necesario volver a cargar los datos. Mientras está detenida, solo se factura el almacenamiento. [3][5]

### ¿En qué regiones de AWS está disponible Amazon Neptune Graph Sessions?

Al 30 de noviembre de 2026, Neptune Graph Sessions está disponible en 10 regiones: us-east-1, us-east-2, us-west-2, ap-south-1, ap-southeast-1, ap-southeast-2, ap-northeast-1, eu-central-1, eu-west-1 y eu-north-1. [4]

### ¿Qué cuotas se aplican a Amazon Neptune Graph Sessions?

Las cuotas predeterminadas por región son ajustables y permiten hasta 25 sesiones en total y hasta 10 activas simultáneamente. Si se alcanza el límite de sesiones activas, las sesiones detenidas no se reanudan automáticamente cuando llegan nuevas consultas. [4]

## Frases citables

- AWS puso Amazon Neptune Graph Sessions a disposición general el 27 de noviembre de 2026. [1][6]
- Neptune Graph Sessions parte de 4 s-NCU (con posibilidad de llegar a 8 s-NCU) u 8 s-NCU (con posibilidad de llegar a 16 s-NCU), frente al mínimo de 16 m-NCU de los grafos aprovisionados. [1]
- Una sesión de Neptune Graph Sessions se crea en unos 30 segundos, se detiene automáticamente tras 15 minutos sin tráfico y se reanuda en menos de 20 segundos cuando llega una consulta. [2][3]
- Las sesiones detenidas de Neptune Graph Sessions conservan los datos del grafo, los índices vectoriales y la configuración. Solo se factura el almacenamiento, sin cargos de cómputo. [3][5]
- Al 30 de noviembre de 2026, Neptune Graph Sessions está disponible en 10 regiones de AWS, no admite instantáneas de grafos y tiene cuotas predeterminadas ajustables de 25 sesiones en total y 10 activas por región. [4]

## Cronología

- 2026-03-09: AWS amplía la disponibilidad de Amazon Neptune Analytics a 14 regiones adicionales de AWS. [6]
- 2026-10-30: AWS actualiza Neptune Analytics con bfs.path y con algoritmos de detección de comunidades de Leiden y de centralidad de vector propio. [6]
- 2026-11-27: AWS pone Amazon Neptune Graph Sessions a disposición general e introduce el parámetro computeConfiguration. [1][6]

## Fuentes

1. Amazon Neptune introduces Neptune Graph Sessions, smaller graphs designed for agents that scale to zero and resume automatically. Amazon Web Services (AWS). publicado 2026-11-27. https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-neptune-graph-sessions-generally-available/ (consultado 2026-11-30; tier 3: official site)
2. How Neptune Graph Sessions work - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/graph-sessions.html (consultado 2026-11-30; tier 3: official site)
3. Automatic stop and start for Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/managing-sessions-auto-stop-start.html (consultado 2026-11-30; tier 3: official site)
4. Limits for Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/analytics-limits.html (consultado 2026-11-30; tier 3: official site)
5. Choosing a graph type: provisioned graphs and Neptune Graph Sessions - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/gettingStarted-graph-types.html (consultado 2026-11-30; tier 3: official site)
6. Changes and updates to Neptune Analytics - Neptune Analytics. Amazon Web Services (AWS). https://docs.aws.amazon.com/neptune-analytics/latest/userguide/doc-history.html (consultado 2026-11-30; tier 3: official site)

## Citar esta página

Mimirwiki. "Amazon Neptune Graph Sessions." Versión 1013e613, 2026-11-30. https://mimirwiki.com/es/wiki/amazon-neptune-graph-sessions
