---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["VIVADO_Timing analysis.pdf#page=9", "VIVADO_Timing analysis.pdf#page=10", "VIVADO_Timing analysis.pdf#page=11"]
---

# Report Timing Summary e frequenza massima

## Definizione · [[VIVADO_Timing analysis.pdf#page=9|p. 9]]–[[VIVADO_Timing analysis.pdf#page=11|11]]

Interpretare lo slack dopo il routing.

## Spiegazione · [[VIVADO_Timing analysis.pdf#page=9|p. 9]]–[[VIVADO_Timing analysis.pdf#page=11|11]]

Dopo la sintesi i ritardi sono stime. Il routing, cui le slide attribuiscono tipicamente il 45–65% del totale, diventa noto dopo l'implementazione. Nel pannello **Report Timing Summary** si scelgono report e dettagli da visualizzare.

Controlla separatamente setup (MAX), hold (MIN) e larghezza degli impulsi richiesta da flip-flop, BRAM e DSP. Per il setup sottrai l'istante di arrivo da quello richiesto. Uno slack negativo indica quanto manca per rispettare il vincolo.

Aumenta progressivamente la frequenza e ripeti l'analisi fino alla comparsa di una violazione. Nel caso intra-clock, dal peggior slack di setup WNS si stima $T_{min}=T-\mathrm{WNS}$, quindi $f_{max} = 1/T_{min}$. Sottrarre un valore negativo allunga il periodo necessario. Con i valori del percorso precedente, se fosse il peggiore, si ritroverebbe $10-2=8$ ns.

![[asdi-l19-vivado-p10.jpg]]

## Perché importa

Dal periodo di clock al margine di setup e hold, fino alla misura del ritardo di un addizionatore.

## Connessioni

- [[setup-hold]] — argomento precedente.
- [[timing-adder]] — argomento successivo.
- [[vivado-timing-lezione]] — contesto della lezione.

## Fonti · [[VIVADO_Timing analysis.pdf#page=9|p. 9]]–[[VIVADO_Timing analysis.pdf#page=11|11]]

- [[vivado-timing-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
