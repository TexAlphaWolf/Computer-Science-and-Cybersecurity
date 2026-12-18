<p class="lead">Python è il linguaggio con cui oggi si impara a programmare, si analizzano i dati, si addestrano i modelli di intelligenza artificiale, si automatizza l'amministrazione dei sistemi e si scrivono gran parte degli strumenti di sicurezza offensiva e difensiva. Il suo successo nasce da una sintassi leggibile, da una libreria standard ricchissima e da un ecosistema di centinaia di migliaia di pacchetti. Questo capitolo lo presenta in modo completo: dal modello di esecuzione ai tipi, dalle funzioni alle classi, dalla concorrenza ai test, fino agli errori di sicurezza più comuni nel codice Python e agli strumenti per evitarli.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - spiegare come CPython esegue un programma e che cosa sono bytecode, interprete e GIL;
    - gestire un progetto con ambienti virtuali, `pip` e `pyproject.toml`;
    - usare con padronanza tipi, nomi e riferimenti, distinguendo oggetti mutabili e immutabili;
    - scegliere la struttura dati adatta conoscendone il costo delle operazioni;
    - scrivere funzioni, generatori, gestori di contesto, classi e dataclass idiomatici;
    - gestire gli errori con le eccezioni e annotare il codice con i tipi;
    - scegliere tra thread, processi e `asyncio` in base al problema;
    - scrivere test con `pytest` e riconoscere le vulnerabilità tipiche del codice Python.

## Il linguaggio e il suo ecosistema

### Storia e filosofia

Guido van Rossum iniziò a scrivere Python durante le vacanze di Natale del 1989, al CWI di Amsterdam, e pubblicò la prima versione nel 1991; il nome viene dal gruppo comico Monty Python, non dal serpente. Python 2.0 (2000) introdusse le list comprehension e il garbage collector dei cicli; **Python 3.0** (2008) ruppe la compatibilità per correggere difetti di progetto, primo fra tutti la confusione tra testo e byte: in Python 3 le stringhe sono sempre Unicode e i byte sono un tipo separato. La migrazione richiese più di un decennio, e Python 2 è stato dichiarato concluso il 1° gennaio 2020.

Il linguaggio evolve tramite le **PEP** (*Python Enhancement Proposal*), documenti pubblici discussi dalla comunità e approvati da un consiglio direttivo di cinque persone (lo *Steering Council*), che dal 2019 ha sostituito il ruolo di "dittatore benevolo a vita" ricoperto da van Rossum. Con la PEP 602 si è passati a una nuova versione ogni anno, in ottobre (dalla 3.9 del 2020), e ciascuna riceve correzioni di sicurezza per cinque anni. Le versioni recenti hanno portato l'operatore di assegnamento in espressione `:=` (3.8), il `match` strutturale (3.10), un interprete più veloce dal 10 al 60% e i gruppi di eccezioni (3.11), una nuova sintassi per i tipi generici (3.12), un interprete interattivo migliorato e le prime versioni sperimentali senza GIL e con compilatore JIT (3.13).

La filosofia del linguaggio è riassunta nello **Zen di Python** (PEP 20), che si legge digitando `import this`: "bello è meglio di brutto", "esplicito è meglio di implicito", "la leggibilità conta", "dovrebbe esserci un modo ovvio, e preferibilmente uno solo, di farlo". La **PEP 8** fissa lo stile del codice: indentazione di quattro spazi, nomi `snake_case` per variabili e funzioni, `CamelCase` per le classi, `MAIUSCOLO` per le costanti, righe non troppo lunghe. In Python l'indentazione non è una questione di stile ma di sintassi: delimita i blocchi al posto delle parentesi graffe.

### Come viene eseguito un programma

L'implementazione di riferimento, **CPython**, è scritta in C. Quando si esegue un file, CPython lo analizza (analisi lessicale e sintattica, capitolo 5), costruisce l'albero sintattico astratto e lo compila in **bytecode**, una sequenza di istruzioni per una macchina virtuale a pila; il bytecode dei moduli importati viene salvato nella cartella `__pycache__` in file `.pyc`, per non ricompilarlo a ogni avvio. La macchina virtuale esegue poi il bytecode istruzione per istruzione. Il modulo `dis` permette di vederlo:

```python
import dis

def area(b, h):
    return b * h / 2

dis.dis(area)
# LOAD_FAST_LOAD_FAST  (b, h)    carica le due variabili locali sulla pila
# BINARY_OP  (*)                  moltiplica i due valori in cima alla pila
# LOAD_CONST  (2)
# BINARY_OP  (/)
# RETURN_VALUE
```

<figure>
<img src="fig/c12_esecuzione.svg" alt="">
<figcaption>Figura – Il percorso di un programma in CPython: il sorgente viene compilato in bytecode, salvato in cache per i moduli importati, ed eseguito dalla macchina virtuale, che usa gli oggetti del runtime e la libreria standard.</figcaption>
</figure>

Poiché ogni istruzione del bytecode è interpretata e ogni valore è un oggetto allocato in memoria, Python puro è da dieci a cento volte più lento del C nei cicli numerici. Nella pratica il problema si aggira in tre modi: usando librerie scritte in C (NumPy, pandas, le librerie di apprendimento automatico, capitoli 23 e 24), che eseguono i cicli pesanti fuori dall'interprete; usando implementazioni alternative come **PyPy**, che ha un compilatore JIT; oppure riscrivendo in C, C++ o Rust le poche funzioni critiche. Esistono anche **MicroPython** e **CircuitPython** per i microcontrollori (capitolo 37), e il progetto **Pyodide** che porta CPython nel browser tramite WebAssembly.

### Il GIL

CPython protegge le proprie strutture interne con il **GIL** (*Global Interpreter Lock*): un solo thread alla volta esegue bytecode Python. Il GIL semplifica l'interprete e le estensioni in C e rende veloci i programmi a un solo thread, ma impedisce ai thread di sfruttare più core per calcoli in Python puro. I thread restano utili per le operazioni di input/output, durante le quali il GIL viene rilasciato, mentre per il calcolo parallelo si usano i processi (sezione 12.9). La PEP 703 ha avviato la rimozione graduale del GIL: Python 3.13 offre una versione sperimentale *free-threaded*, che dalla 3.14 è supportata ufficialmente ma non è ancora quella predefinita, perché molte estensioni in C devono essere adattate.

### Ambienti virtuali e pacchetti

I pacchetti di terze parti si installano dal **PyPI** (*Python Package Index*) con `pip`. Installarli nel Python di sistema è una cattiva idea: progetti diversi richiedono versioni diverse della stessa libreria, e su molte distribuzioni Linux il Python di sistema è usato dal sistema operativo stesso, che lo protegge (PEP 668). La soluzione è un **ambiente virtuale** per ogni progetto, una cartella con una copia dell'interprete e i propri pacchetti:

```text
# Linux e macOS
python3 -m venv .venv
source .venv/bin/activate
pip install requests pytest

# Windows (PowerShell)
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install requests pytest
```

Il file **`pyproject.toml`** (PEP 518 e 621) è il formato standard per descrivere un progetto: nome, versione, dipendenze, strumenti di build e configurazione degli strumenti di qualità. Per bloccare le versioni esatte di tutte le dipendenze, comprese quelle indirette, si usano file di blocco (*lock file*) generati da strumenti come **pip-tools**, **Poetry** o **uv**; quest'ultimo, scritto in Rust, sostituisce `pip` e `venv` ed è molto più veloce.

```toml
[project]
name = "analizzatore-log"
version = "0.3.0"
requires-python = ">=3.11"
dependencies = ["requests>=2.32"]

[project.optional-dependencies]
dev = ["pytest", "ruff", "mypy"]

[project.scripts]
analizza = "analizzatore.cli:main"
```

!!! sicurezza "Le dipendenze sono codice di altri"
    Installare un pacchetto significa eseguire codice scritto da sconosciuti, a volte già durante l'installazione. Su PyPI compaiono regolarmente pacchetti malevoli con nomi simili a quelli famosi (*typosquatting*, per esempio `reqeusts` al posto di `requests`), e nel 2022 il pacchetto legittimo `ctx` fu sostituito da una versione che inviava a un server esterno le variabili d'ambiente, comprese le chiavi di accesso al cloud. Le difese sono: controllare nome e popolarità di ogni pacchetto prima di installarlo, bloccare le versioni con gli hash (`pip install --require-hashes`), controllare le vulnerabilità note con `pip-audit` e ridurre al minimo le dipendenze (capitolo 36).

## Valori, nomi e tipi

### Tutto è un oggetto

In Python ogni valore è un **oggetto**: numeri, stringhe, funzioni, classi e moduli. Ogni oggetto ha un'**identità** (restituita da `id()`, in CPython il suo indirizzo in memoria), un **tipo** (restituito da `type()`) e un **valore**. Le variabili non sono scatole che contengono valori, come in C, ma **nomi** legati a oggetti: l'assegnamento `b = a` non copia nulla, lega il nome `b` allo stesso oggetto di `a`.

```python
a = [1, 2, 3]
b = a              # b e a sono due nomi per la stessa lista
b.append(4)
print(a)           # [1, 2, 3, 4]
print(a is b)      # True: stesso oggetto
c = list(a)        # copia superficiale: un nuovo oggetto
print(c == a, c is a)   # True False
```

<figure>
<img src="fig/c12_nomi.svg" alt="">
<figcaption>Figura – Nomi e oggetti: <code>a</code> e <code>b</code> sono legati alla stessa lista, mentre <code>c</code> è una copia; le liste contengono riferimenti agli elementi, non gli elementi stessi, per cui una copia superficiale condivide gli oggetti interni.</figcaption>
</figure>

L'operatore `==` confronta i valori, `is` le identità. `is` si usa solo per confrontare con `None` (`if x is None`) e con altri oggetti unici: per ottimizzazione CPython riusa gli stessi oggetti per gli interi da −5 a 256 e per molte stringhe brevi, per cui `x is y` può essere vero o falso per valori uguali a seconda di dettagli dell'implementazione.

La distinzione più importante è tra oggetti **immutabili** (`int`, `float`, `bool`, `str`, `bytes`, `tuple`, `frozenset`) e **mutabili** (`list`, `dict`, `set`, `bytearray` e quasi tutte le classi definite dal programmatore). Un'operazione su un oggetto immutabile ne crea uno nuovo: `s = s + "!"` lega `s` a una nuova stringa. Un oggetto mutabile invece si modifica sul posto, e la modifica è visibile da tutti i nomi che lo condividono: è la causa del classico errore dell'argomento predefinito mutabile visto nel capitolo 11.

### I tipi numerici

Gli **interi** (`int`) hanno precisione arbitraria: `2 ** 100` restituisce esattamente 1267650600228229401496703205376, senza overflow. I **float** sono numeri in virgola mobile a 64 bit IEEE 754 (capitolo 1), con i loro limiti: `0.1 + 0.2` vale `0.30000000000000004`. Per i calcoli monetari si usa il modulo `decimal`, per le frazioni esatte `fractions`, per i complessi il tipo `complex` (`3 + 4j`).

La divisione `/` restituisce sempre un float, `//` la divisione intera arrotondata verso meno infinito, per cui `-7 // 2` vale `-4` e non `-3` come in C; coerentemente `%` restituisce un resto con il segno del divisore (`-7 % 3` vale `2`). La funzione `round` usa l'arrotondamento "del banchiere" al pari più vicino: `round(2.5)` vale 2 e `round(3.5)` vale 4, per evitare distorsioni sistematiche nelle somme.

### Testo e byte

Una **stringa** (`str`) è una sequenza immutabile di caratteri Unicode (capitolo 1); un oggetto **`bytes`** è una sequenza immutabile di byte. Si passa dall'una all'altra codificando e decodificando, quasi sempre in UTF-8:

```python
s = "perché"
dati = s.encode("utf-8")     # b'perch\xc3\xa9'
print(len(s), len(dati))     # 6 caratteri, 7 byte
print(dati.decode("utf-8"))  # perché
```

Tutto ciò che arriva dall'esterno (file, rete, processi) è fatto di byte; la regola pratica è decodificare il prima possibile, lavorare con stringhe all'interno del programma e codificare solo all'uscita, specificando sempre la codifica in `open(nome, encoding="utf-8")`. Le **f-string** (`f"{nome} ha {anni} anni"`) sono il modo moderno di formattare: accettano espressioni e specificatori di formato come `f"{x:.2f}"`, `f"{n:>8}"`, `f"{n:08b}"` e la forma di debug `f"{x=}"`, che stampa nome e valore.

### Controllo del flusso

Le strutture di controllo sono `if`/`elif`/`else`, `while` e `for`, che in Python itera sempre su una sequenza o un iteratore, non su un contatore: per gli indici si usa `range`, per avere indice e valore insieme `enumerate`, per scorrere più sequenze in parallelo `zip`. I cicli possono avere un ramo `else`, eseguito se il ciclo termina senza `break`, utile nelle ricerche. L'**operatore tricheco** `:=` assegna dentro un'espressione:

```python
while (riga := file.readline()):
    elabora(riga)

for i, nome in enumerate(["Anna", "Luca"], start=1):
    print(i, nome)

for n in range(2, 30):
    for d in range(2, int(n ** 0.5) + 1):
        if n % d == 0:
            break
    else:                       # nessun divisore trovato
        print(n, "è primo")
```

Dalla versione 3.10 esiste il **`match`** strutturale, che confronta un valore con dei modelli e ne estrae le parti. È molto più di uno `switch`: riconosce sequenze, dizionari, oggetti e condizioni.

```python
def interpreta(comando: str) -> str:
    match comando.split():
        case ["esci"]:
            return "arrivederci"
        case ["vai", ("nord" | "sud" | "est" | "ovest") as dir]:
            return f"vado a {dir}"
        case ["prendi", oggetto, *altri] if not altri:
            return f"prendo {oggetto}"
        case _:
            return "comando non riconosciuto"
```

In un contesto booleano sono considerati **falsi** `False`, `None`, lo zero di ogni tipo numerico e i contenitori vuoti (`""`, `[]`, `{}`, `set()`); tutto il resto è vero. Per questo si scrive `if lista:` e non `if len(lista) > 0:`. Gli operatori `and` e `or` restituiscono uno degli operandi, non necessariamente un booleano: `nome = valore or "anonimo"` assegna un valore predefinito quando `valore` è falso.

Le funzioni predefinite `any` e `all` completano il quadro: restituiscono vero se almeno uno, o rispettivamente tutti, gli elementi di una sequenza sono veri, e si fermano appena il risultato è deciso. Combinate con un'espressione generatrice permettono di scrivere controlli come `if any(p in percorso for p in SOSPETTI):` in una sola riga leggibile, senza cicli né variabili di appoggio; il laboratorio del capitolo ne fa uso.

## Strutture dati

### Liste, tuple, dizionari e insiemi

La **lista** è un array dinamico di riferimenti: accesso per indice in tempo costante, aggiunta in coda in tempo costante ammortizzato, inserimento o rimozione in testa in tempo lineare perché tutti gli elementi vanno spostati (capitolo 4). La **tupla** è una sequenza immutabile, usata per raggruppare valori eterogenei (una coordinata, un record) e come chiave di dizionario. Il **dizionario** è una tabella hash che associa chiavi a valori, con ricerca, inserimento e cancellazione in tempo costante medio; dalla versione 3.7 conserva l'ordine di inserimento. L'**insieme** (`set`) è una tabella hash di sole chiavi, con le operazioni insiemistiche di unione `|`, intersezione `&` e differenza `-`.

| Operazione | `list` | `dict` / `set` | `collections.deque` |
|---|---|---|---|
| accesso per indice o chiave | O(1) | O(1) medio | O(n) |
| `x in contenitore` | O(n) | O(1) medio | O(n) |
| aggiunta in coda | O(1) ammortizzato | O(1) medio | O(1) |
| inserimento o rimozione in testa | O(n) | — | O(1) |
| ordinamento | O(n log n) | — | — |

La conseguenza pratica più importante della tabella è la seconda riga: controllare l'appartenenza a una lista di un milione di elementi richiede di scorrerla, mentre in un insieme è immediato. Convertire una lista in insieme prima di molte ricerche è una delle ottimizzazioni più semplici ed efficaci.

Le chiavi di dizionari e insiemi devono essere **hashable**: il loro hash non deve cambiare nel tempo, il che in pratica significa immutabili. Una tupla di stringhe può essere una chiave, una lista no.

### Slicing e spacchettamento

Le sequenze si indicizzano da zero, e gli indici negativi contano dalla fine (`s[-1]` è l'ultimo elemento). Lo **slicing** `s[inizio:fine:passo]` estrae una sottosequenza, con `fine` escluso: `s[:3]` sono i primi tre elementi, `s[-3:]` gli ultimi tre, `s[::-1]` la sequenza rovesciata. Su una lista lo slicing crea una copia superficiale.

Lo **spacchettamento** assegna gli elementi di una sequenza a più nomi, con un asterisco che raccoglie il resto:

```python
x, y = 3, 4
x, y = y, x                    # scambio senza variabile temporanea
primo, *mezzo, ultimo = [1, 2, 3, 4, 5]
print(mezzo)                   # [2, 3, 4]
for nome, voto in [("Anna", 28), ("Luca", 30)]:
    print(f"{nome}: {voto}")
config = {**predefiniti, **utente}   # unione di dizionari
```

### Le comprehension

Le **comprehension** costruiscono liste, insiemi e dizionari in un'unica espressione dichiarativa (capitolo 11). Le **espressioni generatrici**, tra parentesi tonde, producono i valori uno alla volta senza costruire la lista in memoria, e sono la scelta giusta quando il risultato viene consumato subito da una funzione come `sum`, `max` o `any`.

```python
quadrati = [x * x for x in range(10) if x % 2 == 0]   # [0, 4, 16, 36, 64]
iniziali = {nome[0] for nome in ["Anna", "Aldo", "Bea"]}   # {'A', 'B'}
lunghezze = {p: len(p) for p in ["rete", "pacchetto"]}
totale = sum(len(r) for r in open("log.txt", encoding="utf-8"))
```

Una comprehension è più leggibile di un ciclo finché resta su una riga; con due cicli annidati e più condizioni un ciclo esplicito è quasi sempre più chiaro.

### Il modulo `collections`

La libreria standard aggiunge strutture specializzate. **`deque`** è una coda a doppia estremità, con inserimento e rimozione in tempo costante da entrambi i lati: è la struttura giusta per le code e per la visita in ampiezza dei grafi (capitolo 4). **`Counter`** conta le occorrenze e restituisce i più frequenti con `most_common`. **`defaultdict`** crea automaticamente un valore predefinito per le chiavi mancanti, per esempio una lista vuota quando si raggruppano elementi. **`namedtuple`** crea tuple con campi accessibili per nome. Il modulo **`heapq`** implementa la coda con priorità con un heap binario su una lista, e **`bisect`** la ricerca binaria su liste ordinate.

```python
from collections import Counter, defaultdict, deque

ip = ["10.0.0.5", "10.0.0.7", "10.0.0.5", "10.0.0.5"]
print(Counter(ip).most_common(1))          # [('10.0.0.5', 3)]

per_iniziale = defaultdict(list)
for nome in ["Anna", "Aldo", "Bea"]:
    per_iniziale[nome[0]].append(nome)     # nessun KeyError

coda = deque(["a", "b"])
coda.append("c")
print(coda.popleft())                      # a, in tempo costante
```

### Copie superficiali e profonde

Una **copia superficiale** (`list(a)`, `a[:]`, `a.copy()`, `copy.copy(a)`) crea un nuovo contenitore con gli stessi riferimenti agli elementi; se gli elementi sono mutabili, sono condivisi. Una **copia profonda** (`copy.deepcopy(a)`) copia ricorsivamente anche gli elementi. Il caso tipico è la matrice: `[[0] * 3] * 3` crea una lista di tre riferimenti alla *stessa* riga, per cui modificare `m[0][0]` modifica tutte le righe; la forma corretta è `[[0] * 3 for _ in range(3)]`.

Per gli oggetti definiti dal programmatore, il comportamento delle copie si personalizza con i metodi speciali `__copy__` e `__deepcopy__`, e la funzione `copy.replace` (3.13) crea una copia di una dataclass o di una tupla con nome cambiando solo alcuni campi. In molti casi, però, la soluzione migliore è evitare il problema alla radice usando strutture immutabili: una tupla o una dataclass `frozen` si possono condividere liberamente, senza copie difensive.

## Funzioni

### Parametri e argomenti

Una funzione si definisce con `def` e restituisce un valore con `return`; senza `return` restituisce `None`. Python offre un sistema di parametri molto flessibile: argomenti **posizionali** e **per nome**, valori **predefiniti**, un numero variabile di argomenti posizionali raccolti in una tupla (`*args`) e per nome raccolti in un dizionario (`**kwargs`). Un asterisco isolato rende obbligatori per nome i parametri successivi, una barra rende solo posizionali quelli precedenti.

```python
def connetti(host, porta=443, /, *, timeout=5.0, **opzioni):
    print(host, porta, timeout, opzioni)

connetti("example.org")                         # example.org 443 5.0 {}
connetti("example.org", 8443, timeout=2, tls=True)
# connetti(host="example.org")   errore: host è solo posizionale
# connetti("example.org", 80, 3) errore: timeout va passato per nome
```

Rendere obbligatori per nome i parametri booleani e numerici è una buona pratica: `copia(sorgente, destinazione, sovrascrivi=True)` si legge da solo, mentre `copia(sorgente, destinazione, True)` costringe a consultare la documentazione. Gli asterischi servono anche nella chiamata, per spacchettare una sequenza o un dizionario negli argomenti: `max(*numeri)`, `connetti(**configurazione)`.

I **valori predefiniti** vengono valutati una sola volta, quando la funzione viene definita: un predefinito mutabile come `[]` o `{}` è quindi condiviso tra tutte le chiamate. La forma corretta usa `None` come sentinella e crea il valore dentro la funzione.

### Visibilità: la regola LEGB

Quando si usa un nome, Python lo cerca in quattro ambiti, in quest'ordine: **L**ocale (la funzione in esecuzione), **E**nclosing (le funzioni che la contengono), **G**lobale (il modulo) e **B**uilt-in (i nomi predefiniti come `len` e `print`). Un nome assegnato dentro una funzione è locale per l'intera funzione, salvo dichiarazione `global` o `nonlocal`. Il meccanismo delle chiusure (capitolo 11) nasce proprio dall'ambito *Enclosing*: una funzione interna ricorda le variabili della funzione esterna anche dopo che questa è terminata.

Definire una variabile con lo stesso nome di un built-in (`list = [1, 2]`, `id = 5`, `input = ...`) è un errore frequente tra i principianti: il nome locale nasconde quello predefinito, e la chiamata successiva a `list()` fallisce con un messaggio poco comprensibile.

### Funzioni come oggetti

Le funzioni sono oggetti come gli altri: si assegnano a variabili, si passano come argomenti, si restituiscono. Le funzioni **`lambda`** sono funzioni anonime di una sola espressione, adatte come argomento di `sorted`, `min`, `max`:

```python
studenti = [("Anna", 28), ("Luca", 30), ("Bea", 24)]
print(sorted(studenti, key=lambda s: s[1], reverse=True))
print(max(studenti, key=lambda s: s[1])[0])          # Luca
```

I **decoratori**, già incontrati nel capitolo 11, sono funzioni che ricevono una funzione e ne restituiscono una versione modificata; la sintassi `@decoratore` sopra una definizione equivale a `f = decoratore(f)`. La libreria standard ne contiene molti: `functools.cache` e `lru_cache` per la memorizzazione dei risultati, `functools.wraps` per preservare nome e documentazione della funzione decorata, `property`, `staticmethod` e `classmethod` per le classi, `dataclasses.dataclass` per generare automaticamente i metodi di una classe. I framework web (capitolo 18) li usano per associare funzioni a indirizzi, come `@app.get("/utenti")`.

Ogni funzione, classe e modulo può avere una **docstring**, una stringa posta come prima istruzione, che documenta che cosa fa, i parametri e il valore restituito. È accessibile con `help()` e viene usata dagli editor e dai generatori di documentazione.

## Iteratori, generatori e gestori di contesto

### Il protocollo di iterazione

Il ciclo `for` funziona con qualsiasi oggetto **iterabile**, cioè dotato del metodo `__iter__`, che restituisce un **iteratore**. L'iteratore ha un metodo `__next__` che restituisce l'elemento successivo e solleva l'eccezione `StopIteration` quando gli elementi sono finiti. Il ciclo `for x in sequenza:` equivale a:

```python
it = iter(sequenza)
while True:
    try:
        x = next(it)
    except StopIteration:
        break
    corpo(x)
```

Questo protocollo è il cuore di Python: liste, stringhe, dizionari, file, risultati di `range`, `zip`, `map`, `enumerate` e delle query su database sono tutti iterabili, e tutti funzionano con `for`, con le comprehension e con le funzioni che consumano sequenze.

### Generatori

Un **generatore** è una funzione che contiene `yield`. Chiamarla non esegue il corpo, ma restituisce un iteratore; ogni chiamata a `next` esegue il corpo fino al `yield` successivo, restituisce il valore e **sospende** la funzione conservandone lo stato, fino alla richiesta successiva. I generatori producono i valori pigramente, uno alla volta: possono rappresentare sequenze infinite e permettono di elaborare file di molti gigabyte con memoria costante.

<figure>
<img src="fig/c12_generatori.svg" alt="">
<figcaption>Figura – Una catena di generatori: ogni stadio chiede un valore allo stadio precedente solo quando gli serve, per cui una riga alla volta attraversa l'intera catena e la memoria usata non dipende dalla dimensione del file.</figcaption>
</figure>

```python
def righe(percorso):
    with open(percorso, encoding="utf-8") as f:
        for riga in f:
            yield riga.rstrip("\n")

def errori(sorgente):
    for riga in sorgente:
        if " ERROR " in riga:
            yield riga

def campo(sorgente, n):
    for riga in sorgente:
        yield riga.split()[n]

# catena pigra: legge, filtra ed estrae una riga alla volta
ip_con_errori = campo(errori(righe("server.log")), 2)
for ip in ip_con_errori:
    print(ip)
```

La forma `yield from altro_generatore` delega a un altro generatore tutti i suoi valori. Il modulo **`itertools`** fornisce i mattoni per costruire catene di iteratori: `islice` per prendere i primi elementi di una sequenza anche infinita, `chain` per concatenare, `groupby` per raggruppare elementi consecutivi, `product`, `permutations` e `combinations` per il calcolo combinatorio (capitolo 3), `accumulate` per le somme parziali, `batched` (3.12) per dividere in gruppi di dimensione fissa.

### Gestori di contesto

L'istruzione **`with`** garantisce che una risorsa venga rilasciata anche in caso di eccezione: un file viene chiuso, un lock rilasciato, una transazione confermata o annullata, una connessione restituita al pool. Un oggetto che si usa con `with` è un **gestore di contesto**: ha i metodi `__enter__`, chiamato all'ingresso, e `__exit__`, chiamato all'uscita in ogni caso. Il modo più semplice per scriverne uno è il decoratore `contextlib.contextmanager` applicato a un generatore:

```python
import time
from contextlib import contextmanager

@contextmanager
def cronometro(etichetta):
    inizio = time.perf_counter()
    try:
        yield                        # qui viene eseguito il blocco with
    finally:
        durata = time.perf_counter() - inizio
        print(f"{etichetta}: {durata:.3f} s")

with cronometro("ordinamento"):
    sorted(range(1_000_000, 0, -1))
```

Usare sempre `with` per file, socket e lock è una regola semplice che elimina un'intera famiglia di errori: risorse non rilasciate, file aperti che esauriscono i descrittori del processo (capitolo 2), lock mai rilasciati che bloccano il programma.

## Classi e oggetti

### Classi, istanze e metodi speciali

Una **classe** si definisce con `class`; il metodo `__init__` inizializza una nuova istanza, e il primo parametro di ogni metodo, per convenzione `self`, è l'istanza su cui il metodo è chiamato. Python non ha modificatori di accesso: per convenzione un nome che inizia con un trattino basso (`_saldo`) è riservato all'uso interno, e uno con due trattini (`__saldo`) viene rinominato dall'interprete per evitare conflitti nelle sottoclassi. La filosofia è "siamo tutti adulti consenzienti": l'incapsulamento si basa sulla disciplina, non su un divieto del compilatore.

I **metodi speciali** (detti *dunder*, da *double underscore*) permettono alle classi di integrarsi con il linguaggio: `__repr__` e `__str__` per la rappresentazione testuale, `__eq__` e `__lt__` per i confronti, `__hash__` per l'uso come chiave, `__len__`, `__getitem__` e `__iter__` per comportarsi come contenitori, `__add__` e gli altri operatori aritmetici, `__call__` per rendere un oggetto chiamabile come una funzione, `__enter__` e `__exit__` per i gestori di contesto.

```python
class Vettore:
    def __init__(self, x: float, y: float):
        self.x, self.y = x, y

    def __add__(self, altro: "Vettore") -> "Vettore":
        return Vettore(self.x + altro.x, self.y + altro.y)

    def __abs__(self) -> float:
        return (self.x ** 2 + self.y ** 2) ** 0.5

    def __repr__(self) -> str:
        return f"Vettore({self.x}, {self.y})"

print(Vettore(1, 2) + Vettore(2, 2))   # Vettore(3, 4)
print(abs(Vettore(3, 4)))              # 5.0
```

### Proprietà e dataclass

Una **proprietà** (`@property`) permette di esporre un attributo calcolato o controllato con la sintassi di un attributo normale: si può partire con un attributo pubblico e trasformarlo in proprietà con validazione più avanti, senza cambiare il codice che lo usa. Per questo in Python non si scrivono metodi `get` e `set` di routine come in Java.

Per le classi che servono soprattutto a contenere dati, il decoratore **`@dataclass`** genera automaticamente `__init__`, `__repr__` e `__eq__` a partire dalle annotazioni dei campi; con `frozen=True` rende le istanze immutabili (e quindi utilizzabili come chiavi), con `order=True` genera i confronti, con `slots=True` usa `__slots__`, che riduce la memoria occupata da ogni istanza.

```python
from dataclasses import dataclass, field

@dataclass(frozen=True, order=True)
class Voto:
    studente: str
    materia: str
    valore: int = field(compare=False)

    def __post_init__(self):
        if not 18 <= self.valore <= 30:
            raise ValueError(f"voto fuori intervallo: {self.valore}")

v = Voto("Anna", "Reti", 28)
print(v)                         # Voto(studente='Anna', materia='Reti', valore=28)
```

### Ereditarietà e ordine di risoluzione

Python supporta l'**ereditarietà multipla**. Quando un metodo viene cercato, le classi vengono visitate secondo l'**MRO** (*Method Resolution Order*), calcolato con l'algoritmo di linearizzazione C3, che garantisce che ogni classe compaia prima delle proprie basi e che l'ordine delle basi dichiarato venga rispettato. La funzione `super()` non chiama "la classe madre", ma la classe successiva nell'MRO: è ciò che permette alle classi di cooperare in una gerarchia a diamante senza chiamare due volte lo stesso metodo.

<figure>
<img src="fig/c12_mro.svg" alt="">
<figcaption>Figura – L'ereditarietà a diamante: <code>D</code> eredita da <code>B</code> e <code>C</code>, che ereditano entrambe da <code>A</code>. L'MRO calcolato con C3 è D, B, C, A, object: ogni classe compare una sola volta, prima delle proprie basi.</figcaption>
</figure>

Nella pratica l'ereditarietà multipla si usa quasi solo per le **classi mixin**, piccole classi che aggiungono un comportamento (per esempio la serializzazione in JSON) senza stato proprio. Per definire interfacce si usano le **classi base astratte** del modulo `abc`, che impediscono di istanziare una classe finché non ha implementato tutti i metodi astratti, oppure i **protocolli** (`typing.Protocol`), che descrivono un'interfaccia in modo strutturale: una classe soddisfa il protocollo se ha i metodi richiesti, anche senza dichiararlo. È la versione verificabile staticamente del *duck typing* tipico di Python: "se cammina come un'anatra e fa qua qua come un'anatra, allora è un'anatra".

## Eccezioni

### Sollevare e catturare

Gli errori in Python si segnalano con le **eccezioni** (capitolo 11). Il blocco `try` può avere più clausole `except`, una clausola `else` eseguita solo se non si è verificata alcuna eccezione e una `finally` eseguita sempre. Le eccezioni formano una gerarchia di classi: catturare `OSError` cattura anche `FileNotFoundError` e `PermissionError`.

```python
import json

def carica_configurazione(percorso: str) -> dict:
    try:
        with open(percorso, encoding="utf-8") as f:
            dati = json.load(f)
    except FileNotFoundError:
        return {}                                  # configurazione facoltativa
    except json.JSONDecodeError as e:
        raise ValueError(f"{percorso}: JSON non valido, riga {e.lineno}") from e
    else:
        if not isinstance(dati, dict):
            raise ValueError(f"{percorso}: attesa un oggetto JSON")
        return dati
```

La forma `raise NuovaEccezione(...) from e` collega la nuova eccezione alla causa originale, che viene mostrata nella traccia dello stack: si traduce l'errore nel linguaggio del proprio modulo senza perdere l'informazione. Le eccezioni personalizzate si definiscono come sottoclassi di `Exception`, di solito con una classe base per il modulo da cui derivano quelle specifiche.

Le regole di buona pratica sono poche ma importanti. Catturare solo le eccezioni che si sa gestire, il più vicino possibile al punto in cui si verificano, e mai con un `except:` nudo o un `except Exception: pass`, che nascondono gli errori, compresi quelli di programmazione. Preferire lo stile **EAFP** (*Easier to Ask Forgiveness than Permission*: provare e gestire l'eccezione) allo stile **LBYL** (*Look Before You Leap*: controllare prima), perché il controllo preventivo può diventare falso nell'istante successivo: verificare che un file esista e poi aprirlo è una race condition (TOCTOU, capitolo 31), aprirlo e gestire `FileNotFoundError` no.

Dalla versione 3.11 i **gruppi di eccezioni** (`ExceptionGroup`) e la sintassi `except*` permettono di sollevare e gestire più eccezioni insieme, situazione tipica quando falliscono più attività concorrenti; il metodo `add_note` aggiunge contesto a un'eccezione già sollevata.

## Tipi annotati, moduli e libreria standard

### Le annotazioni di tipo

Python è a tipizzazione dinamica, ma dalla versione 3.5 (PEP 484) permette di **annotare** i tipi di parametri, valori restituiti e variabili. Le annotazioni non vengono controllate durante l'esecuzione: sono verificate prima, da strumenti di analisi statica come **mypy** o **pyright**, e usate dagli editor per il completamento automatico. Su un progetto di qualche migliaio di righe intercettano molti errori prima ancora di eseguire i test, e documentano il codice meglio dei commenti.

```python
from collections.abc import Iterable
from typing import TypedDict

class Evento(TypedDict):
    ip: str
    stato: int

def primo[T](elementi: Iterable[T], predefinito: T | None = None) -> T | None:
    for e in elementi:
        return e
    return predefinito

def errori(eventi: list[Evento]) -> dict[str, int]:
    conteggio: dict[str, int] = {}
    for e in eventi:
        if e["stato"] >= 400:
            conteggio[e["ip"]] = conteggio.get(e["ip"], 0) + 1
    return conteggio
```

La sintassi `def primo[T](...)` per i tipi generici è stata introdotta dalla versione 3.12 (PEP 695); nelle versioni precedenti si usava `T = TypeVar("T")`. L'unione `int | None` è disponibile dalla 3.10, i tipi generici dei contenitori predefiniti come `list[int]` dalla 3.9. Librerie come **Pydantic** usano le annotazioni anche durante l'esecuzione, per validare i dati in ingresso: è il meccanismo su cui si basa il framework web FastAPI (capitolo 18).

### Moduli e pacchetti

Ogni file `.py` è un **modulo**; una cartella di moduli è un **pacchetto**. L'istruzione `import` cerca i moduli nella cartella dello script, nelle cartelle della variabile `PYTHONPATH` e nelle cartelle dei pacchetti installati, nell'ordine dell'elenco `sys.path`, ed esegue il codice del modulo la prima volta che viene importato. Il blocco `if __name__ == "__main__":` contiene il codice da eseguire solo quando il file viene lanciato direttamente e non quando viene importato.

!!! attenzione "L'ordine di ricerca dei moduli"
    Poiché la cartella dello script viene cercata per prima, un file chiamato `random.py`, `json.py` o `email.py` nella stessa cartella nasconde il modulo della libreria standard con lo stesso nome. Per uno studente è un errore misterioso; per un attaccante che può scrivere in una cartella da cui viene lanciato uno script privilegiato è un modo per fargli eseguire codice arbitrario (*module hijacking*). Lo stesso vale per le cartelle scrivibili presenti in `PYTHONPATH`.

### La libreria standard

Python è distribuito "con le batterie incluse": la libreria standard copre la maggior parte delle esigenze comuni senza pacchetti esterni. I moduli più usati sono:

- **`pathlib`** per i percorsi dei file in modo indipendente dal sistema operativo, **`shutil`** per copiare e spostare, **`os`** per l'interfaccia con il sistema;
- **`json`**, **`csv`**, **`tomllib`** (in sola lettura), **`sqlite3`** per un database SQL incorporato (capitolo 19), **`zipfile`** e **`tarfile`** per gli archivi;
- **`re`** per le espressioni regolari (capitolo 5), **`datetime`** e **`zoneinfo`** per date e fusi orari;
- **`argparse`** per gli argomenti da riga di comando, **`logging`** per i registri, **`subprocess`** per lanciare altri programmi;
- **`socket`**, **`ssl`**, **`http.server`**, **`urllib`** e **`ipaddress`** per la rete (capitoli 7 e 8);
- **`hashlib`**, **`hmac`** e **`secrets`** per la crittografia di base (capitolo 27);
- **`unittest`**, **`doctest`** e **`timeit`** per test e misure delle prestazioni.

Tra i pacchetti esterni più diffusi ci sono **requests** e **httpx** per HTTP, **NumPy**, **pandas** e **matplotlib** per i dati (capitolo 23), **Flask**, **Django** e **FastAPI** per il web (capitolo 18), **Scapy** per costruire e analizzare pacchetti di rete, **cryptography** per la crittografia avanzata, **paramiko** per SSH e **pwntools** per lo sviluppo di exploit nelle competizioni CTF.

## Concorrenza

### Thread, processi e asyncio

Python offre tre modelli di concorrenza (capitolo 11), con un ambito d'uso preciso dovuto al GIL.

- **Thread** (`threading`, `concurrent.futures.ThreadPoolExecutor`): condividono la memoria e, con il GIL, non eseguono bytecode in parallelo. Sono adatti ai compiti limitati dall'input/output, come scaricare molte pagine o interrogare molti server, durante i quali il GIL viene rilasciato.
- **Processi** (`multiprocessing`, `ProcessPoolExecutor`): ogni processo ha il proprio interprete e il proprio GIL, quindi sfruttano tutti i core. Sono adatti al calcolo intensivo, ma i dati scambiati devono essere serializzati e copiati tra i processi.
- **`asyncio`**: un solo thread con un ciclo di eventi che alterna migliaia di coroutine (`async def`), ciascuna delle quali cede il controllo quando attende con `await`. È il modello più efficiente per moltissime connessioni contemporanee, ma richiede che tutte le librerie usate siano asincrone: una chiamata bloccante ferma l'intero ciclo.

<figure>
<img src="fig/c12_concorrenza.svg" alt="">
<figcaption>Figura – Tre modi di eseguire quattro attività: i thread si alternano sul GIL e guadagnano solo durante le attese di input/output; i processi lavorano davvero in parallelo su core diversi; asyncio alterna le coroutine su un solo thread, passando all'una o all'altra a ogni <code>await</code>.</figcaption>
</figure>

L'interfaccia `concurrent.futures` è la più semplice per i primi due modelli: si passa la funzione e l'elenco dei dati a un *pool* di esecutori, e cambiare da thread a processi richiede di cambiare una sola parola.

```python
from concurrent.futures import ThreadPoolExecutor
import urllib.request

def dimensione(url: str) -> tuple[str, int]:
    with urllib.request.urlopen(url, timeout=10) as r:
        return url, len(r.read())

indirizzi = ["https://www.python.org", "https://docs.python.org"]
with ThreadPoolExecutor(max_workers=8) as pool:
    for url, n in pool.map(dimensione, indirizzi):
        print(f"{url}: {n} byte")
```

Con `asyncio` si scrivono coroutine con `async def` e si attendono con `await`. `asyncio.gather` e, dalla 3.11, i **`TaskGroup`** eseguono più coroutine contemporaneamente; `asyncio.timeout` limita la durata di un'operazione. Il laboratorio di questo capitolo usa `asyncio` per verificare in parallelo le porte aperte di un host.

```python
import asyncio

async def attività(nome: str, secondi: float) -> str:
    await asyncio.sleep(secondi)          # cede il controllo durante l'attesa
    return f"{nome} completata"

async def principale():
    async with asyncio.TaskGroup() as tg:
        a = tg.create_task(attività("A", 0.3))
        b = tg.create_task(attività("B", 0.1))
    print(a.result(), b.result())         # in tutto circa 0,3 s, non 0,4

asyncio.run(principale())
```

## Test e qualità del codice

### pytest

Il modulo `unittest` della libreria standard segue lo stile di JUnit, con classi e metodi di asserzione; nella pratica il framework più usato è **pytest**, in cui un test è una semplice funzione il cui nome inizia con `test_` e che usa l'istruzione `assert`. pytest analizza l'asserzione fallita e mostra i valori coinvolti; le **fixture** forniscono ai test le risorse di cui hanno bisogno (file temporanei, database di prova, client HTTP) e il decoratore `parametrize` esegue lo stesso test su molti casi.

```python
import pytest
from voti import media, carica, Voto

def test_media_semplice():
    assert media([24, 28, 30]) == pytest.approx(27.333, rel=1e-3)

@pytest.mark.parametrize("valore", [17, 31, -1])
def test_voto_fuori_intervallo(valore):
    with pytest.raises(ValueError):
        Voto("Anna", "Reti", valore)

def test_file_vuoto(tmp_path):
    f = tmp_path / "voti.csv"           # fixture: cartella temporanea
    f.write_text("", encoding="utf-8")
    assert carica(f) == []
```

La **copertura** del codice (*coverage*), misurata con `pytest --cov`, indica quali righe sono state eseguite dai test: una copertura bassa segnala parti mai provate, una alta non garantisce l'assenza di errori. Il **test basato sulle proprietà**, con la libreria **Hypothesis**, genera automaticamente centinaia di input casuali e verifica che valgano delle proprietà generali (per esempio che decodificare ciò che si è codificato restituisca l'originale), trovando casi limite che nessuno avrebbe scritto a mano; è parente stretto del *fuzzing* (capitolo 31).

### Gli strumenti di qualità

Un progetto Python moderno usa pochi strumenti, configurati in `pyproject.toml` ed eseguiti automaticamente prima di ogni commit e nella pipeline di integrazione continua (capitolo 39): **Ruff** (scritto in Rust) come analizzatore di stile ed errori e come formattatore compatibile con **Black**, **mypy** o **pyright** per i tipi, **pytest** per i test, **Bandit** per le vulnerabilità tipiche del codice Python e **pip-audit** per quelle note delle dipendenze. La formattazione automatica elimina le discussioni sullo stile durante le revisioni del codice, che possono concentrarsi sulla logica.

## Python e la sicurezza

### Errori di sicurezza tipici

Python elimina gli errori di memoria del C (capitolo 13), ma non le vulnerabilità logiche e di iniezione. Le più frequenti nel codice Python sono le seguenti.

- **`eval` ed `exec` su dati esterni** eseguono codice arbitrario. Per interpretare letterali si usa `ast.literal_eval`, per i dati strutturati `json`.
- **Deserializzazione con `pickle`**: caricare un file pickle equivale a eseguire un programma, perché il formato può chiedere di chiamare qualsiasi funzione durante la ricostruzione degli oggetti. Lo stesso vale per `yaml.load` senza un caricatore sicuro (si usa `yaml.safe_load`), per `shelve` e per i modelli di apprendimento automatico salvati in pickle (capitolo 24). I dati non fidati si scambiano in JSON.
- **Iniezione di comandi**: `subprocess.run(f"ping {host}", shell=True)` passa la stringa alla shell, e un `host` come `8.8.8.8; rm -rf ~` esegue il secondo comando. La forma sicura passa un elenco di argomenti senza shell: `subprocess.run(["ping", "-c", "1", host])`.
- **Iniezione SQL**: si usano sempre le query parametrizzate, `cur.execute("SELECT * FROM utenti WHERE nome = ?", (nome,))`, mai la formattazione di stringhe (capitolo 19).
- **Attraversamento di percorsi**: unire un nome di file ricevuto dall'utente a una cartella permette di uscirne con `../`. Si risolve il percorso e si verifica che sia ancora dentro la cartella con `Path.resolve()` e `is_relative_to`; `tarfile.extractall` e `zipfile` vanno usati con i filtri di estrazione (`filter="data"` per tarfile).
- **Numeri casuali prevedibili**: il modulo `random` usa il generatore Mersenne Twister, il cui stato si ricostruisce osservando 624 uscite consecutive a 32 bit. Token, password e chiavi si generano con `secrets` (`secrets.token_urlsafe(32)`).
- **Confronti non a tempo costante**: per verificare un token o un HMAC si usa `hmac.compare_digest`, che impiega lo stesso tempo qualunque sia il primo carattere diverso, e non `==`, che si ferma alla prima differenza e permette attacchi a tempo.
- **Espressioni regolari catastrofiche**: un'espressione come `(a+)+$` su una stringa di molte `a` seguite da un carattere diverso richiede un tempo esponenziale (ReDoS, capitolo 5); un servizio che applica espressioni regolari a input esterni deve evitarle o limitare la lunghezza degli input.

!!! sicurezza "Python come strumento di sicurezza"
    Python è anche il linguaggio più usato da chi fa sicurezza. Gli analisti lo usano per elaborare log e indicatori di compromissione, interrogare le API dei SIEM e automatizzare la risposta agli incidenti (capitolo 33); i penetration tester per scrivere exploit, scanner e strumenti di attacco su misura con Scapy, requests e pwntools (capitolo 32); gli analisti forensi con framework come Volatility, scritto in Python, per analizzare la memoria (capitolo 34). Imparare bene Python è quindi un investimento diretto per chi vuole lavorare nella sicurezza, e ogni capitolo della Parte V contiene laboratori in questo linguaggio.

## !Riepilogo

- CPython compila il sorgente in bytecode e lo esegue su una macchina virtuale a pila; il GIL permette a un solo thread alla volta di eseguire bytecode, limite che le versioni *free-threaded* stanno superando.
- Ogni progetto va isolato in un ambiente virtuale, descritto da `pyproject.toml`, con le dipendenze bloccate e controllate: i pacchetti sono codice di terzi.
- Le variabili sono nomi legati a oggetti; l'assegnamento non copia. La distinzione tra oggetti mutabili e immutabili spiega gran parte degli errori dei principianti.
- Liste, tuple, dizionari e insiemi hanno costi diversi: la ricerca in un insieme o in un dizionario è in tempo costante, in una lista lineare. Il modulo `collections` aggiunge `deque`, `Counter` e `defaultdict`.
- Le funzioni accettano parametri posizionali, per nome, variabili e solo per nome; i nomi si risolvono secondo la regola LEGB.
- Iteratori e generatori elaborano i dati pigramente, con memoria costante; i gestori di contesto (`with`) garantiscono il rilascio delle risorse.
- Classi, metodi speciali, proprietà e dataclass permettono di integrare i propri tipi con il linguaggio; l'MRO stabilisce l'ordine di ricerca dei metodi.
- Le eccezioni si catturano in modo specifico e si concatenano con `raise ... from`; lo stile EAFP evita le race condition dei controlli preventivi.
- Le annotazioni di tipo, verificate da mypy o pyright, documentano il codice e intercettano errori prima dell'esecuzione.
- Thread per l'input/output, processi per il calcolo, `asyncio` per moltissime connessioni contemporanee.
- pytest, Ruff, mypy, Bandit e pip-audit sono gli strumenti di base della qualità; `eval`, `pickle`, `shell=True`, la formattazione delle query e `random` per i segreti sono gli errori di sicurezza da evitare.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Che cosa sono il bytecode e la cartella <code>__pycache__</code>? Perché lo script principale non viene salvato in cache?</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Perché è sconsigliato installare pacchetti con <code>pip</code> nel Python di sistema? Scrivi i comandi per creare e attivare un ambiente virtuale su Linux e su Windows.</p>
<p class="esercizio"><span class="liv">◆</span> <b>3.</b> Che cosa stampano <code>-7 // 2</code>, <code>-7 % 3</code>, <code>round(2.5)</code>, <code>10 / 5</code>, <code>bool("0")</code>, <code>"" or [] or 7</code>?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Spiega l'output di questo codice e correggilo perché crei una matrice 3 × 3 indipendente.</p>

```python
m = [[0] * 3] * 3
m[0][0] = 1
print(m)            # [[1, 0, 0], [1, 0, 0], [1, 0, 0]]
```

<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Una tupla è immutabile, eppure <code>t = (1, [2, 3]); t[1].append(4)</code> funziona. Perché? Una tupla del genere può essere chiave di un dizionario?</p>
<p class="esercizio"><span class="liv">◆</span> <b>6.</b> Un programma controlla per centomila volte se un indirizzo IP è presente in un elenco di cinquantamila indirizzi bloccati. Quale struttura dati usi e perché? Stima il numero di confronti con una lista e con un insieme.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Che cosa stampa il codice seguente? Perché la seconda lista è vuota?</p>

```python
def f():
    yield 1
    yield 2

g = f()
print(list(g), list(g))
```

<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Che differenza c'è tra lo stile EAFP e LBYL? Perché, nell'accesso ai file, EAFP è anche più sicuro?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Calcola l'MRO di <code>class D(B, C)</code> con <code>class B(A)</code> e <code>class C(A)</code>. Che cosa chiama <code>super().saluta()</code> dentro il metodo <code>saluta</code> di <code>B</code>, quando l'oggetto è un'istanza di <code>D</code>?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Per ciascun compito scegli tra thread, processi e <code>asyncio</code>: scaricare 500 pagine web; ridimensionare 2000 fotografie; un server di chat con 10 000 client connessi; calcolare gli hash SHA-256 di 100 file da 1 GB su un disco veloce.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Le annotazioni di tipo vengono controllate durante l'esecuzione? Che cosa succede eseguendo <code>def f(x: int) -> int: return x * 2</code> con <code>f("ab")</code>?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Trova le vulnerabilità in questa funzione di un'applicazione web e riscrivila in modo sicuro.</p>

```python
def diagnostica(richiesta):
    host = richiesta.args["host"]
    out = subprocess.run(f"ping -c 1 {host}", shell=True,
                         capture_output=True, text=True)
    token = str(random.randint(0, 10**6))
    return out.stdout, token
```

<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Perché caricare con <code>pickle.load</code> un file ricevuto da un utente equivale a eseguire il suo codice? Con che cosa lo sostituisci?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> Perché per verificare un token si usa <code>hmac.compare_digest(a, b)</code> e non <code>a == b</code>? Descrivi come un attaccante potrebbe sfruttare la differenza.</p>

## !Laboratorio di programmazione

### Un analizzatore di log con test

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Scrivi uno strumento da riga di comando che legga un log di accesso di un server web, calcoli le statistiche per indirizzo e per classe di stato e segnali le richieste sospette, con una suite di test pytest.</p>

Il programma combina gran parte del capitolo: un'espressione regolare con gruppi nominati, un generatore che legge il file una riga alla volta segnalando quelle malformate, una dataclass immutabile per le richieste, `Counter` per le statistiche e `argparse` per l'interfaccia.

```python
"""Analizzatore di log di accesso in formato Apache/Nginx (Common Log Format)."""
import argparse
import re
import sys
from collections import Counter
from dataclasses import dataclass
from datetime import datetime
from pathlib import Path
from typing import Iterator

RIGA = re.compile(
    r'(?P<ip>\S+) \S+ \S+ \[(?P<data>[^\]]+)\] '
    r'"(?P<metodo>[A-Z]+) (?P<percorso>\S+) [^"]*" '
    r'(?P<stato>\d{3}) (?P<byte>\d+|-)'
)
SOSPETTI = ("../", "/etc/passwd", "union select", "<script", "/wp-login.php")


@dataclass(frozen=True, slots=True)
class Richiesta:
    ip: str
    istante: datetime
    metodo: str
    percorso: str
    stato: int
    byte: int


def leggi(percorso: Path) -> Iterator[Richiesta]:
    """Genera le richieste valide; segnala su stderr le righe malformate."""
    with percorso.open(encoding="utf-8", errors="replace") as f:
        for n, riga in enumerate(f, start=1):
            m = RIGA.match(riga)
            if not m:
                print(f"riga {n} ignorata: formato non riconosciuto", file=sys.stderr)
                continue
            yield Richiesta(
                ip=m["ip"],
                istante=datetime.strptime(m["data"], "%d/%b/%Y:%H:%M:%S %z"),
                metodo=m["metodo"],
                percorso=m["percorso"],
                stato=int(m["stato"]),
                byte=0 if m["byte"] == "-" else int(m["byte"]),
            )


def sospetta(r: Richiesta) -> bool:
    p = r.percorso.lower().replace("%20", " ")
    return any(s in p for s in SOSPETTI)


def main(argv: list[str] | None = None) -> int:
    ap = argparse.ArgumentParser(description="Statistiche su un log di accesso")
    ap.add_argument("file", type=Path)
    ap.add_argument("--primi", type=int, default=3, help="quanti IP mostrare")
    args = ap.parse_args(argv)

    richieste = list(leggi(args.file))
    if not richieste:
        print("nessuna richiesta valida")
        return 1
    per_ip = Counter(r.ip for r in richieste)
    errori = Counter(r.ip for r in richieste if r.stato >= 400)
    stati = Counter(r.stato // 100 * 100 for r in richieste)
    totale_byte = sum(r.byte for r in richieste)

    print(f"richieste: {len(richieste)}, byte inviati: {totale_byte}")
    print("classi di stato:", dict(sorted(stati.items())))
    for ip, n in per_ip.most_common(args.primi):
        print(f"  {ip:<15} {n:>4} richieste, {errori[ip]:>3} errori")
    for r in filter(sospetta, richieste):
        print(f"SOSPETTA {r.istante:%H:%M:%S} {r.ip} {r.metodo} {r.percorso}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

Su un piccolo log di prova con otto righe, una delle quali malformata, l'output è:

```text
riga 4 ignorata: formato non riconosciuto
richieste: 7, byte inviati: 25999
classi di stato: {200: 2, 300: 1, 400: 3, 500: 1}
  10.0.0.5           3 richieste,   1 errori
  203.0.113.9        3 richieste,   3 errori
  10.0.0.7           1 richieste,   0 errori
SOSPETTA 10:01:15 203.0.113.9 GET /../../etc/passwd
SOSPETTA 10:01:16 203.0.113.9 GET /wp-login.php
SOSPETTA 10:02:30 203.0.113.9 GET /p?id=1%20UNION%20SELECT%20pw
```

I test, nel file `test_analizza.py`, usano la fixture `tmp_path` per creare file temporanei e `capsys` per controllare i messaggi su stderr; si eseguono con `python -m pytest -q`.

```python
from pathlib import Path
from analizza_log import leggi, sospetta, main


def scrivi(tmp_path: Path, testo: str) -> Path:
    f = tmp_path / "log.txt"
    f.write_text(testo, encoding="utf-8")
    return f


RIGA = '1.2.3.4 - - [12/Mar/2026:10:00:01 +0100] "GET {} HTTP/1.1" {} {}\n'


def test_riga_valida(tmp_path):
    (r,) = leggi(scrivi(tmp_path, RIGA.format("/", 200, 10)))
    assert (r.ip, r.stato, r.byte) == ("1.2.3.4", 200, 10)


def test_byte_trattino(tmp_path):
    (r,) = leggi(scrivi(tmp_path, RIGA.format("/", 304, "-")))
    assert r.byte == 0


def test_riga_malformata_ignorata(tmp_path, capsys):
    assert list(leggi(scrivi(tmp_path, "spazzatura\n"))) == []
    assert "riga 1 ignorata" in capsys.readouterr().err


def test_percorsi_sospetti(tmp_path):
    testo = RIGA.format("/../etc/passwd", 400, 0) + RIGA.format("/home", 200, 1)
    a, b = leggi(scrivi(tmp_path, testo))
    assert sospetta(a) and not sospetta(b)


def test_file_vuoto(tmp_path):
    assert main([str(scrivi(tmp_path, ""))]) == 1
```

Estensioni: riconoscere i tentativi di forza bruta (più di dieci risposte 401 dallo stesso indirizzo in un minuto), produrre il rapporto in JSON con un'opzione `--json`, decodificare correttamente tutte le sequenze `%xx` con `urllib.parse.unquote` prima del controllo dei percorsi sospetti.

### Uno scanner di porte asincrono

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Usa <code>asyncio</code> per verificare in parallelo quali porte TCP sono aperte su un host, leggendo il banner dei servizi che ne inviano uno.</p>

Ogni porta è una coroutine che tenta la connessione con un tempo massimo; un semaforo limita il numero di connessioni contemporanee, per non esaurire i descrittori di file del sistema (capitolo 2) e non sovraccaricare la rete. Si distingue la porta chiusa (il sistema risponde con un RST, capitolo 8) da quella filtrata (nessuna risposta entro il tempo massimo, tipicamente per un firewall).

```python
"""Verifica concorrente delle porte TCP aperte su un host (solo host autorizzati!)."""
import asyncio
import sys
import time


async def prova(host: str, porta: int, limite: asyncio.Semaphore,
                attesa: float) -> tuple[int, str]:
    async with limite:                  # al massimo N connessioni insieme
        try:
            async with asyncio.timeout(attesa):
                lettore, scrittore = await asyncio.open_connection(host, porta)
        except TimeoutError:
            return porta, "filtrata"
        except ConnectionRefusedError:
            return porta, "chiusa"
        except OSError as e:
            return porta, f"errore ({e.strerror})"
        try:                            # prova a leggere un banner, se c'è
            async with asyncio.timeout(0.3):
                banner = await lettore.read(64)
        except TimeoutError:
            banner = b""
        scrittore.close()
        await scrittore.wait_closed()
        testo = banner.decode("ascii", "replace").strip()
        return porta, "aperta" + (f"  «{testo}»" if testo else "")


async def scansiona(host: str, porte: range, simultanee: int = 200,
                    attesa: float = 1.0) -> list[tuple[int, str]]:
    limite = asyncio.Semaphore(simultanee)
    compiti = [prova(host, p, limite, attesa) for p in porte]
    return await asyncio.gather(*compiti)


def main() -> None:
    host = sys.argv[1] if len(sys.argv) > 1 else "127.0.0.1"
    inizio = time.perf_counter()
    risultati = asyncio.run(scansiona(host, range(1, 10001)))
    aperte = [(p, s) for p, s in risultati if s.startswith("aperta")]
    for porta, stato in aperte:
        print(f"{porta:>5}/tcp  {stato}")
    durata = time.perf_counter() - inizio
    print(f"{len(risultati)} porte verificate in {durata:.1f} s, "
          f"{len(aperte)} aperte")


if __name__ == "__main__":
    main()
```

Eseguito su un computer con due servizi di prova, uno che invia un banner SSH sulla porta 2222 e uno silenzioso sulla 8080, verifica diecimila porte in meno di un secondo:

```text
 2222/tcp  aperta  «SSH-2.0-OpenSSH_9.6»
 8080/tcp  aperta
10000 porte verificate in 0.8 s, 2 aperte
```

!!! attenzione "Solo su sistemi autorizzati"
    Scansionare le porte di sistemi altrui senza autorizzazione scritta è vietato in molti ordinamenti e, in Italia, può configurare il reato di accesso abusivo o comunque violare i contratti dei fornitori di rete (capitoli 32 e 38). Il laboratorio si svolge su `127.0.0.1`, su macchine virtuali proprie o su ambienti predisposti, come quelli delle piattaforme di addestramento.

Estensioni: confrontare i tempi con una versione sequenziale e con una a thread (`ThreadPoolExecutor`); aggiungere il riconoscimento dei servizi più comuni dal banner; confrontare i risultati con quelli di `nmap -sT` sulla stessa macchina.

### Integrità dei file con hash e HMAC

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Costruisci un manifesto delle impronte SHA-256 di tutti i file di una cartella, firmato con HMAC, e verifica in seguito se qualche file è stato modificato, aggiunto o rimosso.</p>

È il principio degli strumenti di controllo dell'integrità come AIDE e Tripwire, usati per scoprire le modifiche non autorizzate ai file di un server, per esempio una *web shell* caricata da un attaccante (capitolo 33). Il manifesto da solo non basta: un attaccante che modifica un file potrebbe aggiornare anche il suo hash; la firma HMAC con una chiave segreta, conservata altrove, lo impedisce (capitolo 27).

```python
"""Manifesto firmato con HMAC-SHA256 per verificare l'integrità di una cartella."""
import hashlib
import hmac
import json
import os
import sys
from pathlib import Path


def impronta(file: Path, blocco: int = 1 << 16) -> str:
    h = hashlib.sha256()
    with file.open("rb") as f:
        while dati := f.read(blocco):   # memoria costante anche per file enormi
            h.update(dati)
    return h.hexdigest()


def manifesto(cartella: Path) -> dict[str, str]:
    return {
        f.relative_to(cartella).as_posix(): impronta(f)
        for f in sorted(cartella.rglob("*"))
        if f.is_file() and f.name != "MANIFESTO.json"
    }


def firma(dati: dict[str, str], chiave: bytes) -> str:
    testo = json.dumps(dati, sort_keys=True, separators=(",", ":")).encode()
    return hmac.new(chiave, testo, hashlib.sha256).hexdigest()


def crea(cartella: Path, chiave: bytes) -> None:
    dati = manifesto(cartella)
    doc = {"file": dati, "hmac": firma(dati, chiave)}
    (cartella / "MANIFESTO.json").write_text(json.dumps(doc, indent=2))
    print(f"manifesto creato: {len(dati)} file")


def verifica(cartella: Path, chiave: bytes) -> bool:
    doc = json.loads((cartella / "MANIFESTO.json").read_text())
    if not hmac.compare_digest(doc["hmac"], firma(doc["file"], chiave)):
        print("MANIFESTO ALTERATO: firma non valida")
        return False
    attesi, attuali = doc["file"], manifesto(cartella)
    ok = True
    for nome in sorted(attesi.keys() | attuali.keys()):
        if nome not in attuali:
            print(f"mancante:   {nome}")
        elif nome not in attesi:
            print(f"aggiunto:   {nome}")
        elif attesi[nome] != attuali[nome]:
            print(f"modificato: {nome}")
        else:
            continue
        ok = False
    print("integrità verificata" if ok else "INTEGRITÀ VIOLATA")
    return ok


if __name__ == "__main__":
    chiave = os.environ.get("CHIAVE_MANIFESTO", "").encode()
    if len(chiave) < 32:
        sys.exit("imposta CHIAVE_MANIFESTO (almeno 32 caratteri casuali)")
    comando, cartella = sys.argv[1], Path(sys.argv[2])
    if comando == "crea":
        crea(cartella, chiave)
    else:
        sys.exit(0 if verifica(cartella, chiave) else 1)
```

Si prova creando il manifesto, modificando un file, cancellandone un altro e aggiungendone un terzo; infine si altera il manifesto stesso:

```text
$ export CHIAVE_MANIFESTO=$(python3 -c \
    "import secrets; print(secrets.token_urlsafe(32))")
$ python3 integrita.py crea sito
manifesto creato: 3 file
$ python3 integrita.py verifica sito
integrità verificata
$ python3 integrita.py verifica sito      # dopo le modifiche
modificato: index.html
mancante:   note.txt
aggiunto:   nuovo.php
INTEGRITÀ VIOLATA
$ python3 integrita.py verifica sito      # dopo aver alterato il manifesto
MANIFESTO ALTERATO: firma non valida
```

Estensioni: salvare anche permessi e proprietario dei file; eseguire la verifica periodicamente con `cron` o un timer di systemd e inviare un avviso quando fallisce; sostituire l'HMAC con una firma Ed25519 (libreria `cryptography`), in modo che la macchina verificata conosca solo la chiave pubblica.

### Python e C insieme

<p class="esercizio"><span class="lang">Python</span><span class="lang">C</span><span class="liv">◆◆</span> Conta i numeri primi fino a dieci milioni con il crivello di Eratostene (capitolo 4) in Python puro, in Python con le operazioni sulle fette e in C chiamato da Python con <code>ctypes</code>; confronta i tempi.</p>

```c
/* crivello.c - compilare con: gcc -O2 -shared -fPIC -o libcrivello.so crivello.c */
#include <stdlib.h>
#include <string.h>

long conta_primi(long n)
{
    if (n < 2)
        return 0;
    unsigned char *composto = calloc((size_t)n + 1, 1);
    if (composto == NULL)
        return -1;                      /* allocazione fallita */
    long conteggio = 0;
    for (long i = 2; i <= n; i++) {
        if (composto[i])
            continue;
        conteggio++;
        for (long j = i * i; j <= n; j += i)
            composto[j] = 1;
    }
    free(composto);
    return conteggio;
}
```

```python
import ctypes
import time
from pathlib import Path


def conta_puro(n: int) -> int:
    composto = [False] * (n + 1)
    conteggio = 0
    for i in range(2, n + 1):
        if composto[i]:
            continue
        conteggio += 1
        for j in range(i * i, n + 1, i):
            composto[j] = True
    return conteggio


def conta_slicing(n: int) -> int:
    primo = bytearray([1]) * (n + 1)
    primo[0:2] = b"\x00\x00"
    for i in range(2, int(n ** 0.5) + 1):
        if primo[i]:                    # l'assegnamento a fette gira in C
            primo[i * i :: i] = bytes(len(range(i * i, n + 1, i)))
    return sum(primo)


lib = ctypes.CDLL(str(Path(__file__).with_name("libcrivello.so")))
lib.conta_primi.argtypes = [ctypes.c_long]  # dichiarare i tipi è obbligatorio:
lib.conta_primi.restype = ctypes.c_long     # ctypes non legge l'header C

N = 10_000_000
for nome, f in [("Python puro", conta_puro), ("Python + slicing", conta_slicing),
                ("C con ctypes", lib.conta_primi)]:
    inizio = time.perf_counter()
    risultato = f(N)
    print(f"{nome:<18} {risultato:>8} primi  {time.perf_counter() - inizio:7.3f} s")
```

```text
$ gcc -O2 -Wall -Wextra -shared -fPIC -o libcrivello.so crivello.c
$ python3 confronto.py
Python puro          664579 primi    1.074 s
Python + slicing     664579 primi    0.080 s
C con ctypes         664579 primi    0.041 s
```

Il risultato illustra la regola pratica delle prestazioni in Python: il guadagno più grande non viene dal C, ma dallo spostare il ciclo interno dentro una primitiva già scritta in C (qui l'assegnamento a una fetta di `bytearray`), ed è lo stesso principio su cui si basano NumPy e pandas. La chiamata diretta al C guadagna un ulteriore fattore due, ma richiede di compilare per ogni piattaforma e porta con sé i rischi del C: dichiarare male i tipi con `ctypes` o dimenticare il controllo di `calloc` produce errori di memoria che Python non può intercettare.

Estensioni: misurare i tempi con `timeit` ripetendo le misure; provare la versione Python con PyPy; riscrivere la funzione C con un bit per numero invece di un byte e misurare la differenza.

## !Progetto del capitolo

!!! progetto "Progetto: un gestore di password da riga di comando"
    **Obiettivo.** Realizzare in Python un gestore di password personale, cifrato, utilizzabile da terminale, curando allo stesso modo la correttezza, i test e la sicurezza.

    **Requisiti funzionali.**

    1. Comandi `init`, `aggiungi`, `mostra`, `elenca`, `rimuovi`, `genera` e `cambia-master`, con `argparse` e un aiuto chiaro.
    2. Archivio in un unico file JSON cifrato con AES-GCM (libreria `cryptography`), con chiave derivata dalla password principale tramite scrypt o Argon2 e un sale casuale salvato nel file (capitolo 27).
    3. Generazione di password con `secrets`, con lunghezza e insiemi di caratteri configurabili, e stima dell'entropia (capitolo 3).
    4. Lettura della password principale con `getpass`, senza eco sul terminale, e copia negli appunti con cancellazione automatica dopo trenta secondi.
    5. Scrittura atomica dell'archivio (file temporaneo e `os.replace`) per non perdere dati in caso di interruzione.

    **Requisiti di qualità.** Progetto con `pyproject.toml` e ambiente virtuale; annotazioni di tipo verificate con mypy in modalità rigorosa; almeno venti test pytest, compresi un archivio corrotto, una password sbagliata e un file manomesso; nessun avviso di Ruff e Bandit; dipendenze verificate con pip-audit.

    **Collegamento con la sicurezza.** Una relazione di due pagine che descriva il modello delle minacce (chi può leggere il file, che cosa succede se viene rubato, quanto costa un attacco a forza bruta alla password principale con i parametri scelti) e i limiti dello strumento, come la presenza delle password in chiaro nella memoria del processo.

    **Valutazione suggerita.** Funzionalità (30%), correttezza della crittografia (25%), test e qualità (25%), relazione (20%).

## !Soluzioni degli esercizi di teoria

1. Il bytecode è il codice per la macchina virtuale di CPython, prodotto compilando il sorgente; `__pycache__` contiene i file `.pyc` dei moduli importati, riusati finché il sorgente non cambia. Lo script lanciato direttamente viene ricompilato a ogni esecuzione perché il meccanismo di cache appartiene al sistema di importazione.
2. Progetti diversi richiedono versioni diverse delle stesse librerie, e il Python di sistema è usato dal sistema operativo, che potrebbe rompersi. Linux: `python3 -m venv .venv` e `source .venv/bin/activate`; Windows: `py -m venv .venv` e `.venv\Scripts\Activate.ps1`.
3. `-4`; `2`; `2`; `2.0`; `True` (stringa non vuota); `7`.
4. `[[0] * 3] * 3` crea una lista con tre riferimenti alla stessa riga, quindi la modifica appare in tutte. Corretto: `m = [[0] * 3 for _ in range(3)]`, che crea una riga nuova a ogni iterazione.
5. La tupla contiene riferimenti immutabili, ma l'oggetto riferito (la lista) resta mutabile. Non può essere chiave: `hash(t)` solleva `TypeError`, perché calcolare l'hash richiede l'hash di tutti gli elementi.
6. Un insieme (`set`). Con una lista ogni ricerca negativa richiede 50 000 confronti, quindi fino a 5 miliardi in tutto; con un insieme ogni ricerca costa in media un calcolo di hash e pochi confronti, circa centomila operazioni in tutto.
7. Stampa `[1, 2] []`: un generatore è un iteratore che si consuma una sola volta; la seconda `list(g)` trova il generatore già esaurito. Per iterare di nuovo si chiama ancora `f()`.
8. LBYL controlla le condizioni prima di agire, EAFP prova ad agire e gestisce l'eccezione. Tra il controllo e l'azione lo stato del file system può cambiare (il file può essere cancellato o sostituito con un collegamento simbolico): è una race condition TOCTOU. Con EAFP l'operazione stessa è il controllo.
9. L'MRO è D, B, C, A, object. Dentro `B.saluta`, `super()` per un'istanza di `D` indica la classe successiva a `B` nell'MRO di `D`, cioè `C`, non `A`: è così che C3 garantisce che ogni metodo venga chiamato una sola volta.
10. Pagine web: thread o `asyncio` (attesa di rete). Fotografie: processi (calcolo). Server di chat: `asyncio` (moltissime connessioni inattive). Hash di grandi file: processi, perché il calcolo dell'hash è intenso; `hashlib` rilascia il GIL sui dati grandi, quindi anche i thread aiutano.
11. No: le annotazioni sono metadati ignorati dall'interprete. `f("ab")` restituisce `"abab"`; sarà mypy, prima dell'esecuzione, a segnalare che si passa una stringa dove è atteso un intero.
12. Iniezione di comandi: con `shell=True` un `host` come `x; cat /etc/passwd` esegue un secondo comando. Token prevedibile: `random` non è adatto e un milione di valori si provano in fretta. Versione corretta: validare l'host con `ipaddress.ip_address(host)` o con un'espressione regolare per i nomi DNS; `subprocess.run(["ping", "-c", "1", "--", host], capture_output=True, text=True, timeout=5)`; `token = secrets.token_urlsafe(32)`.
13. Il formato pickle è un piccolo linguaggio di istruzioni per ricostruire gli oggetti, che può chiedere di chiamare qualsiasi funzione importabile, come `os.system`, con argomenti scelti da chi ha creato il file. Si usano formati di soli dati: JSON, CSV, o per i modelli di apprendimento automatico il formato safetensors.
14. `==` sulle stringhe si ferma al primo carattere diverso, quindi il tempo di risposta cresce con il numero di caratteri iniziali corretti. Misurando molte volte i tempi, un attaccante può indovinare il token un carattere alla volta, con un numero di tentativi proporzionale alla lunghezza invece che esponenziale. `compare_digest` confronta sempre tutti i byte.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 24 ore: ecosistema e tipi (4 ore), strutture dati (4 ore), funzioni, iteratori e generatori (4 ore), classi ed eccezioni (4 ore), tipi annotati, moduli e concorrenza (4 ore), test e sicurezza (4 ore), più il laboratorio.
    - **Python Tutor**: visualizzare nomi, oggetti e riferimenti passo per passo chiarisce più di qualsiasi spiegazione la differenza tra assegnamento e copia, gli argomenti mutabili e le matrici di righe condivise.
    - **L'interprete interattivo come lavagna**: far provare in diretta `-7 // 2`, `0.1 + 0.2`, `a is b` e gli spacchettamenti. Gli studenti ricordano ciò che hanno scoperto da soli.
    - **Strumenti fin dall'inizio**: ambiente virtuale, Ruff e pytest dal primo progetto, non come argomento finale; un editor configurato con mypy segnala gli errori di tipo mentre si scrive.
    - **Esercizi automatici**: piattaforme come Exercism ed Advent of Code offrono centinaia di problemi con correzione automatica, ottimi per i compiti a casa.
    - **Errori comuni**: indentazione mista con tabulazioni e spazi; argomenti predefiniti mutabili; modificare una lista mentre la si scorre; nascondere nomi predefiniti (`list`, `id`, `input`); confondere `is` e `==`; catturare tutte le eccezioni con `except:`.
    - **Verifica**: esercizi 1–7 e 11 per lo scritto; 8–10 e 12–14 per l'orale; il progetto come valutazione finale del modulo.

## !Letture consigliate

- L. Ramalho, *Fluent Python*, 2ª edizione, O'Reilly. Il miglior libro per passare da un Python funzionante a un Python idiomatico.
- B. Slatkin, *Effective Python*, 3ª edizione, Addison-Wesley. Centoventicinque regole pratiche con spiegazioni chiare.
- A. Sweigart, *Automate the Boring Stuff with Python*, No Starch Press, disponibile gratuitamente online. Ideale per chi inizia e per gli studenti delle superiori.
- La documentazione ufficiale (docs.python.org), in particolare il *Tutorial*, il *Language Reference* e la guida alla libreria standard.
- J. Seitz, T. Arnold, *Black Hat Python*, 2ª edizione, No Starch Press. Python applicato alla sicurezza offensiva: reti, trojan, web, analisi forense.
- B. Okken, *Python Testing with pytest*, 2ª edizione, Pragmatic Bookshelf.

