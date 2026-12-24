---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_6CFU_v2.pdf#page=36", "5-Macchine aritmetiche_6CFU_v2.pdf#page=37", "5-Macchine aritmetiche_6CFU_v2.pdf#page=38", "5-Macchine aritmetiche_6CFU_v2.pdf#page=39", "5-Macchine aritmetiche_6CFU_v2.pdf#page=40", "5-Macchine aritmetiche_6CFU_v2.pdf#page=41", "5-Macchine aritmetiche_6CFU_v2.pdf#page=42", "5-Macchine aritmetiche_6CFU_v2.pdf#page=43"]
---

# Moltiplicazione unsigned e matrice dei prodotti parziali

## Definizione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=36|p. 36]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=43|43]]

Derivare larghezza del prodotto e peso dei bit parziali.

## Spiegazione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=36|p. 36]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=43|43]]

Moltiplicando n bit e moltiplicatore m bit producono un risultato fino a n+m bit. Per numeri senza segno:
$$
P=\sum_{i=0}^{n-1}\sum_{j=0}^{m-1}a_ib_j2^{i+j}.
$$
Ogni prodotto di bit è una AND; si allineano per peso i+j. L'esempio delle slide A=13=1101, B=11=1011 produce quattro righe: 13·1=13, 13·2=26, 13·4·0=0, 13·8=104; totale 143=10001111. Prima fase: tutte le AND in parallelo. Seconda: somma della matrice per righe, diagonali o colonne. Si possono anche riusare cellule MAC oppure elaborare in serie.

![[asdi-l10-5-macchine-p42-fig1.png]]

## Perché importa

Sommatori RCA, CLA, carry-select e carry-save; moltiplicatori paralleli e sequenziali, Robertson e Booth.

## Connessioni

- [[carry-save]] — argomento precedente.
- [[moltiplicatori-righe-diagonali]] — argomento successivo.
- [[macchine-aritmetiche-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=36|p. 36]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=43|43]]

- [[macchine-aritmetiche-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
