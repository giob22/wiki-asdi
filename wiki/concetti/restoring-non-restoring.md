---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_9CFU.pdf#page=101", "5-Macchine aritmetiche_9CFU.pdf#page=102", "5-Macchine aritmetiche_9CFU.pdf#page=103", "5-Macchine aritmetiche_9CFU.pdf#page=104", "5-Macchine aritmetiche_9CFU.pdf#page=105", "5-Macchine aritmetiche_9CFU.pdf#page=106", "5-Macchine aritmetiche_9CFU.pdf#page=107", "5-Macchine aritmetiche_9CFU.pdf#page=108"]
---

# Divisione restoring e non-restoring

## Definizione · [[5-Macchine aritmetiche_9CFU.pdf#page=101|p. 101]]–[[5-Macchine aritmetiche_9CFU.pdf#page=108|108]]

Fondere confronto e sottrazione orientando il passo successivo con il segno.

## Spiegazione · [[5-Macchine aritmetiche_9CFU.pdf#page=101|p. 101]]–[[5-Macchine aritmetiche_9CFU.pdf#page=108|108]]

Un comparatore unsigned decide dal primo bit differente partendo da sinistra. Si può evitarlo sottraendo V da 2R_i e osservando il segno.

- Restoring: calcola Δ=2R_i−V. Se Δ≥0, q_i=1 e R_{i+1}=Δ; altrimenti q_i=0 e si somma V per ripristinare 2R_i.
- Non-restoring: se Δ<0, il successivo passo sarebbe $2(\Delta+V)-V=2\Delta+V$. Si conserva temporaneamente il resto negativo e al prossimo ciclo si usa ADD invece di SUB. Perciò è necessario il segno del resto parziale; al termine se il resto è negativo si corregge aggiungendo V.

Architettura: registro M conserva V, A.Q conserva dividendo iniziale e poi resto/quoziente, S il segno, adder/subtractor, contatore e CU. Si azzera S e COUNT, si caricano A,Q,M, si fa left shift, si somma M se il segno precedente è 1, altrimenti si sottrae. Q[0] riceve NOT S dopo l'operazione. Si ripete per n passi; se S=1 a fine ciclo si somma M al resto. Q contiene il quoziente, A il resto. Verifica finale obbligatoria R≥0, R<V e D=Q·V+R.

![[asdi-l11-5-macchine-p103.jpg]]

![[asdi-l11-5-macchine-p105.jpg]]

![[asdi-l11-5-macchine-p107.jpg]]

![[asdi-l11-5-macchine-p108.jpg]]

### La stessa divisione senza ripristino immediato · [[5-Macchine aritmetiche_9CFU.pdf#page=101|p. 101]]–[[5-Macchine aritmetiche_9CFU.pdf#page=108|108]]

Il comparatore delle slide usa le uscite α e β per maggiore e minore. Se entrambe sono zero i valori coincidono, la sottrazione dà resto zero e il bit del quoziente è **uno**. Lo stesso criterio si ottiene controllando che la differenza sia non negativa.

Per 67 diviso 9 si parte da A = 4 e dai bit residui 0011. Con la tecnica non-restoring si conserva il risultato con segno. La scelta fra somma e sottrazione dipende dal segno del passo precedente, il nuovo bit di quoziente dal segno del risultato appena calcolato.

| Passo | A precedente | Bit entrante | Operazione | A nuovo | Bit scritto |
|---|---|---|---|---|---|
| 1 | 4 | 0 | 2 × 4 − 9 | −1 | 0 |
| 2 | −1 | 0 | 2 × (−1) + 9 | 7 | 1 |
| 3 | 7 | 1 | 2 × 7 + 1 − 9 | 6 | 1 |
| 4 | 6 | 1 | 2 × 6 + 1 − 9 | 4 | 1 |

Il secondo passo riunisce il ripristino e la prova successiva. Ripristinare prima darebbe −1 + 9 = 8, poi 2 × 8 − 9 = 7. La forma diretta dà lo stesso 7 con una sola addizione dopo lo shift. Il resto finale è positivo e non richiede correzione. Q = 0111 e A = 0100.

## Perché importa

Variante del programma 9 CFU: sommatori seriali, contatori paralleli e divisione restoring/non-restoring; gli argomenti comuni sono già sviluppati nella lezione precedente.

## Connessioni

- [[divisione-binaria-manuale]] — argomento precedente.
- [[macchine-aritmetiche-9cfu-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_9CFU.pdf#page=101|p. 101]]–[[5-Macchine aritmetiche_9CFU.pdf#page=108|108]]

- [[macchine-aritmetiche-9cfu-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
