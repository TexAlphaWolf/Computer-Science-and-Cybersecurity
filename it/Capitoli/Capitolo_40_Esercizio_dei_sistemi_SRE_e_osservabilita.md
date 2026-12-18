<p class="lead">Un servizio digitale passa la maggior parte della sua vita in esercizio, non in sviluppo: deve restare disponibile, veloce e corretto mentre gli utenti crescono, i componenti si guastano e il codice cambia ogni giorno. Il mestiere di chi lo fa funzionare si è trasformato negli ultimi vent'anni, da un'amministrazione di sistema fatta a mano a una disciplina ingegneristica che misura l'affidabilità, la tratta come un obiettivo esplicito e usa il software per gestire il software. Questo capitolo presenta la Site Reliability Engineering: gli obiettivi di servizio e il budget d'errore, l'osservabilità con metriche, registri e tracce, i percentili di latenza, gli allarmi che servono, la capacità e la teoria delle code, i meccanismi che impediscono ai guasti di propagarsi, il ripristino, e infine la gestione degli incidenti operativi e i postmortem, con alcuni casi reali che hanno fermato una parte di Internet.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - definire SLI, SLO e SLA e usare il budget d'errore per bilanciare rilasci e affidabilità;
    - progettare l'osservabilità di un servizio con metriche, registri e tracce, e scegliere che cosa misurare;
    - leggere i percentili di latenza e spiegare perché la media inganna;
    - scrivere allarmi basati sui sintomi e sulla velocità di consumo del budget;
    - stimare la capacità con la teoria delle code e la legge di Little;
    - applicare timeout, tentativi con attesa esponenziale e jitter, circuit breaker e degradazione controllata;
    - pianificare backup e ripristino con RPO e RTO, e condurre un postmortem senza colpe.

## Far funzionare i sistemi

### Dall'amministrazione di sistema alla SRE

Tradizionalmente lo sviluppo e l'esercizio erano affidati a gruppi diversi, con interessi opposti: gli sviluppatori sono valutati sulle novità che rilasciano, i sistemisti sulla stabilità, e ogni rilascio è un rischio per la stabilità. Il conflitto produceva rilasci rari, grandi e quindi ancora più rischiosi. Il movimento **DevOps** (capitolo 39) ha cercato di superarlo con la responsabilità condivisa e l'automazione. Google, dal 2003, ha dato alla risposta una forma precisa: Ben Treynor Sloss la descrisse come "ciò che succede quando si chiede a un ingegnere del software di progettare una funzione di esercizio". La **Site Reliability Engineering** (SRE) affida l'esercizio a ingegneri che scrivono software, misura l'affidabilità con numeri concordati e limita il lavoro manuale ripetitivo, il **toil**, a una quota del tempo (Google indica il 50%), dedicando il resto all'automazione che lo elimina. Il libro *Site Reliability Engineering*, pubblicato nel 2016 e disponibile gratuitamente, ha diffuso queste pratiche ben oltre Google.

L'automazione dell'esercizio poggia su alcuni principi. L'**infrastruttura come codice** (capitolo 36) descrive server, reti e configurazioni in file versionati, applicati da strumenti come Terraform e Ansible, così che ogni ambiente si possa ricreare identico. L'**infrastruttura immutabile** non modifica i server in esercizio ma li sostituisce con nuove istanze costruite da un'immagine aggiornata, eliminando le differenze accumulate nel tempo. Il **GitOps** usa il repository come unica fonte di verità: lo stato desiderato del sistema è nel repository, e un agente lo applica e corregge automaticamente ogni deviazione. Le procedure che restano manuali si scrivono in **runbook**, istruzioni passo per passo che chiunque nel turno di reperibilità possa seguire, e che sono il primo candidato all'automazione.

### L'affidabilità come obiettivo

L'idea centrale della SRE è che l'affidabilità non deve essere la massima possibile, ma quella **giusta**: ogni nove in più nella disponibilità costa molto, e gli utenti spesso non se ne accorgono, perché la loro connessione o il loro telefono sono meno affidabili del servizio. Per decidere che cosa è giusto servono tre concetti.

<figure>
<img src="fig/c40_slo.svg" alt="">
<figcaption>Figura – SLI, SLO e SLA, e il budget d'errore che ne deriva.</figcaption>
</figure>

Un **SLI** (*Service Level Indicator*) è una misura di ciò che gli utenti percepiscono, di solito come rapporto tra eventi buoni ed eventi totali: la percentuale di richieste servite senza errori, o servite entro 300 millisecondi. Uno **SLO** (*Service Level Objective*) è l'obiettivo per quell'indicatore su un periodo, per esempio il 99,9% su 30 giorni. Uno **SLA** (*Service Level Agreement*) è un impegno contrattuale con il cliente, con conseguenze economiche se non è rispettato; deve essere meno severo dello SLO, che serve proprio ad accorgersi in tempo dei problemi.

| Disponibilità | Indisponibilità ammessa in 30 giorni | In un anno |
|---|---|---|
| 99% | 7,2 ore | 3,65 giorni |
| 99,9% | 43 minuti | 8,8 ore |
| 99,95% | 22 minuti | 4,4 ore |
| 99,99% | 4,3 minuti | 53 minuti |
| 99,999% | 26 secondi | 5,3 minuti |

La differenza tra 100% e lo SLO è il **budget d'errore**: con uno SLO del 99,9% ci si può permettere lo 0,1% di richieste fallite. Il budget è uno strumento di decisione condiviso tra sviluppo ed esercizio: finché ne resta, si rilascia e si sperimenta liberamente; quando è esaurito, la **politica del budget d'errore** concordata in anticipo sospende i rilasci di nuove funzionalità e concentra il lavoro sull'affidabilità. In questo modo il conflitto tra velocità e stabilità diventa una regola oggettiva invece di una trattativa, e il laboratorio calcola il budget e gli allarmi per un servizio simulato.

## Osservare

### Monitoraggio e osservabilità

Il **monitoraggio** tradizionale controlla un elenco di condizioni note: il disco è pieno? il processo è attivo? L'**osservabilità** è una proprietà più ampia del sistema: la capacità di capire che cosa sta succedendo al suo interno, anche in situazioni mai previste, a partire dai dati che produce. Nei sistemi distribuiti, dove un problema può nascere dall'interazione tra decine di servizi, è indispensabile. I dati si dividono tradizionalmente in tre tipi.

<figure>
<img src="fig/c40_pilastri.svg" alt="">
<figcaption>Figura – Metriche, registri e tracce: tre punti di vista complementari sullo stesso sistema.</figcaption>
</figure>

Le **metriche** sono serie temporali di numeri: richieste al secondo, errori, latenza, uso della CPU e della memoria. Sono economiche da conservare e ideali per i grafici e gli allarmi. Lo strumento più diffuso è **Prometheus**, che interroga periodicamente i servizi, conserva le serie con le loro etichette e le analizza con il linguaggio PromQL, insieme a **Grafana** per i cruscotti. Per decidere che cosa misurare esistono schemi collaudati: i **quattro segnali d'oro** del libro SRE (latenza, traffico, errori e saturazione); il metodo **RED** per i servizi (*Rate*, *Errors*, *Duration*); il metodo **USE** di Brendan Gregg per le risorse (*Utilization*, *Saturation*, *Errors*).

I **registri** (*log*) descrivono singoli eventi con tutti i dettagli. Conviene scriverli **strutturati**, per esempio in JSON con campi fissi, invece che come frasi libere, così da poterli filtrare e aggregare; non devono contenere segreti né più dati personali del necessario (capitolo 38). Le **tracce** seguono una singola richiesta attraverso tutti i servizi che attraversa: ogni servizio registra uno **span** con l'inizio, la durata e l'identificativo della traccia, che si propaga nelle intestazioni delle chiamate. L'idea, descritta da Google nel 2010 con il sistema Dapper, è oggi uno standard aperto, **OpenTelemetry**, che unifica la raccolta di metriche, registri e tracce per tutti i linguaggi principali.

<figure>
<img src="fig/c40_traccia.svg" alt="">
<figcaption>Figura – Una traccia distribuita: ogni barra è uno span. Il tempo totale è dominato da una sola chiamata esterna, che una media delle latenze dei singoli servizi non avrebbe mostrato.</figcaption>
</figure>

### La latenza e i percentili

La latenza media è una delle misure più ingannevoli: pochi valori molto lenti possono sparire in una media rassicurante, oppure alzarla senza dire nulla su quanti utenti ne soffrano. Si usano invece i **percentili**: il 50° percentile (la mediana) è il tempo entro cui viene servita metà delle richieste, il 99° quello entro cui ne viene servito il 99%. Il laboratorio mostra un caso tipico: un servizio di ricerca con la mediana identica a quella degli altri e il 99° percentile quindici volte più alto, perché una richiesta su venticinque è lentissima. Quell'utente su venticinque è reale, e spesso è il cliente più importante, quello con più dati.

Nei sistemi distribuiti la **coda della distribuzione** conta ancora di più, come hanno mostrato Jeffrey Dean e Luiz André Barroso nell'articolo *The Tail at Scale*: se per rispondere a un utente servono le risposte di cento server, e ciascuno è lento una volta su cento, quasi due richieste su tre dell'utente saranno lente. Le tecniche per contenere la coda comprendono le richieste ridondanti, inviate a due repliche prendendo la prima risposta, e i limiti di tempo per ogni componente.

### Allarmi che servono

Un allarme deve svegliare qualcuno solo se c'è un problema reale, urgente e che richiede un intervento umano. La regola principale è segnalare i **sintomi**, cioè ciò che vedono gli utenti, come errori e lentezza, invece delle **cause** possibili, come una CPU al 90%, che spesso non hanno conseguenze. Gli allarmi più efficaci si basano sullo SLO e sulla **velocità di consumo** del budget d'errore: una velocità di 1 esaurisce il budget esattamente alla fine del periodo, una velocità di 14,4 lo esaurirebbe in due giorni. Il libro di esercizi della SRE raccomanda di combinare una finestra lunga, per evitare gli allarmi su picchi brevi, e una breve, per spegnere l'allarme appena il problema finisce, con soglie diverse: chiamata immediata per i consumi rapidi, segnalazione per il giorno dopo per quelli lenti. È la logica del laboratorio, e le stesse considerazioni sui falsi positivi viste nel SOC (capitolo 33) valgono qui: gli allarmi inutili addestrano le persone a ignorarli. Chi è di **reperibilità** deve avere turni sostenibili, runbook aggiornati e il diritto di trasformare ogni allarme inutile in un compito per eliminarlo.

## Progettare per i guasti

### Capacità e code

Ogni server ha una capacità finita, e quando le richieste arrivano a caso, come succede quasi sempre, si formano code anche se in media il server non è saturo. La **teoria delle code** (capitolo 23) descrive questo comportamento. Per il modello più semplice, una coda M/M/1 con arrivi e tempi di servizio casuali, il tempo medio di risposta vale 1/(μ − λ), dove μ è il numero di richieste che il server riesce a servire al secondo e λ quelle che arrivano: al crescere dell'**utilizzo** ρ = λ/μ, il tempo di risposta cresce come 1/(1 − ρ), lentamente fino al 70-80% e poi in modo esplosivo.

<figure>
<img src="fig/c40_coda.svg" alt="">
<figcaption>Figura – Tempo di risposta di una coda M/M/1 in funzione dell'utilizzo, in multipli del tempo di servizio. All'80% le richieste impiegano già cinque volte il necessario, al 95% venti volte.</figcaption>
</figure>

La conseguenza pratica è che un server usato al 90% non ha "ancora il 10% di margine": è già lentissimo, e un piccolo picco lo porta al collasso. Il laboratorio verifica la formula con una simulazione e mostra che il 99° percentile peggiora ancora più in fretta della media. Un'altra relazione utile è la **legge di Little**: il numero medio di richieste presenti in un sistema è pari al tasso di arrivo per il tempo medio di permanenza (L = λW); con 200 richieste al secondo e un tempo di risposta di mezzo secondo, ci sono in media 100 richieste in corso, e servono almeno 100 connessioni o thread per gestirle. La **pianificazione della capacità** usa queste relazioni, insieme ai **test di carico** che misurano la capacità reale, per decidere quante risorse servono con un margine adeguato; nel cloud l'**autoscaling** aggiunge e toglie istanze in base al carico, ma ha bisogno di minuti per reagire e non sostituisce la pianificazione.

### Impedire i guasti a catena

Nei sistemi distribuiti il guasto più pericoloso è quello che si propaga: un servizio lento rallenta chi lo chiama, che accumula richieste in attesa, esaurisce le proprie risorse e rallenta a sua volta chi lo chiama, fino a bloccare tutto. Le difese sono note e vanno applicate sistematicamente:

- **timeout** su ogni chiamata in rete, perché un'attesa senza limite è un modo garantito di bloccarsi;
- **tentativi ripetuti** solo per gli errori temporanei e solo per le operazioni **idempotenti**, quelle che si possono ripetere senza effetti doppi, come leggere un dato o impostare un valore (mentre "addebita 10 euro" non lo è, se non con un identificativo della richiesta che permetta di riconoscere i duplicati);
- **attesa esponenziale con jitter** tra un tentativo e l'altro: raddoppiare l'attesa a ogni tentativo riduce il carico, e aggiungere una componente casuale evita che tutti i client riprovino nello stesso istante, come mostra il laboratorio;
- **circuit breaker** (interruttore): dopo troppi errori verso un servizio, il chiamante smette per un po' di chiamarlo e fallisce subito, dandogli il tempo di riprendersi;
- **paratie** (*bulkhead*): risorse separate, come pool di connessioni distinti, per dipendenze diverse, così che il blocco di una non consumi le risorse delle altre;
- **scarto del carico** (*load shedding*) e **degradazione controllata**: quando il carico supera la capacità, meglio rifiutare subito una parte delle richieste, o offrire un servizio ridotto (risultati dalla cache, funzioni accessorie disattivate), che servirle tutte male.

### Ridondanza, backup e ripristino

La ridondanza elimina i **punti singoli di guasto**: più istanze dietro un bilanciatore, basi di dati replicate, più zone di disponibilità di un fornitore cloud, e per i servizi più critici più regioni. La ridondanza deve essere verificata: una replica mai provata spesso non funziona proprio quando serve. Per i dati si definiscono due obiettivi. Il **RPO** (*Recovery Point Objective*) è la quantità massima di dati che si accetta di perdere, misurata nel tempo: con un backup ogni notte, fino a 24 ore. Il **RTO** (*Recovery Time Objective*) è il tempo massimo per tornare a funzionare. Valori più piccoli richiedono soluzioni più costose, dalla replica continua ai siti di riserva sempre pronti. I backup seguono la regola 3-2-1-1 vista nel capitolo 33, e soprattutto vanno **ripristinati** periodicamente per prova: un backup mai ripristinato è un'ipotesi, non una garanzia.

Per verificare che il sistema regga davvero ai guasti, alcune organizzazioni li provocano di proposito, con la **chaos engineering**: nel 2011 Netflix rese noto Chaos Monkey, un programma che spegne a caso istanze in produzione durante l'orario di lavoro, costringendo i servizi a essere progettati per sopravvivere. Gli esperimenti si fanno con un'ipotesi esplicita ("se cade una zona, gli utenti non se ne accorgono"), un raggio d'azione limitato e la possibilità di fermarli subito, e partono dagli ambienti di prova prima di arrivare alla produzione.

## Quando le cose vanno male

### Gestire un'interruzione

Un'interruzione di servizio si gestisce con gli stessi principi degli incidenti di sicurezza del capitolo 33, adattati all'urgenza tecnica. Un **responsabile dell'incidente** coordina e decide, senza mettere personalmente le mani sui sistemi; uno o più operatori intervengono; una persona cura le **comunicazioni**, interne e verso gli utenti, per esempio con una pagina di stato aggiornata a intervalli regolari. La priorità è **ripristinare il servizio**, non capire subito la causa: se il problema è comparso dopo un rilascio, si torna alla versione precedente e si indaga dopo. Ogni decisione e ogni azione si annotano con l'ora, perché serviranno per il postmortem.

!!! esperienza "Dall'esperienza"
    In Croce Rossa, sulle ambulanze con il medico a bordo, come nella sicurezza informatica, mi ripeto sempre la stessa cosa: aspettati l'imprevisto, aspettati il peggio, e non pensare mai che sarà veloce o semplice, perché non lo è mai.


### I postmortem

Il **postmortem** è il documento che, dopo ogni incidente significativo, ricostruisce che cosa è successo, l'impatto, la linea temporale, le cause e i fattori che le hanno favorite, ciò che ha funzionato e ciò che non ha funzionato, e le azioni per evitare che si ripeta, ciascuna con un responsabile. Come la revisione degli incidenti di sicurezza, è **senza colpe**: se una persona ha potuto spegnere un servizio con un comando sbagliato, il problema è il sistema che lo ha permesso, non la persona. Molte aziende pubblicano i propri postmortem, che sono una fonte straordinaria per imparare:

- il **4 ottobre 2021** Facebook, Instagram e WhatsApp restarono irraggiungibili per circa sei ore: un comando di manutenzione ritirò per errore gli annunci BGP (capitolo 7) delle reti dei data center, i server DNS dell'azienda smisero di essere raggiungibili e, con essi, anche gli strumenti interni e i sistemi di accesso agli edifici che servivano per rimediare;
- il **20 ottobre 2025** una condizione di gara nel sistema automatico che gestisce i record DNS di DynamoDB, nella regione di AWS in Virginia, cancellò il record del servizio; da lì il guasto si propagò ad altri servizi che dipendevano da DynamoDB, e migliaia di applicazioni in tutto il mondo restarono ferme per buona parte della giornata;
- il **18 novembre 2025** un cambio di permessi in una base di dati fece raddoppiare le dimensioni di un file di configurazione del sistema anti-bot di Cloudflare; il file, distribuito automaticamente a tutta la rete, superava un limite previsto dal software, che andò in errore bloccando per ore una parte rilevante del Web;
- nel **luglio 2024** l'aggiornamento di un file di configurazione di CrowdStrike (capitolo 31) bloccò milioni di computer Windows.

Le lezioni si ripetono. I **cambiamenti** causano la maggior parte delle interruzioni, e i cambiamenti di **configurazione** sono rischiosi quanto quelli del codice, ma spesso sono distribuiti con molte meno cautele. Ogni modifica dovrebbe essere distribuita **progressivamente**, prima a una piccola parte dei sistemi, con controlli automatici e la possibilità di tornare indietro in un istante (capitolo 39). I componenti devono **validare** i dati e le configurazioni che ricevono e, se sono anomali, continuare con quelli precedenti invece di fermarsi. E i sistemi necessari per rimediare, come gli strumenti di accesso e di comunicazione, non devono dipendere da ciò che si vuole riparare.

## !Riepilogo

- La SRE affida l'esercizio a ingegneri che scrivono software, limita il lavoro ripetitivo e usa infrastruttura come codice, infrastruttura immutabile e GitOps.
- SLI misura ciò che vedono gli utenti, SLO ne fissa l'obiettivo interno, SLA l'impegno contrattuale; il budget d'errore, la differenza tra 100% e lo SLO, decide quando rilasciare e quando fermarsi.
- L'osservabilità si basa su metriche (Prometheus, segnali d'oro, RED, USE), registri strutturati e tracce distribuite, oggi unificati da OpenTelemetry.
- La media delle latenze inganna: servono i percentili, e nei sistemi distribuiti conta la coda della distribuzione.
- Gli allarmi segnalano sintomi e velocità di consumo del budget su due finestre; gli allarmi inutili vanno eliminati.
- Il tempo di risposta cresce come 1/(1 − ρ) con l'utilizzo: oltre l'80% un server è già in difficoltà; la legge di Little lega carico, tempo e richieste in corso.
- Timeout, tentativi con attesa esponenziale e jitter, idempotenza, circuit breaker, paratie e scarto del carico impediscono i guasti a catena; ridondanza, RPO, RTO, backup provati e chaos engineering preparano al guasto.
- Le interruzioni si gestiscono con ruoli chiari e priorità al ripristino; i postmortem senza colpe mostrano che cambiamenti e configurazioni causano la maggior parte dei disastri, e che vanno distribuiti per gradi e validati.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Che cos'è il toil? Perché la SRE ne limita la quota, e che cosa si fa del tempo liberato?</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Definisci SLI, SLO e SLA per il servizio di prenotazione di una mensa universitaria. Perché lo SLA deve essere meno severo dello SLO?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Un servizio con SLO del 99,9% su 30 giorni ha già consumato l'80% del budget d'errore al giorno 12. Che cosa prevede una politica del budget d'errore, e perché è utile averla concordata prima?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Perché un obiettivo del 100% di disponibilità è sbagliato anche quando sarebbe tecnicamente raggiungibile?</p>
<p class="esercizio"><span class="liv">◆</span> <b>5.</b> Quali sono i quattro segnali d'oro? Applica il metodo USE a un disco e il metodo RED a un'API.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Spiega con un esempio numerico perché la latenza media può essere rassicurante mentre molti utenti hanno un servizio pessimo.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Una pagina richiede in parallelo le risposte di 50 servizi, ciascuno lento nell'1% dei casi. Con quale probabilità la pagina è lenta? Quali tecniche riducono il problema?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Perché conviene allarmare sui sintomi e non sulle cause? Che cosa significa una velocità di consumo pari a 14,4?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Un server gestisce 500 richieste al secondo; ne arrivano 450. Secondo il modello M/M/1, quanto vale il tempo medio di risposta rispetto al tempo di servizio? Che cosa succede se il traffico cresce del 10%?</p>
<p class="esercizio"><span class="liv">◆</span> <b>10.</b> Con la legge di Little: un servizio riceve 300 richieste al secondo con un tempo medio di risposta di 200 ms. Quante richieste sono in corso in media?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Perché i tentativi ripetuti possono peggiorare un'interruzione? Spiega come attesa esponenziale, jitter e circuit breaker la attenuano, e perché l'idempotenza è necessaria.</p>
<p class="esercizio"><span class="liv">◆</span> <b>12.</b> Definisci RPO e RTO. Quali valori sono ragionevoli per il registro elettronico di una scuola e per il sistema di pagamenti di una banca?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Che cos'è la chaos engineering, e quali precauzioni servono prima di provarla in produzione?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> Dai postmortem di Facebook (2021), AWS (2025) e Cloudflare (2025) ricava tre lezioni comuni e, per ciascuna, una pratica che l'avrebbe applicata.</p>

## !Laboratorio di programmazione

I laboratori richiedono Python 3, Bash con gli strumenti standard e Node.js. Tutti i dati sono simulati con semi fissi, così che i risultati siano ripetibili.

### SLO, budget d'errore e allarmi

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Simula trenta giorni di traffico di un servizio con due incidenti, calcola lo SLI di disponibilità e il budget d'errore consumato, e realizza gli allarmi sulla velocità di consumo con finestre lunghe e brevi.</p>

Il servizio riceve circa mille richieste al minuto, con un tasso d'errore di fondo molto basso. Il giorno 14 un rilascio difettoso fa fallire il 30% delle richieste per 45 minuti; il giorno 25 un disco che rallenta fa salire gli errori allo 0,8% per dieci ore. Le tre regole sono quelle proposte dal libro di esercizi della SRE: velocità 14,4 su un'ora, 6 su sei ore, 1 su tre giorni.

```python
"""slo.py - SLI, SLO e budget d'errore di un servizio su 30 giorni, con gli allarmi
a "velocità di consumo" su due finestre raccomandati dal libro SRE di Google."""
import random

random.seed(3)
MINUTI = 30 * 24 * 60
SLO = 0.999                                  # 99,9% delle richieste senza errore
richieste, errori = [], []
for m in range(MINUTI):
    r = random.randint(800, 1200)            # richieste al minuto
    tasso = 0.0003
    if 20_000 <= m < 20_045:                 # giorno 14: un rilascio difettoso
        tasso = 0.30
    if 35_000 <= m < 35_600:                 # giorno 24: un disco che rallenta
        tasso = 0.008
    richieste.append(r)
    errori.append(sum(random.random() < tasso for _ in range(r)) if tasso > 0.001
                  else int(r * tasso + random.random()))

def it(x, formato):
    """numeri all'italiana: punto per le migliaia, virgola per i decimali"""
    return format(x, formato).replace(",", "_").replace(".", ",").replace("_", ".")


tot_r, tot_e = sum(richieste), sum(errori)
budget = (1 - SLO) * tot_r
print(f"richieste {it(tot_r, ',')}, errori {it(tot_e, ',')}")
print(f"SLI disponibilità {it(1 - tot_e / tot_r, '.4%')} (SLO {it(SLO, '.1%')})")
print(f"budget d'errore: {it(budget, ',.0f')} richieste, "
      f"consumato il {it(tot_e / budget, '.0%')}")


def consumo(fine, durata):
    """velocità di consumo: 1 = si esaurisce il budget esattamente in 30 giorni"""
    i = max(0, fine - durata)
    return (sum(errori[i:fine]) / sum(richieste[i:fine])) / (1 - SLO)


# allarmi: (finestra lunga, finestra breve, soglia) - entrambe sopra soglia
REGOLE = [("pagina", 60, 5, 14.4), ("pagina", 360, 30, 6), ("ticket", 4320, 360, 1)]
print("\nallarmi (inizio, regola, velocità di consumo):")
attivi = set()
for m in range(60, MINUTI, 5):
    for tipo, lunga, breve, soglia in REGOLE:
        chiave = (tipo, lunga)
        scatta = consumo(m, lunga) > soglia and consumo(m, breve) > soglia
        if scatta and chiave not in attivi:
            g, h = divmod(m, 1440)
            print(f"  giorno {g + 1:2} {h // 60:02d}:{h % 60:02d}  {tipo:6} finestra "
                  f"{lunga // 60:2} h  x{it(consumo(m, lunga), '5.1f')}")
        attivi.discard(chiave) if not scatta else attivi.add(chiave)
```

```text
richieste 43.205.966, errori 30.751
SLI disponibilità 99,9288% (SLO 99,9%)
budget d'errore: 43.206 richieste, consumato il 71%

allarmi (inizio, regola, velocità di consumo):
  giorno 14 21:25  pagina finestra  1 h  x 23,6
  giorno 14 21:30  pagina finestra  6 h  x  8,5
  giorno 14 21:35  ticket finestra 72 h  x  1,3
  giorno 25 11:50  pagina finestra  6 h  x  6,1
  giorno 25 14:00  ticket finestra 72 h  x  1,0
```

Il servizio ha rispettato lo SLO del mese, ma ha consumato il 71% del budget in due soli episodi. Il rilascio difettoso fa scattare in cinque minuti l'allarme più urgente, con una velocità di consumo di oltre 23: a quel ritmo il budget di un mese finirebbe in poco più di un giorno. Il disco lento è più subdolo: nessun minuto è drammatico, ma la regola sulle sei ore lo coglie dopo qualche ora, e una persona di turno può intervenire prima che il budget si esaurisca. La finestra breve di ciascuna regola fa sì che l'allarme si spenga appena il problema finisce. Estensioni: aggiungere uno SLO sulla latenza (percentuale di richieste sotto 300 ms) con il proprio budget; misurare per ogni regola il tempo tra l'inizio dell'incidente e l'allarme; scrivere le stesse regole in PromQL.

### I percentili della latenza

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆</span> Da un registro di accessi, calcola per ogni endpoint il numero di richieste, la media e i percentili 50, 95 e 99 della latenza, e conta le richieste oltre un secondo.</p>

Il registro, generato da un breve programma Python all'inizio dello script, contiene 20.000 richieste a tre endpoint; la ricerca è lentissima nel 4% dei casi. Il percentile si calcola ordinando i valori e prendendo quello nella posizione corrispondente.

```bash
#!/usr/bin/env bash
# latenze.sh - percentili di latenza da un registro di accessi:
# perché la media inganna
set -euo pipefail
cd "$(dirname "$0")"

# un registro sintetico di 20.000 richieste: la ricerca ogni tanto è molto lenta
python3 - > accessi.log <<'P'
import math, random
random.seed(5)
for i in range(20000):
    e = random.choice(["/api/prodotti", "/api/carrello", "/api/ricerca"])
    t = 0.02 - math.log(1 - random.random()) * 0.03          # quasi tutte veloci
    if e == "/api/ricerca" and random.random() < 0.04:       # 4% lentissime
        t = 1 + random.random() * 2
    print(f"2026-03-12T10:{i // 400:02d}:{i % 60:02d} GET {e} 200 {t:.3f}")
P

percentile() {   # percentile $1 (0-100) dei numeri ordinati sullo standard input
  awk -v p="$1" '{ v[NR] = $1 } END { k = int((NR - 1) * p / 100) + 1; print v[k] }'
}
printf '%-15s %6s %7s %7s %7s %7s\n' endpoint n media p50 p95 p99
for e in $(awk '{ print $3 }' accessi.log | sort -u); do
  valori=$(awk -v e="$e" '$3 == e { print $5 }' accessi.log | sort -n)
  n=$(wc -l <<< "$valori")
  media=$(awk '{ s += $1 } END { printf "%.3f", s / NR }' <<< "$valori")
  printf '%-15s %6d %7s %7s %7s %7s\n' "$e" "$n" "$media" \
    "$(percentile 50 <<< "$valori")" "$(percentile 95 <<< "$valori")" \
    "$(percentile 99 <<< "$valori")"
done
lente=$(awk '$5 > 1' accessi.log | wc -l)
echo "richieste oltre 1 s: $lente su $(wc -l < accessi.log)"
```

```text
endpoint             n   media     p50     p95     p99
/api/carrello     6667   0.051   0.041   0.111   0.166
/api/prodotti     6684   0.050   0.041   0.107   0.156
/api/ricerca      6649   0.127   0.042   0.156   2.471
richieste oltre 1 s: 260 su 20000
```

Le mediane dei tre endpoint sono identiche, e anche il 95° percentile della ricerca sembra accettabile; la media è un po' più alta, ma non abbastanza da allarmare. Solo il 99° percentile rivela il problema: una richiesta di ricerca su cento impiega più di due secondi. In un sito con migliaia di utenti, ciascuno dei quali fa decine di ricerche, quasi tutti incontreranno prima o poi quella lentezza. Per questo gli SLO di latenza si esprimono sui percentili alti e i grafici mostrano più percentili insieme, o istogrammi. Estensioni: calcolare il 99,9° percentile; raggruppare le latenze per minuto e trovare i minuti peggiori; ripetere i calcoli con il modulo `statistics` di Python e confrontare i risultati.

### Teoria delle code

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Simula una coda M/M/1 con un server da 100 richieste al secondo per utilizzi crescenti, e confronta il tempo medio di risposta con la formula 1/(μ − λ), calcolando anche il 99° percentile.</p>

```python
"""code.py - perché un server all'80% di utilizzo è già "pieno": simulazione di una
coda M/M/1 confrontata con la formula della teoria delle code."""
import random

random.seed(2)
MU = 100.0                       # il server serve in media 100 richieste al secondo


def simula(lam, n=200_000):
    """arrivi di Poisson (tasso lam), servizi esponenziali, una sola coda FIFO"""
    t_arrivo = libero = 0.0
    tempi = []
    for _ in range(n):
        t_arrivo += random.expovariate(lam)
        inizio = max(t_arrivo, libero)
        libero = inizio + random.expovariate(MU)
        tempi.append(libero - t_arrivo)
    tempi.sort()
    return sum(tempi) / n, tempi[int(0.99 * n)]


print("utilizzo  tempo medio  formula 1/(mu-lambda)  p99")
for rho in (0.5, 0.7, 0.8, 0.9, 0.95, 0.99):
    media, p99 = simula(rho * MU)
    print(f"{rho:7.0%}  {media * 1000:8.1f} ms  {1000 / (MU - rho * MU):15.1f} ms"
          f"  {p99 * 1000:6.0f} ms")
```

```text
utilizzo  tempo medio  formula 1/(mu-lambda)  p99
    50%      20.0 ms             20.0 ms      93 ms
    70%      33.3 ms             33.3 ms     150 ms
    80%      48.7 ms             50.0 ms     219 ms
    90%      93.7 ms            100.0 ms     425 ms
    95%     236.6 ms            200.0 ms    1196 ms
    99%    1112.7 ms           1000.0 ms    5224 ms
```

La simulazione conferma la formula, con le piccole differenze dovute al caso che crescono con l'utilizzo, perché le code lunghe sono più variabili. Il dato più importante è nell'ultima colonna: passando dal 50% al 90% di utilizzo il tempo medio quintuplica, e il 99° percentile passa da meno di un decimo di secondo a quasi mezzo secondo; al 99% di utilizzo gli utenti più sfortunati aspettano cinque secondi. È il motivo per cui i sistemi si dimensionano per un utilizzo ben lontano dal 100% e si sorveglia la **saturazione**, uno dei segnali d'oro. Estensioni: simulare due server con una coda comune (M/M/2) e confrontarli con un server due volte più veloce; rendere costante il tempo di servizio (coda M/D/1) e misurare l'effetto della variabilità; verificare la legge di Little contando le richieste presenti nel sistema.

### Tentativi, attese e jitter

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆◆</span> Simula mille client che, dopo un guasto di dieci secondi, riprovano le loro richieste secondo tre strategie (subito, con attesa esponenziale, con attesa esponenziale e jitter) contro un server che collassa se riceve più del doppio della sua capacità; misura il picco, il totale delle richieste e il tempo per servire tutti.</p>

Il generatore pseudocasuale con seme fisso (mulberry32) rende ripetibili i risultati; il collasso del server sotto un carico eccessivo, con un quinto della capacità normale, modella le code piene e i timeout di un sistema reale.

```javascript
// tentativi.mjs - 1.000 client riprovano dopo un guasto di 10 secondi:
// confronto tra ripetizione immediata, attesa esponenziale e attesa con jitter
const CLIENT = 1000, CAPACITA = 150, GUASTO = 10, DURATA = 120;

// generatore pseudocasuale con seme fisso (mulberry32), per risultati ripetibili
function casuale(seme) {
  return () => {
    seme = (seme + 0x6d2b79f5) | 0;
    let t = Math.imul(seme ^ (seme >>> 15), 1 | seme);
    t = (t + Math.imul(t ^ (t >>> 7), 61 | t)) ^ t;
    return ((t ^ (t >>> 14)) >>> 0) / 4294967296;
  };
}

function simula(attesa) {
  const rnd = casuale(42);
  // ogni client ha una richiesta da completare; prossimo = secondo del tentativo
  const client = Array.from({ length: CLIENT },
                            () => ({ prossimo: 0, tentativi: 0 }));
  let picco = 0, totale = 0, finito = -1;
  for (let t = 0; t < DURATA; t++) {
    const ora = client.filter((c) => c.prossimo === t);
    if (t > 0) picco = Math.max(picco, ora.length);   // dopo l'ondata iniziale
    totale += ora.length;
    // nessuna risposta durante il guasto; poi CAPACITA al secondo, ma se arrivano
    // più del doppio delle richieste il server collassa (code piene, timeout)
    let servite = t < GUASTO ? 0
                : ora.length > 2 * CAPACITA ? CAPACITA / 5 : CAPACITA;
    for (const c of ora) {
      if (servite > 0) { servite--; c.prossimo = Infinity; continue; }
      c.tentativi++;
      c.prossimo = t + Math.max(1, Math.round(attesa(c.tentativi, rnd)));
    }
    if (finito < 0 && client.every((c) => c.prossimo === Infinity)) finito = t;
  }
  return { picco, totale, finito };
}

const strategie = {
  "subito, ogni secondo": () => 1,
  "esponenziale": (n) => Math.min(2 ** n, 32),
  "esponenziale + jitter": (n, rnd) => rnd() * Math.min(2 ** n, 32),
};
console.log("strategia               picco/s  richieste totali  tutti serviti dopo");
for (const [nome, f] of Object.entries(strategie)) {
  const { picco, totale, finito } = simula(f);
  console.log(`${nome.padEnd(22)} ${String(picco).padStart(7)}  ` +
    `${String(totale).padStart(16)}  ${finito < 0 ? "oltre 120 s" : finito + " s"}`);
}
```

```text
strategia               picco/s  richieste totali  tutti serviti dopo
subito, ogni secondo      1000             26130  35 s
esponenziale              1000              6820  oltre 120 s
esponenziale + jitter      757              4917  40 s
```

Ripetere subito sembra funzionare, ma costa oltre 26.000 richieste, cinque volte più delle altre strategie: un server reale, sotto quel carico, avrebbe con buona probabilità ceduto del tutto. L'attesa esponenziale senza casualità è il caso peggiore: i client restano sincronizzati, riprovano tutti insieme a ondate sempre più distanziate, ogni ondata supera la capacità e il servizio non torna mai normale entro i due minuti della simulazione. Con il **jitter** le richieste si distribuiscono nel tempo, il picco si riduce e tutti vengono serviti con il minor numero di richieste. Le librerie dei fornitori cloud usano proprio questa strategia, con un limite massimo all'attesa e al numero di tentativi. Estensioni: aggiungere un circuit breaker lato client che sospende i tentativi dopo cinque fallimenti consecutivi; provare la variante *decorrelated jitter*; misurare il carico al secondo e disegnarlo in un grafico.

## !Progetto del capitolo

!!! progetto "Progetto: osservabilità e affidabilità di un servizio"
    **Obiettivo.** Prendere una piccola applicazione web (per esempio quella del capitolo 39), renderla osservabile, definirne gli obiettivi di servizio e verificarne il comportamento sotto carico e in caso di guasto.

    **Requisiti.**

    1. Strumentazione con OpenTelemetry per metriche, registri strutturati e tracce, raccolti con Prometheus e un sistema di tracce come Jaeger o Tempo, e un cruscotto Grafana con i quattro segnali d'oro.
    2. Due SLO documentati (disponibilità e latenza al 99° percentile), con il budget d'errore, la politica concordata e le regole d'allarme sulla velocità di consumo.
    3. Un test di carico con k6 o Locust che misuri la capacità e trovi il punto in cui la latenza esplode, confrontato con la teoria delle code.
    4. Timeout, tentativi con attesa esponenziale e jitter e un circuit breaker verso una dipendenza esterna simulata.
    5. Un esperimento di chaos engineering in ambiente di prova (spegnimento di un'istanza o rallentamento di una dipendenza) con ipotesi e risultati.
    6. Il postmortem, senza colpe, di un incidente simulato durante l'esperimento.

    **Consegna.** Il repository con la configurazione, i cruscotti esportati, i risultati dei test e i documenti.

    **Valutazione suggerita.** Osservabilità (30%), SLO e allarmi (20%), capacità e resilienza (30%), esperimento e postmortem (20%).

## !Soluzioni degli esercizi di teoria

1. Il lavoro manuale, ripetitivo, automatizzabile e senza valore duraturo, che cresce con le dimensioni del servizio (riavviare processi, applicare configurazioni a mano, rispondere alle stesse richieste). Limitarlo evita che il gruppo ne venga sommerso man mano che il servizio cresce; il tempo liberato si usa per automatizzare, migliorare l'affidabilità e lo strumento di lavoro.
2. SLI: percentuale di prenotazioni completate senza errore e percentuale di pagine servite in meno di un secondo. SLO: 99,5% su 30 giorni per entrambe, misurate negli orari di apertura. SLA: per esempio 99% al mese verso l'università, con penali. Lo SLA deve essere meno severo perché lo SLO deve avvisare in tempo, lasciando margine per intervenire prima che scattino le penali.
3. Che si sospendano i rilasci di nuove funzionalità, salvo correzioni urgenti, finché il consumo non rientra, e che il gruppo lavori su affidabilità, test e automazione. Concordarla prima rende la decisione oggettiva e la sottrae alle pressioni del momento.
4. Perché ogni nove in più costa moltissimo (ridondanza, processi, lentezza dei rilasci) mentre gli utenti non percepiscono la differenza, perché le loro reti e i loro dispositivi sono meno affidabili; e perché senza budget d'errore ogni cambiamento diventa un rischio inaccettabile, e il servizio smette di evolvere.
5. Latenza, traffico, errori, saturazione. USE per un disco: utilizzo (percentuale del tempo occupato), saturazione (lunghezza della coda di richieste), errori (errori di lettura e scrittura). RED per un'API: richieste al secondo, errori al secondo, distribuzione della durata.
6. Se 98 richieste durano 50 ms e 2 durano 5 secondi, la media è 149 ms, un valore che sembra accettabile, mentre il 2% degli utenti aspetta cinque secondi; con 99 richieste a 50 ms e una a 10 s la media sale a 150 ms, e nessuno capirebbe dalla media che un utente su cento aspetta dieci secondi.
7. 1 − 0,99<sup>50</sup> ≈ 0,39: quasi quattro pagine su dieci sono lente. Lo riducono le richieste ridondanti alle repliche (si usa la prima risposta), i timeout con risposta parziale, la riduzione della variabilità dei singoli servizi e del numero di dipendenze.
8. Perché i sintomi sono ciò che danneggia gli utenti, mentre molte cause possibili non hanno conseguenze, e altre cause non previste producono comunque sintomi. Una velocità di 14,4 significa che, se continua, il budget di 30 giorni si esaurisce in 30/14,4 ≈ 2 giorni.
9. ρ = 0,9, tempo medio 1/(1 − 0,9) = 10 volte il tempo di servizio (20 ms anziché 2 ms). Con il 10% di traffico in più, 495 richieste al secondo, ρ = 0,99 e il tempo diventa 100 volte quello di servizio: il sistema è di fatto saturo.
10. L = λW = 300 × 0,2 = 60 richieste in corso in media.
11. Perché un servizio in difficoltà riceve, oltre alle richieste normali, tutte quelle ripetute, e il carico aggiuntivo gli impedisce di riprendersi. L'attesa esponenziale riduce la frequenza dei tentativi, il jitter evita che i client si sincronizzino in ondate, il circuit breaker sospende del tutto le chiamate verso un servizio guasto. Senza idempotenza un tentativo ripetuto di un'operazione già eseguita, la cui risposta è andata persa, la eseguirebbe due volte (doppio addebito, doppio ordine).
12. RPO: dati che si accetta di perdere; RTO: tempo per tornare operativi. Registro elettronico: RPO di qualche ora o un giorno, RTO di alcune ore, purché non durante gli scrutini. Pagamenti: RPO praticamente zero (nessuna transazione persa, con replica sincrona) e RTO di minuti, con siti di riserva pronti.
13. La pratica di provocare guasti in modo controllato per verificare che il sistema li sopporti. Precauzioni: ipotesi esplicita, metriche per osservarne l'effetto, raggio d'azione limitato, possibilità di interrompere subito, esperimenti prima in ambienti di prova, orari con il personale presente, comunicazione ai gruppi coinvolti.
14. I cambiamenti, anche di configurazione, causano le interruzioni: distribuzione progressiva con controlli automatici e annullamento immediato. I componenti devono resistere a dati anomali: validazione delle configurazioni e uso dell'ultima versione valida invece di fermarsi. Gli strumenti per rimediare non devono dipendere dal sistema guasto: accessi, DNS e comunicazioni di emergenza indipendenti, provati con esercitazioni.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 16 ore: SRE, SLO e budget d'errore (4 ore), osservabilità, percentili e allarmi (4 ore), code, capacità e resilienza (4 ore), incidenti e postmortem (2 ore), più il laboratorio e il progetto.
    - **Prerequisiti**: reti e sistemi distribuiti dei capitoli 8 e 10, statistica del capitolo 23 per i percentili e le distribuzioni, pipeline e rilasci del capitolo 39.
    - **Cruscotti veri**: Prometheus e Grafana si installano in pochi minuti con Docker Compose; strumentare insieme una piccola applicazione e guardarla rallentare durante un test di carico vale più di molte spiegazioni sulle code.
    - **Leggere i postmortem**: assegnare a ogni gruppo un postmortem pubblico (Facebook, AWS, Cloudflare, GitLab 2017, e la raccolta *danluu/post-mortems* su GitHub) da presentare alla classe con la linea temporale e le lezioni apprese.
    - **Gioco di ruolo**: simulare un'interruzione, con un responsabile, un operatore e un comunicatore e informazioni distribuite un po' alla volta, mostra perché i ruoli contano più dell'abilità tecnica dei singoli.
    - **Errori comuni**: inseguire il 100%; guardare solo le medie; allarmi su ogni metrica; ripetere i tentativi senza attesa; considerare un backup valido senza averlo mai ripristinato.
    - **Verifica**: esercizi 1, 2, 5, 9, 10 e 12 per lo scritto; 3, 4, 6–8, 11, 13 e 14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- B. Beyer, C. Jones, J. Petoff, N. Murphy (a cura di), *Site Reliability Engineering* e *The Site Reliability Workbook*, O'Reilly, disponibili gratuitamente su sre.google.
- C. Majors, L. Fong-Jones, G. Miranda, *Observability Engineering*, O'Reilly, 2022.
- B. Gregg, *Systems Performance*, 2ª edizione, Addison-Wesley, 2020.
- M. Nygard, *Release It!*, 2ª edizione, Pragmatic Bookshelf, 2018.

