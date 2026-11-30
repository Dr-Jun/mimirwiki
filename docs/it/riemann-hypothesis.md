---
title: "Ipotesi di Riemann"
subtitle: "Congettura del 1859 sugli zeri non banali della funzione zeta di Riemann, dimostrata formalmente e verificata in Lean 4 nel novembre 2026"
canonical_url: https://mimirwiki.com/it/wiki/riemann-hypothesis
language: it
page_class: concept
revision_sha256: 290607139410471f46045db0349edc6256fea27a2b59ecf861e0e419ff47b37a
date_modified: 2026-11-24
provenance: "auto-written from public primary sources; not yet reviewed by a credentialed expert"
source_count: 9
alternates:
  md: https://mimirwiki.com/it/wiki/riemann-hypothesis.md
  txt: https://mimirwiki.com/it/wiki/riemann-hypothesis.txt
  json: https://mimirwiki.com/it/wiki/riemann-hypothesis.json
  jsonld: https://mimirwiki.com/it/wiki/riemann-hypothesis.jsonld
translations:
  en: https://mimirwiki.com/wiki/riemann-hypothesis
  ko: https://mimirwiki.com/ko/wiki/riemann-hypothesis
  ja: https://mimirwiki.com/ja/wiki/riemann-hypothesis
  zh: https://mimirwiki.com/zh/wiki/riemann-hypothesis
  es: https://mimirwiki.com/es/wiki/riemann-hypothesis
  de: https://mimirwiki.com/de/wiki/riemann-hypothesis
  fr: https://mimirwiki.com/fr/wiki/riemann-hypothesis
  pt: https://mimirwiki.com/pt/wiki/riemann-hypothesis
  ru: https://mimirwiki.com/ru/wiki/riemann-hypothesis
  hi: https://mimirwiki.com/hi/wiki/riemann-hypothesis
  ar: https://mimirwiki.com/ar/wiki/riemann-hypothesis
---

# Ipotesi di Riemann

> Il 20 novembre 2026 Levent Alpoge, matematico di Anthropic, ha pubblicato una dimostrazione formale dell'ipotesi di Riemann e dell'ipotesi di Riemann generalizzata (GRH) per le funzioni L di Dirichlet. La biblioteca, sviluppata in sei settimane con l'IA Claude, comprende 17 milioni di righe in 175.187 moduli per Lean e Mathlib v4.33.1 e usa catene di sollevamenti theta di lunghezza proporzionale a √X tra gruppi unitari definiti. Il 21 e 22 novembre 2026 Lean FRO, Mathlib Initiative e Andrew Sutherland del MIT hanno certificato la compilazione senza errori, l'uso dei soli tre assiomi standard di Lean, la corrispondenza esatta con `RiemannHypothesis` di Mathlib e il superamento delle verifiche indipendenti di nanoda, con-leche, con-ron e lean4lean. Entro otto ore sono state individuate lacune in un preprint separato di Alessandro Masullo, redatto senza IA.

L'ipotesi di Riemann (RH), formulata dal matematico tedesco Bernhard Riemann nel suo articolo del novembre 1859 «Sul numero dei primi minori di una quantità data», è una congettura fondamentale della teoria analitica dei numeri. Afferma che ogni zero non banale della funzione zeta di Riemann ζ(s) giace sulla retta critica di parte reale Re(s) = 1/2. Inclusa nel 1900 nell'ottavo problema di Hilbert e annoverata nel maggio 2000 tra i sette Problemi del Millennio del Clay Mathematics Institute, con un premio di un milione di dollari, l'ipotesi determina il termine d'errore nel teorema dei numeri primi e riguarda la distribuzione dei numeri primi.

**Noto anche come:** RH, Ipotesi di Riemann generalizzata, GRH, Ottavo problema di Hilbert, Congettura sulla funzione zeta di Riemann

## Fatti chiave

- **Autore della congettura:** Bernhard Riemann (1859) [1]
- **Enunciato matematico:** Ogni zero non banale di ζ(s) e, secondo la GRH, di L(χ, s) di Dirichlet ha parte reale Re(s) = 1/2 [1]
- **Dimostrazione formale del 20 novembre 2026:** Levent Alpoge (Anthropic) con l'IA Claude: 17 milioni di righe di codice Lean 4 in 175.187 moduli (al 2026-11-20) [3]
- **Verifica con kernel indipendenti:** Certificata il 21 e 22 novembre 2026 da Lean FRO, Mathlib Initiative e Andrew Sutherland (MIT) (al 2026-11-22) [4]

## Dati essenziali

- **Ambito:** Teoria analitica dei numeri / Forme automorfe [1]
- **Autore della congettura:** Georg Friedrich Bernhard Riemann (1826-1866), nel 1859 [1]
- **Elenchi di problemi e premio:** Ottavo problema di Hilbert (1900) e Problema del Millennio del Clay Mathematics Institute (premio di 1.000.000 di dollari, annunciato il 24 maggio 2000) [2]
- **Autore della dimostrazione formale:** Levent Alpoge (in collaborazione con Claude, l'IA di Anthropic, con annuncio il 20 novembre 2026) [3]
- **Ambiente di verifica formale:** Lean v4.33.1 / Mathlib v4.33.1 (oltre 17.000.000 di righe, 175.187 moduli, esportazione grezza della dimostrazione da 61,57 GB) [5]
- **Teoremi verificati in Main.lean:** riemannHypothesis, riemannZeta_eq_zero_re e tre teoremi sulla GRH per le funzioni L di Dirichlet (oltre alle disuguaglianze di Robin e Lagarias) [5]
- **Verificatori di dimostrazioni indipendenti:** Kernel di Lean (leanchecker), nanoda (Rust), con-leche, con-ron (Rust), lean4lean [4]

## Formulazione matematica e distribuzione dei numeri primi

Per i numeri complessi $s = \sigma + it$ con parte reale $\text{Re}(s) = \sigma > 1$, la **funzione zeta di Riemann** $\zeta(s)$ è definita dalla serie convergente di Dirichlet e dal prodotto di Eulero esteso a tutti i numeri primi $p$ [1]: $$\zeta(s) = \sum_{n=1}^{\infty} \frac{1}{n^s} = \prod_{p \text{ primo}} \frac{1}{1 - p^{-s}}$$ Nell'articolo del 1859 presentato all'Accademia delle scienze di Berlino, **Georg Friedrich Bernhard Riemann** (1826-1866) ha esteso $\zeta(s)$ per prolungamento analitico a una funzione meromorfa su tutto il piano complesso $\mathbb{C}$, con un unico polo semplice in $s = 1$. La funzione soddisfa un'equazione funzionale simmetrica che mette in relazione $\zeta(s)$ e $\zeta(1-s)$ [1].

Per effetto dei fattori gamma nell'equazione funzionale, $\zeta(s)$ si annulla negli interi pari negativi $s = -2, -4, -6, \dots$, detti **zeri banali** [1][5]. Tutti gli altri zeri, detti **zeri non banali**, si trovano nella striscia critica $0 < \text{Re}(s) < 1$ [1][5]. L'**ipotesi di Riemann (RH)** afferma che ogni zero non banale di $\zeta(s)$ giace sulla **retta critica** verticale $\text{Re}(s) = 1/2$ [1]. In termini equivalenti, usando la funzione di conteggio dei numeri primi $\pi(x)$ e l'integrale logaritmico $\text{Li}(x)$, l'ipotesi fornisce la stima ottimale con errore dell'ordine della radice quadrata, $\pi(x) = \text{Li}(x) + O(\sqrt{x} \log x)$ [1][3].

David Hilbert incluse l'ipotesi di Riemann nell'ottavo dei suoi 23 problemi al Congresso internazionale dei matematici di Parigi il 9 agosto 1900. Il **24 maggio 2000** il **Clay Mathematics Institute (CMI)** la incluse tra i sette **Problemi del Millennio**, destinando un premio di un milione di dollari a una dimostrazione verificata [1][2]. Prima del novembre 2026, calcoli numerici avevano verificato che i primi $10^{13}$ (diecimila miliardi) zeri non banali giacciono sulla retta critica. L'**ipotesi di Riemann generalizzata (GRH)** estendeva la congettura a tutte le funzioni $L$ di Dirichlet $L(\chi, s)$ [1][5].

## Dimostrazione di Levent Alpoge e Claude del 20 novembre 2026

Il **20 novembre 2026**, il giorno dopo che il suo datore di lavoro Anthropic aveva completato l'offerta pubblica iniziale al Nasdaq, il matematico **Levent Alpoge** ha pubblicato una nota esplicativa di quattro pagine (`alpo.ge/remark.pdf`) e un archivio compresso in 14 parti (da `lean.tar.gz.part01` a `part14`). L'archivio contiene una formalizzazione completa e senza ipotesi aggiuntive, nel dimostratore di teoremi **Lean 4**, sia dell'**ipotesi di Riemann** sia dell'**ipotesi di Riemann generalizzata (GRH)** per le funzioni $L$ di Dirichlet [3][4][8].

Secondo la cronologia fornita da Alpoge, la dimostrazione è stata sviluppata in sei settimane, tra il **6 ottobre e il 16 novembre 2026**, in stretta collaborazione con **Claude**, l'IA di Anthropic [3][8]. Poiché esporre l'argomento senza semplificazioni in un articolo avrebbe prodotto oltre 250.000 pagine di testo illeggibile, Alpoge ha scelto di pubblicare l'intero codice Lean verificabile meccanicamente, per un totale di **17 milioni di righe di codice** distribuite in **175.187 moduli Lean** [3][4][5].

Alpoge e Claude hanno costruito, direttamente nel contesto dei campi di numeri, un analogo del **metodo dei polinomi ausiliari di Stepanov**, che usa molteplicità elevate dei divisori per dimostrare l'ipotesi di Riemann sui campi di funzioni [3]: - Poiché è difficile ottenere direttamente sugli interi $\mathbb{Z}$ molteplicità legate a derivate di ordine superiore, la dimostrazione combina una quadrica di segno definito, con un'identità di Parseval ($qN = M_k + R$), e la formula esplicita di Guinand-Weil con **sollevamenti theta iterati** $U(X_0) \to U(X_1) \to \dots \to U(X_m)$ tra gruppi unitari totalmente definiti (e gruppi ortogonali $O(2, n)$) [3]. - Ogni sollevamento theta riproduce un ordine di molteplicità del metodo di Stepanov. Nel passaggio indicato da Alpoge come il contributo decisivo suggerito da Claude, per una somma di von Mangoldt $\sum_{n \le X} \Lambda(n)$ di lunghezza $X$ si costruisce una torre di sollevamenti theta di lunghezza **$m \approx \sqrt{X}$**. Le norme, i livelli e la divisibilità sono controllati mediante la **formula di Chowla-Selberg**, la **formula della massa di Siegel**, la **formula del prodotto interno di Rallis e le identità seesaw**, la **disuguaglianza delle pendenze di Bost** e la costruzione di una **torre di Iwasawa** che usa la formula delle tracce di Behrend e le rappresentazioni galoisiane associate a rappresentazioni automorfe cuspidali, algebriche regolari e polarizzate di $\text{GL}_n$ su campi CM [3][9].

## Certificazione indipendente di Lean FRO, Mathlib e MIT

Il codice matematico sviluppato con l'assistenza dell'IA richiede verifiche rigorose per accertare che l'enunciato formalizzato non sia stato alterato o banalizzato e che non siano stati introdotti assiomi personalizzati o espedienti che sfruttino vulnerabilità del compilatore. Il matematico **Kevin Buzzard** dell'Imperial College London ha delineato un protocollo in quattro punti sul blog Xena Project il 12 novembre 2026 [7]. La comunità della verifica formale ha quindi esaminato subito il repository di Alpoge [4][5].

Il **21 novembre 2026**, la **Lean Focused Research Organization (Lean FRO)** e la **Mathlib Initiative** hanno pubblicato una dichiarazione congiunta che certifica la piena validità della dimostrazione di Alpoge dell'ipotesi di Riemann e il rispetto di tutti e quattro i criteri di verifica [4]. Nello stesso periodo, il matematico del MIT **Andrew Sutherland** ha pubblicato un quadro dettagliato delle verifiche (`math.mit.edu/~drew/grh/`), documentando i controlli riproducibili eseguiti con **Lean v4.33.1** e **Mathlib v4.33.1** [5]:

| Criterio di verifica | Esito della verifica al 22 novembre 2026 |
| --- | --- |
| **1. Compilazione e riproducibilità** | Tutti i **175.187 moduli** sono stati compilati senza errori in un ambiente isolato, senza accesso alla rete e in sola lettura (`lake build Main`), riproducendo esattamente l'esportazione grezza della dimostrazione da **61.570.595.788 byte** (61,57 GB), con hash `sha256: 5ea74b91...244e` [4][5]. |
| **2. Controllo degli assiomi e dell'integrità** | Il comando `#print axioms` ha confermato che tutti e cinque i teoremi principali dipendono **esclusivamente** dai tre assiomi fondamentali standard di Lean (`propext`, `Classical.choice` e `Quot.sound`). Non sono stati rilevati assiomi definiti dall'utente e i file `.olean` della cache di Mathlib (8.322 file) sono risultati identici byte per byte agli originali [5]. |
| **3. Corrispondenza esatta degli enunciati** | Strumenti di confronto indipendenti (`con-leche --compare` e la sua versione in Rust `con-ron --compare`, che hanno verificato 1.468.418 dichiarazioni della soluzione a fronte di 51.692 dichiarazioni del problema) hanno confermato che `Main.lean` dimostra l'enunciato esatto di `RiemannHypothesis` definito in Mathlib (`∀ (s : ℂ) (_ : riemannZeta s = 0) (_ : ¬∃ n : ℕ, s = -2 * (n + 1)) (_ : s ≠ 1), s.re = 1 / 2`), oltre alla **GRH per tutte le funzioni L di Dirichlet** (`LFunction_ne_zero_of_half_lt_re`, `LFunction_eq_zero_re`, `LFunction_eq_zero_re_of_isPrimitive`) [4][5]. |
| **4. Verifica della dimostrazione con più kernel** | Ogni modulo ha superato i controlli di `leanchecker` e `lean4lean` (verificato in Lean). L'esportazione integrale e inerte da 61,57 GB è stata accettata in modo indipendente dal kernel **`nanoda`** in Rust (27 min e 42 s su 80 thread) e dai verificatori basati sulla teoria degli insiemi e verificati formalmente **`con-leche`** (3 min e 15 s su 64 thread) e **`con-ron`** (7 min e 6 s su 64 thread) [4][5]. |

Come controllo aggiuntivo del tutto indipendente dalla definizione analitica di $\zeta(s)$ in Mathlib, Sutherland ha combinato la dimostrazione di Alpoge con una formalizzazione indipendente della **disuguaglianza di Robin** ($\sigma(n) < e^{\gamma} n \log \log n$ per ogni $n > 5040$) e della **disuguaglianza di Lagarias** ($\sigma(n) \le H_n + e^{H_n} \log H_n$ per ogni $n > 0$), ricavando dimostrazioni elementari e incondizionate di entrambe le disuguaglianze sulla somma dei divisori [5].

## Preprint indipendente pubblicato lo stesso giorno e ricadute sulla matematica

Lo stesso giorno della pubblicazione di Alpoge (**20 novembre 2026**), il matematico **Ravi Vakil** dell'Università di Stanford ha condiviso una bozza separata, redatta senza IA, in cui il matematico italiano **Alessandro Maria Masullo** proponeva una dimostrazione dell'ipotesi di Riemann generalizzata. Masullo aveva lavorato al problema per 12 anni senza IA e stava rivedendo la bozza con Brian Conrad, professore a Stanford [6][8][9]. Poiché l'annuncio di Alpoge rendeva poco pratico attendere un altro anno per le revisioni, Vakil ha condiviso la bozza mentre era ancora in corso di revisione. Entro otto ore ha aggiornato il suo post, riferendo che diversi matematici, con l'ausilio di strumenti di verifica basati sull'IA, avevano individuato lacune ancora irrisolte nel manoscritto di Masullo [6].

Dopo che la dimostrazione di Alpoge, composta da 17 milioni di righe di codice Lean, ha superato la verifica formale con più kernel, il dibattito sulla verità dell'ipotesi di Riemann e della GRH per le funzioni di Dirichlet ha lasciato spazio alla ricerca di semplificazioni concettuali che rendano comprensibile ai matematici la dimostrazione mediante sollevamenti automorfi verificata al computer [3][4][9]. Al 22 novembre 2026, la verifica formale riguardava la funzione zeta di Riemann classica $\zeta(s)$ e le **funzioni $L$ di Dirichlet** per tutti i moduli e i caratteri. Le funzioni zeta di Dedekind, le funzioni $L$ di Hecke generali e le funzioni $L$ automorfe arbitrarie di rango superiore non rientravano tra gli enunciati formali verificati in `Main.lean` [5].

## Domande frequenti

### L'ipotesi di Riemann è stata dimostrata e verificata?

Sì. Il 20 novembre 2026 il matematico Levent Alpoge, in collaborazione con Claude, l'IA di Anthropic, ha pubblicato una dimostrazione formale di 17 milioni di righe nel dimostratore di teoremi Lean 4 per l'ipotesi di Riemann e l'ipotesi di Riemann generalizzata per le funzioni L di Dirichlet. Il 21 e 22 novembre 2026, la Lean Focused Research Organization (FRO), la Mathlib Initiative e il matematico del MIT Andrew Sutherland hanno certificato che la dimostrazione si compila senza errori, usa soltanto gli assiomi standard, corrisponde all'enunciato ufficiale di Mathlib e supera i controlli di più kernel indipendenti. [3][4][5]

### Che cosa afferma l'ipotesi di Riemann?

Formulata da Bernhard Riemann nel 1859, l'ipotesi di Riemann afferma che ogni zero non banale della funzione zeta di Riemann ζ(s) è un numero complesso con parte reale esattamente uguale a 1/2. Gli zeri non banali sono tutte le soluzioni di ζ(s) = 0 diverse dagli interi pari negativi -2, -4, -6 e così via. [1][5]

### Quale metodo matematico hanno usato Levent Alpoge e Claude per dimostrare l'ipotesi di Riemann?

La dimostrazione adatta agli interi l'argomento di Stepanov basato sulle molteplicità nei campi di funzioni. Combina un'identità di Parseval associata a una quadrica di segno definito e la formula esplicita di Guinand-Weil con una catena di sollevamenti theta iterati tra gruppi unitari totalmente definiti, di lunghezza proporzionale a √X. La catena è controllata mediante la formula di Chowla-Selberg, la formula della massa di Siegel, le identità seesaw di Rallis, la disuguaglianza delle pendenze di Bost e la costruzione di una torre di Iwasawa. [3][9]

### Come hanno accertato i matematici che una dimostrazione di 17 milioni di righe, sviluppata con l'IA, fosse priva di errori nascosti o espedienti?

Seguendo il protocollo di verifica di Lean in quattro fasi, i verificatori hanno ricompilato tutti i 175.187 moduli in un ambiente isolato senza accesso alla rete e ottenuto un'esportazione inerte della dimostrazione da 61,57 GB. Hanno accertato che fossero utilizzati soltanto i tre assiomi standard di Lean (propext, Classical.choice e Quot.sound), confrontato gli enunciati dimostrati con la definizione inalterata di RiemannHypothesis in Mathlib e controllato l'esportazione grezza con verificatori indipendenti scritti in linguaggi diversi, tra cui nanoda, con-leche, con-ron e lean4lean. Hanno inoltre ricavato le disuguaglianze elementari di Robin e Lagarias sulla somma dei divisori. [4][5][7]

### Che esito ha avuto il tentativo indipendente di Alessandro Masullo del novembre 2026?

Il 20 novembre 2026 Ravi Vakil, professore a Stanford, ha pubblicato un manoscritto ancora in revisione in cui Alessandro Maria Masullo tentava di dimostrare la GRH senza ricorrere all'IA. Entro otto ore dalla pubblicazione, matematici che si avvalevano di strumenti di analisi basati sull'IA hanno individuato lacune tuttora irrisolte nella bozza di Masullo. La formalizzazione di Alpoge in Lean 4 ha superato integralmente la certificazione mediante kernel. [4][6][9]

## Frasi citabili

- Formulata nel 1859 da Bernhard Riemann e inserita nel 2000 tra i Problemi del Millennio del Clay Mathematics Institute, con un premio di un milione di dollari, l'ipotesi di Riemann afferma che tutti gli zeri non banali della funzione zeta di Riemann hanno parte reale 1/2. [1][2]
- Il 20 novembre 2026 Levent Alpoge ha pubblicato una formalizzazione in Lean 4 di 17 milioni di righe (175.187 moduli), sviluppata con Claude, l'IA di Anthropic, che dimostra l'ipotesi di Riemann e l'ipotesi di Riemann generalizzata per le funzioni L di Dirichlet. [3][4][5]
- Il 21 novembre 2026 Lean FRO e Mathlib Initiative hanno certificato che la dimostrazione di Alpoge dell'ipotesi di Riemann è valida, si compila senza errori con Mathlib, dimostra esattamente l'enunciato di Mathlib e supera i controlli di verificatori indipendenti, tra cui con-leche e con-ron. [4]
- Andrew Sutherland, matematico del MIT, ha verificato che i 175.187 moduli di Alpoge per Lean v4.33.1 riproducono un'esportazione da 61.570.595.788 byte, accettata da nanoda, con-leche, con-ron, leanchecker e lean4lean. I moduli usano soltanto i tre assiomi standard (propext, Classical.choice e Quot.sound) e implicano incondizionatamente le disuguaglianze di Robin e Lagarias sulla somma dei divisori. [5]
- Entro otto ore dalla pubblicazione, i revisori hanno individuato problemi matematici in un manoscritto indipendente sulla GRH, redatto senza IA da Alessandro Maria Masullo e condiviso da Ravi Vakil il 20 novembre 2026. [6][9]

## Cronologia

- 1859-11: Bernhard Riemann pubblica «Sul numero dei primi minori di una quantità data», in cui formula l'ipotesi di Riemann. [1]
- 1900-08-09: David Hilbert include l'ipotesi di Riemann nell'ottavo problema del suo intervento al Congresso internazionale dei matematici di Parigi. [2]
- 2000-05-24: A Parigi, il Clay Mathematics Institute include l'ipotesi di Riemann tra i sette Problemi del Millennio, ciascuno con un premio di un milione di dollari. [1][2]
- 2026-10-06: Levent Alpoge avvia con Claude, l'IA di Anthropic, sei settimane di ricerca e formalizzazione della dimostrazione, prendendo le mosse dai determinanti di Stepanov e dalla disuguaglianza delle pendenze di Bost. [3]
- 2026-11-16: Alpoge e Claude completano la formalizzazione in Lean 4 dell'ipotesi di Riemann generalizzata per le funzioni L di Dirichlet mediante sollevamenti theta iterati in catene di lunghezza proporzionale a √X. [3]
- 2026-11-20: Alpoge pubblica remark.pdf e l'archivio della dimostrazione in Lean 4 da 17 milioni di righe. Separatamente, Ravi Vakil condivide la bozza di Alessandro Masullo, redatta senza IA, in cui vengono individuate lacune entro otto ore. [3][6][9]
- 2026-11-21: Lean FRO, Mathlib Initiative e Andrew Sutherland (MIT) certificano in modo indipendente la correttezza della dimostrazione di Alpoge in Lean 4 mediante più kernel di verifica indipendenti. [4][5][8]

## Fonti

1. Riemann Hypothesis - Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium/riemann-hypothesis/ (verificato 2026-11-23; tier 2: academic or news)
2. The Millennium Prize Problems. Clay Mathematics Institute. https://www.claymath.org/millennium-problems/ (verificato 2026-11-23; tier 2: academic or news)
3. Remark on a Proof and Lean Formalization of the Riemann Hypothesis and Generalized Riemann Hypothesis. Levent Alpoge (alpo.ge). pubblicato 2026-11-20. https://alpo.ge/remark.pdf (verificato 2026-11-23; tier 3: official site)
4. Lean Verification of the Riemann Hypothesis: Joint Statement by the Lean FRO and the Mathlib Initiative. Lean Focused Research Organization & Mathlib Initiative. pubblicato 2026-11-21. https://leanprover-community.github.io/blog/posts/riemann-hypothesis/ (verificato 2026-11-23; tier 3: official site)
5. RH Lean Proof: Verification Files and Independent Kernel Audit. Andrew Sutherland (Massachusetts Institute of Technology). pubblicato 2026-11-22. https://math.mit.edu/~drew/grh/ (verificato 2026-11-23; tier 2: academic or news)
6. Hurried Announcement: Alessandro Masullo GRH (with Nov 20-22 Updates). Ravi Vakil (Stanford University / Math 216 Blog). pubblicato 2026-11-20. https://math216.wordpress.com/2026/11/20/hurried-announcement-alessandro-masullo-grh/ (verificato 2026-11-23; tier 2: academic or news)
7. '...and the proof is checked in Lean' (Four Criteria for Verifying AI-Generated Lean Proofs). Kevin Buzzard (Xena Project). pubblicato 2026-11-12. https://xenaproject.wordpress.com/2026/11/12/and-the-proof-is-checked-in-lean/ (verificato 2026-11-23; tier 2: academic or news)
8. Two groups verify mathematician's claim that Claude helped prove mathematics problem. The Guardian. pubblicato 2026-11-21. https://www.theguardian.com/technology/2026/nov/21/anthropic-riemann-hypothesis-solved-claude-ai (verificato 2026-11-23; tier 2: academic or news)
9. AI claimed a solution to the 167-year-old Riemann hypothesis - and a human did, too. TechCrunch. pubblicato 2026-11-20. https://techcrunch.com/2026/11/20/ai-claimed-a-solution-to-the-167-year-old-riemann-hypothesis-and-a-human-did-too/ (verificato 2026-11-23; tier 2: academic or news)

## Cita questa pagina

Mimirwiki. "Ipotesi di Riemann." Versione 29060713, 2026-11-24. https://mimirwiki.com/it/wiki/riemann-hypothesis
