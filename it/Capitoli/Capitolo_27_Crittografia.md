<p class="lead">Ogni volta che si apre una pagina HTTPS, si invia un messaggio su WhatsApp, si paga con il telefono, si firma un documento con lo SPID o si aggiorna il sistema operativo, decine di algoritmi crittografici lavorano senza che nessuno se ne accorga. La crittografia è la tecnologia che permette di proteggere riservatezza, integrità e autenticità delle informazioni anche quando viaggiano su reti controllate da altri e sono conservate su dispositivi che possono essere rubati. Questo capitolo ne presenta i fondamenti con l'occhio di chi deve usarla bene: i cifrari simmetrici e le loro modalità, le funzioni hash, la crittografia a chiave pubblica, le firme digitali, i certificati e il protocollo TLS. Ma la crittografia si rompe raramente nella matematica e spessissimo nell'uso: chiavi riusate, nonce ripetuti, numeri casuali prevedibili, confronti che rivelano informazioni attraverso il tempo. Per questo il capitolo dedica ampio spazio agli errori, ai canali laterali e alla transizione verso la crittografia resistente ai computer quantistici.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - descrivere il modello della crittografia moderna, i livelli di sicurezza e il ruolo della casualità;
    - usare correttamente AES e ChaCha20, scegliendo la modalità operativa e gestendo i nonce;
    - spiegare le proprietà delle funzioni hash, la differenza tra hash, MAC e derivazione di chiavi, e come si conservano le password;
    - illustrare lo scambio di Diffie-Hellman, RSA e le curve ellittiche, la cifratura ibrida e le firme digitali;
    - spiegare come funzionano i certificati X.509, le autorità di certificazione e la Certificate Transparency;
    - descrivere l'handshake di TLS 1.3, HSTS e i principali attacchi storici a TLS;
    - riconoscere gli attacchi a canale laterale e gli errori di implementazione più comuni;
    - spiegare la minaccia dei computer quantistici e i nuovi standard post-quantistici.

## Concetti e storia

### Dai cifrari classici a Enigma

Per quasi tutta la storia la crittografia è stata un'arte riservata a diplomatici e militari. Giulio Cesare, secondo Svetonio, scriveva i messaggi riservati spostando ogni lettera di tre posizioni nell'alfabeto: un **cifrario a sostituzione** con sole 25 chiavi possibili, che si rompe provandole tutte. Anche la sostituzione con un alfabeto mescolato a caso, con 26! ≈ 4 × 10<sup>26</sup> chiavi, è debole: nel IX secolo il filosofo arabo al-Kindi descrisse l'**analisi delle frequenze**, che riconosce le lettere cifrate dalla loro frequenza nella lingua, e una pagina di testo basta a romperla.

Gli italiani ebbero un ruolo centrale nella crittografia del Rinascimento. Leon Battista Alberti, nel 1467, inventò il disco cifrante e la **sostituzione polialfabetica**, in cui l'alfabeto cifrante cambia durante il messaggio e appiattisce le frequenze; Giovan Battista Bellaso, nel 1553, la rese pratica con una parola chiave, in un sistema che la storia ha attribuito al francese Blaise de Vigenère. Il **cifrario di Vigenère** fu considerato "indecifrabile" per tre secoli, finché Charles Babbage e Friedrich Kasiski, verso la metà dell'Ottocento, mostrarono come ricavare la lunghezza della chiave dalle ripetizioni nel testo cifrato.

Nel Novecento la crittografia divenne meccanica. La macchina tedesca **Enigma**, con i suoi rotori che cambiavano la sostituzione a ogni lettera, aveva un numero di configurazioni astronomico. Fu rotta prima dai matematici polacchi guidati da Marian Rejewski, nel 1932, e poi, durante la Seconda guerra mondiale, dal gruppo di Bletchley Park in cui lavorava Alan Turing, con macchine elettromeccaniche (le *bombe*) che sfruttavano debolezze del sistema e, soprattutto, errori degli operatori: messaggi che iniziavano sempre con le stesse parole, chiavi scelte con poca fantasia. È una lezione che vale ancora: i sistemi crittografici cadono più spesso per il modo in cui vengono usati che per la loro matematica.

### Il modello moderno

La crittografia moderna nasce con l'articolo "Communication Theory of Secrecy Systems" pubblicato da Claude Shannon nel 1949, che la fondò sulla teoria dell'informazione, e con l'avvento dei calcolatori. I suoi principi sono:

- il **principio di Kerckhoffs** (1883): la sicurezza deve dipendere solo dalla segretezza della chiave, non dell'algoritmo. Gli algoritmi moderni sono pubblici, studiati per anni dalla comunità scientifica e standardizzati; un algoritmo segreto è un algoritmo che nessuno ha potuto analizzare (capitolo 26);
- la distinzione tra **sicurezza incondizionata** e **sicurezza computazionale**. Il **cifrario di Vernam** (*one-time pad*), che combina il messaggio con una chiave casuale lunga quanto il messaggio e usata una sola volta, è perfettamente sicuro, come dimostrò Shannon: il testo cifrato non contiene alcuna informazione sul testo in chiaro. Ma richiede chiavi enormi da scambiare in anticipo, e si usa solo in casi estremi. Tutti gli altri sistemi sono sicuri in senso computazionale: romperli è possibile in teoria, ma richiederebbe una quantità di calcolo irraggiungibile;
- il **livello di sicurezza**, misurato in bit: un sistema offre *n* bit di sicurezza se l'attacco migliore richiede circa 2<sup>n</sup> operazioni. Oggi 112 bit sono il minimo accettabile e 128 bit lo standard: 2<sup>128</sup> operazioni sono fuori dalla portata di qualsiasi calcolatore classico immaginabile, anche usando tutta l'energia del Sole.

Gli attacchi si classificano in base a ciò che l'attaccante conosce: solo testi cifrati, coppie di testi in chiaro e cifrati, testi in chiaro scelti da lui e cifrati dal sistema, o testi cifrati scelti e decifrati dal sistema. Un cifrario moderno deve resistere a tutti questi modelli: deve essere **indistinguibile**, cioè un attaccante non deve riuscire a capire nemmeno quale tra due messaggi scelti da lui corrisponda a un testo cifrato.

<figure>
<img src="fig/c27_chiavi.svg" alt="">
<figcaption>Figura – Crittografia simmetrica e asimmetrica: nella prima mittente e destinatario condividono la stessa chiave segreta; nella seconda chiunque cifra con la chiave pubblica del destinatario, e solo lui decifra con la propria chiave privata.</figcaption>
</figure>

### La casualità

Ogni sistema crittografico ha bisogno di numeri casuali imprevedibili: per le chiavi, i nonce, i sali delle password, i token di sessione. I generatori di numeri pseudocasuali delle librerie standard, come il Mersenne Twister di Python o `Math.random` di JavaScript, sono progettati per la statistica e le simulazioni, non per la sicurezza: osservandone qualche centinaio di uscite se ne ricostruisce lo stato e si prevedono tutte le successive (capitolo 12). Servono generatori **crittograficamente sicuri** (CSPRNG), alimentati dall'entropia raccolta dal sistema operativo: `getrandom` e `/dev/urandom` su Linux, `BCryptGenRandom` su Windows, e nei linguaggi `secrets` in Python, `crypto.getRandomValues` nel browser, `SecureRandom` in Java, `RandomNumberGenerator` in .NET.

Gli errori nella casualità sono tra i più devastanti, perché rendono inutile qualsiasi algoritmo. Nel 2008 si scoprì che una modifica introdotta due anni prima nel pacchetto OpenSSL di Debian, per eliminare un avviso di uno strumento di analisi, aveva ridotto l'entropia delle chiavi al solo identificativo del processo: su Debian e Ubuntu erano state generate solo 32 768 chiavi SSH e TLS diverse, tutte calcolabili in anticipo. Nel 2010 il gruppo fail0verflow estrasse la chiave privata con cui Sony firmava il software della PlayStation 3, perché la firma ECDSA usava sempre lo stesso numero "casuale": con due firme e un po' di algebra la chiave si ricava immediatamente.

## Crittografia simmetrica

### Cifrari a blocchi e AES

Un **cifrario a blocchi** trasforma un blocco di testo di lunghezza fissa in un blocco cifrato della stessa lunghezza, sotto il controllo di una chiave; idealmente si comporta come una permutazione scelta a caso tra tutte quelle possibili, diversa per ogni chiave. Il primo standard pubblico fu il **DES** (*Data Encryption Standard*), sviluppato da IBM e adottato dal governo statunitense nel 1977, con blocchi di 64 bit e chiavi di 56. La sua struttura resistette bene agli attacchi analitici, ma la chiave era troppo corta: nel 1998 la Electronic Frontier Foundation costruì con 250 000 dollari una macchina, *Deep Crack*, che la trovava per forza bruta in pochi giorni. Il **triplo DES**, che applica il DES tre volte, ne prolungò la vita fino alla dismissione definitiva nel 2023.

Nel 1997 il NIST indisse un concorso pubblico internazionale per il successore. Tra quindici candidati vinse, nel 2000, **Rijndael**, dei crittografi belgi Joan Daemen e Vincent Rijmen, standardizzato nel 2001 come **AES** (*Advanced Encryption Standard*). AES cifra blocchi di 128 bit con chiavi di 128, 192 o 256 bit, applicando rispettivamente 10, 12 o 14 *round*, ciascuno composto da quattro trasformazioni: una sostituzione non lineare di ogni byte (la *S-box*), uno scorrimento delle righe e un mescolamento delle colonne di una matrice 4 × 4 di byte, e la combinazione con una chiave di round derivata da quella principale. Le prime due fasi realizzano la **confusione** e la **diffusione** di Shannon: ogni bit del cifrato dipende in modo complesso da tutti i bit della chiave e del testo, e cambiare un solo bit del testo ne cambia in media metà nel cifrato. Dopo venticinque anni di analisi non esiste alcun attacco pratico contro AES, e i processori moderni lo eseguono con istruzioni dedicate (AES-NI su x86, le estensioni crittografiche su ARM) a velocità di diversi gigabyte al secondo.

### Le modalità operative

AES cifra un blocco di 16 byte; per cifrare un messaggio di lunghezza qualsiasi serve una **modalità operativa**, e la scelta della modalità è importante quanto quella del cifrario.

- **ECB** (*Electronic Codebook*) cifra ogni blocco separatamente con la stessa chiave. È la modalità più semplice e quella da non usare mai: blocchi in chiaro uguali producono blocchi cifrati uguali, e la struttura dei dati traspare nel cifrato. La figura mostra l'effetto su un'immagine.
- **CBC** (*Cipher Block Chaining*) combina con uno XOR ogni blocco in chiaro con il blocco cifrato precedente, partendo da un **vettore di inizializzazione** (IV) casuale. Nasconde le ripetizioni, ma è sequenziale in cifratura, richiede il riempimento (*padding*) dell'ultimo blocco ed è vulnerabile, se non è autenticata, agli attacchi **padding oracle**: un server che risponde in modo diverso a un riempimento sbagliato permette di decifrare qualsiasi messaggio, un byte alla volta (Vaudenay, 2002).
- **CTR** (*Counter*) cifra un contatore, formato da un **nonce** unico e da un numero di blocco, e combina il risultato con il testo con uno XOR: AES diventa un generatore di flusso di chiave. I blocchi sono indipendenti e si elaborano in parallelo, non serve riempimento, ma il nonce non deve **mai** ripetersi con la stessa chiave.

<figure>
<img src="fig/c27_ecb.svg" alt="">
<figcaption>Figura – La stessa immagine, i cui pixel sono stati cifrati con AES-256 e la stessa chiave in modalità ECB e CTR (dal laboratorio del capitolo). In ECB le zone uniformi producono blocchi cifrati identici e la forma resta visibile; in CTR il risultato è indistinguibile da rumore.</figcaption>
</figure>

<figure>
<img src="fig/c27_modi.svg" alt="">
<figcaption>Figura – Le modalità CBC e CTR. In CBC ogni blocco dipende dal cifrato precedente, a partire da un vettore di inizializzazione casuale; in CTR AES cifra un contatore e produce un flusso di chiave combinato con il testo, con blocchi indipendenti.</figcaption>
</figure>

### La cifratura autenticata

Nessuna delle modalità precedenti protegge l'**integrità**: un attaccante può modificare il cifrato e, con CTR, cambiare un bit del cifrato significa cambiare esattamente lo stesso bit del testo in chiaro, per esempio trasformando un importo o un voto senza conoscere la chiave. Per decenni si è dovuto combinare a mano la cifratura con un codice di autenticazione (un MAC, vedi oltre), e l'ordine sbagliato delle due operazioni ha prodotto molte vulnerabilità; la combinazione corretta è *encrypt-then-MAC*, che autentica il cifrato.

Oggi si usano direttamente le modalità di **cifratura autenticata con dati associati** (AEAD), che garantiscono insieme riservatezza e integrità e permettono di proteggere anche dati che restano in chiaro, come un'intestazione o un identificativo (i *dati associati*). Le due più diffuse sono **AES-GCM** (*Galois/Counter Mode*), che combina CTR con un'autenticazione basata sulla moltiplicazione in un campo finito, accelerata in hardware, e **ChaCha20-Poly1305**, progettato da Daniel Bernstein, che usa solo addizioni, rotazioni e XOR ed è veloce anche sui processori senza istruzioni AES, come molti telefoni e microcontrollori. Entrambe aggiungono al messaggio un'**etichetta di autenticazione** (*tag*) di 16 byte, e la decifratura fallisce se un solo bit del cifrato, del tag o dei dati associati è stato modificato.

Il prezzo di queste modalità è un requisito assoluto: **la coppia chiave e nonce non deve mai ripetersi**. Con un nonce ripetuto, lo XOR dei due cifrati è uguale allo XOR dei due testi in chiaro, e chi conosce o indovina uno dei due messaggi ricava l'altro, come mostra il laboratorio; con GCM, inoltre, l'attaccante ricava la chiave di autenticazione e può falsificare messaggi a piacere. Con nonce casuali di 96 bit, una chiave non dovrebbe cifrare più di 2<sup>32</sup> messaggi; per volumi maggiori si usano contatori gestiti con cura, si ruotano le chiavi o si adottano varianti resistenti al riuso come AES-GCM-SIV.

## Funzioni hash e autenticazione dei messaggi

### Le funzioni hash crittografiche

Una **funzione hash crittografica** trasforma un messaggio di lunghezza qualsiasi in un'impronta (*digest*) di lunghezza fissa, per esempio 256 bit, in modo deterministico ed efficiente. Per essere utile alla sicurezza deve avere tre proprietà:

- **resistenza alla preimmagine**: data un'impronta, è impossibile in pratica trovare un messaggio che la produca;
- **resistenza alla seconda preimmagine**: dato un messaggio, è impossibile trovarne un altro con la stessa impronta;
- **resistenza alle collisioni**: è impossibile trovare due messaggi qualsiasi con la stessa impronta.

L'ultima proprietà è la più fragile a causa del **paradosso del compleanno**: in un gruppo di 23 persone è più probabile che no che due compiano gli anni lo stesso giorno, e in generale con impronte di *n* bit una collisione si trova dopo circa 2<sup>n/2</sup> tentativi. Un hash di 256 bit offre quindi 128 bit di sicurezza contro le collisioni. Le funzioni hash si usano per verificare l'integrità dei file scaricati, nelle firme digitali (si firma l'impronta, non il documento), nei sistemi di controllo di versione come Git, nelle blockchain, nella deduplicazione dei dati e nei codici di autenticazione.

| Funzione | Anno | Impronta | Stato |
|---|---|---|---|
| MD5 | 1991 | 128 bit | rotta: collisioni in pochi secondi dal 2004 |
| SHA-1 | 1995 | 160 bit | rotta: prima collisione pubblica nel 2017 (SHAttered) |
| SHA-256, SHA-512 (SHA-2) | 2001 | 256, 512 bit | sicure, le più usate |
| SHA3-256 (Keccak) | 2015 | 256 bit | sicura, struttura diversa da SHA-2 |
| BLAKE2, BLAKE3 | 2012, 2020 | variabile | sicure, molto veloci |

Le collisioni non sono un problema teorico. Nel 2012 il malware di spionaggio **Flame** si diffuse sui computer iraniani travestito da aggiornamento di Windows, firmato con un certificato falso ottenuto calcolando una collisione MD5 con un certificato legittimo di Microsoft. Nel 2017 Google e il CWI di Amsterdam pubblicarono due file PDF diversi con la stessa impronta SHA-1, dopo un calcolo equivalente a 6500 anni di CPU: i browser e Git hanno poi abbandonato SHA-1.

### MAC e HMAC

Un **codice di autenticazione del messaggio** (MAC) è un'impronta che dipende anche da una chiave segreta: chi conosce la chiave può calcolarlo e verificarlo, chi non la conosce non può produrre un MAC valido per un messaggio modificato. Garantisce integrità e autenticità tra due parti che condividono la chiave, ma non il non ripudio, perché entrambe potrebbero averlo calcolato.

Costruire un MAC con un hash nel modo apparentemente ovvio, `SHA-256(chiave ‖ messaggio)`, è un errore: le funzioni della famiglia SHA-2 sono vulnerabili all'**estensione della lunghezza**, e chi conosce l'impronta di un messaggio può calcolare quella del messaggio con dati aggiunti in fondo, senza conoscere la chiave. Lo standard corretto è **HMAC** (1996), che applica l'hash due volte con la chiave combinata con due costanti diverse, ed è sicuro con qualsiasi funzione hash robusta. HMAC-SHA256 si usa nei token JWT, nelle API dei servizi cloud per firmare le richieste, nei codici OTP delle app di autenticazione (capitolo 28) e nel laboratorio del capitolo 12 per firmare un manifesto. La verifica di un MAC deve avvenire con un confronto **a tempo costante**, per le ragioni spiegate nella sezione sui canali laterali.

### Derivare chiavi e proteggere le password

Le chiavi crittografiche devono essere sequenze di bit uniformemente casuali. Quando si parte da un segreto con buona entropia ma struttura non uniforme, come il risultato di uno scambio Diffie-Hellman, si usa una **funzione di derivazione delle chiavi** (KDF) come **HKDF**, basata su HMAC, che ne estrae chiavi indipendenti per scopi diversi: una per cifrare in un verso, una nell'altro, una per autenticare.

Le **password** sono un caso diverso: hanno poca entropia, e un attaccante che ha rubato il database delle impronte può provare miliardi di password al secondo con le schede grafiche se l'hash è veloce come SHA-256. Per conservarle si usano funzioni **lente per progetto** e **con sale**: il **sale** (*salt*) è un valore casuale diverso per ogni utente, memorizzato con l'impronta, che rende inutili le tabelle precalcolate e impedisce di attaccare tutti gli utenti insieme; la lentezza, regolabile, moltiplica il costo di ogni tentativo. Le funzioni raccomandate sono **Argon2id**, vincitrice nel 2015 della Password Hashing Competition, che richiede anche molta memoria e ostacola così l'hardware specializzato, **scrypt**, **bcrypt** e, dove servono algoritmi approvati dal NIST, **PBKDF2** con molte iterazioni. Il capitolo 28 riprende il tema con la gestione delle identità.

## La crittografia a chiave pubblica

### Il problema della distribuzione delle chiavi e Diffie-Hellman

La crittografia simmetrica ha un problema di fondo: le due parti devono condividere la chiave prima di comunicare. Con *n* persone che vogliono parlare a coppie servono *n*(*n* − 1)/2 chiavi, scambiate in modo sicuro, e sul web nessun utente ha mai incontrato il server della propria banca. Nel 1976 Whitfield Diffie e Martin Hellman, dell'Università di Stanford, pubblicarono l'articolo "New Directions in Cryptography", che proponeva una soluzione rivoluzionaria: due parti possono accordarsi su un segreto comune comunicando solo su un canale pubblico, che chiunque può ascoltare. Si scoprì in seguito che i crittografi del servizio di intelligence britannico GCHQ, James Ellis, Clifford Cocks e Malcolm Williamson, ci erano arrivati qualche anno prima, ma il loro lavoro era rimasto segreto fino al 1997.

Lo **scambio di Diffie-Hellman** si basa sull'aritmetica modulare (capitolo 3). Le parti fissano pubblicamente un numero primo grande *p* e un generatore *g*. Alice sceglie un segreto *a* e invia *A* = *g*<sup>*a*</sup> mod *p*; Bob sceglie un segreto *b* e invia *B* = *g*<sup>*b*</sup> mod *p*. Alice calcola *B*<sup>*a*</sup> e Bob *A*<sup>*b*</sup>: entrambi ottengono *g*<sup>*ab*</sup> mod *p*. Chi ascolta conosce *p*, *g*, *A* e *B*, ma per ricavare il segreto dovrebbe risolvere il **problema del logaritmo discreto**, cioè trovare *a* da *g*<sup>*a*</sup> mod *p*, per cui non si conoscono algoritmi efficienti quando *p* ha migliaia di bit.

<figure>
<img src="fig/c27_dh.svg" alt="">
<figcaption>Figura – Lo scambio di Diffie-Hellman con numeri piccoli (p = 23, g = 5): Alice e Bob si scambiano solo A e B sul canale pubblico e ottengono la stessa chiave, 18. Con numeri reali, di migliaia di bit, chi ascolta non può ricavarla.</figcaption>
</figure>

Diffie-Hellman da solo non autentica le parti: un attaccante in mezzo al canale (*man in the middle*) può eseguire due scambi separati, uno con Alice e uno con Bob, e leggere tutto ciò che passa. Per questo nei protocolli reali lo scambio è sempre **autenticato**, di solito con una firma digitale del server garantita da un certificato. Se le chiavi dello scambio sono nuove per ogni sessione (*ephemeral*, la E di DHE ed ECDHE) e vengono distrutte alla fine, il protocollo ha la **segretezza in avanti** (*forward secrecy*): chi un giorno ruberà la chiave privata del server non potrà decifrare le comunicazioni registrate in passato.

### RSA

Nel 1977 Ron Rivest, Adi Shamir e Leonard Adleman, del MIT, inventarono il primo sistema che permette sia di cifrare sia di firmare con una coppia di chiavi. In **RSA** la chiave pubblica è formata da un modulo *n* = *p* · *q*, prodotto di due primi grandi e segreti, e da un esponente *e* (quasi sempre 65537); la chiave privata è l'esponente *d* tale che *e* · *d* ≡ 1 modulo (*p* − 1)(*q* − 1), calcolato con l'algoritmo di Euclide esteso. Si cifra con *c* = *m*<sup>*e*</sup> mod *n* e si decifra con *m* = *c*<sup>*d*</sup> mod *n*; per firmare si usa la chiave privata e per verificare quella pubblica. La sicurezza dipende dalla difficoltà di **fattorizzare** *n*: chi trova *p* e *q* calcola subito *d*. Il record pubblico di fattorizzazione è un modulo di 829 bit, ottenuto nel 2020; oggi si usano moduli di almeno 2048 bit, e 3072 per i 128 bit di sicurezza.

L'RSA "da manuale" che si trova nelle formule non va mai usato così com'è. È **deterministico**: lo stesso messaggio produce sempre lo stesso cifrato, e chi sospetta che un voto sia "sì" o "no" può cifrare entrambi e confrontare. È **malleabile**: moltiplicando un cifrato per 2<sup>*e*</sup> mod *n* si ottiene il cifrato del doppio del messaggio, senza conoscere la chiave. Il laboratorio mostra entrambi i difetti. Nella pratica si usano schemi di riempimento casuale e verificato: **OAEP** per la cifratura e **PSS** per le firme. Il vecchio riempimento PKCS #1 v1.5 ha permesso dal 1998, con l'attacco di Bleichenbacher e le sue varianti (fino a ROBOT nel 2017), di decifrare messaggi interrogando un server che segnalava gli errori di riempimento.

### Le curve ellittiche

La **crittografia a curve ellittiche** (ECC), proposta indipendentemente da Neal Koblitz e Victor Miller nel 1985, sostituisce l'aritmetica modulare con le operazioni sui punti di una curva definita su un campo finito. Il problema difficile è l'analogo del logaritmo discreto sui punti della curva, per cui non si conoscono attacchi migliori della forza bruta "intelligente": per questo bastano chiavi molto più corte, con calcoli più veloci e messaggi più piccoli, preziosi su telefoni, smart card e dispositivi IoT.

| Livello di sicurezza | Simmetrica | RSA o DH | Curve ellittiche | Uso |
|---|---|---|---|---|
| 112 bit | 3DES (dismesso) | 2048 bit | 224 bit | minimo accettabile fino al 2030 |
| 128 bit | AES-128 | 3072 bit | 256 bit (P-256, X25519) | standard attuale |
| 192 bit | AES-192 | 7680 bit | 384 bit (P-384) | dati di lunghissima durata |
| 256 bit | AES-256 | 15 360 bit | 521 bit (P-521) | massima protezione |

Le curve più usate sono quelle standardizzate dal NIST (P-256, P-384) e quelle progettate da Daniel Bernstein: **Curve25519**, usata nello scambio di chiavi **X25519**, e la sua variante per le firme **Ed25519**, scelte per essere veloci e difficili da implementare male. Lo scambio **ECDHE** con X25519 e le firme **ECDSA** o Ed25519 sono oggi la norma in TLS, SSH, Signal, nei passaporti elettronici e nelle criptovalute. Le firme ECDSA hanno però un punto debole già visto nel caso della PlayStation 3: ogni firma richiede un numero casuale segreto, e ripeterlo, o generarlo anche solo leggermente prevedibile, rivela la chiave privata. Ed25519 e la variante deterministica di ECDSA (RFC 6979) lo derivano dal messaggio e dalla chiave, eliminando il problema.

### La cifratura ibrida

La crittografia asimmetrica è centinaia o migliaia di volte più lenta di quella simmetrica e può cifrare direttamente solo pochi byte. Nella pratica si usa quindi la **cifratura ibrida**: si genera una chiave simmetrica casuale, si cifrano i dati con AES-GCM o ChaCha20-Poly1305, e si cifra (o si concorda con uno scambio di chiavi) solo quella chiave con la crittografia asimmetrica. Il destinatario recupera prima la chiave simmetrica con la propria chiave privata e poi decifra i dati. Lo stesso schema, con il nome di **cifratura a busta** (*envelope encryption*), è usato dai servizi di gestione delle chiavi del cloud: i dati sono cifrati con chiavi di dati, e queste con una chiave principale che non lascia mai il modulo hardware del fornitore.

<figure>
<img src="fig/c27_ibrida.svg" alt="">
<figcaption>Figura – La cifratura ibrida: i dati, anche di grandi dimensioni, sono cifrati con una chiave simmetrica casuale; solo questa chiave è protetta con la crittografia asimmetrica, usando la chiave pubblica del destinatario.</figcaption>
</figure>

### Le firme digitali

Una **firma digitale** si ottiene calcolando l'impronta del documento e trasformandola con la chiave privata del firmatario; chiunque possieda la chiave pubblica può verificare che la firma corrisponda al documento. A differenza di un MAC, la firma può essere prodotta solo dal possessore della chiave privata, e garantisce quindi anche il **non ripudio**: è il fondamento delle firme legali, degli aggiornamenti software firmati, dei certificati e delle transazioni delle criptovalute.

<figure>
<img src="fig/c27_firma.svg" alt="">
<figcaption>Figura – Firma e verifica: il mittente firma l'impronta SHA-256 del documento con la chiave privata; chiunque ricalcola l'impronta e la confronta con quella ricavata dalla firma con la chiave pubblica. Un solo bit modificato rende la firma non valida.</figcaption>
</figure>

Nell'Unione Europea il valore legale delle firme elettroniche è regolato dal **regolamento eIDAS** (n. 910/2014, aggiornato nel 2024 con l'introduzione del portafoglio europeo di identità digitale), che distingue tre livelli: la firma elettronica semplice, quella avanzata e la **firma elettronica qualificata**, basata su un certificato qualificato e su un dispositivo sicuro, che ha lo stesso valore della firma autografa in tutti gli stati membri. In Italia il Codice dell'amministrazione digitale chiama **firma digitale** la firma qualificata basata sulla crittografia asimmetrica; i formati più diffusi sono CAdES (i file `.p7m`) e PAdES (la firma inserita in un PDF). Le chiavi private risiedono in una smart card, in un token USB o in un modulo hardware del prestatore di servizi, che le usa solo dopo l'autenticazione del titolare (firma remota).

## Certificati e PKI

La crittografia a chiave pubblica sposta il problema: per cifrare per la banca o verificare la sua firma serve la sua chiave pubblica, ma come si sa che una chiave appartiene davvero alla banca e non a un attaccante? La risposta più diffusa è la **infrastruttura a chiave pubblica** (PKI): un'**autorità di certificazione** (CA) verifica l'identità del richiedente e firma un **certificato** che lega la chiave pubblica a un nome. I certificati seguono lo standard **X.509** e contengono il soggetto, l'emittente, la chiave pubblica, il periodo di validità, le estensioni (in particolare i **nomi alternativi** del soggetto, i domini per cui il certificato vale, e gli usi ammessi della chiave) e la firma della CA.

<figure>
<img src="fig/c27_pki.svg" alt="">
<figcaption>Figura – La catena di fiducia: la CA radice, presente nell'archivio dei certificati fidati del sistema o del browser, firma una CA intermedia, che firma il certificato del server. Il client verifica ogni firma della catena, il nome, le date e lo stato di revoca.</figcaption>
</figure>

Le CA radice sono poche decine, incluse nei sistemi operativi e nei browser dopo verifiche rigorose, e tengono le proprie chiavi offline in moduli hardware; i certificati dei server sono firmati da CA intermedie. Le regole comuni sono stabilite dal **CA/Browser Forum**, che riunisce autorità e produttori di browser. Un certificato compromesso si **revoca**, pubblicandolo in un elenco (CRL) o rispondendo alle interrogazioni di un servizio (OCSP); ma la revoca ha sempre funzionato male, perché i client, per non bloccarsi quando il servizio non risponde, spesso la ignorano. La tendenza è quindi ridurre la durata dei certificati: nell'aprile 2025 il CA/Browser Forum ha approvato una riduzione graduale della validità massima dagli attuali 398 giorni a 200 giorni dal marzo 2026, a 100 dal marzo 2027 e a 47 dal marzo 2029. Rinnovi così frequenti sono possibili solo con l'automazione, resa gratuita e universale da **Let's Encrypt**, avviata nel 2015 con il protocollo ACME, che oggi emette la maggior parte dei certificati del web.

!!! storia "DigiNotar e la Certificate Transparency"
    Nell'estate del 2011 un attaccante penetrò nei sistemi di DigiNotar, una CA olandese fidata da tutti i browser, ed emise più di cinquecento certificati falsi, tra cui uno per `*.google.com`. Il certificato fu usato per intercettare le connessioni HTTPS di circa trecentomila utenti iraniani verso Gmail; fu scoperto perché Chrome conteneva un elenco fisso delle chiavi attese per i servizi di Google e segnalò la discrepanza. I browser rimossero DigiNotar dagli elenchi fidati e l'azienda fallì in poche settimane. L'episodio mostrò il punto debole della PKI: qualsiasi CA può emettere un certificato per qualsiasi dominio. La risposta fu la **Certificate Transparency** (RFC 6962, 2013): ogni certificato deve essere registrato in registri pubblici, immodificabili e verificabili, prima di essere accettato dai browser. Chiunque può controllare quali certificati sono stati emessi per i propri domini, e un certificato fraudolento diventa visibile a tutti. I registri sono diventati anche una fonte preziosa per la ricognizione degli attaccanti e dei difensori (capitolo 32).

## Il protocollo TLS

### Dalle origini a TLS 1.3

**TLS** (*Transport Layer Security*) protegge la maggior parte delle comunicazioni su Internet: HTTPS, la posta (con STARTTLS e i protocolli sicuri), le VPN SSL, le API, i protocolli dell'IoT. Nacque come **SSL** in Netscape a metà degli anni Novanta; la versione 2.0 (1995) e la 3.0 (1996) furono seguite da TLS 1.0 (1999), 1.1 (2006), 1.2 (2008) e **1.3** (RFC 8446, 2018). Le versioni precedenti alla 1.2 sono state dichiarate obsolete nel 2021, dopo una lunga serie di attacchi che sfruttavano le loro debolezze: BEAST (2011) e Lucky Thirteen (2013) contro CBC, CRIME (2012) contro la compressione, POODLE (2014) contro SSL 3.0, FREAK e Logjam (2015) contro le chiavi "da esportazione" volutamente deboli imposte dalle leggi statunitensi degli anni Novanta. A questi si aggiunge Heartbleed (2014), un errore di implementazione di OpenSSL visto nel capitolo 13.

TLS 1.3 ha eliminato tutto ciò che era debole o superfluo: niente RSA come scambio di chiavi (che non offre segretezza in avanti), niente CBC, RC4, SHA-1, compressione e rinegoziazione. Restano solo cinque suite di cifratura, tutte AEAD, e lo scambio di chiavi è sempre effimero (ECDHE o DHE). L'handshake è stato riprogettato: richiede un solo viaggio di andata e ritorno (1-RTT) invece di due, e cifra quasi tutto, compreso il certificato del server, che nelle versioni precedenti viaggiava in chiaro.

<figure>
<img src="fig/c27_tls13.svg" alt="">
<figcaption>Figura – L'handshake di TLS 1.3: il client invia già la propria parte dello scambio di chiavi; il server risponde con la sua, e da quel momento tutto è cifrato, compresi il certificato e la firma con cui il server dimostra di possedere la chiave privata. Dopo un solo viaggio di andata e ritorno il client può inviare i dati.</figcaption>
</figure>

Il messaggio `CertificateVerify` è il cuore dell'autenticazione: il server firma con la chiave privata del certificato l'intera trascrizione dell'handshake, dimostrando di possederla e impedendo a chi sta in mezzo di sostituire i valori dello scambio. I messaggi `Finished` contengono un MAC della trascrizione, che protegge dai tentativi di indurre le parti a usare opzioni più deboli (*downgrade*). TLS 1.3 offre anche la ripresa delle sessioni con dati inviati già nel primo messaggio (**0-RTT**), più veloce ma esposta alla **ripetizione** (*replay*): un attaccante può reinviare quei dati, e per questo vanno usati solo per richieste che non cambiano nulla, come una lettura.

Nella **TLS reciproca** (mTLS) anche il client presenta un certificato, e il server lo verifica: è il modo standard di autenticare i servizi tra loro nelle architetture a microservizi e nelle reti zero trust (capitoli 10 e 26).

### HSTS e l'eliminazione di HTTP

TLS protegge una connessione solo se la connessione inizia con TLS. Nel 2009 Moxie Marlinspike presentò **sslstrip**, uno strumento che, da una posizione intermedia come un Wi-Fi pubblico, intercetta la prima richiesta HTTP non cifrata di un utente che digita `banca.example` nella barra degli indirizzi e impedisce il passaggio a HTTPS: l'utente vede il sito, ma in chiaro, e l'attaccante legge tutto. La difesa è **HSTS** (*HTTP Strict Transport Security*, RFC 6797): con l'intestazione `Strict-Transport-Security: max-age=63072000; includeSubDomains; preload` il server chiede al browser di usare solo HTTPS per quel dominio per il periodo indicato, di trasformare da sé ogni collegamento `http://` e di non permettere all'utente di ignorare gli errori del certificato. Resta scoperta la primissima visita, che si protegge iscrivendo il dominio nell'**elenco di precaricamento** (*preload list*) incluso nei browser. Oggi i browser segnalano come non sicure le pagine HTTP e tendono a tentare HTTPS per primo; i domini come `.app` e `.dev` sono interamente nell'elenco HSTS.

HSTS va accompagnato da altri accorgimenti: i cookie di sessione devono avere l'attributo `Secure`, perché non vengano mai inviati su una connessione in chiaro (capitolo 17); una pagina HTTPS non deve caricare script o immagini in HTTP (il *contenuto misto*, che i browser oggi bloccano); i reindirizzamenti da HTTP a HTTPS devono essere permanenti. Il **pinning** dei certificati, cioè l'elenco fisso delle chiavi attese per un servizio, è stato abbandonato nei browser perché un errore di configurazione rendeva il sito irraggiungibile per mesi, ma resta usato nelle app mobili per le proprie API (capitolo 22), dove l'aggiornamento delle chiavi è sotto il controllo dello sviluppatore.

## La crittografia nella pratica

### Canali laterali e attacchi all'implementazione

Un algoritmo sicuro sulla carta può essere attaccato attraverso il modo in cui viene eseguito. Gli **attacchi a canale laterale** (*side channel*) ricavano informazioni segrete dagli effetti fisici del calcolo invece che dai suoi ingressi e uscite.

- **Tempo**: nel 1996 Paul Kocher mostrò che il tempo impiegato da un'implementazione di RSA dipendeva dai bit della chiave privata, e che misurandolo si poteva ricostruirla. Lo stesso vale per un confronto che si ferma al primo byte diverso, come mostra il laboratorio: il tempo di risposta rivela quanti caratteri del token sono giusti. Gli attacchi a tempo funzionano anche attraverso la rete, con abbastanza misure.
- **Cache**: i tempi di accesso alla memoria rivelano quali indirizzi ha letto un altro processo sullo stesso processore. Le implementazioni di AES basate su tabelle sono state attaccate così dal 2005, e Spectre e Meltdown (2018) hanno mostrato come l'esecuzione speculativa amplifichi il problema (capitolo 31).
- **Consumo ed emissioni**: l'**analisi della potenza** (Kocher, Jaffe e Jun, 1999) ricava le chiavi delle smart card dal loro consumo istante per istante; anche le emissioni elettromagnetiche e perfino il suono dei componenti sono stati usati per estrarre chiavi RSA.
- **Guasti indotti**: provocare un errore di calcolo, con un picco di tensione, un impulso laser o una variazione del clock, può far emettere al dispositivo un risultato sbagliato da cui si ricava la chiave; una sola firma RSA errata calcolata con il metodo del teorema cinese del resto basta a fattorizzare il modulo (Boneh, DeMillo e Lipton, 1997).

La difesa principale è la **programmazione a tempo costante**: il codice che maneggia segreti non deve avere salti, accessi alla memoria o operazioni la cui durata dipenda dai segreti stessi. Per i confronti si usano funzioni dedicate (`hmac.compare_digest` in Python, `crypto.timingSafeEqual` in Node.js, `CRYPTO_memcmp` in OpenSSL); gli algoritmi moderni come ChaCha20 e X25519 sono progettati per essere facili da realizzare a tempo costante. Contro gli attacchi fisici le smart card e i moduli sicuri usano contromisure hardware: mascheramento dei valori intermedi, rumore, sensori di manomissione.

### Errori comuni e buone pratiche

La regola più importante della crittografia applicata è non inventare: né algoritmi, né protocolli, né implementazioni. Si usano librerie mature e di alto livello, progettate per rendere difficile sbagliare, come **libsodium**, **Tink** di Google o le interfacce di alto livello della libreria `cryptography` di Python, e i protocolli standard (TLS, SSH, Signal, age, le API dei sistemi operativi) invece di costruirne di nuovi.

| Errore | Conseguenza | Scelta corretta |
|---|---|---|
| modalità ECB, o CBC e CTR senza autenticazione | struttura visibile, manomissioni non rilevate | AEAD: AES-GCM o ChaCha20-Poly1305 |
| nonce o IV ripetuti con la stessa chiave | recupero dei testi, falsificazioni | nonce casuali o contatori gestiti, rotazione delle chiavi |
| `random` per chiavi, token e sali | valori prevedibili | CSPRNG del sistema (`secrets`, `getRandomValues`) |
| MD5, SHA-1 o SHA-256 semplice per le password | milioni di tentativi al secondo | Argon2id, scrypt o bcrypt con sale |
| `hash(chiave ‖ messaggio)` come MAC | estensione della lunghezza | HMAC |
| confronto con `==` di MAC e token | attacchi a tempo | confronto a tempo costante |
| RSA senza riempimento o con PKCS #1 v1.5 | malleabilità, oracoli di riempimento | RSA-OAEP e RSA-PSS, o meglio curve ellittiche |
| verifica dei certificati disattivata "per prova" | intercettazione di tutto il traffico | verifica sempre attiva, CA interne per i test |
| chiavi nel codice o nel repository | chiavi pubbliche per chiunque | gestori di segreti, KMS, HSM |

La **gestione delle chiavi** è spesso la parte più difficile. Le chiavi vanno generate con un buon generatore, conservate separate dai dati che proteggono, con accesso limitato e registrato, ruotate periodicamente e distrutte quando non servono più. Le chiavi più preziose, come quelle delle CA o delle firme del software, si custodiscono in **moduli di sicurezza hardware** (HSM) certificati, che eseguono le operazioni senza mai esportare la chiave; nei computer e nei telefoni lo stesso ruolo è svolto dal TPM, dal Secure Enclave di Apple e dagli ambienti di esecuzione fidati dei processori ARM. Nel cloud si usano i servizi di gestione delle chiavi (KMS) e i gestori di segreti, con la cifratura a busta vista sopra. È opportuno progettare i sistemi con **agilità crittografica**: la possibilità di sostituire un algoritmo senza riscrivere tutto, perché prima o poi ogni algoritmo andrà sostituito.

### La cifratura end-to-end

Nella **cifratura end-to-end** i messaggi sono cifrati sul dispositivo del mittente e decifrati solo su quello del destinatario: il server che li inoltra non può leggerli. Il **protocollo Signal**, sviluppato da Moxie Marlinspike e Trevor Perrin e adottato da Signal, WhatsApp (dal 2016) e molti altri servizi, combina uno scambio di chiavi iniziale con le chiavi pubbliche pubblicate dai dispositivi e un **doppio ingranaggio** (*double ratchet*) che deriva una nuova chiave per ogni messaggio. Ne derivano due proprietà preziose: la segretezza in avanti, perché chi ruba le chiavi di oggi non legge i messaggi di ieri, e la **sicurezza dopo la compromissione**, perché dopo pochi scambi le chiavi tornano sicure anche se un attaccante le aveva ottenute. La cifratura end-to-end protegge il contenuto, non i metadati (chi comunica con chi, quando, da dove), e non protegge da chi ha accesso al dispositivo sbloccato o da un'app compromessa.

### La crittografia post-quantistica

Nel 1994 il matematico Peter Shor dimostrò che un computer quantistico sufficientemente grande potrebbe fattorizzare i numeri e risolvere il logaritmo discreto, anche sulle curve ellittiche, in tempo polinomiale. Un simile calcolatore romperebbe RSA, Diffie-Hellman, ECDSA ed Ed25519, cioè tutta la crittografia a chiave pubblica usata oggi. La crittografia simmetrica e le funzioni hash sono molto meno esposte: l'algoritmo di Grover dimezza il livello di sicurezza, per cui basta usare AES-256 e hash di 256 bit o più. I computer quantistici attuali sono lontanissimi dalle dimensioni necessarie (capitolo 42), ma la minaccia è già concreta per una ragione precisa: un attaccante può **registrare oggi** comunicazioni cifrate e **decifrarle domani** (*harvest now, decrypt later*). Dati che devono restare riservati per decenni, come segreti di stato, dati sanitari o proprietà intellettuale, sono già a rischio.

Dopo un concorso pubblico avviato nel 2016, il NIST ha pubblicato nell'agosto 2024 i primi tre standard di **crittografia post-quantistica**, basati su problemi matematici che si ritengono difficili anche per i computer quantistici: **ML-KEM** (FIPS 203, derivato da Kyber), un meccanismo di incapsulamento delle chiavi basato sui reticoli; **ML-DSA** (FIPS 204, da Dilithium), una firma basata sui reticoli; e **SLH-DSA** (FIPS 205, da SPHINCS+), una firma basata solo sulle funzioni hash, più lenta ma con ipotesi di sicurezza minime. Nel marzo 2025 il NIST ha scelto anche HQC, basato sui codici correttori d'errore, come alternativa a ML-KEM. Secondo il piano di transizione proposto dal NIST nel 2024, RSA e le curve ellittiche saranno deprecati dopo il 2030, nelle configurazioni da 112 bit di sicurezza, e vietati del tutto dopo il 2035.

La migrazione è già iniziata, con un approccio **ibrido** che combina un algoritmo classico e uno post-quantistico, così che la connessione resti sicura finché almeno uno dei due resiste. I browser principali e reti come Cloudflare usano già, tra il 2024 e il 2025, lo scambio di chiavi ibrido X25519MLKEM768 in TLS 1.3; OpenSSH lo ha reso predefinito nel 2025; Signal e iMessage hanno aggiornato i propri protocolli. Le chiavi e le firme post-quantistiche sono però molto più grandi (una chiave pubblica ML-KEM-768 occupa 1184 byte, contro i 32 di X25519), e la sostituzione dei certificati e delle firme in tutta l'infrastruttura richiederà anni: è il motivo per cui l'agilità crittografica è diventata un requisito di progetto.

## !Riepilogo

- La crittografia moderna segue il principio di Kerckhoffs: algoritmi pubblici e chiavi segrete. La sicurezza è computazionale e si misura in bit; 128 bit sono lo standard.
- La casualità è un requisito di sicurezza: chiavi, nonce, sali e token richiedono generatori crittograficamente sicuri.
- AES è il cifrario a blocchi standard; la modalità conta quanto il cifrario: ECB non si usa mai, CBC e CTR non proteggono l'integrità, le modalità AEAD come AES-GCM e ChaCha20-Poly1305 garantiscono riservatezza e integrità, a patto di non ripetere mai la coppia chiave e nonce.
- Le funzioni hash crittografiche resistono a preimmagini, seconde preimmagini e collisioni; per il paradosso del compleanno un hash di *n* bit offre *n*/2 bit contro le collisioni. MD5 e SHA-1 sono rotte, SHA-2, SHA-3 e BLAKE sono sicure.
- HMAC autentica i messaggi con una chiave condivisa; HKDF deriva chiavi; le password si conservano con funzioni lente e con sale come Argon2id.
- Diffie-Hellman permette di concordare un segreto su un canale pubblico, ma va autenticato; le chiavi effimere danno la segretezza in avanti. RSA si basa sulla fattorizzazione e va usato con OAEP e PSS; le curve ellittiche offrono la stessa sicurezza con chiavi molto più corte.
- La cifratura ibrida combina la velocità della crittografia simmetrica con la distribuzione delle chiavi di quella asimmetrica; le firme digitali garantiscono integrità, autenticità e non ripudio, e in Europa hanno valore legale secondo eIDAS.
- La PKI lega le chiavi pubbliche ai nomi con certificati X.509 firmati dalle CA; la Certificate Transparency rende pubblici tutti i certificati emessi, e la durata dei certificati scenderà a 47 giorni entro il 2029.
- TLS 1.3 ha un handshake 1-RTT, solo scambi di chiavi effimeri e cifrari AEAD, e cifra anche il certificato; HSTS impedisce il ritorno a HTTP.
- Gli attacchi a canale laterale sfruttano tempo, cache, consumo e guasti; il codice che tratta segreti deve essere a tempo costante. Non si inventano algoritmi né protocolli, si usano librerie di alto livello e si gestiscono le chiavi con HSM e KMS.
- I computer quantistici romperebbero la crittografia a chiave pubblica attuale; i nuovi standard ML-KEM, ML-DSA e SLH-DSA sono già in uso in modalità ibrida, per difendersi dal "registra oggi, decifra domani".

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Un'azienda propone un algoritmo di cifratura proprietario e segreto, "più sicuro perché nessuno lo conosce". Spiega perché, secondo il principio di Kerckhoffs, è una scelta sbagliata.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>2.</b> Perché il cifrario di Vernam è perfettamente sicuro? Che cosa succede se la stessa chiave viene usata per due messaggi, e quale errore della cifratura moderna produce lo stesso effetto?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Un attaccante prova 10<sup>18</sup> chiavi al secondo. Quanto tempo gli serve, in media, per trovare una chiave di 56 bit, una di 80 bit e una di 128 bit?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Perché la modalità ECB rivela la struttura dei dati? Quali proprietà mancano alla modalità CTR rispetto ad AES-GCM?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Un sistema cifra il messaggio <code>voto=4</code> con AES-CTR senza autenticazione. Un attaccante conosce il formato del messaggio ma non la chiave. Come può far diventare il voto un 9? Come lo impedisce una modalità AEAD?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Dopo quanti tentativi, approssimativamente, si trova una collisione per una funzione hash con impronte di 64 bit? E di 256 bit? Perché un'impronta di 128 bit non basta più per la resistenza alle collisioni?</p>
<p class="esercizio"><span class="liv">◆</span> <b>7.</b> Scegli tra hash, MAC e firma digitale, e motiva: verificare che un'immagine ISO scaricata non sia stata danneggiata; autenticare le richieste tra due servizi della stessa azienda; firmare un contratto inviato a un cliente; pubblicare un aggiornamento di un'app.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Una scheda grafica calcola 10<sup>10</sup> impronte SHA-256 al secondo. Quanto tempo serve per provare tutte le password di 8 caratteri tra lettere minuscole e cifre? E se il sito usa Argon2id con parametri che permettono 10<sup>4</sup> tentativi al secondo? A che cosa serve il sale?</p>
<p class="esercizio"><span class="liv">◆</span> <b>9.</b> Esegui a mano lo scambio di Diffie-Hellman con p = 23, g = 5, a = 6 e b = 15: calcola A, B e la chiave condivisa da entrambe le parti.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Con p = 5, q = 11 ed e = 3 calcola n, φ(n) e la chiave privata d. Cifra il messaggio m = 7 e verifica la decifratura. Perché RSA senza riempimento, con e = 3 e messaggi brevi, è insicuro anche con chiavi grandi?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Descrivi un attacco <em>man in the middle</em> contro uno scambio di Diffie-Hellman non autenticato. Quale messaggio dell'handshake di TLS 1.3 lo impedisce, e come?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Elenca i controlli che un browser esegue su un certificato prima di mostrare il lucchetto. Come avrebbe limitato la Certificate Transparency i danni del caso DigiNotar?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> In un Wi-Fi pubblico un utente digita <code>banca.example</code>. Descrivi l'attacco sslstrip, come lo impedisce HSTS e quale caso resta scoperto senza l'elenco di precaricamento.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> Che cosa significa "registra oggi, decifra domani"? Perché AES-256 resta sicuro contro i computer quantistici mentre RSA no? Quali sistemi di un ospedale migreresti per primi alla crittografia post-quantistica, e perché si usano schemi ibridi?</p>

## !Laboratorio di programmazione

I laboratori in Python richiedono la libreria `cryptography` (`pip install cryptography pillow` in un ambiente virtuale), quello in JavaScript Node.js 18 o successivo, quello in Bash OpenSSL 3. Tutti i programmi usano algoritmi e interfacce standard: le versioni "fatte a mano", come l'RSA del secondo laboratorio, servono solo a capire come funzionano le cose, e non vanno mai usate per proteggere dati reali.

### Le modalità di AES alla prova

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Con la libreria <code>cryptography</code>, cifra i pixel di un'immagine con AES in modalità ECB e CTR e confronta i risultati; verifica che AES-GCM rifiuti un messaggio manomesso e dati associati alterati; mostra che cosa succede se un nonce viene riusato.</p>

L'immagine, generata dal programma, ha grandi zone di colore uniforme, come molti documenti, schermate e loghi. La funzione `blocchi_ripetuti` misura la frazione di blocchi da 16 byte che compaiono più di una volta: è proprio l'informazione che ECB lascia trapelare.

```python
"""AES nella pratica: ECB e CTR, cifratura autenticata con GCM, riuso del nonce."""
import os

from PIL import Image, ImageDraw
from cryptography.exceptions import InvalidTag
from cryptography.hazmat.primitives.ciphers import Cipher, algorithms, modes
from cryptography.hazmat.primitives.ciphers.aead import AESGCM

chiave = os.urandom(32)                                  # AES-256

# 1. un'immagine con grandi zone uniformi, cifrata in ECB e in CTR
img = Image.new("L", (384, 192), 235)
d = ImageDraw.Draw(img)
d.rounded_rectangle((40, 80, 160, 170), 12, fill=40)             # un lucchetto
d.arc((60, 20, 140, 120), 180, 360, fill=40, width=18)
d.ellipse((90, 110, 110, 130), fill=235)
d.rectangle((200, 40, 350, 70), fill=120)
d.rectangle((200, 90, 350, 120), fill=40)
d.rectangle((200, 140, 300, 170), fill=170)
pixel = img.tobytes()                       # 384 × 192 byte, uno per pixel


def cifra(modalita, dati: bytes) -> bytes:
    c = Cipher(algorithms.AES(chiave), modalita).encryptor()
    return c.update(dati) + c.finalize()


ecb = cifra(modes.ECB(), pixel)                    # 73 728 byte: multiplo di 16
ctr = cifra(modes.CTR(os.urandom(16)), pixel)
for nome, dati in (("originale", pixel), ("ecb", ecb), ("ctr", ctr)):
    Image.frombytes("L", img.size, dati).save(f"/tmp/t47/img_{nome}.png")


def blocchi_ripetuti(dati: bytes) -> float:
    blocchi = [dati[i:i + 16] for i in range(0, len(dati), 16)]
    return 1 - len(set(blocchi)) / len(blocchi)


print("1. stessa immagine, stessa chiave")
for nome, dati in (("originale", pixel), ("AES-ECB", ecb), ("AES-CTR", ctr)):
    print(f"   {nome:<10} blocchi da 16 byte ripetuti: {blocchi_ripetuti(dati):6.1%}")

# 2. cifratura autenticata: AES-GCM con dati associati non cifrati ma protetti
gcm = AESGCM(chiave)
nonce = os.urandom(12)
intestazione = b"voto|studente=1042"
cifrato = gcm.encrypt(nonce, b"Reti: 8", intestazione)
print(f"\n2. AES-GCM: {len(cifrato)} byte = 7 di testo + 16 di tag di autenticazione")
print("   decifrato:", gcm.decrypt(nonce, cifrato, intestazione).decode())
manomesso = bytearray(cifrato)
manomesso[6] ^= 0x01                                # cambia un solo bit del voto
for prova, dati, aad in (("bit cambiato nel testo", bytes(manomesso), intestazione),
                         ("intestazione cambiata", cifrato, b"voto|studente=1043")):
    try:
        gcm.decrypt(nonce, dati, aad)
        print(f"   {prova}: accettato (!)")
    except InvalidTag:
        print(f"   {prova}: rifiutato, InvalidTag")

# 3. riuso del nonce: due messaggi con la stessa chiave e lo stesso nonce
m1 = b"Gentile cliente, il bonifico di 950,00 euro verso IT60X054 e' stato eseguito."
m2 = b"Password provvisoria del portale: Cedro-Luna-42!"
c1 = gcm.encrypt(nonce, m1, None)[:-16]             # senza il tag
c2 = gcm.encrypt(nonce, m2, None)[:-16]
flusso = bytes(a ^ b for a, b in zip(c1, m1))       # chi conosce m1 ricava il flusso
recuperato = bytes(a ^ b for a, b in zip(c2, flusso))
print("\n3. nonce riusato: l'attaccante conosce solo il primo messaggio")
print("   c1 XOR c2 = m1 XOR m2:", (bytes(a ^ b for a, b in zip(c1, c2))
                                   == bytes(a ^ b for a, b in zip(m1, m2))))
print("   secondo messaggio:", recuperato.decode())
```

```text
1. stessa immagine, stessa chiave
   originale  blocchi da 16 byte ripetuti:  99.2%
   AES-ECB    blocchi da 16 byte ripetuti:  99.2%
   AES-CTR    blocchi da 16 byte ripetuti:   0.0%

2. AES-GCM: 23 byte = 7 di testo + 16 di tag di autenticazione
   decifrato: Reti: 8
   bit cambiato nel testo: rifiutato, InvalidTag
   intestazione cambiata: rifiutato, InvalidTag

3. nonce riusato: l'attaccante conosce solo il primo messaggio
   c1 XOR c2 = m1 XOR m2: True
   secondo messaggio: Password provvisoria del portale: Cedro-Luna-42!
```

In ECB la percentuale di blocchi ripetuti è identica a quella dell'originale: la cifratura ha cambiato i valori ma non la struttura, e la forma del lucchetto resta riconoscibile, come nella figura della sezione sulle modalità operative. In CTR nessun blocco si ripete. AES-GCM aggiunge 16 byte di tag e rifiuta sia il voto con un bit cambiato sia l'intestazione modificata, che pure viaggia in chiaro: senza il tag, con CTR, il bit cambiato sarebbe passato inosservato. L'ultima prova è la più istruttiva: con un nonce ripetuto, chi conosce il primo messaggio (una notifica di bonifico dal formato prevedibile) ricava il flusso di chiave e legge il secondo, senza conoscere la chiave. Estensioni: ripetere la prova con ChaCha20-Poly1305; misurare la velocità di AES-GCM e ChaCha20-Poly1305 su 100 MB; realizzare un attacco padding oracle contro un server CBC simulato che segnala gli errori di riempimento.

### RSA da zero, e perché non basta

<p class="esercizio"><span class="lang">JS</span><span class="liv">◆◆◆</span> Realizza RSA con i <code>BigInt</code> di JavaScript: test di primalità di Miller-Rabin, generazione delle chiavi a 2048 bit, cifratura, decifratura e firma. Mostra poi i difetti dell'RSA senza riempimento e confrontalo con RSA-OAEP della libreria di Node.js.</p>

L'esponenziazione modulare usa il metodo dei quadrati ripetuti, che calcola *m*<sup>*e*</sup> mod *n* con un numero di moltiplicazioni proporzionale al numero di bit dell'esponente invece che al suo valore. Il test di Miller-Rabin dice con certezza se un numero è composto e, se supera 40 prove con basi casuali, che è primo con una probabilità d'errore inferiore a 4<sup>−40</sup>.

```javascript
// rsa.mjs - RSA "da manuale" con BigInt, e perché non va usato così
// eseguire con: node rsa.mjs
import { randomBytes, createHash, generateKeyPairSync, publicEncrypt,
         privateDecrypt, constants } from "node:crypto";

const casuale = (bit) => BigInt("0x" + randomBytes(bit / 8).toString("hex"));

function potenzaMod(base, esp, mod) {          // esponenziazione modulare veloce:
  let r = 1n;                                   // quadrati e moltiplicazioni ripetuti
  base %= mod;
  for (; esp > 0n; esp >>= 1n, base = (base * base) % mod)
    if (esp & 1n) r = (r * base) % mod;
  return r;
}

function forsePrimo(n, prove = 40) {           // test di Miller-Rabin
  if (n < 4n) return n === 2n || n === 3n;
  if (n % 2n === 0n) return false;
  let d = n - 1n, s = 0n;
  while (d % 2n === 0n) { d /= 2n; s++; }
  for (let k = 0; k < prove; k++) {
    const a = 2n + (casuale(64) % (n - 4n));
    let x = potenzaMod(a, d, n);
    if (x === 1n || x === n - 1n) continue;
    let composto = true;
    for (let i = 1n; i < s; i++) {
      x = (x * x) % n;
      if (x === n - 1n) { composto = false; break; }
    }
    if (composto) return false;                // a è un testimone: n è composto
  }
  return true;                                 // primo con probabilità > 1 - 4^-40
}

function primo(bit) {
  for (;;) {
    const n = casuale(bit) | (3n << BigInt(bit - 2)) | 1n;   // due bit alti, dispari
    if (forsePrimo(n)) return n;
  }
}

function inverso(a, m) {                       // algoritmo di Euclide esteso
  let [r0, r1, s0, s1] = [a, m, 1n, 0n];
  while (r1 !== 0n) {
    const q = r0 / r1;
    [r0, r1, s0, s1] = [r1, r0 - q * r1, s1, s0 - q * s1];
  }
  return ((s0 % m) + m) % m;
}

// 1. generazione delle chiavi: n di 2048 bit, e = 65537
const e = 65537n;
let p, q, phi;
do {
  [p, q] = [primo(1024), primo(1024)];
  phi = (p - 1n) * (q - 1n);
} while (phi % e === 0n);
const n = p * q, d = inverso(e, phi);
console.log(`1. chiavi: n di ${n.toString(2).length} bit, e = ${e}, `
            + `e·d mod φ(n) = ${(e * d) % phi}`);

// 2. cifrare e decifrare un messaggio breve, trattato come un numero
const testo = "Incontro alle 15";
const m = BigInt("0x" + Buffer.from(testo).toString("hex"));
const c = potenzaMod(m, e, n);
const m2 = potenzaMod(c, d, n);
console.log("2. decifrato:", Buffer.from(m2.toString(16), "hex").toString());

// 3. firma: si firma l'hash del messaggio con la chiave privata
const hash = (t) => BigInt("0x" + createHash("sha256").update(t).digest("hex"));
const firma = potenzaMod(hash(testo), d, n);
const verifica = (t, f) => potenzaMod(f, e, n) === hash(t);
console.log(`3. firma valida: ${verifica(testo, firma)}; `
            + `su "Incontro alle 16": ${verifica("Incontro alle 16", firma)}`);

// 4. i difetti dell'RSA "da manuale"
const voto = (v) => potenzaMod(BigInt(v.charCodeAt(0)), e, n);
console.log("4. deterministico: due voti \"S\" cifrati uguali:",
            voto("S") === voto("S"));
// chiunque può moltiplicare un testo cifrato per Enc(10) = 10^e mod n
const cMalleabile = (potenzaMod(950n, e, n) * potenzaMod(10n, e, n)) % n;
console.log("   malleabile: da Enc(950), senza la chiave, si ottiene Enc(9500); "
            + `decifrato = ${potenzaMod(cMalleabile, d, n)}`);

// 5. la versione corretta: RSA-OAEP della libreria, con padding casuale
const { publicKey, privateKey } = generateKeyPairSync("rsa", { modulusLength: 2048 });
const oaep = { key: publicKey, padding: constants.RSA_PKCS1_OAEP_PADDING,
               oaepHash: "sha256" };
const [x1, x2] = [1, 2].map(() => publicEncrypt(oaep, Buffer.from("S")));
console.log(`5. OAEP: due cifrature di "S" diverse: ${!x1.equals(x2)}, `
            + `${x1.length} byte ciascuna; decifrata: `
            + privateDecrypt({ ...oaep, key: privateKey }, x1).toString());
```

```text
1. chiavi: n di 2048 bit, e = 65537, e·d mod φ(n) = 1
2. decifrato: Incontro alle 15
3. firma valida: true; su "Incontro alle 16": false
4. deterministico: due voti "S" cifrati uguali: true
   malleabile: da Enc(950), senza la chiave, si ottiene Enc(9500); decifrato = 9500
5. OAEP: due cifrature di "S" diverse: true, 256 byte ciascuna; decifrata: S
```

La generazione di due primi di 1024 bit richiede meno di due secondi: per il teorema dei numeri primi, circa un numero dispari su 355 di quella grandezza è primo. La firma verificata sul messaggio originale non vale per il messaggio modificato di un solo carattere. Gli ultimi due punti mostrano perché le formule "da manuale" non bastano: due voti uguali producono lo stesso cifrato, e chiunque può moltiplicare un importo cifrato per dieci senza conoscere la chiave. Con OAEP lo stesso voto produce ogni volta un cifrato diverso, e qualsiasi modifica viene rilevata. Questa implementazione serve a capire RSA, non a usarlo: non è a tempo costante, non protegge la chiave in memoria e non è stata verificata. Estensioni: realizzare la decifratura con il teorema cinese del resto e misurare quanto è più veloce; mostrare l'attacco con e = 3 e un messaggio breve, che si decifra con una radice cubica; implementare Diffie-Hellman con gli stessi strumenti.

### Un attacco a tempo

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Simula un servizio che verifica un token di otto cifre esadecimali con un confronto che si ferma al primo carattere sbagliato; ricostruisci il token misurando i tempi di risposta e verifica che con un confronto a tempo costante l'attacco fallisca.</p>

Per rendere l'esperimento ripetibile su un normale computer, il confronto vulnerabile esegue un piccolo lavoro per ogni carattere giusto, come farebbe un'elaborazione reale; l'attaccante misura i tempi con `perf_counter_ns`, alterna i sedici candidati in ogni giro di misure, così che un disturbo momentaneo li colpisca tutti allo stesso modo, e usa la mediana, che resiste ai valori anomali.

```python
"""Un attacco a tempo contro un confronto non a tempo costante, e la sua correzione.

Il "server" verifica un token di 8 cifre esadecimali. La versione vulnerabile
confronta un carattere alla volta e si ferma al primo diverso; ogni carattere
giusto costa qualche microsecondo in più, come avverrebbe con un'elaborazione
reale per byte. L'attaccante misura i tempi e ricostruisce il token.
"""
import hmac
import secrets
import statistics
import time

SEGRETO = secrets.token_hex(4)                 # es. '9f2c41a0', ignoto all'attaccante
CIFRE = "0123456789abcdef"


def confronto_ingenuo(a: str, b: str) -> bool:
    if len(a) != len(b):
        return False
    for x, y in zip(a, b):
        if x != y:
            return False                    # esce subito: il tempo dipende
        for _ in range(1500):                # da quanti caratteri sono giusti
            pass
    return True


def confronto_costante(a: str, b: str) -> bool:
    for _ in range(1500 * len(a)):           # stesso lavoro, sempre
        pass
    return hmac.compare_digest(a.encode(), b.encode())


def misura(verifica, tentativo: str) -> int:
    t0 = time.perf_counter_ns()
    verifica(SEGRETO, tentativo)
    return time.perf_counter_ns() - t0


def attacco(verifica, ripetizioni: int = 40) -> tuple[str, int]:
    trovato, richieste = "", 0
    for _ in range(len(SEGRETO)):
        tentativi = {c: (trovato + c).ljust(len(SEGRETO), "0") for c in CIFRE}
        tempi = {c: [] for c in CIFRE}
        for _ in range(ripetizioni):           # i candidati si alternano, così un
            for c, t in tentativi.items():     # disturbo momentaneo li colpisce tutti
                tempi[c].append(misura(verifica, t))
        richieste += ripetizioni * len(CIFRE)
        mediane = {c: statistics.median(v) for c, v in tempi.items()}
        trovato += max(mediane, key=mediane.get)   # il più lento è quello giusto
    return trovato, richieste


print("token segreto:", SEGRETO)
for nome, verifica in (("confronto ingenuo", confronto_ingenuo),
                       ("tempo costante", confronto_costante)):
    t0 = time.perf_counter()
    ipotesi, richieste = attacco(verifica)
    giuste = sum(a == b for a, b in zip(ipotesi, SEGRETO))
    accesso = "SÌ" if verifica(SEGRETO, ipotesi) else "no"
    print(f"{nome:<18} ipotesi {ipotesi}, giuste {giuste}/8, accesso {accesso} "
          f"({richieste} richieste, {time.perf_counter() - t0:.1f} s)")
print(f"forza bruta: 16^8 = {16 ** 8:,} possibili token".replace(",", "."))
```

```text
token segreto: 3bbd82bc
confronto ingenuo  ipotesi 3bbd82bc, giuste 8/8, accesso SÌ (5120 richieste, 0.5 s)
tempo costante     ipotesi d871d5da, giuste 0/8, accesso no (5120 richieste, 0.9 s)
forza bruta: 16^8 = 4.294.967.296 possibili token
```

Con il confronto ingenuo bastano poco più di cinquemila richieste per ricostruire un token che per forza bruta richiederebbe in media due miliardi di tentativi: il tempo trasforma un problema esponenziale in uno lineare, una cifra alla volta. Con `hmac.compare_digest` e un lavoro costante le misure non contengono più informazione, e l'ipotesi dell'attaccante è casuale. Negli attacchi reali attraverso la rete le differenze sono molto più piccole e il rumore molto più grande, ma con abbastanza misure e tecniche statistiche gli attacchi a tempo sono stati dimostrati anche contro servizi remoti. Estensioni: ridurre il lavoro per carattere fino a far fallire l'attacco, e aumentare le ripetizioni finché torna a funzionare; misurare la differenza di tempo reale tra `==` su due stringhe Python che differiscono al primo o all'ultimo carattere.

### Una piccola PKI e TLS 1.3

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆◆</span> Con OpenSSL crea un'autorità di certificazione, emetti un certificato per un server con il nome alternativo corretto e una validità di 47 giorni, verifica la catena, avvia un server TLS 1.3 locale e collegati con un client che verifica certificato e nome; osserva che cosa succede con un nome sbagliato e con una CA non fidata.</p>

```bash
#!/usr/bin/env bash
# pki.sh - una piccola autorità di certificazione e una connessione TLS 1.3
set -euo pipefail
cd "$(mktemp -d)"

# 1. la CA radice: chiave EC P-256 e certificato autofirmato valido dieci anni
openssl req -x509 -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes \
  -keyout ca.key -out ca.crt -days 3650 -subj "/CN=CA del laboratorio" \
  -addext "basicConstraints=critical,CA:TRUE" \
  -addext "keyUsage=critical,keyCertSign,cRLSign" 2>/dev/null

# 2. il server: chiave, richiesta di certificato (CSR) e firma della CA
openssl req -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes \
  -keyout server.key -out server.csr -subj "/CN=registro.scuola.test" 2>/dev/null
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out server.crt -days 47 -extfile <(printf '%s\n' \
  "subjectAltName=DNS:registro.scuola.test" \
  "keyUsage=critical,digitalSignature" "extendedKeyUsage=serverAuth") 2>/dev/null

echo "== il certificato del server"
openssl x509 -in server.crt -noout -subject -issuer -ext subjectAltName \
  | sed 's/^/   /'
echo "   validità: $(openssl x509 -in server.crt -noout -enddate | cut -d= -f2)"
echo "== verifica della catena: $(openssl verify -CAfile ca.crt server.crt)"

# 3. un server TLS 1.3 locale e un client che lo verifica
openssl s_server -accept 8443 -cert server.crt -key server.key -tls1_3 -www \
  >/dev/null 2>&1 &
server=$!
trap 'kill $server' EXIT
sleep 1

connetti() {    # $1 = nome atteso dal client; stampa le righe significative
  openssl s_client -connect 127.0.0.1:8443 -servername "$1" -CAfile ca.crt \
    -verify_hostname "$1" -verify_return_error -brief </dev/null 2>&1 \
    | grep -E "Protocol|Ciphersuite|Signature|Temp Key|Verification|verify err" \
    | sed 's/^/   /' || true
}
echo "== connessione a registro.scuola.test"
connetti registro.scuola.test
echo "== connessione con un nome diverso da quello del certificato"
connetti posta.scuola.test

# 4. lo stesso certificato, firmato da una CA che il client non conosce
openssl req -x509 -new -newkey ec -pkeyopt ec_paramgen_curve:P-256 -nodes \
  -keyout falsa.key -out falsa.crt -days 30 -subj "/CN=CA sconosciuta" 2>/dev/null
echo "== certificato firmato da una CA non fidata: \
$(openssl verify -CAfile falsa.crt server.crt 2>&1 | tail -1)"
```

```text
== il certificato del server
   subject=CN = registro.scuola.test
   issuer=CN = CA del laboratorio
   X509v3 Subject Alternative Name:
       DNS:registro.scuola.test
   validità: Jan 15 23:57:31 2027 GMT
== verifica della catena: server.crt: OK
== connessione a registro.scuola.test
   Protocol version: TLSv1.3
   Ciphersuite: TLS_AES_256_GCM_SHA384
   Signature type: ECDSA
   Verification: OK
   Server Temp Key: X25519, 253 bits
== connessione con un nome diverso da quello del certificato
   verify error:num=62:hostname mismatch
== certificato firmato da una CA non fidata: error server.crt: verification failed
```

La connessione usa TLS 1.3 con AES-256-GCM, uno scambio di chiavi effimero X25519 e un certificato con chiave ECDSA, e la verifica riesce perché il client conosce la CA e il nome richiesto compare tra i nomi alternativi del certificato. Lo stesso certificato, valido e firmato, viene rifiutato se il client voleva collegarsi a un altro nome: è il controllo che impedisce a chi possiede un certificato valido per il proprio dominio di impersonarne un altro. Con una CA sconosciuta la catena non si chiude. È ciò che succede, senza la riga di comando, ogni volta che un browser mostra un avviso di certificato: ignorarlo significa rinunciare a tutta la protezione di TLS. Le opzioni `basicConstraints`, `keyUsage` ed `extendedKeyUsage` limitano gli usi delle chiavi: un certificato per server non può firmare altri certificati. Estensioni: aggiungere una CA intermedia e costruire la catena completa; revocare il certificato con una CRL e verificarlo con `openssl verify -crl_check`; servire una pagina con l'intestazione HSTS e osservarne l'effetto in un browser; cercare i certificati emessi per un dominio reale nei registri di Certificate Transparency (crt.sh).

## !Progetto del capitolo

!!! progetto "Progetto: una cassaforte di file cifrata e firmata"
    **Obiettivo.** Realizzare uno strumento da riga di comando, in Python o in un altro linguaggio con una libreria crittografica matura, che cifri file per uno o più destinatari e ne garantisca l'autenticità, ispirandosi a strumenti reali come age e minisign.

    **Requisiti funzionali.**

    1. Generazione di coppie di chiavi X25519 (cifratura) ed Ed25519 (firma); la chiave privata è salvata cifrata con una password, derivando la chiave con Argon2id e un sale casuale.
    2. Cifratura ibrida: per ogni file una chiave simmetrica casuale, il contenuto cifrato con ChaCha20-Poly1305 a blocchi di 64 KB (per gestire file grandi con memoria costante), la chiave del file incapsulata per ogni destinatario con X25519 e HKDF.
    3. Firma Ed25519 del file cifrato e verifica obbligatoria prima della decifratura.
    4. Formato del file documentato, con numero di versione e identificatori degli algoritmi, per permettere in futuro di cambiarli (agilità crittografica).
    5. Facoltativo: incapsulamento ibrido con ML-KEM-768 accanto a X25519.

    **Requisiti di qualità.** Uso esclusivo di interfacce ben note della libreria, nessun algoritmo scritto a mano; test che verifichino il rifiuto di file troncati, riordinati, manomessi o firmati da altri; confronti a tempo costante; nessun segreto nei registri o nei messaggi d'errore; documentazione della gestione dei nonce.

    **Collegamento con la sicurezza.** Un modello delle minacce dello strumento (che cosa protegge e che cosa no: metadati, dimensione dei file, password deboli, computer compromesso) e un confronto motivato con age, GPG e la cifratura del disco.

    **Valutazione suggerita.** Correttezza crittografica (35%), test e robustezza (25%), qualità del codice e del formato (20%), modello delle minacce (20%).

## !Soluzioni degli esercizi di teoria

1. Un algoritmo segreto non è stato analizzato dalla comunità e le sue debolezze restano ignote a chi lo usa ma non a chi lo attacca; il segreto si perde con il reverse engineering o una fuga di notizie, e a quel punto tutti i dati sono esposti e l'algoritmo va sostituito ovunque. Con algoritmi pubblici basta cambiare la chiave.
2. Ogni chiave è equiprobabile, quindi ogni testo in chiaro della stessa lunghezza è compatibile con il cifrato: il cifrato non dà alcuna informazione. Con la stessa chiave per due messaggi, c1 ⊕ c2 = m1 ⊕ m2, e conoscendo o indovinando parti di un messaggio si ricava l'altro. Lo stesso effetto si ha riusando un nonce in CTR, GCM o ChaCha20.
3. In media serve metà dello spazio: 2<sup>55</sup> / 10<sup>18</sup> ≈ 0,04 s; 2<sup>79</sup> / 10<sup>18</sup> ≈ 6 × 10<sup>5</sup> s, circa una settimana; 2<sup>127</sup> / 10<sup>18</sup> ≈ 1,7 × 10<sup>20</sup> s, circa 5 × 10<sup>12</sup> anni, centinaia di volte l'età dell'universo.
4. ECB cifra blocchi uguali in blocchi uguali, con la stessa chiave e senza dipendenze tra blocchi. CTR protegge la riservatezza ma non l'integrità e l'autenticità: un cifrato modificato si decifra senza errori; GCM aggiunge un tag che rileva qualsiasi modifica, anche dei dati associati.
5. In CTR il cifrato è il testo combinato con un flusso di chiave tramite XOR. L'attaccante combina il byte del cifrato corrispondente al carattere `4` con `4` ⊕ `9` (0x34 ⊕ 0x39 = 0x0D): la decifratura produrrà `9`. Con un AEAD il tag non corrisponde più e la decifratura fallisce.
6. Circa 2<sup>32</sup>, cioè quattro miliardi di tentativi, alla portata di un computer; con 256 bit circa 2<sup>128</sup>, impraticabile. Con 128 bit la resistenza alle collisioni è di 64 bit, ormai raggiungibile con risorse importanti, e per MD5 le debolezze strutturali la abbassano ancora di più.
7. Immagine ISO: hash, confrontato con l'impronta pubblicata su un canale affidabile (meglio ancora se l'impronta è firmata). Servizi interni: MAC, per esempio HMAC con una chiave condivisa, o mTLS. Contratto: firma digitale qualificata, per il non ripudio e il valore legale. Aggiornamento: firma digitale del produttore, verificabile da tutti con la chiave pubblica.
8. 36<sup>8</sup> ≈ 2,8 × 10<sup>12</sup> password: con SHA-256 circa 280 secondi, meno di cinque minuti; con 10<sup>4</sup> tentativi al secondo circa 2,8 × 10<sup>8</sup> secondi, quasi nove anni. Il sale, diverso per ogni utente, impedisce le tabelle precalcolate e obbliga a ripetere l'attacco per ogni utente; impedisce anche di riconoscere gli utenti con la stessa password.
9. A = 5<sup>6</sup> mod 23 = 8; B = 5<sup>15</sup> mod 23 = 19. Alice: 19<sup>6</sup> mod 23 = 2; Bob: 8<sup>15</sup> mod 23 = 2. La chiave condivisa è 2.
10. n = 55, φ(n) = 4 × 10 = 40, d = 27 perché 3 × 27 = 81 ≡ 1 (mod 40). c = 7<sup>3</sup> mod 55 = 343 mod 55 = 13; 13<sup>27</sup> mod 55 = 7. Con e = 3 e un messaggio m tale che m<sup>3</sup> < n, la riduzione modulo n non avviene mai, e basta calcolare la radice cubica intera del cifrato per ottenere m; il riempimento OAEP rende il messaggio grande e casuale ed elimina il problema.
11. L'attaccante intercetta A e invia ad Alice il proprio valore, fa lo stesso con B, e stabilisce due chiavi diverse con le due parti, decifrando e ricifrando ogni messaggio. In TLS 1.3 il server firma con la chiave del proprio certificato la trascrizione dell'handshake nel messaggio CertificateVerify; l'attaccante, che non possiede quella chiave, non può produrre una firma valida sui valori sostituiti, e i messaggi Finished rilevano ogni alterazione.
12. Catena di firme fino a una CA radice fidata; validità alla data corrente; corrispondenza del nome richiesto con i nomi alternativi; usi della chiave compatibili (autenticazione del server); stato di revoca; presenza delle prove di registrazione nei registri di Certificate Transparency. Con la CT il certificato falso per google.com sarebbe stato registrato pubblicamente, e Google, che sorveglia i registri per i propri domini, lo avrebbe scoperto subito; un certificato non registrato sarebbe stato rifiutato dai browser.
13. L'attaccante intercetta la prima richiesta HTTP, si collega al sito in HTTPS per conto dell'utente e gli restituisce le pagine in HTTP, sostituendo i collegamenti `https://` con `http://`: l'utente non vede alcun avviso. Con HSTS il browser, se ha già visitato il sito, trasforma da sé la richiesta in HTTPS e rifiuta i certificati non validi. Resta scoperta la prima visita, o la prima dopo la scadenza del periodo indicato, a meno che il dominio non sia nell'elenco di precaricamento.
14. Un attaccante registra oggi comunicazioni cifrate con la crittografia a chiave pubblica attuale e le decifrerà quando avrà un computer quantistico abbastanza grande. L'algoritmo di Shor risolve in tempo polinomiale fattorizzazione e logaritmo discreto; per AES l'algoritmo di Grover offre solo un'accelerazione quadratica, per cui AES-256 conserva circa 128 bit di sicurezza. In un ospedale si migrano per primi i collegamenti che trasportano dati sanitari e genetici di lunga durata (scambi con altre strutture, archivi, backup inviati in rete) e i sistemi con lunghi cicli di vita, come i dispositivi medici. Gli schemi ibridi restano sicuri finché almeno uno dei due algoritmi resiste, proteggendo sia dai computer quantistici sia da eventuali debolezze ancora sconosciute dei nuovi algoritmi.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 26 ore: storia e concetti (3 ore), crittografia simmetrica e modalità (5 ore), hash, MAC e password (4 ore), chiave pubblica e firme (5 ore), PKI e TLS (4 ore), pratica, canali laterali e post-quantistica (5 ore), più il laboratorio.
    - **Dalla storia alla matematica**: rompere in classe un cifrario di Cesare e una sostituzione con l'analisi delle frequenze, con carta e matita o con CyberChef, motiva più di qualsiasi definizione. Un simulatore di Enigma e la storia di Bletchley Park appassionano gli studenti e introducono il ruolo degli errori umani.
    - **Diffie-Hellman con i colori**: ogni coppia di studenti mescola un colore pubblico con un colore segreto, si scambia le miscele e aggiunge di nuovo il proprio segreto; tutti ottengono lo stesso colore senza averlo mai trasmesso. È la migliore introduzione all'idea, prima dei numeri.
    - **Rompere per capire**: le sfide di cryptopals.com, i livelli crittografici delle piattaforme CTF e lo strumento CrypTool 2 permettono di attaccare ECB, CBC con padding oracle, RSA con esponente piccolo e nonce ripetuti: chi ha rotto una volta un sistema non commette più quell'errore.
    - **Ispezionare il web reale**: aprire i dettagli del certificato di un sito nel browser, cercare i suoi certificati su crt.sh, analizzare la configurazione TLS con il test di SSL Labs e osservare l'handshake con Wireshark.
    - **Errori comuni**: confondere codifica (Base64), hash e cifratura; pensare che l'hash "cifri" le password; usare la chiave pubblica per firmare; credere che HTTPS renda sicuro un sito (protegge il canale, non l'applicazione); usare `random` per i token.
    - **Collegamenti con la matematica**: aritmetica modulare, inversi, piccolo teorema di Fermat e test di primalità (capitolo 3) trovano qui un'applicazione concreta; una lezione in compresenza con il docente di matematica, costruendo RSA con numeri piccoli alla lavagna e poi con il programma del laboratorio, rafforza entrambe le materie.
    - **Etica e legalità**: discutere i casi in cui la crittografia protegge i diritti (giornalisti, attivisti, dati sanitari) e il dibattito ricorrente sull'accesso delle autorità alle comunicazioni cifrate, presentando le posizioni delle diverse parti senza imporne una.
    - **Verifica**: esercizi 1, 3, 6, 7, 9 e 10 per lo scritto; 2, 4, 5, 8 e 11–14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- J.-P. Aumasson, *Serious Cryptography*, 2ª edizione, No Starch Press, 2024. L'introduzione moderna più chiara alla crittografia applicata.
- C. Paar, J. Pelzl, T. Güneysu, *Understanding Cryptography*, 2ª edizione, Springer, 2024, con le videolezioni gratuite degli autori.
- D. Boneh, V. Shoup, *A Graduate Course in Applied Cryptography*, disponibile gratuitamente online, per chi vuole le dimostrazioni.
- S. Singh, *Codici & segreti*, Rizzoli. La storia della crittografia, da Cesare all'RSA, scritta per tutti.
- I. Ristić, *Bulletproof TLS and PKI*, 2ª edizione, Feisty Duck. TLS e certificati nella pratica.
- B. Schneier, N. Ferguson, T. Kohno, *Cryptography Engineering*, Wiley. Come si progettano e si realizzano sistemi crittografici senza commettere errori.
- D. Kahn, *The Codebreakers*, Scribner. La storia monumentale della crittografia, fino all'era dei calcolatori.
- Le sfide di cryptopals.com e gli standard NIST FIPS 197 (AES), 203, 204 e 205 (crittografia post-quantistica).

