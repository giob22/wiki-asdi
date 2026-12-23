---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["1-Introduzione al corso ASDi.pdf#page=5", "1-Introduzione al corso ASDi.pdf#page=6", "1-Introduzione al corso ASDi.pdf#page=7"]
---

# Livelli di astrazione HDL

## Definizione · [[1-Introduzione al corso ASDi.pdf#page=5|p. 5]]–[[1-Introduzione al corso ASDi.pdf#page=7|7]]

Distinguere VHDL dataflow, strutturale, comportamentale e RTL.

## Spiegazione · [[1-Introduzione al corso ASDi.pdf#page=5|p. 5]]–[[1-Introduzione al corso ASDi.pdf#page=7|7]]

- Un HDL descrive un circuito che esegue un'elaborazione, non una successione di istruzioni di una CPU.
- **Dataflow:** equazioni logiche e assegnazioni di segnale concorrenti. **Structural:** componenti e connessioni. **Behavioral:** descrizione ad alto livello della funzione, non necessariamente sintetizzabile (testbench, placeholder).
- **Register Transfer Level (RTL):** flusso dei segnali tra registri e blocchi combinatori: RAM, ROM, FF, mux/demux, sommatori e moltiplicatori. Al livello più basso compaiono porte elementari e transistor.
- Richiamo al linguaggio e ai tre stili: lezioni 1–5.

Per leggere uno schema RTL, individua prima i registri che mantengono lo stato. Segui poi i loro segnali di uscita attraverso i blocchi combinatori fino agli ingressi dei registri di destinazione. La descrizione strutturale esplicita queste connessioni, quella dataflow può esprimere le singole funzioni, un processo può descrivere l'aggiornamento al fronte.

![[asdi-l6-1-introduzione-p7.jpg]]

## Perché importa

Obiettivi, tecnologie ASIC e FPGA, livelli di astrazione e flusso di progetto del corso.

## Connessioni

- [[asic-e-fpga]] — argomento precedente.
- [[programma-e-esame-asdi]] — argomento successivo.
- [[introduzione-progetto-digitale-lezione]] — contesto della lezione.

## Fonti · [[1-Introduzione al corso ASDi.pdf#page=5|p. 5]]–[[1-Introduzione al corso ASDi.pdf#page=7|7]]

- [[introduzione-progetto-digitale-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
