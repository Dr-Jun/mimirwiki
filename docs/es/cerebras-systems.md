---
title: "Cerebras Systems"
subtitle: "Empresa estadounidense de hardware de IA que desarrolla procesadores a escala de oblea y sistemas de inferencia"
canonical_url: https://mimirwiki.com/es/wiki/cerebras-systems
language: es
page_class: entity
revision_sha256: 33c01f470d03d763e6537fa65ec5d313e97f9e13b14888d07e7bbef734506f51
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/cerebras-systems.md
  txt: https://mimirwiki.com/es/wiki/cerebras-systems.txt
  json: https://mimirwiki.com/es/wiki/cerebras-systems.json
  jsonld: https://mimirwiki.com/es/wiki/cerebras-systems.jsonld
translations:
  en: https://mimirwiki.com/wiki/cerebras-systems
  ko: https://mimirwiki.com/ko/wiki/cerebras-systems
  ja: https://mimirwiki.com/ja/wiki/cerebras-systems
  zh: https://mimirwiki.com/zh/wiki/cerebras-systems
  de: https://mimirwiki.com/de/wiki/cerebras-systems
  fr: https://mimirwiki.com/fr/wiki/cerebras-systems
  pt: https://mimirwiki.com/pt/wiki/cerebras-systems
  ru: https://mimirwiki.com/ru/wiki/cerebras-systems
  it: https://mimirwiki.com/it/wiki/cerebras-systems
  hi: https://mimirwiki.com/hi/wiki/cerebras-systems
  ar: https://mimirwiki.com/ar/wiki/cerebras-systems
---

# Cerebras Systems

> Cerebras Systems (NASDAQ: CBRS) es una empresa de semiconductores y sistemas de IA con sede en Sunnyvale, California, conocida por sus procesadores Wafer-Scale Engine y sus sistemas CS-3. El 1 de diciembre de 2026, Cerebras y NVIDIA anunciaron una colaboración plurianual que combina bastidores NVIDIA GB300 NVL72 para procesar las entradas con sistemas Cerebras CS-3 para generar tokens, bajo la coordinación de NVIDIA Dynamo.

Cerebras Systems (NASDAQ: CBRS) es una empresa estadounidense de hardware de inteligencia artificial con sede en Sunnyvale, California. Diseña chips de IA a escala de oblea, conocidos como Wafer-Scale Engine (WSE), y sistemas de computación a escala de bastidor. Sus sistemas están diseñados para el entrenamiento de redes neuronales y la inferencia de baja latencia, incluidos los despliegues de inferencia desagregada que separan el procesamiento de las entradas de la generación de tokens. El 1 de diciembre de 2026, Cerebras Systems y NVIDIA anunciaron una colaboración plurianual que combina la computación acelerada y el software Dynamo de NVIDIA con sistemas Cerebras para la inferencia en agentes de IA.

**También conocido como:** Cerebras, CBRS

## Datos clave

- **Sede:** Sunnyvale, California, Estados Unidos [5]
- **Símbolo bursátil:** NASDAQ: CBRS (al 2026-12-01) [1]
- **Procesador principal:** Wafer-Scale Engine (WSE-3) (al 2026-12-03) [6]
- **Colaboración con NVIDIA:** Anunciada el 1 de diciembre de 2026 (al 2026-12-01) [1]

## Datos básicos

- **Nombre de la empresa:** Cerebras Systems [1]
- **Símbolo bursátil:** NASDAQ: CBRS (al 2026-12-01) [1]
- **Sede:** 1237 E. Arques Ave, Sunnyvale, California [5]
- **Cofundador y director de tecnología:** Sean Lie (al 2026-12-01) [1]
- **Sistema actual:** CS-3 (WSE-3) (al 2026-12-03) [6]
- **Sistemas previstos para 2027:** CS-4 y CS-5 (al 2026-12-01) [1]
- **Componentes del clúster:** CS-X, MemoryX, SwarmX [6]
- **Principal software asociado:** NVIDIA Dynamo (inferencia desagregada) (al 2026-12-01) [1]

## Arquitectura a escala de oblea y diseño de clústeres de Cerebras Systems

Cerebras Systems construye clústeres de computación para IA con procesadores Wafer-Scale Engine (WSE) alojados en nodos de la serie CS montados en bastidor.[6] En su documentación para desarrolladores, Cerebras indica que el sistema CS-3 incorpora el procesador WSE-3, introduce una nueva arquitectura del conjunto de instrucciones, aumenta el ancho de las operaciones SIMD (una instrucción, múltiples datos) e incrementa en un 20 % el número de núcleos y en un 30 % el ancho de banda de entrada y salida respecto al sistema CS-2.[6]

Un clúster a escala de oblea de Cerebras combina nodos de computación de la serie CS con la tecnología MemoryX, que permite almacenar y transmitir de forma continua los pesos del modelo, la tecnología SwarmX, que interconecta varios nodos CS, y servidores de preprocesamiento de entradas y de administración.[6] La arquitectura está diseñada para ampliar el entrenamiento y la inferencia de redes neuronales a un gran número de núcleos sin recurrir a la partición de memoria habitual en los sistemas distribuidos con GPU.[6]

## Enfoque de Cerebras Systems para la inferencia desagregada

Cerebras Systems presentó la inferencia desagregada en una entrada de su blog técnico del 17 de noviembre de 2026. Este enfoque separa las dos etapas de la inferencia de un modelo de IA y asigna cada una a un tipo de hardware distinto.[4] En una solicitud de inferencia, el procesamiento de la entrada (prefill) incorpora los datos de entrada y genera un estado intermedio del modelo, mientras que la generación de la respuesta (decode) produce los tokens de salida de forma secuencial.[4]

Según Cerebras Systems, combinar GPU para el prefill con sistemas Cerebras para el decode permite a los operadores aumentar la tasa de producción de tokens por megavatio en centros de datos con potencia eléctrica limitada, manteniendo la velocidad de generación de los sistemas Cerebras.[4] Cerebras informó de que su despliegue desagregado en producción alcanzó en Cerebras Inference Cloud una tasa de tokens por megavatio cinco veces mayor a la misma velocidad de generación. La empresa señaló que las mejoras de rendimiento observadas varían según la carga de trabajo, la configuración, la fecha y los modelos evaluados.[4][5]

## Colaboración plurianual entre Cerebras Systems y NVIDIA

El 1 de diciembre de 2026, Cerebras Systems y NVIDIA anunciaron conjuntamente una colaboración estratégica plurianual para acelerar la inferencia en agentes de IA mediante una arquitectura desagregada.[1][2] Ian Buck, vicepresidente de NVIDIA, también destacó la colaboración en su presentación del 1 de diciembre de 2026 en la GTC de Washington D. C. y señaló que el software NVIDIA Dynamo reparte las tareas de inferencia entre los sistemas de NVIDIA y los de Cerebras.[3]

En el despliegue inicial anunciado por ambas empresas, los sistemas NVIDIA GB300 NVL72 a escala de bastidor se encargan del procesamiento de las entradas (prefill) y los sistemas Cerebras CS-3 generan los tokens (decode). NVIDIA Dynamo coordina ambas etapas y transfiere el estado de claves y valores (KV) entre los sistemas del clúster interconectado.[1][2] Sean Lie, cofundador y director de tecnología de Cerebras, afirmó que los modelos de razonamiento generan más tokens y que los agentes conservan contextos más amplios entre pasos, lo que hace que las configuraciones desagregadas con distintos tipos de hardware sean adecuadas para los servicios basados en agentes de IA.[1]

## Hoja de ruta de Cerebras Systems para 2027 y estado del despliegue

Cerebras Systems y NVIDIA afirmaron el 1 de diciembre de 2026 que la solución conjunta de inferencia desagregada estaría disponible en Cerebras Cloud en 2026 y que ya habían comenzado los despliegues en centros de datos de clientes.[1][2] Su hoja de ruta para 2027 contempla combinar los sistemas NVIDIA Vera Rubin NVL72 con los próximos sistemas Cerebras CS-4 y CS-5, mientras ambas empresas exploran NVIDIA NVLink Fusion y la arquitectura abierta NVIDIA MGX a escala de bastidor.[1][2]

Hasta el 3 de diciembre de 2026, los anuncios públicos de Cerebras Systems y NVIDIA no habían dado a conocer las fechas exactas de instalación en centros de datos de clientes, los precios, el alcance de la adopción entre los clientes ni resultados de pruebas de rendimiento realizadas por terceros independientes sobre el despliegue conjunto de los sistemas GB300 NVL72 y CS-3.[1][2][5]

## Preguntas frecuentes

### ¿Qué fabrica Cerebras Systems?

Cerebras Systems fabrica procesadores de IA a escala de oblea llamados Wafer-Scale Engines (WSE) y sistemas de computación completos como el CS-3, además de la infraestructura de clústeres MemoryX y SwarmX para el entrenamiento y la inferencia de modelos de IA. [6]

### ¿Qué es la inferencia desagregada en la colaboración entre Cerebras y NVIDIA?

La inferencia desagregada divide una solicitud de IA en dos etapas que se ejecutan en equipos distintos. Los sistemas NVIDIA GB300 NVL72 procesan la entrada (prefill) y los sistemas Cerebras CS-3 generan los tokens de salida (decode). El software NVIDIA Dynamo coordina ambas etapas. [1][4]

### ¿Qué incluye la hoja de ruta de Cerebras y NVIDIA para 2027?

La hoja de ruta para 2027 incluye combinar los sistemas NVIDIA Vera Rubin NVL72 con los sistemas Cerebras CS-4 y CS-5, además de explorar NVIDIA NVLink Fusion y la arquitectura abierta NVIDIA MGX a escala de bastidor. [1][2]

### ¿Ya se ha desplegado la solución conjunta de Cerebras y NVIDIA?

El 1 de diciembre de 2026, ambas empresas anunciaron que ya habían comenzado los despliegues en centros de datos de clientes y que la solución estaría disponible en Cerebras Cloud durante 2026. No dieron a conocer fechas concretas de instalación ni precios. [1][2]

## Frases citables

- Cerebras Systems (NASDAQ: CBRS) tiene su sede en 1237 E. Arques Ave, Sunnyvale, California. [1][5]
- El sistema Cerebras CS-3 utiliza el procesador WSE-3 y aumenta en un 20 % el número de núcleos y en un 30 % el ancho de banda de entrada y salida respecto al CS-2. [6]
- El 17 de noviembre de 2026, Cerebras informó de que su configuración de inferencia desagregada en producción alcanzó una tasa de tokens por megavatio cinco veces mayor. [4]
- El 1 de diciembre de 2026, Cerebras Systems y NVIDIA anunciaron una colaboración plurianual que combina sistemas NVIDIA GB300 NVL72 para el procesamiento de la entrada (prefill) con sistemas Cerebras CS-3 para la generación de tokens (decode), bajo la coordinación de NVIDIA Dynamo. [1][2]
- La hoja de ruta de Cerebras y NVIDIA para 2027 incluye los sistemas NVIDIA Vera Rubin NVL72 junto con los sistemas Cerebras CS-4 y CS-5. [1][2]

## Cronología

- 2026-11-17: Cerebras publica una entrada de blog sobre inferencia desagregada en la que detalla cómo combina en producción el procesamiento de entradas (prefill) con GPU y la generación de tokens (decode) con sistemas Cerebras. [4]
- 2026-12-01: Cerebras Systems y NVIDIA anuncian una colaboración plurianual para la inferencia desagregada en agentes de IA con GB300 NVL72, CS-3 y NVIDIA Dynamo. [1][2][3]

## Fuentes

1. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. Cerebras Systems. publicado 2026-12-01. https://www.cerebras.ai/press-release/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (consultado 2026-12-03; tier 3: official site)
2. Cerebras and NVIDIA Collaborate to Accelerate Agentic Inference. NVIDIA Newsroom. publicado 2026-12-01. https://nvidianews.nvidia.com/news/cerebras-and-nvidia-collaborate-to-accelerate-agentic-inference (consultado 2026-12-03; tier 3: official site)
3. NVIDIA's Ian Buck: America's SI Infrastructure Is Being Built at Home, and Headed to Orbit. NVIDIA Blog. publicado 2026-12-01. https://blogs.nvidia.com/blog/ian-buck-gtc-dc-26/ (consultado 2026-12-03; tier 3: official site)
4. Cerebras Launches Disaggregated Inference. Cerebras Systems. publicado 2026-11-17. https://www.cerebras.ai/blog/cerebras-launches-disaggregated-inference (consultado 2026-12-03; tier 3: official site)
5. Cerebras Official Website. Cerebras Systems. https://www.cerebras.ai/ (consultado 2026-12-03; tier 3: official site)
6. Cerebras Wafer-Scale Cluster - Cerebras Developer Documentation. Cerebras Systems. https://training-api.cerebras.ai/en/latest/wsc/Concepts/how-cerebras-works.html (consultado 2026-12-03; tier 3: official site)

## Citar esta página

Mimirwiki. "Cerebras Systems." Versión 33c01f47, 2026-12-03. https://mimirwiki.com/es/wiki/cerebras-systems
