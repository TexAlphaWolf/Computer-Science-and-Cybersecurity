<p class="lead">Il C ha più di cinquant'anni ed è ancora il linguaggio dei sistemi operativi, dei driver, dei sistemi embedded, degli interpreti e delle librerie su cui si regge tutto il resto: il kernel Linux, CPython, SQLite, OpenSSL e il firmware di miliardi di dispositivi sono scritti in C. È un linguaggio piccolo, che si impara in poche settimane, ma che lascia al programmatore la responsabilità completa della memoria. Questo capitolo lo presenta con un obiettivo doppio: saperlo usare bene e capire perché, per lo stesso motivo, è all'origine della maggior parte delle vulnerabilità più gravi della storia dell'informatica.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - descrivere le fasi della compilazione e usare il compilatore con le opzioni di avviso, ottimizzazione e analisi;
    - scegliere i tipi interi corretti e prevedere conversioni, promozioni e overflow;
    - usare puntatori, array e stringhe, conoscendone la rappresentazione in memoria;
    - gestire la memoria dinamica senza perdite, doppie liberazioni e usi dopo la liberazione;
    - definire strutture, unioni ed enumerazioni e prevederne la disposizione in memoria;
    - organizzare un programma in più file con header, collegamento e Makefile;
    - riconoscere il comportamento indefinito e le vulnerabilità tipiche del C, e le mitigazioni che le contrastano;
    - trovare gli errori con i sanitizer, Valgrind e il fuzzing.

## Il linguaggio C

### Storia e standard

Il C fu creato da **Dennis Ritchie** ai Bell Labs tra il 1969 e il 1973, come evoluzione del linguaggio B di Ken Thompson, per riscrivere il sistema operativo Unix, che fino ad allora era in assembly (capitolo 2). Fu una scelta rivoluzionaria: un sistema operativo scritto in un linguaggio ad alto livello poteva essere portato su un nuovo processore ricompilandolo, e Unix si diffuse proprio grazie a questo. Nel 1978 Brian Kernighan e Ritchie pubblicarono *The C Programming Language*, il "K&R", che per anni fece da standard di fatto.

Lo standard ufficiale arrivò con l'**ANSI C** del 1989 (adottato dall'ISO nel 1990, quindi detto C89 o C90). Seguirono il **C99**, con i tipi interi a dimensione fissa di `<stdint.h>`, il tipo `bool`, i commenti `//`, le dichiarazioni ovunque nel blocco e gli array a lunghezza variabile; il **C11**, con il supporto ai thread e alle operazioni atomiche, le asserzioni statiche e la rimozione di `gets`; il **C17**, di sole correzioni; e il **C23**, pubblicato nel 2024, che aggiunge tra l'altro `nullptr`, `constexpr`, `typeof`, le costanti binarie `0b1010`, il separatore di cifre `'` e la funzione `memset_explicit` per cancellare i dati sensibili. In questo capitolo si usa il C11, supportato da tutti i compilatori, con qualche cenno alle novità del C23.

La filosofia del C è sintetizzata nel documento di motivazione dello standard: "fidati del programmatore", "non impedire al programmatore di fare ciò che deve essere fatto", "mantieni il linguaggio piccolo e semplice", "rendilo veloce, anche a costo di non garantire la portabilità". Il compilatore non controlla gli indici degli array, non inizializza le variabili, non libera la memoria: tutto ciò che non costa nulla al programma corretto viene lasciato al programmatore.

### Dalla sorgente all'eseguibile

Un programma C passa per quattro fasi, che il comando `gcc` (o `clang`) esegue tutte insieme ma che si possono osservare separatamente.

1. Il **preprocessore** elabora le direttive che iniziano con `#`: include il testo dei file header (`#include`), sostituisce le macro (`#define`) e seleziona le parti da compilare (`#if`, `#ifdef`). Il risultato è un'unica *unità di traduzione* di solo C (`gcc -E`).
2. Il **compilatore** traduce l'unità di traduzione in assembly per il processore di destinazione (`gcc -S`), applicando le ottimizzazioni (capitolo 5).
3. L'**assemblatore** trasforma l'assembly in un **file oggetto** (`.o`), con il codice macchina e una tabella dei simboli definiti e di quelli usati ma definiti altrove (`gcc -c`).
4. Il **linker** unisce i file oggetto e le librerie, risolve i riferimenti tra i simboli e produce l'eseguibile, in formato ELF su Linux e PE su Windows (capitolo 21). Con le **librerie dinamiche** (`.so`, `.dll`) parte del collegamento avviene al caricamento del programma.

<figure>
<img src="fig/c13_compilazione.svg" alt="">
<figcaption>Figura – Le fasi della compilazione di un programma C in due file: ogni file sorgente viene preelaborato, compilato e assemblato separatamente; il linker unisce i file oggetto con la libreria standard e produce l'eseguibile.</figcaption>
</figure>

```text
gcc -std=c11 -Wall -Wextra -Wpedantic -O2 -g -o voti voti.c
#   -std=c11    lo standard del linguaggio
#   -Wall ...   attiva gli avvisi: vanno trattati come errori
#   -O2         ottimizzazione; -O0 per il debug passo per passo
#   -g          informazioni di debug per gdb e per i sanitizer
gcc -fsanitize=address,undefined -g -O1 -o voti voti.c   # versione di prova
```

Le opzioni di avviso sono la prima difesa: `-Wall -Wextra` segnala variabili non inizializzate, confronti tra interi con e senza segno, formati di `printf` sbagliati, conversioni con perdita di dati. In un progetto serio si aggiunge `-Werror`, che trasforma gli avvisi in errori. I **sanitizer** (`-fsanitize=address` e `-fsanitize=undefined`, sezione 13.9) instrumentano il programma per fermarlo al primo accesso fuori dai limiti o al primo comportamento indefinito, e vanno usati sempre durante lo sviluppo e i test.

I due compilatori più diffusi nel mondo open source, **GCC** e **Clang** (basato su LLVM), accettano quasi le stesse opzioni; su Windows si usa anche **MSVC**, il compilatore di Visual Studio, con opzioni diverse (`/W4` per gli avvisi, `/O2` per l'ottimizzazione, `/fsanitize=address` per AddressSanitizer). Per i microcontrollori si usano versioni di GCC per l'architettura di destinazione, come `arm-none-eabi-gcc`, che producono codice per un processore diverso da quello su cui girano (*compilazione incrociata*, capitolo 37).

### Il primo programma

```c
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char *argv[])
{
    if (argc != 2) {
        fprintf(stderr, "uso: %s nome\n", argv[0]);
        return EXIT_FAILURE;
    }
    printf("Ciao, %s!\n", argv[1]);
    return EXIT_SUCCESS;
}
```

La funzione `main` riceve il numero degli argomenti della riga di comando e un array di stringhe, il cui primo elemento è il nome del programma; il valore restituito diventa il codice di uscita del processo, che la shell legge in `$?` (capitolo 20). I messaggi d'errore vanno su `stderr`, non su `stdout`, per non mescolarsi con i risultati quando l'output viene rediretto.

## Tipi, operatori e conversioni

### I tipi interi

Lo standard C fissa solo le dimensioni minime dei tipi interi: `char` almeno 8 bit, `short` e `int` almeno 16, `long` almeno 32, `long long` almeno 64. Le dimensioni reali dipendono dalla piattaforma: su Linux a 64 bit `int` è di 32 bit e `long` di 64, su Windows a 64 bit anche `long` è di 32 bit. Persino il segno di `char` dipende dalla piattaforma: è con segno su x86 e senza segno su molte architetture ARM. Quando la dimensione conta (formati di file, protocolli di rete, registri hardware, crittografia) si usano i tipi di `<stdint.h>`: `int8_t`, `uint16_t`, `int32_t`, `uint64_t` e così via. Per le dimensioni e gli indici si usa **`size_t`**, il tipo senza segno restituito da `sizeof`, abbastanza grande da rappresentare la dimensione di qualsiasi oggetto.

| Tipo | Linux x86-64 | Windows x64 | Intervallo tipico |
|---|---|---|---|
| `char` | 8 bit | 8 bit | −128…127 oppure 0…255 |
| `short` | 16 bit | 16 bit | −32 768…32 767 |
| `int` | 32 bit | 32 bit | circa ±2,1 miliardi |
| `long` | 64 bit | 32 bit | dipende dalla piattaforma |
| `long long` | 64 bit | 64 bit | circa ±9,2 × 10<sup>18</sup> |
| `size_t`, puntatori | 64 bit | 64 bit | 0…2<sup>64</sup> − 1 |

I tipi **senza segno** (`unsigned`) usano l'aritmetica modulare: superato il massimo si riparte da zero, e `0u - 1` vale 4 294 967 295 con un `unsigned int` di 32 bit. È un comportamento definito, ma spesso inatteso: un ciclo `for (size_t i = n - 1; i >= 0; i--)` non termina mai, perché un `size_t` è sempre maggiore o uguale a zero. Per i tipi **con segno**, invece, l'overflow è **comportamento indefinito** (sezione 13.8): il compilatore può supporre che non avvenga mai e ottimizzare di conseguenza.

### Promozioni e conversioni implicite

Prima di un'operazione aritmetica il C applica conversioni automatiche. I tipi più piccoli di `int` (`char`, `short`) vengono **promossi** a `int`: sommando due `unsigned char` che valgono 200 e 100 si ottiene correttamente 300. Quando gli operandi hanno tipi diversi si applicano le **conversioni aritmetiche usuali**, che portano entrambi al tipo "più grande"; se uno è con segno e l'altro senza segno della stessa dimensione, vince quello senza segno. Il risultato è uno dei tranelli più noti del linguaggio:

```c
int n = -1;
unsigned int m = 1;
if (n < m)                     /* -1 viene convertito in 4294967295 */
    puts("minore");
else
    puts("maggiore o uguale");  /* stampa questo! */
```

Il compilatore lo segnala con `-Wextra` (avviso `-Wsign-compare`). Questi errori diventano vulnerabilità quando una lunghezza con segno, magari negativa perché letta da un pacchetto di rete, viene confrontata con un limite e poi passata a `memcpy`, che la interpreta come un `size_t` enorme.

### Operatori

Gli operatori del C sono quelli ereditati poi da C++, Java, C# e JavaScript: aritmetici (`+ - * / %`, con divisione intera troncata verso zero, per cui `-7 / 2` vale −3 e `-7 % 3` vale −1), relazionali, logici con valutazione **in cortocircuito** (`&&`, `||`, `!`), di assegnamento composto (`+=`, `<<=`), di incremento (`++`, `--`), il condizionale `?:` e gli operatori **sui bit**: `&`, `|`, `^`, `~`, `<<`, `>>`. Questi ultimi sono essenziali per la programmazione di sistema: si usano per i permessi dei file, i flag dei protocolli, i registri delle periferiche e la crittografia (capitolo 1).

```c
#define LETTURA    0x4u           /* 100 in binario */
#define SCRITTURA  0x2u           /* 010 */
#define ESECUZIONE 0x1u           /* 001 */

unsigned permessi = LETTURA | SCRITTURA;    /* imposta due bit: 110 */
permessi &= ~SCRITTURA;                     /* azzera un bit: 100 */
if (permessi & LETTURA)                     /* verifica un bit */
    puts("leggibile");
uint32_t x = 0xDEADBEEF;
uint8_t secondo_byte = (x >> 8) & 0xFF;     /* 0xBE */
```

La precedenza degli operatori ha qualche sorpresa: `&` ha precedenza minore di `==`, quindi `if (flag & MASCHERA == 0)` significa `flag & (MASCHERA == 0)`. In caso di dubbio si usano le parentesi. Lo scorrimento a sinistra di un valore negativo, o di un numero di bit maggiore o uguale alla larghezza del tipo, è comportamento indefinito.

## Puntatori, array e stringhe

### I puntatori

Un **puntatore** è una variabile che contiene un indirizzo di memoria. L'operatore `&` restituisce l'indirizzo di un oggetto, l'operatore `*` (dereferenziazione) accede all'oggetto puntato. Il tipo del puntatore dice al compilatore come interpretare la memoria a quell'indirizzo e di quanto spostarsi nell'aritmetica dei puntatori: se `p` è un `int *`, `p + 1` punta all'intero successivo, cioè 4 byte più avanti.

```c
int x = 42;
int *p = &x;          /* p contiene l'indirizzo di x */
*p = 7;               /* modifica x attraverso p */
printf("%d %p\n", x, (void *)p);   /* 7 0x7ffd5c2a9b1c (per esempio) */

void scambia(int *a, int *b)       /* il C passa tutto per valore: */
{                                  /* per modificare le variabili del */
    int t = *a;                    /* chiamante si passano i loro indirizzi */
    *a = *b;
    *b = t;
}
```

Il valore speciale **`NULL`** (in C23 anche `nullptr`) indica un puntatore che non punta a nulla; dereferenziarlo è comportamento indefinito e di solito termina il programma con un errore di segmentazione. Un puntatore non inizializzato contiene un indirizzo casuale, ed è peggio di `NULL` perché può puntare a memoria valida e corromperla in silenzio. Il tipo **`void *`** è il puntatore generico, convertibile in qualsiasi altro puntatore a oggetto senza cast: è il tipo restituito da `malloc` e usato dalle funzioni generiche come `qsort` e `memcpy`.

Il qualificatore **`const`** documenta e fa verificare dal compilatore che cosa una funzione non modifica: `const char *s` è un puntatore a caratteri che non si possono modificare attraverso `s`, mentre `char *const s` è un puntatore che non si può spostare. Una funzione che riceve un `const char *` promette di non modificare la stringa del chiamante.

### Array e decadimento

Un **array** è una sequenza contigua di elementi dello stesso tipo, di dimensione fissata alla dichiarazione. Il C non memorizza la lunghezza degli array e non controlla gli indici: `a[10]` su un array di dieci elementi legge o scrive la memoria successiva, qualunque cosa contenga. È la radice dei *buffer overflow*.

In quasi tutte le espressioni il nome di un array **decade** in un puntatore al suo primo elemento: `a[i]` è per definizione `*(a + i)`. Per questo un array passato a una funzione arriva come semplice puntatore, e la funzione non ne conosce più la dimensione: va sempre passata a parte. L'operatore `sizeof` applicato a un array nella funzione in cui è dichiarato restituisce la dimensione totale in byte, ma applicato al parametro di una funzione restituisce la dimensione di un puntatore, un errore frequente.

```c
double media(const int *voti, size_t n)   /* "int voti[]" è la stessa cosa */
{
    if (n == 0)
        return 0.0;
    long somma = 0;
    for (size_t i = 0; i < n; i++)
        somma += voti[i];
    return (double)somma / n;
}

int voti[] = {28, 30, 24, 27};
size_t n = sizeof voti / sizeof voti[0];   /* 4: funziona solo qui */
printf("%.2f\n", media(voti, n));          /* 27.25 */
```

<figure>
<img src="fig/c13_puntatori.svg" alt="">
<figcaption>Figura – Un array di quattro <code>int</code> in memoria e un puntatore al suo primo elemento: <code>p + 2</code> si sposta di due interi, cioè di otto byte, e <code>p[4]</code> esce dall'array senza che il linguaggio lo impedisca.</figcaption>
</figure>

### Le stringhe

In C una **stringa** non è un tipo, ma una convenzione: un array di `char` terminato dal carattere nullo `'\0'`. La dichiarazione `char s[] = "ciao";` crea un array di cinque byte, quattro lettere più il terminatore, e `strlen(s)` restituisce 4 contando i caratteri fino al terminatore. Ogni funzione che lavora sulle stringhe deve trovare quel terminatore: se manca, continua a leggere la memoria successiva.

Le funzioni di `<string.h>` riflettono le scelte degli anni Settanta e molte sono pericolose. `strcpy` e `strcat` copiano senza sapere quanto è grande la destinazione; `strncpy` limita la copia ma non aggiunge il terminatore se la sorgente è troppo lunga; `gets`, che legge una riga senza alcun limite, è stata rimossa dallo standard nel 2011. Le alternative corrette sono `snprintf`, che non supera mai la dimensione indicata, termina sempre la stringa e restituisce la lunghezza che sarebbe servita, permettendo di rilevare il troncamento, e `fgets` per leggere una riga.

```c
char dest[16];
int n = snprintf(dest, sizeof dest, "%s-%d", nome, anno);
if (n < 0 || (size_t)n >= sizeof dest) {
    fprintf(stderr, "nome troppo lungo\n");    /* troncamento rilevato */
    return -1;
}
```

Un **letterale stringa** come `"ciao"` è memorizzato in una zona di sola lettura: `char *s = "ciao"; s[0] = 'C';` compila ma è comportamento indefinito, e di solito termina il programma. Il tipo corretto per un puntatore a un letterale è `const char *`.

### Puntatori a puntatori e a funzioni

Un puntatore può puntare a un altro puntatore: `char **argv` è un puntatore a un array di puntatori a stringhe, e una funzione che deve modificare un puntatore del chiamante (per esempio allocargli memoria) riceve un puntatore a puntatore. Un **puntatore a funzione** contiene l'indirizzo di una funzione e permette di passarla come argomento: è il meccanismo dei callback e della funzione di libreria `qsort`, che ordina un array qualsiasi ricevendo la funzione di confronto. Il capitolo 11 lo ha usato per costruire il polimorfismo a mano.

```c
static int confronta_int(const void *a, const void *b)
{
    int x = *(const int *)a, y = *(const int *)b;
    return (x > y) - (x < y);      /* evita l'overflow di x - y */
}

qsort(voti, n, sizeof voti[0], confronta_int);
```

Il confronto restituito come `x - y`, che si trova in molti esempi, è sbagliato: con valori grandi di segno opposto la sottrazione va in overflow e l'ordinamento diventa scorretto. La forma `(x > y) - (x < y)` restituisce −1, 0 o 1 senza rischi.

## La memoria di un programma C

### Le zone della memoria

Il sistema operativo assegna a ogni processo uno spazio di indirizzi virtuale (capitolo 2), che un programma C usa in zone distinte, ciascuna con una durata diversa degli oggetti che contiene:

- il **segmento di testo**, con il codice macchina, in sola lettura ed eseguibile;
- i **dati inizializzati** (`.data`) e **non inizializzati** (`.bss`, azzerati all'avvio), che contengono le variabili globali e le `static`, con durata pari a quella del programma; i letterali stringa stanno in una zona di sola lettura (`.rodata`);
- l'**heap**, da cui `malloc` alloca memoria a richiesta, che resta valida finché non viene liberata con `free`;
- lo **stack**, che contiene per ogni chiamata di funzione un *record di attivazione* con le variabili locali, i parametri, l'indirizzo di ritorno e i registri salvati, liberato automaticamente al ritorno.

<figure>
<img src="fig/c13_memoria.svg" alt="">
<figcaption>Figura – Lo spazio di indirizzi di un processo C su Linux: codice e dati in basso, l'heap che cresce verso l'alto, le librerie condivise, lo stack che cresce verso il basso con un record di attivazione per ogni chiamata in corso. Con l'ASLR le posizioni delle zone cambiano a ogni esecuzione.</figcaption>
</figure>

Restituire l'indirizzo di una variabile locale è un errore classico: al ritorno dalla funzione il suo record di attivazione viene riusato dalla chiamata successiva, e il puntatore restituito punta a memoria che contiene altro (un *dangling pointer*). Lo stack ha inoltre una dimensione limitata, tipicamente 8 MB su Linux e 1 MB su Windows: un array locale di milioni di elementi, o una ricorsione troppo profonda, lo esauriscono (*stack overflow*). Gli oggetti grandi, o di dimensione nota solo durante l'esecuzione, vanno nell'heap.

### Allocazione dinamica

Le funzioni di `<stdlib.h>` gestiscono l'heap. **`malloc(n)`** alloca `n` byte non inizializzati e ne restituisce l'indirizzo, oppure `NULL` se la memoria non è disponibile; **`calloc(k, n)`** alloca `k` elementi di `n` byte azzerati e controlla che la moltiplicazione non vada in overflow; **`realloc(p, n)`** ridimensiona un blocco, eventualmente spostandolo; **`free(p)`** lo restituisce al sistema. Ogni allocazione deve essere controllata e ogni blocco liberato esattamente una volta.

```c
/* legge numeri finché ce ne sono, raddoppiando la capacità quando serve */
int *leggi_numeri(FILE *f, size_t *quanti)
{
    size_t n = 0, capacita = 8;
    int *v = malloc(capacita * sizeof *v);
    if (v == NULL)
        return NULL;
    int x;
    while (fscanf(f, "%d", &x) == 1) {
        if (n == capacita) {
            int *nuovo = realloc(v, 2 * capacita * sizeof *v);
            if (nuovo == NULL) {        /* v è ancora valido: va liberato */
                free(v);
                return NULL;
            }
            v = nuovo;
            capacita *= 2;
        }
        v[n++] = x;
    }
    *quanti = n;
    return v;                           /* il chiamante dovrà chiamare free */
}
```

Due dettagli dell'esempio sono importanti. Il risultato di `realloc` va assegnato a una variabile temporanea: scrivere `v = realloc(v, ...)` perde l'unico riferimento al blocco originale se `realloc` fallisce, causando una perdita di memoria. E la funzione documenta chi possiede la memoria restituita: in C non esiste un meccanismo automatico, e la **proprietà** (*ownership*) di ogni blocco va stabilita per convenzione, nei commenti e nei nomi.

### Gli errori di memoria

Gli errori di gestione della memoria sono i più gravi del C, perché spesso non causano subito un crash ma corrompono in silenzio i dati, e sono sfruttabili da un attaccante.

- **Perdita di memoria** (*memory leak*): un blocco non più raggiungibile e mai liberato. In un programma che gira a lungo, come un server, la memoria usata cresce fino all'esaurimento.
- **Doppia liberazione** (*double free*): liberare due volte lo stesso blocco corrompe le strutture interne dell'allocatore, e un attaccante può sfruttarlo per scrivere in memoria a un indirizzo scelto.
- **Uso dopo la liberazione** (*use after free*): usare un puntatore a un blocco già liberato, che nel frattempo può essere stato riassegnato ad altro. È oggi una delle classi di vulnerabilità più sfruttate nei browser.
- **Accesso fuori dai limiti** (*out of bounds*): leggere o scrivere oltre la fine (o prima dell'inizio) di un blocco o di un array.
- **Lettura di memoria non inizializzata**: `malloc` non azzera la memoria, che può contenere dati precedenti, anche sensibili.

Una buona abitudine è assegnare `NULL` al puntatore subito dopo `free`: un secondo `free(NULL)` non fa nulla, e un uso successivo provoca un crash immediato invece di una corruzione silenziosa. Gli strumenti per trovare questi errori sono **Valgrind**, che esegue il programma in una macchina virtuale e controlla ogni accesso (lento, ma non richiede di ricompilare), e **AddressSanitizer**, che instrumenta il codice in compilazione ed è molto più veloce.

## Strutture, unioni ed enumerazioni

### Strutture

Una **struttura** raggruppa campi di tipi diversi in un unico oggetto. Si accede ai campi con il punto, o con la freccia attraverso un puntatore (`p->campo` equivale a `(*p).campo`). Le strutture si passano di solito per puntatore, per evitare di copiarle e per permettere alla funzione di modificarle; `typedef` dà un nome più breve al tipo.

```c
typedef struct {
    char nome[32];
    unsigned matricola;
    float media;
} Studente;

void stampa(const Studente *s)
{
    printf("%-10s %6u %5.2f\n", s->nome, s->matricola, s->media);
}

Studente classe[] = {
    {"Anna", 10234, 27.5f},
    {.nome = "Luca", .matricola = 10388},   /* inizializzatori designati */
};
```

### Allineamento e riempimento

Il processore accede alla memoria in modo più efficiente, e su alcune architetture solo, quando un oggetto di 4 byte sta a un indirizzo multiplo di 4, uno di 8 byte a un multiplo di 8, e così via. Il compilatore rispetta questo **allineamento** inserendo byte di **riempimento** (*padding*) tra i campi di una struttura e alla sua fine. La dimensione di una struttura dipende quindi dall'ordine dei campi: ordinarli dal più grande al più piccolo riduce lo spreco.

<figure>
<img src="fig/c13_padding.svg" alt="">
<figcaption>Figura – Due strutture con gli stessi campi in ordine diverso: con l'<code>int</code> tra due <code>char</code> servono sei byte di riempimento e la struttura occupa 12 byte; mettendo l'<code>int</code> per primo ne occupa 8.</figcaption>
</figure>

Il riempimento ha conseguenze anche per la sicurezza: i suoi byte non vengono inizializzati da un'assegnazione campo per campo, e copiare una struttura in un pacchetto di rete o verso lo spazio utente da parte di un kernel può rivelare il contenuto precedente della memoria. Per questo il codice dei kernel azzera le strutture con `memset` prima di riempirle. Per lo stesso motivo non si confrontano due strutture con `memcmp`, e non si scrive una struttura direttamente in un file da leggere su un'altra piattaforma: dimensioni, allineamento e ordine dei byte (capitolo 1) possono essere diversi. I formati binari si leggono e si scrivono byte per byte.

### Unioni, enumerazioni e campi di bit

Un'**unione** ha campi che condividono la stessa memoria: contiene un solo valore alla volta, e la sua dimensione è quella del campo più grande. Si usa con un campo che indica quale membro è valido (un'unione *etichettata*), per rappresentare valori di tipi alternativi come i token di un analizzatore lessicale o i nodi di un albero sintattico (capitolo 5): è l'antenato in C dei tipi algebrici del capitolo 11.

Un'**enumerazione** (`enum`) definisce costanti intere con un nome. In C sono semplici `int`: il compilatore non impedisce di assegnare valori fuori dall'elenco, ma con `-Wall` segnala uno `switch` che dimentica un caso. I **campi di bit** dichiarano campi di pochi bit dentro una struttura (`unsigned flag : 1;`); comodi in teoria, hanno una disposizione in memoria che dipende dal compilatore, e per i registri hardware e i protocolli si preferiscono le maschere esplicite viste nella sezione 13.2.

## Input, output e file

La libreria `<stdio.h>` gestisce l'input/output con flussi bufferizzati di tipo `FILE *`: `stdin`, `stdout` e `stderr` sono già aperti, gli altri si aprono con `fopen` e si chiudono con `fclose`. Le funzioni principali sono `printf` e `fprintf` per l'output formattato, `fgets` per leggere una riga, `fread` e `fwrite` per i dati binari, `fscanf` per l'input formattato. Ogni operazione può fallire, e il valore restituito va controllato: `fopen` restituisce `NULL` e imposta la variabile globale **`errno`**, il cui significato si stampa con `perror` o `strerror`.

```c
FILE *f = fopen(percorso, "r");
if (f == NULL) {
    perror(percorso);              /* es. "voti.txt: No such file or directory" */
    return EXIT_FAILURE;
}
char riga[256];
size_t n = 0;
while (fgets(riga, sizeof riga, f) != NULL) {
    if (strchr(riga, '\n') == NULL && !feof(f)) {
        fprintf(stderr, "riga %zu troppo lunga\n", n + 1);
        break;                     /* fgets ha troncato la riga */
    }
    n++;
}
fclose(f);
```

`scanf` e `atoi` sono comode ma insidiose: `scanf("%s", buf)` non ha limiti di lunghezza (va sempre scritta con una larghezza, `"%31s"`), e `atoi` restituisce 0 sia per la stringa `"0"` sia per una stringa non numerica, senza segnalare l'errore né l'overflow. Per convertire numeri letti dall'esterno si usano `strtol` e `strtoul`, controllando `errno` e il puntatore alla fine della parte convertita: il laboratorio del capitolo ne mostra l'uso corretto.

!!! sicurezza "La stringa di formato"
    Una chiamata come `printf(messaggio)`, in cui il messaggio viene dall'utente, è una vulnerabilità: se il messaggio contiene `%x` o `%s`, `printf` legge dallo stack argomenti che non esistono, rivelando memoria; con `%n`, che scrive il numero di caratteri stampati all'indirizzo indicato dall'argomento, un attaccante può scrivere in memoria. Queste **format string vulnerability** furono scoperte nel 1999–2000 e colpirono molti server dell'epoca. La forma corretta è sempre `printf("%s", messaggio)`; i compilatori la segnalano con `-Wformat-security`.

## Compilazione separata e preprocessore

### Header e collegamento

Un programma reale è diviso in più file. Ogni modulo ha un file **header** (`.h`) con le dichiarazioni pubbliche (tipi, prototipi delle funzioni, costanti) e un file sorgente (`.c`) con le definizioni. Gli header sono protetti contro l'inclusione multipla con le *include guard* o con `#pragma once`.

```c
/* pila.h - interfaccia pubblica di una pila di interi */
#ifndef PILA_H
#define PILA_H

#include <stdbool.h>
#include <stddef.h>

typedef struct Pila Pila;          /* tipo opaco: i campi sono nascosti */

Pila *pila_crea(size_t capacita);
bool  pila_inserisci(Pila *p, int valore);
bool  pila_estrai(Pila *p, int *valore);
void  pila_distruggi(Pila *p);

#endif
```

Il **tipo opaco** dell'esempio è la forma di incapsulamento del C: chi usa la pila conosce solo un puntatore a `Pila` e le funzioni per manipolarla, mentre la definizione della struttura è nel file `.c` e non si può modificare dall'esterno. Le funzioni e le variabili dichiarate **`static`** a livello di file hanno *collegamento interno*: sono visibili solo nel proprio file, ed è buona pratica dichiarare così tutto ciò che non fa parte dell'interfaccia. Una variabile globale condivisa tra file si definisce in un solo `.c` e si dichiara `extern` nell'header.

Per compilare un progetto di più file si usa **make**, che legge un `Makefile` con le regole di costruzione e ricompila solo i file modificati, oppure, nei progetti più grandi e multipiattaforma, **CMake**, che genera i file di costruzione per make, Ninja o Visual Studio (capitolo 14).

```text
CC      = gcc
CFLAGS  = -std=c11 -Wall -Wextra -Wpedantic -O2 -g
OGGETTI = main.o pila.o

calcolatrice: $(OGGETTI)
	$(CC) $(CFLAGS) -o $@ $(OGGETTI)

%.o: %.c pila.h
	$(CC) $(CFLAGS) -c $<

clean:
	rm -f calcolatrice $(OGGETTI)
```

### Le macro

Il preprocessore lavora sul testo, senza conoscere il linguaggio, e le **macro** con parametri sono una fonte classica di errori. La macro `#define QUADRATO(x) x * x` applicata a `QUADRATO(a + 1)` produce `a + 1 * a + 1`; servono le parentesi attorno a ogni parametro e all'intera espressione. Anche con le parentesi, `QUADRATO(i++)` incrementa `i` due volte. Nel C moderno le costanti si definiscono con `enum` o, in C23, con `constexpr`, e le piccole funzioni con `static inline`, che il compilatore espande come una macro ma con il controllo dei tipi e una sola valutazione degli argomenti. Le macro restano utili per la compilazione condizionale (`#ifdef _WIN32`), per le asserzioni e per pochi altri casi.

## Il comportamento indefinito

Lo standard C distingue il comportamento *definito dall'implementazione* (per esempio la dimensione di `int`, che ogni compilatore deve documentare) dal **comportamento indefinito** (*undefined behavior*, UB): situazioni per cui lo standard non impone nulla, e il programma può fare qualsiasi cosa, compreso funzionare correttamente fino al giorno in cui si cambia compilatore o livello di ottimizzazione. Lo standard elenca circa duecento casi; i più comuni sono:

- l'accesso fuori dai limiti di un array e la dereferenziazione di un puntatore nullo o non valido;
- l'overflow degli interi con segno e la divisione per zero;
- l'uso di una variabile non inizializzata;
- lo scorrimento di bit di una quantità negativa o maggiore della larghezza del tipo;
- la modifica di un oggetto due volte senza un punto di sequenza, come in `i = i++ + 1`;
- l'accesso a un oggetto attraverso un puntatore di tipo incompatibile (*strict aliasing*).

Il comportamento indefinito esiste per permettere ottimizzazioni: il compilatore può assumere che non si verifichi mai. Le conseguenze però possono essere sorprendenti, e pericolose. Il controllo dell'esempio seguente, scritto per evitare l'overflow, viene eliminato dal compilatore con le ottimizzazioni attive: poiché l'overflow di un `int` "non può accadere", `x + 1 < x` è sempre falso.

```c
int incrementa(int x)
{
    if (x + 1 < x)       /* tentativo sbagliato di rilevare l'overflow */
        return x;        /* con -O2 il compilatore elimina questo ramo */
    return x + 1;
}

/* versione corretta: si controlla prima di eseguire l'operazione */
int incrementa_sicuro(int x)
{
    return x == INT_MAX ? x : x + 1;
}
```

Allo stesso modo, se un puntatore viene dereferenziato e solo dopo confrontato con `NULL`, il compilatore può eliminare il confronto, perché "se fosse stato nullo il programma avrebbe già avuto comportamento indefinito". Nel 2009 questo meccanismo rese sfruttabile una vulnerabilità del kernel Linux nel driver TUN. Le difese sono i controlli scritti prima delle operazioni, gli avvisi del compilatore, il sanitizer `-fsanitize=undefined` durante i test e, per l'aritmetica, le funzioni con controllo dell'overflow come `__builtin_add_overflow` di GCC e Clang, standardizzate in C23 come `ckd_add`, `ckd_sub` e `ckd_mul` nell'header `<stdckdint.h>`.

## Il C e la sicurezza

### Il buffer overflow

Il **buffer overflow sullo stack** è la vulnerabilità che ha definito la sicurezza informatica per trent'anni. Quando una funzione copia dati in un array locale senza controllarne la lunghezza, i byte in eccesso sovrascrivono ciò che si trova dopo l'array nel record di attivazione: altre variabili locali, il puntatore di frame salvato e l'**indirizzo di ritorno**. Al termine della funzione il processore salta all'indirizzo di ritorno, ora scelto dall'attaccante, che può dirottare l'esecuzione verso codice proprio o, con le tecniche moderne, verso frammenti di codice già presenti nel programma (*return-oriented programming*, capitolo 31).

```c
void saluta(const char *nome)
{
    char buffer[16];
    strcpy(buffer, nome);    /* nessun controllo: un nome di 40 byte */
    printf("Ciao %s\n", buffer);   /* sovrascrive l'indirizzo di ritorno */
}
```

<figure>
<img src="fig/c13_overflow.svg" alt="">
<figcaption>Figura – Il record di attivazione di <code>saluta</code> prima e dopo una copia di 40 byte in un buffer di 16: i dati in eccesso superano il canary e sovrascrivono il frame pointer salvato e l'indirizzo di ritorno.</figcaption>
</figure>

!!! storia "Dal worm di Morris a Heartbleed"
    Il 2 novembre 1988 Robert Tappan Morris, studente alla Cornell, lanciò un programma che si propagava da sé su Internet; tra le sue tecniche c'era un buffer overflow nel servizio `fingerd`, che leggeva la richiesta con `gets`. Un errore nel meccanismo di propagazione lo fece replicare molto più del previsto e rese inutilizzabili migliaia di computer, circa un decimo della rete di allora; da quell'episodio nacque il primo CERT. Nel 1996 l'articolo "Smashing the Stack for Fun and Profit" di Aleph One, sulla rivista Phrack, rese la tecnica nota a tutti. Nel 2014 la vulnerabilità **Heartbleed** di OpenSSL mostrò che anche una semplice *lettura* oltre i limiti può essere devastante: il server copiava nella risposta tanti byte quanti il client dichiarava di aver inviato, senza verificarlo, e restituiva fino a 64 KB della propria memoria, con chiavi private, password e cookie di sessione.

### Le mitigazioni

Poiché eliminare tutti gli errori da milioni di righe di C è impossibile, compilatori e sistemi operativi aggiungono difese che rendono lo sfruttamento più difficile, senza correggere l'errore (capitolo 31):

- lo **stack canary** (`-fstack-protector-strong`): un valore casuale posto prima dell'indirizzo di ritorno e controllato prima del ritorno; se è cambiato, il programma termina;
- il bit **NX** o **DEP**: lo stack e l'heap non sono eseguibili, per cui il codice iniettato non può essere eseguito;
- l'**ASLR**: le posizioni di stack, heap, librerie e, con gli eseguibili **PIE** (`-fPIE -pie`), del programma stesso cambiano a ogni esecuzione, e l'attaccante non conosce gli indirizzi a cui saltare;
- **`_FORTIFY_SOURCE`**: con `-D_FORTIFY_SOURCE=2` o `3` e l'ottimizzazione attiva, le chiamate a `memcpy`, `strcpy`, `sprintf` e simili su buffer di dimensione nota vengono sostituite con versioni che controllano i limiti;
- **RELRO** (`-Wl,-z,relro,-z,now`): le tabelle usate per chiamare le funzioni delle librerie dinamiche diventano di sola lettura dopo il caricamento;
- la **Control-Flow Integrity** e i meccanismi hardware come Intel CET e ARM PAC, che verificano che salti e ritorni vadano verso destinazioni legittime.

Le distribuzioni Linux moderne compilano i propri pacchetti con quasi tutte queste opzioni, e lo strumento `checksec` mostra quali sono attive in un eseguibile. Nessuna è una garanzia: gli attaccanti le aggirano combinando più vulnerabilità, per esempio una lettura fuori dai limiti che rivela un indirizzo e annulla l'ASLR.

### Scrivere C più sicuro

Le regole pratiche per scrivere C robusto si possono riassumere così.

- Compilare con tutti gli avvisi attivi e trattarli come errori; usare gli analizzatori statici (`clang --analyze`, `cppcheck`, l'analizzatore di GCC con `-fanalyzer`, CodeQL).
- Eseguire tutti i test con AddressSanitizer e UndefinedBehaviorSanitizer, e sottoporre ogni funzione che elabora dati esterni al **fuzzing** con libFuzzer o AFL++, che genera milioni di input mutati alla ricerca di crash (capitolo 31).
- Passare sempre la dimensione insieme a ogni buffer; preferire `snprintf`, `fgets`, `strtol`; non usare mai `gets`, `strcpy` su dati esterni, `sprintf`, `atoi`.
- Controllare ogni valore restituito, in particolare di `malloc`, `realloc`, `fopen` e delle funzioni di input; controllare l'overflow nei calcoli delle dimensioni, specialmente nelle moltiplicazioni `n * sizeof(elemento)`.
- Cancellare i dati sensibili con `memset_explicit` (C23) o `explicit_bzero`, perché un semplice `memset` prima di `free` può essere eliminato dal compilatore come inutile.
- Seguire uno standard di codifica: lo **SEI CERT C** per il software generale, il **MISRA C** per i sistemi critici dell'automotive, dell'aerospazio e dei dispositivi medici (capitolo 41).

Per il codice nuovo esposto a dati non fidati, agenzie come la NSA e la CISA raccomandano dal 2022 di valutare i linguaggi sicuri per la memoria, come Rust (capitolo 11). Il C resterà però per decenni nei sistemi esistenti, nei microcontrollori e nei kernel, e saperlo leggere, scrivere e analizzare con attenzione resta una competenza fondamentale, tanto per chi sviluppa quanto per chi cerca vulnerabilità.

## !Riepilogo

- Il C nasce con Unix e resta il linguaggio dei sistemi operativi, dell'embedded e delle librerie di base; lo standard si è evoluto da C89 a C23.
- Un programma passa per preprocessore, compilatore, assemblatore e linker; gli avvisi del compilatore e i sanitizer vanno usati sempre.
- Le dimensioni dei tipi interi dipendono dalla piattaforma: per i formati esterni si usano i tipi di `<stdint.h>` e `size_t` per le dimensioni. Le conversioni tra interi con e senza segno producono errori sottili.
- I puntatori contengono indirizzi; gli array decadono in puntatori e non conoscono la propria lunghezza; le stringhe sono array terminati da `'\0'`.
- Ogni allocazione con `malloc`, `calloc` o `realloc` va controllata e liberata esattamente una volta; perdite, doppie liberazioni, usi dopo la liberazione e accessi fuori dai limiti sono gli errori più gravi.
- Le strutture contengono byte di riempimento dovuti all'allineamento; le unioni condividono la memoria; i tipi opachi realizzano l'incapsulamento.
- I programmi si dividono in header e sorgenti, con `static` per ciò che è privato e make o CMake per la costruzione; le macro vanno usate con parsimonia.
- Il comportamento indefinito permette al compilatore di eliminare controlli scritti male: i controlli vanno fatti prima delle operazioni.
- Buffer overflow, format string e overflow interi sono le vulnerabilità tipiche del C; canary, NX, ASLR, FORTIFY_SOURCE e RELRO le rendono più difficili da sfruttare, ma non le eliminano.
- Sanitizer, Valgrind, analisi statica e fuzzing sono gli strumenti per trovare gli errori prima degli attaccanti.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Descrivi le quattro fasi della compilazione e indica per ciascuna l'opzione di <code>gcc</code> che si ferma dopo di essa.</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Quanto vale <code>sizeof(long)</code> su Linux a 64 bit e su Windows a 64 bit? Quale tipo usi per un campo di 16 bit senza segno in un'intestazione di protocollo?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Che cosa stampa questo frammento? Perché il ciclo non termina?</p>

```c
unsigned int n = 0;
n--;
printf("%u\n", n);
for (size_t i = 3; i >= 0; i--)
    printf("%zu\n", i);
```

<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Perché <code>-1 < 1u</code> è falso? Quale opzione del compilatore lo segnala?</p>
<p class="esercizio"><span class="liv">◆</span> <b>5.</b> Dato <code>int v[5]</code> all'indirizzo 0x1000 con <code>int</code> di 4 byte, quanto valgono <code>v + 3</code>, <code>&v[4]</code> e <code>sizeof v</code>? Che cosa restituisce <code>sizeof</code> sullo stesso array ricevuto come parametro di una funzione?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Trova gli errori in questa funzione.</p>

```c
char *saluto(const char *nome)
{
    char buf[32];
    sprintf(buf, "Ciao %s", nome);
    return buf;
}
```

<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Perché <code>p = realloc(p, n)</code> è sbagliato? Scrivi la forma corretta.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Calcola la dimensione di <code>struct { char a; double b; char c; int d; }</code> su x86-64 e proponi un ordine dei campi che la riduca.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Con <code>#define DOPPIO(x) x + x</code>, quanto vale <code>3 * DOPPIO(2)</code>? Correggi la macro, e spiega perché una funzione <code>static inline</code> è comunque preferibile.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>10.</b> Perché il compilatore può eliminare il controllo <code>if (x + 1 < x)</code> quando <code>x</code> è un <code>int</code>, ma non quando è un <code>unsigned</code>? Riscrivi il controllo in modo corretto per entrambi.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Una funzione alloca <code>malloc(n * sizeof(struct record))</code> con <code>n</code> letto da un file. Quale vulnerabilità è possibile se <code>n</code> è molto grande? Come la eviti?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Spiega perché <code>printf(input_utente)</code> è una vulnerabilità e che cosa può fare un attaccante con <code>%x</code> e <code>%n</code>.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Per ciascuna mitigazione (canary, NX, ASLR, FORTIFY_SOURCE, RELRO) indica quale fase di un attacco con buffer overflow ostacola.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> Heartbleed era una lettura fuori dai limiti, non una scrittura. Perché è stata comunque tra le vulnerabilità più gravi di sempre? Quale controllo mancava?</p>

## !Laboratorio di programmazione

### Una tabella hash per contare le parole

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆</span> Conta la frequenza delle parole lette dallo standard input con una tabella hash a liste di trabocco che si ridimensiona automaticamente, e mostra le cinque più frequenti. Verifica l'assenza di errori di memoria con AddressSanitizer e Valgrind.</p>

Il programma mette insieme quasi tutti gli strumenti del capitolo: strutture e puntatori, allocazione dinamica con controllo di ogni chiamata, una funzione di hash (FNV-1a, capitolo 4), il ridimensionamento con il fattore di carico, `qsort` con una funzione di confronto e la liberazione ordinata di ogni blocco.

```c
/* parole.c - frequenza delle parole con una tabella hash a liste di trabocco */
#include <ctype.h>
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

typedef struct Voce {
    char *parola;
    size_t conteggio;
    struct Voce *succ;
} Voce;

typedef struct {
    Voce **secchi;
    size_t n_secchi, n_voci;
} Tabella;

static uint64_t fnv1a(const char *s)        /* hash FNV-1a a 64 bit */
{
    uint64_t h = 14695981039346656037u;
    for (; *s; s++) {
        h ^= (unsigned char)*s;
        h *= 1099511628211u;
    }
    return h;
}

static char *copia(const char *s)
{
    size_t n = strlen(s) + 1;
    char *c = malloc(n);
    if (c != NULL)
        memcpy(c, s, n);
    return c;
}

static int ridimensiona(Tabella *t)
{
    size_t nuovi = t->n_secchi * 2;
    Voce **s = calloc(nuovi, sizeof *s);
    if (s == NULL)
        return -1;
    for (size_t i = 0; i < t->n_secchi; i++) {
        Voce *v = t->secchi[i];
        while (v != NULL) {                 /* sposta ogni voce nel nuovo secchio */
            Voce *succ = v->succ;
            size_t j = fnv1a(v->parola) % nuovi;
            v->succ = s[j];
            s[j] = v;
            v = succ;
        }
    }
    free(t->secchi);
    t->secchi = s;
    t->n_secchi = nuovi;
    return 0;
}

static int aggiungi(Tabella *t, const char *parola)
{
    size_t i = fnv1a(parola) % t->n_secchi;
    for (Voce *v = t->secchi[i]; v != NULL; v = v->succ)
        if (strcmp(v->parola, parola) == 0) {
            v->conteggio++;
            return 0;
        }
    Voce *v = malloc(sizeof *v);
    if (v == NULL || (v->parola = copia(parola)) == NULL) {
        free(v);
        return -1;
    }
    v->conteggio = 1;
    v->succ = t->secchi[i];
    t->secchi[i] = v;
    if (++t->n_voci > t->n_secchi * 3 / 4)  /* fattore di carico massimo 0,75 */
        return ridimensiona(t);
    return 0;
}

static void distruggi(Tabella *t)
{
    for (size_t i = 0; i < t->n_secchi; i++)
        for (Voce *v = t->secchi[i]; v != NULL;) {
            Voce *succ = v->succ;
            free(v->parola);
            free(v);
            v = succ;
        }
    free(t->secchi);
}

static int per_conteggio(const void *a, const void *b)
{
    const Voce *x = *(const Voce *const *)a, *y = *(const Voce *const *)b;
    if (x->conteggio != y->conteggio)
        return (x->conteggio < y->conteggio) - (x->conteggio > y->conteggio);
    return strcmp(x->parola, y->parola);
}

int main(void)
{
    Tabella t = {calloc(16, sizeof(Voce *)), 16, 0};
    if (t.secchi == NULL)
        return EXIT_FAILURE;
    char parola[64];
    size_t len = 0;
    int c, esito = EXIT_SUCCESS;
    do {                                    /* parole: lettere ASCII, minuscole */
        c = getchar();
        if (c != EOF && isalpha(c)) {
            if (len < sizeof parola - 1)    /* tronca le parole troppo lunghe */
                parola[len++] = (char)tolower(c);
        } else if (len > 0) {
            parola[len] = '\0';
            len = 0;
            if (aggiungi(&t, parola) != 0) {
                esito = EXIT_FAILURE;
                break;
            }
        }
    } while (c != EOF);

    Voce **elenco = malloc(t.n_voci * sizeof *elenco);
    if (elenco != NULL && esito == EXIT_SUCCESS) {
        size_t k = 0;
        for (size_t i = 0; i < t.n_secchi; i++)
            for (Voce *v = t.secchi[i]; v != NULL; v = v->succ)
                elenco[k++] = v;
        qsort(elenco, k, sizeof *elenco, per_conteggio);
        for (size_t i = 0; i < k && i < 5; i++)
            printf("%-12s %zu\n", elenco[i]->parola, elenco[i]->conteggio);
        printf("%zu parole distinte, %zu secchi\n", t.n_voci, t.n_secchi);
    }
    free(elenco);
    distruggi(&t);
    return esito;
}
```

Si compila due volte: con i sanitizer per lo sviluppo e normalmente per la verifica con Valgrind. Applicato al testo di questo capitolo:

```text
$ gcc -std=c11 -Wall -Wextra -Wpedantic -fsanitize=address,undefined -g -O1 \
      -o parole parole.c
$ ./parole < capitolo13.md
di           111
e            95
un           71
il           60
con          52
1037 parole distinte, 2048 secchi
$ gcc -std=c11 -Wall -Wextra -O2 -g -o parole parole.c
$ valgrind --leak-check=full ./parole < capitolo13.md
...
==499== All heap blocks were freed -- no leaks are possible
==499== ERROR SUMMARY: 0 errors from 0 contexts (suppressed: 0 from 0)
```

Estensioni: gestire le parole con lettere accentate leggendo il testo in UTF-8 (capitolo 1); escludere un elenco di parole frequenti ("di", "e", "il"); misurare la lunghezza media delle liste di trabocco al variare del fattore di carico; provare a togliere una `free` e osservare il rapporto di Valgrind.

### Convertire numeri senza sorprese

<p class="esercizio"><span class="lang">C</span><span class="liv">◆</span> Scrivi una funzione che converta una stringa in un intero compreso in un intervallo, rifiutando ogni input non valido, e confrontala con <code>atoi</code>.</p>

```c
/* numeri.c - conversione rigorosa di testo in intero con strtol */
#include <errno.h>
#include <limits.h>
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>

/* converte s in un int compreso tra min e max; restituisce false se s non è
   un numero intero valido, se contiene altro dopo il numero o se è fuori
   intervallo. In caso di successo scrive il risultato in *out. */
static bool leggi_int(const char *s, int min, int max, int *out)
{
    char *fine;
    errno = 0;
    long v = strtol(s, &fine, 10);
    if (fine == s)                      /* nessuna cifra */
        return false;
    while (*fine == ' ' || *fine == '\n')
        fine++;
    if (*fine != '\0')                  /* caratteri in più, es. "12abc" */
        return false;
    if (errno == ERANGE || v < min || v > max)
        return false;                   /* fuori da long o da [min, max] */
    *out = (int)v;
    return true;
}

int main(void)
{
    const char *prove[] = {"28", "  30 ", "-5", "12abc", "", "abc",
                           "99999999999999999999", "2147483648", "18"};
    for (size_t i = 0; i < sizeof prove / sizeof prove[0]; i++) {
        int voto;
        if (leggi_int(prove[i], 18, 30, &voto))
            printf("%-24s -> voto %d\n", prove[i], voto);
        else
            printf("%-24s -> rifiutato (atoi darebbe %d)\n", prove[i],
                   atoi(prove[i]));
    }
    return 0;
}
```

```text
28                       -> voto 28
  30                     -> voto 30
-5                       -> rifiutato (atoi darebbe -5)
12abc                    -> rifiutato (atoi darebbe 12)
                         -> rifiutato (atoi darebbe 0)
abc                      -> rifiutato (atoi darebbe 0)
99999999999999999999     -> rifiutato (atoi darebbe -1)
2147483648               -> rifiutato (atoi darebbe -2147483648)
18                       -> voto 18
```

`atoi` accetta tutto e non segnala nulla: trasforma `"12abc"` in 12, una stringa vuota in 0 e, per i valori fuori intervallo, ha comportamento indefinito (qui restituisce valori senza senso). `strtol` invece dice dove si è fermata e imposta `errno` a `ERANGE` in caso di overflow, permettendo di rifiutare ogni caso dubbio. È lo schema da usare per qualsiasi numero che arrivi da un file, da un argomento o dalla rete.

### Trovare un bug con il fuzzing

<p class="esercizio"><span class="lang">C</span><span class="lang">Python</span><span class="liv">◆◆◆</span> Scrivi in C un lettore di record binari tipo-lunghezza-valore, compilalo con AddressSanitizer e scrivi in Python un piccolo fuzzer a mutazione che cerchi automaticamente gli input che lo fanno andare in crash.</p>

Il formato TLV (*type-length-value*) è usato ovunque: nei certificati X.509 (codifica DER), in molti protocolli di rete, nei formati dei file multimediali. Il lettore è scritto in due versioni, selezionate con il preprocessore: quella "buggata" si fida della lunghezza dichiarata nel record, esattamente come OpenSSL prima di Heartbleed.

```c
/* tlv.c - legge record tipo-lunghezza-valore da un file binario */
#include <stdint.h>
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define MAX_VALORE 64

/* formato di un record: 1 byte di tipo, 2 byte di lunghezza (big endian),
   poi "lunghezza" byte di valore */
static int analizza(const uint8_t *dati, size_t n)
{
    size_t pos = 0;
    int record = 0;
    while (pos < n) {
        if (n - pos < 3) {
            fprintf(stderr, "intestazione incompleta a %zu\n", pos);
            return -1;
        }
        uint8_t tipo = dati[pos];
        size_t lung = (size_t)dati[pos + 1] << 8 | dati[pos + 2];
        pos += 3;
#ifndef VERSIONE_BUGGATA
        if (lung > n - pos || lung > MAX_VALORE) {   /* i due controlli */
            fprintf(stderr, "record %d: lunghezza %zu non valida\n", record, lung);
            return -1;
        }
#endif
        char valore[MAX_VALORE + 1];
        memcpy(valore, dati + pos, lung);
        valore[lung] = '\0';
        if (tipo == 1)
            printf("nome: %s\n", valore);
        else if (tipo == 2)
            printf("valore di %zu byte\n", lung);
        pos += lung;
        record++;
    }
    return record;
}

int main(int argc, char *argv[])
{
    if (argc != 2) {
        fprintf(stderr, "uso: %s file\n", argv[0]);
        return 2;
    }
    FILE *f = fopen(argv[1], "rb");
    if (f == NULL) {
        perror(argv[1]);
        return 2;
    }
    static uint8_t dati[1 << 16];
    size_t n = fread(dati, 1, sizeof dati, f);
    fclose(f);
    int r = analizza(dati, n);
    if (r < 0)
        return 1;
    printf("%d record\n", r);
    return 0;
}
```

Il fuzzer parte da alcuni input validi (i *semi*) e li modifica a caso: cambia byte, inserisce valori "interessanti" come 0, 0x7F e 0xFF, aggiunge byte casuali, tronca. Ogni input viene passato al programma, e un rapporto di AddressSanitizer o una terminazione per segnale indicano un crash; l'input responsabile viene salvato per riprodurre l'errore.

```python
"""Fuzzer a mutazione minimale per il lettore TLV compilato con AddressSanitizer."""
import random
import subprocess
import sys
import tempfile
from pathlib import Path

SEMI = [
    bytes([1, 0, 4]) + b"Anna" + bytes([2, 0, 3]) + b"\x01\x02\x03",
    bytes([1, 0, 0]),
]


def muta(dati: bytes, rng: random.Random) -> bytes:
    b = bytearray(dati)
    for _ in range(rng.randint(1, 4)):
        scelta = rng.random()
        if scelta < 0.4 and b:                      # cambia un byte a caso
            b[rng.randrange(len(b))] = rng.randrange(256)
        elif scelta < 0.6 and b:                    # usa un valore "interessante"
            b[rng.randrange(len(b))] = rng.choice([0, 1, 0x7F, 0x80, 0xFF])
        elif scelta < 0.8:                          # inserisce byte casuali
            pos = rng.randrange(len(b) + 1)
            b[pos:pos] = rng.randbytes(rng.randint(1, 8))
        elif b:                                     # tronca
            del b[rng.randrange(len(b)):]
    return bytes(b)


def main(programma: str, tentativi: int = 5000, seme: int = 1) -> None:
    rng = random.Random(seme)              # seme fisso: risultati riproducibili
    with tempfile.TemporaryDirectory() as cartella:
        f = Path(cartella) / "input.bin"
        for i in range(1, tentativi + 1):
            dati = muta(rng.choice(SEMI), rng)
            f.write_bytes(dati)
            r = subprocess.run([programma, str(f)], capture_output=True,
                               text=True, errors="replace", timeout=10)
            if "AddressSanitizer" in r.stderr or r.returncode < 0:
                Path("crash.bin").write_bytes(dati)
                righe = [l for l in r.stderr.splitlines() if "ERROR" in l]
                print(f"crash al tentativo {i}: {dati.hex(' ')}")
                motivo = righe[0].split("ERROR: ")[-1] if righe else r.stderr
                print(motivo.split(" on ")[0])
                return
    print(f"nessun crash in {tentativi} tentativi")


if __name__ == "__main__":
    main(sys.argv[1])
```

```text
$ gcc -std=c11 -Wall -Wextra -g -O1 -U_FORTIFY_SOURCE \
      -fsanitize=address,undefined -DVERSIONE_BUGGATA -o tlv_bug tlv.c
$ python3 fuzz.py ./tlv_bug
crash al tentativo 2: 43 3d 2e 44 fe d8 b6 b8 01
AddressSanitizer: stack-buffer-overflow
$ gcc -std=c11 -Wall -Wextra -g -O1 -fsanitize=address,undefined -o tlv tlv.c
$ python3 fuzz.py ./tlv
nessun crash in 5000 tentativi
```

L'input trovato dichiara un record di tipo 0x43 lungo 0x3D2E, cioè 15 662 byte, in un file di nove: la versione difettosa copia 15 662 byte in un array di 65. L'opzione `-U_FORTIFY_SOURCE` serve solo a far intervenire AddressSanitizer: su Ubuntu e altre distribuzioni `_FORTIFY_SOURCE` è attivo per impostazione predefinita e fermerebbe il programma con il messaggio `buffer overflow detected`. I fuzzer professionali come libFuzzer e AFL++ sono molto più efficaci di questo esempio perché misurano quali parti del codice ogni input raggiunge (*coverage-guided fuzzing*) e conservano gli input che ne esplorano di nuove; con il progetto OSS-Fuzz, Google li esegue di continuo su più di mille progetti open source e ha trovato decine di migliaia di bug.

### Un buffer overflow e le sue mitigazioni

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆</span> Compila lo stesso programma vulnerabile con mitigazioni diverse e osserva come cambia il comportamento con un input di 40 caratteri in un buffer di 16.</p>

```c
/* saluta.c - un buffer overflow sullo stack, da studiare (non da imitare) */
#include <stdio.h>
#include <string.h>

static void saluta(const char *nome)
{
    char buffer[16];
    strcpy(buffer, nome);                   /* nessun controllo della lunghezza */
    printf("Ciao %s\n", buffer);
}

static void saluta_sicuro(const char *nome)
{
    char buffer[16];
    int n = snprintf(buffer, sizeof buffer, "%s", nome);
    if (n < 0 || (size_t)n >= sizeof buffer)
        fprintf(stderr, "nome troncato (%d caratteri)\n", n);
    printf("Ciao %s\n", buffer);
}

int main(int argc, char *argv[])
{
    if (argc != 3)
        return 2;
    if (strcmp(argv[1], "sicuro") == 0)
        saluta_sicuro(argv[2]);
    else
        saluta(argv[2]);
    return 0;
}
```

```text
$ A40=$(python3 -c "print('A' * 40)")
$ gcc -O0 -g -fno-stack-protector -U_FORTIFY_SOURCE -o s_nulla saluta.c
$ ./s_nulla x "$A40"
Ciao AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
Segmentation fault                  # il ritorno salta a 0x4141414141414141
$ gcc -O0 -g -fstack-protector-strong -U_FORTIFY_SOURCE -o s_canary saluta.c
$ ./s_canary x "$A40"
*** stack smashing detected ***: terminated
$ gcc -O2 -g -D_FORTIFY_SOURCE=2 -o s_fort saluta.c
$ ./s_fort x "$A40"
*** buffer overflow detected ***: terminated
$ gcc -O1 -g -U_FORTIFY_SOURCE -fsanitize=address -o s_asan saluta.c
$ ./s_asan x "$A40"
==10600==ERROR: AddressSanitizer: stack-buffer-overflow on address 0x7f9e7ac00050
WRITE of size 41 at 0x7f9e7ac00050 thread T0
    #0 ... in strcpy
    #1 ... in saluta saluta.c:8
$ ./s_fort sicuro "$A40"
nome troncato (40 caratteri)
Ciao AAAAAAAAAAAAAAA
```

Senza protezioni il programma termina con un errore di segmentazione, perché l'indirizzo di ritorno è stato sovrascritto con i byte 0x41 (la lettera A): un attaccante, al posto delle A, scriverebbe un indirizzo scelto da lui. Il canary rileva la corruzione al ritorno dalla funzione, FORTIFY_SOURCE la impedisce già nella chiamata a `strcpy`, perché conosce la dimensione del buffer; AddressSanitizer indica il punto esatto e la dimensione della scrittura (41 byte: 40 caratteri più il terminatore). Solo la versione con `snprintf` è corretta: le altre sono reti di sicurezza.

Estensioni: usare `checksec` o `readelf` per verificare le protezioni di ciascun eseguibile; osservare con `gdb` il contenuto dello stack prima e dopo `strcpy` nella versione senza protezioni; ripetere con un nome di 20 caratteri e spiegare perché il comportamento cambia.

## !Progetto del capitolo

!!! progetto "Progetto: una libreria di stringhe dinamiche sicura"
    **Obiettivo.** Realizzare in C11 una piccola libreria di stringhe dinamiche, sicura e completamente testata, da usare al posto delle funzioni di `<string.h>` nei progetti degli anni successivi.

    **Requisiti funzionali.**

    1. Un tipo opaco `Stringa` che memorizza lunghezza, capacità e dati, sempre terminati da `'\0'` per l'interoperabilità con le funzioni standard.
    2. Funzioni per creare, copiare, concatenare (anche con formato, in stile `snprintf`), estrarre sottostringhe, cercare, sostituire, dividere secondo un separatore, confrontare e distruggere.
    3. Crescita geometrica della capacità, con controllo dell'overflow di ogni calcolo di dimensione (`ckd_add` o `__builtin_add_overflow`).
    4. Gestione degli errori coerente: ogni funzione che può fallire restituisce un codice d'errore e non lascia mai la stringa in uno stato non valido.
    5. Un programma di esempio che legge un file di configurazione `chiave = valore` usando solo la libreria.

    **Requisiti di qualità.** Header documentato con la proprietà di ogni puntatore; `Makefile` con i bersagli `test`, `asan` e `clean`; almeno trenta test unitari; zero avvisi con `-Wall -Wextra -Wpedantic -Werror`; zero errori con AddressSanitizer, UBSan e Valgrind; un fuzzer (libFuzzer o lo script Python del laboratorio adattato) eseguito per almeno dieci minuti sulla funzione che divide le stringhe.

    **Collegamento con la sicurezza.** Una relazione che confronti la libreria con le funzioni standard su cinque errori tipici (overflow della destinazione, terminatore mancante, troncamento silenzioso, overflow della dimensione, uso dopo la liberazione) e spieghi come il progetto li rende impossibili o li rileva.

    **Valutazione suggerita.** Correttezza e completezza (35%), test e fuzzing (30%), qualità e documentazione (20%), relazione (15%).

## !Soluzioni degli esercizi di teoria

1. Preelaborazione (`-E`), compilazione in assembly (`-S`), assemblaggio in file oggetto (`-c`), collegamento in eseguibile (nessuna opzione: è l'ultima fase).
2. 8 byte su Linux a 64 bit, 4 su Windows a 64 bit. Per un campo di protocollo si usa `uint16_t`, ricordando di convertire l'ordine dei byte con `ntohs` (capitolo 8).
3. Stampa 4294967295 (con un `unsigned int` di 32 bit: l'aritmetica è modulare), poi 3, 2, 1, 0 e infine numeri enormi senza fine: dopo lo zero `i--` riporta `i` al massimo valore di `size_t`, e la condizione `i >= 0` è sempre vera per un tipo senza segno. Il compilatore lo segnala con `-Wextra` (`-Wtype-limits`).
4. Nelle conversioni aritmetiche usuali l'operando con segno viene convertito al tipo senza segno: −1 diventa 4 294 967 295, che non è minore di 1. Lo segnala `-Wsign-compare`, attivo con `-Wextra`.
5. `v + 3` vale 0x100C, `&v[4]` vale 0x1010, `sizeof v` vale 20. Come parametro l'array è un puntatore, e `sizeof` restituisce 8 su un sistema a 64 bit.
6. `sprintf` non controlla la lunghezza: un nome di più di 26 caratteri supera il buffer (overflow sullo stack). La funzione restituisce l'indirizzo di un array locale, che non esiste più al ritorno. Correzione: allocare il risultato con `malloc` (o riceverlo dal chiamante insieme alla dimensione) e usare `snprintf` controllandone il valore restituito.
7. Se `realloc` fallisce restituisce `NULL` lasciando valido il blocco originale, ma l'assegnamento sovrascrive l'unico puntatore a quel blocco, che non potrà più essere liberato. Corretto: `tmp = realloc(p, n); if (tmp == NULL) { gestisci l'errore; } else p = tmp;`.
8. `a` occupa 1 byte più 7 di riempimento, `b` 8, `c` 1 più 3, `d` 4: in tutto 24 byte. Con l'ordine `double b; int d; char a; char c;` si ottengono 8 + 4 + 1 + 1 + 2 di riempimento finale = 16 byte.
9. `3 * 2 + 2` = 8 invece di 12. Corretta: `#define DOPPIO(x) ((x) + (x))`, che però valuta due volte l'argomento (`DOPPIO(i++)`). Una `static inline int doppio(int x) { return x + x; }` ha il controllo dei tipi, valuta l'argomento una sola volta e il compilatore la espande comunque nel punto di chiamata.
10. L'overflow di un `int` è comportamento indefinito, quindi il compilatore può assumere che `x + 1` sia sempre maggiore di `x`; per gli `unsigned` l'aritmetica è modulare e definita, e il controllo funziona. Forme corrette: `if (x == INT_MAX)` per `int`; `if (x == UINT_MAX)` per gli `unsigned`; oppure `ckd_add(&r, x, 1)` in C23.
11. La moltiplicazione può andare in overflow e produrre un numero piccolo: `malloc` alloca poco, e il ciclo che poi scrive `n` record esce dal blocco (overflow dell'heap). Si usa `calloc(n, sizeof(struct record))`, che controlla l'overflow, oppure si verifica prima che `n <= SIZE_MAX / sizeof(struct record)` e che `n` sia ragionevole per il formato.
12. La stringa dell'utente viene interpretata come stringa di formato: `%x` fa leggere a `printf` valori dallo stack come se fossero argomenti, rivelando dati e indirizzi (utile per aggirare l'ASLR); `%n` scrive il numero di caratteri stampati all'indirizzo preso dallo stack, e con le giuste combinazioni permette di scrivere un valore scelto in un indirizzo scelto. La forma corretta è `printf("%s", input_utente)`.
13. Il canary ostacola il ritorno a un indirizzo sovrascritto, perché la corruzione viene rilevata prima. NX impedisce di eseguire codice iniettato nello stack o nell'heap. ASLR impedisce di conoscere gli indirizzi a cui saltare. FORTIFY_SOURCE impedisce la scrittura stessa nelle funzioni di libreria su buffer di dimensione nota. RELRO impedisce di sovrascrivere i puntatori alle funzioni delle librerie dinamiche (la GOT) per dirottare le chiamate successive.
14. Perché la memoria letta conteneva i segreti del server (chiavi private TLS, password, cookie), l'attacco non lasciava tracce nei log, si poteva ripetere all'infinito e colpiva circa un sesto dei server HTTPS del mondo. Mancava il controllo che la lunghezza dichiarata nel messaggio *heartbeat* non superasse quella dei dati effettivamente ricevuti.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 26 ore: compilazione e tipi (4 ore), puntatori, array e stringhe (6 ore), memoria dinamica (5 ore), strutture e compilazione separata (4 ore), comportamento indefinito e sicurezza (5 ore), più il laboratorio.
    - **Disegnare la memoria**: ogni esercizio sui puntatori va accompagnato dal disegno di indirizzi, celle e frecce alla lavagna; Python Tutor visualizza anche il C, e gdb con `print` e `x` mostra la memoria reale.
    - **Sanitizer dal primo giorno**: compilare sempre in laboratorio con `-Wall -Wextra -fsanitize=address,undefined -g` trasforma errori misteriosi in messaggi precisi con il numero di riga, e abitua gli studenti a considerare normale questo controllo.
    - **Compiler Explorer**: mostrare il codice generato per `incrementa` con `-O0` e `-O2` rende tangibile il comportamento indefinito meglio di qualsiasi spiegazione.
    - **Il collegamento con la sicurezza**: il laboratorio sul buffer overflow si presta a una lezione congiunta con il modulo di sicurezza; le piattaforme come pwn.college e i CTF per principianti offrono esercizi graduati e legali.
    - **Errori comuni**: dimenticare il terminatore delle stringhe; confondere `sizeof` di un array e di un puntatore; usare `=` al posto di `==` nelle condizioni; non controllare `malloc`; restituire puntatori a variabili locali; confrontare stringhe con `==` invece di `strcmp`.
    - **Verifica**: esercizi 1–9 per lo scritto; 10–14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- B. W. Kernighan, D. M. Ritchie, *The C Programming Language*, 2ª edizione, Prentice Hall. Il classico, breve e chiaro, da leggere almeno una volta.
- J. Gustedt, *Modern C*, Manning, disponibile gratuitamente online. Il C moderno (C17 e C23) spiegato con rigore.
- K. N. King, *C Programming: A Modern Approach*, 2ª edizione, Norton. Il manuale più completo per lo studio sistematico.
- R. C. Seacord, *Effective C*, 2ª edizione, No Starch Press, e lo *SEI CERT C Coding Standard*, disponibile online: come scrivere C corretto e sicuro.
- J. Erickson, *Hacking: The Art of Exploitation*, 2ª edizione, No Starch Press. Programmazione in C, assembly e sfruttamento delle vulnerabilità di memoria.
- Aleph One, "Smashing the Stack for Fun and Profit", *Phrack* 49, 1996. L'articolo storico sul buffer overflow.

