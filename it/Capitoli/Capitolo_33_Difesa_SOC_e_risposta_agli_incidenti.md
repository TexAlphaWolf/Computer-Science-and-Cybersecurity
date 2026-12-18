<p class="lead">Nessuna difesa preventiva è perfetta: prima o poi un attaccante supera il perimetro, con una password rubata, una vulnerabilità non ancora corretta o un allegato aperto per sbaglio. Ciò che distingue un incidente contenuto in un'ora da un disastro scoperto dopo mesi è la capacità di accorgersene e di reagire. Questo capitolo descrive la parte della sicurezza che lavora ogni giorno, e ogni notte: il centro operativo di sicurezza (SOC), le fonti da cui raccoglie gli eventi, gli strumenti con cui li correla, il linguaggio comune della matrice MITRE ATT&CK, l'ingegneria del rilevamento, la caccia alle minacce e, quando qualcosa accade davvero, la risposta agli incidenti, con gli obblighi di notifica che la normativa europea e italiana impone. È il rovescio del capitolo 32: gli stessi attacchi, visti da chi li deve fermare.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - descrivere l'organizzazione, i ruoli e gli strumenti di un SOC;
    - scegliere le fonti di eventi più utili e riconoscere gli eventi di sicurezza principali di Windows e Linux;
    - usare la matrice MITRE ATT&CK per descrivere un attacco e misurare la copertura delle regole di rilevamento;
    - scrivere regole di rilevamento e ridurre i falsi positivi, e condurre una caccia alle minacce guidata da un'ipotesi;
    - gestire un incidente nelle sue fasi, dalla preparazione alle lezioni apprese;
    - calcolare le metriche di un SOC e conoscere gli obblighi di notifica di NIS2, GDPR e DORA.

## L'organizzazione della difesa

### Prevenire non basta

Il NIST Cybersecurity Framework 2.0 (capitolo 26) affianca alle funzioni di prevenzione, *Identificare* e *Proteggere*, quelle di *Rilevare*, *Rispondere* e *Ripristinare*, tutte guidate dalla funzione *Governare*. Il motivo è che la prevenzione fallisce sempre, prima o poi, e la differenza la fa il tempo. La misura più nota è il **tempo di permanenza** (*dwell time*): quanto a lungo un attaccante resta nella rete prima di essere scoperto. Nei rapporti annuali M-Trends di Mandiant, basati sulle intrusioni investigate dalla società, la mediana è scesa da oltre un anno nel 2011 a circa due settimane, grazie alla diffusione degli strumenti di rilevamento sui computer e dei SOC, ma anche al ransomware, che si rivela da solo nel momento in cui chiede il riscatto.

<figure>
<img src="fig/c33_permanenza.svg" alt="">
<figcaption>Figura – Mediana globale del tempo di permanenza degli attaccanti, in giorni, negli anni indicati. Per il 2025 la mediana è risalita a 14 giorni; le intrusioni di spionaggio sono rimaste nascoste in media per oltre quattro mesi. Fonte: Mandiant, rapporti M-Trends 2012–2026.</figcaption>
</figure>

Lo stesso rapporto indica che nel 2025 poco più della metà delle organizzazioni ha scoperto l'intrusione con i propri mezzi; le altre lo hanno saputo da terzi, come un fornitore, le forze dell'ordine o l'attaccante stesso con la richiesta di riscatto, e in quei casi la scoperta è arrivata molto più tardi. L'obiettivo di un SOC è far parte della prima metà.

### Il SOC

Un **SOC** (*Security Operations Center*) è la funzione che sorveglia in modo continuo i sistemi di un'organizzazione, analizza gli eventi sospetti e coordina la risposta. Il suo lavoro si organizza tradizionalmente su tre livelli. Gli analisti di **primo livello** esaminano gli allarmi in arrivo, scartano i falsi positivi e aprono un caso per quelli reali (*triage*); quelli di **secondo livello** approfondiscono i casi, ne stabiliscono l'estensione e avviano il contenimento; il **terzo livello** comprende gli specialisti di risposta agli incidenti, i *threat hunter* che cercano attivamente ciò che gli allarmi non hanno visto, e gli **ingegneri del rilevamento** che scrivono e mantengono le regole. Completano il quadro gli analisti di **threat intelligence**, che studiano gli avversari e le loro tecniche.

<figure>
<img src="fig/c33_soc.svg" alt="">
<figcaption>Figura – Il flusso degli eventi in un SOC: dalle fonti alla piattaforma di correlazione, dagli allarmi agli analisti, con l'automazione che esegue le azioni ripetitive.</figcaption>
</figure>

Un SOC che sorveglia ventiquattro ore su ventiquattro richiede almeno una decina di persone per coprire i turni, ferie e malattie comprese: un costo che solo le organizzazioni grandi possono sostenere. Le altre si affidano a fornitori esterni di servizi gestiti, i **MSSP** (*Managed Security Service Provider*) e i servizi di **MDR** (*Managed Detection and Response*), oppure adottano un modello ibrido, con un piccolo gruppo interno che conosce l'organizzazione e un fornitore per le notti e i fine settimana. In ogni caso le decisioni importanti, come isolare un server di produzione, devono avere un responsabile interno chiaramente indicato.

### Le fonti

Un SOC vede solo ciò che viene registrato. Le fonti principali sono i **computer e i server**, con i registri del sistema operativo e soprattutto gli agenti **EDR** (*Endpoint Detection and Response*), che registrano processi, connessioni e modifiche ai file e possono isolare un computer dalla rete con un comando; la **rete**, con i registri dei firewall, i flussi (NetFlow), le richieste DNS e i sistemi di rilevamento delle intrusioni come Suricata e Zeek (capitolo 29); i sistemi di **identità**, che registrano accessi, fallimenti e cambi di privilegi, e che sono diventati il perimetro principale nell'era del cloud (capitolo 28); i servizi **cloud e SaaS**, con i loro registri di amministrazione; le **applicazioni**, che dovrebbero registrare gli eventi di sicurezza come gli accessi, le modifiche dei permessi e gli errori di autorizzazione (capitolo 30).

| Evento di Windows | Significato | Perché interessa |
|---|---|---|
| 4624 / 4625 | accesso riuscito / fallito | password indovinate, accessi anomali |
| 4672 | accesso con privilegi speciali | uso di account amministrativi |
| 4688 | creazione di un processo (con la riga di comando, se attivata) | comandi sospetti, PowerShell offuscato |
| 4720 / 4732 | account creato / aggiunto a un gruppo | persistenza, aumento dei privilegi |
| 7045 | nuovo servizio installato | persistenza, esecuzione remota |
| 1102 | registro di sicurezza cancellato | tentativo di cancellare le tracce |

In Linux le informazioni equivalenti si trovano nei registri di autenticazione (`/var/log/auth.log` o il journal di systemd), nel sottosistema di audit del kernel (`auditd`) e, sempre più spesso, in agenti EDR basati su eBPF. Tre requisiti valgono per tutte le fonti: gli orologi devono essere **sincronizzati** con NTP, altrimenti ricostruire la sequenza degli eventi diventa impossibile; i registri vanno **inviati subito** a un sistema separato, perché un attaccante che controlla un server può cancellare quelli locali; e vanno **conservati** abbastanza a lungo, almeno un anno per le fonti principali, visto che molte intrusioni vengono scoperte dopo mesi. Registrare tutto costa: la scelta delle fonti si fa partendo dalle tecniche che si vogliono rilevare, come si vedrà con ATT&CK.

### SIEM, XDR e SOAR

Il **SIEM** (*Security Information and Event Management*) raccoglie gli eventi di tutte le fonti, li **normalizza** in uno schema comune, perché un indirizzo IP si chiami allo stesso modo nei registri del firewall e in quelli del server web, li conserva e permette di cercarli e di **correlarli** con regole che producono allarmi. Esempi diffusi sono Splunk, Microsoft Sentinel, Elastic Security, Google Security Operations e, tra i progetti open source, Wazuh. Gli schemi comuni, come OCSF ed Elastic Common Schema, permettono di scrivere regole indipendenti dalla fonte. Le piattaforme **XDR** (*Extended Detection and Response*) estendono l'EDR ad altre fonti dello stesso produttore, con una correlazione già pronta. Le piattaforme **SOAR** (*Security Orchestration, Automation and Response*) eseguono in automatico le azioni ripetitive descritte nei *playbook*: arricchire un allarme con le informazioni sull'utente e sull'indirizzo IP, isolare un computer, disattivare un account, aprire un caso nel sistema di gestione. L'automazione libera gli analisti dal lavoro meccanico, ma le azioni con impatto sull'attività, come spegnere un server di produzione, richiedono di norma la conferma di una persona.

## Rilevare

### Indicatori e comportamenti

Un **indicatore di compromissione** (IoC) è un dato osservabile associato a un attacco: l'impronta hash di un file malevolo, un indirizzo IP o un dominio usato per il comando e controllo, il nome di un file o di una chiave di registro. Gli indicatori si scambiano tra organizzazioni attraverso piattaforme come MISP e nei formati standard STIX e TAXII, e sono utili per cercare rapidamente un attacco già noto. Hanno però un limite, che David Bianco ha illustrato con la **piramide del dolore**: alcuni indicatori costano all'attaccante pochissimo da cambiare.

<figure>
<img src="fig/c33_piramide.svg" alt="">
<figcaption>Figura – La piramide del dolore. Bloccare un hash costringe l'attaccante a ricompilare il malware; rilevare il suo comportamento lo costringe a cambiare modo di operare.</figcaption>
</figure>

Un hash cambia ricompilando il programma, un indirizzo IP affittando un altro server, un dominio registrandone uno nuovo. In cima alla piramide ci sono le **TTP** (*Tactics, Techniques and Procedures*), cioè il modo in cui l'attaccante lavora: usare PowerShell con comandi codificati, creare un servizio per sopravvivere ai riavvii, cancellare le copie di sicurezza prima di cifrare i dati. Un rilevamento basato sui comportamenti funziona anche contro strumenti mai visti prima, ed è molto più costoso da aggirare. Per questo il rilevamento moderno si concentra sulle tecniche, e per descriverle serve un linguaggio comune.

### MITRE ATT&CK

**MITRE ATT&CK** (*Adversarial Tactics, Techniques and Common Knowledge*) è una base di conoscenza pubblica e gratuita, mantenuta dal MITRE dal 2013 e aggiornata due volte l'anno, che descrive il comportamento degli attaccanti reali a partire da osservazioni documentate. È organizzata come una matrice. Le colonne sono le **tattiche**, cioè gli obiettivi intermedi dell'attaccante: nella matrice Enterprise sono quindici dalla versione 19 dell'aprile 2026, che ha diviso l'elusione delle difese (*Defense Evasion*) in *Stealth*, il nascondersi, e *Defense Impairment*, il disattivare le difese; vanno dalla *Reconnaissance* alla *Initial Access*, dalla *Persistence* alla *Lateral Movement*, fino alla *Exfiltration* e all'*Impact*. Ogni colonna contiene le **tecniche** con cui l'obiettivo si raggiunge, spesso suddivise in **sotto-tecniche**: per esempio T1059 *Command and Scripting Interpreter* comprende T1059.001 PowerShell. Per ogni tecnica la base di conoscenza descrive le **procedure** osservate, i **gruppi** di attaccanti e il **software** che le usano, le mitigazioni e il modo di rilevarle; dalla versione 18, dell'ottobre 2025, il rilevamento è descritto con *strategie di rilevamento* e *analytics* più strutturate, che indicano quali dati raccogliere e come combinarli. Esistono matrici anche per i dispositivi mobili e per i sistemi industriali (capitolo 37), e progetti collegati come **D3FEND**, che classifica le contromisure difensive, e **ATLAS**, dedicato agli attacchi ai sistemi di intelligenza artificiale (capitolo 24).

ATT&CK serve a molte cose. Descrivere un incidente con i codici delle tecniche lo rende confrontabile con altri; i rapporti di threat intelligence indicano le tecniche usate da un certo gruppo, e un SOC può verificare quali di esse sa rilevare; il red team le usa per pianificare un'emulazione (capitolo 32). L'uso più diffuso è la **mappa della copertura**: per ogni tecnica si indica se esistono le fonti di dati e le regole per rilevarla, come fa il laboratorio. Va però usata con giudizio: una casella colorata significa che esiste una regola, non che la regola funzioni contro tutte le varianti della tecnica, e puntare a coprire tutta la matrice è meno utile che coprire bene le tecniche più usate contro il proprio settore.

### L'ingegneria del rilevamento

Le regole di rilevamento sono software, e vanno trattate come tale. **Sigma** è un formato aperto per scrivere regole sui registri in modo indipendente dal SIEM: una regola descrive in YAML la fonte, le condizioni e i campi, è etichettata con le tecniche ATT&CK e può essere tradotta automaticamente nel linguaggio di interrogazione di ciascuna piattaforma. Per i file e la memoria si usano le regole **YARA** (capitolo 34), per il traffico quelle di **Suricata**. L'approccio del **rilevamento come codice** conserva le regole in un repository, le rivede come il codice applicativo, le prova automaticamente contro registri di esempio e contro emulazioni delle tecniche, e le distribuisce con una pipeline (capitolo 39).

Il problema principale è l'equilibrio tra **falsi positivi** e **falsi negativi**. Il capitolo 29 ha mostrato con la fallacia del tasso di base che anche una regola molto accurata produce soprattutto falsi allarmi se l'evento cercato è raro; un SOC sommerso di allarmi inutili smette di guardarli con attenzione, ed è così che gli allarmi veri vengono ignorati (*alert fatigue*). Le tecniche per migliorare la precisione sono la **messa a punto** delle regole con eccezioni documentate, l'uso di **soglie** e **finestre temporali**, la **correlazione** di più eventi deboli in un segnale forte, come un accesso riuscito subito dopo molti fallimenti, e l'**arricchimento** con il contesto: lo stesso comando ha un significato diverso se eseguito da un amministratore sul proprio computer o da un account di servizio su un server di posta. I laboratori applicano queste idee a un registro di eventi e al raggruppamento degli allarmi in casi.

### La caccia alle minacce

Le regole trovano ciò che qualcuno ha previsto. La **caccia alle minacce** (*threat hunting*) parte invece dall'ipotesi che un attaccante sia già presente senza aver fatto scattare allarmi, e lo cerca attivamente. Una caccia ben fatta parte da un'**ipotesi** precisa, spesso suggerita dalla threat intelligence: "un gruppo che colpisce il nostro settore usa account di servizio per muoversi tra i server; ci sono accessi interattivi di account di servizio?". Si cercano allora nei dati le **anomalie** rispetto al comportamento normale, con tecniche semplici ma efficaci come il conteggio delle occorrenze (*stack counting*): l'eseguibile che compare su un solo computer su mille, l'utente che si collega da un paese mai visto, il servizio installato in una cartella insolita. Il laboratorio in Bash applica questa logica a un registro di accessi SSH. Ogni caccia, che trovi qualcosa o no, deve produrre qualcosa di permanente: una nuova regola, una fonte di dati da aggiungere, o la documentazione di ciò che è normale.

## Rispondere agli incidenti

### Il ciclo della risposta

Un **incidente di sicurezza** è un evento che compromette, o minaccia concretamente, la riservatezza, l'integrità o la disponibilità dei sistemi e dei dati. Per molti anni il riferimento per la loro gestione è stato il modello in quattro fasi della guida NIST SP 800-61: preparazione; rilevamento e analisi; contenimento, eradicazione e ripristino; attività successive all'incidente. Nell'aprile 2025 il NIST ha pubblicato la terza revisione della guida, che inserisce la risposta nelle sei funzioni del Cybersecurity Framework 2.0: la preparazione corrisponde a Governare, Identificare e Proteggere, la risposta vera e propria a Rilevare, Rispondere e Ripristinare, e le lezioni apprese alimentano il miglioramento di tutte. Le fasi pratiche restano le stesse.

<figure>
<img src="fig/c33_ciclo.svg" alt="">
<figcaption>Figura – La risposta agli incidenti nelle funzioni del NIST CSF 2.0. Il ciclo si chiude con le lezioni apprese, che migliorano la preparazione per l'incidente successivo.</figcaption>
</figure>

### La preparazione

Durante un incidente non c'è il tempo di decidere chi fa che cosa. La preparazione produce un **piano di risposta** approvato dalla direzione, con i ruoli: un **responsabile dell'incidente** che coordina e decide, gli specialisti tecnici, chi cura la **comunicazione** interna ed esterna, l'ufficio **legale** e il responsabile della protezione dei dati per le notifiche. Accanto al piano servono i **playbook** per gli scenari più probabili, come ransomware, account compromesso, phishing, fuga di dati e negazione del servizio, con i passi da seguire e le decisioni da prendere. Vanno preparati in anticipo i **contatti esterni**: il CSIRT Italia dell'Agenzia per la cybersicurezza nazionale, la Polizia Postale, l'assicurazione, i fornitori principali e, spesso, una società specializzata in risposta agli incidenti con un contratto già firmato, perché negoziarlo durante l'emergenza fa perdere giorni preziosi.

Due elementi tecnici sono decisivi. Il primo sono i **backup**, secondo la regola 3-2-1-1: tre copie, su due supporti diversi, una fuori sede e una **non modificabile** o scollegata, perché il ransomware cerca e distrugge le copie raggiungibili; e i ripristini vanno provati, non solo i salvataggi. Il secondo è un **canale di comunicazione alternativo**: se l'attaccante controlla la posta e la chat aziendali, il gruppo di risposta non deve coordinarsi proprio lì. Il piano si mette alla prova con le **esercitazioni a tavolino** (*tabletop exercise*), in cui la direzione e i tecnici discutono uno scenario realistico passo per passo, scoprendo le lacune prima che le scopra un attaccante.

!!! esempio "Un playbook: account compromesso"
    Un playbook è una lista di passi e di decisioni, abbastanza breve da essere seguita sotto pressione. Per un account di un dipendente usato da un attaccante, per esempio dopo un phishing riuscito:

    1. **Conferma**: verificare con l'utente, su un canale diverso dalla posta, se riconosce gli accessi e le azioni sospette.
    2. **Contenimento**: disattivare l'account o reimpostarne la password, revocare tutte le sessioni e i token attivi, rimuovere i fattori di autenticazione aggiunti di recente.
    3. **Estensione**: esaminare gli accessi degli ultimi 30 giorni, le regole di inoltro e di cancellazione create nella casella di posta, i file scaricati o condivisi, le applicazioni a cui l'account ha concesso permessi.
    4. **Propagazione**: cercare email inviate dall'account ad altri dipendenti o a clienti, e gli stessi indirizzi di origine su altri account.
    5. **Ripristino**: riattivare l'account con una nuova password e un fattore resistente al phishing, come una passkey (capitolo 28).
    6. **Valutazione delle notifiche**: se l'account trattava dati personali, coinvolgere il responsabile della protezione dei dati per decidere sulla notifica al Garante entro 72 ore.
    7. **Chiusura**: aggiornare il caso, e se la tecnica d'ingresso non era stata rilevata, chiedere una nuova regola.

### Il rilevamento e l'analisi

Un incidente comincia di solito con un allarme o con una segnalazione. Il primo compito è il **triage**: stabilire se si tratta di un incidente reale, classificarne la **gravità** in base ai sistemi e ai dati coinvolti, e decidere chi coinvolgere. Poi si determina l'**estensione** (*scoping*): quali sistemi e account sono coinvolti, da quando, con quale accesso iniziale. Le domande guida sono sempre le stesse: come è entrato, che cosa ha fatto, dove si trova ora, che cosa ha preso. Si ricostruisce una **linea temporale** unendo gli eventi di fonti diverse, come fa il laboratorio in SQL, e si cercano in tutta l'organizzazione gli indicatori e le tecniche trovati sul primo sistema, perché un attaccante raramente si ferma a una sola macchina.

Durante l'analisi si raccolgono le **prove**, secondo l'ordine di volatilità: prima la memoria e le connessioni attive, che scompaiono allo spegnimento, poi i dischi e i registri. Se l'incidente potrebbe avere conseguenze legali, la raccolta deve seguire le regole della **catena di custodia**, che il capitolo 34 descrive insieme alle tecniche di analisi forense. Ogni azione e ogni decisione si annotano con data, ora e autore: il diario dell'incidente servirà per il rapporto finale, per le notifiche e per le lezioni apprese.

### Contenimento, eradicazione e ripristino

Il **contenimento** ferma l'espansione dei danni: isolare dalla rete i computer compromessi, spesso con un comando dell'EDR che lascia attiva la sola connessione verso la console di analisi; disattivare gli account usati dall'attaccante e revocarne le sessioni; bloccare gli indirizzi e i domini di comando e controllo. Il momento va scelto con cura. Contenere troppo presto un attaccante di cui non si conosce ancora l'estensione può spingerlo ad accelerare, a cancellare le tracce o ad attivare il ransomware; aspettare troppo lascia continuare il danno. In presenza di cifratura in corso, invece, non si esita.

L'**eradicazione** elimina la presenza dell'attaccante: rimuove i meccanismi di persistenza, come servizi, attività pianificate e account creati, corregge la vulnerabilità sfruttata per entrare e **reimposta le credenziali** che potrebbero essere state rubate, comprese quelle degli account di servizio e, in Active Directory, la chiave dell'account `krbtgt` (capitolo 35). Spesso la scelta più sicura è reinstallare i sistemi compromessi invece di ripulirli. Il **ripristino** riporta i servizi in funzione da fonti pulite, a partire dai backup verificati, in ordine di importanza per l'attività, con un monitoraggio rafforzato nelle settimane successive per accorgersi di un eventuale ritorno. Nel caso del ransomware, le autorità e le agenzie di sicurezza raccomandano di non pagare il riscatto, che non garantisce il recupero dei dati né la loro cancellazione da parte dei criminali, e finanzia altri attacchi; prima di qualsiasi decisione conviene verificare se esiste uno strumento di decifratura gratuito nel progetto No More Ransom.

### Dopo l'incidente

L'ultima fase è spesso trascurata, ed è quella che rende l'organizzazione più forte. Entro qualche settimana si tiene una **revisione** con tutti i coinvolti, con un approccio senza colpe (*blameless*): l'obiettivo è capire perché i controlli non hanno funzionato e come migliorarli, non trovare un responsabile, perché la ricerca di colpevoli spinge le persone a nascondere gli errori. Ne derivano azioni concrete, ciascuna con un responsabile e una scadenza: una nuova regola di rilevamento per la tecnica che non era stata vista, una fonte di dati da aggiungere, un playbook da correggere, un controllo preventivo da introdurre.

Le **metriche** misurano nel tempo l'efficacia del SOC: il tempo medio di rilevamento (**MTTD**, *mean time to detect*) dal primo segno dell'attacco al primo allarme, il tempo di contenimento (**MTTC**) e quello di risoluzione (**MTTR**). Il laboratorio mostra un limite delle medie: un solo incidente scoperto dopo sei settimane fa salire il tempo medio di rilevamento da un'ora e mezza a oltre otto giorni. Per questo conviene osservare anche la mediana e la distribuzione, e soprattutto esaminare uno per uno i casi peggiori. Altre misure utili sono la percentuale di incidenti scoperti internamente, la quota di falsi positivi per regola e la copertura ATT&CK delle tecniche più rilevanti.

## Gli obblighi di notifica

Un incidente significativo non riguarda solo l'organizzazione colpita: la normativa europea e italiana impone di notificarlo alle autorità entro tempi brevi, e talvolta alle persone coinvolte. I principali obblighi sono riassunti nella tabella; il capitolo 38 li inquadra nel contesto della governance della sicurezza.

| Norma | Chi | Che cosa | Tempi |
|---|---|---|---|
| NIS2 (d.lgs. 138/2024) | soggetti essenziali e importanti | incidenti significativi, al CSIRT Italia | preallarme entro 24 ore, notifica entro 72 ore, relazione finale entro un mese |
| GDPR, art. 33 e 34 | titolari di dati personali | violazioni dei dati personali, al Garante; agli interessati se il rischio è elevato | entro 72 ore dalla scoperta; senza ingiustificato ritardo agli interessati |
| DORA | entità finanziarie | incidenti informatici gravi, all'autorità di vigilanza | notifica iniziale entro 4 ore dalla classificazione come grave e non oltre 24 ore dalla scoperta; intermedia entro 72 ore; finale entro un mese |
| Cyber Resilience Act | produttori di prodotti digitali | vulnerabilità sfruttate e incidenti gravi sui prodotti, all'ENISA e al CSIRT | preallarme entro 24 ore, notifica entro 72 ore |

Gli obblighi si sommano: un ospedale colpito da ransomware con furto di dati sanitari deve notificare sia il CSIRT Italia, come soggetto NIS2, sia il Garante per la protezione dei dati personali. La preparazione deve quindi prevedere chi decide se un incidente è da notificare, chi scrive le notifiche e chi le firma, con modelli già pronti. Le notifiche non sono solo un adempimento: il CSIRT Italia può fornire supporto tecnico e, raccogliendo le segnalazioni di molte organizzazioni, avvisare le altre di una campagna in corso.

## Le persone del SOC

Il lavoro in un SOC è impegnativo: turni notturni, grandi volumi di allarmi in gran parte ripetitivi, la pressione delle emergenze. L'affaticamento e il ricambio del personale sono problemi riconosciuti in tutto il settore, e un SOC che li ignora perde proprio le persone più esperte. Le contromisure sono organizzative prima che tecniche: regole curate che producano pochi allarmi ma significativi, automazione delle attività ripetitive, rotazione tra triage, caccia e ingegneria del rilevamento, formazione continua e tempo dedicato ai progetti di miglioramento. Negli ultimi anni gli strumenti di intelligenza artificiale (capitolo 24) sono entrati nel SOC per riassumere gli allarmi, scrivere interrogazioni e proporre i primi passi dell'analisi; sono assistenti utili, ma le loro conclusioni vanno verificate, e le decisioni che incidono sull'attività restano alle persone.

Per chi vuole entrare nella professione, il SOC è spesso la porta d'ingresso più accessibile alla cybersecurity: l'analista di primo livello impara in pochi mesi come funzionano davvero reti, sistemi e attacchi. Le competenze richieste sono quelle di questo libro, dai sistemi operativi alle reti, dagli script alle basi di dati, più la capacità di comunicare in modo chiaro, per iscritto e a voce, anche sotto pressione.

!!! esperienza "Dall'esperienza"
    In banca la cosa che mi ha colpito di più non è stata la tecnica ma la squadra: un gruppo che si costruiva giorno per giorno e in cui ci si fidava l'uno dell'altro. In un SOC è indispensabile, perché un incidente non lo risolve mai una persona da sola. Con molti di quei colleghi sono ancora in contatto.

## !Riepilogo

- La prevenzione prima o poi fallisce: il tempo di permanenza degli attaccanti, sceso da oltre un anno a circa due settimane, misura quanto conta saperli rilevare.
- Il SOC sorveglia in modo continuo, su più livelli (triage, analisi, risposta e caccia), con ingegneri del rilevamento e analisti di threat intelligence; chi non può sostenerne i costi usa servizi MSSP o MDR.
- Le fonti essenziali sono EDR, rete, identità, cloud e applicazioni, con orologi sincronizzati, invio immediato a un sistema separato e conservazione adeguata; SIEM, XDR e SOAR raccolgono, correlano e automatizzano.
- La piramide del dolore mostra che i comportamenti (TTP) sono molto più difficili da cambiare degli indicatori come hash, IP e domini.
- MITRE ATT&CK descrive tattiche, tecniche e procedure degli attaccanti reali ed è il linguaggio comune per incidenti, threat intelligence, emulazione e copertura del rilevamento.
- Le regole si gestiscono come codice (Sigma, YARA, Suricata) e si mettono a punto contro i falsi positivi con soglie, correlazione e contesto; la caccia alle minacce parte da un'ipotesi e cerca le anomalie.
- La risposta agli incidenti segue il ciclo preparazione, rilevamento e analisi, contenimento, eradicazione e ripristino, lezioni apprese, oggi inserito nelle funzioni del NIST CSF 2.0 (SP 800-61 rev. 3).
- NIS2, GDPR, DORA e Cyber Resilience Act impongono notifiche in tempi brevi, spesso cumulative, da preparare in anticipo.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Che cosa misura il tempo di permanenza, e perché il ransomware ha contribuito a ridurlo? Che cosa significa che nel 2025 poco più della metà delle intrusioni è stata scoperta internamente?</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Descrivi i compiti dei tre livelli di un SOC e dei ruoli di ingegnere del rilevamento e di analista di threat intelligence.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Un'azienda di 80 dipendenti vuole un servizio di sorveglianza continua. Confronta un SOC interno, un servizio MDR e un modello ibrido, e indica quale decisione deve restare comunque interna.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Perché gli orologi dei sistemi devono essere sincronizzati e i registri inviati subito a un sistema separato? Quale evento di Windows indica un tentativo di cancellare le tracce?</p>
<p class="esercizio"><span class="liv">◆</span> <b>5.</b> Spiega la differenza tra SIEM, XDR e SOAR, con un esempio di ciò che fa ciascuno.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Ordina secondo la piramide del dolore questi elementi e spiega quale rilevamento costa di più all'attaccante aggirare: l'indirizzo IP di un server di comando; l'uso di <code>vssadmin</code> per cancellare le copie shadow; l'hash di un eseguibile; il dominio di una pagina di phishing.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Che cosa sono tattiche, tecniche, sotto-tecniche e procedure in ATT&CK? Classifica con la matrice i sei allarmi del primo laboratorio.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Una mappa della copertura ATT&CK mostra il 70% delle tecniche "coperte". Perché questo dato può essere fuorviante, e come lo renderesti più significativo?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Una regola che segnala ogni esecuzione di PowerShell produce 3.000 allarmi al giorno. Proponi almeno tre modi per renderla utile senza perdere gli attacchi veri.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Formula un'ipotesi di caccia alle minacce per un'organizzazione con molti server Linux esposti, e descrivi i dati da esaminare e le anomalie da cercare.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Che cosa deve contenere la preparazione alla risposta agli incidenti? Perché servono un canale di comunicazione alternativo e una copia dei backup non modificabile?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>12.</b> Il SOC scopre alle 23 che un attaccante controlla da tre giorni un server e un account amministrativo, e non sa ancora se ha raggiunto altri sistemi. Discuti i pro e i contro di un contenimento immediato, e proponi un piano per le ore successive.</p>
<p class="esercizio"><span class="liv">◆</span> <b>13.</b> Perché la revisione dopo un incidente deve essere senza colpe? Quali risultati concreti deve produrre?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>14.</b> Un'azienda sanitaria soggetta a NIS2 subisce un attacco ransomware con sottrazione di dati dei pazienti. Quali notifiche deve fare, a chi e con quali tempi?</p>

## !Laboratorio di programmazione

I laboratori richiedono Python 3 con il pacchetto `pyyaml`, SQLite 3, Bash con gli strumenti standard e Node.js. I dati sono sintetici: gli eventi della rete fittizia sono prodotti da un piccolo generatore con un seme fisso, così che i risultati siano riproducibili.

### Un motore di regole con ATT&CK

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Scrivi un motore che applichi a un registro di eventi di sicurezza alcune regole nello stile di Sigma, comprese regole a soglia e di correlazione, produca allarmi etichettati con le tecniche ATT&CK e mostri la copertura delle regole per tattica.</p>

Il generatore simula una giornata di lavoro di una piccola rete Windows: accessi, qualche password sbagliata, comandi normali. Dentro, alle dieci del mattino, c'è un'intrusione: decine di tentativi di password sull'account di un dipendente del server di posta, il successo, un PowerShell offuscato, un nuovo account, un servizio sospetto e la cancellazione delle copie shadow, il passo che di solito precede la cifratura del ransomware.

```python
"""genera.py - eventi di sicurezza sintetici di una piccola rete in un giorno di
lavoro, con un'intrusione: password indovinata, PowerShell offuscato, persistenza."""
import json
import random
from datetime import datetime, timedelta

random.seed(7)
inizio = datetime(2026, 3, 12, 8, 0)
eventi = []


def ev(minuti, **campi):
    t = inizio + timedelta(minutes=minuti, seconds=random.randint(0, 59))
    eventi.append({"ora": t.isoformat(), **campi})


utenti = ["a.rossi", "b.gallo", "c.costa", "d.fontana", "e.moretti"]
for m in range(0, 600, 4):                           # attività normale
    u = random.choice(utenti)
    pc = "PC-" + u[:1].upper() + "01"
    ev(m, id=4624, host=pc, utente=u, origine="10.1.2.30")
    if random.random() < 0.1:                        # qualche errore di battitura
        ev(m, id=4625, host=pc, utente=u, origine="10.1.2.30")
    if random.random() < 0.3:
        ev(m, id=4688, host=pc, utente=u,
           processo="C:\\Windows\\System32\\cmd.exe", riga="cmd /c dir")
# l'intrusione: tentativi di password sul server di posta, poi il successo
for k in range(40):
    ev(130 + k // 4, id=4625, host="SRV-MAIL", utente="f.leone",
       origine="185.220.1.9")
ev(141, id=4624, host="SRV-MAIL", utente="f.leone", origine="185.220.1.9")
ev(143, id=4688, host="SRV-MAIL", utente="f.leone",
   processo="C:\\Windows\\System32\\WindowsPowerShell\\v1.0\\powershell.exe",
   riga="powershell -nop -w hidden -enc SQBFAFgAIAAoAE4AZQB3AC0ATwBi...")
ev(147, id=4720, host="SRV-MAIL", utente="f.leone", nuovo_utente="supporto_it")
ev(149, id=7045, host="SRV-MAIL", utente="f.leone", servizio="WinUpdSvc",
   percorso="C:\\Users\\Public\\winupd.exe")
ev(155, id=4688, host="SRV-MAIL", utente="f.leone",
   processo="C:\\Windows\\System32\\vssadmin.exe",
   riga="vssadmin delete shadows /all")
eventi.sort(key=lambda e: e["ora"])
with open("eventi.jsonl", "w") as f:
    for e in eventi:
        f.write(json.dumps(e, ensure_ascii=False) + "\n")
print(len(eventi), "eventi scritti")
```

Le regole sono scritte in YAML come quelle di Sigma, in forma semplificata: un filtro sui campi, con i modificatori `contiene` e `contiene_uno`, e per due di esse una logica a soglia e di correlazione.

```yaml
# regole di rilevamento nello stile di Sigma, con la tecnica ATT&CK corrispondente
- titolo: Molti accessi falliti dalla stessa origine
  tecnica: T1110 Brute Force
  tattica: Credential Access
  filtro: {id: 4625}
  conta_per: [origine, host]
  soglia: 10
  finestra_minuti: 15
- titolo: Accesso riuscito dopo una serie di fallimenti
  tecnica: T1078 Valid Accounts
  tattica: Initial Access
  filtro: {id: 4624}
  dopo: {id: 4625, minimo: 10, campi: [origine, utente]}
- titolo: PowerShell con comando codificato o finestra nascosta
  tecnica: T1059.001 PowerShell
  tattica: Execution
  filtro: {id: 4688, processo|contiene: powershell.exe}
  riga|contiene_uno: [" -enc", " -e ", "-w hidden", "FromBase64String"]
- titolo: Creazione di un account locale
  tecnica: T1136.001 Local Account
  tattica: Persistence
  filtro: {id: 4720}
- titolo: Nuovo servizio con eseguibile in una cartella scrivibile
  tecnica: T1543.003 Windows Service
  tattica: Persistence
  filtro: {id: 7045}
  percorso|contiene_uno: ["\\Users\\", "\\Temp\\", "\\ProgramData\\"]
- titolo: Cancellazione delle copie shadow
  tecnica: T1490 Inhibit System Recovery
  tattica: Impact
  filtro: {id: 4688}
  riga|contiene_uno: ["delete shadows", "shadowcopy delete"]
```

```python
"""rileva.py - un piccolo motore di regole: legge eventi e regole, produce allarmi
etichettati con ATT&CK e una tabella della copertura per tattica."""
import json
from collections import defaultdict, deque
from datetime import datetime, timedelta
import yaml

TATTICHE = ["Reconnaissance", "Resource Development", "Initial Access", "Execution",
            "Persistence", "Privilege Escalation", "Stealth", "Defense Impairment",
            "Credential Access", "Discovery", "Lateral Movement", "Collection",
            "Command and Control", "Exfiltration", "Impact"]     # ATT&CK v19, 2026


def confronta(evento, chiave, atteso):
    campo, _, operatore = chiave.partition("|")
    valore = str(evento.get(campo, ""))
    if operatore == "contiene":
        return atteso.lower() in valore.lower()
    if operatore == "contiene_uno":
        return any(a.lower() in valore.lower() for a in atteso)
    return evento.get(campo) == atteso


def corrisponde(evento, regola):
    condizioni = dict(regola["filtro"])
    condizioni |= {k: v for k, v in regola.items() if "|" in k}
    return all(confronta(evento, k, v) for k, v in condizioni.items())


def esegui(regole, eventi):
    allarmi = []
    for r in regole:
        finestre = defaultdict(deque)            # per le regole a soglia
        fallimenti = defaultdict(int)             # per la regola "dopo"
        for e in eventi:
            ora = datetime.fromisoformat(e["ora"])
            if "dopo" in r and e["id"] == r["dopo"]["id"]:
                fallimenti[tuple(e.get(c) for c in r["dopo"]["campi"])] += 1
            if not corrisponde(e, r):
                continue
            if "soglia" in r:
                chiave = tuple(e.get(c) for c in r["conta_per"])
                f = finestre[chiave]
                f.append(ora)
                while f[0] < ora - timedelta(minutes=r["finestra_minuti"]):
                    f.popleft()
                if len(f) == r["soglia"]:            # un solo allarme per serie
                    nota = f"{len(f)} in {r['finestra_minuti']} min"
                    allarmi.append((ora, r, e, nota))
            elif "dopo" in r:
                n = fallimenti[tuple(e.get(c) for c in r["dopo"]["campi"])]
                if n >= r["dopo"]["minimo"]:
                    allarmi.append((ora, r, e, f"dopo {n} fallimenti"))
            else:
                allarmi.append((ora, r, e, ""))
    return sorted(allarmi, key=lambda a: a[0])


if __name__ == "__main__":
    eventi = [json.loads(r) for r in open("eventi.jsonl")]
    regole = yaml.safe_load(open("regole.yml"))
    allarmi = esegui(regole, eventi)
    print(f"{len(eventi)} eventi, {len(regole)} regole, {len(allarmi)} allarmi\n")
    for ora, r, e, nota in allarmi:
        print(f"{ora:%H:%M:%S} {e['host']:9} {r['tecnica']:30} {nota}".rstrip())
    print("\ncopertura delle regole per tattica ATT&CK")
    per_tattica = defaultdict(list)
    for r in regole:
        per_tattica[r["tattica"]].append(r["tecnica"].split()[0])
    for t in TATTICHE:
        tecniche = per_tattica.get(t, [])
        barra = "#" * len(tecniche) if tecniche else "-"
        print(f"  {t:21} {barra:3} {' '.join(tecniche)}".rstrip())
```

```text
261 eventi, 6 regole, 6 allarmi

10:12:28 SRV-MAIL  T1110 Brute Force              10 in 15 min
10:21:25 SRV-MAIL  T1078 Valid Accounts           dopo 40 fallimenti
10:23:24 SRV-MAIL  T1059.001 PowerShell
10:27:55 SRV-MAIL  T1136.001 Local Account
10:29:37 SRV-MAIL  T1543.003 Windows Service
10:35:04 SRV-MAIL  T1490 Inhibit System Recovery

copertura delle regole per tattica ATT&CK
  Reconnaissance        -
  Resource Development  -
  Initial Access        #   T1078
  Execution             #   T1059.001
  Persistence           ##  T1136.001 T1543.003
  Privilege Escalation  -
  Stealth               -
  Defense Impairment    -
  Credential Access     #   T1110
  Discovery             -
  Lateral Movement      -
  Collection            -
  Command and Control   -
  Exfiltration          -
  Impact                #   T1490
```

Su 261 eventi le sei regole producono sei allarmi, tutti veri, che raccontano l'intrusione nell'ordine in cui è avvenuta. Le password sbagliate dei dipendenti, isolate, non superano la soglia, ed è proprio la soglia a evitare i falsi positivi; la correlazione della seconda regola trasforma un accesso riuscito, evento di per sé normalissimo, in un segnale forte. La tabella della copertura mostra il risultato più istruttivo: le regole coprono sei tattiche su quindici, e nulla sorveglia per esempio il movimento laterale, il comando e controllo e l'esfiltrazione. Se l'attaccante si fosse limitato a copiare dati senza cancellare le copie shadow, l'ultimo allarme non ci sarebbe stato. Estensioni: aggiungere le regole per l'evento 1102 e per gli accessi in orari insoliti; convertire una regola nel formato Sigma completo e tradurla con lo strumento `sigma-cli` per un SIEM; misurare precisione e richiamo delle regole su un registro con più intrusioni.

### Ricostruire la linea temporale e misurare il SOC

<p class="esercizio"><span class="lang">SQL</span><span class="liv">◆◆</span> Con SQLite, unisci in una linea temporale gli eventi di fonti diverse relativi a un incidente, calcola per ogni incidente i tempi di rilevamento, contenimento e risoluzione, e le medie del periodo.</p>

Le funzioni sulle date di SQLite (`julianday`) e le funzioni finestra (capitolo 19) permettono di calcolare il tempo trascorso dal primo evento; una piccola tabella di unità di misura rende leggibili durate che vanno dai minuti alle settimane.

```sql
-- incidenti.sql - linea temporale di un incidente e metriche del SOC
-- uso: sqlite3 < incidenti.sql
.mode column
.headers on

CREATE TABLE incidente (id TEXT PRIMARY KEY, titolo TEXT, gravita TEXT,
  inizio TEXT,          -- primo segno dell'attacco (ricostruito dopo)
  rilevato TEXT,        -- primo allarme o segnalazione
  contenuto TEXT,       -- attaccante isolato
  chiuso TEXT);         -- sistemi ripristinati, rapporto scritto
INSERT INTO incidente VALUES
 ('INC-01','Phishing con furto di credenziali','alta',
  '2026-02-03 09:12','2026-02-03 09:40','2026-02-03 10:05','2026-02-04 17:00'),
 ('INC-02','Malware su portatile','media',
  '2026-02-10 14:00','2026-02-10 14:02','2026-02-10 14:20','2026-02-11 12:00'),
 ('INC-03','Accesso al server di posta','critica',
  '2026-03-12 10:10','2026-03-12 10:12','2026-03-12 11:05','2026-03-16 18:00'),
 ('INC-04','Scansione dall''esterno','bassa',
  '2026-03-20 02:00','2026-03-20 07:30','2026-03-20 08:00','2026-03-20 09:00'),
 ('INC-05','Account di servizio abusato','alta',
  '2026-01-08 11:00','2026-02-21 16:45','2026-02-21 18:30','2026-02-25 10:00');

-- eventi provenienti da fonti diverse, già normalizzati nello stesso formato
CREATE TABLE evento (ora TEXT, fonte TEXT, host TEXT, descrizione TEXT);
INSERT INTO evento VALUES
 ('2026-03-12 10:10:03','vpn','GW-01','primo tentativo di accesso da 185.220.1.9'),
 ('2026-03-12 10:12:28','siem','SRV-MAIL','allarme T1110: 10 fallimenti in 15 min'),
 ('2026-03-12 10:21:25','windows','SRV-MAIL','accesso riuscito di f.leone'),
 ('2026-03-12 10:23:24','edr','SRV-MAIL','powershell -enc avviato'),
 ('2026-03-12 10:24:10','firewall','FW-01','connessione uscente verso 45.9.20.7:443'),
 ('2026-03-12 10:27:55','windows','SRV-MAIL','creato account supporto_it'),
 ('2026-03-12 10:29:37','windows','SRV-MAIL','installato servizio WinUpdSvc'),
 ('2026-03-12 10:35:04','edr','SRV-MAIL','vssadmin delete shadows: bloccato'),
 ('2026-03-12 10:41:00','soc','-','analista apre INC-03, gravità critica'),
 ('2026-03-12 11:05:00','soc','SRV-MAIL','server isolato dalla rete tramite EDR'),
 ('2026-03-12 11:20:00','soc','-','password reimpostata, sessioni revocate');

.print '--- linea temporale di INC-03'
SELECT substr(ora, 12) AS ora,
       printf('+%d min', (julianday(ora) - julianday(min(ora) OVER ())) * 1440)
         AS trascorso,
       fonte, host, descrizione
FROM evento ORDER BY ora;

.print ''
.print '--- tempi di ogni incidente'
-- le durate in minuti, poi un formato leggibile: minuti, ore o giorni
CREATE VIEW durata AS
SELECT id, gravita, inizio,
       (julianday(rilevato)  - julianday(inizio))   * 1440 AS rilevamento,
       (julianday(contenuto) - julianday(rilevato)) * 1440 AS contenimento,
       (julianday(chiuso)    - julianday(rilevato)) * 1440 AS risoluzione
FROM incidente;
CREATE TABLE unita (da REAL, a REAL, divisore REAL, nome TEXT);
INSERT INTO unita VALUES (0, 60, 1, 'min'), (60, 2880, 60, 'ore'),
                         (2880, 1e9, 1440, 'giorni');
SELECT d.id, d.gravita,
  (SELECT printf('%.1f %s', d.rilevamento / divisore, nome) FROM unita
     WHERE d.rilevamento >= da AND d.rilevamento < a) AS rilevamento,
  (SELECT printf('%.1f %s', d.contenimento / divisore, nome) FROM unita
     WHERE d.contenimento >= da AND d.contenimento < a) AS contenimento,
  (SELECT printf('%.1f %s', d.risoluzione / divisore, nome) FROM unita
     WHERE d.risoluzione >= da AND d.risoluzione < a) AS risoluzione
FROM durata AS d ORDER BY d.inizio;

.print ''
.print '--- medie del periodo, in ore'
SELECT round(avg(rilevamento) / 60, 1)  AS MTTD,
       round(avg(contenimento) / 60, 1) AS MTTC,
       round(avg(risoluzione) / 60, 1)  AS MTTR,
       round((SELECT avg(rilevamento) FROM durata WHERE id <> 'INC-05') / 60, 1)
         AS MTTD_senza_INC05
FROM durata;
```

```text
--- linea temporale di INC-03
ora       trascorso  fonte     host      descrizione
--------  ---------  --------  --------  -----------------------------------------
10:10:03  +0 min     vpn       GW-01     primo tentativo di accesso da 185.220.1.9
10:12:28  +2 min     siem      SRV-MAIL  allarme T1110: 10 fallimenti in 15 min
10:21:25  +11 min    windows   SRV-MAIL  accesso riuscito di f.leone
10:23:24  +13 min    edr       SRV-MAIL  powershell -enc avviato
10:24:10  +14 min    firewall  FW-01     connessione uscente verso 45.9.20.7:443
10:27:55  +17 min    windows   SRV-MAIL  creato account supporto_it
10:29:37  +19 min    windows   SRV-MAIL  installato servizio WinUpdSvc
10:35:04  +25 min    edr       SRV-MAIL  vssadmin delete shadows: bloccato
10:41:00  +30 min    soc       -         analista apre INC-03, gravità critica
11:05:00  +54 min    soc       SRV-MAIL  server isolato dalla rete tramite EDR
11:20:00  +69 min    soc       -         password reimpostata, sessioni revocate

--- tempi di ogni incidente
id      gravita  rilevamento  contenimento  risoluzione
------  -------  -----------  ------------  -----------
INC-05  alta     44.2 giorni  1.8 ore       3.7 giorni
INC-01  alta     28.0 min     25.0 min      31.3 ore
INC-02  media    2.0 min      18.0 min      22.0 ore
INC-03  critica  2.0 min      53.0 min      4.3 giorni
INC-04  bassa    5.5 ore      30.0 min      1.5 ore

--- medie del periodo, in ore
MTTD   MTTC  MTTR  MTTD_senza_INC05
-----  ----  ----  ----------------
213.6  0.8   49.6  1.5
```

La linea temporale mostra in un colpo d'occhio la storia dell'incidente INC-03: il primo allarme è arrivato due minuti dopo il primo tentativo, ma l'analista ha aperto il caso solo mezz'ora più tardi, e nel frattempo l'attaccante era entrato e si era assicurato la persistenza; senza il blocco dell'EDR sull'ultima azione, il ransomware avrebbe trovato le copie shadow già cancellate. Il tempo tra allarme e presa in carico è spesso il margine più facile da ridurre, con priorità migliori e con l'automazione. Le medie del periodo illustrano un problema delle metriche: l'incidente INC-05, un account di servizio abusato per sei settimane prima che qualcuno se ne accorgesse, porta il tempo medio di rilevamento a 213 ore, mentre senza di esso sarebbe di un'ora e mezza. Nessuno dei due numeri, da solo, descrive bene il SOC; il caso anomalo, invece, è proprio quello da cui imparare di più. Estensioni: aggiungere la mediana, calcolata con le funzioni finestra; raggruppare le metriche per gravità; inserire gli eventi della linea temporale del primo laboratorio leggendo il file JSON con le funzioni JSON di SQLite.

### A caccia nei registri SSH

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆</span> Con <code>grep</code>, <code>sort</code>, <code>uniq</code> e <code>awk</code>, rispondi alle prime domande di un analista su un registro di accessi SSH: quanti tentativi falliti, da dove, con quali nomi utente, e soprattutto se qualcuno è riuscito a entrare dopo aver fallito.</p>

Il registro `auth.log` di un server SSH esposto a Internet è prodotto da un piccolo generatore, disponibile con i materiali del capitolo: in un giorno contiene circa 1.400 righe, quasi tutte tentativi automatici di password da parte di tre indirizzi, gli accessi con chiave di un account di distribuzione e, nascosto tra le righe, un caso diverso dagli altri.

```bash
#!/usr/bin/env bash
# caccia_ssh.sh - prime domande di un analista su un registro SSH
set -euo pipefail
log=${1:-auth.log}

echo "== tentativi falliti e accessi riusciti"
grep -c "Failed password" "$log" | sed 's/^/   falliti:  /'
grep -c "Accepted" "$log"        | sed 's/^/   riusciti: /'

echo "== origini con più fallimenti"
grep "Failed password" "$log" | grep -oE "from [0-9.]+" | cut -d' ' -f2 \
  | sort | uniq -c | sort -rn | head -5 | awk '{printf "   %-15s %5d\n", $2, $1}'

echo "== nomi utente più provati (inesistenti)"
grep -oE "invalid user [^ ]+" "$log" | cut -d' ' -f3 | sort | uniq -c \
  | sort -rn | head -5 | awk '{printf "   %-10s %5d\n", $2, $1}'

echo "== accessi riusciti da origini che avevano fallito (da verificare!)"
awk '{ for (i = 1; i <= NF; i++) if ($i == "from") ip = $(i + 1) }
     /Failed password/ { falliti[ip]++ }
     /Accepted/ && (ip in falliti) {
       printf "   %s %s %s: %s da %s dopo %d fallimenti\n",
              $1, $2, $3, $(NF - 5), ip, falliti[ip] }' "$log"
```

```text
== tentativi falliti e accessi riusciti
   falliti:  1395
   riusciti: 12
== origini con più fallimenti
   203.0.113.45      900
   198.51.100.7      350
   192.0.2.200       120
   192.0.2.77         25
== nomi utente più provati (inesistenti)
   oracle       188
   admin        186
   postgres     179
   user         177
   git          167
== accessi riusciti da origini che avevano fallito (da verificare!)
   Mar 14 14:03:20: mario da 192.0.2.77 dopo 25 fallimenti
```

Le prime sezioni descrivono il rumore di fondo di ogni server esposto: migliaia di tentativi automatici su nomi utente generici come `admin`, `oracle` e `postgres`, che falliscono perché quegli utenti non esistono. Non meritano un allarme ciascuno, ma suggeriscono due difese: disattivare l'accesso con password a favore delle chiavi, come fa già l'account `deploy`, e limitare l'esposizione del servizio. L'ultima sezione è il risultato della caccia: un indirizzo che non compare tra i più attivi ha provato 25 volte la password di un utente **reale**, `mario`, e alla fine è entrato. È esattamente la combinazione che merita l'attenzione di un analista: verificare con l'utente, controllare che cosa ha fatto la sessione, e se necessario reimpostare la password e chiudere le sessioni. Lo script di `awk`, che ricorda per ogni indirizzo i fallimenti precedenti, è una versione minima della correlazione dei SIEM. Estensioni: aggiungere la distribuzione oraria dei tentativi; ripetere l'analisi sul journal di systemd con `journalctl -u ssh`; confrontare il risultato con quanto blocca uno strumento come fail2ban.

### Dagli allarmi ai casi

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆◆</span> Scrivi un programma di triage che raggruppi gli allarmi in casi, unendo quelli sullo stesso host a meno di un'ora l'uno dall'altro, e li ordini con un punteggio che tenga conto della gravità, del numero di tattiche ATT&CK diverse e del valore dell'asset.</p>

```javascript
// triage.mjs - raggruppa gli allarmi in casi e li ordina per priorità
// uso: node triage.mjs allarmi.json
import { readFileSync } from "node:fs";

const allarmi = JSON.parse(readFileSync(process.argv[2], "utf8"));
const PESO = { bassa: 1, media: 3, alta: 7, critica: 10 };
const CRITICITA = { "SRV-MAIL": 3, "SRV-ERP": 3, "DC-01": 4 };   // valore degli asset
const FINESTRA = 60 * 60 * 1000;                                // un'ora

// 1. correlazione: allarmi sullo stesso host a meno di un'ora l'uno dall'altro
const casi = [];
for (const a of allarmi.sort((x, y) => x.ora.localeCompare(y.ora))) {
  const t = Date.parse(a.ora);
  const caso = casi.find((c) => c.host === a.host && t - c.ultimo <= FINESTRA);
  if (caso) { caso.allarmi.push(a); caso.ultimo = t; }
  else casi.push({ host: a.host, allarmi: [a], ultimo: t });
}

// 2. punteggio: gravità, numero di tattiche diverse, valore dell'asset
for (const c of casi) {
  const tattiche = new Set(c.allarmi.map((a) => a.tattica));
  const gravita = Math.max(...c.allarmi.map((a) => PESO[a.gravita]));
  c.tattiche = [...tattiche];
  c.punteggio = gravita * tattiche.size * (CRITICITA[c.host] ?? 1);
}
casi.sort((a, b) => b.punteggio - a.punteggio);

console.log(`${allarmi.length} allarmi -> ${casi.length} casi da esaminare\n`);
console.log("punti  host       allarmi  tattiche");
for (const c of casi.slice(0, 6)) {
  let elenco = c.tattiche.join(", ");
  if (elenco.length > 50) {                       // va a capo dopo la terza tattica
    elenco = c.tattiche.slice(0, 3).join(", ") + ",\n" + " ".repeat(27) +
             c.tattiche.slice(3).join(", ");
  }
  console.log(`${String(c.punteggio).padStart(5)}  ${c.host.padEnd(10)} ` +
    `${String(c.allarmi.length).padStart(7)}  ${elenco}`);
}
console.log(`  ... e altri ${casi.length - 6} casi con punteggio 1`);
```

```text
32 allarmi -> 15 casi da esaminare

punti  host       allarmi  tattiche
  150  SRV-MAIL         6  Credential Access, Initial Access, Execution,
                           Persistence, Impact
   12  DC-01            1  Credential Access
    6  PC-C01           2  Command and Control, Execution
    1  PC-B01           1  Execution
    1  PC-D01           2  Execution
    1  SRV-WEB          9  Reconnaissance
  ... e altri 9 casi con punteggio 1
```

Trentadue allarmi diventano quindici casi, e il primo, con un punteggio dieci volte superiore al secondo, è l'intrusione del server di posta: sei allarmi, cinque tattiche diverse, su un asset critico. La logica è quella dei SIEM moderni, che raggruppano gli allarmi in incidenti e li ordinano per rischio: un singolo allarme di gravità media dice poco, mentre una sequenza che attraversa le tattiche della matrice, dall'accesso iniziale all'impatto, è quasi sempre un attacco. Il secondo e il terzo caso meritano comunque un'occhiata: una raffica di richieste Kerberos sul controller di dominio può indicare un tentativo di ottenere hash da decifrare fuori linea (capitolo 35), e la connessione a un dominio appena registrato da un computer che ha anche aperto una macro è una combinazione classica. In fondo alla coda restano le macro isolate e le nove scansioni dall'esterno, che il raggruppamento ha ridotto a un solo caso. Estensioni: aumentare il punteggio quando le tattiche si susseguono nell'ordine della matrice; correlare gli allarmi anche per utente oltre che per host; aggiungere una regola di soppressione per gli allarmi già esaminati e chiusi come falsi positivi.

## !Progetto del capitolo

!!! progetto "Progetto: un piccolo SOC in laboratorio"
    **Obiettivo.** Costruire un ambiente di monitoraggio con strumenti open source, emulare alcune tecniche ATT&CK e gestire l'incidente risultante come farebbe un SOC.

    **Requisiti.**

    1. Un SIEM open source (per esempio Wazuh o Elastic Security) che riceva i registri di almeno una macchina Windows con Sysmon e una Linux con auditd, in una rete di laboratorio isolata.
    2. Almeno cinque regole di rilevamento scritte dal gruppo, in formato Sigma, ciascuna con la tecnica ATT&CK, i test e la documentazione dei falsi positivi attesi.
    3. L'emulazione delle tecniche con test sicuri, come quelli di Atomic Red Team, e una mappa della copertura prima e dopo la scrittura delle regole.
    4. Un playbook per uno scenario a scelta (account compromesso, ransomware, phishing) e la sua esecuzione su un incidente simulato preparato da un altro gruppo.
    5. Il diario dell'incidente, la linea temporale, le metriche e una bozza delle notifiche richieste da NIS2 e GDPR.
    6. Una revisione finale senza colpe, con le azioni di miglioramento.

    **Consegna.** Le regole e i test in un repository, il playbook, il diario dell'incidente e una relazione.

    **Valutazione suggerita.** Ambiente e fonti (20%), regole e copertura (30%), gestione dell'incidente (30%), relazione e revisione (20%).

## !Soluzioni degli esercizi di teoria

1. Misura il tempo tra l'ingresso dell'attaccante e la sua scoperta. Il ransomware si rivela da solo, con la richiesta di riscatto, di solito pochi giorni dopo l'ingresso, e abbassa la mediana. Il dato sulla scoperta interna significa che quasi metà delle organizzazioni ha saputo dell'intrusione da terzi, come fornitori, forze dell'ordine o l'attaccante stesso, e in quei casi la scoperta è arrivata molto più tardi.
2. Il primo livello esamina gli allarmi, scarta i falsi positivi e apre i casi; il secondo li approfondisce, ne determina l'estensione e avvia il contenimento; il terzo gestisce gli incidenti complessi e conduce la caccia alle minacce. L'ingegnere del rilevamento scrive, prova e mantiene le regole; l'analista di threat intelligence studia gli avversari e indica quali tecniche e indicatori considerare.
3. Un SOC interno continuo richiede una decina di persone ed è fuori portata. Un servizio MDR offre sorveglianza continua con strumenti ed esperienza, ma conosce poco l'azienda. Il modello ibrido affianca al fornitore un referente interno che conosce sistemi e attività. In ogni caso resta interna la decisione sulle azioni che incidono sull'attività, come isolare un server di produzione, e la responsabilità delle notifiche.
4. Senza orologi sincronizzati non si può ricostruire l'ordine degli eventi tra sistemi diversi; i registri locali possono essere cancellati o modificati da chi controlla il sistema, mentre quelli già inviati altrove restano. L'evento 1102 indica la cancellazione del registro di sicurezza.
5. Il SIEM raccoglie e correla eventi di tutte le fonti (per esempio unisce i fallimenti di accesso di più server); l'XDR estende il rilevamento e la risposta dell'EDR ad altre fonti dello stesso produttore con correlazioni pronte (per esempio collega un'email di phishing al processo avviato sul computer); il SOAR esegue azioni automatiche (per esempio disattiva l'account e isola il computer).
6. Dal più facile da cambiare: hash dell'eseguibile, indirizzo IP, dominio di phishing, uso di `vssadmin` per cancellare le copie shadow. L'ultimo è un comportamento (una TTP): rilevarlo costringe l'attaccante a trovare un altro modo di impedire il ripristino, mentre gli altri si cambiano in pochi minuti.
7. La tattica è l'obiettivo (per esempio la persistenza), la tecnica il modo di raggiungerlo, la sotto-tecnica una variante specifica, la procedura il modo concreto in cui un gruppo la esegue. Allarmi del laboratorio: T1110 in Credential Access, T1078 in Initial Access, T1059.001 in Execution, T1136.001 e T1543.003 in Persistence, T1490 in Impact.
8. Perché "coperta" indica di solito che esiste almeno una regola, non che rilevi tutte le varianti, che le fonti necessarie siano raccolte su tutti i sistemi, né che la regola sia stata provata. Lo si rende significativo valutando la qualità della copertura con livelli diversi, verificandola con emulazioni reali, e concentrandosi sulle tecniche più usate dagli avversari del proprio settore.
9. Restringere la regola ai casi sospetti (parametri di codifica, finestra nascosta, download dalla rete); escludere con eccezioni documentate gli script legittimi firmati o noti; correlare con altri segnali (processo padre insolito, come Word che avvia PowerShell); arricchire con il contesto e alzare la priorità sui server e sugli account privilegiati; attivare la registrazione dei blocchi di script per vedere il contenuto decodificato.
10. Un esempio: "un attaccante ha ottenuto l'accesso a uno dei server con una chiave SSH rubata e ha installato un meccanismo di persistenza". Dati: accessi SSH riusciti, chiavi in `authorized_keys`, unità di systemd e attività di cron, processi in ascolto, connessioni in uscita. Anomalie: accessi da indirizzi mai visti per quell'utente, chiavi aggiunte di recente, servizi con eseguibili in `/tmp` o `/dev/shm`, connessioni regolari verso l'esterno.
11. Il piano con ruoli e responsabilità, i playbook, i contatti esterni, gli strumenti e gli accessi necessari al gruppo di risposta, i backup verificati, le esercitazioni. Il canale alternativo serve perché l'attaccante può leggere la posta e la chat aziendali; la copia non modificabile perché il ransomware cerca e distrugge le copie raggiungibili.
12. Un contenimento immediato limita i danni, ma se l'estensione non è nota l'attaccante può accorgersene e usare gli altri accessi, cancellare le tracce o avviare la cifratura. Un piano ragionevole: attivare il gruppo di risposta e il canale alternativo; nelle prime ore raccogliere le prove volatili e cercare in tutta l'organizzazione gli indicatori e le tecniche trovati; aumentare la sorveglianza sugli account privilegiati; poi contenere tutto insieme (server, account, credenziali, indirizzi). Se però si osservano segni di cifratura o di esfiltrazione massiva, si contiene subito.
13. Perché la ricerca di colpevoli spinge a nascondere errori e informazioni, mentre l'obiettivo è capire perché i controlli non hanno funzionato. Deve produrre azioni concrete con responsabile e scadenza: regole di rilevamento, fonti di dati, modifiche ai playbook, nuovi controlli.
14. Al CSIRT Italia, come soggetto NIS2: preallarme entro 24 ore, notifica entro 72 ore, relazione finale entro un mese. Al Garante per la protezione dei dati personali, entro 72 ore dalla scoperta, trattandosi di violazione di dati personali, per di più sanitari; e ai pazienti senza ingiustificato ritardo, dato il rischio elevato. È opportuna anche la denuncia alla Polizia Postale.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 18 ore: organizzazione del SOC e fonti (4 ore), SIEM, indicatori e ATT&CK (4 ore), ingegneria del rilevamento e caccia (4 ore), risposta agli incidenti e notifiche (4 ore), più il laboratorio e il progetto.
    - **Prerequisiti**: il capitolo usa i registri di Linux e Windows (capitolo 20), SQL (capitolo 19), le reti (capitolo 29) e le tecniche di attacco viste nei capitoli 30–32; conviene riprendere la fallacia del tasso di base prima della parte sui falsi positivi.
    - **Esplorare ATT&CK**: far navigare la matrice sul sito del MITRE e lo strumento ATT&CK Navigator, scegliendo un gruppo di attaccanti e colorando le sue tecniche, rende concreta la struttura in pochi minuti.
    - **Esercitazione a tavolino**: una simulazione di un'ora in cui la classe, divisa nei ruoli del piano (responsabile, tecnici, comunicazione, legale), affronta uno scenario di ransomware con "colpi di scena" annunciati dall'insegnante è una delle attività più coinvolgenti dell'intero corso.
    - **Dati realistici**: esistono raccolte pubbliche di registri di attacchi, come quelle del progetto Mordor (oggi Security Datasets) e i dataset di Splunk *Boss of the SOC*, adatte a esercitazioni di caccia.
    - **Errori comuni**: credere che più allarmi significhino più sicurezza; confondere un indicatore con una tecnica; contenere un incidente prima di conoscerne l'estensione, o al contrario aspettare troppo; dimenticare le notifiche, che hanno scadenze di ore.
    - **Verifica**: esercizi 1, 2, 4, 5, 7 e 14 per lo scritto; 3, 6 e 8–13 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- NIST, *SP 800-61 Rev. 3: Incident Response Recommendations and Considerations for Cybersecurity Risk Management*, aprile 2025.
- MITRE, *ATT&CK* (attack.mitre.org), con il Navigator, i profili dei gruppi e le strategie di rilevamento.
- C. Zimmerman, *Ten Strategies of a World-Class Cybersecurity Operations Center*, MITRE, 2ª edizione 2022 (*Eleven Strategies*), disponibile gratuitamente.
- D. Bianco, *The Pyramid of Pain*, l'articolo originale sul valore degli indicatori, e il progetto Sigma (sigmahq.io) con le sue regole pubbliche.
- Mandiant, *M-Trends 2026*, e i rapporti annuali di ENISA (*Threat Landscape*) e del Clusit sullo stato delle minacce.
- Agenzia per la cybersicurezza nazionale, documentazione su NIS2 e sulle modalità di notifica al CSIRT Italia (acn.gov.it).

