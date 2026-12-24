---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["4-Progetto di contatori.pdf#page=10", "4-Progetto di contatori.pdf#page=11"]
---

# Riduzione di modulo: esempio mod-6 da mod-8

## Definizione · [[4-Progetto di contatori.pdf#page=10|p. 10]]–[[4-Progetto di contatori.pdf#page=11|11]]

Distinguere reset sincroni e asincroni e selezionare la soglia per mod-N.

## Spiegazione · [[4-Progetto di contatori.pdf#page=10|p. 10]]–[[4-Progetto di contatori.pdf#page=11|11]]

Per ottenere mod-N da mod-M con M potenza di due maggiore di N si usa reset o load per troncare il ciclo. Reset/loading sincrono si applica al fronte attivo; asincrono ha effetto indipendentemente dal clock.

Esempio mod-6 con mod-8 e reset sincrono: 0→1→2→3→4→5→0. Decodificare 5=101, asserire reset durante tale stato e al prossimo fronte riportare il conteggio a 0. Se decodificassimo 6=110 con reset sincrono, 6 sarebbe erroneamente uno stato osservabile per un intero ciclo. Nel caso asincrono il rilevamento di 6 provoca invece reset immediato (con ritardi reali).

![[asdi-l9-4-progetto-p11-fig1.png]]

## Perché importa

Contatori sincroni, composizione a cascata, riduzione di modulo e incremento variabile.

## Connessioni

- [[contatori-paralleli-e-ripple]] — argomento precedente.
- [[contatori-incremento-variabile]] — argomento successivo.
- [[progetto-contatori-lezione]] — contesto della lezione.

## Fonti · [[4-Progetto di contatori.pdf#page=10|p. 10]]–[[4-Progetto di contatori.pdf#page=11|11]]

- [[progetto-contatori-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
