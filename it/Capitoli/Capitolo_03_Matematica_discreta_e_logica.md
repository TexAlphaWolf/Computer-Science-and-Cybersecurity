<p class="lead">L'informatica è fatta di oggetti discreti: bit, caratteri, nodi di una rete, stati di un programma. La matematica che li descrive non è quella del continuo e delle derivate, ma quella degli insiemi, della logica, del conteggio e dei numeri interi. È il linguaggio con cui si dimostra che un algoritmo è corretto, si stima quanto tempo serve per indovinare una password e si costruisce la crittografia a chiave pubblica.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - usare insiemi, relazioni e funzioni e riconoscerli nelle strutture dati e nei database;
    - scrivere e semplificare formule logiche, costruire tabelle di verità e usare i quantificatori;
    - dimostrare proprietà con i principali metodi, compresa l'induzione e gli invarianti di ciclo;
    - contare configurazioni con permutazioni e combinazioni e stimare lo spazio delle password;
    - calcolare probabilità condizionate e applicare il teorema di Bayes ai sistemi di rilevamento;
    - lavorare con l'aritmetica modulare, l'algoritmo di Euclide e i numeri primi fino all'RSA;
    - descrivere grafi e alberi e le loro rappresentazioni;
    - confrontare la crescita delle funzioni con la notazione asintotica.

## Insiemi

### Definizioni e notazione

Un **insieme** è una collezione di oggetti distinti, detti **elementi**, in cui l'ordine non conta. Si scrive *x* ∈ *A* per dire che *x* appartiene ad *A*, e *x* ∉ *A* per il contrario. Un insieme si può descrivere:

- **per elencazione**: *A* = {2, 3, 5, 7};
- **per proprietà**: *A* = {*x* ∈ ℕ | *x* è primo e *x* < 10}.

Alcuni insiemi hanno un simbolo proprio: ℕ (numeri naturali 0, 1, 2, …), ℤ (interi), ℚ (razionali), ℝ (reali). L'**insieme vuoto** ∅ non contiene elementi. *A* è un **sottoinsieme** di *B* (*A* ⊆ *B*) se ogni elemento di *A* sta anche in *B*; due insiemi sono uguali se ciascuno è sottoinsieme dell'altro. La **cardinalità** |*A*| è il numero di elementi.

### Operazioni

Le operazioni fondamentali tra insiemi sono:

| Operazione | Simbolo | Definizione | In Python |
|---|---|---|---|
| Unione | *A* ∪ *B* | elementi in *A* o in *B* | `a.union(b)` |
| Intersezione | *A* ∩ *B* | elementi sia in *A* sia in *B* | `a.intersection(b)` |
| Differenza | *A* ∖ *B* | elementi di *A* che non sono in *B* | `a.difference(b)` |
| Differenza simmetrica | *A* △ *B* | elementi in uno solo dei due | `a.symmetric_difference(b)` |
| Complemento | *A*<sup><i>c</i></sup> | elementi dell'universo *U* che non sono in *A* | `u - a` |
| Prodotto cartesiano | *A* × *B* | coppie ordinate (*a*, *b*) | `itertools.product(a, b)` |

In Python le prime quattro operazioni si scrivono anche con gli operatori `|`, `&`, `-` e `^`.

<figure>
<img src="fig/c03_venn.svg" alt="">
<figcaption>Figura – Diagrammi di Venn delle principali operazioni tra due insiemi. La parte colorata è il risultato.</figcaption>
</figure>

Valgono proprietà analoghe a quelle dell'algebra di Boole vista nel capitolo 1: unione e intersezione sono commutative, associative e distributive l'una rispetto all'altra, e valgono le **leggi di De Morgan**:

<p class="formula">(A ∪ B)<sup><i>c</i></sup> = A<sup><i>c</i></sup> ∩ B<sup><i>c</i></sup>&emsp;&emsp;&emsp;(A ∩ B)<sup><i>c</i></sup> = A<sup><i>c</i></sup> ∪ B<sup><i>c</i></sup></p>

L'**insieme delle parti** 𝒫(*A*) contiene tutti i sottoinsiemi di *A*: se |*A*| = *n*, allora |𝒫(*A*)| = 2<sup><i>n</i></sup>, perché per ogni elemento si sceglie se includerlo o no. Per il **principio di inclusione-esclusione**:

<p class="formula">|A ∪ B| = |A| + |B| − |A ∩ B|</p>

!!! esempio "Esempio"
    In una classe di 28 studenti, 17 programmano in Python, 12 in Java e 6 in entrambi. Quanti non usano nessuno dei due? Gli studenti che usano almeno un linguaggio sono 17 + 12 − 6 = 23, quindi 28 − 23 = 5 non ne usano nessuno.

### Insiemi nei programmi

Gli insiemi sono ovunque nel software. Una tabella di un database relazionale è un insieme di righe; le query `UNION`, `INTERSECT` ed `EXCEPT` di SQL sono esattamente le operazioni appena viste. In Python e Java (`HashSet`) l'appartenenza si verifica in tempo medio costante, molto più velocemente che in una lista.

Quando l'universo è piccolo, un insieme si rappresenta con una **maschera di bit**: il bit *i* vale 1 se l'elemento *i* appartiene all'insieme. Unione, intersezione e complemento diventano allora le operazioni bit a bit OR, AND e NOT, eseguite in un solo ciclo di clock. I permessi Unix (`rwx`) sono un esempio: il valore 6 = 110<sub>2</sub> è l'insieme {lettura, scrittura}.

!!! sicurezza "Collegamento con la sicurezza"
    Il controllo degli accessi è una questione di insiemi. I permessi effettivi di un utente sono l'unione dei permessi dei gruppi a cui appartiene; il principio del *minimo privilegio* chiede che questo insieme sia il più piccolo possibile. Un audit confronta l'insieme dei permessi assegnati con quello dei permessi necessari: la differenza *assegnati ∖ necessari* è l'elenco dei privilegi da revocare.

## Relazioni e funzioni

### Relazioni

Una **relazione** *R* tra *A* e *B* è un sottoinsieme di *A* × *B*: si scrive *a R b* se la coppia (*a*, *b*) appartiene alla relazione. Una relazione su un solo insieme *A* può avere queste proprietà:

- **riflessiva**: *a R a* per ogni *a*;
- **simmetrica**: se *a R b* allora *b R a*;
- **antisimmetrica**: se *a R b* e *b R a* allora *a* = *b*;
- **transitiva**: se *a R b* e *b R c* allora *a R c*.

Una relazione riflessiva, simmetrica e transitiva è una **relazione di equivalenza**: divide l'insieme in **classi di equivalenza** disgiunte. "Avere lo stesso resto nella divisione per 5" è una relazione di equivalenza sugli interi, con cinque classi (resto 0, 1, 2, 3, 4): è la base dell'aritmetica modulare che vedremo più avanti.

Una relazione riflessiva, antisimmetrica e transitiva è un **ordine parziale**. L'inclusione tra insiemi è un ordine parziale: {1} ⊆ {1, 2}, ma {1} e {2} non sono confrontabili. Se ogni coppia è confrontabile l'ordine è **totale**, come ≤ sui numeri. Gli ordini parziali descrivono le dipendenze: l'ordine in cui compilare i moduli di un progetto o avviare i servizi di systemd è un ordine parziale, e trovare una sequenza compatibile si chiama **ordinamento topologico**.

!!! nota "Il modello relazionale"
    Nel 1970 Edgar F. Codd propose di rappresentare i dati come relazioni nel senso matematico: una tabella con *n* colonne è un sottoinsieme del prodotto cartesiano dei loro domini. Da questa idea nascono i database relazionali e il linguaggio SQL, che studieremo nel capitolo 19. Il nome "relazionale" viene proprio da qui, e non dalle "relazioni" tra tabelle.

### Funzioni

Una **funzione** *f* : *A* → *B* è una relazione che associa a ogni elemento del **dominio** *A* esattamente un elemento del **codominio** *B*. Una funzione è:

- **iniettiva** se elementi diversi hanno immagini diverse;
- **suriettiva** se ogni elemento di *B* è immagine di almeno un elemento di *A*;
- **biiettiva** (o biunivoca) se è sia iniettiva sia suriettiva: allora esiste la funzione **inversa** *f*<sup>−1</sup>.

<figure>
<img src="fig/c03_funzioni.svg" alt="">
<figcaption>Figura – Funzioni iniettive, suriettive e biiettive tra insiemi finiti.</figcaption>
</figure>

Tra insiemi finiti una funzione iniettiva può esistere solo se |*A*| ≤ |*B*|, una suriettiva solo se |*A*| ≥ |*B*|. Questa osservazione banale ha conseguenze importanti, come vedremo con il principio dei cassetti.

Le funzioni dell'informatica sono spesso classificate con questi termini:

- la **cifratura** con una chiave fissata deve essere iniettiva, altrimenti due messaggi diversi darebbero lo stesso testo cifrato e non si potrebbe decifrare; di solito è una biiezione sui blocchi (AES su 128 bit è una permutazione dei 2<sup>128</sup> blocchi possibili);
- una **funzione di hash** va da un dominio enorme (tutti i file) a un codominio fisso (ad esempio 2<sup>256</sup> valori): non può essere iniettiva, quindi esistono sicuramente collisioni; la sicurezza sta nel fatto che sia impossibile *trovarle* in pratica;
- la **compressione senza perdita** non può ridurre tutti i file: una funzione iniettiva dalle stringhe di *n* bit a quelle più corte non esiste, perché queste ultime sono di meno.

### Composizione e funzioni particolari

La **composizione** (*g* ∘ *f*)(*x*) = *g*(*f*(*x*)) applica prima *f* e poi *g*: è la pipe della shell e la composizione di funzioni nei linguaggi funzionali. Funzioni che ricorrono spesso in informatica sono:

- **parte intera inferiore e superiore**: ⌊3,7⌋ = 3, ⌈3,2⌉ = 4. Per memorizzare *n* byte in blocchi da 4096 servono ⌈*n* / 4096⌉ blocchi;
- **modulo**: *a* mod *n* è il resto della divisione di *a* per *n*;
- **logaritmo in base 2**: log<sub>2</sub> *n* è il numero di volte che si può dimezzare *n* prima di arrivare a 1, e ⌈log<sub>2</sub> *n*⌉ è il numero di bit necessari per rappresentare *n* valori diversi.

## Logica proposizionale

### Proposizioni e connettivi

Una **proposizione** è un'affermazione che è vera (V) o falsa (F): "7 è primo", "la porta 22 è aperta". Con i **connettivi** si costruiscono proposizioni composte:

| *p* | *q* | ¬*p* | *p* ∧ *q* | *p* ∨ *q* | *p* ⊕ *q* | *p* → *q* | *p* ↔ *q* |
|---|---|---|---|---|---|---|---|
| V | V | F | V | V | F | V | V |
| V | F | F | F | V | V | F | F |
| F | V | V | F | V | V | V | F |
| F | F | V | F | F | F | V | V |

I primi connettivi corrispondono alle porte logiche del capitolo 1 e agli operatori `not`, `and`, `or` dei linguaggi. Il più delicato è l'**implicazione** *p* → *q* ("se *p* allora *q*"): è falsa solo quando *p* è vera e *q* è falsa. In particolare, un'implicazione con premessa falsa è sempre vera: "se 2 + 2 = 5, allora la Luna è di formaggio" è vera. L'implicazione non esprime una relazione di causa, ma solo una garanzia: ogni volta che *p* vale, vale anche *q*.

Dall'implicazione *p* → *q* si ottengono tre varianti:

- **contronominale** ¬*q* → ¬*p*: è **equivalente** all'originale;
- **inversa** *q* → *p* e **contraria** ¬*p* → ¬*q*: non sono equivalenti all'originale.

"Se il server è compromesso, allora i log mostrano accessi anomali" equivale a "se i log non mostrano accessi anomali, allora il server non è compromesso". Non dice invece nulla su un server con accessi anomali nei log, che potrebbero avere altre cause. Confondere un'implicazione con la sua inversa è uno degli errori di ragionamento più comuni, anche nelle indagini.

### Tautologie ed equivalenze

Una formula sempre vera, qualunque sia il valore delle variabili, è una **tautologia** (ad esempio *p* ∨ ¬*p*); una sempre falsa è una **contraddizione**; una vera per almeno un'assegnazione è **soddisfacibile**. Due formule sono **logicamente equivalenti** (≡) se hanno la stessa tabella di verità. Le equivalenze più usate sono:

| Nome | Equivalenza |
|---|---|
| Doppia negazione | ¬¬*p* ≡ *p* |
| De Morgan | ¬(*p* ∧ *q*) ≡ ¬*p* ∨ ¬*q* ; ¬(*p* ∨ *q*) ≡ ¬*p* ∧ ¬*q* |
| Distributive | *p* ∧ (*q* ∨ *r*) ≡ (*p* ∧ *q*) ∨ (*p* ∧ *r*) ; *p* ∨ (*q* ∧ *r*) ≡ (*p* ∨ *q*) ∧ (*p* ∨ *r*) |
| Assorbimento | *p* ∨ (*p* ∧ *q*) ≡ *p* ; *p* ∧ (*p* ∨ *q*) ≡ *p* |
| Implicazione | *p* → *q* ≡ ¬*p* ∨ *q* |
| Contronominale | *p* → *q* ≡ ¬*q* → ¬*p* |
| Bicondizionale | *p* ↔ *q* ≡ (*p* → *q*) ∧ (*q* → *p*) |

Queste regole servono ogni giorno a semplificare le condizioni nel codice. Per esempio:

```python
# prima
if not (utente.attivo and not utente.bloccato):
    nega_accesso()

# dopo De Morgan e doppia negazione: più leggibile
if not utente.attivo or utente.bloccato:
    nega_accesso()
```

### Forme normali e SAT

Ogni formula si può riscrivere in **forma normale congiuntiva** (CNF), cioè come AND di clausole, ciascuna delle quali è un OR di letterali (variabili o loro negazioni), oppure in **forma normale disgiuntiva** (DNF), un OR di AND. I mintermini della tabella di verità, usate nel capitolo 1 per progettare i circuiti, danno direttamente la DNF.

Il problema **SAT** chiede se una formula in CNF è soddisfacibile. È il primo problema dimostrato NP-completo (teorema di Cook–Levin, 1971): non si conosce un algoritmo che lo risolva in tempo polinomiale in tutti i casi. Eppure i moderni **SAT solver** risolvono formule con milioni di variabili e sono usati nella verifica dell'hardware, nella pianificazione e nella sicurezza: l'esecuzione simbolica traduce i percorsi di un programma in formule e chiede a un solver un input che porti, per esempio, a un crash. Ne riparleremo nei capitoli 5 e 31.

### Valutazione in corto circuito

Nei linguaggi di programmazione `and` e `or` (o `&&` e `||`) valutano il secondo operando solo se serve: in `a && b`, se `a` è falso, `b` non viene calcolato. È utile per scrivere controlli sicuri:

```c
if (p != NULL && p->lunghezza > 0) { /* p->lunghezza è letto solo se p è valido */ }
```

Invertire l'ordine delle condizioni (`p->lunghezza > 0 && p != NULL`) produce una formula logicamente equivalente, ma un programma che può andare in crash: in informatica l'ordine di valutazione conta, anche quando la logica dice che ∧ è commutativo.

!!! sicurezza "Collegamento con la sicurezza"
    Le regole di un firewall, le policy di accesso e le query di un SIEM sono formule logiche. Un errore di precedenza tra AND e OR può aprire un varco: la regola "consenti se *rete interna* OR *VPN* AND *utente autenticato*" viene letta come *interna* ∨ (*VPN* ∧ *autenticato*), e quindi consente l'accesso a chiunque sia sulla rete interna, anche senza autenticazione. Le parentesi esplicite e le tabelle di verità sono un ottimo strumento di revisione delle policy.

## Logica dei predicati

### Predicati e quantificatori

La logica proposizionale non sa esprimere frasi come "ogni utente ha una password" o "esiste una porta aperta". Per farlo servono i **predicati**, proposizioni che dipendono da variabili: *Aperta*(*p*) è vera o falsa a seconda della porta *p*. I **quantificatori** dicono per quanti valori il predicato vale:

- **universale** ∀*x* *P*(*x*): *P* vale per ogni *x* del dominio;
- **esistenziale** ∃*x* *P*(*x*): esiste almeno un *x* per cui *P* vale.

Il dominio è essenziale: ∀*x* (*x*² ≥ *x*) è vera sugli interi ma falsa sui reali (per *x* = 0,5). La negazione scambia i quantificatori, ed è la versione "infinita" delle leggi di De Morgan:

<p class="formula">¬∀x P(x) ≡ ∃x ¬P(x)&emsp;&emsp;&emsp;¬∃x P(x) ≡ ∀x ¬P(x)</p>

Negare "tutti i server sono aggiornati" non significa "nessun server è aggiornato", ma "esiste almeno un server non aggiornato". Per smentire un'affermazione universale basta un **controesempio**; per dimostrarla bisogna considerare tutti i casi.

### Quantificatori annidati

L'ordine dei quantificatori conta. Sia *Conosce*(*u*, *p*) "l'utente *u* conosce la password *p*":

- ∀*u* ∃*p* *Conosce*(*u*, *p*): ogni utente conosce almeno una password (magari diversa per ciascuno);
- ∃*p* ∀*u* *Conosce*(*u*, *p*): esiste una password che tutti gli utenti conoscono, cioè una password condivisa: un problema di sicurezza.

### Dalla logica al codice e alle query

I quantificatori su insiemi finiti sono cicli. In Python `all()` e `any()` li esprimono direttamente; in SQL `NOT EXISTS` traduce una negazione di esistenziale:

```python
tutti_con_mfa = all(u.mfa_attiva for u in utenti)                  # ∀u MFA(u)
# ∃u (Admin(u) ∧ ¬MFA(u))
esiste_admin_senza_mfa = any(u.admin and not u.mfa_attiva for u in utenti)
```

```sql
-- gli utenti amministratori che non hanno alcun secondo fattore registrato
SELECT u.nome FROM utenti u
WHERE u.ruolo = 'admin'
  AND NOT EXISTS (SELECT 1 FROM fattori f WHERE f.utente_id = u.id);
```

La logica dei predicati è anche il linguaggio delle **specifiche**: precondizioni, postcondizioni e invarianti di un programma si scrivono come formule. Strumenti di verifica formale controllano che il codice le rispetti in tutti i casi, non solo in quelli provati dai test.

## Dimostrazioni

### Perché dimostrare

Un test mostra che un programma funziona su alcuni input; una dimostrazione garantisce che funziona su tutti. In crittografia questa differenza è cruciale: un algoritmo che "sembra sicuro" dopo qualche prova non dà alcuna garanzia. Saper leggere e scrivere dimostrazioni semplici è quindi una competenza pratica, non solo teorica. I metodi principali sono pochi.

### Dimostrazione diretta

Si parte dalle ipotesi e, con passaggi logici, si arriva alla tesi.

**Teorema.** La somma di due numeri dispari è pari.
**Dimostrazione.** Siano *a* = 2*h* + 1 e *b* = 2*k* + 1. Allora *a* + *b* = 2*h* + 2*k* + 2 = 2(*h* + *k* + 1), che è pari. ∎

### Contronominale e assurdo

Per dimostrare *p* → *q* si può dimostrare la contronominale ¬*q* → ¬*p*, che è equivalente.

**Teorema.** Se *n*² è pari, allora *n* è pari.
**Dimostrazione.** Dimostriamo che se *n* è dispari allora *n*² è dispari. Se *n* = 2*k* + 1, allora *n*² = 4*k*² + 4*k* + 1 = 2(2*k*² + 2*k*) + 1, dispari. ∎

Nella dimostrazione **per assurdo** si suppone che la tesi sia falsa e si arriva a una contraddizione.

**Teorema.** √2 non è razionale.
**Dimostrazione.** Supponiamo √2 = *a*/*b* con la frazione ridotta ai minimi termini. Allora 2*b*² = *a*², quindi *a*² è pari e, per il teorema precedente, *a* = 2*c*. Sostituendo, 2*b*² = 4*c*², cioè *b*² = 2*c*², quindi anche *b* è pari. Ma allora *a* e *b* hanno il fattore comune 2, contro l'ipotesi. ∎

Anche il teorema di Euclide sull'infinità dei numeri primi si dimostra per assurdo: se i primi fossero solo *p*<sub>1</sub>, …, *p*<sub><i>k</i></sub>, il numero *p*<sub>1</sub> · *p*<sub>2</sub> · … · *p*<sub><i>k</i></sub> + 1 non sarebbe divisibile per nessuno di essi (darebbe sempre resto 1), quindi avrebbe un fattore primo nuovo.

### Induzione matematica

L'**induzione** dimostra che una proprietà *P*(*n*) vale per tutti i naturali *n* ≥ *n*<sub>0</sub> in due passi:

1. **caso base**: si dimostra *P*(*n*<sub>0</sub>);
2. **passo induttivo**: si dimostra che, se *P*(*n*) è vera (ipotesi induttiva), allora è vera *P*(*n* + 1).

È come una fila di tessere del domino: la prima cade, e ogni tessera che cade fa cadere la successiva.

**Teorema.** Per ogni *n* ≥ 1: 1 + 2 + … + *n* = *n*(*n* + 1)/2.
**Dimostrazione.** *Caso base*: per *n* = 1 entrambi i membri valgono 1. *Passo induttivo*: supponiamo che la formula valga per *n*. Allora 1 + … + *n* + (*n* + 1) = *n*(*n* + 1)/2 + (*n* + 1) = (*n* + 1)(*n* + 2)/2, che è la formula per *n* + 1. ∎

Nell'**induzione forte** si suppone vera la proprietà per tutti i valori da *n*<sub>0</sub> a *n*, non solo per *n*. Serve, per esempio, a dimostrare che ogni intero *n* ≥ 2 è prodotto di numeri primi: se *n* non è primo, *n* = *a* · *b* con *a*, *b* < *n*, e per ipotesi induttiva sia *a* sia *b* sono prodotti di primi.

L'induzione è il fondamento della **ricorsione**: una funzione ricorsiva è corretta se il caso base è giusto e se, supponendo corrette le chiamate su input più piccoli, la chiamata corrente lo è. È esattamente il ragionamento induttivo, applicato al codice.

### Invarianti di ciclo

Per dimostrare che un ciclo è corretto si usa un **invariante**: una proprietà vera prima del ciclo, mantenuta da ogni iterazione e che, alla fine, implica il risultato voluto.

```python
def massimo(v):
    m = v[0]
    for i in range(1, len(v)):
        # invariante: m è il massimo di v[0..i-1]
        if v[i] > m:
            m = v[i]
    return m          # all'uscita i = len(v): m è il massimo di tutto v
```

All'inizio l'invariante vale (il massimo di un solo elemento è l'elemento stesso); ogni iterazione lo mantiene, perché confronta il nuovo elemento con il massimo dei precedenti; quando il ciclo termina, l'invariante dice proprio che `m` è il massimo del vettore. È una dimostrazione per induzione sul numero di iterazioni. Gli invarianti sono il modo migliore di ragionare su algoritmi come la ricerca binaria, dove gli errori di uno sui limiti sono frequentissimi.

!!! storia "Il bug della ricerca binaria"
    Nel 2006 Joshua Bloch, autore di parte delle librerie di Java, rivelò che la ricerca binaria della libreria standard conteneva un errore rimasto nascosto per circa nove anni: il calcolo `mid = (low + high) / 2` va in overflow quando `low + high` supera il massimo intero, cosa che accade con array di oltre un miliardo di elementi. La stessa riga compariva in molti libri di testo. La correzione è `mid = low + (high - low) / 2`. La dimostrazione "matematica" era corretta sugli interi ideali, ma non sugli interi a 32 bit della macchina.

## Combinatoria

### I due principi fondamentali

Contare bene è la base per stimare il costo di un algoritmo, lo spazio delle chiavi di un cifrario o il tempo necessario a un attacco a forza bruta. Tutto parte da due principi:

- **principio della somma**: se un'operazione si può fare in *m* modi *oppure* in *n* modi, senza sovrapposizioni, ci sono *m* + *n* possibilità;
- **principio del prodotto**: se un'operazione consiste di un passo con *m* possibilità *seguito* da un passo con *n* possibilità, ci sono *m* · *n* possibilità.

Una targa italiana (due lettere, tre cifre, due lettere, su un alfabeto di 22 lettere) ammette 22² · 10³ · 22² = 234.256.000 combinazioni. Un indirizzo IPv4 ha 2<sup>32</sup> ≈ 4,3 miliardi di valori possibili, uno IPv6 2<sup>128</sup>.

### Permutazioni, disposizioni, combinazioni

Da un insieme di *n* elementi distinti:

| Che cosa si conta | Ordine | Ripetizioni | Formula | Esempio (*n* = 10, *k* = 3) |
|---|---|---|---|---|
| Permutazioni | conta | no | *n*! | 10! = 3.628.800 |
| Disposizioni semplici | conta | no | *n*! / (*n* − *k*)! | 10 · 9 · 8 = 720 |
| Disposizioni con ripetizione | conta | sì | *n*<sup><i>k</i></sup> | 10³ = 1000 |
| Combinazioni | non conta | no | *n*! / (*k*! (*n* − *k*)!) | 120 |

Le combinazioni si indicano con il **coefficiente binomiale** C(*n*, *k*), che si legge "*n* su *k*". Il nome viene dal **teorema binomiale**: C(*n*, *k*) è il coefficiente di *a*<sup><i>k</i></sup>*b*<sup><i>n</i>−<i>k</i></sup> nello sviluppo di (*a* + *b*)<sup><i>n</i></sup>. I coefficienti si dispongono nel **triangolo di Tartaglia** (o di Pascal), in cui ogni numero è la somma dei due sopra di esso:

<p class="formula">C(n, k) = C(n − 1, k − 1) + C(n − 1, k)</p>

<figure>
<img src="fig/c03_pascal.svg" alt="">
<figcaption>Figura – Il triangolo di Tartaglia. La riga n contiene i coefficienti C(n, k); la somma della riga è 2<sup><i>n</i></sup>, il numero di sottoinsiemi di un insieme di n elementi.</figcaption>
</figure>

La formula ricorsiva ha un significato combinatorio semplice: per scegliere *k* elementi tra *n*, o si prende un elemento fissato (e se ne scelgono altri *k* − 1 tra i rimanenti) o non lo si prende (e se ne scelgono *k* tra gli *n* − 1 rimanenti). Calcolare i coefficienti con il triangolo, invece che con i fattoriali, evita numeri enormi ed è il primo esempio di **programmazione dinamica** che si incontra (capitolo 4).

### Lo spazio delle password

Una password di lunghezza *L* su un alfabeto di *N* simboli ha *N*<sup><i>L</i></sup> valori possibili. Si misura spesso in bit di **entropia**, log<sub>2</sub>(*N*<sup><i>L</i></sup>) = *L* · log<sub>2</sub> *N*, che ha senso solo se la password è scelta *a caso*. Supponiamo che un attaccante provi 10<sup>10</sup> password al secondo contro un hash veloce rubato (un valore realistico per un gruppo di GPU contro algoritmi come MD5 o NTLM):

| Password | Combinazioni | Entropia | Tempo per provarle tutte |
|---|---|---|---|
| PIN di 4 cifre | 10<sup>4</sup> | 13,3 bit | un microsecondo |
| 8 lettere minuscole | 26<sup>8</sup> ≈ 2,1 · 10<sup>11</sup> | 37,6 bit | 21 secondi |
| 8 caratteri alfanumerici | 62<sup>8</sup> ≈ 2,2 · 10<sup>14</sup> | 47,6 bit | 6 ore |
| 8 caratteri stampabili | 95<sup>8</sup> ≈ 6,6 · 10<sup>15</sup> | 52,6 bit | 7,7 giorni |
| 4 parole Diceware | 7776<sup>4</sup> ≈ 3,7 · 10<sup>15</sup> | 51,7 bit | 4,2 giorni |
| 6 parole Diceware | 7776<sup>6</sup> ≈ 2,2 · 10<sup>23</sup> | 77,5 bit | circa 700.000 anni |
| 12 caratteri stampabili | 95<sup>12</sup> ≈ 5,4 · 10<sup>23</sup> | 78,8 bit | circa 1,7 milioni di anni |

In media l'attaccante trova la password dopo aver provato metà dello spazio. La tabella mostra due lezioni: la **lunghezza** conta più della varietà dei simboli, perché compare all'esponente; e i numeri valgono solo per password casuali. Una password "complessa" come `Estate2024!` cade in pochi secondi, perché gli attacchi a dizionario con regole provano per prime proprio le combinazioni che le persone scelgono davvero.

!!! sicurezza "Collegamento con la sicurezza"
    Dalla stessa formula viene la difesa lato server: le password non si salvano con hash veloci, ma con funzioni deliberatamente lente e costose in memoria (bcrypt, scrypt, Argon2). Se ogni tentativo costa 100 ms invece di 0,1 ns, lo stesso attacco richiede un miliardo di volte più tempo. È combinatoria applicata: non si può ridurre lo spazio da esplorare, ma si può aumentare il costo di ogni passo.

### Il principio dei cassetti

Il **principio dei cassetti** (*pigeonhole principle*) dice che, se si mettono *n* oggetti in *m* < *n* cassetti, almeno un cassetto contiene due oggetti. Più in generale, almeno un cassetto ne contiene ⌈*n* / *m*⌉. Sembra ovvio, ma ha conseguenze notevoli:

- tra 367 persone almeno due compiono gli anni lo stesso giorno;
- una funzione di hash con output di 256 bit ha sicuramente collisioni, perché gli input possibili sono infinitamente di più;
- nessun algoritmo di compressione può accorciare tutti i file (ci sono 2<sup><i>n</i></sup> file di *n* bit, ma solo 2<sup><i>n</i></sup> − 1 file più corti);
- in una tabella hash con *m* posizioni, inserendo *m* + 1 chiavi almeno due finiscono nella stessa posizione.

### Il paradosso del compleanno

Quante persone servono perché la probabilità che due compiano gli anni lo stesso giorno superi il 50%? Non 183, come molti rispondono d'istinto, ma solo **23**. Conviene calcolare la probabilità dell'evento contrario, cioè che tutti i compleanni siano diversi:

<p class="formula">P(tutti diversi) = (365/365) · (364/365) · … · ((365 − n + 1)/365)</p>

Per *n* = 23 questa probabilità vale circa 0,493, quindi la probabilità di almeno una coincidenza è 0,507. Con 50 persone si arriva al 97%, con 70 al 99,9%. Il motivo è che non conta un giorno particolare, ma *qualsiasi* coppia: con 23 persone le coppie sono già C(23, 2) = 253.

<figure>
<img src="fig/c03_compleanno.svg" alt="">
<figcaption>Figura – Probabilità di almeno un compleanno in comune al crescere del numero di persone. La soglia del 50% si supera con 23 persone.</figcaption>
</figure>

In generale, estraendo valori a caso tra *N* possibili, la prima coincidenza si trova dopo circa √(π*N*/2) estrazioni, cioè dell'ordine di √*N*. Per una funzione di hash a *n* bit significa che una collisione si trova con circa 2<sup><i>n</i>/2</sup> tentativi: è l'**attacco del compleanno**. Ecco perché le funzioni di hash moderne hanno almeno 256 bit: la resistenza alle collisioni è di 128 bit, non di 256. Per MD5, con 128 bit, la protezione teorica sarebbe di soli 2<sup>64</sup> tentativi, e attacchi crittanalitici l'hanno ridotta ancora: oggi trovare una collisione MD5 richiede pochi secondi.

## Probabilità discreta

### Spazio campionario ed eventi

Un esperimento casuale ha un insieme di esiti possibili, lo **spazio campionario** Ω; un **evento** è un sottoinsieme di Ω. Se gli esiti sono equiprobabili:

<p class="formula">P(E) = |E| / |Ω|</p>

Lanciando due dadi, Ω ha 36 esiti; l'evento "la somma è 7" ne contiene 6, quindi P = 6/36 = 1/6. La probabilità segue le regole degli insiemi: P(E<sup><i>c</i></sup>) = 1 − P(E) e P(A ∪ B) = P(A) + P(B) − P(A ∩ B).

### Probabilità condizionata e indipendenza

La **probabilità condizionata** di *A* sapendo che è avvenuto *B* è:

<p class="formula">P(A | B) = P(A ∩ B) / P(B)</p>

Due eventi sono **indipendenti** se P(*A* ∩ *B*) = P(*A*) · P(*B*), cioè se sapere che è avvenuto uno non cambia la probabilità dell'altro. L'indipendenza è un'ipotesi da verificare, non da dare per scontata: i guasti di due dischi dello stesso lotto, nello stesso server, non sono indipendenti, e lo stesso vale per le password di uno stesso utente su siti diversi.

### Il teorema di Bayes

Il **teorema di Bayes** permette di invertire una probabilità condizionata:

<p class="formula">P(A | B) = P(B | A) · P(A) / P(B)</p>

Il suo uso più istruttivo in sicurezza riguarda i sistemi di rilevamento. Un IDS segnala il 99% degli attacchi reali (tasso di veri positivi) e dà un falso allarme sull'1% del traffico legittimo. Sembra ottimo. Ma supponiamo che solo una connessione su mille sia davvero un attacco. Se scatta un allarme, qual è la probabilità che si tratti di un attacco?

<figure>
<img src="fig/c03_bayes.svg" alt="">
<figcaption>Figura – L'albero delle probabilità per un IDS su un milione di connessioni: la grande maggioranza degli allarmi è falsa, perché gli attacchi sono rari.</figcaption>
</figure>

Su un milione di connessioni, 1000 sono attacchi e ne vengono segnalati 990; delle 999.000 legittime, l'1% (9990) genera un falso allarme. Gli allarmi sono in tutto 10.980, e solo 990 sono veri:

<p class="formula">P(attacco | allarme) = 990 / 10.980 ≈ 9%</p>

Più di nove allarmi su dieci sono falsi. È la **fallacia della frequenza di base** (*base rate fallacy*): quando l'evento cercato è raro, anche un rilevatore molto accurato produce soprattutto falsi positivi. Per un SOC questo si traduce in *alert fatigue*: gli analisti, sommersi da falsi allarmi, rischiano di ignorare quello vero. Le contromisure sono ridurre drasticamente il tasso di falsi positivi, correlare più segnali indipendenti e assegnare priorità in base al contesto (capitolo 33).

### Variabili aleatorie e valore atteso

Una **variabile aleatoria** associa un numero a ogni esito. Il suo **valore atteso** è la media dei valori pesata con le probabilità:

<p class="formula">E[X] = Σ x · P(X = x)</p>

Il valore atteso è **lineare**: E[*X* + *Y*] = E[*X*] + E[*Y*], anche se *X* e *Y* non sono indipendenti. Questa proprietà semplifica molti calcoli. Per esempio, se un attaccante prova in ordine casuale le *N* chiavi possibili, il numero atteso di tentativi è (*N* + 1)/2. E nel paradosso del compleanno il numero atteso di coppie con lo stesso compleanno tra *n* persone è semplicemente C(*n*, 2)/365, che per 23 persone vale circa 0,69.

Il valore atteso è anche lo strumento per analizzare gli **algoritmi randomizzati** (come il quicksort con pivot casuale) e il **rischio** nella gestione della sicurezza: la perdita attesa annua è la probabilità di un incidente per il suo impatto economico, come vedremo nel capitolo 26.

## Teoria dei numeri

### Divisibilità e massimo comun divisore

Un intero *a* **divide** *b* (*a* | *b*) se *b* = *a* · *k* per qualche intero *k*. Per ogni *a* e *n* > 0 esistono e sono unici il **quoziente** *q* e il **resto** *r* tali che:

<p class="formula">a = q · n + r,&emsp;&emsp;&emsp;0 ≤ r &lt; n</p>

Il **massimo comun divisore** MCD(*a*, *b*) è il più grande intero che divide entrambi; se vale 1 i numeri sono **coprimi**. L'**algoritmo di Euclide**, di oltre duemila anni fa, lo calcola senza scomporre i numeri in fattori, grazie alla proprietà MCD(*a*, *b*) = MCD(*b*, *a* mod *b*):

| *a* | *b* | *a* mod *b* |
|---|---|---|
| 252 | 198 | 54 |
| 198 | 54 | 36 |
| 54 | 36 | 18 |
| 36 | 18 | 0 |

Quando il resto è zero, l'ultimo divisore è il MCD: MCD(252, 198) = 18. L'algoritmo è velocissimo: il numero di passi cresce come il logaritmo dei numeri, quindi funziona anche con interi di migliaia di bit.

### L'identità di Bézout e l'algoritmo esteso

Per ogni *a* e *b* esistono interi *x* e *y* tali che:

<p class="formula">a · x + b · y = MCD(a, b)</p>

L'**algoritmo di Euclide esteso** trova *x* e *y* ripercorrendo all'indietro le divisioni. Serve soprattutto a calcolare gli **inversi modulari**, come vedremo tra poco.

### Aritmetica modulare

Due interi sono **congruenti modulo *n*** (*a* ≡ *b* mod *n*) se hanno lo stesso resto nella divisione per *n*, cioè se *n* divide *a* − *b*. È l'aritmetica dell'orologio: 9 + 5 ≡ 2 (mod 12).

<figure>
<img src="fig/c03_orologio.svg" alt="">
<figcaption>Figura – L'aritmetica modulo 12 come un orologio: dopo 11 si torna a 0. A destra la tabella della moltiplicazione modulo 7, in cui ogni numero diverso da 0 ha un inverso.</figcaption>
</figure>

Somma, sottrazione e moltiplicazione sono compatibili con la congruenza: si può ridurre modulo *n* in qualsiasi momento del calcolo, e i numeri restano piccoli. L'aritmetica modulare è ovunque in informatica:

- gli interi senza segno a 32 bit sono l'aritmetica modulo 2<sup>32</sup>: l'overflow è una riduzione modulare;
- le tabelle hash calcolano la posizione come *h*(*k*) mod *m*;
- i controlli di parità, i codici IBAN e i codici fiscali usano somme modulo un numero fissato;
- tutta la crittografia a chiave pubblica classica (RSA, Diffie–Hellman) lavora modulo numeri enormi.

### Inversi e divisione modulare

L'**inverso** di *a* modulo *n* è un numero *a*<sup>−1</sup> tale che *a* · *a*<sup>−1</sup> ≡ 1 (mod *n*). Esiste se e solo se MCD(*a*, *n*) = 1, e si trova con l'algoritmo esteso: se *a* · *x* + *n* · *y* = 1, allora *a* · *x* ≡ 1 (mod *n*).

!!! esempio "L'inverso di 17 modulo 3120"
    Le divisioni sono 3120 = 183 · 17 + 9, poi 17 = 1 · 9 + 8, poi 9 = 1 · 8 + 1. Risalendo:

    1 = 9 − 8 = 9 − (17 − 9) = 2 · 9 − 17 = 2 · (3120 − 183 · 17) − 17 = 2 · 3120 − 367 · 17.

    Quindi 17 · (−367) ≡ 1 (mod 3120), e l'inverso è −367 + 3120 = **2753**. Verifica: 17 · 2753 = 46.801 = 15 · 3120 + 1.

Se *n* è primo, ogni numero non nullo ha un inverso: gli interi modulo un primo *p* formano un **campo**, in cui si può sommare, sottrarre, moltiplicare e dividere. Su questa struttura si basano Diffie–Hellman, le firme DSA e le curve ellittiche.

### Esponenziazione modulare veloce

Calcolare *a*<sup><i>e</i></sup> mod *n* moltiplicando *a* per se stesso *e* volte è impossibile quando *e* ha centinaia di cifre. L'algoritmo **square-and-multiply** usa la rappresentazione binaria dell'esponente e richiede circa 2 log<sub>2</sub> *e* moltiplicazioni. Per 3<sup>13</sup> mod 7, con 13 = 1101<sub>2</sub>:

- 3¹ ≡ 3, 3² ≡ 9 ≡ 2, 3<sup>4</sup> ≡ 2² = 4, 3<sup>8</sup> ≡ 4² = 16 ≡ 2 (mod 7);
- 3<sup>13</sup> = 3<sup>8</sup> · 3<sup>4</sup> · 3¹ ≡ 2 · 4 · 3 = 24 ≡ **3** (mod 7).

In Python la funzione predefinita `pow(a, e, n)` usa questo algoritmo, e `pow(a, -1, n)` calcola l'inverso modulare.

!!! sicurezza "Collegamento con la sicurezza"
    Un'implementazione ingenua di square-and-multiply esegue una moltiplicazione in più per ogni bit 1 dell'esponente segreto. Misurando il tempo o il consumo di corrente di un dispositivo, un attaccante può ricostruire i bit della chiave privata: è un **attacco a canale laterale** (Kocher, 1996). Le librerie crittografiche usano versioni a tempo costante, che eseguono le stesse operazioni qualunque sia il valore dei bit.

### Numeri primi

Un intero *p* > 1 è **primo** se i suoi unici divisori positivi sono 1 e *p*. Il **teorema fondamentale dell'aritmetica** afferma che ogni intero maggiore di 1 si scrive in modo unico come prodotto di primi. I primi sono infiniti (Euclide) e, per il **teorema dei numeri primi**, quelli minori di *N* sono circa *N* / ln *N*: tra i numeri di 1024 bit, circa uno su 710 è primo. Trovarne uno a caso è quindi facile.

Per elencare i primi fino a *N* si usa il **crivello di Eratostene**: si scrivono i numeri da 2 a *N*, si cancellano i multipli di 2, poi quelli del primo numero non cancellato (3), e così via fino a √*N*. Per verificare se un singolo numero enorme è primo si usano invece test probabilistici come **Miller–Rabin**, che in pochi millisecondi danno una risposta sbagliata con probabilità trascurabile.

L'asimmetria su cui poggia RSA è questa: **moltiplicare** due primi di 1024 bit è immediato, mentre **fattorizzare** il prodotto con i migliori algoritmi noti richiederebbe un tempo enorme. Il record pubblico di fattorizzazione di una chiave RSA è di 829 bit (RSA-250, nel 2020), ottenuto con migliaia di anni-core di calcolo.

### Fermat, Eulero e RSA

Il **piccolo teorema di Fermat** afferma che, se *p* è primo e *a* non è multiplo di *p*:

<p class="formula">a<sup>p−1</sup> ≡ 1 (mod p)</p>

Per esempio 3<sup>6</sup> = 729 = 104 · 7 + 1 ≡ 1 (mod 7). Eulero generalizzò il risultato: la **funzione φ di Eulero** φ(*n*) conta gli interi tra 1 e *n* coprimi con *n*, e per ogni *a* coprimo con *n* vale *a*^φ(*n*) ≡ 1 (mod *n*). Se *n* = *p* · *q* con *p* e *q* primi distinti, φ(*n*) = (*p* − 1)(*q* − 1).

Da qui nasce **RSA** (Rivest, Shamir, Adleman, 1977):

1. si scelgono due primi grandi *p* e *q* e si calcola *n* = *p* · *q* e φ(*n*) = (*p* − 1)(*q* − 1);
2. si sceglie un esponente pubblico *e* coprimo con φ(*n*) (in pratica quasi sempre 65537);
3. si calcola l'esponente privato *d* = *e*<sup>−1</sup> mod φ(*n*);
4. la chiave pubblica è (*n*, *e*), quella privata è *d*;
5. si cifra con *c* = *m*<sup><i>e</i></sup> mod *n* e si decifra con *m* = *c*<sup><i>d</i></sup> mod *n*.

La decifratura funziona perché *e* · *d* = 1 + *k* · φ(*n*), quindi *c*<sup><i>d</i></sup> = *m*^(*ed*) = *m* · (*m*^φ(*n*))<sup><i>k</i></sup> ≡ *m* (mod *n*).

!!! esempio "RSA con numeri piccoli"
    Con *p* = 61 e *q* = 53: *n* = 3233 e φ(*n*) = 60 · 52 = 3120. Scegliamo *e* = 17, coprimo con 3120; l'inverso calcolato sopra dà *d* = 2753.

    Cifriamo il messaggio *m* = 65: *c* = 65<sup>17</sup> mod 3233 = **2790**. Decifriamo: 2790<sup>2753</sup> mod 3233 = **65**.

    Chi conosce solo (3233, 17) dovrebbe fattorizzare 3233 per trovare φ(*n*) e quindi *d*: con questi numeri è immediato, con primi di 1024 bit no.

!!! attenzione "Attenzione"
    Questo è "RSA da manuale" (*textbook RSA*) e non va mai usato così. È deterministico (lo stesso messaggio dà sempre lo stesso cifrato), è malleabile (moltiplicando i cifrati si moltiplicano i messaggi) e con messaggi piccoli è attaccabile direttamente. Le implementazioni reali usano chiavi di almeno 2048 bit e schemi di padding come OAEP per la cifratura e PSS per la firma, sempre tramite librerie collaudate. Ne parleremo a fondo nel capitolo 27.

## Grafi e alberi

### Definizioni

Un **grafo** *G* = (*V*, *E*) è formato da un insieme di **vertici** (o nodi) *V* e da un insieme di **archi** *E* che collegano coppie di vertici. Il grafo è **orientato** se gli archi hanno un verso, **pesato** se agli archi è associato un numero (una distanza, un costo, una larghezza di banda). Il **grado** di un vertice è il numero di archi che lo toccano; in un grafo non orientato la somma dei gradi è il doppio del numero di archi, perché ogni arco viene contato due volte.

La teoria dei grafi nasce nel 1736 con il problema dei **ponti di Königsberg**: è possibile fare una passeggiata attraverso la città che passi una e una sola volta su ciascuno dei sette ponti? Eulero dimostrò di no, astraendo la città in un grafo: un tale percorso esiste solo se il numero di vertici di grado dispari è 0 o 2, mentre a Königsberg erano tutti e quattro dispari.

<figure>
<img src="fig/c03_konigsberg.svg" alt="">
<figcaption>Figura – I sette ponti di Königsberg e il grafo con cui Eulero li rappresentò: quattro zone di terra (vertici) e sette ponti (archi).</figcaption>
</figure>

### Cammini, cicli e connessione

Un **cammino** è una sequenza di vertici collegati da archi; un **ciclo** è un cammino che torna al punto di partenza. Un grafo è **connesso** se esiste un cammino tra ogni coppia di vertici. Molti problemi informatici sono problemi di cammini:

- il **cammino minimo** tra due nodi (Dijkstra) è ciò che calcolano i protocolli di routing come OSPF (capitolo 7);
- un **ciclo** in un grafo orientato di dipendenze impedisce l'ordinamento topologico; nel grafo di attesa dei processi indica un deadlock (capitolo 2);
- la **raggiungibilità** risponde a domande come "da questo PC compromesso, quali server può raggiungere un attaccante?".

### Rappresentazioni

Un grafo si memorizza in due modi principali:

- **matrice di adiacenza**: una matrice |*V*| × |*V*| in cui la cella (*i*, *j*) vale 1 se esiste l'arco da *i* a *j*. Verificare un arco costa O(1), ma la memoria è O(|*V*|²) anche se gli archi sono pochi;
- **liste di adiacenza**: per ogni vertice, l'elenco dei vicini. La memoria è O(|*V*| + |*E*|), ideale per i grafi sparsi come le reti sociali o Internet.

<figure>
<img src="fig/c03_grafo.svg" alt="">
<figcaption>Figura – Lo stesso grafo orientato rappresentato con una matrice di adiacenza e con liste di adiacenza.</figcaption>
</figure>

### Alberi

Un **albero** è un grafo connesso e senza cicli. Ha sempre esattamente |*V*| − 1 archi, e tra due nodi esiste un solo cammino. Scegliendo un nodo come **radice** si ottiene un albero radicato, con le nozioni di padre, figli, foglie e profondità. Gli alberi sono ovunque: il file system, il DOM di una pagina web, l'albero sintattico prodotto da un compilatore, la gerarchia dei domini DNS, l'albero dei processi, le catene di certificati.

Un **albero binario** ha al più due figli per nodo; se è completo e ha altezza *h*, contiene fino a 2<sup><i>h</i>+1</sup> − 1 nodi, quindi un albero con *n* nodi ben bilanciato ha altezza circa log<sub>2</sub> *n*. È per questo che gli alberi di ricerca bilanciati e gli heap garantiscono operazioni in tempo logaritmico (capitolo 4). Un **albero di Merkle** usa gli hash per riassumere in un solo valore, la radice, un insieme enorme di dati: è la struttura che rende verificabili Git, i blockchain e i log di Certificate Transparency.

!!! sicurezza "Collegamento con la sicurezza"
    Strumenti come BloodHound rappresentano un dominio Active Directory come un grafo: i nodi sono utenti, gruppi e computer, gli archi relazioni come "è membro di", "è amministratore di", "ha una sessione su". Il cammino più breve da un utente qualsiasi al gruppo *Domain Admins* è il percorso di attacco che un red team proverà a seguire, e che il blue team deve interrompere rimuovendo gli archi superflui. È la teoria dei grafi applicata alla difesa (capitolo 35).

## Successioni, sommatorie e ricorrenze

### Sommatorie notevoli

Nell'analisi degli algoritmi compaiono spesso alcune somme:

| Somma | Valore | Dove compare |
|---|---|---|
| 1 + 2 + … + *n* | *n*(*n* + 1)/2 | due cicli annidati con il secondo che dipende dal primo |
| 1 + 2 + 4 + … + 2<sup><i>k</i></sup> | 2<sup><i>k</i>+1</sup> − 1 | nodi di un albero binario completo |
| 1 + *r* + *r*² + … + *r*<sup><i>k</i></sup> | (*r*<sup><i>k</i>+1</sup> − 1)/(*r* − 1) | serie geometrica, per *r* ≠ 1 |
| 1 + 1/2 + 1/3 + … + 1/*n* | circa ln *n* | serie armonica, nel quicksort medio |

La seconda riga spiega un fatto utile: in un array dinamico che raddoppia la capacità quando è pieno, il costo totale delle copie per inserire *n* elementi è al più 1 + 2 + 4 + … < 2*n*, cioè in media costante per ogni inserimento.

### Logaritmi

Il logaritmo è l'inverso dell'esponenziale: log<sub>2</sub> 1024 = 10 perché 2<sup>10</sup> = 1024. Le proprietà da ricordare sono log(*xy*) = log *x* + log *y*, log(*x*<sup><i>k</i></sup>) = *k* log *x* e il cambio di base: il logaritmo in base *a* di *x* è uguale a log *x* / log *a*, calcolati in qualsiasi altra base. Quest'ultima mostra che logaritmi in basi diverse differiscono solo per una costante, motivo per cui nella notazione O la base si omette.

Il logaritmo cresce lentissimamente: log<sub>2</sub> di un milione è circa 20, log<sub>2</sub> di un miliardo circa 30. Un algoritmo che dimezza il problema a ogni passo, come la ricerca binaria, trova un elemento tra un miliardo in una trentina di confronti.

### Ricorrenze

Il tempo di un algoritmo ricorsivo si descrive con una **ricorrenza**, che esprime *T*(*n*) in funzione del tempo su input più piccoli. Alcuni esempi tipici:

| Ricorrenza | Algoritmo | Soluzione |
|---|---|---|
| *T*(*n*) = *T*(*n*/2) + 1 | ricerca binaria | O(log *n*) |
| *T*(*n*) = *T*(*n* − 1) + 1 | scansione ricorsiva di una lista | O(*n*) |
| *T*(*n*) = 2*T*(*n*/2) + *n* | merge sort | O(*n* log *n*) |
| *T*(*n*) = *T*(*n* − 1) + *T*(*n* − 2) + 1 | Fibonacci ricorsivo ingenuo | O(φ<sup><i>n</i></sup>), φ ≈ 1,618 |

Per il merge sort si può ragionare con l'**albero di ricorsione**: a ogni livello il lavoro totale è *n* (si fondono sottoliste che in tutto contengono *n* elementi) e i livelli sono log<sub>2</sub> *n*, quindi il totale è *n* log<sub>2</sub> *n*. Il **teorema dell'esperto** (*master theorem*) dà direttamente la soluzione delle ricorrenze della forma *T*(*n*) = *a* *T*(*n*/*b*) + *f*(*n*), che descrivono gli algoritmi *divide et impera*.

La successione di **Fibonacci** (0, 1, 1, 2, 3, 5, 8, 13, …, con *F*<sub><i>n</i></sub> = *F*<sub><i>n</i>−1</sub> + *F*<sub><i>n</i>−2</sub>) mostra quanto conti l'algoritmo: la versione ricorsiva diretta ricalcola gli stessi valori un numero esponenziale di volte e impiega secondi già per *n* = 35, mentre la versione iterativa calcola *F*<sub>90</sub> in un istante.

## Notazione asintotica

### Definizioni

Per confrontare algoritmi indipendentemente dalla macchina, si studia come cresce il tempo di esecuzione al crescere della dimensione *n* dell'input, trascurando le costanti. Le definizioni formali sono:

- *f*(*n*) = **O**(*g*(*n*)) se esistono costanti *c* > 0 e *n*<sub>0</sub> tali che *f*(*n*) ≤ *c* · *g*(*n*) per ogni *n* ≥ *n*<sub>0</sub> (limite superiore);
- *f*(*n*) = **Ω**(*g*(*n*)) se *f*(*n*) ≥ *c* · *g*(*n*) da un certo punto in poi (limite inferiore);
- *f*(*n*) = **Θ**(*g*(*n*)) se valgono entrambe: *f* e *g* crescono allo stesso modo.

Per esempio 3*n*² + 10*n* + 5 = Θ(*n*²): basta prendere *c* = 4 e *n*<sub>0</sub> = 11 per il limite superiore. Nella pratica si dice "l'algoritmo è O(*n* log *n*)" intendendo quasi sempre il limite stretto Θ nel caso peggiore.

### Le classi di crescita

<figure>
<img src="fig/c03_crescita.svg" alt="">
<figcaption>Figura – Crescita delle principali funzioni (scala logaritmica sull'asse verticale). Le differenze tra le classi superano presto qualsiasi differenza di velocità tra computer.</figcaption>
</figure>

| *n* | log<sub>2</sub> *n* | *n* log<sub>2</sub> *n* | *n*² | 2<sup><i>n</i></sup> |
|---|---|---|---|---|
| 10 | 3,3 | 33 | 100 | 1024 |
| 100 | 6,6 | 664 | 10<sup>4</sup> | circa 1,3 · 10<sup>30</sup> |
| 1000 | 10 | circa 10<sup>4</sup> | 10<sup>6</sup> | circa 10<sup>301</sup> |
| 10<sup>6</sup> | 19,9 | circa 2 · 10<sup>7</sup> | 10<sup>12</sup> | — |

Con un miliardo di operazioni al secondo, un algoritmo O(*n* log *n*) ordina un milione di elementi in circa 20 millisecondi, uno O(*n*²) impiega circa 17 minuti. Un algoritmo O(2<sup><i>n</i></sup>) con *n* = 100 non terminerebbe prima della fine dell'universo. Comprare un computer dieci volte più veloce non cambia questi ordini di grandezza; scegliere un algoritmo migliore sì.

!!! sicurezza "Collegamento con la sicurezza"
    La crittografia sfrutta proprio le classi di crescita: le operazioni legittime (cifrare, firmare, verificare) devono essere polinomiali, mentre l'attacco migliore noto deve essere esponenziale nella lunghezza della chiave. Aggiungere un bit a una chiave simmetrica raddoppia il lavoro dell'attaccante e cambia di pochissimo quello dell'utente. Al contrario, gli attacchi di tipo *algorithmic complexity* (come l'*hash flooding*) mandano a un servizio input scelti apposta per far scattare il caso peggiore, per esempio chiavi che collidono tutte nella stessa posizione di una tabella hash, trasformando operazioni O(1) in O(*n*) e il servizio in un bersaglio per il denial of service.

## !Riepilogo

- Insiemi, relazioni e funzioni sono il vocabolario di base: le tabelle dei database sono relazioni, le maschere di bit sono insiemi, le funzioni di hash non possono essere iniettive.
- La logica proposizionale descrive le condizioni dei programmi e le policy; le leggi di De Morgan e la contronominale servono a semplificarle e a ragionare correttamente.
- I quantificatori ∀ ed ∃ esprimono specifiche e query; la negazione li scambia.
- Le dimostrazioni dirette, per contronominale, per assurdo e per induzione garantiscono proprietà su tutti gli input; gli invarianti di ciclo applicano l'induzione al codice.
- Il principio del prodotto, permutazioni e combinazioni misurano gli spazi di ricerca: la lunghezza di una password conta più della varietà dei simboli.
- Il paradosso del compleanno mostra che le collisioni compaiono dopo circa √N tentativi: un hash di n bit offre n/2 bit di resistenza alle collisioni.
- Con il teorema di Bayes si scopre che, se gli attacchi sono rari, anche un rilevatore accurato produce soprattutto falsi allarmi.
- Aritmetica modulare, algoritmo di Euclide, inversi, esponenziazione veloce e teorema di Eulero sono gli ingredienti di RSA.
- Grafi e alberi modellano reti, dipendenze, file system e percorsi di attacco.
- Sommatorie, ricorrenze e notazione asintotica permettono di confrontare gli algoritmi indipendentemente dalla macchina.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Con <i>A</i> = {1, 2, 3, 4, 5} e <i>B</i> = {4, 5, 6, 7} calcola <i>A</i> ∪ <i>B</i>, <i>A</i> ∩ <i>B</i>, <i>A</i> ∖ <i>B</i>, <i>A</i> △ <i>B</i> e il numero di elementi di 𝒫(<i>A</i> ∩ <i>B</i>).</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> La relazione "<i>a</i> divide <i>b</i>" sull'insieme {1, 2, 3, 4, 5, 6} è riflessiva? Simmetrica? Antisimmetrica? Transitiva? Che tipo di relazione è?</p>
<p class="esercizio"><span class="liv">◆</span> <b>3.</b> Dimostra con una tabella di verità che ((<i>p</i> → <i>q</i>) ∧ <i>p</i>) → <i>q</i> è una tautologia, e che <i>p</i> → <i>q</i> non è equivalente a <i>q</i> → <i>p</i>.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Semplifica la condizione <code>not (a and not b) or (a and b)</code> e scrivi la negazione di "ogni server ha almeno una patch non installata".</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Dimostra per induzione che 1 + 3 + 5 + … + (2<i>n</i> − 1) = <i>n</i>² per ogni <i>n</i> ≥ 1.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Dimostra per induzione che 2<sup><i>n</i></sup> &gt; <i>n</i>² per ogni <i>n</i> ≥ 5.</p>
<p class="esercizio"><span class="liv">◆</span> <b>7.</b> Quanti PIN di 4 cifre hanno tutte le cifre diverse? Che percentuale dei PIN possibili rappresentano?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Una password è formata da 10 caratteri scelti a caso tra 62 simboli. Quanti bit di entropia ha? Quanto tempo serve, nel caso peggiore, per provarle tutte a 10<sup>10</sup> tentativi al secondo?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Un antivirus riconosce il 95% dei file malevoli e segnala per errore il 2% dei file puliti. Un file su 200 è malevolo. Se un file viene segnalato, qual è la probabilità che sia davvero malevolo?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Calcola MCD(1071, 462) con l'algoritmo di Euclide e trova <i>x</i> e <i>y</i> tali che 1071<i>x</i> + 462<i>y</i> = MCD.</p>
<p class="esercizio"><span class="liv">◆</span> <b>11.</b> Calcola l'inverso di 7 modulo 40.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Calcola 5<sup>117</sup> mod 19 usando il piccolo teorema di Fermat e l'esponenziazione veloce.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>13.</b> Con <i>p</i> = 11, <i>q</i> = 17 ed <i>e</i> = 7, calcola <i>n</i>, φ(<i>n</i>) e <i>d</i>; poi cifra il messaggio <i>m</i> = 88 e verifica la decifratura.</p>
<p class="esercizio"><span class="liv">◆</span> <b>14.</b> Quanti archi ha un grafo completo con <i>n</i> vertici? E un albero con 15 nodi? Un grafo con gradi 2, 2, 3, 3, 4 ammette un cammino che percorra ogni arco una sola volta?</p>
<p class="esercizio"><span class="liv">◆</span> <b>15.</b> Ordina per crescita: <i>n</i>!, 2<sup><i>n</i></sup>, <i>n</i>³, <i>n</i> log <i>n</i>, √<i>n</i>, log <i>n</i>, 100, <i>n</i>².</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>16.</b> Un sistema usa identificatori di sessione casuali di 64 bit. Dopo quanti identificatori generati ci si aspetta la prima collisione? Il valore è sufficiente?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>17.</b> Un servizio protegge l'accesso con un codice di verifica di 6 cifre, valido per un solo tentativo di accesso e bloccato dopo 5 errori. Qual è la probabilità che un attaccante che prova codici a caso entri al primo tentativo ed entro i 5 tentativi? Che cosa cambierebbe senza il blocco, se potesse provare mille codici al secondo?</p>

## !Laboratorio di programmazione

### Tabelle di verità ed equivalenze

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆</span> Scrivi un programma che stampi la tabella di verità di una formula e verifichi se due formule sono equivalenti.</p>

```python
from itertools import product

def tabella(formula, variabili):
    """Stampa la tabella di verità e restituisce la lista dei risultati."""
    print(" ".join(variabili), "| risultato")
    risultati = []
    for valori in product([True, False], repeat=len(variabili)):
        r = formula(*valori)
        risultati.append(r)
        print(" ".join("V" if v else "F" for v in valori), "|", "V" if r else "F")
    return risultati

def equivalenti(f, g, n):
    return all(f(*v) == g(*v) for v in product([True, False], repeat=n))

implica = lambda p, q: (not p) or q

# modus ponens: ((p → q) ∧ p) → q è una tautologia?
print(all(tabella(lambda p, q: implica(implica(p, q) and p, q), ["p", "q"])))   # True
# True
print(equivalenti(lambda p, q: not (p and q), lambda p, q: (not p) or (not q), 2))
# False
print(equivalenti(lambda p, q: implica(p, q), lambda p, q: implica(q, p), 2))
# True
print(equivalenti(lambda p, q: implica(p, q), lambda p, q: implica(not q, not p), 2))
```

Con *n* variabili le righe sono 2<sup><i>n</i></sup>: il metodo funziona per formule piccole, ma per centinaia di variabili serve un SAT solver. Come estensione, prova la libreria `pysat` o il solver Z3 di Microsoft.

### Il paradosso del compleanno

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Confronta la probabilità esatta con una simulazione e trova una collisione su un hash troncato.</p>

```python
import hashlib, random

def esatta(n, giorni=365):
    p = 1.0
    for i in range(n):
        p *= (giorni - i) / giorni
    return 1 - p

def simulata(n, prove=100_000, giorni=365):
    successi = 0
    for _ in range(prove):
        visti = set()
        for _ in range(n):
            g = random.randrange(giorni)
            if g in visti:
                successi += 1
                break
            visti.add(g)
    return successi / prove

for n in (10, 23, 30, 50):
    print(f"n = {n:2d}   esatta = {esatta(n):.3f}   simulata = {simulata(n):.3f}")

# prima collisione su un "hash" troncato a 24 bit: attesa dopo circa 2^12 tentativi
visti, i = {}, 0
while True:
    h = hashlib.sha256(str(i).encode()).digest()[:3]
    if h in visti:
        print(f"collisione tra {visti[h]} e {i} dopo {i + 1} tentativi")
        break
    visti[h] = i
    i += 1
```

In una prova la collisione è arrivata dopo 8865 tentativi: lo stesso ordine di grandezza di √(π · 2<sup>24</sup> / 2) ≈ 5134. Ripeti con 32 e 40 bit e verifica che il numero di tentativi cresce di circa 16 volte ogni 8 bit.

### Il crivello di Eratostene

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆</span> Conta i numeri primi fino a <i>N</i>.</p>

```c
#include <stdbool.h>
#include <stdio.h>
#include <stdlib.h>

int main(int argc, char **argv) {
    long n = argc > 1 ? atol(argv[1]) : 1000000;
    bool *composto = calloc(n + 1, sizeof(bool));       /* tutto false all'inizio */
    if (!composto) { perror("calloc"); return 1; }
    long conta = 0;
    for (long i = 2; i <= n; i++) {
        if (composto[i]) continue;
        conta++;                                         /* i è primo */
        /* i multipli minori sono già cancellati */
        for (long j = i * i; j <= n; j += i)
            composto[j] = true;
    }
    printf("primi fino a %ld: %ld\n", n, conta);
    free(composto);
    return 0;
}
```

Il programma trova 78.498 primi fino a un milione e 5.761.455 fino a cento milioni, in meno di un secondo. Confronta il risultato con la stima *N* / ln *N* e prova a dimezzare la memoria memorizzando solo i numeri dispari.

### Euclide esteso e inverso modulare

<p class="esercizio"><span class="lang">Java</span><span class="liv">◆◆</span> Implementa l'algoritmo di Euclide esteso in forma iterativa e confrontalo con <code>BigInteger.modInverse</code>.</p>

```java
import java.math.BigInteger;

public class Euclide {
    /** Restituisce {g, x, y} con a*x + b*y = g = MCD(a, b). */
    static long[] esteso(long a, long b) {
        long x0 = 1, y0 = 0, x1 = 0, y1 = 1;
        while (b != 0) {
            long q = a / b;
            long r = a - q * b;  a = b;  b = r;
            long t = x0 - q * x1; x0 = x1; x1 = t;
            t = y0 - q * y1;      y0 = y1; y1 = t;
        }
        return new long[] { a, x0, y0 };
    }

    static long inverso(long a, long n) {
        long[] r = esteso(a, n);
        if (r[0] != 1)
            throw new ArithmeticException(a + " non è invertibile modulo " + n);
        return Math.floorMod(r[1], n);
    }

    public static void main(String[] args) {
        long[] r = esteso(252, 198);
        // 18 = 252*4 + 198*(-5)
        System.out.printf("MCD = %d = 252*(%d) + 198*(%d)%n", r[0], r[1], r[2]);
        // 2753
        System.out.println("17^-1 mod 3120 = " + inverso(17, 3120));
        BigInteger e = BigInteger.valueOf(17), phi = BigInteger.valueOf(3120);
        System.out.println("BigInteger:      " + e.modInverse(phi));
        try {
            inverso(6, 9);
        } catch (ArithmeticException ex) {
            System.out.println(ex.getMessage());
        }
    }
}
```

`Math.floorMod` restituisce sempre un risultato tra 0 e *n* − 1, mentre l'operatore `%` di Java con un numero negativo darebbe un resto negativo: un errore frequente quando si porta la matematica nel codice.

### Esponenziazione modulare con BigInt

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆◆</span> Implementa square-and-multiply con il tipo <code>BigInt</code>.</p>

```javascript
function modPow(base, esp, mod) {
  let risultato = 1n;
  base %= mod;
  while (esp > 0n) {
    if (esp & 1n) risultato = (risultato * base) % mod;   // bit a 1: moltiplica
    base = (base * base) % mod;                           // eleva al quadrato
    esp >>= 1n;                                           // passa al bit successivo
  }
  return risultato;
}

console.log(modPow(3n, 13n, 7n));                  // 3n
const n = 3233n, e = 17n, d = 2753n;
const c = modPow(65n, e, n);
console.log(c, modPow(c, d, n));                   // 2790n 65n
// esponente di 2048 bit: istantaneo
console.log(modPow(7n, 2n ** 2048n - 1n, 1000000007n));
```

Il ciclo esegue un'iterazione per ogni bit dell'esponente: con 2048 bit sono 2048 iterazioni, non 2<sup>2048</sup>. Nota che questa versione **non** è a tempo costante: va bene per imparare, non per proteggere chiavi vere.

### Percorsi in un grafo

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Con una visita in ampiezza (BFS), trova il percorso più breve da un PC compromesso al domain controller.</p>

```python
from collections import deque

# arco u → v: da u si può raggiungere v (credenziali riutilizzate, sessioni attive...)
rete = {
    "pc-segreteria": ["file-server", "pc-ufficio"],
    "pc-ufficio": ["file-server"],
    "file-server": ["backup"],
    "web-server": ["db"],
    "db": [],
    "backup": ["domain-controller"],
    "domain-controller": [],
}

def cammino_minimo(grafo, sorgente, destinazione):
    precedente = {sorgente: None}
    coda = deque([sorgente])
    while coda:
        nodo = coda.popleft()
        # ricostruisce il percorso all'indietro
        if nodo == destinazione:
            percorso = []
            while nodo is not None:
                percorso.append(nodo)
                nodo = precedente[nodo]
            return percorso[::-1]
        for vicino in grafo[nodo]:
            if vicino not in precedente:
                precedente[vicino] = nodo
                coda.append(vicino)
    return None

print(" → ".join(cammino_minimo(rete, "pc-segreteria", "domain-controller")))
# pc-segreteria → file-server → backup → domain-controller
print(cammino_minimo(rete, "web-server", "domain-controller"))      # None
```

Togli l'arco `"backup" → "domain-controller"` e osserva come cambia il risultato: è esattamente ciò che fa un difensore quando separa le credenziali di backup da quelle di dominio.

### Numeri dalla riga di comando

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆</span> Usa gli strumenti standard per fattorizzare, verificare primi e calcolare con interi grandi.</p>

```bash
factor 3233 252 198              # 3233: 53 61   252: 2 2 3 3 7   198: 2 3 3 11
openssl prime 2147483647         # 7FFFFFFF (2147483647) is prime
echo '2^128' | bc                # 340282366920938463463374607431768211456
echo '95^8' | bc                 # 6634204312890625 password di 8 caratteri stampabili
seq 1 100 | paste -sd+ | bc      # 5050 = 100 · 101 / 2
```

<p class="esercizio"><span class="lang">PowerShell</span><span class="liv">◆</span> Lo stesso con il tipo <code>BigInteger</code> di .NET.</p>

```powershell
# 340282366920938463463374607431768211456
[bigint]::Pow(2, 128)
[System.Numerics.BigInteger]::ModPow(65, 17, 3233)         # 2790
[System.Numerics.BigInteger]::ModPow(2790, 2753, 3233)     # 65
[System.Numerics.BigInteger]::GreatestCommonDivisor(252, 198)   # 18
```

## !Progetto del capitolo

!!! progetto "Progetto: un RSA didattico"
    **Obiettivo.** Realizzare in Python una versione didattica di RSA, partendo dalla generazione dei primi fino alla firma, per vedere all'opera tutta la teoria dei numeri del capitolo.

    **Specifica minima.**

    1. Il test di primalità di Miller–Rabin e una funzione che genera un primo casuale di *k* bit (codice di partenza qui sotto).
    2. Una funzione `genera_chiavi(bit)` che restituisca la chiave pubblica (*n*, *e*) e quella privata *d*, con *e* = 65537.
    3. L'algoritmo di Euclide esteso scritto a mano, da confrontare con `pow(e, -1, phi)`.
    4. Cifratura e decifratura di un breve testo convertito in intero con `int.from_bytes`.
    5. Firma (*s* = *h*<sup><i>d</i></sup> mod *n*, con *h* l'hash SHA-256 del messaggio) e verifica.
    6. Una dimostrazione delle debolezze di RSA "da manuale": lo stesso messaggio dà sempre lo stesso cifrato; moltiplicando due cifrati si ottiene il cifrato del prodotto dei messaggi.
    7. Una misura del tempo di generazione delle chiavi per 512, 1024 e 2048 bit, con un grafico.

    **Estensioni.** Decifratura accelerata con il teorema cinese del resto; l'attacco di Wiener quando *d* è piccolo; la fattorizzazione di un *n* debole con l'algoritmo rho di Pollard.

    **Avvertenza.** Il risultato serve solo per imparare: non va mai usato per proteggere dati reali, perché manca il padding (OAEP, PSS) e non è a tempo costante. Nel software vero si usano librerie collaudate come `cryptography` per Python.

    **Valutazione suggerita.** Correttezza e test (40%), qualità e commenti del codice (20%), analisi delle debolezze (25%), relazione (15%).

Un possibile punto di partenza per la generazione delle chiavi:

```python
import math, secrets

def probabilmente_primo(n: int, giri: int = 40) -> bool:
    """Miller–Rabin: False = sicuramente composto,
    True = primo con altissima probabilità."""
    if n < 2:
        return False
    for p in (2, 3, 5, 7, 11, 13, 17, 19, 23, 29):
        if n % p == 0:
            return n == p
    d, s = n - 1, 0
    while d % 2 == 0:                        # n - 1 = d · 2^s con d dispari
        d //= 2
        s += 1
    for _ in range(giri):
        a = secrets.randbelow(n - 3) + 2
        x = pow(a, d, n)
        if x in (1, n - 1):
            continue
        for _ in range(s - 1):
            x = pow(x, 2, n)
            if x == n - 1:
                break
        else:
            return False                     # a è un testimone: n è composto
    return True

def primo_casuale(bit: int) -> int:
    while True:
        # bit più alto a 1, numero dispari
        n = secrets.randbits(bit) | (1 << (bit - 1)) | 1
        if probabilmente_primo(n):
            return n

def genera_chiavi(bit: int = 2048, e: int = 65537):
    while True:
        p, q = primo_casuale(bit // 2), primo_casuale(bit // 2)
        phi = (p - 1) * (q - 1)
        if p != q and math.gcd(e, phi) == 1:
            return (p * q, e), pow(e, -1, phi)

(n, e), d = genera_chiavi(1024)
m = int.from_bytes(b"Ciao, mondo!", "big")
c = pow(m, e, n)
print(pow(c, d, n).to_bytes(12, "big"))      # b'Ciao, mondo!'
```

Si usa il modulo `secrets` e non `random`: i numeri di `random` sono prevedibili, e una chiave generata con un generatore prevedibile è una chiave che altri possono ricostruire.

## !Soluzioni degli esercizi di teoria

1. *A* ∪ *B* = {1, 2, 3, 4, 5, 6, 7}; *A* ∩ *B* = {4, 5}; *A* ∖ *B* = {1, 2, 3}; *A* △ *B* = {1, 2, 3, 6, 7}; 𝒫({4, 5}) ha 2² = 4 elementi.
2. È riflessiva (ogni numero divide se stesso), non simmetrica (2 divide 4, ma 4 non divide 2), antisimmetrica e transitiva: è un ordine parziale. Non è totale, perché 2 e 3 non sono confrontabili.
3. Nella tabella l'unica riga in cui l'implicazione esterna potrebbe essere falsa richiede *q* falso con (*p* → *q*) ∧ *p* vero, cioè *p* vero e *p* → *q* vero, il che impone *q* vero: contraddizione, quindi la formula è sempre vera. Per *p* = F e *q* = V si ha *p* → *q* vero ma *q* → *p* falso.
4. not (a and not b) = (not a) or b; quindi la condizione è (not a) or b or (a and b) = (not a) or b, cioè a → b. La negazione è: "esiste un server che ha installato tutte le patch".
5. Caso base: per *n* = 1 si ha 1 = 1². Passo: se 1 + … + (2*n* − 1) = *n*², aggiungendo 2*n* + 1 si ottiene *n*² + 2*n* + 1 = (*n* + 1)².
6. Caso base: 2<sup>5</sup> = 32 > 25. Passo: se 2<sup><i>n</i></sup> > *n*², allora 2<sup><i>n</i>+1</sup> = 2 · 2<sup><i>n</i></sup> > 2*n*². Resta da mostrare 2*n*² ≥ (*n* + 1)², cioè *n*² ≥ 2*n* + 1, vero per *n* ≥ 3.
7. 10 · 9 · 8 · 7 = 5040, cioè il 50,4% dei 10.000 PIN.
8. 10 · log<sub>2</sub> 62 ≈ 59,5 bit; 62<sup>10</sup> ≈ 8,4 · 10<sup>17</sup> combinazioni, che a 10<sup>10</sup> al secondo richiedono 8,4 · 10<sup>7</sup> s, circa 2 anni e 8 mesi (in media la metà).
9. Su 100.000 file: 500 malevoli, di cui 475 segnalati; 99.500 puliti, di cui 1990 segnalati. P = 475 / 2465 ≈ 19%.
10. 1071 = 2 · 462 + 147; 462 = 3 · 147 + 21; 147 = 7 · 21 + 0, quindi MCD = 21. Risalendo: 21 = 462 − 3 · 147 = 462 − 3 · (1071 − 2 · 462) = 7 · 462 − 3 · 1071, cioè *x* = −3 e *y* = 7.
11. 7 · 23 = 161 = 4 · 40 + 1, quindi l'inverso è 23.
12. Per Fermat 5<sup>18</sup> ≡ 1 (mod 19); 117 = 6 · 18 + 9, quindi 5<sup>117</sup> ≡ 5<sup>9</sup>. Con i quadrati: 5² ≡ 6, 5<sup>4</sup> ≡ 36 ≡ 17, 5<sup>8</sup> ≡ 17² = 289 ≡ 4; 5<sup>9</sup> = 5<sup>8</sup> · 5 ≡ 20 ≡ **1** (mod 19).
13. *n* = 187, φ(*n*) = 160, *d* = 23 (7 · 23 = 161 ≡ 1). Cifratura: 88<sup>7</sup> mod 187 = 11. Decifratura: 11<sup>23</sup> mod 187 = 88.
14. *n*(*n* − 1)/2 archi; 14 archi; sì, perché i vertici di grado dispari sono esattamente due (quelli di grado 3), purché il grafo sia connesso: il cammino deve partire da uno e finire nell'altro.
15. 100, log *n*, √*n*, *n* log *n*, *n*², *n*³, 2<sup><i>n</i></sup>, *n*!.
16. Circa √(π · 2<sup>64</sup> / 2) ≈ 5,4 miliardi di identificatori. Per un servizio molto usato sono raggiungibili; inoltre 64 bit rendono più facile indovinare una sessione valida quando le sessioni attive sono tante. Si raccomandano almeno 128 bit generati con un generatore crittograficamente sicuro.
17. I codici possibili sono 10<sup>6</sup>. Al primo tentativo la probabilità è 1 su un milione; con 5 tentativi diversi è 5 / 10<sup>6</sup> = 0,0005%. Senza blocco, provando tutti i codici in ordine, l'attaccante li esaurirebbe in 10<sup>6</sup> / 1000 = 1000 secondi, meno di 17 minuti, e in media troverebbe quello giusto in circa 8 minuti: il limite ai tentativi è ciò che rende sicuro un codice così corto.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 18 ore: insiemi, relazioni e funzioni (3 ore), logica (4 ore), dimostrazioni e induzione (3 ore), combinatoria e probabilità (4 ore), teoria dei numeri e RSA (3 ore), grafi e asintotica (1 ora, da riprendere nel capitolo 4).
    - **Motivare con la sicurezza**: ogni argomento ha un aggancio concreto. Il paradosso del compleanno si può verificare in classe con le date di nascita degli studenti (con 25 studenti la probabilità di una coincidenza è circa il 57%); il calcolo dello spazio delle password coinvolge sempre molto.
    - **Bayes con i numeri, non con le formule**: l'esempio dell'IDS è molto più chiaro con le frequenze (su un milione di connessioni…) che con le probabilità condizionate. Fai stimare il risultato agli studenti prima del calcolo: quasi tutti rispondono intorno al 99%.
    - **RSA a mano**: con *p* e *q* di due cifre gli studenti possono svolgere tutto con la calcolatrice e `pow` di Python, cifrandosi messaggi a vicenda.
    - **Errori comuni**: confondere implicazione e inversa; negare un "per ogni" con un "per nessuno"; dimenticare il caso base nell'induzione; credere che `%` restituisca sempre un valore non negativo; pensare che una password "complessa" ma prevedibile sia forte.
    - **Verifica**: gli esercizi 1–4, 7 e 15 sono adatti a un test rapido; 5, 6, 9, 12 e 13 allo scritto; il progetto RSA si presta a una consegna in coppia con breve presentazione orale.

## !Letture consigliate

- K. H. Rosen, *Discrete Mathematics and Its Applications*, 8ª edizione, McGraw-Hill. Il manuale più diffuso: logica, dimostrazioni, combinatoria, teoria dei numeri e grafi, con migliaia di esercizi.
- E. Lehman, F. T. Leighton, A. R. Meyer, *Mathematics for Computer Science*, MIT, disponibile gratuitamente online. Rigoroso e pieno di esempi informatici.
- R. L. Graham, D. E. Knuth, O. Patashnik, *Concrete Mathematics*, 2ª edizione, Addison-Wesley. Sommatorie, ricorrenze e funzioni generatrici per l'analisi degli algoritmi.
- V. Shoup, *A Computational Introduction to Number Theory and Algebra*, Cambridge University Press, disponibile gratuitamente online. La teoria dei numeri che serve alla crittografia, con attenzione agli algoritmi.
- J. Hoffstein, J. Pipher, J. H. Silverman, *An Introduction to Mathematical Cryptography*, 2ª edizione, Springer. Il passo successivo naturale: RSA, logaritmo discreto, curve ellittiche e reticoli.

