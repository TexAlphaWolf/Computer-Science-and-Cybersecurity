<p class="lead">Questo libro è nato per lo studio e per l'insegnamento, e il suo ultimo capitolo si rivolge a chi insegna, o insegnerà, informatica e sicurezza informatica: nella scuola, all'università, nei corsi professionali o in azienda. Sapere una materia e saperla insegnare sono due competenze diverse, e la ricerca sulla didattica dell'informatica, cresciuta molto negli ultimi vent'anni, ha studiato in modo sistematico come si impara a programmare, quali concetti creano difficoltà e quali strategie funzionano. Il capitolo presenta i quadri di riferimento europei e italiani, i risultati più utili della ricerca, le strategie per l'aula e per la valutazione, comprese quelle rese necessarie dall'intelligenza artificiale generativa, e poi le particolarità dell'insegnamento della sicurezza: l'etica e la legge, il laboratorio sicuro, le competizioni. I laboratori costruiscono strumenti per il lavoro del docente: un correttore automatico, l'analisi dei risultati di una verifica, una piccola piattaforma per le gare e un rilevatore di consegne copiate.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - collocare un percorso di informatica nei quadri di riferimento italiani ed europei;
    - progettare un'unità didattica partendo da obiettivi verificabili e dalla tassonomia di Bloom;
    - riconoscere le difficoltà tipiche di chi impara a programmare e scegliere strategie adatte, come PRIMM, i problemi di Parsons e l'informatica senza calcolatore;
    - progettare valutazioni valide nell'era dell'intelligenza artificiale generativa, e analizzarne i risultati;
    - organizzare un laboratorio di sicurezza informatica sicuro e conforme alla legge, e usare le competizioni CTF;
    - rendere il proprio insegnamento inclusivo e mantenerlo aggiornato.

## Che cosa insegnare

### L'informatica come disciplina

Per molto tempo, nella scuola, "informatica" ha significato soprattutto saper usare i programmi per ufficio. Oggi si distinguono tre livelli: l'**alfabetizzazione digitale**, cioè l'uso consapevole e sicuro delle tecnologie; l'**informatica** come disciplina scientifica, con i suoi concetti fondamentali, algoritmi, dati, linguaggi, sistemi e reti, che restano validi mentre gli strumenti cambiano; e le competenze **professionali** delle diverse specializzazioni. Nel 2006 Jeannette Wing propose l'espressione **pensiero computazionale** per indicare il modo di ragionare dell'informatica: scomporre un problema, riconoscere schemi, astrarre i dettagli irrilevanti, descrivere la soluzione come un algoritmo che un esecutore, umano o meccanico, possa seguire. L'espressione ha avuto grande fortuna, a volte con significati vaghi; la ricerca successiva insiste che il pensiero computazionale si sviluppa davvero solo praticando l'informatica, non come abilità generica separata dalla disciplina.

In Italia le **Nuove Indicazioni nazionali** per la scuola dell'infanzia e del primo ciclo, adottate con il decreto ministeriale n. 221 del 9 dicembre 2025 e in vigore dall'anno scolastico 2026/2027 a partire dalle classi prime, introducono l'informatica fin dalla scuola primaria: gli alunni imparano a rappresentare informazioni con i dati, a progettare algoritmi e a usare linguaggi formali per scrivere programmi; nella secondaria di primo grado vi contribuiscono gli insegnanti di matematica e di tecnologia. Nel secondo ciclo l'informatica è materia di studio nel liceo scientifico delle scienze applicate e, in profondità, negli istituti tecnici del settore tecnologico. Da oltre dieci anni il progetto **Programma il Futuro**, promosso dal CINI con il Ministero, offre materiali gratuiti e formazione per le scuole di ogni ordine, e competizioni come il **Bebras**, un tempo noto in Italia come Castoro informatico, aperto a tutti, e le **Olimpiadi di Informatica**, per gli studenti più appassionati, avvicinano molti ragazzi alla disciplina.

### Quadri di riferimento

Alcuni documenti aiutano a decidere che cosa insegnare e a quale livello. Per la cittadinanza digitale il riferimento europeo è il **DigComp**, il quadro delle competenze digitali dei cittadini, la cui versione 3.0, pubblicata dal Centro comune di ricerca della Commissione il 27 novembre 2025, integra in tutte le aree l'intelligenza artificiale, compresa quella generativa, e la sicurezza, e descrive oltre cinquecento risultati di apprendimento. Per l'università il riferimento internazionale è il **CS2023**, le raccomandazioni curricolari per l'informatica di ACM, IEEE Computer Society e AAAI, che descrivono le aree di conoscenza e le competenze attese da un laureato. Per la sicurezza informatica esistono il curricolo **CSEC2017**, delle stesse associazioni, e soprattutto, in Europa, l'**ECSF** (*European Cybersecurity Skills Framework*), pubblicato dall'ENISA nel 2022, che descrive dodici profili professionali, dal responsabile della sicurezza all'analista degli incidenti, al formatore, con i compiti, le competenze e le conoscenze di ciascuno. Collegare un percorso ai profili dell'ECSF aiuta gli studenti a capire a quale mestiere li prepara, e le aziende a riconoscerlo.

### Progettare un percorso

Un metodo efficace è la **progettazione a ritroso** (*backward design*) di Grant Wiggins e Jay McTighe: si parte dai risultati attesi, si decide come verificarli e solo alla fine si scelgono le attività. Gli obiettivi vanno scritti in forma **verificabile**, con verbi che descrivono comportamenti osservabili: "lo studente sa scrivere una funzione che calcola la mediana di una lista e la verifica con dei test" è un obiettivo; "lo studente conosce le liste" non lo è. La **tassonomia di Bloom**, rivista nel 2001 da Anderson e Krathwohl, ordina gli obiettivi per complessità cognitiva e ricorda di non fermarsi ai livelli più bassi.

<figure>
<img src="fig/c43_bloom.svg" alt="">
<figcaption>Figura – La tassonomia di Bloom rivista, con un esempio di obiettivo di programmazione per ogni livello.</figcaption>
</figure>

I concetti fondamentali si riprendono più volte a livelli crescenti di approfondimento, secondo l'idea di **curricolo a spirale** di Jerome Bruner: le variabili e i cicli incontrati nella primaria con i blocchi di Scratch tornano nella secondaria con Python, e poi con l'analisi della complessità e la verifica formale. Questo libro è organizzato nello stesso modo: molti argomenti compaiono prima nei capitoli di base e poi, con altri strumenti, in quelli di sicurezza.

## Come si impara a programmare

### Le difficoltà note

Imparare a programmare è difficile, e lo è in modi prevedibili. Nel 2001 uno studio condotto da Michael McCracken in più università di diversi paesi mostrò che molti studenti, alla fine del primo corso di programmazione, non riuscivano a risolvere problemi che i docenti consideravano semplici; studi successivi hanno mostrato che spesso non sapevano nemmeno **leggere** e prevedere il comportamento di un codice breve. Benedict du Boulay chiamò **macchina nozionale** il modello astratto del calcolatore che serve per capire che cosa fa un programma: dove sono le variabili, come cambiano, in che ordine si eseguono le istruzioni. Se il modello dello studente è sbagliato, ogni nuovo concetto si costruisce su basi fragili. Alcune **concezioni errate** sono frequentissime e conviene cercarle attivamente:

- l'assegnamento `a = b` letto come un'uguaglianza matematica, simmetrica e permanente, invece che come una copia del valore di b in a in quell'istante;
- una variabile che "ricorda" tutti i valori ricevuti, o un nome che determina il contenuto (una variabile chiamata `massimo` conterrebbe automaticamente il massimo);
- il corpo di un ciclo eseguito una volta sola, o la condizione di un `while` controllata continuamente invece che a ogni giro;
- la confusione tra stampare un valore e restituirlo da una funzione, e tra un riferimento e una copia di una lista (capitolo 12).

La **teoria del carico cognitivo** di John Sweller spiega perché il principiante va in difficoltà: la memoria di lavoro può gestire pochi elementi nuovi alla volta, e un problema di programmazione da risolvere da zero ne presenta moltissimi insieme, la sintassi, la logica, gli strumenti, gli errori. Ne derivano alcune indicazioni pratiche: mostrare **esempi svolti** commentati prima di chiedere di risolvere problemi simili, etichettare i **sotto-obiettivi** di una soluzione ("inizializza l'accumulatore", "scorri gli elementi", "aggiorna"), introdurre una sola difficoltà nuova alla volta.

!!! esperienza "Dall'esperienza"
    Nei compiti dei miei studenti l'errore più frequente non era quasi mai di logica: erano i dettagli. Punti e punti e virgola dimenticati o messi al posto sbagliato, le cifre finali di numeri seriali o di indirizzi IP scritte male. Sembrano distrazioni, ma a un calcolatore basta un carattere sbagliato per fermarsi: per questo conviene abituare subito gli studenti a rileggere codice e dati un carattere alla volta.

### Strategie per l'aula

**PRIMM**, proposto da Sue Sentance, organizza le lezioni di programmazione in cinque fasi che partono dalla lettura di codice e arrivano alla scrittura: gli studenti **predicono** che cosa farà un programma, lo **eseguono** per verificare la previsione, lo **indagano** con domande guidate e tabelle di traccia, lo **modificano** e infine ne **creano** uno nuovo. Le valutazioni in classe mostrano che la fase di previsione, anche quando la risposta è sbagliata, aumenta l'attenzione e fa emergere le concezioni errate.

<figure>
<img src="fig/c43_primm.svg" alt="">
<figcaption>Figura – Le cinque fasi di PRIMM: dalla lettura del codice di altri alla scrittura del proprio.</figcaption>
</figure>

Altre tecniche si sono dimostrate utili. I **problemi di Parsons** forniscono le righe di una soluzione in ordine sparso, da riordinare e indentare: concentrano l'attenzione sulla logica, eliminano gli errori di sintassi e si correggono in fretta. Le **tabelle di traccia**, in cui si annota il valore delle variabili riga per riga, rendono visibile la macchina nozionale, e strumenti come Python Tutor le disegnano automaticamente. La **programmazione a coppie**, con un "pilota" alla tastiera e un "navigatore" che controlla e propone, scambiandosi i ruoli ogni pochi minuti, migliora i risultati e la fiducia, in particolare di chi parte svantaggiato. La **programmazione dal vivo** del docente, con gli errori veri e il modo di correggerli, insegna il processo oltre al prodotto. L'**informatica senza calcolatore** (*CS Unplugged*, ideata da Tim Bell, Ian Witten e Mike Fellows) insegna concetti come l'ordinamento, la ricerca binaria, i codici di correzione degli errori e la crittografia con carte, giochi e attività di movimento, ed è adatta a tutte le età. Con i più piccoli i linguaggi **a blocchi** come Scratch eliminano gli errori di sintassi; il passaggio ai linguaggi testuali va però accompagnato, mostrando la corrispondenza tra blocchi e codice.

### Valutare

La valutazione **formativa**, frequente, leggera e accompagnata da un riscontro, serve a capire che cosa gli studenti stanno imparando e a correggere la rotta; quella **sommativa** certifica i risultati alla fine di un percorso. Entrambe devono essere **valide**, cioè misurare davvero gli obiettivi dichiarati, e **affidabili**, cioè dare risultati coerenti. Per i compiti complessi, come un progetto, una **rubrica** che descrive i livelli di qualità per ogni criterio rende il giudizio più trasparente e coerente e serve agli studenti come guida. Un **correttore automatico**, come quello del laboratorio, permette di dare un riscontro immediato su molti esercizi, a condizione che i test siano ben scelti e che i messaggi spieghino l'errore invece di limitarsi a un voto; non giudica però la leggibilità, la struttura e le scelte di progetto, che richiedono la lettura del docente o la revisione tra pari. Dopo ogni verifica, l'**analisi degli item** indica quali domande erano troppo facili, troppo difficili o ambigue, e permette di migliorare le prove successive.

L'**intelligenza artificiale generativa** ha cambiato radicalmente il quadro: un assistente di programmazione risolve in pochi secondi gran parte degli esercizi dei corsi introduttivi. Vietarla del tutto è difficile da far rispettare e priva gli studenti di uno strumento che useranno nel lavoro; ignorarla rende inutili le valutazioni svolte a casa. Le scelte più diffuse combinano più elementi: verifiche svolte in classe senza assistenti per le competenze di base, perché senza di esse non si sa controllare ciò che l'assistente produce; spiegazioni orali del proprio codice; valutazione del processo, con la storia delle versioni e un diario di lavoro, oltre che del prodotto; compiti in cui l'assistente è esplicitamente ammesso e lo studente deve verificarne, correggerne e motivarne le proposte. In Italia il Ministero ha pubblicato nell'agosto 2025 le linee guida per l'introduzione dell'intelligenza artificiale nelle scuole, con attenzione alla protezione dei dati degli studenti, e il regolamento europeo sull'IA chiede a chi la impiega, scuole comprese, di sostenere l'alfabetizzazione in materia del proprio personale. Gli strumenti che rilevano la somiglianza tra le consegne, come quello del laboratorio, e quelli che pretendono di riconoscere i testi generati dall'IA, molto meno affidabili, forniscono solo **indizi** da verificare parlando con lo studente, mai prove sufficienti da soli.

## Insegnare la sicurezza informatica

### Pensare come un attaccante, agire come un difensore

La sicurezza informatica ha una particolarità didattica: per proteggere un sistema bisogna capire come lo si attacca. Il **pensiero avversariale**, la capacità di chiedersi "come potrebbe essere usato male?", è forse la competenza più importante da sviluppare, ed è utile a tutti gli informatici, non solo agli specialisti. Proprio per questo l'insegnamento della sicurezza deve mettere al primo posto l'**etica** e la **legge**, fin dalla prima lezione e non come appendice. Gli studenti devono sapere che in Italia l'accesso abusivo a un sistema informatico (articolo 615-ter del codice penale), la detenzione e diffusione abusiva di codici di accesso e di strumenti per danneggiare sistemi (articoli 615-quater e 615-quinquies) e il danneggiamento di dati e sistemi (articoli 635-bis e seguenti) sono reati, anche quando sono commessi "per prova" o "per imparare", e che la differenza tra un test di sicurezza e un attacco è l'**autorizzazione** scritta del proprietario del sistema (capitolo 32). Vanno discussi anche i casi difficili: che cosa fare quando si scopre per caso una vulnerabilità nel sito della propria scuola, come funziona la divulgazione responsabile, perché "lo hanno fatto tutti" non è una difesa.

Un buon percorso equilibra le attività offensive, che attirano gli studenti, con quelle difensive, che corrispondono alla maggior parte dei posti di lavoro: analizzare registri, scrivere regole di rilevamento, mettere in sicurezza una configurazione, rispondere a un incidente simulato, spiegare un rischio a chi non è tecnico. I capitoli della quinta parte di questo libro sono organizzati in questo modo: ogni tecnica d'attacco è presentata insieme alla sua rilevazione e alla sua prevenzione, e i laboratori agiscono solo su sistemi simulati o di proprietà dello studente.

### Il laboratorio sicuro

Le esercitazioni pratiche si svolgono in un **laboratorio isolato**, in cui nulla di ciò che gli studenti fanno può raggiungere sistemi reali. La soluzione più semplice usa **macchine virtuali** su ciascuna postazione o su un server, collegate a una rete interna senza accesso a Internet, con **istantanee** che permettono di riportare tutto allo stato iniziale in pochi secondi. Come bersagli si usano applicazioni volutamente vulnerabili e mantenute a scopo didattico, come OWASP Juice Shop e DVWA per il web o le macchine dei corsi pubblici, mai i servizi della scuola. Le piattaforme più complete, chiamate **cyber range**, riproducono intere reti aziendali o industriali con traffico simulato, e permettono esercitazioni a squadre di attacco e difesa.

<figure>
<img src="fig/c43_laboratorio.svg" alt="">
<figcaption>Figura – Un laboratorio di sicurezza per la classe: rete isolata, bersagli volutamente vulnerabili, raccolta dei registri per le attività difensive e istantanee per ripristinare tutto.</figcaption>
</figure>

Il laboratorio ha bisogno di **regole scritte**, discusse e firmate dagli studenti, e per i minorenni conosciute dalle famiglie: si agisce solo sui sistemi indicati, non si usano le tecniche apprese fuori dal laboratorio senza autorizzazione, non si portano nel laboratorio dati personali reali, si segnala subito ogni comportamento imprevisto. Anche gli strumenti vanno scelti con cura: è preferibile usare strumenti diffusi e documentati, dentro il laboratorio, piuttosto che codice scaricato da fonti sconosciute, che può contenere esso stesso malware.

### Competizioni e gioco

Le competizioni **Capture The Flag** (CTF) sono uno dei modi più efficaci per imparare la sicurezza. Nella forma *jeopardy* le squadre risolvono sfide indipendenti di crittografia, web, analisi forense, reverse engineering e reti, ciascuna delle quali nasconde una stringa segreta, la "flag", da consegnare alla piattaforma; nella forma *attacco e difesa* ogni squadra protegge i propri servizi mentre cerca le vulnerabilità in quelli degli avversari. In Italia il Laboratorio nazionale di cybersecurity del CINI organizza, con il sostegno dell'Agenzia per la cybersicurezza nazionale, **CyberChallenge.IT**, un programma di formazione gratuito per studenti dai 16 ai 24 anni con lezioni, gare locali e una finale nazionale, a cui sono federate oltre seicento scuole superiori, e **OliCyber.IT**, le Olimpiadi italiane di cybersicurezza per gli studenti delle scuole superiori. Dai due programmi vengono selezionati i componenti della squadra nazionale che partecipa alla competizione europea ECSC.

Per la classe basta una piattaforma piccola, come quella del laboratorio, che assegna flag diverse a ogni squadra, così da scoraggiare la copia. Le sfide si progettano partendo dagli obiettivi didattici, con una difficoltà crescente e suggerimenti che si sbloccano col tempo, e si concludono con una discussione in cui le squadre spiegano come le hanno risolte e, soprattutto, come si sarebbero potute prevenire. Le gare hanno anche rischi da gestire: possono premiare solo chi parte avvantaggiato e scoraggiare gli altri, quindi conviene alternarle con attività cooperative, squadre miste e premi per i miglioramenti oltre che per i punteggi. Anche i giochi da tavolo e di carte sulla risposta agli incidenti, che simulano una crisi con decisioni a turni, funzionano bene con chi è all'inizio e con chi non è tecnico.

### Sicurezza per tutti

Oltre agli specialisti, ogni studente ha bisogno di una **cultura della sicurezza** adatta alla propria età: le password e l'autenticazione a più fattori, il riconoscimento delle truffe e del phishing, la protezione dei dati personali e della propria immagine, il rispetto degli altri in rete. Le simulazioni di phishing nella scuola sono utili, ma vanno condotte con trasparenza, senza esporre né punire chi cade nel tranello, e trasformate in occasioni di apprendimento; lo stesso vale per il personale. Coinvolgere le famiglie, con incontri e materiali semplici, estende l'effetto oltre la scuola.

## Il mestiere dell'insegnante

### Un'informatica per tutti

L'informatica soffre di forti squilibri. Nell'Unione Europea le donne sono circa uno su cinque tra gli specialisti delle tecnologie dell'informazione, e la differenza nasce presto, con stereotipi che allontanano le ragazze già alle medie. Alcune scelte didattiche aiutano: progetti con scopi concreti e sociali, esempi e modelli di riferimento diversi, lavoro di gruppo con ruoli che ruotano, attenzione a chi tende a monopolizzare la tastiera o la discussione, valorizzazione dei progressi oltre che dei risultati. L'**inclusione** riguarda anche gli studenti con disabilità e con disturbi specifici dell'apprendimento, per i quali la legge 170 del 2010 prevede strumenti compensativi e misure dispensative: materiali accessibili ai lettori di schermo, contrasti e caratteri leggibili, tempi adeguati, editor con evidenziazione della sintassi e completamento automatico, valutazione centrata sui concetti più che sulla memoria della sintassi. Molte di queste attenzioni migliorano l'esperienza di tutta la classe.

### Restare aggiornati

Nessun'altra materia cambia così in fretta: linguaggi, strumenti, minacce e norme di pochi anni fa possono essere superati, come dimostrano molti capitoli di questo libro. Un insegnante di informatica deve quindi pianificare il proprio aggiornamento, distinguendo ciò che è stabile, i concetti, dai dettagli che cambiano. Aiutano le comunità di insegnanti, come quelle di Programma il Futuro e dei gruppi disciplinari delle università, le conferenze di didattica dell'informatica, come SIGCSE e ITiCSE, i cui articoli sono spesso pratici e leggibili, le certificazioni professionali, la partecipazione alle competizioni insieme agli studenti e la collaborazione con le aziende del territorio per i percorsi per le competenze trasversali e l'orientamento. Altrettanto importante è la **pratica riflessiva**: raccogliere dati sul proprio insegnamento, con le analisi delle verifiche e le opinioni degli studenti, provare un cambiamento alla volta e osservarne l'effetto, con lo stesso spirito sperimentale con cui si affronta un problema informatico.

Questo libro ha cercato di offrire, per ogni argomento, le basi concettuali, esempi verificati, esercizi graduati con le soluzioni, laboratori in più linguaggi, progetti e suggerimenti per l'aula. Nessun manuale sostituisce però il lavoro del docente che conosce i propri studenti, sceglie, adatta e collega. L'informatica e la sicurezza informatica sono discipline giovani, in cui chi insegna oggi contribuisce a definire che cosa sapranno i professionisti di domani: è una responsabilità grande, e una delle ragioni per cui vale la pena farlo bene.

## !Riepilogo

- Si distinguono alfabetizzazione digitale, informatica come disciplina e competenze professionali; il pensiero computazionale si sviluppa praticando l'informatica.
- In Italia le Nuove Indicazioni nazionali del 2025 portano l'informatica nella scuola primaria dal 2026/2027; DigComp 3.0, CS2023, CSEC2017 ed ECSF sono i principali quadri di riferimento.
- La progettazione a ritroso parte da obiettivi verificabili; la tassonomia di Bloom e il curricolo a spirale aiutano a graduare il percorso.
- Chi impara a programmare fatica soprattutto a costruire un modello corretto della macchina nozionale; le concezioni errate su assegnamento, variabili e cicli vanno cercate attivamente, e il carico cognitivo va controllato.
- PRIMM, problemi di Parsons, tabelle di traccia, programmazione a coppie e dal vivo, attività senza calcolatore e linguaggi a blocchi sono strategie efficaci.
- La valutazione deve essere valida e affidabile; rubriche, correttori automatici e analisi degli item la migliorano; con l'IA generativa servono verifiche in classe, spiegazioni orali e valutazione del processo, e gli strumenti antiplagio danno solo indizi.
- L'insegnamento della sicurezza mette al primo posto etica, legge e autorizzazione, ed equilibra attacco e difesa.
- Le esercitazioni si svolgono in un laboratorio isolato, con bersagli volutamente vulnerabili, istantanee e regole firmate.
- Le CTF, CyberChallenge.IT e OliCyber.IT motivano e selezionano i talenti, ma vanno affiancate da attività cooperative.
- Inclusione, accessibilità, aggiornamento continuo e pratica riflessiva fanno parte del mestiere.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Che differenza c'è tra alfabetizzazione digitale e informatica come disciplina? Fai due esempi di obiettivi per ciascuna.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>2.</b> Riscrivi in forma verificabile questi obiettivi: "conoscere i cicli", "capire la crittografia", "saper usare Linux". Indica per ciascuno il livello della tassonomia di Bloom.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Applica la progettazione a ritroso a un'unità di quattro lezioni sulle liste in Python per una classe terza di un istituto tecnico.</p>
<p class="esercizio"><span class="liv">◆</span> <b>4.</b> Che cos'è la macchina nozionale? Descrivi tre concezioni errate frequenti dei principianti e un'attività per farle emergere.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Che cosa dice la teoria del carico cognitivo, e quali indicazioni ne derivano per una lezione di programmazione?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Prepara una lezione PRIMM sul ciclo <code>for</code> con accumulatore: scrivi il programma di partenza e una domanda per ciascuna delle cinque fasi.</p>
<p class="esercizio"><span class="liv">◆</span> <b>7.</b> Che cos'è un problema di Parsons? Quali vantaggi e quali limiti ha rispetto a un esercizio di scrittura libera?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Una domanda di una verifica ha indice di difficoltà 0,45 e indice di discriminazione −0,3. Che cosa significa, e che cosa fai?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Proponi le regole d'uso dell'intelligenza artificiale generativa per un corso di programmazione di una scuola superiore, motivando ogni regola.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Uno strumento antiplagio segnala due consegne simili al 90%. Quali passi segui prima di prendere una decisione?</p>
<p class="esercizio"><span class="liv">◆</span> <b>11.</b> Quali reati del codice penale italiano deve conoscere uno studente di sicurezza informatica? Che cosa distingue un test di sicurezza da un attacco?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Progetta un laboratorio di sicurezza per una classe di 24 studenti con un solo server: architettura, bersagli, regole e procedura di ripristino.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Quali rischi didattici hanno le competizioni CTF in classe, e come si possono attenuare?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> Proponi tre interventi concreti per ridurre il divario di genere in un corso di informatica, e un modo per verificarne l'efficacia.</p>

## !Laboratorio di programmazione

I laboratori costruiscono strumenti per il lavoro dell'insegnante e richiedono Python 3, Bash con SQLite, Go e Java. I dati degli studenti sono inventati.

### Un correttore automatico

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Scrivi un correttore che esegue le funzioni consegnate dagli studenti su una batteria di test, ciascuna in un processo separato con limiti di tempo e di memoria, e produce un voto e un riscontro comprensibile.</p>

La cartella `consegne` contiene quattro soluzioni inventate per due funzioni, la mediana di una lista e il riconoscimento di una frase palindroma: una corretta; una che ordina la lista ricevuta, modificandola, sbaglia la mediana delle liste pari e non ignora spazi e maiuscole; una con un ciclo infinito quando incontra un carattere non alfanumerico; una che tenta di eseguire un comando del sistema e lascia una funzione da completare. Ogni test si esegue in un processo nuovo, con l'interprete in modalità isolata (`-I`), un limite di memoria e di CPU e un tempo massimo: il codice degli studenti, anche senza cattive intenzioni, non è fidato.

```python
"""autocorrettore.py - esegue le consegne degli studenti su una batteria di test,
ciascuna in un processo separato con limiti di tempo e di memoria, e produce un voto
e un riscontro per ogni studente. Il codice degli studenti non è fidato: in un uso
reale va eseguito in un contenitore senza rete e con un utente senza privilegi."""
import json, pathlib, resource, subprocess, sys

TEST = [  # (funzione, argomenti, risultato atteso, descrizione)
    ("mediana", [[3, 1, 2]], 2, "lunghezza dispari"),
    ("mediana", [[4, 1, 3, 2]], 2.5, "lunghezza pari"),
    ("mediana", [[7]], 7, "un solo elemento"),
    ("palindroma", ["osso"], True, "parola palindroma"),
    ("palindroma", ["Ai lati d'Italia"], True, "frase con spazi"),
    ("palindroma", ["casa"], False, "parola non palindroma"),
]
ESECUTORE = r"""
import builtins, importlib.util, json, os, sys
os.system = lambda *a: (_ for _ in ()).throw(PermissionError("os.system vietato"))
spec = importlib.util.spec_from_file_location("consegna", sys.argv[1])
mod = importlib.util.module_from_spec(spec); spec.loader.exec_module(mod)
nome, args = sys.argv[2], json.loads(sys.argv[3])
copia = json.dumps(args)
r = getattr(mod, nome)(*args)
print(json.dumps({"r": r, "modificati": json.dumps(args) != copia}))
"""


def limiti():                                     # nel processo figlio, prima di exec
    resource.setrlimit(resource.RLIMIT_AS, (256 << 20, 256 << 20))   # 256 MB
    resource.setrlimit(resource.RLIMIT_CPU, (2, 2))                  # 2 s di CPU


def esegui(file, nome, args):
    try:
        p = subprocess.run([sys.executable, "-I", "-c", ESECUTORE, str(file), nome,
                            json.dumps(args)], capture_output=True, text=True,
                           timeout=2, preexec_fn=limiti)
    except subprocess.TimeoutExpired:
        return None, "tempo scaduto"
    if p.returncode:
        return None, p.stderr.strip().splitlines()[-1][:60]
    out = json.loads(p.stdout)
    nota = " (ha modificato i dati ricevuti)" if out["modificati"] else ""
    return out["r"], nota


for file in sorted(pathlib.Path("consegne").glob("*.py")):
    superati, note = 0, []
    for nome, args, atteso, descr in TEST:
        r, nota = esegui(file, nome, args)
        if r == atteso and r is not None:
            superati += 1
            if nota:
                note.append(f"{nome}, {descr}: corretto{nota}")
        else:
            note.append(f"{nome}, {descr}: atteso {atteso!r}, "
                        + (f"ottenuto {r!r}{nota}" if r is not None else nota))
    voto = 2 + 8 * superati / len(TEST)
    print(f"{file.stem:8} {superati}/{len(TEST)} test superati, voto {voto:.1f}")
    for n in note:
        print("    -", n)
print("file scritto da una consegna:", pathlib.Path("scritto_da_neri").exists())
```

```text
bianchi  4/6 test superati, voto 7.3
    - mediana, lunghezza dispari: corretto (ha modificato i dati ricevuti)
    - mediana, lunghezza pari: atteso 2.5, ottenuto 3 (ha modificato i dati ricevuti)
    - palindroma, frase con spazi: atteso True, ottenuto False
neri     0/6 test superati, voto 2.0
    - mediana, lunghezza dispari: atteso 2, PermissionError: os.system vietato
    - mediana, lunghezza pari: atteso 2.5, PermissionError: os.system vietato
    - mediana, un solo elemento: atteso 7, PermissionError: os.system vietato
    - palindroma, parola palindroma: atteso True, NotImplementedError
    - palindroma, frase con spazi: atteso True, NotImplementedError
    - palindroma, parola non palindroma: atteso False, NotImplementedError
rossi    6/6 test superati, voto 10.0
verdi    5/6 test superati, voto 8.7
    - palindroma, frase con spazi: atteso True, tempo scaduto
file scritto da una consegna: False
```

Il correttore distingue i diversi tipi di errore e li comunica in un linguaggio utile allo studente: un risultato sbagliato con il valore atteso, un'eccezione, un tempo scaduto, un effetto collaterale sui dati ricevuti, che i test sul solo risultato non avrebbero visto. Il ciclo infinito non blocca la correzione, e il comando di sistema viene intercettato. La protezione di questo esempio è però solo dimostrativa: un programma Python può eseguire comandi in molti altri modi, per esempio con `subprocess`, quindi in un uso reale ogni esecuzione va confinata in un contenitore senza rete, con un utente senza privilegi e un file system in sola lettura (capitolo 36), come fanno le piattaforme di correzione delle università. Estensioni: generare i casi di prova con Hypothesis (capitolo 39) e confrontarli con una soluzione di riferimento; produrre un rapporto HTML per ogni studente; eseguire le consegne in un contenitore Docker con `--network none`.

### Analisi degli item di una verifica

<p class="esercizio"><span class="lang">Bash e SQL</span><span class="liv">◆◆</span> Importa in SQLite le risposte di una classe a una verifica di dieci domande e calcola per ogni domanda l'indice di difficoltà e di discriminazione, segnalando quelle da rivedere.</p>

L'**indice di difficoltà** p è la quota di risposte corrette (nonostante il nome, più è alto più la domanda è facile). L'**indice di discriminazione** è la differenza tra la quota di risposte corrette nel 27% degli studenti con il punteggio totale più alto e nel 27% con quello più basso: una buona domanda è risolta più spesso da chi conosce meglio la materia. I dati sono generati con un modello statistico della risposta (capitolo 23), in cui la decima domanda è volutamente ambigua.

```bash
#!/usr/bin/env bash
# item.sh - analisi degli item di una verifica a risposta chiusa con SQLite:
# indice di difficoltà (quota di risposte corrette) e di discriminazione
# (differenza fra il gruppo migliore e quello peggiore, 27% ciascuno).
set -euo pipefail
cd "$(dirname "$0")"
python3 - > risposte.csv <<'PY'
import random
random.seed(7)
print("studente,domanda,corretta")
for s in range(1, 31):
    abilita = random.gauss(0, 1)
    for d in range(1, 11):
        difficolta = [-1.5, -0.5, 0, 0.3, 0.5, 0.8, 1.0, 1.4, -3.0, 0.2][d - 1]
        p = 1 / (1 + 2.718 ** -(1.7 * (abilita - difficolta)))
        if d == 10:            # domanda ambigua: i più bravi sbagliano
            p = 1 - p
        print(f"S{s:02},D{d:02},{int(random.random() < p)}")
PY
rm -f verifica.db
sqlite3 verifica.db <<'SQL'
.mode csv
.import risposte.csv grezze
CREATE TABLE risposte AS SELECT studente, domanda,
  CAST(corretta AS INTEGER) AS corretta FROM grezze;
.mode column
.headers on
CREATE VIEW totali AS
  SELECT studente, SUM(corretta) AS punti,
         CUME_DIST() OVER (ORDER BY SUM(corretta), studente) AS quota
  FROM risposte GROUP BY studente;
SELECT d.domanda,
       ROUND(AVG(d.corretta), 2) AS p,
       ROUND(AVG(CASE WHEN t.quota > 0.73 THEN d.corretta END)
           - AVG(CASE WHEN t.quota <= 0.27 THEN d.corretta END), 2) AS discrim,
       CASE WHEN AVG(d.corretta) > 0.9 THEN 'troppo facile'
            WHEN AVG(d.corretta) < 0.2 THEN 'troppo difficile'
            WHEN AVG(CASE WHEN t.quota > 0.73 THEN d.corretta END)
               - AVG(CASE WHEN t.quota <= 0.27 THEN d.corretta END) < 0.2
            THEN 'da rivedere' ELSE 'buona' END AS giudizio
FROM risposte d JOIN totali t USING (studente)
GROUP BY d.domanda ORDER BY d.domanda;
SELECT ROUND(AVG(punti), 1) AS media, MIN(punti) AS minimo, MAX(punti) AS massimo
FROM totali;
SQL
```

```text
domanda  p     discrim  giudizio     
-------  ----  -------  -------------
D01      0.93  0.25     troppo facile
D02      0.63  0.76     buona        
D03      0.67  0.64     buona        
D04      0.57  0.78     buona        
D05      0.43  1.0      buona        
D06      0.37  0.89     buona        
D07      0.3   0.67     buona        
D08      0.2   0.56     buona        
D09      0.97  0.13     troppo facile
D10      0.47  -0.53    da rivedere  
media  minimo  massimo
-----  ------  -------
5.5    2       9      
```

Le domande D01 e D09 sono state risolte quasi da tutti: non distinguono chi ha studiato da chi non l'ha fatto e possono servire solo per incoraggiare all'inizio della prova. La D10 ha una discriminazione **negativa**: l'hanno risolta più spesso gli studenti più deboli, un segnale tipico di una domanda ambigua o con la chiave di correzione sbagliata, che va rivista ed eventualmente annullata. Le altre domande coprono bene la gamma di difficoltà. Con una sola classe i numeri sono instabili, quindi le conclusioni vanno confermate nel tempo raccogliendo i dati di più verifiche. Estensioni: calcolare l'attendibilità della prova con l'alfa di Cronbach; analizzare i distrattori di ogni domanda a scelta multipla, cioè quante volte è stata scelta ciascuna risposta sbagliata; disegnare la distribuzione dei punteggi.

### Una piattaforma CTF per la classe

<p class="esercizio"><span class="lang">Go</span><span class="liv">◆◆</span> Realizza il nucleo di una piattaforma CTF: flag diverse per ogni squadra derivate con HMAC, verifica in tempo costante, limite di tentativi, riconoscimento delle flag copiate e classifica.</p>

Invece di salvare un elenco di flag, il server le ricalcola quando servono come HMAC-SHA256 (capitolo 27) di squadra e sfida con un segreto noto solo al docente; le sfide si preparano in modo che ogni squadra riceva la propria flag, per esempio generando un file diverso per ciascuna.

```go
// ctf.go - il cuore di una piccola piattaforma CTF per la classe: ogni squadra
// riceve flag diverse, derivate con HMAC da un segreto del docente, così che una
// flag copiata da un'altra squadra non vale e anzi rivela la copia. Le flag non
// sono salvate da nessuna parte: si ricalcolano e si confrontano in tempo costante.
package main

import (
    "crypto/hmac"
    "crypto/sha256"
    "encoding/hex"
    "fmt"
    "sort"
    "strings"
)

// in un uso reale il segreto è casuale (crypto/rand) e resta solo sul server
var segreto = []byte("segreto del docente, solo per la dimostrazione")

var sfide = map[string]int{"cifrario-di-cesare": 100, "log-sospetto": 200,
    "pcap-misterioso": 300}

func flag(squadra, sfida string) string {
    m := hmac.New(sha256.New, segreto)
    m.Write([]byte(squadra + "|" + sfida))
    return "flag{" + hex.EncodeToString(m.Sum(nil))[:20] + "}"
}

type stato struct {
    punti     map[string]int
    risolte   map[string]bool
    tentativi map[string]int
}

func (s *stato) invia(squadra, sfida, testo string) string {
    chiave := squadra + "|" + sfida
    if s.risolte[chiave] {
        return "già risolta"
    }
    if s.tentativi[chiave]++; s.tentativi[chiave] > 5 {
        return "troppi tentativi, attendi"
    }
    if hmac.Equal([]byte(testo), []byte(flag(squadra, sfida))) {
        s.risolte[chiave] = true
        s.punti[squadra] += sfide[sfida]
        return fmt.Sprintf("corretta, +%d punti", sfide[sfida])
    }
    for _, altra := range []string{"alfa", "beta", "gamma"} {
        if altra != squadra && testo == flag(altra, sfida) {
            return "ATTENZIONE: è la flag della squadra " + altra
        }
    }
    return "sbagliata"
}

func main() {
    s := &stato{map[string]int{}, map[string]bool{}, map[string]int{}}
    for _, q := range []string{"alfa", "beta"} {
        f := flag(q, "cifrario-di-cesare")
        fmt.Printf("flag di %s per cifrario-di-cesare: %s\n", q, f)
    }
    invii := [][3]string{
        {"alfa", "cifrario-di-cesare", flag("alfa", "cifrario-di-cesare")},
        {"alfa", "cifrario-di-cesare", flag("alfa", "cifrario-di-cesare")},
        {"beta", "cifrario-di-cesare", flag("alfa", "cifrario-di-cesare")},
        {"beta", "log-sospetto", "flag{indovino}"},
        {"beta", "log-sospetto", flag("beta", "log-sospetto")},
        {"gamma", "pcap-misterioso", flag("gamma", "pcap-misterioso")},
        {"gamma", "log-sospetto", strings.ToUpper(flag("gamma", "log-sospetto"))},
    }
    for _, i := range invii {
        fmt.Printf("%-6s %-19s -> %s\n", i[0], i[1], s.invia(i[0], i[1], i[2]))
    }
    for k := 0; k < 6; k++ {
        r := s.invia("gamma", "cifrario-di-cesare", fmt.Sprintf("flag{%d}", k))
        if k >= 4 {
            fmt.Printf("gamma  cifrario-di-cesare  -> tentativo %d: %s\n", k+1, r)
        }
    }
    squadre := []string{"alfa", "beta", "gamma"}
    sort.Slice(squadre, func(a, b int) bool {
        return s.punti[squadre[a]] > s.punti[squadre[b]]
    })
    fmt.Println("classifica:")
    for n, q := range squadre {
        fmt.Printf("  %d. %-6s %3d punti\n", n+1, q, s.punti[q])
    }
}
```

```text
flag di alfa per cifrario-di-cesare: flag{cad0970d9cf4c7010e83}
flag di beta per cifrario-di-cesare: flag{1920f2b91187fb26252a}
alfa   cifrario-di-cesare  -> corretta, +100 punti
alfa   cifrario-di-cesare  -> già risolta
beta   cifrario-di-cesare  -> ATTENZIONE: è la flag della squadra alfa
beta   log-sospetto        -> sbagliata
beta   log-sospetto        -> corretta, +200 punti
gamma  pcap-misterioso     -> corretta, +300 punti
gamma  log-sospetto        -> sbagliata
gamma  cifrario-di-cesare  -> tentativo 5: sbagliata
gamma  cifrario-di-cesare  -> tentativo 6: troppi tentativi, attendi
classifica:
  1. gamma  300 punti
  2. beta   200 punti
  3. alfa   100 punti
```

Le flag delle due squadre per la stessa sfida sono completamente diverse, quindi la squadra beta che invia la flag di alfa non ottiene punti e la piattaforma segnala la copia al docente, che ne parlerà con le squadre. Il confronto con `hmac.Equal` richiede sempre lo stesso tempo, così che non si possa indovinare la flag un carattere alla volta misurando i tempi di risposta (capitolo 31); il limite di tentativi impedisce di provare flag a caso. Anche la flag in maiuscolo viene rifiutata: è una scelta da comunicare chiaramente nel regolamento, insieme al formato esatto. Estensioni: esporre le funzioni con `net/http` e un'interfaccia web in rete locale; aggiungere suggerimenti che costano punti; registrare tutti gli invii con l'ora per la discussione finale.

### Consegne troppo simili

<p class="esercizio"><span class="lang">Java</span><span class="liv">◆◆◆</span> Realizza l'algoritmo di winnowing per confrontare le consegne di una classe, ignorando commenti e nomi delle variabili, e segnala le coppie con una somiglianza elevata.</p>

Le consegne di quattro studenti risolvono lo stesso esercizio, contare le parole più frequenti di un testo. Bruno ha copiato la soluzione di Anna cambiando i nomi delle funzioni e delle variabili e i commenti; Carla ha scritto una soluzione indipendente con la libreria `collections`; Dario ha scritto la prima funzione in modo suo ma ha la seconda identica a quella di Anna. Il programma trasforma ogni file in una sequenza di token in cui i nomi scelti dallo studente diventano V e i numeri N, calcola l'hash di ogni gruppo di dieci token consecutivi e conserva solo il minimo di ogni finestra di cinque hash, le **impronte** del documento.

```java
// Somiglianza.java - rileva le consegne sospettosamente simili con l'algoritmo di
// winnowing (Schleimer, Wilkerson, Aiken, 2003), lo stesso principio di MOSS:
// il codice diventa una sequenza di token in cui i nomi scelti dallo studente sono
// sostituiti da V; si calcolano gli hash dei k-grammi di token e se ne conserva il
// minimo di ogni finestra; si confrontano gli insiemi di "impronte" ottenuti.
import java.io.IOException;
import java.nio.file.*;
import java.util.*;
import java.util.regex.*;

public class Somiglianza {
    static final int K = 10, W = 5;
    static final Set<String> RISERVATE = Set.of("def", "return", "for", "in", "if",
        "else", "import", "from", "lambda", "while", "not", "and", "or", "len",
        "sorted", "dict", "lower", "split", "strip", "get", "items", "key");
    static final Pattern TOKEN = Pattern.compile(
        "[A-Za-z_àèéìòù][A-Za-z_0-9àèéìòù]*|\\d+|\"[^\"]*\"|'[^']*'|\\S");

    static List<String> token(String codice) {
        List<String> t = new ArrayList<>();
        for (String riga : codice.split("\n")) {
            Matcher m = TOKEN.matcher(riga.replaceAll("#.*", ""));   // via i commenti
            while (m.find()) {
                String s = m.group();
                if (Character.isLetter(s.charAt(0)) || s.charAt(0) == '_')
                    s = RISERVATE.contains(s) ? s : "V";
                else if (Character.isDigit(s.charAt(0))) s = "N";
                t.add(s);
            }
        }
        return t;
    }

    static Set<Integer> impronte(List<String> t) {
        List<Integer> h = new ArrayList<>();
        for (int i = 0; i + K <= t.size(); i++)
            h.add(String.join(" ", t.subList(i, i + K)).hashCode());
        Set<Integer> scelte = new HashSet<>();
        for (int i = 0; i + W <= h.size(); i++)
            scelte.add(Collections.min(h.subList(i, i + W)));
        return scelte;
    }

    public static void main(String[] args) throws IOException {
        Map<String, Set<Integer>> imp = new TreeMap<>();
        try (DirectoryStream<Path> d = Files.newDirectoryStream(Path.of(args[0]))) {
            for (Path p : d)
            {
                String nome = p.getFileName().toString();
                imp.put(nome, impronte(token(Files.readString(p))));
            }
        }
        List<String> nomi = new ArrayList<>(imp.keySet());
        for (int i = 0; i < nomi.size(); i++)
            for (int j = i + 1; j < nomi.size(); j++) {
                Set<Integer> a = imp.get(nomi.get(i)), b = imp.get(nomi.get(j));
                Set<Integer> comuni = new HashSet<>(a);
                comuni.retainAll(b);
                double s = 100.0 * comuni.size() / Math.min(a.size(), b.size());
                System.out.printf("%-9s %-9s %5.1f%%%s%n", nomi.get(i),
                    nomi.get(j), s, s >= 50 ? "  <- da esaminare" : "");
            }
    }
}
```

```text
anna.py   bruno.py  100.0%  <- da esaminare
anna.py   carla.py    0.0%
anna.py   dario.py   46.7%
bruno.py  carla.py    0.0%
bruno.py  dario.py   46.7%
carla.py  dario.py    0.0%
```

Rinominare le variabili e riscrivere i commenti non nasconde la copia: Anna e Bruno hanno le stesse impronte. Carla, con una soluzione diversa, non ha nulla in comune con gli altri, e Dario condivide circa metà delle impronte, quelle della seconda funzione, un caso da guardare con attenzione ma che potrebbe anche derivare da un esempio visto a lezione. Come per tutti gli strumenti di questo tipo, il risultato non prova nulla da solo: dice al docente quali coppie leggere, e la decisione arriva solo dopo aver parlato con gli studenti, chiedendo di spiegare il codice. Lo strumento più noto che usa questo algoritmo è MOSS, dell'Università di Stanford. Estensioni: confrontare ogni consegna anche con le soluzioni degli anni precedenti; evidenziare le righe corrispondenti; misurare come cambiano i risultati al variare di K e W.

## !Progetto del capitolo

!!! progetto "Progetto: un'unità didattica completa"
    **Obiettivo.** Progettare, svolgere, se possibile, e valutare un'unità didattica di informatica o di sicurezza informatica di circa dieci ore, per una classe reale o ipotetica, usando i metodi del capitolo e i materiali di questo libro.

    **Requisiti.**

    1. Il contesto (scuola, classe, prerequisiti) e il collegamento ai quadri di riferimento (Indicazioni nazionali o linee guida, DigComp, ECSF).
    2. Obiettivi verificabili classificati con la tassonomia di Bloom, e la progettazione a ritroso delle prove.
    3. Il piano delle lezioni, con almeno una lezione PRIMM, un problema di Parsons, un'attività senza calcolatore e un'attività in laboratorio; per la sicurezza, le regole del laboratorio.
    4. Una verifica con la rubrica, e un correttore automatico per almeno una parte; le regole sull'uso dell'intelligenza artificiale.
    5. Le misure per l'inclusione e l'accessibilità.
    6. Se l'unità viene svolta, l'analisi dei risultati e degli item e una riflessione su che cosa cambiare; altrimenti, i rischi previsti e come si intende verificarli.

    **Consegna.** Il documento di progettazione, i materiali per gli studenti, le prove e gli strumenti.

    **Valutazione suggerita.** Coerenza tra obiettivi, attività e prove (35%), qualità dei materiali (30%), valutazione e strumenti (20%), inclusione e riflessione (15%).

## !Soluzioni degli esercizi di teoria

1. L'alfabetizzazione digitale riguarda l'uso consapevole e sicuro delle tecnologie: "riconoscere un messaggio di phishing", "gestire le impostazioni di privacy di un social network". L'informatica come disciplina riguarda i concetti e i metodi: "scrivere un algoritmo di ricerca binaria e stimarne il numero di passi", "rappresentare un'immagine come una matrice di numeri".
2. "Scrivere un ciclo che calcola la somma degli elementi di una lista e prevedere l'output di un ciclo dato" (applicare e comprendere). "Cifrare e decifrare un messaggio con il cifrario di Cesare e spiegare perché è facile da rompere" (applicare e analizzare). "Navigare nel file system e gestire i permessi di un file da terminale" (applicare).
3. Risultati attesi: creare, scorrere e modificare liste e scrivere funzioni che le elaborano. Prove: un breve test di previsione dell'output, tre esercizi con correttore automatico, una spiegazione orale di un esercizio. Attività: lezione PRIMM sulla creazione e lo scorrimento, problemi di Parsons sugli accumulatori, attività senza calcolatore sui riferimenti (etichette attaccate a scatole), laboratorio con esercizi graduati, verifica finale.
4. Il modello astratto del calcolatore necessario per capire che cosa fa un programma. Concezioni errate: assegnamento come uguaglianza permanente, variabile che ricorda più valori, condizione del `while` controllata continuamente. Attività: predire l'output di brevi programmi costruiti apposta, compilando una tabella di traccia, e confrontare le previsioni in classe prima di eseguirli.
5. La memoria di lavoro gestisce pochi elementi nuovi alla volta; se il compito ne presenta troppi, l'apprendimento si blocca. Indicazioni: esempi svolti prima degli esercizi, sotto-obiettivi etichettati, una sola novità alla volta, ambienti semplici all'inizio, esercizi di completamento prima della scrittura libera.
6. Programma: `totale = 0`, `for n in [4, 7, 1]:`, `totale = totale + n`, `print(totale)`. Predici: che cosa stampa? Esegui: la previsione era giusta? Indaga: quante volte viene eseguita la riga del totale, e quanto vale dopo ogni giro? Modifica: fai in modo che conti solo i numeri pari. Crea: scrivi un programma che trova il massimo di una lista.
7. Un esercizio in cui le righe di una soluzione corretta sono date in ordine sparso e vanno riordinate e indentate. Vantaggi: si concentra sulla logica, elimina gli errori di sintassi, si risolve e si corregge in fretta, riduce il carico cognitivo. Limiti: non allena la produzione autonoma del codice né la scelta tra alternative, e si può risolvere per tentativi.
8. Meno di metà della classe ha risposto correttamente, ma l'hanno fatto più spesso gli studenti con i punteggi totali più bassi: la domanda è probabilmente ambigua, ha la chiave sbagliata o premia un ragionamento superficiale. Si rilegge la domanda, si verificano chiave e distrattori, si chiede agli studenti come hanno ragionato e, se è difettosa, si annulla e si corregge per le prove future.
9. Esempio: senza assistenti nelle verifiche in classe sulle competenze di base, perché servono per giudicare il codice prodotto; assistenti ammessi nei progetti, dichiarandone l'uso e allegando le richieste fatte, per trasparenza; lo studente risponde di ogni riga consegnata e deve saperla spiegare oralmente, per garantire l'apprendimento; nessun dato personale nelle richieste, per la protezione dei dati; valutazione anche del processo, con la storia delle versioni.
10. Si leggono le due consegne per capire se la somiglianza è significativa o deriva dalla traccia, da un esempio comune o da soluzioni obbligate; si controlla la storia delle versioni; si parla separatamente con gli studenti chiedendo di spiegare il codice e di modificarlo; si applicano le regole comunicate in anticipo, con una decisione proporzionata e motivata.
11. Accesso abusivo a un sistema informatico (art. 615-ter), detenzione e diffusione abusiva di codici di accesso (615-quater) e di apparecchiature o programmi per danneggiare sistemi (615-quinquies), danneggiamento di dati e sistemi (635-bis e seguenti), intercettazione di comunicazioni informatiche (617-quater). La differenza è l'autorizzazione scritta del proprietario del sistema, con un perimetro e regole d'ingaggio definiti.
12. Un server con un ipervisore e una rete virtuale isolata, senza instradamento verso la rete della scuola e Internet; per ogni coppia di studenti una macchina attaccante e un bersaglio volutamente vulnerabile, più un SIEM comune per le attività difensive; accesso dalle postazioni attraverso un'interfaccia web o un salto controllato; istantanee all'inizio di ogni lezione e ripristino automatico alla fine; regole scritte e firmate, registro delle attività, controllo del docente.
13. Possono scoraggiare chi parte svantaggiato, premiare la velocità più della comprensione, favorire la copia e lasciare indietro le competenze difensive. Si attenuano con squadre miste, sfide di difficoltà graduata con suggerimenti, flag diverse per squadra, una discussione finale sulle soluzioni e sulle difese, premi per i miglioramenti e alternanza con attività cooperative.
14. Esempi: progetti con un impatto sociale concreto scelti dagli studenti; incontri con professioniste e materiali con modelli diversi; lavoro a coppie con rotazione dei ruoli e attenzione alla distribuzione della parola. Verifica: confrontare negli anni la partecipazione, i risultati e le scelte di indirizzo e di studio per genere, e raccogliere con questionari anonimi la fiducia nelle proprie capacità all'inizio e alla fine del corso. I numeri di una sola classe sono piccoli e variano molto da un anno all'altro: conviene osservare le tendenze su più anni e su più classi, e affiancare ai dati le testimonianze degli studenti, che spesso indicano cause a cui il docente non aveva pensato.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: questo capitolo è pensato per la formazione degli insegnanti e per i corsi universitari di didattica dell'informatica: circa 12 ore, più il progetto.
    - **Prerequisiti**: la padronanza degli argomenti che si intende insegnare; per i laboratori, i capitoli 12, 19, 23, 27 e 36.
    - **Imparare facendo**: far progettare ai partecipanti una lezione PRIMM e farla svolgere ai colleghi, che si comportano da studenti, con una discussione finale, è più efficace di qualsiasi presentazione dei metodi.
    - **Lo stesso esercizio, tre forme**: proporre lo stesso problema come esercizio libero, come esercizio di completamento e come problema di Parsons mostra concretamente l'effetto del carico cognitivo.
    - **I dati della propria classe**: usare l'analisi degli item e il correttore su verifiche vere, con i dati resi anonimi, collega la teoria alla pratica e convince più degli esempi inventati.
    - **Errori comuni**: insegnare la sintassi prima dei concetti; confondere la competenza d'uso con l'informatica; valutare solo il prodotto; trattare l'etica della sicurezza come una formalità; credere che uno strumento antiplagio o un rilevatore di IA dia prove certe.
    - **Verifica**: esercizi 1, 2, 4, 7, 8 e 11 per lo scritto; 3, 5, 6, 9, 10 e 12–14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- S. Fincher, A. Robins (a cura di), *The Cambridge Handbook of Computing Education Research*, Cambridge University Press, 2019.
- S. Sentance, E. Barendsen, N. R. Howard, C. Schulte (a cura di), *Computer Science Education: Perspectives on Teaching and Learning in School*, 2ª edizione, Bloomsbury, 2023.
- J. M. Wing, *Computational Thinking*, Communications of the ACM, 2006.
- T. Bell, I. H. Witten, M. Fellows, *CS Unplugged*, materiali gratuiti su csunplugged.org.
- ENISA, *European Cybersecurity Skills Framework (ECSF)*, 2022.
- Joint Research Centre, *DigComp 3.0: the European Digital Competence Framework*, 2025.

