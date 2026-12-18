<p class="lead">Il livello di collegamento porta i frame da un nodo al successivo; il livello di rete porta i pacchetti da un capo all'altro del mondo, attraverso decine di reti gestite da organizzazioni diverse. Il protocollo IP, con il suo sistema di indirizzi e con i protocolli di routing che costruiscono le strade, è il cuore di Internet. Questo capitolo spiega come funziona, come si progetta un piano di indirizzamento e perché la sicurezza di Internet dipende anche da accordi di fiducia tra reti che non si conoscono.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - distinguere inoltro e instradamento e descrivere il ruolo di un router;
    - leggere l'intestazione IPv4 e spiegare TTL, frammentazione e MTU;
    - calcolare reti, maschere, broadcast e intervalli di host, e progettare un piano di indirizzamento con VLSM;
    - spiegare DHCP, NAT e ICMP, e usare `ping` e `traceroute` per la diagnosi;
    - scrivere e abbreviare indirizzi IPv6 e descrivere SLAAC e Neighbor Discovery;
    - applicare la regola del prefisso più lungo e confrontare routing statico, distance vector e link state;
    - descrivere come BGP collega i sistemi autonomi di Internet e quali attacchi lo minacciano;
    - riconoscere gli attacchi al livello di rete e le contromisure principali, fino a IPsec.

## Il livello di rete

### Inoltro e instradamento

Il livello di rete ha due compiti distinti:

- l'**inoltro** (*forwarding*): quando un pacchetto arriva a un router, decidere su quale interfaccia mandarlo, consultando una tabella. È un'operazione locale, da eseguire milioni di volte al secondo, spesso in hardware dedicato;
- l'**instradamento** (*routing*): costruire le tabelle, cioè calcolare i percorsi attraverso la rete. È un'operazione globale, svolta dai **protocolli di routing** che i router usano per scambiarsi informazioni.

Si parla anche di **piano dati** (*data plane*), che inoltra i pacchetti, e di **piano di controllo** (*control plane*), che calcola i percorsi. Nelle reti definite dal software (**SDN**) il piano di controllo è separato dagli apparati e centralizzato in un controller, che programma le tabelle di inoltro di tutti i dispositivi.

### Il servizio di IP

IP offre un servizio **a datagramma** e **best effort**: ogni pacchetto viaggia in modo indipendente, con l'indirizzo completo di destinazione, e la rete fa del suo meglio per consegnarlo, senza garanzie. I pacchetti possono andare persi, arrivare duplicati o in un ordine diverso da quello di invio. Questa semplicità è voluta: il cuore della rete resta semplice e veloce, e l'affidabilità, quando serve, viene realizzata dagli host alle estremità (con TCP, capitolo 8). È il **principio end-to-end**, formulato da Saltzer, Reed e Clark nel 1984, una delle idee che hanno permesso a Internet di crescere.

## IPv4

### L'intestazione

Un pacchetto IPv4 inizia con un'intestazione di almeno 20 byte:

<figure>
<img src="fig/c07_ipv4.svg" alt="">
<figcaption>Figura – L'intestazione IPv4, 32 bit per riga. I campi più importanti sono gli indirizzi, il TTL, il protocollo trasportato e quelli per la frammentazione.</figcaption>
</figure>

| Campo | Bit | Significato |
|---|---|---|
| Versione | 4 | 4 per IPv4 |
| IHL | 4 | lunghezza dell'intestazione in parole di 32 bit (minimo 5 = 20 byte) |
| DSCP / ECN | 8 | classe di servizio e notifica esplicita di congestione |
| Lunghezza totale | 16 | dimensione del pacchetto, fino a 65.535 byte |
| Identificazione, flag, offset | 32 | gestione della frammentazione |
| TTL | 8 | numero massimo di router attraversabili |
| Protocollo | 8 | contenuto: 1 ICMP, 6 TCP, 17 UDP, 50 ESP |
| Checksum | 16 | controllo della sola intestazione |
| Indirizzi sorgente e destinazione | 32 + 32 | gli indirizzi IP |

Il **TTL** (*Time To Live*) viene decrementato da ogni router; quando arriva a zero il pacchetto viene scartato e il router avvisa il mittente con un messaggio ICMP. Impedisce che un pacchetto giri per sempre in caso di errori di routing, ed è sfruttato da `traceroute`. Il **checksum** va ricalcolato a ogni router, proprio perché il TTL cambia; IPv6 lo ha eliminato, lasciando il controllo degli errori ai livelli inferiori e superiori.

### Frammentazione e MTU

Ogni tecnologia di collegamento ha una **MTU** (*Maximum Transmission Unit*): 1500 byte per Ethernet. Se un router deve inoltrare un pacchetto più grande della MTU del collegamento successivo, lo divide in **frammenti**, ciascuno con una copia dell'intestazione; sarà il destinatario a riassemblarli. I campi coinvolti sono l'**identificazione** (uguale per tutti i frammenti dello stesso pacchetto), il flag **MF** (*More Fragments*, a 1 in tutti i frammenti tranne l'ultimo), il flag **DF** (*Don't Fragment*) e l'**offset**, la posizione dei dati del frammento nel pacchetto originale misurata in unità di 8 byte.

!!! esempio "Frammentare un pacchetto"
    Un pacchetto di 4000 byte (20 di intestazione e 3980 di dati) deve passare su un collegamento con MTU 1500. Ogni frammento può portare al massimo 1480 byte di dati, un multiplo di 8. Si ottengono tre frammenti:

    | Frammento | Dati | Offset | MF |
    |---|---|---|---|
    | 1 | 1480 byte | 0 | 1 |
    | 2 | 1480 byte | 185 (1480 / 8) | 1 |
    | 3 | 1020 byte | 370 (2960 / 8) | 0 |

La frammentazione è costosa e fragile: se un solo frammento va perso, l'intero pacchetto è perduto, e i frammenti successivi al primo non contengono le porte TCP o UDP, complicando il lavoro dei firewall. Per questo oggi gli host usano il **Path MTU Discovery**: inviano i pacchetti con il flag DF e, se un router risponde con un messaggio ICMP "frammentazione necessaria", riducono la dimensione. Un firewall che blocca indiscriminatamente tutto l'ICMP rompe questo meccanismo e produce connessioni che si bloccano misteriosamente con i pacchetti grandi: è un problema classico, noto come *PMTUD black hole*.

## Indirizzamento IPv4

### Indirizzi e prefissi

Un indirizzo IPv4 è un numero di 32 bit, scritto in **notazione decimale puntata**: quattro byte separati da punti, come 192.168.10.77. Ogni indirizzo è diviso in due parti: la **parte di rete** (il prefisso, comune a tutti gli host della stessa rete) e la **parte di host**. Il confine si indica con la **lunghezza del prefisso** in notazione **CIDR** (192.168.10.77/26: i primi 26 bit sono la rete) o con la **maschera di sottorete** equivalente, che ha 1 nei bit di rete e 0 in quelli di host (255.255.255.192).

Fino al 1993 gli indirizzi erano divisi in **classi** fisse: classe A (/8), B (/16) e C (/24). Il sistema sprecava enormi quantità di indirizzi, perché un'organizzazione con 300 host doveva ricevere un intero blocco di classe B da 65.534 host. Il **CIDR** (*Classless Inter-Domain Routing*, RFC 1519) ha introdotto prefissi di lunghezza qualsiasi. I nomi delle classi sopravvivono solo nel linguaggio comune.

### Calcolare una rete

Data un'interfaccia con indirizzo e prefisso, si calcolano:

- l'**indirizzo di rete**: l'AND bit a bit tra indirizzo e maschera (tutti i bit di host a 0);
- l'**indirizzo di broadcast**: tutti i bit di host a 1;
- gli **host utilizzabili**: tutti gli indirizzi intermedi, cioè 2<sup><i>h</i></sup> − 2 con *h* bit di host.

!!! esempio "192.168.10.77/26"
    Il prefisso /26 lascia 6 bit di host; la maschera è 255.255.255.192. Basta lavorare sull'ultimo byte: 77 = 0100 1101 e 192 = 1100 0000.

    - Rete: 0100 0000 = 64, quindi **192.168.10.64**.
    - Broadcast: 0111 1111 = 127, quindi **192.168.10.127**.
    - Host: da **192.168.10.65** a **192.168.10.126**, cioè 2<sup>6</sup> − 2 = **62** indirizzi.

    Un trucco rapido: con /26 i blocchi sono di 256 − 192 = 64 indirizzi (0, 64, 128, 192); 77 cade nel blocco che inizia a 64.

<figure>
<img src="fig/c07_subnet.svg" alt="">
<figcaption>Figura – L'indirizzo 192.168.10.77/26 in binario: la maschera separa i 26 bit di rete dai 6 di host. Azzerando o portando a 1 i bit di host si ottengono indirizzo di rete e broadcast.</figcaption>
</figure>

| Prefisso | Maschera | Indirizzi | Host utilizzabili | Uso tipico |
|---|---|---|---|---|
| /30 | 255.255.255.252 | 4 | 2 | collegamento tra due router |
| /29 | 255.255.255.248 | 8 | 6 | piccolo gruppo di server |
| /27 | 255.255.255.224 | 32 | 30 | un laboratorio |
| /24 | 255.255.255.0 | 256 | 254 | una LAN tipica |
| /22 | 255.255.252.0 | 1024 | 1022 | un piano di un grande edificio |
| /16 | 255.255.0.0 | 65.536 | 65.534 | un'intera organizzazione |

### Sottoreti e VLSM

Dividere un blocco di indirizzi in reti più piccole si chiama **subnetting**. Con il **VLSM** (*Variable Length Subnet Mask*) le sottoreti possono avere dimensioni diverse, adattate al numero di host di ciascuna. La regola pratica è assegnare per prime le reti più grandi, ciascuna allineata a un multiplo della propria dimensione.

!!! esempio "Il piano di indirizzamento di una scuola"
    Una scuola dispone del blocco 172.16.0.0/24 e ha bisogno di: una rete didattica da 100 host, una rete uffici da 50, una rete server da 20 e due collegamenti punto-punto tra router. Per ogni rete si sceglie la potenza di 2 più piccola che contenga gli host più rete e broadcast:

    | Rete | Host richiesti | Prefisso | Indirizzo di rete | Host disponibili |
    |---|---|---|---|---|
    | Didattica | 100 | /25 | 172.16.0.0 | 126 |
    | Uffici | 50 | /26 | 172.16.0.128 | 62 |
    | Server | 20 | /27 | 172.16.0.192 | 30 |
    | Collegamento A | 2 | /30 | 172.16.0.224 | 2 |
    | Collegamento B | 2 | /30 | 172.16.0.228 | 2 |

    Resta libero il blocco da 172.16.0.232 a 172.16.0.255, utile per crescere.

<figure>
<img src="fig/c07_vlsm.svg" alt="">
<figcaption>Figura – Il blocco 172.16.0.0/24 diviso con VLSM: ogni sottorete occupa uno spazio proporzionale alla sua dimensione, allineato a un multiplo della propria grandezza.</figcaption>
</figure>

L'operazione inversa, unire più reti contigue in un prefisso più corto, si chiama **aggregazione** (o *supernetting*): le quattro reti 10.1.0.0/24, 10.1.1.0/24, 10.1.2.0/24 e 10.1.3.0/24 si annunciano come un'unica rotta 10.1.0.0/22. L'aggregazione riduce la dimensione delle tabelle di routing di Internet, che hanno comunque superato il milione di rotte IPv4.

### Indirizzi speciali e privati

| Blocco | Uso |
|---|---|
| 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 | indirizzi **privati** (RFC 1918), non instradati su Internet |
| 127.0.0.0/8 | **loopback**: l'host stesso (127.0.0.1) |
| 169.254.0.0/16 | **link-local**: autoconfigurazione quando manca il DHCP |
| 100.64.0.0/10 | spazio condiviso per il NAT degli operatori (CGNAT) |
| 224.0.0.0/4 | **multicast** |
| 0.0.0.0/8 | "questo host"; 0.0.0.0/0 indica la rotta predefinita |
| 255.255.255.255 | broadcast limitato alla rete locale |
| 192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24 | riservati alla **documentazione** (usati negli esempi di questo libro) |

Gli indirizzi IPv4 pubblici sono **esauriti**: l'organismo centrale IANA ha distribuito gli ultimi blocchi nel 2011, e i registri regionali come il RIPE NCC, che serve l'Europa, hanno finito i loro negli anni successivi. Oggi gli indirizzi IPv4 si comprano e si vendono su un mercato secondario, a decine di dollari l'uno. Le due risposte all'esaurimento sono il NAT e IPv6.

## DHCP, NAT e ICMP

### DHCP

Configurare a mano indirizzo, maschera, gateway e DNS su ogni dispositivo sarebbe impraticabile. Il **DHCP** (*Dynamic Host Configuration Protocol*) lo fa automaticamente con uno scambio di quattro messaggi, ricordato con l'acronimo **DORA**:

1. **Discover**: il client, che non ha ancora un indirizzo, invia in broadcast la richiesta di un server DHCP;
2. **Offer**: uno o più server rispondono proponendo un indirizzo e i parametri di rete;
3. **Request**: il client sceglie un'offerta e la richiede formalmente, sempre in broadcast, così gli altri server sanno di non essere stati scelti;
4. **Acknowledge**: il server conferma e assegna l'indirizzo per un periodo limitato, il **lease**, che il client dovrà rinnovare.

<figure>
<img src="fig/c07_dhcp.svg" alt="">
<figcaption>Figura – Lo scambio DORA del DHCP. Il client usa 0.0.0.0 come indirizzo sorgente finché non ne riceve uno; il server comunica indirizzo, maschera, gateway, server DNS e durata del lease.</figcaption>
</figure>

Il DHCP usa UDP (porta 67 per il server, 68 per il client). Poiché i messaggi sono broadcast e non attraversano i router, nelle reti con più VLAN il router fa da **relay**, inoltrando le richieste a un server centrale. Come ARP, il DHCP non prevede autenticazione: un server DHCP falso (*rogue DHCP*) può assegnare ai client un gateway o un DNS controllati dall'attaccante. La difesa è il **DHCP snooping** degli switch: le risposte DHCP vengono accettate solo dalle porte dichiarate fidate, quelle verso il server legittimo.

!!! esperienza "Dall'esperienza"
    I computer dell'amministrazione del conservatorio avevano indirizzi statici, ma capitava spesso che il personale li reimpostasse per sbaglio, e ogni tanto dovevo riconfigurarli a mano. È il tipo di problema che le prenotazioni DHCP risolvono: l'indirizzo resta sempre lo stesso, ma lo assegna il server, e non dipende più dalla configurazione di ogni singolo computer.


### NAT

Il **NAT** (*Network Address Translation*) permette a molti host con indirizzi privati di uscire su Internet con un solo indirizzo pubblico. Nella forma più comune, il **PAT** (*Port Address Translation*) o NAT con sovraccarico, il router sostituisce indirizzo e porta sorgente di ogni connessione uscente con il proprio indirizzo pubblico e una porta scelta da lui, e memorizza la corrispondenza in una **tabella di traduzione**. Quando arrivano le risposte, fa la sostituzione inversa.

<figure>
<img src="fig/c07_nat.svg" alt="">
<figcaption>Figura – Il NAT con traduzione delle porte: due PC della rete privata contattano lo stesso server web; il router li distingue grazie alle porte pubbliche diverse registrate nella tabella di traduzione.</figcaption>
</figure>

Il NAT ha avuto un ruolo enorme nel prolungare la vita di IPv4, ma ha costi: rompe il principio end-to-end, perché un host dietro il NAT non può essere contattato dall'esterno senza configurare un **port forwarding**, e complica protocolli come la voce su IP e i giochi in rete, che devono ricorrere a tecniche di attraversamento (STUN, TURN). Molti operatori mobili e alcuni fornitori di fibra applicano un secondo livello di NAT, il **CGNAT** (*Carrier-Grade NAT*), condividendo un indirizzo pubblico tra centinaia di clienti.

!!! attenzione "Il NAT non è un firewall"
    Si sente spesso dire che il NAT "protegge" la rete interna. È vero solo in parte: un router NAT scarta le connessioni in ingresso per cui non ha una voce in tabella, e questo blocca molti attacchi. Ma non filtra nulla in uscita, non ispeziona il traffico e può essere aggirato (UPnP che apre porte automaticamente, connessioni iniziate dall'interno da un malware). La protezione vera viene da un firewall con regole esplicite, come vedremo nel capitolo 29. In IPv6, dove il NAT non serve, la stessa protezione si ottiene con un firewall stateful che blocca le connessioni in ingresso non richieste.

### ICMP

L'**ICMP** (*Internet Control Message Protocol*) trasporta messaggi di errore e di diagnostica per IP. I tipi più importanti sono:

| Tipo | Nome | Quando viene inviato |
|---|---|---|
| 0 / 8 | Echo Reply / Echo Request | `ping` |
| 3 | Destination Unreachable | rete, host o porta irraggiungibile; codice 4: frammentazione necessaria |
| 5 | Redirect | il router suggerisce un gateway migliore |
| 11 | Time Exceeded | il TTL è arrivato a zero |

Il comando **`ping`** invia Echo Request e misura il tempo di risposta: dice se un host è raggiungibile e quanto vale l'RTT. Il comando **`traceroute`** (`tracert` su Windows) scopre i router lungo il percorso con un trucco: invia pacchetti con TTL 1, 2, 3 e così via; ciascuno viene scartato da un router diverso, che risponde con un ICMP Time Exceeded rivelando il proprio indirizzo.

<figure>
<img src="fig/c07_traceroute.svg" alt="">
<figcaption>Figura – Il funzionamento di traceroute: il pacchetto con TTL = n viene scartato dall'n-esimo router, che risponde con ICMP Time Exceeded. Il destinatario finale risponde in modo diverso (Echo Reply o Port Unreachable).</figcaption>
</figure>

Bloccare tutto l'ICMP sui firewall è una cattiva pratica: impedisce la diagnosi, rompe il Path MTU Discovery e, in IPv6, rompe il funzionamento stesso della rete. Si filtrano invece i tipi non necessari (come i Redirect provenienti dall'esterno) e si limita la frequenza dei messaggi.

## IPv6

### Perché IPv6

**IPv6** (RFC 8200) è stato progettato negli anni Novanta per risolvere l'esaurimento degli indirizzi. Gli indirizzi passano da 32 a **128 bit**: 2<sup>128</sup>, circa 3,4 · 10<sup>38</sup> indirizzi. Secondo le statistiche pubblicate da Google, quasi metà degli accessi ai suoi servizi avviene ormai in IPv6, con forti differenze tra paesi; le reti mobili e molti fornitori di fibra lo usano già in modo predefinito.

### Notazione e abbreviazioni

Un indirizzo IPv6 si scrive come otto gruppi di quattro cifre esadecimali separati da due punti. Due regole lo abbreviano:

1. in ogni gruppo si possono omettere gli **zeri iniziali**: `0db8` diventa `db8`, `0000` diventa `0`;
2. **una sola volta** per indirizzo, una sequenza di gruppi tutti a zero si sostituisce con `::`.

Così `2001:0db8:0000:0000:0000:ff00:0042:8329` diventa `2001:db8::ff00:42:8329`. La regola del `::` vale una volta sola perché altrimenti non si saprebbe quanti gruppi rappresenta ciascuna occorrenza. Il prefisso si indica come in IPv4: `2001:db8:abcd::/48`.

### Tipi di indirizzo

| Tipo | Prefisso | Uso |
|---|---|---|
| Unicast globale | `2000::/3` | indirizzi pubblici instradabili su Internet |
| Link-local | `fe80::/10` | validi solo sul collegamento locale; ogni interfaccia ne ha uno |
| Unique local (ULA) | `fc00::/7` (in pratica `fd00::/8`) | equivalenti agli indirizzi privati |
| Multicast | `ff00::/8` | gruppi; `ff02::1` tutti i nodi, `ff02::2` tutti i router |
| Loopback | `::1` | l'host stesso |
| Documentazione | `2001:db8::/32` | esempi |

In IPv6 non esiste il broadcast: le sue funzioni sono svolte dal multicast. Una rete locale ha quasi sempre un prefisso **/64**: i 64 bit inferiori sono l'**identificativo d'interfaccia**. Un fornitore assegna tipicamente a un cliente un /56 o un /48, cioè da 256 a 65.536 reti /64: lo spazio non è più un problema da gestire con parsimonia.

### Autoconfigurazione e Neighbor Discovery

Un host IPv6 può configurarsi da solo con lo **SLAAC** (*Stateless Address Autoconfiguration*): riceve dal router un messaggio **Router Advertisement** con il prefisso della rete e genera l'identificativo d'interfaccia. In origine questo si ricavava dall'indirizzo MAC (formato **EUI-64**), ma così un dispositivo era tracciabile ovunque andasse; oggi i sistemi operativi usano identificativi casuali e temporanei (**privacy extensions**, RFC 8981) o stabili ma diversi per ogni rete (RFC 7217). Il **DHCPv6** resta disponibile quando serve un controllo centrale.

Il **Neighbor Discovery Protocol** (NDP, RFC 4861), basato su ICMPv6, sostituisce ARP e svolge altre funzioni: risoluzione degli indirizzi (*Neighbor Solicitation* e *Advertisement*), scoperta dei router (*Router Solicitation* e *Advertisement*), rilevamento degli indirizzi duplicati e redirect. Come ARP, NDP non è autenticato: **Router Advertisement falsi** possono dirottare il traffico di un'intera LAN, anche in una rete che "non usa IPv6" ma ha host con IPv6 attivo per impostazione predefinita. La difesa è il **RA Guard** degli switch, che accetta i Router Advertisement solo dalle porte dei router legittimi.

### La convivenza con IPv4

IPv4 e IPv6 non sono compatibili: un host solo IPv6 non può parlare direttamente con uno solo IPv4. La transizione dura da vent'anni e usa diversi meccanismi:

- **dual stack**: host e router hanno entrambi i protocolli; è l'approccio più comune;
- **tunnel**: pacchetti IPv6 incapsulati in IPv4 (o viceversa) per attraversare reti che parlano solo l'altro protocollo;
- **traduzione**: **NAT64** e **DNS64** permettono a reti solo IPv6 di raggiungere servizi solo IPv4; molte reti mobili funzionano così.

!!! sicurezza "Collegamento con la sicurezza"
    IPv6 è spesso attivo senza che chi gestisce la rete lo sappia: i sistemi operativi lo abilitano per impostazione predefinita e preferiscono IPv6 quando è disponibile. Un firewall configurato con cura solo per IPv4 può lasciare un intero canale aperto in IPv6. Inoltre, con /64 da 2<sup>64</sup> indirizzi, la scansione esaustiva di una rete IPv6 è impraticabile, e gli strumenti di inventario e gli IDS devono basarsi su altre fonti (DNS, cache dei vicini, log). Una buona politica è gestire IPv6 attivamente, con le stesse regole di IPv4, oppure disattivarlo in modo esplicito dove non serve.

## Il routing

### La tabella di routing

Ogni host e ogni router ha una **tabella di routing**: un elenco di prefissi di destinazione, ciascuno con il **prossimo salto** (*next hop*) e l'interfaccia da usare. Quando deve inoltrare un pacchetto, il router cerca le voci il cui prefisso contiene l'indirizzo di destinazione e, se ne trova più di una, sceglie quella con il **prefisso più lungo** (*longest prefix match*), cioè la più specifica.

!!! esempio "La regola del prefisso più lungo"
    Un router ha questa tabella:

    | Prefisso | Prossimo salto |
    |---|---|
    | 0.0.0.0/0 | fornitore Internet |
    | 10.0.0.0/8 | R1 |
    | 10.1.0.0/16 | R2 |
    | 10.1.2.0/24 | R3 |

    Un pacchetto per 10.1.2.5 corrisponde a tutte e quattro le voci e va a **R3** (/24). Uno per 10.1.9.9 va a **R2** (/16), uno per 10.200.0.1 a **R1** (/8). Uno per 8.8.8.8 corrisponde solo alla **rotta predefinita** 0.0.0.0/0 e va al fornitore Internet.

La ricerca del prefisso più lungo su tabelle con un milione di voci, per centinaia di milioni di pacchetti al secondo, è un problema algoritmico serio: i router usano trie compressi (capitolo 4) o memorie speciali (TCAM) che confrontano tutte le voci in parallelo in un solo ciclo.

Le rotte nella tabella possono essere:

- **connesse**: le reti a cui il router è collegato direttamente, aggiunte automaticamente;
- **statiche**: inserite a mano dall'amministratore; semplici e prevedibili, ma non si adattano ai guasti;
- **dinamiche**: apprese dai protocolli di routing, che si aggiornano da soli quando la rete cambia.

Quando più protocolli propongono rotte per la stessa destinazione, il router sceglie in base all'affidabilità della fonte (la **distanza amministrativa**); a parità di fonte, in base alla **metrica** del protocollo, che misura il costo del percorso.

```bash
ip route show                                  # tabella di routing (Linux)
ip route get 8.8.8.8                           # quale rotta verrebbe usata
sudo ip route add 10.20.0.0/16 via 192.168.1.254   # rotta statica
```

### Routing interno ed esterno

Internet è divisa in **sistemi autonomi** (AS): reti sotto un'unica amministrazione tecnica, ciascuna identificata da un numero (ASN), come un operatore, una grande azienda, un'università o un fornitore di cloud. Esistono oltre 75.000 AS attivi. I protocolli di routing si dividono in due famiglie:

- **interni** (IGP, *Interior Gateway Protocol*), usati dentro un AS per trovare i percorsi più efficienti: RIP, OSPF, IS-IS, EIGRP;
- **esterni** (EGP), usati tra AS diversi, dove contano gli accordi commerciali e le politiche più dell'efficienza: in pratica uno solo, **BGP**.

### Distance vector

Nei protocolli **distance vector** ogni router conosce solo la distanza verso ogni destinazione e il vicino attraverso cui raggiungerla. Periodicamente invia ai vicini il proprio vettore di distanze; ogni router aggiorna le proprie stime con la regola di **Bellman–Ford** (capitolo 4): la distanza verso *D* è il minimo, tra i vicini *V*, del costo verso *V* più la distanza di *V* da *D*.

Il protocollo **RIP** (*Routing Information Protocol*) usa come metrica il numero di salti, invia aggiornamenti ogni 30 secondi e considera irraggiungibile una distanza di 16. È semplice ma lento a convergere, e soffre del **conteggio all'infinito**: quando un collegamento si guasta, due router possono continuare a scambiarsi stime sempre peggiori, ciascuno credendo che l'altro abbia ancora un percorso. Il limite di 16 salti, lo *split horizon* (non annunciare una rotta al vicino da cui la si è imparata) e il *poison reverse* attenuano il problema. RIP sopravvive in reti piccole e nei corsi, ma le reti reali usano OSPF.

### Link state: OSPF

Nei protocolli **link state** ogni router conosce l'intera topologia. Ognuno annuncia a tutti gli altri, tramite inondazione controllata, lo stato dei propri collegamenti (*Link State Advertisement*, LSA); tutti costruiscono la stessa mappa della rete e calcolano i percorsi migliori con l'algoritmo di **Dijkstra** (capitolo 4), ciascuno con sé stesso come radice.

<figure>
<img src="fig/c07_ospf.svg" alt="">
<figcaption>Figura – Una rete OSPF con i costi dei collegamenti. Ogni router conosce l'intera mappa e calcola con Dijkstra l'albero dei cammini minimi: R1 raggiunge R5 attraverso R2 e R4 con costo 3, non direttamente con costo 10.</figcaption>
</figure>

**OSPF** (*Open Shortest Path First*, RFC 2328) è l'IGP più usato nelle aziende. Le sue caratteristiche principali sono:

- il **costo** di un collegamento, inversamente proporzionale alla banda (di default 100 Mbit/s diviso la velocità del collegamento, da adeguare nelle reti veloci, altrimenti tutti i collegamenti da 100 Mbit/s in su hanno costo 1);
- la convergenza rapida: un guasto viene annunciato subito e tutti ricalcolano i percorsi in pochi secondi o meno;
- la divisione in **aree**, con un'area dorsale (area 0) a cui si collegano le altre: i dettagli di un'area restano al suo interno e le tabelle restano piccole;
- l'**autenticazione** dei messaggi tra router, da attivare sempre, per evitare che un dispositivo non autorizzato inietti rotte false.

| | Distance vector (RIP) | Link state (OSPF) |
|---|---|---|
| Conoscenza | solo i vettori dei vicini | l'intera topologia |
| Algoritmo | Bellman–Ford distribuito | Dijkstra locale |
| Convergenza | lenta, conteggio all'infinito | rapida |
| Risorse | poche | più memoria e CPU |
| Scalabilità | reti piccole | reti grandi, con le aree |

### BGP: il collante di Internet

**BGP** (*Border Gateway Protocol*, versione 4, RFC 4271) collega gli AS tra loro. È un protocollo **path vector**: ogni annuncio contiene un prefisso e l'elenco degli AS da attraversare per raggiungerlo (**AS_PATH**). L'elenco permette di evitare i cicli (un AS scarta gli annunci che contengono già il proprio numero) e di applicare **politiche**: un AS sceglie la rotta non in base alla brevità, ma in base agli accordi commerciali, preferendo per esempio i percorsi attraverso un cliente pagante a quelli attraverso un fornitore da pagare.

<figure>
<img src="fig/c07_bgp.svg" alt="">
<figcaption>Figura – Sistemi autonomi collegati da BGP. L'AS 64500 annuncia il proprio prefisso; ogni AS che lo propaga aggiunge il proprio numero all'AS_PATH. Un attaccante che annuncia un prefisso più specifico attira il traffico verso di sé (BGP hijacking).</figcaption>
</figure>

Le relazioni tra AS sono di due tipi principali: il **transito**, in cui un AS paga un fornitore per raggiungere tutta Internet, e il **peering**, in cui due AS si scambiano gratuitamente il traffico dei rispettivi clienti, spesso nei punti di interscambio (IXP) come il MIX di Milano o il NAMEX di Roma. BGP gira su TCP (porta 179) tra router configurati esplicitamente come vicini.

### La fragilità di BGP

BGP è nato in un'epoca di fiducia: per impostazione predefinita un router accetta gli annunci dei vicini senza verificare che l'AS di origine sia davvero autorizzato ad annunciare quel prefisso. Questo ha prodotto incidenti famosi:

- nel **febbraio 2008** Pakistan Telecom, per bloccare YouTube nel paese, annunciò internamente un prefisso più specifico di quello di YouTube; l'annuncio filtrò verso il suo fornitore e si propagò in tutto il mondo, e per circa due ore gran parte del traffico mondiale verso YouTube finì in Pakistan;
- nell'**aprile 2018** degli attaccanti dirottarono via BGP i prefissi del servizio DNS Amazon Route 53 per circa due ore, rispondendo con indirizzi falsi per il sito di un portafoglio di criptovalute e sottraendo fondi agli utenti;
- nell'**ottobre 2021** Facebook, Instagram e WhatsApp scomparvero da Internet per circa sei ore: un errore di configurazione durante una manutenzione aveva fatto ritirare gli annunci BGP dei loro server DNS, e gli stessi strumenti per rimediare erano irraggiungibili.

Le contromisure sono i **filtri sugli annunci** dei clienti, basati sui registri pubblici, e soprattutto l'**RPKI** (*Resource Public Key Infrastructure*): i titolari dei prefissi pubblicano certificati firmati (ROA) che indicano quali AS possono annunciarli, e i router scartano gli annunci con origine non valida (*Route Origin Validation*). L'adozione dell'RPKI è cresciuta molto negli ultimi anni ed è promossa dall'iniziativa MANRS. Protegge dall'annuncio di un'origine falsa, non ancora da percorsi falsificati: per questo sono in sviluppo estensioni come ASPA e BGPsec.

## La sicurezza del livello di rete

### IP spoofing e attacchi di amplificazione

L'indirizzo sorgente di un pacchetto IP è scritto dal mittente e nessun router lo verifica: falsificarlo (**IP spoofing**) è banale. Uno spoofer non riceve le risposte, che vanno all'indirizzo falso, quindi non può aprire una connessione TCP completa, ma può fare due cose molto dannose:

- nascondere l'origine di un attacco di negazione del servizio;
- realizzare un **attacco di amplificazione**: inviare piccole richieste a server UDP che rispondono con messaggi molto più grandi, usando come sorgente l'indirizzo della vittima. I server rispondono tutti alla vittima, sommergendola.

| Servizio sfruttato | Fattore di amplificazione indicativo |
|---|---|
| DNS (risposte con molti record) | fino a circa 50 volte |
| NTP (comando `monlist`, oggi disabilitato) | fino a circa 500 volte |
| memcached esposto su Internet | fino a decine di migliaia di volte |

Nel febbraio 2018 GitHub subì un attacco di 1,35 Tbit/s sfruttando server memcached esposti su UDP. La difesa strutturale è il **filtraggio in ingresso** (BCP 38, RFC 2827): ogni rete deve scartare i pacchetti in uscita con indirizzi sorgente che non le appartengono. Se tutti lo applicassero, lo spoofing su Internet sarebbe quasi impossibile; molte reti ancora non lo fanno. Dal lato dei servizi, la difesa è non esporre su Internet servizi UDP che non servono e limitare la frequenza delle risposte.

### Attacchi con i frammenti e con ICMP

La frammentazione ha dato origine a molti attacchi:

- frammenti **sovrapposti** o con offset incoerenti (il celebre *teardrop* della fine degli anni Novanta mandava in crash i sistemi Windows e Linux dell'epoca);
- frammenti costruiti per **eludere gli IDS**: se l'IDS e il destinatario riassemblano in modo diverso i frammenti sovrapposti, l'IDS vede dati innocui e il destinatario quelli malevoli (Ptacek e Newsham, 1998). È un altro esempio di "differenza tra parser" (capitolo 5);
- frammenti minuscoli che separano le porte TCP dall'intestazione, per superare i filtri.

Le difese moderne riassemblano i frammenti prima dell'ispezione, scartano le sovrapposizioni e limitano le risorse dedicate al riassemblaggio. Tra i messaggi ICMP, i **Redirect** possono essere usati per deviare il traffico di un host e vanno ignorati sugli host che non ne hanno bisogno.

### Filtri e liste di controllo degli accessi

Il primo strumento di difesa al livello di rete sono le **ACL** (*Access Control List*) dei router e le regole dei firewall, che permettono o bloccano i pacchetti in base a indirizzi, protocollo e porte. Un buon insieme di regole segue il principio del **"nega tutto tranne ciò che è esplicitamente permesso"** e scarta in ingresso, dal lato Internet, i pacchetti con indirizzi sorgente privati, di loopback o appartenenti alla rete interna, che non possono essere legittimi (i cosiddetti *bogon*). Il capitolo 29 tratta firewall, segmentazione e architetture di rete sicure.

### IPsec e le VPN

IP non cifra né autentica nulla. **IPsec** aggiunge questi servizi direttamente al livello di rete, in modo trasparente per le applicazioni:

- l'intestazione **AH** (*Authentication Header*) garantisce integrità e autenticità del pacchetto, ma non riservatezza; oggi è poco usata;
- l'**ESP** (*Encapsulating Security Payload*) cifra e autentica il contenuto del pacchetto;
- in **modalità trasporto** si protegge solo il contenuto del pacchetto, tra due host; in **modalità tunnel** l'intero pacchetto originale viene cifrato e incapsulato in un nuovo pacchetto, tipicamente tra due gateway;
- il protocollo **IKEv2** negozia gli algoritmi e scambia le chiavi.

La modalità tunnel è la base delle **VPN** (*Virtual Private Network*) da sito a sito, che collegano in modo sicuro le sedi di un'azienda attraverso Internet. Le VPN per l'accesso remoto usano IPsec, TLS (OpenVPN, molte VPN commerciali) o WireGuard, un protocollo moderno, compatto e veloce. Le VPN e la crittografia che le rende possibili saranno riprese nei capitoli 27 e 29.

## !Riepilogo

- Il livello di rete inoltra i pacchetti (piano dati) secondo tabelle costruite dai protocolli di routing (piano di controllo); IP offre un servizio best effort e lascia l'affidabilità agli host.
- L'intestazione IPv4 contiene indirizzi, TTL, protocollo e campi per la frammentazione; il Path MTU Discovery evita la frammentazione ma richiede che l'ICMP non sia bloccato.
- Con il CIDR un indirizzo si divide in prefisso di rete e parte di host; indirizzo di rete, broadcast e host si calcolano con la maschera; il VLSM adatta le sottoreti alle necessità.
- Gli indirizzi privati, il NAT e il DHCP permettono di gestire le reti locali; il NAT non è un firewall; DHCP e ARP non sono autenticati.
- ICMP trasporta errori e diagnostica: `ping` e `traceroute` sono i primi strumenti di analisi.
- IPv6 ha indirizzi di 128 bit, niente broadcast, autoconfigurazione SLAAC e Neighbor Discovery; va gestito anche dove si pensa di non usarlo.
- Il router sceglie la rotta con il prefisso più lungo; distance vector e link state sono le due famiglie di protocolli interni; OSPF usa Dijkstra.
- BGP collega i sistemi autonomi secondo politiche commerciali; senza RPKI e filtri è esposto a dirottamenti e fughe di rotte.
- Spoofing, amplificazione e frammenti malformati sono gli attacchi tipici del livello di rete; filtraggio in ingresso, ACL e IPsec le difese principali.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Per l'interfaccia 10.45.130.200/20 calcola maschera, indirizzo di rete, broadcast e numero di host utilizzabili.</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Gli host 192.168.5.100/25 e 192.168.5.130/25 sono nella stessa rete? Possono comunicare senza un router?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Dividi 192.168.100.0/24 in almeno 6 sottoreti di uguale dimensione. Quale prefisso usi? Quanti host per sottorete? Elenca le prime tre.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Con il blocco 10.0.0.0/23 progetta con VLSM reti per 200, 100, 50 e 10 host.</p>
<p class="esercizio"><span class="liv">◆</span> <b>5.</b> Qual è il prefisso più corto che aggrega le reti da 192.168.16.0/24 a 192.168.23.0/24?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Un pacchetto di 2400 byte (20 di intestazione) attraversa un collegamento con MTU 1000. Indica dimensione dei dati, offset e flag MF di ogni frammento.</p>
<p class="esercizio"><span class="liv">◆</span> <b>7.</b> Abbrevia <code>2001:0db8:0000:0001:0000:0000:0000:0001</code> e <code>fe80:0000:0000:0000:021a:2bff:fe3c:4d5e</code>; espandi <code>2001:db8::8a2e:370:7334</code>.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Ricava l'identificativo d'interfaccia EUI-64 dal MAC <code>00:1a:2b:3c:4d:5e</code>. Perché oggi i sistemi operativi non lo usano più per gli indirizzi globali?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Con la tabella dell'esempio sul prefisso più lungo, aggiungi la rotta 10.1.2.128/25 verso R4. Dove vanno ora i pacchetti per 10.1.2.5, 10.1.2.200 e 10.1.3.1?</p>
<p class="esercizio"><span class="liv">◆</span> <b>10.</b> Perché a volte <code>traceroute</code> mostra righe con asterischi (<code>* * *</code>) pur raggiungendo la destinazione?</p>
<p class="esercizio"><span class="liv">◆</span> <b>11.</b> Perché nel DHCP anche il messaggio Request viene inviato in broadcast?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Due PC, 192.168.1.10 e 192.168.1.11, aprono entrambi una connessione dalla porta 50000 verso 93.184.216.34:443, dietro un router NAT con indirizzo pubblico 203.0.113.5. Scrivi una possibile tabella di traduzione e spiega come il router distingue le risposte.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Spiega il conteggio all'infinito con tre router in linea A — B — C quando cade il collegamento B — C. Come lo limita RIP?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> YouTube annunciava 208.65.152.0/22; Pakistan Telecom annunciò 208.65.153.0/24. Perché il traffico mondiale seguì il secondo annuncio? Come avrebbe aiutato l'RPKI?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>15.</b> Un attaccante controlla 1000 macchine, ciascuna capace di inviare 1 Mbit/s di richieste DNS con indirizzo sorgente falsificato, con un fattore di amplificazione di 50. Quanto traffico arriva alla vittima? Quale misura, applicata da tutti, renderebbe impossibile l'attacco?</p>

## !Laboratorio di programmazione

### Calcolatore di sottoreti e piano VLSM

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆</span> Usa il modulo <code>ipaddress</code> per descrivere una rete e per progettare un piano di indirizzamento.</p>

```python
import ipaddress, math

def descrivi(cidr: str) -> None:
    iface = ipaddress.ip_interface(cidr)
    rete = iface.network
    print(f"interfaccia  {iface}")
    print(f"rete         {rete.with_prefixlen}  maschera {rete.netmask}")
    print(f"broadcast    {rete.broadcast_address}")
    if rete.num_addresses > 2:
        primo, ultimo = rete.network_address + 1, rete.broadcast_address - 1
        utili = rete.num_addresses - 2
        print(f"host         {primo} – {ultimo}  ({utili} utilizzabili)")
    print(f"privata      {rete.is_private}")

def pianifica(blocco: str, richieste: dict[str, int]) -> list:
    """VLSM: assegna le sottoreti dalla più grande alla più piccola."""
    base = ipaddress.ip_network(blocco)
    corrente = int(base.network_address)
    piano = []
    for nome, host in sorted(richieste.items(), key=lambda kv: -kv[1]):
        bit_host = math.ceil(math.log2(host + 2))             # + rete e broadcast
        dimensione = 2 ** bit_host
        # allineamento al multiplo
        corrente = -(-corrente // dimensione) * dimensione
        rete = ipaddress.ip_network((corrente, 32 - bit_host))
        if not rete.subnet_of(base):
            raise ValueError(f"il blocco {blocco} non basta per {nome}")
        piano.append((nome, host, rete))
        corrente += dimensione
    return piano

descrivi("192.168.10.77/26")
richieste = {"Didattica": 100, "Uffici": 50, "Server": 20,
             "Collegamento A": 2, "Collegamento B": 2}
for nome, host, rete in pianifica("172.16.0.0/24", richieste):
    liberi = rete.num_addresses - 2
    print(f"{nome:15s} {host:4d} host  →  {str(rete):18s} ({liberi} disponibili)")
```

L'output riproduce gli esempi del capitolo. La riga dell'allineamento usa la divisione intera arrotondata per eccesso (`-(-a // b)`): ogni sottorete deve iniziare a un multiplo della propria dimensione, altrimenti il prefisso non sarebbe valido. Prova a chiedere più host di quanti il blocco ne possa contenere e osserva l'errore.

### Il checksum dell'intestazione IPv4

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆</span> Implementa il checksum di Internet (RFC 1071) e verificalo su un'intestazione reale.</p>

```c
#include <stdint.h>
#include <stdio.h>

/* checksum di Internet (RFC 1071): complemento a uno
   della somma in complemento a uno delle parole di 16 bit */
static uint16_t checksum(const uint8_t *dati, size_t n) {
    uint32_t somma = 0;
    for (size_t i = 0; i + 1 < n; i += 2)
        /* parole di 16 bit, big-endian */
        somma += (uint32_t)(dati[i] << 8 | dati[i + 1]);
    if (n % 2)
        somma += (uint32_t)dati[n - 1] << 8;                 /* byte finale dispari */
    while (somma >> 16)
        /* riporto all'indietro */
        somma = (somma & 0xFFFF) + (somma >> 16);
    return (uint16_t)~somma;
}

int main(void) {
    /* intestazione IPv4 di esempio con il campo checksum (byte 10 e 11) azzerato */
    uint8_t h[20] = {0x45, 0x00, 0x00, 0x73, 0x00, 0x00, 0x40, 0x00, 0x40, 0x11,
                     0x00, 0x00, 0xc0, 0xa8, 0x00, 0x01, 0xc0, 0xa8, 0x00, 0xc7};
    uint16_t c = checksum(h, sizeof h);
    printf("checksum calcolato: 0x%04x\n", c);                 /* 0xb861 */
    h[10] = (uint8_t)(c >> 8);
    h[11] = (uint8_t)(c & 0xFF);
    /* su un'intestazione corretta il checksum ricalcolato vale 0 */
    printf("verifica: 0x%04x\n", checksum(h, sizeof h));
    /* un router decrementa il TTL */
    h[8]--;
    printf("dopo il TTL: 0x%04x (va ricalcolato)\n", checksum(h, sizeof h));
    return 0;
}
```

Lo stesso algoritmo, con piccole varianti, protegge le intestazioni di ICMP, UDP e TCP. È un controllo debole, pensato per gli errori casuali: chiunque modifichi un pacchetto può ricalcolarlo, quindi non offre alcuna protezione contro un attaccante.

### Il prefisso più lungo con un trie

<p class="esercizio"><span class="lang">Java</span><span class="liv">◆◆</span> Realizza la tabella di routing di un router con un trie binario.</p>

```java
import java.util.List;

public class Router {
    /** Nodo di un trie binario: ogni livello corrisponde a un bit dell'indirizzo. */
    private static final class Nodo {
        Nodo zero, uno;
        // non nullo se qui termina un prefisso
        String prossimoSalto;
    }

    private final Nodo radice = new Nodo();

    static int ip(String s) {
        int v = 0;
        for (String x : s.split("\\.")) v = (v << 8) | Integer.parseInt(x);
        return v;
    }

    void aggiungi(String prefisso, String salto) {
        String[] parti = prefisso.split("/");
        int indirizzo = ip(parti[0]), lunghezza = Integer.parseInt(parti[1]);
        Nodo n = radice;
        for (int i = 0; i < lunghezza; i++) {
            boolean bit = ((indirizzo >>> (31 - i)) & 1) == 1;
            if (bit) { if (n.uno == null) n.uno = new Nodo(); n = n.uno; }
            else     { if (n.zero == null) n.zero = new Nodo(); n = n.zero; }
        }
        n.prossimoSalto = salto;
    }

    /** Scende seguendo i bit e ricorda l'ultimo prefisso incontrato: il più lungo. */
    String cerca(String destinazione) {
        int d = ip(destinazione);
        Nodo n = radice;
        String migliore = radice.prossimoSalto;
        for (int i = 0; i < 32 && n != null; i++) {
            n = ((d >>> (31 - i)) & 1) == 1 ? n.uno : n.zero;
            if (n != null && n.prossimoSalto != null) migliore = n.prossimoSalto;
        }
        return migliore == null ? "nessuna rotta" : migliore;
    }

    public static void main(String[] args) {
        Router r = new Router();
        r.aggiungi("0.0.0.0/0", "fornitore Internet");
        r.aggiungi("10.0.0.0/8", "R1");
        r.aggiungi("10.1.0.0/16", "R2");
        r.aggiungi("10.1.2.0/24", "R3");
        for (String d : List.of("10.1.2.5", "10.1.9.9", "10.200.0.1", "8.8.8.8"))
            System.out.printf("%-12s -> %s%n", d, r.cerca(d));
    }
}
```

L'output è `R3`, `R2`, `R1` e `fornitore Internet`, come nell'esempio del capitolo. Nota l'uso di `>>>` (scorrimento senza segno): con `>>` gli indirizzi con il primo bit a 1, cioè da 128.0.0.0 in su, darebbero risultati sbagliati, perché in Java gli `int` hanno segno.

### Abbreviare ed espandere gli indirizzi IPv6

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆◆</span> Scrivi due funzioni che espandano e comprimano gli indirizzi IPv6 secondo l'RFC 5952.</p>

```javascript
// espande un indirizzo IPv6 negli otto gruppi completi
function espandi(indirizzo) {
  const [sinistra, destra] = indirizzo.includes("::")
    ? indirizzo.split("::")
    : [indirizzo, null];
  const a = sinistra ? sinistra.split(":") : [];
  const b = destra ? destra.split(":") : [];
  const mancanti = destra === null ? 0 : 8 - a.length - b.length;
  const gruppi = [...a, ...Array(mancanti).fill("0"), ...b];
  if (gruppi.length !== 8 || gruppi.some((g) => !/^[0-9a-f]{1,4}$/i.test(g)))
    throw new Error(`indirizzo non valido: ${indirizzo}`);
  return gruppi.map((g) => g.toLowerCase().padStart(4, "0")).join(":");
}

// RFC 5952: zeri iniziali tolti, "::" sulla sequenza di zeri
// più lunga, purché di almeno due gruppi
function comprimi(indirizzo) {
  const g = espandi(indirizzo).split(":").map((x) => x.replace(/^0+(?=.)/, ""));
  let inizio = -1, lung = 0;
  for (let i = 0; i < 8; i++) {
    let j = i;
    while (j < 8 && g[j] === "0") j++;
    if (j - i > lung) { inizio = i; lung = j - i; }
    if (j > i) i = j;
  }
  if (lung < 2) return g.join(":");
  return g.slice(0, inizio).join(":") + "::" + g.slice(inizio + lung).join(":");
}

const prove = ["2001:0db8:0000:0000:0000:ff00:0042:8329",
               "fe80:0000:0000:0000:021a:2bff:fe3c:4d5e",
               "2001:db8:0:1:0:0:0:1", "0:0:0:0:0:0:0:1", "2001:db8::8a2e:370:7334"];
for (const a of prove) console.log(`${comprimi(a).padEnd(26)} ${espandi(a)}`);
```

I risultati coincidono con quelli del modulo `ipaddress` di Python, usato come riferimento. L'RFC 5952 esiste proprio perché lo stesso indirizzo si può scrivere in molti modi: senza una forma canonica, confrontare indirizzi come stringhe (in un log, in una regola di firewall, in una lista di blocco) porta a errori e a possibili elusioni.

### Il conteggio all'infinito

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Simula un protocollo distance vector su tre router e osserva che cosa succede quando un collegamento si guasta.</p>

```python
# in RIP 16 significa "irraggiungibile"
INF = 16

def bidirezionali(*archi):
    return {**{(a, b): c for a, b, c in archi}, **{(b, a): c for a, b, c in archi}}

def turno(collegamenti, tabelle):
    """Ogni router ricalcola le distanze dai vettori dei vicini (Bellman–Ford)."""
    nuove = {}
    for r in tabelle:
        nuove[r] = {}
        for dest in tabelle[r]:
            migliore = 0 if dest == r else INF
            for (a, b), costo in collegamenti.items():
                if a == r and dest != r:
                    migliore = min(migliore, costo + tabelle[b][dest])
            nuove[r][dest] = min(migliore, INF)
    return nuove

def mostra(t, tabelle):
    a, b = tabelle['A']['C'], tabelle['B']['C']
    print(f"  turno {t:2d}: A→C = {a:2d}   B→C = {b:2d}")

router = "ABC"
tabelle = {r: {d: 0 if r == d else INF for d in router} for r in router}

rete = bidirezionali(("A", "B", 1), ("B", "C", 1))      # A — B — C
print("convergenza:")
for t in range(1, 3):
    tabelle = turno(rete, tabelle)
    mostra(t, tabelle)

# si guasta il collegamento B — C
rete = bidirezionali(("A", "B", 1))
print("dopo il guasto (conteggio all'infinito):")
t = 0
while tabelle["A"]["C"] < INF or tabelle["B"]["C"] < INF:
    t += 1
    tabelle = turno(rete, tabelle)
    if t <= 3 or tabelle["A"]["C"] == INF:
        mostra(t, tabelle)
```

Dopo il guasto B crede di poter raggiungere C attraverso A (che però passava da B): le distanze salgono di uno alla volta, 3, 4, 5…, e solo al quindicesimo turno entrambi i router arrivano a 16 e dichiarano C irraggiungibile. Con aggiornamenti ogni 30 secondi sarebbero diversi minuti di traffico perso in un ciclo. Come estensione, implementa lo *split horizon* (un router non annuncia a un vicino le rotte imparate da quel vicino) e verifica che il problema scompaia in questa rete.

### Diagnosi di rete dalla riga di comando

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆</span> I comandi fondamentali per esplorare la configurazione IP e il percorso dei pacchetti su Linux.</p>

```bash
ip -br addr                              # indirizzi IPv4 e IPv6 di ogni interfaccia
ip route show                            # tabella di routing IPv4
ip -6 route show                         # tabella di routing IPv6
# rotta e indirizzo sorgente usati per una destinazione
ip route get 1.1.1.1
ping -c 4 1.1.1.1                        # raggiungibilità e RTT
tracepath 1.1.1.1                        # percorso e MTU lungo il percorso
traceroute -n 1.1.1.1                    # percorso, senza risoluzione dei nomi
# traceroute ripetuto con statistiche di perdita
mtr -rw -c 20 1.1.1.1
```

<p class="esercizio"><span class="lang">PowerShell</span><span class="liv">◆</span> Gli stessi strumenti su Windows.</p>

```powershell
Get-NetIPAddress -AddressFamily IPv4 |
    Select-Object InterfaceAlias, IPAddress, PrefixLength
Get-NetRoute -DestinationPrefix '0.0.0.0/0'          # gateway predefinito
# rotta scelta per una destinazione
Find-NetRoute -RemoteIPAddress 1.1.1.1
Test-NetConnection 1.1.1.1 -TraceRoute               # ping e percorso
# raggiungibilità di una porta TCP
Test-NetConnection example.com -Port 443
```

## !Progetto del capitolo

!!! progetto "Progetto: il simulatore di una rete IP"
    **Obiettivo.** Realizzare in Python un piccolo simulatore di rete che metta insieme indirizzamento, tabelle di routing e protocolli dinamici, per progettare e verificare la rete di una sede.

    **Specifica minima.**

    1. Un pianificatore VLSM che legga da un file JSON il blocco disponibile e le reti richieste e produca il piano di indirizzamento, segnalando gli errori.
    2. Classi `Router` e `Interfaccia` con indirizzi e prefissi; le rotte connesse vengono aggiunte automaticamente.
    3. Inoltro con la regola del prefisso più lungo e decremento del TTL; un pacchetto con TTL a zero genera un messaggio ICMP Time Exceeded simulato.
    4. Un comando `traceroute` simulato che mostri i router attraversati tra due host.
    5. Un protocollo link state semplificato: ogni router conosce i costi dei collegamenti e calcola le rotte con Dijkstra; il guasto di un collegamento provoca il ricalcolo.
    6. Una topologia di prova con almeno cinque router e quattro reti locali.

    **Estensioni.** Il protocollo distance vector con split horizon e il confronto dei tempi di convergenza; un router NAT con tabella di traduzione; un'esportazione della topologia in Graphviz.

    **Collegamento con la sicurezza.** Simulare l'iniezione di una rotta falsa da parte di un router non autorizzato e mostrare come l'autenticazione dei messaggi di routing la impedisca.

    **Valutazione suggerita.** Correttezza del routing e dei calcoli (35%), protocollo dinamico (25%), qualità del codice e test (20%), relazione (20%).

## !Soluzioni degli esercizi di teoria

1. Maschera 255.255.240.0; rete 10.45.128.0; broadcast 10.45.143.255; 2<sup>12</sup> − 2 = 4094 host.
2. No: con /25 la prima è nella rete 192.168.5.0 (host da .1 a .126), la seconda nella 192.168.5.128. Servono un router e i rispettivi gateway.
3. Servono 3 bit di sottorete (2³ = 8 ≥ 6): prefisso /27, 30 host per sottorete. Le prime tre: 192.168.100.0/27, 192.168.100.32/27, 192.168.100.64/27.
4. 200 host: 10.0.0.0/24; 100 host: 10.0.1.0/25; 50 host: 10.0.1.128/26; 10 host: 10.0.1.192/28.
5. 192.168.16.0/21 (otto reti /24 contigue, a partire da un multiplo di 8).
6. Dati per frammento al massimo 976 byte (multiplo di 8 non superiore a 980). Frammenti: 976 byte, offset 0, MF 1; 976 byte, offset 122, MF 1; 428 byte, offset 244, MF 0.
7. `2001:db8:0:1::1`; `fe80::21a:2bff:fe3c:4d5e`; `2001:0db8:0000:0000:0000:8a2e:0370:7334`.
8. Si divide il MAC a metà, si inserisce `ff:fe` e si inverte il bit U/L del primo byte (0x00 diventa 0x02): `021a:2bff:fe3c:4d5e`. Non si usa più perché rende lo stesso dispositivo riconoscibile su qualsiasi rete, permettendo di tracciarne gli spostamenti.
9. 10.1.2.5 va ancora a R3 (non è in 10.1.2.128/25); 10.1.2.200 va a R4 (/25 più specifico del /24); 10.1.3.1 va a R2.
10. Alcuni router non rispondono con ICMP Time Exceeded (per configurazione o per limitarne la frequenza), oppure un firewall filtra le risposte; i pacchetti vengono comunque inoltrati, quindi la destinazione viene raggiunta.
11. Perché il client non ha ancora un indirizzo e perché così tutti i server che hanno fatto un'offerta sanno quale è stata accettata e possono liberare gli indirizzi proposti.
12. Per esempio 192.168.1.10:50000 → 203.0.113.5:40001 e 192.168.1.11:50000 → 203.0.113.5:40002. Le risposte del server arrivano alle porte 40001 e 40002, e il router usa la porta di destinazione per ritrovare nella tabella l'host interno corretto.
13. Dopo il guasto B non ha più una rotta diretta per C, ma riceve da A l'annuncio «C a distanza 2» (che in realtà passava da B) e aggiorna la propria stima a 3; A, ricevendo 3 da B, passa a 4, e così via finché entrambi arrivano all'infinito. RIP lo limita fissando l'infinito a 16 e con split horizon e poison reverse.
14. Per la regola del prefisso più lungo: per gli indirizzi in 208.65.153.0/24 il /24 è più specifico del /22 e vince ovunque venga ricevuto, indipendentemente dalla sua origine. Con l'RPKI YouTube avrebbe pubblicato un ROA che autorizza solo il proprio AS ad annunciare quei prefissi (con lunghezza massima /22), e i router che applicano la validazione avrebbero scartato l'annuncio con origine non valida.
15. 1000 × 1 Mbit/s × 50 = 50 Gbit/s. Il filtraggio in ingresso (BCP 38) applicato dalle reti in cui si trovano le macchine dell'attaccante: i pacchetti con sorgente falsificata non uscirebbero dalla rete di origine.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 20 ore: IPv4 e frammentazione (3 ore), indirizzamento e subnetting (6 ore, con molti esercizi), DHCP, NAT e ICMP (3 ore), IPv6 (3 ore), routing e BGP (3 ore), sicurezza (2 ore).
    - **Il subnetting si impara facendolo**: servono molti esercizi brevi e ripetuti; siti come subnettingpractice.com generano esercizi infiniti con correzione. Il trucco del «numero magico» (256 meno il valore della maschera nel byte interessante) aiuta molto chi fatica con il binario.
    - **Laboratori**: in Packet Tracer o GNS3 si costruisce una rete con tre router, si configurano prima le rotte statiche e poi OSPF, e si osserva la convergenza staccando un cavo. Con Wireshark si catturano lo scambio DHCP, un `ping` e un `traceroute`.
    - **Internet reale**: strumenti pubblici come bgp.he.net, RIPEstat e i *looking glass* degli operatori mostrano AS, prefissi e percorsi reali; cercare l'AS della propria scuola o del proprio fornitore è un'attività che appassiona.
    - **Errori comuni**: confondere maschera e indirizzo di rete; dimenticare che rete e broadcast non sono assegnabili; pensare che il router scelga la rotta "più corta" invece della più specifica; credere che il NAT sia una protezione sufficiente; ignorare IPv6.
    - **Verifica**: esercizi 1–9 e 12 per lo scritto (il subnetting si presta a prove a tempo); 10, 11, 13–15 per l'orale.

## !Letture consigliate

- J. F. Kurose, K. W. Ross, *Computer Networking: A Top-Down Approach*, 8ª edizione, Pearson: i capitoli sul livello di rete, divisi tra piano dati e piano di controllo.
- R. White, E. Banks, *Computer Networking Problems and Solutions*, Addison-Wesley. Spiega i protocolli a partire dai problemi che risolvono.
- S. Hogg, E. Vyncke, *IPv6 Security*, Cisco Press. I rischi specifici di IPv6 e come gestirli.
- J. Doyle, J. Carroll, *Routing TCP/IP, Volume I e II*, Cisco Press. Il riferimento approfondito su OSPF, BGP e gli altri protocolli di routing.
- W. Odom, *CCNA 200-301 Official Cert Guide*, Cisco Press. Utile anche senza puntare alla certificazione, per la quantità di esempi di configurazione.
- M. W. Lucas, *Networking for Systems Administrators*, Tilted Windmill Press, 2015. Breve e pratico, scritto per chi gestisce server e reti ogni giorno.
- I corsi gratuiti di RIPE NCC Academy (academy.ripe.net) su IPv6 e sulla sicurezza del routing.
- Gli RFC 791 (IPv4), 8200 (IPv6), 4632 (CIDR), 1918 (indirizzi privati), 2328 (OSPF), 4271 (BGP), 2827 (BCP 38), da consultare su rfc-editor.org.

