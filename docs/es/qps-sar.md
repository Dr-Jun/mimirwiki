---
title: "QPS-SAR"
subtitle: "Constelación de pequeños satélites de observación terrestre con radar de apertura sintética en banda X, desarrollada y operada por la empresa japonesa iQPS"
canonical_url: https://mimirwiki.com/es/wiki/qps-sar
language: es
page_class: entity
revision_sha256: 17e6164a9fb1f215eba09b336383f3f5ca0bdbe60c8dc396c432c57a3d0d31c9
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/es/wiki/qps-sar.md
  txt: https://mimirwiki.com/es/wiki/qps-sar.txt
  json: https://mimirwiki.com/es/wiki/qps-sar.json
  jsonld: https://mimirwiki.com/es/wiki/qps-sar.jsonld
translations:
  en: https://mimirwiki.com/wiki/qps-sar
  ko: https://mimirwiki.com/ko/wiki/qps-sar
  ja: https://mimirwiki.com/ja/wiki/qps-sar
  zh: https://mimirwiki.com/zh/wiki/qps-sar
  de: https://mimirwiki.com/de/wiki/qps-sar
  fr: https://mimirwiki.com/fr/wiki/qps-sar
  pt: https://mimirwiki.com/pt/wiki/qps-sar
  ru: https://mimirwiki.com/ru/wiki/qps-sar
  it: https://mimirwiki.com/it/wiki/qps-sar
  hi: https://mimirwiki.com/hi/wiki/qps-sar
  ar: https://mimirwiki.com/ar/wiki/qps-sar
---

# QPS-SAR

> Con una antena parabólica ligera, desplegable y patentada de 3,6 m y un radar de banda X de 9,6 GHz, los satélites QPS-SAR observan la Tierra de día y de noche, a través de las nubes, con una resolución de hasta 0,46 m en modo Spotlight. Tras los lanzamientos de 2026, entre ellos los de QPS-SAR-20 y QPS-SAR-19, iQPS prevé contar con 24 satélites para mayo de 2028 y ampliar la constelación para 2030 con el fin de ofrecer observaciones casi en tiempo real, a intervalos medios de 10 minutos.

QPS-SAR es una constelación de pequeños satélites de observación terrestre de la clase de 100 kg, equipados con radar de apertura sintética (SAR). La desarrolla y opera Institute for Q-shu Pioneers of Space, Inc. (iQPS), una empresa espacial japonesa fundada en 2005 y con sede en Fukuoka.

**También conocido como:** Q-shu Pioneers of Space SAR, Constelación SAR de iQPS, WADATSUMI-II (QPS-SAR-20)

## Datos clave

- **Frecuencia y potencia del radar:** 9,6 GHz (banda X), ancho de banda de hasta 600 MHz y potencia radiada de pico de 2000 W (al 2026-11-29) [6]
- **Antena desplegable:** 3,6 m de diámetro al desplegarse y unos 80 cm de diámetro por 15 cm de altura al plegarse (al 2026-11-29) [5]
- **Resolución nominal:** Modo Spotlight: 0,46 m × 0,46 m (7 km × 7 km). Modo Stripmap: 1,8 m × 0,46 m (14 km × 7 km) (al 2026-11-29) [6]
- **Objetivo de la constelación:** 24 satélites para mayo de 2028 y ampliación para 2030 con el objetivo de alcanzar un intervalo medio de observación de 10 minutos (al 2026-11-29) [4]

## Datos básicos

- **Operador:** Institute for Q-shu Pioneers of Space, Inc. (iQPS), Fukuoka, Japón [4]
- **Clase de satélite:** Satélite pequeño con radar SAR, de la clase de 100 kg [5]
- **Banda del radar:** 9,6 GHz (banda X), con polarización HH o VV [6]
- **Diámetro de la antena:** Antena desplegable de malla de 3,6 m de diámetro [5]
- **Modos de obtención de imágenes:** Modos Stripmap y Spotlight (ángulo de 15 a 50 grados respecto al nadir) [6]
- **Órbitas operativas:** Órbita heliosíncrona (SSO) y órbita inclinada [6]
- **Registro internacional:** Incluida en el programa OSCAR/Space de la Organización Meteorológica Mundial (2023 a 2031) [1]

## Tecnología y especificaciones del radar de apertura sintética de QPS-SAR

**QPS-SAR** obtiene imágenes mediante **radar de apertura sintética (SAR)** en lugar de cámaras ópticas. Emite ondas de radio de **9,6 GHz (banda X)** hacia la Tierra y reconstruye las imágenes a partir de la diferencia de fase de las señales reflejadas [5][6]. Como las ondas de radio atraviesan la nubosidad y no dependen de la luz solar, QPS-SAR puede observar la superficie de día y de noche, incluso con nubes o lluvia. También permite realizar análisis interferométricos para detectar pequeños desplazamientos de la superficie [5][6].

Los satélites SAR convencionales suelen pesar entre 1000 y 2000 kg. iQPS redujo el tamaño de QPS-SAR hasta situarlo en la **clase de 100 kg** (aproximadamente una vigésima parte del peso y una centésima parte del coste de los satélites SAR convencionales, según iQPS) gracias al diseño de una antena parabólica desplegable y patentada, de **3,6 m de diámetro**, que se pliega hasta ocupar unos **80 cm de diámetro y 15 cm de altura** [4][5]. Entre las principales especificaciones publicadas por iQPS figuran una potencia radiada de pico de **2000 W**, un ancho de banda de hasta **600 MHz**, polarización **HH o VV**, ángulos de observación de **15 a 50 grados** respecto al nadir, **modo Stripmap** (resolución de 1,8 m × 0,46 m en una escena de 14 km × 7 km) y **modo Spotlight** (resolución de 0,46 m × 0,46 m en una escena de 7 km × 7 km). Los productos de datos de los niveles 1.1 a 1.3 se entregan en formatos GeoTIFF y SICD mediante una consola que permite programar adquisiciones y consultar el archivo, con acceso por API [6].

## Arquitectura de la constelación QPS-SAR e inscripción en OSCAR/Space de la OMM

Dos profesores eméritos de la Universidad de Kyushu y un desarrollador de cohetes fundaron **iQPS** en **2005**. La empresa se apoyó en más de 20 años de experiencia en el desarrollo de satélites pequeños en Kyushu y colaboró con más de 25 empresas japonesas, entre ellas fabricantes de la prefectura de Fukuoka que suministraron las costillas de la antena, las piezas estructurales y la malla metálica [4][5].

La base de datos **OSCAR/Space** de la Organización Meteorológica Mundial registra el programa **Q-shu Pioneers of Space - Synthetic Aperture Radar (2023 a 2031)** y enumera los satélites del **QPS-SAR 5** al **QPS-SAR 20** [1]. Según iQPS, la empresa tiene previsto desplegar **24 satélites para mayo de 2028** y ampliar la constelación para **2030**, con satélites en órbitas heliosíncronas y en órbitas inclinadas propias, para ofrecer un **servicio de suministro de datos casi en tiempo real** capaz de observar ubicaciones seleccionadas en casi cualquier punto de la Tierra a intervalos medios de **10 minutos** [4][5][6].

## Lanzamientos de QPS-SAR en 2026 y primeras imágenes de QPS-SAR-20

En **noviembre de 2026**, iQPS alcanzó varios hitos operativos con el lanzador Electron de Rocket Lab [2][3][7]. El satélite **QPS-SAR-20**, apodado **WADATSUMI-II**, despegó en la misión **«The Sea God Surveys»** de Rocket Lab a las **01:41 JST del 3 de noviembre de 2026**, con destino a una **órbita de inclinación media a 575 km de altitud**. Se separó del lanzador unos 50 minutos después del despegue y estableció el primer contacto unos 30 minutos más tarde [3][4]. El **25 de noviembre de 2026**, iQPS publicó las siete **primeras imágenes en modo Spotlight** de QPS-SAR-20, captadas entre el 19 y el 24 de noviembre sobre Yakushima y Matsuyama (Japón), el Complejo de Lanzamiento 1 de Mahia y la playa de Mahia (Nueva Zelanda), Venecia (Italia), el volcán Mayón (Filipinas) y Sídney (Australia). Las imágenes alcanzaron una resolución proyectada sobre el terreno de **0,46 m en azimut** y de **0,36 m a 0,69 m en distancia**, incluso con nubes y lluvia [2].

Además del lanzamiento de QPS-SAR-20 el 3 de noviembre y de la publicación de sus primeras imágenes el día 25, iQPS programó y confirmó el lanzamiento y el despliegue de la antena de **QPS-SAR-19 (YAMATSUMI-II)** a mediados de noviembre de 2026. El **27 de noviembre de 2026**, Space.com informó de otro lanzamiento de un Electron de Rocket Lab, realizado el Día de Acción de Gracias (**«Night Owls Never Sleep»**, 26 de noviembre, hora del este de Estados Unidos), que puso en órbita otro satélite japonés [2][3][7].

## Alcance operativo de QPS-SAR y datos pendientes de confirmación

iQPS identifica seis entidades japonesas encargadas de gestionar la distribución comercial de datos SAR obtenidos por encargo o procedentes del archivo: SKY Perfect JSAT, Tellus Global, DigiOn, Nippon Koei, PASCO y el Centro de Tecnología de Teledetección de Japón (Remote Sensing Technology Center of Japan) [6]. Al **29 de noviembre de 2026**, las fuentes primarias públicas aún no confirmaban que los satélites recién lanzados hubieran completado toda su calibración en órbita ni indicaban las fechas exactas de entrada en servicio comercial de cada satélite o los intervalos de revisita verificados empíricamente para la constelación completa [1][2][4].

## Preguntas frecuentes

### ¿Cómo capta imágenes QPS-SAR de noche o a través de las nubes?

QPS-SAR utiliza un radar activo de apertura sintética (SAR) de banda X, a 9,6 GHz. El radar emite ondas de radio hacia la Tierra y forma imágenes a partir de la fase de las ondas reflejadas, lo que permite observar la superficie con independencia de la luz solar, la nubosidad o la lluvia. [5][6]

### ¿Cómo redujo iQPS un satélite SAR hasta la clase de 100 kg?

iQPS desarrolló una antena parabólica ligera, desplegable y patentada, de 3,6 m de diámetro. Para el lanzamiento se pliega hasta quedar en unos 80 cm de diámetro y 15 cm de altura. Una vez en órbita, se despliega por la acción de resortes. [5]

### ¿Qué resolución tienen las imágenes de QPS-SAR?

Según las especificaciones de iQPS, a 30 grados respecto al nadir, con una altitud de 525 km y un ancho de banda de 600 MHz, el modo Spotlight ofrece una resolución de 0,46 m × 0,46 m en una escena de 7 km × 7 km, y el modo Stripmap, una resolución de 1,8 m × 0,46 m en una escena de 14 km × 7 km. [6]

### ¿Qué anunció iQPS sobre QPS-SAR-20 en noviembre de 2026?

QPS-SAR-20 (WADATSUMI-II) despegó a bordo de un Electron de Rocket Lab el 3 de noviembre de 2026, hora de Japón (JST), y entró en una órbita de inclinación media. El 25 de noviembre, iQPS publicó sus siete primeras imágenes en modo Spotlight, tomadas en Japón, Nueva Zelanda, Italia, Filipinas y Australia. [2][3]

## Frases citables

- Los satélites QPS-SAR operan a 9,6 GHz (banda X), con un ancho de banda de hasta 600 MHz, una potencia radiada de pico de 2000 W y una antena desplegable de 3,6 m. [5][6]
- iQPS especifica para QPS-SAR una resolución de 0,46 m × 0,46 m en un área de 7 km × 7 km en modo Spotlight y de 1,8 m × 0,46 m en un área de 14 km × 7 km en modo Stripmap. [6]
- iQPS prevé contar con una constelación QPS-SAR de 24 satélites para mayo de 2028 y ampliarla para 2030 con el objetivo de alcanzar un intervalo medio de observación de 10 minutos. [4]
- QPS-SAR-20 (WADATSUMI-II) despegó a bordo de un Electron de Rocket Lab el 3 de noviembre de 2026, hora de Japón (JST), y sus siete primeras imágenes en modo Spotlight se publicaron el 25 de noviembre de 2026. [2][3]
- El registro OSCAR/Space de la Organización Meteorológica Mundial cataloga el programa de satélites QPS-SAR de iQPS y enumera los satélites del QPS-SAR 5 al QPS-SAR 20. [1]

## Cronología

- 2005: Dos profesores eméritos de la Universidad de Kyushu y un desarrollador de cohetes fundan Institute for Q-shu Pioneers of Space, Inc. (iQPS) en Fukuoka, Japón. [4]
- 2023: OSCAR/Space de la OMM registra el inicio de la serie operativa de satélites QPS-SAR con QPS-SAR 5 y QPS-SAR 6. [1]
- 2026-11-03: QPS-SAR-20 (WADATSUMI-II) despega a bordo de un Electron de Rocket Lab en la misión «The Sea God Surveys» y establece el primer contacto. [3]
- 2026-11-25: iQPS publica las siete primeras imágenes en modo Spotlight de QPS-SAR-20, captadas en Japón, Nueva Zelanda, Italia, Filipinas y Australia. [2]
- 2026-11-26: Space.com informa de que otro Electron de Rocket Lab despega el Día de Acción de Gracias en la misión «Night Owls Never Sleep» con un satélite japonés a bordo. [7]

## Fuentes

1. WMO OSCAR | Space Agency: iQPS. World Meteorological Organization (WMO). https://space.oscar.wmo.int/spaceagencies/view/iqps (consultado 2026-11-29; tier 1: government or public registry)
2. QPS-SAR-20 WADATSUMI-II's First Light Images. iQPS, Inc.. publicado 2026-11-25. https://i-qps.net/en/news/4193/ (consultado 2026-11-29; tier 3: official site)
3. QPS-SAR-20 'WADATSUMI-II' was launched and made the first communication successfully. iQPS, Inc.. publicado 2026-11-03. https://i-qps.net/en/news/4146/ (consultado 2026-11-29; tier 3: official site)
4. [UPDATE] 'The Sea God Surveys' Mission: QPS-SAR-20 Scheduled for Launch Aboard Rocket Lab's Electron. iQPS, Inc.. publicado 2026-10-13. https://i-qps.net/en/news/4118/ (consultado 2026-11-29; tier 3: official site)
5. Project | iQPS, Inc.. iQPS, Inc.. https://i-qps.net/en/project/ (consultado 2026-11-29; tier 3: official site)
6. Product | iQPS, Inc.. iQPS, Inc.. https://i-qps.net/en/product/ (consultado 2026-11-29; tier 3: official site)
7. Rocket Lab launches Japanese satellite into orbit in record-setting Thanksgiving Day liftoff. Space.com. publicado 2026-11-27. https://www.space.com/space-exploration/launches-spacecraft/rocket-lab-sending-japanese-satellite-to-orbit-on-thanksgiving-day-launch-watch-it-live (consultado 2026-11-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "QPS-SAR." Versión 17e6164a, 2026-11-29. https://mimirwiki.com/es/wiki/qps-sar
