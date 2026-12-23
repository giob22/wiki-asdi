---
tipo: fonte
titolo: "Macchine aritmetiche — programma 6 CFU"
file_raw: "teoria/5-Macchine aritmetiche_6CFU_v2.pdf"
pagine: "1-84"
data_ingest: 2026-12-23
formato: slide-pdf
argomenti: ["Approcci al progetto delle unità aritmetiche", "Half adder e full adder", "RCA, sottrattore e overflow", "Carry look-ahead", "Carry select", "Carry save e alberi di sommatori", "Moltiplicazione unsigned e matrice dei prodotti parziali", "Moltiplicatore a righe RCA e a diagonali", "Moltiplicatore a celle MAC", "Somma per colonne con contatori paralleli", "Moltiplicazione sequenziale unsigned", "Moltiplicatore di Robertson con segno", "Codifica e moltiplicatore di Booth"]
---

# Macchine aritmetiche — programma 6 CFU

## Sommario · [[5-Macchine aritmetiche_6CFU_v2.pdf#page=1|p. 1]]–[[5-Macchine aritmetiche_6CFU_v2.pdf#page=84|84]]

Sommatori RCA, CLA, carry-select e carry-save; moltiplicatori paralleli e sequenziali, Robertson e Booth.

## Punti chiave

1. [[progetto-unita-aritmetiche]] — Scegliere tra parallelismo spaziale, temporale, e riuso di risorse.
2. [[sommatori-mezzo-e-intero]] — Derivare somma e riporto di due o tre bit.
3. [[ripple-carry-e-sottrattore]] — Propagare il carry e unificare addizione/sottrazione mediante complemento a due.
4. [[carry-look-ahead]] — Valutare i riporti in parallelo tramite generate e propagate.
5. [[carry-select]] — Ridurre la profondità di carry anticipando entrambi i casi.
6. [[carry-save]] — Sommare più operandi senza propagare carry a ogni somma parziale.
7. [[prodotti-parziali]] — Derivare larghezza del prodotto e peso dei bit parziali.
8. [[moltiplicatori-righe-diagonali]] — Confrontare percorsi critici e regolarità.
9. [[moltiplicatore-mac]] — Realizzare prodotto e accumulo in una cella ripetitiva.
10. [[moltiplicazione-per-colonne]] — Ridurre la matrice di bit a due righe prima dell'addizionatore finale.
11. [[moltiplicatore-sequenziale-unsigned]] — Derivare l'algoritmo add/shift e i registri concatenati A e Q.
12. [[robertson-complemento-due]] — Trattare i pesi del complemento a due e il passo finale di sottrazione.
13. [[booth-moltiplicatore]] — Ricodificare coppie adiacenti e sostituire sequenze di 1 con differenze.

## Concetti introdotti

- [[progetto-unita-aritmetiche]]
- [[sommatori-mezzo-e-intero]]
- [[ripple-carry-e-sottrattore]]
- [[carry-look-ahead]]
- [[carry-select]]
- [[carry-save]]
- [[prodotti-parziali]]
- [[moltiplicatori-righe-diagonali]]
- [[moltiplicatore-mac]]
- [[moltiplicazione-per-colonne]]
- [[moltiplicatore-sequenziale-unsigned]]
- [[robertson-complemento-due]]
- [[booth-moltiplicatore]]

## Domande aperte

Per la ricodifica a otto bit e i limiti del contatore nello pseudocodice vedi [[booth-moltiplicatore]]. Il nome di chiusura del full adder e le uscite estreme del carry-save sono discussi in [[sommatori-mezzo-e-intero]] e [[carry-save]].

## Domande da esame

- Deriva generate/propagate e il carry look-ahead.
- Confronta RCA, carry-select e carry-save.
- Spiega la matrice dei prodotti parziali e il percorso critico.
- Come funzionano Robertson e Booth con numeri signed?

_Aggiornato: 2026-12-23 — creazione_
