---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_9CFU.pdf#page=36", "5-Macchine aritmetiche_9CFU.pdf#page=37", "5-Macchine aritmetiche_9CFU.pdf#page=38", "5-Macchine aritmetiche_9CFU.pdf#page=39"]
---

# Sommatore sequenziale

## Definizione · [[5-Macchine aritmetiche_9CFU.pdf#page=36|p. 36]]–[[5-Macchine aritmetiche_9CFU.pdf#page=39|39]]

Riutilizzare un solo full adder nel tempo.

## Spiegazione · [[5-Macchine aritmetiche_9CFU.pdf#page=36|p. 36]]–[[5-Macchine aritmetiche_9CFU.pdf#page=39|39]]

La macchina combinatoria RCA replica n FA nello spazio. La versione seriale riutilizza un unico FA: al passo i somma X_i,Y_i con C_i, conserva S_i e C_{i+1} in memoria; quindi trasla gli ingressi per presentare i bit seguenti. Il datapath contiene registri shift X,Y,S, registro C e FA. L'unità di controllo genera load, shift e count enable, arrestando dopo n bit. Esempio: 0011+0101. Dal LSB: 1+1+0→S0=0,C=1; 1+0+1→S1=0,C=1; 0+1+1→S2=0,C=1; 0+0+1→S3=1,C=0. Risultato 1000.

![[asdi-l11-5-macchine-p38.jpg]]

![[asdi-l11-5-macchine-p39.jpg]]

### Segnali di controllo nel sommatore seriale · [[5-Macchine aritmetiche_9CFU.pdf#page=36|p. 36]]–[[5-Macchine aritmetiche_9CFU.pdf#page=39|39]]

Nel disegno la parte operativa contiene X, Y, S, C e il contatore. La parte di controllo riceve count e restituisce load, shift e count_en. Per ciascuna colonna occorre conservare il riporto prima di cambiare gli ingressi del FA.

| Colonna dal bit basso | X | Y | C letto | Bit di S | C da conservare |
|---|---|---|---|---|---|
| 0 | 1 | 1 | 0 | 0 | 1 |
| 1 | 1 | 0 | 1 | 0 | 1 |
| 2 | 0 | 1 | 1 | 0 | 1 |
| 3 | 0 | 0 | 1 | 1 | 0 |

I bit escono nell'ordine 0, 0, 0, 1. Il registro S li ricompone con il primo nella posizione meno significativa. Il contatore segnala il completamento delle quattro colonne. La figura descrive le dipendenze fra ADD e SHIFT, senza fissare quanti cicli di clock debba usare la macchina di controllo per ciascuna coppia di operazioni.

## Perché importa

Variante del programma 9 CFU: sommatori seriali, contatori paralleli e divisione restoring/non-restoring; gli argomenti comuni sono già sviluppati nella lezione precedente.

## Connessioni

- [[aritmetica-nove-cfu-richiami]] — argomento precedente.
- [[moltiplicatori-nove-cfu-richiami]] — argomento successivo.
- [[macchine-aritmetiche-9cfu-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_9CFU.pdf#page=36|p. 36]]–[[5-Macchine aritmetiche_9CFU.pdf#page=39|39]]

- [[macchine-aritmetiche-9cfu-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
