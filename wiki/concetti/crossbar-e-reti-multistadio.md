---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["8-Reti di interconnessione e Omega network.pdf#page=1", "8-Reti di interconnessione e Omega network.pdf#page=2", "8-Reti di interconnessione e Omega network.pdf#page=3", "8-Reti di interconnessione e Omega network.pdf#page=4", "8-Reti di interconnessione e Omega network.pdf#page=5"]
---

# Bus, crossbar e switch multistadio

## Definizione · [[8-Reti di interconnessione e Omega network.pdf#page=1|p. 1]]–[[8-Reti di interconnessione e Omega network.pdf#page=5|5]]

Confrontare risorse, latenza e scalabilità.

## Spiegazione · [[8-Reti di interconnessione e Omega network.pdf#page=1|p. 1]]–[[8-Reti di interconnessione e Omega network.pdf#page=5|5]]

Per far comunicare molte CPU e memorie si desidera latenza limitata al crescere dei nodi, scalabilità e modularità. Un bus condiviso è semplice ma conteso. Una crossbar N×M dispone uno switch per ciascuna coppia input/output: non bloccante per destinazioni diverse ma i conflitti sulla stessa destinazione vanno arbitrati. Costo indicativo NM switch; un guasto nello switch dedicato interrompe quella coppia.
Dal punto di vista funzionale, mux e demux indirizzano un ingresso verso un'uscita in uno stadio. Per connessioni simultanee serve duplicazione o crossbar. Multistadio: molti switch 2×2 economici collegati in stadi successivi; occorre scegliere topologia e algoritmo di instradamento.

![[asdi-l16-8-reti-p4-fig1.png]]

## Perché importa

Crossbar, reti multistadio, perfect shuffle, instradamento, conflitti, store-and-forward e wormhole.

## Connessioni

- [[omega-perfect-shuffle]] — argomento successivo.
- [[reti-omega-lezione]] — contesto della lezione.

## Fonti · [[8-Reti di interconnessione e Omega network.pdf#page=1|p. 1]]–[[8-Reti di interconnessione e Omega network.pdf#page=5|5]]

- [[reti-omega-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
