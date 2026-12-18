<p class="lead">Il capitolo 10 ha mostrato come il cloud abbia cambiato il modo di costruire i sistemi: server che si creano con una chiamata API, applicazioni divise in container, infrastrutture descritte come codice e rilasciate decine di volte al giorno. Lo stesso cambiamento ha spostato la sicurezza. Il perimetro della rete conta meno, perché i servizi sono raggiungibili da ovunque; contano molto di più le identità, le configurazioni e la catena di strumenti e di dipendenze con cui il software viene prodotto. Questo capitolo affronta la sicurezza del cloud e della responsabilità condivisa con il fornitore, l'isolamento dei container e la protezione di Kubernetes, l'integrazione dei controlli nella pipeline di sviluppo, che prende il nome di DevSecOps, la gestione dei segreti e infine la catena di fornitura del software, oggi uno dei bersagli preferiti degli attaccanti.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - spiegare il modello di responsabilità condivisa e i rischi principali di un'infrastruttura cloud;
    - leggere e valutare una politica di accesso e applicare il principio del privilegio minimo alle identità cloud;
    - descrivere l'isolamento dei container, costruire immagini sicure e controllare i manifesti Kubernetes;
    - integrare i controlli di sicurezza nelle fasi di una pipeline e proteggere la pipeline stessa;
    - gestire i segreti e intervenire correttamente quando uno di essi viene esposto;
    - riconoscere gli attacchi alla catena di fornitura e difendersi con SBOM, analisi delle dipendenze, provenienza e firme.

## La sicurezza nel cloud

### La responsabilità condivisa

Usare un servizio cloud non significa delegare la sicurezza al fornitore, ma **dividerla** con lui. Il fornitore protegge ciò che gestisce: i data center, l'hardware, la rete e, a seconda del modello, la virtualizzazione, i sistemi operativi e le piattaforme. Il cliente resta responsabile di ciò che configura e di ciò che vi inserisce. Il confine si sposta con il modello di servizio (capitolo 10), ma alcune cose restano **sempre** al cliente: chi può accedere, con quali permessi, a quali dati, e come sono configurati i servizi che usa.

<figure>
<img src="fig/c36_responsabilita.svg" alt="">
<figcaption>Figura – Il modello di responsabilità condivisa. Passando da IaaS a SaaS il fornitore si fa carico di più strati, ma i dati, le identità e le configurazioni restano del cliente.</figcaption>
</figure>

Le grandi violazioni nel cloud confermano questa divisione: raramente nascono da una falla dell'infrastruttura del fornitore, quasi sempre da un errore del cliente. Nel 2019 la violazione di Capital One, con i dati di oltre cento milioni di persone, partì da un firewall applicativo mal configurato che permise una richiesta SSRF (capitolo 30) verso il servizio dei metadati della macchina virtuale, e da lì a credenziali con permessi eccessivi sui contenitori di dati. Nel 2024 gli attacchi ai clienti di Snowflake (capitolo 28) usarono credenziali rubate da infostealer su account senza autenticazione a più fattori. In entrambi i casi la piattaforma funzionava come previsto; erano le identità e le configurazioni a essere deboli.

### L'identità come perimetro

In un'infrastruttura cloud ogni azione, dal creare un server al leggere un file, è una chiamata API autenticata e autorizzata. Il sistema di gestione delle identità e degli accessi (**IAM**) è quindi il vero perimetro: chi ottiene credenziali con permessi ampi non ha bisogno di superare nessun firewall. Le **politiche** di accesso descrivono, per ogni identità, quali **azioni** sono permesse o negate su quali **risorse**, spesso con condizioni aggiuntive (indirizzo di origine, uso dell'MFA, orario). Nel modello di AWS, che il laboratorio riproduce, un divieto esplicito prevale sempre, e ciò che non è esplicitamente permesso è negato; Azure e Google Cloud usano modelli diversi ma con gli stessi principi.

Le regole pratiche discendono dal principio del **privilegio minimo** (capitolo 26). L'account principale del cliente (*root* o proprietario) si protegge con MFA resistente al phishing e non si usa mai per il lavoro quotidiano. Le persone accedono con l'identità aziendale federata (capitolo 28), non con utenti locali del cloud. I programmi usano **ruoli** con credenziali temporanee, ottenute automaticamente dalla macchina, dal container o dalla pipeline, invece di **chiavi di accesso permanenti**: una chiave permanente dimenticata in un repository o in un portatile è la causa di una quantità impressionante di incidenti. Le politiche con il carattere jolly `*` su azioni e risorse vanno eliminate, e i permessi concessi si confrontano periodicamente con quelli effettivamente usati, che i fornitori registrano. A livello di organizzazione, regole che nessun account può scavalcare (*guardrail*, come le *Service Control Policy* di AWS) impediscono per esempio di disattivare la registrazione degli eventi o di creare risorse fuori dalle regioni europee.

### Configurazioni e visibilità

L'altro grande rischio è la **configurazione errata**: contenitori di file (*bucket*) leggibili da chiunque su Internet, gruppi di sicurezza che aprono porte di amministrazione all'indirizzo `0.0.0.0/0`, database senza cifratura o con l'accesso pubblico abilitato, istantanee dei dischi condivise per errore. Un'infrastruttura cloud ha migliaia di impostazioni che cambiano continuamente, e nessuno può controllarle a mano. Si usano allora gli strumenti di **CSPM** (*Cloud Security Posture Management*), che confrontano in modo continuo la configurazione con regole come i benchmark del CIS, e le piattaforme **CNAPP** (*Cloud-Native Application Protection Platform*) che uniscono configurazioni, identità, vulnerabilità dei carichi di lavoro e rilevamento. Altrettanto importante è la **visibilità**: i registri delle chiamate API (CloudTrail in AWS, Activity Log in Azure, Cloud Audit Logs in Google) vanno attivati su tutti gli account, inviati a un account separato e non modificabile e analizzati dal SOC (capitolo 33).

Quando l'infrastruttura è descritta come codice (**IaC**, con strumenti come Terraform, OpenTofu, CloudFormation o i manifesti di Kubernetes), molti errori si possono trovare **prima** che diventino realtà, analizzando i file come si analizza il codice sorgente: è il compito di strumenti come Checkov, Trivy e KICS, e del primo laboratorio di questo capitolo.

La **cifratura** (capitolo 27) protegge i dati nei servizi cloud, quasi sempre con una gerarchia di chiavi: i dati sono cifrati con chiavi di dati, a loro volta cifrate da chiavi principali custodite in un servizio di gestione delle chiavi (**KMS**) o in un HSM. Il cliente può usare le chiavi gestite dal fornitore, gestire le proprie nel KMS del fornitore o, nei casi più delicati, conservarle fuori dal cloud. Il *confidential computing* protegge i dati anche durante l'elaborazione, in aree di memoria cifrate dal processore. Nelle pubbliche amministrazioni italiane, infine, i servizi cloud devono essere **qualificati** dall'Agenzia per la cybersicurezza nazionale, con requisiti crescenti per i dati ordinari, critici e strategici; il tema della sovranità dei dati, cioè sotto quale giurisdizione si trovano dati e fornitori, è trattato nel capitolo 38.

## Container e Kubernetes

### Che cosa isola un container

Un **container** (capitolo 10) è un insieme di processi a cui il kernel Linux presenta una visione separata del sistema, grazie ai **namespace** (processi, rete, file system, utenti) e ai **cgroup** che ne limitano le risorse (capitolo 2). A differenza di una macchina virtuale, però, tutti i container di un nodo **condividono lo stesso kernel**: una vulnerabilità del kernel, o una configurazione che concede troppo, permette a un processo di uscire dal container e di controllare il nodo e tutti gli altri container.

<figure>
<img src="fig/c36_isolamento.svg" alt="">
<figcaption>Figura – Macchine virtuali e container. Il confine di una macchina virtuale è l'hypervisor, piccolo e aiutato dall'hardware; quello dei container è il kernel condiviso, molto più grande.</figcaption>
</figure>

L'isolamento si rafforza con più strati: i filtri **seccomp**, che limitano le chiamate di sistema disponibili; la rimozione delle **capability** di Linux, che spezzano i poteri di root in decine di permessi separati; i moduli **AppArmor** e **SELinux**; l'esecuzione dei processi con un utente non privilegiato, e se possibile dell'intero motore dei container senza root (*rootless*). Per i carichi di lavoro di clienti diversi, come nei servizi cloud, si usano sandbox più robuste, come gVisor, che reimplementa le chiamate di sistema in uno spazio utente, o le **micro-VM** come Firecracker e Kata Containers, che danno a ogni container una piccola macchina virtuale.

Alcune opzioni annullano l'isolamento e vanno trattate come gravi: un container **privilegiato** ha accesso a tutti i dispositivi del nodo; montare il file system del nodo (`hostPath: /`) o il socket del motore dei container equivale a dare accesso come root al nodo; condividere la rete o lo spazio dei processi dell'host espone tutto ciò che vi gira.



### Immagini sicure

Un'**immagine** contiene il software del container e tutte le sue dipendenze, e porta con sé le loro vulnerabilità. Le buone pratiche sono:

- partire da immagini di base **minime**, come le *distroless* o Alpine, o dalle immagini indurite che diversi fornitori offrono oggi senza costo, che contengono solo ciò che serve: niente shell, niente gestore dei pacchetti, meno vulnerabilità e meno strumenti per un attaccante;
- usare le **build in più stadi**, compilando in un'immagine con gli strumenti di sviluppo e copiando solo il risultato in quella finale;
- eseguire il processo con un **utente non root** e con il file system in sola lettura;
- non inserire mai **segreti** nell'immagine: ogni strato resta leggibile nella storia dell'immagine anche se un passo successivo cancella il file;
- **fissare** le immagini con il loro digest (`@sha256:…`) invece che con un'etichetta come `latest`, che può cambiare contenuto da un giorno all'altro;
- **analizzare** le immagini con strumenti come Trivy e Grype nella pipeline e nei registri, e **firmarle** (vedi più avanti) per poterne verificare l'origine prima del rilascio.

### Kubernetes

**Kubernetes** orchestra i container su un insieme di nodi, ed è a sua volta un sistema complesso da proteggere. Il suo cuore è l'**API server**: chi ne ottiene il controllo controlla il cluster, quindi l'accesso deve essere autenticato, limitato con il controllo degli accessi basato sui ruoli (**RBAC**) secondo il privilegio minimo, e possibilmente non esposto su Internet. I principali controlli sono:

- i **Pod Security Standards**, tre profili (*privileged*, *baseline*, *restricted*) applicati dal controllore di ammissione integrato, che rifiutano i pod con configurazioni pericolose;
- le **NetworkPolicy**, che dovrebbero partire da un divieto generale e permettere solo il traffico necessario tra i servizi, perché senza di esse ogni pod può parlare con ogni altro pod del cluster;
- i **Secret**, che per impostazione predefinita sono solo codificati in Base64 e non cifrati: vanno attivate la cifratura a riposo nella base di dati del cluster e, meglio, l'integrazione con un gestore di segreti esterno;
- i **controllori di ammissione** programmabili, come Kyverno e OPA Gatekeeper, che applicano le regole dell'organizzazione (immagini solo dal registro aziendale e firmate, limiti di risorse obbligatori);
- il **rilevamento in esecuzione**, con strumenti come Falco che osservano le chiamate di sistema e segnalano comportamenti anomali, come una shell avviata in un container di produzione;
- i token degli account di servizio, da non montare nei pod che non devono parlare con l'API server.

Il benchmark del CIS per Kubernetes e le linee guida della NSA e della CISA sull'irrobustimento di Kubernetes raccolgono queste raccomandazioni in elenchi verificabili.

## DevSecOps

### La sicurezza nella pipeline

Con il **DevOps** (capitolo 39) sviluppo ed esercizio sono diventati un unico flusso automatizzato: ogni modifica al codice attraversa una **pipeline** di integrazione e rilascio continui (CI/CD) che la compila, la prova e la mette in produzione, a volte in pochi minuti. In questo ritmo una revisione di sicurezza manuale alla fine del progetto non trova più posto. Il **DevSecOps** integra allora i controlli di sicurezza nella pipeline stessa, automatizzati e il più possibile vicini al momento in cui il codice viene scritto: è il cosiddetto *shift left*, lo spostamento a sinistra lungo la linea del tempo dello sviluppo, perché un difetto trovato mentre si scrive il codice costa minuti, uno trovato in produzione può costare settimane.

<figure>
<img src="fig/c36_pipeline.svg" alt="">
<figcaption>Figura – I controlli di sicurezza lungo una pipeline. Ogni fase può fermare il rilascio se trova un problema grave; ciò che emerge in esercizio torna nel ciclo come nuova regola.</figcaption>
</figure>

I controlli più comuni sono la ricerca di **segreti** prima ancora del commit, l'analisi statica del codice (**SAST**, capitolo 30), l'analisi delle dipendenze (**SCA**, *Software Composition Analysis*) e la produzione dell'**SBOM**, l'analisi dei file di infrastruttura come codice e delle immagini dei container, i test dinamici sull'applicazione in esecuzione (**DAST**) e, in produzione, il controllo continuo delle configurazioni e il rilevamento in esecuzione. Il rischio principale è sommergere gli sviluppatori di segnalazioni: un controllo che produce troppi falsi positivi viene presto disattivato o ignorato. Conviene introdurre i controlli uno alla volta, bloccare il rilascio solo per i problemi gravi e certi, segnalare gli altri nel normale flusso di lavoro, con il punto preciso del codice e il modo di correggerlo, e affiancare ai gruppi di sviluppo dei **security champion**, sviluppatori formati che fanno da ponte con la squadra di sicurezza.

### Proteggere la pipeline

La pipeline è uno dei sistemi più potenti di un'organizzazione: può leggere tutto il codice, conosce i segreti necessari al rilascio e scrive direttamente in produzione. Per questo è diventata un bersaglio. Nel marzo 2025 un'azione molto usata nelle pipeline di GitHub, `tj-actions/changed-files`, fu modificata da un attaccante in modo da stampare nei registri delle esecuzioni i segreti delle pipeline che la usavano, decine di migliaia di repository; quelli con registri pubblici esposero così le proprie chiavi a chiunque.

Le difese seguono i principi già visti. Ogni componente esterno della pipeline si fissa all'**impronta** esatta del commit, non a un'etichetta che l'autore, o chi gli ruba l'account, può spostare. I job ricevono **permessi minimi** e, per accedere al cloud, credenziali **temporanee** ottenute con OpenID Connect (capitolo 28) invece di chiavi permanenti salvate nelle impostazioni. Il codice proposto da persone esterne, come le *pull request* provenienti da copie del repository, non deve mai essere eseguito con accesso ai segreti. Infine si proteggono i rami principali, con revisione obbligatoria di un'altra persona e commit firmati, e si sorvegliano le modifiche alla configurazione della pipeline stessa, che sono modifiche ai permessi.

### I segreti

Password di database, chiavi delle API, token di accesso al cloud e chiavi private sono **segreti**, e il posto peggiore in cui metterli è il codice sorgente. Una volta registrati in un commit restano nella **storia** del repository anche se il file viene corretto, come mostra il laboratorio, e chiunque abbia una copia del repository, oggi o in futuro, li può trovare. Gli attaccanti analizzano in modo automatico i repository pubblici e trovano le chiavi in pochi minuti dalla pubblicazione.

I segreti vanno conservati in un **gestore di segreti** (HashiCorp Vault, OpenBao, o i servizi dei fornitori cloud), che li consegna ai programmi al momento dell'esecuzione, registra ogni accesso e permette di ruotarli. Strumenti come gitleaks e TruffleHog cercano i segreti prima del commit e nella pipeline, e le piattaforme come GitHub bloccano l'invio di molti formati di chiave noti. Se un segreto viene esposto, l'ordine delle operazioni è importante: prima lo si **revoca** e lo si sostituisce, perché va considerato compromesso dal momento in cui è stato pubblicato; poi si esaminano i registri per capire se è stato usato; solo alla fine, eventualmente, si riscrive la storia del repository, operazione che da sola non protegge nulla, perché le copie già fatte restano.

## La catena di fornitura del software

### Gli attacchi

Un'applicazione moderna è fatta per lo più di codice altrui: le dipendenze open source sono spesso più dell'80% del software distribuito, e ciascuna ne porta con sé altre, in un albero di dipendenze **transitive** che nessuno ha scelto direttamente. Ogni anello di questa catena, dal repository di un manutentore volontario al server che compila il prodotto finale, è un possibile punto d'attacco, e colpirlo permette di raggiungere migliaia di vittime in una volta sola.

<figure>
<img src="fig/c36_catena.svg" alt="">
<figcaption>Figura – La catena di fornitura del software, con un attacco reale per ogni anello e le difese corrispondenti.</figcaption>
</figure>

Alcuni casi hanno segnato la storia del settore. Nel 2020 gli attaccanti che avevano compromesso il sistema di build di **SolarWinds** inserirono una backdoor negli aggiornamenti firmati del prodotto Orion, ricevuti da circa 18.000 clienti, tra cui agenzie governative statunitensi. Nel dicembre 2021 la vulnerabilità **Log4Shell** in Log4j, una libreria di registrazione presente come dipendenza transitiva in un numero sterminato di prodotti Java, mostrò quanto fosse difficile per le organizzazioni anche solo sapere dove si trovasse un componente. Nel marzo 2024 lo sviluppatore Andres Freund, indagando su un ritardo di mezzo secondo negli accessi SSH, scoprì una backdoor nella libreria di compressione **xz Utils**, inserita da un collaboratore che per due anni aveva conquistato la fiducia del manutentore, oberato di lavoro: la backdoor stava per entrare nelle versioni stabili delle principali distribuzioni Linux. Nel settembre 2025 il worm **Shai-Hulud** si diffuse nel registro npm: rubava i token degli sviluppatori dai loro computer e dalle pipeline e li usava per pubblicare versioni infette di altri pacchetti degli stessi autori, compromettendone oltre cinquecento. A questi si aggiungono gli attacchi più semplici: pacchetti con nomi simili a quelli famosi (*typosquatting*, capitolo 32) e la *dependency confusion*, in cui un pacchetto pubblico prende il posto di uno interno con lo stesso nome.

### SBOM e gestione delle dipendenze

La prima difesa è sapere che cosa si usa. Un **SBOM** (*Software Bill of Materials*) è l'elenco completo e leggibile dalle macchine dei componenti di un prodotto, con le versioni, le licenze e le relazioni tra di essi, nei formati standard **CycloneDX** e **SPDX**. Con l'SBOM, quando esce un avviso come quello di Log4Shell, si sa in pochi minuti quali prodotti sono coinvolti, come fa il laboratorio confrontando l'SBOM con un elenco di avvisi. Il Cyber Resilience Act (capitolo 31) rende l'SBOM obbligatorio per i prodotti con elementi digitali venduti nell'Unione, e il formato **VEX** permette di accompagnarlo con la dichiarazione di quali vulnerabilità sono davvero sfruttabili nel prodotto.

Le altre pratiche sono: i **file di blocco** (*lockfile*) che fissano le versioni esatte di tutte le dipendenze, con le loro impronte; gli aggiornamenti regolari e automatizzati con strumenti come Dependabot e Renovate, accompagnati dai test; la consultazione di basi di dati delle vulnerabilità come OSV e GitHub Advisory Database; la valutazione dei progetti prima di adottarli, con criteri come quelli di OpenSSF Scorecard (manutentori attivi, revisione del codice, rilasci firmati); l'uso di un registro interno che fa da intermediario verso quelli pubblici, impedendo la *dependency confusion*. E, non da ultimo, il contributo alla sostenibilità dei progetti open source da cui si dipende, perché molti incidenti, come quello di xz, nascono da manutentori soli e sovraccarichi.

### Provenienza e firme

L'ultima domanda è se il pacchetto o l'immagine che si sta installando sia davvero quello prodotto dal codice sorgente dichiarato, senza manomissioni lungo la strada. Il quadro **SLSA** (*Supply-chain Levels for Software Artifacts*), promosso dalla OpenSSF, definisce livelli crescenti di garanzia sul processo di build: dalla semplice esistenza di un'**attestazione di provenienza**, che dichiara come, dove e da quale codice un artefatto è stato costruito, fino a build eseguite su piattaforme isolate e protette, la cui provenienza non può essere falsificata nemmeno dagli sviluppatori del progetto. Le build **riproducibili**, che producono lo stesso risultato bit per bit da chiunque siano eseguite, permettono a terzi di verificare in modo indipendente che il binario corrisponda al sorgente.

Il progetto **Sigstore** ha reso semplice la firma degli artefatti: con lo strumento `cosign` uno sviluppatore o una pipeline firmano un'immagine o un pacchetto usando la propria identità OpenID Connect, senza gestire chiavi a lungo termine; un'autorità di certificazione rilascia un certificato valido pochi minuti e la firma viene registrata in un registro pubblico di trasparenza, simile a quello dei certificati TLS (capitolo 27). npm, PyPI e Maven Central accettano oggi attestazioni di questo tipo, e i controllori di ammissione di Kubernetes possono rifiutare le immagini non firmate dalla pipeline aziendale. La catena si chiude così: si sa che cosa si usa, da dove viene e chi lo ha prodotto.

## !Riepilogo

- Nel cloud la sicurezza è condivisa: il fornitore protegge l'infrastruttura, il cliente resta sempre responsabile di identità, permessi, configurazioni e dati; le grandi violazioni nascono quasi sempre da qui.
- L'IAM è il vero perimetro: privilegio minimo, ruoli con credenziali temporanee invece di chiavi permanenti, MFA sugli account principali, nessun `*` su azioni e risorse, guardrail a livello di organizzazione.
- Le configurazioni si controllano in modo continuo (CSPM, CNAPP) e prima del rilascio analizzando l'infrastruttura come codice; i registri delle API vanno attivati e protetti.
- I container condividono il kernel del nodo: si isolano con namespace, cgroup, seccomp, capability ridotte e utenti non root, e si evitano container privilegiati e montaggi dell'host; le immagini devono essere minime, fissate per digest, analizzate e firmate.
- In Kubernetes contano RBAC, Pod Security Standards, NetworkPolicy, cifratura dei Secret, controllori di ammissione e rilevamento in esecuzione.
- Il DevSecOps porta i controlli nella pipeline (segreti, SAST, SCA, IaC, immagini, DAST); la pipeline stessa va protetta con componenti fissati, permessi minimi e credenziali temporanee.
- Un segreto finito in un commit resta nella storia: va revocato subito, poi si indaga, e solo dopo si ripulisce il repository.
- Gli attacchi alla catena di fornitura (SolarWinds, Log4Shell, xz, Shai-Hulud) si contrastano con SBOM, lockfile, aggiornamenti, valutazione dei progetti, attestazioni di provenienza SLSA e firme Sigstore.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Per un'applicazione ospitata su una macchina virtuale IaaS e per una suite di posta SaaS, indica chi è responsabile degli aggiornamenti del sistema operativo, della configurazione degli accessi e del backup dei dati.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>2.</b> Descrivi la catena di errori della violazione di Capital One del 2019. Quali due controlli l'avrebbero interrotta più facilmente?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Perché le chiavi di accesso permanenti sono così pericolose? Come ottiene le credenziali, senza chiavi permanenti, un programma che gira su una macchina virtuale e una pipeline di CI?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Con le politiche del laboratorio, uno sviluppatore può cancellare il file <code>dati/riservato/paghe.csv</code>? E leggerlo? Motiva con la logica di valutazione.</p>
<p class="esercizio"><span class="liv">◆</span> <b>5.</b> Elenca cinque configurazioni errate frequenti nel cloud e il modo di trovarle automaticamente.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Perché un container offre un isolamento più debole di una macchina virtuale? Quali tecnologie avvicinano i due livelli?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Spiega perché un container privilegiato, o con il file system del nodo montato, equivale a un accesso da amministratore al nodo.</p>
<p class="esercizio"><span class="liv">◆</span> <b>8.</b> Un collega cancella con un comando <code>RUN rm</code> un file di chiavi copiato in un passo precedente del Dockerfile, e considera risolto il problema. Ha ragione?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Perché i Secret di Kubernetes non sono, di per sé, segreti? Che cosa serve per proteggerli davvero?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Che cosa si intende con "spostare la sicurezza a sinistra"? Quali rischi comporta introdurre troppi controlli bloccanti nella pipeline?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Analizza il caso <code>tj-actions/changed-files</code>: che cosa lo ha reso possibile e quali due pratiche ne avrebbero limitato le conseguenze?</p>
<p class="esercizio"><span class="liv">◆</span> <b>12.</b> Una chiave di accesso è finita per errore in un repository pubblico un'ora fa. Elenca, in ordine, che cosa fai.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>13.</b> Confronta gli attacchi a SolarWinds, xz Utils e Shai-Hulud: quale anello della catena hanno colpito, e quale difesa li avrebbe rilevati o fermati?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>14.</b> Che cosa sono un SBOM, un'attestazione di provenienza e una firma Sigstore? A quale domanda risponde ciascuno?</p>

## !Laboratorio di programmazione

I laboratori richiedono Python 3 con i pacchetti `pyyaml` e `packaging`, Node.js e git. Non serve un account cloud né un cluster Kubernetes: si lavora sui file di configurazione, che sono ciò che gli strumenti di sicurezza analizzano davvero.

### Controllare i manifesti Kubernetes

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Scrivi un programma che analizzi i manifesti Kubernetes di un'applicazione e segnali, con una gravità, le configurazioni pericolose: contenitori privilegiati, montaggi dell'host, rete dell'host, segreti in chiaro, esecuzione come root, capability non rimosse, immagini non fissate, file system scrivibile, assenza di limiti.</p>

Il file contiene due versioni dello stesso servizio: una scritta in fretta, con tutti gli errori più comuni, e una indurita secondo il profilo *restricted* dei Pod Security Standards.

```yaml
# deployment.yaml - due carichi di lavoro: uno scritto in fretta, uno indurito
apiVersion: apps/v1
kind: Deployment
metadata: {name: negozio-veloce}
spec:
  template:
    spec:
      hostNetwork: true
      containers:
        - name: web
          image: registro.esempio.it/negozio:latest
          securityContext: {privileged: true}
          env:
            - {name: DB_PASSWORD, value: "Estate2026!"}
          volumeMounts: [{name: radice, mountPath: /host}]
      volumes:
        - {name: radice, hostPath: {path: /}}
---
apiVersion: apps/v1
kind: Deployment
metadata: {name: negozio-sicuro}
spec:
  template:
    spec:
      automountServiceAccountToken: false
      securityContext: {runAsNonRoot: true, seccompProfile: {type: RuntimeDefault}}
      containers:
        - name: web
          # digest abbreviato: quello vero ha 64 cifre esadecimali
          image: registro.esempio.it/negozio@sha256:3f1a9c0b7d2e4f5a6b7c8d9e0f1a2b3c
          securityContext:
            allowPrivilegeEscalation: false
            readOnlyRootFilesystem: true
            capabilities: {drop: [ALL]}
          resources: {limits: {cpu: 500m, memory: 256Mi}}
          env:
            - name: DB_PASSWORD
              valueFrom: {secretKeyRef: {name: negozio-db, key: password}}
```

Ogni regola è una funzione anonima che riceve la specifica del pod e un suo contenitore; aggiungere una regola significa aggiungere una riga alla tabella.

```python
"""controlla_k8s.py - un piccolo controllo di sicurezza dei manifesti Kubernetes,
nello spirito di strumenti come kube-linter, Checkov e Trivy."""
import sys
import yaml


def contenitori(spec):
    return spec.get("containers", []) + spec.get("initContainers", [])


# ogni regola: (gravità, descrizione, funzione che riceve il pod e un contenitore)
REGOLE = [
    ("CRITICA", "contenitore privilegiato",
     lambda p, c: c.get("securityContext", {}).get("privileged")),
    ("CRITICA", "volume hostPath sul file system del nodo",
     lambda p, c: any("hostPath" in v for v in p.get("volumes", []))),
    ("ALTA", "rete dell'host condivisa (hostNetwork)",
     lambda p, c: p.get("hostNetwork")),
    ("ALTA", "segreto scritto in chiaro in una variabile",
     lambda p, c: any("value" in e and any(k in e["name"].upper() for k in
                      ("PASSWORD", "TOKEN", "SECRET", "KEY"))
                      for e in c.get("env", []))),
    ("MEDIA", "può essere eseguito come root",
     lambda p, c: not (p.get("securityContext", {}).get("runAsNonRoot") or
                       c.get("securityContext", {}).get("runAsNonRoot"))),
    ("MEDIA", "escalation dei privilegi non vietata",
     lambda p, c: c.get("securityContext", {}).get("allowPrivilegeEscalation", True)),
    ("MEDIA", "capability Linux non rimosse",
     lambda p, c: "ALL" not in c.get("securityContext", {})
                                 .get("capabilities", {}).get("drop", [])),
    ("BASSA", "immagine non fissata (tag latest o nessun digest)",
     lambda p, c: "@sha256:" not in c["image"]),
    ("BASSA", "file system della radice scrivibile",
     lambda p, c: not c.get("securityContext", {}).get("readOnlyRootFilesystem")),
    ("BASSA", "nessun limite di CPU e memoria",
     lambda p, c: "limits" not in c.get("resources", {})),
]

for doc in yaml.safe_load_all(open(sys.argv[1])):
    pod = doc["spec"]["template"]["spec"]
    problemi = [(g, d) for c in contenitori(pod) for g, d, regola in REGOLE
                if regola(pod, c)]
    print(f"== {doc['metadata']['name']}: {len(problemi)} problemi")
    for gravita, descrizione in problemi:
        print(f"   {gravita:8} {descrizione}")
```

```text
== negozio-veloce: 10 problemi
   CRITICA  contenitore privilegiato
   CRITICA  volume hostPath sul file system del nodo
   ALTA     rete dell'host condivisa (hostNetwork)
   ALTA     segreto scritto in chiaro in una variabile
   MEDIA    può essere eseguito come root
   MEDIA    escalation dei privilegi non vietata
   MEDIA    capability Linux non rimosse
   BASSA    immagine non fissata (tag latest o nessun digest)
   BASSA    file system della radice scrivibile
   BASSA    nessun limite di CPU e memoria
== negozio-sicuro: 0 problemi
```

La prima versione accumula dieci problemi, e le prime due righe, da sole, consegnano il nodo a chiunque comprometta l'applicazione web: un container privilegiato con l'intero file system dell'host montato in `/host` è di fatto un accesso da amministratore al server. La password del database, scritta nel manifesto, finisce inoltre nel repository e in chiaro nella configurazione del cluster. La seconda versione non ha problemi, ed è importante notare che nessuna delle correzioni costa qualcosa all'applicazione: un servizio web non ha bisogno di essere root, di scrivere sul proprio file system o di vedere la rete del nodo. Estensioni: aggiungere le regole sui `Service` di tipo `LoadBalancer` esposti su Internet e sulle NetworkPolicy mancanti; produrre l'output in formato SARIF per mostrarlo nelle *pull request*; confrontare i risultati con quelli di `trivy config` o di Checkov sullo stesso file.

### Valutare le politiche di accesso

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆◆</span> Scrivi un valutatore di politiche di accesso nello stile di AWS IAM, con caratteri jolly, deny esplicito e deny implicito, e usalo per verificare alcune richieste e per trovare le autorizzazioni troppo ampie.</p>

Le politiche descrivono tre situazioni tipiche: un gruppo di sviluppatori con permessi ben delimitati e un divieto su una cartella riservata, un'identità di automazione con permessi totali e una politica che rende pubblici due contenitori di file.

```json
{
  "sviluppatori": [
    {"Effect": "Allow", "Action": ["s3:GetObject", "s3:PutObject"],
     "Resource": ["arn:aws:s3:::dati/*"]},
    {"Effect": "Allow", "Action": ["ec2:Describe*"], "Resource": ["*"]},
    {"Effect": "Deny", "Action": ["s3:*"],
     "Resource": ["arn:aws:s3:::dati/riservato/*"]}
  ],
  "automazione-ci": [
    {"Effect": "Allow", "Action": ["*"], "Resource": ["*"]}
  ],
  "bucket-pubblico": [
    {"Effect": "Allow", "Principal": "*", "Action": ["s3:GetObject"],
     "Resource": ["arn:aws:s3:::sito-statico/*"]},
    {"Effect": "Allow", "Principal": "*", "Action": ["s3:ListBucket", "s3:PutObject"],
     "Resource": ["arn:aws:s3:::backup-clienti", "arn:aws:s3:::backup-clienti/*"]}
  ]
}
```

```javascript
// iam.mjs - valutazione di politiche di accesso nello stile di AWS IAM
// e ricerca delle autorizzazioni troppo ampie. Uso: node iam.mjs politiche.json
import { readFileSync } from "node:fs";

const politiche = JSON.parse(readFileSync(process.argv[2], "utf8"));

// "s3:Get*" diventa l'espressione regolare /^s3:Get.*$/
const corrisponde = (modello, valore) =>
  new RegExp("^" + modello.replace(/[.+?^${}()|[\]\\]/g, "\\$&")
                          .replaceAll("*", ".*") + "$").test(valore);

// regola di AWS: un Deny esplicito vince sempre; senza un Allow, è negato
function valuta(istruzioni, azione, risorsa) {
  const pertinenti = istruzioni.filter((i) =>
    i.Action.some((a) => corrisponde(a, azione)) &&
    i.Resource.some((r) => corrisponde(r, risorsa)));
  if (pertinenti.some((i) => i.Effect === "Deny")) return "NEGATO, esplicito";
  if (pertinenti.some((i) => i.Effect === "Allow")) return "consentito";
  return "NEGATO, implicito";
}

const prove = [
  ["sviluppatori", "s3:GetObject", "arn:aws:s3:::dati/report.csv"],
  ["sviluppatori", "s3:GetObject", "arn:aws:s3:::dati/riservato/paghe.csv"],
  ["sviluppatori", "s3:DeleteObject", "arn:aws:s3:::dati/report.csv"],
  ["sviluppatori", "ec2:TerminateInstances", "arn:aws:ec2:eu-south-1:1:instance/i-1"],
  ["automazione-ci", "iam:CreateUser", "arn:aws:iam::1:user/nuovo"],
];
console.log("valutazione delle richieste");
for (const [ruolo, azione, risorsa] of prove) {
  const breve = risorsa.split(":").pop();          // solo la parte finale dell'ARN
  console.log(`  ${ruolo.padEnd(14)} ${azione.padEnd(22)} ${breve.padEnd(25)} ` +
              valuta(politiche[ruolo], azione, risorsa));
}

console.log("\nautorizzazioni da rivedere");
for (const [nome, istruzioni] of Object.entries(politiche)) {
  for (const i of istruzioni.filter((x) => x.Effect === "Allow")) {
    if (i.Action.includes("*") && i.Resource.includes("*"))
      console.log(`  ${nome}: amministratore completo ("*" su "*")`);
    if (i.Principal === "*") {
      const scrittura = i.Action.some((a) => /Put|Delete|\*/.test(a));
      console.log(`  ${nome}: accesso anonimo a ${i.Resource[0].split(":").pop()}` +
                  (scrittura ? ", anche in scrittura" : ""));
    }
  }
}
```

```text
valutazione delle richieste
  sviluppatori   s3:GetObject           dati/report.csv           consentito
  sviluppatori   s3:GetObject           dati/riservato/paghe.csv  NEGATO, esplicito
  sviluppatori   s3:DeleteObject        dati/report.csv           NEGATO, implicito
  sviluppatori   ec2:TerminateInstances instance/i-1              NEGATO, implicito
  automazione-ci iam:CreateUser         user/nuovo                consentito

autorizzazioni da rivedere
  automazione-ci: amministratore completo ("*" su "*")
  bucket-pubblico: accesso anonimo a sito-statico/*
  bucket-pubblico: accesso anonimo a backup-clienti, anche in scrittura
```

Le prime righe mostrano la logica di valutazione: lo sviluppatore può leggere i report ma non il file delle paghe, perché il divieto esplicito su `riservato/*` prevale sul permesso più generale; non può cancellare file né spegnere server, perché nessuna istruzione lo permette. L'identità della pipeline, invece, può creare nuovi utenti amministrativi: chi compromette la pipeline possiede l'intero account. L'ultima riga è il classico errore che finisce sui giornali: il contenitore dei backup dei clienti è leggibile, elencabile e **scrivibile** da chiunque su Internet. Il valutatore è semplificato: le politiche reali hanno anche condizioni, confini dei permessi e politiche delle risorse, che i fornitori valutano insieme. Estensioni: aggiungere le condizioni (per esempio l'obbligo dell'MFA o di un intervallo di indirizzi IP); calcolare, per ogni identità, l'elenco delle azioni effettivamente permesse su una risorsa; segnalare le azioni pericolose come `iam:PassRole` anche quando non compare il carattere jolly.

### Un segreto nella storia di git

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆</span> Crea un repository in cui una chiave d'accesso viene prima aggiunta e poi rimossa dal codice; cerca la chiave nei file attuali e in tutta la storia, e individua i commit che l'hanno aggiunta e tolta.</p>

La chiave usata è quella di esempio pubblicata nella documentazione di AWS, che non dà accesso a nulla; le espressioni regolari riconoscono il formato delle chiavi di AWS, dei token di GitHub e delle chiavi private.

```bash
#!/usr/bin/env bash
# segreti.sh - un segreto cancellato dal codice resta nella storia di git
set -euo pipefail
cd "$(dirname "$0")" && rm -rf progetto && mkdir progetto && cd progetto
git init -q -b main
export GIT_AUTHOR_NAME=Studente GIT_AUTHOR_EMAIL=studente@esempio.it
export GIT_COMMITTER_NAME=Studente GIT_COMMITTER_EMAIL=studente@esempio.it
export GIT_AUTHOR_DATE="2026-03-02T10:00:00" GIT_COMMITTER_DATE="2026-03-02T10:00:00"

# 1. qualcuno scrive una chiave nel codice per "fare una prova"...
cat > config.py <<'C'
REGIONE = "eu-south-1"
CHIAVE_ID = "AKIAIOSFODNN7EXAMPLE"     # la chiave d'esempio della documentazione AWS
CHIAVE_SEGRETA = "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
C
git add config.py && git commit -qm "configurazione iniziale"
# 2. ...e il giorno dopo la "toglie", leggendola da una variabile d'ambiente
cat > config.py <<'C'
import os
REGIONE = "eu-south-1"
CHIAVE_ID = os.environ["CHIAVE_ID"]
CHIAVE_SEGRETA = os.environ["CHIAVE_SEGRETA"]
C
GIT_AUTHOR_DATE="2026-03-03T09:00:00" GIT_COMMITTER_DATE="2026-03-03T09:00:00" \
  git commit -qam "rimossa la chiave dal codice"

REGOLE='AKIA[0-9A-Z]{16}|SEGRETA = "[A-Za-z0-9/+]{40}"|ghp_[0-9A-Za-z]{36}'
REGOLE+='|-----BEGIN [A-Z ]*PRIVATE KEY-----'
echo "== ricerca nei file attuali"
grep -rnE "$REGOLE" --exclude-dir=.git . || echo "   nessun segreto trovato"
echo "== ricerca in tutta la storia"
for commit in $(git rev-list --all); do
  git grep -nE "$REGOLE" "$commit" -- . \
    | sed -E 's/^([0-9a-f]{7})[0-9a-f]*:/   \1 /; s/ *#.*//' || true
done
echo "== i commit che hanno aggiunto o tolto la chiave"
git log --format="   %h %ad %an: %s" --date=short -S AKIAIOSFODNN7EXAMPLE
```

```text
== ricerca nei file attuali
   nessun segreto trovato
== ricerca in tutta la storia
   1c31912 config.py:2:CHIAVE_ID = "AKIAIOSFODNN7EXAMPLE"
   1c31912 config.py:3:CHIAVE_SEGRETA = "wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY"
== i commit che hanno aggiunto o tolto la chiave
   74fc2a9 2026-03-03 Studente: rimossa la chiave dal codice
   1c31912 2026-03-02 Studente: configurazione iniziale
```

Nei file attuali la chiave non c'è più, e chi guarda il codice su GitHub non la vede; ma `git grep` su tutti i commit la ritrova, insieme alla chiave segreta, nel commit del 2 marzo, e `git log -S`, che cerca i commit in cui il numero di occorrenze di un testo cambia, indica esattamente quando è stata aggiunta e quando tolta. È la ricerca che fanno, in modo automatico e su milioni di repository, gli attaccanti e gli strumenti di sicurezza. La correzione giusta del secondo commit non era togliere la chiave, ma **revocarla**: da quel momento ogni copia del repository contiene una credenziale valida. Estensioni: installare gitleaks come hook `pre-commit` e verificare che blocchi il primo commit; riscrivere la storia con `git filter-repo` e discutere perché questo non basta; aggiungere le regole per le stringhe di connessione ai database.

### SBOM e avvisi di sicurezza

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Scrivi un programma che confronti l'SBOM CycloneDX di un'applicazione con un elenco di avvisi di sicurezza, usando le regole delle versioni di Python, e mostri per ogni problema il percorso di dipendenze che porta il pacchetto nel progetto, la gravità e il rimedio.</p>

Gli avvisi hanno identificativi inventati, ma ricalcano avvisi reali pubblicati per quelle librerie nel 2024 e nel 2025; uno dei componenti è un pacchetto con un nome sbagliato di una lettera, aggiunto per errore.

```json
{"bomFormat": "CycloneDX", "specVersion": "1.6",
 "metadata": {"component": {"name": "negozio", "version": "2.3.0"}},
 "components": [
  {"name": "flask", "version": "3.1.0", "purl": "pkg:pypi/flask@3.1.0"},
  {"name": "jinja2", "version": "3.1.4", "purl": "pkg:pypi/jinja2@3.1.4"},
  {"name": "requests", "version": "2.32.3", "purl": "pkg:pypi/requests@2.32.3"},
  {"name": "urllib3", "version": "1.26.18", "purl": "pkg:pypi/urllib3@1.26.18"},
  {"name": "pyyaml", "version": "6.0.2", "purl": "pkg:pypi/pyyaml@6.0.2"},
  {"name": "reqeusts", "version": "1.0.0", "purl": "pkg:pypi/reqeusts@1.0.0"}
 ],
 "dependencies": [
  {"ref": "negozio", "dependsOn": ["flask", "requests", "pyyaml", "reqeusts"]},
  {"ref": "flask", "dependsOn": ["jinja2"]},
  {"ref": "requests", "dependsOn": ["urllib3"]}
 ]}
```

```json
[
 {"id": "AVV-2024-0001", "pacchetto": "jinja2", "vulnerabili": "<3.1.5",
  "gravita": 5.4, "sfruttata": false, "corretta": "3.1.5"},
 {"id": "AVV-2024-0002", "pacchetto": "urllib3", "vulnerabili": ">=1.26.0,<1.26.19",
  "gravita": 4.4, "sfruttata": false, "corretta": "1.26.19"},
 {"id": "AVV-2025-0003", "pacchetto": "requests", "vulnerabili": "<2.32.4",
  "gravita": 5.3, "sfruttata": false, "corretta": "2.32.4"},
 {"id": "AVV-2025-0004", "pacchetto": "reqeusts", "vulnerabili": ">=0",
  "gravita": 9.8, "sfruttata": true, "corretta": null,
  "nota": "pacchetto malevolo che imita requests"}
]
```

```python
"""dipendenze.py - confronta un SBOM CycloneDX con un elenco di avvisi di sicurezza
e mostra per ogni problema il percorso di dipendenze che lo porta nel progetto."""
import json
from packaging.specifiers import SpecifierSet
from packaging.version import Version

sbom = json.load(open("sbom.json"))
avvisi = json.load(open("avvisi.json"))
versioni = {c["name"]: c["version"] for c in sbom["components"]}
figli = {d["ref"]: d.get("dependsOn", []) for d in sbom["dependencies"]}
radice = sbom["metadata"]["component"]["name"]


def percorso(obiettivo, nodo=radice):
    """il cammino di dipendenze dalla radice al pacchetto (visita in profondità)"""
    if nodo == obiettivo:
        return [nodo]
    for f in figli.get(nodo, []):
        if p := percorso(obiettivo, f):
            return [nodo] + p
    return None


trovati = [a for a in avvisi if a["pacchetto"] in versioni and
           Version(versioni[a["pacchetto"]]) in SpecifierSet(a["vulnerabili"])]
# prima quelle già sfruttate, poi per gravità
trovati.sort(key=lambda a: (not a["sfruttata"], -a["gravita"]))
print(f"{len(versioni)} componenti, {len(trovati)} con avvisi di sicurezza\n")
for a in trovati:
    nome = a["pacchetto"]
    diretta = len(percorso(nome)) == 2
    print(f"{a['id']}  {nome} {versioni[nome]}  gravità {a['gravita']}"
          + ("  SFRUTTATA" if a["sfruttata"] else ""))
    print(f"   percorso: {' -> '.join(percorso(nome))}"
          f" ({'diretta' if diretta else 'transitiva'})")
    rimedio = (f"aggiornare a {a['corretta']}" if a["corretta"]
               else f"RIMUOVERE: {a.get('nota', 'nessuna correzione')}")
    print(f"   rimedio:  {rimedio}")
```

```text
6 componenti, 4 con avvisi di sicurezza

AVV-2025-0004  reqeusts 1.0.0  gravità 9.8  SFRUTTATA
   percorso: negozio -> reqeusts (diretta)
   rimedio:  RIMUOVERE: pacchetto malevolo che imita requests
AVV-2024-0001  jinja2 3.1.4  gravità 5.4
   percorso: negozio -> flask -> jinja2 (transitiva)
   rimedio:  aggiornare a 3.1.5
AVV-2025-0003  requests 2.32.3  gravità 5.3
   percorso: negozio -> requests (diretta)
   rimedio:  aggiornare a 2.32.4
AVV-2024-0002  urllib3 1.26.18  gravità 4.4
   percorso: negozio -> requests -> urllib3 (transitiva)
   rimedio:  aggiornare a 1.26.19
```

Il problema più grave non è una vulnerabilità, ma il pacchetto `reqeusts`: un sosia malevolo di `requests` (capitolo 32), da rimuovere subito, con un'indagine su ciò che può aver fatto nei computer e nelle pipeline in cui è stato installato. Due dei tre avvisi restanti riguardano dipendenze **transitive**, che nessuno ha scelto direttamente: `jinja2` arriva attraverso Flask e `urllib3` attraverso requests, e la correzione spesso passa dall'aggiornamento del pacchetto intermedio. La classe `SpecifierSet` del pacchetto `packaging` interpreta gli intervalli di versioni con le stesse regole di pip, cosa che un confronto tra stringhe sbaglierebbe (`"1.26.9" > "1.26.18"` è vero tra stringhe). Estensioni: generare l'SBOM di un vero progetto con `cyclonedx-py` o `syft` e confrontarlo con la base di dati OSV; aggiungere un file VEX che dichiari non sfruttabile una delle vulnerabilità; bloccare la pipeline quando compare un avviso con gravità oltre 7 o già sfruttato.

## !Progetto del capitolo

!!! progetto "Progetto: una pipeline DevSecOps"
    **Obiettivo.** Costruire una pipeline di integrazione continua per una piccola applicazione web containerizzata, con i controlli di sicurezza del capitolo, e mostrarne l'efficacia su difetti introdotti apposta.

    **Requisiti.**

    1. Un'applicazione web (anche quella del capitolo 30) con un Dockerfile in più stadi, eseguita come utente non root, e i manifesti per Kubernetes o Docker Compose.
    2. Una pipeline (GitHub Actions, GitLab CI o Forgejo Actions) con ricerca di segreti, SAST, analisi delle dipendenze con SBOM, analisi dei manifesti e dell'immagine; le azioni esterne fissate per impronta e permessi minimi.
    3. Regole di blocco motivate: che cosa ferma il rilascio, che cosa produce solo un avviso.
    4. La firma dell'immagine con cosign e la verifica della firma prima del rilascio.
    5. Una dimostrazione: quattro *pull request* con un difetto ciascuno (un segreto, una dipendenza vulnerabile, un container privilegiato, una funzione con un'iniezione SQL) e l'evidenza che la pipeline le blocca.
    6. Una relazione con i tempi della pipeline, i falsi positivi incontrati e le scelte fatte per ridurli.

    **Consegna.** Il repository con la pipeline, i risultati delle esecuzioni e la relazione.

    **Valutazione suggerita.** Applicazione e container (20%), controlli nella pipeline (35%), firma e protezione della pipeline (20%), dimostrazione e relazione (25%).

## !Soluzioni degli esercizi di teoria

1. IaaS: gli aggiornamenti del sistema operativo e la configurazione degli accessi sono del cliente; il backup dei dati è del cliente, che può usare i servizi del fornitore. SaaS: gli aggiornamenti sono del fornitore; la configurazione degli accessi (utenti, MFA, condivisioni) resta del cliente; il backup dei dati è formalmente del cliente, che spesso deve provvedere con strumenti propri o di terzi, perché il fornitore garantisce la disponibilità del servizio, non il ripristino di dati cancellati per errore o da un attaccante.
2. Un firewall applicativo configurato male permise una richiesta SSRF verso il servizio dei metadati, che consegnò le credenziali temporanee del ruolo della macchina; il ruolo aveva permessi di lettura ben oltre il necessario su molti contenitori di dati. Si sarebbe interrotta con la versione del servizio dei metadati che richiede un token di sessione, non raggiungibile con una semplice SSRF, e con permessi minimi per il ruolo.
3. Perché valgono finché qualcuno non le revoca, e si copiano facilmente in file, repository, portatili e messaggi; chiunque le trovi agisce con quei permessi. La macchina virtuale riceve un ruolo e ottiene credenziali temporanee dal servizio dei metadati; la pipeline dimostra la propria identità con un token OpenID Connect firmato dalla piattaforma di CI e lo scambia con credenziali temporanee del cloud.
4. No in entrambi i casi. La cancellazione non è permessa da nessuna istruzione (deny implicito) ed è inoltre colpita dal deny esplicito su `s3:*` per la cartella riservata. La lettura sarebbe permessa dalla prima istruzione, ma il deny esplicito sulla cartella riservata prevale su qualsiasi permesso.
5. Contenitori di file pubblici; porte di amministrazione (SSH, RDP, database) aperte a tutto Internet; dati o dischi non cifrati; istantanee condivise pubblicamente; registrazione delle API disattivata; account principale senza MFA; chiavi di accesso vecchie e inutilizzate. Si trovano con gli strumenti CSPM, con i controlli dei fornitori e con l'analisi dei file IaC prima del rilascio.
6. Perché tutti i container di un nodo condividono lo stesso kernel, una grande superficie d'attacco: un suo difetto permette di uscire dal container. Una macchina virtuale è separata da un hypervisor molto più piccolo, aiutato dall'hardware. Le sandbox come gVisor e le micro-VM come Firecracker e Kata Containers danno ai container un confine paragonabile a quello di una macchina virtuale.
7. Un container privilegiato ha accesso a tutti i dispositivi del nodo e a quasi tutte le capability, e può per esempio montare il disco dell'host; con il file system del nodo montato può modificare i file di sistema, le chiavi SSH, i servizi o i file di configurazione del motore dei container. In entrambi i casi un processo nel container può prendere il controllo del nodo.
8. No: ogni istruzione del Dockerfile crea uno strato, e lo strato in cui il file è stato copiato resta nell'immagine; chiunque possa scaricare l'immagine lo può estrarre. Bisogna non copiare mai il segreto (usando i *secret mount* della build), costruire l'immagine in più stadi e, se il segreto è già finito in un'immagine distribuita, revocarlo.
9. Per impostazione predefinita sono solo codificati in Base64 e conservati in chiaro nella base di dati del cluster, leggibili da chi ha accesso a essa o ai permessi RBAC per leggerli. Servono la cifratura a riposo, possibilmente con chiavi in un KMS, permessi RBAC minimi sui Secret e, meglio ancora, un gestore di segreti esterno che li consegni ai pod al momento dell'uso.
10. Anticipare i controlli di sicurezza alle prime fasi dello sviluppo, dove i difetti costano meno da correggere. Troppi controlli bloccanti, soprattutto se imprecisi, rallentano il lavoro, producono falsi positivi e spingono gli sviluppatori a disattivarli o aggirarli: conviene bloccare solo i problemi gravi e certi.
11. Le pipeline usavano l'azione indicando un'etichetta, che l'attaccante spostò su un commit malevolo; l'azione aveva accesso ai segreti e ai registri delle esecuzioni, in molti casi pubblici. L'avrebbero limitato il fissaggio delle azioni all'impronta di un commit verificato e l'uso di credenziali temporanee e permessi minimi, così che i segreti esposti fossero pochi e di breve durata.
12. Revocare subito la chiave e crearne una nuova; aggiornare i sistemi che la usano; esaminare i registri delle API per vedere se e come è stata usata nell'ultima ora, e intervenire su eventuali risorse create; capire come è successo e aggiungere un controllo preventivo (hook pre-commit, protezione dell'invio); solo dopo, eventualmente, ripulire la storia del repository.
13. SolarWinds: il sistema di build del produttore; l'avrebbero fermato build isolate e riproducibili, verificabili in modo indipendente. xz: il repository sorgente, attraverso un manutentore fidato; l'hanno rilevato un'anomalia di prestazioni e lo studio del codice; avrebbero aiutato la revisione di più persone e il confronto tra i file distribuiti e il sorgente nel repository, che non coincidevano. Shai-Hulud: i token degli sviluppatori e i registri dei pacchetti; l'avrebbero limitato token a breve durata, l'autenticazione forte per la pubblicazione, la pubblicazione solo da pipeline con provenienza attestata e l'aggiornamento non automatico delle dipendenze appena pubblicate.
14. L'SBOM elenca i componenti di un prodotto: risponde a "che cosa contiene?". L'attestazione di provenienza descrive come e da quale codice un artefatto è stato costruito: risponde a "da dove viene?". La firma Sigstore lega l'artefatto all'identità di chi lo ha prodotto, con una registrazione pubblica: risponde a "chi l'ha prodotto, ed è integro?".

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 18 ore: responsabilità condivisa, IAM e configurazioni (5 ore), container e Kubernetes (4 ore), DevSecOps e segreti (4 ore), catena di fornitura (3 ore), più il laboratorio e il progetto.
    - **Prerequisiti**: il cloud e i container del capitolo 10, git e le pipeline del capitolo 39 (che può essere anticipato in parte), le identità del capitolo 28, la sicurezza applicativa del capitolo 30.
    - **Account didattici**: i grandi fornitori offrono crediti gratuiti per scuole e università; usare sempre account dedicati, con limiti di spesa e allarmi di costo, e chiudere le risorse a fine lezione. In alternativa si lavora in locale con kind o k3d per Kubernetes e LocalStack per simulare i servizi cloud.
    - **Casi reali**: i rapporti pubblici sui casi Capital One, SolarWinds e xz sono ottimi da leggere in classe; il caso xz in particolare apre una discussione sulla sostenibilità dell'open source e sul fattore umano.
    - **Un segreto in diretta**: mostrare, con una chiave di prova creata e revocata per l'occasione, quanto velocemente gli strumenti automatici la trovano su un repository pubblico colpisce più di qualsiasi spiegazione; farlo solo con chiavi prive di permessi.
    - **Errori comuni**: credere che il cloud sia sicuro "per definizione"; considerare la cancellazione di un segreto dal codice una correzione; usare l'etichetta `latest`; pensare che un container sia una macchina virtuale; ignorare le dipendenze transitive.
    - **Verifica**: esercizi 1, 3, 5, 8, 9 e 12 per lo scritto; 2, 4, 6, 7, 10, 11, 13 e 14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- Cloud Security Alliance, *Security Guidance for Critical Areas of Focus in Cloud Computing*, e i benchmark del CIS per i principali fornitori cloud.
- NSA e CISA, *Kubernetes Hardening Guide*, e la documentazione ufficiale sui *Pod Security Standards* (kubernetes.io).
- L. Rice, *Container Security*, 2ª edizione, O'Reilly, sull'isolamento dei container dal kernel in su.
- OpenSSF, documentazione di SLSA (slsa.dev), Scorecard e Sigstore (sigstore.dev); OWASP, *CycloneDX* e *Software Component Verification Standard*.

