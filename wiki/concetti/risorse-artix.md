---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["Overview FPGA_Xilinx.pdf#page=1", "Overview FPGA_Xilinx.pdf#page=2", "Overview FPGA_Xilinx.pdf#page=3", "Overview FPGA_Xilinx.pdf#page=4", "Overview FPGA_Xilinx.pdf#page=5", "Overview FPGA_Xilinx.pdf#page=6"]
---

# Dalla FPGA alle risorse Artix-7

## Definizione · [[Overview FPGA_Xilinx.pdf#page=1|p. 1]]–[[Overview FPGA_Xilinx.pdf#page=6|6]]

Blocchi configurabili e collegamenti programmabili.

## Spiegazione · [[Overview FPGA_Xilinx.pdf#page=1|p. 1]]–[[Overview FPGA_Xilinx.pdf#page=6|6]]

In una **FPGA** si scelgono dopo la fabbricazione sia le funzioni dei blocchi sia le connessioni fra loro. Rispetto a un ASIC dedicato, i costi di progetto non ricorrenti inferiori favoriscono prototipi e piccole serie. Alla logica combinatoria e ai flip-flop si affiancano memorie, moltiplicatori, DSP, I/O veloci e, in alcune famiglie, processori integrati.

Xilinx introduce la prima FPGA commerciale nel 1985. Le slide ricordano le acquisizioni di Altera da parte di Intel (2015) e di Xilinx da parte di AMD (2022), citano Quartus e Vivado per Windows e Linux e riportano una stima del mercato di circa 10 miliardi di dollari, con una previsione di 19 per il 2030. Nella serie 7 Spartan e Artix privilegiano costo e consumi, Kintex e Virtex le prestazioni. UltraScale si rivolge a progetti più esigenti.

Segui il segnale dall'esterno. Un **IOB** gestisce il pin bidirezionale anche in alta impedenza. La matrice di commutazione lo collega alla logica dei **CLB**, ai DSP o alla memoria a blocchi. Artix-7 dispone anche di transceiver gigabit e convertitori analogico-digitali. Clock e reset hanno reti dedicate per ridurre lo sfasamento tra destinazioni. Clock di fase o frequenza diversa possono individuare domini distinti.

## Perché importa

Dalla funzione booleana alla risorsa fisica, tra LUT, memorie, reti di clock e configurazione.

## Connessioni

- [[slice-lut]] — argomento successivo.
- [[fpga-artix-7-lezione]] — contesto della lezione.

## Fonti · [[Overview FPGA_Xilinx.pdf#page=1|p. 1]]–[[Overview FPGA_Xilinx.pdf#page=6|6]]

- [[fpga-artix-7-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
