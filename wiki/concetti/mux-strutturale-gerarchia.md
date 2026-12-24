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

Le istanze mux0 e mux1 compongono il primo livello, mux2 il secondo.

> ⚠️ Contraddizione: il disegno di p. 15 ripete b2 sul quarto ingresso. Il port map collega b3.

```vhdl
entity mux_4_1 is
  port(b0, b1, b2, b3, s0, s1 : in STD_LOGIC;
       y0 : out STD_LOGIC);
end mux_4_1;
architecture structural of mux_4_1 is
  signal u0 : STD_LOGIC := '0';
  signal u1 : STD_LOGIC := '0';
  component mux_2_1
    port(a0, a1, s : in STD_LOGIC;
         y : out STD_LOGIC);
  end component;
begin
mux0: mux_2_1
  Port map(a0 => b0, a1 => b1, s => s0, y => u0);
mux1: mux_2_1
  Port map(a0 => b2, a1 => b3, s => s0, y => u1);
mux2: mux_2_1
  Port map(a0 => u0, a1 => u1, s => s1, y => y0);
end structural;
```

A sinistra della freccia compare il nome formale del componente, a destra il collegamento effettivo. u0 e u1, prodotti in parallelo, diventano gli ingressi della terza istanza.

## Perché importa

Formalizzazione, sintesi e minimizzazione, composizione modulare, multiplexer e testbench.

## Connessioni

- [[mux-vhdl-stili]] — argomento precedente.
- [[testbench-mux]] — argomento successivo.
- [[macchine-combinatorie-lezione]] — contesto della lezione.

## Fonti · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=14|p. 14]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=15|15]]

- [[macchine-combinatorie-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
