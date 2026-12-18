<p class="lead">La maggior parte dei computer del mondo non ha uno schermo né una tastiera: sono i microcontrollori dentro le lavatrici, le automobili, i contatori elettrici, le telecamere, i dispositivi medici, e i controllori che fanno funzionare centrali elettriche, acquedotti e fabbriche. In questi sistemi un attacco non ruba soltanto dati: può spegnere il riscaldamento di una città, fermare una linea di produzione o mettere in pericolo delle persone. Questo capitolo affronta la sicurezza dei sistemi embedded, con le loro risorse limitate e la loro vita lunghissima, quella dell'Internet delle cose, con i suoi problemi ricorrenti e le nuove regole europee, e quella dei sistemi di controllo industriale, dove le priorità della sicurezza informatica si rovesciano e la disponibilità e l'incolumità vengono prima di tutto.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - descrivere le caratteristiche dei sistemi embedded che ne condizionano la sicurezza, compresa la superficie d'attacco fisica;
    - spiegare l'avvio sicuro, gli aggiornamenti firmati e la protezione dal ritorno a versioni vecchie;
    - riconoscere i problemi ricorrenti dei dispositivi IoT e conoscere le norme che li affrontano;
    - descrivere i componenti di un sistema di controllo industriale e le differenze tra IT e OT;
    - spiegare perché i protocolli industriali tradizionali sono insicuri e come si proteggono;
    - progettare una segmentazione secondo il modello Purdue e la IEC 62443, e distinguere safety e security.

## I sistemi embedded

### Computer nascosti

Un **sistema embedded** è un computer progettato per svolgere una funzione specifica all'interno di un dispositivo più grande. Il suo cuore è spesso un **microcontrollore** (capitolo 1): un solo chip con processore, poche centinaia di kilobyte di memoria flash, qualche decina di kilobyte di RAM e periferiche per sensori e attuatori, come le famiglie STM32, ESP32 o quelle usate nelle schede Arduino. I sistemi più complessi, come i router o le telecamere, usano invece un **SoC** (*System on Chip*) con un sistema operativo Linux. Tra i due estremi si trovano i sistemi operativi in tempo reale come FreeRTOS e Zephyr, e i programmi che girano direttamente sull'hardware senza sistema operativo (*bare metal*).

Queste caratteristiche hanno conseguenze dirette sulla sicurezza. Molti microcontrollori non hanno un'unità di gestione della memoria che separi i processi (capitolo 2), quindi un solo errore di memoria (capitolo 31) compromette l'intero dispositivo. Le risorse limitate rendono costose la crittografia e i controlli, anche se oggi molti chip hanno acceleratori crittografici in hardware. Il software è quasi sempre scritto in C e C++. E soprattutto i dispositivi **vivono a lungo**: un contatore elettrico o un controllore industriale resta in servizio quindici o vent'anni, molto più a lungo del supporto del suo software, e spesso senza che nessuno lo aggiorni mai.

### La superficie d'attacco fisica

Chi ha in mano un dispositivo dispone di possibilità di attacco che non esistono per un server in un data center. Sulle schede si trovano spesso le porte di **debug** usate in fabbrica, come le seriali UART e le interfacce JTAG e SWD, che a volte offrono una shell da amministratore o permettono di leggere e scrivere tutta la memoria. Il chip di **memoria flash** si può dissaldare e leggere con un programmatore, estraendone il firmware con le sue password e chiavi. Tecniche più sofisticate misurano il consumo di corrente o le emissioni elettromagnetiche durante le operazioni crittografiche per ricavarne le chiavi (**canali laterali**, capitolo 27), o provocano errori di calcolo con brevi variazioni dell'alimentazione o del clock (**fault injection**) per saltare un controllo.

Le difese partono dalla produzione: disattivare o proteggere con autenticazione le porte di debug prima della vendita, attivare la **protezione della lettura** della flash che i microcontrollori offrono, non usare mai credenziali o chiavi uguali per tutti i dispositivi di un modello, conservare le chiavi in un **elemento sicuro** o in un TPM (capitolo 28), chip progettati per resistere agli attacchi fisici, e usare le aree isolate del processore, come ARM TrustZone, per il codice più delicato. L'obiettivo realistico non è rendere impossibile l'attacco a un singolo dispositivo, ma fare in modo che compromettere un esemplare non insegni nulla di utile per attaccare tutti gli altri.

### Avvio sicuro e aggiornamenti

Due meccanismi sono la base della sicurezza di qualsiasi dispositivo. L'**avvio sicuro** (*secure boot*) costruisce una catena di fiducia: un piccolo programma nella ROM del chip, che non può essere modificato, contiene o legge da una memoria scrivibile una sola volta la chiave pubblica del produttore, e avvia il bootloader solo se la sua firma è valida; il bootloader fa lo stesso con il firmware, e così via. Un firmware modificato da un attaccante, o da un utente curioso, semplicemente non parte.

<figure>
<img src="fig/c37_avvio.svg" alt="">
<figcaption>Figura – La catena di fiducia dell'avvio sicuro. La radice è una chiave pubblica scritta in una memoria che non si può modificare.</figcaption>
</figure>

Il secondo meccanismo sono gli **aggiornamenti sicuri**. Un dispositivo che non si può aggiornare resta vulnerabile per sempre, ma un meccanismo di aggiornamento mal fatto è a sua volta una porta d'ingresso: se il dispositivo accetta qualsiasi firmware, un attaccante può installarvi il proprio. Un aggiornamento sicuro verifica la **firma** del produttore su un manifesto che descrive l'immagine, l'**integrità** dell'immagine con la sua impronta, la **compatibilità** con il modello e la **versione**, rifiutando quelle più vecchie di quella installata (*anti-rollback*): senza quest'ultimo controllo, un attaccante potrebbe reinstallare una versione firmata ma vulnerabile. Il contatore della versione minima si conserva in una memoria che può solo crescere, come i fusibili elettronici del chip. I dispositivi più robusti hanno due partizioni (**A/B**): l'aggiornamento si scrive in quella inattiva e, se il nuovo firmware non si avvia correttamente, il dispositivo torna automaticamente al precedente, così che un aggiornamento interrotto da un calo di tensione non lo renda inutilizzabile. Il laboratorio realizza la verifica in Python con firme Ed25519.

Accanto ai meccanismi tecnici conta una scelta organizzativa: il **periodo di supporto**. Il produttore deve dichiarare per quanti anni pubblicherà aggiornamenti di sicurezza, e chi acquista deve tenerne conto come del prezzo. Un dispositivo che arriva alla **fine del supporto** non smette di funzionare, ma da quel momento ogni nuova vulnerabilità resta aperta per sempre: va sostituito, oppure isolato in una rete da cui non possa raggiungere né essere raggiunto da nulla di importante. Il Cyber Resilience Act, descritto più avanti, rende questa dichiarazione obbligatoria e fissa in cinque anni il periodo minimo di supporto per la maggior parte dei prodotti.

## L'Internet delle cose

### Dal sensore al cloud

L'**Internet delle cose** (IoT) collega a Internet oggetti di ogni tipo: elettrodomestici, telecamere, serrature, lampadine, sensori agricoli e industriali, dispositivi medici indossabili. Un sistema IoT tipico ha più anelli: il **dispositivo**, che comunica a breve distanza con protocolli a basso consumo come Bluetooth Low Energy, Zigbee e Thread o a lunga distanza con LoRaWAN e NB-IoT (capitolo 9); un **gateway** che traduce verso IP; un servizio **cloud** che raccoglie i dati, spesso attraverso un intermediario di messaggi **MQTT** (capitolo 8), e offre le API; infine l'**app** con cui l'utente controlla tutto.

### I problemi ricorrenti

Nel 2016 la botnet **Mirai** dimostrò che cosa succede quando milioni di dispositivi sono progettati male: provava su Internet una sessantina di coppie di nome utente e password predefinite, come `admin/admin`, su telecamere e videoregistratori, e arrivò a controllare circa 600.000 dispositivi, con cui lanciò attacchi DDoS da record, tra cui quello che bloccò per ore il fornitore DNS Dyn e con esso molti grandi siti. Il suo codice, pubblicato, ha dato origine a innumerevoli varianti ancora attive, comprese le botnet da decine di terabit al secondo del 2025 (capitolo 29).

<figure>
<img src="fig/c37_iot.svg" alt="">
<figcaption>Figura – Gli anelli di un sistema IoT, con i punti deboli più frequenti. Un attaccante sceglie il più fragile, che spesso non è il dispositivo ma il servizio cloud o l'app.</figcaption>
</figure>

I problemi si ripetono da anni con poche varianti: **password predefinite** uguali per tutti i dispositivi; servizi di amministrazione come Telnet esposti su Internet; comunicazioni **senza cifratura**; firmware **mai aggiornato**, a volte perché il produttore non pubblica correzioni o è fallito; API del servizio cloud che permettono di accedere ai dispositivi di altri utenti cambiando un numero nella richiesta (capitolo 30); dati personali, come le immagini delle telecamere, raccolti senza le necessarie garanzie. In casa e in azienda, i dispositivi IoT vanno quindi messi in una **rete separata** (capitolo 9), senza accesso alla rete principale, con le password cambiate al primo avvio e gli aggiornamenti automatici attivi.

### Le nuove regole

Dopo anni di raccomandazioni, i legislatori sono intervenuti. La norma europea **ETSI EN 303 645**, del 2020, fissa tredici requisiti di base per i dispositivi IoT di consumo: niente password predefinite universali, una politica di divulgazione delle vulnerabilità, aggiornamenti di sicurezza per un periodo dichiarato, archiviazione sicura dei dati, comunicazioni cifrate, superficie d'attacco ridotta. Nel Regno Unito una legge del 2024 vieta la vendita di dispositivi con password predefinite universali. Nell'Unione Europea, dal 1° agosto 2025, i dispositivi radio connessi a Internet devono rispettare i requisiti di sicurezza della **direttiva sulle apparecchiature radio** (RED), verificati con le norme armonizzate EN 18031, e dal dicembre 2027 il **Cyber Resilience Act** (capitoli 31 e 38) estenderà requisiti più ampi a quasi tutti i prodotti con elementi digitali, imponendo sicurezza fin dalla progettazione, gestione delle vulnerabilità e aggiornamenti per tutto il periodo di supporto. Lo standard **Matter**, adottato dai principali produttori per la domotica, prevede inoltre che ogni dispositivo abbia un certificato che ne attesti l'origine, verificato durante l'installazione.

## I sistemi di controllo industriale

### OT e IT

Con **OT** (*Operational Technology*) si indicano i sistemi che sorvegliano e comandano processi fisici: la distribuzione dell'energia elettrica e del gas, il trattamento delle acque, le linee di produzione, i sistemi ferroviari, gli impianti degli edifici. I loro componenti principali sono i **PLC** (*Programmable Logic Controller*), computer industriali robusti che leggono i sensori ed eseguono in un ciclo continuo la logica di controllo; le **RTU**, unità remote usate negli impianti distribuiti come gli acquedotti; i **sistemi di controllo distribuito** (DCS) dei grandi impianti di processo; i sistemi **SCADA** e le **HMI**, le interfacce con cui gli operatori osservano e comandano l'impianto; lo **storico** (*historian*), una base di dati delle misure nel tempo; e i **sistemi strumentati di sicurezza** (SIS), controllori indipendenti che portano l'impianto in uno stato sicuro quando qualcosa va storto.

Le priorità dell'OT sono diverse da quelle dell'IT, e chi porta in un impianto le abitudini degli uffici può fare danni.

| Aspetto | IT | OT |
|---|---|---|
| priorità | riservatezza, integrità, disponibilità | incolumità, disponibilità, integrità, poi riservatezza |
| conseguenze di un attacco | dati rubati o cifrati | danni fisici, ambientali, alle persone |
| vita dei sistemi | 3–5 anni | 15–30 anni |
| aggiornamenti | mensili, automatici | rari, in fermi programmati, da certificare con il fornitore |
| riavvii e interruzioni | accettabili | spesso impossibili senza fermare la produzione |
| scansioni attive | normali | possono bloccare apparati fragili |
| antivirus e agenti | ovunque | spesso non supportati dal fornitore |

### Protocolli senza difese

I protocolli industriali sono nati quando gli impianti erano isolati, e si fidano di chiunque parli loro. **Modbus**, del 1979 e ancora diffusissimo, non ha né autenticazione né cifratura: qualsiasi dispositivo che raggiunga un PLC sulla porta TCP 502 può leggerne i valori e scriverne i registri, come mostra il laboratorio. Lo stesso vale per molte implementazioni di DNP3, usato nelle reti elettriche e idriche, di Profinet ed EtherNet/IP nelle fabbriche, di IEC 61850 nelle sottostazioni. I protocolli più recenti, come **OPC UA**, prevedono autenticazione, firme e cifratura, e le estensioni sicure di quelli vecchi, come DNP3 Secure Authentication e Modbus/TCP Security, esistono; ma la loro diffusione negli impianti richiede anni, perché i dispositivi installati non si cambiano facilmente. Nel frattempo la difesa deve stare nella **rete**: separare le zone, permettere solo i flussi necessari e, dove serve, ispezionare i comandi con firewall che comprendono i protocolli industriali, come fa il filtro del laboratorio.

### Attacchi che hanno fatto la storia

Pochi casi hanno mostrato con chiarezza che cosa può accadere.

- **Stuxnet** (scoperto nel 2010), attribuito a Stati Uniti e Israele, colpì l'impianto iraniano di arricchimento dell'uranio di Natanz: modificava la logica dei PLC per alterare la velocità delle centrifughe fino a danneggiarle, mentre mostrava agli operatori valori normali. È il primo caso noto di arma informatica con effetti fisici.
- Nel dicembre **2015** un attacco attribuito a un gruppo dei servizi militari russi tolse la corrente a circa 225.000 utenti in Ucraina, aprendo da remoto gli interruttori delle sottostazioni con gli stessi strumenti degli operatori; nel 2016 il malware **Industroyer** ripeté l'attacco parlando direttamente i protocolli delle reti elettriche.
- **Triton** (2017) colpì il sistema strumentato di sicurezza di un impianto petrolchimico in Arabia Saudita: per la prima volta un attacco mirava al sistema che protegge le persone, e solo un errore degli attaccanti fermò l'impianto prima di conseguenze peggiori.
- Nel **2021** il ransomware che colpì i sistemi IT di **Colonial Pipeline**, il principale oleodotto della costa orientale statunitense, portò l'azienda a fermare per precauzione anche l'oleodotto, causando carenze di carburante: la separazione tra IT e OT non era sufficiente a garantire che la seconda potesse lavorare senza la prima.
- Nel novembre **2023** attaccanti filo-iraniani presero il controllo di PLC di un produttore israeliano esposti su Internet con la **password predefinita**, tra cui quello di un acquedotto in Pennsylvania.
- Nel gennaio **2024** il malware **FrostyGoop**, analizzato dalla società Dragos, inviò comandi Modbus ai controllori del teleriscaldamento di Leopoli, in Ucraina, lasciando senza riscaldamento oltre 600 condomini per due giorni, in pieno inverno.

Le agenzie occidentali hanno inoltre denunciato, nel 2023 e nel 2024, la presenza silenziosa di gruppi sponsorizzati da Stati, come **Volt Typhoon**, nelle reti di infrastrutture critiche: non per sottrarre dati, ma per prepararsi a interromperle in caso di conflitto.

## Difendere gli impianti

### Zone e condotti

Il riferimento per l'architettura delle reti industriali è il **modello Purdue**, che divide i sistemi in livelli: dal processo fisico (livello 0) ai controllori (1), alla supervisione (2), alla gestione delle operazioni (3), fino alla rete aziendale (4 e 5). Tra la rete aziendale e quella industriale si interpone una **DMZ industriale** (livello 3,5), dove si trovano i soli sistemi che devono parlare con entrambe, come lo storico e i server per gli aggiornamenti e l'accesso remoto.

<figure>
<img src="fig/c37_purdue.svg" alt="">
<figcaption>Figura – Il modello Purdue con la DMZ industriale. Nessun flusso dovrebbe attraversare la DMZ senza fermarsi: gli uffici parlano con lo storico, lo storico con l'impianto, mai gli uffici con l'impianto.</figcaption>
</figure>

La famiglia di norme **IEC 62443**, lo standard internazionale per la sicurezza dei sistemi di automazione industriale, generalizza l'idea con le **zone**, gruppi di sistemi con le stesse esigenze di sicurezza, e i **condotti**, i canali di comunicazione tra le zone, ciascuno con i suoi controlli. A ogni zona si assegna un **livello di sicurezza** obiettivo, da SL 1 (protezione da errori involontari) a SL 4 (protezione da attaccanti con risorse statali), che determina i requisiti per i sistemi e i componenti. Dove serve la massima garanzia, i flussi verso l'esterno passano per **gateway unidirezionali** (*diodi di dati*), dispositivi che per costruzione fisica lasciano passare i dati in una sola direzione: lo storico aziendale può ricevere le misure, ma nessun comando può tornare indietro. Il laboratorio costruisce una piccola segmentazione con tre zone e due soli condotti.

### Vedere, aggiornare, accedere

In un impianto la sicurezza comincia dall'**inventario**: molte organizzazioni non sanno con precisione quali PLC, con quale firmware, sono collegati alle loro reti. Gli strumenti di monitoraggio specifici per l'OT, come quelli di Nozomi Networks, Claroty e Dragos o i progetti open source basati su Zeek, costruiscono l'inventario **passivamente**, ascoltando il traffico da una porta di mirroring senza inviare nulla agli apparati, e segnalano le anomalie: un nuovo dispositivo, un comando di scrittura da una postazione che di solito legge soltanto, un caricamento di logica in un PLC fuori dagli orari di manutenzione.

Gli **aggiornamenti** si pianificano con il fornitore e nei fermi programmati, dopo prove in un ambiente di collaudo; quando non è possibile aggiornare, si applicano **controlli compensativi**, come la segmentazione più stretta o l'ispezione dei comandi, e si documenta il rischio accettato. L'**accesso remoto** dei fornitori e dei tecnici, indispensabile per la manutenzione, è uno dei vettori d'ingresso più comuni: deve passare per un unico punto nella DMZ, con autenticazione a più fattori, account nominativi, autorizzazione per il tempo strettamente necessario e registrazione delle sessioni, mai con modem o strumenti di controllo remoto installati direttamente sulle macchine dell'impianto. Infine vanno conservate copie aggiornate della **logica dei PLC** e delle configurazioni, per poter ricostruire l'impianto dopo un incidente.

### Safety e security

In italiano una sola parola, sicurezza, traduce due concetti che nell'industria sono distinti: la **safety**, la protezione delle persone e dell'ambiente dai guasti e dagli errori, e la **security**, la protezione dagli attacchi intenzionali. Le due discipline hanno storie e norme diverse (per la safety la IEC 61508 e, nell'industria di processo, la IEC 61511), ma oggi non si possono più separare: un attacco può causare esattamente gli eventi da cui la safety deve proteggere, come ha mostrato Triton. Le difese che vengono dalla safety restano preziose anche contro gli attacchi: i **sistemi di sicurezza indipendenti** dal controllo, con reti proprie; i **limiti fisici** e meccanici, come le valvole di sovrapressione, che nessun software può scavalcare; la **ridondanza** e il confronto tra sensori diversi; il passaggio a uno **stato sicuro** in caso di dati mancanti o incoerenti, come nel laboratorio in C; la capacità degli operatori di condurre l'impianto in **manuale**. Un principio guida la progettazione: un impianto ben fatto deve poter fallire in sicurezza anche quando il software che lo controlla mente.

Sul piano normativo, gli operatori di energia, acqua, trasporti, sanità e manifattura rientrano tra i soggetti della direttiva **NIS2** (capitolo 38), la direttiva europea sulla resilienza delle entità critiche aggiunge requisiti sulla continuità dei servizi essenziali, e in Italia i sistemi più importanti per la sicurezza nazionale fanno parte del **Perimetro di sicurezza nazionale cibernetica**, con obblighi specifici di notifica e di verifica delle forniture.

## !Riepilogo

- I sistemi embedded hanno risorse limitate, spesso nessuna separazione della memoria, software in C e una vita di decenni; la sicurezza va progettata per l'intera durata del dispositivo.
- Chi ha il dispositivo in mano può usare porte di debug, leggere la flash, misurare canali laterali e iniettare guasti: si proteggono debug e memoria, si usano elementi sicuri e mai segreti uguali per tutti gli esemplari.
- L'avvio sicuro costruisce una catena di fiducia a partire da una chiave non modificabile; gli aggiornamenti sicuri verificano firma, integrità, compatibilità e versione, con partizioni A/B per non bloccare il dispositivo.
- I dispositivi IoT soffrono di problemi ricorrenti (password predefinite, servizi esposti, assenza di cifratura e di aggiornamenti, API deboli), sfruttati da botnet come Mirai; ETSI EN 303 645, la direttiva RED dal 2025 e il Cyber Resilience Act dal 2027 li rendono requisiti di legge.
- Nell'OT contano prima incolumità e disponibilità; i sistemi vivono decenni, si aggiornano raramente e possono essere disturbati da una semplice scansione.
- I protocolli industriali tradizionali come Modbus non hanno autenticazione: chi raggiunge un PLC può comandarlo, e la difesa sta nella rete e nell'ispezione dei comandi.
- Stuxnet, gli attacchi alla rete elettrica ucraina, Triton, Colonial Pipeline e FrostyGoop mostrano conseguenze fisiche reali degli attacchi.
- Le difese sono la segmentazione secondo Purdue e IEC 62443 (zone, condotti, livelli di sicurezza, diodi di dati), l'inventario e il monitoraggio passivi, l'accesso remoto controllato e l'integrazione tra safety e security.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Elenca quattro caratteristiche dei sistemi embedded che ne rendono più difficile la sicurezza rispetto a un server, e per ciascuna una contromisura.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>2.</b> Perché la password di amministrazione di un modello di router non deve essere la stessa in tutti gli esemplari, nemmeno se è lunga e casuale?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Descrivi la catena di fiducia dell'avvio sicuro. Perché la radice deve trovarsi in una memoria non modificabile?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Che cosa verifica un dispositivo prima di installare un aggiornamento? Descrivi un attacco possibile se manca il controllo anti-rollback.</p>
<p class="esercizio"><span class="liv">◆</span> <b>5.</b> Quali erano le debolezze sfruttate da Mirai? Quali requisiti della norma ETSI EN 303 645 le avrebbero evitate?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Un'azienda vuole collegare cento sensori IoT alla propria rete. Proponi un'architettura di rete e le regole per la scelta dei prodotti.</p>
<p class="esercizio"><span class="liv">◆</span> <b>7.</b> Spiega le differenze di priorità tra IT e OT, e perché una scansione delle vulnerabilità di routine può essere pericolosa in un impianto.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Perché Modbus è insicuro "per progetto"? Quali soluzioni esistono a breve e a lungo termine?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Che cosa ha reso Stuxnet così difficile da scoprire per gli operatori? Quale lezione ne deriva per la progettazione dei sistemi di controllo?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Perché il caso di Colonial Pipeline è citato come esempio di dipendenza tra IT e OT, anche se il ransomware non ha colpito l'oleodotto?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Descrivi il modello Purdue e il ruolo della DMZ industriale. Quali flussi dovrebbero esistere tra gli uffici, lo storico e i PLC?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Che cosa sono zone, condotti e livelli di sicurezza nella IEC 62443? Quando conviene un gateway unidirezionale?</p>
<p class="esercizio"><span class="liv">◆</span> <b>13.</b> Come deve essere organizzato l'accesso remoto di un fornitore che fa manutenzione a un PLC?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> Distingui safety e security, e spiega perché un controllore che confronta due sensori e va in stato sicuro protegge anche da alcuni attacchi.</p>

## !Laboratorio di programmazione

I laboratori richiedono Python 3 con il pacchetto `cryptography`, GCC e, per la segmentazione, Linux con i privilegi di amministratore e nftables. Nessun impianto reale è coinvolto: il PLC è un programma che risponde al protocollo Modbus, e le zone sono spazi dei nomi di rete. Non si devono mai inviare comandi Modbus a dispositivi reali senza l'autorizzazione e la presenza del responsabile dell'impianto.

### Modbus senza autenticazione, e un filtro che lo protegge

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Scrivi un PLC simulato che risponda alle richieste Modbus/TCP di lettura e scrittura dei registri, e un filtro che si interponga tra la rete e il PLC: letture permesse a tutti, scritture solo dalla stazione di ingegneria e solo entro i limiti di processo.</p>

Il PLC conserva due registri: la temperatura impostata di un processo e la pressione massima. Il filtro analizza ogni richiesta, cioè il codice della funzione, l'indirizzo e il valore, prima di inoltrarla; quando la blocca risponde con un'**eccezione** Modbus, come farebbe un dispositivo vero. Gli indirizzi di origine diversi si ottengono collegandosi da indirizzi diversi della rete di loopback, `127.0.0.0/8`.

```python
"""modbus.py - un PLC simulato che parla Modbus/TCP, e un filtro che ispeziona
i comandi prima di inoltrarli: nessuna autenticazione nel protocollo, quindi la
difesa deve stare nella rete."""
import asyncio
import struct

REGISTRI = {0: 60, 1: 120}          # 0: temperatura impostata (°C), 1: pressione max
INGEGNERIA = "127.0.0.20"            # l'unica postazione che può scrivere
LIMITI = {0: (40, 80), 1: (100, 150)}


def risposta_errore(trans, unita, funzione, codice):
    return struct.pack(">HHHBBB", trans, 0, 3, unita, funzione | 0x80, codice)


async def plc(lettore, scrittore):
    """il PLC: esegue qualsiasi richiesta ben formata, da chiunque arrivi"""
    while richiesta := await lettore.read(260):
        trans, _, _, unita, funz, ind, val = struct.unpack(">HHHBBHH", richiesta[:12])
        if funz == 3:                                  # lettura di registri
            dati = [REGISTRI.get(ind + k, 0) for k in range(val)]
            corpo = struct.pack(f">BB{val}H", funz, 2 * val, *dati)
        elif funz == 6:                                # scrittura di un registro
            REGISTRI[ind] = val
            corpo = richiesta[7:12]
        else:
            scrittore.write(risposta_errore(trans, unita, funz, 1))
            continue
        scrittore.write(struct.pack(">HHHB", trans, 0, len(corpo) + 1, unita) + corpo)
        await scrittore.drain()


async def filtro(lettore, scrittore):
    """il filtro: letture a tutti, scritture solo dall'ingegneria e nei limiti"""
    origine = scrittore.get_extra_info("peername")[0]
    a_plc, da_plc = None, None
    while richiesta := await lettore.read(260):
        trans, _, _, unita, funz, ind, val = struct.unpack(">HHHBBHH", richiesta[:12])
        motivo = None
        if funz not in (3, 6):
            motivo, codice = "funzione non ammessa", 1
        elif funz == 6 and origine != INGEGNERIA:
            motivo, codice = "scrittura da postazione non autorizzata", 1
        elif funz == 6 and not LIMITI[ind][0] <= val <= LIMITI[ind][1]:
            motivo, codice = f"valore {val} fuori dai limiti {LIMITI[ind]}", 3
        if motivo:
            print(f"   [filtro] bloccato da {origine}: {motivo}")
            scrittore.write(risposta_errore(trans, unita, funz, codice))
            continue
        if a_plc is None:
            da_plc, a_plc = await asyncio.open_connection("127.0.0.1", 15021)
        a_plc.write(richiesta)
        scrittore.write(await da_plc.read(260))


async def comando(porta, origine, funz, ind, val, trans=1):
    lettore, scrittore = await asyncio.open_connection(
        "127.0.0.1", porta, local_addr=(origine, 0))
    scrittore.write(struct.pack(">HHHBBHH", trans, 0, 6, 1, funz, ind, val))
    risposta = await lettore.read(260)
    scrittore.close()
    if risposta[7] & 0x80:
        return f"eccezione Modbus {risposta[8]}"
    if funz == 3:
        return f"registri {list(struct.unpack(f'>{val}H', risposta[9:9 + 2 * val]))}"
    return f"scritto {struct.unpack('>H', risposta[10:12])[0]} nel registro {ind}"


async def main():
    await asyncio.start_server(plc, "127.0.0.1", 15021)
    await asyncio.start_server(filtro, "127.0.0.1", 15020)
    prove = [("diretta al PLC", 15021, "127.0.0.66", 6, 0, 95),
             ("diretta al PLC", 15021, "127.0.0.1", 3, 0, 2),
             ("ripristino", 15021, "127.0.0.20", 6, 0, 60),
             ("HMI via filtro", 15020, "127.0.0.10", 3, 0, 2),
             ("ignoto via filtro", 15020, "127.0.0.66", 6, 0, 95),
             ("ingegneria via filtro", 15020, "127.0.0.20", 6, 0, 95),
             ("ingegneria via filtro", 15020, "127.0.0.20", 6, 0, 70)]
    for nome, porta, origine, funz, ind, val in prove:
        tipo = "lettura" if funz == 3 else f"scrittura {val}"
        esito = await comando(porta, origine, funz, ind, val)
        print(f"{nome:22} {origine:11} {tipo:13} -> {esito}")

asyncio.run(main())
```

```text
diretta al PLC         127.0.0.66  scrittura 95  -> scritto 95 nel registro 0
diretta al PLC         127.0.0.1   lettura       -> registri [95, 120]
ripristino             127.0.0.20  scrittura 60  -> scritto 60 nel registro 0
HMI via filtro         127.0.0.10  lettura       -> registri [60, 120]
   [filtro] bloccato da 127.0.0.66: scrittura da postazione non autorizzata
ignoto via filtro      127.0.0.66  scrittura 95  -> eccezione Modbus 1
   [filtro] bloccato da 127.0.0.20: valore 95 fuori dai limiti (40, 80)
ingegneria via filtro  127.0.0.20  scrittura 95  -> eccezione Modbus 3
ingegneria via filtro  127.0.0.20  scrittura 70  -> scritto 70 nel registro 0
```

La prima riga è il cuore del problema: un computer qualsiasi della rete scrive 95 °C nel registro della temperatura, e il PLC esegue senza obiezioni, perché il protocollo non prevede alcun modo di sapere chi sta parlando. Attraverso il filtro, invece, la stessa richiesta riceve l'eccezione 1 (*funzione non ammessa*); e persino la stazione di ingegneria, che può scrivere, riceve l'eccezione 3 (*valore non valido*) quando chiede un valore fuori dai limiti di processo, che potrebbe essere un errore di battitura o il comando di qualcuno che ne ha preso il controllo. È la logica dei firewall industriali con ispezione approfondita dei protocolli. Si noti che il filtro protegge solo se è l'**unico** percorso verso il PLC: per questo va abbinato alla segmentazione del terzo laboratorio. Estensioni: aggiungere le funzioni di lettura e scrittura delle bobine (codici 1 e 5); registrare ogni scrittura con ora, origine, vecchio e nuovo valore; limitare anche la **velocità** di variazione, rifiutando un cambio di setpoint troppo grande rispetto al valore attuale.

### Un aggiornamento firmware sicuro

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Realizza la verifica di un aggiornamento firmware come la farebbe un dispositivo: firma Ed25519 del produttore su un manifesto, impronta dell'immagine, modello compatibile e contatore anti-rollback.</p>

Il produttore firma un piccolo manifesto JSON che contiene modello, versione e impronta SHA-256 dell'immagine; il dispositivo conosce solo la chiave pubblica, che nella realtà si trova nella ROM, e un contatore della versione minima. Le chiavi sono generate da valori fissi solo per rendere ripetibile il laboratorio: in produzione la chiave privata nasce e resta in un HSM.

```python
"""aggiornamento.py - verifica di un aggiornamento firmware su un dispositivo:
firma del produttore, integrità dell'immagine e protezione dal ritorno a versioni
vecchie (anti-rollback)."""
import hashlib
import json
from cryptography.exceptions import InvalidSignature
from cryptography.hazmat.primitives.asymmetric.ed25519 import Ed25519PrivateKey

# --- lato produttore: la chiave privata resta in un HSM, mai sul dispositivo ---
produttore = Ed25519PrivateKey.from_private_bytes(bytes(range(32)))  # fissa: demo
falsario = Ed25519PrivateKey.from_private_bytes(bytes(range(1, 33)))


def pubblica(immagine, versione, chiave=produttore):
    manifesto = json.dumps({"modello": "TERMO-200", "versione": versione,
                            "sha256": hashlib.sha256(immagine).hexdigest()},
                           sort_keys=True).encode()
    return {"manifesto": manifesto, "firma": chiave.sign(manifesto),
            "immagine": immagine}


# --- lato dispositivo: conosce solo la chiave pubblica, scritta nella ROM ---
CHIAVE_PUBBLICA = produttore.public_key()
contatore_versione = 7               # in una memoria che può solo crescere (OTP)


def installa(pacchetto):
    global contatore_versione
    try:
        CHIAVE_PUBBLICA.verify(pacchetto["firma"], pacchetto["manifesto"])
    except InvalidSignature:
        return "RIFIUTATO: firma non valida"
    m = json.loads(pacchetto["manifesto"])
    if m["modello"] != "TERMO-200":
        return "RIFIUTATO: firmware per un altro modello"
    if hashlib.sha256(pacchetto["immagine"]).hexdigest() != m["sha256"]:
        return "RIFIUTATO: immagine diversa da quella firmata"
    if m["versione"] <= contatore_versione:
        return (f"RIFIUTATO: versione {m['versione']} non successiva "
                f"alla {contatore_versione}")
    contatore_versione = m["versione"]
    return f"installata la versione {m['versione']}"


firmware = b"\x7fFW" + bytes(4096)
manomesso = pubblica(firmware, 8)
manomesso["immagine"] = firmware[:-1] + b"\x01"      # un byte cambiato in transito
casi = [("aggiornamento legittimo", pubblica(firmware, 8)),
        ("immagine manomessa", manomesso),
        ("firmato da un'altra chiave", pubblica(firmware, 9, falsario)),
        ("ritorno alla versione 6", pubblica(firmware, 6)),
        ("ripetizione della versione 8", pubblica(firmware, 8)),
        ("aggiornamento successivo", pubblica(firmware, 9))]
for nome, pacchetto in casi:
    print(f"{nome:30} {installa(pacchetto)}")
```

```text
aggiornamento legittimo        installata la versione 8
immagine manomessa             RIFIUTATO: immagine diversa da quella firmata
firmato da un'altra chiave     RIFIUTATO: firma non valida
ritorno alla versione 6        RIFIUTATO: versione 6 non successiva alla 8
ripetizione della versione 8   RIFIUTATO: versione 8 non successiva alla 8
aggiornamento successivo       installata la versione 9
```

Ogni caso mette alla prova un controllo diverso: un solo byte cambiato nell'immagine viene scoperto dal confronto dell'impronta, perché il manifesto firmato contiene quella dell'immagine originale; un firmware firmato con un'altra chiave, per quanto ben costruito, viene rifiutato; e il ritorno a una versione precedente, perfettamente firmata dal produttore ma magari vulnerabile, viene impedito dal contatore. Firmare il manifesto invece dell'intera immagine è la scelta degli standard per l'IoT, come il formato SUIT dell'IETF: il manifesto è piccolo e si verifica subito, prima ancora di scaricare l'immagine. Estensioni: aggiungere al manifesto una data di scadenza della firma e un numero di serie dei dispositivi a cui è destinato; simulare le partizioni A/B con il ritorno automatico alla versione precedente se il nuovo firmware non conferma l'avvio; firmare con due chiavi diverse e richiederle entrambe (soglia 2 su 2).

### Zone e condotti con nftables

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆◆</span> Costruisci con gli spazi dei nomi di rete tre zone (uffici, DMZ industriale, impianto) collegate da un router con firewall, consenti solo i due condotti previsti dal modello Purdue e verifica la matrice delle comunicazioni.</p>

Lo script crea quattro spazi dei nomi: le tre zone e il router che le collega. La politica predefinita del firewall è il rifiuto, e due sole regole aprono i condotti: dall'impianto allo storico, per inviare le misure, e dagli uffici allo storico, per consultarle. Un piccolo programma Python simula i servizi in ascolto.

```python
"""ascolta.py - un servizio minimo che accetta connessioni: ascolta.py IP PORTA..."""
import asyncio
import sys


async def main(ip, porte):
    for p in porte:
        await asyncio.start_server(lambda r, w: w.close(), ip, int(p))
    await asyncio.Event().wait()

asyncio.run(main(sys.argv[1], sys.argv[2:]))
```

```bash
#!/usr/bin/env bash
# zone.sh - segmentazione IT/DMZ/OT con un router e un firewall (modello Purdue
# e "zone e condotti" della IEC 62443), costruita con gli spazi dei nomi di rete
set -euo pipefail
cd "$(dirname "$0")"
pulisci() { for n in it dmz ot router; do ip netns del $n 2>/dev/null || true; done; }
pulisci; trap pulisci EXIT

ip netns add router
for zona in it:10.10 dmz:10.20 ot:10.30; do
  n=${zona%%:*}; rete=${zona#*:}
  ip netns add $n
  ip link add v-$n type veth peer name r-$n
  ip link set v-$n netns $n; ip link set r-$n netns router
  ip -n $n addr add $rete.0.10/24 dev v-$n; ip -n $n link set v-$n up
  ip -n $n link set lo up; ip -n $n route add default via $rete.0.1
  ip -n router addr add $rete.0.1/24 dev r-$n; ip -n router link set r-$n up
done
ip netns exec router sysctl -qw net.ipv4.ip_forward=1

# i "condotti" ammessi: tutto il resto è vietato
ip netns exec router nft -f - <<'R'
table inet condotti {
  chain inoltro {
    type filter hook forward priority 0; policy drop;
    ct state established,related accept
    ip saddr 10.30.0.10 ip daddr 10.20.0.10 tcp dport 5432 accept  # OT -> storico
    ip saddr 10.10.0.0/24 ip daddr 10.20.0.10 tcp dport 8080 accept  # IT -> storico
    log prefix "condotto-vietato " counter drop
  }
}
R
# i servizi: lo storico (historian) nella DMZ, il PLC nella zona OT
ip netns exec dmz python3 ascolta.py 10.20.0.10 5432 8080 22 &
ip netns exec ot python3 ascolta.py 10.30.0.10 502 &
ip netns exec it python3 ascolta.py 10.10.0.10 445 &
sleep 1

prova() {  # zona di partenza, destinazione, porta, descrizione
  if ip netns exec "$1" timeout 1 bash -c "exec 3<>/dev/tcp/$2/$3" 2>/dev/null
  then esito="APERTO"; else esito="bloccato"; fi
  printf '  %-4s -> %-11s %-5s %-9s %s\n' "$1" "$2" "$3" "$esito" "$4"
}
echo "da   -> verso       porta esito     significato"
prova it  10.20.0.10 8080 "gli uffici consultano i dati dello storico"
prova ot  10.20.0.10 5432 "il PLC invia le misure allo storico"
prova it  10.30.0.10 502  "un PC degli uffici raggiunge il PLC"
prova dmz 10.30.0.10 502  "lo storico compromesso raggiunge il PLC"
prova ot  10.10.0.10 445  "il PLC raggiunge gli uffici"
prova it  10.20.0.10 22   "accesso amministrativo allo storico"
scartati=$(ip netns exec router nft list chain inet condotti inoltro \
           | grep -oE 'packets [0-9]+' | cut -d' ' -f2)
echo "pacchetti scartati e registrati dal firewall: $scartati"
kill $(jobs -p) 2>/dev/null || true
```

```text
da   -> verso       porta esito     significato
  it   -> 10.20.0.10  8080  APERTO    gli uffici consultano i dati dello storico
  ot   -> 10.20.0.10  5432  APERTO    il PLC invia le misure allo storico
  it   -> 10.30.0.10  502   bloccato  un PC degli uffici raggiunge il PLC
  dmz  -> 10.30.0.10  502   bloccato  lo storico compromesso raggiunge il PLC
  ot   -> 10.10.0.10  445   bloccato  il PLC raggiunge gli uffici
  it   -> 10.20.0.10  22    bloccato  accesso amministrativo allo storico
pacchetti scartati e registrati dal firewall: 4
```

Le prime due prove mostrano i soli flussi permessi; le altre quattro sono esattamente i percorsi che un attaccante cercherebbe. Un PC degli uffici compromesso da un phishing non può raggiungere il PLC; lo storico, se compromesso, non può essere usato come trampolino verso l'impianto, perché il condotto con la zona OT è aperto solo nella direzione dall'impianto verso lo storico; l'impianto non può raggiungere gli uffici. Anche l'amministrazione dello storico via SSH dagli uffici è bloccata: andrebbe fatta da un punto di accesso dedicato nella DMZ. Ogni tentativo bloccato viene registrato con il prefisso `condotto-vietato`, che il SOC può sorvegliare: in una rete OT ben segmentata quei messaggi dovrebbero essere rarissimi, e ciascuno merita un'indagine. Estensioni: aggiungere una quarta zona per l'accesso remoto dei fornitori con un condotto verso la sola stazione di ingegneria; trasformare la regola dallo storico in un flusso a senso unico che accetti solo pacchetti UDP, come un diodo di dati; inviare i registri del firewall al motore di regole del capitolo 33.

### Un interblocco che non si fida dei sensori

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆</span> Scrivi la logica di sicurezza di un serbatoio come una macchina a stati: confronta due sensori indipendenti, rifiuta le variazioni fisicamente impossibili, controlla il livello massimo e va in stato sicuro anche quando le misure smettono di arrivare.</p>

La logica gira, come in un controllore, a cicli: a ogni ciclo riceve le due letture e decide lo stato. Dallo stato sicuro, con la pompa ferma e la valvola di scarico aperta, si esce solo con un intervento manuale, mai automaticamente. Il codice è in C senza allocazioni dinamiche, come si scrive nei sistemi embedded.

```c
/* interblocco.c - la logica di sicurezza di un serbatoio, come in un piccolo
 * controllore: non si fida di un solo sensore e porta l'impianto in uno stato
 * sicuro se le misure sono impossibili, discordanti o non arrivano più. */
#include <stdio.h>
#include <stdlib.h>

/* SICURO: pompa ferma e valvola di scarico aperta */
enum stato { NORMALE, ALLARME, SICURO };
static const char *nomi[] = { "normale", "ALLARME", "SICURO" };

#define LIVELLO_MAX     90  /* cm: oltre si ferma la pompa                    */
#define VARIAZIONE_MAX   5  /* cm per ciclo: più in fretta non può riempirsi  */
#define DISACCORDO_MAX   4  /* cm di differenza ammessi tra i due sensori     */
#define CICLI_SENZA_DATI 3  /* watchdog: cicli senza misure prima di fermarsi */

struct lettura { int a, b; int valida; };           /* due sensori indipendenti */

static enum stato passo(enum stato s, struct lettura l, int *prec, int *mancanti,
                        const char **motivo)
{
    *motivo = "";
    if (s == SICURO)              /* dallo stato sicuro si esce solo con un */
        return SICURO;            /* intervento manuale, mai da soli        */
    if (!l.valida) {
        if (++*mancanti >= CICLI_SENZA_DATI) {
            *motivo = "watchdog: nessun dato";
            return SICURO;
        }
        *motivo = "dato mancante";
        return ALLARME;
    }
    *mancanti = 0;
    if (abs(l.a - l.b) > DISACCORDO_MAX) {
        *motivo = "sensori discordanti";
        return SICURO;
    }
    int livello = (l.a + l.b) / 2;
    if (*prec >= 0 && abs(livello - *prec) > VARIAZIONE_MAX) {
        *motivo = "variazione fisicamente impossibile";
        return SICURO;
    }
    *prec = livello;
    if (livello > LIVELLO_MAX) {
        *motivo = "livello massimo superato";
        return SICURO;
    }
    return livello > LIVELLO_MAX - 10 ? ALLARME : NORMALE;
}

static void prova(const char *titolo, const struct lettura *seq, int n)
{
    enum stato s = NORMALE;
    int prec = -1, mancanti = 0;
    const char *motivo;
    printf("== %s\n", titolo);
    for (int i = 0; i < n && s != SICURO; i++) {
        s = passo(s, seq[i], &prec, &mancanti, &motivo);
        if (seq[i].valida)
            printf("  %3d/%-3d %s", seq[i].a, seq[i].b, nomi[s]);
        else
            printf("  ---/--- %s", nomi[s]);
        printf(*motivo ? " (%s)\n" : "\n", motivo);
    }
}

int main(void)
{
    struct lettura riempimento[] = {{78, 77, 1}, {82, 83, 1}, {86, 86, 1},
                                    {90, 91, 1}, {93, 94, 1}};
    struct lettura falsificato[] = {{60, 61, 1}, {62, 62, 1}, {40, 40, 1}};
    struct lettura guasto[]      = {{60, 61, 1}, {62, 62, 1}, {63, 48, 1}};
    struct lettura silenzio[]    = {{60, 61, 1}, {0, 0, 0}, {0, 0, 0}, {0, 0, 0}};
    prova("riempimento oltre il limite", riempimento, 5);
    prova("misure falsificate", falsificato, 3);
    prova("un sensore guasto", guasto, 3);
    prova("comunicazione interrotta", silenzio, 4);
    return 0;
}
```

```text
== riempimento oltre il limite
   78/77  normale
   82/83  ALLARME
   86/86  ALLARME
   90/91  ALLARME
   93/94  SICURO (livello massimo superato)
== misure falsificate
   60/61  normale
   62/62  normale
   40/40  SICURO (variazione fisicamente impossibile)
== un sensore guasto
   60/61  normale
   62/62  normale
   63/48  SICURO (sensori discordanti)
== comunicazione interrotta
   60/61  normale
  ---/--- ALLARME (dato mancante)
  ---/--- ALLARME (dato mancante)
  ---/--- SICURO (watchdog: nessun dato)
```

I quattro scenari coprono un guasto e tre situazioni che possono nascere tanto da un guasto quanto da un attacco. Il primo è il funzionamento previsto: allarme sopra gli 80 cm, stato sicuro oltre i 90. Il secondo ricorda Stuxnet: qualcuno falsifica le misure per far credere che il serbatoio si stia svuotando, ma un salto di 22 cm in un ciclo è impossibile per la fisica dell'impianto, e la logica lo rifiuta. Nel terzo un sensore indica 48 cm e l'altro 63: non si sa quale dei due abbia ragione, quindi l'unica scelta prudente è lo stato sicuro. Nel quarto le misure smettono di arrivare, per un cavo tagliato o una rete interrotta: dopo tre cicli il *watchdog* ferma l'impianto invece di continuare alla cieca. Sono gli stessi principi dei sistemi strumentati di sicurezza: ridondanza, plausibilità e guasto verso lo stato sicuro. Estensioni: usare tre sensori con voto a maggioranza (due su tre), così da continuare a funzionare con un sensore guasto; aggiungere un ritardo prima dell'allarme per evitare oscillazioni intorno alla soglia; compilare lo stesso codice per un microcontrollore, leggendo i sensori dagli ingressi analogici.

## !Progetto del capitolo

!!! progetto "Progetto: un piccolo impianto da proteggere"
    **Obiettivo.** Realizzare un modello di impianto con un microcontrollore o una simulazione, valutarne i rischi secondo la IEC 62443 e applicare le difese del capitolo.

    **Requisiti.**

    1. Un "impianto" con almeno due sensori e un attuatore (per esempio un serbatoio con pompa, o un forno con resistenza), realizzato con una scheda a microcontrollore o simulato in software, comandato via Modbus/TCP o MQTT.
    2. Una HMI minima (pagina web o applicazione) e uno storico delle misure.
    3. L'analisi dei rischi: zone, condotti, livello di sicurezza obiettivo per ciascuna zona, e un elenco delle minacce con le contromisure.
    4. La segmentazione delle reti con un firewall e un filtro dei comandi, e la logica di sicurezza locale con verifica di plausibilità e stato sicuro.
    5. Un meccanismo di aggiornamento firmato del controllore, o della sua simulazione.
    6. Una dimostrazione: tre attacchi simulati (comando da una postazione non autorizzata, valori falsificati, perdita delle comunicazioni) e la reazione dell'impianto.

    **Consegna.** Schema dell'impianto e della rete, codice, analisi dei rischi e relazione con la dimostrazione.

    **Valutazione suggerita.** Impianto e HMI (20%), analisi dei rischi (25%), difese di rete e di logica (35%), dimostrazione e relazione (20%).

## !Soluzioni degli esercizi di teoria

1. Risorse limitate, che rendono costosi crittografia e controlli: microcontrollori con acceleratori crittografici e protocolli leggeri. Nessuna separazione della memoria, così un errore compromette tutto: linguaggi più sicuri, analisi e test approfonditi, uso dell'unità di protezione della memoria (MPU) dove esiste. Accesso fisico da parte di chiunque: debug protetto, flash protetta, elemento sicuro. Vita lunghissima: aggiornamenti firmati previsti fin dall'inizio e un periodo di supporto dichiarato.
2. Perché basta scoprirla una volta, leggendo la flash di un solo esemplare o il firmware pubblicato, per poter accedere a tutti gli altri: l'attacco a un dispositivo diventa un attacco a milioni. Ogni esemplare deve avere credenziali proprie, generate in fabbrica o scelte dall'utente al primo avvio.
3. La ROM di avvio verifica la firma del bootloader con la chiave pubblica del produttore, il bootloader verifica il firmware, il firmware l'applicazione; ogni stadio esegue il successivo solo se la firma è valida. La radice deve essere non modificabile, altrimenti un attaccante potrebbe sostituire la chiave con la propria e far accettare qualsiasi software.
4. La firma del produttore, l'integrità dell'immagine rispetto al manifesto firmato, la compatibilità con il modello e il fatto che la versione sia successiva a quella minima. Senza anti-rollback, un attaccante può installare una versione vecchia ma regolarmente firmata, che contiene una vulnerabilità nota e corretta, e poi sfruttarla.
5. Password predefinite uguali per tutti i dispositivi e servizi di amministrazione (Telnet) esposti su Internet. L'avrebbero evitata i requisiti di non usare password predefinite universali, di minimizzare la superficie d'attacco esposta e di prevedere aggiornamenti di sicurezza.
6. Una rete o VLAN dedicata ai sensori, separata dagli uffici, con un firewall che permetta solo il traffico verso il gateway o il servizio cloud necessario e nessun accesso in ingresso da Internet; DNS e connessioni in uscita limitati; monitoraggio del traffico. Prodotti con credenziali uniche, aggiornamenti firmati e un periodo di supporto dichiarato, comunicazioni cifrate, conformità a EN 303 645 o EN 18031 e una politica di divulgazione delle vulnerabilità.
7. L'IT protegge soprattutto i dati, l'OT soprattutto le persone e la continuità del processo. Molti apparati industriali hanno stack di rete semplici e fragili: pacchetti inattesi o volumi elevati possono bloccarli o riavviarli, fermando un processo fisico. Per questo si preferisce l'inventario passivo e le scansioni si fanno solo in fermi programmati e con il fornitore.
8. Perché non prevede alcun meccanismo per verificare chi invia un comando né per proteggerne l'integrità: chiunque raggiunga il dispositivo può leggere e scrivere. A breve termine: segmentazione, firewall che limitano chi può parlare con i PLC, ispezione dei comandi. A lungo termine: protocolli sicuri come OPC UA o le estensioni sicure di Modbus e DNP3, con il rinnovo degli apparati.
9. Mostrava agli operatori valori registrati in condizioni normali mentre manipolava le centrifughe, e modificava la logica dei PLC nascondendo le modifiche agli strumenti di ingegneria. La lezione: non fidarsi solo delle misure che passano per il sistema di controllo, ma avere protezioni indipendenti e verifiche fisiche, e controllare l'integrità della logica dei controllori.
10. Perché l'azienda ha fermato l'oleodotto non per un attacco all'OT, ma perché non era sicura di poterlo gestire senza i sistemi IT colpiti (per esempio la fatturazione) e temeva che il ransomware potesse propagarsi. Dimostra che la separazione deve riguardare anche le dipendenze operative, e che l'OT deve poter funzionare in autonomia.
11. Livelli dal processo fisico (0) ai controllori (1), alla supervisione (2), alle operazioni (3), fino alla rete aziendale (4-5), con una DMZ industriale (3,5) in mezzo. Gli uffici parlano solo con lo storico nella DMZ; lo storico riceve i dati dall'impianto; nessun flusso diretto tra uffici e PLC.
12. Le zone sono gruppi di sistemi con le stesse esigenze di sicurezza; i condotti sono i canali tra le zone, con i loro controlli; i livelli di sicurezza, da 1 a 4, esprimono contro quale attaccante la zona deve resistere. Un gateway unidirezionale conviene quando i dati devono uscire da una zona critica ma nulla deve poterci entrare, per esempio dalla zona OT allo storico aziendale.
13. Attraverso un unico punto di accesso nella DMZ industriale, con account nominativi del singolo tecnico e autenticazione a più fattori, abilitato solo per il tempo dell'intervento, con la sessione registrata e, se possibile, supervisionata da un operatore interno; mai con strumenti di controllo remoto installati direttamente sulle macchine dell'impianto.
14. La safety protegge persone e ambiente da guasti ed errori; la security protegge dagli attacchi intenzionali. Un controllore che confronta due sensori e verifica la plausibilità delle misure reagisce allo stesso modo a un sensore guasto e a un valore falsificato da un attaccante: in entrambi i casi la misura non è credibile e l'impianto va in stato sicuro. Un attaccante dovrebbe falsificare in modo coerente più sensori indipendenti e rispettare la fisica del processo, molto più difficile.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 18 ore: sistemi embedded, attacchi fisici, avvio e aggiornamenti (5 ore), IoT e norme (3 ore), OT, protocolli e casi storici (5 ore), segmentazione, monitoraggio e safety (3 ore), più il laboratorio e il progetto.
    - **Prerequisiti**: architettura dei calcolatori del capitolo 1, C e basso livello dei capitoli 13 e 21, reti dei capitoli 8, 9 e 29, firme digitali del capitolo 27.
    - **Laboratorio pratico**: schede a microcontrollore economiche, sensori e un piccolo attuatore permettono di costruire impianti didattici; nei laboratori di automazione degli istituti tecnici si possono usare PLC veri, sempre su reti isolate e con l'insegnante di sistemi.
    - **Interdisciplinarità**: il capitolo si presta a moduli comuni con elettronica, automazione ed elettrotecnica; i casi di Stuxnet e dell'Ucraina offrono anche spunti di storia contemporanea e di educazione civica.
    - **Sicurezza prima di tutto**: insistere sul fatto che sugli impianti reali non si fa nessuna prova senza il responsabile, e che un comando sbagliato può fare danni fisici; è una buona occasione per parlare di etica professionale.
    - **Errori comuni**: applicare all'OT le pratiche dell'IT senza adattarle; credere che un impianto "isolato" lo sia davvero (chiavette USB, modem dei fornitori); considerare la password predefinita un problema minore; confondere safety e security.
    - **Verifica**: esercizi 1, 3, 5, 7, 11 e 13 per lo scritto; 2, 4, 6, 8–10, 12 e 14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- K. Zetter, *Countdown to Zero Day*, Crown, 2014: la storia di Stuxnet, scritta come un romanzo d'inchiesta.
- A. Greenberg, *Sandworm*, Doubleday, 2019, sugli attacchi alla rete elettrica ucraina.
- NIST, *SP 800-82 Rev. 3: Guide to Operational Technology (OT) Security*, 2023.
- ISA/IEC 62443, la serie di norme sulla sicurezza dei sistemi di automazione industriale, e le guide introduttive pubblicate dall'ISA Global Cybersecurity Alliance.
- ETSI, *EN 303 645: Cyber Security for Consumer Internet of Things*, disponibile gratuitamente, e le norme EN 18031 per la direttiva RED.

