---
title: "SenseNova RoboRSI"
subtitle: "Marco de robótica con IA incorporada y modelo abierto de 27 mil millones de parámetros de SenseTime que combinan políticas VLA y código como política de control"
canonical_url: https://mimirwiki.com/es/wiki/sensenova-roborsi
language: es
page_class: entity
revision_sha256: 052857a0552696ac1df280a074a787f3fd5c61e9be90b4b23cef47c8082831df
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/sensenova-roborsi.md
  txt: https://mimirwiki.com/es/wiki/sensenova-roborsi.txt
  json: https://mimirwiki.com/es/wiki/sensenova-roborsi.json
  jsonld: https://mimirwiki.com/es/wiki/sensenova-roborsi.jsonld
translations:
  en: https://mimirwiki.com/wiki/sensenova-roborsi
  ko: https://mimirwiki.com/ko/wiki/sensenova-roborsi
  ja: https://mimirwiki.com/ja/wiki/sensenova-roborsi
  zh: https://mimirwiki.com/zh/wiki/sensenova-roborsi
  de: https://mimirwiki.com/de/wiki/sensenova-roborsi
  fr: https://mimirwiki.com/fr/wiki/sensenova-roborsi
  pt: https://mimirwiki.com/pt/wiki/sensenova-roborsi
  ru: https://mimirwiki.com/ru/wiki/sensenova-roborsi
  it: https://mimirwiki.com/it/wiki/sensenova-roborsi
  hi: https://mimirwiki.com/hi/wiki/sensenova-roborsi
  ar: https://mimirwiki.com/ar/wiki/sensenova-roborsi
---

# SenseNova RoboRSI

> SenseNova RoboRSI es un marco abierto de IA incorporada de SenseTime con un modelo de 27 mil millones de parámetros (SenseNova-RoboRSI-27B), lanzado en noviembre de 2026. Combina políticas de visión, lenguaje y acción (VLA) con control robótico directo mediante código como política. SenseTime comunicó una puntuación de 34,7 en RoboDojo frente a los 10,0 de la versión Preview, así como 9 de 10 ensayos exitosos de apilamiento de bloques con Piper X y 6 de 10 de recogida y colocación de objetos con Piper.

SenseNova RoboRSI es un marco de IA incorporada y un modelo abierto de 27 mil millones de parámetros (`SenseNova-RoboRSI-27B`) que el equipo SenseNova de SenseTime lanzó a finales de noviembre de 2026 para crear, evaluar y mejorar de forma recursiva agentes de manipulación robótica. La versión preliminar (Preview) se apoyaba principalmente en habilidades predefinidas de visión, lenguaje y acción (VLA). La versión completa integra la ejecución de políticas VLA con el control directo mediante código como política, a través de un conjunto unificado de herramientas. Así, el modelo puede inspeccionar movimientos propuestos, ejecutar solo algunos tramos de una trayectoria o escribir código para posicionar pinzas robóticas a partir de la información que recibe sobre la ejecución. SenseTime comunicó una puntuación media de 34,7 en la prueba de simulación RoboDojo y los resultados de ensayos con brazos robóticos físicos Piper y Piper X.

**También conocido como:** SenseNova-RoboRSI, SenseNova-RoboRSI-27B

## Datos clave

- **Desarrollador:** SenseTime (OpenSenseNova / equipo SenseNova) [2]
- **Tamaño del modelo y lanzamiento:** Versión completa de SenseNova-RoboRSI-27B (del 25 al 27 de noviembre de 2026) (al 2026-11-30) [1]
- **Arquitectura de control:** Integración de VLA y código como política mediante la coevolución del modelo y su entorno de ejecución [1]
- **Prueba de simulación RoboDojo:** Puntuación media de 34,7 (3,47 veces los 10,0 de la versión Preview, según el desarrollador) (al 2026-11-26) [2]
- **Ensayos con robots físicos:** 9 de 10 en apilamiento de bloques (Piper X) y 6 de 10 en recogida y colocación de objetos (Piper) (al 2026-11-26) [2]

## Datos básicos

- **Desarrollador:** SenseTime (SenseNova) [2]
- **Modelo publicado:** SenseNova-RoboRSI-27B [5]
- **Fechas de lanzamiento:** 25 de noviembre de 2026 (blog), 26 de noviembre de 2026 (comunicado) y 27 de noviembre de 2026 (Hugging Face) [1]
- **Paradigma principal:** VLA y código como política con un conjunto unificado de herramientas [1]
- **Prueba de simulación:** RoboDojo (prueba de manipulación con dos brazos) [6]
- **Repositorios abiertos:** GitHub (OpenSenseNova) y Hugging Face (sensenova) [3]

## Arquitectura de SenseNova RoboRSI con VLA y código como política

El equipo SenseNova de SenseTime describe SenseNova RoboRSI como un marco unificado para crear, evaluar y mejorar de forma recursiva agentes de IA incorporada mediante la coevolución del modelo y su entorno de ejecución.[1][3][4] En la versión anterior, `SenseNova-RoboRSI-27B-Preview`, los desarrolladores proporcionaban habilidades específicas para cada tarea y el modelo recurría principalmente a políticas predefinidas de visión, lenguaje y acción (VLA) para mover el robot.[1][2]

En la versión completa de `SenseNova-RoboRSI-27B`, anunciada el 25 y el 26 de noviembre de 2026, SenseTime incorporó un conjunto de herramientas común a todas las tareas. El modelo de 27 mil millones de parámetros puede decidir de forma autónoma cuándo invocar una política VLA, inspeccionar un movimiento propuesto por una política VLA, ejecutar solo un tramo de una trayectoria o escribir directamente código para posicionar una pinza robótica y coordinar las acciones posteriores en función de los resultados de la ejecución.[1][2][4]

## Diferencias entre la evaluación en el simulador RoboDojo y los ensayos con robots físicos

La documentación y los anuncios de SenseNova RoboRSI distinguen entre la **evaluación en simulación** y los **ensayos con robots físicos**, que emplean tareas, equipos y métricas de éxito diferentes.[2][5][6]

- **Prueba de simulación (RoboDojo)**: RoboDojo evalúa la manipulación robótica con dos brazos mediante tareas de interacción con objetos, razonamiento espacial, memoria y ejecución de secuencias largas de acciones.[6] Según SenseTime, `SenseNova-RoboRSI-27B` obtuvo una puntuación media de **34,7 puntos** en RoboDojo, 3,47 veces los 10,0 puntos de la versión Preview y por encima de la puntuación que el equipo de RoboDojo registró para GPT-6-Astra.[2]
- **Ensayos con robots físicos (transferencia de la simulación al entorno real)**: Con pesos aprendidos en simulación, la versión completa apiló bloques en **9 de 10 ensayos** con un brazo robótico **Piper X**, y recogió y colocó diversos objetos en **6 de 10 ensayos** con un brazo robótico **Piper**, según SenseTime.[2]

## Repositorios de código abierto y ficha del modelo de SenseNova RoboRSI

SenseTime distribuyó el marco SenseNova RoboRSI, la integración de la prueba de evaluación y los pesos del modelo en repositorios públicos de GitHub y Hugging Face.[3][4][5][6] El repositorio de GitHub (`OpenSenseNova/SenseNova-RoboRSI`) aloja la descripción técnica (`docs/sensenova-roborsi-27b.md`) y la integración de la evaluación de RoboDojo (`benchmarks/robodojo/README.md`). Hugging Face aloja la ficha del modelo `sensenova/SenseNova-RoboRSI-27B`, actualizada el 27 de noviembre de 2026, y la entrada técnica del blog de la comunidad del 25 de noviembre de 2026.[1][3][4][5][6]

## Alcance y aspectos sin confirmar de SenseNova RoboRSI

Las puntuaciones de rendimiento, los recuentos de tareas y los detalles de la arquitectura que recoge este artículo sobre SenseNova RoboRSI proceden exclusivamente del comunicado oficial de SenseTime, de la ficha del modelo y la entrada del blog de Hugging Face, y de la documentación de GitHub. Estas fuentes se verificaron el 30 de noviembre de 2026.[1][2][3][4][5][6] Siguen sin confirmarse la reproducción independiente de los resultados por terceros con otros equipos robóticos o en otros entornos, así como la fiabilidad en operaciones prolongadas.[2]

## Preguntas frecuentes

### ¿Qué es SenseNova RoboRSI?

SenseNova RoboRSI es un marco de código abierto para IA incorporada y un modelo de 27 mil millones de parámetros (SenseNova-RoboRSI-27B) de SenseTime. Combina políticas de visión, lenguaje y acción (VLA) con control directo mediante código como política para la manipulación robótica. [1][2][3]

### ¿En qué se diferencian la prueba de simulación y los ensayos con robots físicos de SenseNova RoboRSI?

En simulación, SenseTime comunicó una puntuación media de 34,7 en la prueba de manipulación con dos brazos de RoboDojo, frente a los 10,0 de la versión Preview. En robots físicos, con pesos aprendidos en simulación, SenseTime comunicó 9 de 10 ensayos exitosos de apilamiento de bloques con un brazo Piper X y 6 de 10 de recogida y colocación de objetos con un brazo Piper. [2][6]

### ¿Qué cambió en la versión completa respecto a SenseNova-RoboRSI-27B-Preview?

La versión Preview utilizaba principalmente habilidades VLA predefinidas para cada tarea. La versión completa ofrece un conjunto de herramientas común a todas las tareas que permite al modelo elegir de forma autónoma entre invocar una política VLA, ejecutar solo una parte de un movimiento o escribir directamente código de control. [1][2]

### ¿Dónde se alojan los pesos del modelo y el código de evaluación de SenseNova RoboRSI?

El marco, la documentación técnica y la integración de RoboDojo se alojan en GitHub, en OpenSenseNova/SenseNova-RoboRSI. Los pesos del modelo de 27 mil millones de parámetros se alojan en Hugging Face, en sensenova/SenseNova-RoboRSI-27B. [3][5][6]

## Frases citables

- SenseNova-RoboRSI-27B es un modelo de IA incorporada de SenseTime con 27 mil millones de parámetros que combina políticas de visión, lenguaje y acción (VLA) con control directo mediante código como política. [1][2]
- SenseTime comunicó que SenseNova-RoboRSI-27B obtuvo una puntuación media de 34,7 puntos en la prueba de simulación RoboDojo, 3,47 veces los 10,0 puntos de la versión Preview. [2]
- En las pruebas de transferencia a robots físicos con pesos aprendidos en simulación, SenseTime comunicó 9 de 10 ensayos exitosos de apilamiento de bloques con un brazo Piper X y 6 de 10 de recogida y colocación de objetos con un brazo Piper. [2]
- RoboDojo evalúa la manipulación robótica con dos brazos mediante tareas de interacción con objetos, razonamiento espacial, memoria y ejecución de secuencias largas de acciones. [6]

## Cronología

- 2026-11-25: SenseNova publica en el blog técnico de Hugging Face una entrada sobre la coevolución del modelo y su entorno de ejecución que integra VLA y código como política. [1]
- 2026-11-26: SenseTime anuncia la versión completa de SenseNova-RoboRSI-27B y comunica una puntuación de 34,7 en RoboDojo y los resultados de ensayos con brazos robóticos físicos Piper y Piper X. [2]
- 2026-11-27: Se actualiza el repositorio del modelo sensenova/SenseNova-RoboRSI-27B en Hugging Face junto con la documentación de la prueba de evaluación en GitHub. [3][5]

## Fuentes

1. SenseNova-RoboRSI: Integrating VLA and Code as Policy Through Model-Harness Co-Evolution. SenseNova (Hugging Face). publicado 2026-11-25. https://huggingface.co/blog/sensenova/roborsi (consultado 2026-11-30; tier 3: official site)
2. SenseNova-RoboRSI-27B Full Release News. SenseTime. publicado 2026-11-26. https://www.sensetime.com/en/news/sensenova-roborsi-27b-full-release-20261126-1138 (consultado 2026-11-30; tier 3: official site)
3. GitHub - OpenSenseNova/SenseNova-RoboRSI. OpenSenseNova (GitHub). https://github.com/OpenSenseNova/SenseNova-RoboRSI (consultado 2026-11-30; tier 3: official site)
4. SenseNova-RoboRSI-27B Technical Documentation. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/docs/sensenova-roborsi-27b.md (consultado 2026-11-30; tier 3: official site)
5. sensenova/SenseNova-RoboRSI-27B Model Card. SenseNova (Hugging Face). publicado 2026-11-27. https://huggingface.co/sensenova/SenseNova-RoboRSI-27B (consultado 2026-11-30; tier 3: official site)
6. RoboDojo Benchmark Integration README. OpenSenseNova (GitHub). https://raw.githubusercontent.com/OpenSenseNova/SenseNova-RoboRSI/main/benchmarks/robodojo/README.md (consultado 2026-11-30; tier 3: official site)

## Citar esta página

Mimirwiki. "SenseNova RoboRSI." Versión 052857a0, 2026-11-30. https://mimirwiki.com/es/wiki/sensenova-roborsi
