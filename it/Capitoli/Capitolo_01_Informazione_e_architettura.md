<p class="lead">Ogni cosa che un computer elabora, un documento, una fotografia, una canzone o una password, alla fine è una sequenza di bit. In questo capitolo vediamo come l'informazione viene rappresentata, come i circuiti logici la trasformano e come è organizzata la macchina che esegue i programmi. Sono le basi su cui poggiano tutti gli argomenti successivi, dalle reti alla sicurezza.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - convertire numeri tra basi 2, 10 e 16 e rappresentare interi con segno in complemento a due;
    - spiegare come funzionano i numeri in virgola mobile e perché producono errori di arrotondamento;
    - descrivere la codifica del testo (ASCII, Unicode, UTF-8), delle immagini e dell'audio;
    - costruire semplici circuiti con le porte logiche e leggerne le tabelle di verità;
    - descrivere l'architettura di von Neumann, il ciclo di esecuzione e la gerarchia di memoria;
    - stimare le prestazioni di un processore e riconoscere i problemi di sicurezza legati all'hardware.

## Breve storia del calcolo automatico

L'idea di affidare il calcolo a una macchina è molto più antica dell'elettronica. Nel 1642 Blaise Pascal costruì la **Pascalina**, una calcolatrice meccanica a ingranaggi capace di eseguire somme e sottrazioni. Due secoli dopo Charles Babbage progettò la **macchina analitica**, che già prevedeva una memoria, un'unità di calcolo e programmi su schede perforate; Ada Lovelace scrisse per essa quello che oggi è considerato il primo algoritmo destinato a una macchina e intuì che avrebbe potuto manipolare non solo numeri, ma qualsiasi simbolo.

Nel 1936 Alan Turing definì un modello matematico di calcolatore, la **macchina di Turing**, che chiarì che cosa sia calcolabile in linea di principio. Durante la Seconda guerra mondiale il calcolo divenne una questione militare: a Bletchley Park Turing e i suoi colleghi costruirono macchine per decifrare i messaggi tedeschi cifrati con Enigma, e negli Stati Uniti l'**ENIAC** (1945) calcolava tavole balistiche. Nello stesso anno John von Neumann descrisse l'architettura a programma memorizzato che usiamo ancora oggi.

Da allora il progresso è stato guidato dall'elettronica: il **transistor** (1947) sostituì le valvole, i **circuiti integrati** (anni Sessanta) misero molti transistor su un solo chip, e il **microprocessore** Intel 4004 (1971) integrò un'intera CPU. La **legge di Moore**, l'osservazione che il numero di transistor per chip raddoppia circa ogni due anni, ha descritto bene questa crescita per mezzo secolo.


<figure>
<img src="fig/c01_storia.svg" alt="">
<figcaption>Figura – Alcune tappe della storia del calcolo automatico.</figcaption>
</figure>

!!! storia "Informatica e difesa"
    Fin dalle origini l'informatica è intrecciata con la difesa e la sicurezza: la crittoanalisi di Enigma, i calcoli balistici dell'ENIAC, la rete ARPANET finanziata dal Dipartimento della Difesa statunitense, da cui è nata Internet. Ancora oggi aerospazio e difesa sono tra i settori che spingono di più su affidabilità, sicurezza e sistemi in tempo reale.

## Che cos'è l'informazione

### Dati, informazione e bit

Nel linguaggio comune "dato" e "informazione" si usano come sinonimi, ma conviene distinguerli. Un **dato** è un valore grezzo: il numero 38,5. L'**informazione** è il dato interpretato in un contesto: "la temperatura del paziente è 38,5 °C". Il computer manipola dati; il significato lo diamo noi attraverso i programmi che li interpretano.

L'unità minima di informazione è il **bit** (*binary digit*), che può valere 0 oppure 1. La scelta del binario non è casuale: un circuito elettronico distingue in modo affidabile due soli stati, ad esempio "tensione bassa" e "tensione alta", anche in presenza di disturbi. Distinguere dieci livelli di tensione diversi, uno per ogni cifra decimale, sarebbe molto più fragile.

Con *n* bit si possono rappresentare 2<sup><i>n</i></sup> combinazioni diverse. Questa semplice formula ricorre ovunque in informatica:

| Bit | Combinazioni | Esempio d'uso |
|---|---|---|
| 1 | 2 | vero/falso, acceso/spento |
| 4 | 16 | una cifra esadecimale |
| 8 | 256 | un byte, un carattere ASCII esteso |
| 16 | 65.536 | le porte TCP e UDP |
| 32 | circa 4,3 miliardi | gli indirizzi IPv4 |
| 128 | circa 3,4 × 10<sup>38</sup> | gli indirizzi IPv6, le chiavi AES-128 |

### Multipli del byte

Un **byte** è un gruppo di 8 bit ed è la più piccola unità indirizzabile nella memoria dei computer moderni. Per le quantità grandi esistono due sistemi di prefissi, spesso confusi:

- i prefissi del Sistema Internazionale, in base 10: 1 kB = 1000 byte, 1 MB = 10<sup>6</sup> byte, 1 GB = 10<sup>9</sup> byte;
- i prefissi binari IEC, in base 2: 1 KiB = 1024 byte, 1 MiB = 2<sup>20</sup> byte, 1 GiB = 2<sup>30</sup> byte.

I produttori di dischi usano i prefissi decimali, mentre molti sistemi operativi mostrano valori binari. Per questo un disco "da 1 TB" (10<sup>12</sup> byte) appare in Windows come circa 931 "GB", che in realtà sono GiB.

!!! attenzione "Bit e byte nelle velocità di rete"
    Le velocità di rete si misurano in **bit** al secondo (Mbit/s), mentre le dimensioni dei file in **byte**. Una connessione da 100 Mbit/s trasferisce al massimo 12,5 MB al secondo, prima ancora di considerare l'overhead dei protocolli.

## Sistemi di numerazione

### Notazione posizionale

Nel sistema decimale il valore di una cifra dipende dalla sua posizione: in 365 il 3 vale 3 × 10², il 6 vale 6 × 10¹ e il 5 vale 5 × 10<sup>0</sup>. Lo stesso principio vale per qualsiasi base *b*: un numero con cifre d<sub><i>n</i></sub> … d<sub>1</sub> d<sub>0</sub> vale

<p class="formula">valore = d<sub><i>n</i></sub> × b<sup><i>n</i></sup> + … + d<sub>1</sub> × b¹ + d<sub>0</sub> × b<sup>0</sup></p>

In informatica si usano soprattutto tre basi:

- **base 2** (binario), con le cifre 0 e 1;
- **base 10** (decimale), quella di uso quotidiano;
- **base 16** (esadecimale), con le cifre 0–9 e le lettere A–F, che valgono da 10 a 15.

Per indicare la base si usano prefissi o pedici: 0b1010 o 1010<sub>2</sub> per il binario, 0x1F o 1F<sub>16</sub> per l'esadecimale.

### Da binario a decimale

Si sommano le potenze di 2 corrispondenti ai bit a 1.

!!! esempio "Esempio"
    1101 0110<sub>2</sub> = 128 + 64 + 16 + 4 + 2 = **214**.

    Conviene memorizzare le potenze di 2 fino a 2<sup>10</sup>: 1, 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024.


<figure>
<img src="fig/c01_pesi.svg" alt="">
<figcaption>Figura – Il valore di ogni bit dipende dalla sua posizione: si sommano i pesi dei bit a 1.</figcaption>
</figure>

### Da decimale a binario

Il metodo più usato è quello delle **divisioni successive**: si divide il numero per 2, si annota il resto e si ripete sul quoziente fino ad arrivare a zero. I resti, letti dal basso verso l'alto, formano il numero binario.

| Divisione | Quoziente | Resto |
|---|---|---|
| 202 ÷ 2 | 101 | 0 |
| 101 ÷ 2 | 50 | 1 |
| 50 ÷ 2 | 25 | 0 |
| 25 ÷ 2 | 12 | 1 |
| 12 ÷ 2 | 6 | 0 |
| 6 ÷ 2 | 3 | 0 |
| 3 ÷ 2 | 1 | 1 |
| 1 ÷ 2 | 0 | 1 |

Leggendo i resti dal basso: 202<sub>10</sub> = 1100 1010<sub>2</sub>.

Un metodo alternativo, più rapido a mente, è **sottrarre la potenza di 2 più grande** che ci sta: 202 − 128 = 74, 74 − 64 = 10, 10 − 8 = 2, 2 − 2 = 0. I bit a 1 sono quelli delle potenze usate (128, 64, 8, 2).

### L'esadecimale come scorciatoia

Ogni cifra esadecimale corrisponde esattamente a 4 bit (un *nibble*). Per convertire tra binario ed esadecimale basta quindi raggruppare i bit a quattro a quattro, partendo da destra:

| Bin | Hex | Bin | Hex | Bin | Hex | Bin | Hex |
|---|---|---|---|---|---|---|---|
| 0000 | 0 | 0100 | 4 | 1000 | 8 | 1100 | C |
| 0001 | 1 | 0101 | 5 | 1001 | 9 | 1101 | D |
| 0010 | 2 | 0110 | 6 | 1010 | A | 1110 | E |
| 0011 | 3 | 0111 | 7 | 1011 | B | 1111 | F |

1100 1010<sub>2</sub> diventa così C A, cioè 0xCA. L'esadecimale è ovunque: negli indirizzi di memoria, nei MAC address (00:1A:2B:3C:4D:5E), negli indirizzi IPv6, nei colori web (#B0743B), negli hash e nei dump di memoria.

!!! aula "In aula"
    Un esercizio efficace è far convertire agli studenti il proprio giorno e mese di nascita in binario ed esadecimale, poi farli verificare a coppie. Per il binario funziona bene anche il "gioco delle carte": cinque carte con 1, 2, 4, 8 e 16 punti, girate a faccia in su o in giù, rappresentano qualsiasi numero da 0 a 31.

### L'ottale

La base 8 raggruppa i bit a tre a tre. Oggi la si incontra quasi solo nei permessi dei file Unix: in `chmod 754` ogni cifra codifica tre bit di permesso (lettura, scrittura, esecuzione), quindi 7 = 111 = rwx, 5 = 101 = r-x, 4 = 100 = r--.

## Rappresentare i numeri interi

### Interi senza segno

Con *n* bit senza segno si rappresentano i valori da 0 a 2<sup><i>n</i></sup> − 1: con 8 bit da 0 a 255, con 16 bit da 0 a 65.535. Se un calcolo supera il massimo, il risultato "ricomincia da zero": 255 + 1 su 8 bit fa 0. Questo fenomeno si chiama **overflow** (o *wrap-around*) ed è all'origine di bug e vulnerabilità reali.

### Modulo e segno

L'idea più intuitiva per i numeri negativi è usare il primo bit come segno (0 positivo, 1 negativo) e gli altri per il valore assoluto. È però scomoda: esistono due zeri (+0 e −0) e i circuiti per sommare numeri di segno diverso diventano complicati. Per questo non si usa per gli interi.

### Complemento a due

Il **complemento a due** è la rappresentazione standard degli interi con segno. Su *n* bit il bit più significativo vale −2<sup><i>n</i>−1</sup> invece di +2<sup><i>n</i>−1</sup>. Con 8 bit l'intervallo va da −128 a +127.

Per ottenere la rappresentazione di −x:

1. si scrive x in binario;
2. si invertono tutti i bit (complemento a uno);
3. si somma 1.

!!! esempio "Esempio: −5 su 8 bit"
    5 = 0000 0101 → inversione: 1111 1010 → +1: **1111 1011** (0xFB).

    Verifica: −128 + 64 + 32 + 16 + 8 + 2 + 1 = −5.


<figure>
<img src="fig/c01_ruota.svg" alt="">
<figcaption>Figura – La "ruota" del complemento a due su 4 bit: andando oltre +7 si ricomincia da −8.</figcaption>
</figure>

Il grande vantaggio è che la stessa circuiteria somma numeri con e senza segno: 5 + (−5) = 0000 0101 + 1111 1011 = 1 0000 0000, e il riporto oltre l'ottavo bit si scarta, lasciando 0. La sottrazione a − b diventa a + (−b), quindi basta un sommatore.

### Overflow con segno

Sommando due numeri dello stesso segno si può ottenere un risultato di segno opposto: 100 + 100 su 8 bit con segno dà 200, che non è rappresentabile, e il risultato letto in complemento a due è −56. Il processore segnala questi casi con il flag di **overflow** (OF), distinto dal flag di **carry** (CF) che riguarda l'aritmetica senza segno.

!!! sicurezza "Collegamento con la sicurezza"
    Gli overflow di interi sono una classe di vulnerabilità reale. Un caso tipico: un programma calcola la dimensione di un buffer come `numero_elementi × dimensione_elemento`. Se l'attaccante controlla il numero di elementi, la moltiplicazione può andare in overflow e produrre un valore piccolo: il programma alloca un buffer minuscolo e poi ci scrive dentro molti più dati, corrompendo la memoria. Lo riprenderemo nel capitolo sul C.

### Estensione del segno

Quando un valore con segno passa da 8 a 16 bit, i bit aggiunti a sinistra devono replicare il bit di segno: −5 = 1111 1011 diventa 1111 1111 1111 1011. Estendere con zeri trasformerebbe −5 in 251. Confondere tipi con e senza segno durante queste conversioni è un'altra fonte classica di bug.

## Numeri reali: la virgola mobile

### Virgola fissa e virgola mobile

I numeri con parte frazionaria si possono rappresentare in **virgola fissa**, decidendo una volta per tutte quanti bit dedicare a parte intera e frazionaria, oppure in **virgola mobile**, in cui la posizione della virgola varia grazie a un esponente, come nella notazione scientifica (6,022 × 10<sup>23</sup>).

La virgola fissa è semplice e veloce ed è ancora molto usata nei microcontrollori senza unità per la virgola mobile e nell'elaborazione audio. La virgola mobile copre invece intervalli enormi di valori, a costo di una precisione relativa.

### Lo standard IEEE 754

Lo standard IEEE 754 definisce il formato dei numeri in virgola mobile usato da quasi tutti i processori. Un numero è composto da tre campi:

- **segno** S (1 bit);
- **esponente** E, memorizzato con un *bias* (127 nella precisione singola), così da rappresentare anche esponenti negativi senza complemento a due;
- **mantissa** M (o frazione), le cifre dopo la virgola di un numero normalizzato nella forma 1,M.

Il valore è: (−1)<sup><i>s</i></sup> × 1,M × 2^(E − bias).

<figure>
<img src="fig/c01_ieee754.svg" alt="Formato IEEE 754">
<figcaption>Figura – Il formato IEEE 754 in precisione singola (32 bit) e doppia (64 bit).</figcaption>
</figure>

| Formato | Bit totali | Segno | Esponente | Mantissa | Cifre decimali significative |
|---|---|---|---|---|---|
| Singola (float) | 32 | 1 | 8 | 23 | circa 7 |
| Doppia (double) | 64 | 1 | 11 | 52 | circa 15–16 |

!!! esempio "Esempio: −6,25 in precisione singola"
    6,25 in binario è 110,01 (4 + 2 + 0,25). Normalizzato: 1,1001 × 2². Segno 1, esponente 2 + 127 = 129 = 1000 0001, mantissa 1001 seguita da zeri.

    Risultato: 1 10000001 10010000000000000000000 = **0xC0C80000**.

### Valori speciali

L'esponente con tutti i bit a 0 o a 1 è riservato a casi particolari:

- **zero**, con segno: esistono +0 e −0, che si confrontano come uguali;
- **numeri denormalizzati**, per valori vicinissimi allo zero, con precisione ridotta;
- **infinito** (±∞), ad esempio il risultato di 1,0 / 0,0;
- **NaN** (*Not a Number*), per operazioni senza senso come 0 / 0 o la radice di un numero negativo. NaN è diverso da qualsiasi valore, perfino da sé stesso: `x != x` è vero solo se x è NaN.

### Errori di arrotondamento

Molti numeri decimali semplici non hanno una rappresentazione binaria finita, così come 1/3 non ha una rappresentazione decimale finita. 0,1 in binario è 0,000110011001100… periodico. Il calcolatore lo tronca e lo arrotonda, quindi:

```python
>>> 0.1 + 0.2
0.30000000000000004
>>> 0.1 + 0.2 == 0.3
False
>>> import math
>>> math.isclose(0.1 + 0.2, 0.3)
True
```

Due regole pratiche:

1. non confrontare mai numeri in virgola mobile con `==`: si verifica che la differenza sia minore di una tolleranza;
2. per gli importi di denaro non si usa la virgola mobile, ma interi in centesimi o tipi decimali (`Decimal` in Python, `decimal` in C#, `BigDecimal` in Java).

!!! attenzione "Un errore piccolo può diventare grande"
    Nel 1991, durante la Guerra del Golfo, una batteria di missili Patriot non intercettò un missile Scud. Il sistema misurava il tempo in decimi di secondo con un registro a 24 bit: l'errore di troncamento di 0,1 si sommava a ogni tick e, dopo circa 100 ore di funzionamento, aveva accumulato circa un terzo di secondo di ritardo, abbastanza per sbagliare la previsione della traiettoria. È un esempio classico, molto usato nei corsi, di come un dettaglio di rappresentazione possa avere conseguenze reali nei sistemi di difesa.

## Rappresentare il testo

### ASCII

L'**ASCII** (1963) assegna un numero da 0 a 127 (7 bit) a lettere inglesi, cifre, punteggiatura e caratteri di controllo. Alcuni valori da ricordare:

| Carattere | Decimale | Hex | Nota |
|---|---|---|---|
| NUL | 0 | 0x00 | terminatore delle stringhe in C |
| LF (a capo) | 10 | 0x0A | fine riga Unix |
| CR | 13 | 0x0D | Windows usa CR LF |
| Spazio | 32 | 0x20 | |
| '0' | 48 | 0x30 | le cifre sono consecutive |
| 'A' | 65 | 0x41 | |
| 'a' | 97 | 0x61 | differisce da 'A' solo per il bit 0x20 |

La distanza di 32 tra maiuscole e minuscole permette di cambiare il caso di una lettera con un'operazione sui bit (XOR con 0x20). Le cifre consecutive permettono di convertire il carattere '7' nel numero 7 sottraendo '0'.

### Codifiche a 8 bit e i loro problemi

Negli anni sono nate decine di estensioni a 8 bit (ISO 8859-1, Windows-1252, codepage DOS) che usano i valori da 128 a 255 per lettere accentate e simboli. Lo stesso byte, però, significa caratteri diversi a seconda della codifica: è l'origine delle "è" che diventano "Ã¨" quando un testo viene letto con la codifica sbagliata (*mojibake*).

### Unicode e UTF-8

**Unicode** assegna un numero univoco, il *code point*, a ogni carattere di ogni sistema di scrittura, simboli ed emoji compresi: U+0041 è "A", U+00E8 è "è", U+20AC è "€". Unicode definisce i numeri; le **codifiche** stabiliscono come trasformarli in byte:

- **UTF-8** usa da 1 a 4 byte per carattere ed è compatibile con ASCII: i caratteri da 0 a 127 occupano un solo byte identico. È la codifica dominante sul web e nei sistemi Unix;
- **UTF-16** usa 2 o 4 byte ed è usata internamente da Windows, Java e JavaScript;
- **UTF-32** usa sempre 4 byte: semplice ma spreca spazio.

| Intervallo di code point | Byte in UTF-8 | Schema dei bit |
|---|---|---|
| U+0000 – U+007F | 1 | 0xxxxxxx |
| U+0080 – U+07FF | 2 | 110xxxxx 10xxxxxx |
| U+0800 – U+FFFF | 3 | 1110xxxx 10xxxxxx 10xxxxxx |
| U+10000 – U+10FFFF | 4 | 11110xxx 10xxxxxx 10xxxxxx 10xxxxxx |

!!! esempio "Esempio: la lettera è in UTF-8"
    "è" è U+00E8 = 1110 1000 in binario, che sta in 11 bit: 000 1110 1000. Si distribuiscono i bit nello schema a due byte: 110**00011** 10**101000** = 0xC3 0xA8.

    Letti per errore come Windows-1252, i due byte diventano "Ã" e "¨": ecco il classico "Ã¨".


<figure>
<img src="fig/c01_utf8.svg" alt="">
<figcaption>Figura – Codifica UTF-8 della lettera è: gli 11 bit del code point vengono distribuiti in due byte.</figcaption>
</figure>

!!! sicurezza "Collegamento con la sicurezza"
    La varietà di codifiche crea problemi di sicurezza: un filtro che cerca la stringa `../` può essere aggirato con codifiche alternative (`%2e%2e%2f`, sequenze UTF-8 non canoniche), e caratteri visivamente identici di alfabeti diversi (la "а" cirillica e la "a" latina) permettono di registrare domini falsi difficili da riconoscere (*attacchi omografi*). La regola generale è **normalizzare l'input** in una forma canonica prima di validarlo.

### Base64

Per trasportare dati binari in canali pensati per il testo (email, JSON, URL) si usa **Base64**: ogni gruppo di 3 byte (24 bit) viene diviso in 4 gruppi da 6 bit, e ognuno viene rappresentato con uno di 64 caratteri stampabili (A–Z, a–z, 0–9, + e /). Il risultato è circa il 33% più lungo dell'originale; il carattere = completa l'ultimo blocco.

```bash
$ echo -n "Ciao" | base64
Q2lhbw==
$ echo "Q2lhbw==" | base64 -d
Ciao
```

Base64 è una codifica, **non** una cifratura: chiunque può decodificarla. Trovare una password "nascosta" in Base64 in un file di configurazione equivale a trovarla in chiaro.

## Rappresentare immagini e suoni

### Immagini raster

Un'immagine digitale è una griglia di **pixel**. Ogni pixel memorizza un colore, di solito con il modello **RGB**: intensità di rosso, verde e blu, ciascuna su 8 bit (da 0 a 255), per un totale di 24 bit e circa 16,7 milioni di colori. Un quarto canale, l'**alfa**, indica la trasparenza.

Lo spazio occupato da un'immagine non compressa è semplice da calcolare: un'immagine Full HD di 1920 × 1080 pixel a 24 bit occupa 1920 × 1080 × 3 byte ≈ 6,2 MB. Per questo si usano formati compressi:

- **senza perdita** (PNG, GIF): l'immagine originale si ricostruisce esattamente, ottimi per grafica, testi e screenshot;
- **con perdita** (JPEG, WebP, HEIC): eliminano dettagli poco percepibili dall'occhio umano, ottimi per le fotografie.

Le immagini **vettoriali** (SVG, PDF) descrivono invece forme geometriche (linee, curve, testo): si ingrandiscono senza perdere qualità e sono ideali per loghi e diagrammi, come le figure di questo libro.

### Il suono digitale

Il suono è una variazione continua della pressione dell'aria. Per digitalizzarlo il convertitore analogico-digitale (ADC) esegue due operazioni:

- il **campionamento**: misura il segnale a intervalli regolari, con una certa frequenza di campionamento (ad esempio 44.100 volte al secondo per il CD);
- la **quantizzazione**: arrotonda ogni misura al livello più vicino tra quelli disponibili, determinati dal numero di bit (16 bit danno 65.536 livelli).

<figure>
<img src="fig/c01_campionamento.svg" alt="Campionamento e quantizzazione">
<figcaption>Figura – Campionamento e quantizzazione di un segnale: i punti sono i campioni, la linea a gradini il segnale ricostruito con pochi livelli di quantizzazione.</figcaption>
</figure>

Il **teorema del campionamento** di Nyquist-Shannon afferma che, per ricostruire un segnale che contiene frequenze fino a *f*, bisogna campionarlo almeno a 2*f*. L'orecchio umano percepisce fino a circa 20 kHz, quindi i 44,1 kHz del CD sono sufficienti. Se si campiona troppo lentamente compaiono frequenze fantasma che non esistevano nel segnale originale: è l'**aliasing**, che si previene con un filtro passa-basso prima dell'ADC.

Ogni bit di quantizzazione aggiunge circa 6 dB di gamma dinamica: 16 bit offrono circa 96 dB, 24 bit circa 144 dB. L'occupazione di un audio non compresso si calcola come frequenza × bit × canali: un CD stereo occupa 44.100 × 16 × 2 = 1.411.200 bit/s, circa 10 MB al minuto. I formati compressi con perdita (MP3, AAC, Opus) sfruttano i modelli psicoacustici per eliminare ciò che l'orecchio non percepisce; quelli senza perdita (FLAC, ALAC) riducono lo spazio di circa la metà ricostruendo esattamente il segnale.

!!! aula "In aula"
    L'audio è un ottimo ponte tra fisica e informatica. Fai registrare agli studenti la stessa frase a 8 kHz e a 44,1 kHz, poi con 8 e 16 bit, e fagliela ascoltare: la differenza tra campionamento e quantizzazione diventa evidente in pochi secondi, molto più che con le sole formule.

### Compressione: concetti generali

Tutti i formati compressi si basano su due idee:

- eliminare la **ridondanza statistica** (senza perdita): simboli frequenti codificati con meno bit (codifica di Huffman), sequenze ripetute sostituite da riferimenti (LZ77, alla base di ZIP, gzip e PNG);
- eliminare l'**irrilevanza percettiva** (con perdita): informazioni che i sensi umani non colgono.

Un risultato teorico importante è che nessun algoritmo senza perdita può comprimere tutti i file: dati già compressi o cifrati appaiono casuali e non si comprimono ulteriormente. Questo fatto ha anche un uso in sicurezza: un file con entropia molto alta all'interno di un eseguibile suggerisce che contenga codice compresso o cifrato, tipico dei malware "impacchettati".

## Rilevare e correggere gli errori

Durante la trasmissione o la memorizzazione alcuni bit possono cambiare per disturbi elettrici, radiazioni o usura dei supporti. Per accorgersene si aggiunge ai dati un po' di **ridondanza** calcolata in modo opportuno.

### Il bit di parità

Il metodo più semplice è aggiungere un **bit di parità** che renda pari (o dispari) il numero totale di bit a 1. Il dato 1011 001 ha quattro bit a 1, quindi con parità pari si aggiunge 0. Se un singolo bit cambia durante la trasmissione, il numero di 1 diventa dispari e il ricevitore si accorge dell'errore. La parità non rileva però due errori nello stesso blocco e non dice quale bit è sbagliato.

### Checksum e CRC

Un **checksum** somma i dati a blocchi e trasmette il risultato: è semplice e veloce, ed è usato negli header IP, TCP e UDP. Il **CRC** (*Cyclic Redundancy Check*) tratta i dati come un polinomio binario e calcola il resto della divisione per un polinomio generatore. Rileva con altissima probabilità anche raffiche di errori consecutivi ed è usato in Ethernet, nei file ZIP e PNG, nei dischi e nei bus come il CAN.

!!! attenzione "CRC non è sicurezza"
    Checksum e CRC proteggono dagli errori **casuali**, non dalle modifiche **intenzionali**: un attaccante che altera i dati può semplicemente ricalcolare il CRC. Per l'integrità contro un avversario servono funzioni crittografiche come HMAC o le firme digitali, che vedremo nel capitolo sulla crittografia.

### Il codice di Hamming

Richard Hamming, stanco dei calcoli interrotti dagli errori delle schede perforate, ideò nel 1950 un codice capace non solo di rilevare ma anche di **correggere** un errore. Nel codice di Hamming (7,4) a 4 bit di dati si aggiungono 3 bit di parità nelle posizioni che sono potenze di 2 (1, 2 e 4). Ogni bit di parità controlla un insieme diverso di posizioni; quando un bit si corrompe, i controlli che falliscono, letti come numero binario, indicano esattamente la posizione dell'errore (la *sindrome*).


<figure>
<img src="fig/c01_hamming.svg" alt="">
<figcaption>Figura – Il codice di Hamming (7,4): i bit di parità nelle posizioni 1, 2 e 4 controllano gruppi di posizioni diversi.</figcaption>
</figure>

Le memorie **ECC** usate nei server e nei sistemi critici applicano una versione estesa di questa idea (SECDED: corregge un errore e ne rileva due) a ogni parola di memoria. Nei satelliti e nell'avionica, dove le radiazioni possono invertire i bit (*single event upset*), queste tecniche sono indispensabili.

## Logica booleana e circuiti digitali

### L'algebra di Boole

L'algebra di Boole lavora su due valori, vero (1) e falso (0), con tre operazioni fondamentali:

- **AND** (∧, ·): vero solo se entrambi gli ingressi sono veri;
- **OR** (∨, +): vero se almeno un ingresso è vero;
- **NOT** (¬, una barra sopra): inverte il valore.

Da queste si ottengono le altre porte usate nei circuiti: **NAND** (NOT AND), **NOR** (NOT OR), **XOR** (vero se gli ingressi sono diversi) e **XNOR** (vero se sono uguali).

| A | B | AND | OR | XOR | NAND | NOR |
|---|---|---|---|---|---|---|
| 0 | 0 | 0 | 0 | 0 | 1 | 1 |
| 0 | 1 | 0 | 1 | 1 | 1 | 0 |
| 1 | 0 | 0 | 1 | 1 | 1 | 0 |
| 1 | 1 | 1 | 1 | 0 | 0 | 0 |


<figure>
<img src="fig/c01_porte.svg" alt="">
<figcaption>Figura – I simboli delle porte logiche più comuni e le espressioni corrispondenti.</figcaption>
</figure>

NAND e NOR sono porte **universali**: con sole porte NAND si può costruire qualsiasi altro circuito logico. Per questo sono molto usate nella produzione dei chip.

### Leggi utili

Alcune identità permettono di semplificare le espressioni logiche, sia nei circuiti sia nelle condizioni dei programmi:

- **De Morgan**: ¬(A ∧ B) = ¬A ∨ ¬B e ¬(A ∨ B) = ¬A ∧ ¬B;
- **distributiva**: A ∧ (B ∨ C) = (A ∧ B) ∨ (A ∧ C);
- **assorbimento**: A ∨ (A ∧ B) = A;
- **XOR**: A ⊕ A = 0, A ⊕ 0 = A, e lo XOR è invertibile: (A ⊕ K) ⊕ K = A.

!!! esempio "De Morgan nel codice"
    La condizione `if not (utente_attivo and password_valida)` equivale a `if not utente_attivo or not password_valida`. Saper trasformare le condizioni evita errori logici nei controlli di accesso, dove un `and` scambiato con un `or` può aprire una falla.

L'ultima proprietà dello XOR è alla base di molta crittografia: cifrare un messaggio facendo lo XOR con una chiave casuale e decifrarlo ripetendo lo XOR con la stessa chiave è il principio del *one-time pad* e dei cifrari a flusso.

### Circuiti combinatori: il sommatore

Un circuito **combinatorio** produce uscite che dipendono solo dagli ingressi attuali. L'esempio più importante è il sommatore.

Il **semisommatore** (*half adder*) somma due bit A e B e produce una somma S e un riporto C:

- S = A ⊕ B
- C = A ∧ B

Il **sommatore completo** (*full adder*) somma anche il riporto in ingresso C<sub>i<i>n</i></sub>:

- S = A ⊕ B ⊕ C<sub>i<i>n</i></sub>
- C<sub>out</sub> = (A ∧ B) ∨ (C<sub>i<i>n</i></sub> ∧ (A ⊕ B))

<figure>
<img src="fig/c01_fulladder.svg" alt="Sommatore completo">
<figcaption>Figura – Un sommatore completo costruito con due porte XOR, due AND e una OR.</figcaption>
</figure>

Collegando in cascata *n* sommatori completi, il riporto di uno nell'ingresso del successivo, si ottiene un sommatore a *n* bit (*ripple-carry adder*). È lento, perché il riporto deve propagarsi attraverso tutti gli stadi; i processori reali usano tecniche di *carry look-ahead* che calcolano i riporti in parallelo.

Altri circuiti combinatori fondamentali sono il **multiplexer**, che sceglie quale di più ingressi far passare in base a un segnale di selezione, e il **decoder**, che attiva una sola tra 2<sup><i>n</i></sup> uscite in base a un codice di *n* bit (usato ad esempio per selezionare una cella di memoria).

### Circuiti sequenziali: la memoria

Un circuito **sequenziale** ha uscite che dipendono anche dallo stato precedente: ha memoria. L'elemento base è il **latch** o il **flip-flop**, che memorizza un bit. Il flip-flop di tipo D, il più usato, copia l'ingresso D nell'uscita Q in corrispondenza del fronte del segnale di **clock** e mantiene quel valore fino al fronte successivo.

<figure>
<img src="fig/c01_clock.svg" alt="">
<figcaption>Figura – Diagramma temporale di un flip-flop D: l'uscita cambia solo sul fronte di salita del clock.</figcaption>
</figure>

Con più flip-flop si costruiscono:

- i **registri**, che memorizzano parole di 8, 16, 32 o 64 bit dentro la CPU;
- i **contatori**, usati per temporizzazioni e per il program counter;
- le **macchine a stati finiti**, che modellano qualsiasi sistema con un numero finito di stati e transizioni: un semaforo, un distributore automatico, un protocollo di rete.

Il **clock** è un segnale periodico che sincronizza tutto il circuito: a ogni ciclo i flip-flop catturano i nuovi valori. La frequenza del clock, misurata in hertz (3 GHz = 3 miliardi di cicli al secondo), è uno dei fattori delle prestazioni, ma come vedremo non l'unico.

!!! nota "Dalle porte ai transistor"
    Le porte logiche sono realizzate con **transistor** che funzionano come interruttori comandati elettricamente. La tecnologia CMOS, usata in quasi tutti i chip, combina transistor di tipo N e P in modo che consumino energia quasi solo durante le commutazioni. Un processore moderno contiene decine di miliardi di transistor, con dimensioni di pochi nanometri.

## L'architettura del calcolatore

### Il modello di von Neumann

Quasi tutti i computer moderni seguono, nelle linee essenziali, l'architettura descritta da John von Neumann nel 1945. La sua idea chiave è il **programma memorizzato**: le istruzioni del programma sono dati come gli altri e risiedono nella stessa memoria. Cambiare il programma non richiede di ricablare la macchina, ma solo di caricare dati diversi.

L'architettura comprende quattro blocchi:

- l'**unità centrale di elaborazione** (CPU), composta da unità di controllo, unità aritmetico-logica (ALU) e registri;
- la **memoria principale**, che contiene istruzioni e dati;
- i dispositivi di **ingresso e uscita** (I/O);
- i **bus**, che collegano i blocchi trasportando indirizzi, dati e segnali di controllo.

<figure>
<img src="fig/c01_vonneumann.svg" alt="Architettura di von Neumann">
<figcaption>Figura – L'architettura di von Neumann: CPU, memoria e I/O collegati dai bus di indirizzi, dati e controllo.</figcaption>
</figure>

Poiché istruzioni e dati viaggiano sullo stesso bus, la CPU non può leggerli contemporaneamente. Questo limite, unito al fatto che la memoria è molto più lenta della CPU, è noto come **collo di bottiglia di von Neumann**. Gran parte dell'evoluzione dei processori (cache, pipeline, predizione) serve a mitigarlo.

L'**architettura Harvard** usa invece memorie e bus separati per istruzioni e dati, che si possono leggere in parallelo. È comune nei microcontrollori e nei DSP. Le CPU moderne sono ibride: cache di primo livello separate per istruzioni e dati (in stile Harvard), memoria principale unificata (in stile von Neumann).

### I componenti della CPU

All'interno del processore troviamo:

- i **registri**: piccole memorie velocissime, interne alla CPU, che contengono gli operandi e i risultati delle operazioni in corso. Alcuni hanno funzioni speciali:
    - il **Program Counter** (PC, su x86 chiamato RIP) contiene l'indirizzo della prossima istruzione;
    - l'**Instruction Register** contiene l'istruzione in esecuzione;
    - lo **Stack Pointer** punta alla cima dello stack;
    - il **registro dei flag** memorizza informazioni sull'ultimo risultato (zero, negativo, riporto, overflow);
- l'**ALU**, che esegue operazioni aritmetiche (somma, sottrazione, moltiplicazione) e logiche (AND, OR, XOR, scorrimenti);
- l'**unità di controllo**, che interpreta le istruzioni e genera i segnali per coordinare gli altri componenti;
- spesso una **FPU** per la virgola mobile e unità **vettoriali** (SIMD, come SSE e AVX su x86 o NEON su ARM) che applicano la stessa operazione a più dati insieme.

### Il ciclo di esecuzione

La CPU esegue all'infinito un ciclo composto da tre fasi principali:

1. **Fetch** (prelievo): legge dalla memoria l'istruzione all'indirizzo contenuto nel PC e la copia nell'Instruction Register; il PC viene incrementato per puntare all'istruzione successiva.
2. **Decode** (decodifica): l'unità di controllo interpreta il codice operativo (*opcode*) e individua gli operandi.
3. **Execute** (esecuzione): l'ALU o un'altra unità esegue l'operazione; il risultato viene scritto in un registro o in memoria.

Le istruzioni di **salto** modificano direttamente il PC, cambiando il flusso del programma: è così che si realizzano condizioni, cicli e chiamate di funzione. Se un attaccante riesce a controllare il valore che finisce nel PC, controlla l'esecuzione del programma: è l'obiettivo di molti exploit di corruzione della memoria.

!!! esempio "Una somma vista dalla CPU"
    L'istruzione C `c = a + b;` può diventare, in un assembly semplificato:

    ```nasm
    mov eax, [a]      ; carica a dalla memoria nel registro eax
    add eax, [b]      ; somma b
    mov [c], eax      ; scrive il risultato in c
    ```

    Ogni riga passa per fetch, decode ed execute. Le due letture e la scrittura in memoria sono le operazioni più lente: per questo il compilatore cerca di tenere le variabili nei registri il più a lungo possibile.

### Il set di istruzioni (ISA)

L'**Instruction Set Architecture** è il contratto tra hardware e software: definisce istruzioni, registri, modi di indirizzamento e formati dei dati. Programmi compilati per una ISA girano su qualsiasi processore che la implementa, indipendentemente da come è realizzato all'interno (la *microarchitettura*).

Le due filosofie storiche sono:

| | CISC | RISC |
|---|---|---|
| Esempi | x86, x86-64 | ARM, RISC-V, MIPS |
| Istruzioni | molte, complesse, lunghezza variabile | poche, semplici, lunghezza fissa |
| Accesso alla memoria | anche dentro le operazioni aritmetiche | solo con load e store |
| Decodifica | complessa | semplice |
| Punti di forza | compatibilità, codice compatto | efficienza energetica, pipeline semplici |

Oggi la distinzione è meno netta: i processori x86 traducono internamente le istruzioni complesse in micro-operazioni simili a quelle RISC. ARM domina gli smartphone e i sistemi embedded, ed è sempre più diffuso nei portatili e nei server; RISC-V è un'ISA aperta, senza licenze, in rapida crescita nei microcontrollori e nella ricerca.

### Modi di indirizzamento

Le istruzioni possono reperire gli operandi in modi diversi:

- **immediato**: il valore è dentro l'istruzione (`mov eax, 5`);
- **a registro**: il valore è in un registro (`add eax, ebx`);
- **diretto**: l'istruzione contiene l'indirizzo di memoria (`mov eax, [0x404000]`);
- **indiretto a registro**: un registro contiene l'indirizzo (`mov eax, [rbx]`), come un puntatore in C;
- **con base, indice e spiazzamento**: `mov eax, [rbx + rcx*4 + 8]`, ideale per accedere agli elementi di un array di interi da 4 byte.

## La memoria

### La gerarchia di memoria

Una memoria non può essere contemporaneamente grande, veloce ed economica. Per questo i computer usano una **gerarchia**: livelli piccoli e veloci vicino alla CPU, livelli grandi e lenti più lontano.

<figure>
<img src="fig/c01_gerarchia.svg" alt="Gerarchia di memoria">
<figcaption>Figura – La gerarchia di memoria: salendo verso la CPU le memorie diventano più veloci, più costose e più piccole.</figcaption>
</figure>

I tempi di accesso differiscono di ordini di grandezza. Per rendersene conto è utile scalarli su tempi umani: se un ciclo di clock durasse un secondo, una lettura dalla RAM durerebbe alcuni minuti e una lettura da disco meccanico diversi mesi.

<figure>
<img src="fig/c01_latenze.svg" alt="Latenze tipiche">
<figcaption>Figura – Latenze tipiche di accesso, in scala logaritmica. Valori indicativi per un sistema moderno.</figcaption>
</figure>

### Il principio di località

La gerarchia funziona grazie al **principio di località**, osservato in quasi tutti i programmi:

- **località temporale**: un dato usato di recente verrà probabilmente usato di nuovo presto (le variabili di un ciclo);
- **località spaziale**: dopo un indirizzo verranno probabilmente usati gli indirizzi vicini (gli elementi successivi di un array).

Le cache sfruttano entrambe: conservano i dati usati di recente e, a ogni accesso mancato, caricano un intero blocco di memoria contigua, la **linea di cache** (tipicamente 64 byte).

!!! esempio "La località conta davvero"
    Sommare tutti gli elementi di una matrice 4000 × 4000 riga per riga può essere diverse volte più veloce che farlo colonna per colonna. In C le matrici sono memorizzate per righe: scorrendo per colonne ogni accesso salta di 16.000 byte e quasi ogni lettura è un *cache miss*. Il numero di operazioni è identico; cambia solo l'ordine degli accessi.

### Come funziona una cache

Quando la CPU chiede un indirizzo, la cache lo divide in tre parti:

- l'**offset**, che indica il byte dentro la linea (6 bit per linee da 64 byte);
- l'**indice**, che indica in quale insieme (*set*) della cache cercare;
- il **tag**, che identifica quale blocco di memoria è effettivamente memorizzato in quella posizione.


<figure>
<img src="fig/c01_indirizzo.svg" alt="">
<figcaption>Figura – Come una cache associativa a 4 vie suddivide un indirizzo di 32 bit.</figcaption>
</figure>

Se il tag corrisponde si ha un **hit** e il dato arriva in pochi cicli; altrimenti si ha un **miss** e il dato va prelevato dal livello inferiore. Le cache possono essere:

- a **mappatura diretta**: ogni blocco ha una sola posizione possibile; semplice ma soggetta a conflitti;
- **completamente associative**: un blocco può stare ovunque; flessibile ma costosa;
- **associative a N vie**: ogni blocco può stare in una delle N posizioni del suo insieme; è il compromesso usato in pratica (8 o 16 vie sono comuni).

Quando un insieme è pieno, una **politica di sostituzione** sceglie quale linea eliminare, di solito un'approssimazione di LRU (*Least Recently Used*). Per le scritture si usa la politica **write-back** (si scrive in memoria solo quando la linea viene eliminata) o **write-through** (si scrive subito anche in memoria).

### Il tempo medio di accesso

Le prestazioni di una cache si riassumono nel **tempo medio di accesso**:

<p class="formula">AMAT = tempo di hit + tasso di miss × penalità di miss</p>

!!! esempio "Esempio"
    Con un hit di 1 ns, un tasso di miss del 5% e una penalità di 60 ns: AMAT = 1 + 0,05 × 60 = **4 ns**. Riducendo il tasso di miss al 2% si scende a 2,2 ns: quasi il doppio della velocità, senza cambiare né CPU né RAM.

### Tipi di memoria

- La **SRAM** usa circa sei transistor per bit: è velocissima e non va rinfrescata, ma è costosa e poco densa. Si usa per le cache.
- La **DRAM** memorizza ogni bit in un minuscolo condensatore che si scarica, quindi va rinfrescata periodicamente. È densa ed economica ed è la memoria principale (DDR4, DDR5, LPDDR negli smartphone).
- La **ROM** e la **memoria flash** sono non volatili: mantengono i dati senza alimentazione. La flash contiene firmware, SSD e chiavette USB.

La RAM è **volatile**: spegnendo il computer il contenuto si perde. Non immediatamente, però: a bassa temperatura i dati restano leggibili per secondi o minuti, e il cosiddetto *cold boot attack* sfrutta questa persistenza per leggere chiavi di cifratura dalla memoria di un computer appena spento.

## Le prestazioni del processore

### Tempo di esecuzione e CPI

Il tempo di esecuzione di un programma dipende da tre fattori:

<p class="formula">Tempo = numero di istruzioni × CPI × durata del ciclo di clock</p>

dove **CPI** è il numero medio di cicli di clock per istruzione. Un processore a frequenza più alta non è automaticamente più veloce: se ha un CPI peggiore o esegue più istruzioni per lo stesso programma, può perdere il confronto. Questo è il motivo per cui il marketing basato solo sui gigahertz è stato abbandonato.

!!! esempio "Esempio"
    Un programma esegue 2 × 10<sup>9</sup> istruzioni. Il processore A ha clock di 3 GHz e CPI 1,5; il processore B ha clock di 2,5 GHz e CPI 1,0.

    - A: 2 × 10<sup>9</sup> × 1,5 / (3 × 10<sup>9</sup>) = 1,0 s
    - B: 2 × 10<sup>9</sup> × 1,0 / (2,5 × 10<sup>9</sup>) = 0,8 s

    B, pur avendo un clock più basso, è il 25% più veloce.

### La pipeline

Una **pipeline** divide l'esecuzione delle istruzioni in stadi, come una catena di montaggio: mentre un'istruzione viene eseguita, la successiva viene decodificata e quella dopo ancora prelevata. Una pipeline classica a cinque stadi comprende:

1. **IF** – prelievo dell'istruzione;
2. **ID** – decodifica e lettura dei registri;
3. **EX** – esecuzione nell'ALU;
4. **MEM** – accesso alla memoria;
5. **WB** – scrittura del risultato nei registri.

<figure>
<img src="fig/c01_pipeline.svg" alt="Pipeline a cinque stadi">
<figcaption>Figura – Pipeline a cinque stadi: a regime si completa un'istruzione per ciclo, anche se ognuna impiega cinque cicli.</figcaption>
</figure>

La pipeline non accorcia il tempo di una singola istruzione, ma aumenta il **throughput**: a regime si completa un'istruzione per ciclo. In pratica il flusso si interrompe a causa dei **conflitti** (*hazard*):

- **strutturali**: due istruzioni vogliono la stessa risorsa nello stesso ciclo;
- **sui dati**: un'istruzione ha bisogno del risultato di una precedente non ancora pronto. Si risolvono con l'inoltro diretto dei risultati tra stadi (*forwarding*) o inserendo cicli di attesa (*stall*);
- **di controllo**: dopo un salto condizionato la CPU non sa quale istruzione prelevare finché la condizione non è valutata.

### Predizione dei salti ed esecuzione speculativa

Per non fermarsi a ogni salto, i processori moderni usano la **predizione dei salti**: indovinano la direzione in base alla storia passata (un ciclo che si è ripetuto 100 volte probabilmente si ripeterà ancora) ed eseguono in anticipo le istruzioni previste. Se la previsione è sbagliata, i risultati vengono scartati e si riparte dal punto corretto. I predittori moderni indovinano oltre il 95% dei salti.

Insieme all'**esecuzione fuori ordine** (*out-of-order*), che esegue le istruzioni appena i loro operandi sono pronti invece che nell'ordine del programma, e ai processori **superscalari**, che avviano più istruzioni per ciclo, queste tecniche permettono di superare un'istruzione per ciclo.

### Parallelismo e legge di Amdahl

Quando non è stato più possibile aumentare la frequenza del clock a causa del consumo e del calore, i produttori hanno iniziato a mettere più **core** sullo stesso chip. Ma più core accelerano un programma solo se il lavoro si può dividere.

La **legge di Amdahl** quantifica il limite: se una frazione *p* del programma è parallelizzabile e si usano *n* core, l'accelerazione massima è

<p class="formula">S(n) = 1 / ((1 − p) + p / n)</p>

<figure>
<img src="fig/c01_amdahl.svg" alt="Legge di Amdahl">
<figcaption>Figura – Legge di Amdahl: anche con infiniti core, la parte seriale del programma limita l'accelerazione.</figcaption>
</figure>

Con il 90% di codice parallelizzabile, anche infiniti core non danno più di 10 volte di accelerazione, perché il 10% seriale resta. La lezione pratica è che, prima di aggiungere hardware, conviene ridurre la parte seriale.

Altre forme di parallelismo sono l'**hyper-threading** (SMT), che fa apparire un core fisico come due core logici condividendone le unità di calcolo, le istruzioni **SIMD**, e le **GPU**, con migliaia di unità semplici ideali per grafica, intelligenza artificiale e, in sicurezza, per il recupero delle password con strumenti come hashcat.

## Ingresso, uscita e memoria di massa

### Bus e periferiche

Le periferiche comunicano con la CPU attraverso bus e controller dedicati. Il bus più importante nei PC moderni è **PCI Express**, un collegamento seriale punto-punto organizzato in *lane* (x1, x4, x16) usato per schede video, SSD NVMe e schede di rete. Per le periferiche esterne si usano USB e Thunderbolt.

La CPU può interagire con una periferica in tre modi:

- **polling**: controlla ripetutamente lo stato della periferica; semplice ma spreca cicli;
- **interrupt**: la periferica avvisa la CPU con un segnale quando ha bisogno di attenzione; la CPU sospende il lavoro corrente, esegue una routine di gestione (ISR) e poi riprende;
- **DMA** (*Direct Memory Access*): la periferica trasferisce blocchi di dati direttamente in memoria e avvisa la CPU solo alla fine, lasciandola libera durante il trasferimento.

!!! sicurezza "Collegamento con la sicurezza"
    Il DMA è potente e pericoloso: una periferica malevola collegata a una porta con accesso DMA (storicamente FireWire e Thunderbolt) può leggere o scrivere qualsiasi area della memoria, ad esempio per estrarre chiavi o disattivare la schermata di blocco. La difesa è l'**IOMMU**, che limita gli indirizzi accessibili a ogni periferica, insieme alle protezioni del firmware.

### Dischi meccanici e SSD

L'**hard disk** (HDD) memorizza i dati magneticamente su piatti rotanti letti da una testina mobile. Il tempo di accesso è dominato dagli spostamenti meccanici (alcuni millisecondi), quindi le letture sequenziali sono molto più veloci di quelle casuali. Gli HDD restano convenienti per grandi capacità di archivio.

L'**SSD** usa memoria flash, senza parti in movimento: accessi casuali in decine di microsecondi, consumi ridotti, resistenza agli urti. Con l'interfaccia NVMe su PCI Express supera diversi gigabyte al secondo. La flash ha però alcune caratteristiche che il controller deve gestire:

- si scrive per pagine ma si cancella solo per blocchi più grandi;
- ogni cella sopporta un numero limitato di cicli di scrittura;
- il controller distribuisce le scritture su tutte le celle (**wear leveling**) e tiene celle di riserva.

!!! attenzione "Cancellare davvero i dati da un SSD"
    Per via del wear leveling, sovrascrivere un file su un SSD non garantisce di cancellarne il contenuto: il controller può scrivere i nuovi dati altrove, lasciando intatti i vecchi blocchi. Per eliminare i dati in modo sicuro si usano i comandi di cancellazione del firmware (*Secure Erase*, *Sanitize*) o, meglio ancora, si cifra il disco fin dall'inizio: distruggere la chiave rende illeggibile tutto (*crypto erase*).

### RAID

Il **RAID** combina più dischi per aumentare prestazioni, affidabilità o entrambe:

| Livello | Funzionamento | Dischi minimi | Tollera guasti | Capacità utile |
|---|---|---|---|---|
| RAID 0 | striping dei dati | 2 | nessuno | 100% |
| RAID 1 | mirroring | 2 | n − 1 dischi | 50% (con 2 dischi) |
| RAID 5 | striping con parità distribuita | 3 | 1 disco | (n − 1)/n |
| RAID 6 | doppia parità | 4 | 2 dischi | (n − 2)/n |
| RAID 10 | mirror di stripe | 4 | 1 per coppia | 50% |


<figure>
<img src="fig/c01_raid5.svg" alt="">
<figcaption>Figura – RAID 5 su quattro dischi: i blocchi di parità sono distribuiti per non sovraccaricare un singolo disco.</figcaption>
</figure>

La parità del RAID 5 è un'applicazione diretta dello XOR: il blocco di parità è lo XOR dei blocchi dati, e se un disco si guasta il suo contenuto si ricalcola facendo lo XOR di tutti gli altri.

!!! attenzione "RAID non è backup"
    Il RAID protegge dal guasto di un disco, non dalla cancellazione accidentale, dal ransomware o da un incendio: se un file viene cifrato da un malware, la modifica viene replicata immediatamente su tutti i dischi. Il backup resta indispensabile.

## La sicurezza parte dall'hardware

Per molto tempo si è pensato alla sicurezza come a un problema del software. Le scoperte degli ultimi anni hanno mostrato che anche l'hardware, e in particolare le ottimizzazioni per le prestazioni viste in questo capitolo, possono diventare vettori di attacco.

### Spectre e Meltdown

Nel 2018 sono state pubblicate due famiglie di vulnerabilità, **Meltdown** e **Spectre**, che sfruttano l'esecuzione speculativa. L'idea di fondo è questa:

1. la CPU esegue speculativamente istruzioni che accedono a dati a cui il programma non dovrebbe avere accesso;
2. quando si accorge dell'errore annulla i risultati architetturali (registri e memoria), ma non lo stato della cache;
3. l'attaccante misura quanto tempo impiega ad accedere a certi indirizzi e deduce quali sono stati caricati in cache durante la speculazione, ricostruendo il dato segreto un bit alla volta.


<figure>
<img src="fig/c01_spectre.svg" alt="">
<figcaption>Figura – Le fasi di un attacco di tipo Spectre.</figcaption>
</figure>

È un esempio di **attacco a canale laterale** (*side channel*): non si viola direttamente un controllo, ma si osserva un effetto collaterale (il tempo) dell'esecuzione. Le contromisure hanno richiesto aggiornamenti del microcodice, modifiche ai sistemi operativi (come l'isolamento delle tabelle delle pagine del kernel) e ai compilatori, con un certo costo in prestazioni.

### Rowhammer

La DRAM è così densa che accedere ripetutamente e molto velocemente a una riga di memoria può alterare elettricamente le celle delle righe vicine, invertendone alcuni bit. L'attacco **Rowhammer** sfrutta questo fenomeno per modificare dati a cui non si ha accesso, ad esempio le tabelle delle pagine, ottenendo privilegi più alti. Le contromisure includono memorie con correzione d'errore (ECC) e meccanismi di refresh mirato.

### Radici di fiducia hardware

Per contro, l'hardware offre strumenti per rafforzare la sicurezza:

- il **TPM** (*Trusted Platform Module*), un chip che conserva chiavi, misura i componenti del boot e permette di verificare che il sistema non sia stato manomesso;
- il **Secure Boot**, che fa eseguire solo firmware e sistemi operativi firmati;
- le **enclavi sicure** (come Intel SGX, ARM TrustZone, Apple Secure Enclave), aree di esecuzione isolate anche dal sistema operativo;
- i bit **NX** (*No eXecute*), che impediscono di eseguire codice nelle aree di memoria destinate ai dati.

Nei sistemi della difesa e nelle infrastrutture critiche si aggiungono la verifica della provenienza dei componenti (contro chip contraffatti o manomessi nella catena di fornitura) e la protezione dalle emissioni elettromagnetiche compromettenti, nota con il nome in codice **TEMPEST**.

## !Riepilogo

- L'informazione è rappresentata in binario perché i circuiti distinguono in modo affidabile due stati; con *n* bit si hanno 2<sup><i>n</i></sup> combinazioni.
- L'esadecimale è una scorciatoia per il binario: ogni cifra corrisponde a 4 bit.
- Gli interi con segno si rappresentano in complemento a due; i calcoli possono andare in overflow, con conseguenze anche di sicurezza.
- I numeri in virgola mobile (IEEE 754) hanno precisione limitata: non si confrontano con `==` e non si usano per il denaro.
- Il testo moderno si codifica con Unicode e UTF-8; Base64 è una codifica, non una cifratura.
- Immagini e suoni si digitalizzano campionando e quantizzando; la frequenza di campionamento deve essere almeno il doppio della frequenza massima (Nyquist).
- Parità, checksum e CRC rilevano gli errori casuali; il codice di Hamming li corregge. Nessuno di questi protegge da modifiche intenzionali.
- Le porte logiche realizzano l'algebra di Boole; i sommatori sono circuiti combinatori, i registri sono circuiti sequenziali sincronizzati dal clock.
- L'architettura di von Neumann memorizza programmi e dati nella stessa memoria; la CPU ripete il ciclo fetch-decode-execute.
- La gerarchia di memoria e la località rendono il sistema veloce; il tempo di esecuzione dipende da istruzioni, CPI e clock.
- Pipeline, predizione dei salti ed esecuzione speculativa aumentano le prestazioni, ma hanno aperto la strada ad attacchi come Spectre e Meltdown.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Converti in binario ed esadecimale i numeri 45, 200 e 1023.</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Converti in decimale 0x7F, 0xFF, 0x100 e 1010 1010<sub>2</sub>.</p>
<p class="esercizio"><span class="liv">◆</span> <b>3.</b> Rappresenta −1, −100 e −128 in complemento a due su 8 bit.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Calcola 120 + 15 su 8 bit con segno. Il risultato è corretto? Quali flag vengono impostati?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Rappresenta 10,75 in precisione singola IEEE 754 e scrivi il risultato in esadecimale.</p>
<p class="esercizio"><span class="liv">◆</span> <b>6.</b> Quanti byte occupa in UTF-8 la parola "perché"? Quanti in UTF-32?</p>
<p class="esercizio"><span class="liv">◆</span> <b>7.</b> Decodifica la stringa Base64 <code>U2ljdXJlenphIQ==</code>.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Calcola lo spazio occupato da 3 minuti di audio stereo a 48 kHz e 24 bit, non compresso.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Codifica il dato 1101 con il codice di Hamming (7,4). Poi inverti il bit in posizione 6 e mostra come il ricevitore individua l'errore.</p>
<p class="esercizio"><span class="liv">◆</span> <b>10.</b> Scrivi la tabella di verità di (A ∧ ¬B) ∨ (¬A ∧ B). A quale porta corrisponde?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Una cache ha tempo di hit di 2 ns, tasso di miss del 4% e penalità di 80 ns. Calcola l'AMAT.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Un programma è parallelizzabile al 75%. Qual è l'accelerazione con 4 core? E con un numero infinito di core?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>13.</b> Una cache ha 32 KiB, è associativa a 8 vie e ha linee da 64 byte. Con indirizzi di 48 bit, quanti bit hanno tag, indice e offset?</p>
<p class="esercizio"><span class="liv">◆</span> <b>14.</b> Spiega con parole tue perché il RAID non sostituisce il backup.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>15.</b> Spiega a un compagno, in cinque righe, l'idea alla base di Spectre.</p>

I simboli ◆, ◆◆ e ◆◆◆ indicano la difficoltà: base, intermedia, avanzata.

## !Laboratorio di programmazione

Gli esercizi del laboratorio mettono in pratica i concetti del capitolo in più linguaggi. Ogni esercizio indica il linguaggio consigliato, ma può essere svolto in qualsiasi altro: riscrivere la stessa soluzione in due linguaggi diversi è un ottimo modo per capirne le differenze.

### Convertitore di base

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆</span> Scrivi una funzione <code>converti(n, base)</code> che restituisce la rappresentazione di un intero non negativo in una base da 2 a 16, senza usare <code>bin</code>, <code>hex</code> o <code>format</code>. Poi scrivi la funzione inversa.</p>

```python
CIFRE = "0123456789ABCDEF"

def converti(n: int, base: int) -> str:
    if not 2 <= base <= 16:
        raise ValueError("base non supportata")
    if n == 0:
        return "0"
    out = []
    while n > 0:
        n, resto = divmod(n, base)       # quoziente e resto in un colpo solo
        out.append(CIFRE[resto])
    return "".join(reversed(out))         # i resti si leggono dal basso

def da_base(s: str, base: int) -> int:
    valore = 0
    for c in s.upper():
        valore = valore * base + CIFRE.index(c)   # schema di Horner
    return valore

assert converti(202, 2) == "11001010" and converti(202, 16) == "CA"
assert da_base("CA", 16) == 202
```

La funzione inversa usa lo **schema di Horner**: invece di calcolare le potenze, moltiplica il valore accumulato per la base a ogni cifra. È lo stesso principio con cui i processori convertono le stringhe in numeri.

### Overflow e complemento a due

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆</span> Scrivi un programma che mostri l'overflow degli interi a 8 bit con e senza segno e la rappresentazione in memoria dei numeri negativi.</p>

```c
#include <stdio.h>
#include <stdint.h>

static void stampa_bit(uint8_t v) {
    for (int i = 7; i >= 0; i--) putchar((v >> i) & 1 ? '1' : '0');
}

int main(void) {
    uint8_t u = 255;
    u = u + 1;                         /* senza segno: wrap-around definito */
    printf("255 + 1 (uint8_t) = %u\n", u);

    int8_t s = -5;
    printf("-5 in memoria: ");
    stampa_bit((uint8_t)s);            /* 11111011 */
    printf(" (0x%02X)\n", (uint8_t)s);

    int a = 120, b = 15;
    int8_t somma = (int8_t)(a + b);    /* la conversione tronca a 8 bit */
    printf("120 + 15 su 8 bit = %d\n", somma);   /* -121 */
    return 0;
}
```

Compila con `gcc -Wall -Wextra overflow.c -o overflow`. Nota che in C l'overflow di un intero **con segno** durante un calcolo è comportamento indefinito: qui il calcolo avviene in `int` (nessun overflow) e solo la conversione finale tronca il valore. È una sottigliezza che approfondiremo nel capitolo 13.

### Errori della virgola mobile

<p class="esercizio"><span class="lang">Java</span><span class="liv">◆</span> Somma dieci volte 0,1 con <code>double</code> e con <code>BigDecimal</code> e confronta i risultati.</p>

```java
import java.math.BigDecimal;

public class VirgolaMobile {
    public static void main(String[] args) {
        double d = 0.0;
        BigDecimal b = BigDecimal.ZERO;
        BigDecimal decimo = new BigDecimal("0.1");   // dalla stringa, non dal double!
        for (int i = 0; i < 10; i++) {
            d += 0.1;
            b = b.add(decimo);
        }
        System.out.println("double:     " + d);       // 0.9999999999999999
        System.out.println("BigDecimal: " + b);       // 1.0
    }
}
```

`new BigDecimal(0.1)` partirebbe dal valore binario già arrotondato e porterebbe con sé l'errore: si costruisce sempre dalla stringa.

Per i calcoli monetari la regola pratica è semplice: non usare mai `float` o `double`. Le alternative sono un tipo decimale (`BigDecimal` in Java, `decimal` in Python e C#) oppure numeri interi che contano i centesimi. Anche i confronti vanno scritti con attenzione: invece di `a == b` tra due numeri in virgola mobile si verifica che la differenza sia minore di una tolleranza, come `Math.abs(a - b) < 1e-9`.

### Byte di una stringa

<p class="esercizio"><span class="lang">JavaScript</span><span class="liv">◆</span> Mostra i byte UTF-8 di una stringa e confronta la lunghezza in caratteri con quella in byte.</p>

```javascript
function byteUtf8(testo) {
  const bytes = new TextEncoder().encode(testo);
  return [...bytes].map(b => b.toString(16).padStart(2, "0").toUpperCase()).join(" ");
}

for (const t of ["Ciao", "perché", "€", "🚀"]) {
  console.log(t, "→", [...t].length, "caratteri,",
              new TextEncoder().encode(t).length, "byte:", byteUtf8(t));
}
// perché → 6 caratteri, 7 byte: 70 65 72 63 68 C3 A9
// 🚀 → 1 carattere, 4 byte: F0 9F 9A 80
```

Attenzione: in JavaScript `"🚀".length` vale 2, perché le stringhe sono in UTF-16 e l'emoji richiede una coppia di unità (*surrogate pair*). Lo spread `[...t]` conta invece i code point.

### Manipolazione di bit

<p class="esercizio"><span class="lang">C</span><span class="liv">◆◆</span> Scrivi le funzioni per contare i bit a 1 di un intero, verificare se è una potenza di 2 e scambiare due variabili con lo XOR.</p>

```c
#include <stdbool.h>
#include <stdint.h>

int conta_bit(uint32_t x) {        /* algoritmo di Kernighan */
    int n = 0;
    while (x) { x &= x - 1; n++; }   /* x & (x-1) spegne il bit a 1 più basso */
    return n;
}

bool potenza_di_due(uint32_t x) {
    return x != 0 && (x & (x - 1)) == 0;
}

void scambia(uint32_t *a, uint32_t *b) {   /* solo se a e b sono variabili diverse */
    if (a == b) return;
    *a ^= *b; *b ^= *a; *a ^= *b;
}
```

Il trucco `x & (x − 1)` funziona perché sottrarre 1 inverte tutti i bit dal meno significativo fino al primo 1 compreso. Sono idiomi frequenti nei colloqui tecnici e nella programmazione embedded.

### Base64 e hash dal terminale

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆</span> Codifica e decodifica in Base64 un file, calcola il suo hash e mostra i primi byte in esadecimale.</p>

```bash
#!/usr/bin/env bash
set -euo pipefail
file="${1:?Uso: $0 <file>}"

base64 "$file" > "$file.b64"            # codifica
base64 -d "$file.b64" | cmp - "$file"   # decodifica e verifica che sia identico
sha256sum "$file"                       # impronta del file
xxd -l 32 "$file"                       # primi 32 byte in esadecimale e ASCII
```

<p class="esercizio"><span class="lang">PowerShell</span><span class="liv">◆</span> Fai lo stesso su Windows.</p>

```powershell
$bytes = [IO.File]::ReadAllBytes("C:\dati\report.pdf")
$b64 = [Convert]::ToBase64String($bytes)
[IO.File]::WriteAllText("C:\dati\report.b64", $b64)
Get-FileHash C:\dati\report.pdf -Algorithm SHA256
Format-Hex C:\dati\report.pdf | Select-Object -First 2
```

### Il codice di Hamming

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆◆</span> Implementa codifica e correzione del codice di Hamming (7,4).</p>

```python
def hamming_codifica(d: list[int]) -> list[int]:
    d1, d2, d3, d4 = d
    p1 = d1 ^ d2 ^ d4          # posizioni 3, 5, 7
    p2 = d1 ^ d3 ^ d4          # posizioni 3, 6, 7
    p4 = d2 ^ d3 ^ d4          # posizioni 5, 6, 7
    return [p1, p2, d1, p4, d2, d3, d4]

def hamming_correggi(c: list[int]) -> tuple[list[int], int]:
    s1 = c[0] ^ c[2] ^ c[4] ^ c[6]
    s2 = c[1] ^ c[2] ^ c[5] ^ c[6]
    s4 = c[3] ^ c[4] ^ c[5] ^ c[6]
    # sindrome: posizione dell'errore (0 = nessuno)
    pos = s1 + 2 * s2 + 4 * s4
    if pos:
        c = c.copy(); c[pos - 1] ^= 1
    return [c[2], c[4], c[5], c[6]], pos

parola = hamming_codifica([1, 0, 1, 1])      # [0, 1, 1, 0, 0, 1, 1]
parola[4] ^= 1                                # errore in posizione 5
print(hamming_correggi(parola))               # ([1, 0, 1, 1], 5)
```

## !Progetto del capitolo

!!! progetto "Progetto: simulatore di una CPU didattica"
    **Obiettivo.** Realizzare in Python (o in un altro linguaggio a scelta) il simulatore di un processore giocattolo con 4 registri, 256 byte di memoria e un piccolo set di istruzioni, capace di eseguire programmi scritti in un assembly semplificato.

    **Specifica minima.**

    1. Registri R0–R3 da 8 bit, Program Counter, flag Z (zero) e C (carry).
    2. Istruzioni: `LOAD Rx, valore`, `LOAD Rx, [indirizzo]`, `STORE Rx, [indirizzo]`, `ADD Rx, Ry`, `SUB Rx, Ry`, `AND`, `OR`, `XOR`, `JMP etichetta`, `JZ etichetta`, `JNZ etichetta`, `OUT Rx`, `HALT`.
    3. Un assemblatore che legge un file di testo, risolve le etichette e produce il codice macchina (un byte di opcode e uno o due byte di operandi).
    4. Il ciclo fetch-decode-execute, con la possibilità di eseguire passo passo mostrando registri e flag.

    **Estensioni.** Aggiungere uno stack con `PUSH`, `POP`, `CALL` e `RET`; contare i cicli eseguiti; simulare una piccola cache a mappatura diretta e misurarne il tasso di hit; scrivere un programma che calcoli i primi numeri di Fibonacci.

    **Collegamento con la sicurezza.** Che cosa succede se un programma scrive nella zona di memoria che contiene il codice? Prova a farlo: è l'idea alla base del codice auto-modificante e degli attacchi che iniettano istruzioni nella memoria. Aggiungi poi un bit "solo lettura" alle pagine di codice, come fa il bit NX nei processori reali.

    **Valutazione suggerita.** Correttezza (40%), qualità del codice e test (25%), estensioni (20%), documentazione e presentazione orale (15%).

Un possibile punto di partenza per il ciclo principale:

```python
from dataclasses import dataclass, field

@dataclass
class CPU:
    reg: list[int] = field(default_factory=lambda: [0] * 4)
    mem: bytearray = field(default_factory=lambda: bytearray(256))
    pc: int = 0
    z: bool = False
    c: bool = False
    attiva: bool = True

    def passo(self) -> None:
        op = self.mem[self.pc]                       # fetch
        a, b = self.mem[(self.pc + 1) % 256], self.mem[(self.pc + 2) % 256]
        self.pc = (self.pc + 3) % 256                # istruzioni a lunghezza fissa
        match op:                                    # decode + execute
            case 0x01: self.reg[a] = b                         # LOAD Rx, valore
            case 0x02: self.reg[a] = self.mem[b]               # LOAD Rx, [ind]
            case 0x03: self.mem[b] = self.reg[a]               # STORE Rx, [ind]
            case 0x10: self._alu(a, self.reg[a] + self.reg[b]) # ADD
            case 0x11: self._alu(a, self.reg[a] - self.reg[b]) # SUB
            case 0x20: self.pc = a                             # JMP
            case 0x21: self.pc = a if self.z else self.pc      # JZ
            case 0x30: print(self.reg[a])                      # OUT
            case 0xFF: self.attiva = False                     # HALT
            case _: raise RuntimeError(f"opcode non valido {op:#04x}")

    def _alu(self, r: int, risultato: int) -> None:
        self.c = not 0 <= risultato <= 255
        self.reg[r] = risultato & 0xFF               # tronca a 8 bit
        self.z = self.reg[r] == 0
```

## !Soluzioni degli esercizi di teoria

1. 45 = 10 1101<sub>2</sub> = 0x2D; 200 = 1100 1000<sub>2</sub> = 0xC8; 1023 = 11 1111 1111<sub>2</sub> = 0x3FF.
2. 0x7F = 127; 0xFF = 255; 0x100 = 256; 1010 1010<sub>2</sub> = 170.
3. −1 = 1111 1111; −100 = 1001 1100; −128 = 1000 0000.
4. 120 + 15 = 135 supera +127. Il risultato 1000 0111 letto con segno vale −121: è sbagliato. Si attiva il flag di overflow (OF); il carry resta a 0 perché come numeri senza segno 135 è rappresentabile.
5. 10,75 = 1010,11<sub>2</sub> = 1,01011 × 2³. Segno 0, esponente 3 + 127 = 130 = 1000 0010, mantissa 01011 seguita da zeri: 0 10000010 01011000… = **0x412C0000**.
6. 7 byte in UTF-8 (la "é" ne occupa 2) e 24 byte in UTF-32.
7. "Sicurezza!".
8. 48.000 × 24 × 2 = 2.304.000 bit/s = 288.000 byte/s; per 180 secondi sono 51.840.000 byte, circa 51,8 MB (49,4 MiB).
9. Dati d1 d2 d3 d4 = 1 1 0 1. p1 = d1 ⊕ d2 ⊕ d4 = 1, p2 = d1 ⊕ d3 ⊕ d4 = 0, p4 = d2 ⊕ d3 ⊕ d4 = 0: parola 1010101. Invertendo la posizione 6 si riceve 1010111. Controlli: s1 (posizioni 1, 3, 5, 7) = 0, s2 (2, 3, 6, 7) = 1, s4 (4, 5, 6, 7) = 1: sindrome 110<sub>2</sub> = 6, l'errore è in posizione 6.
10. Vale 1 solo quando A e B sono diversi: è lo XOR.
11. AMAT = 2 + 0,04 × 80 = 5,2 ns.
12. Con 4 core: 1 / (0,25 + 0,75/4) ≈ 2,29. Con infiniti core: 1 / 0,25 = 4.
13. Offset: 64 byte → 6 bit. Insiemi: 32 KiB / (64 × 8) = 64 → 6 bit di indice. Tag: 48 − 6 − 6 = 36 bit.
14. Il RAID replica immediatamente ogni modifica, anche le cancellazioni o la cifratura di un ransomware, e non protegge da furto, incendio o guasto dell'intero sistema. Il backup conserva copie storiche separate e, se offline o immutabili, non raggiungibili dall'attaccante.
15. Risposta libera. Deve contenere: esecuzione speculativa di istruzioni che leggono dati non autorizzati, risultati annullati ma tracce rimaste nella cache, misura dei tempi di accesso per ricostruire il dato.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 14 ore, in quattro blocchi: storia e rappresentazione dell'informazione (5 ore), codici di errore e logica (3 ore), architettura e memoria (4 ore), laboratorio (2 ore più il progetto a casa).
    - **Attività pratica**: con un simulatore di circuiti logici gratuito (ad esempio Logisim Evolution) gli studenti costruiscono un sommatore a 4 bit partendo dalle porte.
    - **Collegamento con la realtà**: chiedi di leggere con `lscpu` (Linux) o Gestione attività (Windows) dimensioni delle cache, numero di core e frequenza del proprio computer, e di confrontarli tra compagni.
    - **Errori comuni**: confondere bit e byte nelle velocità di rete; pensare che Base64 protegga i dati; credere che più GHz significhi sempre più velocità; confondere overflow e carry.
    - **Verifica**: gli esercizi 1–5 e 10–13 sono adatti a una verifica scritta; 14 e 15 a un'interrogazione orale. Il progetto può essere svolto a gruppi di tre, con presentazione finale.

## !Letture consigliate

- D. A. Patterson, J. L. Hennessy, *Computer Organization and Design: The Hardware/Software Interface*, edizione RISC-V, Morgan Kaufmann. Il riferimento classico per architettura, pipeline e gerarchia di memoria.
- R. E. Bryant, D. R. O'Hallaron, *Computer Systems: A Programmer's Perspective*, 3ª edizione, Pearson. Dati, assembly e memoria visti dal programmatore.
- A. S. Tanenbaum, T. Austin, *Structured Computer Organization*, 6ª edizione, Pearson. Un'introduzione chiara ai livelli della macchina, dalla logica digitale al sistema operativo.
- C. Petzold, *Code: The Hidden Language of Computer Hardware and Software*, 2ª edizione, Microsoft Press. Divulgativo, adatto alle superiori.
- S. Harris, D. Harris, *Digital Design and Computer Architecture*, edizione RISC-V, Morgan Kaufmann. Dalla logica digitale al progetto di un processore completo.

