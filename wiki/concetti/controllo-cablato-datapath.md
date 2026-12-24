---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["7-Controllo cablato e microprogrammato.pdf#page=1", "7-Controllo cablato e microprogrammato.pdf#page=2", "7-Controllo cablato e microprogrammato.pdf#page=3", "7-Controllo cablato e microprogrammato.pdf#page=4", "7-Controllo cablato e microprogrammato.pdf#page=5"]
---

# Controllo cablato e calcolo A mod B

## Definizione · [[7-Controllo cablato e microprogrammato.pdf#page=1|p. 1]]–[[7-Controllo cablato e microprogrammato.pdf#page=5|5]]

Usare una FSM per comandare registri, mux e ALU.

## Spiegazione · [[7-Controllo cablato e microprogrammato.pdf#page=1|p. 1]]–[[7-Controllo cablato e microprogrammato.pdf#page=5|5]]

Una CU cablata è una FSM i cui stati sono fasi del controllo e le cui uscite pilotano il datapath. In alternativa una ROM contiene microistruzioni, una parola di controllo per passo, indirizzate da un microPC.

Esempio A mod B su 8 bit positivi (B diverso da zero). Datapath con registri A/B, mux, sottrattore. La FSM carica A (in1), carica B (in2), entra in op e calcola A−B. Se il carry segnala differenza non negativa, aggiorna A e ripete; altrimenti mantiene A e azzera B. L'uscita espone quindi A−0. Se A=17,B=5: 17→12→7→2; 2−5 è negativo, quindi lascia A=2 e azzera B; risultato 2. Il carry unsigned del sottrattore è qui interpretato come assenza di prestito, non il segno signed in generale.
Il listato VHDL della slide sceglie in op il cammino condizionato da Cout; il caso B=0 non termina senza gestione dedicata.

Il registro di stato controlla start sul fronte. Se è alto forza in1, altrimenti carica next_state. La rete combinatoria pone inizialmente a zero le abilitazioni e i selettori. in1 seleziona e carica A, in2 seleziona e carica B. Il processo combinatorio assegna valori predefiniti prima del case. Ogni stato sovrascrive solo i comandi necessari.

```vhdl
library IEEE;
use IEEE.STD_LOGIC_1164.ALL;
use work.all;
entity controller is
  port(clk, start, Cout : in std_logic;
       selA, enA, selB, enB : out std_logic);
end controller;
architecture two_process of controller is
  type state is (idle, in1, in2, op);
  signal current_state, next_state : state;
begin
Comb: PROCESS (current_state, Cout) IS
BEGIN
  selA <= '0'; enA <= '0';
  selB <= '0'; enB <= '0';
  next_state <= idle;
  CASE current_state IS
    WHEN idle => next_state <= idle;
    WHEN in1 =>
      selA <= '1';
      enA <= '1';
      next_state <= in2;
    WHEN in2 =>
      selB <= '1';
      enB <= '1';
      next_state <= op;
```

Il ramo decisivo completa il case.

```vhdl
WHEN op =>
  IF Cout='1' THEN
    enA <= '1';
    next_state <= op;
  ELSE
    enB <= '1';
    next_state <= idle;
  END IF;
  END case;
END PROCESS;
```

Con Cout alto la sottrazione è consentita, il nuovo valore entra in A e si ripete la prova. Con Cout basso si abilita B e si torna in attesa. Se start restasse alto a ogni fronte, il registro continuerebbe a caricare in1.

![[asdi-l14-7-controllo-p4-fig1.png|525]]

Il processo che conserva lo stato usa start con priorità sul percorso ordinario.

```vhdl
reg_state: PROCESS (clk)
BEGIN
  IF (clk'event and clk = '1') THEN
    IF (start = '1') THEN current_state <= in1;
    ELSE current_state <= next_state;
    END IF;
  END IF;
END PROCESS reg_state;
end two_process;
```

### Il caso di uguaglianza nel calcolo del resto · [[7-Controllo cablato e microprogrammato.pdf#page=3|p. 3]]–[[7-Controllo cablato e microprogrammato.pdf#page=5|5]]

Per il sottrattore a otto bit il secondo operando viene invertito e si aggiunge il riporto iniziale 1. Quando A e B sono uguali, A più il complemento bit a bit di A dà 255. Con il riporto iniziale si ottiene 256, quindi Cout = 1 e la parte bassa è 00000000. Il controllore abilita A e conserva lo zero. Alla prova successiva zero meno B, con B positivo, non produce riporto e si conclude il calcolo.

> ⚠️ Contraddizione: il diagramma indica A−B > 0. Il test su Cout del listato comprende anche l'uguaglianza. Fermarsi prima di memorizzare lo zero restituirebbe B per un multiplo esatto. La fase finale indicata come end nel diagramma corrisponde al ritorno in idle del codice.

![[asdi-l14-7-controllo-p3-fig1.png]]

## Perché importa

Unità di controllo, esempio A mod B, microfasi CPU, control store e codifica della control word.

## Connessioni

- [[controllo-microprogrammato-mod]] — argomento successivo.
- [[controllo-cablato-microprogrammato-lezione]] — contesto della lezione.

## Fonti · [[7-Controllo cablato e microprogrammato.pdf#page=1|p. 1]]–[[7-Controllo cablato e microprogrammato.pdf#page=5|5]]

- [[controllo-cablato-microprogrammato-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
