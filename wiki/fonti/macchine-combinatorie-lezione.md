---
tipo: fonte
titolo: "Progetto di macchine combinatorie"
file_raw: "teoria/2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf"
pagine: "1-18"
data_ingest: 2026-12-23
formato: slide-pdf
argomenti: ["Progetto combinatorio: metodo e maggioranza", "Multiplexer 4:1: progetto diretto e modulare", "Multiplexer 2:1 nei diversi stili VHDL", "Composizione strutturale VHDL", "Testbench e verifica del mux"]
---

# Progetto di macchine combinatorie

## Sommario · [[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=1|p. 1]]–[[2-Macchine combinatorie_progetto e principali costrutti VHDL (1).pdf#page=18|18]]

Formalizzazione, sintesi e minimizzazione, composizione modulare, multiplexer e testbench.

## Punti chiave

1. [[progetto-reti-combinatorie]] — Dalla specifica al circuito mediante tabella, forma canonica e ottimizzazione.
2. [[multiplexer-4-1-composizione]] — Derivare la selezione a due bit e la struttura a tre mux 2:1.
3. [[mux-vhdl-stili]] — Distinguere interfaccia, equazione concorrente, WHEN ELSE, WITH SELECT e process.
4. [[mux-strutturale-gerarchia]] — Dichiarazioni component, signal e port map del mux 4:1.
5. [[testbench-mux]] — Istanziare il DUT, applicare stimoli, attendere e verificare con assert.

## Concetti introdotti

- [[progetto-reti-combinatorie]]
- [[multiplexer-4-1-composizione]]
- [[mux-vhdl-stili]]
- [[mux-strutturale-gerarchia]]
- [[testbench-mux]]

## Domande aperte

Consultare le figure originali nei riferimenti alle pagine, in particolare i listati grafici.

## Domande da esame

- Progetta la funzione maggioranza.
- Come descrivi un mux 4:1 con tre mux 2:1?
- Come eviti latch involontari in un process combinatorio?

_Aggiornato: 2026-12-23 — creazione_
