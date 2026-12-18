<p class="lead">Una ricerca sul web, un pagamento con la carta, un messaggio inviato a un gruppo: dietro ciascuna di queste azioni lavorano decine o migliaia di computer che devono coordinarsi senza un orologio comune, attraverso una rete che perde messaggi, mentre alcuni di loro si guastano. I sistemi distribuiti sono il modo in cui l'informatica affronta la scala, e il cloud è il modo in cui oggi quasi tutti li usano. Questo capitolo ne spiega i principi, i limiti teorici e le tecnologie, dai protocolli di consenso ai container, fino alla sicurezza di un'infrastruttura che non si possiede.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - spiegare che cos'è un sistema distribuito e quali assunzioni sbagliate ne complicano il progetto;
    - ordinare gli eventi con gli orologi logici di Lamport e gli orologi vettoriali;
    - descrivere i tipi di guasto, il problema del consenso e il funzionamento di Raft;
    - confrontare le strategie di replicazione e i modelli di coerenza, e interpretare il teorema CAP;
    - partizionare i dati con l'hashing consistente;
    - scegliere tra chiamate sincrone e code di messaggi e garantire l'idempotenza delle operazioni;
    - descrivere container, Kubernetes e i modelli di servizio del cloud;
    - calcolare la disponibilità di un sistema e progettare la ridondanza;
    - riconoscere i rischi di sicurezza specifici del cloud e il modello di responsabilità condivisa.

## Che cos'è un sistema distribuito

### Definizione e motivazioni

Un **sistema distribuito** è un insieme di computer indipendenti che comunicano tramite una rete e appaiono agli utenti come un unico sistema coerente. Si costruisce un sistema distribuito per tre motivi principali:

- **scalabilità**: un solo computer, per quanto potente, ha un limite; distribuendo il lavoro su molte macchine si servono milioni di utenti;
- **affidabilità**: se una macchina si guasta, le altre continuano a lavorare;
- **vicinanza**: i dati e i servizi possono stare vicino a chi li usa, riducendo la latenza, o in un paese specifico per motivi legali.

Il prezzo è una complessità enorme. Leslie Lamport, premio Turing nel 2013 per i suoi contributi ai sistemi distribuiti, ne diede una definizione ironica: *«un sistema distribuito è un sistema in cui il guasto di un computer di cui non conoscevi nemmeno l'esistenza può rendere inutilizzabile il tuo computer»*.

### Le fallacie del calcolo distribuito

Negli anni Novanta Peter Deutsch e altri ingegneri di Sun Microsystems elencarono le assunzioni sbagliate che i programmatori fanno quando passano da un programma locale a uno distribuito. Ognuna è all'origine di guasti reali:

1. la rete è affidabile;
2. la latenza è zero;
3. la banda è infinita;
4. la rete è sicura;
5. la topologia non cambia;
6. c'è un solo amministratore;
7. il costo del trasporto è zero;
8. la rete è omogenea.

Una chiamata a una funzione locale riesce o lancia un'eccezione. Una chiamata a un servizio remoto può anche non rispondere mai, e chi chiama non può sapere se la richiesta è andata persa, se il server l'ha eseguita ma la risposta si è persa, o se il server è solo lento. Da questa incertezza nascono quasi tutti i problemi del capitolo.

### Architetture

- **Client-server**: i client inviano richieste a server centralizzati. È il modello del web, della posta e dei database.
- **Peer-to-peer**: ogni nodo è sia client sia server e collabora alla pari con gli altri. È il modello di BitTorrent, di molte blockchain e, in parte, delle chiamate video dirette tra i partecipanti.
- **Microservizi**: un'applicazione è divisa in tanti servizi piccoli e indipendenti, ciascuno con il proprio database, che comunicano via rete. Rispetto a un'applicazione **monolitica** permettono a squadre diverse di sviluppare e aggiornare parti diverse in modo indipendente e di scalare solo ciò che serve, ma trasformano chiamate locali in chiamate di rete, con tutte le fallacie elencate sopra. Molte organizzazioni sono tornate a monoliti ben strutturati quando la complessità dei microservizi superava i benefici.

## Tempo e ordinamento degli eventi

### Orologi fisici

Ogni computer ha il proprio orologio, e gli orologi divergono: un quarzo comune sbaglia di qualche decina di parti per milione, cioè alcuni secondi al giorno. **NTP** (capitolo 8) li sincronizza con una precisione di qualche millisecondo su Internet, ma non a zero: due eventi su macchine diverse con orari vicini non possono essere ordinati con certezza confrontando gli orari. Google, per il database Spanner, usa orologi atomici e GPS in ogni data center e rende esplicita l'incertezza: ogni orario è un intervallo, e il sistema attende che l'intervallo sia passato prima di confermare una transazione.

### Gli orologi logici di Lamport

Spesso non serve sapere *quando* è avvenuto un evento, ma solo *in che ordine* rispetto agli altri. Nel 1978 Lamport definì la relazione **accaduto prima** (→): *a* → *b* se *a* e *b* sono nello stesso processo e *a* viene prima, oppure se *a* è l'invio di un messaggio e *b* la sua ricezione, oppure per transitività. Due eventi non legati da questa relazione sono **concorrenti**.

Un **orologio di Lamport** è un contatore in ogni processo, gestito con tre regole:

1. prima di ogni evento il processo incrementa il proprio contatore;
2. ogni messaggio porta con sé il valore del contatore del mittente;
3. chi riceve un messaggio pone il proprio contatore al massimo tra il proprio valore e quello ricevuto, e poi lo incrementa.

<figure>
<img src="fig/c10_lamport.svg" alt="">
<figcaption>Figura – Tre processi con orologi di Lamport. Alla ricezione di un messaggio il contatore salta al massimo tra il valore locale e quello del messaggio, più uno: se a → b, allora C(a) < C(b).</figcaption>
</figure>

Gli orologi di Lamport garantiscono che se *a* → *b* allora C(*a*) < C(*b*), ma non il contrario: un valore più piccolo non implica che l'evento sia avvenuto prima. Gli **orologi vettoriali** risolvono il problema: ogni processo mantiene un vettore con un contatore per ciascun processo, e confrontando due vettori si stabilisce se un evento precede l'altro o se sono concorrenti. Database come Amazon Dynamo li hanno usati per riconoscere gli aggiornamenti in conflitto avvenuti contemporaneamente su repliche diverse.

## Guasti e consenso

### Tipi di guasto

| Tipo | Comportamento | Esempio |
|---|---|---|
| Crash | il nodo si ferma e non risponde più | interruzione di corrente, kernel panic |
| Omissione | il nodo o la rete perde alcuni messaggi | code piene, rete congestionata |
| Temporizzazione | il nodo risponde, ma troppo tardi | pausa lunga del garbage collector, macchina sovraccarica |
| Bizantino | il nodo si comporta in modo arbitrario, anche malevolo | software con bug, memoria corrotta, nodo compromesso da un attaccante |

Un nodo non può distinguere un altro nodo guasto da uno lento: può solo fissare un **timeout** e sospettare il guasto se non riceve risposta. Un timeout troppo breve dichiara guasti nodi sani (e magari ne attiva un secondo, che lavorerà insieme al primo), uno troppo lungo lascia il sistema bloccato a lungo. Una **partizione di rete**, in cui due gruppi di nodi funzionano ma non riescono a parlarsi, è il caso più insidioso: ciascun gruppo crede che l'altro sia guasto.

### Il problema del consenso

Molte situazioni richiedono che i nodi si mettano d'accordo su un valore: chi è il nodo principale, se una transazione va confermata, in che ordine applicare gli aggiornamenti. È il problema del **consenso**: tutti i nodi corretti devono decidere lo stesso valore, il valore deciso deve essere stato proposto da qualcuno, e prima o poi ogni nodo corretto deve decidere.

Nel 1985 Fischer, Lynch e Paterson dimostrarono il **teorema FLP**: in un sistema completamente asincrono, dove i messaggi possono subire ritardi arbitrari, nessun algoritmo deterministico può garantire il consenso se anche un solo nodo può guastarsi. Non perché il problema sia difficile, ma perché è impossibile distinguere un nodo lento da uno fermo. Gli algoritmi pratici aggirano il risultato usando timeout e casualità: garantiscono sempre la correttezza, e la terminazione nei periodi in cui la rete si comporta in modo ragionevole.

### Quorum e maggioranze

L'idea centrale degli algoritmi di consenso è la **maggioranza**: una decisione è valida se approvata da più della metà dei nodi. Due maggioranze qualsiasi hanno sempre almeno un nodo in comune, quindi non possono essere prese due decisioni contraddittorie. Con *N* nodi si tollerano ⌊(*N* − 1)/2⌋ guasti per crash: con 3 nodi se ne tollera uno, con 5 due. Per questo i cluster di consenso hanno quasi sempre un numero **dispari** di nodi: con 4 nodi la maggioranza è 3, e si tollera comunque un solo guasto.

Se i nodi possono essere **bizantini** (mentire, inviare messaggi diversi a nodi diversi), servono almeno 3*f* + 1 nodi per tollerarne *f*: con 4 nodi se ne tollera uno solo malevolo. È il problema dei **generali bizantini**, formulato da Lamport, Shostak e Pease nel 1982, ed è il fondamento teorico delle blockchain e dei sistemi di controllo di aerei e veicoli spaziali, dove un sensore o un computer guasto può dare valori sbagliati invece di tacere.

### Raft

**Paxos**, proposto da Lamport nel 1989, è stato per decenni l'algoritmo di consenso di riferimento, ma era notoriamente difficile da capire e implementare. **Raft** (Ongaro e Ousterhout, 2014) è stato progettato esplicitamente per essere comprensibile, e oggi è usato in etcd (il database di Kubernetes), Consul, CockroachDB e molti altri sistemi. Raft divide il problema in tre parti:

- **elezione del leader**: ogni nodo è *follower*, *candidate* o *leader*. Se un follower non riceve notizie dal leader entro un timeout casuale (per esempio tra 150 e 300 ms), diventa candidato, incrementa il **termine** (*term*, un numero di "mandato") e chiede i voti agli altri; chi ottiene la maggioranza diventa leader. La casualità dei timeout evita che molti nodi si candidino insieme;
- **replicazione del log**: tutte le richieste di scrittura passano dal leader, che le aggiunge al proprio log e le invia ai follower; una voce è **confermata** quando è stata scritta dalla maggioranza, e solo allora viene applicata;
- **sicurezza**: un nodo vota solo per candidati con un log aggiornato almeno quanto il proprio, così un leader possiede sempre tutte le voci confermate.

<figure>
<img src="fig/c10_raft.svg" alt="">
<figcaption>Figura – Raft con cinque nodi. A sinistra gli stati di un nodo e le transizioni; a destra la replicazione: il leader conferma la voce 4 quando è scritta su tre nodi su cinque, anche se due follower sono in ritardo o irraggiungibili.</figcaption>
</figure>

## Replicazione e coerenza

### Strategie di replicazione

Replicare i dati su più nodi serve a tollerare i guasti e a distribuire le letture. Le strategie principali sono:

- **leader singolo** (primario-secondari): tutte le scritture passano da un leader, che le propaga alle repliche. È il modello di PostgreSQL, MySQL e MongoDB. La replicazione può essere **sincrona** (il leader attende la conferma delle repliche: nessuna perdita, ma più latenza) o **asincrona** (più veloce, ma se il leader si guasta le ultime scritture possono andare perse);
- **più leader**: più nodi accettano scritture, utile tra data center lontani, ma servono regole per risolvere i conflitti;
- **senza leader**, con **quorum**: un client scrive su *W* repliche e legge da *R* repliche su *N*. Se *R* + *W* > *N*, ogni lettura incontra almeno una replica con il dato più recente. Con *N* = 3, *W* = 2 e *R* = 2 il sistema tollera un nodo guasto sia in lettura sia in scrittura. È il modello di Cassandra e di Amazon Dynamo.

### Modelli di coerenza

Quando i dati sono replicati, che cosa vede un client che legge subito dopo una scrittura? Le risposte possibili sono i **modelli di coerenza**:

- **linearizzabilità** (coerenza forte): il sistema si comporta come se esistesse una sola copia dei dati; ogni lettura vede l'ultima scrittura completata. È ciò che serve per un saldo bancario o per un lock, ma richiede coordinamento e quindi latenza;
- **coerenza causale**: se un'operazione dipende da un'altra, tutti le vedono nello stesso ordine; operazioni indipendenti possono apparire in ordini diversi;
- **coerenza finale** (*eventual consistency*): se non arrivano nuove scritture, prima o poi tutte le repliche convergono allo stesso valore; nel frattempo letture diverse possono dare risultati diversi. Va bene per il numero di "mi piace" di un post, non per un conto corrente.

### Il teorema CAP

Il **teorema CAP**, enunciato da Eric Brewer nel 2000 e dimostrato da Gilbert e Lynch nel 2002, afferma che un sistema distribuito che memorizza dati replicati non può garantire contemporaneamente:

- **C**onsistency (coerenza linearizzabile),
- **A**vailability (ogni richiesta a un nodo funzionante riceve una risposta),
- **P**artition tolerance (il sistema continua a funzionare nonostante le partizioni di rete).

<figure>
<img src="fig/c10_cap.svg" alt="">
<figcaption>Figura – Il teorema CAP. Durante una partizione di rete un sistema deve scegliere: rifiutare le richieste che non può servire in modo coerente (CP) o rispondere con dati potenzialmente vecchi (AP).</figcaption>
</figure>

Poiché in una rete reale le partizioni capitano, la scelta vera è tra C e A **durante una partizione**: un sistema **CP** (come etcd, ZooKeeper o un database relazionale con replicazione sincrona) rifiuta le richieste sul lato della partizione senza maggioranza; un sistema **AP** (come Cassandra o il DNS) continua a rispondere ovunque, accettando che le repliche divergano per un po'. L'estensione **PACELC** aggiunge che, anche in assenza di partizioni, c'è un compromesso tra latenza e coerenza: aspettare le altre repliche rende tutto più lento.

### Partizionamento e hashing consistente

Quando i dati sono troppi per una sola macchina si dividono in **partizioni** (*shard*), ciascuna su nodi diversi. Il modo più semplice è assegnare ogni chiave al nodo *hash*(*chiave*) mod *N*. Il problema emerge quando cambia il numero di nodi: passando da *N* a *N* + 1 quasi tutte le chiavi cambiano nodo, e il sistema deve spostare quasi tutti i dati.

L'**hashing consistente** (Karger e altri, 1997) dispone nodi e chiavi sullo stesso cerchio di valori hash: ogni chiave appartiene al primo nodo che si incontra procedendo in senso orario. Aggiungendo un nodo si spostano solo le chiavi tra il nuovo nodo e il suo predecessore, in media 1/*N* del totale. Per distribuire meglio il carico, ogni nodo fisico occupa molte posizioni sul cerchio (**nodi virtuali**).

<figure>
<img src="fig/c10_hashing.svg" alt="">
<figcaption>Figura – L'hashing consistente: chiavi e nodi sullo stesso anello. Aggiungendo il nodo D cambiano proprietario solo le chiavi dell'arco tra C e D.</figcaption>
</figure>

L'hashing consistente è usato da Cassandra, Amazon DynamoDB, dalle CDN per scegliere il server che conserva un contenuto e dai bilanciatori di carico per mandare lo stesso client sempre allo stesso server.

## Comunicazione tra servizi

### Chiamate sincrone

Nelle **chiamate a procedura remota** (RPC) un servizio chiama una funzione di un altro come se fosse locale; il framework trasforma parametri e risultati in messaggi. **gRPC**, sviluppato da Google, usa HTTP/2 e un formato binario compatto (Protocol Buffers) con interfacce definite in modo rigoroso; le **API REST** su HTTP e JSON (capitolo 8) sono più semplici e universali. In entrambi i casi chi chiama deve gestire timeout, errori e ritentativi, e una catena di chiamate sincrone è fragile quanto il suo anello più debole: se un servizio rallenta, rallentano tutti quelli che lo aspettano.

### Code di messaggi ed eventi

Con le **code di messaggi** il mittente deposita un messaggio presso un intermediario (*broker*) e prosegue; il destinatario lo preleva quando può. I due servizi sono **disaccoppiati**: se il destinatario è lento o fermo, i messaggi si accumulano e vengono elaborati dopo. Nel modello **publish/subscribe** un messaggio pubblicato su un argomento (*topic*) arriva a tutti i servizi interessati. RabbitMQ è un broker classico; **Apache Kafka** è un registro distribuito di eventi, replicato e persistente, che può essere riletto da capo ed è diventato la spina dorsale dei dati di molte aziende.

### Garanzie di consegna e idempotenza

Poiché i messaggi e le risposte possono perdersi, un sistema deve scegliere una garanzia:

- **al più una volta** (*at most once*): non si ritenta mai; un messaggio può perdersi;
- **almeno una volta** (*at least once*): si ritenta finché non arriva una conferma; un messaggio può essere elaborato più volte;
- **esattamente una volta** (*exactly once*): impossibile da garantire a livello di rete, si ottiene in pratica come "almeno una volta" più un'elaborazione **idempotente**.

Un'operazione è **idempotente** se eseguirla più volte ha lo stesso effetto che eseguirla una volta: "imposta il saldo a 100" lo è, "aggiungi 10 al saldo" no. Per rendere idempotente un pagamento, il client genera una **chiave di idempotenza** univoca e la invia con la richiesta; il server memorizza le chiavi già elaborate e, se riceve di nuovo la stessa, restituisce il risultato precedente senza ripetere l'addebito. È la tecnica usata dalle API di pagamento come quella di Stripe. I ritentativi vanno fatti con **backoff esponenziale e casualità** (*jitter*), per non sommergere un servizio già in difficoltà con ondate sincronizzate di richieste.

### Transazioni distribuite

Una transazione che modifica dati su più nodi deve essere **atomica**: tutto o niente. Il protocollo classico è il **commit a due fasi** (2PC): un coordinatore chiede a tutti i partecipanti se sono pronti (*prepare*); se tutti rispondono sì, ordina il *commit*, altrimenti l'*abort*.

<figure>
<img src="fig/c10_2pc.svg" alt="">
<figcaption>Figura – Il commit a due fasi. Nella prima fase il coordinatore raccoglie i voti; nella seconda comunica la decisione. Se il coordinatore si guasta tra le due fasi, i partecipanti restano bloccati senza sapere che cosa fare.</figcaption>
</figure>

Il 2PC è corretto ma **bloccante**: un partecipante che ha votato sì non può decidere da solo e resta in attesa se il coordinatore si guasta. Nei microservizi si preferiscono spesso le **saga**: una sequenza di transazioni locali, ciascuna con una **compensazione** che la annulla se un passo successivo fallisce (per esempio "annulla la prenotazione dell'albergo" se il pagamento del volo non va a buon fine). Le saga rinunciano all'isolamento in cambio della disponibilità.

## Container e orchestrazione

### Container e immagini

Il capitolo 2 ha mostrato che un **container** è un gruppo di processi isolato dal kernel con namespace e cgroup. Il suo successo pratico viene dal formato delle **immagini**, standardizzato dall'Open Container Initiative: un'immagine contiene il programma e tutte le sue dipendenze (librerie, runtime, file di configurazione) ed è costruita a **strati** sovrapposti, ciascuno con le modifiche di un passo della costruzione. Gli strati sono condivisi tra immagini diverse e scaricati una volta sola.

```dockerfile
# un'immagine minima per un servizio Python
# (nei Dockerfile i commenti stanno sempre su righe proprie)
# immagine di base ufficiale, ridotta
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
# non eseguire il servizio come root
USER 1000
EXPOSE 8000
CMD ["python", "-m", "servizio"]
```

Un'immagine costruita una volta gira identica sul portatile dello sviluppatore, nel server di test e in produzione: finisce il classico "sul mio computer funziona". Le immagini si pubblicano in **registri** come Docker Hub o i registri privati dei fornitori cloud.

!!! esperienza "Dall'esperienza"
    Ho capito davvero che cos'è un container sul server che tengo in casa, facendo girare ogni servizio nel proprio: ciascuno con le sue dipendenze, separato dagli altri, da aggiornare o ricreare senza toccare il resto.

### Kubernetes

Gestire a mano centinaia di container su decine di server è impossibile. **Kubernetes**, nato da un progetto interno di Google e donato alla Cloud Native Computing Foundation nel 2015, è diventato lo standard per l'**orchestrazione**: l'utente descrive lo **stato desiderato** in file dichiarativi ("tre copie di questo servizio, raggiungibili su questa porta, con questa quantità di memoria") e Kubernetes lavora continuamente per realizzarlo, riavviando i container guasti, spostandoli quando un nodo si ferma e distribuendo il carico.

<figure>
<img src="fig/c10_kubernetes.svg" alt="">
<figcaption>Figura – L'architettura di Kubernetes: il piano di controllo (API server, etcd, scheduler, controller) decide; i nodi eseguono i pod tramite il kubelet e il runtime dei container.</figcaption>
</figure>

I concetti principali sono:

- il **pod**, l'unità minima: uno o più container che condividono rete e memoria di massa;
- il **deployment**, che mantiene un numero desiderato di repliche di un pod e ne gestisce gli aggiornamenti graduali;
- il **service**, un indirizzo stabile che distribuisce il traffico tra le repliche di un pod;
- il **namespace**, che divide il cluster in spazi separati per squadre o ambienti;
- il **piano di controllo**, il cui stato è conservato in **etcd**, un database distribuito basato su Raft.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: registro-voti
spec:
  replicas: 3                          # tre copie del servizio
  selector:
    matchLabels: { app: registro-voti }
  template:
    metadata:
      labels: { app: registro-voti }
    spec:
      containers:
        - name: api
          image: registry.esempio.it/registro-voti:1.4.2
          ports: [{ containerPort: 8000 }]
          resources:
            limits: { cpu: "500m", memory: "256Mi" }
          securityContext:
            runAsNonRoot: true
            readOnlyRootFilesystem: true
```

## Il cloud computing

### Definizione e modelli di servizio

Il NIST definisce il **cloud computing** come un modello che permette di accedere via rete, su richiesta, a un insieme condiviso di risorse di calcolo configurabili, che si possono ottenere e rilasciare rapidamente con un minimo sforzo di gestione. Le cinque caratteristiche essenziali sono: **self-service** su richiesta, accesso tramite la rete, **condivisione delle risorse** tra molti clienti, **elasticità** rapida e servizio **misurato** (si paga ciò che si usa).

I modelli di servizio si distinguono per quanta parte dello stack gestisce il fornitore:

| Modello | Il fornitore gestisce | Il cliente gestisce | Esempi |
|---|---|---|---|
| **IaaS** (*Infrastructure as a Service*) | hardware, virtualizzazione, rete fisica | sistema operativo, middleware, applicazioni, dati | macchine virtuali, dischi, reti virtuali |
| **PaaS** (*Platform as a Service*) | anche sistema operativo e runtime | applicazioni e dati | database gestiti, piattaforme per applicazioni web, Kubernetes gestito |
| **SaaS** (*Software as a Service*) | tutto il software | dati e configurazione degli utenti | posta, suite per ufficio, CRM |
| **Serverless / FaaS** | anche l'esecuzione delle singole funzioni | il codice delle funzioni | funzioni attivate da eventi, pagate a millisecondi |

<figure>
<img src="fig/c10_responsabilita.svg" alt="">
<figcaption>Figura – Il modello di responsabilità condivisa: passando da on-premise a IaaS, PaaS e SaaS il fornitore si fa carico di una parte crescente dello stack, ma dati, identità e configurazione restano sempre al cliente.</figcaption>
</figure>

I modelli di distribuzione sono il cloud **pubblico** (risorse di un fornitore condivise tra molti clienti), il cloud **privato** (dedicato a una sola organizzazione), il cloud **ibrido** (una combinazione) e il **multicloud** (più fornitori pubblici). I fornitori organizzano l'infrastruttura in **regioni** geografiche, ciascuna composta da più **zone di disponibilità**: data center separati, con alimentazione e rete indipendenti, collegati da reti a bassa latenza. Un'applicazione distribuita su più zone sopravvive alla perdita di un intero data center.

### Sovranità dei dati

Dove stanno i dati conta, non solo per la latenza. Il **GDPR** (capitolo 38) limita il trasferimento di dati personali fuori dall'Unione europea, e leggi di altri paesi, come il CLOUD Act statunitense, possono obbligare un fornitore a consegnare dati alle autorità anche se sono conservati altrove. Per questo esistono regioni cloud europee con garanzie contrattuali e tecniche aggiuntive, e in Italia la pubblica amministrazione segue la **Strategia Cloud Italia**, che classifica i dati in base alla loro criticità e ha portato alla creazione del **Polo Strategico Nazionale** per quelli più delicati.

### Elaborazione dei grandi volumi di dati

Quando i dati sono troppi per una sola macchina si porta il calcolo dove sono i dati. Il modello **MapReduce**, pubblicato da Google nel 2004, divide un'elaborazione in due funzioni:

- **map**: applicata in parallelo a ogni pezzo dei dati, produce coppie chiave–valore;
- **reduce**: per ogni chiave, combina tutti i valori associati.

Per contare le parole in un miliardo di documenti, la funzione map emette (*parola*, 1) per ogni parola, il sistema raggruppa le coppie per parola (*shuffle*) e la funzione reduce somma gli uni. Il framework si occupa di distribuire il lavoro, spostare i dati e riavviare le parti fallite. **Apache Spark** ha generalizzato il modello mantenendo i dati in memoria tra un passo e l'altro, ed è oggi lo strumento più usato per l'analisi dei dati su larga scala (capitolo 23).

## Affidabilità e prestazioni

### Disponibilità e "numero di nove"

La **disponibilità** è la frazione di tempo in cui un servizio funziona. Si misura spesso in "nove":

| Disponibilità | Fermo massimo all'anno | Fermo massimo al mese |
|---|---|---|
| 99% ("due nove") | 3,65 giorni | 7,3 ore |
| 99,9% | 8,77 ore | 43,8 minuti |
| 99,99% | 52,6 minuti | 4,4 minuti |
| 99,999% | 5,26 minuti | 26 secondi |

Componenti in **serie**, tutti necessari, moltiplicano le disponibilità: tre servizi al 99,9% chiamati uno dopo l'altro danno 0,999³ ≈ 99,7%. Componenti **ridondanti** in parallelo, di cui ne basta uno, moltiplicano le indisponibilità: due server indipendenti al 99% danno 1 − 0,01² = 99,99%. Il condizionale "indipendenti" è essenziale: due server nello stesso rack, sulla stessa linea elettrica o con lo stesso bug non sono indipendenti.

Le organizzazioni fissano gli obiettivi con gli **SLO** (*Service Level Objective*, per esempio "il 99,9% delle richieste in meno di 300 ms") e li promettono ai clienti con gli **SLA** (*Service Level Agreement*), contratti con penali. Il margine tra il 100% e l'obiettivo è il **budget di errore**: finché non è esaurito si possono rilasciare novità, quando si esaurisce si dà priorità alla stabilità. Sono concetti dell'ingegneria dell'affidabilità (SRE), trattata nel capitolo 40.

### Bilanciamento, cache e CDN

- Un **bilanciatore di carico** distribuisce le richieste tra più server (a rotazione, al meno carico, per hash del client), controlla periodicamente che siano vivi (*health check*) ed esclude quelli guasti. Può operare a livello 4 (connessioni TCP) o 7 (richieste HTTP, con regole sui percorsi).
- Una **cache** conserva i risultati più richiesti in memoria veloce, come Redis o Memcached, per non ricalcolarli o rileggerli dal database. Il problema più difficile è l'**invalidazione**: decidere quando un dato in cache non è più valido.
- Una **CDN** (*Content Delivery Network*) replica i contenuti statici in centinaia di punti di presenza vicini agli utenti, riducendo la latenza e assorbendo i picchi di traffico. Le CDN sono anche una prima linea di difesa contro gli attacchi DDoS, grazie alla loro capacità enorme distribuita in tutto il mondo.

!!! storia "Quando il cloud si ferma"
    Il 28 febbraio 2017 un tecnico di Amazon, durante una manutenzione del servizio di archiviazione S3 nella regione della Virginia, digitò un comando con un parametro sbagliato e rimosse molti più server del previsto. Per circa quattro ore S3 restò indisponibile in quella regione, e con lui una parte rilevante del web, compreso il pannello che Amazon usava per mostrare lo stato dei propri servizi, che dipendeva proprio da S3. Il 19 luglio 2024 un aggiornamento difettoso del software di sicurezza CrowdStrike Falcon mandò in crash circa 8,5 milioni di computer Windows nel mondo, fermando aeroporti, banche e ospedali. Entrambi gli incidenti insegnano che le dipendenze nascoste e gli aggiornamenti distribuiti a tutti nello stesso momento sono i veri punti unici di guasto dei sistemi moderni.

## La sicurezza dei sistemi distribuiti e del cloud

### La responsabilità condivisa

Nel cloud la sicurezza è divisa tra fornitore e cliente: il fornitore protegge l'infrastruttura (data center, hardware, virtualizzazione), il cliente è responsabile di ciò che vi mette e di come lo configura. La grande maggioranza degli incidenti nel cloud non nasce da falle del fornitore, ma da **errori di configurazione** del cliente:

- archivi di oggetti (come i bucket S3) resi pubblici per errore, che hanno esposto milioni di documenti, dati sanitari e backup;
- database e pannelli di gestione raggiungibili da Internet senza autenticazione;
- **permessi eccessivi**: identità e chiavi con privilegi di amministratore usate da applicazioni che avrebbero bisogno di leggere un solo archivio;
- **chiavi di accesso** inserite nel codice e pubblicate per errore su GitHub, dove programmi automatici le trovano in pochi minuti;
- assenza di log o di monitoraggio, che impedisce di accorgersi di un'intrusione.

### Principi di protezione

- **Identità prima della rete**: nel cloud il vero perimetro è l'identità. Account con autenticazione a più fattori, ruoli con il minimo privilegio, credenziali temporanee al posto di chiavi permanenti, nessun uso quotidiano dell'account principale.
- **Gestione dei segreti**: password e chiavi in servizi dedicati (vault), mai nel codice, nelle immagini o nelle variabili d'ambiente visibili.
- **Configurazione come codice e controlli automatici**: l'infrastruttura descritta in file versionati (Terraform, OpenTofu) e verificata da strumenti che segnalano le configurazioni pericolose prima che vengano applicate.
- **Catena di fornitura**: immagini di base ufficiali e minime, scansione delle vulnerabilità, firma delle immagini, container eseguiti senza privilegi di root e con file system in sola lettura.
- **Segmentazione e cifratura**: reti virtuali divise per funzione, traffico tra servizi cifrato e autenticato (TLS reciproco), dati cifrati a riposo con chiavi gestite.
- **Osservabilità**: log di tutte le chiamate alle API del cloud, conservati in un account separato, e allarmi sulle azioni sensibili.

Il capitolo 36 approfondisce la sicurezza del cloud, dei container e della catena DevSecOps.

## Registri distribuiti e blockchain

Una **blockchain** è un registro distribuito in cui le transazioni sono raggruppate in **blocchi**, e ogni blocco contiene l'hash del precedente: modificare un blocco passato cambierebbe il suo hash e invaliderebbe tutti i successivi. Il problema da risolvere è il consenso tra nodi che non si fidano gli uni degli altri, in una rete aperta in cui chiunque può creare identità a volontà (attacco **Sybil**), dove i voti a maggioranza per nodo non funzionano.

**Bitcoin** (2008) lo risolve con la **prova di lavoro** (*proof of work*): per aggiungere un blocco bisogna trovare un numero che renda l'hash del blocco inferiore a una soglia, cosa che richiede in media un'enorme quantità di tentativi. Il "voto" è proporzionale alla potenza di calcolo, che non si può falsificare; il prezzo è un consumo di energia paragonabile a quello di un paese di medie dimensioni. Ethereum è passato nel 2022 alla **prova di partecipazione** (*proof of stake*), in cui il diritto di proporre blocchi dipende dalla quantità di valuta bloccata in garanzia, con una riduzione dei consumi stimata oltre il 99%.

Le blockchain pubbliche offrono un registro verificabile da chiunque senza un'autorità centrale. Per la maggior parte delle applicazioni aziendali, però, un database tradizionale con log firmati e verificabili (come gli alberi di Merkle della Certificate Transparency, capitolo 8) offre le stesse garanzie di integrità con costi e complessità molto minori. In sicurezza le blockchain compaiono soprattutto in un'altra veste: le criptovalute sono il mezzo di pagamento preferito dal ransomware, e i contratti intelligenti (*smart contract*) con bug hanno causato furti per miliardi di dollari.

## !Riepilogo

- Un sistema distribuito offre scala, affidabilità e vicinanza agli utenti, ma deve convivere con reti inaffidabili, latenze variabili e guasti parziali; le fallacie del calcolo distribuito ricordano che cosa non si deve dare per scontato.
- Gli orologi fisici non bastano a ordinare gli eventi; gli orologi di Lamport e quelli vettoriali catturano la relazione "accaduto prima".
- I guasti vanno dal crash al comportamento bizantino; un nodo lento è indistinguibile da uno fermo; il teorema FLP mostra i limiti del consenso in un sistema asincrono.
- Le maggioranze garantiscono decisioni non contraddittorie; con 2*f* + 1 nodi si tollerano *f* crash, con 3*f* + 1 *f* nodi bizantini; Raft è l'algoritmo di consenso più diffuso.
- La replicazione può avere un leader, più leader o nessun leader con quorum (*R* + *W* > *N*); i modelli di coerenza vanno dalla linearizzabilità alla coerenza finale; il teorema CAP impone una scelta durante le partizioni.
- L'hashing consistente sposta solo una piccola parte dei dati quando cambiano i nodi.
- Le code di messaggi disaccoppiano i servizi; la consegna "esattamente una volta" si ottiene con ritentativi e operazioni idempotenti; il commit a due fasi è bloccante, le saga usano compensazioni.
- Container e Kubernetes rendono portabile e automatica l'esecuzione dei servizi; il cloud offre IaaS, PaaS, SaaS e serverless, con responsabilità condivisa.
- La disponibilità si calcola componendo serie e parallelo; SLO, budget di errore, bilanciatori, cache e CDN sono gli strumenti per raggiungerla.
- La maggior parte degli incidenti nel cloud nasce da configurazioni sbagliate, permessi eccessivi e segreti esposti.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Quale fallacia del calcolo distribuito ignora ciascuno di questi errori: un'applicazione che chiama un servizio remoto senza timeout; un servizio che invia ogni volta un file di 50 MB; un'applicazione che comunica in chiaro tra due data center?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>2.</b> Due processi partono con orologio di Lamport a 0. P1 esegue un evento locale e poi invia un messaggio a P2; P2 esegue tre eventi locali, poi riceve il messaggio, poi invia una risposta a P1, che la riceve. Scrivi il valore dell'orologio per ogni evento.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Gli orologi vettoriali di due eventi sono [2, 1, 0] e [1, 2, 0]. Uno precede l'altro? E [1, 1, 0] rispetto a [2, 1, 3]?</p>
<p class="esercizio"><span class="liv">◆</span> <b>4.</b> Quanti guasti per crash tollera un cluster Raft di 3 nodi? E di 4? E di 5? Perché si usano numeri dispari?</p>
<p class="esercizio"><span class="liv">◆</span> <b>5.</b> Quanti nodi servono, al minimo, per tollerare 2 nodi bizantini?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Con <em>N</em> = 5 repliche, proponi due configurazioni di <em>R</em> e <em>W</em> che garantiscano letture aggiornate, una ottimizzata per le letture e una equilibrata. Quanti guasti tollera ciascuna per le scritture?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Durante una partizione di rete, come dovrebbe comportarsi il servizio dei saldi di una banca? E il contatore delle visualizzazioni di un video? Collega le risposte al teorema CAP.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Un sistema ha 10 nodi e se ne aggiunge un undicesimo. Quale frazione di chiavi si sposta, circa, con l'hash modulo <em>N</em>? E con l'hashing consistente?</p>
<p class="esercizio"><span class="liv">◆</span> <b>9.</b> Quali di queste operazioni sono idempotenti: impostare l'indirizzo di consegna; aggiungere un prodotto al carrello; cancellare l'ordine 123; inviare un'email di conferma; impostare la quantità di un prodotto a 3?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Nel commit a due fasi, che cosa succede se il coordinatore si guasta dopo aver ricevuto tutti i "sì" ma prima di inviare la decisione? Perché il partecipante non può decidere da solo?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Un'applicazione dipende in serie da tre servizi al 99,95% e da un database con due repliche indipendenti al 99,5% (ne basta una). Calcola la disponibilità complessiva e le ore di fermo attese in un anno.</p>
<p class="esercizio"><span class="liv">◆</span> <b>12.</b> Chi deve installare gli aggiornamenti di sicurezza del sistema operativo in IaaS, in PaaS e in SaaS? Chi è responsabile dei permessi degli utenti in tutti e tre i casi?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Uno sviluppatore si accorge di aver pubblicato su un repository pubblico una chiave di accesso al cloud con privilegi di amministratore. Elenca, in ordine, che cosa fare.</p>
<p class="esercizio"><span class="liv">◆</span> <b>14.</b> Un deployment Kubernetes ha 3 repliche distribuite su 3 nodi. Che cosa succede se uno dei nodi si spegne?</p>

## !Laboratorio di programmazione

### Gli orologi di Lamport

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆</span> Simula tre processi con orologi di Lamport e ricostruisci un ordinamento totale degli eventi.</p>

```python
class Processo:
    def __init__(self, nome):
        self.nome, self.orologio, self.eventi = nome, 0, []

    def evento(self, descrizione):
        self.orologio += 1                                   # regola 1
        self.eventi.append((self.orologio, descrizione))
        return self.orologio

    def invia(self, descrizione):
        # regola 2: il messaggio porta il valore
        return self.evento(f"invia {descrizione}")

    def ricevi(self, marca, descrizione):
        self.orologio = max(self.orologio, marca)            # regola 3
        return self.evento(f"riceve {descrizione}")

P1, P2, P3 = Processo("P1"), Processo("P2"), Processo("P3")
P1.evento("a")
m1 = P1.invia("m1 a P2")
P3.evento("x")
P2.evento("b")
P2.ricevi(m1, "m1")
m2 = P2.invia("m2 a P3")
P3.ricevi(m2, "m2")
m3 = P3.invia("m3 a P1")
P1.evento("c")
P1.ricevi(m3, "m3")

for p in (P1, P2, P3):
    print(p.nome, "  ".join(f"[{t}] {d}" for t, d in p.eventi))

# ordinamento totale: per valore dell'orologio, a parità per nome del processo
tutti = sorted((t, p.nome, d) for p in (P1, P2, P3) for t, d in p.eventi)
print("ordine totale:", ", ".join(f"{n}:{d.split()[0]}{t}" for t, n, d in tutti))
```

L'output riproduce la figura del capitolo: P1 ha eventi con valori 1, 2, 3 e 7, P2 1, 3, 4, P3 1, 5, 6. Nota che l'evento «c» di P1 (valore 3) e la ricezione di m1 in P2 (valore 3) sono concorrenti: l'ordine totale li separa solo grazie al nome del processo, una convenzione arbitraria ma condivisa da tutti. Come estensione, aggiungi gli orologi vettoriali e una funzione che dica se due eventi sono ordinati o concorrenti.

### Hashing consistente

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Confronta quante chiavi si spostano aggiungendo un nodo con l'hash modulo <em>N</em> e con l'hashing consistente.</p>

```python
import bisect, hashlib

def h(valore: str) -> int:
    return int.from_bytes(hashlib.sha256(valore.encode()).digest()[:8], "big")

class Anello:
    def __init__(self, nodi, virtuali=100):
        self.virtuali = virtuali
        # coppie (hash, nodo) ordinate
        self.punti = []
        for n in nodi:
            self.aggiungi(n)

    def aggiungi(self, nodo):
        # ogni nodo occupa molte posizioni
        for i in range(self.virtuali):
            bisect.insort(self.punti, (h(f"{nodo}#{i}"), nodo))

    def nodo_per(self, chiave):
        i = bisect.bisect(self.punti, (h(chiave), ""))   # primo punto in senso orario
        return self.punti[i % len(self.punti)][1]

chiavi = [f"utente:{i}" for i in range(100_000)]
nodi = ["A", "B", "C", "D"]

# hash modulo N: da 4 a 5 nodi
prima = {k: nodi[h(k) % 4] for k in chiavi}
dopo = {k: (nodi + ["E"])[h(k) % 5] for k in chiavi}
spostate = sum(prima[k] != dopo[k] for k in chiavi)
print(f"modulo N:            spostate {spostate / len(chiavi):.1%} delle chiavi")

# hashing consistente: da 4 a 5 nodi
anello = Anello(nodi)
prima = {k: anello.nodo_per(k) for k in chiavi}
anello.aggiungi("E")
dopo = {k: anello.nodo_per(k) for k in chiavi}
spostate = sum(prima[k] != dopo[k] for k in chiavi)
quota = spostate / len(chiavi)
print(f"hashing consistente: spostate {quota:.1%} delle chiavi (ideale 20%)")
carico = {n: sum(v == n for v in dopo.values()) for n in nodi + ["E"]}
print("carico per nodo:", carico)
```

In una prova si spostano l'80% delle chiavi con il modulo e il 20,3% con l'hashing consistente, praticamente il minimo teorico di 1/5. Prova a ridurre i nodi virtuali a 1 e osserva come il carico diventa molto sbilanciato: è il motivo per cui esistono.

### MapReduce con le goroutine

<p class="esercizio"><span class="lang">Go</span><span class="liv">◆◆</span> Conta le parole di più documenti in parallelo: una goroutine per documento (map) e una somma finale (reduce), comunicando tramite un canale.</p>

```go
package main

import (
	"fmt"
	"sort"
	"strings"
	"sync"
	"unicode"
)

type coppia struct {
	parola string
	conta  int
}

// mappa conta le parole di un documento (fase map con combinazione locale)
func mappa(documento string) map[string]int {
	conteggi := map[string]int{}
	parole := strings.FieldsFunc(strings.ToLower(documento), func(r rune) bool {
		return !unicode.IsLetter(r)
	})
	for _, p := range parole {
		conteggi[p]++
	}
	return conteggi
}

func main() {
	documenti := []string{
		"Il sistema distribuito tollera i guasti dei nodi.",
		"Un nodo guasto non deve fermare il sistema.",
		"Il consenso richiede la maggioranza dei nodi.",
		"La maggioranza dei nodi decide, il sistema continua.",
	}

	risultati := make(chan map[string]int)
	var wg sync.WaitGroup
	for _, d := range documenti { // una goroutine per documento: i "mapper"
		wg.Add(1)
		go func(testo string) {
			defer wg.Done()
			risultati <- mappa(testo)
		}(d)
	}
	// chiude il canale quando tutti i mapper hanno finito
	go func() { wg.Wait(); close(risultati) }()

	totale := map[string]int{} // fase reduce: somma per parola
	for parziale := range risultati {
		for parola, n := range parziale {
			totale[parola] += n
		}
	}

	var elenco []coppia
	for p, n := range totale {
		elenco = append(elenco, coppia{p, n})
	}
	sort.Slice(elenco, func(i, j int) bool {
		if elenco[i].conta != elenco[j].conta {
			return elenco[i].conta > elenco[j].conta
		}
		return elenco[i].parola < elenco[j].parola
	})
	for _, c := range elenco[:6] {
		fmt.Printf("%-12s %d\n", c.parola, c.conta)
	}
}
```

Esegui con `go run .` dopo `go mod init conteggio` in una cartella dedicata. Go è stato progettato da Google proprio per i servizi di rete e distribuiti: le **goroutine** costano pochi kilobyte e se ne possono creare milioni, e i **canali** permettono di comunicare tra esse senza condividere memoria. Lo slogan del linguaggio è «non comunicare condividendo memoria; condividi memoria comunicando».

### Ritentativi e idempotenza

<p class="esercizio"><span class="lang">Java</span><span class="liv">◆◆</span> Simula un servizio di pagamento inaffidabile e un client che ritenta con backoff esponenziale e una chiave di idempotenza.</p>

```java
import java.util.*;
import java.util.concurrent.ThreadLocalRandom;

public class Pagamenti {
    /** Servizio inaffidabile: a volte fallisce, a volte la risposta va persa. */
    static final class ServizioRemoto {
        // chiave → ricevuta
        private final Map<String, String> giaEseguiti = new HashMap<>();
        private int addebiti = 0;

        String paga(String chiave, int centesimi) throws Exception {
            if (giaEseguiti.containsKey(chiave))                  // idempotenza
                return giaEseguiti.get(chiave);
            double caso = ThreadLocalRandom.current().nextDouble();
            if (caso < 0.4) throw new Exception("servizio non disponibile");
            addebiti++;
            String ricevuta = "ricevuta-" + addebiti + " (" + centesimi + " cent)";
            giaEseguiti.put(chiave, ricevuta);
            // eseguito, ma il client non lo sa
            if (caso < 0.7) throw new Exception("timeout: risposta persa");
            return ricevuta;
        }
    }

    static String conRitentativi(ServizioRemoto s, String chiave, int centesimi)
            throws InterruptedException {
        long attesa = 100;                                         // millisecondi
        for (int tentativo = 1; tentativo <= 8; tentativo++) {
            try {
                return s.paga(chiave, centesimi);
            } catch (Exception e) {
                long jitter = ThreadLocalRandom.current().nextLong(attesa / 2 + 1);
                long pausa = attesa / 2 + jitter;
                System.out.printf("  tentativo %d fallito (%s), riprovo tra %d ms%n",
                                  tentativo, e.getMessage(), pausa);
                // backoff esponenziale con jitter
                Thread.sleep(pausa);
                attesa = Math.min(attesa * 2, 5_000);
            }
        }
        throw new IllegalStateException("pagamento non riuscito dopo 8 tentativi");
    }

    public static void main(String[] args) throws InterruptedException {
        ServizioRemoto servizio = new ServizioRemoto();
        // una chiave per operazione logica
        String chiave = UUID.randomUUID().toString();
        System.out.println("pagamento, chiave " + chiave.substring(0, 8));
        System.out.println("esito: " + conRitentativi(servizio, chiave, 4990));
        System.out.println("addebiti reali: " + servizio.addebiti);   // sempre 1
    }
}
```

Esegui il programma più volte: a volte riesce subito, a volte dopo alcuni tentativi, ma gli addebiti reali sono sempre uno, anche quando il servizio ha eseguito il pagamento e la risposta si è persa. Togli il controllo su `giaEseguiti` e vedrai comparire addebiti doppi: è esattamente il bug che le chiavi di idempotenza prevengono nei sistemi di pagamento reali.

### Quorum di lettura e scrittura

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆</span> Simula un registro replicato su tre nodi e verifica la regola <em>R</em> + <em>W</em> > <em>N</em>.</p>

```javascript
// N repliche di un registro chiave-valore; ogni valore ha un numero di versione
const N = 3;
const repliche = Array.from({ length: N },
  () => ({ attiva: true, valore: null, versione: 0 }));

function scrivi(valore, versione, W) {
  let conferme = 0;
  for (const r of repliche) {
    if (!r.attiva) continue;
    r.valore = valore;
    r.versione = versione;
    if (++conferme === W) break;
  }
  return conferme >= W;                     // successo solo con W conferme
}

function leggi(R) {
  // il client contatta le repliche in un altro ordine, partendo dall'ultima
  const risposte = [...repliche].reverse().filter((r) => r.attiva).slice(0, R);
  if (risposte.length < R) return "errore: quorum di lettura non raggiunto";
  const ultima = risposte.reduce((a, b) => (b.versione > a.versione ? b : a));
  return `${ultima.valore} (v${ultima.versione})`;
}

for (const [W, R] of [[1, 1], [2, 2]]) {
  for (const r of repliche)
    Object.assign(r, { attiva: true, valore: "vecchio", versione: 1 });
  scrivi("nuovo", 2, W);
  console.log(`W=${W} R=${R} (R+W ${R + W > N ? ">" : "<="} N): letto ${leggi(R)}`);
}

// una replica guasta: con W=2, R=2 si continua
repliche[0].attiva = false;
console.log("una replica guasta:", scrivi("ultimo", 3, 2), leggi(2));
repliche[1].attiva = false;                 // due repliche guaste: niente quorum
console.log("due repliche guaste:", scrivi("perso", 4, 2), leggi(2));
```

Con *W* = *R* = 1 la lettura può restituire il valore vecchio; con *W* = *R* = 2 vede sempre quello nuovo. Nota un dettaglio realistico: quando la scrittura fallisce per mancanza di quorum, una replica ha comunque ricevuto il nuovo valore. I sistemi reali devono gestire queste scritture parziali, per esempio con la riparazione in lettura (*read repair*) o con processi che riallineano le repliche in background.

### Container dalla riga di comando

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆</span> I comandi fondamentali di Docker e Kubernetes.</p>

```bash
# costruisce l'immagine dal Dockerfile
docker build -t registro-voti:1.0 .
docker run -d --name api -p 8000:8000 --read-only --cap-drop ALL registro-voti:1.0
docker ps                                        # container in esecuzione
docker logs -f api                               # log del container
docker image history registro-voti:1.0           # strati dell'immagine
kubectl apply -f deployment.yaml                 # applica lo stato desiderato
kubectl get pods -o wide                         # pod e nodi su cui girano
kubectl scale deployment registro-voti --replicas=5
kubectl rollout status deployment/registro-voti  # avanzamento di un aggiornamento
kubectl describe pod <nome-del-pod>              # eventi e motivi di un errore
```

## !Progetto del capitolo

!!! progetto "Progetto: un archivio chiave-valore distribuito"
    **Obiettivo.** Realizzare in Python (o in Go) un piccolo archivio chiave-valore distribuito su più processi, per sperimentare partizionamento, replicazione, guasti e coerenza.

    **Specifica minima.**

    1. Ogni nodo è un processo con una piccola API HTTP (`GET`, `PUT`, `DELETE /chiavi/<chiave>`) e un archivio in memoria con numero di versione per chiave.
    2. Le chiavi sono distribuite tra i nodi con l'hashing consistente e nodi virtuali; ogni chiave è replicata sui primi *N* = 3 nodi distinti dell'anello.
    3. Scritture e letture con quorum configurabili (*W*, *R*); in lettura vince la versione più alta.
    4. Un client a riga di comando che può contattare qualsiasi nodo, il quale inoltra la richiesta ai nodi giusti.
    5. Uno script che avvii cinque nodi, inserisca diecimila chiavi, spenga un nodo e verifichi che tutte le chiavi siano ancora leggibili.
    6. Misure di latenza per diverse combinazioni di *R* e *W*.

    **Estensioni.** Aggiunta di un nodo con trasferimento delle chiavi; riparazione in lettura; orologi vettoriali per riconoscere le scritture concorrenti; esecuzione dei nodi in container con Docker Compose.

    **Collegamento con la sicurezza.** Proteggere la comunicazione tra i nodi con TLS reciproco e un'autorità di certificazione interna, e spiegare che cosa potrebbe fare un nodo malevolo all'interno del cluster.

    **Valutazione suggerita.** Correttezza di partizionamento e replicazione (35%), tolleranza ai guasti dimostrata (25%), misure e relazione (25%), qualità del codice (15%).

## !Soluzioni degli esercizi di teoria

1. Nell'ordine: «la rete è affidabile» (e «la latenza è zero»); «la banda è infinita»; «la rete è sicura».
2. P1: evento locale 1, invio 2. P2: eventi locali 1, 2, 3; ricezione max(3, 2) + 1 = 4; invio 5. P1: ricezione max(2, 5) + 1 = 6.
3. [2, 1, 0] e [1, 2, 0] sono concorrenti: ciascuno ha una componente maggiore dell'altro. [1, 1, 0] precede [2, 1, 3], perché ogni componente è minore o uguale e almeno una è minore.
4. 1, 1 e 2. Con 4 nodi la maggioranza è 3: si tollera comunque un solo guasto, ma si paga un nodo in più e una maggioranza più grande da raggiungere.
5. 3 · 2 + 1 = 7 nodi.
6. Ottimizzata per le letture: *W* = 5, *R* = 1 (letture velocissime, ma una scrittura fallisce se anche un solo nodo è guasto). Equilibrata: *W* = 3, *R* = 3, che tollera 2 guasti sia in lettura sia in scrittura.
7. La banca deve preferire la coerenza: sul lato della partizione senza maggioranza è meglio rifiutare un'operazione che autorizzare due prelievi dello stesso denaro (sistema CP). Il contatore delle visualizzazioni può continuare a contare ovunque e riconciliare dopo (AP).
8. Con il modulo circa 10/11 ≈ 91% delle chiavi; con l'hashing consistente circa 1/11 ≈ 9%.
9. Idempotenti: impostare l'indirizzo, cancellare l'ordine 123, impostare la quantità a 3. Non idempotenti: aggiungere al carrello (ogni ripetizione aggiunge un prodotto) e inviare un'email (ogni ripetizione ne invia un'altra), a meno di usare chiavi di idempotenza.
10. I partecipanti restano bloccati, con le risorse riservate. Chi ha votato sì non sa se gli altri hanno votato sì (quindi se la decisione è commit) o se qualcuno ha votato no o il coordinatore ha deciso abort: decidendo da solo rischierebbe di contraddire la decisione globale.
11. Servizi in serie: 0,9995³ ≈ 0,99850. Database: 1 − 0,005² = 0,999975. Totale ≈ 0,99848, cioè circa 13,4 ore di fermo all'anno: i servizi in serie pesano molto più del database replicato.
12. IaaS: il cliente. PaaS e SaaS: il fornitore. I permessi degli utenti e l'accesso ai dati restano sempre responsabilità del cliente.
13. Revocare o disattivare subito la chiave (non basta cancellare il file: la cronologia del repository e le copie automatiche la conservano); crearne una nuova con i soli permessi necessari; controllare nei log del cloud che cosa è stato fatto con la chiave esposta (risorse create, dati letti, nuove identità); eliminare ciò che è stato creato da altri; rimuovere la chiave dalla cronologia del repository; introdurre controlli automatici dei segreti prima dei commit e l'uso di un gestore di segreti.
14. Il controller di Kubernetes rileva che le repliche attive sono due invece di tre e crea un nuovo pod su uno dei nodi rimasti, se ha risorse sufficienti; il service smette di inviare traffico al pod perduto.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 18 ore: concetti e tempo (3 ore), guasti e consenso (4 ore), replicazione, coerenza e partizionamento (4 ore), comunicazione (2 ore), container e cloud (3 ore), affidabilità e sicurezza (2 ore).
    - **Giochi di ruolo**: il consenso si capisce benissimo facendolo vivere. Cinque studenti sono i nodi di un cluster Raft e si scambiano bigliettini; uno fa da "rete" e può ritardarli o perderli, e si cronometra quanto serve per eleggere un leader. Il sito *The Secret Lives of Data* mostra Raft con un'animazione molto chiara.
    - **Laboratorio**: con Docker installato nel laboratorio si possono avviare più istanze di un servizio e un bilanciatore, poi spegnere un container e osservare che cosa succede. Strumenti come kind o minikube creano un piccolo cluster Kubernetes su un solo computer.
    - **Incidenti reali**: i rapporti post-mortem pubblicati dai grandi fornitori (Amazon, Google, Cloudflare, GitHub) sono materiale didattico straordinario; leggerne uno in classe e ricostruire la catena di cause insegna più di molte definizioni.
    - **Errori comuni**: pensare che i timeout risolvano il problema di sapere se un nodo è guasto; credere che "esattamente una volta" sia garantito dalla rete; confondere la C di CAP con la C delle proprietà ACID; pensare che "nel cloud" significhi "al sicuro".
    - **Verifica**: esercizi 2–6, 8, 11 e 12 per lo scritto; 7, 9, 10, 13 e 14 per l'orale.

## !Letture consigliate

- M. Kleppmann, *Designing Data-Intensive Applications*, O'Reilly (2ª edizione con C. Riccomini). Il libro più chiaro su replicazione, coerenza, partizionamento e sistemi di dati.
- M. van Steen, A. S. Tanenbaum, *Distributed Systems*, 4ª edizione, disponibile gratuitamente sul sito degli autori.
- B. Beyer, C. Jones, J. Petoff, N. R. Murphy (a cura di), *Site Reliability Engineering*, O'Reilly, disponibile gratuitamente online. Come Google gestisce l'affidabilità dei propri servizi.
- B. Burns, J. Beda, K. Hightower, L. Evenson, *Kubernetes: Up and Running*, 3ª edizione, O'Reilly.
- D. Ongaro, J. Ousterhout, «In Search of an Understandable Consensus Algorithm», USENIX ATC, 2014: l'articolo di Raft, leggibile anche dagli studenti.
- NIST, *SP 800-145: The NIST Definition of Cloud Computing* e *SP 800-190: Application Container Security Guide*.

