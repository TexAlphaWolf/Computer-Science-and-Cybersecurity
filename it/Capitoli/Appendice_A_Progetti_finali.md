<p class="lead">Ogni capitolo di questo libro si chiude con un progetto che ne esercita gli argomenti. I progetti di questa appendice sono più ampi: attraversano più parti del libro e chiedono di combinare programmazione, reti, dati e sicurezza, come succede nel lavoro reale. Sono pensati come progetti conclusivi di un anno scolastico o di un corso universitario, come prove per i percorsi di formazione professionale o come lavori da inserire in un portfolio. L'appendice spiega come organizzarli e valutarli, poi presenta otto progetti, ciascuno con gli obiettivi, i capitoli di riferimento, i requisiti, le tappe, i materiali da consegnare e una griglia di valutazione. Tutti possono essere ridimensionati: per una classe di scuola superiore basta un sottoinsieme dei requisiti, per un corso di laurea si possono aggiungere le estensioni.</p>

## Come organizzare un progetto finale

### Squadre, ruoli e tempi

I progetti finali funzionano meglio in squadre di tre o quattro persone, abbastanza piccole perché tutti contribuiscano e abbastanza grandi da dividere il lavoro. Conviene assegnare ruoli espliciti che ruotano a ogni tappa: un **coordinatore**, che tiene il piano e le scadenze; un **responsabile tecnico**, che decide l'architettura e controlla la qualità del codice; un **responsabile della sicurezza**, che mantiene il modello delle minacce e verifica le contromisure; un **responsabile della documentazione**, che cura il diario di progetto e la relazione. Tutti scrivono codice e tutti devono saper spiegare l'intero progetto.

La durata tipica è di otto-dieci settimane, con quattro tappe: **avvio** (analisi, requisiti, modello delle minacce, piano), **prima versione** funzionante del nucleo, **versione completa** con test e misure di sicurezza, **consegna** con la presentazione finale. A ogni tappa la squadra presenta lo stato del lavoro in dieci minuti e riceve un riscontro, come in una revisione di progetto reale.

| Tappa | Settimane | Si consegna |
|---|---|---|
| Avvio | 1–2 | requisiti, modello delle minacce, architettura, piano e ruoli |
| Prima versione | 3–5 | nucleo funzionante nel repository, primi test automatici |
| Versione completa | 6–8 | tutte le funzioni, pipeline di integrazione continua, verifiche di sicurezza |
| Consegna | 9–10 | relazione, documentazione, presentazione e dimostrazione |

### Regole comuni

Alcune regole valgono per tutti i progetti. Il lavoro si svolge in un **repository Git** con la storia delle modifiche di ciascuno, rami e richieste di revisione (capitolo 39). Ogni progetto ha un **modello delle minacce** iniziale e aggiornato (capitolo 26), test automatici e una pipeline che li esegue. Le attività di sicurezza offensiva si svolgono **solo** su sistemi del laboratorio o di proprietà della squadra, con l'autorizzazione scritta del docente e nel rispetto delle regole del capitolo 43. I dati personali reali non si usano: si generano dati fittizi. L'uso di assistenti basati sull'intelligenza artificiale è ammesso se dichiarato, e ogni componente della squadra risponde del codice consegnato e deve saperlo spiegare.

### Valutare

La valutazione combina il prodotto, il processo e la presentazione, con una griglia comune adattata a ciascun progetto.

| Criterio | Peso | Che cosa si osserva |
|---|---|---|
| Funzionalità | 25% | i requisiti sono soddisfatti e dimostrati |
| Qualità tecnica | 20% | architettura, leggibilità, test, gestione degli errori |
| Sicurezza | 20% | modello delle minacce, contromisure, verifiche, configurazioni |
| Processo | 15% | uso di Git, revisioni, rispetto delle tappe, diario di progetto |
| Documentazione | 10% | relazione, istruzioni di installazione e d'uso, decisioni motivate |
| Presentazione | 10% | chiarezza, dimostrazione, risposte alle domande |

Accanto al voto di squadra conviene un voto **individuale**, basato sui contributi visibili nel repository, sulla valutazione reciproca tra compagni e su un breve colloquio in cui ciascuno spiega una parte del lavoro scelta dal docente.

### Scegliere il progetto

La tabella riassume i progetti, con le parti del libro su cui si basano e il livello consigliato. I progetti indicati per la scuola superiore sono adatti all'ultimo anno di un indirizzo informatico; quelli universitari richiedono le basi dei primi anni di un corso di laurea.

| Progetto | Parti del libro | Livello |
|---|---|---|
| A.2 Rete sicura per una scuola | II, V | scuola superiore, università |
| A.3 Applicazione web sicura con DevSecOps | III, V, VI | scuola superiore, università |
| A.4 Rilevare le anomalie nei registri | IV, V | università |
| A.5 Risposta a un incidente simulato | V | scuola superiore, università |
| A.6 Un dispositivo IoT sicuro | I, III, V | scuola superiore, università |
| A.7 App mobile e protezione dei dati | III, V | scuola superiore, università |
| A.8 Un interprete per un piccolo linguaggio | I, III | università |
| A.9 Cloud, osservabilità e crittografia del futuro | II, V, VI | università |


### Dal progetto al portfolio

Un progetto finale ben documentato è uno dei migliori biglietti da visita per uno stage o un primo impiego. Per pubblicarlo conviene un repository pubblico con un file README che spieghi in poche righe che cosa fa il progetto, come si installa e si prova, quali scelte tecniche sono state fatte e perché, con schermate o un breve video. Prima della pubblicazione si controlla che non contenga segreti, dati personali o materiale riservato della scuola o dell'azienda partner, e che le licenze del codice e delle librerie usate lo consentano. Il contributo di ciascuno deve essere riconoscibile, e nel curriculum si descrive il proprio ruolo con onestà.

## Rete sicura per una scuola

**Obiettivo.** Progettare, simulare e documentare la rete di una scuola di medie dimensioni, con laboratori, segreteria, Wi-Fi per studenti e ospiti e servizi interni, applicando segmentazione, controllo degli accessi e monitoraggio.

**Capitoli di riferimento.** 6–9 (reti), 20 (Linux), 26 (rischio), 28 (identità), 29 (sicurezza delle reti), 33 (monitoraggio).

**Requisiti.**

1. Il piano di indirizzamento IPv4 e IPv6 e le VLAN per i diversi gruppi (segreteria, docenti, laboratori, studenti, ospiti, dispositivi IoT e stampanti).
2. La simulazione della rete con GNS3, Containerlab o Packet Tracer, con instradamento tra le VLAN e un firewall che applica una matrice di flussi documentata.
3. Il Wi-Fi con autenticazione WPA3-Enterprise e 802.1X verso un server RADIUS per il personale, e una rete ospiti isolata con portale.
4. I servizi di base: DHCP con protezioni (DHCP snooping, ARP inspection dinamica), DNS interno con filtro dei domini malevoli, NTP.
5. La raccolta centralizzata dei registri di firewall, server e autenticazioni, con almeno cinque regole di allarme e un cruscotto.
6. Il piano di backup e di ripristino dei servizi della segreteria, con una prova documentata.

**Consegna.** Gli schemi della rete, i file di configurazione, la matrice dei flussi, le regole di allarme, la relazione con l'analisi dei rischi e una dimostrazione di un attacco simulato (per esempio un server DHCP pirata) rilevato e bloccato.

**Estensioni.** Accesso remoto Zero Trust per i docenti; segmentazione dei laboratori di sicurezza informatica secondo il capitolo 43; analisi dei costi di una realizzazione reale.

## Applicazione web sicura con pipeline DevSecOps

**Obiettivo.** Sviluppare un'applicazione web completa, per esempio la prenotazione dei colloqui tra docenti e famiglie, rispettando il livello 1 dell'OWASP ASVS e automatizzando i controlli di sicurezza nella pipeline.

**Capitoli di riferimento.** 17–19 (web e basi di dati), 27–28 (crittografia e identità), 30 (sicurezza web), 36 (DevSecOps), 39 (ingegneria del software).

**Requisiti.**

1. Un'interfaccia web e un'API documentata con OpenAPI, una base di dati relazionale con migrazioni versionate.
2. Autenticazione con password robuste e un secondo fattore (TOTP o passkey), ruoli e autorizzazione verificata sul server per ogni risorsa.
3. Protezioni contro iniezione, XSS e CSRF, intestazioni di sicurezza e una politica CSP restrittiva.
4. Una pipeline che esegue test unitari e di integrazione, analisi statica (SAST), analisi delle dipendenze (SCA) con SBOM, ricerca di segreti e una scansione dinamica (DAST) su un ambiente di prova.
5. Distribuzione in container con immagine minima, utente non privilegiato e configurazione tramite variabili d'ambiente e segreti.
6. Registrazione degli eventi di sicurezza (accessi, errori di autorizzazione, modifiche ai dati) senza dati personali superflui.

**Consegna.** Il repository con la pipeline, l'applicazione in esecuzione, la lista di verifica ASVS compilata con le prove, il modello delle minacce e la relazione.

**Estensioni.** Un test di penetrazione incrociato tra squadre, con rapporto secondo il capitolo 32; firma delle immagini e provenienza SLSA; prova di carico con obiettivi di servizio (capitolo 40).

## Rilevare le anomalie nei registri

**Obiettivo.** Costruire una pipeline di raccolta, analisi e rilevamento sui registri di un'infrastruttura simulata, combinando regole e apprendimento automatico, e misurarne l'efficacia.

**Capitoli di riferimento.** 19 (SQL), 23 (statistica), 24 (apprendimento automatico), 33 (SOC), 35 (registri di Windows).

**Requisiti.**

1. Un ambiente di prova che genera registri realistici di autenticazioni, processi e traffico di rete, con attività normale e alcuni scenari di attacco simulati e documentati.
2. La normalizzazione dei registri in uno schema comune e la loro conservazione in una base di dati o in un motore di ricerca.
3. Almeno otto regole di rilevamento in formato Sigma, ciascuna collegata a una tecnica di MITRE ATT&CK.
4. Un modello di rilevamento delle anomalie (per esempio isolation forest o un modello statistico dei comportamenti) addestrato sull'attività normale.
5. La misura di precisione, richiamo e falsi positivi per giorno delle regole e del modello, con l'analisi degli errori.
6. Un cruscotto per l'analista e un runbook per i tre allarmi più importanti.

**Consegna.** Il codice, il set di dati con la descrizione degli scenari, le regole, le misure e una relazione che confronti regole e modello e discuta i limiti.

**Estensioni.** Spiegazione degli allarmi del modello con tecniche di interpretabilità; prova di robustezza contro un attaccante che conosce il modello; integrazione con un sistema di gestione dei casi.

## Risposta a un incidente simulato

**Obiettivo.** Preparare e condurre un'esercitazione completa di risposta a un incidente in un laboratorio isolato: una squadra prepara lo scenario, un'altra lo affronta con le tecniche di rilevamento, analisi forense e ripristino.

**Capitoli di riferimento.** 32 (red teaming), 33 (risposta agli incidenti), 34 (analisi forense), 35 (Active Directory), 38 (notifiche e normative).

**Requisiti.**

1. Un dominio Active Directory di laboratorio con alcuni server e postazioni, raccolta dei registri e strumenti di risposta.
2. Lo scenario scritto dalla squadra che lo prepara: un percorso realistico, dall'accesso iniziale con credenziali rubate all'esfiltrazione simulata di dati fittizi, eseguito solo nel laboratorio e con l'approvazione del docente.
3. Per la squadra che risponde: rilevamento, triage, contenimento, acquisizione delle prove con catena di custodia, analisi della memoria e del disco, eradicazione e ripristino.
4. La linea temporale dell'incidente ricostruita dalle prove, con le tecniche ATT&CK osservate.
5. La simulazione delle comunicazioni: alla direzione, al CSIRT nazionale secondo le scadenze della NIS2 e, se previsto, al Garante per i dati personali.
6. Un postmortem senza colpe con le azioni di miglioramento.

**Consegna.** Lo scenario e le sue prove (per la squadra che lo prepara), il rapporto d'incidente, le prove raccolte, la linea temporale e il postmortem (per la squadra che risponde); i ruoli si scambiano in una seconda esercitazione.

**Estensioni.** Esercitazione da tavolo con la direzione della scuola o di un'azienda partner; misura dei tempi di rilevamento e di risposta; automazione delle prime azioni con un playbook.

## Un dispositivo IoT sicuro

**Obiettivo.** Realizzare un sensore connesso, per esempio una centralina che misura temperatura, umidità e qualità dell'aria in un'aula, con un ciclo di vita sicuro: dall'avvio protetto agli aggiornamenti firmati, fino alla dismissione.

**Capitoli di riferimento.** 13 (C), 21 (basso livello), 27 (crittografia), 37 (sistemi embedded e IoT), 41 (sistemi critici).

**Requisiti.**

1. Il firmware per un microcontrollore (per esempio ESP32 o RP2040) scritto in C o in Rust, con lettura dei sensori, gestione dei guasti e watchdog.
2. La comunicazione con un broker MQTT protetta da TLS con autenticazione reciproca tramite certificati, e un piccolo servizio che memorizza e mostra i dati.
3. L'avvio protetto e la cifratura della memoria flash, se il microcontrollore li supporta, e la protezione delle interfacce di debug.
4. Aggiornamenti via rete firmati, con verifica della firma e ritorno alla versione precedente in caso di errore.
5. Un'analisi FMEA del dispositivo e un modello delle minacce, con le contromisure scelte e quelle accettate come rischio residuo.
6. La verifica dei requisiti essenziali del Cyber Resilience Act applicabili e della norma ETSI EN 303 645.

**Consegna.** Il codice del firmware e del servizio, lo schema elettrico, le analisi, la procedura di aggiornamento provata e una dimostrazione in cui un aggiornamento manomesso viene rifiutato.

**Estensioni.** Fuzzing del parser dei messaggi; consumo energetico e funzionamento a batteria; inventario dei componenti software (SBOM) del firmware.

## App mobile con protezione dei dati fin dalla progettazione

**Obiettivo.** Sviluppare un'app mobile con il relativo servizio, per esempio un diario dei compiti condiviso o un'app per le uscite didattiche, applicando la protezione dei dati fin dalla progettazione e per impostazione predefinita.

**Capitoli di riferimento.** 15 (Kotlin), 22 (app mobili), 28 (identità), 30 (API), 38 (privacy e GDPR).

**Requisiti.**

1. Un'app Android in Kotlin, o multipiattaforma, con un servizio di backend e un'API autenticata con OAuth 2.0 e PKCE.
2. La conservazione sicura dei dati sul dispositivo (Keystore, cifratura dei dati locali) e la protezione delle comunicazioni.
3. Il registro dei trattamenti, l'informativa e una valutazione d'impatto sulla protezione dei dati, se i dati riguardano minori o categorie particolari.
4. Minimizzazione dei dati, tempi di conservazione definiti e cancellazione automatica, esportazione dei propri dati da parte dell'utente.
5. Una verifica secondo l'OWASP MASVS, con l'analisi statica e dinamica dell'app.
6. Accessibilità dell'interfaccia secondo le linee guida per i dispositivi mobili.

**Consegna.** Il codice dell'app e del servizio, la documentazione privacy, il rapporto di verifica MASVS e una dimostrazione su dispositivo o emulatore.

**Estensioni.** Notifiche push senza dati personali nel contenuto; funzionamento senza rete con sincronizzazione; analisi delle librerie di terze parti incluse.

## Un interprete per un piccolo linguaggio

**Obiettivo.** Progettare un piccolo linguaggio di programmazione, per esempio per descrivere regole di filtraggio o di automazione, e realizzarne un interprete o un compilatore robusto contro input malevoli.

**Capitoli di riferimento.** 3 (logica), 4 (strutture dati), 5 (linguaggi formali e compilatori), 11 (paradigmi), 21 (basso livello), 31 (sicurezza del software).

**Requisiti.**

1. La grammatica del linguaggio in notazione EBNF, con tipi, variabili, condizioni, cicli limitati e funzioni.
2. Analizzatore lessicale, sintattico e semantico con messaggi d'errore chiari e posizione nel sorgente.
3. Un interprete che limita tempo di esecuzione, memoria e profondità della ricorsione, e non permette l'accesso al file system se non attraverso funzioni previste.
4. Una batteria di test con almeno cento programmi, compresi quelli errati.
5. Una campagna di fuzzing guidato dalla copertura sul parser e sull'interprete, con la correzione dei difetti trovati.
6. Una breve documentazione del linguaggio con esempi.

**Consegna.** Il codice, la grammatica, i test, i risultati del fuzzing con i difetti trovati e corretti, e la documentazione.

**Estensioni.** Generazione di bytecode per una macchina virtuale a pila; compilazione verso WebAssembly; un'estensione per un editor con evidenziazione della sintassi.

## Migrazione al cloud, osservabilità e crittografia del futuro

**Obiettivo.** Portare un servizio esistente, per esempio l'applicazione del secondo progetto, su un'infrastruttura cloud o su un cluster Kubernetes di laboratorio, con infrastruttura come codice, obiettivi di servizio, osservabilità e un piano di migrazione alla crittografia post-quantistica.

**Capitoli di riferimento.** 10 (sistemi distribuiti e cloud), 36 (cloud e container), 40 (SRE), 42 (tecnologie emergenti).

**Requisiti.**

1. L'infrastruttura descritta con Terraform o OpenTofu e le configurazioni con Kubernetes e GitOps, tutto nel repository.
2. Gestione dei segreti, politiche di rete tra i servizi, controllo delle immagini all'ingresso e ruoli con il minimo privilegio.
3. Metriche, registri e tracce raccolti con OpenTelemetry, due obiettivi di servizio e allarmi sulla velocità di consumo del budget d'errore.
4. Un test di carico e un esperimento di chaos engineering con ipotesi e risultati.
5. Backup e ripristino provati, con RPO e RTO misurati.
6. L'inventario crittografico del servizio, la configurazione dello scambio di chiavi ibrido nelle connessioni TLS e un piano di migrazione per le parti restanti.

**Consegna.** Il repository dell'infrastruttura, i cruscotti, i risultati delle prove, il piano post-quantistico e un postmortem dell'esperimento.

**Estensioni.** Distribuzione su due regioni o due fornitori; stima e ottimizzazione dei costi; verifica della conformità dell'infrastruttura con strumenti di analisi delle configurazioni.

**Altre idee.** Gli stessi criteri si applicano a progetti proposti dagli studenti, purché attraversino almeno tre parti del libro e abbiano una componente di sicurezza verificabile. Alcuni esempi: un gestore di password con cifratura locale e sincronizzazione a conoscenza zero (capitoli 27 e 28); un sistema di voto per le elezioni dei rappresentanti di classe con schede anonime e verificabili (capitoli 27 e 42); un motore di ricerca per i documenti della scuola con controllo degli accessi per ruolo (capitoli 4, 19 e 28); una piattaforma CTF per l'istituto, con sfide originali e regole d'uso (capitolo 43); un simulatore didattico di una CPU con il suo assemblatore (capitoli 1 e 21). Prima di cominciare, la squadra presenta una proposta di una pagina con obiettivi, requisiti e rischi, che il docente approva o fa ridimensionare.

