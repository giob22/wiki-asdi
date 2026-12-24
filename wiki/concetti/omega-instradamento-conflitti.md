---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["8-Reti di interconnessione e Omega network.pdf#page=9", "8-Reti di interconnessione e Omega network.pdf#page=10", "8-Reti di interconnessione e Omega network.pdf#page=11", "8-Reti di interconnessione e Omega network.pdf#page=12", "8-Reti di interconnessione e Omega network.pdf#page=13"]
---

# Instradamento per bit di destinazione e conflitti

## Definizione · [[8-Reti di interconnessione e Omega network.pdf#page=9|p. 9]]–[[8-Reti di interconnessione e Omega network.pdf#page=13|13]]

Seguire le scelte MSB-first e riconoscere connessioni bloccate.

## Spiegazione · [[8-Reti di interconnessione e Omega network.pdf#page=9|p. 9]]–[[8-Reti di interconnessione e Omega network.pdf#page=13|13]]

Ad ogni stadio si legge il bit successivo della destinazione da MSB a LSB: 0 uscita superiore dello switch, 1 inferiore.
- 3 (011)→5 (101): inferiore, superiore, inferiore.
- 3 (011)→1 (001): superiore, superiore, inferiore. Selezione dell'ingresso locale determinata dal percorso/sorgente; uscita dal bit di destinazione.
- L'esempio simultaneo 3→1 e 0→2 ha percorsi disgiunti; 3→1 e 5→0 confliggono all'uscita del secondo stadio. Poiché il percorso per coppia è unico, non si può aggiustare l'instradamento in una Omega statica. La rete è bloccante anche verso destinazioni differenti, a differenza di una crossbar.

**Configurazione per 3 → 1.** Scrivi sorgente 011 e destinazione 001 una sotto l'altra. In ogni stadio il mux seleziona il ramo d'ingresso dal bit di sorgente e il demux il ramo d'uscita dal bit di destinazione. Da sinistra le coppie sono (0,0), (1,0), (1,1). Nello switch centrale evidenziato si entra quindi dal ramo inferiore e si esce dal superiore. L'ultimo stadio porta all'uscita 1.

![[asdi-l16-8-reti-p9-fig1.png]]

![[asdi-l16-8-reti-p11-fig1.png]]

![[asdi-l16-8-reti-p12-fig1.png]]

![[asdi-l16-8-reti-p13-fig1.png]]

## Perché importa

Crossbar, reti multistadio, perfect shuffle, instradamento, conflitti, store-and-forward e wormhole.

## Connessioni

- [[omega-perfect-shuffle]] — argomento precedente.
- [[store-forward-wormhole]] — argomento successivo.
- [[reti-omega-lezione]] — contesto della lezione.

## Fonti · [[8-Reti di interconnessione e Omega network.pdf#page=9|p. 9]]–[[8-Reti di interconnessione e Omega network.pdf#page=13|13]]

- [[reti-omega-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
