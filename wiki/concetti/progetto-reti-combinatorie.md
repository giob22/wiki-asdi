---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=1", "2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=2", "2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=3", "2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=4"]
---

# Progetto combinatorio: metodo e maggioranza

## Definizione · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=1|p. 1]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=4|4]]

Dalla specifica al circuito mediante tabella, forma canonica e ottimizzazione.

## Spiegazione · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=1|p. 1]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=4|4]]

- Un circuito combinatorio ha uscite determinate solo dagli ingressi correnti (nessuna memoria). Esempi: encoder/decoder, mux/demux, reti di transcodifica, comparatori e macchine aritmetiche.
- Metodo: **formalizzare** la specifica in tabella di verità; **sintetizzare** in forma canonica SOP/POS; **ottimizzare** rispetto a un criterio (tipicamente area); **realizzare** la rete. Se componenti già esistono, si può preferire composizione; minimizzazione algebrica non garantisce il miglior risultato sulla tecnologia target.
- Funzione maggioranza di tre bit $a,b,c$: l'uscita è 1 con almeno due ingressi a 1.

| a b c | f |
|---|---|
| 000, 001, 010, 100 | 0 |
| 011, 101, 110, 111 | 1 |

$$
f=\bar a bc+a\bar b c+ab\bar c+abc=ab+ac+bc
$$

La semplificazione in mappa di Karnaugh accoppia il mintermine 111 rispettivamente a 110, 101 e 011: il bit che varia si elimina. I tre prodotti si calcolano in parallelo e una OR li combina. Per 001 nessun prodotto vale 1; per 101 vale il prodotto $ac$.

![[asdi-l7-2-macchine-p4-fig1.png]]

## Perché importa

Formalizzazione, sintesi e minimizzazione, composizione modulare, multiplexer e testbench.

## Connessioni

- [[multiplexer-4-1-composizione]] — argomento successivo.
- [[macchine-combinatorie-lezione]] — contesto della lezione.

## Fonti · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=1|p. 1]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=4|4]]

- [[macchine-combinatorie-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
