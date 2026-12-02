---
title: "Amazon Ergo"
subtitle: "Modelo de lenguaje de mezcla de expertos con pesos abiertos de Amazon Frontier Model Research para programación y agentes empresariales"
canonical_url: https://mimirwiki.com/es/wiki/amazon-ergo
language: es
page_class: entity
revision_sha256: 2982be93dad058a745dc84ed2729144718315001ec6f66dbb8fb1f5b1a8e012f
date_modified: 2026-12-02
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/amazon-ergo.md
  txt: https://mimirwiki.com/es/wiki/amazon-ergo.txt
  json: https://mimirwiki.com/es/wiki/amazon-ergo.json
  jsonld: https://mimirwiki.com/es/wiki/amazon-ergo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-ergo
  ko: https://mimirwiki.com/ko/wiki/amazon-ergo
  ja: https://mimirwiki.com/ja/wiki/amazon-ergo
  zh: https://mimirwiki.com/zh/wiki/amazon-ergo
  de: https://mimirwiki.com/de/wiki/amazon-ergo
  fr: https://mimirwiki.com/fr/wiki/amazon-ergo
  pt: https://mimirwiki.com/pt/wiki/amazon-ergo
  ru: https://mimirwiki.com/ru/wiki/amazon-ergo
  it: https://mimirwiki.com/it/wiki/amazon-ergo
  hi: https://mimirwiki.com/hi/wiki/amazon-ergo
  ar: https://mimirwiki.com/ar/wiki/amazon-ergo
---

# Amazon Ergo

> Anunciado el 1 de diciembre de 2026, Amazon Ergo es el primer modelo de pesos abiertos desarrollado internamente por Amazon, construido con 1,1 billones de parámetros totales y 55.000 millones de parámetros activos por token. Admite una ventana de contexto de 1 millón de tokens y hasta 131.072 tokens de salida. Los pesos están disponibles para descarga en Hugging Face bajo la licencia Amazon Ergo Open-Weights License, y AWS ofrece alojamiento gestionado en Amazon Bedrock a 1,00 USD por millón de tokens de entrada y 3,00 USD por millón de tokens de salida (nivel Global CRIS Standard). SGLang y Miles publicaron soporte de inferencia y postentrenamiento desde el día cero junto con el lanzamiento.

Amazon Ergo (Amazon Ergo-1.0) es un modelo de lenguaje de mezcla de expertos (MoE) con pesos abiertos desarrollado por Amazon Frontier Model Research (FMR) para ingeniería de software y flujos de trabajo de agentes empresariales de múltiples pasos.

**También conocido como:** Amazon Ergo-1.0, Ergo-1.0, Amazon-FMR/Ergo

## Datos clave

- **Desarrollador:** Amazon Frontier Model Research (FMR) [1]
- **Fecha de lanzamiento:** 1 de diciembre de 2026 [1]
- **Arquitectura:** Transformador MoE (1,1T totales, 55B activos por token) [2]
- **Contexto y salida:** 1M tokens de contexto; salida máxima de 128K (131.072) [3]
- **Precios en Bedrock:** 1,00 USD entrada / 3,00 USD salida por 1M tokens (Global CRIS) [3]

## Datos básicos

- **Nombre del modelo:** Amazon Ergo (Amazon Ergo-1.0) [3]
- **Desarrollador:** Amazon Frontier Model Research (FMR) [1]
- **Fecha de lanzamiento:** 1 de diciembre de 2026 [1]
- **Tipo de modelo:** Transformador MoE texto a texto con pesos abiertos [3]
- **Parámetros totales:** 1,1 billones [2]
- **Parámetros activos:** 55.000 millones por token (256 enrutados top-8 + 1 compartido) [2]
- **Ventana de contexto:** 1.000.000 tokens [3]
- **Máximo tokens de salida:** 131.072 tokens (128K) [3]
- **Licencia:** Amazon Ergo Open-Weights License (vigente 1 dic 2026) [4]
- **Corte de conocimiento:** Mayo de 2026 (ficha AWS) / Junio de 2026 (ficha Hugging Face) [3]

## Descripción general de Amazon Ergo y lanzamiento en diciembre de 2026

Amazon Ergo (registrado oficialmente en Amazon Bedrock como Amazon Ergo-1.0) fue anunciado el 1 de diciembre de 2026 por Amazon Frontier Model Research (FMR) durante AWS re:Invent. TechCrunch informó que Ergo es el primer modelo de IA de pesos abiertos desarrollado internamente por Amazon, diseñado para ingeniería de software de largo horizonte y flujos de trabajo de agentes empresariales.[1][7]

A diferencia de los lanzamientos exclusivamente propietarios, Amazon publicó los pesos del modelo en Hugging Face bajo el repositorio Amazon-FMR/Ergo en precisiones MXFP4, MXFP8 y BF16, al tiempo que lanzó la inferencia gestionada en Amazon Bedrock. Ese mismo día, los equipos de SGLang y Miles, en colaboración con Amazon FMR y NVIDIA, anunciaron soporte de servicio desde el día cero en hardware NVIDIA Vera Rubin, GB300, B300 y B200, así como soporte de postentrenamiento por aprendizaje por refuerzo desde el día cero.[2][3][6]

## Arquitectura y especificaciones técnicas de Amazon Ergo

Amazon Ergo utiliza una arquitectura transformadora dispersa de mezcla de expertos (MoE) con 1,1 billones de parámetros totales, de los cuales 55.000 millones se activan para cada token. Según la ficha del modelo en Hugging Face y el blog técnico de SGLang, cada capa comprende 256 expertos enrutados (con 8 activos por token) más 1 experto compartido, combinados con atención híbrida de ventana deslizante y atención global.[2][6]

Amazon Ergo es un modelo de entrada y salida de texto que admite una ventana de contexto de entrada de 1 millón de tokens y hasta 128K (131.072) tokens de salida. La documentación de AWS enumera como casos de uso principales la ingeniería de software (implementación de funcionalidades, refactorización, migración y automatización DevOps) y flujos profesionales como el procesamiento de facturas y la clasificación de soporte, con compatibilidad para entornos de programación como Claude Code (mediante proxy LiteLLM), Codex, Kiro y OpenCode.[3][5]

La documentación de los distintos canales de Amazon presenta una pequeña discrepancia respecto al corte de conocimiento del modelo: la ficha del modelo de AWS Bedrock indica mayo de 2026, mientras que la ficha de Amazon-FMR/Ergo en Hugging Face indica junio de 2026. Ninguna fuente resuelve la diferencia hasta el 2 de diciembre de 2026.[2][3]

## Rendimiento reportado, velocidad y precios de Amazon Ergo

En su anuncio de lanzamiento, Amazon FMR informó que Amazon Ergo ocupó el primer lugar entre los modelos de pesos abiertos de Estados Unidos en siete benchmarks de programación evaluados, y el primero o segundo entre todos los modelos de pesos abiertos comparados. En DeepSWE (pass@1), Amazon reportó 74,2 puntos para Ergo (segundo detrás de Kimi K3.1 Pro con 77,9), y en la clasificación independiente AutomationBench-AA reportó una puntuación de 70,0.[1]

En Amazon Bedrock, AWS afirma que Amazon Ergo-1.0 funciona a más de 400 tokens de salida por segundo sobre infraestructura AWS Trainium3, y el vicepresidente de chips de AWS, Ron Diamant, declaró a TechCrunch que un modo turbo alcanza más de 2.000 tokens de salida por segundo (2.200 tokens de salida por segundo). Por separado, SGLang reportó hasta 76.115 tokens por segundo por GPU en NVIDIA Vera Rubin y 43.874 tokens por segundo por GPU en GB300 utilizando pesos MXFP4 en trazas de agentes de programación SemiAnalysis AgentX.[3][6][7]

El precio bajo demanda en Bedrock se sitúa en 1,00 USD por millón de tokens de entrada y 3,00 USD por millón de tokens de salida para el nivel Global CRIS Standard (1,10 USD de entrada y 3,30 USD de salida para US CRIS), con los niveles Standard, Flex y Batch ofrecidos a la misma tarifa. Estas cifras reflejan las tarifas gestionadas de Bedrock y las condiciones de prueba de los benchmarks, más que un coste total de propiedad verificado para despliegues autoalojados o una superioridad empresarial independiente generalizada.[3]

## Licencia, privacidad e IA responsable en Amazon Ergo

Amazon Ergo se distribuye bajo la licencia Amazon Ergo Open-Weights License, vigente desde el 1 de diciembre de 2026. La licencia otorga permiso gratuito para usar, ejecutar, desplegar, modificar, ajustar, distribuir, sublicenciar y vender copias del modelo, sujeto a conservar el aviso de licencia y cumplir la Política de Uso Aceptable adjunta en el Anexo A.[4]

La licencia incluye un umbral comercial para proveedores de inferencia alojada: si un licenciatario o sus filiales operan un negocio de Modelo como Servicio (ofreciendo acceso mediante API de terceros o puntos de conexión alojados) con ingresos brutos agregados superiores a 20 millones de dólares en cualquier período consecutivo de 12 meses, se requiere un acuerdo escrito separado con Amazon. El uso interno, la investigación y el empleo de Ergo para impulsar funciones dentro de los propios productos del licenciatario quedan excluidos de esa cláusula.[4]

Según la ficha del modelo de AWS Bedrock y la AWS Responsible AI Service Card para Amazon Ergo 1.0, los despliegues gestionados en Bedrock operan con Retención Cero de Datos (ZDR) y Acceso Cero de Operadores (ZOA), lo que significa que las indicaciones y respuestas de los clientes no se almacenan ni se utilizan para entrenamiento. AWS señala que no todas las protecciones de la ficha de servicio se aplican cuando las organizaciones autoalojan pesos descargados de Hugging Face o despliegan variantes personalizadas mediante SageMaker AI, casos en los que la responsabilidad operativa recae en la organización que realiza el despliegue.[3][5]

## Preguntas frecuentes

### ¿Es Amazon Ergo completamente de código abierto?

Amazon Ergo es un modelo de pesos abiertos publicado bajo la licencia Amazon Ergo Open-Weights License en lugar de una licencia de código abierto aprobada por la OSI. Permite el uso, la modificación, la distribución y el despliegue comercial gratuitos, pero exige cumplir una Política de Uso Aceptable y suscribir un acuerdo escrito independiente para proveedores de Modelo como Servicio que superen los 20 millones de dólares en ingresos brutos anuales. [4]

### ¿Qué tamaño tiene Amazon Ergo y qué longitud de contexto admite?

Amazon Ergo es un transformador de mezcla de expertos con 1,1 billones de parámetros totales y 55.000 millones de parámetros activos por token (8 de 256 expertos enrutados más 1 experto compartido por capa). Admite una ventana de contexto de 1 millón de tokens y hasta 131.072 tokens de salida. [2][3]

### ¿Cuánto cuesta Amazon Ergo en Amazon Bedrock?

En Amazon Bedrock, Amazon Ergo-1.0 tiene un precio de 1,00 USD por millón de tokens de entrada y 3,00 USD por millón de tokens de salida en el nivel Global CRIS Standard, o 1,10 USD de entrada y 3,30 USD de salida en el nivel US CRIS Standard. Los costes de autoalojamiento dependen del hardware y la pila de inferencia del propio usuario. [3]

### ¿Por qué los documentos de Amazon indican dos fechas diferentes de corte de conocimiento para Amazon Ergo?

La ficha del modelo de AWS Bedrock indica mayo de 2026 como corte de conocimiento, mientras que la ficha de Amazon-FMR/Ergo en Hugging Face indica junio de 2026. Hasta el 2 de diciembre de 2026, Amazon no ha conciliado públicamente esa diferencia de un mes. [2][3]

## Frases citables

- Amazon Frontier Model Research anunció Amazon Ergo el 1 de diciembre de 2026, publicando pesos abiertos en Hugging Face y alojamiento gestionado en Amazon Bedrock. [1][2][3]
- Amazon Ergo utiliza una arquitectura MoE de 1,1 billones de parámetros totales y 55.000 millones activos, con contexto de 1 millón de tokens y un máximo de 131.072 tokens de salida. [2][3][6]
- Amazon Bedrock ofrece Amazon Ergo-1.0 a 1,00 USD por millón de tokens de entrada y 3,00 USD por millón de tokens de salida (Global CRIS) con Retención Cero de Datos y Acceso Cero de Operadores. [3][5]
- La licencia Amazon Ergo Open-Weights License permite el uso comercial y la distribución, pero requiere un acuerdo escrito independiente para proveedores de Modelo como Servicio con ingresos brutos superiores a 20 millones de dólares en 12 meses. [4]
- SGLang y Miles lanzaron soporte de inferencia y postentrenamiento por aprendizaje por refuerzo desde el día cero para Amazon Ergo en GPU NVIDIA Vera Rubin y Blackwell el 1 de diciembre de 2026. [6]
- La documentación de AWS Bedrock indica un corte de conocimiento de mayo de 2026 para Amazon Ergo-1.0, mientras que la ficha del modelo en Hugging Face indica junio de 2026. [3][2]

## Cronología

- 2026-12-01: Amazon Frontier Model Research anuncia Amazon Ergo (Ergo-1.0), publica pesos abiertos en Hugging Face, lanza inferencia gestionada en Amazon Bedrock y promulga la licencia Amazon Ergo Open-Weights License. [1][2][3][4]
- 2026-12-01: Los equipos de SGLang y Miles anuncian soporte de servicio y postentrenamiento por aprendizaje por refuerzo desde el día cero para Amazon Ergo en GPU NVIDIA Vera Rubin, GB300, B300 y B200. [6]

## Fuentes

1. Introducing Amazon Ergo: A fast, cost-effective open-weights model. Amazon Frontier Model Research (About Amazon). publicado 2026-12-01. https://www.aboutamazon.com/amazon-ergo (consultado 2026-12-02; tier 3: official site)
2. Amazon-FMR/Ergo Model Card. Hugging Face. publicado 2026-12-01. https://huggingface.co/Amazon-FMR/Ergo (consultado 2026-12-02; tier 3: official site)
3. Amazon Ergo-1.0 - Amazon Bedrock User Guide. Amazon Web Services. publicado 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html (consultado 2026-12-02; tier 3: official site)
4. Amazon Ergo Open-Weights License. Amazon Web Services. publicado 2026-12-01. https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html (consultado 2026-12-02; tier 3: official site)
5. AWS AI Service Card: Amazon Ergo 1.0. Amazon Web Services. publicado 2026-12-01. https://docs.aws.amazon.com/ai/responsible-ai/amazon-ergo/overview.html (consultado 2026-12-02; tier 3: official site)
6. SGLang and Miles Add Day-0 Support for Amazon Ergo. LMSYS Org. publicado 2026-12-01. https://www.lmsys.org/blog/2026-12-01-amazon-ergo (consultado 2026-12-02; tier 2: academic or news)
7. Amazon releases its first open-weight model, Ergo, to protect enterprise 'exhaust'. TechCrunch. publicado 2026-12-01. https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/ (consultado 2026-12-02; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Amazon Ergo." Versión 2982be93, 2026-12-02. https://mimirwiki.com/es/wiki/amazon-ergo
