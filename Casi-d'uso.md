# Use Case UC1: Disegno funzione
**Portata**: Calcolatrice grafica per funzioni ad una variabile

**Livello**: Obiettivo Utente

**Attore Primario**: Utente disegnatore

**Stakeholders e interessi**:

* _Utente disegnatore_ : vuole osservare facilmente il grafico della funzione

**Scenario principale di successo**:

1. L'utente disegnatore inserisce una funzione in forma chiusa .
2. La calcolatrice grafica determina delle coordinate, calcola gli zeri e gli estremanti.
3. La calcolatrice grafica plotta le coordinate, ed evidenzia gli zeri e gli estremanti.
4. L'utente disegnatore richiede alla calcolatrice grafica di calcolare la derivata.
5. La calcolatrice plotta il grafico della funzione derivata.

**Estensioni**:

a] In qualsiasi moemento la calcolatrice lancia un'eccezione :
1. L'interfaccia utente chiede di inserire una nuova funzione, annulando la precedente (specificando la causa dell'errore: sintassi, definizione errata...)
1. Seguire lo scenario principale di successo.

4.a] L'utente ha la possiilità di richiedere derivate di ogni ordine, purchè esista.


**Requisiti speciali**:
- supporto per la notazione matematica
- internalizzazione della lingua sul testo visualizzato
- scala del grafico regolabile (zoom)
- livello di approsimazione a scelta dell'utente.

# Use Case UC2: Plottare set di punti 
_(forma breve)_

L'utente disegnatore inserisce un insieme di punti. La calcolatrice grafica plotta i punti e crea una interpolazione degli stessi. Inoltre l'utente può specificare se preferisce un'interpolazione per spezzate oppure un'unica retta (line of best fit).


# Use Case UC3: Disegnare più funzioni
_(forma breve)_

L'utente disegnatore inserisce un numero di funzioni maggiore di uno. La calcolatrice disegna il grafico di ogni funzione e ne evidenzia i punti di intersezione. 