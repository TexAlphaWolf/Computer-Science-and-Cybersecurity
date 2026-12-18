<p class="lead">Un computer senza sistema operativo è una macchina potente ma inutilizzabile: ogni programma dovrebbe sapere come parlare con il disco, la scheda di rete e lo schermo, e nessun programma sarebbe protetto dagli altri. Il sistema operativo è lo strato di software che trasforma l'hardware in una piattaforma comoda, condivisa e sicura. In questo capitolo vediamo come gestisce processi, memoria, file e dispositivi, e perché è il primo bersaglio di chi attacca un sistema.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - descrivere i compiti di un sistema operativo e le principali architetture del kernel;
    - spiegare che cos'è un processo, come nasce, come cambia stato e come comunica con gli altri;
    - riconoscere race condition e deadlock e usare mutex, semafori e variabili condizione per evitarli;
    - calcolare i tempi di attesa con i principali algoritmi di scheduling;
    - spiegare paginazione, memoria virtuale e algoritmi di sostituzione delle pagine;
    - descrivere la struttura di un file system e i meccanismi di protezione del sistema;
    - collegare questi meccanismi ai principali attacchi e difese a livello di sistema operativo.

## Che cos'è un sistema operativo

### Due punti di vista

Un sistema operativo (SO) si può descrivere in due modi complementari.

Dal punto di vista dell'utente e dei programmi è una **macchina estesa**: offre astrazioni comode al posto dell'hardware grezzo. Un programma non scrive settori su un disco, ma apre un *file*; non programma il controller di rete, ma apre un *socket*; non gestisce la memoria fisica, ma riceve uno *spazio di indirizzamento* tutto suo.

Dal punto di vista della macchina è un **gestore di risorse**: CPU, memoria, dischi e periferiche sono condivisi tra molti programmi e utenti, e il sistema operativo decide chi usa cosa, quando e per quanto tempo, impedendo che un programma danneggi gli altri.

<figure>
<img src="fig/c02_strati.svg" alt="">
<figcaption>Figura – Il sistema operativo come strato tra le applicazioni e l'hardware. Le applicazioni accedono ai servizi del kernel solo attraverso le chiamate di sistema.</figcaption>
</figure>

Il cuore del sistema operativo è il **kernel** (nucleo), il software che gira con i massimi privilegi e controlla direttamente l'hardware. Attorno al kernel ci sono librerie di sistema, servizi (demoni in Unix, servizi in Windows), shell e interfacce grafiche: tutti programmi normali che usano i servizi del kernel.

### Breve storia

L'evoluzione dei sistemi operativi segue quella dell'hardware e degli usi:

- **anni Cinquanta – sistemi batch**: i lavori (*job*) venivano raccolti su schede perforate ed eseguiti uno dopo l'altro; il "sistema operativo" era poco più di un caricatore automatico;
- **anni Sessanta – multiprogrammazione e time-sharing**: più programmi in memoria contemporaneamente; mentre uno attende l'I/O, la CPU ne esegue un altro. Il *time-sharing* permette a molti utenti di usare la stessa macchina da terminali diversi, ciascuno con l'illusione di averla tutta per sé. MULTICS (1965) introduce molte idee moderne, tra cui la sicurezza ad anelli;
- **1969 – Unix**: Ken Thompson e Dennis Ritchie ai Bell Labs creano un sistema semplice e portabile, riscritto in C nel 1973. La sua filosofia (programmi piccoli che fanno una cosa sola e si combinano con le pipe, "tutto è un file") influenza tutto ciò che verrà dopo;
- **anni Ottanta – personal computer**: MS-DOS, poi Mac OS con interfaccia grafica e Windows;
- **1991 – Linux**: Linus Torvalds pubblica un kernel libero compatibile con Unix, che con gli strumenti GNU diventa un sistema completo. Oggi gira sulla grande maggioranza dei server, su tutti i supercomputer più potenti, sui dispositivi Android e su innumerevoli sistemi embedded;
- **1993 – Windows NT**: Microsoft progetta un nuovo kernel con protezione della memoria e sicurezza integrata, da cui derivano tutte le versioni moderne di Windows;
- **anni Duemila – mobile e cloud**: iOS e Android portano i sistemi operativi negli smartphone, con modelli di sicurezza basati su sandbox e permessi; la virtualizzazione e i container portano i sistemi operativi nel cloud.

### Tipi di sistemi operativi

| Tipo | Obiettivo principale | Esempi |
|---|---|---|
| Desktop | interattività, compatibilità | Windows, macOS, distribuzioni Linux |
| Server | throughput, affidabilità, sicurezza | Linux (RHEL, Ubuntu Server), Windows Server |
| Mobile | consumo energetico, sicurezza delle app | Android, iOS |
| Real-time (RTOS) | rispetto delle scadenze temporali | VxWorks, QNX, FreeRTOS, INTEGRITY |
| Embedded | risorse minime, affidabilità | Linux embedded, Zephyr, firmware dedicati |
| Distribuiti e cloud | gestione di molte macchine come una sola | Kubernetes (come "sistema operativo del data center") |

I sistemi **real-time** meritano una nota: non sono necessariamente veloci, ma **prevedibili**. In un sistema *hard real-time* (controllo di volo, freni di un'auto, controllo di un missile) mancare una scadenza equivale a un guasto; in un sistema *soft real-time* (streaming video) causa solo un peggioramento della qualità. Ne riparleremo nel capitolo sui sistemi critici.

## L'architettura del kernel

### Modalità utente e modalità kernel

Il processore offre almeno due livelli di privilegio. In **modalità kernel** (ring 0 su x86) il codice può eseguire qualsiasi istruzione e accedere a tutta la memoria e ai dispositivi. In **modalità utente** (ring 3) le istruzioni privilegiate (ad esempio quelle che disattivano gli interrupt o modificano le tabelle delle pagine) sono vietate: se un programma ci prova, la CPU genera un'eccezione e il kernel interviene.

Questa separazione è il fondamento della protezione: un programma difettoso o malevolo in modalità utente non può, da solo, prendere il controllo della macchina o leggere la memoria degli altri programmi. Gran parte degli attacchi ai sistemi operativi cerca proprio di passare da modalità utente a modalità kernel (*privilege escalation*).

### Le chiamate di sistema

Le applicazioni chiedono i servizi del kernel tramite le **chiamate di sistema** (*system call*). Il meccanismo, su Linux x86-64, è questo:

1. il programma (di solito tramite una funzione della libreria C, come `write`) mette il numero della chiamata in un registro (RAX) e gli argomenti in altri registri;
2. esegue l'istruzione `syscall`, che passa la CPU in modalità kernel e salta a un punto di ingresso fisso definito dal kernel;
3. il kernel verifica gli argomenti, esegue il servizio e mette il risultato in RAX;
4. l'istruzione `sysret` riporta la CPU in modalità utente, subito dopo la chiamata.

<figure>
<img src="fig/c02_syscall.svg" alt="">
<figcaption>Figura – Il percorso di una chiamata di sistema: dalla libreria C al kernel e ritorno.</figcaption>
</figure>

Linux offre circa 350–450 chiamate di sistema, a seconda dell'architettura. Le più importanti si raggruppano per area:

| Area | Esempi in Linux | Equivalenti in Windows (API Win32) |
|---|---|---|
| Processi | `fork`, `execve`, `exit`, `wait4`, `kill` | `CreateProcess`, `ExitProcess`, `WaitForSingleObject` |
| File | `open`, `read`, `write`, `close`, `lseek`, `stat` | `CreateFile`, `ReadFile`, `WriteFile`, `CloseHandle` |
| Memoria | `mmap`, `munmap`, `brk`, `mprotect` | `VirtualAlloc`, `VirtualProtect` |
| Rete | `socket`, `bind`, `connect`, `accept`, `sendto` | Winsock: `socket`, `connect`, `send` |
| Informazioni | `getpid`, `uname`, `clock_gettime` | `GetCurrentProcessId`, `GetSystemTime` |

Il comando `strace` mostra tutte le chiamate di sistema eseguite da un programma, ed è uno strumento prezioso sia per il debug sia per l'analisi di software sospetto:

```bash
$ strace -e trace=openat,read,write cat /etc/hostname
openat(AT_FDCWD, "/etc/hostname", O_RDONLY) = 3
read(3, "server01\n", 131072)            = 9
write(1, "server01\n", 9)                = 9
read(3, "", 131072)                      = 0
```

!!! sicurezza "Collegamento con la sicurezza"
    Le chiamate di sistema sono il confine tra il programma e il kernel, quindi sono il punto ideale per controllarlo. **seccomp** su Linux permette a un processo di limitare le chiamate che potrà usare (Docker, Chrome e molti servizi lo usano); gli EDR registrano le chiamate sensibili per rilevare comportamenti sospetti. Ogni chiamata è anche superficie d'attacco: un bug nel codice del kernel che gestisce un argomento può essere sfruttato per eseguire codice con i massimi privilegi.

### Kernel monolitici, microkernel e ibridi

Le scelte di progetto più importanti riguardano che cosa mettere dentro il kernel:

- **kernel monolitico**: tutti i servizi (scheduler, memoria, file system, driver, rete) girano in modalità kernel nello stesso spazio di indirizzi. Le chiamate tra componenti sono semplici chiamate di funzione, quindi è molto efficiente. Lo svantaggio è che un bug in un driver può compromettere l'intero sistema. Linux è monolitico, ma **modulare**: driver e file system si caricano e scaricano a runtime come moduli (`lsmod`, `modprobe`);
- **microkernel**: nel kernel restano solo i meccanismi essenziali (gestione minima della memoria, scheduling, comunicazione tra processi). Driver, file system e rete sono processi in modalità utente che comunicano con messaggi. Un guasto in un driver non fa cadere il sistema e il codice privilegiato è piccolo e verificabile. Il costo è un overhead dovuto ai messaggi. Esempi: QNX (molto usato in automotive e industria), MINIX 3, seL4, la cui correttezza è stata dimostrata matematicamente;
- **kernel ibrido**: compromesso tra i due, con una struttura a microkernel ma molti servizi nello spazio kernel per efficienza. Windows NT e il kernel XNU di macOS sono spesso classificati così.

Esistono anche approcci più radicali. Gli **exokernel** e gli **unikernel** riducono ancora di più il ruolo del kernel: nel primo caso le applicazioni gestiscono direttamente le risorse con librerie specializzate, nel secondo l'applicazione e un kernel minimo vengono compilati insieme in un'unica immagine, adatta a girare in una macchina virtuale. Sono soluzioni di nicchia, ma mostrano che la linea tra "sistema operativo" e "applicazione" è una scelta di progetto, non una legge di natura.

Per chi si occupa di sicurezza la domanda pratica è sempre la stessa: **quanto codice gira con i massimi privilegi?** Questo insieme di codice, chiamato *Trusted Computing Base* (TCB), è ciò di cui bisogna fidarsi ciecamente; più è piccolo, più è facile da controllare.

<figure>
<img src="fig/c02_kernel.svg" alt="">
<figcaption>Figura – Kernel monolitico e microkernel: dove si trovano driver e servizi.</figcaption>
</figure>

!!! storia "Il dibattito Tanenbaum–Torvalds"
    Nel 1992, su un newsgroup, Andrew Tanenbaum, autore di MINIX, scrisse che Linux era "obsoleto" perché monolitico. Torvalds rispose difendendo la semplicità e le prestazioni del suo progetto. Il dibattito, ancora oggi citato nei corsi, mostra bene che le scelte architetturali sono compromessi: Linux ha dominato i server, ma nei sistemi critici e certificati i microkernel restano molto apprezzati proprio per l'isolamento e la verificabilità.

## I processi

### Programma e processo

Un **programma** è un file statico: istruzioni e dati su disco. Un **processo** è un programma in esecuzione, con il proprio stato: valori dei registri, program counter, memoria, file aperti. Lo stesso programma può dare origine a molti processi contemporanei: aprendo tre finestre del browser si possono avere tre processi dello stesso eseguibile.

Lo spazio di indirizzamento di un processo è diviso in aree:

- **testo** (codice), in sola lettura ed eseguibile;
- **dati**, con le variabili globali inizializzate, e **BSS**, con quelle non inizializzate (azzerate);
- **heap**, la memoria allocata dinamicamente, che cresce verso l'alto;
- **stack**, con le variabili locali e i frame delle chiamate, che cresce verso il basso;
- aree per le **librerie condivise** e per i file mappati in memoria.

<figure>
<img src="fig/c02_spazio.svg" alt="">
<figcaption>Figura – Lo spazio di indirizzamento di un processo su Linux. Con l'ASLR le posizioni di stack, heap e librerie cambiano a ogni esecuzione.</figcaption>
</figure>

Su Linux la mappa reale si legge in `/proc/<pid>/maps`, che mostra ogni area con indirizzi e permessi (r, w, x):

```text
55d0c2a00000-55d0c2a02000 r-xp  /usr/bin/cat        ← codice
55d0c2c01000-55d0c2c02000 rw-p  /usr/bin/cat        ← dati
55d0c3e5f000-55d0c3e80000 rw-p  [heap]
7f3a1c000000-7f3a1c1c5000 r-xp  /usr/lib/libc.so.6  ← libreria condivisa
7ffd5b8e1000-7ffd5b902000 rw-p  [stack]
```

### Il descrittore di processo

Per ogni processo il kernel mantiene una struttura dati, il **Process Control Block** (PCB; in Linux `task_struct`), che contiene:

- l'identificativo (PID) e quello del processo padre (PPID);
- lo stato e le informazioni di scheduling (priorità, tempo di CPU usato);
- i registri salvati quando il processo non è in esecuzione;
- i puntatori alle tabelle delle pagine;
- la tabella dei file aperti, la directory corrente, i limiti di risorse;
- le credenziali: utente e gruppo (UID, GID), capability, contesto di sicurezza.

### Gli stati di un processo

Durante la sua vita un processo attraversa alcuni stati:

- **nuovo**: in fase di creazione;
- **pronto** (*ready*): potrebbe essere eseguito e attende solo che lo scheduler gli assegni la CPU;
- **in esecuzione** (*running*): le sue istruzioni sono eseguite su una CPU;
- **in attesa** (*waiting* o *blocked*): attende un evento, ad esempio il completamento di una lettura da disco o l'arrivo di un pacchetto;
- **terminato**: ha finito, ma il PCB resta finché il padre non ne raccoglie lo stato di uscita.

<figure>
<img src="fig/c02_stati.svg" alt="">
<figcaption>Figura – Il diagramma degli stati di un processo e le transizioni tra essi.</figcaption>
</figure>

Il passaggio della CPU da un processo all'altro si chiama **cambio di contesto** (*context switch*): il kernel salva i registri del processo uscente nel suo PCB, carica quelli del processo entrante e cambia la mappa della memoria. Richiede qualche microsecondo, ma soprattutto "raffredda" le cache e la TLB, perché il nuovo processo usa dati diversi.

### Creare processi: fork ed exec

Nei sistemi Unix un processo nasce sempre da un altro con due chiamate distinte:

- `fork()` crea una copia quasi identica del processo chiamante. Restituisce 0 nel figlio e il PID del figlio nel padre; grazie al *copy-on-write* la memoria non viene davvero copiata finché uno dei due non la modifica;
- `exec()` (in varie forme, come `execve`) sostituisce il programma del processo corrente con un altro eseguibile, mantenendo PID e file aperti.

È così che una shell esegue un comando: fa `fork`, il figlio fa `exec` del comando, il padre attende con `wait`.

```c
#include <stdio.h>
#include <stdlib.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    pid_t pid = fork();
    if (pid < 0) { perror("fork"); return 1; }
    if (pid == 0) {                                   /* figlio */
        execlp("ls", "ls", "-l", "/tmp", (char *)NULL);
        /* si arriva qui solo se exec fallisce */
        perror("execlp");
        _exit(127);
    }
    int stato;                                        /* padre */
    waitpid(pid, &stato, 0);
    if (WIFEXITED(stato))
        printf("il figlio %d è terminato con codice %d\n", pid, WEXITSTATUS(stato));
    return 0;
}
```

Windows usa invece una sola chiamata, `CreateProcess`, che crea il processo e carica l'eseguibile in un solo passo.

I processi formano un **albero**: su Linux la radice è `systemd` (PID 1), che adotta anche i processi rimasti orfani. Un processo terminato il cui stato non è stato ancora raccolto dal padre resta come **zombie** (stato Z in `ps`): non usa risorse se non una voce nella tabella dei processi, ma un padre che non chiama mai `wait` può accumularne molti.

!!! sicurezza "Alberi di processi e rilevamento"
    L'albero dei processi è una delle informazioni più utili per chi difende. Un documento Word che avvia `powershell.exe`, o un server web che avvia `/bin/sh`, sono relazioni padre-figlio quasi sempre malevole: indicano un attacco tramite macro o una web shell. Gli EDR e Sysmon (evento 1, con il processo padre) permettono di scrivere regole proprio su queste relazioni.

### Comunicazione tra processi

Poiché ogni processo ha la propria memoria, per collaborare i processi devono usare meccanismi offerti dal kernel (IPC, *Inter-Process Communication*):

| Meccanismo | Caratteristiche | Uso tipico |
|---|---|---|
| Pipe anonima | unidirezionale, tra processi parenti | `ls | grep txt` nella shell |
| Named pipe (FIFO) | come la pipe, ma con un nome nel file system | comunicazione tra processi indipendenti |
| Socket | bidirezionale, locale (Unix domain) o di rete | server web, database, D-Bus |
| Memoria condivisa | la più veloce, richiede sincronizzazione | elaborazione audio e video, database |
| Code di messaggi | messaggi con tipo e priorità | sistemi industriali, POSIX mqueue |
| Segnali | notifiche asincrone semplici | terminazione, ricarica della configurazione |

I **segnali** sono notifiche che il kernel consegna a un processo: SIGINT (Ctrl+C), SIGTERM (richiesta di terminare), SIGKILL (terminazione forzata, non intercettabile), SIGHUP (spesso usato per ricaricare la configurazione), SIGSEGV (accesso a memoria non valido), SIGCHLD (un figlio è terminato). Un processo può installare una funzione che gestisce la maggior parte dei segnali.

## Thread e concorrenza

### Perché i thread

Un processo può contenere più **thread**, flussi di esecuzione indipendenti che condividono lo stesso spazio di indirizzamento, gli stessi file aperti e le stesse risorse, ma hanno ciascuno il proprio program counter, i propri registri e il proprio stack.

I thread servono a:

- sfruttare più core per un calcolo parallelo;
- mantenere reattiva un'applicazione (un thread gestisce l'interfaccia mentre un altro scarica un file);
- gestire molte richieste contemporanee in un server.

Creare e cambiare thread costa meno che fare lo stesso con i processi, e la comunicazione è immediata perché la memoria è condivisa. Ma proprio la memoria condivisa introduce il problema più insidioso della programmazione concorrente.

### Le race condition

Una **race condition** si verifica quando il risultato di un calcolo dipende dall'ordine, imprevedibile, con cui più thread accedono a dati condivisi. L'esempio classico è l'incremento di un contatore: l'istruzione `contatore++` sembra atomica, ma la CPU la esegue in tre passi (leggi, somma, scrivi).

<figure>
<img src="fig/c02_race.svg" alt="">
<figcaption>Figura – Una race condition: due thread incrementano lo stesso contatore, ma uno dei due incrementi va perso.</figcaption>
</figure>

Il frammento di codice che accede ai dati condivisi si chiama **sezione critica**. Una soluzione corretta al problema della sezione critica deve garantire:

1. **mutua esclusione**: al massimo un thread alla volta nella sezione critica;
2. **progresso**: se nessuno è nella sezione critica, chi vuole entrare non deve aspettare all'infinito per colpa di chi non è interessato;
3. **attesa limitata**: nessun thread deve aspettare indefinitamente il proprio turno (niente *starvation*).

### Gli strumenti di sincronizzazione

**Istruzioni atomiche.** L'hardware offre istruzioni che leggono e modificano una cella di memoria in un'unica operazione indivisibile, come *test-and-set* e *compare-and-swap* (CAS). Sono la base di tutti gli altri meccanismi e delle strutture dati *lock-free*.

**Mutex (lock).** Un mutex ha due operazioni: `lock` (acquisisce il lucchetto, attendendo se è già preso) e `unlock` (lo rilascia). Solo chi ha acquisito il mutex può rilasciarlo. Un mutex implementato con attesa attiva (il thread ripete il controllo in un ciclo) si chiama **spinlock**: è efficiente solo se l'attesa è brevissima, come dentro il kernel su sistemi multicore.

**Semafori.** Introdotti da Edsger Dijkstra nel 1965, sono contatori interi con due operazioni atomiche:

- `wait` (o P): decrementa il contatore; se diventa negativo, il thread si blocca;
- `signal` (o V): incrementa il contatore e, se ci sono thread bloccati, ne sveglia uno.

Un semaforo inizializzato a 1 si comporta come un mutex; inizializzato a N permette a N thread contemporaneamente di usare una risorsa (ad esempio un pool di connessioni al database).

**Variabili condizione e monitor.** Una variabile condizione permette a un thread di attendere che una condizione diventi vera, rilasciando nel frattempo il mutex. Un **monitor** combina dati, mutex e variabili condizione in un unico costrutto: è il modello di `synchronized`, `wait` e `notify` in Java.

### Problemi classici

Tre problemi, studiati in tutti i corsi, riassumono le difficoltà della concorrenza.

**Produttore-consumatore.** Uno o più produttori inseriscono elementi in un buffer di dimensione limitata, uno o più consumatori li prelevano. Servono tre strumenti: un semaforo che conta i posti liberi, uno che conta gli elementi presenti e un mutex che protegge il buffer. È lo schema delle code di lavoro, dei buffer audio e delle pipe.

**Lettori-scrittori.** Molti lettori possono accedere insieme a un dato, ma uno scrittore ha bisogno di accesso esclusivo. Il rischio è che un flusso continuo di lettori impedisca per sempre agli scrittori di entrare (*starvation*). Si usano i *read-write lock*.

**I filosofi a cena.** Cinque filosofi siedono attorno a un tavolo rotondo, con una forchetta tra ogni coppia di piatti. Per mangiare un filosofo ha bisogno di entrambe le forchette vicine. Se tutti prendono contemporaneamente la forchetta a sinistra, nessuno potrà mai prendere quella a destra: è un **deadlock**.

<figure>
<img src="fig/c02_filosofi.svg" alt="">
<figcaption>Figura – Il problema dei filosofi a cena: se ognuno prende la forchetta alla propria sinistra, tutti restano bloccati.</figcaption>
</figure>

Le soluzioni classiche sono numerare le forchette e farle prendere sempre in ordine crescente (rompendo l'attesa circolare), oppure permettere a un massimo di quattro filosofi di sedersi insieme. Una terza soluzione è far prendere a ogni filosofo entrambe le forchette in modo atomico, solo quando sono tutte e due libere (per esempio con un monitor che controlla lo stato dei vicini). Il problema sembra un gioco, ma descrive situazioni reali: transazioni di database che bloccano righe diverse, thread che acquisiscono più lock, processi che chiedono più dispositivi. Nel laboratorio di fine capitolo lo si simula in Python e si vede il deadlock comparire davvero.

## Il deadlock

### Le quattro condizioni

Un **deadlock** (stallo) è una situazione in cui un insieme di processi è bloccato perché ognuno attende una risorsa posseduta da un altro dell'insieme. Edward Coffman ha mostrato nel 1971 che un deadlock può verificarsi solo se valgono contemporaneamente quattro condizioni:

1. **mutua esclusione**: almeno una risorsa non è condivisibile;
2. **possesso e attesa** (*hold and wait*): un processo trattiene risorse mentre ne attende altre;
3. **assenza di prelazione**: le risorse non possono essere tolte a forza a chi le possiede;
4. **attesa circolare**: esiste un ciclo di processi, ognuno in attesa di una risorsa del successivo.

La situazione si visualizza con il **grafo di allocazione delle risorse**: un arco da un processo a una risorsa indica una richiesta, un arco da una risorsa a un processo indica un'assegnazione. Se ogni risorsa ha una sola istanza, un ciclo nel grafo significa deadlock.

<figure>
<img src="fig/c02_rag.svg" alt="">
<figcaption>Figura – Grafo di allocazione delle risorse con un ciclo: P1 possiede R1 e attende R2, P2 possiede R2 e attende R1.</figcaption>
</figure>

### Come affrontarlo

Ci sono quattro strategie:

- **prevenzione**: si rende impossibile una delle quattro condizioni. La più pratica è eliminare l'attesa circolare imponendo un **ordine globale di acquisizione** dei lock: se tutti acquisiscono sempre prima il lock A e poi il lock B, nessun ciclo può formarsi;
- **evitamento**: prima di concedere una risorsa il sistema verifica che lo stato resti "sicuro". L'algoritmo più noto è l'**algoritmo del banchiere** di Dijkstra, che richiede però di conoscere in anticipo il fabbisogno massimo di ogni processo;
- **rilevamento e ripristino**: si lasciano accadere i deadlock, li si rileva cercando cicli nel grafo e si termina o si fa ripartire uno dei processi coinvolti. È ciò che fanno molti database: se due transazioni si bloccano a vicenda, una viene annullata;
- **ignorare il problema** ("algoritmo dello struzzo"): è la scelta di Unix e Windows per la maggior parte delle risorse, perché i deadlock sono rari e le contromisure costose. La responsabilità passa al programmatore.

!!! esempio "L'algoritmo del banchiere"
    Tre processi condividono 10 unità di una risorsa. Lo stato attuale è:

    | Processo | Assegnate | Massimo | Ancora necessarie |
    |---|---|---|---|
    | P1 | 3 | 9 | 6 |
    | P2 | 2 | 4 | 2 |
    | P3 | 2 | 7 | 5 |

    Le unità libere sono 10 − 7 = 3. P2 ne richiede ancora 2 ≤ 3: può terminare e restituire le sue 4, portando le libere a 5. Ora P3 (5 ≤ 5) può terminare: libere 7. Infine P1 (6 ≤ 7). Esiste una sequenza sicura ⟨P2, P3, P1⟩, quindi lo stato è **sicuro**.

    Se invece P1 chiedesse ora 1 unità e gliela concedessimo, resterebbero 2 libere: P2 potrebbe ancora finire (libere 4), ma poi né P1 (che avrebbe ancora bisogno di 5 unità) né P3 (5) potrebbero completare. Lo stato sarebbe **non sicuro** e il banchiere rifiuterebbe la richiesta.

### Livelock e starvation

Due problemi simili ma distinti:

- nel **livelock** i processi non sono bloccati, ma continuano a cambiare stato reagendo l'uno all'altro senza fare progressi, come due persone che in un corridoio si spostano contemporaneamente dallo stesso lato;
- nella **starvation** un processo resta in attesa indefinitamente, perché altri ottengono sempre la risorsa prima di lui; si risolve con code eque o con l'*aging* (la priorità cresce con l'attesa).

!!! storia "L'inversione di priorità su Marte"
    Nel 1997 la sonda Mars Pathfinder iniziò a riavviarsi ripetutamente dopo l'atterraggio. La causa era un'**inversione di priorità**: un task a bassa priorità teneva un mutex richiesto da un task ad alta priorità, mentre un task a priorità media, che non usava il mutex, continuava a sottrarre la CPU al primo. Il task critico non riusciva mai a completare e il watchdog riavviava il sistema. Il problema fu corretto da Terra attivando la **priority inheritance** nel sistema operativo VxWorks: chi tiene un mutex eredita temporaneamente la priorità più alta tra quelle dei processi che lo attendono.

## Lo scheduling della CPU

### Obiettivi e criteri

Lo **scheduler** decide quale processo (o thread) pronto eseguire e per quanto tempo. La scelta dipende dagli obiettivi del sistema, che spesso sono in conflitto:

- **utilizzo della CPU**: tenerla occupata il più possibile;
- **throughput**: numero di processi completati per unità di tempo;
- **tempo di completamento** (*turnaround*): dall'arrivo alla fine di un processo;
- **tempo di attesa**: tempo passato nella coda dei pronti;
- **tempo di risposta**: dall'arrivo alla prima risposta, cruciale nei sistemi interattivi;
- **equità**: nessun processo deve essere trascurato;
- **rispetto delle scadenze**, nei sistemi real-time.

I processi tendono ad alternare raffiche di calcolo (*CPU burst*) e attese di I/O. Un editor di testo è **I/O-bound** (brevi raffiche, lunghe attese), un programma che comprime video è **CPU-bound**. Un buon scheduler favorisce i processi I/O-bound, che rilasciano subito la CPU e mantengono reattivo il sistema.

Lo scheduling può essere **senza prelazione** (*non-preemptive*), in cui un processo tiene la CPU finché non si blocca o termina, oppure **con prelazione** (*preemptive*), in cui il sistema può togliergli la CPU, ad esempio allo scadere di un quanto di tempo segnalato dal timer. Tutti i sistemi operativi moderni sono preemptive.

### Gli algoritmi classici

Per confrontare gli algoritmi useremo lo stesso insieme di quattro processi:

| Processo | Arrivo | Durata (burst) |
|---|---|---|
| P1 | 0 | 8 |
| P2 | 1 | 4 |
| P3 | 2 | 9 |
| P4 | 3 | 5 |

**FCFS** (*First Come, First Served*): la CPU va ai processi in ordine di arrivo. È semplice ed equo nell'ordine, ma soffre dell'**effetto convoglio**: un processo lungo all'inizio fa aspettare tutti quelli brevi.

**SJF** (*Shortest Job First*): tra i processi pronti si sceglie quello con la raffica più breve. Minimizza il tempo medio di attesa, ma richiede di conoscere o stimare la durata (di solito con una media esponenziale delle raffiche passate) e può affamare i processi lunghi. La versione con prelazione si chiama **SRTF** (*Shortest Remaining Time First*): se arriva un processo più breve del tempo residuo di quello in esecuzione, gli prende la CPU.

**Round Robin** (RR): ogni processo riceve a turno un **quanto di tempo** fisso; allo scadere torna in fondo alla coda. È l'algoritmo di base dei sistemi interattivi. Con un quanto troppo grande diventa FCFS; troppo piccolo, il sistema passa più tempo nei cambi di contesto che nel lavoro utile. Valori tipici vanno da 1 a 100 ms.

<figure>
<img src="fig/c02_gantt.svg" alt="">
<figcaption>Figura – Diagrammi di Gantt dello stesso carico con quattro algoritmi di scheduling (quanto di 4 per il Round Robin).</figcaption>
</figure>

Il tempo di attesa di un processo è il tempo di completamento meno l'arrivo meno la durata. Per il nostro esempio:

| Algoritmo | P1 | P2 | P3 | P4 | Attesa media |
|---|---|---|---|---|---|
| FCFS | 0 | 7 | 10 | 18 | 8,75 |
| SJF (senza prelazione) | 0 | 7 | 15 | 9 | 7,75 |
| SRTF (con prelazione) | 9 | 0 | 15 | 2 | 6,50 |
| Round Robin (q = 4) | 12 | 3 | 15 | 17 | 11,75 |

SRTF ottiene l'attesa media più bassa, come previsto dalla teoria; Round Robin ha l'attesa media più alta, ma il **tempo di risposta** migliore: ogni processo inizia entro pochi istanti dal suo arrivo, e questo conta di più per un utente davanti allo schermo.

**Scheduling a priorità.** Ogni processo ha una priorità e la CPU va a quello con priorità più alta. Il rischio di starvation dei processi a bassa priorità si risolve con l'**aging**. Su Linux la priorità degli utenti si regola con il valore *nice* (da −20, massima priorità, a +19):

```bash
nice -n 10 ./backup.sh          # avvia con priorità più bassa
renice -n 5 -p 4242             # cambia la priorità di un processo in esecuzione
# politica real-time FIFO con priorità 50 (richiede privilegi)
chrt -f 50 ./controllo_rt
```

**Code multilivello con retroazione** (MLFQ). Ci sono più code con priorità diverse. Un processo nuovo entra nella coda più alta; se consuma tutto il suo quanto scende di livello, se si blocca prima resta in alto. In questo modo i processi interattivi, che si bloccano spesso, restano ad alta priorità, mentre quelli di calcolo scendono. È l'idea alla base degli scheduler di Windows e dei vecchi Unix.

### Gli scheduler reali

Linux ha usato a lungo il **Completely Fair Scheduler** (CFS, dal 2007), che non usa quanti fissi ma tiene per ogni processo un *tempo virtuale di esecuzione*: sceglie sempre il processo che ha ricevuto meno CPU, pesando il tempo in base alla priorità. I processi sono ordinati in un albero rosso-nero, quindi la scelta costa O(log n). Dalla versione 6.6 (2023) CFS è stato sostituito da **EEVDF** (*Earliest Eligible Virtual Deadline First*), che mantiene l'equità ma migliora la latenza dei processi interattivi.

Windows usa uno scheduler a 32 livelli di priorità con prelazione, con incrementi temporanei della priorità per i thread che tornano da un'attesa di I/O o che appartengono alla finestra in primo piano.

Nei sistemi multicore lo scheduler deve anche decidere **su quale core** eseguire un processo, bilanciando il carico ma rispettando l'**affinità**: spostare un processo su un altro core ne svuota le cache. Nei processori ibridi moderni, con core ad alte prestazioni e core ad alta efficienza, la scelta diventa ancora più delicata.

### Scheduling real-time

Nei sistemi real-time conta rispettare le scadenze. Due algoritmi classici per task periodici:

- **Rate Monotonic** (RM): priorità fisse, più alta per i task con periodo più breve. Liu e Layland hanno dimostrato nel 1973 che *n* task sono sempre schedulabili se l'utilizzo totale U = Σ C<sub>i</sub>/T<sub>i</sub> non supera n(2^(1/n) − 1), un valore che tende a circa il 69%;
- **Earliest Deadline First** (EDF): priorità dinamiche, la CPU va al task con la scadenza più vicina. È ottimo: se un insieme di task è schedulabile, EDF lo esegue rispettando tutte le scadenze finché U ≤ 100%.

!!! esempio "Verifica di schedulabilità"
    Tre task periodici hanno durate e periodi (C, T) = (1, 4), (2, 6), (1, 8). L'utilizzo è 1/4 + 2/6 + 1/8 ≈ 0,708. Il limite di Liu–Layland per 3 task è 3(2^(1/3) − 1) ≈ 0,780. Poiché 0,708 ≤ 0,780, l'insieme è sicuramente schedulabile con Rate Monotonic; a maggior ragione lo è con EDF.

## La gestione della memoria

### Indirizzi logici e fisici

Un programma ragiona in termini di **indirizzi logici** (o virtuali); la memoria reale usa **indirizzi fisici**. La traduzione tra i due è compito della **MMU** (*Memory Management Unit*), un componente hardware della CPU configurato dal sistema operativo. Questa separazione permette di:

- dare a ogni processo uno spazio di indirizzi proprio, isolato dagli altri;
- caricare un programma in qualsiasi zona della memoria fisica;
- usare più memoria di quella fisicamente disponibile;
- condividere in modo controllato codice e dati (ad esempio le librerie).

I primi sistemi assegnavano a ogni processo una **partizione contigua** di memoria. Con il tempo la memoria libera si frammenta in tanti pezzi piccoli e non contigui (**frammentazione esterna**), e un processo grande non trova posto anche se la memoria libera totale basterebbe.

### La paginazione

La **paginazione** risolve il problema dividendo:

- la memoria logica in blocchi di dimensione fissa chiamati **pagine** (tipicamente 4 KiB);
- la memoria fisica in blocchi della stessa dimensione chiamati **frame**.

Ogni processo ha una **tabella delle pagine** che associa a ogni pagina il frame che la contiene. Un indirizzo logico si divide in **numero di pagina** (i bit alti) e **offset** dentro la pagina (i bit bassi: 12 bit per pagine da 4 KiB). La MMU sostituisce il numero di pagina con il numero di frame e lascia invariato l'offset.

<figure>
<img src="fig/c02_paginazione.svg" alt="">
<figcaption>Figura – Traduzione di un indirizzo con la paginazione: il numero di pagina indicizza la tabella, il frame trovato si combina con l'offset.</figcaption>
</figure>

!!! esempio "Traduzione di un indirizzo"
    Pagine da 4 KiB (offset di 12 bit, cioè 3 cifre esadecimali). L'indirizzo logico 0x3A7F si divide in pagina 0x3 e offset 0xA7F. Se la tabella delle pagine indica che la pagina 3 si trova nel frame 0x12, l'indirizzo fisico è **0x12A7F**.

Ogni voce della tabella contiene, oltre al numero di frame, alcuni bit di controllo:

- **presente/valido**: la pagina è in memoria fisica;
- **lettura/scrittura**: se manca il permesso di scrittura, una scrittura genera un'eccezione;
- **utente/supervisore**: le pagine del kernel non sono accessibili in modalità utente;
- **NX** (*no execute*): la pagina non può contenere codice eseguibile;
- **accessed** e **dirty**: impostati dall'hardware quando la pagina viene letta o modificata, usati per decidere quali pagine liberare.

### TLB e tabelle a più livelli

Consultare la tabella delle pagine, che sta in memoria, a ogni accesso raddoppierebbe i tempi. La **TLB** (*Translation Lookaside Buffer*) è una piccola cache associativa nella MMU che memorizza le traduzioni recenti; grazie alla località il tasso di successo supera tipicamente il 99%.

Con indirizzi a 48 bit e pagine da 4 KiB, una tabella piatta avrebbe 2<sup>36</sup> voci per ogni processo: troppo grande. Per questo le tabelle sono **gerarchiche**: su x86-64 l'indirizzo si divide in quattro indici da 9 bit (cinque nei processori più recenti) e un offset da 12 bit, e la traduzione attraversa quattro livelli di tabelle. Le tabelle dei livelli inferiori vengono create solo per le zone effettivamente usate.

Per i programmi che usano molta memoria (database, macchine virtuali) esistono le **huge page** da 2 MiB o 1 GiB, che riducono il numero di voci e aumentano l'efficacia della TLB.

### La segmentazione

Un approccio alternativo è dividere la memoria in **segmenti** di lunghezza variabile che corrispondono a parti logiche del programma (codice, dati, stack), ciascuno con base, limite e permessi. La segmentazione rispecchia meglio la struttura del programma ma soffre di frammentazione esterna. Nell'architettura x86-64 è sopravvissuta solo in forma residua; tutti i sistemi moderni usano la paginazione.

### La memoria virtuale

Con la **memoria virtuale** non è necessario che tutte le pagine di un processo siano in RAM: quelle non usate restano su disco (nell'area di **swap**, o nel file eseguibile stesso). Quando il processo accede a una pagina non presente, la MMU genera un **page fault**:

1. il kernel verifica che l'accesso sia legittimo (altrimenti invia SIGSEGV, il *segmentation fault*);
2. trova un frame libero, o ne libera uno spostando su disco una pagina poco usata;
3. legge la pagina dal disco nel frame;
4. aggiorna la tabella delle pagine e fa ripetere l'istruzione che aveva causato il fault.

Questa tecnica, chiamata **paginazione su richiesta** (*demand paging*), permette di avviare programmi grandi caricandone solo le parti usate e di eseguire più programmi di quanti la RAM ne possa contenere. Il prezzo è che un page fault che richiede il disco costa milioni di cicli di clock.

### Gli algoritmi di sostituzione delle pagine

Quando la memoria è piena bisogna scegliere quale pagina togliere. Gli algoritmi si confrontano contando i page fault su una sequenza di riferimenti a pagine. Consideriamo la sequenza

<p class="formula">7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1</p>

con 3 frame disponibili:

| Algoritmo | Criterio | Page fault |
|---|---|---|
| OPT (ottimo) | toglie la pagina che servirà più tardi nel futuro | 9 |
| LRU | toglie la pagina usata meno di recente | 12 |
| FIFO | toglie la pagina caricata da più tempo | 15 |

<figure>
<img src="fig/c02_lru.svg" alt="">
<figcaption>Figura – Evoluzione dei tre frame con l'algoritmo LRU: le colonne evidenziate sono i page fault.</figcaption>
</figure>

L'algoritmo ottimo non è realizzabile, perché richiede di conoscere il futuro, ma serve come riferimento. LRU è un'ottima approssimazione, ma tenere traccia esatta dell'ordine di uso a ogni accesso costa troppo; i sistemi reali usano l'**algoritmo dell'orologio** (*clock* o seconda chance), che approssima LRU con il bit *accessed*: le pagine sono disposte in cerchio e una lancetta salta quelle usate di recente, azzerandone il bit.

!!! attenzione "L'anomalia di Belady"
    Intuitivamente, più frame dovrebbero significare meno page fault. Con FIFO non è sempre vero: con la sequenza 1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5 si hanno 9 fault con 3 frame e 10 fault con 4 frame. LRU e OPT appartengono agli algoritmi "a pila", che non soffrono di questa anomalia.

### Thrashing e working set

Se i processi attivi hanno bisogno complessivamente di più pagine di quante ne stiano in memoria, ogni processo continua a togliere pagine agli altri e il sistema passa quasi tutto il tempo a gestire page fault: è il **thrashing**. L'utilizzo della CPU crolla proprio mentre il disco lavora al massimo.

Il concetto di **working set**, introdotto da Peter Denning, aiuta a prevenirlo: è l'insieme delle pagine usate da un processo in una finestra di tempo recente. Se la somma dei working set supera la memoria disponibile, conviene sospendere alcuni processi invece di farli competere. Linux, quando la memoria finisce davvero, attiva l'**OOM killer**, che sceglie e termina un processo per salvare il sistema.

### La memoria del kernel e dei programmi

Due livelli di allocazione convivono:

- il **kernel** gestisce i frame fisici, ad esempio con l'algoritmo *buddy*, che divide e riunisce blocchi di dimensione potenza di 2, e con allocatori a *slab* per le sue strutture dati di dimensione fissa;
- le **applicazioni** chiedono pagine al kernel (`mmap`, `brk`) e le suddividono con l'allocatore della libreria (`malloc` e `free` in C), che mantiene liste di blocchi liberi nello heap.

!!! sicurezza "Collegamento con la sicurezza"
    La gestione della memoria è il terreno degli attacchi più gravi. Gli errori nell'uso dello heap (*use-after-free*, *double free*, *heap overflow*) permettono di corrompere le strutture dell'allocatore; il bit **NX** impedisce di eseguire codice iniettato nei dati; l'**ASLR** rende casuali gli indirizzi di stack, heap e librerie; **KASLR** fa lo stesso per il kernel; **SMEP** e **SMAP** impediscono al kernel di eseguire o leggere memoria utente. Approfondiremo questi temi nel capitolo 31.

## Il file system

### File e directory

Il **file system** è il componente che organizza i dati sui dispositivi di memoria di massa in **file** con un nome e in **directory** gerarchiche. Per il programmatore un file è una sequenza di byte con alcuni attributi:

- nome ed estensione (che per il sistema è solo una convenzione);
- tipo: file regolare, directory, collegamento simbolico, dispositivo, pipe, socket;
- dimensione e posizione dei dati sul disco;
- proprietario, gruppo e permessi;
- date di creazione, ultimo accesso, ultima modifica.

Le operazioni fondamentali sono creare, aprire, leggere, scrivere, posizionarsi (`seek`), chiudere, rinominare e cancellare. Ogni processo ha una **tabella dei file aperti**: quando apre un file riceve un piccolo intero, il **file descriptor** (in Windows un *handle*), da usare nelle operazioni successive. Per convenzione i descrittori 0, 1 e 2 sono standard input, standard output e standard error.

In Unix la directory radice è `/` e tutti i dispositivi vengono **montati** in un unico albero (`/home`, `/mnt/usb`, `/proc`); in Windows ogni volume ha una lettera (C:, D:). La filosofia Unix "tutto è un file" espone come file anche dispositivi (`/dev/sda`), processi (`/proc/1234`) e parametri del kernel (`/sys`).

### Allocare lo spazio

Il disco è diviso in **blocchi** (tipicamente 4 KiB). Il file system deve ricordare quali blocchi appartengono a ogni file:

- **allocazione contigua**: ogni file occupa blocchi consecutivi; letture velocissime ma frammentazione esterna e difficoltà a far crescere i file. Si usa nei CD e DVD;
- **allocazione concatenata**: ogni blocco punta al successivo. La **FAT** (*File Allocation Table*) tiene questi puntatori in una tabella separata, all'inizio del disco: è semplice e compatibile ovunque, per questo si usa ancora su chiavette USB e schede SD;
- **allocazione indicizzata**: ogni file ha un blocco indice con i puntatori ai suoi blocchi. È la base degli inode di Unix e della MFT di NTFS. I file system moderni usano anche gli **extent**, intervalli di blocchi contigui descritti da inizio e lunghezza.

### Gli inode

Nei file system Unix (ext4, XFS) ogni file è descritto da un **inode** che contiene tutti i metadati tranne il nome: tipo, permessi, proprietario, dimensione, date e puntatori ai blocchi. Il nome si trova nella directory, che è semplicemente una tabella di coppie *nome → numero di inode*.

<figure>
<img src="fig/c02_inode.svg" alt="">
<figcaption>Figura – Un inode con puntatori diretti, indiretti singoli e doppi: i file piccoli usano solo i puntatori diretti, quelli grandi i livelli di indirezione.</figcaption>
</figure>

Questa separazione spiega diversi comportamenti:

- un **hard link** è un'altra voce di directory che punta allo stesso inode; il file viene davvero cancellato solo quando il numero di link e il numero di processi che lo tengono aperto arrivano a zero;
- spostare un file nello stesso file system cambia solo le directory, non i dati: è istantaneo anche per file enormi;
- un file cancellato mentre un processo lo tiene aperto continua a occupare spazio: un caso classico di "disco pieno" che `df` mostra ma `du` non trova. `lsof | grep deleted` lo rivela.

```bash
$ ls -li report.txt
1311842 -rw-r--r-- 1 luca luca 2048 nov 28 10:15 report.txt
$ stat report.txt          # mostra tutti i campi dell'inode, compresi i timestamp
```

### Journaling e coerenza

Un'operazione apparentemente semplice, come aggiungere dati a un file, richiede più scritture su disco (dati, inode, bitmap dei blocchi liberi). Se il sistema si spegne a metà, il file system resta **incoerente**. I vecchi sistemi richiedevano un controllo completo all'avvio (`fsck`, `chkdsk`), lungo su dischi grandi.

I file system con **journaling** (ext4, NTFS, XFS) scrivono prima l'intenzione in un registro, il *journal*, e solo dopo applicano le modifiche: dopo un crash basta rileggere il journal per completare o annullare le operazioni interrotte. I file system **copy-on-write** (ZFS, Btrfs, APFS) non sovrascrivono mai i dati esistenti: scrivono le nuove versioni altrove e aggiornano i puntatori in modo atomico. Questo rende economici gli **snapshot**, molto utili anche come difesa dai ransomware.

| File system | Sistemi | Caratteristiche principali |
|---|---|---|
| FAT32 / exFAT | tutti | semplici e universali; FAT32 limita i file a 4 GiB; nessun permesso |
| NTFS | Windows | journaling, ACL, cifratura (EFS), compressione, flussi alternativi (ADS) |
| ext4 | Linux | journaling, extent, molto affidabile; lo standard di molte distribuzioni |
| XFS | Linux | ottimo con file grandi e carichi paralleli |
| Btrfs | Linux | copy-on-write, snapshot, checksum, sottovolumi |
| ZFS | Linux, FreeBSD | copy-on-write, checksum di tutti i dati, RAID integrato, snapshot, autoriparazione |
| APFS | macOS, iOS | copy-on-write, snapshot, cifratura nativa |

### Permessi e controllo degli accessi

Nei sistemi Unix ogni file ha un proprietario, un gruppo e tre terne di permessi (lettura, scrittura, esecuzione) per proprietario, gruppo e altri. Per le directory, "lettura" significa poter elencare i nomi, "esecuzione" poterla attraversare. Esistono poi bit speciali (SUID, SGID, sticky) e, per esigenze più fini, le **ACL** POSIX.

Windows usa invece le **ACL** in modo nativo: ogni oggetto ha un descrittore di sicurezza con un proprietario e un elenco di voci (ACE) che concedono o negano permessi specifici (lettura, scrittura, modifica, controllo completo) a utenti e gruppi, con ereditarietà dalle cartelle superiori. I comandi `icacls` e `Get-Acl` li mostrano.

!!! sicurezza "Collegamento con la sicurezza"
    Molte vulnerabilità di sistema nascono da permessi sbagliati: un file di configurazione con una password leggibile da tutti, uno script eseguito da root ma modificabile da un utente normale, un servizio Windows il cui eseguibile si trova in una cartella scrivibile. Durante un'analisi di sicurezza si cercano sistematicamente file scrivibili e binari SUID (`find / -perm -4000`), e su Windows servizi con permessi deboli.

### Il file system virtuale

Linux supporta decine di file system diversi grazie al **VFS** (*Virtual File System*): uno strato che offre alle applicazioni un'interfaccia unica (open, read, write) e la traduce nelle operazioni specifiche di ogni file system. Grazie al VFS anche file system "speciali" come `/proc`, `/sys`, `tmpfs` (in RAM) o i file system di rete (NFS, SMB/CIFS) si usano come qualsiasi altro.

Il VFS lavora con quattro oggetti principali: il **superblocco** (un file system montato), l'**inode** (un file), la **dentry** (un elemento di un percorso, tenuto in una cache per velocizzare la risoluzione dei nomi) e il **file** (un'apertura, con la posizione corrente di lettura). Ogni file system reale fornisce le proprie funzioni per questi oggetti, e il resto del kernel non ha bisogno di sapere se i dati stanno su un SSD, su un server remoto o in memoria. Anche FUSE (*Filesystem in Userspace*) si appoggia al VFS: permette di scrivere un file system come normale programma utente, ed è così che funzionano strumenti come `sshfs`.

## Ingresso e uscita

### Driver e sottosistema di I/O

Il sistema operativo nasconde la varietà delle periferiche dietro interfacce uniformi. Ogni dispositivo è gestito da un **driver**, il codice che conosce i registri e i comandi del suo controller. I dispositivi si raggruppano in classi:

- **a blocchi** (dischi, SSD): accesso casuale a blocchi di dimensione fissa;
- **a caratteri** (tastiere, porte seriali): flussi di byte;
- **di rete**: pacchetti, gestiti tramite socket.

Per ridurre il numero di operazioni lente il sistema usa:

- il **buffering**, cioè memorie temporanee che assorbono le differenze di velocità tra produttore e consumatore;
- la **cache delle pagine** (*page cache*), che tiene in RAM i blocchi di disco usati di recente. Su Linux quasi tutta la RAM "libera" viene usata così, ed è per questo che `free` mostra poca memoria libera ma molta "available";
- lo **spooling**, cioè una coda su disco per dispositivi che servono un lavoro alla volta, come le stampanti.

### Scheduling dei dischi

Sui dischi meccanici l'ordine delle richieste influisce molto sulle prestazioni, perché ogni spostamento della testina costa millisecondi. Gli algoritmi classici sono FCFS, **SSTF** (prima la richiesta più vicina), **SCAN** o "algoritmo dell'ascensore" (la testina va avanti e indietro servendo le richieste che incontra) e **C-SCAN**. Sugli SSD, senza parti meccaniche, si usano scheduler semplici (`none`, `mq-deadline`) che si concentrano su equità e latenza.

!!! esempio "SSTF e SCAN"
    La testina è sul cilindro 50 e le richieste sono 82, 170, 43, 140, 24, 16, 190. Con FCFS percorre 32 + 88 + 127 + 97 + 116 + 8 + 174 = 642 cilindri. Con SSTF l'ordine è 43, 24, 16, 82, 140, 170, 190, per un totale di 7 + 19 + 8 + 66 + 58 + 30 + 20 = 208 cilindri. Con SCAN verso i cilindri bassi (fino a 0, poi in salita) si percorrono 50 + 190 = 240 cilindri.

## Virtualizzazione e container

### Le macchine virtuali

Una **macchina virtuale** è un computer simulato su cui gira un intero sistema operativo, detto *ospite*. Il software che crea e gestisce le macchine virtuali si chiama **hypervisor**:

- **tipo 1** (*bare metal*): gira direttamente sull'hardware, come VMware ESXi, Microsoft Hyper-V, Xen e KVM (integrato nel kernel Linux). È la soluzione dei data center;
- **tipo 2** (*hosted*): gira come applicazione su un sistema operativo, come VirtualBox e VMware Workstation. È comodo per sviluppo, test e laboratori.

I processori moderni aiutano la virtualizzazione con estensioni hardware (Intel VT-x, AMD-V) e con la traduzione di indirizzi a due livelli (EPT, NPT), che rendono le macchine virtuali quasi veloci quanto l'hardware reale.

### I container

Un **container** isola un gruppo di processi senza simulare un intero computer: tutti i container condividono il kernel dell'host. Su Linux l'isolamento si ottiene con:

- i **namespace**, che danno a ogni container una vista separata di processi (PID), rete, punti di montaggio, utenti, nome host e comunicazioni IPC;
- i **cgroup** (*control group*), che limitano e misurano CPU, memoria, I/O e numero di processi;
- meccanismi di sicurezza aggiuntivi come **capability** ridotte, filtri **seccomp** e profili **AppArmor** o **SELinux**.

<figure>
<img src="fig/c02_vm_container.svg" alt="">
<figcaption>Figura – Macchine virtuali e container: le VM hanno ciascuna un kernel proprio, i container condividono il kernel dell'host.</figcaption>
</figure>

I container si avviano in frazioni di secondo e occupano pochi megabyte, ma l'isolamento è più debole di quello delle macchine virtuali: una vulnerabilità del kernel può permettere a un processo di "evadere" dal container (*container escape*). Per carichi non fidati si usano soluzioni intermedie, come gVisor (un kernel in spazio utente) o le micro-VM di Firecracker.

## La sicurezza del sistema operativo

### Protezione e sicurezza

Si distinguono due concetti:

- la **protezione** riguarda i meccanismi interni che controllano l'accesso di processi e utenti alle risorse (permessi, separazione della memoria, modalità del processore);
- la **sicurezza** riguarda la difesa del sistema da minacce esterne e interne (malware, attacchi, furto di credenziali), e usa la protezione come fondamento.

### Modelli di controllo degli accessi

Una formalizzazione utile è la **matrice degli accessi**: le righe sono i soggetti (utenti, processi), le colonne gli oggetti (file, dispositivi), le celle i diritti. In pratica la matrice si memorizza per colonne, come **ACL** associate agli oggetti, o per righe, come **capability** possedute dai soggetti.

I sistemi operativi offrono diversi modelli:

- **DAC** (*Discretionary Access Control*): il proprietario di un oggetto decide chi può accedervi. È il modello dei permessi Unix e delle ACL di Windows;
- **MAC** (*Mandatory Access Control*): le regole sono stabilite dalla politica di sistema e nemmeno il proprietario o l'amministratore possono aggirarle. SELinux e AppArmor su Linux, e i livelli di integrità di Windows, sono esempi. È il modello dei sistemi militari multilivello;
- **capability di Linux**: i poteri di root sono divisi in circa 40 privilegi separati (ad esempio `CAP_NET_BIND_SERVICE` per usare le porte sotto la 1024), così un servizio può ricevere solo quelli che gli servono invece di girare come root.

### Rafforzamento del sistema

Le principali difese moderne del sistema operativo sono:

| Difesa | Che cosa fa |
|---|---|
| Separazione dei privilegi | servizi con utenti dedicati, niente lavoro quotidiano come amministratore |
| ASLR e KASLR | indirizzi casuali per programmi e kernel |
| DEP / NX | memoria dati non eseguibile |
| Stack canary, CFI, CET | rilevano o impediscono il dirottamento del flusso di esecuzione |
| Sandbox | limitano ciò che un processo può fare (seccomp, AppContainer, sandbox di Android e iOS) |
| Secure Boot e measured boot | avviano solo componenti firmati e ne registrano le misure nel TPM |
| Firma del codice | permette di eseguire solo software e driver firmati |
| Cifratura del disco | BitLocker, LUKS, FileVault |
| Aggiornamenti | correzione tempestiva delle vulnerabilità note |
| Logging e audit | auditd, registro eventi di Windows, inoltro a un SIEM |

### Privilege escalation

L'obiettivo di molti attacchi è passare da un accesso con privilegi limitati a un accesso amministrativo (root o SYSTEM). Le vie più comuni sono:

- vulnerabilità del **kernel** o dei **driver**;
- servizi o programmi privilegiati configurati male (binari SUID, regole sudo troppo permissive, servizi Windows con permessi deboli);
- credenziali memorizzate in chiaro o recuperabili dalla memoria;
- attività pianificate (cron, scheduled task) che eseguono script modificabili.

Il sistema operativo è quindi insieme la base della sicurezza e il bersaglio principale: chi controlla il kernel controlla tutto ciò che vi gira sopra, compresi gli strumenti di difesa. Per questo i rootkit cercano di installarsi nel kernel o, ancora più in basso, nel firmware.

Su un sistema Linux, i primi controlli di un'indagine su una possibile escalation sono pochi e ripetibili: `sudo -l` per vedere i comandi consentiti, `find / -perm -4000 -type f 2>/dev/null` per i binari SUID, `getcap -r / 2>/dev/null` per le capability assegnate ai file, `crontab -l` e `/etc/cron*` per le attività pianificate. Gli stessi comandi li usa chi attacca e chi difende: la differenza è che il difensore li esegue per primo e corregge ciò che trova.

## Casi di studio: Linux, Windows e Android

### L'avvio di Linux

L'avvio di un sistema Linux su un PC moderno segue questa sequenza:

1. il **firmware UEFI** esegue i controlli hardware e, con Secure Boot, verifica la firma del bootloader;
2. il **bootloader** (GRUB, systemd-boot) carica in memoria il kernel e l'**initramfs**, un piccolo file system temporaneo con i driver necessari per raggiungere il disco vero;
3. il **kernel** inizializza memoria, CPU e dispositivi, monta il file system radice e avvia il primo processo;
4. **systemd** (PID 1) avvia in parallelo i servizi secondo le loro dipendenze, fino al *target* richiesto (ad esempio l'interfaccia grafica o la sola console multiutente).

<figure>
<img src="fig/c02_boot.svg" alt="">
<figcaption>Figura – La sequenza di avvio di un sistema Linux con UEFI e Secure Boot.</figcaption>
</figure>

### Windows

L'architettura di Windows comprende l'**executive** e il kernel (in `ntoskrnl.exe`), lo strato di astrazione dell'hardware (HAL), i driver e i sottosistemi in modalità utente. Alcuni processi di sistema sono importanti da conoscere anche per l'analisi di sicurezza:

| Processo | Ruolo |
|---|---|
| System (PID 4) | thread del kernel |
| smss.exe | gestore delle sessioni, primo processo in modalità utente |
| csrss.exe | sottosistema client/server di Win32 |
| wininit.exe / winlogon.exe | inizializzazione e gestione degli accessi |
| services.exe | gestore dei servizi |
| lsass.exe | autenticazione e politiche di sicurezza; custodisce materiale di credenziali |
| svchost.exe | contenitore di servizi condivisi |
| explorer.exe | shell grafica dell'utente |

Un processo `lsass.exe` in una cartella diversa da `C:\Windows\System32`, o un `svchost.exe` avviato da un processo diverso da `services.exe`, sono segnali classici di malware che si mimetizza con nomi legittimi.

### Android

Android usa il kernel Linux, ma con un modello di sicurezza molto diverso da quello dei desktop:

- ogni applicazione gira con un **utente Linux proprio** (UID), quindi le app sono isolate l'una dall'altra dai normali permessi del kernel;
- **SELinux** in modalità obbligatoria limita anche i processi di sistema;
- le app devono dichiarare i **permessi** necessari (fotocamera, posizione, contatti) e l'utente li concede in modo esplicito;
- le app sono **firmate** dallo sviluppatore e il sistema verifica l'integrità delle partizioni all'avvio (*Verified Boot*);
- le chiavi sensibili sono protette in hardware (TEE, *Trusted Execution Environment*, o chip dedicati).

Il modello mobile, in cui ogni applicazione è considerata potenzialmente non fidata, ha influenzato anche i sistemi desktop, che oggi adottano sempre più sandbox e permessi per le singole applicazioni.

## !Riepilogo

- Il sistema operativo è insieme una macchina estesa, che offre astrazioni comode, e un gestore di risorse, che le condivide in modo sicuro.
- Il kernel gira in modalità privilegiata; le applicazioni ne chiedono i servizi con le chiamate di sistema, che sono anche il confine da controllare e proteggere.
- I kernel possono essere monolitici (Linux), microkernel (QNX, seL4) o ibridi (Windows NT): è un compromesso tra prestazioni e isolamento.
- Un processo è un programma in esecuzione con il proprio spazio di indirizzamento; passa tra gli stati nuovo, pronto, in esecuzione, in attesa e terminato.
- I thread condividono la memoria del processo: servono strumenti di sincronizzazione (mutex, semafori, variabili condizione) per evitare race condition.
- Un deadlock richiede quattro condizioni contemporanee; la prevenzione più pratica è un ordine fisso di acquisizione dei lock.
- Gli algoritmi di scheduling bilanciano attesa, risposta ed equità; SRTF minimizza l'attesa media, Round Robin garantisce buoni tempi di risposta.
- La paginazione divide la memoria in pagine e frame; la TLB accelera la traduzione; la memoria virtuale carica le pagine su richiesta.
- Il file system organizza i dati in file e directory; inode, journaling e copy-on-write determinano prestazioni e affidabilità.
- Virtualizzazione e container condividono l'hardware con livelli diversi di isolamento.
- Il sistema operativo è la base della sicurezza e il principale bersaglio degli attacchi di privilege escalation.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Spiega la differenza tra modalità utente e modalità kernel e perché è indispensabile per la sicurezza.</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Elenca le aree dello spazio di indirizzamento di un processo e indica quali di esse sono scrivibili e quali eseguibili.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Quante righe stampa questo programma? Perché?</p>

```c
int main(void) {
    fork();
    fork();
    fork();
    printf("ciao\n");
    return 0;
}
```

<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Cinque processi arrivano tutti all'istante 0 con durate 10, 1, 2, 1, 5 (nell'ordine P1–P5). Calcola il tempo medio di attesa con FCFS, SJF e Round Robin con quanto 1.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Con la sequenza di riferimenti 1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5 e 3 frame, conta i page fault con FIFO, LRU e OPT.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Un sistema usa pagine da 4 KiB e indirizzi logici a 32 bit. Quanti bit ha l'offset? Quante voci avrebbe una tabella delle pagine a un solo livello? Quanto occuperebbe con voci da 4 byte?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> La TLB ha un tasso di successo del 98%, un accesso alla TLB costa 1 ns e un accesso alla memoria 80 ns. Con una tabella delle pagine a un livello, qual è il tempo medio di accesso effettivo?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>8.</b> Quattro risorse identiche sono condivise da tre processi; ciascuno ne usa al massimo due. Può verificarsi un deadlock? Dimostralo.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Tre task periodici hanno (C, T) = (2, 5), (1, 4), (2, 10). Verifica la schedulabilità con Rate Monotonic usando il limite di Liu–Layland. Che cosa si può dire con EDF?</p>
<p class="esercizio"><span class="liv">◆</span> <b>10.</b> Perché un file cancellato può continuare a occupare spazio sul disco? Come si individua su Linux?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Un inode ha 12 puntatori diretti, uno indiretto singolo e uno doppio. Con blocchi da 4 KiB e puntatori da 4 byte, qual è la dimensione massima di un file?</p>
<p class="esercizio"><span class="liv">◆</span> <b>12.</b> Spiega le differenze tra una macchina virtuale e un container dal punto di vista dell'isolamento.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Un analista vede su un PC Windows il processo <code>svchost.exe</code> con processo padre <code>winword.exe</code>. Che cosa può significare?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>14.</b> Due thread incrementano ciascuno 100.000 volte un contatore condiviso, senza sincronizzazione. Quale valore finale ti aspetti, e perché? Come si corregge con un mutex e con un'operazione atomica?</p>

## !Laboratorio di programmazione

### Una pipe tra due processi

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆</span> Riproduci il comando <code>ls -l | wc -l</code> con <code>pipe</code>, <code>fork</code>, <code>dup2</code> ed <code>exec</code>.</p>

```c
#include <stdio.h>
#include <stdlib.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
    int fd[2];
    if (pipe(fd) == -1) { perror("pipe"); return 1; }

    if (fork() == 0) {                 /* primo figlio: ls -l */
        dup2(fd[1], STDOUT_FILENO);    /* lo standard output diventa la pipe */
        close(fd[0]); close(fd[1]);
        execlp("ls", "ls", "-l", (char *)NULL);
        _exit(127);
    }
    if (fork() == 0) {                 /* secondo figlio: wc -l */
        dup2(fd[0], STDIN_FILENO);     /* lo standard input diventa la pipe */
        close(fd[0]); close(fd[1]);
        execlp("wc", "wc", "-l", (char *)NULL);
        _exit(127);
    }
    close(fd[0]); close(fd[1]);        /* il padre chiude entrambe le estremità */
    while (wait(NULL) > 0) ;
    return 0;
}
```

Se il padre non chiudesse l'estremità di scrittura, `wc` non riceverebbe mai la fine del file e resterebbe bloccato: un errore tipico, utile da far scoprire agli studenti.

### Una race condition in Python

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆</span> Fai incrementare un contatore da quattro thread senza protezione e poi con un lock, e confronta i risultati.</p>

```python
import threading, time

N = 2_000
contatore = 0
lock = threading.Lock()

def senza_lock():
    global contatore
    for _ in range(N):
        valore = contatore       # lettura
        time.sleep(0)            # cede la CPU: qui un altro thread può inserirsi
        contatore = valore + 1   # scrittura di un valore ormai vecchio

def con_lock():
    global contatore
    for _ in range(N):
        with lock:               # sezione critica: lettura e scrittura insieme
            valore = contatore
            time.sleep(0)
            contatore = valore + 1

for funzione in (senza_lock, con_lock):
    contatore = 0
    thread = [threading.Thread(target=funzione) for _ in range(4)]
    for t in thread: t.start()
    for t in thread: t.join()
    print(f"{funzione.__name__}: {contatore} (atteso {4 * N})")
```

Senza lock il risultato è molto inferiore all'atteso (in una prova: 2001 invece di 8000) e cambia a ogni esecuzione. La chiamata `time.sleep(0)` rende il problema evidente a ogni giro, ma non lo crea: anche senza di essa il cambio di thread può avvenire tra lettura e scrittura, solo più di rado, ed è proprio per questo che questi errori sfuggono ai test. Il GIL di CPython impedisce l'esecuzione parallela del bytecode, ma non rende atomica una sequenza di più istruzioni.

Come esercizio aggiuntivo, sostituisci il lock con un contatore separato per ogni thread, sommando i parziali solo alla fine: il risultato torna corretto senza alcuna sincronizzazione nel ciclo, perché i thread non condividono più dati. È l'idea alla base di molte strutture ad alte prestazioni: **la sincronizzazione migliore è quella che non serve**, perché ogni lock è un punto in cui i thread si mettono in fila.

### Produttore e consumatore

<p class="esercizio"><span class="lang">Java</span><span class="liv">◆◆</span> Realizza il problema del produttore-consumatore con un buffer limitato.</p>

```java
import java.util.concurrent.ArrayBlockingQueue;
import java.util.concurrent.BlockingQueue;

public class ProduttoreConsumatore {
    public static void main(String[] args) throws InterruptedException {
        BlockingQueue<Integer> buffer = new ArrayBlockingQueue<>(5);   // capacità 5

        Thread produttore = new Thread(() -> {
            try {
                for (int i = 1; i <= 20; i++) {
                    buffer.put(i);          // si blocca se il buffer è pieno
                    System.out.println("prodotto " + i);
                }
                buffer.put(-1);             // segnale di fine
            } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        });

        Thread consumatore = new Thread(() -> {
            try {
                int v;
                // si blocca se il buffer è vuoto
                while ((v = buffer.take()) != -1) {
                    System.out.println("  consumato " + v);
                    Thread.sleep(50);                 // il consumatore è più lento
                }
            } catch (InterruptedException e) { Thread.currentThread().interrupt(); }
        });

        produttore.start(); consumatore.start();
        produttore.join(); consumatore.join();
    }
}
```

`ArrayBlockingQueue` racchiude esattamente lo schema con due condizioni e un mutex visto nel capitolo. Come estensione, riscrivi la coda a mano con `synchronized`, `wait` e `notifyAll`.

### I filosofi senza deadlock

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Simula i cinque filosofi e risolvi il deadlock con l'ordinamento delle risorse.</p>

```python
import threading, time, random

N = 5
forchette = [threading.Lock() for _ in range(N)]

def filosofo(i: int, pasti: int = 3) -> None:
    sinistra, destra = i, (i + 1) % N
    # sempre la forchetta col numero più basso
    prima, seconda = sorted((sinistra, destra))
    for _ in range(pasti):
        time.sleep(random.uniform(0.01, 0.05))     # pensa
        with forchette[prima], forchette[seconda]:
            print(f"filosofo {i} mangia")
            time.sleep(random.uniform(0.01, 0.03))

thread = [threading.Thread(target=filosofo, args=(i,)) for i in range(N)]
for t in thread: t.start()
for t in thread: t.join()
print("tutti hanno mangiato: nessun deadlock")
```

Prova a togliere `sorted` e a prendere sempre prima la forchetta di sinistra: dopo qualche esecuzione il programma si bloccherà.

### Un simulatore di scheduling

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Implementa FCFS e Round Robin e calcola i tempi di attesa.</p>

```python
from collections import deque

def fcfs(processi):                     # processi: lista di (nome, arrivo, durata)
    t, attese = 0, {}
    for nome, arrivo, durata in sorted(processi, key=lambda p: p[1]):
        t = max(t, arrivo)
        attese[nome] = t - arrivo
        t += durata
    return attese

def round_robin(processi, quanto):
    processi = sorted(processi, key=lambda p: p[1])
    residuo = {n: d for n, _, d in processi}
    arrivo = {n: a for n, a, _ in processi}
    durata = dict(residuo)
    coda, t, i, fine = deque(), 0, 0, {}
    while len(fine) < len(processi):
        while i < len(processi) and processi[i][1] <= t:
            coda.append(processi[i][0]); i += 1
        if not coda:
            t = processi[i][1]; continue
        n = coda.popleft()
        lavoro = min(quanto, residuo[n])
        t += lavoro; residuo[n] -= lavoro
        while i < len(processi) and processi[i][1] <= t:  # arrivati intanto
            coda.append(processi[i][0]); i += 1
        if residuo[n]: coda.append(n)
        else: fine[n] = t
    return {n: fine[n] - arrivo[n] - durata[n] for n in fine}

carico = [("P1", 0, 8), ("P2", 1, 4), ("P3", 2, 9), ("P4", 3, 5)]
print(fcfs(carico))              # {'P1': 0, 'P2': 7, 'P3': 10, 'P4': 18}
print(round_robin(carico, 4))    # {'P2': 3, 'P1': 12, 'P4': 17, 'P3': 15}
```

### Processi da riga di comando

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆</span> Esplora i processi di un sistema Linux.</p>

```bash
ps -eo pid,ppid,user,stat,ni,%cpu,cmd --sort=-%cpu | head   # i più attivi
pstree -p | head -30                                        # albero
grep -E 'Name|State|PPid|Threads|VmRSS' /proc/$$/status      # la shell
head /proc/$$/maps                                          # memoria
ls -l /proc/$$/fd                                           # descrittori
vmstat 1 5                                                  # ogni secondo
sleep 300 &                                    # processo di prova
kill -STOP $!; ps -o pid,stat,cmd -p $!        # stato T (fermato)
kill -CONT $!; kill $!                         # riprende e termina
```

Nella colonna `STAT` la prima lettera indica lo stato del processo: **R** in esecuzione o pronto, **S** in attesa interrompibile (la maggior parte dei processi, che aspettano un evento), **D** in attesa non interrompibile (di solito I/O su disco: un processo in questo stato non risponde nemmeno a `kill -9`), **T** fermato da un segnale, **Z** zombie, cioè terminato ma non ancora raccolto dal padre con `wait`. Le lettere successive aggiungono dettagli: `s` per il leader di sessione, `+` per i processi in primo piano sul terminale, `<` e `N` per priorità alta e bassa. Molti zombie con lo stesso padre indicano un bug in quel programma.

<p class="esercizio"><span class="lang">PowerShell</span><span class="liv">◆</span> Fai lo stesso su Windows, mostrando anche il processo padre.</p>

```powershell
Get-Process | Sort-Object CPU -Descending |
    Select-Object -First 10 Id, ProcessName, CPU, WS
Get-CimInstance Win32_Process |
    Select-Object ProcessId, ParentProcessId, Name, CommandLine |
    Where-Object Name -in 'powershell.exe','cmd.exe' |
    Format-Table -AutoSize
```

Il secondo comando è utile anche in un'indagine: mostra la riga di comando completa e il padre di ogni shell aperta.

### Mappare un file in memoria

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆◆</span> Conta le righe di un file grande usando <code>mmap</code> invece di <code>read</code>.</p>

```c
#include <fcntl.h>
#include <stdio.h>
#include <sys/mman.h>
#include <sys/stat.h>
#include <unistd.h>

int main(int argc, char **argv) {
    if (argc != 2) { fprintf(stderr, "uso: %s file\n", argv[0]); return 1; }
    int fd = open(argv[1], O_RDONLY);
    if (fd < 0) { perror("open"); return 1; }
    struct stat st;
    if (fstat(fd, &st) < 0 || st.st_size == 0) { close(fd); return 0; }
    const char *p = mmap(NULL, st.st_size, PROT_READ, MAP_PRIVATE, fd, 0);
    if (p == MAP_FAILED) { perror("mmap"); return 1; }
    long righe = 0;
    for (off_t i = 0; i < st.st_size; i++) righe += (p[i] == '\n');
    printf("%ld righe\n", righe);
    munmap((void *)p, st.st_size);
    close(fd);
    return 0;
}
```

Il file non viene letto tutto subito: ogni pagina viene caricata al primo accesso tramite un page fault. È lo stesso meccanismo con cui il kernel carica gli eseguibili.

## !Progetto del capitolo

!!! progetto "Progetto: una shell Unix minimale"
    **Obiettivo.** Scrivere in C una piccola shell che legga comandi da tastiera e li esegua, per capire come il sistema operativo crea e collega i processi.

    **Specifica minima.**

    1. Mostrare un prompt con la directory corrente e leggere una riga con `getline`.
    2. Dividere la riga in argomenti ed eseguire il comando con `fork`, `execvp` e `waitpid`, stampando il codice di uscita se diverso da zero.
    3. Comandi interni: `cd`, `exit`, `pwd`.
    4. Redirezione dell'output con `>` e `>>` e dell'input con `<`, usando `open` e `dup2`.
    5. Una pipe tra due comandi (`cmd1 | cmd2`).
    6. Esecuzione in background con `&` e raccolta dei figli terminati per evitare gli zombie (gestore di SIGCHLD).
    7. Ctrl+C deve interrompere il comando in esecuzione ma non la shell.

    **Estensioni.** Pipe di lunghezza arbitraria; cronologia dei comandi; variabili d'ambiente (`export`, `$HOME`); un comando interno `jobs`.

    **Collegamento con la sicurezza.** Perché è pericoloso eseguire comandi passando la riga a `system()` o a `/bin/sh -c` quando contiene input dell'utente? Prova a scrivere un piccolo programma vulnerabile alla *command injection* e correggilo usando `execvp` con un vettore di argomenti.

    **Valutazione suggerita.** Funzionalità (45%), gestione degli errori e assenza di zombie e descrittori aperti (25%), qualità del codice (15%), relazione e presentazione (15%).

## !Soluzioni degli esercizi di teoria

1. In modalità kernel il codice può eseguire istruzioni privilegiate e accedere a tutta la memoria; in modalità utente no. Senza questa separazione qualsiasi programma potrebbe leggere la memoria degli altri, modificare le tabelle delle pagine o disattivare le protezioni.
2. Testo (lettura ed esecuzione), dati e BSS (lettura e scrittura), heap (lettura e scrittura), stack (lettura e scrittura), librerie condivise (codice eseguibile, dati scrivibili). Con NX nessuna area scrivibile è anche eseguibile.
3. Otto righe: ogni `fork` raddoppia il numero di processi (1 → 2 → 4 → 8), e ognuno esegue la `printf`.
4. FCFS: attese 0, 10, 11, 13, 14, media 9,6. SJF (ordine P2, P4, P3, P5, P1): attese P2 0, P4 1, P3 2, P5 4, P1 9, media 3,2. Round Robin con quanto 1: i processi terminano agli istanti P2 = 2, P4 = 4, P3 = 7, P5 = 14, P1 = 19; attese P1 9, P2 1, P3 5, P4 3, P5 9, media 5,4.
5. FIFO 9, LRU 10, OPT 7.
6. Offset di 12 bit; 2<sup>20</sup> = 1.048.576 voci; 4 MiB per ogni processo, motivo per cui si usano tabelle a più livelli.
7. Con successo: 1 + 80 = 81 ns; con fallimento: 1 + 80 (tabella) + 80 (dato) = 161 ns. Tempo medio: 0,98 × 81 + 0,02 × 161 = 82,6 ns.
8. No. Nel caso peggiore ognuno dei tre processi possiede una risorsa e ne attende un'altra: le risorse assegnate sono 3, quindi ne resta 1 libera, che permette a uno dei processi di completare e liberarne due. Per il principio dei cassetti un deadlock richiederebbe almeno 3 × (2 − 1) + 1 = 4 risorse assegnate senza che nessuno possa terminare, cosa impossibile con quattro risorse e richieste massime di due.
9. U = 2/5 + 1/4 + 2/10 = 0,85. Il limite di Liu–Layland per 3 task è circa 0,780: il test non è soddisfatto, quindi non si può concludere nulla con questo criterio (serve un'analisi più precisa dei tempi di risposta). Con EDF l'insieme è schedulabile, perché U ≤ 1.
10. Perché un processo lo tiene ancora aperto: l'inode e i blocchi vengono liberati solo quando il numero di link e quello delle aperture arrivano a zero. Si trova con `lsof | grep deleted` o guardando i link in `/proc/*/fd`.
11. Ogni blocco contiene 4096 / 4 = 1024 puntatori. Diretti: 12 × 4 KiB = 48 KiB; indiretto singolo: 1024 × 4 KiB = 4 MiB; doppio: 1024² × 4 KiB = 4 GiB. Totale circa 4 GiB + 4 MiB + 48 KiB.
12. Ogni macchina virtuale ha il proprio kernel e l'hypervisor isola le VM a livello hardware; i container condividono il kernel dell'host, quindi una vulnerabilità del kernel può compromettere tutti i container. In cambio i container sono più leggeri e veloci da avviare.
13. È quasi certamente un attacco: un documento Word (spesso tramite una macro) ha avviato un processo che si spaccia per un componente di sistema. Il vero `svchost.exe` è avviato da `services.exe` e risiede in `C:\Windows\System32`. Va isolata la macchina e analizzato il processo.
14. Un valore tra circa 100.000 e 200.000, diverso a ogni esecuzione: l'incremento è fatto di lettura, somma e scrittura, e se i thread leggono lo stesso valore un aggiornamento va perso. Un mutex rende l'incremento una sezione critica; `atomic_fetch_add` lo esegue come operazione indivisibile, più veloce.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 16 ore, in quattro blocchi: introduzione, kernel e processi (4 ore), concorrenza e deadlock (4 ore), scheduling e memoria (5 ore), file system, virtualizzazione e sicurezza (3 ore).
    - **Attività pratica**: lavorate su una macchina virtuale Linux, così gli studenti possono sperimentare senza rischi con `strace`, `/proc`, `top`, `kill` e `nice`. Per il deadlock è molto efficace far "recitare" il problema dei filosofi con cinque studenti e cinque penne.
    - **Simulazioni visive**: chiedi di disegnare a mano i diagrammi di Gantt prima di usare il simulatore; poi il codice serve a verificare i calcoli.
    - **Errori comuni**: confondere processo e programma; credere che il GIL di Python renda il codice thread-safe; pensare che più frame riducano sempre i page fault (anomalia di Belady); confondere deadlock e starvation.
    - **Verifica**: gli esercizi 3–9 e 11 sono adatti allo scritto; 1, 12 e 13 all'orale. Il progetto della shell si presta a gruppi di due o tre studenti, con una consegna intermedia dopo il punto 3.

## !Letture consigliate

- A. Silberschatz, P. B. Galvin, G. Gagne, *Operating System Concepts*, 10ª edizione, Wiley. Il testo più diffuso nei corsi universitari.
- A. S. Tanenbaum, H. Bos, *Modern Operating Systems*, Pearson. Molto chiaro, con capitoli di approfondimento su Linux, Windows e sicurezza.
- R. H. Arpaci-Dusseau, A. C. Arpaci-Dusseau, *Operating Systems: Three Easy Pieces*, disponibile gratuitamente online. Ottimo per lo studio autonomo.
- R. Love, *Linux Kernel Development*, 3ª edizione, Addison-Wesley. Come sono realizzati scheduler, memoria e chiamate di sistema in Linux.
- P. Yosifovich, A. Ionescu, M. E. Russinovich, D. A. Solomon, *Windows Internals*, 7ª edizione, Microsoft Press. Il riferimento sull'architettura interna di Windows.

