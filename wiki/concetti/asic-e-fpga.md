---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["1-Introduzione al corso ASDi.pdf#page=4"]
---

# Tecnologie ASIC e FPGA

## Definizione · [[1-Introduzione al corso ASDi.pdf#page=4|p. 4]]

Confrontare realizzazione dedicata e riconfigurabile.

## Spiegazione · [[1-Introduzione al corso ASDi.pdf#page=4|p. 4]]

| ASIC | FPGA |
|---|---|
| Funzione specifica fissata in fabbrica, produzione di grandi volumi | Blocchi riconfigurabili e interconnessioni programmabili dall'utilizzatore, prototipazione e volumi ridotti |

- Entrambi si progettano attraverso HDL (tipicamente Verilog e VHDL). La slide osserva che Verilog/SystemVerilog è più usato per ASIC, VHDL più diffuso negli FPGA e in Europa.
- La decisione progettuale è legata all'uso: una rete di porte ottima in ASIC non è necessariamente ottima nel mapping per FPGA.

![[asdi-l6-1-introduzione-p4-fig1.png]]

## Perché importa

Obiettivi, tecnologie ASIC e FPGA, livelli di astrazione e flusso di progetto del corso.

## Connessioni

- [[metodologia-progetto-digitale]] — argomento precedente.
- [[livelli-astrazione-hdl]] — argomento successivo.
- [[introduzione-progetto-digitale-lezione]] — contesto della lezione.

## Fonti · [[1-Introduzione al corso ASDi.pdf#page=4|p. 4]]

- [[introduzione-progetto-digitale-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
