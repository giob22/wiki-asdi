---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["7-Controllo cablato e microprogrammato.pdf#page=6", "7-Controllo cablato e microprogrammato.pdf#page=7", "7-Controllo cablato e microprogrammato.pdf#page=8"]
---

# Microprogrammare A mod B

## Definizione · [[7-Controllo cablato e microprogrammato.pdf#page=6|p. 6]]–[[7-Controllo cablato e microprogrammato.pdf#page=8|8]]

Costruire ROM, sequenza microPC e salto condizionato.

## Spiegazione · [[7-Controllo cablato e microprogrammato.pdf#page=6|p. 6]]–[[7-Controllo cablato e microprogrammato.pdf#page=8|8]]

La ROM contiene quattro parole corrispondenti alle fasi della FSM: campi enA, selA, enB, selB, PC_next e JCout. Il microPC indirizza la parola corrente, che fornisce controllo e prossimo indirizzo. A op il microprogramma nominale ritorna a op: JCout segnala che la logica esterna deve decidere in base a Cout. Se Cout=1 si carica A e si ripete; se Cout=0 non si sovrascrive A, si predispone B=0 e si torna a idle (indirizzo 00). Start controlla la partenza; opportuni segnali di enable vengono modificati dalla logica combinatoria. La separazione ROM/logica esterna consente di cambiare sequenza senza riprogettare tutta la rete.

![[asdi-l14-7-controllo-p6-fig1.png]]

**Costruzione della ROM.** I quattro indirizzi si ottengono dai due bit del PC. Ogni parola raggruppa due bit di indirizzo e cinque bit di controllo.

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.std_logic_arith.all;
use work.all;
entity MicroROM is
  port(PC : in unsigned(1 downto 0);
       PC_next : out unsigned(1 downto 0);
       JCout, enA, selA, enB, selB : out std_logic);
end MicroROM;
architecture synth of MicroROM is
TYPE Controllo_type IS RECORD
  PC_next : unsigned(1 downto 0);
  JCout : std_logic;
  enA : std_logic;
  selA : std_logic;
  enB : std_logic;
  selB : std_logic;
END RECORD;
```

Le costanti della microROM specificano i campi nell'ordine del record.

```vhdl
CONSTANT idle : Controllo_type := (
  PC_next => "00", JCout => '0',
  enA => '0', selA => '0', enB => '0', selB => '0');
CONSTANT in1 : Controllo_type := (
  PC_next => "10", JCout => '0',
  enA => '1', selA => '1', enB => '0', selB => '0');
CONSTANT in2 : Controllo_type := (
  PC_next => "11", JCout => '0',
  enA => '0', selA => '0', enB => '1', selB => '1');
CONSTANT op : Controllo_type := (
  PC_next => "11", JCout => '1',
  enA => '1', selA => '0', enB => '1', selB => '0');
```

In idle nessun registro si carica. in1 abilita il percorso esterno verso A e prepara l'indirizzo 10. in2 fa lo stesso per B e prepara 11. In op i due enable nella parola sono entrambi a uno. Il bit JCout attiva però la logica esterna, che determina quali enable raggiungono effettivamente i registri.

La ROM associa ogni indirizzo a una microistruzione. La conversione del PC seleziona la riga da leggere.

```vhdl
TYPE ROM_TYPE IS ARRAY(0 to 3) OF Controllo_type;
CONSTANT ROM : ROM_type := (
  0 => idle,
  1 => in1,
  2 => in2,
  3 => op
);
SIGNAL Controllo : Controllo_type;
BEGIN
  Controllo <= ROM(conv_integer(PC));
  PC_next <= Controllo.PC_next;
  JCout <= Controllo.JCout;
  enA <= Controllo.enA;
  selA <= Controllo.selA;
  enB <= Controllo.enB;
  selB <= Controllo.selB;
end synth;
```

Nell'architettura del controllore le uscite selA e selB attraversano direttamente il port map. Le abilitazioni della ROM vengono prima raccolte in enA_tmp ed enB_tmp.

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use IEEE.std_logic_arith.all;
use work.all;
entity controller is
  port(clk, start, Cout : in std_logic;
       selA, enA, selB, enB : out std_logic);
end controller;
architecture microrom of controller is
  component MicroROM
  port(PC : in unsigned(1 downto 0);
       PC_next : out unsigned(1 downto 0);
       JCout, enA, selA, enB, selB : out std_logic);
  end component;
SIGNAL PC_next, PC : unsigned(1 downto 0);
SIGNAL enA_tmp, enB_tmp, JCout : std_logic;
BEGIN
  rom: MicroROM
  PORT MAP (
    PC => PC,
    PC_next => PC_next,
    JCout => JCout,
    enA => enA_tmp,
    selA => selA,
    enB => enB_tmp,
    selB => selB);
```

Il controllore esterno distingue l'avvio, il normale avanzamento e il salto condizionato.

```vhdl
reg_PC: PROCESS (clk)
BEGIN
  IF (clk'event and clk = '1') THEN
    IF (start = '1') THEN PC <= "01";
    ELSIF (JCout='0') THEN PC <= PC_next
    ELSE
      IF (Cout='0') THEN
        PC <= "00";
      END IF;
    END IF;
  END IF;
END PROCESS reg_PC;

enA <= enA_tmp WHEN JCout='0' ELSE Cout;
enB <= enB_tmp WHEN JCout='0' ELSE not(Cout);
end microrom;
```

> ⚠️ Contraddizione: nel ramo ELSIF della slide manca il punto e virgola dopo PC_next. Per compilare, l'assegnazione va terminata prima di ELSE.

In op con Cout alto nessuna assegnazione cambia PC, che resta a 11. Le due assegnazioni concorrenti abilitano solo A. Quando Cout scende, si abilita invece B e al fronte si torna a 00. Il circuito risolve così il ciclo che la sola ROM ripeterebbe indefinitamente.

## Perché importa

Unità di controllo, esempio A mod B, microfasi CPU, control store e codifica della control word.

## Connessioni

- [[controllo-cablato-datapath]] — argomento precedente.
- [[cpu-controllo-isa]] — argomento successivo.
- [[controllo-cablato-microprogrammato-lezione]] — contesto della lezione.

## Fonti · [[7-Controllo cablato e microprogrammato.pdf#page=6|p. 6]]–[[7-Controllo cablato e microprogrammato.pdf#page=8|8]]

- [[controllo-cablato-microprogrammato-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
