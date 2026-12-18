<p class="lead">Scrivere un programma che funziona è una competenza; costruire con altre persone un software che funziona per anni, che si può modificare senza romperlo, che si consegna quando promesso e che resta sicuro mentre cresce è un mestiere diverso, con metodi propri. L'ingegneria del software studia proprio questo: come si raccolgono i requisiti, come si organizza il lavoro di un gruppo, come si progetta in modo che il codice resti comprensibile, come si verifica che faccia ciò che deve, come si gestiscono le versioni, i rilasci e la manutenzione. Questo capitolo apre la sesta e ultima parte del libro, dedicata all'ingegneria, al futuro e alla professione, e raccoglie i metodi e gli strumenti che legano tutti i linguaggi incontrati finora: processi agili, principi di progettazione e pattern, test automatici, revisione del codice, git, integrazione e rilascio continui, debito tecnico e rifattorizzazione.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - spiegare perché lo sviluppo del software richiede metodi propri e confrontare i processi a cascata e iterativi;
    - scrivere requisiti verificabili, comprese le storie utente con criteri di accettazione e i casi d'abuso;
    - applicare i principi di modularità, coesione, accoppiamento e i pattern di progettazione più comuni;
    - organizzare i test secondo la piramide, usare il TDD e i test basati sulle proprietà e interpretare la copertura;
    - usare git con un flusso di lavoro di gruppo, versionare con il semantic versioning e trovare una regressione con git bisect;
    - descrivere l'integrazione e il rilascio continui, le metriche DORA e il ruolo del debito tecnico e della rifattorizzazione.

## Dal programma al prodotto

### La crisi del software

L'espressione **ingegneria del software** nasce in una conferenza della NATO del 1968, convocata per discutere quella che allora si chiamava la "crisi del software": progetti in ritardo di anni, costi moltiplicati, programmi che non facevano ciò che serviva. Molte delle osservazioni di quegli anni sono ancora valide. Nel 1975 Fred Brooks, che aveva guidato lo sviluppo del sistema operativo IBM OS/360, scrisse *The Mythical Man-Month*, in cui formulò la sua legge: **aggiungere persone a un progetto in ritardo lo ritarda ancora di più**, perché i nuovi arrivati devono essere formati e perché le comunicazioni crescono con il quadrato del numero di persone. Gli studi sui costi del software mostrano inoltre che la maggior parte della spesa non è nello sviluppo iniziale ma nella **manutenzione**: correggere, adattare, estendere per anni un sistema già in uso. Un codice che nessuno riesce più a capire è un costo che si paga ogni giorno.

Ward Cunningham ha dato a questo costo un nome efficace: **debito tecnico**. Ogni scorciatoia presa per consegnare prima, come una funzione copiata invece che generalizzata o un test rimandato, è un prestito: si risparmia tempo subito, ma da quel momento si pagano gli interessi, sotto forma di lavoro più lento e di errori, finché il debito non viene saldato. Un po' di debito è una scelta razionale; un debito ignorato porta a sistemi che nessuno osa più toccare.

### I processi di sviluppo

Il modello **a cascata** organizza lo sviluppo in fasi successive: requisiti, progetto, realizzazione, verifica, rilascio. Ogni fase si chiude prima che inizi la successiva, con documenti formali. È semplice da pianificare e da controllare, ed è ancora usato dove i requisiti sono stabili e le verifiche obbligatorie, come nei sistemi aeronautici e medicali (dove prende la forma del **modello a V**, che associa a ogni fase di progetto la corrispondente fase di verifica). Il suo limite è che il cliente vede il prodotto solo alla fine, quando cambiare idea costa moltissimo, e i requisiti, nella maggior parte dei progetti, cambiano.

<figure>
<img src="fig/c39_processi.svg" alt="">
<figcaption>Figura – Il processo a cascata e quello iterativo. Nel secondo il prodotto cresce per incrementi utilizzabili, e il cliente può correggere la rotta a ogni ciclo.</figcaption>
</figure>

I processi **iterativi e incrementali** costruiscono invece il prodotto in cicli brevi, ciascuno dei quali consegna una parte funzionante. Nel 2001 diciassette sviluppatori ne riassunsero la filosofia nel **Manifesto per lo sviluppo agile del software**, con quattro preferenze: le persone e le interazioni più dei processi e degli strumenti, il software funzionante più della documentazione esaustiva, la collaborazione con il cliente più della negoziazione dei contratti, la risposta al cambiamento più del rispetto di un piano. Il metodo agile più diffuso è **Scrum**: un gruppo piccolo e autonomo lavora in **sprint** di una-quattro settimane; il *product owner* ordina per priorità il **backlog**, l'elenco di ciò che il prodotto deve fare; all'inizio di ogni sprint il gruppo sceglie che cosa realizzare, si coordina ogni giorno in un breve incontro, e alla fine mostra il risultato al cliente (*review*) e riflette su come migliorare il proprio modo di lavorare (*retrospettiva*); lo *scrum master* aiuta il gruppo a rimuovere gli ostacoli. Il metodo **Kanban**, nato nella produzione industriale della Toyota, visualizza il lavoro su una lavagna a colonne e limita il numero di attività in corso contemporaneamente, per farle finire prima di iniziarne altre.

Nessun processo è giusto in assoluto. Un gruppo che sviluppa un'app per un mercato che cambia ogni mese ha bisogno di cicli brevi; il software di controllo di un dispositivo medico richiede documentazione e verifiche che nessuno sprint può saltare. Molte organizzazioni combinano i due approcci, e il vero rischio è l'adozione di nomi e cerimonie senza il loro scopo: riunioni quotidiane senza autonomia, sprint senza un prodotto davvero utilizzabile alla fine.

### I requisiti

Gli errori nei requisiti sono i più costosi, perché si scoprono tardi e costringono a rifare lavoro già fatto. I requisiti **funzionali** descrivono che cosa il sistema deve fare; quelli **non funzionali** come deve farlo: prestazioni, disponibilità, usabilità, accessibilità, sicurezza, privacy, manutenibilità. Questi ultimi sono spesso dimenticati e determinano invece l'architettura. Nei processi agili i requisiti si scrivono come **storie utente** nella forma "come *ruolo*, voglio *funzione*, per *beneficio*", accompagnate da **criteri di accettazione** verificabili, che diventano spesso test automatici:

```text
Come cliente registrato voglio recuperare la password dimenticata,
per tornare ad accedere senza chiamare l'assistenza.
Criteri di accettazione:
- il collegamento arriva solo all'indirizzo registrato e scade dopo 30 minuti;
- la risposta è identica se l'indirizzo esiste o no (nessuna enumerazione);
- dopo il cambio, tutte le sessioni aperte vengono chiuse.
```

Due dei tre criteri riguardano la sicurezza, e non è un caso: le esigenze di sicurezza vanno espresse **come requisiti**, fin dall'inizio, invece di essere aggiunte alla fine. Uno strumento utile sono i **casi d'abuso** (*misuse case*), che descrivono che cosa un utente malintenzionato vorrebbe fare con una funzione, e la modellazione delle minacce del capitolo 26. Lo standard OWASP ASVS (capitolo 30) offre un catalogo di requisiti di sicurezza verificabili per le applicazioni.

## Progettare

### Principi

La complessità è il nemico principale di chi sviluppa software, e la progettazione serve soprattutto a contenerla. Il principio più antico e più importante è la **modularità**: dividere il sistema in parti con responsabilità chiare. Nel 1972 David Parnas mostrò che il criterio migliore per dividerlo è l'**occultamento dell'informazione** (*information hiding*): ogni modulo nasconde dietro un'interfaccia stabile una decisione che potrebbe cambiare, come il formato di un file o l'algoritmo usato, così che un cambiamento resti confinato in un solo punto. Ne derivano due misure qualitative: la **coesione**, quanto gli elementi di un modulo sono legati allo stesso scopo, che deve essere alta, e l'**accoppiamento**, quanto i moduli dipendono gli uni dagli altri, che deve essere basso.

Per la programmazione a oggetti (capitolo 11) questi principi sono stati riassunti nell'acronimo **SOLID**: una sola responsabilità per classe; aperto alle estensioni ma chiuso alle modifiche (*open/closed*); sottotipi sostituibili ai tipi base (principio di Liskov); interfacce piccole e specifiche; dipendenza dalle astrazioni invece che dalle implementazioni concrete. Altri principi di buon senso hanno nomi altrettanto noti: non ripetersi (*DRY*), mantenere le cose semplici (*KISS*), non costruire ciò che non serve ancora (*YAGNI*).

### I pattern

Un **pattern di progettazione** è una soluzione collaudata a un problema ricorrente, descritta in modo da poter essere riusata. Il catalogo più famoso è quello del 1994 della cosiddetta *Gang of Four* (Gamma, Helm, Johnson e Vlissides), che ne descrive ventitré, divisi in creazionali, strutturali e comportamentali. Alcuni sono diventati parte del linguaggio comune dei programmatori, e molti sono incorporati nei linguaggi e nelle librerie moderne:

| Pattern | Problema | Esempio |
|---|---|---|
| Strategy | scegliere un algoritmo tra molti senza catene di `if` | tariffe dei corrieri nel laboratorio |
| Observer | avvisare più oggetti quando uno cambia | eventi delle interfacce grafiche (capitolo 17) |
| Factory | creare oggetti senza legarsi alla classe concreta | connessioni a basi di dati diverse |
| Adapter | far collaborare interfacce incompatibili | un vecchio servizio dietro una nuova API |
| Decorator | aggiungere comportamenti senza modificare la classe | registrazione, cache, controllo degli accessi |
| Repository | separare la logica dall'accesso ai dati | strato di persistenza di un'applicazione web |

I pattern vanno usati quando risolvono un problema reale, non per abitudine: un codice pieno di astrazioni inutili è difficile da leggere quanto uno senza struttura.

### L'architettura

L'**architettura** riguarda le decisioni più grandi e più difficili da cambiare: come il sistema si divide in componenti, come comunicano, dove stanno i dati. Gli stili principali sono quelli incontrati nel capitolo 10: l'architettura **a strati** (presentazione, logica, dati), quella **client-server**, il **monolite** ben modularizzato e i **microservizi**, l'architettura **guidata dagli eventi**. Ogni scelta ha costi: i microservizi permettono a gruppi diversi di rilasciare in modo indipendente, ma introducono la complessità di un sistema distribuito. La **legge di Conway** osserva che i sistemi tendono a rispecchiare la struttura di comunicazione delle organizzazioni che li progettano: l'architettura e l'organizzazione dei gruppi vanno pensate insieme. Le decisioni architetturali importanti si documentano in brevi **ADR** (*Architecture Decision Record*), che registrano il contesto, la decisione e le conseguenze, perché chi arriverà dopo capisca perché le cose sono come sono; per rappresentarle si usano diagrammi, dal linguaggio **UML** al più semplice **modello C4**, che descrive un sistema a quattro livelli di dettaglio, dal contesto fino al codice.

## Verificare

### La piramide dei test

Un test automatico è un programma che verifica un altro programma, e il suo valore principale non è trovare errori oggi, ma impedire che tornino domani: con una buona serie di test si può modificare il codice con fiducia. I test si organizzano tradizionalmente secondo una **piramide**. Alla base stanno i **test di unità**, che verificano una funzione o una classe isolata: sono veloci, migliaia in pochi secondi, e si eseguono a ogni modifica. Al centro i **test di integrazione**, che verificano la collaborazione tra componenti, per esempio il codice con una vera base di dati. In cima i **test end-to-end**, che usano l'applicazione come un utente, attraverso l'interfaccia: sono i più realistici, ma lenti e fragili, e conviene averne pochi.

<figure>
<img src="fig/c39_piramide.svg" alt="">
<figcaption>Figura – La piramide dei test. La forma indica le proporzioni: molti test veloci alla base, pochi test lenti in cima.</figcaption>
</figure>

Il **TDD** (*Test-Driven Development*) rovescia l'ordine abituale: prima si scrive un test che fallisce (rosso), poi il codice minimo che lo fa passare (verde), poi si migliora il codice mantenendo i test verdi (rifattorizzazione). Il metodo costringe a pensare all'interfaccia e ai casi limite prima dell'implementazione. I **test basati sulle proprietà** generalizzano gli esempi scritti a mano: invece di verificare che `totale([10000], 10, 1000)` valga 8000, si afferma una **proprietà** che deve valere per tutti gli input, come "il totale non è mai negativo", e una libreria come Hypothesis per Python o QuickCheck, da cui l'idea è nata, genera centinaia di casi e, quando ne trova uno che fallisce, lo riduce al più semplice possibile. È il fuzzing del capitolo 31 applicato alla logica dell'applicazione, e il laboratorio mostra che trova un errore che gli esempi scritti a mano non avevano previsto.

La **copertura** misura quale parte del codice viene eseguita dai test: righe, rami delle condizioni, percorsi. È utile per trovare il codice mai provato, ma una copertura alta non garantisce test buoni: un test che esegue una funzione senza verificarne il risultato la "copre" senza controllarla. Il **mutation testing** misura invece la qualità dei test introducendo piccoli errori nel codice (un `<` al posto di un `<=`, un `+` al posto di un `-`) e verificando che almeno un test fallisca. Per isolare il codice da ciò che è lento o imprevedibile, come la rete, l'orologio o un servizio esterno, si usano i **doppi di test** (*stub*, *mock*, *fake*), oggetti finti che prendono il posto di quelli veri.

### Revisione e analisi del codice

La **revisione del codice** (*code review*), in cui un'altra persona esamina ogni modifica prima che entri nel ramo principale, è una delle pratiche più efficaci per trovare errori, ed è anche il modo principale in cui le conoscenze si diffondono in un gruppo. Funziona meglio con modifiche piccole, descrizioni chiare del perché, commenti rispettosi rivolti al codice e non alla persona, e controlli automatici che si occupano di ciò che una macchina fa meglio. **Formattatori** come Black, Prettier e clang-format eliminano le discussioni sullo stile; **linter** come Ruff, ESLint e clang-tidy trovano errori comuni; i **controllori di tipi** come mypy e TypeScript (capitolo 17) trovano intere classi di errori prima dell'esecuzione; gli analizzatori di sicurezza (capitoli 30 e 31) cercano le vulnerabilità.

Alcune **metriche** aiutano a individuare il codice che merita attenzione. La più nota è la **complessità ciclomatica** di Thomas McCabe (1976), il numero di percorsi indipendenti in una funzione, pari a uno più il numero dei punti di decisione: oltre 10 la funzione è difficile da capire e da provare completamente. Il laboratorio la calcola sull'albero sintattico (capitolo 5) insieme alla profondità di annidamento e al numero di parametri. Le metriche vanno però usate come indizi e non come obiettivi: quando una misura diventa un obiettivo, osservava l'economista Charles Goodhart, smette di essere una buona misura.

## Gestire il codice

### Git e i flussi di lavoro

Il **controllo di versione** registra ogni modifica del codice con autore, data e motivo, permette di tornare indietro e di lavorare in parallelo. Lo strumento di gran lunga più diffuso è **git**, creato da Linus Torvalds nel 2005 per lo sviluppo del kernel Linux: un sistema **distribuito**, in cui ogni copia del repository contiene l'intera storia, e in cui i **rami** (*branch*) sono così leggeri da poterne creare uno per ogni modifica. Le piattaforme come GitHub, GitLab e Forgejo aggiungono la collaborazione: le **pull request** (o *merge request*) propongono una modifica, la sottopongono alla revisione e ai controlli automatici, e la integrano nel ramo principale.

<figure>
<img src="fig/c39_rami.svg" alt="">
<figcaption>Figura – Lo sviluppo basato sul tronco (trunk-based): rami brevi che tornano presto nel ramo principale, sempre pronto per il rilascio.</figcaption>
</figure>

I gruppi adottano un **flusso di lavoro** comune. Lo sviluppo **basato sul tronco** usa rami che vivono poche ore o pochi giorni e tornano rapidamente nel ramo principale, che resta sempre rilasciabile; le funzioni non ancora pronte si nascondono con **interruttori di funzionalità** (*feature flag*). Flussi più strutturati, come **GitFlow**, mantengono rami separati per lo sviluppo, i rilasci e le correzioni urgenti, utili quando si devono supportare più versioni contemporaneamente. I messaggi dei commit dovrebbero spiegare il **perché** di una modifica, non solo il cosa, e convenzioni come i *Conventional Commits* (`fix:`, `feat:`, `docs:`) permettono di generare automaticamente le note di rilascio. Le versioni si numerano spesso secondo il **semantic versioning**: `MAGGIORE.MINORE.CORREZIONE`, dove si incrementa la terza cifra per le correzioni compatibili, la seconda per le nuove funzionalità compatibili e la prima per i cambiamenti che rompono la compatibilità. Una storia ben tenuta è anche uno strumento di indagine: con **git bisect**, come nel laboratorio, si trova con una ricerca binaria il commit che ha introdotto un errore, anche tra migliaia.

### Integrazione e rilascio continui

L'**integrazione continua** (CI) compila e prova automaticamente il codice a ogni modifica, così che gli errori emergano subito, quando sono piccoli e chi li ha introdotti ricorda ancora il contesto. La **consegna continua** (CD) estende la pipeline fino a produrre, per ogni modifica che supera i controlli, una versione pronta per il rilascio; il **rilascio continuo** la mette anche in produzione automaticamente. Le pipeline usano gli strumenti di build di ciascun ecosistema, come Make, CMake, Gradle e Maven, npm, Cargo, e si descrivono in file versionati insieme al codice; il capitolo 36 ha mostrato come proteggerle e come inserirvi i controlli di sicurezza. Per ridurre il rischio dei rilasci si usano tecniche come il **blue-green deployment**, con due ambienti identici tra cui si sposta il traffico, e il **rilascio canarino**, che porta la nuova versione prima a una piccola parte degli utenti e la estende solo se gli indicatori restano buoni.

Il programma di ricerca DevOps Research and Assessment (anch'esso noto come **DORA**, da non confondere con il regolamento europeo del capitolo 38) ha studiato per anni migliaia di organizzazioni e ha individuato quattro metriche che distinguono i gruppi più efficaci: la **frequenza dei rilasci**, il **tempo** che una modifica impiega per arrivare in produzione, la **percentuale di rilasci** che causano problemi e il **tempo di ripristino** dopo un guasto. Il risultato più interessante è che velocità e stabilità non sono in contrasto: i gruppi migliori rilasciano spesso, in piccoli passi, e proprio per questo sbagliano meno e rimediano prima.

### Manutenzione, rifattorizzazione e documentazione

La **rifattorizzazione** (*refactoring*), descritta da Martin Fowler nel libro omonimo, consiste nel migliorare la struttura interna del codice senza cambiarne il comportamento osservabile, con una sequenza di piccoli passi sicuri: rinominare, estrarre una funzione, sostituire una condizione con il polimorfismo, come nel laboratorio in Java. La condizione è avere test che verifichino che il comportamento non cambi. Michael Feathers ha definito il **codice ereditato** (*legacy code*) semplicemente come "codice senza test"; per modificarlo in sicurezza si scrivono prima dei **test di caratterizzazione**, che non verificano che cosa il codice dovrebbe fare, ma fissano ciò che fa oggi, errori compresi.

La **documentazione** completa il quadro: un README che spieghi come installare, eseguire e contribuire; la documentazione delle API generata dal codice; gli ADR per le decisioni; e, sempre più spesso, la documentazione trattata come codice, scritta in Markdown, versionata e pubblicata dalla pipeline. Due obblighi spesso trascurati riguardano tutti i progetti. Le **licenze** delle dipendenze open source vanno rispettate: le licenze permissive come MIT e Apache 2.0 chiedono poco più dell'attribuzione, quelle copyleft come la GPL richiedono di distribuire con la stessa licenza le opere derivate, e la AGPL estende l'obbligo ai servizi offerti in rete. L'**accessibilità**, infine, è un requisito di legge: dal 28 giugno 2025 l'**Atto europeo sull'accessibilità** la impone a molti prodotti e servizi digitali, dal commercio elettronico alle banche, secondo le linee guida WCAG.

### Gli assistenti di programmazione

Dal 2023 gli assistenti basati su modelli linguistici (capitolo 24) sono entrati nel lavoro quotidiano di gran parte degli sviluppatori: completano il codice, spiegano programmi sconosciuti, scrivono test e documentazione, e i più recenti eseguono in autonomia compiti di più passi su interi repository. Le stesse regole di questo capitolo valgono, a maggior ragione, per il codice generato: va **compreso** prima di essere accettato, **revisionato** come quello di un collega, **provato** con i test e **analizzato** con gli strumenti di sicurezza. I rischi specifici sono noti: codice plausibile ma sbagliato nei casi limite, vulnerabilità ripetute dagli esempi su cui i modelli sono stati addestrati, dipendenze inventate con nomi verosimili che un attaccante può registrare apposta (un nuovo tipo di typosquatting, capitolo 32), questioni di licenza e di riservatezza del codice inviato a servizi esterni. Usati con giudizio, questi strumenti liberano tempo per ciò che resta il cuore del mestiere: capire il problema, scegliere la soluzione e assumersene la responsabilità.

## !Riepilogo

- L'ingegneria del software nasce dalla "crisi del software" degli anni Sessanta: la maggior parte del costo è nella manutenzione, aggiungere persone a un progetto in ritardo lo ritarda, e il debito tecnico si paga con gli interessi.
- Il processo a cascata (e il modello a V) va bene con requisiti stabili e verifiche obbligatorie; i processi iterativi come Scrum e Kanban consegnano incrementi frequenti e permettono di cambiare rotta.
- I requisiti comprendono quelli non funzionali, sicurezza e privacy incluse; le storie utente hanno criteri di accettazione verificabili e i casi d'abuso descrivono gli usi malevoli.
- Modularità, occultamento dell'informazione, alta coesione e basso accoppiamento, i principi SOLID e i pattern di progettazione contengono la complessità; l'architettura e le sue decisioni vanno documentate.
- I test si organizzano a piramide; TDD, test basati sulle proprietà e mutation testing migliorano la qualità; la copertura indica il codice non provato, non la bontà dei test.
- La revisione del codice, i formattatori, i linter, i controllori di tipi e le metriche come la complessità ciclomatica trovano problemi prima che arrivino in produzione.
- Git, i flussi di lavoro con rami brevi, il semantic versioning, l'integrazione e il rilascio continui e le metriche DORA rendono i rilasci frequenti e sicuri.
- La rifattorizzazione migliora la struttura senza cambiare il comportamento, protetta dai test; documentazione, licenze, accessibilità e uso responsabile degli assistenti di IA completano il mestiere.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Enuncia la legge di Brooks e spiegala con un esempio. Perché le comunicazioni in un gruppo crescono con il quadrato del numero di persone?</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Che cos'è il debito tecnico? Fai un esempio in cui contrarlo è una scelta ragionevole e uno in cui non lo è.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Per lo sviluppo di un'app per una catena di negozi e per il software di un pacemaker, quale processo sceglieresti? Motiva.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Scrivi una storia utente con almeno tre criteri di accettazione per la funzione "prenotare un colloquio con un docente" del registro elettronico di una scuola, includendo almeno un requisito di sicurezza e uno di privacy.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Spiega coesione e accoppiamento con un esempio di modulo progettato male. Che cosa intendeva Parnas con occultamento dell'informazione?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Quale pattern useresti per: aggiungere la registrazione delle chiamate a un servizio senza modificarlo; supportare tre metodi di pagamento intercambiabili; aggiornare tre grafici quando cambiano i dati? Motiva.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Che cosa dice la legge di Conway? Quali conseguenze ha nella scelta tra monolite e microservizi?</p>
<p class="esercizio"><span class="liv">◆</span> <b>8.</b> Descrivi la piramide dei test e spiega perché un'organizzazione con molti test end-to-end e pochi test di unità ha spesso problemi.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Un modulo ha una copertura del 100% ma contiene un errore grave. Come è possibile? Quale tecnica misura la qualità dei test?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Nel laboratorio, perché i test basati sulle proprietà hanno trovato un errore che gli esempi scritti a mano non avevano previsto? Quali proprietà scriveresti per una funzione di ordinamento?</p>
<p class="esercizio"><span class="liv">◆</span> <b>11.</b> Una libreria passa dalla versione 2.4.1 a una nuova versione che aggiunge una funzione; poi a un'altra che rimuove un parametro da una funzione esistente. Quali numeri di versione devono avere, secondo il semantic versioning?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Quanti test servono, al massimo, a git bisect per trovare il commit che ha introdotto un errore tra 1.000 commit? Quali condizioni devono valere perché funzioni?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Quali sono le quattro metriche DORA? Perché i gruppi che rilasciano più spesso hanno anche meno problemi?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>14.</b> Perché prima di rifattorizzare un codice ereditato si scrivono test di caratterizzazione? Quali regole adotteresti per l'uso di un assistente di programmazione basato sull'IA in un gruppo?</p>

## !Laboratorio di programmazione

I laboratori richiedono Python 3 con `pytest`, `hypothesis` e `pytest-cov`, git e un JDK (versione 17 o successiva). Ogni laboratorio applica una pratica del capitolo a un piccolo problema concreto.

### Test con esempi e con proprietà

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Scrivi una funzione che calcoli il totale di un carrello con sconto percentuale e buono, e una serie di test che comprenda sia esempi scritti a mano sia proprietà verificate da Hypothesis; esegui i test su una prima versione con un errore e su quella corretta, misurando la copertura delle righe e dei rami.</p>

La specifica dice che lo sconto si applica prima del buono e che il totale non può essere negativo. La prima versione, attivata con una variabile d'ambiente, applica le operazioni nell'ordine sbagliato e dimentica il limite inferiore.

```python
"""carrello.py - il totale di un carrello con sconto percentuale e buono.
Le regole (dalla specifica): prima si applica lo sconto percentuale, poi il buono;
il totale non può mai essere negativo; gli importi sono in centesimi."""
import os

PRIMA_IL_BUONO = os.environ.get("VERSIONE") == "1"     # la prima versione, sbagliata


def totale(prezzi, sconto_percento=0, buono=0):
    if not 0 <= sconto_percento <= 100 or buono < 0 or any(p < 0 for p in prezzi):
        raise ValueError("importi non validi")
    somma = sum(prezzi)
    if PRIMA_IL_BUONO:
        return (somma - buono) * (100 - sconto_percento) // 100
    scontato = somma * (100 - sconto_percento) // 100
    return max(scontato - buono, 0)
```

```python
"""test_carrello.py - esempi scritti a mano e proprietà su input generati"""
import pytest
from hypothesis import given, strategies as st
from carrello import totale


def test_carrello_vuoto():
    assert totale([]) == 0


def test_sconto_poi_buono():
    assert totale([10_000], sconto_percento=10, buono=1_000) == 8_000


def test_importi_negativi_rifiutati():
    with pytest.raises(ValueError):
        totale([-100])


prezzi = st.lists(st.integers(0, 100_000), max_size=20)


@given(prezzi, st.integers(0, 100), st.integers(0, 500_000))
def test_mai_negativo(p, sconto, buono):
    assert totale(p, sconto, buono) >= 0


@given(prezzi, st.integers(0, 100))
def test_sconto_non_aumenta_il_totale(p, sconto):
    assert totale(p, sconto) <= totale(p)
```

```bash
#!/usr/bin/env bash
# prova.sh - i test sulla prima versione e su quella corretta, con la copertura
cd "$(dirname "$0")"
echo "== prima versione"
VERSIONE=1 python3 -m pytest -q -p no:cacheprovider test_carrello.py 2>&1 \
  | grep -E "^FAILED|Falsifying|^E +(p|sconto|buono)=|^E +\)$|[0-9]+ failed" \
  | sed -E 's/^E +Falsifying/   Falsifying/; s/^E +/       /; s/ in [0-9.]+s//
            s/ +# or any other generated value//; s/^ +\)$/   )/'
echo "== versione corretta, con la copertura delle righe e dei rami"
python3 -m pytest -q -p no:cacheprovider --cov=carrello --cov-branch \
  --cov-report=term-missing test_carrello.py 2>&1 \
  | grep -E "^(carrello|Name|[0-9]+ passed)" | sed -E 's/ in [0-9.]+s//'
```

```text
== prima versione
   Falsifying example: test_mai_negativo(
       p=[],
       sconto=0,
       buono=1,
   )
FAILED test_carrello.py::test_sconto_poi_buono - assert 8100 == 8000
FAILED test_carrello.py::test_mai_negativo - assert -1 >= 0
2 failed, 3 passed
== versione corretta, con la copertura delle righe e dei rami
Name          Stmts   Miss Branch BrPart  Cover   Missing
carrello.py      10      1      4      1    86%   14
5 passed
```

Sulla prima versione l'esempio scritto a mano coglie l'errore nell'ordine delle operazioni, ma solo perché chi l'ha scritto ha pensato proprio a quel caso; la proprietà "mai negativo" trova invece da sola un errore che nessun esempio prevedeva, e Hypothesis lo **riduce** al controesempio più semplice possibile: un carrello vuoto con un buono di un centesimo. Sulla versione corretta tutti i test passano. La copertura dei rami è dell'86%: l'unica riga non eseguita è il ramo della vecchia versione, ed è un buon esempio di come la copertura indichi codice morto da eliminare. Estensioni: aggiungere la proprietà "aumentare il buono non aumenta mai il totale"; eseguire il mutation testing con `mutmut` e verificare quali mutazioni sopravvivono; riscrivere i test nello stile TDD, partendo da una funzione vuota.

### Trovare una regressione con git bisect

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆◆</span> Crea un repository con trenta commit, in uno dei quali una modifica apparentemente innocua introduce una regressione; poi scrivi il test che la rivela e usa <code>git bisect run</code> per trovare automaticamente il commit colpevole.</p>

La regressione è un classico: una divisione intera `//` al posto di quella reale `/`, che cambia il risultato solo per alcune temperature. Le date fisse dei commit rendono riproducibili gli identificativi.

```bash
#!/usr/bin/env bash
# bisect.sh - trovare con git bisect il commit che ha introdotto una regressione
set -euo pipefail
cd "$(dirname "$0")" && rm -rf storia && mkdir storia && cd storia
git init -q -b main
export GIT_AUTHOR_NAME=Gruppo GIT_AUTHOR_EMAIL=gruppo@esempio.it
export GIT_COMMITTER_NAME=Gruppo GIT_COMMITTER_EMAIL=gruppo@esempio.it

# 30 commit: ognuno cambia una riga di una piccola libreria di conversioni
cat > conversioni.py <<'C'
def celsius_in_fahrenheit(c):
    return c * 9 / 5 + 32
C
export GIT_AUTHOR_DATE=2026-02-28T12:00:00 GIT_COMMITTER_DATE=2026-02-28T12:00:00
git add conversioni.py && git commit -qm "versione iniziale"
for i in $(seq 1 30); do
  echo "# modifica $i: documentazione e piccoli ritocchi" >> conversioni.py
  if [ "$i" -eq 19 ]; then                     # la regressione, ben nascosta
    sed -i 's|c \* 9 / 5 + 32|c * 9 // 5 + 32|' conversioni.py
  fi
  export GIT_AUTHOR_DATE="2026-03-01T$(printf %02d $((i % 24))):00:00"
  export GIT_COMMITTER_DATE="$GIT_AUTHOR_DATE"
  git commit -qam "modifica $i"
done

# il test che oggi fallisce: 37,5 °C devono essere 99,5 °F
cat > ../verifica.sh <<'C'
#!/usr/bin/env bash
python3 -c "from conversioni import *; assert celsius_in_fahrenheit(37.5) == 99.5"
C
chmod +x ../verifica.sh
echo "commit in totale: $(git rev-list --count HEAD)"
git bisect start HEAD "$(git rev-list --max-parents=0 HEAD)" >/dev/null
git bisect run ../verifica.sh 2>/dev/null \
  | grep -E "is the first bad commit|^ +modifica" \
  | sed -E 's/^([0-9a-f]{7})[0-9a-f]+ /commit \1 /'
echo "test eseguiti: $(git bisect log | grep -c '^git bisect \(good\|bad\)')"
colpevole=$(git rev-parse refs/bisect/bad)
git bisect reset >/dev/null 2>&1
echo "la modifica incriminata:"
git show --format= -U0 "$colpevole" -- conversioni.py | grep -E "^[-+] "
```

```text
commit in totale: 31
commit 7a318d0 is the first bad commit
    modifica 19
test eseguiti: 5
la modifica incriminata:
-    return c * 9 / 5 + 32
+    return c * 9 // 5 + 32
```

Su 31 commit, git ha eseguito il test solo 5 volte, dimezzando ogni volta l'intervallo sospetto: è la ricerca binaria del capitolo 4, che con 1.000 commit richiederebbe una decina di prove. Il risultato indica il commit e la riga esatta. Il metodo funziona se ogni commit si compila e si può provare, un buon motivo per fare commit piccoli e completi, e se esiste un test automatico che distingue il comportamento buono da quello cattivo; con `git bisect run` il test è uno script qualsiasi che termina con 0 se il commit è buono e con un altro codice se è cattivo. Estensioni: introdurre un commit che non si compila e usare il codice di uscita 125 per saltarlo; scrivere il test di regressione definitivo nella serie dei test; provare `git log -S "// 5"` per trovare lo stesso commit con la ricerca nel contenuto.

### Rifattorizzare con un test di caratterizzazione

<p class="esercizio"><span class="lang">Java</span><span class="liv">◆◆</span> Rifattorizza un metodo che calcola il costo di spedizione con un grande <code>switch</code>, trasformandolo nel pattern Strategy; prima di farlo, scrivi un test di caratterizzazione che confronti la versione vecchia e quella nuova su migliaia di input.</p>

Le tariffe sono `record` che implementano un'interfaccia (capitolo 15), registrate in una mappa: aggiungere un corriere significa aggiungere una classe e una voce, senza toccare il codice esistente, come chiede il principio aperto/chiuso.

```java
// Spedizioni.java - una rifattorizzazione protetta da un test di caratterizzazione:
// prima si fissa il comportamento del codice vecchio, poi lo si riorganizza.
import java.util.*;

public class Spedizioni {

    // ---- PRIMA: un metodo che cresce a ogni nuovo corriere
    static int costoVecchio(String corriere, int pesoGrammi, boolean isola) {
        int costo;
        switch (corriere) {
            case "posta":
                costo = 490 + (pesoGrammi / 1000) * 120;
                if (isola) costo += 300;
                break;
            case "espresso":
                costo = 990 + (pesoGrammi / 500) * 150;
                if (isola) costo = costo * 3 / 2;
                break;
            case "ritiro":
                costo = 0;
                break;
            default:
                throw new IllegalArgumentException("corriere sconosciuto");
        }
        return costo;
    }

    // ---- DOPO: ogni corriere è una strategia; uno nuovo non tocca gli altri
    interface Tariffa { int costo(int pesoGrammi, boolean isola); }

    record Posta() implements Tariffa {
        public int costo(int g, boolean isola) {
            return 490 + g / 1000 * 120 + (isola ? 300 : 0);
        }
    }
    record Espresso() implements Tariffa {
        public int costo(int g, boolean isola) {
            int base = 990 + g / 500 * 150;
            return isola ? base * 3 / 2 : base;
        }
    }
    record Ritiro() implements Tariffa {
        public int costo(int g, boolean isola) { return 0; }
    }

    static final Map<String, Tariffa> TARIFFE =
        Map.of("posta", new Posta(), "espresso", new Espresso(),
               "ritiro", new Ritiro());

    static int costoNuovo(String corriere, int pesoGrammi, boolean isola) {
        Tariffa t = TARIFFE.get(corriere);
        if (t == null) throw new IllegalArgumentException("corriere sconosciuto");
        return t.costo(pesoGrammi, isola);
    }

    public static void main(String[] args) {
        // test di caratterizzazione: migliaia di casi, confrontati uno per uno
        Random r = new Random(42);
        int casi = 0, diversi = 0;
        for (String c : List.of("posta", "espresso", "ritiro"))
            for (int k = 0; k < 10_000; k++) {
                int peso = r.nextInt(30_000);
                boolean isola = r.nextBoolean();
                casi++;
                if (costoVecchio(c, peso, isola) != costoNuovo(c, peso, isola))
                    diversi++;
            }
        System.out.printf("casi confrontati: %d, risultati diversi: %d%n",
                          casi, diversi);
        System.out.println("corriere   2 kg   2 kg in un'isola");
        for (String c : List.of("posta", "espresso", "ritiro"))
            System.out.printf("%-9s %5.2f   %5.2f%n", c,
                costoNuovo(c, 2000, false) / 100.0,
                costoNuovo(c, 2000, true) / 100.0);
    }
}
```

```text
casi confrontati: 30000, risultati diversi: 0
corriere   2 kg   2 kg in un'isola
posta      7.30   10.30
espresso  15.90   23.85
ritiro     0.00    0.00
```

Trentamila confronti senza differenze danno una buona fiducia che la rifattorizzazione abbia conservato il comportamento, compresi i dettagli facili da sbagliare, come le divisioni intere per scaglioni di peso e l'arrotondamento della maggiorazione per le isole. Il test non verifica che le tariffe siano **giuste**, ma che non siano **cambiate**: è esattamente ciò che serve per rifattorizzare in sicurezza un codice ereditato. Una volta terminata la rifattorizzazione, il metodo vecchio e il test di confronto si eliminano e si sostituiscono con normali test di unità per ciascuna tariffa. Estensioni: aggiungere un corriere con tariffa a fasce di peso e verificare che non occorra modificare le altre classi; scrivere i test di unità con JUnit 5; caricare le tariffe da un file di configurazione invece che dal codice.

### Misurare la complessità

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆</span> Scrivi un programma che, usando il modulo <code>ast</code>, calcoli per ogni funzione di un file Python la lunghezza, il numero di parametri, la profondità di annidamento e la complessità ciclomatica di McCabe, e segnali le funzioni che superano le soglie.</p>

Il modulo da misurare contiene una funzione "cresciuta nel tempo", come se ne trovano in ogni progetto con qualche anno di vita.

```python
"""ordini.py - un modulo "cresciuto nel tempo", da misurare prima di rifattorizzare"""


def stato_ordine(o, oggi, cliente, magazzino, festivi, urgente, note):
    if o["annullato"]:
        return "annullato"
    if o["pagato"]:
        if all(magazzino.get(r, 0) >= q for r, q in o["righe"].items()):
            if urgente or cliente["premium"]:
                if oggi not in festivi:
                    return "in spedizione oggi"
                else:
                    return "in spedizione domani"
            elif o["totale"] > 10_000 and not cliente["nuovo"]:
                return "in spedizione entro 2 giorni"
            else:
                return "in coda"
        else:
            for r, q in o["righe"].items():
                if magazzino.get(r, 0) < q and note:
                    return f"in attesa di {r}"
            return "in attesa di merce"
    elif o["metodo"] == "bonifico" and (oggi - o["data"]).days > 10:
        return "scaduto"
    return "da pagare"


def totale(righe, prezzi):
    return sum(prezzi[r] * q for r, q in righe.items())
```

```python
"""metriche.py - complessità ciclomatica, annidamento e parametri di ogni funzione,
calcolati sull'albero sintattico (capitolo 5)"""
import ast
import sys

DECISIONI = (ast.If, ast.IfExp, ast.For, ast.While, ast.ExceptHandler,
             ast.comprehension, ast.Assert, ast.match_case)


def complessita(funzione):
    """McCabe: 1 + punti di decisione (ogni and/or aggiunge un ramo)"""
    c = 1
    for nodo in ast.walk(funzione):
        if isinstance(nodo, DECISIONI):
            c += 1
        elif isinstance(nodo, ast.BoolOp):
            c += len(nodo.values) - 1
    return c


def annidamento(nodo, livello=0):
    blocchi = (ast.If, ast.For, ast.While, ast.With, ast.Try)
    figli = [annidamento(f, livello + isinstance(f, blocchi))
             for f in ast.iter_child_nodes(nodo)]
    return max(figli, default=livello)


albero = ast.parse(open(sys.argv[1]).read())
print(f"{'funzione':13} righe param. annid. McCabe  da rivedere")
for f in [n for n in ast.walk(albero) if isinstance(n, ast.FunctionDef)]:
    righe = f.end_lineno - f.lineno + 1
    c, a, p = complessita(f), annidamento(f), len(f.args.args)
    soglie = [(c > 10, "percorsi"), (a > 3, "annidamento"), (p > 5, "parametri")]
    problemi = ", ".join(m for superata, m in soglie if superata) or "-"
    print(f"{f.name:13} {righe:5} {p:6} {a:6} {c:6}  {problemi}")
    if c > 10:
        print(f"{'':13} {c} percorsi indipendenti da coprire con i test")
```

```text
funzione      righe param. annid. McCabe  da rivedere
stato_ordine     22      7      4     15  percorsi, annidamento, parametri
              15 percorsi indipendenti da coprire con i test
totale            2      2      0      2  -
```

La funzione `stato_ordine` ha 15 percorsi indipendenti, quattro livelli di annidamento e sette parametri: superate tutte le soglie, è la candidata ideale a una rifattorizzazione. Ogni `and` e `or` conta come un ramo, perché introduce un percorso diverso, e anche la funzione `all` con il suo generatore aggiunge una decisione. Una prima riorganizzazione potrebbe estrarre le funzioni "è disponibile", "priorità di spedizione" e "stato del pagamento", e raccogliere i parametri in un oggetto che descriva il contesto. Strumenti professionali come radon, lizard e SonarQube calcolano queste e molte altre metriche su interi progetti, e possono bloccare nella pipeline le modifiche che peggiorano la situazione. Estensioni: rifattorizzare `stato_ordine` riportando la complessità sotto 10 e verificarla con lo stesso programma; aggiungere il conteggio delle righe duplicate tra funzioni; applicare il programma ai laboratori dei capitoli precedenti e discutere i risultati.

## !Progetto del capitolo

!!! progetto "Progetto: un prodotto sviluppato come in azienda"
    **Obiettivo.** Sviluppare in gruppo, in quattro sprint di due settimane, una piccola applicazione (per esempio un sistema di prenotazione delle aule o di gestione dei prestiti di una biblioteca scolastica), applicando le pratiche del capitolo.

    **Requisiti.**

    1. Un backlog di storie utente con criteri di accettazione, requisiti non funzionali e almeno tre casi d'abuso, ordinato per priorità.
    2. Un'architettura documentata con un diagramma C4 di contesto e di contenitori e almeno due ADR.
    3. Un repository git con flusso basato sul tronco, pull request revisionate da un compagno e messaggi di commit secondo una convenzione.
    4. Test di unità e di integrazione, almeno una proprietà verificata con test generati e una copertura dei rami misurata e commentata.
    5. Una pipeline di integrazione continua con formattatore, linter, test e controlli di sicurezza (capitolo 36), e rilasci numerati secondo il semantic versioning con note di rilascio.
    6. Alla fine di ogni sprint una revisione con l'insegnante nel ruolo di cliente e una breve retrospettiva scritta.

    **Consegna.** Il repository, il backlog, la documentazione e una relazione finale con le metriche raccolte (velocità del gruppo, rilasci, difetti trovati).

    **Valutazione suggerita.** Requisiti e architettura (20%), qualità del codice e dei test (30%), processo e uso di git (25%), prodotto finale e relazione (25%).

## !Soluzioni degli esercizi di teoria

1. Aggiungere persone a un progetto software in ritardo lo ritarda ulteriormente. Esempio: un gruppo di quattro persone in ritardo riceve tre nuovi colleghi; per settimane i quattro li formano invece di sviluppare, e le riunioni di coordinamento si allungano. Con *n* persone le coppie che possono avere bisogno di comunicare sono *n*(*n* − 1)/2: da 6 con quattro persone si passa a 21 con sette.
2. Lavoro futuro dovuto a scorciatoie prese oggi, che rendono il codice più costoso da modificare. È ragionevole, per esempio, scrivere un prototipo veloce per verificare se un'idea interessa ai clienti, pianificando di riscriverlo; non lo è rinunciare ai test o alla gestione degli errori nel codice che gestisce pagamenti e dati personali, dove gli interessi si pagano in incidenti.
3. Per l'app un processo iterativo come Scrum: requisiti incerti, mercato che cambia, valore nel ricevere presto il riscontro degli utenti. Per il pacemaker un processo con requisiti, progetto e verifiche documentati e tracciabili, come il modello a V richiesto dalle norme sui dispositivi medici (IEC 62304), anche se al suo interno si possono usare iterazioni brevi.
4. Esempio: "Come genitore voglio prenotare un colloquio con un docente in uno degli orari che ha reso disponibili, per non dover telefonare alla segreteria". Criteri: si possono prenotare solo i docenti dei propri figli (controllo degli accessi); un orario prenotato non è più disponibile per altri, e due prenotazioni contemporanee non possono ottenere lo stesso orario; il docente vede solo nome del genitore e dello studente, non altri dati personali (minimizzazione); genitore e docente ricevono una conferma e possono annullare fino a 24 ore prima.
5. Coesione: quanto gli elementi di un modulo riguardano lo stesso scopo; accoppiamento: quanto un modulo dipende dagli altri. Un modulo "utilità" che contiene invio di email, calcolo delle tasse e lettura dei file di configurazione, usato da tutto il sistema, ha bassa coesione e alto accoppiamento. Parnas proponeva di dividere il sistema in moduli che nascondono ciascuno una decisione soggetta a cambiare, dietro un'interfaccia stabile, così che il cambiamento resti confinato nel modulo.
6. Registrazione: Decorator, che avvolge il servizio aggiungendo il comportamento senza modificarlo. Pagamenti: Strategy, un'interfaccia comune con un'implementazione per metodo. Grafici: Observer, i grafici si registrano come osservatori dei dati e vengono avvisati a ogni cambiamento.
7. Che i sistemi tendono a rispecchiare la struttura di comunicazione delle organizzazioni che li progettano. I microservizi funzionano bene se ogni servizio appartiene a un gruppo autonomo; in un'organizzazione piccola o con un solo gruppo, un monolite ben modularizzato è spesso più semplice e più efficiente.
8. Molti test di unità veloci alla base, un numero minore di test di integrazione, pochi test end-to-end in cima. Con la piramide rovesciata i test sono lenti, si eseguono raramente, falliscono per motivi casuali (tempi, dati, rete) e, quando falliscono, non indicano dove sta l'errore: il gruppo smette di fidarsene.
9. La copertura dice solo che il codice è stato eseguito, non che il risultato sia stato verificato correttamente, né che tutti i valori significativi siano stati provati: un test senza asserzioni utili, o che verifica il valore sbagliato, copre senza controllare. Il mutation testing misura la qualità dei test verificando che falliscano quando il codice viene alterato.
10. Perché le proprietà valgono per tutti gli input e Hypothesis genera molti casi, compresi quelli limite (carrello vuoto, valori zero, valori grandi), mentre gli esempi riflettono solo i casi a cui chi scrive ha pensato. Per un ordinamento: il risultato è ordinato; ha la stessa lunghezza dell'input; contiene gli stessi elementi con la stessa molteplicità; ordinare due volte dà lo stesso risultato di ordinare una volta.
11. La nuova funzione compatibile porta a 2.5.0; la rimozione di un parametro rompe la compatibilità e porta a 3.0.0.
12. Circa log₂ 1000, cioè 10 prove. Serve che si conosca un commit buono e uno cattivo, che ogni commit intermedio si possa compilare e provare (o si possa saltare), e che l'errore sia stato introdotto una volta sola, senza scomparire e ricomparire nella storia.
13. Frequenza dei rilasci, tempo di attraversamento delle modifiche, percentuale di rilasci con problemi, tempo di ripristino. Rilasciare spesso significa rilasciare modifiche piccole, più facili da revisionare, provare e, in caso di problemi, capire e annullare; e un processo ripetuto spesso viene automatizzato e reso affidabile.
14. Perché il codice ereditato spesso non ha test e il suo comportamento effettivo, compresi gli errori su cui altri sistemi possono contare, non è documentato: i test di caratterizzazione lo fissano e permettono di verificare che la rifattorizzazione non lo cambi. Regole possibili per l'IA: chi accetta il codice generato ne è responsabile e deve capirlo; stessa revisione, stessi test e stessi controlli di sicurezza del codice scritto a mano; verifica che ogni dipendenza suggerita esista e sia quella giusta; nessun segreto o dato riservato inviato a servizi non approvati; attenzione alle licenze.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 16 ore: storia, processi e requisiti (4 ore), progettazione, pattern e architettura (4 ore), test e qualità (4 ore), git, CI/CD e manutenzione (4 ore), più il laboratorio e il progetto, che conviene distribuire su tutto il quadrimestre.
    - **Prerequisiti**: almeno uno dei linguaggi dei capitoli 12–16, la programmazione a oggetti del capitolo 11 e i fondamenti di git del capitolo 20.
    - **Lavorare come in azienda**: il progetto vale più delle lezioni; anche in una classe si possono fare sprint, revisioni e retrospettive, assegnando a turno i ruoli di product owner e scrum master. Una lavagna Kanban fisica in aula è un ottimo strumento.
    - **Revisione tra pari**: far revisionare a ogni studente il codice di un compagno con una lista di controllo insegna a leggere codice altrui, una competenza poco allenata a scuola e molto richiesta nel lavoro.
    - **Git senza paura**: molti studenti temono git perché ne usano tre comandi a memoria; un'ora dedicata al modello dei dati (commit, alberi, riferimenti) e alla risoluzione di conflitti volutamente provocati cambia il loro rapporto con lo strumento.
    - **Errori comuni**: confondere agile con assenza di pianificazione o di documentazione; inseguire la copertura del 100%; rifattorizzare senza test; commit enormi con messaggi come "modifiche varie".
    - **Collegamenti**: il capitolo riprende i paradigmi del capitolo 11, i linguaggi dei capitoli 12–16, la ricerca binaria e i grafi del capitolo 4 e la sicurezza della pipeline del capitolo 36, e introduce l'esercizio dei sistemi del capitolo 40; conviene presentarlo come il punto in cui tutte le competenze tecniche diventano lavoro di gruppo.
    - **Verifica**: esercizi 1, 2, 5, 8, 11 e 13 per lo scritto; 3, 4, 6, 7, 9, 10, 12 e 14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- F. Brooks, *The Mythical Man-Month*, edizione per il ventennale, Addison-Wesley, 1995: ancora attuale dopo cinquant'anni.
- I. Sommerville, *Ingegneria del software*, Pearson, il manuale universitario di riferimento.
- R. Martin, *Clean Code*, e M. Fowler, *Refactoring*, 2ª edizione, Addison-Wesley, 2018, sulla qualità del codice.
- M. Feathers, *Working Effectively with Legacy Code*, Prentice Hall, sul lavoro con il codice senza test.
- N. Forsgren, J. Humble, G. Kim, *Accelerate*, IT Revolution, 2018, con i risultati della ricerca DORA.
- J. Ousterhout, *A Philosophy of Software Design*, 2ª edizione, Yaknyam Press, 2021: un libro breve e chiaro sulla lotta alla complessità.
- S. Chacon, B. Straub, *Pro Git*, disponibile gratuitamente su git-scm.com, anche in italiano.

