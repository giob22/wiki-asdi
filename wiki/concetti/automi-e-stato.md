---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=1", "3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=2", "3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=3", "3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=4"]
---

# Automi a stati finiti e memoria

## Definizione · [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=1|p. 1]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=4|4]]

Formalizzare stato, transizione e uscita secondo Mealy/Moore.

## Spiegazione · [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=1|p. 1]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=4|4]]

La macchina sequenziale dipende dagli ingressi correnti e dal passato, sintetizzato nello **stato**. Un'unità di controllo genera segnali per la parte operativa (registri, bus, ALU).

Un automa è la quintupla $(Q,I,U,t,w)$: Q stati, I ingressi, U uscite. $t:Q\times I\to Q$ determina il prossimo stato.

- Mealy: $w:Q\times I\to U$, uscite associate alle transizioni (stato e ingresso).
- Moore: $w:Q\to U$, uscita associata solo allo stato.

Il grafo usa nodi per stati e archi per transizioni: nell'esempio Mealy si annota ingresso/uscita sull'arco, nel Moore l'uscita nel nodo.

![[asdi-l8-3-macchine-p4-fig1.png]]

## Perché importa

Automi di Mealy e Moore, memoria di stato, codifica e descrizione VHDL a uno/due processi.

## Connessioni

- [[modello-huffman]] — argomento successivo.
- [[macchine-sequenziali-lezione]] — contesto della lezione.

## Fonti · [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=1|p. 1]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=4|4]]

- [[macchine-sequenziali-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
