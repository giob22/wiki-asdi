---
tipo: concetto
importanza_esame: alta
prerequisiti: []
fonti_pdf: ["5-Macchine aritmetiche_6CFU_v2.pdf#page=44", "5-Macchine aritmetiche_6CFU_v2.pdf#page=45", "5-Macchine aritmetiche_6CFU_v2.pdf#page=46", "5-Macchine aritmetiche_6CFU_v2.pdf#page=47", "5-Macchine aritmetiche_6CFU_v2.pdf#page=48", "5-Macchine aritmetiche_6CFU_v2.pdf#page=49", "5-Macchine aritmetiche_6CFU_v2.pdf#page=50", "5-Macchine aritmetiche_6CFU_v2.pdf#page=51", "5-Macchine aritmetiche_6CFU_v2.pdf#page=52"]
---

# Moltiplicatore a righe RCA e a diagonali

## Definizione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=44|p. 44]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=52|52]]

Confrontare percorsi critici e regolarità.

## Spiegazione · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=44|p. 44]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=52|52]]

Per quattro bit la somma per righe aggiunge una riga di prodotti parziali alla somma precedente, mediante HA ai bordi e FA dove arrivano tre bit. L'uscita a ciascun peso già definitivo diventa un bit del risultato; il resto avanza alla riga successiva. Le AND sono pronte dopo un tempo T; nel modello unitario ogni HA/FA produce le uscite un T dopo il più lento degli ingressi, quindi t_uscita=max(t_a,t_b,t_c)+T. La tempificazione va letta propagando tale regola da destra verso sinistra.

Nella somma per diagonali il carry passa alla riga successiva in diagonale anziché rippling sulla stessa riga. L'esempio 4×4 mostra percorso critico 7 contro 9 tempi elementari; il numero di HA/FA è uguale (tre righe da quattro contro quattro da tre). I due circuiti hanno struttura ripetitiva integrabile; la diagonale è più veloce.

![[asdi-l10-5-macchine-p47-fig1.png]]

![[asdi-l10-5-macchine-p48-fig1.png]]

![[asdi-l10-5-macchine-p51-fig1.png]]

### Lettura dei tempi sul prodotto a quattro bit · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=48|p. 48]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=52|52]]

Le sedici AND lavorano contemporaneamente. Nella matrice per righe, leggendo da destra a sinistra, la prima fila termina agli istanti 2, 3, 4, 5 in unità T. La prima cella della fila seguente aspetta la somma pronta a 3T, quindi termina a 4T. Si ottengono così le file 4, 5, 6, 7 e 6, 7, 8, 9.

| Uscita | p0 | p1 | p2 | p3 | p4 | p5 | p6 | p7 |
|---|---|---|---|---|---|---|---|---|
| Per righe, in T | 1 | 2 | 4 | 6 | 7 | 8 | 9 | 9 |
| Per diagonali, in T | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 7 |

Nella seconda rete i tre HA iniziali non si attendono a vicenda. Le due file successive terminano a 3T e 4T. Solo l'ultima fila deve risolvere la catena dei riporti in tre passi. Entrambe le reti usano dodici celle di somma. La diversa connessione accorcia di 2T il percorso critico.

## Perché importa

Sommatori RCA, CLA, carry-select e carry-save; moltiplicatori paralleli e sequenziali, Robertson e Booth.

## Connessioni

- [[prodotti-parziali]] — argomento precedente.
- [[moltiplicatore-mac]] — argomento successivo.
- [[macchine-aritmetiche-lezione]] — contesto della lezione.

## Fonti · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=44|p. 44]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=52|52]]

- [[macchine-aritmetiche-lezione]]

_Aggiornato: 2026-12-23 — ingest della lezione_
