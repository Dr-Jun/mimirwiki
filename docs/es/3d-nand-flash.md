---
title: "Memoria flash NAND 3D"
subtitle: "Arquitectura de memoria flash no volátil que apila las celdas verticalmente para aumentar la densidad de almacenamiento"
canonical_url: https://mimirwiki.com/es/wiki/3d-nand-flash
language: es
page_class: concept
revision_sha256: cfff147629351c0c7fcbb6219455d73f3a79820969918f631c1922c092e73597
date_modified: 2026-11-30
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 6
alternates:
  md: https://mimirwiki.com/es/wiki/3d-nand-flash.md
  txt: https://mimirwiki.com/es/wiki/3d-nand-flash.txt
  json: https://mimirwiki.com/es/wiki/3d-nand-flash.json
  jsonld: https://mimirwiki.com/es/wiki/3d-nand-flash.jsonld
translations:
  en: https://mimirwiki.com/wiki/3d-nand-flash
  ko: https://mimirwiki.com/ko/wiki/3d-nand-flash
  ja: https://mimirwiki.com/ja/wiki/3d-nand-flash
  zh: https://mimirwiki.com/zh/wiki/3d-nand-flash
  de: https://mimirwiki.com/de/wiki/3d-nand-flash
  fr: https://mimirwiki.com/fr/wiki/3d-nand-flash
  pt: https://mimirwiki.com/pt/wiki/3d-nand-flash
  ru: https://mimirwiki.com/ru/wiki/3d-nand-flash
  it: https://mimirwiki.com/it/wiki/3d-nand-flash
  hi: https://mimirwiki.com/hi/wiki/3d-nand-flash
  ar: https://mimirwiki.com/ar/wiki/3d-nand-flash
---

# Memoria flash NAND 3D

> La memoria flash NAND 3D apila celdas verticalmente para aumentar la densidad de almacenamiento por unidad de superficie. Entre los productos comerciales están los SSD cliente QLC de 321 capas de SK hynix (1 TB y 2 TB). El programa preliminar de la ISSCC 2027 recoge investigaciones de SK hynix sobre memorias de 375 capas, de Samsung sobre memorias de 5XX capas y de Solidigm sobre memorias PLC de 240 capas.

La memoria flash NAND 3D es una arquitectura de memoria semiconductora no volátil que apila las celdas verticalmente en decenas o cientos de capas, en lugar de limitarse a reducir su tamaño en dos dimensiones. Entre los principales fabricantes, Samsung Electronics, SK hynix, KIOXIA y Solidigm combinan el apilamiento vertical con esquemas de almacenamiento de varios bits por celda, como TLC (3 bits por celda), QLC (4 bits por celda) y PLC (5 bits por celda), para aumentar la densidad de bits de las unidades de estado sólido (SSD) destinadas a equipos cliente y centros de datos de inteligencia artificial (IA). A fecha del 30 de noviembre de 2026, la actividad del sector abarca tanto suministros comerciales, como los SSD cliente QLC de 321 capas de SK hynix, como trabajos de investigación incluidos en el programa preliminar de la ISSCC 2027.

**También conocido como:** 3D NAND, V-NAND, BiCS FLASH

## Datos clave

- **Tipo de memoria:** Memoria flash NAND no volátil con celdas apiladas verticalmente [6]
- **Esquemas de almacenamiento por celda:** SLC (1 bit), MLC (2 bits), TLC (3 bits), QLC (4 bits), PLC (5 bits) [3]
- **Suministro de QLC de 321 capas de SK hynix:** SSD cliente PQC21 (1 TB y 2 TB), suministrado a Dell desde abril de 2026 (al 2026-11-30) [3]
- **Trabajos de la sesión 30 de la ISSCC 2027:** SK hynix: 375 capas; Samsung: 5XX capas; Solidigm: PLC de 240 capas (al 2026-11-23) [1]
- **Cuota prevista de QLC en los SSD cliente:** IDC prevé un aumento del 22 % en 2025 al 61 % en 2027 (al 2026-04-08) [3]

## Datos básicos

- **Clase de tecnología:** Memoria flash 3D no volátil [6]
- **Uno de los primeros lanzamientos en 3D (KIOXIA):** BiCS FLASH se presentó en 2007 [6]
- **Principales fabricantes:** Samsung Electronics, SK hynix, KIOXIA, Solidigm [1]
- **Bits por celda según el tipo:** 1 (SLC), 2 (MLC), 3 (TLC), 4 (QLC), 5 (PLC) [3]
- **Conferencia de referencia:** IEEE ISSCC 2027 (sesión 30, 17 de febrero de 2027) [1]
- **Ejemplo de producto comercial QLC:** PQC21 de SK hynix (QLC de 321 capas, 1 TB y 2 TB) [3]

## Apilamiento vertical, bits por celda y capacidad de los SSD con memoria flash NAND 3D

La memoria flash NAND 3D aumenta la densidad de almacenamiento mediante el apilamiento vertical de celdas y la reducción de sus dimensiones laterales, un concepto que KIOXIA introdujo con BiCS FLASH en 2007.[6] En el diseño de memorias flash se distinguen tres aspectos. El número de capas indica cuántos niveles de celdas se apilan en un dado semiconductor. Los bits por celda indican cuántos bits de datos almacena cada celda. La capacidad de una unidad de estado sólido (SSD) corresponde al almacenamiento total de la unidad, que integra varios dados NAND, un controlador y firmware.[1][3]

La documentación técnica de SK hynix clasifica las celdas NAND en celdas de un nivel (SLC, 1 bit), de varios niveles (MLC, 2 bits), de nivel triple (TLC, 3 bits), de nivel cuádruple (QLC, 4 bits) y de nivel quíntuple (PLC, 5 bits).[3] Al aumentar los bits por celda se pueden almacenar más datos en el mismo volumen físico. Para mejorar el rendimiento de escritura, técnicas como la caché SLC escriben temporalmente los datos entrantes en modo de 1 bit por celda antes de transferirlos a celdas de mayor densidad.[3]

## Trabajos sobre memoria flash NAND 3D en el programa preliminar de la ISSCC 2027

El programa preliminar de la ISSCC 2027, fechado el 23 de noviembre de 2026, enumera cuatro trabajos de investigación sobre NAND 3D en la sesión 30 («Memorias NAND 3D y RRAM»), prevista para el 17 de febrero de 2027.[1] Se trata de presentaciones de investigación en una conferencia académica, no de anuncios que confirmen la producción comercial en masa.[1]

- **Trabajo 30.1 (SK hynix)**: Memoria flash NAND 3D de 375 capas y 1 Tb, con 3 bits por celda (TLC), una velocidad de entrada/salida de 4,8 Gb/s y una mejora del 60 % en la eficiencia energética.[1]
- **Trabajo 30.2 (KIOXIA)**: Memoria flash 3D SLC de 128 Gb (1 bit por celda), con tamaños de página seleccionables de 8 kB, 4 kB y 1 kB y una eficiencia energética de 4,4 millones de IOPS por vatio.[1]
- **Trabajo 30.3 (Samsung Electronics)**: Memoria flash NAND 3D de 5XX capas y 1,5 Tb, con 3 bits por celda y unión de obleas (WF-Bonding), una densidad de 42 Gb/mm², una velocidad de escritura de 290 MB/s y una velocidad de entrada/salida de 6,8 Gb/s por pin.[1]
- **Trabajo 30.4 (Solidigm)**: Memoria flash NAND 3D de puerta flotante, con 240 capas, 2,5 Tb y 5 bits por celda (PLC), que alcanza una densidad de 31 Gb/mm² para su uso en SSD de infraestructura a hiperescala.[1]

## Suministro comercial de memoria flash NAND 3D y planes para la infraestructura de IA

Además de los trabajos presentados en conferencias, los proveedores de memoria publican hitos comerciales de sus productos y planes de desarrollo de sistemas para cargas de trabajo de IA.[2][3][4][5] El 8 de abril de 2026, SK hynix anunció el suministro a gran escala a Dell Technologies de su SSD cliente PQC21, basado en memoria NAND QLC de 321 capas y disponible en capacidades de 1 TB y 2 TB. La empresa citó previsiones de IDC según las cuales la cuota de QLC en el mercado mundial de SSD cliente aumentará del 22 % en 2025 al 61 % en 2027.[3]

En FMS 2026 (Future of Memory and Storage, celebrado del 4 al 6 de agosto de 2026 en Santa Clara, California), Samsung Electronics expuso su visión de la arquitectura de memoria 3D, que abarca zHBM, zNAND-O y V10 BV-NAND. La propuesta aborda el aumento de la longitud del contexto en IA, el crecimiento de la caché de claves y valores (KV) y los cuellos de botella energéticos asociados a la transferencia de datos.[2] En el comunicado de resultados del tercer trimestre de 2026, publicado el 28 de octubre de ese año, SK hynix también informó de que había dejado de evaluar una posible salida a bolsa de Solidigm y de que estaba ampliando su oferta de memorias de alto valor añadido para servidores.[5]

## Alcance de la información sobre la memoria flash NAND 3D y detalles pendientes de confirmación

Las especificaciones técnicas de este artículo sobre la memoria flash NAND 3D se basan en el programa preliminar de la ISSCC 2027, fechado el 23 de noviembre de 2026, y en las comunicaciones oficiales de Samsung Electronics, SK hynix y KIOXIA, verificadas el 30 de noviembre de 2026.[1][2][3][4][5][6] Quedan por confirmar las posibles revisiones de los trabajos de la ISSCC 2027 antes de su presentación, así como los plazos de producción en masa, los rendimientos de fabricación y los precios comerciales de los dispositivos de 375 capas, de 5XX capas y de los dispositivos PLC de 240 capas.[1]

## Preguntas frecuentes

### ¿En qué se diferencian el número de capas, los bits por celda y la capacidad de un SSD con memoria flash NAND 3D?

El número de capas indica cuántos niveles de celdas de memoria se apilan verticalmente en un solo chip. Los bits por celda indican cuántos bits almacena cada celda, por ejemplo, 3 en TLC o 4 en QLC. La capacidad del SSD es el almacenamiento total de la unidad, que integra varios dados NAND y un controlador. [1][3]

### ¿Qué trabajos sobre NAND 3D figuran en el programa preliminar de la ISSCC 2027?

La sesión 30 del programa preliminar de la ISSCC 2027 incluye trabajos de SK hynix sobre una memoria TLC de 375 capas y 1 Tb, de KIOXIA sobre una memoria SLC de 128 Gb, de Samsung Electronics sobre una memoria TLC de 5XX capas y 1,5 Tb con unión de obleas y de Solidigm sobre una memoria PLC de 240 capas y 2,5 Tb. [1]

### ¿Los trabajos sobre NAND 3D de la ISSCC 2027 equivalen a anuncios de producción en masa?

No. El programa preliminar de la ISSCC 2027 recoge trabajos de investigación que se presentarán en febrero de 2027. Los anuncios de suministro comercial son independientes, como el de SK hynix sobre los envíos de abril de 2026 de sus SSD cliente PQC21 con memoria QLC de 321 capas. [1][3]

### ¿Qué es la caché SLC en los SSD con memoria NAND 3D QLC?

La caché SLC configura temporalmente una parte de la memoria NAND flash de varios bits de un SSD para que funcione a 1 bit por celda (modo SLC). De este modo, los datos entrantes se escriben con rapidez y después se trasladan al almacenamiento QLC de mayor densidad. [3]

## Frases citables

- KIOXIA lanzó en 2007 la memoria flash 3D BiCS FLASH, basada en el apilamiento vertical de celdas y la reducción de sus dimensiones laterales. [6]
- Las celdas de memoria flash NAND se clasifican por el número de bits que almacenan en SLC (1 bit), MLC (2 bits), TLC (3 bits), QLC (4 bits) y PLC (5 bits). [3]
- En abril de 2026, SK hynix comenzó a suministrar a Dell Technologies su SSD cliente PQC21 con memoria NAND QLC de 321 capas, en capacidades de 1 TB y 2 TB. [3]
- En FMS 2026, celebrado en agosto de 2026, Samsung Electronics presentó su plan de desarrollo para la arquitectura de memoria 3D, que incluye zHBM, zNAND-O y V10 BV-NAND. [2]
- El programa preliminar de la ISSCC 2027 incluye en la sesión 30 trabajos de SK hynix (TLC de 375 capas), Samsung Electronics (TLC de 5XX capas con unión de obleas), KIOXIA (SLC de 128 Gb) y Solidigm (PLC de 240 capas). [1]

## Cronología

- 2007: KIOXIA presenta la memoria flash 3D BiCS FLASH, basada en el apilamiento vertical de celdas. [6]
- 2026-04-08: SK hynix anuncia el suministro a Dell Technologies de su SSD cliente PQC21 con memoria QLC de 321 capas, en capacidades de 1 TB y 2 TB. [3]
- 2026-08-04: Samsung Electronics presenta en FMS 2026 su visión de la arquitectura de memoria 3D, que incluye zNAND-O y V10 BV-NAND. [2]
- 2026-11-23: La ISSCC 2027 publica su programa preliminar, que incluye trabajos sobre memorias NAND 3D de 375 capas de SK hynix, de 5XX capas de Samsung y de tipo PLC de 240 capas de Solidigm. [1]

## Fuentes

1. ISSCC 2027 Advance Program (PDF). IEEE ISSCC. publicado 2026-11-23. https://submissions.mirasmart.com/ISSCC2027/PDF/ISSCC2027AdvanceProgram.pdf (consultado 2026-11-30; tier 2: academic or news)
2. Samsung Presents Its Vision for Next-Generation AI Infrastructure with 3D Memory Architecture at FMS 2026. Samsung Semiconductor Global. publicado 2026-08-12. https://semiconductor.samsung.com/news-events/tech-blog/samsung-presents-its-vision-for-next-generation-ai-infrastructure-with-3d-memory-architecture-at-fms-2026/ (consultado 2026-11-30; tier 3: official site)
3. SK hynix Begins Supply of 321-layer QLC NAND cSSD, Reinforcing AI PC Storage Leadership. SK hynix Newsroom. https://news.skhynix.com/en/begin-supply-321-layer-qlc-nand-cssd/ (consultado 2026-11-30; tier 3: official site)
4. Samsung Electronics Investor Presentation: Memory Business 2026 V2 (PDF). Samsung Electronics. https://images.samsung.com/kdp/ir/business-introduction/Samsung_Investor_Presentation_Memory_2026_V2.pdf (consultado 2026-11-30; tier 3: official site)
5. SK hynix Announces 3Q26 Financial Results. SK hynix Newsroom. https://news.skhynix.com/en/q3-2026-business-results/ (consultado 2026-11-30; tier 3: official site)
6. 3D Flash Memory BiCS FLASH. KIOXIA Corporation. https://www.kioxia.com/en-jp/business/memory/bics.html (consultado 2026-11-30; tier 3: official site)

## Citar esta página

Mimirwiki. "Memoria flash NAND 3D." Versión cfff1476, 2026-11-30. https://mimirwiki.com/es/wiki/3d-nand-flash
