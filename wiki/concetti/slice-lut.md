---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["Overview FPGA_Xilinx.pdf#page=7", "Overview FPGA_Xilinx.pdf#page=8", "Overview FPGA_Xilinx.pdf#page=9", "Overview FPGA_Xilinx.pdf#page=10"]
---

# CLB, slice e multiplexer larghi

## Definizione · [[Overview FPGA_Xilinx.pdf#page=7|p. 7]]–[[Overview FPGA_Xilinx.pdf#page=10|10]]

Come comporre una selezione 16 a 1.

## Spiegazione · [[Overview FPGA_Xilinx.pdf#page=7|p. 7]]–[[Overview FPGA_Xilinx.pdf#page=10|10]]

I CLB sono disposti in colonne secondo l'architettura ASMBL. Ciascuno accede al routing generale tramite una switch matrix e contiene due **slice** con catene di riporto indipendenti, senza collegamento diretto tra le due. Circa due terzi delle slice sono SLICEL, le altre SLICEM. Ciascuna offre quattro LUT a sei ingressi (A–D), otto elementi di memoria (quattro flip-flop e altri quattro configurabili anche come latch), tre mux per funzioni estese e una catena con quattro mux di riporto e quattro XOR.

Una **LUT** memorizza in SRAM la tabella di verità. Sei ingressi indirizzano $2^6=64$ bit. Due LUT a cinque ingressi contengono le due metà da 32 bit. Il sesto ingresso sceglie la metà per O6. O5 rende disponibile anche l'uscita di una metà. Nel modo a due funzioni bisogna quindi considerare gli ingressi condivisi.

**Mux 16 a 1.** Dividi i sedici dati in quattro gruppi da quattro. Ogni LUT usa quattro ingressi per i dati e due per la selezione interna. F7AMUX e F7BMUX scelgono fra coppie di risultati con il terzo bit di selezione. F8MUX usa il quarto per scegliere fra i due superstiti. Si passa da 16 dati a 4, poi a 2 e infine a 1. Con ingressi comuni gli stessi livelli estendono le funzioni da sei a sette e otto variabili.

![[asdi-l17-overview-p7-fig1.png]]

![[asdi-l17-overview-p7-fig2.png]]

![[asdi-l17-overview-p9-fig1.png]]

![[asdi-l17-overview-p10-fig1.png]]

## Perché importa

Dalla funzione booleana alla risorsa fisica, tra LUT, memorie, reti di clock e configurazione.

## Connessioni

- [[risorse-artix]] — argomento precedente.
- [[memoria-fpga]] — argomento successivo.
- [[fpga-artix-7-lezione]] — contesto della lezione.

## Fonti · [[Overview FPGA_Xilinx.pdf#page=7|p. 7]]–[[Overview FPGA_Xilinx.pdf#page=10|10]]

- [[fpga-artix-7-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
