<p class="lead">IP porta i pacchetti da un host all'altro, ma sugli host girano decine di programmi che comunicano contemporaneamente, e IP può perdere, duplicare o riordinare i pacchetti. Il livello di trasporto consegna i dati al processo giusto e, con TCP, li trasforma in un flusso affidabile e ordinato. Sopra di esso vivono i protocolli che le persone usano davvero: il web, la posta, la risoluzione dei nomi, l'accesso remoto. Questo capitolo li segue dal funzionamento interno fino agli attacchi che li colpiscono e ai meccanismi, come TLS, che li proteggono.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - spiegare porte, socket e multiplexing, e scegliere tra UDP e TCP;
    - descrivere l'apertura e la chiusura di una connessione TCP, le ritrasmissioni, il controllo di flusso e quello di congestione;
    - spiegare perché è nato QUIC e su che cosa si basa HTTP/3;
    - descrivere la gerarchia e la risoluzione del DNS, i tipi di record e gli attacchi al DNS;
    - leggere richieste e risposte HTTP, con metodi, codici di stato, intestazioni e cookie;
    - descrivere l'handshake di TLS 1.3 e il ruolo dei certificati;
    - spiegare il percorso di un messaggio di posta e le difese SPF, DKIM e DMARC;
    - riconoscere scansioni di porte, SYN flood, avvelenamento della cache DNS e altri attacchi ai protocolli.

## Il livello di trasporto

### Porte e socket

Il livello di trasporto fornisce una comunicazione **tra processi**, non solo tra host. Per distinguere i processi usa le **porte**, numeri di 16 bit (da 0 a 65.535). Una comunicazione è identificata da cinque valori, la **quintupla**: protocollo, indirizzo e porta sorgente, indirizzo e porta di destinazione. Il sistema operativo usa la quintupla per consegnare ogni segmento al **socket** giusto, l'oggetto con cui un programma legge e scrive dati sulla rete (capitolo 2): è il **demultiplexing**.

Le porte si dividono in tre fasce:

- **note** (*well-known*, 0–1023): assegnate dalla IANA ai servizi standard; su Linux solo i processi privilegiati possono mettersi in ascolto su di esse;
- **registrate** (1024–49.151): usate da applicazioni specifiche, come 3306 per MySQL o 3389 per il desktop remoto di Windows;
- **effimere** (49.152–65.535 secondo la IANA, 32.768–60.999 di default su Linux): assegnate dal sistema operativo ai client per le connessioni in uscita.

| Porta | Protocollo | Servizio |
|---|---|---|
| 20, 21 | TCP | FTP (dati, controllo) |
| 22 | TCP | SSH, SFTP |
| 23 | TCP | Telnet (in chiaro, da non usare) |
| 25, 587 | TCP | SMTP (tra server, invio dai client) |
| 53 | UDP, TCP | DNS |
| 67, 68 | UDP | DHCP |
| 80, 443 | TCP (443 anche UDP) | HTTP, HTTPS (HTTP/3 su UDP) |
| 123 | UDP | NTP |
| 143, 993 | TCP | IMAP, IMAP su TLS |
| 161, 162 | UDP | SNMP |
| 389, 636 | TCP | LDAP, LDAP su TLS |
| 445 | TCP | SMB (condivisioni Windows) |
| 3389 | TCP | RDP (desktop remoto) |

Una porta non "è" un servizio: è solo una convenzione. Un server SSH può ascoltare sulla porta 2222 e un malware può usare la 443 per confondersi con il traffico web. Per questo gli strumenti di sicurezza moderni riconoscono i protocolli analizzando il contenuto, non solo il numero di porta.

### UDP

**UDP** (*User Datagram Protocol*, RFC 768) aggiunge a IP quasi solo le porte. La sua intestazione è di 8 byte: porta sorgente, porta destinazione, lunghezza e checksum. Non stabilisce connessioni, non ritrasmette, non garantisce l'ordine e non controlla la congestione. Sembra poco, ma è proprio ciò che serve in molti casi:

- **richieste brevi** con una sola risposta, dove aprire una connessione costerebbe più del messaggio: DNS, NTP, DHCP;
- **dati in tempo reale**, dove un pacchetto in ritardo è inutile e ritrasmetterlo peggiorerebbe le cose: voce su IP, videoconferenze, giochi online;
- **protocolli che realizzano da sé l'affidabilità** con regole su misura, come QUIC.

Proprio perché non c'è una connessione, l'indirizzo sorgente di un datagramma UDP non viene mai verificato: è la ragione per cui gli attacchi di amplificazione del capitolo 7 sfruttano sempre servizi UDP.

## TCP

### Il servizio

**TCP** (*Transmission Control Protocol*, oggi RFC 9293) offre ai processi un **flusso di byte affidabile, ordinato e bidirezionale**, costruito sopra il servizio inaffidabile di IP. Per farlo usa numeri di sequenza, conferme, ritrasmissioni, controllo di flusso e controllo di congestione. Il prezzo è una fase di apertura della connessione, intestazioni più grandi (20 byte senza opzioni) e la possibilità di ritardi quando un pacchetto va perso, perché i dati successivi aspettano che venga ritrasmesso.

<figure>
<img src="fig/c08_tcp_header.svg" alt="">
<figcaption>Figura – L'intestazione TCP. I numeri di sequenza e di conferma contano i byte; i flag controllano la connessione; la finestra serve al controllo di flusso.</figcaption>
</figure>

I **flag** principali sono SYN (apertura), ACK (il numero di conferma è valido), FIN (chiusura ordinata), RST (interruzione immediata), PSH (consegna subito i dati all'applicazione) e URG, quasi mai usato.

### Apertura e chiusura della connessione

Una connessione TCP si apre con la **stretta di mano a tre vie** (*three-way handshake*):

1. il client invia un segmento **SYN** con un numero di sequenza iniziale *x* scelto a caso;
2. il server risponde con **SYN-ACK**: il proprio numero iniziale *y* e la conferma *x* + 1;
3. il client conferma con **ACK** *y* + 1; da questo momento entrambi possono inviare dati.

<figure>
<img src="fig/c08_handshake.svg" alt="">
<figcaption>Figura – A sinistra l'apertura di una connessione TCP (SYN, SYN-ACK, ACK); a destra la chiusura, in cui ciascuna direzione viene chiusa separatamente con FIN e ACK.</figcaption>
</figure>

I numeri di sequenza iniziali sono casuali per due motivi: evitare che segmenti di una vecchia connessione vengano scambiati per una nuova, e impedire a un attaccante di indovinarli. Negli anni Ottanta e Novanta molti sistemi usavano numeri prevedibili, e un attaccante poteva inserirsi in una connessione o aprirne una falsificando l'indirizzo sorgente di un host fidato: è la tecnica usata nel celebre attacco di Kevin Mitnick del 1994.

La chiusura è indipendente nelle due direzioni: chi ha finito di inviare manda un **FIN**, l'altro lo conferma e può continuare a inviare finché non manda a sua volta il proprio FIN. Chi chiude per primo resta per un certo tempo nello stato **TIME_WAIT** (da qualche decina di secondi a due minuti), per assorbire eventuali segmenti ritardati. Un **RST** interrompe invece la connessione immediatamente, per esempio quando arriva un segmento per una porta su cui nessuno è in ascolto.

### Affidabilità: conferme e ritrasmissioni

TCP numera ogni **byte** del flusso. Il ricevente invia conferme **cumulative**: l'ACK *n* significa "ho ricevuto tutto fino al byte *n* − 1, mi aspetto il byte *n*". Il mittente mantiene un timer per i dati non ancora confermati e, se scade, li ritrasmette. La durata del timer (**RTO**, *Retransmission TimeOut*) deve adattarsi all'RTT della connessione: troppo breve causa ritrasmissioni inutili, troppo lunga rallenta il recupero. L'RFC 6298 la calcola con medie mobili dell'RTT misurato (*R*) e della sua variabilità:

<p class="formula">RTTVAR ← ¾ · RTTVAR + ¼ · |SRTT − R|&emsp;&emsp;SRTT ← ⅞ · SRTT + ⅛ · R&emsp;&emsp;RTO = SRTT + 4 · RTTVAR</p>

!!! esempio "Calcolo dell'RTO"
    La prima misura dà *R* = 100 ms: si pone SRTT = 100 e RTTVAR = 50, quindi RTO = 300 ms. La misura successiva vale 120 ms: RTTVAR = 0,75 · 50 + 0,25 · 20 = 42,5 e SRTT = 0,875 · 100 + 0,125 · 120 = 102,5, quindi RTO = 102,5 + 170 = 272,5 ms. Lo standard impone comunque un minimo di 1 secondo, che molti sistemi riducono (Linux usa 200 ms). A ogni scadenza consecutiva l'RTO raddoppia.

Aspettare la scadenza del timer è lento. Per questo TCP usa anche la **ritrasmissione veloce** (*fast retransmit*): se il ricevente riceve un segmento fuori ordine, ripete l'ultimo ACK; tre ACK duplicati indicano quasi certamente che un segmento è andato perso, e il mittente lo ritrasmette subito. Le estensioni **SACK** (*Selective ACK*) permettono inoltre di confermare blocchi ricevuti fuori ordine, così da ritrasmettere solo ciò che manca davvero.

### Controllo di flusso

Il ricevente comunica in ogni segmento, nel campo **finestra**, quanti byte è disposto a ricevere ancora nel proprio buffer. Il mittente non può avere in volo più dati non confermati di quanto indica la finestra: è il **controllo di flusso**, che impedisce a un mittente veloce di sommergere un ricevente lento. Una finestra di 16 bit vale al massimo 65.535 byte, troppo poco per le reti moderne: con un RTT di 100 ms limiterebbe il throughput a circa 5,2 Mbit/s, qualunque sia la banda. L'opzione **window scaling** moltiplica la finestra fino a 1 GB; per riempire un collegamento da 1 Gbit/s con RTT 100 ms servono 12,5 MB in volo, il prodotto banda-ritardo del capitolo 6.

### Controllo di congestione

Il controllo di flusso protegge il ricevente; il **controllo di congestione** protegge la rete. Se tutti i mittenti inviassero alla massima velocità, le code dei router si riempirebbero, i pacchetti verrebbero scartati, le ritrasmissioni aumenterebbero il carico e la rete collasserebbe. È ciò che accadde a Internet nell'ottobre 1986, quando il throughput tra due sedi di Berkeley crollò di un fattore mille. Van Jacobson rispose nel 1988 con gli algoritmi che sono ancora alla base di TCP.

Il mittente mantiene una **finestra di congestione** (*cwnd*) e invia al massimo il minimo tra cwnd e la finestra del ricevente. La cwnd evolve così:

- **slow start**: si parte da pochi segmenti e si raddoppia la cwnd a ogni RTT (crescita esponenziale), finché non si raggiunge una soglia (*ssthresh*);
- **congestion avoidance**: oltre la soglia si aggiunge un segmento per RTT (crescita lineare);
- alla **perdita** segnalata da tre ACK duplicati, si dimezzano soglia e cwnd e si riprende la crescita lineare (*fast recovery*); alla **scadenza del timer**, segno di congestione grave, la cwnd torna al minimo e si ricomincia lo slow start.

<figure>
<img src="fig/c08_cwnd.svg" alt="">
<figcaption>Figura – L'evoluzione della finestra di congestione in TCP Reno: slow start esponenziale fino alla soglia, crescita lineare, dimezzamento dopo tre ACK duplicati (RTT 12) e ritorno a 1 dopo la scadenza del timer (RTT 23).</figcaption>
</figure>

Questo schema, detto **AIMD** (*Additive Increase, Multiplicative Decrease*), fa sì che più connessioni che condividono un collegamento convergano verso una divisione equa della banda. Nel tempo sono nati algoritmi più adatti alle reti veloci: **CUBIC**, predefinito in Linux e Windows, fa crescere la finestra con una funzione cubica del tempo trascorso dall'ultima perdita; **BBR**, sviluppato da Google, non aspetta le perdite ma stima direttamente banda e RTT minimo del percorso. La notifica esplicita di congestione (**ECN**) permette ai router di segnalare la congestione marcando i pacchetti invece di scartarli.

### QUIC e HTTP/3

TCP ha alcuni limiti difficili da superare: l'apertura della connessione e quella di TLS richiedono più scambi prima di inviare dati; una perdita blocca tutti i dati successivi anche se appartengono a richieste indipendenti (*head-of-line blocking*); e cambiarlo è quasi impossibile, perché è implementato nei kernel e "conosciuto" da milioni di firewall e apparati intermedi che scartano ciò che non riconoscono.

**QUIC** (RFC 9000), nato da Google e standardizzato dall'IETF nel 2021, risolve questi problemi costruendo il trasporto sopra UDP, nello spazio utente:

- integra TLS 1.3: connessione e cifratura si stabiliscono insieme in un solo RTT, e con un server già contattato si possono inviare dati subito (*0-RTT*);
- trasporta più **flussi** indipendenti nella stessa connessione: la perdita di un pacchetto blocca solo il flusso a cui appartiene;
- cifra quasi tutta l'intestazione, così gli apparati intermedi non possono interpretarla né irrigidirne l'evoluzione;
- identifica la connessione con un ID e non con la quintupla: un telefono che passa dal Wi-Fi alla rete mobile mantiene la connessione (*migrazione*).

**HTTP/3** è HTTP sopra QUIC. Oggi una parte rilevante del traffico web verso i grandi servizi viaggia su QUIC, cosa che pone un problema pratico alla sicurezza aziendale: i firewall che ispezionano il traffico TLS su TCP non vedono il contenuto di QUIC, e molte organizzazioni bloccano la porta UDP 443 per costringere i browser a tornare a HTTP/2 su TCP.

!!! sicurezza "Collegamento con la sicurezza"
    Il funzionamento di TCP è alla base di tre classi di attacchi. Il **SYN flood** invia migliaia di SYN con indirizzi falsificati: il server riserva risorse per ogni connessione semiaperta e le esaurisce; la difesa sono i **SYN cookie**, che codificano lo stato della connessione nel numero di sequenza del SYN-ACK, così il server non deve memorizzare nulla finché non riceve l'ACK finale. La **scansione delle porte** sfrutta le risposte diverse a un SYN (SYN-ACK se la porta è aperta, RST se è chiusa, nessuna risposta se è filtrata) per mappare i servizi di un host, come fa `nmap -sS`. Infine l'**iniezione di RST**: un apparato sul percorso che conosce i numeri di sequenza può interrompere una connessione inviando un RST falsificato, una tecnica usata da alcuni sistemi di censura nazionali.

## DNS

### Nomi e gerarchia

Le persone ricordano nomi come `www.polimi.it`, i protocolli usano indirizzi IP. Il **DNS** (*Domain Name System*, RFC 1034 e 1035) traduce gli uni negli altri. È un database distribuito e gerarchico, con una struttura ad albero (capitolo 3): la **radice**, i **domini di primo livello** (TLD) come `.it`, `.com`, `.org`, poi i domini di secondo livello (`polimi.it`) e così via. Ogni parte dell'albero è una **zona** gestita da qualcuno che ne è autorevole: i server radice conoscono i server dei TLD, i server di `.it` (gestiti dal Registro .it presso il CNR di Pisa) conoscono quelli dei domini italiani, e così via.

<figure>
<img src="fig/c08_dns.svg" alt="">
<figcaption>Figura – La risoluzione di www.esempio.it: il client chiede al resolver ricorsivo, che interroga in modo iterativo un server radice, un server del TLD .it e infine il server autorevole del dominio, e memorizza le risposte in cache.</figcaption>
</figure>

### La risoluzione

Quando un programma deve contattare `www.esempio.it`:

1. il sistema operativo controlla la propria cache e il file `hosts`, poi invia la domanda a un **resolver ricorsivo**, configurato via DHCP (quello del fornitore o un servizio pubblico come 1.1.1.1 o 9.9.9.9);
2. se il resolver non ha la risposta in cache, interroga in modo **iterativo** un **server radice**, che lo rimanda ai server di `.it`;
3. i server di `.it` lo rimandano ai **server autorevoli** di `esempio.it`;
4. il server autorevole risponde con l'indirizzo; il resolver lo restituisce al client e lo memorizza per il tempo indicato dal **TTL** del record.

Grazie alle cache, la grande maggioranza delle richieste non arriva mai ai server radice. I server radice sono 13 nomi logici (da `a.root-servers.net` a `m.root-servers.net`), ma in realtà oltre mille macchine sparse nel mondo, raggiunte con la tecnica **anycast**: lo stesso indirizzo IP è annunciato via BGP da molti luoghi, e ogni richiesta arriva alla copia più vicina.

### I tipi di record

| Record | Contenuto | Esempio |
|---|---|---|
| A | indirizzo IPv4 | `www.esempio.it. A 203.0.113.10` |
| AAAA | indirizzo IPv6 | `www.esempio.it. AAAA 2001:db8::10` |
| CNAME | alias verso un altro nome | `shop.esempio.it. CNAME negozi.fornitore.com.` |
| MX | server di posta del dominio, con priorità | `esempio.it. MX 10 mail.esempio.it.` |
| NS | server autorevoli della zona | `esempio.it. NS ns1.esempio.it.` |
| TXT | testo libero (verifiche, SPF, DMARC) | `esempio.it. TXT "v=spf1 mx -all"` |
| PTR | risoluzione inversa (da IP a nome) | `10.113.0.203.in-addr.arpa. PTR www.esempio.it.` |
| SOA | parametri della zona | numero di serie, tempi di aggiornamento |
| CAA | autorità di certificazione autorizzate | `esempio.it. CAA 0 issue "letsencrypt.org"` |

### Gli attacchi al DNS

Il DNS è un bersaglio privilegiato: chi controlla le risposte decide dove vanno gli utenti. Il protocollo originale usa UDP senza alcuna autenticazione, e un resolver accetta la prima risposta che corrisponde alla domanda per identificativo (16 bit), nome e porta.

- **Avvelenamento della cache** (*cache poisoning*): l'attaccante inonda un resolver di risposte false sperando di indovinare l'identificativo prima che arrivi la risposta vera. Nel 2008 Dan Kaminsky mostrò che, chiedendo nomi inesistenti sempre diversi, si poteva ripetere il tentativo senza limiti e avvelenare un resolver in pochi secondi. La correzione d'emergenza, coordinata tra tutti i produttori, fu rendere casuale anche la porta sorgente, portando l'entropia da 16 a circa 32 bit.
- **Dirottamento** (*DNS hijacking*): modifica delle impostazioni DNS di un router domestico, di un server autorevole o della registrazione del dominio presso il registrar, spesso rubando le credenziali dell'account.
- **DNS tunneling**: dati esfiltrati o comandi di un malware nascosti in domande e risposte DNS (per esempio in sottodomini lunghi e casuali), sfruttando il fatto che il DNS è quasi sempre permesso in uscita.
- **Amplificazione**: già vista nel capitolo 7, con risposte molto più grandi delle domande.

Le difese sono di due tipi. **DNSSEC** firma digitalmente i record: un resolver che lo valida può verificare, con una catena di fiducia che parte dalla radice, che la risposta sia autentica e non modificata. Protegge l'**integrità** ma non la riservatezza. **DNS over TLS** (DoT, porta 853) e **DNS over HTTPS** (DoH) cifrano la comunicazione tra client e resolver, proteggendo la **riservatezza** delle domande da chi osserva la rete; per un'azienda, però, il DoH nei browser può aggirare i filtri DNS aziendali, ed è da gestire con le policy dei browser.

## HTTP e il web

### Richieste e risposte

**HTTP** (*HyperText Transfer Protocol*) è il protocollo del web, nato nel 1991 al CERN con Tim Berners-Lee. È un protocollo **richiesta-risposta** e **senza stato**: ogni richiesta è indipendente dalle precedenti. In HTTP/1.1 i messaggi sono testo leggibile:

```http
GET /corsi/reti.html HTTP/1.1
Host: www.esempio.it
User-Agent: Mozilla/5.0
Accept: text/html
Cookie: sessione=8f3a9c

HTTP/1.1 200 OK
Content-Type: text/html; charset=utf-8
Content-Length: 5120
Cache-Control: max-age=3600
Strict-Transport-Security: max-age=31536000

<!doctype html> …
```

La prima riga della richiesta contiene il **metodo**, il percorso e la versione; seguono le **intestazioni** e, dopo una riga vuota, l'eventuale corpo. L'intestazione `Host` permette di ospitare molti siti sullo stesso indirizzo IP (*virtual hosting*).

| Metodo | Uso | Sicuro | Idempotente |
|---|---|---|---|
| GET | leggere una risorsa | sì | sì |
| HEAD | come GET, solo le intestazioni | sì | sì |
| POST | inviare dati, creare una risorsa | no | no |
| PUT | creare o sostituire una risorsa | no | sì |
| PATCH | modificare parzialmente | no | no |
| DELETE | eliminare | no | sì |
| OPTIONS | chiedere i metodi permessi (usato dal CORS) | sì | sì |

Un metodo **sicuro** non modifica lo stato del server; uno **idempotente** produce lo stesso effetto se ripetuto. Una regola che molte applicazioni violano, con conseguenze di sicurezza (capitolo 30): una richiesta GET non deve mai modificare dati, perché può essere provocata da un semplice link o da un'immagine in un'altra pagina.

| Classe | Significato | Esempi |
|---|---|---|
| 1xx | informazione | 101 Switching Protocols (WebSocket) |
| 2xx | successo | 200 OK, 201 Created, 204 No Content |
| 3xx | reindirizzamento | 301 Moved Permanently, 302 Found, 304 Not Modified |
| 4xx | errore del client | 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many Requests |
| 5xx | errore del server | 500 Internal Server Error, 502 Bad Gateway, 503 Service Unavailable |

### Stato, cookie e sessioni

Poiché HTTP è senza stato, le applicazioni ricordano l'utente con i **cookie**: il server invia l'intestazione `Set-Cookie: sessione=8f3a9c; Secure; HttpOnly; SameSite=Lax` e il browser la rimanda nelle richieste successive allo stesso sito. Il valore è spesso un identificativo di **sessione** casuale, con cui il server ritrova i dati dell'utente. Chi ruba quel valore ruba la sessione: per questo gli attributi contano:

- **Secure**: il cookie viaggia solo su HTTPS;
- **HttpOnly**: non è leggibile da JavaScript, quindi un attacco XSS non può sottrarlo direttamente;
- **SameSite**: limita l'invio del cookie nelle richieste provenienti da altri siti, la principale difesa contro il CSRF.

### Le versioni di HTTP

- **HTTP/1.1** (1997): connessioni persistenti, ma una richiesta alla volta per connessione; i browser aprono fino a sei connessioni per sito.
- **HTTP/2** (2015): formato binario, **multiplexing** di molte richieste su una sola connessione TCP, compressione delle intestazioni. Resta il blocco di tutti i flussi quando TCP perde un pacchetto.
- **HTTP/3** (2022): HTTP/2 riprogettato sopra QUIC, senza il blocco di TCP.

La semantica (metodi, codici, intestazioni) è la stessa in tutte le versioni: cambia solo il modo in cui i messaggi viaggiano. Su HTTP si basano anche le **API REST**, in cui le risorse sono identificate da URL e manipolate con i metodi HTTP, scambiando dati in JSON: `GET /api/studenti/42` restituisce lo studente 42, `DELETE /api/studenti/42` lo elimina.

## TLS

### Che cosa garantisce

**TLS** (*Transport Layer Security*), erede di SSL, protegge una connessione garantendo tre proprietà: **riservatezza** (i dati sono cifrati), **integrità** (ogni modifica viene rilevata) e **autenticazione** del server (e, a richiesta, del client), tramite certificati. HTTPS è semplicemente HTTP dentro TLS. Le versioni SSL 2.0, SSL 3.0, TLS 1.0 e TLS 1.1 sono deprecate e vanno disattivate; oggi si usano **TLS 1.2** e soprattutto **TLS 1.3** (RFC 8446, 2018).

### L'handshake di TLS 1.3

<figure>
<img src="fig/c08_tls.svg" alt="">
<figcaption>Figura – L'handshake di TLS 1.3. Già nel primo messaggio il client propone una chiave Diffie–Hellman; dopo la risposta del server tutto è cifrato, e i dati dell'applicazione partono dopo un solo RTT.</figcaption>
</figure>

1. **ClientHello**: il client invia le suite crittografiche supportate, un numero casuale, la sua parte di uno scambio di chiavi **Diffie–Hellman su curva ellittica** e il nome del sito richiesto (**SNI**).
2. **ServerHello**: il server sceglie la suite e invia la sua parte dello scambio. Da qui entrambi calcolano le stesse chiavi di sessione, e il resto dell'handshake è cifrato.
3. Il server invia il proprio **certificato**, una firma che dimostra di possedere la chiave privata corrispondente (**CertificateVerify**) e un messaggio **Finished** che autentica tutto lo scambio.
4. Il client verifica il certificato e la firma, invia il proprio Finished, e i dati dell'applicazione possono partire.

Poiché le chiavi di sessione nascono da uno scambio Diffie–Hellman effimero, TLS 1.3 offre sempre la **forward secrecy**: anche chi ruba in futuro la chiave privata del server non può decifrare le conversazioni registrate in passato. TLS 1.3 ha inoltre eliminato tutti gli algoritmi deboli (RSA per lo scambio di chiavi, RC4, CBC, SHA-1, la compressione) che avevano permesso attacchi come BEAST, CRIME, POODLE e Logjam.

### Certificati e autorità

Un **certificato** X.509 lega una chiave pubblica a un nome (`www.esempio.it`) ed è firmato da un'**autorità di certificazione** (CA). Il browser lo accetta se riesce a costruire una **catena** di firme fino a una **CA radice** presente nel proprio archivio di fiducia, se il nome corrisponde al sito, se il certificato non è scaduto né revocato. **Let's Encrypt**, nata nel 2015, rilascia certificati gratuiti e automatici con il protocollo ACME, e ha reso HTTPS la norma: oggi la grande maggioranza delle pagine web viene caricata in HTTPS.

Il sistema delle CA è un punto delicato: qualsiasi CA fidata può emettere un certificato per qualsiasi dominio. Nel 2011 l'intrusione nella CA olandese DigiNotar produsse certificati falsi per Google, usati per intercettare utenti in Iran; DigiNotar fu rimossa dai browser e fallì. Da allora la **Certificate Transparency** obbliga le CA a registrare ogni certificato in log pubblici verificabili, così un titolare può accorgersi se qualcuno ne ha ottenuto uno per il suo dominio. La crittografia e la PKI sono l'argomento del capitolo 27.

## Posta elettronica

### Il percorso di un messaggio

La posta elettronica usa protocolli diversi per l'invio e per la lettura:

1. il client di posta invia il messaggio al server del proprio fornitore con **SMTP** (porta 587, con autenticazione e TLS);
2. il server del mittente cerca nel DNS il record **MX** del dominio di destinazione e consegna il messaggio a quel server, sempre con SMTP (porta 25);
3. il destinatario legge la posta con **IMAP** (porta 993), che lascia i messaggi sul server e sincronizza più dispositivi, o con il più vecchio **POP3**, che li scarica; oppure tramite un'interfaccia web.

### Il problema del mittente

SMTP, del 1982, non verifica il mittente: chiunque può inviare un messaggio con `From: direzione@banca.it`. È la base tecnica di **spam** e **phishing**. Tre meccanismi basati sul DNS permettono oggi di verificarlo:

- **SPF** (*Sender Policy Framework*): un record TXT elenca quali server possono inviare posta per il dominio (`v=spf1 include:_spf.google.com -all`);
- **DKIM** (*DomainKeys Identified Mail*): il server del mittente firma le intestazioni e il corpo del messaggio; la chiave pubblica è pubblicata nel DNS;
- **DMARC**: dice ai destinatari che cosa fare dei messaggi che falliscono SPF e DKIM (nessuna azione, quarantena, rifiuto) e dove inviare i rapporti, e richiede che il dominio verificato coincida con quello visibile nel campo `From`.

Dal 2024 Google e Yahoo richiedono SPF, DKIM e DMARC a chi invia grandi volumi di posta verso i loro utenti. Questi controlli bloccano la falsificazione esatta del dominio, non i domini simili (`banca-it.com`, `bamca.it`) né gli account legittimi compromessi: la formazione degli utenti resta indispensabile (capitolo 32).

## Altri protocolli applicativi

| Protocollo | Porta | Uso | Note di sicurezza |
|---|---|---|---|
| SSH | 22/TCP | terminale remoto, trasferimento file (SFTP, SCP), tunnel | preferire le chiavi alle password; disabilitare il login di root |
| FTP | 21/TCP | trasferimento file | credenziali e dati in chiaro: sostituire con SFTP o FTPS |
| Telnet | 23/TCP | terminale remoto | tutto in chiaro: da non usare mai |
| NTP | 123/UDP | sincronizzazione degli orologi | orari corretti sono essenziali per i log, i certificati e Kerberos |
| SNMP | 161/UDP | monitoraggio degli apparati | le versioni 1 e 2c usano una "community" in chiaro (spesso `public`): usare SNMPv3 |
| LDAP | 389/TCP | directory di utenti e gruppi | usare LDAPS o StartTLS; attenzione alle *bind* anonime |
| SMB | 445/TCP | condivisione di file Windows | mai esposto su Internet (WannaCry, 2017); disattivare SMBv1 |
| RDP | 3389/TCP | desktop remoto Windows | uno dei principali vettori di ransomware se esposto: solo via VPN, con MFA |

**SSH** merita un cenno particolare perché è lo strumento quotidiano di chi amministra sistemi. Oltre al terminale remoto, permette di creare **tunnel**: con `ssh -L 8080:server-interno:80 utente@bastione` il traffico verso la porta 8080 locale arriva, cifrato, a un server raggiungibile solo dal bastione. È comodo, ma è anche una tecnica usata dagli attaccanti per aggirare i firewall, e un buon monitoraggio deve tenerne conto.

!!! sicurezza "Collegamento con la sicurezza"
    Ogni servizio esposto è una porta d'ingresso. Motori di ricerca come Shodan e Censys scandiscono continuamente tutta Internet e indicizzano i servizi trovati: un RDP, un database o un'interfaccia di gestione esposti per errore vengono scoperti in poche ore, spesso prima che l'amministratore se ne accorga. La regola è esporre solo ciò che serve, aggiornare i servizi esposti con priorità massima, mettere dietro VPN le interfacce di gestione e verificare periodicamente dall'esterno che cosa si vede della propria rete.

## !Riepilogo

- Il livello di trasporto consegna i dati ai processi tramite le porte; una comunicazione è identificata dalla quintupla.
- UDP aggiunge a IP solo porte e checksum: è adatto a richieste brevi e al tempo reale, ma non verifica il mittente.
- TCP offre un flusso affidabile e ordinato: three-way handshake con numeri di sequenza casuali, conferme cumulative, RTO adattivo, ritrasmissione veloce, controllo di flusso con la finestra e controllo di congestione AIMD.
- QUIC porta il trasporto sopra UDP, integra TLS 1.3 ed elimina il blocco tra flussi; HTTP/3 si basa su di esso.
- Il DNS è un database gerarchico e distribuito con cache; senza DNSSEC le risposte possono essere falsificate; DoT e DoH ne cifrano le domande.
- HTTP è un protocollo richiesta-risposta senza stato; i cookie realizzano le sessioni e i loro attributi (Secure, HttpOnly, SameSite) ne determinano la sicurezza.
- TLS 1.3 garantisce riservatezza, integrità e autenticazione con un handshake di un solo RTT e forward secrecy; i certificati si basano su catene di fiducia verso le CA, sorvegliate dalla Certificate Transparency.
- SMTP non verifica il mittente: SPF, DKIM e DMARC lo rendono verificabile per il dominio esatto.
- Scansioni, SYN flood, avvelenamento del DNS e servizi esposti per errore sono i rischi tipici di questo livello.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Perché il DNS usa normalmente UDP? In quali casi usa TCP?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>2.</b> Un client sceglie il numero di sequenza iniziale 1000 e il server 5000. Scrivi numeri di sequenza e di conferma dei tre segmenti dell'handshake. Poi il client invia 200 byte: quale numero di sequenza usa e quale ACK riceve?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Con i valori dell'esempio sull'RTO (SRTT = 102,5 ms, RTTVAR = 42,5 ms) arriva una nuova misura di 80 ms. Calcola i nuovi SRTT, RTTVAR e RTO.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Una connessione ha finestra di ricezione di 64 KB e RTT di 50 ms. Qual è il throughput massimo? Quale finestra servirebbe per 1 Gbit/s?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Con TCP Reno, cwnd iniziale di 1 segmento e ssthresh = 8, scrivi i valori di cwnd nei primi sei RTT. Se al sesto RTT arrivano tre ACK duplicati, che cosa succede?</p>
<p class="esercizio"><span class="liv">◆</span> <b>6.</b> UDP o TCP? Per ciascuno spiega il motivo: trasferimento di un file; telefonata via Internet; interrogazione DNS; aggiornamento di posizione di un gioco online; pagina web.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Un'azienda cambia l'indirizzo IP del proprio sito, ma per ore alcuni utenti continuano a raggiungere il vecchio server. Perché? Come si poteva evitare?</p>
<p class="esercizio"><span class="liv">◆</span> <b>8.</b> Quale record DNS indica il server di posta di un dominio? Quale serve per far puntare <code>shop.esempio.it</code> a un servizio esterno? Quale permette di indicare quali CA possono emettere certificati?</p>
<p class="esercizio"><span class="liv">◆</span> <b>9.</b> Quale codice di stato HTTP ti aspetti se: chiedi una pagina inesistente; non hai effettuato l'accesso; hai effettuato l'accesso ma non hai i permessi; superi il limite di richieste; il server ha un errore interno?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Spiega a che cosa servono gli attributi <code>Secure</code>, <code>HttpOnly</code> e <code>SameSite</code> di un cookie di sessione e quale attacco attenua ciascuno.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Che cos'è la forward secrecy? Perché in TLS 1.2 con scambio di chiavi RSA non c'era, e in TLS 1.3 sì?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Un messaggio con <code>From: segreteria@scuola.it</code> arriva da un server non elencato nel record SPF di <code>scuola.it</code>, che pubblica <code>v=DMARC1; p=reject</code>. Che cosa fa un server ricevente che applica DMARC? E se il messaggio arriva invece da <code>scuola-it.com</code>?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Come funziona un SYN flood e perché i SYN cookie lo rendono inefficace?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>14.</b> In una scansione SYN, come interpreti queste risposte a un SYN: SYN-ACK; RST; nessuna risposta; ICMP Destination Unreachable (porta irraggiungibile o amministrativamente vietata)?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>15.</b> Prima della correzione del 2008 un resolver usava solo un identificativo casuale di 16 bit. Quante risposte false deve inviare in media un attaccante per indovinarlo? E con anche la porta sorgente casuale (circa 16 bit in più)? Perché l'attacco di Kaminsky rendeva il primo caso pratico?</p>

## !Laboratorio di programmazione

### Un server TCP con i thread

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆</span> Realizza un server che restituisce in maiuscolo ciò che riceve, servendo ogni client in un thread, e un client che lo usa.</p>

```python
import socket, threading

HOST, PORTA = "127.0.0.1", 50007

def gestisci(conn: socket.socket, indirizzo) -> None:
    with conn:
        print(f"[server] connesso {indirizzo}")
        # recv restituisce b"" quando il client chiude; sendall invia tutto
        while dati := conn.recv(4096):
            conn.sendall(dati.upper())
    print(f"[server] chiuso {indirizzo}")

def server(pronto: threading.Event) -> None:
    with socket.create_server((HOST, PORTA)) as s:
        pronto.set()
        for _ in range(2):                       # serve due client e termina
            conn, indirizzo = s.accept()
            threading.Thread(target=gestisci, args=(conn, indirizzo)).start()

def client(messaggio: str) -> None:
    with socket.create_connection((HOST, PORTA), timeout=5) as c:
        c.sendall(messaggio.encode())
        # invia il FIN: "ho finito di scrivere"
        c.shutdown(socket.SHUT_WR)
        risposta = b""
        while parte := c.recv(4096):
            risposta += parte
        print(f"[client] {messaggio!r} → {risposta.decode()!r}")

pronto = threading.Event()
threading.Thread(target=server, args=(pronto,), daemon=True).start()
pronto.wait()
for m in ("ciao, server", "un secondo messaggio"):
    client(m)
```

Un dettaglio fondamentale: TCP è un **flusso di byte**, non di messaggi. Una `send` di 10 byte può arrivare come due `recv` da 5, e due `send` possono arrivare in una sola `recv`. Per questo il client legge in un ciclo fino alla chiusura, e i protocolli reali delimitano i messaggi con una lunghezza in testa o con un separatore (come la riga vuota di HTTP). Dimenticarlo è l'errore più comune nella programmazione di rete.

### Uno scanner di porte

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Scrivi uno scanner che provi in parallelo la connessione a un intervallo di porte.</p>

```python
import socket
from concurrent.futures import ThreadPoolExecutor

def prova(host: str, porta: int, timeout: float = 0.5):
    """Scansione 'connect': tenta l'apertura completa della connessione TCP."""
    with socket.socket(socket.AF_INET, socket.SOCK_STREAM) as s:
        s.settimeout(timeout)
        if s.connect_ex((host, porta)) == 0:     # 0 se la connessione riesce
            try:
                nome = socket.getservbyport(porta, "tcp")
            except OSError:
                nome = "?"
            return porta, nome
    return None

def scansiona(host: str, porte) -> list:
    with ThreadPoolExecutor(max_workers=100) as pool:
        return sorted(r for r in pool.map(lambda p: prova(host, p), porte) if r)

# eseguire SOLO verso i propri sistemi o con autorizzazione scritta
for porta, nome in scansiona("127.0.0.1", range(1, 10001)):
    print(f"porta {porta:5d} aperta  ({nome})")
```

Lancia in un altro terminale `python3 -m http.server 8080` e verifica che la porta 8080 compaia. A differenza della scansione SYN di `nmap`, che invia solo il primo segmento e non completa l'handshake, questa scansione apre connessioni complete: è più lenta e lascia tracce nei log dei servizi, ma non richiede privilegi di amministratore.

!!! attenzione "Attenzione"
    Scandire host altrui senza autorizzazione può configurare il reato di accesso abusivo o comunque violare i termini d'uso della rete, ed è spesso rilevato e segnalato. Esercitati solo su `127.0.0.1`, sulle tue macchine virtuali o su bersagli messi a disposizione apposta, come `scanme.nmap.org`.

### Un client HTTP in C

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆</span> Scrivi un client che risolva il nome con <code>getaddrinfo</code>, si connetta e invii una richiesta HTTP <code>HEAD</code>.</p>

```c
#include <netdb.h>
#include <stdio.h>
#include <string.h>
#include <sys/socket.h>
#include <unistd.h>

int main(int argc, char **argv) {
    const char *host = argc > 1 ? argv[1] : "127.0.0.1";
    const char *porta = argc > 2 ? argv[2] : "8080";

    /* getaddrinfo risolve il nome e funziona sia con IPv4 sia con IPv6 */
    struct addrinfo suggerimenti = {0}, *risultati, *r;
    suggerimenti.ai_family = AF_UNSPEC;
    suggerimenti.ai_socktype = SOCK_STREAM;
    int errore = getaddrinfo(host, porta, &suggerimenti, &risultati);
    if (errore) {
        fprintf(stderr, "getaddrinfo: %s\n", gai_strerror(errore));
        return 1;
    }

    int s = -1;
    /* prova gli indirizzi in ordine */
    for (r = risultati; r; r = r->ai_next) {
        s = socket(r->ai_family, r->ai_socktype, r->ai_protocol);
        if (s < 0) continue;
        /* three-way handshake */
        if (connect(s, r->ai_addr, r->ai_addrlen) == 0) break;
        close(s);
        s = -1;
    }
    freeaddrinfo(risultati);
    if (s < 0) { perror("connect"); return 1; }

    char richiesta[256];
    int n = snprintf(richiesta, sizeof richiesta,
                     "HEAD / HTTP/1.1\r\nHost: %s\r\n"
                     "Connection: close\r\n\r\n", host);
    if (send(s, richiesta, (size_t)n, 0) != n) { perror("send"); close(s); return 1; }

    char buf[4096];
    ssize_t letti;
    /* fino alla chiusura (FIN) */
    while ((letti = recv(s, buf, sizeof buf - 1, 0)) > 0) {
        buf[letti] = '\0';
        fputs(buf, stdout);
    }
    close(s);
    return 0;
}
```

Prova `./http_get 127.0.0.1 8080` con il server di Python avviato, poi `./http_get example.com 80`. Nota le righe terminate da `\r\n` e la riga vuota finale che chiude le intestazioni: il server non risponde finché non la riceve. Per HTTPS servirebbe una libreria TLS come OpenSSL: la crittografia non si scrive a mano.

### Un client HTTP in Java

<p class="esercizio"><span class="lang">Java</span><span class="liv">◆</span> Usa <code>java.net.http.HttpClient</code> con i timeout e stampa versione, stato e intestazioni della risposta.</p>

```java
import java.net.URI;
import java.net.http.HttpClient;
import java.net.http.HttpRequest;
import java.net.http.HttpResponse;
import java.time.Duration;

public class Cliente {
    public static void main(String[] args) throws Exception {
        String url = args.length > 0 ? args[0] : "http://127.0.0.1:8080/";
        HttpClient client = HttpClient.newBuilder()
                // mai attendere all'infinito
                .connectTimeout(Duration.ofSeconds(5))
                .followRedirects(HttpClient.Redirect.NORMAL)
                .build();
        HttpRequest richiesta = HttpRequest.newBuilder(URI.create(url))
                .timeout(Duration.ofSeconds(10))
                .header("User-Agent", "Manuale-Esempio/1.0")
                .GET()
                .build();
        HttpResponse<String> risposta =
                client.send(richiesta, HttpResponse.BodyHandlers.ofString());
        System.out.println("versione: " + risposta.version());
        System.out.println("stato:    " + risposta.statusCode());
        risposta.headers().map().forEach((nome, valori) ->
                System.out.println("  " + nome + ": " + valori));
        String corpo = risposta.body();
        System.out.println("corpo:    " + corpo.length() + " caratteri");
    }
}
```

Con `https://www.google.com/` il client negozia automaticamente TLS e HTTP/2 e lo indica nel campo versione. I timeout espliciti sono una buona pratica di sicurezza e di robustezza: un client senza timeout può restare bloccato per sempre su un server che non risponde.

### Un'API REST con Node.js

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆◆</span> Realizza una piccola API con il modulo <code>http</code> di Node, con intestazioni di sicurezza e codici di stato corretti, e provala con <code>fetch</code>.</p>

```javascript
import http from "node:http";

const studenti = new Map([
  [1, { id: 1, nome: "Anna" }],
  [2, { id: 2, nome: "Marco" }],
]);

const server = http.createServer((req, res) => {
  // intestazioni di sicurezza applicate a ogni risposta
  res.setHeader("X-Content-Type-Options", "nosniff");
  res.setHeader("Content-Security-Policy", "default-src 'none'");
  res.setHeader("Cache-Control", "no-store");

  const url = new URL(req.url, "http://localhost");
  const m = url.pathname.match(/^\/api\/studenti\/(\d+)$/);
  const json = (stato, dati) => {
    res.writeHead(stato, { "Content-Type": "application/json; charset=utf-8" });
    res.end(JSON.stringify(dati));
  };
  if (req.method === "GET" && url.pathname === "/api/studenti")
    return json(200, [...studenti.values()]);
  if (m && req.method === "GET") {
    const s = studenti.get(Number(m[1]));
    return s ? json(200, s) : json(404, { errore: "studente non trovato" });
  }
  if (m && req.method === "DELETE")
    return json(405, { errore: "metodo non consentito" });
  json(404, { errore: "risorsa inesistente" });
});

server.listen(8081, "127.0.0.1", async () => {
  const prove = [["GET", "/api/studenti"], ["GET", "/api/studenti/2"],
                 ["GET", "/api/studenti/9"], ["DELETE", "/api/studenti/1"]];
  for (const [metodo, percorso] of prove) {
    const r = await fetch(`http://127.0.0.1:8081${percorso}`, { method: metodo });
    console.log(metodo, percorso, r.status, await r.text());
  }
  server.close();
});
```

Salva il file con estensione `.mjs` (per poter usare `import`) e avvialo con Node 18 o successivo, che include `fetch`. L'espressione regolare ancorata (`^…$`) e la conversione con `Number` accettano solo identificativi numerici: ogni altro percorso riceve un 404. Validare in modo stretto l'input fin dall'inizio è la prima difesa di un'API.

### Il formato dei messaggi DNS

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆◆</span> Costruisci una domanda DNS in formato binario e analizza una risposta, compresi i puntatori di compressione dei nomi.</p>

```python
import secrets, struct

def domanda(nome: str, tipo: int = 1) -> bytes:
    """Query DNS (RFC 1035) per il tipo indicato (1 = A, 28 = AAAA)."""
    ident = secrets.randbelow(0x10000)                  # identificativo imprevedibile
    intestazione = struct.pack("!HHHHHH", ident, 0x0100, 1, 0, 0, 0)   # RD = 1
    etichette = b"".join(bytes([len(p)]) + p.encode() for p in nome.split("."))
    # classe IN
    return intestazione + etichette + b"\x00" + struct.pack("!HH", tipo, 1)

def leggi_nome(msg: bytes, pos: int):
    """Legge un nome seguendo i puntatori di compressione (due bit alti a 1)."""
    parti, ritorno = [], None
    while True:
        lung = msg[pos]
        if lung == 0:
            pos += 1
            break
        # puntatore a un nome precedente
        if lung & 0xC0 == 0xC0:
            if ritorno is None:
                ritorno = pos + 2
            pos = struct.unpack("!H", msg[pos:pos + 2])[0] & 0x3FFF
            continue
        parti.append(msg[pos + 1:pos + 1 + lung].decode())
        pos += 1 + lung
    return ".".join(parti), (ritorno if ritorno is not None else pos)

def analizza(msg: bytes):
    ident, flag, nq, nr, _, _ = struct.unpack("!HHHHHH", msg[:12])
    pos = 12
    for _ in range(nq):                                 # salta le domande
        _, pos = leggi_nome(msg, pos)
        pos += 4
    risposte = []
    for _ in range(nr):
        nome, pos = leggi_nome(msg, pos)
        tipo, classe, ttl, lung = struct.unpack("!HHIH", msg[pos:pos + 10])
        dati = msg[pos + 10:pos + 10 + lung]
        pos += 10 + lung
        valore = ".".join(map(str, dati)) if tipo == 1 else dati.hex()
        risposte.append((nome, tipo, ttl, valore))
    # codice di risposta (0 = nessun errore)
    return ident, flag & 0xF, risposte

q = domanda("www.esempio.it")
print("query:", q.hex(" "))
# risposta di esempio: la stessa domanda più un record A
# il cui nome è un puntatore (0xC00C) a quello della domanda
risposta = (q[:2] + struct.pack("!HHHHH", 0x8180, 1, 1, 0, 0) + q[12:]
            + struct.pack("!HHHIH", 0xC00C, 1, 1, 3600, 4) + bytes([203, 0, 113, 10]))
# (id, 0, [('www.esempio.it', 1, 3600, '203.0.113.10')])
print(analizza(risposta))
```

Su un computer connesso puoi inviare la domanda a un resolver reale con un socket UDP (`sock.sendto(q, ("1.1.1.1", 53))` e `sock.recvfrom(512)`). L'identificativo viene da `secrets` e non da `random`, perché un identificativo prevedibile renderebbe banale l'avvelenamento della cache. Come esercizio di sicurezza, nota che un nome con puntatori che rimandano a se stessi farebbe ciclare `leggi_nome` all'infinito: aggiungi un limite al numero di salti, come fanno i parser robusti.

### I protocolli dalla riga di comando

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆</span> Gli strumenti per osservare connessioni, DNS, HTTP e TLS.</p>

```bash
ss -tulpn                                    # porte in ascolto e processi (TCP e UDP)
ss -tn state established                     # connessioni TCP attive
dig +short www.polimi.it A                   # risoluzione di un nome
dig +trace www.polimi.it                     # risoluzione iterativa dalla radice
dig MX gmail.com +short; dig TXT _dmarc.gmail.com +short
curl -sI https://www.polimi.it               # solo le intestazioni della risposta
curl -v --http2 https://www.polimi.it -o /dev/null 2>&1 | grep -E '^[<>*]' | head -30
# certificato del server: soggetto, emittente e validità
openssl s_client -connect www.polimi.it:443 -servername www.polimi.it \
    </dev/null 2>/dev/null | openssl x509 -noout -subject -issuer -dates
nc -zv 127.0.0.1 22 80 443                   # porte aperte (netcat)
```

<p class="esercizio"><span class="lang">PowerShell</span><span class="liv">◆</span> Le stesse verifiche su Windows.</p>

```powershell
Get-NetTCPConnection -State Listen | Sort-Object LocalPort |
    Select-Object LocalAddress, LocalPort, OwningProcess
Resolve-DnsName www.polimi.it -Type A
Resolve-DnsName gmail.com -Type MX
Invoke-WebRequest https://www.polimi.it -Method Head |
    Select-Object StatusCode, Headers
Test-NetConnection www.polimi.it -Port 443
```

## !Progetto del capitolo

!!! progetto "Progetto: un server web da zero"
    **Obiettivo.** Scrivere in Python, usando solo i socket della libreria standard, un piccolo server HTTP/1.1, per capire davvero il protocollo e i problemi di sicurezza di chi deve interpretare input dalla rete.

    **Specifica minima.**

    1. Ascolto su una porta configurabile; ogni connessione servita in un thread (o con `asyncio`).
    2. Lettura della richiesta fino alla riga vuota, con un **limite** alla dimensione delle intestazioni (per esempio 8 KB) e un timeout di lettura: oltre il limite si risponde 431 o si chiude.
    3. Supporto di `GET` e `HEAD` per servire file statici da una cartella, con il tipo MIME corretto, `Content-Length` e codici 200, 400, 404, 405.
    4. **Protezione dal path traversal**: richieste come `GET /../../etc/passwd` o con caratteri codificati (`%2e%2e%2f`) non devono mai uscire dalla cartella pubblica; verificare il percorso risolto con `Path.resolve()`.
    5. Intestazioni di sicurezza in ogni risposta e registro degli accessi nel formato dei server web (indirizzo, data, richiesta, stato, byte).
    6. Una suite di test automatici che invii richieste corrette, malformate e malevole.

    **Estensioni.** Connessioni persistenti (keep-alive); un endpoint `POST` che riceva JSON con limite di dimensione; HTTPS con il modulo `ssl` e un certificato autofirmato; un limite di richieste per indirizzo (risposta 429).

    **Collegamento con la sicurezza.** Confrontare il proprio server con uno strumento di analisi come `nikto` (in laboratorio) e spiegare perché in produzione si usano server collaudati come nginx, mettendo eventualmente il proprio codice dietro di essi.

    **Valutazione suggerita.** Correttezza del protocollo (30%), sicurezza e test (35%), qualità del codice (15%), relazione (20%).

## !Soluzioni degli esercizi di teoria

1. Perché le domande e le risposte sono brevi e una connessione TCP aggiungerebbe almeno un RTT; il client ritenta se non riceve risposta. Usa TCP per le risposte troppo grandi per un datagramma (il server indica che la risposta è troncata), per i trasferimenti di zona tra server e per DoT.
2. SYN: seq 1000. SYN-ACK: seq 5000, ack 1001. ACK: seq 1001, ack 5001. I 200 byte partono con seq 1001 e il server conferma con ack 1201.
3. RTTVAR = 0,75 · 42,5 + 0,25 · |102,5 − 80| ≈ 37,5 ms; SRTT = 0,875 · 102,5 + 0,125 · 80 ≈ 99,7 ms; RTO ≈ 99,7 + 4 · 37,5 ≈ 249,7 ms (poi portato al minimo previsto dal sistema).
4. 65.535 × 8 / 0,05 ≈ 10,5 Mbit/s. Per 1 Gbit/s serve una finestra di 10<sup>9</sup> × 0,05 / 8 = 6,25 MB, possibile solo con il window scaling.
5. 1, 2, 4, 8 (raggiunta la soglia), 9, 10. Con tre ACK duplicati al sesto RTT: ssthresh = 5, cwnd = 5, e si prosegue con la crescita lineare (fast retransmit e fast recovery).
6. File: TCP (servono tutti i byte, in ordine). Telefonata: UDP (un pacchetto in ritardo è inutile). DNS: UDP (richiesta breve). Posizione in un gioco: UDP (conta solo l'ultimo aggiornamento). Pagina web: TCP o QUIC, che realizza l'affidabilità sopra UDP.
7. I resolver e i client hanno in cache il vecchio record fino alla scadenza del TTL. Si evita abbassando il TTL (per esempio a 300 secondi) qualche giorno prima del cambio, mantenendo attivo il vecchio server per un periodo di transizione e rialzando il TTL dopo.
8. MX; un CNAME (non ammesso però sull'apice del dominio, `esempio.it` stesso); CAA.
9. 404; 401; 403; 429; 500.
10. `Secure`: il cookie non viaggia mai in chiaro su HTTP, contro l'intercettazione. `HttpOnly`: JavaScript non può leggerlo, così un XSS non può rubarlo direttamente. `SameSite`: il browser non lo invia nelle richieste provenienti da altri siti, contro il CSRF.
11. È la proprietà per cui il furto futuro della chiave a lungo termine del server non permette di decifrare le comunicazioni passate. Con lo scambio RSA il client cifrava il segreto con la chiave pubblica del server: chi aveva registrato il traffico e otteneva poi la chiave privata poteva decifrare tutto. In TLS 1.3 le chiavi nascono da un Diffie–Hellman effimero, i cui valori vengono distrutti a fine sessione.
12. Il messaggio fallisce SPF e, in assenza di una firma DKIM valida del dominio, fallisce DMARC: con `p=reject` il server lo rifiuta. Un messaggio da `scuola-it.com` è un dominio diverso, con propri record (magari corretti): DMARC non lo blocca, e solo filtri antiphishing e attenzione dell'utente possono riconoscerlo.
13. L'attaccante invia moltissimi SYN, spesso con indirizzi falsificati, e non completa mai l'handshake; il server alloca risorse per ogni connessione semiaperta fino a esaurire la coda e non accetta più client legittimi. Con i SYN cookie il server non memorizza nulla: codifica le informazioni essenziali nel proprio numero di sequenza iniziale, firmato con un segreto, e ricostruisce la connessione solo quando riceve un ACK valido.
14. SYN-ACK: porta aperta (lo scanner invia poi un RST). RST: porta chiusa, host raggiungibile. Nessuna risposta: porta filtrata da un firewall che scarta silenziosamente (o pacchetto perso). ICMP unreachable: filtrata da un apparato che rifiuta esplicitamente.
15. In media 2<sup>16</sup> / 2 = 32.768 tentativi per ogni finestra utile; con 32 bit circa 2 miliardi. Prima di Kaminsky ogni tentativo fallito lasciava in cache la risposta vera per tutto il TTL, quindi si poteva riprovare solo dopo ore; chiedendo ogni volta un sottodominio nuovo e inesistente (`a1.banca.it`, `a2.banca.it`…), con una risposta falsa che includeva anche il server autorevole dell'intero dominio, l'attaccante poteva ripetere il tentativo senza attese e riuscire in pochi secondi.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 20 ore: trasporto e UDP (2 ore), TCP (6 ore), DNS (3 ore), HTTP (3 ore), TLS (3 ore), posta e altri protocolli (2 ore), sicurezza (1 ora più il progetto).
    - **Wireshark, ancora**: catturare l'apertura di una pagina web e far individuare agli studenti la domanda DNS, l'handshake TCP, il ClientHello di TLS con il nome nel campo SNI e la chiusura della connessione rende visibile tutto il capitolo. Con la variabile `SSLKEYLOGFILE` impostata nel browser, Wireshark può perfino decifrare il traffico TLS della propria macchina.
    - **Programmare con i socket**: il server di eco è il primo programma di rete che ogni studente dovrebbe scrivere. Fare comunicare tra loro i computer della classe, ognuno con il proprio server, è un momento sempre coinvolgente.
    - **Telnet e HTTP a mano**: collegarsi con `nc` alla porta 80 di un server di prova e scrivere una richiesta HTTP a mano mostra che i protocolli sono testo con regole precise.
    - **Errori comuni**: pensare che `send` e `recv` lavorino per messaggi; confondere controllo di flusso e di congestione; credere che HTTPS protegga anche il nome del sito visitato (SNI e DNS lo rivelano, salvo ECH e DoH); pensare che il lucchetto nel browser garantisca che il sito sia affidabile e non solo che la connessione sia cifrata.
    - **Verifica**: esercizi 2–5, 8, 9 e 15 per lo scritto; 1, 6, 7, 10–14 per l'orale.

## !Letture consigliate

- J. F. Kurose, K. W. Ross, *Computer Networking: A Top-Down Approach*, 8ª edizione, Pearson: capitoli sul livello applicativo e di trasporto.
- W. R. Stevens, B. Fenner, A. M. Rudoff, *UNIX Network Programming, Volume 1: The Sockets Networking API*, 3ª edizione, Addison-Wesley. Il riferimento per la programmazione dei socket.
- I. Grigorik, *High Performance Browser Networking*, O'Reilly, disponibile gratuitamente online. TCP, TLS, HTTP/2 e il web moderno dal punto di vista delle prestazioni.
- I. Ristić, *Bulletproof TLS and PKI*, 2ª edizione, Feisty Duck. Tutto ciò che serve per configurare e capire TLS in pratica.
- C. Liu, P. Albitz, *DNS and BIND*, 5ª edizione, O'Reilly. Il classico sul DNS.
- Gli RFC 9293 (TCP), 9000 (QUIC), 9110 (semantica di HTTP), 8446 (TLS 1.3), 1034 e 1035 (DNS), 7208 (SPF), 6376 (DKIM), 7489 (DMARC).

