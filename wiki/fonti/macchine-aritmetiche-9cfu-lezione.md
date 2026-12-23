---
tipo: fonte
titolo: "Macchine aritmetiche — integrazioni 9 CFU"
file_raw: "teoria/5-Macchine aritmetiche_9CFU.pdf"
pagine: "1-108"
data_ingest: 2026-12-23
formato: slide-pdf
argomenti: ["Parti comuni (addizionatori) e presentazione seriale", "Sommatore sequenziale", "Parti comuni (moltiplicatori)", "Contatori paralleli: prima e seconda soluzione", "Parti comuni (MAC, sequenziali e signed)", "Divisione binaria: algoritmo manuale e shift alternativo", "Divisione restoring e non-restoring"]
---

# Macchine aritmetiche — integrazioni 9 CFU

## Sommario · [[5-Macchine aritmetiche_9CFU.pdf#page=1|p. 1]]–[[5-Macchine aritmetiche_9CFU.pdf#page=108|108]]

Variante del programma 9 CFU: sommatori seriali, contatori paralleli e divisione restoring/non-restoring; gli argomenti comuni sono già sviluppati nella lezione precedente.

## Punti chiave

1. [[aritmetica-nove-cfu-richiami]] — Ricondurre gli argomenti comuni a RCA, CLA, carry-select e carry-save.
2. [[sommatore-bit-seriale]] — Riutilizzare un solo full adder nel tempo.
3. [[moltiplicatori-nove-cfu-richiami]] — Richiamare matrice dei prodotti parziali e somma per righe e diagonali.
4. [[contatori-paralleli-per-colonne]] — Confrontare propagazione colonna per colonna e riduzione a livelli.
5. [[moltiplicatori-signed-richiami]] — Ricondurre i circuiti a celle MAC, Robertson e Booth alle definizioni precedenti.
6. [[divisione-binaria-manuale]] — Calcolare quoziente e resto dai bit più significativi.
7. [[restoring-non-restoring]] — Fondere confronto e sottrazione orientando il passo successivo con il segno.

## Concetti introdotti

- [[aritmetica-nove-cfu-richiami]]
- [[sommatore-bit-seriale]]
- [[moltiplicatori-nove-cfu-richiami]]
- [[contatori-paralleli-per-colonne]]
- [[moltiplicatori-signed-richiami]]
- [[divisione-binaria-manuale]]
- [[restoring-non-restoring]]

## Domande aperte

Supplemento da tenere distinto finché il programma richiesto non è confermato. La differenza nella sottrazione finale di Robertson è documentata in [[moltiplicatori-signed-richiami]]. Per confrontare le due divisioni, passa da [[divisione-binaria-manuale]] a [[restoring-non-restoring]].

## Domande da esame

- Descrivi un addizionatore sequenziale.
- Perché il non-restoring evita un'operazione rispetto al restoring?
- Calcola 123/10 mediante la divisione binaria.

_Aggiornato: 2026-12-23 — creazione_
