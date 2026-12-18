<p class="lead">Fotografie, musica, film, videochiamate, videogiochi: la maggior parte dei dati che attraversano Internet non è testo, ma immagini, suoni e video. Rappresentarli con i numeri richiede di trasformare grandezze continue, come la luce e la pressione dell'aria, in sequenze finite di bit, e di comprimerle in modo che occupino una frazione dello spazio originale senza che occhi e orecchie se ne accorgano. Questo capitolo spiega come si rappresentano immagini, colori, suoni e video, come funzionano gli algoritmi di compressione che usiamo ogni giorno, da JPEG ad AV1, e come le schede grafiche disegnano mondi tridimensionali sessanta volte al secondo. Riprende la teoria del campionamento e della quantizzazione del capitolo 1 e la applica a casi concreti. Anche qui la sicurezza ha un ruolo: i file multimediali possono nascondere messaggi e rivelare dove è stata scattata una foto, e i programmi che li decodificano sono stati tra i bersagli preferiti degli attacchi più sofisticati.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - distinguere la grafica raster da quella vettoriale e calcolare la dimensione di un'immagine;
    - descrivere i modelli di colore RGB, CMYK, HSV e YCbCr e il ruolo della correzione gamma;
    - spiegare la compressione senza perdita e con perdita, e le fasi della codifica JPEG;
    - applicare filtri di convoluzione alle immagini e descrivere la pipeline di una scheda grafica;
    - applicare il teorema del campionamento, riconoscere l'aliasing e calcolare il rapporto segnale/rumore di quantizzazione;
    - spiegare i principi della compressione audio percettiva e della compressione video con predizione tra fotogrammi;
    - distinguere codec e contenitori, e usare FFmpeg per convertire e analizzare i file;
    - riconoscere i rischi di sicurezza dei file multimediali: metadati, steganografia, vulnerabilità dei decodificatori, contenuti sintetici.

## Le immagini digitali

### Raster e vettoriale

Un'immagine **raster** (o *bitmap*) è una griglia di **pixel**, ciascuno con il proprio colore. La **risoluzione** è il numero di pixel, per esempio 1920 × 1080 per un'immagine Full HD (circa 2,1 milioni di pixel) o 4000 × 3000 per una foto da 12 megapixel; la **densità**, in punti per pollice (dpi o ppi), lega i pixel alle dimensioni fisiche, ed è importante per la stampa: una foto stampata a 300 dpi su un foglio di 15 × 10 cm richiede circa 1770 × 1180 pixel. La dimensione non compressa si calcola moltiplicando il numero di pixel per i bit di ogni pixel: una foto da 12 megapixel con 24 bit per pixel occupa 36 MB.

Un'immagine **vettoriale** descrive invece forme geometriche (linee, curve, poligoni, testo) con le loro coordinate e i loro attributi, come fanno il formato **SVG** (capitolo 17), il PDF e i caratteri tipografici. Si può ingrandire all'infinito senza perdere qualità e occupa poco spazio per disegni, loghi, schemi e grafici, ma non è adatta a rappresentare fotografie. Tutte le figure di questo libro sono vettoriali, salvo quelle che mostrano immagini fotografiche.

<figure>
<img src="fig/c25_raster.svg" alt="">
<figcaption>Figura – Lo stesso cerchio come immagine raster a due risoluzioni e come forma vettoriale: il raster mostra i pixel quando viene ingrandito, mentre la descrizione vettoriale viene ridisegnata nitida a qualsiasi scala.</figcaption>
</figure>

### Il colore

L'occhio umano percepisce il colore con tre tipi di coni, sensibili a lunghezze d'onda corte, medie e lunghe; per questo tre valori bastano a riprodurre quasi tutti i colori percepibili. Il modello **RGB** è **additivo**: si parte dal nero e si sommano luce rossa, verde e blu; è il modello degli schermi, in cui ogni pixel è fatto di tre sottopixel. Con 8 bit per canale (24 bit per pixel) si ottengono 2<sup>24</sup>, circa 16,7 milioni di colori, e un colore si scrive spesso in esadecimale, come `#2F5F86`. Il modello **CMYK** è **sottrattivo**: si parte dal bianco della carta e gli inchiostri ciano, magenta e giallo assorbono parte della luce; il nero (K) si aggiunge perché la somma dei tre inchiostri dà un marrone scuro e consuma molto inchiostro. Per scegliere i colori in modo intuitivo si usa il modello **HSV**, con tinta, saturazione e luminosità.

<figure>
<img src="fig/c25_colori.svg" alt="">
<figcaption>Figura – La sintesi additiva della luce (rosso, verde e blu si sommano fino al bianco) e quella sottrattiva degli inchiostri (ciano, magenta e giallo sottraggono luce fino al nero).</figcaption>
</figure>

Due dettagli tecnici hanno grandi conseguenze. Il primo è lo **spazio colore**: un valore RGB indica un colore preciso solo rispetto a uno standard, e il più diffuso è **sRGB**, mentre gli schermi e le fotocamere più recenti usano spazi più ampi come Display P3; per questo un'immagine può apparire diversa su schermi diversi, e chi lavora nella grafica calibra i monitor. Il secondo è la **correzione gamma**: la percezione della luminosità non è lineare, e l'occhio distingue molto meglio le differenze tra toni scuri che tra toni chiari. I valori RGB memorizzati non sono quindi proporzionali alla luce, ma seguono una curva di potenza (con esponente circa 2,2) che dedica più livelli ai toni scuri. I calcoli fisici sulla luce, come le sfumature e le miscele di colori, andrebbero fatti sui valori lineari. Le immagini **HDR** (*High Dynamic Range*) usano 10 o 12 bit per canale e curve diverse per rappresentare una gamma di luminosità molto più ampia.

### Compressione senza perdita e con perdita

Le immagini non compresse sono enormi, e la compressione è indispensabile. Esistono due famiglie. La **compressione senza perdita** (*lossless*) permette di ricostruire esattamente i dati originali, sfruttando le ridondanze: lunghe sequenze di pixel uguali (codifica **RLE**), sequenze già incontrate (algoritmo LZ77), simboli più frequenti di altri (codifica di **Huffman**, capitolo 4). Il formato **PNG** applica a ogni riga un filtro che predice ogni pixel dai vicini e comprime le differenze con DEFLATE, la stessa combinazione di LZ77 e Huffman dei file ZIP; è ideale per schermate, disegni e immagini con testo. Il **GIF**, del 1987, è limitato a 256 colori, ma sopravvive per le piccole animazioni.

La **compressione con perdita** (*lossy*) rinuncia a ricostruire i dati esatti e scarta le informazioni che l'occhio nota di meno, ottenendo rapporti di compressione di dieci o venti volte con differenze quasi invisibili. Lo standard **JPEG**, del 1992, è ancora il formato più diffuso per le fotografie, e le sue idee sono alla base anche della compressione video.

<figure>
<img src="fig/c25_jpeg.svg" alt="">
<figcaption>Figura – Le fasi della codifica JPEG: conversione del colore, sottocampionamento della crominanza, trasformata coseno discreta su blocchi di 8 × 8 pixel, quantizzazione e codifica entropica dei coefficienti.</figcaption>
</figure>

1. L'immagine passa da RGB a **YCbCr**: una componente di **luminanza** (Y, la luminosità) e due di **crominanza** (Cb e Cr, il colore). L'occhio è molto più sensibile ai dettagli di luminosità che a quelli di colore.
2. Per questo le due crominanze vengono **sottocampionate**, di solito tenendone un valore ogni quattro pixel (lo schema 4:2:0): metà dei dati sparisce quasi senza differenze visibili.
3. Ogni componente è divisa in blocchi di 8 × 8 pixel, e a ogni blocco si applica la **trasformata coseno discreta** (DCT), che rappresenta il blocco come somma di 64 "onde" di frequenza crescente. Nelle fotografie quasi tutta l'energia si concentra nelle basse frequenze, cioè nelle variazioni graduali.
4. La **quantizzazione** divide ogni coefficiente per un valore di una tabella, più grande per le alte frequenze, e arrotonda all'intero: molti coefficienti diventano zero. È qui che si perde informazione, e il parametro di **qualità** scala la tabella.
5. I coefficienti si leggono a **zig-zag**, dalle basse alle alte frequenze, così che gli zeri finiscano in fondo; le sequenze di zeri e i valori rimanenti si codificano con RLE e Huffman.

A qualità basse compaiono gli **artefatti** tipici: blocchi visibili, aloni intorno ai bordi netti, colori impastati. JPEG è quindi adatto alle fotografie, non alle schermate e ai disegni con linee nette, che si comprimono meglio con PNG. Formati più recenti come **WebP**, **AVIF** (basato sul codec video AV1) e JPEG XL ottengono la stessa qualità con file più piccoli del 25–50%, e supportano trasparenza e HDR. Il primo laboratorio implementa la DCT e la quantizzazione e confronta il risultato con un vero codificatore JPEG.

<figure>
<img src="fig/c25_qualita.svg" alt="">
<figcaption>Figura – Un particolare della fotografia di prova del laboratorio compresso in JPEG a qualità decrescente: a qualità 5 il file occupa meno di un trentesimo dell'originale, ma i blocchi di 8 × 8 pixel diventano evidenti nelle zone uniformi del cielo.</figcaption>
</figure>

### Elaborare le immagini

Molte operazioni sulle immagini sono **convoluzioni**: ogni pixel del risultato è una somma pesata dei pixel vicini, con i pesi dati da una piccola matrice chiamata **nucleo** (*kernel*). Un nucleo con tutti i valori uguali produce una **sfocatura**; un nucleo gaussiano la rende più naturale; un nucleo che sottrae i vicini dal centro aumenta la **nitidezza**; i nuclei di **Sobel** calcolano le differenze orizzontali e verticali e mettono in evidenza i **bordi**. Sono le stesse operazioni che le reti convoluzionali del capitolo 24 imparano da sole. Altre operazioni lavorano sull'**istogramma** dei livelli di grigio, per esempio per aumentare il contrasto ridistribuendo i valori. In Python si usano Pillow per le operazioni di base, **OpenCV** per la visione artificiale (rilevamento di volti e oggetti, calibrazione delle fotocamere, analisi del movimento) e scikit-image per l'elaborazione scientifica.

```python
import numpy as np
from scipy.ndimage import convolve

sobel_x = np.array([[-1, 0, 1], [-2, 0, 2], [-1, 0, 1]])   # differenze orizzontali
bordi_x = convolve(img.astype(float), sobel_x)
bordi_y = convolve(img.astype(float), sobel_x.T)
bordi = np.hypot(bordi_x, bordi_y)                          # intensità del bordo
```

### La grafica tridimensionale

Un videogioco o un programma di progettazione rappresenta gli oggetti con **maglie di triangoli** (*mesh*), ciascuno definito dai suoi tre **vertici** con coordinate, normali e coordinate di **texture** (le immagini "incollate" sulla superficie). Disegnarli sullo schermo richiede una sequenza di trasformazioni, la **pipeline grafica**, eseguita dalla **GPU** per milioni di triangoli e di pixel a ogni fotogramma.

<figure>
<img src="fig/c25_pipeline3d.svg" alt="">
<figcaption>Figura – La pipeline grafica a rasterizzazione: i vertici vengono trasformati fino alle coordinate dello schermo, i triangoli vengono convertiti in frammenti di pixel, colorati e illuminati, e il test di profondità conserva per ogni pixel solo la superficie più vicina.</figcaption>
</figure>

I vertici passano dalle coordinate del modello a quelle del mondo, poi a quelle della telecamera, e infine sono **proiettati** sul piano dello schermo con la prospettiva; ogni passaggio è una moltiplicazione per una **matrice** 4 × 4 in coordinate omogenee, che permette di esprimere con la stessa operazione rotazioni, traslazioni, scale e proiezione (capitolo 3). La **rasterizzazione** determina quali pixel sono coperti da ogni triangolo, e per ognuno si calcola il colore, tenendo conto della texture e delle luci. Lo **z-buffer** memorizza per ogni pixel la distanza della superficie già disegnata, e un nuovo frammento viene scartato se è più lontano: così gli oggetti si coprono correttamente in qualunque ordine siano disegnati. Le fasi programmabili sono gli **shader**, piccoli programmi scritti in linguaggi come GLSL e HLSL ed eseguiti in parallelo da migliaia di nuclei della GPU; le API che li controllano sono OpenGL e il più moderno **Vulkan**, Direct3D su Windows, Metal sui sistemi Apple e **WebGPU** nei browser.

La rasterizzazione è veloce ma approssima la luce. Il **ray tracing** segue invece il percorso dei raggi di luce dalla telecamera verso la scena, calcolando riflessioni, rifrazioni e ombre in modo fisicamente corretto; usato da decenni nel cinema d'animazione, con tempi di calcolo di ore per fotogramma, è diventato possibile in tempo reale dal 2018 grazie a unità dedicate nelle GPU, combinato con reti neurali che eliminano il rumore e aumentano la risoluzione. Proprio la capacità delle GPU di eseguire in parallelo moltissimi calcoli semplici le ha rese lo strumento principale dell'addestramento delle reti neurali.

## L'audio digitale

### Dal suono ai numeri

Il suono è una variazione della pressione dell'aria che si propaga come un'onda. La sua **frequenza**, misurata in hertz, determina l'altezza percepita: l'orecchio umano sente all'incirca da 20 Hz a 20 kHz, con il limite superiore che scende con l'età. L'**ampiezza** determina il volume, e si esprime in **decibel**, una scala logaritmica: ogni 6 dB in più l'ampiezza raddoppia, ogni 20 dB si moltiplica per dieci. Un microfono trasforma la pressione in una tensione elettrica, e un convertitore analogico-digitale la trasforma in numeri con due operazioni: il **campionamento**, che misura il segnale a intervalli regolari, e la **quantizzazione**, che arrotonda ogni misura al livello più vicino tra quelli disponibili. Il risultato si chiama **PCM** (*Pulse Code Modulation*).

<figure>
<img src="fig/c25_campionamento.svg" alt="">
<figcaption>Figura – A sinistra, una sinusoide campionata e quantizzata con soli 3 bit: il segnale ricostruito è una scala che approssima la curva. A destra, l'aliasing: campionato a 8 kHz, un tono di 5 kHz produce esattamente gli stessi campioni di un tono di 3 kHz, e non si può più distinguere da questo.</figcaption>
</figure>

Il **teorema del campionamento** di Nyquist e Shannon afferma che un segnale che contiene solo frequenze inferiori a *B* si può ricostruire esattamente dai suoi campioni se la frequenza di campionamento supera 2*B*. Le frequenze superiori alla metà della frequenza di campionamento (la **frequenza di Nyquist**) non spariscono: si "ripiegano" e compaiono come frequenze più basse inesistenti nel segnale originale, un fenomeno chiamato **aliasing**. Per questo, prima del campionamento, un **filtro passa-basso** elimina le frequenze troppo alte. Il CD audio campiona a **44,1 kHz**, appena più del doppio del limite dell'udito, lasciando lo spazio per il filtro; l'audio professionale e quello dei video usano 48 kHz, la telefonia tradizionale 8 kHz, sufficienti per capire la voce.

Il numero di bit per campione, la **profondità di bit**, fissa il numero di livelli e quindi l'errore di quantizzazione, che si percepisce come un rumore di fondo. Ogni bit in più dimezza l'errore e migliora il **rapporto segnale/rumore** di circa 6 dB: per un segnale sinusoidale a pieno volume vale circa 6,02·*N* + 1,76 dB. Con i 16 bit del CD si arriva a circa 98 dB, più della differenza tra una stanza silenziosa e la soglia del dolore; nella registrazione e nel missaggio si usano 24 bit, o numeri in virgola mobile, per avere margine nelle elaborazioni. Prima di ridurre i bit si aggiunge un piccolo rumore casuale, il **dithering**, che trasforma l'errore di quantizzazione, correlato con il segnale e quindi sgradevole, in un fruscio uniforme meno percepibile. Il flusso del CD vale 44 100 × 16 × 2 canali ≈ 1411 kbit/s, circa 10 MB al minuto, e si memorizza tipicamente in file **WAV** o AIFF, che aggiungono ai campioni una breve intestazione.

### Frequenze, filtri e compressione

Ogni segnale si può scomporre in una somma di sinusoidi di frequenze diverse: è il risultato della **trasformata di Fourier**. La sua versione per i segnali campionati si calcola con la **FFT** (*Fast Fourier Transform*), che riduce il costo da *n*² a *n* log *n* operazioni e permette di calcolare lo **spettro** di un segnale in tempo reale. Lo spettro è alla base degli equalizzatori, che alzano o abbassano bande di frequenza, dei filtri che eliminano un ronzio a 50 Hz, del riconoscimento vocale e degli spettrogrammi che mostrano come cambiano le frequenze nel tempo. Un'applicazione nota è il riconoscimento dei brani di Shazam, che confronta le "impronte" dei picchi dello spettrogramma con un archivio di milioni di canzoni.

Anche l'audio si comprime senza perdita, con formati come **FLAC** e ALAC, che riducono i file circa alla metà prevedendo ogni campione dai precedenti e codificando l'errore di previsione. La compressione **percettiva** dei formati **MP3** (1993), **AAC** e **Opus** arriva invece a un decimo della dimensione originale sfruttando i limiti dell'udito, descritti dalla **psicoacustica**.

- La **soglia di udibilità** dipende dalla frequenza: l'orecchio è molto sensibile tra 2 e 5 kHz e poco alle frequenze molto basse e molto alte.
- Il **mascheramento in frequenza**: un suono forte rende inudibili i suoni più deboli di frequenza vicina.
- Il **mascheramento temporale**: un suono forte copre anche i suoni deboli che lo seguono, e in misura minore quelli che lo precedono, per alcuni millisecondi.

Il codificatore divide il segnale in bande di frequenza con una trasformata (la MDCT, parente della DCT di JPEG), calcola con un modello psicoacustico quanto rumore ogni banda può tollerare senza che si senta, e quantizza ogni banda con il minimo numero di bit compatibile con quella soglia. Un MP3 a 128 kbit/s occupa circa un undicesimo del CD; AAC, usato da YouTube e da Apple, ottiene la stessa qualità con meno bit; **Opus**, standard aperto del 2012, è il codec di WebRTC e delle videochiamate, eccellente sia per la voce sia per la musica, con un ritardo di pochi millisecondi. Nelle comunicazioni in tempo reale, infatti, conta anche la **latenza**: oltre i 150 millisecondi circa una conversazione diventa faticosa, e i codec per la voce lavorano su blocchi di 10–20 millisecondi.

!!! esperienza "Dall'esperienza"
    Per la tesi di laurea in Ingegneria del Suono ho costruito un sistema basato su OSC (Open Sound Control), un protocollo che trasporta messaggi di controllo in rete, di solito su UDP. Su Max 8 ho programmato da zero un effetto e un mixer che comunicavano con Ableton Live 11, e tramite OSC gli stessi dati pilotavano anche una grafica in TouchDesigner che reagiva al suono in tempo reale. Audio, programmazione e reti, tutti nello stesso progetto.


## Il video digitale

### Fotogrammi e flussi

Un video è una sequenza di immagini, i **fotogrammi**, mostrate abbastanza velocemente da dare l'impressione del movimento: 24 al secondo nel cinema, 25 o 50 nella televisione europea, 30 o 60 nei contenuti per il web e nei videogiochi, fino a 120 e oltre negli schermi più fluidi. Le risoluzioni più comuni sono Full HD (1920 × 1080) e 4K UHD (3840 × 2160). Il calcolo mostra perché la compressione è indispensabile: un video Full HD a 30 fotogrammi al secondo, con il colore già sottocampionato in 4:2:0 (12 bit per pixel), richiede 1920 × 1080 × 12 × 30 ≈ 746 Mbit/s, mentre uno streaming di buona qualità usa 5–8 Mbit/s, un rapporto di circa cento a uno.

### La compressione video

I fotogrammi successivi di un video sono quasi uguali, e i codec video sfruttano questa **ridondanza temporale** oltre a quella spaziale delle singole immagini.

<figure>
<img src="fig/c25_gop.svg" alt="">
<figcaption>Figura – Un gruppo di immagini (GOP): i fotogrammi I sono codificati per intero, i P sono previsti da un fotogramma precedente, i B da un fotogramma precedente e da uno successivo. Le frecce indicano la catena di riferimenti tra i fotogrammi P.</figcaption>
</figure>

- I fotogrammi **I** (*intra*) sono codificati come immagini indipendenti, con tecniche simili a JPEG; sono grandi, ma un decodificatore può iniziare da essi, e per questo compaiono a intervalli regolari, di solito ogni pochi secondi, per permettere di spostarsi nel video.
- I fotogrammi **P** (*predicted*) sono descritti a partire da un fotogramma precedente: il codificatore divide l'immagine in blocchi e cerca per ciascuno, nel fotogramma di riferimento, la zona più simile, memorizzando solo il **vettore di movimento** e la differenza residua. È la **compensazione del movimento**.
- I fotogrammi **B** (*bidirectional*) si prevedono sia da un fotogramma precedente sia da uno successivo, e sono i più piccoli; richiedono però di codificare i fotogrammi in un ordine diverso da quello di visualizzazione.

Gli standard si sono succeduti con un guadagno di circa il 30–50% a ogni generazione: **H.264** (AVC, 2003), ancora oggi il più compatibile; **H.265** (HEVC, 2013), usato per il 4K e la televisione, ma frenato da licenze complicate; **VP9** di Google e **AV1** (2018) dell'Alliance for Open Media, un codec senza diritti di licenza usato da YouTube, Netflix e dalle videochiamate; e il più recente **H.266** (VVC). Codificare richiede molto più calcolo che decodificare, e i codificatori offrono dei *preset* che scambiano velocità e efficienza; le GPU e i processori dei telefoni contengono circuiti dedicati per codificare e decodificare in tempo reale con un consumo minimo.

Un **codec** (H.264, AAC) definisce come si comprime un flusso; un **contenitore** (MP4, MKV, WebM, MOV) definisce come si mettono insieme in un unico file i flussi video, audio e dei sottotitoli, con i tempi di sincronizzazione e i metadati. Lo **streaming adattivo**, con i protocolli **HLS** e **MPEG-DASH**, divide il video in segmenti di pochi secondi codificati a più qualità: il lettore misura la banda disponibile e sceglie segmento per segmento la qualità migliore, ed è per questo che un video sul telefono diventa sfocato per qualche secondo quando la connessione peggiora. Lo strumento universale per lavorare con audio e video è **FFmpeg**, una raccolta di librerie e un programma da riga di comando che legge, converte e analizza praticamente qualsiasi formato.

```bash
ffprobe -v error -show_format -show_streams video.mp4      # codec, durata, flussi
ffmpeg -i video.mov -c:v libx264 -crf 23 -preset medium -c:a aac -b:a 128k video.mp4
ffmpeg -i video.mp4 -vf scale=-2:720 -c:a copy video_720p.mp4  # ridimensiona a 720p
ffmpeg -i lezione.mp4 -vn -c:a libopus -b:a 48k lezione.opus   # estrae solo l'audio
ffmpeg -ss 00:01:30 -i video.mp4 -frames:v 1 copertina.png     # un fotogramma a 1:30
```

Il parametro **CRF** (*Constant Rate Factor*) chiede al codificatore una qualità costante invece di una velocità di trasmissione costante, lasciando variare i bit secondo la complessità della scena; per H.264 il valore 23 è quello predefinito, 18 è quasi indistinguibile dall'originale, e ogni 6 punti in più dimezzano circa la dimensione.

## Multimedia e sicurezza

### Metadati e steganografia

Le foto scattate con un telefono contengono metadati **EXIF**: marca e modello del dispositivo, data e ora, impostazioni dello scatto e, se la localizzazione è attiva, le **coordinate GPS**. Pubblicare una foto con i metadati può rivelare l'indirizzo di casa o gli spostamenti di una persona, ed è una fonte classica dell'OSINT (capitolo 32): nel 2012 la posizione del fondatore di una società di antivirus, ricercato e in fuga, fu rivelata dai metadati di una foto pubblicata da un giornalista che lo intervistava. Molti social network rimuovono i metadati al caricamento, ma i file inviati come documenti nelle app di messaggistica, per posta o nei servizi di condivisione li conservano. Anche i documenti d'ufficio e i PDF contengono metadati, come l'autore e la cronologia delle revisioni, che vanno ripuliti prima della pubblicazione.

La **steganografia** nasconde un messaggio dentro un altro contenuto, in modo che la sua stessa esistenza passi inosservata; la crittografia, invece, rende il messaggio illeggibile ma visibile. La tecnica più semplice sostituisce il **bit meno significativo** di ogni pixel con un bit del messaggio: il valore cambia al massimo di uno su 255, una differenza invisibile, e un'immagine a colori di un megapixel, usando i tre canali, nasconde circa 375 KB. La **steganalisi** rileva questi messaggi con metodi statistici, perché la scrittura altera le relazioni tra i valori vicini; e una ricompressione JPEG, che cambia molti bit bassi, li distrugge. Il malware usa la steganografia per nascondere codice o comandi in immagini dall'aspetto innocuo scaricate da siti legittimi, e chi sottrae dati per farli uscire senza destare sospetti. Il terzo laboratorio realizza la tecnica, la sua rilevazione e la lettura dei metadati.

<figure>
<img src="fig/c25_bitplane.svg" alt="">
<figcaption>Figura – I piani di bit di un'immagine: il bit più significativo contiene la forma, quello meno significativo sembra rumore ma conserva ancora tracce della struttura; nell'ultima immagine la metà superiore contiene un messaggio, che cancella quelle tracce.</figcaption>
</figure>

Una tecnica affine, usata a fin di bene, è il **watermarking**: un marchio robusto e invisibile inserito nelle immagini, nell'audio o nei video per dimostrarne la provenienza o individuare chi ha diffuso una copia. Le piattaforme usano anche gli **hash percettivi**, impronte che restano simili quando un'immagine viene ridimensionata o ricompressa, per riconoscere contenuti già noti, come il materiale protetto da diritto d'autore o quello illegale, senza confrontare i file bit per bit.

### I decodificatori come superficie d'attacco

I file multimediali sono formati complessi, con strutture annidate, campi di lunghezza e algoritmi di decompressione, e i programmi che li decodificano sono scritti per lo più in C e C++, per la velocità. Sono quindi un terreno ideale per le vulnerabilità di memoria del capitolo 13, e il file è un vettore d'attacco perfetto: arriva da solo con un messaggio, e viene spesso elaborato automaticamente per generare un'anteprima, senza alcuna azione dell'utente.

- Nel 2015 **Stagefright**, un insieme di vulnerabilità nella libreria multimediale di Android, permetteva di compromettere un telefono inviando un MMS con un video, elaborato appena ricevuto: circa un miliardo di dispositivi erano esposti.
- Nel 2016 **ImageTragick** colpì ImageMagick, la libreria usata da moltissimi siti per ridimensionare le immagini caricate dagli utenti: un'immagine costruita ad arte eseguiva comandi sul server.
- Nel 2023 una vulnerabilità nella libreria **libwebp** (CVE-2023-4863), scoperta perché sfruttata dalla catena di exploit *zero-click* BLASTPASS contro gli iPhone, interessava Chrome, Firefox, Android e tutte le applicazioni che includevano la libreria, a dimostrazione di quanto una singola dipendenza possa essere diffusa.

Le difese sono quelle di ogni codice esposto a dati non fidati: aggiornare rapidamente le librerie; eseguire i decodificatori in una **sandbox** con privilegi minimi, come fanno i browser e i sistemi di messaggistica (BlastDoor di iOS); sottoporli al **fuzzing** continuo (capitolo 31), come fa il progetto OSS-Fuzz di Google; e, per i nuovi componenti, usare linguaggi sicuri per la memoria come Rust. Un'applicazione web che accetta immagini dagli utenti dovrebbe ricodificarle sul server in un processo isolato, eliminando metadati e contenuti inattesi.

### Contenuti sintetici e autenticità

I modelli generativi del capitolo 24 producono immagini, voci e video sempre più difficili da distinguere da quelli reali. Rilevare un contenuto sintetico analizzandone i difetti è una corsa senza fine, perché ogni generazione di modelli corregge i difetti della precedente. L'approccio più promettente è dimostrare l'origine dei contenuti autentici: lo standard **C2PA** (*Coalition for Content Provenance and Authenticity*) definisce delle "credenziali del contenuto" firmate digitalmente (capitolo 27), che registrano il dispositivo di acquisizione e le modifiche successive, e sono supportate da alcune fotocamere, da telefoni e da programmi di elaborazione. L'AI Act europeo, come visto nel capitolo precedente, impone che i contenuti generati dall'IA siano marcati in modo leggibile dalle macchine. Nessuna di queste misure è infallibile, e la difesa più solida resta la verifica della fonte e, per le richieste importanti ricevute con una voce o un volto familiare, una conferma attraverso un canale indipendente.

## !Riepilogo

- Le immagini raster sono griglie di pixel, adatte alle fotografie; quelle vettoriali descrivono forme geometriche e si ingrandiscono senza perdita. Dimensione non compressa = pixel × bit per pixel.
- RGB è additivo (schermi), CMYK sottrattivo (stampa), HSV intuitivo, YCbCr separa luminanza e colore; i valori sono riferiti a uno spazio colore come sRGB e codificati con una curva gamma.
- La compressione senza perdita (RLE, LZ77, Huffman; PNG, FLAC) ricostruisce i dati esatti; quella con perdita (JPEG, MP3, H.264) scarta ciò che i sensi percepiscono meno.
- JPEG converte in YCbCr, sottocampiona il colore, applica la DCT su blocchi 8 × 8, quantizza e codifica con RLE e Huffman; WebP, AVIF e JPEG XL fanno meglio a parità di qualità.
- La convoluzione con piccoli nuclei realizza sfocature, nitidezza e rilevamento dei bordi; la pipeline grafica trasforma i vertici con matrici, rasterizza, colora con gli shader e usa lo z-buffer; il ray tracing simula i raggi di luce.
- Il campionamento deve superare il doppio della frequenza massima (Nyquist-Shannon), altrimenti si ha aliasing; ogni bit di quantizzazione vale circa 6 dB di rapporto segnale/rumore. Il CD usa 44,1 kHz e 16 bit.
- La FFT calcola lo spettro; la compressione audio percettiva sfrutta soglia di udibilità e mascheramento; Opus è il codec delle comunicazioni in tempo reale.
- Il video sfrutta la ridondanza tra fotogrammi con fotogrammi I, P e B e la compensazione del movimento; H.264, H.265, VP9, AV1 e VVC si succedono con guadagni del 30–50%; codec e contenitore sono cose diverse; lo streaming adattivo sceglie la qualità segmento per segmento.
- I metadati EXIF possono rivelare posizione e dispositivo; la steganografia nasconde messaggi nei bit bassi e si rileva statisticamente; i decodificatori multimediali sono una superficie d'attacco critica; C2PA e watermark aiutano a dimostrare l'autenticità dei contenuti.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Calcola la dimensione non compressa di un'immagine 3840 × 2160 a 24 bit per pixel e di un'ora di video in quel formato a 30 fotogrammi al secondo.</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Per ciascun contenuto scegli tra PNG, JPEG e SVG, motivando: la fotografia di un paesaggio, la schermata di un errore di un programma, il logo della scuola, uno schema di rete da inserire in una presentazione.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Perché uno schermo usa il modello additivo e una stampante quello sottrattivo? Perché le stampanti aggiungono l'inchiostro nero?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Che cos'è la correzione gamma e perché esiste? Che cosa succede se si fa la media di due colori sui valori sRGB invece che sui valori lineari?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Descrivi le fasi di JPEG indicando quali perdono informazione. Perché il colore viene sottocampionato e la luminanza no?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Scrivi il nucleo 3 × 3 di una sfocatura media e spiega che cosa fa un nucleo di Sobel. Che cosa hanno in comune con una rete convoluzionale?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>7.</b> A che cosa serve lo z-buffer? Perché le trasformazioni della grafica 3D usano matrici 4 × 4 invece di 3 × 3?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Un segnale contiene frequenze fino a 15 kHz. Qual è la frequenza di campionamento minima? Se lo si campiona a 20 kHz, a quale frequenza compare una componente di 12 kHz?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Calcola il rapporto segnale/rumore teorico di quantizzazione a 8, 16 e 24 bit. Perché in studio si registra a 24 bit, se il CD ne usa 16?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Spiega come un codificatore MP3 o AAC decide quanti bit assegnare a ogni banda di frequenza. Perché un file MP3 ricodificato più volte peggiora?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Descrivi i fotogrammi I, P e B. Perché, spostandosi in un video, la riproduzione a volte riparte da un punto leggermente precedente a quello scelto?</p>
<p class="esercizio"><span class="liv">◆</span> <b>12.</b> Che differenza c'è tra codec e contenitore? Fai due esempi di ciascuno.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Uno studente pubblica su un forum la foto della sua nuova bicicletta scattata davanti a casa, inviata come file originale. Quali informazioni può ricavarne un malintenzionato? Come si evita il problema?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>14.</b> Perché le librerie che decodificano immagini e video sono un bersaglio privilegiato per gli attacchi <em>zero-click</em>? Quali misure riducono il rischio in un'app di messaggistica e in un sito che accetta immagini dagli utenti?</p>

## !Laboratorio di programmazione

### Il cuore di JPEG

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Con NumPy e SciPy, dividi una fotografia in scala di grigi in blocchi 8 × 8, applica la DCT, quantizza i coefficienti con la tabella dello standard JPEG scalata secondo la qualità e ricostruisci l'immagine. Misura la frazione di coefficienti non nulli e il PSNR, e confronta con i file JPEG prodotti da Pillow e con un PNG.</p>

L'immagine di prova è la fotografia del "cameraman" inclusa in scikit-image, di 512 × 512 pixel. Il codice tratta tutti i 4096 blocchi insieme con un rimodellamento dell'array, senza cicli; la formula che trasforma la qualità in un fattore di scala è quella della libreria libjpeg, usata da quasi tutti i programmi.

```python
"""Il cuore di JPEG: trasformata coseno su blocchi 8×8 e quantizzazione."""
import io

import numpy as np
from PIL import Image
from scipy.fft import dctn, idctn
from skimage.data import camera

img = camera().astype(float)                     # 512×512 pixel, grigi da 0 a 255
# tabella di quantizzazione della luminanza dello standard JPEG (qualità 50)
Q50 = np.array([
    [16, 11, 10, 16, 24, 40, 51, 61],
    [12, 12, 14, 19, 26, 58, 60, 55],
    [14, 13, 16, 24, 40, 57, 69, 56],
    [14, 17, 22, 29, 51, 87, 80, 62],
    [18, 22, 37, 56, 68, 109, 103, 77],
    [24, 35, 55, 64, 81, 104, 113, 92],
    [49, 64, 78, 87, 103, 121, 120, 101],
    [72, 92, 95, 98, 112, 100, 103, 99],
])


def psnr(a, b):
    """Rapporto segnale/rumore di picco in decibel: più alto, più fedele."""
    return 10 * np.log10(255 ** 2 / np.mean((a - b) ** 2))


def comprimi(img, qualita):
    scala = 5000 / qualita if qualita < 50 else 200 - 2 * qualita   # come libjpeg
    Q = np.clip(np.floor((Q50 * scala + 50) / 100), 1, 255)
    blocchi = img.reshape(64, 8, 64, 8).transpose(0, 2, 1, 3) - 128
    coeff = dctn(blocchi, axes=(2, 3), norm="ortho")       # frequenze di ogni blocco
    quant = np.round(coeff / Q)                            # qui si perde informazione
    ricostr = idctn(quant * Q, axes=(2, 3), norm="ortho") + 128
    ricostr = np.clip(ricostr, 0, 255).transpose(0, 2, 1, 3).reshape(512, 512)
    return (quant != 0).mean(), ricostr


print("qualità  coeff. non nulli  PSNR    | JPEG vero (Pillow)")
for q in (90, 50, 20, 5):
    nonzero, ricostr = comprimi(img, q)
    buf = io.BytesIO()
    Image.fromarray(img.astype(np.uint8)).save(buf, "JPEG", quality=q)
    vero = np.asarray(Image.open(buf), dtype=float)
    print(f"{q:>7}  {nonzero:>16.1%}  {psnr(img, ricostr):5.1f} dB | "
          f"{buf.tell() / 1024:6.1f} KiB, {psnr(img, vero):5.1f} dB")

buf = io.BytesIO()
Image.fromarray(img.astype(np.uint8)).save(buf, "PNG", optimize=True)
print(f"originale: {img.size / 1024:.0f} KiB non compressi, "
      f"PNG senza perdita {buf.tell() / 1024:.1f} KiB")
```

```text
qualità  coeff. non nulli  PSNR    | JPEG vero (Pillow)
     90             31.3%   40.4 dB |   58.0 KiB,  40.3 dB
     50             12.0%   32.6 dB |   21.5 KiB,  32.6 dB
     20              6.4%   30.2 dB |   11.7 KiB,  30.2 dB
      5              2.4%   26.3 dB |    5.0 KiB,  26.3 dB
originale: 256 KiB non compressi, PNG senza perdita 136.2 KiB
```

La ricostruzione fatta a mano ha lo stesso PSNR di un vero codificatore JPEG, a meno di un decimo di decibel: le altre fasi (zig-zag, RLE, Huffman) sono senza perdita e non cambiano l'immagine, ma solo la dimensione del file. A qualità 50 resta diverso da zero un coefficiente su otto, e il file è un dodicesimo dell'originale; a qualità 5 i coefficienti non nulli sono il 2,4% e i blocchi diventano visibili, come nella figura del paragrafo sulla compressione. Il PNG, senza perdita, comprime solo di un fattore 1,9: per le fotografie la compressione senza perdita rende poco, perché il rumore dei sensori è, per definizione, imprevedibile. Un PSNR sopra i 40 dB è di solito indistinguibile dall'originale, sotto i 30 dB i difetti sono evidenti.

### Campionare e quantizzare un suono

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆</span> Verifica sperimentalmente l'aliasing, campionando a 8 kHz toni di 1, 3, 5 e 7 kHz e cercando la frequenza dominante con la FFT; misura il rapporto segnale/rumore della quantizzazione a 8, 12 e 16 bit e confrontalo con la teoria; salva il risultato in un file WAV e leggi l'intestazione.</p>

```python
"""Campionamento, aliasing e quantizzazione di un segnale audio."""
import wave

import numpy as np

FS = 8000                                   # campioni al secondo (qualità telefonica)
t = np.arange(FS) / FS                      # un secondo di tempo


def frequenza_dominante(x, fs):
    spettro = np.abs(np.fft.rfft(x))       # trasformata di Fourier veloce
    return np.fft.rfftfreq(len(x), 1 / fs)[spettro.argmax()]


# 1. aliasing: sopra metà della frequenza di campionamento (4 kHz) i toni "rimbalzano"
for f in (1000, 3000, 5000, 7000):
    x = np.sin(2 * np.pi * f * t)
    print(f"tono di {f} Hz campionato a {FS} Hz: sentito a "
          f"{frequenza_dominante(x, FS):.0f} Hz")

# 2. quantizzazione: rumore misurato e teoria (6,02·N + 1,76 dB)
x = 0.99 * np.sin(2 * np.pi * 440 * t)      # la 440 Hz quasi al fondo scala
for bit in (8, 12, 16):
    livelli = 2 ** (bit - 1)
    q = np.round(x * livelli) / livelli
    snr = 10 * np.log10(np.mean(x ** 2) / np.mean((x - q) ** 2))
    teoria = 6.02 * bit + 1.76
    print(f"{bit:>2} bit: SNR misurato {snr:5.1f} dB, teorico {teoria:5.1f} dB")

# 3. il file WAV: un'intestazione di 44 byte e poi i campioni PCM a 16 bit
with wave.open("la440.wav", "wb") as w:
    w.setnchannels(1)
    w.setsampwidth(2)
    w.setframerate(FS)
    w.writeframes((x * 32767).astype("<i2").tobytes())
with open("la440.wav", "rb") as f:
    testa = f.read(44)
print("intestazione:", testa[:4], testa[8:16], "- file di", 44 + 2 * FS, "byte")
print(f"CD audio: 44 100 × 16 bit × 2 canali = {44100 * 16 * 2 / 1000:.1f} kbit/s")
```

```text
tono di 1000 Hz campionato a 8000 Hz: sentito a 1000 Hz
tono di 3000 Hz campionato a 8000 Hz: sentito a 3000 Hz
tono di 5000 Hz campionato a 8000 Hz: sentito a 3000 Hz
tono di 7000 Hz campionato a 8000 Hz: sentito a 1000 Hz
 8 bit: SNR misurato  49.8 dB, teorico  49.9 dB
12 bit: SNR misurato  73.5 dB, teorico  74.0 dB
16 bit: SNR misurato  98.2 dB, teorico  98.1 dB
intestazione: b'RIFF' b'WAVEfmt ' - file di 16044 byte
CD audio: 44 100 × 16 bit × 2 canali = 1411.2 kbit/s
```

I toni di 5 e 7 kHz, sopra la frequenza di Nyquist di 4 kHz, diventano toni di 3 e 1 kHz, indistinguibili da quelli veri: sono le frequenze "specchiate" rispetto a 4 kHz (8 − 5 = 3, 8 − 7 = 1). Per questo il filtro anti-aliasing si applica *prima* del campionamento: dopo è troppo tardi. Le misure della quantizzazione coincidono con la regola dei 6 dB per bit a meno di qualche decimo, dovuto all'ampiezza leggermente inferiore al massimo. Il file WAV è un esempio del formato RIFF: un'etichetta di quattro caratteri, la dimensione, il tipo `WAVE` e il blocco `fmt ` con frequenza, canali e bit, seguiti dai campioni.

### Steganografia e metadati

<p class="esercizio"><span class="lang">Python</span><span class="liv">◆◆</span> Nascondi un testo nei bit meno significativi di un'immagine, preceduto dalla sua lunghezza, e recuperalo; rileva la presenza del messaggio con il test del chi quadro di Westfeld e Pfitzmann; verifica che una ricompressione JPEG lo distrugge. Poi scrivi in una foto i metadati EXIF con le coordinate GPS, leggili e rimuovili.</p>

```python
"""Steganografia nei bit meno significativi, la sua rilevazione e i metadati EXIF."""
import io

import numpy as np
from PIL import Image
from PIL.ExifTags import GPS, IFD
from scipy.stats import chi2
from skimage.data import camera


def nascondi(pixel: np.ndarray, messaggio: str) -> np.ndarray:
    dati = messaggio.encode()
    dati = len(dati).to_bytes(4, "big") + dati          # lunghezza + contenuto
    bit = np.unpackbits(np.frombuffer(dati, np.uint8))
    piatto = pixel.flatten()                            # copia dei pixel
    piatto[:len(bit)] = (piatto[:len(bit)] & 0xFE) | bit    # sostituisce l'ultimo bit
    return piatto.reshape(pixel.shape)


def estrai(pixel: np.ndarray) -> str:
    bit = pixel.flatten() & 1
    n = int.from_bytes(np.packbits(bit[:32]).tobytes(), "big")
    return np.packbits(bit[32:32 + 8 * n]).tobytes().decode(errors="replace")


def chi_quadro(pixel: np.ndarray, quanti: int) -> float:
    """Attacco di Westfeld e Pfitzmann: scrivere nei bit bassi rende uguali le
    frequenze delle coppie di valori 2k e 2k+1. Restituisce la probabilità che
    l'immagine contenga un messaggio (vicina a 1 = quasi certamente sì)."""
    h = np.bincount(pixel.flatten()[:quanti], minlength=256).astype(float)
    pari, dispari = h[0::2], h[1::2]
    attesi = (pari + dispari) / 2
    ok = attesi > 5
    stat = np.sum((pari[ok] - attesi[ok]) ** 2 / attesi[ok])
    return 1 - chi2.cdf(stat, ok.sum() - 1)


cover = camera()
segreto = "Le chiavi sono nel secondo cassetto. " * 300      # circa 11 KB
stego = nascondi(cover, segreto)
print("diff. massima tra i pixel:", np.abs(stego.astype(int) - cover).max())
print("messaggio estratto:", estrai(stego)[:37])
print(f"probabilità di messaggio: originale {chi_quadro(cover, 60_000):.3f}, "
      f"con messaggio {chi_quadro(stego, 60_000):.3f}")

buf = io.BytesIO()
Image.fromarray(stego).save(buf, "JPEG", quality=95)       # una ricompressione...
dopo = np.asarray(Image.open(buf))
print("dopo JPEG, ancora presente:", segreto[:20] in estrai(dopo))   # sparito

# i metadati: una foto "innocua" può rivelare dove è stata scattata
exif = Image.Exif()
exif[0x010F], exif[0x0110] = "Google", "Pixel 9"   # produttore e modello
exif.get_ifd(IFD.GPSInfo).update({GPS.GPSLatitudeRef: "N",
                                  GPS.GPSLatitude: (41.0, 53.0, 24.7),
                                  GPS.GPSLongitudeRef: "E",
                                  GPS.GPSLongitude: (12.0, 29.0, 32.0)})
foto = io.BytesIO()
Image.fromarray(cover).save(foto, "JPEG", exif=exif)
letto = Image.open(foto).getexif()
gps = letto.get_ifd(IFD.GPSInfo)
lat = sum(float(v) / 60 ** i for i, v in enumerate(gps[GPS.GPSLatitude]))
lon = sum(float(v) / 60 ** i for i, v in enumerate(gps[GPS.GPSLongitude]))
print(f"EXIF: {letto[0x010F]} {letto[0x0110]}, scattata a {lat:.4f} N, {lon:.4f} E")

pulita = io.BytesIO()
Image.open(foto).save(pulita, "JPEG", quality=95)          # senza exif=...
print("dopo la pulizia:", dict(Image.open(pulita).getexif()) or "nessun metadato")
```

```text
diff. massima tra i pixel: 1
messaggio estratto: Le chiavi sono nel secondo cassetto. 
probabilità di messaggio: originale 0.000, con messaggio 0.783
dopo JPEG, ancora presente: False
EXIF: Google Pixel 9, scattata a 41.8902 N, 12.4922 E
dopo la pulizia: nessun metadato
```

Il messaggio, circa 11 KB, cambia i pixel al massimo di un livello, una differenza invisibile. Il test statistico lo scopre comunque: nelle immagini naturali le frequenze dei valori pari e dispari di ogni coppia (100 e 101, 102 e 103...) sono diverse, mentre scrivere bit casuali nell'ultimo bit le rende quasi uguali, e il test passa da una probabilità praticamente nulla al 78%. Tecniche più raffinate modificano meno pixel, scelgono le zone con più dettagli o nascondono i dati nei coefficienti DCT dei file JPEG, e la steganalisi moderna usa a sua volta reti neurali. La ricompressione JPEG distrugge il messaggio, ed è uno dei motivi per cui i social network, che ricomprimono le immagini, sono un canale poco adatto alla steganografia semplice. Le coordinate inserite nell'esempio corrispondono al Colosseo: in una foto reale sono quelle del luogo dello scatto, e rimuovere i metadati è semplice come salvare di nuovo l'immagine senza copiarli.

### Tre codec a confronto

<p class="esercizio"><span class="lang">Bash</span><span class="liv">◆◆</span> Con FFmpeg, codifica lo stesso video di prova di 10 secondi in 720p con H.264, H.265 e AV1 alla stessa velocità di trasmissione di 1 Mbit/s, misura la qualità con il PSNR rispetto alla sorgente e conta i tipi di fotogramma usati da H.264.</p>

```bash
#!/usr/bin/env bash
# codifica.sh - lo stesso video con tre codec alla stessa velocità di trasmissione:
# quale qualità ottiene ciascuno? E quali tipi di fotogramma usa H.264?
set -euo pipefail
SORGENTE="testsrc2=size=1280x720:rate=30:duration=10"   # video di prova sintetico
export SVT_LOG=1                                        # SVT-AV1: solo gli errori

ffmpeg -v error -y -f lavfi -i "$SORGENTE" -pix_fmt yuv420p -f rawvideo grezzo.yuv
printf '%-8s %10s %12s %10s\n' codec KiB kbit/s PSNR
printf '%-8s %10d %12d %10s\n' grezzo $(( $(stat -c%s grezzo.yuv) / 1024 )) \
    $(( $(stat -c%s grezzo.yuv) * 8 / 10 / 1000 )) "-"

codifica() {                     # $1 = nome, $2.. = opzioni del codificatore
    local nome=$1; shift
    ffmpeg -v error -y -f lavfi -i "$SORGENTE" -pix_fmt yuv420p "$@" "$nome.mp4"
    local byte psnr
    byte=$(stat -c%s "$nome.mp4")
    psnr=$(ffmpeg -i "$nome.mp4" -f lavfi -i "$SORGENTE" -lavfi psnr -f null - 2>&1 |
           grep -o 'average:[0-9.]*' | cut -d: -f2)
    printf '%-8s %10d %12d %10.1f\n' "$nome" $((byte / 1024)) \
        $((byte * 8 / 10 / 1000)) "$psnr"
}
codifica h264 -c:v libx264 -preset veryfast -b:v 1M
codifica h265 -c:v libx265 -preset veryfast -b:v 1M -x265-params log-level=error
codifica av1  -c:v libsvtav1 -preset 10 -b:v 1M

echo "tipi di fotogramma in h264.mp4:"
ffprobe -v error -select_streams v -show_entries frame=pict_type \
    -of default=nw=1:nk=1 h264.mp4 |
    sort | uniq -c
rm -f grezzo.yuv
```

```text
codec           KiB       kbit/s       PSNR
grezzo       405000       331776          -
h264           1234         1011       37.5
h265           1247         1021       37.5
av1            1303         1067       38.7
tipi di fotogramma in h264.mp4:
    184 B
      2 I
    114 P
```

Il video non compresso occupa 405 MB per 10 secondi, oltre 330 Mbit/s; a 1 Mbit/s tutti i codec lo riducono di un fattore 330. Alla stessa velocità di trasmissione AV1 ottiene la qualità più alta, con 1,2 dB in più, mentre H.265, con il preset più rapido e una sorgente sintetica fatta di forme geometriche e colori piatti, non migliora su H.264: i vantaggi delle generazioni più recenti emergono soprattutto con video reali, alte risoluzioni e preset più lenti, ed è per questo che i confronti tra codec vanno sempre fatti sul tipo di contenuto reale. Il conteggio dei fotogrammi mostra la struttura di H.264: due soli fotogrammi I su 300, 114 P e 184 B, i più piccoli.

## !Progetto del capitolo

!!! progetto "Un mini studio multimediale per la scuola"
    **Obiettivo.** Realizzare uno strumento da riga di comando, o una piccola applicazione web (capitolo 18), che prepara foto, audio e video per la pubblicazione sul sito della scuola in modo efficiente e sicuro.

    **Requisiti minimi.** Per le immagini: ridimensionamento a più larghezze, conversione in WebP e AVIF con un JPEG di riserva, rimozione di tutti i metadati, rapporto con dimensioni e PSNR prima e dopo. Per l'audio: normalizzazione del volume e conversione in Opus e AAC. Per i video: codifica in H.264 per la compatibilità e AV1 per l'efficienza, generazione di una copertina, e una pagina HTML con l'elemento `<video>` che offre entrambi i formati. Tutte le conversioni con FFmpeg e Pillow, in un programma con opzioni documentate e test.

    **Estensioni.** Lo streaming adattivo con HLS e tre qualità; la generazione automatica di sottotitoli con un modello di riconoscimento vocale eseguito in locale; la sfocatura automatica dei volti con OpenCV per le foto di gruppo.

    **Collegamento con la sicurezza e la privacy.** Ricodifica di ogni file caricato in un processo isolato, con limiti di dimensione, durata e memoria; verifica che nessun metadato sopravviva; una politica scritta sul consenso per le foto degli studenti, in accordo con il GDPR.

    **Valutazione suggerita.** Funzionalità (30%), qualità ed efficienza delle conversioni (25%), sicurezza e privacy (25%), documentazione (20%).

## !Soluzioni degli esercizi di teoria

1. 3840 × 2160 × 3 byte = 24 883 200 byte, circa 24,9 MB per fotogramma. Un'ora a 30 fotogrammi al secondo: 24,9 MB × 30 × 3600 ≈ 2,69 TB.
2. Paesaggio: JPEG (o WebP, AVIF), una fotografia con sfumature. Schermata: PNG, per il testo e le linee nette che JPEG riempirebbe di aloni. Logo: SVG, ridimensionabile senza perdita (con un PNG di riserva). Schema di rete: SVG, se disegnato con un programma vettoriale, altrimenti PNG.
3. Lo schermo emette luce, e partendo dal nero somma luce di tre colori; la stampa riflette la luce ambiente, e gli inchiostri ne sottraggono una parte dal bianco della carta. Il nero puro non si ottiene bene combinando ciano, magenta e giallo (viene un marrone scuro), costerebbe tre volte l'inchiostro e bagnerebbe troppo la carta, e il testo nero richiede contorni precisi senza problemi di allineamento tra i tre colori.
4. I valori memorizzati seguono una curva di potenza che dedica più livelli ai toni scuri, a cui l'occhio è più sensibile: con 8 bit si ottengono sfumature senza scalini visibili. Facendo la media sui valori sRGB si ottiene un colore più scuro di quello fisicamente corretto: per esempio la sfumatura tra rosso e verde mostra una fascia centrale scura e fangosa.
5. Conversione in YCbCr (senza perdita, a meno degli arrotondamenti); sottocampionamento della crominanza (con perdita); DCT (senza perdita); quantizzazione (con perdita, la principale); zig-zag, RLE e Huffman (senza perdita). La luminanza contiene i dettagli a cui l'occhio è più sensibile, mentre la risoluzione con cui percepiamo il colore è molto più bassa.
6. Tutti i nove valori pari a 1/9. Il nucleo di Sobel calcola una differenza pesata tra i pixel a destra e a sinistra (o sopra e sotto), che è grande dove l'intensità cambia bruscamente, cioè sui bordi. Una CNN applica la stessa operazione, ma impara i valori dei nuclei dai dati invece di fissarli a mano.
7. Lo z-buffer conserva per ogni pixel la profondità della superficie più vicina finora disegnata, e scarta i frammenti più lontani: gli oggetti si coprono correttamente indipendentemente dall'ordine in cui vengono disegnati. Con le coordinate omogenee a quattro componenti anche la traslazione e la proiezione prospettica diventano moltiplicazioni per matrici, e una sequenza di trasformazioni si combina in un'unica matrice.
8. Più di 30 kHz. Campionando a 20 kHz la frequenza di Nyquist è 10 kHz, e la componente di 12 kHz compare a 20 − 12 = 8 kHz.
9. 8 bit: 6,02 × 8 + 1,76 ≈ 49,9 dB; 16 bit: ≈ 98,1 dB; 24 bit: ≈ 146,2 dB. In studio i 24 bit lasciano margine: si può registrare lontano dal massimo per evitare la saturazione senza avvicinarsi al rumore, e le elaborazioni (guadagno, filtri, mixaggio) non accumulano errori di arrotondamento udibili.
10. Il codificatore scompone il segnale in bande, calcola con un modello psicoacustico la soglia di mascheramento in ogni banda e assegna a ciascuna i bit sufficienti a tenere il rumore di quantizzazione sotto la soglia. Ogni ricodifica parte da un segnale che contiene già il rumore della precedente, e il nuovo modello psicoacustico prende decisioni diverse: gli errori si sommano e diventano udibili.
11. I fotogrammi I sono indipendenti, i P dipendono da un precedente, i B da un precedente e da un successivo. Un fotogramma P o B non si può decodificare senza quelli da cui dipende: il lettore riparte dal fotogramma I più vicino che precede il punto scelto, o deve decodificare in fretta tutti quelli intermedi.
12. Il codec definisce la compressione di un flusso (H.264, AV1, AAC, Opus); il contenitore organizza in un file più flussi con la sincronizzazione e i metadati (MP4, MKV, WebM, MOV). Lo stesso contenitore può contenere codec diversi.
13. Dai metadati EXIF le coordinate GPS della casa, la data e l'ora, il modello del telefono; dall'immagine stessa la bicicletta di valore e, forse, dettagli dell'abitazione. Si disattiva la geolocalizzazione della fotocamera, si rimuovono i metadati prima di condividere (molte app lo permettono) e si evita di pubblicare foto che rivelano dove si abita.
14. I file arrivano senza alcuna azione dell'utente e vengono decodificati subito per le anteprime; i formati sono complessi e i decodificatori sono scritti in C e C++, con molte vulnerabilità di memoria possibili; la stessa libreria è usata da moltissime applicazioni. Misure: aggiornamenti rapidi; decodifica in sandbox con privilegi minimi; fuzzing continuo; riduzione dei formati accettati; uso di decodificatori scritti in linguaggi sicuri; sul server, ricodifica in un processo isolato con limiti di risorse.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 22 ore: immagini e colore (4 ore), compressione e JPEG (4 ore), elaborazione e grafica 3D (4 ore), audio digitale (4 ore), video (3 ore), sicurezza (3 ore), più il laboratorio.
    - **Esperimenti con i sensi**: far ascoltare lo stesso brano a diverse velocità di trasmissione, o un tono che sale oltre i 15 kHz (molti adulti smettono di sentirlo prima degli studenti), rende concreti psicoacustica e campionamento; con Audacity si vedono forme d'onda e spettrogrammi.
    - **Collegamenti interdisciplinari**: la fisica (onde, luce, colore), la matematica (matrici, trigonometria, serie di Fourier), l'arte e la musica. Il capitolo si presta a progetti con i docenti di queste materie.
    - **Strumenti liberi**: GIMP e Inkscape per raster e vettoriale, Audacity per l'audio, Blender per il 3D, FFmpeg e OBS Studio per il video, tutti gratuiti e multipiattaforma.
    - **Privacy concreta**: far controllare agli studenti, con il visualizzatore delle proprietà del file, i metadati di una foto scattata dal proprio telefono; l'effetto è immediato.
    - **Errori comuni**: confondere risoluzione e dimensione del file; salvare le schermate in JPEG; ricomprimere più volte con perdita; confondere codec e contenitore; credere che un'immagine ridimensionata non contenga più metadati.
    - **Verifica**: esercizi 1–8 per lo scritto; 9–14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- C. Poynton, *Digital Video and HD: Algorithms and Interfaces*, Morgan Kaufmann: il riferimento su colore, gamma e video digitale.
- K. C. Pohlmann, *Principles of Digital Audio*, McGraw-Hill: campionamento, quantizzazione, codifica e formati audio.
- M. Pharr, W. Jakob, G. Humphreys, *Physically Based Rendering*, gratuito online (pbr-book.org), per il ray tracing.
- La documentazione di FFmpeg (ffmpeg.org) e la guida alla codifica H.264 e AV1 del suo wiki.
- J. Fridrich, *Steganography in Digital Media*, Cambridge University Press, per la steganografia e la steganalisi.

