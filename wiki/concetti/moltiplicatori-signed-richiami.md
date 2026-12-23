---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_9CFU.pdf#page=70", "5-Macchine aritmetiche_9CFU.pdf#page=71", "5-Macchine aritmetiche_9CFU.pdf#page=72", "5-Macchine aritmetiche_9CFU.pdf#page=73", "5-Macchine aritmetiche_9CFU.pdf#page=74", "5-Macchine aritmetiche_9CFU.pdf#page=75", "5-Macchine aritmetiche_9CFU.pdf#page=76", "5-Macchine aritmetiche_9CFU.pdf#page=77", "5-Macchine aritmetiche_9CFU.pdf#page=78", "5-Macchine aritmetiche_9CFU.pdf#page=79", "5-Macchine aritmetiche_9CFU.pdf#page=80", "5-Macchine aritmetiche_9CFU.pdf#page=81", "5-Macchine aritmetiche_9CFU.pdf#page=82", "5-Macchine aritmetiche_9CFU.pdf#page=83", "5-Macchine aritmetiche_9CFU.pdf#page=84", "5-Macchine aritmetiche_9CFU.pdf#page=85", "5-Macchine aritmetiche_9CFU.pdf#page=86", "5-Macchine aritmetiche_9CFU.pdf#page=87", "5-Macchine aritmetiche_9CFU.pdf#page=88", "5-Macchine aritmetiche_9CFU.pdf#page=89", "5-Macchine aritmetiche_9CFU.pdf#page=90", "5-Macchine aritmetiche_9CFU.pdf#page=91", "5-Macchine aritmetiche_9CFU.pdf#page=92"]
---

# Parti comuni (MAC, sequenziali e signed)

## Definizione · [[5-Macchine aritmetiche_9CFU.pdf#page=70|p. 70]]–[[5-Macchine aritmetiche_9CFU.pdf#page=92|92]]

Ricondurre i circuiti a celle MAC, Robertson e Booth alle definizioni precedenti.

## Spiegazione · [[5-Macchine aritmetiche_9CFU.pdf#page=70|p. 70]]–[[5-Macchine aritmetiche_9CFU.pdf#page=92|92]]

MAC, prodotto sequenziale unsigned, prodotto signed in complemento a due e Booth sono ripresi nella versione più lunga. Si studiano nelle schede [[moltiplicatore-mac]], [[moltiplicatore-sequenziale-unsigned]], [[robertson-complemento-due]], [[booth-moltiplicatore]]. Le pagine 84–85 illustrano X=−5,Y=3 e X=5,Y=−3 con prodotto −15 e il latch per l'estensione del segno.

### Controllo della sottrazione finale di Robertson · [[5-Macchine aritmetiche_9CFU.pdf#page=84|p. 84]]–[[5-Macchine aritmetiche_9CFU.pdf#page=85|85]]

Per X = 0101 i bit dal meno significativo sono 1, 0, 1, 0. Il quarto è il segno e moltiplica il termine da sottrarre. Con M = 1101 il termine selezionato è quindi 0000. Prima dell'ultimo shift A vale 1110 e deve rimanere 1110. Replicandone il segno si ottiene 1111, con la parte bassa 0001.

> ⚠️ Contraddizione: nell'esempio 9 CFU la riga rossa prima di SUB indica 1101. La riga di risultato e la regola di selezione sono invece coerenti con 0000, come nell'esempio corrispondente della versione 6 CFU. Il prodotto è −15 in entrambe le versioni.

![[asdi-l11-5-macchine-p85.jpg]]

## Perché importa

Variante del programma 9 CFU: sommatori seriali, contatori paralleli e divisione restoring/non-restoring; gli argomenti comuni sono già sviluppati nella lezione precedente.

## Connessioni

- [[contatori-paralleli-per-colonne]] — argomento precedente.
- [[divisione-binaria-manuale]] — argomento successivo.
- [[macchine-aritmetiche-9cfu-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_9CFU.pdf#page=70|p. 70]]–[[5-Macchine aritmetiche_9CFU.pdf#page=92|92]]

- [[macchine-aritmetiche-9cfu-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
