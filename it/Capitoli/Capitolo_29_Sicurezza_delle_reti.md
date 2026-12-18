<p class="lead">I capitoli sulle reti hanno già incontrato molti attacchi: l'ARP spoofing e il salto tra VLAN al livello 2, lo spoofing degli indirizzi IP e l'amplificazione al livello 3, il SYN flood e l'avvelenamento del DNS ai livelli superiori, la debolezza delle reti wireless. Questo capitolo cambia prospettiva: non più il singolo protocollo, ma la rete di un'organizzazione nel suo insieme, e il modo di difenderla. Come si divide una rete in zone con livelli di fiducia diversi, come funzionano e come si configurano i firewall, come si osserva il traffico per scoprire gli attaccanti che hanno già superato le difese, come si resiste agli attacchi alla disponibilità e come si concede l'accesso remoto senza aprire la rete intera. Il capitolo segue un'idea che attraversa tutta questa parte del libro: la rete non è più un perimetro da sigillare, ma un ambiente da segmentare, sorvegliare e rendere difficile da attraversare.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - progettare una rete divisa in zone, con DMZ, segmentazione e controllo del traffico in uscita;
    - spiegare il funzionamento dei firewall senza stato, con stato e di nuova generazione, e scrivere regole con nftables;
    - descrivere IDS e IPS, la differenza tra firme e anomalie e il paradosso del tasso di base;
    - analizzare flussi, catture e registri DNS per trovare scansioni, beaconing e tunnel;
    - usare honeypot e honeytoken come strumenti di rilevazione;
    - classificare gli attacchi DDoS e le relative mitigazioni;
    - confrontare VPN, ZTNA e SASE per l'accesso remoto.

## L'architettura di una rete sicura

### Zone e confini

Il primo principio della sicurezza di rete è che non tutti i sistemi meritano la stessa fiducia, e non devono poter comunicare liberamente tra loro. Una rete ben progettata è divisa in **zone**, ciascuna con sistemi dallo stesso livello di rischio e di sensibilità, e ogni passaggio di traffico tra zone attraversa un punto di controllo in cui una politica stabilisce che cosa è permesso. La norma IEC 62443 sui sistemi industriali (capitolo 37) chiama questi passaggi **condotti** (*conduits*): il traffico tra zone passa solo attraverso di essi.

<figure>
<img src="fig/c29_zone.svg" alt="">
<figcaption>Figura – Una rete divisa in zone: Internet, la DMZ con i servizi pubblici, i server interni, i client e la zona di gestione. Il firewall applica a ogni passaggio tra zone una politica che nega tutto ciò che non è esplicitamente permesso.</figcaption>
</figure>

La zona più nota è la **DMZ** (dal termine militare *demilitarized zone*), che ospita i servizi raggiungibili da Internet: il sito web, il server di posta in ingresso, il DNS autorevole, il punto di accesso della VPN. L'idea è che questi sistemi, esposti a chiunque, siano i più probabili da compromettere; per questo stanno in una zona separata, da cui non si può raggiungere la rete interna se non per i pochi servizi indispensabili, e in cui un attaccante che ne prenda il controllo resta confinato. Le altre zone tipiche separano i server interni, le postazioni degli utenti (spesso divise per reparto), la **rete di gestione** da cui si amministrano gli apparati, le reti degli ospiti, i dispositivi IoT e le reti industriali. Il laboratorio del capitolo costruisce una rete con Internet, una DMZ e una LAN e ne verifica la politica con una matrice di prove.

### Segmentazione e microsegmentazione

La segmentazione serve soprattutto contro il **movimento laterale**. Quasi ogni attacco grave inizia da un singolo punto, una postazione infettata da un phishing o un server esposto con una vulnerabilità, e prosegue spostandosi verso i sistemi di valore: il controller di dominio, i database, i backup. In una rete piatta, in cui ogni computer può parlare con ogni altro, un ransomware raggiunge in pochi minuti tutti i server; in una rete segmentata deve superare una barriera a ogni passaggio, e ogni barriera è un'occasione per bloccarlo o rilevarlo.

La segmentazione classica si realizza con le VLAN (capitolo 6) e con i filtri tra di esse, applicati da un firewall o dalle liste di controllo degli accessi dei router. Ha però un limite: dentro un segmento il traffico **est-ovest**, tra sistemi della stessa zona, non è controllato. La **microsegmentazione** porta il controllo fino al singolo sistema o al singolo carico di lavoro, con i firewall degli host, con le regole delle piattaforme di virtualizzazione e dei container, o con agenti che applicano politiche basate sull'identità dei servizi invece che sugli indirizzi IP. È la traduzione nella rete del modello zero trust (capitolo 26). Nelle reti degli utenti una misura semplice ed efficace è l'**isolamento dei client**: due postazioni non hanno quasi mai motivo di comunicare direttamente, e impedirlo blocca una grande parte delle tecniche di propagazione.

### Il traffico in uscita

Per molto tempo i firewall hanno controllato con attenzione il traffico in ingresso e lasciato passare quasi tutto quello in uscita. È un errore: il traffico in uscita è quello con cui un malware riceve i comandi dal suo server di **comando e controllo** (C2), scarica gli strumenti per proseguire l'attacco ed esfiltra i dati rubati. Il **filtraggio in uscita** (*egress filtering*) applica anche qui il minimo privilegio. I server, in particolare, non hanno quasi mai bisogno di aprire connessioni verso Internet, se non verso fonti di aggiornamento note: un server web che si collega a un indirizzo sconosciuto è un segnale d'allarme fortissimo. Le postazioni escono attraverso un **proxy web**, che può filtrare le categorie di siti, applicare l'analisi antimalware e registrare chi ha visitato che cosa. I protocolli che non dovrebbero mai lasciare la rete, come SMB, RDP, LDAP e il DNS verso server diversi da quelli aziendali, si bloccano in uscita.

Il **DNS protettivo** completa il quadro: i resolver interni rifiutano di risolvere i domini noti come malevoli o appena registrati, restituendo l'indirizzo di una pagina di avviso o di un **sinkhole**, un server che registra chi ha tentato di collegarsi. Poiché quasi ogni malware deve risolvere un nome prima di collegarsi, è uno dei controlli con il miglior rapporto tra costo ed efficacia; in Italia il CSIRT dell'Agenzia per la Cybersicurezza Nazionale pubblica e condivide indicatori di compromissione, tra cui domini malevoli, che si possono usare anche in questo modo.

## I firewall

### Filtri senza stato e con stato

Un **firewall** applica una politica al traffico che lo attraversa. I primi firewall, alla fine degli anni Ottanta, erano **filtri di pacchetto senza stato**: esaminavano ogni pacchetto da solo, in base a indirizzi, protocollo e porte, come le liste di controllo degli accessi dei router (capitolo 7). Il loro limite è evidente con TCP: per permettere a un client interno di navigare bisogna lasciar entrare le risposte del server, ma un filtro senza stato non distingue una risposta da una connessione nuova con le stesse porte, e finisce per aprire troppo.

I **firewall con stato** (*stateful*), diffusi dalla metà degli anni Novanta, mantengono una **tabella delle connessioni** (*connection tracking*): quando un client interno apre una connessione permessa, il firewall la registra, e accetta i pacchetti in ingresso solo se appartengono a una connessione registrata e sono coerenti con il suo stato. Il traffico in ingresso non richiesto viene scartato, anche se usa le stesse porte. Lo stesso meccanismo si applica a UDP e ICMP, per i quali lo "stato" è una finestra di tempo in cui si attende una risposta. I firewall con stato sono oggi la norma: il firewall `nftables` di Linux, quelli di Windows e macOS, i router domestici e gli apparati professionali lavorano tutti così. La tabella delle connessioni ha però una dimensione finita, ed è un bersaglio degli attacchi di esaurimento come il SYN flood (capitolo 8).

<figure>
<img src="fig/c29_stato.svg" alt="">
<figcaption>Figura – Un firewall con stato: la connessione aperta dal client viene registrata nella tabella, e la risposta del server è accettata perché vi corrisponde. Un pacchetto in ingresso che non corrisponde a nessuna connessione viene scartato.</figcaption>
</figure>

### Firewall di nuova generazione e proxy

I firewall di rete moderni, detti **di nuova generazione** (NGFW), aggiungono al filtraggio con stato altre funzioni: il **riconoscimento delle applicazioni** indipendentemente dalla porta (una regola può permettere Microsoft Teams e bloccare BitTorrent anche se entrambi usano la porta 443), il **riconoscimento degli utenti** tramite l'integrazione con la directory, un sistema di prevenzione delle intrusioni integrato, il filtraggio degli URL per categoria e l'analisi dei file in un ambiente isolato (*sandbox*). Un **proxy applicativo**, invece, non si limita a inoltrare i pacchetti: termina la connessione del client e ne apre una nuova verso il server, e può così esaminare e modificare il contenuto. I **firewall per applicazioni web** (WAF) sono proxy specializzati nella protezione dei siti dagli attacchi del capitolo 30.

Poiché quasi tutto il traffico è ormai cifrato con TLS, molte di queste funzioni richiedono l'**ispezione TLS**: il firewall si comporta da intermediario, decifra il traffico con un certificato emesso da una CA interna installata su tutte le postazioni, lo esamina e lo cifra di nuovo. È una scelta con costi reali: il firewall diventa un punto in cui tutto il traffico è in chiaro, e quindi un bersaglio di grande valore; alcune applicazioni che verificano i certificati in modo rigoroso smettono di funzionare; e l'ispezione di comunicazioni personali, come quelle bancarie o sanitarie, solleva questioni di privacy e di diritto del lavoro (capitolo 38). Molte organizzazioni la limitano a categorie di siti a rischio ed escludono quelle sensibili.

### Scrivere e mantenere le regole

Un firewall vale quanto le sue regole. Le buone pratiche sono poche e chiare:

- **politica predefinita di rifiuto**: si permette esplicitamente ciò che serve e si rifiuta tutto il resto, in entrambe le direzioni;
- **regole specifiche**: sorgente, destinazione, protocollo e porta indicati con precisione, senza intervalli o reti più ampi del necessario; una regola "da qualsiasi a qualsiasi" aggiunta "temporaneamente" per risolvere un problema è la vulnerabilità più comune;
- **ordine consapevole**: le regole si valutano in ordine, e una regola generale scritta prima di una specifica la rende inutile (*shadowing*);
- **documentazione**: ogni regola ha un responsabile, una motivazione e, se è temporanea, una scadenza;
- **registrazione** del traffico rifiutato e di quello permesso verso le zone sensibili, inviata al sistema centrale di analisi (capitolo 33);
- **revisione periodica**, per eliminare le regole non più usate, che si accumulano come i privilegi degli utenti.

In `nftables`, il firewall dei sistemi Linux, la politica della zona DMZ del laboratorio si scrive in poche righe leggibili: una catena con politica `drop`, una regola che accetta le connessioni già stabilite, e una regola per ciascun flusso permesso, con un commento che ne spiega il motivo.

```text
chain forward {
  type filter hook forward priority 0; policy drop;
  ct state established,related accept
  iifname "wan0" oifname "dmz0" ip daddr 10.0.1.10 tcp dport 80 accept \
    comment "Internet -> sito pubblico"
  iifname "lan0" oifname "dmz0" tcp dport { 22, 80 } accept
}
```

Infine, i firewall e gli altri apparati di confine sono essi stessi software, e vanno aggiornati con la massima urgenza. Negli ultimi anni le vulnerabilità dei dispositivi perimetrali (firewall, concentratori VPN, gateway di accesso remoto di quasi tutti i principali produttori) sono state tra le più sfruttate in assoluto, dalla criminalità come dai gruppi statali, e occupano una parte rilevante del catalogo KEV (capitolo 26). Un apparato esposto su Internet con un'interfaccia di amministrazione raggiungibile da chiunque è un invito: le interfacce di gestione vanno raggiunte solo dalla rete di gestione.

!!! esperienza "Dall'esperienza"
    Durante i mesi in banca abbiamo dovuto respingere un attacco che arrivava da una zona remota della Russia e cercava di forare il firewall. Dopo averlo fermato abbiamo provato a risalire all'origine, ma il traffico rimbalzava su cinque o sei sistemi intermedi sparsi per il mondo, e siamo riusciti solo a stabilire la zona di partenza. Attribuire un attacco con certezza è difficilissimo: il primo compito della difesa è fermarlo.

## Vedere ciò che accade

### IDS e IPS

Nessuna barriera è perfetta, e una rete ben difesa deve anche **vedere**: accorgersi di una scansione, di un exploit, di un malware che comunica con l'esterno. Un **sistema di rilevamento delle intrusioni di rete** (NIDS, o semplicemente IDS) analizza una copia del traffico, ricevuta da una porta di mirroring dello switch (SPAN) o da un dispositivo passivo inserito sul cavo (*tap*), e genera allarmi. Un **sistema di prevenzione delle intrusioni** (IPS) sta invece sul percorso del traffico, come un firewall, e può scartare i pacchetti malevoli; il prezzo è che un suo errore blocca anche il traffico legittimo, e un suo guasto può interrompere la rete.

<figure>
<img src="fig/c29_ids.svg" alt="">
<figcaption>Figura – IDS e IPS: l'IDS riceve una copia del traffico e genera allarmi senza poter intervenire; l'IPS è sul percorso e può bloccare, con il rischio di bloccare anche il traffico legittimo.</figcaption>
</figure>

I metodi di rilevazione sono due. Il rilevamento **basato sulle firme** confronta il traffico con un archivio di regole che descrivono attacchi noti: è preciso e spiega che cosa ha visto, ma non riconosce ciò che non conosce. Il rilevamento **basato sulle anomalie** costruisce un modello del traffico normale e segnala gli scostamenti: può scoprire attacchi nuovi, ma produce più falsi allarmi e spiega meno. Il primo IDS open source di grande diffusione, **Snort**, fu scritto da Martin Roesch nel 1998; oggi i più usati sono **Suricata**, sviluppato dalla Open Information Security Foundation, che usa un formato di regole compatibile e sfrutta più core, e **Zeek**, che invece di generare soprattutto allarmi produce registri dettagliati e strutturati di ogni connessione, domanda DNS, richiesta HTTP e certificato TLS osservati. Una regola di Suricata per riconoscere una richiesta tipica di un attacco di attraversamento dei percorsi si scrive così:

```text
alert http any any -> $HTTP_SERVERS any (msg:"Tentativo di path traversal";
    http.uri; content:"../"; content:"/etc/passwd"; distance:0;
    classtype:web-application-attack; sid:1000001; rev:1;)
```

Gli IDS di rete hanno due limiti crescenti. La **cifratura**: quando quasi tutto il traffico è TLS, il contenuto non è visibile, e restano i metadati, come gli indirizzi, i nomi dei server richiesti, le dimensioni e i tempi, e le impronte delle negoziazioni TLS (le firme JA3 e JA4, che riconoscono la libreria crittografica di un client anche senza decifrare nulla). L'**evasione**: frammentando i pacchetti, sovrapponendo segmenti TCP o codificando il contenuto in modi diversi, un attaccante può far vedere all'IDS qualcosa di diverso da ciò che riceve il server, un problema studiato fin dal 1998 da Ptacek e Newsham.

### Il paradosso del tasso di base

Un IDS che riconosce il 99% degli attacchi e sbaglia solo sull'uno per mille del traffico normale sembra eccellente. Ma in una rete con cinque milioni di connessioni al giorno, di cui cinquanta malevole, quell'uno per mille produce cinquemila falsi allarmi, e i cinquanta veri si perdono tra loro: meno di un allarme su cento è reale. È il **paradosso del tasso di base**, descritto per gli IDS da Stefan Axelsson nel 1999: quando gli eventi da trovare sono rarissimi, la precisione di un rilevatore dipende molto più dal suo tasso di falsi positivi che dalla sua sensibilità. È lo stesso fenomeno dei test medici di screening per malattie rare (capitolo 23).

<figure>
<img src="fig/c29_tassobase.svg" alt="">
<figcaption>Figura – I punteggi di anomalia di cinque milioni di eventi normali e di cinquanta malevoli, in scala logaritmica. Anche con una soglia alta, la coda degli eventi normali che la supera è più numerosa degli eventi malevoli.</figcaption>
</figure>

Le conseguenze pratiche sono importanti, e il laboratorio le misura. La soglia va scelta in base alla **capacità** di chi analizza gli allarmi, non alla sola sensibilità: un SOC che riceve diecimila allarmi al giorno non ne analizza nessuno, e smette di fidarsene (*alert fatigue*). La precisione cresce molto **combinando indizi indipendenti**: una connessione anomala verso un dominio registrato ieri, da un computer che ha appena eseguito un processo insolito, è molto più significativa di ciascun segnale da solo. È il lavoro di correlazione dei SIEM e delle piattaforme XDR descritte nel capitolo 33.

### Flussi, metadati e caccia alle minacce

Molto di ciò che serve per scoprire un attaccante non richiede il contenuto dei pacchetti. I **registri dei flussi** (NetFlow, IPFIX, o i `conn.log` di Zeek) registrano per ogni connessione sorgente, destinazione, porte, durata e quantità di dati; i registri DNS raccolgono ogni nome risolto. Conservati per mesi a un costo modesto, permettono di rispondere a domande come "quali computer hanno parlato con questo indirizzo nelle ultime tre settimane?" quando, dopo un incidente, si scopre un indicatore di compromissione. Le piattaforme di **rilevamento e risposta di rete** (NDR) li analizzano in modo continuo con modelli statistici e di apprendimento automatico.

Alcuni comportamenti tipici degli attaccanti emergono bene dai metadati. Un impianto malevolo deve contattare periodicamente il server di comando e controllo per ricevere istruzioni, e lo fa con una regolarità che la navigazione umana non ha: è il **beaconing**. Gli attaccanti aggiungono una variazione casuale agli intervalli (*jitter*) proprio per nasconderlo, ma una misura statistica come il coefficiente di variazione degli intervalli, combinata con la rarità della destinazione, lo fa emergere comunque. Il **tunneling DNS** produce domande con sottodomini lunghi, casuali e mai ripetuti verso un unico dominio. Una **scansione** produce connessioni verso centinaia di porte o di indirizzi, quasi tutte rifiutate. Il laboratorio trova tutti e tre i comportamenti in registri e catture simulati.

<figure>
<img src="fig/c29_beacon.svg" alt="">
<figcaption>Figura – Quattro ore di connessioni verso una singola destinazione: la navigazione di un utente è irregolare, a gruppi; l'impianto malevolo contatta il suo server ogni cinque minuti, con una piccola variazione casuale che non basta a nasconderne la regolarità.</figcaption>
</figure>

Questa attività proattiva si chiama **caccia alle minacce** (*threat hunting*): invece di attendere un allarme, l'analista formula un'ipotesi ("se un attaccante fosse nella nostra rete, che tracce lascerebbe?") e la verifica sui dati. È uno dei compiti più qualificati di un SOC, e richiede proprio la combinazione di conoscenza delle reti, della statistica e delle tecniche degli attaccanti che questo libro cerca di costruire.

### Esche e inganni

Un modo elegante di aggirare il paradosso del tasso di base è creare risorse che **nessun utente legittimo ha motivo di toccare**: qualsiasi interazione con esse è sospetta per definizione, e il tasso di falsi allarmi è quasi nullo. Un **honeypot** è un sistema esca, che simula un server vulnerabile o un servizio interessante; nelle reti interne si usano esche a bassa interazione, come un finto server di file o un finto pannello di amministrazione, che generano un allarme al primo collegamento. Un **honeytoken** è un dato esca: un account di dominio con un nome invitante che non viene mai usato, una chiave delle API falsa in un repository, un documento con un collegamento che segnala chi lo apre (i cosiddetti *canary token*), un record fittizio in un database che, se compare all'esterno, rivela la provenienza di una fuga di dati.

!!! storia "Il cuculo di Berkeley"
    Nel 1986 Clifford Stoll, astronomo diventato amministratore dei sistemi del Lawrence Berkeley Laboratory, notò una discrepanza di 75 centesimi nella contabilità del tempo di calcolo. Seguendo quel filo scoprì un intruso che usava i computer del laboratorio come trampolino per entrare in decine di sistemi militari statunitensi alla ricerca di documenti riservati. Per tenerlo collegato abbastanza a lungo da tracciarne la provenienza attraverso le reti telefoniche internazionali, Stoll inventò una delle prime esche della storia: un finto archivio di documenti su un inesistente progetto militare, "SDInet", abbastanza voluminoso da richiedere ore per essere scaricato. Lo stratagemma funzionò: l'intruso fu localizzato ad Hannover. Si trattava di Markus Hess, un giovane tedesco che vendeva le informazioni al KGB sovietico. Stoll raccontò la vicenda nel libro *The Cuckoo's Egg* (1989), ancora oggi una delle introduzioni più avvincenti alla sicurezza informatica, che anticipa molti concetti di questo capitolo: registri dettagliati, pazienza nell'analisi, cooperazione tra organizzazioni e inganno come strumento di difesa.

## La disponibilità sotto attacco

Un attacco di **negazione del servizio distribuita** (DDoS) cerca di rendere un servizio inutilizzabile sommergendolo di traffico proveniente da moltissime sorgenti, di solito una **botnet** di dispositivi compromessi. Gli attacchi si classificano in tre famiglie, che colpiscono risorse diverse e richiedono difese diverse:

- gli attacchi **volumetrici** saturano la banda del collegamento con un'enorme quantità di traffico, spesso ottenuta con l'amplificazione tramite servizi UDP mal configurati (capitolo 7); si misurano in bit al secondo;
- gli attacchi **di protocollo** esauriscono le risorse degli apparati, come le tabelle delle connessioni di firewall e bilanciatori, con SYN flood o frammenti; si misurano in pacchetti al secondo;
- gli attacchi **applicativi** inviano richieste in apparenza legittime, come pagine di ricerca costose o accessi al login, che esauriscono il server o il database; si misurano in richieste al secondo e sono i più difficili da distinguere dal traffico vero.

<figure>
<img src="fig/c29_ddos.svg" alt="">
<figcaption>Figura – La mitigazione di un attacco DDoS: una rete distribuita con indirizzi anycast assorbe il traffico in molti siti, scarta quello di attacco e inoltra al server solo il traffico legittimo. A destra, le tre famiglie di attacchi.</figcaption>
</figure>

La scala degli attacchi è cresciuta con la diffusione di dispositivi connessi insicuri. Nel 2016 la botnet **Mirai**, composta da centinaia di migliaia di telecamere e videoregistratori con le password predefinite, colpì il fornitore DNS Dyn e rese irraggiungibili per ore, negli Stati Uniti e in Europa, servizi come Twitter, Netflix e Spotify. Nel 2025 la botnet **Aisuru**, formata soprattutto da router domestici e televisori Android compromessi, ha prodotto attacchi oltre i 30 terabit al secondo, il record pubblicamente noto, durati in molti casi solo uno o due minuti. Un attacco si può anche noleggiare: i servizi di *booter* o *stresser* vendono attacchi da pochi euro, e sono periodicamente chiusi dalle forze dell'ordine internazionali.

Contro attacchi di questa scala nessuna organizzazione può difendersi da sola. La difesa si basa su **reti di mitigazione** dei fornitori specializzati e delle CDN, che con indirizzi **anycast** distribuiscono il traffico su decine di centri di calcolo nel mondo e lo filtrano prima che raggiunga la vittima (*scrubbing*). Localmente si usano i limiti di frequenza (capitolo 18), i SYN cookie (capitolo 8), la cache dei contenuti, la capacità di scalare automaticamente nel cloud e, in emergenza, l'instradamento verso il nulla del traffico diretto all'indirizzo attaccato (*blackhole*) concordato con il fornitore di rete. Soprattutto serve un **piano**: sapere in anticipo chi chiamare, come attivare la protezione, quali servizi sacrificare per salvare quelli essenziali.

## L'accesso remoto

### VPN e dispositivi di confine

La **VPN di accesso remoto** (capitolo 9) è stata per vent'anni la soluzione standard per il lavoro da casa: il computer dell'utente stabilisce un tunnel cifrato, con IPsec, TLS o WireGuard, verso un concentratore aziendale, e da quel momento si trova "dentro" la rete. Il modello ha due difetti. Il primo è che, superata l'autenticazione, l'utente, o l'attaccante che ne ha rubato le credenziali, raggiunge di norma una grande parte della rete, a meno di una segmentazione accurata. Il secondo è che il concentratore VPN è un dispositivo esposto a Internet, complesso e privilegiato: negli ultimi anni le sue vulnerabilità sono diventate uno dei vettori d'ingresso preferiti di gruppi criminali e statali. Un account VPN senza MFA, magari di un dipendente uscito anni prima, è un altro ingresso classico: fu così che nel 2021 un gruppo criminale entrò nella rete di Colonial Pipeline, il più grande oleodotto degli Stati Uniti, la cui chiusura precauzionale causò per giorni la carenza di carburante sulla costa orientale.

### ZTNA e SASE

L'**accesso alla rete zero trust** (ZTNA) rovescia il modello: l'utente non entra in una rete, ma ottiene accesso a singole applicazioni, attraverso un intermediario (*broker*) che verifica a ogni richiesta l'identità, con MFA resistente al phishing, lo stato del dispositivo e il contesto, e inoltra solo il traffico verso l'applicazione autorizzata. Le applicazioni non sono raggiungibili direttamente da Internet, ma solo attraverso connettori che aprono connessioni in uscita verso il broker, e la superficie d'attacco esposta si riduce di conseguenza.

<figure>
<img src="fig/c29_ztna.svg" alt="">
<figcaption>Figura – VPN tradizionale e accesso zero trust: con la VPN l'utente autenticato raggiunge l'intera rete interna; con lo ZTNA il broker autorizza ogni richiesta verso una singola applicazione, e il resto della rete resta invisibile.</figcaption>
</figure>

Il **SASE** (*Secure Access Service Edge*), termine introdotto da Gartner nel 2019, unisce lo ZTNA con le altre funzioni di sicurezza di rete, come proxy web, filtraggio DNS, firewall, controllo dei servizi cloud e prevenzione della perdita di dati, in un servizio cloud unico, attraverso cui passa il traffico degli utenti ovunque si trovino. Sono architetture che spostano il punto di controllo dalla rete fisica all'identità e al dispositivo, coerentemente con il resto di questa parte del libro; non eliminano però la necessità di segmentare le reti interne, di sorvegliarle e di proteggere i dispositivi che vi si collegano.

## !Riepilogo

- Una rete sicura è divisa in zone con livelli di fiducia diversi; ogni passaggio tra zone attraversa un punto di controllo con una politica di rifiuto per difetto. La DMZ confina i servizi esposti a Internet.
- La segmentazione e la microsegmentazione ostacolano il movimento laterale; il filtraggio in uscita, i proxy e il DNS protettivo ostacolano il comando e controllo e l'esfiltrazione.
- I firewall con stato registrano le connessioni e accettano in ingresso solo il traffico che vi corrisponde; i firewall di nuova generazione riconoscono applicazioni e utenti, e l'ispezione TLS ha costi di sicurezza e di privacy da valutare.
- Le regole vanno scritte specifiche, ordinate, documentate, registrate e riviste; i dispositivi di confine sono tra i bersagli più attaccati e vanno aggiornati con urgenza.
- IDS e IPS rilevano gli attacchi con firme o anomalie; Suricata e Zeek sono gli strumenti open source di riferimento. Cifratura ed evasione ne limitano la visibilità.
- Per il paradosso del tasso di base, con eventi malevoli rarissimi anche un rilevatore accurato produce soprattutto falsi allarmi: la soglia si sceglie in base alla capacità di analisi, e gli indizi indipendenti si combinano.
- Flussi, registri DNS e metadati permettono di scoprire scansioni, beaconing e tunnel DNS, e sono la base della caccia alle minacce; honeypot e honeytoken producono allarmi quasi senza falsi positivi.
- Gli attacchi DDoS sono volumetrici, di protocollo o applicativi; si mitigano con reti distribuite, anycast e filtraggio, limiti di frequenza e un piano preparato in anticipo.
- La VPN concede l'accesso alla rete, lo ZTNA a singole applicazioni dopo una verifica continua; il SASE unisce le funzioni di sicurezza di rete in un servizio cloud.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆◆</span> <b>1.</b> Progetta le zone della rete di una scuola con segreteria, aule informatiche, Wi-Fi per gli ospiti, telecamere, server del registro elettronico e sito web pubblico. Per ciascuna coppia di zone indica quale traffico permetteresti.</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Perché il server web pubblico va collocato in una DMZ e non nella rete interna? Che cosa può fare un attaccante che ne prende il controllo, nei due casi?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Un filtro senza stato deve permettere ai client interni di navigare sul web. Quali regole servono, e perché sono più permissive di quelle di un firewall con stato? Come si comporta un firewall con stato con un pacchetto TCP con il flag ACK che non appartiene a nessuna connessione?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Un firewall valuta le regole in ordine: (1) consenti da 10.0.2.0/24 a qualsiasi destinazione; (2) nega da 10.0.2.0/24 a 10.0.1.20 porta 3389; (3) consenti da qualsiasi a 10.0.1.10 porta 80; (4) consenti da qualsiasi a qualsiasi porta 22. Individua i problemi e riscrivi le regole.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Quale traffico in uscita permetteresti a un server web nella DMZ e a una postazione d'ufficio? Perché bloccare SMB e RDP verso Internet, e perché forzare l'uso dei resolver DNS aziendali?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Elenca vantaggi e svantaggi dell'ispezione TLS su un firewall. Quali categorie di siti escluderesti dall'ispezione, e perché?</p>
<p class="esercizio"><span class="liv">◆</span> <b>7.</b> Quali sono le differenze tra IDS e IPS? Che cosa succede se un IPS si guasta, e che cosa significano le modalità <em>fail-open</em> e <em>fail-closed</em>?</p>
<p class="esercizio"><span class="liv">◆</span> <b>8.</b> Confronta il rilevamento basato sulle firme e quello basato sulle anomalie: quale riconosce un attacco nuovo? Quale produce più falsi allarmi? Quale spiega meglio che cosa ha visto?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Una rete produce dieci milioni di eventi al giorno, di cui cento malevoli. Un rilevatore ne riconosce il 95% e segnala per errore lo 0,05% degli eventi normali. Quanti allarmi produce al giorno? Che frazione è reale?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Che cos'è il beaconing? Perché gli attaccanti aggiungono una variazione casuale agli intervalli, e perché nel laboratorio si considera anche quanti computer contattano la stessa destinazione?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Quali caratteristiche delle domande DNS rivelano un tunnel? Quali controlli di rete lo rendono più difficile da usare?</p>
<p class="esercizio"><span class="liv">◆</span> <b>12.</b> Proponi tre honeytoken per la rete di una scuola. Perché gli allarmi che generano hanno pochissimi falsi positivi?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Classifica questi attacchi e indica una mitigazione per ciascuno: 200 Gbit/s di risposte DNS amplificate; un milione di pacchetti SYN al secondo verso un bilanciatore; diecimila richieste al secondo alla pagina di ricerca di un negozio online.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> I docenti di una scuola devono accedere da casa al registro elettronico, ai file della segreteria e, per i tecnici, all'amministrazione dei server. Confronta una VPN tradizionale e una soluzione ZTNA per questi tre casi e proponi un'architettura.</p>

## !Laboratorio di programmazione

I laboratori richiedono un sistema Linux, o una macchina virtuale, con i privilegi di amministratore per il primo, e Python con le librerie `scapy` e `numpy` per gli altri (`pip install scapy numpy` in un ambiente virtuale).

### Un firewall tra tre reti

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆◆</span> Con i namespace di rete di Linux costruisci una piccola rete con Internet, una DMZ e una LAN, separate da un firewall nftables con politica di rifiuto per difetto; verifica la politica con una matrice di prove di connessione.</p>

Un **namespace di rete** è una copia isolata dello stack di rete del kernel, con interfacce, indirizzi, tabelle di instradamento e regole del firewall propri: per il sistema operativo è come una macchina separata, ed è la stessa tecnologia su cui si basano i container (capitolo 10). Le coppie di interfacce `veth` fanno da cavi virtuali tra i namespace. I servizi in ascolto sono simulati con il server HTTP di Python sulle porte 80, 22 e 445: per le prove interessa solo che la connessione si apra o no.

```bash
#!/usr/bin/env bash
# firewall.sh - Internet, DMZ e LAN separate da un firewall nftables.
# Da eseguire come root su Linux: usa i namespace di rete, che non toccano
# la configurazione del sistema e spariscono alla fine.
set -euo pipefail

pulisci() {
  for n in internet fw dmz lan; do ip netns del "$n" 2>/dev/null || true; done
}
pulisci
trap pulisci EXIT

# 1. quattro "macchine" (namespace) e tre cavi virtuali verso il firewall
for n in internet fw dmz lan; do ip netns add "$n"; ip -n "$n" link set lo up; done
collega() {   # $1 macchina, $2 interfaccia sul firewall, $3 rete (es. 10.0.1)
  ip link add eth0 netns "$1" type veth peer name "$2" netns fw
  ip -n "$1" addr add "$3.10/24" dev eth0
  ip -n fw addr add "$3.1/24" dev "$2"
  ip -n "$1" link set eth0 up
  ip -n fw link set "$2" up
  ip -n "$1" route add default via "$3.1"
}
collega internet wan0 203.0.113
collega dmz dmz0 10.0.1
collega lan lan0 10.0.2
ip netns exec fw sysctl -qw net.ipv4.ip_forward=1

# 2. servizi in ascolto: web e SSH nella DMZ, condivisione file nella LAN, un sito
#    "su Internet"
servizio() { ip netns exec "$1" python3 -m http.server "$2" --bind 0.0.0.0 \
               >/dev/null 2>&1 & }
servizio dmz 80; servizio dmz 22; servizio lan 445; servizio internet 80
sleep 1

# 3. le regole: tutto ciò che non è permesso è vietato
ip netns exec fw nft -f - <<'REGOLE'
table inet filtro {
  chain forward {
    type filter hook forward priority 0; policy drop;
    ct state established,related accept comment "risposte a connessioni permesse"
    ct state invalid drop
    iifname "wan0" oifname "dmz0" ip daddr 10.0.1.10 tcp dport 80 accept \
      comment "Internet -> sito pubblico"
    iifname "lan0" oifname "dmz0" tcp dport { 22, 80 } accept \
      comment "LAN -> amministrazione DMZ"
    iifname "lan0" oifname "wan0" tcp dport { 80, 443 } accept \
      comment "LAN -> web"
    counter comment "rifiutati"
  }
}
REGOLE

# 4. la matrice delle prove
prova() {   # $1 da, $2 indirizzo, $3 porta, $4 descrizione
  if ip netns exec "$1" timeout 1 bash -c "</dev/tcp/$2/$3" 2>/dev/null; then
    esito="permesso"; else esito="BLOCCATO"; fi
  printf '  %-8s -> %-12s %-4s %-9s %s\n' "$1" "$2" "$3" "$esito" "$4"
}
echo "== prove di connessione"
prova internet 10.0.1.10 80  "sito pubblico"
prova internet 10.0.1.10 22  "SSH della DMZ da Internet"
prova internet 10.0.2.10 445 "condivisione della LAN da Internet"
prova lan      10.0.1.10 22  "amministrazione dalla LAN"
prova lan      203.0.113.10 80 "navigazione dalla LAN"
prova dmz      10.0.2.10 445 "server web compromesso verso la LAN"
prova dmz      203.0.113.10 80 "server web che si collega fuori"

echo "== contatore dei pacchetti rifiutati dal firewall"
ip netns exec fw nft list ruleset | grep -E "counter" | sed 's/^[[:space:]]*/  /'
```

```text
== prove di connessione
  internet -> 10.0.1.10    80   permesso  sito pubblico
  internet -> 10.0.1.10    22   BLOCCATO  SSH della DMZ da Internet
  internet -> 10.0.2.10    445  BLOCCATO  condivisione della LAN da Internet
  lan      -> 10.0.1.10    22   permesso  amministrazione dalla LAN
  lan      -> 203.0.113.10 80   permesso  navigazione dalla LAN
  dmz      -> 10.0.2.10    445  BLOCCATO  server web compromesso verso la LAN
  dmz      -> 203.0.113.10 80   BLOCCATO  server web che si collega fuori
== contatore dei pacchetti rifiutati dal firewall
  counter packets 4 bytes 240 comment "rifiutati"
```

La matrice mostra la politica in azione. Da Internet si raggiunge solo il sito pubblico, la LAN amministra la DMZ e naviga sul web. Le due prove più interessanti sono le ultime: un server web compromesso nella DMZ non raggiunge la condivisione della LAN, e non può nemmeno aprire una connessione verso Internet, il che impedisce a un malware installato su di esso di scaricare strumenti o di contattare il proprio server di comando. Le risposte alle connessioni permesse passano grazie alla regola sullo stato delle connessioni, senza bisogno di aprire le porte di ritorno; il contatore conferma che ogni tentativo bloccato è stato rifiutato con un solo pacchetto. Estensioni: aggiungere la traduzione degli indirizzi (NAT) per la LAN e un indirizzo pubblico per il sito; registrare i pacchetti rifiutati con l'istruzione `log` e osservarli con `dmesg`; trasformare la matrice delle prove in un test automatico che fallisce se una modifica alle regole apre un flusso non previsto.

### Scansioni e ARP spoofing in una cattura

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Con scapy genera una cattura di rete realistica che contiene traffico normale, una scansione SYN di mille porte e un avvelenamento ARP; poi analizza il file, senza conoscerne il contenuto, per rilevare entrambi gli attacchi.</p>

La prima parte costruisce i pacchetti strato per strato, con l'operatore `/` di scapy, e li salva in formato pcap, apribile anche con Wireshark. La seconda parte legge il file e applica due regole semplici: una sorgente che tenta connessioni verso molte porte diverse e riceve soprattutto rifiuti sta facendo una scansione; un indirizzo IP che cambia indirizzo MAC nelle risposte ARP è il segno di un avvelenamento (capitolo 6).

```python
"""Generare una cattura di rete con scapy e cercarvi una scansione e un ARP spoofing.

Prima parte: costruisce traffico realistico (navigazione, una scansione SYN, un
avvelenamento ARP) e lo salva in rete.pcap, apribile con Wireshark.
Seconda parte: analizza il file come farebbe un IDS, senza sapere che cosa contiene.
"""
import logging
import random
from collections import Counter, defaultdict

logging.getLogger("scapy.runtime").setLevel(logging.ERROR)   # niente avvisi
from scapy.all import ARP, IP, TCP, Ether, rdpcap, wrpcap

random.seed(7)
GW_IP, GW_MAC = "10.0.2.1", "00:11:22:33:44:01"
SERVER = "10.0.1.10"
pacchetti, t = [], 1_764_000_000.0


def aggiungi(p, passo=0.002):
    global t
    t += passo
    p.time = t
    pacchetti.append(p)


def connessione(client, porta_srv, aperta=True):
    sport = random.randint(32768, 60999)
    andata = Ether() / IP(src=client, dst=SERVER)
    ritorno = Ether() / IP(src=SERVER, dst=client)
    aggiungi(andata / TCP(sport=sport, dport=porta_srv, flags="S"))
    risposta = "SA" if aperta else "RA"       # SYN-ACK se aperta, RST se chiusa
    aggiungi(ritorno / TCP(sport=porta_srv, dport=sport, flags=risposta))
    if aperta:
        aggiungi(andata / TCP(sport=sport, dport=porta_srv, flags="A"))


# traffico normale: una ventina di client che usano il sito e SSH
for _ in range(120):
    connessione(f"10.0.2.{random.randint(20, 40)}", random.choice([80, 80, 80, 22]),
                aperta=True)
    t += random.uniform(0.1, 2)
# la normale tabella ARP: il gateway annuncia il proprio indirizzo
aggiungi(Ether(src=GW_MAC) / ARP(op=2, psrc=GW_IP, hwsrc=GW_MAC, pdst="10.0.2.25"))
# una scansione SYN da un PC compromesso: 1000 porte in ordine casuale
for porta in random.sample(range(1, 1001), 1000):
    connessione("10.0.2.66", porta, aperta=porta in (22, 80))
# avvelenamento ARP: lo stesso PC dichiara di essere il gateway
for _ in range(3):
    aggiungi(Ether(src="de:ad:be:ef:00:66") /
             ARP(op=2, psrc=GW_IP, hwsrc="de:ad:be:ef:00:66", pdst="10.0.2.25"), 1)
wrpcap("/tmp/t49/rete.pcap", pacchetti)
print(f"cattura scritta: {len(pacchetti)} pacchetti in rete.pcap\n")

# ---- analisi: legge il file senza conoscerne il contenuto
syn, risposte = defaultdict(set), defaultdict(lambda: {"SA": 0, "RA": 0})
arp_visti, allarmi_arp = {}, Counter()
for p in rdpcap("/tmp/t49/rete.pcap"):
    if p.haslayer(TCP):
        f = str(p[TCP].flags)
        if f == "S":
            syn[p[IP].src].add((p[IP].dst, p[TCP].dport))
        elif f in ("SA", "RA"):
            risposte[p[IP].dst][f] += 1
    elif p.haslayer(ARP) and p[ARP].op == 2:
        ip, mac = p[ARP].psrc, p[ARP].hwsrc
        if ip in arp_visti and arp_visti[ip] != mac:
            allarmi_arp[(ip, arp_visti[ip], mac)] += 1
        arp_visti.setdefault(ip, mac)

for (ip, vecchio, nuovo), n in allarmi_arp.items():
    print(f"ALLARME ARP: {ip} era {vecchio}, ora {nuovo} ({n} annunci)")

print("\nsorgenti di connessioni TCP (porte distinte e risposte ricevute)")
for src, mete in sorted(syn.items(), key=lambda x: -len(x[1]))[:4]:
    porte = len({p for _, p in mete})
    r = risposte[src]
    tasso = r["RA"] / max(1, r["RA"] + r["SA"])
    verdetto = "SCANSIONE" if porte > 50 and tasso > 0.5 else "normale"
    print(f"  {src:<11} {porte:>5} porte  {r['SA']:>4} accettate  "
          f"{r['RA']:>4} rifiutate  -> {verdetto}")
```

```text
cattura scritta: 2366 pacchetti in rete.pcap

ALLARME ARP: 10.0.2.1 era 00:11:22:33:44:01, ora de:ad:be:ef:00:66 (3 annunci)

sorgenti di connessioni TCP (porte distinte e risposte ricevute)
  10.0.2.66    1000 porte     2 accettate   998 rifiutate  -> SCANSIONE
  10.0.2.36       2 porte    15 accettate     0 rifiutate  -> normale
  10.0.2.33       2 porte     7 accettate     0 rifiutate  -> normale
  10.0.2.27       2 porte     7 accettate     0 rifiutate  -> normale
```

Il computer 10.0.2.66 ha contattato mille porte del server ricevendo 998 rifiuti e solo due risposte positive, le porte 22 e 80: il comportamento tipico di una scansione SYN, che i client normali, con due porte e nessun rifiuto, non mostrano. Lo stesso computer ha inviato tre risposte ARP non richieste in cui dichiara di essere il gateway: da quel momento le vittime che le accettano invieranno a lui tutto il proprio traffico verso Internet. Le soglie scelte sono volutamente semplici: uno strumento reale considera anche il tempo (mille porte in un'ora sono diverse da mille porte in un secondo), le scansioni lente e distribuite su più sorgenti, e le scansioni legittime degli strumenti di gestione delle vulnerabilità, da mettere in un elenco di eccezioni. Estensioni: aprire `rete.pcap` con Wireshark e applicare i filtri `tcp.flags.syn == 1 && tcp.flags.ack == 0` e `arp.duplicate-address-detected`; analizzare la stessa cattura con Zeek e confrontare i registri prodotti; aggiungere il rilevamento di una scansione orizzontale, una porta su molti indirizzi.

### A caccia di comando e controllo

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆◆</span> Analizza una giornata di registri dei flussi di quaranta computer e cinquemila domande DNS per trovare un impianto malevolo che contatta periodicamente il proprio server e un tunnel DNS che esfiltra dati nei sottodomini.</p>

Per il beaconing il programma calcola, per ogni coppia di sorgente e destinazione, il **coefficiente di variazione** degli intervalli tra connessioni, cioè la deviazione standard divisa per la media: vicino a zero per un comportamento periodico, intorno a uno per eventi casuali come la navigazione. Per il tunnel misura lunghezza, **entropia** (capitolo 1) e unicità dei sottodomini di ciascun dominio.

```python
"""A caccia di malware nei registri di rete: beaconing nei flussi e tunnel nel DNS.

I registri sono simulati, ma hanno la forma di quelli prodotti da Zeek o da NetFlow:
per ogni connessione l'istante, la sorgente e la destinazione; per ogni domanda DNS
il nome richiesto. Il malware si nasconde tra migliaia di eventi legittimi.
"""
import math
import random
import statistics
from collections import Counter, defaultdict

random.seed(42)
GIORNO = 8 * 3600                                      # una giornata lavorativa

# 1. flussi: navigazione umana irregolare e un impianto che "chiama casa"
flussi = []
siti = ["news.example", "posta.example", "registro.example", "cdn.example",
        "video.example", "meteo.example", "aggiornamenti.example"]
for pc in range(20, 60):
    t = random.uniform(0, 1800)
    while t < GIORNO:                                  # pause tra le attività
        flussi.append((t, f"10.0.2.{pc}", random.choice(siti)))
        t += random.expovariate(1 / 240)
t = 300.0
while t < GIORNO:                                      # ogni 5 minuti, ±10%
    flussi.append((t, "10.0.2.47", "static-cdn-img.example"))
    t += 300 * random.uniform(0.9, 1.1)
for pc in range(20, 60):                  # anche il software legittimo controlla
    t = random.uniform(0, 3600)           # gli aggiornamenti a intervalli regolari
    while t < GIORNO:
        flussi.append((t, f"10.0.2.{pc}", "update.vendor.example"))
        t += 3600

per_coppia = defaultdict(list)
for t, src, dst in sorted(flussi):
    per_coppia[(src, dst)].append(t)

print(f"1. {len(flussi)} flussi da {len({f[1] for f in flussi})} computer")
print("   per ogni destinazione, la sorgente più regolare")
print("   (CV: coefficiente di variazione degli intervalli tra connessioni)")
print(f"   {'sorgente':<10} {'destinazione':<22} conn.  minuti    CV  PC")
candidati = []
for (src, dst), tempi in per_coppia.items():
    if len(tempi) < 6:                   # servono abbastanza ripetizioni
        continue
    intervalli = [b - a for a, b in zip(tempi, tempi[1:])]
    media = statistics.mean(intervalli)
    cv = statistics.stdev(intervalli) / media    # 0 = perfettamente periodico
    diffusione = sum(1 for (s, d) in per_coppia if d == dst)   # PC che la usano
    candidati.append((cv, src, dst, len(tempi), media, diffusione))
migliore = {}
for c in sorted(candidati):
    migliore.setdefault(c[2], c)          # la coppia con il CV più basso
for cv, src, dst, n, media, diff in sorted(migliore.values())[:4]:
    nota = "SOSPETTO" if cv < 0.2 and diff < 3 else ""
    print(f"   {src:<10} {dst:<22} {n:>5} {media / 60:7.1f} {cv:5.2f} {diff:>3}"
          f"  {nota}")


# 2. DNS: domande normali e un tunnel che esfiltra un file nei sottodomini
def entropia(s: str) -> float:
    c = Counter(s)
    return -sum(n / len(s) * math.log2(n / len(s)) for n in c.values())


domande = [random.choice(["www", "mail", "api", "static", "login"]) + "." +
           random.choice(siti) for _ in range(5000)]
segreto = bytes(random.getrandbits(8) for _ in range(600)).hex()  # dati rubati
for i in range(0, len(segreto), 50):
    domande.append(f"{segreto[i:i + 50]}.t{i // 50}.dati-sync.example")
random.shuffle(domande)

per_dominio = defaultdict(list)
for q in domande:
    dominio = ".".join(q.split(".")[-2:])
    per_dominio[dominio].append(q.split(".")[0])
print(f"\n2. {len(domande)} domande DNS verso {len(per_dominio)} domini")
print("   domini con i sottodomini più lunghi e casuali")
print(f"   {'dominio':<22} domande  lungh.  entropia  unici")
righe = []
for dominio, sotto in per_dominio.items():
    lung = statistics.mean(len(s) for s in sotto)
    ent = statistics.mean(entropia(s) for s in sotto)
    unici = len(set(sotto)) / len(sotto)
    righe.append((lung * ent * unici, dominio, len(sotto), lung, ent, unici))
for punteggio, dominio, n, lung, ent, unici in sorted(righe, reverse=True)[:3]:
    nota = "TUNNEL?" if lung > 30 and unici > 0.9 else ""
    print(f"   {dominio:<22} {n:>7} {lung:7.1f} {ent:9.2f} {unici:6.0%}  {nota}")
```

```text
1. 5018 flussi da 40 computer
   per ogni destinazione, la sorgente più regolare
   (CV: coefficiente di variazione degli intervalli tra connessioni)
   sorgente   destinazione           conn.  minuti    CV  PC
   10.0.2.23  update.vendor.example      8    60.0  0.00  40
   10.0.2.47  static-cdn-img.example    96     5.0  0.06   1  SOSPETTO
   10.0.2.59  cdn.example               10    37.7  0.41  40
   10.0.2.30  aggiornamenti.example     14    30.6  0.45  40

2. 5024 domande DNS verso 8 domini
   domini con i sottodomini più lunghi e casuali
   dominio                domande  lungh.  entropia  unici
   dati-sync.example           24    50.0      3.74   100%  TUNNEL?
   meteo.example              690     4.3      1.70     1%
   aggiornamenti.example      698     4.2      1.70     1%
```

La regolarità da sola non basta: il software di aggiornamento legittimo è ancora più periodico dell'impianto malevolo, con un coefficiente di variazione nullo. A distinguerli è la **diffusione**: l'aggiornamento è usato da tutti i quaranta computer, la destinazione dell'impianto da uno solo, e il suo nome innocuo, `static-cdn-img.example`, non lo protegge. Nel DNS il tunnel si riconosce dai sottodomini lunghi 50 caratteri, con un'entropia doppia di quella dei nomi normali e tutti diversi tra loro, perché ciascuno trasporta un frammento diverso dei dati rubati. In una rete reale la caccia procede così: un'ipotesi, una misura, un elenco di candidati, e poi la verifica manuale dei pochi casi sospetti, per esempio controllando da quando esiste il dominio e quale processo, sul computer, apre quelle connessioni. Estensioni: rendere più forte la variazione casuale dell'impianto (±50%) e osservare come cambia il coefficiente; aggiungere il volume dei dati inviati come terzo indizio; applicare lo stesso programma ai registri `conn.log` e `dns.log` prodotti da Zeek su una cattura reale.

### Quanti allarmi può gestire un SOC?

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Simula un rilevatore che assegna un punteggio di anomalia a cinque milioni di eventi giornalieri, cinquanta dei quali malevoli; misura al variare della soglia gli attacchi rilevati, i falsi allarmi e la precisione, e verifica l'effetto di un secondo indizio indipendente.</p>

```python
"""Il paradosso del tasso di base: perché un IDS "accurato al 99%" sommerge il SOC.

Un rilevatore assegna a ogni evento un punteggio di anomalia; sopra una soglia
genera un allarme. Gli eventi malevoli hanno punteggi più alti in media, ma le due
distribuzioni si sovrappongono, e gli eventi normali sono milioni di volte di più.
"""
import numpy as np

rng = np.random.default_rng(29)
EVENTI = 5_000_000                       # connessioni osservate in un giorno
MALEVOLI = 50                            # uno ogni centomila
CAPACITA = 40                            # allarmi che il SOC riesce ad analizzare

normali = rng.normal(0.0, 1.0, EVENTI - MALEVOLI)      # punteggi degli eventi
cattivi = rng.normal(4.0, 1.0, MALEVOLI)                # normali e malevoli


def n(x: int) -> str:
    return f"{x:,}".replace(",", ".")


print(f"{n(EVENTI)} eventi al giorno, di cui {MALEVOLI} malevoli")
print(f"{'soglia':>6} {'rilevati':>9} {'falsi allarmi':>14} {'precisione':>11} "
      f"{'allarmi/giorno':>15}")
for soglia in (2.0, 3.0, 3.5, 4.0, 4.5, 5.0):
    vp = int((cattivi > soglia).sum())                  # veri positivi
    fp = int((normali > soglia).sum())                  # falsi positivi
    precisione = vp / max(1, vp + fp)
    nota = " <- gestibile" if vp + fp <= CAPACITA else ""
    print(f"{soglia:6.1f} {vp:>5}/{MALEVOLI} {n(fp):>14} {precisione:>10.1%} "
          f"{n(vp + fp):>15}{nota}")

# lo stesso rilevatore con un indizio indipendente (per esempio il dominio è nuovo):
# un allarme scatta solo se entrambi i segnali sono anomali
secondo_n = rng.random(EVENTI - MALEVOLI) < 0.02       # 2% degli eventi normali
secondo_c = rng.random(MALEVOLI) < 0.9                  # 90% di quelli malevoli
print("\nlo stesso punteggio combinato con un secondo indizio indipendente:")
for soglia in (3.0, 3.5):
    vp = int(((cattivi > soglia) & secondo_c).sum())
    fp = int(((normali > soglia) & secondo_n).sum())
    print(f"   soglia {soglia}: rilevati {vp}/{MALEVOLI}, falsi allarmi {fp}, "
          f"precisione {vp / (vp + fp):.0%}")
```

```text
5.000.000 eventi al giorno, di cui 50 malevoli
soglia  rilevati  falsi allarmi  precisione  allarmi/giorno
   2.0    50/50        113.560       0.0%         113.610
   3.0    45/50          6.665       0.7%           6.710
   3.5    40/50          1.076       3.6%           1.116
   4.0    32/50            146      18.0%             178
   4.5    18/50             13      58.1%              31 <- gestibile
   5.0    10/50              2      83.3%              12 <- gestibile

lo stesso punteggio combinato con un secondo indizio indipendente:
   soglia 3.0: rilevati 42/50, falsi allarmi 118, precisione 26%
   soglia 3.5: rilevati 37/50, falsi allarmi 19, precisione 66%
```

Con una soglia bassa il rilevatore trova tutti gli attacchi ma produce più di centomila allarmi al giorno, di cui praticamente nessuno vero. Alzando la soglia i falsi allarmi crollano più in fretta dei rilevamenti, ma per scendere sotto i quaranta allarmi gestibili dal SOC bisogna rinunciare a più di metà degli attacchi. Il secondo indizio, anomalo solo nel 2% degli eventi normali ma nel 90% di quelli malevoli, cambia il quadro: con la soglia 3,5 il rilevatore combinato trova 37 attacchi su 50 con soli 19 falsi allarmi, una precisione del 66%. È il motivo per cui i SOC moderni investono nella correlazione degli eventi più che in rilevatori singoli sempre più sensibili. Estensioni: tracciare la curva ROC e quella precisione-richiamo del rilevatore con matplotlib; ripetere la simulazione con un attacco ogni milione di eventi; aggiungere un terzo indizio e studiare come cambia la precisione se i due indizi non sono indipendenti.

## !Progetto del capitolo

!!! progetto "Progetto: la rete della scuola, progettata e sorvegliata"
    **Obiettivo.** Progettare la rete di una scuola divisa in zone, realizzarne un modello funzionante in laboratorio e dotarla di un sistema di rilevazione con regole proprie.

    **Requisiti funzionali.**

    1. Un progetto della rete con almeno sei zone (segreteria, didattica, ospiti, IoT, server, gestione), il piano degli indirizzi, le VLAN e una matrice dei flussi permessi tra zone, motivata.
    2. Un modello funzionante con namespace di rete, macchine virtuali o un firewall open source come OPNsense, con le regole della matrice e un test automatico che verifichi ogni cella.
    3. Filtraggio in uscita: proxy o DNS protettivo per le zone degli utenti, nessuna uscita diretta per i server.
    4. Un sensore con Suricata e Zeek che riceve una copia del traffico, con almeno cinque regole scritte dal gruppo (scansione, avvelenamento ARP, beaconing, tunnel DNS, accesso a un honeytoken).
    5. Un piano di risposta a un attacco DDoS al sito pubblico e un'analisi dell'accesso remoto per i docenti con una soluzione VPN o ZTNA.

    **Requisiti di qualità.** Le regole del firewall sono versionate in un repository, commentate e accompagnate dai test; gli allarmi sono provati con traffico generato apposta, e per ciascuno è misurato il numero di falsi positivi su un'ora di traffico normale.

    **Collegamento con la sicurezza.** Un'esercitazione in cui un gruppo, partendo da un computer della zona didattica, tenta di raggiungere i server della segreteria, e l'altro gruppo usa il sensore per rilevarlo; la relazione confronta ciò che è stato tentato con ciò che è stato visto.

    **Valutazione suggerita.** Progetto della rete (25%), realizzazione e test delle regole (25%), rilevazione (30%), esercitazione e relazione (20%).

## !Soluzioni degli esercizi di teoria

1. Zone: segreteria, didattica (aule e laboratori), ospiti, IoT (telecamere, stampanti), server interni, DMZ (sito pubblico), gestione. Segreteria e didattica verso i server: solo le porte delle applicazioni (registro, file); verso Internet: tramite proxy. Ospiti: solo Internet, nessun accesso interno. IoT: solo verso il proprio registratore o server di gestione, nessun accesso a Internet o ad altre zone. DMZ: da Internet solo 80 e 443; verso l'interno solo eventuali servizi indispensabili su porte specifiche. Gestione: unica zona da cui si amministrano apparati e server, raggiungibile solo dalle postazioni dei tecnici.
2. È il sistema più esposto e quindi il più probabile da compromettere. In DMZ l'attaccante resta confinato: le regole gli impediscono di raggiungere la rete interna e di uscire verso Internet. Nella rete interna avrebbe accesso diretto ai server, alle postazioni e ai controller di dominio, e potrebbe muoversi lateralmente senza barriere.
3. Servono una regola per le richieste in uscita verso le porte 80 e 443 e una per le risposte in ingresso dalle porte 80 e 443 verso tutte le porte alte dei client; quest'ultima lascia entrare qualsiasi pacchetto con porta sorgente 80 o 443, anche non richiesto. Un firewall con stato accetta solo le risposte alle connessioni registrate. Un pacchetto ACK che non appartiene a nessuna connessione è classificato come non valido e scartato.
4. La regola 1 permette alla LAN di raggiungere tutto, e la regola 2, che viene dopo, non verrà mai applicata (shadowing). La regola 4 apre SSH da qualsiasi origine verso qualsiasi destinazione. Riscritta: (1) nega da 10.0.2.0/24 a 10.0.1.20 porta 3389; (2) consenti da 10.0.2.0/24 alle destinazioni e porte necessarie, elencate; (3) consenti da qualsiasi a 10.0.1.10 porta 80 e 443; (4) consenti SSH solo dalla rete di gestione ai server indicati; politica predefinita: nega.
5. Server web: nessuna connessione verso Internet, salvo verso i server di aggiornamento o tramite proxy, e DNS solo verso i resolver interni. Postazione: web tramite proxy, posta e servizi cloud aziendali, DNS interno. SMB e RDP verso Internet servono solo agli attaccanti: per esfiltrare dati, rubare credenziali con autenticazioni NTLM verso server esterni o controllare la macchina. I resolver aziendali applicano il DNS protettivo e registrano le domande; un DNS esterno li aggirerebbe e potrebbe ospitare un tunnel.
6. Vantaggi: visibilità sul contenuto cifrato, possibilità di bloccare malware ed esfiltrazione, analisi dei file. Svantaggi: il firewall diventa un punto in cui tutto è in chiaro e un bersaglio prezioso; applicazioni con verifiche rigorose dei certificati smettono di funzionare; costi di prestazioni; questioni di privacy e di diritto del lavoro. Si escludono sanità, banche e servizi finanziari, servizi governativi con identità digitale e comunicazioni personali protette, oltre alle applicazioni che usano il pinning dei certificati.
7. L'IDS osserva una copia del traffico e allarma; l'IPS è sul percorso e blocca. Se un IPS si guasta, in modalità fail-open lascia passare tutto senza ispezionarlo, preservando la disponibilità; in fail-closed blocca tutto, preservando la sicurezza ma interrompendo il servizio. La scelta dipende dal rischio: un collegamento critico per l'attività sarà spesso fail-open.
8. Le anomalie possono riconoscere un attacco nuovo, le firme no. Le anomalie producono più falsi allarmi, perché ogni comportamento insolito ma legittimo viene segnalato. Le firme spiegano meglio, perché indicano esattamente quale attacco noto corrisponde al traffico.
9. Veri positivi: 95. Falsi positivi: 0,0005 × 9 999 900 ≈ 5000. Allarmi totali circa 5095 al giorno, di cui veri 95 / 5095 ≈ 1,9%: meno di due su cento.
10. È il contatto periodico di un impianto malevolo con il server di comando e controllo. La variazione casuale degli intervalli serve a non apparire perfettamente periodico ai rilevatori più semplici. Anche molti programmi legittimi (aggiornamenti, sincronizzazioni, telemetria) sono periodici, ma li usano molti computer verso destinazioni note; un comportamento periodico verso una destinazione contattata da un solo computer è molto più sospetto.
11. Sottodomini lunghi, con alta entropia, quasi mai ripetuti, molte domande verso un unico dominio poco noto o appena registrato, tipi di record insoliti (TXT, NULL), risposte grandi. Controlli: obbligo di usare i resolver interni e blocco del DNS verso l'esterno, DNS protettivo con il blocco dei domini nuovi, limiti di frequenza per dominio, analisi dei registri DNS.
12. Un account di dominio con un nome invitante come `admin_backup` mai usato, che allarma a ogni tentativo di accesso; un file `password_server.xlsx` in una cartella condivisa con un collegamento che segnala l'apertura; una finta chiave delle API in un repository interno, monitorata presso il fornitore. Nessun utente legittimo ha motivo di usarli, quindi quasi ogni interazione è sospetta.
13. Il primo è volumetrico, con amplificazione: mitigazione con un servizio di scrubbing o una CDN con anycast, e filtraggio a monte presso il fornitore. Il secondo è di protocollo: SYN cookie, limiti per sorgente e protezione presso il fornitore. Il terzo è applicativo: limiti di frequenza per client, cache dei risultati, sfide anti-bot sulla pagina di ricerca, WAF.
14. Con una VPN tutti e tre i gruppi entrano nella rete, e un account rubato dà accesso ampio; i tecnici avrebbero la stessa porta degli altri. Con lo ZTNA il registro elettronico è pubblicato come singola applicazione, accessibile con MFA da qualsiasi dispositivo; i file della segreteria solo da dispositivi gestiti e conformi; l'amministrazione dei server solo per i tecnici, con passkey legate a chiavi hardware, da postazioni dedicate e con sessioni registrate. Architettura: un broker ZTNA integrato con il fornitore di identità del capitolo 28, connettori nella rete della scuola, nessun servizio interno esposto direttamente su Internet.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 22 ore: architettura e segmentazione (4 ore), firewall e regole (5 ore), IDS, flussi e caccia (6 ore), DDoS e accesso remoto (3 ore), più il laboratorio.
    - **Il laboratorio in un computer**: i namespace di rete, o strumenti come GNS3, Containerlab e le macchine virtuali con OPNsense, permettono a ogni studente di costruire una rete con più zone senza hardware; la matrice delle prove trasformata in test automatico abitua a trattare la configurazione come codice.
    - **Wireshark come microscopio**: catture preparate con scansioni, avvelenamenti ARP e tunnel DNS, come quella del laboratorio, insegnano a riconoscere gli attacchi più di qualsiasi diagramma. Le raccolte pubbliche di catture, come quelle di malware-traffic-analysis.net, offrono casi reali da analizzare in un ambiente isolato.
    - **Il paradosso con i numeri della classe**: far calcolare a mano la precisione di un rilevatore per una malattia rara e poi per un IDS rende intuitivo un concetto controintuitivo.
    - **Esercitazioni rosso contro blu**: una squadra attacca un modello della rete, l'altra difende con il sensore; il confronto finale tra ciò che è stato fatto e ciò che è stato visto è la lezione più efficace sulla rilevazione.
    - **Errori comuni**: considerare il firewall perimetrale sufficiente; dimenticare il traffico in uscita; scrivere regole troppo ampie "per far funzionare le cose"; credere che un IDS veda il contenuto del traffico cifrato; misurare un rilevatore solo con la sua sensibilità.
    - **Verifica**: esercizi 2, 3, 7–9, 12 e 13 per lo scritto; 1, 4–6, 10, 11 e 14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- W. R. Cheswick, S. M. Bellovin, A. D. Rubin, *Firewalls and Internet Security*, 2ª edizione, Addison-Wesley. Il classico sui firewall, ancora attuale nei principi.
- R. Bejtlich, *The Practice of Network Security Monitoring*, No Starch Press. Il monitoraggio della rete spiegato da chi lo ha praticato.
- C. Sanders, J. Smith, *Applied Network Security Monitoring*, Syngress.
- C. Stoll, *The Cuckoo's Egg*, Doubleday, 1989. La storia dell'intruso di Berkeley.
- La documentazione di nftables (wiki.nftables.org), di Suricata e di Zeek, e i rapporti periodici sugli attacchi DDoS pubblicati dai principali fornitori di mitigazione.
- S. Axelsson, "The Base-Rate Fallacy and its Implications for the Difficulty of Intrusion Detection", *ACM CCS*, 1999.

