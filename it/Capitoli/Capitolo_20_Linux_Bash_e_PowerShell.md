<p class="lead">Chi lavora nell'informatica passa gran parte del tempo davanti a una riga di comando: per amministrare server, automatizzare compiti ripetitivi, analizzare registri, configurare reti, distribuire applicazioni, indagare su un incidente. Linux fa girare la quasi totalità dei server web, del cloud, dei supercalcolatori, dei telefoni Android e dei dispositivi embedded, e la sua shell più diffusa è Bash; Windows domina invece nelle postazioni aziendali e nei domini Active Directory, amministrati con PowerShell. Questo capitolo presenta Linux dal punto di vista di chi lo amministra, le due shell e i loro modelli molto diversi, testo contro oggetti, l'automazione dei compiti e la sicurezza: come si protegge un sistema, come un attaccante cerca di ottenere privilegi più alti, e perché le shell sono anche tra gli strumenti preferiti degli attaccanti.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - orientarti nel file system di Linux e gestire utenti, gruppi e permessi, compresi i bit speciali;
    - controllare processi, servizi systemd, pacchetti, rete e registri di sistema;
    - usare la shell Bash con pipeline, redirezioni, variabili, espansioni e virgolette, e scrivere script robusti;
    - elaborare testo con `grep`, `sed`, `awk`, `sort`, `find`, `xargs` e `jq`;
    - usare PowerShell e la sua pipeline di oggetti per amministrare sistemi Windows e Linux;
    - automatizzare compiti con cron, i timer di systemd e l'Utilità di pianificazione;
    - rendere più sicuro un server Linux, riconoscere i vettori di escalation dei privilegi e l'uso malevolo delle shell.

## Linux

### Da Unix a Linux

Unix nacque ai Bell Labs nel 1969 per opera di Ken Thompson e Dennis Ritchie, e dal 1973 fu riscritto in C (capitolo 13). La sua filosofia è rimasta un modello: programmi piccoli che fanno una cosa sola e la fanno bene, che comunicano attraverso flussi di testo e si combinano tra loro; tutto è un file, compresi dispositivi e processi. Nel 1983 Richard Stallman avviò il progetto **GNU**, per costruire un sistema operativo libero compatibile con Unix, e nel 1989 pubblicò la licenza GPL; nel 1991 lo studente finlandese **Linus Torvalds** pubblicò il nucleo di un sistema operativo per il suo PC, **Linux**, che unito agli strumenti GNU formò un sistema completo e libero.

Una **distribuzione** riunisce il kernel, le librerie, gli strumenti, un gestore di pacchetti e una politica di aggiornamento. Le famiglie principali sono **Debian** e le sue derivate (**Ubuntu**, Linux Mint, **Kali Linux** per i test di sicurezza), con i pacchetti `.deb` e lo strumento `apt`; **Red Hat Enterprise Linux** e i suoi derivati e affini (**Fedora**, Rocky Linux, AlmaLinux), con i pacchetti `.rpm` e `dnf`; **Arch Linux**, aggiornata continuamente; **Alpine**, minimale, molto usata nei container. Le distribuzioni per i server offrono versioni a lungo supporto, aggiornate solo con correzioni di sicurezza per cinque o dieci anni.

### Il file system

Linux ha un unico albero di directory che parte dalla radice `/`, in cui i diversi dischi e partizioni vengono **montati** in punti qualsiasi. La struttura segue lo standard **FHS** (*Filesystem Hierarchy Standard*): conoscerla permette di trovare subito configurazioni, registri, programmi e dati su qualsiasi distribuzione, ed è la prima cosa che si esplora quando si analizza un sistema compromesso.

<figure>
<img src="fig/c20_fhs.svg" alt="">
<figcaption>Figura – Le directory principali del file system di Linux secondo lo standard FHS: programmi in <code>/usr</code>, configurazioni in <code>/etc</code>, dati variabili e registri in <code>/var</code>, file degli utenti in <code>/home</code>, file temporanei in <code>/tmp</code>, file system virtuali del kernel in <code>/proc</code> e <code>/sys</code>.</figcaption>
</figure>

Le directory `/proc` e `/sys` non esistono sul disco: sono generate dal kernel e mostrano come file lo stato del sistema. `/proc/cpuinfo` descrive il processore, `/proc/<pid>/` contiene le informazioni di ogni processo (la riga di comando, le variabili d'ambiente, i file aperti, la mappa della memoria), `/sys/class/net/` le interfacce di rete. Anche i dispositivi sono file, in `/dev`: `/dev/sda` è un disco, `/dev/null` scarta tutto ciò che vi si scrive, `/dev/urandom` restituisce byte casuali.

### Utenti, gruppi e permessi

Ogni processo e ogni file appartengono a un **utente** e a un **gruppo**, identificati da numeri (UID e GID) e descritti nei file `/etc/passwd` e `/etc/group`; gli hash delle password stanno in `/etc/shadow`, leggibile solo dall'amministratore. L'utente **root** (UID 0) ha tutti i poteri. Per non usarlo direttamente, gli amministratori lavorano con il proprio utente ed eseguono i singoli comandi privilegiati con **`sudo`**, che verifica le regole del file `/etc/sudoers` e registra ogni uso.

Ogni file ha tre gruppi di **permessi**, per il proprietario, per il gruppo e per tutti gli altri, ciascuno formato da lettura (`r`), scrittura (`w`) ed esecuzione (`x`). Su una directory, `r` permette di elencarne il contenuto, `w` di creare e cancellare file, `x` di attraversarla. I permessi si scrivono spesso in ottale, con un numero per gruppo (lettura 4, scrittura 2, esecuzione 1): `640` significa `rw-r-----`, cioè lettura e scrittura per il proprietario, sola lettura per il gruppo, nulla per gli altri.

| Comando | Effetto |
|---|---|
| `ls -l report.txt` | mostra permessi, proprietario, gruppo: `-rw-r----- 1 anna docenti …` |
| `chmod 640 report.txt` | imposta i permessi in ottale |
| `chmod u+x script.sh` | aggiunge l'esecuzione per il proprietario |
| `chown anna:docenti report.txt` | cambia proprietario e gruppo |
| `umask 027` | i nuovi file non avranno permessi per gli "altri" |

Tre **bit speciali** completano il modello. Il bit **setuid** su un eseguibile lo fa girare con i privilegi del proprietario del file invece che di chi lo lancia: `/usr/bin/passwd` è di root e ha il setuid (`-rwsr-xr-x`, ottale `4755`), perché un utente normale deve poter modificare il proprio hash in `/etc/shadow`. Il **setgid** fa lo stesso con il gruppo e, su una directory, fa ereditare il gruppo ai nuovi file. Lo **sticky bit** su una directory scrivibile da tutti, come `/tmp` (`drwxrwxrwt`, ottale `1777`), impedisce a un utente di cancellare i file degli altri. I programmi setuid di root sono un bersaglio classico degli attaccanti, come si vedrà nella sezione sulla sicurezza.

Il modello tradizionale è stato esteso nel tempo: le **ACL** (`setfacl`, `getfacl`) assegnano permessi a utenti e gruppi specifici; le **capability** dividono i poteri di root in parti separate, per esempio `cap_net_bind_service` per aprire le porte sotto la 1024 senza essere root; i sistemi di **controllo degli accessi obbligatorio**, **SELinux** (Red Hat) e **AppArmor** (Ubuntu, Debian), limitano ciò che ogni programma può fare anche se viene compromesso, indipendentemente dai permessi dei file.

### Processi, servizi e registri

Ogni programma in esecuzione è un **processo** con un identificativo (PID), un processo genitore, un utente e uno stato (capitolo 2). `ps aux` elenca tutti i processi, `top` e `htop` li mostrano in tempo reale, `pstree` ne disegna la gerarchia. I processi comunicano con i **segnali**: `kill -TERM 1234` chiede a un processo di terminare in modo ordinato, `kill -KILL` lo termina immediatamente senza possibilità di reazione, `kill -HUP` chiede tradizionalmente a un servizio di ricaricare la configurazione.

Sulla maggior parte delle distribuzioni moderne il primo processo, con PID 1, è **systemd**, che avvia e sorveglia i **servizi** (le *unità*) descritti da file di configurazione dichiarativi. `systemctl` li controlla, e il **journal** di systemd raccoglie i registri di tutti i servizi, consultabili con `journalctl`. I file di registro tradizionali stanno in `/var/log`: `auth.log` (o `secure` sulle distribuzioni Red Hat) registra accessi e uso di `sudo`, ed è il primo file che si guarda in caso di sospetta intrusione.

```text
systemctl status nginx              # stato, PID, ultime righe del registro
sudo systemctl restart nginx        # riavvio del servizio
sudo systemctl enable --now nginx   # avvio subito e a ogni accensione
journalctl -u ssh --since "1 hour ago"     # registri di un servizio
journalctl -p err -b                # errori dall'ultimo avvio
```

### Pacchetti e rete

Il software si installa dal **gestore di pacchetti** della distribuzione, che scarica i pacchetti firmati dai repository ufficiali, ne risolve le dipendenze e li aggiorna tutti insieme: `sudo apt update && sudo apt upgrade` su Debian e Ubuntu, `sudo dnf upgrade` su Fedora e Red Hat. Installare software da fonti esterne, con script scaricati ed eseguiti direttamente (`curl … | sh`), salta tutte queste verifiche e va fatto solo con fonti di cui ci si fida pienamente.

Gli strumenti di rete moderni (capitoli 7 e 8) sono `ip addr` e `ip route` per indirizzi e instradamento, `ss -tulpn` per vedere quali programmi ascoltano su quali porte, `ping` e `traceroute` per la raggiungibilità, `dig` per il DNS, `curl` per HTTP, `ssh` e `scp` per l'accesso remoto e la copia di file, `tcpdump` per catturare il traffico. Gli strumenti storici `ifconfig`, `netstat` e `route` sono considerati obsoleti, ma si incontrano ancora spesso.

## La shell Bash

### Comandi, pipeline e redirezioni

La **shell** è il programma che legge i comandi, li interpreta e avvia i processi. **Bash** (*Bourne Again Shell*), scritta per il progetto GNU nel 1989, è la shell predefinita della maggior parte delle distribuzioni; macOS usa oggi Zsh, molto simile. Ogni processo ha tre flussi standard: l'**input standard** (0), l'**output standard** (1) e l'**errore standard** (2). La shell permette di ridirigerli verso file e di collegare l'output di un comando all'input del successivo con la **pipeline** `|`, realizzando la filosofia di Unix: piccoli programmi combinati.

<figure>
<img src="fig/c20_pipeline.svg" alt="">
<figcaption>Figura – Una pipeline: i tre comandi sono processi distinti eseguiti in parallelo, collegati da pipe del kernel; l'output standard di ciascuno diventa l'input del successivo, mentre gli errori seguono un flusso separato e possono essere ridiretti in un file.</figcaption>
</figure>

| Sintassi | Significato |
|---|---|
| `cmd > file` | output su file (sovrascrive) |
| `cmd >> file` | output aggiunto in fondo al file |
| `cmd 2> errori.txt` | errori su file |
| `cmd > tutto.txt 2>&1` | output ed errori nello stesso file |
| `cmd < file` | input da file |
| `cmd1 \| cmd2` | output di cmd1 come input di cmd2 |
| `cmd1 && cmd2` | cmd2 solo se cmd1 riesce |
| `cmd1 \|\| cmd2` | cmd2 solo se cmd1 fallisce |
| `$(cmd)` | sostituisce il comando con il suo output |

Ogni comando termina con un **codice di uscita**: 0 significa successo, qualsiasi altro valore un errore. La variabile `$?` contiene il codice dell'ultimo comando, e su di esso si basano `&&`, `||`, `if` e `while`.

### Variabili, espansioni e virgolette

Le variabili si assegnano senza spazi (`nome=valore`) e si leggono con `$nome` o `${nome}`; le **variabili d'ambiente** (esportate con `export`) vengono ereditate dai processi figli, come `PATH`, l'elenco delle directory in cui la shell cerca i programmi. Prima di eseguire un comando, Bash applica una serie di **espansioni**: le parentesi graffe (`file{1..3}.txt`), la tilde (`~`), le variabili, la sostituzione dei comandi (`$(date +%F)`), l'aritmetica (`$(( 2 ** 10 ))`), la **divisione in parole** dei risultati non protetti da virgolette e infine i **caratteri jolly** (`*.log`).

Le virgolette sono la parte della sintassi di Bash che causa più errori, anche di sicurezza. Tra **apici singoli** nulla viene espanso; tra **virgolette doppie** le variabili e i comandi vengono espansi, ma il risultato resta un'unica parola; senza virgolette il valore di una variabile viene diviso negli spazi e i caratteri jolly vengono espansi.

```bash
file="relazione finale.txt"
rm $file          # SBAGLIATO: cerca di cancellare "relazione" e "finale.txt"
rm "$file"        # corretto: un solo argomento
echo '$HOME'      # stampa letteralmente $HOME
echo "$HOME"      # stampa /home/anna
```

La regola pratica è mettere **sempre** le virgolette doppie attorno a variabili e sostituzioni di comandi (`"$var"`, `"$(cmd)"`), salvo quando si vuole esplicitamente la divisione in parole.

### Script

Uno **script** è un file di testo che inizia con la riga `#!/usr/bin/env bash` (lo *shebang*, che indica l'interprete) e reso eseguibile con `chmod +x`. Bash ha le strutture di controllo consuete, con una sintassi propria: le condizioni si scrivono con `[[ … ]]` (confronti tra stringhe, test sui file come `-f`, `-d`, `-r`) o con `(( … ))` per l'aritmetica.

```bash
#!/usr/bin/env bash
# backup.sh - archivia una cartella con la data nel nome
set -euo pipefail                  # ferma lo script al primo errore

sorgente=${1:?"uso: $0 cartella [destinazione]"}
destinazione=${2:-/var/backups}
[[ -d "$sorgente" ]] || { echo "non è una cartella: $sorgente" >&2; exit 1; }

archivio="$destinazione/$(basename "$sorgente")-$(date +%F).tar.gz"
tar -czf "$archivio" -C "$(dirname "$sorgente")" "$(basename "$sorgente")"
echo "creato $archivio ($(du -h "$archivio" | cut -f1))"

# conserva solo gli ultimi 7 archivi di questa cartella
ls -1t "$destinazione/$(basename "$sorgente")"-*.tar.gz | tail -n +8 | xargs -r rm --
```

La riga `set -euo pipefail` è la prima di ogni script serio: `-e` termina lo script quando un comando fallisce, `-u` tratta come errore l'uso di una variabile non definita (che altrimenti varrebbe la stringa vuota: un `rm -rf "$cartella/"` con la variabile vuota diventerebbe `rm -rf /`), e `pipefail` fa fallire una pipeline se fallisce uno qualsiasi dei suoi comandi, non solo l'ultimo. Lo strumento **ShellCheck** analizza gli script e segnala virgolette mancanti, errori di sintassi e costrutti pericolosi: andrebbe eseguito su ogni script prima dell'uso. Quando uno script supera qualche decina di righe o richiede strutture dati, conviene passare a Python (capitolo 12).

### Elaborare testo

Gran parte del lavoro con la shell consiste nel filtrare e trasformare testo: registri, file CSV, output di altri comandi. Gli strumenti fondamentali sono pochi e vanno conosciuti bene.

- **`grep`** cerca righe che corrispondono a un'espressione regolare (capitolo 5): `-i` ignora maiuscole e minuscole, `-v` inverte la selezione, `-r` cerca nelle directory, `-o` stampa solo la parte trovata, `-E` usa le espressioni regolari estese, `-c` conta.
- **`sed`** trasforma il testo riga per riga, soprattutto con le sostituzioni: `sed 's/vecchio/nuovo/g'`.
- **`awk`** è un piccolo linguaggio per i dati organizzati in campi: `awk -F: '$3 >= 1000 {print $1}' /etc/passwd` stampa i nomi degli utenti con UID di almeno 1000.
- **`cut`**, **`sort`**, **`uniq -c`**, **`head`**, **`tail`**, **`wc`**, **`tr`** estraggono colonne, ordinano, contano le ripetizioni, prendono l'inizio o la fine, contano righe e parole, convertono caratteri; `tail -f` segue un registro mentre cresce.
- **`find`** cerca file per nome, tipo, dimensione, data, proprietario o permessi, e **`xargs`** trasforma il suo output negli argomenti di un altro comando.
- **`jq`** interroga e trasforma i documenti JSON, ormai il formato dei registri di molti servizi e delle risposte di tutte le API.

```bash
# i dieci indirizzi con più tentativi di accesso SSH falliti
grep "Failed password" /var/log/auth.log \
  | grep -oE "from [0-9.]+" | cut -d' ' -f2 \
  | sort | uniq -c | sort -rn | head

# i file modificati nelle ultime 24 ore sotto /etc, con data e dimensione
sudo find /etc -type f -mtime -1 -printf '%TY-%Tm-%Td %TH:%TM %s %p\n' | sort

# dalla risposta JSON di un'API, i nomi dei repository con più di 100 stelle
curl -s "https://api.github.com/users/torvalds/repos" \
  | jq -r '.[] | select(.stargazers_count > 100) | .name'
```

## PowerShell

### Una shell a oggetti

Nel 2002 Jeffrey Snover, architetto di Microsoft, scrisse il *Monad Manifesto*, in cui proponeva per Windows una shell diversa da quelle di Unix: invece di passare testo da un comando all'altro, da interpretare ogni volta con `grep`, `cut` e `awk`, i comandi si sarebbero scambiati **oggetti** .NET (capitolo 16), con proprietà e metodi tipizzati. Il progetto divenne **PowerShell** 1.0 nel 2006 ed è oggi lo strumento di amministrazione di Windows, di Active Directory, di Exchange e di Microsoft 365 e Azure. Dal 2016 PowerShell è open source e multipiattaforma: la versione 7, basata su .NET moderno, gira su Windows, Linux e macOS e convive con la vecchia Windows PowerShell 5.1, ancora inclusa in Windows.

I comandi di PowerShell si chiamano **cmdlet** e seguono la convenzione **Verbo-Nome**, con un elenco di verbi approvati: `Get-Process`, `Stop-Service`, `New-Item`, `Set-Content`, `Remove-ADUser`. La convenzione rende i comandi prevedibili, e il sistema di aiuto li rende esplorabili: `Get-Command *-Service` elenca i comandi che riguardano i servizi, `Get-Help Get-Process -Examples` mostra esempi d'uso, e `Get-Member` elenca proprietà e metodi degli oggetti che un comando restituisce. Molti comandi hanno alias familiari (`ls`, `dir`, `cd`, `cat`, `ps`), utili in modo interattivo ma da evitare negli script.

<figure>
<img src="fig/c20_oggetti.svg" alt="">
<figcaption>Figura – Testo contro oggetti: in Bash ogni comando produce righe di testo che il successivo deve scomporre in campi; in PowerShell la pipeline trasporta oggetti con proprietà tipizzate, che i comandi successivi filtrano, ordinano e selezionano per nome.</figcaption>
</figure>

### La pipeline di oggetti

La differenza con Bash si apprezza su un compito semplice: i tre processi che usano più memoria, tra quelli che superano i 50 MB.

```powershell
Get-Process |
    Where-Object WorkingSet -gt 50MB |
    Sort-Object WorkingSet -Descending |
    Select-Object -First 3 Name, Id,
        @{ Name = 'MB'; Expression = { [math]::Round($_.WorkingSet / 1MB) } }
```

Non c'è alcuna analisi del testo: `WorkingSet` è una proprietà numerica dell'oggetto `System.Diagnostics.Process`, confrontata con un numero (`50MB` è un letterale che PowerShell converte in byte), e la proprietà calcolata `MB` è definita con un blocco di codice in cui `$_` indica l'oggetto corrente. La formattazione in tabella avviene solo alla fine, quando gli oggetti arrivano allo schermo. Gli oggetti si possono anche esportare direttamente in formati strutturati con `Export-Csv`, `ConvertTo-Json` e `Export-Clixml`, e reimportare con i comandi corrispondenti.

### Il linguaggio

PowerShell è un linguaggio di programmazione completo. Le variabili iniziano con `$`, gli operatori di confronto sono parole (`-eq`, `-ne`, `-gt`, `-lt`, `-like` con i caratteri jolly, `-match` con le espressioni regolari, `-contains`), e le stringhe tra virgolette doppie espandono le variabili e le espressioni `$(…)`. Gli array si scrivono `@(1, 2, 3)`, i dizionari `@{ nome = 'Anna'; classe = '5A' }`. Le funzioni avanzate dichiarano i parametri con tipi, validazioni e aiuto integrato, e si comportano come veri cmdlet; gli errori si gestiscono con `try`/`catch`/`finally`.

```powershell
function Test-Porta {
    [CmdletBinding()]
    param(
        [Parameter(Mandatory, ValueFromPipeline)] [string] $Server,
        [ValidateRange(1, 65535)] [int] $Porta = 443,
        [int] $TimeoutMs = 1000
    )
    process {                                  # eseguito per ogni oggetto in arrivo
        $client = [System.Net.Sockets.TcpClient]::new()
        try {
            $aperta = $client.ConnectAsync($Server, $Porta).Wait($TimeoutMs)
        } catch {
            $aperta = $false                       # nome inesistente o rete assente
        } finally {
            $client.Dispose()
        }
        [pscustomobject]@{ Server = $Server; Porta = $Porta; Aperta = $aperta }
    }
}

'example.org', 'localhost' | Test-Porta -Porta 443
```

I **provider** presentano risorse diverse come se fossero file system: oltre ai dischi, il registro di Windows (`HKLM:\`), i certificati (`Cert:\`), le variabili d'ambiente (`Env:\`); gli stessi comandi `Get-ChildItem` e `Get-ItemProperty` funzionano su tutti. Il **remoting** esegue comandi su molti computer contemporaneamente, tramite WinRM in un dominio Windows o tramite SSH: `Invoke-Command -ComputerName pc01, pc02 -ScriptBlock { Get-Service spooler }` restituisce oggetti da entrambi i computer, ciascuno con la proprietà `PSComputerName`.

### Bash e PowerShell a confronto

| Aspetto | Bash | PowerShell |
|---|---|---|
| Dati nella pipeline | testo, righe e campi | oggetti .NET tipizzati |
| Nomi dei comandi | brevi, storici (`ls`, `grep`, `awk`) | Verbo-Nome (`Get-ChildItem`, `Select-String`) |
| Confronti | `-eq` per numeri, `==` per stringhe dentro `[[ ]]` | `-eq`, `-gt`, `-like`, `-match` per tutto |
| Maiuscole e minuscole | distinte | ignorate in comandi, variabili e confronti predefiniti |
| Gestione degli errori | codici di uscita, `set -e` | eccezioni, `try`/`catch`, `$ErrorActionPreference` |
| Punti di forza | elaborazione di testo, strumenti di Unix, ubiquità sui server | amministrazione di Windows, AD e cloud Microsoft, dati strutturati |

Le due shell non sono in competizione: chi amministra sistemi o lavora nella sicurezza deve conoscerle entrambe, perché un'infrastruttura reale contiene server Linux e postazioni e domini Windows, e un incidente attraversa spesso entrambi.

## Automazione

Il valore delle shell sta nell'automazione: un compito eseguito più di due volte va trasformato in uno script, e uno script da eseguire periodicamente va pianificato. Su Linux il pianificatore storico è **cron**: ogni utente ha una tabella (`crontab -e`) in cui ogni riga indica minuto, ora, giorno del mese, mese, giorno della settimana e comando. I **timer di systemd** sono un'alternativa moderna, con registrazione nel journal, dipendenze tra servizi e recupero delle esecuzioni perse a computer spento. Su Windows si usa l'**Utilità di pianificazione** (*Task Scheduler*), gestibile anche da PowerShell con `Register-ScheduledTask`.

```text
# crontab: minuto ora giorno mese giorno_settimana comando
30 2 * * *   /usr/local/bin/backup.sh /srv/www /var/backups   # ogni notte alle 2:30
*/5 * * * *  /usr/local/bin/controlla-disco.sh                # ogni 5 minuti
0 8 * * 1    /usr/local/bin/report-settimanale.sh             # lunedì alle 8
```

Quando i server sono decine o centinaia, gli script lasciano il posto alla **gestione della configurazione**: strumenti come **Ansible** (senza agenti, via SSH, con descrizioni in YAML), Puppet, Chef e SaltStack, o Desired State Configuration in PowerShell, descrivono lo stato desiderato dei sistemi (pacchetti installati, file di configurazione, servizi attivi, utenti) e lo applicano in modo **idempotente**: eseguire due volte la stessa configurazione non cambia nulla. Insieme all'*infrastructure as code* (capitolo 36), rendono i sistemi riproducibili, versionati e verificabili.

## La sicurezza dei sistemi e delle shell

### Rendere sicuro un server Linux

Il **rafforzamento** (*hardening*) di un server riduce la superficie d'attacco e limita i danni di una compromissione. Le misure fondamentali sono poche, e mancano sorprendentemente spesso.

- **Aggiornamenti** regolari, automatici per le correzioni di sicurezza (`unattended-upgrades` su Debian e Ubuntu, `dnf-automatic` su Red Hat), e riavvio quando cambia il kernel.
- **SSH** con le sole chiavi (`PasswordAuthentication no`), senza accesso diretto di root (`PermitRootLogin no`), con algoritmi moderni e, dove possibile, accessibile solo da una rete di amministrazione o tramite VPN; strumenti come **fail2ban** bloccano gli indirizzi che accumulano tentativi falliti.
- **Firewall** locale (nftables, o le interfacce semplificate `ufw` e `firewalld`) che lasci aperte solo le porte necessarie, verificate con `ss -tulpn`.
- **Minimo privilegio**: servizi eseguiti con utenti dedicati senza shell, nessuna regola `sudo` più ampia del necessario, nessun file di configurazione con segreti leggibile da tutti.
- **SELinux** o **AppArmor** attivi in modalità di applicazione, non disattivati al primo problema.
- **Registrazione** con **auditd** degli eventi rilevanti (uso di `sudo`, modifiche ai file di `/etc`, esecuzione di programmi) e invio dei registri a un sistema centrale, dove un attaccante con accesso al server non possa cancellarli (capitolo 33).

Gli standard come i **CIS Benchmark** e gli strumenti come **Lynis** e **OpenSCAP** verificano automaticamente centinaia di controlli e producono un rapporto con le correzioni consigliate.

### L'escalation dei privilegi

Un attaccante che ottiene l'accesso a un server, per esempio attraverso una vulnerabilità di un'applicazione web, si ritrova di solito con i privilegi di un utente di servizio come `www-data`. Il suo passo successivo è l'**escalation dei privilegi** verso root, cercando errori di configurazione che chi amministra deve conoscere per eliminarli.

- **Programmi setuid** che permettono di eseguire comandi: se un amministratore ha aggiunto il setuid a un programma come `find`, `vim` o `python3`, chiunque può ottenere una shell di root. Il progetto **GTFOBins** documenta centinaia di programmi comuni che possono essere abusati in questo modo.
- **Regole `sudo` troppo ampie**: `www-data ALL=(root) NOPASSWD: /usr/bin/less /var/log/*` sembra innocua, ma da `less` si può avviare una shell con `!sh`, e il carattere jolly permette di aprire anche file come `/var/log/../../etc/shadow`.
- **File e script scrivibili** eseguiti da root: uno script in `/etc/cron.d` o un servizio systemd che esegue un file modificabile da altri utenti.
- **`PATH` manipolabile**: uno script eseguito da root che chiama `tar` invece di `/usr/bin/tar`, in un contesto in cui l'attaccante può inserire nel `PATH` una propria directory, esegue il `tar` dell'attaccante.
- **Capability** assegnate con troppa generosità, gruppi privilegiati (`docker`, `lxd`, `disk`: appartenere al gruppo `docker` equivale di fatto a essere root), kernel non aggiornati con vulnerabilità note.

Strumenti come **LinPEAS** e **linux-exploit-suggester**, usati nei test di penetrazione (capitolo 32), automatizzano la ricerca di queste debolezze; il laboratorio del capitolo ne realizza una versione semplificata, utile anche ai difensori.

### Le shell come armi

Le shell sono strumenti potentissimi installati ovunque, e per questo sono tra i preferiti degli attaccanti. Una *reverse shell* in una sola riga di Bash o di PowerShell collega il sistema compromesso alla macchina dell'attaccante; script scaricati ed eseguiti direttamente in memoria non lasciano file su disco; programmi legittimi di Windows (`certutil`, `mshta`, `rundll32`, `regsvr32`), i cosiddetti **LOLBin** (*living off the land binaries*), vengono usati per scaricare ed eseguire codice senza introdurre eseguibili sospetti.

PowerShell, in particolare, è stato per anni lo strumento centrale di framework offensivi come Empire e PowerSploit, con comandi offuscati e codificati in Base64 (`powershell -enc …`). Microsoft ha risposto con meccanismi di difesa che chi amministra un dominio deve attivare (capitolo 35):

- il **registro dei blocchi di script** (*Script Block Logging*) e la **trascrizione**, che registrano il codice effettivamente eseguito, dopo la decodifica e il deoffuscamento;
- **AMSI**, che passa all'antivirus il codice degli script prima dell'esecuzione;
- la **modalità di linguaggio vincolato** (*Constrained Language Mode*), attivata automaticamente con le regole di controllo delle applicazioni (AppLocker o App Control for Business), che limita l'accesso alle classi .NET e alle API di Windows;
- **JEA** (*Just Enough Administration*), che concede a un utente solo un insieme limitato di comandi su un server, invece dei pieni poteri di amministratore.

!!! attenzione "La politica di esecuzione non è una protezione"
    La *execution policy* di PowerShell (`Restricted`, `RemoteSigned`, `AllSigned`) impedisce di eseguire per errore script non firmati, ma Microsoft stessa precisa che non è un confine di sicurezza: si aggira con `powershell -ExecutionPolicy Bypass`, copiando il codice nella console o leggendolo con `Get-Content | Invoke-Expression`. Le difese reali sono il controllo delle applicazioni, la registrazione e il monitoraggio.

### Iniezione negli script

Anche gli script degli amministratori possono essere vulnerabili. Uno script che inserisce un dato esterno (un nome di file, un parametro di un modulo web, il contenuto di un registro) in un comando valutato dalla shell permette l'iniezione di comandi, come visto per Python e PHP nei capitoli 12 e 18. In Bash le regole sono: virgolette doppie attorno a ogni variabile; nessun uso di `eval` con dati esterni; `--` prima degli argomenti che potrebbero iniziare con un trattino, per evitare che un file chiamato `-rf` venga interpretato come un'opzione; file temporanei creati con `mktemp`, non con nomi prevedibili in `/tmp`. In PowerShell si evita `Invoke-Expression` su stringhe costruite con input esterno e si passano gli argomenti come parametri, non concatenati in una riga di comando.

## !Riepilogo

- Linux unisce il kernel di Torvalds agli strumenti GNU; le distribuzioni (Debian e Ubuntu, Red Hat e derivate, Arch, Alpine) differiscono per pacchetti e politiche di aggiornamento.
- Il file system segue lo standard FHS; `/proc` e `/sys` espongono lo stato del kernel come file.
- Ogni file ha proprietario, gruppo e permessi `rwx`; setuid, setgid e sticky bit, ACL, capability e SELinux o AppArmor completano il modello. `sudo` evita di lavorare come root.
- systemd gestisce i servizi e il journal; i gestori di pacchetti installano software firmato; `ip`, `ss`, `dig`, `curl` e `ssh` sono gli strumenti di rete.
- Bash collega comandi con pipeline e redirezioni; le virgolette doppie attorno alle variabili, `set -euo pipefail` e ShellCheck rendono gli script robusti; `grep`, `sed`, `awk`, `sort`, `uniq`, `find`, `xargs` e `jq` elaborano testo e JSON.
- PowerShell trasporta oggetti .NET nella pipeline, con cmdlet Verbo-Nome, aiuto integrato, provider e remoting; gira su Windows, Linux e macOS.
- cron, i timer di systemd e l'Utilità di pianificazione eseguono i compiti periodici; Ansible e strumenti simili gestiscono la configurazione in modo idempotente.
- Il rafforzamento comprende aggiornamenti, SSH con chiavi, firewall, minimo privilegio, controllo obbligatorio degli accessi e registrazione; l'escalation sfrutta setuid, `sudo`, file scrivibili, `PATH` e gruppi privilegiati. Le shell sono anche strumenti di attacco, contrastati da registrazione, AMSI, modalità di linguaggio vincolato e JEA.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> In quale directory cerchi: la configurazione del server SSH; i registri degli accessi; i programmi installati dalla distribuzione; i file di un utente; la riga di comando del processo 1234?</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Che cosa significano i permessi <code>750</code>, <code>644</code>, <code>4755</code> e <code>1777</code>? Scrivili anche in forma simbolica.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Perché <code>/usr/bin/passwd</code> ha il bit setuid? Perché lo stesso bit su <code>/usr/bin/find</code> sarebbe gravissimo?</p>
<p class="esercizio"><span class="liv">◆</span> <b>4.</b> Che differenza c'è tra <code>kill -TERM</code> e <code>kill -KILL</code>? Quando si usa il secondo?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Spiega che cosa fa ogni parte del comando <code>grep -v '^#' /etc/ssh/sshd_config | grep -v '^$' | sort &gt; attive.txt 2&gt;/dev/null</code>.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Dato <code>file="dati 2026.csv"</code>, che cosa fanno <code>wc -l $file</code>, <code>wc -l "$file"</code> e <code>wc -l '$file'</code>?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Che cosa fanno le opzioni <code>-e</code>, <code>-u</code> e <code>-o pipefail</code> di <code>set</code>? Mostra con un esempio il disastro che <code>-u</code> può evitare.</p>
<p class="esercizio"><span class="liv">◆</span> <b>8.</b> Scrivi una riga di Bash che conti quanti utenti di <code>/etc/passwd</code> hanno come shell <code>/bin/bash</code>.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Qual è la differenza fondamentale tra la pipeline di Bash e quella di PowerShell? Riscrivi in PowerShell: i cinque file più grandi di una directory, con nome e dimensione in MB.</p>
<p class="esercizio"><span class="liv">◆</span> <b>10.</b> Scrivi le righe di crontab per eseguire uno script ogni giorno alle 3:15, ogni 10 minuti, e alle 18 dei giorni dal lunedì al venerdì.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Elenca cinque misure di rafforzamento di un server SSH esposto su Internet e il rischio che ciascuna riduce.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>12.</b> Il file <code>/etc/sudoers</code> contiene <code>web ALL=(root) NOPASSWD: /usr/bin/vim /etc/nginx/*</code>. Come può l'utente <code>web</code> diventare root? Come si scrive la regola in modo sicuro?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Perché la <em>execution policy</em> di PowerShell non è una protezione? Quali meccanismi lo sono davvero?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>14.</b> Uno script eseguito da root contiene <code>cd /tmp/upload &amp;&amp; tar czf /backup/up.tgz *</code>. Un utente crea in quella cartella due file chiamati <code>--checkpoint=1</code> e <code>--checkpoint-action=exec=sh evil.sh</code>. Che cosa succede? Come si corregge?</p>

## !Laboratorio di programmazione

### Analisi degli accessi SSH in Bash

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆◆</span> Scrivi uno script che analizzi il registro degli accessi SSH e mostri i tentativi falliti per indirizzo, i nomi utente provati dagli indirizzi sospetti e gli accessi riusciti dopo una serie di fallimenti.</p>

Il registro di prova contiene 26 righe nel formato di OpenSSH, con un attacco a dizionario, una scansione di nomi utente, un errore di digitazione legittimo e un attacco riuscito alla password di un utente. Lo script usa una funzione che con `sed` trasforma ogni riga di accesso in tre campi (esito, utente, indirizzo), e tre programmi `awk` che li analizzano; gli array associativi di `awk` (`n[$3]++`) fanno il conteggio. È privo di avvisi di ShellCheck.

```bash
#!/usr/bin/env bash
# analizza_ssh.sh - riepilogo degli accessi SSH da un registro auth.log
set -euo pipefail

registro=${1:-/var/log/auth.log}
soglia=${2:-3}                          # fallimenti oltre i quali un IP è sospetto
[[ -r "$registro" ]] || { echo "registro non leggibile: $registro" >&2; exit 1; }

# estrae "esito utente ip" da ogni riga di accesso riuscito o fallito
eventi() {
  sed -nE \
  -e 's/.*Failed [a-z]+ for (invalid user )?([^ ]+) from ([^ ]+).*/FALLITO \2 \3/p' \
  -e 's/.*Accepted [a-z]+ for ([^ ]+) from ([^ ]+).*/OK \1 \2/p' \
  "$registro"
}

echo "== tentativi falliti per indirizzo (soglia $soglia)"
eventi | awk '$1 == "FALLITO" {n[$3]++} END {for (ip in n) print n[ip], ip}' \
  | sort -rn | while read -r n ip; do
      segno=""; (( n >= soglia )) && segno="  <- sospetto"
      printf '%4d  %-15s%s\n' "$n" "$ip" "$segno"
    done

echo "== nomi utente provati dagli indirizzi sospetti"
eventi | awk -v s="$soglia" '
  $1 == "FALLITO" { n[$3]++; utenti[$3] = utenti[$3] " " $2 }
  END { for (ip in n) if (n[ip] >= s) print ip ":" utenti[ip] }' | sort

echo "== accessi riusciti da indirizzi con fallimenti precedenti"
eventi | awk -v s="$soglia" '
  $1 == "FALLITO" { f[$3]++ }
  $1 == "OK" && f[$3] > 0 {
      allarme = (f[$3] >= s) ? "  <- ALLARME" : ""
      print $2 " da " $3 " dopo " f[$3] " fallimenti" allarme }'
```

```text
$ ./analizza_ssh.sh auth.log
== tentativi falliti per indirizzo (soglia 3)
  10  203.0.113.7      <- sospetto
   6  198.51.100.23    <- sospetto
   4  192.0.2.50       <- sospetto
   1  93.40.1.31
== nomi utente provati dagli indirizzi sospetti
192.0.2.50: bea bea bea bea
198.51.100.23: guest postgres git ftp test user
203.0.113.7: root admin test oracle ubuntu admin root pi admin root
== accessi riusciti da indirizzi con fallimenti precedenti
luca da 93.40.1.31 dopo 1 fallimenti
bea da 192.0.2.50 dopo 4 fallimenti  <- ALLARME
```

I tre indirizzi sospetti mostrano tre comportamenti diversi: un attacco a dizionario sugli account amministrativi più comuni, una scansione di nomi di servizi, e un attacco mirato a un singolo utente, che alle 23:45 è riuscito. Quest'ultimo è il più grave, ed è proprio quello che un conteggio grezzo metterebbe all'ultimo posto. Estensioni: leggere il registro di systemd con `journalctl -u ssh -o cat`; aggiungere la data agli eventi e limitare l'analisi alle ultime 24 ore; generare per gli indirizzi sospetti le regole `nft` di blocco, da approvare a mano prima di applicarle.

### Un controllo di sicurezza del sistema

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆◆◆</span> Scrivi uno script che controlli rapidamente le configurazioni pericolose più comuni di un server Linux: utenti con UID 0, account senza password, programmi setuid inattesi o abusabili, file di sistema scrivibili da tutti, regole <code>sudo</code> troppo ampie, configurazione di SSH, servizi in ascolto su tutte le interfacce.</p>

Lo script non usa `set -e`, perché il fallimento di un controllo non deve impedire gli altri; ogni problema viene segnalato e contato, e il codice di uscita indica se ne sono stati trovati, così che lo script si possa usare in un sistema di monitoraggio. I controlli sui programmi setuid distinguono quelli attesi in una distribuzione standard, quelli sconosciuti da verificare e quelli presenti in GTFOBins, che permettono di ottenere direttamente una shell di root.

```bash
#!/usr/bin/env bash
# audit.sh - controlli rapidi di configurazione su Linux (da eseguire come root)
set -uo pipefail                 # niente -e: un controllo fallito non ferma gli altri

problemi=0
segnala() { printf '[!] %s\n' "$*"; problemi=$((problemi + 1)); }
ok()      { printf '[ok] %s\n' "$*"; }

# 1. utenti con UID 0 oltre a root
altri_root=$(awk -F: '$3 == 0 && $1 != "root" {print $1}' /etc/passwd)
if [[ -n "$altri_root" ]]; then segnala "utenti con UID 0: $altri_root"
else ok "solo root ha UID 0"; fi

# 2. account con password vuota
vuote=$(awk -F: '$2 == "" {print $1}' /etc/shadow 2>/dev/null)
if [[ -n "$vuote" ]]; then segnala "account senza password: $vuote"
else ok "nessun account con password vuota"; fi

# 3. programmi setuid di root fuori dall'elenco atteso; quelli in GTFOBins
#    che permettono di ottenere una shell sono i più gravi
attesi="passwd|su|sudo|mount|umount|chsh|chfn|gpasswd|newgrp|pkexec|ssh-keysign"
attesi+="|dbus-daemon-launch-helper|unix_chkpwd|fusermount3?|polkit-agent-helper-1"
pericolosi="find|vim?|nano|less|more|python3?|perl|bash|sh|env|cp|tar|awk|nmap"
while IFS= read -r f; do
  nome=$(basename "$f")
  if [[ "$nome" =~ ^($pericolosi)$ ]]; then segnala "setuid PERICOLOSO: $f"
  elif ! [[ "$nome" =~ ^($attesi)$ ]]; then segnala "setuid inatteso: $f"
  fi
done < <(find / -xdev -type f -perm -4000 -user root 2>/dev/null | sort)

# 4. file scrivibili da tutti in percorsi di sistema
while IFS= read -r f; do
  segnala "scrivibile da tutti: $f"
done < <(find /etc /usr/local /opt -xdev -type f -perm -0002 2>/dev/null)

# 5. regole sudo senza password che permettono tutto
regole=$(grep -rhsE '^[^#].*NOPASSWD:\s*ALL' /etc/sudoers /etc/sudoers.d/)
if [[ -n "$regole" ]]; then segnala "sudo senza password per tutto: $regole"
else ok "nessuna regola sudo NOPASSWD: ALL"; fi

# 6. configurazione di SSH, se il server è installato
if command -v sshd >/dev/null; then
  conf=$(sshd -T 2>/dev/null)
  grep -q '^permitrootlogin yes' <<<"$conf" && segnala "SSH: accesso diretto di root"
  grep -q '^passwordauthentication yes' <<<"$conf" && segnala "SSH: password ammesse"
fi

# 7. servizi in ascolto su tutte le interfacce
while read -r indirizzo processo; do
  segnala "in ascolto ovunque: $indirizzo $processo"
done < <(ss -Htlnp 2>/dev/null | awk '$4 ~ /^(0\.0\.0\.0|\*|\[::\]):/ {print $4, $6}')

echo "---- $problemi problemi da verificare"
exit $(( problemi > 0 ))
```

Su una macchina virtuale di prova, dopo aver introdotto di proposito quattro errori di configurazione (una copia setuid di `find` con il suo nome e una con un altro nome, un file scrivibile da tutti in `/etc`, una regola `sudo` per un utente di servizio) e avviato un piccolo server web su tutte le interfacce:

```text
$ sudo ./audit.sh
[ok] solo root ha UID 0
[ok] nessun account con password vuota
[!] setuid PERICOLOSO: /usr/local/bin/find
[!] setuid inatteso: /usr/local/bin/find2
[!] scrivibile da tutti: /etc/prova_scrivibile
[!] sudo senza password per tutto: deploy ALL=(ALL) NOPASSWD: ALL
[!] in ascolto ovunque: 0.0.0.0:8099 users:(("python3",pid=637,fd=3))
---- 5 problemi da verificare
```

La copia setuid di `find` è gravissima: `/usr/local/bin/find . -exec /bin/sh -p \; -quit` apre una shell di root per qualsiasi utente. Lo script va considerato un punto di partenza: strumenti come Lynis e i CIS Benchmark eseguono centinaia di controlli, e LinPEAS è la versione offensiva dello stesso approccio. Estensioni: aggiungere i controlli sulle capability (`getcap -r /`), sui cron scrivibili e sui membri del gruppo `docker`; produrre l'output in JSON; eseguirlo ogni notte con un timer di systemd confrontando i risultati con quelli del giorno precedente.

### Lo stesso problema in PowerShell

<p class="esercizio"><span class="lang">PowerShell</span><span class="liv">◆◆</span> Riscrivi l'analisi degli accessi SSH in PowerShell, trasformando ogni riga del registro in un oggetto, e salva gli indirizzi sospetti in JSON.</p>

`Select-String` applica un'espressione regolare con gruppi nominati a ogni riga, e ogni corrispondenza diventa un oggetto con data, esito, utente e indirizzo. Da quel momento non si lavora più sul testo: `Group-Object` raggruppa per indirizzo, `Sort-Object` ordina per numero, i confronti tra date usano il tipo `datetime`.

```powershell
# Analizza-Ssh.ps1 - lo stesso riepilogo, con oggetti invece che testo
param(
    [string] $Registro = '/var/log/auth.log',
    [int] $Soglia = 3
)
$ErrorActionPreference = 'Stop'

$schema = 'Failed \w+ for (invalid user )?(?<utente>\S+) from (?<ip>\S+)|' +
          'Accepted \w+ for (?<utente>\S+) from (?<ip>\S+)'

# ogni riga diventa un oggetto con proprietà tipizzate
$eventi = Select-String -Path $Registro -Pattern $schema | ForEach-Object {
    $g = $_.Matches[0].Groups
    [pscustomobject]@{
        Istante = [datetime]::ParseExact($_.Line.Substring(0, 15),
                      'MMM dd HH:mm:ss', [cultureinfo]::InvariantCulture)
        Esito   = if ($_.Line -match 'Accepted') { 'OK' } else { 'FALLITO' }
        Utente  = $g['utente'].Value
        Ip      = $g['ip'].Value
    }
}

$perIp = $eventi | Where-Object Esito -eq 'FALLITO' | Group-Object Ip |
    Sort-Object Count -Descending |
    ForEach-Object {
        [pscustomobject]@{
            Fallimenti = $_.Count
            Ip         = $_.Name
            Utenti     = ($_.Group.Utente | Sort-Object -Unique) -join ','
            Sospetto   = $_.Count -ge $Soglia
        }
    }
$perIp | Format-Table -AutoSize

# accessi riusciti preceduti da almeno $Soglia fallimenti dallo stesso indirizzo
$allarmi = foreach ($ok in $eventi | Where-Object Esito -eq 'OK') {
    $prima = @($eventi | Where-Object {
        $_.Esito -eq 'FALLITO' -and $_.Ip -eq $ok.Ip -and
        $_.Istante -lt $ok.Istante
    })
    if ($prima.Count -ge $Soglia) {
        [pscustomobject]@{
            Utente = $ok.Utente; Ip = $ok.Ip; Fallimenti = $prima.Count
            Ora = $ok.Istante.ToString('HH:mm:ss')
        }
    }
}
$allarmi | Format-Table -AutoSize

# gli stessi oggetti, pronti per un SIEM o per un altro programma
$sospetti = @($perIp | Where-Object Sospetto)
$sospetti | ConvertTo-Json | Set-Content sospetti.json
"salvati $($sospetti.Count) indirizzi sospetti in sospetti.json"
```

```text
PS> ./Analizza-Ssh.ps1 -Registro auth.log

Fallimenti Ip            Utenti                           Sospetto
---------- --            ------                           --------
        10 203.0.113.7   admin,oracle,pi,root,test,ubuntu     True
         6 198.51.100.23 ftp,git,guest,postgres,test,user     True
         4 192.0.2.50    bea                                  True
         1 93.40.1.31    luca                                False

Utente Ip         Fallimenti Ora
------ --         ---------- ---
bea    192.0.2.50          4 23:45:02

salvati 3 indirizzi sospetti in sospetti.json
```

Lo script è più lungo di quello in Bash, ma più leggibile e più facile da estendere: aggiungere un campo significa aggiungere una proprietà, non ricalcolare la posizione delle colonne in tre programmi `awk`. Il controllo degli allarmi confronta vere date, e funzionerebbe anche con eventi non ordinati. Lo script è stato provato con PowerShell 7 su Linux; su Windows funziona allo stesso modo, e lo stesso schema si applica al registro degli eventi di sicurezza con `Get-WinEvent -FilterHashtable @{ LogName = 'Security'; Id = 4625 }`, che restituisce direttamente oggetti (capitolo 35). Estensioni: aggiungere la geolocalizzazione degli indirizzi da un file CSV con `Import-Csv`; produrre un rapporto HTML con `ConvertTo-Html`; confrontare i tempi delle due versioni su un registro di un milione di righe con `Measure-Command` e `time`.

Il confronto tra le due versioni non ha un vincitore assoluto. Per un'analisi veloce, una tantum, su un server Linux, la pipeline di Bash scritta direttamente nel terminale è imbattibile: è già disponibile, non richiede nulla di installato e si compone pezzo per pezzo osservando i risultati intermedi. Quando l'analisi diventa uno strumento da mantenere, da eseguire su sistemi diversi o da integrare con altri programmi, gli oggetti di PowerShell o le strutture dati di Python ripagano rapidamente la maggiore lunghezza del codice. Saper scegliere lo strumento adatto al compito è parte del mestiere.

## !Progetto del capitolo

!!! progetto "Progetto: il server del laboratorio, configurato e sorvegliato"
    **Obiettivo.** Preparare da zero, con script ripetibili, un server Linux per il laboratorio di informatica della scuola, rafforzarlo e sorvegliarlo, documentando ogni scelta.

    **Requisiti funzionali.**

    1. Uno script (Bash o playbook Ansible) idempotente che, partendo da un'installazione minima di Debian o Ubuntu, configuri utenti e gruppi (docenti, studenti, servizi), un server web, un server SSH e le cartelle condivise con i permessi corretti.
    2. Backup notturni con rotazione, eseguiti da un timer di systemd, con una prova di ripristino documentata.
    3. Un rapporto quotidiano, inviato per posta o salvato in una pagina web interna, con spazio su disco, aggiornamenti pendenti, accessi SSH falliti e risultato dello script di controllo del laboratorio.
    4. Una versione in PowerShell degli stessi controlli per i PC Windows del laboratorio, con un rapporto in formato comune (JSON).

    **Requisiti di sicurezza.** SSH solo con chiavi e senza accesso di root; firewall con le sole porte necessarie; aggiornamenti automatici di sicurezza; AppArmor attivo; auditd con regole per `sudo` e per le modifiche a `/etc`; punteggio di Lynis superiore a 75, con l'elenco motivato degli avvisi non risolti.

    **Collegamento con la sicurezza.** Una relazione che descriva un'esercitazione: un compagno, con un account da studente, prova a ottenere i privilegi di root usando le tecniche del capitolo (e LinPEAS); si documentano i tentativi, che cosa è stato registrato da auditd e quali controlli hanno funzionato.

    **Valutazione suggerita.** Automazione e idempotenza (30%), rafforzamento (30%), sorveglianza e rapporti (20%), relazione (20%).

## !Soluzioni degli esercizi di teoria

1. `/etc/ssh/sshd_config`; `/var/log/auth.log` (o `/var/log/secure`, o `journalctl`); `/usr/bin` e `/usr/sbin`; `/home/nomeutente`; `/proc/1234/cmdline`.
2. `750` = `rwxr-x---`: tutto per il proprietario, lettura ed esecuzione per il gruppo, nulla per gli altri. `644` = `rw-r--r--`. `4755` = `rwsr-xr-x`: setuid più `755`. `1777` = `rwxrwxrwt`: tutti possono scrivere, ma ciascuno può cancellare solo i propri file (sticky bit).
3. Un utente deve poter cambiare la propria password, il cui hash sta in `/etc/shadow`, scrivibile solo da root; `passwd` è progettato per consentire solo quell'operazione controllata. `find` con setuid eseguirebbe con i privilegi di root qualsiasi comando indicato con `-exec`, compresa una shell: chiunque diventerebbe root.
4. `TERM` chiede al processo di terminare, e il processo può intercettare il segnale per salvare i dati e chiudere in ordine. `KILL` non può essere intercettato: il kernel termina subito il processo. Si usa solo quando un processo non risponde a `TERM`, sapendo che può lasciare file o dati incoerenti.
5. Il primo `grep -v '^#'` scarta le righe di commento; il secondo `grep -v '^$'` scarta le righe vuote; `sort` ordina le righe rimaste; `> attive.txt` scrive il risultato nel file; `2>/dev/null` scarta i messaggi d'errore (ma solo quelli di `sort`, perché la redirezione si applica all'ultimo comando: per gli errori del primo `grep` servirebbe una redirezione dopo di esso).
6. `wc -l $file` divide il valore negli spazi e cerca due file, `dati` e `2026.csv`, probabilmente inesistenti; `wc -l "$file"` conta le righe del file corretto; `wc -l '$file'` cerca un file chiamato letteralmente `$file`.
7. `-e` termina lo script al primo comando fallito; `-u` rende un errore l'uso di variabili non definite; `-o pipefail` fa fallire una pipeline se fallisce uno qualsiasi dei comandi. Esempio: `rm -rf "$cartella_tmp/"*` con la variabile non definita, per un errore di battitura, diventerebbe `rm -rf /*`; con `-u` lo script si ferma con un errore.
8. `grep -c ':/bin/bash$' /etc/passwd` oppure `awk -F: '$7 == "/bin/bash"' /etc/passwd | wc -l`.
9. In Bash i comandi si scambiano testo, che va analizzato a ogni passaggio; in PowerShell si scambiano oggetti con proprietà tipizzate. `Get-ChildItem -File | Sort-Object Length -Descending | Select-Object -First 5 Name, @{ n = 'MB'; e = { [math]::Round($_.Length / 1MB, 1) } }`.
10. `15 3 * * * /percorso/script.sh`; `*/10 * * * * /percorso/script.sh`; `0 18 * * 1-5 /percorso/script.sh`.
11. Solo chiavi, niente password (furto e forza bruta delle password); niente accesso di root (bersaglio noto, nessuna traccia dell'utente reale); fail2ban o limiti di frequenza (forza bruta, rumore nei registri); accesso limitato per indirizzo o tramite VPN (esposizione a tutto Internet); aggiornamenti regolari di OpenSSH (vulnerabilità note, come regreSSHion del 2024); autenticazione a più fattori o certificati SSH (chiavi rubate).
12. Da `vim` si può eseguire un comando con `:!sh`, che gira come root; inoltre il carattere jolly permette `sudo vim /etc/nginx/../shadow`. La regola sicura usa `sudoedit`, che copia il file, lo fa modificare con l'editor dell'utente senza privilegi e lo ricopia: `web ALL=(root) NOPASSWD: sudoedit /etc/nginx/sites-available/sito.conf`, con percorsi esatti e senza caratteri jolly.
13. Si aggira facilmente (`-ExecutionPolicy Bypass`, copia del codice nella console, `Invoke-Expression`), e Microsoft la descrive come una misura contro gli errori, non contro gli attaccanti. Le protezioni reali sono il controllo delle applicazioni (AppLocker, App Control for Business) con la modalità di linguaggio vincolato, AMSI, il registro dei blocchi di script, JEA e il monitoraggio centralizzato.
14. La shell espande `*` nei nomi dei file, e `tar` riceve i due nomi come opzioni: a ogni file archiviato esegue `sh evil.sh` come root. Si corregge separando le opzioni dai nomi con `--` e usando un percorso esplicito: `tar czf /backup/up.tgz -- ./*`, oppure `tar czf /backup/up.tgz -C /tmp/upload .`, che non espande i nomi dei file.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 26 ore: Linux, file system e permessi (6 ore), processi, servizi e rete (4 ore), Bash ed elaborazione di testo (7 ore), PowerShell (4 ore), automazione e sicurezza (5 ore), più il laboratorio.
    - **Una macchina per ciascuno**: una macchina virtuale, un container o WSL su Windows permettono a ogni studente di essere root senza rischi; si può distruggere e ricreare in un minuto, e sbagliare diventa parte dell'apprendimento.
    - **Giochi e sfide**: OverTheWire Bandit insegna i comandi di base attraverso livelli di difficoltà crescente, ed è uno dei modi più efficaci per far prendere confidenza con la shell; i laboratori di escalation dei privilegi di TryHackMe e Hack The Box completano la parte di sicurezza.
    - **Testo contro oggetti**: risolvere lo stesso problema in Bash e in PowerShell, come nel laboratorio, fa capire meglio di qualsiasi spiegazione i punti di forza dei due modelli.
    - **Errori comuni**: lavorare sempre come root; `chmod 777` per "risolvere" i problemi di permessi; variabili senza virgolette; `rm -rf` con variabili non controllate; script senza `set -euo pipefail`; disattivare SELinux al primo errore.
    - **Verifica**: esercizi 1–10 per lo scritto; 11–14 per l'orale; una prova pratica a tempo in cui gli studenti devono trovare e correggere errori di configurazione introdotti dal docente su una macchina virtuale.

## !Letture consigliate

- W. Shotts, *The Linux Command Line*, 2ª edizione, No Starch Press, disponibile gratuitamente online.
- E. Nemeth, G. Snyder, T. R. Hein, B. Whaley, D. Mackin, *UNIX and Linux System Administration Handbook*, 5ª edizione, Addison-Wesley.
- M. Cooper, *Advanced Bash-Scripting Guide* e il *Bash Reference Manual* del progetto GNU.
- T. Plunk, J. Petty, T. Leonhardt, J. Hicks, *Learn PowerShell in a Month of Lunches*, 4ª edizione, Manning.
- CIS Benchmarks per Ubuntu, Debian e Red Hat (cisecurity.org) e GTFOBins (gtfobins.github.io).

