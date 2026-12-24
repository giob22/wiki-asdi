---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["4-Progetto di contatori.pdf#page=12", "4-Progetto di contatori.pdf#page=13"]
---

# Incremento variabile e contatore comportamentale mod-4

## Definizione · [[4-Progetto di contatori.pdf#page=12|p. 12]]–[[4-Progetto di contatori.pdf#page=13|13]]

Usare sommatore, mux e registro con feedback; scegliere reset sincrono o asincrono.

## Spiegazione · [[4-Progetto di contatori.pdf#page=12|p. 12]]–[[4-Progetto di contatori.pdf#page=13|13]]

Nel contatore ad incremento variabile un mux seleziona l'incremento V o 1, il sommatore calcola Val+incremento e la memoria conserva il valore corrente. Il fronte di salita registra la somma; il fronte di discesa può leggerla se è stabilizzata.

Un contatore binario mod-4 ideale a due bit scorre 00→01→10→11→00. I due esempi VHDL differiscono per reset: nel sincrono si valuta reset solo dentro il test del fronte; nell'asincrono il reset è nella sensitivity list e ha priorità rispetto al test del clock. Verificare anche il reset senza fronte: solo l'asincrono azzera immediatamente.

Le due versioni usano entrambe la lista (C, CLR). La differenza decisiva è la posizione del test su CLR. Nel primo processo il reset precede il controllo del fronte.

```vhdl
entity counters_1 is
  port(C, CLR : in std_logic;
       Q : out std_logic_vector(3 downto 0));
end counters_1;
architecture archi of counters_1 is
  signal tmp : std_logic_vector(3 downto 0);
begin
process (C, CLR)
begin
  if (CLR='1') then
    tmp <= "0000";
  elsif (C'event and C='1') then
    tmp <= tmp + 1;
  end if;
end process;
Q <= tmp;
end archi;
```

Nel secondo il cambio di CLR può risvegliare il processo, ma senza fronte il test esterno fallisce e tmp mantiene il valore.

```vhdl
architecture archi of counters_1 is
  signal tmp : std_logic_vector(3 downto 0);
begin
process (C, CLR)
begin
  if (C'event and C='1') then
    if (CLR='1') then
      tmp <= "0000";
    else
      tmp <= tmp + 1;
    end if;
  end if;
end process;
Q <= tmp;
end archi;
```

> ⚠️ Contraddizione: il titolo dice mod-4. Sia Q sia tmp sono dichiarati std_logic_vector(3 downto 0). Con incremento binario a quattro bit e senza una decodifica di 3, dopo 0011 si ottiene 0100 e si torna a zero dopo 1111, cioè modulo 16. Il frammento non specifica il package che abilita la somma sul vettore.

Nello schema di p. 12 la scritta Val+1 descrive la selezione unitaria. Se S seleziona V, il registro riceve Val+V. La lettura sul fronte di discesa richiede che la somma sia pronta entro il tempo disponibile fra i due fronti.

![[asdi-l9-4-progetto-p12-fig1.png]]

## Perché importa

Contatori sincroni, composizione a cascata, riduzione di modulo e incremento variabile.

## Connessioni

- [[contatori-modulo-ridotto]] — argomento precedente.
- [[progetto-contatori-lezione]] — contesto della lezione.

## Fonti · [[4-Progetto di contatori.pdf#page=12|p. 12]]–[[4-Progetto di contatori.pdf#page=13|13]]

- [[progetto-contatori-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
