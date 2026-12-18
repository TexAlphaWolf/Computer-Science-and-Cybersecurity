<p class="lead">In un aereo, in un treno, in un dispositivo medico o in un satellite, un errore del software non produce una pagina d'errore ma può costare vite umane, missioni da centinaia di milioni di euro o capacità essenziali per un paese. Per questi sistemi l'informatica ha sviluppato metodi più rigorosi di quelli visti finora: norme che stabiliscono quanto deve essere verificato il software in base alle conseguenze di un suo guasto, linguaggi e regole di codifica restrittive, dimostrazioni matematiche di correttezza, architetture ridondanti che continuano a funzionare quando qualcosa si rompe. Questo capitolo li presenta a partire dagli incidenti che li hanno resi necessari, poi affronta due ambienti particolari, lo spazio, con le radiazioni che alterano i bit, e l'aviazione, e infine il dominio della difesa e della sicurezza nazionale, dove la sicurezza informatica diventa una questione strategica. È anche il capitolo in cui convergono molti fili del libro: architettura, linguaggi, logica, reti, crittografia e tutte le parti sulla sicurezza.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - riconoscere le cause ricorrenti degli incidenti dei sistemi critici a partire da casi storici;
    - descrivere le principali norme di sicurezza funzionale e il modo in cui classificano il software per livelli di criticità;
    - spiegare le regole di codifica, i linguaggi e le tecniche di analisi e verifica formale usati nei sistemi critici;
    - progettare architetture ridondanti e calcolarne l'affidabilità, distinguendo i guasti indipendenti da quelli di modo comune;
    - descrivere gli effetti delle radiazioni sull'elettronica e le contromisure, e le minacce ai sistemi spaziali e aeronautici;
    - inquadrare la sicurezza informatica nel dominio della difesa, con i suoi limiti legali ed etici.

## Quando il software può uccidere

### Lezioni dagli incidenti

Le regole dei sistemi critici sono state scritte, quasi sempre, dopo un incidente. Alcuni casi sono studiati in tutti i corsi di ingegneria.

- **Therac-25** (1985-1987): una macchina per radioterapia somministrò in sei occasioni dosi di radiazioni centinaia di volte superiori al previsto, causando almeno tre morti. La causa era una condizione di gara (capitolo 2) nel software, che si manifestava solo quando un operatore esperto modificava i dati molto rapidamente; i modelli precedenti avevano interblocchi hardware che impedivano la dose eccessiva, ma nel Therac-25 erano stati eliminati confidando nel software.
- **Ariane 5, volo 501** (4 giugno 1996): 37 secondi dopo il decollo il razzo deviò e si autodistrusse. Il software della piattaforma inerziale, riutilizzato dall'Ariane 4, convertiva un valore della velocità orizzontale da virgola mobile a 64 bit a intero a 16 bit; sull'Ariane 5, più veloce, il valore era troppo grande, la conversione generò un'eccezione e le due piattaforme ridondanti, con lo stesso software, si fermarono entrambe. La funzione che fallì non serviva più dopo il decollo.
- **Patriot a Dhahran** (25 febbraio 1991): una batteria antimissile non intercettò un missile che uccise 28 soldati. Il sistema contava il tempo in decimi di secondo con un'aritmetica a 24 bit, e un decimo non è rappresentabile esattamente in binario (capitolo 1): dopo cento ore di funzionamento continuo l'errore accumulato era di 0,34 secondi, sufficiente a cercare il bersaglio nel posto sbagliato.
- **Mars Climate Orbiter** (1999): la sonda si distrusse entrando nell'atmosfera di Marte perché un componente forniva gli impulsi dei motori in unità anglosassoni e un altro li interpretava nel Sistema internazionale.
- **Boeing 737 MAX** (2018-2019): due incidenti, con 346 morti, furono causati da un sistema di stabilizzazione che, basandosi su un solo sensore dell'angolo d'attacco guasto, spingeva ripetutamente il muso dell'aereo verso il basso; il sistema era poco documentato e i piloti non erano stati addestrati a riconoscerne il malfunzionamento.

I casi hanno cause tecniche diverse, ma lezioni comuni: il software va valutato **nel sistema** in cui opera, non da solo; il **riuso** è sicuro solo se le ipotesi del vecchio contesto valgono ancora; la **ridondanza** non protegge se le copie condividono lo stesso difetto; un **sensore singolo** non deve poter causare un disastro; e i fattori umani, organizzativi ed economici contano quanto quelli tecnici.

### La sicurezza funzionale

La **sicurezza funzionale** (*functional safety*) è la parte della sicurezza di un sistema che dipende dal corretto funzionamento dei suoi controlli, compreso il software. Le norme del settore seguono tutte lo stesso schema: si analizzano i **pericoli** e le loro conseguenze, si assegna a ogni funzione un **livello di integrità** in base alla gravità e alla probabilità del danno, e il livello determina quanto rigorosi devono essere lo sviluppo, la verifica e la documentazione.

| Settore | Norma | Livelli (dal meno al più critico) |
|---|---|---|
| generale, industria | IEC 61508 | SIL 1–4 |
| automobilistico | ISO 26262 | ASIL A–D |
| software avionico | DO-178C / ED-12C | DAL E–A |
| ferroviario | EN 50716 (già EN 50128) | SIL 0–4 |
| dispositivi medici | IEC 62304 | classi A–C |
| spazio (ESA) | standard ECSS | categorie di criticità D–A |

Per il software di livello DAL A, quello il cui malfunzionamento può causare la perdita dell'aereo, la DO-178C chiede per esempio che ogni requisito sia tracciato fino al codice e ai test, che ogni riga di codice risalga a un requisito, e che i test raggiungano la copertura **MC/DC** (*Modified Condition/Decision Coverage*): ogni condizione di ogni decisione deve essere mostrata capace di cambiarne da sola l'esito. Lo sviluppo segue tipicamente il **modello a V** (capitolo 39), in cui a ogni livello di progetto corrisponde un livello di verifica.

<figure>
<img src="fig/c41_v.svg" alt="">
<figcaption>Figura – Il modello a V: ogni fase di progetto, a sinistra, ha la propria fase di verifica, a destra, e la tracciabilità le collega.</figcaption>
</figure>

L'analisi dei pericoli usa tecniche consolidate: la **FMEA** (*Failure Mode and Effects Analysis*) parte da ogni componente e si chiede che cosa succede se si guasta in ciascun modo possibile; l'**analisi ad albero dei guasti** (FTA) parte dall'evento indesiderato e lo scompone, con porte logiche AND e OR (capitolo 3), nelle combinazioni di guasti che lo causano, calcolandone la probabilità; la **HAZOP**, usata negli impianti, esamina le deviazioni dei parametri di processo. Più recentemente Nancy Leveson ha proposto la **STPA**, che tratta la sicurezza come un problema di controllo del sistema intero, comprese le persone e le organizzazioni, e coglie meglio gli incidenti in cui nessun componente si è guastato ma le loro interazioni hanno prodotto un comportamento pericoloso.

## Costruire software di cui fidarsi

### Linguaggi e regole

Nei sistemi critici si usano sottoinsiemi ristretti dei linguaggi, che escludono i costrutti più difficili da verificare. Il più diffuso è **MISRA C** (capitolo 31). Altre regole tipiche sono: nessuna allocazione dinamica della memoria dopo l'inizializzazione, perché un'allocazione può fallire o frammentare la memoria in modo imprevedibile; nessuna ricorsione, perché rende impossibile calcolare in anticipo l'uso massimo dello stack; cicli con un limite superiore dimostrabile; tempi di esecuzione nel caso peggiore (**WCET**) calcolati e garantiti, perché un risultato giusto in ritardo è sbagliato. Gerard Holzmann, del Jet Propulsion Laboratory della NASA, ha riassunto lo spirito di queste regole in dieci punti, *The Power of 10*, che si possono verificare automaticamente.

Accanto al C, l'aerospazio e la difesa usano da decenni **Ada**, un linguaggio progettato su commissione del Dipartimento della difesa statunitense per i sistemi critici, con tipi molto rigorosi e controlli in esecuzione; il suo sottoinsieme **SPARK** permette di **dimostrare** con strumenti automatici l'assenza di errori in esecuzione, come overflow e accessi fuori dai limiti. Anche **Rust** (capitolo 31) sta entrando nel settore: nel 2023 un suo compilatore, Ferrocene, è stato qualificato per la ISO 26262 e la IEC 61508. Molto software di controllo, infine, non si scrive a mano ma si genera da **modelli**, con strumenti come SCADE e Simulink, i cui generatori di codice sono a loro volta qualificati: il codice dei comandi di volo di molti aerei Airbus nasce così.

### Analisi statica e metodi formali

I test, per quanto numerosi, possono mostrare la presenza degli errori, non la loro assenza, come osservava Edsger Dijkstra. Per i sistemi più critici si ricorre allora all'**analisi statica** fondata sull'interpretazione astratta (capitolo 31), che dimostra l'assenza di intere classi di errori in tutte le esecuzioni possibili: lo strumento Astrée è stato usato per dimostrare l'assenza di errori in esecuzione nel software dei comandi di volo dell'Airbus A380. Si usano poi i **metodi formali**, che descrivono il sistema e le sue proprietà in un linguaggio matematico e le verificano. Il **model checking** esplora tutti gli stati raggiungibili di un modello per verificare che nessuno violi una proprietà, e se ne trova uno restituisce la sequenza di passi che lo raggiunge, come fa il laboratorio con una tratta ferroviaria. La **dimostrazione di teoremi** assistita dal calcolatore (capitolo 3) permette di provare proprietà anche di sistemi con infiniti stati: così sono stati verificati il microkernel seL4 e il compilatore CompCert.

Esempi industriali non mancano. Il software di controllo dei treni senza conducente della linea 14 della metropolitana di Parigi, inaugurata nel 1998, è stato sviluppato con il **metodo B**, che produce il codice per raffinamenti successivi di una specifica formale, ciascuno dimostrato corretto; da allora non vi è stato trovato alcun errore. Amazon usa il linguaggio di specifica **TLA+** per verificare i protocolli dei suoi servizi distribuiti, e vi ha trovato errori sottili sfuggiti a ogni revisione. I metodi formali hanno però limiti: dimostrano che il codice rispetta la specifica, non che la specifica sia giusta, e richiedono competenze e tempo che li rendono convenienti solo per le parti più critiche.

### Ridondanza e tolleranza ai guasti

Nessun componente è perfetto, quindi i sistemi critici sono progettati per **tollerare i guasti**. Le architetture si descrivono con la notazione *MooN*, M su N: un sistema **1oo2** ha due canali e reagisce se anche uno solo segnala un pericolo, una scelta orientata alla sicurezza perché basta un canale per fermare l'impianto; un sistema **2oo3** confronta tre canali e segue la maggioranza, tollerando un guasto senza fermarsi. La **ridondanza modulare tripla** (TMR) applica il voto a maggioranza fino ai singoli bit, come nel laboratorio.

<figure>
<img src="fig/c41_ridondanza.svg" alt="">
<figcaption>Figura – Due architetture ridondanti. La ridondanza protegge dai guasti indipendenti, non da quelli che colpiscono tutti i canali insieme.</figcaption>
</figure>

La ridondanza ha un nemico: i **guasti di modo comune**, che colpiscono tutte le copie insieme, come il difetto software dell'Ariane 5. Per combatterli si usa la **diversità**: canali con hardware di produttori diversi, software scritto da gruppi diversi, talvolta in linguaggi diversi, alimentazioni e percorsi dei cavi separati. I calcolatori dei comandi di volo Airbus usano processori e software diversi per i calcolatori primari e secondari; lo Space Shuttle aveva quattro calcolatori con lo stesso software che votavano tra loro e un quinto, con software sviluppato separatamente, pronto a subentrare. Il laboratorio sull'affidabilità mostra un risultato controintuitivo: un sistema 2oo3 è più affidabile di un'unità sola solo finché ciascuna unità ha un'affidabilità superiore a 0,5, e per missioni molto lunghe senza manutenzione diventa peggiore. La ridondanza va quindi accompagnata da diagnostica, riparazione e sostituzione delle unità guaste, o da tecniche come lo *scrubbing* che riportano le copie in accordo prima che i guasti si accumulino.

## Lo spazio

### Un ambiente ostile per l'elettronica

Nello spazio l'elettronica è esposta a particelle cariche provenienti dal Sole, dai raggi cosmici e dalle fasce di radiazione intorno alla Terra. Una particella che attraversa un transistor può depositare abbastanza carica da **invertire un bit** di memoria o di un registro: è un *single event upset* (SEU), un errore temporaneo che non danneggia il circuito ma altera i dati. Effetti più gravi sono il *latch-up*, un cortocircuito che può distruggere il componente se l'alimentazione non viene interrotta in tempo, e la dose totale assorbita negli anni, che degrada lentamente i transistor. Gli stessi fenomeni, molto più rari, avvengono anche sulla Terra, ed è il motivo per cui i server usano memorie con codici di correzione degli errori.

Le contromisure si combinano su più livelli. Si usano processori **resistenti alle radiazioni**, come la famiglia LEON sviluppata per l'Agenzia spaziale europea o il RAD750 statunitense, costruiti con tecnologie meno sensibili e quindi molto più lenti e costosi dei processori commerciali. Le memorie sono protette da codici **EDAC** (*Error Detection And Correction*), come il codice di Hamming esteso del laboratorio, che corregge un bit sbagliato per parola e ne rileva due; lo **scrubbing** rilegge periodicamente tutta la memoria e corregge gli errori prima che se ne accumulino due nella stessa parola. I dati più importanti sono conservati in tre copie con voto a maggioranza, e un **watchdog** hardware riavvia il calcolatore se il software smette di rispondere. Il software stesso deve essere aggiornabile a distanza: le sonde Voyager, lanciate nel 1977, ricevono ancora oggi correzioni del software a oltre venti miliardi di chilometri. Con il **New Space**, la nuova industria spaziale commerciale, molte costellazioni di piccoli satelliti usano invece componenti commerciali economici, compensando la minore resistenza con ridondanza, schermature e satelliti di ricambio.

### La sicurezza informatica nello spazio

Un sistema spaziale ha tre segmenti: il **segmento spaziale**, con i satelliti; il **segmento di terra**, con i centri di controllo e le antenne; il **segmento utente**, con i ricevitori e i terminali. Ciascuno, e i collegamenti tra loro, ha le proprie minacce.

<figure>
<img src="fig/c41_spazio.svg" alt="">
<figcaption>Figura – I segmenti di un sistema spaziale e le principali minacce informatiche e radio.</figcaption>
</figure>

I segnali dei sistemi di navigazione satellitare come GPS e Galileo arrivano a terra debolissimi, e sono facili da **disturbare** (*jamming*) con un trasmettitore più potente o da **falsificare** (*spoofing*) con segnali costruiti ad arte che fanno calcolare al ricevitore una posizione o un'ora sbagliate. Dal 2022 le interferenze sono diventate frequentissime nelle aree di conflitto e nei paesi vicini, con conseguenze sull'aviazione civile e sulla navigazione marittima; poiché molte reti elettriche e di telecomunicazione usano il GPS anche come riferimento di tempo, il problema riguarda anche le infrastrutture a terra. La risposta europea è l'autenticazione dei segnali: il servizio **OSNMA** di Galileo, dichiarato operativo nell'estate 2025, firma i messaggi di navigazione con uno schema crittografico (capitolo 27) che permette ai ricevitori di riconoscere quelli falsi, mentre il servizio pubblico regolamentato (PRS), cifrato, è riservato agli utenti governativi.

Il caso più noto di attacco a un sistema satellitare colpì però il segmento di terra e gli utenti. Il **24 febbraio 2022**, all'inizio dell'invasione russa dell'Ucraina, un attacco alla rete del servizio KA-SAT di Viasat distribuì ai modem satellitari un malware distruttivo, AcidRain, che ne cancellò la memoria: decine di migliaia di terminali in Europa smisero di funzionare, tra cui quelli usati per la sorveglianza remota di circa 5.800 turbine eoliche in Germania. Il satellite non fu mai toccato. Le difese dei sistemi spaziali sono quindi in gran parte quelle di questo libro, applicate a un contesto particolare: autenticazione e cifratura dei comandi verso i satelliti, con standard come lo *Space Data Link Security* del CCSDS, segmentazione e monitoraggio delle reti di terra, aggiornamenti firmati dei terminali, gestione delle chiavi per missioni che durano decenni. Il settore spaziale rientra tra i soggetti essenziali della NIS2 (capitolo 38), e la Commissione europea ha proposto nel 2025 un regolamento specifico, l'*EU Space Act*, con requisiti di sicurezza informatica per gli operatori satellitari, ancora in discussione.

## L'aviazione

Gli aerei moderni sono reti di calcolatori. L'avionica integrata modulare (**IMA**) fa girare molte funzioni su pochi calcolatori condivisi, separandole con sistemi operativi a **partizioni** secondo lo standard ARINC 653, che garantiscono a ogni funzione la propria memoria e la propria quota di tempo di processore, così che un errore in una funzione meno critica non possa disturbare i comandi di volo. Le reti di bordo distinguono domini con diversi livelli di fiducia, dai sistemi di controllo dell'aereo a quelli per l'intrattenimento dei passeggeri, collegati solo attraverso dispositivi che controllano rigidamente i flussi.

La sicurezza informatica è entrata anche nella certificazione degli aerei: le norme DO-326A ed ED-202A chiedono di analizzare e mitigare le "interazioni elettroniche intenzionali non autorizzate" durante la progettazione. Molti protocolli aeronautici, però, sono nati senza autenticazione: le trasmissioni **ADS-B**, con cui gli aerei comunicano posizione e identità ai controllori e agli altri aerei, sono in chiaro e possono essere ricevute, e in linea di principio falsificate, con apparecchi radio economici; la loro sicurezza si basa sul confronto con i radar e le altre fonti indipendenti. A terra il settore è vulnerabile come qualsiasi altro: nel settembre 2025 un attacco ransomware a un fornitore dei sistemi di accettazione dei passeggeri bloccò per giorni le operazioni di check-in in diversi grandi aeroporti europei, tra cui Bruxelles, Berlino e Londra Heathrow. Nell'Unione Europea il regolamento **Part-IS** dell'EASA, pienamente applicabile dal febbraio 2026, impone a compagnie aeree, aeroporti, gestori del traffico aereo e organizzazioni di progettazione e manutenzione un sistema di gestione della sicurezza delle informazioni, con l'analisi dei rischi per la sicurezza del volo e la notifica degli incidenti.

## La difesa e la sicurezza nazionale

### Il dominio cibernetico

Nel 2016 la NATO ha riconosciuto il ciberspazio come **dominio operativo**, accanto a terra, mare, aria e spazio, e molti Stati hanno costituito comandi militari dedicati; in Italia è il **Comando per le Operazioni in Rete** (COR) della Difesa. Il Centro di eccellenza della NATO per la cooperazione nella difesa cibernetica, a Tallinn, fondato nel 2008, organizza ogni anno *Locked Shields*, una delle più grandi esercitazioni di difesa al mondo, in cui squadre di molti paesi proteggono reti e sistemi industriali simulati da attacchi realistici, e ha promosso il *Manuale di Tallinn*, uno studio di esperti su come il diritto internazionale, compreso il diritto internazionale umanitario, si applichi alle operazioni nel ciberspazio. I conflitti recenti hanno mostrato operazioni informatiche affiancate a quelle militari, come gli attacchi alla rete elettrica ucraina (capitolo 37) e a Viasat, ma anche i loro limiti: effetti spesso temporanei, difficili da prevedere e da circoscrivere.

### Regole particolari

Il lavoro nella difesa e nelle infrastrutture strategiche ha regole proprie. Le **informazioni classificate** si trattano solo con un'abilitazione di sicurezza personale (in Italia il nulla osta di sicurezza, rilasciato dopo verifiche approfondite), in sistemi e locali accreditati, su reti separate da Internet. Le apparecchiature che le elaborano devono limitare le **emissioni elettromagnetiche** da cui si potrebbero ricostruire i dati, secondo le norme note come TEMPEST. Le reti **isolate** (*air gap*) riducono molto i rischi, ma non li azzerano, come ha mostrato Stuxnet, entrato in un impianto isolato attraverso chiavette USB (capitolo 37). Molte tecnologie, dai sistemi crittografici agli strumenti di sorveglianza delle reti, sono beni **a duplice uso**, la cui esportazione richiede un'autorizzazione secondo l'Intesa di Wassenaar e il regolamento europeo 2021/821. I prodotti destinati a questi ambienti sono spesso valutati secondo i **Common Criteria**, la norma internazionale ISO/IEC 15408, a diversi livelli di garanzia, e la sicurezza della **catena di fornitura**, compresa l'origine dei componenti elettronici, è oggetto di controlli specifici, come quelli previsti in Italia dal Perimetro di sicurezza nazionale cibernetica (capitolo 38).

L'Europa sta investendo molto in questo settore, dalla costellazione di comunicazioni sicure IRIS² ai programmi comuni di difesa, e l'Italia vi partecipa con un'industria aerospaziale e della difesa tra le principali del continente. Per chi studia informatica e sicurezza è un campo di lavoro ampio, che richiede competenze di tutto ciò che questo libro tratta e, più che altrove, la consapevolezza delle responsabilità: le stesse tecniche che proteggono un sistema possono servire a colpirne un altro, e le scelte di chi le sviluppa e le usa sono vincolate dalla legge, dal diritto internazionale e dall'etica professionale discussa nel capitolo 38.

## !Riepilogo

- Gli incidenti storici (Therac-25, Ariane 501, Patriot, Mars Climate Orbiter, 737 MAX) insegnano a valutare il software nel sistema, a verificare le ipotesi del riuso, a evitare i guasti di modo comune e i sensori singoli, e a considerare i fattori umani e organizzativi.
- Le norme di sicurezza funzionale (IEC 61508, ISO 26262, DO-178C, EN 50716, IEC 62304, ECSS) assegnano un livello di integrità a ogni funzione in base ai pericoli, e il livello stabilisce il rigore di sviluppo, verifica e documentazione; il modello a V collega progetto e verifica con la tracciabilità.
- FMEA, alberi dei guasti, HAZOP e STPA servono ad analizzare i pericoli.
- Il software critico si scrive con sottoinsiemi ristretti (MISRA C, Power of 10), linguaggi rigorosi (Ada e SPARK, Rust), generazione da modelli qualificata, tempi di esecuzione garantiti.
- Analisi statica e metodi formali (model checking, dimostrazione di teoremi, metodo B, TLA+) dimostrano proprietà su tutte le esecuzioni, ma solo rispetto alla specifica.
- La ridondanza (1oo2, 2oo3, TMR) tollera i guasti indipendenti; contro quelli di modo comune serve la diversità, e senza riparazione o scrubbing i guasti si accumulano.
- Nello spazio le radiazioni invertono i bit: si usano processori resistenti, codici EDAC, scrubbing, copie votate e watchdog.
- La sicurezza spaziale riguarda segmento spaziale, di terra e utente: disturbo e falsificazione dei segnali di navigazione, contrastati dall'autenticazione OSNMA di Galileo, e attacchi alle reti di terra come quello a KA-SAT nel 2022.
- L'aviazione separa le funzioni con partizioni e domini di rete, certifica la sicurezza informatica con DO-326A ed ED-202A e, in Europa, la gestisce con la Part-IS dell'EASA.
- Nella difesa il ciberspazio è un dominio operativo, con regole proprie su informazioni classificate, emissioni, beni a duplice uso, certificazioni e catena di fornitura, entro i limiti della legge e del diritto internazionale.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Per ciascuno degli incidenti del Therac-25, dell'Ariane 501 e del Mars Climate Orbiter indica la causa tecnica e una pratica che l'avrebbe prevenuta.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>2.</b> Il Patriot accumulava un errore di 0,34 secondi dopo cento ore. Spiega perché un decimo non è rappresentabile esattamente in binario e perché l'errore cresce con il tempo di funzionamento. Quali due rimedi erano possibili?</p>
<p class="esercizio"><span class="liv">◆</span> <b>3.</b> Che cos'è la sicurezza funzionale? Che cosa hanno in comune SIL, ASIL e DAL, e che cosa determina il livello assegnato a una funzione?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Per la decisione <code>if (a &amp;&amp; (b || c))</code> trova un insieme minimo di casi di prova che soddisfi la copertura MC/DC, motivando ogni caso.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Confronta FMEA e albero dei guasti: da dove parte ciascuna analisi e in quale direzione procede? Che cosa aggiunge la STPA?</p>
<p class="esercizio"><span class="liv">◆</span> <b>6.</b> Perché nel software critico si vietano l'allocazione dinamica dopo l'inizializzazione e la ricorsione? Che cos'è il WCET e perché è importante?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> "I test possono mostrare la presenza degli errori, non la loro assenza." Spiega la frase e come la affrontano interpretazione astratta e model checking. Quale limite hanno anche i metodi formali?</p>
<p class="esercizio"><span class="liv">◆</span> <b>8.</b> Spiega la differenza tra un'architettura 1oo2 e una 2oo3. Quale privilegia la sicurezza e quale la disponibilità?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Con unità di affidabilità R indipendenti, scrivi le formule dell'affidabilità di 1oo2 e 2oo3 e mostra per quali valori di R il sistema 2oo3 è peggiore di una sola unità.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Che cos'è un guasto di modo comune? Fai tre esempi e indica per ciascuno una forma di diversità che lo contrasta.</p>
<p class="esercizio"><span class="liv">◆</span> <b>11.</b> Che cos'è un single event upset? Descrivi tre contromisure a livelli diversi e spiega a che cosa serve lo scrubbing.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Descrivi i tre segmenti di un sistema spaziale e, per ciascuno, una minaccia e una difesa. Che cosa insegna il caso KA-SAT del 2022?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Che differenza c'è tra disturbo e falsificazione di un segnale di navigazione satellitare? Come aiuta l'autenticazione OSNMA, e perché non protegge dal disturbo?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> Perché i sistemi operativi a partizioni (ARINC 653) sono importanti nell'avionica integrata, e quali principi di sicurezza dei capitoli 26 e 28 applicano?</p>

## !Laboratorio di programmazione

I laboratori richiedono un compilatore C e Python 3, senza librerie esterne. I guasti sono simulati con generatori pseudocasuali a seme fisso, così che i risultati siano ripetibili.

### Ridondanza modulare tripla

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆</span> Simula mille variabili colpite da inversioni casuali di bit durante una missione e confronta una copia singola, tre copie con voto alla lettura e tre copie con scrubbing periodico.</p>

Il voto a maggioranza bit a bit si calcola con una sola espressione logica: un bit del risultato vale 1 se vale 1 in almeno due copie. Lo scrubbing riscrive periodicamente le tre copie con il valore votato.

```c
/* tmr.c - ridondanza modulare tripla contro i bit invertiti dalle radiazioni
 * (SEU, single event upset): una variabile, tre copie, voto a maggioranza bit a bit,
 * e "scrubbing" periodico che riscrive le copie con il valore votato. */
#include <stdio.h>
#include <stdint.h>

static uint64_t stato = 88172645463325252ULL;           /* xorshift64: seme fisso */
static uint64_t casuale(void)
{
    stato ^= stato << 13; stato ^= stato >> 7; stato ^= stato << 17;
    return stato;
}

static uint32_t vota(uint32_t a, uint32_t b, uint32_t c)
{
    return (a & b) | (a & c) | (b & c);              /* maggioranza su ogni bit */
}

/* N variabili per T passi; i SEU colpiscono bit e copie a caso */
static void prova(const char *nome, int copie, int ogni_scrub)
{
    enum { N = 1000, T = 10000 };
    static uint32_t m[N][3];
    const uint32_t valore = 0xCAFE1234u;
    long sbagliate = 0;
    for (int i = 0; i < N; i++)
        m[i][0] = m[i][1] = m[i][2] = valore;
    for (int t = 1; t <= T; t++) {
        uint64_t r = casuale();          /* in media un SEU per copia di ogni */
        if (r % 10 < (uint64_t)copie)    /* variabile in tutta la missione     */
            m[(r >> 8) % N][(r >> 40) % copie] ^= 1u << ((r >> 20) % 32);
        if (ogni_scrub && t % ogni_scrub == 0)
            for (int i = 0; i < N; i++)
                m[i][0] = m[i][1] = m[i][2] = vota(m[i][0], m[i][1], m[i][2]);
    }
    for (int i = 0; i < N; i++) {
        uint32_t letto = copie == 1 ? m[i][0] : vota(m[i][0], m[i][1], m[i][2]);
        sbagliate += letto != valore;
    }
    printf("%-38s %4ld su %d variabili sbagliate\n", nome, sbagliate, N);
}

int main(void)
{
    prova("una copia", 1, 0);
    prova("tre copie, voto solo alla lettura", 3, 0);
    prova("tre copie, scrubbing ogni 100 passi", 3, 100);
    prova("tre copie, scrubbing ogni 10 passi", 3, 10);
    return 0;
}
```

```text
una copia                               624 su 1000 variabili sbagliate
tre copie, voto solo alla lettura        83 su 1000 variabili sbagliate
tre copie, scrubbing ogni 100 passi       3 su 1000 variabili sbagliate
tre copie, scrubbing ogni 10 passi        0 su 1000 variabili sbagliate
```

Con una sola copia quasi due variabili su tre risultano sbagliate alla fine della missione. Le tre copie riducono l'errore di sette volte, ma non lo eliminano: nel lungo periodo, in 83 variabili due copie sono state colpite nello stesso bit o in bit diversi, e il voto non basta più, perché i guasti si sono accumulati. Lo scrubbing ripristina l'accordo prima che arrivi il secondo guasto: più è frequente, meno variabili si perdono. È lo stesso risultato del laboratorio sull'affidabilità: la ridondanza funziona davvero solo se accompagnata dalla riparazione. Estensioni: proteggere anche il voto, che nella realtà è a sua volta soggetto ai guasti; misurare quanti passi di scrubbing servono per ogni tasso di guasti; confrontare il costo in memoria e in tempo con il codice di correzione del prossimo laboratorio.

### Un codice di correzione degli errori

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Realizza il codice di Hamming esteso (8,4), che corregge un bit errato e ne rileva due, e usalo per proteggere un messaggio di telemetria in cui si invertono 0, 1 o 2 bit per parola.</p>

Ogni gruppo di quattro bit di dati diventa una parola di otto bit, con tre bit di controllo nelle posizioni 1, 2 e 4 e un bit di parità complessiva. La **sindrome**, calcolata in ricezione, indica la posizione del bit sbagliato; la parità complessiva distingue un errore singolo da uno doppio.

```python
"""secded.py - codice di Hamming esteso (8,4): corregge un bit sbagliato e ne rileva
due, come le memorie ECC dei computer di bordo, applicato a un messaggio."""
import random

random.seed(7)


def codifica(d):
    """4 bit di dati -> 8 bit: p1 p2 d1 p4 d2 d3 d4 + parità complessiva"""
    d1, d2, d3, d4 = [(d >> i) & 1 for i in (3, 2, 1, 0)]
    p1, p2, p4 = d1 ^ d2 ^ d4, d1 ^ d3 ^ d4, d2 ^ d3 ^ d4
    bit = [p1, p2, d1, p4, d2, d3, d4]
    return bit + [sum(bit) % 2]


def decodifica(b):
    s = (b[0] ^ b[2] ^ b[4] ^ b[6]) | (b[1] ^ b[2] ^ b[5] ^ b[6]) << 1 \
        | (b[3] ^ b[4] ^ b[5] ^ b[6]) << 2          # sindrome: posizione dell'errore
    parita_ok = sum(b) % 2 == 0
    if s and parita_ok:
        return None, "due errori: rilevati, non correggibili"
    b = b[:]
    if s:
        b[s - 1] ^= 1                               # un errore: si corregge
    stato = "corretto" if s or not parita_ok else "integro"
    return b[2] << 3 | b[4] << 2 | b[5] << 1 | b[6], stato


messaggio = "TELEMETRIA OK"
parole = [codifica(n) for ch in messaggio.encode() for n in (ch >> 4, ch & 15)]
for errori in (0, 1, 2):
    ricevute = []
    for p in parole:
        p = p[:]
        for pos in random.sample(range(8), errori):
            p[pos] ^= 1
        ricevute.append(p)
    risultati = [decodifica(p) for p in ricevute]
    if any(v is None for v, _ in risultati):
        testo = "(messaggio scartato: richiesta di ritrasmissione)"
    else:
        nib = [v for v, _ in risultati]
        testo = bytes(a << 4 | b for a, b in zip(nib[::2], nib[1::2])).decode()
    stati = sorted({s for _, s in risultati})
    print(f"bit invertiti in ogni parola: {errori} -> {testo}")
    print(f"   esito delle parole: {', '.join(stati)}")
```

```text
bit invertiti in ogni parola: 0 -> TELEMETRIA OK
   esito delle parole: integro
bit invertiti in ogni parola: 1 -> TELEMETRIA OK
   esito delle parole: corretto
bit invertiti in ogni parola: 2 -> (messaggio scartato: richiesta di ritrasmissione)
   esito delle parole: due errori: rilevati, non correggibili
```

Un errore per parola viene corretto in modo trasparente, e il messaggio arriva integro. Con due errori il codice non sa più quale bit correggere, ma se ne accorge: invece di consegnare dati sbagliati, scarta il messaggio e ne chiede la ritrasmissione. È la proprietà SECDED (*Single Error Correction, Double Error Detection*) delle memorie dei server e dei satelliti, che pagano un bit su due di ridondanza in questo esempio, uno su nove (72,64) nei moduli reali. Estensioni: realizzare il codice (72,64); invertire tre bit e osservare che il codice può sbagliare la correzione; aggiungere lo scrubbing di una memoria simulata e misurare quanti errori doppi si evitano.

### Affidabilità delle architetture ridondanti

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Calcola, con le formule e con una simulazione Monte Carlo, l'affidabilità di 1oo1, 1oo2 e 2oo3 per missioni di durata crescente, con unità che si guastano con un tasso costante.</p>

L'affidabilità di un'unità con tasso di guasto λ costante per una missione di durata t vale R = e<sup>−λt</sup>. Le formule dei sistemi ridondanti si ricavano dal calcolo delle probabilità (capitolo 23): 1oo2 funziona se non si guastano entrambe le unità, 1 − (1 − R)<sup>2</sup>; 2oo3 se ne funzionano almeno due, 3R<sup>2</sup> − 2R<sup>3</sup>.

```python
"""affidabilita.py - affidabilità di architetture ridondanti con guasti casuali a
tasso costante: formule della teoria contro una simulazione Monte Carlo."""
import math
import random

random.seed(1)
LAMBDA = 1e-4                    # guasti per ora: MTBF di 10.000 ore per unità


def r(t):
    """probabilità che un'unità funzioni ancora al tempo t"""
    return math.exp(-LAMBDA * t)


FORMULE = {"1oo1 (una unità)": lambda R: R,
           "1oo2 (basta una su due)": lambda R: 1 - (1 - R) ** 2,
           "2oo3 (voto due su tre)": lambda R: 3 * R**2 - 2 * R**3}
SERVONO = {"1oo1 (una unità)": (1, 1), "1oo2 (basta una su due)": (1, 2),
           "2oo3 (voto due su tre)": (2, 3)}


def monte_carlo(nome, t, prove=100_000):
    k, n = SERVONO[nome]                       # servono k unità funzionanti su n
    ok = sum(sum(random.expovariate(LAMBDA) > t for _ in range(n)) >= k
             for _ in range(prove))
    return ok / prove


for ore in (100, 1_000, 10_000, 20_000):
    intestazione = f"missione di {ore:,} ore (R di un'unità = {r(ore):.4f})"
    print(intestazione.replace(",", "."))
    for nome, f in FORMULE.items():
        print(f"   {nome:24} formula {f(r(ore)):.4f}  "
              f"simulazione {monte_carlo(nome, ore):.4f}")
```

```text
missione di 100 ore (R di un'unità = 0.9900)
   1oo1 (una unità)         formula 0.9900  simulazione 0.9899
   1oo2 (basta una su due)  formula 0.9999  simulazione 0.9999
   2oo3 (voto due su tre)   formula 0.9997  simulazione 0.9997
missione di 1.000 ore (R di un'unità = 0.9048)
   1oo1 (una unità)         formula 0.9048  simulazione 0.9060
   1oo2 (basta una su due)  formula 0.9909  simulazione 0.9906
   2oo3 (voto due su tre)   formula 0.9746  simulazione 0.9751
missione di 10.000 ore (R di un'unità = 0.3679)
   1oo1 (una unità)         formula 0.3679  simulazione 0.3692
   1oo2 (basta una su due)  formula 0.6004  simulazione 0.6019
   2oo3 (voto due su tre)   formula 0.3064  simulazione 0.3038
missione di 20.000 ore (R di un'unità = 0.1353)
   1oo1 (una unità)         formula 0.1353  simulazione 0.1356
   1oo2 (basta una su due)  formula 0.2524  simulazione 0.2509
   2oo3 (voto due su tre)   formula 0.0500  simulazione 0.0500
```

Per missioni brevi entrambe le architetture ridondanti migliorano molto l'affidabilità, e la simulazione conferma le formule. Il 2oo3, però, peggiora più in fretta: quando l'affidabilità di un'unità scende sotto 0,5, è più probabile che due unità su tre siano guaste, e il sistema diventa peggiore di una sola unità, fino a un'affidabilità del 5% contro il 13,5% della singola unità a ventimila ore. Il 2oo3 è la scelta giusta per missioni brevi o con manutenzione, come un aereo che torna a terra ogni giorno, non per una sonda che deve funzionare dieci anni senza riparazioni, dove si preferiscono le **riserve** che entrano in servizio solo al guasto dell'unità attiva. Estensioni: modellare le riserve fredde, che non si guastano finché sono spente; aggiungere un guasto di modo comune con probabilità β (modello beta) e misurarne l'effetto; calcolare il tempo medio fino al guasto di ogni architettura.

### Verifica formale di una logica di sicurezza

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆◆</span> Scrivi un piccolo model checker che esplori con una visita in ampiezza tutti gli stati raggiungibili di una tratta ferroviaria a binario unico con due treni, e verifica due logiche di consenso alla partenza.</p>

Lo stato comprende la posizione di ciascun treno e i segnali; per ogni stato si generano tutte le mosse possibili. La logica ingenua dà via libera a un treno se, al momento della richiesta, non vede l'altro in tratta; la logica a gettone, ispirata al **bastone pilota** usato storicamente sulle ferrovie, permette di entrare in tratta solo a chi possiede l'unico gettone, che si consegna all'arrivo.

```python
"""blocco.py - verifica esaustiva (model checking) di due logiche per una tratta
ferroviaria a binario unico tra le stazioni A e B, percorsa da un treno per parte.
Si esplorano TUTTI gli stati raggiungibili e si cerca quello in cui i due treni
sono insieme sulla tratta."""
from collections import deque

# un treno è "fermo" in stazione, "in tratta" o "arrivato" dall'altra parte


def ingenua(s):
    """ogni stazione dà via libera se crede la tratta libera; la notizia di un
    ingresso arriva all'altra stazione con un messaggio che può tardare"""
    treni, libera, messaggi = s           # libera: (vista da A, vista da B)
    for i in (0, 1):
        if treni[i] == "fermo" and libera[i]:      # via libera e ingresso
            t = list(treni); t[i] = "in tratta"
            v = list(libera); v[i] = False
            yield (f"{'AB'[i]}: via libera, treno in tratta",
                   (tuple(t), tuple(v), messaggi | {1 - i}))
        if treni[i] == "in tratta":      # arrivo dall'altra parte
            t = list(treni); t[i] = "arrivato"
            yield f"treno di {'AB'[i]} arrivato", (tuple(t), libera, messaggi)
        if i in messaggi:                          # consegna del messaggio
            v = list(libera); v[i] = False
            yield (f"messaggio consegnato a {'AB'[i]}",
                   (treni, tuple(v), messaggi - {i}))


def gettone(s):
    """come il "bastone pilota" delle ferrovie: un solo gettone, e solo chi lo
    possiede può dare via libera; lo cede quando il proprio treno è arrivato"""
    treni, chi, in_viaggio = s            # chi: stazione che ha il gettone (0/1/None)
    for i in (0, 1):
        if treni[i] == "fermo" and chi == i:
            t = list(treni); t[i] = "in tratta"
            yield f"{'AB'[i]}: via libera con il gettone", (tuple(t), i, in_viaggio)
        if treni[i] == "in tratta":
            t = list(treni); t[i] = "arrivato"
            yield f"treno di {'AB'[i]} arrivato", (tuple(t), chi, in_viaggio)
        if chi == i and treni[i] != "in tratta" and treni[1 - i] == "fermo":
            yield f"{'AB'[i]} spedisce il gettone", (treni, None, 1 - i)
    if in_viaggio is not None:
        yield f"gettone consegnato a {'AB'[in_viaggio]}", (treni, in_viaggio, None)


def verifica(nome, iniziale, mosse):
    padre, coda = {iniziale: None}, deque([iniziale])
    while coda:
        s = coda.popleft()
        if s[0] == ("in tratta", "in tratta"):              # proprietà violata
            passi = []
            while padre[s]:
                s, mossa = padre[s]
                passi.append(mossa)
            print(f"{nome}: COLLISIONE POSSIBILE dopo {len(passi)} passi")
            for k, m in enumerate(reversed(passi), 1):
                print(f"   {k}. {m}")
            return
        for mossa, n in mosse(s):
            if n not in padre:
                padre[n] = (s, mossa)
                coda.append(n)
    print(f"{nome}: sicura in tutti i {len(padre)} stati raggiungibili")
    if any(s[0] == ("arrivato", "arrivato") for s in padre):
        print("   ed entrambi i treni possono completare il viaggio")


verifica("logica ingenua", (("fermo", "fermo"), (True, True), frozenset()), ingenua)
verifica("logica a gettone", (("fermo", "fermo"), 0, None), gettone)
```

```text
logica ingenua: COLLISIONE POSSIBILE dopo 2 passi
   1. A: via libera, treno in tratta
   2. B: via libera, treno in tratta
logica a gettone: sicura in tutti i 16 stati raggiungibili
   ed entrambi i treni possono completare il viaggio
```

Il model checker trova in due passi la sequenza che porta alla collisione con la logica ingenua: entrambi i treni chiedono il consenso mentre la tratta è libera, entrambi lo ottengono, e partono. È una condizione di gara, la stessa del Therac-25, e un test che provasse i due treni uno alla volta non la troverebbe mai. La logica a gettone è invece sicura in tutti gli stati raggiungibili, e il controllo di **vivezza** conferma che non si blocca: entrambi i treni possono completare il viaggio. Gli strumenti professionali, come SPIN, NuSMV e TLA+, fanno lo stesso su modelli con milioni o miliardi di stati, con tecniche per ridurne il numero. Estensioni: aggiungere un terzo treno o una stazione intermedia; modellare la perdita del gettone e verificare che il sistema resti sicuro, anche se bloccato; scrivere lo stesso modello in TLA+ o Promela.

## !Progetto del capitolo

!!! progetto "Progetto: un sottosistema critico dalla specifica alla verifica"
    **Obiettivo.** Sviluppare con il rigore di un sistema critico un piccolo sottosistema di controllo simulato, per esempio la gestione di un passaggio a livello o il controllo di temperatura di un'incubatrice, dalla analisi dei pericoli alla verifica.

    **Requisiti.**

    1. Analisi dei pericoli con FMEA e un albero dei guasti dell'evento più grave, e assegnazione motivata di un livello di integrità.
    2. Requisiti numerati, con una matrice di tracciabilità verso progetto, codice e test.
    3. Codice in C conforme a un sottoinsieme di regole MISRA o Power of 10, controllato con almeno due strumenti di analisi statica, oppure in Rust o in Ada/SPARK.
    4. Test con copertura MC/DC delle decisioni principali, misurata con uno strumento.
    5. Un modello della logica di sicurezza verificato con un model checker (il laboratorio, TLA+ o SPIN), con le proprietà di sicurezza e di vivezza.
    6. Un'architettura ridondante giustificata con il calcolo dell'affidabilità e la discussione dei guasti di modo comune.

    **Consegna.** Il repository con il codice, i modelli e i risultati delle analisi, e un dossier di sicurezza che argomenti perché il sistema è accettabilmente sicuro.

    **Valutazione suggerita.** Analisi dei pericoli e requisiti (25%), codice e analisi statica (25%), test e copertura (20%), verifica formale (20%), architettura (10%).

## !Soluzioni degli esercizi di teoria

1. Therac-25: condizione di gara nel software, aggravata dall'eliminazione degli interblocchi hardware; analisi della concorrenza, revisione indipendente e mantenimento di barriere fisiche indipendenti dal software. Ariane 501: conversione con overflow nel software riutilizzato, su entrambe le piattaforme; riesame delle ipotesi del riuso con le traiettorie del nuovo razzo e gestione delle eccezioni che non spenga il sistema per una funzione inutile. Mars Climate Orbiter: unità di misura incoerenti tra componenti; specifiche delle interfacce con le unità esplicite, tipi che le portano con sé, verifiche incrociate dei dati.
2. 1/10 in binario è 0,000110011… periodico, quindi un registro a 24 bit lo tronca con un piccolo errore; il tempo si otteneva moltiplicando il numero di decimi contati per quel valore troncato, quindi l'errore cresce in proporzione ai decimi trascorsi. Rimedi: riavviare periodicamente il sistema, come si raccomandò in seguito, o calcolare il tempo con un'aritmetica esatta (contatore intero, o maggiore precisione), come fece la correzione del software.
3. La parte della sicurezza che dipende dal corretto funzionamento dei sistemi di controllo, software compreso. Sono tutti livelli di integrità che graduano il rigore richiesto; il livello si assegna con l'analisi dei pericoli, in base alla gravità del danno e alla sua probabilità (e, nell'automobile, alla controllabilità da parte del conducente).
4. Quattro casi bastano: (V,V,F) → V e (F,V,F) → F mostrano l'effetto di a; (V,V,F) → V e (V,F,F) → F quello di b; (V,F,V) → V e (V,F,F) → F quello di c. L'insieme {(V,V,F), (F,V,F), (V,F,F), (V,F,V)} copre MC/DC, contro gli otto casi di tutte le combinazioni.
5. La FMEA parte dai componenti e procede verso gli effetti (dal basso verso l'alto); l'albero dei guasti parte dall'evento indesiderato e scende verso le cause, combinandole con porte logiche. La STPA considera il sistema come una struttura di controllo, comprese persone e organizzazione, e trova gli incidenti dovuti a interazioni pericolose senza guasti dei componenti.
6. L'allocazione dinamica può fallire o frammentare la memoria in modo imprevedibile; la ricorsione rende difficile limitare l'uso dello stack. Il WCET è il tempo di esecuzione nel caso peggiore: nei sistemi in tempo reale un risultato in ritardo è un guasto, quindi deve essere garantito che ogni compito termini entro la sua scadenza.
7. I test provano solo i casi eseguiti, mentre gli stati possibili sono di solito troppi. L'interpretazione astratta ragiona su approssimazioni di tutti i valori possibili e dimostra l'assenza di intere classi di errori; il model checking esplora tutti gli stati di un modello finito. Il limite: dimostrano la conformità alla specifica o al modello, che potrebbero essere sbagliati o incompleti.
8. 1oo2: due canali, basta uno per attivare la funzione di sicurezza; un guasto pericoloso di un canale non impedisce l'arresto, ma un guasto che dà falsi allarmi ferma l'impianto: privilegia la sicurezza. 2oo3: tre canali e voto a maggioranza; un canale guasto, in qualsiasi modo, viene superato dagli altri: privilegia la disponibilità mantenendo la sicurezza.
9. R<sub>1oo2</sub> = 1 − (1 − R)<sup>2</sup> = 2R − R<sup>2</sup>; R<sub>2oo3</sub> = 3R<sup>2</sup> − 2R<sup>3</sup>. Si ha 3R<sup>2</sup> − 2R<sup>3</sup> < R per 0 < R < 0,5: dividendo per R, 2R<sup>2</sup> − 3R + 1 > 0, cioè (2R − 1)(R − 1) > 0, vero per R < 0,5.
10. Un guasto che colpisce più canali ridondanti per una causa comune. Un difetto software identico in tutte le copie: software diverso sviluppato da gruppi diversi. Un'alimentazione comune: alimentazioni separate. Un incendio o un'inondazione in un locale: separazione fisica di canali e cavi. Anche un errore di manutenzione ripetuto su tutte le unità: procedure e persone diverse.
11. L'inversione di un bit causata da una particella carica, senza danni permanenti. Contromisure: componenti resistenti alle radiazioni (tecnologia), codici EDAC sulle memorie (dati), copie con voto e watchdog (architettura e software). Lo scrubbing rilegge e corregge periodicamente la memoria, evitando che gli errori singoli, correggibili, si accumulino diventando doppi.
12. Spaziale (satelliti): comandi falsificati, contro cui servono autenticazione e cifratura dei comandi. Terra (centri di controllo, antenne): intrusioni nelle reti, contro cui servono segmentazione, monitoraggio e gestione degli accessi. Utente (terminali, ricevitori): malware o falsificazione dei segnali, contro cui servono aggiornamenti firmati e autenticazione dei segnali. KA-SAT insegna che il satellite può restare intatto mentre l'attacco al segmento di terra mette fuori uso migliaia di terminali.
13. Il disturbo copre il segnale con rumore, e il ricevitore non calcola la posizione; la falsificazione trasmette segnali credibili ma falsi, e il ricevitore calcola una posizione sbagliata senza accorgersene. OSNMA autentica i messaggi di navigazione con firme, quindi permette di riconoscere quelli falsificati; contro il disturbo non può nulla, perché senza segnale non c'è nulla da autenticare: servono antenne direzionali, sensori inerziali e altre fonti di posizione e tempo.
14. Permettono a funzioni di diversa criticità di condividere lo stesso calcolatore senza interferire: ogni partizione ha memoria e tempo di processore garantiti, quindi un errore in una funzione meno critica non può disturbare i comandi di volo. Applicano la difesa in profondità, la separazione e l'isolamento, il minimo privilegio (ogni partizione accede solo alle proprie risorse e comunica solo attraverso canali definiti) e la mediazione completa da parte del sistema operativo.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 16 ore: incidenti e sicurezza funzionale (4 ore), linguaggi, analisi e metodi formali (4 ore), ridondanza e affidabilità (3 ore), spazio e aviazione (3 ore), difesa (2 ore), più il laboratorio e il progetto.
    - **Prerequisiti**: rappresentazione dei numeri del capitolo 1, concorrenza del capitolo 2, logica del capitolo 3, probabilità del capitolo 23, sicurezza del software del capitolo 31 e ingegneria del software del capitolo 39.
    - **Partire dagli incidenti**: i rapporti ufficiali dell'Ariane 501 e del Therac-25 sono brevi e leggibili; farli analizzare a gruppi, cercando le cause tecniche e organizzative, introduce meglio di ogni definizione le idee del capitolo.
    - **Collegamenti con l'industria**: molte aziende aerospaziali, ferroviarie e automobilistiche italiane offrono visite, testimonianze e tirocini; un ingegnere che racconti la certificazione di un sistema reale rende concreto il modello a V.
    - **Taglio difensivo**: la parte sulla difesa va trattata con equilibrio, presentando fatti, istituzioni e regole e lasciando spazio alla discussione sui limiti etici e legali; nessuna attività pratica riguarda sistemi reali.
    - **Errori comuni**: credere che la ridondanza basti sempre; confondere sicurezza funzionale e sicurezza informatica, che oggi vanno analizzate insieme; pensare che un software verificato formalmente non possa sbagliare; ignorare i fattori umani.
    - **Verifica**: esercizi 1, 3, 6, 8, 9 e 11 per lo scritto; 2, 4, 5, 7, 10 e 12–14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- N. Leveson, *Engineering a Safer World*, MIT Press, 2011, disponibile gratuitamente, e il suo rapporto sul Therac-25.
- J. L. Lions (presidente), *Ariane 5 Flight 501 Failure – Report by the Inquiry Board*, ESA, 1996.
- G. J. Holzmann, *The Power of 10: Rules for Developing Safety-Critical Code*, IEEE Computer, 2006.
- J. C. Knight, *Fundamentals of Dependable Computing for Software Engineers*, CRC Press, 2012.
- C. Baier, J.-P. Katoen, *Principles of Model Checking*, MIT Press, 2008.
- ENISA, *Space Threat Landscape*, 2025, sulle minacce ai sistemi spaziali.

