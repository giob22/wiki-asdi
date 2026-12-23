---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_6CFU_v2.pdf#page=1", "5-Macchine aritmetiche_6CFU_v2.pdf#page=2", "5-Macchine aritmetiche_6CFU_v2.pdf#page=3", "5-Macchine aritmetiche_6CFU_v2.pdf#page=4", "5-Macchine aritmetiche_6CFU_v2.pdf#page=5"]
---

# Approcci al progetto delle unità aritmetiche

## Definizione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=1|p. 1]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=5|5]]

Scegliere tra parallelismo spaziale, temporale, e riuso di risorse.

## Spiegazione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=1|p. 1]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=5|5]]

Operazione combinatoria o sequenziale; implementazione a porte ad hoc, comportamentale (minore controllo sull'hardware), strutturale (composizione di blocchi). Per operazioni a un operando si può programmare una memoria come tabella: per il quadrato, indirizzi 0,1,2,3,4 producono 0,1,4,9,16; una LUT FPGA è basata su SRAM.
- Presentazione parallela: tutte le cifre insieme, rete combinatoria e ritardo di propagazione.
- Seriale pura: bit sequenziali; seriale a gruppi: blocchi paralleli elaborati in successione; mista: un operando parallelo, l'altro seriale.
- Un circuito seriale usa meno risorse ma richiede più periodi di clock; quello parallelo è più esteso e rapido.

## Perché importa

Sommatori RCA, CLA, carry-select e carry-save; moltiplicatori paralleli e sequenziali, Robertson e Booth.

## Connessioni

- [[sommatori-mezzo-e-intero]] — argomento successivo.
- [[macchine-aritmetiche-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=1|p. 1]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=5|5]]

- [[macchine-aritmetiche-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
