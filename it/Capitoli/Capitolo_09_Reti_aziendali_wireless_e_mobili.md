<p class="lead">Conoscere i protocolli non basta per costruire una rete: bisogna organizzarli in un'architettura che regga la crescita, tolleri i guasti, si possa gestire e sia difendibile. Questo capitolo passa dalla teoria alla progettazione di reti reali, quelle di una scuola, di un'azienda o di un data center, e affronta i due mondi in cui la rete esce dai cavi: il Wi-Fi e le reti mobili, dove chiunque si trovi nel raggio del segnale può ascoltare e trasmettere.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - progettare una rete aziendale con il modello gerarchico e riconoscere l'architettura spine-leaf dei data center;
    - prevedere ridondanza dei gateway, cablaggio strutturato e documentazione;
    - descrivere i servizi di infrastruttura (DNS e DHCP interni, directory, NTP, log, monitoraggio) e i principi di automazione;
    - confrontare gli standard Wi-Fi, scegliere bande e canali e spiegare il problema del terminale nascosto;
    - descrivere WEP, WPA2 e WPA3, l'autenticazione Enterprise con 802.1X e gli attacchi alle reti wireless;
    - descrivere l'architettura delle reti mobili dal 2G al 5G e i loro punti deboli;
    - riconoscere le tecnologie dell'Internet delle cose e i rischi che portano;
    - inquadrare l'accesso remoto, dalle VPN al modello Zero Trust.

## Progettare una rete aziendale

### Il modello gerarchico

Una rete che collega qualche decina di dispositivi può essere un singolo switch. Con centinaia o migliaia di dispositivi serve una struttura. Il **modello gerarchico a tre livelli**, diffuso da Cisco e ormai standard di fatto, divide la rete in:

- **accesso**: gli switch a cui si collegano PC, telefoni, stampanti e access point; qui si applicano le VLAN, l'802.1X e la port security (capitolo 6);
- **distribuzione**: aggrega gli switch di accesso di un edificio o di un piano, instrada tra le VLAN e applica le politiche di filtraggio;
- **nucleo** (*core*): la dorsale ad alta velocità che collega i blocchi di distribuzione, il data center e l'uscita verso Internet; deve essere veloce e affidabile, senza elaborazioni costose.

<figure>
<img src="fig/c09_gerarchico.svg" alt="">
<figcaption>Figura – Il modello gerarchico di una rete di campus: accesso, distribuzione e nucleo, con collegamenti ridondanti tra i livelli. Nelle reti più piccole distribuzione e nucleo coincidono (collapsed core).</figcaption>
</figure>

Nelle reti di medie dimensioni, come quella di una scuola, distribuzione e nucleo si fondono in un unico livello (*collapsed core*), spesso realizzato con una coppia di switch di livello 3 ridondanti. Il modello ha tre vantaggi: ogni livello ha un compito chiaro, un guasto resta confinato nel proprio blocco e la rete cresce aggiungendo blocchi invece di riprogettare tutto.

### L'architettura spine-leaf

Nei data center il traffico è diverso: più che tra client e Internet ("nord-sud") scorre tra server ("est-ovest"), per esempio tra un'applicazione e il suo database. L'architettura **spine-leaf** risponde a questa esigenza: ogni switch **leaf**, a cui si collegano i server, è connesso a **tutti** gli switch **spine**, e gli spine non sono collegati tra loro. Qualunque coppia di server è separata da esattamente tre salti (leaf, spine, leaf), e il traffico si distribuisce su tutti i percorsi in parallelo con il routing a costo uguale (ECMP). Per aumentare la capacità si aggiunge uno spine, per aumentare le porte si aggiunge un leaf.

### Ridondanza del gateway

Gli host hanno un solo gateway predefinito: se quel router si guasta, restano isolati anche se ne esiste un secondo. I protocolli di **ridondanza del primo salto** risolvono il problema facendo condividere a due o più router un **indirizzo IP virtuale** (e un MAC virtuale), configurato come gateway su tutti gli host: un router è attivo, l'altro è pronto a subentrare in pochi secondi. Lo standard è **VRRP** (RFC 9568); Cisco usa anche il proprietario **HSRP**. Come per gli altri protocolli di questo livello, i messaggi vanno autenticati, altrimenti un dispositivo malevolo potrebbe proclamarsi gateway attivo.

### Cablaggio strutturato e locali tecnici

Il **cablaggio strutturato** (norme ISO/IEC 11801 ed EN 50173) organizza la rete fisica di un edificio in modo standard:

- il **cablaggio orizzontale** collega ogni presa di rete all'armadio di piano, con cavi in rame lunghi al massimo 90 metri più 10 metri di bretelle;
- il **cablaggio verticale** (dorsale di edificio) collega gli armadi di piano al locale tecnico principale, di solito in fibra;
- il **cablaggio di campus** collega gli edifici tra loro, in fibra.

Ogni presa e ogni cavo sono etichettati e documentati. Negli armadi rack, i **pannelli di permutazione** (*patch panel*) permettono di collegare le prese agli switch con brevi bretelle, cambiando il collegamento senza toccare i cavi nei muri. I locali tecnici devono essere chiusi a chiave, con alimentazione protetta da UPS e un'adeguata ventilazione: la sicurezza fisica della rete parte da qui.

!!! esperienza "Dall'esperienza"
    Nella prefazione ho raccontato dei tre giorni passati a cercare il guasto che aveva fermato tutta la rete del conservatorio, finché non abbiamo scoperto che qualcuno aveva staccato la spina del rack in presidenza per usare l'aspirapolvere. Un armadio di rete in una stanza aperta a tutti è un rischio vero: i locali tecnici vanno chiusi.


### Documentare la rete

Una rete non documentata è una rete che non si può difendere: non si protegge ciò che non si sa di avere. La documentazione minima comprende:

- lo **schema logico** (VLAN, sottoreti, router, firewall, collegamenti) e quello **fisico** (armadi, apparati, prese);
- il **piano di indirizzamento** (capitolo 7), con le assegnazioni statiche e gli intervalli DHCP;
- l'**inventario** degli apparati con modello, versione del firmware, numero di serie e scadenza del supporto;
- le **configurazioni** salvate e versionate (anche in un repository Git), per confrontarle e ripristinarle;
- le **credenziali** di gestione, conservate in un gestore di password condiviso e mai su fogli o file in chiaro.

## I servizi dell'infrastruttura

### DNS, DHCP e directory

Ogni rete aziendale si appoggia su alcuni servizi centrali:

- **DHCP** e **DNS interni**, con zone per i nomi dei server e degli apparati; il DNS interno spesso filtra anche i domini malevoli noti;
- un **servizio di directory**, che centralizza utenti, gruppi, computer e politiche: nelle reti Windows è **Active Directory**, basato su LDAP e Kerberos (capitolo 35); nel mondo Linux si usano OpenLDAP o FreeIPA; sempre più spesso la directory è un servizio cloud come Microsoft Entra ID;
- **RADIUS**, che autentica gli accessi alla rete (802.1X, VPN, Wi-Fi Enterprise) interrogando la directory.

### Tempo, log e monitoraggio

- **NTP** sincronizza gli orologi: senza un orario coerente i log di apparati diversi non si possono correlare, i certificati sembrano scaduti e Kerberos rifiuta le autenticazioni (tollera di default solo cinque minuti di differenza).
- **Syslog** raccoglie i log degli apparati in un server centrale, da cui li legge il SIEM (capitolo 33): un attaccante che compromette un apparato non può cancellare i log già inviati altrove.
- **SNMP** (nella versione 3, con autenticazione e cifratura) permette di interrogare lo stato degli apparati: traffico sulle interfacce, temperatura, errori. Strumenti come Zabbix, LibreNMS o Prometheus ne fanno grafici e allarmi.
- **NetFlow** e **IPFIX** esportano dai router statistiche su ogni flusso di traffico (chi ha parlato con chi, quanto, su quali porte), preziose sia per la pianificazione sia per scoprire comportamenti anomali, come un PC che all'improvviso contatta centinaia di indirizzi.

### Automazione e reti definite dal software

Configurare a mano decine di switch è lento e soggetto a errori. Le reti moderne si gestiscono sempre più come codice (*infrastructure as code*): le configurazioni sono generate da modelli e applicate con strumenti come **Ansible** o tramite le API degli apparati, e ogni modifica passa da un repository con revisione e cronologia. Le **SDN** (capitolo 7) e le **SD-WAN**, che collegano le sedi di un'azienda scegliendo dinamicamente tra fibra, rete mobile e Internet, portano lo stesso principio su scala più ampia: un controller centrale decide le politiche, gli apparati le eseguono.

!!! sicurezza "Collegamento con la sicurezza"
    Le interfacce di gestione degli apparati sono tra i bersagli più ambiti: chi controlla uno switch o un firewall controlla il traffico che vi passa. Le buone pratiche sono una **rete di gestione separata** (*out-of-band*) o almeno una VLAN dedicata e filtrata, accesso solo tramite SSH o HTTPS con autenticazione centralizzata e a più fattori, registrazione di ogni comando eseguito, aggiornamento tempestivo del firmware (le vulnerabilità delle VPN e dei firewall sono tra le più sfruttate degli ultimi anni) e cambio di tutte le credenziali predefinite.

## Le reti wireless

### Gli standard IEEE 802.11

Il **Wi-Fi** è la famiglia di standard **IEEE 802.11** per le reti locali senza fili; il nome commerciale e la certificazione sono della Wi-Fi Alliance, che dal 2018 numera le generazioni.

| Standard | Nome | Anno | Bande | Velocità massima teorica | Novità principali |
|---|---|---|---|---|---|
| 802.11b | — | 1999 | 2,4 GHz | 11 Mbit/s | prima diffusione di massa |
| 802.11a/g | — | 1999/2003 | 5 / 2,4 GHz | 54 Mbit/s | OFDM |
| 802.11n | Wi-Fi 4 | 2009 | 2,4 e 5 GHz | 600 Mbit/s | MIMO, canali da 40 MHz |
| 802.11ac | Wi-Fi 5 | 2013 | 5 GHz | circa 3,5–6,9 Gbit/s | canali fino a 160 MHz, MU-MIMO in discesa |
| 802.11ax | Wi-Fi 6 / 6E | 2019 / 2020 | 2,4, 5 e 6 GHz | 9,6 Gbit/s | OFDMA, 1024-QAM, efficienza negli ambienti affollati |
| 802.11be | Wi-Fi 7 | 2024 | 2,4, 5 e 6 GHz | circa 46 Gbit/s | canali da 320 MHz, 4096-QAM, Multi-Link Operation |

Le velocità della tabella sono massimi teorici con molte antenne e canali larghissimi. Un singolo dispositivo reale ottiene una frazione di quei valori, e la banda di un access point è condivisa tra tutti i client associati: il Wi-Fi è un **mezzo condiviso** come la vecchia Ethernet a bus.

### Bande e canali

Il Wi-Fi usa bande di frequenza libere da licenza, condivise con altri dispositivi:

- **2,4 GHz**: buona propagazione attraverso i muri, ma solo 83,5 MHz di spettro. I canali sono larghi 20 MHz e distanziati di 5 MHz, quindi si sovrappongono: in Europa gli unici tre canali non sovrapposti sono **1, 6 e 11** (o 1, 5, 9, 13). È anche la banda di Bluetooth, dei forni a microonde e di molti dispositivi domestici;
- **5 GHz**: molti più canali, meno interferenze, ma portata minore; alcuni canali richiedono la **DFS** (*Dynamic Frequency Selection*), cioè l'abbandono del canale se si rileva un radar meteorologico;
- **6 GHz** (Wi-Fi 6E e 7): in Europa 480 MHz di spettro nuovo, accessibile solo ai dispositivi recenti e quindi privo di interferenze dei dispositivi vecchi.

<figure>
<img src="fig/c09_canali.svg" alt="">
<figcaption>Figura – I canali da 20 MHz della banda a 2,4 GHz: ogni canale si sovrappone ai vicini, e solo 1, 6 e 11 sono completamente separati. Sotto, un'assegnazione dei canali ad access point adiacenti che evita le interferenze.</figcaption>
</figure>

La potenza ricevuta diminuisce rapidamente con la distanza. Nel vuoto la **perdita in spazio libero** cresce di 6 dB ogni volta che si raddoppia la distanza: a 10 metri vale circa 60 dB a 2,4 GHz e 67 dB a 5,5 GHz, perché a frequenze più alte la perdita è maggiore. A questo si aggiungono le attenuazioni di muri, solai e persone: da pochi dB per una parete in cartongesso fino a 15–20 dB e oltre per un muro portante in cemento armato. Per questo una rete Wi-Fi aziendale si progetta con un **site survey**, che misura il segnale nei locali, e si realizza con molti access point a bassa potenza piuttosto che con pochi molto potenti.

### Accesso al mezzo e terminale nascosto

Una radio non può ascoltare mentre trasmette, quindi il Wi-Fi non può rilevare le collisioni come faceva Ethernet. Usa il **CSMA/CA**: prima di trasmettere ascolta il canale e attende un tempo casuale (*backoff*); ogni frame unicast ricevuto correttamente viene confermato con un ACK, e in assenza di conferma si ritrasmette.

C'è però un problema tipico delle radio: il **terminale nascosto**. Due client, A e C, sono entrambi in portata dell'access point B ma non si sentono tra loro (per la distanza o per un ostacolo). Ascoltando il canale lo trovano libero, trasmettono insieme e i loro segnali collidono in B. La soluzione opzionale è lo scambio **RTS/CTS**: A chiede il permesso (*Request To Send*), B risponde a tutti con *Clear To Send*, e C, che sente B, sa di dover tacere per la durata indicata.

<figure>
<img src="fig/c09_nascosto.svg" alt="">
<figcaption>Figura – Il problema del terminale nascosto: A e C sono nel raggio dell'access point B ma non si sentono a vicenda. Il CTS inviato da B raggiunge entrambi e prenota il canale.</figcaption>
</figure>

### Associazione e roaming

Un access point annuncia la rete con frame **beacon** periodici che contengono l'**SSID** (il nome della rete) e le capacità supportate; il **BSSID** è l'indirizzo MAC della radio dell'access point. Un client si **autentica** e si **associa** a un access point; quando si sposta e il segnale cala, passa a un altro access point della stessa rete (**roaming**). Le reti aziendali usano **controller** (fisici o in cloud) che gestiscono centralmente decine o centinaia di access point, assegnano canali e potenze e coordinano il roaming veloce (802.11r).

!!! esperienza "Dall'esperienza"
    Al conservatorio il Wi-Fi era il problema più frequente: con tanti studenti collegati insieme si formavano colli di bottiglia, e i telefoni restavano agganciati a metà tra due access point. Alla fine abbiamo convogliato tutti gli accessi Wi-Fi in un unico tunnel, separato dalle prese Ethernet.


## La sicurezza delle reti wireless

### Perché il Wi-Fi è diverso

In una rete cablata un attaccante deve collegarsi fisicamente; nel Wi-Fi gli basta essere nel raggio del segnale, che spesso arriva in strada o nel parcheggio con un'antenna direzionale. Può ascoltare tutto il traffico in aria e trasmettere frame a piacere. La sicurezza deve quindi garantire che solo i dispositivi autorizzati accedano alla rete e che il traffico sia cifrato.

### Da WEP a WPA3

- **WEP** (1999) cifrava con RC4 usando un vettore di inizializzazione di soli 24 bit concatenato alla chiave. I vettori si ripetevano dopo poche migliaia di pacchetti e, per una debolezza di RC4 nota dal 2001 (attacco di Fluhrer, Mantin e Shamir), la chiave si poteva ricavare. Dal 2007 bastano pochi minuti. WEP non va mai usato.
- **WPA** (2003) fu una soluzione di emergenza compatibile con l'hardware esistente (TKIP), oggi anch'essa deprecata.
- **WPA2** (2004) usa **AES-CCMP** ed è stato lo standard per quindici anni. In modalità **Personal** (PSK) tutti condividono una password, da cui si ricava la chiave principale; in modalità **Enterprise** ogni utente si autentica individualmente con **802.1X**.
- **WPA3** (2018) sostituisce, in modalità Personal, lo scambio basato sulla password con **SAE** (*Simultaneous Authentication of Equals*, detto anche *Dragonfly*), che resiste agli attacchi a dizionario offline e offre forward secrecy; rende obbligatoria la protezione dei frame di gestione.

### Il four-way handshake e l'attacco a dizionario

In WPA2-Personal la password e l'SSID producono la **PMK** (*Pairwise Master Key*) con la funzione PBKDF2 (4096 iterazioni di HMAC-SHA1). Quando un client si connette, client e access point si scambiano quattro messaggi, il **four-way handshake**, in cui ciascuno invia un numero casuale e dimostra di conoscere la PMK con un codice di integrità (MIC), senza mai trasmetterla. Dai numeri casuali e dalla PMK si ricava la chiave della sessione.

<figure>
<img src="fig/c09_4way.svg" alt="">
<figcaption>Figura – Il four-way handshake di WPA2: ANonce e SNonce, combinati con la PMK derivata dalla password, producono la chiave di sessione (PTK); i MIC dimostrano che entrambi conoscono la password.</figcaption>
</figure>

Il difetto è che chi cattura l'handshake (basta essere nei paraggi quando un client si connette, o forzarne la riconnessione) ha tutto ciò che serve per un **attacco a dizionario offline**: prova password candidate, calcola PMK e MIC e li confronta con quelli catturati, senza più interagire con la rete. Con le GPU si provano centinaia di migliaia di password al secondo: una password corta o presente in un dizionario cade rapidamente. Da qui la regola pratica: in WPA2-Personal la password deve essere lunga (almeno 15–20 caratteri) e casuale. WPA3-SAE elimina questo attacco, perché ogni tentativo richiede un'interazione con l'access point.

### Altri attacchi

| Attacco | Descrizione | Contromisure |
|---|---|---|
| **Deautenticazione** | frame di gestione falsificati disconnettono i client (per DoS o per catturare l'handshake alla riconnessione) | Protected Management Frames (802.11w), obbligatori in WPA3 |
| **Evil twin** | un access point falso con lo stesso SSID attira i client, spesso con un portale che chiede le credenziali | 802.1X con verifica del certificato del server, rilevamento degli AP non autorizzati (WIPS) |
| **KRACK** (2017) | la reinstallazione di una chiave già usata, forzata ritrasmettendo il terzo messaggio dell'handshake, azzerava i contatori e permetteva di decifrare il traffico | aggiornamento di client e access point |
| **WPS** | il PIN di 8 cifre si verifica in due metà, quindi bastano circa 11.000 tentativi | disattivare WPS |
| **Rogue AP** | un access point non autorizzato collegato alla rete cablata da un dipendente o da un attaccante | scansione radio e controllo delle porte (802.1X) |

### WPA2/WPA3 Enterprise

Nelle organizzazioni la soluzione corretta è la modalità **Enterprise**: ogni utente o dispositivo si autentica con le proprie credenziali tramite **802.1X** e un server RADIUS, che a sua volta consulta la directory. Il metodo di autenticazione (EAP) più sicuro è **EAP-TLS**, con certificati sia sul server sia sui client; **PEAP** con nome utente e password è più diffuso ma richiede che i client **verifichino il certificato del server**, altrimenti un evil twin può raccogliere le credenziali. I vantaggi sono enormi: chiavi diverse per ogni utente, revoca immediata dell'accesso di un singolo utente, assegnazione dinamica della VLAN in base al ruolo, log di chi si è collegato e quando. È la configurazione usata da **eduroam**, la rete Wi-Fi delle università e degli enti di ricerca disponibile in tutto il mondo con le credenziali del proprio ateneo.

!!! attenzione "Attenzione"
    Catturare handshake, inviare frame di deautenticazione o creare access point falsi su reti altrui è illegale, oltre che dannoso per gli utenti. Le esercitazioni si fanno con un proprio access point in un ambiente isolato. In Italia anche il disturbo delle comunicazioni radio è sanzionato.

## Le reti mobili

### Le generazioni

Le reti cellulari coprono il territorio con **celle**, ciascuna servita da una stazione radio base; le celle vicine usano frequenze o codici diversi per non interferire, e il telefono passa da una cella all'altra senza interrompere la comunicazione (*handover*). Dagli anni Ottanta si sono succedute cinque generazioni:

| Generazione | Tecnologie | Anni | Servizi principali | Velocità tipica |
|---|---|---|---|---|
| 1G | TACS (in Italia) | anni Ottanta | voce analogica | — |
| 2G | GSM, GPRS, EDGE | dal 1991 | voce digitale, SMS, dati lenti | decine di kbit/s |
| 3G | UMTS, HSPA | dal 2001 | dati mobili, videochiamate | da centinaia di kbit/s a decine di Mbit/s |
| 4G | LTE, LTE-Advanced | dal 2009 | rete tutta IP, voce su LTE (VoLTE) | decine o centinaia di Mbit/s |
| 5G | NR (*New Radio*) | dal 2019 | banda ultralarga, bassa latenza, moltissimi dispositivi | centinaia di Mbit/s, fino a Gbit/s |

Molti operatori europei hanno già spento o stanno spegnendo le reti 3G per riusarne le frequenze; il 2G sopravvive più a lungo per gli allarmi, i contatori e altri dispositivi a basso consumo.

### L'architettura

Una rete mobile si divide in due parti:

- la **rete di accesso radio** (RAN): le antenne e le stazioni base (eNodeB nel 4G, gNodeB nel 5G) che comunicano con i terminali;
- la **rete centrale** (*core*): autentica gli utenti, gestisce la mobilità e la tariffazione e collega la rete mobile a Internet. Nel 4G si chiama EPC; nel 5G il **5G Core** è un insieme di funzioni software che comunicano tramite API, eseguibili su server comuni e nel cloud.

Il 5G è stato progettato per tre famiglie di servizi: banda ultralarga per i consumatori (eMBB), comunicazioni ultraffidabili a bassa latenza per l'industria e i veicoli (URLLC) e connessione di un numero enorme di sensori (mMTC). Il **network slicing** permette di creare sulla stessa infrastruttura reti logiche separate con caratteristiche diverse, per esempio una per i servizi di emergenza e una per gli utenti comuni.

### Identità e autenticazione

Ogni abbonato è identificato da un numero univoco, l'**IMSI** (nel 5G **SUPI**), memorizzato nella **SIM** (o nella eSIM) insieme a una chiave segreta che condivide con l'operatore. L'autenticazione avviene con un protocollo di sfida-risposta (**AKA**): la rete invia un numero casuale, la SIM calcola la risposta con la chiave segreta, e da quel calcolo nascono anche le chiavi di cifratura della comunicazione radio. Dal 3G l'autenticazione è **reciproca**: anche il telefono verifica che la rete sia autentica. Nel 2G no, ed è questo il punto debole su cui si basano molti attacchi.

### I punti deboli delle reti mobili

- **IMSI catcher** (o "falsa cella"): una stazione base falsa, con un segnale più forte di quelle vere, induce i telefoni vicini a collegarsi e a rivelare il proprio IMSI; nel 2G, dove la rete non si autentica, può perfino intercettare le chiamate. Spesso si forza il telefono a scendere al 2G disturbando le bande superiori (**downgrade**). Il 5G cifra l'identificativo permanente con la chiave pubblica dell'operatore (SUCI), e i sistemi operativi recenti permettono di disattivare il 2G.
- **SS7 e Diameter**: i protocolli di segnalazione con cui gli operatori si scambiano informazioni sono nati in un circolo chiuso di soggetti fidati. Chi ottiene accesso alla rete di segnalazione (anche tramite un piccolo operatore compiacente) può localizzare un abbonato, deviarne le chiamate o intercettarne gli SMS. Per questo gli **SMS non sono un buon secondo fattore di autenticazione** per i servizi importanti.
- **SIM swapping**: l'attaccante convince l'operatore, con documenti falsi o complici interni, a trasferire il numero della vittima su una nuova SIM; da quel momento riceve i suoi SMS e i codici di recupero degli account. È stato usato in molti furti di criptovalute e di account sui social.

## L'Internet delle cose e le reti a corto raggio

### Le tecnologie

L'**Internet delle cose** (IoT) collega a Internet oggetti come sensori, telecamere, termostati, contatori, macchinari industriali e dispositivi medici. Usano tecnologie radio diverse a seconda della distanza, del consumo e della quantità di dati:

| Tecnologia | Portata | Velocità | Consumo | Usi tipici |
|---|---|---|---|---|
| NFC | pochi centimetri | centinaia di kbit/s | bassissimo | pagamenti, badge, carte d'identità elettroniche |
| Bluetooth Low Energy | decine di metri | fino a 2 Mbit/s | molto basso | dispositivi indossabili, sensori, localizzatori |
| Zigbee, Thread | decine di metri (rete a maglia) | 250 kbit/s | molto basso | domotica, illuminazione |
| Wi-Fi | decine di metri | elevata | alto | telecamere, elettrodomestici |
| LoRaWAN | chilometri | pochi kbit/s | bassissimo | sensori agricoli e urbani, contatori |
| NB-IoT, LTE-M | come la rete mobile | decine o centinaia di kbit/s | basso | contatori, tracciamento, allarmi |

Molti di questi dispositivi, come quelli basati su ESP32, sono veri computer completi, con sistema operativo, stack TCP/IP e firmware aggiornabile, e vanno trattati come tali.

### I rischi

L'IoT porta in rete dispositivi economici, prodotti in grandi quantità, spesso con password predefinite, servizi inutili attivi, firmware mai aggiornato e una vita utile più lunga del supporto del produttore. Nel 2016 la botnet **Mirai** infettò centinaia di migliaia di telecamere e videoregistratori provando una sessantina di combinazioni di nome utente e password predefinite via Telnet, e li usò per attacchi di negazione del servizio da oltre 1 Tbit/s; uno di essi, contro il fornitore DNS Dyn, rese irraggiungibili per ore siti come Twitter, Netflix e GitHub. Nel 2017 la famiglia di vulnerabilità **BlueBorne** permetteva di prendere il controllo di miliardi di dispositivi tramite Bluetooth, senza alcuna interazione dell'utente.

Le contromisure si applicano su più livelli: scegliere dispositivi con aggiornamenti garantiti, cambiare subito le credenziali, disattivare i servizi non necessari, e soprattutto **isolare l'IoT in reti separate** (una VLAN o un SSID dedicato) da cui non possa raggiungere i computer e i server. La normativa europea va nella stessa direzione: il **Cyber Resilience Act** del 2024 impone requisiti di sicurezza ai prodotti con componenti digitali venduti nell'Unione, con obblighi che entrano in vigore progressivamente fino al 2027.

!!! nota "Le reti industriali"
    Nelle fabbriche, nelle reti elettriche e negli impianti idrici operano i sistemi di **tecnologia operativa** (OT): controllori programmabili (PLC), sistemi SCADA, protocolli come Modbus, Profinet e DNP3. Sono stati progettati per reti isolate e spesso non hanno alcuna autenticazione: chi raggiunge un PLC può modificarne il funzionamento. L'attacco Stuxnet (scoperto nel 2010) agli impianti iraniani di arricchimento dell'uranio e gli attacchi alla rete elettrica ucraina del 2015 e 2016 hanno mostrato le conseguenze fisiche di questi attacchi. La sicurezza OT segue il modello a zone e condotti della norma IEC 62443 e ne parleremo nel capitolo 37.

## Accesso remoto e Zero Trust

### Le VPN di accesso remoto

Per lavorare da casa o in viaggio, gli utenti si collegano alla rete aziendale con una **VPN di accesso remoto** (capitolo 7): un software sul dispositivo crea un tunnel cifrato verso un concentratore aziendale, e il dispositivo si comporta come se fosse in ufficio. Le VPN funzionano, ma hanno due problemi. Il concentratore è esposto su Internet e le sue vulnerabilità sono tra le più sfruttate dai gruppi di ransomware; e una volta dentro, l'utente (o l'attaccante che ne ha rubato le credenziali) raggiunge spesso molto più di quanto gli serve.

### Il modello Zero Trust

Il modello tradizionale, detto "a castello e fossato", considera fidato tutto ciò che sta dentro il perimetro. Ma con il cloud, il lavoro da remoto e i dispositivi personali il perimetro si è dissolto, e gli attacchi reali dimostrano che un attaccante entrato una volta si muove liberamente all'interno. Il modello **Zero Trust**, descritto dal NIST nella pubblicazione SP 800-207, parte dal principio opposto: **nessuna fiducia implicita** in base alla posizione nella rete. In pratica:

- ogni accesso a una risorsa viene autorizzato singolarmente, in base all'identità dell'utente, allo stato del dispositivo (aggiornato, gestito, con antivirus attivo) e al contesto;
- l'autenticazione è forte e a più fattori, e viene ripetuta quando il rischio cambia;
- gli utenti ottengono accesso alle singole applicazioni, non all'intera rete (**ZTNA**, *Zero Trust Network Access*);
- la rete è **microsegmentata**, così un dispositivo compromesso raggiunge solo ciò che gli serve;
- tutto viene registrato e analizzato.

Zero Trust non è un prodotto ma un'architettura, da adottare per gradi. Ne vedremo le componenti (identità, segmentazione, controllo degli accessi) nei capitoli 28 e 29.

!!! sicurezza "Collegamento con la sicurezza"
    In questo capitolo ricorre sempre la stessa lezione: le reti nascono per collegare, e ogni tecnologia (ARP, il DHCP, il Wi-Fi con password condivisa, la segnalazione SS7, i protocolli industriali) è stata progettata prima per funzionare e solo dopo per resistere agli attacchi. La sicurezza di una rete reale si costruisce sovrapponendo controlli indipendenti (segmentazione, autenticazione forte, cifratura, monitoraggio) in modo che la caduta di uno non comprometta tutto: è la **difesa in profondità**, che ritroveremo in tutta la Parte V.

## !Riepilogo

- Le reti di campus seguono il modello gerarchico (accesso, distribuzione, nucleo); i data center l'architettura spine-leaf, ottimizzata per il traffico tra server.
- VRRP rende ridondante il gateway; il cablaggio strutturato e una documentazione aggiornata sono la base per gestire e difendere la rete.
- DNS e DHCP interni, directory, RADIUS, NTP, syslog, SNMPv3 e NetFlow sono i servizi che tengono in piedi e osservabile un'infrastruttura; l'automazione riduce gli errori.
- Il Wi-Fi è un mezzo condiviso: va progettato con un site survey, scegliendo bande e canali (1, 6, 11 a 2,4 GHz) e molti access point a bassa potenza; il CSMA/CA e l'RTS/CTS gestiscono l'accesso al mezzo.
- WEP e TKIP sono violati; WPA2-Personal è esposto ad attacchi a dizionario offline se la password è debole; WPA3-SAE e soprattutto la modalità Enterprise con 802.1X ed EAP-TLS sono le scelte corrette.
- Le reti mobili hanno autenticazione reciproca dal 3G in poi, ma restano esposte a falsi ripetitori, attacchi alla segnalazione SS7 e SIM swapping: gli SMS non sono un buon secondo fattore.
- L'IoT moltiplica i dispositivi poco sicuri: vanno scelti con cura, configurati e isolati in reti separate.
- Il modello Zero Trust sostituisce la fiducia basata sulla posizione nella rete con verifiche continue su identità, dispositivo e contesto.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Descrivi i tre livelli del modello gerarchico. In quale livello configuri l'802.1X? In quale l'instradamento tra le VLAN?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>2.</b> Un data center ha 4 switch spine e 20 leaf. Quanti collegamenti servono tra i due livelli? Quanti switch attraversa il traffico tra due server su leaf diversi? Che cosa succede se si guasta uno spine?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Due router condividono con VRRP il gateway 192.168.10.1 con priorità 120 e 100 e annunci ogni secondo. Quale router è attivo? Dopo quanto tempo, circa, il secondo subentra se il primo si guasta?</p>
<p class="esercizio"><span class="liv">◆</span> <b>4.</b> Qual è la lunghezza massima di un collegamento orizzontale in rame nel cablaggio strutturato? Perché il cablaggio tra gli edifici si fa in fibra?</p>
<p class="esercizio"><span class="liv">◆</span> <b>5.</b> Elenca tre problemi che si presentano se gli orologi degli apparati e dei server non sono sincronizzati.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Perché a 2,4 GHz si usano solo i canali 1, 6 e 11? Perché è sconsigliato usare canali da 40 MHz in questa banda?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Calcola la perdita in spazio libero a 20 m e 2,4 GHz. Con un access point da 20 dBm e 2 dB di guadagno complessivo delle antenne, quanto vale il segnale ricevuto senza ostacoli? E dietro due muri da 12 dB?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Spiega il problema del terminale nascosto e perché il CSMA/CA da solo non lo risolve.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Una rete WPA2-Personal usa una password di 10 lettere minuscole scelte a caso. Quanto tempo serve, nel caso peggiore, per provarle tutte a un milione di tentativi al secondo dopo aver catturato l'handshake? E se la password fosse una parola del dizionario italiano?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Elenca quattro vantaggi di WPA2/WPA3-Enterprise rispetto alla modalità Personal per la rete di una scuola. Perché con PEAP è essenziale che i client verifichino il certificato del server?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Una scansione mostra la rete «Scuola-Didattica» annunciata da cinque access point in WPA2-Enterprise e da uno aperto, con un BSSID amministrato localmente. Che cosa sospetti? Che cosa fai?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Perché gli SMS sono un secondo fattore di autenticazione debole? Quali alternative consiglieresti?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Una scuola vuole installare 40 telecamere IP, un sistema di controllo degli accessi e termostati intelligenti. Proponi come collegarli alla rete per limitarne i rischi.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>14.</b> Confronta una VPN di accesso remoto tradizionale con un approccio Zero Trust dal punto di vista di un attaccante che ha rubato le credenziali di un dipendente.</p>

## !Laboratorio di programmazione

### Assegnare i canali agli access point

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Assegna i canali 1, 6 e 11 agli access point di un piano evitando che quelli vicini usino lo stesso canale, con la colorazione greedy di un grafo.</p>

```python
import math

# access point con coordinate in metri (pianta di un piano della scuola)
AP = {"Aula 1": (5, 5), "Aula 2": (20, 5), "Aula 3": (35, 5), "Lab": (50, 5),
      "Corridoio": (27, 15), "Aula 4": (5, 25), "Aula 5": (20, 25),
      "Biblioteca": (40, 25)}
CANALI = [1, 6, 11]
# oltre questa distanza due AP non si disturbano (semplificazione)
RAGGIO_INTERFERENZA = 22

def distanza(a, b):
    return math.dist(AP[a], AP[b])

# grafo dei conflitti: un arco tra AP abbastanza vicini da interferire
vicini = {a: [b for b in AP if b != a and distanza(a, b) < RAGGIO_INTERFERENZA]
          for a in AP}

# colorazione greedy (capitolo 4): prima gli AP con più vicini
assegnati = {}
for ap in sorted(AP, key=lambda a: -len(vicini[a])):
    usati = {assegnati[v] for v in vicini[ap] if v in assegnati}
    liberi = [c for c in CANALI if c not in usati]
    if liberi:
        assegnati[ap] = liberi[0]
    else:   # nessun canale libero: si riusa quello del vicino più lontano
        gia = [v for v in vicini[ap] if v in assegnati]
        piu_lontano = max(gia, key=lambda v: distanza(ap, v))
        assegnati[ap] = assegnati[piu_lontano]
        print(f"attenzione: {ap} condivide il canale con {piu_lontano}")

for ap in AP:
    conflitti = [v for v in vicini[ap] if assegnati[v] == assegnati[ap]]
    print(f"{ap:11s} canale {assegnati[ap]:2d}   vicini: {len(vicini[ap])}   "
          f"conflitti: {conflitti or '-'}")
```

Con questa pianta tutti gli access point ricevono un canale senza conflitti. Riduci la distanza tra gli AP o aumenta il raggio di interferenza e osserva quando tre canali non bastano più: è il motivo per cui le reti dense usano la banda a 5 GHz, con molti più canali. Il problema è la colorazione di un grafo, NP-completo in generale (capitolo 4): i controller Wi-Fi usano euristiche simili a questa.

### Il costo di un attacco a dizionario su WPA2

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Calcola la PMK di WPA2 con PBKDF2, simula un attacco a dizionario e stima il tempo necessario per spazi di password diversi.</p>

```python
import hashlib, time

def pmk(password: str, ssid: str) -> bytes:
    """PMK di WPA2-Personal: PBKDF2-HMAC-SHA1, 4096 iterazioni, 256 bit."""
    return hashlib.pbkdf2_hmac("sha1", password.encode(), ssid.encode(), 4096, 32)

SSID = "Laboratorio-Test"
# semplificazione: nella realtà si confronta il MIC dell'handshake catturato
segreta = pmk("primavera2024", SSID)

dizionario = ["password", "12345678", "qwertyuiop", "laboratorio", "primavera2023",
              "primavera2024", "estate2024"]
inizio = time.perf_counter()
for tentativo, parola in enumerate(dizionario, 1):
    if pmk(parola, SSID) == segreta:
        print(f"password trovata dopo {tentativo} tentativi: {parola!r}")
        break
durata = (time.perf_counter() - inizio) / tentativo
print(f"tempo per tentativo su questa CPU: {durata * 1000:.1f} ms")

def leggibile(secondi: float) -> str:
    unita = (("anni", 31_557_600), ("giorni", 86_400), ("ore", 3600), ("minuti", 60))
    for nome, durata in unita:
        if secondi >= durata:
            return f"{secondi / durata:,.1f} {nome}"
    return f"{secondi:.1f} secondi"

# stime con una GPU moderna, circa un milione di PMK al secondo
spazi = [("8 cifre", 10**8), ("8 minuscole", 26**8),
         ("4 parole Diceware", 7776**4), ("12 caratteri casuali", 62**12)]
for descrizione, spazio in spazi:
    print(f"{descrizione:22s} {spazio:9.1e} combinazioni → {leggibile(spazio / 1e6)}")
```

Un PIN di 8 cifre cade in meno di due minuti, 8 lettere minuscole in un paio di giorni, mentre 12 caratteri casuali richiederebbero oltre cento milioni di anni. Le 4096 iterazioni di PBKDF2 rallentano ogni tentativo di migliaia di volte, ma non bastano a proteggere una password debole. L'SSID entra nel calcolo come "sale": per questo esistono tabelle precalcolate solo per gli SSID più comuni, come i nomi predefiniti dei router.

### Il bilancio di un collegamento radio

<p class="esercizio"><span class="lang">C</span><span class="liv">◆</span> Calcola il segnale ricevuto alle due bande del Wi-Fi in funzione della distanza e dei muri attraversati.</p>

```c
#include <math.h>
#include <stdio.h>

/* perdita in spazio libero in dB, con d in metri e f in hertz */
static double fspl(double d, double f) {
    return 20 * log10(d) + 20 * log10(f) - 147.55;
}

int main(void) {
    const double potenza_dbm = 20.0;        /* 100 mW, tipico di un access point */
    const double guadagni_db = 2.0;         /* guadagno delle antenne (AP e client) */
    /* segnale minimo consigliato per voce e video */
    const double soglia_dbm = -67.0;
    const double frequenze[] = {2.437e9, 5.5e9};
    const char *nomi[] = {"2,4 GHz (canale 6)", "5 GHz (canale 100)"};
    /* un muro in mattoni pieni, valore indicativo */
    const double muro_db = 12.0;

    for (int k = 0; k < 2; k++) {
        printf("%s\n  distanza   libero   con 1 muro  con 2 muri\n", nomi[k]);
        for (double d = 5; d <= 40; d *= 2) {
            double rx = potenza_dbm + guadagni_db - fspl(d, frequenze[k]);
            double due_muri = rx - 2 * muro_db;
            printf("  %5.0f m  %6.1f dBm  %6.1f dBm  %6.1f dBm%s\n",
                   d, rx, rx - muro_db, due_muri,
                   due_muri < soglia_dbm ? "  sotto soglia" : "");
        }
    }
    return 0;
}
```

Compila con `gcc -o budget budget.c -lm` (l'opzione `-lm` collega la libreria matematica). A parità di distanza il segnale a 5 GHz è circa 7 dB più debole: la banda più alta offre più canali e velocità, ma richiede più access point. Il modello in spazio libero è ottimistico: all'interno degli edifici si usano modelli con un esponente di perdita più alto e misure reali.

### L'elezione del gateway con VRRP

<p class="esercizio"><span class="lang">Java</span><span class="liv">◆</span> Simula un gruppo VRRP: elezione del master, guasto e ripristino.</p>

```java
import java.util.*;

public class Vrrp {
    static final class Router {
        final String nome;
        final int priorita;
        boolean acceso = true;
        Router(String nome, int priorita) {
            this.nome = nome;
            this.priorita = priorita;
        }
    }

    /** Il master è il router acceso con la priorità più alta. */
    static String master(List<Router> gruppo) {
        return gruppo.stream().filter(r -> r.acceso)
                .max(Comparator.comparingInt((Router r) -> r.priorita)
                               .thenComparing(r -> r.nome))
                .map(r -> r.nome).orElse("nessuno");
    }

    public static void main(String[] args) {
        List<Router> gruppo = List.of(new Router("R1", 120), new Router("R2", 100));
        String ip = "192.168.10.1";
        // annunci ogni secondo
        double intervallo = 1.0;
        // RFC 9568, per R2
        double attesa = 3 * intervallo + (256 - 100) / 256.0;

        System.out.println("gateway " + ip + " -> " + master(gruppo));
        gruppo.get(0).acceso = false;                               // R1 si guasta
        System.out.printf("R1 guasto: R2 subentra dopo circa %.2f s%n", attesa);
        System.out.println("gateway " + ip + " -> " + master(gruppo));
        // R1 torna (con preemption)
        gruppo.get(0).acceso = true;
        System.out.println("R1 ripristinato: gateway -> " + master(gruppo));
    }
}
```

Il router di riserva attende tre intervalli di annuncio più un piccolo ritardo che dipende dalla sua priorità: così, se ci sono più router di riserva, subentra per primo quello con priorità più alta. Gli host non si accorgono di nulla, perché indirizzo IP e MAC virtuali restano gli stessi.

### Un controllo delle reti Wi-Fi vicine

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆</span> Analizza i risultati di una scansione Wi-Fi e segnala le reti deboli e i possibili evil twin.</p>

```javascript
// risultati di una scansione Wi-Fi, per esempio esportati da uno strumento
const reti = [
  ["Scuola-Didattica", "a4:3c:01:10:00:01", "WPA2-Enterprise", 36],
  ["Scuola-Didattica", "a4:3c:01:10:00:02", "WPA2-Enterprise", 1],
  ["Scuola-Ospiti", "a4:3c:01:10:00:03", "WPA3-SAE", 6],
  ["Scuola-Didattica", "02:13:37:aa:bb:cc", "Aperta", 11],
  ["Stampante-3F", "00:80:77:12:34:56", "WEP", 6],
  ["Bar-Wifi", "c0:ff:ee:00:00:01", "WPA-TKIP", 11],
].map(([ssid, bssid, sicurezza, canale]) => ({ ssid, bssid, sicurezza, canale }));

const DEBOLI = {
  Aperta: "nessuna cifratura",
  WEP: "WEP violabile in minuti",
  "WPA-TKIP": "TKIP deprecato",
};

for (const r of reti)
  if (DEBOLI[r.sicurezza])
    console.log(`DEBOLE  ${r.ssid} (${r.bssid}): ${DEBOLI[r.sicurezza]}`);

// stesso SSID annunciato con sicurezze diverse: possibile evil twin
for (const [ssid, gruppo] of Map.groupBy(reti, (r) => r.ssid)) {
  const tipi = [...new Set(gruppo.map((r) => r.sicurezza))];
  if (tipi.length > 1)
    console.log(`SOSPETTO ${ssid}: annunciato come ${tipi.join(" e ")}`);
  // un BSSID "amministrato localmente" su una rete aziendale merita un controllo
  for (const r of gruppo)
    if (parseInt(r.bssid.slice(0, 2), 16) & 0x02)
      console.log(`  BSSID locale: ${r.bssid}`);
}
```

`Map.groupBy` richiede Node.js 21 o successivo. Un controllo di questo tipo, ripetuto periodicamente da sensori distribuiti negli edifici, è il principio di funzionamento dei sistemi di prevenzione delle intrusioni wireless (WIPS).

### Il Wi-Fi dalla riga di comando

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆</span> Esplora le reti wireless su Linux.</p>

```bash
# reti visibili: SSID, canale, segnale, sicurezza
nmcli dev wifi list
nmcli -f SSID,BSSID,CHAN,SIGNAL,SECURITY dev wifi list --rescan yes
iw dev                                       # interfacce wireless
# access point a cui si è collegati, segnale, velocità
iw dev wlan0 link
sudo iw dev wlan0 scan | grep -E 'BSS |SSID|signal|freq'   # scansione dettagliata
```

<p class="esercizio"><span class="lang">PowerShell</span><span class="liv">◆</span> Lo stesso su Windows con <code>netsh</code>.</p>

```powershell
netsh wlan show interfaces                   # rete attuale, canale, segnale, velocità
netsh wlan show networks mode=bssid          # reti e access point visibili
netsh wlan show profiles                     # reti memorizzate sul computer
```

## !Progetto del capitolo

!!! progetto "Progetto: il pianificatore Wi-Fi di un piano"
    **Obiettivo.** Realizzare in Python uno strumento che, data la pianta semplificata di un piano, stimi la copertura del segnale, scelga i canali e aiuti a decidere dove posizionare gli access point.

    **Specifica minima.**

    1. Descrizione del piano in un file JSON: dimensioni, muri (segmenti con un'attenuazione in dB) e posizioni candidate degli access point.
    2. Calcolo del segnale in ogni punto di una griglia (per esempio ogni 50 cm) con un modello di perdita *log-distance* e l'attenuazione dei muri attraversati (intersezione tra segmenti).
    3. Una mappa di calore della copertura con matplotlib, che evidenzi le zone sotto i −67 dBm.
    4. L'assegnazione dei canali a 2,4 e a 5 GHz con la colorazione del grafo dei conflitti.
    5. Un algoritmo greedy che scelga il numero minimo di access point, tra le posizioni candidate, per coprire almeno il 95% del piano.
    6. Un rapporto finale con il numero di AP, i canali e la percentuale di copertura.

    **Estensioni.** Confronto con misure reali del segnale raccolte con uno smartphone; stima del numero di client per access point in base alle aule; la stessa analisi per più piani, con l'attenuazione dei solai.

    **Collegamento con la sicurezza.** Calcolare quanta parte del segnale esce dall'edificio (per esempio nel cortile o in strada) e proporre come ridurla regolando potenza e posizione degli access point; scrivere la configurazione di sicurezza consigliata per le reti della scuola (SSID, modalità di autenticazione, VLAN).

    **Valutazione suggerita.** Modello e calcolo del segnale (30%), algoritmi di canali e posizionamento (25%), visualizzazione (15%), relazione e configurazione di sicurezza (30%).

## !Soluzioni degli esercizi di teoria

1. Accesso: collega i dispositivi finali, con VLAN, 802.1X e port security; distribuzione: aggrega l'accesso, instrada tra le VLAN e applica le ACL; nucleo: dorsale veloce senza elaborazioni costose. L'802.1X va sull'accesso, l'instradamento tra VLAN sulla distribuzione.
2. 4 × 20 = 80 collegamenti; tre switch (leaf, spine, leaf); il traffico si ridistribuisce sugli altri tre spine e la capacità tra i leaf cala di un quarto, ma nessun server resta isolato.
3. R1 (priorità 120). R2 subentra dopo circa 3 × 1 s + (256 − 100)/256 s ≈ 3,6 s.
4. 90 m di cavo fisso più 10 m di bretelle, per 100 m complessivi. La fibra copre distanze maggiori ed è immune ai disturbi elettromagnetici e alle differenze di potenziale elettrico tra edifici diversi.
5. I log di apparati diversi non si possono correlare durante un'indagine; i certificati possono risultare scaduti o non ancora validi; Kerberos rifiuta le autenticazioni con più di 5 minuti di differenza; anche le password temporanee (TOTP) smettono di funzionare.
6. I canali da 20 MHz sono distanziati di soli 5 MHz e si sovrappongono: solo 1, 6 e 11 sono separati tra loro. Un canale da 40 MHz occupa quasi metà della banda e non lascia spazio per altri access point vicini senza interferenze.
7. 20 log<sub>10</sub> 20 + 20 log<sub>10</sub> (2,4 · 10<sup>9</sup>) − 147,55 ≈ 66,1 dB. Segnale: 20 + 2 − 66,1 ≈ −44 dBm senza ostacoli, circa −68 dBm dietro due muri, appena sotto la soglia consigliata di −67 dBm.
8. Due stazioni fuori portata l'una dall'altra ma entrambe vicine all'access point sentono il canale libero e trasmettono insieme, e i segnali collidono all'access point. Il CSMA/CA si basa sull'ascolto del canale da parte del mittente, che non può sentire una stazione nascosta; serve un messaggio dell'access point (CTS) che tutti possano ricevere.
9. 26<sup>10</sup> ≈ 1,4 · 10<sup>14</sup> combinazioni: circa 1,4 · 10<sup>8</sup> secondi, quasi 4 anni e mezzo nel caso peggiore. Una parola del dizionario italiano (qualche centinaio di migliaia di voci, anche con varianti) cade in pochi secondi o minuti.
10. Credenziali individuali e revocabili singolarmente; chiavi di cifratura diverse per ogni utente; registro di chi si collega e quando; assegnazione dinamica della VLAN in base al ruolo; nessuna password condivisa da cambiare quando uno studente o un docente se ne va. Con PEAP il client invia le credenziali dentro un tunnel TLS verso il server: se non ne verifica il certificato, un evil twin con un proprio server RADIUS può presentarsi come legittimo e raccogliere le credenziali.
11. Un evil twin: un access point non autorizzato che imita la rete della scuola, probabilmente con un portale per raccogliere credenziali. Si localizza (dalla potenza del segnale, con il sistema WIPS o con un'antenna direzionale), si avvisano gli utenti, si verifica che i client siano configurati per accettare solo la rete Enterprise con certificato verificato e si segnala l'accaduto.
12. Gli SMS non sono cifrati end-to-end e passano dalla rete di segnalazione degli operatori: possono essere intercettati con attacchi SS7 o deviati con un SIM swap. Meglio un'app di autenticazione (TOTP), notifiche push con verifica del numero o, ancora meglio, chiavi di sicurezza e passkey FIDO2, resistenti al phishing.
13. Una VLAN (e se serve un SSID) separata per ciascuna categoria, senza accesso alla rete didattica e degli uffici; un firewall tra le VLAN che permetta solo il traffico necessario (per esempio le telecamere verso il videoregistratore, i termostati solo verso il loro servizio cloud); credenziali predefinite cambiate, firmware aggiornato, servizi inutili disattivati; nessuna esposizione diretta su Internet; inventario e monitoraggio del traffico.
14. Con la VPN tradizionale l'attaccante, dopo il login, entra nella rete interna e può esplorarla e muoversi lateralmente. Con Zero Trust ottiene accesso solo alle applicazioni autorizzate per quell'utente, deve superare l'autenticazione a più fattori, e il dispositivo da cui si collega deve risultare gestito e conforme; i comportamenti anomali possono far scattare nuove verifiche o il blocco. Le credenziali rubate restano un problema, ma il danno è limitato alle poche applicazioni a cui quell'utente ha diritto, ogni accesso lascia una traccia nei registri del sistema che fa da intermediario e la sessione può essere revocata centralmente appena il furto viene scoperto, senza dover cambiare la configurazione della rete.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 16 ore: progettazione e servizi (4 ore), Wi-Fi (4 ore), sicurezza Wi-Fi (3 ore), reti mobili e IoT (3 ore), accesso remoto e Zero Trust (2 ore).
    - **La rete della scuola come caso di studio**: con il permesso del responsabile tecnico, una visita al locale tecnico e lo schema (semplificato) della rete dell'istituto rendono concreti VLAN, cablaggio strutturato, armadi e access point. Gli studenti possono poi progettare la rete di una scuola immaginaria come compito di gruppo.
    - **Misure con lo smartphone**: app gratuite di analisi Wi-Fi mostrano reti, canali e potenza del segnale; misurare il segnale nelle aule e disegnarne una mappa è un ottimo collegamento con il progetto.
    - **Sicurezza Wi-Fi in laboratorio**: con un vecchio router dedicato, configurato in WPA2-Personal con una password debole e isolato dalla rete della scuola, si può mostrare la cattura dell'handshake e l'attacco a dizionario con aircrack-ng o hashcat, e poi ripetere con una password lunga per verificarne l'efficacia. È l'occasione per ribadire i limiti legali.
    - **Errori comuni**: pensare che più potenza significhi sempre una rete migliore; nascondere l'SSID credendo di proteggere la rete (i client lo rivelano comunque); credere che il filtro sugli indirizzi MAC sia una protezione; confondere velocità del collegamento radio e throughput reale.
    - **Verifica**: esercizi 2, 3, 6, 7 e 9 per lo scritto; 1, 10–14 per l'orale o per un compito di progettazione.

## !Letture consigliate

- P. Oppenheimer, *Top-Down Network Design*, 3ª edizione, Cisco Press.
- M. Gast, *802.11 Wireless Networks: The Definitive Guide*, 2ª edizione, O'Reilly. Il funzionamento del Wi-Fi in profondità.
- A. Dahlman, S. Parkvall, J. Sköld, *5G NR: The Next Generation Wireless Access Technology*, Academic Press. Per chi vuole capire il 5G dall'interno.
- NIST, *SP 800-207: Zero Trust Architecture*, 2020, e *SP 800-153: Guidelines for Securing Wireless Local Area Networks*, disponibili gratuitamente.

