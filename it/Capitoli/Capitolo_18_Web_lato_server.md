<p class="lead">Dietro ogni pagina web dinamica, ogni app per telefono e ogni servizio in cloud c'è un programma che gira su un server: riceve le richieste HTTP, controlla chi le invia, applica le regole dell'applicazione, legge e scrive i dati e restituisce una risposta. Questo capitolo presenta il lato server del web: l'architettura delle applicazioni, due tra le piattaforme più diffuse, PHP e Node.js, con cenni a Python, Go, Java e C#; la progettazione delle API; l'autenticazione, dalle sessioni a OAuth; le tecniche per servire milioni di utenti; e la sicurezza lato server secondo la OWASP Top 10, perché il server è l'ultimo baluardo che protegge i dati di tutti gli utenti.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - descrivere l'architettura di un'applicazione web: server web, reverse proxy, server applicativo, database e servizi;
    - scrivere applicazioni lato server in PHP e in Node.js, conoscendone il modello di esecuzione;
    - progettare API REST con risorse, metodi, codici di stato e documentazione OpenAPI, e conoscere le alternative GraphQL e gRPC;
    - gestire l'autenticazione con sessioni, token, password memorizzate correttamente, OAuth 2.0 e OpenID Connect;
    - usare cache, code di messaggi e bilanciamento del carico per far crescere un servizio;
    - riconoscere e prevenire le vulnerabilità della OWASP Top 10:2025, dal controllo degli accessi all'iniezione e al SSRF.

## Le applicazioni web

### Che cosa fa il server

Il browser (capitolo 17) invia una richiesta HTTP (capitolo 8) e attende la risposta. Dal lato server, la richiesta attraversa di solito diversi componenti.

1. Un **bilanciatore di carico** o una **CDN** la ricevono per primi, terminano la connessione TLS e la inoltrano a uno dei server disponibili.
2. Un **server web** o **reverse proxy** (Nginx, Apache, Caddy) serve direttamente i file statici (immagini, CSS, JavaScript) e inoltra le altre richieste all'applicazione.
3. Il **server applicativo** esegue il codice dell'applicazione: il *routing* associa l'indirizzo e il metodo a una funzione, il *middleware* applica i controlli comuni (autenticazione, limiti, registrazione), la logica dell'applicazione elabora la richiesta.
4. L'applicazione legge e scrive i dati in uno o più **database** (capitolo 19), in una **cache** come Redis e in servizi esterni, come un gateway di pagamento o un servizio di posta.
5. La risposta è una pagina HTML generata con un **template**, oppure dati in JSON per un'applicazione client o per un'app.

<figure>
<img src="fig/c18_architettura.svg" alt="">
<figcaption>Figura – Il percorso di una richiesta in un'applicazione web tipica: CDN e bilanciatore, reverse proxy che serve i file statici, istanze identiche del server applicativo senza stato, e i servizi condivisi (database, cache, coda di messaggi) in una rete interna non raggiungibile da Internet.</figcaption>
</figure>

Le combinazioni tipiche di tecnologie si chiamano *stack*: il classico **LAMP** (Linux, Apache, MySQL, PHP), il **MEAN** e il **MERN** (MongoDB, Express, Angular o React, Node.js), e le molte varianti con Python, Java, C# o Go. La scelta dipende dalle competenze del gruppo, dall'ecosistema di librerie e dai requisiti di prestazioni, molto più che da presunte superiorità di un linguaggio.

### Pagine generate sul server, API e soluzioni ibride

Esistono tre modelli principali. Nel modello tradizionale il server genera ogni pagina HTML completa (*server-side rendering*), come fanno WordPress e la maggior parte dei siti PHP: semplice, veloce al primo caricamento, ottimo per i motori di ricerca. Nel modello **SPA più API** il server espone solo un'API in JSON, e tutta l'interfaccia è costruita nel browser da un framework come React (capitolo 17); la stessa API serve anche le app per telefono. I **meta-framework** moderni (Next.js, Nuxt, SvelteKit, Remix) combinano i due approcci: generano l'HTML sul server o in anticipo e lo rendono interattivo nel browser, scegliendo pagina per pagina la strategia migliore.

### Dai CGI ai server applicativi

Il primo meccanismo per generare pagine dinamiche fu il **CGI** (1993): per ogni richiesta il server web avviava un processo, gli passava i dati della richiesta nelle variabili d'ambiente e nello standard input, e inviava al client il suo output. Avviare un processo per richiesta era lento, e nacquero le alternative: moduli caricati nel server web (`mod_php` per Apache), processi permanenti a cui il server inoltra le richieste con il protocollo **FastCGI** (**PHP-FPM**), e server applicativi integrati nel programma stesso, come quelli di Node.js, Go, Java e .NET. Python ha standardizzato l'interfaccia tra server e applicazione con **WSGI** e, per il codice asincrono, **ASGI**, implementate da server come Gunicorn e Uvicorn.

In produzione il server applicativo non è quasi mai esposto direttamente a Internet: davanti c'è un reverse proxy che gestisce TLS, compressione, file statici, limiti sulla dimensione delle richieste e protezione dalle connessioni lente, e che può distribuire il carico tra più istanze.

## PHP

### Il linguaggio del web

PHP nacque nel 1994 come una raccolta di script in C che Rasmus Lerdorf usava per la propria pagina personale (*Personal Home Page Tools*), e divenne nel giro di pochi anni il linguaggio più usato per i siti dinamici, grazie a un modello semplicissimo: un file `.php` è una pagina HTML in cui si inserisce codice tra `<?php` e `?>`, e basta copiarlo su un server condiviso per pubblicarlo. Secondo le rilevazioni di W3Techs, PHP è ancora usato da circa tre quarti dei siti di cui si conosce il linguaggio lato server, soprattutto grazie a **WordPress**, che da solo alimenta più del 40% di tutti i siti web, e a Drupal, Joomla, Magento e MediaWiki, il software di Wikipedia.

Il PHP di oggi è molto diverso da quello degli anni Duemila, famoso per incoerenze e insicurezze. PHP 7 (2015) ha raddoppiato le prestazioni; PHP 8 (2020) ha introdotto un compilatore JIT, gli argomenti con nome, l'espressione `match`, i tipi unione e gli attributi; le versioni successive hanno aggiunto enumerazioni, proprietà di sola lettura, *fiber* per la concorrenza (8.1), gli *hook* delle proprietà (8.4) e l'operatore di concatenamento `|>` (8.5). Il gestore di pacchetti **Composer** e il repository Packagist hanno portato al PHP un ecosistema moderno, con i framework **Laravel** e **Symfony**.

### Il modello di esecuzione

Il modello di PHP è *condividi niente* (*shared nothing*): ogni richiesta parte da zero, esegue lo script e alla fine libera tutta la memoria. Non c'è stato condiviso tra le richieste se non nel database, nella sessione o in una cache esterna. È un modello robusto (un errore o una perdita di memoria non sopravvivono alla richiesta) e facile da scalare aggiungendo server, al prezzo di dover ricaricare a ogni richiesta la configurazione e le connessioni; la cache del bytecode **OPcache** evita almeno di ricompilare gli script ogni volta.

```php
<?php
declare(strict_types=1);

// connessione al database con PDO: errori come eccezioni, query preparate vere
$db = new PDO('sqlite:' . __DIR__ . '/biblioteca.db', options: [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_EMULATE_PREPARES => false,
]);

$autore = $_GET['autore'] ?? '';
$query = $db->prepare('SELECT titolo, anno FROM libri WHERE autore = :autore');
$query->execute(['autore' => $autore]);          // il dato non diventa mai SQL

function e(string $s): string                    // codifica per l'HTML
{
    return htmlspecialchars($s, ENT_QUOTES | ENT_HTML5, 'UTF-8');
}
?>
<h1>Libri di <?= e($autore) ?></h1>
<ul>
<?php foreach ($query as $libro): ?>
  <li><?= e($libro['titolo']) ?> (<?= (int) $libro['anno'] ?>)</li>
<?php endforeach; ?>
</ul>
```

L'esempio contiene le due regole d'oro della sicurezza in PHP, e in qualunque linguaggio lato server: i dati entrano nel database solo come **parametri** di query preparate, mai concatenati nel testo SQL; ed escono nell'HTML solo dopo essere stati **codificati** per il contesto in cui vengono inseriti. I motori di template come Twig e Blade (di Laravel) applicano la codifica automaticamente. Le **sessioni** di PHP (`session_start()` e l'array `$_SESSION`) memorizzano i dati dell'utente sul server, identificati da un cookie: vanno configurate con gli attributi `Secure`, `HttpOnly` e `SameSite` (capitolo 17), e l'identificativo va rigenerato con `session_regenerate_id(true)` dopo l'accesso, per impedire la *session fixation*.

In produzione PHP va configurato con attenzione nel file `php.ini`: `display_errors` disattivato, perché i messaggi d'errore rivelano percorsi e query; `expose_php` disattivato, per non pubblicizzare la versione; limiti ragionevoli su dimensione dei caricamenti, memoria e tempo di esecuzione; le funzioni pericolose non necessarie, come `exec` e `system`, disabilitate con `disable_functions`; e soprattutto una versione ancora supportata, perché ogni ramo di PHP riceve correzioni di sicurezza solo per pochi anni.

## Node.js

### JavaScript sul server

Nel 2009 Ryan Dahl presentò **Node.js**, che portava fuori dal browser il motore JavaScript V8 di Chrome insieme a una libreria di input/output **non bloccante** basata su un ciclo di eventi (la libreria libuv). L'idea centrale era che un server web passa la maggior parte del tempo ad aspettare (il database, il disco, altri servizi), e che invece di dedicare un thread a ogni connessione conviene usare un solo thread che non si blocca mai: ogni operazione lenta viene avviata, e il suo risultato arriva più tardi come evento. Un singolo processo Node.js può così gestire decine di migliaia di connessioni contemporanee con poca memoria.

<figure>
<img src="fig/c18_node.svg" alt="">
<figcaption>Figura – Il modello di Node.js: un solo thread esegue il codice JavaScript; le operazioni di input/output sono delegate al sistema operativo o al pool di thread di libuv, e il loro completamento rientra nel ciclo di eventi come callback o promessa risolta. Un calcolo lungo sul thread principale blocca tutte le richieste.</figcaption>
</figure>

Il rovescio della medaglia è che il thread unico non deve mai essere occupato a lungo: un calcolo pesante, un'espressione regolare catastrofica o una lettura sincrona di un grande file bloccano *tutte* le richieste in corso. I calcoli intensi si spostano nei *worker thread* o in servizi separati, e per sfruttare più core si avviano più processi, con il modulo `cluster` o con un gestore come PM2 o Kubernetes.

Node.js ha portato JavaScript sul server e con esso **npm**, oggi il più grande registro di pacchetti di qualsiasi linguaggio. I framework più usati sono **Express**, minimale e diffusissimo, **Fastify**, più veloce e con la validazione degli schemi integrata, e **NestJS**, strutturato sul modello di Angular. Le versioni con numero pari diventano LTS e sono supportate per circa tre anni. Esistono anche runtime alternativi compatibili: **Deno**, creato dallo stesso Dahl per correggere quelli che considerava errori di progetto di Node (con permessi espliciti per file, rete e ambiente), e **Bun**, scritto in Zig e molto veloce.

```javascript
import express from "express";

const app = express();
app.use(express.json({ limit: "10kb" }));            // limite alla dimensione

const libri = new Map([[1, { id: 1, titolo: "Il nome della rosa", anno: 1980 }]]);
let prossimo = 2;

app.get("/api/libri/:id", (req, res) => {
  const libro = libri.get(Number(req.params.id));
  if (!libro) return res.status(404).json({ errore: "libro inesistente" });
  res.json(libro);
});

app.post("/api/libri", (req, res) => {
  const { titolo, anno } = req.body ?? {};
  if (typeof titolo !== "string" || !Number.isInteger(anno))
    return res.status(400).json({ errore: "titolo e anno obbligatori" });
  const libro = { id: prossimo++, titolo, anno };
  libri.set(libro.id, libro);
  res.status(201).location(`/api/libri/${libro.id}`).json(libro);
});

app.listen(3000, "127.0.0.1");
```

### Le altre piattaforme

Ogni linguaggio principale ha i propri framework web. In **Python** (capitolo 12) **Django** è un framework completo, con ORM, pannello di amministrazione e protezioni di sicurezza integrate; **Flask** è minimale ed estensibile; **FastAPI** usa le annotazioni di tipo e Pydantic per validare automaticamente richieste e risposte e generare la documentazione dell'API. In **Java** e **Kotlin** dominano **Spring Boot** e, per i microservizi più leggeri, Quarkus e Ktor (capitolo 15); in **C#** ASP.NET Core (capitolo 16). **Go**, creato da Google nel 2009, ha nella libreria standard un server HTTP completo e pronto per la produzione, e compila in un unico eseguibile senza dipendenze: è il linguaggio di Docker, Kubernetes e di molti strumenti di rete e di sicurezza. **Ruby on Rails** ha introdotto molte convenzioni poi copiate ovunque, e **Rust** con framework come Axum è sempre più usato dove servono insieme prestazioni e sicurezza della memoria.

## Progettare le API

### REST

La maggior parte delle API web segue lo stile **REST** (*Representational State Transfer*), descritto da Roy Fielding nella sua tesi di dottorato del 2000. In un'API REST i dati sono organizzati in **risorse** identificate da URL (`/libri`, `/libri/42`, `/utenti/7/prestiti`), e le operazioni si esprimono con i **metodi HTTP** (capitolo 8), ciascuno con un significato preciso.

| Metodo | Uso | Sicuro | Idempotente | Risposta tipica |
|---|---|---|---|---|
| `GET /libri` | elenco, con filtri e paginazione | sì | sì | 200 OK |
| `GET /libri/42` | lettura di una risorsa | sì | sì | 200 OK, 404 Not Found |
| `POST /libri` | creazione | no | no | 201 Created con `Location` |
| `PUT /libri/42` | sostituzione completa | no | sì | 200 OK o 204 No Content |
| `PATCH /libri/42` | modifica parziale | no | di norma no | 200 OK |
| `DELETE /libri/42` | cancellazione | no | sì | 204 No Content |

Un metodo è **sicuro** se non modifica lo stato del server, e **idempotente** se ripeterlo più volte ha lo stesso effetto che eseguirlo una volta. L'idempotenza è importante perché le reti perdono messaggi: un client che non riceve risposta a un `PUT` può ritentarlo senza danni, mentre ripetere un `POST` può creare due ordini. Per rendere ripetibili le operazioni non idempotenti, come un pagamento, molte API accettano una **chiave di idempotenza** in un'intestazione, generata dal client: il server ricorda le chiavi già viste e non esegue due volte la stessa operazione.

I **codici di stato** comunicano l'esito: 2xx successo, 3xx reindirizzamento, 4xx errore del client (400 richiesta non valida, 401 non autenticato, 403 non autorizzato, 404 inesistente, 409 conflitto, 422 dati non validi, 429 troppe richieste), 5xx errore del server. Gli errori vanno restituiti in un formato coerente, come quello standard *Problem Details* (RFC 9457), senza esporre dettagli interni come tracce dello stack o messaggi del database. Le buone pratiche comprendono anche la **paginazione** degli elenchi (con un cursore più che con un numero di pagina, per i dati che cambiano), il **versionamento** (`/v2/libri` o un'intestazione), la validazione rigorosa degli input e una documentazione leggibile dalle macchine in formato **OpenAPI**, da cui strumenti come Swagger UI generano pagine interattive e client in molti linguaggi.

### Alternative a REST

**GraphQL**, sviluppato da Facebook e pubblicato nel 2015, espone un unico punto di accesso e un *schema* tipizzato; il client chiede esattamente i campi che gli servono, anche di risorse collegate, in una sola richiesta, evitando sia di ricevere dati inutili sia di dover fare molte richieste in sequenza. In cambio il server deve proteggersi da query troppo complesse o profonde, e la cache HTTP standard funziona male. **gRPC**, di Google, usa HTTP/2 e il formato binario Protocol Buffers, con interfacce definite in un file `.proto` da cui si genera il codice: è efficiente e fortemente tipizzato, ed è molto usato nella comunicazione tra microservizi (capitolo 10).

Per le comunicazioni in tempo reale il server può inviare dati al client senza attendere una richiesta: con i **WebSocket**, un canale bidirezionale permanente usato da chat, giochi e strumenti collaborativi, o con i **Server-Sent Events**, un flusso di eventi dal server al client su una normale risposta HTTP, più semplice e sufficiente per notifiche e aggiornamenti. I **webhook** rovesciano la direzione tra servizi: invece di interrogare continuamente un'API per sapere se è successo qualcosa, un servizio registra un indirizzo che verrà chiamato quando l'evento si verifica, come fa un gateway di pagamento quando una transazione viene completata. Un webhook va sempre verificato, di solito con una firma HMAC del corpo calcolata con un segreto condiviso, perché chiunque può inviare richieste a quell'indirizzo.

!!! esperienza "Dall'esperienza"
    I bot che ho scritto per i miei progetti personali comunicano con Telegram attraverso la sua API: ricevono i messaggi, chiamano altri servizi e rispondono. Collegarli tra loro mi ha fatto capire in pratica che cosa sono un'API, un token di accesso e una richiesta HTTP, più di qualsiasi definizione.


## Autenticazione e autorizzazione

### Memorizzare le password

L'**autenticazione** verifica chi è l'utente; l'**autorizzazione** decide che cosa può fare (capitolo 28). La forma più comune di autenticazione è ancora la password, e il modo di memorizzarla è una delle decisioni più importanti di un'applicazione, perché prima o poi un database può essere sottratto. Le password non si memorizzano mai in chiaro né cifrate, ma con una **funzione di hash lenta e con sale**, progettata apposta per rendere costosi gli attacchi a forza bruta: **Argon2id**, vincitrice della Password Hashing Competition del 2015 e prima scelta delle raccomandazioni OWASP, oppure **scrypt** o **bcrypt**. Il **sale** è un valore casuale diverso per ogni utente, memorizzato insieme all'hash, che impedisce di usare tabelle precalcolate e fa sì che due password uguali abbiano hash diversi. Un hash veloce come SHA-256, anche con il sale, non è adatto: una scheda grafica ne calcola miliardi al secondo (capitolo 27).

### Sessioni e token

Dopo l'accesso, il server deve riconoscere le richieste successive dello stesso utente. Le due soluzioni principali hanno compromessi diversi.

- Con le **sessioni** il server genera un identificativo casuale lungo, lo memorizza (in memoria, nel database o in Redis) insieme ai dati dell'utente, e lo invia al browser in un cookie con gli attributi di sicurezza. A ogni richiesta il server cerca la sessione. Revocare un accesso è immediato (si cancella la sessione), ma serve un archivio condiviso tra tutti i server.
- Con i **token firmati**, tipicamente **JWT** (*JSON Web Token*), il server inserisce identità, ruoli e scadenza in un documento JSON firmato con una chiave segreta (HMAC) o privata (RSA, ECDSA, EdDSA) e lo consegna al client. A ogni richiesta verifica la firma senza consultare alcun archivio, e qualunque servizio che conosca la chiave di verifica può farlo. Il rovescio della medaglia è che un token rubato resta valido fino alla scadenza: si usano quindi token di accesso brevi (minuti) e token di rinnovo più lunghi, revocabili.

<figure>
<img src="fig/c18_sessioni.svg" alt="">
<figcaption>Figura – Sessione sul server e token firmato a confronto: con la sessione il cookie contiene solo un identificativo casuale e i dati restano sul server; con il JWT i dati viaggiano nel token, leggibili da chiunque ma non modificabili senza invalidare la firma.</figcaption>
</figure>

Un JWT è **firmato, non cifrato**: le sue tre parti, intestazione, contenuto e firma, sono semplicemente codificate in Base64URL, e chiunque può leggerne il contenuto. Non deve quindi contenere dati riservati. Le librerie JWT sono state anche fonte di vulnerabilità gravi: alcune accettavano token con l'algoritmo `none`, cioè senza firma, o permettevano di scambiare l'algoritmo asimmetrico RS256 con HS256 usando la chiave *pubblica* come segreto HMAC. La regola è fissare nel server l'algoritmo atteso, verificare sempre firma, scadenza, emittente e destinatario, e non fidarsi mai del campo `alg` del token.

### OAuth 2.0 e OpenID Connect

Quando un'applicazione deve accedere ai dati di un utente presso un altro servizio (il calendario, le foto, il repository) o quando si vuole permettere l'accesso con un account esistente ("Accedi con Google", "Accedi con SPID"), si usano **OAuth 2.0** e **OpenID Connect**. OAuth 2.0 è un protocollo di **delega dell'autorizzazione**: l'utente autorizza un'applicazione ad accedere a certe risorse a suo nome, senza mai darle la propria password, e l'applicazione riceve un *token di accesso* limitato nel tempo e negli scopi. OpenID Connect aggiunge sopra OAuth l'**autenticazione**: un *ID token*, un JWT firmato che attesta chi è l'utente.

Il flusso raccomandato per le applicazioni web e mobili è l'**Authorization Code con PKCE**: l'applicazione reindirizza l'utente al server di autorizzazione, l'utente si autentica lì e acconsente, il server rimanda l'utente all'applicazione con un codice monouso, e l'applicazione scambia il codice con i token in una richiesta diretta. PKCE (*Proof Key for Code Exchange*) lega il codice all'applicazione che ha iniziato il flusso con un segreto generato al momento, impedendo che un codice intercettato venga usato da altri. Gli altri flussi della prima versione di OAuth, come l'*implicit flow*, che restituiva il token direttamente nell'indirizzo, e il *password grant*, in cui l'applicazione riceveva la password dell'utente, sono oggi sconsigliati e sono stati eliminati dalla bozza di OAuth 2.1. Per le comunicazioni tra servizi senza un utente si usa invece il flusso *client credentials*, in cui il servizio si autentica con le proprie credenziali. Il capitolo 28 approfondisce questi protocolli insieme all'autenticazione a più fattori e alle *passkey*.

<figure>
<img src="fig/c18_oauth.svg" alt="">
<figcaption>Figura – Il flusso Authorization Code con PKCE: l'applicazione non vede mai la password dell'utente; riceve un codice monouso tramite il browser e lo scambia con i token in una richiesta diretta al server di autorizzazione, dimostrando con il <code>code_verifier</code> di essere la stessa applicazione che ha iniziato il flusso.</figcaption>
</figure>

## Prestazioni e scalabilità

Un servizio cresce in due modi: **verticalmente**, con un server più potente, fino a un limite fisico e di costo; e **orizzontalmente**, aggiungendo server identici dietro un bilanciatore di carico. La crescita orizzontale richiede server applicativi **senza stato**: tutto ciò che deve sopravvivere tra una richiesta e l'altra (sessioni, file caricati, code di lavoro) sta in servizi condivisi, così che qualsiasi istanza possa servire qualsiasi richiesta, e le istanze si possano aggiungere, togliere e sostituire liberamente (capitolo 10).

Gli strumenti principali per le prestazioni sono:

- la **cache** a più livelli: le intestazioni HTTP (`Cache-Control`, `ETag`) permettono a browser e CDN di riusare le risposte; una cache in memoria come **Redis** conserva i risultati delle query costose e le sessioni; il database ha la propria cache. La difficoltà classica è l'**invalidazione**: decidere quando un dato in cache non è più valido;
- le **code di messaggi** (RabbitMQ, Kafka, Redis Streams, i servizi dei fornitori cloud), che spostano il lavoro lento fuori dal ciclo richiesta-risposta: l'invio di una mail, la generazione di un PDF o l'elaborazione di un video vengono messi in coda e svolti da processi separati, e l'utente riceve subito una risposta;
- le **CDN**, che distribuiscono i contenuti statici e, sempre più spesso, anche codice da eseguire (*edge computing*) su server vicini agli utenti;
- la **limitazione della frequenza** (*rate limiting*), che protegge il servizio dagli abusi e dagli attacchi a forza bruta restituendo `429 Too Many Requests` a chi supera una soglia; l'algoritmo più comune è il *token bucket*, usato nel laboratorio del capitolo.

## La sicurezza lato server

### La OWASP Top 10

L'**OWASP** (*Open Worldwide Application Security Project*) è una fondazione senza scopo di lucro che pubblica guide, strumenti e, ogni tre o quattro anni, la **Top 10**, la classifica delle categorie di rischio più importanti per le applicazioni web, basata sui dati di centinaia di migliaia di applicazioni analizzate e su un sondaggio tra i professionisti. La versione 2025 è la seguente.

| Codice | Categoria | Esempi |
|---|---|---|
| A01 | Controllo degli accessi violato | IDOR, funzioni di amministrazione senza controllo, CORS permissivo, SSRF |
| A02 | Configurazione errata | pagine di debug attive, credenziali predefinite, intestazioni mancanti |
| A03 | Catena di fornitura del software | dipendenze vulnerabili o compromesse, pipeline di build non protette |
| A04 | Errori crittografici | dati in chiaro, algoritmi deboli, password con hash veloci |
| A05 | Iniezione | SQL, comandi del sistema, LDAP, XSS, template |
| A06 | Progettazione insicura | assenza di limiti, logica aggirabile, nessun modello delle minacce |
| A07 | Errori di autenticazione | forza bruta, sessioni non invalidate, MFA assente |
| A08 | Integrità di software e dati | deserializzazione, aggiornamenti non firmati |
| A09 | Registrazione e allarmi insufficienti | attacchi non registrati o non segnalati |
| A10 | Gestione errata delle condizioni eccezionali | errori che lasciano stati incoerenti o aperti |

Il **controllo degli accessi violato** è al primo posto per la seconda edizione consecutiva, ed è il problema più tipicamente lato server. Il caso più comune è l'**IDOR** (*Insecure Direct Object Reference*): l'API `GET /api/fatture/1043` restituisce la fattura a chiunque sia autenticato, senza verificare che appartenga all'utente che la chiede, e cambiando il numero si leggono le fatture degli altri. Il controllo va fatto su ogni singola richiesta, sul server, in base all'identità dell'utente e non a parametri che il client può modificare; nascondere un pulsante nell'interfaccia non protegge nulla.

### SSRF e iniezione

Il **Server-Side Request Forgery** (SSRF), incluso dalla Top 10:2025 nella categoria A01, si verifica quando un'applicazione scarica una risorsa da un URL fornito dall'utente (l'anteprima di un link, l'importazione di un'immagine, un webhook) senza limitarne la destinazione. L'attaccante fa fare al server richieste verso la rete interna, che dall'esterno non raggiungerebbe: pannelli di amministrazione, database, e soprattutto il **servizio dei metadati** dei fornitori cloud all'indirizzo `169.254.169.254`, che restituisce le credenziali temporanee assegnate alla macchina virtuale. Nel 2019 un SSRF in un firewall applicativo mal configurato permise di ottenere in questo modo le credenziali di un server di Capital One e di sottrarre i dati di oltre cento milioni di clienti. Le difese sono un elenco di destinazioni ammesse, il blocco degli indirizzi privati e di quelli dei metadati (verificando l'indirizzo dopo la risoluzione DNS e dopo ogni reindirizzamento), la versione 2 del servizio dei metadati di AWS, che richiede un token ottenuto con una richiesta `PUT`, e la segmentazione della rete.

L'**iniezione** si verifica quando dati dell'utente vengono interpretati come codice da un interprete: SQL (capitolo 19), comandi della shell, query LDAP, espressioni dei template eseguiti sul server (*server-side template injection*), percorsi di file (*path traversal*). La regola è sempre la stessa: separare dati e codice con le API che lo garantiscono (query parametrizzate, elenchi di argomenti invece di una stringa per la shell, risoluzione e verifica dei percorsi) e validare gli input con elenchi di valori ammessi.

### Buone pratiche di esercizio

La sicurezza di un'applicazione dipende anche da come viene messa in produzione:

- tutto il traffico in **HTTPS**, con HSTS e certificati rinnovati automaticamente (Let's Encrypt);
- le **intestazioni di sicurezza** viste nel capitolo 17 (CSP, `frame-ancestors`, cookie protetti) e nessuna informazione superflua nelle risposte, come versioni del server o tracce degli errori;
- il **minimo privilegio**: l'applicazione gira con un utente senza privilegi, si collega al database con un utente che può fare solo ciò che serve, e i segreti stanno in un gestore apposito, non nel codice né nel repository;
- i caricamenti di file controllati per tipo e dimensione, salvati fuori dalla cartella pubblica e con nomi generati dal server;
- la **registrazione** degli eventi di sicurezza (accessi, fallimenti, modifiche dei permessi, errori di validazione) in un sistema centrale, con allarmi sugli schemi sospetti (capitolo 33);
- un **WAF** (*Web Application Firewall*) può filtrare gli attacchi più comuni, ma è una difesa aggiuntiva e non sostituisce il codice corretto: il caso Capital One mostra che può diventare esso stesso una superficie d'attacco.

## !Riepilogo

- Una richiesta attraversa CDN, bilanciatore, reverse proxy e server applicativo, che usa database, cache e servizi; il server applicativo non va esposto direttamente.
- Le pagine si generano sul server, nel browser da un'API, o con i meta-framework che combinano i due approcci.
- PHP, con WordPress, Laravel e Symfony, serve ancora la maggior parte dei siti dinamici; il suo modello *shared nothing* ricomincia da zero a ogni richiesta.
- Node.js esegue JavaScript su un solo thread con un ciclo di eventi non bloccante: gestisce molte connessioni, ma un calcolo lungo blocca tutto.
- Le API REST usano risorse, metodi con semantica precisa (sicuri, idempotenti), codici di stato, paginazione, versionamento e documentazione OpenAPI; GraphQL, gRPC, WebSocket, SSE e webhook coprono altri bisogni.
- Le password si memorizzano con Argon2id, scrypt o bcrypt; le sessioni restano sul server, i JWT viaggiano firmati ma non cifrati e vanno verificati fissando l'algoritmo; OAuth 2.0 delega l'autorizzazione, OpenID Connect aggiunge l'autenticazione, con il flusso Authorization Code e PKCE.
- Server senza stato, cache, code di messaggi, CDN e limiti di frequenza permettono di crescere orizzontalmente.
- La OWASP Top 10:2025 è guidata dal controllo degli accessi violato (IDOR, SSRF); seguono configurazione, catena di fornitura, crittografia e iniezione. HTTPS, minimo privilegio, segreti protetti e registrazione degli eventi completano la difesa.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Elenca i componenti attraversati da una richiesta in un'applicazione web tipica e il compito di ciascuno. Perché il server applicativo non va esposto direttamente su Internet?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>2.</b> Che cosa significa che PHP segue il modello <em>shared nothing</em>? Quali vantaggi e quali costi ha rispetto a un server Node.js?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Un server Node.js risponde in pochi millisecondi, ma diventa lentissimo per tutti quando un utente carica un file CSV di 200 MB da elaborare. Perché? Proponi due soluzioni.</p>
<p class="esercizio"><span class="liv">◆</span> <b>4.</b> Per ciascuna operazione scegli metodo HTTP, URL e codice di stato della risposta: elencare i prestiti di un utente; registrare un nuovo prestito; prolungare la scadenza di un prestito; cancellare un prestito; leggere un prestito inesistente.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Che cosa significano "sicuro" e "idempotente" per un metodo HTTP? Perché un pagamento con <code>POST</code> richiede una chiave di idempotenza?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Perché le password non si memorizzano con SHA-256, anche con il sale? Che cosa rende Argon2id più adatto?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Confronta sessioni sul server e JWT: dove sono i dati, come si revoca un accesso, che cosa serve per avere più server applicativi?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Un JWT contiene <code>{"sub": "anna", "ruolo": "studente"}</code>. Un utente lo decodifica, cambia il ruolo in <code>"admin"</code> e lo rimanda. Che cosa deve accadere? Perché è pericoloso un server che accetta l'algoritmo indicato nel token?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Che differenza c'è tra OAuth 2.0 e OpenID Connect? A che cosa serve PKCE?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Perché i server applicativi devono essere senza stato per crescere orizzontalmente? Dove vanno sessioni e file caricati?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Che cos'è un IDOR? Mostra con un esempio di API come si sfrutta e come si corregge.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>12.</b> Un servizio genera l'anteprima dei link che gli utenti incollano nella chat. Descrivi un attacco SSRF contro un'istanza cloud e le difese da adottare.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Che cos'è un attacco CSRF? Quali due difese usa il libro degli ospiti del laboratorio?</p>
<p class="esercizio"><span class="liv">◆</span> <b>14.</b> Perché un WAF non può sostituire la correzione del codice? Cita un caso reale.</p>

## !Laboratorio di programmazione

### Un libro degli ospiti sicuro in PHP

<p class="esercizio"><span class="lang">PHP</span><span class="lang">Bash</span><span class="liv">◆◆</span> Realizza in un solo file PHP un libro degli ospiti con database SQLite, protetto da iniezione SQL, XSS e CSRF, e verificalo con uno script <code>curl</code>.</p>

La pagina usa le sessioni con cookie protetti, un token CSRF casuale legato alla sessione e confrontato in tempo costante con `hash_equals`, query preparate, codifica di ogni dato con `htmlspecialchars`, validazione delle lunghezze sul server e lo schema *Post/Redirect/Get*: dopo un invio riuscito il server risponde con un reindirizzamento 303, così che ricaricare la pagina non invii di nuovo il modulo.

```php
<?php
// index.php - libro degli ospiti: query preparate, codifica, token CSRF
declare(strict_types=1);

session_set_cookie_params([
    'httponly' => true,
    'samesite' => 'Lax',
    'secure' => ($_SERVER['HTTPS'] ?? '') === 'on',   // in produzione: sempre true
]);
session_start();
$_SESSION['csrf'] ??= bin2hex(random_bytes(32));

$db = new PDO('sqlite:' . __DIR__ . '/ospiti.db', options: [
    PDO::ATTR_ERRMODE => PDO::ERRMODE_EXCEPTION,
    PDO::ATTR_DEFAULT_FETCH_MODE => PDO::FETCH_ASSOC,
]);
$db->exec('CREATE TABLE IF NOT EXISTS messaggi (
    id INTEGER PRIMARY KEY, nome TEXT NOT NULL, testo TEXT NOT NULL,
    creato TEXT NOT NULL DEFAULT CURRENT_TIMESTAMP)');

function e(string $s): string
{
    return htmlspecialchars($s, ENT_QUOTES | ENT_HTML5, 'UTF-8');
}

$errori = [];
if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    if (!hash_equals($_SESSION['csrf'], (string) ($_POST['csrf'] ?? ''))) {
        http_response_code(403);                   // richiesta non nata dal modulo
        exit('Token CSRF non valido');
    }
    $nome = trim((string) ($_POST['nome'] ?? ''));
    $testo = trim((string) ($_POST['testo'] ?? ''));
    if ($nome === '' || mb_strlen($nome) > 40)
        $errori[] = 'Nome da 1 a 40 caratteri.';
    if ($testo === '' || mb_strlen($testo) > 500)
        $errori[] = 'Messaggio da 1 a 500 caratteri.';
    if (!$errori) {
        $db->prepare('INSERT INTO messaggi (nome, testo) VALUES (?, ?)')
           ->execute([$nome, $testo]);
        header('Location: /', true, 303);               // Post/Redirect/Get
        exit;
    }
}
$messaggi = $db->query(
    'SELECT nome, testo, creato FROM messaggi ORDER BY id DESC LIMIT 20');
header("Content-Security-Policy: default-src 'self'; frame-ancestors 'none'");
?>
<!doctype html>
<html lang="it">
<head><meta charset="utf-8"><title>Libro degli ospiti</title></head>
<body>
<h1>Libro degli ospiti</h1>
<?php foreach ($errori as $err): ?>
  <p role="alert"><?= e($err) ?></p>
<?php endforeach; ?>
<form method="post">
  <input type="hidden" name="csrf" value="<?= e($_SESSION['csrf']) ?>">
  <label>Nome <input name="nome" maxlength="40" required></label>
  <label>Messaggio <textarea name="testo" maxlength="500" required></textarea></label>
  <button>Firma</button>
</form>
<?php foreach ($messaggi as $m): ?>
  <article><h2><?= e($m['nome']) ?></h2><p><?= nl2br(e($m['testo'])) ?></p>
  <small><?= e($m['creato']) ?></small></article>
<?php endforeach; ?>
</body>
</html>
```

```bash
#!/usr/bin/env bash
# prova_ospiti.sh - verifica del libro degli ospiti con curl
set -euo pipefail
URL=http://127.0.0.1:8000/
J=$(mktemp)                                           # cookie della sessione

token=$(curl -s -c "$J" "$URL" \
        | grep -o 'name="csrf" value="[0-9a-f]*"' | cut -d'"' -f4)
echo "token CSRF: ${token:0:16}…"

echo "1) messaggio con HTML e un tentativo di iniezione SQL:"
curl -s -b "$J" -o /dev/null -w "   risposta %{http_code}\n" \
     --data-urlencode "csrf=$token" \
     --data-urlencode "nome=Mallory'); DROP TABLE messaggi;--" \
     --data-urlencode "testo=<script>alert('XSS')</script>" "$URL"
curl -s -b "$J" "$URL" | grep -A1 '<article>' | sed 's/^/   /'

echo "2) stesso invio senza token (come farebbe un sito esterno):"
curl -s -b "$J" -w "  [%{http_code}]\n" --data "nome=x&testo=y" "$URL" \
    | sed "s/^/   /"

echo "3) nome troppo lungo:"
curl -s -b "$J" --data-urlencode "csrf=$token" \
     --data-urlencode "nome=$(printf 'a%.0s' {1..50})" \
     --data "testo=ciao" "$URL" | grep 'role="alert"' | sed 's/^ */   /'
```

```text
$ php -S 127.0.0.1:8000 &
$ ./prova_ospiti.sh
token CSRF: 1ba7e38ea8c5b8a9…
1) messaggio con HTML e un tentativo di iniezione SQL:
   risposta 303
   <article><h2>Mallory&apos;); DROP TABLE messaggi;--</h2>
   <p>&lt;script&gt;alert(&apos;XSS&apos;)&lt;/script&gt;</p>
2) stesso invio senza token (come farebbe un sito esterno):
   Token CSRF non valido  [403]
3) nome troppo lungo:
   <p role="alert">Nome da 1 a 40 caratteri.</p>
```

La tabella non è stata cancellata e lo script non viene eseguito: entrambi i tentativi diventano testo innocuo. Il server di sviluppo integrato (`php -S`) va bene solo per le prove; in produzione si usa PHP-FPM dietro Nginx o Apache. Estensioni: aggiungere la moderazione, con un'area protetta da password per approvare i messaggi; limitare a tre messaggi per minuto per sessione; riscrivere l'applicazione con Laravel e confrontare la quantità di codice.

### Un'API autenticata con FastAPI

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆◆</span> Realizza un'API per note personali con registrazione, accesso, password memorizzate con Argon2id, token JWT di breve durata e controllo del proprietario su ogni nota; verifica con pytest i casi di attacco più comuni.</p>

FastAPI valida automaticamente i dati in ingresso a partire dai modelli Pydantic (lunghezze, formato del nome) e genera la documentazione OpenAPI, consultabile all'indirizzo `/docs`. La funzione `utente_corrente` è una *dipendenza*: FastAPI la esegue prima di ogni funzione che la richiede, e se il token non è valido la richiesta si ferma lì.

```python
"""API delle note personali: password con Argon2id, token JWT, controllo accessi."""
import os
import secrets
from datetime import datetime, timedelta, timezone

import jwt                                       # PyJWT
from argon2 import PasswordHasher
from argon2.exceptions import VerifyMismatchError
from fastapi import Depends, FastAPI, HTTPException, status
from fastapi.security import HTTPAuthorizationCredentials, HTTPBearer
from pydantic import BaseModel, Field

SEGRETO = os.environ.get("JWT_SEGRETO") or secrets.token_urlsafe(32)
ALGORITMO = "HS256"
hasher = PasswordHasher()                        # Argon2id, parametri raccomandati
app = FastAPI(title="Note")

# "database" in memoria per il laboratorio
utenti: dict[str, str] = {}                      # nome -> hash della password
note: dict[int, dict] = {}
FINTO = hasher.hash("password-inesistente")      # per tempi uguali (vedi login)


class Credenziali(BaseModel):
    nome: str = Field(min_length=3, max_length=30, pattern=r"^[a-z0-9_]+$")
    password: str = Field(min_length=12, max_length=128)


class NuovaNota(BaseModel):
    testo: str = Field(min_length=1, max_length=2000)


@app.post("/registrazione", status_code=201)
def registrazione(c: Credenziali):
    if c.nome in utenti:
        raise HTTPException(409, "nome non disponibile")
    utenti[c.nome] = hasher.hash(c.password)
    return {"nome": c.nome}


@app.post("/accesso")
def accesso(c: Credenziali):
    try:                     # si verifica comunque un hash, anche se l'utente non
        hasher.verify(utenti.get(c.nome, FINTO), c.password)   # esiste: i tempi
        if c.nome not in utenti:                               # non rivelano chi
            raise VerifyMismatchError                          # è registrato
    except VerifyMismatchError:
        raise HTTPException(401, "credenziali non valide")     # messaggio unico
    adesso = datetime.now(timezone.utc)
    token = jwt.encode({"sub": c.nome, "iat": adesso,
                        "exp": adesso + timedelta(minutes=15)}, SEGRETO, ALGORITMO)
    return {"access_token": token, "token_type": "bearer"}


def utente_corrente(
        cred: HTTPAuthorizationCredentials = Depends(HTTPBearer())) -> str:
    try:
        dati = jwt.decode(cred.credentials, SEGRETO, algorithms=[ALGORITMO],
                          options={"require": ["sub", "exp"]})
    except jwt.PyJWTError:
        raise HTTPException(status.HTTP_401_UNAUTHORIZED, "token non valido")
    return dati["sub"]


@app.post("/note", status_code=201)
def crea_nota(n: NuovaNota, utente: str = Depends(utente_corrente)):
    nid = len(note) + 1
    note[nid] = {"id": nid, "proprietario": utente, "testo": n.testo}
    return note[nid]


@app.get("/note/{nid}")
def leggi_nota(nid: int, utente: str = Depends(utente_corrente)):
    nota = note.get(nid)
    if nota is None or nota["proprietario"] != utente:   # il controllo che evita
        raise HTTPException(404, "nota inesistente")     # l'IDOR (e non rivela
    return nota                                          # se la nota esiste)
```

```python
import jwt
from fastapi.testclient import TestClient

from app import app

client = TestClient(app)


def accedi(nome: str, password: str = "una-password-lunga") -> dict:
    client.post("/registrazione", json={"nome": nome, "password": password})
    r = client.post("/accesso", json={"nome": nome, "password": password})
    return {"Authorization": f"Bearer {r.json()['access_token']}"}


def test_password_corta_rifiutata():
    r = client.post("/registrazione", json={"nome": "eva", "password": "123"})
    assert r.status_code == 422


def test_credenziali_errate_stesso_messaggio():
    accedi("anna")
    r1 = client.post("/accesso", json={"nome": "anna", "password": "sbagliata-lunga"})
    r2 = client.post("/accesso",
                     json={"nome": "nessuno", "password": "sbagliata-lunga"})
    assert r1.status_code == r2.status_code == 401
    assert r1.json() == r2.json()


def test_idor_bloccato():
    anna, bob = accedi("anna2"), accedi("bob")
    nid = client.post("/note", json={"testo": "segreto di Anna"},
                      headers=anna).json()["id"]
    assert client.get(f"/note/{nid}", headers=anna).status_code == 200
    assert client.get(f"/note/{nid}", headers=bob).status_code == 404


def test_token_alterato_o_senza_firma():
    vero = accedi("carla")["Authorization"].split()[1]
    dati = jwt.decode(vero, options={"verify_signature": False})
    dati["sub"] = "anna2"                               # si prova a diventare Anna
    falso = jwt.encode(dati, "chiave-indovinata-a-caso-ma-lunga", "HS256")
    senza_firma = jwt.encode(dati, None, algorithm="none")
    for t in (falso, senza_firma):
        r = client.get("/note/1", headers={"Authorization": f"Bearer {t}"})
        assert r.status_code == 401


def test_senza_token():
    assert client.get("/note/1").status_code in (401, 403)
```

```text
$ python -m pytest -v test_app.py
test_app.py::test_password_corta_rifiutata PASSED
test_app.py::test_credenziali_errate_stesso_messaggio PASSED
test_app.py::test_idor_bloccato PASSED
test_app.py::test_token_alterato_o_senza_firma PASSED
test_app.py::test_senza_token PASSED
5 passed in 1.72s
```

Tre dettagli meritano attenzione. L'accesso restituisce lo stesso messaggio, e impiega circa lo stesso tempo, sia per un utente inesistente sia per una password sbagliata, per non permettere di scoprire quali nomi sono registrati (*user enumeration*). La decodifica del token fissa l'algoritmo atteso, e il test verifica che un token firmato con un'altra chiave o con l'algoritmo `none` venga rifiutato. E la nota di un altro utente risponde 404 invece di 403, per non rivelare nemmeno che esiste. Estensioni: salvare utenti e note in SQLite con SQLAlchemy; aggiungere i token di rinnovo con revoca; sostituire HS256 con EdDSA e pubblicare la chiave pubblica in formato JWKS.

### Un limite di frequenza in Go

<p class="esercizio"><span class="lang">Go</span><span class="liv">◆◆</span> Scrivi un middleware HTTP che limiti le richieste di ogni indirizzo IP con l'algoritmo <em>token bucket</em> e verificalo su un tentativo di forza bruta, usando un orologio simulato per rendere le prove ripetibili.</p>

Ogni indirizzo ha un secchio con al massimo cinque gettoni, che si ricarica di un gettone al secondo: sono ammessi brevi picchi, ma non un ritmo sostenuto superiore al limite. La mappa dei secchi è protetta da un mutex, perché il server HTTP di Go serve ogni richiesta in una goroutine separata. Il pacchetto `httptest` permette di provare il gestore senza aprire porte di rete.

```go
// main.go - limite di frequenza per indirizzo IP con l'algoritmo token bucket
package main

import (
	"fmt"
	"net"
	"net/http"
	"net/http/httptest"
	"sync"
	"time"
)

// Secchio: contiene fino a capacita gettoni e se ne riaggiungono ricarica al
// secondo; ogni richiesta consuma un gettone, e senza gettoni si rifiuta.
type Secchio struct {
	gettoni float64
	ultimo  time.Time
}

type Limitatore struct {
	mu        sync.Mutex
	secchi    map[string]*Secchio
	capacita  float64
	ricarica  float64 // gettoni al secondo
	adessoFun func() time.Time
}

func NuovoLimitatore(capacita, ricarica float64) *Limitatore {
	return &Limitatore{secchi: map[string]*Secchio{}, capacita: capacita,
		ricarica: ricarica, adessoFun: time.Now}
}

func (l *Limitatore) Consenti(chiave string) bool {
	l.mu.Lock() // più goroutine servono richieste in parallelo
	defer l.mu.Unlock()
	adesso := l.adessoFun()
	s, ok := l.secchi[chiave]
	if !ok {
		s = &Secchio{gettoni: l.capacita, ultimo: adesso}
		l.secchi[chiave] = s
	}
	trascorsi := adesso.Sub(s.ultimo).Seconds()
	s.gettoni = min(l.capacita, s.gettoni+trascorsi*l.ricarica)
	s.ultimo = adesso
	if s.gettoni < 1 {
		return false
	}
	s.gettoni--
	return true
}

// Middleware: avvolge un gestore HTTP e applica il limite prima di chiamarlo.
func (l *Limitatore) Middleware(succ http.Handler) http.Handler {
	return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		// l'indirizzo della connessione, non X-Forwarded-For, che il client
		// può falsificare (salvo che sia impostato da un proxy fidato)
		ip, _, err := net.SplitHostPort(r.RemoteAddr)
		if err != nil {
			ip = r.RemoteAddr
		}
		if !l.Consenti(ip) {
			w.Header().Set("Retry-After", "1")
			http.Error(w, "troppe richieste", http.StatusTooManyRequests)
			return
		}
		succ.ServeHTTP(w, r)
	})
}

func main() {
	mux := http.NewServeMux()
	mux.HandleFunc("POST /accesso", func(w http.ResponseWriter, r *http.Request) {
		fmt.Fprintln(w, "credenziali verificate")
	})

	orologio := time.Date(2026, 3, 12, 9, 0, 0, 0, time.UTC) // tempo simulato
	lim := NuovoLimitatore(5, 1)                             // 5 subito, poi 1/s
	lim.adessoFun = func() time.Time { return orologio }
	gestore := lim.Middleware(mux)

	prova := func(ip string) int {
		req := httptest.NewRequest("POST", "/accesso", nil)
		req.RemoteAddr = ip + ":40000"
		rec := httptest.NewRecorder()
		gestore.ServeHTTP(rec, req)
		return rec.Code
	}

	fmt.Print("attaccante, 8 tentativi immediati: ")
	for range 8 {
		fmt.Print(prova("203.0.113.7"), " ")
	}
	fmt.Println("\nutente legittimo, nello stesso istante:", prova("192.168.1.20"))
	orologio = orologio.Add(3 * time.Second)
	fmt.Print("attaccante, dopo 3 secondi:        ")
	for range 4 {
		fmt.Print(prova("203.0.113.7"), " ")
	}
	fmt.Println()
	n := 0
	for range 3600 { // 6 minuti di tentativi, uno ogni 100 ms
		orologio = orologio.Add(100 * time.Millisecond)
		if prova("203.0.113.7") == http.StatusOK {
			n++
		}
	}
	fmt.Printf("in 6 minuti a 10 tentativi al secondo: %d accettati su 3600\n", n)
}
```

```text
$ go run .
attaccante, 8 tentativi immediati: 200 200 200 200 200 429 429 429
utente legittimo, nello stesso istante: 200
attaccante, dopo 3 secondi:        200 200 200 429
in 6 minuti a 10 tentativi al secondo: 359 accettati su 3600
```

L'attaccante esaurisce subito i cinque gettoni, mentre l'utente legittimo, con un altro indirizzo, non ne risente; dopo tre secondi sono maturati tre nuovi gettoni. A regime passa un tentativo al secondo: contro una password di dieci caratteri casuali servirebbero miliardi di anni. Un limite per indirizzo non basta però contro le *botnet*, che distribuiscono i tentativi su migliaia di indirizzi: per questo si aggiungono limiti per account, blocchi progressivi, CAPTCHA e, soprattutto, l'autenticazione a più fattori (capitolo 28). Estensioni: eliminare periodicamente i secchi inattivi, per non far crescere la mappa all'infinito; condividere i contatori tra più istanze con Redis; aggiungere le intestazioni standard `RateLimit` che comunicano al client il limite e i gettoni rimasti.

## !Progetto del capitolo

!!! progetto "Progetto: la piattaforma dei prestiti della biblioteca scolastica"
    **Obiettivo.** Realizzare il lato server completo di un servizio di prestiti, con un'API documentata e un'interfaccia web, applicando la OWASP Top 10 come lista di controllo.

    **Requisiti funzionali.**

    1. API REST (in PHP con Laravel, in Node.js con Fastify, o in Python con FastAPI) per libri, copie, utenti, prestiti e prenotazioni, con paginazione a cursore, filtri e documentazione OpenAPI.
    2. Accesso con password memorizzate con Argon2id e, in alternativa, con un fornitore OpenID Connect di prova (per esempio Keycloak), con il flusso Authorization Code e PKCE.
    3. Tre ruoli (studente, docente, bibliotecario) con autorizzazione verificata a ogni richiesta e test automatici per ogni combinazione di ruolo e operazione.
    4. Notifiche di scadenza inviate da un processo separato tramite una coda di messaggi.
    5. Una pagina pubblica del catalogo generata sul server e messa in cache.

    **Requisiti di qualità.** Test automatici di almeno l'80% del codice; analisi statica (PHPStan, ESLint o Ruff) senza errori; esecuzione in container con un reverse proxy Nginx davanti e HTTPS anche in locale; segreti in variabili d'ambiente; registrazione strutturata in JSON degli eventi di sicurezza.

    **Collegamento con la sicurezza.** Una tabella che, per ciascuna delle dieci categorie della OWASP Top 10:2025, indichi i rischi presenti nel progetto, le contromisure adottate e il test che le verifica; una scansione con OWASP ZAP senza avvisi di livello alto.

    **Valutazione suggerita.** Funzionalità e API (30%), sicurezza e tabella OWASP (30%), test e qualità (25%), architettura e documentazione (15%).

## !Soluzioni degli esercizi di teoria

1. CDN e bilanciatore (distribuzione, TLS, protezione dagli attacchi volumetrici), reverse proxy (file statici, limiti, compressione, inoltro), server applicativo (routing, middleware, logica), database, cache e code (dati e lavoro asincrono). Il server applicativo non è progettato per resistere a connessioni lente, richieste enormi o malformate e attacchi di rete, che il reverse proxy filtra; inoltre esporlo aumenta la superficie d'attacco.
2. Ogni richiesta parte da uno stato vuoto e alla fine libera tutto; nulla è condiviso tra richieste se non tramite servizi esterni. Vantaggi: isolamento degli errori, nessuna perdita di memoria a lungo termine, scalabilità semplice. Costi: configurazione, connessioni e cache da ricostruire a ogni richiesta; Node.js mantiene invece in memoria lo stato del processo tra le richieste, più efficiente ma più delicato.
3. L'elaborazione del file occupa per lungo tempo l'unico thread che esegue JavaScript, e tutte le altre richieste attendono. Soluzioni: elaborare il file a flussi (*stream*), pezzo per pezzo, cedendo il controllo al ciclo di eventi; spostare il lavoro in un *worker thread* o, meglio, in un processo separato alimentato da una coda di messaggi, rispondendo subito con 202 Accepted.
4. `GET /utenti/7/prestiti` → 200; `POST /prestiti` → 201 con `Location`; `PATCH /prestiti/42` con la nuova scadenza → 200; `DELETE /prestiti/42` → 204; `GET /prestiti/9999` → 404.
5. Sicuro: non modifica lo stato del server. Idempotente: eseguirlo più volte equivale a eseguirlo una volta. Se la risposta a un `POST` di pagamento si perde, il client non sa se il pagamento è avvenuto, e ritentando rischia di pagare due volte; con una chiave di idempotenza il server riconosce la ripetizione e restituisce l'esito della prima esecuzione.
6. SHA-256 è progettato per essere veloce: una scheda grafica ne calcola miliardi al secondo, e le password umane, anche con il sale, cadono rapidamente a un attacco a dizionario. Argon2id è deliberatamente lento e richiede molta memoria per ogni tentativo, con parametri regolabili: la memoria richiesta rende inefficienti GPU e circuiti dedicati.
7. Sessioni: i dati stanno sul server, il cookie contiene solo un identificativo; la revoca è immediata cancellando la sessione; con più server serve un archivio condiviso (Redis, database). JWT: i dati sono nel token, firmato; la verifica non richiede archivi, quindi più server basta che condividano la chiave; la revoca prima della scadenza richiede un elenco di token revocati o scadenze brevi con token di rinnovo.
8. La firma non corrisponde più al contenuto, e il server deve rifiutare il token con 401. Se il server usasse l'algoritmo indicato nel token, un attaccante potrebbe indicare `none` (nessuna firma) o, con le chiavi asimmetriche, `HS256` firmando con la chiave pubblica, nota a tutti, che il server userebbe come segreto HMAC. L'algoritmo va fissato nella configurazione del server.
9. OAuth 2.0 delega l'autorizzazione: un'applicazione ottiene un token per accedere a risorse dell'utente presso un altro servizio. OpenID Connect aggiunge l'autenticazione: un ID token firmato che dice chi è l'utente, con informazioni standard sul profilo. PKCE impedisce che un codice di autorizzazione intercettato (per esempio da un'altra app sul telefono che registra lo stesso schema di URL) possa essere scambiato con i token: serve il `code_verifier`, noto solo all'applicazione che ha iniziato il flusso.
10. Il bilanciatore può inviare ogni richiesta a un'istanza diversa, e le istanze vengono aggiunte e rimosse di continuo; se una conservasse dati propri, l'utente li perderebbe alla richiesta successiva o allo spegnimento dell'istanza. Le sessioni vanno in Redis o nel database, i file caricati in un archivio a oggetti (come S3) o in un file system condiviso.
11. È l'accesso a un oggetto tramite un identificativo controllato dall'utente senza verificare il diritto di accesso. Esempio: `GET /api/fatture/1043` restituisce la fattura a qualsiasi utente autenticato; cambiando il numero si leggono quelle degli altri. Correzione: cercare la fattura filtrando anche per il proprietario (`WHERE id = ? AND cliente = utente_autenticato`) o verificare esplicitamente i permessi, e rispondere 404 se non è accessibile.
12. L'attaccante incolla un link a `http://169.254.169.254/latest/meta-data/iam/security-credentials/` (o un dominio che si risolve in quell'indirizzo, o un URL che reindirizza lì): il server scarica la pagina e mostra nell'anteprima le credenziali temporanee del ruolo cloud. Difese: consentire solo `http` e `https` verso porte standard, risolvere il nome e rifiutare indirizzi privati, di loopback e dei metadati, ripetendo il controllo a ogni reindirizzamento; usare IMDSv2; eseguire il servizio di anteprima in un ambiente isolato con privilegi cloud minimi e senza accesso alla rete interna.
13. Un sito malevolo fa inviare al browser della vittima una richiesta verso un sito in cui la vittima è autenticata (un modulo nascosto inviato automaticamente): il browser allega i cookie, e l'operazione viene eseguita a nome della vittima. Il libro degli ospiti usa un token CSRF segreto, legato alla sessione e richiesto in ogni invio, e il cookie di sessione con `SameSite=Lax`, che il browser non invia con le richieste `POST` provenienti da altri siti.
14. Il WAF riconosce schemi d'attacco noti, ma non conosce la logica dell'applicazione (non può sapere che la fattura 1043 non è dell'utente) e può essere aggirato con codifiche alternative; inoltre è un componente in più, a sua volta vulnerabile o mal configurabile. Nel caso Capital One del 2019 proprio il WAF, mal configurato, fu sfruttato per un SSRF verso il servizio dei metadati.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 28 ore: architettura e HTTP lato server (3 ore), PHP (6 ore), Node.js (5 ore), progettazione delle API (4 ore), autenticazione (5 ore), scalabilità e sicurezza (5 ore), più il laboratorio.
    - **Osservare le richieste**: lo strumento di rete del browser, `curl -v` e un proxy come Burp Suite o OWASP ZAP rendono visibili intestazioni, cookie e token; decodificare insieme un JWT su un sito come jwt.io chiarisce subito che non è cifrato.
    - **Attaccare per capire**: laboratori come OWASP Juice Shop, DVWA e la PortSwigger Web Security Academy permettono di sfruttare in modo legale IDOR, SSRF, iniezioni e CSRF, e poi di correggerli nel proprio codice.
    - **Errori comuni**: fidarsi della validazione del client; costruire query concatenando stringhe; restituire tracce degli errori in produzione; dimenticare il controllo del proprietario; mettere segreti nel repository; usare `GET` per operazioni che modificano dati.
    - **Verifica**: esercizi 1–7 e 10 per lo scritto; 8, 9 e 11–14 per l'orale; il progetto come valutazione del modulo, in gruppo.

## !Letture consigliate

- OWASP Top 10:2025 (top10.owasp.org), *Application Security Verification Standard* (ASVS) e le *Cheat Sheet Series*.
- M. Kleppmann, *Designing Data-Intensive Applications*, O'Reilly. Il riferimento sui sistemi che servono molti utenti.
- J. J. Geewax, *API Design Patterns*, Manning.
- J. Richer, A. Sanso, *OAuth 2 in Action*, Manning.
- D. Stuttard, M. Pinto, *The Web Application Hacker's Handbook*, 2ª edizione, Wiley.

