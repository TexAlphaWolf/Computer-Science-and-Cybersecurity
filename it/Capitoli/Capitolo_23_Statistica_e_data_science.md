<p class="lead">Ogni organizzazione produce dati in continuazione: vendite, accessi, misure di sensori, registri dei server, risultati scolastici, cartelle cliniche. Trasformarli in conoscenza utile per decidere è il compito della data science, che unisce statistica, programmazione e conoscenza del dominio. Per chi lavora nella sicurezza informatica i dati sono la materia prima quotidiana: milioni di eventi da cui distinguere il comportamento normale da quello anomalo, allarmi da valutare, rischi da quantificare. Questo capitolo presenta i fondamenti della statistica descrittiva e inferenziale, gli strumenti della data science in Python, la regressione e le serie temporali, e infine il loro uso nella sicurezza, con un'attenzione particolare agli errori di ragionamento più comuni e all'etica dei dati.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - descrivere il ciclo di un progetto di data science e i tipi di variabili;
    - calcolare e interpretare media, mediana, quantili, varianza e deviazione standard, e riconoscere i valori anomali;
    - descrivere le distribuzioni più comuni e il loro uso nei dati informatici;
    - misurare la correlazione senza confonderla con la causalità, e riconoscere il paradosso di Simpson;
    - applicare il teorema di Bayes, evitando l'errore della frequenza di base negli allarmi di sicurezza;
    - costruire intervalli di confidenza, eseguire test d'ipotesi e interpretare correttamente il valore p;
    - usare NumPy, pandas e matplotlib per pulire, esplorare, aggregare e visualizzare i dati;
    - costruire una regressione lineare e un semplice rilevatore di anomalie su una serie temporale;
    - riconoscere i problemi di privacy, di distorsione e di reidentificazione nell'uso dei dati.

## Dati e data science

### Il ciclo di un progetto

Un progetto di data science non inizia dai dati, ma da una **domanda**: quali studenti rischiano di non essere ammessi all'esame? Quali server stanno per esaurire lo spazio? Quale di questi accessi è un attacco? Il percorso tipico, formalizzato in modelli come il CRISP-DM (*Cross-Industry Standard Process for Data Mining*), procede per fasi che si ripetono più volte: comprensione del problema, raccolta dei dati, preparazione e pulizia, esplorazione, costruzione di un modello, valutazione, comunicazione dei risultati e messa in uso. È esperienza comune che la preparazione dei dati, cioè trovare le fonti, unirle, correggere errori e valori mancanti, uniformare formati e unità di misura, occupi la parte maggiore del tempo.

<figure>
<img src="fig/c23_ciclo.svg" alt="">
<figcaption>Figura – Il ciclo di un progetto di data science: dalla domanda ai dati, alla pulizia, all'esplorazione, al modello e alla comunicazione dei risultati, con ritorni frequenti alle fasi precedenti quando l'esplorazione o la valutazione rivelano problemi.</figcaption>
</figure>

### Tipi di variabili

Una **variabile** è una caratteristica misurata su ogni unità osservata (uno studente, un accesso, un pacchetto). Il tipo di variabile determina quali operazioni e quali grafici hanno senso.

- Le variabili **qualitative** (o categoriali) sono **nominali** se le categorie non hanno ordine (protocollo, paese, sistema operativo) e **ordinali** se lo hanno (gravità bassa, media, alta; voto in giudizi).
- Le variabili **quantitative** sono **discrete** se assumono valori interi contabili (numero di accessi, pacchetti persi) e **continue** se possono assumere qualsiasi valore in un intervallo (latenza, temperatura, durata).

Ha senso calcolare la media di una latenza, non di un codice di stato HTTP, che pure è un numero; ha senso ordinare le gravità, non i paesi. Quasi sempre, inoltre, non si osserva l'intera **popolazione** che interessa, ma un **campione**: gli studenti di una classe, gli accessi di una settimana, le risposte a un questionario. La statistica inferenziale studia che cosa si può dire della popolazione a partire dal campione, e con quale incertezza, ed è possibile solo se il campione è rappresentativo: un sondaggio sulle abitudini digitali condotto solo online, per esempio, esclude per costruzione chi non usa Internet.

## Statistica descrittiva

### Indici di posizione

La **media aritmetica** è la somma dei valori divisa per il loro numero. La **mediana** è il valore centrale dopo averli ordinati (o la media dei due centrali, se sono in numero pari): metà dei valori sono minori o uguali, metà maggiori o uguali. La **moda** è il valore più frequente, l'unico indice di posizione definito anche per le variabili nominali.

La differenza tra media e mediana è fondamentale con i dati reali dell'informatica. I tempi di risposta di un server, misurati in millisecondi, potrebbero essere 24, 25, 26, 27, 28, 28, 29, 30 e, una volta, 180: la media vale 44,1 ms, un valore che nessuna richiesta ha avuto, mentre la mediana vale 28 ms e descrive bene la richiesta tipica. La media è sensibile ai **valori estremi**, la mediana no: si dice che la mediana è un indice **robusto**. Per i tempi di risposta, le dimensioni dei file, i redditi e molte altre grandezze con valori occasionali molto grandi, la mediana è l'indice da riportare.

I **quantili** generalizzano la mediana: il quantile di ordine *p* lascia alla sua sinistra una frazione *p* dei dati. I **quartili** dividono i dati in quattro parti uguali (*Q*<sub>1</sub>, la mediana *Q*<sub>2</sub>, *Q*<sub>3</sub>), i **percentili** in cento. Nei servizi informatici gli obiettivi di prestazione si esprimono proprio con i percentili: "il 99% delle richieste deve essere servito in meno di 200 ms" significa che il 99° percentile, il **p99**, deve essere inferiore a 200 ms (capitolo 40). Una media bassa può nascondere una coda di richieste lentissime, che sono quelle che gli utenti ricordano.

### Indici di dispersione

Due insiemi di dati possono avere la stessa media e comportarsi in modo molto diverso. La **varianza** misura la dispersione come media dei quadrati degli scarti dalla media; la **deviazione standard** è la sua radice quadrata, espressa nella stessa unità dei dati:

<p class="formula">s² = Σ (x<sub>i</sub> − x̄)² / (n − 1)&emsp;&emsp;&emsp;s = √s²</p>

La divisione per *n* − 1 invece che per *n* (correzione di Bessel) rende la varianza del campione una stima corretta di quella della popolazione. L'**intervallo interquartile** (IQR = *Q*<sub>3</sub> − *Q*<sub>1</sub>), che contiene la metà centrale dei dati, è l'indice di dispersione robusto, insensibile ai valori estremi; un altro è la **deviazione assoluta mediana** (MAD), la mediana delle distanze dalla mediana, usata nel laboratorio per rilevare le anomalie.

Il **diagramma a scatola** (*box plot*) riassume una distribuzione in un'unica figura: la scatola va da *Q*<sub>1</sub> a *Q*<sub>3</sub> con una linea sulla mediana, i "baffi" si estendono fino ai valori più estremi entro 1,5 IQR dalla scatola, e i punti oltre i baffi sono segnalati come possibili **valori anomali** (*outlier*), secondo la regola proposta da John Tukey. Un valore anomalo non va eliminato automaticamente: può essere un errore di misura, ma anche il dato più interessante di tutti, come un trasferimento di dati notturno di un utente che di giorno scarica pochi megabyte.

### Distribuzioni

La **distribuzione** di una variabile descrive quanto spesso compare ciascun valore, e si visualizza con l'**istogramma**. Alcune forme ricorrono continuamente.

- La **distribuzione normale** (o gaussiana), simmetrica e a campana, descrive bene gli errori di misura e le grandezze che sono somme di molti piccoli contributi indipendenti; circa il 68% dei valori cade entro una deviazione standard dalla media, il 95% entro due e il 99,7% entro tre.
- La **distribuzione di Poisson** descrive il numero di eventi indipendenti in un intervallo (richieste al minuto, pacchetti in arrivo, guasti in un anno), con media e varianza uguali.
- La **distribuzione esponenziale** descrive i tempi tra eventi indipendenti, come gli intervalli tra le richieste a un server.
- Le distribuzioni **asimmetriche a coda lunga**, come la lognormale e quella di Pareto, descrivono tempi di risposta, dimensioni dei file, popolarità dei contenuti, numero di connessioni per indirizzo: pochi valori enormi e moltissimi piccoli. Per esse media e deviazione standard sono poco informative, e si usano mediana e percentili.

<figure>
<img src="fig/c23_distribuzioni.svg" alt="">
<figcaption>Figura – Una distribuzione normale e una lognormale con la stessa mediana: nella seconda, asimmetrica, la coda di valori grandi sposta la media a destra della mediana, e il 99° percentile è molto più lontano.</figcaption>
</figure>

### Correlazione e causalità

Il **coefficiente di correlazione di Pearson** *r*, compreso tra −1 e 1, misura quanto due variabili quantitative sono legate da una relazione **lineare**: vicino a 1 crescono insieme, vicino a −1 una cresce quando l'altra cala, vicino a 0 non c'è relazione lineare. Il **coefficiente di Spearman** applica lo stesso calcolo ai ranghi dei dati, e misura le relazioni monotone anche non lineari, in modo robusto rispetto ai valori estremi.

Un numero da solo non basta mai. Nel 1973 lo statistico Francis Anscombe costruì quattro insiemi di undici punti con la stessa media e la stessa varianza delle due variabili, la stessa correlazione (*r* = 0,816) e la stessa retta di regressione, ma di forma completamente diversa: una nuvola lineare, una curva, una retta perfetta con un valore anomalo, un gruppo verticale con un solo punto lontano. La lezione è che i dati vanno sempre **visualizzati** prima di essere riassunti.

<figure>
<img src="fig/c23_anscombe.svg" alt="">
<figcaption>Figura – Il quartetto di Anscombe: quattro insiemi di dati con medie, varianze, correlazione (0,816) e retta di regressione (y = 3 + 0,5x) identiche, ma relazioni del tutto diverse.</figcaption>
</figure>

Soprattutto, **correlazione non implica causalità**. Due grandezze possono essere correlate perché entrambe dipendono da una terza (*variabile confondente*): il numero di allarmi del sistema di rilevamento e il numero di incidenti crescono insieme con il numero di dipendenti, senza che gli allarmi causino gli incidenti. Una forma estrema del problema è il **paradosso di Simpson**, in cui una tendenza presente in ogni gruppo si inverte quando i gruppi vengono uniti. Un esempio classico è uno studio medico del 1986 su due trattamenti per i calcoli renali.

| | Trattamento A | Trattamento B |
|---|---|---|
| calcoli piccoli | **93%** (81 su 87) | 87% (234 su 270) |
| calcoli grandi | **73%** (192 su 263) | 69% (55 su 80) |
| totale | 78% (273 su 350) | **83%** (289 su 350) |

Il trattamento A ha avuto più successo sia con i calcoli piccoli sia con quelli grandi, ma nel totale sembra peggiore. Il motivo è che A era stato usato soprattutto per i casi difficili (i calcoli grandi), che hanno meno successo con qualunque trattamento. Lo stesso errore si commette confrontando, per esempio, il tasso di incidenti di due reparti che gestiscono sistemi con esposizione molto diversa. Per stabilire una relazione di causa servono esperimenti controllati, con assegnazione casuale dei trattamenti, o metodi di inferenza causale che tengano conto dei confondenti.

## Probabilità e inferenza

### Probabilità e teorema di Bayes

La **probabilità** di un evento è un numero tra 0 e 1 che ne misura la possibilità; per eventi indipendenti la probabilità che si verifichino entrambi è il prodotto delle probabilità. La **probabilità condizionata** P(A | B) è la probabilità di A sapendo che si è verificato B, e il **teorema di Bayes** permette di invertirla:

<p class="formula">P(A | B) = P(B | A) · P(A) / P(B)</p>

Il teorema ha una conseguenza pratica che ogni analista della sicurezza deve conoscere, perché contraddice l'intuizione. Un sistema di rilevamento delle intrusioni riconosce il 99% degli attacchi e dà un falso allarme solo nell'1% degli eventi normali; tra gli eventi che analizza, uno su mille è un attacco. Quando suona un allarme, qual è la probabilità che si tratti davvero di un attacco? Non il 99%, ma circa il **9%**:

<p class="formula">P(attacco | allarme) = (0,99 · 0,001) / (0,99 · 0,001 + 0,01 · 0,999) ≈ 0,09</p>

Con le **frequenze naturali** il risultato diventa evidente: su un milione di eventi, mille sono attacchi e 990 vengono rilevati; ma dei 999 000 eventi normali, l'1% (9990) produce un falso allarme. Su 10 980 allarmi, solo 990 sono veri. È l'**errore della frequenza di base** (*base rate fallacy*): quando il fenomeno cercato è raro, anche un rilevatore molto accurato produce soprattutto falsi allarmi. È la causa della "fatica da allarmi" dei SOC (capitolo 33), e spiega perché ridurre i falsi positivi conta quanto aumentare il rilevamento.

<figure>
<img src="fig/c23_bayes.svg" alt="">
<figcaption>Figura – L'errore della frequenza di base con le frequenze naturali: su un milione di eventi, i 990 attacchi rilevati sono sommersi da 9990 falsi allarmi, e solo un allarme su undici corrisponde a un attacco.</figcaption>
</figure>

### Stime e intervalli di confidenza

La media di un campione è una **stima** della media della popolazione, che cambierebbe con un altro campione. La **legge dei grandi numeri** garantisce che, al crescere del campione, la media campionaria si avvicini a quella vera; il **teorema del limite centrale** aggiunge che, per campioni abbastanza grandi, la media campionaria ha una distribuzione approssimativamente normale qualunque sia la distribuzione dei dati, con deviazione standard (l'**errore standard**) pari a *s*/√*n*. Ne segue che, per dimezzare l'incertezza di una stima, serve un campione quattro volte più grande.

Un **intervallo di confidenza** al 95% è un intervallo costruito con un procedimento che, ripetuto su molti campioni, contiene il valore vero nel 95% dei casi; per una media e un campione grande è approssimativamente *x̄* ± 1,96 · *s*/√*n*. Riportare una stima senza il suo intervallo è come dare una misura senza l'unità: "il tempo medio di risoluzione degli incidenti è sceso da 4,1 a 3,8 ore" non significa nulla se l'intervallo è di più o meno un'ora. Quando le formule non si applicano, per esempio per la mediana o per un percentile, si usa il **bootstrap**: si estraggono dal campione, con reinserimento, migliaia di nuovi campioni della stessa dimensione, si calcola la statistica su ciascuno e si prendono i quantili 2,5% e 97,5% dei risultati.

### Test d'ipotesi e valore p

Un **test d'ipotesi** valuta se i dati sono compatibili con un'**ipotesi nulla** H<sub>0</sub>, di solito "non c'è differenza" o "non c'è effetto". Si calcola una statistica dai dati e il **valore p**: la probabilità di osservare, *se H<sub>0</sub> fosse vera*, un risultato almeno così estremo. Se il valore p è inferiore a una soglia fissata in anticipo, tipicamente 0,05, si rifiuta H<sub>0</sub>. Si possono commettere due errori: rifiutare un'ipotesi nulla vera (**errore di primo tipo**, un falso positivo, con probabilità pari alla soglia) e non rifiutare un'ipotesi nulla falsa (**errore di secondo tipo**, un falso negativo); la **potenza** del test è la probabilità di rilevare un effetto che esiste davvero, e cresce con la dimensione del campione.

Il valore p è tra i concetti più fraintesi della scienza, tanto che nel 2016 l'American Statistical Association pubblicò una dichiarazione apposita. Un valore p **non** è la probabilità che l'ipotesi nulla sia vera, né la probabilità che il risultato sia dovuto al caso; un risultato "statisticamente significativo" può essere irrilevante nella pratica, se l'effetto è minimo e il campione enorme; e un valore p superiore a 0,05 non dimostra l'assenza di un effetto. Il problema dei **confronti multipli** è altrettanto insidioso: provando venti ipotesi false con soglia 0,05, ci si aspetta in media un risultato "significativo" per puro caso, e chi prova molte analisi e riporta solo quelle riuscite (*p-hacking*) produce scoperte inesistenti. Le difese sono dichiarare in anticipo ipotesi e analisi, correggere la soglia per il numero di confronti (per esempio con il metodo di Bonferroni), riportare sempre la dimensione dell'effetto con il suo intervallo di confidenza e replicare i risultati.

Gli **esperimenti A/B**, usati da tutti i servizi web per decidere tra due versioni di una pagina, di un messaggio o di un algoritmo, applicano esattamente questi strumenti: gli utenti vengono assegnati a caso alle due versioni, e un test d'ipotesi stabilisce se la differenza osservata è compatibile con il caso. L'assegnazione casuale è ciò che permette, a differenza dei dati osservazionali, di concludere che la differenza è *causata* dalla versione. Il laboratorio ne analizza uno con il test t e con il bootstrap.

## Gli strumenti della data science

### NumPy e il calcolo vettoriale

L'ecosistema Python (capitolo 12) è oggi lo standard della data science, insieme al linguaggio R, preferito da molti statistici. Alla base c'è **NumPy**, che offre array multidimensionali di valori dello stesso tipo, memorizzati in modo contiguo, e operazioni **vettoriali** eseguite in codice C compilato sull'intero array: invece di un ciclo Python su un milione di numeri, si scrive un'unica espressione, da cinquanta a cento volte più veloce. Sopra NumPy sono costruiti SciPy (statistica, ottimizzazione, elaborazione dei segnali), pandas, matplotlib e scikit-learn (capitolo 24).

```python
import numpy as np

latenze = np.array([24, 25, 26, 27, 28, 28, 29, 30, 180])   # millisecondi
print(latenze.mean(), np.median(latenze))      # 44.11…  28.0
print(np.percentile(latenze, [25, 75, 99]))    # [ 26.  29. 168.]
lente = latenze[latenze > 100]                 # selezione con una maschera
z = (latenze - latenze.mean()) / latenze.std(ddof=1)   # punteggi z, vettoriali
```

### pandas

**pandas** introduce il **DataFrame**, una tabella con colonne di tipi diversi e un indice, simile a una tabella SQL (capitolo 19) o a un foglio di calcolo, ma manipolabile con il codice. Le operazioni principali sono la lettura da CSV, JSON, Excel, Parquet e database; la selezione di righe e colonne; la pulizia dei valori mancanti e dei tipi; il raggruppamento con aggregazione (`groupby`, l'equivalente di `GROUP BY`); le giunzioni (`merge`, l'equivalente di `JOIN`); le tabelle pivot; e il ricampionamento delle serie temporali.

```python
import pandas as pd

eventi = pd.read_csv("accessi.csv", parse_dates=["istante"])
eventi["esito"] = eventi["esito"].astype("category")

riepilogo = (eventi
    .query("esito == 'FALLITO'")
    .groupby("ip")
    .agg(tentativi=("utente", "size"),
         utenti_diversi=("utente", "nunique"),
         primo=("istante", "min"), ultimo=("istante", "max"))
    .sort_values("tentativi", ascending=False))

per_ora = eventi.set_index("istante").resample("1h").size()   # eventi all'ora
```

Il codice si scrive di solito in un **notebook Jupyter**, un documento che alterna celle di codice, risultati, grafici e testo, ideale per l'esplorazione e per comunicare un'analisi; i notebook hanno però un rischio noto, l'esecuzione delle celle in ordine diverso da quello in cui compaiono, che produce risultati non riproducibili. Il codice di un'analisi che diventa uno strumento va spostato in moduli Python normali, con test. Per i dati che non stanno in memoria si usano librerie come **Polars** (scritta in Rust, molto più veloce di pandas su molte operazioni), **DuckDB** (un database analitico incorporato che interroga in SQL file CSV e Parquet) e, oltre la singola macchina, **Apache Spark** (capitolo 10). Il formato **Parquet**, a colonne e compresso, è lo standard per i dati analitici: occupa una frazione dello spazio di un CSV e si legge molto più velocemente.

### Visualizzare i dati

Un buon grafico è spesso il risultato più utile di un'analisi. **matplotlib** è la libreria di base, con controllo completo su ogni elemento; **seaborn** costruisce sopra di essa grafici statistici con poche righe; **Plotly** e **Altair** producono grafici interattivi per il web. La scelta del grafico dipende dalla domanda: l'istogramma e il box plot mostrano una distribuzione, il grafico a dispersione la relazione tra due variabili, la linea l'andamento nel tempo, le barre il confronto tra categorie.

Alcune regole valgono sempre. Gli assi delle barre partono da zero, altrimenti le differenze appaiono esagerate; i grafici a torta e le prospettive tridimensionali distorcono la percezione e vanno evitati; ogni asse ha un nome e un'unità di misura; i colori distinguono categorie in modo leggibile anche da chi ha difficoltà a distinguere il rosso dal verde; e il titolo può dire direttamente la conclusione ("Gli accessi falliti si concentrano di notte") invece di descrivere il grafico. Molti modi di "mentire con le statistiche", descritti da Darrell Huff già nel 1954, sono scelte grafiche: assi troncati, scale non lineari non dichiarate, aree che crescono con il quadrato del valore. Vale anche il principio opposto, formulato da Edward Tufte: ogni elemento del grafico che non rappresenta dati (griglie fitte, ombre, sfondi decorati) va ridotto al minimo, perché distrae dal messaggio. Un buon controllo finale è mostrare il grafico a un collega per pochi secondi e chiedergli che cosa ha capito: se la risposta non coincide con la conclusione dell'analisi, il grafico va rifatto.

## Modelli

### La regressione lineare

La **regressione lineare** descrive una variabile *y* come funzione lineare di una o più variabili *x*, più un errore: *y* = *a* + *b*·*x* + ε. Il metodo dei **minimi quadrati** sceglie *a* e *b* che rendono minima la somma dei quadrati degli scarti tra i valori osservati e quelli previsti (i **residui**). Il **coefficiente di determinazione** *R*², tra 0 e 1, indica la frazione della variabilità di *y* spiegata dal modello. Un modello va sempre verificato guardando i residui: se mostrano una struttura (una curva, un ventaglio che si allarga), la relazione non è lineare o la variabilità non è costante, e il modello va cambiato, come insegna il quartetto di Anscombe.

La regressione serve a **descrivere** una relazione (di quanto aumenta in media il tempo di risposta per ogni cento utenti in più?) e a **prevedere** (quanto spazio su disco servirà fra sei mesi?), ma una previsione è affidabile solo nell'intervallo dei dati osservati: estrapolare una tendenza molto al di fuori, per esempio la crescita di un servizio per dieci anni, porta facilmente a conclusioni assurde. La regressione **logistica**, che prevede una probabilità invece di un valore, e i modelli più complessi del capitolo 24 estendono le stesse idee.

### Serie temporali

Molti dati informatici sono **serie temporali**: misure ordinate nel tempo, come gli accessi all'ora, il traffico di rete al minuto, l'uso della CPU al secondo. Una serie si può scomporre in una **tendenza** (crescita o calo di lungo periodo), una o più componenti **stagionali** (cicli giornalieri e settimanali, molto marcati nel traffico di un'organizzazione: poco di notte e nel fine settimana) e una componente **residua**. Le **medie mobili** smussano le fluttuazioni e mettono in evidenza la tendenza; il confronto con lo stesso momento del ciclo precedente (la stessa ora della settimana prima) rimuove la stagionalità. Strumenti come la scomposizione STL, i modelli ARIMA e il livellamento esponenziale permettono di prevedere i valori futuri, con un intervallo di incertezza.

## Dati e sicurezza

### Linee di base e anomalie

Gran parte del rilevamento delle minacce si basa su un'idea statistica semplice: definire il comportamento **normale** (la *linea di base*) e segnalare ciò che se ne discosta molto. Un utente che di solito scarica qualche centinaio di megabyte al giorno e una notte ne scarica cinquanta gigabyte; un server che di solito contatta tre indirizzi e all'improvviso ne contatta mille; un account che si collega sempre dall'Italia e compare da un altro continente un'ora dopo. I sistemi di **UEBA** (*User and Entity Behavior Analytics*) dei SIEM moderni (capitolo 33) costruiscono queste linee di base per ogni utente e ogni macchina.

Gli strumenti più semplici sono anche i più trasparenti. Il **punteggio z** misura quante deviazioni standard un valore dista dalla media, ed è adatto ai dati approssimativamente normali; il **punteggio z robusto**, calcolato con mediana e MAD, non viene "contaminato" dalle stesse anomalie che cerca, ed è più adatto ai dati con code lunghe. Per le serie con un ciclo giornaliero e settimanale, il confronto va fatto con la linea di base di quella stessa ora e di quello stesso giorno: mille accessi alle 10 di un martedì sono normali, alle 3 di una domenica no. Il laboratorio costruisce un rilevatore di questo tipo. L'errore della frequenza di base vale anche qui: con migliaia di utenti e di misure al giorno, una soglia troppo bassa sommerge gli analisti di falsi allarmi, e la soglia va scelta guardando quanti allarmi produce davvero sui dati storici.

### Privacy, reidentificazione ed etica

I dati su cui si lavora riguardano spesso persone, e la loro analisi è soggetta al GDPR (capitolo 38). Due concetti vanno distinti con cura. La **pseudonimizzazione** sostituisce gli identificativi diretti (nome, codice fiscale) con codici, ma chi possiede la tabella di corrispondenza può tornare alle persone, e per il GDPR i dati restano personali. L'**anonimizzazione** rende impossibile identificare le persone con mezzi ragionevoli, ed è molto più difficile di quanto sembri.

Nel 2006 Netflix pubblicò, per una competizione, i voti dati ai film da circa mezzo milione di utenti, sostituendo i nomi con numeri. Arvind Narayanan e Vitaly Shmatikov mostrarono che bastava conoscere pochi voti e le date approssimative in cui un utente li aveva dati, per esempio dalle recensioni pubbliche su un altro sito, per identificarlo nel dataset con alta probabilità, rivelando tutti i suoi altri voti. Già negli anni Novanta Latanya Sweeney aveva stimato che data di nascita, sesso e codice postale bastano a identificare in modo univoco circa l'87% della popolazione degli Stati Uniti. Le tecniche di protezione comprendono la generalizzazione e la soppressione dei dati fino a garantire che ogni combinazione di attributi corrisponda ad almeno *k* persone (*k-anonimato*) e, con garanzie matematiche più forti, la **privacy differenziale**, che aggiunge ai risultati delle analisi un rumore calibrato in modo che la presenza o l'assenza di una singola persona non cambi in modo apprezzabile il risultato; il censimento statunitense del 2020 l'ha usata per pubblicare le proprie statistiche.

Infine, i dati raccontano il passato, compresi i suoi squilibri. Un'analisi su dati raccolti in modo distorto, o un modello addestrato su decisioni passate discriminatorie, riproduce e amplifica quelle distorsioni, come si vedrà per l'intelligenza artificiale nel capitolo 24. Chiedersi da dove vengono i dati, chi manca, chi verrà influenzato dalle conclusioni e se l'uso è proporzionato allo scopo fa parte del lavoro tecnico tanto quanto scrivere il codice.

## !Riepilogo

- La data science segue un ciclo: domanda, raccolta, pulizia, esplorazione, modello, valutazione, comunicazione; la pulizia dei dati occupa di solito la parte più lunga, e ogni fase può riportare a quelle precedenti.
- Le variabili sono quantitative (discrete o continue) o qualitative (nominali o ordinali); il tipo decide quali indici e quali grafici hanno senso.
- La media è sensibile ai valori estremi, la mediana no; per i dati asimmetrici, come i tempi di risposta, contano mediana e percentili alti (p95, p99). La dispersione si misura con deviazione standard, scarto interquartile e MAD.
- Molti fenomeni informatici seguono distribuzioni con code lunghe (lognormali, di Pareto), non la normale; le statistiche riassuntive non bastano, come mostra il quartetto di Anscombe: i dati vanno sempre guardati.
- La correlazione non implica causalità: variabili confondenti, causalità inversa e il paradosso di Simpson ingannano facilmente; solo un esperimento randomizzato, come un test A/B, stabilisce un effetto causale.
- Il teorema di Bayes spiega l'errore della frequenza di base: con eventi rari, anche un rilevatore molto accurato produce soprattutto falsi allarmi.
- Gli intervalli di confidenza, anche con il bootstrap, esprimono l'incertezza di una stima; il valore p misura quanto i dati sarebbero sorprendenti se non ci fosse alcun effetto, e con molti test i falsi positivi sono garantiti.
- NumPy, pandas, matplotlib, SQL e i notebook sono gli strumenti quotidiani; Polars, DuckDB, Spark e Parquet servono per i grandi volumi.
- Le linee di base per fascia oraria e il punteggio z robusto sono la base del rilevamento delle anomalie; la soglia si sceglie guardando quanti allarmi produce davvero.
- La pseudonimizzazione non è anonimizzazione: pochi attributi bastano a reidentificare le persone; k-anonimato e privacy differenziale offrono protezioni, e l'uso dei dati va giudicato anche dal punto di vista etico.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Classifica le variabili seguenti come quantitative discrete, quantitative continue, qualitative nominali o qualitative ordinali: numero di porte aperte su un server, tempo di risposta, sistema operativo, gravità di una vulnerabilità (bassa, media, alta, critica), codice di stato HTTP.</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> In un'azienda nove dipendenti guadagnano 30 000 euro l'anno e il direttore 330 000. Calcola media e mediana. Quale delle due descrive meglio lo stipendio "tipico"?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Perché il contratto di servizio di un sito si esprime di solito con il 95° o il 99° percentile del tempo di risposta e non con la media?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Calcola mediana, scarto interquartile e MAD dei valori 12, 14, 15, 15, 16, 18, 95. Quali valori sono anomali secondo la regola di Tukey?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Che cosa insegna il quartetto di Anscombe? Che cosa avresti visto subito disegnando i quattro grafici a dispersione?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Si osserva che i computer con l'antivirus più costoso subiscono più infezioni. Proponi almeno due spiegazioni diverse da "l'antivirus costoso fa male".</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> Spiega il paradosso di Simpson con l'esempio dei calcoli renali. Come si capisce se una tabella va letta aggregata o per gruppi?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>8.</b> Un test antidoping ha sensibilità del 95% e specificità del 98%; il 2% degli atleti fa uso di sostanze proibite. Su 10 000 atleti, quanti risultati positivi ci sono e quanti sono veri? Qual è la probabilità che un atleta positivo sia davvero dopato?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Uno studio riporta un intervallo di confidenza al 95% di [2,1; 3,4] secondi per il tempo medio di caricamento. Quali delle frasi seguenti sono corrette? (a) Il 95% delle pagine si carica tra 2,1 e 3,4 secondi. (b) Il procedimento usato produce intervalli che contengono la vera media nel 95% dei casi. (c) C'è il 95% di probabilità che la media dei dati raccolti sia nell'intervallo.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Un gruppo prova venti modifiche diverse a una pagina con test A/B e annuncia l'unica con p = 0,03. Perché il risultato non è convincente? Come si dovrebbe procedere?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Perché un grafico a barre deve avere l'asse che parte da zero, mentre un grafico a linee dell'andamento della temperatura può non farlo?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Perché, per rilevare anomalie in una serie con un forte ciclo giornaliero, un'unica media e un'unica deviazione standard funzionano male? Perché conviene il punteggio z robusto?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Una scuola vuole pubblicare un file con i voti degli esami, sostituendo i nomi con numeri progressivi, insieme a classe, sesso e data di nascita. È anonimo? Che cosa proporresti?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> Spiega l'idea della privacy differenziale. Perché un rumore aggiunto alle statistiche protegge le persone, e quale prezzo si paga?</p>

## !Laboratorio di programmazione

### Esplorare i tempi di risposta

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆</span> Con pandas, analizza i tempi di risposta di tre servizi (accesso, ricerca, report): gestisci le misure mancanti, calcola media, mediana e percentili per servizio, conta i valori anomali con la regola di Tukey, ripeti l'aggregazione in SQL su un database SQLite e cerca le ore più lente.</p>

I dati sono simulati con distribuzioni lognormali e un seme fisso, così che i risultati siano ripetibili; tra le misure ci sono quindici valori mancanti e un timeout di sessanta secondi, come nei log reali.

```python
"""Esplorazione dei tempi di risposta di tre servizi con pandas e SQL."""
import sqlite3

import numpy as np
import pandas as pd

rng = np.random.default_rng(2026)                 # seme fisso: risultati ripetibili
n = 3000
servizi = {"login": (np.log(80), 0.35),           # parametri lognormali
           "ricerca": (np.log(140), 0.55),
           "report": (np.log(400), 0.80)}
pezzi = []
for nome, (mu, sigma) in servizi.items():
    ms = rng.lognormal(mu, sigma, n)
    pezzi.append(pd.DataFrame({"servizio": nome, "ms": ms.round(1),
                               "ora": rng.integers(0, 24, n)}))
dati = pd.concat(pezzi, ignore_index=True)
dati.loc[rng.choice(len(dati), 15, replace=False), "ms"] = np.nan   # misure perse
dati.loc[5, "ms"] = 60_000.0                      # un timeout di 60 secondi

print(f"{len(dati)} misure, {dati['ms'].isna().sum()} mancanti")
dati = dati.dropna(subset=["ms"])

# 1. riepilogo per servizio: media, mediana, percentili
riepilogo = dati.groupby("servizio")["ms"].agg(
    misure="size", media="mean", mediana="median",
    p95=lambda s: s.quantile(0.95), p99=lambda s: s.quantile(0.99),
    massimo="max").round(1)
print(riepilogo.to_string())

# 2. valori anomali secondo la regola di Tukey (oltre 1,5 IQR da Q1 e Q3)
def anomali(s: pd.Series) -> int:
    q1, q3 = s.quantile([0.25, 0.75])
    return int(((s < q1 - 1.5 * (q3 - q1)) | (s > q3 + 1.5 * (q3 - q1))).sum())

print("anomali (Tukey):", dati.groupby("servizio")["ms"].apply(anomali).to_dict())

# 3. la stessa aggregazione in SQL, su un database SQLite in memoria
con = sqlite3.connect(":memory:")
dati.to_sql("misure", con, index=False)
sql = pd.read_sql("""
    SELECT servizio, COUNT(*) AS misure, ROUND(AVG(ms), 1) AS media,
           SUM(ms > 1000) AS oltre_1s
    FROM misure GROUP BY servizio ORDER BY media
""", con)
print(sql.to_string(index=False))

# 4. le ore con la mediana più alta per il servizio più lento
lente = (dati[dati.servizio == "report"].groupby("ora")["ms"].median()
         .sort_values(ascending=False).head(3).round(1))
print("report, ore più lente:", lente.to_dict())
```

```text
9000 misure, 15 mancanti
          misure  media  mediana     p95     p99  massimo
servizio                                                 
login       2997  104.3     79.4   140.0   182.0  60000.0
report      2991  548.3    397.7  1401.6  2722.0   7521.1
ricerca     2997  165.4    142.4   357.1   505.8    917.2
anomali (Tukey): {'login': 64, 'report': 165, 'ricerca': 114}
servizio  misure  media  oltre_1s
   login    2997  104.3         1
 ricerca    2997  165.4         0
  report    2991  548.3       372
report, ore più lente: {18: 489.7, 20: 488.6, 22: 462.9}
```

Il riepilogo conferma la teoria del capitolo. Per l'accesso la media (104 ms) supera di un terzo la mediana (79 ms) per colpa di un solo timeout da sessanta secondi, che da solo sposta la media di venti millisecondi: la mediana e i percentili non se ne accorgono. Per il report il p99 è quasi sette volte la mediana: un utente su cento attende quasi tre secondi, un fatto che la media nasconde. La regola di Tukey segnala centinaia di "anomalie", ma sono la coda normale di una distribuzione asimmetrica, non errori: con dati lognormali conviene applicarla ai logaritmi. L'ultima riga contiene una trappola voluta: le ore sono state assegnate a caso, quindi le "ore più lente" sono puro rumore: con ventiquattro gruppi, qualcuno risulta sempre in testa.

<figure>
<img src="fig/c23_box.svg" alt="">
<figcaption>Figura – I box plot dei tempi di risposta dei tre servizi, su scala logaritmica: la scatola va dal primo al terzo quartile, la linea interna è la mediana, i baffi arrivano a 1,5 IQR e i punti oltre sono i valori che la regola di Tukey considera anomali.</figcaption>
</figure>

### L'errore della frequenza di base

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Simula un rilevatore di intrusioni con sensibilità del 99% e tasso di falsi positivi dell'1% su un milione di eventi, per prevalenze degli attacchi dal 10% allo 0,01%; confronta la precisione osservata con quella prevista dal teorema di Bayes e calcola il tasso di falsi positivi necessario per avere almeno metà allarmi veri.</p>

```python
"""Quanti allarmi sono veri? Simulazione dell'errore della frequenza di base."""
import numpy as np

rng = np.random.default_rng(7)
N = 1_000_000                       # eventi analizzati in un giorno
sensibilita = 0.99                  # attacchi riconosciuti
falsi_positivi = 0.01               # eventi normali segnalati per errore

print(f"{'prevalenza':>12} {'attacchi':>9} {'allarmi':>8} {'veri':>6} "
      f"{'precisione':>11} {'teorica':>8}")
for prevalenza in (0.1, 0.01, 0.001, 0.0001):
    attacco = rng.random(N) < prevalenza
    allarme = np.where(attacco, rng.random(N) < sensibilita,
                       rng.random(N) < falsi_positivi)
    veri = (attacco & allarme).sum()
    precisione = veri / allarme.sum()
    teorica = (sensibilita * prevalenza
               / (sensibilita * prevalenza + falsi_positivi * (1 - prevalenza)))
    print(f"{prevalenza:>12.2%} {attacco.sum():>9} {allarme.sum():>8} {veri:>6} "
          f"{precisione:>11.1%} {teorica:>8.1%}")

# quanto bisogna ridurre i falsi positivi per avere metà allarmi veri
# con un attacco ogni mille eventi?
p = 0.001
fp_necessari = sensibilita * p * (1 - 0.5) / (0.5 * (1 - p))
print(f"\nper una precisione del 50% con prevalenza 0,1% servono "
      f"falsi positivi ≤ {fp_necessari:.3%}")
```

```text
  prevalenza  attacchi  allarmi   veri  precisione  teorica
      10.00%     99869   107874  98899       91.7%    91.7%
       1.00%     10030    19769   9916       50.2%    50.0%
       0.10%      1022    11041   1010        9.1%     9.0%
       0.01%        95    10212     95        0.9%     1.0%

per una precisione del 50% con prevalenza 0,1% servono falsi positivi ≤ 0.099%
```

La simulazione coincide con la formula, a meno del rumore casuale, e mostra il fenomeno con i numeri: lo stesso rilevatore che è affidabile quando gli attacchi sono frequenti diventa quasi inutile quando sono rari, cioè proprio nei casi reali. Con un attacco ogni diecimila eventi, novantanove allarmi su cento sono falsi. Per arrivare a metà allarmi veri con prevalenza dello 0,1%, il tasso di falsi positivi deve scendere sotto lo 0,1%, dieci volte meno di quello iniziale.

### Un esperimento A/B

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Due versioni di una pagina di accesso vengono assegnate a caso a 400 utenti ciascuna. Stabilisci se la nuova versione è più veloce con un test t sui logaritmi e con un intervallo di confidenza bootstrap della differenza delle mediane; poi ripeti il test mille volte su due versioni identiche e conta i falsi positivi.</p>

```python
"""Esperimento A/B: la nuova pagina di accesso è davvero più veloce?"""
import numpy as np
from scipy import stats

rng = np.random.default_rng(42)
# tempi di caricamento in ms; gli utenti sono assegnati a caso alle due versioni
a = rng.lognormal(np.log(820), 0.45, 400)          # versione attuale
b = rng.lognormal(np.log(760), 0.45, 400)          # nuova versione

print(f"A: mediana {np.median(a):.0f} ms, media {a.mean():.0f} ms (n={len(a)})")
print(f"B: mediana {np.median(b):.0f} ms, media {b.mean():.0f} ms (n={len(b)})")

# 1. test t di Welch sui logaritmi (i tempi sono asimmetrici, i log quasi normali)
t, p = stats.ttest_ind(np.log(a), np.log(b), equal_var=False)
rapporto = np.exp(np.log(b).mean() - np.log(a).mean())
print(f"test t di Welch sui log: t = {t:.2f}, p = {p:.4f}; "
      f"B impiega il {rapporto:.1%} del tempo di A")

# 2. bootstrap: intervallo di confidenza al 95% della differenza delle mediane
diff = [np.median(rng.choice(b, len(b))) - np.median(rng.choice(a, len(a)))
        for _ in range(10_000)]
basso, alto = np.percentile(diff, [2.5, 97.5])
print(f"differenza delle mediane B - A: {np.median(b) - np.median(a):.0f} ms, "
      f"IC 95% [{basso:.0f}, {alto:.0f}] ms")

# 3. la stessa analisi su due versioni IDENTICHE, ripetuta 1000 volte:
#    quante volte il test dice "differenza significativa" per puro caso?
falsi = sum(stats.ttest_ind(np.log(rng.lognormal(6.7, 0.45, 400)),
                            np.log(rng.lognormal(6.7, 0.45, 400))).pvalue < 0.05
            for _ in range(1000))
print(f"versioni identiche: {falsi} risultati 'significativi' su 1000 "
      "(attesi circa 50)")
```

```text
A: mediana 826 ms, media 898 ms (n=400)
B: mediana 747 ms, media 823 ms (n=400)
test t di Welch sui log: t = 3.10, p = 0.0020; B impiega il 90.7% del tempo di A
differenza delle mediane B - A: -79 ms, IC 95% [-142, -4] ms
versioni identiche: 46 risultati 'significativi' su 1000 (attesi circa 50)
```

I tempi di caricamento sono asimmetrici, quindi il test si applica ai logaritmi, che sono quasi normali, e il risultato si legge come un rapporto: la nuova versione impiega circa il 91% del tempo della vecchia. Il valore p di 0,002 dice che una differenza così grande sarebbe molto improbabile se le versioni fossero equivalenti; l'intervallo bootstrap, che non richiede ipotesi sulla distribuzione, dice di quanto: tra 4 e 142 millisecondi in meno sulla mediana, una stima ancora molto incerta. L'ultima riga è la lezione più importante: su mille confronti tra versioni identiche, 46 risultano "significativi" al livello del 5%, come previsto. Chi prova molte varianti e pubblica solo quelle con p < 0,05 trova sempre qualcosa.

### Rilevare anomalie negli accessi

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆◆</span> Su otto settimane di accessi all'ora a un servizio, con il ciclo giornaliero e settimanale di un'organizzazione, costruisci una linea di base per ogni giorno della settimana e ogni ora con mediana e MAD delle prime sette settimane, calcola il punteggio z robusto dell'ottava settimana e segnala le ore con z > 5. Confronta con il metodo ingenuo della media e della deviazione standard globali.</p>

Nell'ultima settimana sono stati inseriti tre eventi: 180 accessi in più alle 3 di una domenica, 70 in più alle 21 di un venerdì e 160 in più alle 10 di un mercoledì, in pieno orario di lavoro.

```python
"""Accessi all'ora per otto settimane: linea di base per giorno e ora, z robusto."""
import numpy as np
import pandas as pd

rng = np.random.default_rng(11)
ore = pd.date_range("2026-01-05", periods=8 * 7 * 24, freq="h")   # da un lunedì
# profilo: molti accessi nelle ore di lavoro dei giorni feriali, pochi altrimenti
lavoro = (ore.dayofweek < 5) & (ore.hour >= 8) & (ore.hour < 18)
attesi = np.where(lavoro, 400, np.where(ore.dayofweek < 5, 40, 15))
serie = pd.Series(rng.poisson(attesi), index=ore, name="accessi")

# tre eventi anomali nell'ottava settimana
serie["2026-03-01 03:00"] += 180        # domenica notte
serie["2026-02-25 10:00"] += 160        # mercoledì mattina, nel traffico di lavoro
serie["2026-02-27 21:00"] += 70         # venerdì sera

storico, ultima = serie.iloc[:-24 * 7], serie.iloc[-24 * 7:]


def per_fascia(s: pd.Series):           # raggruppa per giorno della settimana e ora
    return s.groupby([s.index.dayofweek, s.index.hour])


base = per_fascia(storico).median()
mad = per_fascia(storico).apply(lambda s: (s - s.median()).abs().median())
fasce = list(zip(ultima.index.dayofweek, ultima.index.hour))
atteso = base.reindex(fasce).to_numpy()
# 1,4826·MAD stima la deviazione standard; per conteggi piccoli e campioni brevi
# si usa almeno la radice dell'atteso (la variabilità di un processo di Poisson)
scala = np.maximum(1.4826 * mad.reindex(fasce).to_numpy(), np.sqrt(atteso))
z = (ultima.to_numpy() - atteso) / scala

allarmi = pd.DataFrame({"accessi": ultima, "atteso": atteso, "z": z.round(1)})
print(allarmi[allarmi.z > 5].to_string())
mer = allarmi.loc["2026-02-25 10:00"]       # l'evento diurno, nascosto nel rumore
print(f"\nmercoledì 10:00: {mer.accessi:.0f} contro {mer.atteso:.0f}, z = {mer.z}")

z_globale = (ultima - storico.mean()) / storico.std()
print(f"\nmedia e dev. std globali ({storico.mean():.0f} ± {storico.std():.0f}): "
      f"{(z_globale > 3).sum()} ore oltre 3σ")
allarmi.to_csv("ultima_settimana.csv")
```

```text
                     accessi  atteso     z
2026-02-27 21:00:00      113    40.0  11.5
2026-03-01 03:00:00      194    14.0  30.4

mercoledì 10:00: 517 contro 397, z = 3.5

media e dev. std globali (139 ± 169): 0 ore oltre 3σ
```

Il metodo ingenuo non trova nulla: la media globale (139) e la deviazione standard enorme (169), gonfiata dal ciclo tra giorno e notte, rendono "normale" qualsiasi valore sotto i 650 accessi all'ora. La linea di base per fascia oraria, invece, segnala con chiarezza i due eventi notturni: 194 accessi dove se ne attendono 14, e 113 dove se ne attendono 40. Il terzo evento resta nascosto: 160 accessi in più su circa 400, nell'ora più trafficata, danno z = 3,5, dentro la variabilità normale del giorno lavorativo. Abbassare la soglia a 3 lo farebbe emergere, ma su migliaia di serie produrrebbe ogni giorno decine di falsi allarmi: è di nuovo l'errore della frequenza di base, e per questo i rilevatori reali combinano più segnali (chi accede, da dove, a quali risorse).

<figure>
<img src="fig/c23_anomalie.svg" alt="">
<figcaption>Figura – L'ottava settimana di accessi all'ora confrontata con la linea di base per giorno e ora: i due eventi notturni hanno punteggi z altissimi, mentre l'aumento del mercoledì mattina si confonde con la normale variabilità del traffico di lavoro.</figcaption>
</figure>

## !Progetto del capitolo

!!! progetto "Un'analisi dei log del laboratorio di informatica"
    **Obiettivo.** Analizzare i log reali (o, in mancanza, generati con uno script) di un servizio della scuola, per esempio un server web di prova o il proxy del laboratorio, e produrre un rapporto riproducibile che risponda a domande precise.

    **Requisiti minimi.** Formulazione scritta di tre domande prima di guardare i dati (per esempio: quali sono le ore di punta? quanto è lento il servizio nel caso peggiore? ci sono accessi anomali?); importazione dei log con pandas, con la gestione esplicita di righe malformate e valori mancanti; statistiche descrittive con mediana e percentili; almeno quattro grafici corretti, con assi e unità; una linea di base per fascia oraria con il conteggio degli allarmi a soglie diverse; un notebook che si esegue dall'inizio alla fine senza errori.

    **Estensioni.** Un test A/B o un confronto tra due periodi, con intervallo di confidenza; l'uso di DuckDB su file Parquet; un piccolo cruscotto web con i grafici aggiornati; un confronto tra il metodo con mediana e MAD e un metodo di apprendimento automatico (capitolo 24).

    **Collegamento con la sicurezza e la privacy.** Prima di iniziare, una valutazione scritta dei dati personali contenuti nei log (indirizzi IP, nomi utente, URL visitati) e delle misure adottate: pseudonimizzazione con una chiave segreta, aggregazione, cancellazione dei dati grezzi alla fine del progetto. I dati delle persone non escono dal computer del laboratorio.

    **Valutazione suggerita.** Domande e metodo (20%), correttezza delle analisi (30%), grafici e comunicazione (25%), riproducibilità (10%), privacy (15%).

## !Soluzioni degli esercizi di teoria

1. Numero di porte aperte: quantitativa discreta. Tempo di risposta: quantitativa continua. Sistema operativo: qualitativa nominale. Gravità: qualitativa ordinale. Codice di stato HTTP: qualitativa nominale, anche se scritto con numeri (fare la media dei codici non ha senso).
2. Media: (9 × 30 000 + 330 000) / 10 = 60 000 euro; mediana: 30 000 euro. La mediana descrive meglio lo stipendio tipico: nove persone su dieci guadagnano la metà della media.
3. I tempi di risposta hanno code lunghe, e la media può essere buona mentre una parte degli utenti attende molto; inoltre un singolo valore estremo sposta la media. Il percentile garantisce un'esperienza a una quota precisa degli utenti.
4. Ordinati: 12, 14, 15, 15, 16, 18, 95. Mediana 15. Q1 = 14,5 e Q3 = 17 (con l'interpolazione lineare usata da NumPy), IQR = 2,5; limiti di Tukey 10,75 e 20,75, quindi solo 95 è anomalo. Scarti dalla mediana: 3, 1, 0, 0, 1, 3, 80; la loro mediana, la MAD, vale 1.
5. Che statistiche riassuntive identiche (medie, varianze, correlazione, retta di regressione) possono descrivere dati completamente diversi. I grafici mostrano subito una relazione lineare con rumore, una curva, una retta perfetta con un valore anomalo, e una colonna verticale con un unico punto lontano che crea da solo la correlazione.
6. Una variabile confondente: le aziende più grandi o più esposte comprano l'antivirus più costoso e sono anche più attaccate. Causalità inversa: chi ha subito infezioni compra poi un prodotto migliore.
7. Il trattamento A ha percentuali di successo migliori sia per i calcoli piccoli sia per quelli grandi, ma peggiori nel totale, perché è stato usato soprattutto sui calcoli grandi, più difficili. La tabella va letta per gruppi quando la variabile di gruppo influenza sia la scelta del trattamento sia l'esito (è una confondente); la decisione dipende dalla conoscenza del meccanismo, non solo dai numeri.
8. Dopati: 200, di cui positivi 190. Non dopati: 9800, di cui falsi positivi il 2%, cioè 196. Positivi totali: 386, di cui veri 190. La probabilità che un positivo sia dopato è 190 / 386 ≈ 49%: poco più di una moneta lanciata, nonostante un test che sembra molto accurato.
9. Solo la (b) è corretta. La (a) confonde l'intervallo della media con l'intervallo dei singoli valori; la (c) è sbagliata perché la media dei dati raccolti è sempre al centro dell'intervallo, e l'incertezza riguarda la media vera della popolazione.
10. Con venti prove al livello del 5%, ci si aspetta in media un risultato significativo per puro caso anche se nessuna modifica funziona. Bisogna dichiarare in anticipo l'ipotesi e il numero di confronti, correggere la soglia e ripetere l'esperimento sulla variante promettente con nuovi dati.
11. Nelle barre la lunghezza rappresenta il valore, e un asse troncato fa sembrare una differenza del 2% un raddoppio. Nelle linee conta la variazione, e la posizione dello zero è arbitraria per grandezze come la temperatura in gradi Celsius; l'asse va comunque dichiarato chiaramente.
12. La media e la deviazione standard globali mescolano giorno e notte: la deviazione standard enorme nasconde qualsiasi anomalia, e un valore notturno molto anomalo resta sotto la media globale. La linea di base per fascia confronta ogni ora con le ore simili.
13. No: è solo pseudonimizzato. Classe, sesso e data di nascita identificano quasi sempre una sola persona in una scuola, e chiunque conosca un compagno ne scopre i voti. Si possono pubblicare solo statistiche aggregate su gruppi abbastanza grandi, eliminando gli attributi identificativi o generalizzandoli (anno di nascita, nessun sesso) fino al k-anonimato, e non pubblicando i gruppi con pochi studenti.
14. Si aggiunge ai risultati un rumore casuale calibrato, in modo che la presenza o l'assenza di qualsiasi singola persona cambi la probabilità di ogni possibile risultato solo di un fattore piccolo, fissato dal parametro ε: dal risultato non si può dedurre se una persona è nei dati. Il prezzo è l'accuratezza, soprattutto per i gruppi piccoli, e un "budget" di privacy che si consuma con ogni interrogazione.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 24 ore: ciclo dei dati e tipi di variabili (2 ore), statistica descrittiva e distribuzioni (5 ore), correlazione e causalità (3 ore), probabilità e Bayes (3 ore), inferenza e test (4 ore), strumenti e grafici (4 ore), anomalie e privacy (3 ore), più il laboratorio.
    - **Dati degli studenti**: una raccolta anonima in classe (tempo per arrivare a scuola, ore di sonno, numero di app installate) fornisce dati veri per medie, mediane e grafici; il questionario va costruito senza dati identificativi.
    - **Prima il grafico**: abituare gli studenti a disegnare i dati prima di calcolare qualsiasi indice; il quartetto di Anscombe e il *Datasaurus Dozen* sono un ottimo avvio.
    - **Bayes con le frequenze**: l'albero delle frequenze naturali (su 1000 o 10 000 persone) funziona molto meglio della formula; si collega bene all'educazione civica con i test medici e i controlli di sicurezza negli aeroporti.
    - **Errori comuni**: usare la media per dati asimmetrici; confondere correlazione e causalità; leggere il valore p come probabilità che l'ipotesi sia vera; grafici senza unità; notebook eseguiti fuori ordine.
    - **Verifica**: esercizi 1–8 per lo scritto; 9–14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- D. Spiegelhalter, *L'arte della statistica*, Einaudi: un'introduzione chiara e piena di esempi reali.
- W. McKinney, *Python for Data Analysis*, O'Reilly, scritto dall'autore di pandas, disponibile gratuitamente online nella terza edizione.
- D. Huff, *Mentire con le statistiche*, Monti & Ambrosini, il classico del 1954 sugli inganni dei numeri e dei grafici.

