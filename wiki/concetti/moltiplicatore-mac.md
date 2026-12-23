---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_6CFU_v2.pdf#page=53", "5-Macchine aritmetiche_6CFU_v2.pdf#page=54", "5-Macchine aritmetiche_6CFU_v2.pdf#page=55", "5-Macchine aritmetiche_6CFU_v2.pdf#page=56", "5-Macchine aritmetiche_6CFU_v2.pdf#page=57"]
---

# Moltiplicatore a celle MAC

## Definizione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=53|p. 53]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=57|57]]

Realizzare prodotto e accumulo in una cella ripetitiva.

## Spiegazione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=53|p. 53]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=57|57]]

Ogni prodotto parziale va sommato ai termini dello stesso peso e al carry precedente. La cella MAC combina AND per x_i·y_j e full adder per prodotto, somma parziale e riporto; genera nuova somma e carry diretto alla colonna di peso maggiore.
Il moltiplicatore distribuisce Y lungo le righe e X lungo le diagonali. Le celle sono uniformi, a differenza dei sommatori per righe/diagonali con stadi differenti. La rete di singola cella viene ottimizzata da tre livelli a due, ritardo 2T. Per il percorso critico si assegna a ogni cella il massimo dei tempi delle entrate più 2T, come nella tabella della slide (fino 20T nell'esempio).

**Tempi della matrice 4 × 4.** Nella cella ottimizzata due livelli logici costano 2T. Per valutare una cella si attende l'ultimo ingresso disponibile e si somma 2T. Sulla prima riga i riporti avanzano a 2T, 4T, 6T e 8T. Leggendo le uscite dal peso minore a quello maggiore si ottengono 2T, 6T, 10T, 14T, 16T, 18T, 20T e 20T. Somma e riporto dell'ultima cella sono disponibili insieme. Il prodotto completo richiede quindi 20T.

![[asdi-l10-5-macchine-p55.jpg]]

![[asdi-l10-5-macchine-p56.jpg]]

![[asdi-l10-5-macchine-p57.jpg]]

## Perché importa

Sommatori RCA, CLA, carry-select e carry-save; moltiplicatori paralleli e sequenziali, Robertson e Booth.

## Connessioni

- [[moltiplicatori-righe-diagonali]] — argomento precedente.
- [[moltiplicazione-per-colonne]] — argomento successivo.
- [[macchine-aritmetiche-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=53|p. 53]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=57|57]]

- [[macchine-aritmetiche-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
