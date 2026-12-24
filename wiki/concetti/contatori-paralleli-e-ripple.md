---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["4-Progetto di contatori.pdf#page=6", "4-Progetto di contatori.pdf#page=7", "4-Progetto di contatori.pdf#page=8", "4-Progetto di contatori.pdf#page=9"]
---

# Contatori per composizione: parallelo e seriale

## Definizione · [[4-Progetto di contatori.pdf#page=6|p. 6]]–[[4-Progetto di contatori.pdf#page=9|9]]

Confrontare clock comune e ripple asincrono e motivare il fronte di discesa.

## Spiegazione · [[4-Progetto di contatori.pdf#page=6|p. 6]]–[[4-Progetto di contatori.pdf#page=9|9]]

Nel parallelo ciascun FF riceve clock comune e un'opportuna funzione di abilitazione; nel seriale il segnale di conteggio arriva al primo FF, ogni successivo è comandato dall'uscita del precedente: i ritardi si accumulano e possono apparire stati intermedi errati.

Per un conteggio crescente nella catena ripple il successivo FF deve commutare quando il precedente passa 1→0 (carry), cioè sul fronte di discesa. Il primo stadio può usare il fronte opposto; si preferisce uniformità. Con la convenzione di clock scelta nelle slide si usano FF edge triggered sul fronte di discesa.

Implementazione mod-16 seriale: quattro T-FF in catena; S1–S4 collegano le uscite/clock, concatenazione con & per formare la parola di conteggio. La divisione di frequenza per 2 a ogni stadio implica che l'ultimo FF ha frequenza clock/16. Non leggere l'uscita prima della propagazione della catena.

![[asdi-l9-4-progetto-p7-fig1.png]]

![[asdi-l9-4-progetto-p7-fig2.png]]

![[asdi-l9-4-progetto-p8-fig1.png]]

**Contatore seriale a quattro stadi.** Il flip-flop della slide inverte il proprio stato solo sul fronte di discesa, salvo il reset asincrono prioritario.

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
entity ffT is
  port(clk, reset : in std_logic; Y : out std_logic);
end ffT;
architecture rtl of ffT is
  signal TY : std_logic;
begin
ff: process(clk,reset)
begin
  if(reset='1') then
    TY<='0';
  elsif(clk'event AND clk='0') then
    TY<=not TY;
  end if;
end process;
Y<=TY;
end rtl;
```

I port map associano nell'ordine clock, reset e uscita. Solo ff1 riceve direttamente C. R raggiunge tutti i componenti.

```vhdl
entity cont_16_s is
  port(C, R : in std_logic;
       cont : out std_logic_vector(0 to 3));
end cont_16_s;
architecture structural of cont_16_s is
  component ffT is
    port(clk, reset : in std_logic; Y : out std_logic);
  end component;
  signal S1, S2, S3, S4 : std_logic;
begin
ff1: ffT port map(C, R, S1);
ff2: ffT port map(S1, R, S2);
ff3: ffT port map(S2, R, S3);
ff4: ffT port map(S3, R, S4);
cont<=S4 & S3 & S2 & S1;
end structural;
```

S1 cambia a ogni discesa di C. S2 cambia ogni due discese di C, S3 ogni quattro e S4 ogni otto. La concatenazione pone S4 a sinistra e S1 a destra. Nel passaggio da 0111 a 1000 cadono prima S1, poi S2, poi S3 e infine sale S4. Il ritardo si accumula lungo la catena.

## Perché importa

Contatori sincroni, composizione a cascata, riduzione di modulo e incremento variabile.

## Connessioni

- [[contatori-modulo-e-sintesi]] — argomento precedente.
- [[contatori-modulo-ridotto]] — argomento successivo.
- [[progetto-contatori-lezione]] — contesto della lezione.

## Fonti · [[4-Progetto di contatori.pdf#page=6|p. 6]]–[[4-Progetto di contatori.pdf#page=9|9]]

- [[progetto-contatori-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
