---
title: "DR Tulu 2"
subtitle: "Agente abierto de investigación profunda de 4000 millones de parámetros del Allen Institute for AI entrenado en entornos de búsqueda simulados"
canonical_url: https://mimirwiki.com/es/wiki/dr-tulu-2
language: es
page_class: entity
revision_sha256: b98642e10df2b569cb845c15880f7a278cfa368a315cb73662013ceba10a0e99
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/dr-tulu-2.md
  txt: https://mimirwiki.com/es/wiki/dr-tulu-2.txt
  json: https://mimirwiki.com/es/wiki/dr-tulu-2.json
  jsonld: https://mimirwiki.com/es/wiki/dr-tulu-2.jsonld
translations:
  en: https://mimirwiki.com/wiki/dr-tulu-2
  ko: https://mimirwiki.com/ko/wiki/dr-tulu-2
  ja: https://mimirwiki.com/ja/wiki/dr-tulu-2
  zh: https://mimirwiki.com/zh/wiki/dr-tulu-2
  de: https://mimirwiki.com/de/wiki/dr-tulu-2
  fr: https://mimirwiki.com/fr/wiki/dr-tulu-2
  pt: https://mimirwiki.com/pt/wiki/dr-tulu-2
  ru: https://mimirwiki.com/ru/wiki/dr-tulu-2
  it: https://mimirwiki.com/it/wiki/dr-tulu-2
  hi: https://mimirwiki.com/hi/wiki/dr-tulu-2
  ar: https://mimirwiki.com/ar/wiki/dr-tulu-2
---

# DR Tulu 2

> Anunciado el 1 de diciembre de 2026, DR Tulu 2 combina el modelo de 4000 millones de parámetros DR-Tulu2-4B (postentrenado directamente desde Qwen3.5-4B mediante aprendizaje por refuerzo sin ajuste fino supervisado ni destilación) con DR-Anything, un marco independiente que construye entornos locales de búsqueda simulados. Ai2 publicó los pesos bajo licencia Apache 2.0, el código de entrenamiento y evaluación en GitHub, un informe técnico y tres conjuntos de datos de dominio bajo licencia ODC-By (web general, ciencia y finanzas). Ai2 reportó puntuaciones de vanguardia entre los agentes abiertos de DR comparados en 9 de 10 benchmarks y ninguna brecha observada entre simulación y realidad.

DR Tulu 2 (publicado como el modelo DR-Tulu2-4B) es un agente abierto de investigación profunda (deep research, DR) desarrollado por el Allen Institute for AI (Ai2) y colaboradores académicos para realizar búsquedas en múltiples turnos, lectura y síntesis en la web y en corpus de dominio.

**También conocido como:** DR-Tulu2-4B, DR-Anything, Ai2 DR Tulu 2

## Datos clave

- **Desarrollador:** Allen Institute for AI (Ai2) y colaboradores universitarios [4]
- **Fecha de lanzamiento:** 1 de diciembre de 2026 [1]
- **Modelo base y tamaño:** Qwen3.5-4B (4B parámetros densos, contexto de 128K) [4]
- **Método de entrenamiento:** RL directo en entornos simulados mediante DR-Anything [1]
- **Licencia del modelo:** Apache 2.0 (conjuntos de datos bajo ODC-By por separado) [4]

## Datos básicos

- **Nombre del proyecto:** DR Tulu 2 (modelo: DR-Tulu2-4B) [1]
- **Marco de trabajo:** DR-Anything (generador de entornos de búsqueda simulados) [1]
- **Desarrollador:** Ai2, UW, Universidad de Waterloo, CMU [4]
- **Fecha de lanzamiento:** 1 de diciembre de 2026 [1]
- **Modelo base:** Qwen3.5-4B [4]
- **Parámetros:** 4000 millones (denso) [4]
- **Despliegue de entrenamiento:** Contexto de 128K tokens; hasta 150 llamadas a herramientas por despliegue [4]
- **Dominios publicados:** Web general, literatura científica, informes financieros [1]
- **Licencia del modelo:** Apache 2.0 [4]
- **Licencia de datos:** ODC-By (corpus web, científico y financiero) [5]

## Descripción general de DR Tulu 2 y lanzamiento de diciembre de 2026

DR Tulu 2 fue publicado el 1 de diciembre de 2026 por el Allen Institute for AI (Ai2) junto con investigadores de la Universidad de Washington, la Universidad de Waterloo y la Universidad Carnegie Mellon como el segundo de cuatro lanzamientos abiertos del evento Beyond the Model de Ai2. El lanzamiento incluye el modelo de agente de 4000 millones de parámetros DR-Tulu2-4B, el marco de generación de entornos DR-Anything, código abierto de evaluación y entrenamiento, un informe técnico y tres entornos de búsqueda por dominio.[1][4]

Ai2 distingue el modelo de agente del marco de entornos: DR-Tulu2-4B es el modelo que formula consultas de búsqueda de forma iterativa, abre páginas y sintetiza respuestas en múltiples turnos, mientras que DR-Anything es el marco separado que se utiliza para sintetizar preguntas de investigación, verificadores y corpus locales de documentos para el entrenamiento.[1][2]

## DR Tulu 2, DR-Anything y aprendizaje por refuerzo simulado

Entrenar agentes de investigación profunda con aprendizaje por refuerzo (RL) frente a APIs comerciales de búsqueda web en vivo está limitado por las tarifas por consulta, los límites de tasa y la latencia de red. DR-Anything aborda este cuello de botella tomando una colección de documentos y un pequeño conjunto de preguntas semilla, sintetizando preguntas de investigación fundamentadas y verificadores de calificación, y ampliando un corpus local consultable (servido mediante índices BM25 locales) con páginas web que probablemente consulte el agente.[1][2][3]

DR-Tulu2-4B se postentrena aplicando aprendizaje por refuerzo directamente sobre Qwen3.5-4B, sin ajuste fino supervisado (SFT) ni destilación desde un modelo maestro más grande. Según la ficha del modelo en Hugging Face, el modelo denso de 4B se entrena con una ventana de contexto de 128K tokens y hasta 150 llamadas a herramientas por despliegue, interactuando con herramientas locales de búsqueda y terminal web.[4]

## Benchmarks reportados y eficiencia de entrenamiento de DR Tulu 2

En su informe técnico y publicación de lanzamiento, Ai2 informó que DR-Tulu2-4B alcanzó una precisión de vanguardia entre los agentes abiertos de investigación profunda comparados en 9 de 10 benchmarks que abarcan investigación web general, financiera y científica. Ai2 señaló que DR-Tulu2-4B superó a la línea base abierta más sólida evaluada (Tongyi DeepResearch con resumidor de páginas) por 9,7 puntos en promedio en los diez benchmarks, y superó por más de 8 puntos en promedio a un agente construido sobre el modelo mucho mayor Nemotron 3 Super 120B-A12B.[1][2]

En la Figura 4(a) del informe técnico, Ai2 comparó el entrenamiento en web en vivo frente al entrenamiento simulado en tres tareas a las 200 actualizaciones de entrenamiento, reportando una precisión media de 38,2 para el entrenamiento simulado frente a 35,4 para el entrenamiento en web en vivo, lo que indica que no se observó una brecha entre simulación y realidad en esos experimentos. Los autores también reportaron un tiempo de espera de búsqueda por despliegue 233 veces más rápido (0,8 segundos frente a 186 segundos) y un costo experimental de búsqueda 260 veces menor (17,52 dólares frente a 4.548 dólares) al trasladar la búsqueda fuera de línea.[2]

## Artefactos abiertos, licencias y límites no verificados de DR Tulu 2

Ai2 publicó los pesos de DR-Tulu2-4B en Hugging Face y sus recetas de entrenamiento Prime-RL, el cliente de evaluación Verifiers y el constructor local de índices BM25 en GitHub bajo la licencia Apache 2.0, sujetos a las Directrices de Uso Responsable de Ai2 para fines de investigación y educación. Los tres conjuntos de datos de dominio complementarios en Hugging Face (allenai/dr-tulu2-web, allenai/dr-tulu2-science y allenai/dr-tulu2-finance) se distribuyen por separado bajo la licencia ODC-By.[3][4][5][6][7]

Al 2 de diciembre de 2026, todas las cifras de precisión y costo provienen del propio informe técnico de Ai2 y de su entorno experimental controlado. La replicación independiente por terceros, la generalización a idiomas distintos del inglés o distribuciones de documentos no vistas, y los costos de servicio en producción de extremo a extremo (distintos de las tarifas experimentales de API de búsqueda) siguen sin verificarse.[2]

## Preguntas frecuentes

### ¿Cuál es la diferencia entre DR Tulu 2 y DR-Anything?

DR Tulu 2 (publicado como DR-Tulu2-4B) es el modelo de agente de investigación profunda de 4000 millones de parámetros que busca y sintetiza respuestas. DR-Anything es el marco separado que Ai2 construyó para generar automáticamente preguntas de entrenamiento, verificadores y entornos locales de búsqueda simulados. [1][2]

### ¿Qué modelo base y método de entrenamiento utiliza DR-Tulu2-4B?

DR-Tulu2-4B se postentrena directamente a partir de Qwen3.5-4B mediante aprendizaje por refuerzo en entornos de búsqueda simulados, sin ajuste fino supervisado (SFT) ni destilación desde un modelo maestro. [4]

### ¿Cómo se comparó el entrenamiento simulado con el entrenamiento con búsqueda web en vivo en las pruebas de Ai2?

En la Figura 4(a) del informe técnico de Ai2 a las 200 actualizaciones en tres tareas, el entrenamiento simulado alcanzó una precisión media de 38,2 frente a 35,4 del entrenamiento en web en vivo, reduciendo el tiempo de espera de búsqueda 233 veces y los costos experimentales de búsqueda de 4.548 dólares a 17,52 dólares. [2]

### ¿Qué licencias se aplican a los pesos, el código y los conjuntos de datos de DR Tulu 2?

Los pesos del modelo DR-Tulu2-4B y el repositorio de GitHub están bajo licencia Apache 2.0, mientras que los tres conjuntos de datos publicados en Hugging Face (web, ciencia y finanzas) llevan la licencia ODC-By. [3][4][5][6][7]

## Frases citables

- Ai2 publicó DR Tulu 2 (DR-Tulu2-4B) y DR-Anything el 1 de diciembre de 2026, junto con código, un informe técnico y entornos de web, ciencia y finanzas. [1][2][3]
- DR-Tulu2-4B se postentrena directamente desde Qwen3.5-4B mediante aprendizaje por refuerzo sin SFT ni destilación, usando un contexto de 128K y hasta 150 llamadas a herramientas por despliegue. [4][1]
- Ai2 reportó resultados de vanguardia entre los agentes abiertos de investigación profunda comparados en 9 de 10 benchmarks y una ganancia media de 9,7 puntos sobre Tongyi DeepResearch. [1][2]
- En la comparación de la Figura 4(a) de Ai2 a las 200 actualizaciones en tres tareas, el entrenamiento simulado obtuvo 38,2 frente a 35,4 del entrenamiento en web en vivo, con búsqueda experimental 233x más rápida y 260x más barata. [2]
- Los pesos de DR-Tulu2-4B y el código en GitHub se publican bajo Apache 2.0, mientras que los conjuntos de datos web, científicos y financieros en Hugging Face están licenciados bajo ODC-By. [4][3][5][6][7]

## Cronología

- 2026-12-01: El Allen Institute for AI (Ai2) y colaboradores universitarios publican DR Tulu 2 (DR-Tulu2-4B), DR-Anything, informe técnico, código y pesos bajo Apache 2.0 y tres conjuntos de datos de búsqueda simulada bajo ODC-By. [1][2][3][4]

## Fuentes

1. Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments. Allen Institute for AI (Ai2). publicado 2026-12-01. https://allenai.org/blog/dr-tulu2 (consultado 2026-12-02; tier 3: official site)
2. DR Tulu 2: Scaling Simulated Environments for Deep Research Agents. Allen Institute for AI (Ai2). publicado 2026-12-01. https://allenai.org/papers/dr-tulu2 (consultado 2026-12-02; tier 3: official site)
3. allenai/dr-tulu2 Official Repository. GitHub (Allen Institute for AI). publicado 2026-12-01. https://github.com/allenai/dr-tulu2 (consultado 2026-12-02; tier 3: official site)
4. allenai/DR-Tulu2-4B Model Card. Hugging Face. publicado 2026-12-01. https://huggingface.co/allenai/DR-Tulu2-4B (consultado 2026-12-02; tier 3: official site)
5. allenai/dr-tulu2-web Dataset Card. Hugging Face. publicado 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-web (consultado 2026-12-02; tier 3: official site)
6. allenai/dr-tulu2-science Dataset Card. Hugging Face. publicado 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-science (consultado 2026-12-02; tier 3: official site)
7. allenai/dr-tulu2-finance Dataset Card. Hugging Face. publicado 2026-12-01. https://huggingface.co/datasets/allenai/dr-tulu2-finance (consultado 2026-12-02; tier 3: official site)

## Citar esta página

Mimirwiki. "DR Tulu 2." Versión b98642e1, 2026-12-02. https://mimirwiki.com/es/wiki/dr-tulu-2
