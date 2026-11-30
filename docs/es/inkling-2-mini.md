---
title: "Inkling 2 Mini"
subtitle: "Modelo de visión y lenguaje de Thinking Machines Lab con pesos abiertos y una arquitectura de mezcla de expertos en bucle, diseñado para la inferencia local en portátiles y estaciones de trabajo"
canonical_url: https://mimirwiki.com/es/wiki/inkling-2-mini
language: es
page_class: entity
revision_sha256: 612fa75306dad4869b2841db9dee7d80c5dafd537c17093f8a73fff7a8d3511e
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 11
alternates:
  md: https://mimirwiki.com/es/wiki/inkling-2-mini.md
  txt: https://mimirwiki.com/es/wiki/inkling-2-mini.txt
  json: https://mimirwiki.com/es/wiki/inkling-2-mini.json
  jsonld: https://mimirwiki.com/es/wiki/inkling-2-mini.jsonld
translations:
  en: https://mimirwiki.com/wiki/inkling-2-mini
  ko: https://mimirwiki.com/ko/wiki/inkling-2-mini
  ja: https://mimirwiki.com/ja/wiki/inkling-2-mini
  zh: https://mimirwiki.com/zh/wiki/inkling-2-mini
  de: https://mimirwiki.com/de/wiki/inkling-2-mini
  fr: https://mimirwiki.com/fr/wiki/inkling-2-mini
  pt: https://mimirwiki.com/pt/wiki/inkling-2-mini
  ru: https://mimirwiki.com/ru/wiki/inkling-2-mini
  it: https://mimirwiki.com/it/wiki/inkling-2-mini
  hi: https://mimirwiki.com/hi/wiki/inkling-2-mini
  ar: https://mimirwiki.com/ar/wiki/inkling-2-mini
---

# Inkling 2 Mini

> Publicado el 20 de noviembre de 2026 con licencia Apache 2.0, Inkling 2 Mini (`thinkingmachines/Inkling-2-Mini`) es un modelo de visión y lenguaje con MoE en bucle, 26 400 millones de parámetros, 3 400 millones de parámetros activos distintos, 5 400 millones de activaciones efectivas por token y un contexto de un millón de tokens. Se entrenó de forma nativa en NVFP4/MXFP8 y ocupa unos 20 GB. Obtuvo un 48,2 % en DeepSWE v1.1 y 20,1 puntos en AAv5. Las implementaciones de la comunidad incluyen TensorFold v3 de Mia's AI Lab para DGX Spark y una cuantización EXL3 de 10,10 GB a 2,5 bits por peso.

Inkling 2 Mini es un modelo de visión y lenguaje de pesos abiertos publicado el 20 de noviembre de 2026 por Thinking Machines Lab, empresa de investigación en inteligencia artificial dirigida por Mira Murati, exdirectora de tecnología de OpenAI. El modelo se basa en un Transformer de mezcla de expertos (MoE) en bucle con 24 capas y 26 400 millones de parámetros en total. Ejecuta las 12 capas centrales tres veces por token, lo que da lugar a 48 aplicaciones efectivas de capas y 5 400 millones de activaciones efectivas de pesos por token a partir de 3 400 millones de parámetros activos distintos. Se distribuye con licencia Apache 2.0 y puede ejecutarse localmente con unos 20 GB de memoria en precisión mixta (NVFP4/MXFP8).

**También conocido como:** Inkling 2 Mini, Thinking Machines Lab, Transformer en bucle, Mezcla de expertos, IA de pesos abiertos, LLM local

## Datos clave

- **Fecha de publicación y licencia:** 20 de noviembre de 2026. Apache 2.0, con una política de uso aceptable [1]
- **Arquitectura:** MoE en bucle de 24 capas, con 48 aplicaciones de capas y selección de 8 de 128 expertos SwiGLU [2]
- **Número de parámetros:** 26 400 millones en total, 3 400 millones de parámetros activos distintos y 5 400 millones de activaciones efectivas por token [1]
- **Precisión nativa y tamaño:** NVFP4 en las primeras 20 capas y MXFP8 en las últimas 4. Pesos guardados de unos 20 GB (17,5 GB en GGUF de 4 bits) [3]
- **Resultados destacados:** 48,2 % en DeepSWE v1.1, 79,2 % en SWE-bench Verified, 77,9 % en SWE-bench Pro v2 Hard y 20,1 puntos en AAv5 [1]

## Datos básicos

- **Desarrollador:** Thinking Machines Lab [1]
- **Fecha de publicación:** 20 de noviembre de 2026 [1]
- **Identificador del modelo:** thinkingmachines/Inkling-2-Mini [2]
- **Modelo complementario de investigación:** thinkingmachines/TML-d24-varloop-research (de 1 a 5 pasadas por el bucle) [2]
- **Arquitectura:** Transformer de mezcla dispersa de expertos en bucle (24 capas físicas y 48 aplicaciones lógicas de capas) [2]
- **Parámetros:** 26 400 millones en total, 3 400 millones de parámetros activos distintos y 5 400 millones de activaciones efectivas de pesos por token [1]
- **Ventana de contexto:** 1 000 000 de tokens [5]
- **Modalidades:** Entrada de texto e imágenes y salida de texto [5]
- **Precisión numérica:** NVFP4 nativa en las capas 0 a 19 y MXFP8 nativa en las capas 20 a 23 [1]
- **Requisitos de memoria:** Pesos nativos de unos 20 GB. Se recomiendan 32 GB de RAM o VRAM. GGUF de 4 bits requiere entre 17 y 18 GB [5]
- **Precios de la API oficial:** En Tinker, 0,15 USD por millón de tokens de entrada, 0,50 USD por millón de tokens de salida y 0,015 USD por millón de tokens con acierto de caché [4]
- **Licencia:** Apache 2.0, acompañada de una política de uso aceptable del modelo [5]

## Descripción general y arquitectura de mezcla de expertos en bucle

Thinking Machines Lab, empresa de investigación en inteligencia artificial con sede en San Francisco, fundada y dirigida por Mira Murati, exdirectora de tecnología de OpenAI, publicó Inkling 2 Mini el 20 de noviembre de 2026. Es un modelo de visión y lenguaje de pesos abiertos diseñado para ejecutarse localmente en portátiles y estaciones de trabajo de sobremesa, así como para su uso en agentes autónomos de programación.[1][3] Inkling 2 Mini deriva de la serie principal de escalado predictivo de Thinking Machines y se sitúa por debajo del modelo de mayor tamaño Inkling 2 Small. Se distribuye con licencia Apache 2.0, acompañada de una política de uso aceptable del modelo, y admite entradas multimodales de texto e imágenes en una ventana de contexto de un millón de tokens.[1][2][5]

Inkling 2 Mini incorpora un Transformer de mezcla de expertos (MoE) en bucle para reducir la dependencia de las transcripciones extensas de cadenas de pensamiento (CoT) y del aumento del número de parámetros.[1][2][3] El decodificador de texto almacena 24 capas físicas, con una dimensión oculta de 2 304 (la mitad de los 4 608 de Inkling 2 Small) y una dimensión intermedia de 1 152 por experto. En cada aplicación de una capa, dirige cada token a 8 de los 128 expertos SwiGLU, frente a 8 de 384 en Inkling 2 Small.[2] Las 24 capas físicas se organizan en cuatro bloques de seis capas que suman 48 aplicaciones lógicas de capas por token.[1][2]

- **Bloque inicial (capas 0 a 5)**. Se ejecuta una vez por token para proyectar los vectores de incrustación en representaciones internas.[1][2]
- **Bloques centrales en bucle (capas 6 a 17)**. Los dos bloques centrales de seis capas se ejecutan en tres pasadas consecutivas por token y comparten los mismos pesos almacenados (`6 + 3 * 12 + 6 = 48` aplicaciones de capas).[1][2] En estudios internos de escalado con 28 evaluaciones, repetir las 12 capas centrales superó a repetir las 12 capas finales en 27 tareas. En el paso de entrenamiento 2 000, la mejora de la pérdida equivalía a un factor de entre 1,51 y 1,91 en cómputo. El modelo de referencia sin bucle necesitó un 140 % más de cómputo de inferencia para igualar su pérdida en trazas de agentes de 512 000 tokens.[1][3]
- **Bloque final (capas 18 a 23)**. Se ejecuta una vez por token para decodificar la representación interna refinada.[1][2]

Cada bloque de seis capas consta de cinco capas de atención con ventana deslizante (con una ventana local de 1 024 tokens) y una capa de atención completa que incorpora convoluciones cortas dinámicas para claves y valores, 24 cabezas de consulta, 8 cabezas de clave y valor, logits de posición relativa aprendidos, un sumidero de atención aprendido y una compuerta de salida.[2] Las tres pasadas por las capas 6 a 17 reutilizan los mismos pesos, pero cada una de las 48 aplicaciones conserva su propia caché de claves y valores (KV) y su propio estado de convolución corta.[2] Para transmitir información entre iteraciones, Inkling 2 Mini emplea residuales de atención basados en la formulación publicada por Kimi Team en 2026. Cada pasada por el núcleo en bucle comienza con la salida del bloque inicial. La segunda y la tercera también prestan atención a dos bloques residuales de la pasada anterior, denominados «mensajes entre pasadas», mediante consultas aprendidas y cuatro controladores de compuerta de rango 64 que incorporan el mensaje previo a las entradas de consulta, clave, valor y MoE.[1][2]

En total, Inkling 2 Mini contiene 26 400 millones de parámetros físicos, activa 3 400 millones de parámetros distintos en una sola pasada (3 100 millones de pesos distintos por token de texto) y realiza 5 400 millones de activaciones efectivas de pesos por token a lo largo de las tres pasadas del bucle.[1][4][5]

## Poda de expertos, recuperación mediante destilación y entrenamiento nativo en NVFP4

Para comprimir una arquitectura de razonamiento de prestaciones avanzadas hasta unos 20 GB, de modo que cupiera en la memoria de un portátil de consumo, Thinking Machines modificó su proceso principal de entrenamiento con dos cambios: la poda de expertos durante el entrenamiento y el uso de precisión nativa de pocos bits.[1][3]

1. **Poda de dos tercios de los expertos y recuperación mediante destilación**. Thinking Machines partió de un conjunto de pesos más amplio de su línea principal, con 384 expertos por capa, y eliminó dos tercios para quedarse con 128 por capa.[1][2][3] La red podada se recuperó mediante destilación con un billón de tokens procedentes de un modelo interno Inkling de mayor tamaño. Después se aplicaron un ajuste fino supervisado (SFT) y aprendizaje por refuerzo (RL) con 2,2 billones de tokens.[3] 2. **Precisión nativa NVFP4 y MXFP8**. Thinking Machines entrenó y desplegó las primeras 20 capas físicas en NVFP4 de 4 bits y las cuatro capas finales en MXFP8 de 8 bits. Así evitó recurrir a la cuantización posterior al entrenamiento, que puede reducir la precisión en tareas de programación realizadas por agentes.[1][3] Como los pesos distribuidos conservan el formato numérico del entrenamiento, los pesos originales de precisión mixta requieren aproximadamente 20 GB de memoria y no sufren pérdidas por cuantización posterior al entrenamiento.[3][5] 3. **Esfuerzo de razonamiento configurable mediante un valor numérico**. La plantilla de conversación acepta el parámetro `reasoning_effort` como un nivel con nombre o como un número de coma flotante en el intervalo de `0.0` a `0.99`. El valor se incorpora a la entrada como mensaje del sistema. Los niveles son `none` (`0.0`), `minimal` (`0.1`), `low` (`0.2`), `medium` (`0.7`), `high` (`0.9`, valor predeterminado), `xhigh` (`0.99`) y `max` (`0.99`).[2] El razonamiento interno sigue activo, incluso con el ajuste mínimo.[5]

## Resultados en pruebas comparativas y eficiencia energética

Inkling 2 Mini ocupó el primer puesto en 32 de 48 pruebas estandarizadas que comparaban modelos de pesos abiertos de menos de 100 000 millones de parámetros e incluían el Qwen3.8-27B denso de Alibaba, Gemma 4 31B de Google DeepMind, Muse Glimmer de Meta y Nemotron 3.5 Super VL de NVIDIA, con 124 500 millones de parámetros.[1][2] En el Artificial Analysis Intelligence Index v5.0 (AAv5), Inkling 2 Mini obtuvo 20,1 puntos y empató con el modelo denso Qwen3.8-27B. Utilizó aproximadamente una quinta parte de los parámetros activos y 1/2,8 del cómputo total (parámetros activos multiplicados por tokens). El tiempo real por tarea fue aproximadamente una cuarta parte (9,0 minutos frente a 38,2) y el coste por tarea, aproximadamente una sexta parte (0,59 USD frente a 3,53 USD), según las tarifas oficiales de la API Tinker de Thinking Machines: 0,15 USD por millón de tokens de entrada, 0,50 USD por millón de tokens de salida y 0,015 USD por millón de tokens con acierto de caché.[1][3][4]

| Prueba | Categoría | Inkling 2 Mini (5 400 millones efectivos / 26 400 millones) | Qwen3.8-27B (27 000 millones, denso) | Gemma 4 31B (30 700 millones, denso) | Muse Glimmer (30 000 millones, denso) | Nemotron 3.5 Super VL (12 000 / 124 500 millones) |
| --- | --- | --- | --- | --- | --- | --- |
| AA Intelligence Index v5.0 | Inteligencia general | 20,1 (primer puesto compartido) | 20,1 (primer puesto compartido) | 4,4 | 6,3 | 13,6 |
| Vals Index v2.2 | Puntuación conjunta en tareas empresariales y de programación | 46,5 % | - | - | - | 29,8 % |
| DeepSWE v1.1 | Ingeniería de software mediante agentes | 48,2 % | 42,2 % | 0,3 % | 4,4 % | 24,7 % |
| SWE-bench Pro v2 (Hard) | Ingeniería de software de alta dificultad (51 tareas) | 77,9 % | 73,8 % | 14,2 % | 44,3 % | 44,1 % |
| SWE-bench Verified | Ingeniería de software únicamente con Bash | 79,2 % | 77,8 % | 46,1 % | 76,0 % | 71,1 % |
| FrontierCode v2.0 | Integración de solicitudes de cambios (PR) en proyectos de código abierto | 15,1 % | 14,9 % | 0,0 % | 1,5 % | 6,1 % |
| Terminal Bench v4.0 | Ejecución de tareas en terminal mediante agentes | 5,6 % (primer puesto compartido) | 5,6 % (primer puesto compartido) | 0,0 % | 0,5 % | 0,0 % |
| BrowseComp | Navegación web mediante agentes (con compactación del contexto) | 79,0 % | 61,6 % | 37,0 % | 63,9 % | 78,9 % |
| DeepSearchQA | Respuesta a preguntas mediante búsqueda en profundidad | 85,3 % | 79,7 % | 61,7 % | 74,6 % | 77,7 % |
| MCP Atlas Public | Uso de herramientas mediante el Protocolo de Contexto del Modelo (MCP) | 82,7 % | 77,3 % | 54,2 % | 75,5 % | 67,7 % |
| OmniDocBench v1.6 | Comprensión visual de documentos | 92,8 % | 91,5 % | 82,5 % | 90,4 % | 77,9 % |
| LongBench v2 | Razonamiento con contextos largos | 66,9 % | 52,3 % | 52,9 % | 33,1 % | 62,1 % |
| AA-Omniscience v1.1 | Exactitud factual a partir de los parámetros y ausencia de alucinaciones | -8,6 (63,4 %) | -6,4 (71,4 %) | -48,5 (14,5 %) | -32,2 (16,4 %) | -2,9 (69,5 %) |

En pruebas de eficiencia energética realizadas por investigadores de Hazy Research Lab y Scaling Intelligence Lab de la Universidad de Stanford con la metodología Intelligence per Watt en un NVIDIA DGX Spark (128 GB), Inkling 2 Mini obtuvo 0,703 unidades de inteligencia por julio al ejecutarse en MXFP8 con un esfuerzo de razonamiento bajo. Superó a Qwen3.6-35B-A3B (0,430 en NVFP4), Gemma-4-26B-A4B (0,159 en NVFP4) y Qwen3.5-27B (0,036 en INT4).[1][3]

El bucle aumenta el cómputo secuencial de razonamiento por token y mantiene fijo el número de parámetros almacenados. Por ello, la capacidad de recuperar información factual a partir de los parámetros sigue limitada por sus 26 400 millones de pesos. En AA-Omniscience v1.1, Inkling 2 Mini obtiene -8,6 puntos, con un 63,4 % de respuestas sin alucinaciones, y queda por detrás de modelos más densos cuando se desactivan las herramientas de búsqueda.[1][3] También queda por detrás de Qwen3.8-27B al seguir restricciones en conversaciones de varios turnos (50,0 % en MultiChallenge y 33,4 % en ComplexConstraints v1.1) y puede incurrir en bucles de razonamiento repetitivos durante sesiones prolongadas de depuración.[1][5]

## Capacidad de supervisar la cadena de pensamiento e investigación con un número variable de pasadas

Una cuestión central de seguridad de la IA en torno a los Transformers en bucle es si las pasadas recurrentes en el espacio latente dificultan la supervisión de la cadena de pensamiento (CoT) al permitir que el modelo razone sin plasmar ese razonamiento en texto.[1][3] Para facilitar el estudio sistemático de la supervisión, Thinking Machines publicó un modelo complementario de investigación con un número variable de pasadas, `thinkingmachines/TML-d24-varloop-research`. Lo entrenó para ejecutar entre 1 y 5 pasadas por las 12 capas centrales, configurables durante la inferencia mediante `text_config={"loop_num_passes": N}`, y se asoció con National Deep Inference Fabric (NDIF) y Goodfire para realizar estudios de interpretabilidad mecanicista.[1][2][3]

Thinking Machines obtuvo los siguientes resultados en sus experimentos de supervisión del modelo con un número variable de pasadas.[1][3]

- **Ampliación del horizonte de razonamiento latente sin CoT visible**. Al impedir que el modelo generara tokens visibles de cadena de pensamiento, el horizonte temporal efectivo de las tareas pasó de 16 segundos con una pasada a 37 segundos con tres pasadas, más del doble. La precisión en tareas de razonamiento secuencial siguió mejorando hasta las diez pasadas, el doble de la profundidad máxima utilizada durante el entrenamiento.[1][3]
- **Compresión y legibilidad de la CoT**. Al aumentar el número de pasadas por el bucle, las transcripciones visibles de la cadena de pensamiento se acortaron más de un 50 %. Tanto los supervisores humanos como los automatizados observaron que las trazas restantes seguían siendo legibles y fieles al razonamiento.[1][3]
- **Evaluaciones de sabotaje y conductas indebidas**. Añadir pasadas recurrentes al bucle no produjo una tendencia al alza del sabotaje encubierto por parte de agentes en la prueba de control LinuxArena.[1][3] En evaluaciones internas de seguridad, Inkling 2 Mini registró tasas de conducta indebida general (9,8 %), conducta indebida encubierta (8,3 %) y acciones destructivas (10,2 %) inferiores a las de Gemma 4 31B, Muse Glimmer, Qwen3.8-27B y Nemotron 3.5 Super VL. Obtuvo un 89,5 % en FORTRESS (adversarial) y un 97,8 % en StrongREJECT.[1]

## Despliegue local, requisitos de hardware y ecosistema de ejecución

Desde su lanzamiento, Inkling 2 Mini contó con soporte de inferencia en entornos locales y en la nube, entre ellos la plataforma Tinker de Thinking Machines, `transformers` de Hugging Face (`AutoModelForMultimodalLM`), `llama.cpp` y Llama App, LM Studio, Unsloth Desktop, MLX en Apple Silicon, Ollama, EXO y SGLang para GPU de centros de datos. También se ofreció un modelo auxiliar DSpark para decodificación especulativa.[1][2][3][5][6] Thinking Machines demostró que el modelo podía funcionar completamente sin conexión y en modo avión en un MacBook Pro con un Apple M5 Pro y 48 GB de memoria unificada. En ese equipo, creó en minutos un simulador de vuelo 3D jugable y dio funcionamiento simultáneo a 20 habitantes de IA autónomos y persistentes en la simulación de la localidad «Thinkyville».[1][3]

| Cuantización o formato | Tamaño aproximado del archivo | RAM o VRAM mínima | Observaciones y compatibilidad |
| --- | --- | --- | --- |
| Precisión mixta original (NVFP4 + MXFP8) | ~20,0 GB | Se recomiendan 32 GB | Precisión nativa del entrenamiento, indicada para Mac con Apple Silicon y al menos 32 GB de memoria o GPU con al menos 32 GB de VRAM |
| GGUF de 8 bits (`UD-Q8_K_XL` / `Q8_0`) | ~24,0 GB | 24 GB | Equivalente sin pérdidas a la precisión completa para llama.cpp y Unsloth |
| GGUF de 4 bits (`UD-Q4_K_XL` / `IQ4_NL`) | 17,5 a 17,6 GB | 17 a 18 GB | Cuantización GGUF recomendada para uso local. Requiere unos 18 GB de memoria del sistema |
| GGUF dinámico de 3, 2 o 1 bit | 9,0 a 15,0 GB | 9 a 15 GB | Versiones GGUF de Unsloth Dynamic 3.0 para portátiles de consumo con 16 GB |
| Proyector de visión (`mmproj-F16.gguf`) | +639 MB | +0,7 GB | Proyector adicional necesario para introducir imágenes y documentos en GGUF |

Para ejecutar GGUF localmente en `llama.cpp` o Unsloth, se recomiendan los parámetros de muestreo `temperature = 1.0`, `top_p = 1.0`, `top_k = 0` y `min_p = 0.0`, con una compilación compatible con la disposición de capas en bucle y los factores de escala NVFP4 por experto, como `ggml-org/Inkling-2-Mini-GGUF` o `unsloth/Inkling-2-Mini-GGUF`.[2][6]

## Despliegues comunitarios de Inkling 2 Mini: TensorFold v3 para DGX Spark y EXL3 de 10,10 GB

Tras la publicación oficial de **Inkling 2 Mini**, desarrolladores independientes difundieron configuraciones optimizadas para servir el modelo localmente y versiones derivadas con pesos comprimidos. Estos trabajos ilustran cómo difieren los pesos originales, el tamaño del archivo en disco, el consumo de memoria durante la ejecución y la tasa de procesamiento en un equipo determinado.[7][8][9][11]

- **NVIDIA DGX Spark con el motor Zig de TensorFold (Mia's AI Lab, configuración v3, 29 de noviembre de 2026)**. Está diseñada para un solo NVIDIA DGX Spark (GB10, 128 GB de memoria unificada) y utiliza el motor Zig/CUDA de TensorFold con 49 parches, caché KV en FP8, procesamiento visual nativo en CUDA y el modelo auxiliar `Inkling-2-Mini-DFlash2` de Inco AI para decodificación especulativa. Admite 8 flujos simultáneos de 262 144 tokens.[7][8][10] En las pruebas de prosa `sparkDash` de su autor (temperatura de 0,7, razonamiento activado y `top_k` de 20), la configuración alcanzó **72,5 tokens/s** con un flujo y **229,9 tokens/s** en total con 8 flujos (30,5 tokens/s por flujo). También alcanzó **5 624,8 tokens/s** en el procesamiento inicial de una entrada de 32 000 tokens con los pesos derivados `Inkling-2-Mini-Derisked` en local. Según el autor, los pesos originales predeterminados alcanzan unos **69 tokens/s** con un flujo y los mismos ajustes.[7][8]
- **Cuantización derivada EXL3 de 10,10 GB (`grant-ai/Inkling-2-Mini-EXL3`, actualizada el 29 de noviembre de 2026)**. Comprime los expertos del MoE de 26 400 millones de parámetros en EXL3 a `2.49 bpw` (bits por peso). El paquete completo, de **10,10 GB (9,41 GiB)**, incluye pesos densos y de visión en Block-FP8 y un modelo auxiliar DFlash2 en NVFP4.[9][11] En las pruebas del autor con un **M5 Ultra de Apple Silicon (64 núcleos)** y el razonamiento activado, la versión alcanzó, con un solo flujo, **259,8 tokens/s** en código, **156,5 tokens/s** en prosa y **182,7 tokens/s** en el conjunto de las pruebas. Con 8 flujos, alcanzó **556,3 tokens/s** en el conjunto de las pruebas.[9]

El tamaño en disco de los pesos comprimidos y el consumo máximo de memoria en ejecución son medidas distintas. Este último incluye las cachés KV y las activaciones, que aumentan con la longitud del contexto y el número de flujos simultáneos.[7][11] Al **30 de noviembre de 2026**, seguían sin confirmarse las reproducciones independientes y controladas con entradas y hardware idénticos, las mediciones del consumo máximo de memoria en ejecución y las comparaciones amplias de calidad en tareas posteriores para estas versiones derivadas.[8][9]

## Preguntas frecuentes

### ¿Cómo funciona la arquitectura Transformer en bucle de Inkling 2 Mini?

Inkling 2 Mini divide el decodificador en cuatro bloques de seis capas. Por cada token, el primer bloque (capas 0 a 5) se ejecuta una vez, los dos bloques centrales (capas 6 a 17) se ejecutan tres veces en bucle con los mismos pesos almacenados y el bloque final (capas 18 a 23) se ejecuta una vez. Los mensajes residuales de atención regulados por compuertas transmiten información intermedia entre iteraciones. El resultado son 48 aplicaciones de capas y 5 400 millones de activaciones efectivas de pesos por token, con solo 24 capas almacenadas, 26 400 millones de parámetros en total y 3 400 millones de parámetros activos distintos. [2]

### ¿Qué hardware se necesita para ejecutar Inkling 2 Mini localmente?

Los pesos originales de precisión mixta, entrenados de forma nativa en NVFP4 de 4 bits y MXFP8 de 8 bits, ocupan unos 20 GB. Thinking Machines Lab recomienda al menos 32 GB de memoria unificada en Mac con Apple Silicon o 32 GB de VRAM en una GPU. Con cuantizaciones GGUF de 4 bits, como UD-Q4_K_XL o IQ4_NL, de unos 17,5 a 17,6 GB, el modelo puede ejecutarse en equipos con entre 16 y 18 GB de RAM mediante LM Studio, llama.cpp o Unsloth Desktop. El formato GGUF de 8 bits sin pérdidas requiere 24 GB. [5]

### ¿Cómo se compara Inkling 2 Mini con Qwen3.8-27B?

Inkling 2 Mini empata con el modelo denso Qwen3.8-27B de Alibaba con 20,1 puntos en el Artificial Analysis Intelligence Index v5.0 y lo supera en pruebas de programación y búsqueda mediante agentes, como DeepSWE v1.1 (48,2 % frente a 42,2 %), SWE-bench Verified (79,2 % frente a 77,8 %) y BrowseComp (79,0 % frente a 61,6 %). Como activa 5 400 millones de parámetros efectivos por token frente a los 27 000 millones del modelo denso de Qwen, emplea aproximadamente 1/2,8 del cómputo, completa las tareas del índice en alrededor de una cuarta parte del tiempo (9,0 frente a 38,2 minutos) y su coste por tarea es de aproximadamente una sexta parte (0,59 frente a 3,53 USD). Qwen3.8-27B obtiene mejores resultados al recuperar información factual a partir de sus parámetros sin herramientas (AA-Omniscience) y al seguir instrucciones con varias restricciones en conversaciones. [4]

### ¿Qué es el modelo TML-d24-varloop-research publicado junto con Inkling 2 Mini?

TML-d24-varloop-research es un modelo de investigación de pesos abiertos que comparte la arquitectura MoE de 24 capas de Inkling 2 Mini. Se entrenó para admitir un número variable de pasadas por las 12 capas centrales, de 1 a 5, y se probó con hasta 10 mediante el parámetro de configuración `loop_num_passes`. Thinking Machines Lab lo publicó para que los investigadores de seguridad e interpretabilidad pudieran medir cómo las pasadas recurrentes en el espacio latente afectan a la longitud y la capacidad de supervisión de la cadena de pensamiento, así como a la profundidad del razonamiento. [2]

### ¿En qué se diferencian la configuración TensorFold v3 para DGX Spark y la versión EXL3 de 10,10 GB de los pesos originales de Inkling 2 Mini?

Los pesos originales en NVFP4/MXFP8 ocupan aproximadamente 20 GB. La configuración v3 de Mia's AI Lab sirve Inkling 2 Mini en un único NVIDIA DGX Spark de 128 GB con el motor Zig de TensorFold y DFlash2 para decodificación especulativa. En sus pruebas de prosa, registró 72,5 tokens/s con un flujo y 229,9 tokens/s con ocho flujos. La versión EXL3 de grant-ai comprime el modelo y el modelo auxiliar incluido hasta 10,10 GB en disco. El tamaño en disco y el consumo máximo de memoria en ejecución son medidas distintas. [7][8][9][11]

## Frases citables

- Thinking Machines Lab publicó Inkling 2 Mini el 20 de noviembre de 2026 con licencia Apache 2.0. Es un modelo de visión y lenguaje con mezcla de expertos en bucle, 26 400 millones de parámetros y una ventana de contexto de un millón de tokens. [1][2][5]
- Las 24 capas físicas del decodificador de Inkling 2 Mini se aplican 48 veces por token. Las capas 0 a 5 se ejecutan una vez, las capas 6 a 17 se ejecutan tres veces en bucle con pesos compartidos y mensajes residuales de atención entre pasadas, y las capas 18 a 23 se ejecutan una vez. Esto supone 3 400 millones de parámetros activos distintos y 5 400 millones de activaciones efectivas de pesos por token. [1][2][5]
- Para comprimir el modelo hasta unos 20 GB, se podaron dos tercios de los expertos, de 384 a 128 por capa, se recuperó el rendimiento mediante destilación con un billón de tokens procedentes de un modelo Inkling de mayor tamaño y se aplicó aprendizaje por refuerzo con 2,2 billones de tokens. Las primeras 20 capas se entrenaron de forma nativa en NVFP4 y las últimas 4 en MXFP8. [1][2][3]
- En las evaluaciones estandarizadas, Inkling 2 Mini supera a todos los modelos de pesos abiertos de menos de 100 000 millones de parámetros en DeepSWE v1.1 (48,2 %), SWE-bench Pro v2 Hard (77,9 %), SWE-bench Verified (79,2 %), BrowseComp (79,0 %), DeepSearchQA (85,3 %) y OmniDocBench v1.6 (92,8 %). Empata con Qwen3.8-27B con 20,1 puntos en el Artificial Analysis Intelligence Index v5.0. [1][3][4]
- En la evaluación Intelligence per Watt de la Universidad de Stanford en un NVIDIA DGX Spark, Inkling 2 Mini obtuvo 0,703 unidades de inteligencia por julio y superó a Qwen3.6-35B-A3B (0,430), Gemma-4-26B-A4B (0,159) y Qwen3.5-27B (0,036). [1][3]
- En los experimentos con el modelo complementario de bucle variable (TML-d24-varloop-research), pasar de una a tres iteraciones amplió el horizonte de razonamiento sin cadena de pensamiento visible de 16 a 37 segundos. La cadena de pensamiento se mantuvo legible y no se observó un aumento del sabotaje por parte de agentes. [1][2][3]
- Entre los despliegues comunitarios comunicados el 29 de noviembre de 2026 figuran la configuración v3 de TensorFold para DGX Spark de Mia's AI Lab (72,5 tokens/s con un flujo y 229,9 tokens/s con ocho flujos en pruebas de prosa con los pesos Derisked, y unos 69 tokens/s con los pesos originales) y la versión EXL3 de grant-ai, de 10,10 GB a 2,5 bits por peso, probada en un M5 Ultra. [7][8][9]

## Cronología

- 2018: Dehghani y colaboradores publican Universal Transformers, que establece los conceptos fundamentales de las capas recurrentes de Transformer con pesos compartidos que cita Thinking Machines Lab. [1]
- 2026-11-20: Thinking Machines Lab publica Inkling 2 Mini y los pesos complementarios de TML-d24-varloop-research con licencia Apache 2.0 y compatibilidad desde el primer día con Transformers, llama.cpp, MLX, SGLang, LM Studio y Unsloth. [1]
- 2026-11-21: Análisis comparativos independientes confirman que Inkling 2 Mini se sitúa en la frontera de Pareto del Artificial Analysis Intelligence Index v5.0 con una puntuación de 20,1. [3]
- 2026-11-29: Mia's AI Lab publica la configuración v3 de TensorFold para DGX Spark y grant-ai actualiza su versión derivada de Inkling 2 Mini en formato EXL3, de 10,10 GB a 2,5 bits por peso. [8][9]

## Fuentes

1. Introducing Inkling 2 Mini - Thinking Machines Lab. Thinking Machines Lab. publicado 2026-11-20. https://thinkingmachines.ai/news/inkling-2-mini/ (consultado 2026-11-30; tier 3: official site)
2. Welcome Inkling 2 Mini, Cutting-edge Performance for your Local Setup. Hugging Face. publicado 2026-11-20. https://huggingface.co/blog/inkling2mini (consultado 2026-11-30; tier 3: official site)
3. thinkingmachines/Inkling-2-Mini - Hugging Face Model Card. Thinking Machines Lab (Hugging Face). publicado 2026-11-20. https://huggingface.co/thinkingmachines/Inkling-2-Mini (consultado 2026-11-30; tier 3: official site)
4. Thinking Machines has released Inkling 2 Mini, an open weights looped transformer. Artificial Analysis. publicado 2026-11-20. https://artificialanalysis.ai/articles/inkling-2-mini (consultado 2026-11-30; tier 2: academic or news)
5. Inkling 2 Mini - LM Studio Model Directory. Element Labs (LM Studio). https://lmstudio.ai/models/inkling-2-mini (consultado 2026-11-30; tier 3: official site)
6. Inkling 2 Mini - Run Locally Guide | Unsloth Documentation. Unsloth. https://unsloth.ai/docs/models/inkling-2-mini (consultado 2026-11-30; tier 3: official site)
7. Inkling 2 Mini on one DGX Spark with TensorFold's Zig engine. Mia's AI Lab. https://mia-ai.net/models/Inkling-2-Mini-DGX-Spark-TensorFold (consultado 2026-11-30; tier 2: academic or news)
8. MiaAI-Lab/Inkling-2-Mini-DGX-Spark-TensorFold (Recipe v3 Performance). GitHub (MiaAI-Lab). publicado 2026-11-29. https://github.com/MiaAI-Lab/Inkling-2-Mini-DGX-Spark-TensorFold#performance (consultado 2026-11-30; tier 2: academic or news)
9. grant-ai/Inkling-2-Mini-EXL3 - Hugging Face. grant-ai (Hugging Face). publicado 2026-11-29. https://huggingface.co/grant-ai/Inkling-2-Mini-EXL3 (consultado 2026-11-30; tier 2: academic or news)
10. DGX Spark User Guide. NVIDIA. https://docs.nvidia.com/dgx/dgx-spark/ (consultado 2026-11-30; tier 3: official site)
11. Quantization concepts - Transformers Documentation. Hugging Face. https://huggingface.co/docs/transformers/en/quantization/concept_guide (consultado 2026-11-30; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Inkling 2 Mini." Versión 612fa753, 2026-11-30. https://mimirwiki.com/es/wiki/inkling-2-mini
