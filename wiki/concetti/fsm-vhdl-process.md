---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=10", "3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=11", "3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=12", "3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=13"]
---

# FSM in VHDL a uno o due processi

## Definizione · [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=10|p. 10]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=13|13]]

Distinguere calcolo combinatorio immediato di prossimo stato e registrazione sul fronte.

## Spiegazione · [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=10|p. 10]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=13|13]]

L'esempio Mealy usa ingresso i, uscita Y, clock CLK, tipo enumerativo S0,S1,S2 e stato corrente/prossimo. La funzione combinatoria con CASE WHEN esamina lo stato corrente e gli ingressi; l'uscita di Mealy e il prossimo stato possono variare già prima del clock.

Il processo sequenziale sensibile al clock copia il prossimo stato sul fronte di salita. L'attributo EVENT combinato con valore 1 non è equivalente in ogni caso a rising_edge: in simulazione anche U→1 è un evento; rising_edge seleziona la transizione logica bassa→alta. Su hardware FPGA i valori fisici sono binari.

Nel singolo process sensibile al clock tutte le decisioni sono fatte sul fronte e si assegna direttamente lo stato: se vi si assegna anche Y, si ottiene un'uscita registrata, non la stessa latenza di un Mealy puramente combinatorio. La scelta dipende dai tempi richiesti.

**Riconoscimento della sequenza 101.** Nella versione a un processo il tipo e il segnale precedono il corpo dell'architettura.

```vhdl
type stato is (S0, S1, S2);
signal stato_corrente : stato := S0;
begin
stato_uscita_mem: process(CLK)
begin
  if (CLK'event and CLK = '1') then
    case stato_corrente is
      when S0 =>
        if (i = '0') then
          stato_corrente <= S0;
          Y <= '0';
        else
          stato_corrente <= S1;
          Y <= '0';
        end if;
      when S1 =>
        if (i = '0') then
          stato_corrente <= S2;
          Y <= '0';
        else
          stato_corrente <= S1;
          Y <= '0';
        end if;
      when S2 =>
        if (i = '0') then
          stato_corrente <= S0;
          Y <= '0';
        else
          stato_corrente <= S0;
          Y <= '1';
        end if;
      when others =>
        stato_corrente <= S0;
        Y <= '0';
    end case;
  end if;
end process;
```

S0 attende il primo 1. S1 lo ricorda anche se ne riceve un altro. Uno 0 porta da S1 a S2, che rappresenta il prefisso 10. Solo il successivo 1 porta Y a 1. Da S2 entrambi gli ingressi riportano a S0, quindi l'ultimo 1 non viene riutilizzato come inizio del riconoscimento successivo. Il ramo others assegna lo stato iniziale e azzera Y.

**Variante a due processi.** Il primo processo reagisce a stato e ingresso. Le stesse scelte del caso precedente ora producono stato_prossimo. Il secondo processo è il solo a scrivere stato_corrente.

```vhdl
entity automa is
  port(i, CLK : in std_logic;
       Y : out std_logic);
end automa;
architecture Behavioral of automa is
  type stato is (S0, S1, S2);
  signal stato_corrente : stato := S0;
  signal stato_prossimo : stato;
begin
f_stato_uscita: process(stato_corrente,i)
begin
  case stato_corrente is
      when S0 =>
        if (i = '0') then
          stato_prossimo <= S0;
          Y <= '0';
        else
          stato_prossimo <= S1;
          Y <= '0';
        end if;
      when S1 =>
        if (i = '0') then
          stato_prossimo <= S2;
          Y <= '0';
        else
          stato_prossimo <= S1;
          Y <= '0';
        end if;
      when S2 =>
        if (i = '0') then
          stato_prossimo <= S0;
          Y <= '0';
        else
          stato_prossimo <= S0;
          Y <= '1';
        end if;
      when others =>
        stato_prossimo <= S0;
        Y <= '0';
    end case;
end process;

mem: process (CLK)
begin
  if (CLK'event and CLK = '1') then
    stato_corrente <= stato_prossimo;
  end if;
end process;
end Behavioral;
```

Nel passaggio S2 con i alto il primo processo porta Y a uno mentre predispone S0. Al fronte, mem acquisisce S0. Il cambiamento di stato riattiva il primo processo e Y torna a zero. Nella variante a un processo Y viene invece scritta al fronte e mantenuta fino al successivo.

## Perché importa

Automi di Mealy e Moore, memoria di stato, codifica e descrizione VHDL a uno/due processi.

## Connessioni

- [[modello-huffman]] — argomento precedente.
- [[codifica-stati-fsm]] — argomento successivo.
- [[macchine-sequenziali-lezione]] — contesto della lezione.

## Fonti · [[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=10|p. 10]]–[[3-Macchine sequenziali_progetto e descrizione VHDL (1).pdf#page=13|13]]

- [[macchine-sequenziali-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
