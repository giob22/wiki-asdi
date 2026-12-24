---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_6CFU_v2.pdf#page=29", "5-Macchine aritmetiche_6CFU_v2.pdf#page=30", "5-Macchine aritmetiche_6CFU_v2.pdf#page=31", "5-Macchine aritmetiche_6CFU_v2.pdf#page=32", "5-Macchine aritmetiche_6CFU_v2.pdf#page=33", "5-Macchine aritmetiche_6CFU_v2.pdf#page=34", "5-Macchine aritmetiche_6CFU_v2.pdf#page=35"]
---

# Carry save e alberi di sommatori

## Definizione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=29|p. 29]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=35|35]]

Sommare più operandi senza propagare carry a ogni somma parziale.

## Spiegazione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=29|p. 29]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=35|35]]

Per X+Y+Z, due RCA in serie propagano due volte il riporto. Si può invece far operare un FA su ciascuna colonna (x_i,y_i,z_i) indipendentemente: produce t_i (somma) e cs_i (riporto). Il carry ha peso doppio rispetto alla somma in quella posizione, perciò l'identità di valore è

$$
X+Y+Z=T+(CS\ll1).
$$

Esempio su quattro bit: X=3=0011, Y=5=0101, Z=6=0110. Colonne da destra: 1+1+0=2→t0=0,cs0=1; 1+0+1=2→t1=0,cs1=1; 0+1+1=2→t2=0,cs2=1; 0+0+0=0. T=0000, CS=0111, shift=1110=14, somma esatta. Un unico RCA finale combina T e carry traslato. Collegando più carry-save logic si riducono molti termini a due, con peso conservato a ogni stadio. L'implementazione strutturale usa FA in parallelo prima dell'RCA finale.

![[asdi-l10-5-macchine-p33-fig1.png]]

**Lettura dei due generate.** N vale 8 per default. Il primo livello usa un full adder per colonna senza dipendenza fra colonne. Il secondo somma i riporti differiti.

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
entity carry_save is
  generic(N : natural := 8);
  port(X, Y, Z : in std_logic_vector(N-1 downto 0);
       s : out std_logic_vector(N+1 downto 0));
end carry_save;
architecture structural of carry_save is
  component full_adder is
    port(a, b, cin : in std_logic;
         r, cout : out std_logic);
  end component;
  signal cs : std_logic_vector(N-1 downto 0);
  signal t, temp : std_logic_vector(N downto 0);
begin
cs0ton1: for i in 0 to N-1 generate
  csi: full_adder port map(X(i),Y(i),Z(i),t(i),cs(i));
end generate;
t(N)<='0';
temp(0)<='0';
fa0ton1: for i in 0 to N-1 generate
  fa: full_adder port map(t(i+1),cs(i),temp(i),s(i+1),temp(i+1));
end generate;
```

t(N) estende con zero la somma parziale. temp(0) inizializza il riporto della catena finale. Per i uguale a zero cs(0) si somma a t(1), poiché entrambi hanno peso due. Il riporto temp(1) passa al peso quattro.

> ⚠️ Contraddizione: il frammento visibile si interrompe al secondo end generate. Il vettore s è dichiarato da N+1 a 0 ma qui sono assegnati solo gli indici da 1 a N. I due estremi corrispondono alla somma t(0) e al riporto finale temp(N).

![[asdi-l10-5-macchine-p35-fig1.png]]

### Dai tempi delle singole colonne all’albero 3 a 2 · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=33|p. 33]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=35|35]]

Nella figura a quattro colonne tutte le celle CS terminano dopo 2Δ. La somma di peso zero è già definitiva. La prima cella dell'RCA somma t1, cs0 e zero e termina a 4Δ. Le successive attendono il riporto precedente e terminano a 6Δ, 8Δ e 10Δ. Le ultime due uscite provengono dalla stessa cella, perciò s5 e s4 sono disponibili insieme.

Nell'albero le nove righe L00–L08 diventano sei mediante tre compressori in parallelo. Due compressori riducono sei righe a quattro. Poi se ne comprimono tre lasciando passare la quarta, ottenendo tre righe. Un ultimo compressore produce le due righe finali. La sequenza è dunque 9 → 6 → 4 → 3 → 2, con sette compressori su quattro livelli. A ogni livello si riallinea il riporto di una posizione verso il peso maggiore, esattamente una volta.

## Perché importa

Sommatori RCA, CLA, carry-select e carry-save; moltiplicatori paralleli e sequenziali, Robertson e Booth.

## Connessioni

- [[carry-select]] — argomento precedente.
- [[prodotti-parziali]] — argomento successivo.
- [[macchine-aritmetiche-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=29|p. 29]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=35|35]]

- [[macchine-aritmetiche-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
