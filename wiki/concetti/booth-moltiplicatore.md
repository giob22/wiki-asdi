---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_6CFU_v2.pdf#page=80", "5-Macchine aritmetiche_6CFU_v2.pdf#page=81", "5-Macchine aritmetiche_6CFU_v2.pdf#page=82", "5-Macchine aritmetiche_6CFU_v2.pdf#page=83", "5-Macchine aritmetiche_6CFU_v2.pdf#page=84"]
---

# Codifica e moltiplicatore di Booth

## Definizione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=80|p. 80]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=84|84]]

Ricodificare coppie adiacenti e sostituire sequenze di 1 con differenze.

## Spiegazione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=80|p. 80]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=84|84]]

Posto $x_{-1}=0$, la cifra Booth è $y_i=x_{i-1}-x_i$ (in −1,0,+1). Moltiplicando per $2^i$ e sommando, i termini intermedi telescopici danno la rappresentazione in complemento a due del numero.

| Coppia x_i x_(i−1) | Operazione |
|---|---|
| 00 o 11 | solo shift |
| 01 | somma M |
| 10 | sottrai M |

Per una stringa di 1 consecutivi, un ADD e un SUB sostituiscono molti ADD: ad esempio 0111=8−1. Il datapath usa A,Q,M, Q[-1] inizialmente 0, contatore e sommatore/sottrattore. A ogni ciclo osserva Q[0]Q[-1], esegue l'operazione, shift aritmetico destro della concatenazione, incrementa il contatore; dopo n cicli restituisce A e Q (escluso il bit supplementare). Il caso più negativo richiede attenzione alla larghezza dell'accumulatore.

![[asdi-l10-5-macchine-p81.jpg]]

![[asdi-l10-5-macchine-p84.jpg]]

### Ricodifica di 10110011 e arresto del moltiplicatore · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=81|p. 81]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=84|84]]

Aggiungi a destra il bit ausiliario 0. Scorrendo da sinistra con finestre sovrapposte si leggono le coppie 10, 01, 11, 10, 00, 01, 11, 10. Le cifre di Booth, dalla più significativa, sono −1, +1, 0, −1, 0, +1, 0, −1. La somma pesata vale −128 + 64 − 16 + 4 − 1 = −77. Anche la parola di partenza vale −128 + 32 + 16 + 2 + 1 = −77.

Nel circuito l'esame avviene dal lato opposto, partendo da Q[0] e Q[−1]. Lo shift trasferisce il vecchio Q[0] nella posizione ausiliaria e porta il prossimo bit in Q[0]. Questo realizza la sovrapposizione delle coppie senza una seconda lettura del moltiplicatore.

> ⚠️ Contraddizione: nello pseudocodice a otto bit INCREMENT termina con un salto incondizionato a SCAN, che rende irraggiungibile TEST. Inoltre COUNT[2:0] può rappresentare solo 0–7, quindi il test COUNT < 8 sarebbe sempre vero sul valore memorizzato. L'intento è effettuare otto shift. Per riconoscere l'ottavo si può verificare il valore 7 prima dell'incremento oppure conservare anche il bit di riporto. Il listato originale resta nella figura.

![[asdi-l10-5-macchine-p83.jpg]]

## Perché importa

Sommatori RCA, CLA, carry-select e carry-save; moltiplicatori paralleli e sequenziali, Robertson e Booth.

## Connessioni

- [[robertson-complemento-due]] — argomento precedente.
- [[macchine-aritmetiche-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=80|p. 80]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=84|84]]

- [[macchine-aritmetiche-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
