<p class="lead">Sotto ogni programma, in qualsiasi linguaggio sia scritto, il processore esegue solo istruzioni macchina: spostare un valore in un registro, sommare due numeri, confrontarli, saltare a un altro indirizzo. Il linguaggio assembly è la forma leggibile di queste istruzioni. Oggi quasi nessuno scrive programmi interi in assembly, ma saperlo leggere resta indispensabile per capire che cosa fa davvero il codice generato dai compilatori, per scrivere le poche parti di un sistema operativo o di un firmware che non si possono scrivere altrimenti e, soprattutto, per la sicurezza: l'analisi dei malware, la ricerca di vulnerabilità nei programmi di cui non si ha il sorgente e lo studio degli exploit avvengono al livello delle istruzioni macchina. Questo capitolo presenta l'architettura x86-64, con un confronto con ARM64, le convenzioni di chiamata, il rapporto tra C e assembly, le chiamate di sistema, i formati degli eseguibili e gli strumenti dell'analisi a basso livello.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - spiegare il ruolo dell'assembly e le differenze tra architetture CISC e RISC, x86-64, ARM64 e RISC-V;
    - descrivere registri, flag e modi di indirizzamento di x86-64, nelle sintassi Intel e AT&T;
    - leggere e scrivere le istruzioni fondamentali di trasferimento, aritmetica, logica, confronto e salto;
    - descrivere lo stack, i record di attivazione e le convenzioni di chiamata System V e Windows x64;
    - riconoscere nell'assembly generato da un compilatore le strutture del C;
    - scrivere un programma che usa direttamente le chiamate di sistema di Linux;
    - descrivere la struttura degli eseguibili ELF e PE e il collegamento dinamico;
    - usare disassemblatori e debugger per analizzare un programma senza sorgente.

## Dal codice macchina all'assembly

### Perché studiare l'assembly

Il capitolo 1 ha descritto il processore e il ciclo di esecuzione delle istruzioni, e il capitolo 5 il compilatore che traduce un linguaggio ad alto livello in codice macchina. L'**assembly** sta tra i due: ogni sua riga corrisponde, con poche eccezioni, a una singola istruzione macchina, scritta con un nome mnemonico (`add`, `mov`, `jmp`) e operandi leggibili invece che come sequenza di byte. Il programma che lo traduce in codice macchina si chiama **assemblatore**; quello che fa il percorso inverso, dai byte all'assembly, **disassemblatore**.

Chi studia informatica incontra l'assembly in molte situazioni: per capire il funzionamento reale di puntatori, stack e chiamate di funzione; per valutare il codice prodotto dal compilatore quando le prestazioni contano; nel codice di avvio dei sistemi operativi, nei gestori delle interruzioni e nel firmware dei microcontrollori (capitolo 37); nelle istruzioni vettoriali usate dalle librerie di calcolo, multimediali e crittografiche. Ma è nella sicurezza che l'assembly diventa un linguaggio di uso quotidiano: un malware arriva come eseguibile, senza sorgente; una vulnerabilità in un programma commerciale si trova e si comprende leggendo il suo codice disassemblato; un exploit manipola registri, stack e indirizzi di ritorno (capitoli 31 e 34).

### Architetture e set di istruzioni

L'insieme delle istruzioni che un processore comprende si chiama **ISA** (*Instruction Set Architecture*). Le ISA si dividono tradizionalmente in due filosofie (capitolo 1). Le architetture **CISC** (*Complex Instruction Set Computer*), come x86, hanno molte istruzioni, di lunghezza variabile, che possono lavorare direttamente sulla memoria e svolgere operazioni complesse. Le architetture **RISC** (*Reduced Instruction Set Computer*), come ARM e RISC-V, hanno istruzioni più semplici e di lunghezza fissa, e accedono alla memoria solo con istruzioni dedicate di caricamento e memorizzazione (*load/store*), con molti registri. Nei processori moderni la distinzione è sfumata: un processore x86 traduce internamente le istruzioni complesse in micro-operazioni semplici, simili a istruzioni RISC.

Le ISA più importanti oggi sono tre.

- **x86-64** (detta anche AMD64 o Intel 64): l'estensione a 64 bit, proposta da AMD nel 2000, dell'architettura x86 nata con l'Intel 8086 del 1978. Domina nei PC e nei server, e conserva la compatibilità con quasi cinquant'anni di software.
- **ARM64** (AArch64): l'architettura a 64 bit di ARM, nei telefoni, nei tablet, nei Mac con processori Apple Silicon, nei processori per server come AWS Graviton e in molti sistemi embedded. ARM non produce processori, ma concede in licenza l'architettura e i progetti.
- **RISC-V**: un'architettura aperta e libera da licenze, nata all'Università di Berkeley nel 2010, in rapida diffusione nei microcontrollori, nei dispositivi embedded e nella ricerca.

Il capitolo usa principalmente x86-64 su Linux, l'architettura che si incontra più spesso nell'analisi dei programmi per PC e server, e mostra le differenze con ARM64.

## L'architettura x86-64

### Registri

Un processore x86-64 ha sedici **registri generali** a 64 bit. I primi otto hanno nomi storici, ereditati dall'8086 e legati a usi tradizionali: `rax` (accumulatore, e valore restituito dalle funzioni), `rbx`, `rcx` (contatore), `rdx`, `rsi` e `rdi` (sorgente e destinazione nelle operazioni sulle stringhe), `rbp` (base del record di attivazione) e `rsp` (cima dello stack). Gli altri otto si chiamano semplicemente `r8`…`r15`. Ogni registro si può usare anche in parte: `eax` indica i 32 bit bassi di `rax`, `ax` i 16 bit bassi, `al` gli 8 bit bassi. Una regola da ricordare: scrivere nella parte a 32 bit (`eax`) azzera automaticamente i 32 bit alti del registro, mentre scrivere in `ax` o `al` lascia invariato il resto.

<figure>
<img src="fig/c21_registri.svg" alt="">
<figcaption>Figura – I registri generali di x86-64 e le loro parti: <code>rax</code> a 64 bit contiene <code>eax</code> a 32 bit, che contiene <code>ax</code> a 16 bit, diviso a sua volta in <code>ah</code> e <code>al</code>. A destra, il puntatore all'istruzione e i flag principali del registro <code>rflags</code>.</figcaption>
</figure>

Due registri speciali completano il quadro. Il **puntatore all'istruzione** `rip` contiene l'indirizzo della prossima istruzione da eseguire: non si scrive direttamente, ma viene modificato dalle istruzioni di salto, di chiamata e di ritorno, e controllarlo è l'obiettivo finale di quasi ogni exploit. Il registro dei **flag** `rflags` contiene bit impostati dalle operazioni aritmetiche e logiche e usati dai salti condizionati: **ZF** (*zero*: il risultato è zero), **SF** (*sign*: il risultato è negativo), **CF** (*carry*: riporto oltre il bit più alto, cioè overflow senza segno) e **OF** (*overflow*: overflow con segno). Esistono poi i registri vettoriali `xmm`, `ymm` e `zmm` (da 128 a 512 bit) per i calcoli in virgola mobile e le istruzioni SIMD, che elaborano più dati con un'istruzione sola.

### Sintassi Intel e AT&T

Esistono due sintassi per scrivere l'assembly x86, che si incontrano entrambe. La **sintassi Intel**, usata dalla documentazione dei produttori, da NASM, da Visual Studio e dalla maggior parte degli strumenti di analisi, scrive prima la destinazione. La **sintassi AT&T**, predefinita negli strumenti GNU (`gcc -S`, `objdump`, `gdb`), scrive prima la sorgente, antepone `%` ai registri e `$` alle costanti, e indica la dimensione con un suffisso del nome. Gli strumenti GNU passano alla sintassi Intel con l'opzione `-M intel` o `-masm=intel`, ed è quella usata in questo capitolo.

| Operazione | Sintassi Intel | Sintassi AT&T |
|---|---|---|
| copia una costante in un registro | `mov eax, 1` | `movl $1, %eax` |
| somma tra registri | `add rax, rbx` | `addq %rbx, %rax` |
| carica dalla memoria | `mov rax, [rbp-8]` | `movq -8(%rbp), %rax` |
| indirizzo con indice e scala | `mov eax, [rdi+rcx*4]` | `movl (%rdi,%rcx,4), %eax` |

### I modi di indirizzamento

Un operando può essere un registro, una costante (*immediato*) o una posizione di memoria. La forma generale di un indirizzo di memoria x86-64 è `[base + indice × scala + spiazzamento]`, dove base e indice sono registri, la scala vale 1, 2, 4 o 8 e lo spiazzamento è una costante. Questa forma corrisponde esattamente all'accesso agli array del C (capitolo 13): `v[i]` su un array di `int` all'indirizzo contenuto in `rdi`, con `i` in `rcx`, diventa `[rdi + rcx*4]`. Un caso molto comune nel codice a 64 bit è l'indirizzamento **relativo a `rip`** (`[rip + 0x2f3a]`), con cui il codice raggiunge le variabili globali e le costanti indipendentemente dall'indirizzo in cui è stato caricato, requisito degli eseguibili PIE e dell'ASLR (capitolo 13).

### Le istruzioni fondamentali

Un numero sorprendentemente piccolo di istruzioni copre la grande maggioranza del codice che si legge.

| Gruppo | Istruzioni | Esempio e significato |
|---|---|---|
| trasferimento | `mov`, `movzx`, `movsx`, `lea`, `xchg` | `mov rax, [rbx]`: copia in `rax` gli 8 byte all'indirizzo in `rbx` |
| aritmetica | `add`, `sub`, `imul`, `idiv`, `inc`, `dec`, `neg` | `sub rsp, 32`: riserva 32 byte sullo stack |
| logica e bit | `and`, `or`, `xor`, `not`, `shl`, `shr`, `sar` | `xor eax, eax`: azzera `eax` (forma breve e veloce) |
| confronto | `cmp`, `test` | `cmp rdi, rsi`: calcola `rdi − rsi` e imposta i flag senza salvare il risultato |
| salto | `jmp`, `je`/`jz`, `jne`, `jl`, `jg`, `jb`, `ja`… | `jl etichetta`: salta se il confronto precedente era "minore" con segno |
| stack e funzioni | `push`, `pop`, `call`, `ret` | `call f`: mette sullo stack l'indirizzo di ritorno e salta a `f` |
| condizionali | `cmovcc`, `setcc` | `cmovg eax, edi`: copia solo se "maggiore", senza salti |

Due istruzioni meritano un commento. **`lea`** (*load effective address*) calcola un indirizzo con la forma `[base + indice × scala + spiazzamento]` senza leggere la memoria, e i compilatori la usano spesso come un'addizione con moltiplicazione: `lea eax, [rdi+rdi*2]` calcola `3 × rdi` in un'istruzione. I **salti condizionati** esistono in due famiglie: `jl`, `jg`, `jle`, `jge` per i confronti tra numeri con segno (usano SF e OF), `jb`, `ja`, `jbe`, `jae` (*below*, *above*) per quelli senza segno (usano CF). Vedere quale famiglia usa il compilatore rivela se una variabile era dichiarata con o senza segno, informazione preziosa nella ricerca di vulnerabilità sugli interi (capitolo 13).

## Lo stack e le chiamate di funzione

### Lo stack

Lo **stack** è una zona di memoria gestita come una pila (capitolo 4), che su x86-64 **cresce verso gli indirizzi bassi**: `push rax` decrementa `rsp` di 8 e scrive `rax` all'indirizzo risultante, `pop rax` legge il valore in cima e incrementa `rsp` di 8. L'istruzione **`call f`** mette sullo stack l'indirizzo dell'istruzione successiva (l'**indirizzo di ritorno**) e salta a `f`; **`ret`** lo riprende dallo stack e vi salta. Tutto il meccanismo delle funzioni si regge quindi su un valore scritto in memoria, accanto alle variabili locali: è per questo che un buffer overflow sullo stack può dirottare l'esecuzione (capitolo 13).

Ogni chiamata in corso ha il proprio **record di attivazione** (*stack frame*) con l'indirizzo di ritorno, le variabili locali, i registri salvati e lo spazio per gli argomenti delle funzioni chiamate. Il codice di una funzione inizia con un **prologo** che prepara il record e termina con un **epilogo** che lo smonta:

```nasm
funzione:
    push    rbp              ; prologo: salva il frame pointer del chiamante
    mov     rbp, rsp         ; rbp indica la base del nuovo record
    sub     rsp, 32          ; spazio per le variabili locali
    ...                      ; le variabili sono a [rbp-8], [rbp-16], ...
    mov     rsp, rbp         ; epilogo: libera le variabili locali
    pop     rbp              ; ripristina il frame pointer del chiamante
    ret                      ; torna all'indirizzo salvato da call
```

<figure>
<img src="fig/c21_stack.svg" alt="">
<figcaption>Figura – Il record di attivazione di una funzione su x86-64 con la convenzione System V: argomenti oltre il sesto e indirizzo di ritorno messi dal chiamante, frame pointer salvato, canary e variabili locali. Lo stack cresce verso il basso, mentre un buffer locale si riempie verso l'alto, cioè verso l'indirizzo di ritorno.</figcaption>
</figure>

Con l'ottimizzazione attiva i compilatori spesso omettono il frame pointer e indirizzano le variabili rispetto a `rsp`, liberando `rbp` come registro generale; molte distribuzioni Linux lo hanno però reintrodotto di recente, perché semplifica la profilazione e l'analisi degli errori.

### Le convenzioni di chiamata

Una **convenzione di chiamata** (*calling convention*) stabilisce come una funzione riceve gli argomenti, dove restituisce il risultato e quali registri deve preservare. È un contratto tra chiamante e chiamato, indispensabile per collegare codice compilato separatamente o scritto in linguaggi diversi, e fa parte dell'**ABI** (*Application Binary Interface*) del sistema. Su x86-64 ne esistono due principali.

| | System V AMD64 (Linux, macOS, BSD) | Microsoft x64 (Windows) |
|---|---|---|
| argomenti interi e puntatori | `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`, poi lo stack | `rcx`, `rdx`, `r8`, `r9`, poi lo stack |
| argomenti in virgola mobile | `xmm0`…`xmm7` | `xmm0`…`xmm3` (posizioni condivise con gli interi) |
| valore restituito | `rax` (e `rdx` per 128 bit), `xmm0` | `rax`, `xmm0` |
| registri da preservare (*callee-saved*) | `rbx`, `rbp`, `r12`…`r15` | `rbx`, `rbp`, `rdi`, `rsi`, `r12`…`r15` |
| particolarità | *red zone*: 128 byte sotto `rsp` utilizzabili senza riservarli | *shadow space*: 32 byte riservati dal chiamante per i primi 4 argomenti |

In entrambe le convenzioni lo stack deve essere allineato a 16 byte al momento della `call`, requisito che causa crash difficili da capire nel codice assembly scritto a mano che chiama funzioni di libreria. Riconoscere la convenzione è il primo passo per analizzare una funzione: nel codice Linux, i valori caricati in `rdi`, `rsi` e `rdx` prima di una `call` sono i primi tre argomenti; nel codice Windows lo sono `rcx`, `rdx` e `r8`.

## Dal C all'assembly

### Che cosa genera il compilatore

Il modo migliore per imparare a leggere l'assembly è osservare che cosa produce il compilatore per codice C noto, con `gcc -S -masm=intel` o con il sito **Compiler Explorer** (godbolt.org), che mostra il risultato di decine di compilatori fianco a fianco. Ecco due funzioni semplici:

```c
long somma(const long *v, long n)
{
    long s = 0;
    for (long i = 0; i < n; i++)
        s += v[i];
    return s;
}

int massimo(int a, int b)
{
    if (a > b)
        return a;
    return b;
}
```

Senza ottimizzazioni (`-O0`), GCC traduce il codice in modo letterale: ogni variabile vive in memoria nel record di attivazione e ogni uso la ricarica.

```nasm
somma:                               ; gcc -O0
    push    rbp
    mov     rbp, rsp
    mov     QWORD PTR [rbp-24], rdi  ; v
    mov     QWORD PTR [rbp-32], rsi  ; n
    mov     QWORD PTR [rbp-16], 0    ; s = 0
    mov     QWORD PTR [rbp-8], 0     ; i = 0
    jmp     .L2
.L3:
    mov     rax, QWORD PTR [rbp-8]   ; rax = i
    lea     rdx, [0+rax*8]           ; rdx = i * 8 (dimensione di un long)
    mov     rax, QWORD PTR [rbp-24]
    add     rax, rdx                 ; rax = &v[i]
    mov     rax, QWORD PTR [rax]     ; rax = v[i]
    add     QWORD PTR [rbp-16], rax  ; s += v[i]
    add     QWORD PTR [rbp-8], 1     ; i++
.L2:
    mov     rax, QWORD PTR [rbp-8]
    cmp     rax, QWORD PTR [rbp-32]  ; i < n ?
    jl      .L3                      ; salto "minore" con segno: long
    mov     rax, QWORD PTR [rbp-16]  ; valore restituito in rax
    pop     rbp
    ret
```

Con l'ottimizzazione (`-O1`) le variabili restano nei registri, l'indice diventa un puntatore che scorre l'array, e il confronto con `n` diventa un confronto con l'indirizzo di fine; `massimo` non contiene più nessun salto, grazie allo spostamento condizionato `cmovge`.

```nasm
somma:                               ; gcc -O1
    test    rsi, rsi                 ; n <= 0 ?
    jle     .L4
    mov     rax, rdi                 ; p = v
    lea     rcx, [rdi+rsi*8]         ; fine = v + n
    mov     edx, 0                   ; s = 0
.L3:
    add     rdx, QWORD PTR [rax]     ; s += *p
    add     rax, 8                   ; p++
    cmp     rax, rcx
    jne     .L3
.L1:
    mov     rax, rdx
    ret
.L4:
    mov     edx, 0
    jmp     .L1

massimo:                             ; gcc -O1
    cmp     edi, esi                 ; a confrontato con b
    mov     eax, esi                 ; risultato = b
    cmovge  eax, edi                 ; se a >= b, risultato = a
    ret
```

Con `-O2` e `-O3` il compilatore può andare oltre, per esempio **vettorizzando** il ciclo con le istruzioni SIMD per sommare due o quattro elementi alla volta, e il codice diventa molto più lungo e meno simile al sorgente. Nell'analisi dei programmi si incontra quasi sempre codice ottimizzato, ed è utile conoscere i suoi schemi ricorrenti: i cicli con il controllo in fondo, i salti condizionati sostituiti da `cmov` e `set`, le moltiplicazioni sostituite da `lea` e scorrimenti, le divisioni per costanti sostituite da moltiplicazioni per un "numero magico", gli `switch` compilati in **tabelle di salto**, gli accessi ai campi delle strutture come spiazzamenti costanti (`[rdi+16]` è il campo che si trova 16 byte dopo l'inizio della struttura).

### La stessa funzione su ARM64

Il confronto con ARM64, compilato con Clang alla stessa ottimizzazione, mostra le caratteristiche di un'architettura RISC: istruzioni tutte lunghe 4 byte, 31 registri generali (`x0`…`x30`, con le metà a 32 bit `w0`…`w30`), un registro che vale sempre zero (`xzr`), argomenti in `x0`…`x7` e risultato in `x0`, accesso alla memoria solo con `ldr` e `str`, e l'indirizzo di ritorno salvato da `bl` nel registro `x30` invece che sullo stack.

```nasm
somma:                               ; clang --target=aarch64 -O1
    cmp     x1, #1                   ; n < 1 ?
    b.lt    .LBB0_4
    mov     x8, xzr                  ; s = 0
.LBB0_2:
    ldr     x9, [x0], #8             ; x9 = *v, poi v += 8 (post-incremento)
    subs    x1, x1, #1               ; n--, aggiornando i flag
    add     x8, x9, x8               ; s += x9
    b.ne    .LBB0_2                  ; ripeti se n != 0
    mov     x0, x8                   ; risultato in x0
    ret                              ; salta all'indirizzo in x30
.LBB0_4:
    mov     x8, xzr
    mov     x0, x8
    ret

massimo:
    cmp     w0, w1
    csel    w0, w0, w1, gt           ; w0 = (a > b) ? a : b
    ret
```

## Chiamate di sistema ed eseguibili

### Parlare con il kernel

Un programma in modalità utente non può accedere direttamente all'hardware: per leggere un file, scrivere sullo schermo o aprire una connessione deve chiedere al kernel con una **chiamata di sistema** (capitolo 2). Su Linux x86-64 il numero della chiamata va in `rax`, gli argomenti in `rdi`, `rsi`, `rdx`, `r10`, `r8` e `r9`, e l'istruzione **`syscall`** passa il controllo al kernel, che restituisce il risultato in `rax` (un valore negativo indica un errore). I numeri sono stabili e documentati: 0 è `read`, 1 `write`, 2 `open`, 59 `execve`, 60 `exit`. Normalmente le chiamate passano per le funzioni della libreria C (`write`, `printf`, `fopen`), ma nulla impedisce di farle direttamente, come nel programma seguente, che non usa alcuna libreria.

```nasm
; ciao.asm - "Ciao, mondo" con le sole chiamate di sistema di Linux x86-64
; assemblare e collegare:  nasm -f elf64 ciao.asm && ld -o ciao ciao.o

section .rodata
    messaggio: db "Ciao, mondo!", 10          ; 10 = carattere di a capo
    lunghezza: equ $ - messaggio              ; calcolata dall'assemblatore

section .text
    global _start                             ; punto di ingresso per il linker

_start:
    mov     eax, 1                            ; numero della chiamata: write
    mov     edi, 1                            ; 1° argomento: descrittore 1 (stdout)
    lea     rsi, [rel messaggio]              ; 2° argomento: indirizzo dei dati
    mov     edx, lunghezza                    ; 3° argomento: numero di byte
    syscall                                   ; entra nel kernel

    mov     eax, 60                           ; numero della chiamata: exit
    xor     edi, edi                          ; codice di uscita 0
    syscall
```

Su Windows il modello è diverso: i numeri delle chiamate di sistema cambiano tra le versioni del sistema e non sono documentati, e i programmi devono passare per le API documentate di `kernel32.dll` e `ntdll.dll`. Alcuni malware e strumenti offensivi invocano comunque direttamente le chiamate di sistema (*direct syscalls*) per aggirare i controlli che gli EDR inseriscono nelle funzioni di `ntdll.dll` (capitolo 35).

### I formati ELF e PE

Un eseguibile non contiene solo codice macchina, ma una struttura che dice al sistema operativo come caricarlo in memoria. Linux e gli altri sistemi Unix usano il formato **ELF** (*Executable and Linkable Format*), Windows il formato **PE** (*Portable Executable*), macOS il formato Mach-O. In tutti i casi il file è diviso in **sezioni** con ruoli precisi: `.text` per il codice (lettura ed esecuzione), `.rodata` per le costanti (sola lettura), `.data` per le variabili globali inizializzate e `.bss` per quelle azzerate (lettura e scrittura), insieme alle tabelle dei simboli e alle informazioni per il collegamento dinamico. Gli strumenti `readelf`, `objdump` e `file` su Linux, e PE-bear o CFF Explorer su Windows, ne mostrano la struttura.

Quando un programma usa una libreria dinamica, gli indirizzi delle funzioni della libreria non sono noti alla compilazione. In ELF la chiamata passa attraverso la **PLT** (*Procedure Linkage Table*), piccoli frammenti di codice che saltano all'indirizzo scritto nella **GOT** (*Global Offset Table*), una tabella compilata dal caricatore dinamico al momento del caricamento o al primo uso. In PE il ruolo della GOT è svolto dalla **IAT** (*Import Address Table*). Queste tabelle di puntatori a funzioni sono un bersaglio classico degli exploit, perché sovrascriverne una voce dirotta tutte le chiamate successive a quella funzione: la protezione **RELRO** completo, vista nel capitolo 13, le rende di sola lettura dopo il caricamento.

<figure>
<img src="fig/c21_plt.svg" alt="">
<figcaption>Figura – Il collegamento dinamico in ELF: il codice chiama <code>puts@plt</code>, un frammento della PLT che salta all'indirizzo contenuto nella voce corrispondente della GOT; il caricatore dinamico vi scrive l'indirizzo reale di <code>puts</code> nella libreria C, caricata a un indirizzo casuale.</figcaption>
</figure>

Il confronto delle dimensioni dice molto sul lavoro nascosto dietro un programma: il "Ciao, mondo" in assembly occupa, una volta privato dei simboli, circa 8 KB (quasi tutti dovuti all'allineamento delle sezioni alle pagine di memoria) ed esegue due chiamate di sistema; la versione in C collegata dinamicamente occupa 14 KB, ma all'avvio il caricatore dinamico esegue una trentina di chiamate di sistema per caricare e preparare la libreria C; la versione collegata staticamente occupa circa 700 KB, perché include la parte della libreria C che le serve.

## Analisi dei programmi e sicurezza

### Gli strumenti

L'analisi di un programma senza sorgente, il **reverse engineering**, combina due approcci. L'**analisi statica** esamina il file senza eseguirlo: `strings` estrae le stringhe leggibili, `objdump -d` e i **disassemblatori** interattivi traducono il codice in assembly, ne ricostruiscono funzioni, salti e riferimenti incrociati, e i **decompilatori** cercano di ricostruire un codice simile al C. Gli strumenti principali sono **Ghidra**, sviluppato dalla NSA e reso open source nel 2019, con un ottimo decompilatore gratuito; **IDA Pro**, lo standard commerciale storico; **Binary Ninja**; **radare2** e la sua interfaccia grafica **Cutter**. L'**analisi dinamica** esegue il programma sotto controllo con un **debugger**, che permette di fermarlo in punti scelti (*breakpoint*), eseguirlo un'istruzione alla volta, esaminare e modificare registri e memoria: **GDB** su Linux, con estensioni come pwndbg e GEF, **x64dbg** e **WinDbg** su Windows. Strumenti come `strace` e `ltrace` mostrano le chiamate di sistema e di libreria di un programma in esecuzione.

### Le protezioni viste dall'assembly

Le mitigazioni descritte nel capitolo 13 sono visibili nel codice generato. Compilando con le opzioni predefinite di Ubuntu una funzione che copia una stringa in un buffer locale si ottiene:

```nasm
controlla:
    sub     rsp, 40
    mov     rsi, rdi
    mov     rax, QWORD PTR fs:40     ; legge il canary dalla memoria del thread
    mov     QWORD PTR [rsp+24], rax  ; e lo mette sopra il buffer
    xor     eax, eax                 ; cancella la copia dal registro
    mov     rdi, rsp                 ; destinazione: il buffer
    mov     edx, 16                  ; FORTIFY: dimensione nota del buffer
    call    __strcpy_chk@PLT         ; strcpy con controllo della dimensione
    cmp     BYTE PTR [rsp], 65       ; buffer[0] == 'A' ?
    sete    al
    mov     rdx, QWORD PTR [rsp+24]  ; rilegge il canary
    sub     rdx, QWORD PTR fs:40     ; è cambiato?
    jne     .L4                      ; sì: lo stack è stato corrotto
    movzx   eax, al
    add     rsp, 40
    ret
.L4:
    call    __stack_chk_fail@PLT     ; termina il programma
```

Si riconoscono lo **stack canary**, letto dal registro di segmento `fs`, che su Linux punta ai dati locali del thread, e verificato prima del `ret`, e **FORTIFY_SOURCE**, che ha sostituito `strcpy` con `__strcpy_chk` passando la dimensione del buffer. Con `-fcf-protection`, predefinito su molte distribuzioni, ogni funzione inizia inoltre con l'istruzione `endbr64`, che sui processori con Intel CET marca le destinazioni ammesse dei salti indiretti.

!!! sicurezza "Shellcode, ROP e la corsa agli armamenti"
    Uno **shellcode** è un piccolo frammento di codice macchina, scritto in assembly, che un exploit inietta in un processo vulnerabile: indipendente dalla posizione in memoria, spesso senza byte nulli (che interromperebbero una copia di stringa), e tipicamente costruito per avviare una shell con la chiamata di sistema `execve`, da cui il nome. Quando lo stack e l'heap sono diventati non eseguibili (NX), gli attaccanti sono passati alla **programmazione orientata al ritorno** (ROP): invece di iniettare codice, concatenano brevi frammenti di istruzioni già presenti nel programma e nelle librerie, ciascuno terminato da un `ret` (*gadget*), scrivendo sullo stack la sequenza dei loro indirizzi. La risposta dei produttori di processori sono meccanismi hardware come lo *shadow stack* di Intel CET, che conserva una seconda copia protetta degli indirizzi di ritorno, e i *pointer authentication codes* di ARM, che firmano crittograficamente i puntatori. Il capitolo 31 riprende queste tecniche dal punto di vista della ricerca di vulnerabilità.

## !Riepilogo

- L'assembly è la forma leggibile delle istruzioni macchina; serve per capire il codice generato, per il codice di sistema e soprattutto per l'analisi dei programmi senza sorgente.
- x86-64 è un'architettura CISC con sedici registri generali a 64 bit, `rip` e i flag ZF, SF, CF e OF; ARM64 e RISC-V sono architetture RISC con istruzioni di lunghezza fissa e accesso alla memoria solo con load e store.
- La sintassi Intel scrive prima la destinazione, la AT&T prima la sorgente; gli indirizzi hanno la forma `[base + indice × scala + spiazzamento]`, e il codice moderno usa l'indirizzamento relativo a `rip`.
- `call` mette sullo stack l'indirizzo di ritorno e `ret` lo riprende; prologo ed epilogo costruiscono e smontano il record di attivazione.
- La convenzione System V passa gli argomenti in `rdi`, `rsi`, `rdx`, `rcx`, `r8`, `r9`; quella di Windows in `rcx`, `rdx`, `r8`, `r9`, con lo *shadow space*; il risultato è in `rax`.
- Il codice ottimizzato tiene le variabili nei registri, trasforma i cicli, sostituisce salti con `cmov` e moltiplicazioni con `lea`; i salti con e senza segno rivelano i tipi del sorgente.
- Le chiamate di sistema di Linux passano il numero in `rax` e usano `syscall`; ELF e PE organizzano gli eseguibili in sezioni, e il collegamento dinamico passa per PLT e GOT (o IAT).
- Disassemblatori, decompilatori e debugger permettono l'analisi statica e dinamica; canary, FORTIFY ed `endbr64` sono visibili nel codice; shellcode e ROP sono le tecniche contro cui le mitigazioni sono nate.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Che differenza c'è tra assemblatore, disassemblatore e decompilatore?</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Confronta CISC e RISC su numero e lunghezza delle istruzioni, accesso alla memoria e numero di registri. A quale famiglia appartengono x86-64, ARM64 e RISC-V?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Dopo <code>mov rax, -1</code> eseguito con <code>rax</code> qualsiasi, quanto vale <code>rax</code> dopo <code>mov eax, 5</code>? E dopo <code>mov al, 5</code>?</p>
<p class="esercizio"><span class="liv">◆</span> <b>4.</b> Traduci in sintassi Intel: <code>movq -16(%rbp), %rax</code> e <code>addl $3, (%rdi,%rcx,4)</code>.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Che cosa calcola <code>lea rax, [rdi+rdi*4]</code> seguita da <code>add rax, rax</code>? Perché il compilatore usa <code>lea</code> invece di <code>imul</code>?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Dopo <code>cmp eax, ebx</code> con <code>eax = -1</code> e <code>ebx = 1</code>, il salto <code>jl</code> viene eseguito? E <code>jb</code>? Perché?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Descrivi che cosa accade allo stack e al registro <code>rip</code> durante <code>call f</code> e il successivo <code>ret</code>.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Una funzione C <code>long f(long a, long b, long c)</code> è chiamata su Linux e su Windows. In quali registri si trovano gli argomenti nei due casi? Che cos'è lo <em>shadow space</em>?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Perché nel codice compilato con <code>-O0</code> ogni variabile viene letta e scritta in memoria, mentre con <code>-O1</code> non accade? Quale delle due versioni è più facile da seguire in un debugger, e perché?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>10.</b> Che cosa fa questa funzione? Scrivi il C equivalente.</p>

```nasm
f:  xor     eax, eax
.L: movzx   edx, BYTE PTR [rdi+rax]
    test    dl, dl
    je      .F
    inc     rax
    jmp     .L
.F: ret
```

<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Perché su Windows i programmi non invocano direttamente le chiamate di sistema, mentre su Linux è possibile? Perché alcuni malware lo fanno comunque?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> A che cosa servono PLT e GOT? Perché la GOT è un bersaglio degli exploit, e quale protezione la difende?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Come si riconosce, guardando solo l'assembly, che una funzione è protetta da uno stack canary? Che cosa accade se il canary è stato modificato?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> Che cos'è la programmazione orientata al ritorno? Perché ha reso inefficace la sola protezione NX, e quali meccanismi hardware la contrastano?</p>

## !Laboratorio di programmazione

I laboratori richiedono un sistema Linux x86-64 (anche in una macchina virtuale o in WSL) con `nasm`, `gcc`, `gdb`, `binutils` e `strace`: su Debian e Ubuntu, `sudo apt install nasm build-essential gdb strace`.

### Un filtro in assembly

<p class="esercizio"><span class="lang">Assembly</span><span class="liv">◆◆</span> Scrivi in NASM, senza libreria C, un programma che legga lo standard input a blocchi di 4 KB e lo scriva sullo standard output convertendo in maiuscolo le lettere ASCII minuscole.</p>

Il programma usa tre chiamate di sistema (`read`, `write`, `exit`), un ciclo esterno sui blocchi e uno interno sui byte. Il controllo dell'intervallo `'a'`…`'z'` usa i salti senza segno `jb` e `ja`, e la conversione sfrutta la distanza costante di 32 tra minuscole e maiuscole nella tabella ASCII (capitolo 1). Le etichette che iniziano con il punto sono locali alla funzione precedente.

```nasm
; maiuscolo.asm - copia lo standard input sullo standard output in maiuscolo
; nasm -f elf64 maiuscolo.asm && ld -o maiuscolo maiuscolo.o

%define SYS_READ  0
%define SYS_WRITE 1
%define SYS_EXIT  60
%define DIM       4096

section .bss
    buffer: resb DIM                    ; 4 KB non inizializzati

section .text
    global _start

_start:
.leggi:
    mov     eax, SYS_READ
    xor     edi, edi                    ; descrittore 0: stdin
    lea     rsi, [rel buffer]
    mov     edx, DIM
    syscall                             ; rax = byte letti, 0 a fine file
    test    rax, rax
    jz      .fine                       ; 0: fine dell'input
    js      .errore                     ; negativo: errore
    mov     rcx, rax                    ; rcx = contatore dei byte
    lea     rsi, [rel buffer]           ; rsi = puntatore al byte corrente
.converti:
    mov     dl, [rsi]
    cmp     dl, 'a'                     ; fuori da 'a'…'z'? (confronti
    jb      .prossimo                   ;  senza segno: jb, ja)
    cmp     dl, 'z'
    ja      .prossimo
    sub     dl, 'a' - 'A'               ; differenza 32 nella tabella ASCII
    mov     [rsi], dl
.prossimo:
    inc     rsi
    dec     rcx
    jnz     .converti

    mov     rdx, rax                    ; scrive quanto ha letto
    mov     eax, SYS_WRITE
    mov     edi, 1                      ; descrittore 1: stdout
    lea     rsi, [rel buffer]
    syscall
    jmp     .leggi

.fine:
    mov     eax, SYS_EXIT
    xor     edi, edi
    syscall
.errore:
    mov     eax, SYS_EXIT
    mov     edi, 1
    syscall
```

Il programma si assembla con NASM in un file oggetto ELF a 64 bit e si collega con `ld` senza alcuna libreria: il punto di ingresso è l'etichetta `_start`, dichiarata `global`, e non la funzione `main`, che esiste solo nei programmi che usano la libreria C. Le prove usano una pipe come input, e `strace` per verificare le chiamate di sistema effettivamente eseguite.

```text
$ nasm -f elf64 maiuscolo.asm && ld -o maiuscolo maiuscolo.o
$ echo "Ciao, mondo! àè 123" | ./maiuscolo
CIAO, MONDO! àè 123
$ echo "Il tempo è denaro" | strace -e trace=read,write,exit ./maiuscolo
read(0, "Il tempo \303\250 denaro\n", 4096) = 19
write(1, "IL TEMPO \303\250 DENARO\n", 19) = 19
read(0, "", 4096)                       = 0
exit(0)                                 = ?
$ seq 1 100000 | ./maiuscolo | wc -c
588895
```

Le lettere accentate restano invariate: in UTF-8 sono rappresentate da due byte maggiori di 127 (`\303\250` è la `è`), fuori dall'intervallo controllato, e trattarle richiederebbe di decodificare l'UTF-8. `strace` mostra esattamente le tre chiamate di sistema previste. Il programma ha un limite che i programmi reali devono gestire: `write` potrebbe scrivere meno byte di quelli richiesti (per esempio su una pipe piena o un socket), e andrebbe ripetuta per la parte restante. Estensioni: gestire le scritture parziali; aggiungere un'opzione che converta in minuscolo leggendo `argv` dallo stack all'avvio; misurare la velocità rispetto a `tr a-z A-Z` su un file di 1 GB.

### Funzioni in assembly chiamate dal C

<p class="esercizio"><span class="lang">Assembly</span><span class="lang">C</span><span class="liv">◆◆</span> Scrivi in assembly due funzioni che rispettino la convenzione System V (il conteggio dei bit a 1 di un intero e il massimo di un array di interi con segno) e verificale dal C confrontandole con implementazioni di riferimento su centomila casi casuali.</p>

Il conteggio dei bit usa il trucco di Brian Kernighan, `x &= x - 1`, che azzera il bit a 1 meno significativo a ogni iterazione, e quindi esegue tanti cicli quanti sono i bit a 1. Il massimo usa `cmovg`, uno spostamento condizionato con segno, mentre il confronto dell'indice usa `jae`, senza segno, perché `n` è un `size_t`. L'ultima riga dichiara che lo stack non deve essere eseguibile: senza di essa il linker renderebbe eseguibile lo stack dell'intero programma, disattivando la protezione NX.

```nasm
; funzioni.asm - funzioni in assembly chiamabili dal C (convenzione System V)

section .text
    global conta_bit                    ; int conta_bit(uint64_t x)
    global trova_max                    ; int64_t trova_max(const int64_t *v,
                                        ;                   size_t n)

; conta i bit a 1 di x (argomento in rdi), risultato in eax
conta_bit:
    xor     eax, eax                    ; contatore = 0
.ciclo:
    test    rdi, rdi
    jz      .fatto                      ; nessun bit rimasto
    lea     rdx, [rdi-1]
    and     rdi, rdx                    ; x &= x - 1: azzera il bit 1 più basso
    inc     eax
    jmp     .ciclo
.fatto:
    ret

; massimo di un array di interi con segno: v in rdi, n in rsi; n deve essere > 0
trova_max:
    mov     rax, [rdi]                  ; massimo provvisorio = v[0]
    mov     ecx, 1                      ; i = 1
.ciclo:
    cmp     rcx, rsi
    jae     .fatto                      ; i >= n (senza segno: size_t)
    mov     rdx, [rdi+rcx*8]            ; rdx = v[i]
    cmp     rdx, rax
    cmovg   rax, rdx                    ; se v[i] > massimo (con segno)
    inc     rcx
    jmp     .ciclo
.fatto:
    ret

section .note.GNU-stack noalloc noexec nowrite progbits  ; stack non eseguibile
```

```c
/* prova.c - confronta le funzioni in assembly con quelle di riferimento in C */
#include <inttypes.h>
#include <stdio.h>
#include <stdlib.h>

int conta_bit(uint64_t x);                         /* in funzioni.asm */
int64_t trova_max(const int64_t *v, size_t n);

static int64_t casuale(void)                       /* 64 bit pseudocasuali */
{
    return (int64_t)(((uint64_t)rand() << 42) ^ ((uint64_t)rand() << 21) ^ rand());
}

int main(void)
{
    srand(2026);
    int errori = 0;
    for (int prova = 0; prova < 100000; prova++) {
        uint64_t x = (uint64_t)casuale();
        if (conta_bit(x) != __builtin_popcountll(x))
            errori++;
        int64_t v[17];
        size_t n = (size_t)(rand() % 17) + 1;
        int64_t atteso = INT64_MIN;
        for (size_t i = 0; i < n; i++) {
            v[i] = casuale();
            if (v[i] > atteso)
                atteso = v[i];
        }
        if (trova_max(v, n) != atteso)
            errori++;
    }
    int64_t esempio[] = {-5, 42, -100, 7};
    printf("conta_bit(0xF0F0) = %d\n", conta_bit(0xF0F0));
    printf("trova_max({-5, 42, -100, 7}) = %" PRId64 "\n", trova_max(esempio, 4));
    printf("200000 confronti con il C: %d errori\n", errori);
    return errori != 0;
}
```

```text
$ nasm -f elf64 funzioni.asm
$ gcc -std=c11 -Wall -Wextra -O2 -o prova prova.c funzioni.o
$ ./prova
conta_bit(0xF0F0) = 8
trova_max({-5, 42, -100, 7}) = 42
200000 confronti con il C: 0 errori
```

Il confronto automatico con un'implementazione di riferimento è il modo giusto di verificare codice assembly, in cui un errore di un solo carattere (`jg` al posto di `ja`, `rax` al posto di `eax`) produce risultati sbagliati solo in alcuni casi. Il processore ha un'istruzione dedicata, `popcnt`, che conta i bit in un ciclo di clock: `__builtin_popcountll` la usa se si compila con `-mpopcnt`. Estensioni: riscrivere `trova_max` con le istruzioni vettoriali AVX2 (`vpmaxsq` richiede AVX-512; con AVX2 si usano confronto e fusione); misurare le prestazioni delle versioni in assembly e in C con `-O2` e `-O3`; scrivere le stesse funzioni per ARM64 e provarle con QEMU.

### Lo stack visto dal debugger

<p class="esercizio"><span class="lang">C</span><span class="lang">GDB</span><span class="liv">◆◆</span> Esegui un piccolo programma C sotto GDB, fermalo dentro una funzione e osserva registri, record di attivazione, indirizzo di ritorno e valore restituito.</p>

```c
#include <stdio.h>

long quadrato(long x)
{
    long r = x * x;
    return r;
}

long somma_quadrati(long a, long b)
{
    return quadrato(a) + quadrato(b);
}

int main(void)
{
    printf("%ld\n", somma_quadrati(3, 4));
    return 0;
}
```

I comandi di GDB si possono scrivere in un file ed eseguire in modalità non interattiva, utile per gli esercizi ripetibili e per l'analisi automatica.

```text
set disassembly-flavor intel
set pagination off
break quadrato
run
bt
info registers rdi rsp rbp rip
x/2gx $rbp
disassemble somma_quadrati
continue
finish
```

```text
$ gcc -O0 -g -o quadrati quadrati.c
$ gdb -q -batch -x sessione.gdb ./quadrati
Breakpoint 1, quadrato (x=3) at quadrati.c:5
#0  quadrato (x=3) at quadrati.c:5
#1  0x0000555555555170 in somma_quadrati (a=3, b=4) at quadrati.c:11
#2  0x000055555555519b in main () at quadrati.c:16
rdi            0x3                 3
rsp            0x7fffffff67e8      0x7fffffff67e8
rbp            0x7fffffff67e8      0x7fffffff67e8
rip            0x555555555141      0x555555555141 <quadrato+8>
0x7fffffff67e8:	0x00007fffffff6810	0x0000555555555170
Dump of assembler code for function somma_quadrati:
   0x0000555555555153 <+0>:	push   rbp
   0x0000555555555154 <+1>:	mov    rbp,rsp
   0x0000555555555157 <+4>:	push   rbx
   0x0000555555555158 <+5>:	sub    rsp,0x10
   0x000055555555515c <+9>:	mov    QWORD PTR [rbp-0x10],rdi
   0x0000555555555160 <+13>:	mov    QWORD PTR [rbp-0x18],rsi
   0x0000555555555164 <+17>:	mov    rax,QWORD PTR [rbp-0x10]
   0x0000555555555168 <+21>:	mov    rdi,rax
   0x000055555555516b <+24>:	call   0x555555555139 <quadrato>
   0x0000555555555170 <+29>:	mov    rbx,rax
   …
Breakpoint 1, quadrato (x=4) at quadrati.c:5
Value returned is $1 = 16
```

L'output conferma la teoria punto per punto. L'argomento `x = 3` è in `rdi`. Agli indirizzi `rbp` e `rbp + 8` si trovano il frame pointer salvato del chiamante e l'indirizzo di ritorno `0x…5170`, che è esattamente l'istruzione successiva alla prima `call quadrato` nel disassemblato di `somma_quadrati`. Il primo risultato viene conservato in `rbx` durante la seconda chiamata, ed è per questo che `somma_quadrati` salva `rbx` all'inizio: è un registro *callee-saved*. `quadrato` non abbassa `rsp` per le proprie variabili locali: essendo una funzione foglia, che non ne chiama altre, usa la *red zone* sotto lo stack. Gli indirizzi iniziano con `0x5555…` perché il programma è PIE e GDB disattiva l'ASLR per rendere ripetibile il debug. Estensioni: ripetere con `-O2` e osservare che fine fanno le variabili; installare l'estensione pwndbg e confrontare la visualizzazione; modificare con `set var` il valore di `x` durante l'esecuzione.

### Un crackme

<p class="esercizio"><span class="lang">C</span><span class="lang">Assembly</span><span class="lang">Python</span><span class="liv">◆◆◆</span> Un programma chiede un codice di licenza. Senza guardarne il sorgente, ricava il codice valido analizzando l'eseguibile, privo di simboli, con <code>strings</code> e <code>objdump</code>, e scrivi uno script Python che lo estragga.</p>

Il sorgente del programma va compilato da un compagno o dal docente, e consegnato solo come eseguibile; lo riportiamo qui per completezza.

```c
/* crackme.c - un controllo di licenza da analizzare senza guardare il sorgente */
#include <stdio.h>
#include <string.h>

/* il codice atteso non compare in chiaro: è memorizzato cifrato con XOR */
static const unsigned char cifrato[] = {
    0x1f, 0x1e, 0x0f, 0x77, 0x68, 0x6a, 0x68, 0x6c, 0x77, 0x08, 0x1f, 0x0e, 0x1f
};

static int verifica(const char *codice)
{
    size_t n = sizeof cifrato;
    if (strlen(codice) != n)
        return 0;
    for (size_t i = 0; i < n; i++)
        if ((unsigned char)(codice[i] ^ 0x5a) != cifrato[i])
            return 0;
    return 1;
}

int main(int argc, char *argv[])
{
    if (argc != 2) {
        puts("uso: crackme CODICE");
        return 2;
    }
    puts(verifica(argv[1]) ? "Licenza valida. Benvenuto!" : "Codice errato.");
    return 0;
}
```

L'analisi segue il metodo di chi esamina un programma sconosciuto: prima le informazioni più economiche (tipo di file, stringhe, librerie usate), poi il disassemblato delle parti interessanti, individuate a partire dai messaggi che il programma stampa, e solo alla fine, se serve, il debugger. Il primo tentativo è cercare il codice tra le stringhe del programma, ma `strings` mostra solo i messaggi: il codice non è memorizzato in chiaro.

```text
$ gcc -O2 -s -o crackme crackme.c          # -s: senza simboli
$ ./crackme prova
Codice errato.
$ strings -n 6 crackme | grep -v -e '^[._]' -e GLIBC -e GCC
/lib64/ld-linux-x86-64.so.2
strlen
libc.so.6
Codice errato.
Licenza valida. Benvenuto!
uso: crackme CODICE
whjhlw
```

Il disassemblato rivela invece il ciclo di verifica: ogni byte dell'input (`[rbx+rax]`) viene combinato con XOR con la costante `0x5a` e confrontato con il byte corrispondente di una tabella che inizia all'indirizzo `0x2048`, per `0xd` = 13 byte; il dump della sezione `.rodata` mostra la tabella.

```text
$ objdump -d -M intel --no-show-raw-insn crackme | grep -B3 -A8 "xor.*0x5a"
    10a5:  lea    rcx,[rip+0xf9c]        # 2048
    10b0:  movzx  edx,BYTE PTR [rbx+rax*1]
    10b4:  xor    edx,0x5a
    10b7:  cmp    dl,BYTE PTR [rcx+rax*1]
    10ba:  jne    10e9
    10bc:  add    rax,0x1
    10c0:  cmp    rax,0xd
    10c4:  jne    10b0
$ objdump -s -j .rodata crackme
 2040 45000000 00000000 1f1e0f77 686a686c  E..........whjhl
 2050 77081f0e 1f                          w....
```

```python
"""decifra.py - recupera il codice del crackme dalle informazioni del disassemblato:
13 byte all'indirizzo 0x2048 di .rodata, confrontati con l'input dopo XOR 0x5a."""
import sys

percorso, indirizzo, lunghezza, chiave = sys.argv[1], 0x2048, 0xd, 0x5a
inizio_rodata, offset_rodata = 0x2000, 0x2000      # da: readelf -S crackme

with open(percorso, "rb") as f:
    f.seek(indirizzo - inizio_rodata + offset_rodata)
    cifrati = f.read(lunghezza)
print("byte cifrati:", cifrati.hex(" "))
print("codice:", bytes(b ^ chiave for b in cifrati).decode())
```

```text
$ python3 decifra.py crackme
byte cifrati: 1f 1e 0f 77 68 6a 68 6c 77 08 1f 0e 1f
codice: EDU-2026-RETE
$ ./crackme EDU-2026-RETE
Licenza valida. Benvenuto!
```

Il laboratorio dimostra un principio già visto nel capitolo 16: un controllo eseguito sul computer dell'utente può sempre essere analizzato e aggirato, e l'offuscamento (qui un semplice XOR) rallenta l'analisi ma non la impedisce. Nella pratica professionale, lo stesso procedimento serve a capire che cosa fa un malware, a estrarne la configurazione cifrata (indirizzi dei server di comando, chiavi) e a scrivere le firme per rilevarlo (capitolo 34). Estensioni: aprire il programma in Ghidra e confrontare il decompilato con il sorgente; invece di ricavare il codice, modificare l'eseguibile in modo che accetti qualsiasi codice, cambiando un solo salto condizionato; rendere il controllo più difficile da analizzare e scambiare il programma con un compagno.

!!! attenzione "Analizzare software altrui"
    Analizzare e modificare programmi di cui non si possiede la licenza per aggirarne le protezioni può violare il diritto d'autore e i contratti di licenza. La normativa europea consente il reverse engineering in casi precisi, come l'interoperabilità e la ricerca di vulnerabilità di buona fede, ma i confini vanno verificati caso per caso (capitolo 38). In laboratorio si lavora su programmi scritti apposta, come questo, e sulle sfide pubblicate per allenarsi, come quelle di crackmes.one e dei CTF.

## !Progetto del capitolo

!!! progetto "Progetto: un piccolo interprete scritto in assembly"
    **Obiettivo.** Realizzare in assembly x86-64, senza libreria C, una calcolatrice a riga di comando che valuti espressioni intere in notazione polacca inversa (per esempio `3 4 + 5 *`), e analizzarne il funzionamento con gli strumenti del capitolo.

    **Requisiti funzionali.**

    1. Lettura dell'espressione da standard input e scrittura del risultato su standard output, solo con le chiamate di sistema.
    2. Conversione da testo a intero con segno a 64 bit e viceversa, con controllo dell'overflow tramite il flag OF.
    3. Una pila di operandi con capacità fissa e controllo di pila vuota e piena; operatori `+`, `-`, `*`, `/`, `%`, con gestione della divisione per zero.
    4. Messaggi d'errore su standard error e codici di uscita distinti per ogni tipo di errore.
    5. Almeno una funzione con la convenzione System V, chiamata anche da un programma C di prova.

    **Requisiti di qualità.** Codice commentato riga per riga nelle parti non ovvie; un `Makefile`; una batteria di almeno trenta casi di prova eseguita da uno script, con confronto con i risultati attesi; un fuzzer (anche lo script Python del capitolo 13 adattato) eseguito per almeno dieci minuti senza crash.

    **Collegamento con la sicurezza.** Una relazione che mostri, con GDB, che cosa accade se si rimuove il controllo sulla pila piena e si inserisce un'espressione con troppi operandi: quali dati vengono sovrascritti, e se l'errore potrebbe essere sfruttato.

    **Valutazione suggerita.** Correttezza (35%), gestione degli errori (25%), qualità e test (20%), relazione (20%).

## !Soluzioni degli esercizi di teoria

1. L'assemblatore traduce l'assembly in codice macchina; il disassemblatore traduce il codice macchina in assembly; il decompilatore cerca di ricostruire codice ad alto livello, simile al C, dal codice macchina, con variabili, condizioni e cicli.
2. CISC: molte istruzioni, di lunghezza variabile, che possono operare direttamente sulla memoria, pochi registri (storicamente). RISC: istruzioni più semplici e di lunghezza fissa, accesso alla memoria solo con load e store, molti registri. x86-64 è CISC; ARM64 e RISC-V sono RISC.
3. Dopo `mov eax, 5`, `rax` vale 5, perché la scrittura a 32 bit azzera i 32 bit alti. Dopo `mov al, 5` (partendo da tutti i bit a 1) vale `0xFFFFFFFFFFFFFF05`: solo il byte basso cambia.
4. `mov rax, QWORD PTR [rbp-16]` e `add DWORD PTR [rdi+rcx*4], 3`.
5. `lea` calcola `rdi + rdi × 4 = 5 × rdi`, e la somma lo raddoppia: il risultato è `10 × rdi`. `lea` calcola l'indirizzo senza accedere alla memoria, ha latenza bassa e non modifica i flag; due istruzioni semplici sono spesso più veloci di una moltiplicazione.
6. `jl` sì: con segno, −1 è minore di 1. `jb` no: senza segno, −1 è `0xFFFFFFFF`, il massimo valore a 32 bit, maggiore di 1. Lo stesso confronto imposta tutti i flag, e sono i salti a interpretarli con o senza segno.
7. `call f` decrementa `rsp` di 8, scrive in quella posizione l'indirizzo dell'istruzione successiva alla `call` e imposta `rip` all'indirizzo di `f`. `ret` legge l'indirizzo in cima allo stack, incrementa `rsp` di 8 e imposta `rip` a quell'indirizzo, riprendendo l'esecuzione del chiamante.
8. Linux: `a` in `rdi`, `b` in `rsi`, `c` in `rdx`. Windows: `a` in `rcx`, `b` in `rdx`, `c` in `r8`. Lo *shadow space* sono 32 byte che il chiamante riserva sullo stack prima della `call`, in cui la funzione chiamata può salvare i quattro argomenti passati nei registri.
9. Senza ottimizzazioni il compilatore traduce ogni istruzione C in modo indipendente, e ogni variabile ha una posizione fissa in memoria, così che il debugger possa sempre mostrarne e modificarne il valore. Con l'ottimizzazione le variabili vivono nei registri, possono essere eliminate o fuse, e l'ordine delle istruzioni cambia: per questo si fa il debug con `-O0` o `-Og`.
10. Conta i byte fino al primo byte nullo, cioè calcola la lunghezza di una stringa C: `size_t f(const char *s) { size_t n = 0; while (s[n] != '\0') n++; return n; }`.
11. Su Windows i numeri delle chiamate di sistema non sono documentati e cambiano tra le versioni; l'interfaccia stabile sono le DLL di sistema (`ntdll.dll`, `kernel32.dll`). Su Linux i numeri sono parte stabile dell'interfaccia del kernel. Alcuni malware chiamano direttamente `syscall` per evitare le funzioni di `ntdll.dll` in cui gli EDR inseriscono i propri controlli.
12. Permettono di chiamare funzioni di librerie dinamiche il cui indirizzo è noto solo al caricamento: il codice chiama la PLT, che salta all'indirizzo scritto nella GOT dal caricatore dinamico. Sovrascrivendo una voce della GOT con un errore di scrittura in memoria, un attaccante dirotta tutte le chiamate successive a quella funzione. RELRO completo (`-Wl,-z,relro,-z,now`) risolve tutti gli indirizzi all'avvio e rende la GOT di sola lettura.
13. All'inizio della funzione un valore viene letto da `fs:40` (su Linux x86-64) e scritto sullo stack sopra le variabili locali; prima del `ret` viene riletto e confrontato con l'originale, e in caso di differenza si chiama `__stack_chk_fail`, che termina il programma con il messaggio *stack smashing detected*.
14. Invece di iniettare codice, l'attaccante scrive sullo stack una sequenza di indirizzi di brevi frammenti di codice già presenti nel programma, ciascuno terminato da `ret`: ogni `ret` salta al frammento successivo, e la combinazione esegue la computazione voluta. NX impedisce di eseguire codice iniettato, ma non di eseguire codice legittimo in un ordine diverso. Lo contrastano lo *shadow stack* di Intel CET e AMD, che verifica gli indirizzi di ritorno con una copia protetta, e i *pointer authentication codes* di ARM, che firmano gli indirizzi; l'ASLR rende inoltre difficile conoscere gli indirizzi dei frammenti.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 20 ore: architetture e registri (3 ore), istruzioni e indirizzamento (4 ore), stack e convenzioni di chiamata (4 ore), dal C all'assembly (3 ore), chiamate di sistema ed eseguibili (2 ore), analisi e sicurezza (4 ore), più il laboratorio.
    - **Leggere prima di scrivere**: per la maggior parte degli studenti l'obiettivo è leggere l'assembly prodotto dai compilatori; Compiler Explorer, con il sorgente C e l'assembly evidenziati con gli stessi colori, è lo strumento didattico migliore.
    - **Un simulatore per iniziare**: per le classi alle prime armi, simulatori didattici di architetture semplici (come il Little Man Computer o i simulatori RISC-V come RARS e Venus) introducono registri, memoria e salti prima di affrontare la complessità di x86-64.
    - **Il debugger come microscopio**: eseguire passo per passo una funzione ricorsiva con GDB, osservando i record di attivazione che si accumulano e si smontano, chiarisce in un'ora concetti che a parole richiedono settimane.
    - **Sfide graduate**: crackmes.one, picoCTF e pwn.college offrono esercizi di reverse engineering e sfruttamento di difficoltà crescente, ideali per gli studenti più motivati e per preparare le competizioni come le CyberChallenge.IT.
    - **Errori comuni**: confondere l'ordine degli operandi tra sintassi Intel e AT&T; dimenticare che scrivere un registro a 32 bit azzera la parte alta; confondere salti con e senza segno; disallineare lo stack prima di chiamare una funzione di libreria.
    - **Verifica**: esercizi 1–9 per lo scritto; 10–14 per l'orale; il crackme del laboratorio, in una variante preparata dal docente, come prova pratica.

## !Letture consigliate

- R. E. Bryant, D. R. O'Hallaron, *Computer Systems: A Programmer's Perspective*, 3ª edizione, Pearson. Il riferimento per capire il rapporto tra C, assembly x86-64 e sistema.
- J. Duntemann, *x64 Assembly Language Step-by-Step*, 4ª edizione, Wiley. Un'introduzione completa con NASM su Linux.
- D. Andriesse, *Practical Binary Analysis*, No Starch Press. Formati ELF, disassemblaggio e strumenti di analisi.
- M. Sikorski, A. Honig, *Practical Malware Analysis*, No Starch Press. Il classico sull'analisi dei malware per Windows.
- I manuali dei produttori: *Intel 64 and IA-32 Architectures Software Developer's Manual* e *Arm Architecture Reference Manual*, e il documento *System V Application Binary Interface, AMD64 Architecture Processor Supplement*.

