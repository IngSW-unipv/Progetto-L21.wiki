# Use Case UC1: Disegno una o più funzioni
**Portata**: Calcolatrice grafica per funzioni ad una variabile

**Livello**: Obiettivo Utente

**Attore Primario**: Utente disegnatore

**Stakeholders e interessi**:

* _Utente disegnatore_ : vuole osservare facilmente il grafico della funzione

**Scenario principale di successo**:

1. L'utente disegnatore inserisce una funzione in forma chiusa.
2. La calcolatrice grafica determina delle coordinate, calcola gli zeri e gli estremanti.
3. La calcolatrice grafica plotta le coordinate, ed evidenzia gli zeri e gli estremanti.
4. L'utente disegnatore richiede alla calcolatrice grafica di inserire un'altra funzione.
5. E si ripetono i passi 1-4.

**Estensioni**:

a] In qualsiasi momento la calcolatrice lancia un'eccezione :
1. L'interfaccia utente chiede di inserire una nuova funzione, annulando la precedente (specificando la causa dell'errore: sintassi, definizione errata...)
1. Seguire lo scenario principale di successo.

3.a] L'utente disegnatore ha la possibilità di richiedere alla calcolatrice grafica di mostrare o non mostrare gli zeri e gli estremanti

b] L'utente disegnsatore ha la possibilità di cambiare la lingua e i colori della finestra della calcolatrice

**Requisiti speciali**:
- supporto per la notazione matematica
- internalizzazione della lingua sul testo visualizzato
- scala del grafico regolabile (zoom)
- livello di approsimazione a scelta dell'utente.


# Use Case UC2: Disegno della derivata
_(forma breve)_

L'utente disegnatore inserisce una funzione. La calcolatrice grafica traccia il disegno della curva e permette all'utente disegnatore di calcolare e disegnare la derivata dell'espressione inserita.