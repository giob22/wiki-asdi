---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_9CFU.pdf#page=63", "5-Macchine aritmetiche_9CFU.pdf#page=64", "5-Macchine aritmetiche_9CFU.pdf#page=65", "5-Macchine aritmetiche_9CFU.pdf#page=66", "5-Macchine aritmetiche_9CFU.pdf#page=67", "5-Macchine aritmetiche_9CFU.pdf#page=68", "5-Macchine aritmetiche_9CFU.pdf#page=69"]
---

# Contatori paralleli: prima e seconda soluzione

## Definizione · [[5-Macchine aritmetiche_9CFU.pdf#page=63|p. 63]]–[[5-Macchine aritmetiche_9CFU.pdf#page=69|69]]

Confrontare propagazione colonna per colonna e riduzione a livelli.

## Spiegazione · [[5-Macchine aritmetiche_9CFU.pdf#page=63|p. 63]]–[[5-Macchine aritmetiche_9CFU.pdf#page=69|69]]

Il contatore a due ingressi è un HA, quello a tre è un FA. Non serve un contatore a 1 ingresso (il bit passa direttamente). Prima soluzione: ogni colonna somma i propri bit e tutti i riporti ricevuti; il conteggio genera bit di peso più elevato che alimentano le colonne a sinistra. È irregolare e il ritardo nel modello unitario è 2n−1. Nell'esempio 6×6 la struttura mostra p0…p12, ma il prodotto richiede 12 bit e p12 è sempre 0. Seconda soluzione: si comprimono tutte le colonne indipendenti in una fase, poi si ripete fino a due righe e si usa un unico addizionatore rapido. Si riduce così la dipendenza seriale di colonna in colonna.

### Dimensionare i contatori e verificare il bit in eccesso · [[5-Macchine aritmetiche_9CFU.pdf#page=63|p. 63]]–[[5-Macchine aritmetiche_9CFU.pdf#page=65|65]]

Con k ingressi si contano da 0 a k valori alti, quindi servono k + 1 codici distinti. Il numero di uscite è il minimo intero r con 2 elevato a r almeno pari a k + 1. Con sette ingressi bastano tre bit, mentre con otto occorre rappresentare anche 1000 e ne servono quattro. Lo stesso salto si ripete da 15 a 16 e da 31 a 32.

Nel circuito a sei bit, p0 proviene direttamente dal prodotto dei due bit meno significativi. La colonna di p1 ha due prodotti, quindi un HA genera p1 e un riporto per p2. Alla colonna di p2 arrivano tre prodotti e quel riporto, per un totale di quattro ingressi. Il conteggio può arrivare a quattro e produce bit per p2, p3 e p4. Ecco perché i quadratini verdi della figura raggiungono anche colonne non adiacenti.

Il massimo prodotto possibile è 63 × 63 = 3969, minore di 4096, peso di p12. L'uscita aggiuntiva è quindi sempre nulla. Nel modello unitario il primo circuito richiede 2 × 6 − 1 = 11 tempi elementari per sommare le colonne.

| Ingressi del contatore | Bit in uscita |
|---|---|
| 2–3 | 2 |
| 4–7 | 3 |
| 8–15 | 4 |
| 16–31 | 5 |
| 32 | 6 |

![[asdi-l11-5-macchine-p64-fig1.png]]

## Perché importa

Variante del programma 9 CFU: sommatori seriali, contatori paralleli e divisione restoring/non-restoring; gli argomenti comuni sono già sviluppati nella lezione precedente.

## Connessioni

- [[moltiplicatori-nove-cfu-richiami]] — argomento precedente.
- [[moltiplicatori-signed-richiami]] — argomento successivo.
- [[macchine-aritmetiche-9cfu-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_9CFU.pdf#page=63|p. 63]]–[[5-Macchine aritmetiche_9CFU.pdf#page=69|69]]

- [[macchine-aritmetiche-9cfu-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
