---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=16", "2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=17", "2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=18"]
---

# Testbench e verifica del mux

## Definizione · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=16|p. 16]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=18|18]]

Istanziare il DUT, applicare stimoli, attendere e verificare con assert.

## Spiegazione · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=16|p. 16]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=18|18]]

Il testbench è una design unit senza porte esterne, che istanzia il blocco da verificare, applica stimoli e controlla che l'uscita soddisfi la specifica. La libreria work contiene le design unit compilate; il binding permette di scegliere l'architecture del DUT. Le sequenze di ingresso sono in un process; WAIT lo sospende per un intervallo di simulazione; ASSERT confronta il risultato con il valore atteso e REPORT/SEVERITY segnalano eventuali errori.

Per verificare entrambe le selezioni, fissate a0 e a1 differenti si cambia s da 0 a 1 e si osserva il passaggio dell'uscita da a0 ad a1. Invertendo a0/a1 si controlla anche che nessuna porta sia collegata in modo fisso. La simulazione deve essere letta dopo la stabilizzazione dei segnali.

Il testbench lega esplicitamente il DUT a work.mux_2_1(dataflow). Il vettore input ha indici da 0 a 1, dunque il carattere a sinistra alimenta a0. La dichiarazione del componente resta inutilizzata perché utt istanzia direttamente l’entità con la sua architettura.

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use work.all;
entity mux_2_1_tb is
end mux_2_1_tb;
architecture mux_2_1 of mux_2_1_tb is
  component mux_2_1
    port(a0, a1, s : in STD_LOGIC;
         y : out STD_LOGIC);
  end component;
  signal input : STD_LOGIC_VECTOR(0 to 1) := (others => 'U');
  signal control : STD_LOGIC := 'U';
  signal output : STD_LOGIC := 'U';
begin
  utt: entity work.mux_2_1(dataflow)
    port map(a0 => input(0), a1 => input(1),
             s => control, y => output);
stim_proc : process
begin
  wait for 10 ns;
  input <= "01";
  wait for 10 ns;
  control <= '1';
  wait for 5 ns;
  input <= "00";
  wait for 5 ns;
  input <= "10";
  wait for 5 ns;
  control <= '0';
  assert output = '0'
  report "errore0"
  severity failure;
  wait;
end process;
end;
```

| Istante | input | control | output dopo la stabilizzazione |
|---|---|---|---|
| 10 ns | 01 | U | U |
| 20 ns | 01 | 1 | 1 |
| 25 ns | 00 | 1 | 0 |
| 30 ns | 10 | 1 | 0 |
| 35 ns | 10 | 0 | 1 |

> ⚠️ Contraddizione: a 35 ns il commento indica correttamente a0 = 1 ma l'assert controlla 0. L'assegnazione a control programma un aggiornamento. Prima del wait finale l'assert vede ancora la vecchia uscita 0. La forma d'onda mostra il successivo passaggio a 1 nello stesso istante fisico, dopo i delta cycle.

![[asdi-l7-2-macchine-p18-fig1.png]]

## Perché importa

Formalizzazione, sintesi e minimizzazione, composizione modulare, multiplexer e testbench.

## Connessioni

- [[mux-strutturale-gerarchia]] — argomento precedente.
- [[macchine-combinatorie-lezione]] — contesto della lezione.

## Fonti · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=16|p. 16]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=18|18]]

- [[macchine-combinatorie-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
