---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=14", "2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=15"]
---

# Composizione strutturale VHDL

## Definizione · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=14|p. 14]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=15|15]]

Dichiarazioni component, signal e port map del mux 4:1.

## Spiegazione · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=14|p. 14]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=15|15]]

La parte dichiarativa dell'architecture contiene i componenti e i segnali interni di collegamento; dopo BEGIN, PORT MAP istanzia le tre copie del mux e connette agli ingressi e all'uscita. I due mux di primo livello producono u0 e u1; il mux finale sceglie con s1. Senza binding esplicito, la slide ricorda l'uso dell'architecture analizzata più recentemente. Per evitare un'implementazione inattesa, si può fissare l'architecture nel binding.

Le tre istanze, nell'ordine della figura, rendono espliciti i due livelli.

```vhdl
mux0: mux_2_1
  Port map(a0 => b0, a1 => b1, s => s0, y => u0);
mux1: mux_2_1
  Port map(a0 => b2, a1 => b3, s => s0, y => u1);
mux2: mux_2_1
  Port map(a0 => u0, a1 => u1, s => s1, y => y0);
```

A sinistra della freccia compare il nome formale del componente, a destra il collegamento effettivo. u0 e u1, prodotti in parallelo, diventano gli ingressi della terza istanza.

![[asdi-l7-2-macchine-p15.jpg]]

## Perché importa

Formalizzazione, sintesi e minimizzazione, composizione modulare, multiplexer e testbench.

## Connessioni

- [[mux-vhdl-stili]] — argomento precedente.
- [[testbench-mux]] — argomento successivo.
- [[macchine-combinatorie-lezione]] — contesto della lezione.

## Fonti · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=14|p. 14]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=15|15]]

- [[macchine-combinatorie-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
