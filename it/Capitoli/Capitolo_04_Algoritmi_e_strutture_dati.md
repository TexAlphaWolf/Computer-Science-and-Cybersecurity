<p class="lead">Un programma è fatto di dati organizzati in strutture e di procedimenti che li trasformano. Scegliere la struttura giusta e l'algoritmo giusto fa la differenza tra un servizio che risponde in un millisecondo e uno che non risponde affatto. Questo capitolo raccoglie gli strumenti classici che ogni informatico deve conoscere, e mostra come anche la loro efficienza diventi una questione di sicurezza.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - analizzare il costo di un algoritmo nel caso peggiore, medio e ammortizzato;
    - scegliere tra array, liste, pile, code, tabelle hash, alberi e heap in base alle operazioni richieste;
    - descrivere e confrontare i principali algoritmi di ordinamento e di ricerca;
    - applicare visita in ampiezza e profondità, Dijkstra, alberi ricoprenti minimi e ordinamento topologico;
    - progettare soluzioni con divide et impera, approccio greedy, programmazione dinamica e backtracking;
    - riconoscere i problemi NP-completi e capire che cosa significa per la crittografia;
    - individuare attacchi che sfruttano il caso peggiore di un algoritmo, come l'hash flooding e il ReDoS.

## Algoritmi e analisi

### Che cos'è un algoritmo

Un **algoritmo** è una sequenza finita di passi non ambigui che trasforma un input in un output e termina sempre. Il termine viene dal nome del matematico persiano al-Khwārizmī, che nel IX secolo descrisse i procedimenti per il calcolo con le cifre indiane. Un algoritmo è indipendente dal linguaggio: lo stesso procedimento si può scrivere in pseudocodice, in Python o in C.

Di un algoritmo interessano tre proprietà:

- **correttezza**: per ogni input valido produce l'output giusto; si dimostra con invarianti e induzione, come visto nel capitolo 3;
- **efficienza**: quante risorse (tempo, memoria, a volte rete o energia) consuma al crescere dell'input;
- **semplicità**: un algoritmo più semplice è più facile da implementare senza errori, e spesso è la scelta giusta quando l'input è piccolo.

### Il modello di costo

Per analizzare un algoritmo si conta il numero di **operazioni elementari** (confronti, assegnamenti, accessi alla memoria), supponendo che ciascuna costi una unità di tempo. È il modello RAM: non descrive esattamente una CPU moderna, con cache e pipeline (capitolo 1), ma predice molto bene come cresce il tempo. Il risultato si esprime con la notazione asintotica del capitolo 3.

Lo stesso algoritmo può comportarsi diversamente su input diversi della stessa dimensione:

- **caso peggiore**: il massimo costo su tutti gli input di dimensione *n*. È una garanzia, ed è quello che interessa in sicurezza, perché un attaccante può scegliere l'input;
- **caso medio**: il costo atteso su input casuali, secondo una distribuzione da specificare;
- **caso migliore**: di solito poco informativo.

La ricerca sequenziale di un elemento in un vettore costa 1 confronto nel caso migliore, *n* nel peggiore e circa *n*/2 in media se l'elemento è presente in una posizione casuale: in tutti i casi interessanti è O(*n*).

### Analisi ammortizzata

Alcune strutture hanno operazioni di solito economiche ma occasionalmente costose. L'**analisi ammortizzata** calcola il costo medio per operazione su una sequenza qualsiasi, nel caso peggiore. L'esempio classico è l'**array dinamico** (`list` in Python, `ArrayList` in Java, `std::vector` in C++): quando è pieno, ne alloca uno grande il doppio e copia gli elementi. Una singola aggiunta può costare O(*n*), ma su *n* aggiunte le copie sono in tutto meno di 2*n* (capitolo 3, serie geometrica), quindi il costo ammortizzato è O(1).

### Memoria e gerarchia

Lo spazio occupato conta quanto il tempo. Un algoritmo **in loco** (*in place*) usa solo O(1) memoria aggiuntiva; la ricorsione consuma spazio sullo stack, una cornice per ogni chiamata attiva. Inoltre la notazione O nasconde l'effetto della cache: scorrere un array contiguo è molte volte più veloce che seguire i puntatori di una lista collegata con lo stesso numero di elementi, perché i dati vicini vengono caricati insieme in una linea di cache. Per questo, nella pratica, gli array vincono spesso anche dove la teoria darebbe un pareggio.

## Strutture dati lineari

### Array e liste collegate

Un **array** memorizza gli elementi in celle contigue: l'elemento *i* si trova all'indirizzo base + *i* · dimensione, quindi l'accesso per indice costa O(1). Inserire o togliere un elemento in mezzo richiede però di spostare tutti quelli successivi: O(*n*).

Una **lista collegata** memorizza ogni elemento in un nodo con un puntatore al successivo (e, nella lista doppia, al precedente). Inserire o togliere un nodo di cui si conosce la posizione costa O(1), ma raggiungere l'elemento *i* richiede di attraversare *i* nodi.

<figure>
<img src="fig/c04_lista.svg" alt="">
<figcaption>Figura – Array e lista collegata. L'inserimento di 25 nell'array sposta tutti gli elementi successivi; nella lista basta aggiornare due puntatori.</figcaption>
</figure>

| Operazione | Array | Array dinamico | Lista collegata |
|---|---|---|---|
| Accesso all'elemento *i* | O(1) | O(1) | O(*n*) |
| Inserimento in testa | O(*n*) | O(*n*) | O(1) |
| Inserimento in coda | — | O(1) ammortizzato | O(1) con puntatore alla coda |
| Inserimento in mezzo (posizione nota) | O(*n*) | O(*n*) | O(1) |
| Ricerca di un valore | O(*n*) | O(*n*) | O(*n*) |

!!! sicurezza "Collegamento con la sicurezza"
    In C l'accesso `a[i]` non controlla che *i* sia dentro i limiti: con un indice sbagliato si legge o si scrive memoria che appartiene ad altro. È l'origine dei **buffer overflow**, la classe di vulnerabilità più sfruttata nella storia (capitolo 31). Linguaggi come Java, Python, C# e Rust controllano i limiti a ogni accesso e trasformano l'errore in un'eccezione invece che in una falla.

### Pile e code

Una **pila** (*stack*) segue la regola LIFO (*last in, first out*): si inserisce (`push`) e si estrae (`pop`) sempre dalla cima. Una **coda** (*queue*) segue la regola FIFO (*first in, first out*): si inserisce in fondo (`enqueue`) e si estrae dalla testa (`dequeue`). Entrambe hanno operazioni in O(1), realizzate con un array o con una lista.

<figure>
<img src="fig/c04_pila_coda.svg" alt="">
<figcaption>Figura – Una pila (LIFO) e una coda circolare (FIFO) realizzate con un array. Nella coda circolare gli indici di testa e coda avanzano modulo la capacità.</figcaption>
</figure>

Le pile sono dappertutto: lo stack delle chiamate di funzione, il pulsante "annulla" di un editor, la valutazione delle espressioni e il controllo delle parentesi bilanciate. Le code servono a gestire richieste nell'ordine di arrivo: lo scheduler dei processi (capitolo 2), i buffer di rete, le code di messaggi tra servizi. La **coda doppia** (*deque*) permette inserimenti ed estrazioni da entrambe le estremità: in Python è `collections.deque`.

!!! esempio "Parentesi bilanciate con una pila"
    Per verificare che una stringa come `{[()()]}` sia bilanciata si scorrono i caratteri: ogni parentesi aperta va sulla pila; per ogni parentesi chiusa si estrae la cima e si controlla che sia la corrispondente aperta. Alla fine la pila deve essere vuota. Con `{[(])}` il controllo fallisce sul quarto carattere: si chiude `]` ma in cima c'è `(`. È lo stesso controllo che fanno i compilatori e i validatori di JSON.

## Tabelle hash

### Il funzionamento

Una **tabella hash** realizza un dizionario, cioè un insieme di coppie chiave–valore, con inserimento, ricerca e cancellazione in tempo medio O(1). L'idea è calcolare dalla chiave, con una **funzione di hash**, la posizione in un array di *m* celle (*bucket*): posizione = *h*(*k*) mod *m*. Poiché le chiavi possibili sono molte più delle celle, due chiavi possono finire nella stessa posizione (principio dei cassetti, capitolo 3): è una **collisione**. Le strategie per gestirla sono due:

- **concatenamento** (*chaining*): ogni cella contiene una lista delle coppie che vi finiscono; è la soluzione di Java (`HashMap`, che trasforma le liste lunghe in alberi);
- **indirizzamento aperto** (*open addressing*): in caso di collisione si prova un'altra cella secondo una regola fissa (sondaggio lineare, quadratico o doppio hash); è la soluzione dei dizionari di Python.

<figure>
<img src="fig/c04_hash.svg" alt="">
<figcaption>Figura – Una tabella hash con concatenamento. Le chiavi «rossi» e «verdi» collidono nella cella 3 e vengono messe nella stessa lista.</figcaption>
</figure>

### Fattore di carico e ridimensionamento

Il **fattore di carico** α = *n*/*m* è il numero medio di elementi per cella. Con una buona funzione di hash, una ricerca costa in media O(1 + α). Quando α supera una soglia (0,75 in Java, circa 2/3 in Python), la tabella viene ricreata con un numero doppio di celle e tutte le chiavi vengono reinserite: un'operazione O(*n*), ma rara, quindi il costo ammortizzato resta O(1). Il caso peggiore, con tutte le chiavi nella stessa cella, è invece O(*n*) per operazione.

### Le funzioni di hash per le tabelle

Una funzione di hash per tabelle deve essere veloce e distribuire uniformemente le chiavi. **Non** è la stessa cosa di una funzione di hash crittografica (SHA-256, capitolo 27), che deve resistere a chi cerca collisioni ma è molto più lenta. Tra le due esiste una via di mezzo: le funzioni con chiave come **SipHash**, veloci ma impossibili da prevedere senza conoscere una chiave segreta casuale scelta all'avvio del programma.

!!! sicurezza "Hash flooding"
    Nel 2011 Alexander Klink e Julian Wälde mostrarono che i server web scritti in PHP, Java, Python, Ruby e ASP.NET usavano funzioni di hash prevedibili per memorizzare i parametri delle richieste HTTP. Inviando un'unica richiesta POST con migliaia di parametri costruiti per collidere tutti nella stessa cella, ogni inserimento diventava O(*n*) e l'intera richiesta O(*n*²): pochi kilobyte di dati tenevano occupato un core per minuti. La correzione è stata limitare il numero di parametri e adottare funzioni di hash con chiave casuale: da Python 3.4 gli hash delle stringhe usano SipHash con un seme diverso a ogni avvio (si può osservare lanciando due volte `python3 -c "print(hash('ciao'))"`).

### Insiemi, filtri di Bloom e altre varianti

Una tabella hash senza valori è un **insieme** (`set`, `HashSet`). Quando la memoria è scarsa e si accetta qualche falso positivo, si usa un **filtro di Bloom**: un array di bit e *k* funzioni di hash; per inserire un elemento si mettono a 1 i *k* bit indicati, per cercarlo si controlla che siano tutti a 1. Un filtro di Bloom può dire "forse presente" quando l'elemento non c'è, ma non dice mai "assente" quando c'è. I browser lo hanno usato per verificare rapidamente se un URL compariva in una lista di siti malevoli, prima di interrogare il server per la conferma.

## Alberi

### Alberi binari di ricerca

Un **albero binario di ricerca** (BST) è un albero binario in cui, per ogni nodo, le chiavi del sottoalbero sinistro sono minori della sua e quelle del sottoalbero destro maggiori. La ricerca parte dalla radice e scende a sinistra o a destra a ogni confronto, quindi costa O(*h*), dove *h* è l'altezza. Una **visita in ordine** (sinistra, nodo, destra) restituisce le chiavi ordinate.

<figure>
<img src="fig/c04_bst.svg" alt="">
<figcaption>Figura – Lo stesso insieme di chiavi in un albero di ricerca bilanciato (altezza 2) e in uno degenere, ottenuto inserendo le chiavi già in ordine (altezza 6).</figcaption>
</figure>

L'altezza dipende dall'ordine di inserimento: con chiavi casuali è in media O(log *n*), ma inserendo chiavi già ordinate l'albero degenera in una lista e ogni operazione diventa O(*n*). Gli **alberi bilanciati** risolvono il problema ristrutturandosi con rotazioni dopo ogni inserimento o cancellazione:

- gli **alberi AVL** mantengono la differenza di altezza tra i sottoalberi di ogni nodo al massimo pari a 1;
- gli **alberi rosso-neri** colorano i nodi e impongono regole che limitano l'altezza a 2 log<sub>2</sub>(*n* + 1). Sono usati in `TreeMap` di Java, in `std::map` di C++ e nello scheduler CFS di Linux (capitolo 2).

Rispetto a una tabella hash, un albero bilanciato è più lento (O(log *n*) invece di O(1) in media), ma mantiene le chiavi ordinate: permette di trovare il minimo, il successore e tutte le chiavi in un intervallo.

### B-alberi

Quando i dati stanno su disco, ogni accesso a un nodo costa un'operazione di I/O, migliaia di volte più lenta di un accesso in memoria. I **B-alberi** riducono l'altezza facendo nodi molto larghi: ogni nodo contiene centinaia di chiavi e altrettanti figli, ed è grande quanto un blocco del disco. Con 500 chiavi per nodo, un B-albero di altezza 3 indicizza oltre cento milioni di chiavi, quindi una ricerca richiede tre o quattro letture. Quasi tutti i database relazionali (capitolo 19) e molti file system (NTFS, Btrfs, APFS) usano B-alberi o la variante **B+-albero**, in cui i dati stanno solo nelle foglie collegate tra loro per scorrere rapidamente un intervallo.

<figure>
<img src="fig/c04_btree.svg" alt="">
<figcaption>Figura – Un B+-albero: i nodi interni contengono solo chiavi di separazione, le foglie contengono i dati e sono collegate per le ricerche su intervalli.</figcaption>
</figure>

### Heap e code con priorità

Una **coda con priorità** restituisce sempre l'elemento con la priorità più alta (o più bassa). Si realizza con un **heap binario**: un albero binario completo in cui ogni nodo è minore o uguale ai figli (*min-heap*). Il minimo è sempre nella radice. Poiché l'albero è completo, si memorizza in un array senza puntatori: i figli del nodo *i* sono in 2*i* + 1 e 2*i* + 2, il padre in ⌊(*i* − 1)/2⌋.

<figure>
<img src="fig/c04_heap.svg" alt="">
<figcaption>Figura – Un min-heap come albero e come array. Inserendo 3 in fondo, l'elemento risale scambiandosi con il padre finché la proprietà dell'heap non è ripristinata.</figcaption>
</figure>

Inserire un elemento significa metterlo in fondo e farlo **risalire** scambiandolo con il padre finché è più piccolo; estrarre il minimo significa sostituire la radice con l'ultimo elemento e farlo **scendere**. Entrambe le operazioni costano O(log *n*). Le code con priorità servono negli scheduler, nell'algoritmo di Dijkstra, nella simulazione di eventi e nel trovare i *k* elementi più grandi di un flusso di dati. In Python sono nel modulo `heapq`, in Java nella classe `PriorityQueue`. Un esempio tipico in un SOC: trovare i dieci indirizzi IP che generano più traffico tra milioni di righe di log. Ordinare tutto costerebbe O(*n* log *n*); mantenendo invece un min-heap con i soli dieci migliori visti finora, e sostituendo la radice quando arriva un valore più grande, il costo scende a O(*n* log *k*) con *k* = 10, e la memoria resta costante qualunque sia la dimensione del log.

### Trie

Un **trie** (albero dei prefissi) memorizza stringhe carattere per carattere: ogni arco è un carattere e ogni cammino dalla radice è un prefisso. Cercare una stringa di lunghezza *L* costa O(*L*), indipendentemente dal numero di stringhe memorizzate, e trovare tutte le parole con un certo prefisso è immediato. I trie si usano nel completamento automatico, nei correttori ortografici e, in una forma compressa, nelle tabelle di routing dei router, dove si cerca il **prefisso più lungo** che corrisponde all'indirizzo di destinazione (capitolo 7).

## Ordinamento

### Perché ordinare

Ordinare è una delle operazioni più frequenti: rende possibile la ricerca binaria, raggruppa i duplicati, permette di fondere due elenchi in tempo lineare. Gli algoritmi di ordinamento sono anche il miglior esempio di come idee diverse portino a costi molto diversi. Due proprietà li distinguono, oltre al tempo:

- un ordinamento è **stabile** se mantiene l'ordine relativo degli elementi con chiave uguale; serve quando si ordina per più criteri (prima per nome, poi stabilmente per città);
- un ordinamento è **in loco** se usa solo O(1) o O(log *n*) memoria aggiuntiva.

### Ordinamenti elementari

L'**insertion sort** scorre il vettore e inserisce ogni elemento al suo posto tra quelli già ordinati, spostando a destra i maggiori. Nel caso peggiore (vettore in ordine inverso) fa circa *n*²/2 confronti: O(*n*²). Ma su un vettore quasi ordinato è quasi lineare, ed è velocissimo su vettori piccoli: per questo gli ordinamenti delle librerie lo usano per i pezzi sotto una certa dimensione. Il **selection sort** e il **bubble sort** sono anch'essi O(*n*²) e hanno interesse soprattutto didattico.

### Merge sort

Il **merge sort** applica il *divide et impera*: divide il vettore a metà, ordina ricorsivamente le due metà e le **fonde** scorrendole insieme e prendendo ogni volta il più piccolo dei due elementi in testa. La fusione costa O(*n*) e i livelli di ricorsione sono log<sub>2</sub> *n*, quindi il costo è O(*n* log *n*) in ogni caso (capitolo 3, ricorrenze). È stabile, ma richiede O(*n*) memoria aggiuntiva.

<figure>
<img src="fig/c04_mergesort.svg" alt="">
<figcaption>Figura – Il merge sort su otto elementi: la divisione scende fino a vettori di un elemento, la fusione risale costruendo vettori ordinati sempre più lunghi.</figcaption>
</figure>

### Quicksort

Il **quicksort** (Hoare, 1959) sceglie un elemento **pivot**, divide il vettore in loco in due parti, gli elementi minori e quelli maggiori del pivot, e ordina ricorsivamente le parti. In media costa O(*n* log *n*) con costanti molto piccole, ed è in loco. Nel caso peggiore, quando il pivot è sempre il minimo o il massimo, le parti sono sbilanciate e il costo diventa O(*n*²). Con il pivot scelto come primo elemento, il caso peggiore è proprio un vettore già ordinato. Le contromisure sono scegliere il pivot a caso o come mediana di tre elementi, e passare all'heapsort se la ricorsione diventa troppo profonda: è l'**introsort**, usato da `std::sort` in C++.

### Heapsort e ordinamenti non per confronto

L'**heapsort** costruisce un max-heap in O(*n*) e poi estrae ripetutamente il massimo mettendolo in fondo al vettore: O(*n* log *n*) garantito, in loco, ma non stabile e meno efficiente in cache del quicksort.

Si dimostra che qualsiasi algoritmo che ordina **solo confrontando** gli elementi richiede Ω(*n* log *n*) confronti nel caso peggiore: ci sono *n*! ordinamenti possibili, ogni confronto ha due esiti, e servono log<sub>2</sub>(*n*!) ≈ *n* log<sub>2</sub> *n* confronti per distinguerli tutti. Il limite si supera solo sfruttando la struttura delle chiavi:

- il **counting sort** conta quante volte compare ogni valore, ed è O(*n* + *k*) per interi in un intervallo di ampiezza *k*;
- il **radix sort** ordina cifra per cifra con un ordinamento stabile: per indirizzi IPv4 a 32 bit bastano quattro passate su un byte ciascuna.

### Confronto

| Algoritmo | Migliore | Medio | Peggiore | Memoria | Stabile |
|---|---|---|---|---|---|
| Insertion sort | O(*n*) | O(*n*²) | O(*n*²) | O(1) | sì |
| Merge sort | O(*n* log *n*) | O(*n* log *n*) | O(*n* log *n*) | O(*n*) | sì |
| Quicksort | O(*n* log *n*) | O(*n* log *n*) | O(*n*²) | O(log *n*) | no |
| Heapsort | O(*n* log *n*) | O(*n* log *n*) | O(*n* log *n*) | O(1) | no |
| Counting sort | O(*n* + *k*) | O(*n* + *k*) | O(*n* + *k*) | O(*k*) | sì |
| Timsort | O(*n*) | O(*n* log *n*) | O(*n* log *n*) | O(*n*) | sì |

Il **Timsort**, ideato da Tim Peters nel 2002 per Python e adottato poi da Java per gli oggetti, combina merge sort e insertion sort e sfrutta le sequenze già ordinate presenti nei dati reali. La figura seguente mostra tempi misurati in Python: la differenza tra O(*n*²) e O(*n* log *n*) diventa enorme molto presto.

<figure>
<img src="fig/c04_tempi.svg" alt="">
<figcaption>Figura – Tempi misurati in Python per ordinare numeri casuali: insertion sort scritto in Python, merge sort scritto in Python e la funzione predefinita sorted() (Timsort in C). Scala logaritmica sull'asse verticale.</figcaption>
</figure>

Con 8000 elementi l'insertion sort ha impiegato circa 0,8 secondi, il merge sort 9 millisecondi e `sorted` meno di un millisecondo. Il secondo divario non dipende dall'algoritmo, ma dal fatto che `sorted` è scritto in C: è un buon promemoria del fatto che, prima di scrivere da sé un algoritmo classico, conviene usare quello della libreria standard.

## Ricerca

### Ricerca binaria

In un vettore ordinato la **ricerca binaria** confronta l'elemento cercato con quello centrale e scarta la metà in cui non può trovarsi. Ogni passo dimezza l'intervallo, quindi servono al più ⌊log<sub>2</sub> *n*⌋ + 1 confronti: 20 per un milione di elementi, 30 per un miliardo.

```python
def ricerca_binaria(v, x):
    basso, alto = 0, len(v) - 1
    while basso <= alto:
        # invariante: se x è in v, allora si trova in v[basso..alto]
        # niente overflow nei linguaggi a interi fissi
        medio = basso + (alto - basso) // 2
        if v[medio] == x:
            return medio
        if v[medio] < x:
            basso = medio + 1
        else:
            alto = medio - 1
    return -1                                    # intervallo vuoto: x non c'è
```

La ricerca binaria è un'idea più generale del cercare in un vettore: si applica a qualsiasi proprietà **monotona**. `git bisect` la usa per trovare il commit che ha introdotto un bug tra migliaia, provando ogni volta il commit a metà dell'intervallo sospetto; allo stesso modo si trova la versione di una libreria in cui è comparsa una vulnerabilità.

### Scegliere la struttura di ricerca

| Esigenza | Struttura consigliata |
|---|---|
| Ricerca per chiave esatta, ordine indifferente | tabella hash |
| Ricerca per chiave e scansione ordinata o per intervalli | albero bilanciato o B-albero |
| Dati statici, molte ricerche | vettore ordinato e ricerca binaria |
| Ricerca per prefisso | trie |
| Appartenenza approssimata con poca memoria | filtro di Bloom |
| Sempre il minimo o il massimo | heap |

## Algoritmi sui grafi

### Visite in ampiezza e in profondità

Quasi tutti gli algoritmi sui grafi partono da una **visita**, che esplora i vertici raggiungibili da una sorgente. Le due visite fondamentali costano entrambe O(|*V*| + |*E*|) con le liste di adiacenza (capitolo 3):

- la **visita in ampiezza** (BFS, *breadth-first search*) usa una coda ed esplora i vertici per livelli: prima i vicini della sorgente, poi i vicini dei vicini. In un grafo non pesato trova i **cammini minimi** in numero di archi;
- la **visita in profondità** (DFS, *depth-first search*) usa una pila, o la ricorsione, e si spinge il più lontano possibile prima di tornare indietro. Serve a trovare cicli, componenti connesse e l'ordinamento topologico.

<figure>
<img src="fig/c04_visite.svg" alt="">
<figcaption>Figura – L'ordine in cui BFS e DFS visitano lo stesso grafo partendo da A. La BFS procede per livelli di distanza, la DFS scende lungo un ramo prima di tornare indietro.</figcaption>
</figure>

Un web crawler è una BFS sul grafo delle pagine; uno strumento di scansione di rete che, da un host compromesso, cerca altri host raggiungibili esegue una visita del grafo della rete. Il garbage collector di Java e di Python marca gli oggetti ancora raggiungibili con una visita a partire dalle variabili in uso.

### Ordinamento topologico

In un grafo orientato **aciclico** (DAG), un ordinamento topologico è una sequenza dei vertici in cui ogni arco va da un vertice a uno successivo. Si ottiene con una DFS, elencando i vertici in ordine inverso di completamento, oppure con l'algoritmo di Kahn, che toglie ripetutamente i vertici senza archi entranti. Lo usano i sistemi di build (`make` compila prima i file da cui altri dipendono), i gestori di pacchetti, systemd per avviare i servizi e i fogli di calcolo per ricalcolare le celle. Se l'algoritmo non riesce a elencare tutti i vertici, il grafo contiene un ciclo: una dipendenza circolare da segnalare.

### Cammini minimi: Dijkstra

In un grafo con archi di peso non negativo, l'**algoritmo di Dijkstra** (1956) trova le distanze minime da una sorgente a tutti i vertici. Mantiene una stima della distanza di ogni vertice, inizialmente infinita tranne la sorgente (0), e ripete:

1. estrai il vertice *u* non ancora definitivo con la stima minima (con una coda con priorità);
2. rendi definitiva la sua distanza;
3. per ogni arco (*u*, *v*) di peso *w*, se dist(*u*) + *w* < dist(*v*), aggiorna dist(*v*) e ricorda che il miglior predecessore di *v* è *u* (*rilassamento*).

<figure>
<img src="fig/c04_dijkstra.svg" alt="">
<figcaption>Figura – L'algoritmo di Dijkstra da A. Gli archi evidenziati formano l'albero dei cammini minimi; accanto a ogni vertice la distanza finale e, nella tabella, l'ordine in cui le distanze diventano definitive.</figcaption>
</figure>

Nell'esempio i vertici diventano definitivi nell'ordine A (0), C (2), B (4), E (5), D (9), F (20). La distanza di D, inizialmente stimata 14 tramite B, scende a 9 quando si scopre il percorso A → C → E → D. Con un heap binario il costo è O((|*V*| + |*E*|) log |*V*|). Dijkstra è alla base del protocollo di routing OSPF (capitolo 7) e dei navigatori stradali. Se esistono archi negativi serve l'algoritmo di **Bellman–Ford**, più lento (O(|*V*| · |*E*|)) ma capace di rilevare i cicli negativi; è l'idea su cui si basano i protocolli *distance vector* come RIP.

### Alberi ricoprenti minimi

Un **albero ricoprente minimo** (MST) di un grafo connesso pesato è un insieme di archi che collega tutti i vertici senza cicli e con peso totale minimo: per esempio il modo più economico di cablare una serie di edifici. Due algoritmi greedy lo trovano:

- **Kruskal** ordina gli archi per peso e li aggiunge uno a uno, scartando quelli che chiuderebbero un ciclo (controllo efficiente con la struttura *union-find*);
- **Prim** fa crescere l'albero da un vertice, aggiungendo ogni volta l'arco più leggero che esce dall'albero.

Lo *Spanning Tree Protocol* degli switch Ethernet (capitolo 6) costruisce un albero ricoprente della rete per eliminare i cicli che farebbero girare i frame all'infinito.

### Flussi e accoppiamenti

Molti problemi di assegnazione si modellano come **flusso massimo** in una rete con capacità: quanti dati possono passare da una sorgente a una destinazione? Il teorema *max-flow min-cut* afferma che il flusso massimo è uguale alla capacità del **taglio minimo**, cioè dell'insieme di archi più "economico" da rimuovere per separare sorgente e destinazione. In sicurezza il taglio minimo ha un'interpretazione diretta: è il numero minimo di collegamenti (o di credenziali, o di regole firewall) da interrompere per isolare un bersaglio da un punto d'ingresso.

## Tecniche di progettazione

### Divide et impera

Il **divide et impera** spezza il problema in sottoproblemi indipendenti dello stesso tipo, li risolve ricorsivamente e combina i risultati. Merge sort, quicksort e ricerca binaria ne sono esempi; altri sono la moltiplicazione veloce di interi (Karatsuba), la trasformata di Fourier veloce (FFT) e l'esponenziazione modulare del capitolo 3. I costi si analizzano con le ricorrenze e il teorema dell'esperto.

### Algoritmi greedy

Un algoritmo **greedy** (goloso) costruisce la soluzione facendo a ogni passo la scelta che sembra migliore in quel momento, senza mai tornare indietro. È semplice e veloce, ma funziona solo per problemi con una struttura particolare. Dijkstra, Kruskal e Prim sono greedy e sono corretti; la **codifica di Huffman**, che assegna codici più corti ai simboli più frequenti e sta alla base di ZIP e JPEG, è greedy e ottima.

!!! esempio "Quando il greedy sbaglia"
    Per dare il resto con il minor numero di monete, il greedy prende sempre la moneta più grande possibile. Con gli euro funziona: 63 centesimi = 50 + 10 + 2 + 1. Ma con monete da 1, 3 e 4 e un resto di 6, il greedy sceglie 4 + 1 + 1 (tre monete), mentre la soluzione ottima è 3 + 3 (due monete). Dimostrare che un greedy è corretto è quindi parte essenziale del progetto.

### Programmazione dinamica

La **programmazione dinamica** si applica quando un problema si scompone in sottoproblemi che si **sovrappongono**: invece di risolverli più volte, si risolvono una volta sola e si memorizzano i risultati in una tabella. Si può procedere dall'alto con la ricorsione e una cache (*memoizzazione*) o dal basso riempiendo la tabella in ordine. Il calcolo dei numeri di Fibonacci passa così da tempo esponenziale a lineare.

Un esempio importante in sicurezza è la **distanza di edit** (di Levenshtein): il numero minimo di inserimenti, cancellazioni e sostituzioni di caratteri per trasformare una stringa in un'altra. Detta *D*[*i*][*j*] la distanza tra i primi *i* caratteri di *a* e i primi *j* di *b*:

<p class="formula">D[i][j] = min( D[i−1][j] + 1, D[i][j−1] + 1, D[i−1][j−1] + (a<sub>i</sub> ≠ b<sub>j</sub>) )</p>

<figure>
<img src="fig/c04_levenshtein.svg" alt="">
<figcaption>Figura – La tabella della distanza di edit tra «kitten» e «sitting»: ogni cella dipende dalle tre vicine in alto a sinistra. Il valore finale, 3, corrisponde a due sostituzioni e un inserimento.</figcaption>
</figure>

La tabella ha (|*a*| + 1)(|*b*| + 1) celle, ciascuna calcolata in O(1). La distanza di edit serve nei correttori ortografici, nel confronto di sequenze di DNA e nel rilevamento del **typosquatting**: domini come `paypa1.com` o `arnazon.com` sono a distanza 1 o 2 da marchi noti e vengono registrati per il phishing (capitolo 32). Un sistema di difesa può segnalare i domini appena registrati che distano poco da quelli dell'azienda.

Il **problema dello zaino** (*knapsack*) è un altro classico: dati oggetti con peso e valore e uno zaino di capacità *W*, quali oggetti scegliere per massimizzare il valore? La programmazione dinamica lo risolve in O(*n* · *W*). Con oggetti di peso 1, 3, 4, 5 e valore 1, 4, 5, 7, e capacità 7, il valore massimo è 9, ottenuto con i due oggetti di peso 3 e 4. Il greedy che sceglie per primo l'oggetto con il miglior rapporto valore/peso prenderebbe quello di peso 5 (rapporto 1,4) e poi quello di peso 1, fermandosi a 8.

### Backtracking e ricerca esaustiva

Il **backtracking** esplora lo spazio delle soluzioni costruendole un passo alla volta e tornando indietro appena una soluzione parziale non può essere completata. Risolve sudoku, il problema delle otto regine e la colorazione di grafi. La **ricerca esaustiva** (forza bruta) prova invece tutte le possibilità: è l'unico metodo generale per indovinare una chiave o una password, ed è proprio per questo che la sicurezza si misura in dimensione dello spazio da esplorare (capitolo 3).

### Algoritmi randomizzati

Un algoritmo **randomizzato** usa scelte casuali. Il quicksort con pivot casuale rende il caso peggiore improbabile su qualsiasi input, anche scelto da un avversario; il test di Miller–Rabin (capitolo 3) verifica la primalità con un errore trascurabile; le tabelle hash con seme casuale resistono all'hash flooding. La casualità, in questi casi, è un'arma contro chi conosce l'algoritmo e prova a sfruttarne il caso peggiore. Perché funzioni, però, i numeri casuali devono essere davvero imprevedibili: un generatore pseudocasuale con un seme noto (per esempio l'ora di avvio) permette all'avversario di prevedere le scelte e di tornare a costruire l'input peggiore. Per questo le librerie usano semi presi dalle sorgenti di entropia del sistema operativo.

## Algoritmi sulle stringhe

### Ricerca di un pattern

Cercare un pattern di lunghezza *m* in un testo di lunghezza *n* in modo ingenuo costa O(*n* · *m*) nel caso peggiore. Alcuni algoritmi fanno di meglio:

- **Knuth–Morris–Pratt** (KMP) precalcola, per ogni prefisso del pattern, il più lungo bordo (prefisso che è anche suffisso), e dopo un mismatch non riparte da capo: O(*n* + *m*);
- **Boyer–Moore** confronta il pattern da destra e salta avanti di molte posizioni quando trova un carattere che non compare nel pattern; nella pratica è sublineare ed è la base di `grep`;
- **Rabin–Karp** confronta un hash del pattern con un hash "a finestra scorrevole" del testo, aggiornato in O(1) a ogni spostamento; è utile per cercare molti pattern insieme;
- **Aho–Corasick** costruisce un automa da un insieme di pattern e li trova tutti in un solo passaggio sul testo.

!!! sicurezza "Collegamento con la sicurezza"
    Gli IDS come Snort e Suricata, gli antivirus e gli strumenti come YARA devono cercare migliaia di firme in ogni pacchetto o file, alla velocità della rete. Per questo usano Aho–Corasick e sue varianti ottimizzate (come la libreria Hyperscan di Intel): un algoritmo O(*n* · *m*) per ogni firma renderebbe impossibile ispezionare il traffico di una rete da 10 Gbit/s.

### Espressioni regolari

Le **espressioni regolari** descrivono insiemi di stringhe con una sintassi compatta: `^[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}$` riconosce (approssimativamente) un indirizzo email. Teoria e implementazione delle espressioni regolari sono l'argomento del capitolo 5; qui basta sapere che esistono due famiglie di motori. Quelli basati su **automi** (RE2 di Google, il motore di Rust, `grep -E`) garantiscono tempo lineare. Quelli con **backtracking** (PCRE, Python, Java, JavaScript) supportano funzioni in più, come i riferimenti all'indietro, ma su alcune espressioni hanno un caso peggiore esponenziale.

## Complessità computazionale

### Problemi trattabili e intrattabili

La teoria della complessità classifica i **problemi**, non i singoli algoritmi. La classe **P** contiene i problemi di decisione (con risposta sì o no) risolvibili in tempo polinomiale: sono considerati "trattabili". La classe **NP** contiene i problemi per cui una soluzione proposta si può **verificare** in tempo polinomiale. Ogni problema in P è in NP; la domanda se P = NP è il più importante problema aperto dell'informatica teorica, ed è uno dei sette Problemi del Millennio con un premio di un milione di dollari.

Un problema è **NP-completo** se è in NP e ogni problema in NP si riduce a esso in tempo polinomiale. Se se ne risolvesse uno in tempo polinomiale, si risolverebbero tutti. Ne esistono migliaia:

- **SAT**, la soddisfacibilità di una formula booleana (capitolo 3);
- il **commesso viaggiatore** (in versione decisionale): esiste un giro di tutte le città di lunghezza al più *L*?
- la **colorazione** di un grafo con tre colori;
- lo **zaino** e la **somma di sottoinsiemi**;
- il **ciclo hamiltoniano**, che passa una volta per ogni vertice.

<figure>
<img src="fig/c04_classi.svg" alt="">
<figcaption>Figura – Le classi di complessità nell'ipotesi, largamente condivisa, che P ≠ NP. La fattorizzazione degli interi è in NP, ma non si sa se sia in P e si ritiene che non sia NP-completa.</figcaption>
</figure>

Di fronte a un problema NP-completo nella pratica non ci si arrende: si usano algoritmi esponenziali ma efficaci sui casi reali (i SAT solver), algoritmi di **approssimazione** con garanzie sul risultato, o **euristiche** come la ricerca locale e gli algoritmi genetici.

### Complessità e crittografia

La crittografia ha bisogno di problemi **difficili** per l'attaccante, ma la difficoltà "nel caso peggiore" della teoria NP non basta: serve che il problema sia difficile per quasi tutte le istanze generate a caso. Per questo la crittografia a chiave pubblica si basa su problemi specifici, come la **fattorizzazione** (RSA) e il **logaritmo discreto** (Diffie–Hellman, curve ellittiche), che non sono noti come NP-completi ma che decenni di ricerca non sono riusciti a risolvere in tempo polinomiale su un computer classico.

L'algoritmo di **Shor** (1994) risolve entrambi in tempo polinomiale su un computer quantistico sufficientemente grande. Nessuno esiste ancora, ma i dati cifrati oggi potrebbero essere conservati e decifrati domani (*harvest now, decrypt later*). Per questo il NIST ha standardizzato nel 2024 i primi algoritmi **post-quantistici**, basati su problemi dei reticoli (ML-KEM e ML-DSA) e sulle funzioni di hash (SLH-DSA), di cui parleremo nel capitolo 27.

## Algoritmi e sicurezza

### Attacchi al caso peggiore

Un servizio che elabora input non fidati espone il caso peggiore dei suoi algoritmi. Gli **attacchi di complessità algoritmica** inviano input costruiti apposta per farlo scattare e ottengono un denial of service con pochissimo traffico. Gli esempi visti in questo capitolo sono:

| Bersaglio | Input malevolo | Effetto | Difesa |
|---|---|---|---|
| Tabella hash | chiavi che collidono | O(1) → O(*n*) per operazione | hash con chiave casuale (SipHash), limite al numero di chiavi |
| Quicksort con pivot fisso | vettore ordinato o costruito | O(*n* log *n*) → O(*n*²) | pivot casuale, introsort |
| Albero di ricerca non bilanciato | chiavi in ordine | O(log *n*) → O(*n*) | alberi bilanciati |
| Regex con backtracking | stringa che fa esplodere i tentativi | tempo esponenziale (ReDoS) | motori lineari, timeout, regex senza ambiguità |
| Decompressione | "zip bomb" di pochi kB che si espande in GB | memoria e disco esauriti | limiti di dimensione e di rapporto di compressione |
| Parser XML | entità annidate (*billion laughs*) | espansione esponenziale | disabilitare le entità esterne e limitarne l'espansione |

Nel luglio 2019 un'unica espressione regolare con backtracking catastrofico, introdotta in una regola del WAF di Cloudflare, portò al 100% l'uso della CPU dei loro server in tutto il mondo e rese irraggiungibili per circa mezz'ora milioni di siti. Da allora Cloudflare usa motori di regex a tempo lineare.

### Algoritmi a tempo costante

Il tempo di esecuzione può rivelare informazioni segrete. Il confronto naturale tra due stringhe si ferma al primo carattere diverso: se il programma confronta un token inviato dall'utente con quello corretto, misurando i tempi di risposta un attaccante può scoprire quanti caratteri iniziali sono giusti e indovinare il token un carattere alla volta. La difesa è il confronto **a tempo costante**, che esamina sempre tutti i caratteri:

```python
import hmac

def confronto_sicuro(a: bytes, b: bytes) -> bool:
    # tempo indipendente dalla posizione della differenza
    return hmac.compare_digest(a, b)

def confronto_costante_manuale(a: bytes, b: bytes) -> bool:
    if len(a) != len(b):
        return False
    diff = 0
    for x, y in zip(a, b):
        # accumula le differenze senza uscire prima
        diff |= x ^ y
    return diff == 0
```

La stessa idea vale per le operazioni crittografiche (l'esponenziazione modulare del capitolo 3) e, più in generale, per ogni codice che maneggia segreti: niente rami e niente accessi in memoria che dipendano dal valore del segreto. Ne riparleremo con gli attacchi a canale laterale nel capitolo 27.

!!! nota "La lezione del capitolo"
    In sicurezza l'analisi del caso medio non basta: bisogna sempre chiedersi che cosa succede se l'input è scelto da un avversario che conosce l'algoritmo. Strutture bilanciate, hash con chiave casuale, motori di regex lineari, limiti espliciti alle dimensioni e confronti a tempo costante sono la traduzione pratica di questa domanda.

## !Riepilogo

- Un algoritmo si valuta per correttezza ed efficienza; in sicurezza conta il caso peggiore, perché l'input può essere scelto da un avversario.
- L'analisi ammortizzata spiega perché un array dinamico ha inserimenti in coda in O(1) anche se a volte deve copiare tutto.
- Array e liste collegate offrono compromessi opposti tra accesso per indice e inserimento; pile (LIFO) e code (FIFO) hanno operazioni in O(1).
- Le tabelle hash danno operazioni in tempo medio O(1), ma una funzione di hash prevedibile le espone all'hash flooding.
- Gli alberi di ricerca bilanciati garantiscono O(log *n*) e mantengono l'ordine; i B-alberi sono la struttura dei database e dei file system; gli heap realizzano le code con priorità.
- Merge sort e heapsort sono O(*n* log *n*) garantiti; il quicksort è il più veloce in media ma O(*n*²) nel caso peggiore; nessun ordinamento per confronto può scendere sotto Ω(*n* log *n*).
- BFS, DFS, Dijkstra, Kruskal, Prim e l'ordinamento topologico risolvono la maggior parte dei problemi pratici sui grafi.
- Divide et impera, greedy, programmazione dinamica e backtracking sono le tecniche di progetto fondamentali; un greedy va sempre dimostrato corretto.
- I problemi NP-completi non hanno algoritmi polinomiali noti; la crittografia a chiave pubblica si basa invece su problemi specifici come fattorizzazione e logaritmo discreto, vulnerabili a un futuro computer quantistico.
- Hash con chiave casuale, strutture bilanciate, regex lineari, limiti alle dimensioni e confronti a tempo costante difendono dagli attacchi algoritmici.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Qual è il costo, in notazione O, di questi frammenti?</p>

```python
for i in range(n):                 # (a)
    for j in range(i):
        operazione()

i = 1                              # (b)
while i < n:
    operazione()
    i *= 2

for i in range(n):                 # (c)
    k = 1
    while k < n:
        operazione()
        k *= 2
```

<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Disegna l'albero binario di ricerca ottenuto inserendo nell'ordine 4, 2, 6, 1, 3, 5, 7, e quello ottenuto inserendo 1, 2, 3, 4, 5, 6, 7. Qual è l'altezza di ciascuno?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Inserisci nell'ordine 5, 3, 8, 1, 9, 2 in un min-heap inizialmente vuoto e scrivi l'array dopo ogni inserimento. Poi estrai il minimo e scrivi l'array risultante.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Una tabella hash ha 7 celle e funzione <i>h</i>(<i>k</i>) = <i>k</i> mod 7. Inserisci 10, 22, 31, 4, 15, 28, 17 prima con il concatenamento e poi con l'indirizzamento aperto a sondaggio lineare.</p>
<p class="esercizio"><span class="liv">◆</span> <b>5.</b> Mostra i passaggi del merge sort sul vettore [38, 27, 43, 3, 9, 82, 10].</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Perché un quicksort che usa sempre l'ultimo elemento come pivot è pericoloso in un servizio web che ordina dati inviati dagli utenti? Come si corregge?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Qual è il numero minimo di confronti che, nel caso peggiore, un ordinamento per confronto deve fare su 10 elementi? E quanti confronti fa al massimo una ricerca binaria su un milione di elementi?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Con monete da 1, 10 e 25 centesimi, quante monete usa l'algoritmo greedy per un resto di 30? Qual è la soluzione ottima?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Calcola con la tabella della programmazione dinamica la distanza di edit tra «sole» e «sale» e tra «gatto» e «pasta».</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Nel grafo della figura di Dijkstra, quale sarebbe la distanza di D se l'arco E → D pesasse 8 invece di 4? Quale cammino sarebbe scelto?</p>
<p class="esercizio"><span class="liv">◆</span> <b>11.</b> Per quali operazioni scegli una tabella hash e per quali un albero bilanciato? Fai un esempio per ciascuno.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Un filtro di Bloom dice che un URL «forse» è nella lista dei siti malevoli. Che cosa deve fare il browser? E se il filtro dice «assente»?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Spiega perché SAT è in NP. Perché trovare un algoritmo polinomiale per SAT avrebbe conseguenze sulla crittografia?</p>
<p class="esercizio"><span class="liv">◆</span> <b>14.</b> Perché il confronto di un token segreto con <code>==</code> può essere una vulnerabilità? Come si scrive correttamente in Python?</p>

## !Laboratorio di programmazione

### Parentesi bilanciate

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆</span> Verifica con una pila che le parentesi di un'espressione siano bilanciate e indica la posizione del primo errore.</p>

```python
COPPIE = {")": "(", "]": "[", "}": "{"}

def bilanciata(s: str) -> bool:
    pila = []
    for i, c in enumerate(s):
        if c in "([{":
            pila.append(c)
        elif c in COPPIE:
            if not pila or pila.pop() != COPPIE[c]:
                print(f"  errore alla posizione {i}: '{c}' inatteso")
                return False
    if pila:
        print(f"  {len(pila)} parentesi non chiuse")
    return not pila

for s in ["{[()()]}", "{[(])}", "((x + y) * z", "print(a[i] + f(b))"]:
    print(s, "→", bilanciata(s))
```

### Una tabella hash in C

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆</span> Realizza un dizionario stringa → intero con concatenamento e osserva le collisioni.</p>

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

/* poche celle, per vedere le collisioni */
#define M 8

typedef struct Nodo {
    char *chiave;
    int valore;
    struct Nodo *succ;
} Nodo;

static Nodo *tabella[M];

/* funzione di hash di D. J. Bernstein */
static unsigned long djb2(const char *s) {
    unsigned long h = 5381;
    for (; *s; s++) h = h * 33 + (unsigned char)*s;
    return h;
}

static char *copia(const char *s) {            /* strdup non è nello standard C11 */
    char *c = malloc(strlen(s) + 1);
    if (c) strcpy(c, s);
    return c;
}

static void inserisci(const char *chiave, int valore) {
    unsigned long i = djb2(chiave) % M;
    for (Nodo *n = tabella[i]; n; n = n->succ)
        /* aggiorna */
        if (strcmp(n->chiave, chiave) == 0) { n->valore = valore; return; }
    Nodo *n = malloc(sizeof *n);
    if (!n) { perror("malloc"); exit(1); }
    n->chiave = copia(chiave);
    n->valore = valore;
    n->succ = tabella[i];                       /* inserimento in testa alla lista */
    tabella[i] = n;
}

static Nodo *cerca(const char *chiave) {
    for (Nodo *n = tabella[djb2(chiave) % M]; n; n = n->succ)
        if (strcmp(n->chiave, chiave) == 0) return n;
    return NULL;
}

int main(void) {
    const char *porte[] = {"ssh", "http", "https", "dns", "smtp",
                           "ftp", "rdp", "ldap", "smb", "ntp"};
    const int numeri[] = {22, 80, 443, 53, 25, 21, 3389, 389, 445, 123};
    for (int i = 0; i < 10; i++) inserisci(porte[i], numeri[i]);

    /* mostra il contenuto di ogni cella */
    for (int i = 0; i < M; i++) {
        printf("cella %d:", i);
        for (Nodo *n = tabella[i]; n; n = n->succ)
            printf(" %s=%d", n->chiave, n->valore);
        printf("\n");
    }
    Nodo *n = cerca("rdp");
    printf("rdp -> %d\n", n ? n->valore : -1);
    printf("telnet -> %s\n", cerca("telnet") ? "trovato" : "assente");
    for (int i = 0; i < M; i++)                 /* libera la memoria */
        while (tabella[i]) {
            Nodo *t = tabella[i];
            tabella[i] = t->succ;
            free(t->chiave);
            free(t);
        }
    return 0;
}
```

Con 8 celle e 10 chiavi, nell'esecuzione di prova la cella 7 contiene tre chiavi (`ntp`, `smb`, `ftp`) e la cella 4 nessuna. Compila con `gcc -Wall -Wextra -std=c11 -fsanitize=address` per far segnalare automaticamente gli errori di memoria. Come estensione, aggiungi il ridimensionamento quando il fattore di carico supera 0,75.

### Il cammino minimo con Dijkstra

<p class="esercizio"><span class="lang">Java</span><span class="liv">◆◆</span> Implementa Dijkstra con <code>PriorityQueue</code> e ricostruisci i percorsi.</p>

```java
import java.util.*;

public class Dijkstra {
    record Arco(String verso, int peso) {}

    static Map<String, Integer> distanze(Map<String, List<Arco>> g, String sorgente,
                                         Map<String, String> prec) {
        Map<String, Integer> dist = new HashMap<>();
        for (String v : g.keySet()) dist.put(v, Integer.MAX_VALUE);
        dist.put(sorgente, 0);
        PriorityQueue<Map.Entry<Integer, String>> coda =
            new PriorityQueue<>(Map.Entry.comparingByKey());
        coda.add(Map.entry(0, sorgente));
        while (!coda.isEmpty()) {
            var e = coda.poll();
            int d = e.getKey(); String u = e.getValue();
            // voce vecchia: già migliorata
            if (d > dist.get(u)) continue;
            for (Arco a : g.get(u)) {
                int nd = d + a.peso();
                if (nd < dist.get(a.verso())) {            // rilassamento
                    dist.put(a.verso(), nd);
                    prec.put(a.verso(), u);
                    coda.add(Map.entry(nd, a.verso()));
                }
            }
        }
        return dist;
    }

    public static void main(String[] args) {
        Map<String, List<Arco>> g = new TreeMap<>();
        g.put("A", List.of(new Arco("B", 4), new Arco("C", 2)));
        g.put("B", List.of(new Arco("C", 5), new Arco("D", 10)));
        g.put("C", List.of(new Arco("E", 3)));
        g.put("D", List.of(new Arco("F", 11)));
        g.put("E", List.of(new Arco("D", 4)));
        g.put("F", List.of());

        Map<String, String> prec = new HashMap<>();
        Map<String, Integer> dist = distanze(g, "A", prec);
        for (String v : g.keySet()) {
            Deque<String> percorso = new ArrayDeque<>();
            for (String x = v; x != null; x = prec.get(x)) percorso.addFirst(x);
            System.out.printf("%s: %2d  %s%n", v, dist.get(v),
                              String.join(" → ", percorso));
        }
    }
}
```

L'output riproduce la figura del capitolo: per esempio `D:  9  A → C → E → D`. La coda può contenere più voci per lo stesso vertice; quelle superate vengono scartate al controllo `d > dist.get(u)`. È più semplice che aggiornare le priorità dentro l'heap e non peggiora la complessità.

### Rilevare il typosquatting

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Calcola la distanza di edit con due sole righe della tabella e segnala i domini sospetti.</p>

```python
def levenshtein(a: str, b: str) -> int:
    # basta tenere due righe della tabella
    precedente = list(range(len(b) + 1))
    for i, ca in enumerate(a, 1):
        corrente = [i]
        for j, cb in enumerate(b, 1):
            corrente.append(min(precedente[j] + 1,                # cancellazione
                                corrente[j - 1] + 1,              # inserimento
                                precedente[j - 1] + (ca != cb)))  # sostituzione
        precedente = corrente
    return precedente[-1]

MARCHI = ["paypal", "amazon", "google", "unicredit", "poste"]
NUOVI_DOMINI = ["paypa1", "arnazon", "gooogle", "unicredlt",
                "postee", "wikipedia", "amazing"]

print(levenshtein("kitten", "sitting"))           # 3
for dominio in NUOVI_DOMINI:
    for marchio in MARCHI:
        d = levenshtein(dominio, marchio)
        if 0 < d <= 2:
            print(f"ATTENZIONE: {dominio} è a distanza {d} da {marchio}")
```

Il programma segnala correttamente `paypa1`, `arnazon`, `gooogle`, `unicredlt` e `postee`, ma anche `amazing`, che è a distanza 2 da `amazon`: un **falso positivo**. Proponi un miglioramento, per esempio pesando meno le sostituzioni tra caratteri visivamente simili (`l`/`1`, `rn`/`m`, `o`/`0`) e alzando la soglia per le altre.

### Il caso peggiore del quicksort

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆◆</span> Conta i confronti di merge sort e quicksort su dati casuali e già ordinati.</p>

```javascript
let confronti = 0;
const minore = (a, b) => { confronti++; return a < b; };

function mergeSort(v) {
  if (v.length <= 1) return v;
  const m = v.length >> 1;
  const a = mergeSort(v.slice(0, m)), b = mergeSort(v.slice(m));
  const r = [];
  let i = 0, j = 0;
  while (i < a.length && j < b.length) r.push(minore(b[j], a[i]) ? b[j++] : a[i++]);
  return r.concat(a.slice(i), b.slice(j));
}

function quickSort(v, lo = 0, hi = v.length - 1, pivotCasuale = false) {
  while (lo < hi) {
    // sposta un pivot casuale in fondo
    if (pivotCasuale) {
      const k = lo + Math.floor(Math.random() * (hi - lo + 1));
      [v[k], v[hi]] = [v[hi], v[k]];
    }
    const pivot = v[hi];
    let i = lo;
    for (let j = lo; j < hi; j++)
      if (minore(v[j], pivot)) { [v[i], v[j]] = [v[j], v[i]]; i++; }
    [v[i], v[hi]] = [v[hi], v[i]];
    // ricorsione sulla parte più piccola, ciclo sulla più grande: stack O(log n)
    if (i - lo < hi - i) { quickSort(v, lo, i - 1, pivotCasuale); lo = i + 1; }
    else { quickSort(v, i + 1, hi, pivotCasuale); hi = i - 1; }
  }
  return v;
}

const n = 5000;
const casuale = Array.from({ length: n }, () => Math.random());
const ordinato = [...casuale].sort((a, b) => a - b);

for (const [nome, dati] of [["casuale", casuale], ["già ordinato", ordinato]]) {
  confronti = 0; mergeSort([...dati]);                 const m = confronti;
  confronti = 0; quickSort([...dati]);                 const q = confronti;
  confronti = 0; quickSort([...dati], 0, n - 1, true); const qr = confronti;
  console.log(`${nome.padEnd(13)} merge: ${m}  quick: ${q}  quick casuale: ${qr}`);
}
```

In una prova, su dati casuali i tre metodi fanno tra 55.000 e 73.000 confronti. Su dati già ordinati il quicksort con pivot fisso ne fa 12.497.500, esattamente *n*(*n* − 1)/2, mentre quello con pivot casuale resta intorno a 74.000. Nota anche il trucco della ricorsione sulla parte più piccola: senza di esso, nel caso peggiore lo stack crescerebbe fino a *n* chiamate.

### Ordinare e contare dalla riga di comando

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆</span> Trova in un log del server web gli indirizzi con più richieste e con più accessi falliti.</p>

```bash
# chi fa più richieste
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -10
# login falliti per IP
grep ' 401 ' access.log | awk '{print $1}' | sort | uniq -c | sort -rn
# IP distinti in ordine numerico
awk '{print $1}' access.log | sort -u -t. -k1,1n -k2,2n -k3,3n -k4,4n
```

`uniq` riconosce solo le righe duplicate **adiacenti**: per questo si ordina prima. È il motivo per cui la catena `sort | uniq -c | sort -rn` è una delle più usate da chi analizza log.

<p class="esercizio"><span class="lang">PowerShell</span><span class="liv">◆</span> La stessa analisi con oggetti invece che con testo.</p>

```powershell
Get-Content access.log |
    ForEach-Object { ($_ -split ' ')[0] } |
    Group-Object |
    Sort-Object Count -Descending |
    Select-Object -First 10 Count, Name
```

## !Progetto del capitolo

!!! progetto "Progetto: un motore di ricerca di firme"
    **Obiettivo.** Costruire in Python un piccolo scanner che cerchi molte firme (sequenze di byte) all'interno di file, come fanno antivirus e IDS, confrontando algoritmi diversi.

    **Specifica minima.**

    1. Leggere un file di firme nel formato `nome:esadecimale` (per esempio `EICAR:58354f2150...`) e una cartella di file da analizzare.
    2. Implementare la ricerca **ingenua**: per ogni firma, cercarla in ogni file con un doppio ciclo.
    3. Implementare **Aho–Corasick**: costruire il trie delle firme, calcolare i collegamenti di fallimento con una BFS e cercare tutte le firme in un solo passaggio su ogni file.
    4. Verificare su file di prova che i due metodi trovino esattamente le stesse corrispondenze.
    5. Misurare i tempi al crescere del numero di firme (10, 100, 1000) e della dimensione dei file, e disegnare un grafico.
    6. Produrre un rapporto in JSON con file, firma trovata e posizione.

    **Estensioni.** Firme con caratteri jolly (`??` per un byte qualsiasi); scansione ricorsiva con `os.walk` e salto dei file troppo grandi; confronto con lo strumento YARA sulle stesse firme.

    **Collegamento con la sicurezza.** Discutere i limiti delle firme: basta cambiare un byte per eludere una firma esatta. Per esercitarsi usare solo il file di test EICAR, innocuo e riconosciuto da tutti gli antivirus, e mai campioni reali di malware al di fuori di un laboratorio isolato.

    **Valutazione suggerita.** Correttezza (35%), analisi sperimentale e grafico (25%), qualità del codice (20%), relazione sui limiti delle firme (20%).

## !Soluzioni degli esercizi di teoria

1. (a) Il ciclo interno esegue 0 + 1 + … + (*n* − 1) = *n*(*n* − 1)/2 operazioni: O(*n*²). (b) *i* raddoppia a ogni giro: O(log *n*). (c) *n* ripetizioni di un ciclo logaritmico: O(*n* log *n*).
2. Il primo è perfettamente bilanciato, con radice 4, figli 2 e 6 e foglie 1, 3, 5, 7: altezza 2. Il secondo è una catena 1 → 2 → … → 7: altezza 6.
3. [5]; [3, 5]; [3, 5, 8]; [1, 3, 8, 5]; [1, 3, 8, 5, 9]; [1, 3, 2, 5, 9, 8]. Dopo l'estrazione del minimo: [2, 3, 8, 5, 9].
4. Concatenamento: cella 0: 28; cella 1: 22, 15; cella 3: 10, 31, 17; cella 4: 4; le altre vuote. Sondaggio lineare: [28, 22, 15, 10, 31, 4, 17] (per esempio 17 trova occupate le celle 3, 4 e 5 e finisce nella 6).
5. Divisione: [38, 27, 43] e [3, 9, 82, 10], poi [38], [27, 43], [3, 9], [82, 10]. Fusione: [27, 43], [3, 9], [10, 82]; poi [27, 38, 43] e [3, 9, 10, 82]; infine [3, 9, 10, 27, 38, 43, 82].
6. Un utente può inviare dati già ordinati (o costruiti apposta) e far degenerare l'ordinamento in O(*n*²), consumando la CPU del server: un attacco di complessità algoritmica. Si corregge con pivot casuale, introsort o, più semplicemente, usando l'ordinamento della libreria standard e limitando la dimensione dell'input.
7. ⌈log<sub>2</sub> 10!⌉ = ⌈21,8⌉ = 22 confronti; ⌊log<sub>2</sub> 10<sup>6</sup>⌋ + 1 = 20 confronti.
8. Il greedy usa 25 + 1 + 1 + 1 + 1 + 1: sei monete. L'ottimo è 10 + 10 + 10: tre monete.
9. «sole» e «sale»: 1 (una sostituzione). «gatto» e «pasta»: 3 (g → p, t → s, o → a).
10. Il cammino A → C → E → D costerebbe 2 + 3 + 8 = 13, quello A → B → D costa 14: la distanza sarebbe 13, sempre tramite C ed E.
11. Tabella hash per ricerche per chiave esatta senza bisogno di ordine (una cache di sessioni, il conteggio delle parole). Albero bilanciato quando servono ordine, minimo e massimo o intervalli (tutti gli eventi di log tra due istanti, la classifica dei punteggi).
12. «Forse» significa che bisogna verificare, per esempio interrogando il servizio con l'elenco completo; «assente» è certo, perché il filtro di Bloom non ha falsi negativi, e il browser può procedere senza ulteriori controlli.
13. Data un'assegnazione di valori alle variabili, si verifica in tempo lineare che ogni clausola contenga un letterale vero. Poiché SAT è NP-completo, un algoritmo polinomiale implicherebbe P = NP; molti problemi su cui si basa la crittografia (per esempio trovare la chiave dato un testo in chiaro e il suo cifrato) sono in NP, quindi diventerebbero risolvibili in tempo polinomiale, almeno in linea di principio.
14. Perché `==` si ferma al primo carattere diverso e il tempo di risposta rivela quanti caratteri iniziali sono corretti (attacco a tempo). Si usa `hmac.compare_digest(a, b)`, che impiega lo stesso tempo indipendentemente dalla posizione della differenza.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 24 ore, il capitolo più lungo della prima parte: analisi e strutture lineari (4 ore), tabelle hash e alberi (5 ore), ordinamento e ricerca (5 ore), grafi (4 ore), tecniche di progetto (4 ore), complessità e sicurezza (2 ore).
    - **Visualizzare**: siti come VisuAlgo permettono di vedere passo per passo ordinamenti, heap, alberi e Dijkstra. Ancora meglio far eseguire gli algoritmi "a mano" con carte da gioco: l'insertion sort è esattamente il modo in cui si ordina una mano di carte.
    - **Misurare**: far cronometrare agli studenti i propri ordinamenti al raddoppiare di *n* convince più di qualsiasi dimostrazione della differenza tra *n*² e *n* log *n*.
    - **Errori comuni**: confondere caso medio e caso peggiore; pensare che O(1) sia sempre più veloce di O(log *n*) per qualunque *n*; sbagliare gli estremi della ricerca binaria; credere che un algoritmo greedy sia corretto perché funziona sugli esempi.
    - **Verifica**: gli esercizi 1–5 e 7–9 sono adatti allo scritto; 6, 11, 13 e 14 all'orale. Il progetto è adatto a gruppi di due o tre studenti e collega il capitolo alla parte di sicurezza.

## !Letture consigliate

- T. H. Cormen, C. E. Leiserson, R. L. Rivest, C. Stein, *Introduction to Algorithms*, 4ª edizione, MIT Press. Il riferimento universitario per eccellenza, completo e rigoroso.
- R. Sedgewick, K. Wayne, *Algorithms*, 4ª edizione, Addison-Wesley. Molto pratico, con implementazioni in Java e un ottimo corso online gratuito.
- S. S. Skiena, *The Algorithm Design Manual*, 3ª edizione, Springer. Orientato alla soluzione di problemi reali, con un catalogo dei problemi classici.
- J. Kleinberg, É. Tardos, *Algorithm Design*, Pearson. Eccellente su greedy, programmazione dinamica, flussi e NP-completezza.
- C. Demetrescu, I. Finocchi, G. F. Italiano, *Algoritmi e strutture dati*, 2ª edizione, McGraw-Hill. Un buon testo in italiano, adatto ai corsi universitari.

