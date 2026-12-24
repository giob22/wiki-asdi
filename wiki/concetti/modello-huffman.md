---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=5", "3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=6", "3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=7", "3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=8", "3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=9"]
---

# Modello di Huffman e struttura di una FSM

## Definizione · [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=5|p. 5]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=9|9]]

Separare combinatorio di prossimo stato/uscita e memoria retroazionata.

## Spiegazione · [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=5|p. 5]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=9|9]]

Il corso usa un criterio di stabilità: una macchina asincrona con ingresso mantenuto raggiunge uno stato stabile; una macchina sincrona può continuare a evolvere finché è applicato l'ingresso. La durata dell'ingresso e i tempi di reazione influenzano lo stato.

Il modello di Huffman separa blocco combinatorio (funzioni t,w) e memoria che retroaziona q. Nella macchina sincrona si usano flip-flop con tempificazione per impedire evoluzioni incontrollate.

- Strutturale: porte e flip-flop istanziati; numero di componenti crescente.
- Comportamentale: diagramma FSM in process. Con due processi, il primo calcola prossimo stato e uscita, il secondo cattura prossimo stato al clock; si può separare l'uscita in un terzo processo. Alternativa: un solo process sequenziale.

![[asdi-l8-3-macchine-p6-fig1.png]]

## Perché importa

Automi di Mealy e Moore, memoria di stato, codifica e descrizione VHDL a uno/due processi.

## Connessioni

- [[automi-e-stato]] — argomento precedente.
- [[fsm-vhdl-process]] — argomento successivo.
- [[macchine-sequenziali-lezione]] — contesto della lezione.

## Fonti · [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=5|p. 5]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=9|9]]

- [[macchine-sequenziali-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
