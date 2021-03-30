# Use Case UC1: Disegno funzione
### **Livello**: Obiettivo Utente
### **Attore Primario**: Utente disegnatore
### **Stakeholders e interessi**:
_Utente disegnatore_ : vuole osservare facilmente il grafico della funzione
### Scenario principale di successo:
1. Un utente inserisce una funzione in forma analitica.
2. Il sistema disegna il grafico della funzione, calcola gli zeri e gli estremanti.
3. L'utente può chiedere al sistema di calcolare la derivata e mostrarne il grafico approssimato.

### Estensioni:
a) Se il sistema fallisce:
1. L'appliazione chiede di inserire una nuova funzione
2. Seguire lo scenario principale di successo

### Requisiti speciali:
- interprete per l'acquisizione delle funzioni in forma analitica
- scala del grafico regolabile (zoom)
- livello di approsimazione a scelta dell'utente

# Use Case UC2: Plottare set di punti 
_(forma breve)_

Un utente inserisce un insieme di punti. Il sistema plotta i punti e crea una interpolazione degli stessi. Inoltre l'utente può specificare se preferisce un'interpolazione per spezzate oppure un'unica retta.


# Use Case UC3: Disegnare più funzioni
_(forma breve)_

Un utente può inserire un numero di funzioni maggiore di uno. Il sistema disegna il grafico di ogni funzione e ne evidenzia i punti di intersezione. 