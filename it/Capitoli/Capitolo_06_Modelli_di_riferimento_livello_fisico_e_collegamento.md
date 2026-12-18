<p class="lead">Ogni messaggio, video o transazione che attraversa Internet viaggia come una sequenza di bit trasformati in impulsi elettrici, luce o onde radio, impacchettati e consegnati da una catena di dispositivi che non si conoscono tra loro. Questo capitolo apre la parte dedicata alle reti partendo dalle fondamenta: i modelli che organizzano i protocolli in livelli, il modo in cui i bit diventano segnali e il livello di collegamento, dove operano Ethernet e gli switch. È anche il livello in cui avvengono alcuni degli attacchi più efficaci dentro una rete locale.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - classificare le reti e misurarne le prestazioni in termini di banda, latenza e throughput;
    - descrivere i modelli ISO/OSI e TCP/IP e il meccanismo dell'incapsulamento;
    - calcolare la capacità di un canale con i teoremi di Nyquist e Shannon e riconoscere codifiche e modulazioni;
    - scegliere il mezzo trasmissivo adatto tra rame, fibra e radio;
    - spiegare il formato dei frame Ethernet, gli indirizzi MAC e il funzionamento di uno switch;
    - configurare concettualmente VLAN, trunk e Spanning Tree;
    - descrivere ARP e gli attacchi al livello 2 (MAC flooding, ARP spoofing, VLAN hopping) con le relative difese.

## Le reti di calcolatori

### Che cos'è una rete

Una **rete di calcolatori** è un insieme di dispositivi autonomi, detti **host** o nodi, collegati in modo da potersi scambiare dati. Tra gli host si trovano i **dispositivi di rete** (switch, router, access point, firewall), che inoltrano i dati senza esserne né la sorgente né la destinazione. Internet è una rete di reti: decine di migliaia di reti indipendenti che si accordano per scambiarsi traffico.

Le reti si classificano spesso per estensione geografica:

| Tipo | Estensione | Esempi |
|---|---|---|
| PAN (*Personal Area Network*) | pochi metri | Bluetooth tra telefono e auricolari |
| LAN (*Local Area Network*) | un edificio o un campus | la rete di una scuola o di un ufficio |
| MAN (*Metropolitan Area Network*) | una città | anelli in fibra di un operatore cittadino |
| WAN (*Wide Area Network*) | nazioni e continenti | dorsali degli operatori, cavi sottomarini |

### Topologie

La **topologia** descrive come sono collegati i nodi. Quella fisica riguarda i cavi; quella logica il percorso effettivo dei dati.

<figure>
<img src="fig/c06_topologie.svg" alt="">
<figcaption>Figura – Le principali topologie di rete. Le LAN moderne sono stelle (o stelle di stelle), le dorsali degli operatori sono maglie parziali.</figcaption>
</figure>

- **Bus**: tutti i nodi su un unico cavo condiviso; era l'Ethernet su cavo coassiale degli anni Ottanta. Un guasto al cavo ferma tutta la rete.
- **Anello**: ogni nodo collegato a due vicini; usato da Token Ring e dagli anelli in fibra SONET/SDH, spesso doppi per tollerare un guasto.
- **Stella**: tutti i nodi collegati a un centro (oggi uno switch). È la topologia delle LAN attuali: semplice da cablare e da gestire, ma il centro è un punto unico di guasto.
- **Maglia** (*mesh*): ogni nodo collegato a molti altri. Una maglia completa con *n* nodi richiede *n*(*n* − 1)/2 collegamenti (capitolo 3), quindi si usano maglie parziali, che offrono più percorsi alternativi.

### Commutazione di circuito e di pacchetto

La rete telefonica tradizionale usa la **commutazione di circuito**: prima della comunicazione si riserva un percorso con una capacità fissa, che resta dedicato anche durante i silenzi. Le reti di calcolatori usano la **commutazione di pacchetto**: i dati vengono divisi in **pacchetti**, ciascuno con l'indirizzo di destinazione, che viaggiano indipendentemente e condividono i collegamenti con i pacchetti degli altri. Ogni dispositivo li memorizza e li inoltra (*store and forward*). Il traffico dei computer è molto irregolare (*bursty*): la commutazione di pacchetto sfrutta molto meglio la capacità, al prezzo di ritardi variabili e di possibili perdite quando le code si riempiono.

!!! storia "ARPANET e i pacchetti"
    L'idea della commutazione di pacchetto fu sviluppata indipendentemente nei primi anni Sessanta da Paul Baran alla RAND Corporation, che cercava una rete capace di sopravvivere alla distruzione di alcuni nodi, e da Donald Davies nel Regno Unito, che coniò il termine *packet*. Il 29 ottobre 1969 il primo messaggio di ARPANET partì dall'UCLA verso lo Stanford Research Institute: doveva essere «LOGIN», ma il sistema si bloccò dopo le prime due lettere. Il primo messaggio della storia di Internet fu quindi «LO».

### Misurare le prestazioni

Le prestazioni di una rete si descrivono con poche grandezze:

- **banda** (o capacità): la quantità massima di bit al secondo che un collegamento può trasmettere, per esempio 1 Gbit/s;
- **throughput**: i bit al secondo effettivamente trasferiti, sempre minori della banda per via di intestazioni, ritrasmissioni e congestione;
- **latenza**: il tempo che un bit impiega dalla sorgente alla destinazione;
- **jitter**: la variazione della latenza, critica per voce e video;
- **perdita di pacchetti**: la percentuale di pacchetti che non arrivano.

La latenza di un pacchetto su un collegamento è la somma di quattro componenti:

| Ritardo | Causa | Esempio |
|---|---|---|
| di elaborazione | il dispositivo esamina l'intestazione e decide dove inoltrare | microsecondi |
| di accodamento | il pacchetto aspetta in coda che il collegamento si liberi | da zero a molti millisecondi |
| di trasmissione | tempo per "spingere" tutti i bit sul mezzo: *L* / *R* | 1500 byte a 100 Mbit/s: 120 µs |
| di propagazione | tempo di viaggio del segnale: distanza / velocità | 6500 km in fibra: 32,5 ms |

Il segnale in fibra o in rame viaggia a circa 2 · 10<sup>8</sup> m/s, due terzi della velocità della luce nel vuoto. Il collegamento Milano–New York ha quindi una latenza minima di circa 32 ms in una direzione, 65 ms andata e ritorno (**RTT**, *round-trip time*), qualunque sia la banda: aumentare la banda riduce il ritardo di trasmissione, non quello di propagazione.

Il **prodotto banda-ritardo** dice quanti bit sono "in volo" sul collegamento in un dato istante. Con 100 Mbit/s e un RTT di 65 ms vale circa 812 kB: è la quantità di dati che un mittente deve poter inviare senza aspettare conferme per sfruttare tutta la banda, un concetto che ritroveremo con le finestre di TCP nel capitolo 8.

## Modelli a strati

### Perché i livelli

Far comunicare due programmi attraverso una rete richiede di risolvere problemi molto diversi: trasformare i bit in segnali, rilevare gli errori, trovare un percorso tra reti diverse, garantire che i dati arrivino in ordine, rappresentarli in un formato comune. I **modelli a strati** dividono il problema in livelli: ogni livello offre **servizi** a quello superiore e usa quelli del livello inferiore, e comunica con il livello corrispondente dell'altro host tramite un **protocollo**, cioè un insieme di regole sul formato e sull'ordine dei messaggi. Si può cambiare l'implementazione di un livello (passare dal cavo al Wi-Fi) senza toccare gli altri.

### Il modello ISO/OSI

Il modello **OSI** (*Open Systems Interconnection*), standardizzato dall'ISO nel 1984, definisce sette livelli. I protocolli OSI non ebbero successo, ma il modello è rimasto il vocabolario comune: quando si parla di "switch di livello 2" o di "firewall di livello 7", si usa la sua numerazione.

<figure>
<img src="fig/c06_osi.svg" alt="">
<figcaption>Figura – I sette livelli del modello OSI confrontati con i quattro del modello TCP/IP, con esempi di protocolli e dispositivi per ciascun livello.</figcaption>
</figure>

| Livello | Nome | Funzione | Unità di dati |
|---|---|---|---|
| 7 | Applicazione | servizi per le applicazioni (web, posta, nomi) | messaggio |
| 6 | Presentazione | formato, codifica, cifratura dei dati | messaggio |
| 5 | Sessione | apertura e gestione dei dialoghi | messaggio |
| 4 | Trasporto | comunicazione tra processi, affidabilità | segmento (TCP), datagramma (UDP) |
| 3 | Rete | indirizzamento logico e instradamento tra reti | pacchetto |
| 2 | Collegamento | trasferimento tra nodi adiacenti, indirizzi fisici | frame (trama) |
| 1 | Fisico | trasmissione dei bit come segnali | bit |

### Il modello TCP/IP

Il modello **TCP/IP**, nato con ARPANET e descritto negli RFC dell'IETF, ha quattro livelli: **accesso alla rete** (OSI 1 e 2), **Internet** (OSI 3, con il protocollo IP), **trasporto** (TCP e UDP) e **applicazione** (OSI 5–7). È il modello su cui funziona davvero Internet. Al centro c'è IP, l'unico protocollo che tutti devono parlare: sopra e sotto di esso possono esistere molti protocolli diversi. Questa forma "a clessidra" è una delle ragioni del successo di Internet: qualsiasi applicazione può funzionare su qualsiasi tecnologia di trasmissione, purché entrambe si appoggino a IP.

### Incapsulamento

Quando un'applicazione invia dati, ogni livello aggiunge le proprie informazioni di controllo in un'**intestazione** (*header*), e a volte in una coda (*trailer*), prima di passarli al livello inferiore: è l'**incapsulamento**. Il destinatario fa il percorso inverso, e ogni livello toglie e interpreta l'intestazione aggiunta dal suo corrispondente.

<figure>
<img src="fig/c06_incapsulamento.svg" alt="">
<figcaption>Figura – L'incapsulamento di una richiesta HTTP: i dati dell'applicazione ricevono un'intestazione TCP, poi IP, infine l'intestazione e la coda Ethernet. Sul cavo viaggia l'intero frame.</figcaption>
</figure>

Ogni intestazione ha un costo: per un frame Ethernet pieno, tra intestazioni Ethernet (14 byte più 4 di CRC), IP (20) e TCP (20, spesso 32 con le opzioni), circa il 4% della banda se ne va in controllo, a cui si aggiungono preambolo e intervallo tra i frame. Con pacchetti piccoli, come quelli della voce su IP, la percentuale cresce molto.

!!! nota "Chi scrive le regole"
    Gli standard di rete sono prodotti da organismi diversi. L'**IETF** (*Internet Engineering Task Force*) pubblica gli **RFC** (*Request for Comments*), che definiscono IP, TCP, HTTP, DNS e quasi tutti i protocolli di Internet; sono gratuiti e consultabili su rfc-editor.org. L'**IEEE** standardizza le reti locali con la famiglia **802** (802.3 Ethernet, 802.11 Wi-Fi, 802.1Q VLAN, 802.1X autenticazione). L'**ITU** si occupa delle telecomunicazioni, il **3GPP** delle reti mobili, il **W3C** degli standard web. Saper leggere un RFC è una competenza preziosa: la fonte primaria risponde con precisione a domande su cui i siti divulgativi spesso si contraddicono.

## Il livello fisico

### Segnali e banda

Il livello fisico trasforma i bit in **segnali** adatti al mezzo: tensioni su un cavo di rame, impulsi di luce in una fibra, onde elettromagnetiche nell'aria. Un segnale reale non cambia istantaneamente: il mezzo lascia passare solo un certo intervallo di frequenze, la sua **banda passante**, misurata in hertz. Quanto più la banda è larga, tanto più rapidamente il segnale può cambiare e tanti più bit al secondo possono passare.

Due teoremi fissano i limiti:

- **Nyquist** (1928): su un canale senza rumore con banda *B* hertz e segnali con *V* livelli distinti, la velocità massima è *C* = 2*B* log<sub>2</sub> *V* bit/s. Con 3 kHz e due livelli si arriva a 6000 bit/s; con 16 livelli a 24.000 bit/s.
- **Shannon** (1948): su un canale con rumore, qualunque sia il numero di livelli, la capacità è limitata da

<p class="formula">C = B · log<sub>2</sub>(1 + S/N)</p>

dove *S*/*N* è il rapporto segnale/rumore (in scala lineare, non in decibel). Una linea telefonica con 3100 Hz di banda e 30 dB di rapporto segnale/rumore (*S*/*N* = 1000) ha una capacità di circa 31 kbit/s: è il motivo per cui i modem analogici si fermarono intorno a 33,6 kbit/s. Un canale Wi-Fi da 20 MHz con 25 dB arriva a circa 166 Mbit/s. Nessuna tecnica può superare il limite di Shannon; i sistemi moderni gli si avvicinano molto.

!!! esempio "I decibel"
    Il rapporto segnale/rumore si esprime di solito in decibel: SNR(dB) = 10 log<sub>10</sub>(*S*/*N*). Quindi 10 dB corrispondono a un rapporto 10, 20 dB a 100, 30 dB a 1000. Ogni 3 dB il rapporto raddoppia. Chi viene dal mondo dell'audio conosce già questa scala: è la stessa usata per i livelli sonori e per i mixer.

### Codifiche di linea

Per trasmettere bit su un cavo bisogna decidere come rappresentarli con livelli di tensione. La **codifica di linea** deve anche permettere al ricevitore di restare sincronizzato: se il segnale resta fermo a lungo, il ricevitore perde il conto dei bit.

<figure>
<img src="fig/c06_codifiche.svg" alt="">
<figcaption>Figura – La sequenza 1 0 1 1 0 0 0 1 con tre codifiche di linea. Nella codifica Manchester ogni bit contiene una transizione a metà periodo, che porta con sé il clock.</figcaption>
</figure>

- **NRZ** (*Non-Return to Zero*): livello alto per 1, basso per 0. Semplice, ma lunghe sequenze di bit uguali non hanno transizioni.
- **NRZI**: un 1 provoca una transizione, uno 0 no. Risolve le sequenze di 1, non quelle di 0.
- **Manchester**: ogni bit ha una transizione a metà periodo (in IEEE 802.3, da basso ad alto per 1 e da alto a basso per 0). Il clock è sempre recuperabile, ma serve il doppio della banda. La usava l'Ethernet a 10 Mbit/s.
- **Codifiche a blocchi** come **4B/5B**, **8b/10b** e **64b/66b**: si mappano gruppi di bit in gruppi leggermente più lunghi scelti per avere abbastanza transizioni. 64b/66b, usata da 10 Gigabit Ethernet in su, spreca solo il 3% della banda.

### Modulazioni

Sui mezzi radio e su molti collegamenti in rame i bit modulano un'onda **portante** sinusoidale. Si può variare l'ampiezza (**ASK**), la frequenza (**FSK**) o la fase (**PSK**) dell'onda, oppure ampiezza e fase insieme (**QAM**, *Quadrature Amplitude Modulation*). Ogni combinazione distinta è un **simbolo**; con *M* simboli si trasmettono log<sub>2</sub> *M* bit per simbolo.

<figure>
<img src="fig/c06_qam.svg" alt="">
<figcaption>Figura – Costellazioni QPSK (4 simboli, 2 bit) e 16-QAM (16 simboli, 4 bit). Più i punti sono vicini, più il rumore può far confondere un simbolo con un altro.</figcaption>
</figure>

Il Wi-Fi 6 arriva a 1024-QAM (10 bit per simbolo) e il Wi-Fi 7 a 4096-QAM (12 bit), ma solo quando il segnale è molto pulito: con più rumore i dispositivi scendono automaticamente a modulazioni più robuste e più lente. È un'applicazione diretta del teorema di Shannon.

### Mezzi trasmissivi

| Mezzo | Banda tipica | Distanza | Note |
|---|---|---|---|
| Doppino in rame (UTP/STP) | fino a 10–40 Gbit/s | 100 m (30 m a 25/40G) | economico, alimenta i dispositivi (PoE) |
| Coassiale | fino a qualche Gbit/s (DOCSIS) | centinaia di metri | TV via cavo, vecchie reti |
| Fibra multimodale | 10–400 Gbit/s | da 100 m a qualche km | dentro gli edifici e i data center |
| Fibra monomodale | fino a terabit con WDM | decine o migliaia di km | dorsali, cavi sottomarini, FTTH |
| Radio (Wi-Fi, 5G) | da Mbit/s a Gbit/s | da metri a chilometri | mobilità, ma mezzo condiviso e intercettabile |
| Satellite | da Mbit/s a centinaia di Mbit/s | globale | latenza alta in orbita geostazionaria (circa 600 ms RTT), bassa in orbita bassa |

Il **doppino intrecciato** è composto da quattro coppie di fili attorcigliati: l'intreccio fa sì che i disturbi esterni agiscano allo stesso modo sui due fili della coppia e si annullino. Le **categorie** indicano le prestazioni: Cat 5e per 1 Gbit/s, Cat 6 per 10 Gbit/s fino a 55 m, Cat 6A per 10 Gbit/s fino a 100 m, Cat 8 per 25/40 Gbit/s su 30 m nei data center. I connettori sono gli RJ45, cablati secondo gli standard T568A o T568B.

La **fibra ottica** trasporta impulsi di luce in un nucleo di vetro sottilissimo, guidati dalla riflessione totale interna. Nella fibra **multimodale** (nucleo di 50 µm) la luce segue molti percorsi e gli impulsi si allargano, limitando la distanza; nella **monomodale** (nucleo di circa 9 µm) segue un solo percorso e arriva a decine di chilometri senza ripetitori. La fibra è immune ai disturbi elettromagnetici e non irradia segnali, quindi è molto più difficile da intercettare senza essere scoperti; con il **WDM** (*Wavelength Division Multiplexing*) una sola fibra trasporta decine di canali su colori diversi.

!!! sicurezza "Collegamento con la sicurezza"
    Il livello fisico è spesso dimenticato nelle analisi di sicurezza, ma conta. Una porta di rete attiva in una sala riunioni o in un corridoio permette a chiunque di collegarsi alla LAN; un cavo di rame può essere intercettato con un *network tap*; i segnali radio superano i muri dell'edificio. Le contromisure sono fisiche (armadi chiusi, porte disattivate se non usate, videosorveglianza) e logiche (autenticazione delle porte con 802.1X, cifratura del traffico). Gli attacchi più sofisticati sfruttano perfino le emissioni elettromagnetiche involontarie dei dispositivi (TEMPEST), un tema che riprenderemo nel capitolo 41.

### Ethernet al livello fisico

**Ethernet** (IEEE 802.3) è di gran lunga la tecnologia più diffusa per le reti cablate. Nata nel 1973 allo Xerox PARC da un'idea di Robert Metcalfe, è passata da 3 Mbit/s su cavo coassiale a 800 Gbit/s su fibra, mantenendo sostanzialmente lo stesso formato dei frame. Gli standard fisici hanno nomi che indicano velocità, tipo di segnale e mezzo:

| Standard | Velocità | Mezzo | Distanza massima |
|---|---|---|---|
| 100BASE-TX | 100 Mbit/s | Cat 5 | 100 m |
| 1000BASE-T | 1 Gbit/s | Cat 5e, 4 coppie | 100 m |
| 10GBASE-T | 10 Gbit/s | Cat 6A | 100 m |
| 1000BASE-SX / LX | 1 Gbit/s | fibra multi / monomodale | 550 m / 5 km |
| 10GBASE-SR / LR | 10 Gbit/s | fibra multi / monomodale | 300–400 m / 10 km |
| 100GBASE-SR4 / LR4 | 100 Gbit/s | fibra multi / monomodale | 100 m / 10 km |

Nelle porte in fibra degli switch si inseriscono moduli intercambiabili (**transceiver** SFP, SFP+, QSFP) scelti in base al mezzo e alla distanza. Con il **PoE** (*Power over Ethernet*, IEEE 802.3af/at/bt) lo stesso cavo porta anche l'alimentazione, fino a 90 W: telefoni IP, access point e telecamere non hanno bisogno di una presa elettrica.

## Il livello di collegamento

### Compiti del livello 2

Il **livello di collegamento** (*data link*) trasferisce i dati tra due nodi **adiacenti**, cioè collegati direttamente dallo stesso mezzo o dalla stessa LAN. Le sue funzioni principali sono:

- **framing**: delimitare i dati in **frame** (trame), riconoscendo dove iniziano e dove finiscono nel flusso di bit;
- **indirizzamento fisico**: identificare mittente e destinatario sulla rete locale con gli indirizzi MAC;
- **rilevazione degli errori**: aggiungere un codice di controllo, di solito un CRC (capitolo 1), e scartare i frame danneggiati;
- **controllo dell'accesso al mezzo** (MAC, *Medium Access Control*): decidere chi può trasmettere quando il mezzo è condiviso;
- in alcuni protocolli, **controllo di flusso** e **ritrasmissione** dei frame persi.

Ethernet rileva gli errori ma non li corregge e non ritrasmette: un frame con CRC sbagliato viene semplicemente scartato, e saranno i livelli superiori (TCP) ad accorgersi della perdita. Il Wi-Fi, molto più soggetto a errori, conferma invece ogni frame e lo ritrasmette se non riceve la conferma.

### L'accesso multiplo

Quando più nodi condividono lo stesso mezzo, come nella vecchia Ethernet su bus o nel Wi-Fi, due trasmissioni contemporanee si sovrappongono e si distruggono a vicenda: è una **collisione**. I protocolli di accesso multiplo decidono come evitarle o gestirle:

- **ALOHA** (Università delle Hawaii, 1971): si trasmette quando si vuole; in caso di collisione si ritrasmette dopo un tempo casuale. Semplice ma inefficiente: al massimo il 18% della capacità viene usato con successo;
- **CSMA** (*Carrier Sense Multiple Access*): prima di trasmettere si ascolta il mezzo e si aspetta che sia libero;
- **CSMA/CD** (*Collision Detection*), usato dall'Ethernet originale: mentre si trasmette si ascolta; se si rileva una collisione si interrompe, si invia un segnale di disturbo (*jam*) e si riprova dopo un'attesa casuale che raddoppia a ogni tentativo (*backoff esponenziale binario*);
- **CSMA/CA** (*Collision Avoidance*), usato dal Wi-Fi: una radio non può ascoltare mentre trasmette, quindi si cerca di evitare le collisioni con attese casuali prima di trasmettere e conferme esplicite di ogni frame (capitolo 9).

Le reti Ethernet attuali sono **commutate** e **full duplex**: ogni host ha un cavo dedicato verso lo switch, con coppie separate per trasmettere e ricevere. Le collisioni non esistono più, e CSMA/CD sopravvive solo per compatibilità.

## Ethernet e gli indirizzi MAC

### Il frame Ethernet

Il formato del frame Ethernet II, usato quasi universalmente, è rimasto lo stesso per oltre quarant'anni:

<figure>
<img src="fig/c06_frame.svg" alt="">
<figcaption>Figura – Il frame Ethernet II. Preambolo e delimitatore servono alla sincronizzazione e non compaiono nelle catture; il campo EtherType indica il protocollo trasportato (0x0800 IPv4, 0x86DD IPv6, 0x0806 ARP, 0x8100 tag VLAN).</figcaption>
</figure>

- il **preambolo** (7 byte di 10101010) e lo **SFD** (*Start Frame Delimiter*, 10101011) permettono al ricevitore di sincronizzarsi;
- gli **indirizzi MAC** di destinazione e sorgente occupano 6 byte ciascuno; la destinazione viene prima, così uno switch può iniziare a decidere dove inoltrare il frame appena l'ha letta;
- l'**EtherType** (2 byte) indica il protocollo contenuto nel campo dati;
- il **payload** va da 46 a 1500 byte (la **MTU** standard); se i dati sono meno di 46 byte si aggiunge un riempimento, perché un frame troppo corto non permetterebbe di rilevare le collisioni;
- l'**FCS** (*Frame Check Sequence*) è un CRC-32 calcolato su tutto il frame.

Le reti dei data center usano spesso i **jumbo frame**, con MTU fino a circa 9000 byte, per ridurre il peso delle intestazioni e il numero di interruzioni da gestire; tutti i dispositivi del percorso devono però supportarli.

### Gli indirizzi MAC

Un **indirizzo MAC** è un numero di 48 bit, scritto come sei byte esadecimali: `3c:22:fb:9a:1e:07`. I primi tre byte sono l'**OUI** (*Organizationally Unique Identifier*), assegnato dall'IEEE al produttore della scheda; gli altri tre sono scelti dal produttore. Due bit del primo byte hanno un significato speciale:

- il bit meno significativo (**I/G**) vale 0 per un indirizzo **unicast** (un solo destinatario) e 1 per un indirizzo **multicast** (un gruppo); l'indirizzo **broadcast** `ff:ff:ff:ff:ff:ff`, con tutti i bit a 1, raggiunge tutti gli host della LAN;
- il secondo bit (**U/L**) vale 0 per un indirizzo **universale**, assegnato dal produttore, e 1 per un indirizzo **amministrato localmente**, impostato via software.

!!! esempio "Leggere un indirizzo MAC"
    In `3c:22:fb:9a:1e:07` il primo byte è 0x3C = 0011 1100: il bit meno significativo è 0 (unicast) e il secondo è 0 (universale), quindi l'OUI `3c:22:fb` identifica davvero il produttore. In `da:a1:19:5b:22:c4` il primo byte è 0xDA = 1101 1010: unicast, ma con il bit U/L a 1, quindi amministrato localmente. È il caso tipico degli indirizzi **casuali** che smartphone e computer moderni usano sulle reti Wi-Fi per non essere tracciati da una rete all'altra.

Un indirizzo MAC identifica un'interfaccia, ma **non è un'informazione affidabile**: si cambia con un comando (`ip link set dev eth0 address …` su Linux), quindi non va mai usato da solo come prova di identità o come controllo di accesso.

### Hub e switch

Un **hub** (oggi scomparso) era un ripetitore multiporta: ogni frame ricevuto su una porta veniva ritrasmesso su tutte le altre. Tutti gli host condividevano la banda e vedevano il traffico di tutti. Uno **switch** invece inoltra ogni frame solo sulla porta dove si trova il destinatario. Per farlo costruisce automaticamente una **tabella degli indirizzi MAC** (detta anche tabella CAM, dal tipo di memoria usata):

1. quando riceve un frame, **impara** che l'indirizzo sorgente si trova dietro la porta di arrivo e lo registra nella tabella con un tempo di scadenza (di solito 300 secondi);
2. se l'indirizzo di destinazione è nella tabella, **inoltra** il frame solo su quella porta (*forwarding*), o lo scarta se la porta è quella di arrivo (*filtering*);
3. se la destinazione è sconosciuta, o è broadcast o multicast, **inonda** il frame su tutte le porte tranne quella di arrivo (*flooding*).

<figure>
<img src="fig/c06_switch.svg" alt="">
<figcaption>Figura – Uno switch impara gli indirizzi. Il primo frame da A verso C viene inondato perché C è sconosciuto, ma lo switch impara la porta di A; la risposta di C viene inoltrata solo verso A e lo switch impara la porta di C.</figcaption>
</figure>

L'insieme degli host raggiunti da un broadcast si chiama **dominio di broadcast**: uno switch lo estende a tutte le sue porte, un router lo interrompe. Ogni porta di uno switch è invece un **dominio di collisione** separato. Gli switch moderni elaborano i frame in hardware dedicato e possono inoltrare a piena velocità su tutte le porte contemporaneamente; molti modelli, detti **switch di livello 3**, sanno anche instradare il traffico tra reti IP diverse.

!!! esperienza "Dall'esperienza"
    Quando gestivo la rete del conservatorio, ogni switch nuovo che veniva installato arrivava configurato male, e toccava a me riprenderli uno per uno e dare a ciascuno un indirizzo IP fisso per la gestione. Un lavoro noioso, che però insegna una cosa: uno switch gestito è un dispositivo a tutti gli effetti, con una configurazione da conoscere e da documentare, non una scatola da collegare e dimenticare.


## VLAN

### Reti locali virtuali

Una **VLAN** (*Virtual LAN*) divide uno switch fisico in più switch logici: le porte assegnate a VLAN diverse non si scambiano frame, nemmeno i broadcast, come se fossero su apparati separati. Le VLAN permettono di separare il traffico per funzione o per livello di fiducia senza moltiplicare l'hardware: in una scuola, per esempio, la rete didattica, quella degli uffici, i telefoni IP, le telecamere e la rete Wi-Fi degli ospiti. Per far comunicare due VLAN serve un router (o uno switch di livello 3), che diventa anche il punto naturale in cui applicare le regole di filtraggio.

### Trunk e tag 802.1Q

Quando le stesse VLAN si estendono su più switch, i collegamenti tra switch trasportano il traffico di tutte le VLAN: sono le porte **trunk**. Per sapere a quale VLAN appartiene ogni frame, lo standard **IEEE 802.1Q** inserisce dopo gli indirizzi MAC un **tag** di 4 byte: l'EtherType 0x8100 seguito da 3 bit di priorità (usati per la qualità del servizio), 1 bit DEI e 12 bit di **VLAN ID** (da 1 a 4094).

<figure>
<img src="fig/c06_vlan.svg" alt="">
<figcaption>Figura – Due switch collegati da un trunk 802.1Q. Le porte di accesso appartengono a una sola VLAN e non vedono i tag; sul trunk ogni frame porta il proprio VLAN ID. Il router instrada tra la VLAN 10 e la VLAN 20.</figcaption>
</figure>

Le porte di **accesso** appartengono a una sola VLAN: lo switch toglie il tag prima di consegnare il frame all'host, che non sa nulla delle VLAN. Su un trunk, una VLAN può viaggiare senza tag: è la **VLAN nativa**, un dettaglio di configurazione che, come vedremo, ha conseguenze di sicurezza.

## Spanning Tree e aggregazione dei collegamenti

### Il problema dei cicli

Per tollerare i guasti si collegano spesso gli switch con percorsi ridondanti. Ma al livello 2 un ciclo è disastroso: i frame Ethernet non hanno un campo che ne limiti la vita (come il TTL di IP), quindi un broadcast inondato in un anello gira all'infinito e si moltiplica a ogni switch. In pochi secondi la rete è satura: è una **tempesta di broadcast** (*broadcast storm*). Inoltre le tabelle MAC impazziscono, perché lo stesso indirizzo sembra arrivare da porte diverse.

### Lo Spanning Tree Protocol

Lo **Spanning Tree Protocol** (STP, IEEE 802.1D), ideato da Radia Perlman nel 1985, risolve il problema costruendo un **albero ricoprente** (capitolo 4) della rete e bloccando le porte che chiuderebbero un ciclo. Gli switch si scambiano messaggi chiamati **BPDU** (*Bridge Protocol Data Unit*) e:

1. eleggono il **root bridge**, lo switch con l'identificatore più basso (priorità configurabile seguita dall'indirizzo MAC);
2. ogni altro switch sceglie la **root port**, quella con il percorso di costo minimo verso il root (il costo dipende dalla velocità dei collegamenti);
3. su ogni segmento si sceglie una **designated port**, quella che offre il percorso migliore verso il root;
4. tutte le altre porte vengono messe in stato **blocking**: non inoltrano traffico ma restano pronte a riattivarsi se un collegamento si guasta.

<figure>
<img src="fig/c06_stp.svg" alt="">
<figcaption>Figura – Tre switch collegati ad anello. Lo STP elegge S1 come root (priorità più bassa) e blocca una porta del collegamento tra S2 e S3, trasformando l'anello in un albero.</figcaption>
</figure>

L'STP originale impiegava da 30 a 50 secondi per riconvergere dopo un guasto. Il **Rapid STP** (802.1w), oggi standard, lo fa in pochi secondi o meno; il **Multiple STP** (802.1s) permette alberi diversi per gruppi di VLAN. Una buona pratica è scegliere esplicitamente il root bridge, impostando la priorità più bassa sullo switch centrale, invece di lasciare che vinca per caso lo switch più vecchio della rete.

### Aggregazione dei collegamenti

Con la **link aggregation** (IEEE 802.3ad, oggi 802.1AX) più collegamenti fisici paralleli tra due apparati vengono combinati in un unico collegamento logico, con banda sommata e tolleranza ai guasti: se un cavo si rompe, il traffico continua sugli altri. Il protocollo **LACP** negozia automaticamente l'aggregazione. Il traffico viene distribuito tra i collegamenti per flusso (in base a indirizzi e porte), quindi una singola connessione non supera la velocità di un singolo cavo. Nelle reti dei data center si va oltre: con lo **stacking** più switch fisici si comportano come un unico apparato gestito da una sola configurazione, e con il **MLAG** (*Multi-Chassis Link Aggregation*) un server o uno switch può aggregare collegamenti verso due switch diversi, così da sopravvivere anche al guasto di un intero apparato. In queste architetture lo Spanning Tree resta attivo solo come rete di sicurezza: tutti i collegamenti sono usati contemporaneamente e nessuna porta resta bloccata in attesa di un guasto.

## ARP: dagli indirizzi IP agli indirizzi MAC

### Il problema

Le applicazioni e il livello di rete usano indirizzi IP, ma per consegnare un frame su una LAN serve l'indirizzo MAC del destinatario (o del router, se il destinatario è in un'altra rete). L'**ARP** (*Address Resolution Protocol*, RFC 826, 1982) risolve questa corrispondenza per IPv4:

1. l'host A vuole inviare un pacchetto a 192.168.1.20 e non ne conosce il MAC: invia in **broadcast** una **ARP request**: «Chi ha 192.168.1.20? Rispondi a 192.168.1.10»;
2. tutti gli host della LAN ricevono la richiesta, ma solo quello con l'indirizzo richiesto risponde, in **unicast**, con una **ARP reply**: «192.168.1.20 è a `3c:22:fb:9a:1e:07`»;
3. A memorizza la corrispondenza nella **cache ARP** per qualche decina di secondi o minuti, così non deve ripetere la richiesta per ogni pacchetto.

<figure>
<img src="fig/c06_arp.svg" alt="">
<figcaption>Figura – A sinistra il normale scambio ARP. A destra l'ARP spoofing: l'attaccante M invia risposte false sia alla vittima sia al gateway e si mette in mezzo alla loro comunicazione.</figcaption>
</figure>

Esiste anche l'**ARP gratuito** (*gratuitous ARP*): un host annuncia spontaneamente la propria corrispondenza IP–MAC, per esempio all'avvio o quando un indirizzo passa da un server a un altro in un cluster. In IPv6 la stessa funzione è svolta dal **Neighbor Discovery Protocol** con messaggi ICMPv6 (capitolo 7).

### Il difetto di progetto

ARP non prevede alcuna autenticazione: un host accetta le risposte ARP anche se non ha fatto alcuna richiesta, e aggiorna la cache con l'ultima ricevuta. È un protocollo del 1982, pensato per reti in cui tutti si fidavano di tutti. Questo difetto è alla base di uno degli attacchi più semplici ed efficaci all'interno di una LAN.

## La sicurezza del livello 2

Gli attacchi al livello 2 richiedono di essere collegati alla stessa rete locale della vittima: con un cavo in una presa libera, tramite il Wi-Fi o, molto più spesso, da un computer già compromesso. Una volta dentro, però, sono potenti e difficili da notare, perché molte reti si fidano ciecamente di ciò che accade al loro interno. I principali sono:

| Attacco | Come funziona | Effetto | Difese |
|---|---|---|---|
| **ARP spoofing** (*poisoning*) | risposte ARP false associano l'IP del gateway al MAC dell'attaccante | intercettazione e modifica del traffico (*man in the middle*), denial of service | Dynamic ARP Inspection, voci ARP statiche per i sistemi critici, cifratura end-to-end |
| **MAC flooding** | migliaia di frame con MAC sorgente casuali riempiono la tabella dello switch | lo switch inonda tutto il traffico come un hub | port security (limite di MAC per porta) |
| **MAC spoofing** | l'attaccante assume il MAC di un altro dispositivo | aggira filtri basati sul MAC, ruba la sessione di rete | 802.1X, non basare l'accesso sul MAC |
| **VLAN hopping** con doppio tag | un frame con due tag 802.1Q: il primo (VLAN nativa) viene tolto dal primo switch, il secondo porta il frame in un'altra VLAN | invio di traffico in una VLAN vietata (solo in una direzione) | VLAN nativa inutilizzata, tag della VLAN nativa |
| **Switch spoofing** | l'attaccante finge di essere uno switch e negozia un trunk (DTP) | accesso a tutte le VLAN | disattivare la negoziazione automatica, porte di accesso fisse |
| **Attacchi STP** | BPDU con priorità bassissima per diventare root bridge | traffico deviato attraverso l'attaccante, instabilità | BPDU Guard e Root Guard sulle porte di accesso |
| **DHCP spoofing e starvation** | un server DHCP falso o l'esaurimento degli indirizzi | host configurati con gateway e DNS dell'attaccante | DHCP snooping (capitolo 7) |

### L'ARP spoofing in dettaglio

L'attaccante M invia periodicamente alla vittima V una risposta ARP che dice «l'IP del gateway è al MAC di M», e al gateway una che dice «l'IP di V è al MAC di M». Entrambi aggiornano la cache e da quel momento mandano a M i frame destinati all'altro. Se M inoltra i pacchetti alla destinazione corretta (abilitando l'inoltro IP), la comunicazione continua a funzionare e nessuno si accorge di nulla, mentre M può leggere il traffico in chiaro, modificarlo o tentare di declassare le connessioni cifrate. Strumenti come `arpspoof`, Ettercap e Bettercap automatizzano l'attacco in un comando.

Per **rilevarlo** si osservano anomalie nella cache ARP: due indirizzi IP con lo stesso MAC (soprattutto se uno è il gateway), o cambi frequenti del MAC associato a un IP. Strumenti come `arpwatch` o le regole degli IDS segnalano questi eventi. Per **prevenirlo** gli switch gestiti offrono la **Dynamic ARP Inspection** (DAI), che scarta le risposte ARP non coerenti con la tabella costruita dal DHCP snooping. Ma la difesa più robusta resta la cifratura con autenticazione a livelli superiori (TLS, SSH, VPN): un attaccante in mezzo vede solo dati cifrati e non può alterarli senza essere scoperto.

!!! attenzione "Attenzione"
    Gli attacchi descritti in questa sezione vanno provati **solo** in un laboratorio isolato (per esempio una rete di macchine virtuali) o su reti di cui si ha l'autorizzazione scritta del proprietario. Eseguire ARP spoofing o MAC flooding sulla rete della scuola, dell'azienda o di un locale pubblico è un reato in Italia (accesso abusivo e intercettazione illecita, artt. 615-ter e 617-quater del codice penale) ed è comunque dannoso per gli altri utenti.

### Le difese strutturali

Oltre alle contromisure specifiche, la sicurezza del livello 2 si basa su alcuni principi:

- **controllo delle porte con 802.1X**: un dispositivo collegato a una presa non ottiene accesso alla rete finché non si autentica, con certificato o credenziali, presso un server RADIUS; i dispositivi che non lo supportano (stampanti, telecamere) vanno in VLAN separate e limitate (capitolo 28);
- **segmentazione**: VLAN distinte per funzioni e livelli di fiducia, con il traffico tra di esse filtrato dal router o dal firewall; un dispositivo compromesso in una VLAN non vede le altre;
- **igiene della configurazione**: porte inutilizzate disattivate e assegnate a una VLAN "parcheggio", VLAN nativa diversa da quelle usate, negoziazione automatica dei trunk disattivata, gestione degli switch su una VLAN dedicata e con protocolli cifrati (SSH, non Telnet);
- **cifratura del collegamento**: **MACsec** (IEEE 802.1AE) cifra e autentica i frame tra due dispositivi adiacenti, per esempio tra switch in edifici diversi;
- **monitoraggio**: i log degli switch (cambi di porta di un MAC, violazioni di port security, BPDU inattese) sono preziosi per un SOC (capitolo 33).

## !Riepilogo

- Le reti si classificano per estensione (PAN, LAN, MAN, WAN) e topologia; le LAN moderne sono stelle commutate, Internet è una rete di reti a commutazione di pacchetto.
- La latenza è la somma dei ritardi di elaborazione, accodamento, trasmissione e propagazione; aumentare la banda non riduce la propagazione.
- I modelli a strati dividono la comunicazione in livelli con protocolli propri; OSI fornisce il vocabolario (livelli da 1 a 7), TCP/IP descrive Internet; ogni livello incapsula i dati del superiore.
- I teoremi di Nyquist e Shannon fissano la capacità massima di un canale; codifiche di linea e modulazioni trasformano i bit in segnali, con un compromesso tra velocità e robustezza al rumore.
- Rame, fibra e radio hanno caratteristiche diverse di banda, distanza, costo e sicurezza.
- Il livello di collegamento delimita i frame, li indirizza con i MAC, rileva gli errori con il CRC e regola l'accesso al mezzo.
- Gli switch imparano gli indirizzi MAC e inoltrano i frame solo dove serve; le VLAN separano logicamente una LAN fisica; lo Spanning Tree elimina i cicli.
- ARP associa gli indirizzi IP ai MAC senza autenticazione: è la base dell'ARP spoofing.
- Gli attacchi al livello 2 si contrastano con 802.1X, segmentazione, DAI, DHCP snooping, port security, una configurazione accurata degli switch e la cifratura ai livelli superiori.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Un file di 1 MB (10<sup>6</sup> byte) viene inviato su un collegamento da 10 Mbit/s lungo 2000 km. Calcola il ritardo di trasmissione e quello di propagazione. Quale dei due domina?</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Qual è il prodotto banda-ritardo di un collegamento da 1 Gbit/s con RTT di 40 ms? Che cosa rappresenta?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Calcola la capacità di Nyquist di un canale da 4 kHz con 8 livelli e la capacità di Shannon di un canale da 1 MHz con rapporto segnale/rumore di 20 dB.</p>
<p class="esercizio"><span class="liv">◆</span> <b>4.</b> Quanti bit trasporta un simbolo 64-QAM? Quale velocità si ottiene con un milione di simboli al secondo?</p>
<p class="esercizio"><span class="liv">◆</span> <b>5.</b> A quale livello OSI operano: hub, switch, router, HTTP, TCP, Ethernet, IP, il cavo Cat 6?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Un'applicazione invia 100 byte di dati con TCP su IPv4 e Ethernet (intestazioni di 20, 20 e 18 byte). Quanti byte occupa il frame e qual è l'efficienza? Che cosa cambia con 1460 byte di dati?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Classifica questi indirizzi MAC (unicast o multicast, universale o locale): <code>00:1a:2b:3c:4d:5e</code>, <code>01:00:5e:7f:00:01</code>, <code>33:33:00:00:00:01</code>, <code>02:42:ac:11:00:02</code>.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Uno switch appena acceso ha A sulla porta 1, B sulla 2 e C sulla 3. Per ciascuno di questi frame, nell'ordine, indica su quali porte viene inoltrato e come cambia la tabella: A → B; B → A; C → A; A → broadcast.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Tre switch hanno identificatori (priorità, MAC) S1 = (32768, …:0a), S2 = (4096, …:ff), S3 = (32768, …:01). Quale diventa root bridge? Perché è una buona pratica impostare la priorità a mano?</p>
<p class="esercizio"><span class="liv">◆</span> <b>10.</b> Quante VLAN si possono identificare con 802.1Q? Quanti byte aggiunge il tag? Perché per far comunicare due VLAN serve un router?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Un host 192.168.1.10/24 con gateway 192.168.1.1 vuole contattare 8.8.8.8 e ha la cache ARP vuota. Di quale indirizzo chiede il MAC? Quali indirizzi MAC e IP compaiono nel frame che parte?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Nella cache ARP di un PC compaiono 192.168.1.1 e 192.168.1.35 con lo stesso indirizzo MAC. Che cosa può significare? Come verifichi?</p>
<p class="esercizio"><span class="liv">◆</span> <b>13.</b> Perché filtrare gli accessi alla rete in base all'indirizzo MAC non è una misura di sicurezza sufficiente?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> Spiega l'attacco di VLAN hopping con doppio tag. Perché funziona in una sola direzione? Quale configurazione lo impedisce?</p>

## !Laboratorio di programmazione

### Costruire e verificare un frame Ethernet

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆</span> Costruisci un frame con il suo FCS, analizzane l'intestazione e verifica che un errore di un bit venga rilevato.</p>

```python
import struct, zlib

def mac_str(b: bytes) -> str:
    return ":".join(f"{x:02x}" for x in b)

def costruisci_frame(dest: bytes, sorg: bytes, ethertype: int, dati: bytes) -> bytes:
    # riempimento fino al minimo di 46 byte di dati
    dati = dati.ljust(46, b"\x00")
    corpo = dest + sorg + struct.pack("!H", ethertype) + dati
    # CRC-32, trasmesso little-endian
    fcs = struct.pack("<I", zlib.crc32(corpo))
    return corpo + fcs

def analizza_frame(frame: bytes) -> dict:
    corpo, fcs = frame[:-4], frame[-4:]
    dest, sorg, tipo = struct.unpack("!6s6sH", corpo[:14])
    return {
        "destinazione": mac_str(dest),
        "sorgente": mac_str(sorg),
        "ethertype": hex(tipo),
        "broadcast": dest == b"\xff" * 6,
        "multicast": bool(dest[0] & 0x01),                  # bit I/G
        "locale": bool(sorg[0] & 0x02),                     # bit U/L della sorgente
        "fcs_valido": struct.unpack("<I", fcs)[0] == zlib.crc32(corpo),
        "lunghezza": len(frame),
    }

BROADCAST = b"\xff" * 6
SORGENTE = bytes.fromhex("daa1195b22c4")
f = costruisci_frame(BROADCAST, SORGENTE, 0x0806, b"richiesta ARP")
print(analizza_frame(f))
danneggiato = bytearray(f)
danneggiato[20] ^= 0x01                                     # un solo bit cambiato
# False
print("dopo un errore di un bit:", analizza_frame(bytes(danneggiato))["fcs_valido"])
```

Il frame risultante è lungo 64 byte, la dimensione minima di Ethernet (60 byte più l'FCS). Nota il formato `"!"` di `struct`: indica l'ordine dei byte di rete (*big-endian*), mentre l'FCS viaggia nell'ordine opposto. Gli errori di ordinamento dei byte sono tra i più frequenti nella programmazione di rete.

### Catturare i frame con un socket grezzo

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆</span> Su Linux, ricevi i primi dieci frame che passano dalle interfacce e stampane l'intestazione Ethernet.</p>

```c
#include <arpa/inet.h>
#include <linux/if_ether.h>
#include <stdio.h>
#include <sys/socket.h>
#include <unistd.h>

static void stampa_mac(const unsigned char *m) {
    printf("%02x:%02x:%02x:%02x:%02x:%02x", m[0], m[1], m[2], m[3], m[4], m[5]);
}

int main(void) {
    /* socket grezzo: riceve frame di ogni protocollo; servono i privilegi di root */
    int s = socket(AF_PACKET, SOCK_RAW, htons(ETH_P_ALL));
    if (s < 0) { perror("socket (serve sudo)"); return 1; }
    unsigned char buf[65536];
    for (int n = 0; n < 10; n++) {
        ssize_t len = recv(s, buf, sizeof buf, 0);
        if (len < (ssize_t)sizeof(struct ethhdr)) continue;
        const struct ethhdr *eth = (const struct ethhdr *)buf;
        unsigned tipo = ntohs(eth->h_proto);
        const char *nome = tipo == 0x0800 ? "IPv4" : tipo == 0x86DD ? "IPv6"
                         : tipo == 0x0806 ? "ARP" : "altro";
        stampa_mac(eth->h_source);
        printf(" -> ");
        stampa_mac(eth->h_dest);
        printf("  tipo 0x%04x %-5s %zd byte\n", tipo, nome, len);
    }
    close(s);
    return 0;
}
```

Compila con `gcc -Wall -o sniff sniff.c` ed esegui con `sudo ./sniff` mentre in un altro terminale lanci un `ping`. È, in piccolo, il cuore di `tcpdump` e Wireshark, che usano la libreria libpcap per fare lo stesso in modo portabile. Il fatto che servano i privilegi di root è una protezione: un utente qualunque non deve poter leggere il traffico degli altri.

### Analizzare gli indirizzi MAC

<p class="esercizio"><span class="lang">Java</span><span class="liv">◆</span> Scrivi una classe per gli indirizzi MAC che riconosca OUI, multicast, broadcast e indirizzi locali, e generi indirizzi casuali come quelli dei telefoni.</p>

```java
import java.security.SecureRandom;
import java.util.HexFormat;

public class Mac {
    private final byte[] b;

    Mac(String testo) {
        String hex = testo.replaceAll("[:\\-.]", "");
        if (!hex.matches("[0-9a-fA-F]{12}"))
            throw new IllegalArgumentException("MAC non valido: " + testo);
        b = HexFormat.of().parseHex(hex);
    }

    private Mac(byte[] b) { this.b = b; }

    boolean multicast() { return (b[0] & 0x01) != 0; }        // bit I/G
    boolean locale()    { return (b[0] & 0x02) != 0; }        // bit U/L
    boolean broadcast() {
        for (byte x : b) if (x != (byte) 0xff) return false;
        return true;
    }
    String oui() { return HexFormat.ofDelimiter(":").formatHex(b, 0, 3); }

    /** MAC casuale, unicast e amministrato localmente. */
    static Mac casuale() {
        byte[] r = new byte[6];
        new SecureRandom().nextBytes(r);
        // azzera I/G, imposta U/L
        r[0] = (byte) ((r[0] & 0xFC) | 0x02);
        return new Mac(r);
    }

    @Override
    public String toString() { return HexFormat.ofDelimiter(":").formatHex(b); }

    public static void main(String[] args) {
        String[] esempi = {"3c:22:fb:9a:1e:07", "DA-A1-19-5B-22-C4",
                           "01:00:5e:00:00:fb", "ff:ff:ff:ff:ff:ff"};
        for (String s : esempi) {
            Mac m = new Mac(s);
            System.out.printf("%s  OUI %s  %s  %s%s%n", m, m.oui(),
                    m.multicast() ? "multicast" : "unicast",
                    m.locale() ? "locale" : "universale",
                    m.broadcast() ? "  (broadcast)" : "");
        }
        Mac r = Mac.casuale();
        System.out.println("casuale: " + r + "  locale=" + r.locale()
                           + "  multicast=" + r.multicast());
    }
}
```

`HexFormat` richiede Java 17 o successivo. Come estensione, scarica dal sito dell'IEEE l'elenco pubblico degli OUI e fai stampare anche il nome del produttore.

### Codifiche di linea e capacità

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆</span> Disegna le codifiche NRZ, NRZI e Manchester e calcola i limiti di Nyquist e Shannon.</p>

```javascript
// codifiche di linea: due livelli per ogni bit (1 = alto, 0 = basso)
const nrz = (bit) => bit.flatMap((b) => [b, b]);
// IEEE 802.3
const manchester = (bit) => bit.flatMap((b) => (b ? [0, 1] : [1, 0]));
function nrzi(bit) {
  let livello = 0;
  return bit.flatMap((b) => { if (b) livello ^= 1; return [livello, livello]; });
}
const disegna = (liv) => liv.map((x) => (x ? "‾" : "_")).join("");

const bit = [1, 0, 1, 1, 0, 0, 0, 1];
console.log("bit        ", bit.join("  "));
console.log("NRZ        ", disegna(nrz(bit)));
console.log("NRZI       ", disegna(nrzi(bit)));
console.log("Manchester ", disegna(manchester(bit)));

// limiti teorici della capacità di un canale
const nyquist = (banda, livelli) => 2 * banda * Math.log2(livelli);
const shannon = (banda, snrDb) => banda * Math.log2(1 + 10 ** (snrDb / 10));
// risultati: 24000, 30.9 e 166
console.log(`Nyquist 3 kHz, 16 livelli: ${nyquist(3000, 16)} bit/s`);
console.log(`Shannon 3100 Hz, 30 dB: ${(shannon(3100, 30) / 1e3).toFixed(1)} kbit/s`);
console.log(`Shannon 20 MHz, 25 dB: ${(shannon(20e6, 25) / 1e6).toFixed(0)} Mbit/s`);
```

Come estensione, disegna le forme d'onda in una pagina web con un elemento `<canvas>`, e aggiungi la codifica 4B/5B usando la sua tabella standard.

### Un rilevatore di ARP spoofing

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Leggi la cache dei vicini di Linux e segnala gli indirizzi MAC che rispondono per più IP, con gravità alta se tra questi c'è il gateway.</p>

```python
import collections, subprocess

def leggi_vicini():
    """Coppie (IP, MAC) della cache ARP/NDP di un sistema Linux."""
    esito = subprocess.run(["ip", "neigh", "show"], capture_output=True, text=True)
    righe = esito.stdout
    return analizza(righe)

def analizza(testo):
    coppie = []
    for riga in testo.splitlines():
        campi = riga.split()
        if "lladdr" in campi:
            coppie.append((campi[0], campi[campi.index("lladdr") + 1].lower()))
    return coppie

def sospetti(coppie, gateway=None):
    per_mac = collections.defaultdict(set)
    for ip, mac in coppie:
        per_mac[mac].add(ip)
    avvisi = []
    for mac, ips in per_mac.items():
        if len(ips) > 1:
            gravita = "ALTA" if gateway in ips else "media"
            avvisi.append(f"[{gravita}] {mac} risponde per {', '.join(sorted(ips))}")
    return avvisi

ESEMPIO = """192.168.1.1 dev eth0 lladdr 08:00:27:5e:01:99 REACHABLE
192.168.1.20 dev eth0 lladdr 08:00:27:aa:bb:cc STALE
192.168.1.35 dev eth0 lladdr 08:00:27:5e:01:99 REACHABLE"""

avvisi = sospetti(analizza(ESEMPIO), gateway="192.168.1.1")
print("\n".join(avvisi) or "nessuna anomalia")
# su un sistema reale: print(sospetti(leggi_vicini(), gateway="192.168.1.1"))
```

Sull'esempio il programma stampa `[ALTA] 08:00:27:5e:01:99 risponde per 192.168.1.1, 192.168.1.35`: l'host .35 si sta spacciando per il gateway. Due IP con lo stesso MAC non sono sempre un attacco (un router con più indirizzi, un server con IP virtuali), per questo serve conoscere la propria rete. Come estensione, esegui il controllo ogni 10 secondi e registra in un file ogni cambio di MAC per lo stesso IP.

### Il livello 2 dalla riga di comando

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆</span> Esplora interfacce, vicini e traffico di livello 2 su Linux.</p>

```bash
ip -br link                              # interfacce, stato e indirizzi MAC
ip neigh show                            # cache ARP (IPv4) e NDP (IPv6)
ethtool eth0 | grep -E 'Speed|Duplex|Link detected'   # velocità negoziata
bridge fdb show | head                   # tabella MAC di un bridge Linux
sudo tcpdump -i eth0 -e -n arp           # solo ARP, con gli indirizzi MAC (-e)
sudo tcpdump -i eth0 -e -n -c 20 'ether broadcast'    # i broadcast della LAN
```

<p class="esercizio"><span class="lang">PowerShell</span><span class="liv">◆</span> Le stesse informazioni su Windows, con un controllo dei MAC duplicati.</p>

```powershell
Get-NetAdapter | Select-Object Name, Status, LinkSpeed, MacAddress
Get-NetNeighbor -AddressFamily IPv4 |
    Where-Object State -ne 'Unreachable' |
    Group-Object LinkLayerAddress |
    Where-Object Count -gt 1 |
    ForEach-Object { "MAC $($_.Name): $($_.Group.IPAddress -join ', ')" }
```

## !Progetto del capitolo

!!! progetto "Progetto: il simulatore di uno switch"
    **Obiettivo.** Realizzare in Python un simulatore di switch Ethernet con apprendimento degli indirizzi, VLAN e port security, per vedere in azione i meccanismi del capitolo e gli attacchi che li sfruttano.

    **Specifica minima.**

    1. Classi `Host`, `Frame` e `Switch`; ogni porta ha un tipo (accesso o trunk) e una VLAN (o un insieme di VLAN per i trunk).
    2. Tabella MAC con apprendimento, scadenza delle voci dopo un tempo configurabile e capacità massima.
    3. Inoltro, filtraggio e inondazione, sempre limitati alla VLAN del frame; tag 802.1Q aggiunti e tolti sulle porte trunk.
    4. Due switch collegati da un trunk e uno scenario di prova con almeno sei host su due VLAN.
    5. La simulazione di un attacco di MAC flooding, che mostri come lo switch, a tabella piena, inizi a inondare il traffico verso tutte le porte.
    6. La port security: al massimo *N* indirizzi per porta, con disattivazione della porta in caso di violazione e un messaggio di log.

    **Estensioni.** Una versione semplificata dello Spanning Tree su tre switch ad anello, con elezione del root e blocco di una porta; un registro degli eventi in formato JSON leggibile da uno strumento di analisi.

    **Collegamento con la sicurezza.** Confrontare il comportamento della rete con e senza port security sotto attacco, e scrivere una breve guida di configurazione sicura per gli switch di una scuola.

    **Valutazione suggerita.** Correttezza della simulazione (35%), scenario di attacco e difesa (25%), qualità del codice e test (20%), guida di configurazione (20%).

## !Soluzioni degli esercizi di teoria

1. Trasmissione: 8 · 10<sup>6</sup> bit / 10<sup>7</sup> bit/s = 0,8 s. Propagazione: 2 · 10<sup>6</sup> m / 2 · 10<sup>8</sup> m/s = 10 ms. Domina la trasmissione.
2. 10<sup>9</sup> bit/s × 0,04 s = 4 · 10<sup>7</sup> bit = 5 MB: è la quantità di dati in volo sul collegamento, cioè quanti dati bisogna poter inviare senza attendere conferme per sfruttare tutta la banda.
3. Nyquist: 2 × 4000 × log<sub>2</sub> 8 = 24.000 bit/s. Shannon: 20 dB corrispondono a *S*/*N* = 100, quindi 10<sup>6</sup> × log<sub>2</sub> 101 ≈ 6,66 Mbit/s.
4. log<sub>2</sub> 64 = 6 bit per simbolo; 6 Mbit/s.
5. Hub: 1; switch: 2; router: 3; HTTP: 7; TCP: 4; Ethernet: 1 e 2; IP: 3; cavo Cat 6: 1.
6. 100 + 20 + 20 + 18 = 158 byte, efficienza 100/158 ≈ 63%. Con 1460 byte di dati il frame è di 1518 byte, efficienza circa 96%.
7. `00:1a:2b:3c:4d:5e`: unicast universale. `01:00:5e:7f:00:01`: multicast universale (multicast IPv4). `33:33:00:00:00:01`: multicast locale (multicast IPv6, tutti i nodi). `02:42:ac:11:00:02`: unicast locale (tipico dei container Docker).
8. A → B: impara A sulla porta 1, B è sconosciuto, inonda su 2 e 3. B → A: impara B sulla 2, inoltra solo sulla 1. C → A: impara C sulla 3, inoltra sulla 1. A → broadcast: inonda su 2 e 3 (la tabella non cambia, A è già noto).
9. Vince S2, che ha la priorità più bassa; il MAC conta solo a parità di priorità. Impostare la priorità a mano garantisce che il root sia uno switch centrale e potente; altrimenti vince quello con il MAC più basso, spesso il più vecchio, e il traffico segue percorsi inefficienti.
10. 12 bit danno 4096 valori, di cui 0 e 4095 riservati: 4094 VLAN. Il tag aggiunge 4 byte. Le VLAN sono domini di broadcast separati: un host non può raggiungere con ARP un host di un'altra VLAN, quindi serve un dispositivo di livello 3 che instradi tra le due reti IP.
11. 8.8.8.8 non è nella sua rete (192.168.1.0/24), quindi chiede il MAC del gateway 192.168.1.1. Il frame ha MAC sorgente del PC, MAC destinazione del gateway, IP sorgente 192.168.1.10 e IP destinazione 8.8.8.8.
12. Può essere un ARP spoofing in cui l'host .35 si spaccia per il gateway. Si verifica confrontando il MAC con quello reale del router (etichetta, interfaccia di gestione), controllando i log dello switch per vedere su quale porta si trova quel MAC e catturando il traffico ARP con `tcpdump`.
13. Perché l'indirizzo MAC viene dichiarato dal dispositivo stesso e si cambia con un comando; un attaccante può osservare gli indirizzi autorizzati in rete (o sull'etichetta di una stampante) e usarli.
14. L'attaccante, su una porta della VLAN nativa del trunk, invia un frame con due tag: il primo con la VLAN nativa, il secondo con la VLAN bersaglio. Il primo switch toglie il tag esterno (la VLAN nativa viaggia senza tag) e inoltra sul trunk; il secondo switch legge il tag interno e consegna il frame nella VLAN bersaglio. Le risposte non possono tornare indietro perché la vittima risponde normalmente nella propria VLAN. Si impedisce usando come VLAN nativa una VLAN inutilizzata, non assegnando mai porte di accesso alla VLAN nativa, o imponendo il tag anche sulla VLAN nativa.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 16 ore: reti e prestazioni (2 ore), modelli a strati (2 ore), livello fisico (3 ore), Ethernet e switch (3 ore), VLAN e STP (3 ore), ARP e sicurezza del livello 2 (3 ore).
    - **Laboratorio pratico**: Wireshark è lo strumento più efficace per insegnare le reti: far catturare agli studenti il proprio traffico e far trovare in ogni pacchetto le intestazioni dei vari livelli rende concreto l'incapsulamento. Cisco Packet Tracer (gratuito con un account Cisco Networking Academy) e GNS3 permettono di costruire reti con switch, VLAN e STP senza hardware.
    - **Attività manuali**: crimpare un cavo RJ45 secondo lo standard T568B e verificarlo con un tester resta un'esperienza utile e apprezzata. Una sfida divertente è far "recitare" lo switch: uno studente con una tabella su un foglio riceve bigliettini dagli altri e decide a chi passarli.
    - **Attacchi solo in laboratorio**: ARP spoofing e MAC flooding vanno mostrati solo su una rete isolata (macchine virtuali o uno switch dedicato), ricordando le conseguenze legali. È l'occasione per un primo discorso di etica professionale.
    - **Errori comuni**: confondere banda e latenza; pensare che lo switch "conosca" gli host senza che abbiano mai trasmesso; credere che le VLAN siano di per sé una barriera di sicurezza completa; confondere indirizzi MAC e IP.
    - **Verifica**: gli esercizi 1–8, 10 e 11 sono adatti allo scritto; 9, 12–14 all'orale o a una prova pratica con Packet Tracer.

## !Letture consigliate

- J. F. Kurose, K. W. Ross, *Computer Networking: A Top-Down Approach*, 8ª edizione, Pearson. Il testo più usato nei corsi universitari, dall'applicazione verso il basso, con ottimi laboratori Wireshark.
- A. S. Tanenbaum, N. Feamster, D. Wetherall, *Computer Networks*, 6ª edizione, Pearson. Approccio dal basso verso l'alto, molto completo sul livello fisico e di collegamento.
- W. R. Stevens, K. R. Fall, *TCP/IP Illustrated, Volume 1*, 2ª edizione, Addison-Wesley. I protocolli spiegati con catture reali; un classico.
- R. Perlman, *Interconnections: Bridges, Routers, Switches, and Internetworking Protocols*, 2ª edizione, Addison-Wesley. Scritto dall'ideatrice dello Spanning Tree, spiega il perché delle scelte di progetto.
- C. Sanders, *Practical Packet Analysis*, 3ª edizione, No Starch Press. Introduzione pratica a Wireshark e all'analisi del traffico, anche per la sicurezza.

