---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["8-Reti di interconnessione e Omega network.pdf#page=14", "8-Reti di interconnessione e Omega network.pdf#page=15"]
---

# Trasmissione pacchetti e wormhole

## Definizione · [[8-Reti di interconnessione e Omega network.pdf#page=14|p. 14]]–[[8-Reti di interconnessione e Omega network.pdf#page=15|15]]

Confrontare buffering, latenza e quattro gestioni dei conflitti.

## Spiegazione · [[8-Reti di interconnessione e Omega network.pdf#page=14|p. 14]]–[[8-Reti di interconnessione e Omega network.pdf#page=15|15]]

Store-and-forward: ogni switch riceve il pacchetto completo, può verificarlo, lo memorizza e lo inoltra quando disponibile. Affidabile ma aumenta latenza e memoria.
Wormhole: pacchetto diviso in flit; header contiene destinazione e prenota risorse del percorso; gli altri seguono senza attendere la ricezione del pacchetto completo. Riduce latenza ma può bloccarsi su un link occupato.
Quattro politiche: arrestare la progressione sino a liberazione; scartare segmenti (perdita); reinstradare dove la topologia consente percorsi alternativi; cut-through con buffering temporaneo dei segmenti non inoltrabili. Una Omega con percorso unico non consente reinstradamento.

## Perché importa

Crossbar, reti multistadio, perfect shuffle, instradamento, conflitti, store-and-forward e wormhole.

## Connessioni

- [[omega-instradamento-conflitti]] — argomento precedente.
- [[reti-omega-lezione]] — contesto della lezione.

## Fonti · [[8-Reti di interconnessione e Omega network.pdf#page=14|p. 14]]–[[8-Reti di interconnessione e Omega network.pdf#page=15|15]]

- [[reti-omega-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
