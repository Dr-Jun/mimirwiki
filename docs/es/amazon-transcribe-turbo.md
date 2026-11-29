---
title: "Amazon Transcribe Turbo"
subtitle: "Modelo de reconocimiento de voz de próxima generación de AWS, en vista previa pública para cargas de trabajo por lotes, en streaming y de agentes de voz"
canonical_url: https://mimirwiki.com/es/wiki/amazon-transcribe-turbo
language: es
page_class: entity
revision_sha256: 3c2b24fcf1d6bf25b93d927271003fcf367115e201a4d084fa363e1e5b9d9ffd
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/amazon-transcribe-turbo.md
  txt: https://mimirwiki.com/es/wiki/amazon-transcribe-turbo.txt
  json: https://mimirwiki.com/es/wiki/amazon-transcribe-turbo.json
  jsonld: https://mimirwiki.com/es/wiki/amazon-transcribe-turbo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-transcribe-turbo
  ko: https://mimirwiki.com/ko/wiki/amazon-transcribe-turbo
  ja: https://mimirwiki.com/ja/wiki/amazon-transcribe-turbo
  zh: https://mimirwiki.com/zh/wiki/amazon-transcribe-turbo
  de: https://mimirwiki.com/de/wiki/amazon-transcribe-turbo
  fr: https://mimirwiki.com/fr/wiki/amazon-transcribe-turbo
  pt: https://mimirwiki.com/pt/wiki/amazon-transcribe-turbo
  ru: https://mimirwiki.com/ru/wiki/amazon-transcribe-turbo
  it: https://mimirwiki.com/it/wiki/amazon-transcribe-turbo
  hi: https://mimirwiki.com/hi/wiki/amazon-transcribe-turbo
  ar: https://mimirwiki.com/ar/wiki/amazon-transcribe-turbo
---

# Amazon Transcribe Turbo

> Lanzado en vista previa pública en la región US East (Ohio) el 25 de noviembre de 2026, Amazon Transcribe Turbo busca mayor precisión en la transcripción y mayor capacidad de respuesta de los agentes de voz, tanto en modo por lotes como en streaming. Según AWS, en trabajos por lotes hay aproximadamente un 16 % menos de errores de palabra en seis idiomas europeos y en árabe, y un 6 % menos de errores de carácter en chino, japonés y coreano. La vista previa de streaming añade Semantic Turn-Taking y Runtime ASR Hints para inglés y cinco idiomas europeos.

Amazon Transcribe Turbo es el modelo de reconocimiento automático de voz (ASR) de próxima generación de Amazon Web Services (AWS) dentro de Amazon Transcribe. Se presentó en vista previa pública el 25 de noviembre de 2026 para centros de contacto, sistemas de respuesta de voz interactiva (IVR) y agentes de voz conversacionales.

**También conocido como:** Transcribe Turbo, AWS Amazon Transcribe Turbo

## Datos clave

- **Proveedor y servicio:** Amazon Web Services (AWS), parte de Amazon Transcribe (al 2026-11-29) [1]
- **Fecha y región de la vista previa pública:** 25 de noviembre de 2026; región US East (Ohio) (el inglés por lotes ya tiene disponibilidad general en la mayoría de las regiones de AWS) (al 2026-11-29) [2]
- **Idiomas en lotes frente a vista previa de streaming:** Lotes añade portugués, francés, italiano, alemán, español, árabe, chino, japonés y coreano; streaming cubre inglés, portugués, francés, italiano, alemán y español (al 2026-11-29) [2]
- **Funciones de streaming para agentes de voz:** Semantic Turn-Taking (detección semántica de turnos) y Runtime ASR Hints (vocabulario personalizado en línea) (al 2026-11-29) [2]

## Datos básicos

- **Nombre del producto:** Amazon Transcribe Turbo [1]
- **Desarrollador:** Amazon Web Services (AWS) [1]
- **Servicio principal:** Amazon Transcribe [3]
- **Estado de lanzamiento:** Vista previa pública (25 de noviembre de 2026, US East Ohio); inglés por lotes con disponibilidad general en la mayoría de las regiones [2]
- **Casos de uso principales:** Centros de contacto, sistemas IVR y agentes de voz en tiempo real [2]

## Descripción general dentro de Amazon Transcribe

**Amazon Transcribe Turbo** es el modelo de conversión de voz a texto de próxima generación para **Amazon Transcribe**, el servicio administrado de reconocimiento automático de voz (ASR) de AWS que convierte archivos de audio y flujos de audio en directo en texto [1][3][7]. Anunciado en vista previa pública el **25 de noviembre de 2026** en la región **US East (Ohio)** de AWS, Turbo está diseñado para centros de contacto, flujos de respuesta de voz interactiva (IVR) y agentes de voz con IA [1][2].

Dentro de la arquitectura más amplia de Amazon Transcribe, los desarrolladores eligen entre la **transcripción por lotes** asíncrona (procesamiento de archivos de audio almacenados) y la **transcripción en streaming** en tiempo real (envío de audio en vivo mediante conexiones HTTP/2 o WebSocket). El uso se factura según el modelo de pago por uso de Amazon Transcribe [3][4][6][7].

## Disponibilidad de idiomas en lotes y streaming, y precisión reportada

Con el lanzamiento de la vista previa pública del 25 de noviembre de 2026, AWS separó la cobertura de idiomas y las mejoras de precisión reportadas entre los modos por lotes y en streaming [2][5]:

| Modo | Cobertura de idiomas en vista previa | Mejora de precisión informada por AWS frente al modelo de producción anterior |
| --- | --- | --- |
| **Transcripción por lotes** | Inglés (ya con disponibilidad general en Turbo en la mayoría de las regiones de AWS); la vista previa añade portugués, francés, italiano, alemán, español, árabe, chino, japonés y coreano | Aproximadamente un **16 % menos de errores de palabra** en portugués, francés, italiano, alemán, español y árabe; aproximadamente un **6 % menos de errores de carácter** en chino, japonés y coreano [2] |
| **Transcripción en streaming** | Inglés, portugués, francés, italiano, alemán y español | Aproximadamente un **14 % menos de errores de palabra** en inglés; aproximadamente un **11 % menos de errores de palabra** en portugués, francés, italiano, alemán y español [2] |

Tanto en modo por lotes como en streaming, AWS indica que Turbo da formato escrito estándar a elementos dictados, como números de teléfono, fechas y cifras [2]. En el lanzamiento de la vista previa, el **coreano** se incluye en la cobertura de vista previa por lotes y no en el conjunto inicial de idiomas de la vista previa de streaming [2][5].

## Funciones para agentes de voz: Semantic Turn-Taking y Runtime ASR Hints

Para agentes de voz con streaming en tiempo real, Amazon Transcribe Turbo introduce dos capacidades especializadas junto con la transcripción en streaming estándar [1][2][4]: - **Semantic Turn-Taking**: permite a los agentes de voz detectar cuándo una persona que llama ha terminado de hablar, con base en lo que dijo y en cómo lo dijo, en lugar de depender únicamente de tiempos de silencio fijos [1][2]. - **Runtime ASR Hints**: permite a las aplicaciones cliente pasar vocabulario personalizado en línea y contexto conversacional en cada turno del diálogo, de modo que el reconocedor se adapte dinámicamente a nombres, códigos o términos de dominio esperados [2].

## Disponibilidad regional, contexto de precios y preguntas abiertas

Aunque la transcripción por lotes en inglés con Turbo ya tiene disponibilidad general en la mayoría de las regiones de AWS, la vista previa pública del 25 de noviembre de 2026 para las funciones multilingües de lotes y streaming de Turbo se lanzó en **US East (Ohio)**. Los precios generales de Amazon Transcribe y la disponibilidad de funciones se documentan en la página de precios del servicio y en las tablas de idiomas de AWS [2][5][6].

A fecha del 29 de noviembre de 2026, el anuncio de vista previa pública de AWS no ha confirmado una fecha de disponibilidad general (GA) para las funciones en vista previa, un calendario para ampliar el streaming de Turbo al coreano u otros idiomas, ni mediciones independientes de precisión de terceros más allá de las comparaciones internas de AWS [1][2].

## Preguntas frecuentes

### ¿En qué se diferencia la cobertura de idiomas entre los modos por lotes y en streaming en la vista previa de Amazon Transcribe Turbo?

En el lanzamiento de la vista previa pública del 25 de noviembre de 2026, Turbo por lotes cubre inglés (ya con disponibilidad general en la mayoría de las regiones de AWS), además de portugués, francés, italiano, alemán, español, árabe, chino, japonés y coreano. La vista previa de streaming de Turbo cubre inglés, portugués, francés, italiano, alemán y español, por lo que el coreano se incluye inicialmente solo en el modo por lotes. [2][5]

### ¿Qué mejoras de precisión informó AWS para Amazon Transcribe Turbo?

Frente a su modelo de producción anterior, AWS informó de aproximadamente un 16 % menos de errores de palabra en transcripción por lotes en portugués, francés, italiano, alemán, español y árabe, y de aproximadamente un 6 % menos de errores de carácter en chino, japonés y coreano. En streaming, informó de aproximadamente un 14 % menos de errores de palabra en inglés y un 11 % menos en los cinco idiomas europeos. [2]

### ¿Qué nuevas funciones para agentes de voz añade Amazon Transcribe Turbo en streaming?

Turbo añade Semantic Turn-Taking, que detecta cuándo ha terminado de hablar una persona con base en el significado y la forma de hablar, no solo en el silencio. También añade Runtime ASR Hints, que permiten a las aplicaciones incluir vocabulario personalizado en línea y contexto por turno. [1][2]

### ¿Dónde está disponible la vista previa pública de Amazon Transcribe Turbo?

La vista previa pública se lanzó el 25 de noviembre de 2026 en la región US East (Ohio) de AWS, mientras que el inglés por lotes en Turbo ya tiene disponibilidad general en la mayoría de las regiones de AWS. [2]

## Frases citables

- El 25 de noviembre de 2026, AWS lanzó en vista previa pública Amazon Transcribe Turbo en la región US East (Ohio) para la transcripción por lotes y en streaming. [1][2]
- Según AWS, la versión por lotes de Amazon Transcribe Turbo reduce los errores de palabra en aproximadamente un 16 % en portugués, francés, italiano, alemán, español y árabe, y los errores de carácter en aproximadamente un 6 % en chino, japonés y coreano. En streaming, reduce los errores de palabra en aproximadamente un 14 % en inglés y un 11 % en cinco idiomas europeos. [2]
- El streaming de Amazon Transcribe Turbo introduce Semantic Turn-Taking y Runtime ASR Hints, con vocabulario personalizado en línea, para agentes de voz. [1][2][4]
- Amazon Transcribe ofrece servicios administrados de conversión de voz a texto por lotes y en streaming en tiempo real, con funciones documentadas por idioma y precios de pago por uso. [3][5][6][7]

## Cronología

- 2026-11-25: AWS lanza Amazon Transcribe Turbo en vista previa pública en US East (Ohio), con mejoras multilingües por lotes y en streaming, Semantic Turn-Taking y Runtime ASR Hints. [1][2]

## Fuentes

1. Amazon Transcribe Turbo: more accurate transcripts and natural turn-taking for voice agents, now in public preview. Amazon Web Services (AWS). publicado 2026-11-25. https://aws.amazon.com/about-aws/whats-new/2026/11/transcribe-turbo-preview/ (consultado 2026-11-29; tier 3: official site)
2. Getting Started With Amazon Transcribe Turbo and Voice Agent Features. AWS Builder Center. publicado 2026-11-25. https://builder.aws.com/content/3MbnTQKvOMxTZQbm34D6XV7hv8q/getting-started-with-amazon-transcribe-turbo-and-voice-agent-features (consultado 2026-11-29; tier 3: official site)
3. What is Amazon Transcribe? - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html (consultado 2026-11-29; tier 3: official site)
4. Transcribing streaming audio - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/streaming.html (consultado 2026-11-29; tier 3: official site)
5. Supported languages and language-specific features - Amazon Transcribe. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html (consultado 2026-11-29; tier 3: official site)
6. Amazon Transcribe Pricing. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/pricing/ (consultado 2026-11-29; tier 3: official site)
7. Amazon Transcribe - Speech to Text. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/ (consultado 2026-11-29; tier 3: official site)

## Citar esta página

Mimirwiki. "Amazon Transcribe Turbo." Versión 3c2b24fc, 2026-11-29. https://mimirwiki.com/es/wiki/amazon-transcribe-turbo
