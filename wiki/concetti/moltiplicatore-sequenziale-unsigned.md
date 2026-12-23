---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_6CFU_v2.pdf#page=67", "5-Macchine aritmetiche_6CFU_v2.pdf#page=68", "5-Macchine aritmetiche_6CFU_v2.pdf#page=69", "5-Macchine aritmetiche_6CFU_v2.pdf#page=70", "5-Macchine aritmetiche_6CFU_v2.pdf#page=71"]
---

# Moltiplicazione sequenziale unsigned

## Definizione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=67|p. 67]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=71|71]]

Derivare l'algoritmo add/shift e i registri concatenati A e Q.

## Spiegazione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=67|p. 67]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=71|71]]

L'algoritmo manuale somma $x_i 2^iY$ al parziale. Per X=13=1101 e Y=10=1010 i parziali sono 0→10→10→50→130 (10000010).

La versione alternativa accumula Y se il bit corrente di X vale 1 e poi trasla A.Q di una posizione a destra, ogni volta. Un mux seleziona Y oppure zero, un sommatore lavora sulla sola metà alta A e Q contiene inizialmente X; i bit consumati di Q lasciano posto ai bit del prodotto. Il registro di carry preserva eventuale bit oltre A durante lo shift. Al termine di n iterazioni A.Q è il prodotto. Si usa meno hardware di una matrice parallela pagando n passi temporali.

![[asdi-l10-5-macchine-p69.jpg]]

![[asdi-l10-5-macchine-p71.jpg]]

### Prodotto 13 × 10 nei registri · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=68|p. 68]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=71|71]]

Parti da A = 0000, Q = 1101 e M = 1010. Il bit meno significativo di Q decide se aggiungere M alla metà alta. Conserva anche il riporto della somma prima di far scorrere a destra l'intera concatenazione.

| Passo | Q0 | Riporto e somma prima dello shift | A dopo | Q dopo |
|---|---|---|---|---|
| 1 | 1 | 0 1010 | 0101 | 0110 |
| 2 | 0 | 0 0101 | 0010 | 1011 |
| 3 | 1 | 0 1100 | 0110 | 0101 |
| 4 | 1 | 1 0000 | 1000 | 0010 |

Al secondo passo il bit basso di 0101 entra a sinistra in Q. Al quarto, 0110 + 1010 vale 16. Il quinto bit entra a sinistra in A e fornisce il contributo 128. I quattro bit originari di Q sono stati consumati. Leggendo A.Q si ha 10000010, cioè 128 + 2 = 130. La figura mostra solo i bit già prodotti nella metà bassa, qui è visibile anche il moltiplicatore residuo.

## Perché importa

Sommatori RCA, CLA, carry-select e carry-save; moltiplicatori paralleli e sequenziali, Robertson e Booth.

## Connessioni

- [[moltiplicazione-per-colonne]] — argomento precedente.
- [[robertson-complemento-due]] — argomento successivo.
- [[macchine-aritmetiche-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=67|p. 67]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=71|71]]

- [[macchine-aritmetiche-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
