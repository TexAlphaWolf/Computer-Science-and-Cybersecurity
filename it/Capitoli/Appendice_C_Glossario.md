<p class="lead">Il glossario raccoglie i termini più importanti del libro con una definizione breve e il numero del capitolo in cui sono spiegati in dettaglio. Le sigle sono elencate per esteso dove la forma lunga aiuta a ricordarle; i termini inglesi d'uso comune sono riportati nella forma in cui si incontrano nella pratica, con l'equivalente italiano quando esiste.</p>

## !A

<div class="glossario" markdown="1">

Active Directory
:   Servizio di directory di Microsoft che gestisce utenti, computer, gruppi e criteri di un dominio Windows; bersaglio principale negli attacchi alle reti aziendali. → 35

AES
:   *Advanced Encryption Standard*, cifrario a blocchi simmetrico standard dal 2001, con chiavi di 128, 192 o 256 bit. → 27

Agente (IA)
:   Sistema basato su un modello linguistico che pianifica ed esegue azioni con strumenti esterni; richiede controlli sui permessi e sulle istruzioni ricevute. → 24

Algoritmo
:   Sequenza finita di passi non ambigui che risolve un problema; se ne studiano correttezza e costo in tempo e memoria. → 4

Allarme sulla velocità di consumo
:   Allarme che scatta quando il budget d'errore si consuma più in fretta di quanto lo SLO consenta, su una finestra lunga e una breve. → 40

Ambiente di esecuzione fidato (TEE)
:   Zona isolata del processore che esegue codice e dati protetti anche dal sistema operativo; base del calcolo confidenziale. → 42

Analisi dei rischi
:   Processo che identifica minacce, vulnerabilità e impatti, stima i rischi e sceglie come trattarli. → 26

Analisi statica
:   Esame del codice senza eseguirlo, per trovare errori e vulnerabilità; con l'interpretazione astratta può dimostrare l'assenza di intere classi di errori. → 31, 41

API
:   *Application Programming Interface*, insieme di operazioni con cui un programma offre servizi ad altri programmi, spesso attraverso HTTP. → 18

APT
:   *Advanced Persistent Threat*, gruppo di attaccanti con molte risorse e obiettivi di lungo periodo, spesso legato a uno Stato. → 26

ARP
:   *Address Resolution Protocol*, associa un indirizzo IPv4 all'indirizzo MAC nella rete locale; il suo avvelenamento permette di intercettare il traffico. → 6

ASLR
:   *Address Space Layout Randomization*, posizionamento casuale delle aree di memoria di un processo per rendere difficile lo sfruttamento delle vulnerabilità. → 2, 31

Assembly
:   Linguaggio simbolico che corrisponde una a una alle istruzioni macchina di un processore. → 21

Asserzione
:   Condizione che deve essere vera in un punto del programma; se è falsa, segnala un errore di logica. → 39

ATT&CK
:   Base di conoscenza del MITRE che classifica tattiche, tecniche e procedure degli attaccanti reali; dal 2026 comprende quindici tattiche. → 33

Attestazione
:   Prova firmata dello stato o del codice in esecuzione su un dispositivo, usata da TPM, TEE e Secure Boot. → 42

Autenticazione a più fattori (MFA)
:   Verifica dell'identità con almeno due fattori di tipo diverso: qualcosa che si sa, che si ha, che si è. → 28

Autorizzazione
:   Decisione su che cosa un'identità autenticata può fare su una risorsa. → 28

Automa a stati finiti
:   Modello di calcolo con un numero finito di stati e transizioni guidate dai simboli in ingresso; riconosce i linguaggi regolari. → 5

</div>

## !B

<div class="glossario" markdown="1">

Backdoor
:   Accesso nascosto a un sistema che aggira i normali controlli, inserito da un attaccante o da uno sviluppatore. → 34

Backup 3-2-1-1
:   Regola dei backup: tre copie, su due supporti diversi, una fuori sede e una non modificabile o scollegata. → 33

Base di dati relazionale
:   Insieme di tabelle collegate da chiavi, interrogate con SQL e gestite con transazioni ACID. → 19

BGP
:   *Border Gateway Protocol*, protocollo con cui i sistemi autonomi di Internet si scambiano le rotte. → 7

Big-O
:   Notazione che descrive come cresce il costo di un algoritmo al crescere dell'input, a meno di costanti. → 3, 4

Bit
:   Unità minima d'informazione, con due valori possibili, 0 e 1. → 1

Blockchain
:   Registro distribuito di blocchi collegati da hash e replicati tra nodi che raggiungono il consenso senza un'autorità centrale. → 10

Botnet
:   Rete di dispositivi compromessi controllati da remoto, usata per attacchi DDoS, spam o frodi. → 34

Budget d'errore
:   Differenza tra il 100% e lo SLO: la quota di errori che il servizio può permettersi in un periodo. → 40

Buffer overflow
:   Scrittura oltre i limiti di un'area di memoria, che può corrompere dati e permettere l'esecuzione di codice. → 13, 31

Bus
:   Insieme di collegamenti con cui CPU, memoria e periferiche si scambiano dati, indirizzi e segnali di controllo. → 1

</div>

## !C

<div class="glossario" markdown="1">

Cache
:   Memoria piccola e veloce che conserva i dati usati di recente per ridurre i tempi di accesso; esiste nella CPU, nei browser, nei DNS. → 1, 8

Canarino (stack canary)
:   Valore casuale posto prima dell'indirizzo di ritorno, controllato all'uscita da una funzione per rilevare un overflow dello stack. → 31

Catena di custodia
:   Documentazione di chi ha raccolto, conservato e analizzato una prova, che ne garantisce l'integrità in giudizio. → 34

Catena di fornitura del software
:   L'insieme di dipendenze, strumenti e processi con cui il software viene costruito e distribuito; bersaglio di attacchi sempre più frequenti. → 36

Certificato digitale
:   Documento firmato da un'autorità di certificazione che lega una chiave pubblica a un'identità. → 27

Chaos engineering
:   Pratica di provocare guasti controllati per verificare che un sistema li tolleri. → 40

Chiave pubblica e privata
:   Coppia di chiavi della crittografia asimmetrica: la pubblica si distribuisce, la privata resta segreta. → 27

CIA (triade)
:   Riservatezza, integrità e disponibilità, le tre proprietà fondamentali della sicurezza delle informazioni. → 26

Circuit breaker
:   Meccanismo che, dopo troppi errori verso un servizio, smette di chiamarlo per un po' e fallisce subito, per impedire i guasti a catena. → 40

Classe
:   Modello da cui si creano oggetti con gli stessi attributi e metodi; base della programmazione orientata agli oggetti. → 11

Cloud
:   Erogazione di risorse di calcolo, memoria e servizi su richiesta attraverso la rete, nei modelli IaaS, PaaS e SaaS. → 10

Codice di Hamming
:   Codice correttore d'errore che aggiunge bit di parità per correggere un bit errato e, nella versione estesa, rilevarne due. → 41

Compilatore
:   Programma che traduce un linguaggio sorgente in un linguaggio di destinazione, attraverso analisi lessicale, sintattica, semantica e generazione del codice. → 5

Complemento a due
:   Rappresentazione degli interi con segno in cui il negativo si ottiene invertendo i bit e sommando uno. → 1

Concorrenza
:   Esecuzione di più attività che si sovrappongono nel tempo, con problemi di sincronizzazione come condizioni di gara e stalli. → 2, 11

Condizione di gara (race condition)
:   Errore che dipende dall'ordine in cui si alternano thread o processi che accedono a dati condivisi. → 2, 31

Container
:   Gruppo di processi isolato dal kernel con namespace e cgroup, che porta con sé le proprie dipendenze. → 2, 36

Controllo degli accessi basato sui ruoli (RBAC)
:   Modello in cui i permessi si assegnano ai ruoli e i ruoli alle persone. → 28

Cookie
:   Piccolo dato che il server fa memorizzare al browser e che questo rinvia a ogni richiesta; regge le sessioni web. → 17, 18

CORS
:   *Cross-Origin Resource Sharing*, meccanismo con cui un server autorizza pagine di altre origini a leggere le sue risposte. → 17

CPU
:   Unità centrale di elaborazione, che esegue le istruzioni con il ciclo prelievo, decodifica, esecuzione. → 1

Crittografia omomorfa
:   Cifratura che permette di eseguire calcoli sui dati cifrati ottenendo il cifrato del risultato. → 42

Crittografia post-quantistica (PQC)
:   Algoritmi a chiave pubblica eseguibili oggi e ritenuti sicuri anche contro i computer quantistici, come ML-KEM e ML-DSA. → 42

CSIRT
:   *Computer Security Incident Response Team*, gruppo che gestisce gli incidenti; in Italia il CSIRT nazionale è presso l'ACN. → 33, 38

CSP
:   *Content Security Policy*, intestazione HTTP che limita le risorse che una pagina può caricare ed eseguire, principale difesa contro l'XSS. → 30

CSRF
:   *Cross-Site Request Forgery*, attacco che fa eseguire al browser di una vittima autenticata una richiesta non voluta verso un sito. → 30

CVE
:   *Common Vulnerabilities and Exposures*, identificativo pubblico di una vulnerabilità nota. → 31

CVSS
:   *Common Vulnerability Scoring System*, punteggio da 0 a 10 della gravità tecnica di una vulnerabilità. → 26, 31

</div>

## !D

<div class="glossario" markdown="1">

DDoS
:   *Distributed Denial of Service*, attacco che rende indisponibile un servizio inondandolo di traffico da molte sorgenti. → 29

Deadlock (stallo)
:   Situazione in cui più processi si bloccano a vicenda, ciascuno in attesa di una risorsa tenuta da un altro. → 2

Debito tecnico
:   Costo futuro delle scorciatoie prese nel progetto o nel codice, che rende più difficili le modifiche successive. → 39

Deserializzazione insicura
:   Ricostruzione di oggetti da dati non fidati che può portare all'esecuzione di codice. → 30

DevSecOps
:   Integrazione dei controlli di sicurezza nell'intero ciclo di sviluppo e distribuzione, con l'automazione delle pipeline. → 36

DHCP
:   *Dynamic Host Configuration Protocol*, assegna automaticamente indirizzo IP e parametri di rete ai dispositivi. → 7

Difesa in profondità
:   Principio per cui più livelli di protezione indipendenti si sommano, così che il cedimento di uno non basti all'attaccante. → 26

Diffie-Hellman
:   Protocollo con cui due parti concordano un segreto comune su un canale pubblico. → 27

Disuguaglianza di Mosca
:   Regola x + y > z: se il tempo di riservatezza dei dati più quello di migrazione supera l'arrivo di un computer quantistico capace, si è in ritardo. → 42

DNS
:   *Domain Name System*, sistema gerarchico e distribuito che traduce i nomi di dominio in indirizzi IP. → 8

Docker
:   Piattaforma per costruire, distribuire ed eseguire container a partire da immagini. → 36

Dominio di collisione e di broadcast
:   Porzioni di rete in cui le trasmissioni possono collidere o in cui arriva un messaggio inviato a tutti. → 6

</div>

## !E

<div class="glossario" markdown="1">

EDR
:   *Endpoint Detection and Response*, software che registra l'attività dei computer, rileva comportamenti malevoli e permette di rispondere da remoto. → 33

Entanglement
:   Correlazione quantistica tra qubit per cui lo stato del sistema non si descrive con gli stati dei singoli qubit. → 42

Entropia
:   Misura dell'incertezza di una sorgente d'informazione, in bit; base dei limiti della compressione e della robustezza delle password. → 1, 27

Ereditarietà
:   Meccanismo con cui una classe riusa ed estende attributi e metodi di un'altra. → 11

Errore di arrotondamento
:   Differenza tra un numero reale e la sua rappresentazione in virgola mobile. → 1

Esfiltrazione
:   Trasferimento non autorizzato di dati fuori da un'organizzazione. → 33

Espressione regolare
:   Notazione che descrive un linguaggio regolare, usata per cercare e validare testo. → 5

Exploit
:   Programma o tecnica che sfrutta una vulnerabilità per ottenere un effetto non previsto. → 31

</div>

## !F

<div class="glossario" markdown="1">

Falso positivo, falso negativo
:   Allarme su un evento innocuo; mancato allarme su un evento malevolo. → 23, 33

Filesystem
:   Struttura con cui il sistema operativo organizza file e cartelle su un supporto di memoria. → 2

Firewall
:   Dispositivo o programma che filtra il traffico secondo regole su indirizzi, porte, protocolli e applicazioni. → 29

Firma digitale
:   Valore calcolato con una chiave privata che prova l'origine e l'integrità di un messaggio, verificabile con la chiave pubblica. → 27

Firmware
:   Software memorizzato in un dispositivo che ne controlla l'hardware a basso livello. → 37

FMEA
:   *Failure Mode and Effects Analysis*, analisi che parte da ogni componente e studia gli effetti di ciascun suo modo di guasto. → 41

Forensics digitale
:   Disciplina che acquisisce e analizza prove digitali in modo ripetibile e difendibile in giudizio. → 34

Funzione hash crittografica
:   Funzione che produce un'impronta di lunghezza fissa, difficile da invertire e per cui è difficile trovare collisioni. → 27

Fuzzing
:   Tecnica di test che fornisce a un programma moltissimi input generati automaticamente per trovare errori e crash. → 31

</div>

## !G

<div class="glossario" markdown="1">

Garbage collector
:   Componente del linguaggio che libera automaticamente la memoria degli oggetti non più raggiungibili. → 11

GDPR
:   Regolamento europeo 2016/679 sulla protezione dei dati personali. → 38

Git
:   Sistema di controllo di versione distribuito, che registra la storia delle modifiche in commit e permette di lavorare su rami. → 39

GitOps
:   Gestione dell'infrastruttura in cui lo stato desiderato è nel repository e un agente lo applica automaticamente. → 40

GPU
:   Processore con migliaia di unità di calcolo parallele, nato per la grafica e usato per l'apprendimento automatico. → 1, 24

Grafo
:   Struttura di nodi collegati da archi, usata per reti, dipendenze, percorsi e relazioni. → 3, 4

</div>

## !H

<div class="glossario" markdown="1">

Hardening
:   Riduzione della superficie d'attacco di un sistema disattivando ciò che non serve e applicando configurazioni sicure. → 26, 29

Hash per password
:   Funzione lenta e con sale, come Argon2id o bcrypt, per conservare le password in modo che resistano agli attacchi a dizionario. → 27, 28

Heap
:   Area di memoria per l'allocazione dinamica; anche struttura dati ad albero che dà accesso rapido al minimo o al massimo. → 2, 4

HMAC
:   Codice di autenticazione dei messaggi basato su una funzione hash e una chiave segreta. → 27

HTTP
:   *Hypertext Transfer Protocol*, protocollo richiesta-risposta del Web; HTTPS è la sua versione protetta da TLS. → 8, 17

Hypervisor
:   Software che crea ed esegue macchine virtuali, isolandole tra loro. → 2, 10

</div>

## !I

<div class="glossario" markdown="1">

IAM
:   *Identity and Access Management*, insieme di processi e strumenti per gestire identità, autenticazione e permessi. → 28

ICS
:   *Industrial Control Systems*, sistemi che controllano processi fisici, come PLC, SCADA e DCS. → 37

IDOR
:   *Insecure Direct Object Reference*, accesso a una risorsa altrui cambiando un identificativo, per un controllo d'autorizzazione mancante. → 18, 30

IDS e IPS
:   Sistemi che rilevano (IDS) o bloccano (IPS) il traffico malevolo confrontandolo con firme o modelli di comportamento. → 29

Indicatore di compromissione (IoC)
:   Traccia osservabile di un attacco: hash di un file, indirizzo, dominio, chiave di registro. → 33, 34

Infrastruttura come codice (IaC)
:   Descrizione di server, reti e configurazioni in file versionati, applicati automaticamente. → 36, 40

Ingegneria sociale
:   Manipolazione delle persone per ottenere informazioni o azioni, come nel phishing. → 26

Iniezione (injection)
:   Vulnerabilità in cui dati forniti dall'utente vengono interpretati come codice, per esempio SQL o comandi del sistema. → 30

Interprete
:   Programma che esegue direttamente il codice sorgente o un codice intermedio, senza produrre un eseguibile. → 5

Interruzione (interrupt)
:   Segnale che sospende l'esecuzione corrente per gestire un evento dell'hardware o del software. → 1, 2

IoT
:   *Internet of Things*, dispositivi connessi che misurano o agiscono sul mondo fisico. → 37

IPv4, IPv6
:   Versioni del protocollo IP, con indirizzi di 32 e di 128 bit. → 7

ISO/IEC 27001
:   Norma internazionale per i sistemi di gestione della sicurezza delle informazioni, certificabile. → 26, 38

</div>

## !J

<div class="glossario" markdown="1">

JIT
:   Compilazione *just in time*, che traduce il codice intermedio in codice macchina durante l'esecuzione. → 5, 15

JWT
:   *JSON Web Token*, token firmato che trasporta informazioni su un'identità, usato nelle API e in OpenID Connect. → 18, 28

</div>

## !K

<div class="glossario" markdown="1">

Kerberos
:   Protocollo di autenticazione a ticket usato da Active Directory. → 35

Kernel
:   Parte del sistema operativo che gira in modalità privilegiata e gestisce processi, memoria, dispositivi e chiamate di sistema. → 2

Kubernetes
:   Sistema che orchestra container su un gruppo di macchine, gestendone distribuzione, scalabilità e ripristino. → 36

</div>

## !L

<div class="glossario" markdown="1">

Latenza
:   Tempo che intercorre tra una richiesta e la sua risposta; si misura con i percentili, non con la media. → 8, 40

Least privilege (minimo privilegio)
:   Principio per cui ogni utente e programma deve avere solo i permessi strettamente necessari. → 26

Legge di Little
:   Relazione L = λW tra richieste presenti, tasso di arrivo e tempo di permanenza in un sistema. → 40

Linguaggio formale
:   Insieme di stringhe su un alfabeto definito da regole precise, come una grammatica o un automa. → 5

Lista concatenata
:   Struttura dati in cui ogni elemento contiene il riferimento al successivo. → 4

LLM
:   *Large Language Model*, modello linguistico di grandi dimensioni basato sui transformer. → 24

Log (registro)
:   Registrazione cronologica di eventi prodotta da sistemi e applicazioni, fonte principale per il rilevamento e l'analisi. → 33, 40

LWE
:   *Learning With Errors*, problema matematico su cui si basano molti algoritmi post-quantistici, come ML-KEM. → 42

</div>

## !M

<div class="glossario" markdown="1">

Macchina di Turing
:   Modello astratto di calcolatore con un nastro infinito e una tabella di transizioni; definisce ciò che è calcolabile. → 5

Macchina virtuale
:   Calcolatore simulato in software, con il proprio sistema operativo, eseguito da un hypervisor. → 2, 10

MAC (indirizzo)
:   Indirizzo di 48 bit che identifica un'interfaccia di rete nel livello di collegamento. → 6

Malware
:   Software malevolo: virus, worm, trojan, ransomware, spyware, infostealer. → 34

Memoria virtuale
:   Astrazione che dà a ogni processo uno spazio di indirizzi proprio, tradotto in memoria fisica a pagine. → 2

Metodi formali
:   Tecniche matematiche per specificare e verificare sistemi, come il model checking e la dimostrazione di teoremi. → 41

Microservizi
:   Architettura in cui un'applicazione è composta da piccoli servizi indipendenti che comunicano in rete. → 10, 39

ML-DSA, ML-KEM
:   Algoritmi post-quantistici standard del NIST per la firma (FIPS 204) e l'incapsulamento di chiavi (FIPS 203), basati sui reticoli. → 42

Model checking
:   Verifica automatica che tutti gli stati raggiungibili di un modello rispettino una proprietà. → 41

Modello delle minacce (threat model)
:   Analisi di che cosa proteggere, da chi, attraverso quali vie d'attacco e con quali contromisure, per esempio con STRIDE. → 26

Modello OSI e TCP/IP
:   Modelli a livelli che descrivono le funzioni della comunicazione in rete. → 6

MQTT
:   Protocollo leggero a pubblicazione e sottoscrizione per i dispositivi IoT. → 37

Mutex
:   Meccanismo di mutua esclusione che permette a un solo thread alla volta di entrare in una sezione critica. → 2

</div>

## !N

<div class="glossario" markdown="1">

NAT
:   *Network Address Translation*, traduzione degli indirizzi privati in uno o più indirizzi pubblici. → 7

NIS2
:   Direttiva europea 2022/2555 sulla sicurezza delle reti e dei sistemi informativi, recepita in Italia con il decreto legislativo 138/2024. → 38

NIST CSF
:   *Cybersecurity Framework* del NIST, con le funzioni Governare, Identificare, Proteggere, Rilevare, Rispondere e Ripristinare. → 26

NP-completo
:   Problema tra i più difficili della classe NP: se uno di essi si risolvesse in tempo polinomiale, si risolverebbero tutti. → 4, 5

</div>

## !O

<div class="glossario" markdown="1">

OAuth 2.0
:   Protocollo di autorizzazione delegata con cui un'applicazione ottiene un token per accedere a risorse per conto di un utente. → 28

Oggetto
:   Istanza di una classe, con stato e comportamento. → 11

Opcode
:   Parte di un'istruzione macchina che indica l'operazione da eseguire. → 21

OpenID Connect
:   Strato di identità sopra OAuth 2.0, usato per l'accesso unico (SSO). → 28

OpenTelemetry
:   Standard aperto per raccogliere metriche, registri e tracce dai servizi. → 40

Osservabilità
:   Capacità di capire lo stato interno di un sistema dai dati che produce: metriche, registri e tracce. → 40

OSINT
:   *Open Source Intelligence*, raccolta di informazioni da fonti pubbliche. → 32

Overfitting
:   Adattamento eccessivo di un modello ai dati di addestramento, che peggiora le prestazioni su dati nuovi. → 24

OWASP Top 10
:   Classifica delle categorie di rischio più importanti per le applicazioni web; l'edizione 2025 è guidata dal controllo degli accessi violato. → 18, 30

</div>

## !P

<div class="glossario" markdown="1">

Pacchetto
:   Unità di dati del livello di rete, con un'intestazione e un contenuto. → 7

Paginazione
:   Divisione della memoria in pagine di dimensione fissa, mappate su frame fisici tramite la tabella delle pagine. → 2

Passkey
:   Credenziale FIDO2 basata su una coppia di chiavi conservata nel dispositivo, resistente al phishing. → 28

Pass-the-hash
:   Tecnica che usa l'hash di una password rubato per autenticarsi senza conoscere la password. → 35

Patch
:   Aggiornamento che corregge un difetto o una vulnerabilità. → 26, 31

Penetration test
:   Verifica autorizzata della sicurezza di un sistema simulando gli attacchi di un avversario reale. → 32

Percentile
:   Valore sotto il quale cade una data percentuale delle osservazioni; il 99° percentile descrive la coda della latenza. → 23, 40

Phishing
:   Inganno via messaggio che spinge la vittima a fornire credenziali, aprire allegati o fare pagamenti. → 26

PKI
:   *Public Key Infrastructure*, insieme di autorità, certificati e regole che rendono affidabili le chiavi pubbliche. → 27

PLC
:   *Programmable Logic Controller*, calcolatore industriale che controlla macchine e impianti. → 37

Postmortem
:   Analisi scritta di un incidente, senza colpe, con linea temporale, cause e azioni di miglioramento. → 33, 40

Privilege escalation
:   Ottenimento di privilegi maggiori di quelli concessi, per esempio da utente ad amministratore. → 2, 35

Processo
:   Programma in esecuzione con il proprio spazio di indirizzi e le proprie risorse. → 2

Prompt injection
:   Attacco che inserisce istruzioni nei dati letti da un modello linguistico per fargli eseguire azioni non volute. → 24

Protocollo
:   Insieme di regole su formato e ordine dei messaggi scambiati tra due entità. → 6

Puntatore
:   Variabile che contiene un indirizzo di memoria. → 13

</div>

## !Q

<div class="glossario" markdown="1">

Qubit
:   Unità d'informazione quantistica, che può trovarsi in una sovrapposizione di 0 e 1. → 42

Query parametrizzata
:   Interrogazione SQL in cui i dati sono passati separatamente dal testo della query, difesa principale contro l'iniezione SQL. → 19, 30

</div>

## !R

<div class="glossario" markdown="1">

RAG
:   *Retrieval-Augmented Generation*, tecnica che fornisce a un modello linguistico documenti recuperati da una base di conoscenza. → 24

Ransomware
:   Malware che cifra o sottrae i dati e chiede un riscatto per restituirli o non pubblicarli. → 34

Red team, blue team
:   Squadra che simula gli attaccanti e squadra che difende; il purple team le fa collaborare. → 32, 33

Regressione
:   Modello statistico che stima una variabile numerica da altre; anche errore reintrodotto da una modifica al codice. → 23, 39

Rete neurale
:   Modello di apprendimento formato da strati di unità con pesi addestrati con la discesa del gradiente. → 24

Ricorsione
:   Definizione di una funzione in termini di sé stessa su casi più piccoli. → 3, 4

Ridondanza modulare tripla (TMR)
:   Tre copie di un componente con voto a maggioranza, che tollerano il guasto di una copia. → 41

Rischio
:   Combinazione della probabilità di un evento dannoso e del suo impatto. → 26

Routing
:   Scelta del percorso dei pacchetti tra le reti, con rotte statiche o protocolli come OSPF e BGP. → 7

RPO e RTO
:   Quantità massima di dati che si accetta di perdere e tempo massimo per tornare operativi dopo un guasto. → 26, 40

RSA
:   Algoritmo a chiave pubblica basato sulla difficoltà di fattorizzare grandi interi; vulnerabile all'algoritmo di Shor. → 27, 42

</div>

## !S

<div class="glossario" markdown="1">

Sale (salt)
:   Valore casuale aggiunto a una password prima dell'hash, perché password uguali producano impronte diverse. → 27, 28

Sandbox
:   Ambiente isolato in cui si esegue codice non fidato limitandone gli effetti. → 34

SBOM
:   *Software Bill of Materials*, elenco dei componenti e delle dipendenze di un software. → 36

SCADA
:   Sistemi di supervisione e acquisizione dati che controllano impianti distribuiti. → 37

Secure Boot
:   Avvio in cui ogni componente verifica la firma del successivo prima di eseguirlo. → 2, 37

Segmentazione
:   Divisione di una rete in zone separate con regole di comunicazione controllate. → 29

Sezione critica
:   Parte di codice che accede a dati condivisi e non deve essere eseguita da più thread insieme. → 2

SIEM
:   *Security Information and Event Management*, sistema che raccoglie e correla i registri per rilevare gli incidenti. → 33

Sistema operativo
:   Software che gestisce le risorse del calcolatore e offre servizi ai programmi. → 2

SLI, SLO, SLA
:   Indicatore, obiettivo e accordo contrattuale sul livello di un servizio. → 40

SOC
:   *Security Operations Center*, struttura che sorveglia continuamente la sicurezza di un'organizzazione. → 33

Socket
:   Estremità di una comunicazione di rete, identificata da indirizzo e porta. → 8

Sovrapposizione
:   Stato quantistico combinazione di più stati di base, con ampiezze complesse. → 42

Spoofing
:   Falsificazione dell'identità di un mittente: indirizzo IP, MAC, posta elettronica, segnale GNSS. → 6, 29, 41

SQL
:   *Structured Query Language*, linguaggio per definire, interrogare e modificare basi di dati relazionali. → 19

SRE
:   *Site Reliability Engineering*, disciplina che gestisce l'esercizio dei sistemi con metodi dell'ingegneria del software. → 40

SSRF
:   *Server-Side Request Forgery*, vulnerabilità che fa eseguire al server richieste verso destinazioni scelte dall'attaccante. → 30

Stack
:   Struttura dati LIFO; anche area di memoria che contiene i record di attivazione delle funzioni. → 2, 4, 21

STRIDE
:   Classificazione delle minacce: spoofing, manomissione, ripudio, divulgazione, negazione del servizio, elevazione dei privilegi. → 26

Supply chain attack
:   Attacco che compromette un fornitore o una dipendenza per raggiungere i suoi clienti. → 36

</div>

## !T

<div class="glossario" markdown="1">

Tabella hash
:   Struttura dati che associa chiavi a valori con accesso medio in tempo costante. → 4

TCP e UDP
:   Protocolli di trasporto: affidabile e orientato alla connessione il primo, senza connessione il secondo. → 8

Test unitario
:   Test automatico di una singola unità di codice isolata. → 39

Thread
:   Flusso di esecuzione all'interno di un processo, che ne condivide la memoria. → 2

Threat hunting
:   Ricerca proattiva di attività malevole non ancora rilevate, guidata da ipotesi. → 33

Threat intelligence
:   Informazioni su attaccanti, tecniche e indicatori, usate per prevenire e rilevare. → 33

TLS
:   *Transport Layer Security*, protocollo che protegge le comunicazioni con cifratura, integrità e autenticazione. → 27

Token
:   Unità minima di un testo per un compilatore o un modello linguistico; anche credenziale temporanea di accesso. → 5, 24, 28

TOCTOU
:   *Time Of Check to Time Of Use*, condizione di gara tra il controllo di una risorsa e il suo uso. → 31

Transazione
:   Insieme di operazioni su una base di dati eseguite in modo atomico, coerente, isolato e durevole (ACID). → 19

Transformer
:   Architettura di rete neurale basata sull'attenzione, alla base dei modelli linguistici moderni. → 24

Trojan
:   Malware che si presenta come programma legittimo. → 34

</div>

## !U

<div class="glossario" markdown="1">

Unicode e UTF-8
:   Standard che assegna un numero a ogni carattere e codifica a lunghezza variabile compatibile con ASCII. → 1

URL
:   Indirizzo di una risorsa nel Web, composto da schema, host, percorso, parametri e frammento. → 17

</div>

## !V

<div class="glossario" markdown="1">

Variabile
:   Nome associato a un valore in memoria. → 11

Virgola mobile
:   Rappresentazione dei numeri reali con segno, esponente e mantissa, secondo lo standard IEEE 754. → 1

VLAN
:   Rete locale virtuale che separa logicamente il traffico su uno stesso switch. → 6, 9

VPN
:   Rete privata virtuale che crea un tunnel cifrato attraverso una rete pubblica. → 29

Vulnerabilità
:   Debolezza di un sistema che una minaccia può sfruttare. → 26, 31

</div>

## !W

<div class="glossario" markdown="1">

WAF
:   *Web Application Firewall*, filtro che analizza le richieste HTTP per bloccare gli attacchi alle applicazioni. → 30

WCET
:   *Worst-Case Execution Time*, tempo massimo di esecuzione di un compito, da garantire nei sistemi in tempo reale. → 41

Wi-Fi
:   Reti locali senza fili basate sugli standard IEEE 802.11, protette con WPA2 o WPA3. → 9

Worm
:   Malware che si propaga da solo attraverso la rete. → 34

</div>

## !X

<div class="glossario" markdown="1">

XSS
:   *Cross-Site Scripting*, iniezione di script in una pagina vista da altri utenti. → 30

</div>

## !Y

<div class="glossario" markdown="1">

YARA
:   Linguaggio di regole per riconoscere i malware in base a stringhe e strutture dei file. → 34

</div>

## !Z

<div class="glossario" markdown="1">

Zero-day
:   Vulnerabilità sfruttata prima che il produttore la conosca o abbia rilasciato una correzione. → 31

Zero Trust
:   Modello di sicurezza in cui nessun accesso è fidato per la sola posizione in rete: ogni richiesta è verificata. → 9, 28

</div>

