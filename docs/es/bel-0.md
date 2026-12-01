---
title: "Bel-0"
subtitle: "Versión preliminar de investigación de Belfort Labs que ejecuta Llama 3.1 8B Instruct de Meta sobre entradas cifradas mediante cifrado totalmente homomórfico"
canonical_url: https://mimirwiki.com/es/wiki/bel-0
language: es
page_class: entity
revision_sha256: 5eb542f6ef503a3bf8c28963882d86d3356e8b23fdb6709bf7dfc9b7f2185247
date_modified: 2026-12-01
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/es/wiki/bel-0.md
  txt: https://mimirwiki.com/es/wiki/bel-0.txt
  json: https://mimirwiki.com/es/wiki/bel-0.json
  jsonld: https://mimirwiki.com/es/wiki/bel-0.jsonld
translations:
  en: https://mimirwiki.com/wiki/bel-0
  ko: https://mimirwiki.com/ko/wiki/bel-0
  ja: https://mimirwiki.com/ja/wiki/bel-0
  zh: https://mimirwiki.com/zh/wiki/bel-0
  de: https://mimirwiki.com/de/wiki/bel-0
  fr: https://mimirwiki.com/fr/wiki/bel-0
  pt: https://mimirwiki.com/pt/wiki/bel-0
  ru: https://mimirwiki.com/ru/wiki/bel-0
  it: https://mimirwiki.com/it/wiki/bel-0
  hi: https://mimirwiki.com/hi/wiki/bel-0
  ar: https://mimirwiki.com/ar/wiki/bel-0
---

# Bel-0

> Bel-0 es una versión preliminar de investigación presentada por Belfort Labs el 30 de noviembre de 2026. Ejecuta Llama 3.1 8B Instruct de Meta sobre entradas cifradas mediante cifrado totalmente homomórfico (FHE) con 128 bits de seguridad. Con ocho GPU NVIDIA B200, Belfort registró 4,8 segundos hasta el primer token y una velocidad de decodificación de 1,7 tokens por segundo. Admite hasta 128 tokens de entrada y 513 en total, usa una clave secreta compartida, se destina solo a datos de prueba y carece de una prueba de ejecución correcta.

Bel-0 es una versión preliminar pública de investigación que Belfort Labs presentó el 30 de noviembre de 2026. Ejecuta el modelo de lenguaje de gran tamaño Llama 3.1 8B Instruct de Meta directamente sobre instrucciones cifradas mediante cifrado totalmente homomórfico (FHE). El cliente cifra la instrucción antes de enviarla, el servidor ejecuta la inferencia del transformer sobre los datos cifrados sin acceder a la instrucción, las activaciones ni la respuesta, y el cliente descifra los tokens recibidos. La versión preliminar pública usa una sola clave secreta compartida por todos los usuarios y solo procesa una solicitud a la vez, con un máximo de 128 tokens de entrada y 513 tokens en total. Por ello, Belfort indica que está destinada exclusivamente a datos de prueba.

**También conocido como:** Belfort Bel-0, Bel-Zero

## Datos clave

- **Desarrollador y lanzamiento:** Belfort Labs (versión preliminar pública de investigación, 30 de noviembre de 2026) [1]
- **Modelo de lenguaje base:** Llama 3.1 8B Instruct de Meta (lanzado el 23 de julio de 2024) [2]
- **Esquema de cifrado:** Cifrado totalmente homomórfico (FHE) con 128 bits de seguridad [4]
- **Velocidad publicada (ocho B200):** 4,8 s hasta el primer token y 1,7 tokens/s durante la decodificación, según las mediciones de Belfort (al 2026-11-30) [4]
- **Límites de tokens de la versión preliminar:** Una solicitud a la vez, con un máximo de 128 tokens de entrada y 513 en total. Clave compartida. (al 2026-11-30) [5]

## Datos básicos

- **Desarrollador:** Belfort Labs [1]
- **Fecha de lanzamiento:** 30 de noviembre de 2026 (versión preliminar de investigación) [1]
- **Modelo base:** Llama 3.1 8B Instruct de Meta [7]
- **Criptografía:** Cifrado totalmente homomórfico (FHE, 128 bits de seguridad) [4]
- **Hardware de prueba:** Ocho GPU NVIDIA B200 [4]
- **Esquema de claves (versión preliminar):** Una sola clave secreta compartida, solo para datos de prueba, con unos 45 GB de claves de evaluación por clave secreta [5]

## Arquitectura de inferencia cifrada de Bel-0 mediante FHE

Bel-0 aplica al modelo Llama 3.1 8B Instruct de Meta el cifrado totalmente homomórfico (FHE), una familia de técnicas criptográficas que estudia el proyecto Privacy-Enhancing Cryptography del NIST y que permite realizar cálculos directamente sobre datos cifrados sin descifrarlos.[2][6][7] En la arquitectura cliente-servidor de Bel-0 (figura 6 del informe técnico de Belfort), el cliente cifra la instrucción localmente. El servidor realiza el procesamiento inicial (prefill) del transformer y genera tokens sobre los datos cifrados, sin acceder a la instrucción en claro, las activaciones intermedias ni la salida. El cliente descifra la respuesta final.[2][3]

Belfort señala que, aunque el FHE protege la confidencialidad de los datos frente al servidor en la nube, este sigue teniendo acceso a metadatos habituales, como los tiempos de las solicitudes, la dirección de red y el tamaño de los datos enviados. Los usuarios también deben confiar en el software cliente, que tiene acceso a la clave y a los datos en claro antes del cifrado.[5]

## Rendimiento, precisión y supuestos de coste de Bel-0 según su desarrollador

En las mediciones que Belfort Labs realizó en el servidor con **ocho GPU NVIDIA B200** y un **nivel de seguridad de 128 bits**, Bel-0 produjo el primer token cifrado en **4,8 segundos** (prefill) y generó los siguientes a **1,7 tokens por segundo** (unos 590 ms por token, o alrededor de un minuto para una respuesta de 100 tokens).[4] Estas cifras corresponden específicamente a la configuración con ocho GPU B200 y se expresan en tokens, no en palabras.[4]

Belfort informó de que los resultados de la inferencia cifrada de Bel-0 coincidieron estrechamente con los de Llama 3.1 8B en claro. El siguiente token seleccionado fue distinto en el 0,028 % de los casos evaluados (con diferencias en los logits de como máximo 0,015).[4] Para la comparación de costes (figura 9), Belfort estimó hasta **2800 tokens por dólar** en una configuración multiusuario proyectada, en la que varios usuarios compartirían una sola GPU B200. Esta configuración estaba prevista para el lanzamiento en producción de 2027, mientras que la versión preliminar atiende una solicitud a la vez.[4][5]

## Limitaciones y alcance de la seguridad de la versión preliminar pública de Bel-0

La documentación de Belfort Labs sobre las limitaciones y la cobertura de WIRED del 30 de noviembre de 2026 destacan cuatro restricciones estrictas de la versión preliminar pública de Bel-0:[5][8] - **Una solicitud a la vez y límites de tokens**: La versión preliminar procesa una sola solicitud a la vez, limita las instrucciones a **128 tokens** y el contexto combinado de entrada y salida a **513 tokens** (por el aumento del uso de memoria de la GPU a medida que crece la caché KV cifrada), y no conserva el historial de conversación.[5] - **Clave secreta compartida**: Todos los usuarios de la versión preliminar pública comparten una sola clave secreta, cuya semilla de generación se publica en el apéndice, para evitar almacenar unos 45 GB de claves de evaluación por usuario. Cualquiera que obtenga datos cifrados de la versión preliminar puede descifrarlos, por lo que esta solo es adecuada para datos de prueba no sensibles.[5] - **Confidencialidad sin prueba de ejecución**: Bel-0 protege la confidencialidad de los datos. El servidor no puede leer la instrucción ni la salida, pero la versión preliminar no ofrece verificación criptográfica de que haya ejecutado correctamente el cálculo solicitado.[5]

## Alcance y detalles sin confirmar de Bel-0

Las mediciones técnicas y las limitaciones de la versión preliminar descritas en este artículo sobre Bel-0 se basan en la publicación del blog y el informe de investigación de Belfort Labs del 30 de noviembre de 2026, la página del proyecto de FHE del NIST, la ficha del modelo Llama 3.1 8B Instruct de Meta y la cobertura de WIRED, verificada el 1 de diciembre de 2026.[1][2][3][4][5][6][7][8] Siguen sin confirmación independiente los despliegues multiusuario con claves individuales, la reproducción de las mediciones de rendimiento por terceros, los precios comerciales y las fechas de lanzamiento, la compatibilidad con conversaciones de varios turnos y contexto largo, y la afirmación de Belfort de que se trata del primer modelo de lenguaje de gran tamaño cifrado de extremo a extremo.[4][5]

## Preguntas frecuentes

### ¿Qué es Bel-0 y qué modelo base ejecuta?

Bel-0 es una versión preliminar pública de investigación que Belfort Labs presentó el 30 de noviembre de 2026. Ejecuta el modelo Llama 3.1 8B Instruct de Meta directamente sobre instrucciones cifradas mediante cifrado totalmente homomórfico (FHE) con 128 bits de seguridad. [1][2][4]

### ¿Se pueden introducir datos personales o empresariales sensibles en la versión preliminar pública de Bel-0?

No. Belfort indica expresamente que todos los usuarios de la versión preliminar pública comparten una sola clave secreta cuya semilla es pública. Cualquiera que obtenga los datos cifrados puede descifrarlos. La versión preliminar está destinada exclusivamente a datos de prueba. [2][5]

### ¿Qué velocidad alcanzó Bel-0 en las pruebas publicadas por Belfort?

Con ocho GPU NVIDIA B200 y 128 bits de seguridad, Belfort midió 4,8 segundos hasta el primer token y una velocidad de decodificación de 1,7 tokens por segundo (alrededor de un minuto para 100 tokens). La selección del siguiente token difirió de la de Llama 3.1 8B en claro en el 0,028 % de los casos. [4]

### ¿Bel-0 demuestra que el servidor ejecutó el modelo tal como se solicitó?

No. Belfort distingue entre confidencialidad y verificabilidad. Aunque el servidor no puede leer la instrucción ni la salida, la versión preliminar actual no ofrece una prueba criptográfica de que el servidor haya realizado exactamente el cálculo solicitado. [5]

## Frases citables

- El 30 de noviembre de 2026, Belfort Labs lanzó Bel-0, una versión preliminar de investigación que ejecuta Llama 3.1 8B Instruct de Meta sobre entradas cifradas mediante cifrado totalmente homomórfico (FHE) con 128 bits de seguridad. [1][2][4]
- Con ocho GPU NVIDIA B200, Belfort midió en Bel-0 un tiempo de 4,8 segundos hasta el primer token y una velocidad de decodificación de 1,7 tokens por segundo. [4]
- La versión preliminar pública de Bel-0 procesa una solicitud a la vez, limita las instrucciones a 128 tokens y el contexto total a 513 tokens, y no conserva el historial de conversación. [5]
- Todos los usuarios de la versión preliminar pública de Bel-0 comparten una sola clave secreta, con lo que se ahorran unos 45 GB de claves de evaluación por usuario. La versión preliminar está destinada exclusivamente a datos de prueba y no demuestra que el cálculo se ejecute correctamente. [5]

## Cronología

- 2024-07-23: Meta lanza Llama 3.1 8B Instruct, que posteriormente se utiliza como modelo base de Bel-0. [7]
- 2026-11-30: Belfort Labs lanza la versión preliminar pública de investigación de Bel-0, un modelo de lenguaje de gran tamaño que opera sobre datos cifrados mediante FHE, y publica sus resultados de rendimiento y sus limitaciones. [1][4][5][8]

## Fuentes

1. Bel-0 never sees your prompt. It still knows the answer.. Belfort Labs. publicado 2026-11-30. https://belfortlabs.com/blog/bel-0 (consultado 2026-12-01; tier 3: official site)
2. Introduction and key takeaways - Introducing Bel-0. Belfort Labs. publicado 2026-11-30. https://bel.belfortlabs.com/about/introduction (consultado 2026-12-01; tier 3: official site)
3. How Bel-0 works - Introducing Bel-0. Belfort Labs. publicado 2026-11-30. https://bel.belfortlabs.com/about/how-bel-0-works (consultado 2026-12-01; tier 3: official site)
4. Results: what Bel-0 achieves today - Introducing Bel-0. Belfort Labs. publicado 2026-11-30. https://bel.belfortlabs.com/about/results (consultado 2026-12-01; tier 3: official site)
5. Current limitations: where Bel-0 falls short today - Introducing Bel-0. Belfort Labs. publicado 2026-11-30. https://bel.belfortlabs.com/about/limitations (consultado 2026-12-01; tier 3: official site)
6. Privacy-Enhancing Cryptography: Fully Homomorphic Encryption (FHE). National Institute of Standards and Technology (NIST). https://csrc.nist.gov/Projects/pec/fhe (consultado 2026-12-01; tier 1: government or public registry)
7. meta-llama/Llama-3.1-8B-Instruct Model Card. Meta (Hugging Face). publicado 2024-07-23. https://huggingface.co/meta-llama/Llama-3.1-8B-Instruct (consultado 2026-12-01; tier 3: official site)
8. An Actual End-to-End Encrypted AI Chatbot Has Arrived - Sort Of. WIRED. publicado 2026-11-30. https://www.wired.com/story/bel-zero-end-to-end-encrypted-llm-research-preview/ (consultado 2026-12-01; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Bel-0." Versión 5eb542f6, 2026-12-01. https://mimirwiki.com/es/wiki/bel-0
