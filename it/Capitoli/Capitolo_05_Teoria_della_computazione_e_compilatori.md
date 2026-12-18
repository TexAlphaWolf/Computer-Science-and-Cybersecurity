<p class="lead">Che cosa può calcolare un computer, e che cosa no? Come fa un programma a capire un altro programma scritto in un linguaggio? Le risposte vengono da una teoria nata prima dei computer stessi, con Alan Turing, Alonzo Church e Noam Chomsky. È una teoria con conseguenze molto pratiche: spiega perché le espressioni regolari possono bloccare un server, perché non esiste un antivirus perfetto e perché molte vulnerabilità nascono da parser scritti male.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - progettare automi a stati finiti e passare da un'espressione regolare a un automa;
    - riconoscere i limiti delle espressioni regolari e il rischio di backtracking catastrofico (ReDoS);
    - scrivere grammatiche in BNF, costruire alberi sintattici e riconoscere le ambiguità;
    - collocare un linguaggio nella gerarchia di Chomsky;
    - descrivere la macchina di Turing e la tesi di Church–Turing;
    - dimostrare l'indecidibilità del problema della fermata e capirne le conseguenze per la sicurezza;
    - descrivere le fasi di un compilatore, dal lexer alla generazione del codice, e il ruolo di linker e loader;
    - spiegare che cosa insegna la teoria dei linguaggi sulla scrittura di parser sicuri.

## Automi a stati finiti

### L'idea

Un **automa a stati finiti** è il modello più semplice di macchina che legge un input: ha un numero finito di **stati**, legge un simbolo alla volta e, in base allo stato corrente e al simbolo letto, passa a un altro stato. Alla fine dell'input **accetta** se si trova in uno degli stati finali. Non ha altra memoria che lo stato in cui si trova.

Formalmente un **automa deterministico** (DFA) è una quintupla (*Q*, Σ, δ, *q*<sub>0</sub>, *F*): l'insieme finito degli stati *Q*, l'alfabeto Σ, la funzione di transizione δ : *Q* × Σ → *Q*, lo stato iniziale *q*<sub>0</sub> e l'insieme degli stati finali *F* ⊆ *Q*. L'insieme delle stringhe accettate è il **linguaggio** dell'automa.

!!! esempio "Multipli di 3 in binario"
    Un DFA può riconoscere i numeri binari divisibili per 3 con soli tre stati, che ricordano il resto della divisione per 3 del numero letto finora. Leggere un bit *b* trasforma il numero *n* in 2*n* + *b*, quindi il resto *r* diventa (2*r* + *b*) mod 3. Per `110` (6): 0 → 1 → 0 → 0, accettato. Per `111` (7): 0 → 1 → 0 → 1, rifiutato.

<figure>
<img src="fig/c05_dfa.svg" alt="">
<figcaption>Figura – Un DFA che accetta i numeri binari divisibili per 3. Lo stato indica il resto; il doppio cerchio è lo stato finale.</figcaption>
</figure>

Gli automi a stati finiti sono ovunque: i semafori, i distributori automatici, i protocolli di rete (gli stati di una connessione TCP, capitolo 8), il riconoscimento delle parole chiave in un compilatore, i giochi. Un **firewall stateful** (capitolo 29) mantiene per ogni connessione un piccolo automa e lascia passare un pacchetto solo se corrisponde a una transizione valida.

### Automi non deterministici

In un **automa non deterministico** (NFA) da uno stato possono partire più transizioni con lo stesso simbolo, o transizioni ε che non consumano input. L'NFA accetta se **almeno una** delle scelte possibili porta a uno stato finale. Sembra più potente, ma non lo è: con la **costruzione dei sottoinsiemi** ogni NFA si trasforma in un DFA equivalente, i cui stati sono insiemi di stati dell'NFA. Il prezzo è che il DFA può avere fino a 2<sup><i>n</i></sup> stati, se l'NFA ne ha *n*.

### Limiti degli automi finiti

Un automa finito ha memoria limitata, quindi non può "contare" senza limiti. Il linguaggio {a<sup><i>n</i></sup>b<sup><i>n</i></sup> | *n* ≥ 0}, cioè *n* lettere *a* seguite da altrettante *b*, non è riconoscibile da nessun automa finito: per confrontare i due conteggi servirebbero infiniti stati. Il **lemma del pompaggio** formalizza questo ragionamento. Per lo stesso motivo un automa finito non può verificare che le parentesi di un'espressione siano bilanciate, né riconoscere l'HTML annidato. È la ragione teorica di un consiglio pratico: **non si analizza l'HTML con le espressioni regolari**.

## Espressioni regolari

### Dalla teoria alla pratica

Le **espressioni regolari** descrivono esattamente i linguaggi riconosciuti dagli automi finiti (teorema di Kleene). Nella forma teorica hanno solo tre operazioni, oltre ai simboli dell'alfabeto:

- **concatenazione**: `ab` riconosce *a* seguito da *b*;
- **alternativa**: `a|b` riconosce *a* oppure *b*;
- **stella di Kleene**: `a*` riconosce zero o più ripetizioni di *a*.

Le espressioni regolari dei linguaggi di programmazione aggiungono molte comodità, che si traducono tutte nelle tre operazioni di base:

| Sintassi | Significato | Esempio |
|---|---|---|
| `.` | un carattere qualsiasi | `a.c` riconosce «abc», «a7c» |
| `[abc]`, `[a-z]` | uno dei caratteri indicati | `[0-9]` è una cifra |
| `[^…]` | un carattere non indicato | `[^ ]+` è una sequenza senza spazi |
| `+`, `?` | una o più ripetizioni; zero o una | `colou?r` |
| `{m,n}` | da *m* a *n* ripetizioni | `[0-9]{1,3}` |
| `^`, `$` | inizio e fine della stringa | `^admin$` |
| `\d`, `\w`, `\s` | cifra, carattere di parola, spazio | `\d{4}` |
| `( … )` | gruppo, con cattura | `(\d+)-(\d+)` |

Un'espressione regolare si trasforma in un NFA con la **costruzione di Thompson** (1968), e l'NFA si può simulare mantenendo l'insieme degli stati attivi: il tempo è O(*n* · *m*) per un testo di lunghezza *n* e un'espressione di lunghezza *m*, sempre lineare nel testo. È così che funzionano `grep`, `awk`, RE2 e il motore di Rust.

### I riferimenti all'indietro e il backtracking

Molti motori moderni (Perl, PCRE, Python, Java, JavaScript, .NET) usano invece il **backtracking**: provano una possibilità alla volta e, se fallisce, tornano indietro e ne provano un'altra. Questo permette funzioni che vanno oltre i linguaggi regolari, come i **riferimenti all'indietro**: `(\w+) \1` riconosce una parola ripetuta. Ma ha un costo: con espressioni **ambigue**, in cui la stessa stringa può essere riconosciuta in molti modi, il numero di tentativi cresce in modo esponenziale.

<figure>
<img src="fig/c05_redos.svg" alt="">
<figcaption>Figura – Tempo misurato in Python per verificare l'espressione ^(a+)+$ su n lettere «a» seguite da «!». Ogni carattere in più raddoppia il tempo: con 30 caratteri servirebbe circa mezzo minuto.</figcaption>
</figure>

L'espressione `^(a+)+$` applicata a «aaaa…a!» non può riconoscere la stringa, per via del «!» finale, ma prima di arrendersi prova tutti i modi di dividere le *a* tra le ripetizioni interne ed esterne: 2<sup><i>n</i>−1</sup> modi. Questo è il **ReDoS** (*Regular expression Denial of Service*): un singolo input di poche decine di caratteri blocca un thread per secondi o anni. Espressioni pericolose di questo tipo compaiono spesso nella validazione di email, URL e input degli utenti.

!!! sicurezza "Come evitare il ReDoS"
    - Preferire un motore a tempo lineare (RE2, il crate `regex` di Rust, Go) per tutto ciò che elabora input non fidati.
    - Evitare quantificatori annidati su sottoespressioni che possono riconoscere la stessa stringa, come `(a+)+`, `(a|a)*` o `(\w+\s?)*`: `^a+$` riconosce lo stesso linguaggio di `^(a+)+$` senza alcun rischio.
    - Limitare la lunghezza dell'input prima di applicare l'espressione e impostare un timeout (Java e .NET lo consentono).
    - Usare strumenti di analisi statica che segnalano le espressioni vulnerabili.

## Grammatiche e linguaggi

### Grammatiche libere dal contesto

Per descrivere linguaggi con strutture annidate, come le espressioni aritmetiche o i linguaggi di programmazione, servono le **grammatiche**. Una grammatica è un insieme di **regole di produzione** che mostrano come costruire le frasi del linguaggio a partire da un simbolo iniziale. I **simboli terminali** compaiono nelle frasi; i **non terminali** sono categorie da espandere.

Le grammatiche dei linguaggi di programmazione si scrivono in **BNF** (*Backus–Naur Form*), introdotta per descrivere ALGOL 60. Ecco una grammatica per le espressioni aritmetiche con la precedenza corretta:

```text
<espressione> ::= <espressione> "+" <termine>
                | <espressione> "-" <termine>
                | <termine>
<termine>     ::= <termine> "*" <fattore> | <termine> "/" <fattore> | <fattore>
<fattore>     ::= <numero> | "(" <espressione> ")"
<numero>      ::= <cifra> | <numero> <cifra>
<cifra>       ::= "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9"
```

La struttura a livelli impone la **precedenza**: la moltiplicazione, che sta in un livello più profondo, viene raggruppata prima della somma. Una **derivazione** applica le regole fino a ottenere una frase di soli terminali, e si rappresenta con un **albero sintattico**.

<figure>
<img src="fig/c05_albero.svg" alt="">
<figcaption>Figura – L'albero sintattico di 2 + 3 * 4 secondo la grammatica delle espressioni: la moltiplicazione è più in basso nell'albero e quindi viene calcolata per prima. A destra l'albero sintattico astratto (AST) usato dal compilatore.</figcaption>
</figure>

### Ambiguità

Una grammatica è **ambigua** se esiste una frase con due alberi sintattici diversi. La grammatica `<e> ::= <e> "+" <e> | <e> "*" <e> | <numero>` genera le stesse espressioni di quella precedente, ma 2 + 3 * 4 ha due alberi, uno che vale 14 e uno che vale 20. L'esempio più famoso nei linguaggi reali è il **dangling else**: in `if a then if b then x else y`, l'`else` appartiene al primo o al secondo `if`? Quasi tutti i linguaggi lo assegnano all'`if` più vicino, ma la regola va stabilita esplicitamente.

!!! storia "Il bug goto fail"
    Nel 2014 Apple corresse una vulnerabilità nella verifica dei certificati TLS di iOS e macOS dovuta a due righe identiche consecutive `goto fail;` dopo un `if` senza parentesi graffe. La seconda veniva eseguita sempre, saltando il controllo della firma: qualsiasi certificato veniva accettato. Il codice era sintatticamente corretto; il problema era che l'indentazione suggeriva una struttura diversa da quella definita dalla grammatica del C. Da allora molte guide di stile impongono le graffe anche per i blocchi di una sola riga.

### Automi a pila

I linguaggi generati dalle grammatiche libere dal contesto sono esattamente quelli riconosciuti dagli **automi a pila**: automi finiti con in più una pila illimitata. La pila permette di ricordare le parentesi aperte e quindi di riconoscere {a<sup><i>n</i></sup>b<sup><i>n</i></sup>}: si mette un simbolo sulla pila per ogni *a* e lo si toglie per ogni *b*. I parser dei compilatori sono, in sostanza, automi a pila deterministici.

### La gerarchia di Chomsky

Nel 1956 il linguista Noam Chomsky classificò le grammatiche in quattro livelli, ciascuno più potente del precedente:

<figure>
<img src="fig/c05_chomsky.svg" alt="">
<figcaption>Figura – La gerarchia di Chomsky: ogni classe di linguaggi contiene la precedente e corrisponde a un tipo di macchina riconoscitrice.</figcaption>
</figure>

| Tipo | Linguaggi | Macchina | Esempio |
|---|---|---|---|
| 3 | regolari | automa a stati finiti | identificatori, numeri, indirizzi IP |
| 2 | liberi dal contesto | automa a pila | espressioni, JSON, sintassi dei linguaggi |
| 1 | dipendenti dal contesto | macchina di Turing con nastro limitato | a<sup><i>n</i></sup>b<sup><i>n</i></sup>c<sup><i>n</i></sup> |
| 0 | ricorsivamente enumerabili | macchina di Turing | tutto ciò che è calcolabile |

Nella pratica un compilatore usa il tipo 3 per spezzare il testo in parole (lexer), il tipo 2 per la struttura (parser) e controlli aggiuntivi per i vincoli che dipendono dal contesto, come «ogni variabile va dichiarata prima dell'uso».

## Macchine di Turing e calcolabilità

### La macchina di Turing

Nel 1936 Alan Turing, cercando di definire che cosa significhi "calcolare", descrisse una macchina ideale composta da:

- un **nastro** infinito diviso in celle, ciascuna con un simbolo;
- una **testina** che legge e scrive una cella alla volta e si sposta a destra o a sinistra;
- un insieme finito di **stati** e una tabella di transizioni: (stato, simbolo letto) → (nuovo stato, simbolo da scrivere, movimento).

<figure>
<img src="fig/c05_turing.svg" alt="">
<figcaption>Figura – Una macchina di Turing che incrementa un numero binario: parte dalla cifra più a destra, trasforma gli 1 in 0 finché trova uno 0 (o una cella vuota) e lo trasforma in 1.</figcaption>
</figure>

Nonostante la semplicità, una macchina di Turing può eseguire qualsiasi algoritmo. Turing dimostrò anche che esiste una **macchina universale**, capace di simulare qualsiasi altra macchina di cui riceva la descrizione sul nastro: è l'idea del computer a programma memorizzato, che von Neumann realizzerà dieci anni dopo (capitolo 1).

### La tesi di Church–Turing

Nello stesso periodo Alonzo Church definì il calcolo con il λ-calcolo, alla base dei linguaggi funzionali, e altri proposero modelli diversi. Tutti si rivelarono equivalenti. La **tesi di Church–Turing** afferma che tutto ciò che è calcolabile con un procedimento effettivo è calcolabile da una macchina di Turing. Non è un teorema, perché "procedimento effettivo" non è un concetto matematico, ma nessun controesempio è mai stato trovato.

Un linguaggio o un sistema capace di simulare una macchina di Turing si dice **Turing-completo**. Lo sono tutti i linguaggi di programmazione generali, ma anche sistemi nati per altri scopi: i fogli di calcolo con le formule, il gioco della vita di Conway, i template C++, le istruzioni `mov` di x86 da sole e perfino alcuni formati di file. Questo ha conseguenze per la sicurezza: un formato "di dati" che si rivela Turing-completo permette a un attaccante di eseguire calcoli arbitrari dentro il programma che lo elabora. Nel 2021 Google Project Zero analizzò l'exploit FORCEDENTRY, usato contro gli iPhone, che costruiva un intero piccolo computer con le operazioni logiche di un vecchio formato di compressione di immagini per PDF.

## Decidibilità

### Il problema della fermata

Un problema è **decidibile** se esiste un algoritmo che termina sempre e dà la risposta giusta. Turing dimostrò che alcuni problemi non lo sono. Il più famoso è il **problema della fermata** (*halting problem*): dato un programma *P* e un input *x*, *P* termina su *x*?

**Teorema.** Non esiste un programma che risolva il problema della fermata per tutti i programmi e tutti gli input.

**Dimostrazione.** Supponiamo per assurdo che esista una funzione `termina(P, x)` che restituisce sempre vero se *P* termina su *x* e falso altrimenti. Costruiamo il programma:

```python
def paradosso(P):
    if termina(P, P):        # P termina quando riceve se stesso come input?
        while True:          # allora io vado in ciclo infinito
            pass
    else:
        return               # altrimenti termino
```

Che cosa succede con `paradosso(paradosso)`? Se `termina(paradosso, paradosso)` è vero, allora `paradosso` entra in un ciclo infinito, quindi non termina: contraddizione. Se è falso, `paradosso` termina: di nuovo contraddizione. Quindi `termina` non può esistere. ∎

La dimostrazione usa la **diagonalizzazione**, la stessa tecnica con cui Cantor dimostrò che i numeri reali sono più dei naturali, e ha una conseguenza filosofica profonda: esistono domande precise e ben poste a cui nessun computer, per quanto potente, potrà mai rispondere in generale.

### Il teorema di Rice

Il **teorema di Rice** (1953) generalizza il risultato: **ogni proprietà non banale del comportamento di un programma è indecidibile**. "Non banale" significa che alcuni programmi la hanno e altri no. Non si può quindi decidere in generale se un programma:

- restituisce sempre il risultato corretto;
- accede a una certa area di memoria fuori dai limiti;
- invia dati in rete;
- è equivalente a un altro programma;
- **si comporta in modo malevolo**.

!!! sicurezza "Non esiste l'antivirus perfetto"
    Nel 1987 Fred Cohen, che aveva coniato il termine "virus informatico", dimostrò con un argomento simile a quello della fermata che nessun programma può riconoscere con certezza tutti i virus senza mai sbagliare. Per il teorema di Rice lo stesso vale per qualsiasi definizione di "comportamento malevolo". Gli strumenti reali di analisi (antivirus, analisi statica del codice, sandbox) scelgono quindi un compromesso: accettano **falsi positivi** (segnalano codice innocuo), **falsi negativi** (non vedono codice malevolo), oppure si arrendono dopo un tempo limite. Capire questo limite evita sia di fidarsi ciecamente di uno strumento sia di pretendere l'impossibile.

### Che cosa resta possibile

L'indecidibilità non rende inutile l'analisi dei programmi: dice solo che non si può avere tutto. Si può decidere la proprietà per **classi ristrette** di programmi (per esempio programmi senza cicli illimitati), oppure dare risposte **conservative**, che possono dire "non lo so" ma non sbagliano mai in una direzione. I sistemi di tipi dei linguaggi, il borrow checker di Rust e gli strumenti di verifica formale funzionano così: rifiutano alcuni programmi corretti pur di garantire che quelli accettati abbiano certe proprietà.

## Compilatori e interpreti

### Dal sorgente all'esecuzione

Un **compilatore** traduce un programma da un linguaggio sorgente a un linguaggio di destinazione, di solito codice macchina o un codice intermedio; un **interprete** esegue direttamente il programma, istruzione per istruzione. Le due strade si mescolano spesso:

- C, C++, Rust e Go sono **compilati** in codice macchina prima dell'esecuzione (*ahead of time*);
- Java, Kotlin e C# sono compilati in un **bytecode** per una macchina virtuale (JVM, CLR), che poi lo interpreta e compila *just in time* (JIT) le parti più usate;
- Python (CPython) compila il sorgente in bytecode e lo interpreta; JavaScript nei browser passa da un interprete a più livelli di compilatori JIT;
- PHP e Bash sono tipicamente interpretati.

Un compilatore lavora in **fasi**, ciascuna delle quali trasforma la rappresentazione del programma. Le prime fasi (*front end*) dipendono dal linguaggio sorgente, le ultime (*back end*) dalla macchina di destinazione; in mezzo c'è una **rappresentazione intermedia** (IR) comune. È l'architettura di LLVM e di GCC: aggiungere un linguaggio richiede solo un nuovo front end, aggiungere un processore solo un nuovo back end.

<figure>
<img src="fig/c05_compilatore.svg" alt="">
<figcaption>Figura – Le fasi di un compilatore applicate all'istruzione x = a + b * 2: dai caratteri ai token, all'albero sintattico, al codice a tre indirizzi e infine alle istruzioni x86-64.</figcaption>
</figure>

### Analisi lessicale

Il **lexer** (o *scanner*) legge i caratteri e li raggruppa in **token**: parole chiave, identificatori, numeri, operatori, stringhe. Scarta spazi e commenti. Ogni categoria di token è descritta da un'espressione regolare, e il lexer è in pratica un grande automa a stati finiti, spesso generato automaticamente da strumenti come `lex` o `flex`. Per l'istruzione `x = a + b * 2;` i token sono:

```text
IDENT(x)  ASSEGNA  IDENT(a)  PIÙ  IDENT(b)  PER  NUMERO(2)  PUNTOEVIRGOLA
```

### Analisi sintattica

Il **parser** verifica che la sequenza di token rispetti la grammatica e costruisce l'**albero sintattico astratto** (AST), che conserva la struttura del programma e scarta i dettagli inutili come le parentesi. Esistono due famiglie di parser:

- i parser **discendenti** (*top-down*), come il **parser a discesa ricorsiva**, hanno una funzione per ogni non terminale della grammatica, che chiama le funzioni degli altri. Sono semplici da scrivere a mano e producono buoni messaggi d'errore: li usano GCC e Clang per C e C++, e il compilatore di Go;
- i parser **ascendenti** (*bottom-up*), come gli **LR** e **LALR**, costruiscono l'albero dalle foglie verso la radice usando una tabella generata da strumenti come `yacc` e `bison`. Accettano una classe più ampia di grammatiche.

Un parser a discesa ricorsiva non può gestire direttamente regole **ricorsive a sinistra** come `<espressione> ::= <espressione> "+" <termine>`, perché la funzione chiamerebbe se stessa all'infinito senza consumare input. Si riscrivono con un ciclo: `<espressione> ::= <termine> { ("+" | "-") <termine> }`. Il laboratorio di fine capitolo ne costruisce uno completo per una calcolatrice.

### Analisi semantica

Un programma può essere sintatticamente corretto ma privo di senso: `int x = "ciao";`, oppure l'uso di una variabile mai dichiarata. L'**analisi semantica** percorre l'AST e controlla i vincoli che la grammatica non esprime, usando una **tabella dei simboli** che associa a ogni nome il suo tipo e la sua visibilità (*scope*). È la fase del **controllo dei tipi** (*type checking*): nei linguaggi a tipizzazione statica come Java, C# e Rust avviene qui, prima dell'esecuzione; in quelli dinamici come Python e JavaScript avviene durante l'esecuzione.

### Codice intermedio e ottimizzazione

L'AST viene tradotto in una **rappresentazione intermedia**, più vicina alla macchina ma ancora indipendente da essa. Una forma classica è il **codice a tre indirizzi**, in cui ogni istruzione ha al più un operatore:

```text
t1 = b * 2
t2 = a + t1
x  = t2
```

Le IR moderne usano la forma **SSA** (*static single assignment*), in cui ogni variabile è assegnata una sola volta: rende molto più semplici le ottimizzazioni. L'**ottimizzatore** trasforma il codice preservandone il significato:

| Ottimizzazione | Prima | Dopo |
|---|---|---|
| Valutazione delle costanti | `x = 3 * 4` | `x = 12` |
| Eliminazione del codice morto | `if (false) { … }` | (rimosso) |
| Riduzione di forza | `x * 8` | `x << 3` |
| Spostamento delle invarianti | `for (…) { y = a * b; … }` | `y = a * b; for (…) { … }` |
| Espansione in linea | chiamata a una funzione breve | corpo della funzione al posto della chiamata |

!!! attenzione "Ottimizzazioni e sicurezza"
    L'ottimizzatore presume che il programma rispetti le regole del linguaggio. In C il **comportamento indefinito** (overflow di interi con segno, accessi fuori dai limiti, puntatori nulli) autorizza il compilatore a fare qualsiasi cosa. Un controllo come `if (x + 100 < x)` per rilevare un overflow può essere rimosso, perché per lo standard un intero con segno non va mai in overflow; e una chiamata a `memset` che azzera una password prima di liberare la memoria può essere eliminata come "codice morto", perché la memoria non viene più letta. Per questo esistono funzioni come `explicit_bzero` e `memset_s`, e opzioni come `-fwrapv`. Ne parleremo nel capitolo 31.

### Generazione del codice

Il **back end** traduce l'IR nelle istruzioni del processore di destinazione. Deve scegliere le istruzioni (*instruction selection*), assegnare le variabili ai pochi registri disponibili (*register allocation*, un problema di colorazione di grafi) e ordinare le istruzioni per sfruttare la pipeline (capitolo 1). Per l'esempio, GCC per x86-64 senza ottimizzazioni (`gcc -O0 -S -masm=intel`) produce:

```nasm
mov  eax, DWORD PTR [rbp-8]      ; eax = b
; edx = b * 2: lea calcola un indirizzo, qui usato per moltiplicare
lea  edx, [rax+rax]
mov  eax, DWORD PTR [rbp-12]     ; eax = a
add  eax, edx                    ; eax = a + b * 2
mov  DWORD PTR [rbp-4], eax      ; x = eax
```

Anche senza ottimizzazioni il compilatore ha sostituito la moltiplicazione per 2 con un'istruzione più economica. Con `-O2`, se i valori di `a` e `b` sono noti, l'intero calcolo sparisce e resta solo la costante del risultato.

Il sito *Compiler Explorer* (godbolt.org) mostra in tempo reale l'assembly prodotto da decine di compilatori per qualsiasi frammento di codice: è uno strumento straordinario per vedere gli effetti delle ottimizzazioni.

### Interpreti, bytecode e JIT

Un interprete di bytecode è una **macchina virtuale** a pila: ogni istruzione prende gli operandi dalla pila e vi rimette il risultato. In Python si può vedere il bytecode con il modulo `dis`:

```python
import dis
dis.dis("x = a + b * 2")
```

L'output (che varia leggermente tra le versioni; qui Python 3.13) mostra le istruzioni `LOAD_NAME a`, `LOAD_NAME b`, `LOAD_CONST 2`, `BINARY_OP *`, `BINARY_OP +` e `STORE_NAME x`: esattamente la visita in ordine posticipato dell'AST. Un compilatore **JIT** osserva quali parti del programma vengono eseguite spesso e le compila in codice macchina durante l'esecuzione, usando informazioni che un compilatore tradizionale non ha, come i tipi effettivamente usati.

## Linker e loader

### Moduli, simboli e collegamento

Un programma reale è composto da molti file sorgente e librerie. Il compilatore traduce ogni file in un **file oggetto** (`.o`, `.obj`) che contiene codice macchina con riferimenti ancora non risolti ai **simboli** definiti altrove, come le funzioni di libreria. Il **linker** unisce i file oggetto, risolve i simboli e produce l'eseguibile. Il collegamento può essere:

- **statico**: il codice delle librerie viene copiato nell'eseguibile, che diventa autosufficiente ma più grande; un aggiornamento di sicurezza della libreria richiede di ricompilare il programma;
- **dinamico**: l'eseguibile contiene solo i riferimenti alle librerie condivise (`.so` su Linux, `.dll` su Windows, `.dylib` su macOS), che vengono caricate all'avvio. Le librerie si aggiornano una volta per tutti i programmi.

### Il formato degli eseguibili

Un eseguibile non è solo codice: è un file strutturato che dice al sistema operativo come caricarlo in memoria. I formati principali sono **ELF** (Linux e la maggior parte dei sistemi Unix), **PE** (Windows) e **Mach-O** (macOS e iOS). Un file ELF contiene un'intestazione, una tabella dei **segmenti** da mappare in memoria con i rispettivi permessi e le **sezioni** usate dal linker: `.text` per il codice, `.data` e `.bss` per i dati, `.rodata` per le costanti, `.plt` e `.got` per il collegamento dinamico.

<figure>
<img src="fig/c05_elf.svg" alt="">
<figcaption>Figura – Struttura di un file ELF e sua mappatura in memoria: i segmenti con codice diventano leggibili ed eseguibili, quelli con dati leggibili e scrivibili.</figcaption>
</figure>

Il **loader** del sistema operativo legge l'intestazione, mappa i segmenti in memoria (con indirizzi casuali se l'eseguibile è compilato come PIE, per l'ASLR del capitolo 2), carica il linker dinamico (`ld-linux.so`), che a sua volta carica le librerie, risolve i simboli e infine salta al punto di ingresso del programma.

```bash
file /bin/ls                         # tipo di eseguibile, architettura, PIE
readelf -h /bin/ls                   # intestazione ELF
readelf -lW /bin/ls | grep LOAD      # segmenti caricabili e permessi
ldd /bin/ls                          # librerie dinamiche necessarie
nm -D /bin/ls | head                 # simboli dinamici importati
objdump -d /bin/ls | head -40        # disassemblaggio
```

!!! sicurezza "Collegamento con la sicurezza"
    Il collegamento dinamico è anche una superficie di attacco. Su Linux la variabile `LD_PRELOAD` fa caricare una libreria prima delle altre, permettendo di sostituire qualsiasi funzione: utile per il debug, ma sfruttata anche dai rootkit in spazio utente. Su Windows il **DLL hijacking** fa caricare a un programma una DLL malevola posta in una cartella cercata prima di quella legittima. Le difese sono percorsi di ricerca sicuri, firme del codice e, per gli eseguibili privilegiati, l'ignorare `LD_PRELOAD` (come fa Linux per i programmi SUID).

### Le protezioni inserite dal compilatore

Compilatore e linker aggiungono al programma molte difese contro lo sfruttamento delle vulnerabilità di memoria, spesso attivate da semplici opzioni:

| Protezione | Opzione (GCC/Clang) | Che cosa fa |
|---|---|---|
| Stack canary | `-fstack-protector-strong` | un valore casuale prima dell'indirizzo di ritorno, verificato all'uscita della funzione |
| PIE | `-fPIE -pie` | l'eseguibile può essere caricato a un indirizzo casuale (ASLR) |
| NX | predefinita | stack e heap non eseguibili |
| RELRO completo | `-Wl,-z,relro,-z,now` | la tabella dei simboli dinamici diventa di sola lettura dopo il caricamento |
| FORTIFY_SOURCE | `-D_FORTIFY_SOURCE=3 -O2` | sostituisce funzioni come `memcpy` con versioni che controllano le dimensioni quando sono note |
| Control-flow integrity | `-fcf-protection`, `-fsanitize=cfi` | limita i salti indiretti a destinazioni valide |

Lo strumento `checksec` (incluso in pwntools) mostra quali di queste protezioni sono attive in un eseguibile. Il loro funzionamento, e i modi in cui gli attaccanti cercano di aggirarle, sono l'argomento del capitolo 31.

## Linguaggi formali e sicurezza

### Ogni input è un linguaggio

La **LangSec** (*Language-theoretic Security*), proposta da Meredith Patterson e Sergey Bratus intorno al 2011, parte da un'osservazione: ogni programma che riceve input da fuori ne definisce, esplicitamente o no, il linguaggio accettato. Quando il riconoscimento dell'input è sparso nel codice, fatto "a mano" con controlli incompleti, il programma finisce per accettare un linguaggio più grande di quello previsto, e le stringhe in più sono gli exploit. Le raccomandazioni pratiche sono:

- **definire formalmente** il formato accettato, con una grammatica, ed evitare formati più potenti del necessario (regolari o liberi dal contesto, mai Turing-completi);
- **riconoscere completamente** l'input in un unico punto, con un parser generato o ben verificato, *prima* di elaborarlo (*parse, don't validate*);
- **evitare le differenze tra parser**: se due componenti interpretano lo stesso input in modo diverso, un attaccante può sfruttare la differenza.

### Le iniezioni come confusione di linguaggi

Le vulnerabilità di **iniezione** (SQL injection, command injection, cross-site scripting) nascono quando un programma costruisce una frase di un linguaggio (una query SQL, un comando shell, una pagina HTML) concatenando stringhe che contengono input dell'utente. Se l'input contiene simboli del linguaggio di destinazione, cambia la struttura dell'albero sintattico:

```python
nome = "x' OR '1'='1"
query = "SELECT * FROM utenti WHERE nome = '" + nome + "'"
# SELECT * FROM utenti WHERE nome = 'x' OR '1'='1'   ← la condizione è sempre vera
```

La soluzione corretta non è filtrare i caratteri "pericolosi", ma separare la struttura dai dati: le **query parametrizzate** inviano al database la query e i valori separatamente, così il valore non può mai diventare parte della sintassi. Lo stesso principio vale per i comandi (passare un vettore di argomenti invece di una stringa alla shell, capitolo 2) e per l'HTML (template che applicano l'escape in base al contesto). Le iniezioni sono discusse in dettaglio nel capitolo 30.

### Differenze tra parser

Molti attacchi sfruttano due parser che non sono d'accordo:

- l'**HTTP request smuggling** sfrutta il disaccordo tra un proxy e un server su dove finisce una richiesta (`Content-Length` o `Transfer-Encoding`);
- le **vulnerabilità nei certificati** sfruttano campi interpretati in modo diverso da librerie diverse, come i nomi contenenti un carattere nullo che hanno ingannato più implementazioni TLS nel 2009;
- i **file poliglotti** sono validi contemporaneamente in due formati (per esempio un'immagine che è anche un archivio ZIP o uno script) e superano i filtri che controllano un solo formato.

### Fidarsi del compilatore

Nella conferenza del premio Turing del 1984, *Reflections on Trusting Trust*, Ken Thompson descrisse un attacco elegante: modificare il compilatore C in modo che inserisca una backdoor nel programma `login` quando lo compila e che inserisca la stessa modifica in ogni nuova versione del compilatore che compila, anche partendo da sorgenti puliti. Dopo un passaggio, la backdoor non compare più in nessun sorgente. La conclusione di Thompson è che non ci si può fidare completamente di codice che non si è creato interamente da sé, compresi gli strumenti per crearlo.

La risposta moderna sono le **build riproducibili** (*reproducible builds*): compilando lo stesso sorgente con lo stesso ambiente si deve ottenere un eseguibile identico bit per bit, verificabile da terze parti indipendenti. Debian, Tor e molti altri progetti le adottano. La tecnica del **diverse double-compiling** di David A. Wheeler (2005) permette inoltre di verificare un compilatore ricompilandolo con un compilatore diverso. Sono temi centrali della sicurezza della *supply chain* del software, a cui il capitolo 36 dedica ampio spazio.

## !Riepilogo

- Gli automi a stati finiti riconoscono i linguaggi regolari; ogni NFA ha un DFA equivalente, al prezzo di un possibile aumento esponenziale degli stati.
- Le espressioni regolari descrivono gli stessi linguaggi degli automi finiti, che non sanno contare senza limiti: niente parentesi bilanciate né HTML annidato.
- I motori a backtracking offrono funzioni in più ma, su espressioni ambigue, hanno tempi esponenziali (ReDoS); i motori basati su automi sono lineari.
- Le grammatiche libere dal contesto, scritte in BNF, descrivono la sintassi dei linguaggi; la struttura della grammatica fissa precedenza e associatività; le grammatiche ambigue vanno evitate.
- La gerarchia di Chomsky collega quattro classi di linguaggi a quattro tipi di macchine, dall'automa finito alla macchina di Turing.
- La macchina di Turing definisce che cosa è calcolabile; un sistema capace di simularla è Turing-completo, anche quando non era stato progettato per esserlo.
- Il problema della fermata è indecidibile e, per il teorema di Rice, lo è ogni proprietà non banale del comportamento dei programmi: non esiste un rilevatore perfetto di malware.
- Un compilatore procede per fasi: analisi lessicale, sintattica e semantica, rappresentazione intermedia, ottimizzazione, generazione del codice; linker e loader producono e caricano l'eseguibile.
- Il comportamento indefinito, il collegamento dinamico e le protezioni inserite dal compilatore hanno conseguenze dirette sulla sicurezza.
- Le iniezioni e molti altri attacchi nascono da linguaggi di input mal definiti o interpretati in modo diverso da componenti diversi; la soluzione è riconoscere l'input con un parser rigoroso e separare struttura e dati.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Disegna un DFA che accetti le stringhe binarie con un numero pari di 1.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>2.</b> Disegna un DFA sull'alfabeto {a, b} che accetti le stringhe che terminano con «ab».</p>
<p class="esercizio"><span class="liv">◆</span> <b>3.</b> Scrivi espressioni regolari per: un CAP italiano; un colore esadecimale CSS come <code>#7a2e2a</code>; un singolo ottetto di un indirizzo IPv4 (da 0 a 255).</p>
<p class="esercizio"><span class="liv">◆</span> <b>4.</b> Quali di queste stringhe sono riconosciute da <code>^(ab|a)*b$</code>: «b», «ab», «abb», «aab», «ba»?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Spiega perché nessuna espressione regolare (in senso teorico) può verificare che le parentesi di un'espressione siano bilanciate.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Con la grammatica delle espressioni del capitolo, disegna l'albero sintattico di (1 + 2) * 3 e calcolane il valore visitando l'albero.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Mostra che la grammatica <code>E ::= E "-" E | numero</code> è ambigua usando la frase 5 − 3 − 1. Quali valori si ottengono? Come si corregge la grammatica?</p>
<p class="esercizio"><span class="liv">◆</span> <b>8.</b> Simula passo per passo la macchina di Turing dell'incremento binario sull'input 1011.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>9.</b> Il problema «il programma <i>P</i>, con input <i>x</i>, esegue mai la riga 42?» è decidibile? Giustifica la risposta riducendo a esso il problema della fermata.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> In quale classe della gerarchia di Chomsky si trovano, al minimo: gli identificatori di un linguaggio; i documenti JSON; le stringhe a<sup><i>n</i></sup>b<sup><i>n</i></sup>c<sup><i>n</i></sup>; le stringhe palindrome?</p>
<p class="esercizio"><span class="liv">◆</span> <b>11.</b> In quale fase della compilazione viene rilevato ciascuno di questi errori in C: una stringa non chiusa <code>"ciao</code>; <code>x = 5 + ;</code>; l'uso di una variabile mai dichiarata; una chiamata a una funzione definita in nessun file?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Confronta collegamento statico e dinamico dal punto di vista della sicurezza.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Spiega la SQL injection in termini di albero sintattico. Perché le query parametrizzate la impediscono e il filtraggio degli apici no?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>14.</b> Quale di queste espressioni è vulnerabile al ReDoS: <code>^\d+$</code>, <code>^(\d+)*$</code>, <code>^(a|ab)*c$</code>, <code>^([a-z]+\.)+[a-z]+$</code>? Perché?</p>

## !Laboratorio di programmazione

### Un simulatore di automi

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆</span> Scrivi un simulatore generico di DFA e verificalo con l'automa dei multipli di 3.</p>

```python
def simula(transizioni, iniziale, finali, parola):
    stato = iniziale
    for simbolo in parola:
        if (stato, simbolo) not in transizioni:
            return False                         # simbolo non previsto: rifiuta
        stato = transizioni[(stato, simbolo)]
    return stato in finali

# DFA dei multipli di 3 in binario: lo stato è il resto
MULTIPLI_3 = {(r, b): (2 * r + int(b)) % 3 for r in range(3) for b in "01"}

for n in range(13):
    binario = format(n, "b")
    accettato = simula(MULTIPLI_3, 0, {0}, binario)
    assert accettato == (n % 3 == 0)             # confronto con il calcolo diretto
    print(f"{n:2d} = {binario:>4s} → {'accettato' if accettato else 'rifiutato'}")
```

Estendi il programma con gli automi degli esercizi 1 e 2 e con un DFA per i multipli di 5. L'`assert` è un piccolo esempio di **test**: confronta l'automa con un calcolo indipendente su molti input. Questa tecnica, chiamata *test differenziale*, è molto usata anche in sicurezza: si danno gli stessi input a due implementazioni (per esempio due parser dello stesso formato) e si segnala ogni differenza nei risultati, che spesso rivela un bug.

### Misurare il ReDoS

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆</span> Confronta un'espressione con backtracking catastrofico con una equivalente sicura.</p>

```python
import re, time

PERICOLOSA = re.compile(r"^(a+)+$")
SICURA = re.compile(r"^a+$")                 # stesso linguaggio, nessuna ambiguità

for n in range(16, 25, 2):
    s = "a" * n + "!"
    t = time.perf_counter(); PERICOLOSA.match(s); t1 = time.perf_counter() - t
    t = time.perf_counter(); SICURA.match(s); t2 = time.perf_counter() - t
    print(f"n = {n}: pericolosa {t1 * 1000:8.1f} ms   sicura {t2 * 1000:.3f} ms")
```

In una prova la versione pericolosa è passata da 2 ms (n = 16) a 499 ms (n = 24), quadruplicando ogni due caratteri, mentre quella sicura è rimasta sotto i 5 microsecondi. Non spingere *n* oltre 26–28: il programma impiegherebbe minuti.

### Una calcolatrice con un parser a discesa ricorsiva

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Realizza lexer, parser e valutatore per le espressioni aritmetiche.</p>

```python
import re
from dataclasses import dataclass

# ---------- analisi lessicale ----------
TOKEN = re.compile(r"\s*(?:(\d+\.?\d*)|(.))")

def lexer(testo):
    token = []
    for numero, simbolo in TOKEN.findall(testo):
        if numero:
            token.append(("NUM", float(numero)))
        elif simbolo in "+-*/()":
            token.append((simbolo, simbolo))
        elif simbolo.strip():
            raise SyntaxError(f"carattere non valido: {simbolo!r}")
    token.append(("FINE", None))
    return token

# ---------- albero sintattico astratto ----------
@dataclass
class Num:
    valore: float

@dataclass
class BinOp:
    op: str
    sinistra: object
    destra: object

# ---------- analisi sintattica ----------
# espressione ::= termine { ("+" | "-") termine }
# termine     ::= fattore { ("*" | "/") fattore }
# fattore     ::= NUM | "(" espressione ")" | "-" fattore
class Parser:
    def __init__(self, token):
        self.token, self.pos = token, 0

    def guarda(self):
        return self.token[self.pos][0]

    def consuma(self, tipo):
        t = self.token[self.pos]
        if t[0] != tipo:
            raise SyntaxError(f"atteso {tipo}, trovato {t[0]}")
        self.pos += 1
        return t

    def espressione(self):
        nodo = self.termine()
        while self.guarda() in ("+", "-"):
            op = self.consuma(self.guarda())[0]
            nodo = BinOp(op, nodo, self.termine())    # associatività a sinistra
        return nodo

    def termine(self):
        nodo = self.fattore()
        while self.guarda() in ("*", "/"):
            op = self.consuma(self.guarda())[0]
            nodo = BinOp(op, nodo, self.fattore())
        return nodo

    def fattore(self):
        if self.guarda() == "NUM":
            return Num(self.consuma("NUM")[1])
        if self.guarda() == "-":
            self.consuma("-")
            return BinOp("-", Num(0), self.fattore())
        self.consuma("(")
        nodo = self.espressione()
        self.consuma(")")
        return nodo

# ---------- valutazione dell'AST ----------
def valuta(nodo):
    if isinstance(nodo, Num):
        return nodo.valore
    a, b = valuta(nodo.sinistra), valuta(nodo.destra)
    operazioni = {"+": lambda: a + b, "-": lambda: a - b,
                  "*": lambda: a * b, "/": lambda: a / b}
    # 1 / 0 solleva ZeroDivisionError
    return operazioni[nodo.op]()

def calcola(testo):
    p = Parser(lexer(testo))
    albero = p.espressione()
    # tutto l'input deve essere riconosciuto
    p.consuma("FINE")
    return albero, valuta(albero)

for e in ["2 + 3 * 4", "(2 + 3) * 4", "10 - 4 - 3", "-(1.5 + 2) * 2"]:
    print(f"{e:16s} = {calcola(e)[1]:g}")              # 14, 20, 3, -7
print(calcola("2 + 3 * 4")[0])
for sbagliata in ["2 +", "2 3", "2 $ 3"]:
    try:
        calcola(sbagliata)
    except SyntaxError as err:
        print(f"{sbagliata!r}: {err}")
```

La chiamata `p.consuma("FINE")` è importante: senza di essa «2 3» verrebbe accettato come «2», ignorando il resto. Riconoscere **tutto** l'input, e rifiutarlo se non è conforme, è esattamente il principio della LangSec. A differenza di `eval()`, questo programma accetta solo il piccolo linguaggio delle espressioni: non c'è modo di fargli eseguire altro codice.

### Un lexer in C

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆</span> Scrivi un analizzatore lessicale per un piccolo linguaggio simile al C.</p>

```c
#include <ctype.h>
#include <stdio.h>
#include <string.h>

typedef enum {
    T_IDENT, T_PAROLA_CHIAVE, T_NUMERO, T_STRINGA, T_OPERATORE, T_ERRORE, T_FINE
} Tipo;
static const char *NOMI[] = {
    "IDENT", "KEYWORD", "NUMERO", "STRINGA", "OPERATORE", "ERRORE", "FINE"
};
static const char *PAROLE_CHIAVE[] = {"if", "else", "while", "return", "int", NULL};

typedef struct { Tipo tipo; const char *inizio; int lunghezza; } Token;

static Token prossimo(const char **p) {
    while (isspace((unsigned char)**p)) (*p)++;               /* salta gli spazi */
    const char *s = *p;
    Token t = { T_FINE, s, 0 };
    if (*s == '\0') return t;
    /* identificatore o parola chiave */
    if (isalpha((unsigned char)*s) || *s == '_') {
        while (isalnum((unsigned char)**p) || **p == '_') (*p)++;
        t.tipo = T_IDENT;
        t.lunghezza = (int)(*p - s);
        for (int i = 0; PAROLE_CHIAVE[i]; i++)
            if ((int)strlen(PAROLE_CHIAVE[i]) == t.lunghezza &&
                strncmp(s, PAROLE_CHIAVE[i], t.lunghezza) == 0)
                t.tipo = T_PAROLA_CHIAVE;
    } else if (isdigit((unsigned char)*s)) {                  /* numero intero */
        while (isdigit((unsigned char)**p)) (*p)++;
        t.tipo = T_NUMERO;
    } else if (*s == '"') {                                  /* stringa */
        (*p)++;
        while (**p && **p != '"') (*p)++;
        if (**p == '"') { (*p)++; t.tipo = T_STRINGA; }
        else t.tipo = T_ERRORE;                               /* stringa non chiusa */
    /* operatori di uno o due caratteri */
    } else if (strchr("+-*/=<>!", *s)) {
        (*p)++;
        if (**p == '=') (*p)++;                               /* ==, <=, >=, != */
        t.tipo = T_OPERATORE;
    } else if (strchr("(){};,", *s)) {
        (*p)++;
        t.tipo = T_OPERATORE;
    } else {
        (*p)++;
        t.tipo = T_ERRORE;
    }
    t.lunghezza = (int)(*p - s);
    return t;
}

int main(void) {
    const char *sorgente = "int conta = 0;\n"
                           "while (conta <= 10) { conta = conta + 1; }\n"
                           "print(\"fine\"); @";
    const char *p = sorgente;
    for (Token t = prossimo(&p); t.tipo != T_FINE; t = prossimo(&p))
        printf("%-10s '%.*s'\n", NOMI[t.tipo], t.lunghezza, t.inizio);
    return 0;
}
```

Il cast a `unsigned char` nelle funzioni di `ctype.h` non è pedanteria: passare un `char` negativo (per esempio una lettera accentata in UTF-8) è comportamento indefinito. Compila con `-fsanitize=address,undefined` e prova sorgenti con caratteri non ASCII e stringhe non chiuse.

### Una macchina di Turing

<p class="esercizio"><span class="lang">Java</span><span class="liv">◆◆</span> Simula la macchina dell'incremento binario con un nastro illimitato.</p>

```java
import java.util.*;

public class Turing {
    record Azione(String nuovoStato, char scrivi, int muovi) {}

    public static void main(String[] args) {
        // incremento binario: si parte sulla cifra più a destra nello stato "riporto"
        Map<String, Azione> tabella = Map.of(
            // 1 + riporto = 0, il riporto prosegue a sinistra
            "riporto,1", new Azione("riporto", '0', -1),
            "riporto,0", new Azione("fine",    '1',  0),   // 0 + riporto = 1, finito
            // oltre la cifra più a sinistra: nuova cifra
            "riporto,_", new Azione("fine",    '1',  0));

        for (String input : List.of("1011", "111", "0")) {
            // nastro "infinito"
            Map<Integer, Character> nastro = new HashMap<>();
            for (int i = 0; i < input.length(); i++) nastro.put(i, input.charAt(i));
            int testina = input.length() - 1;
            String stato = "riporto";
            int passi = 0;
            while (!stato.equals("fine")) {
                char letto = nastro.getOrDefault(testina, '_');
                Azione a = tabella.get(stato + "," + letto);
                if (a == null)
                    throw new IllegalStateException(
                        "nessuna transizione: " + stato + "," + letto);
                nastro.put(testina, a.scrivi());
                testina += a.muovi();
                stato = a.nuovoStato();
                passi++;
            }
            int min = Collections.min(nastro.keySet());
            int max = Collections.max(nastro.keySet());
            StringBuilder risultato = new StringBuilder();
            for (int i = min; i <= max; i++)
                risultato.append(nastro.getOrDefault(i, '_'));
            System.out.printf("%s + 1 = %s (passi: %d)%n", input, risultato, passi);
        }
    }
}
```

L'output è `1011 + 1 = 1100`, `111 + 1 = 1000` e `0 + 1 = 1`. Il nastro è una mappa da posizioni a simboli, quindi può crescere in entrambe le direzioni senza limiti. Come estensione, scrivi la tabella di una macchina che riconosce le stringhe a<sup><i>n</i></sup>b<sup><i>n</i></sup>.

### Un tokenizzatore con le regex sticky

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆</span> Usa il flag <code>y</code> per riconoscere i token a partire esattamente dalla posizione corrente.</p>

```javascript
const REGOLE = [
  ["SPAZIO", /\s+/y],
  ["NUMERO", /\d+(?:\.\d+)?/y],
  ["IDENT", /[A-Za-z_]\w*/y],
  ["OPERATORE", /==|!=|<=|>=|[-+*\/=<>(){};]/y],
];

function tokenizza(testo) {
  const token = [];
  let pos = 0;
  while (pos < testo.length) {
    let trovato = false;
    for (const [tipo, re] of REGOLE) {
      re.lastIndex = pos;                         // la regex sticky prova solo da qui
      const m = re.exec(testo);
      if (m) {
        if (tipo !== "SPAZIO") token.push([tipo, m[0]]);
        pos = re.lastIndex;
        trovato = true;
        break;
      }
    }
    if (!trovato)
      throw new SyntaxError(
        `carattere inatteso '${testo[pos]}' alla posizione ${pos}`);
  }
  return token;
}

const token = tokenizza("totale = prezzo * 1.22;");
console.log(token.map(([t, v]) => `${t}:${v}`).join("  "));
try { tokenizza("x = 3 # commento"); } catch (e) { console.log(e.message); }

// validazione con un'espressione senza ambiguità e un limite di lunghezza
const CODICE_ORDINE = /^[A-Z]{2}-\d{6}$/;
const valido = (s) => s.length <= 20 && CODICE_ORDINE.test(s);
console.log(valido("IT-123456"), valido("it-123456"));      // true false
console.log(valido("IT-123456; DROP TABLE"));                // false
```

L'ordine delle regole conta: `==` deve essere provato prima di `=`, altrimenti `a == b` verrebbe letto come due assegnamenti. È la regola del **match più lungo**, che i generatori di lexer applicano automaticamente.

### Espressioni regolari dalla riga di comando

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆</span> Estrai dal log di SSH gli indirizzi IP e gli utenti dei tentativi falliti.</p>

```bash
grep -Eo 'from ([0-9]{1,3}\.){3}[0-9]{1,3}' /var/log/auth.log |
    sort | uniq -c | sort -rn
grep -E 'Failed password for (invalid user )?[a-z_][a-z0-9_-]*' /var/log/auth.log |
    sed -E 's/.*for (invalid user )?([^ ]+) from ([0-9.]+).*/\2 \3/' | sort | uniq -c
# accessi riusciti: utente e IP
awk '/Accepted/ {print $9, $11}' /var/log/auth.log
```

Sui sistemi con systemd lo stesso log si ottiene con `journalctl -u ssh` (o `-u sshd`, a seconda della distribuzione).

<p class="esercizio"><span class="lang">PowerShell</span><span class="liv">◆</span> Le stesse estrazioni con <code>Select-String</code> e i gruppi con nome.</p>

```powershell
$modello = 'Failed password for (invalid user )?(?<utente>\S+) from (?<ip>[\d.]+)'
Select-String -Path .\auth.log -Pattern $modello |
    ForEach-Object {
        $g = $_.Matches[0].Groups
        [pscustomobject]@{ Utente = $g['utente'].Value; IP = $g['ip'].Value }
    } |
    Group-Object IP | Sort-Object Count -Descending
```

## !Progetto del capitolo

!!! progetto "Progetto: l'interprete di un piccolo linguaggio"
    **Obiettivo.** Realizzare in Python l'interprete completo di un piccolo linguaggio imperativo, per vedere in azione tutte le fasi di un compilatore.

    **Il linguaggio.** Variabili numeriche e stringhe; assegnamento; espressioni aritmetiche e di confronto con la precedenza corretta; `if … else`, `while`, blocchi tra graffe; `print`. Un esempio di programma:

    ```text
    n = 10; a = 0; b = 1;
    while (n > 0) { print(a); t = a + b; a = b; b = t; n = n - 1; }
    ```

    **Specifica minima.**

    1. Scrivere la grammatica completa in BNF.
    2. Un lexer basato su espressioni regolari, con numero di riga e colonna in ogni token.
    3. Un parser a discesa ricorsiva che costruisca l'AST e segnali gli errori con riga, colonna e token atteso.
    4. Un'analisi semantica che rilevi l'uso di variabili mai assegnate.
    5. Un valutatore che percorra l'AST.
    6. Un insieme di almeno venti test automatici (con `unittest` o `pytest`), compresi programmi sbagliati.

    **Estensioni.** Funzioni con parametri e ricorsione; compilazione dell'AST in un bytecode per una macchina virtuale a pila, confrontando le prestazioni con il valutatore ad albero; un limite al numero di passi eseguiti, per non bloccarsi su programmi che non terminano.

    **Collegamento con la sicurezza.** Spiegare perché il limite di passi è l'unica difesa generale contro i cicli infiniti (problema della fermata) e perché l'interprete è più sicuro di `eval()` per eseguire «formule» scritte dagli utenti.

    **Valutazione suggerita.** Grammatica e parser (30%), interprete e analisi semantica (25%), test (20%), qualità del codice (10%), relazione (15%).

## !Soluzioni degli esercizi di teoria

1. Due stati, *P* (pari, iniziale e finale) e *D* (dispari): con 0 si resta nello stesso stato, con 1 si passa all'altro.
2. Tre stati: *q*<sub>0</sub> (iniziale), *q*<sub>1</sub> («ultimo carattere a»), *q*<sub>2</sub> («ultimi caratteri ab», finale). Da *q*<sub>0</sub>: a → *q*<sub>1</sub>, b → *q*<sub>0</sub>. Da *q*<sub>1</sub>: a → *q*<sub>1</sub>, b → *q*<sub>2</sub>. Da *q*<sub>2</sub>: a → *q*<sub>1</sub>, b → *q*<sub>0</sub>.
3. `^\d{5}$`; `^#[0-9a-fA-F]{6}$`; `(25[0-5]|2[0-4]\d|1\d\d|[1-9]?\d)`.
4. Sono riconosciute «b», «ab», «abb» e «aab»; «ba» no, perché la stringa deve terminare con b.
5. Un'espressione regolare equivale a un automa con un numero finito *k* di stati. Leggendo *k* + 1 parentesi aperte, l'automa deve passare due volte per lo stesso stato e non può più distinguere quante ne ha lette; quindi accetterebbe anche stringhe con un numero diverso di parentesi chiuse (è il lemma del pompaggio).
6. La radice è `*`, con figlio sinistro il sottoalbero di (1 + 2) e figlio destro 3. La visita calcola prima 1 + 2 = 3, poi 3 × 3 = 9.
7. Un albero raggruppa (5 − 3) − 1 = 1, l'altro 5 − (3 − 1) = 3. Si corregge con una grammatica ricorsiva a sinistra, `E ::= E "-" numero | numero`, che impone l'associatività a sinistra (oppure, per un parser discendente, `E ::= numero { "-" numero }`).
8. Testina sull'ultimo 1, stato riporto: scrive 0 e va a sinistra; legge 1, scrive 0 e va a sinistra; legge 0, scrive 1 e si ferma. Il nastro contiene 1100, in 3 passi.
9. È indecidibile. Dato un programma *Q* e un input *y*, si costruisce un programma *P* che esegue *Q* su *y* e poi, se *Q* termina, esegue la riga 42 (e nessun'altra riga di *P* è la 42). *P* esegue la riga 42 se e solo se *Q* termina su *y*; un algoritmo per il primo problema risolverebbe quindi il problema della fermata.
10. Identificatori: regolari (tipo 3). JSON: libero dal contesto (tipo 2), perché ha strutture annidate. a<sup><i>n</i></sup>b<sup><i>n</i></sup>c<sup><i>n</i></sup>: dipendente dal contesto (tipo 1). Palindrome: libero dal contesto, non regolare.
11. Stringa non chiusa: analisi lessicale. `x = 5 + ;`: analisi sintattica. Variabile non dichiarata: analisi semantica. Funzione inesistente: collegamento (il linker segnala un simbolo non definito).
12. Statico: nessuna dipendenza da librerie esterne, quindi nessun rischio di DLL hijacking o di librerie sostituite, ma ogni correzione di sicurezza in una libreria richiede di ricompilare e ridistribuire ogni programma. Dinamico: le librerie si aggiornano una volta per tutti i programmi, ma il caricamento può essere manipolato (`LD_PRELOAD`, percorsi di ricerca) e il programma dipende dalla versione installata.
13. L'input dell'utente contiene simboli della sintassi SQL, quindi il parser del database costruisce un albero diverso da quello previsto (per esempio con un OR in più nella condizione). Le query parametrizzate inviano i valori separatamente dalla query già analizzata, quindi un valore resta sempre una foglia dell'albero. Il filtraggio è fragile: dipende dal dialetto SQL, dalle codifiche dei caratteri e dai contesti (numeri senza apici, nomi di colonne).
14. Solo `^(\d+)*$`: le ripetizioni interne ed esterne possono dividersi le cifre in modi esponenzialmente numerosi (in una prova, 1,1 secondi con 25 cifre seguite da una lettera). Le altre non sono ambigue: in `^(a|ab)*c$` una «a» seguita da «b» può solo essere letta come «ab», e in `^([a-z]+\.)+[a-z]+$` ogni ripetizione deve terminare con un punto.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 18 ore: automi e regex (5 ore), grammatiche e parser (5 ore), Turing e decidibilità (3 ore), compilatori, linker e sicurezza (5 ore).
    - **Strumenti visivi**: JFLAP permette di disegnare e simulare automi e macchine di Turing; regex101.com mostra passo per passo il lavoro di un motore a backtracking ed è perfetto per far "vedere" il ReDoS; Compiler Explorer mostra l'assembly prodotto da un sorgente.
    - **Partire dalla pratica**: gli studenti usano le espressioni regolari prima di conoscerne la teoria. Conviene partire da un problema concreto (estrarre dati da un log) e solo dopo introdurre automi e limiti.
    - **Il problema della fermata**: la dimostrazione si presta a una discussione in classe; far scrivere in Python la funzione `paradosso` rende concreto un argomento che sembra astratto.
    - **Errori comuni**: confondere le espressioni regolari teoriche con quelle dei linguaggi; pensare che "indecidibile" significhi "difficile"; credere che una grammatica che genera le frasi giuste sia per forza adatta a un parser; considerare `eval()` un modo accettabile di calcolare espressioni dell'utente.
    - **Verifica**: gli esercizi 1–4, 6–8, 10 e 11 sono adatti allo scritto; 5, 9, 12 e 13 all'orale. Il progetto dell'interprete è impegnativo ma molto formativo, adatto a una consegna lunga in coppia.

## !Letture consigliate

- M. Sipser, *Introduction to the Theory of Computation*, 3ª edizione, Cengage. Il testo più chiaro su automi, calcolabilità e complessità.
- J. E. Hopcroft, R. Motwani, J. D. Ullman, *Introduction to Automata Theory, Languages, and Computation*, 3ª edizione, Pearson. Il riferimento classico per i linguaggi formali.
- A. V. Aho, M. S. Lam, R. Sethi, J. D. Ullman, *Compilers: Principles, Techniques, and Tools*, 2ª edizione, Pearson. Il «libro del drago», il riferimento sui compilatori.
- R. Nystrom, *Crafting Interpreters*, Genever Benning, disponibile gratuitamente online. Costruisce passo per passo due interpreti completi; ideale per il progetto del capitolo.
- J. R. Levine, *Linkers and Loaders*, Morgan Kaufmann. Tutto ciò che accade tra il compilatore e l'esecuzione.
- K. Thompson, «Reflections on Trusting Trust», *Communications of the ACM*, 1984. Tre pagine da leggere almeno una volta.

