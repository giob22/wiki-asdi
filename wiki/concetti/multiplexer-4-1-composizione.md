---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=5", "2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=6"]
---

# Multiplexer 4:1: progetto diretto e modulare

## Definizione · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=5|p. 5]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=6|6]]

Derivare la selezione a due bit e la struttura a tre mux 2:1.

## Spiegazione · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=5|p. 5]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=6|6]]

Il 4:1 ha ingressi $A_0,A_1,A_2,A_3$, selettori $a_1,a_0$ e uscita U. I due bit codificano quattro alternative.

$$
U=A_0\bar a_1\bar a_0+A_1\bar a_1a_0+A_2a_1\bar a_0+A_3a_1a_0
$$

| selezione | U |
|---|---|
| 00 | A0 |
| 01 | A1 |
| 10 | A2 |
| 11 | A3 |

Progetto modulare: due mux 2:1 pilotati da $a_0$ selezionano rispettivamente nelle coppie (A0,A1) e (A2,A3). Un terzo mux sceglie fra le due uscite con $a_1$. Esempio: selezione 10 → primo stadio A0 e A2, secondo stadio sceglie A2. Lo schema è equivalente alla forma SOP, ma riusa tre blocchi esistenti.

![[asdi-l7-2-macchine-p6-fig1.png]]

## Perché importa

Formalizzazione, sintesi e minimizzazione, composizione modulare, multiplexer e testbench.

## Connessioni

- [[progetto-reti-combinatorie]] — argomento precedente.
- [[mux-vhdl-stili]] — argomento successivo.
- [[macchine-combinatorie-lezione]] — contesto della lezione.

## Fonti · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=5|p. 5]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=6|6]]

- [[macchine-combinatorie-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
