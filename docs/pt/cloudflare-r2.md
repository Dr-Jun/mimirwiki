---
title: "Cloudflare R2"
subtitle: "Serviço gerenciado de armazenamento de objetos da Cloudflare, compatível com S3 e sem tarifas de transferência de saída"
canonical_url: https://mimirwiki.com/pt/wiki/cloudflare-r2
language: pt
page_class: entity
revision_sha256: 05675317ce97215ad9af8a5f0e5d38626ce650ec17256fefd71949eddae7dce3
date_modified: 2026-12-04
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 9
alternates:
  md: https://mimirwiki.com/pt/wiki/cloudflare-r2.md
  txt: https://mimirwiki.com/pt/wiki/cloudflare-r2.txt
  json: https://mimirwiki.com/pt/wiki/cloudflare-r2.json
  jsonld: https://mimirwiki.com/pt/wiki/cloudflare-r2.jsonld
translations:
  en: https://mimirwiki.com/wiki/cloudflare-r2
  ko: https://mimirwiki.com/ko/wiki/cloudflare-r2
  ja: https://mimirwiki.com/ja/wiki/cloudflare-r2
  zh: https://mimirwiki.com/zh/wiki/cloudflare-r2
  es: https://mimirwiki.com/es/wiki/cloudflare-r2
  de: https://mimirwiki.com/de/wiki/cloudflare-r2
  fr: https://mimirwiki.com/fr/wiki/cloudflare-r2
  ru: https://mimirwiki.com/ru/wiki/cloudflare-r2
  it: https://mimirwiki.com/it/wiki/cloudflare-r2
  hi: https://mimirwiki.com/hi/wiki/cloudflare-r2
  ar: https://mimirwiki.com/ar/wiki/cloudflare-r2
---

# Cloudflare R2

> Cloudflare R2 é um serviço gerenciado de armazenamento de objetos anunciado pela Cloudflare em 28 de setembro de 2021 e disponibilizado ao público em geral em 21 de setembro de 2022. Os objetos são armazenados em buckets acessíveis por uma API compatível com Amazon S3 ou por vinculações nativas do Cloudflare Workers. A transferência de dados para a internet é gratuita. A cobrança inclui o volume armazenado, as operações das classes A e B e a recuperação de dados na classe Acesso Infrequente. As operações diretas sobre objetos têm consistência forte em escala global.

Cloudflare R2 é um serviço gerenciado de armazenamento distribuído de objetos que armazena dados não estruturados em buckets, oferece uma API compatível com Amazon S3 e vinculações (bindings) para Cloudflare Workers e não cobra pela transferência de dados para a internet.

**Também conhecido como:** R2, Armazenamento Cloudflare R2

## Fatos principais

- **Provedor:** Cloudflare [1]
- **Anúncio / Disponibilidade geral:** 28 de setembro de 2021 / 21 de setembro de 2022 [2]
- **Tarifa de transferência de saída:** Gratuita (US$ 0) [4]
- **Tarifa de armazenamento Padrão:** US$ 0,015 por GB-mês [4]
- **Tarifa de Acesso Infrequente:** US$ 0,01 por GB-mês + US$ 0,01 por GB recuperado [4]
- **Modelo de consistência:** Consistência forte em escala global para operações diretas [7]

## Dados básicos

- **Categoria:** Armazenamento de objetos na nuvem [3]
- **Desenvolvedor:** Cloudflare, Inc. [1]
- **Interfaces:** API compatível com S3, vinculação do R2 para Cloudflare Workers [5]
- **Operações de classe A (Padrão):** US$ 4,50 por milhão de solicitações (alteração de estado) [4]
- **Operações de classe B (Padrão):** US$ 0,36 por milhão de solicitações (leitura) [4]
- **Classes de armazenamento:** Padrão (Standard) e Acesso Infrequente (Infrequent Access) [9]

## Visão geral e histórico do produto

A Cloudflare anunciou o R2 Object Storage em 28 de setembro de 2021 como alternativa aos serviços de armazenamento de objetos na nuvem que cobram tarifas significativas pela transferência de dados de saída (egress). O serviço entrou em disponibilidade geral em 21 de setembro de 2022.[1][2]

O R2 organiza dados não estruturados em buckets e objetos e se integra diretamente à rede global da Cloudflare. Assim, as aplicações podem disponibilizar recursos, cópias de segurança, conjuntos de dados e arquivos de aplicação sem pagar por gigabyte transferido para a internet.[3][4]

## Estrutura de preços e classes de armazenamento

A transferência de dados para a internet é gratuita em todas as classes de armazenamento. O Cloudflare R2 cobra pelo volume de dados armazenado a cada mês e distingue duas categorias de solicitações: operações de classe A (ações que alteram o estado, como envio de arquivos e listagem) e operações de classe B (ações de leitura).[4]

Segundo a documentação de preços da Cloudflare, atualizada em 30 de outubro de 2026, o **armazenamento Padrão** custa US$ 0,015 por GB-mês, US$ 4,50 por milhão de operações de classe A e US$ 0,36 por milhão de operações de classe B, sem tarifa de recuperação de dados. O **armazenamento de Acesso Infrequente** reduz o preço do armazenamento para US$ 0,01 por GB-mês, mas cobra US$ 9,00 por milhão de operações de classe A, US$ 0,90 por milhão de operações de classe B e uma tarifa de processamento de US$ 0,01 por GB recuperado.[4][9] Os primeiros 100.000 buckets de cada conta estão incluídos. Cada bucket adicional custa US$ 0,10 por mês.[4]

## Compatibilidade com a API do S3 e vinculações do Workers

Desenvolvedores podem acessar o R2 por uma API HTTP compatível com Amazon S3, usando os SDKs e as ferramentas já disponíveis para S3, ou acessar os buckets diretamente no Cloudflare Workers por meio de vinculações nativas do R2.[3][5][6]

A matriz de compatibilidade da Cloudflare indica que o suporte varia conforme a operação e o cabeçalho do S3. Por isso, ao migrar do AWS S3, é preciso verificar a compatibilidade dos recursos usados pela aplicação.[5] As vinculações do Workers permitem chamar métodos de baixa latência, como `get`, `put`, `delete`, `head` e `list`, diretamente do código executado no ambiente sem servidor.[6]

## Consistência forte e cache de buckets públicos

As operações diretas sobre buckets e objetos do R2 têm consistência forte em escala global. Assim que uma gravação, atualização ou exclusão é concluída com êxito, as leituras diretas posteriores passam a refletir imediatamente o estado mais recente em qualquer lugar do mundo, sem retornar dados desatualizados como pode ocorrer sob consistência eventual.[7]

Quando um bucket é disponibilizado publicamente por um domínio personalizado com o cache da Cloudflare ativado na camada à frente do R2, os caches de borda podem continuar entregando uma resposta armazenada anteriormente até que ela expire ou seja removida do cache.[7][8] O valor total das faturas e os custos de migração dependem da classe de armazenamento usada pela carga de trabalho, da distribuição das solicitações por tipo e das tarifas de transferência de saída dos provedores externos.[4][9]

## Perguntas frequentes

### O que o Cloudflare R2 cobra se a transferência de saída é gratuita?

O R2 cobra pelo volume de dados armazenados (US$ 0,015 por GB-mês no Padrão e US$ 0,01 por GB-mês no Acesso Infrequente), pelas solicitações de classe A, associadas a alterações de estado, e pelas solicitações de leitura de classe B. No Acesso Infrequente, também cobra US$ 0,01 por GB recuperado. [4][9]

### O Cloudflare R2 é 100% compatível com todos os recursos da API do Amazon S3?

Não. O R2 oferece uma API compatível com S3 para operações comuns sobre buckets e objetos. A tabela de compatibilidade da Cloudflare detalha as diferenças por operação e por cabeçalho. [5]

### Como funciona a consistência do R2 em buckets públicos?

As leituras e gravações diretas no R2 têm consistência forte em escala global. Se um bucket público for disponibilizado por um domínio personalizado com cache ativado, respostas armazenadas no cache podem continuar sendo entregues até expirarem ou serem removidas do cache. [7][8]

### Como o Cloudflare Workers se conecta ao R2?

O Workers pode acessar buckets do R2 diretamente por vinculações nativas, usando métodos como `get`, `put`, `delete`, `head` e `list`, sem passar pela camada de assinatura de solicitações HTTP do S3. [6]

## Frases citáveis

- A Cloudflare anunciou o R2 em 28 de setembro de 2021 e o disponibilizou ao público em geral em 21 de setembro de 2022. [1][2]
- O Cloudflare R2 oferece transferência gratuita de dados para a internet e cobra pelo armazenamento (US$ 0,015 por GB-mês no Padrão e US$ 0,01 por GB-mês no Acesso Infrequente), pelas operações das classes A e B e pela recuperação de dados no Acesso Infrequente, a US$ 0,01 por GB. [4][9]
- O R2 oferece uma API compatível com Amazon S3, com limites de compatibilidade específicos para cada operação e cabeçalho, além de vinculações nativas de buckets para Cloudflare Workers. [5][6]
- As operações diretas sobre objetos no R2 têm consistência forte em escala global. Com o cache da CDN ativado na camada à frente de um bucket público, respostas armazenadas no cache podem continuar sendo entregues até expirarem ou serem removidas do cache. [7][8]

## Linha do tempo

- 2021-09-28: A Cloudflare anuncia o R2 Object Storage com transferência de saída gratuita. [1]
- 2022-09-21: O Cloudflare R2 entra em disponibilidade geral. [2]
- 2026-04-21: A Cloudflare atualiza a documentação sobre as classes de armazenamento Padrão e Acesso Infrequente. [9]
- 2026-10-30: A Cloudflare atualiza a documentação de preços do R2 (US$ 0,015 por GB-mês no Padrão, US$ 0,01 por GB-mês no Acesso Infrequente e transferência de saída gratuita). [4]

## Fontes

1. Introducing Cloudflare R2 Storage: Rapid and Reliable Object Storage, Minus the Egress Fees. Cloudflare Blog. publicado 2021-09-28. https://blog.cloudflare.com/introducing-r2-object-storage/ (verificado 2026-12-04; tier 3: official site)
2. Cloudflare R2 Storage is Now Generally Available. Cloudflare Blog. publicado 2022-09-21. https://blog.cloudflare.com/r2-ga/ (verificado 2026-12-04; tier 3: official site)
3. Cloudflare R2 Overview. Cloudflare Docs. publicado 2026-10-01. https://developers.cloudflare.com/r2/ (verificado 2026-12-04; tier 3: official site)
4. Cloudflare R2 Pricing. Cloudflare Docs. publicado 2026-10-30. https://developers.cloudflare.com/r2/pricing/ (verificado 2026-12-04; tier 3: official site)
5. S3 API Compatibility. Cloudflare Docs. publicado 2026-11-10. https://developers.cloudflare.com/r2/api/s3/api/ (verificado 2026-12-04; tier 3: official site)
6. Workers API Reference for R2. Cloudflare Docs. publicado 2026-11-30. https://developers.cloudflare.com/r2/api/workers/workers-api-reference/ (verificado 2026-12-04; tier 3: official site)
7. R2 Consistency Model. Cloudflare Docs. publicado 2026-11-10. https://developers.cloudflare.com/r2/reference/consistency/ (verificado 2026-12-04; tier 3: official site)
8. Public Buckets. Cloudflare Docs. publicado 2026-11-12. https://developers.cloudflare.com/r2/buckets/public-buckets/ (verificado 2026-12-04; tier 3: official site)
9. Storage Classes (Standard and Infrequent Access). Cloudflare Docs. publicado 2026-04-21. https://developers.cloudflare.com/r2/buckets/storage-classes/ (verificado 2026-12-04; tier 3: official site)

## Citar esta página

Mimirwiki. "Cloudflare R2." Versão 05675317, 2026-12-04. https://mimirwiki.com/pt/wiki/cloudflare-r2
