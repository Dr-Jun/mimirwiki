---
title: "AWS Trainium"
subtitle: "Familia de aceleradores personalizados para centros de datos diseñada por Amazon Web Services para entrenamiento e inferencia de IA"
canonical_url: https://mimirwiki.com/es/wiki/aws-trainium
language: es
page_class: entity
revision_sha256: 2fdc2d1a9260e106df6c96c881f7123ab3f635a56b3ebe6dee432df726ce3745
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/aws-trainium.md
  txt: https://mimirwiki.com/es/wiki/aws-trainium.txt
  json: https://mimirwiki.com/es/wiki/aws-trainium.json
  jsonld: https://mimirwiki.com/es/wiki/aws-trainium.jsonld
translations:
  en: https://mimirwiki.com/wiki/aws-trainium
  ko: https://mimirwiki.com/ko/wiki/aws-trainium
  ja: https://mimirwiki.com/ja/wiki/aws-trainium
  zh: https://mimirwiki.com/zh/wiki/aws-trainium
  de: https://mimirwiki.com/de/wiki/aws-trainium
  fr: https://mimirwiki.com/fr/wiki/aws-trainium
  pt: https://mimirwiki.com/pt/wiki/aws-trainium
  ru: https://mimirwiki.com/ru/wiki/aws-trainium
  it: https://mimirwiki.com/it/wiki/aws-trainium
  hi: https://mimirwiki.com/hi/wiki/aws-trainium
  ar: https://mimirwiki.com/ar/wiki/aws-trainium
---

# AWS Trainium

> Abarcando las generaciones Trn1, Trn2 y Trainium3 de 3 nm (con escalado de hasta 144 chips por Trn3 UltraServer), AWS Trainium se programa mediante AWS Neuron SDK, compatible con PyTorch, JAX, HuggingFace y vLLM. El 1 de diciembre de 2026, en AWS re:Invent, Amazon presentó Trainium3SR en versión preliminar limitada, combinando Trainium3 para el prellenado (prefill) de prompts con un chip especializado basado en SRAM para la decodificación de tokens, alcanzando según lo informado hasta 2,200 tokens de salida por segundo en Amazon Ergo. Amazon también indicó que Trainium4 apunta a multiplicar por 10 el cómputo de Trainium3 antes de su lanzamiento previsto para 2027.

AWS Trainium es una familia de aceleradores de inteligencia artificial personalizados para centros de datos diseñada por Amazon Web Services (AWS) para cargas de trabajo de entrenamiento e inferencia de aprendizaje profundo en Amazon EC2 y Amazon Bedrock.

**También conocido como:** Trainium, Trainium3, Trainium3SR, Trainium4

## Datos clave

- **Diseñador:** Amazon Web Services (AWS) [1]
- **Escala de Trn3 UltraServer:** Hasta 144 chips Trainium3 de 3 nm (362 PFLOPs en FP8) [4]
- **Anuncio de Trainium3SR:** 1 de diciembre de 2026 (chip complementario SRAM de decodificación) [1]
- **Objetivo de Trainium4:** 10x el cómputo de Trainium3; lanzamiento previsto para 2027 (al 2026-12-02) [1]
- **Pila de software:** AWS Neuron SDK (PyTorch, JAX, vLLM, NKI) [5]

## Datos básicos

- **Familia de productos:** AWS Trainium [1]
- **Desarrollador:** Amazon Web Services (AWS) [1]
- **Categoría:** Aceleradores de entrenamiento e inferencia de IA para centros de datos [4]
- **Generaciones:** Trn1, Trn2, Trainium3 (3 nm), Trainium3SR, Trainium4 [1]
- **Trn3 UltraServer:** Hasta 144 chips; NeuronSwitch-v1; 2 TB/s por chip [4]
- **Función de Trainium3SR:** Prellenado en Trainium3 + decodificación en chip basado en SRAM [1]
- **Previsión de Trainium4:** 10x el cómputo de Trainium3 (objetivo del proveedor, 2027) [1]
- **SDK:** AWS Neuron SDK [5]

## Descripción general de AWS Trainium y cartera de silicio personalizado de AWS

AWS Trainium es la familia de aceleradores de IA diseñados específicamente por Amazon Web Services para entrenar y servir modelos de aprendizaje automático e IA generativa a gran escala.[1][4] Junto con los procesadores Graviton para cómputo de propósito general y los chips Nitro para seguridad y redes, Trainium forma parte de la cartera de silicio personalizado de Amazon, la cual según informó Amazon superó una tasa de ingresos anualizados de 25 mil millones de dólares en el segundo trimestre de 2026.[1]

A lo largo de sus generaciones, AWS ha desplegado instancias Trn1 (hasta 16 chips Trainium y redes de 100 Gbps), Trn2 UltraServers y Trn3 UltraServers construidos sobre el primer chip de IA de 3 nm de AWS, Trainium3.[4][6]

## AWS Trainium3 UltraServers y AWS Neuron SDK

Según la documentación de AWS EC2, los Amazon EC2 Trn3 UltraServers escalan hasta 144 chips Trainium3 que ofrecen hasta 362 PFLOPs en FP8 y se conectan mediante NeuronSwitch-v1 y NeuronLink-v4 con 2 TB/s de ancho de banda por chip, escalando a través de EC2 UltraClusters 3.0.[4] AWS afirma que los Trn3 UltraServers ofrecen hasta 4.4 veces mayor rendimiento, 3.9 veces mayor ancho de banda de memoria y 4 veces mejor rendimiento por vatio que los Trn2 UltraServers.[4]

Las cargas de trabajo en Trainium se ejecutan mediante AWS Neuron SDK, que proporciona un compilador de base abierta, tiempo de ejecución, herramientas de perfilado (Neuron Explorer) y Neuron Kernel Interface (NKI) con soporte nativo para PyTorch, JAX, HuggingFace Optimum Neuron y vLLM sin necesidad de reescribir el código.[4][5]

## Arquitectura de inferencia de AWS Trainium3SR y hoja de ruta de Trainium4

El 1 de diciembre de 2026, en AWS re:Invent, Amazon presentó Trainium3SR en versión preliminar limitada para abordar el cuello de botella de ancho de banda de memoria en la generación de tokens.[1][2][3] En la pila de inferencia desagregada de Trainium3SR, Trainium3 se encarga del prellenado de prompts intensivo en cómputo, mientras que un chip complementario especializado basado en SRAM integrada gestiona la fase de decodificación, enlazados mediante una única red de escalado horizontal de alta velocidad y el SDK.[1] Amazon informó que su modelo de pesos abiertos Amazon Ergo genera más de 400 tokens de salida por segundo solo en Trainium3 y hasta 2,200 tokens de salida por segundo cuando se combina con Trainium3SR.[1][7]

En el mismo anuncio del 1 de diciembre, Amazon declaró que su acelerador de próxima generación Trainium4 apunta a multiplicar por 10 el cómputo de Trainium3 para entrenamiento e inferencia antes de su lanzamiento previsto para 2027 (pronosticado para la segunda mitad de 2027).[1]

## Detalles sin confirmar de rendimiento y disponibilidad de AWS Trainium

Todas las comparaciones de rendimiento para Trainium3, Trainium3SR (incluida la cifra de 2,200 tokens por segundo de Amazon Ergo) y el objetivo de cómputo 10x de Trainium4 son especificaciones u objetivos reportados por el proveedor al 2 de diciembre de 2026.[1][4]

Siguen sin confirmarse las pruebas de rendimiento independientes de terceros para Trainium3SR, las fechas de disponibilidad general, los volúmenes de suministro y los precios públicos bajo demanda para Trainium3SR y Trainium4.[1][2]

## Preguntas frecuentes

### ¿Cómo dividen Trainium3 y Trainium3SR el trabajo de inferencia de IA?

Trainium3 gestiona la fase de prellenado intensiva en cómputo (lectura del prompt), mientras que el chip especializado basado en SRAM de Trainium3SR gestiona la fase de decodificación limitada por ancho de banda de memoria (generación de tokens de salida) dentro de una única pila integrada. [1]

### ¿Qué rendimiento reportó Amazon para Trainium3SR?

Amazon informó que su modelo Amazon Ergo alcanza más de 400 tokens de salida por segundo solo en Trainium3 y llega hasta 2,200 tokens de salida por segundo cuando se combina con Trainium3SR. [1][7]

### ¿Cuál es el estado actual de AWS Trainium4?

Amazon declaró el 1 de diciembre de 2026 que Trainium4 apunta a multiplicar por 10 el cómputo de Trainium3 y su lanzamiento está previsto para 2027, con la producción y la disponibilidad general aún por delante. [1]

### ¿Qué marcos de software funcionan con AWS Trainium?

Los desarrolladores utilizan AWS Neuron SDK, compatible con PyTorch, JAX, HuggingFace Transformers y Optimum Neuron, vLLM y kernels personalizados mediante Neuron Kernel Interface (NKI). [4][5]

## Frases citables

- La cartera de silicio personalizado de Amazon (Trainium, Graviton y Nitro) superó una tasa de ingresos anualizados de 25 mil millones de dólares en el segundo trimestre de 2026. [1]
- Los Amazon EC2 Trn3 UltraServers escalan hasta 144 chips Trainium3 de 3 nm (362 PFLOPs en FP8) con 2 TB/s de ancho de banda NeuronLink-v4 por chip. [4]
- El 1 de diciembre de 2026, Amazon presentó Trainium3SR, combinando Trainium3 para el prellenado con un chip especializado basado en SRAM para la decodificación. [1][2][3]
- Amazon informó que Amazon Ergo alcanza hasta 2,200 tokens de salida por segundo en Trainium3 y Trainium3SR combinados, frente a más de 400 tokens por segundo solo en Trainium3. [1][7]
- Amazon declaró que Trainium4 apunta a multiplicar por 10 el cómputo de Trainium3 antes de su lanzamiento previsto para 2027. [1]

## Cronología

- 2026-Q2: La cartera de silicio personalizado de AWS (Trainium, Graviton, Nitro) supera una tasa de ingresos anualizados de 25 mil millones de dólares. [1]
- 2026-12-01: Amazon presenta Trainium3SR (chip complementario de decodificación basado en SRAM) en AWS re:Invent y actualiza el objetivo de cómputo 10x de Trainium4 para 2027. [1][2][3]
- 2027: Ventana de lanzamiento prevista para AWS Trainium4. [1]

## Fuentes

1. Amazon unveils Trainium3SR, a faster AI inference chip, plus new Trainium, Graviton, and Nitro advancements. Amazon (About Amazon). publicado 2026-12-01. https://www.aboutamazon.com/news/aws/aws-trainium3sr-ai-inference-chip (consultado 2026-12-02; tier 3: official site)
2. AWS builds for more ambitious agents. AWS News Blog. publicado 2026-12-01. https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/ (consultado 2026-12-02; tier 3: official site)
3. AWS re:Invent 2026 News Updates. Amazon (About Amazon). publicado 2026-12-01. https://www.aboutamazon.com/aws-reinvent-news-updates (consultado 2026-12-02; tier 3: official site)
4. Amazon EC2 Trn3 UltraServers. Amazon Web Services. https://aws.amazon.com/ec2/instance-types/trn3/ (consultado 2026-12-02; tier 3: official site)
5. AWS Neuron SDK. Amazon Web Services. https://aws.amazon.com/ai/machine-learning/neuron/ (consultado 2026-12-02; tier 3: official site)
6. Recommended Trainium Instances - AWS Deep Learning AMIs. Amazon Web Services. https://docs.aws.amazon.com/dlami/latest/devguide/trainium.html (consultado 2026-12-02; tier 3: official site)
7. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). publicado 2026-12-01. https://www.aboutamazon.com/amazon-ergo (consultado 2026-12-02; tier 3: official site)

## Citar esta página

Mimirwiki. "AWS Trainium." Versión 2fdc2d1a, 2026-12-02. https://mimirwiki.com/es/wiki/aws-trainium
