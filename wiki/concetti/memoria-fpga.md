---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["Overview FPGA_Xilinx.pdf#page=11", "Overview FPGA_Xilinx.pdf#page=12", "Overview FPGA_Xilinx.pdf#page=13"]
---

# RAM distribuita, registri a scorrimento e BRAM

## Definizione · [[Overview FPGA_Xilinx.pdf#page=11|p. 11]]–[[Overview FPGA_Xilinx.pdf#page=13|13]]

Organizzazione e capacità della memoria.

## Spiegazione · [[Overview FPGA_Xilinx.pdf#page=11|p. 11]]–[[Overview FPGA_Xilinx.pdf#page=13|13]]

Nella **SLICEM** la LUT può funzionare da RAM distribuita. Ad esempio 64 parole da un bit e 32 da due occupano entrambe 64 bit, ma nel secondo caso si dimezza il numero di indirizzi e si raddoppia la larghezza della parola. Per 128 × 1 si combinano più risorse. Come registro a scorrimento una LUT ritarda un flusso seriale da 1 a 32 cicli.

La **block RAM** è dedicata. Le slide indicano da 5 a 1880 blocchi da 36 Kb nella serie 7, con due porte indipendenti anche di larghezza diversa. Le organizzazioni elencate vanno da 32K × 1, 16K × 2 e 8K × 4 a 4K × 9, 2K × 18, 1K × 36 e 512 × 72. Per esempio $512 \times 72 = 36864$ bit, cioè $36 \times 1024$. Le varianti a 8, 16, 32 o 64 bit escludono i bit di parità. Nella tabella Artix-7 si legge una colonna per dispositivo, confrontando separatamente logica, memoria e DSP.

![[asdi-l17-overview-p13.jpg]]

## Perché importa

Dalla funzione booleana alla risorsa fisica, tra LUT, memorie, reti di clock e configurazione.

## Connessioni

- [[slice-lut]] — argomento precedente.
- [[clock-configurazione]] — argomento successivo.
- [[fpga-artix-7-lezione]] — contesto della lezione.

## Fonti · [[Overview FPGA_Xilinx.pdf#page=11|p. 11]]–[[Overview FPGA_Xilinx.pdf#page=13|13]]

- [[fpga-artix-7-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
