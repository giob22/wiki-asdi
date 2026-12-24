---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["VIVADO_Timing analysis.pdf#page=8"]
---

# Setup e hold tra FF1 e FF2

## Definizione · [[VIVADO_Timing analysis.pdf#page=8|p. 8]]

Calcolo del margine sul percorso da registro a registro.

## Spiegazione · [[VIVADO_Timing analysis.pdf#page=8|p. 8]]

**Setup, percorso più lento.** FF2 richiede il dato stabile 1 ns prima del fronte successivo.

1. Il fronte di lancio è a 0 ns e quello di cattura a 10 ns. La scadenza è $10-1=9$ ns.
2. FF1 impiega 1 ns a commutare. Logica e collegamenti richiedono altri 6 ns. Il dato arriva dopo $1+6=7$ ns.
3. Il margine di setup è $9-7=2$ ns. Nel modello della figura il periodo minimo è $1+6+1=8$ ns, quindi la frequenza limite è $1/(8\cdot10^{-9})=125$ MHz.

**Hold, percorso più veloce.** Ora conta lo stesso fronte. Il vecchio dato deve restare stabile dopo il campionamento. Se il nuovo dato attraversa troppo rapidamente FF1 e la logica può sovrascriverlo. Perciò Vivado verifica i ritardi minimi per hold e massimi per setup. I 2 ns calcolati sopra misurano il solo margine di setup.

![[asdi-l19-vivado-p8-fig1.png]]

![[asdi-l19-vivado-p8-fig2.png]]

## Perché importa

Dal periodo di clock al margine di setup e hold, fino alla misura del ritardo di un addizionatore.

## Connessioni

- [[clock-xdc]] — argomento precedente.
- [[report-timing]] — argomento successivo.
- [[vivado-timing-lezione]] — contesto della lezione.

## Fonti · [[VIVADO_Timing analysis.pdf#page=8|p. 8]]

- [[vivado-timing-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
