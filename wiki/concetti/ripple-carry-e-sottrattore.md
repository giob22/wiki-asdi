---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_6CFU_v2.pdf#page=11", "5-Macchine aritmetiche_6CFU_v2.pdf#page=12", "5-Macchine aritmetiche_6CFU_v2.pdf#page=13", "5-Macchine aritmetiche_6CFU_v2.pdf#page=14", "5-Macchine aritmetiche_6CFU_v2.pdf#page=15", "5-Macchine aritmetiche_6CFU_v2.pdf#page=16", "5-Macchine aritmetiche_6CFU_v2.pdf#page=17", "5-Macchine aritmetiche_6CFU_v2.pdf#page=18", "5-Macchine aritmetiche_6CFU_v2.pdf#page=19"]
---

# RCA, sottrattore e overflow

## Definizione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=11|p. 11]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=19|19]]

Propagare il carry e unificare addizione/sottrazione mediante complemento a due.

## Spiegazione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=11|p. 11]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=19|19]]

Una catena di n full adder somma due parole di n bit, passando il riporto uscente allo stadio più significativo. Con carry c0=0 è un sommatore. Il costo nel modello di porta delle slide è 5n porte e il ritardo critico $2\Delta n$, dove Δ è il ritardo di una porta (unità temporale). In complemento a due il carry finale **non coincide** con overflow signed: overflow avviene quando due operandi di pari segno producono risultato di segno opposto. Per esempio a 4 bit 0111+0001=1000, overflow positivo.

Sottrazione $A-B=A+\bar B+1$ modulo $2^n$. Per 5−3 (0101−0011), invertire B=1100, aggiungere 1: 0101+1101=1 0010, risultato 0010. L'addizionatore/sottrattore usa XOR di ciascun bit B con Subtract e c0=Subtract: con 0 B invariato e somma; con 1 B invertito e +1. Nel caso unsigned carry=1 segnala assenza di prestito, mentre in signed si controlla l'overflow. Il VHDL strutturale collega il blocco XOR bit a bit al componente RCA.

![[asdi-l10-5-macchine-p14-fig1.png]]

**Sommatore e sottrattore a otto bit.** Il segnale complementoy è largo quanto Y. Il generate replica una XOR per ciascuna posizione.

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
entity adder_sub is
  port(X, Y : in std_logic_vector(7 downto 0);
       cin : in std_logic;
       Z : out std_logic_vector(7 downto 0);
       cout : out std_logic);
end adder_sub;
architecture structural of adder_sub is
  component ripple_carry is
    port(X, Y : in std_logic_vector(7 downto 0);
         c_in : in std_logic;
         c_out : out std_logic;
         Z : out std_logic_vector(7 downto 0));
  end component;
  signal complementoy : std_logic_vector(7 downto 0);
begin
complemento_y: FOR i IN 0 TO 7 GENERATE
  complementoy(i)<=Y(i) xor cin;
END GENERATE;
RA: ripple_carry port map(X, complementoy, cin, cout, Z);
end structural;
```

La stessa linea cin raggiunge le otto XOR e il riporto iniziale di RA. Per cin basso l'operazione è X + Y + 0. Per cin alto è X più il complemento bit a bit di Y più 1. La quarta porta è il riporto finale, la quinta il vettore risultato.

## Perché importa

Sommatori RCA, CLA, carry-select e carry-save; moltiplicatori paralleli e sequenziali, Robertson e Booth.

## Connessioni

- [[sommatori-mezzo-e-intero]] — argomento precedente.
- [[carry-look-ahead]] — argomento successivo.
- [[macchine-aritmetiche-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=11|p. 11]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=19|19]]

- [[macchine-aritmetiche-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
