<p class="lead">Le applicazioni web sono il volto pubblico di quasi ogni organizzazione e il modo in cui i suoi dati più preziosi vengono consultati e modificati: registri elettronici, home banking, cartelle cliniche, negozi online, pannelli di amministrazione dei servizi cloud. Sono anche, per la stessa ragione, uno dei bersagli più attaccati. I capitoli 17 e 18 hanno presentato le tecnologie del web e le prime difese; questo capitolo le riprende dal punto di vista della sicurezza applicativa: le grandi famiglie di vulnerabilità, il principio comune che le spiega, il modo in cui si progettano e si verificano applicazioni resistenti, e gli strumenti con cui sviluppatori, tester e difensori trovano i difetti prima degli attaccanti. L'approccio è quello di chi costruisce: per ogni classe di errore, il meccanismo, le conseguenze e la correzione, verificata con test automatici.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - orientarti tra OWASP Top 10, ASVS, la guida ai test WSTG e la classifica dei rischi delle API;
    - spiegare il principio comune alle vulnerabilità di iniezione e applicare le difese corrette in ogni contesto;
    - codificare i dati in base al contesto di destinazione per prevenire l'XSS, e difendere le applicazioni dal CSRF;
    - progettare e verificare il controllo degli accessi di un'API, evitando IDOR e assegnazione di massa;
    - prevenire SSRF, XXE, deserializzazione insicura, attraversamento dei percorsi e caricamenti pericolosi;
    - riconoscere i difetti della logica applicativa e le condizioni di gara;
    - inserire SAST, DAST, analisi delle dipendenze e test di sicurezza nel ciclo di sviluppo, e conoscere i limiti dei WAF.

## La sicurezza delle applicazioni web

### Un'applicazione, molti confini

Una richiesta a un'applicazione web attraversa molti strati: il browser dell'utente, una rete di distribuzione dei contenuti con il suo firewall applicativo, i bilanciatori, il codice dell'applicazione e delle sue API, e infine i database, i file e i servizi interni. Ogni passaggio da uno strato all'altro è un **confine di fiducia** (capitolo 26), e le vulnerabilità nascono quasi sempre in uno di questi passaggi: un dato che arriva dall'esterno e viene trattato come fidato, un'azione eseguita senza verificare chi la chiede, un valore inserito in una pagina o in una query senza adattarlo al contesto.

<figure>
<img src="fig/c30_superficie.svg" alt="">
<figcaption>Figura – Gli strati di un'applicazione web e le tre regole che valgono a ogni confine: validare ciò che entra, autorizzare ogni azione sul server, codificare ciò che esce in base al contesto di destinazione.</figcaption>
</figure>

Tre regole riassumono gran parte della disciplina. **Validare l'input**: ogni dato esterno, compresi parametri, intestazioni, cookie, file caricati e risposte di altri servizi, ha un tipo, una lunghezza e un formato attesi, e ciò che non li rispetta si rifiuta, preferibilmente con elenchi di valori ammessi piuttosto che di valori vietati. **Autorizzare ogni azione**: il server decide, a ogni richiesta, se quell'utente può compiere quell'azione su quell'oggetto, senza fidarsi di ciò che il client dichiara. **Codificare l'output**: ogni dato inserito in un altro linguaggio, che sia SQL, HTML, una riga di comando o un documento XML, viene trasformato in modo che resti un dato e non diventi codice.

### I riferimenti

La comunità OWASP mantiene i riferimenti più usati della disciplina. La **Top 10**, presentata nel capitolo 18 nella versione 2025, è una classifica delle categorie di rischio più importanti, utile per la formazione e per le priorità, ma non è uno standard di verifica. Lo standard è l'**ASVS** (*Application Security Verification Standard*), la cui versione 5.0 è stata pubblicata nella primavera del 2025: un elenco di requisiti verificabili, organizzati in capitoli e in tre livelli, dal minimo per qualsiasi applicazione al livello per le applicazioni più critiche, che si usa per scrivere i requisiti di un progetto, per i contratti con i fornitori e per i collaudi. La **WSTG** (*Web Security Testing Guide*) descrive come verificare ciascun aspetto, e la **API Security Top 10**, aggiornata nel 2023, adatta la classifica alle API, dove il controllo degli accessi al singolo oggetto occupa il primo posto. Le *cheat sheet* di OWASP, infine, riassumono in poche pagine le difese per ogni argomento, e sono probabilmente la risorsa più utile per chi sviluppa.

## L'iniezione

### Il principio

Le vulnerabilità di **iniezione** hanno tutte la stessa origine: un programma costruisce un'istruzione in un altro linguaggio (una query SQL, un comando della shell, un modello di pagina, un'espressione LDAP) concatenando testo fisso e dati esterni, e l'interprete che la riceve non ha modo di distinguere gli uni dagli altri. Se i dati contengono caratteri che hanno un significato per quel linguaggio, come un apice per SQL, un punto e virgola per la shell o le parentesi graffe di un motore di template, l'istruzione cambia struttura, e chi controlla i dati controlla anche il comportamento dell'interprete.

<figure>
<img src="fig/c30_iniezione.svg" alt="">
<figcaption>Figura – Il principio dell'iniezione e della sua correzione: con una stringa costruita l'interprete riceve dati e codice mescolati; con una query parametrizzata riceve il codice e i dati su canali separati, e il dato non può cambiare la struttura dell'istruzione.</figcaption>
</figure>

La correzione segue dal principio: separare dati e codice con le interfacce che lo garantiscono, invece di tentare di "ripulire" i dati. Le principali famiglie e le rispettive difese sono:

| Iniezione | Dove si verifica | Difesa principale |
|---|---|---|
| SQL | query costruite con stringhe (capitolo 19) | query parametrizzate, ORM, elenchi di valori ammessi per nomi di colonne |
| comandi del sistema | chiamate alla shell con dati esterni (capitolo 12) | API del linguaggio invece della shell, elenchi di argomenti, `--` prima degli argomenti |
| template sul server | dati usati come modello invece che come variabile | i dati si passano sempre come variabili, mai come testo del modello; modalità sandbox |
| NoSQL | oggetti JSON con operatori inattesi nelle query | validazione rigorosa dei tipi: una stringa attesa non può essere un oggetto |
| LDAP e XPath | filtri costruiti con stringhe | codifica specifica o API parametrizzate |
| intestazioni HTTP | ritorni a capo nei valori delle intestazioni | rifiuto dei caratteri di controllo, API dei framework |

La validazione dell'input resta utile come difesa aggiuntiva: un numero di matricola che deve essere di sei cifre si può verificare con un'espressione regolare, e un dato che non la rispetta non arriva mai all'interprete. Ma non sostituisce la separazione: molti dati legittimi contengono apici, punti e virgola e parentesi, come il cognome D'Angelo.

!!! storia "Log4Shell: quando registrare un dato significava eseguirlo"
    Il 9 dicembre 2021 fu resa pubblica una vulnerabilità in Log4j, la libreria di registrazione più usata nel mondo Java, presente in centinaia di migliaia di prodotti, dai server aziendali ai videogiochi. Log4j interpretava nei messaggi da registrare alcune espressioni speciali, tra cui una che chiedeva di caricare un oggetto da un servizio di directory remoto; bastava quindi che un'applicazione registrasse un dato scelto dall'attaccante, come l'intestazione `User-Agent` di una richiesta o un nome utente, perché il server scaricasse ed eseguisse codice dall'esterno. La vulnerabilità, CVE-2021-44228, ricevette il punteggio CVSS massimo, e nei giorni successivi gli attacchi automatici si contarono in milioni. Fu la dimostrazione più spettacolare del principio di questo capitolo, in un punto in cui nessuno pensava di dover separare dati e codice: il registro degli eventi. E fu anche una lezione sulla catena di fornitura (capitolo 36): molte organizzazioni impiegarono settimane solo per scoprire in quali dei propri prodotti la libreria fosse presente.

## Cross-site scripting e CSRF

### Codificare in base al contesto

Il **cross-site scripting** (XSS, capitolo 17) è un'iniezione nella pagina: dati dell'utente inseriti nell'HTML vengono interpretati dal browser come markup o come script. La difesa principale è la **codifica dell'output in base al contesto**, perché un dato può finire in punti della pagina con regole sintattiche diverse, e una codifica giusta in un contesto può essere inutile in un altro.

| Contesto | Esempio | Regola |
|---|---|---|
| testo di un elemento | `<p>DATO</p>` | codificare `& < > " '` come entità HTML |
| valore di un attributo | `<img alt="DATO">` | stessa codifica, e attributo sempre tra virgolette |
| URL in `href` o `src` | `<a href="DATO">` | ammettere solo `http`, `https` e pochi altri schemi, poi codificare |
| dati per uno script | `<script>let x = DATO</script>` | serializzazione JSON con `<` codificato; meglio un attributo `data-` |
| stile | `style="color: DATO"` | evitare; solo valori da un elenco ammesso |
| gestori di eventi | `onclick="f('DATO')"` | evitare del tutto |

I framework moderni, come React, Vue, Angular e i motori di template lato server come Jinja2 e Thymeleaf, codificano automaticamente nel contesto del testo e degli attributi, e questo ha ridotto molto l'XSS "classico". Le vulnerabilità restano nei punti in cui lo sviluppatore aggira la codifica (`dangerouslySetInnerHTML`, il filtro `safe`, `innerHTML`), negli URL con schemi pericolosi, che la codifica HTML non neutralizza, e nel codice JavaScript che inserisce dati nel DOM. Quando bisogna davvero accettare HTML dagli utenti, come in un editor di testo ricco, si usa una libreria di **sanificazione** che conserva solo un elenco di elementi e attributi sicuri, come DOMPurify. La Content Security Policy e i Trusted Types (capitolo 17) sono la difesa in profondità per gli errori che sfuggono. Il laboratorio realizza le funzioni di codifica per i quattro contesti principali e le verifica con dati ostili.

### La falsificazione delle richieste

Nel **cross-site request forgery** (CSRF) un sito dell'attaccante induce il browser della vittima, che ha una sessione aperta su un altro sito, a inviare a quel sito una richiesta che modifica qualcosa: il browser allega automaticamente i cookie di sessione, e il sito vede una richiesta autenticata in tutto e per tutto. L'attaccante non legge la risposta, ma non gli serve: gli basta che l'azione avvenga.

<figure>
<img src="fig/c30_csrf.svg" alt="">
<figcaption>Figura – La falsificazione di una richiesta: una pagina dell'attaccante fa inviare al browser della vittima una richiesta verso il registro, a cui il browser allega il cookie di sessione. Le difese impediscono l'invio del cookie o rendono la richiesta riconoscibile come non autentica.</figcaption>
</figure>

Le difese sono complementari. L'attributo **`SameSite`** dei cookie (capitolo 17) impedisce al browser di allegarli alle richieste che modificano dati provenienti da altri siti; dal 2020 Chrome e gli altri browser trattano come `Lax` i cookie che non lo specificano, e questo ha ridotto molto il problema, senza eliminarlo (per esempio tra sottodomini dello stesso sito). Il **token anti-CSRF** è un valore casuale legato alla sessione, che l'applicazione inserisce nei moduli o richiede in un'intestazione e che un sito esterno non può conoscere. La **verifica dell'origine** controlla le intestazioni `Origin` e `Sec-Fetch-Site`, che il browser imposta e una pagina non può falsificare. E le richieste `GET` non devono mai modificare dati. Le API che usano token nell'intestazione `Authorization` invece dei cookie non sono esposte al CSRF, ma lo sono le applicazioni che, come molte, usano entrambi.

## Il controllo degli accessi e le API

### Oggetti, funzioni e campi

Il controllo degli accessi violato è la prima categoria della Top 10 e delle classifiche delle API, e si presenta in tre forme principali.

- Il controllo **a livello di oggetto** manca quando l'applicazione verifica che l'utente sia autenticato, ma non che l'oggetto richiesto gli appartenga: `GET /api/voti/2` restituisce il voto di un altro studente. È l'IDOR visto nel capitolo 18, che nelle API si chiama BOLA (*Broken Object Level Authorization*). Usare identificativi casuali al posto dei numeri progressivi rende più difficile indovinarli, ma non è una difesa: il controllo va fatto comunque.
- Il controllo **a livello di funzione** manca quando un'operazione riservata, come `DELETE /api/utenti/7` o un percorso `/admin`, è nascosta nell'interfaccia ma non protetta sul server, e un utente normale la può chiamare direttamente.
- Il controllo **a livello di campo** manca quando l'applicazione copia nell'oggetto tutti i campi ricevuti, compresi quelli che l'utente non dovrebbe poter impostare, come il ruolo, il saldo o il proprietario: è l'**assegnazione di massa**. Simmetricamente, un'API può restituire più campi del necessario, come l'hash della password o i dati di altri, contando sul fatto che l'interfaccia non li mostra.

Le difese sono quelle del capitolo 28, applicate con disciplina: autorizzazione centralizzata e verificata a ogni richiesta, rifiuto per difetto, oggetti di trasferimento dei dati (DTO) con elenchi espliciti dei campi accettati e restituiti, e soprattutto **test automatici** che verificano, per ogni risorsa, che un utente non possa leggere o modificare ciò che appartiene a un altro. Nelle applicazioni **multi-tenant**, in cui più organizzazioni condividono lo stesso sistema, il controllo deve includere sempre l'organizzazione dell'utente, e la sicurezza a livello di riga del database (capitolo 19) offre una seconda barriera. Il laboratorio scrive questi test per una piccola API e li esegue su una versione ingenua e su una corretta.

Le API hanno anche altri punti deboli tipici: l'assenza di **limiti di frequenza** e di dimensione (una richiesta GraphQL annidata o una pagina di risultati senza limite possono esaurire il server), le versioni vecchie dimenticate ma ancora raggiungibili (`/api/v1` accanto a `/api/v3`), l'inventario incompleto degli endpoint, e la fiducia eccessiva nei dati ricevuti da API di terze parti.

## Quando il server legge e scarica

### SSRF

Molte applicazioni scaricano risorse indicate dall'utente: l'anteprima di un link, un'immagine da importare, un webhook da chiamare, un documento da convertire. Il **Server-Side Request Forgery** (SSRF, capitolo 18) trasforma questa funzione in un modo per far fare al server richieste verso destinazioni che l'attaccante non potrebbe raggiungere: i servizi della rete interna, l'interfaccia di amministrazione di un database in ascolto su `localhost` e, nel cloud, il **servizio dei metadati** che fornisce le credenziali della macchina virtuale.

<figure>
<img src="fig/c30_ssrf.svg" alt="">
<figcaption>Figura – Il SSRF: l'applicazione scarica l'URL indicato dall'utente, e senza controlli può raggiungere servizi interni e il servizio dei metadati del cloud. Un validatore che verifica gli indirizzi effettivi lascia passare solo le destinazioni pubbliche.</figcaption>
</figure>

Controllare il testo dell'URL non basta, perché uno stesso indirizzo si può scrivere in molti modi (in decimale, in esadecimale, in IPv6 con un IPv4 incorporato) e un nome di dominio dell'attaccante può risolversi in un indirizzo interno. La difesa corretta, realizzata nel laboratorio, risolve il nome e verifica che **tutti** gli indirizzi ottenuti siano pubblici, ammette solo gli schemi `http` e `https` e le porte standard, rifiuta le credenziali nell'URL, ripete il controllo a ogni reindirizzamento e si collega proprio all'indirizzo verificato, per evitare che una seconda risoluzione restituisca un indirizzo diverso (*DNS rebinding*). A livello di rete, il server che scarica risorse esterne dovrebbe stare in un segmento che non raggiunge i servizi interni (capitolo 29), e i fornitori cloud offrono versioni del servizio dei metadati che richiedono un token ottenuto con una richiesta speciale (IMDSv2 su AWS), molto più difficile da sfruttare con un SSRF.

### XXE, deserializzazione, file e percorsi

Altri quattro problemi nascono quando il server interpreta file e strutture ricevuti dall'esterno.

- I parser XML che elaborano le **entità esterne** (XXE) possono essere indotti, da un documento preparato, a leggere file locali o a fare richieste di rete, come un SSRF. La difesa è disattivare le DTD e le entità esterne in ogni parser (capitoli 15 e 16), cosa che le librerie moderne fanno sempre più spesso per impostazione predefinita.
- La **deserializzazione insicura** ricostruisce oggetti arbitrari da dati esterni con formati come `pickle` di Python, la serializzazione nativa di Java o `BinaryFormatter` di .NET, e può portare all'esecuzione di codice attraverso le catene di gadget viste nei capitoli 12, 15 e 16. La difesa è usare formati di soli dati come JSON, con schemi rigorosi.
- Il **caricamento di file** è pericoloso se il file viene salvato in una cartella servita dal web server con un'estensione eseguibile, se il suo nome viene usato così com'è, o se il suo contenuto viene elaborato da librerie vulnerabili (immagini, documenti, archivi compressi). Le difese sono la verifica del tipo reale e della dimensione, nomi generati dal server, archiviazione fuori dalla radice del sito o in un servizio dedicato, e l'elaborazione in un ambiente isolato.
- L'**attraversamento dei percorsi** (*path traversal*) usa sequenze come `../` in un nome di file per uscire dalla cartella prevista. Si previene risolvendo il percorso e verificando che resti dentro la cartella (capitolo 12), o meglio ancora non usando mai nomi forniti dall'utente come percorsi, ma identificativi associati ai file dal server.

## La logica applicativa

Non tutte le vulnerabilità sono errori di codifica. Molte stanno nella **logica dell'applicazione**: regole di business che il codice applica in modo incompleto o che un utente può aggirare cambiando l'ordine dei passi. Un negozio che calcola il prezzo nel client e si fida del totale ricevuto; un buono sconto applicabile più volte; una procedura in più passi in cui si può saltare il passo della verifica chiamando direttamente l'ultimo; quantità negative in un carrello che producono un rimborso; una funzione di recupero della password che rivela se un indirizzo è registrato. Nessuno strumento automatico trova questi difetti in modo affidabile, perché non conosce le regole: servono casi d'abuso scritti nei requisiti ("che cosa succede se l'utente fa questo passo due volte?"), la modellazione delle minacce (capitolo 26) e test manuali di chi conosce il dominio.

Una categoria particolare sono le **condizioni di gara**: un'applicazione che verifica una condizione e poi agisce in due passi separati, come "il buono non è ancora stato usato" e "segna il buono come usato", può essere battuta inviando molte richieste nello stesso istante, così che tutte superino il controllo prima che la prima abbia aggiornato lo stato. Il capitolo 26 ha descritto la tecnica con cui si fanno arrivare decine di richieste nello stesso pacchetto, e il capitolo 19 la correzione: lasciare al database il controllo e l'aggiornamento in un'unica operazione atomica, con vincoli di unicità, aggiornamenti condizionali o blocchi.

Infine, alcuni difetti nascono dall'infrastruttura HTTP che sta davanti all'applicazione. Quando un proxy e il server interpretano diversamente i confini di una richiesta, per esempio per un disaccordo tra le intestazioni `Content-Length` e `Transfer-Encoding`, una richiesta dell'attaccante può "contrabbandarne" un'altra dentro la connessione condivisa con altri utenti (*request smuggling*); quando una cache memorizza una risposta personalizzata o influenzata da un'intestazione non considerata nella chiave della cache, può servirla ad altri utenti (*cache poisoning* e *cache deception*). Le difese sono mantenere aggiornati e coerenti i componenti, usare HTTP/2 da un capo all'altro dove possibile, e configurare con cura che cosa le cache possono memorizzare.

## Trovare e prevenire

### La sicurezza nel ciclo di sviluppo

La sicurezza di un'applicazione non si aggiunge alla fine con un test, ma si costruisce in ogni fase dello sviluppo: è il principio dello **sviluppo sicuro** (*secure SDLC*), che il capitolo 36 riprende con le pratiche DevSecOps. I requisiti di sicurezza si scrivono all'inizio, per esempio scegliendo un livello dell'ASVS; il progetto si sottopone alla modellazione delle minacce; il codice si scrive con framework che rendono difficile sbagliare e si rivede con attenzione ai punti sensibili.

<figure>
<img src="fig/c30_sdlc.svg" alt="">
<figcaption>Figura – Le attività di sicurezza nelle fasi dello sviluppo: requisiti e casi d'abuso, modellazione delle minacce, analisi statica e revisione del codice, analisi delle dipendenze e dei segreti, test dinamici e di penetrazione, protezione e sorveglianza in esercizio.</figcaption>
</figure>

Gli strumenti automatici si dividono in famiglie complementari:

- l'**analisi statica** (SAST) esamina il codice sorgente senza eseguirlo, cercando costrutti pericolosi e flussi di dati dall'input a un punto sensibile: Semgrep, CodeQL, SonarQube e strumenti specifici come Bandit per Python. Il laboratorio ne realizza una versione in miniatura con l'albero sintattico di Python;
- l'**analisi delle dipendenze** (SCA) confronta le librerie usate con i database delle vulnerabilità note e produce l'elenco dei componenti (SBOM, capitolo 36); la **scansione dei segreti** cerca chiavi e password nel codice e nella storia del repository;
- l'**analisi dinamica** (DAST) prova l'applicazione in esecuzione dall'esterno, inviando richieste e osservando le risposte: OWASP ZAP e Burp Suite, che sono anche gli strumenti quotidiani dei tester manuali per osservare, modificare e ripetere le richieste;
- l'**analisi interattiva** (IAST) osserva l'applicazione dall'interno mentre viene provata, combinando i vantaggi delle due precedenti.

Nessuno di questi strumenti sostituisce i **test di penetrazione** svolti da persone esperte (capitolo 32), che trovano i difetti di logica e le combinazioni di vulnerabilità minori; e nessuno sostituisce la conoscenza degli sviluppatori. Molte organizzazioni affiancano i test con programmi di **segnalazione delle vulnerabilità** (*vulnerability disclosure*) e di **bug bounty**, in cui ricercatori esterni sono autorizzati a cercare difetti secondo regole precise e ricompensati per le segnalazioni valide. L'autorizzazione è il punto essenziale: provare un'applicazione altrui senza permesso è un reato in Italia come nella maggior parte dei paesi (capitolo 38), anche con buone intenzioni.

### Le protezioni in esercizio

In produzione si aggiungono protezioni esterne all'applicazione. Il **firewall per applicazioni web** (WAF, capitolo 29) esamina le richieste HTTP e blocca quelle che corrispondono a regole di attacchi noti, come l'insieme di regole OWASP Core Rule Set; è utile per bloccare il traffico automatico e per proteggere temporaneamente un'applicazione vulnerabile in attesa della correzione (*virtual patching*), ma le sue regole si possono aggirare con codifiche diverse, e non vede i difetti di autorizzazione e di logica, che per lui sono richieste perfettamente normali. Gli strumenti di **protezione in esecuzione** (RASP) si inseriscono nell'applicazione e ne osservano il comportamento, per esempio bloccando una query SQL la cui struttura dipende dall'input. Le **intestazioni di sicurezza** (capitolo 17), la **registrazione** degli eventi di sicurezza (accessi, errori di autorizzazione, modifiche ai dati sensibili) e la sua analisi nel SIEM (capitolo 33) completano il quadro. Ma nessuna di queste protezioni compensa un'applicazione progettata male: sono reti di sicurezza, non fondamenta.

## !Riepilogo

- Le vulnerabilità web nascono ai confini di fiducia: si valida l'input, si autorizza ogni azione sul server, si codifica l'output per il contesto di destinazione.
- OWASP Top 10 indica le priorità, l'ASVS 5.0 è lo standard di verifica in tre livelli, la WSTG descrive i test e la API Security Top 10 adatta i rischi alle API.
- Tutte le iniezioni hanno la stessa causa, dati e codice mescolati in un'unica stringa, e la stessa cura: interfacce che separano i due canali. Log4Shell ha mostrato che il problema può nascere anche dove nessuno lo cerca.
- L'XSS si previene codificando in base al contesto (testo, attributo, URL, script), lasciando ai framework la codifica automatica, sanificando l'HTML quando serve e aggiungendo CSP e Trusted Types; il CSRF con i cookie SameSite, i token, la verifica dell'origine e richieste GET senza effetti.
- Il controllo degli accessi va verificato a livello di oggetto, di funzione e di campo; l'assegnazione di massa si evita con elenchi espliciti dei campi; i test automatici di autorizzazione sono indispensabili.
- Il SSRF si previene verificando gli indirizzi effettivi di destinazione e isolando in rete il componente che scarica; XXE, deserializzazione, caricamenti e percorsi richiedono parser sicuri, formati di soli dati e identificativi generati dal server.
- I difetti di logica e le condizioni di gara richiedono casi d'abuso, modellazione delle minacce e operazioni atomiche; smuggling e avvelenamento delle cache nascono da componenti HTTP che si interpretano in modo diverso.
- Lo sviluppo sicuro integra SAST, SCA, scansione dei segreti, DAST e IAST nelle fasi del ciclo di vita; i test di penetrazione e i programmi di segnalazione trovano ciò che gli strumenti non vedono. WAF e RASP sono reti di sicurezza, non sostituti di un buon progetto.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Per un modulo di iscrizione online, indica un esempio di validazione dell'input, uno di autorizzazione e uno di codifica dell'output.</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Che differenza c'è tra la OWASP Top 10 e l'ASVS? Quale useresti per scrivere i requisiti di sicurezza in un contratto con un fornitore, e perché?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Spiega con le tue parole perché le iniezioni SQL, di comandi e di template hanno la stessa causa. Perché "ripulire" i dati togliendo gli apici è una difesa peggiore delle query parametrizzate?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Un'applicazione permette di ordinare un elenco scegliendo la colonna da un menu, e inserisce il nome della colonna nella query. Perché i parametri non bastano, e come si scrive la query in modo sicuro?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Perché Log4Shell è stato così grave e così difficile da correggere in fretta? Quali pratiche avrebbero ridotto il tempo necessario a sapere dove intervenire?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Un nome utente compare nel testo di una pagina, nell'attributo <code>title</code> di un'immagine, in un collegamento al sito personale e in una variabile JavaScript. Indica la codifica corretta per ciascun contesto.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Descrivi un attacco CSRF contro il cambio dell'indirizzo di posta di un account. Quali difese lo impediscono, e perché un'API che usa solo token nell'intestazione <code>Authorization</code> non ne è esposta?</p>
<p class="esercizio"><span class="liv">◆</span> <b>8.</b> Distingui le violazioni del controllo degli accessi a livello di oggetto, di funzione e di campo, con un esempio per ciascuna nel registro elettronico.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Perché usare identificativi casuali (UUID) al posto dei numeri progressivi non risolve un IDOR? Che cosa cambia, e che cosa no?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>10.</b> Un validatore anti-SSRF controlla che il testo dell'URL non contenga <code>localhost</code>, <code>127.</code> e <code>169.254</code>. Elenca almeno tre modi in cui questo controllo può fallire e descrivi un validatore corretto.</p>
<p class="esercizio"><span class="liv">◆</span> <b>11.</b> Per ciascun problema indica la difesa: un parser XML che elabora entità esterne; un servizio che riceve oggetti serializzati con <code>pickle</code>; un caricamento di immagini salvate nella cartella pubblica con il nome scelto dall'utente.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Un negozio online applica un buono da 20 euro verificando prima che non sia stato usato e poi segnandolo come usato. Che cosa può accadere con molte richieste simultanee? Come si corregge?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Confronta SAST, DAST, IAST e SCA: che cosa analizza ciascuno, in quale fase si usa, che tipo di difetti trova e che cosa non può trovare?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>14.</b> Un dirigente propone di "risolvere la sicurezza del sito" acquistando un WAF. Spiega che cosa un WAF può e non può fare, e che cosa proporresti in alternativa o in aggiunta.</p>

## !Laboratorio di programmazione

I laboratori richiedono Python con le librerie `flask` e `pytest` (`pip install flask pytest` in un ambiente virtuale) e Node.js 18 o successivo.

### Test di sicurezza per un'API

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Scrivi con Flask una piccola API dei voti in due versioni, una ingenua e una corretta, e una suite di test pytest che verifichi il controllo degli accessi agli oggetti, l'assegnazione di massa, la protezione dal CSRF, gli attributi del cookie di sessione e le intestazioni di sicurezza.</p>

I test sono scritti dal punto di vista di un revisore: ciascuno descrive una regola di sicurezza che l'applicazione deve rispettare, e fallisce se non la rispetta. Il client di test di Flask esegue le richieste senza avviare un server.

```python
"""API dei voti con Flask, in due versioni: INGENUA=1 per quella da correggere.

Gli stessi test (test_app.py) verificano entrambe: la versione ingenua funziona
per l'utente onesto, ma non rispetta le regole di sicurezza.
"""
import os
import secrets

from flask import Flask, abort, jsonify, request, session

INGENUA = os.environ.get("INGENUA") == "1"
app = Flask(__name__)
app.secret_key = secrets.token_bytes(32)
app.config.update(SESSION_COOKIE_HTTPONLY=True, SESSION_COOKIE_SAMESITE="Lax",
                  SESSION_COOKIE_SECURE=not INGENUA)

UTENTI = {"anna": {"ruolo": "studente"}, "bruno": {"ruolo": "studente"},
          "prof.rossi": {"ruolo": "docente"}}
VOTI = {1: {"studente": "anna", "materia": "Reti", "voto": 7},
        2: {"studente": "bruno", "materia": "Reti", "voto": 5}}
PROFILI = {u: {"nome": u, "email": f"{u}@scuola.example", **d}
           for u, d in UTENTI.items()}


@app.post("/login/<utente>")                  # accesso semplificato per l'esempio
def login(utente):
    session["utente"] = utente
    session["csrf"] = secrets.token_urlsafe(32)
    return jsonify(csrf=session["csrf"])


def utente_corrente():
    if "utente" not in session:
        abort(401)
    return session["utente"]


@app.get("/api/voti/<int:vid>")
def leggi_voto(vid):
    u = utente_corrente()
    voto = VOTI.get(vid) or abort(404)
    if not INGENUA and voto["studente"] != u and UTENTI[u]["ruolo"] != "docente":
        abort(404)                      # 404, non 403: non rivela che il voto esiste
    return jsonify(voto)


@app.patch("/api/profilo")
def modifica_profilo():
    u = utente_corrente()
    dati = request.get_json(force=True)
    if INGENUA:
        PROFILI[u].update(dati)         # assegnazione di massa: anche "ruolo"!
    else:
        if not secrets.compare_digest(request.headers.get("X-CSRF-Token", ""),
                                      session["csrf"]):
            abort(403)
        consentiti = {"email"}          # elenco dei campi modificabili dall'utente
        PROFILI[u].update({k: v for k, v in dati.items() if k in consentiti})
    return jsonify(PROFILI[u])


@app.after_request
def intestazioni(risposta):
    if not INGENUA:
        risposta.headers["Content-Security-Policy"] = "default-src 'none'"
        risposta.headers["X-Content-Type-Options"] = "nosniff"
        risposta.headers["Cache-Control"] = "no-store"
    return risposta
```

```python
"""Test di sicurezza dell'API: si eseguono con pytest su entrambe le versioni."""
import importlib

import pytest


@pytest.fixture
def client():
    import app
    importlib.reload(app)                      # stato pulito a ogni test
    return app.app.test_client()


def accedi(client, utente):
    return client.post(f"/login/{utente}").get_json()["csrf"]


def test_lo_studente_legge_il_proprio_voto(client):
    accedi(client, "anna")
    assert client.get("/api/voti/1").get_json()["voto"] == 7


def test_lo_studente_non_legge_il_voto_altrui(client):          # IDOR
    accedi(client, "anna")
    assert client.get("/api/voti/2").status_code == 404


def test_senza_accesso_niente_voti(client):
    assert client.get("/api/voti/1").status_code == 401


def test_il_ruolo_non_si_modifica_dal_profilo(client):        # mass assignment
    token = accedi(client, "anna")
    dati = {"email": "a@x.example", "ruolo": "docente"}
    r = client.patch("/api/profilo", json=dati, headers={"X-CSRF-Token": token})
    assert r.get_json()["ruolo"] == "studente"


def test_modifica_senza_token_csrf_rifiutata(client):          # CSRF
    accedi(client, "anna")
    r = client.patch("/api/profilo", json={"email": "a@x.example"})
    assert r.status_code == 403


def test_cookie_di_sessione_protetto(client):
    r = client.post("/login/anna")
    cookie = r.headers["Set-Cookie"]
    assert "HttpOnly" in cookie and "SameSite=Lax" in cookie and "Secure" in cookie


def test_intestazioni_di_sicurezza(client):
    accedi(client, "anna")
    h = client.get("/api/voti/1").headers
    assert h.get("X-Content-Type-Options") == "nosniff"
    assert "Content-Security-Policy" in h and h.get("Cache-Control") == "no-store"
```

```text
$ INGENUA=1 python3 -m pytest -q test_app.py
FAILED test_app.py::test_lo_studente_non_legge_il_voto_altrui
FAILED test_app.py::test_il_ruolo_non_si_modifica_dal_profilo
FAILED test_app.py::test_modifica_senza_token_csrf_rifiutata
FAILED test_app.py::test_cookie_di_sessione_protetto
FAILED test_app.py::test_intestazioni_di_sicurezza
5 failed, 2 passed in 0.13s
$ python3 -m pytest -q test_app.py
7 passed in 0.10s
```

La versione ingenua supera i test funzionali, perché uno studente legge il proprio voto e chi non è autenticato viene respinto, e fallisce tutti quelli di sicurezza: Anna può leggere il voto di Bruno, promuoversi docente modificando il proprio profilo, subire modifiche da un sito esterno, e il cookie e le risposte non hanno le protezioni previste. La versione corretta li supera tutti. Il punto più importante non è il codice dell'applicazione, ma la suite: inserita nella pipeline di integrazione continua (capitolo 36), impedisce che una modifica futura reintroduca una di queste vulnerabilità senza che nessuno se ne accorga. Estensioni: aggiungere il ruolo docente con il permesso di leggere solo i voti delle proprie classi; generare i test di controllo degli accessi in modo automatico per ogni coppia di utente e risorsa; aggiungere un limite di frequenza al login e un test che lo verifichi.

### Un validatore contro il SSRF

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Realizza una funzione che decida se un URL fornito da un utente può essere scaricato dal server, verificando schema, credenziali, porta e soprattutto gli indirizzi a cui il nome si risolve, e provala su un elenco di casi tipici.</p>

Il risolutore DNS è sostituito da un dizionario, per rendere l'esempio ripetibile senza rete; la verifica degli indirizzi usa il modulo `ipaddress` della libreria standard, che conosce tutte le reti private, riservate, di loopback e locali, comprese quelle IPv6 e gli indirizzi IPv4 incorporati in IPv6.

```python
"""Difesa dal SSRF: decidere se un URL fornito dall'utente si può scaricare.

La regola giusta non guarda il testo dell'URL, ma gli indirizzi IP a cui il nome
si risolve davvero: tutti devono essere pubblici. Il risolutore è finto per
rendere l'esempio riproducibile senza rete; in produzione si usa getaddrinfo e ci
si collega proprio all'indirizzo verificato, per evitare il DNS rebinding.
"""
import ipaddress
from urllib.parse import urlsplit

DNS_FINTO = {
    "www.example.org": ["93.184.215.14"],
    "localhost": ["127.0.0.1", "::1"],
    "interno.example": ["10.0.1.20"],
    "doppio.example": ["93.184.215.14", "192.168.1.1"],   # un pubblico e un privato
}
PORTE = {"http": 80, "https": 443}


def risolvi(host: str) -> list[str]:
    try:
        return [str(ipaddress.ip_address(host))]           # è già un indirizzo IP
    except ValueError:
        return DNS_FINTO.get(host.lower(), [])


def pubblico(ip: str) -> bool:
    a = ipaddress.ip_address(ip)
    if isinstance(a, ipaddress.IPv6Address) and a.ipv4_mapped:
        a = a.ipv4_mapped                                   # ::ffff:127.0.0.1
    return a.is_global and not a.is_multicast


def controlla(url: str) -> str:
    parti = urlsplit(url)
    if parti.scheme not in PORTE:
        return f"rifiutato: schema '{parti.scheme}'"
    if parti.username or parti.password:
        return "rifiutato: credenziali nell'URL"
    if not parti.hostname:
        return "rifiutato: host mancante"
    if (parti.port or PORTE[parti.scheme]) != PORTE[parti.scheme]:
        return f"rifiutato: porta {parti.port}"
    indirizzi = risolvi(parti.hostname)
    if not indirizzi:
        return "rifiutato: nome non risolvibile"
    privati = [ip for ip in indirizzi if not pubblico(ip)]
    if privati:
        return f"rifiutato: non pubblico {privati[0]}"
    return f"consentito: {indirizzi[0]}"


PROVE = [
    "https://www.example.org/immagine.png",
    "http://127.0.0.1/admin",
    "http://localhost:8080/",
    "http://169.254.169.254/latest/meta-data/",
    "http://[::ffff:127.0.0.1]/",
    "http://2130706433/",
    "http://interno.example/stampa",
    "http://doppio.example/",
    "https://utente:pw@www.example.org/",
    "file:///etc/passwd",
    "gopher://www.example.org:70/",
]
for url in PROVE:
    print(f"{url:<41} {controlla(url)}")
```

```text
https://www.example.org/immagine.png      consentito: 93.184.215.14
http://127.0.0.1/admin                    rifiutato: non pubblico 127.0.0.1
http://localhost:8080/                    rifiutato: porta 8080
http://169.254.169.254/latest/meta-data/  rifiutato: non pubblico 169.254.169.254
http://[::ffff:127.0.0.1]/                rifiutato: non pubblico ::ffff:127.0.0.1
http://2130706433/                        rifiutato: nome non risolvibile
http://interno.example/stampa             rifiutato: non pubblico 10.0.1.20
http://doppio.example/                    rifiutato: non pubblico 192.168.1.1
https://utente:pw@www.example.org/        rifiutato: credenziali nell'URL
file:///etc/passwd                        rifiutato: schema 'file'
gopher://www.example.org:70/              rifiutato: schema 'gopher'
```

Solo il sito pubblico supera il controllo. Il caso `doppio.example` mostra perché bisogna controllare **tutti** gli indirizzi restituiti dal DNS: uno solo privato basta a rifiutare. L'indirizzo scritto come numero decimale viene rifiutato perché il validatore accetta solo le forme canoniche degli indirizzi: alcune librerie di rete lo interpretano come 127.0.0.1, ed è proprio questo tipo di ambiguità che un validatore deve chiudere. In produzione il controllo si completa collegandosi all'indirizzo verificato (non risolvendo di nuovo il nome), seguendo i reindirizzamenti uno alla volta con la stessa verifica e impostando tempi massimi e dimensioni massime delle risposte. Estensioni: usare `socket.getaddrinfo` al posto del dizionario e provare con domini reali; realizzare un client HTTP che si colleghi all'indirizzo verificato inviando l'intestazione `Host` originale; scrivere i casi di prova come test pytest.

### Codificare per il contesto

<p class="esercizio"><span class="lang">JS</span><span class="liv">◆◆</span> Scrivi in JavaScript le funzioni di codifica per testo HTML, attributi, URL e dati inseriti in uno script, costruisci con esse una scheda di profilo con dati scelti da un utente ostile, e verifica che nessun dato esca dal proprio contesto.</p>

```javascript
// codifica.mjs - codificare i dati secondo il contesto in cui finiscono nella pagina
// eseguire con: node codifica.mjs

// 1. testo dentro un elemento HTML
const html = (s) => String(s).replace(/[&<>"']/g, (c) => ({
  "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]));

// 2. valore di un attributo: stessa codifica, ma SEMPRE tra virgolette
const attributo = (nome, valore) => `${nome}="${html(valore)}"`;

// 3. URL in href o src: si ammettono solo schemi sicuri
function url(s) {
  try {
    const u = new URL(s, "https://scuola.example/");
    return ["http:", "https:", "mailto:"].includes(u.protocol) ? u.href : "#";
  } catch {
    return "#";
  }
}

// 4. dati per uno script: JSON con i caratteri pericolosi resi innocui
const json = (v) => JSON.stringify(v).replace(/</g, "\\u003c")
  .replace(/[\u2028\u2029]/g, (c) => "\\u" + c.charCodeAt(0).toString(16));

// una scheda di profilo costruita con dati scelti dall'utente
function scheda(p) {
  return `<div class="profilo">
  <h2>${html(p.nome)}</h2>
  <img ${attributo("alt", p.nome)} ${attributo("src", url(p.foto))}>
  <a ${attributo("href", url(p.sito))}>sito personale</a>
  <script>const profilo = ${json({ nome: p.nome })};</script>
</div>`;
}

const ostile = {
  nome: `A" onclick="x()</script><b>`,
  foto: "javascript:x()",
  sito: "JaVaScRiPt:x()",
};
console.log(scheda({ nome: "Anna Bianchi", foto: "/foto/anna.jpg",
                     sito: "https://anna.example" }));
console.log(scheda(ostile));

// 5. verifiche: nessun dato ostile esce dal proprio contesto
const r = scheda(ostile);
const prove = {
  "nessun tag <b> creato": !r.includes("<b>"),
  "solo gli attributi alt e src": /<img alt="[^"]*" src="[^"]*">/.test(r),
  "nessuna chiusura di </script> anticipata": r.split("</script>").length === 2,
  "nessuno schema javascript:": !/javascript:/i.test(r),
};
for (const [nome, ok] of Object.entries(prove))
  console.log(`${ok ? "ok    " : "ERRORE"} ${nome}`);
```

```text
<div class="profilo">
  <h2>Anna Bianchi</h2>
  <img alt="Anna Bianchi" src="https://scuola.example/foto/anna.jpg">
  <a href="https://anna.example/">sito personale</a>
  <script>const profilo = {"nome":"Anna Bianchi"};</script>
</div>
<div class="profilo">
  <h2>A&quot; onclick=&quot;x()&lt;/script&gt;&lt;b&gt;</h2>
  <img alt="A&quot; onclick=&quot;x()&lt;/script&gt;&lt;b&gt;" src="#">
  <a href="#">sito personale</a>
  <script>const profilo = {"nome":"A\" onclick=\"x()\u003c/script>\u003cb>"};</script>
</div>
ok     nessun tag <b> creato
ok     solo gli attributi alt e src
ok     nessuna chiusura di </script> anticipata
ok     nessuno schema javascript:
```

Con i dati normali la scheda è identica a quella che si scriverebbe a mano. Con i dati ostili il nome, che contiene virgolette, un attributo e una chiusura di script, appare come testo innocuo sia nel titolo sia nell'attributo `alt`; gli URL con lo schema `javascript:`, anche scritto con maiuscole e minuscole alternate, diventano `#`; nel JSON il carattere `<` è codificato, così che la sequenza `</script>` non possa chiudere lo script in anticipo. Le quattro verifiche lo confermano. In un progetto reale queste funzioni non si scrivono a mano: le forniscono i motori di template e i framework, ed è importante sapere in quali contesti lo fanno automaticamente e in quali no. Estensioni: aggiungere una funzione per i valori CSS che accetti solo colori da un elenco; confrontare il risultato con quello del motore di template Nunjucks o di React con `renderToString`; aggiungere una Content Security Policy e verificare con Playwright che lo script in linea sia bloccato.

### Un analizzatore statico in miniatura

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Usa il modulo <code>ast</code> per scrivere un analizzatore che trovi in un programma Python le chiamate pericolose più comuni: <code>eval</code>, deserializzazione con <code>pickle</code>, <code>yaml.load</code> senza caricatore sicuro, comandi con <code>shell=True</code> costruiti con stringhe, query SQL costruite con f-string, verifica TLS disattivata e segreti scritti nel codice.</p>

L'analizzatore percorre l'albero sintattico astratto del programma (capitolo 5) con un `NodeVisitor`: per ogni chiamata ricostruisce il nome della funzione e gli argomenti, e applica le regole. È lo stesso principio degli strumenti professionali, che aggiungono l'analisi del flusso dei dati per seguire un valore dall'input fino al punto pericoloso.

```python
"""Un piccolo analizzatore statico per Python: cerca costrutti pericolosi nell'AST.

Funziona come gli strumenti SAST (Bandit, Semgrep, CodeQL), in miniatura: non
esegue il codice, ma ne esamina l'albero sintattico (capitolo 5).
"""
import ast
import sys

CODICE = '''
import os, pickle, subprocess, sqlite3, requests, yaml

def cerca(db, nome):
    return db.execute(f"SELECT * FROM utenti WHERE nome = '{nome}'")

def cerca_bene(db, nome):
    return db.execute("SELECT * FROM utenti WHERE nome = ?", (nome,))

def ping(host):
    subprocess.run("ping -c 1 " + host, shell=True)
    subprocess.run(["ping", "-c", "1", "--", host])

def carica(dati, testo):
    oggetto = pickle.loads(dati)
    config = yaml.load(testo)
    return eval(testo), oggetto, config

def scarica(url):
    return requests.get(url, verify=False)

PASSWORD = "Estate2025!"
'''


class Analizzatore(ast.NodeVisitor):
    def __init__(self):
        self.problemi = []

    def segnala(self, nodo, gravita, messaggio):
        self.problemi.append((nodo.lineno, gravita, messaggio))

    def visit_Call(self, n):
        nome = ast.unparse(n.func)
        args = {k.arg: k.value for k in n.keywords}
        if nome in ("eval", "exec"):
            self.segnala(n, "ALTA", f"{nome}() esegue codice arbitrario")
        if nome in ("pickle.loads", "pickle.load"):
            self.segnala(n, "ALTA", "deserializzazione pickle di dati esterni")
        if nome == "yaml.load" and "Loader" not in args:
            self.segnala(n, "ALTA", "yaml.load senza Loader: usare safe_load")
        sh = args.get("shell")
        shell = isinstance(sh, ast.Constant) and sh.value is True
        costruito = n.args and isinstance(n.args[0], (ast.JoinedStr, ast.BinOp))
        if nome.startswith("subprocess.") and shell and costruito:
            self.segnala(n, "ALTA", "shell=True con un comando costruito")
        if nome.endswith(".execute") and costruito:
            self.segnala(n, "ALTA", "query SQL costruita come stringa")
        v = args.get("verify")
        if isinstance(v, ast.Constant) and v.value is False:
            self.segnala(n, "MEDIA", "verifica TLS disattivata")
        self.generic_visit(n)

    def visit_Assign(self, n):
        sospetti = ("password", "secret", "token", "key")
        v = n.value
        letterale = isinstance(v, ast.Constant) and isinstance(v.value, str)
        for t in n.targets:
            nome = t.id.lower() if isinstance(t, ast.Name) else ""
            if letterale and any(p in nome for p in sospetti):
                self.segnala(n, "MEDIA", f"segreto scritto nel codice: {t.id}")
        self.generic_visit(n)


sorgente = open(sys.argv[1]).read() if len(sys.argv) > 1 else CODICE
a = Analizzatore()
a.visit(ast.parse(sorgente))
for riga, gravita, msg in sorted(a.problemi):
    print(f"riga {riga:>2}  {gravita:<5}  {msg}")
print(f"{len(a.problemi)} problemi; le versioni corrette (righe 8 e 12) non sono "
      "segnalate")
```

```text
riga  5  ALTA   query SQL costruita come stringa
riga 11  ALTA   shell=True con un comando costruito
riga 15  ALTA   deserializzazione pickle di dati esterni
riga 16  ALTA   yaml.load senza Loader: usare safe_load
riga 17  ALTA   eval() esegue codice arbitrario
riga 20  MEDIA  verifica TLS disattivata
riga 22  MEDIA  segreto scritto nel codice: PASSWORD
7 problemi; le versioni corrette (righe 8 e 12) non sono segnalate
```

L'analizzatore segnala le sette righe pericolose e non le due versioni corrette, la query con parametro e il comando come elenco di argomenti: distinguere i due casi richiede di guardare la **forma** degli argomenti, non solo il nome della funzione chiamata. I limiti sono quelli di ogni analisi statica: una query costruita in una variabile e passata dopo a `execute` sfuggirebbe a queste regole, mentre una costante innocua con un nome come `TOKEN_URL` verrebbe segnalata per errore. Gli strumenti reali riducono entrambi i problemi con l'analisi del flusso dei dati e con regole affinate su milioni di progetti, ma qualche falso positivo e qualche falso negativo restano inevitabili (capitolo 5). Estensioni: aggiungere la regola per `requests` senza `timeout`; seguire le variabili assegnate con una stringa costruita e usate più avanti in `execute`; eseguire l'analizzatore sui laboratori dei capitoli precedenti e confrontarne i risultati con quelli di Bandit.

## !Progetto del capitolo

!!! progetto "Progetto: verifica di sicurezza di un'applicazione secondo l'ASVS"
    **Obiettivo.** Condurre una verifica di sicurezza completa di un'applicazione web scritta dalla classe in uno dei capitoli precedenti (per esempio la biblioteca dei capitoli 15, 18 e 19), secondo il livello 1 dell'ASVS 5.0, e correggerne i difetti.

    **Requisiti.**

    1. Un modello delle minacce dell'applicazione, con il diagramma dei flussi di dati e i confini di fiducia.
    2. Una lista di controllo dei requisiti ASVS di livello 1 pertinenti, con l'esito di ciascuno (soddisfatto, non soddisfatto, non applicabile) e la prova.
    3. Analisi statica con Semgrep o Bandit, analisi delle dipendenze e scansione dei segreti, con l'esame dei risultati per distinguere i veri problemi dai falsi positivi.
    4. Una scansione dinamica con OWASP ZAP in un ambiente di prova, e una verifica manuale del controllo degli accessi con almeno tre utenti con ruoli diversi.
    5. Una suite di test di sicurezza automatici, sul modello del laboratorio, inserita nella pipeline di integrazione continua.
    6. La correzione dei difetti trovati, con un test per ciascuno che fallisce prima e passa dopo.

    **Consegna.** Un rapporto di verifica come quelli professionali: sintesi per la direzione, metodologia, elenco dei difetti con gravità, prova, impatto e correzione, requisiti non soddisfatti e piano di rientro.

    **Valutazione suggerita.** Modello delle minacce e lista ASVS (25%), uso degli strumenti e analisi dei risultati (25%), test automatici e correzioni (30%), rapporto (20%).

## !Soluzioni degli esercizi di teoria

1. Validazione: la data di nascita deve essere una data valida in un intervallo plausibile, il codice fiscale deve rispettare il formato. Autorizzazione: un genitore può vedere e modificare solo le iscrizioni dei propri figli, verificato sul server. Codifica: il nome dello studente mostrato nella pagina di riepilogo viene codificato come testo HTML.
2. La Top 10 è una classifica delle categorie di rischio più importanti, utile per la formazione e le priorità, ma generica e non verificabile punto per punto. L'ASVS è un elenco di requisiti verificabili, organizzati per livello: si può scrivere nel contratto "conformità all'ASVS 5.0 livello 2" e verificarla con un collaudo.
3. In tutti i casi un'istruzione per un interprete viene costruita concatenando codice e dati, e l'interprete non distingue gli uni dagli altri. Togliere gli apici è fragile: esistono molti altri caratteri e codifiche con significato per l'interprete, i contesti cambiano (un numero non è tra apici), e si rovinano dati legittimi come i cognomi con l'apostrofo. Le query parametrizzate separano i canali per costruzione.
4. I parametri sostituiscono solo valori, non identificatori come i nomi delle colonne o parole chiave come `ASC`. Si usa un elenco di valori ammessi: il menu invia una chiave, il server la traduce in un nome di colonna preso da un dizionario fisso, e rifiuta tutto il resto.
5. La libreria era ovunque, spesso come dipendenza indiretta di altre librerie, incorporata in prodotti di terze parti, e la vulnerabilità si attivava con un semplice dato registrato, raggiungibile da Internet in moltissimi modi. Le organizzazioni non sapevano dove fosse presente. Avrebbero aiutato un inventario dei componenti software (SBOM) per ogni applicazione, l'analisi delle dipendenze nella pipeline, e il filtraggio del traffico in uscita dei server, che avrebbe impedito di scaricare il codice remoto.
6. Testo: codifica delle entità HTML. Attributo `title`: stessa codifica, con l'attributo tra virgolette. Collegamento: verifica che lo schema sia `http` o `https`, poi codifica come attributo. Variabile JavaScript: serializzazione JSON con `<` codificato, o meglio un attributo `data-` letto dallo script.
7. L'attaccante prepara una pagina con un modulo nascosto che invia al sito la richiesta di cambio dell'indirizzo con un indirizzo suo, e lo fa inviare automaticamente quando la vittima, autenticata, visita la pagina; poi usa il recupero della password per prendere l'account. Difese: cookie SameSite, token anti-CSRF, verifica dell'origine, richiesta della password attuale per il cambio dell'indirizzo. Un'API con token nell'intestazione `Authorization` non è esposta perché il browser non aggiunge quell'intestazione automaticamente: una pagina esterna non può conoscere il token.
8. Oggetto: uno studente legge il voto di un altro cambiando l'identificativo nella richiesta. Funzione: uno studente chiama direttamente l'endpoint di modifica dei voti riservato ai docenti. Campo: uno studente, modificando il proprio profilo, invia anche il campo `classe` o `ruolo` e il server lo accetta.
9. Un identificativo casuale è difficile da indovinare, e rende più difficile enumerare gli oggetti; ma gli identificativi compaiono in URL, registri, email e messaggi condivisi, e chi ne ottiene uno accede all'oggetto se il server non verifica il proprietario. Cambia la difficoltà dell'attacco, non la sua possibilità: il controllo di autorizzazione resta necessario.
10. Il nome di un dominio dell'attaccante può risolversi in 127.0.0.1 o 10.x; lo stesso indirizzo si può scrivere in decimale, esadecimale o IPv6 (`::ffff:7f00:1`); un reindirizzamento da un sito pubblico può portare a un indirizzo interno; un DNS che cambia risposta tra la verifica e la connessione aggira il controllo. Un validatore corretto risolve il nome, verifica che tutti gli indirizzi siano pubblici, ammette solo schemi e porte previsti, si collega all'indirizzo verificato e ripete il controllo a ogni reindirizzamento; a livello di rete, il componente che scarica non raggiunge i servizi interni.
11. XML: disattivare DTD ed entità esterne nel parser. Pickle: sostituire con JSON e uno schema di validazione, o firmare i dati se il formato non si può cambiare. Caricamento: verificare tipo reale e dimensione, generare il nome sul server, salvare fuori dalla cartella pubblica o in un servizio dedicato, servire i file con un tipo di contenuto sicuro.
12. Molte richieste arrivano insieme, tutte superano il controllo "non ancora usato" prima che la prima aggiorni lo stato, e il buono viene applicato più volte. Si corregge con un'operazione atomica nel database, per esempio un aggiornamento condizionale che segna il buono come usato solo se non lo è ancora, verificando che abbia modificato una riga, o con un vincolo di unicità sulla tabella degli utilizzi.
13. SAST: il codice sorgente, durante lo sviluppo; trova costrutti pericolosi e flussi di dati, non i problemi di configurazione e di esecuzione. DAST: l'applicazione in esecuzione dall'esterno, in fase di test; trova problemi osservabili nelle risposte, non vede il codice e copre poco la logica. IAST: l'applicazione in esecuzione dall'interno durante i test; combina contesto e prova pratica, ma richiede un agente e test che esercitino il codice. SCA: le dipendenze, in sviluppo e in esercizio; trova le vulnerabilità note dei componenti, non quelle del codice scritto dall'organizzazione.
14. Un WAF blocca molti attacchi automatici e generici e può proteggere temporaneamente una vulnerabilità nota; non vede i difetti di autorizzazione e di logica, le sue regole si possono aggirare e produce falsi positivi che vanno gestiti. In aggiunta proporrei requisiti ASVS, test di sicurezza automatici nella pipeline, analisi statica e delle dipendenze, una verifica di sicurezza periodica, e formazione degli sviluppatori: il WAF come rete di sicurezza, non come soluzione.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 22 ore: principi e riferimenti (2 ore), iniezione (4 ore), XSS e CSRF (4 ore), controllo degli accessi e API (4 ore), SSRF, file e logica (4 ore), ciclo di sviluppo e strumenti (4 ore), più il laboratorio.
    - **Ambienti dedicati**: OWASP Juice Shop, DVWA e le Web Security Academy di PortSwigger offrono applicazioni vulnerabili per esercitarsi legalmente, con livelli di difficoltà crescenti e spiegazioni; vanno usati solo in locale o sulle piattaforme previste.
    - **Prima il test, poi la correzione**: far scrivere agli studenti il test che dimostra un difetto prima di correggerlo, come nel laboratorio, insegna a ragionare come revisori e lascia un'applicazione protetta dalle regressioni.
    - **Revisione del codice in coppia**: scambiare i progetti tra gruppi e cercare i difetti degli altri con la lista ASVS è una delle attività più efficaci e più apprezzate.
    - **Etica e legge**: ogni esercitazione va preceduta da una discussione su autorizzazione, segnalazione responsabile e conseguenze legali dei test non autorizzati (capitolo 38).
    - **Errori comuni**: credere che la validazione nel browser protegga il server; affidarsi a filtri di caratteri invece che alla separazione di dati e codice; nascondere funzioni nell'interfaccia invece di autorizzarle; considerare il WAF una soluzione.
    - **Collegamenti**: il capitolo riprende l'HTTP e i cookie dei capitoli 17 e 18, le query parametrizzate del capitolo 19 e il modello delle minacce del capitolo 26; conviene far ricostruire agli studenti, per ogni vulnerabilità, in quale strato della figura iniziale nasce e in quale si difende.
    - **Osservare senza attaccare**: chiedere alla classe di esaminare, con l'elenco ASVS, un'applicazione che usa ogni giorno (senza provarla attivamente), cercando nelle sue pagine pubbliche indizi delle difese descritte: intestazioni di sicurezza, cookie, politica di divulgazione, file security.txt.
    - **Verifica**: esercizi 1, 2, 6, 8, 11 e 13 per lo scritto; 3–5, 7, 9, 10, 12 e 14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- OWASP, *Application Security Verification Standard 5.0*, *Web Security Testing Guide* e la raccolta delle *Cheat Sheet*, disponibili gratuitamente.
- D. Stuttard, M. Pinto, *The Web Application Hacker's Handbook*, 2ª edizione, Wiley. Il manuale classico sulla verifica delle applicazioni web.
- A. Hoffman, *Web Application Security*, 2ª edizione, O'Reilly, 2024. Attacchi e difese delle applicazioni moderne.
- OWASP, *API Security Top 10* (edizione 2023), con la descrizione dei dieci rischi principali delle API, esempi di scenari d'attacco e le relative difese.
- PortSwigger, *Web Security Academy* (portswigger.net/web-security), con spiegazioni ed esercizi gratuiti per ogni classe di vulnerabilità.
- M. Zalewski, *The Tangled Web*, No Starch Press. Il funzionamento profondo dei browser e le sue conseguenze per la sicurezza.

