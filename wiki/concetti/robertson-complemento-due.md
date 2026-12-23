---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_6CFU_v2.pdf#page=72", "5-Macchine aritmetiche_6CFU_v2.pdf#page=73", "5-Macchine aritmetiche_6CFU_v2.pdf#page=74", "5-Macchine aritmetiche_6CFU_v2.pdf#page=75", "5-Macchine aritmetiche_6CFU_v2.pdf#page=76", "5-Macchine aritmetiche_6CFU_v2.pdf#page=77", "5-Macchine aritmetiche_6CFU_v2.pdf#page=78", "5-Macchine aritmetiche_6CFU_v2.pdf#page=79"]
---

# Moltiplicatore di Robertson con segno

## Definizione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=72|p. 72]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=79|79]]

Trattare i pesi del complemento a due e il passo finale di sottrazione.

## Spiegazione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=72|p. 72]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=79|79]]

Il prodotto signed non può trattare il bit più significativo come positivo. La rappresentazione del moltiplicatore è
$$
X=-2^{n-1}x_{n-1}+\sum_{i=0}^{n-2}2^ix_i.
$$
I primi n−1 bit usano ADD quando valgono 1; l'ultimo usa SUB quando il bit di segno vale 1. Se il moltiplicando è negativo, il latch F diventa 1 appena si esegue un add con bit 1 e garantisce estensione del segno nello shift. Il segno va preservato al passo finale.

Esempio delle slide X=-5 (1011), Y=3 (0011): contributi +3,+6,0,-24, somma -15 (11110001 a 8 bit). X=5, Y=-3: contributi -3,0,-12,0, totale -15. Il datapath di Robertson usa registri A,M,Q, latch F, mux, sommatore/sottrattore, contatore e controllo. Sequenza: azzerare A, COUNT,F; caricare M,Q; eseguire ADD, aggiornare F, shift, incrementare per n−1 iterazioni; SUB finale, shift e uscita A.Q. Occorre distinguere il segno da un carry unsigned.

![[asdi-l10-5-macchine-p76.jpg]]

![[asdi-l10-5-macchine-p77.jpg]]

![[asdi-l10-5-macchine-p79.jpg]]

### Due prodotti con lo stesso risultato e segno in posizioni diverse · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=76|p. 76]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=79|79]]

In ogni riga la coppia A.Q è letta **dopo** lo shift. M resta fisso. L'ultimo bit del moltiplicatore ha peso negativo, quindi all'ultimo passo si sottrae il prodotto del bit per M.

| Passo | X = −5, M = 3 | A.Q | X = 5, M = −3 | A.Q |
|---|---|---|---|---|
| Inizio | carica 1011 | 0000 1011 | carica 0101 | 0000 0101 |
| 1 | 0 + 3 | 0001 1101 | 0 − 3 | 1110 1010 |
| 2 | 1 + 3 | 0010 0110 | −2 + 0 | 1111 0101 |
| 3 | 2 + 0 | 0001 0011 | −1 − 3 | 1110 0010 |
| 4 | 1 − 3 | 1111 0001 | −2 − 0 | 1111 0001 |

Nella prima colonna F rimane zero nei tre passi di accumulo. La sottrazione finale produce 1110 e l'ultimo shift ne replica il segno. Nella seconda, il primo ADD seleziona un M negativo e porta F a uno. Al secondo passo, anche se non si aggiunge nulla, F conserva l'estensione del segno. Il complemento a due di 11110001 si legge invertendo in 00001110 e aggiungendo uno, cioè 15 in valore assoluto.

## Perché importa

Sommatori RCA, CLA, carry-select e carry-save; moltiplicatori paralleli e sequenziali, Robertson e Booth.

## Connessioni

- [[moltiplicatore-sequenziale-unsigned]] — argomento precedente.
- [[booth-moltiplicatore]] — argomento successivo.
- [[macchine-aritmetiche-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=72|p. 72]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=79|79]]

- [[macchine-aritmetiche-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
