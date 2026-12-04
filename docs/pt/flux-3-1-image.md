---
title: "FLUX 3.1 Image"
subtitle: "Modelo de geração de imagens a partir de texto e de edição de imagens desenvolvido pela Black Forest Labs"
canonical_url: https://mimirwiki.com/pt/wiki/flux-3-1-image
language: pt
page_class: entity
revision_sha256: 08ba607fffe5716cb6ac970158fb20fb3f8a01e79e449e5059b89d19f13a10c6
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 8
alternates:
  md: https://mimirwiki.com/pt/wiki/flux-3-1-image.md
  txt: https://mimirwiki.com/pt/wiki/flux-3-1-image.txt
  json: https://mimirwiki.com/pt/wiki/flux-3-1-image.json
  jsonld: https://mimirwiki.com/pt/wiki/flux-3-1-image.jsonld
translations:
  en: https://mimirwiki.com/wiki/flux-3-1-image
  ko: https://mimirwiki.com/ko/wiki/flux-3-1-image
  ja: https://mimirwiki.com/ja/wiki/flux-3-1-image
  zh: https://mimirwiki.com/zh/wiki/flux-3-1-image
  es: https://mimirwiki.com/es/wiki/flux-3-1-image
  de: https://mimirwiki.com/de/wiki/flux-3-1-image
  fr: https://mimirwiki.com/fr/wiki/flux-3-1-image
  ru: https://mimirwiki.com/ru/wiki/flux-3-1-image
  it: https://mimirwiki.com/it/wiki/flux-3-1-image
  hi: https://mimirwiki.com/hi/wiki/flux-3-1-image
  ar: https://mimirwiki.com/ar/wiki/flux-3-1-image
---

# FLUX 3.1 Image

> FLUX 3.1 Image é um modelo de geração e edição de imagens lançado pela Black Forest Labs em 3 de dezembro de 2026. Suporta resoluções de 1K (1 MP) a 4K (16 MP), até 10 imagens de referência, máscaras de edição pintadas e até 32 caixas delimitadoras. Os modos Fast e Quality têm preços por imagem que variam conforme a faixa de resolução.

FLUX 3.1 Image é um modelo de geração e edição de imagens por meio de texto, desenvolvido pela Black Forest Labs (BFL) e anunciado em 3 de dezembro de 2026. Permite gerar e editar imagens com resolução de até 4K (16 megapixels), aceita até 10 imagens de referência e oferece controles de edição como instruções escritas, máscaras pintadas em preto e branco e caixas delimitadoras estruturadas. O modelo é oferecido nos modos Fast e Quality pelo Image Studio da Black Forest Labs, pela API da BFL e por gateways de terceiros, como OpenRouter e Vercel AI Gateway.

**Também conhecido como:** FLUX 3.1, flux-3.1-image

## Fatos principais

- **Desenvolvedora:** Black Forest Labs [1]
- **Data do anúncio:** 2026-12-03 [1]
- **Resolução máxima:** 4K (16 megapixels) [1]
- **Máximo de imagens de referência:** 10 imagens de entrada [3]
- **Preço-base da API em 1K:** US$ 0,015 (Fast) / US$ 0,030 (Quality) (em 2026-12-04) [2]

## Dados básicos

- **Desenvolvedora:** Black Forest Labs [1]
- **Data de lançamento:** 2026-12-03 [1]
- **Tipo de modelo:** Modelo de geração e edição de imagens [1]
- **Endpoint da API:** POST /v1/flux-3.1-image [5]
- **Modos:** Fast e Quality [2]
- **Faixas de resolução:** 6 faixas: 1K, 1,5K, 2K, 2,5K, 3,5K e 4K [2]
- **Controles de edição:** Instruções, máscara pintada e caixas delimitadoras [4]
- **Imagens de referência:** Até 10 imagens [3]
- **Disponibilidade:** Image Studio, API da BFL, OpenRouter e Vercel [1]

## Visão geral e recursos do FLUX 3.1 Image

A Black Forest Labs apresentou o FLUX 3.1 Image em 3 de dezembro de 2026 para geração de imagens a partir de texto e para edição com múltiplas imagens de referência.[1] O modelo gera e edita imagens em seis faixas de resolução, de 1K (1 megapixel) a 4K (16 megapixels). Também aceita predefinições de resolução para quadros de vídeo (de `hd` a `uhd`) e dimensões exatas em pixels, sem exigir que sejam múltiplas de 16.[2][3]

A documentação da Black Forest Labs indica suporte a até 10 imagens de referência por solicitação, códigos hexadecimais para alterar cores, edição e tradução de texto dentro das imagens e consulta opcional a fontes da web (`grounding`) para elementos identificados pelo nome, pontos de referência e espécies.[1][3] No anúncio de lançamento, a Black Forest Labs afirmou que o FLUX 3.1 Image gera imagens de 1 MP em 3 segundos e de 16 MP em menos de 15 segundos, além de relatar um avanço de 14 posições em relação ao FLUX 3 Image em classificações Elo de terceiros.[1]

## Controles de edição do FLUX 3.1 Image: máscaras e caixas delimitadoras

O FLUX 3.1 Image oferece três formas principais de orientar a edição: instruções de texto sem máscara, máscaras pintadas em preto e branco e caixas delimitadoras estruturadas.[4] Definir `resolution` e `aspect_ratio` como `match_first_image` preserva as dimensões da imagem de entrada principal.[4]

| Controle | Parâmetro | Comportamento |
| --- | --- | --- |
| Edição por instruções | `prompt` | Modifica, adiciona ou muda o estilo de elementos, preservando as áreas que não foram editadas e sem recortar as sombras projetadas nem as partes salientes |
| Máscara pintada | `mask` | O preto (`0`) mantém os pixels exatamente como estão em `images[0]`. O branco (`255`) permite a edição. Os tons de cinza combinam linearmente os pixels originais e os editados por meio de um fator alfa |
| Caixas delimitadoras | `bounding_boxes` | Aceita de 1 a 32 caixas com coordenadas normalizadas `[y_min, x_min, y_max, x_max]`, referenciadas nas instruções para posicionar, manter, mover, redimensionar, substituir ou remover objetos |

Ao editar uma imagem existente com `bounding_boxes`, as solicitações especificam `from`, `src_bbox` e `tgt_bbox` para ancorar, mover, substituir ou remover objetos. Definir `tgt_bbox` como `null` remove o objeto e preenche a área com o fundo.[6]

## Modos do FLUX 3.1 Image e preços da API

O FLUX 3.1 Image opera em dois modos com os mesmos recursos: Fast, voltado a fluxos de trabalho de alto volume, e Quality, voltado à tipografia, aos detalhes finos e à consistência entre múltiplas referências.[1][2] Em 4 de dezembro de 2026, a Black Forest Labs indicava preços fixos por imagem para cada combinação de modo e faixa de resolução, com as imagens de referência incluídas e um desconto promocional de 50% até 17 de dezembro de 2026.[2]

| Faixa de resolução | Fast: preço padrão (promocional até 17 de dez.) | Quality: preço padrão (promocional até 17 de dez.) |
| --- | --- | --- |
| 1K | US$ 0,015 (US$ 0,0075) | US$ 0,030 (US$ 0,015) |
| 1,5K | US$ 0,024 (US$ 0,012) | US$ 0,042 (US$ 0,021) |
| 2K | US$ 0,040 (US$ 0,020) | US$ 0,060 (US$ 0,030) |
| 2,5K | US$ 0,066 (US$ 0,033) | US$ 0,130 (US$ 0,065) |
| 3,5K | US$ 0,089 (US$ 0,0445) | US$ 0,203 (US$ 0,1015) |
| 4K | US$ 0,110 (US$ 0,055) | US$ 0,280 (US$ 0,140) |

As solicitações à API da BFL (`POST https://api.bfl.ai/v1/flux-3.1-image`) são processadas de forma assíncrona. Os clientes consultam periodicamente a `polling_url` retornada até que o status passe a `Ready` e baixam o resultado pela URL assinada em `result.sample`, que expira após uma hora.[3][5]

## Disponibilidade do FLUX 3.1 Image por terceiros e questões em aberto

Além do Image Studio e da API direta da Black Forest Labs, o FLUX 3.1 Image é distribuído por gateways de API de terceiros, com modos e preços que variam conforme o provedor.[1][7][8] Em 4 de dezembro de 2026, o OpenRouter oferecia `black-forest-labs/flux-3-1-image` nos modos `low` (Fast) e `high` (Quality, padrão), a partir de US$ 0,0075 por imagem. O Vercel AI Gateway listava `bfl/flux-3.1-image` no modo Quality a US$ 0,01 por imagem.[7][8]

A Black Forest Labs também afirma que clientes empresariais podem licenciar os pesos do FLUX para ajuste fino e implantação em infraestrutura própria.[1] Até 4 de dezembro de 2026, não havia documentação pública sobre testes independentes de latência em condições reais com diferentes provedores e situações de fila, sobre a verificação independente da preservação dos pixels fora da máscara ou sobre as condições contratuais específicas do licenciamento dos pesos para hospedagem própria.[1][4]

## Perguntas frequentes

### O que é o FLUX 3.1 Image?

FLUX 3.1 Image é um modelo de geração de imagens a partir de texto e de edição de imagens lançado pela Black Forest Labs em 3 de dezembro de 2026. Suporta resolução de até 4K, até 10 imagens de referência, máscaras pintadas e caixas delimitadoras. [1][3]

### Qual é a diferença entre os modos Fast e Quality do FLUX 3.1 Image?

Os dois modos oferecem os mesmos recursos de edição e geração. O Fast tem preço menor para tarefas de alto volume (US$ 0,015 por imagem em 1K, na tarifa padrão). O Quality é voltado à tipografia, aos detalhes finos e à consistência entre múltiplas referências (US$ 0,030 por imagem em 1K, na tarifa padrão). [1][2]

### Como funciona a edição com máscara no FLUX 3.1 Image?

Os desenvolvedores enviam uma máscara em preto e branco com a mesma proporção da primeira imagem de entrada. Os pixels marcados em preto (0) são preservados exatamente como na imagem original. Os marcados em branco (255) podem ser editados. Os tons de cinza combinam linearmente os pixels originais e os editados. [4]

### Quantas caixas delimitadoras e imagens de referência o FLUX 3.1 Image aceita?

Segundo a documentação da Black Forest Labs, o FLUX 3.1 Image aceita até 10 imagens de referência e de 1 a 32 caixas delimitadoras estruturadas por solicitação. [3][6]

## Frases citáveis

- A Black Forest Labs anunciou o FLUX 3.1 Image em 3 de dezembro de 2026 por meio do Image Studio e da API da BFL. [1]
- O FLUX 3.1 Image oferece seis faixas de resolução de saída, de 1K (1 MP) a 4K (16 MP), e aceita até 10 imagens de referência. [2][3][7]
- Na edição com máscara pintada do FLUX 3.1 Image, o preto (0) preserva os pixels exatamente como estão em images[0], o branco (255) permite alterações e os tons de cinza combinam linearmente os pixels originais e os editados por meio de um fator alfa. [4]
- O FLUX 3.1 Image aceita de 1 a 32 entradas estruturadas em bounding_boxes para posicionar elementos na composição e editar objetos. [6]
- Em 4 de dezembro de 2026, a Black Forest Labs indicava tarifas padrão da API em 1K de US$ 0,015 por imagem no modo Fast e US$ 0,030 no modo Quality, com desconto de 50% até 17 de dezembro de 2026. [1][2]

## Linha do tempo

- 2026-12-03: A Black Forest Labs anuncia o FLUX 3.1 Image no Image Studio e na API da BFL, e o OpenRouter inclui o modelo em seu catálogo. [1][7]
- 2026-12-04: A Black Forest Labs divulga preços promocionais da API com desconto de 50% até 17 de dezembro de 2026, além da disponibilidade no OpenRouter e no Vercel AI Gateway. [2][7][8]

## Fontes

1. Introducing FLUX 3.1 Image | Black Forest Labs. Black Forest Labs. publicado 2026-12-03. https://bfl.ai/blog/flux-3-1 (verificado 2026-12-04; tier 3: official site)
2. Pricing | Black Forest Labs. Black Forest Labs. https://bfl.ai/pricing (verificado 2026-12-04; tier 3: official site)
3. FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_overview (verificado 2026-12-04; tier 3: official site)
4. Edit and control with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_edit (verificado 2026-12-04; tier 3: official site)
5. Generate an image with FLUX 3.1 - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/api-reference/utility/generate-an-image-with-flux-3-1 (verificado 2026-12-04; tier 3: official site)
6. Bounding boxes with FLUX 3.1 Image - Black Forest Labs. Black Forest Labs. https://docs.bfl.ai/flux_3_1/flux31_image_bounding_boxes (verificado 2026-12-04; tier 3: official site)
7. FLUX 3.1 Image - Image Generation API Pricing | OpenRouter. OpenRouter. https://openrouter.ai/black-forest-labs/flux-3-1-image (verificado 2026-12-04; tier 3: official site)
8. FLUX 3.1 Image API, Pricing & Playground | Vercel AI Gateway. Vercel. https://vercel.com/ai-gateway/models/bfl/flux-3.1-image (verificado 2026-12-04; tier 3: official site)

## Citar esta página

Mimirwiki. "FLUX 3.1 Image." Versão 08ba607f, 2026-12-04. https://mimirwiki.com/pt/wiki/flux-3-1-image
