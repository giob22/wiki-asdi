---
tipo: fonte
titolo: "Vivado — vincoli e analisi temporale"
file_raw: "vhdl/VIVADO_Timing analysis.pdf"
pagine: "1-14"
data_ingest: 2026-12-23
formato: slide-pdf
argomenti: ["Vincoli e riferimenti di clock", "Periodo e ritardi di ingresso e uscita", "Setup e hold tra FF1 e FF2", "Report Timing Summary e frequenza massima", "Misura di un circuito combinatorio"]
---

# Vivado — vincoli e analisi temporale

## Sommario · [[VIVADO_Timing analysis.pdf#page=1|p. 1]]–[[VIVADO_Timing analysis.pdf#page=14|14]]

Dal periodo di clock al margine di setup e hold, fino alla misura del ritardo di un addizionatore.

## Punti chiave

1. [[domini-clock]] — Distinguere clock primario, virtuale e generato.
2. [[clock-xdc]] — Vincolare il pin E3 e separare i percorsi interni dagli I/O.
3. [[setup-hold]] — Calcolo del margine sul percorso da registro a registro.
4. [[report-timing]] — Interpretare lo slack dopo il routing.
5. [[timing-adder]] — Inserire registri ai due lati del sommatore.

## Concetti introdotti

- [[domini-clock]]
- [[clock-xdc]]
- [[setup-hold]]
- [[report-timing]]
- [[timing-adder]]

## Domande aperte

Le illustrazioni e le tabelle sono consultabili nelle pagine indicate.

## Domande da esame

- Come si calcola lo slack di setup fra due registri?
- Perché la verifica di hold usa i ritardi minimi?
- Come si misura il percorso di un sommatore combinatorio?

_Aggiornato: 2026-12-23 — creazione_
