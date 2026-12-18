<p class="lead">Nella grande maggioranza delle aziende e delle pubbliche amministrazioni, chi controlla Active Directory controlla tutto: gli account di ogni dipendente, i computer, i server, le policy di sicurezza e spesso anche l'accesso al cloud. Per questo il servizio di directory di Microsoft è il bersaglio preferito degli attaccanti, e quasi ogni attacco ransomware a un'organizzazione passa dalla conquista del dominio. Questo capitolo presenta Windows e Active Directory dal punto di vista della sicurezza: l'architettura di sicurezza di Windows e le sue difese integrate, la struttura del dominio, l'autenticazione con Kerberos e NTLM, i percorsi con cui un attaccante passa da un account qualsiasi al controllo del dominio, e soprattutto le difese: il modello a livelli, l'igiene degli account, le configurazioni dei client e il monitoraggio. Gli attacchi sono descritti solo per quanto serve a capire come prevenirli e rilevarli.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - descrivere i meccanismi di sicurezza di Windows: account, token, livelli di integrità, controllo dell'account utente e difese integrate;
    - spiegare la struttura di Active Directory e il ruolo dei controller di dominio e delle Group Policy;
    - descrivere l'autenticazione Kerberos e NTLM e le debolezze che gli attaccanti sfruttano;
    - riconoscere le tecniche più comuni di compromissione di un dominio e i loro segnali nei registri;
    - analizzare i percorsi d'attacco come cammini in un grafo e scegliere le correzioni più efficaci;
    - applicare il modello a livelli, l'igiene degli account e una baseline di configurazione.

## La sicurezza di Windows

### Account, token e privilegi

Ogni processo di Windows (capitolo 2) viene eseguito per conto di un'identità, rappresentata da un **token di accesso** che il sistema crea all'accesso dell'utente. Il token contiene l'identificativo univoco dell'utente, il **SID** (*Security Identifier*), quelli dei gruppi di cui fa parte, i **privilegi** speciali, come quello di eseguire il debug di altri processi o di fare il backup di qualsiasi file, e un **livello di integrità** (basso, medio, alto, sistema). Ogni oggetto protetto, come un file, una chiave del registro o un servizio, ha un **descrittore di sicurezza** con una lista di controllo degli accessi (DACL), cioè l'elenco dei SID con i permessi concessi o negati (capitolo 28). Quando un processo apre un oggetto, il sistema confronta il token con la DACL.

Gli account più potenti di un computer sono l'**Administrator** locale, i membri del gruppo Administrators e soprattutto **SYSTEM**, l'identità con cui girano il kernel e molti servizi. Il **controllo dell'account utente** (UAC) fa sì che anche un amministratore lavori normalmente con un token di livello medio e ottenga quello completo solo dopo una conferma esplicita; Microsoft precisa però che UAC è una comodità e non un confine di sicurezza. Un processo particolare, **LSASS** (*Local Security Authority Subsystem Service*), gestisce l'autenticazione e conserva in memoria le credenziali degli utenti che hanno aperto una sessione, per permettere l'accesso trasparente alle risorse di rete: per questo è uno dei bersagli principali degli attaccanti che hanno ottenuto i privilegi di amministratore su un computer.

### Le difese integrate

Le versioni recenti di Windows includono molte difese, che vanno conosciute e soprattutto **attivate**, perché non tutte lo sono per impostazione predefinita.

| Difesa | Che cosa fa |
|---|---|
| Microsoft Defender Antivirus e Attack Surface Reduction | antimalware, e regole che bloccano comportamenti tipici degli attacchi, come Office che avvia processi figli |
| SmartScreen e Smart App Control | bloccano programmi e siti con cattiva reputazione o non firmati |
| App Control for Business (WDAC) | consente l'esecuzione solo del software autorizzato (*application allowlisting*) |
| Credential Guard | isola i segreti di LSASS in un ambiente protetto dalla virtualizzazione, irraggiungibile anche da un amministratore |
| Protezione LSA | esegue LSASS come processo protetto, a cui gli altri processi non possono accedere |
| BitLocker e Secure Boot | cifrano il disco e verificano la catena di avvio (capitoli 27 e 37) |
| Windows Hello for Business | autenticazione senza password, legata al dispositivo (capitolo 28) |

Windows 11 attiva per impostazione predefinita, sui computer adatti, la sicurezza basata sulla virtualizzazione e Credential Guard nelle edizioni aziendali, e dalla versione 24H2 richiede la **firma SMB** su tutte le connessioni, che impedisce di inoltrare le autenticazioni verso le condivisioni di rete. Un aspetto organizzativo conta quanto quelli tecnici: Windows 10 è uscito dal supporto il 14 ottobre 2025, e un sistema senza aggiornamenti di sicurezza, salvo i programmi a pagamento di aggiornamento esteso, è un rischio che nessuna configurazione compensa.

## Active Directory

### La struttura

**Active Directory Domain Services** (AD DS) è il servizio di directory di Microsoft: una base di dati distribuita e gerarchica che contiene gli oggetti di un'organizzazione (utenti, gruppi, computer, stampanti, policy) e i servizi che li usano per l'autenticazione e l'autorizzazione. Gli oggetti sono raccolti in **domini**; più domini legati da relazioni di fiducia (*trust*) formano un **albero**, e uno o più alberi una **foresta**, che è il vero confine di sicurezza: un amministratore di qualsiasi dominio può, con impegno, arrivare a controllare l'intera foresta. All'interno di un dominio gli oggetti si organizzano in **unità organizzative** (UO), a cui si delegano le attività amministrative e si collegano le policy.

<figure>
<img src="fig/c35_dominio.svg" alt="">
<figcaption>Figura – Una foresta con due domini. I controller di dominio si replicano a vicenda la base di dati; le UO raccolgono gli oggetti e ricevono le Group Policy.</figcaption>
</figure>

I **controller di dominio** (DC) sono i server che ospitano una copia della base di dati, il file `NTDS.dit`, e si replicano a vicenda le modifiche. Offrono i servizi essenziali: l'autenticazione **Kerberos** e NTLM, l'accesso alla directory con **LDAP** (capitolo 8), il **DNS** integrato con cui i client trovano i servizi del dominio, e la cartella condivisa **SYSVOL**, da cui i computer scaricano script e policy. Le **Group Policy** (GPO) sono insiemi di impostazioni collegati a un sito, a un dominio o a una UO, che i computer applicano all'avvio e periodicamente: password, configurazioni di sicurezza, software da installare, script. Sono lo strumento più potente per amministrare migliaia di computer, e per la stessa ragione uno dei più potenti nelle mani di un attaccante, che può usarle per distribuire un ransomware a tutto il dominio in pochi minuti.

Nel cloud Microsoft offre **Entra ID** (già Azure Active Directory), un servizio di identità diverso, basato su protocolli web come OAuth 2.0, OpenID Connect e SAML (capitolo 28) invece che su Kerberos e LDAP. Molte organizzazioni sono **ibride**: gli account nascono in AD e vengono sincronizzati in Entra ID con lo strumento Entra Connect, il cui server, potendo modificare le identità in entrambi i mondi, va protetto come un controller di dominio.

### Kerberos

L'autenticazione predefinita in un dominio è **Kerberos**, un protocollo nato al MIT negli anni Ottanta che permette a un utente di dimostrare la propria identità ai servizi della rete senza mai inviare la password. Il ruolo di terza parte fidata è svolto dal **KDC** (*Key Distribution Center*), un servizio di ogni controller di dominio, che conosce una chiave segreta per ogni account, derivata dalla sua password.

<figure>
<img src="fig/c35_kerberos.svg" alt="">
<figcaption>Figura – L'autenticazione Kerberos in un dominio. Il TGT permette di chiedere ticket per i servizi senza reinserire la password per tutta la sua durata, di solito dieci ore.</figcaption>
</figure>

All'accesso, il client dimostra di conoscere la password cifrando un'indicazione dell'ora con la chiave dell'utente (la **preautenticazione**) e riceve dal servizio di autenticazione un **TGT** (*Ticket Granting Ticket*), cifrato con la chiave di un account speciale del dominio, `krbtgt`. Quando l'utente vuole accedere a un servizio, per esempio una cartella condivisa, presenta il TGT al servizio dei ticket e riceve un **ticket di servizio**, cifrato con la chiave dell'account che esegue il servizio, identificato dal suo **SPN** (*Service Principal Name*). Il servizio decifra il ticket con la propria chiave, vi trova l'identità e i gruppi dell'utente, e decide se concedere l'accesso. Poiché i ticket contengono marche temporali, gli orologi dei computer del dominio non possono differire di più di cinque minuti.

Il disegno è robusto, ma ha due conseguenze che gli attaccanti sfruttano. La prima: chiunque abbia un account del dominio può chiedere un ticket per qualsiasi servizio, e il ticket è cifrato con una chiave derivata dalla password dell'account del servizio. Se quell'account è un utente con una password debole, il ticket può essere portato via e la password indovinata fuori linea, con tutto il tempo e la potenza di calcolo necessari: è la tecnica detta **Kerberoasting**. La seconda: chi conosce la chiave dell'account `krbtgt` può fabbricare TGT validi per qualsiasi utente, e quindi controlla il dominio. Le difese sono password lunghe e casuali per gli account di servizio, gestite automaticamente dagli account di servizio gestiti (gMSA), e l'uso esclusivo della cifratura **AES** invece del vecchio **RC4**, molto più veloce da attaccare. Microsoft ha avviato nel gennaio 2026 un percorso che rende AES la scelta predefinita del KDC per gli account di servizio, con l'applicazione obbligatoria dal luglio 2026.

### NTLM

Prima di Kerberos, Windows usava **NTLM**, che sopravvive per compatibilità e come ripiego quando Kerberos non è disponibile, per esempio negli accessi tramite indirizzo IP invece che per nome. È un protocollo a sfida e risposta: il server invia un numero casuale, il client lo combina con l'impronta della password e restituisce il risultato. L'impronta usata, detta **NT hash**, è calcolata con la vecchia funzione MD4 e **senza sale** (capitolo 28): due utenti con la stessa password hanno la stessa impronta, e soprattutto l'impronta stessa basta per autenticarsi, senza conoscere la password. Chi la sottrae dalla memoria di un computer può quindi usarla per accedere agli altri sistemi dove lo stesso account è valido, una tecnica detta *pass-the-hash*; e le risposte NTLM possono essere inoltrate da un attaccante in posizione intermedia verso un altro server (*NTLM relay*), se la firma dei messaggi non è obbligatoria.

Per queste ragioni Microsoft ha dichiarato NTLM deprecato: la prima versione, NTLMv1, è stata rimossa da Windows 11 24H2 e Windows Server 2025, e nel 2026 l'azienda ha annunciato un piano in tre fasi che parte dal censimento degli usi di NTLM, prosegue eliminando le situazioni in cui Windows è costretto a usarlo e arriverà, in una futura versione, a disattivarlo per impostazione predefinita. Nel frattempo le difese sono individuare con l'audit i sistemi che ancora lo usano, imporre almeno NTLMv2, rendere obbligatoria la firma SMB e LDAP e attivare la protezione estesa dell'autenticazione sui servizi web.

## Come cade un dominio

### Il percorso tipico

Le intrusioni in un dominio seguono quasi sempre lo stesso schema, che conviene conoscere per sapere dove interromperlo. L'attaccante entra con un account qualsiasi, attraverso phishing, credenziali rubate da un infostealer (capitolo 34) o una vulnerabilità di un servizio esposto. Da lì esplora la directory, che ogni utente autenticato può leggere quasi per intero, alla ricerca di account privilegiati, server importanti e configurazioni deboli. Poi **raccoglie credenziali**: indovina password deboli, chiede ticket per gli account di servizio, e sui computer dove ottiene i privilegi di amministratore estrae le credenziali presenti in memoria. Con quelle si **muove lateralmente** verso altri computer, usando i protocolli di amministrazione legittimi come RDP, SMB, WMI e WinRM, finché trova la sessione di un amministratore del dominio. A quel punto ha il **controllo del dominio**, e di solito lo consolida in modo da sopravvivere al cambio delle password.

| Tecnica | Idea | Segnali nei registri | Prevenzione |
|---|---|---|---|
| password spraying | una password comune provata su molti account | fallimenti 4625/4771 su molti account da un'origine | password vietate, MFA, blocchi intelligenti |
| Kerberoasting | ticket di servizio portati via e decifrati fuori linea | molti 4769 con cifratura RC4 da un utente | gMSA, password lunghe, solo AES |
| AS-REP roasting | account senza preautenticazione | 4768 senza preautenticazione | preautenticazione obbligatoria |
| furto di credenziali dalla memoria | lettura della memoria di LSASS | accessi a LSASS, strumenti noti | Credential Guard, protezione LSA, livelli |
| movimento laterale | uso di credenziali rubate su altri computer | accessi di rete 4624 di tipo 3 e 10 insoliti | LAPS, firewall tra postazioni, livelli |
| DCSync | richiesta di replica che fornisce le impronte delle password | 4662 con i diritti di replica da un non-DC | diritti di replica solo ai DC |
| Golden Ticket | TGT falsificati con la chiave di `krbtgt` | ticket con durate o campi anomali | protezione del livello 0, rotazione di `krbtgt` |

Molte compromissioni non sfruttano vulnerabilità del software ma **errori di configurazione**: permessi eccessivi su oggetti della directory, deleghe Kerberos non vincolate, modelli di certificato dei servizi **AD CS** (*Active Directory Certificate Services*) che permettono a un utente di chiedere un certificato a nome di un altro, la quota che consente a ogni utente di aggiungere fino a dieci computer al dominio. Sono configurazioni spesso rimaste dalle impostazioni predefinite di vent'anni fa, che nessuno ha mai rivisto, ed è per questo che la revisione periodica della directory è una delle attività di sicurezza più redditizie.

### I percorsi d'attacco come grafo

Nel 2016 tre ricercatori, che avrebbero poi fondato la società SpecterOps, hanno pubblicato **BloodHound**, uno strumento che raccoglie le relazioni di un dominio (appartenenza ai gruppi, diritti di amministrazione sui computer, sessioni aperte, permessi sugli oggetti) e le rappresenta come un **grafo**: i nodi sono utenti, gruppi e computer, gli archi le relazioni che permettono di passare dall'uno all'altro. Trovare il modo di diventare amministratore del dominio si riduce allora a cercare un cammino nel grafo (capitolo 4), e lo strumento mostra percorsi che nessun amministratore avrebbe immaginato. Come ha osservato John Lambert di Microsoft, "i difensori pensano per elenchi, gli attaccanti pensano per grafi". Lo stesso strumento, nella versione Community e nei prodotti commerciali, è oggi usato soprattutto dai difensori per trovare e chiudere i percorsi più brevi, come fa in piccolo il laboratorio: la correzione migliore è quella che interrompe più percorsi con il minimo sforzo.

## Difendere Active Directory

### Il modello a livelli

La difesa più efficace contro il furto e il riuso delle credenziali è il **modello a livelli** (*tiering*), che Microsoft ha poi esteso nell'*Enterprise Access Model*. Le risorse si dividono in livelli secondo il potere che danno su tutto il resto: il **livello 0** comprende ciò che controlla le identità, cioè i controller di dominio, AD CS, il server di Entra Connect e gli strumenti che li gestiscono; il **livello 1** i server e le applicazioni; il **livello 2** le postazioni degli utenti.

<figure>
<img src="fig/c35_livelli.svg" alt="">
<figcaption>Figura – Il modello a livelli. Le credenziali di un livello non devono mai essere esposte su un sistema di livello inferiore, dove un attaccante potrebbe rubarle.</figcaption>
</figure>

La regola fondamentale è che le credenziali di un livello **non vengono mai usate su un sistema di livello inferiore**: un amministratore del dominio non apre mai una sessione su un PC o su un server qualsiasi, perché le sue credenziali resterebbero in memoria a disposizione di chiunque controlli quella macchina. Ne derivano pratiche precise: ogni amministratore ha **account separati** per ciascun livello e uno normale per la posta e la navigazione; le attività di livello 0 si svolgono da **postazioni dedicate** (PAW, *Privileged Access Workstation*), indurite e senza accesso alla posta e al web; le appartenenze ai gruppi più potenti si concedono **al bisogno** e per un tempo limitato (*just-in-time*), e si riducono al minimo i membri permanenti di Domain Admins, Enterprise Admins e degli altri gruppi privilegiati. Il gruppo **Protected Users** impone ai suoi membri le protezioni più forti: niente NTLM, niente RC4, niente deleghe, nessuna credenziale conservata in cache; le *Authentication Policy* e i *Silos* limitano i computer da cui un account può accedere.

### L'igiene degli account

Gran parte della sicurezza di un dominio dipende da attività poco spettacolari, da svolgere con regolarità:

- **LAPS** (*Local Administrator Password Solution*), integrato in Windows dal 2023, assegna a ogni computer una password diversa e casuale per l'amministratore locale, la cambia periodicamente e la conserva nella directory; senza LAPS, una sola password locale comune a tutti i PC permette di muoversi da uno all'altro;
- gli **account di servizio gestiti** (gMSA, e dalla versione Server 2025 i *delegated* MSA) hanno password di 120 caratteri cambiate automaticamente, e tolgono di mezzo il Kerberoasting;
- gli account **inattivi** vanno disattivati e poi rimossi, e quelli con "password che non scade mai" rivisti uno per uno, come fa il laboratorio in PowerShell;
- le **password** devono essere lunghe e confrontate con un elenco di password vietate (capitolo 28), anche quelle locali con strumenti come Entra Password Protection;
- la chiave di **`krbtgt`** si cambia periodicamente e, dopo una compromissione, due volte, perché il dominio conserva la chiave attuale e quella precedente;
- si azzera la quota che permette agli utenti di aggiungere computer al dominio, si eliminano le deleghe non vincolate e si rivedono i modelli di certificato di AD CS e i permessi sugli oggetti più sensibili.

### La configurazione dei client e dei server

Su tutti i sistemi si applica una **baseline** di configurazione, come le *Security Baselines* di Microsoft o i benchmark del CIS, distribuita con le Group Policy o con Intune e verificata periodicamente, come nell'ultimo laboratorio. Le voci più importanti per la sicurezza del dominio sono: la firma SMB e LDAP obbligatoria e il *channel binding* di LDAP, contro l'inoltro delle autenticazioni; la disattivazione dei protocolli di risoluzione dei nomi LLMNR e NetBIOS, a cui un attaccante nella stessa rete può rispondere fingendosi il server cercato; il livello di autenticazione NTLM che rifiuta LM e NTLMv1; Credential Guard e la protezione di LSASS; il firewall di Windows, che deve impedire le connessioni dirette tra postazioni, inutili per il lavoro e indispensabili per il movimento laterale; il controllo delle applicazioni e le regole ASR; e la registrazione degli eventi che servono al SOC (capitolo 33).

### Monitoraggio e ripristino

I controller di dominio sono la fonte di eventi più preziosa per rilevare gli attacchi alle identità: fallimenti di autenticazione distribuiti su molti account, richieste di ticket con cifratura RC4, modifiche ai gruppi privilegiati, richieste di replica da computer che non sono controller, come mostra il laboratorio in SQL. Prodotti specializzati, come Microsoft Defender for Identity, analizzano il traffico e gli eventi dei DC con regole già pronte. Una tecnica economica ed efficace sono le **esche** (*honeytoken*): account con un SPN e un nome appetibile che nessuno usa mai, per cui qualsiasi richiesta di ticket è, per definizione, sospetta.

Infine bisogna prepararsi al caso peggiore. Se un attaccante ha controllato il dominio, ripulirlo con certezza è quasi impossibile, e la via più sicura può essere il **ripristino della foresta** da un backup antecedente la compromissione, una procedura complessa che Microsoft documenta e che va provata prima di averne bisogno. Servono backup dei controller di dominio **non modificabili** e separati dal dominio stesso, perché il ransomware li cerca, e un piano che indichi in quale ordine ricostruire le identità, i server e i servizi. Le organizzazioni che hanno superato meglio gli attacchi ransomware sono quelle che avevano provato questa procedura in anticipo.

## !Riepilogo

- In Windows ogni processo ha un token con SID, gruppi, privilegi e livello di integrità, confrontato con le DACL degli oggetti; LSASS conserva le credenziali delle sessioni ed è un bersaglio primario.
- Le difese integrate (Defender e ASR, App Control, Credential Guard, protezione LSA, BitLocker, Windows Hello) vanno attivate e mantenute, su sistemi ancora supportati.
- Active Directory organizza utenti, gruppi e computer in domini, alberi e foreste; la foresta è il confine di sicurezza, i controller di dominio custodiscono la base di dati e le Group Policy configurano tutti i sistemi.
- Kerberos autentica con ticket senza inviare password; il Kerberoasting sfrutta i ticket cifrati con password deboli degli account di servizio, e la chiave di `krbtgt` dà il controllo del dominio.
- NTLM usa impronte senza sale che bastano per autenticarsi ed è esposto all'inoltro; Microsoft lo sta eliminando per fasi.
- Gli attacchi a un dominio seguono un percorso tipico: account iniziale, raccolta di credenziali, movimento laterale, controllo del dominio; molti sfruttano configurazioni sbagliate più che vulnerabilità.
- Rappresentare il dominio come un grafo rivela i percorsi d'attacco e le correzioni più efficaci.
- Le difese sono il modello a livelli con account separati e PAW, l'igiene degli account (LAPS, gMSA, account inattivi, `krbtgt`), una baseline di configurazione, il monitoraggio dei DC e un piano di ripristino della foresta provato.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Che cosa contiene un token di accesso di Windows, e come viene usato quando un processo apre un file?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>2.</b> Perché LSASS è un bersaglio così importante? Quali difese di Windows lo proteggono, e perché nessuna basta da sola?</p>
<p class="esercizio"><span class="liv">◆</span> <b>3.</b> Spiega la differenza tra dominio, albero, foresta e unità organizzativa. Perché si dice che il confine di sicurezza è la foresta?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Descrivi i passi dell'autenticazione Kerberos per l'accesso a una cartella condivisa. Perché gli orologi devono essere sincronizzati?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Spiega perché il Kerberoasting è possibile a qualsiasi utente del dominio e quali condizioni lo rendono pericoloso. Come si previene?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Perché l'NT hash, pur essendo un'impronta, va protetto come una password? Che cosa cambierebbe se fosse calcolato con un sale casuale?</p>
<p class="esercizio"><span class="liv">◆</span> <b>7.</b> Perché le Group Policy sono così interessanti per un attaccante che ha conquistato il dominio?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Un amministratore del dominio usa il proprio account anche per leggere la posta dal suo PC. Spiega il rischio e proponi un'organizzazione corretta degli account.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> A che cosa serve LAPS? Descrivi un percorso d'attacco che LAPS interrompe.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Per ciascuna di queste tecniche indica un segnale nei registri dei controller di dominio: password spraying, Kerberoasting, aggiunta a Domain Admins, DCSync.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>11.</b> Perché rappresentare un dominio come grafo aiuta i difensori? Nel laboratorio, perché il modello a livelli interrompe tutti i percorsi mentre le altre correzioni ne lasciano almeno uno?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Perché disattivare LLMNR e NetBIOS e rendere obbligatoria la firma SMB riduce i rischi in una rete aziendale?</p>
<p class="esercizio"><span class="liv">◆</span> <b>13.</b> Che cos'è un honeytoken in Active Directory, e perché produce pochissimi falsi positivi?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>14.</b> Dopo una compromissione completa del dominio, perché la chiave di <code>krbtgt</code> va cambiata due volte? Quando conviene invece ripristinare l'intera foresta?</p>

## !Laboratorio di programmazione

Un dominio Active Directory richiede almeno un server Windows, e un laboratorio vero si costruisce con macchine virtuali e le licenze di valutazione di Windows Server. I laboratori di questo capitolo lavorano invece su dati esportati o simulati e girano su qualsiasi sistema: PowerShell 7 (che funziona anche su Linux e macOS), Python 3, SQLite e Node.js.

### Un controllo di igiene degli account

<p class="esercizio"><span class="lang">PowerShell</span><span class="liv">◆</span> Scrivi uno script che, a partire da un'esportazione degli account del dominio, individui gli account abilitati ma inattivi, quelli con password che non scade mai, gli utenti con un SPN, quelli senza preautenticazione Kerberos e gli account privilegiati fuori dal gruppo Protected Users, e che mostri l'anzianità delle password degli account di servizio.</p>

Il file `utenti.csv` contiene dieci account di un dominio fittizio, con le colonne prodotte dal comando riportato nel commento iniziale; per semplicità l'appartenenza ai gruppi è un elenco di nomi separati da punto e virgola, mentre il vero attributo `MemberOf` contiene i nomi distinti LDAP. La data di riferimento è un parametro, così che il risultato sia ripetibile.

```powershell
# audit_ad.ps1 - controlli di igiene sugli account esportati da Active Directory.
# In un dominio reale l'esportazione si fa con il modulo ActiveDirectory:
#   Get-ADUser -Filter * -Properties LastLogonDate, PasswordLastSet,
#     PasswordNeverExpires, ServicePrincipalName, DoesNotRequirePreAuth,
#     MemberOf, AdminCount | Export-Csv utenti.csv
param([string]$File = "utenti.csv", [datetime]$Oggi = "2026-03-12")

$privilegiati = "Domain Admins", "Enterprise Admins", "Administrators",
                "Backup Operators", "Account Operators", "Schema Admins"
$utenti = Import-Csv $File | ForEach-Object {
    $_.Enabled = $_.Enabled -eq "True"
    $_.PasswordNeverExpires = $_.PasswordNeverExpires -eq "True"
    $_.DoesNotRequirePreAuth = $_.DoesNotRequirePreAuth -eq "True"
    $_ | Add-Member Gruppi ($_.MemberOf -split ";") -PassThru
}

$controlli = [ordered]@{
    "abilitato ma inattivo da oltre 90 giorni" = {
        $_.Enabled -and ($Oggi - [datetime]$_.LastLogonDate).Days -gt 90 }
    "password che non scade mai" = { $_.Enabled -and $_.PasswordNeverExpires }
    "SPN su un account utente (Kerberoasting)" = {
        $_.Enabled -and $_.ServicePrincipalName }
    "preautenticazione Kerberos disattivata" = {
        $_.Enabled -and $_.DoesNotRequirePreAuth }
    "privilegiato fuori da Protected Users" = {
        $_.Enabled -and ($_.Gruppi | Where-Object { $_ -in $privilegiati }) -and
        "Protected Users" -notin $_.Gruppi }
}

foreach ($nome in $controlli.Keys) {
    $trovati = $utenti | Where-Object $controlli[$nome]
    "{0,-42} {1}" -f $nome, ($trovati.SamAccountName -join ", ")
}

"`nanzianità delle password degli account di servizio"
$utenti | Where-Object ServicePrincipalName | ForEach-Object {
    $anni = [math]::Round(($Oggi - [datetime]$_.PasswordLastSet).Days / 365.25, 1)
    "   {0,-11} {1,4} anni   {2}" -f $_.SamAccountName, $anni, $_.ServicePrincipalName
}
```

```text
abilitato ma inattivo da oltre 90 giorni   c.costa, adm.vecchio
password che non scade mai                 adm.vecchio, svc.backup, svc.stampa
SPN su un account utente (Kerberoasting)   svc.backup, svc.web
preautenticazione Kerberos disattivata     svc.stampa
privilegiato fuori da Protected Users      adm.rossi, adm.vecchio, svc.backup

anzianità delle password degli account di servizio
   svc.backup   6.7 anni   MSSQLSvc/srv-db01.esempio.local:1433
   svc.web      0.3 anni   HTTP/intranet.esempio.local
```

Ogni riga è un lavoro da fare. `adm.vecchio` è un amministratore del dominio inattivo da mesi, con una password che non scade: un account dimenticato con il massimo dei privilegi, da disattivare subito. `svc.backup` è il caso peggiore: un account di servizio con un SPN, quindi esposto al Kerberoasting, con una password di quasi sette anni che non scade mai, e membro di Backup Operators, un gruppo che può leggere la base di dati dei controller di dominio. Va sostituito con un gMSA. `svc.stampa` non richiede la preautenticazione, e chiunque può chiedere al KDC dati cifrati con la sua password. Estensioni: aggiungere i controlli sugli account con `AdminCount` a 1 che non sono più in gruppi privilegiati; esportare i risultati in CSV per il gestore dei ticket; in un laboratorio con un vero dominio, ottenere i dati direttamente con `Get-ADUser`.

### Percorsi d'attacco in un grafo

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Rappresenta le relazioni di un dominio come un grafo orientato, trova tutti i percorsi semplici da "Utenti del dominio" a "Domain Admins" e misura quanti ne restano dopo ciascuna correzione possibile.</p>

Ogni arco dice che chi controlla il nodo di partenza può ottenere il controllo di quello di arrivo: perché è amministratore locale di un computer, perché su quel computer è aperta la sessione di un altro account, perché è membro di un gruppo, perché la password di un account di servizio si può indovinare. La ricerca è una visita in ampiezza che non ripete i nodi (capitolo 4).

```python
"""percorsi.py - i percorsi d'attacco in un dominio come cammini in un grafo
(l'idea di BloodHound), e quale correzione ne interrompe di più."""
from collections import deque

# arco (da, a, relazione): "da" può ottenere il controllo di "a"
ARCHI = [
    ("Utenti del dominio", "PC-RECEPTION", "AdminLocale"),   # GPO troppo generosa
    ("PC-RECEPTION", "adm.helpdesk", "SessioneAperta"),     # credenziali in memoria
    ("adm.helpdesk", "Helpdesk", "MembroDi"),
    ("Helpdesk", "SRV-FILE", "AdminLocale"),
    ("SRV-FILE", "svc.backup", "SessioneAperta"),
    ("svc.backup", "Backup Operators", "MembroDi"),
    ("Backup Operators", "DC-01", "BackupDelDC"),
    ("Utenti del dominio", "svc.web", "Kerberoasting"),     # password debole + SPN
    ("svc.web", "SRV-WEB", "AdminLocale"),
    ("SRV-WEB", "adm.rossi", "SessioneAperta"),
    ("adm.rossi", "Domain Admins", "MembroDi"),
    ("Utenti del dominio", "Contabilita", "MembroDi"),
    ("Contabilita", "PC-CONTABILITA", "RDP"),
    ("DC-01", "Domain Admins", "ControlloDominio"),
    ("PC-RECEPTION", "PC-IT", "StessaPasswordLocale"),     # admin locale uguale
    ("PC-IT", "adm.rossi", "SessioneAperta"),
]

# ogni correzione elimina uno o più archi del grafo
CORREZIONI = {
    "gMSA con password lunghe e ruotate": [("Utenti del dominio", "svc.web")],
    "togliere 'Utenti del dominio' dagli admin locali":
        [("Utenti del dominio", "PC-RECEPTION")],
    "LAPS: password locali diverse su ogni computer": [("PC-RECEPTION", "PC-IT")],
    "Backup Operators vuoto": [("svc.backup", "Backup Operators")],
    "modello a livelli: account privilegiati solo su PAW e DC":
        [(a, b) for a, b, r in ARCHI if r == "SessioneAperta"],
}


def cammini(archi, origine, obiettivo, vietati=frozenset()):
    """tutti i cammini semplici (senza ripetere nodi) da origine a obiettivo"""
    vicini = {}
    for a, b, r in archi:
        if (a, b) not in vietati:
            vicini.setdefault(a, []).append((b, r))
    risultati, coda = [], deque([[(origine, None)]])
    while coda:
        cammino = coda.popleft()
        nodo = cammino[-1][0]
        if nodo == obiettivo:
            risultati.append(cammino)
            continue
        for b, r in vicini.get(nodo, []):
            if b not in {n for n, _ in cammino}:
                coda.append(cammino + [(b, r)])
    return risultati


if __name__ == "__main__":
    da, a = "Utenti del dominio", "Domain Admins"
    trovati = cammini(ARCHI, da, a)
    print(f"{len(trovati)} percorsi da '{da}' a '{a}':")
    for k, c in enumerate(trovati, 1):
        print(f"  percorso {k}, {len(c) - 1} passi: {c[0][0]}")
        for n, r in c[1:]:
            print(f"{'':6}-[{r}]-> {n}")
    print("\npercorsi che restano dopo ciascuna correzione:")
    for nome, archi in CORREZIONI.items():
        restanti = len(cammini(ARCHI, da, a, vietati=set(archi)))
        print(f"  {restanti}  {nome}")
```

```text
3 percorsi da 'Utenti del dominio' a 'Domain Admins':
  percorso 1, 4 passi: Utenti del dominio
      -[AdminLocale]-> PC-RECEPTION
      -[StessaPasswordLocale]-> PC-IT
      -[SessioneAperta]-> adm.rossi
      -[MembroDi]-> Domain Admins
  percorso 2, 4 passi: Utenti del dominio
      -[Kerberoasting]-> svc.web
      -[AdminLocale]-> SRV-WEB
      -[SessioneAperta]-> adm.rossi
      -[MembroDi]-> Domain Admins
  percorso 3, 8 passi: Utenti del dominio
      -[AdminLocale]-> PC-RECEPTION
      -[SessioneAperta]-> adm.helpdesk
      -[MembroDi]-> Helpdesk
      -[AdminLocale]-> SRV-FILE
      -[SessioneAperta]-> svc.backup
      -[MembroDi]-> Backup Operators
      -[BackupDelDC]-> DC-01
      -[ControlloDominio]-> Domain Admins

percorsi che restano dopo ciascuna correzione:
  2  gMSA con password lunghe e ruotate
  1  togliere 'Utenti del dominio' dagli admin locali
  2  LAPS: password locali diverse su ogni computer
  2  Backup Operators vuoto
  0  modello a livelli: account privilegiati solo su PAW e DC
```

I tre percorsi hanno una cosa in comune: in ciascuno, a un certo punto, le credenziali di un account privilegiato si trovano in memoria su un computer meno protetto (l'arco `SessioneAperta`). Le correzioni puntuali, come LAPS o la gMSA, sono utili ma chiudono un percorso alla volta, mentre il modello a livelli, che vieta agli account privilegiati di accedere ai sistemi di livello inferiore, li interrompe tutti. È la ragione per cui Microsoft e le agenzie di sicurezza lo considerano la difesa principale di un dominio. Si noti anche che l'arco da Contabilita a PC-CONTABILITA non compare in nessun percorso: non tutte le relazioni sono un rischio. Estensioni: assegnare un costo a ogni arco (per esempio la difficoltà di indovinare una password) e cercare il percorso di costo minimo con l'algoritmo di Dijkstra; calcolare l'insieme minimo di archi da togliere per separare i due nodi, che è un problema di taglio minimo; rappresentare il grafo con Graphviz.

### Rilevare gli attacchi alle identità

<p class="esercizio"><span class="lang">SQL</span><span class="liv">◆◆</span> Con SQLite, cerca negli eventi dei controller di dominio quattro attacchi classici: password spraying, Kerberoasting, aggiunta a un gruppo privilegiato e DCSync.</p>

Gli eventi normali (300 ticket di servizio cifrati con AES) sono generati con una CTE ricorsiva, come quelli del password spraying; gli altri sono scritti a mano. I codici sono quelli reali di Windows: 4771 per la preautenticazione Kerberos fallita, 4769 per la richiesta di un ticket di servizio con il tipo di cifratura (0x12 è AES-256, 0x17 è RC4), 4728 per l'aggiunta a un gruppo globale, 4662 per un'operazione su un oggetto della directory.

```sql
-- rilevamenti_ad.sql - quattro rilevamenti classici sugli eventi dei controller
-- di dominio (uso: sqlite3 < rilevamenti_ad.sql)
.mode column
.headers on
CREATE TABLE evento (ora TEXT, id INTEGER, soggetto TEXT, oggetto TEXT,
                     ip TEXT, dettaglio TEXT);

-- attività normale: ticket di servizio cifrati con AES (0x12), accessi riusciti
WITH RECURSIVE n(k) AS (SELECT 1 UNION ALL SELECT k + 1 FROM n WHERE k < 300)
INSERT INTO evento SELECT
  printf('2026-03-12 %02d:%02d:00', 8 + k / 60, k % 60), 4769,
  'utente' || (k % 25), 'cifs/srv-file', '10.1.2.' || (k % 25 + 10), '0x12'
FROM n;
-- password spraying: una password provata su 40 account diversi da un solo indirizzo
WITH RECURSIVE n(k) AS (SELECT 1 UNION ALL SELECT k + 1 FROM n WHERE k < 40)
INSERT INTO evento SELECT
  printf('2026-03-12 13:%02d:%02d', 10 + k / 10, (k * 7) % 60), 4771,
  'utente' || k, 'krbtgt', '10.1.9.50', 'preautenticazione fallita'
FROM n;
-- Kerberoasting: molti ticket di servizio con la vecchia cifratura RC4 (0x17)
INSERT INTO evento VALUES
 ('2026-03-12 13:31:02',4769,'c.costa','MSSQLSvc/db01','10.1.9.50','0x17'),
 ('2026-03-12 13:31:03',4769,'c.costa','HTTP/intranet','10.1.9.50','0x17'),
 ('2026-03-12 13:31:03',4769,'c.costa','svc.stampa','10.1.9.50','0x17'),
 ('2026-03-12 13:31:04',4769,'c.costa','svc.backup','10.1.9.50','0x17'),
 ('2026-03-12 13:31:05',4769,'c.costa','svc.web','10.1.9.50','0x17');
-- aggiunta a un gruppo privilegiato, di notte
INSERT INTO evento VALUES
 ('2026-03-13 02:13:40',4728,'svc.backup','Domain Admins','10.1.3.20','c.costa');
-- replica della directory richiesta da un computer che non è un controller (DCSync)
INSERT INTO evento VALUES
 ('2026-03-12 22:00:00',4662,'DC-02$','DS-Replication-Get-Changes','10.1.1.11',''),
 ('2026-03-13 02:20:11',4662,'svc.backup','DS-Replication-Get-Changes',
  '10.1.3.20','');
CREATE TABLE controller (account TEXT);
INSERT INTO controller VALUES ('DC-01$'), ('DC-02$');

.print '--- 1. password spraying: molti account diversi, pochi tentativi ciascuno'
SELECT ip, count(DISTINCT soggetto) AS account, count(*) AS tentativi,
       min(substr(ora, 12)) AS dalle, max(substr(ora, 12)) AS alle
FROM evento WHERE id IN (4625, 4771)
GROUP BY ip HAVING count(DISTINCT soggetto) >= 10;

.print ''
.print '--- 2. Kerberoasting: ticket RC4 per più servizi dallo stesso utente'
SELECT soggetto, count(DISTINCT oggetto) AS servizi,
       group_concat(oggetto, ' ') AS richiesti
FROM evento WHERE id = 4769 AND dettaglio = '0x17'
GROUP BY soggetto HAVING count(DISTINCT oggetto) >= 3;

.print ''
.print '--- 3. modifiche ai gruppi privilegiati'
SELECT ora, soggetto AS chi, dettaglio AS aggiunto, oggetto AS gruppo
FROM evento WHERE id IN (4728, 4732, 4756)
  AND oggetto IN ('Domain Admins', 'Enterprise Admins', 'Administrators');

.print ''
.print '--- 4. DCSync: replica richiesta da chi non è un controller di dominio'
SELECT ora, soggetto, ip FROM evento
WHERE id = 4662 AND oggetto LIKE 'DS-Replication-Get-Changes%'
  AND soggetto NOT IN (SELECT account FROM controller);
```

```text
--- 1. password spraying: molti account diversi, pochi tentativi ciascuno
ip         account  tentativi  dalle     alle
---------  -------  ---------  --------  --------
10.1.9.50  40       40         13:10:03  13:14:40

--- 2. Kerberoasting: ticket RC4 per più servizi dallo stesso utente
soggetto  servizi  richiesti
--------  -------  ---------------------------------------------------------
c.costa   5        MSSQLSvc/db01 HTTP/intranet svc.stampa svc.backup svc.web

--- 3. modifiche ai gruppi privilegiati
ora                  chi         aggiunto  gruppo
-------------------  ----------  --------  -------------
2026-03-13 02:13:40  svc.backup  c.costa   Domain Admins

--- 4. DCSync: replica richiesta da chi non è un controller di dominio
ora                  soggetto    ip
-------------------  ----------  ---------
2026-03-13 02:20:11  svc.backup  10.1.3.20
```

Ogni interrogazione cerca una **forma** dell'attività, non un singolo evento. Il password spraying non è un account con molti errori, che il blocco dopo cinque tentativi già gestirebbe, ma un indirizzo con un solo errore su quaranta account diversi. Il Kerberoasting non è una richiesta di ticket, cosa che avviene centinaia di volte al giorno, ma un utente che chiede in pochi secondi ticket RC4 per cinque servizi diversi. Le ultime due interrogazioni ricostruiscono la fine dell'attacco: alle 2:13 di notte `svc.backup` aggiunge `c.costa` a Domain Admins, e sette minuti dopo chiede la replica della directory, ottenendo le impronte di tutte le password del dominio. Estensioni: aggiungere una finestra temporale al rilevamento dello spraying; segnalare le modifiche ai gruppi privilegiati fuori dall'orario di lavoro con un punteggio più alto; aggiungere l'esca: un account con SPN che nessuno usa, per cui qualsiasi evento 4769 è un allarme.

### Verificare una baseline di configurazione

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆</span> Scrivi un programma che confronti le impostazioni di sicurezza raccolte da alcuni computer con una baseline, calcoli una percentuale di conformità pesata e indichi le impostazioni più spesso non conformi.</p>

Le impostazioni, che in un'organizzazione reale si raccolgono con Intune, con le Group Policy o con uno script PowerShell eseguito su ogni computer, sono in un file JSON; ogni voce della baseline ha un controllo, un peso e una motivazione.

```json
{
  "PC-RECEPTION": {"FirmaSMB": false, "LLMNR": true, "NTLM": 3, "LAPS": false,
                   "CredGuard": false, "Audit": false, "Defender": true},
  "PC-IT":        {"FirmaSMB": true, "LLMNR": false, "NTLM": 5, "LAPS": true,
                   "CredGuard": true, "Audit": true, "Defender": true},
  "SRV-FILE":     {"FirmaSMB": true, "LLMNR": true, "NTLM": 5, "LAPS": true,
                   "CredGuard": false, "Audit": true, "Defender": true},
  "SRV-WEB":      {"FirmaSMB": false, "LLMNR": false, "NTLM": 1, "LAPS": false,
                   "CredGuard": false, "Audit": false, "Defender": false}
}
```

```javascript
// baseline.mjs - confronta le impostazioni di sicurezza dei computer con una baseline
// uso: node baseline.mjs configurazioni.json
import { readFileSync } from "node:fs";

const BASELINE = [  // [impostazione, valore atteso, peso, perché]
  ["FirmaSMB", (v) => v === true, 3, "impedisce l'inoltro delle autenticazioni SMB"],
  ["LLMNR", (v) => v === false, 2, "evita risposte false alla risoluzione dei nomi"],
  ["NTLM", (v) => v >= 5, 3, "livello 5: solo NTLMv2, mai LM e NTLMv1"],
  ["LAPS", (v) => v === true, 3, "password dell'admin locale diversa ovunque"],
  ["CredGuard", (v) => v === true, 2, "protegge le credenziali in memoria"],
  ["Audit", (v) => v === true, 1, "registra i processi, evento 4688"],
  ["Defender", (v) => v === true, 3, "antimalware attivo"],
];
const conf = JSON.parse(readFileSync(process.argv[2], "utf8"));
const massimo = BASELINE.reduce((s, [, , p]) => s + p, 0);

console.log("computer       conformità  da correggere");
const mancanti = {};
for (const [pc, imp] of Object.entries(conf)) {
  const errate = BASELINE.filter(([k, ok]) => !ok(imp[k]));
  const punti = massimo - errate.reduce((s, [, , p]) => s + p, 0);
  errate.forEach(([k]) => (mancanti[k] = (mancanti[k] ?? 0) + 1));
  const perc = `${Math.round((100 * punti) / massimo)}%`.padStart(4);
  const elenco = errate.map(([k]) => k).join(", ") || "-";
  console.log(`${pc.padEnd(14)} ${perc}        ${elenco}`);
}
console.log("\nimpostazioni più spesso non conformi:");
for (const [k, n] of Object.entries(mancanti).sort((a, b) => b[1] - a[1])) {
  const motivo = BASELINE.find(([b]) => b === k)[3];
  console.log(`  ${k.padEnd(16)} ${n} computer  (${motivo})`);
}
```

```text
computer       conformità  da correggere
PC-RECEPTION    18%        FirmaSMB, LLMNR, NTLM, LAPS, CredGuard, Audit
PC-IT          100%        -
SRV-FILE        76%        LLMNR, CredGuard
SRV-WEB         12%        FirmaSMB, NTLM, LAPS, CredGuard, Audit, Defender

impostazioni più spesso non conformi:
  CredGuard        3 computer  (protegge le credenziali in memoria)
  FirmaSMB         2 computer  (impedisce l'inoltro delle autenticazioni SMB)
  LLMNR            2 computer  (evita risposte false alla risoluzione dei nomi)
  NTLM             2 computer  (livello 5: solo NTLMv2, mai LM e NTLMv1)
  LAPS             2 computer  (password dell'admin locale diversa ovunque)
  Audit            2 computer  (registra i processi, evento 4688)
  Defender         1 computer  (antimalware attivo)
```

Solo il PC del reparto IT è pienamente conforme; il server web, con l'antivirus disattivato, NTLMv1 ammesso e senza LAPS, è il sistema più debole della rete, e non a caso compare nel secondo percorso del laboratorio sui grafi. Il riepilogo finale indica le correzioni da fare per prime: attivare Credential Guard sui tre computer che ne sono privi, e distribuire con una sola GPO la firma SMB, la disattivazione di LLMNR e il livello NTLM corretto. Estensioni: leggere la baseline da un file, invece di scriverla nel codice; produrre un rapporto HTML con i computer ordinati per conformità; confrontare due raccolte successive e mostrare i miglioramenti e le regressioni.

## !Progetto del capitolo

!!! progetto "Progetto: un dominio di laboratorio da mettere in sicurezza"
    **Obiettivo.** Costruire un piccolo dominio Active Directory in macchine virtuali, valutarne la sicurezza e migliorarla in modo misurabile.

    **Requisiti.**

    1. Un dominio con un controller (Windows Server in versione di valutazione), un server membro e due client, in una rete virtuale isolata, popolato con almeno 30 utenti, gruppi e UO realistici e con alcune configurazioni deboli introdotte dall'insegnante.
    2. La raccolta delle relazioni del dominio con BloodHound Community Edition e l'elenco dei percorsi verso Domain Admins.
    3. Il controllo di igiene degli account del laboratorio, eseguito direttamente con il modulo ActiveDirectory, e la verifica di una baseline di configurazione.
    4. Un piano di correzione ordinato per efficacia, e la sua applicazione: modello a livelli con account separati, LAPS, gMSA per i servizi, Protected Users, GPO di indurimento.
    5. La configurazione della registrazione degli eventi sui DC e almeno tre regole di rilevamento verificate con emulazioni sicure.
    6. Una nuova raccolta con BloodHound e il confronto prima/dopo.

    **Consegna.** La documentazione dell'ambiente, il piano di correzione, gli script e una relazione con il confronto dei percorsi d'attacco.

    **Valutazione suggerita.** Analisi iniziale (25%), correzioni (35%), rilevamento (20%), relazione e confronto (20%).

## !Soluzioni degli esercizi di teoria

1. Il SID dell'utente, i SID dei gruppi, i privilegi e il livello di integrità. Quando il processo apre un file, il sistema confronta i SID del token con le voci della DACL del file e concede l'accesso richiesto solo se è permesso e non esplicitamente negato; il livello di integrità impedisce inoltre a un processo di scrivere su oggetti di livello più alto.
2. Perché conserva in memoria le credenziali di tutti gli utenti che hanno una sessione sul computer, comprese quelle degli amministratori; chi lo legge può riusarle su altri sistemi. Lo proteggono la protezione LSA, Credential Guard e il controllo delle applicazioni; nessuna basta da sola perché un attaccante con privilegi elevati può tentare di disattivarle, e soprattutto le credenziali non dovrebbero proprio trovarsi lì: serve il modello a livelli.
3. Il dominio è un'unità amministrativa con la propria base di dati; un albero è un insieme di domini con uno spazio di nomi contiguo; una foresta raccoglie uno o più alberi con schema e configurazione comuni; un'UO è un contenitore dentro un dominio per organizzare oggetti, delegare e collegare policy. I domini di una foresta condividono configurazione e trust impliciti, e un amministratore di un dominio può arrivare a controllare la foresta: per questo il vero confine è la foresta.
4. Il client chiede un TGT al servizio di autenticazione del KDC dimostrando di conoscere la password con la preautenticazione; poi presenta il TGT al servizio dei ticket e chiede un ticket per il servizio `cifs` del file server; infine presenta il ticket al file server, che lo decifra con la propria chiave e legge identità e gruppi. Gli orologi devono essere sincronizzati perché ticket e preautenticazione contengono marche temporali, che servono a impedire il riuso di messaggi registrati.
5. Perché qualsiasi utente autenticato può chiedere un ticket per qualsiasi SPN, e il ticket è cifrato con una chiave derivata dalla password dell'account del servizio. È pericoloso quando quell'account è un utente con una password debole, perché il ticket si attacca fuori linea, e ancor più se è cifrato con RC4 e se l'account ha privilegi elevati. Si previene con gMSA, password lunghe e casuali, solo AES, privilegi minimi per gli account di servizio e monitoraggio degli eventi 4769.
6. Perché nel protocollo NTLM l'impronta stessa basta per calcolare le risposte alle sfide: chi la possiede si autentica come l'utente senza conoscerne la password. Con un sale casuale diverso per ogni account, utenti con la stessa password avrebbero impronte diverse e i dizionari precalcolati sarebbero inutili; resterebbe però il problema del riuso dell'impronta nel protocollo.
7. Perché permettono di eseguire script, installare software e cambiare impostazioni su tutti i computer del dominio, in pochi minuti e con strumenti legittimi: sono il modo più rapido per distribuire un ransomware ovunque.
8. Le sue credenziali di livello 0 restano nella memoria del PC, che è esposto a phishing e navigazione: se il PC viene compromesso, l'attaccante ottiene il dominio. Organizzazione corretta: un account normale per posta e web, un account per l'amministrazione dei server e uno di livello 0 usato solo da una PAW per i controller di dominio, con appartenenza ai gruppi privilegiati concessa al bisogno.
9. A dare a ogni computer una password diversa, casuale e ruotata per l'amministratore locale, conservata nella directory con accesso controllato. Percorso interrotto: un attaccante ottiene i privilegi su un PC, ne estrae l'impronta dell'amministratore locale e, se la password è uguale ovunque, la usa per accedere a tutti gli altri PC, finché ne trova uno con la sessione di un amministratore del dominio.
10. Spraying: molti 4771 o 4625 su account diversi dalla stessa origine in poco tempo. Kerberoasting: molti 4769 con cifratura RC4 (0x17) per servizi diversi richiesti dallo stesso utente. Domain Admins: un evento 4728 sul gruppo. DCSync: un evento 4662 con i diritti di replica della directory eseguito da un account che non è un controller di dominio.
11. Perché mostra le combinazioni di relazioni, ciascuna apparentemente innocua, che portano al controllo del dominio, e permette di valutare quali correzioni interrompono più percorsi. Nel laboratorio tutti i percorsi passano per una sessione di un account privilegiato su un computer meno protetto: il modello a livelli elimina tutti gli archi di quel tipo insieme, mentre le altre correzioni tolgono un solo arco ciascuna.
12. LLMNR e NetBIOS permettono a qualsiasi computer della rete di rispondere a una richiesta di risoluzione di un nome che il DNS non conosce: un attaccante può fingersi il server cercato e ricevere i tentativi di autenticazione NTLM delle vittime. La firma SMB obbligatoria impedisce di inoltrare quelle autenticazioni verso un altro server per accedervi al posto della vittima.
13. Un account esca, per esempio con un SPN e un nome appetibile, che nessun processo legittimo usa. Poiché nessuno ha motivo di usarlo, qualsiasi richiesta di ticket o tentativo di accesso che lo riguarda indica quasi certamente un'esplorazione o un attacco.
14. Il dominio conserva la chiave attuale e quella precedente di `krbtgt`, e accetta i ticket cifrati con entrambe: un solo cambio lascerebbe validi i TGT falsificati con la chiave rubata. Il secondo cambio si fa dopo che la prima modifica si è replicata e i ticket legittimi sono scaduti. Il ripristino della foresta conviene quando l'attaccante ha avuto il controllo del dominio a lungo e potrebbe aver lasciato altre forme di persistenza (account, permessi, certificati, GPO) impossibili da individuare con certezza.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 18 ore: sicurezza di Windows (3 ore), struttura di Active Directory e Group Policy (3 ore), Kerberos e NTLM (4 ore), percorsi d'attacco e rilevamento (4 ore), difese e ripristino (4 ore), più il laboratorio e il progetto.
    - **Prerequisiti**: processi e permessi del capitolo 2, PowerShell del capitolo 20, identità e autenticazione del capitolo 28, grafi del capitolo 4, SOC del capitolo 33.
    - **Un dominio per la classe**: un laboratorio con un controller e due client in macchine virtuali, preparato una volta e ripristinato da un'istantanea, permette esercitazioni ripetibili; esistono progetti open source che creano automaticamente domini volutamente vulnerabili per l'addestramento, da usare solo in reti isolate.
    - **Kerberos con le mani**: far mettere in scena il protocollo alla classe, con studenti nel ruolo di client, KDC e servizio e buste chiuse come ticket, chiarisce in mezz'ora il ruolo delle chiavi e del TGT.
    - **Collegamenti con la realtà**: i rapporti pubblici sugli attacchi ransomware, come quelli del CSIRT Italia e delle agenzie internazionali, descrivono quasi sempre la conquista di Active Directory; analizzarne uno con la tabella delle tecniche è un ottimo esercizio.
    - **Errori comuni**: considerare UAC una barriera di sicurezza; usare l'account di amministratore del dominio per le attività quotidiane; credere che cambiare una volta la password di `krbtgt` basti; pensare che il cloud renda Active Directory irrilevante.
    - **Verifica**: esercizi 1, 3, 4, 7, 9 e 13 per lo scritto; 2, 5, 6, 8, 10–12 e 14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- Microsoft, *Securing privileged access* e *Enterprise access model*, documentazione su learn.microsoft.com, con il modello a livelli e le postazioni dedicate.
- Microsoft, *Best Practices for Securing Active Directory* e *Active Directory Forest Recovery Guide*.
- ANSSI, *Points de contrôle Active Directory* e i rapporti delle agenzie dei Five Eyes, come *Detecting and Mitigating Active Directory Compromises* (2024).
- SpecterOps, documentazione di BloodHound Community Edition e il rapporto *Certified Pre-Owned* sui rischi di AD CS.
- Microsoft, *Security baselines* e CIS Benchmarks per Windows e Windows Server.
- J. Lambert, *Defenders think in lists. Attackers think in graphs. As long as this is true, attackers win*, 2015, il breve testo che ha cambiato il modo di pensare alla difesa dei domini.

