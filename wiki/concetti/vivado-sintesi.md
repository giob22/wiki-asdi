---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["VIVADO_System-level design flow.pdf#page=5", "VIVADO_System-level design flow.pdf#page=6"]
---

# Sintesi e vincoli XDC

## Definizione · [[VIVADO_System-level design flow.pdf#page=5|p. 5]]–[[VIVADO_System-level design flow.pdf#page=6|6]]

Passare dalla descrizione RTL alla netlist tecnologica.

## Spiegazione · [[VIVADO_System-level design flow.pdf#page=5|p. 5]]–[[VIVADO_System-level design flow.pdf#page=6|6]]

La sintesi riceve RTL e file **XDC**. I vincoli fisici assegnano pin, posizioni assolute o relative di LUT, registri e RAM, e configurazioni del dispositivo. Quelli temporali definiscono le frequenze richieste. Se mancano, per i collegamenti il tool ottimizza lunghezza e congestione senza un obiettivo di periodo.

Il risultato è una **netlist**. Nel technology schematic cerca le LUT, la logica di riporto e gli IOB che realizzano le operazioni viste nello schema RTL. I report stimano area (percentuale di risorse utilizzate), ritardo e potenza. I collegamenti fisici devono ancora essere definiti.

![[asdi-l18-vivado-p5-fig1.png]]

## Perché importa

Come leggere gli schemi RTL e tecnologico e seguire sintesi, placement e routing.

## Connessioni

- [[vivado-rtl]] — argomento precedente.
- [[vivado-implementazione]] — argomento successivo.
- [[vivado-flusso-lezione]] — contesto della lezione.

## Fonti · [[VIVADO_System-level design flow.pdf#page=5|p. 5]]–[[VIVADO_System-level design flow.pdf#page=6|6]]

- [[vivado-flusso-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
