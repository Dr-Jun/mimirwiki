---
title: "Mistral Crash Dynamics (Crashtral)"
subtitle: "Modelo fundacional de física de Mistral AI para simular impactos frontales en vehículos completos"
canonical_url: https://mimirwiki.com/es/wiki/mistral-crashtral
language: es
page_class: entity
revision_sha256: 2252c6d0dc7339052320703c8c35c94105ccf4373d16d25407987cebe69b783e
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/mistral-crashtral.md
  txt: https://mimirwiki.com/es/wiki/mistral-crashtral.txt
  json: https://mimirwiki.com/es/wiki/mistral-crashtral.json
  jsonld: https://mimirwiki.com/es/wiki/mistral-crashtral.jsonld
translations:
  en: https://mimirwiki.com/wiki/mistral-crashtral
  ko: https://mimirwiki.com/ko/wiki/mistral-crashtral
  ja: https://mimirwiki.com/ja/wiki/mistral-crashtral
  zh: https://mimirwiki.com/zh/wiki/mistral-crashtral
  de: https://mimirwiki.com/de/wiki/mistral-crashtral
  fr: https://mimirwiki.com/fr/wiki/mistral-crashtral
  pt: https://mimirwiki.com/pt/wiki/mistral-crashtral
  ru: https://mimirwiki.com/ru/wiki/mistral-crashtral
  it: https://mimirwiki.com/it/wiki/mistral-crashtral
  hi: https://mimirwiki.com/hi/wiki/mistral-crashtral
  ar: https://mimirwiki.com/ar/wiki/mistral-crashtral
---

# Mistral Crash Dynamics (Crashtral)

> Mistral Crash Dynamics, también conocido como Crashtral, es el primer modelo fundacional de física de Mistral AI y forma parte de la familia de modelos especializados Forged, junto con Timestral y Clipstral. Se anunció el 3 de diciembre de 2026 como versión preliminar, acompañado de un artículo en arXiv (2612.04257v1). Predice en segundos la evolución de la deformación estructural de un vehículo completo durante un impacto frontal y generaliza la física de los impactos a distintos vehículos. La publicación de sus pesos abiertos en Hugging Face está prevista para enero de 2027.

Mistral Crash Dynamics (Crashtral) es el primer modelo fundacional de física de Mistral AI. Predice la deformación estructural de vehículos completos en simulaciones de impacto frontal.

**También conocido como:** Crashtral, Mistral Crash Dynamics, mistral-crash-dynamics-1.5b

## Datos clave

- **Desarrollador:** Mistral AI [2]
- **Familia de modelos:** Modelos Forged de Mistral [2]
- **Fecha del anuncio:** 3 de diciembre de 2026 (versión preliminar) [2]
- **Artículo de investigación:** arXiv:2612.04257v1 (2 de diciembre de 2026) [5]
- **Arquitectura:** Transformador multiescala Armadillo [5]
- **Publicación de los pesos abiertos:** Prevista para enero de 2027 en Hugging Face [2]

## Datos básicos

- **Categoría:** Modelo fundacional de física [2]
- **Tamaño indicado:** 1.500 millones de parámetros (ficha de la versión preliminar) [3]
- **Tarea principal:** Predicción de la deformación de un vehículo completo durante un impacto frontal [2]
- **Datos de entrenamiento:** Simulaciones de impactos mediante análisis por elementos finitos (FEA) [5]
- **Eficiencia de adaptación:** Entre 6,8 y 27 veces menos simulaciones para vehículos nuevos [5]
- **Estado de certificación:** Versión preliminar para investigación e ingeniería. No constituye un ensayo reglamentario. [6]

## Descripción general y familia de modelos Forged

Mistral Crash Dynamics (Crashtral) es el primer modelo fundacional de física de Mistral AI. La empresa lo presentó el 3 de diciembre de 2026 como parte de su familia de modelos especializados Forged, junto con Timestral y Clipstral.[1][2] Mistral AI orientó el modelo a equipos de ingeniería automotriz e industrial que buscan sistemas de IA soberana capaces de modelizar el comportamiento físico de sus productos y proteger su propiedad intelectual.[2]

Crashtral se anunció como versión preliminar y figura en los catálogos de seguimiento de modelos con 1.500 millones de parámetros. Predice en segundos cómo se deforma con el tiempo la estructura de un vehículo completo durante un impacto frontal, un cálculo que lleva horas con los métodos de resolución convencionales.[2][3][4] Mistral AI declaró que publicará los pesos abiertos en Hugging Face en enero de 2027.[2]

## Arquitectura Armadillo y generalización de las simulaciones por elementos finitos

En el artículo técnico «Crashtral: A Foundation Model for Full-Vehicle Crash Simulation» (arXiv:2612.04257v1, publicado el 2 de diciembre de 2026), los investigadores de Mistral describen la arquitectura Armadillo, un transformador multiescala que opera sobre parches geodésicos codificados como tokens a partir de elementos de la malla, piezas y conectores del vehículo.[5]

El modelo se entrenó con un conjunto de simulaciones de impactos de vehículos completos mediante análisis por elementos finitos (FEA). Presenta leyes de escalado para distintas geometrías y generaliza el comportamiento físico durante un impacto a vehículos que no se incluyeron en el entrenamiento.[2][5] Según el artículo, el ajuste fino de Crashtral requiere entre 6,8 y 27 veces menos simulaciones para adaptarse a nuevos diseños de vehículos y permite evaluar métricas de resistencia al impacto, como el pulso de choque y la intrusión en el habitáculo.[5]

## Relación con los ensayos físicos de choque y cuestiones pendientes

Crashtral se orienta a las primeras etapas de la simulación en ingeniería. Las calificaciones de seguridad de los vehículos en condiciones reales y la verificación del cumplimiento normativo siguen basándose en ensayos físicos de choque estandarizados, como las evaluaciones de impacto frontal y de solapamiento moderado que realizan organizaciones como el Insurance Institute for Highway Safety (IIHS).[6][7] Los protocolos del IIHS sirven de referencia para los ensayos de impacto frontal y no constituyen una validación ni una certificación oficial de Crashtral.[6][7]

Al 4 de diciembre de 2026, aún no se habían publicado los pesos abiertos de Crashtral, la licencia de software exacta, las condiciones de uso comercial ni los resultados de evaluaciones comparativas de ingeniería realizadas por terceros independientes.[2][3]

## Adopción empresarial y publicación de pesos abiertos en enero de 2027

Mistral AI vinculó Crashtral con su iniciativa empresarial Mistral Forge y señaló que, en 2026, diez empresas líderes de los sectores automotriz, aeroespacial, de semiconductores y manufacturero se asociaron con Mistral para aplicar la IA soberana a la ingeniería. Entre ellas figuraban cinco de las diez principales empresas industriales de Europa.[1][2]

Con la publicación de los pesos abiertos prevista para enero de 2027 en Hugging Face, Mistral busca que los equipos de ingeniería puedan probar y ajustar modelos de simulación de impactos de vehículos completos con geometrías propias sin exponer sus datos internos de diseño asistido por computadora (CAD) o de análisis por elementos finitos (FEA) a servicios externos en la nube.[2]

## Preguntas frecuentes

### ¿Qué hace Mistral Crash Dynamics (Crashtral)?

Crashtral es un modelo fundacional de física que predice en segundos cómo evoluciona la deformación estructural de un vehículo completo durante un impacto frontal. Se entrenó con datos de simulaciones de impactos mediante análisis por elementos finitos (FEA). [2][5]

### ¿Cuándo estarán disponibles públicamente los pesos de Crashtral?

El 3 de diciembre de 2026, Mistral AI anunció que Crashtral se encontraba en fase preliminar y que sus pesos abiertos se publicarían en Hugging Face en enero de 2027. [2]

### ¿Crashtral sustituye los ensayos físicos de choque que sustentan calificaciones como las del IIHS?

No. Crashtral es una versión preliminar de un modelo de simulación para ingeniería, concebido para agilizar el diseño de vehículos. Los ensayos físicos de choque estandarizados, como las evaluaciones de impacto frontal del IIHS, siguen siendo la referencia para calificar la seguridad en condiciones reales. [6][7]

### ¿Qué arquitectura neuronal utiliza Crashtral?

Según arXiv:2612.04257v1, Crashtral utiliza la arquitectura Armadillo, un transformador multiescala que opera sobre parches geodésicos codificados como tokens a partir de elementos de la malla, piezas y conectores del vehículo. [5]

## Frases citables

- El 3 de diciembre de 2026, Mistral AI anunció Mistral Crash Dynamics (Crashtral) como su primer modelo fundacional de física dentro de la familia de modelos Forged, con la publicación de sus pesos abiertos prevista para enero de 2027 en Hugging Face. [1][2][4]
- Crashtral utiliza el transformador multiescala Armadillo, que opera sobre parches geodésicos, y se entrenó con simulaciones de impactos mediante análisis por elementos finitos (FEA). Su ajuste fino requiere entre 6,8 y 27 veces menos simulaciones para adaptarse a vehículos nuevos. [5]
- Al 4 de diciembre de 2026, Crashtral se encontraba en fase preliminar y aún no se habían publicado sus pesos abiertos ni las condiciones definitivas de su licencia. El modelo carecía de certificación para sustituir ensayos físicos de seguridad como las evaluaciones de impacto frontal del IIHS. [2][3][6][7]
- Mistral AI informó de que, en 2026, diez empresas líderes de los sectores automotriz, aeroespacial, de semiconductores y manufacturero se asociaron con Mistral para aplicar la IA soberana a la ingeniería. [2]

## Cronología

- 2026-12-02: Investigadores de Mistral publican «Crashtral: A Foundation Model for Full-Vehicle Crash Simulation» en arXiv (2612.04257v1). [5]
- 2026-12-03: Mistral AI anuncia Mistral Crash Dynamics (Crashtral) como versión preliminar de su familia de modelos Forged. [1][2]
- 2027-01: Publicación prevista de los pesos abiertos de Crashtral en Hugging Face. [2]

## Fuentes

1. Mistral Forge - Build AI Models That Know Your Enterprise. Mistral AI. publicado 2026-12-03. https://mistral.ai/products/forge/ (consultado 2026-12-04; tier 3: official site)
2. Mistral Crash Dynamics (Crashtral): Physics Foundation Model. Mistral AI. publicado 2026-12-03. https://mistral.ai/news/mistral-crash-dynamics/ (consultado 2026-12-04; tier 3: official site)
3. Mistral Crash Dynamics (Crashtral) Specifications. LLM Reference. publicado 2026-12-03. https://www.llmreference.com/model/mistral-crash-dynamics-1.5b (consultado 2026-12-04; tier 2: academic or news)
4. Introducing Mistral Crash Dynamics. Mistral AI (YouTube). publicado 2026-12-03. https://www.youtube.com/watch?v=mx3PYbXOKj8 (consultado 2026-12-04; tier 3: official site)
5. Crashtral: A Foundation Model for Full-Vehicle Crash Simulation. arXiv. publicado 2026-12-02. https://arxiv.org/html/2612.04257v1 (consultado 2026-12-04; tier 2: academic or news)
6. About Our Tests (Background Reference on Real-World Crash Testing). Insurance Institute for Highway Safety (IIHS). publicado 2026-01-01. https://www.iihs.org/ratings/about-our-tests (consultado 2026-12-04; tier 2: academic or news)
7. Moderate Overlap Front Test (Background Reference on Frontal Impact Testing). Insurance Institute for Highway Safety (IIHS). publicado 2026-01-01. https://www.iihs.org/ratings/about-our-tests/moderate-overlap-front (consultado 2026-12-04; tier 2: academic or news)

## Citar esta página

Mimirwiki. "Mistral Crash Dynamics (Crashtral)." Versión 2252c6d0, 2026-12-04. https://mimirwiki.com/es/wiki/mistral-crashtral
