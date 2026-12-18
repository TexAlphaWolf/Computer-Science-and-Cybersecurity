<p class="lead">L'informatica cambia in fretta, e chi la studia o la insegna deve saper distinguere le tecnologie destinate a durare da quelle che resteranno promesse. Questo capitolo ne affronta una in profondità, il calcolo quantistico, perché anche prima di funzionare su larga scala ha già una conseguenza concreta: la crittografia a chiave pubblica che protegge Internet va sostituita, e la sostituzione è cominciata. Vedremo che cosa sono i qubit, le porte e i circuiti quantistici, come funzionano gli algoritmi di Grover e di Shor, perché costruire un computer quantistico è così difficile e a che punto è la tecnologia, e poi la crittografia post-quantistica, con i nuovi standard e la migrazione in corso. L'ultima parte presenta altre tecnologie emergenti che riguardano la sicurezza, come il calcolo su dati cifrati e le nuove architetture, e propone un metodo per valutare le novità senza farsi trascinare dall'entusiasmo né liquidarle troppo in fretta.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - descrivere qubit, sovrapposizione, entanglement e misura, e simulare piccoli circuiti quantistici;
    - spiegare che cosa fanno gli algoritmi di Grover e di Shor e quali conseguenze hanno per la crittografia;
    - riconoscere le principali tecnologie per costruire computer quantistici e il ruolo della correzione degli errori;
    - spiegare la minaccia "raccogli ora, decifra dopo" e pianificare una migrazione verso la crittografia post-quantistica;
    - usare gli algoritmi standard ML-KEM e ML-DSA e uno scambio di chiavi ibrido;
    - descrivere crittografia omomorfa, calcolo confidenziale e prove a conoscenza zero, e valutare criticamente una tecnologia emergente.

## Il calcolo quantistico

### Un altro modo di calcolare

Nel 1981 Richard Feynman osservò che simulare un sistema quantistico con un calcolatore ordinario richiede risorse che crescono in modo esponenziale con le sue dimensioni, e propose di usare per il calcolo sistemi che seguono essi stessi le leggi della meccanica quantistica. Per descrivere lo stato di 50 particelle quantistiche a due livelli servono 2<sup>50</sup> numeri complessi, circa sedici milioni di gigabyte; con 300 particelle il numero supera quello degli atomi dell'universo osservabile. Nel 1985 David Deutsch definì la **macchina di Turing quantistica**, e negli anni Novanta arrivarono i primi algoritmi che mostravano un vantaggio su problemi utili. Un computer quantistico non è un calcolatore più veloce in generale: è un dispositivo diverso, molto più rapido per alcuni problemi specifici e inutile per quasi tutti gli altri, che con ogni probabilità resterà un acceleratore affiancato ai calcolatori classici, come oggi le GPU.

### Qubit, sovrapposizione e misura

Un bit classico vale 0 oppure 1. Un **qubit** può trovarsi in una **sovrapposizione** dei due stati, scritta |ψ⟩ = α|0⟩ + β|1⟩, dove α e β sono numeri complessi chiamati **ampiezze**, con |α|<sup>2</sup> + |β|<sup>2</sup> = 1. Le ampiezze non si possono leggere: la **misura** di un qubit dà 0 con probabilità |α|<sup>2</sup> e 1 con probabilità |β|<sup>2</sup>, e dopo la misura il qubit resta nello stato osservato, perdendo la sovrapposizione. Un sistema di n qubit ha 2<sup>n</sup> ampiezze, una per ogni sequenza di n bit, ed è questa crescita esponenziale a renderlo potente e difficile da simulare. Una conseguenza importante delle leggi quantistiche è il **teorema di non clonazione**: è impossibile copiare uno stato quantistico sconosciuto. Lo sfrutta la distribuzione quantistica delle chiavi, discussa più avanti, e complica la correzione degli errori, che non può semplicemente fare copie di riserva.

Fisicamente un qubit può essere un circuito superconduttore raffreddato vicino allo zero assoluto, un singolo ione o atomo intrappolato da campi elettrici o laser, un fotone o lo spin di un elettrone. In tutti i casi è estremamente fragile: qualsiasi interazione con l'ambiente, una vibrazione, un fotone vagante, una fluttuazione di temperatura, ne altera lo stato, un fenomeno chiamato **decoerenza**.

### Porte e circuiti

Un algoritmo quantistico si descrive come un **circuito**: i qubit sono fili orizzontali e le **porte** sono trasformazioni applicate in sequenza, come nei circuiti logici del capitolo 1. A differenza di quelle classiche, le porte quantistiche sono matrici **unitarie**, quindi sempre reversibili. La porta X scambia |0⟩ e |1⟩, come un NOT; la porta Z cambia il segno dell'ampiezza di |1⟩; la porta di **Hadamard** H trasforma |0⟩ nella sovrapposizione equilibrata (|0⟩ + |1⟩)/√2. La porta a due qubit **CNOT** inverte il secondo qubit se il primo vale 1. Combinando H e CNOT si ottiene uno **stato di Bell**, il più semplice esempio di **entanglement**.

<figure>
<img src="fig/c42_circuito.svg" alt="">
<figcaption>Figura – Il circuito che prepara uno stato di Bell. Sotto i fili, lo stato dei due qubit dopo ogni passo.</figcaption>
</figure>

Nello stato (|00⟩ + |11⟩)/√2 i due qubit non hanno singolarmente un valore definito, ma i loro risultati sono perfettamente correlati: se il primo dà 0 anche il secondo dà 0, se il primo dà 1 anche il secondo dà 1, anche se nel frattempo sono stati allontanati. L'entanglement non permette di trasmettere informazione più veloce della luce, perché ciascun risultato preso da solo è casuale; è però una risorsa essenziale per gli algoritmi, la correzione degli errori e la crittografia quantistica. Bastano poche porte, per esempio H, CNOT e una rotazione di fase chiamata T, per approssimare qualsiasi trasformazione: sono un insieme **universale**, come NAND per la logica classica. Il laboratorio costruisce un simulatore che rappresenta lo stato come un vettore di 2<sup>n</sup> ampiezze e applica le porte come moltiplicazioni di matrici: funziona finché n resta piccolo, e la sua memoria che raddoppia a ogni qubit mostra perché i computer quantistici interessano.

## Algoritmi quantistici

### Interferenza, non parallelismo

Si legge spesso che un computer quantistico "prova tutte le soluzioni in parallelo". È un'immagine sbagliata: anche se il registro contiene una sovrapposizione di tutti i possibili valori, la misura ne restituisce uno solo, a caso. Un algoritmo quantistico funziona invece per **interferenza**: le ampiezze, che possono essere negative o complesse, si sommano come onde, e l'algoritmo è costruito in modo che le ampiezze delle risposte sbagliate si cancellino e quelle della risposta giusta si rinforzino, così che la misura la restituisca con alta probabilità. Trovare questa struttura è difficile, ed è il motivo per cui si conoscono pochi algoritmi quantistici con un vantaggio importante.

La teoria della complessità (capitolo 5) descrive i problemi risolvibili efficientemente da un computer quantistico con la classe **BQP**. Si sa che contiene P e problemi che si ritengono fuori da P, come la fattorizzazione; non si ritiene invece che contenga i problemi NP-completi: un computer quantistico non risolverebbe in tempo polinomiale il problema del commesso viaggiatore.

### L'algoritmo di Grover

Nel 1996 Lov Grover trovò un algoritmo per cercare un elemento in un insieme non ordinato di N elementi con circa (π/4)√N interrogazioni, invece delle N/2 in media di una ricerca classica. Si parte dalla sovrapposizione uniforme di tutti gli elementi; a ogni iterazione un **oracolo** cambia il segno dell'ampiezza dell'elemento cercato e un'operazione di **diffusione** riflette tutte le ampiezze attorno alla loro media, così che quella dell'elemento cercato cresce un po' alla volta. Il numero di iterazioni va scelto con cura: andando oltre il punto giusto la probabilità torna a scendere, come mostrano la figura e il laboratorio.

<figure>
<img src="fig/c42_grover.svg" alt="">
<figcaption>Figura – Probabilità di trovare l'elemento cercato in funzione del numero di iterazioni di Grover. Con 8 elementi il massimo si raggiunge dopo 2 iterazioni, con 64 dopo 6: la crescita è come la radice quadrata di N.</figcaption>
</figure>

Il vantaggio di Grover è quadratico, non esponenziale, ma vale per qualsiasi ricerca, compresa quella della chiave di un cifrario simmetrico: una chiave di 128 bit richiederebbe circa 2<sup>64</sup> iterazioni. In pratica la minaccia è modesta, perché le iterazioni sono sequenziali, ciascuna richiede un circuito enorme e l'algoritmo si parallelizza male; per prudenza, però, per i dati che devono restare riservati a lungo si preferiscono chiavi di 256 bit, come AES-256, e funzioni hash con uscite di almeno 256 bit (capitolo 27).

### L'algoritmo di Shor

Nel 1994 Peter Shor dimostrò che un computer quantistico può **fattorizzare** un intero e calcolare il **logaritmo discreto** in tempo polinomiale. Sono esattamente i problemi su cui si basano RSA, Diffie-Hellman e la crittografia su curve ellittiche, cioè quasi tutta la crittografia a chiave pubblica in uso (capitolo 27). L'idea è ridurre la fattorizzazione alla ricerca di un **periodo**. Per fattorizzare N si sceglie a caso un numero a e si cerca il più piccolo r tale che a<sup>r</sup> mod N = 1. Se r è pari, i numeri a<sup>r/2</sup> − 1 e a<sup>r/2</sup> + 1 hanno quasi sempre un fattore in comune con N, che si trova con l'algoritmo di Euclide. Per N = 15 e a = 7 le potenze modulo 15 sono 7, 4, 13, 1, quindi r = 4; 7<sup>2</sup> = 49, e MCD(48, 15) = 3, MCD(50, 15) = 5. Classicamente trovare il periodo richiede un tempo esponenziale nel numero di cifre di N; il computer quantistico lo trova con la **trasformata di Fourier quantistica**, che fa interferire le ampiezze in modo da far emergere la periodicità.

Le risorse necessarie per rompere una chiave RSA di 2048 bit sono state stimate più volte, e scendono man mano che gli algoritmi migliorano: nel 2019 Craig Gidney e Martin Ekerå stimavano 20 milioni di qubit fisici per otto ore; nel 2025 Gidney ha mostrato che ne basterebbero meno di un milione, lavorando per meno di una settimana, con ipotesi realistiche sulla qualità dei qubit. I computer esistenti ne hanno qualche centinaio o qualche migliaio, e di qualità inferiore: la distanza è ancora grande, ma si riduce da entrambi i lati.

### Altre applicazioni

L'applicazione più naturale resta quella immaginata da Feynman, la **simulazione** di sistemi quantistici: molecole per i farmaci e la chimica, materiali, catalizzatori, batterie. Sono in studio anche algoritmi per l'ottimizzazione e l'apprendimento automatico, ma per la maggior parte non è dimostrato un vantaggio rispetto ai migliori algoritmi classici, che spesso migliorano proprio in risposta alle affermazioni di vantaggio quantistico. Diffidare dei titoli che promettono rivoluzioni immediate non significa ignorare il campo, ma chiedere sempre su quale problema, rispetto a quale algoritmo classico e con quale verifica indipendente.

## Costruire un computer quantistico

### Le tecnologie

Diverse tecnologie competono, ciascuna con vantaggi e problemi. I **circuiti superconduttori**, usati da Google e IBM, sono veloci e si fabbricano con tecniche simili a quelle dei chip, ma vanno raffreddati a circa un centesimo di grado sopra lo zero assoluto in grandi criostati, e i qubit comunicano solo con i vicini. Gli **ioni intrappolati**, usati da Quantinuum e IonQ, hanno qubit identici per natura e fedeltà molto alte, ma operazioni più lente; il sistema Helios di Quantinuum, presentato nel novembre 2025, ha 98 qubit. Gli **atomi neutri** tenuti da pinzette ottiche, usati da QuEra, Pasqal e Atom Computing, permettono di disporre e spostare migliaia di qubit. I sistemi **fotonici**, come quelli di PsiQuantum, lavorano a temperatura più alta e si integrano con le fibre ottiche. Microsoft punta su qubit **topologici**, intrinsecamente protetti dagli errori, e nel febbraio 2025 ha presentato il chip Majorana 1, la cui interpretazione è però ancora discussa dalla comunità scientifica.

### La correzione degli errori

Nei sistemi migliori una porta a due qubit sbaglia circa una volta su mille, mentre un algoritmo come quello di Shor richiede miliardi di operazioni. Le stesse idee della ridondanza del capitolo 41 vengono quindi trasportate nel mondo quantistico, con una difficoltà in più: non si possono copiare i qubit né leggerli senza distruggerne lo stato. I **codici di correzione quantistici**, come il **codice di superficie**, distribuiscono l'informazione di un **qubit logico** su molti **qubit fisici** e misurano solo delle relazioni di parità tra di essi, che rivelano gli errori senza rivelare i dati. Il **teorema della soglia** garantisce che, se l'errore dei qubit fisici è sotto una certa soglia, aggiungendo qubit fisici l'errore del qubit logico diminuisce quanto si vuole.

Per anni gli esperimenti sono rimasti sopra la soglia: aggiungere qubit peggiorava le cose. Nel dicembre 2024 Google ha mostrato con il processore Willow, di 105 qubit, che l'errore logico si dimezza a ogni aumento delle dimensioni del codice, il primo chiaro risultato **sotto soglia**; nell'ottobre 2025 lo stesso gruppo ha presentato l'algoritmo Quantum Echoes come primo vantaggio quantistico **verificabile** su un problema di fisica. Nel 2025 e nel 2026 diversi gruppi hanno dimostrato decine di qubit logici, e IBM ha annunciato per il 2029 Starling, un sistema tollerante ai guasti con 200 qubit logici capace di cento milioni di operazioni. John Preskill ha chiamato **NISQ** (*Noisy Intermediate-Scale Quantum*) l'era attuale di macchine rumorose e di medie dimensioni. Le tabelle di marcia delle aziende vanno lette con cautela, distinguendo i risultati pubblicati e verificati dagli annunci; per la sicurezza, però, ciò che conta non è sapere esattamente quando arriverà un computer capace di eseguire Shor, ma che i dati cifrati oggi potrebbero dover restare riservati anche dopo quella data.

## La crittografia post-quantistica

### La minaccia

Un computer quantistico capace di eseguire l'algoritmo di Shor su chiavi reali, chiamato talvolta *cryptographically relevant quantum computer*, romperebbe RSA, Diffie-Hellman e le curve ellittiche, cioè lo scambio di chiavi di TLS, SSH e delle VPN, le firme dei certificati, del codice e dei documenti. La crittografia simmetrica e le funzioni hash resisterebbero, con chiavi e uscite di dimensioni adeguate. Il problema è urgente anche se quel computer ancora non esiste, per due motivi. Il primo è la strategia **"raccogli ora, decifra dopo"** (*harvest now, decrypt later*): un avversario può registrare oggi il traffico cifrato e conservarlo finché non potrà decifrarlo. Il secondo è che cambiare la crittografia di un'organizzazione richiede anni. Michele Mosca ha riassunto il ragionamento in una disuguaglianza: se x è il tempo per cui i dati devono restare riservati, y il tempo necessario a migrare e z il tempo prima che arrivi un computer quantistico capace, quando x + y > z si è già in ritardo.

<figure>
<img src="fig/c42_mosca.svg" alt="">
<figcaption>Figura – La disuguaglianza di Mosca con numeri di esempio. Se z è incerto, la sola scelta prudente è ridurre y cominciando subito.</figcaption>
</figure>

### I nuovi standard

Nel 2016 il NIST statunitense avviò una competizione pubblica, simile a quella che aveva prodotto AES, per scegliere algoritmi a chiave pubblica resistenti ai computer quantistici ma eseguibili sui calcolatori di oggi, la **crittografia post-quantistica** (PQC). Il 13 agosto 2024 ha pubblicato i primi tre standard:

| Standard | Nome | Uso | Basato su |
|---|---|---|---|
| FIPS 203 | ML-KEM (già Kyber) | incapsulamento di chiavi | reticoli (Module-LWE) |
| FIPS 204 | ML-DSA (già Dilithium) | firma digitale | reticoli |
| FIPS 205 | SLH-DSA (già SPHINCS+) | firma digitale | solo funzioni hash |

Un quarto standard di firma, FN-DSA (già Falcon), con firme più compatte, è in preparazione come FIPS 206; nel marzo 2025 il NIST ha scelto anche **HQC**, un incapsulamento di chiavi basato sui codici correttori d'errore, come alternativa a ML-KEM nel caso in cui i reticoli rivelassero una debolezza. Al posto dello scambio Diffie-Hellman si usa un **KEM** (*Key Encapsulation Mechanism*): chi possiede la chiave pubblica genera un segreto casuale e lo "incapsula" in un messaggio che solo il possessore della chiave privata può aprire.

Gli algoritmi su **reticoli** si basano sul problema **Learning With Errors** (LWE), proposto da Oded Regev nel 2005: dato un sistema di equazioni lineari modulo q in cui a ogni risultato è stato aggiunto un piccolo errore casuale, trovare l'incognita. Senza errori il sistema si risolverebbe con l'eliminazione di Gauss; con gli errori il problema è ritenuto difficile anche per i computer quantistici, ed è legato a problemi geometrici sui reticoli studiati da decenni. Il laboratorio realizza una versione giocattolo dello schema di Regev. Il prezzo della sicurezza post-quantistica sono dimensioni maggiori: una chiave pubblica ML-KEM-768 occupa 1184 byte contro i 32 di X25519, una firma ML-DSA-65 3309 byte contro i 64 di Ed25519, mentre i tempi di calcolo sono simili o migliori.

La storia della competizione insegna prudenza. Nel 2022, quando erano tra i candidati finali o alternativi, due algoritmi sono stati rotti con calcolatori ordinari: lo schema di firma Rainbow in un fine settimana con un portatile e lo scambio di chiavi SIKE, basato sulle isogenie di curve ellittiche, in circa un'ora su un singolo core. Per questo nella fase di transizione si usano schemi **ibridi**, che combinano un algoritmo classico collaudato e uno post-quantistico, così che la sicurezza resti finché almeno uno dei due non è rotto, e si progetta per la **agilità crittografica**, cioè la capacità di sostituire un algoritmo senza riscrivere i sistemi.

### La migrazione

La migrazione è già cominciata dove è più facile: lo scambio di chiavi di TLS 1.3. Lo schema ibrido **X25519MLKEM768**, che combina X25519 e ML-KEM-768, è attivo in modo predefinito nelle versioni recenti dei principali browser e dei sistemi operativi Apple, e alla fine di ottobre 2025 proteggeva già oltre metà del traffico generato da persone verso la rete di Cloudflare. OpenSSH usa uno scambio ibrido in modo predefinito già dalla versione 9.0 del 2022, e dalla 10.0 del 2025 quello con ML-KEM. Più lenta è la migrazione delle **firme** e dei certificati, perché coinvolge le autorità di certificazione, i browser e milioni di dispositivi, e perché firme di qualche kilobyte pesano su protocolli progettati per firme di poche decine di byte: i primi certificati post-quantistici sono attesi tra il 2026 e il 2027. Per le firme la minaccia è meno immediata, perché una firma va falsificata quando è ancora valida, non anni dopo; fanno eccezione le radici di fiducia di lunga durata, come quelle che firmano gli aggiornamenti del firmware di dispositivi che resteranno in servizio per decenni.

Per un'organizzazione la migrazione comincia con l'**inventario crittografico**: dove si usa la crittografia a chiave pubblica, con quali algoritmi, librerie, protocolli e fornitori, e quanto devono durare i dati protetti; un formato emergente per descriverlo è il CBOM (*Cryptography Bill of Materials*), analogo allo SBOM del capitolo 36. Seguono la scelta delle priorità, partendo dai dati riservati a lungo termine e dai sistemi più difficili da aggiornare, le richieste ai fornitori e i test, perché chiavi e messaggi più grandi possono rompere apparati di rete, dispositivi con poca memoria e protocolli con limiti di dimensione. La tabella di marcia coordinata dell'Unione Europea, pubblicata il 23 giugno 2025, chiede agli Stati membri di avviare la transizione entro la fine del 2026, di proteggere i casi ad alto rischio, come le infrastrutture critiche, entro la fine del 2030 e di completare la migrazione per quanto possibile entro il 2035; scadenze simili valgono negli Stati Uniti.

Un approccio diverso è la **distribuzione quantistica delle chiavi** (QKD), che usa le proprietà dei fotoni per accorgersi di qualsiasi intercettazione. La sua sicurezza non dipende da ipotesi matematiche, ma richiede collegamenti in fibra o satellitari dedicati, ha portata limitata, ha bisogno comunque di autenticazione classica e le realizzazioni pratiche hanno avuto vulnerabilità dovute all'hardware. Le agenzie di sicurezza europee e statunitensi considerano la crittografia post-quantistica la soluzione principale e la QKD un complemento per usi particolari; l'Unione Europea sta costruendo una propria infrastruttura di comunicazione quantistica, EuroQCI.

## Oltre il quantistico

### Calcolare su dati che non si vedono

Una famiglia di tecniche crittografiche permette di elaborare dati senza conoscerli, con conseguenze importanti per la privacy (capitolo 38) e per il cloud. La **crittografia omomorfa** permette di eseguire calcoli direttamente sui dati cifrati: il risultato, decifrato, è quello che si sarebbe ottenuto sui dati in chiaro. Gli schemi parziali, come quello di Paillier del laboratorio, permettono una sola operazione, per esempio la somma, e sono usati da decenni per il voto elettronico e le statistiche aggregate; nel 2009 Craig Gentry ha mostrato il primo schema **completamente omomorfo**, che permette qualsiasi calcolo, oggi utilizzabile per alcune applicazioni ma ancora da centinaia a milioni di volte più lento del calcolo in chiaro. Il **calcolo multiparte sicuro** permette a più soggetti di calcolare una funzione dei loro dati senza rivelarli l'uno all'altro, per esempio confrontare liste di clienti o stimare il rischio senza mettere in comune i dati. Le **prove a conoscenza zero** permettono di dimostrare che un'affermazione è vera senza rivelare altro: per esempio di essere maggiorenni senza rivelare la data di nascita, un'applicazione studiata per i portafogli europei di identità digitale.

Il **calcolo confidenziale** affronta lo stesso problema con l'hardware: un **ambiente di esecuzione fidato** (TEE), come Intel TDX, AMD SEV-SNP o Arm CCA, esegue un programma o un'intera macchina virtuale in memoria cifrata, inaccessibile anche al sistema operativo e al fornitore del cloud, e può dimostrare con un'**attestazione** firmata quale codice sta eseguendo. La fiducia si sposta dal fornitore del servizio al produttore del processore, e la storia degli attacchi a canale laterale contro queste tecnologie (capitolo 31) ricorda che anche l'hardware ha vulnerabilità.

### Nuove architetture

La legge di Moore rallenta e lo scaling di Dennard è finito da tempo (capitolo 1), quindi le prestazioni crescono soprattutto attraverso la specializzazione: GPU e acceleratori per l'intelligenza artificiale, chip composti da più **chiplet** collegati nello stesso contenitore, architetture aperte come **RISC-V**, che chiunque può realizzare senza licenze. Più lontani dalla diffusione sono i processori **neuromorfici**, che imitano i neuroni e comunicano con impulsi, con consumi molto bassi; il **calcolo in memoria**, che esegue le operazioni dove i dati sono conservati, evitando il trasferimento che limita le architetture di von Neumann; il **calcolo fotonico**, che usa la luce per le moltiplicazioni di matrici; l'archiviazione su **DNA**, con densità enormi ma tempi di scrittura e lettura ancora lunghissimi. Ogni nuova architettura porta anche nuove superfici d'attacco, come hanno insegnato Spectre e Meltdown per l'esecuzione speculativa: la sicurezza va considerata fin dal progetto, non aggiunta dopo.

### Valutare una tecnologia emergente

Le tecnologie nuove arrivano accompagnate da promesse esagerate e da scetticismo altrettanto esagerato; la società di analisi Gartner descrive questo andamento con il suo *hype cycle*, un picco di aspettative seguito da una delusione e poi da una lenta maturazione. Per valutare una novità servono alcune domande, utili anche in classe: quale problema risolve, e meglio di quale alternativa esistente; quali prove ci sono, pubblicate, ripetibili e verificate da gruppi indipendenti, distinte dai comunicati stampa; quali sono i costi, le dipendenze e i rischi, compresi quelli per la sicurezza e la privacy; quali sono i tempi realistici, e che cosa conviene fare subito comunque. Il calcolo quantistico è un buon esempio: le applicazioni rivoluzionarie possono essere lontane, ma la migrazione crittografica va fatta adesso, ed è un lavoro di inventario, ingegneria e organizzazione che usa competenze di tutto il libro.

## !Riepilogo

- Un qubit è una sovrapposizione di 0 e 1 con ampiezze complesse; la misura restituisce un solo risultato, con probabilità pari al quadrato del modulo dell'ampiezza, e lo stato non si può copiare.
- Le porte quantistiche sono trasformazioni unitarie e reversibili; H e CNOT creano sovrapposizione ed entanglement, e pochi tipi di porte bastano per qualsiasi calcolo.
- Gli algoritmi quantistici sfruttano l'interferenza, non un parallelismo che la misura renderebbe inutile; BQP non contiene, per quanto si sa, i problemi NP-completi.
- Grover cerca in √N passi e dimezza la sicurezza effettiva delle chiavi simmetriche; Shor fattorizza e calcola logaritmi discreti in tempo polinomiale, rompendo RSA, Diffie-Hellman e curve ellittiche.
- Superconduttori, ioni, atomi neutri, fotoni e qubit topologici competono; la correzione degli errori sotto soglia, mostrata nel 2024, è la strada verso i qubit logici e il calcolo tollerante ai guasti.
- "Raccogli ora, decifra dopo" e la disuguaglianza di Mosca rendono urgente la migrazione, anche senza una data certa.
- Gli standard NIST del 2024 sono ML-KEM, ML-DSA e SLH-DSA, con FN-DSA e HQC in arrivo; i reticoli e il problema LWE sono la base più diffusa; chiavi e firme sono più grandi.
- La migrazione procede con schemi ibridi (X25519MLKEM768 in TLS e SSH), inventario crittografico, priorità ai dati di lunga durata e agilità crittografica; l'UE chiede di cominciare entro il 2026 e di proteggere i sistemi ad alto rischio entro il 2030.
- Crittografia omomorfa, calcolo multiparte, prove a conoscenza zero e calcolo confidenziale permettono di elaborare dati senza esporli.
- Le tecnologie emergenti si valutano sulle prove verificabili, sulle alternative, sui rischi e sui tempi, non sugli annunci.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Perché per simulare 50 qubit servono circa 16 milioni di gigabyte? Quanto ne servirebbero per 51 qubit?</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Un qubit è nello stato (√3/2)|0⟩ + (1/2)|1⟩. Con quali probabilità la misura dà 0 e 1? In che stato resta il qubit dopo aver misurato 1?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Calcola lo stato ottenuto applicando H a |1⟩, e poi applicando di nuovo H. Che cosa mostra il risultato sull'interferenza?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Spiega perché l'affermazione "un computer quantistico prova tutte le soluzioni in parallelo" è fuorviante.</p>
<p class="esercizio"><span class="liv">◆</span> <b>5.</b> Che cosa significa che due qubit sono entangled? Perché l'entanglement non permette di comunicare più veloce della luce?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Quante iterazioni di Grover servono, all'incirca, per un milione di elementi? Che cosa succede se se ne eseguono il doppio?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Usa il procedimento di Shor, eseguito a mano, per fattorizzare N = 21 con a = 2.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Quali algoritmi crittografici in uso sono minacciati da Shor e quali da Grover? Che cosa si deve fare per ciascun gruppo?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Che cos'è un qubit logico? Perché la correzione degli errori quantistica è più difficile di quella classica, e che cosa afferma il teorema della soglia?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Applica la disuguaglianza di Mosca alle cartelle cliniche di un ospedale (riservatezza di 30 anni) e ai cookie di sessione di un negozio online. Quale sistema va migrato prima?</p>
<p class="esercizio"><span class="liv">◆</span> <b>11.</b> Che differenza c'è tra un KEM e uno scambio Diffie-Hellman? Quali sono i tre standard post-quantistici pubblicati dal NIST nel 2024 e a che cosa servono?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Perché nella transizione si usano schemi ibridi? Cita l'esempio della competizione NIST che lo giustifica.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Elenca le fasi di un piano di migrazione post-quantistica per un'azienda, indicando quali sistemi tratteresti per primi e quali problemi pratici ti aspetti.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> Confronta crittografia omomorfa, calcolo multiparte e calcolo confidenziale per un servizio cloud che analizza dati sanitari di più ospedali: chi deve fidarsi di chi in ciascun caso?</p>

## !Laboratorio di programmazione

I laboratori richiedono Python 3 con NumPy e la libreria `cryptography` (versione 46 o successiva, con gli algoritmi post-quantistici), un compilatore C e Node.js. Le parti casuali usano semi fissi dove serve la ripetibilità; i tempi misurati dipendono dal calcolatore.

### Un simulatore di circuiti quantistici

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Scrivi un simulatore a vettore di stato con le porte H, X e CNOT e la misura; prepara uno stato di Bell e realizza l'algoritmo di Grover su tre qubit, misurando la probabilità di successo al variare delle iterazioni.</p>

Lo stato di n qubit è un array NumPy di 2<sup>n</sup> numeri complessi. Per applicare una porta a un qubit lo si rimodella come un tensore con un asse per qubit e si moltiplica la matrice della porta lungo l'asse giusto. Nell'algoritmo di Grover l'oracolo cambia il segno dell'ampiezza cercata e la diffusione sostituisce ogni ampiezza a con 2m − a, dove m è la media.

```python
"""quantistico.py - un piccolo simulatore di circuiti quantistici a vettore di stato.
Uno stato di n qubit è un vettore di 2**n ampiezze complesse; ogni porta è una
trasformazione unitaria; la misura sceglie un risultato con probabilità |a|^2."""
import numpy as np

rng = np.random.default_rng(2026)
H = np.array([[1, 1], [1, -1]]) / np.sqrt(2)          # Hadamard
X = np.array([[0, 1], [1, 0]])                       # NOT quantistico


def porta(stato, u, q, n):
    """applica la porta u (2x2) al qubit q di uno stato di n qubit"""
    s = stato.reshape([2] * n)                        # un asse per qubit
    s = np.moveaxis(np.tensordot(u, s, axes=([1], [q])), 0, q)
    return s.reshape(-1)


def cnot(stato, c, t, n):
    """inverte il qubit t quando il qubit di controllo c vale 1"""
    s = stato.reshape([2] * n).copy()
    idx = [slice(None)] * n
    idx[c] = 1
    sub = s[tuple(idx)]
    asse = t if t < c else t - 1
    s[tuple(idx)] = np.flip(sub, axis=asse)
    return s.reshape(-1)


def misura(stato, n, colpi):
    p = np.abs(stato) ** 2
    esiti = rng.choice(len(p), size=colpi, p=p / p.sum())
    conta = np.bincount(esiti, minlength=len(p))
    return {format(i, f"0{n}b"): int(c) for i, c in enumerate(conta) if c}


def zero(n):
    s = np.zeros(2 ** n, dtype=complex)
    s[0] = 1
    return s


# 1. Stato di Bell: H sul primo qubit, poi CNOT -> (|00> + |11>)/sqrt(2)
s = cnot(porta(zero(2), H, 0, 2), 0, 1, 2)
print("stato di Bell, ampiezze:", np.round(s.real, 3) + 0.0)
print("1000 misure:", misura(s, 2, 1000), " (mai 01 o 10: qubit correlati)")

# 2. Algoritmo di Grover su 3 qubit: cerca l'elemento 101 fra 8
n, cercato = 3, 0b101
for iterazioni in range(4):
    s = zero(n)
    for q in range(n):
        s = porta(s, H, q, n)                         # sovrapposizione uniforme
    for _ in range(iterazioni):
        s[cercato] *= -1                              # oracolo: cambia il segno
        s = 2 * s.mean() - s                          # diffusione: inversione
    p = abs(s[cercato]) ** 2                          #   attorno alla media
    print(f"Grover, iterazioni {iterazioni}: P(101) = {p:.3f}",
          "   misure di 101 su 1000:", misura(s, n, 1000).get("101", 0))
```

```text
stato di Bell, ampiezze: [0.707 0.    0.    0.707]
1000 misure: {'00': 464, '11': 536}  (mai 01 o 10: qubit correlati)
Grover, iterazioni 0: P(101) = 0.125    misure di 101 su 1000: 138
Grover, iterazioni 1: P(101) = 0.781    misure di 101 su 1000: 780
Grover, iterazioni 2: P(101) = 0.945    misure di 101 su 1000: 945
Grover, iterazioni 3: P(101) = 0.330    misure di 101 su 1000: 356
```

Lo stato di Bell ha ampiezza 0,707 = 1/√2 su |00⟩ e |11⟩ e zero sugli altri: le mille misure danno solo 00 e 11, in proporzioni vicine al 50% come ci si aspetta da un risultato casuale. Grover porta la probabilità di trovare 101 dal 12,5% iniziale, quella di un tentativo a caso, al 94,5% dopo due iterazioni, come prevede la formula sin<sup>2</sup>((2k + 1)θ) con sin θ = 1/√8; alla terza iterazione la probabilità crolla, perché l'ampiezza ha superato il massimo e la rotazione continua oltre. Le misure simulate seguono le probabilità calcolate. Estensioni: aggiungere le porte Z e T e verificare che HZH = X; realizzare l'algoritmo di Deutsch-Jozsa; misurare il tempo e la memoria del simulatore al crescere dei qubit, fino al limite del proprio calcolatore.

### Learning With Errors

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆</span> Realizza una versione giocattolo dello schema di cifratura di Regev basato su LWE, cifra un messaggio bit per bit e osserva l'effetto dell'ampiezza dell'errore e di una chiave sbagliata.</p>

La chiave pubblica è formata da una matrice casuale A e dal vettore b = As + e mod q, dove s è il segreto ed e un vettore di piccoli errori. Per cifrare un bit si somma un sottoinsieme casuale di righe e, se il bit vale 1, si aggiunge q/2; chi conosce s toglie il contributo di A e ottiene la somma degli errori, più q/2 se il bit valeva 1. I parametri sono minuscoli rispetto a quelli di ML-KEM, che usa reticoli strutturati di dimensione 768 e una codifica più efficiente: il programma serve a capire l'idea, non a proteggere dati.

```c
/* lwe.c - cifratura giocattolo basata sul problema Learning With Errors (schema di
 * Regev), l'idea alla base di ML-KEM. Parametri minuscoli: solo per capire, NON
 * sicuro. Chiave pubblica: A (m x n) e b = A*s + e (mod q), con e piccolo errore. */
#include <stdio.h>
#include <stdint.h>
#include <string.h>

enum { N = 16, M = 64, Q = 3329 };
static uint64_t st = 0x9E3779B97F4A7C15ULL;
static uint32_t rnd(uint32_t k)                 /* xorshift64: intero in [0, k) */
{
    st ^= st << 13; st ^= st >> 7; st ^= st << 17;
    return (uint32_t)(st % k);
}
static int32_t A[M][N], b[M], s[N];

static void genera_chiavi(int rumore)
{
    for (int j = 0; j < N; j++) s[j] = rnd(Q);                  /* segreto */
    for (int i = 0; i < M; i++) {
        int64_t acc = 0;
        for (int j = 0; j < N; j++) {
            A[i][j] = rnd(Q);
            acc += (int64_t)A[i][j] * s[j];
        }
        int e = (int)rnd(2 * rumore + 1) - rumore;              /* errore piccolo */
        b[i] = (int32_t)(((acc + e) % Q + Q) % Q);
    }
}

/* cifra un bit: somma un sottoinsieme casuale di righe, aggiunge bit * q/2 */
static void cifra(int bit, int32_t u[N], int32_t *v)
{
    int64_t uu[N] = {0}, vv = 0;
    for (int i = 0; i < M; i++)
        if (rnd(2)) {
            for (int j = 0; j < N; j++) uu[j] += A[i][j];
            vv += b[i];
        }
    for (int j = 0; j < N; j++) u[j] = (int32_t)(uu[j] % Q);
    *v = (int32_t)((vv + bit * (Q / 2)) % Q);
}

/* decifra: v - <u, s> = somma degli errori + bit*q/2; vicino a q/2 vuol dire 1 */
static int decifra(const int32_t u[N], int32_t v, const int32_t chiave[N])
{
    int64_t acc = v;
    for (int j = 0; j < N; j++) acc -= (int64_t)u[j] * chiave[j];
    int32_t d = (int32_t)((acc % Q + Q) % Q);
    return d > Q / 4 && d < 3 * Q / 4;
}

static void prova(int rumore)
{
    const char *msg = "POST-QUANTUM";
    char letto[32] = {0}, falso[32] = {0};
    int32_t chiave_sbagliata[N];
    int errati = 0, bit = 0;
    genera_chiavi(rumore);
    for (int j = 0; j < N; j++) chiave_sbagliata[j] = rnd(Q);
    for (size_t c = 0; c < strlen(msg); c++)
        for (int k = 7; k >= 0; k--, bit++) {
            int32_t u[N], v;
            int x = (msg[c] >> k) & 1;
            cifra(x, u, &v);
            int y = decifra(u, v, s);
            errati += x != y;
            letto[c] |= (char)(y << k);
            falso[c] |= (char)(decifra(u, v, chiave_sbagliata) << k);
        }
    for (size_t c = 0; c < strlen(msg); c++) {
        if (falso[c] < 32 || falso[c] > 126) falso[c] = '.';
        if (letto[c] < 32 || letto[c] > 126) letto[c] = '.';
    }
    printf("errore fino a %3d: %2d bit sbagliati su %d -> \"%s\"\n",
           rumore, errati, bit, letto);
    printf("   con una chiave sbagliata:             \"%s\"\n", falso);
}

int main(void)
{
    printf("q = %d, n = %d, m = %d: si decifra se gli errori sommati restano"
           " sotto q/4 = %d\n", Q, N, M, Q / 4);
    prova(2);
    prova(40);
    prova(120);
    prova(300);
    return 0;
}
```

```text
q = 3329, n = 16, m = 64: si decifra se gli errori sommati restano sotto q/4 = 832
errore fino a   2:  0 bit sbagliati su 96 -> "POST-QUANTUM"
   con una chiave sbagliata:             "..2r=....N.."
errore fino a  40:  0 bit sbagliati su 96 -> "POST-QUANTUM"
   con una chiave sbagliata:             "...9DdS....."
errore fino a 120:  2 bit sbagliati su 96 -> "POQT,QUANTUM"
   con una chiave sbagliata:             ".J(.r.f@7.zb"
errore fino a 300: 40 bit sbagliati su 96 -> "..GU6!......"
   con una chiave sbagliata:             "..#[.R...R.."
```

Con errori piccoli il messaggio si decifra perfettamente, perché la somma di una trentina di errori resta lontana dalla soglia q/4. Con errori più grandi la somma la supera ogni tanto e compaiono bit sbagliati, fino a rendere il messaggio illeggibile. Chi usa la chiave sbagliata ottiene invece un risultato casuale in ogni caso. È il compromesso alla base di tutti gli schemi su reticoli: l'errore deve essere abbastanza grande da rendere difficile ricavare s da A e b, e abbastanza piccolo da permettere la decifratura; gli standard reali scelgono i parametri in modo che la probabilità di errore di decifratura sia trascurabile, inferiore a 2<sup>−164</sup> per ML-KEM-768. Estensioni: misurare la frequenza degli errori di decifratura al variare del rumore e confrontarla con una stima statistica; provare a ricavare s con l'eliminazione di Gauss quando l'errore è zero, e osservare perché non funziona con l'errore; cifrare più bit insieme.

### Algoritmi post-quantistici standard

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆</span> Confronta dimensioni e tempi di X25519 e ML-KEM-768 per lo scambio di chiavi e di Ed25519, ECDSA, RSA e ML-DSA-65 per le firme, poi realizza uno scambio di chiavi ibrido.</p>

La libreria `cryptography` offre ML-KEM e ML-DSA quando è compilata con una versione recente di OpenSSL o di BoringSSL, come nei pacchetti ufficiali recenti. Lo scambio ibrido concatena i due segreti e li passa a una funzione di derivazione delle chiavi, HKDF, come fa TLS 1.3 con X25519MLKEM768.

```python
"""pqc.py - crittografia classica e post-quantistica a confronto, con gli algoritmi
standard FIPS 203 (ML-KEM) e FIPS 204 (ML-DSA) della libreria cryptography.
Poi uno scambio di chiavi ibrido come X25519MLKEM768 di TLS 1.3."""
import time
from cryptography.hazmat.primitives import hashes, serialization
from cryptography.hazmat.primitives.asymmetric import ec, ed25519, mldsa, mlkem
from cryptography.hazmat.primitives.asymmetric import padding, rsa, x25519
from cryptography.hazmat.primitives.kdf.hkdf import HKDF

RAW = serialization.Encoding.Raw, serialization.PublicFormat.Raw
DER = serialization.Encoding.DER, serialization.PublicFormat.SubjectPublicKeyInfo


def ms(f, volte=200):
    """tempo mediano di f in millisecondi"""
    t = []
    for _ in range(volte):
        a = time.perf_counter()
        f()
        t.append(time.perf_counter() - a)
    return sorted(t)[volte // 2] * 1000


print("scambio di chiavi      chiave pubblica  messaggio   tempo (ms)")
k = x25519.X25519PrivateKey.generate()
pk = k.public_key().public_bytes(*RAW)


def scambio_x25519():                     # chiave effimera dell'altro + scambio
    k.exchange(x25519.X25519PrivateKey.generate().public_key())


print(f"X25519 (curve ellit.)  {len(pk):>8} byte  {len(pk):>6} byte"
      f"   {ms(scambio_x25519):.3f}")
k = mlkem.MLKEM768PrivateKey.generate()
pk = k.public_key().public_bytes(*RAW)
segreto, ct = k.public_key().encapsulate()


def scambio_mlkem():                      # incapsulamento + decapsulamento
    k.decapsulate(k.public_key().encapsulate()[1])


print(f"ML-KEM-768 (reticoli)  {len(pk):>8} byte  {len(ct):>6} byte"
      f"   {ms(scambio_mlkem):.3f}")

print("\nfirma                  chiave pubblica      firma   tempo (ms)")
doc = b"bollettino di sicurezza n. 42"
k = ed25519.Ed25519PrivateKey.generate()
print(f"Ed25519                {len(k.public_key().public_bytes(*RAW)):>8} byte"
      f"  {len(k.sign(doc)):>6} byte   {ms(lambda: k.sign(doc)):.3f}")
k = ec.generate_private_key(ec.SECP256R1())
print(f"ECDSA P-256            {len(k.public_key().public_bytes(*DER)):>8} byte"
      f"  {len(k.sign(doc, ec.ECDSA(hashes.SHA256()))):>6} byte"
      f"   {ms(lambda: k.sign(doc, ec.ECDSA(hashes.SHA256()))):.3f}")
k = rsa.generate_private_key(public_exponent=65537, key_size=3072)
pss = padding.PSS(mgf=padding.MGF1(hashes.SHA256()), salt_length=32)
print(f"RSA-3072               {len(k.public_key().public_bytes(*DER)):>8} byte"
      f"  {len(k.sign(doc, pss, hashes.SHA256())):>6} byte"
      f"   {ms(lambda: k.sign(doc, pss, hashes.SHA256()), 50):.3f}")
k = mldsa.MLDSA65PrivateKey.generate()
firma = k.sign(doc)
print(f"ML-DSA-65 (reticoli)   {len(k.public_key().public_bytes(*RAW)):>8} byte"
      f"  {len(firma):>6} byte   {ms(lambda: k.sign(doc)):.3f}")
k.public_key().verify(firma, doc)                    # solleva un'eccezione se falsa
print("firma ML-DSA verificata; documento alterato:", end=" ")
try:
    k.public_key().verify(firma, doc + b"!")
except Exception:
    print("firma rifiutata")

# Ibrido: il segreto finale dipende da ENTRAMBI gli scambi, quindi resta sicuro
# finché almeno uno dei due algoritmi non è rotto.
cli_x, srv_x = x25519.X25519PrivateKey.generate(), x25519.X25519PrivateKey.generate()
cli_k = mlkem.MLKEM768PrivateKey.generate()
ss_k_srv, ct = cli_k.public_key().encapsulate()      # il server incapsula
ss_x_srv = srv_x.exchange(cli_x.public_key())
ss_k_cli = cli_k.decapsulate(ct)                     # il client decapsula
ss_x_cli = cli_x.exchange(srv_x.public_key())


def deriva(a, b):
    return HKDF(hashes.SHA256(), 32, None, b"ibrido").derive(a + b)


chiave_srv, chiave_cli = deriva(ss_k_srv, ss_x_srv), deriva(ss_k_cli, ss_x_cli)
print("\nibrido ML-KEM-768 + X25519: chiavi uguali?", chiave_srv == chiave_cli,
      f"({len(chiave_cli)} byte)")
```

```text
scambio di chiavi      chiave pubblica  messaggio   tempo (ms)
X25519 (curve ellit.)        32 byte      32 byte   0.072
ML-KEM-768 (reticoli)      1184 byte    1088 byte   0.078

firma                  chiave pubblica      firma   tempo (ms)
Ed25519                      32 byte      64 byte   0.034
ECDSA P-256                  91 byte      71 byte   0.026
RSA-3072                    422 byte     384 byte   1.127
ML-DSA-65 (reticoli)       1952 byte    3309 byte   0.974
firma ML-DSA verificata; documento alterato: firma rifiutata

ibrido ML-KEM-768 + X25519: chiavi uguali? True (32 byte)
```

I tempi di ML-KEM sono dello stesso ordine di quelli di X25519, e una firma ML-DSA si calcola in un tempo simile a una firma RSA. Il costo sta nelle dimensioni: per lo scambio di chiavi viaggiano circa 2,3 KB invece di 64 byte, e una firma ML-DSA pesa più di cinquanta volte una Ed25519. In un certificato TLS, con la catena di certificati e le firme di trasparenza, i byte si moltiplicano, ed è per questo che la migrazione delle firme è più lenta e che si studiano schemi più compatti. Lo scambio ibrido produce la stessa chiave dalle due parti, e un attaccante dovrebbe rompere sia X25519 sia ML-KEM per ottenerla. Estensioni: aggiungere ML-KEM-1024 e ML-DSA-87 e confrontare i livelli di sicurezza; misurare il tempo di verifica delle firme oltre a quello di firma; controllare con `openssl s_client` o con gli strumenti del browser quale gruppo di scambio usa la connessione a un sito.

### Crittografia omomorfa

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆◆◆</span> Realizza lo schema di Paillier con i BigInt di JavaScript e usalo per uno scrutinio in cui mille voti cifrati vengono sommati senza decifrarli singolarmente.</p>

La chiave pubblica è n = pq, prodotto di due primi da 512 bit generati con il test di Miller-Rabin; un messaggio m si cifra come (1 + n)<sup>m</sup> · r<sup>n</sup> mod n<sup>2</sup>, con r casuale. Moltiplicando due cifrati si sommano gli esponenti di (1 + n), cioè i messaggi.

```javascript
// omomorfa.mjs - cifratura di Paillier: moltiplicando due cifrati si ottiene il
// cifrato della SOMMA dei messaggi. Lo scrutinio somma voti cifrati senza vederli.
// Solo a scopo didattico: in un sistema reale servono anche le prove che ogni
// voto cifrato valga davvero 0 o 1, e chiavi di almeno 3072 bit.
import { randomBytes } from "node:crypto";

const casuale = (bit) => BigInt("0x" + randomBytes(bit / 8).toString("hex"));
function potenza(b, e, m) {                     // b^e mod m, quadrati ripetuti
  let r = 1n; b %= m;
  for (; e > 0n; e >>= 1n, b = (b * b) % m) if (e & 1n) r = (r * b) % m;
  return r;
}
function primo(bit) {                           // test di Miller-Rabin, 40 basi
  for (;;) {
    const n = casuale(bit) | (3n << BigInt(bit - 2)) | 1n;  // due bit alti a 1
    let d = n - 1n, s = 0;
    while (!(d & 1n)) { d >>= 1n; s++; }
    let ok = true;
    for (let i = 0; i < 40 && ok; i++) {
      let x = potenza(2n + casuale(bit) % (n - 3n), d, n);
      if (x === 1n || x === n - 1n) continue;
      ok = false;
      for (let j = 1; j < s && !ok; j++) { x = (x * x) % n; ok = x === n - 1n; }
    }
    if (ok) return n;
  }
}
function inverso(a, m) {                        // algoritmo di Euclide esteso
  let [r0, r1, s0, s1] = [a % m, m, 1n, 0n];
  while (r1) {
    const q = r0 / r1;
    [r0, r1, s0, s1] = [r1, r0 - q * r1, s1, s0 - q * s1];
  }
  return ((s0 % m) + m) % m;
}
const gcd = (a, b) => (b ? gcd(b, a % b) : a);

// chiavi: n = p*q; con g = n+1 la cifratura è c = (1+n)^m * r^n mod n^2
const p = primo(512), q = primo(512), n = p * q, n2 = n * n;
const lambda = ((p - 1n) * (q - 1n)) / gcd(p - 1n, q - 1n);
const mu = inverso(lambda, n);
function cifra(m) {
  let r; do r = casuale(1024) % n; while (r === 0n || gcd(r, n) !== 1n);
  return (((1n + m * n) % n2) * potenza(r, n, n2)) % n2;   // (1+n)^m = 1+m*n
}
const decifra = (c) => (((potenza(c, lambda, n2) - 1n) / n) * mu) % n;

// 1000 elettori votano sì (1) o no (0); generatore con seme fisso per ripetibilità
let seme = 42;
const voto = () => {
  seme = (seme * 1103515245 + 12345) % 2 ** 31;
  return seme % 100 < 57 ? 1n : 0n;               // circa il 57% vota sì
};
const voti = Array.from({ length: 1000 }, voto);
const cifrati = voti.map(cifra);
console.log(`chiave n di ${n.toString(2).length} bit; un voto cifrato occupa`,
  `${(n2.toString(2).length + 7) >> 3} byte`);
console.log("due cifrati dello stesso voto sono diversi:", cifra(1n) !== cifra(1n));
const urna = cifrati.reduce((a, c) => (a * c) % n2, 1n);  // prodotto = somma cifrata
const totale = voti.reduce((a, v) => a + v, 0n);
console.log("sì contati in chiaro:", totale.toString(),
  " | sì dallo scrutinio cifrato:", decifra(urna).toString());
console.log("anche la moltiplicazione per una costante: 3 * 14 =",
  decifra(potenza(cifra(14n), 3n, n2)).toString());
```

```text
chiave n di 1024 bit; un voto cifrato occupa 256 byte
due cifrati dello stesso voto sono diversi: true
sì contati in chiaro: 581  | sì dallo scrutinio cifrato: 581
anche la moltiplicazione per una costante: 3 * 14 = 42
```

Ogni voto cifrato è un numero di 256 byte, diverso anche quando due persone votano allo stesso modo, perché il fattore casuale r rende la cifratura **probabilistica**: chi osserva l'urna non può riconoscere i voti uguali. Il prodotto di tutti i cifrati, decifrato una sola volta, dà il totale corretto, e anche la moltiplicazione per una costante funziona. Un sistema reale avrebbe bisogno di altro: prove a conoscenza zero che ogni cifrato contenga 0 o 1, perché altrimenti un elettore potrebbe cifrare 1000; una chiave privata divisa tra più garanti, così che nessuno possa decifrare i singoli voti; chiavi di almeno 3072 bit. Paillier, inoltre, si basa sulla fattorizzazione ed è vulnerabile all'algoritmo di Shor, mentre gli schemi omomorfi moderni si basano sui reticoli. Estensioni: dividere la decifratura tra tre garanti con la condivisione dei segreti di Shamir; contare i voti per tre candidati in un solo cifrato, usando cifre in base 1000; misurare il tempo della cifratura al crescere della chiave.

## !Progetto del capitolo

!!! progetto "Progetto: piano di migrazione post-quantistica"
    **Obiettivo.** Preparare il piano di migrazione verso la crittografia post-quantistica di un'organizzazione reale o simulata, per esempio la rete di una scuola o il laboratorio del capitolo 39, e provarne una parte in laboratorio.

    **Requisiti.**

    1. Un inventario crittografico dei sistemi (protocolli, librerie, certificati, chiavi, durata della riservatezza dei dati), ottenuto con strumenti di analisi e con un formato CBOM.
    2. L'analisi con la disuguaglianza di Mosca e la classificazione dei sistemi per priorità.
    3. Un server web di prova configurato con lo scambio di chiavi ibrido X25519MLKEM768 e un server SSH con lo scambio ibrido, con la verifica dei gruppi negoziati.
    4. Una misura dell'impatto di chiavi e firme più grandi su latenza e traffico, con certificati classici e, se disponibili, post-quantistici.
    5. Le richieste da inviare ai fornitori e le regole di agilità crittografica per i nuovi progetti.
    6. Una presentazione per la direzione di dieci minuti, senza formule, che spieghi rischio, costi e tempi.

    **Consegna.** L'inventario, il piano, le configurazioni e le misure, e la presentazione.

    **Valutazione suggerita.** Inventario e analisi (30%), prove pratiche (30%), piano e regole (25%), comunicazione (15%).

## !Soluzioni degli esercizi di teoria

1. 2<sup>50</sup> ampiezze complesse da 16 byte (due numeri a 64 bit) occupano 2<sup>54</sup> byte, circa 1,8 · 10<sup>16</sup> byte, cioè circa 16 milioni di gigabyte da 2<sup>30</sup> byte. Con 51 qubit la memoria raddoppia.
2. P(0) = 3/4, P(1) = 1/4. Dopo aver misurato 1 il qubit è nello stato |1⟩.
3. H|1⟩ = (|0⟩ − |1⟩)/√2. Applicando di nuovo H: (1/√2)[(|0⟩ + |1⟩)/√2 − (|0⟩ − |1⟩)/√2] = |1⟩. Le due ampiezze di |0⟩ hanno segni opposti e si annullano (interferenza distruttiva), quelle di |1⟩ si sommano (interferenza costruttiva): una sovrapposizione apparentemente casuale torna a un risultato certo.
4. Perché la misura restituisce un solo risultato, a caso secondo le ampiezze: una sovrapposizione di tutte le soluzioni, misurata, equivale a sceglierne una a caso. Gli algoritmi utili sfruttano l'interferenza per concentrare l'ampiezza sulla risposta corretta, e questo è possibile solo per problemi con una struttura particolare.
5. Lo stato del sistema non si può descrivere come combinazione degli stati dei singoli qubit, e i risultati delle misure sono correlati. Non permette di comunicare perché ciascuna parte vede risultati casuali, indipendentemente da ciò che fa l'altra; la correlazione emerge solo confrontando i risultati, attraverso un canale classico.
6. Circa (π/4)√10<sup>6</sup> ≈ 785 iterazioni. Con il doppio l'ampiezza supera il massimo e torna vicino al valore iniziale: la probabilità di successo diventa molto bassa.
7. Potenze di 2 modulo 21: 2, 4, 8, 16, 11, 1, quindi r = 6. 2<sup>3</sup> = 8; MCD(7, 21) = 7 e MCD(9, 21) = 3. Infatti 21 = 3 · 7.
8. Shor: RSA, Diffie-Hellman, ECDH, ECDSA, EdDSA, cioè lo scambio di chiavi e le firme a chiave pubblica; vanno sostituiti con algoritmi post-quantistici (ML-KEM, ML-DSA, SLH-DSA), iniziando con schemi ibridi. Grover: cifrari simmetrici e funzioni hash; basta usare chiavi e uscite più lunghe, come AES-256 e SHA-384 o SHA-512.
9. Un qubit protetto dagli errori ottenuto codificando l'informazione su molti qubit fisici. È più difficile perché non si possono copiare gli stati né misurarli senza distruggerli, e perché gli errori sono continui (piccole rotazioni) oltre che di inversione; si misurano solo relazioni di parità. Il teorema della soglia afferma che, se l'errore dei qubit fisici è sotto una soglia, l'errore logico si può ridurre a piacere aumentando le dimensioni del codice.
10. Cartelle cliniche: x = 30 anni; anche con y = 5 e una stima prudente di z = 10-15 anni, x + y supera largamente z: vanno protette subito, a partire dalle comunicazioni e dagli archivi cifrati. Cookie di sessione: x di qualche ora, quindi conta solo y, e la migrazione può seguire i tempi normali degli aggiornamenti. L'ospedale va migrato prima.
11. Nel Diffie-Hellman le due parti contribuiscono entrambe al segreto in modo simmetrico; in un KEM una parte genera il segreto e lo incapsula con la chiave pubblica dell'altra, che lo estrae con la chiave privata. FIPS 203 ML-KEM per l'incapsulamento di chiavi, FIPS 204 ML-DSA e FIPS 205 SLH-DSA per le firme.
12. Perché gli algoritmi post-quantistici sono giovani e potrebbero rivelare debolezze, anche contro attacchi classici, mentre quelli classici sono collaudati ma vulnerabili ai computer quantistici: l'ibrido resta sicuro finché uno dei due regge. Nel 2022 SIKE, candidato alternativo per lo scambio di chiavi, è stato rotto in circa un'ora su un calcolatore ordinario, e Rainbow, finalista per le firme, in un fine settimana.
13. Inventario crittografico (sistemi, protocolli, librerie, certificati, fornitori, durata dei dati); classificazione con la disuguaglianza di Mosca; prima i dati riservati a lungo termine e lo scambio di chiavi di VPN, TLS e SSH, poi le firme e le radici di fiducia dei dispositivi a lunga vita; richieste ai fornitori, prove, distribuzione progressiva. Problemi: dispositivi non aggiornabili, apparati che non gestiscono messaggi più grandi, librerie vecchie, certificati e HSM da sostituire, costi e competenze.
14. Omomorfa: gli ospedali cifrano e il cloud calcola senza vedere i dati; ci si fida della matematica e di chi custodisce la chiave, ma è lenta. Multiparte: gli ospedali calcolano insieme senza un terzo fidato, fidandosi che non colludano oltre una soglia; richiede molta comunicazione. Confidenziale: i dati sono in chiaro dentro un TEE nel cloud; ci si fida del produttore del processore e dell'attestazione, non del gestore del cloud; è veloce ma esposto ai canali laterali.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 14 ore: qubit, porte e circuiti (4 ore), algoritmi (3 ore), tecnologie e correzione degli errori (2 ore), crittografia post-quantistica e migrazione (3 ore), altre tecnologie emergenti (2 ore), più il laboratorio e il progetto.
    - **Prerequisiti**: numeri complessi e matrici al livello di un corso di matematica per l'informatica, probabilità del capitolo 23, complessità del capitolo 5, crittografia del capitolo 27.
    - **Senza fisica**: il calcolo quantistico si può insegnare come algebra lineare con regole di probabilità, senza meccanica quantistica; i simulatori visuali come Quirk e i servizi cloud di IBM permettono agli studenti di eseguire circuiti su hardware reale gratuitamente.
    - **Attività senza calcolatore**: rappresentare le ampiezze di Grover come barre e far eseguire alla classe oracolo e inversione attorno alla media su otto elementi rende evidente l'amplificazione.
    - **Contro le esagerazioni**: far analizzare agli studenti un annuncio di "supremazia" o di "rottura di RSA" e confrontarlo con l'articolo scientifico e con le reazioni degli esperti è un esercizio di pensiero critico prezioso.
    - **Errori comuni**: il parallelismo infinito; credere che i computer quantistici rendano inutile tutta la crittografia, compresa quella simmetrica; pensare che la migrazione possa aspettare il primo computer capace; confondere crittografia post-quantistica e crittografia quantistica.
    - **Verifica**: esercizi 1, 2, 3, 6, 7 e 11 per lo scritto; 4, 5, 8–10 e 12–14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- M. A. Nielsen, I. L. Chuang, *Quantum Computation and Quantum Information*, Cambridge University Press, edizione del decennale, 2010.
- S. Aaronson, *Quantum Computing Since Democritus*, Cambridge University Press, 2013.
- NIST, FIPS 203, 204 e 205, 2024, e la documentazione del progetto sulla crittografia post-quantistica.
- C. Gidney, *How to factor 2048 bit RSA integers with less than a million noisy qubits*, 2025.
- NIS Cooperation Group, *A Coordinated Implementation Roadmap for the Transition to Post-Quantum Cryptography*, 2025.
- J. Preskill, *Quantum Computing in the NISQ era and beyond*, Quantum, 2018.

