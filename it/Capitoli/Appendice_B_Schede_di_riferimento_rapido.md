<p class="lead">Questa appendice raccoglie in forma compatta le informazioni che si consultano più spesso: numeri e unità, complessità degli algoritmi, comandi di Linux, PowerShell e Git, porte e indirizzi di rete, codici HTTP, SQL ed espressioni regolari, scelte crittografiche, categorie di rischio delle applicazioni web, eventi di sicurezza di Windows, tattiche di ATT&CK e scadenze normative. Ogni scheda rimanda al capitolo in cui l'argomento è spiegato. Le schede sono pensate anche per essere stampate e appese in laboratorio; le parti che cambiano nel tempo, come le versioni e le normative, sono aggiornate alla data di questa edizione e vanno ricontrollate.</p>

## Numeri e unità

Riferimento: capitolo 1.

| Potenza | Valore | Unità IEC | Unità SI più vicina |
|---|---|---|---|
| 2<sup>10</sup> | 1 024 | 1 KiB | 1 kB = 1 000 byte |
| 2<sup>20</sup> | 1 048 576 | 1 MiB | 1 MB = 10<sup>6</sup> byte |
| 2<sup>30</sup> | 1 073 741 824 | 1 GiB | 1 GB = 10<sup>9</sup> byte |
| 2<sup>40</sup> | circa 1,1 · 10<sup>12</sup> | 1 TiB | 1 TB = 10<sup>12</sup> byte |
| 2<sup>32</sup> | 4 294 967 296 | indirizzi IPv4 | |
| 2<sup>64</sup> | circa 1,8 · 10<sup>19</sup> | valori di un intero a 64 bit | |

| Dec | Hex | Bin | | Dec | Hex | Bin |
|---|---|---|---|---|---|---|
| 0 | 0 | 0000 | | 8 | 8 | 1000 |
| 1 | 1 | 0001 | | 9 | 9 | 1001 |
| 2 | 2 | 0010 | | 10 | A | 1010 |
| 3 | 3 | 0011 | | 11 | B | 1011 |
| 4 | 4 | 0100 | | 12 | C | 1100 |
| 5 | 5 | 0101 | | 13 | D | 1101 |
| 6 | 6 | 0110 | | 14 | E | 1110 |
| 7 | 7 | 0111 | | 15 | F | 1111 |


| Tipo | Bit | Intervallo |
|---|---|---|
| intero senza segno | n | da 0 a 2<sup>n</sup> − 1 |
| intero con segno (complemento a due) | n | da −2<sup>n−1</sup> a 2<sup>n−1</sup> − 1 |
| `int8` / `uint8` | 8 | da −128 a 127 / da 0 a 255 |
| `int32` | 32 | circa ± 2,1 miliardi |
| `float` (IEEE 754) | 32 | circa 7 cifre decimali significative |
| `double` (IEEE 754) | 64 | circa 15-16 cifre decimali significative |

Velocità di trasmissione in bit al secondo (1 Mbit/s = 10<sup>6</sup> bit/s), capacità di memoria in byte: per scaricare 1 GB a 100 Mbit/s servono almeno 80 secondi.

## Complessità degli algoritmi

Riferimento: capitolo 4. Costi nel caso medio, tra parentesi il caso peggiore se diverso.

| Struttura | Accesso | Ricerca | Inserimento | Cancellazione |
|---|---|---|---|---|
| array | O(1) | O(n) | O(n) | O(n) |
| array dinamico (in coda) | O(1) | O(n) | O(1) ammortizzato | O(1) in coda |
| lista concatenata | O(n) | O(n) | O(1) con il riferimento | O(1) con il riferimento |
| tabella hash | – | O(1) (O(n)) | O(1) (O(n)) | O(1) (O(n)) |
| albero di ricerca bilanciato | O(log n) | O(log n) | O(log n) | O(log n) |
| heap binario | minimo O(1) | O(n) | O(log n) | estrazione O(log n) |

| Algoritmo | Tempo | Memoria aggiuntiva | Stabile |
|---|---|---|---|
| insertion sort | O(n<sup>2</sup>), O(n) se quasi ordinato | O(1) | sì |
| merge sort | O(n log n) | O(n) | sì |
| quicksort | O(n log n) (O(n<sup>2</sup>)) | O(log n) | no |
| heapsort | O(n log n) | O(1) | no |
| ricerca binaria | O(log n) | O(1) | – |
| BFS, DFS | O(V + E) | O(V) | – |
| Dijkstra con heap | O((V + E) log V) | O(V) | – |

## Linux, Bash e PowerShell

Riferimento: capitolo 20.

| Operazione | Bash (Linux) | PowerShell |
|---|---|---|
| dove sono, elenco dei file | `pwd`, `ls -la` | `Get-Location`, `Get-ChildItem -Force` |
| cambiare cartella | `cd /percorso` | `Set-Location C:\percorso` |
| copiare, spostare, cancellare | `cp -r`, `mv`, `rm -r` | `Copy-Item -Recurse`, `Move-Item`, `Remove-Item -Recurse` |
| leggere un file | `cat`, `less`, `head -n 20`, `tail -f` | `Get-Content`, `Get-Content -Tail 20 -Wait` |
| cercare testo | `grep -rn "testo" .` | `Select-String -Pattern "testo" -Path *` |
| cercare file | `find . -name "*.log" -mtime -1` | `Get-ChildItem -Recurse -Filter *.log` |
| processi | `ps aux`, `top`, `kill PID` | `Get-Process`, `Stop-Process -Id PID` |
| servizi | `systemctl status nome` | `Get-Service nome` |
| rete | `ip a`, `ss -tulpn`, `ping`, `dig` | `Get-NetIPAddress`, `Get-NetTCPConnection`, `Test-NetConnection`, `Resolve-DnsName` |
| permessi | `chmod 640 f`, `chown utente:gruppo f` | `Get-Acl`, `Set-Acl`, `icacls` |
| utenti e gruppi | `id`, `sudo`, `useradd` | `whoami /all`, `Get-LocalUser` |
| registri di sistema | `journalctl -u nome --since today` | `Get-WinEvent -LogName Security -MaxEvents 50` |
| hash di un file | `sha256sum f` | `Get-FileHash f -Algorithm SHA256` |


Permessi Unix in ottale: r = 4, w = 2, x = 1, per proprietario, gruppo e altri; 750 significa `rwxr-x---`. In Bash, `set -euo pipefail` all'inizio di uno script ferma l'esecuzione al primo errore; le variabili vanno sempre racchiuse tra virgolette, `"$var"`.

## Git

Riferimento: capitolo 39.

| Operazione | Comando |
|---|---|
| creare o copiare un repository | `git init`, `git clone URL` |
| stato e differenze | `git status`, `git diff`, `git diff --staged` |
| registrare modifiche | `git add -p`, `git commit -m "messaggio"` |
| storia | `git log --oneline --graph --all`, `git blame file` |
| rami | `git switch -c nome`, `git switch main`, `git branch -d nome` |
| integrare | `git merge nome`, `git rebase main` |
| sincronizzare | `git fetch`, `git pull --rebase`, `git push -u origin nome` |
| annullare | `git restore file`, `git revert COMMIT`, `git reset --soft HEAD~1` |
| mettere da parte | `git stash`, `git stash pop` |
| trovare l'errore | `git bisect start`, `git bisect good/bad` |
| etichette | `git tag -a v1.2.0 -m "..."`, `git push --tags` |


Mai pubblicare segreti: un segreto finito in un commit va considerato compromesso e revocato, anche dopo averlo cancellato dalla storia.

## Reti

Riferimento: capitoli 6–9 e 29. Le tabelle riportano i livelli dei protocolli, le porte più comuni, le dimensioni delle sottoreti IPv4 e gli indirizzi con un significato speciale, che conviene riconoscere al primo sguardo nei registri e nelle configurazioni.

| Livello TCP/IP | Livello OSI | Esempi | Unità |
|---|---|---|---|
| applicazione | 5–7 | HTTP, DNS, SMTP, SSH, TLS | messaggio |
| trasporto | 4 | TCP, UDP, QUIC | segmento, datagramma |
| rete (Internet) | 3 | IPv4, IPv6, ICMP, OSPF, BGP | pacchetto |
| accesso alla rete | 1–2 | Ethernet, Wi-Fi, ARP, VLAN | frame |

| Porta | Servizio | | Porta | Servizio |
|---|---|---|---|---|
| 20, 21 | FTP | | 389, 636 | LDAP, LDAPS |
| 22 | SSH | | 443 | HTTPS (TCP e QUIC/UDP) |
| 23 | Telnet (da evitare) | | 445 | SMB |
| 25, 587 | SMTP, invio posta | | 514 | syslog |
| 53 | DNS | | 853 | DNS su TLS |
| 67, 68 | DHCP | | 1883, 8883 | MQTT, MQTT su TLS |
| 80 | HTTP | | 3306, 5432 | MySQL, PostgreSQL |
| 88 | Kerberos | | 3389 | RDP |
| 123 | NTP | | 5985, 5986 | WinRM |
| 161, 162 | SNMP | | 6443 | API di Kubernetes |


| Prefisso | Maschera | Indirizzi | Host utilizzabili |
|---|---|---|---|
| /24 | 255.255.255.0 | 256 | 254 |
| /25 | 255.255.255.128 | 128 | 126 |
| /26 | 255.255.255.192 | 64 | 62 |
| /27 | 255.255.255.224 | 32 | 30 |
| /28 | 255.255.255.240 | 16 | 14 |
| /29 | 255.255.255.248 | 8 | 6 |
| /30 | 255.255.255.252 | 4 | 2 |
| /16 | 255.255.0.0 | 65 536 | 65 534 |


| Indirizzi speciali | IPv4 | IPv6 |
|---|---|---|
| privati o locali | 10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16 | fc00::/7 (ULA) |
| loopback | 127.0.0.0/8 | ::1 |
| link-local | 169.254.0.0/16 | fe80::/10 |
| condivisi dagli operatori (CGNAT) | 100.64.0.0/10 | – |
| documentazione ed esempi | 192.0.2.0/24, 198.51.100.0/24, 203.0.113.0/24 | 2001:db8::/32 |
| multicast | 224.0.0.0/4 | ff00::/8 |

## HTTP

Riferimento: capitoli 8, 17, 18 e 30.

| Metodo | Uso | Sicuro | Idempotente |
|---|---|---|---|
| GET | leggere una risorsa | sì | sì |
| HEAD | solo le intestazioni | sì | sì |
| POST | creare, inviare dati | no | no |
| PUT | sostituire una risorsa | no | sì |
| PATCH | modificare una parte | no | non necessariamente |
| DELETE | cancellare | no | sì |

| Codice | Significato | | Codice | Significato |
|---|---|---|---|---|
| 200 | OK | | 401 | autenticazione richiesta |
| 201 | creato | | 403 | accesso vietato |
| 204 | nessun contenuto | | 404 | non trovato |
| 301, 308 | spostato in modo permanente | | 409 | conflitto |
| 302, 307 | spostato temporaneamente | | 422 | dati non validi |
| 304 | non modificato (cache) | | 429 | troppe richieste |
| 400 | richiesta errata | | 500, 502, 503 | errore del server, del gateway, servizio non disponibile |

| Intestazione di sicurezza | Esempio di valore |
|---|---|
| `Strict-Transport-Security` | `max-age=63072000; includeSubDomains` |
| `Content-Security-Policy` | `default-src 'self'; object-src 'none'; frame-ancestors 'none'` |
| `X-Content-Type-Options` | `nosniff` |
| `Referrer-Policy` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` |
| `Set-Cookie` | `sid=...; Secure; HttpOnly; SameSite=Lax; Path=/` |

## SQL

Riferimento: capitolo 19.

```sql
SELECT c.nome, COUNT(*) AS ordini, SUM(o.totale) AS speso
FROM clienti c
JOIN ordini o ON o.cliente_id = c.id     -- LEFT JOIN: anche chi non ha ordini
WHERE o.data >= '2026-01-01'
GROUP BY c.nome
HAVING COUNT(*) >= 3
ORDER BY speso DESC
LIMIT 10;

INSERT INTO clienti (nome, email) VALUES (?, ?);   -- sempre con parametri
UPDATE clienti SET email = ? WHERE id = ?;         -- senza WHERE: tutte le righe
DELETE FROM sessioni WHERE scadenza < CURRENT_TIMESTAMP;

SELECT nome, totale,
       RANK() OVER (PARTITION BY regione ORDER BY totale DESC) AS posizione
FROM vendite;                                      -- funzione finestra

BEGIN; ... COMMIT;                                 -- transazione (ROLLBACK annulla)
CREATE INDEX idx_ordini_cliente ON ordini (cliente_id);
```


Livelli di isolamento delle transazioni, dal più debole: read uncommitted, read committed, repeatable read, serializable. Proprietà ACID: atomicità, coerenza, isolamento, durabilità.

## Espressioni regolari

Riferimento: capitolo 5.

| Simbolo | Significato | | Simbolo | Significato |
|---|---|---|---|---|
| `.` | un carattere qualsiasi | | `^`, `$` | inizio, fine della riga |
| `[abc]`, `[^abc]` | uno tra, nessuno tra | | `\b` | confine di parola |
| `[a-z0-9]` | intervalli | | `(...)` | gruppo con cattura |
| `\d`, `\w`, `\s` | cifra, carattere di parola, spazio | | `(?:...)` | gruppo senza cattura |
| `*`, `+`, `?` | 0 o più, 1 o più, 0 o 1 | | `a\|b` | alternativa |
| `{n}`, `{n,m}` | ripetizioni | | `(?P<nome>...)` | gruppo con nome (Python) |
| `*?`, `+?` | versioni non avide | | `\.` | carattere speciale letterale |

Esempi: indirizzo IPv4 approssimato `\b(?:\d{1,3}\.){3}\d{1,3}\b`; data ISO `\d{4}-\d{2}-\d{2}`. Le espressioni con ripetizioni annidate, come `(a+)+`, possono richiedere un tempo esponenziale con alcuni input (ReDoS): vanno evitate sui dati forniti dagli utenti, o si usa un motore lineare come RE2.

## Crittografia: che cosa usare

Riferimento: capitoli 27 e 42. Indicazioni valide alla data di questa edizione.

| Scopo | Consigliato | Da evitare |
|---|---|---|
| cifratura simmetrica | AES-256-GCM, ChaCha20-Poly1305 | DES, 3DES, RC4, AES in modalità ECB |
| hash | SHA-256, SHA-384, SHA-3, BLAKE2/3 | MD5, SHA-1 |
| password | Argon2id, scrypt, bcrypt | hash veloci, anche con sale |
| autenticazione di messaggi | HMAC-SHA-256, modalità AEAD | MAC costruiti a mano |
| scambio di chiavi | X25519, ECDHE P-256; ibrido X25519MLKEM768 | RSA per lo scambio di chiavi, DH a meno di 2048 bit |
| firme | Ed25519, ECDSA P-256, RSA-PSS ≥ 3072 bit; ML-DSA in transizione | RSA < 2048 bit, firme con SHA-1 |
| post-quantistica | ML-KEM (FIPS 203), ML-DSA (FIPS 204), SLH-DSA (FIPS 205) | algoritmi non standardizzati |
| protocolli | TLS 1.3, TLS 1.2 con suite AEAD, SSH con chiavi Ed25519 | SSL, TLS 1.0 e 1.1 |
| numeri casuali | `secrets` in Python, `crypto.getRandomValues`, `/dev/urandom` | `random`, `Math.random()` |


Regole generali: non inventare algoritmi né protocolli; usare librerie mantenute con interfacce di alto livello; non riutilizzare mai lo stesso nonce con la stessa chiave; proteggere le chiavi in un HSM o in un gestore dei segreti; mantenere l'inventario crittografico per poter cambiare algoritmo.

## Sicurezza delle applicazioni: OWASP Top 10:2025

Riferimento: capitoli 18 e 30.

| Codice | Categoria | Difese principali |
|---|---|---|
| A01 | Controllo degli accessi violato | autorizzazione sul server per ogni risorsa, negare per impostazione predefinita, protezione SSRF |
| A02 | Configurazione errata | configurazioni minime e automatizzate, niente debug in produzione |
| A03 | Catena di fornitura del software | SBOM, analisi delle dipendenze, pipeline protette, firme |
| A04 | Errori crittografici | TLS ovunque, algoritmi della scheda precedente, hash per password lenti |
| A05 | Iniezione | query parametrizzate, codifica dell'output, validazione |
| A06 | Progettazione insicura | modello delle minacce, limiti di frequenza, casi d'abuso |
| A07 | Errori di autenticazione | MFA resistente al phishing, passkey, gestione sicura delle sessioni |
| A08 | Integrità di software e dati | aggiornamenti firmati, niente deserializzazione di dati non fidati |
| A09 | Registrazione e allarmi insufficienti | eventi di sicurezza registrati, allarmi, conservazione |
| A10 | Gestione errata delle condizioni eccezionali | errori gestiti in modo sicuro, stati coerenti, chiusura in caso di guasto |


## SOC e risposta agli incidenti

Riferimento: capitoli 33–35.

Tattiche di MITRE ATT&CK Enterprise (versione 19, 2026): Reconnaissance, Resource Development, Initial Access, Execution, Persistence, Privilege Escalation, Stealth, Defense Impairment, Credential Access, Discovery, Lateral Movement, Collection, Command and Control, Exfiltration, Impact.

Fasi della risposta: preparazione; rilevamento e analisi; contenimento, eradicazione e ripristino; attività successive con le lezioni apprese. Durante l'incidente: annotare ogni azione con l'ora, preservare le prove prima di modificare i sistemi (ordine di volatilità: memoria, connessioni, processi, disco), comunicare su canali non compromessi.

Gli eventi di Windows più utili per il rilevamento:

| Evento Windows | Significato |
|---|---|
| 4624, 4625 | accesso riuscito, accesso fallito |
| 4634, 4647 | disconnessione |
| 4648 | accesso con credenziali esplicite |
| 4672 | privilegi speciali assegnati all'accesso |
| 4688 | creazione di un processo (con la riga di comando, se abilitata) |
| 4697, 7045 | installazione di un servizio |
| 4698 | creazione di un'attività pianificata |
| 4720, 4732 | creazione di un utente, aggiunta a un gruppo locale |
| 4768, 4769 | richiesta di ticket Kerberos TGT e di servizio |
| 1102 | registro di sicurezza cancellato |
| 4104 | blocco di script PowerShell registrato |


## Scadenze normative

Riferimento: capitolo 38. Le norme cambiano: verificare sempre il testo vigente.

| Norma | A chi si applica | Obblighi da ricordare |
|---|---|---|
| GDPR (UE 2016/679) | chi tratta dati personali | violazioni notificate al Garante entro 72 ore; sanzioni fino a 20 milioni di euro o al 4% del fatturato mondiale |
| NIS2 e D.Lgs. 138/2024 | soggetti essenziali e importanti | preallarme al CSIRT entro 24 ore, notifica entro 72 ore, relazione finale entro un mese |
| Legge 90/2024 | pubbliche amministrazioni | notifica degli incidenti, referente per la cybersicurezza |
| Perimetro (D.L. 105/2019) | soggetti strategici nazionali | notifiche, valutazione delle forniture tecnologiche |
| DORA (UE 2022/2554) | settore finanziario, dal gennaio 2025 | gestione del rischio ICT, test, fornitori critici |
| Cyber Resilience Act (UE 2024/2847) | produttori di prodotti con elementi digitali | vulnerabilità sfruttate notificate dal settembre 2026, altri obblighi dal dicembre 2027 |
| AI Act (UE 2024/1689) | fornitori e utilizzatori di sistemi di IA | pratiche vietate in vigore, obblighi per l'alto rischio dal dicembre 2027 e dall'agosto 2028 |

