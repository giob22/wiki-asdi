---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_6CFU_v2.pdf#page=58", "5-Macchine aritmetiche_6CFU_v2.pdf#page=59", "5-Macchine aritmetiche_6CFU_v2.pdf#page=60", "5-Macchine aritmetiche_6CFU_v2.pdf#page=61", "5-Macchine aritmetiche_6CFU_v2.pdf#page=62", "5-Macchine aritmetiche_6CFU_v2.pdf#page=63", "5-Macchine aritmetiche_6CFU_v2.pdf#page=64", "5-Macchine aritmetiche_6CFU_v2.pdf#page=65", "5-Macchine aritmetiche_6CFU_v2.pdf#page=66"]
---

# Somma per colonne con contatori paralleli

## Definizione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=58|p. 58]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=66|66]]

Ridurre la matrice di bit a due righe prima dell'addizionatore finale.

## Spiegazione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=58|p. 58]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=66|66]]

La somma per colonne conta quanti bit di un dato peso sono 1. Un contatore parallelo combinatorio con n ingressi richiede $m=\lceil\log_2(n+1)\rceil$ uscite, dato che deve rappresentare da 0 a n. Una colonna con sette ingressi tutti a uno produce 111: i bit di uscita hanno pesi j, j+1, j+2.

Rappresentazione a pallini: la matrice iniziale M0 contiene i prodotti delle AND. Ogni compressore somma un gruppo di bit dello stesso peso e produce bit in colonne successive; gli output costituiscono M1, poi M2 e così via finché rimangono due righe. Un solo addizionatore finale produce P. Con veloce addizionatore, il ritardo cresce logaritmicamente nel modello di confronto illustrato, anziché propagare sequenzialmente tutti i riporti.

![[asdi-l10-5-macchine-p62-fig1.png]]

![[asdi-l10-5-macchine-p65-fig1.png]]

## Perché importa

Sommatori RCA, CLA, carry-select e carry-save; moltiplicatori paralleli e sequenziali, Robertson e Booth.

## Connessioni

- [[moltiplicatore-mac]] — argomento precedente.
- [[moltiplicatore-sequenziale-unsigned]] — argomento successivo.
- [[macchine-aritmetiche-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=58|p. 58]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=66|66]]

- [[macchine-aritmetiche-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
