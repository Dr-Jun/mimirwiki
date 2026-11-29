---
title: "ClaudeBot"
subtitle: "Crawler web gestito da Anthropic per raccogliere contenuti web pubblici destinati all'addestramento di modelli di IA"
canonical_url: https://mimirwiki.com/it/wiki/claudebot
language: it
page_class: entity
revision_sha256: 36fd341fa5f43ecb9a665d329d3edc775e0e7926c6e15352b9457fc8ebb1131a
date_modified: 2026-11-25
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert; not claimed by its subject"
source_count: 10
alternates:
  md: https://mimirwiki.com/it/wiki/claudebot.md
  txt: https://mimirwiki.com/it/wiki/claudebot.txt
  json: https://mimirwiki.com/it/wiki/claudebot.json
  jsonld: https://mimirwiki.com/it/wiki/claudebot.jsonld
translations:
  en: https://mimirwiki.com/wiki/claudebot
  ko: https://mimirwiki.com/ko/wiki/claudebot
  ja: https://mimirwiki.com/ja/wiki/claudebot
  zh: https://mimirwiki.com/zh/wiki/claudebot
  es: https://mimirwiki.com/es/wiki/claudebot
  de: https://mimirwiki.com/de/wiki/claudebot
  fr: https://mimirwiki.com/fr/wiki/claudebot
  pt: https://mimirwiki.com/pt/wiki/claudebot
  ru: https://mimirwiki.com/ru/wiki/claudebot
  hi: https://mimirwiki.com/hi/wiki/claudebot
  ar: https://mimirwiki.com/ar/wiki/claudebot
---

# ClaudeBot

> ClaudeBot è il crawler di Anthropic per l'addestramento che raccoglie contenuti web pubblici per i modelli di IA generativa. Anthropic lo distingue da Claude-SearchBot, dedicato all'indicizzazione delle ricerche, e da Claude-User, per le richieste avviate dagli utenti. I gestori dei siti possono bloccare o rallentare ClaudeBot tramite robots.txt; a partire dal 30 ottobre 2026 Anthropic riconosce anche un segnale di preferenza per l'addestramento basato sulla bozza IETF aipref.

ClaudeBot è un crawler web automatizzato gestito da Anthropic per raccogliere contenuti web pubblicamente disponibili che possono contribuire all'addestramento dei suoi modelli di intelligenza artificiale generativa, inclusi Claude. Anthropic documenta ClaudeBot insieme a due robot web distinti: Claude-SearchBot, per l'indicizzazione dei risultati di ricerca, e Claude-User, per il recupero delle pagine in risposta a richieste avviate dagli utenti. I gestori dei siti web possono limitare o rallentare ClaudeBot tramite le direttive di robots.txt definite nella RFC 9309, inclusa l'estensione non standard Crawl-delay. A partire dal 30 ottobre 2026 Anthropic riconosce inoltre un segnale leggibile dalle macchine che esprime la preferenza di non utilizzare i contenuti per l'addestramento dell'IA, basato sulla bozza di lavoro IETF aipref. Nel 2024 i gestori di siti hanno segnalato volumi di richieste elevati da parte di ClaudeBot, e l'emendamento n. 3 al modulo S-1 (Form S-1/A-3) depositato da Anthropic il 17 novembre 2026 riferisce di un contenzioso in corso sulle sue pratiche di scansione del web.

**Noto anche come:** crawler web di Anthropic, crawler ClaudeBot

## Fatti chiave

- **Operatore:** Anthropic (al 2026-11-23) [4]
- **Identificativo del prodotto:** ClaudeBot (al 2026-11-23) [4]
- **Finalità dichiarata:** Raccolta di contenuti web pubblici per l'addestramento di modelli di IA generativa (al 2026-11-23) [4]
- **Bot complementari:** Claude-SearchBot (indicizzazione delle ricerche) e Claude-User (recupero di pagine avviato dagli utenti) (al 2026-11-23) [4]
- **Controlli di esclusione:** Direttive robots.txt, estensione Crawl-delay e segnale di preferenza IETF aipref in bozza (dal 30 ottobre 2026) (al 2026-11-23) [4]

## Dati essenziali

- **Nome:** ClaudeBot [4]
- **Tipo:** Crawler web automatizzato (crawler per l'addestramento) [4]
- **Operatore:** Anthropic (al 2026-11-23) [4]
- **Entità giuridica dell'operatore:** Anthropic, PBC (public benefit corporation del Delaware, San Francisco, California) (al 2026-11-17) [2]
- **Identificativo del prodotto:** ClaudeBot (al 2026-11-23) [4]
- **Finalità dichiarata:** Raccolta di contenuti web pubblicamente disponibili per l'addestramento di modelli di IA (al 2026-11-23) [4]
- **Bot Anthropic complementari:** Claude-SearchBot (indicizzazione delle ricerche), Claude-User (recupero avviato dall'utente) (al 2026-11-23) [4]
- **Protocollo di esclusione:** Robots Exclusion Protocol (robots.txt, IETF RFC 9309) [1]
- **Direttiva di limitazione della frequenza:** Crawl-delay (estensione non standard di robots.txt) (al 2026-11-23) [4]
- **Segnale di preferenza per l'addestramento:** Segnale IETF aipref in bozza per il divieto di addestramento IA (riconosciuto dal 30 ottobre 2026) (al 2026-11-23) [4]
- **Politica anti-elusione:** Non tenta di aggirare i CAPTCHA sui siti sottoposti a scansione (al 2026-11-23) [4]
- **Documentazione sulla privacy:** Informativa sulla privacy di Anthropic (in vigore dal 10 settembre 2026) e Informativa separata per i non utenti (al 2026-09-10) [5]
- **URL dell'elenco IP pubblicato:** https://claude.com/crawling/bots.json (14 prefissi IPv4, creationTime 2026-10-20T00:00:00Z) (al 2026-11-23) [10]

## ClaudeBot e la suite di robot web di Anthropic

ClaudeBot è il crawler web per l'addestramento gestito da [Anthropic](https://mimirwiki.com/it/wiki/anthropic) nell'ambito di un sistema a tre robot dedicati alla raccolta di contenuti web, all'indicizzazione dei risultati di ricerca e al recupero delle pagine per gli utenti di [Claude](https://mimirwiki.com/it/wiki/claude).[4] Al 23 novembre 2026, la documentazione sui crawler di Anthropic distingue l'accesso automatizzato in tre robot con nome, in modo che i gestori dei siti possano definire politiche di accesso distinte per l'addestramento dei modelli, l'indicizzazione delle ricerche e il recupero avviato dagli utenti.[4]

| Bot | Funzione dichiarata | Effetto della disattivazione tramite robots.txt |
| --- | --- | --- |
| ClaudeBot | Raccoglie contenuti web che possono contribuire all'addestramento di modelli di IA generativa | Segnala che i futuri materiali del sito devono essere esclusi dai set di dati per l'addestramento dei modelli di IA di Anthropic |
| Claude-SearchBot | Esplora e analizza contenuti web per migliorare la pertinenza e l'accuratezza dei risultati di ricerca | Impedisce l'indicizzazione dei contenuti del sito a fini di ottimizzazione della ricerca, con possibile riduzione della visibilità e dell'accuratezza nei risultati di ricerca degli utenti |
| Claude-User | Accede ai siti web in risposta a domande poste dagli utenti di Claude | Impedisce il recupero dei contenuti del sito in risposta alle richieste degli utenti, con possibile riduzione della visibilità nella ricerca web avviata dagli utenti |

Anthropic distingue questi tre crawler e fetcher dai browser ospitati da Anthropic che Claude utilizza per completare attività per conto dell'utente, incluso Claude-Agent in Claude Duet, che sono documentati separatamente.[4]

Al 23 novembre 2026, Anthropic elenca quattro principi operativi per i propri robot web.[4]

- Identificazione trasparente tramite i tre nomi di bot documentati
- Cadenza di scansione non invasiva sui singoli domini, incluso il rispetto di `Crawl-delay` ove appropriato
- Rispetto delle direttive di esclusione dalla scansione pubblicate in `robots.txt`
- Rispetto delle tecnologie anti-elusione, incluso il divieto di aggirare i CAPTCHA sui siti sottoposti a scansione

## Controlli di ClaudeBot tramite robots.txt e IETF aipref

ClaudeBot segue le direttive di accesso a livello di sito pubblicate in [robots.txt](https://mimirwiki.com/it/wiki/robots-txt), il file di testo standardizzato dall'Internet Engineering Task Force (IETF) nella RFC 9309.[1][4] Pubblicata nel settembre 2022, la RFC 9309 specifica ed estende il Robots Exclusion Protocol originariamente definito da Martijn Koster nel 1994.[1] Secondo la RFC 9309, un file `robots.txt` organizza le regole `allow` e `disallow` in gruppi introdotti da token di prodotto `user-agent`, contenenti solo lettere ASCII, caratteri di sottolineatura e trattini, che i crawler confrontano senza distinguere tra maiuscole e minuscole; in assenza di un gruppo specifico corrispondente, si ricorre al gruppo generico `user-agent: *`.[1] La corrispondenza dei percorsi parte dal primo ottetto del percorso URI, deve essere sensibile alle maiuscole e applica la regola corrispondente più lunga. La RFC 9309 precisa inoltre esplicitamente che le regole di `robots.txt` non costituiscono una forma di autorizzazione all'accesso.[1]

Per escludere ClaudeBot dall'intero sito, la documentazione di Anthropic al 23 novembre 2026 indica ai gestori di aggiungere `User-agent: ClaudeBot` e `Disallow: /` al file `robots.txt` nella directory principale del sito, ripetendo la configurazione per ogni sottodominio da escludere.[4] Per limitare la frequenza delle richieste, Anthropic supporta l'estensione non standard `Crawl-delay` di `robots.txt` (ad esempio, `User-agent: ClaudeBot` seguito da `Crawl-delay: 1`).[1][4]

Anthropic afferma, al 23 novembre 2026, che per rinunciare alla scansione è necessario aggiornare `robots.txt`.[4] Bloccare gli indirizzi IP da cui operano i bot di Anthropic può impedire ai crawler di leggere il file `robots.txt` di un sito; per questo Anthropic osserva che il blocco IP potrebbe non funzionare in modo affidabile né garantire in modo persistente la rinuncia.[4] Anthropic pubblica i prefissi IP dei propri crawler in formato JSON all'indirizzo `https://claude.com/crawling/bots.json`. Al 23 novembre 2026 il file riporta `creationTime` `2026-10-20T00:00:00Z` ed elenca 14 prefissi IPv4, comprendenti `216.73.216.0/22` e 13 indirizzi host singoli `/32`.[4][10]

Il 30 ottobre 2026 Anthropic ha iniziato a riconoscere un segnale di preferenza leggibile dalle macchine che consente ai gestori di siti di esprimere un'impostazione di «nessun addestramento IA».[4] Il segnale si basa su una bozza del gruppo di lavoro IETF `aipref`. Anthropic dichiara che il supporto è in fase di estensione progressiva a livello globale su tutti i propri servizi e precisa che la sua interpretazione potrebbe evolvere insieme alla bozza di standard.[4] Per qualsiasi percorso, le regole di `robots.txt` che nominano esplicitamente `ClaudeBot` prevalgono sul segnale di preferenza generale, anche se quest'ultimo specifica un'impostazione diversa. Quando `robots.txt` non menziona `ClaudeBot`, Anthropic applica l'impostazione generale di preferenza.[4]

## ClaudeBot nelle politiche di Anthropic su dati di addestramento e privacy

ClaudeBot raccoglie contenuti web pubblicamente disponibili, che rappresentano una categoria di dati di addestramento descritta nell'Informativa sulla privacy di Anthropic e nei documenti depositati presso la SEC.[2][4][5] L'Informativa sulla privacy di Anthropic, in vigore dal 10 settembre 2026, elenca sei fonti di dati raccolti o ricevuti per addestrare i modelli di Anthropic.[5]

- Informazioni pubblicamente disponibili su Internet
- Set di dati ottenuti tramite accordi commerciali con imprese terze
- Dati forniti da utenti o da lavoratori di crowdsourcing, inclusi Input e Output dei Servizi Anthropic, salvo che gli utenti scelgano di non partecipare tramite le impostazioni dell'account
- Feedback espressamente fornito dagli utenti sui Servizi Anthropic
- Materiali segnalati per verifiche di sicurezza, protezione o conformità alle politiche
- Dati generati internamente da Anthropic

L'Informativa sulla privacy di Anthropic dichiara di non applicarsi ai contenuti elaborati per conto di clienti business, come gli account Enterprise, che sono disciplinati dagli accordi con i clienti. Rinvia inoltre a un'Informativa separata per i non utenti, che illustra come i grandi modelli linguistici vengono addestrati con dati personali di terzi e quali scelte si applicano ai non utenti.[5] Anche quando un utente consumer rinuncia all'addestramento del modello tramite le impostazioni dell'account, Anthropic dichiara che Input e Output possono comunque essere utilizzati per il miglioramento del modello se le conversazioni vengono segnalate per verifiche di sicurezza o espressamente riportate tramite i meccanismi di feedback.[5]

Nell'emendamento n. 3 al modulo S-1 depositato presso [SEC EDGAR](https://mimirwiki.com/it/wiki/sec-edgar) il 17 novembre 2026 (numero di registrazione 333-299633), Anthropic, PBC dichiara di utilizzare informazioni pubblicamente disponibili su Internet, set di dati di terzi concessi in licenza o commissionati e dati sintetici generati dai propri modelli, sia nella fase di pre-addestramento sia in quella di post-addestramento.[2] Il documento indica tra i metodi di raccolta delle informazioni pubblicamente disponibili le tecniche di web scraping o web crawling, la scansione di libri e altri metodi.[2] Nello stesso documento Anthropic riconosce che, pur adottando misure volte a rispettare la legge applicabile, gli avvisi di `robots.txt` e le misure tecniche come paywall o login, tali sforzi potrebbero non sempre riuscire. Anthropic potrebbe inoltre non essere in grado di verificare se il materiale raccolto sia tutelato dalle leggi su privacy, diritto d'autore o altri diritti di proprietà intellettuale.[2]

## ClaudeBot e i controlli Cloudflare sui crawler di IA

ClaudeBot opera in un contesto infrastrutturale più ampio, in cui fornitori di rete come [Cloudflare](https://mimirwiki.com/it/wiki/cloudflare) classificano il traffico automatizzato e offrono ai gestori dei siti controlli granulari sui crawler di IA.[6][7] In un'analisi del traffico pubblicata il 1° luglio 2025 e relativa al periodo da maggio 2024 a maggio 2025, Cloudflare ha riportato un aumento del 18% del traffico dei crawler di IA e di ricerca, con il [GPTBot](https://mimirwiki.com/it/wiki/gptbot) di [OpenAI](https://mimirwiki.com/it/wiki/openai) in crescita del 305% e Googlebot del 96%.[9]

Il 1° luglio 2026 Cloudflare ha introdotto opzioni per il traffico IA su tutti i piani dei clienti, così che i gestori dei siti possano distinguere e gestire separatamente il traffico di ricerca, di agenti e di addestramento.[7] Nella stessa data Cloudflare ha aggiornato la propria tassonomia BotBase, in modo che ogni bot tracciato sia classificato in base al comportamento e alla tipologia di accesso dell'operatore. Il nuovo schema sostituisce la distinzione precedente tra bot verificati e agenti firmati con un campo di accesso `Direct` oppure `Intermediary`.[6]

| Dimensione di classificazione BotBase | Categoria | Definizione di Cloudflare (documentazione aggiornata al 12 novembre 2026) |
| --- | --- | --- |
| Comportamento (preset IA gestito) | Addestramento | Scansione per addestrare o mettere a punto modelli |
| Comportamento (preset IA gestito) | Ricerca | Scansione per costruire indici di ricerca o basi di dati RAG |
| Comportamento (preset IA gestito) | Agente | Agenti guidati dall'utente che visitano una pagina per conto di una persona |
| Etichetta di accesso dell'operatore | Direct | Gestito da un unico operatore, di norma specifico e su infrastruttura propria |
| Etichetta di accesso dell'operatore | Intermediary | Servizio agentico guidato da molti utenti finali, che introduce una fiducia transitiva |

Secondo la documentazione di Cloudflare sui bot verificati (ultimo aggiornamento 12 novembre 2026), lo stato di verificato richiede un'autoidentificazione deterministica tramite firme crittografiche [Web Bot Auth](https://mimirwiki.com/it/wiki/web-bot-auth), un elenco IP pubblicato con uno user-agent stabile oppure il reverse DNS. A ciò si aggiunge un comportamento non abusivo che rispetti `robots.txt` e le direttive di scansione a frequenze ragionevoli.[6] Le categorie WAF legacy come `AI Crawler`, `AI Search` e `AI Assistant` restano disponibili per compatibilità con le versioni precedenti, accanto alla tassonomia aggiornata.[6] Cloudflare elenca il mancato rispetto della direttiva `crawl-delay` in `robots.txt` come violazione della politica, che può far rimuovere un crawler di IA dalla propria allowlist globale. Precisa inoltre che violazioni ripetute o un rispetto incoerente da parte dei bot di un'organizzazione possono comportare la revoca dello stato di verificato per tutti i bot di quella organizzazione.[6]

Il 15 settembre 2026 Cloudflare ha inoltre annunciato un'impostazione «Disallow AI Training» e una designazione «Accountable», che consentono ai gestori dei siti di restare indicizzati per la ricerca vietando l'addestramento dell'IA. Cloudflare ha dichiarato che Apple, Google e Microsoft rispettano l'impostazione o si sono impegnate a rispettarla.[8]

## Segnalazioni degli editori e contenzioso sullo scraping relativo a ClaudeBot

ClaudeBot ha dato luogo a segnalazioni operative pubbliche da parte di amministratori di siti web riguardo a volumi elevati di richieste, mentre le pratiche più ampie di scansione del web di Anthropic sono oggetto di procedimenti legali.[2][3] Il 25 luglio 2024 *The Verge* ha riferito che il CEO di iFixit Kyle Wiens aveva dichiarato che ClaudeBot aveva inviato quasi un milione di richieste ai server di iFixit nell'arco di 24 ore, facendo scattare allarmi operativi e richiedendo l'intervento del team DevOps di iFixit.[3]

I Termini di utilizzo di iFixit vietavano di riprodurre, copiare o distribuire i contenuti del sito senza un'autorizzazione scritta preventiva ed espressa, includendo specificamente l'apprendimento automatico e l'addestramento di modelli di IA.[3] Interpellata da 404 Media, Anthropic ha rinviato alla propria pagina delle FAQ, che indica che il crawler viene bloccato tramite `robots.txt`.[3] Dopo che iFixit ha aggiunto una regola `crawl-delay` al proprio file `robots.txt`, Wiens ha dichiarato a *The Verge* che i log dei server mostravano che ClaudeBot si era fermato. La portavoce di Anthropic Jennifer Martinez ha affermato che Anthropic rispetta `robots.txt` e che il proprio crawler ha rispettato il segnale una volta che iFixit lo ha implementato.[3]

Nella stessa discussione di luglio 2024 avviata da Wiens su X, il co-fondatore di Read the Docs Eric Holscher e il CEO di Freelancer.com Matt Barrie hanno dichiarato che anche i loro siti avevano subito un intenso scraping da parte del crawler di Anthropic.[3] *The Verge* ha inoltre rilevato che nell'aprile 2024 il forum web di Linux Mint aveva attribuito un'interruzione del sito alla pressione sul server causata dall'attività di scraping di ClaudeBot.[3]

Nell'emendamento n. 3 al modulo S-1 depositato il 17 novembre 2026, Anthropic, PBC ha reso noto che le proprie attività di scraping, scansione del web e raccolta dati hanno dato luogo a procedimenti giudiziari che lamentano violazioni di legge, e che tali procedimenti sono tuttora in corso.[2] In particolare, il documento cita il caso `Reddit, Inc. v. Anthropic PBC`, in cui Reddit sostiene che Anthropic abbia illegittimamente acceduto a post archiviati sulla piattaforma di Reddit, in violazione dei diritti legali di quest'ultima.[2] Anthropic ha presentato un'istanza di rimozione alla corte federale il 3 luglio 2025. Il caso è stato rinviato al tribunale statale il 30 marzo 2026 e, al 17 novembre 2026, il procedimento risultava ancora pendente.[2] Anthropic ha inoltre segnalato, tra i rischi per il business, che un accordo transattivo o una sentenza sfavorevole nei contenziosi sulla scansione potrebbero imporre la cessazione di alcune tecniche di scraping o scansione, lo sviluppo di metodi alternativi di raccolta dei dati o il pagamento di somme rilevanti.[2]

## Domande frequenti

### A cosa serve ClaudeBot?

Al 23 novembre 2026, Anthropic utilizza ClaudeBot per raccogliere contenuti web pubblicamente disponibili che possono contribuire all'addestramento dei suoi modelli di IA generativa. Anthropic gestisce separatamente Claude-SearchBot per l'indicizzazione delle ricerche e Claude-User per il recupero delle pagine web in risposta alle richieste degli utenti. [4]

### Come possono i gestori di siti bloccare o limitare la frequenza di ClaudeBot?

Possono bloccare ClaudeBot aggiungendo `User-agent: ClaudeBot` e `Disallow: /` al file `robots.txt` di primo livello di ogni dominio e sottodominio da escludere. Possono inoltre rallentare la frequenza di scansione con l'estensione non standard `Crawl-delay`. A partire dal 30 ottobre 2026 Anthropic riconosce anche il segnale di preferenza IETF aipref, in bozza, che esprime il divieto di addestramento IA. [1][4]

### Bloccare ClaudeBot impedisce a Claude di recuperare pagine durante una conversazione con un utente?

No. Limitare ClaudeBot segnala che i futuri contenuti del sito devono essere esclusi dai set di dati di addestramento dei modelli di Anthropic. Il recupero delle pagine avviato dagli utenti utilizza Claude-User e l'indicizzazione delle ricerche utilizza Claude-SearchBot, quindi i gestori dei siti possono configurare regole robots.txt separate per ciascun bot. [4]

### Perché Anthropic sconsiglia di bloccare ClaudeBot solo per indirizzo IP?

Al 23 novembre 2026, la documentazione sui crawler di Anthropic afferma che bloccare gli indirizzi IP usati dai suoi bot impedisce ai crawler di leggere il file `robots.txt` del sito. Il blocco IP potrebbe quindi non funzionare in modo affidabile né garantire in modo persistente la rinuncia. Anthropic pubblica un elenco degli indirizzi IP di origine affinché gli amministratori possano verificare se un crawler proviene da Anthropic. [4]

### Come classifica Cloudflare i crawler per l'addestramento, come ClaudeBot?

Nella tassonomia BotBase introdotta il 1° luglio 2026, Cloudflare classifica i bot in base a comportamenti che includono Addestramento per l'addestramento o la messa a punto dei modelli, Ricerca per indici di ricerca o basi dati RAG e Agente per la navigazione guidata dall'utente, con preset gestiti disponibili su tutti i piani. Cloudflare richiede inoltre che i bot verificati si identifichino in modo deterministico e rispettino le direttive di robots.txt, inclusa crawl-delay. [6][7]

### Quali contenziosi sulla scansione del web ha reso noti Anthropic nei documenti depositati presso la SEC?

Nell'emendamento n. 3 al modulo S-1 depositato presso la SEC il 17 novembre 2026, Anthropic, PBC ha reso noto un contenzioso pendente, Reddit, Inc. v. Anthropic PBC, che lamenta l'accesso illegittimo a post archiviati sulla piattaforma di Reddit. Anthropic ha presentato l'istanza di rimozione alla corte federale il 3 luglio 2025, e il caso è stato rinviato al tribunale statale il 30 marzo 2026. [2]

## Frasi citabili

- Al 23 novembre 2026, Anthropic documenta tre robot web: ClaudeBot per la raccolta dei dati di addestramento dei modelli di IA, Claude-SearchBot per l'indicizzazione delle ricerche e Claude-User per il recupero delle pagine avviato dagli utenti. [4]
- Al 23 novembre 2026, Anthropic afferma che i propri bot web rispettano le direttive di robots.txt, supportano l'estensione non standard Crawl-delay e non tentano di aggirare i CAPTCHA. [4]
- A partire dal 30 ottobre 2026, Anthropic riconosce un segnale di preferenza leggibile dalle macchine contro l'addestramento IA, basato sul lavoro di bozza del gruppo IETF aipref. Le regole robots.txt esplicite che nominano ClaudeBot prevalgono su tale segnale. [4]
- La RFC 9309, pubblicata dall'IETF nel settembre 2022, specifica il Robots Exclusion Protocol e precisa che le regole di robots.txt non costituiscono una forma di autorizzazione all'accesso. [1]
- Nel luglio 2024, il CEO di iFixit Kyle Wiens ha riferito che ClaudeBot ha inviato quasi un milione di richieste ai server di iFixit in 24 ore e si è fermato dopo che iFixit ha aggiunto una direttiva crawl-delay a robots.txt. [3]
- L'Informativa sulla privacy di Anthropic, in vigore dal 10 settembre 2026, elenca le informazioni pubblicamente disponibili su Internet tra le sei fonti di dati usate per addestrare i modelli di Anthropic. [5]
- Nell'emendamento n. 3 al modulo S-1 depositato presso la SEC il 17 novembre 2026, Anthropic, PBC ha reso noto che Reddit, Inc. v. Anthropic PBC resta pendente dopo il rinvio al tribunale statale del 30 marzo 2026. [2]
- L'analisi del traffico di Cloudflare del 1° luglio 2025 ha riportato un aumento del 18% del traffico dei crawler di IA e di ricerca tra maggio 2024 e maggio 2025, con GPTBot in crescita del 305% e Googlebot del 96%. [9]

## Cronologia

- 2022-09: L'IETF pubblica la RFC 9309, che standardizza il Robots Exclusion Protocol (robots.txt). [1]
- 2024-04: Il forum web di Linux Mint attribuisce un'interruzione del sito alla pressione sul server causata dallo scraping di ClaudeBot. [3]
- 2024-07-25: The Verge riferisce che ClaudeBot ha inviato quasi un milione di richieste a iFixit in 24 ore e si è fermato dopo che iFixit ha aggiunto una direttiva crawl-delay a robots.txt. [3]
- 2025-07-01: Cloudflare pubblica un'analisi del traffico dei crawler che riporta un aumento del 18% del traffico dei crawler di IA e di ricerca tra maggio 2024 e maggio 2025, con GPTBot in crescita del 305% e Googlebot del 96%. [9]
- 2025-07-03: Anthropic presenta un'istanza di rimozione alla corte federale nel caso Reddit, Inc. v. Anthropic PBC, una causa che lamenta l'accesso illegittimo a post di Reddit. [2]
- 2026-03-30: Il caso Reddit, Inc. v. Anthropic PBC viene rinviato dalla corte federale al tribunale statale. [2]
- 2026-07-01: Cloudflare introduce opzioni separate per il traffico di ricerca, agenti e addestramento per tutti i clienti e aggiunge in BotBase le etichette di accesso Direct e Intermediary. [6][7]
- 2026-09-10: Entra in vigore l'Informativa sulla privacy aggiornata di Anthropic, che elenca le informazioni pubblicamente disponibili su Internet tra le sei fonti di dati per l'addestramento dei modelli. [5]
- 2026-09-15: Cloudflare annuncia l'impostazione Disallow AI Training e la designazione Accountable, che consentono di restare indicizzati per la ricerca vietando l'addestramento IA. Cloudflare dichiara che Apple, Google e Microsoft la rispettano o si sono impegnate a farlo. [8]
- 2026-10-30: Anthropic inizia a riconoscere un segnale di preferenza leggibile dalle macchine contro l'addestramento IA, basato sul lavoro di bozza del gruppo IETF aipref. [4]
- 2026-11-17: Anthropic, PBC deposita presso la SEC l'emendamento n. 3 al modulo S-1, rendendo noti i metodi di scansione del web, i limiti di conformità a robots.txt e il contenzioso pendente sulla scansione. [2]

## Fonti

1. RFC 9309: Robots Exclusion Protocol. Internet Engineering Task Force (IETF). pubblicato 2022-09. https://www.rfc-editor.org/rfc/rfc9309.txt (verificato 2026-11-23; tier 1: government or public registry)
2. Anthropic, PBC - S-1/A-3. U.S. Securities and Exchange Commission (EDGAR). pubblicato 2026-11-17. https://www.sec.gov/Archives/edgar/data/2130357/000162828026074338/anthropicpbc-sx1ax3.htm (verificato 2026-11-23; tier 1: government or public registry)
3. Anthropic’s crawler is ignoring websites’ anti-AI scraping policies | The Verge. The Verge. pubblicato 2024-07-25. https://www.theverge.com/2024/7/25/24205943/anthropic-ai-web-crawler-claudebot-ifixit-scraping-training-data (verificato 2026-11-23; tier 2: academic or news)
4. Does Anthropic crawl data from the web, and how can site owners block the crawler? | Claude Help Center. Anthropic. https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler (verificato 2026-11-23; tier 3: official site)
5. Privacy Policy \ Anthropic. Anthropic. pubblicato 2026-09-10. https://www.anthropic.com/legal/privacy (verificato 2026-11-23; tier 3: official site)
6. Verified bots · Cloudflare bot solutions docs. Cloudflare. pubblicato 2026-11-12. https://developers.cloudflare.com/bots/concepts/bot/verified-bots/ (verificato 2026-11-23; tier 3: official site)
7. Your site, your rules: new AI traffic options for all customers | Cloudflare Blog. The Cloudflare Blog. pubblicato 2026-07-01. https://blog.cloudflare.com/content-independence-day-ai-options/ (verificato 2026-11-23; tier 3: official site)
8. Have it both ways: stay discoverable in search while disallowing AI training | Cloudflare Blog. The Cloudflare Blog. pubblicato 2026-09-15. https://blog.cloudflare.com/accountable-mixed-use-ai-crawlers/ (verificato 2026-11-23; tier 3: official site)
9. From Googlebot to GPTBot: Who’s crawling your site in 2025 | Cloudflare Blog. The Cloudflare Blog. pubblicato 2025-07-01. https://blog.cloudflare.com/from-googlebot-to-gptbot-whos-crawling-your-site-in-2025/ (verificato 2026-11-23; tier 3: official site)
10. Anthropic Crawler IP Prefixes (bots.json). Anthropic. pubblicato 2026-10-20. https://claude.com/crawling/bots.json (verificato 2026-11-23; tier 3: official site)

## Cita questa pagina

Mimirwiki. "ClaudeBot." Versione 36fd341f, 2026-11-25. https://mimirwiki.com/it/wiki/claudebot
