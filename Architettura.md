# TL;DR:

I principali sottosistemi o macro-aree del progetto sono:

**Controllo**: mediante un facade controller che viene chiamato dai metodi di input, e che notifica i suoi osservatori.

* Facade controllers esposti: Calculator
* Interfacce esposte: CalculatorListener

**Modello**: Segue il pattern  Composite. 
* "Tutto è una FunctionIF".

* Interfacce esposte: FunctionIF

**Parser**: converte un'espressione infissa in una lista postfissa, assembla un oggetto FunctionIF.

* Metodi esposti: Parser.parseAndBuild(), (chiamato soltanto dal controller).

**View**: Le sue componenti principali implementano l'interfaccia CalculatorListener. Le sue componenti di input chiamano il facade controller Calculator per passargli l'input dell'utente.

**Persistenza**: utilizza dei "file di configurazione dinamici e osservabili".

* Oggetti esposti: Module
* Singleton esposti: ModuleManager

## **_(fine TL;DR)_**






# CONTROLLO:

Il controllo è mantenuto attraverso la classe **Calculator**, 
che è una "blackboard osservabile".

Calculator fa anche da **facade controller**, in quanto viene chiamato direttamente dai componenti di input dell'interfaccia utente.

Calculator notifica i suoi **CalculatorListeners**, quando accade un "cambiamento rilevante".

![Controller UML](https://github.com/IngSW-unipv/Progetto-L21/blob/main/images/controller_uml.png)


Un esempio di "cambiamento rilevante" può essere l'invocazione del metodo addFunction() di Calculator, da parte di un elemento dell'interfaccia utente.

In questo caso, Calculator notifica tutti i suoi CalcutorListeners, passandogli la FunctionIF aggiunta.

Ciascun CalcutorListener può poi decidere cosa farsene della nuova FunctionIF che riceve.


Per esempio: GraphPanel plotta la FunctionIF, mostrandola sul grafico.

InsertedFunctionsPanel crea un nuovo bottone per ciascuna FunctionIF plottata, con delle opzioni quali "rimuovi", "differenzia", "salva"...



# MODELLO:

## FunctionIF:

FunctionIF è l'interfaccia centrale del modello.

FunctionIF è l'archetipo di tutto ciò che si vorrebbe poter fare con una funzione, e prescrive metodi per ottenere: valore puntuale, campionamenti, derivata, calcolo zeri...

FunctionIF è l'equivalente di "ComponentIF" in uno schema che s'ispira al pattern Composite.

Infatti, FunctionIF può essere implementata da un oggetto "foglia" (Constant, Variable), come da un oggetto "composto" (UnaryFunction, BinaryFunction, composizione di FunctionIF, prodotto fra FunctionIF, derivata di prodotto di FunctionIF ecc...). 


![Model Hierarchy](https://github.com/IngSW-unipv/Progetto-L21/blob/main/images/model_hierarchy.png)


Le operazioni di derivazione e semplificazione, vengono eseguite ricorsivamente e polimorficamente. Il "base-case" corrisponde al valore di ritorno di una "foglia", cioè di una Constant o una Variable.


## FunctionAB:

Una classe degna di nota nella gerarchia delle FunctionIF è la classe astratta FunctionAB.

Da questa classe ereditano tutte le implementazioni di FunctionIF, visto che implementa un insieme di comportamenti comuni a tutti i possibili tipi di FunctionIF.

A titolo d'esempio:

* Campionamento della funzione

* Caching dell'ultimo campione richiesto per ottimizzazione delle prestazioni

* Confronto delle FunctionIF per espressione

* Calcolo di un hash intero basato sull'espressione, (usato poi per scegliere il colore della funzione sul grafico).

* Creazione, se necessario, dello ZeroFinder e del CriticalPointsFinder di una funzione, e adattamento dei loro metodi all'interfaccia FunctionIF.


## CriticalPointsFinder:

CriticalPointsFinder ha un'interfaccia molto semplice, e una singola implementazione. Dato che sfrutta qualunque ZeroFinder si trovi nella derivata di una FunctionIF.


## ZeroFinder:

ZeroFinderIF, invece, è stata concepita con in mente la possibilità di più implementazioni.

Segue debolmente il pattern "Strategy".

Esiste uno ZeroFinderBuilder che permette di scegliere un'implementazione da istanziare.

Ciascuna implementazione può basarsi su un singolo algoritmo di calcolo degli zeri, o una combinazione di diversi.



# PARSING:

Un'altra componente fondamentale del progetto è quella che si occupa di convertire dell'input valido dell'utente, immesso in forma di stringa, in un oggetto utilizzabile FunctionIF del modello.

![parser and controller](https://github.com/IngSW-unipv/Progetto-L21/blob/main/images/controller_and_parser.png)

## Parser:


Il parser si appoggia ad una [libreria](https://github.com/scijava/parsington) esterna per ottenere una lista postfissa dall'espressione in forma infissa inserita dall'utente. 

La lista postfissa ottenuta dal metodo di libreria viene formattata per adattarla al Builder.


## Builder:

Dopo che il Parser ha ottenuto una lista postfissa, la passa al Builder.

Il Builder analizza ciascun "token" della lista, e fa uso di tre Stack (servono per gestire le chiamate annidate di funzioni) per assemblare gradualmente un oggetto FunctionIF composto di arbitraria complessità, informalmente soprannominato "oggettone". Tale "oggettone" viene poi restituito al Parser.


Il Parser viene invocato indirettamente, attraverso un metodo del facade controller Calculator.


# VIEW:

Come già menzionato, i principali componenti dell'interfaccia utente implementano l'IF CalculatorListener.

Quest'interfaccia permette a Calculator di notificare in modo semplice qualsiasi CalculatorListener di:


* L'aggiunta di una funzione da parte dell'utente
* La rimozione...
* Un errore generato dal Parser.

Calculator non deve sapere che tipo di listeners sono in ascolto, e il polimorfismo può essere sfruttato lasciando a ciascuna implementazione di CalculatorListener la decisione di cosa fare col messaggio ricevuto.


A oggi CalculatorListener è implementato da:

* GraphPanel
* InsertedFunctionsPanel
* TextualScanning (la nostra shell UI sperimentale)

## GraphPanel: disegno di una funzione

Il disegno vero e proprio di una funzione avviene nella classe GraphPanel. Appena GraphPanel viene notificato dell'aggiunta di una FunctionIF e la riceve, la aggiunge alla sua lista interna di FunctionIF da plottare. 

Ogni FunctionIF da plottare viene campionata (avvalendosi del metodo d'interfaccia getSamples()). Dopo il campionamento si ottiene una lista di Coordinate, che sono valori (a virgola mobile) su un grafico Cartesiano. 

Dette Coordinate, per essere plottate su un pannello, devono essere convertite da GraphPanel in Point, applicando una trasformazione lineare che mappa il punto Cartesiano in un pixel sul pannello. 


# PERSISTENZA:

Questo progetto fa uso di un insieme di "dizionarii persistenti e osservabili", o "file di configurazione" chiamati "Module".

Alcuni vengono creati dinamicamente per salvare le preferenze in locale, e altri si possono sideloadare per estendere le funzionalità dell'applicazione.

## Supporto lingue e altre preferenze

Questi moduli permettono un certo grado di flessibilità nelle preferenze dell'utente da far vivere oltre il runtime, quali:

* la lingua dell'applicazione
* il colore del grafico
* e molto altro...

## Funzioni personalizzate:

In aggiunta a ciò, questo sistema viene sfruttato per permettere all'utente di salvare le funzioni che definisce, per riciclarle in qualsiasi espressione futura.

## Cronologia

La funzionalità di "cronologia" delle funzioni inserite è implementata allo stesso modo.



 








































