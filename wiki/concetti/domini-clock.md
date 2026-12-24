---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["VIVADO_Timing analysis.pdf#page=1", "VIVADO_Timing analysis.pdf#page=2", "VIVADO_Timing analysis.pdf#page=3", "VIVADO_Timing analysis.pdf#page=4", "VIVADO_Timing analysis.pdf#page=5"]
---

# Vincoli e riferimenti di clock

## Definizione · [[VIVADO_Timing analysis.pdf#page=1|p. 1]]–[[VIVADO_Timing analysis.pdf#page=5|5]]

Distinguere clock primario, virtuale e generato.

## Spiegazione · [[VIVADO_Timing analysis.pdf#page=1|p. 1]]–[[VIVADO_Timing analysis.pdf#page=5|5]]

I vincoli guidano sintesi e implementazione. Alcuni, come il fanout massimo, si esprimono anche nel VHDL. Nel file XDC sono comandi Tcl eseguiti in sequenza. Per ridurre i tempi di percorso il tool tende ad avvicinare i blocchi e limitare il routing. Si specificano nell'ordine clock, porte di I/O, gruppi di clock e attraversamenti di dominio (CDC), infine eccezioni temporali.

- **Primario.** Il clock della scheda entra da `sysclk`, attraversa il buffer di ingresso e quello di clock e arriva ai registri. Definirlo al confine del progetto permette di includere l'intero ritardo di distribuzione e stabilire i rapporti di fase.
- **Virtuale.** Senza una sorgente fisica associata, `create_clock` fornisce un riferimento per modellare ad esempio un dispositivo esterno.
- **Generato.** Deriva da un master clock. Un MMCM o PLL può dividere o moltiplicare la frequenza, cambiare fase o duty cycle oppure invertire il segnale.

![[asdi-l19-vivado-p4-fig1.png]]

## Perché importa

Dal periodo di clock al margine di setup e hold, fino alla misura del ritardo di un addizionatore.

## Connessioni

- [[clock-xdc]] — argomento successivo.
- [[vivado-timing-lezione]] — contesto della lezione.

## Fonti · [[VIVADO_Timing analysis.pdf#page=1|p. 1]]–[[VIVADO_Timing analysis.pdf#page=5|5]]

- [[vivado-timing-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
