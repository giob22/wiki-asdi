---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["4-Progetto di contatori.pdf#page=1", "4-Progetto di contatori.pdf#page=2", "4-Progetto di contatori.pdf#page=3", "4-Progetto di contatori.pdf#page=4", "4-Progetto di contatori.pdf#page=5"]
---

# Contatori come macchine sequenziali sincrone

## Definizione · [[4-Progetto di contatori.pdf#page=1|p. 1]]–[[4-Progetto di contatori.pdf#page=5|5]]

Definire contatore mod-N e condizioni di commutazione dei flip-flop JK.

## Spiegazione · [[4-Progetto di contatori.pdf#page=1|p. 1]]–[[4-Progetto di contatori.pdf#page=5|5]]

Un contatore mod-N è una macchina di Moore con N stati di conteggio da 0 a N−1. L'impulso di conteggio deve essere breve o rilevato al fronte; possono esserci enable, reset, preset e uscita divisore al massimo.
- Progetto metodologico: automa e sintesi della memoria di stato. Per moduli grandi è oneroso.
- Progetto modulare: composizione di moduli minori, riduzione da moduli superiori o combinazione con sommatore.

Esempio mod-16 sincrono: quattro JK, tutti con clock comune, configurati a toggle. Il bit meno significativo cambia a ogni fronte; ciascun bit successivo cambia se tutti i bit meno significativi sono 1.

$$
J_0=K_0=1,\quad J_1=K_1=Q_0,\quad J_2=K_2=Q_0Q_1,\quad J_3=K_3=Q_0Q_1Q_2
$$

Esempio: da 0111, Q0, Q1 e Q2 commutano da 1 a 0 e Q3 da 0 a 1; stato 1000. Da 1111 tutti commutano e si torna a 0000.

Per passare dalla tabella degli stati agli ingressi JK, confronta ciascun bit presente con il corrispondente bit futuro. X indica che quel comando è indifferente.

| Transizione | J | K |
|---|---|---|
| 0 → 0 | 0 | X |
| 0 → 1 | 1 | X |
| 1 → 0 | X | 1 |
| 1 → 1 | X | 0 |

![[asdi-l9-4-progetto-p5-fig1.png]]

## Perché importa

Contatori sincroni, composizione a cascata, riduzione di modulo e incremento variabile.

## Connessioni

- [[contatori-paralleli-e-ripple]] — argomento successivo.
- [[progetto-contatori-lezione]] — contesto della lezione.

## Fonti · [[4-Progetto di contatori.pdf#page=1|p. 1]]–[[4-Progetto di contatori.pdf#page=5|5]]

- [[progetto-contatori-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
