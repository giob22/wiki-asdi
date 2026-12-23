---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=7", "2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=8", "2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=9", "2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=10", "2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=11", "2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=12", "2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=13"]
---

# Multiplexer 2:1 nei diversi stili VHDL

## Definizione · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=7|p. 7]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=13|13]]

Distinguere interfaccia, equazione concorrente, WHEN ELSE, WITH SELECT e process.

## Spiegazione · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=7|p. 7]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=13|13]]

L'entity separa l'interfaccia dal comportamento nell'architecture; una stessa entity può avere più implementazioni. Il mux 2:1 dell'esempio ha ingressi a0, a1, s e uscita y, di tipo std_logic (nove valori). Il dataflow descrive l'equazione; il conditional signal assignment prova condizioni in ordine e richiede un caso finale; il selected assignment confronta per uguaglianza, con casi disgiunti ed esaustivi. L'assegnazione concorrente viene rivalutata quando variano gli operandi. Nel behavioral tutti i segnali letti devono essere nella sensitivity list; ogni ramo deve assegnare l'uscita per evitare latch indesiderati. Una descrizione non comporta necessariamente un'implementazione equivalente a livello fisico: dipende dagli strumenti di sintesi.

L'interfaccia rimane la stessa nelle cinque architetture. Le prime tre calcolano l'uscita con un'assegnazione concorrente.

```vhdl
entity mux_2_1 is
  port(a0 : in STD_LOGIC;
       a1 : in STD_LOGIC;
       s  : in STD_LOGIC;
       y  : out STD_LOGIC);
end mux_2_1;

architecture dataflow of mux_2_1 is
begin
  y <= ((a0 AND (NOT s)) OR (a1 AND s));
end dataflow;

architecture alternative of mux_2_1 is
begin
  y <= a0 when s = '0' else
       a1 when s = '1' else
       '-';
end alternative;

architecture alternative2 of mux_2_1 is
begin
  with s select
    y <= a0 when '0',
         a1 when '1',
         '-' when others;
end alternative2;
```

Con s a zero il primo AND lascia passare a0 e il secondo forza zero. Con s a uno accade il contrario. La seconda versione prova le condizioni nell'ordine scritto, la terza seleziona un caso esclusivo. Con s indefinito le ultime due assegnano esplicitamente il valore don't care. L'equazione con AND e OR segue invece le tabelle degli operatori di STD_LOGIC.

```vhdl
architecture behavioral of mux_2_1 is
begin
  process (a0, a1, s)
  begin
    case s is
      when '0' => y <= a0;
      when '1' => y <= a1;
      when others => y <= '-';
    end case;
  end process;
end behavioral;

architecture behavioral1 of mux_2_1 is
begin
  process (a0, a1, s)
  begin
    if (s='0') then
      y <= a0;
    elsif (s='1') then
      y <= a1;
    else
      y <= '-';
    end if;
  end process;
end behavioral1;
```

Il process viene rieseguito al cambiamento di uno qualsiasi dei tre ingressi. Il case riprende la selezione esclusiva e l'if riprende la priorità. Ogni ramo assegna y, quindi non occorre memorizzare un valore precedente.

## Derivazioni · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=7|p. 7]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=13|13]]

> 🧩 Derivazione mia: forma VHDL equivalente per verificare la selezione binaria; consultare le figure originali per il listato della slide.

y <= (a0 and not s) or (a1 and s);

Per s=0 resta a0, per s=1 resta a1. In presenza di valori non binari, l'equivalenza con una formulazione WHEN ELSE dipende dalla semantica dei nove valori. Per il process combinatorio: assegnare y in ogni ramo e reagire anche ai cambiamenti di a0/a1, non soltanto di s.

## Perché importa

Formalizzazione, sintesi e minimizzazione, composizione modulare, multiplexer e testbench.

## Connessioni

- [[multiplexer-4-1-composizione]] — argomento precedente.
- [[mux-strutturale-gerarchia]] — argomento successivo.
- [[macchine-combinatorie-lezione]] — contesto della lezione.

## Fonti · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=7|p. 7]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=13|13]]

- [[macchine-combinatorie-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
