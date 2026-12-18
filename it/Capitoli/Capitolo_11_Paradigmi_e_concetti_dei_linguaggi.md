<p class="lead">Esistono migliaia di linguaggi di programmazione, ma le idee su cui si basano sono relativamente poche: tipi, variabili e visibilità, gestione della memoria, oggetti, funzioni, concorrenza, errori. Chi le conosce impara un nuovo linguaggio in pochi giorni, perché riconosce in esso combinazioni di concetti già noti. Questo capitolo apre la Parte III presentando quelle idee in modo trasversale, con esempi in più linguaggi; i capitoli successivi entreranno nel dettaglio di Python, C, C++, Java, Kotlin, C# e dei linguaggi del web. In ogni sezione emergerà un tema ricorrente: molte scelte di progetto dei linguaggi hanno conseguenze dirette sulla sicurezza del software.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - collocare i principali linguaggi nella loro storia e nei loro paradigmi;
    - distinguere tipizzazione statica e dinamica, forte e debole, e riconoscere il valore dei tipi generici e dei tipi opzionali;
    - spiegare visibilità, durata delle variabili e modalità di passaggio dei parametri;
    - confrontare gestione manuale della memoria, conteggio dei riferimenti, garbage collector e ownership;
    - usare i concetti della programmazione a oggetti e preferire la composizione all'ereditarietà quando serve;
    - scrivere codice in stile funzionale con funzioni pure, funzioni di ordine superiore e chiusure;
    - riconoscere i modelli di concorrenza (thread, async/await, canali, attori) e di gestione degli errori;
    - scegliere un linguaggio in base al problema e valutarne le implicazioni per la sicurezza.

## Linguaggi e paradigmi

### Una breve storia

<figure>
<img src="fig/c11_storia.svg" alt="">
<figcaption>Figura – Una linea del tempo semplificata dei linguaggi di programmazione più influenti, colorati secondo il paradigma prevalente.</figcaption>
</figure>

I primi computer si programmavano in linguaggio macchina e poi in **assembly** (capitolo 21). Nel 1957 il **FORTRAN** di John Backus (IBM) dimostrò che un compilatore poteva produrre codice efficiente quanto quello scritto a mano, e aprì l'era dei linguaggi ad alto livello. Seguirono il **LISP** di John McCarthy (1958), capostipite dei linguaggi funzionali, il **COBOL** (1959), voluto da Grace Hopper per le applicazioni gestionali e ancora oggi in uso in molte banche, e l'**ALGOL** (1960), da cui derivano la sintassi a blocchi e la notazione BNF (capitolo 5).

Negli anni Settanta nacquero il **C** (Dennis Ritchie, 1972), scritto per riscrivere Unix e ancora oggi il linguaggio dei sistemi operativi e dei sistemi embedded, **Smalltalk** (Alan Kay e colleghi, Xerox PARC), che definì la programmazione a oggetti come la conosciamo, **Prolog** (1972), il linguaggio della programmazione logica, **ML** (1973), da cui derivano i sistemi di tipi moderni, e **SQL** (1974). Gli anni Ottanta e Novanta portarono **C++** (Bjarne Stroustrup, 1985), **Python** (Guido van Rossum, 1991), **Java** e **JavaScript** (entrambi nel 1995), **PHP** (1995). Dal 2000 sono arrivati **C#** (2000), **Go** (2009), **Rust** (versione 1.0 nel 2015), **Kotlin** (1.0 nel 2016), **TypeScript** (2012) e **Swift** (2014).

### I paradigmi

Un **paradigma** è uno stile di programmazione, un modo di pensare la soluzione di un problema. I principali sono:

| Paradigma | Idea centrale | Esempi |
|---|---|---|
| Imperativo / procedurale | sequenze di istruzioni che modificano lo stato, organizzate in procedure | C, Pascal, le basi di quasi tutti i linguaggi |
| A oggetti | dati e comportamenti raggruppati in oggetti che comunicano tramite messaggi | Java, C#, Smalltalk, Python, C++ |
| Funzionale | calcolo come composizione di funzioni senza effetti collaterali | Haskell, OCaml, F#, Clojure, Elixir |
| Logico | si descrivono fatti e regole, il sistema trova le soluzioni | Prolog, Datalog |
| Dichiarativo | si descrive *che cosa* si vuole, non *come* ottenerlo | SQL, HTML, i file di configurazione, Terraform |

Quasi tutti i linguaggi moderni sono **multiparadigma**: in Python, JavaScript, Kotlin, C# e Rust si scrive codice imperativo, a oggetti e funzionale nello stesso programma. Conoscere i paradigmi serve a scegliere, per ogni parte del problema, lo stile che lo esprime meglio.

### Compilati, interpretati e ibridi

Come visto nel capitolo 5, un linguaggio non è di per sé compilato o interpretato: lo sono le sue implementazioni. Nella pratica, però, ogni linguaggio ha un modello prevalente:

- **compilazione anticipata** in codice macchina: C, C++, Rust, Go, Swift. Massime prestazioni, avvio immediato, ma un eseguibile per ogni architettura;
- **compilazione in bytecode** per una macchina virtuale con compilatore JIT: Java, Kotlin, C#, Scala. Portabilità e ottime prestazioni dopo il "riscaldamento";
- **interpretazione** di bytecode: Python (CPython), Ruby, PHP. Grande rapidità di sviluppo, prestazioni inferiori, compensate da librerie scritte in C;
- **JIT a più livelli** nei motori JavaScript (V8, SpiderMonkey), che partono interpretando e compilano progressivamente le parti più usate.

## Tipi e sistemi di tipi

### A che cosa servono i tipi

Un **tipo** indica quali valori può assumere un dato e quali operazioni vi si possono applicare: sommare due interi ha senso, sommare un intero e una data no. Il **sistema di tipi** di un linguaggio è l'insieme di regole che assegnano tipi alle espressioni e verificano che siano usate correttamente. Un buon sistema di tipi trova automaticamente intere classi di errori, documenta il codice e permette agli strumenti di sviluppo di suggerire, rinominare e navigare con precisione.

### Statico o dinamico

- Nella **tipizzazione statica** i tipi sono verificati **prima dell'esecuzione**, dal compilatore: in Java `int n = "ciao";` non compila. C, C++, Java, C#, Kotlin, Go, Rust, Swift e TypeScript sono statici.
- Nella **tipizzazione dinamica** i tipi appartengono ai **valori** e sono verificati **durante l'esecuzione**: in Python `n = "ciao"; n + 1` produce un errore solo quando quella riga viene eseguita. Python, JavaScript, Ruby e PHP sono dinamici.

La tipizzazione statica trova gli errori prima e rende i programmi grandi più facili da modificare; quella dinamica è più flessibile e veloce da scrivere. La distinzione si è attenuata: i linguaggi statici moderni **inferiscono** i tipi (in Kotlin `val n = 5`, in Rust `let n = 5`, in C# `var n = 5`), e quelli dinamici hanno aggiunto **annotazioni di tipo** facoltative verificate da strumenti esterni, come i *type hints* di Python con mypy o TypeScript sopra JavaScript.

### Forte o debole

Un linguaggio è a **tipizzazione forte** se non converte implicitamente valori tra tipi incompatibili, **debole** se lo fa liberamente. La distinzione è sfumata, ma gli esempi sono chiari:

```javascript
// JavaScript: conversioni implicite
"5" + 1        // "51"   (il numero diventa stringa)
"5" - 1        // 4      (la stringa diventa numero)
[] + {}        // "[object Object]"
0 == "0"       // true
0 == ""        // true
"0" == ""      // false  (l'uguaglianza debole non è nemmeno transitiva)
```

```python
# Python: tipizzazione dinamica ma forte
"5" + 1        # TypeError: can only concatenate str (not "int") to str
int("5") + 1   # 6: la conversione deve essere esplicita
```

Il C è statico ma debole: un puntatore si converte in un intero, un `int` negativo diventa un enorme `unsigned` senza alcun avviso. Le conversioni implicite sono una fonte classica di vulnerabilità: in PHP il confronto debole `"0e123" == "0e456"` è vero, perché entrambe le stringhe vengono interpretate come il numero zero in notazione scientifica, e alcune verifiche di hash di password scritte con `==` potevano essere superate con valori costruiti apposta. In JavaScript si usa sempre `===`, in PHP `===` e `hash_equals`.

### Tipi generici

I **tipi generici** (o parametrici) permettono di scrivere strutture e funzioni che funzionano con qualsiasi tipo, mantenendo i controlli: una `List<String>` in Java accetta solo stringhe, e il compilatore lo verifica. Prima dei generici (aggiunti a Java nel 2004) si usavano liste di `Object` e conversioni esplicite, che fallivano solo durante l'esecuzione. I linguaggi realizzano i generici in modi diversi: C++ e Rust generano una copia del codice per ogni tipo usato (*monomorfizzazione*, molto veloce), Java cancella i tipi dopo la verifica (*type erasure*), C# li mantiene anche durante l'esecuzione.

### Il valore assente: null e i tipi opzionali

Nel 2009 Tony Hoare, che aveva introdotto il riferimento nullo in ALGOL W nel 1965, lo definì il suo **«errore da un miliardo di dollari»**: qualsiasi riferimento può essere `null`, e usarlo provoca un crash (la `NullPointerException` di Java, il segmentation fault del C). I linguaggi moderni rendono esplicita la possibilità che un valore manchi:

```kotlin
var nome: String = "Anna"       // non può mai essere null
var soprannome: String? = null  // il ? dichiara che può esserlo
val lunghezza = soprannome?.length ?: 0   // chiamata sicura e valore predefinito
```

Kotlin, Swift, C# (con i tipi nullable), TypeScript (con `strictNullChecks`) e Rust (con il tipo `Option<T>`, che non ha alcun null) obbligano il programmatore a gestire il caso dell'assenza, e il compilatore verifica che lo faccia.

### Tipi algebrici e pattern matching

Molti linguaggi moderni permettono di definire tipi **somma**, che possono essere una tra più alternative, ciascuna con i propri dati, e di esaminarli con il **pattern matching**. Il compilatore verifica che tutti i casi siano gestiti:

```rust
enum Forma {
    Cerchio { raggio: f64 },
    Rettangolo { base: f64, altezza: f64 },
}

fn area(f: &Forma) -> f64 {
    // se manca un caso, il programma non compila
    match f {
        Forma::Cerchio { raggio } => std::f64::consts::PI * raggio * raggio,
        Forma::Rettangolo { base, altezza } => base * altezza,
    }
}
```

Le stesse idee si trovano nelle `sealed class` di Kotlin e Java, nei `record` con `switch` di Java 21 e C#, e nell'istruzione `match` di Python 3.10. Rendere "impossibili da rappresentare" gli stati non validi è una delle tecniche più efficaci per scrivere software corretto.

## Nomi, visibilità e durata

### Binding, visibilità e durata

Una variabile associa un **nome** a un valore o a una zona di memoria. Due proprietà la caratterizzano:

- la **visibilità** (*scope*): la parte di codice in cui il nome è utilizzabile;
- la **durata** (*lifetime*): il periodo dell'esecuzione in cui la variabile esiste.

Quasi tutti i linguaggi usano la **visibilità lessicale** (o statica): un nome si riferisce alla dichiarazione nel blocco che lo contiene nel testo del programma, cercando dall'interno verso l'esterno. Le variabili **locali** vivono finché la funzione è in esecuzione (sullo stack, capitolo 2), quelle **globali** per tutta l'esecuzione, quelle allocate dinamicamente finché non vengono liberate o raccolte (sull'heap).

```python
x = "globale"

def esterna():
    x = "esterna"
    def interna():
        return x            # visibilità lessicale: trova la x di esterna
    return interna()

print(esterna())            # esterna
print(x)                    # globale: la x di esterna era un'altra variabile
```

Le variabili globali modificabili sono da evitare: qualunque parte del programma può cambiarle, rendendo difficile ragionare sul codice e creando problemi con i thread.

### Passaggio dei parametri

Quando si chiama una funzione, gli argomenti possono essere passati in modi diversi:

- **per valore**: la funzione riceve una copia; modificarla non cambia l'originale. È il modo predefinito di C, C++, Go, Rust e, per i tipi primitivi, di Java e C#;
- **per riferimento**: la funzione riceve un alias della variabile originale; modificarla cambia l'originale. C++ (`int& x`), C# (`ref`), Pascal (`var`);
- **per condivisione** (*call by sharing*): la funzione riceve una copia del **riferimento** a un oggetto. Può modificare l'oggetto, ma riassegnare il parametro non cambia la variabile di chi chiama. È il modello di Python, Java (per gli oggetti), JavaScript e Ruby, ed è spesso fonte di confusione.

```python
def modifica(lista):
    lista.append(4)         # modifica l'oggetto condiviso: visibile fuori
    lista = [9, 9]          # riassegna solo il nome locale: invisibile fuori

numeri = [1, 2, 3]
modifica(numeri)
print(numeri)               # [1, 2, 3, 4]
```

Un errore classico di Python, legato a questo modello, è il **valore predefinito mutabile**: in `def aggiungi(x, lista=[])` la lista predefinita viene creata una sola volta, quando la funzione è definita, e condivisa da tutte le chiamate. Si scrive `lista=None` e la si crea all'interno.

## Gestione della memoria

### Le quattro strategie

Ogni programma deve allocare memoria per i dati e restituirla quando non servono più. I linguaggi seguono quattro strategie:

| Strategia | Come funziona | Linguaggi | Vantaggi | Rischi |
|---|---|---|---|---|
| Manuale | il programmatore chiama `malloc`/`free` o `new`/`delete` | C, C++ senza puntatori intelligenti | controllo totale, nessun costo nascosto | dimenticanze, doppie liberazioni, uso dopo la liberazione |
| Conteggio dei riferimenti | ogni oggetto conta chi lo usa e viene liberato a zero | Swift, Objective-C, Python (in parte), `shared_ptr` in C++ | liberazione immediata e prevedibile | costo a ogni copia di riferimento, cicli non liberati |
| Garbage collector a tracciamento | periodicamente si individuano gli oggetti raggiungibili e si libera il resto | Java, C#, Go, JavaScript, Kotlin | nessun errore di liberazione | pause, più memoria, minore prevedibilità |
| Ownership | il compilatore traccia chi possiede ogni valore e lo libera alla fine della sua visibilità | Rust (in parte C++ moderno con RAII) | sicurezza senza garbage collector | curva di apprendimento ripida |

### Il garbage collector

Un **garbage collector** a tracciamento parte dalle **radici** (variabili locali e globali, registri) e segue tutti i riferimenti, marcando gli oggetti raggiungibili; gli altri sono spazzatura e vengono liberati (*mark and sweep*). È la visita di un grafo del capitolo 4.

<figure>
<img src="fig/c11_gc.svg" alt="">
<figcaption>Figura – Il garbage collector mark and sweep: a partire dalle radici si marcano gli oggetti raggiungibili; gli oggetti C e D, che si riferiscono a vicenda ma non sono raggiungibili, vengono liberati, cosa che il semplice conteggio dei riferimenti non saprebbe fare.</figcaption>
</figure>

I garbage collector moderni sono **generazionali**: la maggior parte degli oggetti muore giovane, quindi si esamina spesso la zona dei nuovi oggetti e raramente quella degli oggetti vecchi. Sono anche **concorrenti**, e lavorano mentre il programma gira, riducendo le pause a pochi millisecondi o meno (ZGC in Java, il collector di Go).

### Ownership e borrowing in Rust

Rust garantisce la sicurezza della memoria senza garbage collector con tre regole verificate dal compilatore:

1. ogni valore ha un solo **proprietario**; quando il proprietario esce dalla visibilità, il valore viene liberato;
2. la proprietà si può **trasferire** (*move*): dopo il trasferimento, il vecchio nome non è più utilizzabile;
3. si può **prendere in prestito** un valore (*borrow*) con riferimenti: in ogni momento sono permessi o **molti riferimenti in sola lettura** o **un solo riferimento in scrittura**, mai entrambi.

```rust
fn main() {
    let s = String::from("ciao");
    let t = s;                       // la proprietà passa a t
    // println!("{}", s);            // errore di compilazione: s non è più valido
    let lunghezza = calcola(&t);     // prestito in sola lettura
    println!("{} ha {} byte", t, lunghezza);
// qui t esce dalla visibilità e la memoria è liberata
}

fn calcola(testo: &String) -> usize {
    testo.len()
}
```

La terza regola elimina, già in compilazione, l'uso dopo la liberazione e le *data race* tra thread (capitolo 2): se qualcuno può scrivere, nessun altro può leggere nello stesso momento.

!!! sicurezza "La sicurezza della memoria"
    Microsoft e il progetto Chromium di Google hanno riportato che circa il **70%** delle vulnerabilità gravi corrette nei loro prodotti erano errori di sicurezza della memoria: buffer overflow, uso dopo la liberazione, letture fuori dai limiti, tutti possibili solo in linguaggi come C e C++. Per questo dal 2022 agenzie come l'NSA e la CISA statunitensi, insieme a quelle di altri paesi, raccomandano di scrivere il software nuovo in **linguaggi sicuri per la memoria** (Rust, Go, Java, C#, Swift, Python) e di pianificare la migrazione delle parti più esposte. Android ha visto le vulnerabilità di memoria scendere da circa il 76% del totale nel 2019 a circa il 24% nel 2024, scrivendo in Rust e Kotlin il codice nuovo. Il capitolo 31 mostra nel dettaglio come questi errori diventano exploit.

## La programmazione a oggetti

### Classi, oggetti e incapsulamento

Nella **programmazione a oggetti** un programma è composto da **oggetti** che riuniscono **stato** (attributi) e **comportamento** (metodi). Una **classe** è lo stampo da cui si creano gli oggetti. Il primo principio è l'**incapsulamento**: lo stato interno è nascosto e si modifica solo attraverso i metodi, che ne garantiscono la coerenza.

```java
public class ContoCorrente {
    private final String iban;
    // nascosto: nessuno lo modifica da fuori
    private long saldoCentesimi;

    public ContoCorrente(String iban) { this.iban = iban; }

    public void preleva(long centesimi) {
        if (centesimi <= 0) throw new IllegalArgumentException("importo non valido");
        if (centesimi > saldoCentesimi)
            throw new IllegalStateException("saldo insufficiente");
        // l'invariante "saldo ≥ 0" è sempre rispettato
        saldoCentesimi -= centesimi;
    }

    public long saldo() { return saldoCentesimi; }
}
```

Un oggetto con lo stato pubblico non può garantire nulla: chiunque potrebbe impostare un saldo negativo. Con l'incapsulamento la regola "il saldo non è mai negativo" è un **invariante** della classe, verificato in un solo punto.

### Ereditarietà e polimorfismo

Con l'**ereditarietà** una classe (sottoclasse) estende un'altra (superclasse), ereditandone attributi e metodi e potendo ridefinire alcuni metodi (*override*). Il **polimorfismo** permette di usare oggetti di classi diverse attraverso un'interfaccia comune: il metodo effettivamente eseguito dipende dal tipo reale dell'oggetto, deciso durante l'esecuzione (*dispatch dinamico*).

```python
from abc import ABC, abstractmethod
import math

class Forma(ABC):
    @abstractmethod
    def area(self) -> float: ...

class Cerchio(Forma):
    def __init__(self, r): self.r = r
    def area(self): return math.pi * self.r ** 2

class Rettangolo(Forma):
    def __init__(self, b, h): self.b, self.h = b, h
    def area(self): return self.b * self.h

forme = [Cerchio(1), Rettangolo(2, 3)]
print(sum(f.area() for f in forme))      # ogni oggetto usa il proprio metodo area
```

Il dispatch dinamico si realizza di solito con una **tabella dei metodi virtuali** (*vtable*): ogni oggetto contiene un puntatore a una tabella di funzioni della propria classe, e la chiamata salta alla funzione indicata. Nel laboratorio la costruiremo a mano in C.

### Composizione e interfacce

L'ereditarietà crea un legame forte tra classi: una modifica alla superclasse si propaga a tutte le sottoclassi, e le gerarchie profonde diventano rigide. Il principio **"preferisci la composizione all'ereditarietà"**, reso celebre dal libro *Design Patterns* della "Gang of Four" (1994), suggerisce di costruire oggetti complessi **contenendo** altri oggetti, piuttosto che derivandoli. Le **interfacce** definiscono che cosa un oggetto sa fare senza imporre come: una classe può implementarne molte. Go e Rust non hanno affatto l'ereditarietà tra classi: usano solo composizione e interfacce (o *trait*).

### I principi SOLID

Robert C. Martin ha riassunto in cinque principi le buone pratiche di progetto a oggetti, noti con l'acronimo **SOLID**:

- **S**ingle responsibility: ogni classe ha una sola ragione per cambiare;
- **O**pen/closed: aperta alle estensioni, chiusa alle modifiche;
- **L**iskov substitution: una sottoclasse deve poter sostituire la superclasse senza rompere il programma;
- **I**nterface segregation: meglio molte interfacce piccole che una grande;
- **D**ependency inversion: dipendere da astrazioni, non da implementazioni concrete.

Sono linee guida, non leggi: applicate con buon senso rendono il codice più facile da testare e modificare. Il capitolo 39 tratta i principi di progetto e i design pattern più in dettaglio.

## La programmazione funzionale

### Funzioni pure e immutabilità

La **programmazione funzionale** costruisce i programmi componendo **funzioni pure**: funzioni il cui risultato dipende solo dagli argomenti e che non hanno **effetti collaterali** (non modificano variabili esterne, non scrivono su file, non stampano). Una funzione pura chiamata con gli stessi argomenti restituisce sempre lo stesso risultato, quindi si può testare in isolamento, eseguire in parallelo senza lock e memorizzarne i risultati.

Il secondo pilastro è l'**immutabilità**: invece di modificare un dato, se ne crea una nuova versione. Sembra costoso, ma le **strutture dati persistenti** condividono tra le versioni le parti non modificate, e i dati immutabili si possono condividere liberamente tra thread. Molti linguaggi spingono verso questo stile: `val` in Kotlin, `final` e i `record` in Java, le variabili immutabili per default in Rust, le tuple e i `frozenset` in Python.

### Funzioni di ordine superiore

Nei linguaggi funzionali le funzioni sono **valori di prima classe**: si possono assegnare a variabili, passare come argomenti e restituire da altre funzioni. Una funzione che riceve o restituisce funzioni è **di ordine superiore**. Le tre più famose sostituiscono la maggior parte dei cicli:

- **map**: applica una funzione a ogni elemento;
- **filter**: tiene gli elementi che soddisfano una condizione;
- **reduce** (o *fold*): combina gli elementi in un unico valore.

```javascript
const voti = [
  { studente: "Anna", materia: "Reti", voto: 28 },
  { studente: "Luca", materia: "Reti", voto: 17 },
  { studente: "Sara", materia: "Reti", voto: 30 },
];

const promossi = voti.filter((v) => v.voto >= 18).map((v) => v.studente);
const media = voti.reduce((somma, v) => somma + v.voto, 0) / voti.length;
console.log(promossi, media.toFixed(2));    // [ 'Anna', 'Sara' ] 25.00
```

Il codice dice *che cosa* si vuole (gli studenti con almeno 18, la media) invece di *come* scorrere l'elenco. È lo stesso stile delle query SQL e degli stream di Java (`voti.stream().filter(...).map(...)`).

### Chiusure

Una **chiusura** (*closure*) è una funzione che ricorda le variabili dell'ambiente in cui è stata creata, anche dopo che quell'ambiente ha terminato l'esecuzione:

```python
def contatore(passo=1):
    totale = 0
    def incrementa():
        # la funzione interna modifica la variabile catturata
        nonlocal totale
        totale += passo
        return totale
    return incrementa

c = contatore(5)
print(c(), c(), c())               # 5 10 15: lo stato vive nella chiusura
```

Le chiusure sono alla base dei callback, dei gestori di eventi del web e dei **decoratori** di Python, che "avvolgono" una funzione con un comportamento aggiuntivo (registrazione, controllo dei permessi, memorizzazione dei risultati) senza modificarne il codice.

### Ricorsione, valutazione pigra e composizione

Nei linguaggi puramente funzionali non ci sono cicli: si usa la **ricorsione** (capitolo 3). Per non esaurire lo stack, molti compilatori trasformano in un salto la **chiamata in coda** (*tail call*), cioè una chiamata ricorsiva che è l'ultima operazione della funzione. Haskell usa la **valutazione pigra** (*lazy*): un'espressione viene calcolata solo quando serve, il che permette perfino di definire liste infinite. Python ottiene un effetto simile con i **generatori**, che producono un valore alla volta su richiesta:

```python
def numeri_primi():
    trovati = []
    n = 2
    # una sequenza infinita, calcolata su richiesta
    while True:
        if all(n % p for p in trovati if p * p <= n):
            trovati.append(n)
            yield n
        n += 1

from itertools import islice
print(list(islice(numeri_primi(), 10)))  # [2, 3, 5, 7, 11, 13, 17, 19, 23, 29]
```

### Haskell, in breve

**Haskell** è il linguaggio funzionale puro di riferimento: niente effetti collaterali (gli input e output sono rappresentati da un tipo apposito, `IO`), valutazione pigra, inferenza dei tipi completa. Pochi lo usano in produzione, ma molte idee dei linguaggi moderni vengono da lì:

```haskell
-- il quicksort in due righe, con le list comprehension
quicksort :: Ord a => [a] -> [a]
quicksort []     = []
quicksort (p:xs) = quicksort [x | x <- xs, x < p]
                ++ [p]
                ++ quicksort [x | x <- xs, x >= p]
```

## La programmazione logica e dichiarativa

Nella **programmazione logica** si descrivono **fatti** e **regole**, e si pongono **domande**; il sistema cerca le risposte con un motore di inferenza basato sulla logica dei predicati (capitolo 3). In **Prolog**:

```prolog
genitore(maria, luca).
genitore(luca, anna).
genitore(luca, marco).

nonno(X, Z) :- genitore(X, Y), genitore(Y, Z).

% ?- nonno(maria, Chi).
% Chi = anna ;
% Chi = marco.
```

Il programmatore non scrive alcun ciclo: il motore prova le combinazioni con il backtracking (capitolo 4). Prolog è usato in intelligenza artificiale simbolica, analisi del linguaggio naturale e sistemi esperti; la sua variante **Datalog** è oggi alla base di strumenti di analisi del codice come CodeQL, che cerca vulnerabilità esprimendo i pattern pericolosi come query su un database estratto dal programma.

Più in generale, i **linguaggi dichiarativi** descrivono il risultato voluto e lasciano a un motore il modo di ottenerlo: SQL (capitolo 19), le espressioni regolari, HTML e CSS, i file di Kubernetes e di Terraform (capitolo 10). È un approccio potente proprio perché il motore può ottimizzare, ma richiede di capire che cosa farà il motore: una query SQL scritta male o un'espressione regolare ambigua (capitolo 5) possono avere costi enormi.

## Concorrenza nei linguaggi

### Quattro modelli

Il capitolo 2 ha mostrato i problemi della concorrenza a livello di sistema operativo. I linguaggi offrono modelli diversi per affrontarli:

- **Thread e memoria condivisa** con lock: Java, C#, C++, Python. Il modello più diffuso e più pericoloso, per via di race condition e deadlock.
- **Async/await** su un **ciclo di eventi** (*event loop*): un solo thread esegue molte attività che si alternano quando aspettano l'input/output. È il modello di JavaScript (browser e Node.js), di `asyncio` in Python, di C# e di Rust con Tokio. Perfetto per servizi con molte connessioni lente; non accelera i calcoli intensivi.
- **Canali e processi leggeri** (modello CSP, Hoare 1978): unità concorrenti indipendenti che comunicano scambiandosi messaggi su canali. È il modello di Go, visto nel capitolo 10.
- **Attori**: entità con uno stato privato che ricevono messaggi in una casella postale e li elaborano uno alla volta. È il modello di Erlang ed Elixir, usati per sistemi di telecomunicazione con disponibilità altissima, e di Akka su Java.

I quattro modelli non si escludono: un servizio Go può usare canali tra goroutine e un mutex per una cache condivisa, e un server Node.js delega il lavoro pesante a *worker thread* che comunicano per messaggi. La scelta del modello conta soprattutto per il tipo di errore più probabile: con la memoria condivisa il rischio tipico è la race condition, con i messaggi è lo stallo per attesa reciproca o la coda che cresce senza limiti; in entrambi i casi la difesa migliore è un modello mentale chiaro di chi possiede ciascun dato.

<figure>
<img src="fig/c11_eventloop.svg" alt="">
<figcaption>Figura – Il ciclo di eventi di JavaScript: il codice viene eseguito sullo stack; le operazioni lente (timer, rete, file) sono delegate al sistema, e i loro callback attendono in coda finché lo stack non è vuoto.</figcaption>
</figure>

```javascript
// tre richieste "lente" eseguite in parallelo su un solo thread
const attesa = (ms, valore) => new Promise((ok) => setTimeout(() => ok(valore), ms));

async function principale() {
  console.time("totale");
  const risultati = await Promise.all([
    attesa(300, "A"), attesa(200, "B"), attesa(100, "C"),
  ]);
  console.log(risultati);          // [ 'A', 'B', 'C' ] dopo circa 300 ms, non 600
  console.timeEnd("totale");
}
principale();
```

Il punto debole del ciclo di eventi è che un calcolo lungo blocca tutto: mentre il thread esegue un ciclo pesante, nessuna richiesta viene servita. Un'espressione regolare catastrofica (capitolo 5) in un server Node.js ferma l'intero servizio, non solo una richiesta.

## Gestione degli errori

### Codici di ritorno, eccezioni e tipi risultato

I linguaggi segnalano gli errori in tre modi principali:

- **codici di ritorno**: la funzione restituisce un valore speciale (−1, `NULL`) e imposta una variabile come `errno`. È il modello del C. Il rischio è che il chiamante **ignori** l'errore: molte vulnerabilità nascono da un valore di ritorno non controllato;
- **eccezioni**: l'errore interrompe il flusso normale e risale lo stack finché qualcuno non lo cattura con `try/catch`. Java, C#, Python, C++, JavaScript. Non si possono ignorare per distrazione, ma rendono meno visibile il percorso di esecuzione;
- **tipi risultato**: la funzione restituisce un valore che è o il risultato o l'errore, e il compilatore obbliga a esaminarlo. Rust (`Result<T, E>` con l'operatore `?`), Go (coppia valore ed errore), Kotlin e Swift in parte.

```go
f, err := os.Open("voti.csv")
// in Go l'errore è un valore, da controllare esplicitamente
if err != nil {
	return fmt.Errorf("apertura del registro: %w", err)
}
// eseguito all'uscita dalla funzione, in ogni caso
defer f.Close()
```

!!! sicurezza "Collegamento con la sicurezza"
    La gestione degli errori è un tema di sicurezza a tutti gli effetti. Un controllo di autorizzazione che, in caso di eccezione, lascia proseguire l'esecuzione (*fail open*) invece di bloccarla (*fail closed*) apre una falla. Un messaggio d'errore che mostra all'utente lo stack trace, la query SQL o il percorso dei file regala informazioni preziose a un attaccante. E un blocco `catch` vuoto, che inghiotte l'eccezione senza registrarla, nasconde proprio i segnali di un attacco in corso. La regola: in caso di dubbio negare l'accesso, mostrare all'utente un messaggio generico e registrare nei log i dettagli.

## Metaprogrammazione e riflessione

La **metaprogrammazione** è scrivere codice che manipola altro codice. Le forme principali sono:

- le **macro**: in C sono sostituzioni di testo fatte dal preprocessore, potenti ma insidiose; in Rust e nei linguaggi della famiglia LISP operano sull'albero sintattico e sono molto più sicure;
- i **template** e i generici di C++, che sono un piccolo linguaggio Turing-completo eseguito durante la compilazione;
- la **riflessione** (*reflection*): un programma esamina e usa durante l'esecuzione le proprie classi, i propri metodi e attributi. Java, C# e Python la usano per i framework di serializzazione, di test e di iniezione delle dipendenze;
- le **annotazioni** e i **decoratori**, che aggiungono informazioni o comportamento a classi e funzioni.

La metaprogrammazione rende possibili framework potentissimi, ma anche pericoli specifici. La **deserializzazione** di dati non fidati in formati che possono istanziare classi arbitrarie (il `pickle` di Python, la serializzazione nativa di Java, `unserialize` in PHP) permette a un attaccante di far eseguire codice al server: la vulnerabilità **Log4Shell** del 2021, nella libreria di log Log4j, sfruttava proprio un meccanismo dinamico che, interpretando una stringa registrata nei log, caricava ed eseguiva codice remoto. Allo stesso modo `eval()` su input dell'utente equivale a consegnargli il programma.

## Scegliere un linguaggio

Non esiste il linguaggio migliore in assoluto, ma il linguaggio migliore per un problema, una squadra e un contesto. La tabella riassume le caratteristiche dei linguaggi trattati nei prossimi capitoli:

| Linguaggio | Tipizzazione | Memoria | Paradigmi | Usi tipici |
|---|---|---|---|---|
| Python | dinamica, forte | GC (conteggio dei riferimenti + cicli) | imperativo, OOP, funzionale | script, automazione, dati, IA, sicurezza offensiva e difensiva |
| C | statica, debole | manuale | procedurale | sistemi operativi, embedded, driver |
| C++ | statica | manuale, RAII, puntatori intelligenti | multiparadigma | giochi, motori grafici, finanza, software ad alte prestazioni |
| Java / Kotlin | statica, forte | GC | OOP, funzionale | applicazioni aziendali, Android, backend |
| C# | statica, forte | GC | OOP, funzionale | applicazioni Windows, backend, giochi (Unity) |
| JavaScript / TypeScript | dinamica, debole / statica | GC | multiparadigma, eventi | web, Node.js, applicazioni desktop |
| Go | statica, forte | GC | procedurale, concorrente | servizi di rete, cloud, strumenti DevOps |
| Rust | statica, forte | ownership | multiparadigma | sistemi, componenti critici per la sicurezza, WebAssembly |
| PHP | dinamica, debole | GC | procedurale, OOP | siti e applicazioni web |
| SQL | dichiarativo | — | dichiarativo | interrogazione dei dati |

I criteri di scelta pratici sono: l'ecosistema di librerie disponibili per il problema, le competenze della squadra, le prestazioni richieste, la piattaforma di destinazione (un microcontrollore, un browser, un telefono), la manutenibilità nel tempo e, sempre più spesso, la **sicurezza**: per il software esposto a input non fidati, un linguaggio sicuro per la memoria elimina in partenza le classi di vulnerabilità più gravi.

## !Riepilogo

- I linguaggi si raggruppano per paradigmi (imperativo, a oggetti, funzionale, logico, dichiarativo); quasi tutti i linguaggi moderni sono multiparadigma.
- La tipizzazione statica verifica i tipi prima dell'esecuzione, quella dinamica durante; la forza della tipizzazione riguarda le conversioni implicite, fonte di errori e vulnerabilità.
- Generici, tipi opzionali e tipi algebrici con pattern matching permettono al compilatore di escludere intere classi di errori, compreso il riferimento nullo.
- Visibilità lessicale, durata delle variabili e passaggio dei parametri (per valore, per riferimento, per condivisione) determinano che cosa può modificare una funzione.
- La memoria si gestisce a mano, con il conteggio dei riferimenti, con un garbage collector o con l'ownership; i linguaggi sicuri per la memoria eliminano la classe di vulnerabilità più grave.
- La programmazione a oggetti si basa su incapsulamento, ereditarietà e polimorfismo; la composizione e le interfacce sono spesso preferibili all'ereditarietà.
- La programmazione funzionale usa funzioni pure, immutabilità, funzioni di ordine superiore e chiusure; quella logica descrive fatti e regole.
- La concorrenza si esprime con thread, async/await, canali o attori; la gestione degli errori con codici di ritorno, eccezioni o tipi risultato, sempre secondo il principio *fail closed*.
- La metaprogrammazione è potente ma pericolosa: deserializzazione non sicura ed `eval` sono vulnerabilità ricorrenti.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Classifica Python, JavaScript, Java, C, Rust e TypeScript secondo la tipizzazione (statica o dinamica; forte o debole).</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Che cosa stampano in JavaScript <code>"3" * "4"</code>, <code>"3" + 4 + 5</code>, <code>3 + 4 + "5"</code>, <code>null == undefined</code> e <code>null === undefined</code>?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Perché questo codice Python solleva <code>UnboundLocalError</code>? Come si corregge?</p>

```python
x = 10
def f():
    print(x)
    x = 5
f()
```

<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> In Java, un metodo <code>scambia(Integer a, Integer b)</code> che assegna <code>a</code> a <code>b</code> e viceversa scambia i valori delle variabili del chiamante? Perché?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Che cosa stampa <code>print(aggiungi(1), aggiungi(2))</code> con <code>def aggiungi(v, lista=[]): lista.append(v); return lista</code>? Spiega e correggi.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Perché il solo conteggio dei riferimenti non libera due oggetti che si riferiscono a vicenda? Come risolve il problema un garbage collector a tracciamento?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Perché il compilatore Rust rifiuta questo codice? Quale errore reale previene?</p>

```rust
let mut v = vec![1, 2, 3];
let primo = &v[0];          // prestito in lettura
v.push(4);                  // prestito in scrittura
println!("{}", primo);
```

<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Modella con le classi una scuola con docenti, studenti e classi. Dove usi l'ereditarietà e dove la composizione?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>9.</b> Una classe <code>Quadrato</code> estende <code>Rettangolo</code> e ridefinisce <code>setBase</code> perché modifichi anche l'altezza. Perché viola il principio di sostituzione di Liskov? Proponi un'alternativa.</p>
<p class="esercizio"><span class="liv">◆</span> <b>10.</b> Riscrivi con <code>map</code>, <code>filter</code> e <code>reduce</code> (o con le comprehension di Python) un ciclo che calcola la somma dei quadrati dei numeri pari di una lista.</p>
<p class="esercizio"><span class="liv">◆</span> <b>11.</b> Quali di queste funzioni sono pure: una che restituisce il massimo di una lista; una che restituisce l'ora attuale; una che aggiunge un elemento a una lista globale; una che calcola l'hash SHA-256 di una stringa; una che legge un file?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> In che ordine stampa questo codice JavaScript? Perché?</p>

```javascript
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");
```

<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Trova il difetto di sicurezza in questa funzione e correggilo.</p>

```python
def puo_modificare(utente, documento):
    try:
        return documento.proprietario == utente.id or utente.ruolo == "admin"
    except Exception:
        return True       # in caso di dati mancanti non blocchiamo il lavoro
```

<p class="esercizio"><span class="liv">◆</span> <b>14.</b> Quale linguaggio sceglieresti per: il firmware di un sensore con 32 KB di RAM; uno script che analizza i log di un server; il backend di un'app bancaria; un parser di file multimediali esposto a file scaricati da Internet; un'app Android?</p>

## !Laboratorio di programmazione

### Il polimorfismo costruito a mano

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆</span> Realizza in C il polimorfismo delle forme geometriche con una tabella di puntatori a funzione, come fanno internamente i compilatori C++.</p>

```c
#include <stdio.h>
#include <stdlib.h>

#define PI 3.14159265358979

/* la "vtable": puntatori a funzione condivisi dagli oggetti di una classe */
typedef struct Forma Forma;
typedef struct {
    const char *nome;
    double (*area)(const Forma *);
    double (*perimetro)(const Forma *);
} Metodi;

/* la "classe base": il primo campo punta ai metodi */
struct Forma {
    const Metodi *vt;
};

typedef struct { Forma base; double r; } Cerchio;
typedef struct { Forma base; double b, h; } Rettangolo;

static double cerchio_area(const Forma *f) {
    const Cerchio *c = (const Cerchio *)f;
    return PI * c->r * c->r;
}
static double cerchio_perim(const Forma *f) {
    return 2 * PI * ((const Cerchio *)f)->r;
}
static double rett_area(const Forma *f) {
    const Rettangolo *q = (const Rettangolo *)f;
    return q->b * q->h;
}
static double rett_perim(const Forma *f) {
    const Rettangolo *q = (const Rettangolo *)f;
    return 2 * (q->b + q->h);
}

static const Metodi METODI_CERCHIO = {"cerchio", cerchio_area, cerchio_perim};
static const Metodi METODI_RETTANGOLO = {"rettangolo", rett_area, rett_perim};

int main(void) {
    Cerchio c = {{&METODI_CERCHIO}, 1.0};
    Rettangolo r = {{&METODI_RETTANGOLO}, 2.0, 3.0};
    Forma *forme[] = {&c.base, &r.base};

    for (size_t i = 0; i < sizeof forme / sizeof forme[0]; i++) {
        /* dispatch dinamico: la funzione dipende dalla vtable */
        const Forma *f = forme[i];
        printf("%-10s area %6.2f  perimetro %6.2f\n",
               f->vt->nome, f->vt->area(f), f->vt->perimetro(f));
    }
    return 0;
}
```

Ogni "oggetto" porta con sé un puntatore alla tabella dei metodi della propria classe: chiamare `f->vt->area(f)` esegue la funzione giusta senza che il codice chiamante conosca il tipo concreto. È esattamente ciò che fa il compilatore C++ per i metodi `virtual`, ed è anche il motivo per cui la corruzione della memoria è così pericolosa: un attaccante che sovrascrive il puntatore alla vtable di un oggetto può far eseguire codice a sua scelta (capitolo 31).

### Errori come valori in Rust

<p class="esercizio"><span class="lang">Rust</span><span class="liv">◆◆</span> Leggi un elenco di voti, scarta le righe non valide con messaggi precisi e calcola la media per studente, usando <code>Result</code>, l'operatore <code>?</code> e i prestiti.</p>

```rust
use std::collections::HashMap;
use std::fmt;

#[derive(Debug)]
enum ErroreRiga {
    CampiMancanti(usize),
    VotoNonValido(usize, String),
    FuoriIntervallo(usize, u32),
}

impl fmt::Display for ErroreRiga {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            ErroreRiga::CampiMancanti(n) => write!(f, "riga {n}: mancano dei campi"),
            ErroreRiga::VotoNonValido(n, t) => {
                write!(f, "riga {n}: «{t}» non è un voto")
            }
            ErroreRiga::FuoriIntervallo(n, v) => {
                write!(f, "riga {n}: {v} fuori da 18–30")
            }
        }
    }
}

/// Interpreta una riga "studente;voto".
/// Restituisce un Result: il chiamante deve gestire l'errore.
fn analizza(numero: usize, riga: &str) -> Result<(&str, u32), ErroreRiga> {
    let mut campi = riga.split(';');
    let studente = campi
        .next()
        .filter(|s| !s.is_empty())
        .ok_or(ErroreRiga::CampiMancanti(numero))?;
    let testo = campi.next().ok_or(ErroreRiga::CampiMancanti(numero))?.trim();
    let voto: u32 = testo
        .parse()
        .map_err(|_| ErroreRiga::VotoNonValido(numero, testo.to_string()))?;
    if !(18..=30).contains(&voto) {
        return Err(ErroreRiga::FuoriIntervallo(numero, voto));
    }
    Ok((studente, voto))
}

fn main() {
    let dati = "Anna;28\nLuca;trenta\nSara;30\nAnna;24\nMarco;33\n;27";
    // la mappa prende in prestito i nomi dalla stringa `dati`, senza copiarli
    let mut per_studente: HashMap<&str, Vec<u32>> = HashMap::new();

    for (i, riga) in dati.lines().enumerate() {
        match analizza(i + 1, riga) {
            Ok((nome, voto)) => per_studente.entry(nome).or_default().push(voto),
            Err(e) => eprintln!("scartata: {e}"),
        }
    }

    let mut nomi: Vec<_> = per_studente.keys().collect();
    nomi.sort();
    for nome in nomi {
        let voti = &per_studente[nome];
        let media = voti.iter().sum::<u32>() as f64 / voti.len() as f64;
        println!("{nome:6} {voti:?} media {media:.1}");
    }
}
```

Compila con `rustc -O voti.rs` ed esegui `./voti`. Il tipo `Result` costringe a gestire ogni errore: non esiste un modo di "dimenticarsene" come con un codice di ritorno in C. Nota anche che la mappa contiene riferimenti (`&str`) ai nomi dentro la stringa `dati`, senza copiarli: il compilatore verifica che `dati` viva almeno quanto la mappa. Prova a spostare `dati` dentro un blocco più interno e leggi il messaggio d'errore del compilatore.

### Decoratori e stili a confronto

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆</span> Scrivi un decoratore che misuri il tempo di una funzione, confronta Fibonacci con e senza memorizzazione e risolvi lo stesso problema in stile imperativo e funzionale.</p>

```python
import functools, time

def cronometra(funzione):
    """Decoratore: misura e stampa il tempo di esecuzione della funzione."""
    # conserva nome e documentazione dell'originale
    @functools.wraps(funzione)
    def involucro(*args, **kwargs):
        inizio = time.perf_counter()
        risultato = funzione(*args, **kwargs)
        argomenti = ", ".join(map(repr, args))
        durata = time.perf_counter() - inizio
        print(f"{funzione.__name__}({argomenti}) → {durata:.4f} s")
        return risultato
    return involucro

def fib_lento(n):
    return n if n < 2 else fib_lento(n - 1) + fib_lento(n - 2)

# memorizzazione: ogni valore calcolato una volta
@functools.lru_cache(maxsize=None)
def fib_veloce(n):
    return n if n < 2 else fib_veloce(n - 1) + fib_veloce(n - 2)

cronometra(fib_lento)(30)
cronometra(fib_veloce)(30)
cronometra(fib_veloce)(300)

# lo stesso calcolo in due stili: frequenza delle parole
testo = ("la rete inoltra i pacchetti e la rete instrada "
         "i pacchetti verso la destinazione")

frequenze = {}                                  # stile imperativo
for parola in testo.split():
    if len(parola) > 2:
        frequenze[parola] = frequenze.get(parola, 0) + 1

from collections import Counter                 # stile funzionale e dichiarativo
frequenze2 = Counter(p for p in testo.split() if len(p) > 2)

assert frequenze == dict(frequenze2)
print(frequenze2.most_common(3))
```

La versione memorizzata calcola Fibonacci di 300 in meno di un millisecondo, quella ingenua impiega un decimo di secondo già per 30 e crescerebbe in modo esponenziale (capitolo 4). Il decoratore `lru_cache` della libreria standard è una chiusura che conserva un dizionario dei risultati: programmazione funzionale e programmazione dinamica nello stesso strumento.

### Record, interfacce sigillate e pattern matching

<p class="esercizio"><span class="lang">Java</span><span class="liv">◆◆</span> Rappresenta le forme con un'interfaccia sigillata e dei record, e calcola l'area con uno <code>switch</code> esaustivo.</p>

```java
import java.util.List;

public class Forme {
    // una gerarchia chiusa: solo queste tre classi possono implementare Forma
    sealed interface Forma permits Cerchio, Rettangolo, Triangolo {}
    record Cerchio(double raggio) implements Forma {}
    record Rettangolo(double base, double altezza) implements Forma {}
    record Triangolo(double a, double b, double c) implements Forma {}

    // switch con pattern matching (Java 21): il compilatore verifica i casi
    static double area(Forma f) {
        return switch (f) {
            case Cerchio c -> Math.PI * c.raggio() * c.raggio();
            case Rettangolo r -> r.base() * r.altezza();
            // destrutturazione del record
            case Triangolo(double a, double b, double c) -> {
                // formula di Erone
                double p = (a + b + c) / 2;
                yield Math.sqrt(p * (p - a) * (p - b) * (p - c));
            }
        };
    }

    public static void main(String[] args) {
        List<Forma> forme =
                List.of(new Cerchio(1), new Rettangolo(2, 3), new Triangolo(3, 4, 5));
        forme.forEach(f -> System.out.printf("%-40s area %.2f%n", f, area(f)));
        // stile funzionale
        double totale = forme.stream().mapToDouble(Forme::area).sum();
        System.out.printf("area totale: %.2f%n", totale);
    }
}
```

Richiede Java 21. Se aggiungi una nuova forma all'elenco `permits` senza gestirla nello `switch`, il programma non compila: il compilatore garantisce che ogni caso sia trattato, come in Rust. Confronta questo approccio con quello a ereditarietà della sezione sugli oggetti: qui i dati sono immutabili (i record) e il comportamento è in una funzione separata, in stile funzionale.

### Chiusure e funzioni di ordine superiore

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆◆</span> Scrivi una funzione di composizione, una memoizzazione generica e un limitatore di frequenza, tutti basati sulle chiusure.</p>

```javascript
// composizione di funzioni: pipe(f, g, h)(x) = h(g(f(x)))
const pipe = (...funzioni) => (valore) => funzioni.reduce((acc, f) => f(acc), valore);

// memoizzazione generica con una chiusura che conserva la cache
function memoizza(funzione) {
  const cache = new Map();
  return (argomento) => {
    if (!cache.has(argomento)) cache.set(argomento, funzione(argomento));
    return cache.get(argomento);
  };
}

// limitatore di frequenza: al massimo `limite` chiamate ogni `ms` millisecondi
function limitatore(limite, ms) {
  // stato privato, invisibile dall'esterno
  let chiamate = [];
  return () => {
    const ora = Date.now();
    chiamate = chiamate.filter((t) => ora - t < ms);
    if (chiamate.length >= limite) return false;
    chiamate.push(ora);
    return true;
  };
}

const normalizza = pipe(
  (s) => s.trim(),
  (s) => s.toLowerCase(),
  (s) => s.replace(/\s+/g, " "),
);
console.log(normalizza("   Rete   LOCALE  Sicura "));       // "rete locale sicura"

const quadratoLento = (n) => { for (let i = 0; i < 1e7; i++); return n * n; };
const quadrato = memoizza(quadratoLento);
console.time("prima"); quadrato(12); console.timeEnd("prima");
console.time("seconda"); quadrato(12); console.timeEnd("seconda");

const permesso = limitatore(3, 1000);
// [true, true, true, false, false]
console.log([1, 2, 3, 4, 5].map(() => permesso()));
```

Il limitatore di frequenza è un piccolo esempio di sicurezza: limitare il numero di tentativi per finestra di tempo è la difesa di base contro gli attacchi a forza bruta sulle password e contro l'abuso delle API. Lo stato (`chiamate`) è privato: nessun codice esterno può azzerarlo, perché esiste solo dentro la chiusura.

## !Progetto del capitolo

!!! progetto "Progetto: lo stesso programma in quattro linguaggi"
    **Obiettivo.** Realizzare lo stesso piccolo programma (un registro dei voti con studenti, materie e voti, letti da un file CSV) in quattro linguaggi di paradigmi diversi, per confrontarne concretamente i concetti studiati nel capitolo.

    **Specifica comune.**

    1. Lettura del file CSV con validazione rigorosa di ogni riga (campi mancanti, voti non numerici o fuori intervallo) e messaggi d'errore con il numero di riga.
    2. Calcolo della media per studente e per materia, dello studente migliore e della distribuzione dei voti.
    3. Stampa di un rapporto ordinato.
    4. Test automatici con almeno dieci casi, compresi file malformati.

    **Linguaggi richiesti.** Python (in stile funzionale, con comprehension e funzioni pure), Java o Kotlin (a oggetti, con record e interfacce), C (procedurale, con gestione manuale della memoria e controllo di ogni allocazione) e Rust (con `Result` e ownership).

    **Relazione.** Una tabella comparativa con numero di righe, tempo di sviluppo, errori incontrati e intercettati dal compilatore, prestazioni su un file da un milione di righe e una riflessione su quali errori ciascun linguaggio rende impossibili.

    **Collegamento con la sicurezza.** Eseguire la versione in C con un file costruito apposta (righe lunghissime, caratteri non ASCII, file vuoto) sotto AddressSanitizer e correggere ogni errore segnalato; confrontare con il comportamento delle altre versioni sugli stessi file.

    **Valutazione suggerita.** Correttezza delle quattro versioni (40%), test (20%), relazione comparativa (30%), qualità del codice (10%).

## !Soluzioni degli esercizi di teoria

1. Python: dinamica e forte. JavaScript: dinamica e debole. Java: statica e forte. C: statica e debole. Rust: statica e forte. TypeScript: statica (verificata prima della traduzione in JavaScript), con le conversioni deboli di JavaScript durante l'esecuzione.
2. `12` (le stringhe diventano numeri con `*`); `"345"` (concatenazione da sinistra); `"75"` (prima 3 + 4 = 7, poi la concatenazione); `true`; `false`.
3. Poiché `x` viene assegnata dentro `f`, Python la considera locale in tutta la funzione, e la `print` la legge prima dell'assegnamento. Se si vuole la variabile globale si dichiara `global x` (sconsigliato); meglio passare il valore come parametro o usare un altro nome.
4. No. Java passa per valore i riferimenti: il metodo scambia le proprie copie dei riferimenti, non le variabili del chiamante. Inoltre `Integer` è immutabile, quindi non si possono nemmeno modificare gli oggetti.
5. Stampa `[1, 2] [1, 2]`: la lista predefinita è creata una sola volta e condivisa tra le chiamate, e le due chiamate restituiscono lo stesso oggetto. Si corregge con `def aggiungi(v, lista=None): if lista is None: lista = []`.
6. Ciascuno dei due oggetti ha almeno un riferimento (quello dell'altro), quindi il contatore non arriva mai a zero anche se nessuno li può più raggiungere. Un collector a tracciamento parte dalle radici e libera tutto ciò che non è raggiungibile, cicli compresi. Python affianca al conteggio un collector dei cicli proprio per questo.
7. `primo` prende in prestito in lettura un elemento di `v`, e `push` richiede un prestito in scrittura mentre quello in lettura è ancora usato. Il problema è reale: `push` può riallocare il vettore in un'altra zona di memoria, e `primo` punterebbe a memoria liberata (uso dopo la liberazione).
8. Per esempio: una classe astratta `Persona` (nome, codice fiscale) estesa da `Docente` e `Studente` (ereditarietà per un "è un"); una `Classe` che contiene un elenco di studenti e un coordinatore (composizione per un "ha un"); un `Indirizzo` contenuto in `Persona`. Le materie insegnate sono meglio un elenco dentro `Docente` che una gerarchia di sottoclassi per materia.
9. Un codice che usa un `Rettangolo` si aspetta che impostare la base non cambi l'altezza (per esempio base 5 e altezza 4 danno area 20); con un `Quadrato` il risultato cambia e il programma si rompe. Meglio due classi indipendenti che implementano un'interfaccia `Forma`, o un quadrato immutabile costruito con il solo lato.
10. In Python: `sum(x * x for x in numeri if x % 2 == 0)`; in JavaScript: `numeri.filter(x => x % 2 === 0).map(x => x * x).reduce((a, b) => a + b, 0)`.
11. Pure: il massimo di una lista e l'hash SHA-256. Non pure: l'ora attuale (dipende dal momento), l'aggiunta a una lista globale (effetto collaterale), la lettura di un file (dipende dallo stato esterno).
12. 1, 4, 3, 2. Il codice sincrono viene eseguito per primo; poi, a stack vuoto, vengono eseguite le microattività (le Promise risolte) e solo dopo le attività ordinarie come i timer, anche con ritardo zero.
13. In caso di eccezione la funzione concede il permesso (*fail open*): un attaccante che riesce a provocare un errore, per esempio con un documento privo di proprietario, ottiene l'accesso. Deve restituire `False` e registrare l'errore (*fail closed*), e l'eccezione catturata dovrebbe essere specifica, non qualsiasi `Exception`.
14. Firmware del sensore: C (o Rust per sistemi embedded, se la piattaforma lo supporta). Analisi dei log: Python o Bash. Backend bancario: Java, Kotlin o C# (o Go), per l'ecosistema maturo e la sicurezza della memoria. Parser di file multimediali esposto a Internet: Rust, per prestazioni e sicurezza della memoria insieme. App Android: Kotlin.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 14 ore: storia e paradigmi (2 ore), tipi (3 ore), visibilità e memoria (3 ore), oggetti (3 ore), funzionale, logico e concorrenza (3 ore).
    - **Un problema, molti linguaggi**: lo stesso esercizio risolto in classe in più linguaggi è il modo più efficace per mostrare che i concetti sono gli stessi e cambia solo la sintassi. Rosetta Code raccoglie migliaia di problemi risolti in centinaia di linguaggi.
    - **Gli strumenti online**: Compiler Explorer per vedere il codice generato, il Rust Playground per sperimentare con il borrow checker senza installare nulla, Python Tutor per visualizzare variabili, riferimenti e chiamate passo per passo (utilissimo per il passaggio dei parametri).
    - **Il gioco delle conversioni**: far indovinare agli studenti il risultato di espressioni JavaScript come quelle dell'esercizio 2 è divertente e rende memorabile il concetto di tipizzazione debole.
    - **Errori comuni**: confondere tipizzazione statica e forte; pensare che Java passi gli oggetti per riferimento; abusare dell'ereditarietà; credere che un garbage collector elimini tutte le perdite di memoria (gli oggetti ancora raggiungibili ma inutili restano).
    - **Verifica**: esercizi 1–7, 10–12 per lo scritto; 8, 9, 13 e 14 per l'orale.

## !Letture consigliate

- M. L. Scott, *Programming Language Pragmatics*, 4ª edizione, Morgan Kaufmann. Il riferimento sui concetti dei linguaggi, dalla sintassi alla gestione della memoria.
- H. Abelson, G. J. Sussman, *Structure and Interpretation of Computer Programs*, 2ª edizione, MIT Press, disponibile gratuitamente online. Un classico che ha formato generazioni di informatici.
- E. Gamma, R. Helm, R. Johnson, J. Vlissides, *Design Patterns*, Addison-Wesley. Il libro della "Gang of Four" sui pattern di progetto a oggetti.
- S. Klabnik, C. Nichols, *The Rust Programming Language*, No Starch Press, disponibile gratuitamente online come "the book".
- B. A. Tate, *Seven Languages in Seven Weeks*, Pragmatic Bookshelf. Un viaggio rapido in sette linguaggi di paradigmi diversi.
- NSA, *Software Memory Safety*, 2022, e CISA, *The Case for Memory Safe Roadmaps*, 2023: i documenti pubblici sulle raccomandazioni per i linguaggi sicuri per la memoria.

