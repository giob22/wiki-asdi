---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=14", "3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=15"]
---

# Reset e codifica degli stati con la sintesi

## Definizione · [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=14|p. 14]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=15|15]]

Introdurre inizializzazione, reset e codifiche one-hot, gray, compact e user.

## Spiegazione · [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=14|p. 14]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=15|15]]

Per agevolare il riconoscimento di una FSM da parte dei tool Xilinx: stato iniziale e reset sincrono o asincrono; sensitivity list completa nel processo combinatorio; assegnazione nel processo sequenziale se si vuole l'uscita registrata.

| Codifica | Caratteristica |
|---|---|
| one-hot | un FF per stato, un solo bit alto; adatta agli FPGA con molti FF |
| Gray | un bit varia nelle successioni previste dalla codifica |
| compact | minimizza il numero di bit |
| user | assegnazione esplicita dell'utente |
| auto | il tool sceglie secondo area/prestazioni |

Per esempio otto stati richiedono 8 bit in one-hot oppure 3 in codifica binaria compatta ($2^3=8$). L'attributo fsm_encoding of my_state può specificare, tra gli altri, SEQUENTIAL, GRAY, JOHNSON, ONE_HOT o AUTO.

Nel primo esempio il reset viene campionato al fronte. Nel secondo, una variazione di rst risveglia il processo anche fra due fronti. I commenti indicano i rami lasciati in sospeso a p. 14.

```vhdl
SYNC_PROC : process (clk)
begin
  if rising_edge(clk) then
    if (reset = '1') then
      state <= S0;
    else
      state <= next_state;
    end if;
  end if;
end process;

process (clk, rst)
begin
  if (rst='1') then
    -- ...
  elsif (clk'event and clk='1') then
    -- ...
  end if;
end process;
```

## Perché importa

Automi di Mealy e Moore, memoria di stato, codifica e descrizione VHDL a uno/due processi.

## Connessioni

- [[fsm-vhdl-process]] — argomento precedente.
- [[macchine-sequenziali-lezione]] — contesto della lezione.

## Fonti · [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=14|p. 14]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=15|15]]

- [[macchine-sequenziali-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
