---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["Overview FPGA_Xilinx.pdf#page=14", "Overview FPGA_Xilinx.pdf#page=15", "Overview FPGA_Xilinx.pdf#page=16", "Overview FPGA_Xilinx.pdf#page=17"]
---

# Clock, routing e configurazione della scheda

## Definizione · [[Overview FPGA_Xilinx.pdf#page=14|p. 14]]–[[Overview FPGA_Xilinx.pdf#page=17|17]]

Come il bitstream determina il circuito.

## Spiegazione · [[Overview FPGA_Xilinx.pdf#page=14|p. 14]]–[[Overview FPGA_Xilinx.pdf#page=17|17]]

Ogni clock management tile comprende MMCM e PLL. Servono a distribuire e trasformare il clock, variando frequenza e fase e riducendo il jitter. La rete globale dispone di 32 linee. Una regione, alta 50 CLB e associata a un banco di 50 I/O, può usarne fino a 12 attraverso le linee orizzontali. Esistono anche alberi regionali e di I/O.

Per i dati, le matrici collegano CLB, DSP, RAM e IOB a segmenti orizzontali e verticali. Il placement decide dove realizzare la funzione, il routing quali segmenti utilizzare. Il **bitstream** carica i latch di configurazione. La dimensione indicata dipende dal modello perché si programma l'intero insieme delle risorse di configurazione.

La FPGA può leggere una memoria non volatile oppure ricevere i dati da processore, DSP o PC, per via seriale o parallela. JTAG sfrutta la catena di boundary scan. I multiplexer selezionano gli ingressi normali durante il funzionamento e quelli seriali durante il test, concatenando i flip-flop come un registro a scorrimento. Le fotografie finali mostrano le schede che ospitano il dispositivo.

![[asdi-l17-overview-p17-fig1.png]]

![[asdi-l17-overview-p17-fig2.png]]

![[asdi-l17-overview-p17-fig3.png]]

![[asdi-l17-overview-p17-fig4.png]]

## Perché importa

Dalla funzione booleana alla risorsa fisica, tra LUT, memorie, reti di clock e configurazione.

## Connessioni

- [[memoria-fpga]] — argomento precedente.
- [[fpga-artix-7-lezione]] — contesto della lezione.

## Fonti · [[Overview FPGA_Xilinx.pdf#page=14|p. 14]]–[[Overview FPGA_Xilinx.pdf#page=17|17]]

- [[fpga-artix-7-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
