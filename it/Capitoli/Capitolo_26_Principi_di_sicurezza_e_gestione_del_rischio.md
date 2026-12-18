<p class="lead">Le parti precedenti del libro hanno incontrato la sicurezza a ogni passo: i buffer overflow del C, l'iniezione SQL, l'XSS, le race condition, gli attacchi ai modelli di apprendimento automatico. Questa parte la mette al centro. Il primo capitolo non riguarda una tecnologia, ma il modo di ragionare che le tiene insieme: che cosa significa che un sistema è sicuro, chi lo attacca e perché, quali principi guidano la progettazione di sistemi difficili da violare, come si individuano le minacce prima che si concretizzino e, soprattutto, come si decide dove investire, dato che le risorse sono sempre limitate e la sicurezza perfetta non esiste. La sicurezza informatica è prima di tutto gestione del rischio: una disciplina che unisce tecnica, economia, organizzazione e psicologia.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - definire le proprietà di sicurezza e i concetti di asset, minaccia, vulnerabilità e rischio;
    - riconoscere gli attori delle minacce e le loro motivazioni;
    - applicare i principi di progettazione sicura, dalla difesa in profondità allo zero trust;
    - modellare le minacce di un sistema con i diagrammi dei flussi, STRIDE e gli alberi d'attacco;
    - valutare il rischio in modo qualitativo e quantitativo e sceglierne il trattamento;
    - orientarti tra i tipi di controllo e i framework ISO/IEC 27001, NIST CSF 2.0 e CIS Controls;
    - dare la priorità alle vulnerabilità con CVSS, EPSS e il catalogo KEV;
    - descrivere il ruolo del fattore umano e pianificare la continuità operativa con RPO e RTO.

## La sicurezza delle informazioni

### Che cosa significa sicuro

Un sistema non è sicuro in assoluto, ma rispetto a qualcosa: a certe proprietà che si vogliono garantire, contro certi avversari, con un certo livello di fiducia. Le tre proprietà fondamentali, note con l'acronimo **CIA** (*Confidentiality, Integrity, Availability*), sono:

- **riservatezza**: le informazioni sono accessibili solo a chi è autorizzato. La violano l'intercettazione del traffico, il furto di un database, un portatile perso senza cifratura, ma anche un documento condiviso per errore con un link pubblico;
- **integrità**: le informazioni e i sistemi non vengono modificati in modo non autorizzato o non rilevato. La violano la manomissione di un voto nel registro elettronico, un malware che altera un programma, un bonifico con l'IBAN cambiato;
- **disponibilità**: le informazioni e i servizi sono accessibili quando servono. La violano un attacco DDoS, un ransomware che cifra i server, ma anche un guasto, un incendio o un errore di configurazione.

<figure>
<img src="fig/c26_cia.svg" alt="">
<figcaption>Figura – La triade della sicurezza: riservatezza, integrità e disponibilità delle informazioni e dei servizi, con alcuni attacchi tipici che violano ciascuna proprietà.</figcaption>
</figure>

Alla triade si aggiungono spesso altre proprietà. L'**autenticità** garantisce che un'informazione o un interlocutore siano davvero ciò che dichiarano di essere: un messaggio viene dalla banca, il server è quello del registro elettronico. Il **non ripudio** impedisce a chi ha compiuto un'azione di negarla in seguito, ed è il fondamento giuridico della firma digitale (capitolo 27). La **responsabilità** (*accountability*) richiede che ogni azione sia attribuibile a chi l'ha compiuta, il che presuppone identità individuali e registri affidabili (capitolo 28). La **privacy**, infine, è una proprietà diversa dalla riservatezza: riguarda il diritto delle persone di controllare i propri dati personali, e un sistema perfettamente riservato può violarla raccogliendo più dati del necessario o usandoli per scopi diversi da quelli dichiarati (capitolo 38).

Le proprietà sono spesso in tensione tra loro. Cifrare tutti i dati aumenta la riservatezza ma, se la chiave va persa, distrugge la disponibilità; bloccare un account dopo tre tentativi falliti protegge dalla forza bruta ma permette a chiunque di bloccare l'account di un altro; un registro dettagliato di ogni azione favorisce la responsabilità ma raccoglie dati personali. Ogni decisione di sicurezza è un compromesso, e va presa sapendo che cosa si guadagna e che cosa si perde.

!!! esperienza "Dall'esperienza"
    Una domanda che i miei studenti mi facevano spesso era: perché non esiste ancora un modo per bloccare completamente questi attacchi? La risposta onesta è che la sicurezza perfetta non esiste, per i motivi spiegati in questo capitolo. Ma rispondevo anche un'altra cosa: se nessuno ci è ancora riuscito, provaci tu, perché saresti il primo.


### Asset, minacce, vulnerabilità e rischio

Il vocabolario della sicurezza ruota attorno a pochi concetti, definiti con precisione dalle norme internazionali (in particolare la ISO/IEC 27000).

- Un **asset** è qualsiasi cosa abbia valore per l'organizzazione: dati (i voti, le cartelle cliniche, il codice sorgente), sistemi, servizi, persone e competenze, ma anche beni immateriali come la reputazione e la fiducia degli utenti.
- Una **minaccia** è una possibile causa di un incidente: un attaccante, un malware, un dipendente distratto, un'alluvione. Le minacce possono essere intenzionali o accidentali, interne o esterne.
- Una **vulnerabilità** è una debolezza che una minaccia può sfruttare: un errore nel software, una password debole, una porta esposta senza motivo, un processo che non verifica i cambi di IBAN, un server senza copia di riserva.
- Il **rischio** è la combinazione della probabilità che una minaccia sfrutti una vulnerabilità e dell'impatto che ne deriverebbe sugli asset. In forma semplificata: rischio = probabilità × impatto.
- Un **controllo** (o contromisura) è qualsiasi misura che modifica il rischio, riducendo la probabilità dell'evento o il suo impatto.

<figure>
<img src="fig/c26_rischio.svg" alt="">
<figcaption>Figura – Il modello del rischio: una minaccia sfrutta una vulnerabilità e produce un evento, con una certa probabilità; l'evento ha un impatto sugli asset. I controlli preventivi riducono la probabilità, quelli di rilevazione e correttivi ne limitano le conseguenze.</figcaption>
</figure>

Il modello chiarisce un punto importante: una vulnerabilità senza minaccia, o una minaccia senza vulnerabilità, non producono rischio. Un server con una falla nota, isolato in una rete senza accessi esterni, è meno urgente da correggere dello stesso server esposto su Internet; una password debole su un account senza privilegi è meno grave della stessa password sull'account dell'amministratore. Per questo la sicurezza non si misura contando le vulnerabilità, ma valutando i rischi.

### Chi attacca e perché

Gli attori delle minacce (*threat actor*) differiscono per motivazioni, risorse e pazienza, e capire chi potrebbe essere interessato ai propri asset è il primo passo per difenderli in modo proporzionato.

| Attore | Motivazione | Risorse e tecniche tipiche |
|---|---|---|
| criminalità informatica | guadagno economico | ransomware, frodi, furto e rivendita di dati; organizzazione industriale |
| gruppi sponsorizzati da stati | spionaggio, sabotaggio, influenza | attacchi mirati e persistenti (APT), vulnerabilità zero-day, catena di fornitura |
| hacktivisti | cause politiche o ideologiche | DDoS, defacement, divulgazione di documenti |
| minacce interne (*insider*) | denaro, rancore, ideologia, errore | accesso legittimo, conoscenza dei processi |
| dilettanti (*script kiddie*) | curiosità, notorietà | strumenti pronti, attacchi opportunistici |

La criminalità informatica è oggi un'economia specializzata, con una divisione del lavoro simile a quella di un'industria. Gli *initial access broker* violano le reti e vendono gli accessi; gli sviluppatori di ransomware offrono il proprio software in affitto agli affiliati (*ransomware as a service*), trattenendo una percentuale dei riscatti; altri gruppi gestiscono il riciclaggio dei pagamenti, i servizi di negoziazione e i siti su cui pubblicare i dati delle vittime che non pagano (la cosiddetta **doppia estorsione**). Questa specializzazione abbassa la competenza necessaria per attaccare e spiega perché le piccole e medie imprese, le scuole e i comuni siano bersagli frequenti: non sono scelti, sono semplicemente raggiungibili.

I dati confermano la tendenza. Il rapporto ENISA sulle minacce del 2025, che ha analizzato 4875 incidenti avvenuti nell'Unione Europea tra il luglio 2024 e il giugno 2025, indica il phishing come vettore iniziale di circa il 60% delle intrusioni e lo sfruttamento di vulnerabilità come il secondo, con il 21%; il ransomware resta la minaccia con l'impatto maggiore, mentre i DDoS degli hacktivisti sono gli incidenti più numerosi. Il Rapporto Clusit italiano ha contato nel mondo 4911 incidenti gravi nel solo primo semestre del 2026, il 71% in più rispetto allo stesso periodo dell'anno precedente, di cui circa il 5% in Italia.

!!! storia "L'economia della sicurezza"
    Nel 2001 Ross Anderson, dell'Università di Cambridge, pubblicò l'articolo "Why Information Security is Hard: An Economic Perspective", che fondò un nuovo campo di studi. La sua tesi è che molti fallimenti della sicurezza non dipendono dalla tecnica, ma da incentivi sbagliati: chi produce il software non paga i danni delle sue vulnerabilità, chi gestisce un sistema protegge i propri interessi e non quelli degli utenti, e il mercato premia chi arriva per primo, non chi arriva sicuro. Da questa analisi derivano molte normative recenti, come il Cyber Resilience Act europeo, che rende i produttori responsabili della sicurezza dei prodotti digitali per tutta la loro vita (capitolo 38). Anderson descrisse anche il **dilemma del difensore**: chi difende deve proteggere tutto, sempre; chi attacca deve trovare un solo punto debole, una sola volta.

## Principi di progettazione sicura

### I principi di Saltzer e Schroeder

Nel 1975 Jerome Saltzer e Michael Schroeder, del MIT, pubblicarono l'articolo "The Protection of Information in Computer Systems", in cui enunciavano otto principi di progettazione dei meccanismi di protezione. A cinquant'anni di distanza sono ancora il riferimento della disciplina, e quasi ogni vulnerabilità studiata nei capitoli precedenti si può ricondurre alla violazione di uno di essi.

| Principio | Significato | Esempio di violazione |
|---|---|---|
| economia del meccanismo | il meccanismo deve essere il più semplice e piccolo possibile, per poterlo verificare | un protocollo con decine di opzioni rarissime, ciascuna con il proprio codice |
| impostazioni sicure per difetto | in assenza di una decisione esplicita, l'accesso è negato | un database installato senza password e aperto su Internet |
| mediazione completa | ogni accesso a ogni oggetto va controllato, ogni volta | un'API che verifica i permessi solo nella pagina, non nella richiesta |
| progettazione aperta | la sicurezza non deve dipendere dalla segretezza del progetto | un algoritmo di cifratura "segreto" scritto in proprio |
| separazione dei privilegi | le operazioni critiche richiedono più condizioni indipendenti | un bonifico che basta autorizzare con una sola password |
| minimo privilegio | ogni programma e utente ha solo i permessi indispensabili | un servizio web eseguito come root |
| minimo meccanismo comune | ridurre i meccanismi condivisi tra utenti diversi | una cartella temporanea comune in cui tutti possono scrivere |
| accettabilità psicologica | la sicurezza deve essere facile da usare correttamente | regole sulle password così complicate che gli utenti le scrivono su un foglio |

Il principio della **progettazione aperta** riprende quello formulato dal crittografo Auguste Kerckhoffs nel 1883: un sistema crittografico deve restare sicuro anche se tutto, tranne la chiave, è noto al nemico (capitolo 27). Il suo opposto, la **sicurezza attraverso l'oscurità**, non è inutile come livello aggiuntivo (non pubblicare la versione del server rallenta un attaccante), ma non può mai essere l'unica difesa: i segreti di progetto si scoprono con il reverse engineering, le fughe di notizie e la decompilazione, come il capitolo 16 ha mostrato per gli assembly .NET.

Il **minimo privilegio** è probabilmente il principio più importante nella pratica, perché limita i danni di qualunque compromissione: un attaccante che controlla un processo ottiene esattamente i suoi permessi. Si applica a utenti, servizi, chiavi delle API, ruoli del cloud, permessi delle app mobili e privilegi del database, e va rivisto periodicamente, perché i permessi tendono ad accumularsi nel tempo (*privilege creep*).

### Difesa in profondità e superficie d'attacco

Nessun controllo è infallibile. La **difesa in profondità** (*defense in depth*), un concetto di origine militare, consiste nel disporre più livelli di controlli indipendenti, in modo che il fallimento di uno non comprometta l'intero sistema. Il capitolo 17 ne ha mostrato un esempio concreto: un XSS sfuggito alla revisione del codice non diventa sfruttabile grazie alla Content Security Policy.

| Livello | Controlli tipici |
|---|---|
| governo e persone | politiche, formazione, verifiche sui fornitori, procedure di approvazione |
| fisico | accesso ai locali, videosorveglianza, protezione dei dispositivi |
| perimetro e rete | firewall, segmentazione, VPN, filtri della posta e del web (capitolo 29) |
| sistemi | aggiornamenti, rafforzamento della configurazione, EDR (capitolo 33) |
| applicazioni | sviluppo sicuro, validazione degli input, autorizzazione su ogni richiesta (capitolo 30) |
| dati | cifratura, controllo degli accessi, backup, minimizzazione |
| rilevazione e risposta | registri centralizzati, monitoraggio, piani di risposta agli incidenti |

I livelli devono essere davvero indipendenti: due firewall dello stesso produttore con la stessa configurazione cadono insieme davanti alla stessa vulnerabilità, e tre controlli che dipendono tutti dalla stessa password dell'amministratore sono, di fatto, uno solo.

La **superficie d'attacco** è l'insieme dei punti attraverso cui un attaccante può interagire con un sistema: porte di rete aperte, interfacce web, API, input accettati, account, dipendenze software, persone raggiungibili per telefono. Ridurla è una delle misure più efficaci e meno costose: disattivare i servizi inutili, rimuovere il software non usato, chiudere le porte non necessarie, eliminare gli account dei dipendenti che hanno lasciato l'organizzazione. Ciò che non esiste non si può attaccare.

### Zero trust e sicurezza fin dalla progettazione

Il modello tradizionale di sicurezza delle reti aziendali era il **castello con il fossato**: un perimetro difeso da firewall, all'interno del quale tutto era considerato fidato. Il modello è entrato in crisi con il lavoro da remoto, il cloud, i dispositivi personali e, soprattutto, con l'osservazione che quasi tutti gli attacchi gravi, una volta superato il perimetro con un phishing o una VPN vulnerabile, si muovono liberamente all'interno (il **movimento laterale**, capitolo 35).

Lo **zero trust**, termine introdotto da John Kindervag di Forrester nel 2010 e formalizzato dal NIST nella pubblicazione SP 800-207 del 2020, parte dal presupposto opposto: nessuna richiesta è fidata per il solo fatto di provenire dalla rete interna. Ogni accesso a ogni risorsa viene autorizzato singolarmente, in base all'identità verificata dell'utente, allo stato del dispositivo, al contesto e alla sensibilità della risorsa, e con il minimo privilegio. È la mediazione completa di Saltzer e Schroeder applicata alle reti. Google ne fu tra i primi adottanti con il progetto BeyondCorp, avviato dopo l'attacco Aurora del 2009, che eliminò la VPN aziendale per gli accessi alle applicazioni interne.

Accanto a questi principi si è affermata l'idea della **sicurezza fin dalla progettazione e per impostazione predefinita** (*secure by design, secure by default*): la sicurezza non si aggiunge alla fine, ma si considera dai requisiti, e i prodotti devono essere sicuri appena installati, senza richiedere all'utente configurazioni esperte. Dal 2023 l'agenzia statunitense CISA, insieme alle agenzie di molti altri paesi, ne ha fatto il centro della propria strategia verso i produttori, chiedendo per esempio di eliminare le password predefinite e intere classi di vulnerabilità, come gli errori di memoria con i linguaggi sicuri (capitolo 11). Lo stesso principio, applicato ai dati personali, è la *privacy by design* del GDPR (capitolo 38).

## Modellare le minacce

### Le quattro domande

La **modellazione delle minacce** (*threat modeling*) è l'analisi sistematica di un sistema per individuare che cosa potrebbe andare storto, quando costa ancora poco intervenire: un difetto di progettazione scoperto su una lavagna si corregge con un pennarello, lo stesso difetto scoperto in produzione può richiedere mesi. Adam Shostack, che ne ha guidato lo sviluppo in Microsoft, la riassume in quattro domande:

1. **Su che cosa stiamo lavorando?** Si costruisce un modello del sistema, di solito un diagramma dei flussi di dati.
2. **Che cosa può andare storto?** Si individuano le minacce, con l'aiuto di schemi come STRIDE o degli alberi d'attacco.
3. **Che cosa facciamo al riguardo?** Per ogni minaccia si decide un trattamento: mitigarla, eliminarla cambiando il progetto, trasferirla o accettarla.
4. **Abbiamo fatto un buon lavoro?** Si verifica che il modello sia completo, che le mitigazioni siano state realizzate e che siano efficaci.

Il **diagramma dei flussi di dati** (DFD) rappresenta il sistema con quattro tipi di elementi: le **entità esterne** (utenti, sistemi di altri), i **processi** (il codice che elabora i dati), gli **archivi** (database, file, code) e i **flussi** di dati tra di essi. L'elemento più importante sono i **confini di fiducia** (*trust boundary*): le linee che separano zone con livelli di fiducia diversi, come Internet e la DMZ, un browser e un server, un'applicazione e un servizio di un fornitore. Quasi tutte le minacce si concentrano sui flussi che attraversano questi confini, perché lì un dato passa da chi non controlliamo a chi controlliamo.

<figure>
<img src="fig/c26_dfd.svg" alt="">
<figcaption>Figura – Il diagramma dei flussi di dati di un registro elettronico, usato nel laboratorio del capitolo: quattro zone di fiducia, due processi, due archivi e tre entità esterne. Cinque dei sette flussi attraversano un confine di fiducia.</figcaption>
</figure>

### STRIDE

**STRIDE**, ideato nel 1999 da Loren Kohnfelder e Praerit Garg in Microsoft, è un elenco mnemonico di sei categorie di minacce, ciascuna delle quali viola una proprietà di sicurezza:

| Categoria | Minaccia | Proprietà violata | Esempio nel registro elettronico |
|---|---|---|---|
| **S**poofing | falsificazione dell'identità | autenticità | uno studente accede con la password rubata di un docente |
| **T**ampering | manomissione | integrità | un voto modificato nella richiesta HTTP o nel database |
| **R**epudiation | ripudio | non ripudio | un docente nega di aver cambiato un voto e non ci sono registri |
| **I**nformation disclosure | divulgazione | riservatezza | le pagelle di tutti leggibili cambiando un numero nell'URL |
| **D**enial of service | negazione del servizio | disponibilità | il registro irraggiungibile durante gli scrutini |
| **E**levation of privilege | elevazione dei privilegi | autorizzazione | un genitore che ottiene le funzioni del docente |

Nella variante **STRIDE per elemento** si applicano a ciascun tipo di elemento del diagramma solo le categorie pertinenti: a un'entità esterna la falsificazione e il ripudio, a un flusso la manomissione, la divulgazione e la negazione del servizio, a un processo tutte e sei. Il metodo è sistematico e si presta all'automazione, come mostra il laboratorio, ma produce molte minacce: il valore sta nella discussione che segue, in cui chi conosce il sistema decide quali sono realistiche e come trattarle. Per i rischi specifici della privacy esiste un metodo analogo, **LINDDUN**, sviluppato all'Università di Lovanio.

### Alberi d'attacco e catene di attacco

Gli **alberi d'attacco**, resi popolari da Bruce Schneier nel 1999, descrivono gli obiettivi di un attaccante dal punto di vista dell'attaccante stesso. La radice è l'obiettivo finale; i figli di ogni nodo sono i modi alternativi (nodi OR) o i passi tutti necessari (nodi AND) per raggiungerlo. Alle foglie si possono assegnare costi, probabilità, competenze richieste o rischio di essere scoperti, e calcolare per ogni nodo il valore più favorevole all'attaccante: il ramo più economico indica dove la difesa è più debole.

<figure>
<img src="fig/c26_albero.svg" alt="">
<figcaption>Figura – Un albero d'attacco con l'obiettivo di leggere la posta della segreteria. I nodi alternativi (OR) mostrano strade diverse; i costi stimati delle foglie indicano che, con la MFA attiva, le strade più economiche passano ancora dalle persone.</figcaption>
</figure>

Mentre gli alberi descrivono le alternative, le **catene di attacco** descrivono la sequenza temporale delle fasi di un'intrusione. La *Cyber Kill Chain* pubblicata da Lockheed Martin nel 2011 ne individua sette: ricognizione, preparazione dell'arma, consegna, sfruttamento, installazione, comando e controllo, azioni sugli obiettivi. L'idea chiave è che il difensore vince interrompendo la catena in un punto qualsiasi, e che conviene farlo il prima possibile. Il framework **MITRE ATT&CK**, che cataloga centinaia di tattiche e tecniche osservate in attacchi reali, ne è l'evoluzione dettagliata ed è lo strumento quotidiano dei SOC (capitolo 33).

## La gestione del rischio

### Il processo

La gestione del rischio è un processo continuo, descritto dalla norma ISO 31000 per qualsiasi tipo di rischio e dalla ISO/IEC 27005:2022 e dalla pubblicazione NIST SP 800-30 per la sicurezza delle informazioni. Le fasi sono le stesse in tutti i riferimenti:

1. **definizione del contesto**: obiettivi dell'organizzazione, perimetro dell'analisi, obblighi legali, **propensione al rischio** (*risk appetite*), cioè il livello di rischio che la direzione è disposta ad accettare per raggiungere i propri obiettivi;
2. **identificazione**: inventario degli asset, delle minacce, delle vulnerabilità e degli scenari di rischio;
3. **analisi**: stima della probabilità e dell'impatto di ciascuno scenario;
4. **ponderazione**: confronto dei rischi con i criteri di accettazione e definizione delle priorità;
5. **trattamento**: scelta e realizzazione dei controlli;
6. **monitoraggio e riesame**: i rischi cambiano con le minacce, con i sistemi e con l'organizzazione, e l'analisi va ripetuta periodicamente e a ogni cambiamento importante.

Il processo è accompagnato dalla **comunicazione**: il rischio è una decisione della direzione, non del reparto informatico, e va espresso in termini comprensibili a chi deve decidere, cioè in termini di obiettivi, denaro e conseguenze, non di porte e protocolli.

### Analisi qualitativa

Il metodo più diffuso è la **matrice del rischio**: probabilità e impatto si valutano su scale ordinali di cinque livelli, definiti in modo il più possibile concreto ("quasi certa: più di una volta all'anno"; "grave: interruzione del servizio per più di una settimana o violazione dei dati di tutti gli studenti"), e il rischio si ottiene dal loro prodotto o da una tabella. I colori della matrice indicano i livelli che richiedono un trattamento.

| Livello | Probabilità | Impatto |
|---|---|---|
| 1 | rara: meno di una volta in dieci anni | trascurabile: disagio interno, nessun dato esposto |
| 2 | improbabile: una volta in cinque-dieci anni | basso: servizio fermo per qualche ora, danni sotto i 5000 € |
| 3 | possibile: una volta in due-cinque anni | medio: un giorno di fermo, dati di poche persone esposti |
| 4 | probabile: circa una volta all'anno | alto: una settimana di fermo, notifica al Garante |
| 5 | quasi certa: più volte all'anno | grave: dati di tutti esposti, danni alla reputazione e sanzioni |

Le soglie vanno adattate all'organizzazione: per una scuola una settimana di fermo del registro è grave, per una multinazionale qualche migliaio di euro è trascurabile. Ciò che conta è che le definizioni siano scritte, condivise e usate da tutti nello stesso modo, così che "probabile" significhi la stessa cosa per il tecnico e per il dirigente.

<figure>
<img src="fig/c26_matrice.svg" alt="">
<figcaption>Figura – La matrice del rischio con i sette rischi del registro del laboratorio: le frecce collegano il rischio inerente, prima dei controlli, a quello residuo. I controlli attivi abbassano la probabilità (frecce verso il basso) o l'impatto (frecce verso sinistra); R3 e R5 restano dove sono.</figcaption>
</figure>

La matrice è semplice da usare e da comunicare, ma ha limiti noti, analizzati tra gli altri da Douglas Hubbard. Moltiplicare numeri ordinali è matematicamente discutibile: un rischio di livello 10 non è il doppio di uno di livello 5. Le classi sono larghe, e scenari molto diversi finiscono nella stessa casella. Le valutazioni sono soggettive e influenzate da chi le esprime. Infine la matrice non permette di confrontare il rischio con il costo dei controlli. Per le decisioni più importanti conviene quindi passare all'analisi quantitativa.

### Analisi quantitativa

L'approccio quantitativo classico definisce tre grandezze: la **perdita per singolo evento** (SLE, *Single Loss Expectancy*), pari al valore dell'asset moltiplicato per la frazione di valore persa; la **frequenza annua** degli eventi (ARO, *Annualized Rate of Occurrence*); e la **perdita annua attesa** (ALE, *Annualized Loss Expectancy*), pari al prodotto delle due. Se un ransomware costerebbe 400 000 euro e ci si aspetta un evento ogni dieci anni, l'ALE è di 40 000 euro all'anno, e un controllo che costa 15 000 euro all'anno e dimezza la frequenza fa risparmiare 20 000 euro: la differenza è il ritorno dell'investimento in sicurezza (ROSI, *Return on Security Investment*).

Il limite di questo calcolo è che usa singoli valori dove la realtà offre solo incertezza. I metodi moderni, come **FAIR** (*Factor Analysis of Information Risk*, standard dell'Open Group), esprimono ogni stima come un intervallo ("siamo sicuri al 90% che un evento costerebbe tra 80 000 e 1,5 milioni di euro") e usano la **simulazione Monte Carlo**: si simulano centinaia di migliaia di anni possibili, estraendo a caso il numero di eventi e il danno di ciascuno, e si ottiene la distribuzione completa delle perdite. Il risultato si rappresenta con la **curva di superamento delle perdite** (*loss exceedance curve*), che indica per ogni importo la probabilità di perdere di più nell'arco di un anno.

<figure>
<img src="fig/c26_lec.svg" alt="">
<figcaption>Figura – La curva di superamento delle perdite di una piccola organizzazione, calcolata nel laboratorio con 100 000 anni simulati. Il controllo anti-ransomware cambia poco le perdite piccole e frequenti, ma riduce molto la probabilità delle perdite gravi: è la coda della distribuzione che conta.</figcaption>
</figure>

La curva risponde a domande che la direzione capisce: "qual è la probabilità di perdere più di un milione di euro quest'anno?", "quanto la riduce questo investimento?". Permette anche di confrontare il rischio con la propensione dichiarata e con il costo di un'assicurazione. Un risultato teorico utile come ordine di grandezza è il **modello di Gordon e Loeb** (2002): sotto ipotesi generali, l'investimento ottimale per proteggere un insieme di informazioni non supera il 37% circa (1/e) della perdita attesa senza protezione. Spendere di più di quanto si rischia di perdere non ha senso.

### Il trattamento del rischio

Per ogni rischio che supera i criteri di accettazione si sceglie uno dei quattro trattamenti:

- **mitigare**: introdurre controlli che riducono la probabilità o l'impatto, come la MFA, i backup o la segmentazione;
- **trasferire**: spostare le conseguenze economiche su altri, con un'assicurazione contro i rischi informatici o con un contratto con un fornitore. Si trasferisce il costo, non la responsabilità: i dati violati restano quelli dei propri utenti, e le sanzioni del GDPR non sono assicurabili in molti paesi;
- **evitare**: rinunciare all'attività che genera il rischio, per esempio non conservare un dato che non serve o non esporre su Internet un servizio usato solo internamente;
- **accettare**: decidere consapevolmente di non fare nulla, perché il rischio è sotto la soglia o perché ridurlo costerebbe più del danno atteso. L'accettazione deve essere esplicita, documentata e firmata da chi ne ha l'autorità.

Il rischio che rimane dopo il trattamento è il **rischio residuo**, e deve rientrare nella propensione al rischio. Tutto il processo si documenta nel **registro dei rischi**, che per ogni scenario indica asset, probabilità, impatto, responsabile (*risk owner*), controlli, rischio residuo, trattamento scelto e data del prossimo riesame. Il laboratorio ne realizza uno in SQL.

Il registro non è un documento da compilare una volta all'anno per un controllo, ma lo strumento con cui la direzione segue l'evoluzione della sicurezza: ogni nuovo progetto, fornitore o servizio esposto su Internet aggiunge righe, ogni incidente e ogni esercitazione aggiornano le stime, ogni controllo realizzato abbassa un rischio residuo. Un registro che non cambia da mesi è quasi sempre il segno che nessuno lo usa.

## Controlli e framework

### Tipi di controllo

I controlli si classificano secondo due criteri indipendenti. Per **natura**, sono **tecnici** (firewall, cifratura, MFA, antivirus), **organizzativi** o amministrativi (politiche, procedure, formazione, contratti, verifiche dei fornitori) e **fisici** (serrature, badge, videosorveglianza, armadi ignifughi). Per **funzione**, cioè per il momento in cui agiscono rispetto a un incidente, si distinguono:

| Funzione | Scopo | Esempi |
|---|---|---|
| deterrente | scoraggiare il tentativo | avvisi di videosorveglianza, sanzioni disciplinari note |
| preventivo | impedire l'incidente | MFA, aggiornamenti, segmentazione, separazione dei compiti |
| di rilevazione | accorgersi dell'incidente | registri, IDS, EDR, controllo dell'integrità dei file |
| correttivo | limitare il danno e rimuovere la causa | isolamento automatico di un PC infetto, revoca delle credenziali |
| di ripristino | tornare alla normalità | backup, siti di ripristino, piani di continuità |
| compensativo | sostituire un controllo non realizzabile | monitoraggio rafforzato di un sistema vecchio che non si può aggiornare |

Un buon insieme di controlli copre tutte le funzioni. Molte organizzazioni investono quasi solo nella prevenzione e scoprono gli incidenti dopo mesi, quando gli attaccanti hanno già sottratto i dati: l'ipotesi realistica è che prima o poi una difesa preventiva fallirà, ed è la capacità di rilevare e rispondere in fretta a fare la differenza.

### ISO/IEC 27001 e il sistema di gestione

La norma **ISO/IEC 27001** definisce i requisiti di un **sistema di gestione per la sicurezza delle informazioni** (SGSI, in inglese ISMS): l'insieme di politiche, processi, responsabilità e controlli con cui un'organizzazione gestisce il rischio in modo sistematico e lo migliora nel tempo. Come le altre norme sui sistemi di gestione (la ISO 9001 per la qualità), segue il ciclo **PDCA** (*Plan, Do, Check, Act*): si pianifica sulla base della valutazione dei rischi, si realizzano i controlli, si verifica con audit interni e indicatori, si corregge.

L'allegato A della versione 2022 elenca 93 controlli di riferimento, raggruppati in quattro temi: 37 organizzativi, 8 relativi alle persone, 14 fisici e 34 tecnologici; la norma ISO/IEC 27002 li descrive nel dettaglio. L'organizzazione non deve applicarli tutti, ma deve motivare per ciascuno la scelta di applicarlo o escluderlo in un documento chiamato **dichiarazione di applicabilità** (*Statement of Applicability*). Un ente di certificazione accreditato verifica la conformità con audit periodici, e la certificazione ISO/IEC 27001 è spesso richiesta nei contratti con la pubblica amministrazione, nelle banche e nei fornitori di servizi cloud.

### NIST CSF 2.0, il Framework Nazionale e i CIS Controls

Il **Cybersecurity Framework** del NIST statunitense, nato nel 2014 per le infrastrutture critiche e aggiornato alla versione 2.0 nel febbraio 2024, è diventato il riferimento internazionale più usato per descrivere e confrontare la maturità di un'organizzazione. Organizza le attività di sicurezza in sei **funzioni**, suddivise in 22 categorie e 106 sottocategorie di risultati attesi. La versione 2.0 ha aggiunto la funzione **Govern**, al centro delle altre, per sottolineare che la sicurezza è una responsabilità della direzione.

<figure>
<img src="fig/c26_csf.svg" alt="">
<figcaption>Figura – Le sei funzioni del NIST Cybersecurity Framework 2.0: Govern al centro, a definire strategia, ruoli, politiche e gestione del rischio, e attorno le cinque funzioni operative, dall'identificazione degli asset al ripristino dopo un incidente.</figcaption>
</figure>

Il framework non prescrive controlli specifici, ma risultati, e si usa per costruire un **profilo attuale** e un **profilo obiettivo** dell'organizzazione: la differenza tra i due è il piano di lavoro. In Italia il **Framework Nazionale per la Cybersecurity e la Data Protection**, giunto all'edizione 2025 (versione 2.1), adatta il NIST CSF 2.0 al contesto nazionale, integra gli aspetti di protezione dei dati personali ed è la base delle misure minime richieste dall'Agenzia per la Cybersicurezza Nazionale ai soggetti della direttiva NIS2 (capitolo 38).

Per chi parte da zero, i **CIS Controls** del Center for Internet Security sono più operativi: 18 controlli, nella versione 8.1 del 2024, articolati in 153 misure concrete e divisi in tre gruppi di attuazione. Il primo gruppo (IG1), con 56 misure, rappresenta l'igiene informatica minima che ogni organizzazione, anche piccola, dovrebbe raggiungere: inventario dei dispositivi e del software, configurazioni sicure, gestione degli account e delle vulnerabilità, backup, formazione. Le prime posizioni dell'elenco non sono casuali: non si può proteggere ciò che non si sa di avere.

## La gestione delle vulnerabilità

### CVE, CWE e CVSS

Ogni anno vengono pubblicate decine di migliaia di vulnerabilità nel software: nel solo 2025 il catalogo CVE ne ha registrate più di quarantamila. Per gestirle servono identificatori e misure condivise.

- Il **CVE** (*Common Vulnerabilities and Exposures*), gestito dal 1999 da MITRE per conto del governo statunitense, assegna a ogni vulnerabilità pubblica un identificatore univoco, come CVE-2021-44228 per Log4Shell. Nell'aprile 2025 il contratto che finanzia il programma è stato rinnovato all'ultimo momento, e la crisi ha spinto l'ENISA ad avviare nel maggio dello stesso anno la **banca dati europea delle vulnerabilità** (EUVD), che complementa il CVE.
- Il **CWE** (*Common Weakness Enumeration*) classifica i tipi di debolezza, cioè le cause: CWE-79 è l'XSS, CWE-89 l'iniezione SQL, CWE-787 la scrittura fuori dai limiti. Una CVE è un caso concreto, un CWE la sua categoria.
- Il **CVSS** (*Common Vulnerability Scoring System*), mantenuto dal FIRST, assegna a una vulnerabilità un punteggio di gravità da 0 a 10 a partire da un vettore di metriche: come si raggiunge (rete, rete adiacente, locale, fisico), quanto è complesso l'attacco, quali privilegi e quale interazione dell'utente richiede, se l'impatto esce dal componente vulnerabile (l'**ambito**) e quanto colpisce riservatezza, integrità e disponibilità. La versione 3.1 è ancora la più diffusa; la 4.0, pubblicata nel novembre 2023, aggiunge tra l'altro metriche sulle conseguenze per i sistemi a valle e sulla sicurezza fisica delle persone.

Il punteggio di base CVSS misura la **gravità tecnica**, non il rischio: non sa se il sistema vulnerabile è esposto su Internet, se contiene dati importanti, se esiste un exploit, se qualcuno lo sta già usando. Ordinare le correzioni per solo punteggio CVSS significa, nella pratica, avere migliaia di vulnerabilità "critiche" o "alte" e nessun criterio per scegliere da dove cominciare.

### Dare la priorità

Due fonti di dati aiutano a stimare la probabilità di sfruttamento. L'**EPSS** (*Exploit Prediction Scoring System*), anch'esso del FIRST, è un modello di apprendimento automatico (capitolo 24) aggiornato ogni giorno, che stima per ogni CVE la probabilità che venga sfruttata nei successivi trenta giorni; la quarta versione è del marzo 2025. Il **catalogo KEV** (*Known Exploited Vulnerabilities*) della CISA, avviato nel novembre 2021, elenca invece le vulnerabilità di cui è *certo* lo sfruttamento in attacchi reali: sono poche migliaia su centinaia di migliaia, e le agenzie federali statunitensi devono correggerle entro scadenze fissate.

Un processo maturo combina queste informazioni con il contesto dell'organizzazione: esposizione del sistema, importanza dell'asset, controlli compensativi presenti. Il metodo **SSVC** (*Stakeholder-Specific Vulnerability Categorization*), sviluppato dal Software Engineering Institute e adottato dalla CISA, lo formalizza con un albero di decisione che porta a quattro esiti: tracciare, tracciare con attenzione, intervenire, intervenire subito. Il laboratorio del capitolo realizza una versione semplificata di questo ragionamento e mostra come l'ordine delle correzioni cambi rispetto a quello del solo CVSS.

!!! storia "Equifax: una patch di due mesi prima"
    Il 7 marzo 2017 la Apache Software Foundation pubblicò la correzione di una grave vulnerabilità del framework web Struts, CVE-2017-5638, che permetteva di eseguire comandi sul server con una sola richiesta HTTP; in pochi giorni gli exploit circolavano liberamente. L'agenzia di valutazione del credito Equifax usava Struts in un portale per le contestazioni dei consumatori, ma l'avviso interno non raggiunse il responsabile dell'applicazione e la scansione successiva non rilevò il sistema vulnerabile. Da metà maggio gli attaccanti rimasero nella rete per 76 giorni, eseguendo migliaia di query sui database, finché un certificato scaduto da mesi in un sistema di ispezione del traffico, una volta rinnovato, rese visibili le loro attività. Furono esposti i dati personali di circa 147 milioni di persone. L'incidente riassume i fondamentali della gestione delle vulnerabilità: un inventario completo degli asset, processi che assegnano ogni correzione a un responsabile, verifiche che la correzione sia stata davvero applicata, e controlli di rilevazione che funzionino.

## Il fattore umano

### L'ingegneria sociale

Secondo il rapporto annuale di Verizon sulle violazioni di dati del 2025, che ha analizzato più di dodicimila violazioni confermate, circa il 60% coinvolge un elemento umano: un clic su un link, credenziali rubate, un errore di configurazione, un documento inviato alla persona sbagliata. L'**ingegneria sociale** è l'insieme delle tecniche che sfruttano la psicologia per indurre una persona a compiere un'azione contraria ai propri interessi o a quelli della propria organizzazione. Funziona perché sfrutta meccanismi che nella vita quotidiana sono utili: lo psicologo Robert Cialdini ne ha individuati sei principali, cioè reciprocità, impegno e coerenza, riprova sociale, autorità, simpatia e scarsità.

Le forme più diffuse sono:

- il **phishing**, messaggi di posta che imitano un mittente fidato per far cliccare un link, aprire un allegato o inserire le credenziali in una pagina falsa, e le sue varianti mirate (*spear phishing*), via SMS (*smishing*) e via codice QR (*quishing*);
- il **vishing**, l'ingegneria sociale al telefono, spesso rivolta all'help desk per farsi reimpostare password e MFA;
- la **compromissione della posta aziendale** (BEC, *Business Email Compromise*), in cui un attaccante, dopo aver violato o imitato la casella di un dirigente o di un fornitore, chiede un bonifico urgente o il cambio dell'IBAN di una fattura. Secondo l'FBI, nel solo 2024 le frodi BEC denunciate negli Stati Uniti hanno causato perdite per 2,8 miliardi di dollari;
- il **pretexting**, la costruzione di uno scenario credibile (il tecnico del fornitore, il nuovo collega, l'ispettore) per ottenere informazioni o accessi, e la **tailgating**, il seguire qualcuno attraverso una porta controllata.

L'intelligenza artificiale generativa ha reso questi attacchi più convincenti e più economici: messaggi senza errori in qualsiasi lingua, voci clonate da pochi secondi di registrazione e videochiamate con volti sintetici (capitolo 25). Nel settembre 2023 il gruppo noto come Scattered Spider ottenne l'accesso ai sistemi del gruppo alberghiero MGM Resorts con una telefonata di pochi minuti all'help desk, fingendosi un dipendente le cui informazioni aveva trovato su LinkedIn; l'attacco che seguì fermò casinò e alberghi per giorni e costò all'azienda circa cento milioni di dollari.

### Cultura, formazione e usabilità

Considerare le persone "l'anello debole" è comodo ma sbagliato, perché porta a scaricare su di loro la responsabilità di difetti dei processi e degli strumenti. La difesa efficace combina tre elementi. La **formazione** continua e pratica, con simulazioni di phishing usate per imparare e non per punire, insegna a riconoscere i segnali e, soprattutto, a segnalare subito: chi ha cliccato su un link sospetto e lo dice entro cinque minuti permette di bloccare l'attacco, chi ha paura delle conseguenze tace. I **processi** devono rendere innocuo l'errore singolo: il cambio di un IBAN si verifica telefonando a un numero già noto, non a quello indicato nel messaggio; un bonifico oltre una soglia richiede due approvazioni; l'help desk reimposta la MFA solo dopo una verifica dell'identità di persona o tramite il responsabile. Gli **strumenti**, infine, devono rendere facile il comportamento sicuro: i gestori di password e le passkey (capitolo 28) eliminano alla radice il furto di credenziali con pagine false, perché non inseriscono mai la password in un dominio diverso da quello giusto.

Le **minacce interne** meritano un discorso a parte. Un dipendente o un fornitore con accesso legittimo può causare danni per errore, per negligenza o di proposito, e i suoi accessi appaiono normali ai controlli perimetrali. Le difese sono il minimo privilegio, la separazione dei compiti, la revoca tempestiva degli accessi a chi cambia ruolo o lascia l'organizzazione, la registrazione delle operazioni sui dati sensibili e procedure di uscita ben definite.

## Continuità operativa e resilienza

### Analisi d'impatto, RPO e RTO

Nessun insieme di controlli impedisce ogni incidente, e un'organizzazione deve sapere in anticipo come continuerà a lavorare quando i sistemi non saranno disponibili. La **continuità operativa** (*business continuity*, norma ISO 22301) parte dall'**analisi d'impatto sul business** (BIA): per ogni processo si stabilisce quanto a lungo può restare fermo e quanti dati si possono perdere prima che le conseguenze diventino inaccettabili. Ne derivano tre grandezze:

- l'**RPO** (*Recovery Point Objective*), la massima quantità di dati, espressa come intervallo di tempo, che si accetta di perdere: con un RPO di 24 ore basta un backup notturno, con un RPO di pochi secondi serve la replica continua;
- l'**RTO** (*Recovery Time Objective*), il tempo massimo entro cui il servizio deve essere ripristinato;
- l'**MTD** (*Maximum Tolerable Downtime*), l'interruzione massima oltre la quale i danni diventano irreparabili. L'RTO deve essere inferiore all'MTD, con un margine.

<figure>
<img src="fig/c26_rpo.svg" alt="">
<figcaption>Figura – RPO, RTO e MTD sulla linea del tempo di un incidente: l'RPO misura i dati persi dall'ultimo backup, l'RTO il tempo per tornare operativi, l'MTD il limite oltre il quale l'interruzione diventa insostenibile.</figcaption>
</figure>

Il registro elettronico di una scuola, per esempio, può avere un RPO di un giorno e un RTO di qualche ora durante l'anno, ma un RTO molto più breve nei giorni degli scrutini; il sistema di pagamento di un negozio online ha un RPO quasi nullo, perché ogni ordine perso è un cliente perso. Requisiti più stringenti costano di più, ed è la BIA a giustificare la spesa.

### Backup e ripristino

Il **piano di ripristino** (*disaster recovery*) traduce questi obiettivi in soluzioni tecniche: backup, repliche, siti alternativi. La regola classica dei backup è la **3-2-1**: tre copie dei dati, su due supporti diversi, di cui una fuori sede. L'esperienza del ransomware, che cerca e cancella per prime le copie raggiungibili dalla rete, l'ha estesa in **3-2-1-1-0**: almeno una copia **isolata o immutabile** (su nastro scollegato, o in un archivio che non permette di cancellare né modificare i dati per un periodo stabilito), e **zero errori** nelle verifiche di ripristino. Un backup mai ripristinato è solo un'ipotesi: i piani vanno provati con esercitazioni regolari, dal ripristino di un singolo file alla simulazione completa della perdita del centro di calcolo, e le **esercitazioni a tavolino** (*tabletop exercise*) permettono di verificare a costo quasi nullo chi decide che cosa, chi avvisa chi e dove si trovano le informazioni che servono quando i sistemi sono spenti.

!!! storia "NotPetya e il controller di dominio del Ghana"
    Il 27 giugno 2017 un malware distruttivo, travestito da ransomware ma progettato per cancellare i dati senza possibilità di recupero, si diffuse dall'aggiornamento compromesso di un software di contabilità ucraino alle reti di centinaia di aziende in tutto il mondo. Il governo statunitense attribuì l'attacco all'intelligence militare russa e stimò i danni complessivi in circa dieci miliardi di dollari. Il colosso dei trasporti marittimi Maersk perse in pochi minuti quasi tutti i suoi server e decine di migliaia di computer, compresi tutti i controller di dominio della sua rete Windows, che si replicavano tra loro e furono cancellati insieme. L'unica copia sopravvissuta si trovava in un ufficio in Ghana, rimasto scollegato dalla rete per un'interruzione di corrente: fu portata in aereo a Londra e da quella l'azienda ricostruì la propria infrastruttura in circa dieci giorni, lavorando nel frattempo con carta, telefoni e messaggi personali. Il danno per Maersk fu stimato in circa 300 milioni di dollari. La lezione vale per ogni organizzazione: la replica non è un backup, e una copia isolata può fare la differenza tra un disastro e la fine dell'azienda.

## !Riepilogo

- La sicurezza protegge riservatezza, integrità e disponibilità, insieme ad autenticità, non ripudio e responsabilità; le proprietà sono spesso in tensione, e ogni scelta è un compromesso.
- Il rischio nasce quando una minaccia sfrutta una vulnerabilità di un asset; si misura con probabilità e impatto, e i controlli preventivi, di rilevazione e correttivi lo riducono.
- Gli attori delle minacce vanno dalla criminalità organizzata in filiere industriali agli stati, dagli hacktivisti alle minacce interne; phishing e sfruttamento di vulnerabilità sono i vettori iniziali più frequenti.
- I principi di Saltzer e Schroeder, in particolare minimo privilegio, impostazioni sicure per difetto, mediazione completa e progettazione aperta, restano la base della progettazione sicura; difesa in profondità, riduzione della superficie d'attacco, zero trust e sicurezza fin dalla progettazione li applicano ai sistemi moderni.
- La modellazione delle minacce risponde a quattro domande; i diagrammi dei flussi con i confini di fiducia, STRIDE e gli alberi d'attacco aiutano a trovare che cosa può andare storto prima di costruire.
- La gestione del rischio è un ciclo continuo: contesto, identificazione, analisi, ponderazione, trattamento, monitoraggio. La matrice qualitativa è semplice ma imprecisa; l'analisi quantitativa con intervalli e simulazione Monte Carlo produce curve di superamento delle perdite e permette di confrontare rischi e costi.
- Un rischio si mitiga, si trasferisce, si evita o si accetta consapevolmente; il rischio residuo deve rientrare nella propensione al rischio ed è documentato nel registro dei rischi.
- I controlli sono tecnici, organizzativi o fisici, e deterrenti, preventivi, di rilevazione, correttivi, di ripristino o compensativi. ISO/IEC 27001 definisce il sistema di gestione, il NIST CSF 2.0 e il Framework Nazionale descrivono i risultati, i CIS Controls l'igiene di base.
- CVE identifica le vulnerabilità, CWE ne classifica le cause, CVSS ne misura la gravità tecnica; EPSS, il catalogo KEV e il contesto dell'organizzazione stabiliscono le priorità.
- L'ingegneria sociale sfrutta meccanismi psicologici normali; si contrasta con formazione, processi che rendono innocuo l'errore singolo e strumenti resistenti al phishing.
- La continuità operativa parte dalla BIA e dagli obiettivi RPO, RTO e MTD; i backup seguono la regola 3-2-1-1-0 e vanno provati con ripristini ed esercitazioni.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Indica quali proprietà di sicurezza vengono violate in ciascun caso: un portatile non cifrato rubato in treno; un attacco DDoS al sito della scuola il giorno delle iscrizioni; uno studente che modifica un voto; un ransomware che cifra i server dopo averne copiato i dati.</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Un ufficio comunale conserva le carte d'identità digitalizzate dei cittadini su un NAS raggiungibile da Internet con la password predefinita del produttore. Individua asset, minaccia, vulnerabilità e rischio, e proponi un controllo preventivo, uno di rilevazione e uno di ripristino.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Quale principio di Saltzer e Schroeder viene violato in ciascun caso? Un'app che chiede l'accesso a contatti, microfono e posizione per mostrare un orario; un pannello di amministrazione nascosto a un indirizzo "segreto" senza password; un'API che controlla i permessi solo al primo accesso e poi si fida del numero d'ordine nell'URL; un firewall installato con la regola "consenti tutto".</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Perché due firewall dello stesso modello in serie, con la stessa configurazione, non realizzano davvero la difesa in profondità? Proponi tre livelli indipendenti di difesa contro il furto delle credenziali dei docenti del registro elettronico.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Una docente si collega da casa al registro elettronico. Descrivi che cosa verifica una rete tradizionale con VPN e che cosa verificherebbe un'architettura zero trust, per ogni singola richiesta.</p>
<p class="esercizio"><span class="liv">◆</span> <b>6.</b> Classifica con STRIDE queste minacce: un falso server Wi-Fi con lo stesso nome della rete della scuola; la cancellazione dei registri di accesso dopo un'intrusione; un genitore che vede la pagella di un altro alunno cambiando un numero nell'URL; un utente normale che riesce a creare account di amministratore; una richiesta che fa consumare al server tutta la memoria.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> L'obiettivo "accedere al registro come docente" si raggiunge con un nodo OR tra due rami: <em>A</em>, che è un nodo AND tra "ottenere la password" (OR tra phishing, 10 €, e keylogger in aula, 200 €) e "superare la MFA" (OR tra MFA fatigue, 0 €, e SIM swap, 300 €); <em>B</em>, corrompere il tecnico, 2000 €. Qual è il costo minimo per l'attaccante? Come cambia se la MFA chiede di digitare un numero mostrato sullo schermo, rendendo inefficace la MFA fatigue? E se si adottano le passkey, che rendono inutile il phishing delle password?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Elenca tre limiti della matrice qualitativa del rischio. Due rischi con probabilità 2 e impatto 5, e con probabilità 5 e impatto 2, hanno lo stesso valore 10: sono davvero equivalenti?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Un server di valore 200 000 € perderebbe il 60% del suo valore in caso di ransomware, con una frequenza stimata di un evento ogni cinque anni. Calcola SLE e ALE. Un controllo che costa 9000 € all'anno riduce la frequenza a un evento ogni vent'anni: calcola il ROSI e di' se conviene.</p>
<p class="esercizio"><span class="liv">◆</span> <b>10.</b> Scegli il trattamento più adatto e motivalo: un vecchio modulo di iscrizione online che raccoglie il codice fiscale dei nonni senza motivo; il rischio di incendio della sala server; il rischio di DDoS sul sito informativo di una piccola scuola; il furto delle credenziali di posta del personale.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Leggi il vettore <code>CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H</code> di Log4Shell e spiegalo metrica per metrica. Perché un punteggio 10,0 non dice da solo quanto sia urgente correggere la vulnerabilità in una data organizzazione?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Ordina per priorità di correzione: V1, CVSS 9,1, EPSS 0,003, server interno senza dati sensibili; V2, CVSS 6,5, EPSS 0,72, nel catalogo KEV, gateway VPN esposto; V3, CVSS 8,8, EPSS 0,05, postazioni degli uffici; V4, CVSS 7,5, EPSS 0,40, sito web pubblico. Motiva le scelte.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Una mail apparentemente del dirigente scolastico dice: "Sono in riunione in Regione e non posso telefonare. Entro un'ora va pagata questa fattura del fornitore della LIM, che ha cambiato banca: tutti gli altri istituti l'hanno già saldata. Ti ringrazio, conto su di te come sempre." Individua i principi di Cialdini sfruttati e i controlli di processo che renderebbero inefficace l'attacco.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> Definisci RPO, RTO e MTD per il registro elettronico durante l'anno e durante gli scrutini, e per il sistema dei pagamenti di un negozio online. Perché una replica sincrona del database su un secondo server non sostituisce il backup? Come si applica la regola 3-2-1-1-0?</p>

## !Laboratorio di programmazione

I laboratori del capitolo richiedono Python con NumPy, Node.js 18 o successivo e il programma `sqlite3`, disponibile in tutte le distribuzioni Linux (`sudo apt install sqlite3`) e scaricabile per Windows e macOS dal sito di SQLite. Le stime numeriche usate negli esempi sono plausibili ma inventate: nell'analisi di un'organizzazione reale vanno ricavate dai dati storici degli incidenti, dalle statistiche del settore e dal giudizio di chi conosce i processi.

### Il rischio come distribuzione

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Stima con una simulazione Monte Carlo le perdite annue di una piccola organizzazione per cinque scenari di rischio, ricava la curva di superamento delle perdite e valuta il ritorno di un investimento contro il ransomware.</p>

Ogni scenario è descritto, come in FAIR, da una frequenza annua e da un intervallo di confidenza al 90% del danno di un singolo evento, ottenuto da esperti e dati storici. Il numero di eventi in un anno segue una distribuzione di Poisson; il danno di ciascun evento una distribuzione lognormale, adatta a grandezze positive con una lunga coda di casi gravi, i cui parametri si ricavano dall'intervallo con il metodo proposto da Hubbard. Il codice simula centomila anni senza cicli espliciti: `np.repeat` assegna ogni danno al proprio anno e `np.bincount` somma i danni per anno.

```python
"""Analisi quantitativa del rischio con il metodo Monte Carlo (in stile FAIR).

Per ogni scenario si stimano la frequenza annua degli eventi e un intervallo
di confidenza al 90% del danno di un singolo evento; si simulano poi 100 000
anni possibili e si ricavano perdita attesa, percentili e curva di superamento.
"""
import numpy as np

ANNI = 100_000
rng = np.random.default_rng(2026)          # seme fisso: risultati riproducibili

# scenario: (frequenza annua, danno minimo e massimo al 90% di confidenza, in euro)
SCENARI = {
    "ransomware":            (0.15, 80_000, 1_500_000),
    "frode via email (BEC)": (0.40, 5_000, 120_000),
    "furto di dati clienti": (0.10, 30_000, 900_000),
    "DDoS sul sito":         (1.50, 1_000, 25_000),
    "portatile perso":       (2.00, 500, 8_000),
}


def lognormale(basso: float, alto: float, n: int) -> np.ndarray:
    """Danni lognormali con il 90% dei valori tra basso e alto (metodo di Hubbard)."""
    mu = (np.log(alto) + np.log(basso)) / 2
    sigma = (np.log(alto) - np.log(basso)) / (2 * 1.6449)    # 1,6449 = z del 95%
    return rng.lognormal(mu, sigma, n)


def simula(freq: float, basso: float, alto: float) -> np.ndarray:
    """Perdita totale di ciascun anno simulato: somma dei danni degli eventi."""
    eventi = rng.poisson(freq, ANNI)                     # quanti eventi nell'anno
    danni = lognormale(basso, alto, eventi.sum())
    anno = np.repeat(np.arange(ANNI), eventi)            # a quale anno appartiene
    return np.bincount(anno, weights=danni, minlength=ANNI)  # ciascun danno


def euro(x: float) -> str:
    return f"{x:>11,.0f}".replace(",", ".")


perdite = {nome: simula(*p) for nome, p in SCENARI.items()}
totale = sum(perdite.values())

intestazione = ("scenario", "P(almeno 1)", "perdita attesa", "95° percentile")
print(f"{intestazione[0]:<22} {intestazione[1]:>11} {intestazione[2]:>15} "
      f"{intestazione[3]:>15}")
for nome, p in perdite.items():
    print(f"{nome:<22} {np.mean(p > 0):>10.1%} {euro(p.mean()):>15} "
          f"{euro(np.percentile(p, 95)):>15}")
print(f"{'TOTALE':<22} {np.mean(totale > 0):>10.1%} {euro(totale.mean()):>15} "
      f"{euro(np.percentile(totale, 95)):>15}")

print("\ncurva di superamento delle perdite (tutti gli scenari)")
for soglia in (50_000, 100_000, 250_000, 500_000, 1_000_000):
    p = np.mean(totale > soglia)
    print(f"  P(perdita annua > {euro(soglia).strip():>9} €) = {p:6.2%}")

# controllo proposto contro il ransomware: EDR, backup immutabili, esercitazioni.
# stime degli esperti: frequenza -60%, danno -70% (ripristino in giorni, non in
# settimane)
COSTO = 45_000
prima = perdite["ransomware"]
dopo = simula(0.15 * 0.4, 80_000 * 0.3, 1_500_000 * 0.3)
riduzione = prima.mean() - dopo.mean()
rosi = (riduzione - COSTO) / COSTO
print(f"\ncontrollo anti-ransomware, costo annuo {euro(COSTO).strip()} €")
print(f"  perdita attesa ransomware: {euro(prima.mean()).strip()} € -> "
      f"{euro(dopo.mean()).strip()} €")
print(f"  riduzione del rischio:     {euro(riduzione).strip()} € all'anno")
print(f"  ROSI = (riduzione - costo) / costo = {rosi:.0%}")
p99_prima = np.percentile(totale, 99)
p99_dopo = np.percentile(totale - prima + dopo, 99)
print(f"  99° percentile del totale: {euro(p99_prima).strip()} € -> "
      f"{euro(p99_dopo).strip()} €")

# dati per la figura della curva di superamento
soglie = np.logspace(3, 6.7, 200)
np.savez("/tmp/t46/lec.npz", soglie=soglie,
         prima=[np.mean(totale > s) for s in soglie],
         dopo=[np.mean(totale - prima + dopo > s) for s in soglie])
```

```text
scenario               P(almeno 1)  perdita attesa  95° percentile
ransomware                  13.9%          78.345         516.583
frode via email (BEC)       32.7%          15.559          82.018
furto di dati clienti        9.5%          28.098         159.991
DDoS sul sito               77.6%          12.152          41.876
portatile perso             86.4%           5.716          16.739
TOTALE                      98.4%         139.870         676.381

curva di superamento delle perdite (tutti gli scenari)
  P(perdita annua >    50.000 €) = 36.49%
  P(perdita annua >   100.000 €) = 24.31%
  P(perdita annua >   250.000 €) = 14.17%
  P(perdita annua >   500.000 €) =  7.45%
  P(perdita annua > 1.000.000 €) =  2.72%

controllo anti-ransomware, costo annuo 45.000 €
  perdita attesa ransomware: 78.345 € -> 9.219 €
  riduzione del rischio:     69.126 € all'anno
  ROSI = (riduzione - costo) / costo = 54%
  99° percentile del totale: 1.635.523 € -> 735.003 €
```

La perdita attesa totale è di circa 140 000 euro all'anno, ma il numero da solo inganna: in quasi due anni su tre la perdita resta sotto i 50 000 euro, mentre in un anno su venti supera i 670 000, e in uno su quaranta il milione. Il ransomware pesa più di metà della perdita attesa pur accadendo in meno di un anno su sette: è il tipico rischio raro e grave che la media nasconde e la curva di superamento rivela (figura nella sezione sull'analisi quantitativa). Il controllo proposto ha un ROSI positivo, ma il suo vero valore è nella coda: il 99° percentile delle perdite si dimezza. I risultati dipendono interamente dalle stime iniziali, e il metodo serve proprio a renderle esplicite e discutibili. Estensioni: rendere incerta anche la frequenza (con una distribuzione gamma); calcolare quanto costerebbe un'assicurazione che copre le perdite oltre i 200 000 euro; aggiungere la correlazione tra scenari, perché un ransomware porta spesso con sé anche il furto di dati.

### STRIDE automatico

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Descrivi come dati il diagramma dei flussi del registro elettronico, con zone di fiducia e flussi, e genera automaticamente l'elenco delle minacce con STRIDE per elemento, evidenziando i flussi che attraversano un confine di fiducia.</p>

Rappresentare il modello come codice (*threat modeling as code*) permette di tenerlo nello stesso repository del software, di rigenerare le minacce a ogni modifica dell'architettura e di confrontare le versioni. Strumenti come OWASP Threat Dragon, Microsoft Threat Modeling Tool e la libreria Python pytm seguono lo stesso principio.

```python
"""Modellazione delle minacce con STRIDE per elemento su un diagramma dei flussi.

Il sistema è descritto come dati: elementi, zone di fiducia e flussi. Le regole
STRIDE per elemento generano l'elenco delle minacce da discutere; i flussi che
attraversano un confine di fiducia sono quelli da esaminare per primi.
"""
from dataclasses import dataclass

STRIDE = {
    "S": ("Spoofing", "falsificazione dell'identità", "autenticazione"),
    "T": ("Tampering", "manomissione", "integrità"),
    "R": ("Repudiation", "ripudio", "non ripudio"),
    "I": ("Information disclosure", "divulgazione di informazioni", "riservatezza"),
    "D": ("Denial of service", "negazione del servizio", "disponibilità"),
    "E": ("Elevation of privilege", "elevazione dei privilegi", "autorizzazione"),
}
# quali categorie si applicano a ciascun tipo di elemento (Microsoft, Shostack)
REGOLE = {"entità esterna": "SR", "processo": "STRIDE",
          "archivio": "TRID", "flusso": "TID"}

CONTROMISURE = {
    "S": "MFA, certificati, token firmati",
    "T": "TLS, firme digitali, MAC, validazione",
    "R": "registri a prova di manomissione",
    "I": "cifratura, minimo privilegio, meno dati",
    "D": "limiti di frequenza, quote, ridondanza",
    "E": "controllo su ogni richiesta, sandbox",
}


@dataclass(frozen=True)
class Elemento:
    nome: str
    tipo: str
    zona: str


@dataclass(frozen=True)
class Flusso:
    da: Elemento
    a: Elemento
    dati: str

    @property
    def tipo(self) -> str:
        return "flusso"

    @property
    def nome(self) -> str:
        return f"{self.da.nome} -> {self.a.nome} ({self.dati})"

    @property
    def attraversa_confine(self) -> bool:
        return self.da.zona != self.a.zona


# il registro elettronico di una scuola
genitore = Elemento("Genitore", "entità esterna", "Internet")
docente = Elemento("Docente", "entità esterna", "Internet")
web = Elemento("Applicazione web", "processo", "DMZ")
api = Elemento("API dei voti", "processo", "rete interna")
db = Elemento("Database voti", "archivio", "rete interna")
log = Elemento("Registro eventi", "archivio", "rete interna")
email = Elemento("Servizio email", "entità esterna", "fornitore cloud")

ELEMENTI = [genitore, docente, web, api, db, log, email]
FLUSSI = [
    Flusso(genitore, web, "credenziali, richieste"),
    Flusso(web, genitore, "pagelle, assenze"),
    Flusso(docente, web, "voti inseriti"),
    Flusso(web, api, "chiamate con token"),
    Flusso(api, db, "query SQL"),
    Flusso(api, log, "eventi di audit"),
    Flusso(api, email, "notifiche ai genitori"),
]

minacce = []
for x in ELEMENTI + FLUSSI:
    for c in REGOLE[x.tipo]:
        if c == "R" and x.tipo == "archivio" and x is not log:
            continue                     # il ripudio riguarda gli archivi di registro
        minacce.append((x.tipo, x.nome, c))

print(f"{len(ELEMENTI)} elementi, {len(FLUSSI)} flussi, "
      f"{sum(f.attraversa_confine for f in FLUSSI)} attraversano un confine")
print(f"{len(minacce)} minacce generate\n")
conteggi = {c: sum(m[2] == c for m in minacce) for c in STRIDE}
print("per categoria:", ", ".join(f"{c} {n}" for c, n in conteggi.items()))

print("\nflussi che attraversano un confine (da esaminare per primi):")
for f in FLUSSI:
    if f.attraversa_confine:
        categorie = " ".join(c for _, n, c in minacce if n == f.nome)
        print(f"  {f.nome}\n      {f.da.zona} -> {f.a.zona}: {categorie}")

print("\ncontromisure tipiche (categoria, proprietà violata, difesa):")
for c, (en, it, proprieta) in STRIDE.items():
    print(f"  {c}  {proprieta:<14} {CONTROMISURE[c]}")
```

```text
7 elementi, 7 flussi, 5 attraversano un confine
46 minacce generate

per categoria: S 5, T 11, R 6, I 11, D 11, E 2

flussi che attraversano un confine (da esaminare per primi):
  Genitore -> Applicazione web (credenziali, richieste)
      Internet -> DMZ: T I D
  Applicazione web -> Genitore (pagelle, assenze)
      DMZ -> Internet: T I D
  Docente -> Applicazione web (voti inseriti)
      Internet -> DMZ: T I D
  Applicazione web -> API dei voti (chiamate con token)
      DMZ -> rete interna: T I D
  API dei voti -> Servizio email (notifiche ai genitori)
      rete interna -> fornitore cloud: T I D

contromisure tipiche (categoria, proprietà violata, difesa):
  S  autenticazione MFA, certificati, token firmati
  T  integrità      TLS, firme digitali, MAC, validazione
  R  non ripudio    registri a prova di manomissione
  I  riservatezza   cifratura, minimo privilegio, meno dati
  D  disponibilità  limiti di frequenza, quote, ridondanza
  E  autorizzazione controllo su ogni richiesta, sandbox
```

Anche un sistema piccolo produce 46 minacce potenziali: il lavoro vero inizia qui, quando il gruppo che conosce il sistema le esamina una per una, scarta quelle non realistiche e decide un trattamento per le altre. I cinque flussi che attraversano un confine sono il punto di partenza naturale: per ciascuno vanno discussi l'autenticazione delle due parti, la cifratura e l'integrità del canale e la resistenza al sovraccarico. Il flusso verso il servizio di posta, per esempio, porta dati personali fuori dall'organizzazione e solleva anche questioni contrattuali e di privacy (capitolo 38). Estensioni: aggiungere a ogni elemento attributi come "autentica le richieste" o "cifra i dati" e far generare la minaccia solo se il controllo manca; esportare il diagramma in formato DOT e disegnarlo con Graphviz; aggiungere le categorie di LINDDUN per i flussi che contengono dati personali.

### CVSS, EPSS e KEV

<p class="esercizio"><span class="lang">JS</span><span class="liv">◆◆</span> Realizza in JavaScript il calcolo del punteggio di base CVSS 3.1 secondo la specifica, verificalo su vulnerabilità reali e usalo con EPSS, il catalogo KEV e l'esposizione dei sistemi per ordinare i risultati di una scansione.</p>

Le formule sono quelle della specifica del FIRST: un sottopunteggio d'impatto calcolato da riservatezza, integrità e disponibilità, un sottopunteggio di sfruttabilità dato dal prodotto dei pesi delle altre metriche, e una combinazione che cambia se l'impatto esce dal componente vulnerabile (ambito *changed*). L'arrotondamento per eccesso a un decimale è definito con l'aritmetica intera, perché con la virgola mobile un valore come 4,0 potrebbe diventare 4,000000000000001 e quindi 4,1. I valori EPSS e l'appartenenza al catalogo KEV dei risultati della scansione sono di esempio: in un caso reale si scaricano ogni giorno dai siti del FIRST e della CISA.

```javascript
// cvss.mjs - punteggio di base CVSS 3.1 e priorità di correzione con EPSS e KEV
// eseguire con: node cvss.mjs

const PESI = {
  AV: { N: 0.85, A: 0.62, L: 0.55, P: 0.2 },     // vettore di attacco
  AC: { L: 0.77, H: 0.44 },                      // complessità
  UI: { N: 0.85, R: 0.62 },                      // interazione dell'utente
  CIA: { H: 0.56, L: 0.22, N: 0 },               // impatto su C, I, A
};
const PR = { U: { N: 0.85, L: 0.62, H: 0.27 },  // privilegi richiesti, che pesano
             C: { N: 0.85, L: 0.68, H: 0.5 } };  // di più se l'ambito cambia

// arrotondamento per eccesso a un decimale, come prescritto dalla specifica 3.1
// (lavora su interi per evitare gli errori della virgola mobile)
function roundup(x) {
  const n = Math.round(x * 100000);
  return n % 10000 === 0 ? n / 100000 : (Math.floor(n / 10000) + 1) / 10;
}

export function punteggio(vettore) {
  const parti = vettore.replace("CVSS:3.1/", "").split("/");
  const m = Object.fromEntries(parti.map((p) => p.split(":")));
  const [c, i, a] = [m.C, m.I, m.A].map((x) => PESI.CIA[x]);
  const iss = 1 - (1 - c) * (1 - i) * (1 - a);           // sottopunteggio d'impatto
  const impatto = m.S === "U"
    ? 6.42 * iss
    : 7.52 * (iss - 0.029) - 3.25 * (iss - 0.02) ** 15;
  const sfruttabilita = 8.22 * PESI.AV[m.AV] * PESI.AC[m.AC]
                        * PR[m.S][m.PR] * PESI.UI[m.UI];
  if (impatto <= 0) return 0;
  const somma = impatto + sfruttabilita;
  const base = m.S === "U" ? somma : 1.08 * somma;
  return roundup(Math.min(base, 10));
}

export function gravita(p) {
  if (p === 0) return "nessuna";
  if (p < 4) return "bassa";
  if (p < 7) return "media";
  if (p < 9) return "alta";
  return "critica";
}

// 1. verifica con vulnerabilità reali e i punteggi pubblicati dal NVD
const NOTE = [
  ["CVE-2021-44228 Log4Shell", "AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H", 10.0],
  ["CVE-2014-6271 Shellshock", "AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H", 9.8],
  ["CVE-2017-0144 EternalBlue", "AV:N/AC:H/PR:N/UI:N/S:U/C:H/I:H/A:H", 8.1],
  ["CVE-2016-5195 Dirty COW", "AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H", 7.8],
  ["CVE-2014-0160 Heartbleed", "AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:N/A:N", 7.5],
  ["CVE-2017-5753 Spectre v1", "AV:L/AC:H/PR:L/UI:N/S:C/C:H/I:N/A:N", 5.6],
];
console.log("verifica del calcolo con i punteggi del NVD");
for (const [nome, v, atteso] of NOTE) {
  const p = punteggio(v);
  const esito = p === atteso ? "ok" : `ERRORE, atteso ${atteso}`;
  console.log(`  ${nome.padEnd(27)} ${p.toFixed(1).padStart(4)}`
              + ` ${gravita(p).padEnd(8)} ${esito}`);
}

// 2. priorità di correzione per i risultati di una scansione (EPSS e KEV di esempio)
// id, descrizione, probabilità EPSS, nel catalogo KEV, esposto a Internet, vettore
const RISULTATI = [
  ["R1", "VPN, esecuzione di codice", 0.94, 1, 1,
   "AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H"],
  ["R2", "CMS, XSS memorizzato", 0.02, 0, 1,
   "AV:N/AC:L/PR:L/UI:R/S:C/C:L/I:L/A:N"],
  ["R3", "stampante, password di default", 0.61, 0, 0,
   "AV:A/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H"],
  ["R4", "libreria XML, DoS", 0.01, 0, 0,
   "AV:N/AC:L/PR:N/UI:N/S:U/C:N/I:N/A:H"],
  ["R5", "kernel, escalation locale", 0.12, 1, 0,
   "AV:L/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H"],
  ["R6", "browser obsoleto in aula", 0.04, 0, 0,
   "AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H"],
].map(([id, desc, epss, kev, esposto, v]) => ({ id, desc, epss, kev, esposto, v }));

function priorita(r) {
  if (r.kev && r.esposto) return [1, "entro 72 ore"];
  if (r.kev || r.epss >= 0.5) return [2, "entro 7 giorni"];
  if (r.p >= 7 || r.epss >= 0.1) return [3, "entro 30 giorni"];
  return [4, "prossimo ciclo"];
}

for (const r of RISULTATI) {
  r.p = punteggio(r.v);
  [r.livello, r.azione] = priorita(r);
}
const perCvss = [...RISULTATI].sort((a, b) => b.p - a.p).map((r) => r.id).join(" ");
console.log(`\nordine per solo punteggio CVSS: ${perCvss}`);
console.log("ordine per rischio (KEV, EPSS, esposizione, CVSS):");
console.log(`  ${"".padEnd(34)} CVSS  EPSS  KEV  correzione`);
RISULTATI.sort((a, b) => a.livello - b.livello || b.epss - a.epss || b.p - a.p);
for (const r of RISULTATI) {
  console.log(`  ${r.id} ${r.desc.padEnd(31)} ${r.p.toFixed(1).padStart(4)}`
              + `  ${r.epss.toFixed(2)}  ${r.kev ? "sì" : "no"}   ${r.azione}`);
}
```

```text
verifica del calcolo con i punteggi del NVD
  CVE-2021-44228 Log4Shell    10.0 critica  ok
  CVE-2014-6271 Shellshock     9.8 critica  ok
  CVE-2017-0144 EternalBlue    8.1 alta     ok
  CVE-2016-5195 Dirty COW      7.8 alta     ok
  CVE-2014-0160 Heartbleed     7.5 alta     ok
  CVE-2017-5753 Spectre v1     5.6 media    ok

ordine per solo punteggio CVSS: R1 R3 R6 R5 R4 R2
ordine per rischio (KEV, EPSS, esposizione, CVSS):
                                     CVSS  EPSS  KEV  correzione
  R1 VPN, esecuzione di codice        9.8  0.94  sì   entro 72 ore
  R3 stampante, password di default   8.8  0.61  no   entro 7 giorni
  R5 kernel, escalation locale        7.8  0.12  sì   entro 7 giorni
  R6 browser obsoleto in aula         8.8  0.04  no   entro 30 giorni
  R4 libreria XML, DoS                7.5  0.01  no   entro 30 giorni
  R2 CMS, XSS memorizzato             5.4  0.02  no   prossimo ciclo
```

Il calcolo coincide con i punteggi pubblicati dal NVD per tutte le sei vulnerabilità di prova, comprese quelle con l'ambito modificato. L'ordine per rischio è molto diverso da quello per solo CVSS. La vulnerabilità del kernel (R5) ha un punteggio più basso di quella del browser (R6), ma è nel catalogo KEV: viene sfruttata davvero, tipicamente come secondo passo di un attacco già entrato, e va corretta in una settimana. La stampante (R3) è raggiungibile solo dalla rete locale, ma l'EPSS alto segnala che gli attaccanti la cercano attivamente. Lo XSS del CMS (R2), pur esposto, ha gravità e probabilità basse e può attendere il ciclo ordinario. Estensioni: scaricare i dati EPSS reali (un file CSV giornaliero di qualche megabyte) e il catalogo KEV in JSON, e applicare il programma ai risultati di una vera scansione con OpenVAS o Nessus; realizzare l'albero di decisione completo di SSVC.

### Un registro dei rischi in SQL

<p class="esercizio"><span class="lang">SQL</span><span class="liv">◆◆</span> Crea con SQLite un registro dei rischi con asset, scenari e controlli; calcola con una vista il rischio inerente e quello residuo, produci la mappa di calore e l'elenco dei rischi oltre la soglia con i controlli ancora da attivare.</p>

I vincoli `CHECK` garantiscono che probabilità e impatto restino tra 1 e 5 e che il trattamento sia uno dei quattro ammessi; la vista `valutazione` calcola il rischio residuo sottraendo i livelli di riduzione dei soli controlli attivi, con le clausole `FILTER` delle funzioni di aggregazione (capitolo 19).

```sql
-- registro.sql - registro dei rischi di una scuola in SQLite
-- eseguire con: sqlite3 < registro.sql
.mode column
.headers on
PRAGMA foreign_keys = ON;

CREATE TABLE asset (
    id      INTEGER PRIMARY KEY,
    nome    TEXT NOT NULL UNIQUE,
    valore  INTEGER NOT NULL CHECK (valore BETWEEN 1 AND 5)   -- importanza
);
CREATE TABLE rischio (
    id           INTEGER PRIMARY KEY,
    asset_id     INTEGER NOT NULL REFERENCES asset(id),
    scenario     TEXT NOT NULL,
    probabilita  INTEGER NOT NULL CHECK (probabilita BETWEEN 1 AND 5),
    impatto      INTEGER NOT NULL CHECK (impatto BETWEEN 1 AND 5),
    responsabile TEXT NOT NULL,
    trattamento  TEXT NOT NULL DEFAULT 'da decidere'
        CHECK (trattamento IN ('da decidere', 'mitigare', 'trasferire',
                               'evitare', 'accettare'))
);
CREATE TABLE controllo (
    id        INTEGER PRIMARY KEY,
    rischio_id INTEGER NOT NULL REFERENCES rischio(id),
    nome      TEXT NOT NULL,
    riduce    TEXT NOT NULL CHECK (riduce IN ('probabilita', 'impatto')),
    di        INTEGER NOT NULL CHECK (di BETWEEN 1 AND 4),  -- livelli di riduzione
    stato     TEXT NOT NULL CHECK (stato IN ('attivo', 'pianificato'))
);

INSERT INTO asset VALUES
 (1, 'registro elettronico', 5), (2, 'posta della segreteria', 4),
 (3, 'rete Wi-Fi didattica', 2), (4, 'archivio documenti del personale', 5),
 (5, 'sito web istituzionale', 3);

INSERT INTO rischio (id, asset_id, scenario, probabilita, impatto, responsabile)
VALUES
 (1, 1, 'ransomware cifra il server dei voti',          3, 5, 'animatore digitale'),
 (2, 2, 'phishing ruba le credenziali della segreteria', 4, 4, 'DSGA'),
 (3, 4, 'furto di dati personali dal NAS',               2, 5, 'dirigente'),
 (4, 3, 'studenti accedono alla rete dei docenti',       4, 2, 'tecnico'),
 (5, 5, 'defacement del sito per una falla del CMS',     3, 3, 'tecnico'),
 (6, 1, 'guasto del server senza copia aggiornata',      2, 4, 'tecnico'),
 (7, 2, 'bonifico a un falso fornitore (BEC)',           2, 4, 'DSGA');

INSERT INTO controllo (rischio_id, nome, riduce, di, stato) VALUES
 (1, 'backup giornaliero offline e immutabile', 'impatto',     3, 'attivo'),
 (1, 'EDR sui server',                          'probabilita', 1, 'pianificato'),
 (2, 'MFA sulla posta',                         'probabilita', 2, 'attivo'),
 (2, 'formazione e simulazioni di phishing',    'probabilita', 1, 'attivo'),
 (3, 'cifratura del NAS e accessi nominativi',  'impatto',     2, 'pianificato'),
 (4, 'VLAN separate e 802.1X',                  'probabilita', 3, 'attivo'),
 (6, 'backup giornaliero offline e immutabile', 'impatto',     2, 'attivo'),
 (7, 'conferma telefonica dei cambi di IBAN',   'probabilita', 1, 'attivo');

-- rischio inerente e residuo: ogni controllo attivo abbassa la probabilità o
-- l'impatto del numero di livelli indicato, senza scendere sotto 1
CREATE VIEW valutazione AS
SELECT r.id, a.nome AS asset, r.scenario, r.probabilita AS p, r.impatto AS i,
       r.probabilita * r.impatto AS inerente,
       MAX(1, r.probabilita - COALESCE(SUM(c.di) FILTER (
               WHERE c.riduce = 'probabilita' AND c.stato = 'attivo'), 0)) AS p_res,
       MAX(1, r.impatto - COALESCE(SUM(c.di) FILTER (
               WHERE c.riduce = 'impatto' AND c.stato = 'attivo'), 0)) AS i_res,
       r.responsabile
FROM rischio r JOIN asset a ON a.id = r.asset_id
LEFT JOIN controllo c ON c.rischio_id = r.id
GROUP BY r.id;

.print '== registro: rischio inerente e residuo (propensione al rischio: 8)'
SELECT id, scenario, inerente, p_res * i_res AS residuo,
       CASE WHEN p_res * i_res > 8 THEN 'OLTRE SOGLIA'
            WHEN p_res * i_res > 4 THEN 'da monitorare'
            ELSE 'accettabile' END AS giudizio
FROM valutazione ORDER BY residuo DESC, inerente DESC;

.print ''
.print '== mappa di calore del rischio residuo (righe: P, colonne: impatto)'
SELECT p_res AS P,
       SUM(i_res = 1) AS I1, SUM(i_res = 2) AS I2, SUM(i_res = 3) AS I3,
       SUM(i_res = 4) AS I4, SUM(i_res = 5) AS I5
FROM valutazione GROUP BY p_res ORDER BY p_res DESC;

.print ''
.print '== rischi oltre soglia: responsabile e controlli ancora da attivare'
SELECT v.id, v.responsabile,
       COALESCE(GROUP_CONCAT(c.nome, '; '), '-- nessuno') AS pianificati
FROM valutazione v
LEFT JOIN controllo c ON c.rischio_id = v.id AND c.stato = 'pianificato'
WHERE v.p_res * v.i_res > 8
GROUP BY v.id;
```

```text
== registro: rischio inerente e residuo (propensione al rischio: 8)
id  scenario                                       inerente  residuo  giudizio
--  ---------------------------------------------  --------  -------  -------------
3   furto di dati personali dal NAS                10        10       OLTRE SOGLIA
5   defacement del sito per una falla del CMS      9         9        OLTRE SOGLIA
1   ransomware cifra il server dei voti            15        6        da monitorare
2   phishing ruba le credenziali della segreteria  16        4        accettabile
6   guasto del server senza copia aggiornata       8         4        accettabile
7   bonifico a un falso fornitore (BEC)            8         4        accettabile
4   studenti accedono alla rete dei docenti        8         2        accettabile

== mappa di calore del rischio residuo (righe: P, colonne: impatto)
P  I1  I2  I3  I4  I5
-  --  --  --  --  --
3  0   1   1   0   0
2  0   1   0   0   1
1  0   1   0   2   0

== rischi oltre soglia: responsabile e controlli ancora da attivare
id  responsabile  pianificati
--  ------------  --------------------------------------
3   dirigente     cifratura del NAS e accessi nominativi
5   tecnico       -- nessuno
```

Il registro rende visibile ciò che conta per la direzione. Il phishing della segreteria, il rischio inerente più alto, è stato ridotto dalla MFA e dalla formazione fino a un livello accettabile; il ransomware, grazie ai backup immutabili, resta solo da monitorare. Due rischi superano la propensione dichiarata: il furto di dati dal NAS, per cui esiste già un controllo pianificato ma non ancora attivo, e il defacement del sito, per cui nessuno ha previsto nulla. Sono le due decisioni da portare alla prossima riunione, ciascuna con il proprio responsabile. La mappa di calore della figura sulla matrice del rischio è stata disegnata con questi stessi dati. Estensioni: aggiungere la data del prossimo riesame e una query dei rischi scaduti; registrare con un trigger la storia delle valutazioni; collegare i controlli ai codici dell'allegato A della ISO/IEC 27001 o alle sottocategorie del NIST CSF.

## !Progetto del capitolo

!!! progetto "Progetto: analisi del rischio e piano di sicurezza di un istituto scolastico"
    **Obiettivo.** Condurre un'analisi del rischio completa per la propria scuola, o per un'organizzazione immaginaria ma realistica, e proporre un piano di miglioramento motivato da presentare alla direzione.

    **Requisiti.**

    1. Inventario degli asset principali (almeno quindici tra dati, sistemi, servizi e fornitori), con valore e responsabile, e definizione della propensione al rischio.
    2. Diagramma dei flussi di dati, con i confini di fiducia, di almeno un servizio importante, e modellazione delle minacce con STRIDE per elemento, discussa in gruppo.
    3. Un albero d'attacco per l'obiettivo che il gruppo ritiene più probabile, con costi stimati per le foglie.
    4. Registro dei rischi in SQL o in un foglio di calcolo, con almeno dodici scenari, rischio inerente e residuo, trattamento e responsabile; analisi quantitativa Monte Carlo dei tre rischi principali, con curva di superamento delle perdite.
    5. Profilo attuale e profilo obiettivo secondo le sei funzioni del NIST CSF 2.0, e confronto con il gruppo IG1 dei CIS Controls.
    6. Piano di continuità per il servizio più critico, con BIA, RPO, RTO, strategia di backup e un'esercitazione a tavolino su uno scenario di ransomware, con verbale.

    **Consegna.** Una relazione di massimo quindici pagine e una presentazione di dieci minuti per una direzione non tecnica, che chieda decisioni precise: quali investimenti, con quale costo e quale riduzione del rischio, e quali rischi accettare.

    **Valutazione suggerita.** Completezza dell'analisi (25%), qualità della modellazione delle minacce (20%), rigore della valutazione del rischio (25%), piano e continuità (15%), comunicazione alla direzione (15%).

## !Soluzioni degli esercizi di teoria

1. Portatile rubato: riservatezza (e disponibilità dei dati non salvati altrove). DDoS: disponibilità. Voto modificato: integrità (e responsabilità, se l'azione non è attribuibile). Ransomware con copia dei dati: disponibilità e riservatezza, ed eventualmente integrità.
2. Asset: le copie dei documenti d'identità e il servizio comunale. Minaccia: attaccanti che cercano dispositivi esposti, anche in modo automatico. Vulnerabilità: esposizione su Internet e password predefinita. Rischio: alta probabilità e impatto grave (furti d'identità, violazione del GDPR). Controlli: preventivo, togliere l'esposizione su Internet e cambiare la password con accessi nominativi; di rilevazione, registri degli accessi con avvisi sugli accessi anomali; di ripristino, backup isolato e procedura di gestione delle violazioni dei dati.
3. Minimo privilegio; progettazione aperta (sicurezza affidata alla segretezza); mediazione completa; impostazioni sicure per difetto.
4. Non sono indipendenti: la stessa vulnerabilità o lo stesso errore di configurazione li supera entrambi. Livelli indipendenti: autenticazione a più fattori resistente al phishing (passkey); rilevazione degli accessi anomali (paese nuovo, orari insoliti) con blocco automatico; formazione e procedura di segnalazione del phishing; scadenza breve delle sessioni e conferma per le operazioni critiche come la modifica dei voti.
5. Con la VPN si verificano le credenziali una volta, all'apertura del tunnel; poi la postazione è "dentro" la rete e raggiunge molti sistemi. Con lo zero trust ogni richiesta al registro viene autorizzata in base all'identità verificata (con MFA), allo stato del dispositivo (aggiornato, gestito, con EDR), al contesto (luogo, orario, comportamento) e alla risorsa richiesta, con il minimo privilegio; la docente raggiunge solo il registro, e un accesso sospetto può richiedere una nuova verifica.
6. Spoofing (falso punto d'accesso); repudiation, e anche tampering dei registri; information disclosure (e mancata mediazione completa); elevation of privilege; denial of service.
7. Ramo A: 10 + 0 = 10 €; ramo B: 2000 €; costo minimo 10 €. Senza MFA fatigue: 10 + 300 = 310 €. Con le passkey il phishing non funziona più: 200 + 300 = 500 € (o 200 + 0 se resta la MFA fatigue). La difesa più efficace interviene sul ramo più economico, e combinare le due misure moltiplica il costo per l'attaccante.
8. Moltiplica valori ordinali come se fossero misure; le classi sono larghe e mettono insieme scenari molto diversi; è soggettiva; non permette di confrontare rischi e costi né di sommare rischi. I due rischi non sono equivalenti: il primo è raro e grave (può mettere in crisi l'organizzazione), il secondo frequente e lieve (costo prevedibile, assorbibile); richiedono trattamenti diversi, come un'assicurazione per il primo e un controllo di processo per il secondo.
9. SLE = 200 000 × 0,6 = 120 000 €; ARO = 0,2; ALE = 24 000 €. Con il controllo ARO = 0,05, ALE = 6000 €, riduzione 18 000 €. ROSI = (18 000 − 9000) / 9000 = 100%: conviene, perché ogni euro speso ne fa risparmiare in media due.
10. Evitare: non raccogliere il dato (minimizzazione). Trasferire in parte (assicurazione) e mitigare (rilevazione dei fumi, sistema di spegnimento, backup fuori sede). Accettare o trasferire al fornitore dell'hosting con una CDN: il sito informativo ha un impatto limitato se resta fermo qualche ora. Mitigare: MFA, formazione, rilevazione degli accessi anomali.
11. AV:N raggiungibile dalla rete; AC:L attacco non complesso; PR:N nessun privilegio richiesto; UI:N nessuna interazione dell'utente; S:C l'impatto supera il componente vulnerabile (la libreria di log compromette l'intero server); C:H, I:H, A:H impatto alto su tutte e tre le proprietà. Il punteggio misura la gravità tecnica, non il contesto: se il componente non è usato, non è raggiungibile o protegge dati di poco valore, il rischio è diverso, e la probabilità di sfruttamento va stimata con EPSS, KEV e l'esposizione.
12. V2 per prima: sfruttata attivamente (KEV), probabilità alta, sistema esposto, anche se il CVSS è il più basso. Poi V4: esposta su Internet con probabilità significativa. Poi V3: gravità alta, molte postazioni, probabilità bassa ma non trascurabile. Infine V1: grave in teoria, ma improbabile e su un sistema interno poco importante.
13. Autorità (il dirigente), scarsità e urgenza (entro un'ora), riprova sociale (tutti gli altri istituti hanno già pagato), simpatia e impegno (conto su di te come sempre); l'impossibilità di telefonare impedisce la verifica. Controlli: conferma di ogni cambio di IBAN telefonando a un numero già presente in anagrafica; doppia approvazione dei pagamenti oltre una soglia; regola nota a tutti che nessuna urgenza giustifica l'eccezione alla procedura; etichetta automatica per le mail provenienti dall'esterno.
14. Registro durante l'anno: RPO 24 ore, RTO 8 ore, MTD qualche giorno; durante gli scrutini: RPO di poche ore e RTO di 1–2 ore, perché le scadenze sono fisse. Pagamenti online: RPO quasi nullo, RTO di minuti, MTD di poche ore. La replica copia immediatamente anche le cancellazioni, le corruzioni e la cifratura di un ransomware: protegge dai guasti dell'hardware, non dagli errori e dagli attacchi. 3-2-1-1-0: tre copie, due supporti diversi, una fuori sede, una isolata o immutabile, zero errori nelle prove di ripristino periodiche.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 20 ore: concetti, attori e principi (5 ore), modellazione delle minacce (4 ore), gestione del rischio (5 ore), controlli, framework e vulnerabilità (3 ore), fattore umano e continuità (3 ore), più il laboratorio.
    - **Giocare alla sicurezza**: il gioco di carte *Elevation of Privilege*, ideato da Adam Shostack e distribuito gratuitamente da Microsoft, insegna STRIDE in un'ora; *Backdoors & Breaches* permette di svolgere esercitazioni di risposta agli incidenti in classe; OWASP Cornucopia è la versione dedicata alle applicazioni web.
    - **Calibrare le stime**: prima dell'analisi quantitativa, far rispondere gli studenti a dieci domande di cultura generale con intervalli al 90% ("in che anno nacque Dante?"). Quasi tutti scoprono di essere troppo sicuri di sé, e capiscono perché le stime del rischio vanno espresse come intervalli.
    - **Un caso reale per lezione**: Equifax per la gestione delle vulnerabilità, NotPetya per la continuità, MGM per l'ingegneria sociale, Target (2013, attacco attraverso il fornitore degli impianti di climatizzazione) per la catena di fornitura. I rapporti ufficiali sono documenti didattici eccellenti.
    - **La scuola come caso di studio**: modellare le minacce del registro elettronico, della rete didattica o delle iscrizioni online coinvolge gli studenti e produce risultati utili per l'istituto, da condividere con il dirigente e l'animatore digitale.
    - **Errori comuni**: confondere vulnerabilità e rischio; considerare il CVSS una misura di rischio; dimenticare la disponibilità e l'errore umano tra le minacce; proporre solo controlli preventivi; trattare l'accettazione del rischio come una dimenticanza invece che come una decisione.
    - **Verifica**: esercizi 1–3, 6, 9 e 10 per lo scritto; 4, 5, 7, 8 e 11–14 per l'orale; il progetto come valutazione del modulo, con la presentazione alla "direzione" interpretata da docenti di altre materie.

## !Letture consigliate

- R. Anderson, *Security Engineering*, 3ª edizione, Wiley, 2020 (i capitoli sono disponibili gratuitamente sul sito dell'autore). Il riferimento più completo sulla progettazione di sistemi sicuri, con un'attenzione costante all'economia e al fattore umano.
- A. Shostack, *Threat Modeling: Designing for Security*, Wiley, e *Threats: What Every Engineer Should Learn from Star Wars*, Wiley, 2023.
- D. W. Hubbard, R. Seiersen, *How to Measure Anything in Cybersecurity Risk*, Wiley, 2023.
- J. H. Saltzer, M. D. Schroeder, "The Protection of Information in Computer Systems", *Proceedings of the IEEE*, 1975.
- NIST, *Cybersecurity Framework 2.0* e *SP 800-30 Rev. 1*; ISO/IEC 27001:2022 e 27005:2022; il Framework Nazionale per la Cybersecurity e la Data Protection (cybersecurityframework.it).
- ENISA, *Threat Landscape*, e Clusit, *Rapporto sulla sicurezza ICT in Italia*, pubblicati ogni anno.

