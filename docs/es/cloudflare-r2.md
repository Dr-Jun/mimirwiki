---
title: "Cloudflare R2"
subtitle: "Servicio gestionado de almacenamiento de objetos de Cloudflare, compatible con S3 y sin cargos por transferencia de salida"
canonical_url: https://mimirwiki.com/es/wiki/cloudflare-r2
language: es
page_class: entity
revision_sha256: 170fd994f3d00ef9eaa6cde10da2b3bf163caba1f1d809b59c8294359729e3c4
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/es/wiki/cloudflare-r2.md
  txt: https://mimirwiki.com/es/wiki/cloudflare-r2.txt
  json: https://mimirwiki.com/es/wiki/cloudflare-r2.json
  jsonld: https://mimirwiki.com/es/wiki/cloudflare-r2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-r2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-r2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-r2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-r2
  de: https://mimirwiki.com/de/wiki/cloudflare-r2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-r2
  pt: https://mimirwiki.com/pt/wiki/cloudflare-r2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-r2
  it: https://mimirwiki.com/it/wiki/cloudflare-r2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-r2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-r2
---

# Cloudflare R2

> Cloudflare anunció R2 el 28 de septiembre de 2021 y lo puso en disponibilidad general el 21 de septiembre de 2022. Este servicio gestionado almacena objetos en contenedores accesibles mediante una API compatible con Amazon S3 o enlaces nativos de Cloudflare Workers. Cobra por el volumen almacenado, las operaciones de clase A y B y la recuperación de datos en la clase de acceso poco frecuente. La transferencia de salida a Internet es gratuita. Las operaciones directas sobre objetos tienen consistencia fuerte a escala mundial.

Cloudflare R2 es un servicio gestionado de almacenamiento distribuido de objetos que guarda datos no estructurados en contenedores (buckets). Ofrece una API compatible con Amazon S3 y enlaces nativos (bindings) para Cloudflare Workers, sin cargos por transferencia de datos saliente a Internet.

**También conocido como:** R2, Cloudflare R2 Storage

## Datos clave

- **Proveedor:** Cloudflare [1]
- **Anuncio / disponibilidad general:** 28 de septiembre de 2021 / 21 de septiembre de 2022 [2]
- **Tarifa de transferencia de salida:** Gratuita (0 USD) [4]
- **Tarifa de almacenamiento estándar:** 0,015 USD por GB al mes [4]
- **Tarifa de acceso poco frecuente:** 0,01 USD por GB al mes + 0,01 USD por GB recuperado [4]
- **Modelo de consistencia:** Consistencia fuerte a escala mundial para las operaciones directas [7]

## Datos básicos

- **Categoría:** Almacenamiento de objetos en la nube [3]
- **Desarrollador:** Cloudflare, Inc. [1]
- **Interfaces:** API compatible con S3 y enlace de R2 para Cloudflare Workers [5]
- **Operaciones de clase A (estándar):** 4,50 USD por millón de solicitudes de modificación [4]
- **Operaciones de clase B (estándar):** 0,36 USD por millón de solicitudes de lectura [4]
- **Clases de almacenamiento:** Estándar (Standard) y acceso poco frecuente (Infrequent Access) [9]

## Descripción e historia del servicio

Cloudflare anunció R2 Object Storage el 28 de septiembre de 2021 como alternativa a los servicios de almacenamiento de objetos en la nube que cobran tarifas elevadas por la transferencia de datos saliente (egress). El servicio alcanzó la disponibilidad general el 21 de septiembre de 2022.[1][2]

R2 organiza los datos no estructurados en contenedores y objetos y se integra directamente con la red mundial de Cloudflare. Esto permite a las aplicaciones servir recursos, copias de seguridad, conjuntos de datos y archivos de aplicación sin cargos por gigabyte transferido a Internet.[3][4]

## Tarifas y clases de almacenamiento

La transferencia de datos saliente a Internet es gratuita en todas las clases de almacenamiento. Cloudflare R2 factura por el volumen almacenado cada mes y distingue dos clases de solicitudes: las operaciones de clase A, que agrupan acciones como la carga y el listado de objetos, y las de clase B, que corresponden a acciones de lectura.[4]

Según la documentación de precios de Cloudflare, actualizada el 30 de octubre de 2026, el **almacenamiento estándar** cuesta 0,015 USD por GB al mes, 4,50 USD por millón de operaciones de clase A y 0,36 USD por millón de operaciones de clase B. Esta clase no tiene cargos por recuperación. El **almacenamiento de acceso poco frecuente** cuesta 0,01 USD por GB al mes, con tarifas de 9,00 USD por millón de operaciones de clase A y 0,90 USD por millón de operaciones de clase B, además de un cargo de procesamiento por recuperación de datos de 0,01 USD por GB.[4][9] Los primeros 100.000 contenedores de cada cuenta están incluidos. Cada contenedor adicional cuesta 0,10 USD al mes.[4]

## Compatibilidad con la API de S3 y enlaces para Workers

Los desarrolladores pueden acceder a R2 mediante una API HTTP compatible con Amazon S3, con los SDK y las herramientas existentes de S3, o directamente desde Cloudflare Workers mediante enlaces nativos a los contenedores de R2.[3][5][6]

La tabla de compatibilidad de Cloudflare indica que el grado de compatibilidad varía según la operación y la cabecera de S3. Por ello, al migrar una aplicación desde AWS S3 conviene comprobar las funciones específicas que utiliza.[5] Los enlaces de Workers permiten llamar directamente desde código sin servidor a métodos de baja latencia como `get`, `put`, `delete`, `head` y `list`.[6]

## Consistencia fuerte y caché de contenedores públicos

Las operaciones directas sobre contenedores y objetos de R2 tienen consistencia fuerte a escala mundial. Cuando se completa correctamente una escritura, una actualización o una eliminación, las lecturas directas posteriores reflejan de inmediato el estado más reciente en todo el mundo. En un sistema con consistencia eventual, esas lecturas podrían devolver temporalmente datos desactualizados.[7]

Si se habilita el acceso público a un contenedor mediante un dominio personalizado con la caché de Cloudflare activada delante de R2, los nodos perimetrales pueden seguir sirviendo una respuesta almacenada hasta que esta caduque o se purgue la caché.[7][8] La factura total y los costes de migración dependen de la clase de almacenamiento empleada, de la proporción de cada tipo de solicitud y de las tarifas de transferencia de salida de los proveedores externos.[4][9]

## Preguntas frecuentes

### ¿Qué cobra Cloudflare R2 si la transferencia de salida es gratuita?

R2 cobra por el volumen almacenado (0,015 USD por GB al mes en la clase estándar y 0,01 USD por GB al mes en la de acceso poco frecuente), las solicitudes de modificación de clase A y las de lectura de clase B. En la clase de acceso poco frecuente también cobra 0,01 USD por GB recuperado. [4][9]

### ¿Es Cloudflare R2 compatible con todas las funciones de la API de Amazon S3?

No. R2 ofrece una API compatible con S3 para las operaciones habituales sobre contenedores y objetos. La tabla de compatibilidad de Cloudflare detalla las diferencias por operación y por cabecera. [5]

### ¿Cómo funciona la consistencia de R2 con los contenedores públicos?

Las lecturas y escrituras directas en R2 tienen consistencia fuerte a escala mundial. Si se sirve un contenedor público mediante un dominio personalizado con la caché activada, las respuestas almacenadas pueden seguir sirviéndose hasta que caduquen o se purgue la caché. [7][8]

### ¿Cómo se conecta Cloudflare Workers a R2?

Cloudflare Workers puede acceder directamente a los contenedores de R2 mediante enlaces nativos y métodos como `get`, `put`, `delete`, `head` y `list`, sin pasar por la capa de firma de solicitudes HTTP de S3. [6]

## Frases citables

- Cloudflare anunció R2 el 28 de septiembre de 2021 y lo puso en disponibilidad general el 21 de septiembre de 2022. [1][2]
- Cloudflare R2 ofrece transferencia de salida a Internet gratuita y cobra por el almacenamiento (0,015 USD por GB al mes en la clase estándar y 0,01 USD por GB al mes en la de acceso poco frecuente), las operaciones de clase A y B y la recuperación de datos en la clase de acceso poco frecuente (0,01 USD por GB). [4][9]
- R2 ofrece una API compatible con Amazon S3, con límites de compatibilidad que dependen de la operación y la cabecera, además de enlaces nativos a sus contenedores para Cloudflare Workers. [5][6]
- Las operaciones directas sobre objetos de R2 tienen consistencia fuerte a escala mundial. Si se activa la caché de la red de distribución de contenidos (CDN) delante de un contenedor público, las respuestas almacenadas pueden seguir sirviéndose hasta que caduquen o se purgue la caché. [7][8]

## Cronología

- 2021-09-28: Cloudflare anuncia R2 Object Storage con transferencia de datos saliente gratuita. [1]
- 2022-09-21: Cloudflare R2 alcanza la disponibilidad general. [2]
- 2026-04-21: Cloudflare actualiza la documentación sobre las clases de almacenamiento estándar y de acceso poco frecuente. [9]
- 2026-10-30: Cloudflare actualiza la documentación de precios de R2: 0,015 USD por GB al mes en la clase estándar, 0,01 USD por GB al mes en la de acceso poco frecuente y transferencia de salida gratuita. [4]

## Fuentes

1. Introducing Cloudflare R2 Storage: Rapid and Reliable Object Storage, Minus the Egress Fees. Cloudflare Blog. publicado 2021-09-28. https://blog.cloudflare.com/introducing-r2-object-storage/ (consultado 2026-12-04; tier 3: official site)
2. Cloudflare R2 Storage is Now Generally Available. Cloudflare Blog. publicado 2022-09-21. https://blog.cloudflare.com/r2-ga/ (consultado 2026-12-04; tier 3: official site)
3. Cloudflare R2 Overview. Cloudflare Docs. publicado 2026-10-01. https://developers.cloudflare.com/r2/ (consultado 2026-12-04; tier 3: official site)
4. Cloudflare R2 Pricing. Cloudflare Docs. publicado 2026-10-30. https://developers.cloudflare.com/r2/pricing/ (consultado 2026-12-04; tier 3: official site)
5. S3 API Compatibility. Cloudflare Docs. publicado 2026-11-10. https://developers.cloudflare.com/r2/api/s3/api/ (consultado 2026-12-04; tier 3: official site)
6. Workers API Reference for R2. Cloudflare Docs. publicado 2026-11-30. https://developers.cloudflare.com/r2/api/workers/workers-api-reference/ (consultado 2026-12-04; tier 3: official site)
7. R2 Consistency Model. Cloudflare Docs. publicado 2026-11-10. https://developers.cloudflare.com/r2/reference/consistency/ (consultado 2026-12-04; tier 3: official site)
8. Public Buckets. Cloudflare Docs. publicado 2026-11-12. https://developers.cloudflare.com/r2/buckets/public-buckets/ (consultado 2026-12-04; tier 3: official site)
9. Storage Classes (Standard and Infrequent Access). Cloudflare Docs. publicado 2026-04-21. https://developers.cloudflare.com/r2/buckets/storage-classes/ (consultado 2026-12-04; tier 3: official site)

## Citar esta página

Mimirwiki. "Cloudflare R2." Versión 170fd994, 2026-12-04. https://mimirwiki.com/es/wiki/cloudflare-r2
