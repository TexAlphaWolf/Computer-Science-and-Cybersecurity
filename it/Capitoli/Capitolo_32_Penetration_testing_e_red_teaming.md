<p class="lead">Il modo più convincente di sapere se una difesa funziona è metterla alla prova, guardando i propri sistemi con gli occhi di chi li vorrebbe attaccare. È il lavoro dei penetration tester e dei red team: professionisti che, con un'autorizzazione scritta e regole precise, cercano le debolezze di un'organizzazione prima che le trovino i criminali, e le descrivono in un rapporto che serve a correggerle. Questo capitolo presenta la professione dal punto di vista del metodo e della responsabilità: i tipi di verifica, il quadro legale, la ricognizione con le fonti aperte e il fenomeno dei domini sosia, la scansione, il modo di dimostrare un rischio senza causare danni, l'ingegneria sociale, il red teaming e i test guidati dalla minaccia richiesti al settore finanziario europeo, fino al rapporto finale. Le tecniche di attacco vere e proprie restano a livello di principio: per approfondirle servono percorsi dedicati, laboratori autorizzati e la guida di professionisti.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - distinguere vulnerability assessment, penetration test, red teaming e purple teaming;
    - spiegare perché l'autorizzazione è la condizione che separa una verifica da un reato, e che cosa contengono le regole d'ingaggio;
    - descrivere le fasi di una verifica secondo le principali metodologie;
    - condurre una ricognizione con fonti aperte su un'organizzazione propria e difenderla dai domini sosia;
    - interpretare i risultati di una scansione e i limiti degli scanner di vulnerabilità;
    - descrivere i test guidati dalla minaccia di TIBER-EU e DORA;
    - scrivere un rapporto utile sia alla direzione sia ai tecnici.

## Che cos'è una verifica di sicurezza

### Dal vulnerability assessment al red teaming

Con il nome generico di "penetration test" si indicano attività molto diverse, che rispondono a domande diverse. Un **vulnerability assessment** risponde alla domanda "quali debolezze note sono presenti?": strumenti automatici confrontano le versioni dei servizi e le configurazioni con i database delle vulnerabilità (capitolo 31), e un analista elimina i falsi positivi. Un **penetration test** risponde a "fin dove arriverebbe un attaccante?": un professionista verifica a mano le debolezze, le combina e misura l'impatto reale, su un perimetro definito e in un tempo limitato, di solito da una a tre settimane. Un'attività di **red teaming** risponde a "la nostra organizzazione si accorgerebbe di un attacco, e come reagirebbe?": un gruppo emula per settimane o mesi un avversario realistico, con obiettivi precisi e senza che i difensori siano avvisati, mettendo alla prova persone e processi oltre che la tecnologia. Il **purple teaming**, infine, fa lavorare insieme attaccanti e difensori, tecnica per tecnica, per migliorare il rilevamento.

| Attività | Domanda | Durata tipica | Chi lo sa | Risultato |
|---|---|---|---|---|
| vulnerability assessment | quali debolezze note ci sono? | giorni | tutti | elenco delle vulnerabilità |
| penetration test | fin dove si arriva? | 1–3 settimane | i tecnici coinvolti | percorsi d'attacco e rimedi |
| red teaming | ci accorgiamo di un attacco? | settimane o mesi | pochissime persone | capacità di rilevamento e risposta |
| purple teaming | quali tecniche rileviamo? | giorni | tutti | regole di rilevamento migliorate |

Le verifiche si classificano anche in base a quanto il verificatore sa in partenza. In una prova **a scatola nera** parte solo dal nome dell'organizzazione, come un attaccante esterno; in una prova **a scatola bianca** dispone di documentazione, codice sorgente e credenziali; la prova **a scatola grigia**, con un account da utente normale, è la più comune, perché simula il caso realistico di un attaccante che ha già rubato le credenziali di un dipendente e permette di usare bene il tempo, che in una verifica è sempre limitato.

### Le regole del gioco: l'autorizzazione

La differenza tra un penetration tester e un criminale non sta negli strumenti, che sono spesso gli stessi, ma nell'**autorizzazione**. Il codice penale italiano punisce con l'articolo 615-ter chi si introduce abusivamente in un sistema informatico protetto da misure di sicurezza, o vi si mantiene contro la volontà di chi ha il diritto di escluderlo, e con gli articoli 615-quater, 617-quater e 635-bis e seguenti la detenzione abusiva di codici d'accesso, l'intercettazione delle comunicazioni e il danneggiamento di dati e sistemi; la legge 90 del 2024 ha inasprito le pene. Non conta che l'intenzione sia buona: provare una vulnerabilità sul sito di un'azienda senza il suo consenso è un reato, anche se poi la si segnala (per la segnalazione corretta si veda la divulgazione coordinata del capitolo 31).

L'autorizzazione deve venire da chi ha davvero il potere di darla, per tutti i sistemi coinvolti, e deve essere **scritta**. Le **regole d'ingaggio** (*rules of engagement*) la accompagnano e stabiliscono:

- il **perimetro**: indirizzi, domini, applicazioni e sedi compresi, e soprattutto quelli esclusi;
- le **finestre temporali** in cui si può operare, e i sistemi da non toccare negli orari critici;
- le **tecniche ammesse e vietate**: per esempio niente negazione del servizio, niente ingegneria sociale verso certe persone, niente modifiche ai dati di produzione;
- i **contatti di emergenza**, da chiamare subito se si scopre un'intrusione reale in corso o se un sistema smette di funzionare;
- il **trattamento dei dati** incontrati, che spesso sono dati personali soggetti al GDPR (capitolo 38): minimizzazione, cifratura, cancellazione al termine;
- le **terze parti**: un servizio cloud o un fornitore esterno non diventa verificabile solo perché il cliente lo usa, e i grandi fornitori pubblicano le proprie politiche su che cosa i clienti possono provare.

Il documento di autorizzazione, firmato, va tenuto a portata di mano durante tutta l'attività: è ciò che il verificatore mostrerà a una guardia giurata durante una prova fisica, o al responsabile di un sistema che ha notato attività sospette.

### Le metodologie

Una verifica professionale segue un metodo documentato, che la rende ripetibile e confrontabile. Le metodologie più usate sono il **PTES** (*Penetration Testing Execution Standard*), la guida **NIST SP 800-115** sulle verifiche tecniche di sicurezza, l'**OSSTMM** dell'ISECOM, e per le applicazioni la **OWASP Web Security Testing Guide** già vista nel capitolo 30. Tutte descrivono sostanzialmente le stesse fasi.

<figure>
<img src="fig/c32_fasi.svg" alt="">
<figcaption>Figura – Le fasi di una verifica. L'accordo iniziale definisce che cosa si può fare; la verifica delle correzioni, alla fine, chiude il ciclo e misura il miglioramento.</figcaption>
</figure>

Dopo l'**accordo** viene la **ricognizione**, che raccoglie informazioni sull'organizzazione e sui suoi sistemi; l'**analisi** individua le debolezze e decide quali vale la pena verificare; la **verifica** dimostra in modo controllato che una debolezza è reale; la fase di **impatto** misura fin dove la debolezza permette di arrivare; il **rapporto** comunica i risultati. Le fasi centrali non sono lineari: ogni scoperta, come una credenziale trovata in un documento, apre nuove strade da esplorare. Per il red teaming si usano inoltre la matrice **MITRE ATT&CK** (capitolo 33), che descrive le tecniche degli avversari reali e permette di pianificare un'emulazione realistica, e i quadri per i test guidati dalla minaccia descritti più avanti.

## La ricognizione

### Le fonti aperte

La **OSINT** (*Open Source Intelligence*) è la raccolta di informazioni da fonti pubblicamente accessibili. Nella ricognizione **passiva** nessun pacchetto raggiunge i sistemi del bersaglio: si consultano fonti terze, e l'organizzazione non può accorgersene. Proprio per questo l'OSINT è anche la prima attività di ogni attaccante reale, ed è uno degli esercizi più utili che un'organizzazione possa fare su se stessa.

<figure>
<img src="fig/c32_osint.svg" alt="">
<figcaption>Figura – Le principali fonti di informazioni aperte su un'organizzazione. Molte di esse sono state pubblicate dall'organizzazione stessa, spesso senza rendersene conto.</figcaption>
</figure>

Il **DNS** (capitolo 8) e i registri della **Certificate Transparency** (capitolo 27) rivelano i nomi dei server: ogni certificato emesso da un'autorità pubblica viene registrato in archivi consultabili da chiunque, e con esso i nomi di sottodomini come `vpn.`, `test.` o `gestionale.` che nessuno aveva pensato di nascondere. I dati di registrazione dei domini (WHOIS, oggi RDAP) e i registri delle imprese indicano società collegate e fornitori. Il **sito web** e i documenti pubblicati contengono nomi, ruoli e, nei **metadati**, nomi utente, versioni del software e percorsi di server interni, come mostra il laboratorio. I **social network professionali** permettono di ricostruire l'organigramma e il formato degli indirizzi email (`nome.cognome@`), che è il primo ingrediente di una campagna di phishing. I **motori di ricerca dei dispositivi**, come Shodan e Censys, interrogano periodicamente tutto Internet e sanno quali servizi un'organizzazione espone; i depositi di codice pubblici contengono talvolta file di configurazione con password e chiavi; le raccolte di credenziali sottratte in precedenti violazioni indicano quali account sono già compromessi.

Le informazioni sulle persone sono dati personali, anche quando sono pubbliche: una verifica raccoglie solo ciò che serve agli obiettivi concordati, lo conserva in modo sicuro e lo cancella alla fine. Per un'organizzazione la lezione è ridurre ciò che espone senza necessità: pulire i metadati prima di pubblicare, non usare nomi interni nei certificati pubblici quando si può evitare, controllare i depositi di codice con strumenti di ricerca dei segreti (capitolo 36).

### I domini sosia e il typosquatting

Il **typosquatting** consiste nel registrare domini che assomigliano a quello di un'organizzazione, contando sugli errori di battitura degli utenti o sulla loro disattenzione. Le varianti seguono regole precise: l'**omissione** di un carattere (`bancaesmpio.it`), la **ripetizione** (`bancaessempio.it`), lo **scambio** di due lettere adiacenti, la sostituzione con un **tasto vicino** sulla tastiera (`bamcaesempio.it`), l'aggiunta di un **trattino** o di una parola rassicurante (`bancaesempio-login.it`), un diverso **dominio di primo livello** (`bancaesempio.com`). Gli **omoglifi** sfruttano caratteri che a vista sono identici: con i nomi di dominio internazionalizzati (IDN), una `а` cirillica al posto della `a` latina produce un nome indistinguibile sullo schermo ma diverso nel DNS, dove viaggia nella forma ASCII chiamata *punycode* (`xn--…`). Il **bitsquatting**, infine, registra i nomi che differiscono di un solo bit, per raccogliere le richieste corrotte da errori di memoria dei dispositivi.

I domini sosia servono a pagine di phishing che imitano il sito originale, a raccogliere le email inviate per errore all'indirizzo sbagliato, a distribuire malware e, nei registri dei pacchetti software come npm e PyPI, a far installare per errore una libreria malevola con un nome simile a una famosa (capitolo 36). Per questo la ricerca dei sosia fa parte sia della ricognizione di un red team, che li usa nelle campagne di phishing simulate, sia delle attività difensive di **protezione del marchio**. Le difese sono:

- la **registrazione preventiva** delle varianti più probabili e dei principali domini di primo livello;
- il **monitoraggio continuo** dei domini registrati di recente e dei nuovi certificati nei registri della Certificate Transparency, come nel laboratorio;
- le procedure di **riassegnazione** dei registri, come la procedura UDRP per i domini generici e quella del Registro .it per i domini italiani, e la segnalazione ai fornitori di hosting per la chiusura delle pagine di phishing;
- l'autenticazione della posta con **SPF, DKIM e DMARC** (capitolo 8), che impedisce di usare il dominio vero come mittente e rende più evidenti i sosia;
- i browser, che mostrano in punycode i nomi che mescolano alfabeti diversi;
- la **formazione** degli utenti a controllare l'indirizzo prima di inserire le credenziali, e soprattutto le **passkey** (capitolo 28), che non funzionano su un dominio diverso da quello per cui sono state create.

### La ricognizione attiva e la scansione

Nella ricognizione **attiva** il verificatore interagisce con i sistemi del bersaglio, e lascia tracce nei loro registri. Lo strumento di base è la **scansione delle porte**, che stabilisce quali servizi sono raggiungibili. Una scansione TCP di tipo *connect* tenta di completare la stretta di mano a tre vie (capitolo 8) su ogni porta: se il sistema risponde con SYN-ACK la porta è **aperta**, se risponde con RST è **chiusa**, se non risponde affatto è **filtrata** da un firewall che scarta i pacchetti. Le scansioni *SYN*, che non completano la connessione, sono più veloci e meno visibili nei registri delle applicazioni, ma richiedono privilegi di amministratore per costruire i pacchetti. Lo strumento di riferimento è **Nmap**, che aggiunge il riconoscimento dei servizi e delle loro versioni dai **banner** e dalle risposte, come fa in piccolo il laboratorio.

!!! attenzione "Solo nel perimetro autorizzato"
    Una scansione è una prova attiva: va eseguita solo sui sistemi compresi nell'autorizzazione. Anche sulla propria rete, una scansione aggressiva può disturbare apparati fragili come stampanti, sistemi industriali (capitolo 37) e dispositivi medici, che vanno esclusi o provati con grande cautela.

Gli **scanner di vulnerabilità**, come Greenbone OpenVAS e Nessus, aggiungono a questa ricerca migliaia di controlli che confrontano versioni e configurazioni con le vulnerabilità note. Sono indispensabili per coprire reti grandi, ma producono **falsi positivi**, per esempio quando una distribuzione Linux ha corretto un difetto senza cambiare il numero di versione del pacchetto, e **falsi negativi**, perché non conoscono le applicazioni sviluppate su misura né gli errori di logica. Il valore di un professionista sta proprio nel separare i risultati reali da quelli apparenti, e nel trovare ciò che gli strumenti non vedono. Per le applicazioni web la ricognizione prosegue con l'esplorazione delle pagine, delle API e dei parametri, secondo le tecniche del capitolo 30.

## Dalla vulnerabilità all'impatto

### Verificare senza danneggiare

Trovata una probabile vulnerabilità, il verificatore deve dimostrare che è reale e misurarne le conseguenze. È la fase più delicata, perché si opera su sistemi in produzione. La regola è scegliere sempre la **prova meno invasiva** che basti a convincere: leggere un file innocuo invece di un archivio di dati personali, creare un file di testo con un nome concordato invece di modificare la configurazione, interrompere la verifica di un'iniezione SQL non appena si è dimostrato di poter leggere il nome del database. Si evitano le tecniche che possono bloccare un servizio, si annota ogni azione con data e ora, così da poter distinguere le proprie attività da quelle di un vero attaccante, e si rimuove al termine tutto ciò che è stato installato. Se durante la verifica si scoprono segni di un'intrusione reale, o dati di particolare delicatezza, ci si ferma e si avvisano subito i contatti di emergenza.

Esistono strumenti che raccolgono moduli già pronti per verificare vulnerabilità note, come il framework Metasploit, e proxy per esaminare e modificare il traffico delle applicazioni web, come Burp Suite e OWASP ZAP. Sono strumenti professionali e potenti, il cui uso responsabile si impara in corsi e laboratori dedicati, su macchine costruite apposta per essere attaccate.

### Il percorso di un attacco

Raramente una singola vulnerabilità basta a raggiungere l'obiettivo; molto più spesso il risultato di una verifica è un **percorso**, cioè una catena di debolezze ciascuna delle quali, presa da sola, sembrava di gravità modesta. Un esempio tipico: i metadati di un documento pubblico rivelano il formato dei nomi utente; una pagina di accesso senza limite ai tentativi permette di provare le password più comuni; un account trovato così, privo di autenticazione a più fattori, apre la VPN; all'interno, una condivisione di rete leggibile da tutti contiene uno script con la password di un account di servizio con privilegi elevati nel dominio Active Directory (capitolo 35). Nessun anello della catena è eccezionale, ma l'insieme porta da Internet al controllo della rete. Per questo un rapporto efficace mostra i percorsi oltre ai singoli difetti, e indica i punti in cui interrompere la catena costa meno: spesso basta l'autenticazione a più fattori, o la rimozione di un'unica credenziale salvata in chiaro.

Molte verifiche moderne partono dall'ipotesi che il perimetro sia già stato superato (*assume breach*): al verificatore viene dato un computer aziendale con l'account di un dipendente, come se un attaccante avesse già avuto successo con il phishing, e la domanda diventa che cosa riesce a raggiungere da lì. È un'ipotesi realistica, visto che il furto di credenziali e il phishing sono da anni tra i principali vettori d'ingresso, e concentra il tempo della verifica sulle difese interne, che sono spesso le più deboli.

### L'ingegneria sociale

L'**ingegneria sociale** mette alla prova le persone e i processi: email di phishing simulate, telefonate in cui il verificatore si presenta come il supporto tecnico (*vishing*), tentativi di entrare fisicamente negli uffici seguendo un dipendente o con un falso badge. Il rapporto M-Trends 2026 di Mandiant indica il phishing vocale come il secondo vettore d'ingresso più frequente nelle intrusioni del 2025, dopo lo sfruttamento di vulnerabilità: gli aggressori telefonano all'help desk fingendosi dipendenti per farsi reimpostare password e fattori di autenticazione.

Le campagne simulate richiedono cautele particolari, perché coinvolgono persone che non sanno di essere messe alla prova. Si concordano con la direzione e con il responsabile della protezione dei dati, e se necessario con le rappresentanze dei lavoratori; si evitano pretesti che sfruttano emozioni forti, come premi in denaro, licenziamenti o problemi di salute; i risultati si presentano in forma aggregata, senza mai additare o punire i singoli. La misura più importante non è quanti cliccano, che dipende soprattutto da quanto è credibile il messaggio, ma **quanti segnalano**, e quanto in fretta: un'organizzazione in cui le segnalazioni arrivano al SOC in pochi minuti può bloccare una campagna reale prima che faccia danni.

## Red team e test guidati dalla minaccia

### Red team e purple team

Un esercizio di **red teaming** emula un avversario specifico, scelto in base alla **threat intelligence** sul settore dell'organizzazione: un gruppo criminale che diffonde ransomware, un gruppo che ruba proprietà intellettuale. Gli obiettivi sono espressi in termini di attività dell'organizzazione, come "accedere ai sistemi dei pagamenti" o "leggere la posta del direttore finanziario", e la squadra usa le tecniche di quell'avversario, in modo discreto, per settimane. I difensori, il **blue team**, non sono avvisati: l'esercizio misura la loro capacità di accorgersene e di reagire. Un piccolo **white team** conosce tutto, fa da arbitro, garantisce la sicurezza delle operazioni e può fermare l'esercizio in qualsiasi momento.

<figure>
<img src="fig/c32_squadre.svg" alt="">
<figcaption>Figura – Le squadre di un esercizio. Il purple teaming mette in comune ciò che red e blue team hanno imparato.</figcaption>
</figure>

Il **purple teaming** rovescia l'impostazione: attaccanti e difensori lavorano nella stessa stanza. Il red team esegue una tecnica alla volta, scelta dalla matrice ATT&CK; il blue team controlla se è stata registrata, se ha prodotto un allarme e se l'allarme era comprensibile; insieme migliorano le regole di rilevamento e ripetono la prova. Esistono raccolte di piccoli test pronti, come Atomic Red Team, che riproducono singole tecniche in modo sicuro. È il modo più efficiente di trasformare un esercizio offensivo in un miglioramento misurabile della difesa, e si collega direttamente al lavoro del SOC descritto nel capitolo 33.

### TIBER-EU e DORA

Nel settore finanziario i test guidati dalla minaccia sono diventati un obbligo. Il quadro **TIBER-EU** (*Threat Intelligence-Based Ethical Red Teaming*), pubblicato dalla Banca centrale europea nel 2018 e adottato in Italia come TIBER-IT da Banca d'Italia, Consob e IVASS, definisce come condurre un red teaming su sistemi di produzione di importanza critica. Il regolamento europeo **DORA** (*Digital Operational Resilience Act*), applicato dal 17 gennaio 2025, obbliga le entità finanziarie più rilevanti a eseguire questi **test di penetrazione guidati dalla minaccia** (TLPT) almeno ogni tre anni; le norme tecniche di dettaglio sono contenute nel regolamento delegato (UE) 2025/1190, e nel febbraio 2025 TIBER-EU è stato aggiornato per allinearsi a esse.

Un test di questo tipo ha tre fasi. Nella **preparazione** si stabilisce il perimetro, cioè le funzioni critiche da mettere alla prova, e si forma il white team. Nella fase di **verifica** un fornitore di threat intelligence descrive le minacce concrete per quell'organizzazione e ne ricava gli scenari, e il red team, esterno o interno con requisiti precisi di indipendenza, li esegue per un periodo di almeno dodici settimane. Nella **chiusura** red e blue team ripercorrono insieme l'esercizio, in una sessione di purple teaming, e l'organizzazione prepara un piano di rimedio che le autorità di vigilanza seguono nel tempo. L'approccio sta influenzando anche altri settori, e la normativa NIS2 (capitolo 38) chiede a tutti i soggetti essenziali e importanti di verificare periodicamente l'efficacia delle proprie misure.

## Il rapporto

### Scrivere per due lettori

Il **rapporto** è l'unico prodotto di una verifica che resta: una vulnerabilità trovata ma descritta male non verrà corretta. Ha due lettori molto diversi. La **sintesi per la direzione**, di una o due pagine, spiega senza gergo che cosa è stato verificato, quali rischi sono emersi per le attività dell'organizzazione, come si collocano rispetto alla verifica precedente e quali decisioni servono. La **parte tecnica** descrive ogni risultato con la gravità, le evidenze (richieste, risposte, schermate), i passi per riprodurlo, i sistemi coinvolti e il rimedio raccomandato, con riferimenti come CWE e CVSS (capitoli 26 e 31). La gravità si esprime con un metodo dichiarato, come il CVSS o una matrice di probabilità e impatto, e i tempi di correzione si legano alla gravità secondo quanto concordato. Il laboratorio ricava da un elenco di risultati la matrice del rischio e l'ordine di priorità.

Un buon rapporto segnala anche ciò che ha **funzionato**: le difese che hanno resistito e gli allarmi che sono scattati aiutano la direzione a capire dove gli investimenti hanno reso. Il rapporto contiene informazioni molto delicate, una vera mappa dei punti deboli dell'organizzazione: si consegna cifrato, a un elenco ristretto di destinatari, e la sua diffusione interna va decisa con attenzione. La verifica si chiude con il **retest**, cioè la ripetizione delle prove sui risultati che l'organizzazione dichiara corretti.

### La professione

Il penetration tester ha bisogno di una cultura molto ampia: reti, sistemi operativi, applicazioni web, Active Directory, cloud e programmazione, cioè buona parte di questo libro. Le certificazioni più diffuse sono pratiche, con esami in cui si deve davvero compromettere un ambiente di prova in un tempo limitato, come OSCP di OffSec, eJPT ed eCPPT di INE, PNPT di TCM Security e quelle di CREST e GIAC; i programmi di **bug bounty** (capitolo 30) e le competizioni *Capture The Flag*, come quelle organizzate in Italia da CyberChallenge.IT per gli studenti, sono il modo legale di allenarsi su sistemi reali o costruiti apposta. Alla base resta l'etica professionale: operare solo con autorizzazione, rispettare il perimetro, proteggere i dati incontrati, segnalare in modo responsabile e ricordare che lo scopo della verifica non è dimostrare la propria bravura, ma rendere l'organizzazione più sicura.

## !Riepilogo

- Vulnerability assessment, penetration test, red teaming e purple teaming rispondono a domande diverse: quali debolezze ci sono, fin dove si arriva, se l'organizzazione se ne accorge, quali tecniche rileva.
- L'autorizzazione scritta di chi ne ha il potere separa una verifica da un reato (art. 615-ter c.p. e seguenti); le regole d'ingaggio fissano perimetro, tempi, tecniche, contatti di emergenza e trattamento dei dati.
- Le metodologie (PTES, NIST SP 800-115, OSSTMM, OWASP WSTG) descrivono le stesse fasi: accordo, ricognizione, analisi, verifica, impatto, rapporto e verifica delle correzioni.
- La ricognizione passiva con fonti aperte (DNS, Certificate Transparency, documenti e metadati, social, motori dei dispositivi, fughe di dati) è anche il primo passo degli attaccanti: conviene farla su se stessi.
- I domini sosia sfruttano errori di battitura, omoglifi e bit sbagliati; si contrastano con registrazioni preventive, monitoraggio, procedure di riassegnazione, DMARC e passkey.
- La scansione distingue porte aperte, chiuse e filtrate; gli scanner di vulnerabilità vanno interpretati, perché producono falsi positivi e negativi.
- La verifica usa la prova meno invasiva sufficiente, e il risultato più utile è spesso un percorso d'attacco con il punto più economico in cui interromperlo.
- Red teaming e test guidati dalla minaccia (TIBER-EU, TLPT di DORA) misurano rilevamento e risposta; il purple teaming trasforma le scoperte in regole migliori.
- Il rapporto parla alla direzione e ai tecnici, indica priorità e rimedi, e si chiude con il retest.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Per ciascuna esigenza indica il tipo di verifica più adatto, motivando: un ospedale vuole sapere quali server hanno vulnerabilità note; una banca vuole sapere se il SOC si accorgerebbe di un attacco mirato; un'azienda ha appena sviluppato un portale clienti; un SOC vuole migliorare le regole di rilevamento.</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Uno studente nota che il sito del suo comune sembra vulnerabile a un'iniezione SQL e vuole "provare solo un attimo" per esserne sicuro. Che cosa gli consiglieresti, e perché?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Elenca gli elementi che non possono mancare nelle regole d'ingaggio di un penetration test esterno su un'azienda che ospita il proprio sito presso un fornitore cloud.</p>
<p class="esercizio"><span class="liv">◆</span> <b>4.</b> Che cosa distingue una prova a scatola nera, grigia e bianca? Perché la scatola grigia è spesso la scelta più efficiente?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Spiega come i registri della Certificate Transparency possono rivelare sottodomini che un'organizzazione credeva nascosti. È un difetto della Certificate Transparency?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Per il dominio <code>scuolaesempio.it</code> scrivi un esempio per ciascuna tecnica di typosquatting del capitolo, e indica le tre difese che consiglieresti a una scuola con poche risorse.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Perché un dominio con una <code>а</code> cirillica può essere indistinguibile sullo schermo da quello originale? Come si presenta nel DNS, e perché le passkey proteggono anche da questo inganno?</p>
<p class="esercizio"><span class="liv">◆</span> <b>8.</b> Una scansione restituisce per la porta 3306 lo stato "filtrata". Che cosa significa, a livello di pacchetti, e che cosa si può concludere sul servizio?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Uno scanner segnala come critica una vulnerabilità di OpenSSH su un server Debian aggiornato. Quale può essere la causa di un falso positivo, e come lo verificheresti?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Durante una verifica trovi in una cartella condivisa un file con migliaia di dati personali di clienti. Come ti comporti, e che cosa scrivi nel rapporto?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>11.</b> Descrivi un percorso d'attacco composto da quattro debolezze ciascuna di gravità media o bassa, e individua il punto in cui interromperlo costa meno.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Perché in una campagna di phishing simulata la percentuale di segnalazioni è più significativa della percentuale di clic? Quali pretesti eviteresti, e perché?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Descrivi le tre fasi di un TLPT secondo DORA e TIBER-EU, e il ruolo del white team.</p>
<p class="esercizio"><span class="liv">◆</span> <b>14.</b> Quali parti deve avere il rapporto di un penetration test, e a chi è destinata ciascuna? Perché il rapporto va trattato come un documento riservato?</p>

## !Laboratorio di programmazione

I laboratori richiedono Linux con i privilegi di amministratore (per gli spazi dei nomi di rete e nftables), Python 3 con i pacchetti `pypdf` e `python-docx`, e Node.js. Tutte le prove attive si svolgono su un bersaglio creato apposta dentro il proprio computer: **non vanno mai rivolte verso sistemi di altri senza autorizzazione scritta**.

### Un bersaglio di laboratorio e una scansione

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Crea un bersaglio isolato in uno spazio dei nomi di rete con alcuni servizi e un firewall, e scrivi uno scanner TCP concorrente che distingua porte aperte, chiuse e filtrate e raccolga i banner dei servizi.</p>

Lo script crea uno spazio dei nomi di rete (capitolo 29) collegato al computer da una coppia di interfacce virtuali, vi avvia un server web, due servizi fittizi che si presentano come SSH e FTP, e una regola nftables che scarta in silenzio la porta 3306.

```bash
#!/usr/bin/env bash
# laboratorio.sh - un piccolo bersaglio isolato in uno spazio dei nomi di rete
# (richiede root; tutto resta dentro il computer e si elimina con "pulisci")
set -euo pipefail
cd "$(dirname "$0")"
if [ "${1:-}" = pulisci ]; then
  ip netns pids bersaglio 2>/dev/null | xargs -r kill
  ip netns del bersaglio 2>/dev/null; ip link del veth-lab 2>/dev/null; exit 0
fi
ip netns add bersaglio
ip link add veth-lab type veth peer name veth-b
ip link set veth-b netns bersaglio
ip addr add 10.66.0.1/24 dev veth-lab && ip link set veth-lab up
ip netns exec bersaglio ip addr add 10.66.0.10/24 dev veth-b
ip netns exec bersaglio ip link set veth-b up
ip netns exec bersaglio ip link set lo up
# un firewall che scarta in silenzio la porta 3306 (risultato "filtrata")
ip netns exec bersaglio nft -f - <<'E'
table inet filtro {
  chain ingresso { type filter hook input priority 0; tcp dport 3306 drop; }
}
E
# tre servizi: un server web, un finto SSH e un finto FTP che presentano un banner
ip netns exec bersaglio python3 -m http.server 8080 --bind 10.66.0.10 \
  >/dev/null 2>&1 &
ip netns exec bersaglio python3 servizi.py >/dev/null 2>&1 &
sleep 1
echo "bersaglio pronto su 10.66.0.10"
```

```python
"""servizi.py - servizi fittizi che si presentano con un banner, come SSH e FTP."""
import asyncio

BANNER = {22: b"SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.5\r\n",
          21: b"220 (vsFTPd 3.0.3)\r\n"}


def gestore(porta):
    async def servi(lettore, scrittore):
        scrittore.write(BANNER[porta])
        await scrittore.drain()
        scrittore.close()
    return servi


async def main():
    server = [await asyncio.start_server(gestore(p), "10.66.0.10", p) for p in BANNER]
    await asyncio.gather(*(s.serve_forever() for s in server))

asyncio.run(main())
```

Lo scanner usa `asyncio` (capitolo 12) per tentare fino a duecento connessioni contemporaneamente; una connessione rifiutata indica una porta chiusa, un'attesa senza risposta una porta filtrata. Per il protocollo HTTP, che parla solo se interrogato, invia una richiesta `HEAD` e legge l'intestazione `Server`.

```python
"""scansione.py - scansione TCP "connect" e raccolta dei banner, con asyncio.

Da usare SOLO su sistemi propri o con un'autorizzazione scritta.
Uso: python3 scansione.py 10.66.0.10 1-1024,3306,5432,8080
"""
import asyncio
import sys
import time


def porte(specifica):
    for parte in specifica.split(","):
        a, _, b = parte.partition("-")
        yield from range(int(a), int(b or a) + 1)


async def prova(host, porta, limite, attesa=1.5):
    async with limite:                       # al massimo N connessioni insieme
        try:
            lettore, scrittore = await asyncio.wait_for(
                asyncio.open_connection(host, porta), attesa)
        except ConnectionRefusedError:
            return porta, "chiusa", ""           # risposta RST: nessun servizio
        except (asyncio.TimeoutError, OSError):
            return porta, "filtrata", ""         # nessuna risposta: un firewall
        banner = ""
        try:
            if porta in (80, 8080, 8000, 443):   # HTTP parla solo se interrogato
                scrittore.write(b"HEAD / HTTP/1.0\r\n\r\n")
            dati = await asyncio.wait_for(lettore.read(200), attesa)
            righe = dati.decode(errors="replace").splitlines()
            banner = next((r for r in righe if r.startswith("Server:")), righe[0]
                          if righe else "")
        except asyncio.TimeoutError:
            pass
        scrittore.close()
        return porta, "aperta", banner.strip()


async def main(host, specifica):
    limite = asyncio.Semaphore(200)
    inizio = time.perf_counter()
    compiti = (prova(host, p, limite) for p in porte(specifica))
    risultati = await asyncio.gather(*compiti)
    durata = time.perf_counter() - inizio
    conteggio = {}
    for porta, stato, banner in sorted(risultati):
        conteggio[stato] = conteggio.get(stato, 0) + 1
        if stato != "chiusa":
            print(f"{porta:>5}/tcp  {stato:9} {banner}")
    print(f"{len(risultati)} porte in {durata:.1f} s: " +
          ", ".join(f"{n} {s if n == 1 else s[:-1] + 'e'}"
                    for s, n in sorted(conteggio.items())))

if __name__ == "__main__":
    asyncio.run(main(sys.argv[1], sys.argv[2]))
```

```bash
sudo ./laboratorio.sh
python3 scansione.py 10.66.0.10 1-1024,3306,5432,8080
sudo ./laboratorio.sh pulisci
```

```text
   21/tcp  aperta    220 (vsFTPd 3.0.3)
   22/tcp  aperta    SSH-2.0-OpenSSH_8.2p1 Ubuntu-4ubuntu0.5
 3306/tcp  filtrata
 8080/tcp  aperta    Server: SimpleHTTP/0.6 Python/3.13.18
1027 porte in 1.6 s: 3 aperte, 1023 chiuse, 1 filtrata
```

In un secondo e mezzo lo scanner ha esaminato 1.027 porte. I tre stati corrispondono esattamente alla configurazione: il firewall che scarta i pacchetti verso la 3306 la fa apparire filtrata, mentre la 5432, senza servizio e senza filtro, risponde con un RST ed è chiusa. I banner rivelano molto: il servizio SSH dichiara una versione di OpenSSH di una distribuzione del 2020, che in una verifica vera andrebbe confrontata con gli avvisi di sicurezza; il server web dichiara persino la versione di Python. È il motivo per cui si raccomanda di non esporre le versioni nei banner, anche se un attaccante determinato le ricava comunque da altri indizi. Estensioni: aggiungere un servizio UDP e spiegare perché la scansione UDP è molto più lenta e incerta; confrontare il risultato con quello di `nmap -sT -sV` sullo stesso bersaglio; osservare con `tcpdump` (capitolo 29) i pacchetti di una porta aperta, chiusa e filtrata.

### Sorvegliare i domini sosia

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Scrivi un generatore delle varianti di typosquatting di un dominio (omissione, ripetizione, scambio, tasto vicino, omoglifo, bitsquatting, trattino, altro dominio di primo livello, parola aggiunta) e usalo per controllare un elenco di domini registrati di recente.</p>

È lo stesso principio dello strumento open source dnstwist e dei servizi di protezione del marchio. Il dominio `bancaesempio.it` è fittizio; l'elenco dei domini registrati in giornata, che in un servizio reale proverrebbe dai registri o dai registri della Certificate Transparency, è simulato con un file di testo.

```python
"""sosia.py - genera i domini "sosia" di un dominio e li cerca tra quelli registrati
di recente: è il controllo che un'organizzazione fa per difendere il proprio marchio.
"""
import unicodedata

TASTIERA = ["qwertyuiop", "asdfghjkl", "zxcvbnm"]
# caratteri che si confondono a vista: ο è greca, а ed е sono cirilliche
OMOGLIFI = {"o": ["0", "ο"], "l": ["1", "i"], "i": ["1", "l", "í"],
            "a": ["а", "à"], "e": ["е", "è"], "m": ["rn"]}
TLD_ALTERNATIVI = ["com", "net", "eu", "info", "it.com"]


def vicini(c):
    for riga in TASTIERA:
        k = riga.find(c)
        if k >= 0:
            return riga[max(k - 1, 0):k] + riga[k + 1:k + 2]
    return ""


def varianti(dominio):
    nome, _, tld = dominio.partition(".")
    v = {}
    for i in range(len(nome)):
        v[nome[:i] + nome[i + 1:]] = "omissione"
        v[nome[:i] + nome[i] + nome[i:]] = "ripetizione"
        if i < len(nome) - 1:
            v[nome[:i] + nome[i + 1] + nome[i] + nome[i + 2:]] = "scambio"
        for c in vicini(nome[i]):
            v[nome[:i] + c + nome[i + 1:]] = "tasto vicino"
        for c in OMOGLIFI.get(nome[i], []):
            v[nome[:i] + c + nome[i + 1:]] = "omoglifo"
        for bit in range(7):                     # un bit sbagliato in memoria
            c = chr(ord(nome[i]) ^ (1 << bit))
            if c.isascii() and (c.islower() or c.isdigit()):
                v.setdefault(nome[:i] + c + nome[i + 1:], "bitsquatting")
    for i in range(1, len(nome)):
        v[nome[:i] + "-" + nome[i:]] = "trattino"
    v.pop(nome, None)
    risultato = {f"{n}.{tld}": t for n, t in v.items()}
    risultato |= {f"{nome}.{t}": "altro TLD" for t in TLD_ALTERNATIVI}
    for parola in ("login", "sicurezza", "clienti"):
        risultato[f"{nome}-{parola}.{tld}"] = "parola aggiunta"
    return risultato


def puny(dominio):
    """forma ASCII (punycode) con cui il nome viaggia davvero nel DNS"""
    return dominio.encode("idna").decode() if not dominio.isascii() else dominio


if __name__ == "__main__":
    nostro = "bancaesempio.it"
    tutte = varianti(nostro)
    print(f"{len(tutte)} varianti di {nostro}; alcune per tipo:")
    visti = set()
    for d, t in tutte.items():
        if t not in visti:
            visti.add(t)
            print(f"   {t:15} {d}")
    # un elenco (simulato) di domini registrati nelle ultime 24 ore
    nuovi = open("registrati_oggi.txt").read().split()
    print(f"\nconfronto con {len(nuovi)} domini registrati oggi:")
    for d in nuovi:
        chiave = unicodedata.normalize("NFC", d)
        if chiave in tutte:
            print(f"   ALLARME {d:22} {puny(d):23} {tutte[chiave]}")
```

```text
142 varianti di bancaesempio.it; alcune per tipo:
   omissione       ancaesempio.it
   ripetizione     bbancaesempio.it
   scambio         abncaesempio.it
   tasto vicino    vancaesempio.it
   bitsquatting    cancaesempio.it
   omoglifo        bаncaesempio.it
   trattino        b-ancaesempio.it
   altro TLD       bancaesempio.com
   parola aggiunta bancaesempio-login.it

confronto con 11 domini registrati oggi:
   ALLARME bancaesenpio.it        bancaesenpio.it         tasto vicino
   ALLARME bancaesempio-login.it  bancaesempio-login.it   parola aggiunta
   ALLARME bаncaesempio.it        xn--bncaesempio-yij.it  omoglifo
   ALLARME bancaesempio.eu        bancaesempio.eu         altro TLD
   ALLARME bamcaesempio.it        bamcaesempio.it         tasto vicino
   ALLARME bancaessempio.it       bancaessempio.it        ripetizione
```

Su undici domini registrati in giornata, sei sono sosia del dominio da proteggere: in un caso reale ciascuno andrebbe esaminato (a che cosa punta il DNS, se ha un certificato, se ha un server di posta) e, se usato per il phishing, segnalato al registro e al fornitore di hosting. Il terzo allarme mostra il caso più insidioso: `bаncaesempio.it` è indistinguibile a vista da quello vero, ma nel DNS viaggia come `xn--bncaesempio-yij.it`, perché contiene una `а` cirillica. La conversione è fatta dal codec `idna` di Python. Estensioni: assegnare a ogni variante un punteggio di somiglianza con la distanza di Levenshtein (capitolo 4) e ordinare gli allarmi; leggere i nuovi certificati da un estratto dei registri della Certificate Transparency; aggiungere le varianti con le parole più usate nel phishing del proprio settore.

### Che cosa rivelano i documenti

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆</span> Scrivi un programma che estragga i metadati dei documenti PDF e Word pubblicati da un'organizzazione, segnali le informazioni utili a un attaccante e li ripulisca.</p>

Il programma crea due documenti come quelli che si trovano davvero sui siti aziendali, ne estrae i metadati con `pypdf` e `python-docx`, cerca con le espressioni regolari i segnali più delicati e infine li rimuove.

```python
"""metadati.py - che cosa rivelano i documenti pubblicati sul sito di un'azienda?

È una delle prime attività OSINT di una verifica, e uno dei controlli più utili
che un'organizzazione può fare su se stessa prima di pubblicare un file.
"""
import re
from pathlib import Path
from docx import Document
from pypdf import PdfReader, PdfWriter

CARTELLA = Path("pubblicati")


def prepara():
    """crea due documenti come quelli che si trovano davvero sui siti aziendali"""
    CARTELLA.mkdir(exist_ok=True)
    w = PdfWriter()
    w.add_blank_page(595, 842)
    w.add_metadata({"/Author": "m.verdi", "/Creator": "Microsoft Word 2016",
                    "/Producer": "Microsoft: Print To PDF",
                    "/Title": r"\\fs01.ced.local\mkt\listino.docx"})
    w.write(CARTELLA / "listino_2026.pdf")
    d = Document()
    d.add_paragraph("Bando di gara per la manutenzione degli impianti.")
    d.core_properties.author = "Giulia Neri"
    d.core_properties.last_modified_by = "adm.gneri"
    d.core_properties.comments = "bozza per l'ufficio acquisti, server SRV-ERP02"
    d.save(CARTELLA / "bando_manutenzione.docx")


def estrai(file):
    if file.suffix == ".pdf":
        info = PdfReader(file).metadata or {}
        return {k.strip("/"): str(v) for k, v in info.items()}
    p = Document(file).core_properties
    campi = {"autore": p.author, "modificato da": p.last_modified_by,
             "commenti": p.comments}
    return {k: v for k, v in campi.items() if v}


SEGNALI = [(r"^[a-z]+\.[a-z]+$|^adm\.", "formato nomi utente"),
           (r"\\\\[\w.-]+\\", "server interno"),
           (r"\.local\b", "dominio interno"),
           (r"SRV-\w+", "server interno"),
           (r"Word \d{4}|Office", "versione software")]


def pulisci(file):
    if file.suffix == ".pdf":
        r, w = PdfReader(file), PdfWriter()
        for pagina in r.pages:
            w.add_page(pagina)
        w.add_metadata({"/Producer": "", "/Title": "Listino 2026"})
        w.write(file)
    else:
        d = Document(file)
        p = d.core_properties
        p.author = p.last_modified_by = p.comments = ""
        d.save(file)


if __name__ == "__main__":
    prepara()
    for fase in ("prima della pulizia", "dopo la pulizia"):
        print(f"== {fase}")
        for file in sorted(CARTELLA.iterdir()):
            print(f"   {file.name}")
            for chiave, valore in estrai(file).items():
                if not valore:
                    continue
                motivi = {m for regola, m in SEGNALI if re.search(regola, valore)}
                avviso = f"  <- {', '.join(sorted(motivi))}" if motivi else ""
                print(f"      {chiave}: {valore}{avviso}")
            pulisci(file)
```

```text
== prima della pulizia
   bando_manutenzione.docx
      autore: Giulia Neri
      modificato da: adm.gneri  <- formato nomi utente
      commenti: bozza per l'ufficio acquisti, server SRV-ERP02  <- server interno
   listino_2026.pdf
      Producer: Microsoft: Print To PDF
      Author: m.verdi  <- formato nomi utente
      Creator: Microsoft Word 2016  <- versione software
      Title: \\fs01.ced.local\mkt\listino.docx  <- dominio interno, server interno
== dopo la pulizia
   bando_manutenzione.docx
   listino_2026.pdf
      Title: Listino 2026
```

Due semplici documenti hanno rivelato il formato dei nomi utente (`m.verdi`), l'esistenza di account amministrativi distinti con il prefisso `adm.`, il nome di un dominio Active Directory interno (`ced.local`), i nomi di due server e la versione di Office in uso: esattamente le informazioni che servono per preparare un attacco mirato alle password o un phishing credibile. Dopo la pulizia resta solo un titolo neutro. Nella pratica la pulizia va automatizzata nel processo di pubblicazione, perché affidarla alla memoria delle persone non funziona; molti programmi di videoscrittura hanno anche una funzione di ispezione del documento prima della condivisione. Estensioni: estendere il programma alle immagini, i cui metadati EXIF possono contenere le coordinate GPS del luogo dello scatto; esaminare i documenti pubblicati dalla propria scuola, con il permesso della segreteria, e presentare i risultati in forma aggregata.

### Dal rapporto tecnico alla sintesi

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆</span> Scrivi un programma che, a partire dai risultati di una verifica in formato JSON, calcoli il livello di rischio di ciascuno con una matrice di probabilità e impatto, disegni la matrice e produca l'elenco ordinato con i tempi di rimedio.</p>

```javascript
// rapporto.mjs - dai risultati grezzi di una verifica al riepilogo per la direzione
// uso: node rapporto.mjs risultati.json
import { readFileSync } from "node:fs";

const risultati = JSON.parse(readFileSync(process.argv[2], "utf8"));
const LIVELLI = ["informativo", "basso", "medio", "alto", "critico"];

// rischio = probabilità (1-5) x impatto (1-5), come nella matrice del capitolo 26
function livello({ probabilita, impatto }) {
  const r = probabilita * impatto;
  return r >= 20 ? 4 : r >= 12 ? 3 : r >= 6 ? 2 : r >= 3 ? 1 : 0;
}

const ordinati = risultati
  .map((x) => ({ ...x, liv: livello(x), rischio: x.probabilita * x.impatto }))
  .sort((a, b) => b.rischio - a.rischio);

console.log("Riepilogo per la direzione");
const conta = LIVELLI.map((_, k) => ordinati.filter((x) => x.liv === k).length);
console.log("  " + LIVELLI.map((n, k) => `${n}: ${conta[k]}`).reverse().join("  "));

console.log("\nMatrice del rischio (righe: impatto, colonne: probabilità)");
for (let imp = 5; imp >= 1; imp--) {
  const celle = [1, 2, 3, 4, 5].map((p) => {
    const ids = ordinati.filter((x) => x.impatto === imp && x.probabilita === p);
    return (ids.map((x) => x.id).join(",") || ".").padEnd(9);
  });
  console.log(`  ${imp} | ${celle.join("")}`.trimEnd());
}
console.log("      1        2        3        4        5");

console.log("\nRisultati in ordine di priorità");
for (const x of ordinati) {
  const giorni = [90, 60, 30, 14, 7][x.liv];       // tempi concordati per livello
  console.log(`  ${x.id}  ${LIVELLI[x.liv].padEnd(11)} ${x.titolo}`);
  console.log(`      rimedio: ${x.rimedio} (entro ${giorni} giorni)`);
}
```

```json
[
 {"id": "R1", "titolo": "SSH con versione non aggiornata esposto su Internet",
  "probabilita": 3, "impatto": 4, "rimedio": "aggiornare, accesso solo da VPN"},
 {"id": "R2", "titolo": "Pagina di accesso senza limite ai tentativi",
  "probabilita": 4, "impatto": 4, "rimedio": "limite di frequenza e MFA"},
 {"id": "R3", "titolo": "FTP in chiaro con credenziali condivise",
  "probabilita": 4, "impatto": 5, "rimedio": "dismettere FTP, passare a SFTP"},
 {"id": "R4", "titolo": "Metadati con nomi utente e server interni nei PDF",
  "probabilita": 5, "impatto": 2, "rimedio": "pulizia prima della pubblicazione"},
 {"id": "R5", "titolo": "Intestazioni di sicurezza HTTP mancanti",
  "probabilita": 2, "impatto": 2, "rimedio": "aggiungere CSP, HSTS e affini"},
 {"id": "R6", "titolo": "Versione del server web nel banner",
  "probabilita": 2, "impatto": 1, "rimedio": "nascondere la versione"},
 {"id": "R7", "titolo": "Dominio sosia registrato da terzi",
  "probabilita": 3, "impatto": 3, "rimedio": "segnalazione e monitoraggio"}
]
```

```text
Riepilogo per la direzione
  critico: 1  alto: 2  medio: 2  basso: 1  informativo: 1

Matrice del rischio (righe: impatto, colonne: probabilità)
  5 | .        .        .        R3       .
  4 | .        .        R1       R2       .
  3 | .        .        R7       .        .
  2 | .        R5       .        .        R4
  1 | .        R6       .        .        .
      1        2        3        4        5

Risultati in ordine di priorità
  R3  critico     FTP in chiaro con credenziali condivise
      rimedio: dismettere FTP, passare a SFTP (entro 7 giorni)
  R2  alto        Pagina di accesso senza limite ai tentativi
      rimedio: limite di frequenza e MFA (entro 14 giorni)
  R1  alto        SSH con versione non aggiornata esposto su Internet
      rimedio: aggiornare, accesso solo da VPN (entro 14 giorni)
  R4  medio       Metadati con nomi utente e server interni nei PDF
      rimedio: pulizia prima della pubblicazione (entro 30 giorni)
  R7  medio       Dominio sosia registrato da terzi
      rimedio: segnalazione e monitoraggio (entro 30 giorni)
  R5  basso       Intestazioni di sicurezza HTTP mancanti
      rimedio: aggiungere CSP, HSTS e affini (entro 60 giorni)
  R6  informativo Versione del server web nel banner
      rimedio: nascondere la versione (entro 90 giorni)
```

Il riepilogo in testa è ciò che legge la direzione; la matrice mostra a colpo d'occhio dove si concentrano i problemi, e l'elenco ordinato è il piano di lavoro dei tecnici. Si noti che i metadati dei documenti (R4), poco gravi di per sé, hanno probabilità massima: chiunque può leggerli, ed è per questo che stanno nella stessa fascia del dominio sosia. La matrice e le soglie sono quelle del capitolo 26; in un rapporto reale si dichiara sempre il metodo usato, e per le vulnerabilità tecniche si affianca il punteggio CVSS. Estensioni: produrre il rapporto in HTML con una tabella colorata; aggiungere per ogni risultato i riferimenti CWE e ATT&CK; confrontare due verifiche successive e mostrare quali risultati sono stati corretti, quali restano e quali sono nuovi.

## !Progetto del capitolo

!!! progetto "Progetto: la verifica di un laboratorio vulnerabile"
    **Obiettivo.** Condurre dall'inizio alla fine una verifica di sicurezza su un ambiente costruito apposta, seguendo una metodologia e producendo un rapporto professionale.

    **Requisiti.**

    1. Un documento di autorizzazione e regole d'ingaggio, firmato dall'insegnante nel ruolo del committente, con perimetro, tempi, tecniche escluse e contatti.
    2. Un ambiente isolato con almeno tre macchine virtuali o contenitori, tra cui un'applicazione web volutamente vulnerabile (per esempio OWASP Juice Shop o DVWA) e un servizio con una configurazione debole.
    3. Una fase di OSINT su un'organizzazione fittizia descritta dall'insegnante, con un sito, documenti e profili inventati.
    4. Ricognizione attiva, analisi e verifica delle vulnerabilità, con un registro delle attività che riporti data, ora e comando di ogni azione.
    5. Un rapporto con sintesi per la direzione, matrice del rischio, risultati dettagliati con evidenze e rimedi, e almeno un percorso d'attacco.
    6. La verifica delle correzioni dopo che un altro gruppo, nel ruolo dei sistemisti, ha applicato i rimedi.

    **Consegna.** Il documento di autorizzazione, il registro delle attività e il rapporto in PDF.

    **Valutazione suggerita.** Metodo e rispetto delle regole (25%), ricognizione e analisi (25%), qualità del rapporto (35%), retest (15%). Qualsiasi azione fuori dal perimetro comporta l'insufficienza.

## !Soluzioni degli esercizi di teoria

1. Ospedale: un vulnerability assessment, perché la domanda riguarda le vulnerabilità note su molti sistemi, con attenzione ai dispositivi medici da escludere o trattare con cautela. Banca: un red teaming, perché si misura il rilevamento, e per le banche più rilevanti un TLPT secondo DORA. Portale clienti: un penetration test applicativo a scatola grigia, con account di prova. SOC: un purple teaming basato su ATT&CK.
2. Di non farlo: anche una prova minima su un sistema altrui senza autorizzazione è un accesso abusivo, punito dal codice penale, e può causare danni. Deve annotare ciò che ha osservato senza approfondire e segnalarlo al comune, cercando una politica di divulgazione o un contatto di sicurezza, oppure rivolgersi al CSIRT Italia (capitolo 31).
3. Committente e firmatario con potere di autorizzare; perimetro preciso (indirizzi e domini) ed esclusioni; date e orari; tecniche ammesse ed escluse (negazione del servizio, ingegneria sociale); contatti di emergenza di entrambe le parti; gestione dei dati incontrati; indirizzi IP da cui partiranno le prove, perché il cliente li riconosca; verifica delle condizioni del fornitore cloud, che può limitare alcune prove o richiedere una notifica; modalità di consegna del rapporto.
4. Dipende da quanto il verificatore sa in partenza: niente (nera), un accesso da utente e qualche documentazione (grigia), tutto, compreso il codice sorgente (bianca). La grigia simula il caso realistico di credenziali già rubate ed evita di consumare il tempo limitato della verifica nella ricerca di un primo accesso, concentrandolo sulle difese interne.
5. Ogni certificato emesso da un'autorità pubblica viene registrato in archivi consultabili, che contengono i nomi per cui è valido: chi interroga questi archivi trova i nomi dei sottodomini, compresi quelli di test o amministrativi. Non è un difetto: la trasparenza serve a scoprire i certificati emessi per errore o con l'inganno. Il difetto è affidare la sicurezza al fatto che un nome non sia noto; si può ridurre l'esposizione con certificati con caratteri jolly o interni, ma i servizi devono essere protetti comunque.
6. Omissione `scuolaesmpio.it`; ripetizione `scuolaessempio.it`; scambio `sculoaesempio.it`; tasto vicino `scuolaesempii.it`; omoglifo `scuo1aesempio.it` o con una `о` cirillica; trattino `scuola-esempio.it`; altro dominio di primo livello `scuolaesempio.com`; parola aggiunta `scuolaesempio-registro.it`. Difese a basso costo: DMARC con politica restrittiva sul dominio vero, monitoraggio gratuito dei nuovi certificati e domini, formazione del personale e passkey o MFA sugli account.
7. Perché i caratteri di alfabeti diversi possono avere lo stesso aspetto grafico. Nel DNS il nome viaggia in punycode, con il prefisso `xn--`, ed è quindi un nome completamente diverso. Una passkey è legata crittograficamente al dominio per cui è stata registrata: il browser non la presenta a un dominio diverso, per quanto simile, quindi l'inganno visivo non porta al furto delle credenziali.
8. Il sistema non ha risposto né con SYN-ACK né con RST entro il tempo di attesa: un firewall scarta in silenzio i pacchetti. Non si può concludere se dietro il filtro ci sia un servizio attivo: si sa solo che dalla posizione dello scanner la porta non è raggiungibile.
9. Le distribuzioni come Debian correggono le vulnerabilità con patch applicate alla stessa versione del programma (*backport*): il banner dichiara la versione originale, e lo scanner che si basa su di essa segnala un difetto già corretto. Si verifica confrontando la versione completa del pacchetto installato con l'avviso di sicurezza della distribuzione, o con un controllo che verifichi il comportamento invece della versione.
10. Ci si ferma, non si copia né si apre più di quanto serve a dimostrare l'accesso, si avvisa subito il contatto indicato nelle regole d'ingaggio e si annota tutto nel registro. Nel rapporto si descrive il risultato senza riportare i dati: percorso, permessi, tipo e numero approssimativo dei record, con le evidenze strettamente necessarie, mascherate.
11. Un esempio: (1) metadati pubblici che rivelano il formato dei nomi utente; (2) un portale senza limite ai tentativi e senza MFA, su cui una password comune funziona per un account; (3) dalla VPN, una condivisione accessibile a tutti gli utenti autenticati; (4) uno script nella condivisione con la password di un account di servizio amministrativo. Interrompere la catena al passo 2 con l'MFA costa poco e neutralizza anche gli altri percorsi che partono da una password rubata; rimuovere la password dallo script (passo 4) è altrettanto economico e va fatto comunque.
12. La percentuale di clic dipende molto dalla credibilità del messaggio scelto e varia molto tra una campagna e l'altra; quella delle segnalazioni misura la capacità dell'organizzazione di accorgersi di un attacco e di reagire, che è ciò che limita i danni. Si evitano pretesti crudeli o manipolatori (bonus, licenziamenti, salute, lutti), che danneggiano la fiducia nell'organizzazione e possono violare norme sul lavoro.
13. Preparazione: perimetro sulle funzioni critiche, formazione del white team, scelta dei fornitori. Verifica: la threat intelligence individua le minacce concrete e gli scenari, il red team li esegue per almeno dodici settimane su sistemi di produzione. Chiusura: rapporti di red e blue team, sessione di purple teaming, piano di rimedio seguito dalle autorità. Il white team conosce l'esercizio, lo dirige, garantisce la sicurezza delle operazioni e mantiene la riservatezza, così che i difensori reagiscano come in un attacco reale.
14. Una sintesi per la direzione, senza gergo, con rischi, confronto con il passato e decisioni da prendere; una parte tecnica per chi deve correggere, con evidenze, passi per riprodurre, gravità e rimedi; appendici con metodo, perimetro e registro delle attività. È riservato perché descrive in dettaglio come attaccare l'organizzazione: nelle mani sbagliate diventa una guida.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 18 ore: tipi di verifica, legge e regole d'ingaggio (4 ore), metodologie e OSINT (4 ore), domini sosia e scansione (3 ore), verifica, percorsi e ingegneria sociale (3 ore), red teaming e rapporto (4 ore), più il laboratorio e il progetto.
    - **Prima la legge**: conviene aprire il modulo con l'articolo 615-ter e con casi di cronaca di studenti denunciati per "prove" sui siti della scuola; far firmare alla classe un regolamento del laboratorio rende concreto il concetto di autorizzazione.
    - **Ambienti sicuri**: usare sempre macchine costruite per essere attaccate (OWASP Juice Shop, DVWA, le macchine di VulnHub) su reti isolate, mai la rete della scuola; i servizi di allenamento online come TryHackMe e Hack The Box offrono percorsi guidati.
    - **OSINT con rispetto**: gli esercizi di ricognizione si fanno su organizzazioni fittizie preparate dall'insegnante, o sulla propria scuola con il permesso del dirigente; mai su persone reali, compagni compresi.
    - **Il rapporto conta**: dedicare tempo alla scrittura del rapporto e farlo leggere a un "dirigente" (un altro gruppo o un insegnante di un'altra materia) insegna che il lavoro tecnico vale quanto è comprensibile.
    - **Collegamenti**: il capitolo usa le reti dei capitoli 8 e 29, il web del capitolo 30, l'Active Directory del capitolo 35 e il rischio del capitolo 26, e prepara il capitolo 33, che guarda gli stessi eventi dalla parte di chi difende.
    - **Errori comuni**: confondere scansione automatica e penetration test; credere che un'autorizzazione verbale basti; considerare innocue le prove "solo in lettura"; giudicare una campagna di phishing dai clic invece che dalle segnalazioni.
    - **Verifica**: esercizi 1, 3, 4, 6, 8 e 14 per lo scritto; 2, 5, 7 e 9–13 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- PTES, *Penetration Testing Execution Standard* (pentest-standard.org), e NIST, *SP 800-115: Technical Guide to Information Security Testing and Assessment*.
- G. Weidman, *Penetration Testing*, No Starch Press, e P. Kim, *The Hacker Playbook 3*. Due introduzioni pratiche al mestiere, da usare in laboratorio.
- M. Bazzell, *OSINT Techniques*, con edizioni aggiornate regolarmente, sulle fonti aperte e sulla protezione della propria esposizione.
- Banca centrale europea, *TIBER-EU Framework* (edizione 2025), e il regolamento delegato (UE) 2025/1190 sui test di penetrazione guidati dalla minaccia.
- C. Hadnagy, *Social Engineering: The Science of Human Hacking*, 2ª edizione, Wiley.
- Mandiant, *M-Trends 2026*, per i vettori d'ingresso osservati nelle intrusioni reali.

