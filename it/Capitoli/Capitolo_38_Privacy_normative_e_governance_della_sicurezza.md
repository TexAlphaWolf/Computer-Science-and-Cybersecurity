<p class="lead">La sicurezza informatica non è solo una questione tecnica. Le organizzazioni devono rispettare leggi che stabiliscono come trattare i dati delle persone, quali misure adottare, entro quanto tempo notificare un incidente e chi ne risponde; e devono organizzarsi in modo che la sicurezza sia decisa, finanziata e verificata dalla direzione, non lasciata alla buona volontà dei tecnici. Questo capitolo raccoglie i riferimenti normativi incontrati in tutta la quinta parte del libro e li inquadra: il Regolamento generale sulla protezione dei dati e le tecniche per proteggere la privacy, la direttiva NIS2 e la sua attuazione italiana, le altre norme europee sulla sicurezza dei prodotti, della finanza e dell'intelligenza artificiale, e infine la governance: ruoli, sistemi di gestione come la ISO/IEC 27001, quadri come il NIST Cybersecurity Framework, e l'etica professionale. Le norme cambiano spesso: le date e gli obblighi riportati sono aggiornati alla fine del 2026, ma prima di applicarli conviene sempre consultare i testi ufficiali.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - riconoscere un dato personale e i ruoli, i principi, le basi giuridiche e i diritti previsti dal GDPR;
    - spiegare privacy by design, valutazione d'impatto, registro dei trattamenti e notifica delle violazioni;
    - distinguere pseudonimizzazione e anonimizzazione e applicare k-anonimato e privacy differenziale;
    - descrivere gli obblighi della NIS2 e del decreto legislativo 138/2024, e collocare DORA, CRA, Data Act e AI Act;
    - spiegare il ruolo della direzione, del CISO e del DPO e il funzionamento di un sistema di gestione ISO/IEC 27001;
    - usare il NIST Cybersecurity Framework 2.0 per un'analisi delle lacune.

## La protezione dei dati personali

### Il GDPR

Il **Regolamento generale sulla protezione dei dati** (GDPR, regolamento UE 2016/679), applicato dal 25 maggio 2018, è la legge europea sulla protezione dei dati personali; in Italia lo affianca il Codice in materia di protezione dei dati personali (d.lgs. 196/2003, aggiornato nel 2018), e l'autorità di controllo è il **Garante per la protezione dei dati personali**. Un **dato personale** è qualsiasi informazione riguardante una persona fisica identificata o **identificabile**, anche indirettamente: non solo nome e codice fiscale, ma anche un indirizzo IP, un identificativo di un dispositivo, una posizione, una combinazione di dati apparentemente anonimi che, come mostra il laboratorio, permette di risalire alla persona. Alcune **categorie particolari**, come i dati sanitari, genetici e biometrici, le opinioni politiche, le convinzioni religiose e l'orientamento sessuale, ricevono una protezione rafforzata (art. 9).

Il GDPR distingue alcuni ruoli. L'**interessato** è la persona a cui i dati si riferiscono. Il **titolare** del trattamento decide perché e come i dati sono trattati, e ne risponde. Il **responsabile** tratta i dati per conto del titolare, per esempio un fornitore di servizi cloud o di gestione delle paghe, sulla base di un contratto che ne fissa gli obblighi (art. 28). Il **responsabile della protezione dei dati** (DPO), obbligatorio per gli enti pubblici e per chi tratta dati su larga scala in modo sistematico o dati particolari, consiglia il titolare e sorveglia il rispetto del regolamento in modo indipendente.

<figure>
<img src="fig/c38_ruoli.svg" alt="">
<figcaption>Figura – I ruoli previsti dal GDPR e le loro relazioni principali.</figcaption>
</figure>

### Principi, basi giuridiche e diritti

L'articolo 5 fissa i **principi** che ogni trattamento deve rispettare: **liceità, correttezza e trasparenza**; **limitazione della finalità**, cioè dati raccolti per scopi determinati e non riutilizzati per scopi incompatibili; **minimizzazione**, solo i dati necessari; **esattezza**; **limitazione della conservazione**, solo per il tempo necessario; **integrità e riservatezza**, cioè sicurezza adeguata. Il principio di **responsabilizzazione** (*accountability*) aggiunge che il titolare deve rispettarli e **saperlo dimostrare**, con documentazione, procedure e prove.

Ogni trattamento deve avere una **base giuridica** tra le sei dell'articolo 6: il consenso dell'interessato, l'esecuzione di un contratto, un obbligo di legge, la protezione di interessi vitali, l'esecuzione di un compito di interesse pubblico, il legittimo interesse del titolare bilanciato con i diritti dell'interessato. Il **consenso** è solo una delle sei, ed è valido se libero, specifico, informato, inequivocabile e revocabile in qualsiasi momento con la stessa facilità con cui è stato dato; non è la base adatta quando esiste uno squilibrio di potere, come tra datore di lavoro e dipendente. Gli interessati hanno **diritti** che il titolare deve garantire, di norma entro un mese: essere informati, accedere ai propri dati e averne copia, rettificarli, ottenerne la cancellazione, limitarne il trattamento, riceverli in un formato riutilizzabile (**portabilità**), opporsi al trattamento e non essere sottoposti a decisioni basate unicamente su un trattamento automatizzato che li riguardano in modo significativo, come il rifiuto automatico di un prestito (art. 22).

### Dalla progettazione alla violazione

Il GDPR non elenca le misure di sicurezza da adottare, ma chiede misure **adeguate al rischio** per i diritti delle persone (art. 32), citando come esempi la pseudonimizzazione, la cifratura, la capacità di ripristinare i dati e la verifica periodica dell'efficacia dei controlli. Il principio di **protezione dei dati fin dalla progettazione e per impostazione predefinita** (*privacy by design and by default*, art. 25) chiede di pensarci dall'inizio di ogni progetto, e di configurare i sistemi in modo che trattino il minimo indispensabile senza che l'utente debba intervenire. Gli strumenti principali sono tre:

- il **registro dei trattamenti** (art. 30), che descrive per ogni trattamento finalità, categorie di dati e di interessati, destinatari, trasferimenti, tempi di conservazione e misure di sicurezza; è il punto di partenza di ogni verifica, e il laboratorio lo usa per trovare automaticamente le non conformità;
- la **valutazione d'impatto** (DPIA, art. 35), obbligatoria prima dei trattamenti che presentano un rischio elevato, come la sorveglianza sistematica, la profilazione con effetti importanti o il trattamento su larga scala di dati particolari; il Garante ha pubblicato l'elenco dei casi in cui è richiesta;
- la gestione delle **violazioni dei dati** (*data breach*): ogni violazione va documentata; quelle che presentano un rischio per le persone vanno notificate al Garante **entro 72 ore** dalla scoperta (art. 33), e quelle con un rischio elevato comunicate anche agli interessati (art. 34).

Le **sanzioni** possono arrivare a 20 milioni di euro o al 4% del fatturato mondiale annuo, se superiore. Le più alte sono state inflitte alle grandi piattaforme: 1,2 miliardi di euro a Meta nel 2023 e 530 milioni a TikTok nel 2025 dall'autorità irlandese, entrambe per trasferimenti illeciti di dati fuori dall'Unione; in Italia il Garante ha sanzionato, tra gli altri, OpenAI per 15 milioni di euro nel 2024 per le modalità di addestramento di ChatGPT. Molte più numerose, e più istruttive per un'organizzazione comune, sono le sanzioni a enti pubblici, ospedali e aziende per misure di sicurezza inadeguate, dati conservati troppo a lungo e violazioni non notificate.

### Il trasferimento dei dati fuori dall'Unione

I dati personali possono uscire dallo Spazio economico europeo solo verso paesi che offrono una protezione **adeguata**, riconosciuta con una decisione della Commissione, oppure con **garanzie** come le clausole contrattuali tipo, accompagnate da una valutazione del rischio di accesso da parte delle autorità del paese di destinazione. Il tema è delicato soprattutto per gli Stati Uniti, dove si trovano i principali fornitori cloud: la Corte di giustizia dell'Unione ha annullato nel 2015 e nel 2020 (sentenza *Schrems II*) i due accordi precedenti, giudicando insufficienti le tutele contro la sorveglianza statunitense. L'attuale **EU-US Data Privacy Framework**, del 2023, si applica alle sole aziende statunitensi che vi aderiscono; nel settembre 2025 il Tribunale dell'Unione ha respinto un primo ricorso contro di esso, ma ne sono possibili altri. Per questo molte organizzazioni preferiscono servizi con dati conservati ed elaborati in Europa, e il tema della **sovranità digitale** è diventato una questione politica oltre che giuridica.

### Pseudonimizzazione e anonimizzazione

Il GDPR distingue due tecniche spesso confuse. La **pseudonimizzazione** sostituisce gli identificativi con codici, conservando separatamente la chiave per tornare alla persona: riduce il rischio ma i dati restano personali, e il regolamento si applica. L'**anonimizzazione** rende invece impossibile, con mezzi ragionevoli, risalire alla persona: i dati anonimi escono dal campo del GDPR. Ma anonimizzare davvero è molto più difficile di quanto sembri. Negli anni Novanta Latanya Sweeney mostrò che la combinazione di data di nascita, sesso e codice postale identifica in modo univoco circa l'87% dei cittadini statunitensi, e riuscì a individuare la cartella clinica del governatore del Massachusetts in un insieme di dati sanitari "anonimi" incrociandolo con le liste elettorali. Il laboratorio ripete l'esperimento in piccolo.

Le tecniche classiche **generalizzano** gli attributi che, combinati, identificano le persone (i **quasi-identificatori**) e **sopprimono** i casi isolati fino a ottenere il **k-anonimato**: ogni combinazione di quasi-identificatori deve essere condivisa da almeno *k* persone. Il k-anonimato da solo non basta: se tutte le persone di un gruppo hanno la stessa diagnosi, sapere che qualcuno appartiene al gruppo rivela la diagnosi, e per questo si aggiungono requisiti come la *l-diversità*. Un approccio più rigoroso è la **privacy differenziale**, nata dal lavoro di Cynthia Dwork nel 2006: invece di pubblicare i dati, si pubblicano statistiche a cui viene aggiunto un rumore casuale calibrato in modo che il risultato cambi pochissimo con o senza i dati di una singola persona. Il parametro *ε* misura la "perdita di privacy" ammessa: più è piccolo, più le persone sono protette e più le statistiche sono imprecise. L'ha usata, tra gli altri, l'ufficio del censimento degli Stati Uniti per il censimento del 2020, e i sistemi operativi dei telefoni la usano per raccogliere statistiche d'uso.

## Le norme sulla sicurezza

### Un quadro che si è riempito in fretta

In pochi anni l'Unione Europea ha costruito un insieme di norme che coprono quasi ogni aspetto della sicurezza digitale, ciascuna rivolta a soggetti diversi. Conoscerne l'esistenza e la logica è ormai parte del mestiere di chiunque lavori nell'informatica.

<figure>
<img src="fig/c38_quadro.svg" alt="">
<figcaption>Figura – Le principali norme europee sulla sicurezza e sui dati, con le date di applicazione e i destinatari. Le date su due anni indicano un'applicazione graduale.</figcaption>
</figure>

### NIS2 e il decreto legislativo 138/2024

La direttiva **NIS2** (UE 2022/2555), recepita in Italia con il **decreto legislativo 138/2024**, estende gli obblighi di sicurezza a migliaia di organizzazioni di settori considerati **essenziali** (energia, trasporti, banche, sanità, acqua, infrastrutture digitali, pubblica amministrazione, spazio) e **importanti** (servizi postali, gestione dei rifiuti, chimica, alimentare, manifattura di prodotti come dispositivi medici, computer e veicoli, fornitori digitali, ricerca), in genere a partire dalle medie imprese. L'autorità nazionale è l'**Agenzia per la cybersicurezza nazionale** (ACN), e il CSIRT Italia riceve le notifiche.

Gli obblighi principali sono quattro. La **registrazione**: ogni anno, tra il 1° gennaio e il 28 febbraio, i soggetti si registrano sulla piattaforma dell'ACN, che entro aprile comunica chi rientra nell'elenco. Le **misure di sicurezza**, basate sull'analisi dei rischi e su un approccio "multi-rischio", che l'articolo 21 della direttiva elenca per aree: politiche di gestione del rischio, gestione degli incidenti, continuità operativa e backup, sicurezza della catena di approvvigionamento, sicurezza nello sviluppo e nella manutenzione dei sistemi, valutazione dell'efficacia delle misure, igiene informatica e formazione, crittografia, sicurezza del personale e controllo degli accessi, autenticazione a più fattori. Le **notifiche** degli incidenti significativi (capitolo 33): preallarme entro 24 ore, notifica entro 72 ore, relazione finale entro un mese. La **responsabilità della direzione**: gli organi di amministrazione approvano le misure, ne sorvegliano l'attuazione, devono seguire una formazione specifica e possono essere ritenuti personalmente responsabili delle violazioni. Per i soggetti entrati nell'elenco nel 2025 l'obbligo di notifica è scattato a gennaio 2026 e le misure di sicurezza di base dovevano essere adottate entro l'autunno 2026; per chi è entrato nel 2026 le stesse scadenze si spostano di un anno. Le sanzioni arrivano a 10 milioni di euro o al 2% del fatturato mondiale per i soggetti essenziali, e a 7 milioni o all'1,4% per gli importanti.

Accanto alla NIS2, in Italia il **Perimetro di sicurezza nazionale cibernetica** (decreto-legge 105/2019) impone obblighi più severi ai soggetti che gestiscono i sistemi più importanti per la sicurezza dello Stato, compresa la verifica preventiva di alcune forniture tecnologiche da parte del Centro di valutazione e certificazione nazionale; e la **legge 90/2024** ha introdotto obblighi di notifica e la figura del referente per la cybersicurezza nelle pubbliche amministrazioni, oltre a inasprire le pene per i reati informatici (capitolo 32).

### Prodotti, finanza, dati

Gli altri regolamenti principali sono stati incontrati nei capitoli precedenti:

- il **DORA** (*Digital Operational Resilience Act*, regolamento UE 2022/2554), applicato dal gennaio 2025 al settore finanziario, con requisiti su gestione del rischio ICT, notifica degli incidenti gravi, test di resilienza, compresi i test di penetrazione guidati dalla minaccia (capitolo 32), e controllo dei fornitori ICT critici, che per la prima volta sono sorvegliati direttamente dalle autorità europee;
- il **Cyber Resilience Act** (regolamento UE 2024/2847), che impone ai produttori di prodotti con elementi digitali la sicurezza fin dalla progettazione, la gestione delle vulnerabilità e gli aggiornamenti per il periodo di supporto, con le notifiche delle vulnerabilità sfruttate dal settembre 2026 e gli altri obblighi dal dicembre 2027 (capitoli 31 e 37);
- il **Data Act** (regolamento UE 2023/2854), applicato dal settembre 2025, che dà agli utenti dei prodotti connessi il diritto di accedere ai dati che generano e facilita il passaggio da un fornitore cloud a un altro;
- il **Cybersecurity Act** (regolamento UE 2019/881), che ha rafforzato l'ENISA e istituito schemi europei di **certificazione** della sicurezza, il primo dei quali, EUCC, basato sui *Common Criteria*, è in vigore dal 2025.

### L'AI Act

L'**AI Act** (regolamento UE 2024/1689) è la prima legge organica al mondo sull'intelligenza artificiale (capitolo 24). Segue un approccio **basato sul rischio**: più un uso dell'IA può danneggiare le persone, più gli obblighi sono severi.

<figure>
<img src="fig/c38_rischio_ia.svg" alt="">
<figcaption>Figura – I livelli di rischio dell'AI Act, con alcuni esempi. Ai modelli di IA per finalità generali si applicano inoltre obblighi propri, più severi per quelli con rischio sistemico.</figcaption>
</figure>

Sono **vietati**, dal febbraio 2025, gli usi considerati incompatibili con i diritti fondamentali: il punteggio sociale, la manipolazione che sfrutta le vulnerabilità delle persone, il riconoscimento delle emozioni nei luoghi di lavoro e nelle scuole, la raccolta indiscriminata di immagini di volti da Internet, e, salvo eccezioni ristrette, l'identificazione biometrica a distanza in tempo reale negli spazi pubblici. I sistemi ad **alto rischio**, come quelli usati per selezionare il personale, valutare gli studenti, concedere crediti o come componenti di sicurezza di prodotti regolati, devono rispettare requisiti di gestione del rischio, qualità dei dati, documentazione, trasparenza, supervisione umana, accuratezza e **sicurezza informatica**. I sistemi a **rischio limitato** hanno obblighi di trasparenza: chi parla con un chatbot deve saperlo, e i contenuti generati o manipolati, come i *deepfake*, devono essere riconoscibili. I fornitori dei **modelli per finalità generali** devono documentarli e rispettare il diritto d'autore dal 2025, e quelli dei modelli più potenti valutarne e mitigarne i rischi sistemici, compresi quelli di sicurezza informatica. Il regolamento di semplificazione detto *Digital Omnibus*, approvato definitivamente dal Consiglio nel giugno 2026, ha rinviato gli obblighi per i sistemi ad alto rischio al dicembre 2027 e, per quelli integrati in prodotti regolati, all'agosto 2028, e ha aggiunto il divieto di generare immagini intime non consensuali. In Italia la **legge 132/2025**, la prima legge nazionale sull'IA nell'Unione, in vigore dal 10 ottobre 2025, ha designato AgID e ACN come autorità competenti, introdotto il reato di diffusione illecita di contenuti generati o alterati con l'IA e fissato regole per l'uso dell'IA da parte dei minori di 14 anni, nelle professioni, nella sanità e nella pubblica amministrazione.

## La governance della sicurezza

### Chi decide e chi risponde

**Governare** la sicurezza significa decidere quali rischi l'organizzazione accetta, con quali risorse li riduce e come verifica i risultati. Sono decisioni della **direzione**, non del reparto informatico, ed è proprio quello che la NIS2 ha reso esplicito con la responsabilità degli organi di amministrazione. Il **CISO** (*Chief Information Security Officer*) guida la funzione di sicurezza, propone strategie e investimenti, riferisce alla direzione sullo stato dei rischi, ed è bene che non dipenda direttamente da chi gestisce i sistemi, per evitare il conflitto tra chi deve far funzionare le cose in fretta e chi deve controllarne la sicurezza. Il **DPO** ha un ruolo diverso e complementare: vigila sulla protezione dei dati personali in modo indipendente. Il modello delle **tre linee** distingue chi gestisce il rischio nelle attività quotidiane (prima linea, per esempio i gruppi informatici), chi definisce regole e le controlla (seconda linea, come la funzione di sicurezza e la compliance) e chi verifica in modo indipendente l'insieme (terza linea, l'audit interno).

### I sistemi di gestione

Lo standard di riferimento è la **ISO/IEC 27001**, la norma internazionale sui **sistemi di gestione della sicurezza delle informazioni** (SGSI). Non prescrive tecnologie, ma un modo di lavorare: definire il contesto e il perimetro, valutare i rischi (capitolo 26), scegliere i controlli necessari, attuarli, misurarne l'efficacia e migliorare, secondo il ciclo **Plan-Do-Check-Act**. L'allegato A dell'edizione 2022 elenca 93 controlli in quattro temi (organizzativi, sulle persone, fisici, tecnologici), descritti nel dettaglio nella **ISO/IEC 27002**; l'organizzazione dichiara quali applica e perché nella *dichiarazione di applicabilità*. Un ente di certificazione accreditato verifica il sistema con audit periodici e rilascia un **certificato** valido tre anni, spesso richiesto da clienti e bandi pubblici. Attorno alla 27001 c'è un'intera famiglia di norme: la 27005 sulla gestione del rischio, la 27017 e la 27018 per il cloud, la 27701 per la gestione della privacy, rinnovata nel 2025 come norma autonoma, e, fuori dalla famiglia, la ISO 22301 sulla continuità operativa.

<figure>
<img src="fig/c38_pdca.svg" alt="">
<figcaption>Figura – Il ciclo Plan-Do-Check-Act di un sistema di gestione. Il valore della certificazione sta nel ciclo che si ripete, non nel documento iniziale.</figcaption>
</figure>

Il **NIST Cybersecurity Framework**, nella versione 2.0 del febbraio 2024, è il quadro più usato per descrivere e confrontare la sicurezza di un'organizzazione. Organizza i risultati da raggiungere in sei **funzioni**: **Governare** (aggiunta nella versione 2.0), Identificare, Proteggere, Rilevare, Rispondere e Ripristinare, divise in categorie e sottocategorie. Un'organizzazione descrive il proprio **profilo attuale** e il **profilo obiettivo** e pianifica il percorso tra i due, come fa il laboratorio. In Italia il *Framework nazionale per la cybersecurity e la data protection*, sviluppato dal laboratorio nazionale di cybersecurity del CINI e dall'Università Sapienza di Roma con il contributo del Garante, ne adatta la struttura al contesto italiano, e l'ACN lo ha usato come riferimento per esprimere le misure di sicurezza di base della NIS2.

### Politiche, persone e fornitori

La governance si traduce in documenti e abitudini: **politiche** approvate dalla direzione, brevi e comprensibili, che dicono che cosa ci si aspetta da ciascuno; **procedure** che dicono come farlo; **formazione** continua, adatta ai ruoli, che spieghi i perché e non solo i divieti; **metriche** comunicate periodicamente alla direzione in un linguaggio di rischio e di impatto sulle attività, non di numeri di allarmi. Un'attenzione crescente va ai **fornitori**: la NIS2 e il DORA chiedono di valutare la sicurezza della catena di approvvigionamento, di inserire nei contratti requisiti di sicurezza, diritti di verifica e obblighi di notifica, e di prevedere che cosa fare se un fornitore critico viene compromesso o fallisce.

### L'etica professionale

Chi lavora nella sicurezza ha accesso a sistemi, dati e conoscenze che possono fare molto male se usati senza scrupoli. I codici etici delle associazioni professionali, come quelli dell'ACM e dell'(ISC)², chiedono di proteggere la società e le persone, agire con onestà e nei limiti delle autorizzazioni, mantenere le competenze aggiornate e rifiutare incarichi per cui non si è preparati. Nella pratica questo significa operare solo con autorizzazione (capitolo 32), segnalare in modo responsabile le vulnerabilità scoperte (capitolo 31), trattare con rispetto i dati personali incontrati durante il lavoro, anche quando sarebbe facile curiosare, e riflettere sugli usi possibili degli strumenti che si costruiscono. Molte tecniche di questo libro sono a **duplice uso**: servono a difendere e potrebbero servire ad attaccare. La scelta di come usarle è ciò che distingue un professionista della sicurezza.

## !Riepilogo

- Il GDPR protegge qualsiasi informazione su una persona identificabile; distingue interessato, titolare, responsabile e DPO, e impone principi (finalità, minimizzazione, conservazione limitata, sicurezza) che il titolare deve saper dimostrare.
- Ogni trattamento ha una base giuridica tra sei; il consenso è solo una di esse. Gli interessati hanno diritti di accesso, rettifica, cancellazione, portabilità, opposizione e tutela dalle decisioni automatizzate.
- Registro dei trattamenti, privacy by design, DPIA e notifica delle violazioni entro 72 ore sono gli strumenti principali; i trasferimenti fuori dall'Unione richiedono adeguatezza o garanzie.
- I dati pseudonimizzati restano personali; anonimizzare è difficile, perché pochi quasi-identificatori bastano a riconoscere le persone. K-anonimato, l-diversità e privacy differenziale offrono garanzie crescenti.
- La NIS2, attuata in Italia dal d.lgs. 138/2024, impone a soggetti essenziali e importanti registrazione, misure di sicurezza, notifiche in 24 ore, 72 ore e un mese, e responsabilità personale della direzione.
- DORA, Cyber Resilience Act, Data Act, Cybersecurity Act e AI Act completano il quadro europeo; l'AI Act classifica gli usi dell'IA per livello di rischio, con obblighi per l'alto rischio rinviati al 2027-2028.
- La governance assegna alla direzione le decisioni sul rischio, al CISO la guida della sicurezza e al DPO la vigilanza sulla privacy; la ISO/IEC 27001 organizza la sicurezza come un sistema di gestione che migliora nel tempo, il NIST CSF 2.0 come profili attuali e obiettivo.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Quali di questi sono dati personali: l'indirizzo IP di un visitatore di un sito; il numero di dipendenti di un'azienda; la targa di un'auto; l'impronta hash di un indirizzo email; la media dei voti di una classe di 25 studenti? Motiva.</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Un'azienda affida la gestione delle paghe a uno studio esterno che usa un software in cloud. Individua titolare, responsabili e interessati, e indica che cosa deve contenere il contratto con lo studio.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Perché il consenso non è una base giuridica adatta per il trattamento dei dati dei dipendenti? Quali basi si usano invece per le paghe e per la videosorveglianza dei locali?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Un'azienda scopre di sabato mattina che un portatile non cifrato con i dati di 3.000 clienti è stato rubato. Che cosa deve fare, a chi, ed entro quando? Che cosa sarebbe cambiato se il disco fosse stato cifrato?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Spiega la differenza tra pseudonimizzazione e anonimizzazione, e perché togliere nome e cognome da un insieme di dati sanitari di solito non basta.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>6.</b> Nella privacy differenziale, che cosa rappresenta il parametro ε? Perché il rumore impedisce l'attacco per differenza, e che cosa succede se si rispondono molte domande sugli stessi dati?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Perché i trasferimenti di dati verso gli Stati Uniti sono stati oggetto di due sentenze della Corte di giustizia? Su che cosa si basa oggi il loro uso?</p>
<p class="esercizio"><span class="liv">◆</span> <b>8.</b> Quali obblighi impone la NIS2 a un soggetto importante? Che cosa cambia per gli amministratori dell'azienda?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Un ospedale privato, un produttore di telecamere connesse e una banca: quali norme europee si applicano a ciascuno, tra GDPR, NIS2, DORA e Cyber Resilience Act?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Classifica secondo l'AI Act: un sistema che seleziona i curriculum; un chatbot di assistenza clienti; un sistema che valuta il coinvolgimento degli studenti dalle espressioni del viso; un filtro antispam. Quali obblighi derivano per ciascuno?</p>
<p class="esercizio"><span class="liv">◆</span> <b>11.</b> Perché è opportuno che il CISO non dipenda dal responsabile dei sistemi informativi? Che cosa distingue il suo ruolo da quello del DPO?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Descrivi il ciclo PDCA applicato alla ISO/IEC 27001. Che cos'è la dichiarazione di applicabilità?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Che cosa sono il profilo attuale e il profilo obiettivo nel NIST CSF 2.0? Perché nella versione 2.0 è stata aggiunta la funzione Governare?</p>
<p class="esercizio"><span class="liv">◆</span> <b>14.</b> Che cosa si intende per strumenti a duplice uso? Fai due esempi tratti dai capitoli precedenti e indica quali principi etici ne guidano l'uso.</p>

## !Laboratorio di programmazione

I laboratori usano Python 3, SQLite e Node.js, senza pacchetti aggiuntivi. Tutti i dati sono inventati; i nomi delle persone sono di fantasia.

### Togliere i nomi non basta

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Su un insieme di dati sanitari senza nomi, misura il k-anonimato rispetto a data di nascita, sesso e CAP; collegalo a un elenco pubblico per reidentificare le persone; poi generalizza i quasi-identificatori e sopprimi i gruppi troppo piccoli fino a ottenere k ≥ 3.</p>

```python
"""anonimizza.py - togliere i nomi non basta: k-anonimato, attacco di collegamento
e generalizzazione dei quasi-identificatori."""
import random
from collections import Counter

random.seed(4)
CAP = ["10121", "10126", "10138", "10141", "16121", "16129", "16145"]
DIAGNOSI = ["diabete", "asma", "ipertensione", "emicrania", "allergia", "gastrite"]
NOMI = ["Anna Bassi", "Luigi Conti", "Sara Ferri", "Paolo Greco", "Elena Riva",
        "Marco Sala", "Giulia Testa", "Davide Villa", "Chiara Marini", "Fabio Leone"]

# dati sanitari "anonimi": niente nome, ma data di nascita, sesso e CAP
pazienti = [{"nascita": f"{random.randint(1950, 2004)}-{random.randint(1, 12):02d}-"
                        f"{random.randint(1, 28):02d}",
             "sesso": random.choice("MF"), "cap": random.choice(CAP),
             "diagnosi": random.choice(DIAGNOSI)} for _ in range(60)]
# un elenco pubblico (simulato) con nomi e gli stessi tre attributi
pubblico = [dict(nome=n, **{k: p[k] for k in ("nascita", "sesso", "cap")})
            for n, p in zip(NOMI, pazienti[:10])]


def k_anonimato(righe, qi):
    gruppi = Counter(tuple(r[c] for c in qi) for r in righe)
    return min(gruppi.values()), sum(1 for v in gruppi.values() if v == 1)


qi = ("nascita", "sesso", "cap")
k, unici = k_anonimato(pazienti, qi)
print(f"dati originali: k = {k}, {unici} pazienti su {len(pazienti)} unici")

print("attacco di collegamento con l'elenco pubblico:")
for persona in pubblico[:4]:
    trovati = [p for p in pazienti if all(p[c] == persona[c] for c in qi)]
    if len(trovati) == 1:
        print(f"   {persona['nome']:13} -> {trovati[0]['diagnosi']}")


def generalizza(p):
    anno = int(p["nascita"][:4])
    return {"eta": f"{(2026 - anno) // 20 * 20}-{(2026 - anno) // 20 * 20 + 19}",
            "sesso": p["sesso"], "area": p["cap"][:2] + "xxx",
            "diagnosi": p["diagnosi"]}


generalizzati = [generalizza(p) for p in pazienti]
qi2 = ("eta", "sesso", "area")
k, unici = k_anonimato(generalizzati, qi2)
print(f"\ndopo la generalizzazione (età per ventenni, CAP a 2 cifre): k = {k}")
gruppi = Counter(tuple(r[c] for c in qi2) for r in generalizzati)
piccoli = {g for g, n in gruppi.items() if n < 3}
finali = [r for r in generalizzati if tuple(r[c] for c in qi2) not in piccoli]
k, _ = k_anonimato(finali, qi2)
soppressi = len(generalizzati) - len(finali)
print(f"dopo la soppressione dei gruppi con meno di 3 persone: k = {k}, "
      f"righe tolte: {soppressi}")
omogenei = [g for g in {tuple(r[c] for c in qi2) for r in finali}
            if len({r["diagnosi"] for r in finali
                    if tuple(r[c] for c in qi2) == g}) == 1]
print(f"gruppi in cui tutti hanno la stessa diagnosi: {len(omogenei)}")
```

```text
dati originali: k = 1, 60 pazienti su 60 unici
attacco di collegamento con l'elenco pubblico:
   Anna Bassi    -> asma
   Luigi Conti   -> ipertensione
   Sara Ferri    -> asma
   Paolo Greco   -> gastrite

dopo la generalizzazione (età per ventenni, CAP a 2 cifre): k = 1
dopo la soppressione dei gruppi con meno di 3 persone: k = 4, righe tolte: 1
gruppi in cui tutti hanno la stessa diagnosi: 0
```

Con data di nascita completa, sesso e CAP, ognuno dei 60 pazienti è **unico**, e chiunque disponga di un elenco con nomi e quegli stessi tre attributi scopre la diagnosi delle persone che conosce: è l'esperimento di Sweeney in miniatura. La generalizzazione (età per fasce di vent'anni, solo le prime due cifre del CAP) da sola non basta, perché resta un gruppo con una sola persona; sopprimendolo si ottiene k = 4. In questo caso nessun gruppo ha una diagnosi unica, ma con dati reali capita spesso, ed è il motivo della l-diversità. Il prezzo è la perdita di dettaglio: un ricercatore che volesse studiare le differenze tra quartieri della stessa città non potrebbe più farlo. Estensioni: cercare automaticamente la generalizzazione minima che raggiunge un certo k; aggiungere il controllo di l-diversità con l = 2; misurare l'utilità dei dati confrontando le frequenze delle diagnosi prima e dopo.

### Privacy differenziale

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Realizza il meccanismo di Laplace per rispondere a domande di conteggio con privacy differenziale; misura l'errore al variare di ε e mostra che l'attacco per differenza, che senza rumore rivela con certezza il dato di una persona, non funziona più.</p>

Il dato in esame è delicato: se un dipendente ha usato il servizio di supporto psicologico aziendale. Un conteggio cambia al massimo di 1 aggiungendo o togliendo una persona (la *sensibilità*), quindi basta un rumore di Laplace di scala 1/ε. Il rumore si ottiene come differenza di due variabili esponenziali, una proprietà della distribuzione di Laplace (capitolo 23).

```python
"""privacy_differenziale.py - il meccanismo di Laplace: statistiche utili sul gruppo
che non rivelano nulla sul singolo, nemmeno con l'attacco per differenza."""
import random
import statistics

random.seed(11)
# 1.000 dipendenti: per ciascuno, se ha usato il servizio di supporto psicologico
dati = [random.random() < 0.12 for _ in range(1000)]
dati[0] = True                                # la persona che l'attaccante conosce


def laplace(scala):
    """rumore di Laplace: differenza di due esponenziali indipendenti"""
    return random.expovariate(1 / scala) - random.expovariate(1 / scala)


def conta(righe, epsilon):
    """un conteggio cambia al più di 1 per persona (sensibilità 1)"""
    return sum(righe) + laplace(1 / epsilon)


vero = sum(dati)
print(f"conteggio vero: {vero}")
print("epsilon   risposta tipica   errore medio")
for eps in (0.05, 0.1, 0.5, 1, 5):
    risposte = [conta(dati, eps) for _ in range(2000)]
    errore = statistics.mean(abs(r - vero) for r in risposte)
    print(f"{eps:7}   {risposte[0]:15.1f}   {errore:12.1f}")

# attacco per differenza: tutti meno la persona 0, poi tutti
print("\nattacco per differenza su una persona")
esatto = sum(dati) - sum(dati[1:])
print(f"  senza rumore: {esatto}  (si scopre il dato con certezza)")
for eps in (0.1, 1):
    stime = [conta(dati, eps) - conta(dati[1:], eps) for _ in range(5)]
    print(f"  epsilon {eps:<4} " + "  ".join(f"{s:6.1f}" for s in stime))
```

```text
conteggio vero: 117
epsilon   risposta tipica   errore medio
   0.05             117.5           19.4
    0.1             105.2            9.9
    0.5             121.2            2.0
      1             116.6            1.0
      5             117.0            0.2

attacco per differenza su una persona
  senza rumore: 1  (si scopre il dato con certezza)
  epsilon 0.1   -10.4    25.9     2.2     8.7    26.7
  epsilon 1       2.2    -1.2     2.1     0.4     3.5
```

La tabella mostra il compromesso tra privacy e precisione: con ε = 1 il conteggio è sbagliato in media di una sola unità, del tutto accettabile per una statistica su mille persone; con ε = 0,05 l'errore sale a circa 20. L'attacco per differenza, che senza protezione rivela con certezza che la persona 0 ha usato il servizio, con il rumore produce stime che oscillano ben oltre lo 0 e l'1, e non permettono di concludere nulla. Ogni risposta però consuma una parte del **budget di privacy**: ripetendo molte volte la stessa domanda e facendo la media, il rumore si annulla. Per questo i sistemi reali tengono il conto dell'ε speso e smettono di rispondere quando il budget è esaurito. Estensioni: realizzare la contabilità del budget con un limite complessivo; applicare il meccanismo a una media, calcolandone la sensibilità; confrontare il risultato con la libreria OpenDP.

### Il registro dei trattamenti

<p class="esercizio"><span class="lang">SQL</span><span class="liv">◆◆</span> Rappresenta in SQLite il registro dei trattamenti di una piccola azienda e scrivi le interrogazioni che trovano automaticamente basi giuridiche o termini di conservazione mancanti, trasferimenti fuori dallo Spazio economico europeo senza garanzie, trattamenti che richiedono una DPIA e dati conservati oltre il termine.</p>

```sql
-- registro.sql - il registro dei trattamenti (art. 30 GDPR) e tre controlli
-- automatici di conformità. Uso: sqlite3 < registro.sql
.mode column
.headers on
CREATE TABLE trattamento (
  id INTEGER PRIMARY KEY, nome TEXT, finalita TEXT,
  base_giuridica TEXT,          -- art. 6: contratto, obbligo legale, consenso...
  categorie TEXT,               -- 'comuni' oppure 'particolari' (art. 9: salute...)
  conservazione_mesi INTEGER,   -- termine dichiarato
  paese_destinazione TEXT,      -- dove finiscono i dati
  garanzia_trasferimento TEXT,  -- adeguatezza, clausole contrattuali tipo...
  dpia INTEGER                  -- valutazione d'impatto svolta (1) o no (0)
);
INSERT INTO trattamento VALUES
 (1,'Paghe','gestione del rapporto di lavoro','obbligo legale','comuni',
  120,'IT',NULL,0),
 (2,'Clienti e fatture','esecuzione dei contratti','contratto','comuni',
  120,'IT',NULL,0),
 (3,'Newsletter','marketing','consenso','comuni',24,'US','DPF',0),
 (4,'Videosorveglianza','sicurezza dei locali','interesse legittimo','comuni',
  1,'IT',NULL,0),
 (5,'Infermeria aziendale','medicina del lavoro','obbligo legale','particolari',
  NULL,'IT',NULL,0),
 (6,'Analisi comportamento web','profilazione',NULL,'comuni',36,'IN',NULL,0),
 (7,'Assistente IA per i CV','selezione del personale','interesse legittimo',
  'comuni',12,'US',NULL,0);

-- archivio: quando ciascun dato è stato raccolto
CREATE TABLE dato (trattamento INTEGER, raccolto TEXT);
WITH RECURSIVE n(k) AS (SELECT 0 UNION ALL SELECT k + 1 FROM n WHERE k < 199)
INSERT INTO dato SELECT 1 + k % 7, date('2026-12-01', printf('-%d days', k * 11))
FROM n;

.print '--- 1. trattamenti senza base giuridica o senza termine di conservazione'
SELECT id, nome, coalesce(base_giuridica, 'MANCANTE') AS base,
       coalesce(conservazione_mesi, 'MANCANTE') AS conservazione
FROM trattamento WHERE base_giuridica IS NULL OR conservazione_mesi IS NULL;

.print ''
.print '--- 2. trasferimenti fuori dallo Spazio economico europeo senza garanzie'
SELECT id, nome, paese_destinazione AS paese FROM trattamento
WHERE paese_destinazione NOT IN ('IT','FR','DE','ES','AT','NL','BE','IE')
  AND garanzia_trasferimento IS NULL;

.print ''
.print '--- 3. trattamenti che richiedono probabilmente una DPIA (art. 35)'
SELECT id, nome,
  CASE WHEN categorie = 'particolari' THEN 'dati sanitari'
       WHEN finalita IN ('profilazione','selezione del personale')
         THEN 'valutazione sistematica di persone'
       WHEN nome LIKE 'Video%' THEN 'sorveglianza sistematica' END AS motivo
FROM trattamento
WHERE dpia = 0 AND (categorie = 'particolari' OR nome LIKE 'Video%'
      OR finalita IN ('profilazione','selezione del personale'));

.print ''
.print '--- 4. dati conservati oltre il termine dichiarato, da cancellare'
SELECT t.nome, count(*) AS dati_scaduti, min(d.raccolto) AS il_piu_vecchio
FROM dato d JOIN trattamento t ON t.id = d.trattamento
WHERE t.conservazione_mesi IS NOT NULL
  AND d.raccolto < date('2026-12-01', printf('-%d months', t.conservazione_mesi))
GROUP BY t.id ORDER BY dati_scaduti DESC;
```

```text
--- 1. trattamenti senza base giuridica o senza termine di conservazione
id  nome                       base            conservazione
--  -------------------------  --------------  -------------
5   Infermeria aziendale       obbligo legale  MANCANTE
6   Analisi comportamento web  MANCANTE        36

--- 2. trasferimenti fuori dallo Spazio economico europeo senza garanzie
id  nome                       paese
--  -------------------------  -----
6   Analisi comportamento web  IN
7   Assistente IA per i CV     US

--- 3. trattamenti che richiedono probabilmente una DPIA (art. 35)
id  nome                       motivo
--  -------------------------  ----------------------------------
4   Videosorveglianza          sorveglianza sistematica
5   Infermeria aziendale       dati sanitari
6   Analisi comportamento web  valutazione sistematica di persone
7   Assistente IA per i CV     valutazione sistematica di persone

--- 4. dati conservati oltre il termine dichiarato, da cancellare
nome                       dati_scaduti  il_piu_vecchio
-------------------------  ------------  --------------
Videosorveglianza          29            2020-12-03
Assistente IA per i CV     24            2021-01-16
Newsletter                 19            2020-12-14
Analisi comportamento web  14            2021-01-27
```

Ogni riga del risultato è un'azione da intraprendere. L'analisi del comportamento sul sito non ha una base giuridica e trasferisce i dati in India senza garanzie: va fermata finché non si risolvono entrambe le cose. L'assistente di IA per i curriculum è un trattamento ad alto rischio per il GDPR e, dal 2027, anche per l'AI Act, e invia i dati negli Stati Uniti a un fornitore senza garanzie dichiarate. La videosorveglianza ha il problema più comune di tutti: le immagini dovrebbero essere cancellate dopo un mese, ma l'archivio ne contiene di anni prima. La newsletter, invece, trasferisce i dati negli Stati Uniti con il Data Privacy Framework, e non compare tra i problemi. Estensioni: aggiungere la tabella dei responsabili esterni con la data del contratto e segnalare quelli scaduti; generare automaticamente il testo della cancellazione periodica; collegare i trattamenti ai sistemi informatici che li supportano.

### Un'analisi delle lacune con il NIST CSF

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆</span> Scrivi un programma che, a partire dal livello di maturità di alcune categorie del NIST CSF 2.0, mostri il profilo attuale per funzione rispetto all'obiettivo e l'elenco delle lacune in ordine di priorità.</p>

I livelli, da 0 (assente) a 4 (ottimizzato), sono quelli che emergerebbero da interviste e verifiche documentali in una media impresa; il profilo obiettivo, livello 3 per tutto, è una scelta della direzione.

```json
{
  "GV.RR": ["ruoli e responsabilità", 3],
  "GV.PO": ["politica di sicurezza", 2],
  "GV.SC": ["rischio dei fornitori", 0],
  "ID.AM": ["inventario degli asset", 1],
  "ID.RA": ["valutazione del rischio", 2],
  "PR.AA": ["identità e MFA", 3],
  "PR.AT": ["formazione", 2],
  "PR.DS": ["protezione dei dati e backup", 3],
  "PR.PS": ["aggiornamenti e configurazioni", 2],
  "DE.CM": ["monitoraggio continuo", 1],
  "DE.AE": ["analisi degli eventi", 1],
  "RS.MA": ["gestione degli incidenti", 1],
  "RS.CO": ["notifiche (24h/72h)", 0],
  "RC.RP": ["piano di ripristino provato", 1]
}
```

```javascript
// maturita.mjs - analisi delle lacune rispetto alle funzioni del NIST CSF 2.0
// livelli: 0 assente, 1 iniziale, 2 definito, 3 gestito, 4 ottimizzato
import { readFileSync } from "node:fs";

const FUNZIONI = { GV: "Governare", ID: "Identificare", PR: "Proteggere",
                   DE: "Rilevare", RS: "Rispondere", RC: "Ripristinare" };
const controlli = Object.entries(JSON.parse(readFileSync(process.argv[2], "utf8")))
  .map(([id, [titolo, livello]]) =>
    ({ id, titolo, livello, funzione: FUNZIONI[id.slice(0, 2)] }));
const OBIETTIVO = 3;             // il profilo obiettivo scelto dalla direzione

const funzioni = [...new Set(controlli.map((c) => c.funzione))];
console.log("funzione       media  profilo (#### = un livello, | = obiettivo)");
for (const f of funzioni) {
  const livelli = controlli.filter((c) => c.funzione === f).map((c) => c.livello);
  const media = livelli.reduce((a, b) => a + b, 0) / livelli.length;
  const barra = "#".repeat(Math.round(media * 4)).padEnd(OBIETTIVO * 4) + "|";
  console.log(`${f.padEnd(14)} ${media.toFixed(1).padStart(5)}  ${barra}`);
}

console.log("\nlacune in ordine di priorità (distanza dall'obiettivo):");
const lacune = controlli.filter((c) => c.livello < OBIETTIVO)
  .sort((a, b) => a.livello - b.livello || a.id.localeCompare(b.id));
for (const c of lacune) {
  console.log(`  ${c.id}  ${c.titolo.padEnd(31)} ${c.livello} -> ${OBIETTIVO}`);
}
const pronti = controlli.length - lacune.length;
console.log(`\n${pronti} controlli su ${controlli.length} già al livello obiettivo`);
```

```text
funzione       media  profilo (#### = un livello, | = obiettivo)
Governare        1.7  #######     |
Identificare     1.5  ######      |
Proteggere       2.5  ##########  |
Rilevare         1.0  ####        |
Rispondere       0.5  ##          |
Ripristinare     1.0  ####        |

lacune in ordine di priorità (distanza dall'obiettivo):
  GV.SC  rischio dei fornitori           0 -> 3
  RS.CO  notifiche (24h/72h)             0 -> 3
  DE.AE  analisi degli eventi            1 -> 3
  DE.CM  monitoraggio continuo           1 -> 3
  ID.AM  inventario degli asset          1 -> 3
  RC.RP  piano di ripristino provato     1 -> 3
  RS.MA  gestione degli incidenti        1 -> 3
  GV.PO  politica di sicurezza           2 -> 3
  ID.RA  valutazione del rischio         2 -> 3
  PR.AT  formazione                      2 -> 3
  PR.PS  aggiornamenti e configurazioni  2 -> 3

3 controlli su 14 già al livello obiettivo
```

Il quadro è tipico: l'azienda ha investito nella protezione (MFA, backup, configurazioni), ma è debole nel rilevare e nel rispondere, e del tutto scoperta su due punti che la NIS2 rende obbligatori, il rischio dei fornitori e la capacità di notificare un incidente entro 24 ore. Il grafico per funzioni è ciò che si mostra alla direzione; l'elenco ordinato è la base del piano di lavoro, da completare con costi, tempi e responsabili. Estensioni: aggiungere per ogni categoria il costo stimato e ordinare le lacune per rapporto tra beneficio e costo; leggere due valutazioni successive e mostrare i progressi; collegare le categorie ai controlli dell'allegato A della ISO/IEC 27001.

## !Progetto del capitolo

!!! progetto "Progetto: la conformità di una piccola organizzazione"
    **Obiettivo.** Condurre, per un'organizzazione reale o realistica (un'associazione, una piccola azienda, la segreteria di una scuola con l'autorizzazione del dirigente), una valutazione di conformità al GDPR e di maturità della sicurezza, e proporre un piano di miglioramento.

    **Requisiti.**

    1. Il registro dei trattamenti, con almeno sei trattamenti, basi giuridiche, tempi di conservazione, destinatari e trasferimenti.
    2. Una DPIA semplificata per il trattamento più rischioso, con l'analisi dei rischi per le persone e le misure.
    3. Le informative per gli interessati principali, scritte in linguaggio chiaro.
    4. Un'analisi delle lacune sulle funzioni del NIST CSF 2.0, con interviste documentate.
    5. Una procedura di gestione delle violazioni dei dati, con il modello di notifica al Garante.
    6. Un piano di miglioramento in dodici mesi, con priorità, costi stimati e responsabili, presentato in dieci minuti a una "direzione".

    **Consegna.** Tutti i documenti in un'unica cartella e la presentazione.

    **Valutazione suggerita.** Registro e DPIA (35%), informative e procedura (20%), analisi delle lacune (25%), piano e presentazione (20%).

## !Soluzioni degli esercizi di teoria

1. L'indirizzo IP è un dato personale, perché con altre informazioni (per esempio quelle del fornitore di connessione) permette di identificare la persona. Il numero di dipendenti no. La targa sì, perché identifica il proprietario attraverso il registro dei veicoli. L'impronta di un'email è un dato pseudonimizzato e resta personale: chi conosce l'email può ricalcolarla e confrontarla. La media della classe di solito no, salvo che la classe sia piccolissima o che la media si combini con altre informazioni.
2. Titolare: l'azienda, per i dati dei dipendenti. Responsabile: lo studio delle paghe; il fornitore del software cloud è un sub-responsabile dello studio. Interessati: i dipendenti e i loro familiari a carico. Il contratto (art. 28) deve stabilire oggetto, durata, natura e finalità del trattamento, istruzioni documentate, riservatezza, misure di sicurezza, autorizzazione ai sub-responsabili, assistenza per diritti e violazioni, cancellazione o restituzione dei dati alla fine e diritto di verifica.
3. Perché tra datore di lavoro e dipendente c'è uno squilibrio: il dipendente non è davvero libero di rifiutare. Le paghe si basano sull'esecuzione del contratto di lavoro e sugli obblighi di legge (fiscali, contributivi); la videosorveglianza sul legittimo interesse alla sicurezza dei beni e delle persone, con i limiti dello Statuto dei lavoratori (accordo sindacale o autorizzazione dell'Ispettorato).
4. Deve valutare subito il rischio per i clienti, documentare la violazione e, poiché i dati in chiaro su un portatile rubato presentano un rischio, notificarla al Garante entro 72 ore dalla scoperta, quindi entro martedì mattina; se il rischio è elevato (per esempio dati bancari o sanitari) deve informare anche i clienti senza ingiustificato ritardo. Conviene anche denunciare il furto. Con il disco cifrato con una chiave robusta e non compromessa, il rischio sarebbe stato improbabile: la violazione andrebbe solo documentata, senza notifica né comunicazione.
5. La pseudonimizzazione sostituisce gli identificativi con codici ma permette, con informazioni aggiuntive conservate a parte, di risalire alle persone: i dati restano personali. L'anonimizzazione rende impossibile con mezzi ragionevoli l'identificazione. Togliere nome e cognome non basta perché combinazioni di altri attributi (data di nascita, sesso, CAP, date di ricovero) sono spesso uniche e possono essere collegate a fonti esterne.
6. ε limita quanto il risultato può cambiare a causa dei dati di una singola persona: più è piccolo, più la privacy è forte. Nell'attacco per differenza le due risposte contengono rumori indipendenti, la cui differenza ha un'ampiezza molto maggiore dell'unità che si vorrebbe scoprire. Rispondendo a molte domande la privacy si consuma: gli ε si sommano, e facendo la media di molte risposte il rumore si riduce; serve un budget complessivo.
7. Perché le leggi statunitensi permettono alle agenzie di intelligence di accedere ai dati di cittadini stranieri conservati dai fornitori, con tutele e rimedi giudicati insufficienti rispetto alla Carta dei diritti dell'Unione (sentenze Schrems I del 2015 e Schrems II del 2020). Oggi si basano sul Data Privacy Framework del 2023, valido per le aziende aderenti, oppure sulle clausole contrattuali tipo con una valutazione dei rischi del trasferimento.
8. Registrarsi sulla piattaforma dell'ACN, adottare misure di sicurezza adeguate al rischio nelle aree dell'articolo 21, notificare gli incidenti significativi al CSIRT Italia nei tempi previsti, collaborare con l'autorità. Gli amministratori devono approvare le misure, sorvegliarne l'attuazione e seguire una formazione, e possono rispondere personalmente delle violazioni.
9. Ospedale: GDPR (dati sanitari) e NIS2 (sanità, soggetto essenziale). Produttore di telecamere: GDPR per i dati che tratta direttamente, Cyber Resilience Act per i prodotti e, già oggi, i requisiti della direttiva RED. Banca: GDPR, DORA, che per il settore finanziario prevale sulle misure della NIS2.
10. Selezione dei curriculum: alto rischio, con requisiti di gestione del rischio, dati, documentazione, supervisione umana e sicurezza. Chatbot: rischio limitato, con l'obbligo di informare che si parla con un sistema di IA. Riconoscimento delle emozioni degli studenti: vietato nelle scuole. Filtro antispam: rischio minimo, nessun obbligo specifico.
11. Perché chi gestisce i sistemi è valutato sulla loro disponibilità e sui costi, e potrebbe sacrificare la sicurezza; un CISO indipendente può segnalare i rischi alla direzione senza conflitti di interesse. Il CISO protegge le informazioni dell'organizzazione da tutti i rischi; il DPO vigila sul rispetto dei diritti delle persone i cui dati sono trattati.
12. Plan: contesto, perimetro, valutazione dei rischi, scelta dei controlli e obiettivi. Do: attuazione dei controlli, formazione, documentazione. Check: monitoraggio, misure, audit interni, riesame della direzione. Act: azioni correttive e miglioramento, che alimentano il ciclo successivo. La dichiarazione di applicabilità elenca i controlli dell'allegato A, indica quali sono applicati e quali esclusi, con le motivazioni.
13. Il profilo attuale descrive i risultati di sicurezza che l'organizzazione raggiunge oggi, quello obiettivo quelli che vuole raggiungere in base ai rischi e alle risorse; la differenza è il piano di lavoro. Governare è stata aggiunta per sottolineare che la sicurezza è una responsabilità della direzione: strategia, ruoli, politiche, gestione del rischio della catena di fornitura.
14. Strumenti e conoscenze che servono sia alla difesa sia all'attacco. Esempi: lo scanner di porte del capitolo 32, il fuzzer del capitolo 31, la ricerca dei domini sosia, il motore di regole del SOC usato per capire come eludere i rilevamenti. Li guidano l'autorizzazione, il rispetto delle persone e dei dati, la divulgazione responsabile e la responsabilità verso la società.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 16 ore: GDPR (6 ore), anonimizzazione e privacy differenziale (2 ore), NIS2 e altre norme (4 ore), governance, ISO/IEC 27001 e NIST CSF (3 ore), etica (1 ora), più il laboratorio e il progetto.
    - **Educazione civica**: il capitolo si presta naturalmente a moduli di educazione civica e di diritto; il GDPR è anche l'occasione per far riflettere gli studenti sui propri dati, sui social network e sulle app che usano.
    - **Testi originali**: far leggere almeno alcuni articoli del GDPR (5, 6, 25, 32, 33) e della NIS2 abitua a confrontarsi con le fonti invece che con i riassunti; i provvedimenti del Garante sono casi reali scritti in modo comprensibile.
    - **Simulazione**: un gioco di ruolo in cui la classe, divisa in direzione, CISO, DPO e consulente legale, deve decidere se e come notificare una violazione entro 72 ore, con informazioni che arrivano un po' alla volta, rende concreti molti concetti del capitolo e del capitolo 33.
    - **Aggiornamento**: le norme di questo capitolo cambiano più in fretta del resto del libro; conviene verificare ogni anno date e obblighi sui siti dell'ACN, del Garante e della Commissione europea.
    - **Errori comuni**: credere che il consenso sia sempre necessario; confondere dati pseudonimizzati e anonimi; pensare che la NIS2 riguardi solo il reparto informatico; considerare la certificazione ISO un traguardo invece che un ciclo.
    - **Verifica**: esercizi 1, 2, 5, 8, 11 e 12 per lo scritto; 3, 4, 6, 7, 9, 10, 13 e 14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- Garante per la protezione dei dati personali, *Guida all'applicazione del Regolamento europeo* e i provvedimenti pubblicati su garanteprivacy.it.
- EDPB (Comitato europeo per la protezione dei dati), linee guida su consenso, violazioni dei dati, privacy by design e trasferimenti.
- Agenzia per la cybersicurezza nazionale, documentazione sulla NIS2 e sulle misure di sicurezza di base (acn.gov.it).
- C. Dwork, A. Roth, *The Algorithmic Foundations of Differential Privacy*, disponibile gratuitamente, per chi vuole la matematica della privacy differenziale.
- NIST, *Cybersecurity Framework 2.0*, 2024, e il *Framework nazionale per la cybersecurity e la data protection*.
- I testi ufficiali dei regolamenti, consultabili gratuitamente su EUR-Lex, e la legge 132/2025 su Normattiva.

