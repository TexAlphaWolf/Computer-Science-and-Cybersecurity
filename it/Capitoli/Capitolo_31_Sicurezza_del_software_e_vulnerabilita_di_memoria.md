<p class="lead">Una parte enorme del software da cui dipendiamo, dai sistemi operativi ai browser, dai firmware dei router alle librerie crittografiche, è scritta in C e C++, linguaggi che lasciano al programmatore la responsabilità di ogni accesso alla memoria. Quando quella responsabilità non viene rispettata anche una sola volta, il risultato è un errore di memoria, e gli errori di memoria sono da decenni la causa principale delle vulnerabilità più gravi. Questo capitolo riprende i concetti dei capitoli 2, 5, 11 e 13 dal punto di vista di chi deve rendere il software robusto: le classi di errori, il comportamento indefinito, le mitigazioni dei compilatori, dei sistemi operativi e dei processori, gli strumenti che trovano i difetti prima che il software venga rilasciato, i linguaggi che li eliminano alla radice, e il percorso di una vulnerabilità dalla scoperta alla correzione.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - classificare gli errori di memoria in spaziali, temporali e di tipo, e spiegare perché possono diventare vulnerabilità;
    - riconoscere il comportamento indefinito e le conseguenze delle ottimizzazioni dei compilatori;
    - descrivere le mitigazioni di compilatore, sistema e processore, e verificarle su un eseguibile;
    - usare i sanitizer, il fuzzing guidato dalla copertura e l'analisi statica per trovare i difetti;
    - prevenire le condizioni di gara sui file, gli errori nei calcoli delle dimensioni e i canali laterali;
    - spiegare le garanzie dei linguaggi sicuri per la memoria e le strategie per adottarli;
    - descrivere il ciclo di vita di una vulnerabilità, la divulgazione coordinata e gli obblighi del Cyber Resilience Act.

## Perché la memoria

### Linguaggi senza rete di sicurezza

Il capitolo 13 ha mostrato che in C un puntatore è un indirizzo e nulla più: il linguaggio non sa quanto è grande l'area a cui punta, né se quell'area è ancora valida. Un indice fuori dai limiti, una copia più lunga del buffer di destinazione o un puntatore usato dopo la `free` non producono un errore: il programma legge o scrive memoria che appartiene ad altro, e continua. Il C++ moderno (capitolo 14) offre strumenti molto migliori, come i contenitori, `std::span` e i puntatori intelligenti, ma conserva la compatibilità con tutto ciò che il C permette.

Le conseguenze sono misurabili. Nel 2019 Microsoft ha riferito che circa il **70%** delle vulnerabilità corrette nei propri prodotti ogni anno era dovuto a errori di sicurezza della memoria, e nel 2020 il progetto Chromium ha indicato la stessa proporzione per i difetti gravi del browser. Due episodi aiutano a ricordare la portata del problema. **Heartbleed** (2014) era una lettura oltre il limite in OpenSSL: il server copiava nella risposta tanti byte quanti ne dichiarava la richiesta, senza confrontarli con quelli ricevuti, e restituiva frammenti della propria memoria, comprese chiavi private e password. Nel luglio 2024 un file di configurazione distribuito a un componente del kernel di Windows di un prodotto di sicurezza conteneva un campo in meno di quelli attesi dal codice; la lettura fuori dai limiti che ne è seguita ha bloccato circa 8,5 milioni di computer, fermando aeroporti, ospedali e banche. Nel secondo caso non c'era alcun attaccante: un errore di memoria è prima di tutto un difetto di affidabilità.

### Le classi di errori

Gli errori di memoria si raggruppano in tre famiglie. Gli errori **spaziali** accedono fuori dai limiti di un oggetto: un *buffer overflow* sullo stack o sullo heap scrive oltre la fine dell'area, una lettura oltre il limite la legge (come in Heartbleed), un errore di uno (*off-by-one*) sbaglia il confine di un solo elemento, spesso per il terminatore delle stringhe. Gli errori **temporali** accedono a un oggetto quando non è più valido: l'**uso dopo la liberazione** (*use-after-free*) legge o scrive memoria già restituita all'allocatore e magari assegnata a un altro oggetto, la **doppia liberazione** corrompe le strutture interne dell'allocatore, la restituzione dell'indirizzo di una variabile locale lascia un puntatore pendente verso uno stack che verrà riusato. La terza famiglia riguarda il modo in cui i dati vengono **interpretati**: la confusione di tipo tratta un oggetto come se fosse di un altro tipo, la lettura di memoria **non inizializzata** usa ciò che vi era rimasto da prima, e un **overflow intero** in un calcolo di dimensione produce un valore piccolo che porta a un buffer troppo corto.

<figure>
<img src="fig/c31_classi.svg" alt="">
<figcaption>Figura – Le tre famiglie di errori di memoria. Gli errori temporali, in particolare l'uso dopo la liberazione, sono oggi la classe più frequente nei browser e nei sistemi operativi.</figcaption>
</figure>

A queste si aggiunge un errore storico, la **stringa di formato** controllata dall'esterno: `printf(messaggio)` invece di `printf("%s", messaggio)` permette a chi sceglie il messaggio di far leggere e persino scrivere memoria alla funzione. Si previene sempre con una stringa di formato costante, e i compilatori la segnalano con `-Wformat-security`.

| Classe | Esempio tipico | Strumento che la rileva |
|---|---|---|
| overflow e lettura oltre il limite | `memcpy` con lunghezza presa dall'input | AddressSanitizer, fuzzing, FORTIFY |
| uso dopo la liberazione, doppia liberazione | puntatore conservato in una seconda struttura | AddressSanitizer, analisi statica |
| memoria non inizializzata | campo di una struttura non assegnato | MemorySanitizer, avvisi del compilatore |
| overflow intero nelle dimensioni | `malloc(n * dimensione)` con `n` grande | UndefinedBehaviorSanitizer, controlli espliciti |
| stringa di formato esterna | `printf(input)` | `-Wformat-security`, analisi statica |

### Il comportamento indefinito

Lo standard del C chiama **comportamento indefinito** (*undefined behavior*, UB) ciò che accade quando un programma viola le regole del linguaggio: accedere fuori da un array, dereferenziare un puntatore nullo, far traboccare un intero con segno, leggere una variabile non inizializzata. "Indefinito" non significa "imprevedibile ma innocuo": significa che lo standard non impone nulla, e il compilatore ottimizzante (capitolo 5) **ha il diritto di assumere che non accada mai**. Questa assunzione produce effetti sorprendenti:

```c
/* un controllo di overflow scritto in modo sbagliato */
if (lunghezza + 100 < lunghezza)      /* per un int con segno è sempre falso: */
    return ERRORE;                    /* l'overflow "non può accadere" e il   */
                                      /* compilatore elimina il controllo     */
```

Allo stesso modo, se un puntatore è già stato dereferenziato, il compilatore deduce che non è nullo e può eliminare un controllo successivo. Il codice che sembra difensivo scompare dall'eseguibile, e il difetto resta. La regola pratica è scrivere i controlli **prima** dell'operazione che potrebbe essere indefinita, usando tipi senza segno o le funzioni con verifica dell'overflow (`__builtin_add_overflow`, o `ckd_add` dell'intestazione `<stdckdint.h>` del C23), e verificare il codice con UndefinedBehaviorSanitizer. Il laboratorio mostra due errori di questo tipo che, senza strumenti, terminano con codice di uscita 0 come se nulla fosse successo.

### Da errore a vulnerabilità

Un errore di memoria diventa una vulnerabilità quando qualcuno può scegliere i dati che lo innescano: un file aperto dall'utente, un pacchetto ricevuto dalla rete, una pagina web visitata. Le conseguenze possibili sono tre, in ordine di gravità crescente. Una **negazione del servizio**, se il programma si arresta. Una **fuga di informazioni**, se l'errore permette di leggere memoria che contiene segreti, come in Heartbleed, o indirizzi che indeboliscono le altre difese. Una **modifica dell'esecuzione**, se l'errore permette di sovrascrivere dati che il programma usa per decidere che cosa fare: variabili come un flag di autorizzazione, oppure **dati di controllo** come l'indirizzo di ritorno salvato sullo stack, i puntatori a funzione e le tabelle dei metodi virtuali degli oggetti C++. Nel caso peggiore chi controlla l'input finisce per controllare il processo, con i suoi privilegi.

<figure>
<img src="fig/c31_stack.svg" alt="">
<figcaption>Figura – Un record di attivazione sullo stack (capitolo 2) e le protezioni che lo circondano. Un buffer locale si trova sotto i dati di controllo della funzione: per questo gli overflow sullo stack sono stati per decenni la classe più studiata, e le prime mitigazioni sono nate per proteggerli.</figcaption>
</figure>

Per un difensore il punto essenziale è che **ogni errore di memoria va trattato come potenzialmente sfruttabile**: stabilire che un difetto è innocuo richiede molto più lavoro che correggerlo, e la storia è piena di errori giudicati "solo un crash" e poi sfruttati.

## Le mitigazioni

### Difesa in profondità

Poiché eliminare tutti gli errori da milioni di righe di C e C++ non è realistico, dagli anni 2000 compilatori, sistemi operativi e processori hanno aggiunto **mitigazioni**: meccanismi che non correggono i difetti, ma rendono molto più difficile trasformarli in un attacco riuscito, oppure li fanno emergere come un arresto controllato invece che come una corruzione silenziosa. Si applicano in fasi diverse della vita del programma, e funzionano solo insieme.

<figure>
<img src="fig/c31_mitigazioni.svg" alt="">
<figcaption>Figura – Le difese contro gli errori di memoria, dalla progettazione all'esecuzione. Le prime eliminano i difetti, le ultime ne limitano le conseguenze.</figcaption>
</figure>

### Il compilatore

La **protezione dello stack** (`-fstack-protector-strong`) inserisce, tra le variabili locali e i dati di controllo delle funzioni che contengono array, un valore casuale scelto all'avvio del processo, il *canary*; prima del ritorno la funzione lo confronta con l'originale e, se è cambiato, termina il programma. **`_FORTIFY_SOURCE`** sostituisce le funzioni pericolose della libreria, come `strcpy`, `memcpy` e `sprintf`, con versioni che conoscono la dimensione della destinazione quando il compilatore riesce a determinarla, e si fermano prima di superarla; il livello 3, introdotto con GCC 12, la calcola anche nei casi dinamici. L'opzione `-ftrivial-auto-var-init=zero` inizializza a zero tutte le variabili locali, eliminando un'intera classe di fughe di informazioni, e `-fstack-clash-protection` impedisce che uno stack in crescita salti oltre la pagina di guardia. Dal 2024 GCC offre `-fhardened`, che attiva in un solo colpo l'insieme di protezioni raccomandato, e la guida *Compiler Options Hardening Guide* della OpenSSF le descrive tutte. Le opzioni di avviso (`-Wall -Wextra -Wformat=2 -Wconversion`) costano nulla e trovano molti difetti prima ancora della compilazione.

| Opzione | Effetto | Costo |
|---|---|---|
| `-Wall -Wextra -Wformat=2 -Wconversion` | avvisi sui costrutti rischiosi | nessuno in esecuzione |
| `-fstack-protector-strong` | canary nelle funzioni con array locali | 1–2% |
| `-D_FORTIFY_SOURCE=3` (con `-O1` o più) | copie con controllo della dimensione | trascurabile |
| `-ftrivial-auto-var-init=zero` | variabili locali inizializzate a zero | molto basso |
| `-fstack-clash-protection` | stack che non salta la pagina di guardia | trascurabile |
| `-fPIE -pie` | eseguibile a indirizzo casuale (ASLR completo) | trascurabile su 64 bit |
| `-Wl,-z,relro,-z,now` | tabelle dei simboli in sola lettura | avvio un po' più lento |
| `-fcf-protection=full` (x86), `-mbranch-protection=standard` (ARM) | supporto a shadow stack, IBT, PAC e BTI | basso |

### Il sistema operativo

La memoria **non eseguibile** (NX, chiamata DEP in Windows) realizza il principio W^X: ogni pagina è scrivibile oppure eseguibile, mai entrambe, grazie al bit apposito delle tabelle delle pagine (capitolo 2). Così i dati scritti sullo stack o sullo heap non possono essere eseguiti come istruzioni. La **randomizzazione dello spazio degli indirizzi** (ASLR) colloca stack, heap, librerie e, se l'eseguibile è compilato come PIE (*Position Independent Executable*), anche il programma stesso a indirizzi diversi a ogni esecuzione, in modo che chi vuole usare un errore non sappia dove si trovano le cose; il kernel applica la stessa idea a se stesso (KASLR). L'efficacia dell'ASLR dipende dall'entropia disponibile e svanisce se un secondo difetto rivela un indirizzo: per questo le fughe di informazioni vanno corrette con la stessa urgenza degli overflow. **RELRO completo** (*relocation read-only*, opzioni `-Wl,-z,relro,-z,now`) risolve all'avvio tutti i simboli delle librerie dinamiche e rende poi in sola lettura le tabelle che li contengono, togliendo un bersaglio classico delle scritture fuori dai limiti. Il laboratorio verifica tutte queste proprietà su un eseguibile leggendone le intestazioni ELF.

### Il processore

Le mitigazioni più recenti proteggono l'**integrità del flusso di controllo** (CFI): l'idea è che un programma possa saltare solo verso le destinazioni previste dal suo codice sorgente. Il CFI software dei compilatori verifica il tipo del bersaglio di ogni chiamata indiretta (in Windows *Control Flow Guard*). Il processore aggiunge controlli in hardware. Lo **shadow stack** di Intel CET e AMD conserva una seconda copia degli indirizzi di ritorno in una memoria che i programmi non possono scrivere, e al ritorno confronta le due; Windows 11 lo usa con il nome di *Hardware-enforced Stack Protection*, e Linux lo supporta dal kernel 6.6. Su ARM i **codici di autenticazione dei puntatori** (PAC) firmano crittograficamente gli indirizzi con una chiave del processore, e BTI limita i punti in cui un salto indiretto può arrivare. La **memory tagging extension** (MTE) di ARM associa un piccolo "colore" a ogni blocco di 16 byte e a ogni puntatore, e segnala l'accesso quando i colori non coincidono: rileva in esecuzione molti overflow e usi dopo la liberazione, è disponibile sui telefoni Pixel dall'8 in poi ed è usata, dal 2025, dagli iPhone con il nome di *Memory Integrity Enforcement*. Nel kernel, **SMEP** e **SMAP** (capitolo 2) impediscono al codice del kernel di eseguire o leggere la memoria dei processi utente se non quando lo richiede esplicitamente.

### Il limite delle mitigazioni

Le mitigazioni hanno alzato enormemente il costo degli attacchi: oggi trasformare un errore di memoria in un'esecuzione di codice affidabile su un browser o un telefono moderno richiede in genere di combinare più difetti, e settimane di lavoro di specialisti. Non lo rendono impossibile, e non proteggono dalle manipolazioni dei soli dati, come la modifica di un flag di autorizzazione, né dalle fughe di informazioni. Sono una rete di sicurezza, preziosa e da attivare sempre; ma la soluzione duratura è avere meno errori, e i prossimi paragrafi descrivono gli strumenti per trovarli e i linguaggi che li evitano.

## Trovare gli errori prima degli altri

### I sanitizer

Un **sanitizer** è uno strumento di analisi dinamica che il compilatore inserisce nel programma: ogni accesso alla memoria viene accompagnato da un controllo, e il primo errore produce un rapporto dettagliato con il tipo di errore, l'istruzione che l'ha commesso e la storia dell'area coinvolta. **AddressSanitizer** (ASan) circonda ogni oggetto di zone proibite (*redzone*), tiene in quarantena la memoria liberata per un po' prima di riusarla, e annota in una memoria ombra, un byte ogni otto, quali byte sono accessibili; rallenta il programma di circa due volte, abbastanza poco da usarlo in tutti i test. **UndefinedBehaviorSanitizer** (UBSan) controlla overflow interi, spostamenti eccessivi, conversioni e puntatori disallineati; **MemorySanitizer** (MSan) segue i bit non inizializzati; **ThreadSanitizer** (TSan) trova le condizioni di gara tra thread; **HWASan** usa i bit alti dei puntatori, o MTE dove esiste, per ottenere controlli simili ad ASan con un costo minore. I sanitizer non trovano errori nei percorsi che i test non eseguono: per questo si abbinano al fuzzing.

### Il fuzzing guidato dalla copertura

Il **fuzzing** consiste nel fornire a un programma un numero enorme di input generati automaticamente, cercando quelli che lo fanno fallire. I primi fuzzer generavano dati casuali, e si fermavano presto ai controlli di formato; quelli moderni sono **guidati dalla copertura**: il programma è strumentato per registrare quali rami del codice ogni input percorre, e il fuzzer conserva e muta preferibilmente gli input che raggiungono codice nuovo. In questo modo, partendo da pochi esempi validi, il fuzzer "impara" il formato e si spinge sempre più in profondità, con milioni di esecuzioni al minuto. Strumenti come **libFuzzer**, **AFL++** e honggfuzz si usano insieme ai sanitizer, che trasformano ogni corruzione silenziosa in un errore visibile.

<figure>
<img src="fig/c31_fuzzing.svg" alt="">
<figcaption>Figura – Il ciclo del fuzzing guidato dalla copertura. Gli input che raggiungono codice nuovo entrano nel corpus; quelli che provocano un errore vengono salvati e diventano test di regressione.</figcaption>
</figure>

Il lavoro dello sviluppatore è scrivere il **punto d'ingresso** (*harness*), una piccola funzione che riceve un array di byte e lo passa alla parte di codice da provare, come un decodificatore o un parser: è esattamente ciò che fa il laboratorio, dove un decodificatore con un controllo incompleto viene trovato difettoso in meno di un secondo. Dal 2016 il progetto **OSS-Fuzz** di Google esegue il fuzzing continuo dei principali progetti open source: a maggio 2025 aveva contribuito a trovare e correggere oltre 13.000 vulnerabilità e 50.000 difetti in più di 1.000 progetti. Negli ultimi anni i modelli linguistici sono stati usati per scrivere automaticamente nuovi punti d'ingresso e per esaminare il codice, e hanno trovato difetti reali sfuggiti a anni di fuzzing in progetti come OpenSSL e SQLite.

### L'analisi statica e la verifica

L'**analisi statica** esamina il codice senza eseguirlo, quindi copre anche i percorsi che nessun test raggiunge. Si va dagli avvisi del compilatore a strumenti come clang-tidy, il Clang Static Analyzer, cppcheck, CodeQL e Coverity, che seguono i valori lungo il programma per trovare puntatori nulli, usi dopo la liberazione e indici fuori dai limiti. Il teorema di Rice (capitolo 5) garantisce che nessuno strumento può decidere in generale le proprietà non banali di un programma: ogni analizzatore sceglie un compromesso tra **falsi positivi** (segnalazioni inutili, che stancano gli sviluppatori) e **falsi negativi** (difetti mancati). Gli strumenti basati sull'**interpretazione astratta**, come Astrée e Frama-C, scelgono di non mancare nessun errore di una certa classe e sono usati nel software aeronautico e ferroviario. L'**esecuzione simbolica** (KLEE, angr) tratta gli input come variabili e usa i risolutori SAT e SMT (capitolo 3) per trovare i valori che portano a un certo punto del programma. All'estremo si trova la **verifica formale**: il microkernel seL4 e il compilatore CompCert sono accompagnati da una dimostrazione matematica di correttezza, e le librerie crittografiche verificate, come HACL\*, sono già usate in Firefox e nel kernel Linux.

## Altri difetti del software di sistema

### Condizioni di gara e TOCTOU

Una **condizione di gara** (capitolo 2) si verifica quando il risultato dipende dall'ordine in cui avvengono operazioni concorrenti. Nella sicurezza la forma più nota è il **TOCTOU** (*time of check to time of use*): un programma verifica una proprietà di una risorsa e poi la usa, ma tra le due operazioni la risorsa può cambiare. L'esempio classico è un programma con privilegi elevati che controlla con `access()` se l'utente può scrivere un file e poi lo apre con `open()`: nell'intervallo, un utente locale può sostituire il file con un collegamento simbolico verso un file di sistema. Il problema non è il controllo, ma il fatto che controllo e uso si riferiscono al **nome** del file, che può puntare a oggetti diversi in momenti diversi.

La difesa è lavorare sull'oggetto e non sul nome. Si apre il file una volta sola e si eseguono i controlli sul descrittore ottenuto (`fstat` invece di `stat`); si usano le opzioni che rifiutano i collegamenti simbolici (`O_NOFOLLOW`) e le chiamate relative a una cartella già aperta (`openat`); si creano i file temporanei con `mkstemp`, che sceglie un nome casuale e crea il file in modo atomico con `O_EXCL`; si sostituisce un file scrivendone uno nuovo e rinominandolo, perché `rename` è atomica. Nei servizi, il modo più semplice di eliminare queste gare è non avere privilegi elevati: un programma che lavora con i permessi dell'utente non ha nulla da farsi sottrarre. Un caso celebre nel kernel è stato **Dirty COW** (2016), una gara nella gestione delle pagine copiate in scrittura che permetteva a un utente di modificare file di sola lettura ed era rimasta nel codice per nove anni.

Le gare tra thread che accedono agli stessi dati senza sincronizzazione (*data race*, capitolo 2) sono comportamento indefinito in C e C++ e possono produrre a loro volta errori di memoria, per esempio un oggetto liberato da un thread mentre un altro lo usa. Si trovano con ThreadSanitizer e si prevengono con mutex, operazioni atomiche e, meglio ancora, con progetti che riducono lo stato condiviso.

### Errori numerici

Molti overflow di buffer cominciano con un errore aritmetico nel calcolo di una dimensione. Se un programma alloca `n * dimensione` byte e `n` viene dall'input, un valore abbastanza grande fa traboccare il prodotto, che torna a un numero piccolo: l'allocazione riesce, e il ciclo che copia `n` elementi scrive ben oltre la fine. Altri errori nascono dalle conversioni tra tipi con e senza segno, quando una lunghezza negativa diventa un numero enorme, e dai troncamenti da 64 a 32 bit. Le difese sono `calloc`, che verifica il prodotto, le funzioni aritmetiche con controllo dell'overflow, i tipi `size_t` usati in modo coerente, gli avvisi `-Wconversion` e `-Wsign-compare`, e UBSan nei test. Il laboratorio di fuzzing mostra un caso più sottile: un controllo che verifica l'**inizio** di una copia ma non la sua **fine**.

### Canali laterali microarchitetturali

Nel 2018 le vulnerabilità **Spectre** e **Meltdown** hanno mostrato che anche un programma privo di errori può far trapelare segreti a causa del modo in cui il processore lo esegue. I processori moderni (capitolo 1) eseguono le istruzioni in modo **speculativo**, cioè prima di sapere se serviranno davvero, per esempio prevedendo l'esito di un salto condizionale; se la previsione era sbagliata, i risultati vengono scartati, ma le tracce lasciate nella cache restano, e un altro codice può misurarle con la stessa tecnica dei tempi di risposta vista nel capitolo 27. In questo modo un controllo dei limiti eseguito correttamente nel codice può essere "scavalcato" per un istante nel processore. Le mitigazioni sono state molte e costose: aggiornamenti del microcodice, la separazione delle tabelle delle pagine di kernel e processi (KPTI), nuove sequenze di istruzioni nei compilatori, l'isolamento dei siti in processi diversi nei browser e la riduzione della precisione dei timer disponibili alle pagine web. Da allora ne sono state scoperte decine di varianti, e la lezione per chi sviluppa codice che maneggia segreti è la stessa del capitolo 27: il codice deve avere tempi e accessi alla memoria che non dipendono dai segreti, e i confini di sicurezza più robusti sono quelli tra processi e macchine diverse.

## I linguaggi sicuri per la memoria

### Che cosa garantiscono

Un linguaggio è **sicuro per la memoria** quando i programmi scritti nella sua parte normale non possono commettere errori spaziali e temporali: ogni accesso a un array è controllato, e un oggetto non può essere usato dopo essere stato liberato. Java, C#, Go, Python e JavaScript (capitoli 11, 12, 15 e 16) ottengono la seconda garanzia con il **garbage collector**, che libera un oggetto solo quando nessuno lo può più raggiungere, al prezzo di un ambiente di esecuzione e di pause non sempre prevedibili. **Rust** ottiene le stesse garanzie senza garbage collector, con il sistema di **possesso e prestito** (capitolo 11): ogni valore ha un solo proprietario, i riferimenti non possono vivere più del valore a cui puntano, e un dato può avere molti lettori oppure un solo scrittore, mai entrambi insieme. Le violazioni sono errori di **compilazione**, come mostra il laboratorio, e la stessa regola elimina anche le condizioni di gara sui dati tra thread. Gli accessi agli array con indici errati diventano un arresto controllato (*panic*) invece di una scrittura in memoria altrui. Le operazioni che il compilatore non può verificare, come le chiamate a librerie C, vanno racchiuse in blocchi `unsafe`, piccoli e facili da riesaminare.

Un linguaggio sicuro non elimina gli errori di logica, di autorizzazione o di iniezione (capitolo 30), e il programma può ancora fallire; ma fallisce in modo prevedibile, senza consegnare a un attaccante il controllo del processo. La differenza si misura: Google ha calcolato per il codice Rust di Android circa 0,2 vulnerabilità di memoria per milione di righe, contro circa 1.000 storicamente nel codice C e C++.

### Migrare senza riscrivere tutto

Riscrivere miliardi di righe di C e C++ non è possibile, e non è necessario. L'esperienza di Android ha mostrato che le vulnerabilità si concentrano nel **codice nuovo o modificato di recente**, e diminuiscono con l'età del codice: scrivendo in linguaggi sicuri le parti nuove, senza toccare quelle stabili, la quota delle vulnerabilità di memoria è scesa dal 76% del 2019 a meno del 20% nel 2025.

<figure>
<img src="fig/c31_android.svg" alt="">
<figcaption>Figura – Quota delle vulnerabilità di Android dovute a errori di memoria negli anni per cui Google ha pubblicato il dato. La diminuzione segue la scelta di scrivere il codice nuovo in Rust e Kotlin, non la riscrittura di quello esistente. Fonte: blog sulla sicurezza di Google, 2022–2025.</figcaption>
</figure>

Oggi Rust è usato nel kernel Linux, in Android, in parti di Windows e nei servizi dei grandi fornitori cloud. Per il codice che resta in C++ esistono strade intermedie: le **linee guida** C++ Core Guidelines, che raccomandano contenitori, `std::span` e puntatori intelligenti al posto di array e puntatori grezzi; le **librerie standard rafforzate**, che controllano i limiti degli accessi (la modalità *hardened* di libc++ e le asserzioni di libstdc++), una pratica che lo standard C++26 rende ufficiale; gli allocatori che ritardano il riuso della memoria liberata, come MiraclePtr in Chrome. L'architettura sperimentale **CHERI** rende sicuri per la memoria anche i programmi C esistenti con puntatori che portano con sé i propri limiti, verificati dall'hardware. Le agenzie governative spingono nella stessa direzione: nel giugno 2025 la CISA e la NSA statunitensi hanno pubblicato una guida sull'adozione dei linguaggi sicuri per la memoria, dopo aver chiesto ai produttori di pubblicare un piano di transizione.

### Gli standard di codifica sicura

Dove C e C++ restano necessari, come nei sistemi embedded e in quelli a vincoli di tempo reale, si adottano **standard di codifica** che vietano i costrutti più rischiosi e si verificano con l'analisi statica. Lo **SEI CERT C Coding Standard** raccoglie regole e raccomandazioni con esempi di codice non conforme e conforme. **MISRA C**, nato nell'industria automobilistica e oggi alla versione 2023, è richiesto di fatto nel software di bordo dei veicoli e diffuso in quello medicale e ferroviario; MISRA C++:2023 ne è il corrispettivo per il C++. Il **CWE** (*Common Weakness Enumeration*) del MITRE cataloga le classi di debolezza e ne pubblica ogni anno le 25 più pericolose, una classifica in cui le scritture e le letture fuori dai limiti e l'uso dopo la liberazione occupano da sempre le prime posizioni.

## Il ciclo di vita delle vulnerabilità

### Dalla scoperta alla correzione

Ogni vulnerabilità ha una storia: entra nel codice, magari anni prima, viene scoperta da qualcuno, segnalata, corretta, resa pubblica e infine eliminata dai sistemi quando gli utenti installano la correzione. Finché nessuna correzione esiste si parla di vulnerabilità **zero-day**; dopo la pubblicazione, finché la correzione non è installata, di vulnerabilità **n-day**. La seconda finestra è spesso la più pericolosa, perché l'avviso pubblico indica agli attaccanti che cosa cercare, e molti sistemi restano senza aggiornamenti per mesi.

<figure>
<img src="fig/c31_ciclo.svg" alt="">
<figcaption>Figura – Il ciclo di vita di una vulnerabilità. La divulgazione coordinata cerca di far coincidere la pubblicazione con la disponibilità della correzione; l'installazione rapida riduce la seconda finestra.</figcaption>
</figure>

La pratica condivisa è la **divulgazione coordinata** (*coordinated vulnerability disclosure*, CVD): chi scopre un difetto lo segnala in riservatezza al produttore, il produttore lo corregge entro un tempo concordato, e solo allora i dettagli vengono pubblicati. Il termine più diffuso è quello di 90 giorni adottato da Google Project Zero, prorogabile se la correzione è imminente; trascorso il termine il ricercatore pubblica comunque, perché il silenzio indefinito lascerebbe gli utenti esposti senza saperlo. Per ricevere le segnalazioni un'organizzazione dovrebbe avere una **politica di divulgazione** pubblica, che dica come segnalare e garantisca che chi segnala in buona fede non verrà perseguito, e un file `security.txt` (RFC 9116) sul proprio sito con i contatti. I programmi di **bug bounty** (capitolo 30) aggiungono una ricompensa.

### Identificare e valutare

Le vulnerabilità pubbliche ricevono un identificativo **CVE**, assegnato da una rete di autorità (CNA) che comprende i grandi produttori, i CERT nazionali e il MITRE, che coordina il programma; ogni anno se ne pubblicano decine di migliaia. A ogni CVE si associano le debolezze CWE, il punteggio di gravità **CVSS** (capitolo 26) e, nei database come la NVD statunitense e il database europeo **EUVD** dell'ENISA, attivo dal 2025, i prodotti e le versioni coinvolti. Poiché solo una piccola parte delle vulnerabilità viene davvero sfruttata, la gravità da sola non basta a decidere le priorità: il punteggio **EPSS** stima la probabilità che una vulnerabilità sia sfruttata nei 30 giorni successivi, e il catalogo **KEV** della CISA elenca quelle per cui lo sfruttamento è stato osservato. La gestione delle vulnerabilità nei propri sistemi, con l'inventario dei componenti (SBOM) e le priorità di installazione delle correzioni, è trattata nel capitolo 36.

### Gli obblighi europei

Il **Cyber Resilience Act** (regolamento UE 2024/2847, capitolo 38) ha trasformato buona parte di queste pratiche in obblighi per chi immette sul mercato europeo prodotti con elementi digitali. Dall'**11 settembre 2026** i produttori devono notificare le vulnerabilità **attivamente sfruttate** e gli incidenti gravi attraverso la piattaforma unica di segnalazione dell'ENISA: un preavviso entro 24 ore, una notifica entro 72 ore e un rapporto finale entro 14 giorni dalla disponibilità di una correzione; in Italia il destinatario nazionale è il CSIRT dell'Agenzia per la cybersicurezza nazionale. Dal dicembre 2027 si applicano gli altri requisiti: progettazione sicura, assenza di vulnerabilità note sfruttabili al momento della vendita, una politica di divulgazione coordinata, aggiornamenti di sicurezza gratuiti per tutto il periodo di supporto dichiarato e un SBOM del prodotto. La sicurezza della memoria, in questo quadro, smette di essere una scelta tecnica interna e diventa parte della responsabilità del produttore.

## !Riepilogo

- Gli errori di memoria, possibili in C e C++, sono da decenni la causa di circa il 70% delle vulnerabilità gravi nei grandi prodotti; si dividono in spaziali (fuori dai limiti), temporali (uso dopo la liberazione, doppia liberazione) e di interpretazione (tipo, inizializzazione, aritmetica).
- Il comportamento indefinito autorizza il compilatore ad assumere che certe situazioni non accadano: i controlli scritti dopo l'operazione indefinita possono sparire dall'eseguibile.
- Un errore di memoria raggiungibile da dati esterni può causare arresti, fughe di informazioni o la modifica dell'esecuzione; va trattato come potenzialmente sfruttabile.
- Le mitigazioni di compilatore (canary, FORTIFY, inizializzazione a zero), sistema (NX, ASLR, PIE, RELRO) e processore (CFI, shadow stack, PAC, MTE, SMEP/SMAP) alzano il costo degli attacchi ma non eliminano i difetti.
- Sanitizer, fuzzing guidato dalla copertura, analisi statica, esecuzione simbolica e verifica formale trovano i difetti prima del rilascio; OSS-Fuzz li applica in modo continuo ai progetti open source.
- Le gare TOCTOU si evitano lavorando sui descrittori invece che sui nomi; gli errori nei calcoli delle dimensioni con aritmetica controllata; i canali laterali con codice a tempo costante e confini tra processi.
- I linguaggi sicuri per la memoria eliminano intere classi di errori; scrivere in essi il codice nuovo ha ridotto le vulnerabilità di memoria di Android dal 76% a meno del 20%. Dove C e C++ restano, si usano librerie rafforzate e standard come CERT e MISRA.
- Le vulnerabilità seguono un ciclo di vita: la divulgazione coordinata, CVE, CVSS, EPSS e KEV ne organizzano la gestione, e dal settembre 2026 il Cyber Resilience Act obbliga i produttori a notificare quelle sfruttate.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Classifica come spaziale, temporale o di interpretazione ciascuno di questi errori: un ciclo <code>for (i = 0; i &lt;= n; i++)</code> su un array di <code>n</code> elementi; una funzione che restituisce l'indirizzo di un array locale; un puntatore a una struttura usato per leggere un oggetto di tipo diverso; un campo di una struttura mai assegnato e poi inviato in rete.</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Perché Heartbleed, che non permetteva di modificare nulla, è considerato una delle vulnerabilità più gravi della storia di Internet?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Spiega perché il controllo <code>if (lunghezza + 100 &lt; lunghezza)</code>, con <code>lunghezza</code> di tipo <code>int</code>, può essere eliminato dal compilatore. Riscrivilo in due modi corretti.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Che cosa protegge il canary dello stack, e che cosa non protegge? Indica almeno due errori di memoria che non rileva.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Spiega come NX e ASLR si completano a vicenda. Perché una fuga di informazioni che rivela un solo indirizzo può ridurre molto l'efficacia dell'ASLR?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Confronta lo shadow stack, i codici di autenticazione dei puntatori e MTE: che cosa protegge ciascuno, e quale dei tre può rilevare un uso dopo la liberazione?</p>
<p class="esercizio"><span class="liv">◆</span> <b>7.</b> Perché AddressSanitizer si usa nei test e non, di norma, nei programmi in produzione? Che cosa non può trovare, per quanto ben configurato?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Spiega perché un fuzzer guidato dalla copertura trova in pochi secondi difetti che un fuzzer puramente casuale non troverebbe mai. Che cosa deve scrivere lo sviluppatore per usarlo?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Un analizzatore statico segnala 400 possibili problemi in un progetto, di cui la maggior parte si rivelano falsi positivi. Perché è inevitabile che uno strumento sbagli in un senso o nell'altro, e come organizzeresti il lavoro del gruppo?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Un programma eseguito con privilegi elevati controlla con <code>access()</code> che l'utente possa scrivere il file indicato, poi lo apre con <code>open()</code>. Descrivi il problema e la correzione.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Un programma legge dal file un numero <code>n</code> di record, alloca <code>malloc(n * sizeof(struct record))</code> e poi legge <code>n</code> record. Che cosa può andare storto con un file preparato ad arte, e come si corregge?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>12.</b> Spiega con parole tue perché Spectre ha colpito anche programmi privi di errori. Perché l'isolamento dei siti in processi diversi è stata una delle difese più efficaci per i browser?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Un'azienda ha un prodotto con due milioni di righe di C++. Proponi una strategia realistica per ridurre le vulnerabilità di memoria nei prossimi cinque anni, motivando ogni scelta.</p>
<p class="esercizio"><span class="liv">◆</span> <b>14.</b> Uno studente trova una vulnerabilità nel software di un'azienda italiana. Descrivi come dovrebbe procedere, e quali obblighi ha l'azienda se la vulnerabilità risulta già sfruttata.</p>

## !Laboratorio di programmazione

I laboratori richiedono Linux con `clang` (versione 14 o successiva, con le librerie dei sanitizer: in Debian e Ubuntu il pacchetto `libclang-rt-dev` della stessa versione), `gcc`, `readelf` (pacchetto `binutils`), Python 3 e Rust (`rustc`, installabile con `rustup`). Tutti i programmi contengono errori **intenzionali** a scopo didattico e vanno eseguiti solo sul proprio computer.

### Gli errori che non si vedono

<p class="esercizio"><span class="lang">C</span><span class="liv">◆</span> Scrivi un programma con cinque errori di memoria tipici, ciascuno in una funzione scelta dalla riga di comando, ed eseguilo prima compilato normalmente e poi con AddressSanitizer, UndefinedBehaviorSanitizer e MemorySanitizer.</p>

Ogni funzione contiene un solo errore, tra quelli della tabella del capitolo. Il programma compila senza problemi, e questo è il primo insegnamento.

```c
/* errori.c - un catalogo di errori di memoria, per vedere come li riconoscono i
 * sanitizer. Ogni errore è in una funzione, scelta dalla riga di comando. */
#include <limits.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

static void oltre_il_limite(void)       /* scrittura oltre la fine di un blocco */
{
    char *nome = malloc(8);
    strcpy(nome, "Francesca");          /* 10 byte con il terminatore */
    free(nome);
}

static void uso_dopo_free(void)         /* lettura di memoria già liberata */
{
    int *voti = malloc(4 * sizeof *voti);
    voti[0] = 8;
    free(voti);
    printf("%d\n", voti[0]);
}

static void doppio_free(void)
{
    char *p = malloc(16);
    free(p);
    free(p);
}

static void overflow_con_segno(void)    /* comportamento indefinito (capitolo 13) */
{
    volatile int x = INT_MAX;
    printf("%d\n", x + 1);
}

static void non_inizializzata(void)     /* decisione presa su memoria mai scritta */
{
    int *v = malloc(sizeof *v);
    if (*v > 0)
        puts("positivo");
    free(v);
}

int main(int argc, char *argv[])
{
    const char *casi[] = {"limite", "uaf", "doppio", "overflow", "noninit"};
    void (*funzioni[])(void) = {oltre_il_limite, uso_dopo_free, doppio_free,
                                overflow_con_segno, non_inizializzata};
    for (int i = 0; argc > 1 && i < 5; i++)
        if (strcmp(argv[1], casi[i]) == 0)
            funzioni[i]();
    return 0;
}
```

Lo script compila tre versioni dello stesso sorgente, senza ottimizzazioni per non lasciare al compilatore il tempo di eliminare il codice difettoso, ed esegue ogni caso con la versione normale e con quella strumentata, riportando il codice di uscita della prima e la riga principale del rapporto della seconda.

```bash
#!/usr/bin/env bash
# sanitizer.sh - lo stesso programma, senza e con i sanitizer
set -uo pipefail
cd "$(dirname "$0")"
clang -g -O0 -w -o senza errori.c
clang -g -O0 -w -fsanitize=address,undefined -fno-sanitize-recover=all \
      -o asan errori.c
clang -g -O0 -w -fsanitize=memory -o msan errori.c

riassunto() {   # la prima riga significativa del rapporto del sanitizer
  grep -m1 -oE "(ERROR: AddressSanitizer: (attempting )?[a-z-]+|runtime error: [^:]*|\
WARNING: MemorySanitizer: [a-z-]+)" || echo "(nessun errore rilevato)"
}
for caso in limite uaf doppio overflow noninit; do
  bash -c "./senza $caso; exit \$?" >/dev/null 2>&1; codice=$?   # 134: abort
  if [ "$caso" = noninit ]; then bin=./msan; else bin=./asan; fi
  rapporto=$("$bin" "$caso" 2>&1 >/dev/null | riassunto)
  printf '%-9s senza: uscita %-3s con: %s\n' "$caso" "$codice" "$rapporto"
done
```

```text
limite    senza: uscita 0   con: ERROR: AddressSanitizer: heap-buffer-overflow
uaf       senza: uscita 0   con: ERROR: AddressSanitizer: heap-use-after-free
doppio    senza: uscita 134 con: ERROR: AddressSanitizer: attempting double-free
overflow  senza: uscita 0   con: runtime error: signed integer overflow
noninit   senza: uscita 0   con: WARNING: MemorySanitizer: use-of-uninitialized-value
```

Il risultato è la ragione per cui i sanitizer esistono: **quattro errori su cinque passano inosservati** senza strumenti, con codice di uscita 0, e il programma sembra funzionare. Solo la doppia liberazione viene notata dalla libreria standard, che interrompe il processo con un `abort` (codice 134). Con i sanitizer ogni errore produce un rapporto preciso; quello completo, che qui è ridotto alla prima riga, indica anche la riga del sorgente, la pila delle chiamate e, per gli errori sullo heap, dove il blocco era stato allocato e liberato. Estensioni: aggiungere un errore sullo stack (un array locale scritto oltre la fine) e uno di confusione di tipo; provare ThreadSanitizer su due thread che incrementano la stessa variabile senza mutex; misurare con `time` il rallentamento introdotto da ASan su un programma di calcolo.

### Fuzzing di un decodificatore

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆</span> Scrivi un decodificatore del formato RLE (coppie di ripetizioni e byte) con un controllo dei limiti incompleto, un punto d'ingresso per libFuzzer, e verifica quanto tempo serve al fuzzer per trovare l'errore; poi correggi il controllo e lascia lavorare il fuzzer sulla versione corretta.</p>

Il formato è quello delle immagini più semplici: la coppia `(3, 'A')` diventa `AAA`. Il controllo della versione difettosa è il tipo di errore che sfugge anche alla revisione del codice: verifica che ci sia spazio per **cominciare** la serie, non che ci sia spazio per **tutta** la serie.

```c
/* rle.c - decodifica di un formato a lunghezza di serie (RLE): coppie
 * (ripetizioni, byte). È il tipo di codice che si trova nei formati di immagine. */
#include <stddef.h>
#include <stdint.h>
#include <stdlib.h>
#include <string.h>

/* decodifica in un buffer di dimensione cap; restituisce i byte scritti o -1 */
long rle_decodifica(const uint8_t *in, size_t n, uint8_t *out, size_t cap)
{
    size_t scritti = 0;
    if (n % 2 != 0)
        return -1;                          /* coppie incomplete */
    for (size_t i = 0; i < n; i += 2) {
        size_t ripetizioni = in[i];
#ifndef CORRETTO
        if (scritti >= cap)                 /* controllo incompleto: verifica solo */
            return -1;                      /* l'inizio della serie, non la fine   */
#else
        if (ripetizioni > cap - scritti)    /* la serie intera deve entrare */
            return -1;
#endif
        memset(out + scritti, in[i + 1], ripetizioni);
        scritti += ripetizioni;
    }
    return (long)scritti;
}

/* punto d'ingresso per libFuzzer: chiamato milioni di volte con input mutati */
volatile uint8_t ultimo;                    /* impedisce al compilatore di
                                               eliminare le scritture "inutili" */
int LLVMFuzzerTestOneInput(const uint8_t *dati, size_t n)
{
    uint8_t *out = malloc(64);
    long k = rle_decodifica(dati, n, out, 64);
    if (k > 0)
        ultimo = out[k - 1];
    free(out);
    return 0;
}
```

```bash
#!/usr/bin/env bash
# fuzz.sh - fuzzing guidato dalla copertura con libFuzzer e AddressSanitizer
set -uo pipefail
cd "$(dirname "$0")"
rm -rf corpus && mkdir corpus
printf '\x03A\x02B' > corpus/esempio            # un input valido: "AAABB"
pulisci() { sed -E 's/^==[0-9]+==//; s/ (at pc|on address) .*//; s/0x[0-9a-f]+/0x…/g
                   s/crash-[0-9a-f]+/crash-…/; s/^ +/  /'; }

clang -g -O1 -fsanitize=fuzzer,address -o fuzz_rle rle.c
echo "== versione con il controllo incompleto"
inizio=$SECONDS
./fuzz_rle -seed=1 -max_total_time=60 corpus 2>&1 \
  | grep -E "ERROR: AddressSanitizer|WRITE of size|#[0-9]+ .*in rle_decodifica|\
Test unit written" | pulisci
echo "  errore trovato in $((SECONDS - inizio)) s"

clang -g -O1 -fsanitize=fuzzer,address -DCORRETTO -o fuzz_rle_ok rle.c
echo "== versione corretta, 20 secondi di fuzzing"
./fuzz_rle_ok -seed=1 -max_total_time=20 corpus 2>&1 | grep -E "^Done" \
  | sed -E 's/Done ([0-9]+) runs in ([0-9]+) s.*/  \1 input in \2 s, nessun errore/'
rm -f crash-* && rm -rf corpus
```

```text
== versione con il controllo incompleto
ERROR: AddressSanitizer: heap-buffer-overflow
WRITE of size 254 at 0x… thread T0
  #1 0x… in rle_decodifica /tmp/t51/rle.c:23:9
artifact_prefix='./'; Test unit written to ./crash-…
  errore trovato in 0 s
== versione corretta, 20 secondi di fuzzing
  16896829 input in 21 s, nessun errore
```

Il fuzzer trova l'errore subito: gli basta mutare il primo byte dell'esempio in un numero di ripetizioni grande perché la scrittura superi i 64 byte disponibili, e AddressSanitizer la ferma indicando la riga del `memset`. Il file `crash-…` contiene l'input che ha provocato l'errore e si può riprodurre con `./fuzz_rle crash-…`; nei progetti reali diventa un test di regressione. La versione corretta resiste a quasi 17 milioni di input in 20 secondi. Un dettaglio istruttivo: nella prima versione del laboratorio il fuzzer non trovava nulla, perché il compilatore aveva eliminato le scritture del `memset` in un buffer che nessuno leggeva; la lettura dell'ultimo byte in una variabile `volatile` costringe il programma a eseguirle. Il punto d'ingresso deve esercitare davvero il codice che si vuole provare. Estensioni: aggiungere un codificatore e un punto d'ingresso che verifichi che decodificare ciò che si è codificato restituisca l'input originale (*fuzzing differenziale*); fornire al fuzzer un dizionario; provare lo stesso decodificatore con AFL++.

### Lo stesso errore in Rust

<p class="esercizio"><span class="lang">Rust</span><span class="liv">◆◆</span> Riscrivi in Rust il decodificatore, sia con lo stesso controllo incompleto sia in modo idiomatico, e verifica che cosa accade con l'input ostile; poi scrivi un uso dopo la liberazione e osserva la reazione del compilatore.</p>

La versione ingenua riproduce fedelmente l'errore di logica del C; quella idiomatica usa un vettore che cresce e un limite esplicito al risultato, restituendo un `Result` invece di un codice numerico.

```rust
// rle.rs - lo stesso decodificatore RLE in Rust
// compilare con: rustc -O rle.rs && ./rle

// versione con lo stesso controllo incompleto del C: scrive in un array di 64 byte
fn decodifica_ingenua(input: &[u8], out: &mut [u8; 64]) -> Result<usize, String> {
    let mut scritti = 0;
    for coppia in input.chunks_exact(2) {
        let (ripetizioni, byte) = (coppia[0] as usize, coppia[1]);
        if scritti >= out.len() {
            return Err("buffer pieno".into());
        }
        out[scritti..scritti + ripetizioni].fill(byte); // indici sempre controllati
        scritti += ripetizioni;
    }
    Ok(scritti)
}

// versione idiomatica: un vettore che cresce, con un limite esplicito
fn decodifica(input: &[u8], massimo: usize) -> Result<Vec<u8>, String> {
    if input.len() % 2 != 0 {
        return Err("coppia incompleta".into());
    }
    let mut out = Vec::new();
    for coppia in input.chunks_exact(2) {
        let (ripetizioni, byte) = (coppia[0] as usize, coppia[1]);
        if out.len() + ripetizioni > massimo {
            return Err(format!("risultato oltre {massimo} byte"));
        }
        out.extend(std::iter::repeat(byte).take(ripetizioni));
    }
    Ok(out)
}

fn main() {
    let valido = [3, b'A', 2, b'B'];
    let ostile = [255, b'X'];

    println!("1. idiomatica, input valido: {:?}",
             decodifica(&valido, 64).map(|v| String::from_utf8(v).unwrap()));
    println!("2. idiomatica, input ostile: {:?}", decodifica(&ostile, 64));

    // 3. la versione ingenua: l'errore di logica resta, ma non corrompe la memoria
    let esito = std::panic::catch_unwind(|| {
        let mut buffer = [0u8; 64];
        decodifica_ingenua(&ostile, &mut buffer)
    });
    let messaggio = if esito.is_err() {
        "panic controllato, nessuna scrittura oltre il buffer"
    } else {
        "terminata"
    };
    println!("3. ingenua, input ostile: {messaggio}");
}
```

```rust
// prestito.rs - un "uso dopo la liberazione" che in Rust non compila
fn main() {
    let voti = vec![8, 7, 9];
    let primo = &voti[0];       // un riferimento dentro il vettore
    drop(voti);                 // il vettore viene liberato...
    println!("{primo}");        // ...ma il riferimento è ancora usato
}
```

```text
1. idiomatica, input valido: Ok("AAABB")
2. idiomatica, input ostile: Err("risultato oltre 64 byte")
3. ingenua, input ostile: panic controllato, nessuna scrittura oltre il buffer
---
error[E0505]: cannot move out of `voti` because it is borrowed
 --> prestito.rs:5:10
  |
3 |     let voti = vec![8, 7, 9];
  |         ---- binding `voti` declared here
4 |     let primo = &voti[0];       // un riferimento dentro il vettore
  |                  ---- borrow of `voti` occurs here
5 |     drop(voti);                 // il vettore viene liberato...
  |          ^^^^ move out of `voti` occurs here
6 |     println!("{primo}");        // ...ma il riferimento è ancora usato
  |                ----- borrow later used here
  |
help: consider cloning the value if the performance cost is acceptable
  |
```

La versione idiomatica rifiuta l'input ostile con un errore esplicito. Quella ingenua contiene ancora il difetto di logica, ma il risultato è molto diverso dal C: l'accesso all'intervallo `out[0..255]` di un array di 64 byte viene controllato e provoca un *panic*, cioè un arresto ordinato del thread (il messaggio, inviato sullo standard error, è stato escluso dall'output), senza che un solo byte venga scritto fuori dal buffer. Un errore di sicurezza è diventato un errore di disponibilità. Il secondo programma non arriva nemmeno a essere eseguito: il compilatore rifiuta di liberare il vettore mentre esiste un riferimento al suo primo elemento, e il messaggio indica le tre righe coinvolte. È lo stesso uso dopo la liberazione che AddressSanitizer ha trovato a tempo di esecuzione nel primo laboratorio, scoperto qui prima ancora di avere un eseguibile. Estensioni: scrivere una versione del decodificatore che lavori su un iteratore senza allocare memoria; chiamare dal Rust la funzione C del laboratorio precedente con un blocco `unsafe` e discutere quali garanzie si perdono; provare il decodificatore con `cargo fuzz`.

### Verificare l'indurimento di un eseguibile

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Scrivi un programma che legga le intestazioni ELF di un eseguibile con <code>readelf</code> e riporti quali mitigazioni sono attive (PIE, NX, RELRO, canary e FORTIFY), e usalo per confrontare lo stesso programma compilato senza e con le opzioni di indurimento.</p>

Ogni mitigazione lascia una traccia nel file: il tipo `DYN` dell'eseguibile per PIE, i permessi del segmento `GNU_STACK` per NX, il segmento `GNU_RELRO` e il flag `BIND_NOW` per RELRO, il simbolo `__stack_chk_fail` per il canary e le funzioni con suffisso `_chk` per FORTIFY. È lo stesso metodo dello strumento `checksec`, molto usato nelle verifiche.

```python
"""indurimento.py - quali mitigazioni ha un eseguibile ELF? (stile checksec)

Legge le intestazioni con readelf e controlla PIE, NX, RELRO, canary, FORTIFY.
Uso: python3 indurimento.py eseguibile [eseguibile ...]
"""
import subprocess
import sys


def readelf(opzioni, file):
    return subprocess.run(["readelf", "-W", *opzioni, file],
                          capture_output=True, text=True, check=True).stdout


def analizza(file):
    intest = readelf(["-h"], file)
    segmenti = readelf(["-l"], file)
    dinamica = readelf(["-d"], file)
    simboli = readelf(["--dyn-syms"], file)

    pie = "DYN (" in intest                      # Position Independent Executable
    stack = [r for r in segmenti.splitlines() if "GNU_STACK" in r]
    nx = bool(stack) and "RWE" not in stack[0]   # stack non eseguibile
    if "GNU_RELRO" not in segmenti:
        relro = "assente"
    elif "BIND_NOW" in dinamica or "FLAGS_1" in dinamica and "NOW" in dinamica:
        relro = "completo"
    else:
        relro = "parziale"
    canary = "__stack_chk_fail" in simboli       # protezione dello stack
    fortify = sorted({s.split("@")[0].split()[-1] for s in simboli.splitlines()
                      if "_chk@" in s and "__stack_chk_fail" not in s})
    return {"PIE": pie, "NX": nx, "RELRO": relro, "canary": canary,
            "FORTIFY": ", ".join(fortify) if fortify else False}


def mostra(valore):
    if valore is True:
        return "sì"
    if valore is False:
        return "no"
    return valore


if __name__ == "__main__":
    for file in sys.argv[1:]:
        print(f"== {file}")
        for chiave, valore in analizza(file).items():
            print(f"   {chiave:8} {mostra(valore)}")
```

```c
/* saluto.c - un programma minimo con un buffer sullo stack */
#include <stdio.h>
#include <string.h>

int main(int argc, char **argv)
{
    char nome[32];
    strcpy(nome, argc > 1 ? argv[1] : "mondo");   /* copia senza limite */
    printf("Ciao, %s!\n", nome);
    return 0;
}
```

```bash
#!/usr/bin/env bash
# compila.sh - lo stesso sorgente, senza e con le opzioni di indurimento
set -euo pipefail
cd "$(dirname "$0")"
gcc -O2 -w -fno-stack-protector -no-pie -z execstack -z norelro \
    -U_FORTIFY_SOURCE -o saluto_nudo saluto.c
gcc -O2 -w -fstack-protector-strong -fPIE -pie -D_FORTIFY_SOURCE=3 \
    -Wl,-z,relro,-z,now -o saluto_indurito saluto.c
python3 indurimento.py saluto_nudo saluto_indurito
echo "== esecuzione con un argomento troppo lungo (60 caratteri)"
lungo=$(printf 'x%.0s' {1..60})
bash -c './saluto_indurito "$1" 2>err.txt' _ "$lungo" >/dev/null 2>&1 \
  || echo "   uscita $?: $(head -c 60 err.txt)"
rm -f err.txt
```

```text
== saluto_nudo
   PIE      no
   NX       no
   RELRO    assente
   canary   no
   FORTIFY  no
== saluto_indurito
   PIE      sì
   NX       sì
   RELRO    completo
   canary   sì
   FORTIFY  __printf_chk, __strcpy_chk
== esecuzione con un argomento troppo lungo (60 caratteri)
   uscita 134: *** buffer overflow detected ***: terminated
```

La prima versione ha tutte le protezioni disattivate, compreso lo stack eseguibile; la seconda le ha tutte, e `FORTIFY` ha sostituito `strcpy` e `printf` con le versioni che conoscono la dimensione della destinazione. L'ultima riga mostra l'effetto pratico: l'argomento di 60 caratteri, che non entra nei 32 byte di `nome`, viene fermato da `__strcpy_chk` **prima** di scrivere oltre il buffer, e il programma termina con un messaggio chiaro invece di continuare con lo stack corrotto. Le distribuzioni Linux moderne compilano i loro pacchetti con queste opzioni, ma i programmi compilati a mano, il firmware e i progetti con file di compilazione vecchi spesso non le hanno: un controllo automatico nella pipeline di integrazione continua (capitolo 36) le rende obbligatorie. Estensioni: aggiungere il controllo dello shadow stack (la proprietà `SHSTK` nelle note `.note.gnu.property`, visibile con `readelf -n`); esaminare con lo script gli eseguibili di `/usr/bin` e contare quelli senza PIE; confrontare con l'opzione `-fhardened` di GCC 14.

## !Progetto del capitolo

!!! progetto "Progetto: rendere robusta una libreria C"
    **Obiettivo.** Scegliere una piccola libreria C open source che analizza un formato di dati (un parser di file INI, CSV, JSON, o di un formato di immagine semplice), oppure un parser scritto dalla classe, e applicare in modo sistematico le tecniche del capitolo per trovarne e correggerne i difetti.

    **Requisiti.**

    1. Compilazione con gli avvisi completi e analisi statica con clang-tidy o cppcheck, con l'esame motivato di ogni segnalazione.
    2. Una suite di test eseguita con AddressSanitizer e UndefinedBehaviorSanitizer.
    3. Almeno un punto d'ingresso per libFuzzer, un corpus iniziale ragionato e una campagna di fuzzing di almeno un'ora, con la copertura raggiunta misurata.
    4. La correzione di ogni difetto trovato, con l'input che lo provoca aggiunto ai test di regressione.
    5. La compilazione con le opzioni di indurimento e la verifica con lo script del laboratorio.
    6. La riscrittura in Rust della funzione più critica, con un confronto delle prestazioni e una discussione dei blocchi `unsafe` necessari per l'interfaccia.

    **Consegna.** Il repository con i test e i punti d'ingresso, e una relazione con i difetti trovati, la loro classificazione CWE, la gravità stimata e, se la libreria è pubblica, la bozza di una segnalazione al progetto secondo la sua politica di divulgazione.

    **Valutazione suggerita.** Analisi statica e sanitizer (20%), fuzzing e copertura (30%), correzioni e test di regressione (25%), riscrittura e relazione (25%).

## !Soluzioni degli esercizi di teoria

1. Il ciclo con `<=` accede all'elemento `n`, uno oltre la fine: errore spaziale (*off-by-one*). L'indirizzo di un array locale restituito da una funzione punta a uno stack che verrà riusato: errore temporale. La lettura di un oggetto attraverso un puntatore di tipo diverso: confusione di tipo, errore di interpretazione. Il campo mai assegnato è memoria non inizializzata, anch'essa di interpretazione, e inviandolo in rete si rischia una fuga di informazioni.
2. Perché permetteva, a chiunque potesse contattare un server, di leggere ripetutamente frammenti della sua memoria senza lasciare tracce nei registri. In quei frammenti potevano esserci le chiavi private dei certificati, con cui decifrare il traffico e impersonare il server, oltre a password e cookie di sessione. Colpiva una libreria usata da una grande parte dei server web, e la correzione richiedeva anche di revocare e sostituire i certificati.
3. L'overflow di un intero con segno è comportamento indefinito: il compilatore può assumere che `lunghezza + 100` non trabocchi mai, e allora la condizione è sempre falsa e il ramo viene eliminato. Correzioni: confrontare prima dell'operazione, `if (lunghezza > INT_MAX - 100)`; oppure usare l'aritmetica controllata, `if (ckd_add(&risultato, lunghezza, 100))` in C23 o `__builtin_add_overflow` in GCC e Clang.
4. Il canary protegge i dati di controllo di una funzione, in particolare l'indirizzo di ritorno, dagli overflow **contigui** di un buffer sullo stack, rilevandoli al momento del ritorno. Non rileva le scritture che saltano il canary (un indice scelto male che scrive direttamente più in alto), gli errori sullo heap, gli usi dopo la liberazione, le letture oltre il limite e le modifiche alle altre variabili locali, che avvengono prima del controllo.
5. NX impedisce di eseguire dati scritti in memoria, quindi chi sfrutta un errore deve riusare codice già presente nel programma e nelle librerie; l'ASLR rende sconosciuti gli indirizzi di quel codice. Ma l'ASLR sposta ogni modulo come un blocco unico: conoscere un solo indirizzo di una libreria permette di calcolare tutti gli altri della stessa libreria. Per questo le fughe di informazioni vanno corrette come gli overflow.
6. Lo shadow stack protegge gli indirizzi di ritorno, confrontandoli con una copia in memoria protetta. PAC firma i puntatori, soprattutto di codice, e rileva quelli modificati. MTE associa un colore a memoria e puntatori e rileva gli accessi con colori diversi: è l'unico dei tre che può rilevare un uso dopo la liberazione, perché la memoria liberata e riassegnata cambia colore.
7. Perché rallenta il programma di circa due volte, usa molta più memoria e aggiunge un ambiente di esecuzione che non è pensato per resistere agli attacchi; in produzione si preferiscono strumenti leggeri come HWASan su MTE o campionamenti come GWP-ASan. Non può trovare gli errori nel codice che non viene eseguito durante i test, né gli errori di logica e di autorizzazione, che non violano le regole della memoria.
8. Il fuzzer casuale genera quasi sempre input che falliscono i primi controlli di formato, e non raggiunge mai il codice più profondo. Quello guidato dalla copertura conserva ogni input che percorre un ramo nuovo e lo usa come base per altre mutazioni, superando un controllo alla volta: in pratica costruisce gradualmente input validi. Lo sviluppatore deve scrivere il punto d'ingresso, che passa i byte generati alla funzione da provare, e preparare un corpus iniziale di esempi.
9. Per il teorema di Rice nessun programma può decidere in generale le proprietà del comportamento di un altro: uno strumento deve approssimare, e può farlo in eccesso, segnalando anche casi innocui, o in difetto, perdendo difetti reali. Organizzazione: configurare le regole sui problemi più importanti, esaminare le segnalazioni per gravità, annotare nel codice i falsi positivi con la motivazione, correggere i veri problemi, e da quel momento bloccare nella pipeline solo le segnalazioni nuove.
10. È una condizione di gara TOCTOU: tra `access()` e `open()` un utente può sostituire il file con un collegamento simbolico verso un file che solo il programma privilegiato può scrivere, come un file di configurazione del sistema. Correzione: rinunciare ai privilegi e aprire il file con i permessi dell'utente, oppure aprirlo con `O_NOFOLLOW` e fare i controlli con `fstat` sul descrittore ottenuto.
11. Con `n` molto grande il prodotto trabocca e diventa un numero piccolo: l'allocazione riesce con pochi byte, e la lettura di `n` record scrive ben oltre la fine del blocco. Si corregge verificando `n` rispetto a un massimo ragionevole e alla dimensione del file, e calcolando il prodotto con `calloc(n, sizeof(struct record))` o con l'aritmetica controllata, rifiutando il file in caso di overflow.
12. Spectre sfrutta l'esecuzione speculativa: il processore esegue in anticipo istruzioni che, secondo il codice, non dovrebbero essere eseguite, per esempio un accesso a un array dopo un controllo dei limiti che fallirà. I risultati vengono scartati, ma lasciano tracce nella cache misurabili con il tempo di accesso. Il programma è corretto, ma il processore no. Mettendo i siti in processi diversi, un codice JavaScript ostile non condivide più lo spazio di indirizzi con i dati di altri siti, e non c'è nulla da leggere speculativamente.
13. Una strategia ragionevole: attivare subito tutte le opzioni di indurimento e gli avvisi del compilatore; eseguire i test con i sanitizer e aggiungere il fuzzing continuo ai componenti che leggono dati esterni, a cominciare dai parser; adottare le librerie standard rafforzate e le linee guida C++ Core Guidelines per il codice modificato; scrivere il codice **nuovo** in un linguaggio sicuro, a cominciare dai componenti più esposti, con interfacce ben definite verso il C++ esistente; misurare ogni anno la quota delle vulnerabilità di memoria. Riscrivere tutto sarebbe troppo costoso e rischioso, e i dati di Android mostrano che il codice vecchio e stabile produce relativamente poche vulnerabilità.
14. Lo studente non deve sfruttare la vulnerabilità oltre il minimo necessario a confermarla, né accedere a dati altrui: provare sistemi altrui senza autorizzazione è un reato. Deve cercare la politica di divulgazione dell'azienda o il file `security.txt` e segnalare in riservatezza, con una descrizione chiara e riproducibile; se non trova un contatto o non riceve risposta, può rivolgersi al CSIRT Italia, che coordina la divulgazione. Se l'azienda produce un prodotto con elementi digitali e la vulnerabilità risulta attivamente sfruttata, il Cyber Resilience Act la obbliga a notificarla tramite la piattaforma dell'ENISA: preavviso entro 24 ore, notifica entro 72 ore, rapporto finale entro 14 giorni dalla disponibilità della correzione.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 20 ore: classi di errori e comportamento indefinito (4 ore), mitigazioni (4 ore), sanitizer, fuzzing e analisi statica (5 ore), gare, errori numerici e canali laterali (3 ore), linguaggi sicuri e ciclo di vita delle vulnerabilità (4 ore), più il laboratorio.
    - **Prerequisiti**: il capitolo presuppone il C del capitolo 13 e la gestione della memoria del capitolo 2; conviene riprendere con la classe il record di attivazione e lo heap con un debugger prima di cominciare.
    - **Taglio difensivo**: il capitolo spiega perché gli errori di memoria sono pericolosi senza insegnare a costruire attacchi; chi vuole approfondire lo sfruttamento a scopo di ricerca deve farlo in percorsi dedicati, in ambienti autorizzati e con le cautele del capitolo 38.
    - **Vedere per credere**: il primo laboratorio, con quattro errori invisibili su cinque, colpisce molto gli studenti; conviene farlo prima di spiegare i sanitizer, chiedendo di prevedere l'esito di ogni caso.
    - **Rust in classe**: anche due ore di Rust, limitate al possesso e al prestito, fanno capire il valore delle garanzie a tempo di compilazione meglio di qualunque spiegazione; il messaggio d'errore del laboratorio è un ottimo punto di partenza.
    - **Errori comuni**: credere che un programma che "funziona" non abbia errori di memoria; considerare innocuo un difetto che provoca "solo" un crash; pensare che le mitigazioni rendano superflua la correzione; confondere sicurezza della memoria e sicurezza in generale.
    - **Collegamenti**: il capitolo è il punto d'incontro di molti capitoli precedenti: la memoria virtuale e lo stack del capitolo 2, il comportamento indefinito e le ottimizzazioni del capitolo 5, il C del capitolo 13, il possesso e il prestito del capitolo 11, i canali laterali del capitolo 27. Un breve ripasso iniziale, guidato da domande, aiuta la classe a vedere che la sicurezza nasce da questi concetti e non da nozioni separate.
    - **Leggere gli avvisi reali**: far esaminare a gruppi alcuni avvisi pubblici recenti di progetti open source (per esempio gli avvisi di sicurezza di OpenSSL o di curl), classificando il difetto secondo la tabella del capitolo e individuando lo strumento che l'avrebbe potuto trovare, è un esercizio breve e molto concreto.
    - **Verifica**: esercizi 1, 4, 6, 7, 10 e 11 per lo scritto; 2, 3, 5, 8, 9 e 12–14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- B. Kernighan, D. Ritchie, *Il linguaggio C*, e R. Seacord, *Effective C*, 2ª edizione, No Starch Press, 2024. Il secondo dedica grande attenzione al comportamento indefinito e alla codifica sicura.
- SEI CERT, *SEI CERT C Coding Standard*, disponibile gratuitamente sul sito del Software Engineering Institute.
- OpenSSF, *Compiler Options Hardening Guide for C and C++*, aggiornata regolarmente e disponibile gratuitamente.
- Il progetto curl pubblica per ogni vulnerabilità corretta un avviso dettagliato e una classificazione, comprese le statistiche su quante sarebbero state evitate con un linguaggio sicuro per la memoria (curl.se/docs/security.html).
- A. Zeller e altri, *The Fuzzing Book* (fuzzingbook.org), un libro interattivo e gratuito sulle tecniche di generazione automatica dei test.
- S. Klabnik, C. Nichols, *The Rust Programming Language* (doc.rust-lang.org/book), in particolare i capitoli sul possesso e sul prestito.
- CISA e NSA, *Memory Safe Languages: Reducing Vulnerabilities in Modern Software Development*, giugno 2025, e i rapporti di Google sulla sicurezza della memoria in Android.
- ENISA, *Single Reporting Platform* e linee guida sul Cyber Resilience Act, e la *Guida alla divulgazione coordinata delle vulnerabilità* del CERT/CC.

