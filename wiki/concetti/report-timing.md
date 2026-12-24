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

**Lettura del Design Timing Summary di p. 10.**

| Controllo | Margine peggiore | Somma dei margini negativi | Estremi in violazione / verificati |
|---|---|---|---|
| Setup | WNS 0,066 ns | TNS 0,000 ns | 0 / 46285 |
| Hold | WHS 0,028 ns | THS 0,000 ns | 0 / 46285 |
| Larghezza impulsi | WPWS 3,000 ns | TPWS 0,000 ns | 0 / 15989 |

Tutti i vincoli indicati sono rispettati. Il margine più piccolo riguarda l’hold. Per stimare il periodo minimo si usa invece il margine di setup.

## Perché importa

Dal periodo di clock al margine di setup e hold, fino alla misura del ritardo di un addizionatore.

## Connessioni

- [[setup-hold]] — argomento precedente.
- [[timing-adder]] — argomento successivo.
- [[vivado-timing-lezione]] — contesto della lezione.

## Fonti · [[VIVADO_Timing analysis.pdf#page=9|p. 9]]–[[VIVADO_Timing analysis.pdf#page=11|11]]

- [[vivado-timing-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
