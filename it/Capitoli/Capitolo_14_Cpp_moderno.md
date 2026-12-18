<p class="lead">Il C++ è il linguaggio dei programmi in cui le prestazioni contano davvero: motori dei videogiochi, browser, database, sistemi di trading, software audio e video, simulazioni scientifiche, sistemi di controllo di veicoli e aerei. Nato come "C con le classi", è diventato un linguaggio vasto e potente, che negli ultimi quindici anni si è rinnovato profondamente. Il C++ moderno, dal 2011 in poi, permette di scrivere codice veloce quanto il C ma molto più sicuro ed espressivo, a patto di usarne gli strumenti giusti: RAII, puntatori intelligenti, contenitori e algoritmi della libreria standard, semantica di spostamento, template e concetti. Questo capitolo presenta il C++ moderno con questo spirito.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - collocare il C++ nella sua storia e usare compilatori, standard e CMake;
    - usare riferimenti, `auto`, `const`, `constexpr` e i nuovi strumenti di formattazione;
    - progettare classi che gestiscono risorse secondo il principio RAII e la regola dello zero;
    - spiegare la differenza tra copia e spostamento e scrivere classi che li supportano;
    - gestire la proprietà della memoria con `unique_ptr` e `shared_ptr` senza mai usare `delete`;
    - scrivere funzioni e classi generiche con template e concetti;
    - usare contenitori, algoritmi e ranges della libreria standard conoscendone i costi;
    - scrivere codice concorrente corretto e riconoscere i rischi di sicurezza tipici del C++.

## Dal C al C++

### Storia e standard

Bjarne Stroustrup, ricercatore danese ai Bell Labs, iniziò nel 1979 a lavorare a un'estensione del C con le classi di Simula, per avere insieme l'efficienza del C e l'organizzazione del codice della programmazione a oggetti. Il linguaggio prese il nome **C++** nel 1983 e fu distribuito nel 1985. Il primo standard ISO, il **C++98**, introdusse la *Standard Template Library* (STL) di Alexander Stepanov, con contenitori e algoritmi generici.

Dopo un lungo periodo di stasi, il **C++11** fu una rivoluzione: semantica di spostamento, `auto`, lambda, puntatori intelligenti, thread e modello di memoria, `constexpr`, inizializzazione uniforme. Da allora esce uno standard ogni tre anni: **C++14** e **C++17** (con `std::optional`, `std::variant`, `std::string_view`, `std::filesystem` e gli algoritmi paralleli), **C++20** (concetti, ranges, coroutine, moduli, `std::format`, `std::span`), **C++23** (`std::expected`, `std::print`, nuove viste dei ranges) e il **C++26**, che porta tra l'altro la riflessione statica, i contratti e un hardening della libreria standard. Lo standard è sviluppato dal comitato ISO WG21, con centinaia di esperti di aziende e università.

I compilatori principali sono **GCC** (`g++`), **Clang** (`clang++`) e **MSVC** di Microsoft; il supporto alle funzionalità più recenti arriva gradualmente, e prima di usarle conviene verificare le tabelle di compatibilità pubblicate da cppreference.com. Gli esempi di questo capitolo usano il C++20, con qualche cenno al C++23, e si compilano con:

```text
g++ -std=c++20 -Wall -Wextra -Wpedantic -O2 -g -o programma programma.cpp
g++ -std=c++20 -g -O1 -fsanitize=address,undefined -o programma programma.cpp
```

### Perché il C++

La filosofia del C++ si riassume nel principio delle **astrazioni a costo zero**, formulato da Stroustrup: "ciò che non usi non lo paghi, e ciò che usi non potresti scriverlo meglio a mano". Un `std::vector` è veloce quanto un array allocato a mano, un algoritmo generico applicato a interi produce lo stesso codice macchina di un ciclo scritto apposta, una classe senza metodi virtuali non occupa un byte più dei suoi campi. Il prezzo è la complessità: il linguaggio è enorme, mantiene la compatibilità con il C e con quarant'anni di codice esistente, e consente ancora tutti gli errori di memoria del C a chi usa gli strumenti vecchi. Una buona parte dell'arte di programmare in C++ consiste nello scegliere il sottoinsieme moderno e sicuro del linguaggio, come raccomandano le **C++ Core Guidelines** curate da Stroustrup e Herb Sutter.

## Le basi del C++ moderno

### Riferimenti, `auto` e `const`

Un **riferimento** (`int &r = x;`) è un altro nome per un oggetto esistente: si usa come l'oggetto stesso, non può essere nullo e non può essere spostato su un altro oggetto. I riferimenti sono il modo normale di passare parametri senza copiarli: `const std::string &s` per leggere un oggetto grande senza copiarlo, `std::string &s` per modificarlo. I puntatori restano necessari solo quando l'oggetto può mancare o quando si deve cambiare l'oggetto riferito.

La parola chiave **`auto`** fa dedurre al compilatore il tipo di una variabile dal suo inizializzatore: utile con i tipi lunghi degli iteratori e indispensabile con le lambda, che hanno un tipo senza nome. **`const`** dichiara che un oggetto non sarà modificato, e su un metodo che il metodo non modifica l'oggetto su cui è chiamato; **`constexpr`** chiede che un valore o una funzione possa essere calcolato durante la compilazione, e **`consteval`** (C++20) lo impone.

```cpp
#include <format>
#include <iostream>
#include <map>
#include <string>
#include <vector>

constexpr int fattoriale(int n) { return n <= 1 ? 1 : n * fattoriale(n - 1); }
static_assert(fattoriale(5) == 120);          // verificato dal compilatore

void stampa(const std::map<std::string, std::vector<int>> &voti)
{
    for (const auto &[nome, lista] : voti) {   // binding strutturato (C++17)
        int somma = 0;
        for (int v : lista)
            somma += v;
        std::cout << std::format("{:<6} {:5.2f}\n", nome,
                                 static_cast<double>(somma) / lista.size());
    }
}

int main()
{
    std::map<std::string, std::vector<int>> voti{
        {"Anna", {28, 30}}, {"Luca", {24, 27, 26}}};
    voti["Bea"].push_back(30);                 // crea la voce se manca
    stampa(voti);
}
```

L'esempio mostra altri elementi tipici del C++ moderno: l'**inizializzazione con le graffe**, che vieta le conversioni con perdita di dati; il **ciclo for su intervalli**; i **binding strutturati**, che spacchettano una coppia o una struttura in nomi separati; i cast espliciti con nome (`static_cast`, che sostituisce il cast in stile C, troppo permissivo); **`std::format`** (C++20), con la stessa sintassi delle f-string di Python, che sostituisce sia `printf`, privo di controllo dei tipi, sia gli scomodi manipolatori di `iostream`. In C++23 `std::print` stampa direttamente con la stessa sintassi.

### Spazi dei nomi, sovraccarico e lambda

Gli **spazi dei nomi** (`namespace`) raggruppano nomi correlati ed evitano i conflitti tra librerie: tutta la libreria standard sta in `std`. Il **sovraccarico** permette di definire più funzioni con lo stesso nome e parametri diversi, e il compilatore sceglie quella adatta in base ai tipi degli argomenti; anche gli operatori si possono sovraccaricare, come si vedrà per le classi.

Le **lambda** sono funzioni anonime definite nel punto in cui servono. La parte tra parentesi quadre, la *cattura*, dice quali variabili esterne la lambda usa e come: `[x]` per copia, `[&x]` per riferimento, `[=]` e `[&]` per tutte. Catturare per riferimento una variabile locale in una lambda che sopravvive alla funzione (per esempio memorizzata o eseguita in un altro thread) produce un riferimento pendente, uno degli errori più insidiosi del C++ moderno.

```cpp
std::vector<int> v{5, 3, 8, 1};
int soglia = 4;
auto conta = std::count_if(v.begin(), v.end(),
                           [soglia](int x) { return x > soglia; });   // 2
std::sort(v.begin(), v.end(), [](int a, int b) { return a > b; });   // 8 5 3 1
```

## Classi e gestione delle risorse

### Costruttori, distruttori e RAII

Una classe C++ ha **costruttori**, chiamati quando un oggetto viene creato, e un **distruttore**, chiamato automaticamente quando l'oggetto termina la propria vita: all'uscita dal blocco per una variabile locale, alla distruzione dell'oggetto che la contiene per un campo, alla rimozione da un contenitore. Questa garanzia è la base dell'idioma più importante del C++, il **RAII** (*Resource Acquisition Is Initialization*): ogni risorsa (memoria, file, socket, lock, connessione) è posseduta da un oggetto che la acquisisce nel costruttore e la rilascia nel distruttore. Poiché i distruttori vengono chiamati anche quando si esce da un blocco per un'eccezione, la risorsa viene rilasciata in ogni caso, senza `finally` e senza codice di pulizia ripetuto.

```cpp
#include <cstdio>
#include <stdexcept>
#include <string>

class File {
public:
    File(const std::string &percorso, const char *modo)
        : f_{std::fopen(percorso.c_str(), modo)}
    {
        if (f_ == nullptr)
            throw std::runtime_error("impossibile aprire " + percorso);
    }
    ~File() { std::fclose(f_); }            // rilascio garantito

    File(const File &) = delete;            // un file non si copia
    File &operator=(const File &) = delete;

    void scrivi(const std::string &s) { std::fputs(s.c_str(), f_); }

private:
    std::FILE *f_;
};

void registra(const std::string &messaggio)
{
    File log{"eventi.log", "a"};
    log.scrivi(messaggio + "\n");
}   // qui il distruttore chiude il file, anche in caso di eccezione
```

<figure>
<img src="fig/c14_raii.svg" alt="">
<figcaption>Figura – La durata degli oggetti e il RAII: ogni oggetto locale viene distrutto all'uscita dal proprio blocco, in ordine inverso rispetto alla costruzione, sia nel percorso normale sia quando un'eccezione attraversa la funzione.</figcaption>
</figure>

Il RAII è ovunque nella libreria standard: `std::vector` e `std::string` possiedono la propria memoria, `std::ifstream` il proprio file, `std::lock_guard` un mutex, `std::unique_ptr` un oggetto nell'heap, `std::jthread` un thread. In un programma C++ moderno ben scritto non compaiono mai `new`, `delete`, `malloc`, `free`, `fclose` o `unlock` espliciti fuori dalle poche classi che incapsulano una risorsa.

### Copia e spostamento

Un oggetto C++ si può **copiare** (costruttore di copia e assegnamento di copia) e, dal C++11, **spostare** (costruttore e assegnamento di spostamento). Copiare un `std::vector` di un milione di elementi richiede di allocare nuova memoria e copiare tutti gli elementi; spostarlo significa invece trasferire alla destinazione il puntatore ai dati e lasciare la sorgente vuota, in tempo costante. Il compilatore sposta automaticamente gli oggetti temporanei, come il valore restituito da una funzione; per spostare esplicitamente un oggetto che non servirà più si usa `std::move`, che non sposta nulla da sé ma permette al compilatore di scegliere la versione di spostamento.

<figure>
<img src="fig/c14_move.svg" alt="">
<figcaption>Figura – Copia e spostamento di un vettore: la copia alloca un nuovo blocco e duplica gli elementi; lo spostamento trasferisce il puntatore al blocco esistente e lascia la sorgente vuota ma valida.</figcaption>
</figure>

```cpp
std::vector<std::string> carica();          // restituisce un vettore grande

std::vector<std::string> righe = carica();  // nessuna copia: spostamento
                                            // (o elisione completa della copia)
std::vector<std::string> archivio;
archivio = std::move(righe);                // spostamento esplicito: righe ora
                                            // è vuoto, e non va più usato
```

Un oggetto da cui si è spostato resta in uno stato valido ma non specificato: si può distruggere o riassegnare, ma leggerne il contenuto è un errore logico (*use after move*) che gli analizzatori statici come clang-tidy segnalano.

### La regola dello zero, del tre e del cinque

Se una classe gestisce direttamente una risorsa, deve definire distruttore, costruttore e assegnamento di copia (**regola del tre**) e, nel C++ moderno, anche costruttore e assegnamento di spostamento (**regola del cinque**), oppure vietare esplicitamente le operazioni che non hanno senso con `= delete`, come fa la classe `File`. Se ne definisce solo una parte, quelle generate automaticamente dal compilatore copiano il puntatore alla risorsa, e due oggetti finiscono per liberarla due volte.

La raccomandazione migliore è però la **regola dello zero**: le classi normali non gestiscono risorse direttamente, ma contengono membri che lo fanno già (`std::string`, `std::vector`, `std::unique_ptr`), e quindi non devono definire nessuna delle cinque operazioni, perché quelle generate dal compilatore fanno la cosa giusta. Solo le poche classi il cui unico compito è possedere una risorsa seguono la regola del cinque.

```cpp
struct Studente {               // regola dello zero: copia, spostamento e
    std::string nome;           // distruzione generati automaticamente
    std::vector<int> voti;      // sono corretti, perché lo sono quelli
};                              // di string e vector
```

### Ereditarietà e polimorfismo

Il polimorfismo dinamico si ottiene con i metodi **`virtual`**: una chiamata attraverso un puntatore o un riferimento alla classe base esegue la versione della classe effettiva dell'oggetto, cercata nella tabella dei metodi virtuali (la *vtable*) costruita dal compilatore, la stessa che il capitolo 11 ha realizzato a mano in C. Le parole chiave **`override`** e **`final`** fanno verificare al compilatore che un metodo ridefinisca davvero un metodo virtuale della base, evitando errori di battitura che creerebbero un metodo nuovo. Una classe base con metodi virtuali deve avere un **distruttore virtuale**: altrimenti distruggere un oggetto derivato attraverso un puntatore alla base chiama solo il distruttore della base, con perdita di risorse e comportamento indefinito.

```cpp
#include <memory>
#include <numbers>
#include <vector>

class Forma {
public:
    virtual ~Forma() = default;
    virtual double area() const = 0;                 // metodo astratto
};

class Cerchio final : public Forma {
public:
    explicit Cerchio(double r) : r_{r} {}
    double area() const override { return std::numbers::pi * r_ * r_; }
private:
    double r_;
};

class Rettangolo final : public Forma {
public:
    Rettangolo(double b, double h) : b_{b}, h_{h} {}
    double area() const override { return b_ * h_; }
private:
    double b_, h_;
};

double area_totale(const std::vector<std::unique_ptr<Forma>> &forme)
{
    double totale = 0;
    for (const auto &f : forme)
        totale += f->area();                         // chiamata virtuale
    return totale;
}
```

Il C++ offre anche il **polimorfismo statico**, risolto durante la compilazione con i template, senza il costo della chiamata indiretta, e il tipo `std::variant`, che rappresenta un valore di un insieme chiuso di tipi alternativi, come i tipi algebrici del capitolo 11. Per un insieme di forme noto e fisso, un `std::vector<std::variant<Cerchio, Rettangolo>>` con `std::visit` evita l'allocazione di ogni oggetto nell'heap e la chiamata virtuale, ed è spesso più veloce.

## Puntatori intelligenti

### Proprietà esclusiva e condivisa

I **puntatori intelligenti** dell'header `<memory>` applicano il RAII alla memoria dinamica e rendono esplicita nel tipo la **proprietà** di un oggetto, che in C era affidata ai commenti (capitolo 13).

- **`std::unique_ptr<T>`** possiede l'oggetto in modo esclusivo e lo distrugge quando viene distrutto. Non si può copiare, solo spostare: la proprietà passa da un puntatore all'altro e in ogni istante c'è un solo proprietario. Non costa nulla rispetto a un puntatore semplice, ed è la scelta predefinita.
- **`std::shared_ptr<T>`** permette la proprietà condivisa: un contatore di riferimenti, aggiornato in modo atomico, tiene il conto dei proprietari, e l'oggetto viene distrutto quando l'ultimo scompare. Costa di più (un blocco di controllo e operazioni atomiche) e va usato solo quando la condivisione è reale.
- **`std::weak_ptr<T>`** osserva un oggetto gestito da `shared_ptr` senza possederlo; prima dell'uso si converte in `shared_ptr` con `lock()`, che restituisce un puntatore vuoto se l'oggetto non esiste più. Serve a spezzare i cicli di riferimenti, che con il solo conteggio non verrebbero mai liberati (capitolo 11).

<figure>
<img src="fig/c14_smart.svg" alt="">
<figcaption>Figura – I tre puntatori intelligenti: un <code>unique_ptr</code> è l'unico proprietario del proprio oggetto; più <code>shared_ptr</code> condividono un blocco di controllo con il contatore dei proprietari; un <code>weak_ptr</code> fa riferimento al blocco di controllo senza tenere in vita l'oggetto.</figcaption>
</figure>

Gli oggetti si creano con **`std::make_unique`** e **`std::make_shared`**, mai con `new`: sono più concisi, non lasciano mai un oggetto senza proprietario in caso di eccezione e `make_shared` alloca oggetto e blocco di controllo in un'unica allocazione. I puntatori semplici (`T*`) e i riferimenti restano corretti per *usare* un oggetto senza possederlo, per esempio come parametro di una funzione che non deve conservarlo.

```cpp
#include <memory>

struct Nodo {
    int valore;
    std::unique_ptr<Nodo> succ;          // ogni nodo possiede il successivo
};

class Pila {
public:
    void inserisci(int v)
    {
        testa_ = std::make_unique<Nodo>(Nodo{v, std::move(testa_)});
    }
    bool estrai(int &v)
    {
        if (!testa_)
            return false;
        v = testa_->valore;
        testa_ = std::move(testa_->succ); // il vecchio nodo viene distrutto qui
        return true;
    }
private:
    std::unique_ptr<Nodo> testa_;
};                                        // nessun distruttore da scrivere
```

Una lista come quella dell'esempio ha però un limite: il distruttore di ogni nodo chiama quello del successivo, e con milioni di nodi la ricorsione esaurisce lo stack. Le liste molto lunghe vanno distrutte con un ciclo esplicito; più in generale, nella pratica si usano quasi sempre `std::vector` o gli altri contenitori standard, e le strutture collegate costruite a mano sono rare.

## Template e concetti

### Programmazione generica

I **template** permettono di scrivere funzioni e classi parametrizzate sui tipi: il compilatore genera una versione specializzata per ogni combinazione di tipi usata (*istanziazione*), senza costi durante l'esecuzione. È il meccanismo con cui sono costruiti i contenitori e gli algoritmi della libreria standard.

```cpp
template <typename T>
T massimo(const T &a, const T &b)
{
    return a < b ? b : a;
}

massimo(3, 7);                  // genera massimo<int>
massimo(2.5, 1.0);              // genera massimo<double>
massimo<std::string>("ab", "b");
```

Per decenni il limite dei template è stato la mancanza di vincoli: se si istanzia `massimo` con un tipo che non ha l'operatore `<`, l'errore emerge nel corpo del template con messaggi lunghi decine di righe. I **concetti** del C++20 risolvono il problema dichiarando i requisiti dei parametri. Un concetto è un predicato sui tipi, verificato durante la compilazione; la libreria standard ne definisce molti in `<concepts>`, come `std::integral`, `std::floating_point`, `std::totally_ordered`, `std::invocable`.

```cpp
#include <concepts>
#include <vector>

template <typename T>
concept Numerico = std::integral<T> || std::floating_point<T>;

template <Numerico T>
double media(const std::vector<T> &valori)
{
    if (valori.empty())
        return 0.0;
    double somma = 0;
    for (T v : valori)
        somma += v;
    return somma / valori.size();
}

// media(std::vector<std::string>{"a"});
// errore chiaro: "the constraints of 'Numerico<T>' are not satisfied"
```

I template si possono anche **specializzare** per tipi particolari e possono avere parametri non di tipo, come la dimensione di `std::array<int, 10>`. Le funzioni `constexpr` e i template, usati insieme, permettono di eseguire calcoli complessi durante la compilazione: tabelle precalcolate, verifiche di coerenza, parsing di stringhe di formato. È ciò che fa `std::format`, che controlla durante la compilazione che la stringa di formato sia compatibile con gli argomenti.

## La libreria standard

### Contenitori

La libreria standard offre contenitori con caratteristiche diverse, che conviene scegliere conoscendone il costo delle operazioni (capitolo 4).

| Contenitore | Struttura | Accesso | Inserimento | Note |
|---|---|---|---|---|
| `vector` | array dinamico | O(1) per indice | O(1) ammortizzato in coda | la scelta predefinita |
| `array` | array fisso | O(1) per indice | — | dimensione nota alla compilazione |
| `deque` | blocchi di array | O(1) per indice | O(1) in testa e in coda | |
| `list` | lista doppia | O(n) | O(1) con iteratore | raramente conveniente |
| `map`, `set` | albero rosso-nero | O(log n) | O(log n) | elementi ordinati |
| `unordered_map`, `unordered_set` | tabella hash | O(1) medio | O(1) medio | nessun ordine |
| `priority_queue` | heap binario | O(1) il massimo | O(log n) | coda con priorità |

Nella pratica `std::vector` è quasi sempre la scelta migliore, anche quando la teoria suggerirebbe una lista: gli elementi contigui in memoria sfruttano la cache del processore (capitolo 1), e scorrere un vettore è molto più veloce che seguire i puntatori di una lista. Stroustrup ha mostrato che, per inserire elementi in ordine in una sequenza di qualche decina di migliaia di elementi, un vettore batte una lista nonostante debba spostare gli elementi a ogni inserimento.

Le **stringhe** (`std::string`) gestiscono la propria memoria e conoscono la propria lunghezza. **`std::string_view`** (C++17) e **`std::span`** (C++20) sono "viste" che fanno riferimento a una sequenza di caratteri o di elementi senza possederla: sono il modo efficiente di passare a una funzione una porzione di stringa o di array senza copiarla, ma, poiché non possiedono i dati, non devono sopravvivere all'oggetto a cui fanno riferimento.

### Iteratori, algoritmi e ranges

Gli **iteratori** generalizzano i puntatori: indicano una posizione in un contenitore, si spostano con `++` e si dereferenziano con `*`. Gli **algoritmi** di `<algorithm>` e `<numeric>` (più di cento: `sort`, `find`, `count_if`, `transform`, `accumulate`, `unique`, `partition`, `binary_search`, `max_element`…) lavorano su coppie di iteratori e funzionano quindi con qualsiasi contenitore. Usare un algoritmo standard invece di un ciclo scritto a mano rende il codice più chiaro e meno soggetto a errori di indice.

I **ranges** del C++20 rendono gli algoritmi più comodi, accettando direttamente un contenitore invece di due iteratori, e introducono le **viste**, adattatori pigri che si compongono con l'operatore `|` come le pipe della shell o le catene di generatori di Python (capitolo 12).

```cpp
#include <algorithm>
#include <print>      // C++23; con C++20 si usa std::cout e std::format
#include <ranges>
#include <vector>

std::vector<int> voti{28, 17, 30, 24, 31, 26};
std::ranges::sort(voti);
auto validi = voti
            | std::views::filter([](int v) { return v >= 18 && v <= 30; })
            | std::views::transform([](int v) { return v - 18; });
for (int x : validi)
    std::print("{} ", x);              // 6 8 10 12
```

!!! attenzione "L'invalidazione degli iteratori"
    Un'operazione che modifica un contenitore può **invalidare** gli iteratori, i riferimenti e i puntatori ai suoi elementi. Il caso classico è `push_back` su un `std::vector`: se la capacità è esaurita, il vettore alloca un nuovo blocco, vi sposta gli elementi e libera il vecchio, e ogni riferimento a un elemento ottenuto prima diventa pendente. Aggiungere elementi a un vettore mentre lo si scorre con un ciclo for su intervalli è comportamento indefinito, ed è una delle cause più comuni di *use after free* nel C++ moderno, lo stesso errore che il borrow checker di Rust impedisce (capitolo 11).

## Errori ed eccezioni

Il C++ segnala gli errori con le **eccezioni**: `throw` solleva un oggetto, di solito derivato da `std::exception`, e `try`/`catch` lo cattura, di norma per riferimento costante (`catch (const std::exception &e)`). Grazie al RAII, mentre l'eccezione risale lo stack tutti gli oggetti locali vengono distrutti e le risorse rilasciate. Le funzioni che non sollevano mai eccezioni si dichiarano **`noexcept`**: è importante soprattutto per i costruttori di spostamento, perché `std::vector`, quando si espande, sposta gli elementi solo se lo spostamento è `noexcept`, e altrimenti li copia per garantire che un'eccezione non lasci il vettore a metà.

Le eccezioni non sono adatte a tutti i contesti: in molti sistemi embedded, nei videogiochi e in alcune grandi basi di codice, come quella di Google, sono disabilitate per motivi di prestazioni prevedibili o di dimensione del codice. Per gli errori attesi, che fanno parte del normale flusso del programma, il C++ moderno offre tipi che li rappresentano come valori: **`std::optional<T>`** (C++17) per un valore che può mancare e **`std::expected<T, E>`** (C++23) per un valore o un errore, l'equivalente del `Result` di Rust.

```cpp
#include <charconv>
#include <expected>
#include <string_view>

enum class ErroreVoto { NonNumerico, FuoriIntervallo };

std::expected<int, ErroreVoto> leggi_voto(std::string_view testo)
{
    int v = 0;
    auto [fine, ec] = std::from_chars(testo.data(), testo.data() + testo.size(), v);
    if (ec != std::errc{} || fine != testo.data() + testo.size())
        return std::unexpected(ErroreVoto::NonNumerico);
    if (v < 18 || v > 30)
        return std::unexpected(ErroreVoto::FuoriIntervallo);
    return v;
}

if (auto r = leggi_voto("28"); r)     // r contiene un valore
    std::print("voto {}\n", *r);
```

## Concorrenza

Dal C++11 il linguaggio ha un modello di memoria per i programmi concorrenti e una libreria per i thread. **`std::thread`** avvia un thread; **`std::jthread`** (C++20) lo attende automaticamente nel distruttore, secondo il RAII, e supporta la richiesta di interruzione cooperativa. **`std::mutex`** protegge i dati condivisi, e si usa sempre attraverso **`std::lock_guard`** o **`std::scoped_lock`**, che lo rilasciano anche in caso di eccezione; `scoped_lock` può bloccare più mutex insieme senza rischio di stallo. **`std::atomic<T>`** offre operazioni indivisibili su singole variabili senza lock. **`std::async`** e i *future* eseguono un compito in un altro thread e ne recuperano il risultato.

Una **data race**, cioè l'accesso contemporaneo di due thread alla stessa variabile non atomica con almeno una scrittura, è comportamento indefinito: il risultato non è solo un valore sbagliato, ma qualsiasi cosa. Il **ThreadSanitizer** (`-fsanitize=thread`) le rileva durante l'esecuzione, e il laboratorio del capitolo ne mostra l'uso. Dal C++17 molti algoritmi standard accettano una **politica di esecuzione** (`std::execution::par`) che li esegue in parallelo, e il C++20 ha introdotto le coroutine, la base per la programmazione asincrona che le librerie come Asio usano per i server di rete.

<figure>
<img src="fig/c14_race.svg" alt="">
<figcaption>Figura – Una data race su un contatore: i due thread leggono lo stesso valore, lo incrementano e lo riscrivono, e un incremento va perso. Con un mutex le due sezioni critiche si eseguono una dopo l'altra; con un <code>std::atomic</code> l'incremento è un'unica operazione indivisibile del processore.</figcaption>
</figure>

## Costruire un progetto C++

### CMake, pacchetti e test

I progetti C++ si costruiscono quasi sempre con **CMake**, che descrive il progetto in modo indipendente dalla piattaforma nel file `CMakeLists.txt` e genera i file per Ninja, make o Visual Studio. Le dipendenze esterne si gestiscono con un gestore di pacchetti come **vcpkg** di Microsoft o **Conan**, che scaricano e compilano le librerie per la piattaforma scelta. Per i test si usano framework come **GoogleTest** o **Catch2**, eseguiti tramite **CTest**.

```text
cmake_minimum_required(VERSION 3.25)
project(registro LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)
set(CMAKE_EXPORT_COMPILE_COMMANDS ON)     # per clang-tidy e gli editor

add_library(voti src/voti.cpp)
target_include_directories(voti PUBLIC include)
target_compile_options(voti PRIVATE -Wall -Wextra -Wpedantic)

add_executable(registro src/main.cpp)
target_link_libraries(registro PRIVATE voti)

enable_testing()
add_executable(test_voti tests/test_voti.cpp)
target_link_libraries(test_voti PRIVATE voti)
add_test(NAME voti COMMAND test_voti)
```

```text
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug
cmake --build build
ctest --test-dir build --output-on-failure
```

Gli strumenti di qualità del mondo C++ sono **clang-format** per la formattazione, **clang-tidy** e **cppcheck** per l'analisi statica (clang-tidy include i controlli delle Core Guidelines e segnala l'uso dopo lo spostamento, i cicli che invalidano gli iteratori, le conversioni pericolose), i sanitizer per l'analisi durante l'esecuzione e i fuzzer come libFuzzer.

## Il C++ e la sicurezza

Il C++ eredita dal C tutti i rischi di memoria, e ne aggiunge di propri. Microsoft nel 2019 e il progetto Chromium nel 2020 hanno riportato che circa il 70% delle vulnerabilità gravi dei rispettivi prodotti, scritti in larga parte in C e C++, era dovuto a errori di sicurezza della memoria. Gli errori tipici del C++ moderno sono:

- **riferimenti e viste pendenti**: un `std::string_view` che punta a una stringa temporanea già distrutta, una lambda che cattura per riferimento una variabile locale, un riferimento restituito a un oggetto locale;
- **invalidazione degli iteratori**, come visto sopra;
- **uso dopo lo spostamento** e **uso dopo la liberazione** attraverso puntatori semplici che sopravvivono al proprietario;
- **accessi fuori dai limiti** con `operator[]`, che non controlla l'indice (a differenza di `at`, che solleva un'eccezione);
- **data race** nei programmi concorrenti;
- **conversioni implicite** e overflow aritmetici ereditati dal C.

Le contromisure combinano lo stile e gli strumenti. Lo stile: RAII e regola dello zero, nessun `new` e `delete`, puntatori intelligenti per la proprietà, contenitori standard invece degli array del C, `std::span` invece di coppie puntatore-lunghezza, attenzione alla durata di viste e riferimenti. Gli strumenti: avvisi del compilatore, clang-tidy con i controlli delle Core Guidelines, sanitizer nei test, fuzzing. A questi si aggiunge la **libreria standard rinforzata**: con `-D_GLIBCXX_ASSERTIONS` (GCC) o la modalità di hardening di libc++ (Clang), `operator[]`, `front`, `back` e molte altre operazioni controllano i limiti anche nelle versioni di produzione, con un costo che Google ha misurato nell'ordine dello 0,3% su grandi servizi. Il C++26 rende questi controlli parte dello standard.

!!! sicurezza "C++ e linguaggi sicuri per la memoria"
    Le agenzie governative statunitensi raccomandano dal 2022 di preferire, per il software nuovo, linguaggi sicuri per la memoria, e progetti come Android e Chromium stanno scrivendo il codice nuovo in Rust o in sottoinsiemi più sicuri del C++. Il comitato del C++ ha risposto con l'hardening della libreria standard e con la discussione sui *profili*, insiemi di regole verificate dal compilatore. Per chi lavora nella sicurezza il C++ resta comunque inevitabile: browser, sistemi operativi, motori di videogiochi, antivirus e software industriale sono scritti in C++, e l'analisi delle loro vulnerabilità (capitoli 31 e 34) richiede di conoscerne a fondo il modello di memoria.

## !Riepilogo

- Il C++ unisce l'efficienza del C alle astrazioni a costo zero; dal C++11 uno standard ogni tre anni lo ha trasformato in un linguaggio moderno.
- Riferimenti, `auto`, `const`, `constexpr`, binding strutturati, lambda e `std::format` sono gli strumenti di base del codice moderno.
- Il RAII lega ogni risorsa alla durata di un oggetto: il distruttore la rilascia sempre, anche in caso di eccezione.
- Copiare duplica le risorse, spostare le trasferisce; la regola dello zero lascia al compilatore le cinque operazioni speciali, la regola del cinque vale solo per le classi che gestiscono una risorsa.
- `unique_ptr` esprime la proprietà esclusiva, `shared_ptr` quella condivisa, `weak_ptr` l'osservazione senza proprietà; `new` e `delete` non compaiono nel codice moderno.
- Template e concetti permettono la programmazione generica con errori comprensibili; contenitori, algoritmi e ranges coprono la maggior parte delle esigenze, e `vector` è quasi sempre il contenitore giusto.
- Gli errori si gestiscono con eccezioni e `noexcept`, oppure come valori con `optional` ed `expected`.
- I thread si gestiscono con `jthread`, i dati condivisi con mutex e `scoped_lock` o con `atomic`; le data race sono comportamento indefinito, rilevabile con ThreadSanitizer.
- CMake, vcpkg o Conan, CTest, clang-tidy e i sanitizer sono la base di un progetto professionale.
- Riferimenti pendenti, invalidazione degli iteratori, uso dopo lo spostamento e data race sono i rischi tipici del C++ moderno; la libreria standard rinforzata e le Core Guidelines li riducono.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Che differenza c'è tra un riferimento e un puntatore? Quando è necessario usare un puntatore?</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Che cosa significa "astrazione a costo zero"? Fai due esempi tratti dalla libreria standard.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Spiega il principio RAII e perché rende superfluo il blocco <code>finally</code> di Java e Python.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Una classe contiene un campo <code>char *dati</code> allocato con <code>new[]</code> nel costruttore e liberato con <code>delete[]</code> nel distruttore, e non definisce altre operazioni speciali. Che cosa succede copiando un oggetto? Proponi due soluzioni.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Che cosa fa davvero <code>std::move</code>? In che stato si trova un oggetto dopo essere stato spostato?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Perché <code>std::vector</code>, quando si espande, copia gli elementi invece di spostarli se il costruttore di spostamento non è <code>noexcept</code>?</p>
<p class="esercizio"><span class="liv">◆</span> <b>7.</b> Per ciascun caso scegli tra <code>unique_ptr</code>, <code>shared_ptr</code>, <code>weak_ptr</code> e un semplice riferimento: i nodi di un albero posseduti dal padre; una texture usata da più oggetti di un videogioco; il puntatore di un nodo figlio al padre; un parametro di funzione che legge un oggetto senza conservarlo.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Quali vantaggi offrono i concetti del C++20 rispetto ai template senza vincoli? Scrivi un concetto che richieda a un tipo un metodo <code>area()</code> che restituisca un valore convertibile in <code>double</code>.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Perché nella pratica <code>std::vector</code> è spesso più veloce di <code>std::list</code> anche per inserimenti in mezzo alla sequenza?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Trova l'errore in questo codice e correggilo.</p>

```cpp
std::vector<int> v{1, 2, 3};
for (int x : v)
    if (x % 2 == 1)
        v.push_back(x * 10);
```

<p class="esercizio"><span class="liv">◆◆◆</span> <b>11.</b> Perché questa funzione ha comportamento indefinito? Come si corregge?</p>

```cpp
std::string_view estensione(const std::string &nome)
{
    std::string minuscolo = a_minuscolo(nome);
    return std::string_view{minuscolo}.substr(minuscolo.rfind('.'));
}
```

<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Quando conviene restituire <code>std::expected</code> invece di sollevare un'eccezione?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Che cos'è una data race? Perché in C++ non produce semplicemente "un valore un po' sbagliato"?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>14.</b> Che cosa fa l'opzione <code>-D_GLIBCXX_ASSERTIONS</code>? Perché è utile anche nelle versioni di produzione?</p>

## !Laboratorio di programmazione

### Copia e spostamento osservati da vicino

<p class="esercizio"><span class="lang">C++</span><span class="liv">◆◆</span> Scrivi una classe che possiede un blocco di memoria, implementa la regola del cinque e conta copie e spostamenti; osserva che cosa accade inserendo mille oggetti in un vettore, con e senza <code>noexcept</code>.</p>

```cpp
// buffer.cpp - copia e spostamento osservati da vicino
#include <cstddef>
#include <cstring>
#include <format>
#include <iostream>
#include <memory>
#include <utility>
#include <vector>

class Buffer {
public:
    static inline int copie = 0, spostamenti = 0;

    explicit Buffer(std::size_t n) : n_{n}, dati_{std::make_unique<char[]>(n)} {}

    Buffer(const Buffer &altro)                        // copia: nuovo blocco
        : n_{altro.n_}, dati_{std::make_unique<char[]>(altro.n_)}
    {
        std::memcpy(dati_.get(), altro.dati_.get(), n_);
        ++copie;
    }
    Buffer &operator=(const Buffer &altro)
    {
        if (this != &altro)
            *this = Buffer{altro};                     // copia e scambia
        return *this;
    }
    Buffer(Buffer &&altro) noexcept                    // spostamento: si
        : n_{std::exchange(altro.n_, 0)},              // prende il blocco
          dati_{std::move(altro.dati_)}
    {
        ++spostamenti;
    }
    Buffer &operator=(Buffer &&altro) noexcept
    {
        n_ = std::exchange(altro.n_, 0);
        dati_ = std::move(altro.dati_);
        ++spostamenti;
        return *this;
    }
    ~Buffer() = default;                               // unique_ptr libera

    std::size_t dimensione() const { return n_; }

private:
    std::size_t n_;
    std::unique_ptr<char[]> dati_;
};

Buffer crea(std::size_t n) { return Buffer{n}; }      // nessuna copia

int main()
{
    std::vector<Buffer> v;
    for (int i = 0; i < 1000; ++i)
        v.push_back(crea(1 << 20));                    // 1000 blocchi da 1 MB
    std::cout << std::format("dopo 1000 push_back: {} copie, {} spostamenti\n",
                             Buffer::copie, Buffer::spostamenti);

    Buffer a{64};
    Buffer b = a;                                      // copia esplicita
    Buffer c = std::move(a);                           // spostamento
    std::cout << std::format("a: {} byte, b: {} byte, c: {} byte\n",
                             a.dimensione(), b.dimensione(), c.dimensione());
    std::cout << std::format("totale: {} copie, {} spostamenti\n",
                             Buffer::copie, Buffer::spostamenti);
}
```

```text
$ g++ -std=c++20 -Wall -Wextra -O2 -fsanitize=address,undefined -g \
      buffer.cpp -o buffer
$ ./buffer
dopo 1000 push_back: 0 copie, 2023 spostamenti
a: 0 byte, b: 64 byte, c: 64 byte
totale: 1 copie, 2024 spostamenti
```

Mille inserimenti producono 2023 spostamenti: mille per portare nel vettore gli oggetti temporanei restituiti da `crea`, e 1023 durante le dieci riallocazioni del vettore, la cui capacità raddoppia (1 + 2 + 4 + … + 512 = 1023). Nessun megabyte viene copiato. Togliendo `noexcept` dai due metodi di spostamento, il risultato della prima riga diventa:

```text
dopo 1000 push_back: 1023 copie, 1000 spostamenti
```

Durante le riallocazioni `std::vector` non può più fidarsi dello spostamento, che potrebbe sollevare un'eccezione a metà lasciando il vettore in uno stato inconsistente, e ripiega sulla copia: 1023 blocchi da un megabyte copiati inutilmente. Un dettaglio di una parola che vale un gigabyte di copie.

Estensioni: aggiungere `v.reserve(1000)` prima del ciclo e spiegare il nuovo conteggio; sostituire `push_back(crea(...))` con `emplace_back(1 << 20)`; riscrivere la classe con la regola dello zero, usando un `std::vector<char>` come unico membro.

### Cammini minimi: un progetto con CMake e test

<p class="esercizio"><span class="lang">C++</span><span class="lang">CMake</span><span class="liv">◆◆</span> Realizza una piccola libreria che calcoli i cammini minimi in un grafo pesato con l'algoritmo di Dijkstra (capitolo 4), il cuore del protocollo di routing OSPF (capitolo 7), con un programma di esempio e dei test eseguiti da CTest.</p>

Il progetto ha la struttura tipica di un progetto C++: l'interfaccia pubblica in `include/`, l'implementazione e il programma principale in `src/`, i test in `tests/`. I nodi sono identificati da nomi, convertiti internamente in indici con una `unordered_map`; la coda con priorità della libreria standard contiene coppie (distanza, nodo), e le voci superate da una distanza migliore vengono semplicemente ignorate quando vengono estratte.

```cpp
// grafo.hpp - grafo pesato e cammini minimi (algoritmo di Dijkstra)
#pragma once
#include <cstdint>
#include <optional>
#include <string>
#include <unordered_map>
#include <vector>

class Grafo {
public:
    void collega(const std::string &a, const std::string &b, std::uint32_t costo);

    struct Percorso {
        std::uint64_t costo;
        std::vector<std::string> nodi;
    };
    std::optional<Percorso> cammino_minimo(const std::string &da,
                                           const std::string &a) const;

private:
    std::size_t indice(const std::string &nome);
    std::unordered_map<std::string, std::size_t> indici_;
    std::vector<std::string> nomi_;
    std::vector<std::vector<std::pair<std::size_t, std::uint32_t>>> adiacenti_;
};
```

```cpp
#include "grafo.hpp"

#include <algorithm>
#include <functional>
#include <limits>
#include <queue>

std::size_t Grafo::indice(const std::string &nome)
{
    auto [it, nuovo] = indici_.try_emplace(nome, nomi_.size());
    if (nuovo) {
        nomi_.push_back(nome);
        adiacenti_.emplace_back();
    }
    return it->second;
}

void Grafo::collega(const std::string &a, const std::string &b, std::uint32_t costo)
{
    std::size_t i = indice(a), j = indice(b);
    adiacenti_[i].emplace_back(j, costo);        // collegamento bidirezionale,
    adiacenti_[j].emplace_back(i, costo);        // come un link tra due router
}

std::optional<Grafo::Percorso> Grafo::cammino_minimo(const std::string &da,
                                                     const std::string &a) const
{
    auto ia = indici_.find(da), ib = indici_.find(a);
    if (ia == indici_.end() || ib == indici_.end())
        return std::nullopt;

    constexpr auto INF = std::numeric_limits<std::uint64_t>::max();
    std::vector<std::uint64_t> dist(nomi_.size(), INF);
    std::vector<std::size_t> prec(nomi_.size(), nomi_.size());
    using Voce = std::pair<std::uint64_t, std::size_t>;          // (distanza, nodo)
    std::priority_queue<Voce, std::vector<Voce>, std::greater<>> coda;

    dist[ia->second] = 0;
    coda.emplace(0, ia->second);
    while (!coda.empty()) {
        auto [d, u] = coda.top();
        coda.pop();
        if (d > dist[u])
            continue;                                            // voce superata
        for (auto [v, costo] : adiacenti_[u])
            if (d + costo < dist[v]) {
                dist[v] = d + costo;
                prec[v] = u;
                coda.emplace(dist[v], v);
            }
    }
    if (dist[ib->second] == INF)
        return std::nullopt;                                     // non raggiungibile

    Percorso p{dist[ib->second], {}};
    for (std::size_t v = ib->second; v != nomi_.size(); v = prec[v])
        p.nodi.push_back(nomi_[v]);
    std::ranges::reverse(p.nodi);
    return p;
}
```

Il programma di esempio costruisce una piccola rete di router con i costi dei collegamenti:

```cpp
#include "grafo.hpp"

#include <format>
#include <iostream>

int main()
{
    Grafo rete;                       // costi OSPF in stile capitolo 7
    rete.collega("Milano", "Torino", 10);
    rete.collega("Milano", "Bologna", 20);
    rete.collega("Torino", "Genova", 15);
    rete.collega("Genova", "Bologna", 30);
    rete.collega("Bologna", "Roma", 40);
    rete.collega("Genova", "Roma", 50);
    rete.collega("Bari", "Lecce", 5);

    for (auto [da, a] : {std::pair{"Torino", "Roma"}, {"Milano", "Genova"},
                         {"Milano", "Lecce"}}) {
        if (auto p = rete.cammino_minimo(da, a)) {
            std::cout << std::format("{} -> {}: costo {}, via", da, a, p->costo);
            for (const auto &n : p->nodi)
                std::cout << ' ' << n;
            std::cout << '\n';
        } else {
            std::cout << std::format("{} -> {}: non raggiungibile\n", da, a);
        }
    }
}
```

I test usano una macro minima per non dipendere da librerie esterne; in un progetto reale si userebbero GoogleTest o Catch2, installati con vcpkg o scaricati da CMake con `FetchContent`.

```cpp
#include "grafo.hpp"

#include <cstdlib>
#include <iostream>

static int falliti = 0;

#define VERIFICA(cond)                                                    \
    do {                                                                  \
        if (!(cond)) {                                                    \
            std::cerr << __FILE__ << ':' << __LINE__ << ": " #cond "\n";  \
            ++falliti;                                                    \
        }                                                                 \
    } while (0)

int main()
{
    Grafo g;
    g.collega("A", "B", 1);
    g.collega("B", "C", 2);
    g.collega("A", "C", 5);

    auto p = g.cammino_minimo("A", "C");
    VERIFICA(p && p->costo == 3);
    VERIFICA(p && p->nodi == (std::vector<std::string>{"A", "B", "C"}));
    VERIFICA(g.cammino_minimo("A", "A")->costo == 0);
    VERIFICA(!g.cammino_minimo("A", "Z"));          // nodo inesistente

    g.collega("X", "Y", 1);
    VERIFICA(!g.cammino_minimo("A", "Y"));          // componente separata

    std::cout << (falliti ? "TEST FALLITI\n" : "tutti i test superati\n");
    return falliti ? EXIT_FAILURE : EXIT_SUCCESS;
}
```

```text
cmake_minimum_required(VERSION 3.25)
project(rotte LANGUAGES CXX)

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

option(CON_SANITIZER "compila con AddressSanitizer e UBSan" OFF)
if(CON_SANITIZER)
  add_compile_options(-fsanitize=address,undefined -fno-omit-frame-pointer)
  add_link_options(-fsanitize=address,undefined)
endif()

add_library(grafo src/grafo.cpp)
target_include_directories(grafo PUBLIC include)
target_compile_options(grafo PRIVATE -Wall -Wextra -Wpedantic)

add_executable(rotte src/main.cpp)
target_link_libraries(rotte PRIVATE grafo)

enable_testing()
add_executable(test_grafo tests/test_grafo.cpp)
target_link_libraries(test_grafo PRIVATE grafo)
add_test(NAME grafo COMMAND test_grafo)
```

```text
$ cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Debug -DCON_SANITIZER=ON
$ cmake --build build
$ ./build/rotte
Torino -> Roma: costo 65, via Torino Genova Roma
Milano -> Genova: costo 25, via Milano Torino Genova
Milano -> Lecce: non raggiungibile
$ ctest --test-dir build --output-on-failure
100% tests passed, 0 tests failed out of 1
```

Estensioni: leggere la rete da un file di testo; calcolare la tabella di instradamento completa di un nodo, cioè il primo salto verso ogni destinazione; simulare il guasto di un collegamento e ricalcolare i percorsi; misurare i tempi su un grafo casuale di un milione di nodi.

### Concorrenza: data race, mutex e atomic

<p class="esercizio"><span class="lang">C++</span><span class="liv">◆◆◆</span> Conta i numeri primi minori di cinque milioni con più thread, accumulando il risultato in quattro modi diversi: senza protezione, con un mutex, con una variabile atomica e con somme parziali per thread. Confronta risultati e tempi e analizza la versione errata con ThreadSanitizer.</p>

```cpp
// primi_par.cpp - conteggio dei primi in parallelo: quattro modi di sommare
#include <algorithm>
#include <atomic>
#include <chrono>
#include <cstdint>
#include <format>
#include <iostream>
#include <mutex>
#include <string_view>
#include <thread>
#include <vector>

static bool primo(std::uint32_t n)
{
    if (n < 2)
        return false;
    for (std::uint32_t d = 2; d * d <= n; ++d)
        if (n % d == 0)
            return false;
    return true;
}

// divide [0, limite) in blocchi da 10 000 numeri assegnati a turno ai thread:
// con un'assegnazione "a pettine" di un numero alla volta e due thread, uno
// riceverebbe solo i pari (facili) e l'altro solo i dispari (difficili)
template <typename F>
void in_parallelo(unsigned n_thread, std::uint32_t limite, F lavoro)
{
    constexpr std::uint32_t B = 10'000;
    std::vector<std::jthread> thread;              // jthread: join automatico
    for (unsigned t = 0; t < n_thread; ++t)
        thread.emplace_back([=] {
            for (std::uint32_t inizio = t * B; inizio < limite;
                 inizio += n_thread * B)
                for (std::uint32_t n = inizio; n < std::min(inizio + B, limite); ++n)
                    lavoro(t, n);
        });
}                                                  // qui tutti i thread finiscono

int main(int argc, char *argv[])
{
    const std::uint32_t N = 5'000'000;
    const unsigned T = std::max(2u, std::thread::hardware_concurrency());
    const bool con_race = argc > 1 && std::string_view{argv[1]} == "race";

    auto misura = [](const char *nome, auto f) {
        auto t0 = std::chrono::steady_clock::now();
        long risultato = f();
        std::chrono::duration<double> s = std::chrono::steady_clock::now() - t0;
        std::cout << std::format("{:<20} {:>7} primi  {:.3f} s\n", nome, risultato,
                                 s.count());
    };

    misura("un thread", [&] {
        long c = 0;
        for (std::uint32_t n = 0; n < N; ++n)
            c += primo(n);
        return c;
    });
    if (con_race)                                  // SBAGLIATO: data race
        misura("senza protezione", [&] {
            long c = 0;
            in_parallelo(T, N, [&](unsigned, std::uint32_t n) { c += primo(n); });
            return c;
        });
    misura("mutex", [&] {
        long c = 0;
        std::mutex m;
        in_parallelo(T, N, [&](unsigned, std::uint32_t n) {
            bool p = primo(n);                     // calcolo fuori dal lock
            std::lock_guard lock{m};
            c += p;
        });
        return c;
    });
    misura("atomic", [&] {
        std::atomic<long> c{0};
        in_parallelo(T, N, [&](unsigned, std::uint32_t n) {
            c.fetch_add(primo(n), std::memory_order_relaxed);
        });
        return c.load();
    });
    misura("somme locali", [&] {
        struct alignas(64) Parziale { long c = 0; };   // una riga di cache ciascuno
        std::vector<Parziale> parziali(T);
        in_parallelo(T, N, [&](unsigned t, std::uint32_t n) {
            parziali[t].c += primo(n);
        });
        long c = 0;
        for (const auto &p : parziali)
            c += p.c;
        return c;
    });
}
```

Su un computer con due core:

```text
$ g++ -std=c++20 -Wall -Wextra -O2 primi_par.cpp -o primi_par
$ ./primi_par race
un thread             348513 primi  1.030 s
senza protezione      176820 primi  0.523 s
mutex                 348513 primi  0.801 s
atomic                348513 primi  0.552 s
somme locali          348513 primi  0.514 s
$ g++ -std=c++20 -O1 -g -fsanitize=thread primi_par.cpp -o primi_tsan
$ ./primi_tsan race
WARNING: ThreadSanitizer: data race (pid=551)
  Read of size 8 at 0x7ffcf42d1348 by thread T2:
  Previous write of size 8 at 0x7ffcf42d1348 by thread T1:
SUMMARY: ThreadSanitizer: data race primi_par.cpp:63 in operator()
```

La versione senza protezione è veloce ma sbagliata di circa la metà, non di qualche unità: con l'ottimizzazione il compilatore, che può assumere l'assenza di data race, tiene il contatore in un registro per tutto il blocco e lo riscrive alla fine, e i due thread si sovrascrivono a vicenda. È la dimostrazione concreta del perché una data race è comportamento indefinito. Il mutex è corretto ma paga il costo del lock a ogni numero; l'atomic costa meno; le somme locali, una per thread e allineate a 64 byte per evitare che due contatori condividano la stessa riga di cache (*false sharing*), non richiedono alcuna sincronizzazione fino alla somma finale e sono le più veloci. Il commento sulla distribuzione del lavoro ricorda un altro errore classico: assegnare i numeri ai thread "a pettine" uno alla volta darebbe, con due thread, tutti i pari al primo e tutti i dispari al secondo, e il guadagno del parallelismo sparirebbe.

Estensioni: misurare i tempi con 1, 2, 4 e 8 thread su una macchina con più core e disegnare il grafico dell'accelerazione; sostituire il ciclo con `std::transform_reduce` e la politica `std::execution::par`; ripetere l'esperimento in Python con thread e processi (capitolo 12) e confrontare.

## !Progetto del capitolo

!!! progetto "Progetto: un analizzatore di pacchetti offline"
    **Obiettivo.** Realizzare in C++20 uno strumento che legga un file di cattura in formato pcap (prodotto da tcpdump o Wireshark, capitolo 6) e produca statistiche sul traffico, curando l'interpretazione rigorosa di dati binari potenzialmente malformati.

    **Requisiti funzionali.**

    1. Lettura dell'intestazione globale e dei record del formato pcap, in entrambi gli ordini dei byte, con verifica di ogni lunghezza prima dell'uso.
    2. Decodifica di Ethernet, IPv4, IPv6, TCP, UDP e ICMP, con classi distinte e `std::span<const std::byte>` per le porzioni del pacchetto, senza copie.
    3. Statistiche: pacchetti e byte per protocollo, primi dieci indirizzi e porte per traffico, conversazioni TCP con durata e byte scambiati.
    4. Rilevamento di semplici anomalie: scansioni di porte (molti SYN verso porte diverse dallo stesso mittente), pacchetti malformati, frammenti sovrapposti.
    5. Errori gestiti con `std::expected`: un pacchetto malformato viene contato e segnalato, mai causa di crash.

    **Requisiti di qualità.** Progetto CMake con libreria, programma e test; nessun `new`, `delete` o array del C; clang-tidy senza avvisi con i controlli `cppcoreguidelines-*` e `bugprone-*`; tutti i test eseguiti con AddressSanitizer e UBSan; un fuzzer libFuzzer sulla funzione di decodifica eseguito per almeno un'ora senza crash.

    **Collegamento con la sicurezza.** I dissettori di protocollo sono tra i componenti più attaccati: Wireshark e tcpdump hanno avuto centinaia di vulnerabilità proprio in quel codice. Una relazione descriva le scelte fatte per rendere sicuro il parser e i bug trovati dal fuzzer durante lo sviluppo.

    **Valutazione suggerita.** Correttezza della decodifica (30%), robustezza e fuzzing (30%), qualità del codice (25%), relazione (15%).

## !Soluzioni degli esercizi di teoria

1. Un riferimento è un altro nome per un oggetto esistente: non può essere nullo né essere spostato su un altro oggetto, e si usa con la sintassi dell'oggetto. Un puntatore è una variabile che contiene un indirizzo, può essere nullo e cambiare. Serve un puntatore quando l'oggetto può mancare, quando l'oggetto riferito deve cambiare o per interagire con le API del C.
2. Le astrazioni non costano nulla rispetto al codice equivalente scritto a mano, e ciò che non si usa non si paga. Esempi: `std::vector` è veloce quanto un array dinamico gestito a mano; `std::sort` con una lambda è più veloce di `qsort` perché il confronto viene espanso nel codice; `unique_ptr` occupa quanto un puntatore semplice.
3. Ogni risorsa è posseduta da un oggetto che la acquisisce nel costruttore e la rilascia nel distruttore; poiché i distruttori degli oggetti locali vengono chiamati in ogni modo si esca dal blocco, eccezioni comprese, il rilascio è garantito senza scrivere codice di pulizia. In Java e Python lo stesso scopo è servito da `try-with-resources` e `with`, che però vanno ricordati a ogni uso.
4. La copia generata dal compilatore copia il puntatore: i due oggetti condividono lo stesso blocco, che viene liberato due volte (doppia liberazione) e può essere modificato da uno all'insaputa dell'altro. Soluzioni: definire copia e spostamento secondo la regola del cinque (o vietare la copia con `= delete`), oppure, meglio, sostituire il puntatore con un `std::vector<char>` o un `std::unique_ptr<char[]>` e applicare la regola dello zero.
5. `std::move` è solo una conversione a riferimento a valore temporaneo (*rvalue reference*), che permette al compilatore di scegliere il costruttore o l'assegnamento di spostamento. Dopo lo spostamento l'oggetto è in uno stato valido ma non specificato: si può distruggere o riassegnare, ma non si deve fare affidamento sul suo contenuto.
6. Se uno spostamento sollevasse un'eccezione a metà riallocazione, una parte degli elementi sarebbe nel nuovo blocco e una parte nel vecchio, già modificati, e non si potrebbe tornare allo stato precedente. Con la copia, in caso di eccezione basta buttare via il nuovo blocco: il vettore originale è intatto. È la garanzia forte di sicurezza rispetto alle eccezioni.
7. Nodi dell'albero: `unique_ptr` dal padre ai figli. Texture condivisa: `shared_ptr`. Puntatore al padre: `weak_ptr` (se l'albero usa `shared_ptr`) o un semplice puntatore non proprietario (se usa `unique_ptr`), per non creare un ciclo. Parametro di sola lettura: `const T &`.
8. Errori chiari nel punto della chiamata invece che nel corpo del template, documentazione dei requisiti nell'interfaccia, sovraccarico basato sui requisiti. Esempio: `template <typename T> concept ConArea = requires(const T &x) { { x.area() } -> std::convertible_to<double>; };`.
9. Gli elementi del vettore sono contigui e vengono letti a blocchi dalla cache e prefetchati dal processore; spostare elementi contigui con `memmove` è molto veloce. Per inserire in una lista bisogna prima trovare la posizione seguendo i puntatori, nodo per nodo, con un accesso alla memoria non prevedibile e un probabile *cache miss* per ogni nodo, e ogni nodo richiede un'allocazione.
10. `push_back` durante il ciclo può riallocare il vettore e invalidare gli iteratori usati dal for su intervalli: comportamento indefinito. Correzione: raccogliere i nuovi elementi in un vettore a parte e aggiungerli dopo il ciclo, oppure iterare con un indice sulla dimensione originale: `for (std::size_t i = 0, n = v.size(); i < n; ++i) if (v[i] % 2 == 1) v.push_back(v[i] * 10);`.
11. La vista restituita fa riferimento a `minuscolo`, una stringa locale distrutta al ritorno dalla funzione: chi la usa legge memoria liberata. Inoltre, se il nome non contiene un punto, `rfind` restituisce `npos` e `substr` solleva `std::out_of_range`. Si corregge restituendo una `std::string` (che possiede i propri dati) e gestendo il caso senza punto.
12. Quando l'errore è un esito normale e frequente, previsto dal chiamante (un input non valido, un file mancante, un valore non trovato), quando conta la prevedibilità delle prestazioni o quando le eccezioni sono disabilitate nel progetto. Le eccezioni restano adatte agli errori rari e gravi, da propagare lontano dal punto in cui si verificano.
13. È l'accesso contemporaneo di due thread alla stessa posizione di memoria non atomica, con almeno una scrittura e senza sincronizzazione. Il compilatore e il processore ottimizzano assumendo che non accada: possono tenere i valori nei registri, riordinare le operazioni, spezzare le scritture. Il risultato può essere qualsiasi cosa, come mostra il laboratorio, in cui si perde metà del conteggio.
14. Attiva i controlli della libreria standard di GCC: indici di `operator[]`, `front` e `back` su contenitori vuoti, precondizioni di molti algoritmi. In produzione trasforma un accesso fuori dai limiti, potenzialmente sfruttabile, in una terminazione immediata del programma, con un costo minimo.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 26 ore: basi e differenze dal C (4 ore), classi, RAII e spostamento (6 ore), puntatori intelligenti (3 ore), template e concetti (4 ore), libreria standard e ranges (5 ore), concorrenza e sicurezza (4 ore), più il laboratorio.
    - **Insegnare il C++ moderno da subito**: partire da `std::vector`, `std::string`, riferimenti e RAII, e mostrare puntatori nudi, `new` e array del C solo dopo, come strumenti di basso livello. È l'approccio di Stroustrup in *A Tour of C++* e di Kate Gregory, che ha formalizzato lo "Stop teaching C" nell'insegnamento del C++.
    - **Compiler Explorer**: confrontare il codice generato per un ciclo scritto a mano, un algoritmo standard e una vista dei ranges rende tangibile il principio delle astrazioni a costo zero.
    - **Il laboratorio della regola del cinque**: far contare copie e spostamenti, come nel primo laboratorio, è il modo più efficace per far capire semantica di spostamento e `noexcept`.
    - **Errori comuni**: dimenticare il distruttore virtuale; catturare per riferimento nelle lambda che sopravvivono; usare un oggetto dopo `std::move`; modificare un contenitore mentre lo si scorre; usare `shared_ptr` ovunque "per sicurezza"; restituire `string_view` a stringhe temporanee.
    - **Verifica**: esercizi 1–9 e 12 per lo scritto; 10, 11, 13 e 14 per l'orale; il progetto come valutazione del modulo, eventualmente in coppia.

## !Letture consigliate

- B. Stroustrup, *A Tour of C++*, 3ª edizione, Addison-Wesley. Il C++20 in duecento pagine, scritto dal suo creatore.
- B. Stroustrup, *Programming: Principles and Practice Using C++*, 3ª edizione, Addison-Wesley. Il manuale universitario per chi impara a programmare con il C++.
- S. Meyers, *Effective Modern C++*, O'Reilly. Quarantadue consigli su C++11 e C++14, ancora attualissimi su spostamento, puntatori intelligenti e lambda.
- N. M. Josuttis, *C++20: The Complete Guide*, NicoJosuttis. Tutte le novità del C++20, concetti e ranges compresi.
- B. Stroustrup, H. Sutter (a cura di), *C++ Core Guidelines*, disponibili gratuitamente su GitHub.
- cppreference.com: il riferimento online per il linguaggio e la libreria standard, con le tabelle di supporto dei compilatori.

