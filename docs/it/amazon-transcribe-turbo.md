---
title: "Amazon Transcribe Turbo"
subtitle: "Modello di riconoscimento vocale di nuova generazione di Amazon Web Services (AWS), in anteprima pubblica per carichi di lavoro batch, in streaming e per agenti vocali"
canonical_url: https://mimirwiki.com/it/wiki/amazon-transcribe-turbo
language: it
page_class: entity
revision_sha256: 28674f48997168b3700040a8a262e1dfa890c1c17672efedca48287629655941
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/amazon-transcribe-turbo.md
  txt: https://mimirwiki.com/it/wiki/amazon-transcribe-turbo.txt
  json: https://mimirwiki.com/it/wiki/amazon-transcribe-turbo.json
  jsonld: https://mimirwiki.com/it/wiki/amazon-transcribe-turbo.jsonld
translations:
  en: https://mimirwiki.com/wiki/amazon-transcribe-turbo
  ko: https://mimirwiki.com/ko/wiki/amazon-transcribe-turbo
  ja: https://mimirwiki.com/ja/wiki/amazon-transcribe-turbo
  zh: https://mimirwiki.com/zh/wiki/amazon-transcribe-turbo
  es: https://mimirwiki.com/es/wiki/amazon-transcribe-turbo
  de: https://mimirwiki.com/de/wiki/amazon-transcribe-turbo
  fr: https://mimirwiki.com/fr/wiki/amazon-transcribe-turbo
  pt: https://mimirwiki.com/pt/wiki/amazon-transcribe-turbo
  ru: https://mimirwiki.com/ru/wiki/amazon-transcribe-turbo
  hi: https://mimirwiki.com/hi/wiki/amazon-transcribe-turbo
  ar: https://mimirwiki.com/ar/wiki/amazon-transcribe-turbo
---

# Amazon Transcribe Turbo

> Lanciato in anteprima pubblica nella regione US East (Ohio) il 25 novembre 2026, Amazon Transcribe Turbo mira a una maggiore accuratezza della trascrizione e a una risposta più rapida degli agenti vocali, sia in modalità batch sia in streaming. Secondo AWS, per i job batch gli errori di parola diminuiscono di circa il 16% in sei lingue europee e in arabo, mentre gli errori di carattere diminuiscono del 6% in cinese, giapponese e coreano. L'anteprima in streaming aggiunge Semantic Turn-Taking e Runtime ASR Hints per l'inglese e cinque lingue europee.

Amazon Transcribe Turbo è il modello di riconoscimento automatico del parlato (ASR) di nuova generazione di Amazon Web Services (AWS), integrato in Amazon Transcribe. È stato introdotto in anteprima pubblica il 25 novembre 2026 per carichi di lavoro di call center, sistemi di risposta vocale interattiva (IVR) e agenti vocali conversazionali.

**Noto anche come:** Transcribe Turbo, AWS Amazon Transcribe Turbo

## Fatti chiave

- **Provider & Service:** Amazon Web Services (AWS), parte di Amazon Transcribe (al 2026-11-29) [1]
- **Public Preview Date & Region:** 25 novembre 2026; regione US East (Ohio) (il batch in inglese è già disponibile in generale nella maggior parte delle regioni AWS) (al 2026-11-29) [2]
- **Batch vs. Streaming Preview Languages:** Il batch aggiunge portoghese, francese, italiano, tedesco, spagnolo, arabo, cinese, giapponese e coreano; lo streaming copre inglese, portoghese, francese, italiano, tedesco e spagnolo (al 2026-11-29) [2]
- **Voice Agent Streaming Features:** Semantic Turn-Taking e Runtime ASR Hints (vocabolario personalizzato inline) (al 2026-11-29) [2]

## Dati essenziali

- **Product Name:** Amazon Transcribe Turbo [1]
- **Developer:** Amazon Web Services (AWS) [1]
- **Parent Service:** Amazon Transcribe [3]
- **Release Status:** Anteprima pubblica (25 novembre 2026, US East Ohio); batch in inglese disponibile in generale (GA) nella maggior parte delle regioni [2]
- **Primary Use Cases:** Call center, sistemi IVR e agenti vocali in tempo reale [2]

## Panoramica all'interno di Amazon Transcribe

**Amazon Transcribe Turbo** è il modello di nuova generazione per il riconoscimento vocale di **Amazon Transcribe**, il servizio gestito di riconoscimento automatico del parlato (ASR) di AWS che converte file audio e flussi audio in diretta in testo [1][3][7]. Annunciato in anteprima pubblica il **25 novembre 2026** nella regione AWS **US East (Ohio)**, Turbo è progettato per call center, pipeline di risposta vocale interattiva (IVR) e agenti vocali basati sull'intelligenza artificiale [1][2].

Nell'architettura più ampia di Amazon Transcribe, gli sviluppatori scelgono tra la **trascrizione batch** asincrona (elaborazione di file audio archiviati) e la **trascrizione in streaming** in tempo reale (invio di audio in diretta tramite connessioni HTTP/2 o WebSocket). Il costo dipende dal modello di prezzo pay-as-you-go di Amazon Transcribe [3][4][6][7].

## Copertura linguistica batch e streaming e accuratezza dichiarata

Al lancio dell'anteprima pubblica del 25 novembre 2026, AWS ha distinto la copertura linguistica e i miglioramenti di accuratezza dichiarati tra modalità batch e modalità streaming [2][5]:

| Modalità | Lingue coperte dall'anteprima | Miglioramento di accuratezza dichiarato da AWS rispetto al modello di produzione precedente |
| --- | --- | --- |
| **Trascrizione batch** | Inglese (già disponibile in generale su Turbo nella maggior parte delle regioni AWS); l'anteprima aggiunge portoghese, francese, italiano, tedesco, spagnolo, arabo, cinese, giapponese e coreano | Circa il **16% di errori di parola in meno** in portoghese, francese, italiano, tedesco, spagnolo e arabo; circa il **6% di errori di carattere in meno** in cinese, giapponese e coreano [2] |
| **Trascrizione in streaming** | Inglese, portoghese, francese, italiano, tedesco e spagnolo | Circa il **14% di errori di parola in meno** in inglese; circa l'**11% di errori di parola in meno** in portoghese, francese, italiano, tedesco e spagnolo [2] |

In entrambe le modalità, batch e streaming, AWS dichiara che Turbo converte in forma scritta standard gli elementi pronunciati, come numeri di telefono, date e numeri [2]. Al lancio dell'anteprima, il **coreano** rientra nella copertura dell'anteprima batch e non nel set iniziale di lingue dell'anteprima in streaming [2][5].

## Funzionalità per agenti vocali: Semantic Turn-Taking e Runtime ASR Hints

Per gli agenti vocali in streaming in tempo reale, Amazon Transcribe Turbo introduce due funzionalità specializzate accanto alla normale trascrizione in streaming [1][2][4]: - **Semantic Turn-Taking**: consente agli agenti vocali di rilevare quando un chiamante ha finito di parlare in base a ciò che ha detto e al modo in cui lo ha detto, anziché affidarsi solo a timeout di silenzio fissi [1][2]. - **Runtime ASR Hints**: consente alle applicazioni client di passare, a ogni turno del dialogo, vocabolario personalizzato inline e contesto conversazionale, così il riconoscitore si adatta dinamicamente a nomi, codici o termini di dominio previsti [2].

## Disponibilità regionale, contesto sui prezzi e questioni aperte

Mentre il batch in inglese su Turbo è già disponibile in generale nella maggior parte delle regioni AWS, l'anteprima pubblica del 25 novembre 2026 per le funzionalità Turbo multilingue in batch e in streaming è stata lanciata nella regione **US East (Ohio)**. I prezzi generali di Amazon Transcribe e la disponibilità delle funzionalità sono documentati nella pagina dei prezzi del servizio e nelle tabelle delle lingue di AWS [2][5][6].

Al 29 novembre 2026, l'annuncio dell'anteprima pubblica di AWS non ha confermato una data di disponibilità generale (GA) per le funzionalità in anteprima, una tempistica per estendere lo streaming Turbo al coreano o ad altre lingue, né misurazioni indipendenti dell'accuratezza da parte di terzi oltre ai confronti interni di AWS [1][2].

## Domande frequenti

### In che modo la copertura linguistica differisce tra modalità batch e streaming nell'anteprima di Amazon Transcribe Turbo?

Al lancio dell'anteprima pubblica del 25 novembre 2026, il Turbo batch copre l'inglese (già disponibile in generale nella maggior parte delle regioni AWS) oltre a portoghese, francese, italiano, tedesco, spagnolo, arabo, cinese, giapponese e coreano. L'anteprima Turbo in streaming copre inglese, portoghese, francese, italiano, tedesco e spagnolo, quindi il coreano è inizialmente disponibile solo in modalità batch. [2][5]

### Quali miglioramenti di accuratezza ha dichiarato AWS per Amazon Transcribe Turbo?

Rispetto al modello di produzione precedente, AWS ha dichiarato circa il 16% di errori di parola in meno per la trascrizione batch in portoghese, francese, italiano, tedesco, spagnolo e arabo, e circa il 6% di errori di carattere in meno in cinese, giapponese e coreano. Per lo streaming, ha dichiarato circa il 14% di errori di parola in meno in inglese e l'11% in meno nelle cinque lingue europee. [2]

### Quali nuove funzionalità per agenti vocali aggiunge Amazon Transcribe Turbo per lo streaming?

Turbo aggiunge Semantic Turn-Taking, che rileva quando un parlante ha finito in base al significato e al modo di esprimersi, e non solo al silenzio, e Runtime ASR Hints, che consentono alle applicazioni di inserire vocabolario personalizzato inline e contesto a livello di turno. [1][2]

### Dove è disponibile l'anteprima pubblica di Amazon Transcribe Turbo?

L'anteprima pubblica è stata lanciata il 25 novembre 2026 nella regione AWS US East (Ohio), mentre il batch in inglese su Turbo è già disponibile in generale nella maggior parte delle regioni AWS. [2]

## Frasi citabili

- Il 25 novembre 2026 AWS ha lanciato Amazon Transcribe Turbo in anteprima pubblica nella regione US East (Ohio) per la trascrizione batch e in streaming. [1][2]
- Secondo AWS, Amazon Transcribe Turbo in modalità batch riduce gli errori di parola di circa il 16% in portoghese, francese, italiano, tedesco, spagnolo e arabo e gli errori di carattere di circa il 6% in cinese, giapponese e coreano. In streaming riduce gli errori di parola di circa il 14% in inglese e dell'11% in cinque lingue europee. [2]
- Lo streaming di Amazon Transcribe Turbo introduce Semantic Turn-Taking e Runtime ASR Hints, con vocabolario personalizzato inline, per gli agenti vocali. [1][2][4]
- Amazon Transcribe offre servizi gestiti di trascrizione vocale batch e in streaming in tempo reale, con funzionalità specifiche per lingua documentate e prezzi pay-as-you-go. [3][5][6][7]

## Cronologia

- 2026-11-25: AWS lancia Amazon Transcribe Turbo in anteprima pubblica nella regione US East (Ohio), con miglioramenti multilingue in batch e streaming, Semantic Turn-Taking e Runtime ASR Hints. [1][2]

## Fonti

1. Amazon Transcribe Turbo: more accurate transcripts and natural turn-taking for voice agents, now in public preview. Amazon Web Services (AWS). pubblicato 2026-11-25. https://aws.amazon.com/about-aws/whats-new/2026/11/transcribe-turbo-preview/ (verificato 2026-11-29; tier 3: official site)
2. Getting Started With Amazon Transcribe Turbo and Voice Agent Features. AWS Builder Center. pubblicato 2026-11-25. https://builder.aws.com/content/3MbnTQKvOMxTZQbm34D6XV7hv8q/getting-started-with-amazon-transcribe-turbo-and-voice-agent-features (verificato 2026-11-29; tier 3: official site)
3. What is Amazon Transcribe? - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/what-is.html (verificato 2026-11-29; tier 3: official site)
4. Transcribing streaming audio - Amazon Transcribe Documentation. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/streaming.html (verificato 2026-11-29; tier 3: official site)
5. Supported languages and language-specific features - Amazon Transcribe. Amazon Web Services (AWS). https://docs.aws.amazon.com/transcribe/latest/dg/supported-languages.html (verificato 2026-11-29; tier 3: official site)
6. Amazon Transcribe Pricing. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/pricing/ (verificato 2026-11-29; tier 3: official site)
7. Amazon Transcribe - Speech to Text. Amazon Web Services (AWS). https://aws.amazon.com/transcribe/ (verificato 2026-11-29; tier 3: official site)

## Cita questa pagina

Mimirwiki. "Amazon Transcribe Turbo." Versione 28674f48, 2026-11-29. https://mimirwiki.com/it/wiki/amazon-transcribe-turbo
