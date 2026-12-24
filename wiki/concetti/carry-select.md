---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_6CFU_v2.pdf#page=26", "5-Macchine aritmetiche_6CFU_v2.pdf#page=27", "5-Macchine aritmetiche_6CFU_v2.pdf#page=28"]
---

# Carry select

## Definizione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=26|p. 26]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=28|28]]

Ridurre la profondità di carry anticipando entrambi i casi.

## Spiegazione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=26|p. 26]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=28|28]]

Dividere n=P·M bit in P blocchi da M bit. Il primo è un RCA; ogni successivo calcola due risultati e carry in parallelo, assumendo carry 0 oppure 1. Un mux 2:1, pilotato dal carry effettivo del blocco precedente, sceglie la coppia corretta.

Sia $T_{FA}$ il tempo di carry del FA e $T_{MUX}$ quello del mux. Il primo carry è pronto in $MT_{FA}$; ciascun blocco successivo attende un mux. Ritardo complessivo:
$$
T=M T_{FA}+(P-1)T_{MUX}
$$
Per P=3,M=4 si ha $4T_{FA}+2T_{MUX}$; costo maggiore del RCA perché i blocchi successivi sono duplicati.

![[asdi-l10-5-macchine-p27-fig1.png]]

### Costo della scelta anticipata · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=27|p. 27]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=28|28]]

Tre blocchi da quattro bit coprono dodici colonne. Il primo contiene quattro FA. Il secondo e il terzo ne contengono otto ciascuno perché preparano sia la somma con riporto entrante 0 sia quella con riporto entrante 1. Si contano quindi 4 + 8 + 8 = 20 FA e due selettori di blocco. Con un RCA unico servirebbero dodici FA.

I cinque RCA da quattro bit partono insieme. Quando arriva il riporto del primo, il secondo blocco ha già calcolato le due alternative. Si attende un mux per ottenere il riporto da consegnare al terzo e un altro per scegliere il risultato finale. Il vantaggio dipende quindi dal ritardo dei selettori.

## Perché importa

Sommatori RCA, CLA, carry-select e carry-save; moltiplicatori paralleli e sequenziali, Robertson e Booth.

## Connessioni

- [[carry-look-ahead]] — argomento precedente.
- [[carry-save]] — argomento successivo.
- [[macchine-aritmetiche-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=26|p. 26]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=28|28]]

- [[macchine-aritmetiche-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
