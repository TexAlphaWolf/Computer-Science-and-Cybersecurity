<p class="lead">Lo smartphone è il computer più personale che sia mai esistito: è sempre con noi, conosce la nostra posizione, le nostre conversazioni, le foto, i contatti, i dati sanitari e bancari, e attraverso le sue app paghiamo, votiamo, prenotiamo una visita, apriamo la porta di casa. Sviluppare app significa quindi lavorare con piattaforme diverse da quelle dei computer: schermi piccoli e tattili, batteria e connessione limitate, un ciclo di vita in cui il sistema può sospendere o chiudere l'app in qualsiasi momento, e un modello di sicurezza molto più rigido. Questo capitolo presenta Android e iOS, le loro architetture e i loro linguaggi, gli strumenti per lo sviluppo multipiattaforma, l'architettura di un'app moderna e, infine, la sicurezza delle app e dei dispositivi, oggi uno dei campi più attivi della ricerca e dell'attacco.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - descrivere l'architettura di Android e di iOS e i loro modelli di sicurezza basati su sandbox, permessi e firma del codice;
    - spiegare i componenti di un'app Android, il ciclo di vita delle attività e il meccanismo degli intent;
    - riconoscere le interfacce dichiarative di Jetpack Compose e SwiftUI;
    - confrontare sviluppo nativo, Flutter, React Native, Kotlin Multiplatform e Progressive Web App;
    - organizzare un'app secondo l'architettura MVVM con flusso di dati unidirezionale e funzionamento offline;
    - conoscere i rischi della OWASP Mobile Top 10 e le difese principali: archiviazione sicura, comunicazioni protette, componenti esportati, offuscamento;
    - analizzare il manifest di un'app e le sue autorizzazioni, e capire come lavorano gli strumenti di analisi delle app.

## Le piattaforme mobili

### Un mercato a due

Il telefono "intelligente" esisteva già negli anni Novanta e Duemila, con Palm, BlackBerry, Symbian e Windows Mobile, ma la svolta arrivò nel 2007 con l'**iPhone** di Apple, interamente tattile, e nel 2008 con l'**App Store**, che permise a chiunque di distribuire applicazioni. Nello stesso anno uscì il primo telefono con **Android**, il sistema operativo open source che Google aveva acquisito nel 2005 e reso disponibile a tutti i produttori. In pochi anni le altre piattaforme scomparvero, e il mercato è oggi diviso tra due sistemi: Android, presente su circa tre smartphone su quattro nel mondo, con centinaia di produttori, e **iOS**, prevalente negli Stati Uniti, in Giappone e in alcune fasce del mercato europeo.

I due ecosistemi hanno filosofie diverse. Apple controlla hardware, sistema operativo e distribuzione: tutte le app passano per la revisione dell'App Store (salvo le eccezioni introdotte nell'Unione Europea dal *Digital Markets Act* dal 2024), gli aggiornamenti arrivano a tutti i dispositivi supportati nello stesso giorno, e la frammentazione è minima. Android è aperto e variegato: i produttori personalizzano il sistema, le app si possono installare anche da negozi alternativi o direttamente da un file (*sideloading*), e convivono dispositivi con versioni diverse del sistema, alcune non più aggiornate. Per chi sviluppa questo significa provare l'app su molte configurazioni; per la sicurezza, che una parte dei dispositivi in uso non riceve più le correzioni.

### L'architettura di Android

Android è costruito a strati sopra il **kernel Linux** (capitolo 2), che gestisce processi, memoria, driver e rete.

- Il **livello di astrazione dell'hardware** (HAL) offre interfacce standard per fotocamera, sensori, audio, che ogni produttore implementa per il proprio hardware.
- L'**Android Runtime** (ART) esegue il codice delle app, scritto in Kotlin o Java e compilato nel formato DEX (*Dalvik Executable*), con una combinazione di compilazione anticipata all'installazione, compilazione JIT e profili d'uso che ottimizzano le parti più eseguite; le librerie native in C e C++ (grafica, multimedia, crittografia, SQLite) completano il quadro.
- Il **framework** Java espone ai programmi i servizi del sistema: gestore delle attività, dei pacchetti, delle notifiche, della posizione, dei permessi.
- Le **app**, di sistema e dell'utente, stanno in cima.

<figure>
<img src="fig/c22_android.svg" alt="">
<figcaption>Figura – L'architettura a strati di Android: le app usano le API del framework, eseguite dall'Android Runtime insieme alle librerie native; il livello HAL astrae l'hardware, e il kernel Linux isola ogni app in un processo con un utente distinto.</figcaption>
</figure>

Il cuore della sicurezza di Android è la **sandbox**: ogni app riceve al momento dell'installazione un proprio utente Linux (UID), gira in un processo separato e può leggere e scrivere solo la propria directory privata. Il sistema di controllo obbligatorio degli accessi **SELinux**, attivo in modalità di applicazione dal 2014, limita ulteriormente ciò che ogni processo può fare. Per accedere a risorse condivise (contatti, fotocamera, posizione, microfono) un'app deve dichiarare i **permessi** nel proprio manifest e, per quelli considerati pericolosi, ottenere il consenso esplicito dell'utente durante l'esecuzione, introdotto con Android 6.0 nel 2015 e da allora reso sempre più granulare (posizione approssimativa o precisa, accesso alle sole foto scelte, permessi revocati automaticamente per le app inutilizzate).

Ogni app è distribuita come pacchetto **APK** (un archivio ZIP con il codice DEX, le risorse, le librerie native e il file `AndroidManifest.xml`) o, sul Play Store, come **Android App Bundle**, da cui Google genera gli APK ottimizzati per ogni dispositivo. Ogni pacchetto è **firmato** dallo sviluppatore: un aggiornamento viene accettato solo se è firmato con la stessa chiave, così che nessuno possa sostituire un'app con una versione modificata.

### I componenti di un'app Android

Un'app Android non ha un unico punto d'ingresso come un `main`, ma è formata da **componenti** che il sistema può avviare separatamente, dichiarati nel manifest.

- Un'**Activity** è una schermata con cui l'utente interagisce. Le app moderne usano spesso una sola activity che contiene più schermate.
- Un **Service** svolge lavoro in background senza interfaccia, come la riproduzione di musica; i servizi in primo piano devono mostrare una notifica permanente.
- Un **BroadcastReceiver** riceve eventi di sistema o di altre app (batteria scarica, rete cambiata, avvio completato).
- Un **ContentProvider** espone dati strutturati ad altre app, come fanno i contatti e il calendario.

I componenti comunicano con gli **intent**, messaggi che descrivono un'azione da compiere: un intent *esplicito* indica il componente da avviare, uno *implicito* descrive l'azione ("apri questo indirizzo", "condividi questa foto") e il sistema sceglie l'app adatta tra quelle che hanno dichiarato di saperla gestire. Un componente con l'attributo `android:exported="true"` può essere avviato da altre app: è un punto di ingresso dall'esterno, e quindi una superficie d'attacco, come si vedrà nella sezione sulla sicurezza.

### Il ciclo di vita

Su un telefono l'utente passa continuamente da un'app all'altra, riceve chiamate, ruota lo schermo, e il sistema può terminare in qualsiasi momento un'app in background per liberare memoria. Un'activity attraversa quindi una sequenza di stati, segnalati da metodi chiamati dal sistema: `onCreate`, `onStart`, `onResume` quando diventa visibile e attiva, `onPause` e `onStop` quando passa in secondo piano, `onDestroy` quando viene distrutta. Anche la rotazione dello schermo, per impostazione predefinita, distrugge e ricrea l'activity.

<figure>
<img src="fig/c22_ciclo.svg" alt="">
<figcaption>Figura – Il ciclo di vita di un'activity Android: il sistema chiama i metodi di transizione quando l'app diventa visibile, va in secondo piano o viene distrutta; un'app in background può essere terminata senza preavviso, e al ritorno dell'utente deve ripristinare il proprio stato.</figcaption>
</figure>

La conseguenza pratica è che un'app non può tenere lo stato importante solo nelle variabili dell'interfaccia: i dati vanno conservati in oggetti che sopravvivono alla ricreazione dell'activity (il **ViewModel**), salvati su disco o nel meccanismo di salvataggio dello stato fornito dal sistema, e il lavoro lungo va affidato a componenti che il sistema garantisce di completare, come **WorkManager** per le operazioni in background differibili (sincronizzazioni, caricamenti), che rispetta le regole di risparmio energetico.

### iOS

**iOS** deriva da macOS e ne condivide il nucleo, **Darwin**, con il kernel ibrido XNU. Le app si scrivono in **Swift**, il linguaggio presentato da Apple nel 2014 per sostituire Objective-C: moderno, sicuro rispetto ai nulli con i tipi opzionali, con gestione della memoria a conteggio automatico dei riferimenti (ARC, capitolo 11) e concorrenza strutturata con `async`/`await` e gli *actor*. Lo sviluppo richiede un Mac con l'ambiente **Xcode**.

Il modello di sicurezza di iOS è tra i più restrittivi: ogni app gira in una sandbox, tutto il codice eseguito deve essere firmato da Apple o da uno sviluppatore registrato, la generazione di codice eseguibile a runtime è vietata alle app normali (con la sola eccezione del motore JavaScript del browser), l'avvio è verificato a partire da una chiave scritta nell'hardware, e il **Secure Enclave**, un coprocessore separato, custodisce le chiavi crittografiche e i dati biometrici di Face ID e Touch ID senza mai esporli al sistema principale. La **Keychain** permette alle app di conservare password e chiavi cifrate con chiavi protette dall'hardware. Android offre meccanismi equivalenti: l'avvio verificato, il **Keystore** con chiavi custodite in un ambiente d'esecuzione separato (TEE) o in un chip dedicato (StrongBox, Titan M sui Pixel).

### Interfacce dichiarative

Entrambe le piattaforme sono passate di recente dalle interfacce costruite con file di layout e codice imperativo alle **interfacce dichiarative**, nate nel web con React (capitolo 17): l'interfaccia è una funzione dello stato, e il framework la ridisegna automaticamente quando lo stato cambia. Su Android è **Jetpack Compose** (stabile dal 2021), con funzioni Kotlin annotate `@Composable`; su iOS è **SwiftUI** (2019).

```kotlin
@Composable
fun Contatore(modifier: Modifier = Modifier) {
    var conteggio by rememberSaveable { mutableIntStateOf(0) }   // sopravvive
    Column(modifier.padding(16.dp)) {                            // alla rotazione
        Text("Hai premuto $conteggio volte",
             style = MaterialTheme.typography.titleLarge)
        Button(onClick = { conteggio++ }) {
            Text("Premi")
        }
    }
}
```

```swift
struct ContatoreView: View {
    @State private var conteggio = 0

    var body: some View {
        VStack(spacing: 16) {
            Text("Hai premuto \(conteggio) volte")
                .font(.title2)
            Button("Premi") { conteggio += 1 }
                .buttonStyle(.borderedProminent)
        }
        .padding()
    }
}
```

La somiglianza tra i due frammenti non è casuale: le idee di fondo (componenti come funzioni, stato osservabile, ricomposizione automatica) sono le stesse, e un'interfaccia descritta così è più facile da leggere, da provare e da mantenere coerente con i dati.

## Lo sviluppo multipiattaforma

Sviluppare due app native, in Kotlin e in Swift, raddoppia i costi. Per questo esistono diverse strade per scrivere il codice una volta sola, con compromessi diversi.

| Approccio | Linguaggio | Interfaccia | Punti di forza | Limiti |
|---|---|---|---|---|
| nativo | Kotlin, Swift | componenti del sistema | prestazioni, accesso completo alle API, aspetto nativo | due basi di codice |
| Flutter (Google, 2018) | Dart | disegnata dal proprio motore grafico | un solo codice anche per web e desktop, interfacce identiche | aspetto non nativo, app più grandi |
| React Native (Meta, 2015) | JavaScript, TypeScript | componenti nativi pilotati da JavaScript | competenze web, ecosistema npm | ponte tra JavaScript e nativo, dipendenze |
| Kotlin Multiplatform | Kotlin | nativa o Compose Multiplatform | condivide la logica, interfaccia a scelta | ecosistema più giovane su iOS |
| .NET MAUI | C# | componenti nativi | competenze .NET (capitolo 16) | diffusione minore |
| Progressive Web App | HTML, CSS, JS | il browser | nessun negozio, aggiornamento immediato | accesso limitato all'hardware, soprattutto su iOS |

Una **Progressive Web App** (PWA) è un sito web (capitolo 17) che, grazie a un file *manifest* e a un **Service Worker**, si può installare sulla schermata principale, funziona senza connessione e può ricevere notifiche. Per molti servizi informativi, gestionali e scolastici è la scelta più economica, e il laboratorio del capitolo ne realizza una.

## L'architettura di un'app

### MVVM e flusso di dati unidirezionale

Le linee guida ufficiali di Android e la pratica diffusa su iOS raccomandano di separare un'app in **livelli** con responsabilità distinte, secondo il modello **MVVM** (*Model-View-ViewModel*).

- Il livello dell'**interfaccia** (*View*) mostra lo stato e inoltra le azioni dell'utente; non contiene logica.
- Il **ViewModel** contiene lo stato della schermata, sopravvive ai cambi di configurazione come la rotazione, riceve gli eventi dall'interfaccia e chiede i dati ai livelli inferiori.
- Il livello dei **dati** è organizzato in *repository*, che decidono da dove prendere i dati (database locale, rete, cache) e nascondono questa scelta al resto dell'app.

<figure>
<img src="fig/c22_mvvm.svg" alt="">
<figcaption>Figura – L'architettura MVVM con flusso di dati unidirezionale: l'interfaccia invia eventi al ViewModel, che aggiorna lo stato chiedendo i dati al repository; lo stato scende verso l'interfaccia, che si ridisegna. Il repository combina il database locale, fonte di verità, con la sincronizzazione dalla rete.</figcaption>
</figure>

Il principio che lega i livelli è il **flusso di dati unidirezionale**: lo stato scende dal ViewModel all'interfaccia, gli eventi salgono dall'interfaccia al ViewModel, e solo il ViewModel modifica lo stato. Lo stato di una schermata si rappresenta bene con una gerarchia sigillata (capitoli 11 e 15), che obbliga l'interfaccia a gestire ogni caso, compresi caricamento ed errore. Separare la logica dall'interfaccia ha un vantaggio decisivo: il ViewModel e il repository sono codice Kotlin o Swift normale, che si prova con test unitari veloci senza un dispositivo né un emulatore, come mostra il primo laboratorio.

### Dati, rete e funzionamento offline

Un telefono perde spesso la connessione, e un'app ben progettata deve restare utilizzabile: l'approccio **offline-first** usa il database locale come fonte di verità, mostra subito i dati salvati e sincronizza con il server in background, risolvendo i conflitti quando la connessione ritorna. Su Android il database locale è di norma **Room**, uno strato sopra SQLite (capitolo 19); su iOS **SwiftData** o Core Data. Le impostazioni semplici si salvano con DataStore o `UserDefaults`, che **non** sono adatti ai dati sensibili. Le chiamate di rete usano librerie come Retrofit e Ktor su Android e `URLSession` su iOS, con richieste asincrone (coroutine Kotlin e `async`/`await` di Swift) che non bloccano mai il thread dell'interfaccia: su Android un'operazione di rete sul thread principale solleva un'eccezione, e un'interfaccia bloccata per più di cinque secondi fa comparire al sistema la finestra "L'app non risponde".

Le **notifiche push** non sono inviate direttamente dal server dell'app al telefono, ma passano per i servizi delle piattaforme, Firebase Cloud Messaging per Android e Apple Push Notification service per iOS, che mantengono un'unica connessione per tutte le app e risparmiano batteria. Il contenuto delle notifiche passa quindi per i server di Google e di Apple, e un'app che tratta dati sensibili deve cifrarlo o limitarsi a segnalare che ci sono novità da scaricare.

### Test, distribuzione e aggiornamenti

Un'app si prova a più livelli: **test unitari** della logica, eseguiti sul computer; **test strumentati** dell'interfaccia (Espresso e i test di Compose su Android, XCUITest su iOS), eseguiti su emulatori o dispositivi; e, prima della pubblicazione, prove su dispositivi reali di modelli e versioni diverse, anche tramite i laboratori di dispositivi nel cloud. La distribuzione passa per il **Google Play** e l'**App Store**, con una revisione automatica e, per Apple, anche manuale, canali di prova per i tester (prove interne, TestFlight) e rilasci graduali a una percentuale crescente di utenti, per fermare un aggiornamento difettoso prima che raggiunga tutti. Dal 2024 l'Unione Europea, con il *Digital Markets Act*, obbliga Apple ad ammettere negozi alternativi su iOS, con nuove opportunità e nuovi rischi per la sicurezza.

## La sicurezza delle app mobili

### La OWASP Mobile Top 10

La OWASP mantiene per le app mobili una classifica analoga a quella del web (capitolo 18), aggiornata nel 2024, accompagnata da uno standard di verifica, il **MASVS** (*Mobile Application Security Verification Standard*), e da una guida ai test, il **MASTG**.

| Codice | Rischio | Esempi |
|---|---|---|
| M1 | uso improprio delle credenziali | chiavi API scritte nel codice, password salvate in chiaro |
| M2 | sicurezza della catena di fornitura insufficiente | SDK di terze parti malevoli o vulnerabili |
| M3 | autenticazione e autorizzazione insicure | controlli fatti solo nell'app e non sul server |
| M4 | validazione insufficiente di input e output | iniezioni in WebView, nei deep link, nei ContentProvider |
| M5 | comunicazioni insicure | HTTP in chiaro, certificati non verificati |
| M6 | controlli della privacy inadeguati | dati personali nei log, raccolti senza necessità |
| M7 | protezioni del binario insufficienti | app facile da decompilare e modificare |
| M8 | configurazione errata | componenti esportati per errore, `debuggable` attivo |
| M9 | archiviazione dei dati insicura | dati sensibili in file e preferenze non cifrati |
| M10 | crittografia insufficiente | algoritmi deboli, chiavi fisse nel codice |

Il primo principio, comune a tutte le categorie, è che **il dispositivo non è un ambiente fidato**. L'app gira su un telefono che può essere smarrito, rubato, sbloccato con il *root* o il *jailbreak*, o controllato da un malware; e chiunque può scaricare l'app, decompilarla e studiarla. Ogni controllo che conta (autorizzazioni, prezzi, limiti, validazione) va quindi ripetuto sul server, e nessun segreto condiviso tra tutti gli utenti va incluso nell'app: come mostrato per .NET (capitolo 16) e per l'assembly (capitolo 21), verrebbe estratto in pochi minuti.

### Archiviazione, comunicazioni e componenti

Le difese principali sono note e ben supportate dalle piattaforme.

- **Archiviazione**: i dati sensibili restano nella directory privata dell'app, cifrati con chiavi conservate nel **Keystore** di Android o nella **Keychain** di iOS, eventualmente legate all'autenticazione biometrica; mai sulla memoria esterna condivisa, nei log o negli screenshot automatici del selettore delle app. L'attributo `android:allowBackup` va valutato con attenzione, perché i backup possono portare i dati fuori dal dispositivo.
- **Comunicazioni**: solo HTTPS, imposto dalla piattaforma (App Transport Security su iOS, la *Network Security Configuration* su Android, che dalla versione 9 vieta il traffico in chiaro per impostazione predefinita); per le app più sensibili, come quelle bancarie, il **certificate pinning**, che accetta solo i certificati o le chiavi pubbliche attesi del proprio server, rendendo inutile un certificato falso installato sul dispositivo.
- **Componenti esportati**: ogni activity, servizio, ricevitore o provider con `exported="true"` è un'interfaccia verso tutte le altre app installate, che possono inviargli intent costruiti ad arte; va esportato solo ciò che serve, protetto con permessi, e i dati ricevuti vanno validati come qualsiasi input esterno.
- **WebView**: una WebView che abilita JavaScript e espone oggetti dell'app con `addJavascriptInterface` permette a una pagina caricata (magari da un indirizzo ricevuto con un *deep link*) di chiamare codice dell'app; si caricano solo contenuti propri e fidati.
- **Protezione del binario**: l'offuscamento con R8 o ProGuard, i controlli di integrità come Play Integrity e App Attest, il rilevamento del root e del debugger rendono più costosa l'analisi, ma come ogni misura sul client rallentano un attaccante determinato senza fermarlo.

### Analizzare un'app

Le stesse tecniche che servono agli attaccanti servono a chi verifica la sicurezza delle app e a chi analizza i malware. L'**analisi statica** parte dal pacchetto: `apktool` estrae le risorse e il manifest, **jadx** decompila il codice DEX in un Java molto leggibile, e **MobSF** (*Mobile Security Framework*) automatizza decine di controlli producendo un rapporto. L'**analisi dinamica** osserva l'app in esecuzione su un emulatore o un dispositivo di prova: un proxy come Burp Suite intercetta il traffico HTTPS installando un proprio certificato, e **Frida** inietta nel processo dell'app script JavaScript che intercettano e modificano le chiamate alle funzioni, permettendo per esempio di disattivare il certificate pinning o di leggere le chiavi in memoria. Il secondo laboratorio realizza un piccolo analizzatore statico del manifest.

<figure>
<img src="fig/c22_analisi.svg" alt="">
<figcaption>Figura – Gli strumenti dell'analisi di un'app Android: dal pacchetto APK si estraggono manifest e risorse e si decompila il codice (analisi statica); l'app in esecuzione si osserva attraverso il proxy per il traffico e con la strumentazione dinamica di Frida.</figcaption>
</figure>

### Le minacce ai dispositivi

Oltre alle vulnerabilità delle singole app, i telefoni sono il bersaglio di minacce specifiche. I **trojan bancari** per Android si diffondono soprattutto con app installate fuori dagli store ufficiali, spesso tramite link inviati per SMS o messaggistica, e abusano dei **servizi di accessibilità**, pensati per le persone con disabilità, per leggere lo schermo, sovrapporre false schermate di accesso alle app bancarie e intercettare i codici di conferma. Lo **stalkerware**, installato da qualcuno con accesso fisico al telefono, sorveglia di nascosto messaggi e posizione di una persona. Lo **smishing** (phishing via SMS) e le false app nei negozi ufficiali completano il quadro. All'estremo opposto ci sono gli spyware commerciali usati contro giornalisti, attivisti e politici: nel 2021 il Citizen Lab dell'Università di Toronto documentò **FORCEDENTRY**, una catena di exploit *zero-click* contro iMessage usata dallo spyware Pegasus, che compromette un iPhone senza alcuna azione della vittima. Apple ha risposto con la *Lockdown Mode*, che riduce drasticamente la superficie d'attacco per le persone a rischio.

Le difese per gli utenti sono semplici e vanno insegnate: installare app solo dagli store ufficiali, controllare i permessi richiesti, aggiornare sistema e app, diffidare dei link ricevuti per SMS, non concedere i servizi di accessibilità ad app che non ne hanno bisogno evidente. Nelle organizzazioni, i sistemi di **gestione dei dispositivi mobili** (MDM) applicano politiche di sicurezza, separano i dati di lavoro da quelli personali (profilo di lavoro di Android, *User Enrollment* di iOS) e permettono di cancellare a distanza un dispositivo smarrito.

## !Riepilogo

- Il mercato è diviso tra Android, aperto e frammentato, e iOS, controllato da Apple; il *Digital Markets Act* ha aperto iOS ai negozi alternativi nell'Unione Europea.
- Android è costruito sul kernel Linux, con HAL, Android Runtime e framework; ogni app ha un proprio utente in una sandbox, permessi dichiarati e concessi a runtime, pacchetti firmati.
- Un'app Android è fatta di activity, servizi, ricevitori e provider che comunicano con gli intent; i componenti esportati sono interfacce verso le altre app.
- Il ciclo di vita impone di conservare lo stato fuori dall'interfaccia, nel ViewModel e su disco, e di affidare il lavoro in background a WorkManager.
- iOS, scritto in Swift, ha un modello di sicurezza molto restrittivo con firma obbligatoria, Secure Enclave e Keychain; Android offre Keystore e avvio verificato.
- Jetpack Compose e SwiftUI descrivono l'interfaccia in modo dichiarativo; Flutter, React Native, Kotlin Multiplatform, .NET MAUI e le PWA permettono di condividere codice tra piattaforme.
- MVVM con flusso di dati unidirezionale, stato sigillato, repository e database locale come fonte di verità rendono l'app testabile e utilizzabile senza rete.
- La OWASP Mobile Top 10 e il MASVS guidano la sicurezza: il dispositivo non è fidato, i controlli vanno sul server, i segreti condivisi non vanno nell'app; Keystore e Keychain, HTTPS con pinning, componenti non esportati e WebView prudenti sono le difese principali. jadx, MobSF e Frida servono all'analisi.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Confronta Android e iOS su apertura, distribuzione delle app, aggiornamenti e frammentazione. Quali conseguenze hanno queste differenze per la sicurezza?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>2.</b> Come realizza Android l'isolamento tra le app? Che ruolo hanno gli UID Linux, SELinux e la firma dei pacchetti?</p>
<p class="esercizio"><span class="liv">◆</span> <b>3.</b> Descrivi i quattro tipi di componenti di un'app Android e fai un esempio d'uso per ciascuno.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Un utente compila un lungo modulo in un'app, ruota il telefono e trova il modulo vuoto. Perché? Come si progetta correttamente la schermata?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Che differenza c'è tra un intent esplicito e uno implicito? Perché un intent implicito con dati sensibili può essere un rischio?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Che cosa significa che Jetpack Compose e SwiftUI sono dichiarativi? Quali vantaggi offrono rispetto alle interfacce imperative?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Una scuola vuole un'app per orari, compiti e comunicazioni, con un budget limitato e nessuno sviluppatore iOS. Confronta tre soluzioni e motiva una scelta.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Spiega il flusso di dati unidirezionale nell'architettura MVVM. Perché il ViewModel non deve contenere riferimenti alle viste?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Che cosa significa <em>offline-first</em>? Quali problemi pone la sincronizzazione quando la stessa informazione viene modificata offline su due dispositivi?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Un'app di sconti verifica nel codice dell'app se un buono è valido prima di applicarlo all'ordine. Quale categoria della OWASP Mobile Top 10 riguarda? Come si corregge?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Dove deve salvare un'app un token di accesso? Perché non nelle preferenze normali o sulla memoria esterna?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>12.</b> Che cos'è il certificate pinning? Da quale attacco protegge, e perché uno strumento come Frida può comunque aggirarlo su un dispositivo controllato dall'analista?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Perché un ContentProvider esportato senza permessi è pericoloso? E un'activity raggiungibile con un deep link che apre in una WebView l'indirizzo ricevuto come parametro?</p>
<p class="esercizio"><span class="liv">◆</span> <b>14.</b> In che modo i trojan bancari per Android abusano dei servizi di accessibilità? Quali consigli daresti a un utente per proteggersi?</p>

## !Laboratorio di programmazione

### La logica di un'app, provata senza dispositivo

<p class="esercizio"><span class="lang">Kotlin</span><span class="liv">◆◆</span> Scrivi in Kotlin puro la logica di una schermata "compiti" secondo l'architettura MVVM: uno stato sigillato con caricamento, dati ed errore, un ViewModel, un repository <em>offline-first</em> con un database locale e una sorgente di rete che può fallire, e i test del comportamento con e senza connessione.</p>

Il codice non dipende da Android: il ViewModel espone lo stato in una proprietà (in un'app reale sarebbe uno `StateFlow` osservato dall'interfaccia Compose), e la rete è un'interfaccia, così che i test possano sostituirla con una versione finta che si accende e si spegne a comando. È la tecnica che rende possibile provare in pochi millisecondi la logica di un'app, che sull'emulatore richiederebbe minuti.

```kotlin
// Compiti.kt - la logica di una schermata "compiti", separata dall'interfaccia:
// stato sigillato, ViewModel, repository offline-first e test senza dispositivo

data class Compito(
    val id: Int, val materia: String, val testo: String, val fatto: Boolean,
)

fun Compito.inverti(id: Int) = if (this.id == id) copy(fatto = !fatto) else this

// lo stato della schermata: l'interfaccia deve gestire tutti e tre i casi
sealed interface StatoCompiti {
    data object Caricamento : StatoCompiti
    data class Pronto(val compiti: List<Compito>, val daRete: Boolean) : StatoCompiti
    data class Errore(val messaggio: String) : StatoCompiti
}

// la rete può fallire: il risultato è un valore, non un'eccezione
interface SorgenteRemota { fun scarica(): Result<List<Compito>> }

class DatabaseLocale {                         // in un'app reale: Room o SwiftData
    private var salvati: List<Compito> = emptyList()
    fun leggi() = salvati
    fun salva(c: List<Compito>) { salvati = c }
}

class RepositoryCompiti(
    private val rete: SorgenteRemota,
    private val db: DatabaseLocale,
) {
    // offline-first: si prova la rete, si aggiorna il database, e se la rete
    // manca si usano i dati salvati
    fun aggiorna(): Pair<List<Compito>, Boolean>? {
        rete.scarica().onSuccess { db.salva(it); return it to true }
        return db.leggi().takeIf { it.isNotEmpty() }?.let { it to false }
    }
    fun segna(id: Int) = db.salva(db.leggi().map { it.inverti(id) })
}

class CompitiViewModel(private val repo: RepositoryCompiti) {
    var stato: StatoCompiti = StatoCompiti.Caricamento   // in Android: StateFlow
        private set

    fun carica() {
        stato = StatoCompiti.Caricamento
        stato = repo.aggiorna()
            ?.let { (lista, daRete) ->
                StatoCompiti.Pronto(lista.sortedBy { it.fatto }, daRete)
            }
            ?: StatoCompiti.Errore("Nessuna connessione e nessun dato salvato")
    }

    fun segnaFatto(id: Int) {                      // evento dall'interfaccia
        repo.segna(id)
        (stato as? StatoCompiti.Pronto)?.let { p ->
            val aggiornati = p.compiti.map { it.inverti(id) }
            stato = p.copy(compiti = aggiornati.sortedBy { it.fatto })
        }
    }
}

// interfaccia "testuale": in Compose sarebbe un when dentro una funzione @Composable
fun disegna(s: StatoCompiti) = when (s) {
    StatoCompiti.Caricamento -> "caricamento…"
    is StatoCompiti.Errore -> "errore: ${s.messaggio}"
    is StatoCompiti.Pronto -> (if (s.daRete) "" else "[offline] ") +
        s.compiti.joinToString(" | ") { (if (it.fatto) "✓ " else "○ ") + it.materia }
}

// ---- test: una rete finta, controllabile, al posto di quella vera
class ReteFinta(var disponibile: Boolean) : SorgenteRemota {
    override fun scarica() = if (disponibile) Result.success(listOf(
        Compito(1, "Reti", "es. 3-7 p. 210", false),
        Compito(2, "Sistemi", "relazione", true),
        Compito(3, "Informatica", "progetto", false)))
    else Result.failure(Exception("timeout"))
}

fun verifica(condizione: Boolean, descrizione: String) {
    check(condizione) { "FALLITO: $descrizione" }
    println("ok  $descrizione")
}

fun main() {
    val rete = ReteFinta(disponibile = false)
    val vm = CompitiViewModel(RepositoryCompiti(rete, DatabaseLocale()))

    vm.carica()
    println(disegna(vm.stato))
    verifica(vm.stato is StatoCompiti.Errore, "senza rete né dati: stato di errore")

    rete.disponibile = true
    vm.carica()
    println(disegna(vm.stato))
    verifica((vm.stato as StatoCompiti.Pronto).daRete, "con la rete: dati aggiornati")

    vm.segnaFatto(1)
    rete.disponibile = false
    vm.carica()
    println(disegna(vm.stato))
    val p = vm.stato as StatoCompiti.Pronto
    verifica(!p.daRete && p.compiti.first { it.id == 1 }.fatto,
             "offline: dati salvati, con la modifica dell'utente")
    verifica(p.compiti.last().fatto, "i compiti fatti vanno in fondo")
}
```

```text
$ kotlinc Compiti.kt -include-runtime -d compiti.jar && java -jar compiti.jar
errore: Nessuna connessione e nessun dato salvato
ok  senza rete né dati: stato di errore
○ Reti | ○ Informatica | ✓ Sistemi
ok  con la rete: dati aggiornati
[offline] ○ Informatica | ✓ Reti | ✓ Sistemi
ok  offline: dati salvati, con la modifica dell'utente
ok  i compiti fatti vanno in fondo
```

Il terzo caso è il più interessante: senza rete, l'app mostra i dati salvati e conserva la modifica fatta dall'utente, segnalando all'interfaccia che i dati vengono dal database locale. In un'app reale la modifica verrebbe anche messa in coda per essere inviata al server al ritorno della connessione, con WorkManager. Estensioni: trasformare `stato` in uno `StateFlow` e `aggiorna` in una funzione `suspend` con kotlinx.coroutines; aggiungere la coda delle modifiche da sincronizzare e una regola per i conflitti; portare il codice in un progetto Android Studio con un'interfaccia Compose che faccia `when` sullo stato.

### Analisi statica del manifest

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Scrivi un analizzatore del file <code>AndroidManifest.xml</code>, nella forma testuale prodotta da <code>apktool</code>, che segnali le configurazioni pericolose: app di debug, backup, traffico in chiaro, componenti esportati senza permesso e permessi sensibili.</p>

Il manifest di prova descrive un'ipotetica app del registro scolastico con diversi errori di configurazione tipici. L'analizzatore tiene conto di una regola che ha causato molte vulnerabilità: fino ad Android 11 un componente con un `intent-filter` era esportato anche senza dichiararlo, e da Android 12 l'attributo `exported` è obbligatorio.

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="it.scuola.registro">

    <uses-sdk android:minSdkVersion="23" android:targetSdkVersion="34" />

    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.CAMERA" />
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.READ_CONTACTS" />
    <uses-permission android:name="android.permission.READ_SMS" />

    <application
        android:label="Registro"
        android:allowBackup="true"
        android:debuggable="true"
        android:usesCleartextTraffic="true">

        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <activity android:name=".VotiActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.VIEW" />
                <category android:name="android.intent.category.BROWSABLE" />
                <data android:scheme="registro" android:host="voti" />
            </intent-filter>
        </activity>

        <provider android:name=".DatiProvider"
            android:authorities="it.scuola.registro.dati"
            android:exported="true" />

        <service android:name=".SincronizzaService" android:exported="false" />

        <receiver android:name=".AvvioReceiver" android:exported="true"
            android:permission="android.permission.RECEIVE_BOOT_COMPLETED" />
    </application>
</manifest>
```

```python
"""Analisi statica di un AndroidManifest.xml (in testo, come lo estrae apktool)."""
import sys
import xml.etree.ElementTree as ET

A = "{http://schemas.android.com/apk/res/android}"      # spazio dei nomi android:
PERICOLOSI = {                                          # permessi "dangerous"
    "CAMERA": "fotocamera", "RECORD_AUDIO": "microfono",
    "ACCESS_FINE_LOCATION": "posizione precisa", "READ_CONTACTS": "contatti",
    "READ_SMS": "SMS", "RECEIVE_SMS": "SMS in arrivo", "READ_CALL_LOG": "chiamate",
    "READ_EXTERNAL_STORAGE": "file condivisi", "BODY_SENSORS": "sensori corporei",
}


def attr(el, nome, predefinito=None):
    return el.get(A + nome, predefinito)


def analizza(percorso: str) -> list[tuple[str, str]]:
    radice = ET.parse(percorso).getroot()
    app = radice.find("application")
    sdk = radice.find("uses-sdk")
    target = int(attr(sdk, "targetSdkVersion", "1")) if sdk is not None else 1
    esiti = []

    def segnala(gravita, testo):
        esiti.append((gravita, testo))

    if attr(app, "debuggable") == "true":
        segnala("ALTA", "debuggable=true: si può collegare un debugger all'app")
    if attr(app, "allowBackup", "true") == "true":
        segnala("MEDIA", "allowBackup attivo: i dati privati finiscono nei backup")
    if attr(app, "usesCleartextTraffic") == "true":
        segnala("ALTA", "traffico HTTP in chiaro ammesso (M5, comunicazioni)")

    for p in radice.findall("uses-permission"):
        nome = attr(p, "name", "").rsplit(".", 1)[-1]
        if nome in PERICOLOSI:
            segnala("INFO", f"permesso pericoloso {nome}: {PERICOLOSI[nome]}")

    for tipo in ("activity", "service", "receiver", "provider"):
        for c in app.findall(tipo):
            nome = attr(c, "name")
            filtri = c.findall("intent-filter")
            # prima di Android 12 un componente con intent-filter era esportato
            # anche senza dichiararlo
            implicito = "true" if filtri and target < 31 else "false"
            esportato = attr(c, "exported", implicito)
            if esportato != "true" or attr(c, "permission"):
                continue
            azioni = {attr(a, "name") for f in filtri for a in f.findall("action")}
            if "android.intent.action.MAIN" in azioni:
                continue                                   # l'icona di avvio
            gravita = "ALTA" if tipo == "provider" else "MEDIA"
            dettagli = ""
            schemi = [attr(d, "scheme") for f in filtri for d in f.findall("data")]
            if schemi:
                dettagli = f" (deep link {', '.join(s + '://' for s in schemi if s)})"
            segnala(gravita, f"{tipo} {nome} esportato senza permesso{dettagli}")
    return esiti


if __name__ == "__main__":
    ordine = {"ALTA": 0, "MEDIA": 1, "INFO": 2}
    esiti = sorted(analizza(sys.argv[1]), key=lambda e: ordine[e[0]])
    for gravita, testo in esiti:
        print(f"[{gravita:<5}] {testo}")
    alte = sum(g == "ALTA" for g, _ in esiti)
    print(f"{len(esiti)} osservazioni, {alte} di gravità alta")
```

```text
$ python3 analizza_manifest.py AndroidManifest.xml
[ALTA ] debuggable=true: si può collegare un debugger all'app
[ALTA ] traffico HTTP in chiaro ammesso (M5, comunicazioni)
[ALTA ] provider .DatiProvider esportato senza permesso
[MEDIA] allowBackup attivo: i dati privati finiscono nei backup
[MEDIA] activity .VotiActivity esportato senza permesso (deep link registro://)
[INFO ] permesso pericoloso CAMERA: fotocamera
[INFO ] permesso pericoloso ACCESS_FINE_LOCATION: posizione precisa
[INFO ] permesso pericoloso READ_CONTACTS: contatti
[INFO ] permesso pericoloso READ_SMS: SMS
9 osservazioni, 3 di gravità alta
```

Ognuna delle osservazioni di gravità alta è sfruttabile: un'app `debuggable` permette di collegare un debugger e leggere o modificare la memoria anche su un telefono non rootato; il traffico in chiaro si intercetta su qualsiasi rete Wi-Fi pubblica; un ContentProvider esportato permette a qualsiasi app installata di interrogarne i dati, per esempio con `content://it.scuola.registro.dati/voti`. Il permesso di leggere gli SMS, per un registro scolastico, non ha una giustificazione evidente, e Google Play lo concede solo a poche categorie di app. Strumenti come MobSF e il controllo `lint` di Android Studio eseguono questi e molti altri controlli. Estensioni: estrarre il manifest da un APK reale con `apktool d` (scegliendo un'app open source da F-Droid); aggiungere il controllo della *Network Security Configuration* e dei `deep link` con `autoVerify`; produrre un rapporto in HTML.

### Una Progressive Web App che funziona senza rete

<p class="esercizio"><span class="lang">HTML</span><span class="lang">JS</span><span class="lang">Python</span><span class="liv">◆◆</span> Realizza una piccola PWA con l'orario della classe, installabile e utilizzabile senza connessione, e verifica con Playwright che continui a funzionare quando la rete e il server non sono più disponibili.</p>

Una PWA richiede tre elementi: un **manifest** che descrive nome, icone e modalità di visualizzazione per l'installazione; un **Service Worker**, uno script che il browser esegue in background e che intercetta tutte le richieste della pagina; e il protocollo HTTPS (o `localhost` durante lo sviluppo).

```html
<!doctype html>
<html lang="it">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Orario 5A</title>
  <link rel="manifest" href="manifest.webmanifest">
  <meta name="theme-color" content="#1f4e79">
  <script type="module" src="app.js"></script>
</head>
<body>
  <h1>Orario della 5A</h1>
  <p id="stato" role="status"></p>
  <ul id="lezioni"></ul>
</body>
</html>
```

```json
{
  "name": "Orario della 5A",
  "short_name": "Orario",
  "start_url": "./",
  "display": "standalone",
  "background_color": "#ffffff",
  "theme_color": "#1f4e79",
  "icons": [{ "src": "icona-192.png", "sizes": "192x192", "type": "image/png" }]
}
```

```javascript
// app.js - mostra l'orario e registra il Service Worker
const stato = document.querySelector("#stato");

async function mostraOrario() {
  const risposta = await fetch("orario.json");     // può arrivare dalla cache
  const lezioni = await risposta.json();
  document.querySelector("#lezioni").replaceChildren(...lezioni.map((l) => {
    const li = document.createElement("li");
    li.textContent = `${l.ora} – ${l.materia}`;
    return li;
  }));
}

function aggiornaStato() {
  stato.textContent = navigator.onLine ? "online" : "offline: dati salvati";
}

if ("serviceWorker" in navigator)
  navigator.serviceWorker.register("sw.js");
addEventListener("online", aggiornaStato);
addEventListener("offline", aggiornaStato);
aggiornaStato();
mostraOrario().catch(() => { stato.textContent = "orario non disponibile"; });
```

Il Service Worker, all'installazione, mette in cache tutti i file dell'app; a ogni richiesta prova prima la rete, aggiornando la cache con la risposta, e se la rete non risponde restituisce la copia salvata. È la strategia *network first*, adatta a dati che cambiano come un orario; per i file che non cambiano si usa di solito la strategia opposta, *cache first*, più veloce.

```javascript
// sw.js - Service Worker: mette in cache l'app e risponde anche senza rete
const CACHE = "orario-v1";
const FILE = ["./", "index.html", "app.js", "orario.json",
              "manifest.webmanifest", "icona-192.png"];

self.addEventListener("install", (e) => {
  e.waitUntil(caches.open(CACHE).then((c) => c.addAll(FILE)));
  self.skipWaiting();                              // attivo subito
});

self.addEventListener("activate", (e) => {         // elimina le cache vecchie
  e.waitUntil(caches.keys().then((chiavi) =>
    Promise.all(chiavi.filter((k) => k !== CACHE).map((k) => caches.delete(k)))));
  self.clients.claim();
});

// strategia "prima la rete, poi la cache": dati aggiornati quando c'è rete,
// copia salvata quando manca
self.addEventListener("fetch", (e) => {
  if (e.request.method !== "GET") return;
  e.respondWith(
    fetch(e.request)
      .then((risposta) => {
        const copia = risposta.clone();
        caches.open(CACHE).then((c) => c.put(e.request, copia));
        return risposta;
      })
      .catch(() => caches.match(e.request)));
});
```

```python
"""Verifica con Playwright che la PWA funzioni anche senza rete."""
import functools
import http.server
import threading

from playwright.sync_api import sync_playwright

class Silenzioso(http.server.SimpleHTTPRequestHandler):
    def log_message(self, *args):                      # niente righe di registro
        pass


gestore = functools.partial(Silenzioso, directory="pwa")
server = http.server.ThreadingHTTPServer(("127.0.0.1", 8770), gestore)
threading.Thread(target=server.serve_forever, daemon=True).start()

with sync_playwright() as p:
    browser = p.chromium.launch()
    contesto = browser.new_context()
    pagina = contesto.new_page()
    pagina.goto("http://127.0.0.1:8770/")
    pagina.evaluate("navigator.serviceWorker.ready.then(() => true)")
    pagina.reload()                                    # ora controllata dal SW
    pagina.wait_for_selector("#lezioni li")
    print("online :", pagina.text_content("#stato"), "|",
          pagina.locator("#lezioni li").count(), "lezioni")
    contesto.set_offline(True)                         # niente rete
    server.shutdown()                                  # e niente server
    pagina.reload()
    pagina.wait_for_selector("#lezioni li")
    print("offline:", pagina.text_content("#stato"), "|",
          pagina.locator("#lezioni li").count(), "lezioni,",
          "prima:", pagina.text_content("#lezioni li"))
    browser.close()
```

```text
$ python3 prova_pwa.py
online : online | 3 lezioni
offline: offline: dati salvati | 3 lezioni, prima: 8:00 – Sistemi e reti
```

Dopo aver spento sia la connessione del browser sia il server, la pagina si ricarica dalla cache del Service Worker e mostra l'orario completo. Da un telefono Android, aprendo la pagina in Chrome, il menu propone "Installa app", e l'orario compare tra le app con la propria icona. Estensioni: aggiungere le notifiche push per le variazioni d'orario; misurare la PWA con Lighthouse; pubblicarla con HTTPS su un servizio gratuito di pagine statiche e installarla su un telefono vero.

## !Progetto del capitolo

!!! progetto "Progetto: l'app del registro di classe"
    **Obiettivo.** Realizzare un'app per Android in Kotlin con Jetpack Compose (o, in alternativa, una PWA o un'app Flutter) che mostri a uno studente orario, compiti, voti e comunicazioni, usando l'API del progetto del capitolo 18, e verificarne la sicurezza con gli strumenti del capitolo.

    **Requisiti funzionali.**

    1. Accesso con il flusso OAuth 2.0 Authorization Code con PKCE (capitolo 18) e token conservati nel Keystore tramite le librerie di sicurezza di Jetpack.
    2. Schermate per orario, compiti (con la possibilità di segnarli come fatti), voti con la media per materia, e comunicazioni.
    3. Architettura MVVM con stato sigillato, repository e database Room come fonte di verità; funzionamento completo offline con sincronizzazione in background tramite WorkManager.
    4. Notifiche per i nuovi compiti e le comunicazioni.
    5. Interfaccia accessibile (descrizioni per TalkBack, testo ridimensionabile, contrasto) e tema chiaro e scuro.

    **Requisiti di qualità.** Test unitari dei ViewModel e dei repository; almeno tre test dell'interfaccia; nessun avviso di `lint`; offuscamento con R8 attivo nella versione di rilascio.

    **Collegamento con la sicurezza.** Un'analisi dell'APK di rilascio con MobSF e con l'analizzatore del laboratorio, con la correzione di tutti i problemi di gravità alta; una prova con Burp Suite che il traffico non sia leggibile senza installare un certificato sul dispositivo; una relazione sul modello delle minacce (telefono smarrito, app malevola sullo stesso telefono, rete Wi-Fi ostile, server compromesso).

    **Valutazione suggerita.** Funzionalità e interfaccia (30%), architettura e test (25%), sicurezza (30%), relazione (15%).

## !Soluzioni degli esercizi di teoria

1. Android è aperto, con molti produttori, installazione anche da fonti esterne e aggiornamenti che dipendono dal produttore: molti dispositivi restano vulnerabili, e il sideloading è il principale canale del malware. iOS è controllato da Apple, con distribuzione tramite l'App Store (con eccezioni nell'UE), aggiornamenti simultanei e poca frammentazione: meno malware diffuso, ma una piattaforma omogenea è un bersaglio di valore per gli exploit mirati.
2. Ogni app ha un proprio UID Linux e una directory privata, quindi il kernel impedisce l'accesso ai file delle altre app; SELinux limita ulteriormente le operazioni di ogni processo, anche se compromesso; la firma garantisce che un aggiornamento provenga dallo stesso sviluppatore, impedendo di sostituire un'app con una versione modificata che erediterebbe i suoi dati.
3. Activity: una schermata, come l'elenco dei compiti. Service: lavoro senza interfaccia, come la riproduzione di un podcast. BroadcastReceiver: reazione a eventi, come il riavvio del telefono per riprogrammare le notifiche. ContentProvider: esposizione di dati ad altre app, come la rubrica dei contatti.
4. La rotazione distrugge e ricrea l'activity, e i dati tenuti solo nelle variabili della vista vanno persi. Lo stato del modulo va conservato nel ViewModel, che sopravvive ai cambi di configurazione, o con `rememberSaveable` in Compose; i dati importanti vanno salvati anche su disco, perché il sistema può terminare l'app in background.
5. L'esplicito indica il componente da avviare; l'implicito descrive un'azione e il sistema sceglie un'app in grado di gestirla. Un intent implicito con dati sensibili può essere ricevuto da un'app malevola che ha dichiarato di gestire quella stessa azione.
6. L'interfaccia è descritta come funzione dello stato: si dichiara che cosa mostrare per un certo stato, e il framework aggiorna la schermata quando lo stato cambia. Si evitano gli errori di sincronizzazione tra dati e viste tipici del codice imperativo, il codice è più breve, si compone in funzioni riutilizzabili e si prova più facilmente.
7. Una PWA: costo minimo, un solo codice, nessun negozio, funziona su ogni telefono, ma con accesso limitato alle funzioni del dispositivo e notifiche meno affidabili su iOS. Flutter o Kotlin Multiplatform con Compose: un solo codice per Android e iOS con interfacce ricche, ma servono un Mac per pubblicare su iOS e competenze specifiche. Due app native: la qualità migliore, al doppio del costo. Per orari, compiti e comunicazioni la PWA è di solito la scelta più ragionevole.
8. Lo stato scende dal ViewModel alla vista, gli eventi salgono dalla vista al ViewModel, e solo il ViewModel modifica lo stato. Il ViewModel sopravvive alla vista (per esempio alla rotazione): se ne tenesse un riferimento, la vista distrutta non potrebbe essere liberata (perdita di memoria) e il ViewModel lavorerebbe su un oggetto non più valido; inoltre non si potrebbe provare senza interfaccia.
9. Il database locale è la fonte di verità: l'app legge e scrive sempre lì, e la sincronizzazione con il server avviene in background quando possibile. Se la stessa informazione viene modificata su due dispositivi offline, al ritorno della rete c'è un conflitto da risolvere con una regola (l'ultima modifica vince, fusione dei campi, scelta chiesta all'utente) o con strutture dati progettate per fondersi automaticamente (CRDT).
10. M3, autenticazione e autorizzazione insicure (e in parte M7): il controllo nel client si aggira modificando l'app o le richieste. La validità del buono va verificata sul server al momento dell'ordine, insieme al fatto che non sia già stato usato.
11. Nella Keychain su iOS, o cifrato con una chiave del Keystore su Android (per esempio con le librerie di sicurezza di Jetpack). Le preferenze normali sono file in chiaro, leggibili su un dispositivo rootato e possibili nei backup; la memoria esterna condivisa è accessibile ad altre app.
12. L'app accetta solo il certificato o la chiave pubblica del proprio server, e non qualsiasi certificato firmato da un'autorità riconosciuta dal sistema. Protegge dall'intercettazione con un certificato falso, per esempio installato da un MDM malevolo o emesso da un'autorità compromessa. Frida modifica l'app in esecuzione, sostituendo la funzione che verifica il certificato con una che accetta tutto: sul dispositivo dell'analista l'app non può difendersi, e il pinning protegge gli utenti, non i segreti dell'app.
13. Qualsiasi app installata, anche senza permessi, può leggere e talvolta modificare i dati esposti dal provider, compresi dati personali. La WebView aperta da un deep link permette a chiunque possa far cliccare un link alla vittima di caricare nell'app una pagina arbitraria, che può imitare la schermata di accesso o, se la WebView espone interfacce JavaScript, chiamare codice dell'app.
14. Ottenuto il permesso di accessibilità, il malware legge tutto ciò che compare sullo schermo, compresi codici e saldi, simula tocchi per concedersi altri permessi o autorizzare operazioni, e sovrappone false schermate di accesso alle app bancarie. Consigli: installare solo dagli store ufficiali, non seguire link ricevuti per SMS, non concedere l'accessibilità ad app che non ne hanno un motivo evidente, mantenere aggiornato il sistema e attivare Play Protect. Se un'app chiede l'accessibilità subito dopo l'installazione, insistendo con finestre ripetute, è quasi certamente malevola: va disinstallata, avviando se necessario il telefono in modalità provvisoria, e la banca va avvisata subito.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 24 ore: piattaforme e architetture (4 ore), componenti e ciclo di vita (4 ore), interfacce dichiarative (5 ore), architettura e dati (4 ore), multipiattaforma e PWA (3 ore), sicurezza (4 ore), più il laboratorio.
    - **Partire dal telefono degli studenti**: esaminare insieme i permessi delle app installate (Impostazioni, Privacy, Gestione autorizzazioni) e la Privacy Dashboard è un ottimo avvio, e fa emergere domande concrete sui dati raccolti.
    - **Android Studio con l'emulatore** richiede computer di laboratorio adeguati (almeno 16 GB di memoria); in alternativa si possono usare dispositivi fisici in modalità sviluppatore, o iniziare con le PWA, che richiedono solo un browser.
    - **Il percorso ufficiale**: il corso gratuito *Android Basics with Compose* di Google è organizzato in unità con progetti guidati, adatto a una classe; Apple offre *Develop in Swift* per chi dispone di Mac.
    - **Sicurezza pratica**: le app deliberatamente vulnerabili come InsecureBankv2, DIVA e le *crackme* del progetto OWASP MASTG permettono di esercitarsi con jadx, MobSF e Frida senza toccare app reali.
    - **Errori comuni**: lavoro di rete sul thread principale; stato perso alla rotazione; componenti esportati senza necessità; segreti nel codice; permessi richiesti tutti all'avvio invece che quando servono.
    - **Verifica**: esercizi 1–9 per lo scritto; 10–14 per l'orale; il progetto come valutazione del modulo, con una dimostrazione su un telefono.

## !Letture consigliate

- La documentazione ufficiale di Android (developer.android.com), in particolare la *Guide to app architecture* e i corsi su Jetpack Compose.
- La documentazione di Apple (developer.apple.com) su Swift e SwiftUI, e *The Swift Programming Language*, gratuito.
- OWASP, *Mobile Application Security Verification Standard* (MASVS) e *Mobile Application Security Testing Guide* (MASTG), gratuiti online.
- J. Drake e altri, *Android Hacker's Handbook*, Wiley.
- Il rapporto del Citizen Lab su FORCEDENTRY (2021) e i rapporti annuali sulle minacce mobili dei principali produttori di sicurezza.

