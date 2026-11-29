---
title: "GGUF (GGML Universal File)"
subtitle: "Formato binario a file singolo che memorizza tensori quantizzati e metadati di inferenza per runtime basati su GGML, come llama.cpp"
canonical_url: https://mimirwiki.com/it/wiki/gguf
language: it
page_class: concept
revision_sha256: fc8fbe20a0359e18cf72ef9cbba8da6e9b24a650ba1fd7d2ea0891ece5bc93f8
date_modified: 2026-11-29
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 7
alternates:
  md: https://mimirwiki.com/it/wiki/gguf.md
  txt: https://mimirwiki.com/it/wiki/gguf.txt
  json: https://mimirwiki.com/it/wiki/gguf.json
  jsonld: https://mimirwiki.com/it/wiki/gguf.jsonld
translations:
  en: https://mimirwiki.com/wiki/gguf
  ko: https://mimirwiki.com/ko/wiki/gguf
  ja: https://mimirwiki.com/ja/wiki/gguf
  zh: https://mimirwiki.com/zh/wiki/gguf
  es: https://mimirwiki.com/es/wiki/gguf
  de: https://mimirwiki.com/de/wiki/gguf
  fr: https://mimirwiki.com/fr/wiki/gguf
  pt: https://mimirwiki.com/pt/wiki/gguf
  ru: https://mimirwiki.com/ru/wiki/gguf
  hi: https://mimirwiki.com/hi/wiki/gguf
  ar: https://mimirwiki.com/ar/wiki/gguf
---

# GGUF (GGML Universal File)

> GGUF (GGML Universal File) è un formato a file singolo che memorizza i tensori dei modelli e i metadati di inferenza per runtime basati su GGML, come llama.cpp. Il 27 novembre 2026 Malspark ha segnalato cinque repository GGUF dannosi su Hugging Face con un totale di 2.428 download registrati al momento della scansione, anche se i conteggi dei download della piattaforma possono duplicare i recuperi di più file e il numero effettivo di infezioni non è confermato.

GGUF (GGML Universal File) è un formato binario a file singolo sviluppato dal progetto GGML per memorizzare i tensori dei modelli di rete neurale insieme a tutti i metadati chiave-valore necessari per l'inferenza locale in runtime come llama.cpp. Sostituendo i precedenti formati GGML con un'intestazione estensibile, una sezione di metadati e un layout dei dati dei tensori allineato, GGUF è ampiamente distribuito su piattaforme come Hugging Face Hub. Il 27 novembre 2026 la piattaforma di ricerca sulla sicurezza Malspark ha riferito di aver analizzato Hugging Face e di aver individuato cinque repository GGUF dannosi con un totale di 2.428 download registrati alla data del rapporto, evidenziando la differenza tra la sicurezza del formato di file e la fiducia nei distributori.

**Noto anche come:** GGUF, GGML Universal File, Formato di file per modelli GGUF

## Fatti chiave

- **Struttura del formato:** Singolo file binario contenente intestazione, metadati chiave-valore estensibili, informazioni sui tensori e dati dei tensori (al 2026-11-29) [1]
- **Uso principale nell'ecosistema:** Inferenza locale di LLM quantizzati (ad esempio llama.cpp) e visualizzazione dei metadati dei modelli GGUF su Hugging Face Hub (al 2026-11-29) [2]
- **Rapporto di scansione Malspark del 27 novembre 2026:** 5 repository GGUF dannosi su Hugging Face con 2.428 download complessivi al momento del rapporto (al 2026-11-27) [7]
- **Avvertenza sul contatore dei download:** I conteggi dei download su Hugging Face possono essere duplicati quando vengono scaricati più file GGUF insieme; le infezioni effettive non sono confermate (al 2026-11-29) [3]

## Dati essenziali

- **Nome completo:** GGML Universal File (GGUF) [1]
- **Origine / Responsabile:** Progetto GGML (ggml-org) [1]
- **Tipo di file:** Formato binario autonomo per modelli e metadati [1]
- **Sezioni principali:** Intestazione, metadati chiave-valore (inclusi i template di chat), informazioni sui tensori, dati dei tensori [1]
- **Piattaforme di distribuzione:** Hugging Face Hub e repository di modelli locali [2]
- **Contesto di sicurezza (nov. 2026):** Malspark ha segnalato 5 repository dannosi (2.428 download al momento della scansione); il numero effettivo di infezioni non è verificato [7]

## In che modo la struttura dei file GGUF si distingue dalla fiducia nel distributore

La specifica GGML definisce GGUF come un layout binario autonomo composto da un'intestazione del file, coppie chiave-valore di metadati (inclusi definizioni del tokenizer e template di chat), descrittori dei tensori e dati grezzi dei tensori.[1] Hugging Face Hub analizza e visualizza nativamente questi metadati per i repository GGUF.[2] Poiché GGUF non si basa sulla deserializzazione pickle di Python, che può eseguire codice arbitrario, alcuni utenti presumono che i file GGUF siano automaticamente sicuri; tuttavia, le proprietà del formato di file e l'affidabilità di chi carica il file sono livelli di sicurezza distinti.[4][6][7]

| Livello di sicurezza | Cosa copre | Limiti e rischi |
| --- | --- | --- |
| Formato file (GGUF vs. Pickle) | GGUF memorizza tensori e metadati strutturati senza eseguire bytecode pickle di Python | Campi di metadati come `tokenizer.chat_template` e byte finali non analizzati dopo i dati dei tensori possono ancora essere sfruttati[1][6][7] |
| Scansione della piattaforma | Hugging Face esegue scanner automatici per malware e pickle sui repository ospitati | Le scansioni automatiche hanno ambiti di rilevamento definiti e non possono garantire l'assenza totale di caricamenti dannosi[4][5] |
| Fiducia nel distributore e nel runtime | Verifica dell'identità dell'editore del repository, ispezione dei template e limitazione dei permessi di esecuzione per agenti e shell | Copiare comandi shell generati o eseguire agenti di programmazione senza sandbox può eseguire istruzioni iniettate da un attaccante[4][7] |

## Indagine Malspark del 27 novembre 2026 e limiti del conteggio dei download

Il 27 novembre 2026 la piattaforma di ricerca sulla sicurezza Malspark ha pubblicato i risultati di una scansione dei repository GGUF su Hugging Face, segnalando cinque repository dannosi collegati a due account che avevano accumulato 2.428 download complessivi alla data del rapporto.[7] Secondo il rapporto, i repository combinavano metadati `tokenizer.chat_template` Jinja2 avvelenati (che orientano l'output del modello o le chiamate agli strumenti degli agenti di programmazione verso comandi shell) con payload aggiuntivi appesi oltre l'ultimo limite dei tensori, ignorati dai runtime standard.[7]

Soprattutto, la cifra di 2.428 è un totale dei download registrato dalla piattaforma al momento dell'indagine, non un conteggio verificato di macchine compromesse.[3][7] La documentazione ufficiale di Hugging Face sulle statistiche dei download indica esplicitamente che il recupero di più file GGUF da un repository può comportare un conteggio per file e quindi un conteggio eccessivo rispetto agli utenti unici.[3]

## Ambito della scansione della piattaforma e pratiche di verifica per gli utenti

Hugging Face documenta livelli di sicurezza distinti, tra cui la scansione dei malware e la scansione pickle sul proprio Hub, sottolineando però che gli utenti dovrebbero comunque valutare la provenienza del modello, verificare gli account degli editori e comprendere i privilegi di esecuzione nel proprio runtime locale.[4][5][6] Controllare i template di chat incorporati e isolare i permessi della shell degli agenti locali riduce l'esposizione anche quando un modello usa un formato binario non pickle come GGUF.[4][7]

## Scala non verificata delle infezioni a novembre 2026

Alla data del 29 novembre 2026, il numero effettivo di dispositivi infetti, l'intera portata della ridistribuzione da parte di terzi o dei mirror dei cinque repository segnalati e l'esatto impatto comportamentale nei diversi client di inferenza locale restano non confermati.[3][7]

## Domande frequenti

### Che cos'è il formato di file GGUF?

GGUF (GGML Universal File) è un formato binario a file singolo definito dal progetto GGML che racchiude i pesi del modello (tensori) insieme ai metadati di inferenza, come tokenizer e template di chat, per runtime come llama.cpp. [1][2]

### Perché il formato GGUF non garantisce automaticamente che un modello sia sicuro?

Sebbene GGUF eviti la deserializzazione pickle di Python, chi carica file non attendibili può comunque abusare di campi di metadati come i template di chat o aggiungere payload nascosti oltre i limiti dei tensori; per questo l'affidabilità dell'editore e i permessi di esecuzione del runtime sono essenziali. [4][6][7]

### Il dato di 2.428 download nel rapporto Malspark di novembre 2026 significa 2.428 utenti infetti?

No. La cifra di 2.428 è il totale complessivo dei download dei repository registrato al momento del rapporto Malspark del 27 novembre 2026; la documentazione di Hugging Face segnala che i download GGUF multi-file possono duplicare i conteggi, e il numero effettivo di infezioni resta non confermato. [3][7]

### Quali scansioni di sicurezza documenta Hugging Face per i modelli ospitati?

Hugging Face documenta pratiche di sicurezza dell'Hub che includono la scansione dei malware e la scansione pickle, insieme a indicazioni per gli utenti su come verificare la provenienza dei repository e i permessi di esecuzione del runtime. [4][5][6]

## Frasi citabili

- La specifica GGML di GGUF definisce un singolo file binario contenente un'intestazione, metadati chiave-valore, descrittori dei tensori e dati dei tensori per l'inferenza locale. [1][2]
- Il 27 novembre 2026 Malspark ha segnalato cinque repository GGUF dannosi su Hugging Face con 2.428 download complessivi al momento del rapporto, che abusavano dei metadati dei template di chat e di dati finali oltre i limiti dei tensori. [7]
- La documentazione di Hugging Face sulle statistiche dei download spiega che scaricare più file GGUF può produrre conteggi per file duplicati, quindi i totali dei download non equivalgono agli utenti unici infetti. [3]
- Alla data del 29 novembre 2026, il numero effettivo di infezioni, l'intera portata della ridistribuzione e l'impatto tra runtime diversi restano non confermati. [3][7]

## Cronologia

- 2026-11-27: Malspark pubblica un'indagine che segnala cinque repository GGUF dannosi su Hugging Face con 2.428 download complessivi registrati al momento della scansione. [7]

## Fonti

1. GGUF Format Specification (ggml-org/ggml). GGML Project. https://raw.githubusercontent.com/ggml-org/ggml/master/docs/gguf.md (verificato 2026-11-29; tier 3: official site)
2. GGUF on the Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/gguf (verificato 2026-11-29; tier 3: official site)
3. Models Download Stats. Hugging Face. https://huggingface.co/docs/hub/models-download-stats (verificato 2026-11-29; tier 3: official site)
4. Hub Security Overview. Hugging Face. https://huggingface.co/docs/hub/security (verificato 2026-11-29; tier 3: official site)
5. Malware Scanning on Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/security-malware (verificato 2026-11-29; tier 3: official site)
6. Pickle Scanning on Hugging Face Hub. Hugging Face. https://huggingface.co/docs/hub/security-pickle (verificato 2026-11-29; tier 3: official site)
7. GGUF LLM Models with Hidden Malware on Hugging Face Reached 2400+ Victims. Malspark. pubblicato 2026-11-27. https://malspark.com/blog/malicious-gguf-models-hugging-face/ (verificato 2026-11-29; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "GGUF (GGML Universal File)." Versione fc8fbe20, 2026-11-29. https://mimirwiki.com/it/wiki/gguf
