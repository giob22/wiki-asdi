---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["8-Reti di interconnessione e Omega network.pdf#page=6", "8-Reti di interconnessione e Omega network.pdf#page=7", "8-Reti di interconnessione e Omega network.pdf#page=8"]
---

# Omega network e perfect shuffle

## Definizione · [[8-Reti di interconnessione e Omega network.pdf#page=6|p. 6]]–[[8-Reti di interconnessione e Omega network.pdf#page=8|8]]

Determinare il numero di stadi e gli accoppiamenti.

## Spiegazione · [[8-Reti di interconnessione e Omega network.pdf#page=6|p. 6]]–[[8-Reti di interconnessione e Omega network.pdf#page=8|8]]

Una Omega N×N, N potenza di due, ha $\log_2N$ stadi di N/2 switch. Il perfect shuffle interlaccia le due metà degli ingressi: per N=8 si ottiene la sequenza 0,4,1,5,2,6,3,7. In termini binari è una rotazione ciclica della posizione. Dopo log2N shuffle la permutazione torna quella iniziale. Esiste un unico percorso tra una coppia sorgente/destinazione.
Per N=8: 3 stadi e 4 switch/stadio=12 switch, contro 64 connessioni elementari della crossbar. Lo switch completo può assumere quattro modi (passante, incrociato, due broadcast); le slide adottano per semplicità mux-demux.

![[asdi-l16-8-reti-p7.jpg]]

![[asdi-l16-8-reti-p8.jpg]]

## Perché importa

Crossbar, reti multistadio, perfect shuffle, instradamento, conflitti, store-and-forward e wormhole.

## Connessioni

- [[crossbar-e-reti-multistadio]] — argomento precedente.
- [[omega-instradamento-conflitti]] — argomento successivo.
- [[reti-omega-lezione]] — contesto della lezione.

## Fonti · [[8-Reti di interconnessione e Omega network.pdf#page=6|p. 6]]–[[8-Reti di interconnessione e Omega network.pdf#page=8|8]]

- [[reti-omega-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
