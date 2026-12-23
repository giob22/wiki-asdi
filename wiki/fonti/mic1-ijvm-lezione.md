---
tipo: fonte
titolo: "Microarchitettura MIC-1 e IJVM"
file_raw: "teoria/8-Il livello microarchitetturale - MIC1.pdf"
pagine: "1-22"
data_ingest: 2026-12-23
formato: slide-pdf
argomenti: ["ISA IJVM e modello di memoria", "Invocazione e ritorno di un metodo", "Datapath, ALU e porte memoria", "Control store e logica JAM", "Ciclo del datapath, MAL e IADD"]
---

# Microarchitettura MIC-1 e IJVM

## Sommario · [[8-Il livello microarchitetturale - MIC1.pdf#page=1|p. 1]]–[[8-Il livello microarchitetturale - MIC1.pdf#page=22|22]]

ISA stack-based, metodo e memoria, datapath MIC-1, microistruzioni, salto e microcodice IADD.

## Punti chiave

1. [[ijvm-memoria-stack]] — Comprendere costanti, frame locali, operand stack e area metodi.
2. [[ijvm-invoke-return]] — Seguire OBJREF, nuovo LV, link pointer, salvataggio e ripristino.
3. [[mic1-datapath-alu]] — Distinguere bus B, H, C, ALU, shifter e i registri.
4. [[mic1-control-word]] — Spiegare codifica della CW, MPC e salti su condizione/opcode.
5. [[mic1-tempificazione-e-iadd]] — Seguire propagazione, aggiornamento al fronte e microistruzioni legali.

## Concetti introdotti

- [[ijvm-memoria-stack]]
- [[ijvm-invoke-return]]
- [[mic1-datapath-alu]]
- [[mic1-control-word]]
- [[mic1-tempificazione-e-iadd]]

## Domande aperte

Per la convenzione di SP e il conteggio di OBJREF vedi [[ijvm-invoke-return]]. Per i comandi B−1 e le etichette scambiate nella parola di controllo vedi [[mic1-datapath-alu]] e [[mic1-control-word]]. Il confronto usa i diagrammi e le formule delle slide.

## Domande da esame

- Qual è la differenza tra ISA e microarchitettura?
- Spiega i registri MIC-1 e le due porte memoria.
- Ricava i 36 bit della control word.
- Come viene eseguito IADD?

_Aggiornato: 2026-12-23 — creazione_
