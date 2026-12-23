---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_6CFU_v2.pdf#page=6", "5-Macchine aritmetiche_6CFU_v2.pdf#page=7", "5-Macchine aritmetiche_6CFU_v2.pdf#page=8", "5-Macchine aritmetiche_6CFU_v2.pdf#page=9", "5-Macchine aritmetiche_6CFU_v2.pdf#page=10"]
---

# Half adder e full adder

## Definizione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=6|p. 6]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=10|10]]

Derivare somma e riporto di due o tre bit.

## Spiegazione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=6|p. 6]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=10|10]]

Half adder: due bit x,y in ingresso, somma S e riporto C. $S=x\oplus y$, $C=xy$; per 1+1 si ha S=0,C=1, valore binario 10.

Full adder: aggiunge anche il riporto entrante $c_i$. La forma canonica per S ha i mintermini con numero dispari di 1; il carry vale 1 con almeno due ingressi alti.

$$
S=x\oplus y\oplus c_i,\quad c_{i+1}=xy+(x\oplus y)c_i
$$

Due HA: il primo genera p=x XOR y, g=xy; il secondo somma p e c_i e genera il secondo carry pc_i. OR dei due riporti. La forma dataflow VHDL usa due assegnazioni concorrenti, con operatori xor, and, or. Per x=y=c_i=1, p=0, g=1; S=1, carry=1 (risultato 3=11).

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
entity full_adder is
  port (a,b, c_in: in std_logic;
        s, c_out: out std_logic);
end full_adderadder;
architecture dataflow of full_adder is
begin
  s <=((a xor b) xor c_in);
  c_out <= ((a and b) or (c_in and (a xor b)));
end dataflow;
```

> ⚠️ Contraddizione: la chiusura full_adderadder non coincide con full_adder. Per compilare la dichiarazione occorre chiudere con end full_adder.

La prima assegnazione calcola la parità dei tre ingressi. La seconda genera un riporto se a e b valgono entrambi uno oppure se ne vale uno solo e arriva c_in. Le due assegnazioni sono concorrenti.

![[asdi-l10-5-macchine-p10.jpg]]

## Perché importa

Sommatori RCA, CLA, carry-select e carry-save; moltiplicatori paralleli e sequenziali, Robertson e Booth.

## Connessioni

- [[progetto-unita-aritmetiche]] — argomento precedente.
- [[ripple-carry-e-sottrattore]] — argomento successivo.
- [[macchine-aritmetiche-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=6|p. 6]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=10|10]]

- [[macchine-aritmetiche-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
