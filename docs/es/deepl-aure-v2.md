---
title: "DeepL Aure v2"
subtitle: "Modelo de traducción de voz a voz en tiempo real y de extremo a extremo en el que se basa DeepL Voice para los seis idiomas disponibles en el lanzamiento"
canonical_url: https://mimirwiki.com/es/wiki/deepl-aure-v2
language: es
page_class: entity
revision_sha256: a245a1d2ad8016c1f00b199a435c8f71fecf1ba2999d7e65ebc0c4aba9015e78
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/deepl-aure-v2.md
  txt: https://mimirwiki.com/es/wiki/deepl-aure-v2.txt
  json: https://mimirwiki.com/es/wiki/deepl-aure-v2.json
  jsonld: https://mimirwiki.com/es/wiki/deepl-aure-v2.jsonld
translations:
  en: https://mimirwiki.com/wiki/deepl-aure-v2
  ko: https://mimirwiki.com/ko/wiki/deepl-aure-v2
  ja: https://mimirwiki.com/ja/wiki/deepl-aure-v2
  zh: https://mimirwiki.com/zh/wiki/deepl-aure-v2
  de: https://mimirwiki.com/de/wiki/deepl-aure-v2
  fr: https://mimirwiki.com/fr/wiki/deepl-aure-v2
  pt: https://mimirwiki.com/pt/wiki/deepl-aure-v2
  ru: https://mimirwiki.com/ru/wiki/deepl-aure-v2
  it: https://mimirwiki.com/it/wiki/deepl-aure-v2
  hi: https://mimirwiki.com/hi/wiki/deepl-aure-v2
  ar: https://mimirwiki.com/ar/wiki/deepl-aure-v2
---

# DeepL Aure v2

> Aure v2 sustituye las tres etapas tradicionales de transcripción, traducción de texto y síntesis de voz por un único modelo de traducción directa de voz a voz. El modelo se entrenó mediante aprendizaje por refuerzo para decidir cuándo dispone de suficiente contexto para empezar a hablar. Se lanzó el 26 de noviembre de 2026 en inglés, alemán, francés, español, japonés y coreano, y se activa automáticamente en DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations y la API de DeepL Voice.

DeepL Aure v2 es un modelo de traducción de voz a voz en tiempo real y de extremo a extremo que DeepL presentó el 26 de noviembre de 2026 en su Unmute Summit de Tokio para incorporarlo a los productos de DeepL Voice y a la API de voz de DeepL.

**También conocido como:** Aure v2, DeepL Voice Aure v2

## Datos clave

- **Fecha de lanzamiento:** 26 de noviembre de 2026 (Unmute Summit, Tokio) (al 2026-11-30) [1]
- **Idiomas disponibles en el lanzamiento (Aure v2):** 6 idiomas: inglés, alemán, francés, español, japonés y coreano, tanto de entrada como de salida (al 2026-11-30) [1]
- **Arquitectura:** Modelo de voz a voz de extremo a extremo en una sola etapa, optimizado mediante aprendizaje por refuerzo (al 2026-11-30) [1]
- **Retraso en la evaluación interna:** Retraso mediano un 50 % menor que el de Aure (3,3 segundos de retraso mediano por palabra en la prueba de DeepL de noviembre de 2026) (al 2026-11-30) [3]

## Datos básicos

- **Desarrollador:** DeepL SE (fundada en 2017, con Jarek Kutylowski como director ejecutivo y Sebastian Enderlein como director de tecnología) [1]
- **Fecha de lanzamiento:** 26 de noviembre de 2026 (tras el lanzamiento de Aure v1 el 11 de noviembre de 2026) [1]
- **Tipo de modelo:** Modelo de traducción de voz a voz en tiempo real y de extremo a extremo [1]
- **Idiomas compatibles con Aure v2:** Inglés, alemán, francés, español, japonés y coreano (requiere seleccionar explícitamente el idioma de entrada) [3]
- **Productos compatibles:** DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations y la API de DeepL Voice [1]
- **Seguridad empresarial:** ISO 27001, SOC 2 Tipo II y Reglamento General de Protección de Datos (RGPD). Los datos de la sesión se procesan temporalmente en memoria y no se utilizan para entrenar modelos. [1]

## Arquitectura de extremo a extremo y optimización del inicio de la traducción en DeepL Aure v2

DeepL presentó **DeepL Aure v2** el **26 de noviembre de 2026** en la primera edición de su Unmute Summit, celebrada en Tokio. El modelo se basa en **Aure**, el modelo de voz original que DeepL presentó el **11 de noviembre de 2026** [1][2]. La primera versión de Aure se centraba en adaptar continuamente la voz traducida al tono, la emoción, el énfasis y el ritmo de la persona que habla, en lugar de utilizar una muestra fija de su voz. Aure v2 sustituye la cadena convencional de tres etapas (transcripción de voz a texto, traducción de texto y síntesis de texto a voz) por una única arquitectura de **traducción de voz a voz de extremo a extremo** [1][2].

La traducción simultánea exige determinar cuándo se dispone de suficiente contexto gramatical, especialmente en idiomas como el alemán y el japonés, en los que el verbo puede aparecer al final de la oración. Por ello, DeepL entrenó Aure v2 mediante **aprendizaje por refuerzo**, premiando las traducciones que son precisas y empiezan con poco retraso [1]. Según DeepL, esto permite que Aure v2 conserve la identidad y la expresividad de la voz y reduzca en un **50 %** el retraso mediano de traducción respecto a Aure [1][3].

## Idiomas de lanzamiento de DeepL Aure v2 y cobertura lingüística de DeepL Voice

DeepL distingue la cobertura lingüística de **Aure v2**, **Aure (v1)** y la plataforma **DeepL Voice** en su conjunto [3][4]: - **Aure v2 (6 idiomas en el lanzamiento)**: Admite **inglés, alemán, francés, español, japonés y coreano** [1][3]. Tanto el idioma hablado de entrada como el idioma en el que se escucha la traducción deben estar entre esos seis. Es necesario seleccionar explícitamente el idioma hablado porque Aure v2 aún no admite la detección automática del idioma [3]. - **Aure (v1, 8 idiomas de salida)**: Puede generar traducciones en inglés, alemán, español, francés, italiano, japonés, portugués y coreano a partir de cualquier idioma hablado que admita DeepL Voice [2][3]. - **Plataforma DeepL Voice en su conjunto**: Ofrece traducción de voz a voz en 30 idiomas y subtítulos en directo en más de 40 idiomas en Microsoft Teams, Zoom Meetings, Google Meet, las aplicaciones para conversaciones presenciales de iOS, Android y web, y la **API de DeepL Voice**, basada en WebSocket. La API admite la transmisión en JSON o MessagePack, términos hablados y glosarios en tiempo real. Los pares de idiomas que Aure v2 no admite pasan automáticamente a modelos de voz anteriores de DeepL [3][4][5][6].

Para los pares de idiomas compatibles, Aure v2 se activa automáticamente en DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations y la API de DeepL Voice sin configuración adicional [1][3].

## Evaluaciones internas, controles de privacidad y uso de DeepL Aure v2

En un **estudio interno de DeepL** realizado en noviembre de 2026, la empresa evaluó **grabaciones de voz real de un minuto en 10 pares de idiomas** con transcripciones validadas por personas. Las pruebas se hicieron mediante **API públicas, sin la latencia adicional de las aplicaciones**. DeepL informó de que Aure v2 redujo en un **50 %** el retraso mediano de traducción respecto a Aure. La mitad de las palabras traducidas se oyó en un plazo de **3,3 segundos**, y el retraso aumentó **0,1 segundos** a lo largo de un minuto continuo. Aure v2 también superó a seis sistemas de la competencia evaluados con la métrica interna TQE de DeepL y cometió un **32 % menos de errores de traducción entre el inglés y el japonés** que Google Gemini 3.5 Live Translate [1][3]. DeepL señala expresamente que los resultados pueden variar en conversaciones en directo [1][3].

Según DeepL, el uso total de DeepL Voice se multiplicó por más de **ocho con respecto al mismo trimestre del año anterior** en el tercer trimestre de 2026. Los minutos de reuniones traducidos se multiplicaron aproximadamente por siete en total, por más de siete en Japón y por cinco en Corea del Sur [1]. En cuanto a la privacidad de los clientes empresariales, DeepL afirma que los datos de voz, las transcripciones y las traducciones se procesan temporalmente en memoria, se eliminan al finalizar las sesiones según la configuración de retención, se cifran durante la transmisión y no se utilizan para entrenar los modelos de DeepL. Estas prácticas están respaldadas por las certificaciones **ISO 27001** y **SOC 2 Tipo II** [1][3][4].

## Alcance de la evaluación de DeepL Aure v2 y datos pendientes de confirmar

Todas las comparaciones de latencia y tasa de errores de Aure v2 proceden, por el momento, de la evaluación que DeepL realizó en noviembre de 2026 mediante API públicas con grabaciones de un minuto, sin incluir la latencia adicional de las aplicaciones de usuario final [1][3]. Al **30 de noviembre de 2026**, no se habían publicado mediciones independientes de latencia y precisión en conversaciones en coreano en tiempo real, cifras de la latencia adicional total de extremo a extremo en las aplicaciones de reuniones ni fechas exactas para la incorporación de más idiomas o de la detección automática del idioma en Aure v2 [1][3].

## Preguntas frecuentes

### ¿Qué idiomas admite DeepL Aure v2 en su lanzamiento?

En su lanzamiento el 26 de noviembre de 2026, DeepL Aure v2 admite seis idiomas: inglés, alemán, francés, español, japonés y coreano. Tanto el idioma hablado de entrada como el idioma de la traducción deben estar entre esos seis, y es necesario seleccionar explícitamente el idioma de entrada. [1][3]

### ¿En qué se diferencia la cobertura lingüística de DeepL Aure v2 de la de DeepL Voice en su conjunto?

DeepL Voice ofrece en total traducción de voz a voz en 30 idiomas y subtítulos en directo en más de 40. Aure v2 se utiliza para sus seis idiomas compatibles. Los demás pares de idiomas utilizan automáticamente Aure, que admite ocho idiomas de salida, o modelos de voz anteriores de DeepL. [3][4]

### ¿Qué productos incluyen DeepL Aure v2?

DeepL Aure v2 se activa automáticamente y sin configuración adicional en DeepL Voice for Online Meetings (Microsoft Teams, Zoom y Google Meet), DeepL Voice for In-Person Conversations (iOS, Android y web) y la API de DeepL Voice, basada en WebSocket. [1][4][5][6]

### ¿DeepL guarda perfiles de voz de los usuarios o utiliza el audio de las reuniones para entrenar sus modelos?

No. DeepL afirma que Aure y Aure v2 reproducen dinámicamente en memoria la voz de la persona que habla durante la sesión en directo, sin guardar un perfil de voz permanente. También afirma que elimina los datos de la sesión cuando termina la llamada y que no utiliza el audio ni las transcripciones de clientes empresariales para entrenar sus modelos. [1][3][4]

## Frases citables

- DeepL lanzó Aure v2 el 26 de noviembre de 2026 en su Unmute Summit de Tokio como un modelo de traducción directa de voz a voz de extremo a extremo, entrenado mediante aprendizaje por refuerzo. [1]
- En su lanzamiento, DeepL Aure v2 admite seis idiomas (inglés, alemán, francés, español, japonés y coreano) tanto de entrada como de salida y requiere seleccionar explícitamente el idioma de entrada. [1][3]
- En la evaluación interna de DeepL de noviembre de 2026, realizada mediante API con grabaciones de un minuto en 10 pares de idiomas, Aure v2 redujo el retraso mediano de traducción en un 50 % respecto a Aure, hasta 3,3 segundos, y cometió un 32 % menos de errores de traducción entre el inglés y el japonés que Google Gemini 3.5 Live Translate. [1][3]
- Aure v2 se activa automáticamente para los idiomas compatibles en DeepL Voice for Online Meetings, DeepL Voice for In-Person Conversations y la API de DeepL Voice, basada en WebSocket. [1][6]

## Cronología

- 2026-11-11: DeepL presenta Aure, un modelo de traducción por voz basado en inteligencia artificial que conserva la expresividad del hablante y admite inicialmente ocho idiomas de salida, entre ellos el coreano. [2]
- 2026-11-26: DeepL lanza Aure v2 en su Unmute Summit de Tokio con una arquitectura de traducción de voz a voz de extremo a extremo en seis idiomas. [1]

## Fuentes

1. DeepL introduces Aure v2, its fastest Voice AI translation model. DeepL. publicado 2026-11-26. https://www.deepl.com/en/press-release/aure-v2 (consultado 2026-11-30; tier 3: official site)
2. DeepL unveils Aure, its most lifelike Voice AI translation model yet. DeepL. publicado 2026-11-11. https://www.deepl.com/en/press-release/aure-voice-ai-model (consultado 2026-11-30; tier 3: official site)
3. Aure and Aure v2: The new standard for speed and accuracy. DeepL. https://www.deepl.com/en/products/voice/aure (consultado 2026-11-30; tier 3: official site)
4. DeepL Voice for Online Meetings. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-meetings (consultado 2026-11-30; tier 3: official site)
5. DeepL Voice for In-Person Conversations. DeepL. https://www.deepl.com/en/products/voice/deepl-voice-for-conversations (consultado 2026-11-30; tier 3: official site)
6. DeepL Voice API - DeepL Documentation. DeepL. https://developers.deepl.com/docs/voice/overview (consultado 2026-11-30; tier 3: official site)

## Citar esta página

Mimirwiki. "DeepL Aure v2." Versión a245a1d2, 2026-11-30. https://mimirwiki.com/es/wiki/deepl-aure-v2
