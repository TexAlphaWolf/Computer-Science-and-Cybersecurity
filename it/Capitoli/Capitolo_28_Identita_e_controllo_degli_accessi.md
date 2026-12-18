<p class="lead">Per decenni la sicurezza di un'organizzazione si è identificata con il suo perimetro di rete: dentro i fidati, fuori gli estranei. Oggi i dati stanno nel cloud, le applicazioni sono servizi esterni, le persone lavorano da casa e dal telefono, e il vero confine è diventato l'identità: chi sei, come lo dimostri, che cosa ti è permesso fare. Non a caso le credenziali rubate sono da anni il modo più comune per entrare in un sistema: gli attaccanti non forzano più le porte, entrano con le chiavi. Questo capitolo presenta la gestione delle identità e degli accessi: il ciclo di vita delle identità, le password e i loro attacchi, l'autenticazione a più fattori e i suoi limiti, le passkey resistenti al phishing, la federazione con SAML, OpenID Connect, SPID e CIE, Kerberos, i modelli di autorizzazione e la gestione degli accessi privilegiati.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - distinguere identificazione, autenticazione, autorizzazione e registrazione, e gestire il ciclo di vita delle identità;
    - applicare le regole moderne sulle password e riconoscere gli attacchi alle credenziali;
    - confrontare i tipi di autenticazione a più fattori, compresi i loro punti deboli;
    - spiegare perché le passkey FIDO2 resistono al phishing;
    - descrivere la federazione delle identità con SAML e OpenID Connect, SPID, CIE e Kerberos;
    - scegliere un modello di autorizzazione tra DAC, MAC, RBAC, ABAC e quelli basati sulle relazioni;
    - proteggere gli account privilegiati e condurre una revisione periodica degli accessi.

## L'identità digitale

### Identificare, autenticare, autorizzare

Ogni accesso a un sistema attraversa quattro fasi distinte, che è importante non confondere. L'**identificazione** è la dichiarazione di un'identità: un nome utente, un indirizzo di posta, un numero di matricola. L'**autenticazione** è la prova di quella dichiarazione: una password, un codice, una firma prodotta da una chiave privata. L'**autorizzazione** stabilisce che cosa l'identità autenticata può fare: leggere i voti di una classe, approvare un pagamento, amministrare un server. La **registrazione** (*accounting*) conserva traccia di ciò che è stato fatto, così che ogni azione sia attribuibile a qualcuno: è la base della responsabilità vista nel capitolo 26 e delle indagini dopo un incidente (capitolo 34).

<figure>
<img src="fig/c28_aaa.svg" alt="">
<figcaption>Figura – Le quattro fasi di un accesso: identificazione, autenticazione, autorizzazione e registrazione. Le ultime tre sono note insieme come AAA (Authentication, Authorization, Accounting), dal nome dei servizi che le forniscono nelle reti.</figcaption>
</figure>

Un'identità non appartiene solo alle persone. Servizi, applicazioni, script, macchine virtuali, container e dispositivi IoT hanno anch'essi identità, con credenziali proprie: chiavi delle API, certificati, token, account di servizio. Nelle organizzazioni moderne queste **identità non umane** sono molte più di quelle umane, spesso decine di volte tanto, e sono anche le meno controllate: chiavi create per una prova e mai revocate, account di servizio con privilegi da amministratore e password che non scadono, segreti scritti nel codice. Sono un bersaglio preferito degli attaccanti.

### Il ciclo di vita delle identità

La gestione delle identità e degli accessi (IAM, *Identity and Access Management*) segue il ciclo di vita di ogni persona nell'organizzazione, riassunto nella formula **ingresso, spostamento, uscita** (*joiner, mover, leaver*). All'ingresso si crea l'identità e si assegnano gli accessi previsti per il ruolo; a ogni cambio di ruolo si aggiungono i nuovi accessi e, punto che viene spesso dimenticato, si tolgono i vecchi; all'uscita si disattivano subito tutti gli accessi, compresi quelli ai servizi esterni. L'errore tipico è l'**accumulo dei privilegi**: dopo qualche cambio di ufficio un dipendente conserva gli accessi di tutti i ruoli precedenti, e il suo account diventa il bersaglio ideale.

Il ciclo si automatizza collegando l'anagrafica del personale, che è la fonte autorevole su chi lavora nell'organizzazione e in quale ruolo, al sistema di gestione delle identità, che crea, modifica e disattiva gli account nei sistemi collegati; il protocollo standard per farlo con i servizi cloud è **SCIM** (*System for Cross-domain Identity Management*). La **governance delle identità** (IGA) aggiunge i controlli: approvazioni per gli accessi non standard, regole di separazione dei compiti, e **revisioni periodiche** in cui i responsabili confermano o revocano gli accessi dei propri collaboratori. Il laboratorio del capitolo mostra quanto sia facile trovare, con poche query, account di persone che hanno lasciato l'organizzazione, combinazioni di permessi incompatibili e privilegi inutilizzati da mesi.

## L'autenticazione

### I fattori e i livelli di garanzia

Un'identità si può dimostrare con tre tipi di **fattori**: qualcosa che si **conosce** (una password, un PIN), qualcosa che si **possiede** (un telefono, una smart card, una chiave di sicurezza) e qualcosa che si **è** (un'impronta digitale, il volto). L'**autenticazione a più fattori** (MFA) combina fattori di tipo diverso, così che il furto di uno non basti: due password non sono due fattori.

Non tutte le autenticazioni offrono la stessa garanzia. La norma statunitense NIST SP 800-63 definisce tre **livelli di garanzia dell'autenticazione**: AAL1 (un solo fattore), AAL2 (due fattori) e AAL3 (due fattori di cui uno hardware e resistente al phishing). Il regolamento europeo eIDAS definisce in modo analogo tre livelli per l'identità digitale, basso, significativo ed elevato, e l'accesso ai servizi pubblici e la firma qualificata richiedono i livelli più alti. Il livello richiesto deve essere proporzionato al rischio: leggere le circolari della scuola non richiede la stessa garanzia che modificare i voti o approvare un bonifico.

### Le password oggi

La password resta il metodo di autenticazione più diffuso, nonostante i suoi difetti noti: si dimentica, si riusa, si indovina, si ruba. Le regole tradizionali, con l'obbligo di maiuscole, cifre e simboli e il cambio ogni novanta giorni, si sono rivelate controproducenti: producono password prevedibili come `Estate2025!` e incrementi come `Estate2026!`, che gli attaccanti conoscono benissimo. Le linee guida del NIST, aggiornate nella revisione 4 della SP 800-63B pubblicata nell'agosto 2025, le hanno sostituite con regole basate sulle prove:

- lunghezza minima di 15 caratteri quando la password è l'unico fattore (8 se affiancata da un secondo fattore), e accettazione di password lunghe almeno 64 caratteri, spazi e caratteri Unicode compresi, per favorire le frasi;
- nessuna regola di composizione obbligatoria e nessuna scadenza periodica: la password si cambia quando c'è un indizio di compromissione;
- confronto obbligatorio di ogni nuova password con un **elenco di password vietate**: quelle più comuni, quelle comparse in violazioni note, e quelle legate al contesto, come il nome del servizio;
- possibilità di incollare la password, perché i gestori di password, che generano e ricordano una password diversa e casuale per ogni servizio, sono la soluzione più efficace al riuso.

Il controllo delle password compromesse si può fare senza rivelare la password a nessuno. Il servizio Have I Been Pwned, che raccoglie centinaia di milioni di password apparse in violazioni pubbliche, usa l'**anonimato k**: il client invia solo i primi cinque caratteri esadecimali dell'impronta SHA-1 della password e riceve tutte le impronte dell'elenco che iniziano allo stesso modo, alcune centinaia, confrontandole localmente.

Gli attacchi alle password si dividono in due famiglie. Negli attacchi **in linea** l'attaccante prova le credenziali sul servizio vero: la **forza bruta** su un singolo account è fermata dai limiti di frequenza e dai blocchi; il **password spraying** prova poche password molto comuni su moltissimi account, restando sotto le soglie di blocco di ciascuno; il **credential stuffing** prova le coppie di nome utente e password rubate in altri servizi, sfruttando il riuso. Negli attacchi **non in linea** l'attaccante ha rubato il database delle impronte e prova i candidati sul proprio hardware, senza limiti, ed è qui che contano il sale e le funzioni lente come Argon2id (capitolo 27), come mostra il laboratorio. A questi si aggiungono il **phishing**, che si fa consegnare la password dalla vittima, e gli **infostealer**, malware che rubano le password salvate nei browser, i cookie di sessione e i file di configurazione, e le rivendono a migliaia su mercati specializzati.

!!! storia "Snowflake, 2024: nessuna violazione, solo password"
    Nella primavera del 2024 un gruppo criminale tracciato da Mandiant come UNC5537 sottrasse enormi quantità di dati dagli ambienti cloud di circa 165 clienti della piattaforma di analisi dati Snowflake, tra cui grandi aziende di telecomunicazioni, di vendita di biglietti e di commercio. Snowflake non era stata violata: gli attaccanti avevano semplicemente usato nomi utente e password validi, rubati negli anni precedenti da infostealer che avevano infettato i computer di dipendenti e consulenti, in alcuni casi già nel 2020. Gli account colpiti non avevano l'autenticazione a più fattori, molte credenziali non erano mai state cambiate, e non c'erano restrizioni sugli indirizzi da cui collegarsi. Dopo l'incidente Snowflake ha reso la MFA obbligatoria. È il riassunto di questo capitolo in un solo caso: le identità sono il perimetro, e una password, da sola, non basta.

### L'autenticazione a più fattori

Il secondo fattore più diffuso è un **codice monouso** (OTP). I codici inviati per **SMS** o con una chiamata sono comodi ma deboli: possono essere intercettati sfruttando le debolezze della rete telefonica (capitolo 9) e, soprattutto, ottenuti con lo **scambio della SIM** (*SIM swap*), convincendo con l'ingegneria sociale un negozio dell'operatore a trasferire il numero della vittima su una nuova SIM. I codici **TOTP** delle app di autenticazione (RFC 6238) sono più sicuri: telefono e server condividono un segreto, ricevuto una volta sola tramite un codice QR, e calcolano entrambi un HMAC del numero di intervalli di trenta secondi trascorsi da una data fissa, ridotto a sei cifre. Il codice non viaggia sulla rete telefonica e cambia ogni mezzo minuto; il laboratorio ne realizza l'algoritmo e lo verifica con i vettori di prova delle RFC.

<figure>
<img src="fig/c28_totp.svg" alt="">
<figcaption>Figura – Il calcolo di un codice TOTP: l'HMAC del contatore di intervalli di trenta secondi, calcolato con il segreto condiviso, viene troncato a 31 bit e ridotto a sei cifre. Telefono e server ottengono lo stesso codice in modo indipendente.</figcaption>
</figure>

Le **notifiche push**, in cui l'app chiede all'utente di approvare l'accesso con un tocco, sono le più comode, ma hanno prodotto un attacco nuovo: la **stanchezza da MFA** (*MFA fatigue*). L'attaccante, che conosce già la password, avvia decine di accessi di seguito, magari di notte, finché la vittima, esasperata o convinta che si tratti di un errore, approva. Nel settembre 2022 un attaccante entrò così nei sistemi di Uber: comprò la password di un collaboratore esterno, gli inviò per un'ora richieste di approvazione e poi lo contattò su WhatsApp fingendosi il supporto tecnico, chiedendogli di approvare per farle smettere. Una volta dentro trovò in una cartella condivisa uno script con le credenziali di amministratore del sistema di gestione degli accessi privilegiati, e da lì raggiunse quasi ogni sistema dell'azienda. La contromisura è la **corrispondenza numerica** (*number matching*): lo schermo di accesso mostra un numero che l'utente deve digitare nell'app, cosa impossibile se non è lui a tentare l'accesso, insieme a limiti sul numero di richieste e all'indicazione della posizione da cui proviene il tentativo.

Esiste però un attacco contro cui codici e notifiche non possono nulla. Nel **phishing con proxy inverso** (*adversary in the middle*, AiTM), la pagina falsa non imita il sito vero: lo **inoltra** in tempo reale. La vittima vede la pagina vera, inserisce password e codice, approva la notifica; il proxy passa tutto al sito vero, che autentica correttamente l'utente e restituisce il **cookie di sessione**, che il proxy trattiene. Da quel momento l'attaccante usa la sessione della vittima, senza più bisogno né della password né del secondo fattore. Strumenti come Evilginx rendono l'attacco alla portata di chiunque, e le campagne di phishing basate su questa tecnica, offerte "come servizio", sono oggi tra le più diffuse contro gli account aziendali di posta e cloud.

<figure>
<img src="fig/c28_aitm.svg" alt="">
<figcaption>Figura – Il phishing con proxy inverso: la pagina falsa inoltra al sito vero password e codice inseriti dalla vittima, e trattiene il cookie di sessione restituito dal sito. La MFA è stata superata senza essere violata.</figcaption>
</figure>

La tabella riassume i metodi di autenticazione più diffusi rispetto agli attacchi visti finora.

| Metodo | Phishing | Furto dal server | Riuso altrove | Costo e usabilità |
|---|---|---|---|---|
| solo password | vulnerabile | impronte da forzare | sì, se riusata | nullo, scomodo da ricordare |
| password + SMS | vulnerabile, anche al SIM swap | impronte da forzare | no | basso, dipende dalla rete |
| password + TOTP | vulnerabile al proxy inverso | segreti TOTP da proteggere | no | basso, richiede un'app |
| password + push con numero | vulnerabile al proxy inverso | impronte da forzare | no | basso, comodo |
| passkey sincronizzata | resistente | solo chiavi pubbliche | impossibile | nullo, molto comoda |
| chiave di sicurezza FIDO2 | resistente | solo chiavi pubbliche | impossibile | 20–60 € per chiave |
| smart card o CIE con PIN | resistente con i protocolli adatti | solo certificati | impossibile | lettore o NFC |

### Le passkey e FIDO2

La risposta al phishing è un'autenticazione che **non si può inoltrare**. Gli standard **FIDO2**, sviluppati dalla FIDO Alliance e dal W3C, sostituiscono il segreto condiviso con la crittografia a chiave pubblica. Alla registrazione l'**autenticatore** (il telefono, il computer, una chiave di sicurezza USB o NFC) crea una coppia di chiavi **diversa per ogni sito** e consegna al sito solo la chiave pubblica. All'accesso il sito invia una sfida casuale; il browser la passa all'autenticatore insieme all'**origine** della pagina che sta mostrando; l'utente sblocca l'autenticatore con l'impronta, il volto o un PIN, che restano sul dispositivo; l'autenticatore firma la sfida e l'origine con la chiave privata di quel sito. L'interfaccia del browser si chiama **WebAuthn**, il protocollo tra browser e autenticatore esterno **CTAP**.

<figure>
<img src="fig/c28_passkey.svg" alt="">
<figcaption>Figura – L'autenticazione con una passkey: il server invia una sfida, il browser vi aggiunge l'origine della pagina e il dominio, l'autenticatore la firma con la chiave privata creata per quel dominio dopo lo sblocco locale. Sul server c'è solo la chiave pubblica.</figcaption>
</figure>

Le proprietà che ne derivano sono quelle che mancano alle password. Non c'è un segreto sul server da rubare: un database di chiavi pubbliche non serve a nessuno. Non c'è nulla da riusare: ogni sito ha la propria chiave. E soprattutto non c'è nulla da inoltrare: il browser, non l'utente, decide l'origine, e una pagina di phishing su un altro dominio non può ottenere una firma per il dominio vero; anche una firma intercettata è legata a una sfida monouso e all'origine sbagliata. Il laboratorio simula il meccanismo e lo confronta con il phishing di password e codici.

Le **passkey** sono credenziali FIDO2 che si sincronizzano in modo cifrato tra i dispositivi dello stesso utente, attraverso il gestore di password di Apple, Google, Microsoft o di terze parti: risolvono il problema storico delle chiavi di sicurezza, cioè che cosa fare quando si perde il dispositivo. Per i casi più delicati, come gli amministratori, si usano invece chiavi **legate al dispositivo** (*device-bound*), che non lasciano mai una chiave di sicurezza hardware. Le passkey sono supportate da tutti i sistemi operativi e i browser principali e da un numero crescente di servizi, e rappresentano la prima alternativa realistica alle password dopo sessant'anni. Il punto debole resta il **recupero dell'account**: se un utente che ha perso tutti i dispositivi può rientrare con un SMS, l'attaccante attaccherà quella procedura.

### Dopo l'autenticazione: le sessioni

Un'autenticazione forte protegge il momento dell'accesso, ma ciò che l'attaccante cerca è spesso la **sessione** che ne deriva: il cookie o il token che, per ore o giorni, permette di usare il servizio senza autenticarsi di nuovo. Gli infostealer rubano proprio questi cookie dai browser, e il proxy inverso li intercetta; chi li possiede è, per il server, l'utente stesso. Le difese sono la durata limitata delle sessioni, soprattutto per le operazioni sensibili, la richiesta di una nuova autenticazione prima di azioni critiche come il cambio della password o un bonifico, la **valutazione continua dell'accesso**, con cui il fornitore di identità revoca subito le sessioni quando cambia qualcosa (un account disattivato, un indirizzo anomalo, un dispositivo non più conforme), e i meccanismi che legano la sessione al dispositivo su cui è nata, come i cookie associati a una chiave conservata nel chip di sicurezza del computer, che rendono inutile il cookie copiato altrove.

### La biometria

Impronte digitali, volto, iride e voce sono comodi perché non si dimenticano, ma hanno caratteristiche particolari. Il riconoscimento è **probabilistico**: un sistema biometrico bilancia il tasso di **false accettazioni** (FAR) e quello di **falsi rifiuti** (FRR), e rendere più difficile l'uno peggiora l'altro. Un dato biometrico **non è segreto**, perché si lascia ovunque (le impronte sui bicchieri, il volto nelle fotografie), e **non si può revocare**: chi ha copiato un'impronta la possiede per sempre. Per questo la biometria funziona bene come **sblocco locale** di un autenticatore, come avviene con le passkey, dove il modello biometrico resta in un'area protetta del dispositivo e non viaggia mai, e male come segreto verificato da un server. I sistemi seri usano anche il **rilevamento della vitalità** (*liveness detection*), per distinguere un volto vero da una fotografia, una maschera o un video sintetico, una difesa sempre più necessaria con l'intelligenza artificiale generativa (capitolo 25).

## Federazione e accesso unico

### L'idea

Un'organizzazione usa decine di applicazioni, spesso di fornitori diversi. Se ognuna gestisse le proprie credenziali, gli utenti avrebbero decine di password, gli amministratori dovrebbero disattivare decine di account a ogni uscita, e la MFA andrebbe configurata ovunque. La **federazione delle identità** affida l'autenticazione a un unico **fornitore di identità** (IdP, *Identity Provider*), di cui le applicazioni, chiamate **fornitori di servizi** (SP) o *relying party*, si fidano. L'utente si autentica una volta presso l'IdP e accede a tutte le applicazioni senza reinserire le credenziali: è l'**accesso unico** (*single sign-on*, SSO). L'applicazione non vede mai la password: riceve dall'IdP un'**asserzione** firmata che attesta chi è l'utente, come si è autenticato e, spesso, a quali gruppi appartiene.

<figure>
<img src="fig/c28_federazione.svg" alt="">
<figcaption>Figura – La federazione: l'utente si autentica presso il fornitore di identità, che rilascia alle applicazioni un'asserzione SAML o un ID token OpenID Connect firmati. Le applicazioni si fidano dell'IdP grazie a una relazione stabilita in anticipo, con lo scambio delle chiavi di firma.</figcaption>
</figure>

La centralizzazione è un vantaggio enorme per la sicurezza: un solo punto in cui imporre la MFA e le passkey, analizzare i comportamenti anomali, applicare l'accesso condizionale (per esempio solo da dispositivi gestiti) e revocare tutti gli accessi di una persona con un clic. Ne fa però anche il bersaglio più prezioso: chi compromette l'IdP, o ne ruba la chiave di firma, può fabbricare asserzioni valide per qualsiasi utente e qualsiasi applicazione. Nel caso SolarWinds del 2020 gli attaccanti usarono proprio questa tecnica, chiamata *Golden SAML*, per accedere ai servizi cloud delle vittime come se fossero chiunque.

### SAML e OpenID Connect

I due protocolli di federazione più diffusi sono **SAML 2.0** (*Security Assertion Markup Language*, 2005), basato su asserzioni XML firmate e ancora dominante nelle applicazioni aziendali e nei servizi pubblici, e **OpenID Connect** (2014), costruito sopra OAuth 2.0 con token JSON firmati, più semplice da usare nelle applicazioni web e mobili e nelle API (capitolo 18). In entrambi il flusso tipico è lo stesso: l'applicazione rimanda il browser all'IdP, l'utente si autentica, l'IdP rimanda il browser all'applicazione con l'asserzione o con un codice da scambiare con i token, e l'applicazione verifica firma, destinatario, scadenza e unicità prima di creare la propria sessione. Le vulnerabilità tipiche nascono proprio da verifiche incomplete: asserzioni accettate senza controllare la firma o il destinatario, firme XML aggirate con la manipolazione della struttura del documento (*signature wrapping*), indirizzi di ritorno non controllati che consegnano i token a un attaccante.

### SPID, CIE e il portafoglio digitale

In Italia la federazione delle identità è parte della vita quotidiana. Lo **SPID** (Sistema Pubblico di Identità Digitale), avviato nel 2016, è una federazione SAML, e più recentemente anche OpenID Connect, in cui diversi gestori privati accreditati dall'AgID svolgono il ruolo di fornitori di identità per i servizi pubblici e privati, con tre livelli di sicurezza: password, password con secondo fattore, e dispositivo fisico. La **Carta d'Identità Elettronica** (CIE) contiene un chip con un certificato e una chiave privata, e con il servizio **CieID** permette l'accesso ai servizi online avvicinando la carta a un telefono con NFC o tramite l'app. Nel 2026 le identità SPID rilasciate hanno superato i 43 milioni, mentre la CIE è cresciuta fino a oltre 57 milioni di carte valide e quasi 15 milioni di utenti attivi di CieID.

Il passo successivo è il **portafoglio europeo di identità digitale** (*EUDI Wallet*), previsto dalla revisione del regolamento eIDAS del 2024: un'app in cui il cittadino conserva in modo verificabile documenti e attestati (identità, patente, titoli di studio) e li presenta selettivamente, mostrando per esempio solo di essere maggiorenne senza rivelare la data di nascita. In Italia la sua prima forma è l'**IT-Wallet**, integrato nell'app IO.

### Directory e Kerberos

Nelle reti aziendali le identità sono conservate in un **servizio di directory**, un database gerarchico ottimizzato per le letture e interrogato con il protocollo **LDAP**. Il più diffuso è **Active Directory** di Microsoft, che gestisce utenti, gruppi, computer e politiche di un dominio Windows, affiancato oggi dalla versione cloud, **Microsoft Entra ID**. Dentro un dominio l'autenticazione avviene con **Kerberos**, un protocollo sviluppato al MIT negli anni Ottanta che evita di inviare la password ai servizi. L'utente si autentica una volta con il centro di distribuzione delle chiavi (KDC, sul controller di dominio) e riceve un **ticket per la concessione di ticket** (TGT); quando vuole usare un servizio, presenta il TGT e ottiene un **ticket di servizio**, cifrato con la chiave di quel servizio, che il servizio stesso verifica senza contattare il KDC.

<figure>
<img src="fig/c28_kerberos.svg" alt="">
<figcaption>Figura – L'autenticazione Kerberos: il client ottiene un TGT dal servizio di autenticazione, lo usa per chiedere al servizio di concessione un ticket per il file server, e presenta il ticket al servizio. La password non viaggia mai, e i ticket hanno una scadenza.</figcaption>
</figure>

Kerberos è robusto nella teoria, ma la sua realizzazione in Active Directory è il terreno di alcuni degli attacchi più noti: il furto e il riuso dei ticket (*pass the ticket*), la richiesta di ticket per servizi con password deboli da forzare non in linea (*Kerberoasting*) e la falsificazione di TGT con la chiave dell'account `krbtgt` (*golden ticket*), che dà un accesso illimitato al dominio. Il capitolo 35 li tratta in dettaglio.

## L'autorizzazione

### I modelli

Una volta stabilito chi è l'utente, il sistema deve decidere che cosa può fare. I modelli di controllo degli accessi differiscono per chi decide e su quali informazioni.

<figure>
<img src="fig/c28_modelli.svg" alt="">
<figcaption>Figura – Quattro modelli di controllo degli accessi e un esempio di regola ABAC, che combina attributi dell'utente, della risorsa, del contesto e del dispositivo.</figcaption>
</figure>

- Nel controllo **discrezionale** (DAC) il proprietario di una risorsa decide chi può accedervi: sono i permessi dei file di Linux e di Windows e le condivisioni dei documenti nel cloud. È flessibile, ma la sicurezza dipende dalle scelte dei singoli, e un malware eseguito da un utente agisce con tutti i suoi permessi.
- Nel controllo **obbligatorio** (MAC) decide il sistema, in base a etichette assegnate da un'autorità. Il modello di **Bell-LaPadula** (1973), nato per i sistemi militari, protegge la riservatezza con due regole: nessuno legge un documento di livello superiore al proprio, e nessuno scrive in un documento di livello inferiore, per evitare che informazioni segrete "scendano"; il modello di **Biba** applica regole speculari all'integrità. SELinux e AppArmor (capitolo 20) sono forme di controllo obbligatorio sui processi.
- Nel controllo **basato sui ruoli** (RBAC), standardizzato dal NIST nei primi anni Duemila, i permessi si assegnano ai ruoli (docente, segreteria, contabilità) e gli utenti ai ruoli; i ruoli possono ereditare i permessi di altri. È il modello più diffuso nelle organizzazioni, perché rispecchia la struttura del lavoro, ma soffre della **proliferazione dei ruoli** quando si cerca di esprimere eccezioni e combinazioni.
- Nel controllo **basato sugli attributi** (ABAC) la decisione è il risultato di regole che combinano attributi dell'utente (ruolo, materia, classi), della risorsa (classe del voto, classificazione del documento), dell'azione e del contesto (ora, luogo, stato del dispositivo). È molto espressivo e si presta allo zero trust, ma è più difficile da verificare: per sapere chi può accedere a una risorsa bisogna valutare tutte le regole.
- Nel controllo **basato sulle relazioni** (ReBAC), reso noto dal sistema Zanzibar descritto da Google nel 2019, i permessi derivano dalle relazioni in un grafo: "chi è membro di un gruppo che è editor di una cartella che contiene il documento può modificarlo". È il modello delle condivisioni di Google Drive e GitHub.

Nelle architetture moderne la logica di autorizzazione si separa dal codice delle applicazioni e si esprime come **policy come codice**, con linguaggi e motori dedicati come Open Policy Agent (con il linguaggio Rego) o Cedar: le regole si scrivono, si versionano e si testano come il software, e lo stesso motore le applica in tutti i servizi.

### I principi

Qualunque sia il modello, valgono gli stessi principi. Il **minimo privilegio** e il **rifiuto per difetto** (capitolo 26): ciò che non è esplicitamente permesso è vietato. La **necessità di sapere** (*need to know*): anche chi ha il livello di autorizzazione adeguato accede solo alle informazioni che servono al suo compito. La **separazione dei compiti**: le operazioni critiche richiedono persone diverse per passi diversi, così che nessuno possa, da solo, creare un fornitore fittizio e pagarlo. E la **mediazione completa**: l'autorizzazione si verifica sul server a ogni richiesta, non solo nell'interfaccia. Il **controllo degli accessi difettoso** (*broken access control*), cioè la mancata verifica che l'utente possa davvero accedere all'oggetto richiesto, è dal 2021 la prima categoria della OWASP Top 10 delle vulnerabilità web: un numero in un URL cambiato a mano basta, troppo spesso, a leggere i dati di un altro utente (capitolo 30).

## Gli accessi privilegiati

### Proteggere gli amministratori

Gli account con privilegi elevati, come gli amministratori di dominio, gli amministratori del cloud, gli account di root dei server e gli account di servizio con ampi permessi, sono l'obiettivo finale di quasi ogni attacco, perché danno il controllo di tutto il resto. La **gestione degli accessi privilegiati** (PAM) li protegge con un insieme di misure:

- **account separati**: gli amministratori usano un account senza privilegi per la posta e la navigazione, e uno privilegiato solo per amministrare, da postazioni dedicate e protette (*privileged access workstation*);
- **privilegi just in time**: nessuno è amministratore in modo permanente; i privilegi si richiedono per un compito, si approvano e scadono automaticamente dopo poche ore, così che un account rubato fuori da quella finestra non serva a nulla;
- **cassaforte delle credenziali**: le password degli account condivisi e di servizio sono custodite in un sistema che le ruota automaticamente e le fornisce, o le inserisce senza mostrarle, solo a chi è autorizzato, registrando ogni uso; le sessioni amministrative possono essere registrate integralmente;
- **modello a livelli**: nelle reti Active Directory gli account che amministrano i controller di dominio non devono mai autenticarsi su server o postazioni di livello inferiore, dove le loro credenziali potrebbero essere rubate dalla memoria (capitolo 35);
- **accesso di emergenza** (*break glass*): uno o due account con privilegi massimi, custoditi offline e sorvegliati, per quando tutto il resto non funziona.

Il caso Uber descritto sopra mostra perché la cassaforte non basta: se le sue credenziali di amministratore si trovano in uno script in una cartella condivisa, tutto il sistema crolla. Le credenziali delle identità non umane vanno gestite con la stessa cura: segreti conservati in un gestore dedicato e mai nel codice, identità gestite dei servizi cloud al posto delle chiavi statiche, rotazione automatica, minimo privilegio anche per gli script.

### Revisione degli accessi e controllo della rete

I privilegi si accumulano, le persone cambiano ruolo, i progetti finiscono e gli account restano. La **revisione periodica degli accessi** chiede a ogni responsabile di confermare, almeno ogni trimestre per gli accessi critici, che ciascun collaboratore abbia ancora bisogno dei permessi che possiede; gli strumenti di governance la preparano evidenziando le anomalie: account di persone uscite, account senza titolare, combinazioni di permessi che violano la separazione dei compiti, privilegi elevati mai usati. Le norme come la ISO/IEC 27001 e la direttiva NIS2 (capitolo 38) richiedono queste revisioni e la loro documentazione.

Infine, l'identità riguarda anche i dispositivi che si collegano alla rete. Il **controllo dell'accesso alla rete** (NAC) con lo standard **802.1X** (capitolo 6) permette di collegare un dispositivo a una presa o al Wi-Fi aziendale solo dopo che si è autenticato presso un server RADIUS, di norma con un certificato rilasciato dall'organizzazione; il server può assegnare il dispositivo a una VLAN diversa in base all'identità e allo stato di aggiornamento. I dispositivi che non supportano 802.1X, come stampanti, telecamere e sensori, vengono riconosciuti dal loro indirizzo MAC, facilmente falsificabile, e per questo confinati in VLAN separate, con il minimo indispensabile di comunicazioni consentite (capitolo 29).

!!! esperienza "Dall'esperienza"
    Al conservatorio, una volta, sono arrivate tre stampanti nuove da collegare alla rete: dovevano ricevere stampe e scansioni da tutti i computer dell'amministrazione didattica, di quella scolastica e della presidenza. Oltre a configurarle, abbiamo impostato un contatore delle stampe per ogni computer e un registro degli accessi per ogni stampante. Anche una stampante è una risorsa condivisa: sapere chi la usa, e quanto, è la base per controllarne l'accesso.

## !Riepilogo

- Ogni accesso passa per identificazione, autenticazione, autorizzazione e registrazione. Le identità comprendono persone, servizi e dispositivi; quelle non umane sono le più numerose e le meno controllate.
- Il ciclo di vita delle identità (ingresso, spostamento, uscita) va automatizzato a partire dall'anagrafica del personale, e governato con approvazioni, separazione dei compiti e revisioni periodiche.
- I fattori di autenticazione sono conoscenza, possesso e inerenza; i livelli di garanzia (AAL del NIST, livelli eIDAS) vanno proporzionati al rischio.
- Le regole moderne sulle password privilegiano la lunghezza, vietano le password comuni e compromesse ed eliminano composizione obbligatoria e scadenze; i gestori di password risolvono il riuso. Gli attacchi in linea (forza bruta, spraying, credential stuffing) e non in linea si aggiungono a phishing e infostealer.
- SMS e chiamate sono i secondi fattori più deboli; TOTP è migliore; le notifiche push richiedono la corrispondenza numerica contro la stanchezza da MFA. Il phishing con proxy inverso supera tutti questi fattori rubando il cookie di sessione.
- Le passkey FIDO2 usano una coppia di chiavi per sito e firmano una sfida legata all'origine: non c'è nulla da rubare sul server, da riusare o da inoltrare. La biometria è adatta allo sblocco locale, non come segreto verificato da un server.
- La federazione con SAML e OpenID Connect centralizza l'autenticazione presso un fornitore di identità, che diventa il bersaglio più prezioso; SPID, CIE e il portafoglio europeo sono la federazione nazionale ed europea. Nei domini Windows Kerberos autentica con i ticket, senza inviare la password ai servizi.
- I modelli di autorizzazione sono DAC, MAC, RBAC, ABAC e ReBAC; minimo privilegio, rifiuto per difetto, necessità di sapere, separazione dei compiti e mediazione completa valgono per tutti.
- Gli accessi privilegiati richiedono account separati, privilegi just in time, casseforti delle credenziali, modello a livelli e accesso di emergenza; 802.1X estende il controllo delle identità ai dispositivi in rete.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Una docente digita il proprio indirizzo di posta, inserisce la password, approva una notifica sul telefono e modifica un voto, operazione che viene registrata. Indica in quale momento avvengono identificazione, autenticazione, autorizzazione e registrazione.</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Quali di queste combinazioni sono vera autenticazione a più fattori? Password e PIN; password e codice SMS; smart card e PIN; passkey sbloccata con l'impronta; password e domanda di sicurezza.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Una scuola impone password di almeno 8 caratteri con una maiuscola, una cifra e un simbolo, da cambiare ogni 60 giorni, e vieta di incollarle. Valuta la politica alla luce delle linee guida NIST SP 800-63B-4 e proponine una migliore.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Distingui forza bruta in linea, password spraying, credential stuffing e attacco non in linea. Per ciascuno indica una difesa efficace e un segnale che permette di rilevarlo nei registri.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Nel controllo delle password compromesse con l'anonimato k, il client invia i primi 5 caratteri esadecimali dello SHA-1. Quanti bit rivela? In quanti gruppi è diviso l'elenco, e perché il servizio non può sapere quale password è stata controllata?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Perché un verificatore TOTP accetta anche i codici dell'intervallo precedente e successivo, e perché deve rifiutare un codice già usato? Che cosa succede se un attaccante ruba dal server il database dei segreti TOTP, e perché questo non accade con le passkey?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Ricostruisci l'attacco a Uber del 2022 e indica, per ciascun passo, il controllo che l'avrebbe fermato.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>8.</b> Spiega perché il phishing con proxy inverso supera password, SMS, TOTP e notifiche push, e perché non funziona contro le passkey. Che cosa può ancora tentare l'attaccante contro un servizio che usa le passkey?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Che cosa sono FAR e FRR? Come si sceglie il compromesso per lo sblocco di un telefono e per l'accesso a un caveau? Perché un'impronta digitale non è un buon segreto da verificare su un server?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Elenca tre vantaggi e un rischio della federazione delle identità. Che cos'è un attacco Golden SAML, e quali difese lo rendono più difficile?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Descrivi i passi di un'autenticazione Kerberos. Perché la password non viaggia sulla rete? Che cosa può fare un attaccante che conosce la chiave dell'account <code>krbtgt</code>?</p>
<p class="esercizio"><span class="liv">◆</span> <b>12.</b> Scegli il modello di autorizzazione più adatto: i documenti classificati di un ministero; la condivisione di cartelle tra studenti; i permessi del personale di un ospedale per reparto e turno; i permessi dei dipendenti di un'azienda di cinquanta persone.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Nella segreteria di una scuola le operazioni sono: inserire un fornitore, registrare una fattura, approvare un pagamento, gestire gli account. Progetta i ruoli in modo da rispettare la separazione dei compiti con tre persone, e spiega quale errore contiene il ruolo <code>dsga</code> del laboratorio.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> Progetta la gestione degli accessi privilegiati per i due tecnici informatici di una scuola, che amministrano il dominio, il firewall e il registro elettronico. Considera account, postazioni, privilegi temporanei, credenziali dei servizi e accesso di emergenza.</p>

## !Laboratorio di programmazione

I laboratori richiedono Python con le librerie `argon2-cffi` e `cryptography` (`pip install argon2-cffi cryptography` in un ambiente virtuale) e il programma `sqlite3`.

### Codici TOTP da zero

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Realizza gli algoritmi HOTP e TOTP con la sola libreria standard, verificali con i vettori di prova delle RFC 4226 e 6238, e scrivi un verificatore lato server con tolleranza sull'orologio e protezione dal riuso dei codici.</p>

Il troncamento dinamico sceglie quattro byte dell'HMAC in una posizione indicata dagli ultimi quattro bit dello stesso HMAC, ne tiene 31 bit (per evitare problemi con i numeri con segno) e riduce il risultato al numero di cifre voluto. Il verificatore memorizza l'ultimo intervallo usato da ciascun utente, così che un codice intercettato non possa essere riutilizzato nemmeno nei pochi secondi in cui è ancora valido.

```python
"""HOTP e TOTP (RFC 4226 e 6238) scritti da zero e verificati con le RFC."""
import base64
import hashlib
import hmac
import secrets
import struct


def hotp(chiave: bytes, contatore: int, cifre: int = 6) -> str:
    mac = hmac.new(chiave, struct.pack(">Q", contatore), hashlib.sha1).digest()
    inizio = mac[-1] & 0x0F                # troncamento dinamico: gli ultimi 4 bit
    blocco = mac[inizio:inizio + 4]        # indicano da dove prendere 4 byte
    codice = struct.unpack(">I", blocco)[0] & 0x7FFFFFFF
    return str(codice % 10 ** cifre).zfill(cifre)


def totp(chiave: bytes, istante: float, passo: int = 30, **kw) -> str:
    return hotp(chiave, int(istante) // passo, **kw)


# 1. vettori di prova delle RFC (chiave ASCII "12345678901234567890")
K = b"12345678901234567890"
attesi_4226 = ["755224", "287082", "359152", "969429", "338314",
               "254676", "287922", "162583", "399871", "520489"]
ok = all(hotp(K, i) == c for i, c in enumerate(attesi_4226))
print(f"1. RFC 4226, contatori 0-9: {'tutti corretti' if ok else 'ERRORE'}")
VETTORI_6238 = [(59, "94287082"), (1111111109, "07081804"),
                (1234567890, "89005924"), (2000000000, "69279037"),
                (20000000000, "65353130")]
for t, atteso in VETTORI_6238:
    c = totp(K, t, cifre=8)
    print(f"   RFC 6238, t = {t:>11}: {c} {'ok' if c == atteso else 'ERRORE'}")

# 2. registrazione: segreto casuale condiviso tramite codice QR
segreto = secrets.token_bytes(20)
b32 = base64.b32encode(segreto).decode().rstrip("=")
print("\n2. URI per il codice QR (il segreto è mostrato una sola volta):")
print(f"   otpauth://totp/Registro:docente.rossi?secret={b32[:8]}…&issuer=Registro")


class Verificatore:
    """Accetta i codici del passo corrente e di quello adiacente, una volta sola."""

    def __init__(self, chiave: bytes):
        self.chiave, self.ultimo_passo = chiave, -1

    def verifica(self, codice: str, adesso: float) -> str:
        passo = int(adesso) // 30
        for p in (passo - 1, passo, passo + 1):   # tolleranza sull'orologio
            if hmac.compare_digest(hotp(self.chiave, p), codice):
                if p <= self.ultimo_passo:
                    return "rifiutato: codice già usato"
                self.ultimo_passo = p
                return f"accettato (passo {p - passo:+d})"
        return "rifiutato: codice errato"


adesso = 1_800_000_015                 # un istante fisso, a metà di un passo
v = Verificatore(segreto)
codice = totp(segreto, adesso)
print("\n3. verifica lato server")
print(f"   {'codice corretto':<27}", v.verifica(codice, adesso))
print(f"   {'stesso codice riusato':<27}", v.verifica(codice, adesso + 5))
for ritardo in (40, 70):               # altri utenti, con il telefono indietro
    w = Verificatore(segreto)
    esito = w.verifica(totp(segreto, adesso - ritardo), adesso)
    print(f"   {f'telefono indietro di {ritardo} s':<27}", esito)
print(f"   {'codice inventato':<27}", v.verifica("123456", adesso + 40))

# 4. quanto resiste a chi tira a indovinare
print("\n4. tentativi a caso contro un codice di 6 cifre")
p = 3 / 10 ** 6                        # tre codici validi su un milione
for tentativi in (5, 100, 10_000):
    print(f"   {tentativi:>6} tentativi: probabilità di successo "
          f"{1 - (1 - p) ** tentativi:.4%}")
```

```text
1. RFC 4226, contatori 0-9: tutti corretti
   RFC 6238, t =          59: 94287082 ok
   RFC 6238, t =  1111111109: 07081804 ok
   RFC 6238, t =  1234567890: 89005924 ok
   RFC 6238, t =  2000000000: 69279037 ok
   RFC 6238, t = 20000000000: 65353130 ok

2. URI per il codice QR (il segreto è mostrato una sola volta):
   otpauth://totp/Registro:docente.rossi?secret=QE3SICKN…&issuer=Registro

3. verifica lato server
   codice corretto             accettato (passo +0)
   stesso codice riusato       rifiutato: codice già usato
   telefono indietro di 40 s   accettato (passo -1)
   telefono indietro di 70 s   rifiutato: codice errato
   codice inventato            rifiutato: codice errato

4. tentativi a caso contro un codice di 6 cifre
        5 tentativi: probabilità di successo 0.0015%
      100 tentativi: probabilità di successo 0.0300%
    10000 tentativi: probabilità di successo 2.9555%
```

L'implementazione coincide con tutti i vettori di prova, compreso quello del 2603, che verifica la corretta gestione dei contatori oltre i 32 bit. La tolleranza di un intervallo accetta un telefono indietro di 40 secondi, ma non di 70. L'ultima parte mostra perché il server deve limitare i tentativi: con tre codici validi su un milione, cinque tentativi hanno una probabilità di successo trascurabile, diecimila no. Estensioni: generare il codice QR con la libreria `qrcode` e registrarlo nell'app di autenticazione del proprio telefono, verificando che i codici coincidano; aggiungere un limite di cinque tentativi ogni quindici minuti; generare dieci codici di recupero monouso, memorizzati con un hash.

### Il database delle password rubato

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Simula il furto del database delle password di un piccolo servizio e misura quante password un attaccante recupera con un dizionario di varianti, quando le impronte sono calcolate con SHA-256 senza sale, con SHA-256 con sale e con Argon2id.</p>

Il dizionario combina ventidue parole comuni con anni, numeri e simboli in fondo e con l'iniziale maiuscola: è una versione in miniatura delle regole di trasformazione usate dagli strumenti reali come hashcat e John the Ripper, che applicano migliaia di regole a elenchi di centinaia di milioni di password rubate.

```python
"""Un database di password rubato: SHA-256 senza sale, con sale, e Argon2id."""
import hashlib
import itertools
import os
import time

from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError

# password scelte dagli utenti (sconosciute all'attaccante)
UTENTI = {"anna": "Estate2025!", "bruno": "juventus10", "carla": "Password1",
          "dario": "juventus10", "elena": "Cedro-Luna-Vela-42",
          "franco": "Milano1987"}

# un dizionario come quelli usati davvero: parole comuni con varianti
PAROLE = ["password", "estate", "inverno", "juventus", "milan", "inter", "roma",
          "milano", "torino", "napoli", "amore", "ciao", "qwerty", "admin", "scuola",
          "calcio", "mario", "giulia", "luca", "francesca", "ferrari", "dragon"]
SUFFISSI = ["", "1", "10", "12", "123", "!", "1!"] + \
           [str(a) + f for a in range(1970, 2027) for f in ("", "!")]


def candidati():
    for parola, suffisso in itertools.product(PAROLE, SUFFISSI):
        for forma in (parola, parola.capitalize()):
            yield forma + suffisso


N = sum(1 for _ in candidati())
print(f"dizionario: {len(PAROLE)} parole × {len(SUFFISSI)} suffissi × 2 forme "
      f"= {N} candidati\n")

# 1. SHA-256 senza sale: password uguali hanno hash uguali
senza_sale = {u: hashlib.sha256(p.encode()).hexdigest() for u, p in UTENTI.items()}
print("1. SHA-256 senza sale")
uguali = senza_sale["bruno"] == senza_sale["dario"]
print("   bruno e dario hanno lo stesso hash:", uguali)
inverso = {h: u for u, h in senza_sale.items()}
t0 = time.perf_counter()
trovate = {}
for c in candidati():               # un solo calcolo per candidato vale per tutti
    h = hashlib.sha256(c.encode()).hexdigest()
    if h in inverso:
        trovate.update({u: c for u, x in senza_sale.items() if x == h})
dt = time.perf_counter() - t0
velocita = f"{N / dt:,.0f}".replace(",", ".")
print(f"   {N} candidati in {dt * 1000:.1f} ms ({velocita} al secondo, un solo core)")
print("   trovate:", ", ".join(f"{u}={p}" for u, p in sorted(trovate.items())[:3]))
print("          ", ", ".join(f"{u}={p}" for u, p in sorted(trovate.items())[3:]))

# 2. SHA-256 con sale: ogni utente va attaccato separatamente
sali = {u: os.urandom(16) for u in UTENTI}
con_sale = {u: hashlib.sha256(sali[u] + p.encode()).hexdigest()
            for u, p in UTENTI.items()}
t0 = time.perf_counter()
trovate = {}
for u, h in con_sale.items():
    for c in candidati():
        if hashlib.sha256(sali[u] + c.encode()).hexdigest() == h:
            trovate[u] = c
            break
print(f"\n2. SHA-256 con sale: {(time.perf_counter() - t0) * 1000:.1f} ms, "
      f"trovate {len(trovate)} su {len(UTENTI)}")
print("   le stesse: il sale obbliga a ripetere il lavoro per ogni utente,")
print("   ma non rende più lento il singolo tentativo")

# 3. Argon2id con i parametri minimi raccomandati da OWASP (19 MiB, 2 passaggi)
ph = PasswordHasher(memory_cost=19 * 1024, time_cost=2, parallelism=1)
t0 = time.perf_counter()
hash_anna = ph.hash(UTENTI["anna"])
campione = list(itertools.islice(candidati(), 40))
for c in campione:
    try:
        ph.verify(hash_anna, c)
    except VerifyMismatchError:
        pass
al_secondo = len(campione) / (time.perf_counter() - t0)
print(f"\n3. Argon2id: {hash_anna[:31]}…")
print(f"   {al_secondo:.0f} tentativi al secondo: l'intero dizionario richiede "
      f"{N / al_secondo / 60:.0f} minuti per UN utente")
rapporto = (N / dt) / al_secondo
print(f"   ogni tentativo costa circa {rapporto:,.0f} volte più che con SHA-256"
      .replace(",", "."))
miliardo = 10 ** 9                  # ordine di grandezza di un dizionario reale
print(f"   un miliardo di candidati su un core: {miliardo / (N / dt) / 60:.0f} minuti"
      f" con SHA-256,\n   {miliardo / al_secondo / 86400:.0f} giorni con Argon2id")
print("\n4. elena (quattro parole casuali, 18 caratteri) non è in nessun dizionario")
```

```text
dizionario: 22 parole × 121 suffissi × 2 forme = 5324 candidati

1. SHA-256 senza sale
   bruno e dario hanno lo stesso hash: True
   5324 candidati in 3.0 ms (1.777.046 al secondo, un solo core)
   trovate: anna=Estate2025!, bruno=juventus10, carla=Password1
           dario=juventus10, franco=Milano1987

2. SHA-256 con sale: 5.2 ms, trovate 5 su 6
   le stesse: il sale obbliga a ripetere il lavoro per ogni utente,
   ma non rende più lento il singolo tentativo

3. Argon2id: $argon2id$v=19$m=19456,t=2,p=1$…
   40 tentativi al secondo: l'intero dizionario richiede 2 minuti per UN utente
   ogni tentativo costa circa 44.369 volte più che con SHA-256
   un miliardo di candidati su un core: 9 minuti con SHA-256,
   289 giorni con Argon2id

4. elena (quattro parole casuali, 18 caratteri) non è in nessun dizionario
```

Cinque password su sei cadono in pochi millisecondi con SHA-256, con o senza sale: le password che "rispettano le regole" come `Estate2025!` e `Password1` sono proprio quelle che i dizionari prevedono. Senza sale, inoltre, chi ha la stessa password ha la stessa impronta, e un solo calcolo basta per tutti gli utenti. Il sale impedisce questo e le tabelle precalcolate, ma non rallenta il singolo tentativo; Argon2id sì, di decine di migliaia di volte, e trasforma minuti in mesi. Nessuna funzione però salva una password presente nel dizionario: Argon2id compra tempo, la vera difesa è una password lunga e casuale, generata da un gestore di password, come quella di Elena, o meglio ancora una passkey. Le velocità sono misurate su un solo core di processore: una scheda grafica moderna calcola miliardi di SHA-256 al secondo, mentre i 19 MiB di memoria richiesti da Argon2id per ogni tentativo ne limitano fortemente il parallelismo. Estensioni: aggiungere bcrypt con fattore di costo 12 e confrontarlo; aumentare la memoria di Argon2id a 64 MiB e misurare l'effetto; realizzare il controllo con l'anonimato k su un elenco locale di impronte SHA-1.

### Perché le passkey resistono al phishing

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆◆</span> Simula in forma semplificata il protocollo WebAuthn, con un server, un browser e un autenticatore che firma con Ed25519; verifica un accesso legittimo, il rifiuto di una risposta reinviata e il fallimento di una pagina di phishing che inoltra la sfida, e confronta il risultato con il phishing di password e codici TOTP.</p>

La simulazione conserva gli elementi essenziali del protocollo reale: una chiave per ogni dominio, la sfida monouso, l'origine inserita dal browser nei dati firmati, l'impronta del dominio e il contatore nei dati dell'autenticatore. WebAuthn reale usa anche la codifica CBOR, le attestazioni del produttore e diversi algoritmi di firma, ma la logica di sicurezza è la stessa.

```python
"""Perché le passkey resistono al phishing: una simulazione semplificata di WebAuthn.

Il server invia una sfida casuale; l'autenticatore la firma con una chiave privata
creata solo per quel sito, insieme all'origine della pagina che il browser sta
mostrando. Un sito di phishing che inoltra la sfida non ottiene nulla di utile.
"""
import hashlib
import hmac
import json
import os
from urllib.parse import urlparse

from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey

RP_ID = "registro.scuola.example"                 # il sito legittimo
ORIGINE = "https://registro.scuola.example"


class Autenticatore:
    """Telefono o chiave di sicurezza: una coppia di chiavi per ogni sito."""

    def __init__(self):
        self.chiavi, self.contatore = {}, 0

    def registra(self, rp_id):
        self.chiavi[rp_id] = Ed25519PrivateKey.generate()
        return self.chiavi[rp_id].public_key()    # al server va solo la pubblica

    def firma(self, rp_id, dati_client: bytes):
        if rp_id not in self.chiavi:
            return None                           # nessuna credenziale per quel sito
        self.contatore += 1
        dati_aut = hashlib.sha256(rp_id.encode()).digest() + \
            self.contatore.to_bytes(4, "big")
        messaggio = dati_aut + hashlib.sha256(dati_client).digest()
        return dati_aut, self.chiavi[rp_id].sign(messaggio)


def browser_accede(autenticatore, pagina: str, rp_id: str, sfida: str):
    """Il browser, non l'utente, decide l'origine e verifica il dominio richiesto."""
    url = urlparse(pagina)
    host, origine = url.hostname, f"{url.scheme}://{url.netloc}"
    if host != rp_id and not host.endswith("." + rp_id):
        return "rifiutata dal browser (dominio diverso)"
    dati_client = json.dumps({"tipo": "webauthn.get", "sfida": sfida,
                              "origine": origine}).encode()
    risposta = autenticatore.firma(rp_id, dati_client)
    return risposta and (dati_client, *risposta)


class Server:
    def __init__(self, chiave_pubblica):
        self.chiave, self.sfide, self.ultimo_contatore = chiave_pubblica, set(), 0

    def nuova_sfida(self) -> str:
        sfida = os.urandom(32).hex()
        self.sfide.add(sfida)
        return sfida

    def verifica(self, dati_client, dati_aut, firma) -> str:
        c = json.loads(dati_client)
        if c["sfida"] not in self.sfide:
            return "rifiutato: sfida sconosciuta o già usata"
        self.sfide.discard(c["sfida"])
        if c["origine"] != ORIGINE:
            return f"rifiutato: origine {c['origine']}"
        if dati_aut[:32] != hashlib.sha256(RP_ID.encode()).digest():
            return "rifiutato: dominio sbagliato"
        try:
            self.chiave.verify(firma, dati_aut + hashlib.sha256(dati_client).digest())
        except InvalidSignature:
            return "rifiutato: firma non valida"
        contatore = int.from_bytes(dati_aut[32:36], "big")
        if contatore <= self.ultimo_contatore:
            return "rifiutato: contatore non crescente (autenticatore clonato?)"
        self.ultimo_contatore = contatore
        return "ACCESSO CONSENTITO"


telefono = Autenticatore()
server = Server(telefono.registra(RP_ID))

print("1. accesso dal sito vero")
r = browser_accede(telefono, ORIGINE + "/login", RP_ID, server.nuova_sfida())
print("  ", server.verifica(*r))

print("2. la stessa risposta reinviata da chi l'ha intercettata")
print("  ", server.verifica(*r))

print("3. phishing: la pagina falsa inoltra la sfida vera alla vittima")
falso = "https://registro-scuola.example-login.net/login"
sfida = server.nuova_sfida()
print("   credenziale del sito vero: ",
      browser_accede(telefono, falso, RP_ID, sfida))
print("   credenziale del sito falso:",
      browser_accede(telefono, falso, "example-login.net", sfida) or
      "non esiste, il telefono non firma")

print("4. confronto: la stessa pagina falsa contro password e codice TOTP")
segreto = os.urandom(20)


def codice_totp(passo: int) -> str:
    mac = hmac.new(segreto, passo.to_bytes(8, "big"), "sha1").digest()
    return str(int.from_bytes(mac[-4:], "big") % 10 ** 6).zfill(6)


digitati = ("Estate2025!", codice_totp(1000))   # la vittima li scrive nella pagina
inoltrati = digitati                            # il proxy li ripete al sito vero
valido = inoltrati == ("Estate2025!", codice_totp(1000))
print("   il sito vero riceve password e codice:",
      "accesso all'ATTACCANTE" if valido else "rifiutato")
```

```text
1. accesso dal sito vero
   ACCESSO CONSENTITO
2. la stessa risposta reinviata da chi l'ha intercettata
   rifiutato: sfida sconosciuta o già usata
3. phishing: la pagina falsa inoltra la sfida vera alla vittima
   credenziale del sito vero:  rifiutata dal browser (dominio diverso)
   credenziale del sito falso: non esiste, il telefono non firma
4. confronto: la stessa pagina falsa contro password e codice TOTP
   il sito vero riceve password e codice: accesso all'ATTACCANTE
```

L'accesso legittimo riesce e la stessa risposta, reinviata da chi l'avesse intercettata, è rifiutata perché la sfida è già stata usata. La pagina di phishing fallisce in due modi indipendenti: se chiede una firma per il dominio vero, il browser si rifiuta perché la pagina appartiene a un altro dominio; se chiede una firma per il proprio dominio, il telefono non ha alcuna chiave per quel sito. E anche se un browser compromesso la producesse, il server la rifiuterebbe per l'origine sbagliata. La stessa pagina di phishing, con password e TOTP, ottiene invece l'accesso: l'utente non può accorgersi della differenza, e la protezione deve venire dal protocollo, non dalla sua attenzione. Estensioni: usare una vera passkey con la libreria `webauthn` di Python e un piccolo server Flask in locale; aggiungere la registrazione con la verifica dell'attestazione; simulare la clonazione dell'autenticatore e il rilevamento tramite il contatore.

### La revisione degli accessi

<p class="esercizio"><span class="lang">SQL</span><span class="liv">◆◆</span> Modella in SQLite persone, account, ruoli con ereditarietà, permessi e regole di separazione dei compiti, e scrivi le query di una revisione periodica degli accessi: account orfani o di persone uscite, violazioni della separazione dei compiti, privilegi elevati inutilizzati e titolari effettivi di un permesso critico.</p>

La vista `effettivi` calcola i permessi reali di ogni utente seguendo l'ereditarietà dei ruoli con una CTE ricorsiva (capitolo 19): è il passaggio che le revisioni manuali di solito saltano, ed è proprio lì che si nascondono i problemi.

```sql
-- accessi.sql - revisione periodica degli accessi (RBAC) in SQLite
-- eseguire con: sqlite3 < accessi.sql
.mode column
.headers on

CREATE TABLE persona (id TEXT PRIMARY KEY, nome TEXT, stato TEXT);   -- dall'HR
CREATE TABLE account (utente TEXT PRIMARY KEY, persona TEXT, attivo INTEGER,
                      ultimo_accesso DATE);
CREATE TABLE ruolo (nome TEXT PRIMARY KEY, eredita TEXT REFERENCES ruolo(nome));
CREATE TABLE permesso_ruolo (ruolo TEXT, permesso TEXT);
CREATE TABLE assegnazione (utente TEXT, ruolo TEXT);
CREATE TABLE incompatibili (p1 TEXT, p2 TEXT);       -- separazione dei compiti

INSERT INTO persona VALUES ('P1', 'Anna Bianchi', 'in servizio'),
  ('P2', 'Bruno Neri', 'in servizio'), ('P3', 'Carla Verdi', 'cessata'),
  ('P4', 'Dario Rossi', 'in servizio'), ('P5', 'Elena Gallo', 'in servizio');
INSERT INTO account VALUES ('a.bianchi', 'P1', 1, '2026-11-28'),
  ('b.neri', 'P2', 1, '2026-11-30'), ('c.verdi', 'P3', 1, '2026-09-14'),
  ('d.rossi', 'P4', 1, '2026-12-01'), ('e.gallo', 'P5', 1, '2026-06-02'),
  ('backup_svc', NULL, 1, '2026-12-02'), ('test2019', NULL, 1, '2019-05-10');
INSERT INTO ruolo VALUES ('dipendente', NULL), ('segreteria', 'dipendente'),
  ('contabilita', 'dipendente'), ('dsga', 'contabilita'),
  ('amministratore_it', 'dipendente');
INSERT INTO permesso_ruolo VALUES ('dipendente', 'leggi_circolari'),
  ('segreteria', 'gestisci_iscrizioni'), ('contabilita', 'crea_fornitore'),
  ('contabilita', 'registra_fattura'), ('dsga', 'approva_pagamento'),
  ('amministratore_it', 'gestisci_utenti');
INSERT INTO assegnazione VALUES ('a.bianchi', 'segreteria'),
  ('b.neri', 'contabilita'), ('c.verdi', 'segreteria'), ('d.rossi', 'dsga'),
  ('e.gallo', 'amministratore_it'), ('e.gallo', 'contabilita'),
  ('test2019', 'amministratore_it');
INSERT INTO incompatibili VALUES ('crea_fornitore', 'approva_pagamento'),
  ('gestisci_utenti', 'registra_fattura');

-- permessi effettivi: i ruoli ereditano i permessi dei ruoli "genitori"
CREATE VIEW effettivi AS
WITH RECURSIVE catena(utente, ruolo) AS (
    SELECT utente, ruolo FROM assegnazione
    UNION
    SELECT c.utente, r.eredita FROM catena c JOIN ruolo r ON r.nome = c.ruolo
    WHERE r.eredita IS NOT NULL
)
SELECT DISTINCT c.utente, p.permesso FROM catena c
JOIN permesso_ruolo p ON p.ruolo = c.ruolo;

.print '== 1. account attivi di persone cessate o senza titolare'
SELECT a.utente, COALESCE(p.nome || ' (' || p.stato || ')', '-- nessuno') AS titolare,
       a.ultimo_accesso
FROM account a LEFT JOIN persona p ON p.id = a.persona
WHERE a.attivo = 1 AND (p.stato = 'cessata' OR p.id IS NULL);

.print ''
.print '== 2. violazioni della separazione dei compiti'
SELECT e1.utente, e1.permesso AS permesso_1, e2.permesso AS permesso_2
FROM effettivi e1 JOIN effettivi e2 ON e1.utente = e2.utente
JOIN incompatibili i ON i.p1 = e1.permesso AND i.p2 = e2.permesso;

.print ''
.print '== 3. privilegi elevati non usati da più di 90 giorni'
SELECT DISTINCT a.utente, e.permesso, a.ultimo_accesso,
       CAST(julianday('2026-12-03') - julianday(a.ultimo_accesso) AS INTEGER)
           AS giorni
FROM account a JOIN effettivi e ON e.utente = a.utente
WHERE e.permesso IN ('approva_pagamento', 'gestisci_utenti')
  AND julianday('2026-12-03') - julianday(a.ultimo_accesso) > 90;

.print ''
.print '== 4. chi può approvare i pagamenti (anche per eredità di ruolo)'
SELECT utente FROM effettivi WHERE permesso = 'approva_pagamento';
```

```text
== 1. account attivi di persone cessate o senza titolare
utente      titolare               ultimo_accesso
----------  ---------------------  --------------
c.verdi     Carla Verdi (cessata)  2026-09-14
backup_svc  -- nessuno             2026-12-02
test2019    -- nessuno             2019-05-10

== 2. violazioni della separazione dei compiti
utente   permesso_1       permesso_2
-------  ---------------  -----------------
d.rossi  crea_fornitore   approva_pagamento
e.gallo  gestisci_utenti  registra_fattura

== 3. privilegi elevati non usati da più di 90 giorni
utente    permesso         ultimo_accesso  giorni
--------  ---------------  --------------  ------
e.gallo   gestisci_utenti  2026-06-02      184
test2019  gestisci_utenti  2019-05-10      2764

== 4. chi può approvare i pagamenti (anche per eredità di ruolo)
utente
-------
d.rossi
```

Le quattro query trovano in pochi millisecondi problemi che una revisione a occhio difficilmente vedrebbe. Carla ha lasciato la scuola a settembre ma il suo account è attivo; `test2019` è un account di prova dimenticato con privilegi di amministratore, il bersaglio perfetto per un attaccante; `backup_svc` è un account di servizio senza un titolare responsabile. Dario viola la separazione dei compiti senza che nessuno gliel'abbia assegnata: il ruolo `dsga` eredita da `contabilita` il permesso di creare fornitori e aggiunge quello di approvare i pagamenti, un errore di progettazione dei ruoli e non dell'assegnazione. Elena, amministratrice informatica, ha anche il ruolo di contabilità e non accede da sei mesi. Estensioni: aggiungere una tabella delle decisioni del responsabile (confermato, revocato) e un rapporto delle revisioni non completate; registrare con un trigger chi ha modificato le assegnazioni; generare il rapporto in formato CSV per ciascun responsabile.

## !Progetto del capitolo

!!! progetto "Progetto: il servizio di identità della scuola"
    **Obiettivo.** Realizzare in un laboratorio isolato un servizio di identità centralizzato per una scuola, con accesso unico, autenticazione forte e gestione del ciclo di vita, usando un fornitore di identità open source come Keycloak o Authentik.

    **Requisiti funzionali.**

    1. Un fornitore di identità con utenti e gruppi (studenti, docenti, segreteria, tecnici) e due applicazioni collegate: una tramite OpenID Connect (per esempio un'applicazione web realizzata nei capitoli 17 e 18) e una tramite SAML.
    2. Autenticazione con password conformi a NIST SP 800-63B-4 e controllo delle password compromesse; MFA obbligatoria per docenti e segreteria, con TOTP e passkey; passkey legate al dispositivo per i tecnici.
    3. Ruoli applicativi derivati dai gruppi, con almeno una regola di separazione dei compiti verificata dall'applicazione.
    4. Uno script che sincronizzi gli utenti da un file CSV dell'anagrafica (ingresso, cambio di classe o di ruolo, uscita), disattivando subito gli account delle persone uscite.
    5. Un rapporto mensile di revisione degli accessi, con le anomalie del laboratorio del capitolo.

    **Requisiti di sicurezza.** Accesso amministrativo al fornitore di identità solo da una rete dedicata e con chiave di sicurezza; limiti ai tentativi di accesso e avvisi sugli accessi anomali; registri inviati a un sistema separato; procedura documentata di recupero dell'account che non indebolisca la MFA.

    **Collegamento con la sicurezza.** Una relazione con il modello delle minacce del servizio di identità: che cosa succede se viene rubata la password di uno studente, di un docente, di un tecnico, o la chiave di firma del fornitore di identità; e una prova pratica di phishing con proxy inverso, in laboratorio isolato, contro un account con TOTP e uno con passkey.

    **Valutazione suggerita.** Configurazione e integrazione (30%), autenticazione e MFA (25%), ciclo di vita e revisione (20%), modello delle minacce e prova (25%).

## !Soluzioni degli esercizi di teoria

1. Identificazione: l'indirizzo di posta. Autenticazione: la password e l'approvazione sul telefono (due fattori). Autorizzazione: il controllo che la docente possa modificare quel voto, in quella classe e in quella materia, eseguito dal server al momento della modifica. Registrazione: la scrittura nel registro di chi ha modificato il voto, quando e da dove.
2. Password e PIN: no, due fattori di conoscenza. Password e SMS: sì, conoscenza e possesso del numero, anche se debole. Smart card e PIN: sì, possesso e conoscenza. Passkey con impronta: sì, possesso del dispositivo e inerenza (o conoscenza, se si usa il PIN). Password e domanda di sicurezza: no, due fattori di conoscenza, e la risposta è spesso reperibile in rete.
3. La lunghezza minima è troppo bassa se la password è l'unico fattore (servono 15 caratteri); le regole di composizione e la scadenza periodica producono password prevedibili e incrementali e sono sconsigliate; vietare di incollare ostacola i gestori di password. Politica migliore: almeno 15 caratteri (o 8 con MFA), nessuna regola di composizione, controllo contro un elenco di password comuni e compromesse, cambio solo in caso di compromissione, gestore di password consigliato, MFA per gli account con accesso ai dati personali.
4. Forza bruta in linea: molti tentativi su un account; difesa: limiti di frequenza e blocchi progressivi; segnale: molti fallimenti per un account. Spraying: poche password comuni su molti account; difesa: elenco di password vietate e MFA; segnale: fallimenti distribuiti su molti account dagli stessi indirizzi. Stuffing: coppie rubate altrove; difesa: MFA, controllo delle password compromesse; segnale: molti account diversi, molti dei quali inesistenti, da reti di proxy. Non in linea: impronte rubate; difesa: Argon2id con sale e password lunghe; segnale: nessuno nei registri di accesso, bisogna rilevare il furto del database.
5. 5 caratteri esadecimali = 20 bit: l'elenco è diviso in 2<sup>20</sup> = 1 048 576 gruppi. Ogni gruppo contiene centinaia di impronte, tutte restituite al client: il servizio sa solo che la password è una tra quelle centinaia, o nessuna di esse, e non riceve mai l'impronta completa.
6. Gli orologi del telefono e del server non sono perfettamente sincronizzati, e l'utente impiega qualche secondo a digitare. Il rifiuto del riuso impedisce che un codice intercettato, per esempio da un video o da un proxy, venga usato una seconda volta nel periodo di validità. Il segreto TOTP è condiviso: chi ruba il database dei segreti può generare i codici di tutti gli utenti. Con le passkey il server conserva solo chiavi pubbliche, inutili per autenticarsi.
7. Acquisto della password del collaboratore (rubata da un malware): rilevamento delle credenziali compromesse e postazioni protette. Bombardamento di notifiche push: corrispondenza numerica e limite alle richieste, o meglio passkey. Contatto su WhatsApp fingendosi il supporto: formazione e regola che il supporto non chiede mai di approvare accessi. Script con le credenziali di amministratore in una cartella condivisa: nessuna credenziale nei file, scansione dei segreti, minimo privilegio sulle condivisioni. Accesso al PAM con privilegi totali: MFA resistente al phishing anche sul PAM, privilegi just in time e monitoraggio delle sessioni amministrative.
8. Il proxy inoltra in tempo reale tutto ciò che la vittima inserisce o approva; il sito vero vede un'autenticazione corretta e consegna il cookie di sessione, che il proxy trattiene. Con le passkey il browser inserisce nei dati firmati l'origine reale della pagina e si rifiuta di usare la credenziale di un altro dominio: il proxy non ottiene una firma utilizzabile. L'attaccante può ancora attaccare la procedura di recupero dell'account, indurre la vittima a scegliere un metodo più debole se il sito lo consente, rubare il cookie di sessione con un infostealer sul computer della vittima o usare l'ingegneria sociale contro l'help desk.
9. FAR è la frequenza con cui il sistema accetta una persona sbagliata, FRR quella con cui rifiuta quella giusta; abbassare l'uno alza l'altro. Per un telefono si accetta un FAR basso ma non bassissimo, a favore della comodità, con un PIN come alternativa; per un caveau si privilegia un FAR bassissimo, accettando più rifiuti, e si combinano più fattori. Un'impronta non è segreta, si può copiare e non si può cambiare: se un server la verificasse, un database di impronte rubato comprometterebbe per sempre le persone coinvolte.
10. Vantaggi: un solo punto in cui imporre MFA e passkey; disattivazione immediata di tutti gli accessi di una persona; meno password per gli utenti e nessuna password nelle applicazioni. Rischio: la compromissione del fornitore di identità o della sua chiave di firma dà accesso a tutte le applicazioni. Golden SAML: con la chiave di firma dell'IdP l'attaccante fabbrica asserzioni valide per qualsiasi utente. Difese: chiavi di firma in moduli hardware, monitoraggio degli accessi all'IdP, verifica che ogni accesso alle applicazioni corrisponda a un'autenticazione registrata dall'IdP.
11. Il client chiede al servizio di autenticazione un TGT, cifrato con la chiave di `krbtgt`; poi presenta il TGT al servizio di concessione e riceve un ticket per il servizio voluto, cifrato con la chiave del servizio; infine presenta il ticket al servizio. La password serve solo a derivare la chiave dell'utente, che cifra la prima risposta: dimostrare di saperla decifrare equivale a dimostrare di conoscere la password. Con la chiave di `krbtgt` l'attaccante fabbrica TGT per qualsiasi utente, con qualsiasi gruppo e qualsiasi durata (*golden ticket*): il controllo completo del dominio, finché la chiave non viene cambiata due volte.
12. Documenti classificati: MAC, con livelli e categorie. Cartelle degli studenti: DAC o ReBAC, perché il proprietario decide le condivisioni. Ospedale: ABAC, perché contano reparto, turno, relazione di cura con il paziente e contesto di emergenza. Piccola azienda: RBAC, semplice da gestire e verificare.
13. Una persona inserisce i fornitori e registra le fatture; una seconda approva i pagamenti; una terza, il tecnico, gestisce gli account ma non ha permessi contabili. Il ruolo `dsga` eredita da `contabilita` il permesso di creare fornitori e aggiunge quello di approvare i pagamenti: chi lo possiede può creare un fornitore fittizio e pagarlo da solo. Il ruolo va ridefinito senza ereditarietà dalla contabilità, con i soli permessi di approvazione e di consultazione.
14. Ogni tecnico ha un account ordinario per posta e navigazione e un account amministrativo distinto, usato solo da una postazione dedicata, con passkey legata a una chiave di sicurezza. Nessun privilegio permanente: l'appartenenza ai gruppi di amministrazione si richiede per un intervento e scade dopo poche ore, con registrazione. Le password degli account di servizio e degli apparati sono in una cassaforte che le ruota, e gli script usano identità gestite o segreti letti dalla cassaforte. Un account di emergenza con password lunga in busta sigillata nella cassaforte del dirigente, con un avviso a ogni uso. Revisione trimestrale degli accessi e registri inviati a un sistema esterno.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 20 ore: identità e ciclo di vita (3 ore), password e attacchi (4 ore), MFA e passkey (4 ore), federazione, SPID e Kerberos (4 ore), autorizzazione e accessi privilegiati (5 ore), più il laboratorio.
    - **Partire dall'esperienza degli studenti**: tutti usano SPID o CIE, l'accesso con Google e le app di autenticazione; analizzare insieme che cosa succede, con gli strumenti per sviluppatori del browser aperti sulla scheda Rete, rende concreti i flussi di federazione.
    - **Le password degli studenti, senza vederle**: un esercizio con il servizio Pwned Passwords e l'anonimato k, o una stima della forza di frasi d'esempio con la libreria zxcvbn, è più efficace di qualsiasi regola imposta. Non si chiedono mai le password reali degli studenti.
    - **Passkey dal vivo**: creare una passkey su un servizio di prova (per esempio il sito dimostrativo webauthn.io) e osservare che cosa viene inviato al server mostra in pochi minuti la differenza con le password.
    - **Un laboratorio di identità**: Keycloak in un container permette di configurare in un'ora un fornitore di identità con OIDC, SAML, MFA e passkey; è la base del progetto del capitolo.
    - **Errori comuni**: confondere autenticazione e autorizzazione; considerare l'SMS sicuro quanto una passkey; pensare che la MFA renda innocuo il phishing; dimenticare le identità non umane; verificare i permessi solo nell'interfaccia.
    - **Verifica**: esercizi 1–5, 9 e 12 per lo scritto; 6–8, 10, 11, 13 e 14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- NIST, *SP 800-63-4, Digital Identity Guidelines*, 2025, e in particolare il volume B sull'autenticazione.
- Y. Wilson, A. Hingnikar, *Solving Identity Management in Modern Applications*, 2ª edizione, Apress. OAuth, OpenID Connect, SAML e il ciclo di vita delle identità.
- J. Richer, A. Sanso, *OAuth 2 in Action*, Manning.
- M. J. Haber, D. Rolls, *Identity Attack Vectors*, 2ª edizione, Apress. Gli attacchi alle identità e le difese.
- La documentazione della FIDO Alliance e il sito passkeys.dev; le regole tecniche di SPID e CIE pubblicate da AgID e dal Ministero dell'Interno.
- J. Garman, *Kerberos: The Definitive Guide*, O'Reilly.

