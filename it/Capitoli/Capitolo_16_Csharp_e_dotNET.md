<p class="lead">C# è il linguaggio principale della piattaforma .NET di Microsoft: con esso si scrivono applicazioni aziendali e servizi web con ASP.NET Core, applicazioni desktop per Windows, app multipiattaforma, videogiochi con il motore Unity, e gran parte degli strumenti di amministrazione e di sicurezza dell'ecosistema Windows. Nato nel 2000 come risposta a Java, si è evoluto più rapidamente del suo modello e ha introdotto per primo tra i linguaggi più diffusi idee poi copiate ovunque, come LINQ e <code>async</code>/<code>await</code>. Dal 2016 .NET è open source e multipiattaforma, e gira su Linux e macOS quanto su Windows. Questo capitolo presenta la piattaforma, il linguaggio nella sua forma moderna e il suo ruolo particolare nella sicurezza dei sistemi Windows.</p>

!!! obiettivi "Obiettivi del capitolo"
    Al termine del capitolo saprai:

    - descrivere la piattaforma .NET: CLR, linguaggio intermedio, compilazione JIT e AOT, versioni LTS;
    - distinguere tipi valore e tipi riferimento, e usare i tipi riferimento annotati per i nulli;
    - progettare con classi, struct, record, proprietà, interfacce e pattern matching;
    - interrogare collezioni e database con LINQ, comprendendone l'esecuzione differita;
    - scrivere codice asincrono con `Task`, `async` e `await`, con annullamento e tempi massimi;
    - gestire le risorse con `IDisposable` e la memoria con `Span<T>`;
    - orientarti nell'ecosistema: ASP.NET Core, Entity Framework Core, Unity, PowerShell;
    - riconoscere i rischi di sicurezza tipici delle applicazioni .NET e il ruolo di .NET negli attacchi ai sistemi Windows.

## La piattaforma .NET

### Storia e versioni

Alla fine degli anni Novanta Microsoft aveva adottato Java con una propria macchina virtuale, ma una causa con Sun sull'aggiunta di estensioni proprietarie la costrinse ad abbandonarla. L'azienda decise allora di costruire una piattaforma propria: il **.NET Framework**, presentato nel 2000 e rilasciato nel 2002, con il nuovo linguaggio **C#** progettato da **Anders Hejlsberg**, già autore di Turbo Pascal e Delphi e, più tardi, di TypeScript. Il .NET Framework girava solo su Windows; il progetto indipendente **Mono** ne realizzò una versione per Linux e macOS, che divenne la base di Xamarin per le app mobili e del motore di videogiochi Unity.

Nel 2014 Microsoft rese open source .NET e nel 2016 pubblicò **.NET Core**, una riscrittura multipiattaforma, modulare e molto più veloce. Dal 2020, con **.NET 5**, le due linee sono state unificate in un'unica piattaforma chiamata semplicemente .NET, con una nuova versione ogni novembre: le versioni pari (.NET 6, 8, 10) sono a **supporto di lungo termine** (LTS, tre anni), quelle dispari a supporto standard, più breve. Il vecchio .NET Framework 4.8 resta incluso in Windows per le applicazioni esistenti, ma non riceve più nuove funzionalità. Gli esempi di questo capitolo usano .NET 10, la versione LTS uscita nel novembre 2025, con il linguaggio C# 14.

### CLR, linguaggio intermedio e compilazione

L'architettura di .NET è simile a quella di Java (capitolo 15). I compilatori dei linguaggi .NET, cioè C#, F# (funzionale, della famiglia ML) e Visual Basic, producono **assembly** (file `.dll` o `.exe`) che contengono **CIL** (*Common Intermediate Language*), un linguaggio intermedio per una macchina a pila, insieme a **metadati** completi su tipi, metodi e campi. Il **CLR** (*Common Language Runtime*) carica gli assembly, verifica il codice, gestisce la memoria con il garbage collector e compila il CIL in codice macchina con il JIT **RyuJIT**. Dalla versione 3 la compilazione è *a livelli* (*tiered*): un metodo viene prima compilato rapidamente senza ottimizzazioni e poi, se usato spesso, ricompilato con ottimizzazioni basate sul profilo raccolto durante l'esecuzione.

<figure>
<img src="fig/c16_clr.svg" alt="">
<figcaption>Figura – Dal sorgente all'esecuzione in .NET: il compilatore Roslyn produce un assembly con codice CIL e metadati; il CLR lo carica e lo compila con il JIT a livelli. Con Native AOT la compilazione in codice macchina avviene invece durante la pubblicazione, e l'eseguibile non richiede il runtime installato.</figcaption>
</figure>

In alternativa, **Native AOT** compila l'intera applicazione in codice macchina al momento della pubblicazione: l'eseguibile si avvia in pochi millisecondi, occupa meno memoria e non richiede .NET installato sul computer di destinazione, al prezzo di alcune limitazioni sulla riflessione e sul caricamento dinamico del codice. È adatto agli strumenti da riga di comando, ai microservizi e alle funzioni serverless.

La ricchezza dei metadati è una caratteristica distintiva di .NET: un assembly descrive completamente se stesso, e strumenti come **ILSpy** e **dnSpy** lo **decompilano** in un codice C# quasi identico all'originale, con i nomi di classi, metodi e variabili. È una comodità per il debug, e una conseguenza importante per la sicurezza: qualsiasi segreto o algoritmo contenuto in un'applicazione .NET distribuita è leggibile da chiunque, come mostra il laboratorio del capitolo.

### Strumenti

Il **.NET SDK** si usa dalla riga di comando con il comando `dotnet`: `dotnet new console` crea un progetto, `dotnet build` lo compila, `dotnet run` lo esegue, `dotnet test` esegue i test, `dotnet publish` prepara la distribuzione. Le librerie si installano dal repository **NuGet** con `dotnet add package`. Dalla versione 10 un singolo file `.cs` si esegue direttamente con `dotnet run programma.cs`, senza creare un progetto, come gli script di Python. Gli ambienti di sviluppo sono **Visual Studio** su Windows, **Rider** di JetBrains e **Visual Studio Code** con l'estensione C# Dev Kit. Ogni progetto è descritto da un file `.csproj` in formato XML, che indica la versione di .NET di destinazione, le opzioni del compilatore (per esempio `<Nullable>enable</Nullable>` e `<TreatWarningsAsErrors>true</TreatWarningsAsErrors>`) e le dipendenze NuGet; più progetti si raggruppano in una *soluzione*.

```text
dotnet new console -o Registro         # crea il progetto
cd Registro
dotnet add package Microsoft.Data.Sqlite
dotnet run                             # compila ed esegue
dotnet publish -c Release -r linux-x64 -p:PublishAot=true   # eseguibile nativo
```

## Il linguaggio C#

### Tipi valore e tipi riferimento

C# divide i tipi in due famiglie. I **tipi valore** (i numeri, `bool`, `char`, le enumerazioni e le **struct** definite dal programmatore) contengono direttamente i dati: un'assegnazione copia il valore, e vivono sullo stack o dentro l'oggetto che li contiene. I **tipi riferimento** (le **classi**, le stringhe, gli array, le interfacce, i delegati) vivono nell'heap gestito, e le variabili contengono un riferimento: un'assegnazione copia il riferimento, e i due nomi indicano lo stesso oggetto. A differenza di Java, quindi, il programmatore può definire tipi valore propri, ed è una delle ragioni per cui il codice .NET ad alte prestazioni può evitare quasi del tutto le allocazioni.

```csharp
struct PuntoV { public int X, Y; }          // tipo valore
class PuntoR { public int X, Y; }            // tipo riferimento

var a = new PuntoV { X = 1 };
var b = a;                                   // copia dei dati
b.X = 99;
Console.WriteLine(a.X);                      // 1

var c = new PuntoR { X = 1 };
var d = c;                                   // copia del riferimento
d.X = 99;
Console.WriteLine(c.X);                      // 99
```

I tipi numerici hanno dimensioni fisse (`int` a 32 bit, `long` a 64, `decimal` a 128 bit per i calcoli monetari esatti). Per impostazione predefinita l'overflow degli interi riparte dal minimo come in Java, ma in un blocco `checked` (o con l'opzione di compilazione corrispondente) solleva `OverflowException`. Gli indici degli array e delle collezioni sono sempre controllati: come in Java, un buffer overflow nel codice C# normale è impossibile. Il codice **`unsafe`**, che permette i puntatori, esiste per l'interoperabilità con il C e per casi estremi di prestazioni, e va abilitato esplicitamente nel progetto.

### Nulli e tipi riferimento annotati

Dal C# 8 un progetto può attivare i **tipi riferimento annotati per i nulli** (*nullable reference types*), oggi attivi per impostazione predefinita nei nuovi progetti. Come in Kotlin, `string` indica un riferimento che non dovrebbe mai essere nullo e `string?` uno che può esserlo; il compilatore segnala con un avviso l'uso di un `string?` senza controllo e l'assegnazione di `null` a un `string`. A differenza di Kotlin si tratta di avvisi e non di errori, e il controllo è solo statico, ma trattare quegli avvisi come errori (`<WarningsAsErrors>nullable</WarningsAsErrors>`) elimina quasi tutte le `NullReferenceException`. Gli operatori `?.`, `??` e `??=` hanno lo stesso significato visto in Kotlin.

### Classi, proprietà e record

Le classi C# hanno campi, metodi e **proprietà**: membri che si usano come campi ma sono implementati da metodi `get` e `set`, con cui si controllano accesso e validazione. Le proprietà automatiche (`public string Nome { get; set; }`) generano il campo nascosto; con `init` una proprietà si può impostare solo durante la creazione dell'oggetto, e con `required` diventa obbligatorio impostarla. Dal C# 12 i **costruttori primari** dichiarano i parametri del costruttore direttamente nell'intestazione della classe, e dal C# 14 la parola chiave `field` permette di aggiungere logica a una proprietà automatica senza dichiarare il campo.

I **record** (C# 9) sono tipi per i dati con uguaglianza per valore, `ToString` leggibile, scomposizione e copia con modifica tramite l'espressione `with`; esistono come classi (`record`) e come struct (`record struct`).

```csharp
public record Voto(string Studente, string Materia, int Valore)
{
    // C# 14: "field" è il campo nascosto; il controllo vale anche per "with"
    public int Valore { get; init => field = Valida(value); } = Valida(Valore);

    private static int Valida(int v) => v is >= 18 and <= 30
        ? v
        : throw new ArgumentOutOfRangeException(nameof(Valore), v, "voto non valido");
}

public class Registro(string classe)                 // costruttore primario
{
    private readonly List<Voto> voti = [];           // espressione di collezione
    public string Classe { get; } = classe;
    public void Aggiungi(Voto v) => voti.Add(v);
    public IReadOnlyList<Voto> Voti => voti;
}

var v1 = new Voto("Anna", "Reti", 28);
var v2 = v1 with { Valore = 30 };                    // copia con modifica
Console.WriteLine(v1 == new Voto("Anna", "Reti", 28));   // True: per valore
```

C# ha ereditarietà singola delle classi e implementazione multipla delle **interfacce**, che possono avere metodi predefiniti. I metodi sono **non virtuali** per impostazione predefinita, al contrario di Java: per poter essere ridefinito un metodo va dichiarato `virtual` nella classe base e `override` in quella derivata, e `sealed` impedisce di estendere una classe.

### Pattern matching

Il pattern matching di C# è tra i più completi dei linguaggi orientati agli oggetti: le espressioni `switch` e l'operatore `is` riconoscono tipi, costanti, intervalli relazionali (`>= 18`), combinazioni logiche (`and`, `or`, `not`), proprietà (`{ Valore: > 28 }`), posizioni dei record e sequenze (`[primo, .., ultimo]`).

```csharp
static string Giudizio(Voto v) => v switch
{
    { Valore: 30 } => "eccellente",
    { Valore: >= 27 } => "ottimo",
    { Materia: "Reti", Valore: < 21 } => "da ripassare: reti",
    { Valore: >= 18 and < 21 } => "sufficiente",
    _ => "buono",
};

static string Descrivi(int[] dati) => dati switch
{
    [] => "vuoto",
    [var unico] => $"solo {unico}",
    [var primo, .., var ultimo] => $"da {primo} a {ultimo}",
};
```

### Generici, delegati ed eventi

I **generici** di .NET sono **reificati**: a differenza di Java, il parametro di tipo esiste durante l'esecuzione, `List<int>` è una classe distinta da `List<string>`, e una lista di interi contiene davvero interi, senza boxing. I vincoli (`where T : IComparable<T>`, `where T : struct`, `where T : new()`) dichiarano i requisiti dei parametri, come i concetti del C++. Le **interfacce generiche matematiche** di .NET 7 permettono di scrivere un unico algoritmo numerico valido per tutti i tipi numerici.

I **delegati** sono tipi che rappresentano funzioni: `Func<int, int>` è una funzione da intero a intero, `Action<string>` una funzione che riceve una stringa e non restituisce nulla, `Predicate<T>` un predicato. Le lambda (`x => x * 2`) si convertono in delegati. Gli **eventi** sono delegati a cui più oggetti possono iscriversi, e implementano il modello osservatore usato dalle interfacce grafiche: `pulsante.Click += (s, e) => Salva();`. Il meccanismo è comodo ma ha un rischio poco noto: un oggetto iscritto a un evento di un oggetto più longevo resta raggiungibile finché non annulla l'iscrizione con `-=`, ed è una delle cause più frequenti di perdite di memoria nelle applicazioni .NET.

## LINQ

**LINQ** (*Language Integrated Query*), introdotto nel 2007 con C# 3, permette di interrogare qualsiasi fonte di dati con la stessa sintassi: collezioni in memoria, documenti XML, database relazionali. Esiste in due forme equivalenti: la **sintassi dei metodi**, una catena di operatori come gli stream di Java, e la **sintassi delle query**, simile a SQL, che il compilatore traduce nella prima.

```csharp
List<Voto> voti =
[
    new("Anna", "Reti", 28), new("Luca", "Reti", 24),
    new("Anna", "Basi di dati", 30), new("Luca", "Sistemi", 27),
];

var medie = voti
    .GroupBy(v => v.Studente)
    .Select(g => new { Studente = g.Key, Media = g.Average(v => v.Valore) })
    .OrderByDescending(x => x.Media);

var eccellenze = from v in voti                    // sintassi delle query
                 where v.Valore >= 28
                 orderby v.Studente
                 select $"{v.Studente} in {v.Materia}";
```

Gli operatori di LINQ seguono l'**esecuzione differita**: una query non viene eseguita quando la si definisce, ma quando la si scorre o la si materializza con `ToList`, `ToArray`, `Count` o `First`. Ogni nuova enumerazione riesegue la query da capo, il che è comodo (la query vede i dati aggiornati) ma può essere costoso o sorprendente se la fonte è lenta o cambia.

La caratteristica più potente di LINQ è che la stessa query può essere eseguita in modi diversi a seconda della fonte. Su una collezione in memoria (`IEnumerable<T>`) le lambda sono normali delegati, eseguiti uno per elemento. Su una fonte `IQueryable<T>`, come un `DbSet` di **Entity Framework Core**, le lambda vengono invece ricevute come **alberi di espressioni**, strutture dati che descrivono il codice (capitolo 5), e il fornitore li traduce in SQL da eseguire nel database. Lo stesso `voti.Where(v => v.Valore >= 28)` diventa così `SELECT … WHERE Valore >= 28`, con i parametri passati in modo sicuro.

<figure>
<img src="fig/c16_linq.svg" alt="">
<figcaption>Figura – La stessa query LINQ eseguita in due modi: su una lista in memoria gli operatori sono iteratori pigri concatenati, che elaborano un elemento alla volta; su un <code>IQueryable</code> di Entity Framework l'albero di espressioni viene tradotto in una query SQL parametrizzata ed eseguito dal database.</figcaption>
</figure>

## Programmazione asincrona

### Task, async e await

C# 5, nel 2012, introdusse **`async`** e **`await`**, il modello di programmazione asincrona poi adottato da JavaScript, Python, Rust, Kotlin (con altre parole chiave) e molti altri linguaggi. Un'operazione asincrona restituisce un **`Task`** (o `Task<T>` se produce un valore), che rappresenta un lavoro in corso. Un metodo dichiarato `async` può attendere un task con `await`: se il task non è ancora completato, il metodo **restituisce il controllo** al chiamante e il thread si libera; quando il task termina, l'esecuzione riprende dal punto dell'`await`, di solito su un thread del *thread pool*. Il compilatore trasforma il metodo in una macchina a stati, e il codice resta leggibile come se fosse sequenziale.

```csharp
static async Task<int> DimensioneAsync(HttpClient http, string url,
                                       CancellationToken ct)
{
    using var risposta = await http.GetAsync(url, ct);   // il thread si libera
    risposta.EnsureSuccessStatusCode();
    var corpo = await risposta.Content.ReadAsByteArrayAsync(ct);
    return corpo.Length;
}

using var http = new HttpClient { Timeout = TimeSpan.FromSeconds(10) };
string[] indirizzi = ["https://example.org", "https://example.com"];
int[] dimensioni = await Task.WhenAll(
    indirizzi.Select(u => DimensioneAsync(http, u, CancellationToken.None)));
```

`Task.WhenAll` attende più task avviati insieme, `Task.WhenAny` il primo che termina. L'**annullamento** è cooperativo: un `CancellationToken` viene passato lungo la catena delle chiamate, e le operazioni che lo ricevono si interrompono quando viene richiesto, per esempio allo scadere di un tempo massimo impostato con `CancellationTokenSource.CancelAfter`. I flussi asincroni (`IAsyncEnumerable<T>` con `await foreach`) producono sequenze di valori nel tempo, come le righe di una risposta lunga o i messaggi di una coda.

Le regole pratiche sono poche. Un metodo asincrono deve essere asincrono "fino in fondo": bloccare un task con `.Result` o `.Wait()` spreca un thread e, in alcuni contesti come le vecchie interfacce grafiche, causa uno stallo. I metodi `async void` vanno evitati, salvo per i gestori di eventi, perché le loro eccezioni non possono essere catturate dal chiamante. `HttpClient` va riusato invece di crearne uno per richiesta, per non esaurire le porte locali con connessioni lasciate in chiusura (capitolo 8).

### Parallelismo

Per il calcolo parallelo .NET offre la **Task Parallel Library**: `Parallel.For` e `Parallel.ForEach` distribuiscono le iterazioni di un ciclo sui core disponibili, `Parallel.ForEachAsync` combina parallelismo e operazioni asincrone con un grado di parallelismo massimo, e **PLINQ** (`voti.AsParallel()`) esegue le query LINQ in parallelo. Per la sincronizzazione ci sono l'istruzione `lock`, le classi `Interlocked` per le operazioni atomiche, e le collezioni concorrenti come `ConcurrentDictionary` e `Channel<T>`, una coda asincrona per i modelli produttore-consumatore.

## Memoria e risorse

### Il garbage collector generazionale

Il garbage collector di .NET è **generazionale**: si basa sull'osservazione empirica che la maggior parte degli oggetti muore giovane. Gli oggetti nuovi sono allocati nella **generazione 0**, che viene raccolta spesso e rapidamente; quelli che sopravvivono passano alla generazione 1 e poi alla 2, raccolte molto più di rado. Gli oggetti più grandi di 85 000 byte finiscono nel *Large Object Heap*, che non viene compattato di norma. Allocare in .NET è velocissimo, quasi quanto incrementare un puntatore, ma ogni allocazione avvicina la prossima raccolta: nel codice ad alte prestazioni si riducono le allocazioni con struct, `Span<T>`, pool di oggetti e `stackalloc`.

<figure>
<img src="fig/c16_gc.svg" alt="">
<figcaption>Figura – Il garbage collector generazionale di .NET: gli oggetti nascono nella generazione 0; a ogni raccolta i sopravvissuti vengono compattati e promossi alla generazione successiva, e le generazioni più vecchie, che cambiano raramente, vengono esaminate molto meno spesso.</figcaption>
</figure>

### IDisposable e using

Il garbage collector libera la memoria, ma non le altre risorse: file, connessioni di rete e di database, handle del sistema operativo. Le classi che possiedono risorse di questo tipo implementano **`IDisposable`**, con un metodo `Dispose` che le rilascia, e si usano con l'istruzione **`using`**, che chiama `Dispose` alla fine del blocco anche in caso di eccezione. La forma dichiarativa `using var f = File.OpenRead(percorso);` chiama `Dispose` alla fine del blocco che la contiene, come il RAII del C++. Per le risorse da rilasciare in modo asincrono esistono `IAsyncDisposable` e `await using`.

### Span e memoria senza copie

**`Span<T>`** e **`ReadOnlySpan<T>`** rappresentano una porzione contigua di memoria (un array, una stringa, memoria sullo stack o nativa) senza copiarla, con il controllo dei limiti a ogni accesso. Sono l'equivalente sicuro di una coppia puntatore e lunghezza del C, e il compilatore impedisce di conservarli nell'heap, dove potrebbero sopravvivere alla memoria a cui fanno riferimento: è una forma limitata delle regole di durata di Rust. Gran parte della libreria standard, dal parsing dei numeri alla codifica dei testi, accetta `ReadOnlySpan<char>` per lavorare su porzioni di stringhe senza allocarne di nuove.

```csharp
static int SommaCampi(ReadOnlySpan<char> riga)       // "12;7;30;5"
{
    int somma = 0;
    foreach (var intervallo in riga.Split(';'))      // nessuna stringa creata
        somma += int.Parse(riga[intervallo]);
    return somma;
}
```

## L'ecosistema .NET

### Web, dati, desktop e giochi

**ASP.NET Core** è il framework web di .NET, tra i più veloci nei confronti indipendenti. Offre le *minimal API*, in cui un servizio si scrive in poche righe, i controller MVC, le pagine Razor generate sul server e **Blazor**, che permette di scrivere interfacce web interattive in C# eseguito sul server o nel browser tramite WebAssembly (capitolo 18). Include l'autenticazione, l'autorizzazione, la protezione dei dati e la *dependency injection*, cioè il meccanismo con cui il framework fornisce a ogni componente gli oggetti di cui ha bisogno.

```csharp
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

var libri = new List<Libro> { new(1, "Il nome della rosa", "Eco") };

app.MapGet("/libri", () => libri);
app.MapGet("/libri/{id:int}", (int id) =>
    libri.FirstOrDefault(l => l.Id == id) is { } l
        ? Results.Ok(l)
        : Results.NotFound());

app.Run();

record Libro(int Id, string Titolo, string Autore);
```

**Entity Framework Core** è l'ORM di .NET: mappa le classi sulle tabelle di un database relazionale, traduce le query LINQ in SQL e gestisce le migrazioni dello schema (capitolo 19). Per le applicazioni desktop ci sono **WPF** e **Windows Forms** su Windows e **.NET MAUI** e **Avalonia** per le applicazioni multipiattaforma. Nei videogiochi, C# è il linguaggio di programmazione del motore **Unity**, uno dei più usati al mondo, e del motore open source **Godot**, accanto al suo linguaggio nativo. I test si scrivono con **xUnit**, **NUnit** o **MSTest**.

### PowerShell e l'amministrazione di Windows

**PowerShell** (capitolo 20) è costruito su .NET: i suoi comandi restituiscono oggetti .NET, e uno script può creare qualsiasi classe della libreria, caricare un assembly e perfino compilare al volo codice C#. Gran parte dell'amministrazione dei sistemi Windows, di Active Directory e di Microsoft 365 passa per PowerShell e quindi, indirettamente, per .NET.

## .NET e la sicurezza

### Le vulnerabilità tipiche delle applicazioni

Come Java, .NET elimina gli errori di memoria nel codice gestito, e le vulnerabilità delle applicazioni sono soprattutto di tipo logico e di iniezione.

- **Deserializzazione**: `BinaryFormatter`, il serializzatore binario storico, permetteva le stesse catene di gadget viste in Java (lo strumento ysoserial.net ne raccoglie decine) ed è stato dichiarato obsoleto in .NET 5 e rimosso del tutto in .NET 9. Problemi simili riguardano `Json.NET` con `TypeNameHandling` attivo, che legge dai dati il nome della classe da creare. Il serializzatore moderno `System.Text.Json` non lo fa.
- **Iniezione SQL**: LINQ con Entity Framework produce query parametrizzate, ma `FromSqlRaw` con una stringa concatenata no; si usa `FromSql` con una stringa interpolata, che Entity Framework trasforma automaticamente in parametri.
- **Segreti nel codice e nei file di configurazione**: stringhe di connessione e chiavi API in `appsettings.json` finiscono nei repository. In sviluppo si usa lo strumento *user secrets*, in produzione variabili d'ambiente o un servizio come Azure Key Vault. E poiché gli assembly si decompilano facilmente, un segreto in un'applicazione distribuita agli utenti non è mai segreto.
- **Crittografia e casualità**: `System.Random` non è adatto ai segreti, si usa `RandomNumberGenerator`; per proteggere dati come cookie e token ASP.NET Core offre la **Data Protection API**, che gestisce le chiavi e la loro rotazione.
- **Validazione degli input e autorizzazione**: le *minimal API* e i controller associano automaticamente i dati delle richieste ai parametri, e un oggetto che riceve più proprietà del dovuto (per esempio `IsAdmin`) permette la *mass assignment*; si usano classi distinte per i dati in ingresso.

### .NET negli attacchi ai sistemi Windows

.NET ha un ruolo particolare nella sicurezza offensiva. Poiché il .NET Framework è presente su ogni Windows, e un assembly può essere caricato direttamente in memoria da un array di byte senza mai essere scritto su disco (`Assembly.Load`), C# è diventato dalla metà degli anni Dieci il linguaggio preferito per gli strumenti dei red team e, purtroppo, di molti attaccanti reali. Strumenti come **Rubeus** (attacchi a Kerberos), **Seatbelt** (raccolta di informazioni sulla macchina), **SharpHound** (il raccoglitore di BloodHound per Active Directory) e **Certify** (attacchi ai servizi di certificati) sono scritti in C# e vengono eseguiti in memoria dalle piattaforme di comando e controllo (capitoli 32 e 35).

I difensori hanno risposto con **AMSI** (*Antimalware Scan Interface*), che dal .NET Framework 4.8 permette all'antivirus di esaminare ogni assembly caricato da memoria, con il registro degli eventi di PowerShell e con il tracciamento degli eventi del CLR tramite ETW, che i sistemi EDR usano per accorgersi del caricamento di assembly sospetti. È un esempio della rincorsa continua tra attacco e difesa: per ogni meccanismo di rilevamento sono state pubblicate tecniche per aggirarlo, e i difensori aggiungono nuovi controlli.

!!! sicurezza "Decompilare per analizzare"
    La facilità con cui si decompilano gli assembly è una risorsa per l'analista: un malware scritto in .NET si legge in ILSpy o dnSpy quasi come il sorgente originale, a meno che non sia stato **offuscato**, cioè trasformato con strumenti che rinominano classi e metodi con nomi senza senso, cifrano le stringhe e complicano il flusso di controllo. Esistono a loro volta strumenti di de-offuscamento, come de4dot, per i protettori più diffusi. L'analisi dei malware .NET è un'abilità di base per chi lavora in un SOC o nella risposta agli incidenti (capitolo 34).

## !Riepilogo

- .NET è una piattaforma open source e multipiattaforma, con una versione ogni novembre e versioni LTS pari; i compilatori producono assembly con CIL e metadati, che il CLR compila con il JIT a livelli, oppure Native AOT compila in anticipo.
- I tipi valore (struct) contengono i dati, i tipi riferimento (classi) vivono nell'heap; i tipi riferimento annotati distinguono `string` da `string?`.
- Proprietà, record con `with`, costruttori primari, espressioni di collezione e un pattern matching molto ricco rendono il C# moderno conciso; i generici sono reificati.
- LINQ interroga qualsiasi fonte con la stessa sintassi; l'esecuzione è differita, e con `IQueryable` le espressioni vengono tradotte in SQL.
- `async` e `await` con `Task` e `CancellationToken` sono il modello della programmazione asincrona; il codice asincrono non va bloccato con `.Result`.
- Il garbage collector è generazionale; `IDisposable` e `using` rilasciano le altre risorse; `Span<T>` permette di lavorare sulla memoria senza copie né allocazioni.
- ASP.NET Core, Entity Framework Core, Unity e PowerShell sono i pilastri dell'ecosistema.
- I rischi tipici sono la deserializzazione (`BinaryFormatter` è stato rimosso), l'iniezione SQL con `FromSqlRaw`, i segreti nel codice e la *mass assignment*; gli assembly si decompilano facilmente, e .NET è largamente usato negli strumenti di attacco ai sistemi Windows, contrastati da AMSI ed ETW.

## !Esercizi di teoria

<p class="esercizio"><span class="liv">◆</span> <b>1.</b> Che differenza c'è tra .NET Framework e .NET? Quale scegliere per un nuovo progetto e perché?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>2.</b> Che cosa contiene un assembly? Perché un assembly .NET si decompila molto più fedelmente di un eseguibile scritto in C++?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>3.</b> Quali vantaggi e quali limiti ha Native AOT rispetto alla compilazione JIT?</p>
<p class="esercizio"><span class="liv">◆</span> <b>4.</b> Che cosa stampa questo codice? Che cosa cambierebbe se <code>Contatore</code> fosse una classe?</p>

```csharp
struct Contatore { public int N; public void Incrementa() => N++; }

var a = new Contatore();
var b = a;
b.Incrementa();
Console.WriteLine($"{a.N} {b.N}");
```

<p class="esercizio"><span class="liv">◆◆</span> <b>5.</b> Confronta i generici di C# con quelli di Java: che cosa significa che sono reificati, e quale vantaggio di prestazioni ne deriva per una <code>List&lt;int&gt;</code>?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>6.</b> Che cos'è l'esecuzione differita di LINQ? Che cosa stampa il codice seguente?</p>

```csharp
var numeri = new List<int> { 1, 2, 3 };
var pari = numeri.Where(n => n % 2 == 0);
numeri.Add(4);
Console.WriteLine(pari.Count());
```

<p class="esercizio"><span class="liv">◆◆◆</span> <b>7.</b> Spiega la differenza tra <code>IEnumerable&lt;T&gt;</code> e <code>IQueryable&lt;T&gt;</code> in Entity Framework. Perché <code>db.Utenti.AsEnumerable().Where(u => u.Attivo)</code> può essere molto più lento di <code>db.Utenti.Where(u => u.Attivo)</code>?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>8.</b> Che cosa succede al thread quando un metodo esegue <code>await</code> su un'operazione di rete non ancora completata? Perché <code>task.Result</code> va evitato?</p>
<p class="esercizio"><span class="liv">◆</span> <b>9.</b> A che cosa servono <code>IDisposable</code> e <code>using</code>, se c'è già il garbage collector?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>10.</b> Perché il garbage collector di .NET è generazionale? Su quale osservazione si basa?</p>
<p class="esercizio"><span class="liv">◆◆</span> <b>11.</b> Trova le vulnerabilità e correggile.</p>

```csharp
var nome = Request.Query["nome"];
var utenti = db.Utenti.FromSqlRaw($"SELECT * FROM Utenti WHERE Nome = '{nome}'");
var token = new Random().Next().ToString();
```

<p class="esercizio"><span class="liv">◆◆</span> <b>12.</b> Che cos'è la <em>mass assignment</em>? Come la si evita in un'API ASP.NET Core?</p>
<p class="esercizio"><span class="liv">◆◆◆</span> <b>13.</b> Perché C# è diventato il linguaggio preferito per molti strumenti dei red team su Windows? Quali meccanismi usano i difensori per rilevarne l'uso?</p>
<p class="esercizio"><span class="liv">◆</span> <b>14.</b> Che cosa sono i tipi riferimento annotati per i nulli (<i>nullable reference types</i>)? Come aiutano a prevenire le <code>NullReferenceException</code>, e quale limite hanno?</p>

## !Laboratorio di programmazione

I programmi del laboratorio sono file singoli, eseguibili con `dotnet run nomefile.cs` con .NET 10 o successivo, senza creare un progetto.

### Analisi di un registro di accessi con LINQ

<p class="esercizio"><span class="lang">C#</span><span class="liv">◆◆</span> Analizza un registro di accessi a un sistema e individua gli indirizzi con più tentativi falliti, le probabili compromissioni (molti fallimenti seguiti da un accesso riuscito) e gli accessi fuori dall'orario di lavoro.</p>

È il tipo di regola di correlazione che un SIEM applica di continuo ai registri di un'organizzazione (capitolo 33). Il programma usa un letterale stringa grezzo su più righe, un record con un metodo di lettura che scarta le righe non valide, le tuple con nome, la sintassi dei metodi e quella delle query di LINQ con la clausola `let`.

```csharp
// accessi.cs - analisi di un registro di accessi con LINQ
// eseguire con: dotnet run accessi.cs
using System.Globalization;

var righe = """
    2026-03-12T08:01:10 anna     192.168.1.20  OK
    2026-03-12T08:02:44 luca     192.168.1.31  FALLITO
    2026-03-12T08:02:51 luca     192.168.1.31  OK
    2026-03-12T09:15:00 admin    203.0.113.7   FALLITO
    2026-03-12T09:15:02 admin    203.0.113.7   FALLITO
    2026-03-12T09:15:03 root     203.0.113.7   FALLITO
    2026-03-12T09:15:05 admin    203.0.113.7   FALLITO
    2026-03-12T09:15:06 test     203.0.113.7   FALLITO
    2026-03-12T09:15:08 admin    203.0.113.7   OK
    2026-03-12T23:47:30 bea      198.51.100.4  OK
    riga corrotta
    """.Split('\n', StringSplitOptions.RemoveEmptyEntries
                     | StringSplitOptions.TrimEntries);

List<Accesso> accessi = [.. righe.Select(Accesso.Leggi).OfType<Accesso>()];
Console.WriteLine($"{accessi.Count} accessi validi su {righe.Length} righe\n");

// 1. tentativi falliti per indirizzo, dal più attivo
var falliti = accessi
    .Where(a => !a.Riuscito)
    .GroupBy(a => a.Ip)
    .Select(g => (Ip: g.Key, Tentativi: g.Count(),
                  Utenti: string.Join(",", g.Select(a => a.Utente).Distinct())))
    .OrderByDescending(x => x.Tentativi);
foreach (var (ip, n, utenti) in falliti)
    Console.WriteLine($"{ip,-14} {n} falliti  utenti provati: {utenti}");

// 2. forza bruta: almeno 4 fallimenti dallo stesso IP in 60 secondi,
//    seguiti da un accesso riuscito (probabile compromissione)
var sospetti =
    from a in accessi
    where a.Riuscito
    let finestra = accessi.Where(p => p.Ip == a.Ip && !p.Riuscito
                                 && p.Istante < a.Istante
                                 && a.Istante - p.Istante <= TimeSpan.FromSeconds(60))
    where finestra.Count() >= 4
    select $"ALLARME {a.Istante:HH:mm:ss} {a.Utente} da {a.Ip} " +
           $"dopo {finestra.Count()} fallimenti";
Console.WriteLine();
foreach (var s in sospetti)
    Console.WriteLine(s);

// 3. accessi riusciti fuori dall'orario di lavoro (prima delle 7 o dopo le 20)
var fuoriOrario = accessi.Where(a => a.Riuscito && a.Istante.Hour is < 7 or >= 20);
foreach (var a in fuoriOrario)
    Console.WriteLine($"FUORI ORARIO {a.Istante:HH:mm} {a.Utente} da {a.Ip}");

record Accesso(DateTime Istante, string Utente, string Ip, bool Riuscito)
{
    public static Accesso? Leggi(string riga)
    {
        var c = riga.Split(' ', StringSplitOptions.RemoveEmptyEntries);
        if (c.Length != 4 || !DateTime.TryParse(c[0], CultureInfo.InvariantCulture,
                                                 DateTimeStyles.None, out var t))
            return null;                       // riga non valida: scartata
        return new Accesso(t, c[1], c[2], c[3] == "OK");
    }
}
```

```text
$ dotnet run accessi.cs
10 accessi validi su 11 righe

203.0.113.7    5 falliti  utenti provati: admin,root,test
192.168.1.31   1 falliti  utenti provati: luca

ALLARME 09:15:08 admin da 203.0.113.7 dopo 5 fallimenti
FUORI ORARIO 23:47 bea da 198.51.100.4
```

La regola sulla forza bruta ha un costo quadratico, perché per ogni accesso riuscito scorre tutto il registro: va bene per qualche migliaio di righe, non per i milioni di eventi al giorno di un'azienda. Estensioni: rendere lineare la ricerca ordinando gli eventi per indirizzo e tempo e usando una finestra scorrevole; leggere il registro da un file con `File.ReadLines`; aggiungere la regola del "viaggio impossibile", cioè due accessi riusciti dello stesso utente da paesi diversi a pochi minuti di distanza.

### Verifiche concorrenti con limite e tempo massimo

<p class="esercizio"><span class="lang">C#</span><span class="liv">◆◆</span> Verifica in parallelo lo stato di sei servizi, con al massimo tre verifiche contemporanee, un tempo massimo complessivo di un secondo e una gestione separata di errori e scadenze.</p>

Le verifiche sono simulate con `Task.Delay`, ma la struttura è quella di un vero sistema di monitoraggio: basta sostituire il ritardo con una richiesta HTTP o una connessione TCP. Il semaforo limita la concorrenza, il `CancellationTokenSource` con scadenza annulla tutto ciò che non ha finito in tempo, e il blocco `finally` garantisce che il semaforo venga rilasciato in ogni caso.

```csharp
// controlli.cs - verifiche concorrenti con limite, tempo massimo e annullamento
using System.Diagnostics;

(string Nome, int Millisecondi, bool Fallisce)[] servizi =
[
    ("dns", 120, false), ("web", 300, false), ("posta", 250, true),
    ("database", 180, false), ("vpn", 5000, false), ("backup", 400, false),
];

using var limite = new SemaphoreSlim(3);                 // al massimo 3 insieme
using var scadenza = new CancellationTokenSource(TimeSpan.FromSeconds(1));
var cronometro = Stopwatch.StartNew();

var compiti = servizi.Select(s => VerificaAsync(s.Nome, s.Millisecondi, s.Fallisce,
                                                limite, scadenza.Token));
string[] esiti = await Task.WhenAll(compiti);

foreach (var e in esiti)
    Console.WriteLine(e);
Console.WriteLine($"tempo totale: {cronometro.Elapsed.TotalSeconds:F1} s");

static async Task<string> VerificaAsync(string nome, int ms, bool fallisce,
                                        SemaphoreSlim limite, CancellationToken ct)
{
    try
    {
        await limite.WaitAsync(ct);
        try
        {
            await Task.Delay(ms, ct);                    // simula la verifica di rete
            if (fallisce)
                throw new InvalidOperationException("connessione rifiutata");
            return $"{nome,-9} OK      ({ms} ms)";
        }
        finally
        {
            limite.Release();                            // sempre, anche se fallisce
        }
    }
    catch (OperationCanceledException)
    {
        return $"{nome,-9} TIMEOUT (oltre il tempo massimo)";
    }
    catch (Exception e)
    {
        return $"{nome,-9} ERRORE  {e.Message}";
    }
}
```

```text
$ dotnet run controlli.cs
dns       OK      (120 ms)
web       OK      (300 ms)
posta     ERRORE  connessione rifiutata
database  OK      (180 ms)
vpn       TIMEOUT (oltre il tempo massimo)
backup    OK      (400 ms)
tempo totale: 1.0 s
```

Sequenzialmente le verifiche richiederebbero più di sei secondi; con tre alla volta, le cinque veloci finiscono in meno di mezzo secondo, e solo la VPN viene interrotta alla scadenza. Un errore in una verifica non ferma le altre, perché ogni task gestisce le proprie eccezioni e restituisce un esito. Estensioni: sostituire il ritardo con `TcpClient.ConnectAsync` su porte reali di `localhost`; ripetere le verifiche ogni dieci secondi con `PeriodicTimer`; riportare gli esiti man mano che arrivano con `Task.WhenEach` (.NET 9).

### Tipi valore, tipi riferimento e allocazioni

<p class="esercizio"><span class="lang">C#</span><span class="liv">◆◆</span> Misura il tempo e la memoria allocata per creare e sommare dieci milioni di punti rappresentati come classe e come struct, e per elaborare un testo CSV con <code>string.Split</code> e con <code>Span</code>.</p>

```csharp
// memoria.cs - tipi valore, tipi riferimento e allocazioni
using System.Diagnostics;

const int N = 10_000_000;

Misura("array di class", () =>
{
    var punti = new PuntoC[N];
    for (int i = 0; i < N; i++)
        punti[i] = new PuntoC(i, i);                 // un oggetto nell'heap per punto
    long s = 0;
    foreach (var p in punti)
        s += p.X + p.Y;
    return s;
});

Misura("array di struct", () =>
{
    var punti = new PuntoS[N];                       // un unico blocco contiguo
    for (int i = 0; i < N; i++)
        punti[i] = new PuntoS(i, i);
    long s = 0;
    foreach (var p in punti)
        s += p.X + p.Y;
    return s;
});

string csv = string.Join(';', Enumerable.Range(1, 1000));

Misura("Split su string", () =>
{
    long s = 0;
    for (int r = 0; r < 2000; r++)
        foreach (var campo in csv.Split(';'))        // una stringa per campo
            s += int.Parse(campo);
    return s;
});

Misura("Split su Span", () =>
{
    long s = 0;
    ReadOnlySpan<char> riga = csv;
    for (int r = 0; r < 2000; r++)
        foreach (var intervallo in riga.Split(';'))  // nessuna allocazione
            s += int.Parse(riga[intervallo]);
    return s;
});

static void Misura(string nome, Func<long> lavoro)
{
    lavoro();                                        // riscaldamento del JIT
    GC.Collect();
    long byteIniziali = GC.GetAllocatedBytesForCurrentThread();
    int gc0 = GC.CollectionCount(0);
    var t = Stopwatch.StartNew();
    long risultato = lavoro();
    t.Stop();
    double mb = (GC.GetAllocatedBytesForCurrentThread() - byteIniziali) / 1e6;
    int raccolte = GC.CollectionCount(0) - gc0;
    Console.WriteLine($"{nome,-17} {t.ElapsedMilliseconds,5} ms {mb,7:F1} MB " +
                      $"{raccolte,3} GC gen0  ({risultato})");
}

record class PuntoC(int X, int Y);
readonly record struct PuntoS(int X, int Y);
```

```text
$ dotnet run -c Release memoria.cs
array di class      302 ms   320.0 MB   2 GC gen0  (99999990000000)
array di struct      35 ms    80.0 MB   0 GC gen0  (99999990000000)
Split su string      67 ms    79.9 MB   0 GC gen0  (1001000000)
Split su Span        31 ms     0.0 MB   0 GC gen0  (1001000000)
```

L'array di classi alloca dieci milioni di oggetti separati, ciascuno con un'intestazione di 16 byte e un riferimento di 8 nell'array: 320 MB e codice dieci volte più lento, anche perché i punti sono sparsi nella memoria invece che contigui. L'array di struct è un unico blocco di 80 MB, 8 byte per punto. Allo stesso modo `Split` crea due milioni di stringhe temporanee, mentre la versione con `Span` lavora sulla stringa originale senza allocare nulla. Il numero di raccolte è basso perché il garbage collector adatta la dimensione della generazione 0 alla quantità di memoria disponibile; su un sistema con poca memoria le differenze sarebbero ancora maggiori. Estensioni: ripetere le misure con la libreria BenchmarkDotNet, lo strumento standard per i *benchmark* in .NET; provare una struct grande (dieci campi) e osservare quando la copia dei valori comincia a costare più dell'allocazione.

### Che cosa rivela un assembly

<p class="esercizio"><span class="lang">C#</span><span class="liv">◆◆</span> Compila una piccola libreria che contiene, per errore, una chiave API e un indirizzo di servizio, e scrivi un programma che legga i metadati dell'assembly senza eseguirlo, elencando tipi, metodi, campi, costanti e stringhe letterali.</p>

```csharp
namespace Licenze;

// ERRORE DA NON COMMETTERE: segreti scritti nel codice di un'applicazione
// distribuita agli utenti
public static class Licenza
{
    private const string ChiaveApi = "sk_live_51Hq9TzR3xKeY7cD0pQ";
    private static readonly string Server = "https://licenze.example.org/v2";

    public static bool Verifica(string codice) =>
        codice.Length == 16 && codice.StartsWith("EDU-") && codice[^1] == 'Z';

    public static string Intestazione() => $"Bearer {ChiaveApi} @ {Server}";
}
```

Il programma di ispezione usa le classi di `System.Reflection.Metadata`, incluse nel runtime, che leggono direttamente le tabelle dei metadati del formato PE. Le stringhe letterali del codice sono raccolte nell'heap `#US` (*user strings*) dell'assembly.

```csharp
// ispeziona.cs - che cosa rivela un assembly .NET senza eseguirlo
// uso: dotnet run ispeziona.cs -- percorso/Libreria.dll
using System.Reflection.Metadata;
using System.Reflection.Metadata.Ecma335;
using System.Reflection.PortableExecutable;

using var file = File.OpenRead(args[0]);
using var pe = new PEReader(file);
MetadataReader md = pe.GetMetadataReader();

Console.WriteLine("== tipi e metodi ==");
foreach (var ht in md.TypeDefinitions)
{
    var tipo = md.GetTypeDefinition(ht);
    string nome = md.GetString(tipo.Name);
    if (nome == "<Module>")
        continue;
    Console.WriteLine($"{md.GetString(tipo.Namespace)}.{nome}");
    foreach (var hm in tipo.GetMethods())
    {
        var metodo = md.GetMethodDefinition(hm);
        Console.WriteLine($"   metodo {md.GetString(metodo.Name)}");
    }
    foreach (var hf in tipo.GetFields())
    {
        var campo = md.GetFieldDefinition(hf);
        string valore = "";
        var costante = campo.GetDefaultValue();
        if (!costante.IsNil)                     // const: il valore è nei metadati
        {
            var blob = md.GetBlobReader(md.GetConstant(costante).Value);
            valore = " = \"" + blob.ReadUTF16(blob.Length) + "\"";
        }
        Console.WriteLine($"   campo  {md.GetString(campo.Name)}{valore}");
    }
}

// l'heap #US contiene tutte le stringhe letterali usate dal codice
Console.WriteLine("== stringhe letterali ==");
var h = MetadataTokens.UserStringHandle(1);
while (!h.IsNil)
{
    string s = md.GetUserString(h);
    if (s.Length > 0)
        Console.WriteLine($"   \"{s}\"");
    h = md.GetNextHandle(h);
}
```

```text
$ dotnet build -c Release Licenze
$ dotnet run ispeziona.cs -- Licenze/bin/Release/net10.0/Licenze.dll
== tipi e metodi ==
Licenze.Licenza
   metodo Verifica
   metodo Intestazione
   metodo .cctor
   campo  ChiaveApi = "sk_live_51Hq9TzR3xKeY7cD0pQ"
   campo  Server
== stringhe letterali ==
   "EDU-"
   "Bearer sk_live_51Hq9TzR3xKeY7cD0pQ @ "
   "https://licenze.example.org/v2"
```

Una cinquantina di righe bastano per estrarre la chiave due volte: come costante nei metadati e dentro una stringa che il compilatore ha già concatenato. La stringa `"EDU-"` rivela anche una parte della logica di verifica delle licenze, e un decompilatore come ILSpy mostrerebbe il metodo `Verifica` per intero. La lezione vale per qualsiasi applicazione distribuita agli utenti, in qualsiasi linguaggio: con `strings` su un eseguibile C o con `jadx` su un'app Android si ottiene lo stesso risultato (capitolo 22). I segreti stanno sul server; il client riceve solo credenziali personali e revocabili. Estensioni: aprire l'assembly con ILSpy e confrontare il codice decompilato con il sorgente; offuscarlo con uno strumento gratuito e ripetere l'analisi.

## !Progetto del capitolo

!!! progetto "Progetto: un servizio di raccolta degli eventi di sicurezza"
    **Obiettivo.** Realizzare con ASP.NET Core e C# un piccolo servizio che riceva eventi di sicurezza da più macchine, li memorizzi e applichi regole di rilevamento configurabili.

    **Requisiti funzionali.**

    1. Un'API HTTP (minimal API) che riceva eventi in JSON (macchina, istante, tipo, utente, indirizzo, esito), con validazione rigorosa e classi distinte per i dati in ingresso.
    2. Autenticazione delle macchine con una chiave API per macchina, memorizzata come hash e revocabile.
    3. Memorizzazione con Entity Framework Core su SQLite, con migrazioni.
    4. Almeno quattro regole di rilevamento scritte con LINQ (forza bruta, accessi fuori orario, nuovo amministratore, viaggio impossibile), eseguite in un servizio in background con `PeriodicTimer`.
    5. Un'interfaccia di consultazione degli allarmi, con Razor Pages o Blazor, protetta da autenticazione.

    **Requisiti di qualità.** Tipi annotati per i nulli attivi con avvisi trattati come errori; test con xUnit per le regole e test di integrazione con `WebApplicationFactory`; segreti fuori dal codice (user secrets in sviluppo, variabili d'ambiente in produzione); analisi delle dipendenze con `dotnet list package --vulnerable`.

    **Collegamento con la sicurezza.** Una relazione con il modello delle minacce del servizio (che cosa accade se una macchina monitorata viene compromessa e invia eventi falsi, o se il servizio viene sommerso di richieste) e le contromisure adottate, come il limite di frequenza delle richieste di ASP.NET Core.

    **Valutazione suggerita.** Funzionalità (30%), qualità delle regole di rilevamento (25%), sicurezza del servizio (25%), test e relazione (20%).

## !Soluzioni degli esercizi di teoria

1. Il .NET Framework è la piattaforma originale, solo per Windows, oggi in manutenzione nella versione 4.8; .NET (già .NET Core) è la piattaforma moderna, open source, multipiattaforma e più veloce, che riceve le nuove funzionalità. Per un nuovo progetto si sceglie .NET, preferibilmente l'ultima versione LTS.
2. Codice CIL, metadati completi su tipi, membri, firme e riferimenti, le stringhe letterali e le risorse. Il CIL è di alto livello e i metadati conservano nomi e struttura, quindi un decompilatore ricostruisce un codice molto vicino all'originale; il codice macchina prodotto da un compilatore C++ ottimizzante ha perso nomi, tipi e struttura, e si ricostruisce solo in parte.
3. Vantaggi: avvio quasi istantaneo, meno memoria, nessun runtime da installare, nessun costo di compilazione durante l'esecuzione, codice più difficile da decompilare. Limiti: niente caricamento dinamico di assembly, riflessione limitata, eseguibile specifico per una piattaforma, ottimizzazioni guidate dal profilo dell'esecuzione non disponibili.
4. Stampa `0 1`: `b = a` copia la struct, e l'incremento modifica solo la copia. Con una classe stamperebbe `1 1`, perché `a` e `b` farebbero riferimento allo stesso oggetto.
5. Il tipo dei parametri esiste durante l'esecuzione: `List<int>` e `List<string>` sono tipi distinti, e la riflessione conosce i loro argomenti. Il JIT genera codice specializzato per i tipi valore, quindi una `List<int>` contiene interi veri in un array contiguo, senza boxing; in Java una `List<Integer>` contiene riferimenti a oggetti `Integer` separati.
6. La query non viene eseguita quando è definita, ma ogni volta che viene enumerata. Stampa `2`: al momento di `Count` la lista contiene già il 4.
7. Con `IQueryable` le condizioni vengono tradotte in SQL ed eseguite dal database, che restituisce solo le righe necessarie usando gli indici. `AsEnumerable` sposta l'elaborazione in memoria: il database restituisce l'intera tabella, che viene trasferita e filtrata nel programma, con un costo enorme per tabelle grandi.
8. Il metodo restituisce un task incompleto al chiamante e il thread torna libero di eseguire altro lavoro; quando l'operazione termina, il resto del metodo viene eseguito, di solito su un thread del pool. `task.Result` blocca il thread fino al completamento, sprecandolo, e in un contesto di sincronizzazione a thread singolo può causare uno stallo: il task attende di riprendere su quel thread, che sta aspettando il task.
9. Il garbage collector libera solo la memoria gestita, e in un momento imprevedibile. File, socket, connessioni al database e handle del sistema sono risorse limitate che vanno rilasciate subito e in modo deterministico: `Dispose` lo fa, e `using` garantisce che venga chiamato anche in caso di eccezione.
10. Si basa sull'ipotesi generazionale: la maggior parte degli oggetti muore poco dopo essere stata creata. Raccogliendo spesso solo la generazione 0, piccola e piena di oggetti morti, il collector libera molta memoria con poco lavoro, ed esamina raramente gli oggetti di lunga durata.
11. Iniezione SQL: la stringa interpolata viene costruita prima di arrivare a `FromSqlRaw`, che la esegue così com'è. Correzione: `db.Utenti.FromSql($"SELECT * FROM Utenti WHERE Nome = {nome}")`, che trasforma l'interpolazione in un parametro, o meglio `db.Utenti.Where(u => u.Nome == nome)`. Token prevedibile: `Random` non è crittografico e restituisce un intero a 31 bit; si usa `RandomNumberGenerator.GetHexString(32)` o `Convert.ToBase64String(RandomNumberGenerator.GetBytes(32))`.
12. È l'assegnazione automatica dei dati di una richiesta a tutte le proprietà di un oggetto, comprese quelle che l'utente non dovrebbe poter impostare (ruolo, saldo, proprietario). Si evita usando per l'input classi dedicate (DTO) che contengono solo i campi ammessi, e copiando esplicitamente i valori nel modello.
13. Il .NET Framework è presente su ogni Windows, gli assembly si possono caricare ed eseguire da memoria senza toccare il disco, e C# offre accesso completo sia alle API di Windows sia alle librerie .NET per LDAP, Kerberos e i servizi di Active Directory. I difensori usano AMSI, che permette all'antivirus di esaminare gli assembly caricati da memoria, gli eventi ETW del CLR raccolti dagli EDR, il registro degli script di PowerShell e le regole di controllo delle applicazioni come App Control for Business.
14. Con l'opzione attiva, un tipo come `string` indica un riferimento che non deve mai essere nullo e `string?` uno che può esserlo; il compilatore segue il flusso del programma e segnala con un avviso ogni dereferenziazione di un valore che potrebbe essere nullo e ogni assegnazione di `null` a un tipo non annotato, così che l'errore emerge durante lo sviluppo invece che in esecuzione. Il limite è che si tratta solo di analisi statica e di avvisi: in esecuzione non cambia nulla, e i valori che arrivano da codice non annotato, dalla deserializzazione o dall'operatore `!` possono ancora essere nulli.

## !Per l'insegnante

!!! aula "Suggerimenti per le lezioni"
    - **Tempi**: circa 24 ore: piattaforma e strumenti (3 ore), tipi, classi, record e pattern matching (6 ore), LINQ (4 ore), asincronia (4 ore), memoria ed ecosistema (3 ore), sicurezza (4 ore), più il laboratorio.
    - **Un file, un programma**: i file eseguibili con `dotnet run` e le istruzioni di primo livello permettono di iniziare senza classi, progetti e `static void Main`, come in Python; i progetti veri si introducono con il primo esercizio di più file.
    - **Il confronto con Java**: chi ha già seguito il capitolo 15 apprezza un'ora dedicata alle differenze (struct, generici reificati, proprietà, metodi non virtuali, LINQ contro stream, eccezioni non controllate).
    - **Unity come motivazione**: per molti studenti scrivere il comportamento di un personaggio in Unity è il primo contatto con C#, e un piccolo gioco può diventare un progetto interdisciplinare.
    - **Decompilare in classe**: aprire con ILSpy un programma scritto dagli studenti stessi mostra in modo indimenticabile perché i segreti non vanno nel codice.
    - **Errori comuni**: confondere tipi valore e riferimento; bloccare il codice asincrono con `.Result`; enumerare più volte una query costosa; dimenticare `using` sulle risorse; ignorare gli avvisi sui nulli.
    - **Verifica**: esercizi 1–6, 9 e 10 per lo scritto; 7, 8 e 11–13 per l'orale; il progetto come valutazione del modulo.

## !Letture consigliate

- J. Albahari, *C# 12 in a Nutshell*, O'Reilly. Il riferimento completo sul linguaggio e sulla libreria.
- J. Skeet, *C# in Depth*, 4ª edizione, Manning. L'evoluzione del linguaggio spiegata in profondità.
- A. Lock, *ASP.NET Core in Action*, 3ª edizione, Manning.
- K. Kokosa, *Pro .NET Memory Management*, 2ª edizione, Apress. Garbage collector, allocazioni e prestazioni.
- La documentazione ufficiale su learn.microsoft.com/dotnet, con i percorsi di apprendimento gratuiti.

