---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["VIVADO_Timing analysis.pdf#page=12", "VIVADO_Timing analysis.pdf#page=13", "VIVADO_Timing analysis.pdf#page=14"]
---

# Misura di un circuito combinatorio

## Definizione · [[VIVADO_Timing analysis.pdf#page=12|p. 12]]–[[VIVADO_Timing analysis.pdf#page=14|14]]

Inserire registri ai due lati del sommatore.

## Spiegazione · [[VIVADO_Timing analysis.pdf#page=12|p. 12]]–[[VIVADO_Timing analysis.pdf#page=14|14]]

Il sommatore originale riceve A, B e cin e restituisce sum e cout. Manca una coppia di fronti fra cui valutare l'operazione.

1. R_in campiona i due operandi e il riporto entrante. Le sue uscite alimentano l'Adder.
2. Durante il ciclo, la rete combinatoria produce somma e riporto.
3. R_out acquisisce entrambi i risultati. Nello schema i due registri condividono clock, reset ed enable.

Si ottiene così un percorso temporizzabile da R_in a R_out che il tool può ottimizzare in base al periodo richiesto. Per isolare il contributo combinatorio occorre distinguere nel percorso anche i tempi dei registri.

![[asdi-l19-vivado-p14-fig1.png]]

## Perché importa

Dal periodo di clock al margine di setup e hold, fino alla misura del ritardo di un addizionatore.

## Connessioni

- [[report-timing]] — argomento precedente.
- [[vivado-timing-lezione]] — contesto della lezione.

## Fonti · [[VIVADO_Timing analysis.pdf#page=12|p. 12]]–[[VIVADO_Timing analysis.pdf#page=14|14]]

- [[vivado-timing-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
