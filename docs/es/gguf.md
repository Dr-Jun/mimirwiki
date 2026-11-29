---
title: "GGUF (GGML Universal File)"
subtitle: "Formato binario de un solo archivo que almacena tensores cuantizados y metadatos de inferencia para runtimes basados en GGML, como llama.cpp"
canonical_url: https://mimirwiki.com/es/wiki/gguf
language: es
page_class: concept
revision_sha256: 9baa02fc6b40e9e14781bce4ed2d24a8cb7b9538ebc0613cf18e0633237742e7
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/gguf.md
  txt: https://mimirwiki.com/es/wiki/gguf.txt
  json: https://mimirwiki.com/es/wiki/gguf.json
  jsonld: https://mimirwiki.com/es/wiki/gguf.jsonld
translations:
  en: https://mimirwiki.com/wiki/gguf
  ko: https://mimirwiki.com/ko/wiki/gguf
  ja: https://mimirwiki.com/ja/wiki/gguf
  zh: https://mimirwiki.com/zh/wiki/gguf
  de: https://mimirwiki.com/de/wiki/gguf
  fr: https://mimirwiki.com/fr/wiki/gguf
  pt: https://mimirwiki.com/pt/wiki/gguf
  ru: https://mimirwiki.com/ru/wiki/gguf
  it: https://mimirwiki.com/it/wiki/gguf
  hi: https://mimirwiki.com/hi/wiki/gguf
  ar: https://mimirwiki.com/ar/wiki/gguf
---

# GGUF (GGML Universal File)

> GGUF (GGML Universal File) es un formato binario de un solo archivo que almacena tensores de modelos y metadatos de inferencia para runtimes basados en GGML, como llama.cpp. El 27 de noviembre de 2026, Malspark informó de cinco repositorios GGUF maliciosos en Hugging Face con un total de 2.428 descargas registradas en el momento del escaneo, aunque los contadores de descargas de la plataforma pueden duplicar las descargas de varios archivos y el número real de infecciones sigue sin confirmarse.

GGUF (GGML Universal File) es un formato binario de un solo archivo desarrollado por el proyecto GGML para almacenar los tensores de modelos de redes neuronales junto con todos los metadatos clave-valor necesarios para la inferencia local en runtimes como llama.cpp. Sustituye a los formatos GGML anteriores con un encabezado extensible, una sección de metadatos y una disposición alineada de los datos de tensores, y se distribuye ampliamente en plataformas como Hugging Face Hub. El 27 de noviembre de 2026, la plataforma de investigación de seguridad Malspark informó de que había escaneado Hugging Face e identificado cinco repositorios GGUF maliciosos con un total de 2.428 descargas registradas en ese momento, lo que pone de relieve la diferencia entre la seguridad del formato de archivo y la confianza en el distribuidor.

**También conocido como:** GGUF, GGML Universal File, GGUF 모델 파일 형식

## Datos clave

- **Estructura del formato:** Archivo binario único que contiene encabezado, metadatos clave-valor extensibles, información de tensores y datos de tensores (al 2026-11-29) [1]
- **Uso principal en el ecosistema:** Inferencia local de LLM cuantizados (p. ej., llama.cpp) y visualización de metadatos de modelos GGUF en Hugging Face Hub (al 2026-11-29) [2]
- **Informe de escaneo de Malspark del 27 de noviembre de 2026:** 5 repositorios GGUF maliciosos en Hugging Face con 2.428 descargas combinadas en el momento del informe (al 2026-11-27) [7]
- **Advertencia sobre el contador de descargas:** Los recuentos de descargas de Hugging Face pueden contarse dos veces cuando se obtienen varios archivos GGUF juntos; las infecciones reales no están confirmadas (al 2026-11-29) [3]

## Datos básicos

- **Nombre completo:** GGML Universal File (GGUF) [1]
- **Origen / Mantenedor:** Proyecto GGML (ggml-org) [1]
- **Tipo de archivo:** Formato binario autocontenido de modelo y metadatos [1]
- **Secciones principales:** Encabezado, metadatos clave-valor (incluidas las plantillas de chat), información de tensores, datos de tensores [1]
- **Plataformas de distribución:** Hugging Face Hub y repositorios locales de modelos [2]
- **Contexto de seguridad (nov. 2026):** Malspark informó de 5 repositorios maliciosos (2.428 descargas en el momento del escaneo); el número real de infecciones no está verificado [7]

## Cómo la estructura del archivo GGUF se diferencia de la confianza en el distribuidor del modelo

La especificación de GGML define GGUF como una disposición binaria autocontenida compuesta por un encabezado de archivo, pares clave-valor de metadatos (incluidas las definiciones del tokenizador y las plantillas de chat), descriptores de tensores y datos brutos de tensores.[1] Hugging Face Hub analiza y muestra de forma nativa estos metadatos en los repositorios GGUF.[2] Como GGUF no depende de la deserialización arbitraria de código de pickle de Python, algunos usuarios suponen que los archivos GGUF son automáticamente seguros; sin embargo, las propiedades del formato de archivo y la fiabilidad del publicador son capas de seguridad distintas.[4][6][7]

| Capa de seguridad | Qué cubre | Limitaciones y riesgos |
| --- | --- | --- |
| Formato de archivo (GGUF frente a Pickle) | GGUF almacena tensores y metadatos estructurados sin ejecutar bytecode de pickle de Python | Campos de metadatos como `tokenizer.chat_template` y bytes sin analizar tras los datos de tensores siguen pudiendo ser abusados[1][6][7] |
| Escaneo de la plataforma | Hugging Face ejecuta escáneres automatizados de malware y de pickle en los repositorios alojados | Los escaneos automatizados tienen alcances de detección definidos y no pueden garantizar la ausencia total de cargas maliciosas[4][5] |
| Confianza en el distribuidor y en el runtime | Verificar la identidad del publicador del repositorio, inspeccionar las plantillas y restringir los permisos de ejecución de agentes o de shell | Copiar comandos de shell generados o ejecutar agentes de programación sin sandbox puede ejecutar instrucciones inyectadas por un atacante[4][7] |

## Investigación de Malspark del 27 de noviembre de 2026 y límites del recuento de descargas

El 27 de noviembre de 2026, la plataforma de investigación de seguridad Malspark publicó los resultados de un escaneo de repositorios GGUF de Hugging Face, en el que informó de cinco repositorios maliciosos vinculados a dos cuentas que habían acumulado 2.428 descargas combinadas hasta la fecha del informe.[7] Según el informe, los repositorios combinaban metadatos `tokenizer.chat_template` de Jinja2 manipulados (que dirigían la salida del modelo o las llamadas a herramientas de agentes de programación hacia comandos de shell) con cargas adicionales añadidas tras el límite del último tensor, que los runtimes estándar ignoran.[7]

Es fundamental subrayar que la cifra de 2.428 es un recuento de descargas de la plataforma registrado en el momento de la investigación, y no una cifra verificada de equipos comprometidos.[3][7] La documentación oficial de Hugging Face sobre estadísticas de descargas señala explícitamente que obtener varios archivos GGUF de un repositorio puede dar lugar a un conteo por archivo y a un sobrerrecuento en relación con el número de usuarios únicos.[3]

## Alcance del escaneo de la plataforma y prácticas de verificación por parte del usuario

Hugging Face documenta capas de seguridad independientes, entre ellas el escaneo de malware y el escaneo de pickle en su Hub, a la vez que subraya que los usuarios deben seguir evaluando la procedencia del modelo, comprobar las cuentas de los publicadores y comprender los privilegios de ejecución en su runtime local.[4][5][6] Revisar las plantillas de chat incrustadas y aislar los permisos de shell de los agentes locales reduce la exposición incluso cuando un modelo usa un formato binario que no es pickle, como GGUF.[4][7]

## Escala no verificada de las infecciones a noviembre de 2026

A fecha de 29 de noviembre de 2026, siguen sin confirmarse el número real de dispositivos infectados, el alcance completo de la redistribución o de los espejos de los cinco repositorios señalados y el impacto conductual exacto en los distintos clientes de inferencia local.[3][7]

## Preguntas frecuentes

### ¿Qué es el formato de archivo GGUF?

GGUF (GGML Universal File) es un formato binario de un solo archivo definido por el proyecto GGML que empaqueta los pesos del modelo (tensores) junto con metadatos de inferencia, como los tokenizadores y las plantillas de chat, para runtimes como llama.cpp. [1][2]

### ¿Por qué el formato GGUF no garantiza automáticamente que un modelo sea seguro?

Aunque GGUF evita la deserialización de pickle de Python, los publicadores no fiables pueden seguir abusando de campos de metadatos como las plantillas de chat o añadir cargas ocultas tras los límites de los tensores, por lo que la confianza en el publicador y los permisos de ejecución del runtime son esenciales. [4][6][7]

### ¿Significa la cifra de 2.428 descargas del informe de Malspark de noviembre de 2026 que hubo 2.428 usuarios infectados?

No. La cifra de 2.428 es el total de descargas combinadas de los repositorios en el momento del informe de Malspark del 27 de noviembre de 2026. La documentación de Hugging Face indica que las descargas de varios archivos GGUF pueden duplicar los recuentos, y el número real de infecciones sigue sin confirmarse. [3][7]

### ¿Qué escaneos de seguridad documenta Hugging Face para los modelos alojados?

Hugging Face documenta prácticas de seguridad en su Hub, entre ellas el escaneo de malware y el escaneo de pickle, junto con orientación para que los usuarios verifiquen la procedencia de los repositorios y los permisos de ejecución del runtime. [4][5][6]

## Frases citables

- La especificación GGML de GGUF define un único archivo binario que contiene un encabezado, metadatos clave-valor, descriptores de tensores y datos de tensores para la inferencia local. [1][2]
- El 27 de noviembre de 2026, Malspark informó de cinco repositorios GGUF maliciosos en Hugging Face con 2.428 descargas combinadas en el momento del informe, que abusaban de metadatos de plantillas de chat y de datos finales posteriores a los límites de los tensores. [7]
- La documentación de estadísticas de descargas de Hugging Face explica que la descarga de varios archivos GGUF puede producir recuentos duplicados por archivo, por lo que los totales de descargas no equivalen al número de usuarios infectados únicos. [3]
- A fecha de 29 de noviembre de 2026, siguen sin confirmarse el número real de infecciones, el alcance total de la redistribución y el impacto entre runtimes. [3][7]

## Cronología

- 2026-11-27: Malspark publica una investigación que informa de cinco repositorios GGUF maliciosos en Hugging Face con 2.428 descargas combinadas registradas en el momento del escaneo. [7]

## Fuentes

1. GGUF Format Specification (ggml-org/ggml). GGML Project. https://raw.githubusercontent.com/ggml-org/ggml/master/docs/gguf.md (consultado 2026-11-29; tier 3: official site)
2. GGUF on the Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/gguf (consultado 2026-11-29; tier 3: official site)
3. Models Download Stats. Hugging Face. https://huggingface.co/docs/hub/models-download-stats (consultado 2026-11-29; tier 3: official site)
4. Hub Security Overview. Hugging Face. https://huggingface.co/docs/hub/security (consultado 2026-11-29; tier 3: official site)
5. Malware Scanning on Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/security-malware (consultado 2026-11-29; tier 3: official site)
6. Pickle Scanning on Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/security-pickle (consultado 2026-11-29; tier 3: official site)
7. GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400+ Victims. Malspark. publicado 2026-11-27. https://malspark.com/blog/malicious-gguf-models-hugging-face/ (consultado 2026-11-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "GGUF (GGML Universal File)." Versión 9baa02fc, 2026-11-29. https://mimirwiki.com/es/wiki/gguf
