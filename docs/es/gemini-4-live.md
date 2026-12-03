---
title: "Gemini 4 Live"
subtitle: "Modelo de IA de voz y multimodal en tiempo real de Google DeepMind"
canonical_url: https://mimirwiki.com/es/wiki/gemini-4-live
language: es
page_class: entity
revision_sha256: 9659445ba79107fe8a7816ce3c3a3079a899e75b12102556d8311516d82fdead
date_modified: 2026-12-03
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/gemini-4-live.md
  txt: https://mimirwiki.com/es/wiki/gemini-4-live.txt
  json: https://mimirwiki.com/es/wiki/gemini-4-live.json
  jsonld: https://mimirwiki.com/es/wiki/gemini-4-live.jsonld
translations:
  en: https://mimirwiki.com/wiki/gemini-4-live
  ko: https://mimirwiki.com/ko/wiki/gemini-4-live
  ja: https://mimirwiki.com/ja/wiki/gemini-4-live
  zh: https://mimirwiki.com/zh/wiki/gemini-4-live
  de: https://mimirwiki.com/de/wiki/gemini-4-live
  fr: https://mimirwiki.com/fr/wiki/gemini-4-live
  pt: https://mimirwiki.com/pt/wiki/gemini-4-live
  ru: https://mimirwiki.com/ru/wiki/gemini-4-live
  it: https://mimirwiki.com/it/wiki/gemini-4-live
  hi: https://mimirwiki.com/hi/wiki/gemini-4-live
  ar: https://mimirwiki.com/ar/wiki/gemini-4-live
---

# Gemini 4 Live

> Gemini 4 Live es un modelo de IA conversacional multimodal y de voz en tiempo real de Google DeepMind, lanzado el 2 de diciembre de 2026 junto con el modelo independiente Gemini 4 Live Translate. Google informa de un tiempo de 0,39 segundos hasta el inicio del audio, niveles de razonamiento ajustables, análisis proactivo de vídeo y más de 2.000 voces predefinidas. Su distribución abarca Google AI Studio, la API de Gemini Live, la aplicación Gemini, Search Live y Antigravity.

Gemini 4 Live es un modelo de inteligencia artificial multimodal para conversaciones de voz en tiempo real, anunciado por Google y Google DeepMind el 2 de diciembre de 2026 como parte de la familia Gemini 4 Audio. Presentado junto con Gemini 4 Live Translate, un modelo independiente de traducción de voz a voz, Gemini 4 Live procesa audio, imágenes, vídeo y texto en continuo para generar respuestas habladas con baja latencia. Google informó de que Gemini 4 Live reduce el tiempo hasta el inicio de la respuesta de audio a 0,39 segundos, una mejora de más del triple en velocidad respecto de Gemini 3.8 Live, e incorpora niveles de razonamiento ajustables, vídeo proactivo y más de 2.000 voces predefinidas para desarrolladores. Ambos modelos incorporan marcas de agua imperceptibles de SynthID en el audio generado y se están desplegando en productos de consumo y en versiones preliminares de API para desarrolladores.

**También conocido como:** Gemini 4 Audio, Gemini 4 Live Translate, gemini-4-live

## Datos clave

- **Fecha de anuncio:** 2026-12-02 [1]
- **Tiempo hasta el inicio del audio:** 0,39 segundos (prueba de referencia de Google) (al 2026-12-03) [1]
- **Ventana de contexto:** Hasta 128.000 tokens de entrada y 64.000 de salida (al 2026-12-03) [2]
- **Puntuación en Tau Voice v2:** 79,6 % con el nivel de razonamiento alto (frente al 65,1 % anterior) (al 2026-12-03) [1]
- **Voces predefinidas para desarrolladores:** Más de 2.000 voces (al 2026-12-03) [1]

## Datos básicos

- **Desarrollador:** Google DeepMind [2]
- **Familia de modelos:** Gemini 4 Audio (Live y Live Translate) [2]
- **Modelos de base:** Gemini 3 Pro con funciones adicionales de Gemini 4 Hydrogen [2]
- **Modalidades de entrada en tiempo real:** Audio, imágenes, vídeo y texto [2]
- **Modalidades de salida:** Audio y texto (audio con marca de agua de SynthID) (al 2026-12-03) [1]
- **Transporte de la API:** WebSocket con estado (WSS), audio PCM a 16 kHz de entrada y 24 kHz de salida [3]
- **Fecha de corte del conocimiento:** Enero de 2025 [2]
- **Modelo asociado:** Gemini 4 Live Translate (más de 70 idiomas, entrada solo de audio) [2]
- **Distribución:** Aplicación Gemini, Search Live, Antigravity, AI Studio y API de Gemini Live (al 2026-12-03) [2]

## Descripción general y arquitectura de Gemini 4 Live

Gemini 4 Live es el modelo de audio conversacional en tiempo real de Google DeepMind dentro de la gama [Google Gemini](https://mimirwiki.com/es/wiki/google-gemini). Comparte con el modelo de traducción Gemini 4 Live Translate una ficha técnica común denominada **Gemini 4 Audio**.[1][2] Gemini 4 Live se anunció el 2 de diciembre de 2026 y sucede a Gemini 3.8 Live, mientras que Gemini 4 Live Translate sucede a Gemini 3.5 Live Translate.[1]

Según la ficha técnica de Google DeepMind, los modelos Gemini 4 Audio se basan principalmente en Gemini 3 Pro, incorporan funciones adicionales de Gemini 4 Hydrogen y tienen una fecha de corte del conocimiento en enero de 2025.[2] Gemini 4 Live admite audio, imágenes, vídeo y texto en una ventana de contexto de hasta 128.000 tokens y genera audio y texto con un límite de 64.000 tokens de salida.[2] En la API de Gemini Live, las sesiones se ejecutan mediante una conexión WebSocket con estado (`WSS`) que admite audio PCM sin procesar de 16 bits en orden de bytes de menor a mayor peso a 16 kHz, imágenes JPEG a una frecuencia máxima de un fotograma por segundo y texto. La conexión devuelve audio PCM sin procesar de 16 bits en el mismo orden de bytes a 24 kHz.[3]

## Latencia, razonamiento, voces y vídeo proactivo en Gemini 4 Live

Gemini 4 Live está diseñado para reducir la demora inicial de las respuestas durante las conversaciones de voz. En su anuncio del 2 de diciembre de 2026, Google informó de que Gemini 4 Live reduce el tiempo hasta el inicio del audio a 0,39 segundos, frente a más de un segundo en Gemini 3.8 Live.[1] En la evaluación de Google, los 0,39 segundos miden únicamente la espera hasta que el modelo empieza a hablar. La cifra no representa el tiempo hasta que termina la respuesta ni garantiza una latencia de extremo a extremo en cualquier red o dispositivo.[1][5]

Los desarrolladores pueden ajustar el nivel de razonamiento de Gemini 4 Live para agilizar los turnos sencillos de la conversación y aplicar un razonamiento más profundo a las solicitudes de varios pasos.[1][7] Cuando necesita ejecutar herramientas en segundo plano, el modelo puede responder de inmediato a su interlocutor y mantener la conversación mientras completa esas operaciones en paralelo.[1] Con el nivel de razonamiento alto, Google informó de una puntuación del 79,6 % en la prueba Tau Voice v2, frente al 65,1 % de Gemini 3.8 Live.[1]

Para personalizar la voz, Google añadió más de 2.000 voces expresivas predefinidas para Gemini 4 Live y Gemini 4 Live Translate en Google AI Studio y en la API de Gemini Live. También incorporó en la aplicación Gemini voces con acentos locales para Estados Unidos, Reino Unido, India, Indonesia, Corea del Sur y Brasil.[1][7] La replicación de voces personalizadas en Gemini 4 Live está disponible para los proyectos de nivel 3 de la API de Gemini, con verificación del consentimiento verbal y medidas de seguridad.[1]

Gemini 4 Live también incorpora el **vídeo proactivo**, que puede activarse mediante un interruptor en Google AI Studio y está disponible en versión preliminar en la API de Gemini Live.[1] Esta función permite a un agente supervisar la transmisión en directo de una cámara o una pantalla y hablar al detectar un cambio visual pertinente, sin esperar una solicitud del usuario.[1][7] Google indicó que Aira, un servicio de interpretación visual, estaba probando un prototipo de vídeo proactivo para describir el entorno y los objetos que entran en el encuadre de la cámara a personas ciegas o con baja visión.[1][7] En las pruebas de vídeo proactivo evaluadas por Google DeepMind (OmniInteract y los subconjuntos WEB y EGO, que representan el 82,7 % de los turnos de ProactiveVideoQA), Google informó de que el modelo obtuvo puntuaciones entre las más altas de los sistemas capaces de procesar transmisiones en continuo.[1][5]

## Comparación entre Gemini 4 Live y Gemini 4 Live Translate

Gemini 4 Live y Gemini 4 Live Translate comparten la infraestructura de la API de Gemini Live y la ficha técnica de Gemini 4 Audio, y cumplen funciones distintas.[2][4] La documentación para desarrolladores define un agente en tiempo real (Live Agent) basado en `gemini-4-live` como un asistente multimodal que conversa por turnos, permite que el usuario intervenga mientras el modelo habla y admite llamadas a funciones y el uso de la Búsqueda de Google. Por su parte, `gemini-4-live-translate` funciona como un intérprete de flujo continuo, admite únicamente audio como entrada y carece de llamadas a herramientas.[4]

| Aspecto | Gemini 4 Live (`gemini-4-live`) | Gemini 4 Live Translate (`gemini-4-live-translate`) |
| --- | --- | --- |
| Función principal | Asistente conversacional multimodal | Intérprete de voz a voz en tiempo real |
| Modo de interacción | Por turnos, con posibilidad de intervenir e interrumpir al modelo | Flujo continuo, sin esperar turnos |
| Modalidades de entrada | Audio, imágenes, vídeo y texto (hasta 128.000 tokens) | Solo audio (hasta 128.000 tokens) |
| Uso de herramientas | Llamadas a funciones, Búsqueda de Google e instrucciones del sistema | Solo traducción (con instrucciones del sistema y sin herramientas) |
| Cobertura lingüística | 70 idiomas compatibles | Más de 70 idiomas |

Google informó de que Gemini 4 Live Translate reduce la espera hasta el inicio de la traducción (Start Offset) de más de tres segundos a menos de dos e incorpora reducción automática del eco al reproducir audio mediante altavoces y dispositivos vestibles.[1][7] En su informe de evaluación, Google DeepMind comparó Gemini 4 Live Translate con Gemini 3.5 Live Translate, OpenAI GPT Realtime Translate, OpenAI GPT Live 1 y Qwen 3.8 LiveTranslate. La evaluación abarcó 1.500 segmentos de voz y 12 pares de idiomas de FLORAS, ACL 60/60 y MCIF, y utilizó AutoMQM, UTMOSv2, las métricas de similitud y consistencia de WavLM, Start Offset y S2S ASR-StreamYAAL.[6]

## Distribución, seguridad y alcance actual de Gemini 4 Live

El despliegue de Gemini 4 Live comenzó el 2 de diciembre de 2026, con lanzamientos en productos de consumo y, por separado, versiones preliminares de la API para desarrolladores.[1][2] Al 3 de diciembre de 2026, Gemini 4 Live está disponible en la aplicación Gemini y en [Google Antigravity](https://mimirwiki.com/es/wiki/google-antigravity-cli) (en la aplicación de escritorio y en el modo de voz de la interfaz de línea de comandos). Su despliegue está en curso en Search Live, con respuestas visuales en pantalla en tiempo real, y puede probarse en versión preliminar en Google AI Studio y en la API de Gemini Live.[1][2] Gemini 4 Live Translate se está desplegando en la aplicación del Traductor de Google para Android e iOS, en Google Meet para los suscriptores de Google AI que cumplan los requisitos, en Google AI Studio y en la API de Gemini Live.[1][2] Está previsto que ambos modelos se incorporen a las gafas inteligentes de Google, cuyo lanzamiento está programado para el 10 de diciembre de 2026, con disponibilidad inicial de Live Translate en Estados Unidos y Corea del Sur. También está prevista su incorporación a Gemini para empresas a través de la API.[1][7] Las integraciones de telefonía en tiempo real y transmisión en continuo incluyen LiveKit, Agora y Stream.[1][3]

Todo el audio que generan Gemini 4 Live y Gemini 4 Live Translate lleva una marca de agua imperceptible de SynthID para detectar voz generada por IA.[1][7] La evaluación de Gemini 4 Audio conforme al marco de seguridad de vanguardia de Google DeepMind (Frontier Safety Framework) se basó en las evaluaciones de Gemini 3.7 Flash y Gemini 4 Hydrogen. Como ninguno de ellos alcanzó los niveles de capacidad bajo seguimiento o críticos (T/CCL), Google concluyó que es poco probable que Gemini 4 Audio alcance alguno de esos niveles.[2] Al 3 de diciembre de 2026, quedan por confirmar las fechas de disponibilidad general de la API y de las modalidades empresariales, la precisión en condiciones reales para cada idioma y las mediciones independientes de latencia realizadas por terceros.[1][2]

## Preguntas frecuentes

### ¿Cuál es la diferencia entre Gemini 4 Live y Gemini 4 Live Translate?

Gemini 4 Live es un asistente conversacional multimodal que interactúa por turnos, admite audio, vídeo, imágenes y texto, y puede llamar a herramientas. Gemini 4 Live Translate es un intérprete independiente de voz a voz que funciona en flujo continuo, admite únicamente audio como entrada y abarca más de 70 idiomas sin realizar llamadas a herramientas. [2][4]

### ¿Qué mide la cifra de latencia de 0,39 segundos que Google comunica para Gemini 4 Live?

Los 0,39 segundos comunicados por Google corresponden al tiempo que tarda el modelo en empezar a hablar en la prueba comparativa de Google con Gemini 3.8 Live. La medición se limita a esa espera inicial y no indica cuánto tarda en completarse la respuesta ni garantiza la misma latencia en todas las redes y dispositivos. [1][5]

### ¿Qué es el vídeo proactivo en Gemini 4 Live?

El vídeo proactivo es una función para desarrolladores que se activa mediante un interruptor en Google AI Studio y está disponible en versión preliminar en la API de Gemini Live. Permite a Gemini 4 Live supervisar la imagen en directo de una cámara o una pantalla y hablar cuando detecta cambios visuales pertinentes, sin esperar una solicitud. [1][7]

### ¿Dónde pueden acceder a Gemini 4 Live los desarrolladores y los usuarios en diciembre de 2026?

Gemini 4 Live está disponible en la aplicación Gemini y en Antigravity, se está desplegando en Search Live y puede probarse en versión preliminar mediante Google AI Studio y la API de Gemini Live. Google ha anunciado que el acceso mediante la API de Gemini para empresas y la compatibilidad con las gafas inteligentes, cuyo lanzamiento está previsto para el 10 de diciembre de 2026, estarán disponibles próximamente. [1][2]

### ¿El audio de Gemini 4 Live lleva marca de agua?

Sí. Google afirma que todo el audio generado por Gemini 4 Live y Gemini 4 Live Translate incorpora una marca de agua imperceptible de SynthID que permite detectar voz generada por IA. [1][7]

## Frases citables

- Google y Google DeepMind anunciaron Gemini 4 Live y Gemini 4 Live Translate el 2 de diciembre de 2026 en el marco de la ficha técnica común Gemini 4 Audio. [1][2]
- Google informó de que Gemini 4 Live reduce el tiempo hasta el inicio del audio a 0,39 segundos y empieza a responder más de tres veces más rápido que Gemini 3.8 Live. [1]
- Gemini 4 Live admite audio, imágenes, vídeo y texto, con una ventana de contexto de hasta 128.000 tokens, salidas de hasta 64.000 tokens y una fecha de corte del conocimiento en enero de 2025. [2]
- Con el nivel de razonamiento alto, Google informó de una puntuación del 79,6 % para Gemini 4 Live en Tau Voice v2, frente al 65,1 % de Gemini 3.8 Live. [1]
- Gemini 4 Live Translate procesa flujos continuos exclusivamente de audio en más de 70 idiomas y, según Google, reduce la espera hasta el inicio de la traducción de más de tres segundos a menos de dos. [1][4]
- Todo el audio generado por Gemini 4 Live y Gemini 4 Live Translate lleva una marca de agua imperceptible de SynthID. [1][7]

## Cronología

- 2025-01: Fecha de corte del conocimiento indicada en la ficha técnica de Gemini 4 Audio. [2]
- 2026-12-02: Google y Google DeepMind anuncian Gemini 4 Live y Gemini 4 Live Translate, publican la ficha técnica de Gemini 4 Audio y los informes de evaluación, e inician el despliegue en productos y en versiones preliminares de la API. [1][2][5][6]
- 2026-12-10: Fecha prevista para el lanzamiento de las gafas inteligentes de Google con Gemini 4 Live y Gemini 4 Live Translate integrados. [1][7]

## Fuentes

1. Introducing Gemini 4 Live and Gemini 4 Live Translate. Google. publicado 2026-12-02. https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/ (consultado 2026-12-03; tier 3: official site)
2. Gemini 4 Audio - Model Card - Google DeepMind. Google DeepMind. publicado 2026-12-02. https://deepmind.google/models/model-cards/gemini-4-audio/ (consultado 2026-12-03; tier 3: official site)
3. Gemini Live API overview - Google AI Studio. Google. https://aistudio.google.com/docs/live-api.md (consultado 2026-12-03; tier 3: official site)
4. Live translation with Gemini Live API - Google AI Studio. Google. https://aistudio.google.com/docs/live-api/live-translate.md (consultado 2026-12-03; tier 3: official site)
5. Gemini 4 Audio (Live) Model Evaluation. Google DeepMind. publicado 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-model-evaluation.pdf (consultado 2026-12-03; tier 3: official site)
6. Gemini 4 Audio (Live Translate) Model Evaluation. Google DeepMind. publicado 2026-12-02. https://storage.googleapis.com/deepmind-media/gemini/gemini-4-live-translate-model-evaluation.pdf (consultado 2026-12-03; tier 3: official site)
7. Google says its new Gemini 4 voice model is faster, and can speak before you do. The Verge. publicado 2026-12-02. https://www.theverge.com/tech/1048977/google-gemini-4-live-launch (consultado 2026-12-03; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Gemini 4 Live." Versión 9659445b, 2026-12-03. https://mimirwiki.com/es/wiki/gemini-4-live
