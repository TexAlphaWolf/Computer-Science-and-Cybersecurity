<p class="lead">Il browser è la piattaforma applicativa più diffusa della storia: ogni computer e ogni telefono ne ha almeno uno, e una pagina web raggiunge chiunque senza installazione. Le applicazioni che un tempo erano programmi desktop (posta, documenti, fogli di calcolo, editor di immagini, videoconferenze) oggi girano quasi tutte nel browser, costruite con tre linguaggi: HTML per la struttura, CSS per la presentazione, JavaScript per il comportamento, spesso scritto in TypeScript. Questo capitolo presenta il lato client del web: come il browser trasforma il codice in una pagina, come si scrivono pagine accessibili e adattabili a ogni schermo, come si programma l'interazione, e quali sono le regole di sicurezza del browser e gli attacchi che cercano di aggirarle.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - descrivere come il browser analizza, impagina e disegna una pagina;
    - scrivere HTML semantico e accessibile, con moduli validati;
    - usare selettori, cascata, modello a scatole, flexbox, grid e media query per pagine adattabili;
    - programmare in JavaScript moderno: tipi, funzioni, oggetti, moduli, promesse e `fetch`;
    - manipolare il DOM e gestire gli eventi in modo efficiente;
    - usare TypeScript per rendere sicuro il codice con i tipi;
    - orientarti tra strumenti e framework (npm, Vite, React, Vue, Svelte, Angular);
    - spiegare la politica della stessa origine, CORS, XSS, CSP, gli attributi dei cookie e gli attacchi alla catena di fornitura del codice client.

## Il browser

### Breve storia del web

Tim Berners-Lee propose il World Wide Web al CERN di Ginevra nel 1989 e ne realizzò i tre elementi fondamentali tra il 1990 e il 1991: il linguaggio HTML, il protocollo HTTP (capitolo 8) e gli indirizzi URL, insieme al primo browser e al primo server. Il browser grafico **Mosaic** (1993) e poi **Netscape Navigator** (1994) portarono il web al grande pubblico. Nel 1995 Netscape chiese a **Brendan Eich** un linguaggio di script per le pagine, da affiancare a Java: il prototipo fu scritto in una decina di giorni e, dopo i nomi Mocha e LiveScript, fu chiamato **JavaScript** per ragioni di marketing, pur non avendo quasi nulla in comune con Java. Pochi mesi prima, nell'ottobre 1994, Håkon Wium Lie aveva proposto i fogli di stile **CSS**.

Seguirono le "guerre dei browser" tra Netscape e Internet Explorer di Microsoft, che per anni rese necessario scrivere codice diverso per ogni browser. La standardizzazione di JavaScript come **ECMAScript** (1997), il successo di Firefox (2004) e di Chrome (2008) e l'HTML5 (2014) riportarono il web a standard comuni. Oggi HTML e il DOM sono *standard viventi* mantenuti dal **WHATWG**, CSS dal **W3C**, e ECMAScript dal comitato **TC39**, che pubblica una nuova edizione ogni giugno. I motori di rendering rimasti sono tre: **Blink** (Chrome, Edge, Opera, Brave, Samsung Internet), **Gecko** (Firefox) e **WebKit** (Safari e, per le regole di Apple, quasi tutti i browser su iPhone).

### Dal codice alla pagina

Quando il browser riceve una pagina, la trasforma in pixel attraverso una sequenza di fasi chiamata **percorso critico di rendering**.

1. L'**analisi dell'HTML** costruisce il **DOM** (*Document Object Model*), l'albero degli elementi della pagina. Quando incontra uno `<script>` normale, l'analizzatore si ferma, lo scarica e lo esegue, perché lo script potrebbe modificare il documento: per questo gli script si caricano con gli attributi `defer` o `type="module"`, che ne rimandano l'esecuzione al termine dell'analisi.
2. L'analisi dei fogli di stile costruisce il **CSSOM**, l'insieme delle regole CSS.
3. DOM e CSSOM si combinano nell'**albero di rendering**, con i soli elementi visibili e il loro stile calcolato.
4. Il **layout** (o *reflow*) calcola posizione e dimensione di ogni elemento.
5. La **pittura** (*paint*) disegna testi, colori, bordi e immagini in strati separati, e la **composizione** li sovrappone, spesso con l'aiuto della GPU.

<figure>
<img src="fig/c17_rendering.svg" alt="">
<figcaption>Figura – Il percorso critico di rendering: HTML e CSS diventano DOM e CSSOM, che insieme formano l'albero di rendering; il browser calcola il layout, dipinge gli strati e li compone. JavaScript può modificare DOM e CSSOM in qualsiasi momento, facendo ripetere le fasi successive.</figcaption>
</figure>

Ogni modifica del DOM o degli stili fatta da JavaScript può costringere il browser a ripetere layout e pittura. Modificare decine di elementi uno alla volta leggendo nel frattempo le loro dimensioni provoca ricalcoli ripetuti (*layout thrashing*), una causa classica di pagine lente; le animazioni fluide si ottengono modificando solo proprietà che non richiedono un nuovo layout, come `transform` e `opacity`. Gli strumenti per sviluppatori del browser (F12) mostrano il DOM, gli stili calcolati, le richieste di rete, la console di JavaScript e un profilo dettagliato delle prestazioni, e sono lo strumento di lavoro quotidiano di chi sviluppa per il web e di chi ne analizza la sicurezza.

## HTML

### Struttura e semantica

Un documento HTML è un albero di **elementi**, delimitati da tag di apertura e chiusura, con **attributi** che ne specificano le proprietà. L'HTML moderno è **semantico**: gli elementi descrivono il significato del contenuto, non il suo aspetto. `<header>`, `<nav>`, `<main>`, `<article>`, `<section>`, `<aside>` e `<footer>` descrivono le parti della pagina; `<h1>`…`<h6>` la gerarchia dei titoli; `<button>` un comando, `<a>` un collegamento, `<table>` dati tabulari. Un `<div>` con un gestore di clic può sembrare un pulsante, ma per un lettore di schermo, per la tastiera e per un motore di ricerca non lo è.

```html
<!doctype html>
<html lang="it">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Registro di classe</title>
  <link rel="stylesheet" href="stile.css">
  <script type="module" src="app.js"></script>
</head>
<body>
  <header>
    <h1>Registro della 5ª A</h1>
    <nav><a href="#voti">Voti</a> · <a href="#assenze">Assenze</a></nav>
  </header>
  <main>
    <section id="voti">
      <h2>Voti di Reti</h2>
      <table>
        <thead><tr><th scope="col">Studente</th><th scope="col">Voto</th></tr></thead>
        <tbody><tr><td>Anna</td><td>9</td></tr></tbody>
      </table>
    </section>
  </main>
</body>
</html>
```

Il meta tag `viewport` dice ai dispositivi mobili di usare la larghezza reale dello schermo invece di simulare uno schermo da computer; senza di esso nessuna tecnica di adattamento funziona. L'attributo `lang` permette ai lettori di schermo di pronunciare correttamente il testo e ai browser di sillabare e tradurre.

### Moduli

I moduli (`<form>`) raccolgono i dati dell'utente. Il tipo dei campi (`email`, `number`, `date`, `tel`, `url`, `password`) fa mostrare sui telefoni la tastiera adatta e abilita la **validazione nativa** del browser con attributi come `required`, `min`, `max`, `minlength` e `pattern`. Ogni campo va associato a un'etichetta `<label>`, che lo descrive ai lettori di schermo e ne ingrandisce l'area cliccabile. La validazione nel browser migliora l'esperienza dell'utente, ma **non è una misura di sicurezza**: chiunque può inviare al server qualsiasi richiesta, con gli strumenti per sviluppatori o con un programma, e il server deve sempre validare di nuovo tutto (capitolo 18).

```html
<form action="/iscrizione" method="post">
  <label for="email">Email</label>
  <input id="email" name="email" type="email" required autocomplete="email">

  <label for="anno">Anno di nascita</label>
  <input id="anno" name="anno" type="number" min="1900" max="2026" required>

  <button type="submit">Iscriviti</button>
</form>
```

### Accessibilità

L'**accessibilità** è la possibilità di usare un sito per chiunque, comprese le persone con disabilità visive, motorie, uditive o cognitive, che navigano con un lettore di schermo, con la sola tastiera, con l'ingrandimento o con comandi vocali. Le linee guida internazionali sono le **WCAG** (*Web Content Accessibility Guidelines*) del W3C, organizzate in quattro principi: il contenuto deve essere percepibile, utilizzabile, comprensibile e robusto. In Italia la legge 4/2004 (legge Stanca) le rende obbligatorie per la pubblica amministrazione, e dal giugno 2025 l'**European Accessibility Act** estende l'obbligo a molti servizi privati, come il commercio elettronico e i servizi bancari.

Le regole di base sono semplici: usare l'HTML semantico; dare a ogni immagine un testo alternativo (`alt`), vuoto se è solo decorativa; garantire un contrasto sufficiente tra testo e sfondo; rendere tutto utilizzabile con la tastiera, con un indicatore del focus visibile; non affidare un'informazione al solo colore; associare le etichette ai campi. Gli attributi **ARIA** (`aria-label`, `aria-live`, `role`) servono a descrivere i componenti personalizzati che l'HTML non prevede, ma la prima regola di ARIA è non usarlo quando esiste un elemento HTML nativo equivalente.

## CSS

### Selettori, cascata e specificità

Una regola CSS è formata da un **selettore**, che sceglie gli elementi, e da un blocco di **dichiarazioni** proprietà-valore. I selettori possono indicare un tipo di elemento (`p`), una classe (`.avviso`), un identificatore (`#menu`), un attributo (`[type="email"]`), uno stato (`:hover`, `:focus-visible`, `:invalid`), una posizione (`li:nth-child(odd)`), una relazione (`nav > a`, `h2 + p`) e, con `:has()`, perfino un genitore in base ai figli (`form:has(:invalid)`).

Quando più regole assegnano la stessa proprietà allo stesso elemento, la **cascata** decide quale vince considerando, in ordine: l'origine e l'importanza (`!important`), i *livelli* dichiarati con `@layer`, la **specificità** del selettore e infine l'ordine nel codice. La specificità si calcola contando gli identificatori, poi le classi, gli attributi e le pseudo-classi, poi i tipi di elemento: `#menu a` (1, 0, 1) prevale su `nav .voce a` (0, 1, 2). Alcune proprietà, come il colore e il carattere del testo, sono **ereditate** dagli elementi figli.

### Il modello a scatole

Ogni elemento è una scatola rettangolare formata, dall'interno verso l'esterno, dal **contenuto**, dal **riempimento** (*padding*), dal **bordo** (*border*) e dal **margine** (*margin*). Per impostazione predefinita `width` e `height` indicano la dimensione del solo contenuto, per cui un elemento largo 300 pixel con 20 di riempimento e 2 di bordo occupa in realtà 344 pixel; con `box-sizing: border-box`, impostato quasi sempre su tutti gli elementi, la larghezza include riempimento e bordo ed è molto più intuitiva.

<figure>
<img src="fig/c17_box.svg" alt="">
<figcaption>Figura – Il modello a scatole del CSS: contenuto, riempimento, bordo e margine. Con <code>box-sizing: content-box</code> la larghezza dichiarata riguarda il solo contenuto; con <code>border-box</code> comprende anche riempimento e bordo.</figcaption>
</figure>

### Flexbox, grid e pagine adattabili

Per decenni impaginare con il CSS ha richiesto trucchi. Oggi ci sono due sistemi di layout pensati apposta. **Flexbox** dispone gli elementi lungo una sola direzione, riga o colonna, distribuendo lo spazio, allineandoli e andando a capo se necessario: è adatto a barre di navigazione, gruppi di pulsanti, schede. **Grid** dispone gli elementi in due dimensioni, su righe e colonne, ed è adatto all'impaginazione complessiva della pagina e alle gallerie.

Una pagina **adattabile** (*responsive*) funziona su schermi da 320 pixel a 4K. Le tecniche principali sono le unità relative (`rem`, `%`, `vw`, `fr`), le funzioni `min()`, `max()` e `clamp()` per dimensioni fluide, le griglie che si adattano automaticamente al numero di colonne, e le **media query**, che applicano regole diverse in base alla larghezza dello schermo, all'orientamento o alle preferenze dell'utente, come il tema scuro (`prefers-color-scheme`) o la riduzione delle animazioni (`prefers-reduced-motion`). Le **container query** applicano regole in base alla dimensione del contenitore di un componente invece che della finestra, rendendo i componenti davvero riutilizzabili. Le **variabili CSS** (`--colore-primario: #1f4e79;`) centralizzano colori e misure e permettono di cambiare tema modificandone pochi valori.

```css
*, *::before, *::after { box-sizing: border-box; }

:root {
  --sfondo: #fdfcf9;  --testo: #1f2328;  --accento: #1f4e79;
}
@media (prefers-color-scheme: dark) {
  :root { --sfondo: #16181c;  --testo: #e6e6e6;  --accento: #7fb2e5; }
}

body {
  margin: 0;
  font: 1rem/1.5 system-ui, sans-serif;
  background: var(--sfondo);
  color: var(--testo);
}

.schede {                        /* tante colonne quante ne stanno, larghe */
  display: grid;                 /* almeno 16rem, che si dividono lo spazio */
  grid-template-columns: repeat(auto-fill, minmax(16rem, 1fr));
  gap: 1rem;
  padding: clamp(1rem, 4vw, 3rem);
}
```

I framework CSS come **Bootstrap** e **Tailwind CSS** forniscono componenti e classi già pronte, e i preprocessori come **Sass** aggiungono funzioni e annidamento, oggi in parte superati dalle funzionalità native del CSS, che dal 2023 supporta anche l'annidamento delle regole.

## JavaScript

### Il linguaggio

JavaScript è un linguaggio dinamico, debolmente tipizzato, con funzioni di prima classe e oggetti basati sui **prototipi**. È anche l'unico linguaggio eseguito nativamente da tutti i browser, e con **Node.js** (capitolo 18) è usato anche sui server. Dall'edizione 2015 (ES6) il linguaggio si è profondamente modernizzato, e il JavaScript attuale è molto diverso da quello degli anni Duemila.

- **Variabili**: `const` per i riferimenti che non cambiano (la scelta predefinita) e `let` per quelli che cambiano, entrambi con visibilità di blocco; il vecchio `var`, con visibilità di funzione e comportamenti sorprendenti, non si usa più.
- **Tipi**: sette tipi primitivi (`number`, a virgola mobile a 64 bit, `bigint`, `string`, `boolean`, `undefined`, `null`, `symbol`) e gli oggetti, che comprendono array, funzioni, date, mappe e insiemi.
- **Funzioni**: dichiarazioni, espressioni e **funzioni freccia** (`x => x * 2`), che non hanno un proprio `this`; parametri predefiniti e di resto (`...args`); chiusure (capitolo 11).
- **Oggetti e array**: letterali (`{ nome, voto }`), spacchettamento (`const { nome } = studente`), operatore di diffusione (`[...a, ...b]`), concatenamento opzionale (`utente?.indirizzo?.citta`) e operatore di coalescenza (`valore ?? predefinito`).
- **Classi**: zucchero sintattico sopra i prototipi, con campi privati (`#saldo`) e metodi statici.
- **Moduli**: `import` ed `export`, caricati nel browser con `<script type="module">`.

Alcune scelte della prima versione restano per compatibilità e sono fonte di errori. L'uguaglianza `==` applica conversioni di tipo complesse (`"" == 0` e `"0" == 0` sono veri, ma `"" == "0"` è falso), per cui si usa sempre `===`, che non converte. Il `+` tra una stringa e un numero concatena (`"3" + 1` vale `"31"`), mentre `-` converte in numero (`"3" - 1` vale 2). `typeof null` restituisce `"object"`. Tutti i numeri sono `double`, quindi `0.1 + 0.2 !== 0.3` e gli interi sono esatti solo fino a 2<sup>53</sup>; oltre si usa `bigint`. Il **modo rigoroso** (`"use strict"`, automatico nei moduli e nelle classi) trasforma molti errori silenziosi in eccezioni.

### Asincronia, promesse e fetch

JavaScript esegue il codice di una pagina su un solo thread, con il **ciclo di eventi** descritto nel capitolo 11: le operazioni lente (rete, timer, file) sono delegate al browser e il loro risultato arriva più tardi come callback. Le **promesse** (`Promise`) rappresentano un risultato futuro, e `async`/`await` permette di scriverle in forma sequenziale. L'API **`fetch`** esegue richieste HTTP e restituisce una promessa della risposta.

```javascript
async function caricaVoti(classe) {
  const controllo = new AbortController();
  const timer = setTimeout(() => controllo.abort(), 5000);   // tempo massimo
  try {
    const risposta = await fetch(`/api/classi/${encodeURIComponent(classe)}/voti`,
                                 { signal: controllo.signal });
    if (!risposta.ok)
      throw new Error(`errore HTTP ${risposta.status}`);
    return await risposta.json();
  } finally {
    clearTimeout(timer);
  }
}

const [voti, assenze] = await Promise.all([caricaVoti("5A"), caricaAssenze("5A")]);
```

Un calcolo lungo sul thread principale blocca l'intera pagina, che non risponde più a clic e scorrimento. Il lavoro pesante si sposta nei **Web Worker**, thread separati che comunicano con la pagina solo tramite messaggi, senza memoria condivisa.

### Il DOM e gli eventi

JavaScript accede alla pagina tramite il **DOM**, l'albero degli oggetti che rappresentano gli elementi. `document.querySelector` e `querySelectorAll` trovano gli elementi con gli stessi selettori del CSS; `createElement`, `append`, `remove` e `replaceChildren` modificano l'albero; le proprietà `textContent`, `classList`, `dataset` e gli attributi ne cambiano contenuto e aspetto. Gli **eventi** (clic, tasti, invio dei moduli, caricamento, scorrimento) si gestiscono con `addEventListener`.

Gli eventi nascono sull'elemento bersaglio e poi **risalgono** (*bubbling*) verso i suoi antenati fino al documento. Questo permette la **delega degli eventi**: un solo gestore sul contenitore di un elenco gestisce i clic su tutti i suoi elementi, anche quelli aggiunti in seguito, invece di registrarne uno per ogni elemento.

```javascript
const elenco = document.querySelector("#attivita");

elenco.addEventListener("click", (evento) => {        // un gestore per tutti
  const pulsante = evento.target.closest("button[data-azione]");
  if (!pulsante) return;
  const voce = pulsante.closest("li");
  if (pulsante.dataset.azione === "elimina") voce.remove();
  if (pulsante.dataset.azione === "fatto") voce.classList.toggle("completata");
});
```

Il browser offre molte altre API: **Web Storage** (`localStorage` e `sessionStorage`) per piccole quantità di dati per sito, **IndexedDB** per un database locale, la **geolocalizzazione**, le **notifiche**, l'accesso a fotocamera e microfono, **WebSocket** per le comunicazioni bidirezionali in tempo reale, **Canvas** e **WebGL** o **WebGPU** per la grafica (capitolo 25), e i **Service Worker**, che intercettano le richieste di rete e permettono alle *Progressive Web App* di funzionare anche senza connessione. Le API più delicate per la privacy richiedono il consenso esplicito dell'utente e una connessione HTTPS.

## TypeScript

**TypeScript**, presentato da Microsoft nel 2012 con la guida di Anders Hejlsberg, è un'estensione di JavaScript con un sistema di tipi statico. Il compilatore `tsc` verifica i tipi e produce JavaScript normale, eliminando le annotazioni: durante l'esecuzione i tipi non esistono più. Il sistema dei tipi è **strutturale**, come i protocolli di Python: un oggetto è compatibile con un tipo se ne ha i campi, senza dichiararlo. È anche molto espressivo, con unioni, intersezioni, tipi letterali, generici, tipi condizionali e mappati, e il **restringimento** (*narrowing*) automatico del tipo dopo un controllo. Nel luglio 2026 è uscito TypeScript 7.0, con il compilatore riscritto in Go e circa dieci volte più veloce.

```typescript
type Evento =
  | { tipo: "accesso"; utente: string; ip: string }
  | { tipo: "errore"; codice: number; messaggio: string }
  | { tipo: "uscita"; utente: string };

function descrivi(e: Evento): string {
  switch (e.tipo) {                         // unione discriminata
    case "accesso": return `${e.utente} entra da ${e.ip}`;
    case "errore":  return `errore ${e.codice}: ${e.messaggio}`;
    case "uscita":  return `${e.utente} esce`;
    default: {
      const impossibile: never = e;         // errore se manca un caso
      return impossibile;
    }
  }
}
```

TypeScript è oggi lo standard di fatto per i progetti web di qualche dimensione: i grandi framework sono scritti in TypeScript, gli editor lo usano per il completamento e il refactoring anche sui file JavaScript, e Node.js dalla versione 23 esegue direttamente i file `.ts` eliminando le annotazioni. Il suo limite è che i tipi valgono solo durante la compilazione: i dati che arrivano dalla rete, da `JSON.parse` o da `localStorage` vanno **validati** durante l'esecuzione, a mano o con librerie come **Zod**, prima di poterli considerare del tipo dichiarato. Il laboratorio del capitolo mostra come farlo.

## Strumenti e framework

Il codice client moderno raramente si scrive "a mano" in un unico file. Le librerie si installano con **npm** (o pnpm, Yarn, Bun) dal registro omonimo, il più grande del mondo; un **bundler** come **Vite**, basato su esbuild e Rollup, unisce i moduli, traspila TypeScript, ottimizza e minimizza il risultato e offre un server di sviluppo che aggiorna la pagina a ogni modifica. Strumenti come **ESLint** e **Prettier** controllano e formattano il codice, **Vitest** e **Playwright** eseguono rispettivamente i test unitari e quelli nel browser.

Le interfacce complesse si costruiscono con un **framework a componenti**. **React** (Meta, 2013), il più diffuso, descrive l'interfaccia come una funzione dello stato: ogni componente restituisce, in una sintassi simile all'HTML chiamata JSX, ciò che va mostrato, e React aggiorna il DOM in modo efficiente quando lo stato cambia. **Vue** e **Svelte** seguono idee simili con sintassi diverse e, Svelte in particolare, con più lavoro svolto in compilazione; **Angular** (Google) è un framework completo, con TypeScript e *dependency injection*, diffuso nelle grandi aziende.

```jsx
function Contatore({ iniziale = 0 }) {
  const [n, setN] = useState(iniziale);           // stato del componente
  return (
    <button onClick={() => setN(n + 1)}>
      Hai cliccato {n} volte
    </button>
  );
}
```

Le applicazioni a pagina singola (**SPA**) costruiscono tutto nel browser, con un primo caricamento più lento e problemi per i motori di ricerca; per questo i *meta-framework* come **Next.js**, **Nuxt** e **SvelteKit** generano le pagine anche sul server (*server-side rendering*) o in anticipo (*static site generation*), e il browser "riattiva" l'HTML ricevuto (capitolo 18). **WebAssembly** permette infine di eseguire nel browser codice compilato da C, C++, Rust, Go o C#, a velocità vicina a quella nativa: Figma, Photoshop web e AutoCAD web lo usano per le parti più pesanti.

## La sicurezza del lato client

### La politica della stessa origine

Il browser esegue nello stesso momento codice proveniente da siti diversi, alcuni dei quali malevoli, e deve impedire che un sito legga i dati di un altro. La regola fondamentale è la **politica della stessa origine** (*same-origin policy*): l'**origine** di una pagina è la tripla schema, host e porta (`https://banca.example:443`), e uno script può leggere i dati, il DOM e le risposte solo della propria origine. Una pagina di `https://attaccante.example` può far *inviare* al browser una richiesta verso la banca (un'immagine, un modulo), ma non può *leggerne* la risposta.

<figure>
<img src="fig/c17_sop.svg" alt="">
<figcaption>Figura – La politica della stessa origine: uno script di una pagina può leggere le risposte delle richieste verso la propria origine; le risposte di origini diverse restano illeggibili, a meno che il server dell'altra origine non le autorizzi esplicitamente con le intestazioni CORS.</figcaption>
</figure>

Quando un'applicazione ha bisogno di leggere dati da un'altra origine (per esempio il sito `app.example` che chiama l'API su `api.example`), il server può autorizzarlo con le intestazioni **CORS** (*Cross-Origin Resource Sharing*): `Access-Control-Allow-Origin` indica le origini ammesse, e per le richieste non semplici il browser invia prima una richiesta di verifica (`OPTIONS`, detta *preflight*). CORS allenta la protezione, non la aggiunge: configurarlo con `*` insieme alle credenziali, o rispecchiare qualsiasi origine ricevuta, permette a qualunque sito di leggere i dati degli utenti autenticati.

### Cross-site scripting

Il **cross-site scripting** (XSS) è la vulnerabilità più diffusa delle applicazioni web: un attaccante riesce a far eseguire il proprio JavaScript nella pagina di un sito vulnerabile, cioè *dentro* la sua origine, aggirando così la politica della stessa origine. Lo script può leggere i dati della pagina, compiere azioni a nome dell'utente, rubare i token memorizzati in `localStorage`, mostrare falsi moduli di accesso. Esistono tre varianti principali (capitolo 30):

- **riflesso**: il codice arriva in un parametro della richiesta (un link preparato) e il server lo inserisce nella risposta;
- **memorizzato**: il codice viene salvato nel database (un commento, un nome utente) ed eseguito da ogni utente che visualizza la pagina;
- **basato sul DOM**: il codice JavaScript del client stesso inserisce nella pagina dati non fidati, per esempio presi dall'URL, senza passare dal server.

La causa è sempre la stessa: dati trattati come codice. La difesa principale è inserire i dati nel DOM come **testo** (`textContent`, `setAttribute` su attributi innocui, i meccanismi dei framework, che di norma codificano automaticamente) e mai come **HTML** (`innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, e i loro equivalenti dei framework come `dangerouslySetInnerHTML` di React e `v-html` di Vue). Quando è davvero necessario inserire HTML proveniente dagli utenti, per esempio da un editor di testo ricco, lo si ripulisce con una libreria specifica come **DOMPurify**. Anche i collegamenti vanno controllati: un `href` con lo schema `javascript:` esegue codice al clic.

### Content Security Policy e altre difese

La **Content Security Policy** (CSP) è una difesa in profondità contro l'XSS: un'intestazione HTTP con cui il server dichiara da dove la pagina può caricare script, stili, immagini e connessioni. Una politica rigorosa vieta gli script in linea e quelli non autorizzati, per cui anche un XSS riuscito non riesce a eseguire il proprio codice; gli script legittimi si autorizzano con un *nonce* casuale generato a ogni risposta o con il loro hash. La CSP permette anche di ricevere segnalazioni delle violazioni, utili per scoprire tentativi di attacco. Le **Trusted Types**, nate in Chromium e in corso di adozione negli altri browser, vanno oltre: impediscono di assegnare stringhe ai punti pericolosi del DOM come `innerHTML`, accettando solo valori prodotti da funzioni di pulizia approvate.

```text
Content-Security-Policy: default-src 'self';
    script-src 'self' 'nonce-4f8a…';  object-src 'none';
    base-uri 'none';  frame-ancestors 'none';
    report-to csp-endpoint
```

Gli altri meccanismi di sicurezza del browser da conoscere sono:

- gli attributi dei **cookie**: `Secure` (solo su HTTPS), `HttpOnly` (non leggibile da JavaScript, quindi da un XSS), `SameSite=Lax` o `Strict` (non inviato con le richieste originate da altri siti, che è la difesa principale contro il **CSRF**, la falsificazione di richieste tra siti);
- **`frame-ancestors`** nella CSP, o l'intestazione `X-Frame-Options`, che impediscono ad altri siti di incorporare la pagina in un riquadro invisibile per indurre l'utente a cliccare dove non vuole (*clickjacking*);
- **HSTS** (`Strict-Transport-Security`), che obbliga il browser a usare sempre HTTPS per il sito (capitolo 27);
- la **Subresource Integrity** (`<script src="…" integrity="sha384-…">`), con cui il browser verifica l'hash di uno script caricato da un server esterno e si rifiuta di eseguirlo se è stato modificato.

!!! storia "Quando il codice altrui diventa il proprio"
    Una pagina moderna carica decine di script da terze parti: statistiche, pubblicità, chat, librerie. Ognuno di essi gira con gli stessi privilegi della pagina. Nel 2018 il gruppo criminale noto come **Magecart** modificò uno script del sito di British Airways, aggiungendo una ventina di righe che inviavano a un server esterno i dati delle carte di pagamento inseriti dai clienti: in due settimane furono sottratti i dati di centinaia di migliaia di persone, e l'autorità britannica per la protezione dei dati sanzionò la compagnia per 20 milioni di sterline. Nel giugno 2024 il dominio di **polyfill.io**, un servizio di compatibilità incluso in più di centomila siti, fu acquistato da una nuova società e iniziò a distribuire codice che reindirizzava alcuni visitatori verso siti malevoli. Le difese sono ridurre gli script esterni, ospitare in proprio le librerie, usare la Subresource Integrity e una CSP che elenchi esplicitamente le fonti ammesse.

Anche la catena di fornitura di npm è un bersaglio: pacchetti con nomi simili a quelli famosi, manutentori compromessi, pacchetti abbandonati acquistati da sconosciuti, script che vengono eseguiti durante l'installazione. Le contromisure sono quelle già viste per Python e Java: file di blocco delle versioni (`package-lock.json`), installazioni riproducibili con `npm ci`, verifica delle vulnerabilità con `npm audit`, pochi pacchetti e scelti con cura, e la disattivazione degli script di installazione quando non servono (capitolo 36).

## !Riepilogo

- Il browser trasforma HTML e CSS in DOM e CSSOM, li combina nell'albero di rendering, calcola il layout, dipinge e compone gli strati; JavaScript può modificare tutto in qualsiasi momento.
- L'HTML semantico descrive il significato del contenuto ed è la base dell'accessibilità; le WCAG, la legge Stanca e l'European Accessibility Act ne fanno un obbligo.
- La validazione dei moduli nel browser aiuta l'utente ma non protegge il server.
- Il CSS si applica secondo cascata, specificità ed ereditarietà; `box-sizing: border-box`, flexbox, grid, unità relative, media e container query e variabili permettono pagine adattabili.
- JavaScript moderno usa `const` e `let`, `===`, funzioni freccia, moduli, classi, promesse, `async`/`await` e `fetch`; il DOM si modifica con `textContent` e `replaceChildren`, gli eventi si gestiscono per delega.
- TypeScript aggiunge tipi statici strutturali, unioni discriminate e controlli di esaustività, ma i dati esterni vanno comunque validati durante l'esecuzione.
- npm, Vite, i framework a componenti e i meta-framework con rendering sul server sono gli strumenti dello sviluppo moderno; WebAssembly porta nel browser codice compilato.
- La politica della stessa origine isola i siti; CORS la allenta in modo controllato. L'XSS la aggira iniettando codice nella pagina: si previene inserendo i dati come testo, con CSP, Trusted Types e cookie `HttpOnly`. `SameSite`, `frame-ancestors`, HSTS e la Subresource Integrity completano le difese, insieme al controllo degli script di terze parti e dei pacchetti npm.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Descrivi le fasi del percorso critico di rendering. Perché uno <code>&lt;script&gt;</code> senza <code>defer</code> nell'intestazione rallenta la visualizzazione della pagina?</p>
<p class="esercizio"><span class="liv">◆</span> <b>2.</b> Perché un <code>&lt;div onclick="…"&gt;</code> non è un buon sostituto di un <code>&lt;button&gt;</code>? Elenca tre differenze.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Un campo ha <code>type="number" min="1" max="10" required</code>. Questo impedisce che il server riceva il valore <code>-5</code>? Perché?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>4.</b> Quale regola vince per il colore di un collegamento dentro <code>&lt;nav id="menu" class="principale"&gt;</code>: <code>#menu a { color: red }</code> o <code>nav.principale a:hover { color: blue }</code> quando il mouse è sopra il collegamento? Calcola le specificità.</p>
<p class="esercizio"><span class="liv">◆</span> <b>5.</b> Un elemento ha <code>width: 200px; padding: 10px; border: 5px solid; margin: 20px</code>. Quanto spazio orizzontale occupa con <code>content-box</code> e con <code>border-box</code>?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Quando conviene flexbox e quando grid? Scrivi la regola CSS per una galleria che mostri tante colonne quante ne stanno, ciascuna larga almeno 200 pixel.</p>
<p class="esercizio"><span class="liv">◆</span> <b>7.</b> Che cosa valgono in JavaScript <code>"5" + 3</code>, <code>"5" - 3</code>, <code>"" == 0</code>, <code>null ?? "x"</code>, <code>0 || "x"</code> e <code>0 ?? "x"</code>?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Che cos'è la delega degli eventi? Quali vantaggi ha in un elenco di mille elementi a cui se ne aggiungono continuamente di nuovi?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>9.</b> Perché dichiarare in TypeScript <code>const dati: Utente = await risposta.json()</code> non garantisce che <code>dati</code> sia davvero un <code>Utente</code>? Come si rimedia?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Indica se ciascuna coppia ha la stessa origine di <code>https://scuola.example/registro</code>: <code>https://scuola.example/voti</code>; <code>http://scuola.example/registro</code>; <code>https://www.scuola.example/</code>; <code>https://scuola.example:8443/</code>.</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>11.</b> Un'API risponde a ogni richiesta con <code>Access-Control-Allow-Origin</code> uguale all'intestazione <code>Origin</code> ricevuta e con <code>Access-Control-Allow-Credentials: true</code>. Perché è pericoloso? Descrivi un attacco.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Distingui XSS riflesso, memorizzato e basato sul DOM, con un esempio per ciascuno.</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>13.</b> Perché una CSP con <code>script-src 'self' 'unsafe-inline'</code> non protegge dall'XSS? Che cosa sono i nonce?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>14.</b> Quali attributi deve avere il cookie di sessione di un'applicazione bancaria, e contro quali attacchi protegge ciascuno?</p>

## !Laboratorio di programmazione

### Un elenco di attività adattabile

<p class="esercizio"><span class="lang">HTML</span><span class="lang">CSS</span><span class="lang">JS</span><span class="liv">◆◆</span> Realizza senza framework un'applicazione per le attività della settimana, con un modulo per aggiungerle, schede in una griglia adattabile, tema chiaro e scuro, stato salvato nel browser e prove automatiche con Playwright.</p>

La pagina è HTML semantico con etichette per ogni campo e una regione `aria-live` che annuncia ai lettori di schermo il riepilogo aggiornato.

```html
<!doctype html>
<html lang="it">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Attività</title>
  <link rel="stylesheet" href="stile.css">
  <script type="module" src="app.js"></script>
</head>
<body>
  <header>
    <h1>Attività della settimana</h1>
    <p id="riepilogo" aria-live="polite"></p>
  </header>
  <main>
    <form id="nuova">
      <label for="titolo">Nuova attività</label>
      <input id="titolo" name="titolo" required maxlength="80"
             placeholder="es. ripassare il capitolo 8">
      <label for="materia">Materia</label>
      <select id="materia" name="materia">
        <option>Informatica</option><option>Sistemi</option><option>Reti</option>
      </select>
      <button type="submit">Aggiungi</button>
    </form>
    <ul id="attivita" class="schede"></ul>
  </main>
</body>
</html>
```

Il foglio di stile usa variabili per i colori, una media query per il tema scuro, flexbox per il modulo e grid per le schede; `clamp()` rende fluidi margini e titolo.

```css
*, *::before, *::after { box-sizing: border-box; }

:root { --sfondo: #fdfcf9; --testo: #1f2328; --scheda: #fff;
        --bordo: #d9d4c7; --accento: #1f4e79; --fatto: #2e6b3a; }
@media (prefers-color-scheme: dark) {
  :root { --sfondo: #16181c; --testo: #e6e6e6; --scheda: #22252b;
          --bordo: #3a3f47; --accento: #7fb2e5; --fatto: #7cc48a; }
}

body { margin: 0; font: 1rem/1.5 system-ui, sans-serif;
       background: var(--sfondo); color: var(--testo); }
header, main { max-width: 60rem; margin-inline: auto;
               padding: 1rem clamp(1rem, 4vw, 2rem); }
h1 { margin: 0; font-size: clamp(1.4rem, 4vw, 2rem); color: var(--accento); }

form { display: flex; flex-wrap: wrap; gap: .5rem; align-items: end; }
form label { flex-basis: 100%; font-weight: 600; }
form label[for="materia"] { flex-basis: auto; }
input, select, button { font: inherit; padding: .5rem .75rem;
                        border: 1px solid var(--bordo); border-radius: .4rem; }
input { flex: 1 1 16rem; }
button { background: var(--accento); color: #fff; border: 0; cursor: pointer; }
button:focus-visible, input:focus-visible { outline: 3px solid var(--accento);
                                            outline-offset: 2px; }

.schede { list-style: none; padding: 0; display: grid; gap: 1rem;
          grid-template-columns: repeat(auto-fill, minmax(15rem, 1fr)); }
.schede li { background: var(--scheda); border: 1px solid var(--bordo);
             border-radius: .6rem; padding: 1rem; display: flex;
             flex-direction: column; gap: .5rem; }
.schede .materia { font-size: .8rem; text-transform: uppercase; letter-spacing: .05em;
                   color: var(--accento); }
.schede .azioni { display: flex; gap: .5rem; margin-top: auto; }
.schede .azioni button { flex: 1; padding: .35rem; }
.schede button[data-azione="elimina"] { background: transparent; color: var(--testo);
                                        border: 1px solid var(--bordo); }
.completata .titolo { text-decoration: line-through; color: var(--fatto); }
```

Lo script tiene lo stato in un array, lo salva in `localStorage` e ridisegna l'elenco a ogni modifica con un solo `replaceChildren`; i dati letti dal browser vengono validati, perché potrebbero essere corrotti o modificati, e i testi inseriti dall'utente finiscono nel DOM solo come testo.

```javascript
// app.js - elenco di attività con stato salvato nel browser
const CHIAVE = "attivita-v1";
const elenco = document.querySelector("#attivita");
const modulo = document.querySelector("#nuova");
const riepilogo = document.querySelector("#riepilogo");

let attivita = carica();

function carica() {
  try {                                   // i dati salvati possono essere
    const dati = JSON.parse(localStorage.getItem(CHIAVE) ?? "[]");   // corrotti
    return Array.isArray(dati) ? dati.filter(valida) : [];
  } catch {
    return [];
  }
}

function valida(a) {
  return typeof a?.id === "string" && typeof a.titolo === "string"
      && typeof a.materia === "string" && typeof a.fatto === "boolean";
}

function salva() {
  localStorage.setItem(CHIAVE, JSON.stringify(attivita));
}

function disegna() {
  const voci = attivita.map((a) => {
    const li = document.createElement("li");
    li.dataset.id = a.id;
    li.classList.toggle("completata", a.fatto);
    const materia = document.createElement("span");
    materia.className = "materia";
    materia.textContent = a.materia;          // testo, mai innerHTML
    const titolo = document.createElement("span");
    titolo.className = "titolo";
    titolo.textContent = a.titolo;
    const azioni = document.createElement("div");
    azioni.className = "azioni";
    azioni.append(pulsante("fatto", a.fatto ? "Riapri" : "Fatto"),
                  pulsante("elimina", "Elimina"));
    li.append(materia, titolo, azioni);
    return li;
  });
  elenco.replaceChildren(...voci);          // un solo aggiornamento del DOM
  const fatte = attivita.filter((a) => a.fatto).length;
  riepilogo.textContent = `${fatte} di ${attivita.length} completate`;
}

function pulsante(azione, etichetta) {
  const b = document.createElement("button");
  b.type = "button";
  b.dataset.azione = azione;
  b.textContent = etichetta;
  return b;
}

modulo.addEventListener("submit", (evento) => {
  evento.preventDefault();                  // niente ricaricamento della pagina
  const dati = new FormData(modulo);
  const titolo = String(dati.get("titolo")).trim();
  if (!titolo) return;
  attivita.push({ id: crypto.randomUUID(), titolo,
                  materia: String(dati.get("materia")), fatto: false });
  salva();
  disegna();
  modulo.reset();
  modulo.titolo.focus();
});

elenco.addEventListener("click", (evento) => {        // delega degli eventi
  const b = evento.target.closest("button[data-azione]");
  if (!b) return;
  const id = b.closest("li").dataset.id;
  if (b.dataset.azione === "elimina")
    attivita = attivita.filter((a) => a.id !== id);
  else
    attivita = attivita.map((a) => (a.id === id ? { ...a, fatto: !a.fatto } : a));
  salva();
  disegna();
});

disegna();
```

La prova automatica avvia un piccolo server web, aggiunge tre attività (l'ultima con un titolo che contiene HTML malevolo), ne completa una, ricarica la pagina e cattura due schermate a larghezze diverse.

```python
"""Prova automatica dell'elenco di attività con Playwright."""
import http.server, threading, functools, sys
from playwright.sync_api import sync_playwright

cartella = sys.argv[1]
gestore = functools.partial(http.server.SimpleHTTPRequestHandler, directory=cartella)
server = http.server.ThreadingHTTPServer(("127.0.0.1", 8765), gestore)
threading.Thread(target=server.serve_forever, daemon=True).start()

with sync_playwright() as p:
    browser = p.chromium.launch()
    pagina = browser.new_page()
    pagina.goto("http://127.0.0.1:8765/index.html")
    for titolo, materia in [("Ripassare il capitolo 8", "Reti"),
                            ("Esercizi sui puntatori", "Informatica"),
                            ("<img src=x onerror=alert(1)>", "Sistemi")]:
        pagina.fill("#titolo", titolo)
        pagina.select_option("#materia", materia)
        pagina.click("form button")
    pagina.click("li:nth-child(1) button[data-azione=fatto]")
    print(pagina.text_content("#riepilogo"))
    pagina.reload()                                 # lo stato sopravvive
    print("dopo il ricaricamento:", pagina.text_content("#riepilogo"))
    print("immagini create dal titolo malevolo:", pagina.locator("li img").count())
    for larghezza, nome in [(1100, "desktop"), (390, "telefono")]:
        altezza = 400 if larghezza > 500 else 720
        pagina.set_viewport_size({"width": larghezza, "height": altezza})
        pagina.screenshot(path=f"attivita_{nome}.png")
    browser.close()
server.shutdown()
```

```text
$ python3 prova_attivita.py attivita
1 di 3 completate
dopo il ricaricamento: 1 di 3 completate
immagini create dal titolo malevolo: 0
```

<figure>
<img src="fig/c17_attivita.png" alt="">
<figcaption>Figura – L'applicazione delle attività a 1100 e a 390 pixel di larghezza: la griglia passa da tre colonne a una sola senza alcuna media query, grazie a <code>auto-fill</code> e <code>minmax</code>. Il titolo con l'HTML malevolo è mostrato come testo.</figcaption>
</figure>

Estensioni: aggiungere il trascinamento delle schede per riordinarle; filtrare per materia con i pulsanti e l'URL (`?materia=Reti`), mantenendo funzionante il tasto Indietro del browser con `history.pushState`; verificare l'accessibilità con lo strumento Lighthouse degli strumenti per sviluppatori.

### Dati esterni con TypeScript

<p class="esercizio"><span class="lang">TypeScript</span><span class="liv">◆◆</span> Ricevi un elenco di misure meteorologiche in JSON e trasformalo da <code>unknown</code> in un'unione discriminata di tipi verificati, scartando le misure non valide con un messaggio chiaro.</p>

Le funzioni `eOggetto` e `numeroFinito` sono *type guard*: restituiscono un booleano, ma il loro tipo (`x is number`) dice al compilatore che, quando restituiscono `true`, il valore ha quel tipo. Il risultato della validazione è un tipo `Esito`, che obbliga il chiamante a controllare `ok` prima di usare il valore.

```typescript
// meteo.ts - dati JSON esterni: dal tipo "unknown" a un tipo verificato

type Misura =
  | { tipo: "temperatura"; stazione: string; valore: number; unita: "C" }
  | { tipo: "pioggia"; stazione: string; millimetri: number }
  | { tipo: "guasto"; stazione: string; codice: string };

type Esito<T> = { ok: true; valore: T } | { ok: false; errore: string };

const eOggetto = (x: unknown): x is Record<string, unknown> =>
  typeof x === "object" && x !== null && !Array.isArray(x);

const numeroFinito = (x: unknown): x is number =>
  typeof x === "number" && Number.isFinite(x);

function validaMisura(x: unknown): Esito<Misura> {
  if (!eOggetto(x)) return { ok: false, errore: "non è un oggetto" };
  const { tipo, stazione } = x;
  if (typeof stazione !== "string" || stazione.length === 0)
    return { ok: false, errore: "stazione mancante" };
  switch (tipo) {
    case "temperatura":
      if (!numeroFinito(x.valore) || x.valore < -90 || x.valore > 60)
        return { ok: false, errore: `${stazione}: temperatura non valida` };
      return { ok: true, valore: { tipo, stazione, valore: x.valore, unita: "C" } };
    case "pioggia":
      if (!numeroFinito(x.millimetri) || x.millimetri < 0)
        return { ok: false, errore: `${stazione}: pioggia non valida` };
      return { ok: true, valore: { tipo, stazione, millimetri: x.millimetri } };
    case "guasto":
      if (typeof x.codice !== "string")
        return { ok: false, errore: `${stazione}: codice mancante` };
      return { ok: true, valore: { tipo, stazione, codice: x.codice } };
    default:
      return { ok: false, errore: `${stazione}: tipo sconosciuto ${String(tipo)}` };
  }
}

function descrivi(m: Misura): string {
  switch (m.tipo) {
    case "temperatura": return `${m.stazione}: ${m.valore.toFixed(1)} °C`;
    case "pioggia":     return `${m.stazione}: ${m.millimetri} mm di pioggia`;
    case "guasto":      return `${m.stazione}: GUASTO ${m.codice}`;
    default: {
      const nessuno: never = m;               // il compilatore verifica i casi
      return nessuno;
    }
  }
}

// in un'app reale: const grezzi: unknown = await (await fetch(url)).json();
const grezzi: unknown = JSON.parse(`[
  {"tipo": "temperatura", "stazione": "Torino", "valore": 7.25},
  {"tipo": "pioggia", "stazione": "Aosta", "millimetri": 12},
  {"tipo": "temperatura", "stazione": "Genova", "valore": "8"},
  {"tipo": "guasto", "stazione": "Bologna", "codice": "E42"},
  {"tipo": "temperatura", "stazione": "Trento", "valore": 812},
  {"tipo": "vento", "stazione": "Ancona", "velocita": 30},
  null
]`);

if (!Array.isArray(grezzi)) throw new Error("atteso un array");
const esiti = grezzi.map(validaMisura);
for (const e of esiti)
  console.log(e.ok ? "  " + descrivi(e.valore) : "! " + e.errore);

const temperature = esiti
  .flatMap((e) => (e.ok && e.valore.tipo === "temperatura" ? [e.valore.valore] : []));
console.log(`valide ${esiti.filter((e) => e.ok).length}/${esiti.length}, ` +
            `media temperature ${(temperature.reduce((a, b) => a + b, 0)
                                  / temperature.length).toFixed(2)} °C`);
```

```text
$ tsc -p . && node dist/meteo.js
  Torino: 7.3 °C
  Aosta: 12 mm di pioggia
! Genova: temperatura non valida
  Bologna: GUASTO E42
! Trento: temperatura non valida
! Ancona: tipo sconosciuto vento
! non è un oggetto
valide 3/7, media temperature 7.25 °C
```

La stazione di Genova invia la temperatura come stringa: senza la validazione, `"8"` sarebbe finito nella somma e, per la regola del `+` di JavaScript, avrebbe trasformato la media in una concatenazione di testo. Il controllo di esaustività funziona: cancellando il caso `"guasto"` da `descrivi`, la compilazione fallisce con `Type '{ tipo: "guasto"; … }' is not assignable to type 'never'`. Estensioni: riscrivere la validazione con la libreria Zod e confrontare lunghezza e messaggi d'errore; caricare i dati da un file con `fetch` in una pagina web; aggiungere un tipo di misura e osservare quali punti del codice il compilatore segnala.

### XSS e Content Security Policy

<p class="esercizio"><span class="lang">JS</span><span class="lang">Python</span><span class="liv">◆◆◆</span> Realizza con Node.js una pagina di ricerca vulnerabile a XSS basato sul DOM, la sua versione corretta e una versione con il codice vulnerabile ma protetta da una CSP con nonce; verifica automaticamente con Playwright in quali casi uno script malevolo viene eseguito.</p>

```javascript
// server.mjs - la stessa pagina di ricerca in tre versioni (solo per laboratorio!)
import { createServer } from "node:http";
import { randomBytes } from "node:crypto";

const pagina = (nonce, inserisci) => `<!doctype html>
<html lang="it"><head><meta charset="utf-8"><title>Catalogo</title></head>
<body>
  <h1>Catalogo della biblioteca</h1>
  <p id="esito"></p>
  <script nonce="${nonce}">
    const q = new URLSearchParams(location.search).get("cerca") ?? "";
    const esito = document.querySelector("#esito");
    ${inserisci}
  </script>
</body></html>`;

const varianti = {
  // DOM XSS: il parametro dell'URL diventa HTML
  "/vulnerabile": { codice: 'esito.innerHTML = "Risultati per: " + q;', csp: false },
  // correzione: il parametro diventa testo
  "/sicuro": { codice: 'esito.textContent = "Risultati per: " + q;', csp: false },
  // stesso codice vulnerabile, ma con una Content Security Policy rigorosa
  "/csp": { codice: 'esito.innerHTML = "Risultati per: " + q;', csp: true },
};

createServer((req, res) => {
  const url = new URL(req.url, "http://localhost");
  const v = varianti[url.pathname];
  if (!v) { res.writeHead(404).end(); return; }
  const nonce = randomBytes(16).toString("base64");      // nuovo a ogni risposta
  const intestazioni = { "Content-Type": "text/html; charset=utf-8" };
  if (v.csp)
    intestazioni["Content-Security-Policy"] =
      `default-src 'none'; script-src 'nonce-${nonce}'; base-uri 'none'`;
  res.writeHead(200, intestazioni).end(pagina(nonce, v.codice));
}).listen(8080, "127.0.0.1", () => console.log("http://127.0.0.1:8080"));
```

```python
"""Visita le tre varianti con un URL malevolo e verifica se lo script è eseguito."""
from urllib.parse import quote
from playwright.sync_api import sync_playwright

CARICO = "<img src=x onerror=\"document.title='COMPROMESSO'\">"

with sync_playwright() as p:
    browser = p.chromium.launch()
    for percorso in ("/vulnerabile", "/sicuro", "/csp"):
        pagina = browser.new_page()
        avvisi = []
        pagina.on("console", lambda m: avvisi.append(m.text))
        pagina.goto(f"http://127.0.0.1:8080{percorso}?cerca={quote(CARICO)}")
        pagina.wait_for_timeout(300)
        eseguito = pagina.title() == "COMPROMESSO"
        print(f"{percorso:<13} script eseguito: {'SÌ' if eseguito else 'no'}")
        print(f"{'':13} testo mostrato:  {pagina.text_content('#esito')!r}")
        for a in avvisi:
            print(f"{'':13} console: {a[:70]}…")
        pagina.close()
    browser.close()
```

```text
$ node server.mjs &
$ python3 attacca.py
/vulnerabile  script eseguito: SÌ
              testo mostrato:  'Risultati per: '
/sicuro       script eseguito: no
              testo mostrato:  'Risultati per: <img src=x onerror="document.title=…">'
/csp          script eseguito: no
              testo mostrato:  'Risultati per: '
              console: Executing inline event handler violates the following
                       Content Security Policy directive …
```

Nella versione vulnerabile il parametro diventa un elemento `<img>` con un indirizzo inesistente, e il suo gestore `onerror` viene eseguito: al posto di cambiare il titolo, un attaccante leggerebbe i dati della pagina o invierebbe richieste a nome dell'utente, e gli basterebbe far cliccare alla vittima un link preparato. Nella versione corretta lo stesso testo appare innocuo sullo schermo. Nella versione con CSP l'elemento viene creato, ma il browser si rifiuta di eseguire il gestore in linea, che non ha il nonce, e di caricare l'immagine, e lo segnala nella console: il bug c'è ancora, ma non è sfruttabile. È il significato di "difesa in profondità": la correzione del codice resta necessaria, e la CSP limita i danni degli errori che sfuggono.

Estensioni: aggiungere alla CSP la direttiva `report-uri` e un percorso del server che registri le segnalazioni; provare la stessa pagina con `require-trusted-types-for 'script'` e osservare l'errore sull'assegnazione a `innerHTML`; cercare con Burp Suite o OWASP ZAP le vulnerabilità di un'applicazione di prova come OWASP Juice Shop (capitolo 30).

## !Progetto del capitolo

!!! progetto "Progetto: il sito della classe, accessibile e sicuro"
    **Obiettivo.** Realizzare il sito di una classe o di un laboratorio scolastico come applicazione client in TypeScript, curando allo stesso modo accessibilità, prestazioni e sicurezza.

    **Requisiti funzionali.**

    1. Pagine per orario, compiti, materiali e avvisi, generate a partire da file JSON (o da un'API del capitolo 18) con validazione dei dati durante l'esecuzione.
    2. Ricerca istantanea nei materiali e filtri per materia, con lo stato riflesso nell'URL.
    3. Tema chiaro e scuro secondo le preferenze del sistema e con un selettore manuale ricordato dal browser.
    4. Funzionamento senza connessione per le pagine già visitate, con un Service Worker.
    5. Interfaccia adattabile da 320 pixel a schermi ampi, utilizzabile interamente da tastiera.

    **Requisiti di qualità.** Progetto con Vite e TypeScript in modalità `strict`; ESLint senza avvisi; test unitari con Vitest e test nel browser con Playwright; punteggio di almeno 95 in tutte le categorie di Lighthouse; verifica di conformità alle WCAG 2.2 livello AA, anche con un lettore di schermo (NVDA o VoiceOver).

    **Collegamento con la sicurezza.** Nessun uso di `innerHTML` con dati esterni; CSP rigorosa con nonce o hash, verificata con lo strumento CSP Evaluator; nessuno script di terze parti caricato da altri domini, oppure Subresource Integrity per ciascuno; `npm audit` senza vulnerabilità alte. Una relazione documenti le intestazioni di sicurezza scelte e il motivo di ciascuna.

    **Valutazione suggerita.** Funzionalità (25%), accessibilità (25%), sicurezza (25%), qualità del codice e test (25%).

## !Soluzioni degli esercizi di teoria

1. Analisi dell'HTML e costruzione del DOM, analisi del CSS e costruzione del CSSOM, albero di rendering, layout, pittura e composizione. Uno script normale interrompe l'analisi dell'HTML finché non è scaricato ed eseguito, e la pagina resta bianca. Con `defer` o `type="module"` lo script si scarica in parallelo e si esegue dopo l'analisi.
2. Il `<div>` non riceve il focus con il tasto Tab, non si attiva con Invio e Spazio, e non viene annunciato come pulsante dai lettori di schermo; inoltre non partecipa all'invio dei moduli.
3. No: la validazione nel browser si aggira modificando la pagina con gli strumenti per sviluppatori, inviando la richiesta con `curl` o con un programma. Il server deve validare ogni dato.
4. `#menu a` ha specificità (1, 0, 1); `nav.principale a:hover` ha (0, 2, 2), con una classe e una pseudo-classe. Vince `#menu a`, rosso, perché un identificatore pesa più di qualsiasi numero di classi.
5. Con `content-box`: 200 + 2 × 10 + 2 × 5 = 230 pixel di scatola, più 2 × 20 di margine = 270. Con `border-box`: la scatola è di 200 pixel (il contenuto si riduce a 170), più i margini = 240.
6. Flexbox per disporre elementi lungo una sola direzione (barre, gruppi di pulsanti, centrare un elemento); grid per layout in due dimensioni (pagina, gallerie, moduli allineati). Galleria: `display: grid; grid-template-columns: repeat(auto-fill, minmax(200px, 1fr)); gap: 1rem;`.
7. `"53"`, `2`, `true`, `"x"`, `"x"` (0 è falso per `||`), `0` (`??` sostituisce solo `null` e `undefined`).
8. Un solo gestore sul contenitore riceve, per risalita, gli eventi di tutti i figli, e individua l'elemento con `event.target.closest()`. Con mille elementi si risparmiano mille gestori, e gli elementi aggiunti in seguito sono gestiti automaticamente senza registrare nulla.
9. L'annotazione è solo un'affermazione del programmatore che il compilatore accetta: `json()` restituisce un valore di tipo `any`, e durante l'esecuzione i tipi non esistono, quindi un campo mancante o di tipo diverso non viene rilevato. Si rimedia trattando il risultato come `unknown` e validandolo con funzioni di controllo o una libreria come Zod.
10. Stessa origine solo la prima. La seconda ha schema diverso (`http`), la terza host diverso (`www.`), la quarta porta diversa (8443 invece di 443).
11. Qualsiasi sito può leggere le risposte dell'API con le credenziali dell'utente. Un attaccante prepara una pagina che esegue `fetch("https://api.example/profilo", { credentials: "include" })`: il browser invia i cookie della vittima, l'API risponde autorizzando l'origine dell'attaccante, e lo script legge i dati personali e li invia al proprio server.
12. Riflesso: un link `https://sito/cerca?q=<script>…` la cui risposta del server contiene il parametro non codificato. Memorizzato: un commento con uno script salvato nel database e mostrato a tutti i visitatori. Basato sul DOM: il codice client legge `location.hash` e lo inserisce con `innerHTML`, senza che il server veda mai il carico.
13. `'unsafe-inline'` autorizza tutti gli script in linea e i gestori di eventi negli attributi, cioè proprio ciò che un XSS inietta. Un nonce è un valore casuale, diverso a ogni risposta, indicato nella CSP e nell'attributo `nonce` degli script legittimi: solo quelli vengono eseguiti, e un attaccante non può indovinarlo.
14. `Secure`, perché sia inviato solo su HTTPS e non intercettabile in chiaro; `HttpOnly`, perché uno script iniettato con un XSS non possa leggerlo; `SameSite=Lax` o `Strict`, perché non venga inviato con le richieste originate da altri siti (CSRF); meglio ancora con il prefisso `__Host-`, che impedisce ai sottodomini di sovrascriverlo.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 30 ore: browser e HTML (5 ore), CSS e layout adattabile (7 ore), JavaScript e DOM (8 ore), TypeScript e strumenti (4 ore), sicurezza del client (6 ore), più il laboratorio.
    - **Gli strumenti per sviluppatori come lavagna**: modificare dal vivo gli stili, osservare il modello a scatole, mettere un punto di interruzione in uno script, leggere le intestazioni di una risposta. Nessun argomento del capitolo dovrebbe restare solo teorico.
    - **Prima senza framework**: un'applicazione completa in HTML, CSS e JavaScript "puri", come nel laboratorio, fa capire che cosa fanno davvero i framework e perché esistono; React o Vue si introducono dopo.
    - **Sicurezza in laboratorio**: OWASP Juice Shop e le PortSwigger Web Security Academy offrono esercizi graduati e legali su XSS, CORS e CSRF; il capitolo 30 riprende gli attacchi lato server.
    - **Errori comuni**: usare `==`; dimenticare il meta tag `viewport`; usare `innerHTML` per inserire testo; dimenticare `preventDefault` nell'invio dei moduli; confondere `||` e `??`; affidarsi alla validazione nel browser.
    - **Verifica**: esercizi 1–8 e 10 per lo scritto; 9 e 11–14 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- MDN Web Docs (developer.mozilla.org): il riferimento gratuito per HTML, CSS e JavaScript.
- D. Flanagan, *JavaScript: The Definitive Guide*, 7ª edizione, O'Reilly.
- M. Haverbeke, *Eloquent JavaScript*, 4ª edizione, No Starch Press (gratuito online).
- D. Vanderkam, *Effective TypeScript*, 2ª edizione, O'Reilly.
- OWASP, *Cross Site Scripting Prevention Cheat Sheet*; PortSwigger Web Security Academy.

