---
tipo: fonte
titolo: "Controllo cablato e microprogrammato"
file_raw: "teoria/7-Controllo cablato e microprogrammato.pdf"
pagine: "1-18"
data_ingest: 2026-12-23
formato: slide-pdf
argomenti: ["Controllo cablato e calcolo A mod B", "Microprogrammare A mod B", "Controllo della CPU, bus e control word", "Microfasi di ADD (R3), R1", "Control store, microprogrammazione orizzontale, verticale e bit-ORing"]
---

# Controllo cablato e microprogrammato

## Sommario · [[7-Controllo cablato e microprogrammato.pdf#page=1|p. 1]]–[[7-Controllo cablato e microprogrammato.pdf#page=18|18]]

Unità di controllo, esempio A mod B, microfasi CPU, control store e codifica della control word.

## Punti chiave

1. [[controllo-cablato-datapath]] — Usare una FSM per comandare registri, mux e ALU.
2. [[controllo-microprogrammato-mod]] — Costruire ROM, sequenza microPC e salto condizionato.
3. [[cpu-controllo-isa]] — Confrontare sequencer cablato e micro-routine per ogni istruzione ISA.
4. [[cpu-microfasi-add]] — Eseguire fetch, operand fetch, addizione e scrittura del risultato.
5. [[control-store-e-bit-oring]] — Organizzare microistruzioni, salti e codifica compatta.

## Concetti introdotti

- [[controllo-cablato-datapath]]
- [[controllo-microprogrammato-mod]]
- [[cpu-controllo-isa]]
- [[cpu-microfasi-add]]
- [[control-store-e-bit-oring]]

## Domande aperte

Il caso A = B e il test Cout sono discussi in [[controllo-cablato-datapath]]. Per le costanti della ROM e la sintassi del processo reg_PC vedi [[controllo-microprogrammato-mod]].

## Domande da esame

- Come differiscono controllo cablato e microprogramma?
- Progetta le fasi di A mod B.
- Quali microfasi richiede ADD (R3),R1?
- Come funziona il bit-ORing?

_Aggiornato: 2026-12-23 — creazione_
