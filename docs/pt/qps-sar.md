---
title: "QPS-SAR"
subtitle: "Constelação de pequenos satélites de observação da Terra com radar de abertura sintética em banda X, desenvolvida e operada pela empresa japonesa iQPS"
canonical_url: https://mimirwiki.com/pt/wiki/qps-sar
language: pt
page_class: entity
revision_sha256: 2cdd5164432245ae09c393c8b9731688066ad8d81e658223602d3de5284feee2
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/pt/wiki/qps-sar.md
  txt: https://mimirwiki.com/pt/wiki/qps-sar.txt
  json: https://mimirwiki.com/pt/wiki/qps-sar.json
  jsonld: https://mimirwiki.com/pt/wiki/qps-sar.jsonld
translations:
  en: https://mimirwiki.com/wiki/qps-sar
  ko: https://mimirwiki.com/ko/wiki/qps-sar
  ja: https://mimirwiki.com/ja/wiki/qps-sar
  zh: https://mimirwiki.com/zh/wiki/qps-sar
  es: https://mimirwiki.com/es/wiki/qps-sar
  de: https://mimirwiki.com/de/wiki/qps-sar
  fr: https://mimirwiki.com/fr/wiki/qps-sar
  ru: https://mimirwiki.com/ru/wiki/qps-sar
  it: https://mimirwiki.com/it/wiki/qps-sar
  hi: https://mimirwiki.com/hi/wiki/qps-sar
  ar: https://mimirwiki.com/ar/wiki/qps-sar
---

# QPS-SAR

> Com uma antena parabólica leve, patenteada e desdobrável de 3,6 m e um radar de 9,6 GHz em banda X, os satélites QPS-SAR observam a Terra de dia e de noite, através das nuvens, com resolução de até 0,46 m no modo Spotlight. Após os lançamentos de 2026, entre eles os do QPS-SAR-20 e do QPS-SAR-19, a iQPS pretende reunir 24 satélites até maio de 2028 e ampliar a constelação até 2030 para oferecer observações quase em tempo real, com intervalo médio de 10 minutos.

QPS-SAR é uma constelação de pequenos satélites de observação da Terra da classe de 100 kg, equipados com radar de abertura sintética (SAR). A constelação é desenvolvida e operada pelo Institute for Q-shu Pioneers of Space, Inc. (iQPS), empresa espacial japonesa fundada em 2005 e sediada em Fukuoka.

**Também conhecido como:** Q-shu Pioneers of Space SAR, Constelação SAR da iQPS, WADATSUMI-II (QPS-SAR-20)

## Fatos principais

- **Frequência e potência do radar:** 9,6 GHz (banda X), largura de banda de até 600 MHz e potência de pico irradiada de 2.000 W (em 2026-11-29) [6]
- **Antena desdobrável:** 3,6 m de diâmetro quando aberta, cerca de 80 cm de diâmetro por 15 cm de altura quando dobrada (em 2026-11-29) [5]
- **Resolução nominal:** Modo Spotlight: 0,46 m × 0,46 m (7 km × 7 km). Modo Stripmap: 1,8 m × 0,46 m (14 km × 7 km) (em 2026-11-29) [6]
- **Meta da constelação:** 24 satélites até maio de 2028, com ampliação até 2030 para atingir um intervalo médio de 10 minutos entre observações (em 2026-11-29) [4]

## Dados básicos

- **Operadora:** Institute for Q-shu Pioneers of Space, Inc. (iQPS), Fukuoka, Japão [4]
- **Classe de satélite:** Pequeno satélite SAR da classe de 100 kg [5]
- **Banda do radar:** 9,6 GHz (banda X), polarização HH ou VV [6]
- **Diâmetro da antena:** 3,6 m, com antena desdobrável de malha [5]
- **Modos de aquisição de imagens:** Modos Stripmap e Spotlight (ângulo de 15° a 50° em relação ao nadir) [6]
- **Órbitas operacionais:** Órbita heliossíncrona (SSO) e órbita inclinada [6]
- **Registro internacional:** Listado no programa OSCAR/Space da OMM (2023 a 2031) [1]

## Tecnologia e especificações do radar de abertura sintética do QPS-SAR

O **QPS-SAR** obtém imagens com **radar de abertura sintética (SAR)** em vez de câmeras ópticas. O radar transmite ondas de rádio de **9,6 GHz (banda X)** em direção à Terra e reconstrói as imagens a partir das diferenças de fase dos sinais refletidos [5][6]. Como as ondas de rádio atravessam as nuvens e independem da luz solar, o QPS-SAR pode observar feições da superfície de dia e de noite, sob nuvens ou chuva. O sistema também permite análises interferométricas para detectar pequenos movimentos da superfície [5][6].

Satélites SAR convencionais costumam pesar entre 1.000 e 2.000 kg. A iQPS miniaturizou o QPS-SAR para a **classe de 100 kg** (cerca de 1/20 do peso e 1/100 do custo dos satélites SAR convencionais, segundo a empresa) ao desenvolver uma antena parabólica patenteada e desdobrável de **3,6 m de diâmetro**, que, quando dobrada, ocupa um volume de cerca de **80 cm de diâmetro por 15 cm de altura** [4][5]. As principais especificações publicadas pela iQPS incluem potência de pico irradiada de **2.000 W**, largura de banda de até **600 MHz**, polarização **HH ou VV**, ângulos de observação de **15° a 50°** em relação ao nadir, **modo Stripmap** (resolução de 1,8 m × 0,46 m em uma cena de 14 km × 7 km), **modo Spotlight** (resolução de 0,46 m × 0,46 m em uma cena de 7 km × 7 km) e produtos de dados dos níveis 1.1 a 1.3, fornecidos nos formatos GeoTIFF e SICD por meio de um console para solicitar novas aquisições e consultar o acervo, com acesso via API [6].

## Arquitetura da constelação QPS-SAR e registro no OSCAR da OMM

A **iQPS** foi fundada em **2005** por dois professores eméritos da Universidade de Kyushu e um desenvolvedor de foguetes. A empresa se apoiou em mais de 20 anos de desenvolvimento de pequenos satélites na região de Kyushu e firmou parcerias com mais de 25 empresas japonesas, entre elas fabricantes da prefeitura de Fukuoka responsáveis pelas nervuras da antena, pelos componentes estruturais e pela malha metálica [4][5].

A base de dados **OSCAR/Space** da Organização Meteorológica Mundial (OMM) acompanha o programa **Q-shu Pioneers of Space - Synthetic Aperture Radar (2023 a 2031)** e lista individualmente os satélites do **QPS-SAR 5** ao **QPS-SAR 20** [1]. Segundo a iQPS, a meta é colocar **24 satélites em órbita até maio de 2028** e ampliar a constelação até **2030**, distribuindo os satélites por órbitas heliossíncronas e órbitas inclinadas próprias. A constelação deverá oferecer um **serviço de fornecimento de dados em tempo quase real**, capaz de observar locais específicos em praticamente qualquer ponto da Terra a intervalos médios de **10 minutos** [4][5][6].

## Lançamentos do QPS-SAR em 2026 e primeiras imagens do QPS-SAR-20

Em **novembro de 2026**, a iQPS atingiu vários marcos operacionais com o foguete Electron, da Rocket Lab [2][3][7]. O **QPS-SAR-20**, apelidado de **WADATSUMI-II**, foi lançado na missão **"The Sea God Surveys"**, da Rocket Lab, às **01h41 de 3 de novembro de 2026, no horário padrão do Japão (JST)**, com destino a uma **órbita de inclinação intermediária a 575 km de altitude**. O satélite foi liberado cerca de 50 minutos após a decolagem e estabeleceu o primeiro contato cerca de 30 minutos depois [3][4]. Em **25 de novembro de 2026**, a iQPS divulgou sete **imagens iniciais (First Light) no modo Spotlight** do QPS-SAR-20, captadas entre 19 e 24 de novembro sobre Yakushima e Matsuyama (Japão), o Complexo de Lançamento 1 de Mahia e a praia de Mahia (Nova Zelândia), Veneza (Itália), o vulcão Mayon (Filipinas) e Sydney (Austrália). A resolução no plano do solo chegou a **0,46 m em azimute** e variou de **0,36 m a 0,69 m na direção de alcance**, mesmo sob nuvens e chuva [2].

Além do lançamento do QPS-SAR-20 em 3 de novembro e da divulgação de suas primeiras imagens em 25 de novembro, a iQPS também programou e confirmou o lançamento e a abertura da antena do **QPS-SAR-19 (YAMATSUMI-II)** em meados de novembro de 2026. Em **27 de novembro de 2026**, o Space.com informou que a Rocket Lab havia realizado outro lançamento do Electron no Dia de Ação de Graças (**"Night Owls Never Sleep"**, em 26 de novembro, no horário do leste dos Estados Unidos), colocando mais um satélite japonês em órbita [2][3][7].

## Escopo operacional do QPS-SAR e detalhes ainda não confirmados

A iQPS indica seis organizações japonesas (SKY Perfect JSAT, Tellus Global, DigiOn, Nippon Koei, PASCO e Remote Sensing Technology Center of Japan) para a distribuição comercial de dados SAR obtidos sob encomenda ou disponíveis em acervo [6]. Até **29 de novembro de 2026**, fontes primárias públicas ainda não haviam confirmado a conclusão da calibração em órbita dos satélites recém-lançados, as datas exatas de entrada em serviço comercial de cada satélite nem os intervalos de revisita da constelação completa medidos empiricamente [1][2][4].

## Perguntas frequentes

### Como o QPS-SAR capta imagens à noite ou através das nuvens?

O QPS-SAR usa um radar ativo de abertura sintética (SAR) de 9,6 GHz em banda X. O radar emite ondas de rádio em direção à Terra e forma imagens a partir da fase das ondas refletidas, o que permite observar a superfície independentemente da luz solar, da cobertura de nuvens ou da chuva. [5][6]

### Como a iQPS conseguiu reduzir um satélite SAR à classe de 100 kg?

A iQPS desenvolveu uma antena parabólica leve, patenteada e desdobrável de 3,6 m de diâmetro. Para o lançamento, ela é dobrada até ficar com cerca de 80 cm de diâmetro e 15 cm de altura. Em órbita, a antena se abre pela força de molas. [5]

### Qual é a resolução das imagens do QPS-SAR?

Nas condições especificadas pela iQPS (ângulo de 30° em relação ao nadir, altitude de 525 km e largura de banda de 600 MHz), o modo Spotlight oferece resolução de 0,46 m × 0,46 m em uma cena de 7 km × 7 km e o modo Stripmap oferece resolução de 1,8 m × 0,46 m em uma cena de 14 km × 7 km. [6]

### O que a iQPS anunciou sobre o QPS-SAR-20 em novembro de 2026?

O QPS-SAR-20 (WADATSUMI-II) foi lançado pelo foguete Electron da Rocket Lab em 3 de novembro de 2026, no horário padrão do Japão (JST), e entrou em uma órbita de inclinação intermediária. Em 25 de novembro de 2026, a iQPS publicou sete imagens iniciais no modo Spotlight, captadas no Japão, na Nova Zelândia, na Itália, nas Filipinas e na Austrália. [2][3]

## Frases citáveis

- Os satélites QPS-SAR operam a 9,6 GHz (banda X), com largura de banda de até 600 MHz, potência de pico irradiada de 2.000 W e uma antena desdobrável de 3,6 m. [5][6]
- A iQPS especifica para o QPS-SAR uma resolução de 0,46 m × 0,46 m em uma área de 7 km × 7 km no modo Spotlight e de 1,8 m × 0,46 m em uma área de 14 km × 7 km no modo Stripmap. [6]
- A iQPS pretende ter 24 satélites na constelação QPS-SAR até maio de 2028 e ampliá-la até 2030 para atingir um intervalo médio de 10 minutos entre observações. [4]
- O QPS-SAR-20 (WADATSUMI-II) foi lançado a bordo do Electron da Rocket Lab em 3 de novembro de 2026, no horário padrão do Japão (JST), e suas primeiras sete imagens no modo Spotlight foram divulgadas em 25 de novembro de 2026. [2][3]
- O registro OSCAR/Space da Organização Meteorológica Mundial cataloga o programa de satélites QPS-SAR da iQPS e inclui os satélites do QPS-SAR 5 ao QPS-SAR 20. [1]

## Linha do tempo

- 2005: Dois professores eméritos da Universidade de Kyushu e um desenvolvedor de foguetes fundam o Institute for Q-shu Pioneers of Space, Inc. (iQPS) em Fukuoka, no Japão. [4]
- 2023: O OSCAR/Space da OMM registra o início da série operacional de satélites QPS-SAR com o QPS-SAR 5 e o QPS-SAR 6. [1]
- 2026-11-03: O QPS-SAR-20 (WADATSUMI-II) é lançado a bordo do Electron da Rocket Lab na missão 'The Sea God Surveys' e estabelece o primeiro contato. [3]
- 2026-11-25: A iQPS divulga sete imagens iniciais do QPS-SAR-20 no modo Spotlight, captadas no Japão, na Nova Zelândia, na Itália, nas Filipinas e na Austrália. [2]
- 2026-11-26: O Space.com noticia um lançamento posterior do Electron da Rocket Lab no Dia de Ação de Graças ('Night Owls Never Sleep'), com um satélite japonês a bordo. [7]

## Fontes

1. WMO OSCAR | Space Agency: iQPS. World Meteorological Organization (WMO). https://space.oscar.wmo.int/spaceagencies/view/iqps (verificado 2026-11-29; tier 1: government or public registry)
2. QPS-SAR-20 WADATSUMI-II's First Light Images. iQPS, Inc.. publicado 2026-11-25. https://i-qps.net/en/news/4193/ (verificado 2026-11-29; tier 3: official site)
3. QPS-SAR-20 'WADATSUMI-II' was launched and made the first communication successfully. iQPS, Inc.. publicado 2026-11-03. https://i-qps.net/en/news/4146/ (verificado 2026-11-29; tier 3: official site)
4. [UPDATE] 'The Sea God Surveys' Mission: QPS-SAR-20 Scheduled for Launch Aboard Rocket Lab's Electron. iQPS, Inc.. publicado 2026-10-13. https://i-qps.net/en/news/4118/ (verificado 2026-11-29; tier 3: official site)
5. Project | iQPS, Inc.. iQPS, Inc.. https://i-qps.net/en/project/ (verificado 2026-11-29; tier 3: official site)
6. Product | iQPS, Inc.. iQPS, Inc.. https://i-qps.net/en/product/ (verificado 2026-11-29; tier 3: official site)
7. Rocket Lab launches Japanese satellite into orbit in record-setting Thanksgiving Day liftoff. Space.com. publicado 2026-11-27. https://www.space.com/space-exploration/launches-spacecraft/rocket-lab-sending-japanese-satellite-to-orbit-on-thanksgiving-day-launch-watch-it-live (verificado 2026-11-29; tier 2: academic or news)

## Citar esta página

Mimirwiki. "QPS-SAR." Versão 2cdd5164, 2026-11-29. https://mimirwiki.com/pt/wiki/qps-sar
